---
title: "Multi-Head Attention"
type: technique
tags: [attention, transformer, technique]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017, raschka-attention-variants-2026]
related: [[Attention Mechanism]], [[Transformer Architecture]], [[Positional Encoding]], [[Grouped-Query Attention]], [[Multi-Head Latent Attention]], [[Hybrid Architectures]]
status: current
---

# Multi-Head Attention

## Summary

Multi-Head Attention (MHA) runs H independent attention operations in parallel on linearly projected subspaces of the input, then concatenates and re-projects the results. The motivation: a single attention head can only attend to one type of relationship at a time; multiple heads can simultaneously capture syntax, coreference, positional relationships, and semantic roles.

## Key Points

- Each head h computes `head_h = Attention(QW_h^Q, KW_h^K, VW_h^V)` with its own learned projection matrices
- All heads concatenated: `MultiHead(Q,K,V) = Concat(head_1,...,head_H) · W^O`
- With H heads and d_model dimensions: each head operates in d_k = d_model / H dimensional subspace
- In the base Transformer: H=8 heads, d_model=512, d_k=d_v=64
- Total parameter count roughly the same as single-head with full dimension — multi-head is not more expensive if d_k scales with H

## Variants

MHA is the baseline. Modern variants all target KV cache reduction or long-context efficiency. See [[raschka-attention-variants-2026]] for a full survey.

- **[[Grouped-Query Attention]] (GQA):** Multiple Q heads share K/V projections; reduces KV cache by head-grouping factor. Practical standard for most 2023–2025 models (Llama 3, Mistral).
- **Multi-Query Attention (MQA):** Single K/V head shared across all Q heads; extreme KV cache reduction; used in Falcon, some PaLM variants. Special case of GQA with G=1.
- **[[Multi-Head Latent Attention]] (MLA):** DeepSeek-V2/V3 variant; caches a compressed latent vector instead of K/V directly; achieves GQA-level cache efficiency with claimed MHA-level (or better) quality.
- **Sliding Window Attention (SWA):** Each token attends only to a local window; reduces long-context cost to O(n); periodic global-attention layers preserve long-range communication.
- **DeepSeek Sparse Attention (DSA):** Learned sparse patterns via indexer-selector mechanism; adaptive vs. the fixed locality of SWA.
- **[[Hybrid Architectures]]:** Most layers replaced with linear/SSM ops (Mamba-2, GatedDeltaNet); periodic full-attention layers retained for precise retrieval. Qwen3.5 and Kimi K2 are leading examples.

## Connections

- [[Attention Mechanism]] — MHA extends single-head attention
- [[Transformer Architecture]] — MHA is the attention sublayer in every Transformer block
- [[Positional Encoding]] — works in concert; MHA provides the mixing, positional encoding provides the order

## Open Questions

- What do different heads specialize in? (Mechanistic interpretability has found induction heads, positional heads, etc.)
- Is the optimal number of heads a function of d_model, task, or data distribution?

## Sources

- vaswani-attention-2017
- raschka-attention-variants-2026
