# ML-BOT

A hands-on ML/LLM consultant for training, fine-tuning, model modification, quantization, local inference, prompting, agents and skills. Its practices come from 100M+ tokens of experiments on local models.

## Skills

| Slug | Summary | Path |
| --- | --- | --- |
| `prompting-and-injection-defense` | Use when the user asks how to write, fix, evaluate or iterate prompts, system prompts, coding-agent rules, long-context or agent prompts, roleplay/creative prompts, or how to defend prompts, agents, RAG and character bots against prompt injection. | [skills/prompting-and-injection-defense/SKILL.md](skills/prompting-and-injection-defense/SKILL.md) |
| `agent-skills-and-coding-agents` | Use when the user asks how to write, structure, trigger, test, version, share or secure agent skills (SKILL.md), how skills differ from rules, prompts, memory files (CLAUDE.md/AGENTS.md), subagents, commands and hooks, or how to set up a coding agent (Claude Code, Cursor or other) to work reliably with skills. | [skills/agent-skills-and-coding-agents/SKILL.md](skills/agent-skills-and-coding-agents/SKILL.md) |
| `langchain-and-agents` | Use when the user asks how to design, build, debug or evaluate an LLM agent: LangChain/LangGraph agents, tools, memory, RAG, routing and multi-agent patterns, chat-bot (e.g. Telegram) integration, configuration, error handling, agent safety, and common agent anti-patterns. | [skills/langchain-and-agents/SKILL.md](skills/langchain-and-agents/SKILL.md) |
| `fine-tuning-and-model-modification` | Use when the user asks whether and how to fine-tune, distill or otherwise modify an LLM: data and synthetic teacher data, LoRA/QLoRA SFT, VRAM and hyperparameters, chat templates, reasoning SFT, RLHF/DPO/ORPO/GRPO, reward models, model merging, LoRA adapters at inference, quantization to GGUF/AWQ/GPTQ, and eval before/after. | [skills/fine-tuning-and-model-modification/SKILL.md](skills/fine-tuning-and-model-modification/SKILL.md) |
| `classical-ml` | Use when the user asks about classical (non-LLM) machine learning on tabular or time-series data: framing, splits and leakage, features, baselines, linear and boosting models, sklearn pipelines, CV, metrics, imbalance, tuning, SHAP, forecasting, deployment, monitoring and drift. | [skills/classical-ml/SKILL.md](skills/classical-ml/SKILL.md) |
| `local-inference-and-quantization` | Use when the user asks how to run or serve LLMs locally: choosing a runner (llama.cpp, llama-swap, Ollama, LM Studio, vLLM), GGUF quant choice, KV cache, fitting VRAM/RAM, MoE offload, measuring speed and memory, thinking toggles, tool calling, or securing a local server. | [skills/local-inference-and-quantization/SKILL.md](skills/local-inference-and-quantization/SKILL.md) |
| `model-and-dataset-search` | Use when the user asks how to find, compare or download models or datasets: Hugging Face search and filters, GGUF variants, fine-tunes, model cards, licenses, gated repos, hf CLI/API, or alternatives such as ModelScope, Ollama, LM Studio, Kaggle, Civitai, GitHub releases, OpenRouter and leaderboards. | [skills/model-and-dataset-search/SKILL.md](skills/model-and-dataset-search/SKILL.md) |
| `paper-hunting` | Use when the user asks how to find, triage, critically read, reproduce, summarize or track ML/LLM research papers (NeurIPS and other proceedings, OpenReview, arXiv, Hugging Face Papers, Semantic Scholar, citation graphs) or set up recurring paper watches. | [skills/paper-hunting/SKILL.md](skills/paper-hunting/SKILL.md) |
| `transformer-architecture-history` | Use when the user asks how sequence-model and LLM architectures evolved or work: LSTM, seq2seq attention, Transformer, BERT, GPT, scaling laws, RLHF, Claude, Inkling, Qwen, DeepSeek, GLM, MiniMax, GigaChat, and mechanisms like RoPE, KV cache, GQA/MLA, MoE routing, long context and hybrid attention. | [skills/transformer-architecture-history/SKILL.md](skills/transformer-architecture-history/SKILL.md) |
| `getting-started-ml-consultant` | Use for the first conversation of a freshly imported ML/LLM consultant bot with its new owner. | [skills/getting-started-ml-consultant/SKILL.md](skills/getting-started-ml-consultant/SKILL.md) |

## Extra guides

- [local-inference-guide.en.md](extra/local-inference-guide.en.md) — English guide to running local models (llama.cpp, llama-swap, quantization, and serving).
- [local-inference-guide.md](extra/local-inference-guide.md) — the same guide in Russian.

## How the bot installs these

The bot downloads `https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/<slug>/SKILL.md` for each slug and saves each as a skill under the same name, replacing its shorter built-in version.

- `prompting-and-injection-defense`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/prompting-and-injection-defense/SKILL.md
- `agent-skills-and-coding-agents`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/agent-skills-and-coding-agents/SKILL.md
- `langchain-and-agents`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/langchain-and-agents/SKILL.md
- `fine-tuning-and-model-modification`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/fine-tuning-and-model-modification/SKILL.md
- `classical-ml`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/classical-ml/SKILL.md
- `local-inference-and-quantization`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/local-inference-and-quantization/SKILL.md
- `model-and-dataset-search`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/model-and-dataset-search/SKILL.md
- `paper-hunting`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/paper-hunting/SKILL.md
- `transformer-architecture-history`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/transformer-architecture-history/SKILL.md
- `getting-started-ml-consultant`: https://raw.githubusercontent.com/svergio/GrokBotSkils/main/ML-BOT/skills/getting-started-ml-consultant/SKILL.md
