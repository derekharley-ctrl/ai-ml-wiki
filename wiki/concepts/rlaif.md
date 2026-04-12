---
title: "RLAIF"
type: concept
tags: [alignment, rlhf, rlaif, constitutional-ai, preference-learning]
created: 2026-04-12
updated: 2026-04-12
sources: [bai-constitutional-ai-2022]
related: [[RLHF]], [[Constitutional AI]], [[Alignment]], [[Reward Model]], [[Direct Preference Optimization]]
status: draft
---

## Summary

Reinforcement Learning from AI Feedback (RLAIF) replaces human annotators in the RLHF pipeline with an AI judge — typically a large, already-aligned LLM — to generate preference labels. The key advantage is scale: AI feedback costs a fraction of human labeling and can be generated continuously. The key risk is that the AI judge's biases, blind spots, and errors are inherited by the trained model.

## Key Points

- RLAIF is a variant of [[RLHF]] where the preference signal comes from an AI model rather than humans.
- Anthropic's [[Constitutional AI]] (Bai et al., 2022) is the most prominent RLAIF implementation: a "critic" model evaluates and revises outputs according to a written set of principles, producing AI-generated preference data.
- The resulting preference pairs are used to train a [[Reward Model]] exactly as in standard RLHF — the difference is the label source, not the training algorithm.
- RLAIF scales labeling capacity but introduces a **feedback loop**: if the judge model has a systematic bias, the trained model learns and amplifies it.
- Scalable oversight is the key open problem: as the target model grows more capable, it may become harder for the AI judge to reliably identify poor outputs.

## How It Fits in the Alignment Pipeline

```
Standard RLHF: human rankings → reward model → PPO fine-tuning
RLAIF:         AI judge rankings → reward model → PPO fine-tuning
CAI (Anthropic): principles → self-critique → AI rankings → reward model → RLHF
DPO:           (any preference source) → direct policy optimization (no reward model)
```

## Connections

- [[Constitutional AI]] — Anthropic's specific RLAIF instantiation; uses a written constitution as the judge's criteria.
- [[RLHF]] — The parent framework; RLAIF substitutes the human labeling step.
- [[Reward Model]] — The artifact trained from RLAIF preference pairs; same role as in standard RLHF.
- [[Direct Preference Optimization]] — An alternative that sidesteps the reward model entirely; compatible with both human and AI-generated preference pairs.
- [[Alignment]] — The broader goal RLAIF serves.

## Open Questions

- At what point does the judge model become insufficiently reliable as the target model surpasses it in capability? (The scalable oversight problem.)
- Do biases in the AI judge compound or attenuate over multiple RLAIF training rounds?
- How does RLAIF compare to human feedback on tasks where ground truth is ambiguous (creative writing, nuanced reasoning)?

## Sources

- `bai-constitutional-ai-2022` — Primary source for Constitutional AI, the canonical RLAIF instantiation.
