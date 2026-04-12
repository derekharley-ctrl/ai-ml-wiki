---
title: "model-family-deltas-2026-04-12"
type: paper
tags: [model-families, frontier-models, open-weight-models, 2026-update]
created: 2026-04-12
updated: 2026-04-12
sources: [model-family-deltas-2026-04-12]
related: [[GPT Family (OpenAI)]], [[OpenAI o-series (Reasoning Models)]], [[Claude Family (Anthropic)]], [[Gemini Family (Google DeepMind)]], [[Llama Family]], [[DeepSeek Family]], [[Qwen Family]], [[Gemma Family]], [[Mistral Family]], [[Grok Family]]
status: current
---

## Summary

This source is a comparative update memo rather than a primary technical report. Its value is as a delta map: it identifies where the current wiki's model-family coverage had fallen behind the state of public model lineups as of 2026-04-12. The strongest updates are generational shifts in the major frontier families: GPT moved from GPT-4.1 to GPT-5/GPT-5.4, Gemini from 2.5 to 3/3.1, Claude's numbered line from generic Claude 4 to the 4.5/4.6 snapshot, and Llama from dense text-first models to multimodal Mixture-of-Experts with Llama 4.

## Key Points

- The largest family-level gap was structural, not incremental: several pages were missing entire generations rather than needing minor benchmark refreshes.
- OpenAI's frontier chat line now centers on GPT-5/GPT-5.4, while the o-series continues as a converging but separate reasoning branch with o3-pro as a reliability tier.
- Gemini 3 and Claude 4.5/4.6 show that frontier families are splitting more explicitly into generalist, efficient, and specialized reasoning variants.
- Llama 4 is the most important open-weight architectural shift in the source: Meta's flagship family is no longer purely dense and text-first.
- DeepSeek, Qwen, and Mistral each now need family-level treatment rather than single-model pages; the ecosystem has outgrown one-page-per-release coverage.
- Gemma and Grok are now important enough as current families to merit dedicated model pages in the index.

## Detail

### Existing Pages Needing Major Revision

The memo identifies six high-priority updates to existing model-family coverage:

1. `[[GPT Family (OpenAI)]]` needed a new top-level generation for GPT-5 and GPT-5.4.
2. `[[OpenAI o-series (Reasoning Models)]]` needed `o3-pro` and a clearer explanation of convergence with the GPT line.
3. `[[Claude Family (Anthropic)]]` needed its active lineup updated from generic Claude 4 wording to Claude 4.5/4.6.
4. `[[Gemini Family (Google DeepMind)]]` needed a full new generation for Gemini 3 / 3.1.
5. `[[Llama Family]]` needed a major architectural correction because Llama 4 is multimodal and MoE-based.
6. DeepSeek coverage needed to expand from `[[DeepSeek-V3]]` into a family-level frame.

### New Family Pages Justified by the Source

The memo also makes a direct case for new family pages where the wiki had no appropriate home:

- `[[Qwen Family]]`
- `[[Gemma Family]]`
- `[[Mistral Family]]`
- `[[Grok Family]]`

These are not speculative additions; they are needed because the source describes current lineups, positioning, and product-tier structure that cannot be represented by isolated model pages alone.

## Connections

- [[GPT Family (OpenAI)]] — Most urgent update; GPT-5.4 is the new frontier baseline.
- [[OpenAI o-series (Reasoning Models)]] — Now better read as a parallel branch that partly converges with the GPT family.
- [[Gemini Family (Google DeepMind)]] — Missing an entire generation before this ingest.
- [[Llama Family]] — Architectural story changed materially with Llama 4.
- [[DeepSeek Family]] — The source motivates the shift from a single-model page to a family page.
- [[Mistral Family]] — Current lineup is too broad to represent through [[Mixtral 8x7B]] alone.

## Open Questions

- Because this source is a synthesized delta memo, each claimed update should eventually be reinforced with direct primary-source ingest where the wiki needs technical depth.
- The line between "family page" and "single flagship model page" will keep moving as vendors accelerate release cadence.
- Several newer claims are product-line and model-doc based rather than paper-based; the wiki may need a clearer convention for live product-family sources.

## Sources

- `model-family-deltas-2026-04-12` — Raw update memo comparing `wiki/models` against public model-family sources as of 2026-04-12.
