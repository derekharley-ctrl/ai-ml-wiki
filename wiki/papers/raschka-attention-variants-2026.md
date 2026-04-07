---
title: "raschka-attention-variants-2026"
type: paper
tags: [attention, gqa, mla, sparse-attention, hybrid-architectures, efficiency, kv-cache]
created: 2026-04-07
updated: 2026-04-07
sources: [raschka-attention-variants-2026]
related: [[Attention Mechanism]], [[Multi-Head Attention]], [[Grouped-Query Attention]], [[Multi-Head Latent Attention]], [[Hybrid Architectures]], [[DeepSeek-V3]], [[Flash Attention]]
status: current
---

## Summary

Raschka (March 2026) surveys seven attention variants used in modern LLMs, tracing the arc from standard Multi-Head Attention through efficiency-focused GQA and MLA to the emerging frontier of hybrid architectures that mix attention with linear/SSM layers. The central thesis: the field is converging on efficiency-first designs for long-context applications, with hybrid architectures the next frontier.

**Source:** Ahead of AI newsletter. URL: https://magazine.sebastianraschka.com/p/visual-attention-variants

## Key Points

- Seven variants surveyed: MHA, GQA, MLA, Sliding Window Attention, DeepSeek Sparse Attention, Gated Attention, Hybrid Architectures.
- KV cache size is the primary efficiency constraint being attacked by GQA, MLA, and SWA — each via a different strategy.
- GQA (multiple query heads share K/V projections) is the practical standard for smaller/mid-scale models: easier to implement and robust.
- MLA (DeepSeek-V2) compresses *what gets stored* rather than reducing K/V head count; can outperform MHA in modeling quality while being more cache-efficient.
- Hybrid architectures (Mamba-2, GatedDeltaNet, Lightning Attention alternating with periodic full-attention layers) are the emerging frontier; Qwen3.5 and Kimi K2 as leading examples.
- The local-to-global attention layer ratio in hybrid/SWA models is a tunable hyperparameter; common patterns are 3:1 to 5:1.

## Variants Summary

| Variant | Key Mechanism | Primary Benefit | Example Models |
|---|---|---|---|
| MHA | H parallel heads, separate Q/K/V per head | Expressiveness | Llama 2, BERT |
| GQA | Multiple Q heads share K/V projections | Reduced KV cache | Llama 3, most modern models |
| MLA | Compressed latent cached instead of K/V | Quality + KV cache reduction | DeepSeek-V2/V3 |
| SWA | Each token attends to local window only | O(n) long-context cost | Mistral 7B |
| DSA | Learned sparse indexer selects top-k positions | Adaptive context; no fixed locality | DeepSeek models |
| Gated | Output gating + normalized Q/K | Training stability | Hybrid models |
| Hybrid | Most layers are linear/SSM; periodic full attention | Throughput + quality | Qwen3.5, Kimi K2 |

## Key Quotes

> "GQA remains appealing because it is robust, easier to implement" than newer alternatives.

> "MLA shrinks the cache by compressing what gets stored rather than by reducing how many K/Vs are stored."

## Connections

- [[Multi-Head Attention]] — MHA is the baseline that all variants modify.
- [[Grouped-Query Attention]] — GQA detail page.
- [[Multi-Head Latent Attention]] — MLA detail page; first appeared in DeepSeek-V2.
- [[DeepSeek-V3]] — Uses both MLA and DSA.
- [[Hybrid Architectures]] — Emerging trend combining attention with linear/SSM layers.
- [[Flash Attention]] — IO-aware exact attention implementation; orthogonal to the variant taxonomy here (FlashAttention can implement any of these variants).

## Sources

- raschka-attention-variants-2026
