---
title: "Flash Attention"
type: concept
tags: [attention, efficiency, io-awareness, gpu, training, inference]
created: 2026-04-07
updated: 2026-04-07
sources: [dao-flashattention-2022, dao-flashattention2-2023]
related: [[Attention Mechanism]], [[Multi-Head Attention]], [[Transformer Architecture]], [[Long Context]]
status: current
---

## Summary

FlashAttention is an IO-aware exact attention algorithm that computes standard scaled dot-product attention faster and with less memory by reorganizing the computation to minimize data movement between GPU HBM (high bandwidth memory) and on-chip SRAM. The key insight: the bottleneck in attention is not arithmetic operations (FLOPs) but memory reads/writes. By tiling the attention computation to fit in SRAM, FlashAttention reduces HBM accesses dramatically. It produces **exactly the same result** as standard attention — no approximation.

## Key Points

- **Exact attention** — not an approximation; same mathematical result as standard attention
- The bottleneck is **memory bandwidth** (HBM ↔ SRAM transfers), not FLOPs — previous work optimized the wrong thing
- **Tiling**: splits Q, K, V into blocks that fit in SRAM; computes attention tile by tile without materialising the full N×N attention matrix
- FlashAttention-1 (2022): 2-4× speedup, enables 16K–64K context lengths previously infeasible
- FlashAttention-2 (2023): ~2× faster than FA-1; reaches 50–73% of theoretical GPU peak FLOPs/s
- Now standard in virtually all major training and inference frameworks

## The Core Problem It Solves

Standard attention materializes the full N×N attention score matrix in HBM:
```
S = QKᵀ        # N×N matrix written to HBM
P = softmax(S) # read back, computed, written again
O = PV         # read back, multiplied, written
```
For long sequences this is enormous (e.g., 16K context → 256M entries per head). Each step requires a round-trip to HBM. GPU HBM bandwidth is the bottleneck, not compute.

## The FlashAttention Solution

**Tiling**: Load blocks of Q, K, V into SRAM. Compute partial attention scores on-chip. Accumulate the output incrementally using the online softmax trick (keeps running max and sum to compute exact softmax without seeing full row). Never materialise the full N×N matrix.

Result: HBM accesses reduced from O(N²) to O(N) per attention layer. Wall-clock speedup comes entirely from reduced memory bandwidth pressure.

## Performance Numbers

| Version | Hardware | Speedup | GPU Utilization |
|---------|----------|---------|-----------------|
| FlashAttention-1 | A100 | 2–4× over standard | 25–40% of peak FLOPs/s |
| FlashAttention-2 | A100 | ~2× over FA-1 | 50–73% of peak FLOPs/s |

Specific benchmarks (FA-1):
- BERT-large (512 tokens): 15% faster end-to-end training
- GPT-2 (1K tokens): 3× faster
- Long-range arena (1K–4K tokens): 2.4× faster

FlashAttention-2 achieves **225 TFLOPs/s** per A100 during GPT training, at 72% model FLOPs utilization — approaching theoretical limits.

## Why It Enables Longer Contexts

Without FlashAttention, 16K+ context lengths are infeasible: the N×N matrix doesn't fit in HBM at reasonable batch sizes. With FlashAttention, long contexts become practical because the N×N matrix is never materialised. This directly enabled models like Claude (100K context), GPT-4 Turbo (128K), and Llama 3 (128K).

## FlashAttention-2 Improvements

Beyond memory access reduction, FA-2 added:
1. **Reduced non-matmul operations** — streamlined the algorithm to spend more time on matmul (which GPUs execute at near-peak efficiency)
2. **Thread block parallelism** — parallelised across attention heads within a single sequence
3. **Better warp partitioning** — reduced shared memory communication within a thread block

## Connections

- [[Attention Mechanism]] — FlashAttention computes exact standard attention, just faster
- [[Multi-Head Attention]] — applied per head; FA-2 adds parallelism across heads
- [[Long Context]] — the enabling technology for very long context windows
- [[Transformer Architecture]] — now the default attention implementation in all major frameworks

## Open Questions

- FlashAttention-3 in development for H100/Hopper architecture (FP8, async execution)
- How does FlashAttention interact with sparse attention patterns (e.g., sliding window)?

## Sources

- `dao-flashattention-2022` — arXiv:2205.14135, Dao et al. (2022)
- `dao-flashattention2-2023` — arXiv:2307.08691, Dao (2023)
