---
title: "Overview — The State of AI/ML"
type: overview
tags: [overview, synthesis]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017]
related: [[Transformer Architecture]], [[Scaling Laws]], [[Attention Mechanism]]
status: draft
---

# Overview — The State of AI/ML

## Summary

Modern AI is dominated by a single architectural paradigm: the **Transformer**, introduced in 2017. Nearly every frontier system — language models, vision models, multimodal systems, code models — is built on or derived from it. The field has moved through three overlapping eras: the deep learning revolution (2012–2017, dominated by CNNs and RNNs), the Transformer era (2017–present), and the scaling era (2020–present, where model size and data became the primary levers).

The central empirical discovery of the last five years is that **scale works**: larger models trained on more data with more compute produce qualitatively better capabilities, often in ways that weren't predicted in advance (emergent abilities). This has reshaped the field's research agenda, economics, and competitive dynamics.

## Key Structural Facts

- **Dominant architecture:** Transformer (self-attention + FFN, stacked)
- **Dominant training paradigm:** Pre-train on large text corpora, then fine-tune or align
- **Dominant scaling axis:** Parameters × Data × Compute (Chinchilla laws constrain the tradeoffs)
- **Frontier labs:** OpenAI, Anthropic, Google DeepMind, Meta AI, xAI, Mistral, Cohere
- **Key open questions:** alignment/safety, reasoning reliability, long-context, multimodality, embodiment, inference cost

## Major Threads (active as of 2026)

1. **Foundation models at scale** — GPT-4 class and beyond; increasingly multimodal
2. **Alignment and safety** — RLHF, Constitutional AI, interpretability, evals
3. **Efficient inference** — Quantization, speculative decoding, MoE, hardware co-design
4. **Reasoning and agents** — Chain-of-thought, tool use, multi-step planning
5. **Open-weights ecosystem** — Llama family, Mistral, Qwen, GPT-OSS; democratizing access
6. **Interpretability** — Mechanistic understanding of what models learn

### MoE as the Dominant Scaling Strategy

The field has largely converged on **[[Mixture of Experts]]** as the architecture for scaling beyond dense model limits. The pattern: replace dense FFN layers with N routed experts, activate only K per token (typically K=1 or K=2), and achieve far larger parameter counts without proportional compute cost. Sparsity ratios are increasing — from Mixtral's ~3.7:1 to DeepSeek-V3's ~18:1 to GPT-OSS 120B's ~23:1 — driven by aggressive quantization of expert weights (e.g., MXFP4). Key open problem: load balancing during training remains unsolved in a clean way.

## Evolving Thesis

> The Transformer is the "assembly language" of modern AI. The next decade of progress is less about new architectures and more about what you build with this substrate: how you train it, align it, scale it, deploy it cheaply, and make it reliably reason. The hard problems are now data quality, evaluation, safety, and cost — not the model architecture itself.

_This thesis will update as more sources are ingested._

## Open Questions

- Will the Transformer be displaced, or will we optimize around it indefinitely?
- What are the actual capability limits of scaling? Is there a wall?
- How do we know when a model is actually reasoning vs. pattern-matching?
- What does "alignment" require at the limit?

## Sources

- [[vaswani-attention-2017]]
