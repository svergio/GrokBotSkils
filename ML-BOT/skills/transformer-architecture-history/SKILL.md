---
name: transformer-architecture-history
description: >-
  Use when the user asks how sequence-model and LLM architectures evolved or
  work: LSTM, seq2seq attention, Transformer, BERT, GPT, scaling laws, RLHF,
  Claude, Inkling, Qwen, DeepSeek, GLM, MiniMax, GigaChat, and mechanisms like
  RoPE, KV cache, GQA/MLA, MoE routing, long context and hybrid attention.
---
# Transformer architecture history

## Freshness and evidence rules
- Written December 2026. New model generations appear monthly; re-check current tech reports and model cards on the web before describing a "latest" model.
- Benchmark numbers in tech reports and model cards are the authors' claims.
- Anything marked ⚠️ is not verified from a primary source here.
- Facts about closed models (architecture, parameter counts) are unknown unless the provider publishes them; say so rather than repeating rumours.

## 1. Before Transformers: RNN, LSTM, seq2seq, attention
- **RNN problem:** recurrent networks process tokens one by one and pass a hidden state forward. Gradients through many steps vanish or explode, so long-range dependencies are hard to learn.
- **LSTM (1997)** added a memory cell with gates (input, forget, output) that let information and gradients flow across long spans, solving much of the vanishing-gradient problem. It became the standard sequence model for speech, translation and language modelling. Source: Hochreiter & Schmidhuber, "Long Short-Term Memory", Neural Computation 9(8), 1997: https://www.bioinf.jku.at/publications/older/2604.pdf
- **Seq2seq (2014):** an encoder LSTM compresses the input sentence into one fixed vector; a decoder LSTM generates the output. The fixed vector is a bottleneck for long sentences. Source: Sutskever et al., https://arxiv.org/abs/1409.3215
- **Attention (Bahdanau et al., 2014):** instead of one fixed vector, the decoder computes a weighted sum over all encoder states at each output step, "aligning" output words to relevant input words. This removed the bottleneck and is the direct ancestor of Transformer attention. Source: https://arxiv.org/abs/1409.0473
- Remaining problem: recurrence is sequential, so training cannot be fully parallelized across time steps.

## 2. The Transformer: "Attention Is All You Need" (2017)
- Vaswani et al. removed recurrence and convolutions entirely; the model relies on self-attention, where every token attends to every other token in the sequence in parallel. Source: https://arxiv.org/abs/1706.03762
- Original design: encoder–decoder, multi-head attention, position-wise feed-forward layers, residual connections and layer normalization, sinusoidal positional encodings (attention itself is order-agnostic, so positions must be injected).
- Solved: parallelism during training and direct paths between distant tokens. Cost: attention is quadratic in sequence length.

## 3. BERT and GPT: encoder vs decoder
- **BERT (2018):** encoder-only, bidirectional. Pretrained with masked language modelling (predict masked tokens from both sides) and next-sentence prediction, then fine-tuned per task. Strong for understanding/classification; not designed for free generation. Source: Devlin et al., https://arxiv.org/abs/1810.04805
- **GPT-2 (2019):** decoder-only, causal (each token sees only previous tokens), trained on next-token prediction on WebText. Showed that a single generative model can perform many tasks zero-shot when prompted, and that quality scales with model size. Source: Radford et al., "Language Models are Unsupervised Multitask Learners": https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf
- Decoder-only became dominant for general-purpose LLMs because generation, prompting and in-context learning fit naturally.

## 4. Scaling laws and alignment (brief)
- **Scaling laws (2020):** loss falls predictably as a power law with model size, data and compute. Source: Kaplan et al., https://arxiv.org/abs/2001.08361
- **Chinchilla (2022):** for compute-optimal training, parameters and training tokens should scale together; many earlier large models were undertrained. Source: Hoffmann et al., https://arxiv.org/abs/2203.15556
- **RLHF / InstructGPT (2022):** supervised fine-tuning on demonstrations, then a reward model from human preference rankings, then RL (PPO) against the reward model, to make models follow instructions. Source: Ouyang et al., https://arxiv.org/abs/2203.02155
- **Constitutional AI (2022, Anthropic):** harmlessness training using AI feedback guided by a written set of principles, reducing reliance on human labels for harmful outputs. Source: Bai et al., https://arxiv.org/abs/2212.08073

## 5. Model families
### Claude (Anthropic)
- Closed models. Anthropic publishes model cards/system cards and usage policies, but **the architecture (layers, attention type, MoE or dense, parameter counts) is not public**. Do not state architectural details for Claude as fact. Sources: model cards page https://www.anthropic.com/ ; Constitutional AI paper above. ⚠️ Exact current model-card URLs change; search the Anthropic site.

### Inkling (Thinking Machines Lab)
- Open-weights model released July 15, 2026, Apache 2.0. Per the official announcement and model card: a multimodal Mixture-of-Experts transformer with 975B total and 41B active parameters, context up to 1M tokens, pretrained on 45 trillion tokens of text, images, audio and video; controllable thinking effort. A smaller Inkling-Small preview (12B active) was announced alongside.
- Architecture (model card): 66-layer decoder-only transformer, sparse MoE feed-forward with each token routed to 6 of 256 experts plus 2 shared experts; attention is a hybrid of local and global layers; images/video via a hierarchical patch encoder, audio via discrete tokens.
- No separate academic paper was found; the announcement and model card are the primary sources. Sources: https://thinkingmachines.ai/news/introducing-inkling/ ; https://thinkingmachines.ai/model-card/inkling/ ; https://huggingface.co/thinkingmachines/Inkling

### Qwen (Alibaba)
- Qwen2 (2024) and Qwen2.5 (Dec 2024) reports describe dense and MoE models; Qwen3 (2025) includes dense and MoE models from 0.6B to 235B and unifies thinking and non-thinking modes with a thinking budget. Sources: https://arxiv.org/abs/2407.10671 ; https://arxiv.org/abs/2412.15115 ; https://arxiv.org/abs/2505.09388
- Later generations (Qwen3.5/3.6/3.8 in 2026) continued MoE lines; some use hybrid linear attention layers. ⚠️ Details per generation: check the official reports/cards, e.g. https://github.com/QwenLM

### DeepSeek
- **DeepSeekMoE (2024):** fine-grained expert segmentation and shared experts that are always active, improving expert specialization. Source: https://arxiv.org/abs/2401.06066
- **DeepSeek-V2 (2024):** Multi-head Latent Attention (MLA), which compresses keys/values into a low-rank latent vector to shrink the KV cache, plus DeepSeekMoE. Source: https://arxiv.org/abs/2405.04434
- **DeepSeek-V3 (2024):** large MoE with MLA, auxiliary-loss-free load balancing, and multi-token prediction training. Source: https://arxiv.org/abs/2412.19437
- **DeepSeek-R1 (2025):** reasoning model trained largely with reinforcement learning using GRPO (group-relative policy optimization, no critic model) and verifiable rewards; R1-Zero showed reasoning behaviours emerging from RL. Source: https://arxiv.org/abs/2501.12948

### GLM (Zhipu / Z.ai)
- **GLM (2021):** General Language Model pretrained with autoregressive blank infilling, unifying understanding and generation objectives. Source: https://arxiv.org/abs/2103.10360
- **ChatGLM family report (2024):** GLM-130B to GLM-4, multi-stage post-training (SFT + human feedback), tool use in GLM-4 All Tools. Source: https://arxiv.org/abs/2406.12793
- **GLM-4.5 (2025):** agentic, reasoning and coding MoE models. Source: https://arxiv.org/abs/2508.06471
- Later GLM-5.x generations: ⚠️ check current reports.

### MiniMax
- **Lightning attention:** linear attention variant with constant inference cost per token regardless of length. Source: Qin et al., https://arxiv.org/abs/2405.17381
- **MiniMax-01 (Jan 2025):** lightning attention combined with MoE (32 experts, 456B total, 45.9B active), trained with up to 1M-token context. Source: https://arxiv.org/abs/2501.08313
- **MiniMax-M1 (2025):** open-weight hybrid-attention reasoning model built on MiniMax-Text-01 (lightning attention + softmax attention layers), 1M native context, trained with large-scale RL and the CISPO algorithm. Source: https://arxiv.org/abs/2506.13585

### GigaChat (Sber)
- **GigaChat family paper (2025):** Russian LLMs of various sizes, base and instruction-tuned, with architecture and pretraining details. Source: https://arxiv.org/abs/2506.09440
- **GigaChat 3 (open weights, MIT):** Ultra Preview 702B-A36B and Lightning 10B-A1.8B, MoE trained from scratch; custom MoE with Multi-head Latent Attention (compressed KV cache) and Multi-Token Prediction; the repo says the design is inspired by DeepSeek-V3. Source: https://github.com/salute-developers/gigachat3 ; cards: https://huggingface.co/collections/ai-sage/gigachat3
- GigaChat 3.1 versions exist on the hub; ⚠️ details not checked here.

## 6. Key mechanisms
- **Attention:** each token produces query, key and value vectors; attention weights are softmax of scaled query–key dot products; output is the weighted sum of values. Multi-head attention runs several such heads in parallel. Causal mask in decoders. Source: https://arxiv.org/abs/1706.03762
- **Positional encodings:** sinusoidal or learned absolute embeddings (original Transformer, BERT); **RoPE** rotates query/key vectors by an angle depending on position, encoding relative positions and working well for long contexts. Source: RoFormer, https://arxiv.org/abs/2104.09864
- **KV cache:** during autoregressive generation, keys and values of previous tokens are stored and reused, so each new token costs attention over the cache instead of recomputing. Cache size grows with layers × KV heads × head dim × sequence length × batch, and often limits long context and concurrency.
- **MQA / GQA:** multi-query attention shares one K/V head across all query heads (https://arxiv.org/abs/1911.02150); grouped-query attention shares K/V within groups, a compromise between quality and cache size (https://arxiv.org/abs/2305.13245).
- **MLA:** compresses K/V into a latent representation, reducing KV cache further (DeepSeek-V2, https://arxiv.org/abs/2405.04434).
- **MoE routing:** a router selects the top-k experts per token; only those experts compute, so compute per token depends on active parameters while memory depends on all parameters. **Shared experts** are always active (DeepSeekMoE). **Load balancing:** auxiliary losses or bias adjustments prevent a few experts from taking all tokens (Switch Transformer auxiliary loss, https://arxiv.org/abs/2101.03961 ; DeepSeek-V3 auxiliary-loss-free balancing, https://arxiv.org/abs/2412.19437).
- **Long context:** RoPE scaling and interpolation such as YaRN (https://arxiv.org/abs/2309.00071); sliding-window/local attention interleaved with global attention (as in Inkling's hybrid local/global layers); efficient attention kernels. Claimed context lengths exceed effective ones.
- **Linear and hybrid attention:** linear attention and state-space models (Mamba, https://arxiv.org/abs/2312.00752) scale linearly with length and keep a fixed-size state, but pure variants can lose precise recall; hybrid designs interleave linear/recurrent layers with full attention (MiniMax-M1; Gated DeltaNet, https://arxiv.org/abs/2412.06464).
- **Multi-token prediction:** training to predict several future tokens; can serve as a draft for speculative decoding (DeepSeek-V3, GigaChat 3).
- **Reasoning models:** trained (often with RL on verifiable rewards) to produce long chains of thought before answering; some unify thinking and non-thinking modes with controllable effort/budget (DeepSeek-R1, Qwen3, MiniMax-M1).

## 7. Comparing architectures in practice
Lessons from small from-scratch language-model experiments that trained several architectures side by side:
- **Match capacity and data.** Compare architectures (LSTM, post-norm Transformer, pre-norm GPT-style, MLA-style attention with RMSNorm/SwiGLU, BERT-style MLM generation) at similar parameter counts, on the same corpus, tokenizer and split. Otherwise differences come from size or data, not architecture.
- **Loss scales depend on tokenization.** Character-level and word/BPE-level cross-entropy are on different scales (small vocabularies give much lower CE). Compare only models with the same tokenizer, or use bits-per-character/byte on the same held-out set.
- **Use held-out metrics.** Training loss is not a measure of generalization; evaluate on a frozen held-out test set and look at generated samples with fixed seeds.
- **Pre-norm vs post-norm.** GPT-style blocks put layer norm before attention/FFN (pre-norm) and often train more stably than the original post-norm Transformer; in small runs pre-norm GPT-style models slightly beat post-norm ones, but differences can be within run-to-run noise. Repeat runs with different seeds.
- **Borrowing one idea ≠ the full architecture.** A small model that adopts MLA-style latent attention with RMSNorm and SwiGLU but no MoE and no RoPE is not "DeepSeek"; describe exactly which components were reused.
- **Encoder models generate awkwardly.** BERT-style MLM models can generate by iterative unmasking (Gibbs sampling), but this is slower and usually weaker than causal decoding.
- **Word-level vocabularies** produce many out-of-vocabulary tokens on slang or rare words; subword (BPE) tokenization avoids this.
- **Token budgets.** A rough lower bound used in one plan: about as many training tokens as parameters for small models trained from scratch; prefer collecting more data over adding epochs. ⚠️ Rule of thumb, not a law.
- **Data quality before architecture.** Deduplicate, remove mislabelled or off-domain data, and split by document/song hash so held-out data never leaks into training; architecture choice rarely fixes bad data.
- **Two-stage training.** Pretrain on a broad mix, then fine-tune on the target domain with a lower learning rate; pick checkpoints by validation loss on the target domain.
- **Judges and RL.** Before using a learned judge as a reward, test it on challenge sets with hard negatives and traps; a failed RL run showed that a KL term without gradient, group size 2 and overwritten checkpoints hide the lack of progress.

## Sources
Listed inline above; all arXiv links were checked for correct titles in December 2026 except where marked ⚠️.
