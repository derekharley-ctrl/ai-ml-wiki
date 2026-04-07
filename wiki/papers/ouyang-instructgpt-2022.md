---
title: "Training Language Models to Follow Instructions with Human Feedback (InstructGPT)"
type: paper
tags: [rlhf, alignment, openai, instruction-following, foundational]
created: 2026-04-07
updated: 2026-04-07
sources: [ouyang-instructgpt-2022]
related: [[RLHF]], [[Alignment]], [[GPT-3]]
status: current
---

## Summary

Ouyang, Wu, Jiang et al. (OpenAI, 2022). The paper that validated RLHF at production scale for instruction-following. Showed that a 1.3B InstructGPT model was preferred by human evaluators over the 175B base GPT-3 — a 100× parameter reduction through alignment training. Introduced the three-stage RLHF pipeline (SFT → reward model → PPO) that became standard for all subsequent instruction-tuned models.

**arXiv:** 2203.02155 | **Year:** 2022

## Key Finding

> A 1.3B parameter InstructGPT model outperforms 175B GPT-3 in human evaluations of instruction-following quality.

Alignment training can be more important than raw scale. A well-aligned small model beats a larger unaligned one for real-world use.

## The Pipeline

1. **SFT**: Fine-tune GPT-3 on human-written demonstrations of desired outputs
2. **Reward model**: Train 6B reward model on human preference rankings of model outputs
3. **PPO**: Fine-tune SFT model with RL to maximize reward, subject to KL penalty

## Other Findings

- InstructGPT showed improvements in truthfulness and reductions in toxic output vs. base GPT-3
- Minimal regression on standard NLP benchmarks (the "alignment tax" was small)
- Human labelers strongly preferred InstructGPT outputs across diverse tasks

## Connections

- [[RLHF]] — this paper is the defining validation of RLHF at scale
- [[GPT-3]] — base model used
- [[Alignment]] — this paper operationalized "alignment" as a training objective

## Sources

- `ouyang-instructgpt-2022` — arXiv:2203.02155
