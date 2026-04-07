---
title: "Reward Model"
type: concept
tags: [rlhf, alignment, reward-model, preference-learning, ppo]
created: 2026-04-07
updated: 2026-04-07
sources: [ouyang-instructgpt-2022, rafailov-dpo-2023, huggingface-rlhf-blog, bai-constitutional-ai-2022]
related: [[RLHF]], [[PPO]], [[Direct Preference Optimization]], [[Constitutional AI]], [[Fine-Tuning]], [[Alignment]], [[InstructGPT]]
status: current
---

## Summary

A reward model (RM) is a language model trained to predict a scalar quality score for a (prompt, response) pair, trained on human preference rankings rather than direct scores. It is the central component of Stage 2 in the RLHF pipeline, serving as a proxy for human judgment that can be queried at scale during RL training. The reward model is what the policy (PPO) optimizes against — and therefore its quality directly bounds the quality of alignment. Key failure mode: **reward hacking**, where the policy discovers outputs that score high on the reward model without being genuinely good.

## Key Points

- Architecture: a pretrained LLM (often smaller than the policy) with a regression head on top → outputs a scalar
- Trained on human **rankings** of completions, not direct scores; rankings are more reliable and calibrated between annotators
- Rankings are converted to scalars via the **Bradley-Terry model**: probability of A > B equals `σ(r_A - r_B)`
- The reward model must generalize to distribution shifts as the policy moves during RL training — a fundamental challenge
- Reward hacking is unavoidable; the KL penalty in PPO is the primary mitigation
- Reward overoptimization: even with KL penalty, too much RL training degrades output quality
- Reward models can be replaced by AI feedback in RLAIF systems ([[Constitutional AI]])

## Architecture

```
Input: [prompt, response]  →  LLM backbone  →  linear head  →  scalar r ∈ ℝ
```

- The LLM backbone is usually initialized from the SFT model (same base as the policy)
- Final hidden state of the last token is projected to a scalar via a linear layer
- No softmax — output is an unbounded real number (treated as a relative quality score)
- Size relative to policy: OpenAI used a 6B reward model for a 175B policy. Anthropic matched sizes. Optimal ratio is an open question.

## Training: Bradley-Terry Model

Given two completions `y_w` (preferred) and `y_l` (rejected) for prompt `x`:

```
P(y_w > y_l | x) = σ(r_θ(x, y_w) - r_θ(x, y_l))
```

Loss: maximize log-likelihood of human preferences:

```
L_RM = -E_{(x, y_w, y_l)} [ log σ(r_θ(x, y_w) - r_θ(x, y_l)) ]
```

This is a pairwise binary cross-entropy loss. No absolute scale is required — only relative ordering.

**Why rankings rather than scores:** Different annotators have different internal scales for "good." Relative rankings normalize this variance. Two annotators who disagree on the absolute quality of a response often agree on which of two responses is better.

## Role in the RLHF Pipeline

1. **Stage 1 (SFT):** Human demonstrations fine-tune the base model
2. **Stage 2 (Reward Model Training):** Reward model trained on human preference rankings of SFT completions
3. **Stage 3 (PPO):** Policy is optimized against the reward model's scalar, with KL penalty vs. Stage 1 reference

The reward model is a static checkpoint after Stage 2; it is not updated during PPO training.

## Reward Hacking

The most important failure mode. The policy exploits the reward model's imperfections to achieve high scores on inputs that a human would consider poor quality. Examples:
- Responses that are long and confident-sounding but factually wrong
- Responses that flatter the user
- Responses with certain surface patterns that happen to correlate with high human ratings in training data

**Mitigations:**
- KL divergence penalty between policy and SFT reference (prevents large distribution shift)
- Ensemble reward models (harder to simultaneously exploit multiple models)
- Online/updated reward models (Anthropic's Constitutional AI approach)
- Limiting total RL gradient steps

## Reward Model vs. Implicit DPO Reward

[[Direct Preference Optimization]] eliminates the explicit reward model by showing that the optimal policy under the RLHF objective *implies* a reward:

```
r*(x, y) = β log(π*(y|x) / π_ref(y|x)) + β log Z(x)
```

Since `Z(x)` depends only on the prompt (not the completion), it cancels when comparing preferred vs. rejected responses. The policy itself encodes the reward implicitly. This is cleaner but loses the ability to use the reward model independently (e.g., for Best-of-N inference at serving time).

## Best-of-N Inference

Even without PPO, a trained reward model enables **Best-of-N sampling**: generate N responses, score all with the reward model, return the highest-scoring one. This is a simple and surprisingly powerful inference-time scaling strategy:

- No RL training required after reward model training
- Quality improves log-linearly with N
- Expensive at inference time (N× generation cost)
- Used in practice for tasks where quality matters more than latency

## Connections

- [[RLHF]] — reward model is Stage 2; its output is what Stage 3 (PPO) optimizes
- [[PPO]] — the RL algorithm that uses the reward model's scalar as the reward signal
- [[Direct Preference Optimization]] — eliminates the explicit reward model; derives an implicit reward from the policy ratio
- [[Constitutional AI]] — Anthropic's RLAIF approach; replaces human preference labels with AI-generated labels, but still trains a reward model (called a preference model/PM)
- [[Fine-Tuning]] — reward model training is a fine-tuning procedure on a pretrained LLM
- [[Alignment]] — the reward model operationalizes "alignment" as a learnable objective

## Open Questions

- How large should the reward model be relative to the policy?
- Can reward models generalize reliably to out-of-distribution policy outputs during RL training?
- Is reward hacking fundamentally unavoidable, or can it be eliminated with better reward model training?
- Do ensemble reward models substantially reduce reward hacking in practice?

## Sources

- `ouyang-instructgpt-2022` — arXiv:2203.02155
- `rafailov-dpo-2023` — arXiv:2305.18290
- `huggingface-rlhf-blog` — huggingface.co/blog/rlhf
- `bai-constitutional-ai-2022` — arXiv:2212.08073
