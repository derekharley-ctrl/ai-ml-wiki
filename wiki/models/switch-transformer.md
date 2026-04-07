---
title: "Switch Transformer"
type: model
tags: [google, moe, t5, scaling, sparse]
created: 2026-04-07
updated: 2026-04-07
sources: [huggingface-moe-blog-2024, wolfe-moe-llms-2024, grootendorst-moe-visual-2024]
related: [[Mixture of Experts]], [[Expert Routing]], [[T5]], [[Google Brain]], [[ST-MoE]]
status: draft
---

## Summary

Switch Transformers (Fedus et al., 2022, Google Brain) is the foundational paper that made MoE practical for large-scale LLM training. It simplified routing to top-1 (single expert per token), introduced the auxiliary load-balancing loss, and demonstrated a 7× pretraining speedup over [[T5]] at equivalent compute. Scaled up to 1.6T parameters using 2048 experts. Every subsequent MoE LLM builds on the concepts introduced here.

## Key Points

- **Top-1 routing**: each token processed by exactly one expert — simplest possible routing; lower communication overhead than top-2
- **Auxiliary load-balancing loss**: penalizes imbalanced routing; computed as dot product of (fraction of tokens dispatched to each expert) × (fraction of router probability for each expert)
- **Capacity factor**: `Capacity = capacity_factor × (tokens_per_batch / num_experts)` — tokens exceeding capacity are dropped or passed via residual
- 7× faster pretraining than dense [[T5]] at equivalent parameter count
- Scales to 1.6T parameters with 2048 experts
- T5-based encoder-decoder architecture
- Showed single-expert routing competitive with multi-expert when properly regularized

## Architecture

Switch Transformer inserts MoE layers every other layer in a T5 stack. Each MoE layer replaces the standard dense FFN with N expert FFNs + a router. The router is a single linear layer followed by softmax; argmax selects the one expert.

Key simplification over prior MoE work (Shazeer et al. 2017): instead of top-2 routing with noisy gating, pure top-1 routing with the auxiliary loss achieves comparable or better results while being significantly cheaper to run in a distributed setting (each token moves to exactly one worker).

## Capacity Factor in Practice

- `capacity_factor > 1`: buffer for uneven token distribution; excess tokens don't get dropped
- `capacity_factor = 1`: strict; tokens overflowing an expert are dropped (passed through residual)
- Recommended start: top-1 routing with capacity_factor = 1.25
- At inference: can often use capacity_factor = 1.0

## Training Stability

Switch Transformers noted instability at larger scales with bfloat16. Subsequent work (ST-MoE, 2022) added the **router z-loss** to stabilize training by penalizing large logits entering the gating softmax.

## Lineage

- Precursor: [[Noam Shazeer]] et al. (2017) — "Sparsely-Gated MoE"; introduced top-2 routing with noisy gating to Transformers
- Switch Transformer: simplified to top-1; scaled to 1.6T
- ST-MoE (2022): added router z-loss for stability
- GShard (2021): top-2 routing at scale for multilingual translation
- Mixtral 8x7B (2023): applied MoE to decoder-only LLMs for open-source community

## Connections

- [[Mixture of Experts]] — parent concept; Switch Transformer is its breakthrough application
- [[Expert Routing]] — introduced the canonical auxiliary load-balancing loss
- [[Noam Shazeer]] — invented the sparsely-gated MoE (2017) that Switch Transformer builds on
- [[T5]] — base architecture; Switch Transformer is a sparse T5 variant
- [[Google Brain]] — institutional home

## Open Questions

- Is top-1 routing actually sufficient vs. top-2 for decoder-only models at scale? (Evidence mixed post-Mixtral)
- How does the auxiliary loss weight α need to be tuned? (Under-tuning → collapse; over-tuning → hurts quality)

## Sources

- `huggingface-moe-blog-2024`
- `wolfe-moe-llms-2024`
- `grootendorst-moe-visual-2024`
