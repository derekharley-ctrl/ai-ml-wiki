---
title: "Statistical Evaluation"
type: technique
tags: [statistics, evaluation, benchmarks, confidence-intervals, power-analysis, irt]
created: 2026-04-07
updated: 2026-04-07
sources: [wolfe-eval-statistics-2026, anthropic-statistical-evals-2024, small-sample-clt-2026]
related: [[MMLU]], [[GPQA]], [[BIG-Bench]], [[Benchmarks Overview]], [[wolfe-eval-statistics-2026]]
status: current
---

## Summary

Statistical evaluation refers to applying rigorous statistical methods to LLM benchmark results — reporting uncertainty bounds, testing whether performance differences are significant, and sizing evaluations to detect meaningful improvements. The field's default practice (compare single accuracy numbers) is insufficient: it treats noise as signal. Key tools: standard errors, confidence intervals, clustered standard errors, variance reduction, paired model comparison, power analysis.

## Key Points

- For binary (correct/incorrect) evaluations: SE = √(μ(1−μ)/n). A 95% CI = ±1.96×SE.
- A model scoring 70% on 100 questions has a 95% CI of roughly [61%, 79%]. Many reported "improvements" fall within this range.
- When benchmark questions are correlated (e.g., multiple questions per passage), standard CLT underestimates uncertainty — sometimes by 3×. Use clustered standard errors.
- Variance reduction via token probabilities (use model's log-prob of the correct answer instead of sampled binary score) eliminates within-question variance entirely.
- Paired comparison (both models on the same questions) exploits cross-model correlation for a "free" variance reduction.
- Power analysis: halving the minimum detectable effect requires 4× as many questions. Most benchmarks are underpowered for fine-grained comparisons.
- **Critical:** CLT fails for n < ~100. Use exact binomial, bootstrap, or Bayesian methods instead.

## Core Methods

### Standard Error and 95% CI

For binary evaluation (accuracy μ over n questions):
```
SE = sqrt(μ × (1 − μ) / n)
95% CI = [μ − 1.96×SE, μ + 1.96×SE]
```
Report SE below every accuracy number. Non-overlapping CIs suggest significance; overlapping CIs do NOT rule out a real difference.

### Clustered Standard Errors

When questions cluster (same source, same language, same passage):
- Standard CLT assumes independence → underestimates uncertainty
- Clustered SE groups questions into C clusters, assumes within-cluster correlation, between-cluster independence
- Can be 3× larger than naive CLT in practice
- Report: score ± clustered SE with (n questions, C clusters) noted

### Variance Reduction

**Resampling (K outputs per question):**
- Average K model outputs per question; reduces within-question stochasticity by factor K
- Particularly useful for models with high temperature or non-determinism

**Token probabilities:**
- Replace sampled binary score with P(correct_token | prompt)
- For multi-token answers: product of token probabilities
- Eliminates within-question variance entirely
- Not available for all models (closed APIs may restrict logprobs)
- Recommended when logprobs are accessible

### Model Comparison

**Unpaired (different question sets):**
```
SE(A−B) = sqrt(SE²_A + SE²_B)
95% CI for difference: (μ_A − μ_B) ± 1.96 × SE(A−B)
```

**Paired (same question set):**
```
d_i = score_A(i) − score_B(i)  [per question]
SE_paired = SE of {d_i}
95% CI: mean(d_i) ± 1.96 × SE_paired
```
Paired is almost always better because Cov(A, B) > 0 (both models tend to get easy questions right), reducing Var(A−B) = Var(A) + Var(B) − 2×Cov(A,B).

### Power Analysis

To detect a true performance difference δ with significance α and power 1−β:
```
n ≥ σ² × (z_{α/2} + z_β)² / δ²
```
- Halving δ → 4× more questions needed
- Standard settings: α=0.05, power=0.8 → z_{0.025}=1.96, z_{0.2}=0.84
- Use this to decide: is this benchmark large enough to detect the improvement we care about?

## CLT Failure at Small n

For n < ~100, the CLT's normal approximation is unreliable:
- CIs are systematically too narrow (overconfident)
- Worst case: model scores near 0% or 100% (all same binary value → zero empirical variance)
- Many specialized benchmarks fall here: GPQA Diamond (198, borderline), AIME (30, clearly too small)

**Alternatives:**
- **Exact binomial CI** — Valid for any n; no normality assumption. Use scipy.stats.binom.interval in Python.
- **Bootstrap** — Resample with replacement; compute SE from sample mean distribution. Makes minimal assumptions.
- **Bayesian credible interval** — Incorporate a prior (e.g., Beta(1,1) = uniform); compute posterior interval. More informative in small-n regimes.
- **Permutation test** — For significance testing without distributional assumptions.

## Practical Checklist

When reporting benchmark results:
- [ ] Report SE or CI alongside every accuracy score
- [ ] Check if questions are clustered → use clustered SE if so
- [ ] Use paired comparison if evaluating two models on same questions
- [ ] Check n: if n < 100, use exact binomial or bootstrap, not CLT
- [ ] Compute power before running an evaluation: is n large enough to detect the improvement you're trying to measure?
- [ ] If using multiple benchmarks, consider multiple comparison correction (Bonferroni or FDR)

## Connections

- [[MMLU]] — Large (16K questions): CLT is valid. Per-subject subsets may have n < 100.
- [[GPQA]] — Diamond has 198 questions: borderline for CLT; CIs are ~±6–7% at typical accuracy.
- [[BIG-Bench]] — Per-task statistics vary; some tasks have only 32 questions (below CLT threshold).
- [[wolfe-eval-statistics-2026]] — Source paper; includes Python implementations of all methods.

## Sources

- wolfe-eval-statistics-2026
- anthropic-statistical-evals-2024
- small-sample-clt-2026
