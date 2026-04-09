---
title: "Linear Algebra Foundations"
type: concept
tags: [mathematics, linear-algebra, foundations, vectors, matrices, dot-products]
created: 2026-04-07
updated: 2026-04-07
sources: [sanderson-linear-algebra-2016]
related: [[Attention Mechanism]], [[Embeddings]], [[Multi-Head Attention]], [[Multi-Head Latent Attention]], [[LoRA]], [[Transformer Architecture]], [[Positional Encoding]]
status: current
---

## Summary

Linear algebra is the mathematics of vectors and linear transformations. For AI/ML, it is not optional background — it is the language in which neural networks are written. Every token in a language model is a vector. Every layer is a matrix multiplication. Attention is a dot product. Understanding linear algebra means reading the architecture of a transformer as a native language, not a foreign one.

The essential resource is [3Blue1Brown's Essence of Linear Algebra](https://www.3blue1brown.com/topics/linear-algebra) (free, 16 videos). This page synthesizes the concepts most directly relevant to this wiki.

---

## Vectors

A **vector** is a quantity with both magnitude (size) and direction. In 2D or 3D, picture an arrow from the origin. In higher dimensions — the practically relevant case for AI — a vector is a list of numbers: `[0.3, -1.2, 0.8, ..., 0.1]` with `d` entries, where `d` is the dimensionality.

**In LLMs:** Every token (word, subword) is represented as a vector of dimension `d_model` (commonly 512, 1024, 4096, or larger). This vector is its **embedding** — its position in a high-dimensional meaning space. The residual stream passing through a transformer is a sequence of such vectors, one per token, being progressively refined as information accumulates.

Key operations on vectors:
- **Addition:** `a + b` — combine two vectors by adding their components; moves you in both directions
- **Scalar multiplication:** `c·a` — stretch or shrink a vector; keep its direction, change its magnitude
- **Linear combination:** `c₁a + c₂b + ...` — the fundamental building block of everything that follows

---

## Span, Basis, and Dimensionality

The **span** of a set of vectors is all points reachable by linear combinations of those vectors. A **basis** is a minimal set of vectors that spans the whole space — no redundancy, full coverage.

In standard 2D, the basis vectors are `î = [1,0]` and `ĵ = [0,1]`. Every point in the plane can be reached by some combination `x·î + y·ĵ`. Generalize this to 512 dimensions and you have embedding space.

**Why this matters for AI/ML:**
- `d_model = 512` means the model operates in a 512-dimensional vector space with 512 basis directions
- The model can represent any "direction" in this space as a linear combination of the basis
- [[Superposition]] refers to the surprising fact that models can pack *more* features than dimensions by using non-orthogonal directions — exploiting the geometry of high-dimensional space

---

## Linear Transformations and Matrices

A **linear transformation** is a function from one vector space to another that:
1. Keeps the origin fixed
2. Keeps grid lines straight and evenly spaced (i.e., "linear" — no curving)

Every linear transformation can be fully described by specifying where the basis vectors land. Those landing positions, written as columns, form a **matrix**.

Matrix times vector (`Ax`) = "apply the transformation described by A to the vector x." The result is: where does x end up after the transformation?

**In LLMs, linear transformations appear everywhere:**
- The Q, K, V **projection matrices** in attention transform the residual stream into query, key, and value spaces
- The output projection matrix `W_O` transforms attention output back to residual stream dimension
- FFN layers apply two linear transformations with a nonlinearity between them: `FFN(x) = max(0, xW₁ + b₁)W₂ + b₂`
- The embedding matrix `W_E` maps discrete token IDs to their vector representations

---

## Matrix Multiplication as Composition

Multiplying two matrices `AB` computes the linear transformation you get by first applying `B`, then applying `A`. It's **function composition** for linear maps.

**In LLMs:** Each transformer layer is a composition of multiple linear transformations (attention projections, FFN projections). The full forward pass through a 96-layer model is a very deep composition of linear maps with nonlinearities inserted between them.

Important: matrix multiplication is **not commutative**. `AB ≠ BA` in general. Order matters — this is why the order of operations in a transformer (attention before FFN, not after) is a design choice with real consequences.

---

## Dot Products

The **dot product** of two vectors `a = [a₁, a₂, ..., aₙ]` and `b = [b₁, b₂, ..., bₙ]` is:

```
a·b = a₁b₁ + a₂b₂ + ... + aₙbₙ = |a||b|cos(θ)
```

where `θ` is the angle between them. Key properties:
- **Positive:** vectors point in roughly the same direction (θ < 90°)
- **Zero:** vectors are perpendicular / orthogonal (θ = 90°)
- **Negative:** vectors point in opposite directions (θ > 90°)
- **Large positive:** similar direction AND large magnitude

The dot product measures **alignment** between two vectors.

**In LLMs, the dot product is the central operation of attention:**

```
attention_score(query, key) = query · key / √d_k
```

This score is high when the query vector and key vector are aligned — meaning the token asking the question (query) is similar in direction to the token providing the answer (key). Softmax converts these scores to probabilities: similar = high weight = "pay attention here."

The dot product is why [[Embeddings]] encode meaning geometrically: words with similar meanings have similar directions, so their dot products are high.

---

## Nonsquare Matrices: Projecting Between Dimensions

A matrix doesn't have to be square. An `m×n` matrix transforms `n`-dimensional space into `m`-dimensional space:
- If `m < n`: **projects down** (dimensionality reduction)
- If `m > n`: **projects up** (into a larger space)

**In LLMs, this is ubiquitous:**
- Multi-head attention uses projection matrices of shape `d_model × d_head`, projecting the full residual stream (d_model dimensions) down to each head's subspace (d_head = d_model/num_heads dimensions)
- The vocabulary unembedding matrix projects from `d_model` dimensions up to `vocabulary_size` (often 32,000–128,000) dimensions to produce logits over possible next tokens
- [[Multi-Head Latent Attention]] (DeepSeek) compresses K/V to a lower-dimensional latent — a nonsquare projection used to reduce KV cache size

---

## Change of Basis

The same vector can be described in different coordinate systems. A **change of basis** re-expresses a vector's coordinates relative to a new set of basis vectors, without changing what the vector actually is.

**In LLMs:** The Q and K projection matrices perform changes of basis. The residual stream vector representing a token is re-expressed in the "query space" and "key space" respectively — coordinate systems optimized for computing which tokens should attend to which. Different attention heads use different Q/K projection matrices = different coordinate systems = looking at the same token from different perspectives.

This is the geometric core of why multi-head attention works: each head attends to different aspects of the input by literally viewing it from a different mathematical angle.

---

## Eigenvectors and Eigenvalues

An **eigenvector** of a transformation is a vector that doesn't change direction under that transformation — only its magnitude changes. The scaling factor is the **eigenvalue**.

For matrix `A`: `Av = λv`, where `v` is the eigenvector and `λ` is the eigenvalue.

**In LLMs, eigenvalues/vectors appear in:**
- **Singular Value Decomposition (SVD):** Any matrix `W` can be decomposed as `W = UΣVᵀ` where Σ contains singular values (analogous to eigenvalues). This is the mathematical foundation of [[LoRA]], which approximates weight updates as low-rank matrices by keeping only the largest singular values.
- **PCA** (Principal Component Analysis): used for visualizing embedding spaces; the principal components are eigenvectors of the covariance matrix.
- **Attention pattern analysis** in mechanistic interpretability: eigendecomposition of attention matrices reveals structural properties.

---

## Abstract Vector Spaces

The geometric intuitions developed in 2D and 3D generalize to any number of dimensions, and to mathematical objects beyond arrows:

- **High-dimensional vectors:** a 4096-dimensional embedding vector obeys all the same rules as a 2D arrow — addition, dot product, linear combinations all work the same way
- **Functions as vectors:** a function `f(x)` can be treated as an infinite-dimensional vector; this underlies Fourier analysis and connects to how transformers model sequences
- **The rules, not the pictures:** what makes something a "vector space" is not that it looks like arrows, but that it satisfies 8 axioms about addition and scalar multiplication

**In LLMs:** You cannot visualize 4096-dimensional embedding space, but you can reason about it using linear algebra: distance (via dot product), projection, linear combinations, basis changes. The inability to picture it is irrelevant to the math. This is the key mental shift needed to work with high-dimensional AI systems.

---

## Summary Table: Linear Algebra → Transformer Architecture

| Concept | Where It Appears in Transformers |
|---|---|
| Vectors | Token embeddings; residual stream; attention queries, keys, values |
| Dot product | Attention score: `q·k / √d_k` |
| Linear transformation | Q/K/V projections; FFN layers; embedding/unembedding matrices |
| Matrix multiplication | Every layer; composition of projections |
| Nonsquare matrices | d_model → d_head projections; unembedding to vocabulary |
| Change of basis | Q/K projections re-expressing residual stream in attention subspace |
| Eigenvectors/SVD | LoRA low-rank approximation; PCA of embeddings |
| Abstract vector spaces | High-dimensional embeddings; geometric meaning of "semantic similarity" |

---

## Connections

- [[Attention Mechanism]] — the attention score is a dot product between query and key vectors
- [[Multi-Head Attention]] — each head projects into a different subspace (nonsquare matrix + change of basis)
- [[Embeddings]] — tokens are vectors; semantic similarity = vector alignment = high dot product
- [[Transformer Architecture]] — the entire architecture is linear transformations composed with nonlinearities
- [[LoRA]] — low-rank adaptation is founded on SVD; eigenvectors/values are the underlying concept
- [[Multi-Head Latent Attention]] — compressed latent projections are nonsquare dimensionality reductions
- [[Positional Encoding]] — sinusoidal encoding adds a vector to each position; RoPE rotates vectors in 2D subplanes (rotation = linear transformation)
- [[Circuits Framework]] — QK/OV decomposition uses matrix factorization; virtual weights are composed linear maps

## Open Questions

- Does the geometric intuition from 2D/3D ever mislead when reasoning about 4096-dimensional embedding space? (Concentration of measure, curse of dimensionality effects)
- How much of the model's "reasoning" is genuinely representable as linear operations vs. requiring the nonlinearities?

## Sources

- `sanderson-linear-algebra-2016` — 3Blue1Brown, Essence of Linear Algebra (YouTube series)
