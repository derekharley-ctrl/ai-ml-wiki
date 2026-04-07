---
title: "Grouped-Query Attention"
type: technique
tags: [attention, efficiency, kv-cache, inference, gqa]
created: 2026-04-07
updated: 2026-04-07
sources: [raschka-attention-variants-2026]
related: [[Multi-Head Attention]], [[Multi-Head Latent Attention]], [[Flash Attention]], [[Attention Mechanism]], [[Llama Family]]
status: current
---

## Summary

Grouped-Query Attention (GQA) is a memory-efficient attention variant where multiple query heads share the same key-value projections. This reduces KV cache size proportionally to the grouping factor, cutting inference memory without major architectural changes or significant quality loss. GQA is the dominant attention variant in modern open-weight models (Llama 3, most 2023–2025 models).

## Key Points

- Standard MHA: each query head has its own K and V projections → large KV cache.
- GQA: G query heads share one K/V pair → KV cache reduces by factor G.
- Special cases: G=H (each head has own K/V) = MHA; G=1 (all heads share one K/V) = Multi-Query Attention (MQA).
- GQA was introduced in Ainslie et al. (2023) as a middle ground between MHA and MQA.
- The quality tradeoff is small: GQA with G≈4–8 matches MHA quality closely.
- "GQA remains appealing because it is robust, easier to implement" than MLA — Raschka (2026).
- Llama 3 uses GQA with 8 key-value heads for the 8B and 70B models.

## How It Works

In standard MHA with H heads:
- H query projections W^Q_i
- H key projections W^K_i
- H value projections W^V_i
- KV cache: 2 × H × seq_len × d_head per layer

In GQA with G groups (G < H):
- H query projections (unchanged)
- G key projections (shared across H/G query heads each)
- G value projections (shared)
- KV cache: 2 × G × seq_len × d_head per layer → reduction factor H/G

The query still has full capacity to differentiate its attention patterns; only the K/V side is shared.

## When to Use

GQA is the default choice for new model architectures unless memory is not a constraint. It is simpler to implement than MLA and offers most of the efficiency gain at large scales. MLA (DeepSeek-V2) is preferable when quality at extreme scale is paramount and implementation complexity is acceptable.

## Connections

- [[Multi-Head Attention]] — GQA is a generalization of MHA; MHA is the G=H special case.
- [[Multi-Head Latent Attention]] — Alternative KV cache compression strategy; compresses representations rather than reducing head count.
- [[Llama Family]] — Llama 3 uses GQA throughout.
- [[Flash Attention]] — IO-aware implementation technique; orthogonal to GQA (FlashAttention can implement GQA efficiently).

## Open Questions

- Is there a theoretically principled grouping factor G, or is it purely empirical?
- Does GQA's shared K/V create any systematic attention patterns that differ from MHA at large scale?

## Sources

- raschka-attention-variants-2026
