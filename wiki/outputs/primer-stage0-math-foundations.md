---
title: "Primer: Stage 0 — Math Foundations"
type: output
tags: [primer, beginner, learning-path]
created: 2026-04-07
updated: 2026-04-07
sources: []
related: [[Linear Algebra Foundations]], [[Transformer Architecture]], [[Attention Mechanism]], [[Embeddings]]
status: current
---

## Summary

Before diving into how AI systems work, you need one specific mathematical language: **linear algebra** — the study of vectors and matrices. This page tells you exactly what that means, why it matters more than calculus for understanding AI, and how to learn it efficiently.

---

## Why Math at All?

Here's the good news: you do not need to become a mathematician.

You do not need to prove theorems, pass exams, or fill notebooks with equations. What you need is something much more modest — you need to learn *one specific dialect* of mathematics well enough to read what the technical pages in this wiki are saying.

Think of it like travelling to France. You don't need to become fluent in French to enjoy a trip to Paris. But learning to read a menu, ask for directions, and understand a basic conversation makes the difference between feeling completely lost and actually getting something out of the experience. That's the level we're aiming for here.

The mathematical "French" of AI is **linear algebra** — specifically, vectors, matrices, and a single operation called the dot product. Once you can picture these three things, a huge portion of AI/ML opens up. You can read about transformers, embeddings, attention mechanisms, and neural network architectures without hitting a wall every second paragraph.

Everything else — calculus, probability theory, information theory — can come later, piece by piece, as you need it. But linear algebra first.

---

## What Is a Vector?

Start with the simplest version: a vector is an **arrow**.

Draw a dot on a piece of paper. Now draw an arrow pointing from that dot toward the upper-right corner of the page. That arrow has two properties: a **direction** (upper-right) and a **length** (how far it goes). That's a 2-dimensional vector.

You can describe that arrow using two numbers — say, `[3, 4]`. The first number says "move 3 units to the right," the second says "move 4 units up." Those two numbers *are* the vector. The arrow is just a visual way of thinking about it.

Now here's the leap into AI: **vectors don't have to be 2-dimensional**. They can have 3, 100, or 512 numbers. The rules stay exactly the same — each number is just a coordinate along a different "dimension" — but you can no longer draw the arrow on paper. That's fine. You don't need to visualise it. The math works the same way regardless.

In AI, **words are represented as vectors**. When a language model processes the word "king," it doesn't see the letters K-I-N-G. It sees something like:

```
[0.3, -1.2, 0.8, 0.1, -0.4, ..., 0.7]
```

That's a list of 512 numbers (or 768, or 1024, depending on the model). Each number is a coordinate in a 512-dimensional space. The word "queen" might look like:

```
[0.3, -1.1, 0.7, 0.2, -0.3, ..., 0.6]
```

Notice how similar they are? That similarity is *meaning*. Words that mean similar things end up with similar vectors — similar arrows, pointing in roughly the same direction in that high-dimensional space.

These word-vectors are called **embeddings**, and they're the foundation of how language models understand language. The wiki page [[Embeddings]] goes much deeper on this once you're ready.

---

## What Is a Matrix?

If a vector is a point in space (or an arrow pointing to it), a **matrix is a machine that moves points around**.

A matrix is a grid of numbers — rows and columns, like a spreadsheet. When you multiply a vector by a matrix, the vector gets transformed: rotated, stretched, squished, or some combination of all three. The point moves to a new location.

Here's a concrete example. Suppose you have a vector representing the word "run." You multiply it by a particular matrix, and you get a new vector. That new vector might now be positioned closer to "sprint" and "dash" and further from "walk" and "stroll." The matrix has *transformed* the word's location in meaning-space.

This is what happens inside a neural network thousands of times as it processes text. Vectors representing words or concepts get transformed by matrices — layer after layer — until the final output vector represents the model's answer. Every "weight" in a language model is a number inside one of these matrices.

The key intuition is: **matrices are transformations, not just tables of numbers**. They take meaning (represented as a vector) and reshape it into a new form of meaning.

---

## The Dot Product — The Most Important Operation in All of AI

If you learn only one mathematical operation from this primer, make it the **dot product**.

Here's how it works. Take two vectors of the same length — say, two lists of three numbers each:

```
Vector A: [1, 2, 3]
Vector B: [4, 5, 6]
```

Multiply them together, component by component:

```
1×4 = 4
2×5 = 10
3×6 = 18
```

Now add up all the results:

```
4 + 10 + 18 = 32
```

That single number — 32 — is the dot product of A and B.

Simple calculation. Extraordinary consequence.

**What the dot product measures is similarity of direction.** If two vectors point in the same direction, their dot product is large and positive. If they're perpendicular (completely unrelated), the dot product is zero. If they point in opposite directions, the dot product is negative.

Translate this into AI terms: if two word vectors have a high dot product, the words are semantically related — they mean similar things, or one often follows the other. If the dot product is near zero, the words are unrelated.

Now here's why this matters so much: **the entire attention mechanism in transformer models — the core of GPT, Claude, Gemini, and every modern AI system — is built on dot products**.

When a transformer reads the sentence "The animal didn't cross the street because it was too tired," it needs to figure out what "it" refers to. "Animal" or "street"? The model computes dot products between the vector for "it" and the vectors for every other word in the sentence. "Animal" gets a high dot product with "it" (because animals get tired; streets don't). That high score causes the model to pay more "attention" to "animal" when interpreting "it."

That's the attention mechanism in a single sentence. The full technical treatment is in [[Attention Mechanism]], but you now have the intuition for it — and that intuition is entirely built on the dot product.

---

## What to Learn, and In What Order

**The resource:** 3Blue1Brown's "Essence of Linear Algebra" series on YouTube.

It's free. It's 16 short videos, most between 8 and 15 minutes. The visual explanations are genuinely the best introduction to linear algebra that exists — better than most university textbooks, and significantly more useful for AI/ML than the typical college course, which spends weeks on topics irrelevant to what you're doing here.

**Recommended viewing order for AI/ML:**

| Video | Chapter | What you'll understand after |
|-------|---------|------------------------------|
| 1 | Vectors: what even are they? | What vectors are; the arrow intuition |
| 2 | Linear combinations, span, and basis vectors | How vectors relate to each other |
| 3 | Linear transformations and matrices | What matrices *do* |
| 4 | Matrix multiplication as composition | Why matrix multiplication works the way it does |
| 8 | Nonsquare matrices as transformations between dimensions | Why models can map 512D vectors to 768D vectors |
| 9 | Dot products and duality | The dot product — watch this one twice |
| 13 | Change of basis | How models move between representation spaces |
| 14 | Eigenvectors and eigenvalues | Optional, but helpful for understanding attention heads |
| 16 | Abstract vector spaces | The general framework everything sits inside |

**Chapters you can skip for now:** 5, 6, 7 (determinants and cross products), 10, 11, 12 (decompositions), 15 (change of basis part 2 — covered in 13).

Total viewing time at normal speed: roughly 5–8 hours. If you take notes, budget 10–12 hours including pauses and re-watches.

Watch chapters 1–4 in a single sitting if you can. The ideas build on each other quickly, and stopping in the middle is like pausing a film halfway through an action sequence.

---

## What to Skip for Now: Calculus

You will eventually encounter calculus in AI/ML — it governs how models are trained. The process of training a neural network (adjusting billions of numbers to make the model's outputs more accurate) relies on a technique called **backpropagation**, which is built on calculus.

But here's the key distinction:

- **Calculus** tells you how to *train* a model — how to adjust its weights so it gets better.
- **Linear algebra** tells you what a *trained* model *does* when you use it — how it processes your input and produces an output.

If your goal is to understand AI systems — to read technical pages about transformers, attention, embeddings, and language models — linear algebra gets you much further much faster. Calculus will matter more if you later want to understand training dynamics, optimizers, and loss functions (all covered in the wiki, but further down the learning path).

The wiki pages [[Transformer Architecture]], [[Attention Mechanism]], and [[Embeddings]] are all substantially accessible once you have the linear algebra foundation. None of them require calculus to understand at the conceptual level.

---

## Where This Math Lives in the Wiki

Once you've watched the 3Blue1Brown series, the wiki page [[Linear Algebra Foundations]] maps each mathematical concept directly to its counterpart in transformer architectures. It's a bridge document — pure math on one side, specific AI applications on the other.

From there, [[Embeddings]] shows exactly how words become vectors and why the geometry of those vectors carries meaning. [[Attention Mechanism]] shows how dot products power the core operation of all modern language models. [[Transformer Architecture]] shows how everything fits together into the complete system.

---

## Before Moving On, You Should Understand...

Work through this checklist before moving to Stage 1 (History) or any technical wiki pages.

- [ ] A vector is a list of numbers, and each number is a coordinate in some space — you don't need to visualise high-dimensional spaces, you just need to accept that the rules scale up.
- [ ] A matrix is a transformation: it takes a vector and moves it to a new location in space.
- [ ] The dot product multiplies two vectors component by component and sums the results, producing a single number that measures how much the vectors "agree."
- [ ] High dot product = similar direction = related meaning. Near-zero dot product = unrelated. Negative dot product = opposing.
- [ ] Words in a language model are represented as vectors (called embeddings), and similar words have similar vectors.
- [ ] The attention mechanism in transformers is built on dot products — a word "attends" to other words based on how high their dot products are.
- [ ] You know the recommended viewing order for 3Blue1Brown's linear algebra series and have watched at least chapters 1–4.
- [ ] You understand *why* linear algebra is more immediately useful for understanding AI than calculus, and you know calculus will come later.
