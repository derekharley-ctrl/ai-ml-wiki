---
title: "GPT Family (OpenAI)"
type: model
tags: [gpt, openai, language-model, frontier-model, chat]
created: 2026-04-08
updated: 2026-04-12
sources: [brown-gpt3-2020, openai-gpt4-techreport-2023, openai-gpt4o-blog-2024, openai-gpt41-blog-2025, model-family-deltas-2026-04-12]
related: [[InstructGPT]], [[Scaling Laws]], [[RLHF]], [[OpenAI o-series (Reasoning Models)]], [[Mixture of Experts]], [[Fine-Tuning]]
status: current
---

## Summary

The GPT (Generative Pre-trained Transformer) family is OpenAI's primary line of chat and general-purpose language models. Beginning with GPT-3 (2020), which demonstrated that scale alone could produce emergent few-shot capabilities, the family advanced through InstructGPT/ChatGPT (2022), GPT-4 (2023), GPT-4o (2024), GPT-4.1 (2025), and GPT-5 / GPT-5.4 (2025-2026). OpenAI has maintained near-total architectural secrecy since GPT-4; confirmed model sizes and internal structure remain undisclosed. The family still parallels the separately branded [[OpenAI o-series (Reasoning Models)]] line, but the split is less clean than it was in 2024-2025 because GPT-5 itself is positioned as a unified system with routing between faster and deeper reasoning modes.

---

## Model Lineage

| Model | Release | Context | Key Innovation |
|---|---|---|---|
| GPT-3 | 2020-05 | 4K | Scale → emergent few-shot; 175B params |
| InstructGPT | 2022-01 | 4K | RLHF alignment; 1.3B beats 175B on instructions |
| ChatGPT (GPT-3.5) | 2022-11 | 4K | Consumer product; 100M users in 2 months |
| GPT-3.5 Turbo | 2023-03 | 16K | API efficiency; dramatically lower cost |
| GPT-4 | 2023-03 | 8K/32K | Multimodal; benchmark step-change |
| GPT-4 Turbo | 2023-11 | 128K | Extended context; updated knowledge cutoff |
| GPT-4o | 2024-05 | 128K | End-to-end multimodal; 2× speed, 50% cheaper |
| GPT-4o mini | 2024-07 | 128K | Efficient GPT-4-class; replaced GPT-3.5 Turbo |
| GPT-4.5 ("Orion") | 2025-02 | 128K | Larger dense model; broader world knowledge |
| GPT-4.1 | 2025-04 | 1M | 1M token context; SWE-bench coding leap |
| GPT-4.1 mini | 2025-04 | 1M | Efficient variant of GPT-4.1 |
| GPT-4.1 nano | 2025-04 | 1M | Smallest/fastest; on-device class |
| GPT-5 | 2025-08 | 1M+ | Unified routed system; converges chat and reasoning |
| GPT-5 pro | 2025-08 | 1M+ | Longer-thinking top tier for hardest work |
| GPT-5.4 | 2026-03 | 1,050,000 | Current flagship for professional work |
| GPT-5.4 mini | 2026-03 | 1,050,000 | Efficient GPT-5.4 tier |
| GPT-5.4 nano | 2026-03 | 1,050,000 | Lowest-latency GPT-5.4 tier |

---

## GPT-3 (May 2020)

**Architecture:** Standard decoder-only Transformer. 175B parameters, trained on ~300B tokens. OpenAI released a family of 8 sizes simultaneously (125M, 350M, 760M, 1.3B, 2.7B, 6.7B, 13B, 175B) to study scaling. Training data: Common Crawl (filtered, 410B tokens), WebText2 (19B), Books1+Books2 (67B), Wikipedia (3B).

**Key contribution — few-shot in-context learning:** GPT-3 demonstrated that a large pre-trained model, given only a few examples in the prompt (no gradient updates), could perform competitively on tasks it was never explicitly trained for. This "few-shot prompting" was qualitatively different from fine-tuning — the model adapted to instructions purely through pattern completion in the forward pass.

**Limitations:** Despite impressive few-shot capabilities, GPT-3 was not instruction-following in the modern sense. It would continue text rather than answer questions; it required careful prompt engineering; and it had no safety training. These limitations motivated [[InstructGPT]].

---

## ChatGPT / GPT-3.5 (November 2022)

GPT-3.5 refers to a family of models fine-tuned from GPT-3 via RLHF. The training pipeline — SFT on human demonstrations → reward model on human preference rankings → PPO fine-tuning — was first published as [[InstructGPT]] (Ouyang et al., 2022). ChatGPT applied this pipeline to create a conversational interface.

**Impact:** ChatGPT reached 1 million users in 5 days and 100 million monthly active users in two months — the fastest consumer product growth in history. It demonstrated to the public that language models could hold coherent multi-turn conversations, follow instructions, write code, and explain complex topics. GPT-3.5 Turbo (March 2023) reduced API costs dramatically and enabled a wave of application development.

**Technical note:** The alignment improvement was remarkable. As [[InstructGPT]] showed, RLHF-trained 1.3B parameter models outperformed unaligned 175B models on human preference evaluations — alignment multiplied effective capability.

---

## GPT-4 (March 2023)

**Architecture:** OpenAI has not disclosed GPT-4's parameter count, training data, or architecture. Credible speculation (attributed to George Hotz and Soumith Chintala) suggests a mixture-of-experts architecture with 8 experts of ~220B parameters each (~1.76T total, ~280B active per forward pass), trained on ~13T tokens. OpenAI has neither confirmed nor denied this.

**Capabilities:**
- Multimodal from launch (with GPT-4V for vision added later); accepts images and text, outputs text
- Major benchmark step-change over GPT-3.5:

| Benchmark | GPT-3.5 | GPT-4 |
|---|---|---|
| MMLU (5-shot) | 70.0% | 86.4% |
| Bar Exam | ~10th percentile | ~90th percentile |
| HumanEval (code) | 48.1% | 67.0% |
| GPQA (science) | ~30% | ~39% |
| GRE Verbal | 63rd percentile | 99th percentile |

**GPT-4 Turbo (November 2023):** Extended context from 8K/32K to 128K tokens. Updated training cutoff (April 2023). Improved instruction following. Lower API pricing. This became the practical workhorse model for 2023–2024.

---

## GPT-4o (May 2024)

**The "omni" model:** GPT-4o was trained end-to-end on text, audio, and image inputs — not a pipeline of separate models stitched together. Previous approaches (e.g., Whisper → GPT-4 → text-to-speech) processed each modality separately, losing information at boundaries and adding latency. Native multimodal training allows GPT-4o to perceive tone of voice, image details, and text simultaneously.

**Performance improvements:**
- Speed: ~110 tokens/second output, 320ms average latency (human conversation speed)
- Cost: 50% cheaper than GPT-4 Turbo
- Quality: Matched GPT-4 Turbo on text benchmarks while adding native audio/vision

**GPT-4o mini (July 2024):** A significantly smaller, faster, cheaper model matching GPT-3.5 Turbo quality while costing ~95% less. Replaced GPT-3.5 Turbo as the default efficient-tier API model. MMLU 82.0%; cost $0.15/$0.60 per million input/output tokens.

---

## GPT-4.5 "Orion" (February 2025)

A larger dense model than GPT-4o, emphasising broader world knowledge, improved emotional intelligence, and reduced hallucination. Described by OpenAI as having stronger "intuition" for nuanced topics. Not positioned primarily as a reasoning or coding model — that role belongs to the o-series. GPT-4.5 was relatively short-lived as a frontier product before GPT-4.1; OpenAI subsequently deprecated it from the API.

---

## GPT-4.1 (April 2025)

**Context window:** 1 million tokens — matching Gemini 1.5 Pro and extending well beyond the 128K norm. Enables analysis of entire large codebases, book-length documents, and multi-hour video transcripts in a single context.

**Coding:** SWE-bench Verified score of 54.6% — a major step up from GPT-4o's ~33%. This placed GPT-4.1 among the leading models for real-world software engineering tasks at its release.

**Three-model family:** GPT-4.1, GPT-4.1 mini, and GPT-4.1 nano — targeting frontier capability, efficiency, and on-device use respectively.

## GPT-5 and GPT-5.4 (August 2025 - March 2026)

### GPT-5

OpenAI introduced GPT-5 on **2025-08-07** as a unified system rather than a simple continuation of the GPT-4.x naming pattern. The key positioning change is routing: GPT-5 chooses between faster and deeper reasoning paths inside one product family, reducing the earlier separation between "chat model" and "reasoning model." `GPT-5 pro` launched alongside it as the highest-compute tier for especially difficult work.

This is strategically important because it changes how the GPT family should be framed. Earlier generations sat beside the o-series as a comparatively straightforward chat line; GPT-5 instead absorbs some of the reasoning-model story into the main flagship family.

### GPT-5.4

OpenAI introduced GPT-5.4 on **2026-03-05** as the current frontier GPT family state for professional work. The current product docs list:

- **Context window:** 1,050,000 tokens
- **Efficiency tiers:** GPT-5.4, GPT-5.4 mini, GPT-5.4 nano
- **Positioning:** the highest-capability OpenAI general model for professional workflows

The 1,050,000-token figure is notable because it preserves the ultra-long-context arc opened by GPT-4.1 while resetting the family baseline under the GPT-5.x naming scheme.

---

## Benchmark Comparison

| Model | MMLU | GPQA Diamond | HumanEval | SWE-bench Verified |
|---|---|---|---|---|
| GPT-3.5 Turbo | 70.0% | ~30% | 48.1% | <5% |
| GPT-4 (March 2023) | 86.4% | ~39% | 67.0% | ~4% |
| GPT-4 Turbo | 86.4% | ~41% | 82.0% | ~18% |
| GPT-4o | 88.7% | 53.6% | 90.2% | 33.2% |
| GPT-4o mini | 82.0% | 40.2% | 87.2% | — |
| GPT-4.1 | ~90% | ~55% | ~92% | 54.6% |
| GPT-5 / GPT-5.4 | — | — | — | — |

---

## Architecture Notes

**What is confirmed:**
- Decoder-only Transformer for all GPT models
- Pre-trained on next-token prediction, then fine-tuned via RLHF
- GPT-4o trained end-to-end on multiple modalities
- Rotary positional embeddings (RoPE) from GPT-4 onward (inferred from context length scaling)

**What is not confirmed:**
- Parameter count for GPT-4, GPT-4o, GPT-4.5, GPT-4.1, GPT-5, GPT-5.4
- Whether GPT-4 or successors use MoE (credibly rumoured but never confirmed)
- Training data composition and filtering for GPT-4+
- Number of training tokens

**MoE speculation:** If GPT-4 is an 8-expert MoE at ~220B each, this would make it ~1.76T total parameters with ~280B active — consistent with the observed capability jump over GPT-3 (175B dense) and the inference cost profile.

---

## Connections

- [[InstructGPT]] — The RLHF paper that established the alignment method used in ChatGPT and all successors
- [[OpenAI o-series (Reasoning Models)]] — The parallel reasoning model line (o1, o3, o4); extends the GPT base models with extended chain-of-thought training
- [[Scaling Laws]] — Power-law relationships that predicted GPT-4's capability level from GPT-3 trends
- [[RLHF]] — The training technique that transforms base GPT models into instruction-following assistants
- [[Mixture of Experts]] — The likely architecture for GPT-4+; relevant to understanding capability and cost
- [[Fine-Tuning]] — GPT-3 fine-tuning (InstructGPT) established the modern alignment pipeline
- [[SWE-bench]] — The benchmark on which GPT-4.1's 54.6% result marked a step change for coding agents

## Open Questions

- What is GPT-4's actual architecture? OpenAI has maintained unprecedented secrecy; MoE is widely believed but unconfirmed.
- Does GPT-5 use a materially new architecture, or mainly a new routing/product-layer abstraction over the same broad foundation?
- What training data does GPT-4+ use? The Common Crawl + books + Wikipedia recipe from GPT-3 is almost certainly outdated; newer data sources unknown.
- How does GPT-4.1's 1M context window work at inference — is full attention computed, or is there approximation?
- What is the architectural relationship between GPT-4.1 and the o4-mini reasoning model released around the same time?
- Has OpenAI shifted to Chinchilla-optimal training ratios, or continued to over-train smaller models as with GPT-4o?

## Sources

- `brown-gpt3-2020` — Brown et al. (2020). Language Models are Few-Shot Learners. arXiv:2005.14165.
- `openai-gpt4-techreport-2023` — OpenAI (2023). GPT-4 Technical Report. arXiv:2303.08774.
- `openai-gpt4o-blog-2024` — OpenAI (2024). Hello, GPT-4o. https://openai.com/index/hello-gpt-4o/
- `openai-gpt41-blog-2025` — OpenAI (2025). GPT-4.1 release announcement. https://openai.com/index/gpt-4-1/
- `model-family-deltas-2026-04-12` — Update memo capturing GPT-5 (2025-08-07) and GPT-5.4 (2026-03-05) as the current GPT family state.
