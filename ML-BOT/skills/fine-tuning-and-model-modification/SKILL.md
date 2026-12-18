---
name: fine-tuning-and-model-modification
description: >-
  Use when the user asks whether and how to fine-tune, distill or otherwise
  modify an LLM: data and synthetic teacher data, LoRA/QLoRA SFT, VRAM and
  hyperparameters, chat templates, reasoning SFT,
  RLHF/DPO/ORPO/GRPO, reward models, model merging, LoRA adapters at inference,
  quantization to GGUF/AWQ/GPTQ, and eval before/after.
---
# Fine-tuning and model modification

## Freshness and evidence rules
- Facts here reflect reference docs from October–December 2026. Library versions, supported architectures, VRAM tables, tool defaults and GPU rental prices change quickly; re-check current docs, repos and model cards on the web before recommending specifics.
- Benchmarks and speed/memory claims on model cards or tool pages are the authors' claims; say so.
- VRAM numbers are vendor minimums or estimates. Measure peak memory on the user's hardware during a short trial rather than trusting memory math.

## What to ask first
1. Goal: style/tone, format, domain skill, tool calling, reasoning format, fewer false refusals, smaller/faster deployment?
2. Model: name, size, dense or MoE, base vs instruct, license (commercial use, derivatives, teacher-output terms).
3. Hardware: GPU VRAM, RAM, OS; or rental budget.
4. Data: how many real examples, format, licensing.
5. How success will be measured; is there a held-out set?

## Choose the intervention
- Prompting/few-shot first: cheapest and reversible.
- RAG for missing or changing knowledge and citations; fine-tuning is poor at reliably injecting facts.
- SFT (LoRA/QLoRA) for consistent style, format, behaviour, specialized skills, shorter prompts, or moving a teacher's behaviour into a smaller model.
- Distillation by data when you want behaviour from other models (possibly different architectures).
- Preference tuning (DPO/ORPO/KTO) or RL (GRPO) to optimize toward preferences or checkable rewards after SFT.
- Abliteration to reduce refusals by editing weights; it does not teach new skills or style.
- Merging to combine fine-tunes of the *same* base; quantization to shrink for deployment.
- None of these removes prompt-injection risk.

## Data preparation
- Store conversations as `{"messages":[{"role":"system",...},{"role":"user",...},{"role":"assistant",...}]}`; render with the model's own chat template.
- Clean: dedupe on normalized text, drop truncated answers, factual garbage and broken characters (U+FFFD); balance categories.
- Split train/val so sources/authors/scenarios don't leak across.
- Loss only on assistant responses (mask system/user); helps especially on dialogue data.
- Keep the model's tokenizer and its documented settings.
- Check licenses of the base and of teacher outputs; some closed providers restrict training competing models on their outputs. Flag for commercial/published use.
- Volume: thousands of examples per skill often suffice for LoRA; hundreds mainly teach format/style.

## Synthetic data and distillation
- Teacher generates answers for a diverse prompt bank (typical, edge, hard cases); the student trains on them. Use the teacher's native system prompt if you want its tone.
- Review and filter outputs: teacher errors are inherited.
- Weight merging cannot replace distillation across families: mergekit (SLERP, TIES, DARE, task arithmetic, linear) requires identical architecture and tensor shapes, i.e. models derived from the same base checkpoint, and compatible tokenizers. GGUF is inference-only; training and merging need fp16/bf16 safetensors.

## LoRA / QLoRA SFT
VRAM minimums (Unsloth table; long context and larger batches increase usage):

| Model | QLoRA 4-bit | LoRA 16-bit |
|---|---|---|
| 3B | 3.5 GB | 8 GB |
| 7B | 5 GB | 19 GB |
| 8B | 6 GB | 22 GB |
| 14B | 8.5 GB | 33 GB |
| 27B | 22 GB | 64 GB |
| 32B | 26 GB | 76 GB |
| 70B | 41 GB | 164 GB |

- Rough 4-bit load: ~0.9 bytes per parameter + 1.4 GB. MoE needs memory for all parameters. Example: a 10 GB consumer GPU can QLoRA 8B but cannot train a 35B MoE.
- Starting recipe for small data (tune on the run): 4-bit NF4 + double quant, bf16 compute; LR 2e-4 (LoRA/QLoRA), ~5e-6 for DPO/GRPO; 1–3 epochs; r 16 or 32 (8–128); alpha = r or 2r; all linear layers (q,k,v,o,gate,up,down); effective batch ~16 (batch 1–2 × accumulation 8–16); weight decay 0.01–0.1; warmup 3–10%; dropout 0 (0.1 if overfitting); gradient checkpointing; paged 8-bit AdamW; cosine schedule.
- Sequence length: start 512–1024 on small VRAM; long agent/tool traces may need 16–32k, usually on a rented large GPU.
- Overfitting: train loss < 0.2, or val loss rising while train falls. Fix with early stopping, fewer epochs, lower LR, more decay/dropout; afterwards halve alpha or average with the base.
- Full fine-tuning uses much lower LR (a published 32B SFT used 2 epochs at 1e-6).
- Tools: Unsloth (native Windows build exists), TRL, Axolotl, LLaMA-Factory, PEFT. New architectures may need specific versions or `trust_remote_code`.
- Trial: run one short epoch, watch peak VRAM, then raise length/rank.

## Chat templates
- Train and serve with the same template; mismatch gives garbled output, missing stops or broken tool calls.
- Base models may lack a template in tokenizer config; use the authors' fine-tuning template.
- Some models use custom separators or reasoning markers stored as ordinary tokens; follow the card.
- After GGUF conversion check template metadata; override with the original template file if needed.

## Typical multi-stage pipeline
1. Pick hardware path: small student locally or rented GPUs for a large student.
2. Teacher synthetic data → clean, balance, split.
3. QLoRA SFT (possibly per domain).
4. Optional behaviour stage: abliteration or preference tuning on over-refusal pairs, as a separate step.
5. Optional reasoning SFT on traces with reasoning markers matching the student's own format. Small sets (~hundreds of rows) transfer reasoning format, not knowledge.
6. Merge adapters into fp16/bf16 base → evaluate → quantize → serve.
7. Record metadata per artifact: base model + revision, tokenizer hash, stage, hyperparameters, dates; log runs.

SFT first; preference tuning or abliteration afterwards, each separate, evaluating between stages. Later stages can partly undo earlier changes.

## Reasoning SFT
- Train on examples containing reasoning traces (`<think>` or model-specific markers). Keep marker format identical to what the model/template expects at inference.
- Watch output length growth and latency; evaluate both answer quality and format.

## Abliteration (refusal direction ablation)
- Theory (Arditi et al., 2024): refusal is mediated largely by one direction in the residual stream. `refusal_dir = normalize(mean(harmful) − mean(harmless))`; canonical sets: AdvBench (harmful), Alpaca (harmless).
- Apply as an inference hook subtracting the projection, or permanently by orthogonalizing every matrix writing to the residual stream: `W' = W − r·rᵀ·W`.
- Larger models: one direction is incomplete; newer methods use multiple directions, layer selection, scaling, norm preservation and automated search.
- Steps: start from fp16/bf16 → build contrastive sets → compute direction(s) → choose layer/strength → orthogonalize → evaluate → convert.
- Tools: FailSpy abliterator, Labonne's notebook, community llm-abliteration scripts, Heretic-style automated wrappers; check maintenance and architecture support.
- Reported runtime: ~10–20 min for 7–8B on a consumer GPU (tool authors' figure).
- Limits: abliterated models can still refuse some prompts (the direction can be diffuse); aggressive settings degrade quality. A later SFT on data with refusals can bring refusals back. Domain SFT can reduce over-refusal more gently.
- Softer alternative: DPO/ORPO on pairs (helpful answer ≻ refusal).
- Neutral framing: a published interpretability/editing technique, used for research, reducing false refusals on legitimate requests, creative freedom. The user becomes responsible for outputs; check license terms.
- Abliterated models are ordinary files; runners load them unchanged.

## Preference tuning and RL
| Method | Data | When |
|---|---|---|
| RLHF (PPO) | prompts + reward model + rollouts | classic, heavier, less stable |
| DPO | prompt/chosen/rejected | offline preferences after SFT; simpler than online RL |
| KTO | prompt + good/bad label | only thumbs up/down |
| ORPO | pairs | SFT + preferences in one pass, no reference model (experimental in TRL) |
| GRPO | prompts + reward functions | online RL with checkable rewards |
| RLAIF | LLM-labelled preferences | reported comparable to human labels |

- On-policy DPO variant: sample several answers per prompt (e.g. 16), a reward model picks best and worst, train on the pair.
- GRPO: baseline from a group of answers, no critic. TRL defaults: `beta=0`, `loss_type="dapo"`, `num_generations=8`. Use groups ~6–8; group size 2 makes advantages nearly binary and noisy. Dr. GRPO removes biased std/length normalization; DAPO drops groups with equal rewards. GRPO generation often uses vLLM (Windows: official only via WSL2).
- Reward models trained on human preferences can beat zero-shot LLM judges on subjective tasks (creative writing: 78% vs 73% human agreement, authors' numbers).
- LLM-as-judge biases: position, length, self-preference. Swap order, control length, use a different model family, calibrate on humans. Rubric judges are more reliable; CoT can hurt judges on creative tasks.
- Gate a reward model on adversarial/challenge cases before RL; in-distribution scores can hide failures on traps. Score only generated text, not the copied prompt/seed.
- Reward hacking: optimizing a proxy raises true quality then lowers it; proxies are almost always hackable (length, repetition, copying, formatting). Mitigate with RM ensembles (min or mean−variance), KL to reference, rule-based checks, balanced lengths, and inspecting top-reward samples.

## Model merging
- Same-base fine-tunes only. SLERP interpolates two models on a sphere; linear/task arithmetic adds or averages task vectors; TIES trims small deltas, resolves sign conflicts, then merges; DARE randomly drops and rescales deltas to reduce interference. Merging more than two models is supported by TIES/DARE-style methods.
- Tune merge weights on a validation set; merged models can lose either capability. Merging cannot combine different architectures or tokenizers; use distillation instead.

## LoRA adapters at inference
- llama.cpp: `--lora file.gguf` (optional scale) on top of the base GGUF. Why use this: A/B a domain adapter (code style, persona, tool format) without building a new full quant; remove `--lora` to roll back.
- Why base must match: same architecture and training base revision (including MoE). Wrong base → load failure or garbage. Smoke a short prompt after attach.
- Why VRAM rises slightly: adapter weights join the base. On a nearly full consumer card that margin can tip spill/OOM when combined with mmproj, MTP, or large `-ub`—measure after attach. On large cards it is usually noise.
- llama-swap: bake `--lora` into one model `cmd`, or expose base vs base+lora as two swap keys/aliases so clients select by `model` id (many UIs cannot pass adapter paths themselves).
- Order of experiments: get the base MoE/chat profile healthy (prefill), then attach LoRA, then try MTP/KV changes—one step at a time so failures are attributable.
- vLLM can serve multiple LoRA adapters on one base.
- Merge into fp16/bf16 base (not 4-bit) when you need a single redistributable GGUF or a runner without adapter support. See also skill `local-inference-and-quantization` → *LoRA adapters at serve time*.

## Quantization for deployment
- GGUF (llama.cpp/Ollama/LM Studio): Q4_K_M default (~4.9 bits), Q5_K_M/Q6_K for quality, IQ4_XS with importance matrix when short on memory, Q8_0 near-lossless. imatrix calibration on representative text improves low-bit quants. Check with `llama-perplexity`.
- AWQ: activation-aware 4-bit, common for multi-user vLLM/SGLang.
- GPTQ: post-training 4-bit weight quantization using calibration data; widely supported on GPU servers.
- EXL3: flexible 2–8 bit for NVIDIA when the model fits in VRAM.
- Quantizing degrades quality slightly; always compare the quantized model with the fp16 original on the task eval. Serving details are a separate topic (KV cache, offload, measuring).

## Merging adapters
- Merge into fp16/bf16 base, not 4-bit: load base → attach adapter → merge_and_unload → save. Verify tokenizer compatibility. With several stages, fix and record the order.

## Evaluation before/after
- Compare with the original on the same held-out set.
- val loss/perplexity (comparable only with the same tokenizer; otherwise per character/byte).
- Held-out role prompts scored by rubric; regression set of neutral tasks (facts, arithmetic, code).
- Task-specific checks: refusal rate on legitimate prompts, tool-calling success on real tasks.
- Pairwise LLM judge with bias controls. Public benchmarks: older ones are saturated; contamination inflates scores; top leaderboard gaps may be noise.

## Renting GPUs
- Rent when the model doesn't fit: an official LoRA example for an 80B MoE used 4×80 GB with FSDP. A single 80 GB A100/H100 is common for mid-size LoRA; verify with a short trial.
- Prepare data locally, train remotely, download artifacts, stop the instance. Check current prices.

## Sources
- Unsloth VRAM: https://unsloth.ai/docs/get-started/fine-tuning-for-beginners/unsloth-requirements
- Unsloth LoRA hyperparameters: https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/lora-hyperparameters-guide
- TRL: https://github.com/huggingface/trl ; methods: https://deepwiki.com/huggingface/trl/7-additional-training-methods
- Axolotl: https://docs.axolotl.ai/docs/support-matrix.html ; LLaMA-Factory: https://github.com/hiyouga/LLaMA-Factory
- mergekit: https://github.com/arcee-ai/mergekit
- Refusal direction: https://www.lesswrong.com/posts/jGuXSZgv6qfdhMCuJ/refusal-in-language-models-is-mediated-by-a-single-direction
- Abliteration: https://huggingface.co/blog/mlabonne/abliteration ; https://abliteration.org/wiki/methods/m1-direct-removal/
- DPO: https://arxiv.org/abs/2305.18290 ; GRPO: https://arxiv.org/abs/2402.03300 ; Dr. GRPO: https://arxiv.org/abs/2503.20783 ; DAPO: https://arxiv.org/abs/2503.14476
- LLM-as-judge: https://arxiv.org/abs/2306.05685 ; Prometheus: https://arxiv.org/abs/2310.08491 ; LitBench: https://arxiv.org/abs/2507.00769 ; RLAIF: https://arxiv.org/abs/2309.00267 ; Rule-based rewards: https://arxiv.org/abs/2411.01111
- Reward overoptimization: https://arxiv.org/abs/2210.10760 ; reward hacking: https://arxiv.org/abs/2209.13085 ; RM ensembles: https://arxiv.org/abs/2310.02743
- llama.cpp quantize: https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md ; imatrix: https://github.com/ggml-org/llama.cpp/blob/master/tools/imatrix/README.md
- llama.cpp LoRA: https://github.com/ggml-org/llama.cpp
- Quantization formats: https://d-central.tech/llm-quantization-formats/
