---
title: "Expert Routing"
type: technique
tags: [moe, routing, load-balancing, sparsity, gating]
created: 2026-04-07
updated: 2026-04-07
sources: [grootendorst-moe-visual-2024, huggingface-moe-blog-2024, wolfe-moe-llms-2024]
related: [[Mixture of Experts]], [[Switch Transformer]], [[Load Balancing]], [[Auxiliary Loss]]
status: current
---

## Summary

Expert routing is the mechanism in Mixture of Experts architectures that decides, for each token, which experts process it. A small learned router (a linear layer + softmax) produces a probability distribution over experts; the top-K highest-probability experts are selected, their outputs weighted by the gate scores and summed. Getting routing right is the core engineering challenge in MoE — naive routing collapses, requiring explicit regularization.

## Key Points

- Router = linear layer: `G(x) = Softmax(x · W_g)`. Lightweight, adds minimal overhead.
- Top-K selection is discrete and non-differentiable; gradients flow only through gate weights, not routing decisions.
- **Routing collapse**: without load-balancing loss, the same 1–2 experts capture nearly all tokens.
- Expert specialization is **token-syntactic**, not semantic. Same surface-form tokens route consistently regardless of context.
- Three main regularization approaches: auxiliary loss, router z-loss, bias-based balancing.
- Expert capacity limits prevent any single expert from being overwhelmed; excess tokens are dropped or bypass.

## Detail

### Basic Routing Math

For input token `x`, router computes:
```
logits = x · W_g                        # shape: [num_experts]
G(x) = Softmax(logits)                  # gate probabilities
top_k_indices = argsort(G(x))[-K:]      # K highest
output = Σ G(x)[i] · Expert_i(x)        for i in top_k_indices
```

### Routing Variants

**Token Choice (Top-K)**
Each token independently picks its top-K experts. Most common. Risk: some experts may be overwhelmed; others idle.

**Expert Choice**
Each expert selects its top-N tokens (instead of tokens choosing experts). Guarantees perfect load balance but prevents full coverage — some tokens may be processed by fewer than K experts.

**Top-1 Routing (Switch Transformers)**
K=1. Simplest. Lowest communication cost in distributed settings. Comparable quality to top-2 in practice when paired with capacity factor and auxiliary loss.

**Top-2 Routing (GShard, Mixtral)**
K=2. Better gradient signal per training step. Second expert selection can be probability-based or random-sampled from remaining experts.

**Noisy Top-K**
Adds tunable Gaussian noise before selecting top-K:
```
H(x)_i = (x·W_g)_i + ε · Softplus((x·W_noise)_i)
```
Noise encourages exploration during training; routers don't lock in early.

**Soft MoE**
Instead of discrete assignment, compute a weighted average of all expert outputs. No token dropping, no routing collapse. Loses hard sparsity but retains parameter-count efficiency.

### Load Balancing Mechanisms

**Auxiliary (Importance + Load) Loss**
Switch Transformers formulation. Two terms:
- *Importance*: minimize CV of total gate probabilities assigned to each expert
- *Load*: minimize CV of actual token counts dispatched to each expert

Combined: `loss += α · Σ f_i · P_i` where `f_i` = fraction of tokens routed to expert i, `P_i` = fraction of router probability for expert i.

**Router Z-Loss (ST-MoE)**
Penalizes the magnitude of router logits before softmax: `L_z = (1/B) Σ (log Σ exp(x_i))²`
Reduces numerical errors in exp() for large logits; improves training stability without hurting quality.

**Auxiliary-Loss-Free Balancing (DeepSeek-V3)**
Maintains per-expert bias terms `b_i` that shift routing logits. Bias adjusted dynamically based on recent load: overloaded experts get negative bias; underloaded get positive. Avoids the quality vs. balance tension in auxiliary loss tuning.

### Expert Capacity

```
Capacity = capacity_factor × (tokens_per_batch / num_experts)
```

Tokens arriving at a full expert are either:
- **Dropped**: passed through residual connection unmodified (token overflow)
- **Redirected**: sent to the next-highest-scoring expert with remaining capacity

Recommended defaults: top-2 routing + capacity_factor=1.25. During inference (fixed batch), capacity factor can often be 1.0 or lower.

### Routing Analysis Findings

Empirical studies (OpenMoE, Mixtral analysis) show:
- Expert selection is highly **context-independent** for the same token surface form
- Consecutive tokens in a sequence tend to route to the **same experts** (sequential locality)
- Syntax-specific tokens (punctuation, function words) cluster strongly in specific experts
- No meaningful domain/topic-level specialization at the expert level

### Distributed Routing

In multi-GPU training, each expert typically lives on a separate device (**expert parallelism**). All-to-all communication is required to route tokens to their assigned experts and return results. This communication cost is the primary scaling challenge for large expert counts:
- FasterMoE (2022): topology-aware routing to minimize cross-node traffic, 17× speedup
- MegaBlocks (2022): block-sparse GPU kernels that treat dropped tokens efficiently

## Connections

- [[Mixture of Experts]] — parent concept; routing is the core mechanism
- [[Switch Transformer]] — introduced top-1 routing and the load-balancing auxiliary loss
- [[Load Balancing]] — broader treatment of balance strategies
- [[DeepSeek-V3]] — auxiliary-loss-free bias-based balancing
- [[Sparse Activation]] — routing is one form of learned sparse computation

## Open Questions

- Is token-level routing the right granularity? Sentence/document-level routing could reduce communication overhead.
- Can routing decisions be made interpretable or auditable?
- What is the optimal K for top-K routing at different model scales?

## Sources

- `grootendorst-moe-visual-2024`
- `huggingface-moe-blog-2024`
- `wolfe-moe-llms-2024`
