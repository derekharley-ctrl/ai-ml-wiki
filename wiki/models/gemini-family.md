---
title: "Gemini Family (Google DeepMind)"
type: model
tags: [gemini, google, google-deepmind, language-model, frontier-model, multimodal, mixture-of-experts]
created: 2026-04-07
updated: 2026-04-12
sources: [google-gemini1-techreport-2023, google-gemini15-techreport-2024, google-gemini25-techreport-2025, model-family-deltas-2026-04-12]
related: [[Google Brain]], [[Transformer Architecture]], [[Scaling Laws]], [[Mixture of Experts]]
status: current
---

## Summary

The Gemini family is Google DeepMind's series of frontier multimodal models, spanning five generations (1.0 through 3.1) released between December 2023 and late 2025. Gemini is distinguished by two architectural commitments made from the outset: native multimodality (text, image, audio, and video processed through shared weights, not bolted-on adapters) and training on Google's custom TPU infrastructure via JAX and the Pathways system. Beginning with Gemini 1.5, the family adopted a confirmed sparse [[Mixture of Experts]] architecture. The naming convention organizes models into tiers — Ultra, Pro, Flash, Flash-Lite, Nano, and now Deep Think — encoding capability and deployment target. Gemini 2.5 introduced integrated "thinking"; Gemini 3 extends that split into a clearer family structure with generalist, efficient, and specialized deep-reasoning variants.

---

## The Tier Structure

Google uses a consistent tier vocabulary across all Gemini generations, though not every tier appears in every generation:

| Tier | Target | Positioning |
|------|--------|-------------|
| **Ultra** | Cloud/research | Highest capability; most compute-intensive. Used only in 1.0. |
| **Pro** | General API use | Primary workhorse; best capability-per-cost for complex tasks. |
| **Flash** | Production/high-throughput | Fast and cheap; frequently surpasses prior-gen Pro in quality. |
| **Flash-Lite** | Edge production | Most economical API tier; introduced in 2.0. |
| **Nano** | On-device | Runs on mobile hardware (Pixel phones); introduced in 1.0. |

The Ultra tier was retired after 1.0 — subsequent generations folded the top-capability slot into Pro Experimental or an enhanced Pro. The Flash tier grew in importance: 2.0 Flash outperformed 1.5 Pro on most benchmarks at twice the speed, and 2.5 Flash is itself a thinking model.

---

## Model Lineage Table

| Model | Release | Context Window | Modalities | Standout Feature |
|-------|---------|----------------|------------|-----------------|
| Gemini 1.0 Nano-1 | Dec 2023 | 32K | Text | On-device; ~1.8B params |
| Gemini 1.0 Nano-2 | Dec 2023 | 32K | Text | On-device; ~3.25B params |
| Gemini 1.0 Pro | Dec 2023 | 32K | Text, image, audio, video | Initial API offering |
| Gemini 1.0 Ultra | Dec 2023 (API: early 2024) | 32K | Text, image, audio, video | First to surpass human experts on MMLU (claimed) |
| Gemini 1.5 Pro | Feb 2024 (preview); GA May 2024 | 1M tokens (2M experimental) | Text, image, audio, video, code | Longest context window at launch; sparse MoE |
| Gemini 1.5 Flash | May 2024 | 1M tokens | Text, image, audio, video, code | Fast/cheap variant of 1.5 Pro |
| Gemini 2.0 Flash | Dec 2024 (exp); GA Feb 2025 | 1M tokens | Text, image, audio, video + native output | Agentic launch; native multimodal output |
| Gemini 2.0 Flash-Lite | Feb 2025 (preview) | 1M tokens | Text, image, audio, video | Most economical 2.0 tier |
| Gemini 2.0 Pro (Experimental) | Feb 2025 | 2M tokens | Text, image, audio, video | Best coding/complex prompts in 2.0 family |
| Gemini 2.5 Pro | Mar 2025 | 1M tokens (2M upcoming) | Text, image, audio, video, code | Integrated thinking; SOTA coding and reasoning |
| Gemini 2.5 Flash | May 2025 | 1M tokens | Text, image, audio, video, code | Thinking model at Flash price point |
| Gemini 3 | 2025-11 | — | Multimodal | Full next generation; folds multimodality + reasoning + tool use together |
| Gemini 3.1 Pro | 2025-2026 | — | Multimodal | Current flagship generalist tier |
| Gemini 3 Flash | 2025-2026 | — | Multimodal | Current high-throughput tier |
| Gemini 3.1 Flash-Lite | 2025-2026 | — | Multimodal | Current economical tier |
| Gemini 3.1 Deep Think | 2025-2026 | — | Multimodal | Specialized reasoning tier |

---

## Gemini 1.0 (December 2023)

### Variants and Parameters

Three distinct model sizes were released simultaneously under the "Gemini 1.0" banner:

- **Ultra**: The largest model, intended for data center deployment. API access followed in early 2024 as "Gemini Advanced."
- **Pro**: The mid-tier model available immediately via the Gemini API and Bard (later renamed Gemini). Scored 79.13% on MMLU.
- **Nano**: Two sub-variants for on-device inference — Nano-1 (~1.8B parameters) and Nano-2 (~3.25B parameters) — deployed on Pixel 8 Pro hardware.

### Multimodal Architecture

Gemini 1.0 was described as natively multimodal: a single model jointly trained on text, image, audio, and video rather than separate encoders stitched together post-hoc. Images are encoded at multiple resolutions; video is processed as a sequence of frames; audio enters via features extracted from Google's Universal Speech Model (USM) at 16 kHz. Training used JAX on TPU v4 and v5e pods, coordinated via the Pathways system.

### Benchmark Claims and the MMLU Controversy

Google's technical report claimed Gemini Ultra achieved 90.04% on MMLU — the first model to surpass the human expert threshold of 89.0% and ahead of GPT-4's reported 86.4–87.3%. The claim received immediate scrutiny on two grounds:

1. **Evaluation methodology mismatch**: Google used chain-of-thought prompting with 32-shot examples (CoT@32) for Gemini, while GPT-4's published MMLU score used the standard 5-shot format. The two numbers measure different things and are not directly comparable.
2. **Demo video fabrication**: The widely circulated launch video was heavily edited — cuts were made between prompts and responses, real-time multimodal interaction was simulated rather than live, and outputs were shortened. Google acknowledged the video was "intended to inspire developers" and was not a faithful demonstration of real-time performance.

On a like-for-like 5-shot basis, independent evaluators placed Gemini Ultra's advantage over GPT-4 as modest. The episode became a prominent case study in benchmark manipulation and marketing theater in the frontier model era. See [[MMLU]] for broader context on benchmark inflation.

Gemini Ultra did outperform GPT-4 on 30 of 32 reported academic benchmarks, but the methodology choices undermined the credibility of those comparisons.

---

## Gemini 1.5 Pro (February 2024)

### The 1-Million-Token Context Window

Gemini 1.5 Pro's defining contribution is its context window: 1 million tokens at general availability, with experimental support up to 10 million tokens reported in the technical report (arXiv:2403.05530). At launch, this was the longest context window of any production foundation model by a substantial margin.

The context extension required significant architectural changes throughout the model stack. The technical report confirms Gemini 1.5 Pro is a **sparse Mixture of Experts Transformer** — explicitly disclosed by Jeff Dean and confirmed in the technical report. This MoE foundation (building on the Shazeer et al. 2017 sparsely-gated MoE lineage, the same thread as [[Switch Transformer]]) allows the model to match Gemini 1.0 Ultra quality while consuming significantly less training compute, since only a subset of experts activates per token. See [[Mixture of Experts]] for the full architectural treatment.

The long-context mechanism is described functionally in Google's documentation ("a series of significant changes across the model stack") but no specific mechanism name (e.g., ring attention, sliding window attention) has been officially disclosed.

### Needle-in-a-Haystack Performance

The technical report evaluated long-context retrieval using the NIAH (Needle in a Haystack) protocol — locating a specific fact embedded in a massive surrounding document:

- **100% recall** maintained up to 530K tokens.
- **99.7% recall** at 1M tokens.
- Near-perfect (>99%) retrieval demonstrated up to 10M tokens in controlled testing.

Concrete real-world equivalents: 1M tokens can accommodate 1 hour of video, 11 hours of audio, more than 30,000 lines of code, or approximately 700,000 words of text.

### Multimodal Capabilities

1.5 Pro handles video natively (not via frame-sampling workarounds), long-form audio, PDFs, and code repositories. The model can reason over an entire feature film or a large codebase in a single context — a qualitative step change in how multimodal reasoning could be applied to long-form content.

### Flash Variant

Gemini 1.5 Flash (released May 2024) is a distilled, faster, cheaper variant of 1.5 Pro sharing the same 1M token context. It targets high-throughput production workloads where latency and cost dominate over peak capability.

---

## Gemini 2.0 (December 2024 / February 2025)

Google positioned Gemini 2.0 as the beginning of the "agentic era" — models designed not just to answer queries but to take actions across multi-step workflows with native tool use.

### Variants

- **2.0 Flash** (experimental: December 2024; GA: February 5, 2025): The lead release. Outperforms 1.5 Pro on most benchmarks at twice the speed. The headline architectural addition is native multimodal output: 2.0 Flash can generate images interleaved with text and produce steerable multilingual TTS audio natively, not just process them as inputs.
- **2.0 Flash-Lite** (preview: February 2025): The most cost-efficient model in the 2.0 family. Matches or exceeds 1.5 Pro on Bird-SQL, FACTS Grounding, MATH, and MMMU benchmarks despite lower cost.
- **2.0 Pro (Experimental)** (preview: February 2025): Google's best coding and complex-reasoning model in the 2.0 generation. Largest improvement over Flash on SimpleQA (+50%). Carries a 2M token context window. Was still experimental at announcement — GA timeline was not committed.

### Agentic Capabilities

2.0 Flash was built with agent workflows as a first-class concern: native tool use, compositional function calling, improved instruction following for multi-step plans, and native UI-action capabilities (enabling computer-use-style operation). Google demonstrated this via Project Astra (universal AI assistant prototype), Project Mariner (browser agent), and Jules (software engineering agent). See [[AI Agents]] for the broader architectural framework these models inhabit.

### Training Infrastructure

Gemini 2.0 was trained on Trillium TPUs (Google's sixth-generation TPU, also known as TPU v6e), which deliver up to 4× faster training for dense LLMs compared to TPU v5e and double the HBM per chip. Each Trillium pod operates with significantly higher ICI bandwidth than prior generations.

---

## Gemini 2.5 (March–May 2025)

### Overview

Gemini 2.5 is the current frontier of the family. The defining new capability is **integrated thinking**: extended chain-of-thought reasoning baked into the model itself with a controllable compute budget, rather than a prompting technique or separate inference mode. The technical report was published as arXiv:2507.06261 in July 2025. See [[Reasoning Models]] for the broader context of thinking model development across the frontier.

### Gemini 2.5 Pro (March 25, 2025)

The flagship model. Key specifications:
- **Context window**: 1M tokens (2M in preview)
- **Modalities**: Text, image, audio, video (up to 3 hours of video), code
- **Thinking**: Integrated chain-of-thought, budget-controllable
- **Coding**: SWE-bench Verified 63.8% (custom agent setup)

### Gemini 2.5 Flash (May 20, 2025)

A thinking model at the Flash price point — unusual in bringing extended reasoning to the cost-efficient tier. Hybrid thinking control allows the budget for reasoning steps to be adjusted, enabling latency/quality tradeoffs.

Key specifications:
- **Context window**: 1M tokens
- **Benchmarks**: Global-MMLU-Lite 88.4%, AIME 2024 88.0%, GPQA 82.8%, MMMU 79.7%, FACTS Grounding 85.3%

## Gemini 3 / 3.1 (November 2025 onward)

Google introduced `Gemini 3` on **2025-11-18**. The family-level positioning is explicit: Gemini 3 combines Gemini 1's multimodality and long-context strengths with Gemini 2's thinking, reasoning, and tool-use trajectory. In other words, Gemini 3 is presented less as a radically new philosophy and more as a convergence generation that unifies Google's previous major lines of improvement.

The current public lineup now highlights:

- **Gemini 3.1 Pro** — flagship generalist tier
- **Gemini 3 Flash** — fast production tier
- **Gemini 3.1 Flash-Lite** — economical tier
- **Gemini 3.1 Deep Think** — explicit reasoning-specialist tier

The most important conceptual update is `Deep Think`: earlier Gemini releases treated thinking as a feature within Pro/Flash variants, while the current family makes specialized deep reasoning a first-class lineup branch.

---

## Architecture Notes

### What Google Has Confirmed

| Feature | Status | Notes |
|---------|--------|-------|
| Native multimodality | Confirmed, all versions | Jointly trained on text/image/audio/video from inception |
| Sparse MoE | Confirmed from 1.5 onward | Explicit in 1.5 technical report; Jeff Dean public statements |
| TPU training | Confirmed, all versions | 1.0 on TPU v4/v5e; 2.0 on Trillium (v6e); JAX + Pathways |
| 1M token context | Confirmed from 1.5 onward | 99.7% recall at 1M; specific mechanism undisclosed |
| Integrated thinking | Confirmed from 2.5 | Budget-controllable extended CoT |
| Parameter counts | Mostly undisclosed | Nano-1 (~1.8B) and Nano-2 (~3.25B) are the only public figures |

### What Remains Undisclosed

Google has not published expert counts, total parameter counts for Ultra/Pro/Flash variants, or granular training data composition. The long-context architecture is described functionally but without mechanism names. This opacity is consistent across all Google frontier model releases.

### Multimodal From the Ground Up

Unlike GPT-4V (which added vision via a separate vision encoder connected to a language model), Gemini's architecture trains all modalities jointly from the start. Video is encoded as frame sequences; audio enters via USM features; images are handled at multiple resolutions. This joint training enables cross-modal reasoning at inference time rather than treating modalities as independent inputs through separate pathways.

---

## Benchmark Performance Table

The table below assembles key reported scores. **Important caveat**: Google uses varying evaluation methodologies across reports (shot counts, CoT vs. non-CoT, agent scaffolding), so cross-model and cross-lab comparisons require care. See [[MMLU]] and [[Statistical Evaluation]] for methodological context.

| Benchmark | 1.0 Ultra | 1.0 Pro | 1.5 Pro | 2.0 Flash | 2.5 Pro | 2.5 Flash |
|-----------|-----------|---------|---------|-----------|---------|-----------|
| MMLU (reported) | 90.04% (CoT@32) | 79.1% | ~85% | — | — | 88.4%* |
| GPQA Diamond | — | — | — | — | 84.0% | 82.8% |
| AIME 2024 | — | — | — | — | 92.0% | 88.0% |
| AIME 2025 | — | — | — | — | 86.7% | — |
| MMMU | — | — | — | — | — | 79.7% |
| SWE-bench Verified | — | — | — | — | 63.8% | — |
| Humanity's Last Exam | — | — | — | — | 18.8% | — |
| FACTS Grounding | — | — | — | — | — | 85.3% |

*2.5 Flash uses Global-MMLU-Lite, a different variant than the original MMLU.

*Dashes indicate the benchmark was not prominently reported for that model generation.*

---

## Connections

- [[Mixture of Experts]] — Gemini 1.5 and later are confirmed sparse MoE Transformers; same architectural lineage as [[Switch Transformer]] and [[Mixtral 8x7B]].
- [[Google Brain]] — Gemini is the product of the 2023 merger of Google Brain and DeepMind; the TPU/JAX/Pathways infrastructure is a Google Brain legacy.
- [[Transformer Architecture]] — All Gemini variants are Transformer-based; 1.5+ add MoE layers over the standard decoder architecture.
- [[Scaling Laws]] — Gemini's tier structure (Ultra/Pro/Flash/Nano) reflects compute-optimal model sizing for different deployment regimes, consistent with Chinchilla-era thinking on the capability/cost tradeoff.
- [[Reasoning Models]] — Gemini 2.5's thinking mode places it in the same category as o1 and the DeepSeek reasoning family; extended CoT trained in rather than prompted.
- [[Flash Attention]] — Likely used internally for efficient attention computation; Google does not specifically credit it in published reports.
- [[MMLU]] — The 1.0 Ultra MMLU controversy is a key example of benchmark methodology manipulation documented in that page.
- [[Statistical Evaluation]] — The benchmark comparison issues with Gemini 1.0 illustrate the SE and methodology concerns covered there.
- [[Llama Family]] — The dominant open-weight alternative at the same capability tier; Gemini and Llama represent the closed/open frontier split.

---

## Open Questions

1. **MoE in 1.0**: Is the original Gemini 1.0 also MoE, or did MoE enter explicitly with 1.5? The 1.0 technical report does not confirm MoE; 1.5 is the first explicit disclosure. The compute-efficiency argument in the 1.5 report ("comparable quality to 1.0 Ultra at less compute") implies MoE was the key change, suggesting 1.0 may have been dense.
2. **Parameter counts**: Total and active parameter counts for non-Nano variants remain undisclosed. Rough estimates from latency and cost signals are possible but not authoritative.
3. **Long-context mechanism**: What architectural technique enables 1M+ token contexts? Ring attention, sparse/sliding window attention, a Pathways-level solution? The technical reports describe outcomes but not implementation.
4. **Ultra's retirement**: Why was the Ultra tier discontinued after 1.0? The MoE transition in 1.5 likely enabled Pro to reach Ultra-equivalent quality at lower cost, but Google has not explained the tier decision explicitly.
5. **Training data and benchmark contamination**: Gemini's training corpus beyond "web, books, code, images, audio, video" is not documented. Overlap with benchmark evaluation sets is therefore unverifiable — a persistent concern given the MMLU controversy.
6. **Thinking training methodology**: Whether Gemini 2.5's thinking approach mirrors [[Reasoning Models]]' GRPO/RL-from-verifiable-rewards pattern (as in DeepSeek-R1) or uses a distinct Google-internal method is not fully disclosed in arXiv:2507.06261.
7. **Gemini 3 architecture**: The source confirms the generation and product lineup, but not whether Gemini 3 changes the core MoE/long-context stack materially or mainly productizes it more clearly.

---

## Sources

- `google-gemini1-techreport-2023` — Google DeepMind (2023). *Gemini: A Family of Highly Capable Multimodal Models.* Original technical report covering 1.0 Ultra/Pro/Nano.
- `google-gemini15-techreport-2024` — Google DeepMind (2024). *Gemini 1.5: Unlocking multimodal understanding across millions of tokens of context.* arXiv:2403.05530.
- `google-gemini25-techreport-2025` — Google DeepMind (2025). *Gemini 2.5: Pushing the Frontier with Advanced Reasoning, Multimodality, Long Context, and Next Generation Agentic Capabilities.* arXiv:2507.06261.
- `google-gemini20-blog-2024` — Google Blog (December 2024). *Google introduces Gemini 2.0: A new AI model for the agentic era.*
- `google-gemini25-blog-2025` — Google Blog (March 2025). *Gemini 2.5: Our newest Gemini model with thinking.*
- `model-family-deltas-2026-04-12` — Update memo capturing Gemini 3 (2025-11-18) and the current 3.1 Pro / Flash / Flash-Lite / Deep Think lineup.
