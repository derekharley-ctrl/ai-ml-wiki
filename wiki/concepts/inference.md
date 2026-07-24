---
title: "Inference"
type: concept
tags: [inference, serving, deployment, latency, throughput, kv-cache, autoregressive, slm]
created: 2026-06-02
updated: 2026-07-24
sources: [belcak-slm-agents-2025]
related: [[Quantization]], [[Context Window]], [[Transformer Architecture]], [[Embeddings]], [[Fine-Tuning]], [[Small Language Models]]
status: draft
---

## Summary

Inference is the use of a trained, frozen model to generate outputs — answering a question, completing text, classifying input. No learning occurs; weights do not change. At production scale, inference cost typically far exceeds training cost over a model's lifetime because it runs continuously for every user request. Optimising inference — speed, memory, cost — is one of the most active areas in ML engineering.

## Key Points

- Weights are frozen; only the forward pass runs. No backpropagation, no gradient computation.
- **Autoregressive decoding:** LLMs generate one token at a time. Each token is appended to the context and the model runs again. Generating 100 tokens = 100 forward passes.
- Two key metrics: **latency** (time to first token / time to complete response) and **throughput** (total tokens per second across all users).
- The **KV cache** stores key and value tensors from previous tokens so they are not recomputed on each step. Essential for efficiency; memory-intensive for long contexts.
- Quantisation (INT8/INT4) is the primary technique for reducing inference memory and increasing speed.
- **Speculative decoding:** a small draft model generates candidate tokens; the large model verifies them in a single forward pass. ~2–3× speedup at no quality cost.

## The Autoregressive Loop

```
Input tokens → [Transformer] → logits over vocabulary
→ sample one token → append to context → repeat
```

At each step, the model computes attention over all previous tokens. Without the KV cache, this would mean recomputing the full attention matrix from scratch every step. The KV cache retains the K and V projections from prior tokens so only the new token's computation is needed.

## Compute & Memory Requirements

### Model weight memory

| Model size | FP16 | INT8 | INT4 |
|---|---|---|---|
| 7B | ~14 GB | ~7 GB | ~3.5 GB |
| 13B | ~26 GB | ~13 GB | ~6.5 GB |
| 70B | ~140 GB | ~70 GB | ~35 GB |
| 405B | ~810 GB | ~405 GB | ~202 GB |

### KV cache memory

Grows with: `batch_size × context_length × num_layers × num_kv_heads × head_dim × 2 × dtype_bytes`

For a 70B model (80 layers, GQA with 8 KV heads, head_dim 128, BF16): ~0.5 MB per token per request. A 128K context = ~64 GB of KV cache — comparable to the model weights themselves.

Architectural mitigations: [[Grouped-Query Attention]] (fewer KV heads), [[Multi-Head Latent Attention]] (compressed KV latents), [[Flash Attention]] (IO-efficient computation).

### Hardware tiers

- **Consumer GPU (RTX 4090, 24 GB):** quantised 7–13B models comfortably; 70B INT4 requires two GPUs.
- **Apple Silicon (M2/M3 Max, 96–192 GB unified memory):** 70B INT4 viable; slow by datacenter standards.
- **Datacenter GPU (A100/H100, 80 GB):** FP16 inference up to ~40B; larger models span multiple GPUs.
- **CPU inference (llama.cpp):** slow but no GPU required; quantised 7B usable on modern laptops.

## Latency vs. Throughput Trade-off

| Optimise for | Approach | Use case |
|---|---|---|
| **Latency** | Small batch size, fast time-to-first-token | Interactive chat |
| **Throughput** | Large batch, high total tokens/sec | Batch processing, APIs |

**Continuous batching** (vLLM, TGI): streams new requests into active batches as slots free; the dominant production serving strategy. Eliminates idle GPU time between requests.

## SLM Inference Advantages

[[Small Language Models]] (SLMs, typically <7B parameters) offer substantially better inference economics than frontier LLMs across every dimension:

| Metric | SLM vs. LLM | Why |
|---|---|---|
| **Latency** | 5–20× faster | Fewer parameters = fewer FLOPs per token |
| **Throughput** | Higher req/s per GPU | Smaller KV cache footprint; more requests batched |
| **Memory** | Fraction of cost | Model weights + KV cache both scale with parameter count |
| **Energy** | Proportionally lower | Direct function of compute |
| **Hardware tier** | Consumer GPU / on-device | 7B INT4 ≈ 3.5 GB; runs on a phone |

For agentic pipelines (see [[AI Agents]]) that make many discrete model calls per task, these advantages compound: each individual invocation is cheaper, and the savings multiply across all invocations in the pipeline. Belcak et al. (2025) identify inference cost as the primary economic argument for [[Small Language Models]] in agentic systems.

## Connections

- [[Quantization]] — primary technique for reducing inference memory and cost
- [[Context Window]] — determines KV cache size and memory pressure
- [[Embeddings]] — inference begins with token embedding lookup
- [[Transformer Architecture]] — the computation being executed
- [[Fine-Tuning]] — produces the weights used at inference time
- [[Flash Attention]] — IO-aware attention that makes long-context inference tractable
- [[Small Language Models]] — inference efficiency is SLMs' primary advantage; parameter count drives all the key metrics

## Open Questions

- Can speculative decoding extend to very long contexts without quality degradation?
- What is the practical minimum model size for frontier-quality reasoning?
- How does KV cache management evolve as context windows reach millions of tokens?
- Can attention-free architectures (Mamba, RWKV) match Transformer quality at inference parity?

## Sources

- (to be populated from future technical sources on serving and inference optimisation)
