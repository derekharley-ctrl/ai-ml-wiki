---
title: "DeepSeek Family"
type: model
tags: [deepseek, open-weight, reasoning, moe, agentic]
created: 2026-04-12
updated: 2026-04-12
sources: [model-family-deltas-2026-04-12]
related: [[DeepSeek-V3]], [[Reasoning Models]], [[Mixture of Experts]], [[Multi-Head Latent Attention]]
status: draft
---

## Summary

The DeepSeek family has evolved beyond a single `DeepSeek-V3` architecture story into a broader model family that combines efficient open-weight base models, integrated reasoning modes, and increasingly agentic tool-use behavior. The key 2025 shift is that DeepSeek's product line now spans both non-thinking and thinking modes inside one family rather than separating standard chat from reasoning into wholly different brands.

## Key Points

- `DeepSeek-V3` remains the core architectural reference point: sparse MoE, FP8 training, MLA, and low-cost training.
- `DeepSeek-V3.1` (2025-08-21) introduced a unified family with both think and non-think modes.
- In DeepSeek's API naming, `deepseek-chat` maps to non-thinking mode and `deepseek-reasoner` maps to thinking mode.
- Both V3.1 modes are described with **128K context**.
- `DeepSeek-V3.2` (2025-12-01) is the successor generation.
- `DeepSeek-V3.2-Speciale` is the stronger reasoning branch in the updated family.
- DeepSeek says V3.2 is its first model with **thinking integrated directly into tool use**.

## Detail

### From Architecture Page to Family Page

Before this ingest, the wiki's DeepSeek coverage centered on `[[DeepSeek-V3]]` as an important MoE architecture. That is still useful, but it no longer captures the product-family arc. The family now matters for three reasons:

1. DeepSeek has a stable public split between thinking and non-thinking modes.
2. Reasoning is being integrated into practical tool use rather than treated as a separate benchmark-only capability.
3. The release cadence has moved beyond V3 itself, making a family page necessary for chronology and positioning.

### V3.1 and V3.2

The source identifies `DeepSeek-V3.1` as the transition release and `DeepSeek-V3.2` as the official successor. The most important qualitative claim is not a raw benchmark delta but the product-design shift: **thinking is now integrated directly into tool use**, which aligns DeepSeek with the same frontier direction seen in OpenAI's o4-mini and newer agentic model families.

## Connections

- [[DeepSeek-V3]] — Architectural core page; still the right place for FP8, MLA, and routing details.
- [[Reasoning Models]] — DeepSeek's think/non-think split is one of the clearest open-weight examples of reasoning as a first-class family feature.
- [[AI Agents]] — Tool-integrated thinking pushes DeepSeek from pure model capability toward agentic systems.
- [[Mixture of Experts]] — DeepSeek remains one of the most important open-weight MoE lineages.

## Open Questions

- The source provides release-level deltas but not enough primary detail yet for a fully current family page.
- It remains unclear whether `V3.2-Speciale` reflects a model-architecture branch, a post-training branch, or mainly a product packaging distinction.
- The wiki still needs direct primary-source ingest for DeepSeek V3.1 and V3.2 technical specifics.

## Sources

- `model-family-deltas-2026-04-12` — Update memo capturing DeepSeek V3.1 and V3.2 as a family-level evolution beyond `DeepSeek-V3`.
