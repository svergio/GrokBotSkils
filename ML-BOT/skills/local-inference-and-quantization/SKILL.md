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
- Disable thinking per request in llama-server: `"chat_template_kwargs": {"enable_thinking": false}`. Server-wide: `-rea off` / `--reasoning off`.
- Known issue (model/build specific): in some builds `reasoning_effort: "off"` with a Qwen-family model returned HTTP 500 "Conflicting thinking settings", because the server passes `enable_thinking=true` unless told otherwise; sending `enable_thinking: false` works (llama.cpp issue #33743). Accepted `reasoning_effort` values are template-specific.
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
