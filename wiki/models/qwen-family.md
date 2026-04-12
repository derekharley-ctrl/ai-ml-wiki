---
title: "Qwen Family"
type: model
tags: [qwen, alibaba, open-weight, reasoning, moe]
created: 2026-04-12
updated: 2026-04-12
sources: [model-family-deltas-2026-04-12]
related: [[Mixture of Experts]], [[Reasoning Models]], [[Llama Family]], [[Mistral Family]]
status: draft
---

## Summary

The Qwen family is Alibaba's broad open-weight model line. As of 2025-2026, its most important shift is that Qwen no longer fits a single architectural label: the family includes both dense and MoE variants and explicitly supports switching between thinking and non-thinking modes. That makes Qwen one of the clearest open-family examples of the frontier-wide move toward reasoning-aware product design.

## Key Points

- `Qwen3` released on **2025-04-29**.
- The family includes both **dense** and **MoE** models.
- Qwen3 introduced seamless switching between **thinking** and **non-thinking** modes.
- Later `Qwen3-2507` split into dedicated `Instruct` and `Thinking` branches.
- Reported sizes include **235B-A22B**, **30B-A3B**, and **4B**.
- Long context is listed at **256K**, extendable to **1M**.

## Detail

Qwen matters because it combines three trends in one open family:

- architectural pluralism (dense + MoE),
- explicit reasoning-mode control,
- and long-context deployment at multiple scales.

This places it closer to the modern frontier product pattern than older open families that were mostly a single base-model lineage plus instruction tuning.

## Connections

- [[Reasoning Models]] — Qwen's thinking/non-thinking split is a productized form of reasoning control.
- [[Mixture of Experts]] — Part of the family uses MoE rather than dense-only scaling.
- [[Llama Family]] — Useful open-weight comparison because Llama moved later into MoE and multimodality.
- [[Mistral Family]] — Another major open family now spanning multiple deployment tiers.

## Open Questions

- The family needs direct primary-source ingest for training details, benchmark positioning, and tier chronology.
- It is still unclear how much the "thinking" mode is a training distinction versus an inference/policy distinction.
- The wiki does not yet have enough source depth to map the full pre-Qwen3 lineage.

## Sources

- `model-family-deltas-2026-04-12` — Update memo identifying Qwen3 and Qwen3-2507 as a missing family-level gap in the wiki.
