---
title: "Primer: Learning Path for Complete Beginners"
type: output
tags: [primer, beginner, learning-path, meta]
created: 2026-04-07
updated: 2026-04-12
sources: [sanderson-linear-algebra-2016]
related: [[Linear Algebra Foundations]], [[Transformer Architecture]], [[Attention Mechanism]], [[RLHF]], [[Reasoning Models]], [[Mechanistic Interpretability]]
status: current
---

## What This Is

This wiki was built as a reference for someone who already knows AI/ML. The pages are technical, assume mathematical vocabulary, and are written to be precise rather than gentle.

This learning path exists to fix that. It maps a route through the wiki — and through external resources — that a complete beginner can actually follow. By the end, you won't just understand what the wiki says; you'll understand *why* it matters, and you'll have the vocabulary to go deeper on your own.

---

## Before You Start: An Honest Assessment

This wiki covers:
- How transformers work (the architecture of every major AI system)
- How models are trained (scaling, fine-tuning, reinforcement learning)
- How models are aligned (RLHF, Constitutional AI, DPO)
- Modern capabilities (reasoning, retrieval, agents)
- Interpretability (what's happening inside the black box)

What the wiki does **not** cover:
- Basic neural network concepts (backpropagation, gradient descent, activation functions)
- Basic statistics (probability distributions, Bayes' theorem)
- Python programming

Those gaps are real. This learning path will point you to free external resources to fill them. You don't need to become an expert in any of these before starting — you need just enough to make the wiki pages click.

---

## The Stages

### Stage 0 — Math Foundations
**Estimated time: 5–10 hours**
**Primer page:** [[Primer: Stage 0 — Math Foundations]]

The single most important prerequisite. You need to understand vectors, matrices, and dot products — not to be able to compute them by hand, but to have intuitions about what they mean. Every concept in this wiki is described in this language.

**Primary resource:** 3Blue1Brown — Essence of Linear Algebra (free YouTube series, 16 videos)
- Watch in this order: Ch 1 → 2 → 3 → 4 → 8 → 9 → 13 → 14 → 16
- Skip Ch 5, 10, 11, 12, 15

**Wiki resource:** [[Linear Algebra Foundations]] — maps the series directly to transformer concepts

---

### Stage 1 — History and Context
**Estimated time: 2–3 hours**
**Primer page:** [[Primer: Stage 1 — History and Context]]

Read before anything technical. The history pages are the most accessible in the wiki — they're narrative, not mathematical. They explain *why* things were invented, which makes the technical pages feel motivated rather than arbitrary.

**Wiki pages to read:**
1. [[AI History Timeline]]
2. [[Deep Learning Revolution]]
3. [[Transformer Era]]
4. [[AI Winters]] (optional but fascinating — the field nearly died twice)

---

### Stage 2 — The Transformer Core
**Estimated time: 4–8 hours**
**Primer page:** [[Primer: Stage 2 — The Transformer Core]]

The technical foundation. Everything in modern AI is a transformer or a variant of one. Understanding attention — what it is, why it works, how it's implemented — unlocks the majority of this wiki.

**External companion:** Jay Alammar's "The Illustrated Transformer" — a visual walkthrough that perfectly complements the wiki pages

**Wiki pages to read (in order):**
1. [[Attention Mechanism]]
2. [[Multi-Head Attention]]
3. [[Positional Encoding]]
4. [[Transformer Architecture]]
5. [[vaswani-attention-2017]] (the original paper summary)

---

### Stage 3 — Scale and Training
**Estimated time: 3–5 hours**
**Primer page:** [[Primer: Stage 3 — Scale and Training]]

How small transformers become frontier models. Covers the scaling laws that make progress predictable, how models learn from raw text, how pre-trained models get adapted for specific tasks, and how to do it efficiently.

**Wiki pages to read:**
1. [[Scaling Laws]]
2. [[Embeddings]]
3. [[Fine-Tuning]]
4. [[LoRA]]
5. [[QLoRA]]
6. [[Llama Family]] (concrete modern example)

---

### Stage 4 — Alignment
**Estimated time: 3–5 hours**
**Primer page:** [[Primer: Stage 4 — Alignment]]

A capable model that isn't aligned is dangerous or useless. Alignment is the engineering of making models actually do what you want — which turns out to be surprisingly hard. This stage covers RLHF (the dominant technique), its components, and alternatives.

**Wiki pages to read:**
1. [[RLHF]]
2. [[Reward Model]]
3. [[Proximal Policy Optimization (PPO)]]
4. [[InstructGPT]]
5. [[Constitutional AI]]
6. [[Direct Preference Optimization]]
7. [[Alignment]]

---

### Stage 5 — Modern Capabilities
**Estimated time: 3–5 hours**
**Primer page:** [[Primer: Stage 5 — Modern Capabilities]]

The architectural and system-level innovations that power frontier models: sparse computation (MoE), external memory (RAG), step-by-step reasoning, and agents that take actions in the world.

**Wiki pages to read:**
1. [[Mixture of Experts]]
2. [[Sparse Activation]]
3. [[Retrieval-Augmented Generation]]
4. [[Reasoning Models]]
5. [[AI Agents]]

---

### Stage 6 — Looking Inside the Black Box
**Estimated time: 5–10 hours**
**Primer page:** [[Primer: Stage 6 — Looking Inside the Black Box]]

The hardest stage, mathematically. Mechanistic interpretability tries to reverse-engineer what transformers are computing at the level of individual circuits. These pages are the most demanding in the wiki — but also, arguably, the most scientifically fascinating.

**Wiki pages to read:**
1. [[Mechanistic Interpretability]]
2. [[Induction Heads]]
3. [[Superposition]]
4. [[Circuits Framework]]

---

## Running Alongside All Stages

These pages don't fit neatly into one stage — dip into them whenever they become relevant:

- **People:** [[Ashish Vaswani]], [[Noam Shazeer]], [[Chris Olah]], [[Neel Nanda]], [[Andrew Ng]]
- **Organizations:** [[Anthropic]], [[Google Brain]], [[Google DeepMind]], [[Mistral AI]], [[DeepLearning.AI]]
- **Benchmarks:** [[Benchmarks Overview]], [[MMLU]], [[GPQA]], [[HumanEval]], [[SWE-bench]], [[BIG-Bench]]
- **Model families (for orientation — read when a model is mentioned):**
  - [[GPT Family (OpenAI)]] — GPT-3 through GPT-5; the line that launched the current era
  - [[OpenAI o-series (Reasoning Models)]] — o1 through o4-mini; OpenAI's dedicated reasoning branch
  - [[Claude Family (Anthropic)]] — Haiku through Opus; Anthropic's frontier line
  - [[Gemini Family (Google DeepMind)]] — Google's multimodal frontier family
  - [[Llama Family]] — Meta's open-weight family; the most widely used open models
  - [[DeepSeek Family]] — Chinese open-weight family; DeepSeek-R1 matches o1 at a fraction of the cost
  - [[Mistral Family]] — French lab; efficient open-weight models including Mixtral
  - [[Qwen Family]] — Alibaba's open family with switchable thinking modes
  - [[Gemma Family]] — Google's small open-weight family for on-device use
  - [[Grok Family]] — xAI's frontier family
  - **Key individual models:** [[DeepSeek-V3]], [[Mixtral 8x7B]], [[Codex]], [[Switch Transformer]], [[GPT-OSS 120B]]

---

## Other Free Resources (Outside This Wiki)

These complement the wiki at a beginner level — the wiki assumes you've built the intuition elsewhere:

| Resource | What It Covers | Why It Helps |
|---|---|---|
| 3Blue1Brown — Essence of Linear Algebra | Vectors, matrices, dot products | The mathematical language of transformers |
| Andrej Karpathy — Neural Networks: Zero to Hero | Building a language model from scratch in Python | Deepest possible intuition; you build it yourself |
| Jay Alammar — The Illustrated Transformer | Transformer architecture, visually | Perfect visual companion to Stage 2 wiki pages |
| fast.ai — Practical Deep Learning | Applied deep learning in Python | More hands-on / practical than theoretical |

---

## A Note on Pace

There is no correct pace. Some people will spend a week on Stage 0 and feel it deeply; others will skim it and revisit when they hit walls. The wiki will still be here. Each stage builds on the previous — the constraint is vocabulary, not time. When a wiki page uses a term you don't recognise, search the index for it; if there's a primer for it, read that first.

The goal is not to memorise facts. It's to build a mental model of how these systems work — one that you can reason with, update, and extend as the field moves.
