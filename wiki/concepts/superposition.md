---
title: "Superposition"
type: concept
tags: [interpretability, features, representations, polysemanticity, geometry]
created: 2026-04-07
updated: 2026-04-07
sources: [elhage-superposition-2022, olah-zoom-in-2020, elhage-framework-2021]
related: [[Mechanistic Interpretability]], [[Circuits Framework]], [[Linear Representation Hypothesis]], [[Attention Mechanism]], [[Transformer Architecture]]
status: current
---

## Summary

Superposition is the phenomenon where a neural network represents more features than it has dimensions, encoding features as near-orthogonal (but not exactly orthogonal) directions in activation space. This is possible because high-dimensional spaces allow exponentially many almost-orthogonal vectors (by the Johnson-Lindenstrauss lemma), and is economical when features are sparse — rarely active, so the "interference noise" from non-orthogonality rarely compounds. Superposition is the primary reason neurons are polysemantic (responding to multiple unrelated inputs) and constitutes the central technical obstacle for mechanistic interpretability: circuit analysis assumes each neuron has a single meaning, but superposition makes this false for most neurons in large models.

## Key Points

- **Features vs. neurons**: In models with superposition, features — the fundamental representational units — are not aligned with individual neurons. A feature is a direction in activation space; a neuron is a basis direction. When a model has more features than dimensions, features can't all be basis-aligned.
- **Sparsity enables superposition**: Dense features (always active) create constant interference that makes superposition too costly. Sparse features (rarely active) allow superposition because two features rarely activate together to interfere. As sparsity increases, models shift from orthogonal representations to superposition.
- **Polysemantic neurons are deliberate**: Observed in vision models (Zoom In, 2020) and confirmed in toy models (Elhage et al. 2022). The model takes a pure feature and spreads it across multiple neurons — not as noise but as a compression strategy to represent more features than neuron count.
- **Phase change governs when superposition occurs**: There is a discontinuous transition between "feature dedicated to its own dimension" and "feature stored in superposition," governed by feature importance and sparsity. The transition is first-order.
- **Superposition exhibits geometric structure**: Features in superposition do not arrange randomly. They form specific uniform polytope structures: antipodal pairs (½ dimension/feature), triangles (⅔), pentagons (⅖), tetrahedra (¾), square antiprisms (⅜). These correspond to solutions of the Thomson problem (packing points on a sphere to minimize energy).
- **Computation in superposition**: Toy model experiments show that simple circuits (e.g., absolute value computation) can be implemented entirely in superposition — not just stored but computed — suggesting that large neural networks may be "noisily simulating" much larger sparse networks.
- **Residual stream bandwidth**: The residual stream is a bottleneck with far more computational demand (neurons, attention head outputs) than dimensions, forcing communication via superposition. This makes the residual stream especially difficult to interpret directly.

## Detail

### The Core Setup

Elhage et al. (2022) demonstrate superposition using the simplest possible model: a single linear layer compressing n features into m < n dimensions, followed by a ReLU and reconstruction with the transposed weight matrix.

```
h = Wx         (compress n features into m dimensions)
x' = ReLU(W^T h + b)   (reconstruct with nonlinearity)
```

Loss is weighted mean squared error: L = Σᵢ Iᵢ (xᵢ - x'ᵢ)².

Feature importances Iᵢ decrease (e.g., Iᵢ = 0.7^i), and features are sparse: xᵢ = 0 with probability S.

**Key result**: The linear model (no ReLU) always learns an orthogonal basis of the top-m most important features — essentially PCA. The ReLU model, with the same architecture, exhibits superposition as sparsity increases. The single nonlinearity changes the solution space completely.

### Why ReLU Enables Superposition

The linear model loss decomposes into "feature benefit" (gain from representing more features) and "interference" (loss from non-orthogonal features activating simultaneously). In the linear case, the interference cost always outweighs the feature benefit once features exceed the number of dimensions.

With ReLU, negative interference becomes free in the 1-sparse regime: when only one feature is active, the model can use the bias to suppress interference noise. This tips the balance — the interference cost drops dramatically for sparse features, making superposition economical.

Intuitively: the model prefers negative dot products between feature vectors (the negative side of interference gets zeroed by ReLU), and uses biases to set a threshold below which interference noise is discarded.

### The Phase Diagram

For a 2-feature / 1-dimension model, the phase diagram over (feature importance, sparsity) shows three regions:
1. Feature 2 ignored (only feature 1 represented with a dedicated dimension)
2. Feature 2 in superposition (antipodal pair: W = [1, -1])
3. Feature 2 with dedicated dimension (only possible if feature 2 is more important than feature 1)

The transitions between these regions are *first-order phase changes* — discontinuities in the derivative of the optimal loss. This "sticky" behavior means models don't smoothly interpolate but snap between configurations.

### Geometric Structure

When all features are equally important and sparse (uniform superposition), the model packs features into specific geometric arrangements that minimize the generalized Thomson problem (packing charges on a sphere). The ratio "dimensions per feature" is sticky at specific fractions:

| Dimensionality per feature | Geometric structure |
|---------------------------|---------------------|
| 1 | Dedicated dimension |
| ¾ | Tetrahedron (4 features in 3D, 1 group) |
| ⅔ | Triangle (3 features share 2D, like equilateral triangle) |
| ½ | Antipodal pair (2 features share 1D, opposite directions) |
| ⅖ | Pentagon (5 features in 2D) |
| ⅜ | Square antiprism |
| 0 | Feature not learned |

The model "jumps" between these configurations as sparsity increases — analogous to different phases of ice, all within the general category of "solid." Superposition is not one thing but a family of geometric phases.

The analogy to the fractional quantum Hall effect is noted: the "sticky" fractions at ½, ⅓, ¼, etc. in dimensionality per feature vaguely resemble the fractional filling factors in condensed matter physics.

### Measuring Superposition

Feature dimensionality Dᵢ captures how many "dimensions worth" a feature gets:

```
Dᵢ = ||Wᵢ||² / Σⱼ (Ŵᵢ · Wⱼ)²
```

Numerator: extent to which the feature is represented. Denominator: how many features share the dimension it's embedded in. A feature with its own dimension gets Dᵢ = 1; a feature in an antipodal pair gets Dᵢ = ½; a feature not learned gets Dᵢ = 0.

Non-superposition corresponds to W^TW being invertible (the feature matrix has full row rank).

### Superposition and Polysemanticity

Polysemantic neurons — observed in the wild in InceptionV1 (a neuron responding to cat faces, car fronts, and cat legs) — are a direct consequence of superposition. If a car feature is represented as a direction spread across multiple neurons, then each neuron participates in representing multiple features.

Crucially, the "Cars in Superposition" circuit (Zoom In, 2020) shows this is deliberate: the model takes a pure car neuron at one layer and distributes it across polysemantic neurons at the next. The model chose to do this, presumably to free up dedicated neurons for more important features.

This creates the fundamental challenge for circuit analysis: if neuron A responds to 5 features and neuron B responds to 5 features, then the connection A→B could implement any of 25 possible "logical" connections. Analysis becomes combinatorially intractable.

### Computation in Superposition

Beyond storage, the toy model paper shows that computation can happen in superposition. A circuit implementing the absolute value function (y = |x|) can be embedded in superposition such that the model effectively runs multiple such circuits simultaneously in the same hidden dimensions, with features rarely active enough that they don't interfere during computation.

This leads to the conjecture: **large neural networks may be noisily simulating much larger, highly sparse networks** — doing "the same computation" as an imagined model with one neuron per feature, but tolerating interference noise thanks to sparsity.

### Implications for Mechanistic Interpretability

- **Neuron-level analysis is insufficient**: Most neurons in large models are polysemantic. Meaningful features live in directions that may not align with any single neuron.
- **The right decomposition is unknown**: Finding the actual feature basis in a model trained with superposition requires identifying the directions that correspond to features — a problem similar to Independent Component Analysis but harder, since the features are not truly independent.
- **Sparse autoencoders (SAEs) as a solution (2024 approach)**: One approach is to train a sparse autoencoder on transformer activations, where the sparse bottleneck forces the SAE to find the feature directions. This produces "monosemantic" feature detectors corresponding to the actual directions the model uses. This approach had significant development in 2024 (Anthropic's "Scaling Monosemanticity" paper, etc.).
- **Safety implications**: If superposition is pervasive, then safety-relevant features (e.g., a "deception" feature, a "dangerous knowledge" feature) may not correspond to identifiable neurons, making interpretability-based safety audits much harder.

## Connections

- [[Mechanistic Interpretability]] — Superposition is the central obstacle for the circuits program; resolving it is a prerequisite for systematic reverse-engineering.
- [[Circuits Framework]] — The framework's analysis of OV and QK circuits assumes features can be identified; superposition complicates this.
- [[Linear Representation Hypothesis]] — Superposition assumes the linear representation hypothesis holds (features are directions) and asks what happens when there are more features than dimensions.
- [[Attention Mechanism]] — Attention heads write to and read from the residual stream, which operates in superposition; understanding what lives in which subspace requires resolving superposition.

## Open Questions

- Are sparse autoencoders the right approach to resolving superposition, or are they finding an approximation that misses important structure?
- Does superposition in residual streams have the same geometric regularity as in the toy model, or is it more chaotic in practice?
- Can models be trained from the start to avoid superposition (e.g., by training with sparsity constraints or explicit feature decomposition losses)? What would be the cost in capability?
- Is computation in superposition a major part of what large models do, or a minor phenomenon? If major, can it be reverse-engineered?
- What is the relationship between superposition and adversarial examples? The toy model paper suggests a connection; adversarial perturbations might specifically target interference between superposed features.
- Does the phase-change / geometric structure observed in the toy model appear in real neural networks, or is it an artifact of the extremely simplified setup?

## Sources

- `elhage-superposition-2022` — Elhage et al. (2022). "Toy Models of Superposition." Transformer Circuits Thread.
- `olah-zoom-in-2020` — Olah et al. (2020). "Zoom In: An Introduction to Circuits." Distill.
- `elhage-framework-2021` — Elhage et al. (2021). "A Mathematical Framework for Transformer Circuits." Transformer Circuits Thread.
