---
title: "Multi-Head Attention"
type: technique
tags: [attention, transformer, technique]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[Attention Mechanism]], [[Transformer Architecture]], [[Positional Encoding]]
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

- **Grouped-Query Attention (GQA):** Fewer K/V heads than Q heads; reduces KV cache size at inference → used in Llama 2/3, Gemma, Mistral
- **Multi-Query Attention (MQA):** Single K/V head shared across all Q heads; extreme KV cache reduction; used in Falcon, some PaLM variants
- **Multi-Latent Attention (MLA):** DeepSeek's variant; compresses KV into a latent vector; achieves GQA-level cache efficiency with closer-to-MHA quality

## Connections

- [[Attention Mechanism]] — MHA extends single-head attention
- [[Transformer Architecture]] — MHA is the attention sublayer in every Transformer block
- [[Positional Encoding]] — works in concert; MHA provides the mixing, positional encoding provides the order

## Open Questions

- What do different heads specialize in? (Mechanistic interpretability has found induction heads, positional heads, etc.)
- Is the optimal number of heads a function of d_model, task, or data distribution?

## Sources

- `vaswani-attention-2017`
