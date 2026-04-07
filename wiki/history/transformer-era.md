---
title: "Transformer Era"
type: history
tags: [history, transformer, bert, gpt, foundation-models, chatgpt, scaling]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017, kaplan-scaling-laws-2020, hoffmann-chinchilla-2022, ouyang-instructgpt-2022]
related: [[AI History Timeline]], [[Deep Learning Revolution]], [[Transformer Architecture]], [[Scaling Laws]], [[RLHF]], [[GPT-OSS 120B]], [[Llama Family]]
status: draft
---

## Summary

The Transformer era begins in June 2017 with "Attention Is All You Need" and is still ongoing. Its defining arc: a single architecture (Transformer) first dominated NLP, then vision, then all modalities; scale became the primary lever; alignment became industrialized; and by 2022–2023 AI became a mass consumer product for the first time.

## Key Points

- The Transformer (2017) was not immediately dominant — BERT (2018) was the first widespread adoption in NLP.
- BERT (encoder) and GPT (decoder) established two training paradigms; decoder-only has since won for generation at scale.
- GPT-2 (2019) and GPT-3 (2020) established that scale alone produces qualitative capability jumps — "emergent" behaviors at ~10B+ parameters.
- Scaling laws (Kaplan 2020, Chinchilla 2022) gave the paradigm a theoretical foundation. See [[Scaling Laws]].
- InstructGPT (2022) proved that alignment via RLHF converts raw capability into reliable usefulness. See [[RLHF]].
- ChatGPT (November 2022) was the consumer tipping point: 100M users in 2 months.
- Open-weight models (Llama 2023, Mixtral 2023) democratized access and ignited a research explosion outside top labs.
- MoE architectures (Mixtral, DeepSeek-V3, GPT-OSS) dominated the 2023–2025 efficiency push.
- Reasoning models (o1, R1, 2024) introduced inference-time scaling as a new axis.

## Periodization

| Period | Defining Event | Key Shift |
|---|---|---|
| 2017–2018 | Transformer + BERT | Architecture locked in |
| 2019–2020 | GPT-2, GPT-3 | Scale as strategy |
| 2021–2022 | Codex, CLIP, RLHF | Productization + alignment |
| 2022–2023 | ChatGPT, GPT-4, Llama | Mass adoption + open weights |
| 2024–2025 | MoE efficiency, reasoning models | Inference-time scaling |

## Connections

- [[Transformer Architecture]] — The foundational architecture for this entire era.
- [[Scaling Laws]] — Mathematical framework justifying the scaling bet.
- [[RLHF]] — Alignment technique that enabled the ChatGPT moment.
- [[Llama Family]] — The open-weight thread of this era.
- [[Mixture of Experts]] — The dominant architecture shift in the efficiency phase.
- [[Deep Learning Revolution]] — The preceding era this builds on.

## Open Questions

- Does "the Transformer era" end with reasoning models, or are they a continuation?
- The decoder-only win over encoder models (BERT) — is this fundamental or contingent on scale?
- When does "foundation model" stop being a useful category if everything is a foundation model?

## Sources

- vaswani-attention-2017
- kaplan-scaling-laws-2020
- hoffmann-chinchilla-2022
- ouyang-instructgpt-2022
