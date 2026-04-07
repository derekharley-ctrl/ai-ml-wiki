---
title: "Zoom In: An Introduction to Circuits"
type: paper
tags: [interpretability, circuits, features, universality, vision-models, polysemanticity]
created: 2026-04-07
updated: 2026-04-07
sources: [olah-zoom-in-2020]
related: [[Mechanistic Interpretability]], [[Circuits Framework]], [[Superposition]], [[Induction Heads]]
status: current
---

## Summary

Olah, Cammarata, Schubert, Goh, Petrov, and Carter (OpenAI, March 2020) introduce the "circuits" research program for mechanistic interpretability of neural networks. The paper proposes three speculative claims — features are the fundamental unit (directions in activation space), features connect via interpretable circuits, and analogous circuits form universally across models — and provides early evidence from InceptionV1 (a vision model). Key findings include: curve detectors are fully analyzable circuits assembled from tangent curves; a dog head detection circuit implements "unioning over cases" across four layers; a "cars in superposition" circuit reveals that polysemantic neurons are deliberate, not incidental. The paper is the founding document of the circuits interpretability program.

## Key Points

- **Three claims as organizing framework**: (1) Features are directions in activation space; (2) Features are connected by weights forming circuits — interpretable computational subgraphs; (3) Universality — analogous features and circuits form across different models and tasks.
- **Curve detectors are real and analyzable**: Found in every non-trivial vision model examined; seven distinct arguments establish they are genuine curve detectors (feature visualization, dataset examples, synthetic examples, joint tuning, circuit implementation, circuit use by downstream clients, handwritten reimplementation).
- **Circuits can be read from weights**: The curve detection circuit shows positive weights arranged in the shape of a curve — literally readable as an algorithm. Curve detectors in the same orientation excite; opposing orientations inhibit.
- **Unioning over cases**: The dog head detection circuit maintains separate left-facing and right-facing pathways across three layers, with each pathway inhibiting the other (implementing XOR-like contrast), before merging into pose-invariant detectors. Gradient descent learned to do this rather than using a simpler but less sharp approach.
- **Superposition is deliberate**: The "cars in superposition" circuit takes a pure car feature and distributes it across polysemantic neurons — the model chose to do this to conserve neuron capacity for more important features. Superposition is not accidental; it is a compression strategy.
- **Circuit motifs recur**: Equivariance (rotating weights implement rotating features), unioning over cases, and superposition are repeating abstract patterns across many circuits — understanding motifs may be more important than understanding individual circuits.
- **Universality is suggested but not proven**: Curve detectors appear in AlexNet, InceptionV1, InceptionV3, VGG19, models trained on Places365 — but full comparative characterization has not been done.

## Detail

### Motivation: Science Zooming In

The paper opens with the analogy to historical scientific transitions: microscopes enabled cellular biology; X-ray crystallography enabled molecular biology. Each was a shift from explaining macroscopic behavior to identifying the microscopic units (cells, molecules) and studying them directly.

The circuits program asks: can neural network interpretability undergo a similar "zooming in"? Rather than explaining an entire model's behavior with a simple summary, what if we treated individual neurons and individual weights as worthy of serious study? What kind of picture would emerge?

The answer from thousands of hours of investigation: surprising tractability. Networks are understandable at the neuron and weight level, far more so than expected.

### Claim 1: Features

Features are the fundamental unit of neural networks, corresponding to directions in activation space. A feature is a property of the input (curve, dog head, car) represented as a linear combination of neurons. Often features align with individual neurons (monosemantic neurons), making them easiest to study; sometimes they don't.

**Evidence: Curve detectors**. Curve detecting neurons appear in every non-trivial vision model studied. Seven arguments establish they are genuine curve detectors:
1. Feature visualization: optimizing the input to excite them produces curves.
2. Dataset examples: ImageNet images that maximally excite them contain curves in the expected orientation.
3. Synthetic examples: they respond to synthetic curves at expected orientations, not to straight lines or sharp corners.
4. Joint tuning: rotating a dataset example causes the curve detector to stop firing and the detector of the next orientation to start — they tile 360° of orientations together.
5. Circuit implementation: reading the circuit weights shows a curve-detection algorithm.
6. Circuit use: downstream clients are features involving curves (circles, spirals, 3D curvature).
7. Handwritten reimplementation: the curve detection algorithm can be handcoded in weights, producing a neuron that significantly mimics the learned one.

**Evidence: High-low frequency detectors**. Less intuitive: detect low-frequency patterns on one side of the receptive field and high-frequency on the other. Purpose: heuristic for object boundary detection (focus/defocus boundaries). An example of understanding a non-intuitive feature through careful analysis.

**Evidence: Pose-invariant dog head detector**. Late-layer feature responding to dog heads in arbitrary orientations. Explained by the dog head circuit below.

**Polysemantic neurons**: InceptionV1 has a neuron responding to cat faces, car fronts, and cat legs. Not some subtle shared feature — feature visualization shows the three distinct responses. Polysemantic neurons are a major challenge: if one neuron has 5 meanings and connects to another with 5 meanings, there are effectively 25 connections that can't be analyzed individually. The circuits program hopes to "resolve" polysemanticity.

### Claim 2: Circuits

A circuit is a computational subgraph: a set of features and the weighted edges connecting them in the network. The remarkable claim: the floating-point weights in a circuit are literally readable as a meaningful algorithm.

**Circuit 1: Curve Detectors (2 layers)**

Early curve detectors (less sophisticated, more local) connect to full curve detectors with a 5×5 weight pattern that is a curve of positive weights — at each point along the curve, the model looks for a tangent curve using the earlier detector. Opposing orientations are inhibitory. This is simultaneously an algorithm ("look for tangent curves at each point") and the weights ("positive weights along curve, negative around edges") — they are the same thing.

The equivariance property: as the orientation of the detector rotates, its weight pattern rotates accordingly. This is "equivariant circuits" — a circuit motif where symmetry of the problem is reflected in symmetry of the weights.

**Circuit 2: Oriented Dog Head Detection (4 layers)**

A circuit spanning four layers. The network maintains separate left-facing and right-facing dog head detector pathways. At each layer in the sequence:
- Each pathway detects constituent features (eyes, snout, fur, tongue) in the expected spatial arrangement for its orientation.
- The pathways inhibit each other (XOR-like sharpening: if the head is facing left, the right-facing pathway is suppressed).
- Finally, an invariant neuron takes the union of both pathways.

This "unioning over cases" motif is more sophisticated than the alternative (just not caring where the sub-components are). Gradient descent independently discovered a deliberate decomposition strategy.

**Circuit 3: Cars in Superposition**

In mixed4c (a mid-late layer of InceptionV1), there is a pure car detecting neuron. At the next layer, the model takes this car feature and distributes it across neurons that primarily detect dogs.

This reveals two things:
1. Polysemantic neurons are deliberate, not accidental. The model had a pure neuron and chose to "mix it up" with other features.
2. The motivation is conservation: the model can store more features than it has neurons by tolerating superposition, because cars and dogs don't co-occur.

The mechanism: in high-dimensional spaces, although there are only n orthogonal vectors, there are exponentially many near-orthogonal vectors. A model with n neurons can approximate the behavior of a much larger sparse model by storing extra features at a slightly elevated noise floor.

### Claim 3: Universality

Curve detectors appear in AlexNet, InceptionV1, InceptionV3, VGG19, and models trained on Places365 instead of ImageNet. High-low frequency detectors also appear across multiple architectures. The same circuit structure forms in models trained from different initializations on the same data.

The claim: if analogous features and circuits form reliably, mechanistic interpretability insights are general — not just descriptions of one model, but discoveries about how gradient descent solves similar problems.

**Current status (2020)**: anecdotal evidence only. The comparative study needed to rigorously establish universality had not yet been done.

### Circuit Motifs

Three recurring patterns identified:
- **Equivariance**: Circuits that maintain symmetry (curve detectors rotating with orientation).
- **Unioning over cases**: Maintaining separate specialized pathways before merging into an invariant detector (dog heads, left vs. right).
- **Superposition**: Distributing a feature across polysemantic neurons (car + dog circuits).

The hypothesis: understanding motifs may be more valuable than understanding individual circuits, because a single motif insight applies everywhere the motif appears.

## Connections

- [[Mechanistic Interpretability]] — This paper is the founding document of the circuits interpretability research program.
- [[Superposition]] — The "cars in superposition" circuit is the first published identification of superposition in a real model; Elhage et al. 2022 formalize and demonstrate it rigorously.
- [[Circuits Framework]] — Elhage et al. 2021 extends this program from CNNs to transformers with formal mathematical tools.
- [[Induction Heads]] — The analogous "canonical circuit" discovery for transformers; induction heads are to transformers what curve detectors are to CNNs.

## Open Questions (as of 2020; many partially answered since)

- Can polysemantic neurons be "unfolded" into monosemantic ones? (Addressed in Elhage et al. 2022 and subsequent sparse autoencoder work.)
- Is universality broad and deep, or limited to low-level features? (Still actively studied.)
- Do circuit analysis methods transfer from CNNs to other architectures? (Transformer Circuits Thread began addressing this in 2021.)
- What fraction of a model's behavior is explained by identifiable circuits? (Still unknown.)

## Sources

- `olah-zoom-in-2020` — This paper. Olah, Cammarata, Schubert, Goh, Petrov, Carter (OpenAI, March 2020). Distill. DOI: 10.23915/distill.00024.001.
