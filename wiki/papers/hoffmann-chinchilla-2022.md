---
title: "Training Compute-Optimal Large Language Models (Chinchilla)"
type: paper
tags: [scaling, compute, chinchilla, deepmind, foundational]
created: 2026-04-07
updated: 2026-04-07
sources: [hoffmann-chinchilla-2022]
related: [[Scaling Laws]], [[kaplan-scaling-laws-2020]], [[Transformer Architecture]]
status: current
---

## Summary

Hoffmann, Borgeaud, Mensch et al. (DeepMind, 2022). Trained 400+ models from 70M to 16B parameters across varying token counts and showed that Kaplan et al.'s scaling recommendations were wrong: the compute-optimal strategy is to scale parameters and tokens **equally**, not to heavily favour parameters. The resulting model — Chinchilla (70B params, 1.4T tokens) — outperformed Gopher (280B) and GPT-3 (175B) on nearly all benchmarks while being 4× smaller.

**arXiv:** 2203.15556 | **Year:** 2022

## The Chinchilla Rule

> For a given compute budget, **scale model size and training tokens equally**. The compute-optimal token count ≈ **20 tokens per parameter**.

| Model | Params | Tokens | Tokens/Param | Assessment |
|-------|--------|--------|--------------|------------|
| GPT-3 | 175B | 300B | 1.7× | Severely undertrained |
| Gopher | 280B | 300B | 1.1× | Severely undertrained |
| **Chinchilla** | **70B** | **1.4T** | **20×** | **Compute-optimal** |

## Why Pre-Chinchilla Models Were Wrong

Kaplan's recommendation was: at fixed compute, train very large models and stop before convergence. This was based on a flawed experimental setup — the models used to derive the laws weren't trained long enough to reveal the true optimal. Chinchilla trained 400+ models to completion across all parameter/token combinations, finding the true compute-optimal frontier.

## Practical Implications

1. **Don't train a 70B model on 300B tokens** — train it on 1.4T
2. A smaller, properly-trained model beats a larger undertrained one
3. Inference and fine-tuning costs are much lower for the smaller compute-optimal model
4. **Post-Chinchilla training practice**: Llama, Mistral, and nearly all modern open models use ~20+ tokens/param

## MMLU Result

Chinchilla scored 67.5% on MMLU, surpassing Gopher's ~60% despite having 4× fewer parameters.

## Connections

- [[Scaling Laws]] — revised the Kaplan laws; now the dominant reference
- [[kaplan-scaling-laws-2020]] — the original laws this paper corrects

## Sources

- `hoffmann-chinchilla-2022` — arXiv:2203.15556
