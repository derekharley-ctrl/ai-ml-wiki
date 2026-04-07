---
title: "Mechanistic Interpretability"
type: concept
tags: [interpretability, circuits, reverse-engineering, safety, transformers]
created: 2026-04-07
updated: 2026-04-07
sources: [elhage-framework-2021, elhage-superposition-2022, olah-zoom-in-2020, olsson-induction-heads-2022]
related: [[Transformer Architecture]], [[Attention Mechanism]], [[Superposition]], [[Circuits Framework]], [[Induction Heads]], [[Alignment]], [[Anthropic]]
status: current
---

## Summary

Mechanistic interpretability is an approach to AI interpretability that attempts to reverse-engineer the detailed computations performed by neural networks — finding the actual algorithms encoded in weights rather than producing post-hoc explanations. The analogy is to reverse-engineering compiled binary code back into human-readable source: the goal is a complete, mechanistic account of what the model is doing and why. This distinguishes it from behavioral interpretability (studying input-output correlations) and attribution methods (saliency maps, attention visualization). The field originates from the Distill Circuits project on vision models (Olah et al., 2020) and was extended to transformers by Anthropic's Transformer Circuits Thread beginning in 2021.

## Key Points

- **Reverse engineering, not explanation**: The target is a complete mechanistic account of computation, not a summary or approximation.
- **Three core claims** (from "Zoom In"): (1) Features are the fundamental unit — directions in activation space that correspond to understandable concepts. (2) Features connect via circuits — interpretable computational subgraphs that implement meaningful algorithms. (3) Universality — analogous features and circuits form reliably across different models and tasks.
- **The residual stream is central**: All components of a transformer communicate by reading from and writing to different subspaces of the residual stream. Understanding what lives in which subspace is a core technical challenge.
- **Superposition is a fundamental obstacle**: Models represent more features than they have dimensions by encoding features as near-orthogonal directions. This creates polysemantic neurons — the primary challenge for circuit-level analysis.
- **Induction heads** are the canonical example of a successfully reverse-engineered circuit: a two-head composition implementing pattern completion, shown to be the primary source of in-context learning.
- **Safety motivation**: If models can be fully reverse-engineered, their failure modes and dangerous capabilities could be identified systematically rather than discovered empirically post-deployment.
- **Scalability is unsolved**: Current mechanistic understanding is essentially limited to attention-only toy models. MLP layers, large residual streams in superposition, and hundreds of layers remain largely opaque.

## Detail

### Why Mechanistic Interpretability

Neural networks — especially large language models — routinely exhibit surprising and sometimes dangerous behaviors that even their creators discover only after deployment. Standard interpretability methods (attention visualization, saliency maps, probing classifiers) give correlational evidence but not mechanistic explanations. Mechanistic interpretability targets the underlying causal structure: what computation is actually being performed, and by which components.

The safety case is direct: if you can reverse-engineer a model's weights into human-readable algorithms, you can in principle identify safety-relevant circuits (deception, reward hacking, dangerous knowledge retrieval) before deployment, rather than discovering them from model outputs.

### The Research Program

The field proceeds in layers of increasing complexity:

1. **Feature identification**: What directions in activation space correspond to meaningful concepts? (curve detectors, dog-head detectors, token-type directions, etc.)
2. **Circuit tracing**: Which weights connect which features? What algorithm do those connections implement?
3. **Universality verification**: Does the same feature / circuit appear across different model families?
4. **Scaling to full models**: Extending results from toy attention-only models to frontier-scale models with MLP layers, layer norm, and billions of parameters.

Current progress is concentrated at steps 1–2 for small models. Steps 3–4 are active research frontiers.

### Key Empirical Findings

**From vision (Distill Circuits, 2020)**:
- Curve detectors, high-low frequency detectors, and pose-invariant object detectors exist as interpretable features in InceptionV1.
- Circuits between them implement meaningful algorithms: curve detectors are assembled from tangent-curve detectors; dog head detectors implement "unioning over cases" (left-facing / right-facing maintained as separate pathways until merged into an invariant detector).
- Polysemantic neurons exist (one neuron responding to cat faces, car fronts, and cat legs) — and are *deliberate*: the model takes a pure car feature and spreads it across polysemantic neurons to conserve neuron capacity. This is superposition.
- Universality: curve detectors appear in AlexNet, InceptionV1, InceptionV3, VGG19, and ResNets.

**From transformers (Transformer Circuits Thread, 2021–2022)**:
- Zero-layer transformers learn bigram statistics; one-layer attention-only models learn skip-trigrams (sequences of form [A…BC]); two-layer models can compose attention heads to implement much richer algorithms.
- The QK ("query-key") circuit and OV ("output-value") circuit of each attention head are separable: QK determines what the head attends to; OV determines what information gets moved and how it affects output logits. These can be analyzed independently.
- The residual stream has no privileged basis (it can be rotated without changing model behavior), but the enormous linear structure of transformers allows "virtual weights" — products of output weights of one layer with input weights of another — to be computed and analyzed directly.
- **Induction heads** are the most important discovered circuit: implemented by a "previous token head" in layer 1 feeding information to an "induction head" in layer 2 that searches for previous occurrences of the current token and attends to the token that followed it. This circuit implements the [A][B]…[A]→[B] pattern and accounts for the majority of in-context learning in small attention-only models, with suggestive evidence extending to large models.

### The Circuits Framework

Olah et al. (2020) and Elhage et al. (2021) converge on a common framework:

**Features** are directions in the vector space of layer activations. A feature is a property of the input (a curve, a word type, a syntactic role) represented as a linear combination of neurons. Features that align with individual neuron basis directions are "monosemantic" and easy to study; those spread across many neurons are "polysemantic" and arise from superposition.

**Circuits** are computational subgraphs: a set of features and the weighted connections between them that implement a meaningful algorithm. A circuit can be as small as two neurons or span multiple layers. The weights in a circuit are literally interpretable as the parameters of an algorithm.

**Universality** is the claim that analogous circuits form across models trained on similar data. Evidence is currently anecdotal but promising: the same curve detectors appear in multiple architectures, and induction heads appear in every transformer with at least two layers.

### Major Challenges

- **Superposition**: Most neurons in large models are polysemantic. This is not noise — it is a systematic compression strategy. Mechanistic analysis requires either finding the right basis (feature directions, not neuron directions) or resolving polysemanticity directly. [[Superposition]] has been demonstrated conclusively in toy models (Elhage et al. 2022) and is hypothesized to be pervasive in large models.
- **MLP layers**: Attention-only models are mathematically tractable (largely linear except for attention softmax). MLP layers introduce dense non-linearities that are much harder to decompose. Current mechanistic interpretability has much less traction on MLPs than on attention heads.
- **Scale**: The combination of hundreds of layers, billions of parameters, and information-dense superposition in residual streams makes direct circuit tracing increasingly difficult in frontier models.
- **Ground truth**: There is no oracle for whether an interpretation is correct. Mechanistic interpretability relies on converging lines of evidence (feature visualization, dataset examples, synthetic examples, circuit analysis, ablation, handwritten reimplementation) rather than a single dispositive test.

## Connections

- [[Circuits Framework]] — The technical formalism: QK/OV decomposition, virtual weights, residual stream subspaces, path expansion.
- [[Superposition]] — The core obstacle: models represent exponentially many features in polynomial dimensions by exploiting near-orthogonality. Understanding superposition is necessary for systematic progress.
- [[Induction Heads]] — The canonical successfully reverse-engineered transformer circuit; primary mechanism for in-context learning.
- [[Attention Mechanism]] — The object of analysis for transformer mechanistic interpretability; its additive, largely-linear structure makes it amenable to decomposition.
- [[Transformer Architecture]] — The target architecture; the residual stream's deeply linear structure is what makes virtual weights and path expansion work.
- [[Alignment]] — The primary safety motivation: if mechanistic interpretability succeeds, it would enable systematic identification of dangerous circuits before deployment.
- [[Anthropic]] — Primary institutional home of the Transformer Circuits Thread; Chris Olah (previously OpenAI) leads the research direction.

## Open Questions

- Does the induction head result — that a specific identifiable circuit is responsible for a major capability — generalize to other capabilities in large models?
- Can superposition be "resolved" — either by training models to avoid it or by finding the right basis in which to analyze it? (Sparse autoencoders trained on activations are a leading approach as of 2024–2025.)
- How much of a large model's computation happens in attention heads versus MLP layers? Are MLP layers amenable to circuit-level analysis at all?
- Is universality a deep truth about representation learning, or an artifact of shared training data and architectures?
- Can mechanistic interpretability scale to inform safety decisions about frontier models, or will it always lag deployment by years?
- What is the right notion of "feature" in a model with massive superposition? The "neurons in sufficiently large models" definition is circular; better definitions are an open problem.

## Sources

- `olah-zoom-in-2020` — Olah et al. (2020). "Zoom In: An Introduction to Circuits." Distill.
- `elhage-framework-2021` — Elhage et al. (2021). "A Mathematical Framework for Transformer Circuits." Transformer Circuits Thread.
- `elhage-superposition-2022` — Elhage et al. (2022). "Toy Models of Superposition." Transformer Circuits Thread.
- `olsson-induction-heads-2022` — Olsson et al. (2022). "In-context Learning and Induction Heads." Transformer Circuits Thread / arXiv:2209.11895.
