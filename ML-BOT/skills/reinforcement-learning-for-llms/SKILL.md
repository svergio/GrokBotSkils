---
name: reinforcement-learning-for-llms
description: >-
  Use when the user asks about reinforcement learning and preference
  optimization for LLMs: RLHF and RLAIF, PPO, DPO, KTO, ORPO, GRPO and its
  variants (Dr. GRPO, DAPO, RLOO), reward models and LLM judges as rewards,
  verifiable and rule-based rewards, reward hacking and overoptimization,
  RL for creative text such as poetry and rap, small-GPU practicalities, and
  which papers to read.
---
# Reinforcement learning for LLMs

## Evidence and freshness
- Paper titles, authors and dates below were checked against the arXiv API on 2026-12-16. Summaries are short paraphrases; read the paper before relying on details.
- Library APIs (TRL, Unsloth, OpenRLHF, verl) change fast; TRL's docs on 2026-12-16 list `GRPOTrainer`, `AsyncGRPOTrainer` and `RLOOTrainer` as online methods, `RewardTrainer`, and offline `SFTTrainer`, `DPOTrainer`, `KTOTrainer`. Where PPO lives in the current TRL release was not verified; check the docs.
- Reported gains are on the authors' models and tasks. **Measure on your own eval and hardware.** Memory/speed for RL on a given GPU is an untested estimate until a short run was done there.

## Ask first
1. What behavior should change, and how will you *measure* it (held-out eval, not training reward)?
2. Has plain SFT on good examples been tried? Most problems are solved with SFT + better data.
3. Can the goal be checked by a program (tests pass, answer correct, format valid, rhyme detected)? Or only judged (style, helpfulness)?
4. Do you have preference pairs (chosen/rejected), single good/bad labels, or only prompts?
5. Model size and hardware; LoRA/QLoRA or full fine-tune?

## The method map
| Method | Needs | Online generation? | Notes |
|---|---|---|---|
| SFT | good examples | no | always first |
| DPO | preference pairs | no | no reward model, no RL loop; simple and stable |
| KTO | per-example good/bad labels | no | when you don't have pairs |
| ORPO | preference pairs | no | combines SFT and preference in one stage, no reference model |
| PPO (RLHF) | reward model + value model | yes | classic InstructGPT recipe; heavy (policy, reference, reward, critic) |
| GRPO | reward function(s) | yes, groups per prompt | no critic: baseline = group mean; popular for reasoning with verifiable rewards |
| RLOO | reward function | yes | leave-one-out baseline, critic-free |

Rules of thumb:
- **SFT → DPO** is the cheapest path when you can build pairs.
- **GRPO with verifiable rewards** when correctness can be checked automatically (math, code tests, format, constraints).
- **PPO with a learned reward model** is powerful but the most complex to run; rarely the right first choice for a small team.

## RLHF and RLAIF
- RLHF (Stiennon et al. 2020 for summarization; Ouyang et al. 2022, InstructGPT): collect human comparisons → train a reward model → optimize the policy with PPO plus a KL penalty to a reference model.
- RLAIF: an LLM labels preferences instead of humans. Lee et al. (2023) report RLAIF comparable to RLHF on their tasks. Constitutional AI (Bai et al. 2022) uses written principles and AI feedback for harmlessness.
- Quality of labels > quantity. Write a rubric; measure labeler (or judge) agreement on a sample.

## Reward design
**Verifiable / rule-based rewards (preferred when possible)**
- Exact answer match, unit tests, JSON schema validity, length limits, presence of required elements, programmatic checks of constraints.
- Rule Based Rewards (Mu et al. 2024): combine checkable rules with a small learned component.
- Tulu 3 (Lambert et al. 2024) describes RL with verifiable rewards as part of an open post-training recipe.
- DeepSeek-R1 (2025) trained reasoning largely with rule-based accuracy and format rewards via GRPO.

**Learned reward models**
- Trained on pairs with a Bradley–Terry style loss (`RewardTrainer` in TRL).
- Overoptimization: optimizing against a proxy reward model makes true quality rise then fall (Gao et al. 2022). Reward model ensembles with conservative aggregation reduce it (Coste et al. 2023).

**LLM judges as rewards**
- Judges have position, verbosity and self-preference biases (Zheng et al. 2023). Rubric-based judges (Prometheus, Kim et al. 2023) are more controllable.
- For creative writing, trained reward models on preference data beat zero-shot LLM judges in LitBench (Fein et al. 2025); WritingBench (Wu et al. 2025) uses query-dependent criteria and a trained critic.
- Judges are slow and expensive inside an RL loop; cache scores and keep judge prompts fixed.

## Reward hacking
- Skalse et al. (2022) formalize reward hacking: almost any proxy reward can be gamed.
- Typical hacks: length inflation, repeating rewarded tokens/phrases, copying the prompt, format tricks that pass a regex, exploiting judge biases, gaming tests (special-casing inputs).
- Defenses:
  - Hold-out eval that the policy never trains against; stop when it stops improving, not when training reward peaks.
  - Log and **read** top-reward samples every N steps.
  - KL penalty to the reference model; length normalization or penalties.
  - Combine several rewards (rules + model), conservative ensembles.
  - Hard negatives in reward training (near-misses), not just random bad samples.

## GRPO in practice
- DeepSeekMath (Shao et al. 2024) introduced GRPO: sample a group of completions per prompt, use group-relative advantages instead of a critic.
- Dr. GRPO (Liu et al. 2025) argues the std and length normalizations bias training (e.g. toward longer wrong answers) and proposes removing them.
- DAPO (Yu et al. 2025): dynamic sampling (drop groups where all completions got the same reward: zero advantage, no signal), clip-higher, token-level loss, overlong handling.
- Practical checklist:
  - Group size often 4–16; more = better baseline, more compute.
  - Filter prompts that are always solved or never solved (no gradient).
  - Reward functions must be fast and deterministic; unit-test them on hand-made good/bad examples **before** training.
  - Use a fast generation backend (vLLM integration in TRL; async generation) because sampling dominates time.
  - LoRA keeps memory down; full RL on small GPUs is usually limited to small models. Treat any "fits on N GB" claim as untested until a short run.
  - Watch: reward mean and variance, KL, completion length, eval score, and sample texts.

## DPO family in practice
- DPO (Rafailov et al. 2023): learn from chosen/rejected pairs directly; the reference model is implicit in the loss.
- Pair quality matters most: chosen must be clearly better on the dimension you care about; avoid pairs that differ mainly in length (the model learns "longer is better").
- KTO (Ethayarajh et al. 2024) for unpaired good/bad data; ORPO (Hong et al. 2024) for a single stage without a reference model.
- Iterative / on-policy DPO: generate new pairs from the current model and relabel; closer to RL and often better than one static dataset (general finding, verify per task).

## Creative text: poetry, rap, lyrics
- Constraints like rhyme, meter and syllable count are partially **checkable**: use phonetic dictionaries or stress dictionaries for the language, rhyme detection on line endings, syllable counters. These make good rule rewards.
- Earlier control-based approaches (no RL): Deep-speare (Lau et al. 2018) models meter and rhyme jointly; DeepRapper (Xue et al. 2021) generates lines right-to-left so the rhyme word is chosen first and uses explicit rhyme/rhythm tokens; PoeLM (Ormazabal et al. 2022) controls meter and rhyme with prefix codes; ByGPT5 (Belouadi & Eger 2022) is token-free (byte-level), which helps it "see" rhymes that BPE hides; Rapformer (Nikolov et al. 2020) and DopeLearning (Malmi et al. 2015) for rap.
- Pitfalls specific to creative RL:
  - Rhyme rewards are easy to hack: repeating the same word, filler words ("yeah"), near-rhymes, copying the prompt. Penalize identical end words and repeated lines.
  - Quality is more than constraints; Chakrabarty et al. ("Art or Artifice?", 2023) found LLM text fails expert creativity tests and LLM judges agree poorly with experts.
  - Build preference pairs "original > corrupted" (swap the rhyme word for a synonym, break meter, repeat a word) to train a reward model on hard negatives.
  - Calibrate any judge or reward model against a few hundred human-labeled examples first.
  - Language matters: tools and dictionaries for stress/rhyme differ per language; test them before trusting them as rewards.
- Gate: if the model can't pass a held-out "challenge" eval after SFT, RL won't fix the data problem.

## Recording experiments
Log per run: base model, data version and hash, reward functions version, group size, KL coefficient, learning rate, LoRA settings, steps, eval scores over time, sample outputs at checkpoints. Keep the reward unit tests next to the training config.

## Common pitfalls
- Going to RL before trying SFT and a clean dataset.
- Judging success by training reward instead of a held-out eval.
- Reward functions never tested on adversarial examples.
- Length bias in pairs or in rewards.
- Groups with zero reward variance wasting compute.
- Not reading generated samples during training.
- Using the same judge model for training reward and for final evaluation.

## Papers (all checked on arXiv 2026-12-16)
Foundations and algorithms
- PPO, Schulman et al. 2017: https://arxiv.org/abs/1707.06347
- Learning to summarize from human feedback, Stiennon et al. 2020: https://arxiv.org/abs/2009.01325
- InstructGPT, Ouyang et al. 2022: https://arxiv.org/abs/2203.02155
- Constitutional AI, Bai et al. 2022: https://arxiv.org/abs/2212.08073
- DPO, Rafailov et al. 2023: https://arxiv.org/abs/2305.18290
- KTO, Ethayarajh et al. 2024: https://arxiv.org/abs/2402.01306
- ORPO, Hong et al. 2024: https://arxiv.org/abs/2403.07691
- DeepSeekMath (GRPO), Shao et al. 2024: https://arxiv.org/abs/2402.03300
- Tulu 3, Lambert et al. 2024: https://arxiv.org/abs/2411.15124
- DeepSeek-R1, 2025: https://arxiv.org/abs/2501.12948
- Understanding R1-Zero-Like Training (Dr. GRPO), Liu et al. 2025: https://arxiv.org/abs/2503.20783
- DAPO, Yu et al. 2025: https://arxiv.org/abs/2503.14476

Rewards, judges, hacking
- RLAIF vs RLHF, Lee et al. 2023: https://arxiv.org/abs/2309.00267
- Rule Based Rewards, Mu et al. 2024: https://arxiv.org/abs/2411.01111
- Judging LLM-as-a-Judge, Zheng et al. 2023: https://arxiv.org/abs/2306.05685
- Prometheus, Kim et al. 2023: https://arxiv.org/abs/2310.08491
- WritingBench, Wu et al. 2025: https://arxiv.org/abs/2503.05244
- LitBench, Fein et al. 2025: https://arxiv.org/abs/2507.00769
- Scaling Laws for Reward Model Overoptimization, Gao et al. 2022: https://arxiv.org/abs/2210.10760
- Defining and Characterizing Reward Hacking, Skalse et al. 2022: https://arxiv.org/abs/2209.13085
- Reward Model Ensembles Help Mitigate Overoptimization, Coste et al. 2023: https://arxiv.org/abs/2310.02743

Poetry and rap generation
- Deep-speare, Lau et al. 2018: https://arxiv.org/abs/1807.03491
- DopeLearning, Malmi et al. 2015: https://arxiv.org/abs/1505.04771
- Rapformer, Nikolov et al. 2020: https://arxiv.org/abs/2004.03965
- DeepRapper, Xue et al. 2021: https://arxiv.org/abs/2107.01875
- PoeLM, Ormazabal et al. 2022: https://arxiv.org/abs/2205.12206
- ByGPT5, Belouadi & Eger 2022: https://arxiv.org/abs/2212.10474
- Art or Artifice?, Chakrabarty et al. 2023: https://arxiv.org/abs/2309.14556

## Sources (docs)
- TRL documentation: https://huggingface.co/docs/trl/index
- TRL GRPO trainer: https://huggingface.co/docs/trl/grpo_trainer
