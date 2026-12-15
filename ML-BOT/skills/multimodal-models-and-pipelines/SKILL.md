---
name: multimodal-models-and-pipelines
description: >-
  Use when the user asks how to build or run systems that mix text, images,
  documents, audio or video: vision-language models (image and video
  understanding), llama.cpp multimodal with mmproj, vLLM multimodal inputs,
  OCR and document pipelines, speech-to-speech voice agents (STT→LLM→TTS vs
  realtime models), any-to-any/omni models, orchestration (queues, routing,
  tool calls to image/audio models), multimodal evaluation, and latency budgets.
---
# Multimodal models and pipelines

## Evidence and freshness
- Checked against llama.cpp, vLLM, model-card and vendor docs on 2026-12-16. Supported-model lists and flags change every few weeks; re-check before recommending a specific model.
- Benchmark scores and "understands 1-hour videos" style claims are from model authors.
- **Measure on the user's hardware and data.** Image and video inputs add many tokens and memory; any "fits" claim is an untested estimate until a real image/video at the target resolution was run and memory watched.

## Ask first
1. Inputs and outputs: images, scans/PDFs, screenshots, video, audio in? Text, JSON, audio, images out?
2. Volume and latency: one interactive user, a voice conversation, or batch of 100k pages?
3. Local or API? Hardware if local.
4. Accuracy needs: approximate description vs exact numbers/tables/legal text.
5. Privacy: can documents/audio leave the machine?

## Vision-language models (VLMs)
- A VLM = vision encoder + projector + LLM. Images become visual tokens; more pixels → more tokens → more prefill time and KV memory.
- Many models use dynamic resolution (e.g. Qwen2.5-VL processes images at variable resolution and samples video at dynamic FPS). Cap max pixels / frames to control cost; raise them only when small text matters.
- Capabilities to check per card: OCR quality, multiple images per prompt, grounding (boxes/points), video length, structured output, tool calling, languages.
- Video: sample frames (e.g. 1–2 fps for long videos, more for fast action); long videos multiply tokens fast. Consider scene detection + per-scene captions + text search instead of feeding the whole video.

## llama.cpp multimodal (libmtmd)
- Supported in `llama-server` (OpenAI-compatible `/chat/completions` with image/audio parts), `llama-cli` and `llama-mtmd-cli`.
- Two files: the text model GGUF and a **multimodal projector** (`--mmproj file.gguf`). With `-hf` on a supported repo the mmproj downloads automatically; `--no-mmproj` disables it; `--no-mmproj-offload` keeps the projector off the GPU.
- The mmproj must match the exact base model; a mismatched projector gives garbage or crashes.
- Docs list pre-quantized vision models (Gemma 3/4, Qwen2/2.5-VL, InternVL, Pixtral, Mistral Small 3.1, SmolVLM, Llama 4 Scout, Moondream), audio models (Ultravox, Voxtral, Qwen3-ASR) and mixed-modality models (Qwen2.5-Omni, Qwen3-Omni, Gemma 4 E-series). Some need a larger context, e.g. `-c 8192`.
- OCR-specialized models need their specific prompt format; the docs link per-model PRs.
- In a multi-model swapper, the projector adds memory on top of the LLM; account for it when grouping models.

## vLLM multimodal
- OpenAI-compatible server accepts `image_url` (and video/audio for supported models); offline API accepts URLs, PIL images or precomputed embeddings.
- `--limit-mm-per-prompt` caps items per request (and setting image/video to 0 runs a VLM text-only, freeing memory).
- Use the model's own chat template; prompt formats differ per model.

## OCR and document pipelines
Pick by document type:
- **Born-digital PDFs**: extract the text layer first (no OCR needed); fall back to OCR only for image pages.
- **Layout-aware converters**: Docling parses PDF, DOCX, PPTX, XLSX, HTML, images, audio and more into a unified document model with layout, reading order, tables, code and formulas; exports Markdown/JSON for RAG.
- **VLM OCR**: olmOCR (AllenAI) converts PDFs/images to clean Markdown with tables, equations and handwriting; based on a 7B VLM (needs a GPU); README claims under $200 per million pages. Other OCR VLMs exist (see llama.cpp docs list); check languages.
- **Classic OCR** (Tesseract-style engines) still wins on speed for clean scans; weak on complex layouts.

Pipeline pattern:
1. Classify pages (text layer? scanned? tables? handwriting?).
2. Route: text extraction / layout converter / VLM OCR.
3. Normalize to Markdown or JSON with page numbers and bounding info.
4. Validate: numbers sum, dates parse, required fields present; flag low-confidence pages for human review.
5. Chunk and index for RAG, keeping page references for citations.
Never trust a VLM's transcription of numbers in contracts or invoices without validation; VLMs can "fix" or invent digits.

## Speech-to-speech (voice agents)
**Chained (cascade): STT → LLM → TTS**
- Pros: pick best components, inspect text at each step, works with any LLM and local models, easy logging and guardrails.
- Cons: latency adds up; prosody and emotion are lost in text.
- Key techniques: voice activity detection and end-of-turn detection; streaming STT partials; start LLM on final transcript; stream LLM tokens; send TTS sentence by sentence; support barge-in (stop TTS when the user talks).
- Frameworks: Pipecat (open-source Python framework for real-time voice and multimodal agents: transports, STT/LLM/TTS services, pipelines, multi-agent handoff).

**Realtime / native speech models**
- e.g. OpenAI Realtime API: the model works directly with audio, keeps conversation state, calls tools; aimed at barge-in, low first-audio latency and natural turn-taking. Browser flow: your server mints an ephemeral client secret; the client connects (WebRTC) with it, never with your main API key.
- Pros: lowest latency, natural voice. Cons: vendor lock-in, less control and inspection, audio-token pricing.

**Local omni models** (e.g. Qwen-Omni, Gemma 4 E-series in llama.cpp) accept audio and images as input; output speech support varies by runtime—check before planning.

### Latency budget (illustrative, not measured)
For a "feels responsive" voice reply, many teams target roughly ≤1 s from end of user speech to first audio (unverified rule of thumb). Budget it explicitly:
- end-of-turn detection: 200–500 ms
- STT finalization: 100–300 ms
- LLM time to first token (prefill!): 200–800 ms
- TTS first chunk: 100–300 ms
- network both ways
Measure each stage with timestamps in logs; the biggest local offender is usually prefill of a long system prompt + history → keep it short and cached.

## Orchestration patterns
- **Router**: a cheap classifier (rules or a small model) decides which model/tool handles a request (text LLM, VLM, OCR, image generator, TTS).
- **Tool calls to media models**: the LLM calls `generate_image(prompt, size)`, `transcribe(file_id)`, `speak(text, voice)`; tools return file IDs/URLs, not raw base64 blobs in the context.
- **Queues for heavy jobs**: image/video generation and batch OCR go to a job queue (with job ID, status, retries, timeouts); the chat returns immediately with "working on it" and polls or gets a callback.
- **One GPU, many models**: serialize heavy jobs, use a model swapper or separate processes with idle unload; expect swap time (seconds to minutes) on the first request.
- **Artifacts**: store media in object storage or a files directory with IDs; pass IDs between steps; record which model/version produced each artifact.
- **Safety**: images and audio can carry prompt injection (text in images, spoken instructions); treat extracted text as untrusted data, same as web content.

## Evaluation
- Public: MMMU (11.5K college-level multimodal questions across 30 subjects; MMMU-Pro is a harder variant), plus OCR/document benchmarks such as olmOCR-Bench. Useful for shortlisting, not for your domain.
- Your own set: 50–200 real images/pages/clips with expected fields or answers; score field-level accuracy, WER for speech, latency P50/P95.
- For generated media, combine automatic checks (resolution, duration, safety filter) with blind human ratings; LLM/VLM judges have the same biases as text judges.
- Re-run the eval when you change resolution caps, frame sampling, quant or projector.

## Common pitfalls
- Wrong or missing mmproj; text model works, images ignored or garbled.
- Feeding full-resolution photos or every video frame: slow prefill, OOM.
- Trusting VLM OCR for numbers without validation.
- Voice agent with no barge-in or no end-of-turn detection: talks over users or waits too long.
- Putting a main API key in a browser client instead of an ephemeral token.
- Shipping base64 media inside the chat history (token explosion, cache misses).
- Assuming an "omni" model can also *speak* in your runtime.

## Sources
- llama.cpp multimodal docs: https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md
- llama-server README: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- vLLM multimodal inputs: https://docs.vllm.ai/en/latest/features/multimodal_inputs.html
- Qwen2.5-VL-7B-Instruct card: https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct
- Docling: https://github.com/docling-project/docling
- olmOCR: https://github.com/allenai/olmocr
- Pipecat: https://github.com/pipecat-ai/pipecat
- OpenAI Realtime API guide: https://platform.openai.com/docs/guides/realtime
- MMMU benchmark: https://mmmu-benchmark.github.io/
