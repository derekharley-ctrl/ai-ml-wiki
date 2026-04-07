---
title: "GPT-OSS 20B"
type: model
tags: [openai, open-weight, moe, apache2, local]
created: 2026-04-07
updated: 2026-04-07
sources: [openai-gpt-oss-hf-2025, unsloth-gpt-oss-2025]
related: [[GPT-OSS 120B]], [[Mixture of Experts]]
status: stub
---

## Summary

GPT-OSS 20B is the smaller companion to [[GPT-OSS 120B]]. 21B total / 3.6B active parameters, 32 experts with 4 active per token. Designed for local deployment and low-latency use cases. Fits on ~14GB unified memory (consumer GPU or Apple Silicon). Same Apache 2.0 license, same Harmony response format, same reasoning mode configurability.

## Key Points

- **Total params**: 21B | **Active params**: 3.6B | **Experts**: 32 total, 4 active
- **Min memory for 6+ tok/s**: ~14GB unified memory (F16); as small as 11.5GB at 2-bit quantization
- QLoRA fine-tuning: 14GB VRAM (single consumer GPU feasible)
- BF16 LoRA fine-tuning: 44GB VRAM
- Same inference parameters as 120B (temp 1.0, top-p 1.0, up to 131K context)
- Same agentic capabilities as 120B

## Sources

- `openai-gpt-oss-hf-2025`
- `unsloth-gpt-oss-2025`
