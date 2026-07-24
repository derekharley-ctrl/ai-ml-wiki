# Wiki Log

Append-only. Newest entries at top.
Parse with: `grep "^## \[" wiki/log.md | head -10`

---

## [2026-07-24] query | Agent pipeline design: the Code–SLM–LLM hierarchy

**Type:** query
**Pages created:** [[Agent Pipeline Design: The Code–SLM–LLM Hierarchy]] (outputs, current)
**Pages updated:** [[index]] (116→117 pages)
**Notes:** Query: are there steps in agentic pipelines that need neither an LLM nor an SLM — just code? Answer: yes, the majority. A three-tier hierarchy emerged: code (deterministic, free, no model) → SLM (variable-but-structured) → LLM (judgment only). Applied to both the coding agent and Morning Engine examples produced in the same session. Morning Engine revised breakdown: 2 LLM, 1 SLM, 12 CODE (80% pure code). Coding agent: 3 LLM, 4 SLM, 2 CODE. Key insight: in a well-designed operations pipeline, models only touch steps where human language must be understood or synthesised — everything else is I/O that code handles deterministically.

---

## [2026-07-24] ingest | belcak-slm-agents-2025 — NVIDIA Research on SLMs for agentic AI

**Type:** ingest
**Source:** belcak-slm-agents-2025 (arXiv:2506.02153v2, Belcak et al., NVIDIA Research, 2025)
**Pages created:** [[belcak-slm-agents-2025]] (papers), [[Small Language Models]] (concept, draft), [[Tool Use / Function Calling]] (technique, draft)
**Pages updated:** [[AI Agents]] (draft→current; added SLMs and Heterogeneous Systems section, updated Connections and Open Questions), [[Distillation]] (added SLM section and Connections entry), [[Inference]] (added SLM Inference Advantages section and Connections entry), [[Fine-Tuning]] (added SLM and Tool Use entries to Connections), [[index]] (113→116 pages, 37→38 sources)
**Notes:** Paper's core argument — that SLMs are inherently more suitable than LLMs for most agentic invocations, not merely cheaper — directly challenges the LLM-first framing in [[AI Agents]] (previously based only on Raschka 2026). Key new concepts: heterogeneous model systems (route invocations to smallest capable model; deployment-level analogue of MoE), LLM-to-SLM conversion algorithm, and tool use at SLM scale. Human confirmed NVIDIA's hardware interests don't constitute a bias (they profit equally from LLM and SLM deployments). Discussion note: the SLM case is strongest for specialized, repetitive invocations; genuine complex planning still favours LLMs.

---

## [2026-06-25] ingest | nanochat (Karpathy) — full-stack LLM training codebase

**Type:** ingest
**Source:** karpathy-nanochat-2025
**Pages created:** [[nanochat]] (papers), [[Andrej Karpathy]] (people, stub), [[nanoGPT]] (concept, stub), [[Muon Optimizer]] (technique, stub)
**Pages updated:** [[Pre-Training]], [[Tokenization]], [[Fine-Tuning]], [[Scaling Laws]] (added nanochat to Connections; Scaling Laws gained a Connections section), [[index]] (109→113 pages, 36→37 sources)
**Notes:** Human wants to understand and build from karpathy/nanochat. Wiki held zero coverage of nanochat, nanoGPT, Karpathy, or Muon — but strong adjacent coverage (transformer, tokenization, pre-training, fine-tuning, scaling laws, inference/KV cache, HumanEval, MMLU). Source captured from the GitHub README (file structure, speedrun leaderboard, precision model, philosophy). nanochat page mapped its 7 pipeline stages onto existing concept pages. Open items flagged for source-level verification: exact Muon variant + parameter-group split in optim.py, and the precise reward definition in chat_rl.py. nanochat/Muon post-date the wiki's primary knowledge cutoff; leaderboard figures noted as of capture date.

---

## [2026-06-02] query | Core ML lifecycle concepts — 6 new pages + Fine-Tuning updated

**Type:** query
**Source:** session-crash-course-2026-06-02 (conversational; no raw file)
**Pages created:** [[Pre-Training]], [[Inference]], [[Quantization]], [[Distillation]], [[Context Window]], [[Tokenization]]
**Pages updated:** [[Fine-Tuning]] (added Compute & Memory Requirements section)
**Notes:** Human asked for a crash course on training, fine-tuning, inference, quantization, distillation, embeddings, context window, tokenization. Six new concept pages created covering all terms not previously in the wiki, each with compute & memory requirements integrated. Fine-Tuning page updated with a full compute/memory section (full fine-tuning, SFT, PEFT/LoRA, QLoRA, RLHF with GPU requirement tables). CUDA check: zero references anywhere in wiki or raw materials — gap flagged to human. Index updated to 109 pages.

---

## [2026-04-12] query | Primer learning path updated to reflect wiki growth

**Type:** query
**Pages touched:** [[Primer: Learning Path for Complete Beginners]], [[Primer: Stage 2 — The Transformer Core]], [[Primer: Stage 3 — Scale and Training]], [[Primer: Stage 4 — Alignment]], [[Primer: Stage 5 — Modern Capabilities]]
**Notes:** Primer was written 2026-04-07 and hadn't been updated since. Added: Emergent Abilities section to Stage 3 (new section + checklist item); RLAIF paragraph to Stage 4 Constitutional AI section + Connections + checklist; BERT note to Stage 2 "What You Can Now Read"; Hybrid Architectures to Stage 5 Connections. Master learning path sidebar expanded: Andrew Ng and Google DeepMind added to People/Orgs; Benchmarks Overview added; model families sidebar replaced with full 10-family list.

---

## [2026-04-12] lint | Remaining gaps fixed — 4 new pages, Deep Learning Revolution upgraded

**Type:** lint
**Pages created:** [[Google DeepMind]], [[Emergent Abilities]], [[BERT]]
**Pages upgraded:** [[Deep Learning Revolution]] (stub → draft)
**Pages updated:** [[index]] (103 pages)
**Issues fixed:**
- Created [[Google DeepMind]] org page (`draft`) — covers formation from Google Brain + DeepMind merger (April 2023), Demis Hassabis as CEO, the full contribution lineage from both predecessors (AlphaGo, AlphaFold, Chinchilla from DeepMind; Transformer, Word2Vec, TensorFlow, BERT from Google Brain), Gemini/Gemma family attribution, and Neel Nanda's interpretability team. Fixes the `[[Google DeepMind]]` broken wikilink in `google-brain.md` and resolves the organizational gap in model-family attribution.
- Created [[Emergent Abilities]] concept page (`draft`) — covers the Wei et al. (2022) definition, the measurement-artifact critique (Schaeffer et al. 2023), mechanistic counterevidence from grokking and induction heads, the reconciliation (capability gradient smooth; task expression threshold-gated), and the safety relevance. Fixes broken `[[Emergent Abilities]]` wikilink in `scaling-laws.md`.
- Created [[BERT]] concept page (`draft`) — covers bidirectionality vs. causal, MLM + NSP objectives, BERT-Base/Large specs, key variants (RoBERTa, DistilBERT, ALBERT, DeBERTa, Sentence-BERT), encoder vs. decoder comparison table, and role in the pre-train → fine-tune paradigm. Closes the long-standing BERT/encoder models gap.
- Upgraded [[Deep Learning Revolution]] stub → `draft` — added full chronological narrative: AlexNet (2012) with 4 key innovations, Word2Vec (2013) and distributed representations, Bahdanau attention (2014), GANs (2014), ResNets (2015) with skip-connection explanation, AlphaGo (2016), and Transformer (2017). Added "Why This Era Matters" synthesis section settling the three foundational questions of the 1960s–2000s debate.
**Remaining gaps:** None that can be addressed without new primary sources. All broken wikilinks resolved or have documented stubs.

---

## [2026-04-12] lint | Health check — 3 new pages, 1 stub updated

**Type:** lint
**Pages created:** [[Benchmarks Overview]], [[Andrew Ng]], [[RLAIF]]
**Pages updated:** [[Mistral AI]] (cross-ref to [[Mistral Family]] added), [[index]] (99 pages)
**Issues found and fixed:**
- Created [[Benchmarks Overview]] — 9 broken wikilinks resolved; this hub was flagged in the previous two lints and is now a full `current`-status page covering benchmark taxonomy, failure modes, statistical rigor, and the full landscape (MMLU, GPQA, BIG-Bench, HumanEval, SWE-bench, AIME, ARC-AGI, IFEval, AlpacaEval).
- Created [[RLAIF]] concept page — 2 broken refs in [[Constitutional AI]] and [[Alignment]] resolved; draft-status page covering how RLAIF fits in the alignment pipeline, the scalable oversight problem, and relationship to RLHF/DPO/CAI.
- Created [[Andrew Ng]] people stub — 1 broken ref from [[DeepLearning.AI]] resolved; stub covering Google Brain co-founding, Coursera, DeepLearning.AI, Baidu.
- Updated [[Mistral AI]] org stub: added cross-reference to [[Mistral Family]] model page (created 2026-04-12); added Mistral Large/Medium/Small/Magistral to key models list; updated sources frontmatter.
**Remaining gaps (for future sessions):**
- [[Google DeepMind]] org page — Google Brain merged into it (2023); Gemini/Gemma/Neel Nanda are all under this org; only 1 direct wikilink currently but the org is referenced by name in several pages.
- [[Emergent Abilities]] concept stub — mentioned in scaling laws context; 1 broken ref.
- [[Deep Learning Revolution]] stub — upgrade to draft when primary sources (Krizhevsky 2012 AlexNet, Mikolov 2013 Word2Vec, He 2015 ResNets) are ingested.
- BERT/encoder models — flagged in previous lints; still no page.

---

## [2026-04-12] ingest | Model family deltas — GPT-5.4, Gemini 3, Llama 4, DeepSeek/Qwen/Gemma/Mistral/Grok

**Type:** ingest
**Source:** model-family-deltas-2026-04-12
**Pages created:** [[model-family-deltas-2026-04-12]], [[DeepSeek Family]], [[Qwen Family]], [[Gemma Family]], [[Mistral Family]], [[Grok Family]]
**Pages updated:** [[GPT Family (OpenAI)]], [[OpenAI o-series (Reasoning Models)]], [[Claude Family (Anthropic)]], [[Gemini Family (Google DeepMind)]], [[Llama Family]], [[overview]], [[index]]
**Notes:** Batch-ingested the 2026-04-12 raw delta memo and used it as a model-family catch-up pass rather than a primary technical-source sweep. Major corrections: GPT family now extends to GPT-5 / GPT-5.4 (1,050,000-token context); o-series now includes o3-pro and a stronger convergence framing with GPT-5; Claude public-family snapshot updated to Haiku 4.5 / Sonnet 4.6 / Opus 4.6 with 1M beta context on top tiers; Gemini family extended to Gemini 3 / 3.1 and adds Deep Think as an explicit reasoning branch; Llama family corrected from "dense by design" to multimodal MoE with Llama 4. New family pages created where the wiki previously had structural gaps: DeepSeek, Qwen, Gemma, Mistral, and Grok. Existing raw source `sanderson-linear-algebra-2016` was recognized as already ingested and left untouched.

---

## [2026-04-08] ingest | Frontier model pages: GPT Family, Gemini Family, OpenAI o-series

**Type:** ingest
**Sources:** brown-gpt3-2020, openai-gpt4-techreport-2023, openai-gpt4o-blog-2024, openai-gpt41-blog-2025, openai-o1-system-card-2024, arc-prize-o3-2024, google-gemini1-techreport-2023, google-gemini15-techreport-2024, google-gemini25-techreport-2025
**Pages created:** [[GPT Family (OpenAI)]], [[Gemini Family (Google DeepMind)]], [[OpenAI o-series (Reasoning Models)]]
**Pages updated:** [[index]] (90 pages, 35 sources)
**Notes:** Three frontier model family pages added. GPT Family covers GPT-3 (175B, few-shot ICL) through GPT-4.1 (1M context, SWE-bench 54.6%); documents OpenAI's architectural secrecy post-GPT-4 and the MoE speculation (8×220B = 1.76T). Gemini Family covers the Ultra/Pro/Flash/Nano tier structure, the Gemini 1.0 MMLU benchmark controversy (CoT@32 vs. GPT-4's 5-shot — non-comparable), Gemini 1.5 Pro's confirmed sparse MoE + 1M token context (100% recall to 530K tokens), and Gemini 2.5's integrated thinking mode (GPQA Diamond 84.0%, AIME 2025 86.7%). OpenAI o-series covers o1 through o4-mini: deliberative alignment, hidden CoT, the ARC-AGI breakthrough (o3 at 87.5% ending four-year stagnation), Apollo Research's 37% alignment-faking finding for o1, and o4-mini's novel tool-use-in-thinking capability.

---

## [2026-04-08] ingest | Claude Family page created; Mythos Preview + Project Glasswing incorporated

**Type:** ingest
**Source:** anthropic-mythos-glasswing-2026
**Pages created:** [[Claude Family (Anthropic)]]
**Pages updated:** [[index]] (87 pages, 31 sources)
**Notes:** Created the full Claude family model page covering all generations from Claude 1 (2023) through Claude Mythos Preview (April 2026). The page documents: the Haiku/Sonnet/Opus tier structure (introduced with Claude 3); the Constitutional AI + RLHF alignment pipeline across all generations; Claude 3 Opus's launch benchmarks vs. GPT-4 and Gemini Ultra; the 3.5 Sonnet computer use capability and SWE-bench trajectory; Claude 3.7 Sonnet's hybrid extended thinking; and the Claude 4 lineage. The Mythos Preview section is the most recent and most significant addition: Anthropic's most capable model to date, described as a "step change" above Claude 4, with benchmark gains of +13–24 pp over Opus 4.6 across SWE-bench Pro (77.8%), SWE-bench Verified (93.9%), Terminal-Bench 2.0 (82.0%), and CyberGym (83.1%). Security capabilities are emergent from coding/reasoning, not explicit training. Full-chain autonomous exploit capability (find + develop exploits with minimal human guidance) is the primary reason for restricted-only access via Project Glasswing. Glasswing founding partners (AWS, Apple, Broadcom, Cisco, CrowdStrike, Google, JPMorganChase, Linux Foundation, Microsoft, NVIDIA, Palo Alto Networks) plus ~40+ vetted security orgs. Financial commitments: $100M usage credits, $2.5M to Alpha-Omega/OpenSSF, $1.5M to Apache Software Foundation.

---

## [2026-04-07] ingest + output | 3B1B Linear Algebra ingested; learning path hub and math foundations concept page created

**Type:** ingest + output
**Source:** sanderson-linear-algebra-2016
**Pages created:** [[Linear Algebra Foundations]], [[sanderson-linear-algebra-2016]], [[Primer: Learning Path for Complete Beginners]]
**Pages updated:** [[index]] (86 pages, 30 sources)
**Notes:** Ingested 3Blue1Brown's "Essence of Linear Algebra" (16-video free series) as the primary math prerequisite for this wiki. Chose linear algebra over calculus because it directly underpins transformer operations at inference time (vectors = embeddings, dot products = attention scores, matrices = projections). Created a concept page mapping each chapter to specific transformer operations (Ch 9 dot products → attention score formula; Ch 3 linear transformations → Q/K/V projections; Ch 8 nonsquare matrices → d_model→d_head projection; Ch 13 change of basis → attention subspace interpretation). Also created a learning path hub page ([[Primer: Learning Path for Complete Beginners]]) as the master index for the full beginner track, with stage descriptions, time estimates, external resources table, and a note on pacing.

---

## [2026-04-07] output | Beginner primers — Stage 4 (Alignment), Stage 5 (Modern Capabilities), Stage 6 (Interpretability)

**Type:** output
**Pages created:** [[Primer: Stage 4 — Alignment]], [[Primer: Stage 5 — Modern Capabilities]], [[Primer: Stage 6 — Looking Inside the Black Box]]
**Pages updated:** [[index]]
**Notes:** Three beginner primer pages written for a complete novice who has completed Stages 0–3 of the learning path. Stage 4 covers the alignment problem, SFT, reward models, RLHF (with the dog-training analogy), InstructGPT's 1.3B-beats-175B result, Constitutional AI, and DPO. Stage 5 covers the cost of dense models, Mixture of Experts (with the hospital-specialist analogy), RAG (with the library-access analogy), reasoning models and emergent CoT from RL reward, AI agents, and the "context quality = model quality" principle. Stage 6 covers the black box problem, the circuits hypothesis, induction heads as in-context learning mechanism, superposition (with the warehouse analogy), the safety motivation for interpretability, and an honest note about the mathematical depth of the technical pages. All three pages include a "Before moving on" checklist. Wiki grows from 80 to 83 pages.

---

## [2026-04-07] output | Beginner primers — Stage 2 (Transformer Core) and Stage 3 (Scale and Training)

**Type:** output
**Pages created:** [[Primer: Stage 2 — The Transformer Core]], [[Primer: Stage 3 — Scale and Training]]
**Pages updated:** [[index]] (page count 78 → 80, two entries added to Outputs section)
**Notes:** Two full beginner primer pages written for a complete novice adult learner. Both use plain English, analogies, and gentle formula introductions with every symbol explained. Stage 2 covers: the prediction task, RNN limitations, the attention mechanism, the library analogy for Q/K/V, the attention score formula, multi-head attention, the feed-forward layer, residual connections, positional encoding, and layer stacking — with a 10-item comprehension checklist. Stage 3 covers: pre-training as next-token prediction, Kaplan (2020) scaling laws, the Chinchilla result (20 tokens/param), embeddings as geometric meaning, fine-tuning, LoRA (10,000× parameter reduction), QLoRA (NF4 quantisation, 65B on a single GPU), and the Llama family as a concrete reference — with a 10-item checklist.

---

## [2026-04-07] output | Beginner primer pages: Stage 0 (Math) and Stage 1 (History)

**Type:** output
**Pages created:** [[Primer: Stage 0 — Math Foundations]], [[Primer: Stage 1 — History and Context]]
**Pages updated:** [[index]] (page count 76 → 78, Outputs section populated)
**Notes:** Two long-form beginner primer pages written at novice level (plain English, analogies, no unexplained jargon). Stage 0 covers linear algebra — vectors, matrices, dot products — with the 3Blue1Brown viewing guide and rationale for choosing linear algebra over calculus as the first math track. Stage 1 covers the full AI history narrative from 1950s symbolic AI through both AI winters to AlexNet (2012) and the Transformer (2017), framing it as story rather than lecture. Both pages end with "Before moving on" checklists. These are the entry point for a reader with zero AI/ML background.

---

## [2026-04-07] lint | Full wiki health check and gap-filling (69 → 76 pages)

**Type:** lint
**Pages created:** [[Fine-Tuning]], [[Proximal Policy Optimization (PPO)]], [[Reward Model]], [[Embeddings]], [[InstructGPT]], [[Reasoning Models]], [[deepseek-r1-2025]]
**Pages upgraded (stub → draft/current):** [[Ashish Vaswani]], [[Noam Shazeer]], [[Neel Nanda]], [[AI Winters]], [[SWE-bench]], [[Sparse Activation]], [[Hybrid Architectures]]
**Pages updated:** [[index]], [[kamath-llms-deep-dive-2024]] (RAG wikilink fix)
**Issues found and fixed:**
- Created 5 missing pages with multiple broken wikilinks: Fine-Tuning (11 refs), PPO (3+ refs), Reward Model (3 refs), Embeddings (3 refs), InstructGPT (5 refs)
- Created [[Reasoning Models]] concept page + [[deepseek-r1-2025]] paper page from arXiv:2501.12948 + o1 system card
- Upgraded [[Hybrid Architectures]] stub to draft using Mamba-1 (arXiv:2312.00752), Mamba-2/SSD (arXiv:2405.21060), Jamba (arXiv:2403.19887), and Zamba (arXiv:2405.16712). Key correction: Qwen3 and Kimi K2 are pure Transformer MoE models — NOT hybrid SSM architectures, contrary to the earlier stub's assumption
- Upgraded all three people stubs to current: Vaswani (co-founded Essential AI), Shazeer (MQA + SwiGLU + Character.AI → Google), Nanda (TransformerLens + grokking + Google DeepMind)
- Expanded [[AI Winters]] stub to full draft: ALPAC 1966, Minsky-Papert 1969, Lighthill 1973, expert systems bust 1987, DARPA SCI, deep learning triumvirate
- Expanded [[SWE-bench]] stub to draft: methodology, Verified subset, scaffolding sensitivity, 2025 performance landscape
- Expanded [[Sparse Activation]] stub to current: all forms (MoE, sparse attention, ReLU sparsity), load balancing techniques, historical development
- Fixed [[RAG]] → [[Retrieval-Augmented Generation]] in kamath-llms-deep-dive-2024.md (1 occurrence)
- Verified all benchmark pages already link to [[Statistical Evaluation]]; LoRA/QLoRA already link to [[Fine-Tuning]]
**Notes:** Source sweep at session start showed no new posts since 2026-04-07 on any ongoing sources. Wiki grew from 69 to 76 pages. Remaining critical gaps: Google Brain stub, Mistral AI stub, GPT-OSS 20B stub, Google Brain. The "Benchmarks Overview" broken wikilink (11 refs) is a structural gap — no hub page exists for benchmark methodology; Statistical Evaluation partially fills this role but is not a hub. Consider creating a [[Benchmarks Overview]] page in a future session.

---

## [2026-04-07] ingest | Reasoning Models — DeepSeek-R1 (arXiv:2501.12948) + OpenAI o1

**Type:** ingest
**Sources fetched:**
- `deepseek-r1-2025` — arXiv:2501.12948, Nature vol. 645 (2025). DeepSeek-AI. Full paper including GRPO algorithm, four-stage training pipeline, all benchmark tables, distilled model results, and "aha moment" documentation.
- `openai-o1-2024` — OpenAI blog "Learning to Reason with LLMs" (Sept 2024). o1's training approach, benchmark results, dual scaling (train-time + test-time compute). Note: technical details intentionally limited by OpenAI; architecture and RL algorithm undisclosed.
**Pages created:** [[Reasoning Models]], [[deepseek-r1-2025]]
**Pages updated:** [[index]]
**Notes:** Wiki grows from 69 to 71 pages. Key findings: (1) DeepSeek-R1-Zero demonstrates that reasoning (self-reflection, backtracking, strategy revision) emerges from pure outcome-reward RL with no supervised CoT data — the "aha moment" is not trained in, it is discovered. (2) DeepSeek-R1 matches or exceeds o1-1217 on AIME 2024 (79.8% vs. 79.2%), MATH-500 (97.3% vs. 96.4%), LiveCodeBench (65.9% vs. 63.4%); trails on GPQA Diamond (71.5% vs. 75.7%) and SimpleQA (30.1% vs. 47.0%). (3) Distillation is remarkably efficient: R1-Distill-Qwen-7B (7B params) outperforms QwQ-32B-Preview (32B params) on AIME. (4) GRPO eliminates the critic model from PPO, reducing compute overhead while producing competitive results. (5) The full open release of weights and training recipe makes this the first reproducible frontier reasoning model — a significant democratization event. (6) OpenAI's o1 hides the CoT; DeepSeek-R1 exposes `<think>` blocks — an alignment-relevant design difference.

---

## [2026-04-07] upgrade | Hybrid Architectures — stub → draft

**Type:** fetch + upgrade
**Sources fetched:**
- `gu-mamba-2023` — arXiv:2312.00752. Mamba-1: Linear-Time Sequence Modeling with Selective State Spaces. Gu & Dao (2023).
- `dao-mamba2-ssd-2024` — arXiv:2405.21060. Transformers are SSMs: Structured State Space Duality. Dao & Gu (2024).
- `lieber-jamba-2024` — arXiv:2403.19887. Jamba: A Hybrid Transformer-Mamba Language Model. AI21 Labs (2024).
- `glorioso-zamba-2024` — arXiv:2405.16712. Zamba: A Compact 7B SSM Hybrid Model. Zyphra (2024).
- `qwen-qwen3-blog-2025` — qwenlm.github.io/blog/qwen3. Qwen3: Think Deeper, Act Faster. Qwen Team (April 2025).
- `kimi-k2-2025` — arXiv:2507.20534. Kimi K2: Open Agentic Intelligence. Kimi Team (2025).
**Pages updated:** [[Hybrid Architectures]], [[index]]
**Notes:** Upgraded stub to `status: draft`. Key corrections and additions: (1) The stub incorrectly listed Qwen3 and Kimi K2 as hybrid SSM/attention models — both are pure Transformer MoE architectures. Added explicit terminology note clarifying this. Qwen3 uses GQA in standard Transformer blocks; Kimi K2 (1T params, 32B active, 128K context) uses MLA with the MuonClip optimizer, not SSM layers. (2) Added full detail sections on Jamba (256K context, 3× lower KV cache vs pure Transformer, Mamba+Attention+MoE interleaving), Zamba (7B, single shared attention module — a distinctive minimalist approach), and Mamba-2/SSD (theoretical unification showing SSMs and linear attention are related through semiseparable matrices). (3) Added comparison table across 6 models. (4) Expanded open questions to 6 specific unresolved problems.

---

## [2026-04-07] ingest | HumanEval and Codex — Chen et al. (2021) + extensions

**Type:** ingest
**Sources fetched:**
- `chen-codex-2021` — arXiv:2107.03374, NeurIPS 2021. Codex: GPT-3 fine-tuned on GitHub Python; introduced HumanEval benchmark and unbiased pass@k estimator.
- `liu-evalplus-2023` — arXiv:2305.01210, NeurIPS 2023. EvalPlus / HumanEval+; 80× more tests; revealed 19–29% score inflation and 18 defects in original benchmark.
- `zheng-humaneval-x-2023` — arXiv:2303.17568, KDD 2023. HumanEval-X; 164 problems × 5 languages (Python, C++, Java, JS, Go).
**Pages created:** [[HumanEval]], [[Codex]], [[chen-codex-2021]]
**Pages updated:** [[index]]
**Notes:** Wiki grows from 66 to 69 pages. Key findings: (1) GPT-3 175B scores 0% on HumanEval — general language modeling does not transfer to code; Codex-12B (fine-tuned) scores 28.8% pass@1. (2) Fine-tuning is ~20× more parameter-efficient than scale for code tasks (GPT-J 6B ≈ Codex-300M). (3) EvalPlus exposes a 7–9 pp inflation in all published HumanEval scores; 11% of original benchmark problems contain defects. (4) Original HumanEval is saturated at frontier scale (~96% for o1); HumanEval+ (~89%) has more headroom. (5) The alignment gap — syntactically correct but semantically wrong completions — grows with model size; an underappreciated failure mode.

---

## [2026-04-07] fetch | Mechanistic Interpretability — four foundational sources

**Type:** fetch (content retrieved for wiki writing)
**Sources fetched:**
- `olah-zoom-in-2020` — Distill, Mar 2020. "Zoom In: An Introduction to Circuits." Founding document; three claims; curve detectors, dog head circuit, cars in superposition.
- `elhage-framework-2021` — Transformer Circuits Thread, Dec 2021. Mathematical Framework for Transformer Circuits; QK/OV decomposition, path expansion, induction heads.
- `elhage-superposition-2022` — Transformer Circuits Thread, Sept 2022. Toy Models of Superposition; first rigorous demonstration; phase change; geometric structure.
- `olsson-induction-heads-2022` — Transformer Circuits Thread / arXiv:2209.11895, Mar 2022. In-context Learning and Induction Heads; six arguments; phase change; fuzzy generalization.
**Pages created:** [[Mechanistic Interpretability]], [[Superposition]], [[Circuits Framework]], [[Induction Heads]], [[olah-zoom-in-2020]], [[elhage-framework-2021]], [[elhage-superposition-2022]], [[olsson-induction-heads-2022]], [[Chris Olah]], [[Neel Nanda]]
**Pages updated:** [[Anthropic]], [[index]]
**Notes:** Wiki grew from 57 to 66 pages. This was a fetch-only session (no ingest protocol), writing all pages from live-fetched content. Key findings: (1) The circuits program's central claim — that neural network weights are literally readable as algorithms — has been demonstrated for zero-, one-, and two-layer attention-only transformers but not yet for full-scale models with MLP layers. (2) Superposition is now rigorously demonstrated in toy models and explains why polysemanticity exists: it's a deliberate compression strategy, not noise. The geometric structure (polytopes as Thomson problem solutions) is one of the most striking findings. (3) Induction heads are the most complete mechanistic account in language models: a two-head K-composition circuit, confirmed causally in small models, with strong correlational evidence for large models. (4) The phase-change framing — capabilities emerging abruptly, traceable to specific circuit formation — is the most safety-relevant finding: it provides a template for monitoring dangerous capability emergence. (5) MLP layers remain largely opaque to circuit analysis, acknowledged as the field's primary unsolved problem.

---

## [2026-04-07] ingest | Retrieval-Augmented Generation — Lewis et al. (2020) + Gao et al. (2023) survey

**Type:** ingest
**Sources fetched:**
- `lewis-rag-2020` — arXiv:2005.11401. NeurIPS 2020. Original RAG paper; DPR + BART; RAG-Sequence vs. RAG-Token; SOTA on NQ, TriviaQA, WebQ, CuratedTrec.
- `gao-rag-survey-2023` — arXiv:2312.10997. Dec 2023 survey. Naive/Advanced/Modular RAG taxonomy; retrieval/generation/augmentation tripartite analysis; evaluation frameworks.
**Pages created:** [[Retrieval-Augmented Generation]], [[lewis-rag-2020]], [[gao-rag-survey-2023]]
**Pages updated:** [[index]]
**Notes:** Closes the RAG gap flagged in the Apr 7 lint. Key findings: (1) The 626M-parameter RAG system (DPR + BART-large) outperformed 11B T5 on most knowledge-intensive benchmarks — retrieval efficiency substitutes for raw parameter scale. (2) Hot-swappable index is a decisive practical advantage: no retraining to update knowledge; mismatched index dates collapse accuracy to 4–12%. (3) Diversity benefit is underappreciated: RAG-Sequence generates 83.5% distinct trigrams vs. BART's 70.7% on MS-MARCO — diversity emerges from retrieval variety, not decoding tricks. (4) Modular RAG is effectively the architecture of modern agentic systems — Self-RAG's reflection tokens and FLARE's confidence-triggered retrieval converge RAG and agency. (5) Retrieval quality is the binding constraint throughout the paradigm; generator improvements have diminishing returns without retrieval improvements. (6) RAG vs. long context is not a settled debate: 200K+ windows are cheaper per token but attending over a full corpus is orders of magnitude beyond any window; the two are complementary.

---

## [2026-04-07] ingest | Direct Preference Optimization — Rafailov et al. (2023)

**Type:** ingest
**Sources fetched:**
- `rafailov-dpo-2023` — arXiv:2305.18290, NeurIPS 2023. Full paper: abstract, derivation, theoretical lemmas/theorems, three experiments (sentiment, summarization, dialogue), comparison to PPO.
- `huggingface-dpo-trl-2023` — huggingface.co/blog/dpo-trl. Implementation guide: TRL DPOTrainer, QLoRA pipeline, dataset format, training metrics, hyperparameter guidance.
**Pages created:** [[rafailov-dpo-2023]], [[Direct Preference Optimization]]
**Pages updated:** [[RLHF]] (added DPO comparison section, updated open questions, cross-link), [[Alignment]] (updated DPO table entry to proper wikilink, added cross-link), [[index]]
**Notes:** DPO was explicitly flagged as a gap in the last lint entry. Core insight: the partition function Z(x) in the optimal RLHF policy depends only on the prompt, not the completion — so it cancels algebraically when comparing preferred vs. rejected outputs. This makes the reward model redundant and collapses the full RLHF pipeline to a single binary cross-entropy loss. Key results: DPO exceeds PPO on sentiment control (beats even ground-truth-reward PPO), ~61% vs ~57% win rate on summarization, matches Best-of-128 on dialogue. Remaining open question flagged in RLHF page: does the PPO advantage re-emerge at frontier scale (>70B)?

---

## [2026-04-07] ingest | Raschka + Wolfe articles (4 sources)

**Type:** ingest
**Sources fetched:**
- `raschka-attention-variants-2026` — Ahead of AI, Mar 22 2026. Visual guide to 7 attention variants in modern LLMs.
- `raschka-coding-agent-2026` — Ahead of AI, Apr 4 2026. Components of a coding agent harness.
- `wolfe-llm-benchmarks-2026` — Deep Learning Focus, Mar 30 2026. Anatomy of LLM benchmarks.
- `wolfe-eval-statistics-2026` — Deep Learning Focus, Mar 9 2026. Statistical framework for LLM evaluations.
**Pages created:** [[raschka-attention-variants-2026]], [[raschka-coding-agent-2026]], [[wolfe-llm-benchmarks-2026]], [[wolfe-eval-statistics-2026]], [[Grouped-Query Attention]], [[Multi-Head Latent Attention]], [[Hybrid Architectures]], [[AI Agents]], [[MMLU]], [[GPQA]], [[BIG-Bench]], [[Statistical Evaluation]]
**Pages updated:** [[Multi-Head Attention]], [[Attention Mechanism]], [[index]]
**Notes:** Wiki grew from 38 to 52 pages. Key findings: (1) MLA (DeepSeek-V2) is a quality-*preserving* efficiency technique, not a quality tradeoff — different from GQA. (2) Hybrid architectures (Mamba/SSM + periodic full attention) are being adopted at flagship scale (Qwen3.5), signalling the likely direction for long-context models. (3) "A lot of apparent model quality is really context quality" — Raschka's harness-quality framing directly challenges the "scale is everything" narrative. (4) MMLU has a 6.49% error rate (per MMLU-Redux); dirty benchmark data changes model rankings. (5) CLT fails below n~100: many specialized benchmarks (GPQA Diamond=198, AIME=30) are in this regime; narrow CIs there are overconfident. (6) Remaining gaps still open: interpretability, DPO, RAG, HumanEval.

---

## [2026-04-07] query | Historical timeline — created 4 history pages

**Type:** query
**Pages created:** [[AI History Timeline]], [[AI Winters]], [[Deep Learning Revolution]], [[Transformer Era]]
**Pages touched:** [[index]]
**Notes:** Filled the "History" gap in the index. Main timeline covers 1943–2025 in full chronological detail. Three supporting pages stub out the major sub-eras: the two AI winters, the 2012–2017 deep learning revolution, and the 2017–present Transformer era. All are sourced from already-ingested pages where possible; each flags key primary sources not yet ingested (AlexNet, Word2Vec, BERT, etc.) for a future ingest pass.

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
