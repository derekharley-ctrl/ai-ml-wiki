---
title: "Toy Models of Superposition"
type: paper
tags: [interpretability, superposition, features, polysemanticity, geometry, phase-change]
created: 2026-04-07
updated: 2026-04-07
sources: [elhage-superposition-2022]
related: [[Superposition]], [[Mechanistic Interpretability]], [[Circuits Framework]], [[Linear Representation Hypothesis]]
status: current
---

## Summary

Elhage et al. (Anthropic/Harvard, Sept 2022) provide the first direct, unambiguous demonstration that neural networks represent more features than they have dimensions — the phenomenon of superposition. Using toy ReLU networks trained on synthetic sparse data, they show that superposition is real, governed by a phase transition, organized into precise geometric structures (antipodal pairs, triangles, pentagons, tetrahedra), and can support computation in addition to storage. The results explain why neurons are sometimes monosemantic (one feature per neuron) and sometimes polysemantic (multiple unrelated features per neuron), and have major implications for interpretability: if real neural networks operate with widespread superposition, direct neuron-level analysis is insufficient.

## Key Points

- **Superposition is real and directly demonstrated**: Small ReLU networks trained on sparse synthetic data represent more features than they have dimensions, contrary to what a linear model would do. The ReLU (or any nonlinearity) is necessary — purely linear models always perform PCA.
- **Sparsity is the key variable**: Dense features → orthogonal representation (top-m features get dedicated dimensions). Sparse features → superposition emerges, storing extra features as near-orthogonal directions at the cost of interference.
- **Phase change governs the transition**: The boundary between "feature gets a dedicated dimension," "feature is in superposition," and "feature is not learned" involves first-order phase transitions — discontinuous changes, not smooth crossovers.
- **Superposition has geometric structure**: Features in superposition arrange into uniform polytope configurations — antipodal pairs (D=½), equilateral triangles (D=⅔), pentagons (D=⅖), tetrahedra (D=¾), square antiprisms (D=⅜). These are solutions to the Thomson problem.
- **Computation in superposition**: The absolute value circuit can be implemented in superposition — multiple circuits coexist in the same dimensions, with sparsity preventing interference during computation.
- **The neural network may be simulating a larger sparse network**: Large models may effectively implement the algorithms of hypothetical much-larger models with one neuron per feature, tolerating interference noise via sparsity.
- **Implications for safety**: Superposition may be linked to adversarial examples (perturbations targeting interference between superposed features), grokking, and the performance of mixture-of-experts models.

## Detail

### Experiment Setup

**Model**: Two-layer network with linear compression followed by ReLU reconstruction:
```
h = Wx                    (n features → m dimensions)
x' = ReLU(W^T h + b)     (m dimensions → n features)
```
W is the same matrix transposed for reconstruction — a principled choice motivated by compressed sensing.

**Data**: Synthetic x ∈ R^n where each xᵢ = 0 with probability S (sparsity), otherwise uniform in [0,1]. Features have decreasing importances Iᵢ (e.g., Iᵢ = 0.7^i).

**Loss**: Weighted MSE: L = Σᵢ Iᵢ (xᵢ - x'ᵢ)²

The "linear model" (no ReLU) always learns the top-m principal components — proven analytically, superposition never optimal. The ReLU model behaves the same on dense features but exhibits superposition as sparsity increases.

### Why ReLU Enables Superposition

The key analysis decomposes the loss into terms for each sparsity pattern (how many features are simultaneously active). In the 1-sparse regime (only one feature active at a time):

- Negative interference becomes free: if feature i is active and feature j is not, any component of the interference noise that is negative gets zeroed by ReLU.
- Negative biases further suppress interference: the model can set b_i negative so that small positive interferences fall below the threshold and get zeroed.

This makes superposition economical: the cost of interference drops dramatically for sparse features, while the benefit (representing more features, reducing loss) remains. The optimal weight configuration transitions from orthogonal representations to superposition as a function of sparsity × importance.

### The Phase Diagram

For 2 features in 1 dimension, analytical closed-form solutions exist for three configurations:
- W = [1, 0]: represent only feature 1 (ignore feature 2)
- W = [1, -1]: antipodal pair (both features, in superposition — can't represent both active simultaneously)
- W = [0, 1]: give dimension to feature 2 (ignore feature 1)

The phase diagram over (importance of feature 2, sparsity) shows three regions separated by first-order phase changes — the derivative of the optimal loss has a discontinuity at the boundary. This means models "snap" between configurations rather than interpolating smoothly.

For 3 features in 2 dimensions, the phase diagram has four possible configurations and additional phases within the superposition regime: the model can pair different features in different antipodal configurations.

### The Geometry of Superposition

**Feature dimensionality**: Dᵢ = ||Wᵢ||² / Σⱼ (Ŵᵢ · Wⱼ)² captures what fraction of a dimension feature i occupies. 

The plot of dimensionality across features at different sparsity levels reveals "sticky" values:
- D = 1: dedicated dimension
- D = ¾: tetrahedron configuration (4 features pack into 3D)
- D = ⅔: triangle (3 features in 2D, equilateral triangle in 2D space)
- D = ½: antipodal pair (2 features in 1D, opposite directions)
- D = ⅖: pentagon (5 features in 2D)
- D = ⅜: square antiprism

These are exactly the Thomson problem solutions — the problem of distributing n points on a sphere to minimize Coulomb repulsion energy. The model's loss function in the 1-sparse regime is equivalent to minimizing a generalized Thomson energy.

**"Energy level jumps"**: As sparsity increases, the model doesn't smoothly add features — it jumps discretely from one geometric configuration to another, like quantum energy level transitions. The curve of Frobenius norm ||W||_F² (number of features represented) is "sticky" at integer and half-integer multiples of the number of hidden dimensions.

**Connections to physics**: The vague resemblance to the fractional quantum Hall effect (sticky fractions at ½, ⅓, ¼...) is noted as an unexplained parallel.

### Computation in Superposition

Beyond storage, the paper demonstrates that *computation* can occur in superposition. The absolute value function y = |x| requires a nonlinearity and can be implemented by a small circuit. Multiple such circuits can coexist in the same set of dimensions:

- Two features using the same hidden dimension to compute their absolute values
- Sparsity ensures they rarely activate simultaneously, so interference is rare
- When they do co-activate, the computation is corrupted — but this happens infrequently enough that the expected loss is acceptable

This suggests the stronger hypothesis: **real neural networks may be noisily simulating much larger sparse networks**, performing identical algorithms to a hypothetical model with one neuron per feature but at a fraction of the computational cost, tolerating interference noise as the price.

### Superposition Phases (Fine Structure)

"Superposition" is not one thing — it has internal structure analogous to different crystal phases of ice. The paper identifies multiple distinct geometric phases within the superposition regime:

- **Antipodal pairs**: The simplest superposition. Two features pack into one dimension with opposite signs.
- **Triangular**: Three features in 2D, equally spaced (120° apart). Each has D = ⅔.
- **Pentagonal**: Five features in 2D, equally spaced (72° apart). D = ⅖.
- **Tetrahedral**: Four features in 3D at tetrahedral vertices. D = ¾.
- **Square antiprism**: Eight features in 3D. D = ⅜.

Between phases, features reorganize discontinuously as sparsity changes — another first-order phase transition within the superposition regime.

### Implications for Interpretability Research

1. **Neuron-level analysis is insufficient for most neurons**: In models with superposition, most neurons are polysemantic. Meaningful features are directions, not neurons.

2. **The feature basis is recoverable (in principle)**: If superposition follows the geometric structure revealed by the toy model, it may be possible to identify the feature directions — they should correspond to polytope vertices in the hidden space.

3. **Sparse autoencoders as a tool**: Training a sparse autoencoder on activations (forcing a sparse bottleneck) should recover the feature directions, since the SAE's reconstruction forces it to find the basis in which the model operates. (This approach was developed actively in 2023–2025.)

4. **Polysemanticity is not a flaw to patch but a systematic strategy**: The model chooses polysemanticity to represent more features. Any interpretability approach that assumes neurons are monosemantic will fail for most neurons in large models.

5. **Adversarial vulnerability connection**: Adversarial examples may work by specifically targeting interference between superposed features — a small perturbation that activates just the right combination of features to corrupt the computation.

### Linear Representation Hypothesis

The paper articulates a hierarchy of four representational properties:
1. **Decomposability**: Activations can be decomposed into independently understandable features.
2. **Linearity**: Features correspond to directions in activation space.
3. **Non-superposition**: Features are orthogonal (W^TW invertible). *Sometimes false.*
4. **Basis-alignment**: Features align with neurons (one-hot W_i). *Often false.*

Properties 1 and 2 are hypothesized to be widespread. Properties 3 and 4 hold only sometimes, governed by the sparsity/importance phase diagram.

The **three motivations for linearity**:
- Natural output of dot-product layers: a neuron fires proportionally to how much the input matches its weight template.
- Linear accessibility: a feature represented as a direction can be read by any subsequent layer via a linear operation; non-linear representations require multiple layers to access.
- Statistical efficiency: linear representations allow non-local generalization.

## Connections

- [[Superposition]] — This paper is the primary source for the superposition concept page.
- [[Mechanistic Interpretability]] — Core paper establishing superposition as the central technical obstacle for the field.
- [[Circuits Framework]] — Companion paper (same group, 2021); the framework's tractability assumes features can be found, which this paper shows is hard due to superposition.

## Open Questions

- Does the specific geometric structure (Thomson problem solutions) appear in real large model activations, or is it an artifact of the extremely simplified toy model?
- What determines whether a feature is represented orthogonally vs. in superposition vs. not at all in a real model? Are the same phase-change dynamics at play?
- Can the computation-in-superposition hypothesis be verified in real models? Are there circuits that coexist in the same dimensions?
- What is the best practical method for recovering features from a model with superposition? Sparse autoencoders have shown promise; are there alternatives?

## Sources

- `elhage-superposition-2022` — This paper. Elhage, Hume, Olsson et al. (Anthropic/Harvard, Sept 2022). transformer-circuits.pub/2022/toy_model/index.html
