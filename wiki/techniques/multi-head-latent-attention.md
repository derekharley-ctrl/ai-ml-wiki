---
title: "Multi-Head Latent Attention"
type: technique
tags: [attention, efficiency, kv-cache, deepseek, mla, low-rank]
created: 2026-04-07
updated: 2026-04-07
sources: [raschka-attention-variants-2026]
related: [[Multi-Head Attention]], [[Grouped-Query Attention]], [[DeepSeek-V3]], [[Attention Mechanism]]
status: draft
---

## Summary

Multi-Head Latent Attention (MLA) is an attention variant introduced in DeepSeek-V2 that reduces KV cache size by caching a compressed low-rank latent representation instead of explicit key-value pairs. Unlike GQA (which reduces K/V head count), MLA keeps full-rank attention expressiveness while compressing *what gets stored*. Per the DeepSeek-V2 paper, MLA can match or outperform standard MHA in modeling quality while being cache-efficient.

## Key Points

- MLA was introduced in DeepSeek-V2 (2024); used in DeepSeek-V3.
- Core idea: instead of caching K and V tensors, cache a low-rank compressed latent vector c; K and V are reconstructed at attention time from c via learned projections.
- Cache savings: the compressed latent is much smaller than H × d_head K/V matrices.
- Quality: DeepSeek-V2 paper reports MLA matches or exceeds MHA quality — unlike GQA, this is not a quality tradeoff, it is a quality-preserving efficiency technique.
- Implementation complexity is higher than GQA: requires the up-projection (latent → K/V) at each attention step.
- "MLA shrinks the cache by compressing what gets stored rather than by reducing how many K/Vs are stored." — Raschka (2026).

## Mechanism (Sketch)

In standard MHA, at each layer the KV cache stores:
`K_cache = [K_1, K_2, ..., K_t]` and `V_cache = [V_1, ..., V_t]`

In MLA:
1. A **down-projection** compresses hidden state h → latent c (dim much smaller than H × d_head).
2. The latent c is cached.
3. At attention time, **up-projections** reconstruct K and V from c.

The cache holds c instead of full K/V, achieving compression equal to (H × d_head) / d_latent.

## Comparison to GQA

| Aspect | GQA | MLA |
|---|---|---|
| Compression approach | Fewer K/V heads | Compressed latent instead of K/V |
| Quality tradeoff | Small but present | Claimed quality-preserving or better |
| Implementation | Straightforward | More complex (up-projection at attention time) |
| Primary use case | Most modern models | DeepSeek family |
| Cache reduction | Proportional to head grouping | Proportional to latent dimension |

## Connections

- [[DeepSeek-V3]] — Uses MLA; see that page for architecture details.
- [[Grouped-Query Attention]] — The main alternative approach to KV cache reduction.
- [[Multi-Head Attention]] — The baseline MLA improves upon.

## Open Questions

- How does MLA behave under quantization? DeepSeek-V3 uses FP8; the latent vector may have different quantization sensitivity than K/V directly.
- Is MLA's quality advantage over MHA robust across model scales, or specific to DeepSeek's training regime?
- Why hasn't MLA been adopted more widely outside DeepSeek? Implementation complexity? Licensing?

## Sources

- raschka-attention-variants-2026
