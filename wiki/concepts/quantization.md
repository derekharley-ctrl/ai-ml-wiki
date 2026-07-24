---
title: "Quantization"
type: concept
tags: [quantization, compression, inference, efficiency, int8, int4, nf4, gguf, fp8]
created: 2026-06-02
updated: 2026-06-02
sources: [dettmers-qlora-2023]
related: [[QLoRA]], [[Inference]], [[Fine-Tuning]], [[Distillation]], [[Pre-Training]]
status: draft
---

## Summary

Quantization reduces the numerical precision of model weights (and optionally activations) from 32-bit or 16-bit floating point to lower-precision formats such as 8-bit integers (INT8) or 4-bit integers (INT4). The result is a smaller, faster model at the cost of some accuracy. Quantization is the primary technique enabling frontier-class models to run on consumer hardware, and is a standard step in any production inference pipeline.

## Key Points

- Standard training uses FP32 (32-bit) or BF16/FP16 (16-bit). Quantization maps these to smaller discrete formats.
- Memory reduction is proportional: FP16 → INT8 halves VRAM; FP16 → INT4 reduces to one quarter.
- Accuracy loss is small at INT8, moderate but usually acceptable at INT4, more significant below 4-bit.
- Two main types: **post-training quantization (PTQ)** (quantize a trained model, no further training) and **quantization-aware training (QAT)** (simulate quantization during training to reduce degradation).
- **GGUF** (llama.cpp) is the dominant format for local quantized inference on CPU and consumer GPUs.
- DeepSeek-V3 used **FP8 training** — an unusual case of quantized computation during pre-training itself, not just inference.

## Precision Formats

| Format | Bits | Bytes/param | 7B model VRAM | Notes |
|---|---|---|---|---|
| FP32 | 32 | 4 | ~28 GB | Training master weights; rarely used at inference |
| BF16 / FP16 | 16 | 2 | ~14 GB | Standard inference; good range (BF16) or precision (FP16) |
| INT8 | 8 | 1 | ~7 GB | Minimal quality loss; common in production |
| NF4 / INT4 | 4 | 0.5 | ~3.5 GB | QLoRA and local inference; noticeable but tolerable loss |
| INT2–3 | 2–3 | 0.25–0.375 | <3 GB | Significant degradation; experimental |

**NF4 (Normal Float 4)** — used in QLoRA — allocates the 16 discrete values of 4-bit precision according to the normal distribution of pretrained weights, minimising quantization error vs. uniform INT4.

## How Quantization Works

The core operation: map a range of floating-point values to a fixed set of integer buckets.

```
Quantize:  q = round(x / scale) + zero_point
Dequantize: x̂ = (q - zero_point) × scale
```

Scale and zero_point are calibrated per-layer (or per-channel) to minimise reconstruction error. During inference, weights are stored quantized and dequantized on the fly before matrix multiplication — or on modern hardware, dedicated INT8/INT4 compute units run directly on quantized values.

## Compute & Speed Impact

- Inference speed increases because smaller datatypes require fewer memory bandwidth cycles to load from VRAM.
- H100 and A100 GPUs have dedicated INT8 and FP8 Tensor Cores that execute faster than FP16 for supported operations.
- Quantization is primarily a **memory bandwidth** improvement. Arithmetic compute cost is secondary on GPU-bottlenecked workloads.
- On NVIDIA hardware, CUDA-backed libraries handle quantization transparently: **bitsandbytes** (INT8/NF4), **GPTQ**, **AWQ**.

## Quantization vs. Distillation

| Technique | What shrinks | Output | Compute at inference |
|---|---|---|---|
| Quantization | Numerical precision of weights | Same architecture, lower precision | Same structure, fewer bytes loaded |
| Distillation | Model architecture (fewer layers/heads) | Genuinely smaller model | Fewer operations per forward pass |

Distillation and quantization are **complementary**: a distilled model can then be quantized for further compression.

## Connections

- [[QLoRA]] — combines 4-bit NF4 quantization with LoRA fine-tuning; enables training 65B models on a single 48 GB GPU
- [[Inference]] — quantization is applied primarily at inference to reduce memory and latency
- [[Fine-Tuning]] — QLoRA makes large-model fine-tuning accessible on consumer hardware
- [[Distillation]] — alternative compression strategy; reduces architecture size rather than precision
- [[Pre-Training]] — FP8 training (DeepSeek-V3) extends quantization into the training phase itself

## Open Questions

- What is the minimum precision that preserves reasoning ability in large models?
- Can QAT fully close the quality gap with FP16 at INT4?
- How does quantization interact with MoE architectures — do some experts require higher precision?
- Can extreme quantization (INT2) be made practical with better calibration methods?

## Sources

- `dettmers-qlora-2023`
