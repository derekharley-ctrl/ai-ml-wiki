---
title: "Essence of Linear Algebra (3Blue1Brown)"
type: paper
tags: [linear-algebra, mathematics, foundations, visual, education]
created: 2026-04-07
updated: 2026-04-07
sources: [sanderson-linear-algebra-2016]
related: [[Attention Mechanism]], [[Embeddings]], [[Multi-Head Attention]], [[Multi-Head Latent Attention]], [[LoRA]], [[Transformer Architecture]], [[Linear Algebra Foundations]]
status: current
---

## Summary

A 16-episode free video series by Grant Sanderson (3Blue1Brown) teaching linear algebra through geometric intuition. Published 2016, widely considered the best introductory resource available. The approach prioritizes understanding *why* operations work — transformations as movements of space, not manipulations of grids of numbers. No calculus prerequisite. Directly relevant to understanding transformer attention, embeddings, and projection operations in LLMs.

## Coverage

| Episode | Title | AI/ML Relevance |
|---|---|---|
| 1 | Vectors, what even are they? | Every token is a vector; the residual stream is a sequence of vectors |
| 2 | Linear combinations, span, and basis vectors | How embedding space is structured |
| 3 | Linear transformations and matrices | Q/K/V projections are linear transformations; every FFN layer is a linear map + nonlinearity |
| 4 | Matrix multiplication as composition | Stacking transformer layers = composing transformations |
| 5 | Three-dimensional linear transformations | Extends 2D intuition to 3D (stepping stone to N-D) |
| 6 | The determinant | Volume scaling; invertibility of projections |
| 7 | Inverse matrices, column space, and null space | Column space = reachable outputs; null space = inputs that vanish |
| 8 | Nonsquare matrices as transformations between dimensions | **Critical:** projecting from d_model → d_head and back |
| 9 | Dot products and duality | **Critical:** attention score = `q·k / √d_k` is a dot product |
| 10 | Cross products | Low AI/ML relevance |
| 11 | Cross products in the light of linear transformations | Low AI/ML relevance |
| 12 | Cramer's rule, explained geometrically | Low AI/ML relevance |
| 13 | Change of basis | **Critical:** Q/K projections re-express residual stream in a task-specific coordinate system |
| 14 | Eigenvectors and eigenvalues | Used in PCA, SVD (basis of LoRA), attention structure analysis |
| 15 | A quick trick for computing eigenvalues | Minor; supports Ch 14 |
| 16 | Abstract vector spaces | **Critical:** embeddings live in abstract high-dimensional vector spaces; 2D intuition generalizes |

## Recommended Viewing Order for This Wiki

For a reader working through this wiki, the priority chapters are:

1. **Ch 1–3** — establish vocabulary (vectors, span, linear transformations)
2. **Ch 4, 8** — composition and projection between dimensions
3. **Ch 9** — dot products; this unlocks [[Attention Mechanism]] completely
4. **Ch 13, 14, 16** — basis changes, eigenvalues, abstraction; unlocks [[Embeddings]], [[Multi-Head Latent Attention]], [[LoRA]]

Chapters 5, 10, 11, 12, 15 can be skipped for AI/ML purposes.

## Why Linear Algebra Over Calculus (for This Wiki)

Calculus (gradients, backpropagation) governs how models are *trained*. Linear algebra governs what a trained model *is doing* at inference time. Since this wiki focuses heavily on architecture, attention mechanisms, and embeddings, linear algebra unlocks more pages more directly. When training dynamics (scaling laws, optimization) become the focus, calculus becomes relevant.

## Connections

- [[Attention Mechanism]] — attention score is a dot product (Ch 9); Q/K/V projections are linear transformations (Ch 3)
- [[Embeddings]] — tokens are vectors in an abstract high-dimensional space (Ch 1, 16)
- [[Multi-Head Attention]] — each head projects into a subspace (Ch 8, 13)
- [[Multi-Head Latent Attention]] — compressed latent = lower-dimensional projection (Ch 8)
- [[LoRA]] — low-rank adaptation uses SVD decomposition (Ch 14)
- [[Transformer Architecture]] — the entire architecture is a composition of linear transformations with nonlinearities (Ch 4)
- [[Linear Algebra Foundations]] — the wiki concept page synthesizing this series

## Sources

- `sanderson-linear-algebra-2016` — https://www.3blue1brown.com/topics/linear-algebra
