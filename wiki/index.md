# Wiki Index

_Last updated: 2026-07-24 | Pages: 117 | Sources ingested: 38_

---

## Concepts
- [[AI Agents]] — Control loops wrapping LLMs with tools, memory, and context management; "context quality = model quality."
- [[Context Window]] — The maximum tokens a model can process in one forward pass; binding constraint is O(n²) attention; KV cache grows linearly with length.
- [[Distillation]] — Training a smaller student model to reproduce a larger teacher's output distributions; enables small models to punch far above their parameter count.
- [[Inference]] — Using a frozen trained model to generate outputs; autoregressive decoding; key metrics are latency and throughput; KV cache is the dominant memory cost.
- [[Pre-Training]] — Initial large-scale training from random weights on a massive corpus; the foundation for all downstream adaptation; most expensive stage by orders of magnitude.
- [[Quantization]] — Reducing weight numerical precision (FP16 → INT8/INT4) to shrink memory and increase speed; primary technique for consumer-hardware deployment.
- [[Tokenization]] — Converting raw text to subword token IDs via BPE; ~¾ of a word per token; tokenizer and model are inseparable; source of arithmetic and spelling failure modes.
- [[BERT]] — Bidirectional Transformer encoder (Google, 2018); established pre-train → fine-tune paradigm in NLP; encoder-only branch of the Transformer family.
- [[Emergent Abilities]] — Capabilities appearing only above a scale threshold; real phase-change vs. measurement-artifact debate; safety relevance.
- [[RLAIF]] — Reinforcement Learning from AI Feedback; replaces human annotators with an AI judge; the labeling mechanism behind Constitutional AI.
- [[Alignment]] — Making LLM behaviour match human intent; techniques include RLHF, Constitutional AI, DPO.
- [[Attention Mechanism]] — Core operation in transformers; computes weighted sums over value vectors using query-key dot products.
- [[Circuits Framework]] — Mathematical formalism for transformer reverse-engineering: QK/OV decomposition, virtual weights, residual stream subspaces, path expansion.
- [[Constitutional AI]] — Anthropic's RLAIF method; self-critique + AI-generated preference labels; replaces human harm labeling.
- [[Embeddings]] — Dense vector representations; bridge between discrete tokens and continuous neural computation; powers semantic search and dense retrieval.
- [[Flash Attention]] — IO-aware exact attention; tiles computation in SRAM to avoid materializing N×N matrix; 2-4× faster.
- [[Hybrid Architectures]] — Interleaving of SSM/linear layers with sparse full-attention layers; O(n) cost with exact-retrieval capability. Jamba, Zamba are key examples.
- [[Induction Heads]] — Two-head attention circuit implementing [A][B]…[A]→[B] pattern completion; primary mechanism for in-context learning; forms via phase change during training.
- [[Linear Algebra Foundations]] — Vectors, matrices, dot products, and linear transformations mapped directly to transformer operations; the mathematical language of this wiki.
- [[Mechanistic Interpretability]] — Reverse-engineering the computations in neural networks; circuits program; superposition as the central obstacle; safety motivation.
- [[Superposition]] — Neural networks representing more features than dimensions via near-orthogonal directions; polysemanticity; phase-change governed; geometric structure (polytopes).
- [[Mixture of Experts]] — Sparse architecture replacing dense FFNs with routed expert networks; decouples parameter count from compute.
- [[nanoGPT]] — Karpathy's minimal pretraining-only GPT codebase; predecessor to nanochat; root of the modded-nanoGPT speedrun lineage.
- [[Small Language Models]] — Models small enough for consumer hardware or low-cost deployment; superior to LLMs for specialized, repetitive agent tasks; produced via distillation and PEFT.
- [[Reasoning Models]] — LLMs trained with RL and verifiable rewards to produce extended chain-of-thought deliberation before answering; covers o1, DeepSeek-R1, GRPO, test-time compute scaling.
- [[Retrieval-Augmented Generation]] — Architectural pattern combining parametric LLM knowledge with a dynamically retrieved non-parametric corpus; grounds generation, enables knowledge updates without retraining.
- [[Reward Model]] — LM trained to predict scalar quality scores from human preference rankings; heart of the RLHF pipeline; primary target of reward hacking.
- [[RLHF]] — Three-stage alignment: SFT → reward model on human rankings → PPO fine-tuning with KL penalty.
- [[Scaling Laws]] — Power-law relationships between loss and N/D/C. Kaplan (2020) established; Chinchilla (2022) revised optimal token/param ratio to ~20:1.
- [[Sparse Activation]] — Principle of activating only a fraction of parameters per input; MoE is the dominant implementation.
- [[Transformer Architecture]] — Dominant neural architecture since 2017; stacks self-attention and feed-forward layers.

## Models
- [[Claude Family (Anthropic)]] — Anthropic's full frontier lineage through Claude Haiku 4.5 / Sonnet 4.6 / Opus 4.6 plus the restricted Mythos branch.
- [[DeepSeek Family]] — Open-weight family evolving from V3 into think/non-think and tool-integrated reasoning variants.
- [[Gemini Family (Google DeepMind)]] — Multimodal Google family now extending through Gemini 3 / 3.1 with Deep Think as a specialized reasoning tier.
- [[Gemma Family]] — Google's open mobile-first family; Gemma 3n targets low-memory multilingual multimodal deployment.
- [[GPT Family (OpenAI)]] — OpenAI's main GPT line now extends through GPT-5 / GPT-5.4 with 1,050,000-token context and unified routed reasoning.
- [[Grok Family]] — xAI's frontier family; current snapshot centers on reasoning-first Grok 4.20 with 2M context.
- [[OpenAI o-series (Reasoning Models)]] — o1 through o4-mini plus o3-pro; hidden chain-of-thought reasoning branch now partly converging with GPT-5.
- [[Codex]] — GPT-3 fine-tuned on GitHub Python; introduced HumanEval; ~20× more parameter-efficient than general models for code.
- [[GPT-OSS 120B]] — OpenAI's open-weight MoE; 117B/5.1B active; 128 experts/4 active; Apache 2.0; single H100 (2025).
- [[GPT-OSS 20B]] — Companion small model; 21B/3.6B active; 32 experts/4 active; local-deployment target.
- [[InstructGPT]] — OpenAI's RLHF-trained GPT-3; 1.3B aligned model beats 175B base on instruction-following; established the SFT→reward model→PPO template.
- [[Llama Family]] — Meta's open family from dense Llama 2/3 into multimodal MoE Llama 4 (Scout and Maverick).
- [[Mixtral 8x7B]] — Mistral's open MoE; 47B/12.8B active; 8 experts/2 active; popularized MoE in open source (2023).
- [[Mistral Family]] — Current family page spanning Mixtral, multimodal Large/Medium tiers, hybrid Small, and Magistral reasoning models.
- [[Qwen Family]] — Alibaba's open family spanning dense and MoE models with switchable thinking/non-thinking modes.
- [[Switch Transformer]] — Google's foundational MoE; top-1 routing, auxiliary loss, 7× T5 speedup (2022).
- [[DeepSeek-V3]] — 671B/37B active; auxiliary-loss-free balancing; FP8 training; ~$5.6M training cost (2024).

## Papers
- [[vaswani-attention-2017]] — Vaswani et al. (2017). Introduced the Transformer; eliminated recurrence for pure self-attention.
- [[kaplan-scaling-laws-2020]] — Kaplan et al. (2020). Established power-law scaling for LLMs across 7+ orders of magnitude.
- [[hoffmann-chinchilla-2022]] — Hoffmann et al. (2022). Revised scaling laws; 20 tokens/param compute-optimal; Chinchilla 70B beats GPT-3 175B.
- [[ouyang-instructgpt-2022]] — Ouyang et al. (2022). InstructGPT; validated RLHF at scale; 1.3B beats 175B on instruction-following.
- [[cai-moe-survey-2024]] — Cai et al. (2024). Comprehensive MoE survey with novel taxonomy; IEEE TKDE 2025.
- [[kamath-llms-deep-dive-2024]] — Kamath et al. Textbook + open-source notebooks covering LLMs end-to-end.
- [[amidi-transformers-study-guide]] — Amidi & Amidi. Illustrated reference guide; Transformers and LLMs.
- [[raschka-attention-variants-2026]] — Raschka (Mar 2026). Survey of 7 attention variants: MHA, GQA, MLA, SWA, DSA, Gated, Hybrid.
- [[raschka-coding-agent-2026]] — Raschka (Apr 2026). Six components of a coding agent harness; "context quality = model quality."
- [[wolfe-llm-benchmarks-2026]] — Wolfe (Mar 2026). Anatomy of LLM benchmarks: MMLU, GPQA, BIG-Bench, IFEval, AlpacaEval, IRT methods.
- [[wolfe-eval-statistics-2026]] — Wolfe (Mar 2026). Statistical framework for LLM evals: SE, CIs, clustered errors, power analysis, CLT failure at n<100.
- [[rafailov-dpo-2023]] — Rafailov et al. (2023). Direct Preference Optimization; closed-form reward reparameterization; eliminates reward model and PPO from RLHF pipeline.
- [[lewis-rag-2020]] — Lewis et al. (2020). NeurIPS. Original RAG paper; DPR retriever + BART generator; SOTA on 3 open-domain QA benchmarks; introduced RAG-Sequence and RAG-Token.
- [[gao-rag-survey-2023]] — Gao et al. (2023). Comprehensive RAG survey; three-paradigm taxonomy (Naive/Advanced/Modular); retrieval, generation, and augmentation analysis.
- [[olah-zoom-in-2020]] — Olah et al. (2020). Distill. Founding document for circuits interpretability; curve detectors, dog head circuit, cars in superposition, three claims.
- [[elhage-framework-2021]] — Elhage et al. (2021). Mathematical framework for transformer circuits; QK/OV decomposition, path expansion, induction heads.
- [[elhage-superposition-2022]] — Elhage et al. (2022). Toy Models of Superposition; direct demonstration of superposition; phase change; geometric structure (polytopes).
- [[olsson-induction-heads-2022]] — Olsson et al. (2022). In-context Learning and Induction Heads; six lines of evidence; phase change during training; fuzzy generalization.
- [[chen-codex-2021]] — Chen et al. (2021). Codex: GPT-3 fine-tuned on GitHub Python; introduced HumanEval and the unbiased pass@k estimator.
- [[deepseek-r1-2025]] — DeepSeek-AI (2025). arXiv:2501.12948. RL with verifiable rewards produces emergent reasoning; matches o1-1217 on AIME; fully open weights and training recipe.
- [[sanderson-linear-algebra-2016]] — Sanderson (3Blue1Brown, 2016). Free 16-video series; geometric intuition for linear algebra; chapter-by-chapter AI/ML relevance mapped.
- [[anthropic-mythos-glasswing-2026]] — Anthropic (2026). Claude Mythos Preview and Project Glasswing announcement; restricted-access cybersecurity-capable frontier model; benchmark comparisons vs. Opus 4.6.
- [[brown-gpt3-2020]] — Brown et al. (2020). Language Models are Few-Shot Learners. arXiv:2005.14165. Introduced GPT-3; established few-shot in-context learning at scale.
- [[openai-gpt4-techreport-2023]] — OpenAI (2023). GPT-4 Technical Report. arXiv:2303.08774. Benchmark results; architecture deliberately undisclosed.
- [[openai-gpt4o-blog-2024]] — OpenAI (2024). Hello, GPT-4o. End-to-end multimodal training; 2× speed; 50% cost reduction vs GPT-4 Turbo.
- [[openai-o1-system-card-2024]] — OpenAI (2024). o1 System Card. Extended CoT; AIME 74.4%; GPQA Diamond 78.1%; deliberative alignment; hidden reasoning analysis.
- [[arc-prize-o3-2024]] — ARC Prize Foundation (2024). o3 ARC-AGI evaluation; 87.5% score ending four-year benchmark stagnation.
- [[nanochat]] — Karpathy (2025). Minimal full-stack LLM codebase: tokenizer→pretrain→SFT→RL→eval→inference→chat UI; GPT-2 capability for ~$48; single `--depth` dial.
- [[model-family-deltas-2026-04-12]] — Update memo (2026-04-12). Delta map for model-family pages: GPT-5.4, o3-pro, Claude 4.5/4.6, Gemini 3, Llama 4, DeepSeek family, and missing Qwen/Gemma/Mistral/Grok pages.
- [[belcak-slm-agents-2025]] — Belcak et al. (2025). SLMs are more suitable than LLMs for most agentic invocations; heterogeneous systems pattern; LLM-to-SLM conversion algorithm.

## People
- [[Andrej Karpathy]] — AI researcher/educator; founding member of OpenAI, ex-Tesla AI; author of nanoGPT and nanochat.
- [[Andrew Ng]] — Co-founder of Google Brain; founder of DeepLearning.AI and Coursera's ML specialization; key figure in AI education.
- [[Ashish Vaswani]] — Lead author of "Attention Is All You Need"; co-inventor of the Transformer.
- [[Chris Olah]] — Founded the circuits interpretability program (Distill 2020); leads Anthropic's Transformer Circuits Thread.
- [[Neel Nanda]] — Core contributor to Transformer Circuits Thread; creator of TransformerLens; now at Google DeepMind.
- [[Noam Shazeer]] — Co-inventor of the Transformer AND inventor of sparsely-gated MoE (both 2017); founded Character.AI.

## Organizations
- [[Anthropic]] — AI safety company; developed Constitutional AI, Claude, interpretability research.
- [[DeepLearning.AI]] — Andrew Ng's education platform; free course slides, eBooks, and short courses.
- [[Google Brain]] — Research lab; birthplace of the Transformer. Merged into Google DeepMind (2023).
- [[Google DeepMind]] — Formed 2023 from Google Brain + DeepMind merger; responsible for Gemini, Gemma, and the Chinchilla scaling laws.
- [[Mistral AI]] — French lab; released Mixtral 8x7B; known for efficient open-weight models.

## Techniques
- [[Direct Preference Optimization]] — RL-free alignment technique; reparameterizes RLHF reward as log policy ratio; binary cross-entropy on preference pairs; no reward model, no PPO.
- [[Expert Routing]] — Router mechanisms, load balancing strategies, and capacity management for MoE models.
- [[Fine-Tuning]] — Adapting pretrained models to tasks; full fine-tuning, SFT, and PEFT (LoRA, QLoRA); Codex demonstrated ~20× domain efficiency multiplier.
- [[Grouped-Query Attention]] — Multiple Q heads share K/V projections; dominant KV cache reduction technique in modern models.
- [[LoRA]] — Low-Rank Adaptation; freeze base model, train rank-r matrices; 10,000× fewer params than full fine-tuning.
- [[Multi-Head Attention]] — H parallel attention heads; enables attending to different representation subspaces simultaneously.
- [[Multi-Head Latent Attention]] — DeepSeek-V2/V3 variant; caches compressed latent instead of K/V; quality-preserving efficiency.
- [[Muon Optimizer]] — Momentum-orthogonalized (Newton–Schulz) optimizer from the modded-nanoGPT speedruns; paired with AdamW in nanochat.
- [[Positional Encoding]] — Injects sequence order into permutation-invariant attention; covers sinusoidal, RoPE, ALiBi.
- [[Proximal Policy Optimization (PPO)]] — On-policy actor-critic RL with clipped objective; Stage 3 of RLHF; increasingly replaced by DPO for alignment tasks.
- [[QLoRA]] — LoRA + 4-bit NF4 base model quantization; fine-tune 65B on single 48GB GPU.
- [[Statistical Evaluation]] — Rigorous stats for LLM benchmarks: SE, CIs, clustered errors, power analysis, CLT failure at n<100.
- [[Tool Use / Function Calling]] — Model emits structured JSON calls to external functions; the mechanism that enables agents to act on real-world state; works at SLM scale with fine-tuning.

## Benchmarks
- [[Benchmarks Overview]] — Hub page: the benchmark landscape, failure modes (saturation, contamination, protocol inconsistency), and what good evaluation looks like.
- [[HumanEval]] — 164 hand-crafted Python problems; execution-based; pass@k metric. Saturated at frontier; HumanEval+ (80× tests) has more headroom.
- [[MMLU]] — ~16K questions, 57 subjects; most-used general knowledge benchmark. Extended via MMLU-Pro (harder) and MMLU-Redux (quality-audited).
- [[GPQA]] — 596 expert-written questions in biology/chemistry/physics; "Google-proof"; Diamond subset (198q) is the hard target.
- [[BIG-Bench]] — 204-task community benchmark. Saturated → BIG-Bench Hard (23 tasks, also saturated) → BIG-Bench Extra Hard (active, 2025).
- [[SWE-bench]] — Real GitHub issue resolution; primary signal for agentic coding capability.

## History
- [[AI History Timeline]] — Comprehensive 1943–2025 chronology; from McCulloch-Pitts neurons to reasoning models.
- [[AI Winters]] — The two funding collapses (1974–1980, 1987–1993): causes, effects, and lessons.
- [[Deep Learning Revolution]] — 2012–2017; AlexNet to Transformer. The period when deep learning took over.
- [[Transformer Era]] — 2017–present; BERT, GPT, scaling, ChatGPT moment, open weights, MoE, reasoning.

## Outputs
- [[Primer: Learning Path for Complete Beginners]] — Master index for the beginner learning path: all 7 stages, time estimates, external resources, and reading order.
- [[Primer: Stage 0 — Math Foundations]] — Beginner primer: why linear algebra, what vectors/matrices/dot products are, and how to learn them efficiently via 3Blue1Brown.
- [[Primer: Stage 1 — History and Context]] — Beginner primer: the full narrative arc from 1950s rule-based AI through both winters to AlexNet (2012) and the Transformer (2017).
- [[Primer: Stage 2 — The Transformer Core]] — Beginner primer: attention mechanism, queries/keys/values, multi-head attention, residual stream, and positional encoding from first principles.
- [[Primer: Stage 3 — Scale and Training]] — Beginner primer: pre-training, scaling laws, the Chinchilla result, embeddings, fine-tuning, LoRA, and QLoRA explained for a complete novice.
- [[Primer: Stage 4 — Alignment]] — Beginner primer: the alignment problem, SFT, reward models, RLHF, InstructGPT, Constitutional AI, and DPO explained for a complete novice.
- [[Primer: Stage 5 — Modern Capabilities]] — Beginner primer: Mixture of Experts, Retrieval-Augmented Generation, reasoning models, and AI agents explained for a complete novice.
- [[Primer: Stage 6 — Looking Inside the Black Box]] — Beginner primer: mechanistic interpretability, the circuits hypothesis, induction heads, superposition, and the safety motivation.
- [[Agent Pipeline Design: The Code–SLM–LLM Hierarchy]] — The three-tier decision framework for agentic systems: code for deterministic steps, SLM for variable-but-structured tasks, LLM for judgment only.

---

_To add: ingest a source and the index updates automatically._
