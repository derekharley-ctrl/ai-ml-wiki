---
title: "Scaling Laws"
type: concept
tags: [scaling, compute, empirical, core-concept, training]
created: 2026-04-07
updated: 2026-04-07
sources: [kaplan-scaling-laws-2020, hoffmann-chinchilla-2022, gwern-scaling-hypothesis]
related: [[Transformer Architecture]], [[Attention Mechanism]], [[Mixture of Experts]], [[kaplan-scaling-laws-2020]], [[hoffmann-chinchilla-2022]], [[Emergent Abilities]]
status: current
---

## Summary

Scaling laws are empirical power-law relationships between model performance (cross-entropy loss) and three variables: model size (parameters N), training data volume (tokens D), and compute budget (FLOPs C). First characterized for Transformers by Kaplan et al. (2020); revised significantly by Hoffmann et al. (2022, "Chinchilla"). The core insight: performance improves predictably and smoothly with scale, across seven or more orders of magnitude, allowing you to extrapolate large-model behavior from small-model experiments. Chinchilla showed most pre-2022 models were massively undertrained — too many parameters, too few tokens.

## Key Points

- Performance (loss) follows **power laws** in N, D, and C — not logarithmic, not linear: `L(N) ∝ N^{-α_N}`, `L(D) ∝ D^{-α_D}`
- Architectural details (width vs. depth, activation function) matter far less than scale within a wide range
- **Kaplan finding**: at fixed compute, it's better to train a very large model on modest data and stop before convergence
- **Chinchilla revision**: Kaplan was wrong about the optimal ratio — equal scaling of parameters and tokens is compute-optimal (~20 tokens per parameter)
- GPT-3 (175B params, 300B tokens) was severely undertrained by Chinchilla standards; Chinchilla (70B params, 1.4T tokens) outperformed it
- Larger models are dramatically more **sample-efficient** — they extract more signal per token
- Scaling laws are empirical and may break at unknown regimes; they are not theoretically derived

## Kaplan et al. (2020) — The Original Laws

**Paper:** "Scaling Laws for Neural Language Models," Kaplan, McCandlish, Henighan et al. (OpenAI)

Three clean power laws, each holding over 7+ orders of magnitude:
```
L(N) ∝ N^{-0.076}    # loss vs. parameters
L(D) ∝ D^{-0.095}    # loss vs. dataset tokens
L(C) ∝ C^{-0.050}    # loss vs. compute (FLOPs)
```

**Key Kaplan recommendations:**
1. Scale model size faster than dataset size
2. Train large models, stop before convergence (compute-optimal at fixed budget)
3. Architecture choices (depth vs. width, etc.) are second-order relative to scale

**What Kaplan got wrong:** The recommended parameter-to-token ratio was too skewed toward parameters. This led to the pre-Chinchilla generation of oversized, undertrained models (GPT-3, Gopher, etc.).

## Hoffmann et al. (2022) — Chinchilla

**Paper:** "Training Compute-Optimal Large Language Models," Hoffmann, Borgeaud, Mensch et al. (DeepMind)

Trained 400+ models from 70M to 16B parameters across varying token counts. Found that Kaplan's recommended ratios were wrong:

> **Chinchilla rule:** For compute-optimal training, scale model parameters and training tokens **equally**. The optimal token count ≈ 20× the parameter count.

| Model | Params | Tokens | Tokens/Param | Verdict |
|-------|--------|--------|--------------|---------|
| GPT-3 | 175B | 300B | 1.7 | Severely undertrained |
| Gopher | 280B | 300B | 1.1 | Severely undertrained |
| **Chinchilla** | **70B** | **1.4T** | **20** | Compute-optimal |

Chinchilla (70B) outperformed Gopher (280B) and GPT-3 (175B) on nearly all benchmarks, achieving 67.5% on MMLU vs. Gopher's ~60%.

**Why this matters for practice:**
- Don't train a 70B model on 300B tokens — train it on 1.4T tokens
- A smaller model with more data beats a larger undertrained model
- Fine-tuning and inference costs are much lower for the smaller compute-optimal model
- Post-Chinchilla models (Llama, Mistral, etc.) all adopted ~20 tokens/param ratios

## The Scaling Hypothesis (Gwern)

Gwern's synthesis frames scaling as philosophically significant: large enough models are forced to learn genuine abstractions because memorization becomes infeasible. "The lazy neural network eventually exhausts simple solutions and must learn true abstractions."

Key argument: predicting text at human-level performance requires encoding genuine understanding — compression is cognition. "The last bits are deepest" — final reductions in loss require reasoning, causality, and world knowledge.

Historical observation: researchers repeatedly predicted scaling would plateau (at 100B, at 500B, at 1T parameters); it never did. The predictability of the power-law curves makes scaling "more like statistics than AI."

## Implications for MoE

Chinchilla laws were derived for dense models. [[Mixture of Experts]] changes the parameter/compute tradeoff: a MoE model can have many more parameters than its active compute suggests, potentially allowing more "knowledge storage" without proportional training cost. Whether Chinchilla-style compute-optimal rules apply directly to MoE models is an open question — the token-per-parameter ratio may need recalibration.

## Connections

- [[nanochat]] — operationalizes compute-optimal scaling through a single `--depth` dial that derives all other hyperparameters; `runs/scaling_laws.sh` runs scaling experiments directly
- [[Pre-Training]] — scaling laws govern how pre-training compute is allocated between parameters and tokens

## Open Questions

- Do scaling laws hold indefinitely? Is there a capability wall?
- How does **data quality** (not just quantity) interact with scaling laws? Post-Chinchilla work suggests quality matters enormously at the frontier.
- Do emergent abilities (capabilities appearing suddenly at scale) fit the smooth power-law picture, or are they discontinuities? (Debate ongoing — may be a measurement artifact)
- How do MoE scaling laws differ from dense scaling laws?
- What are the scaling laws for **reasoning** specifically (vs. general language modeling loss)?

## Sources

- `kaplan-scaling-laws-2020` — Kaplan et al. (2020), arXiv:2001.08361
- `hoffmann-chinchilla-2022` — Hoffmann et al. (2022), arXiv:2203.15556
- `gwern-scaling-hypothesis` — Gwern (2022), gwern.net/scaling-hypothesis
