---
name: image-and-audio-generation
description: >-
  Use when the user asks how to generate or transcribe media with AI: local or
  API image generation (diffusion/flow models, ComfyUI, Forge,
  stable-diffusion.cpp, diffusers), LoRA and ControlNet, fitting image models
  in VRAM with GGUF/fp8/nf4 quants, text-to-speech, speech-to-text (Whisper,
  faster-whisper, whisper.cpp), music and sound-effect generation, voice
  cloning ethics, and model licenses.
---
# Image and audio generation

## Evidence and freshness
- Checked against project READMEs, model cards and vendor docs on 2026-12-16. This area moves monthly: new model families, renamed nodes, deprecated API models. Re-open the model card and tool README before recommending.
- Quality claims ("comparable to larger models", "most optimized engine") are author or vendor claims.
- Speed/VRAM tables in READMEs are measured on the authors' GPUs. **Measure on the user's hardware**: generate at the target resolution/length and watch peak VRAM and time. Any "fits in N GB" without that test is an untested estimate.

## Ask first
1. Image, video, speech (TTS), transcription (STT), music or sound effects?
2. Local or API? If local: GPU model and VRAM, system RAM, OS, disk space.
3. Commercial use? Whose voice or likeness? (Decides license and consent questions.)
4. Quality bar and speed bar: preview drafts or final assets, real-time voice or offline batch?
5. Need control (pose, depth, a specific character/style) or just prompts?

## Image generation: tools
- **ComfyUI**: node-graph engine, local app/portable/server, plus a local HTTP API for automation. Its README lists native support for many image families (SD 1.5, SDXL, SD3.5, Flux.1/2, Qwen Image, HiDream, Chroma and more), image editing models, video (Wan 2.x, LTX-Video, HunyuanVideo and others) and audio models. It claims it can run large models on as little as 4 GB VRAM + 8 GB RAM via weight streaming; that is a vendor claim and slow modes are slow.
- **Stable Diffusion WebUI Forge**: A1111-style web UI with better resource management; simpler than node graphs for prompt-and-click work.
- **stable-diffusion.cpp**: pure C/C++ inference (SD, Flux, Wan and many newer models), GGUF weights, has a server with OpenAI-style and A1111-style APIs. README warns the API and CLI change frequently.
- **diffusers (Python)**: library route for scripts and services; supports pipeline-level quantization (below).
- **audiocpp / whisper-server** (and similar): small OpenAI-style or task-specific HTTP servers for STT/TTS. When they sit behind **llama-swap** with LLMs on one GPU:
  - Declare **`capabilities`** (`STT`: `in: [audio]`, `out: [text]`; `TTS`: `in: [text]`, `out: [audio]`), `checkEndpoint` (`/health` or `/`), and `useModelName` if the upstream id differs from the swap key—so routers send the right modality.
  - Why not chat completions or llama.cpp MoE/MTP/KV flags here: different binary and API surface; those flags only apply to `llama-server`.
  - Same `groups` / `ttl` as LLMs: loading a big chat MoE **unloads** STT/TTS until the next call pays cold start. On a larger GPU you can keep media resident; on a shared small GPU, measure the swap latency if agents alternate "think → speak → listen".
- **APIs**: hosted image models avoid VRAM limits; compare price per image, resolution, editing support, content policy and output license in the provider's current docs.

## Model families and licenses (check each card)
- License is per model, sometimes per variant. Example: FLUX.1 [schnell] is Apache-2.0, few-step (1–4 steps), usable commercially; FLUX.1 [dev] is under the FLUX.1 [dev] Non-Commercial License for the weights, while its card says generated outputs can be used for personal, scientific and commercial purposes as that license describes. Read the license text, not a summary.
- "Open weights" ≠ open source ≠ commercial use. Some licenses add revenue thresholds or usage restrictions.
- LoRAs and fine-tunes inherit the base model's license terms and may add their own.

## Fitting image models in memory
- Memory = diffusion transformer/UNet + text encoder(s) (large T5-style encoders can be several GB) + VAE + activations at the chosen resolution and batch.
- **Quantization options**:
  - GGUF for image models (ComfyUI-GGUF custom nodes; stable-diffusion.cpp natively). ComfyUI-GGUF notes transformer/DiT models such as Flux tolerate quantization much better than conv UNets; it also loads quantized T5 encoders.
  - diffusers `PipelineQuantizationConfig` backends: `bitsandbytes_4bit` (nf4), `bitsandbytes_8bit`, `gguf`, `quanto`, `torchao`. Quantize the heavy components (transformer, big text encoder) and leave small ones.
  - fp8 checkpoints: about half of bf16 size; speed depends on GPU support for fp8.
- Offloading (model CPU offload, sequential offload, ComfyUI low-VRAM modes) trades speed for memory.
- Lower quant = more artifacts in fine detail and text rendering; compare same seed and prompt side by side.
- Rough tiers below are **unverified orientation only**, not guarantees: ~6–8 GB VRAM → SD 1.5/SDXL comfortable, big DiT models only quantized/offloaded; ~12–16 GB → SDXL with ControlNet, mid-size DiT at fp8/Q8; 24 GB+ → big DiT at higher precision, video models with care. Test at the target resolution.

## Control and customization
- **LoRA**: small adapter for a style, character or concept. Train on 20–100 curated, captioned images (community rule of thumb, unverified); watch overfitting (same pose/background everywhere). Mixing several LoRAs needs lower weights.
- **ControlNet / adapters**: condition on pose, depth, edges, segmentation or a reference image. Must match the base model family.
- **Image editing models** (instruction editing, inpainting) are often better than prompt-only regeneration for fixes.
- Reproducibility: save seed, sampler, scheduler, steps, CFG/guidance, resolution, model hashes; ComfyUI embeds the workflow in PNG metadata (strip metadata before public posting if it reveals paths or prompts you don't want to share).

## Speech-to-text (STT)
- **Whisper family** (tiny → large-v3, large-v3-turbo; distil variants): multilingual, robust; large models are slower.
- **faster-whisper** (CTranslate2): README claims up to 4x faster than openai/whisper at the same accuracy with less memory; its own benchmark (large-v2, GPU) shows int8 cutting VRAM from ~4.5 GB to ~2.9 GB and batched mode cutting time a lot. Supports VAD filtering to skip silence.
- **whisper.cpp**: C/C++ port, CPU and many GPU backends, integer quantization, VAD, mobile; good for edge devices and servers without Python.
- Newer ASR models also run in llama.cpp's multimodal stack (e.g. Qwen3-ASR, Voxtral) per its multimodal docs; check quality on your language.
- Evaluate with WER/CER on your own recordings (accents, noise, domain words); add a custom vocabulary/prompt for names; check timestamps if you need subtitles.

## Text-to-speech (TTS)
- **Kokoro-82M**: 82M-parameter open-weight TTS, Apache-licensed weights; fast and light. Limited voice set; no cloning.
- **Chatterbox** (Resemble AI): MIT code, multilingual, zero-shot cloning from a reference clip, exaggeration/cfg controls. Its README now says the repo is **archived and unmaintained**; expect no fixes.
- **F5-TTS**: flow-matching TTS with zero-shot cloning and finetuning tools. Weights license not verified here; check the model card before commercial use.
- **API TTS**: OpenAI's `tts-1`, `tts-1-hd` and `gpt-4o-mini-tts` are deprecated and shut down on 2027-01-06 per its docs; migration is to a Realtime API model. OpenAI usage policy requires telling end users the voice is AI-generated. Other vendors: compare price per character, latency to first audio, streaming, languages, cloning policy.
- For voice agents, latency to first audio chunk matters more than total time: pick a streaming TTS and split text at sentence boundaries.

## Music and sound effects
- **Stable Audio Open 1.0**: text to stereo audio up to 47 s at 44.1 kHz; good for loops and SFX. Commercial use goes through Stability's license page.
- **ACE-Step**: open music generation with lyrics; README claims up to 4 minutes of music in about 20 s on an A100, and a memory-optimized mode down to ~8 GB VRAM with CPU offload. License: check the repo before commercial use (not verified here).
- ComfyUI lists further audio models (newer ACE-Step and Stable Audio versions and others); quality and licenses vary widely.
- Music models may reproduce training-set material; for commercial releases check the license and avoid prompting for named artists.

## Voice cloning, likeness and ethics
- Clone only voices you own or have **explicit written consent** for; many jurisdictions treat voice and likeness as personal rights.
- Disclose synthetic voices to listeners (also a policy requirement for some APIs).
- Don't build impersonation, fraud or non-consensual sexual content; providers ban it and it may be illegal.
- Keep consent records and reference clips secured; reference audio is biometric-like data.
- Prefer models/services with watermarking or provenance options where available.

## Common pitfalls
- Picking a model by gallery images, then discovering a non-commercial license.
- Mixing components from different families (LoRA/ControlNet/VAE for SDXL on a Flux model).
- Forgetting the text encoder's memory and blaming the main model for OOM.
- Comparing quants with different seeds or samplers.
- STT on long audio without VAD: hallucinated text in silent parts.
- TTS reading raw markdown, URLs or numbers badly; normalize text first.
- Building on a deprecated API model or an archived repo without a migration plan.
- Publishing images with embedded workflow metadata containing private prompts or paths.

## Sources
- ComfyUI README: https://github.com/comfyanonymous/ComfyUI
- ComfyUI-GGUF: https://github.com/city96/ComfyUI-GGUF
- Stable Diffusion WebUI Forge: https://github.com/lllyasviel/stable-diffusion-webui-forge
- stable-diffusion.cpp: https://github.com/leejet/stable-diffusion.cpp
- diffusers quantization overview: https://huggingface.co/docs/diffusers/main/en/quantization/overview
- FLUX.1 [dev] card: https://huggingface.co/black-forest-labs/FLUX.1-dev
- FLUX.1 [schnell] card: https://huggingface.co/black-forest-labs/FLUX.1-schnell
- faster-whisper: https://github.com/SYSTRAN/faster-whisper
- whisper.cpp: https://github.com/ggml-org/whisper.cpp
- llama.cpp multimodal docs (ASR models): https://github.com/ggml-org/llama.cpp/blob/master/docs/multimodal.md
- Kokoro-82M: https://huggingface.co/hexgrad/Kokoro-82M
- Chatterbox: https://github.com/resemble-ai/chatterbox
- F5-TTS: https://github.com/SWivid/F5-TTS
- OpenAI text to speech: https://platform.openai.com/docs/guides/text-to-speech
- Stable Audio Open 1.0: https://huggingface.co/stabilityai/stable-audio-open-1.0
- ACE-Step: https://github.com/ace-step/ACE-Step
