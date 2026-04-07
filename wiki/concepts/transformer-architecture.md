---
title: "Transformer Architecture"
type: concept
tags: [transformer, architecture, core-concept, nlp, deep-learning]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[Attention Mechanism]], [[Multi-Head Attention]], [[Positional Encoding]], [[Scaling Laws]], [[vaswani-attention-2017]]
status: current
---

# Transformer Architecture

## Summary

The Transformer is a neural network architecture built entirely on self-attention and feed-forward layers, first proposed by Vaswani et al. (2017) for sequence-to-sequence tasks. It became the universal architecture for NLP by 2019 (BERT, GPT-2), and subsequently dominated vision (ViT, 2020), audio, protein structure (AlphaFold 2), code generation, and multimodal systems. As of 2026 it remains the foundation of every major frontier AI system.

## Key Points

- **No recurrence:** Processes all positions in parallel; unlike RNNs, does not have sequential bottleneck
- **No convolutions:** Attention replaces local feature extraction
- **Core block:** Multi-Head Self-Attention → Add & Norm → FFN → Add & Norm (with residual connections around each sublayer)
- **Encoder-decoder vs. decoder-only:** Original paper used both; GPT family uses decoder-only; BERT uses encoder-only
- **Depth over width:** Scaling in practice stacks many identical layers (depth) as much as widening hidden dimensions
- **LayerNorm:** Applied pre- or post-attention (pre-norm has become standard for stability at scale)

## Architecture Variants

| Variant | Examples | Use case |
|---|---|---|
| Encoder-Decoder | Original Transformer, T5, BART | Seq2seq (translation, summarization) |
| Decoder-only | GPT family, Claude, Llama, Gemini | Autoregressive language modeling |
| Encoder-only | BERT, RoBERTa | Classification, embedding |
| Prefix LM | PaLM, UL2 | Hybrid: bidirectional prefix, causal suffix |

## Key Hyperparameters

- `d_model` — hidden dimension (e.g. 512, 768, 4096, 8192)
- `n_heads` — number of attention heads
- `d_ff` — FFN intermediate dimension (typically 4× d_model)
- `n_layers` — number of stacked blocks
- `context_length` — maximum sequence length

## Why It Dominated

1. **Parallelism** → massive GPU utilization; RNNs wasted GPU throughput on sequential ops
2. **Expressivity** → attention can represent any pairwise relationship between tokens
3. **Scalability** → performance improves smoothly with scale (see [[Scaling Laws]])
4. **General** → same architecture, different data/training → language, vision, audio, biology

## Connections

- [[Attention Mechanism]] — the core primitive of every Transformer block
- [[Multi-Head Attention]] — the standard multi-head form used in practice
- [[Positional Encoding]] — required because attention is permutation-invariant
- [[Scaling Laws]] — Transformers are the vehicle for scaling; laws describe how they improve
- [[vaswani-attention-2017]] — original paper

## Open Questions

- Will the Transformer be displaced? (Mamba/SSMs, RWKV, and other linear-complexity models are active challengers as of 2025)
- What is the right way to handle very long contexts? (RoPE extrapolation, sliding window, retrieval augmentation)
- Is depth (layers) or width (dimensions) more important for capability?

## Sources

- `vaswani-attention-2017`
