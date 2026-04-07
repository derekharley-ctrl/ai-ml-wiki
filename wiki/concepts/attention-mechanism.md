---
title: "Attention Mechanism"
type: concept
tags: [attention, transformer, core-concept, nlp]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017, raschka-attention-variants-2026]
related: [[Transformer Architecture]], [[Multi-Head Attention]], [[Positional Encoding]], [[Scaling Laws]], [[Grouped-Query Attention]], [[Multi-Head Latent Attention]], [[Hybrid Architectures]], [[Flash Attention]]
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

## Variants

See [[raschka-attention-variants-2026]] for a comprehensive survey. The primary axes of variation are (1) KV cache compression and (2) long-context efficiency.

**KV cache compression (inference efficiency):**
- [[Multi-Head Attention]] (MHA) — Baseline; H heads, separate K/V per head.
- [[Grouped-Query Attention]] (GQA) — Multiple Q heads share K/V projections; reduces cache by grouping factor; practical standard for most modern models.
- Multi-Query Attention (MQA) — Single K/V head; extreme cache reduction. Special case of GQA.
- [[Multi-Head Latent Attention]] (MLA) — Caches compressed latent instead of K/V; DeepSeek-V2/V3. Quality-preserving.

**Long-context efficiency (sequence length):**
- [[Flash Attention]] — IO-aware exact attention; same math, memory-efficient tiling; 2–4× speedup.
- Sliding Window Attention (SWA) — Local window; O(n) cost; preserves global attention in periodic layers.
- DeepSeek Sparse Attention (DSA) — Learned sparse patterns via indexer-selector; adaptive context window.
- [[Hybrid Architectures]] — Replace most attention layers with linear/SSM ops; periodic full-attention retained. Qwen3.5, Kimi K2.

**Other variants:**
- Cross-attention — Q from one sequence, K/V from another; encoder-decoder and diffusion models.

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

- vaswani-attention-2017
- raschka-attention-variants-2026
