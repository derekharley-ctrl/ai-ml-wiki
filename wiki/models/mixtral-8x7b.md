---
title: "Mixtral 8x7B"
type: model
tags: [mistral, moe, open-weight, sparse, apache2]
created: 2026-04-07
updated: 2026-04-07
sources: [huggingface-moe-blog-2024, wolfe-moe-llms-2024]
related: [[Mixture of Experts]], [[Expert Routing]], [[Mistral AI]], [[Switch Transformer]]
status: draft
---

## Summary

Mixtral 8x7B is [[Mistral AI]]'s open-weight sparse MoE model (Apache 2.0) that brought MoE into the mainstream open-source ecosystem. It outperforms Llama 2 70B on most benchmarks while using only ~12.8B active parameters per token — roughly the compute cost of a 13B dense model — because only 2 of 8 experts fire per token. Released late 2023, it remains a reference point for efficient open-weight inference.

## Key Points

- **Total params**: ~47B | **Active params**: ~12.8B (2 of 8 experts per token)
- 8 experts per MoE layer, top-2 routing (K=2)
- 32K context length
- Outperforms Llama 2 70B on most benchmarks
- Roughly equivalent inference speed to a ~13B dense model despite 47B total parameters
- Apache 2.0 license
- **Expert specialization is token-syntactic, not topic-level** — same surface-form tokens consistently route to same experts regardless of surrounding context or subject matter

## Architecture

Mixtral uses a decoder-only transformer where standard FFN layers are replaced with MoE layers. Each MoE layer has 8 expert FFNs; the router selects the top-2 per token. Only the FFN layers are expert-specific; attention weights are shared across all tokens (not expert-specific).

The ~47B figure reflects total loaded parameters (all 8 experts in VRAM). Only 2 fire per forward pass, giving the ~12.8B active figure (~2 × 5.6B per expert, plus shared attention weights).

## Inference vs. Dense Comparison

| | Mixtral 8x7B | Llama 2 70B |
|---|---|---|
| Total params | ~47B | 70B |
| Active params | ~12.8B | 70B |
| VRAM required | ~47B (all experts loaded) | ~70B |
| Inference speed | ~13B dense equivalent | 70B dense |
| Quality (most benchmarks) | Higher | Lower |

The tradeoff: higher VRAM than a 13B model, but better quality; less VRAM than 70B, with comparable or better quality.

## Routing Analysis

Research on Mixtral's routing behavior found no meaningful topic or domain specialization at the expert level. Instead:
- The same token in different contexts tends to route to the same expert
- Consecutive tokens in a sequence tend to route to the same expert (sequential locality)
- Syntax-specific tokens (punctuation, function words) cluster strongly in specific experts

This suggests MoE learns token-level syntactic patterns, not semantic concepts — a non-obvious result with implications for how we think about what "specialization" means in MoE.

## Connections

- [[Mixture of Experts]] — architecture; Mixtral brought it to mainstream open source
- [[Expert Routing]] — top-2 routing; routing analysis findings documented here
- [[Switch Transformer]] — prior work; Switch used top-1, Mixtral uses top-2
- [[Mistral AI]] — released by Mistral, the French AI lab

## Open Questions

- Why top-2 rather than top-1? Mixtral doesn't document the ablation publicly.
- How was training data composed?

## Sources

- `huggingface-moe-blog-2024`
- `wolfe-moe-llms-2024`
