# Wiki Log

Append-only. Newest entries at top.
Parse with: `grep "^## \[" wiki/log.md | head -10`

---

## [2026-04-07] ingest | Source maps — Scaling Laws, RLHF/Alignment, Flash Attention, LoRA/QLoRA, Llama Family

**Type:** ingest
**Sources fetched:**
- `kaplan-scaling-laws-2020` — arXiv:2001.08361 (abstract + Raschka summary)
- `hoffmann-chinchilla-2022` — arXiv:2203.15556 (abstract)
- `gwern-scaling-hypothesis` — gwern.net/scaling-hypothesis
- `ouyang-instructgpt-2022` — arXiv:2203.02155 (abstract)
- `huggingface-rlhf-blog` — huggingface.co/blog/rlhf (full)
- `bai-constitutional-ai-2022` — arXiv:2212.08073 (abstract)
- `dao-flashattention-2022` — arXiv:2205.14135 (abstract)
- `dao-flashattention2-2023` — arXiv:2307.08691 (abstract)
- `hu-lora-2021` — arXiv:2106.09685 (abstract)
- `dettmers-qlora-2023` — arXiv:2305.14314 (abstract)
- `touvron-llama2-2023` — arXiv:2307.09288 (abstract + HF model card)
- `meta-llama3-blog-2024` — ai.meta.com/blog/meta-llama-3/
- `meta-llama31-blog-2024` — ai.meta.com/blog/meta-llama-3-1/
**Pages created:** [[Scaling Laws]] (upgraded to current), [[kaplan-scaling-laws-2020]], [[hoffmann-chinchilla-2022]], [[RLHF]], [[Constitutional AI]], [[ouyang-instructgpt-2022]], [[Flash Attention]], [[LoRA]], [[QLoRA]], [[Llama Family]], [[Alignment]], [[Anthropic]]
**Notes:** Wiki grew from 22 to 34 pages. Key findings: (1) Chinchilla rule — 20 tokens/param compute-optimal; pre-2022 models all severely undertrained. (2) Gwern's framing: "the last bits are deepest" — final loss reduction requires genuine reasoning, not pattern matching. (3) InstructGPT showed 1.3B aligned model beats 175B base — alignment matters more than scale for real-world use. (4) FlashAttention's key insight: bottleneck is memory bandwidth (HBM↔SRAM), not FLOPs — optimising the wrong thing is why previous attention was slow. (5) Llama 3.1 405B is deliberately dense (not MoE) — Meta chose stability over efficiency. (6) Llama 3's over-training beyond Chinchilla-optimal is intentional: optimises for inference cost not training cost.

---

## [2026-04-07] lint | Full wiki health check

**Type:** lint
**Pages touched:** [[GPT-OSS 120B]], [[Switch Transformer]], [[Mixtral 8x7B]], [[DeepSeek-V3]], [[Scaling Laws]], [[vaswani-attention-2017]], [[Sparse Activation]] (new), [[Noam Shazeer]] (new), [[SWE-bench]] (new), [[Mistral AI]] (new), [[GPT-OSS 20B]] (new), [[index]]
**Issues found and fixed:**
- Removed unsourced DeepSeek-V3 expert count (~64/~8) from GPT-OSS comparison table; replaced with "unknown†"
- Cleared incorrect `vaswani-attention-2017` source attribution from [[Scaling Laws]] frontmatter
- Expanded three stubs to `draft` status using already-fetched source content: [[Switch Transformer]], [[Mixtral 8x7B]], [[DeepSeek-V3]]
- Created 5 new stub pages for broken wikilinks: [[Sparse Activation]], [[Noam Shazeer]], [[SWE-bench]], [[Mistral AI]], [[GPT-OSS 20B]]
- Added [[Noam Shazeer]] wikilink to vaswani paper authors (he invented both the Transformer and sparsely-gated MoE)
- Added [[Mixture of Experts]] cross-reference to [[Scaling Laws]] open questions
**Remaining gaps (need new sources):** Scaling laws (Kaplan 2020, Chinchilla 2022), RLHF/alignment, historical timeline, benchmarks (MMLU, HumanEval), Flash Attention, LoRA/QLoRA, Llama family, BERT/encoder models. See overview.md for full list.

---

## [2026-04-07] ingest | AI Model Sources List — remaining sources (Unsloth, DeepLearning.AI, textbooks)

**Type:** ingest
**Source:** `ai-model-sources-list` (continued)
**Pages touched:** [[GPT-OSS 120B]], [[DeepLearning.AI]], [[kamath-llms-deep-dive-2024]], [[amidi-transformers-study-guide]], [[index]]
**Fetched sources:**
- `unsloth-gpt-oss-2025` — Unsloth GPT-OSS run and fine-tune guide
- `deeplearningai-resources-2025` — deeplearning.ai/resources/
- `kamath-llms-deep-dive-2024` — github.com/springer-llms-deep-dive
- `amidi-transformers-study-guide` — leanpub.com/transformers-large-language-models
- Note: ibm.com/think/topics/mixture-of-experts returned 403.
**Notes:** Critical architecture detail added to [[GPT-OSS 120B]]: **128 experts, 4 active per token** — confirmed by Unsloth guide. This resolves the "what is the expert count?" open question. Also confirmed: 2-bit quantization reportedly has "minimal accuracy loss" per Unsloth (flagged as unverified claim needing independent eval). Added hardware/VRAM requirements table and fine-tuning guidance. Created reference pages for DeepLearning.AI resources and two textbooks as future ingest targets.

---

## [2026-04-07] ingest | AI Model Sources List (MoE + GPT-OSS)

**Type:** ingest
**Source:** `ai-model-sources-list` (raw/articles/ai-model-sources-list.md)
**Pages touched:** [[Mixture of Experts]], [[Expert Routing]], [[GPT-OSS 120B]], [[Mixtral 8x7B]], [[Switch Transformer]], [[DeepSeek-V3]], [[cai-moe-survey-2024]], [[overview]], [[index]]
**Fetched sources:**
- `grootendorst-moe-visual-2024` — Visual Guide to MoE (Maarten Grootendorst newsletter)
- `huggingface-moe-blog-2024` — HuggingFace MoE Blog
- `wolfe-moe-llms-2024` — MoE LLMs deep dive (Cameron Wolfe / Substack)
- `cai-moe-survey-2024` — arXiv:2407.06204 (Cai et al.)
- `openai-gpt-oss-hf-2025` — HuggingFace model card (openai/gpt-oss-120b)
- Note: openai.com/index/introducing-gpt-oss returned 403; HF model card used instead.
**Notes:** Two threads covered: MoE architecture (deep, current) + GPT-OSS 120B (draft, missing architecture internals). Key non-obvious finding: expert specialization is **token-syntactic, not semantic** — same surface-form tokens route consistently regardless of topic context. GPT-OSS 120B has an unusually aggressive sparsity ratio (~23:1) enabled by MXFP4 quantization. Stub pages created for Mixtral 8x7B, DeepSeek-V3, Switch Transformer. Sources not yet fetched: IBM MoE explainer, MoE YouTube videos, Unsloth GPT-OSS guide, DeepLearning.AI resources, LLMs Deep Dive GitHub, Transformers Study Guide.

---

## [2026-04-07] ingest | Vaswani et al. — "Attention Is All You Need" (2017)

**Type:** ingest
**Source:** vaswani-attention-2017
**Pages touched:** [[vaswani-attention-2017]], [[Attention Mechanism]], [[Transformer Architecture]], [[Multi-Head Attention]], [[Positional Encoding]], [[Ashish Vaswani]], [[Google Brain]], [[Scaling Laws]]
**Notes:** First ingest. Established foundational pages for the Transformer era. Paper introduced self-attention as the primary sequence modeling primitive, replacing RNNs and CNNs. Created stubs for concepts that will deepen as more sources arrive.

---

## [2026-04-07] setup | Wiki initialized

**Type:** setup
**Source:** —
**Pages touched:** [[index.md]], [[log.md]], [[overview.md]], CLAUDE.md
**Notes:** Wiki created from scratch. CLAUDE.md schema defined. Directory structure laid out. First ingest (Vaswani 2017) used as example to populate initial concept and entity pages.
