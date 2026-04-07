---
title: "wolfe-llm-benchmarks-2026"
type: paper
tags: [benchmarks, mmlu, gpqa, big-bench, ifeval, evaluation, irt, saturation]
created: 2026-04-07
updated: 2026-04-07
sources: [wolfe-llm-benchmarks-2026]
related: [[MMLU]], [[GPQA]], [[BIG-Bench]], [[SWE-bench]], [[Statistical Evaluation]], [[Benchmarks Overview]]
status: current
---

## Summary

Wolfe (March 2026) surveys the construction of LLM benchmarks — how they are built, how quality is assured, why they saturate, and how they evolve. Covers nine major benchmarks (MMLU, GPQA, BIG-Bench and their variants, IFEval/IFBench, AlpacaEval, math benchmarks) plus three advanced IRT-based approaches (tinyBenchmarks, Fluid Benchmarking, DatBench). The article explicitly excludes agent/coding benchmarks (addressed separately). The underlying theme: quality and difficulty calibration over quantity, with model-in-the-loop curation increasingly standard.

**Source:** Deep Learning Focus (Cameron Wolfe / Substack). URL: https://cameronrwolfe.substack.com/p/llm-bench

## Key Points

- Every major benchmark follows a saturate → extend cycle: models catch up, researchers release a harder variant.
- MMLU (57 subjects, ~16K questions) is the most widely used general knowledge benchmark; MMLU-Pro and MMLU-Redux are the evolved versions addressing quality and difficulty.
- GPQA (596 expert-written questions) is deliberately "Google-proof": even non-experts with 30+ minutes of internet access score only ~34%.
- BIG-Bench → BIG-Bench Hard → BIG-Bench Extra Hard traces a clear saturation arc; BBEH was released in early 2025 because top reasoning models hit near-perfect on BBH.
- IFEval/IFBench measure instruction-following via objectively verifiable constraints; IFBench found that models may overfit to IFEval's 25 specific constraints.
- IRT-based methods (tinyBenchmarks) can estimate performance with <2% error using only ~100 anchor points — 140–160× reduction in evaluation cost.
- VLM benchmarks (DatBench) suffer a specific failure mode: up to 70% of questions are "blind-solvable" without any image input.

## Benchmark Quick-Reference

| Benchmark | Questions | Format | Focus | Saturation Status |
|---|---|---|---|---|
| MMLU | ~16K | Multiple choice | General knowledge, 57 subjects | Partially saturated → MMLU-Pro |
| MMLU-Pro | ~12K | Multiple choice (10 options) | Harder MMLU: STEM + reasoning | Active |
| GPQA Diamond | 198 | Multiple choice | Expert-level biology/chemistry/physics | Active |
| BIG-Bench | 204 tasks | Mixed | Broad capabilities | Saturated |
| BIG-Bench Hard | 23 tasks | MC + exact match | Hard subset | Saturated (2024–2025) |
| BIG-Bench Extra Hard | 23 tasks | Mixed | Harder replacements for BBH | Active |
| IFEval | ~500 | Generative + verifiable | Instruction following | Overfitted by some models |
| IFBench | 300 | Generative + verifiable | Extended instruction following | Active |
| AlpacaEval | 805 | LLM judge (pairwise) | Instruction following vs GPT-4 | Active |
| FrontierMath | Hundreds | Proof/computation | Research-edge mathematics | Active (unsaturated) |

## Benchmark Construction Patterns

### Quality Assurance Methods
- Multiple validation passes: human experts + LLM judges in combination
- Error taxonomy audits: MMLU-Redux found 6.49% error rate in original MMLU
- Adversarial difficulty checks: GPQA requires PhDs to write questions that stump non-experts even with web access

### Difficulty Calibration
- **Model-based filtering:** Remove questions majority of models answer correctly (MMLU-Pro)
- **Subset stratification:** GPQA Diamond = questions where experts agree AND ≤1 non-expert answers correctly
- **Task replacement:** BIG-Bench Extra Hard replaced each saturated BBH task with a novel harder variant testing the same reasoning skill

### Human Performance Reference Points
MMLU: Mechanical Turk workers 34.5%; experts ~89.8%.
GPQA Diamond: Experts 70–80%; non-experts ~34%.
These anchors matter: a benchmark is useful when models are below human expert, saturated when above.

## Advanced: IRT-Based Evaluation

### tinyBenchmarks
Uses Item Response Theory to identify high-signal "anchor" evaluation questions. Key result: evaluating ~100 anchors per subdomain estimates full benchmark performance with <2% error — a 140–160× efficiency gain. The IRT++ estimator combines sample averages with IRT predictions through a convex combination.

### Fluid Benchmarking
Replaces fixed accuracy metrics with an estimated capability parameter θ. Items are selected by **Fisher information** — prioritizing questions most informative for a given model's current estimated capability. As models improve, harder questions are automatically targeted. Provides stable capability estimates across varying evaluation budgets.

### DatBench (VLMs)
Applies a multi-step curation pipeline to VLM benchmarks:
1. Convert multiple-choice to generative format (reduces score inflation)
2. Remove "blind-solvable" questions (answerable without the image)
3. Filter incorrect/ambiguous ground truth
4. Optional discriminative sampling for efficiency

Blind-solvability filtering alone removes up to 70% of questions in some datasets — a stark demonstration of how much VLM benchmarks inflate model apparent capabilities.

## What's Missing (per the article)

- Agent and coding benchmarks (explicitly out of scope; see [[SWE-bench]] for one example)
- HumanEval and code generation benchmarks

## Connections

- [[MMLU]] — Dedicated page with full detail.
- [[GPQA]] — Dedicated page.
- [[BIG-Bench]] — Dedicated page.
- [[SWE-bench]] — Coding agent benchmark; the gap this article explicitly excludes.
- [[Statistical Evaluation]] — Companion technique: how to analyze benchmark results with statistical rigor.

## Sources

- wolfe-llm-benchmarks-2026
