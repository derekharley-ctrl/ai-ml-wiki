---
title: "Sparse Activation"
type: concept
tags: [efficiency, sparsity, moe, conditional-compute]
created: 2026-04-07
updated: 2026-04-07
sources: [huggingface-moe-blog-2024, wolfe-moe-llms-2024]
related: [[Mixture of Experts]], [[Expert Routing]], [[Transformer Architecture]]
status: stub
---

## Summary

Sparse activation is the principle of activating only a subset of a model's parameters for each input, rather than all parameters (dense activation). It decouples parameter count from compute: a model can be very large (many parameters) while remaining computationally efficient (few parameters active per forward pass). [[Mixture of Experts]] is the dominant implementation in LLMs.

## Key Points

- **Dense model**: every parameter activated for every input — compute scales linearly with parameter count
- **Sparse model**: only a fraction of parameters activated per input — compute is sub-linear in parameter count
- MoE is conditional computation: which experts activate depends on the input
- Enables scaling to very large parameter counts without proportional training/inference cost increase
- Cost: all parameters must still fit in memory (VRAM), even if not all activate per token

## Relationship to MoE

[[Mixture of Experts]] is the primary form of sparse activation in modern LLMs. The router decides which expert FFNs to activate per token. Other forms of sparse activation exist (e.g., sparse attention, activation sparsity in ReLU networks) but MoE is the dominant approach for parameter-count scaling.

## Open Questions

- Are there forms of sparse activation beyond MoE that scale as well?
- Can sparse activation be applied to attention layers (not just FFN layers)?

## Sources

- `huggingface-moe-blog-2024`
- `wolfe-moe-llms-2024`
