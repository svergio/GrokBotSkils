---
name: model-and-dataset-search
description: >-
  Use when the user asks how to find, compare or download models or datasets:
  Hugging Face search and filters, GGUF variants, fine-tunes, model cards,
  licenses, gated repos, hf CLI/API, or alternatives such as ModelScope, Ollama,
  LM Studio, Kaggle, Civitai, GitHub releases, OpenRouter and leaderboards.
---
# Model and dataset search

## Freshness and evidence rules
- Service statuses below were checked in December 2026. Catalogs, leaderboards and APIs change; re-check before recommending.
- Benchmark numbers on model cards and leaderboards are reported by authors or third parties; verify on the user's tasks.
- Memory estimates for running a model are estimates; measure on the user's hardware.
- Check licenses before commercial use or redistribution.

## What to ask first
1. Task (chat, code, tools, Russian, vision, embeddings, image generation), language, quality vs speed.
2. Hardware: VRAM/RAM, OS; or hosted API acceptable?
3. Format needed: safetensors for training, GGUF for llama.cpp/Ollama/LM Studio, other quant formats.
4. License constraints (commercial use, derivatives).
5. For datasets: task, language, size, license, format.

## Hugging Face Hub
- Model search: https://huggingface.co/models with filters for task (text-generation, etc.), library (transformers, gguf, safetensors, sentence-transformers, diffusers...), language, license, and other tags; sort by trending, downloads, likes, recently updated/created. Datasets: https://huggingface.co/datasets with similar filters (task, language, size, license, modality). Docs: https://huggingface.co/docs/hub/en/models-the-hub
- GGUF: filter by library `gguf` (https://huggingface.co/models?library=gguf). Community quantizers publish GGUF versions of popular models; check who quantized, the source model revision, imatrix use, and file sizes.
- Model tree: model pages list fine-tunes, adapters, merges and quantizations derived from a base model ("model tree"/finetunes view). Useful to find GGUF or domain fine-tunes of a chosen base. ⚠️ Exact UI labels change.
- Collections and Spaces: curated collections; community leaderboards and demos run as Spaces (https://huggingface.co/spaces).
- Trending reflects community attention, not quality.

## Reading model cards critically
- Check: base model and lineage, architecture, parameter count (total/active for MoE), context length, training data description, intended use and limitations, license, evaluation setup.
- Benchmarks: look for the evaluation harness, prompts, few-shot settings and comparison models; treat as authors' claims.
- "Uncensored"/abliterated fine-tunes: check whether they are SFT or ablation, and whether quality regressed.
- Look at files: config.json (architecture), tokenizer files, chat template (tokenizer_config or chat_template file), safetensors index, quant files.
- Community tab and discussions may report issues.
- Beware reuploads: prefer original authors or reputable quantizers; check for malware risks in repos with custom code (`trust_remote_code`) or pickle files; prefer safetensors.
- Model card docs: https://huggingface.co/docs/hub/en/model-cards

## Licenses and gated repos
- Common licenses: Apache 2.0, MIT (permissive); custom licenses with usage restrictions or user thresholds; non-commercial licenses. Datasets have their own licenses.
- Gated models require an access request (sometimes with license acceptance); access is granted to individual users: https://huggingface.co/docs/hub/en/models-gated
- Record license and source revision for every downloaded model.

## hf CLI and API
- CLI (from `huggingface_hub`): `hf download ORG/REPO [FILE ...] --local-dir DIR`, with `--include` patterns for shards or specific quants; `hf auth login` for gated/private repos. Guide: https://huggingface.co/docs/huggingface_hub/en/guides/cli
- Python: `huggingface_hub` functions such as `list_models`, `model_info`, `HfApi`, `hf_hub_download`, `snapshot_download`.
- HTTP API: `https://huggingface.co/api/models?search=...&filter=...&sort=downloads` and `/api/models/ORG/REPO`; datasets analogous. ⚠️ Parameter names can change; check docs.
- Never paste tokens into chat; use environment variables or local token storage.

## Alternatives and complements
- **ModelScope** (Alibaba): model and dataset hub, strong for Chinese models and some releases first published there: https://modelscope.cn/
- **Ollama library:** curated models packaged for Ollama with tags for sizes/quants: https://ollama.com/library
- **LM Studio model catalog:** searchable catalog, often links HF GGUF repos: https://lmstudio.ai/models
- **Kaggle Models:** model repository with variants, notebooks: https://www.kaggle.com/models
- **Civitai:** community hub mainly for image-generation models, LoRAs and checkpoints: https://civitai.com/
- **GitHub releases:** some projects publish weights or GGUF files as release assets; check official orgs.
- **OpenRouter:** catalog of hosted models from many providers with pricing and context info; useful to compare API models: https://openrouter.ai/models

## Leaderboards
- **Arena (formerly LMArena):** crowdsourced human preference rankings across categories: https://arena.ai/leaderboard. Top ranks often have overlapping confidence intervals.
- **Open LLM Leaderboard (HF):** retired in March 2025 because benchmarks became obsolete; results remain as archived datasets: https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard/discussions/1135. Community leaderboards on HF Spaces continue.
- **Artificial Analysis:** independent comparisons of quality, speed and price: https://artificialanalysis.ai/leaderboards/models
- **Epoch AI benchmarks:** https://epoch.ai/benchmarks
- **Domain leaderboards:** e.g. MTEB for embeddings, Russian-language benchmarks, code benchmarks. ⚠️ Verify current URLs.
- Leaderboard caveats: contamination, prompt sensitivity, benchmark saturation, style bias in human votes.

## Workflow for recommending a model
1. Define constraints (task, hardware, license, format).
2. Shortlist from official releases and reputable fine-tunes/quants; check model cards and lineage.
3. Check leaderboards only as a rough signal.
4. Pick a quant that fits, then measure speed and memory on the user's hardware.
5. Evaluate on the user's own prompts/tasks, including the target language.

## Sources
- HF Model Hub: https://huggingface.co/docs/hub/en/models-the-hub
- HF model cards: https://huggingface.co/docs/hub/en/model-cards
- HF gated models: https://huggingface.co/docs/hub/en/models-gated
- HF CLI: https://huggingface.co/docs/huggingface_hub/en/guides/cli
- ModelScope: https://modelscope.cn/
- Ollama library: https://ollama.com/library
- LM Studio models: https://lmstudio.ai/models
- Kaggle Models: https://www.kaggle.com/models
- Civitai: https://civitai.com/
- OpenRouter models: https://openrouter.ai/models
- Arena leaderboard: https://arena.ai/leaderboard
- Open LLM Leaderboard retirement: https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard/discussions/1135
- Artificial Analysis: https://artificialanalysis.ai/leaderboards/models
- Epoch AI benchmarks: https://epoch.ai/benchmarks
