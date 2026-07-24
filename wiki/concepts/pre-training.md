---
title: "Pre-Training"
type: concept
tags: [pre-training, training, foundation-models, compute, scaling, language-model]
created: 2026-06-02
updated: 2026-06-02
sources: [kaplan-scaling-laws-2020, hoffmann-chinchilla-2022, brown-gpt3-2020]
related: [[Fine-Tuning]], [[Scaling Laws]], [[Transformer Architecture]], [[Tokenization]], [[RLHF]], [[Embeddings]]
status: current
---

## Summary

Pre-training is the initial large-scale training of a model from randomly initialised weights on a massive general-purpose corpus. The result is a base model encoding broad world knowledge and language understanding, but with no instruction-following behaviour or alignment. All practical LLMs begin here; every downstream stage (SFT, RLHF, fine-tuning) adapts a pre-trained checkpoint rather than training from scratch.

## Key Points

- **Objective:** next-token prediction (causal / decoder-only LMs) or masked token prediction (encoder models like BERT).
- **Data:** web crawls (Common Crawl, C4), books, code, Wikipedia — typically hundreds of billions to trillions of tokens.
- **Output:** a base model whose weights encode compressed statistical regularities of language and the world.
- No subsequent stage can substitute for pre-training; fine-tuning and alignment improve behaviour but cannot inject knowledge that was absent from pre-training data.
- Scaling laws govern efficiency: the Chinchilla result (~20 tokens per parameter) defines compute-optimal allocation.
- A base model is not a useful product — it continues text rather than following instructions; alignment stages are required before deployment.

## What Happens During Pre-Training

The model sees a token sequence, predicts the next token at each position, computes cross-entropy loss between predicted and actual distributions, and updates all weights via backpropagation. Repeat for hundreds of billions of steps across the full corpus, often making multiple passes (epochs) over high-quality data.

Training is not end-to-end on one machine. Massive parallelism is required:

- **Data parallelism:** different GPUs process different batches; gradients are averaged across workers.
- **Tensor parallelism:** individual weight matrices are split across GPUs; each GPU holds a shard of every layer.
- **Pipeline parallelism:** layers are split into stages across GPUs; mini-batches flow through the pipeline.

All three are typically combined in large runs (3D parallelism).

## Compute & Memory Requirements

Pre-training is the most expensive stage by orders of magnitude.

### Scale examples

| Model | Parameters | Tokens | Estimated cost |
|---|---|---|---|
| GPT-3 | 175B | 300B | ~$4–12M (2020) |
| Llama 2 70B | 70B | 2T | ~$3M (2023) |
| DeepSeek-V3 | 671B (MoE) | 14.8T | ~$5.6M (FP8, 2024) |

### Memory

- A weight in BF16 uses 2 bytes. 70B params → ~140 GB just for weights.
- Adam optimizer states add ~8 bytes per parameter in FP32, tripling memory.
- Activations during the forward pass scale with batch size × sequence length.
- Total training memory for a 70B model: 700–1,400 GB, spread across dozens of GPUs.

### Hardware

- NVIDIA H100 (80 GB VRAM) or A100 (80 GB) are the dominant cards.
- Hundreds to thousands of GPUs connected via NVLink (intra-node) and InfiniBand (inter-node).
- CUDA is the programming platform all GPU computation runs on. PyTorch and JAX compile operations to CUDA kernels.

### Efficiency techniques

- **Mixed precision (BF16/FP32):** forward and backward passes in BF16; master weights in FP32. Halves memory vs. full FP32.
- **Gradient checkpointing:** discard activations on the forward pass and recompute on the backward pass; trades compute for memory.
- **ZeRO optimisation (DeepSpeed):** shards optimizer states, gradients, and parameters across GPUs; eliminates redundant copies.
- **FP8 training:** used by DeepSeek-V3; further halves memory vs. BF16 with careful scaling.

## Connections

- [[Fine-Tuning]] — all fine-tuning begins from a pre-trained checkpoint
- [[Scaling Laws]] — defines how compute should be split between model size and token count
- [[Tokenization]] — the pre-training objective operates on tokens; model and tokenizer are trained together
- [[Transformer Architecture]] — the architecture being trained
- [[RLHF]] — the downstream alignment pipeline; requires a pre-trained base + SFT pass first
- [[Embeddings]] — the first layer of the model maps token IDs to dense vectors learned during pre-training
- [[nanochat]] — minimal end-to-end codebase whose `base_train.py` is a readable reference implementation of the pre-training stage

## Open Questions

- Is there an upper limit on the return from scaling pre-training data, or do larger corpora always improve capability?
- Can synthetic data (model-generated) substitute for real web data at the frontier?
- What pre-training data curricula (domain mix, ordering, repetition) produce the best downstream results?

## Sources

- `kaplan-scaling-laws-2020`
- `hoffmann-chinchilla-2022`
- `brown-gpt3-2020`
