---
title: "Attention Is All You Need"
type: paper
tags: [transformer, attention, nlp, architecture, seminal]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[Transformer Architecture]], [[Attention Mechanism]], [[Multi-Head Attention]], [[Positional Encoding]], [[Ashish Vaswani]], [[Google Brain]]
status: current
---

# Attention Is All You Need

**Authors:** [[Ashish Vaswani]], [[Noam Shazeer]], Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin
**Affiliation:** Google Brain / Google Research
**Year:** 2017
**Venue:** NeurIPS 2017
**Source slug:** `vaswani-attention-2017`

---

## Summary

This paper introduced the **Transformer**, a sequence-to-sequence architecture built entirely on self-attention — no recurrence (RNN/LSTM), no convolutions. At time of publication it achieved state-of-the-art on English-to-German and English-to-French translation while being significantly faster to train. It is the most cited and most consequential ML paper of the 2010s; every major language model, vision transformer, and multimodal system derives from it.

## Key Points

- Proposes **scaled dot-product attention**: `Attention(Q,K,V) = softmax(QKᵀ/√d_k)V`
- Extends to **multi-head attention**: H parallel attention heads concatenated and projected; allows attending to different subspaces simultaneously
- Replaces recurrence with **positional encodings** (sinusoidal) to inject sequence order
- Full architecture: encoder stack + decoder stack, each with self-attention, cross-attention (decoder only), and position-wise FFN sublayers, with residual connections and layer norm throughout
- Training on 8 P100 GPUs; English-German: 28.4 BLEU (new SOTA at the time)
- Parallelizable: unlike RNNs, all positions computed simultaneously → major training speed gains

## Architecture Detail

```
Input → Embedding + Positional Encoding
       ↓
Encoder (N=6 identical layers):
  └─ Multi-Head Self-Attention
  └─ Add & Norm
  └─ Feed-Forward Network (d_ff=2048)
  └─ Add & Norm

Decoder (N=6 identical layers):
  └─ Masked Multi-Head Self-Attention  ← prevents attending to future positions
  └─ Add & Norm
  └─ Multi-Head Cross-Attention (keys/values from encoder)
  └─ Add & Norm
  └─ Feed-Forward Network
  └─ Add & Norm
       ↓
Linear + Softmax → Output probabilities
```

**Key hyperparameters (base model):** d_model=512, h=8 heads, d_k=d_v=64, d_ff=2048, N=6 layers, dropout=0.1

## Why It Mattered

1. **Parallelism:** RNNs process tokens sequentially; Transformers process all tokens in parallel → training is orders of magnitude faster
2. **Long-range dependencies:** Self-attention has O(1) path length between any two positions (vs. O(n) for RNNs) → better at capturing long-range structure
3. **General architecture:** Turned out to work far beyond translation — language modeling, vision, audio, protein folding, code generation

## Connections

- [[Attention Mechanism]] — the core primitive; this paper gave it its canonical form
- [[Multi-Head Attention]] — the multi-head extension introduced here
- [[Positional Encoding]] — sinusoidal encoding proposed here; later papers tried learned encodings, RoPE, ALiBi
- [[Transformer Architecture]] — the full architecture defined in this paper
- [[Scaling Laws]] — later work (Kaplan et al. 2020) would show that scaling Transformers follows power laws
- [[Google Brain]] — institutional home of most authors

## Open Questions

- Why does multi-head attention work so much better than single-head? (Partially answered by mechanistic interpretability work)
- Why sinusoidal positional encodings? Later work largely moved to learned or relative encodings.
- The paper assumes fixed context length; extrapolation to longer sequences became a major later challenge.

## Sources

- `vaswani-attention-2017`
