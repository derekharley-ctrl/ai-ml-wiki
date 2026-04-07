---
title: "InstructGPT"
type: model
tags: [openai, rlhf, instruction-following, alignment, gpt]
created: 2026-04-07
updated: 2026-04-07
sources: [ouyang-instructgpt-2022, huggingface-rlhf-blog]
related: [[RLHF]], [[PPO]], [[Reward Model]], [[Fine-Tuning]], [[Alignment]], [[Llama Family]], [[Direct Preference Optimization]]
status: current
---

## Summary

InstructGPT is OpenAI's family of GPT-3 models trained via RLHF to follow natural language instructions. Introduced in Ouyang et al. (2022), it demonstrated that alignment training is more important than raw scale for real-world usefulness: a 1.3B InstructGPT model was preferred by human evaluators over the 175B base GPT-3. InstructGPT established the three-stage RLHF pipeline (SFT → reward model → PPO) that became the standard template for all subsequent instruction-following models, including ChatGPT, Claude, and Llama 2 Chat.

## Key Finding

> A 1.3B parameter InstructGPT model is preferred over 175B GPT-3 by human evaluators on instruction-following tasks.

This ~100× parameter efficiency gain from alignment training is InstructGPT's central result. It reframed the goal of LLM development: alignment matters more than scale for user-facing quality.

## Architecture and Training

**Base model:** GPT-3 (multiple sizes: 1.3B, 6B, 175B)

**Training pipeline:**

| Stage | Description |
|---|---|
| **SFT** | Fine-tune GPT-3 on ~13K human-written (prompt, response) demonstrations |
| **Reward model** | Train a 6B reward model on ~33K human preference rankings of SFT outputs |
| **PPO** | Fine-tune the SFT model via PPO against the reward model, with KL penalty |

**Dataset composition:**
- SFT prompts: submitted by early API users; classified as generation, Q&A, brainstorming, rewriting, summarization, etc.
- Reward model: each prompt has 4–9 ranked completions from human labelers
- ~40 human labelers used for the full data collection process

## Performance

**Human preference results vs. GPT-3:**
- 1.3B InstructGPT: **71%** of comparisons preferred over 175B GPT-3
- 175B InstructGPT: even higher preference margin
- Preferred on: helpfulness, truthfulness, harmlessness, instruction adherence

**NLP benchmarks (alignment tax):**
- Minimal regression on standard academic benchmarks
- Slight degradation on some tasks attributed to SFT distribution shift
- Much smaller alignment tax than earlier alignment methods

**Truthfulness (TruthfulQA):**
- InstructGPT is more truthful than GPT-3 base despite being smaller
- Alignment training reduces hallucination rate

## Significance

InstructGPT was the immediate technical precursor to ChatGPT (November 2022). Key contributions to the field:

1. **Validated RLHF at scale** — showed the three-stage pipeline works at GPT-3 size
2. **Established the alignment efficiency argument** — small + aligned > large + base; reshapes how capability is measured
3. **Defined the SFT + reward model + PPO template** — every major RLHF system since follows this pattern
4. **Introduced the "alignment tax" framing** — the cost (regression on academic benchmarks) of alignment training; showed it was manageable

## Limitations

- RLHF is expensive and requires professional human annotators with specific skills
- Reward hacking still occurs; KL penalty is a partial mitigation only
- Labeler preferences may not generalize — alignment is to *these* labelers' values
- The 1.3B InstructGPT is preferred over 175B GPT-3 on instruction-following, not on all tasks (RLHF fine-tuning degrades pure completion/coding tasks in some settings)

## Connections

- [[RLHF]] — InstructGPT is the defining paper validating RLHF at scale
- [[PPO]] — the RL algorithm used in Stage 3
- [[Reward Model]] — the 6B preference predictor trained in Stage 2
- [[Fine-Tuning]] — RLHF is a fine-tuning procedure; SFT is its first stage
- [[Alignment]] — InstructGPT operationalized alignment as a learnable training objective
- [[Direct Preference Optimization]] — DPO (2023) replicates InstructGPT-quality alignment without the reward model or PPO
- [[Llama Family]] — Llama 2 Chat and Llama 3 Instruct follow the same SFT + RLHF template
- [[ouyang-instructgpt-2022]] — the paper introducing InstructGPT

## Sources

- `ouyang-instructgpt-2022` — arXiv:2203.02155
- `huggingface-rlhf-blog` — huggingface.co/blog/rlhf
