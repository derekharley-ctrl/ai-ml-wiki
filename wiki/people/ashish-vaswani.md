---
title: "Ashish Vaswani"
type: person
tags: [researcher, transformer, google-brain, attention]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[Transformer Architecture]], [[Attention Mechanism]], [[Multi-Head Attention]], [[Positional Encoding]], [[Google Brain]], [[Noam Shazeer]], [[vaswani-attention-2017]]
status: current
---

## Summary

Ashish Vaswani is the lead author of "Attention Is All You Need" (Vaswani et al., 2017) — the paper introducing the Transformer architecture. His work is among the most cited in the history of machine learning, underpinning essentially every large language model, image model, and multimodal system developed since 2017. He was a researcher at Google Brain at the time of the Transformer paper and later co-founded Essential AI.

## Key Contributions

- **Lead author of [[vaswani-attention-2017]]** — introduced the Transformer; eliminated recurrence (RNNs) in favor of pure self-attention; the foundational architecture of modern deep learning
- **Scaled dot-product attention formulation** — the `QK^T / √d_k · V` operation that became the standard attention computation
- **Multi-head attention** — the idea of running multiple attention operations in parallel, attending to different representation subspaces
- **Positional encoding** — sinusoidal positional encodings injected at the embedding layer to restore sequence order information

## The Transformer Paper Context

"Attention Is All You Need" was written at Google Brain (2017) with seven co-authors, including [[Noam Shazeer]], Niki Uszkoreit, Llion Jones, Aidan Gomez, Łukasz Kaiser, and Illia Polosukhin. The paper was motivated by eliminating the sequential bottleneck in RNN/LSTM-based seq2seq models, which prevented parallelization during training. The result — a fully attention-based encoder-decoder — achieved new state of the art on WMT translation benchmarks while being faster to train than recurrent alternatives.

The full author list of this paper has been called the "Transformer diaspora": most co-authors subsequently left Google to found AI companies (Essential AI, Cohere, Inceptive, others).

## Affiliations

| Period | Organization |
|---|---|
| ~2017 | [[Google Brain]] — Transformer paper |
| 2022+ | Essential AI — co-founder |

**Essential AI**: founded in 2022 with other Google Alumni; builds enterprise-focused AI models and infrastructure.

## Connections

- [[vaswani-attention-2017]] — the paper he led
- [[Transformer Architecture]] — the architecture he introduced
- [[Multi-Head Attention]] — mechanism he co-developed
- [[Positional Encoding]] — component he contributed
- [[Noam Shazeer]] — co-author on the Transformer paper; also co-invented MoE the same year
- [[Google Brain]] — research home at time of paper

## Sources

- `vaswani-attention-2017` — arXiv:1706.03762
