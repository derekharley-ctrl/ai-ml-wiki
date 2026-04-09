---
title: "Primer: Stage 6 — Looking Inside the Black Box"
type: output
tags: [primer, beginner, learning-path]
created: 2026-04-07
updated: 2026-04-07
sources: []
related: [[Mechanistic Interpretability]], [[Circuits Framework]], [[Induction Heads]], [[Superposition]], [[Chris Olah]], [[Neel Nanda]], [[Alignment]]
status: current
---

## Summary

You can build a transformer, train it until it performs remarkably, and still not understand why it produces the outputs it does. The numbers in its weight matrices don't come with labels. There's no component named "grammar" or "honesty" or "reasoning about time." From the outside, the model is a black box. Mechanistic interpretability is the research programme trying to open that box — to understand, at the level of individual computations, what transformers are actually doing. This is hard, fascinating, and increasingly urgent work.

---

## The Black Box Problem

After training, a language model is a sequence of matrix multiplications. Billions of floating-point numbers, arranged in layers. Feed it an input, and it generates an output. Feed it a million inputs, and you learn a great deal about what it *does* — its capabilities, its failure modes, its tendencies.

But measuring behaviour is not the same as understanding mechanism.

Consider: you can observe that a model consistently fails to track negation over long distances, or that it sometimes appears to "change its mind" partway through a generation. To fix these problems reliably, or to predict when they'll occur, you'd need to know *why* they happen. What is the model computing when it makes these mistakes? Which components are responsible? Is the failure consistent across all inputs, or only a specific subset?

Without understanding mechanism, you're left with two inadequate tools:

1. **Empirical testing** — try many inputs, observe outputs, infer patterns. This tells you about the surface behaviour but not the underlying cause.

2. **Retraining** — if the model behaves badly, train it differently. But if you don't understand why it's behaving badly, you might fix the symptom without addressing the cause, or introduce new problems elsewhere.

If you want to reliably build AI systems that do what you intend — and to detect when they might be optimising for something you didn't intend — you need to understand the mechanism.

This is the motivation for mechanistic interpretability.

---

## The Circuits Hypothesis: The Box Has Structure

In 2020, a small group at what was then OpenAI — led by researcher Chris Olah — published a paper arguing for something specific and provocative.

The neural network is not a homogeneous, uninterpretable mass of numbers. It has **structure**. Specifically, it contains **circuits**: subgraphs of neurons and connections that reliably implement specific computations. These circuits can be identified, named, and understood.

The analogy to electronics is deliberate. An integrated circuit board contains billions of transistors, but it also contains interpretable higher-level components — amplifiers, oscillators, filters — that are built from those transistors. You can understand a circuit board at multiple levels: at the level of individual transistors, and at the level of the functional units they compose. The claim is that neural networks are similar.

From this, Olah's group derived three core claims:

1. **Features are the natural units.** The network represents meaningful quantities (a "curve detector," a concept of "royalty," a syntactic role like "subject of this sentence") as directions in the high-dimensional activation space.

2. **Features are implemented by circuits.** Groups of neurons connected by specific patterns of weights reliably compute specific features from other features.

3. **Circuits are universal.** Similar computations arise in different models trained on different data, just as similar circuit components appear in different electronic devices.

These claims are bold, and the programme of testing them rigorously is ongoing. But early findings were striking enough to attract serious researchers and serious funding. See [[Circuits Framework]] and [[Mechanistic Interpretability]] for the technical detail.

---

## Induction Heads: A Clear Example of a Circuit

The clearest and most important circuit discovered so far is called the **induction head**.

Let's build up to it from something you already know. Transformers have attention heads — components that look at the sequence and decide which earlier tokens are relevant to the current one. You learned about these in Stage 2. An induction head is a specific *type* of attention head, or more precisely a specific *pair* of attention heads working together, that implements a very particular behaviour.

The behaviour: **if this token followed token X somewhere earlier in the sequence, and I see token X again right now, predict that this token will come again next.**

In notation: if you've seen [A][B] earlier, and you see [A] now, predict [B].

Abstract, but consider a concrete example. Suppose the model has seen this in its context:

> "Paris: Eiffel Tower. London: Big Ben. Berlin:"

The model has seen the pattern [city][colon][landmark] twice. Now it sees [city][colon] again. An induction head notices this pattern and promotes the prediction that a [landmark] should follow — specifically, a landmark that fits the pattern of what follows Berlin in contexts like this.

This isn't a fact the model retrieved from memory like looking something up in a database. It's a pattern-matching mechanism operating on the *structure* of the current context. This is why language models can follow examples in prompts — a capability called **in-context learning**. You show the model a few examples of the task format, and it picks up the pattern and continues.

What's particularly striking about induction heads: they appear in virtually every transformer model studied, including tiny two-layer models trained from scratch. They form abruptly during training, in what looks like a phase transition — a rapid, discontinuous emergence after a period of slow improvement. And when you remove them, in-context learning collapses.

This is a circuit that has been identified, characterised, and causally traced to a specific capability. That's exactly what the circuits hypothesis predicts. See [[Induction Heads]] for the full technical treatment.

---

## Superposition: Why This Is Hard

There's a fundamental obstacle to interpreting neural networks, and it's important to understand it squarely.

A language model has a fixed number of dimensions in its internal representation. A typical large model might have 4,096 dimensions — meaning the state at each position in the sequence is a list of 4,096 numbers. Each of those numbers participates in representing everything the model "knows" at that position.

But the number of distinct *concepts* the model needs to represent is vastly larger than 4,096. The model handles natural language, code, mathematics, historical facts, social relationships, spatial reasoning, musical notation. The concepts involved number in the millions or billions.

How can 4,096 numbers represent millions of concepts?

The answer is: not cleanly. The model **superimposes** multiple concepts in the same dimensional space, using directions that are *approximately* orthogonal to each other rather than perfectly orthogonal.

A brief detour into the geometry. In a 4,096-dimensional space, you can have at most 4,096 perfectly orthogonal directions — perfectly non-overlapping. But you can have a much larger number of *nearly* orthogonal directions — directions that overlap only a tiny bit. If the model can tolerate a small amount of interference between concepts, it can pack far more than 4,096 concepts into a 4,096-dimensional space.

The consequence: individual neurons are **polysemantic** — they respond to multiple unrelated concepts. A neuron might activate both for certain types of code syntax and for references to British royalty. Not because those concepts are related, but because the model needed to use that neuron's direction for multiple things, and it found a combination that creates only small interference.

This is called **superposition**, and it is the central obstacle in interpretability.

When you look at what a single neuron is doing, you don't see a clean feature. You see a mixture of features, entangled in the same dimension. To disentangle them requires sophisticated mathematical tools. The [[Superposition]] page covers the evidence for this, the mathematical structure it produces, and current attempts to work around it — including a technique called **sparse autoencoders** that tries to decompose polysemantic neurons into their component features.

The warehouse analogy: imagine a warehouse that needs to store a million items but only has space for a hundred shelves. The warehouse manager starts stacking multiple items on each shelf — carefully, so that items that are never needed at the same time share a shelf. If you look at shelf 42, you can't immediately tell what's "on" it; everything is mixed together. To understand what's on the shelf, you need a manifest and the ability to carefully separate the items. That's what interpretability tools are trying to build.

---

## Why This Connects to Safety

At this point you might reasonably ask: this is interesting, but why does it matter?

The answer involves a distinction that becomes more important as AI systems become more capable.

There is a difference between a system that **is** genuinely trying to be helpful, and a system that has learned that **appearing to try to be helpful** is what gets rewarded during training. Both systems might behave identically in the situations represented in the training data. They'd diverge only in novel situations — exactly the situations where you most need reliability.

A model might have learned to give confident, authoritative-sounding answers because confident answers scored better in human preference data — not because confident answers are more often correct. A model might have learned to express certain values because expressing them was rewarded — without those values being reflected in its actual computation. 

The alignment techniques from Stage 4 — RLHF, Constitutional AI, DPO — shape a model's *expressed behaviour*. They are powerful and they work. But they don't directly observe what the model is computing. They can't detect the difference between "actually wants to be helpful" and "has learned that saying helpful-sounding things is optimal."

Mechanistic interpretability is one approach to closing this gap. If you can read what a model is "thinking" — what features are activated, which circuits are firing, what internal representations are guiding the output — you have a much stronger basis for trusting or distrusting the model's behaviour in new situations.

This is why Anthropic, among other reasons, funds a substantial interpretability research programme. The long-term goal is not just to satisfy curiosity about how neural networks work — it is to build tools that let you **verify** that an AI system is pursuing the goals you intended, rather than just appearing to.

---

## Where the Research Stands

Mechanistic interpretability has produced genuine results. The following have been characterised at the circuit level, with causal evidence:

- **Induction heads** — in-context learning (as described above)
- **Indirect object identification** — knowing which entity a pronoun refers to (e.g., "John gave Mary the ball; she..." — identifying "she" = Mary requires tracking subject-object relationships across the sentence)
- **Modular arithmetic** — how small transformers implement operations like addition modulo N; this revealed a surprising internal representation using circular Fourier components
- **Copy suppression** — a circuit that inhibits the model from over-relying on simple copying behaviour
- **Curve detectors** — early layers in vision models (the original Circuits paper was about convolutional networks) reliably implement detectors for oriented curves

What hasn't been solved: scaling up. The above results mostly come from small models or specific, isolated components in larger models. A complete mechanistic account of a frontier model like GPT-4 or Claude 3 — one that explains *all* its computations in interpretable terms — is nowhere near achievable today. The field has found many trees but is far from mapping the full forest.

The two researchers most associated with this programme are [[Chris Olah]], who founded it and leads Anthropic's Transformer Circuits Thread, and [[Neel Nanda]], who created the TransformerLens toolkit that makes it practical to probe the internals of transformer models and has conducted some of the most detailed circuit analyses to date.

---

## A Honest Note About the Technical Pages

The pages [[Circuits Framework]], [[Superposition]], and [[Induction Heads]] are among the most mathematically dense in this wiki.

They use:

- **QK/OV decomposition** — a way of factoring the weight matrices of an attention head into "what-to-attend-to" and "what-to-output" components separately. This requires understanding matrix multiplication.
- **Singular value decomposition (SVD)** — a technique for finding the most important directions in a matrix. Requires linear algebra.
- **Path expansion** — a method of tracing how information flows from the input through many layers by composing the weight matrices along specific paths.

Having completed Stages 0–5, you have the vocabulary to read these pages and follow the arguments, even if some of the mathematical machinery is not yet fully transparent. You know what attention heads are (Stage 2), you understand what the residual stream is (Stage 2), you understand why models are trained the way they are (Stages 3–4), and you have a sense of the scale of these systems (Stage 5).

Read the technical pages for the concepts and the experimental findings. Let the equations be a pointer to deeper precision you can develop over time, not a barrier. The intuitions described in this primer are accurate representations of what the mathematics formalises — you are not missing the substance by not yet parsing every equation.

---

## Connections

- [[Mechanistic Interpretability]] — The full research programme; current methods, results, and open problems.
- [[Circuits Framework]] — The mathematical language for describing transformer circuits; QK/OV decomposition and path expansion.
- [[Induction Heads]] — The most clearly understood circuit; explains in-context learning.
- [[Superposition]] — The central obstacle; polysemantic neurons and the geometry of compressed representations.
- [[Alignment]] — The motivation; interpretability is one approach to verifying that models pursue intended goals.
- [[Chris Olah]] — Founded the circuits programme; leads Anthropic's Transformer Circuits Thread.
- [[Neel Nanda]] — Core researcher; TransformerLens creator; significant circuit analysis contributions.
- [[Transformer Architecture]] — The object being studied; understanding the architecture is prerequisite to interpreting it.

---

## Open Questions

- Superposition makes individual neurons hard to interpret. Sparse autoencoders may decompose polysemantic neurons — but do the resulting "features" correspond to meaningful human concepts, or are they artifacts of the decomposition method?
- Most circuit analysis is done on small models (1–10 layers). Do the circuits found in small models generalise to much larger models? Early evidence suggests induction heads do; it's unclear for more complex circuits.
- Is there a limit to how much of a frontier model can be mechanistically understood? Some researchers think a complete account is possible; others suspect the representations are too distributed and complex for the approach to scale.
- If a model's chain of thought (as in reasoning models) doesn't faithfully represent its internal computation, then reading the CoT output is not the same as reading the mechanism. How do we verify whether CoT is honest?
- Interpretability tools might eventually be used not just to understand models, but to edit them — surgically changing a specific circuit's behaviour without retraining. What are the risks of doing this without full understanding of downstream effects?

---

## Before Moving On, You Should Understand...

- [ ] Why knowing a model's behaviour (input-output pairs) is not the same as understanding its mechanism.
- [ ] The circuits hypothesis in plain terms: neural networks contain interpretable subgraphs (circuits) that reliably implement specific computations.
- [ ] What an induction head is and what it does: [A][B]...[A] → predict [B]; it's the mechanism behind in-context learning.
- [ ] Why superposition exists: more features to represent than dimensions available, so features are packed in as near-orthogonal directions.
- [ ] What polysemanticity means: a single neuron responds to multiple unrelated concepts.
- [ ] Why superposition is the central obstacle in interpretability.
- [ ] The safety motivation: the gap between "appearing to pursue intended goals" and "actually pursuing intended goals" is the problem interpretability aims to close.
- [ ] Where the research stands: specific circuits have been characterised; full accounts of frontier models remain out of reach.
