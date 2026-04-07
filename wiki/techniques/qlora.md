---
title: "QLoRA (Quantized LoRA)"
type: technique
tags: [fine-tuning, quantization, peft, efficiency, qlora]
created: 2026-04-07
updated: 2026-04-07
sources: [dettmers-qlora-2023]
related: [[LoRA]], [[Fine-Tuning]], [[Quantization]], [[GPT-OSS 120B]], [[Llama]]
status: current
---

## Summary

QLoRA (Dettmers et al., 2023) extends LoRA by quantizing the frozen base model to 4-bit NormalFloat (NF4) before fine-tuning. Gradients backpropagate through the frozen 4-bit model into LoRA adapters in full precision. Enables fine-tuning a 65B parameter model on a single 48GB GPU — previously impossible. The Guanaco models trained with QLoRA reached 99.3% of ChatGPT performance on Vicuna benchmark after 24 hours of training.

**Paper:** Dettmers, Pagnoni, Holtzman, Zettlemoyer (2023), arXiv:2305.14314

## Key Points

- Base model stored in **4-bit NF4** (NormalFloat 4); LoRA adapters in BF16
- Gradients flow through quantized weights to train LoRA adapters in full precision
- 65B model fine-tunable on a **single 48GB GPU** (A6000/RTX 3090 24GB for 7B)
- 99.3% of ChatGPT performance on Vicuna benchmark from 24h of training on 7B model
- Three innovations: NF4 quantization, double quantization, paged optimizers

## The Three Innovations

### 1. 4-bit NormalFloat (NF4)
A new quantization data type designed specifically for normally distributed neural network weights. Information-theoretically optimal for the weight distributions found in LLMs (which are approximately normal). Better quality at 4 bits than standard INT4 or FP4 for this use case.

### 2. Double Quantization
Quantizes the quantization constants themselves. Standard 4-bit quantization stores one FP32 scaling constant per 64 weights (~0.5 bits overhead per weight). Double quantization quantizes these constants to 8-bit, reducing overhead to ~0.37 bits per weight — a small but meaningful memory saving at scale.

### 3. Paged Optimizers
Uses NVIDIA's unified memory to page optimizer states (which are large in Adam: 2× the model size in FP32) to CPU RAM during memory spikes (e.g., long sequences in a batch). Prevents out-of-memory crashes from occasional memory spikes without permanently moving data to CPU.

## Memory Comparison

| Method | Model | VRAM Required |
|--------|-------|---------------|
| Full fine-tuning | 7B | ~112GB (FP32 weights + gradients + Adam) |
| LoRA (BF16 base) | 7B | ~28GB |
| **QLoRA (NF4 base)** | **7B** | **~10GB** |
| QLoRA (NF4 base) | 65B | ~48GB |
| QLoRA (NF4 base) | 120B (GPT-OSS) | ~65GB |

## LoRA vs. QLoRA

| | LoRA | QLoRA |
|--|------|-------|
| Base model precision | BF16/FP16 | 4-bit NF4 |
| Adapter precision | BF16 | BF16 |
| Gradient flow | Through full-precision base | Through dequantized weights |
| Memory saving vs. full FT | 3× | ~10× |
| Quality vs. full FT | Matches | Near-matches (small gap) |

## Connections

- [[LoRA]] — QLoRA builds on LoRA; same adapter structure, adds base model quantization
- [[Quantization]] — NF4 is a quantization technique; QLoRA combines quantization + PEFT
- [[GPT-OSS 120B]] — Unsloth guide uses QLoRA; 65GB VRAM for fine-tuning 120B
- [[Fine-Tuning]] — QLoRA is the dominant approach for fine-tuning frontier models on consumer/single-GPU hardware

## Sources

- `dettmers-qlora-2023` — arXiv:2305.14314
