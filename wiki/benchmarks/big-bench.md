---
title: "BIG-Bench"
type: benchmark
tags: [benchmarks, big-bench, bbh, bbeh, community, saturation, chain-of-thought]
created: 2026-04-07
updated: 2026-04-07
sources: [wolfe-llm-benchmarks-2026]
related: [[MMLU]], [[GPQA]], [[SWE-bench]], [[Statistical Evaluation]], [[Benchmarks Overview]]
status: current
---

## Summary

BIG-Bench (Beyond the Imitation Game Benchmark) is a community-constructed LLM benchmark with 204 tasks across math, coding, reasoning, science, and more. Built openly on GitHub via pull requests from 405 contributors. BIG-Bench saturated quickly; BIG-Bench Hard (BBH, 23 tasks) was released to target the subset where models still underperformed humans. BBH also saturated by 2024–2025. BIG-Bench Extra Hard (BBEH) replaced each BBH task with a harder variant testing the same skill.

## Key Points

- 204 tasks, 405 contributors; tasks range from JSON-format multiple-choice to programmatic multi-turn.
- At release, all models performed well below human baseline. Within a year, LLMs surpassed average human on most tasks.
- BIG-Bench Hard (BBH): 23 tasks selected where models underperformed humans AND in exact-match/multiple-choice format (enabling chain-of-thought analysis). Near-perfect for top models by 2024–2025.
- BIG-Bench Extra Hard (BBEH): released early 2025; replaced each BBH task with a harder novel variant. Added: many-hop reasoning, long context, distractor handling, error-finding in reasoning traces, constraint-based reasoning.
- BIG-Bench's community construction creates quality variance; BIG-Bench Hard's curation improves this but narrows scope.
- Task format diversity (mixed metrics, mixed formats) is a strength for coverage but complicates comparison across tasks.

## Saturation Arc

| Version | Release | Tasks | Status (as of 2026) |
|---|---|---|---|
| BIG-Bench | 2022 | 204 | Saturated — models above human average |
| BIG-Bench Lite | 2022 | 24 | Saturated (subset of above) |
| BIG-Bench Hard | ~2022–2023 | 23 | Saturated — near-perfect for top reasoning models |
| BIG-Bench Extra Hard | Early 2025 | 23 | Active — below 70% for reference models by design |

## Task Interface

BIG-Bench uses two task types:
- **JSON tasks** (80%): defined by input-output example files; evaluated with standard metrics.
- **Programmatic tasks** (20%): defined by Python functions; support multi-turn interaction, custom metrics, two standard model-query functions: `generate_text` and `cond_log_prob`.

Each task specifies one primary metric from:
- Exact String Match
- Multiple Choice Accuracy
- Text similarity (BLEU, BLEURT, ROUGE)
- Multi-Category Brier Score (calibration)
- Expected Calibration Error

Tasks must specify high and low reference scores, enabling normalized [0, 100] aggregate computation.

## BIG-Bench Extra Hard Design Principles

BBEH was designed to address known BBH limitations:
- ~35% of BBH tasks had binary output (near 50% random chance)
- ~20% had fewer than 5 multiple-choice options (high guessing rate)
- Average input length 700 characters — short by modern standards
- Multi-hop reasoning rarely required

BBEH tasks feature: 200 questions each (vs. ~250 in BBH), negligible random-chance performance, substantially expanded context, substantial performance headroom even for top reasoning models (below 70% for Gemini-based reference models during curation).

Construction used human + model collaboration: models flagged examples that were too easy; those were replaced or enhanced. Critically: "In most cases, we tried to use the reference models only as a black box that provided feedback on the difficulty of our tasks."

## Connections

- [[MMLU]] — Similar scope (general knowledge) but different construction; MMLU is more exam-focused, BIG-Bench more research-driven.
- [[GPQA]] — Expert-curated vs. community-curated; BIG-Bench is broader, GPQA is harder per question.
- [[Statistical Evaluation]] — BBEH's 200-question-per-task scale: CLT is valid; but per-task analysis at 200 questions has nontrivial CI width.
- [[Benchmarks Overview]] — Landscape context.

## Open Questions

- Community construction gives diversity but variable quality. Is there a sustainable model for maintaining and extending community benchmarks as models improve?
- BBEH was designed at a specific capability level (reference models below 70%). How quickly will it saturate?
- The chain-of-thought focus of BBH was intentional. Does BBEH adequately test the next generation of reasoning capabilities (extended thinking, tool use)?

## Sources

- wolfe-llm-benchmarks-2026
