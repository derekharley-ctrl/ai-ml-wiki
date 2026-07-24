---
title: "Primer: Stage 3 — Scale and Training"
type: output
tags: [primer, beginner, learning-path]
created: 2026-04-07
updated: 2026-04-12
sources: [kaplan-scaling-laws-2020, hoffmann-chinchilla-2022, hu-lora-2021, dettmers-qlora-2023, touvron-llama2-2023, meta-llama3-blog-2024]
related: [[Scaling Laws]], [[Emergent Abilities]], [[Embeddings]], [[Fine-Tuning]], [[LoRA]], [[QLoRA]], [[Llama Family]], [[kaplan-scaling-laws-2020]], [[hoffmann-chinchilla-2022]]
status: current
---

## Summary

Stage 2 explained *what* a Transformer is — the architecture, the attention mechanism, the layers. This page explains *how* you go from that architectural blueprint to a model that can actually write code, answer questions, and hold a conversation. That journey has three parts: pre-training (teaching the model about the world using raw text, at enormous scale), scaling (discovering that bigger models trained on more data are predictably, reliably smarter), and fine-tuning (adapting a trained model to do specific things well, without starting over). By the end, you'll understand the full production pipeline behind models like GPT-4, Claude, and Llama.

---

## 1. Pre-Training: Teaching the Model the World

Let's start from a fresh, untrained Transformer. Every parameter — every number in every weight matrix — is initialised randomly. If you asked it to complete a sentence at this point, it would output gibberish. The parameters need to be adjusted until the model gets good at its job: predicting the next token.

The training process looks like this:

1. Take a large chunk of text — say, a paragraph from a book.
2. Feed the tokens one by one (well, all at once in parallel, but conceptually one by one) to the model.
3. At each position, the model produces a probability distribution over all possible next tokens.
4. Compare that prediction to the actual next token. Measure how wrong the model was — this is called the **loss**.
5. Use the loss to compute, for every parameter in the model, how much it should be nudged to make a more correct prediction next time. This process is called **backpropagation** (or "backprop").
6. Nudge all the parameters in the right direction by a tiny amount. This is one **gradient update**.
7. Repeat — billions or trillions of times.

This training signal requires no human labels at all. The text itself tells the model when it was wrong. A billion documents, each one providing thousands of individual training signals. The model sees a factual sentence, a piece of code, a poem, a legal contract, a scientific abstract — and slowly, through trillions of corrections, it adjusts its weights until it becomes very good at predicting what comes next in all of them.

Here's the remarkable thing: **predicting the next word is a harder task than it sounds.** To predict that "photosynthesis" follows "plants make food through" rather than any of the other 50,000 tokens in the vocabulary, the model has to have learned what photosynthesis is. To predict the next line of a Python function, it has to understand the syntax and logic of programming. Predicting text forces the model to learn *about the world* as a side effect. No one programmed in the concept of photosynthesis; the model extracted it from the statistics of how words co-occur across millions of documents.

The full technical treatment of the training process lives in [[Transformer Architecture]]. The key insight for now is: **this phase produces a model that knows a great deal about the world but doesn't yet know how to have a helpful conversation.** A base model trained purely on raw text will, if asked a question, continue to generate text that looks like the kind of text that follows questions — which might be more questions, or a dictionary definition, or the beginning of an essay. It doesn't yet know to *answer* the question helpfully.

We'll come back to that problem in Stage 4 (Alignment and RLHF). For now, let's talk about the surprising discovery that made the whole field change its strategy.

---

## 2. Scaling Laws: Bigger Is Predictably Better

In 2020, a team at OpenAI made one of the most important empirical discoveries in the history of machine learning. They trained dozens of language models at wildly different scales — varying the number of parameters (the model's "size"), the amount of training data, and the total compute budget — and measured how performance improved.

The result was startling in its regularity: **performance improves smoothly and predictably as you scale up.**

Not "sometimes bigger helps." Not "results are noisy." The improvement followed a clean **power law** — a mathematical curve of the form `y = x^k`. This meant you could predict, before training an expensive model, roughly how good it would be, based solely on how big it was and how much data it would see.

The analogy: imagine if someone told you that for every doubling of a book's page count, the author's vocabulary size would increase by exactly 8%. You could build a whole strategy around that reliable relationship — decide how long to make the book based on the vocabulary you're aiming for. That's the kind of predictability scaling laws gave the field.

The specific findings from [[kaplan-scaling-laws-2020]]:
- Model performance scales as a power law with: number of parameters (model size), size of the training dataset, and total compute used for training.
- These relationships held across **seven orders of magnitude** — from tiny models to the largest trained at that time.
- When given a fixed budget, it was better to train a larger model on less data than a smaller model on more data.

This last finding — train big, stop early — became the consensus for a couple of years. Then, in 2022, it was overturned.

---

## 3. Chinchilla: The Optimal Tradeoff

A team at DeepMind ran a more careful analysis and came to a different conclusion. Their paper ([[hoffmann-chinchilla-2022]]) introduced what is now called the **Chinchilla result** or the **Chinchilla scaling law**.

The key finding: **for a given compute budget, the optimal strategy is to train a smaller model on much more data than previously assumed.**

More specifically, the compute-optimal number of training tokens is approximately **20 tokens per parameter**. If you have a model with 70 billion parameters, the optimal amount of training data is about 1.4 trillion tokens (70 billion × 20). Previous models like GPT-3 (175B parameters) had been trained on only about 300 billion tokens — roughly 1.7 tokens per parameter. They were dramatically **undertrained**.

DeepMind demonstrated this by training a 70B parameter model (called Chinchilla) on 1.4 trillion tokens. It matched or outperformed GPT-3 — a model 2.5× larger — across almost every benchmark. The extra training more than compensated for the smaller model size.

The practical consequences were enormous. Every major lab had to reassess its strategy. The prevailing "go big, train short" approach was wrong. Since 2022, every serious model has been trained with Chinchilla scaling in mind.

For current wiki coverage, see [[Scaling Laws]], [[kaplan-scaling-laws-2020]], and [[hoffmann-chinchilla-2022]].

---

## 3a. Emergent Abilities: When Scale Produces Surprises

The scaling laws tell you that performance *on a given task* improves smoothly and predictably with scale. But something stranger also happens: entirely new capabilities appear suddenly, at specific scale thresholds.

This is called **emergent abilities**. A model at 1 billion parameters might score essentially zero on multi-step arithmetic. A model at 10 billion parameters suddenly scores 80%. There was no gradual improvement — just nothing, then capability.

This has been observed across dozens of tasks: solving analogy problems, writing code, answering questions in languages the model was barely exposed to. The jump is sharp enough to look like a phase transition.

Why does this happen? Probably because some tasks require many sub-skills simultaneously, and all of them need to be above a threshold before the model can combine them. Below that threshold, the model has some of the pieces but not all — so performance is zero. Above it, everything clicks into place at once.

The practical implication: **you cannot always predict what a larger model will be able to do.** Scaling laws tell you about average loss; they don't tell you about threshold-gated capabilities that haven't appeared yet. This has safety implications — a capability that didn't exist in the last model might appear in the next one.

See [[Emergent Abilities]] for the research on this, including the debate about whether apparent phase transitions are genuine or artifacts of how benchmarks are measured.

---

## 4. Embeddings: How Words Become Numbers

Before the Transformer can process text at all, words (or more precisely, **tokens** — subword units like "un", "##likely") need to become vectors. This is handled by the **embedding layer**.

The embedding layer is a lookup table: a large matrix with one row for every token in the vocabulary. A typical vocabulary has 30,000 to 100,000 tokens; each one has a dedicated vector (usually 768 to 12,288 numbers long, depending on the model).

At the start of training, these vectors are random. During training, they get adjusted just like every other parameter in the model. By the time training is complete, something remarkable has happened: **tokens with similar meanings have ended up pointing in similar directions in the vector space.**

You can see this with arithmetic. In a well-trained embedding space:

```
vector("King") − vector("Man") + vector("Woman") ≈ vector("Queen")
```

The vector for "King" minus the vector for "Man" captures something like "royalty." Adding "Woman" brings you close to "Queen." The geometry of the space encodes semantic relationships.

This also means that the embedding layer is doing real work: it's not just giving each word a unique label, it's placing each word in a meaningful position in a high-dimensional map of meaning. When the model processes a sentence, it's working in this rich geometric space, not on raw text.

For more on how embeddings are used in retrieval and search applications beyond language models, see [[Embeddings]].

---

## 5. Fine-Tuning: Making a Specialist from a Generalist

A pre-trained base model has read the equivalent of a large fraction of the internet and millions of books. It knows an enormous amount. But it doesn't know *how you want it to behave*.

**Fine-tuning** is the process of taking that pre-trained model and training it further on a smaller, more specific dataset to adapt its behaviour. The key insight is that you're not starting from scratch — you're adjusting a model that already has a rich understanding of language and the world. This makes fine-tuning dramatically cheaper than pre-training.

Some examples:
- **Instruction following:** Train on thousands of (question, helpful answer) pairs. The model learns to behave like an assistant rather than a text predictor.
- **Domain specialisation:** Train on medical literature. The model becomes more accurate and precise when discussing diagnoses, treatments, and drug interactions.
- **Code generation:** As explored in [[Codex]], fine-tuning GPT-3 on GitHub Python code made a 12B parameter model that performed on code tasks better than the raw 175B GPT-3. Fine-tuning is roughly 20× more parameter-efficient than just scaling up.

The mechanics are the same as pre-training — gradient updates adjusting parameters — but now the training data is curated, the dataset is much smaller, and you only train for a fraction of the time. The model's existing "knowledge" is preserved; you're refining its behaviour, not replacing its understanding.

For the full technical treatment, including the three-stage RLHF pipeline (supervised fine-tuning → reward model → policy optimisation) that turns base models into chat assistants, see [[Fine-Tuning]] and [[RLHF]].

---

## 6. The Problem with Fine-Tuning a Large Model

There's an obvious practical obstacle. A model with 70 billion parameters has, by definition, 70 billion numbers that fine-tuning could potentially adjust. Storing all of those in memory in a form that allows gradient updates is expensive. Fine-tuning a 70B model the naive way requires hundreds of gigabytes of GPU memory — hardware that costs hundreds of thousands of dollars and isn't available to most researchers.

But here's the insight that changed things: **you probably don't need to adjust all 70 billion parameters.**

When you fine-tune a model for a specific task, you're making a relatively small change to its behaviour. The hypothesis is that the *change* itself — the delta between "base model" and "fine-tuned model" — lives in a low-dimensional subspace. In mathematical terms, it has **low rank**.

To understand rank intuitively: imagine a high-dimensional change that could theoretically point in any direction. If the actual change you need is constrained to a small subspace (you're essentially moving along a few specific axes rather than freely in all directions), then you can represent it compactly as a product of two small matrices rather than one large one.

This is the idea behind **LoRA** — and it turned out to be right.

---

## 7. LoRA: Fine-Tuning on a Budget

**LoRA** stands for **Low-Rank Adaptation**. It was introduced by Hu et al. (2021) and has since become the dominant method for fine-tuning large models efficiently.

The method is elegant:
1. **Freeze** all the original model weights — don't touch them.
2. **Add** small pairs of matrices alongside each weight matrix you want to adapt. If the original matrix is shape 4096×4096 (about 16 million numbers), the LoRA addition might be two matrices of shape 4096×8 and 8×4096 (about 65,000 numbers each — 128,000 total).
3. **Train only the small matrices.** The original weights stay frozen.
4. During inference, the contribution of the small matrices is just added to the original weights. (Mathematically: the effective weight becomes W + AB, where A and B are the small LoRA matrices.)

The rank of the adaptation (the 8 in the example above) is a hyperparameter you choose. Common values are 4, 8, 16, or 32. Lower rank means fewer parameters to train and less risk of overfitting; higher rank means more expressive adaptations.

The results are striking. LoRA reduces the number of trainable parameters by **10,000× or more** compared to full fine-tuning, while achieving comparable performance on most tasks. Fine-tuning a 65B parameter model with LoRA requires roughly the same memory as running it for inference — something a single high-end GPU can handle.

See [[LoRA]] for the full treatment.

---

## 8. QLoRA: Fine-Tuning on a Very Tight Budget

LoRA dramatically reduced the *number* of parameters to update. But the original model still needs to live in GPU memory, even if its weights are frozen. A 65B parameter model at standard 16-bit precision takes about 130GB of memory — more than most available GPUs.

**QLoRA** (Quantised LoRA) addressed this by combining LoRA with aggressive **quantisation** of the frozen base model.

Quantisation is the practice of representing numbers with fewer bits. Standard training uses 32-bit or 16-bit floats. Quantisation uses 8-bit or even 4-bit integers. A 4-bit representation takes up one-eighth the space of a 32-bit one.

The concern with heavy quantisation is quality loss — squeezing 32 bits of precision into 4 bits inevitably loses some information. QLoRA's innovation (Dettmers et al., 2023) was a new 4-bit format called **NF4** (Normal Float 4) that minimises quality loss by using a distribution of values specifically designed for the typical range of neural network weights. The base model is stored in 4-bit NF4; LoRA adaptations are computed and trained at full precision; the outputs are combined.

The result: **fine-tune a 65B parameter model on a single consumer GPU with 48GB of memory.** This democratised fine-tuning. Researchers without access to data centre hardware could now adapt frontier-scale models for their specific needs.

See [[QLoRA]] for full details.

---

## 9. The Llama Family: A Concrete Example

Abstract principles are useful. Concrete examples are better. Meta's **Llama** model family is the best-documented example of how these ideas play out in practice, and it happens to be publicly available for anyone to download and study.

**Llama 2** (2023): Dense models ranging from 7B to 70B parameters. Trained on 2 trillion tokens. Context window of 4,096 tokens. Released with open weights — the actual numbers in every weight matrix are publicly downloadable.

**Llama 3** (2024): A significant jump. Trained on **15 trillion tokens** — 7.5× more than Llama 2, far beyond Chinchilla-optimal, deliberately. Meta's reasoning: the Chinchilla calculation optimises for training cost, but once you've trained the model, you want it to be as capable as possible at *inference* time. Over-training produces a smarter model even if it's not the most computationally efficient use of the training budget. Llama 3 features a **128,000-token context window** (up from 4,096 — a 32× increase) and a vocabulary of 128,000 tokens.

The largest Llama 3 model has 405 billion parameters. Meta deliberately kept it dense (all parameters active for every input) rather than using the Mixture of Experts approach — prioritising stability and predictability over raw efficiency.

The Llama family also demonstrates the fine-tuning pipeline: Meta released both the base pre-trained models and instruction-tuned chat variants (trained with RLHF and other alignment techniques). The base model is the raw prediction engine; the chat variant has been shaped into an assistant.

See [[Llama Family]] for full technical specifications.

---

## 10. Where You Are in the Map

Here is the complete picture, from raw text to the assistants you interact with:

```
Raw text (trillions of tokens)
        ↓
  Pre-training on next-token prediction
        ↓
  Base model (knows a lot, doesn't know how to be helpful)
        ↓
  Fine-tuning (SFT → RLHF → DPO or similar)
        ↓
  Aligned assistant (helpful, harmless, honest)
        ↓
  Deployment (quantised for efficiency, LoRA for specialisation)
```

The scaling laws tell you how much the base model will know, given how big you made it and how much data you trained it on. The Chinchilla result tells you the optimal balance. Embeddings are the bridge between discrete tokens and the continuous geometry the model works in. Fine-tuning and LoRA/QLoRA are how you specialise and deploy.

The one major step not covered in this page is the alignment phase — how you turn a helpful-but-unpredictable base model into a reliable, safe assistant. That is the subject of Stage 4: Alignment and RLHF, which builds on [[RLHF]], [[Direct Preference Optimization]], and [[Reward Model]].

---

## Before Moving On, You Should Understand...

Work through this checklist before reading Stage 4.

- [ ] **The pre-training task:** Predict the next token. The model adjusts its parameters through backpropagation whenever it makes a wrong prediction. No human labels needed — the text itself provides the training signal.

- [ ] **Why next-token prediction produces general knowledge:** To predict text accurately across millions of diverse documents, the model must implicitly learn facts, syntax, logic, and reasoning patterns — not because anyone programmed these in, but because they are the regularities that make text predictable.

- [ ] **Scaling laws:** Model performance follows predictable power-law relationships with model size, data size, and compute. Bigger is reliably better, and the improvement is predictable.

- [ ] **Emergent abilities:** Some capabilities appear suddenly at scale thresholds rather than improving gradually. This means scaling produces surprises — capabilities that didn't exist in smaller models appear in larger ones without warning, with safety implications.

- [ ] **The Chinchilla result:** The compute-optimal ratio is roughly 20 tokens of training data per parameter. Pre-2022 models were massively undertrained. Chinchilla 70B outperformed GPT-3 175B by training longer, not by being larger.

- [ ] **Embeddings:** Tokens are mapped to vectors via a learned lookup table. By the end of training, similar words end up near each other in the vector space, encoding semantic relationships geometrically.

- [ ] **Why base models aren't assistants:** A base model trained on raw text will predict plausible text continuations — which might be more questions, or an essay, not a direct helpful answer. Fine-tuning shapes its behaviour.

- [ ] **Fine-tuning in one sentence:** Take a pre-trained model and continue training it on a smaller, more specific dataset to adapt its behaviour. Cheaper than pre-training from scratch by orders of magnitude.

- [ ] **Why LoRA works:** The change needed to adapt a model to a task is low-rank — it lives in a small subspace of all possible changes. LoRA represents that change as a product of two small matrices, reducing trainable parameters by 10,000× or more.

- [ ] **QLoRA's additional trick:** Quantise the frozen base model to 4-bit (NF4 format) to reduce memory use. Fine-tune LoRA adapters at full precision. Result: fit a 65B model on a single consumer GPU.

- [ ] **Llama as a reference point:** Meta's open-weight Llama 3 was trained on 15T tokens (deliberately over Chinchilla-optimal), has a 128K context window, and comes in both base and instruction-tuned variants.

---

## Sources

- [[kaplan-scaling-laws-2020]] — Kaplan et al. (2020). Power-law scaling across 7+ orders of magnitude; "scale up the model."
- [[hoffmann-chinchilla-2022]] — Hoffmann et al. (2022). Chinchilla result; 20 tokens/param compute-optimal; revised the whole field's training strategy.
- [[hu-lora-2021]] — Hu et al. (2021). LoRA; low-rank adaptation; 10,000× parameter reduction.
- [[dettmers-qlora-2023]] — Dettmers et al. (2023). QLoRA; NF4 quantisation; 65B on a single GPU.
- [[touvron-llama2-2023]] — Touvron et al. (2023). Llama 2; architecture, training details, open-weight release.
- [[meta-llama3-blog-2024]] — Meta AI (2024). Llama 3; 15T tokens, 128K context, 405B parameters.
- [[chen-codex-2021]] — Chen et al. (2021). Codex; demonstrated ~20× efficiency multiplier from fine-tuning vs. scaling.
