# Wiki Index

_Last updated: 2026-04-07 | Pages: 34 | Sources ingested: 8_

---

## Concepts
- [[Alignment]] — Making LLM behaviour match human intent; techniques include RLHF, Constitutional AI, DPO.
- [[Attention Mechanism]] — Core operation in transformers; computes weighted sums over value vectors using query-key dot products.
- [[Constitutional AI]] — Anthropic's RLAIF method; self-critique + AI-generated preference labels; replaces human harm labeling.
- [[Flash Attention]] — IO-aware exact attention; tiles computation in SRAM to avoid materializing N×N matrix; 2-4× faster.
- [[Mixture of Experts]] — Sparse architecture replacing dense FFNs with routed expert networks; decouples parameter count from compute.
- [[RLHF]] — Three-stage alignment: SFT → reward model on human rankings → PPO fine-tuning with KL penalty.
- [[Scaling Laws]] — Power-law relationships between loss and N/D/C. Kaplan (2020) established; Chinchilla (2022) revised optimal token/param ratio to ~20:1.
- [[Sparse Activation]] — Principle of activating only a fraction of parameters per input; MoE is the dominant implementation.
- [[Transformer Architecture]] — Dominant neural architecture since 2017; stacks self-attention and feed-forward layers.

## Models
- [[GPT-OSS 120B]] — OpenAI's open-weight MoE; 117B/5.1B active; 128 experts/4 active; Apache 2.0; single H100 (2025).
- [[GPT-OSS 20B]] — Companion small model; 21B/3.6B active; 32 experts/4 active; local-deployment target.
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

## People
- [[Ashish Vaswani]] — Lead author of "Attention Is All You Need"; co-inventor of the Transformer.
- [[Noam Shazeer]] — Co-inventor of the Transformer AND inventor of sparsely-gated MoE (both 2017); founded Character.AI.

## Organizations
- [[Anthropic]] — AI safety company; developed Constitutional AI, Claude, interpretability research.
- [[DeepLearning.AI]] — Andrew Ng's education platform; free course slides, eBooks, and short courses.
- [[Google Brain]] — Research lab; birthplace of the Transformer. Merged into Google DeepMind (2023).
- [[Mistral AI]] — French lab; released Mixtral 8x7B; known for efficient open-weight models.

## Techniques
- [[Expert Routing]] — Router mechanisms, load balancing strategies, and capacity management for MoE models.
- [[LoRA]] — Low-Rank Adaptation; freeze base model, train rank-r matrices; 10,000× fewer params than full fine-tuning.
- [[Multi-Head Attention]] — H parallel attention heads; enables attending to different representation subspaces simultaneously.
- [[Positional Encoding]] — Injects sequence order into permutation-invariant attention; covers sinusoidal, RoPE, ALiBi.
- [[QLoRA]] — LoRA + 4-bit NF4 base model quantization; fine-tune 65B on single 48GB GPU.

## Benchmarks
- [[SWE-bench]] — Real GitHub issue resolution; primary signal for agentic coding capability.

## History
_(none yet)_

## Outputs
_(none yet)_

---

_To add: ingest a source and the index updates automatically._
