---
title: "Noam Shazeer"
type: person
tags: [researcher, transformer, moe, google-brain, character-ai]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017, huggingface-moe-blog-2024]
related: [[Transformer Architecture]], [[Mixture of Experts]], [[Switch Transformer]], [[Google Brain]], [[Multi-Head Attention]]
status: stub
---

## Summary

Noam Shazeer is one of the most impactful researchers in modern deep learning: co-author of both "Attention Is All You Need" (2017, co-inventor of the Transformer) and "Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer" (2017, which introduced MoE to Transformers). Later founded Character.AI. His two 2017 papers underpin essentially all frontier LLMs.

## Key Contributions

- **Co-inventor of the Transformer** — [[vaswani-attention-2017]]; contributed scaled dot-product attention formulation and the overall architecture
- **Inventor of sparsely-gated MoE** (Shazeer et al. 2017) — introduced top-K routing with noisy gating to Transformers; the direct precursor to [[Switch Transformer]], [[Mixtral 8x7B]], and every modern MoE model
- **Multi-Query Attention (MQA)** — single shared K/V head across all Q heads; widely adopted for inference efficiency (Falcon, PaLM variants)

## Affiliations

- [[Google Brain]] — where both landmark 2017 papers were written
- Character.AI — co-founded after leaving Google

## Open Questions

- Full career timeline and current work (expand when sourced).

## Sources

- `vaswani-attention-2017`
- `huggingface-moe-blog-2024`
