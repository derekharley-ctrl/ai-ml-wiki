---
title: "Scaling Laws for Neural Language Models"
type: paper
tags: [scaling, compute, empirical, openai, foundational]
created: 2026-04-07
updated: 2026-04-07
sources: [kaplan-scaling-laws-2020]
related: [[Scaling Laws]], [[hoffmann-chinchilla-2022]], [[Transformer Architecture]]
status: current
---

## Summary

Kaplan, McCandlish, Henighan et al. (OpenAI, 2020). First systematic characterization of scaling laws for Transformer language models. Showed that loss follows smooth power laws in parameters N, data D, and compute C across seven or more orders of magnitude. Recommended training very large models on modest data, stopping before convergence. Later revised by Chinchilla (2022), which showed the recommended parameter-to-token ratio was wrong — but the power-law structure itself has held up.

**arXiv:** 2001.08361 | **Year:** 2020

## Key Findings

```
L(N) ∝ N^{-0.076}    # loss as function of parameters
L(D) ∝ D^{-0.095}    # loss as function of training tokens
L(C) ∝ C^{-0.050}    # loss as function of FLOPs
```

- Power laws hold over **7+ orders of magnitude** — not a coincidence, not a local effect
- Architectural details (width vs. depth, activation function) are second-order within a wide range
- Larger models are more **sample-efficient**: they extract more signal per training token
- Optimal compute-efficient training: train very large models on modest data, stop before convergence
- Performance depends most on scale; hyperparameter tuning matters far less

## What It Got Wrong

The recommended parameter-to-token ratio was too skewed toward parameters. Pre-2022 models trained under Kaplan guidance were severely undertrained. [[hoffmann-chinchilla-2022]] corrected this: the optimal ratio is ~20 tokens per parameter, not the Kaplan-implied ~1-2.

## Connections

- [[Scaling Laws]] — this paper established the concept
- [[hoffmann-chinchilla-2022]] — the correction; revised optimal token/parameter ratios

## Sources

- `kaplan-scaling-laws-2020` — arXiv:2001.08361
