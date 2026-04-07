---
title: "MMLU"
type: benchmark
tags: [benchmarks, mmlu, general-knowledge, multiple-choice, saturation]
created: 2026-04-07
updated: 2026-04-07
sources: [wolfe-llm-benchmarks-2026]
related: [[GPQA]], [[BIG-Bench]], [[SWE-bench]], [[Statistical Evaluation]], [[Benchmarks Overview]]
status: current
---

## Summary

MMLU (Massive Multitask Language Understanding) is the most widely used general-knowledge benchmark for LLMs. It contains ~16,000 multiple-choice questions across 57 subjects spanning STEM, humanities, and social sciences. Introduced by Hendrycks et al. (2020), it was designed to measure breadth of academic and professional knowledge. As frontier models have approached and exceeded expert-level human performance, it has been extended via MMLU-Pro (harder, 10-choice) and MMLU-Redux (quality-audited).

## Key Points

- ~16,000 questions, 57 subjects, multiple-choice with 4 options.
- Subjects span elementary to professional level; difficulty inferred from source materials.
- Human performance: Amazon Mechanical Turk workers 34.5%; estimated expert average ~89.8%.
- MMLU-Pro addresses two weaknesses: too many easy/knowledge-only questions and some incorrect questions. Expands to 10 choices per question, consolidates to 14 domains, removes easy questions via model-based filtering.
- MMLU-Redux: independent quality audit of 5,700 randomly sampled questions; found 6.49% error rate across MMLU. Some subjects far worse (Virology: 57% flagged). After re-annotation, reranks models differently — dirty benchmark data materially changes model rankings.
- Contamination risk is high: MMLU questions are publicly available and likely in many training sets. This is a structural limitation.

## Construction

**Data sourcing:** Questions collected from freely available online sources (exam banks, textbooks, course materials), manually curated by graduate and undergraduate students.

**Format:** Multiple-choice, 4 options, zero-shot or few-shot (5 examples from development set). Evaluation via simple string matching — no open-ended generation, which simplifies scoring.

**Difficulty levels:** Some subjects stratified (elementary, high school, college, professional). Subjects with fewer than 100 test questions excluded.

**Splits:**
- Development: 5 examples per subject (for few-shot prompting)
- Validation: for hyperparameter tuning
- Test: ≥100 questions per subject, minimum 1,534 total across 57 subjects

## MMLU-Pro

Addresses MMLU's two main issues:

1. **Too many easy questions.** A pool of 8 models identified questions where all models agreed (majority vote); these were removed as insufficiently discriminative.
2. **Incorrect questions.** Human validation + Gemini-1.5-Pro flagging removed erroneous items.

**Enhancements:**
- Expanded answer options from 4 to 10 ("option augmentation") to reduce guessing benefit.
- Added harder questions from TheoremQA and SciBench; GPT-4-Turbo used to convert to multiple-choice format with human answer verification.
- Consolidated 57 subjects → 14 broader domains.
- Result: ~12,000 questions. Models score noticeably lower on MMLU-Pro than MMLU, providing more headroom and better capability differentiation.

## MMLU-Redux

An independent audit rather than a harder version:

- Examined 5,700 randomly sampled MMLU questions using a hierarchical error taxonomy (5 error categories).
- Re-annotated flagged questions against original sources; cross-annotator agreement measured via Cohen's Kappa.
- Found **6.49% error rate** across the full benchmark — but highly variable by subject (57% in Virology).
- Removing incorrect data meaningfully changes both absolute scores and model rankings. Benchmark quality directly affects measured model quality.

## Saturation Status

As of 2025–2026, frontier models (GPT-4-class and above) score above estimated expert performance on standard MMLU. MMLU-Pro remains active with more headroom. MMLU-Redux is primarily a data-quality tool, not a harder evaluation.

## Connections

- [[GPQA]] — Complementary benchmark: fewer questions, expert-written, much harder.
- [[BIG-Bench]] — Broader capability benchmark with similar saturation history.
- [[Statistical Evaluation]] — At ~16K questions, MMLU is large enough for CLT-based statistics. MMLU-Pro's ~12K is also fine. Per-subject analysis may have small-n issues.
- [[Benchmarks Overview]] — Landscape context.

## Open Questions

- Is MMLU's contamination problem fixable, or is it structurally compromised for future model evaluation?
- Does MMLU-Pro's 10-choice format change what skill is being measured (random guessing elimination) or genuinely probe harder reasoning?
- How should subject-level error rates (e.g., 57% in Virology) be communicated to practitioners relying on MMLU scores?

## Sources

- wolfe-llm-benchmarks-2026
