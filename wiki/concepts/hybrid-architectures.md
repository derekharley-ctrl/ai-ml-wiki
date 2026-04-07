---
title: "Hybrid Architectures"
type: concept
tags: [architecture, hybrid, mamba, ssm, linear-attention, efficiency, long-context]
created: 2026-04-07
updated: 2026-04-07
sources: [raschka-attention-variants-2026]
related: [[Attention Mechanism]], [[Transformer Architecture]], [[Grouped-Query Attention]], [[Multi-Head Latent Attention]], [[Mixture of Experts]]
status: stub
---

## Summary

Hybrid architectures replace most transformer attention layers with cheaper linear or state-space model (SSM) layers — Mamba-2, GatedDeltaNet, Lightning Attention — while preserving a small number of periodic full-attention layers for precise retrieval tasks. The motivation: full attention is O(n²) in sequence length; linear/SSM alternatives are O(n) but weaker at precise lookups. Interleaving a small fraction of full-attention layers recovers retrieval capability at substantially lower cost. As of 2025–2026, Qwen3.5 and Kimi K2/Kimi Linear are leading examples.

## Key Points

- Pure SSM models (Mamba) struggle with precise in-context retrieval; hybrid models recover this by inserting periodic full-attention layers.
- Typical ratio: 3:1 to 5:1 (linear/SSM layers per full-attention layer) — tunable hyperparameter.
- Qwen3.5 adopted a hybrid architecture and was "promoted from side-project to flagship" — strong signal this approach has landed.
- Kimi K2 / Kimi Linear: another prominent hybrid; demonstrates applicability at frontier scale.
- Raschka (2026) describes this as "a success" and suggests wider adoption ahead.
- Hybrid models are distinct from MoE: MoE is about parameter routing (which experts activate); hybrid is about layer type (which operations run on every token).

## Open Questions

- What is the optimal ratio of full-attention to linear/SSM layers, and does it depend on task type?
- Do hybrid architectures change the scaling law exponents relative to pure transformers?
- How does MLA (compressed KV cache) interact with hybrid designs? Can you combine both?
- Long-context performance: do hybrid models match full-attention transformers on retrieval-heavy tasks (e.g., NIAH)?

## Sources

- raschka-attention-variants-2026
