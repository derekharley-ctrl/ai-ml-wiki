---
title: "wolfe-eval-statistics-2026"
type: paper
tags: [statistics, evaluation, confidence-intervals, standard-error, benchmarks, irt, power-analysis]
created: 2026-04-07
updated: 2026-04-07
sources: [wolfe-eval-statistics-2026, anthropic-statistical-evals-2024, small-sample-clt-2026]
related: [[Statistical Evaluation]], [[MMLU]], [[GPQA]], [[Benchmarks Overview]]
status: current
---

## Summary

Wolfe (March 2026) builds a statistical framework for LLM evaluation from first principles, arguing that the field's habit of comparing accuracy numbers without uncertainty quantification risks mistaking noise for progress. Covers standard errors, confidence intervals, clustered errors, variance reduction (resampling + token probabilities), model comparison (difference of means vs. paired), power analysis, and CLT failure modes in small-sample regimes. Primary references: Anthropic's statistical evaluation paper (arXiv:2411.00640) and a small-sample warning paper (arXiv:2503.01747).

**Source:** Deep Learning Focus (Cameron Wolfe / Substack). URL: https://cameronrwolfe.substack.com/p/stats-llm-evals

## Key Points

- Standard practice: report single accuracy numbers with no uncertainty bounds. This is insufficient.
- For binary (correct/incorrect) scores, SE = √(μ(1-μ)/n). A 95% CI is ±1.96×SE.
- When benchmark questions are *clustered* (e.g., same language group, same source passage), standard CLT underestimates uncertainty — sometimes by 3×.
- Two variance-reduction strategies: (1) average K outputs per question (resampling), (2) replace sampled score with token probability (eliminates within-question variance entirely).
- Paired model comparison (identical questions) dominates unpaired comparison — positive cross-model correlation provides a "free" variance reduction.
- Power analysis: detecting a performance gap half the size requires 4× as many questions.
- **Critical warning:** The CLT fails when n < ~100. Use exact binomial intervals, bootstrap, or Bayesian methods instead.

## Core Framework

### Standard Error for Binary Evaluations
For a Bernoulli evaluation (correct = 1, wrong = 0):
- SE = √(μ(1−μ) / n)
- 95% CI = sample mean ± 1.96 × SE
- Implication: a model with 70% accuracy on 100 questions has 95% CI ≈ [61%, 79%]. Many "improvements" in the literature fall inside this range.

### Clustered Standard Errors
When questions are not independent (e.g., 10 questions all from the same passage), the standard CLT underestimates uncertainty. Clustered SE adjusts for within-cluster correlation. In practice, clustered SE can be 3× larger than the naive CLT value — dramatically affecting whether a difference is significant.

### Variance Reduction

**Resampling:** Generate K outputs per question, average them. Reduces within-question variance by factor K. Recommended when token probabilities are unavailable.

**Token probabilities:** For each question, use the model's actual probability of the correct answer token (or product of probabilities for multi-token answers) instead of a sampled binary outcome. This eliminates within-question variance entirely. Not always available (closed-source models restrict logprobs).

### Model Comparison Strategies

**Unpaired (difference of means):**
- SE(A−B) = √(SE²_A + SE²_B)
- Non-overlapping 95% CIs do not guarantee significance; direct CI on the difference is more precise.

**Paired (same questions):**
- Compute per-question score differences; take mean and SE of those differences.
- Covariance term: Var(A−B) = Var(A) + Var(B) − 2·Cov(A,B)
- Since model accuracy tends to correlate (both models get easy questions right), Cov > 0, so variance decreases. This is a "free" improvement when both models can be evaluated on the same set.

### Power Analysis
Minimum sample size to detect effect δ at significance α and power 1−β:
n ∝ σ² × (z_{α/2} + z_β)² / δ²

Key consequence: halving the minimum detectable effect requires 4× the questions. Most real-world benchmarks are underpowered for detecting small improvements.

### CLT Failure at Small n
For n < ~100, the CLT's normal approximation breaks down:
- Confidence intervals are too narrow (overconfident)
- Problem worsens when accuracy is near 0% or 100% (all same binary outcomes)
- Many specialized benchmarks (e.g., AIME: 30 questions) are in this regime

**Alternatives when n < 100:**
- Exact binomial confidence intervals (no normality assumption)
- Bootstrap (distribution-free, resampling-based)
- Bayesian credible intervals (incorporate prior)
- Permutation tests (distribution-free significance testing)

## Key Quote

> "Language models are measured in the literature by evaluations, or evals. Evals are commonly run and reported with a 'highest number is best' mentality."

> "Because eval question scores are likely to be positively correlated, even across unrelated models, paired differences represent a 'free' reduction in estimator variance when comparing two models."

## Connections

- [[Statistical Evaluation]] — Technique page expanding these methods.
- [[MMLU]] — Primary benchmark where these techniques apply (n large enough for CLT).
- [[GPQA]] — Diamond subset has only 198 questions; power analysis matters here.
- [[Benchmarks Overview]] — The broader landscape this statistical rigor applies to.

## Sources

- wolfe-eval-statistics-2026
- anthropic-statistical-evals-2024 (arXiv:2411.00640)
- small-sample-clt-2026 (arXiv:2503.01747)
