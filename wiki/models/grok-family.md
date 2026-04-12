---
title: "Grok Family"
type: model
tags: [grok, xai, reasoning, frontier-model, long-context]
created: 2026-04-12
updated: 2026-04-12
sources: [model-family-deltas-2026-04-12]
related: [[Reasoning Models]], [[GPT Family (OpenAI)]], [[Gemini Family (Google DeepMind)]]
status: draft
---

## Summary

The Grok family is xAI's frontier model line. The key current snapshot from this source is that `Grok 4.20` is the newest flagship, with a very large reported context window and explicit positioning as a reasoning model rather than a standard chat model with an optional reasoning mode.

## Key Points

- `Grok 4.20` is presented as xAI's newest flagship.
- Reported context window: **2,000,000 tokens**.
- xAI describes `Grok 4` as a **reasoning model**.
- The source specifically notes that Grok 4 is presented with **no non-reasoning mode**.

## Detail

That last point is the most distinctive one. Several frontier families now mix reasoning and non-reasoning modes inside one lineup; Grok, by contrast, is described here as reasoning-native. If that framing holds, it places Grok closer to the o-series and DeepSeek reasoning branch than to the traditional "chat first, think optionally" product pattern.

## Connections

- [[Reasoning Models]] — Grok's defining public positioning is reasoning-first.
- [[GPT Family (OpenAI)]] — Useful comparison because GPT-5 moved toward a unified routed system instead of a reasoning-only flagship.
- [[Gemini Family (Google DeepMind)]] — Another comparison point for how families separate generalist vs. deep-thinking tiers.

## Open Questions

- The wiki still needs direct-source ingest for the earlier Grok generations and their relation to Grok 4.20.
- The technical meaning of "no non-reasoning mode" needs verification from a primary source beyond the delta memo.
- No benchmark map is yet documented here.

## Sources

- `model-family-deltas-2026-04-12` — Update memo identifying Grok 4.20 as a missing frontier family page.
