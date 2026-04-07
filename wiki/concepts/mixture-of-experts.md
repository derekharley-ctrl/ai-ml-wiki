---
title: "Mixture of Experts"
type: concept
tags: [architecture, efficiency, sparsity, scaling, transformers]
created: 2026-04-07
updated: 2026-04-07
sources: [grootendorst-moe-visual-2024, huggingface-moe-blog-2024, wolfe-moe-llms-2024, cai-moe-survey-2024]
related: [[Expert Routing]], [[Switch Transformer]], [[Mixtral 8x7B]], [[GPT-OSS 120B]], [[DeepSeek-V3]], [[Transformer Architecture]], [[Sparse Activation]]
status: current
---

## Summary

Mixture of Experts (MoE) is an architecture that replaces the dense feed-forward network (FFN) layers in a transformer with a collection of parallel FFNs ("experts") and a learned router that selects a small subset of experts per token. This decouples parameter count from computation: the model can be very large (many experts) while each forward pass activates only a fraction of those parameters. The result is faster training and inference relative to a dense model of equivalent parameter count.

## Key Points

- MoE replaces dense FFN layers with N experts + a router; only top-K experts activate per token (typically K=1 or K=2).
- **Sparse parameters** (total loaded into VRAM) >> **active parameters** (used per token). Example: Mixtral 8x7B has 47B sparse / 12.8B active.
- Training is ~4x faster than a dense model of equivalent parameter count at fixed compute budget.
- Inference runs at roughly the speed of a dense model of size equal to the active parameters, not total parameters.
- The main cost: all experts must fit in VRAM simultaneously — memory requirements are high.
- Load balancing is the core training challenge: without intervention, routing collapses to a few popular experts.
- Expert specialization is **token-level and syntactic**, not topic-level or semantic (per empirical routing analysis).
- MoE benefits more from instruction-tuning than dense models do; multi-task instruction tuning is where MoE excels.

## Detail

### Architecture

In a standard transformer, each layer has a self-attention block followed by a single FFN block. MoE replaces that single FFN with:

```
Input x
  → Router (linear + softmax) → top-K expert indices + weights
  → Selected experts process x in parallel
  → Weighted sum of expert outputs → layer output
```

The router is a small learned linear transformation: `G(x) = Softmax(x · W_g)`. The top-K gate values determine which experts fire and by how much their outputs are weighted.

Not every layer in a model is an MoE layer. Common patterns interleave MoE layers every 2nd, 4th, or 6th block.

### Routing Mechanisms

| Method | Description |
|--------|-------------|
| **Top-1 (Switch)** | Each token routes to exactly one expert. Simplest, lowest communication cost. |
| **Top-2 (GShard, Mixtral)** | Each token routes to two experts, outputs weighted by gate scores. Best quality/efficiency balance. |
| **Noisy Top-K** | Adds Gaussian noise to router logits before top-K selection to encourage exploration during training. |
| **Soft MoE** | Tokens aren't discretely assigned; instead a soft weighted average over all experts. Eliminates token dropping but loses sparsity. |

### Load Balancing

Without intervention, routers self-reinforce: popular experts get more gradient signal, become better, get selected more — **routing collapse**. Several mechanisms counter this:

**Auxiliary loss** (Switch Transformers): Added to training loss. Minimizes the dot product of two vectors: fraction of tokens dispatched to each expert, and fraction of router probability assigned to each expert. Encourages both to be uniform across experts.

**Router Z-loss** (ST-MoE): Penalizes large logits entering the gating softmax. Reduces numerical instability (roundoff errors in exp()) and improves training stability.

**Expert capacity**: Each expert has a hard cap on tokens per batch:
```
Capacity = capacity_factor × (tokens_per_batch / num_experts)
```
Tokens exceeding an expert's capacity are either dropped or passed through via residual. Capacity factor > 1 adds slack.

**Auxiliary-loss-free balancing** (DeepSeek-V3): Adjusts per-expert bias terms in the router rather than adding a loss term. Avoids the quality/balance tension inherent in auxiliary losses.

### Fine-Grained vs. Coarse-Grained Experts

- **Coarse-grained** (Mixtral): Few large experts (8 experts × 7B params)
- **Fine-grained** (DBRX, DeepSeek): Many small experts (16–64 experts × smaller params), more combinatorial diversity in routing paths

### Shared Experts

Some architectures (DeepSeek-V2/V3) include **shared experts** that process every token alongside the routed experts. This reduces redundancy while allowing specialization: shared experts handle universally useful transformations; routed experts handle token-specific patterns.

### Training Considerations

- Use **higher learning rates** and **smaller batch sizes** than equivalent dense models.
- Apply **higher dropout** in expert layers specifically.
- During fine-tuning: **freeze non-expert weights** (nearly equivalent performance, faster); **do not freeze MoE layers** (significant quality drop).
- Turn off auxiliary loss during fine-tuning — even 11% token dropping has minimal impact.
- MoE is prone to overfitting on small fine-tuning datasets; dense models are more stable here.

### Inference Considerations

- All experts must be loaded into VRAM even though only K activate per token — memory is the bottleneck.
- Compute per token is low (only K/N experts fire) — throughput is high at large batch sizes.
- At small batch sizes, latency is similar to a dense model of active-parameter size.
- Serving strategies: expert distillation into dense model; sentence/task-level (not token-level) routing; expert merging.

## Connections

- [[Expert Routing]] — detailed treatment of routing mechanisms and load balancing algorithms
- [[Switch Transformer]] — first major simplification of MoE routing (top-1, auxiliary loss)
- [[Mixtral 8x7B]] — the open-source MoE model that popularized the architecture
- [[GPT-OSS 120B]] — OpenAI's open-weight MoE model; 117B total / 5.1B active
- [[DeepSeek-V3]] — state-of-the-art MoE with auxiliary-loss-free balancing and FP8 training
- [[Sparse Activation]] — broader concept; MoE is one instance
- [[Transformer Architecture]] — MoE extends the standard transformer FFN sublayer
- [[Scaling Laws]] — MoE shifts the compute-optimal frontier relative to dense models

## Open Questions

- At what point do diminishing returns from more experts dominate? Evidence suggests >512 experts yields minimal gains.
- Why does MoE underperform dense on reasoning-heavy tasks without instruction tuning? Is this a routing artifact?
- Can soft-routing approaches (Soft MoE) achieve better quality while retaining meaningful sparsity?
- What is the right granularity of experts — few large vs. many small?
- How does expert specialization actually emerge? Token-level syntax patterns are documented; are there higher-level structures?

## Sources

- `grootendorst-moe-visual-2024` — Visual Guide to MoE (Maarten Grootendorst)
- `huggingface-moe-blog-2024` — Hugging Face MoE Blog (comprehensive technical reference)
- `wolfe-moe-llms-2024` — MoE LLMs deep dive (Cameron Wolfe / Substack)
- `cai-moe-survey-2024` — Survey on MoE in LLMs (Cai et al., IEEE TKDE 2025)
