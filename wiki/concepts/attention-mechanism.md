---
title: "Attention Mechanism"
type: concept
tags: [attention, transformer, core-concept, nlp]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[Transformer Architecture]], [[Multi-Head Attention]], [[Positional Encoding]], [[Scaling Laws]]
status: current
---

# Attention Mechanism

## Summary

Attention is a learned weighting over a set of values, where the weights are computed from a compatibility function between a **query** and a set of **keys**. In the Transformer, it replaces recurrence as the primary mechanism for relating tokens to each other across a sequence. It runs in parallel, has constant path length between any two positions, and is differentiable end-to-end.

## Key Points

- **Scaled dot-product attention:** `Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V`
  - Q (queries), K (keys), V (values) are all linear projections of the input
  - Division by √d_k prevents dot products from growing too large, stabilizing softmax gradients
- **Self-attention:** Q, K, V all come from the same sequence — each position attends to every other position
- **Cross-attention:** Q comes from the decoder; K, V come from the encoder — used for encoder-decoder conditioning
- **Masked attention:** In autoregressive decoding, future positions are masked (set to -∞ before softmax) to prevent information leakage
- Complexity: O(n²·d) in sequence length n — the quadratic scaling is the main bottleneck for long contexts

## Intuition

Think of attention as a soft, differentiable lookup table. The query is what you're looking for; the keys are what each slot can be looked up by; the values are what you retrieve. The softmax turns similarity scores into a probability distribution, and you return a weighted blend of all values rather than a hard lookup.

## Variants (stubs — expand as sources arrive)

- **Multi-Head Attention** — H parallel attention heads; see [[Multi-Head Attention]]
- **Sparse attention** — attend to only a subset of positions (e.g. Longformer, BigBird)
- **Linear attention** — approximate softmax attention in O(n) (e.g. Performer, RWKV)
- **Flash Attention** — IO-aware exact attention; same result, much faster in practice
- **Cross-attention** — Q from one sequence, K/V from another (used in encoder-decoder and diffusion)
- **Grouped-Query Attention (GQA)** — fewer K/V heads than Q heads; used in Llama 2/3 for inference efficiency

## Connections

- [[Multi-Head Attention]] — the standard multi-head extension; always used in practice
- [[Transformer Architecture]] — attention is the primary sublayer in every Transformer block
- [[Positional Encoding]] — attention is permutation-invariant; positional encodings break this symmetry
- [[vaswani-attention-2017]] — canonical formulation

## Open Questions

- Why does the softmax + dot-product formulation work so well? Alternatives have been explored but rarely dominate.
- What do attention heads actually learn? (Active area: mechanistic interpretability)
- Can quadratic complexity be truly overcome without losing expressivity?

## Sources

- `vaswani-attention-2017`
