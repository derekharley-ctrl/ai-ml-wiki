---
title: "Context Window"
type: concept
tags: [context-window, context-length, kv-cache, long-context, attention, memory]
created: 2026-06-02
updated: 2026-06-02
sources: [vaswani-attention-2017, raschka-attention-variants-2026]
related: [[Transformer Architecture]], [[Attention Mechanism]], [[Inference]], [[Positional Encoding]], [[Flash Attention]], [[Grouped-Query Attention]]
status: draft
---

## Summary

The context window is the maximum number of tokens a model can process in a single forward pass — its working memory. Text beyond this limit is invisible to the model: it cannot reason over, reference, or be influenced by anything outside the window. Context length is one of the most actively extended parameters in modern LLM development, growing from 512 tokens in 2017 to over one million tokens in 2025–2026.

## Key Points

- Everything outside the context window is simply gone — no partial influence, no fuzzy memory.
- Attention is the binding constraint: naive self-attention requires O(n²) memory and compute with context length n. Doubling context length quadruples attention cost.
- The KV cache grows linearly with context length during inference — long contexts are expensive to serve per request.
- A model trained on short sequences cannot reliably use a long context window without additional training on long-context data.
- Having a long context window does not guarantee the model uses it well. "Lost in the middle" is a documented failure mode.

## Context Length Growth

| Model | Year | Max context |
|---|---|---|
| Original Transformer | 2017 | 512 tokens |
| GPT-2 | 2019 | 1,024 |
| GPT-3 | 2020 | 2,048 |
| GPT-4 | 2023 | 8,192–128,000 |
| Claude 3 | 2024 | 200,000 |
| GPT-5 / Claude 4 (beta) | 2025–2026 | 1,000,000+ |

## Why Context Length Is Hard to Extend

1. **Quadratic attention cost:** self-attention scales O(n²) in memory and O(n²) in compute. [[Flash Attention]] mitigates the memory problem via tiling but does not change the asymptotic cost.
2. **Positional encoding generalisation:** models learn position representations during training. Extending to positions not seen during training (e.g., fine-tuning on 4K sequences then deploying at 128K) requires either RoPE scaling tricks or dedicated long-context fine-tuning.
3. **KV cache memory:** each token retained in the KV cache consumes GPU memory. A single 128K-context request on a 70B model can require ~64 GB just for the KV cache.

## "Lost in the Middle"

Research (Liu et al., 2023) shows LLMs attend strongly to the start and end of their context and systematically underweight content in the middle. Performance on retrieval tasks degrades as relevant information is placed deeper in long contexts. Having a 1M context window does not mean the model reliably extracts information from position 500,000. Effective long-context use is still an open problem.

## Memory & Compute Details

KV cache memory formula:
```
batch_size × context_length × num_layers × num_kv_heads × head_dim × 2 × dtype_bytes
```

For Llama 3 70B (80 layers, 8 KV heads via GQA, head_dim 128, BF16):
- Per token per request: 80 × 8 × 128 × 2 × 2 bytes ≈ 0.5 MB
- 128K context: ~64 GB — comparable to the model weights themselves
- 1M context: ~500 GB — requires multiple high-end GPUs just for the KV cache

## Architectural Mitigations

- **[[Grouped-Query Attention]] (GQA):** reduces the number of KV heads, shrinking KV cache proportionally.
- **[[Multi-Head Latent Attention]] (MLA):** caches a compressed latent rather than full K/V tensors; used in DeepSeek-V2/V3.
- **[[Flash Attention]]:** tiles attention computation in fast SRAM; avoids materialising the full N×N attention matrix; 2–4× faster.
- **Sliding window attention:** each token attends only to a local window; O(n) memory; used in Mistral and Gemma.
- **Hybrid architectures:** interleave sliding-window layers (cheap) with full-attention layers (expensive); e.g., Gemma 3, Mistral Small.

## Connections

- [[Attention Mechanism]] — quadratic scaling is the core constraint on context length
- [[Flash Attention]] — makes long-context attention tractable in practice
- [[Positional Encoding]] — must generalise to positions unseen during training for extended context
- [[Grouped-Query Attention]] — reduces KV cache memory, enabling longer contexts
- [[Inference]] — context length is the dominant determinant of per-request KV cache memory
- [[Tokenization]] — context length is measured in tokens, not words or characters

## Open Questions

- Is there a practical ceiling on context length given current Transformer architectures?
- Can models learn to reliably use all positions in very long contexts (solve "lost in the middle")?
- Do SSM / linear-attention architectures (Mamba, RWKV) solve the scaling problem or introduce different failure modes?
- What is the minimum context length required for reliable long-document reasoning?

## Sources

- `vaswani-attention-2017`
- `raschka-attention-variants-2026`
