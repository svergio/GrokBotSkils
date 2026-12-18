---
name: local-inference-and-quantization
description: >-
  Use when the user asks how to run or serve LLMs locally: choosing a runner
  (llama.cpp, llama-swap, Ollama, LM Studio, vLLM), GGUF quant choice, KV cache,
  fitting VRAM/RAM, MoE offload, measuring speed and memory, thinking toggles,
  tool calling, or securing a local server.
---
# Local inference and quantization

## Freshness and evidence rules
- Facts here reflect reference docs from October–December 2026. llama.cpp builds, defaults, flags, model templates and hardware support change often; re-check current docs and model cards on the web before recommending.
- Speed, memory and benchmark claims in model cards or tool docs are the authors' claims.
- **Never call a memory/VRAM setting safe from memory math alone.** Any estimate is only an estimate: backends, drivers, compute buffers and architecture change real numbers. Load the model, measure, and change one setting at a time.

## What to ask first
1. Hardware: GPU model and VRAM, system RAM, CPU, OS.
2. Model: size, dense or MoE (total vs active parameters), context needed, thinking model or not.
3. Use: chat, coding agent, tool calling, roleplay, batch jobs; one user or many; one model or several.
4. Exposure: localhost only, LAN, remote access?

## GGUF quant types and trade-offs
From the llama.cpp quantize README, Llama-3.1-8B:

| Quant | bits/weight | size (GiB) |
|---|---:|---:|
| IQ4_XS | ~4.46 | 4.17 |
| Q4_K_M | ~4.89 | 4.58 |
| Q6_K | ~6.56 | 6.14 |
| Q8_0 | ~8.50 | 7.95 |
| F16 | 16 | 14.96 |

- **Q4_K_M**: usual default balance of size and quality (~4.9 bits/weight). K-quants ("_K") use mixed precision per block; the "_M"/"_S"/"_L" suffix marks medium/small/large variants.
- **Q5_K_M** (~5.7 bits): if memory allows and quality matters.
- **IQ4_XS**: importance-matrix quant, slightly smaller than Q4_K_M; useful when just short of VRAM.
- **Q6_K / Q8_0**: close to full quality; Q8_0 is about twice the size of 4-bit.
- Sizes scale roughly with parameter count; check the exact file size on the model page.
- **imatrix** (importance matrix): calibration on representative texts that improves low-bit quants; IQ-quants rely on it.
- Check quant quality with `llama-perplexity` on a fixed text; compare quants of the same model.
- Other formats: **EXL3** (ExLlamaV3/TabbyAPI) when the model fits entirely in NVIDIA VRAM, flexible 2–8 bits, fast single-user generation; **GGUF** for CPU, AMD, Apple, partial offload, Ollama/LM Studio; **AWQ** mostly 4-bit for multi-user vLLM/SGLang. Cross-format quality comparisons depend heavily on the model.
- GGUF is inference-only; fine-tuning and merging need fp16/bf16 safetensors.

## Memory planning
- Total memory ≈ weights + KV cache (grows with context length and parallel slots) + overhead (compute buffers).
- `-ngl 99` (or `all`) offloads as many layers as possible; layers that don't fit stay on CPU and are slower.
- MoE models: "35B-A3B" means 35B total and 3B active per token. Generation speed depends on active parameters, memory on **all** parameters. Example: a 10 GB GPU cannot hold a large MoE fully, but can run it with expert offload.
- MoE offload in llama.cpp:
  - `--cpu-moe` (`-cmoe`): all expert weights in CPU RAM.
  - `--n-cpu-moe N` (`-ncmoe N`): experts of the first N layers in RAM; raise N until it fits.
  - `-ot / --override-tensor <pattern>=<buffer>`: place specific tensors.
  - Expect slower speed than fully GPU-resident; depends strongly on RAM bandwidth and CPU.

## Context and KV cache quantization
- `-c N` sets context size; bigger context = bigger KV cache.
- `--cache-type-k` / `--cache-type-v` (`-ctk` / `-ctv`): `f16` default, `q8_0`, `q4_0`, others.
- Quantized KV cache needs Flash Attention (`-fa`, default `auto`).
- Trade-off (Ollama FAQ): `q8_0` ≈ half the memory of f16 with very small precision loss; `q4_0` ≈ a quarter, with small-to-medium loss that may be more noticeable at long contexts. Depends on model and task.
- Claimed context windows exceed effective ones; long contexts degrade recall (lost in the middle).

```bash
llama-server -m /models/model.gguf --port 8080 -ngl 99 -c 32768 -fa on -ctk q8_0 -ctv q8_0
```

## Runners
| Runner | What | Best for |
|---|---|---|
| llama.cpp `llama-server` | GGUF engine, OpenAI-compatible API, built-in web chat | max control over memory, offload, KV cache, templates |
| llama-swap | proxy that starts/swaps `llama-server` instances by the `model` field, configured in one `config.yaml` | several models on one GPU, switched automatically |
| Ollama | easy installer and catalog, OpenAI-compatible API on port 11434 | quick start |
| LM Studio | desktop GUI with model browser and local server (default port 1234) | GUI users |
| vLLM | high-throughput server with continuous batching | servers, many concurrent users, big VRAM; officially Linux, Windows only via WSL2 |

- llama-server basics: `llama-server -m /models/model.gguf --port 8080 -ngl 99 -c 8192`. The README lists default port 9931 on 127.0.0.1; set `--port` explicitly. Newer builds also have `llama serve`.
- llama-swap options: `ttl` (unload after idle seconds), `groups` (`swap: true` = one member at a time; `exclusive: true` = loading this group unloads others; `persistent: true`), `apiKeys`, `${env.VAR}` macros to keep secrets out of the config, web UI at `/ui/`. By default llama-swap does not check authorization.
- Frontends (Open WebUI, SillyTavern, built-in chats) just send messages to an OpenAI-compatible endpoint ending in `/v1`; the model name must match `GET /v1/models` (in llama-swap, the key under `models:`).
- Rule of thumb: one model → llama.cpp/Ollama/LM Studio; several models on one GPU → llama-swap; many users → vLLM.
- Some custom architectures need a patched llama.cpp to convert to GGUF; check before planning conversion.

## Measuring speed and VRAM
- VRAM: `nvidia-smi` (NVIDIA) or the platform tool; watch it during load and during a long prompt.
- Speed: llama-server logs prompt processing and generation speed; API responses include `timings` with `predicted_per_second` (generation tokens/s).
- Test the context you actually need with a long prompt and watch memory.
- Compare settings one at a time; record tokens/s and VRAM for each.
- Speculative decoding (e.g. MTP/EAGLE) can speed up generation without quality loss when the model supports it; measure.

## Sampling and thinking toggle
- Defaults in llama.cpp: temperature 0.8, top_p 0.95, top_k 40, min_p 0.05, presence_penalty 0. Always check the model card for recommended values per mode.
- Qwen3-style thinking mode (card recommendation): temperature 0.6, top_p 0.95, top_k 20, no greedy decoding; non-thinking: 0.7 / 0.8 / 20. Newer generations may differ.
- Disable thinking per request: `"chat_template_kwargs": {"enable_thinking": false}` or (OpenAI-style) `reasoning_effort` where the template supports it.
- **Why not `--reasoning off` on the server when clients send `reasoning_effort`:** that combo often returns HTTP 500 ("Conflicting thinking settings") on Qwen-family templates (llama.cpp issue #33743). Prefer leaving the server able to think and defaulting off in **llama-swap** so clients can still opt in:

```yaml
filters:
  setParams:
    reasoning_effort?: "off"
```

- Per-request override still works when the server was started with `--reasoning on` and only the swap filter supplies the default `"off"`.
- Known issue (model/build specific): `reasoning_effort: "off"` without matching template support may still fail; `enable_thinking: false` in `chat_template_kwargs` is the reliable off switch when the template allows it.
- Code/agents: keep presence_penalty at 0 unless the card says otherwise; penalties can distort repeated exact tokens (indentation, identifiers) and cause language mixing.
- Chat template: stored in GGUF metadata, used through the Jinja engine (`--jinja` on by default in current builds). Wrong or missing template after conversion/merge → garbled or oddly formatted replies; fix with `--chat-template-file` from the original repo.
- Tool calling: llama-server supports OpenAI-style tools via the Jinja template, with native parsers for several formats and a generic fallback (log line `Chat format: Generic`). If tool calls come back as plain text, the template is wrong or the model wasn't trained for tools.
- Abliterated/uncensored models are normal GGUF files and load like originals; they may still refuse some prompts.

## Securing a server
1. Keep it local by default (127.0.0.1). Bind to other interfaces (`--host 0.0.0.0`) only when other machines need access.
2. Always set an API key if reachable beyond localhost: llama-server `--api-key` or `--api-key-file` (one key per line); llama-swap `apiKeys:` via `${env.API_KEY}`. vLLM `--api-key` does not protect every endpoint; don't rely on it alone.
3. Prefer a private overlay network (WireGuard, Tailscale, ZeroTier) over public tunnels.
4. Never publish a tunnel URL together with keys: not in repos, issues, chats, CI variables or committed client configs. Never paste keys into chat; refer to the file path.
5. If a key or URL leaks, rotate the key and disable the exposure. Leaked public endpoints get found and used by unknown clients.
6. Watch logs for unknown IPs, odd user agents and requests at odd hours (llama-swap: `/logs`, `/logs/stream`).
7. Check how the web UI is authenticated if it is exposed.
8. Don't enable llama-server's experimental built-in file/shell tools (`--tools`, `--agent`) in untrusted environments.

## Production runbook: llama-swap on real hardware (why, not dogma)

Public advice must scale with the machine. On a **~10–12 GB consumer GPU under Windows WDDM**, many knobs fight each other. On a **24–48+ GB card or Linux with more headroom**, the same knobs (MTP + KV `q4` + large `-ub` + moe-cache) can all be healthy—**if measured**. Always ask for VRAM, OS/driver, and whether the user already measured prefill tok/s.

**Why measure one change at a time:** memory math and release notes miss WDDM spill, desktop compositor (`dwm`), pinned host buffers, and build-specific draft/MoE buffer sharing. A config is "safe" only after load + a realistic prompt + `nvidia-smi` / logs.

**Why large `-ub`/`-b` hurts tight cards first:** micro-batch size reserves **compute buffers** up front. On a full card that looks like stalled first token; on a big card it is often free throughput.

**Why prefer llama-swap `filters.setParams` over server `--reasoning off`:** see thinking toggle above—clients that send `reasoning_effort` otherwise collide with a hard server off.

**Why streaming / proxy timeouts matter:** non-streaming disconnects often **do not** cancel llama-server prefill; the GPU keeps working. Align proxy timeout with measured worst-case prefill; use `stream: true` for long prompts when clients care about cancel.

Leave host-specific paths, ports, and personal tunnel URLs out of shared skill text; describe mechanisms instead.

### WDDM sysmem spill — why it looks like "the model is broken"
On Windows, `nvidia-smi` shows **dedicated** (VRAM) and **shared** (WDDM / pinned host). A stall usually means:
- Prefill/decode collapses to a few tok/s.
- Dedicated near the limit while **shared climbs under the request**.
- High PCIe with busy SM but bad effective bandwidth.

**Why shared MB alone misleads:** after load, hundreds of MB shared with **normal** tok/s can be pinned CUDA host compute buffers. Diagnose with **speed + PCIe + whether shared grows during the request**.

**Why the mitigation order is ub → MoE offload/moe-cache → KV → driver policy:** each step trades a different resource. Cutting `-ub` frees compute buffers; `--n-cpu-moe` / lower `--moe-cache-mib` / `--fit` frees expert weight pressure; KV quant frees context; "Prefer No Sysmem Fallback" stops silent spill but may OOM at load—then go back to offload instead of pretending spill is fine.

On larger GPUs these steps may be unnecessary; still re-check after a llama.cpp upgrade.

### Decision / router models — why `-ub` is special
Some **decision** / **routing** models (Nemotron-Decision class and similar) treat **`-ub` as a hard max prompt size**. Prompts longer than `-ub` fail with "too large" (or similar). Chat MoE profiles (`-ub 1024`, huge `-c`, `-np 3`) are the wrong template: they look "VRAM-friendly" but break every long agent routing call.

**Why set `-ub` ≈ `-c` (e.g. 8192/8192) and free VRAM elsewhere:** the role needs to *read* the full decision packet. Use `--fit`, KV quant, `-np 1`, and swap against the big chat model if the card is small. On a large card you can keep decision resident; on a small one, swap. Smoke with multi-k production prompts, not hello-world. Tag `capabilities.out: [decisions]` (or your router's label) so aliases do not send chat there by accident.

### STT / TTS behind llama-swap — why metadata matters
**audiocpp**, **whisper-server**, etc. are separate binaries. Chat completions against them fail or behave oddly unless the router knows modality:

```yaml
checkEndpoint: /health   # or /v1/models for some image servers
useModelName: <upstream-id>   # when the swap key != what the server reports
capabilities:
  in: [audio]    # STT
  out: [text]
# TTS: in: [text], out: [audio]
```

**Why share a GPU group carefully:** loading a 35B chat MoE unloads STT/TTS until the next call pays cold start. Short `ttl` on bursty media models is fine; the cost is that latency spike. MoE/MTP/KV flags belong on llama-server, not on audiocpp.

### MoE, MTP, KV quant — why they interact
MoE and multi-token prediction (MTP / `--spec-type draft-mtp` class flags) are **independent knobs**. Stronger hardware can run more of them together; weaker hardware cannot. The failure mode to watch is **prefill**, not a polite soft degrade.

**Why MoE works the way it does**
- Speed ≈ active experts; **VRAM ≈ all experts** unless offloaded (`--n-cpu-moe` / `--cpu-moe` / `--fit`).
- `--moe-cache-mib` (llama.cpp ~1.2.x): reuses prefill-sized buffers as an expert cache during **generation**—faster decode, more idle VRAM. When spill starts on a small card, lower moe-cache **before** gutting context. On a large card, a bigger cache is often a free win—still measure.
- Expert offload is normal on ~10 GB (slower but correct). **WDDM spill** is different: dedicated full + shared climbing + PCIe screaming + dead tok/s.

**Why MTP is not "free speed"**
- MTP speeds **decode** via draft heads. Prefill still costs full prompt time.
- Modern builds share draft/main compute buffers; large `-ub` + MTP often needs more VRAM than MTP alone. Older builds could destroy prefill when MTP was on—after any upgrade, remeasure **prefill and decode separately**.
- MTP only applies when the GGUF has draft/MTP heads. It does nothing useful on decision/STT/TTS/image backends.

**Why "MTP + KV q4 together" is a common trap on tight cards:** KV `q4` buys longer context; MTP buys draft buffers. Together with MoE under WDDM they often stall prefill or fail load. On a 24–48 GB card the same combo can be excellent. Change **one** of MTP / `-ctk/-ctv` / `-ub` / moe-cache per trial.

**Why "context/experts spilled but MTP will keep prefill fine" is wrong:** spill and undersized shared/draft buffers show up as collapsed prefill, hangs, or load failure. MTP does not shield prefill. If something spilled, fix memory pressure first; then decide whether MTP still fits.

**Practical order:** baseline MoE chat without MTP → measure long prefill → add MTP only if decode is the bottleneck and buffers fit → prefer KV `q8_0` until you need the context that only `q4_0` unlocks and prefill stays healthy.

### LoRA adapters at serve time — why and how
LoRA is a small adapter on top of a base GGUF. llama.cpp loads it with `--lora path.gguf` (optional scale). Useful when you want a domain behaviour (code style, persona, tool format) **without** merging a new full quant for every experiment.

**Why base + `--lora` instead of always merging:** A/B is cheap—same base file, swap only the adapter; roll back by removing `--lora`. Merge when you need a single redistributable GGUF or when the runner cannot load adapters.

**Why compatibility matters:** the adapter must match the **same architecture and base revision** it was trained on (including MoE layout). Wrong base → load error or silent garbage. Convert/train adapters to a format your llama.cpp build understands; smoke a short prompt after attach.

**Why VRAM grows a little:** adapter weights sit in memory with the base. On a full ~10 GB MoE that margin matters; on a large card it is usually noise. Still measure after attach (especially with mmproj / MTP / large `-ub`).

**llama-swap pattern:** either (a) one model entry with `--lora` baked into `cmd`, or (b) two entries (base vs base+lora) sharing weights path so clients pick by `model` id. Aliases like `*-lora` help routers. Do not assume every frontend knows how to pass adapter ids—many only send the swap model name.

**With MoE + long context:** attach LoRA **after** the base profile already prefills healthily. Adding LoRA and MTP and KV `q4` in one edit hides which knob broke prefill.

Training/merging details: skill `fine-tuning-and-model-modification`.

### llama-swap: groups, TTL, capabilities
- On tight VRAM, one GPU-heavy LLM at a time via `groups:` + `swap: true` (optional `exclusive: true`). On large VRAM you can keep more residents—still watch total idle footprint.
- `ttl` / `globalTTL` unloads idle models and **drops KV cache**; next long request pays full prefill. Match TTL to how hot sessions stay.

### Headroom-style proxies and timeouts
- Set proxy request timeout above measured worst-case prefill for the longest prompt you care about, and below client hang limits.
- Log proxy and upstream separately when debugging "random slow" requests.

## Sources
- llama.cpp: https://github.com/ggml-org/llama.cpp
- llama-server README: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- llama.cpp quantize README: https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md
- llama.cpp imatrix: https://github.com/ggml-org/llama.cpp/blob/master/tools/imatrix/README.md
- llama.cpp function calling: https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md
- llama.cpp issue #33743: https://github.com/ggml-org/llama.cpp/issues/33743
- llama-swap: https://github.com/mostlygeek/llama-swap ; config example: https://github.com/mostlygeek/llama-swap/blob/main/docs/config.example.yaml
- Ollama OpenAI compatibility: https://docs.ollama.com/api/openai-compatibility ; KV cache FAQ: https://docs.ollama.com/faq
- LM Studio server: https://lmstudio.ai/docs/developer/core/server
- vLLM OpenAI-compatible server: https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/
- Quantization formats overview: https://d-central.tech/llm-quantization-formats/
- Lost in the Middle: https://arxiv.org/abs/2307.03172 ; RULER: https://arxiv.org/abs/2404.06654
- Qwen3-8B model card: https://huggingface.co/Qwen/Qwen3-8B
- Hugging Face CLI: https://huggingface.co/docs/huggingface_hub/en/guides/cli
