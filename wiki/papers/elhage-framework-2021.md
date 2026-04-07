---
title: "A Mathematical Framework for Transformer Circuits"
type: paper
tags: [interpretability, transformers, circuits, attention, residual-stream, induction-heads]
created: 2026-04-07
updated: 2026-04-07
sources: [elhage-framework-2021]
related: [[Mechanistic Interpretability]], [[Circuits Framework]], [[Induction Heads]], [[Superposition]], [[Attention Mechanism]], [[Transformer Architecture]]
status: current
---

## Summary

Elhage et al. (Anthropic, 2021) present a mathematical reformulation of transformer computations that enables systematic reverse-engineering of small attention-only models. By conceptualizing the residual stream as a linear communication channel and each attention head as two separable circuits (QK for attention pattern, OV for information movement), they derive "virtual weights" connecting any two components and expand transformers into interpretable sums of "path" terms. Applied to zero-, one-, and two-layer attention-only models, the framework yields complete or near-complete mechanistic accounts of each model class, culminating in the discovery of induction heads as the primary in-context learning mechanism in two-layer models.

## Key Points

- **Residual stream as communication channel**: All transformer components read from and write to the residual stream via linear projections. The stream is completely linear and has no privileged basis — it can be rotated without changing model behavior.
- **QK/OV decomposition**: Each attention head factorizes into W_QK = W_Q^T W_K (attention pattern circuit) and W_OV = W_O W_V (information movement circuit). These are independent: freezing the attention pattern makes the head fully linear.
- **Keys, queries, values are intermediates**: The actual computational objects are W_QK and W_OV; K, Q, V vectors are just computational byproducts of computing these low-rank products.
- **Virtual weights**: W_O^{L2} W_I^{L1} directly measures how much layer L2 reads from layer L1's output, enabling analysis of cross-layer interactions without running the model.
- **Path expansion**: A transformer expands into a sum of terms, each corresponding to a "path" through the model. For fixed attention patterns, every term is linear in the tokens. This converts the model into an interpretable superposition of end-to-end functions.
- **Zero-layer = bigrams; one-layer = skip-trigrams; two-layer = induction heads**: Complete mechanistic accounts of each model class, with parameters interpretable directly from weights.
- **Three types of composition**: Q-, K-, and V-composition allow layer-2 attention heads to condition on layer-1 outputs in three different ways; K-composition is the mechanism for induction heads.

## Detail

### Background and Motivation

The Distill Circuits project (2020) made progress reverse-engineering vision CNNs (InceptionV1), but transformers present new challenges: the residual stream, attention as information routing between positions, and the lack of local spatial structure in language models require a different mathematical approach.

The paper focuses on attention-only transformers (no MLP layers) to isolate the novel challenges. MLP layers are acknowledged as a major unsolved problem for future work.

Simplifications assumed: no biases, no layer normalization (both can be approximately folded into adjacent weights), attention-only architecture.

### The Key Technical Results

**Attention heads as tensor products**: Attention can be written as h(x) = (A ⊗ W_OV) · x where A is the attention pattern (from softmax over query-key dot products) and W_OV is the output-value matrix product. This shows that A acts on the "position" dimension and W_OV acts on the "feature" dimension, independently.

**One-layer path expansion**: For a 1-layer attention-only transformer:
```
T = W_U W_E  +  Σ_h  A^h ⊗ (W_U W_OV^h W_E)
```
- Term 1: bigram statistics (context-independent)
- Each subsequent term: a skip-trigram table. W_E^T W_QK^h W_E gives attention scores for every (destination, source) token pair; W_U W_OV^h W_E gives the effect on logits for each (source, output) token pair.
- The resulting model is an ensemble of a bigram model and H skip-trigram models, fully readable from weights.

**Observations from one-layer OV/QK analysis**:
- Most attention heads dedicate most capacity to copying: the OV circuit maps tokens to increased probability of themselves; the QK circuit attends to plausible preceding tokens.
- Skip-trigrams encode surprisingly rich structure: Python idioms (def…(→self), LaTeX constructs (\left…\→right), HTML escape sequences, URL patterns — all readable from weights.
- "Bugs" emerge from the factored form: because OV and QK circuits are independent, the model must increase certain implausible trigrams alongside plausible ones (keep…in→bay alongside keep…in→mind).

**Two-layer composition and induction heads**: Two-layer models can implement K-composition, where the key circuit of a layer-2 head reads from layer-1 output. The "previous token head" writes token (i-1)'s identity into position i; the induction head's key circuit reads this, allowing it to search for positions where the same preceding token occurred. Result: [A][B]…[A]→[B] pattern completion. This circuit is detectable directly from the weights via the eigenvalue structure of the W_OV matrix.

**Detecting copying behavior**: The W_OV matrix of a copying head should have positive eigenvalues (mapping a token direction to positive probability of itself). Empirically, 10 of 12 heads in a 12-head one-layer model have significantly positive eigenvalues, confirming widespread copying.

**Residual stream bandwidth**: In a deep model, far more computational units (neurons, attention heads) attempt to communicate than the residual stream has dimensions. This forces communication "in superposition" — a key challenge the paper flags but doesn't solve.

**Memory management**: Some attention heads appear to perform "deletion" operations — having large negative W_OV eigenvalues and attending primarily to the current token. These may clear residual stream subspaces set by earlier layers.

### Limits of the Framework

- **Attention-only**: MLP layers are not analyzed. The paper acknowledges this is a "major weakness" and plans to address it in future work.
- **Small models**: The near-complete accounts apply to ≤2 layer models. Scaling to frontier models remains largely open.
- **Layer norm ignored**: Approximately foldable into adjacent weights, but the approximation's validity at scale is unclear.
- **Biases ignored**: Can be folded into weights by augmenting with a constant-1 dimension.

## Connections

- [[Circuits Framework]] — This paper is the primary source for the framework; the concept page summarizes the key technical ideas.
- [[Induction Heads]] — The circuit discovered and analyzed as the primary finding of the two-layer analysis.
- [[Mechanistic Interpretability]] — Foundational paper for the Anthropic mechanistic interpretability program applied to transformers.
- [[Superposition]] — Flagged as a central challenge (residual stream bandwidth) but not solved here; addressed in Elhage et al. 2022.
- [[Attention Mechanism]] — The object of analysis; the QK/OV decomposition is a non-standard reformulation revealing the mechanism's structure.

## Open Questions

- How does the path expansion generalize when MLP layers are included? Each MLP introduces dense nonlinearities that compound the number of paths.
- Is there a principled way to extend "virtual weights" to handle layer normalization exactly rather than approximately?
- The framework gives complete accounts of ≤2 layer models. At what model depth does the path expansion become intractable, and what approximations might make it useful at scale?

## Sources

- `elhage-framework-2021` — This paper. Elhage, Nanda, Olsson et al. (Anthropic, Dec 2021). transformer-circuits.pub/2021/framework/index.html
