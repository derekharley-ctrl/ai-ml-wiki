---
title: "Primer: Stage 2 — The Transformer Core"
type: output
tags: [primer, beginner, learning-path]
created: 2026-04-07
updated: 2026-04-12
sources: [vaswani-attention-2017]
related: [[Attention Mechanism]], [[Multi-Head Attention]], [[Positional Encoding]], [[Transformer Architecture]], [[BERT]], [[vaswani-attention-2017]]
status: current
---

## Summary

The Transformer is the architecture that every significant AI language model — GPT-4, Claude, Gemini, Llama — is built on. It was introduced in a 2017 paper with the memorable title "Attention Is All You Need." Understanding it means understanding the foundation of modern AI. This page builds that understanding from scratch, assuming only that you've done Stage 0 (basic linear algebra) and have never opened a machine learning textbook.

---

## 1. What Problem Are We Solving?

A language model has one basic job: **predict the next word**.

Given the sentence "The cat sat on the ___", it should predict "mat" (or "floor", or "couch") rather than "Tuesday" or "skyscraper." Sounds simple. The hard part is that doing it well requires understanding the *whole* sentence at once — the relationship between "cat" and "sat," the fact that things sit *on* physical surfaces, the way this phrase echoes a familiar nursery rhyme.

More formally, the model needs to be able to assign a high probability to plausible continuations and a low probability to implausible ones — and to do this for sentences of any length, about any topic, capturing any kind of dependency between words, even dependencies separated by dozens of words.

The question the Transformer answers is: **how do you build a system that processes a sequence of words in a way that captures all of these dependencies efficiently?**

---

## 2. The Old Way: Processing Word by Word

Before Transformers, the dominant approach was a family of architectures called **Recurrent Neural Networks**, or RNNs. The idea was intuitive: process words left to right, one at a time, maintaining a running "memory" called a **hidden state**. Word 1 updates the memory. Word 2 reads the updated memory and updates it further. And so on.

Imagine reading a book by looking at one word at a time, updating a single index card of notes as you go. By the time you're at word 200, your index card has to somehow summarise everything you've read. That's the problem.

Two specific weaknesses:

**Long-range dependencies break down.** If the word you're trying to predict depends on something 50 words ago, that context has been compressed, overwritten, and diluted by 50 subsequent updates. The signal gets lost.

**You can't run in parallel.** Word 10 depends on the state produced by word 9, which depends on word 8, and so on. You're forced to process the whole sequence one step at a time. This made RNNs agonisingly slow to train on modern hardware, which is designed to do many things at once.

The Transformer solved both problems.

---

## 3. The Core Innovation: Attention

The key idea is simple to state: **let every word look at every other word directly.**

Instead of processing a sequence left to right and hoping important information survives the journey, the Transformer processes all words at once. At every step, each word can ask: "Which other words in this sentence are relevant to understanding me?" and receive direct answers.

This is called the **attention mechanism**.

Here's an analogy. You're reading a legal document and you hit the word "it." You don't know what "it" refers to from the word alone. Your eyes flick back over the sentence — scanning, comparing, homing in on the most likely referent. That backward scan, the way your attention distributes itself across the text to resolve ambiguity, is exactly what the attention mechanism does computationally. Every word performs that scan, simultaneously, over every other word.

This means:
- No information bottleneck — any word can directly attend to any other word, no matter how far apart.
- No sequential dependency — all of the attention computations can run at the same time, in parallel.

---

## 4. Queries, Keys, and Values — The Library Analogy

The attention mechanism uses three objects for every word: a **query**, a **key**, and a **value**. These are all vectors (lists of numbers), derived from the word's representation by multiplying by learned matrices. Here's how to build intuition for what they mean.

Imagine a very organised library:

- You walk in with a **query** — a slip of paper describing what you're looking for. ("Books about the psychological effects of sleep deprivation.")
- Every book in the library has a **key** on its spine — a short description of what it contains. ("Sleep and cognition," "Neurological effects of fatigue," "The history of insomnia.")
- When a book matches your query, you pull it from the shelf and read its **value** — the actual content inside.

The librarian's job is to compare your query against every key, score how well each matches, and return a weighted blend of the matching books' contents.

In the Transformer, **every token plays all three roles simultaneously**:

- As a **query**: it asks "what information do I need from the rest of the sequence?"
- As a **key**: it advertises "here is what kind of information I contain."
- As a **value**: it offers "here is the actual information I can contribute."

The attention mechanism computes, for every pair of tokens, how well token A's query matches token B's key. That score determines how much of token B's value gets blended into token A's output.

By the end of one attention step, every token's representation has absorbed a mixture of information from across the whole sequence — weighted by relevance.

---

## 5. The Attention Score Formula

The mathematical formula for one attention score is:

```
Attention score = softmax( (Q · K^T) / √d_k ) · V
```

Let's unpack every piece:

**Q** is the matrix of query vectors — one row per token.

**K** is the matrix of key vectors — one row per token.

**Q · K^T** is a dot product (a measure of alignment, from Stage 0). It produces a table of scores: one score for every pair of tokens. A high score means "these two tokens are strongly relevant to each other."

**√d_k** is the square root of the dimension of the key vectors (how many numbers are in each key). We divide by this to keep the numbers from getting very large. Without this scaling, the dot products can become so large that the softmax (the next step) pushes all probability mass to a single token, which hurts learning. Think of it as turning down the volume so all the signals stay audible.

**softmax(...)** converts the raw scores into probabilities that sum to 1. The tokens that scored highest get the most weight; the others fade into the background.

**· V** takes the weighted average of the value vectors using those probabilities. The result is a new vector for each token: a blend of information from across the sequence, weighted by relevance.

The computation is symmetric and runs over all pairs at once. That's what makes it parallelisable.

---

## 6. Multi-Head Attention

There's a problem with doing attention just once: a word might be relevant to its neighbour for *different reasons* simultaneously. In the sentence "The bank by the river flooded because it raised its interest rates," the word "bank" has grammatical relationships (subject of "raised"), semantic relationships (near "river"), and coreference relationships ("it" might point back to "bank"). A single attention pass tends to focus on one type of relationship at a time.

The solution is **multi-head attention**: run attention several times in parallel, each time with a different set of learned query/key/value matrices.

Each of these parallel runs is called a **head**. One head might specialise in grammatical structure. Another might track which nouns pronouns refer to. Another might group tokens by topic. They each develop their own "library catalogue" through training.

After all heads run independently, their outputs are concatenated and projected back to the model's standard vector size. The result: each token's new representation captures multiple kinds of relationships simultaneously.

GPT-3 uses 96 attention heads. Each head, in principle, learns to attend to a different kind of pattern. This is where the model's understanding of syntax, semantics, and context all develop in tandem.

For more depth on the different variants of attention that have evolved since 2017, see [[Multi-Head Attention]].

---

## 7. The Feed-Forward Layer

After the attention step updates each token's representation based on context from the whole sequence, each token passes through a **feed-forward layer** — a small neural network applied independently to each token's vector.

The structure is simple:
1. Multiply the token's vector by a large matrix (expanding it to a higher-dimensional space).
2. Apply a **nonlinearity** — a function that introduces the ability to represent complex, non-straight-line relationships. (Without this, stacking layers would be mathematically equivalent to having just one layer. The nonlinearity is what makes depth useful.)
3. Multiply by another matrix (projecting back to the standard size).

If the attention mechanism is where the model figures out *what context is relevant*, the feed-forward layer is where it *processes* that context. Research in mechanistic interpretability suggests that many factual associations the model has learned ("the capital of France is Paris") are stored in these feed-forward layers, not in the attention weights.

See [[Transformer Architecture]] for a full technical treatment.

---

## 8. Stacking Layers

One round of (attention + feed-forward) is one **layer**. A Transformer stacks many layers on top of each other.

Early layers might handle basic syntax — grouping related words, identifying grammatical roles. Middle layers integrate context more broadly. Later layers handle abstract semantic relationships, coreference, and reasoning.

By the time a token's representation has passed through all the layers, it has been refined dozens of times. Each pass adds new context. The representation of the word "bank" in the final layer is not a generic "bank" vector — it's a "bank-in-this-specific-sentence-about-rivers" vector, fully disambiguated.

To give a sense of scale:

| Model | Layers |
|-------|--------|
| Original Transformer (2017) | 6 |
| GPT-2 (2019) | 48 |
| GPT-3 (2020) | 96 |
| GPT-4 (2023) | ~120 (estimated) |

Each additional layer gives the model another opportunity to refine its representations. More layers generally means more capable — but also more expensive to run.

---

## 9. The Residual Stream

Here's a subtle but important design choice. At every layer, the new computation is **added** to the existing representation, rather than replacing it.

Formally: if the layer computes some transformation `f(x)`, the output is `x + f(x)`, not just `f(x)`.

This is called a **residual connection**.

Analogy: you're marking up a draft of an essay. Instead of rewriting each sentence from scratch, you write comments in the margin — additions, corrections, refinements — while keeping the original text visible. The essay evolves, but you can always see what it started from.

This matters for two practical reasons:

First, gradients (the error signals used to adjust the model during training) can flow backward through many layers without vanishing. Deep networks without residual connections are very hard to train — the error signal becomes too weak to update early layers.

Second, and more subtly, it means the model maintains a kind of **persistent state** that accumulates information as tokens pass through the layers. Researchers studying transformer internals (see [[Circuits Framework]]) find this useful: you can think of the residual stream as the "working memory" of the computation, with each layer writing small updates into it.

---

## 10. Positional Encoding

Here's a puzzle: the attention mechanism we've described treats all pairs of tokens equally. It computes dot products between every query and every key, but there's nothing in those computations that distinguishes "word 1 followed by word 2" from "word 2 followed by word 1." Attention is permutation-invariant.

But word order matters enormously. "The dog bit the man" and "The man bit the dog" have entirely different meanings.

The solution is **positional encoding**: before any computation begins, add a special vector to each token's representation that encodes its position in the sequence. Position 1 gets one kind of signal added, position 2 gets a slightly different signal, and so on.

The original Transformer (2017) used a fixed mathematical pattern of sine and cosine waves of different frequencies to generate these signals — no learning required. Modern models use learned positional encodings, or more sophisticated schemes like **Rotary Position Embedding (RoPE)**, which weaves position information into the query-key dot products rather than adding it to the tokens directly.

The effect is the same: the model now knows not just *what* each token is, but *where* it sits in the sequence.

For a full treatment, see [[Positional Encoding]].

---

## 11. Putting It All Together

Here is the complete picture of what happens when you pass a sentence through a Transformer:

1. **Tokenisation:** The sentence is split into tokens (roughly words or word-pieces) and each token is looked up in an embedding table to get a vector.

2. **Positional encoding:** A position signal is added to each token's vector, so the model knows the order.

3. **Layer 1:**
   - Multi-head attention: every token looks at every other token, computing weighted blends of values using query-key dot products. Multiple heads capture different kinds of relationships.
   - Residual connection: the attention output is added back to the original token vector.
   - Feed-forward layer: each token passes through a small neural network independently.
   - Residual connection: the feed-forward output is added back.

4. **Layers 2, 3, ... N:** Repeat step 3. Each layer refines the representations further.

5. **Final prediction:** The last layer's representations are fed to a prediction head — a final matrix multiplication that converts each token's vector into a probability distribution over the entire vocabulary. The model outputs the token with the highest probability as its next-word prediction.

The whole machine — from embedding table to final prediction — is trained end-to-end by showing it enormous amounts of text and adjusting every parameter slightly to make correct next-word predictions more probable. No human labels. No manually specified rules. Just patterns extracted from raw text, at scale.

---

## 12. What You Can Now Read

If you've followed this page, the following wiki articles are now accessible to you at a real level of understanding — not just as names, but as things you can actually engage with:

- [[Attention Mechanism]] — the full technical treatment of the core operation
- [[Multi-Head Attention]] — how parallel attention heads work and the modern variants (GQA, MLA)
- [[Positional Encoding]] — sinusoidal, RoPE, ALiBi — how position is injected
- [[Transformer Architecture]] — the full architectural diagram and its components
- [[vaswani-attention-2017]] — the original 2017 paper; you can now read the abstract and the core sections meaningfully
- [[Flash Attention]] — a crucial engineering improvement that makes attention much faster
- [[BERT]] — Google's 2018 model that took the Transformer's encoder and pre-trained it bidirectionally; if GPT reads left-to-right, BERT reads both directions at once. Important historically and for understanding the encoder/decoder split.

The next stage — [[Primer: Stage 3 — Scale and Training]] — explains how models like GPT-3 and Llama are trained, why bigger reliably gets better, and how you can adapt a large model to a specific task without retraining it from scratch.

---

## Before Moving On, You Should Understand...

Work through this checklist before reading Stage 3. If any item is unclear, reread the relevant section.

- [ ] **The prediction task:** A language model's job is to assign probabilities to possible next tokens. Given what comes before, what comes next?

- [ ] **Why RNNs had trouble:** Sequential processing created an information bottleneck (fixed-size memory) and prevented parallelisation.

- [ ] **What attention does:** Every token looks at every other token and decides how relevant they are to each other. No information has to survive a long sequential journey.

- [ ] **Queries, keys, and values:** Every token simultaneously asks a question (query), advertises its contents (key), and offers information to share (value). Attention is the process of matching questions to keys and blending the corresponding values.

- [ ] **The attention formula:** `softmax(QK^T / √d_k) · V`. You should be able to say what each piece does in plain English.

- [ ] **Why we divide by √d_k:** To prevent dot products from getting so large that softmax collapses to a single token.

- [ ] **Multi-head attention:** Running attention several times in parallel, each time potentially learning a different type of relationship (syntactic, semantic, coreference, etc.).

- [ ] **The feed-forward layer:** A small neural network applied to each token independently after attention. Stores much of the model's factual knowledge.

- [ ] **Residual connections:** Each layer adds its computation to the existing representation rather than replacing it. Enables deep networks to train.

- [ ] **Positional encoding:** Attention is order-blind by default. Positional encoding injects sequence order by adding a position-dependent signal to each token's vector.

- [ ] **Layer stacking:** A Transformer is many repetitions of (attention + feed-forward). Early layers handle local syntax; later layers handle abstract reasoning.

---

## Sources

- [[vaswani-attention-2017]] — Vaswani et al. (2017). The original paper. All core architectural concepts in this page originate here.
- [[elhage-framework-2021]] — Elhage et al. (2021). The residual stream framing and QK/OV decomposition.
- [[amidi-transformers-study-guide]] — Amidi & Amidi. Visual reference for attention mechanics.
- [[kamath-llms-deep-dive-2024]] — Kamath et al. Textbook treatment of the full architecture.
