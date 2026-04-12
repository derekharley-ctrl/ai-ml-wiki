---
title: "Gemma Family"
type: model
tags: [gemma, google, open-weight, edge-models, multimodal]
created: 2026-04-12
updated: 2026-04-12
sources: [model-family-deltas-2026-04-12]
related: [[Gemini Family (Google DeepMind)]], [[Llama Family]], [[Mixture of Experts]]
status: draft
---

## Summary

The Gemma family is Google's open-model line, positioned as a lighter-weight complement to the frontier Gemini family. The key current update is `Gemma 3n`, a mobile-first multimodal family designed for very low-memory deployment while still covering broad multilingual text and vision use cases.

## Key Points

- `Gemma 3n` launched on **2025-06-26**.
- It is framed as Google's **mobile-first** open model family.
- The line uses **E2B** and **E4B** effective-size variants.
- Google describes the architecture as built around **MatFormer**.
- Reported memory targets are as low as **2GB / 3GB**.
- Text coverage spans **140 languages**.
- Multimodal understanding is described for **35 languages**.

## Detail

Gemma's role in the ecosystem is not to beat Gemini at the frontier. Its importance is that it gives Google a credible open and edge-deployable family with modern multimodal and multilingual characteristics. That makes it comparable less to Claude/GPT and more to the "practical deployable open model" lane occupied by small Llama, Qwen, and similar families.

## Connections

- [[Gemini Family (Google DeepMind)]] — Closed frontier counterpart; Gemma fills the open-weight and device-friendly slot in Google's lineup.
- [[Llama Family]] — Another major open family with a strong fine-tuning ecosystem.
- [[Fine-Tuning]] — Gemma is likely to matter more for downstream adaptation than for frontier benchmark competition.

## Open Questions

- The wiki still needs direct primary-source ingest for Gemma's earlier generations and design rationale.
- "Effective size" needs a dedicated explanation if Gemma becomes a recurring topic.
- The exact relationship between MatFormer and the family's efficiency claims is not yet documented here.

## Sources

- `model-family-deltas-2026-04-12` — Update memo identifying Gemma 3n as a missing family page.
