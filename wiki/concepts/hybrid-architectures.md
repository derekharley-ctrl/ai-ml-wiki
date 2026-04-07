---
title: "Hybrid Architectures"
type: concept
tags: [architecture, hybrid, mamba, ssm, linear-attention, efficiency, long-context, jamba, zamba]
created: 2026-04-07
updated: 2026-04-07
sources: [raschka-attention-variants-2026, gu-mamba-2023, dao-mamba2-ssd-2024, lieber-jamba-2024, glorioso-zamba-2024]
related: [[Attention Mechanism]], [[Transformer Architecture]], [[Flash Attention]], [[Scaling Laws]], [[Multi-Head Attention]], [[Grouped-Query Attention]], [[Multi-Head Latent Attention]], [[Mixture of Experts]]
status: draft
---

## Summary

Hybrid architectures interleave cheap subquadratic layers — state-space models (SSMs) such as Mamba, or linear attention variants — with a sparse minority of full softmax-attention layers. The motivation is precise: full attention scales as O(n²) in sequence length and is the dominant cost for long contexts; SSM and linear-attention layers scale as O(n) but cannot reliably perform exact content-based lookup. Periodic full-attention layers recover retrieval fidelity at minimal additional cost. Jamba (AI21 Labs, 2024) and Zamba (Zyphra, 2024) are the clearest production examples of this pattern at the time of writing. The approach is architecturally orthogonal to Mixture-of-Experts (MoE) routing and can be combined with it.

> **Terminology note:** "Hybrid architecture" in the technical literature refers specifically to the SSM-plus-full-attention interleaving described here. Models such as Qwen3 and Kimi K2 are often loosely called "hybrid" in popular discourse, but both are pure Transformer MoE models and do not use SSM or linear-attention layers. Their architectural novelties (MLA, MuonClip) are distinct topics.

---

## Key Points

- **The core tradeoff:** Full attention is exact but quadratically expensive. SSMs and linear-attention layers are linear in cost but compress context into a fixed-size state, losing the ability to precisely retrieve arbitrary past tokens. Hybrid models stack mostly cheap layers with a minority of full-attention layers to get both.
- **Scaling ratio (mixing ratio):** In Jamba, one Transformer block appears every four Mamba blocks (roughly 1:3). Zamba goes further: a single shared attention module is reused across many Mamba layers. The optimal ratio is still an open empirical question.
- **Jamba (arXiv 2403.19887):** Lieber et al. (AI21 Labs, 2024). First major hybrid model at scale. Combines Transformer + Mamba blocks with MoE experts on some layers. Fits in a single 80 GB GPU; supports 256K context length. Demonstrated that hybrid design enables large memory savings and high throughput relative to pure Transformers at comparable benchmark performance.
- **Zamba (arXiv 2405.16712):** Glorioso et al. (Zyphra, 2024). 7B-parameter SSM-Transformer hybrid. Uniquely uses a single shared attention module rather than repeated full-attention layers, minimising the parameter overhead of the attention component. Trained on 1T tokens; fastest non-Transformer model at its scale. Achieves faster inference and lower memory footprint than comparable Transformers on long sequences.
- **Mamba-2 / SSD framework (arXiv 2405.21060):** Dao & Gu (2024). Shows that SSMs and variants of attention are mathematically related through structured semiseparable matrices ("state space duality"). This theoretical unification underpins why SSM layers can be substituted for attention layers at all, and why the two layer types compose well. Mamba-2's core layer is 2–8× faster than Mamba-1 while remaining competitive with Transformers on language modeling.
- **KV cache advantage:** Because SSM/linear layers maintain a constant-size recurrent state rather than a growing KV cache, hybrid models have significantly lower memory consumption at inference time for long sequences. Jamba demonstrated this explicitly, reporting a 3× smaller memory footprint versus a comparably-sized pure Transformer at 128K context.
- **Distinct from MoE:** MoE is about expert routing — which FFN parameters activate per token. Hybrid architectures are about layer type — which operations execute on every token. The two can be combined (Jamba does this).

---

## Detail

### Why Pure SSMs Are Insufficient

Mamba (Gu & Dao, 2023; arXiv 2312.00752) demonstrated linear-time sequence modeling via selective state spaces. The selective mechanism allows the SSM to filter which information to propagate — addressing the prior weakness of fixed-parameter SSMs on discrete language. However, the state is compressed: at each step, all prior context is encoded into a fixed-dimensional state vector. This means a pure Mamba model cannot, in general, retrieve an arbitrary token from 50,000 tokens ago without error — the information may have been compressed away. Empirical results on needle-in-a-haystack (NIAH) benchmarks showed pure Mamba models underperforming Transformers on precise retrieval tasks.

### How Periodic Full Attention Fixes This

Full softmax attention maintains a complete KV cache: every prior key and value is stored and can be queried exactly. By inserting one full-attention layer every N SSM/linear layers, the model gains the ability to perform exact lookups at those positions. The question of how frequently these "retrieval checkpoints" are needed depends on the task mix, but empirical results from Jamba and Zamba suggest that one full-attention layer per 3–8 cheap layers is sufficient to match pure-Transformer retrieval performance on most benchmarks.

### The State Space Duality Framework

Dao & Gu (2024) showed that SSMs and certain attention variants are both instances of a family of operations over structured semiseparable matrices. Specifically, the SSD (State Space Duality) framework reveals that Mamba-2's selective SSM can be written as a form of masked linear attention — and vice versa. This has practical consequences: it means the two layer types can share implementation infrastructure and justifies hybridising them at the theoretical level, not just empirically.

### Jamba Architecture

Jamba (Lieber et al., AI21 Labs, 2024) uses a repeating block structure: every 4-layer block contains a mix of Mamba and Attention sublayers, with some blocks also containing MoE FFNs. In the specific 52B-total-parameter configuration released, the model achieves:
- 256K effective context length
- Fits in a single 80 GB GPU (versus 2+ GPUs for a similarly-performing pure Transformer)
- 3× lower KV cache memory than a comparable pure Transformer at 128K context
- Competitive performance on standard language modeling benchmarks

The authors studied multiple interleaving schedules and found that architectural choices — specifically how Transformer and Mamba layers are combined, and which layers get MoE — are "crucial in large-scale modeling."

### Zamba Architecture

Zamba (Glorioso et al., Zyphra, 2024) introduced a distinct variation: a 7B model built on a Mamba backbone where attention is implemented via a single shared attention module interspersed at intervals. The sharing means the attention parameters are not replicated at each insertion point, keeping total parameter count close to a pure-Mamba baseline. Two-phase training (web data, then annealing on high-quality synthetic/instruct data) with rapid LR decay at the annealing phase. At inference, Zamba is significantly faster and uses less memory than Transformers of comparable capability for long-context generation.

### What Hybrid Architectures Are Not

**Qwen3** (Qwen Team, April 2025) is a pure Transformer family — both its dense models (0.6B–32B) and MoE models (30B-A3B, 235B-A22B) use standard multi-head attention with GQA. Qwen3's architectural novelty is in its thinking/non-thinking dual-mode post-training pipeline, not in SSM hybridisation. Context length is 32K tokens (with potential extension).

**Kimi K2** (Kimi Team, 2025; arXiv 2507.20534) is a 1T-parameter MoE Transformer with 32B activated parameters. It uses Multi-head Latent Attention (MLA) — a KV-cache compression technique — not SSM layers. Its chief architectural innovation is the MuonClip optimizer (Muon with QK-clip for training stability at scale). Context length is 128K. Calling it a "hybrid architecture" in the SSM sense is a category error.

---

## Comparison Table

| Model | Type | SSM Layers | Full Attention | Context | Released |
|---|---|---|---|---|---|
| Jamba 52B | Hybrid (Transformer + Mamba + MoE) | Yes (Mamba) | Periodic | 256K | Mar 2024 |
| Zamba 7B | Hybrid (Mamba + shared attention) | Yes (Mamba) | Single shared | Long | May 2024 |
| Mamba-1 | Pure SSM | Yes | None | Linear | Dec 2023 |
| Mamba-2 | Pure SSM (faster) | Yes (SSD) | None | Linear | May 2024 |
| Qwen3-235B | Pure Transformer MoE | No | Full GQA | 32K | Apr 2025 |
| Kimi K2 | Pure Transformer MoE | No | Full MLA | 128K | Jul 2025 |

---

## Connections

- [[Transformer Architecture]] — baseline that hybrid designs augment; full attention is the component that SSM layers replace for the majority of layers.
- [[Attention Mechanism]] — the softmax attention retained in hybrid models; provides exact retrieval that SSM layers cannot.
- [[Flash Attention]] — IO-aware attention kernel that makes each retained full-attention layer fast; hybrids depend on this for the attention component to not dominate wallclock time.
- [[Mixture of Experts]] — orthogonal routing technique; Jamba combines MoE with hybrid SSM-Attention layering.
- [[Multi-Head Latent Attention]] — KV-cache compression within pure Transformer architectures (e.g., Kimi K2); a different approach to the same long-context cost problem.
- [[Scaling Laws]] — open question whether hybrid models follow the same Chinchilla-style exponents as pure Transformers, or whether the mixing ratio itself becomes a hyperparameter that shifts the optimal compute frontier.
- [[Grouped-Query Attention]] — used in Qwen3 dense models; another efficiency technique for the attention component, applicable inside hybrid designs as well.

---

## Open Questions

- **Optimal mixing ratio:** What fraction of layers should be full attention versus SSM/linear? Does the optimal ratio depend on task type (retrieval-heavy vs. generation-heavy), context length, or model scale? No systematic scaling study exists yet.
- **Scaling law shifts:** Do hybrid architectures follow the same Chinchilla exponents as pure Transformers? If SSM layers change the effective parameter efficiency, the compute-optimal training point may shift.
- **MLA + SSM combination:** Can the KV-cache compression of Multi-head Latent Attention be combined with SSM hybrid layers for even greater memory efficiency on long contexts?
- **NIAH and long-context parity:** Do current hybrid models fully match pure-Transformer performance on needle-in-a-haystack tasks at maximum context, or does the sparse full-attention schedule introduce precision gaps?
- **Training dynamics:** Jamba noted that the interleaving schedule is "crucial" but did not provide a complete ablation over all configurations. What are the failure modes when full-attention layers are spaced too far apart?
- **Post-Mamba2 hybrids:** The SSD framework enables new linear-attention variants (GatedDeltaNet, Lightning Attention) as the cheap layer. Do these outperform Mamba-1/2 as the SSM component in a hybrid stack?

---

## Sources

- gu-mamba-2023 — Gu & Dao (2023). Mamba: Linear-Time Sequence Modeling with Selective State Spaces. arXiv 2312.00752.
- dao-mamba2-ssd-2024 — Dao & Gu (2024). Transformers are SSMs: Generalized Models and Efficient Algorithms Through Structured State Space Duality. arXiv 2405.21060.
- lieber-jamba-2024 — Lieber et al., AI21 Labs (2024). Jamba: A Hybrid Transformer-Mamba Language Model. arXiv 2403.19887.
- glorioso-zamba-2024 — Glorioso et al., Zyphra (2024). Zamba: A Compact 7B SSM Hybrid Model. arXiv 2405.16712.
- raschka-attention-variants-2026 — Raschka (2026). Analysis of attention variants and hybrid architectures.
