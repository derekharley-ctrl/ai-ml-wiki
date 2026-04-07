---
title: "GPT-OSS 120B"
type: model
tags: [openai, open-weight, moe, reasoning, apache2, production]
created: 2026-04-07
updated: 2026-04-07
sources: [openai-gpt-oss-hf-2025, unsloth-gpt-oss-2025]
related: [[Mixture of Experts]], [[GPT-OSS 20B]], [[SWE-bench]], [[Reasoning Models]], [[Open-Weight Models]], [[MXFP4]]
status: current
---

## Summary

GPT-OSS 120B is OpenAI's first major open-weight model release: a fine-grained Mixture of Experts architecture with **128 experts, 4 active per token**, 117B total parameters, 5.1B active. Licensed Apache 2.0. Designed for production use with configurable reasoning depth, full chain-of-thought access, and agentic tool-use capabilities. Fits on a single 80GB GPU via MXFP4 quantization of expert weights. The model represents OpenAI's entry into the open-weight space after years of API-only distribution.

## Key Points

- **Total parameters**: 117B | **Active parameters**: 5.1B | **Expert count**: 128 total, 4 active per token
- **License**: Apache 2.0 — permissive, commercial use allowed
- **Fits on**: Single 80GB GPU (H100 or MI300X) via MXFP4 quantized expert weights; ~66GB unified memory for 6+ tok/s
- Companion model **GPT-OSS 20B**: 21B total / 3.6B active, 32 experts / 4 active — for local or low-latency use
- **SWE-bench**: 47.9%–62.4% depending on evaluation configuration
- Configurable reasoning levels: Low / Medium / High via system prompt
- Full chain-of-thought visible (unlike API version)
- Supports function calling, web browsing, Python execution, structured outputs
- Context window: up to 131,072 tokens (minimum recommended: 16,384)
- Fine-tunable: QLoRA at 65GB VRAM; BF16 LoRA at 210GB VRAM
- Requires Harmony response format for correct inference
- arXiv: 2508.10925

## Detail

### Architecture

GPT-OSS 120B is a decoder-only transformer with fine-grained MoE FFN layers:
- **128 experts total** per MoE layer
- **4 experts active** per token (top-4 routing)
- Expert weights quantized to MXFP4; non-expert weights in BF16

This is notably fine-grained compared to contemporaries (more experts, fewer active as a fraction):

| Model | Total params | Active params | Experts | Active | Sparsity ratio |
|-------|-------------|---------------|---------|--------|----------------|
| Mixtral 8x7B | 47B | 12.8B | 8 | 2 | ~3.7:1 |
| DBRX | 132B | 36B | 16 | 4 | ~3.7:1 |
| DeepSeek-V3 | 671B | 37B | unknown† | unknown† | ~18:1 |
| GPT-OSS 20B | 21B | 3.6B | 32 | 4 | ~5.8:1 |
| **GPT-OSS 120B** | **117B** | **5.1B** | **128** | **4** | **~23:1** |

† DeepSeek-V3 expert count not confirmed in ingested sources; omit until the technical report is ingested.

The extreme sparsity (~23:1) is unusual. 128 experts with only 4 active means 96.9% of expert parameters are idle per token. MXFP4 quantization of those expert weights is what makes single-H100 deployment viable.

### Hardware Requirements

| Task | Model | VRAM / Unified Memory |
|------|-------|-----------------------|
| Inference (6+ tok/s) | 120B | ~66GB unified memory |
| Inference (6+ tok/s) | 20B | ~14GB unified memory |
| QLoRA fine-tuning | 120B | 65GB VRAM |
| QLoRA fine-tuning | 20B | 14GB VRAM |
| BF16 LoRA fine-tuning | 120B | 210GB VRAM |
| BF16 LoRA fine-tuning | 20B | 44GB VRAM |

**CPU offload trick** for single-GPU inference on 120B: offload MoE expert layers to CPU RAM, keep attention on GPU:
```
-ot ".ffn_.*_exps.=CPU"
```
Non-expert layers remain on GPU; generation speed improves over all-CPU inference.

### Quantization

| Format | Size (120B) | Quality |
|--------|------------|---------|
| F16 | ~120GB | Full |
| 4-bit GGUF | ~65GB | Near-parity |
| 2-bit GGUF | ~30GB | Near-parity (per Unsloth) |
| MXFP4 (expert weights) | ~66GB unified | Production default |

Unsloth reports "any quant smaller than F16, including 2-bit has minimal accuracy loss" — unusually aggressive claim worth verifying with independent evals.

### Inference Parameters (Recommended)

- Temperature: 1.0 | Top-P: 1.0 | Top-K: 0 (or experiment with 100)
- Min context: 16,384 tokens | Max context: 131,072 tokens

### Inference Support

| Framework | Status |
|-----------|--------|
| Transformers (HF) | Supported |
| vLLM | Supported |
| PyTorch/Triton | Supported |
| Ollama | Supported |
| LM Studio | Supported |

### Reasoning Modes

Configurable via system prompt:
- **Low**: Fast, minimal reasoning trace
- **Medium**: Balanced
- **High**: Extended chain-of-thought, best quality

Full CoT is exposed — unlike some API-based reasoning models where the thinking process is hidden or truncated.

### Agentic Capabilities

- Function/tool calling with JSON schema definitions
- Web browsing (built-in tool)
- Python code execution
- Structured output generation

### Benchmarks

| Benchmark | Score |
|-----------|-------|
| SWE-bench (eval 1) | 52.6% |
| SWE-bench (eval 2) | 47.9% |
| SWE-bench (highest) | 62.4% |

SWE-bench variance across evals is likely due to scaffolding differences (agentic loop configuration, number of retries, etc.) rather than model variance.

### Community Adoption

- 4.66k HuggingFace likes (as of ingest date)
- 3.7M monthly downloads
- 100+ HuggingFace Spaces built on it

## Connections

- [[Mixture of Experts]] — architecture foundation; extreme sparsity ratio enabled by MXFP4
- [[GPT-OSS 20B]] — companion small model; 21B total / 3.6B active
- [[SWE-bench]] — primary public benchmark for coding/agentic evaluation
- [[Reasoning Models]] — configurable reasoning depth places this alongside o-series models
- [[Open-Weight Models]] — notable as OpenAI's first Apache 2.0 release
- [[DeepSeek-V3]] — comparable MoE scale; different training philosophy; useful comparison point
- [[MXFP4]] — quantization format enabling single-GPU deployment

### Fine-Tuning Guidance

When fine-tuning to preserve reasoning capability, Unsloth recommends:
- **At least 75% reasoning examples** in training data, 25% non-reasoning
- Use QLoRA for single-GPU fine-tuning (65GB for 120B; 14GB for 20B)
- BF16 LoRA if you have multi-GPU budget (210GB for 120B)

## Open Questions

- What is the full architecture depth (layers, heads, FFN dimensions)?
- How was the training data composed? Any RLHF/RLAIF details?
- What is the per-expert parameter size? (117B / 128 experts ≈ ~0.9B per expert — but shared layers mean actual per-expert FFN size is smaller)
- Does the Unsloth claim of "minimal accuracy loss at 2-bit" hold up against independent evals?
- Is 62.4% SWE-bench the agentic (multi-attempt) figure or single-pass?
- Why 4 active experts rather than 2 (the more common choice)? Is this a quality or stability decision?

## Sources

- `openai-gpt-oss-hf-2025` — HuggingFace model card (openai/gpt-oss-120b)
- `unsloth-gpt-oss-2025` — Unsloth GPT-OSS run and fine-tune guide
