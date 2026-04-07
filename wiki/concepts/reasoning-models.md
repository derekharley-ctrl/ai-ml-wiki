---
title: "Reasoning Models"
type: concept
tags: [reasoning, chain-of-thought, reinforcement-learning, test-time-compute, o1, deepseek-r1, grpo, rl]
created: 2026-04-07
updated: 2026-04-07
sources: [deepseek-r1-2025, openai-o1-2024]
related: [[Scaling Laws]], [[RLHF]], [[Constitutional AI]], [[DPO]], [[Alignment]], [[Transformer Architecture]], [[AI History Timeline]], [[Transformer Era]], [[Benchmarks Overview]], [[MMLU]], [[GPQA]], [[BIG-Bench]], [[HumanEval]], [[DeepSeek-V3]], [[Direct Preference Optimization]]
status: current
---

## Summary

Reasoning models are LLMs trained with reinforcement learning to produce extended internal deliberation — a "chain of thought" — before emitting a final answer. Unlike base LLMs that generate responses in a single forward-pass sweep, reasoning models explicitly allocate test-time compute to planning, self-checking, and backtracking. The critical discovery is that performance scales with both training-time RL (more RL steps produce better reasoning policies) and test-time thinking budget (allowing more tokens to think yields better answers). The two frontier examples — OpenAI o1 and DeepSeek-R1 — both use RL with verifiable rewards but differ in disclosure: o1's internals are closed, while DeepSeek-R1 is fully open-weight with a published training recipe.

## Key Points

- **Test-time compute scaling:** Reasoning models trade inference tokens for accuracy. Performance improves log-linearly with thinking budget, a qualitatively different scaling axis from pre-training compute (see [[Scaling Laws]]).
- **Verifiable rewards are the key unlock:** RL training works robustly when correctness can be checked mechanically — math (answer matches), code (tests pass), logic puzzles (deterministic). Open-ended generation remains harder to reward.
- **Emergent behaviors from outcome rewards alone:** DeepSeek-R1-Zero, trained with pure RL and no human-labeled reasoning traces, spontaneously develops self-reflection, backtracking, and strategy revision. The model learns *when* to think harder.
- **The "aha moment":** An intermediate R1-Zero checkpoint produces the verbalized pattern: "Wait, wait. Wait. That's an aha moment... let me reevaluate this step-by-step." This is not prompted — it emerges from reward signal alone.
- **Benchmark saturation shift:** Reasoning models have re-opened benchmarks that GPT-4-class models had saturated. AIME 2024 (historically <10% for non-reasoning models) is now at ~80% for frontier reasoning models.
- **Distillation is highly effective:** Reasoning patterns from a large RL-trained model can be distilled into small dense models (7B–32B) that far outperform same-size models trained without RL. R1-Distill-Qwen-7B (55.5% AIME) beats QwQ-32B-Preview (50.0%) despite being 4.5× smaller.
- **Not a different architecture:** Both o1 and DeepSeek-R1 are Transformer-based LLMs; the innovation is entirely in the training regime and inference protocol, not the model family.

## What Reasoning Models Are

Standard LLMs (instruction-tuned GPT-4-class models) generate tokens in a single left-to-right pass. Every token is conditioned only on prior context; there is no explicit re-evaluation loop. Their "thinking" is implicit in the forward pass — fast, parallel, but brittle on multi-step problems.

Reasoning models interpose an explicit scratchpad: a long thinking trace (often thousands of tokens) produced before the final answer. The trace is trained to contain useful intermediate reasoning — problem decomposition, hypothesis checking, error correction — rather than surface-level verbalization of a one-shot answer.

The key insight from both o1 and DeepSeek-R1 is that RL can teach a model *how to use* this scratchpad productively. The model learns to allocate more thinking to harder problems, to abandon failing approaches, and to verify candidate answers before committing. These are policies, not text patterns, and they require RL to learn reliably.

## Training Approach: RL with Verifiable Rewards

The shared training paradigm:

1. **Start from a capable base model** (a large pre-trained or instruction-tuned LLM).
2. **Define a reward function** that evaluates the *final answer*, not intermediate steps:
   - Mathematics: does the boxed answer match the ground truth?
   - Code: do the test cases pass?
   - Multiple choice: is the selected option correct?
3. **Sample multiple completions** per prompt (typically 16–64) and compute rewards.
4. **Update the policy** to increase probability of high-reward completions using a policy gradient algorithm (GRPO for DeepSeek-R1; undisclosed but likely PPO-variant for o1).
5. **Repeat at scale** — the reward signal is cheap and automatic, enabling training on enormous problem sets.

This approach sidesteps the core difficulty of [[RLHF]]: no human needs to judge whether a math proof is correct. The verifier is a calculator or a compiler. The resulting training signal is high-quality, low-noise, and scalable.

### GRPO (Group Relative Policy Optimization)

DeepSeek-R1 introduces GRPO as an alternative to PPO that eliminates the need for a separate critic model. Instead of estimating a value baseline with a trained value network, GRPO computes the baseline from the *group* of sampled completions for the same prompt:

```
A_i = (r_i - mean({r_1,...,r_G})) / std({r_1,...,r_G})
```

The policy objective adds a KL penalty against a reference policy to prevent reward hacking:

```
J_GRPO(θ) = E[ (1/G) Σ_i min(ratio_i · A_i, clip(ratio_i, 1-ε, 1+ε) · A_i) - β · KL(π_θ || π_ref) ]
```

Training hyperparameters (DeepSeek-R1): LR = 3e-6, KL coefficient β = 0.001, clip ratio ε = 10, G = 16 samples per prompt, max output length 32,768 tokens, batch = 32 unique questions × 16 samples = 512.

## DeepSeek-R1-Zero vs. DeepSeek-R1

These are two distinct models from the same paper, representing two training philosophies:

**DeepSeek-R1-Zero** — pure RL, no supervised reasoning data:
- Base: DeepSeek-V3-Base
- Training: GRPO with accuracy rewards (math/code correctness) + format rewards (`<think>...</think>` tags)
- No cold-start: RL applied directly from the base model
- Result: reasoning emerges spontaneously, including self-reflection and backtracking
- Drawbacks: language mixing in chain-of-thought (model switches between languages mid-reasoning), lower readability, higher variance

**DeepSeek-R1** — multi-stage training with cold-start and rejection sampling:
- Stage 1 (Cold Start SFT): fine-tune DeepSeek-V3-Base on thousands of curated long-CoT examples in the format `<think>reasoning</think><answer>summary</answer>`
- Stage 2 (Reasoning RL): GRPO with accuracy rewards + language consistency reward (penalizes language mixing)
- Stage 3 (Rejection Sampling + SFT): sample ~600k reasoning problems from RL checkpoint, keep correct ones; add ~200k non-reasoning samples (writing, QA, translation) from DeepSeek-V3 SFT data; fine-tune for 2 epochs on ~800k total
- Stage 4 (General RL): second RL pass combining reasoning rewards (math/code, rule-based) + general helpfulness and harmlessness rewards from a reward model
- Result: cleaner reasoning, consistent language, better general capability alongside reasoning

## OpenAI o1

OpenAI published limited technical details. Key disclosed facts:

- **Training:** Large-scale RL teaches the model to use its chain of thought productively. OpenAI describes the CoT as a private scratchpad — the thinking trace is *not* shown to users in the standard interface (unlike DeepSeek-R1, which exposes `<think>` blocks).
- **Dual scaling:** "The performance of o1 consistently improves with more reinforcement learning (train-time compute) and with more time spent thinking (test-time compute)."
- **Emergent capabilities:** "It learns to recognize and correct its mistakes. It learns to break down tricky steps into simpler ones. It learns to try a different approach when the current one isn't working."
- **Architecture:** Undisclosed. Almost certainly a Transformer. Whether it is a dense model, MoE, or a special architecture is not confirmed.
- **CoT privacy:** OpenAI hides the chain of thought, citing safety concerns about users learning to manipulate visible reasoning.

o1-preview was released September 2024; o1 (full version, o1-1217) followed in December 2024; o1-mini is a smaller, cheaper reasoning model.

## Benchmark Performance

### Flagship Comparison (AIME 2024, pass@1)

| Model | AIME 2024 | MATH-500 | GPQA Diamond | LiveCodeBench | Codeforces Rating |
|-------|-----------|----------|--------------|---------------|-------------------|
| GPT-4o | ~13% | ~74.6% | ~49.9% | ~32.9% | 759 |
| o1-mini | 63.6% | 90.0% | 60.0% | 53.8% | 1820 |
| o1-0912 | 74.4% | 94.8% | 77.3% | 63.4% | 1843 |
| o1-1217 | 79.2% | 96.4% | 75.7% | 63.4% | 2061 (96.6%ile) |
| DeepSeek-R1-Zero | 71.0% | 95.9% | 73.3% | 50.0% | 1444 |
| **DeepSeek-R1** | **79.8%** | **97.3%** | **71.5%** | **65.9%** | **2029 (96.3%ile)** |

Note: R1-Zero with majority voting (cons@64) reaches 86.7% on AIME 2024.

GPQA Diamond discrepancy: the paper reports R1 at 71.5% while earlier web sources cite 86.7%. The 86.7% figure appears in some sources and may reflect a different evaluation setting or a later checkpoint. The paper's Table 4 value is 71.5%. The o1-1217 figure of 75.7% comes from the same table.

Human PhD-level experts score approximately 69.7% on GPQA Diamond, a threshold o1 exceeds.

### Distilled Models vs. o1-mini

| Model | AIME 2024 | MATH-500 | GPQA Diamond | Codeforces |
|-------|-----------|----------|--------------|------------|
| R1-Distill-Qwen-1.5B | 28.9% | 83.9% | — | 954 |
| R1-Distill-Qwen-7B | 55.5% | 92.8% | — | 1189 |
| R1-Distill-Llama-8B | 50.4% | 89.1% | — | 1205 |
| R1-Distill-Qwen-14B | 69.7% | 93.9% | — | 1481 |
| R1-Distill-Qwen-32B | 72.6% | 94.3% | — | 1691 |
| R1-Distill-Llama-70B | 70.0% | 94.5% | — | 1633 |
| o1-mini | 63.6% | 90.0% | 60.0% | 1820 |

R1-Distill-Qwen-7B (7B parameters) outperforms QwQ-32B-Preview (32B parameters) on AIME 2024. R1-Distill-Qwen-14B surpasses QwQ-32B on all metrics. The reasoning capability scales down more efficiently than expected — the distilled small models inherit the *policy* for structured deliberation, not just factual knowledge.

### AIME Context

AIME (American Invitational Mathematics Examination) is a 15-question, 3-hour exam for high school math competitors. Problems require multi-step proof construction; answers are integers 0–999. A score of 10/15 (67%) qualifies for USAMO. GPT-4-class base models without reasoning training typically score below 15%. The benchmark is not saturated at frontier reasoning model performance as of early 2025.

## o1 vs. DeepSeek-R1: Key Differences

| Dimension | OpenAI o1 | DeepSeek-R1 |
|-----------|-----------|-------------|
| Weights | Closed | Open (MIT license) |
| Training recipe | Undisclosed | Fully published |
| CoT visibility | Hidden from users | Exposed in `<think>` blocks |
| RL algorithm | Undisclosed (PPO-likely) | GRPO (published) |
| Base model | Undisclosed | DeepSeek-V3-Base (671B/37B active MoE) |
| Cold start | Unknown | Yes — thousands of curated CoT examples |
| Distilled versions | o1-mini | 6 models: 1.5B–70B on Qwen/Llama bases |
| Cost | $15/1M input tokens (o1) | Open-weight; self-hostable |

The most practically significant difference: DeepSeek-R1's fully open weights and published training recipe allow the research community to reproduce, extend, and distill the approach. This has made reasoning model training accessible beyond frontier labs for the first time.

## Connections to Broader Themes

- **[[Scaling Laws]]:** Reasoning models introduce a new scaling axis — test-time compute — that is orthogonal to the pre-training compute axis. Chinchilla-style compute-optimal rules do not directly apply; the relevant trade-off is between inference tokens and answer quality.
- **[[RLHF]]:** Reasoning model RL shares the PPO/policy-gradient machinery of [[RLHF]] but differs in the reward source: verifiable correctness rather than human preferences. No reward model is needed for math/code.
- **[[Direct Preference Optimization]]:** DPO is an alternative to PPO/GRPO for preference learning but currently not used for reasoning training — it operates on fixed preference pairs rather than on-policy rollouts with verifiable outcomes.
- **[[Alignment]]:** Reasoning models introduce new alignment challenges. A hidden chain-of-thought could contain reasoning the model does not reveal (deceptive alignment risk). OpenAI's decision to hide o1's CoT is partly a safety measure.
- **[[Mixture of Experts]]:** DeepSeek-R1 is built on [[DeepSeek-V3]], a 671B/37B-active MoE model. The reasoning capability layered atop an MoE base suggests the two approaches are orthogonal and composable.
- **[[GPQA]]:** GPQA Diamond (198 expert-level science questions) has become the primary benchmark for differentiating reasoning model tiers, as it is resistant to memorization and requires genuine multi-step scientific reasoning.

## Open Questions

- **Reward hacking at scale:** As RL training scales, do models find spurious solutions that score well on verifiable rewards but fail on distribution shift? Early evidence suggests this is manageable but not solved.
- **Open-ended generalization:** Verifiable rewards work cleanly for math and code. Can the same approach scale to writing, analysis, or scientific hypothesis generation where correctness is not binary?
- **CoT faithfulness:** Does the visible chain-of-thought in DeepSeek-R1 actually reflect the model's internal computation, or is it a post-hoc rationalization trained to look plausible? This is the central question of mechanistic interpretability applied to reasoning models.
- **Compute-optimal RL:** What is the optimal number of RL steps, sampling width (G), and thinking budget for a given base model size? No published study has mapped this space comprehensively.
- **PPO vs. GRPO at scale:** GRPO eliminates the critic but introduces high variance from group-based advantage estimation. Whether o1's undisclosed algorithm outperforms GRPO at the largest scales is unknown.
- **Distillation ceiling:** Distilled models inherit reasoning patterns from an RL-trained teacher. Do they hit a ceiling below what direct RL training on the small model would achieve, or does the teacher's reasoning policy transfer completely?
- **Safety of extended thinking:** Long reasoning chains could explore harmful plans before producing a safe-seeming final answer. How to audit and constrain the thinking trace is an open alignment problem.

## Sources

- `deepseek-r1-2025` — DeepSeek-AI (2025), arXiv:2501.12948. "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning." Published Nature vol. 645, pp. 633–638.
- `openai-o1-2024` — OpenAI (2024). "Learning to Reason with LLMs." openai.com/index/learning-to-reason-with-llms/
