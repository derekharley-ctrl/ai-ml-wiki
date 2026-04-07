# Wiki Index

_Last updated: 2026-04-07 | Pages: 76 | Sources ingested: 29_

---

## Concepts
- [[AI Agents]] — Control loops wrapping LLMs with tools, memory, and context management; "context quality = model quality."
- [[Alignment]] — Making LLM behaviour match human intent; techniques include RLHF, Constitutional AI, DPO.
- [[Attention Mechanism]] — Core operation in transformers; computes weighted sums over value vectors using query-key dot products.
- [[Circuits Framework]] — Mathematical formalism for transformer reverse-engineering: QK/OV decomposition, virtual weights, residual stream subspaces, path expansion.
- [[Constitutional AI]] — Anthropic's RLAIF method; self-critique + AI-generated preference labels; replaces human harm labeling.
- [[Embeddings]] — Dense vector representations; bridge between discrete tokens and continuous neural computation; powers semantic search and dense retrieval.
- [[Flash Attention]] — IO-aware exact attention; tiles computation in SRAM to avoid materializing N×N matrix; 2-4× faster.
- [[Hybrid Architectures]] — Interleaving of SSM/linear layers with sparse full-attention layers; O(n) cost with exact-retrieval capability. Jamba, Zamba are key examples.
- [[Induction Heads]] — Two-head attention circuit implementing [A][B]…[A]→[B] pattern completion; primary mechanism for in-context learning; forms via phase change during training.
- [[Mechanistic Interpretability]] — Reverse-engineering the computations in neural networks; circuits program; superposition as the central obstacle; safety motivation.
- [[Superposition]] — Neural networks representing more features than dimensions via near-orthogonal directions; polysemanticity; phase-change governed; geometric structure (polytopes).
- [[Mixture of Experts]] — Sparse architecture replacing dense FFNs with routed expert networks; decouples parameter count from compute.
- [[Reasoning Models]] — LLMs trained with RL and verifiable rewards to produce extended chain-of-thought deliberation before answering; covers o1, DeepSeek-R1, GRPO, test-time compute scaling.
- [[Retrieval-Augmented Generation]] — Architectural pattern combining parametric LLM knowledge with a dynamically retrieved non-parametric corpus; grounds generation, enables knowledge updates without retraining.
- [[Reward Model]] — LM trained to predict scalar quality scores from human preference rankings; heart of the RLHF pipeline; primary target of reward hacking.
- [[RLHF]] — Three-stage alignment: SFT → reward model on human rankings → PPO fine-tuning with KL penalty.
- [[Scaling Laws]] — Power-law relationships between loss and N/D/C. Kaplan (2020) established; Chinchilla (2022) revised optimal token/param ratio to ~20:1.
- [[Sparse Activation]] — Principle of activating only a fraction of parameters per input; MoE is the dominant implementation.
- [[Transformer Architecture]] — Dominant neural architecture since 2017; stacks self-attention and feed-forward layers.

## Models
- [[Codex]] — GPT-3 fine-tuned on GitHub Python; introduced HumanEval; ~20× more parameter-efficient than general models for code.
- [[GPT-OSS 120B]] — OpenAI's open-weight MoE; 117B/5.1B active; 128 experts/4 active; Apache 2.0; single H100 (2025).
- [[GPT-OSS 20B]] — Companion small model; 21B/3.6B active; 32 experts/4 active; local-deployment target.
- [[InstructGPT]] — OpenAI's RLHF-trained GPT-3; 1.3B aligned model beats 175B base on instruction-following; established the SFT→reward model→PPO template.
- [[Llama Family]] — Meta's open-weight dense models; Llama 2 (4K ctx, 2T tokens) → Llama 3 (128K ctx, 15T tokens, 405B).
- [[Mixtral 8x7B]] — Mistral's open MoE; 47B/12.8B active; 8 experts/2 active; popularized MoE in open source (2023).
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

## People
- [[Ashish Vaswani]] — Lead author of "Attention Is All You Need"; co-inventor of the Transformer.
- [[Chris Olah]] — Founded the circuits interpretability program (Distill 2020); leads Anthropic's Transformer Circuits Thread.
- [[Neel Nanda]] — Core contributor to Transformer Circuits Thread; creator of TransformerLens; now at Google DeepMind.
- [[Noam Shazeer]] — Co-inventor of the Transformer AND inventor of sparsely-gated MoE (both 2017); founded Character.AI.

## Organizations
- [[Anthropic]] — AI safety company; developed Constitutional AI, Claude, interpretability research.
- [[DeepLearning.AI]] — Andrew Ng's education platform; free course slides, eBooks, and short courses.
- [[Google Brain]] — Research lab; birthplace of the Transformer. Merged into Google DeepMind (2023).
- [[Mistral AI]] — French lab; released Mixtral 8x7B; known for efficient open-weight models.

## Techniques
- [[Direct Preference Optimization]] — RL-free alignment technique; reparameterizes RLHF reward as log policy ratio; binary cross-entropy on preference pairs; no reward model, no PPO.
- [[Expert Routing]] — Router mechanisms, load balancing strategies, and capacity management for MoE models.
- [[Fine-Tuning]] — Adapting pretrained models to tasks; full fine-tuning, SFT, and PEFT (LoRA, QLoRA); Codex demonstrated ~20× domain efficiency multiplier.
- [[Grouped-Query Attention]] — Multiple Q heads share K/V projections; dominant KV cache reduction technique in modern models.
- [[LoRA]] — Low-Rank Adaptation; freeze base model, train rank-r matrices; 10,000× fewer params than full fine-tuning.
- [[Multi-Head Attention]] — H parallel attention heads; enables attending to different representation subspaces simultaneously.
- [[Multi-Head Latent Attention]] — DeepSeek-V2/V3 variant; caches compressed latent instead of K/V; quality-preserving efficiency.
- [[Positional Encoding]] — Injects sequence order into permutation-invariant attention; covers sinusoidal, RoPE, ALiBi.
- [[Proximal Policy Optimization (PPO)]] — On-policy actor-critic RL with clipped objective; Stage 3 of RLHF; increasingly replaced by DPO for alignment tasks.
- [[QLoRA]] — LoRA + 4-bit NF4 base model quantization; fine-tune 65B on single 48GB GPU.
- [[Statistical Evaluation]] — Rigorous stats for LLM benchmarks: SE, CIs, clustered errors, power analysis, CLT failure at n<100.

## Benchmarks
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
_(none yet)_

---

_To add: ingest a source and the index updates automatically._
