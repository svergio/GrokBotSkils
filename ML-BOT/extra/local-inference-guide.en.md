# Running LLMs Locally: A Practical Guide

This guide explains how to run open-weight models (GGUF files) on your own hardware using standard, widely used tools. **You don't need a custom-built chat UI.** A stock runner (llama.cpp, llama-swap, Ollama, LM Studio) plus a stock frontend (the built-in llama-server chat, Open WebUI, SillyTavern, LM Studio's chat) will load and run any GGUF as-is, including community fine-tunes and abliterated/uncensored models. The frontend just sends your messages to the model and shows the reply; whatever the model answers is the model's own behaviour.

All commands use placeholders: `/models/model.gguf`, `YOUR_API_KEY`, `ORG/REPO`. Replace them with your own values.

---

## 1. Picking a runner

A *runner* loads the model and serves it, usually through an OpenAI-compatible HTTP API (`/v1/chat/completions`).

| Runner | What it is | Best for |
|---|---|---|
| **llama.cpp** (`llama-server`) | C/C++ inference engine for GGUF, with an OpenAI-compatible server and a built-in chat app ("Llama Chat"). | Maximum control over memory, offloading, KV cache and templates. The base for most other tools. |
| **llama-swap** | A small proxy in front of `llama-server` (or any OpenAI-compatible server). Starts and swaps models on demand based on the `model` field in the request, configured in one `config.yaml`. | Running several models on one machine and switching between them automatically. |
| **Ollama** | Easy installer and model catalog; serves an OpenAI-compatible API on port 11434 (`http://localhost:11434/v1`). | Quick start with minimal configuration. |
| **LM Studio** | Desktop GUI app with model browser, chat and a local OpenAI-compatible server (default port 1234). Works offline once models are downloaded. | People who prefer a GUI. |
| **vLLM** | High-throughput server, mainly for GPUs with lots of VRAM and many concurrent users. | Servers and multi-user deployments, not typical single-GPU desktops. |

Docs: [llama.cpp](https://github.com/ggml-org/llama.cpp), [llama-server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md), [llama-swap](https://github.com/mostlygeek/llama-swap), [Ollama OpenAI compatibility](https://docs.ollama.com/api/openai-compatibility), [LM Studio server](https://lmstudio.ai/docs/developer/core/server), [LM Studio offline](https://lmstudio.ai/docs/app/offline), [vLLM OpenAI-compatible server](https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/).

### llama.cpp basics

```bash
llama-server -m /models/model.gguf --port 8080 -ngl 99 -c 8192
```

- `-m` model file, `-ngl` layers offloaded to the GPU (`99`/`all` = everything that fits), `-c` context size.
- Note: the current llama-server README lists the default port as **9931** and the default host as `127.0.0.1`. Set `--port` explicitly so you know where it listens.
- Newer llama.cpp versions also ship a unified `llama serve` command.

### llama-swap basics

llama-swap reads `config.yaml`, starts the right backend when a request names a model, and swaps models in and out. Useful options (see [config.example.yaml](https://github.com/mostlygeek/llama-swap/blob/main/docs/config.example.yaml)):

- `ttl`: unload a model after N seconds of inactivity (`0` = never unload).
- `groups`: control which models can be loaded at the same time. `swap: true` = only one member of the group runs at once; `exclusive: true` = loading this group unloads other groups; `persistent: true` = other groups can't unload this one.
- `apiKeys`: require an API key (see section 7). By default llama-swap does **not** check authorization.
- `${env.VAR}` macros let you keep secrets and paths out of the config.
- Web UI at `/ui/`.

**Rule of thumb:** one model, simple use → llama.cpp, Ollama or LM Studio. Several models on one GPU → llama-swap in front of llama-server. Many users on a big GPU → vLLM.

---

## 2. Frontends that don't add filters

Any of these connects to an OpenAI-compatible endpoint and displays what the model returns:

- **Built-in llama-server chat ("Llama Chat")**: enabled by default (`--ui` / `--no-ui`). Open `http://127.0.0.1:8080/` in a browser. Nothing else to install.
- **llama-swap UI** at `/ui/`, which includes a Playground.
- **Open WebUI**: a self-hosted web UI that connects to any OpenAI-compatible server. Go to *Settings → Connections* (admin), add an OpenAI-compatible connection, set URL `http://127.0.0.1:8080/v1` (or `http://host.docker.internal:8080/v1` if Open WebUI runs in Docker) and the API key if you set one. See [Open WebUI: Llama.cpp](https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-llama-cpp/). Open WebUI supports optional admin-installed [Filter functions](https://docs.openwebui.com/features/functions/); a plain install doesn't need any.
- **SillyTavern**: a chat frontend popular for roleplay; supports local backends (llama.cpp, KoboldCpp, Ollama). Its docs describe local APIs as free to use "with no content filter". See [SillyTavern API connections](https://docs.sillytavern.app/usage/api-connections/).
- **LM Studio chat**: built into the app, runs locally and works offline.

### Connecting any OpenAI-compatible client

Point the client at the server's base URL ending in `/v1` and pass the key:

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="YOUR_API_KEY")
resp = client.chat.completions.create(
    model="my-model",
    messages=[{"role": "user", "content": "Hello!"}],
)
print(resp.choices[0].message.content)
```

If the server has no key configured, clients usually still require *some* string; any placeholder works. The model name must match the ID the server reports (`GET /v1/models`); with llama-swap it is the key from `models:` in `config.yaml`.

---

## 3. Choosing quants and fitting VRAM/RAM

### GGUF quant types

Quantization stores weights with fewer bits, making the file smaller at some cost in quality. From the [llama.cpp quantize README](https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md), for Llama-3.1-8B:

| Quant | bits/weight | size (GiB) |
|---|---:|---:|
| IQ4_XS | ~4.46 | 4.17 |
| Q4_K_M | ~4.89 | 4.58 |
| Q6_K | ~6.56 | 6.14 |
| Q8_0 | ~8.50 | 7.95 |
| F16 | 16 | 14.96 |

- **Q4_K_M**: the usual default balance of size and quality.
- **IQ4_XS**: an "importance-matrix" quant, a bit smaller than Q4_K_M; handy when you're just short on VRAM.
- **Q8_0**: close to full quality, roughly twice the size of 4-bit.
- Sizes scale roughly with parameter count, but the exact file size is on the model page; check it.

### Fitting into memory

Total memory ≈ model weights + KV cache (grows with context) + overhead (compute buffers, etc.).

- `-ngl 99` puts as many layers as possible on the GPU. Layers that don't fit stay on the CPU and are slower.
- **MoE models** (Mixture of Experts) activate only a few experts per token, so the expert weights can live in RAM while attention and shared parts stay on the GPU:
  - `--cpu-moe` (`-cmoe`): keep all expert weights in CPU RAM.
  - `--n-cpu-moe N` (`-ncmoe N`): keep expert weights of the first N layers in CPU RAM; raise N until it fits.
  - `-ot, --override-tensor <pattern>=<buffer>`: fine-grained placement of specific tensors.
  - Expect MoE + CPU offload to be slower than fully GPU-resident, but it makes large MoE models usable on smaller GPUs. Speed depends heavily on RAM bandwidth and CPU.

### Context size and KV cache quantization

- `-c N` sets the context size. Bigger context = bigger KV cache.
- `--cache-type-k` / `--cache-type-v` (`-ctk` / `-ctv`) set the KV cache type: `f16` (default), `q8_0`, `q4_0`, and others.
- Quantized KV cache needs Flash Attention; llama.cpp's `-fa` defaults to `auto`.
- Trade-off (from the [Ollama FAQ](https://docs.ollama.com/faq), which uses the same cache types): `q8_0` uses about half the memory of `f16` with very small precision loss; `q4_0` about a quarter, with a small-to-medium loss that may be more noticeable at long contexts. Impact depends on the model and task.

```bash
llama-server -m /models/model.gguf --port 8080 -ngl 99 -c 32768 \
  -fa on -ctk q8_0 -ctv q8_0
```

### Measure, don't guess

**Any estimate from memory math is only an estimate.** Backends, drivers, compute buffers and model architecture change the real numbers. After loading, check:

- VRAM use: `nvidia-smi` (NVIDIA) or your platform's tool.
- Speed: llama-server logs prompt processing and generation speed, and API responses include a `timings` object with `predicted_per_second` (generation tokens/s).
- Whether the context you need actually fits: send a long prompt and watch memory.

Change one setting at a time and record tokens/s and VRAM.

---

## 4. Abliterated / uncensored models

- **Abliteration** is a weight-editing technique: researchers found that refusal behaviour is largely mediated by a single "refusal direction" in the model's activations; removing that direction from the weights reduces refusals without retraining. See [Labonne, "Uncensor any LLM with abliteration"](https://huggingface.co/blog/mlabonne/abliteration).
- **Fine-tuning** changes behaviour by training on data. Uncensored fine-tunes are trained on datasets that don't include refusals.
- Either way, the result is still a normal model file in the same format. llama.cpp and the other runners load it exactly like the original; no special UI is needed.
- Abliterated models **can still refuse some prompts**: the edit reduces refusal, it doesn't guarantee removal, and quality can change.
- **Chat template matters.** GGUF files carry the model's chat template in metadata, and llama-server uses it by default with the Jinja engine (`--jinja` is on by default in current builds). If a converted or merged model has a wrong or missing template, replies can be garbled or oddly formatted. Override with `--chat-template-file your-template.jinja` using the template from the original model's repo.

---

## 5. Sampling and thinking

### Sampling basics

- **temperature**: randomness. Lower (e.g. 0.2–0.6) = more focused and deterministic; higher = more varied. llama.cpp default: 0.8.
- **top_p**: keep the smallest set of tokens whose probabilities sum to p. Default 0.95.
- **top_k**: keep only the k most likely tokens. Default 40.
- **min_p**: drop tokens whose probability is below min_p × probability of the top token. Default 0.05.
- **presence_penalty**: penalizes tokens that already appeared. Default 0.

Always check the **model card** for recommended values; they differ per model and per mode.

### Thinking models (model-specific: Qwen family)

Qwen3-style models think by default. Qwen's model card recommends, for thinking mode, temperature 0.6, top_p 0.95, top_k 20, and **not** greedy decoding; for non-thinking mode, temperature 0.7, top_p 0.8, top_k 20. See [Qwen3-8B model card](https://huggingface.co/Qwen/Qwen3-8B). Newer Qwen generations may differ; check their cards.

To turn thinking off per request in llama-server, use `chat_template_kwargs`:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "my-model",
    "messages": [{"role": "user", "content": "Say hi"}],
    "chat_template_kwargs": {"enable_thinking": false}
  }'
```

Server-side, `-rea off` / `--reasoning off` disables thinking for all requests.

**Known issue (model/build-specific):** in some llama.cpp builds, sending `reasoning_effort: "off"` to a Qwen4 model returns HTTP 500 ("Conflicting thinking settings: enable_thinking=true with reasoning_effort=off"), because the server always passes `enable_thinking=true` unless told otherwise. Sending `enable_thinking: false` (alone or together with `reasoning_effort: "off"`) works. See [llama.cpp issue #33743](https://github.com/ggml-org/llama.cpp/issues/33743) (open as of this writing). llama-server's own docs say `reasoning_effort: "none"` disables reasoning; which values a template accepts is template-specific.

**Coding/agent use:** keep `presence_penalty` at 0 unless the model card says otherwise. Qwen notes that higher presence_penalty can reduce endless repetitions but may cause language mixing and slightly lower performance; for code and tool calls, penalties can also distort exact repeated tokens (indentation, identifiers).

---

## 6. Tool calling locally

- llama-server supports OpenAI-style function calling using the model's Jinja chat template. Current builds enable `--jinja` by default; older builds need it explicitly.
- llama.cpp has native parsers for several tool-call formats (e.g. Hermes/Qwen 2.5 style, Llama 3.x, Mistral) and a generic fallback for unrecognized templates (log line `Chat format: Generic`). See [function-calling.md](https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md).
- If tool calls come back as plain text, the template is likely wrong or the model isn't trained for tools. Try the template from the original model with `--chat-template-file`.

Quick test:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "my-model",
    "messages": [{"role": "user", "content": "What is the weather in Paris?"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get the current weather for a city",
        "parameters": {
          "type": "object",
          "properties": {"city": {"type": "string"}},
          "required": ["city"]
        }
      }
    }]
  }'
```

Success: the response contains `tool_calls` in the assistant message (often with `finish_reason` indicating a tool call) and a call to `get_weather` with `"city": "Paris"`.

Security note: llama-server has experimental built-in tools (`--tools`, `--agent`) that can read/write files and run shell commands. Don't enable them in untrusted environments.

---

## 7. Exposing the server safely

1. **Keep it local by default.** llama-server listens on `127.0.0.1` by default. Only bind to other interfaces (`--host 0.0.0.0`) when you actually need access from other machines.
2. **Always set an API key** if the server is reachable from anywhere besides localhost:
   - llama-server: `--api-key YOUR_API_KEY` or `--api-key-file /path/to/keys.txt` (one key per line).
   - llama-swap: `apiKeys:` list in `config.yaml`, ideally via `${env.API_KEY_1}`.
   - vLLM: `--api-key`, but vLLM's docs warn that this does **not** protect every endpoint, so don't rely on it alone.
3. **Prefer a private overlay network** (ZeroTier, Tailscale, WireGuard) over public tunnels (ngrok, Cloudflare quick tunnels). Only your own devices can reach the server.
4. **Never publish** a tunnel URL together with keys: not in repos, not in issues or chats, not in CI environment variables visible to others, not in client configs committed to git.
5. **If a key or URL leaks, rotate the key** immediately and disable the tunnel. A leaked public URL plus key can be found and used by unknown clients; this has happened in practice, with outside cloud clients driving a local model.
6. **Watch the logs** for unknown IPs, unexpected user agents, and requests at odd hours. llama-swap exposes logs at `/logs` and `/logs/stream`.
7. llama-server's `--api-key` protects the API; if you also expose the web UI, check how your build handles UI authentication.

---

## 8. Minimal quickstart

### Step 1: get llama.cpp

Download prebuilt binaries from the [releases page](https://github.com/ggml-org/llama.cpp/releases) or build from source ([build guide](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md)).

### Step 2: download a GGUF with the `hf` CLI

```bash
pip install -U huggingface_hub      # provides the "hf" command
hf download ORG/REPO model-Q4_K_M.gguf --local-dir /models
```

See [Hugging Face CLI guide](https://huggingface.co/docs/huggingface_hub/en/guides/cli). For sharded models, download all parts (`--include "*Q4_K_M*"`) and point `-m` at the first shard.

### Step 3: run llama-server

```bash
llama-server -m /models/model-Q4_K_M.gguf --port 8080 \
  -ngl 99 -c 8192 --api-key YOUR_API_KEY
```

Open `http://127.0.0.1:8080/` to use the built-in chat.

### Step 4: connect Open WebUI (optional)

```bash
docker run -d -p 3000:8080 --add-host=host.docker.internal:host-gateway \
  -v open-webui:/app/backend/data -e WEBUI_SECRET_KEY=YOUR_WEBUI_SECRET \
  --name open-webui --restart always ghcr.io/open-webui/open-webui:main
```

Open `http://localhost:3000`, create the admin account, then *Settings → Connections* → add OpenAI-compatible connection: URL `http://host.docker.internal:8080/v1`, API key `YOUR_API_KEY`. (If Open WebUI runs outside Docker, use `http://127.0.0.1:8080/v1`.) See [Open WebUI quick start](https://docs.openwebui.com/getting-started/quick-start/).

### Step 5: or use llama-swap for several models

`config.yaml`:

```yaml
apiKeys:
  - "${env.API_KEY_1}"

models:
  chat-model:
    cmd: llama-server --port ${PORT} -m /models/chat-model-Q4_K_M.gguf -ngl 99 -c 8192
    ttl: 900
  code-model:
    cmd: >
      llama-server --port ${PORT} -m /models/code-model-Q4_K_M.gguf
      -ngl 99 -c 32768 -fa on -ctk q8_0 -ctv q8_0
    ttl: 900
  big-moe-model:
    cmd: >
      llama-server --port ${PORT} -m /models/big-moe-model-Q4_K_M.gguf
      -ngl 99 --n-cpu-moe 24 -c 16384
    ttl: 600

groups:
  gpu:
    swap: true
    exclusive: true
    members:
      - chat-model
      - code-model
      - big-moe-model
```

```bash
export API_KEY_1=YOUR_API_KEY
llama-swap --config /path/to/config.yaml --listen 127.0.0.1:9292
```

Then use `http://127.0.0.1:9292/v1` as the base URL and `chat-model`, `code-model` or `big-moe-model` as the model name. The `--n-cpu-moe 24` value is just an example; tune it by measuring on your hardware.

---

## Sources

- llama.cpp: https://github.com/ggml-org/llama.cpp
- llama-server README: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- llama.cpp function calling: https://github.com/ggml-org/llama.cpp/blob/master/docs/function-calling.md
- llama.cpp quantize README: https://github.com/ggml-org/llama.cpp/blob/master/tools/quantize/README.md
- llama.cpp issue #33743: https://github.com/ggml-org/llama.cpp/issues/33743
- llama-swap: https://github.com/mostlygeek/llama-swap
- llama-swap config example: https://github.com/mostlygeek/llama-swap/blob/main/docs/config.example.yaml
- Ollama OpenAI compatibility: https://docs.ollama.com/api/openai-compatibility
- Ollama FAQ (KV cache quantization): https://docs.ollama.com/faq
- LM Studio server: https://lmstudio.ai/docs/developer/core/server
- LM Studio offline: https://lmstudio.ai/docs/app/offline
- vLLM OpenAI-compatible server: https://docs.vllm.ai/en/latest/serving/online_serving/openai_compatible_server/
- Open WebUI quick start: https://docs.openwebui.com/getting-started/quick-start/
- Open WebUI + llama.cpp: https://docs.openwebui.com/getting-started/quick-start/connect-a-provider/starting-with-llama-cpp/
- SillyTavern API connections: https://docs.sillytavern.app/usage/api-connections/
- Hugging Face CLI: https://huggingface.co/docs/huggingface_hub/en/guides/cli
- Abliteration: https://huggingface.co/blog/mlabonne/abliteration
- Qwen3-8B model card: https://huggingface.co/Qwen/Qwen3-8B
