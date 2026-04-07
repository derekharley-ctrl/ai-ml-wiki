---
title: "Positional Encoding"
type: technique
tags: [attention, transformer, position, technique]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[Attention Mechanism]], [[Transformer Architecture]], [[Multi-Head Attention]]
status: draft
---

# Positional Encoding

## Summary

Self-attention is permutation-invariant — it produces the same output regardless of the order of input tokens. Positional encoding breaks this symmetry by adding position information to token embeddings before they enter the attention layers. The original Transformer used fixed sinusoidal encodings; modern large models overwhelmingly use learned rotary encodings (RoPE).

## Key Points

- **Why needed:** Without positional encoding, "dog bites man" and "man bites dog" are identical to the model
- **Original (Vaswani 2017):** Sinusoidal — `PE(pos, 2i) = sin(pos / 10000^(2i/d_model))`, `PE(pos, 2i+1) = cos(...)`
  - Fixed, not learned; allows extrapolation to sequence lengths not seen during training (in principle)
  - Added to token embeddings before the first layer
- **Absolute learned:** Replace sinusoidal with a learned embedding table indexed by position (BERT, GPT-2)
  - Cannot generalize beyond training context length

## Major Variants

| Method | Used in | Key property |
|---|---|---|
| Sinusoidal | Original Transformer | Fixed; extrapolation limited in practice |
| Absolute learned | BERT, GPT-2 | Simple; hard context ceiling |
| Relative (Shaw et al.) | Transformer-XL | Encodes relative distances; better for long context |
| RoPE | Llama, Mistral, Gemma, Claude | Rotates Q/K in complex space; excellent length generalization with extensions |
| ALiBi | BLOOM, MPT | Linear bias on attention scores; good zero-shot length extrapolation |
| NoPE | Some recent models | No positional encoding; model infers position from causal mask alone |

## RoPE Detail (stub)

Rotary Position Embedding (RoPE) applies a rotation matrix to Q and K vectors based on position, such that the dot product `Q_m · K_n` depends only on the relative position `m-n`. Introduced by Su et al. (2021). Extended by YaRN, LongRoPE for extrapolation beyond training length.

## Connections

- [[Attention Mechanism]] — positional encoding compensates for attention's permutation invariance
- [[Transformer Architecture]] — applied at the input stage; affects behavior throughout
- [[Multi-Head Attention]] — RoPE applied to Q/K inside each attention head

## Open Questions

- Can models truly reason about long-range position, or do they just pattern-match on position-adjacent features?
- What is the best method for extending context length of a trained model?

## Sources

- `vaswani-attention-2017`
