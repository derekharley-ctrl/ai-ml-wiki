---
title: "Sparse Activation"
type: concept
tags: [efficiency, sparsity, moe, conditional-compute, architecture]
created: 2026-04-07
updated: 2026-04-07
sources: [cai-moe-survey-2024, huggingface-moe-blog-2024]
related: [[Mixture of Experts]], [[Expert Routing]], [[Transformer Architecture]], [[Scaling Laws]], [[Switch Transformer]], [[DeepSeek-V3]]
status: current
---

## Summary

Sparse activation is the architectural principle of activating only a subset of a model's parameters for each input token, rather than all parameters (dense activation). It decouples two quantities that are coupled in dense models: **parameter count** (total model capacity) and **compute per token** (FLOPs per forward pass). A sparse model can have an enormous parameter count while remaining computationally efficient per token. [[Mixture of Experts]] is the dominant implementation in LLMs, routing each token to a small subset of expert FFN layers. Sparse activation is the primary mechanism enabling frontier-scale parameter counts ($100B+) without proportional training or inference cost.

## Key Points

- Dense models: every parameter activated for every token — compute scales linearly with parameter count
- Sparse models: only k of N experts activated per token — effective compute is `k/N` of equivalent dense compute
- Enables parameter scaling without proportional FLOPs increase: DeepSeek-V3 (671B params) uses only 37B active per token (~5.5%)
- Cost: all parameters must still fit in GPU memory even if only some activate per token
- MoE is the dominant form; other forms (sparse attention, ReLU activation sparsity) exist but don't scale the same way
- Load balancing is the primary technical challenge: without explicit balancing, some experts receive all tokens while others receive none

## Forms of Sparse Activation in LLMs

### Mixture of Experts (FFN Layer)

The dominant form. Replace each dense FFN layer with N expert FFN layers; a learned router assigns each token to k experts (typically k=2 or k=4). Only the selected experts' parameters are used for that token.

**Example scaling:**
- DeepSeek-V3: 671B total params, 37B active per token (k=8 of 256 routed experts)
- GPT-OSS 120B: 117B total params, 5.1B active per token (k=4 of 128 experts)
- Mixtral 8x7B: 47B total params, 12.8B active per token (k=2 of 8 experts)

See [[Mixture of Experts]] for the full treatment.

### Sparse Attention (Long-Context)

Rather than attending to all N tokens (O(N²) compute), attend to only a subset:
- **Sliding window attention**: each token attends to a fixed local window; used in [[Hybrid Architectures]]
- **Sparse attention patterns**: fixed patterns (strided, block-local) or learned patterns
- **Linear attention approximations**: avoid full O(N²) attention entirely; quality trade-off

Sparse attention addresses the attention bottleneck (quadratic in sequence length) rather than the FFN bottleneck (linear in parameter count). Addressed by [[Flash Attention]] at the IO level and by window/linear attention at the algorithmic level.

### Activation Sparsity (ReLU Networks)

In models using ReLU activations, a fraction of neurons produce exactly zero output and contribute nothing to the forward pass. These "dead" neurons can be detected and skipped:
- A 13B model with ReLU FFNs may have ~90% of neurons inactive per token
- Can be exploited for inference speedups on specialized hardware
- Most modern models use GELU or SwiGLU (not ReLU), reducing this form of sparsity
- Used in mixture of experts via "lazy experts" and "expert pruning" research

## The Memory vs. Compute Trade-off

The fundamental constraint on sparse models:

| Constraint | Dense Model | Sparse MoE Model |
|---|---|---|
| Parameters in memory | All active | All (including inactive experts) |
| FLOPs per token | All params contribute | Only active experts contribute |
| GPU VRAM requirement | Proportional to active params | Proportional to total params |
| Multi-GPU requirement | Fewer GPUs | More GPUs (to fit all experts) |

A Mixtral 8x7B model computes like a 12.8B dense model per token but requires enough GPU VRAM to hold 47B parameters. This is the MoE tax: you need more hardware to *store* the model even though you compute less per token.

**Expert parallelism**: MoE models use expert parallelism (different GPUs hold different experts) to distribute memory across devices. Each token is routed to a device, processed, and the result aggregated — adding communication overhead.

## Load Balancing

The key operational challenge. Without intervention, a trained router collapses to using a small subset of experts for most tokens — the "rich get richer" dynamic. Solutions:

- **Auxiliary loss** (Switch Transformer, Mixtral): add a term to the training loss that penalizes uneven expert usage; forces the router to spread tokens across experts
- **Auxiliary-loss-free balancing** (DeepSeek-V3): per-expert bias terms in the router logits that adjust dynamically based on running load; avoids auxiliary loss but achieves similar balance
- **Expert capacity**: cap the number of tokens any expert can process per batch; overflow tokens are dropped or passed through a residual
- **Random routing during training**: adds noise to gating to encourage exploration early in training

## Historical Development

1. **Conditional computation** (Bengio et al., 2013): theoretical argument that only activating parts of a model could dramatically increase capacity without proportional compute
2. **Sparsely-gated MoE** (Shazeer et al., 2017): first practical MoE layer for Transformers with top-K routing and noise-based load balancing; 137B parameters, 7× speedup
3. **Switch Transformer** (Fedus et al., 2022): simplified to top-1 routing; demonstrated stable training with auxiliary loss; 7× speedup over T5
4. **Mixtral 8x7B** (Mistral AI, 2023): open-weights MoE; popularized MoE in open source
5. **DeepSeek-V3** (2024): 671B/37B active; auxiliary-loss-free balancing; FP8 training; ~$5.6M training cost
6. **GPT-OSS 120B** (OpenAI, 2025): 128 experts, top-4 routing; Apache 2.0; single H100 inference

## Connections

- [[Mixture of Experts]] — the dominant implementation of sparse activation in LLMs; full architectural details
- [[Expert Routing]] — router mechanisms, load balancing strategies, capacity management
- [[Switch Transformer]] — first large-scale successful MoE Transformer (2022)
- [[DeepSeek-V3]] — current state of the art for MoE training efficiency
- [[Scaling Laws]] — sparse activation changes the scaling law constants; parameter count and compute decouple
- [[Transformer Architecture]] — sparse activation replaces the dense FFN sublayer
- [[Hybrid Architectures]] — combines sparse attention with periodic full attention; orthogonal to FFN sparsity

## Open Questions

- Are there forms of sparse activation beyond MoE that scale as well for FFN layers?
- Can sparse activation be applied to attention layers (not just FFN) with comparable benefits?
- Does routing behavior change with scale — do larger models develop more specialized or more general experts?
- At what model size does the communication overhead of expert parallelism outweigh the compute savings?

## Sources

- `cai-moe-survey-2024` — IEEE TKDE 2025 MoE survey
- `huggingface-moe-blog-2024` — HuggingFace MoE blog
