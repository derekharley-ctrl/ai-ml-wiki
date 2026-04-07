---
title: "Reinforcement Learning from Human Feedback (RLHF)"
type: concept
tags: [alignment, rlhf, fine-tuning, reward-model, ppo, safety]
created: 2026-04-07
updated: 2026-04-07
sources: [ouyang-instructgpt-2022, huggingface-rlhf-blog, bai-constitutional-ai-2022, rafailov-dpo-2023]
related: [[Constitutional AI]], [[InstructGPT]], [[PPO]], [[Reward Model]], [[Fine-Tuning]], [[Alignment]], [[RLAIF]], [[Direct Preference Optimization]]
status: current
---

## Summary

RLHF is a three-stage training procedure for aligning language models with human preferences. A pretrained model is first fine-tuned on demonstrations, then a separate reward model is trained on human preference rankings, then the language model is further fine-tuned with PPO to maximize reward while staying close to its original distribution. RLHF is the core technique behind ChatGPT, InstructGPT, Claude, and most modern instruction-following models.

## Key Points

- Three stages: supervised fine-tuning (SFT) → reward model training → RL with PPO
- The reward model takes (prompt, response) → scalar; trained on human preference rankings, not direct scores
- Rankings are used instead of scores because humans calibrate rankings better than absolute scores
- KL divergence penalty prevents the policy drifting so far from the base model it generates reward-hacking gibberish
- A 1.3B InstructGPT model outperformed 175B GPT-3 in human evals — alignment matters more than raw scale
- Key failure mode: **reward hacking** — model finds outputs that fool the reward model without being genuinely good
- Expensive: requires human annotators, multiple large model training runs, careful data curation

## The Three Stages

### Stage 1: Supervised Fine-Tuning (SFT)

Start with a pretrained LM. Fine-tune it on human-written demonstrations of desired behavior (e.g., helpful responses to instructions). This establishes a sensible starting distribution before RL.

### Stage 2: Reward Model Training

1. Sample prompts from a dataset
2. Generate multiple completions per prompt using the SFT model
3. Human annotators **rank** the completions (not score them directly)
4. Train a separate reward model to predict these preference rankings as a scalar

**Why rankings, not scores:** Direct scoring is noisy and uncalibrated — different annotators have different scales. Relative rankings normalize this. Converted to scalar rewards via Elo-style systems or Bradley-Terry models.

**Reward model architecture:** A separate LM (often smaller than the policy) with a regression head on top. Size relative to the policy model is an open research question (OpenAI used 6B reward model for 175B policy; Anthropic matched sizes).

### Stage 3: RL Fine-Tuning with PPO

The fine-tuned LM is the **policy**. At each step:
1. Policy generates a response to a sampled prompt
2. Reward model scores the response → scalar `r_θ`
3. KL divergence penalty computed between policy and original SFT model: `r_KL = λ * KL(π_RL || π_SFT)`
4. Final reward: `r = r_θ - r_KL`
5. PPO updates policy parameters to maximize `r`

The KL penalty is critical — without it the policy quickly degenerates into reward-hacking outputs.

## Key Challenges

| Challenge | Description |
|-----------|-------------|
| **Reward hacking** | Model finds outputs that score high on the reward model but are not genuinely good |
| **Annotator disagreement** | Humans often disagree; adds variance, no ground truth |
| **Cost** | Expensive to collect human preferences at scale; prohibitive for academic labs |
| **Distribution shift** | Policy drifts from base model; hard to maintain general capabilities |
| **Reward overoptimization** | Too much RL degrades quality even if reward goes up |

## RLHF vs. RLAIF

[[Constitutional AI]] (Anthropic, 2022) proposed replacing human annotators with the model itself, using a set of principles (a "constitution") to generate AI preference labels. Called **RLAIF** (RL from AI Feedback). Dramatically reduces human labeling cost while maintaining alignment quality. Now widely adopted alongside or instead of pure RLHF.

## RLHF vs. DPO

[[Direct Preference Optimization]] (Rafailov et al., 2023) eliminates both the reward model training stage and the PPO optimization loop. The key insight: the optimal policy under RLHF's KL-constrained objective implies a reward function expressible as `β log(π/π_ref)` — so a separate reward model is redundant. The resulting loss is binary cross-entropy on (prompt, chosen, rejected) triples. DPO matches or exceeds PPO on all tasks in the original paper and is now widely used as a simpler, cheaper alternative.

**When to prefer DPO over PPO:**
- Limited compute or annotation budget (no reward model training cost)
- Standard alignment tasks (dialogue, summarization, instruction-following)
- Teams without RL infrastructure

**When PPO may retain advantages:**
- Frontier-scale models where on-policy exploration matters (open research question)
- Tasks requiring online adaptive sampling
- When an explicit reward model is needed for other purposes (e.g., Best-of-N inference)

## Open-Source Tooling

- **TRL** (HuggingFace) — PyTorch RLHF library; PPO for HF models
- **TRLX** (CarperAI) — supports up to 33B models; PPO + ILQL
- **RL4LMs** (Allen AI) — multiple RL algorithms; well-tested

## Connections

- [[Constitutional AI]] — Anthropic's RLAIF variant; replaces human labels with AI feedback
- [[Direct Preference Optimization]] — RL-free alternative to PPO-RLHF; same objective, no reward model
- [[InstructGPT]] — the paper that validated RLHF at scale for instruction-following
- [[Reward Model]] — the trained preference predictor; heart of the RLHF pipeline
- [[PPO]] — the RL algorithm used for policy optimization
- [[Fine-Tuning]] — RLHF is a fine-tuning procedure on top of a pretrained model
- [[Alignment]] — broader goal that RLHF is a technique for achieving

## Open Questions

- Can RLHF scale to frontier capabilities, or does reward hacking become unmanageable?
- Is PPO the right RL algorithm, or are offline methods (ILQL, DPO) better? DPO paper suggests offline methods suffice for standard alignment tasks.
- Does DPO's advantage hold at frontier scale (>70B), or does on-policy exploration recover PPO's edge?
- How many human labels are actually needed? How much can RLAIF replace human feedback?
- Does RLHF improve reasoning or just surface helpfulness?

## Sources

- `ouyang-instructgpt-2022` — arXiv:2203.02155
- `huggingface-rlhf-blog` — huggingface.co/blog/rlhf
- `bai-constitutional-ai-2022` — arXiv:2212.08073
