---
title: "LoRA (Low-Rank Adaptation)"
type: technique
tags: [fine-tuning, peft, efficiency, adaptation, lora]
created: 2026-04-07
updated: 2026-04-07
sources: [hu-lora-2021]
related: [[QLoRA]], [[Fine-Tuning]], [[RLHF]], [[GPT-OSS 120B]], [[Transformer Architecture]]
status: current
---

## Summary

LoRA (Low-Rank Adaptation) is a parameter-efficient fine-tuning (PEFT) method that freezes all pretrained model weights and injects small trainable rank-decomposition matrices into each Transformer layer. Instead of updating W (a full d×d matrix), you train two small matrices A (d×r) and B (r×d) where r << d, and add their product BA to the frozen W at inference. Reduces trainable parameters by up to 10,000× and GPU memory by 3× compared to full fine-tuning of GPT-3 175B, with no added inference latency.

**Paper:** Hu et al. (2021), arXiv:2106.09685

## Key Points

- Freeze all pretrained weights; add trainable low-rank matrices A and B per layer
- Final weight: `W' = W + BA` where `W ∈ ℝ^{d×d}`, `A ∈ ℝ^{d×r}`, `B ∈ ℝ^{r×d}`, rank `r << d`
- Typically applied to query (Q) and value (V) projection matrices in attention layers
- **No inference latency**: BA can be merged into W before deployment: `W_merged = W + BA`
- 10,000× fewer trainable parameters vs. full fine-tuning of GPT-3 175B
- 3× GPU memory reduction vs. full fine-tuning
- Matches or exceeds full fine-tuning quality on RoBERTa, DeBERTa, GPT-2, GPT-3
- The rank `r` is the key hyperparameter: lower r = fewer parameters, potentially lower quality

## The Math

Standard fine-tuning: update all of W by gradient descent.

LoRA: decompose the update ΔW into two matrices:
```
ΔW = B × A
where A ∈ ℝ^{r×d} (randomly initialized)
      B ∈ ℝ^{d×r} (initialized to zero, so ΔW = 0 at start)
```

During training, only A and B receive gradients; W is frozen. At inference, merge: `W' = W + BA`.

The hypothesis: weight updates during fine-tuning are low-rank — the intrinsic dimensionality of the adaptation is much smaller than the model dimension. This is empirically validated.

## Why No Inference Latency

Because BA can be added directly to W before serving. The merged model is identical in architecture to the original — no extra modules, no extra forward pass computation. Contrast with adapter layers (inserted modules) which add latency.

## Typical Hyperparameters

- `r` (rank): 4, 8, 16, or 64 — lower for simple tasks, higher for complex ones
- `α` (scaling factor): controls magnitude of the LoRA update; often set to `r` or `2r`
- Which layers: Q and V in attention are standard; adding K, FFN layers can improve quality at cost of more parameters
- Dropout on A for regularization

## Connections

- [[QLoRA]] — extends LoRA with 4-bit quantization of the frozen base model; enables fine-tuning 65B models on a single 48GB GPU
- [[Fine-Tuning]] — LoRA is the dominant approach for efficient fine-tuning
- [[RLHF]] — LoRA is commonly used in the PPO stage to reduce memory
- [[GPT-OSS 120B]] — Unsloth guide recommends QLoRA for fine-tuning GPT-OSS on single GPU

## Open Questions

- What is the optimal rank r for a given task and model size?
- Should LoRA be applied to all linear layers or just attention?
- Does the low-rank assumption break down for large domain shifts?

## Sources

- `hu-lora-2021` — arXiv:2106.09685
