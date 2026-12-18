---
name: benchmarking-and-parameter-tuning
description: >-
  Use when the user asks how to benchmark an LLM or a local inference server, or
  how to tune flags and sampling parameters: llama-bench and llama-batched-bench,
  prefill vs decode speed, TTFT and throughput under concurrency, fair A/B tests
  of flags, temperature/top_p/min_p/penalty tuning with an eval set, quality
  evals (lm-evaluation-harness, perplexity/KL for quants, custom task evals,
  LLM-as-judge pitfalls), and how to record results.
---
# Benchmarking and parameter tuning

## Evidence and freshness
- Tool flags and defaults checked in the llama.cpp, vLLM and lm-evaluation-harness docs on 2026-12-16. Flags change between builds: run `--help` on the exact build.
- Speed tables in READMEs and model cards are measured on the authors' hardware: they are claims, not predictions.
- **Measure on the user's hardware.** No flag or setting is "safe" or "fastest" for a machine until it was measured there; label every unmeasured recommendation as an untested estimate.

## Ask first
1. What decision is the benchmark for? (pick a quant, pick a flag, pick a model, size a server for N users)
2. Hardware, OS, driver, backend build (record the exact version/commit).
3. Real workload: typical prompt length, output length, number of concurrent users, thinking on/off, tool calls.
4. Quality or speed or both? What counts as "good enough"?
5. Is the machine shared with other jobs right now? (Background GPU use ruins numbers.)

## Metrics that matter
- **Prefill (prompt processing, pp) t/s**: how fast the prompt is read. Dominates TTFT for long prompts and agents.
- **Decode (text generation, tg) t/s**: tokens per second while writing. Mostly memory-bandwidth bound.
- **TTFT**: time to first token = queue + prefill (+ cache effects). What users feel in chat.
- **TPOT / ITL**: time per output token / inter-token latency (vLLM terms).
- **Throughput under load**: total tokens/s across all concurrent requests. Rises with batch size while per-user speed drops.
- **Memory**: peak VRAM/RAM at the real context length, not at an empty prompt.
- **Quality**: task accuracy, pass rate, judge score, perplexity/KL vs a reference.

## llama.cpp tools
**llama-bench**
- Tests: `-p` prompt processing, `-n` generation, `-pg pp,tg` combined. Defaults `-p 512 -n 128`, `-r 5` repetitions, results as mean ± std.
- `-d N` runs each test at context depth N (KV prefilled with N tokens). Speed at depth 0 says little about an agent with 60k tokens of history; always add the depths you actually use, e.g. `-d 0,16384,65536`.
- Comma lists and ranges sweep parameters: `-ngl`, `-b`/`-ub`, `-ctk/-ctv`, `-fa`, `-t`, `-ncmoe`, `-ot`. Each combination is tested.
- Warmup runs by default (`--no-warmup` to skip). Output `-o csv|json|jsonl|md|sql` for logging.
- Excludes tokenization and sampling time; server latency will be higher.

**llama-batched-bench**
- Measures many parallel sequences: `-npp` prompt sizes, `-ntg` generation sizes, `-npl` parallel levels (e.g. 1,2,4,8). `-pps` = prompt shared between sequences.
- Reports S_PP (prefill speed), S_TG (generation speed summed over sequences), T_PP (time to first token) and N_KV (KV size needed). Use it to size slots (`-np`) for multi-user servers.

**llama-perplexity**
- Perplexity on a fixed text for comparing quants **of the same model** (not across models/tokenizers).
- Better: save FP16 logits with `--kl-divergence-base`, then run quants with `--kl-divergence` to get KL divergence, top-token agreement and PPL ratio. Logit files are huge (tens of GB for big vocabularies); plan disk.

**Server-level checks**: llama-server response `timings` and logs give per-request prefill and decode speeds; use them for end-to-end tests through your real frontend/proxy.

## vLLM and HTTP-level load tests
- `vllm bench serve` replays a dataset (e.g. ShareGPT-style) against an OpenAI-compatible endpoint and reports throughput, mean/median/P99 TTFT, TPOT and ITL; control load with request rate / concurrency.
- vLLM docs recommend GuideLLM for production-style load tests (dataset loading, workload patterns, reports).
- Look at P95/P99, not only means: tail latency is what breaks UX.

## A fair A/B of a flag
1. **One change at a time.** Same build, model file, prompt set, context length, driver, power mode.
2. **Warm up** (first run loads weights, compiles kernels, fills caches); discard it.
3. **Repeat**: at least 3–5 runs; report median and spread. llama-bench `-r` does this for you.
4. **Realistic sizes**: your real prompt lengths and depths, real output lengths, real concurrency.
5. **Control caching**: prefix cache hits make the second run look miraculous. Either disable caching for the test or measure both cold and warm explicitly.
6. **Watch the system**: GPU memory at peak, spills to shared/system memory (sudden large slowdowns), thermal throttling, other processes using the GPU.
   - **Windows WDDM spill checklist:** during the same request, log **prefill tok/s**, `nvidia-smi` **dedicated vs shared**, and **PCIe throughput**. Stall signature: tok/s collapses, shared elevated **and climbing**, PCIe high. Constant shared at idle with good tok/s may be pinned buffers—not spill. See skill `local-inference-and-quantization` → *Production runbook: Windows WDDM*.
7. **Check quality didn't move** for flags that can change outputs (KV quantization, quant type, speculative decoding settings, context shift). Speed wins that change answers need a quality eval.
8. **Write it down** (template below) before changing the next thing.

Typical llama.cpp candidates to sweep (measure each, nothing here is a recommendation for a given machine): `-ngl` / `--n-cpu-moe` / `-ot` placement, `-b` and `-ub` (prefill speed vs memory), `-fa`, `-ctk/-ctv`, `-t` threads for CPU parts, `-np` slots, speculative decoding when the model supports it.

**Why MTP / MoE A/B should flip one knob:** MTP and KV quant both change buffer/layout pressure; changing both hides the cause. Report **prefill tok/s and decode tok/s separately**. On a small card, prefills that collapse after MTP (or after `q4` KV + MTP) mean the combo does not fit—even if short-prompt decode looks faster. On a large card the same combo can pass; still measure. Decision models: sweep `-ub` against **full-size** prompts, because a small `-ub` "saves VRAM" only by rejecting long routing requests.

## Tuning sampling parameters
- Start from the model card's recommended values per mode (thinking / non-thinking, code / chat). Server defaults (llama.cpp: temp 0.8, top_p 0.95, top_k 40, min_p 0.05) are generic.
- Tune on a **fixed eval set** of 30–200 real prompts with a scoring rule; never on vibes from three chats.
- Change one parameter at a time; use several seeds or several samples per prompt because sampling is random.
- **min_p** (Nguyen et al., 2024): keeps tokens whose probability is at least min_p × the top token's probability, so the cutoff adapts to model confidence. The paper suggests 0.05–0.1 as a balanced base threshold; higher values keep coherence at high temperatures.
- **temperature**: lower for code, extraction, tool calls; higher for creative writing. With min_p you can push temperature higher before text falls apart.
- **Penalties** (repeat/presence/frequency/DRY): help against loops in long creative chats; hurt code and structured output (repeated identifiers and indentation are correct). Keep 0 for code/agents unless the card says otherwise.
- Greedy decoding (temp 0) is reproducible but some reasoning models loop or degrade with it; follow the card.
- Record the full sampler config with every result; frontends often override server defaults silently.

## Quality evals
**lm-evaluation-harness (EleutherAI)**
- Standard academic tasks (e.g. gsm8k, hellaswag, mmlu variants). Works against your own server via `--model local-completions` (supports loglikelihood tasks) or `local-chat-completions` (generation only, no logprobs).
- Run `--limit 10` first and read samples with `--log_samples` to confirm answer extraction works; chat models often fail scoring because of format, not knowledge.
- Use `--apply_chat_template` for chat models when appropriate; keep it the same across compared runs.

**Custom task evals** (usually more useful than public benchmarks)
- 50–300 cases from the real use: inputs, expected outputs or checkable properties (JSON valid, tool called with right args, test passes, contains required facts).
- Prefer programmatic checks (exact match, unit tests, schema validation) over judges wherever possible.
- Keep a frozen test split; don't tune prompts on it.

**LLM-as-judge**
- Zheng et al. (MT-Bench / Chatbot Arena paper): strong judges reached over 80% agreement with human preferences, but have **position bias**, **verbosity bias** and **self-enhancement bias**, plus limited reasoning on math.
- Mitigations: swap answer order and average; use a rubric with concrete criteria; ask for a short rationale before the score; use a judge from a different family than the models being compared; spot-check 20–50 judgments by hand.
- Pairwise comparison is usually more stable than absolute 1–10 scores.

**Statistics** (Anthropic, "A statistical approach to model evals")
- Report the standard error of the mean with each score; 95% CI ≈ mean ± 1.96 × SEM.
- Cluster standard errors when questions come in groups (same document, same template).
- Compare two models on the **same** questions (paired differences) to cut noise.
- Small evals can't detect small differences: a 2-point gap on 100 questions is usually noise.

**Long context**: advertised windows overstate usable length (RULER). Test retrieval and reasoning at the lengths you will run.

## Recording results
Keep one row per run (CSV/JSONL or a small SQLite table):
- date/time, machine label, OS, driver, backend + build/commit
- model file + quant + hash, context size, slots
- all non-default flags, sampler settings
- test: prompt length, depth, output length, concurrency
- prefill t/s, decode t/s, TTFT, P95, peak VRAM/RAM, notes (spill? throttling? cache warm?)
- quality metric + eval version
Keep the raw outputs. A result without its config is useless a week later.

## Common pitfalls
- Benchmarking at depth 0 then running 100k-token agents.
- Comparing runs on different builds or with a background process on the GPU.
- Counting a warm prefix-cache run as "prefill got 10x faster".
- Reading only averages; tail latency matters for users.
- Perplexity across different models or tokenizers (not comparable).
- Tuning sampling on the same handful of prompts you test on.
- Trusting judge scores without a human spot-check and order swapping.
- Declaring a flag "safe" from memory math instead of a load test at real context.

## Sources
- llama-bench README: https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md
- llama-batched-bench README: https://github.com/ggml-org/llama.cpp/blob/master/tools/batched-bench/README.md
- llama-perplexity README (KL divergence): https://github.com/ggml-org/llama.cpp/blob/master/tools/perplexity/README.md
- llama-server README: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- vLLM benchmark CLI: https://docs.vllm.ai/en/latest/benchmarking/cli.html
- GuideLLM: https://github.com/vllm-project/guidellm
- lm-evaluation-harness: https://github.com/EleutherAI/lm-evaluation-harness
- Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena: https://arxiv.org/abs/2306.05685
- Min-p sampling: https://arxiv.org/abs/2407.01082
- Anthropic, A statistical approach to model evaluations: https://www.anthropic.com/research/statistical-approach-to-model-evals
- RULER: https://arxiv.org/abs/2404.06654
