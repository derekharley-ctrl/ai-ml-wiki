# Essence of Linear Algebra

**Source:** 3Blue1Brown (Grant Sanderson)
**URL:** https://www.3blue1brown.com/topics/linear-algebra
**Format:** YouTube video series (16 episodes)
**Published:** 2016 (updated periodically)
**Slug:** sanderson-linear-algebra-2016

---

## Overview

A free, visually-driven introduction to linear algebra by Grant Sanderson (3Blue1Brown). The series aims to build geometric intuition before algebraic mechanics — understanding *why* the rules work, not just how to apply them. Widely regarded as the best introductory linear algebra resource available.

Primary audience: people who have seen linear algebra but want real intuition, or complete beginners who want intuition first. No calculus required.

---

## Episodes

| # | Title | Core Idea |
|---|---|---|
| 1 | Vectors, what even are they? | Multiple interpretations: physics arrow, CS list of numbers, math abstract object. The unifying view: arrow in space with magnitude and direction. |
| 2 | Linear combinations, span, and basis vectors | Span = all reachable points from a set of vectors. Basis = minimal spanning set. Linear dependence = redundancy. |
| 3 | Linear transformations and matrices | A matrix is a transformation of space — it moves every vector in a predictable, linear way. The columns of a matrix are where basis vectors land. |
| 4 | Matrix multiplication as composition | Multiplying two matrices = applying one transformation after another. Order matters (non-commutative). |
| 5 | Three-dimensional linear transformations | Extending the 2D intuition to 3×3 matrices and 3D space. |
| 6 | The determinant | How much a transformation scales area (or volume). Negative determinant = flips orientation. Zero determinant = squishes to lower dimension. |
| 7 | Inverse matrices, column space, and null space | Column space = output range of a matrix. Null space = inputs that map to zero. Inverse = undoing a transformation. |
| 8 | Nonsquare matrices as transformations between dimensions | A 3×2 matrix transforms 2D → 3D. A 2×3 transforms 3D → 2D. Projection. |
| 9 | Dot products and duality | The dot product as projection + scaling. Geometric interpretation: `a·b = |a||b|cos(θ)`. Duality between 1D linear maps and vectors. |
| 10 | Cross products | Multiplication of two 3D vectors producing a perpendicular vector. Area interpretation. |
| 11 | Cross products in the light of linear transformations | Connecting cross products to determinants. |
| 12 | Cramer's rule, explained geometrically | Solving linear systems via area/volume ratios. |
| 13 | Change of basis | How coordinates depend on choice of basis. Different coordinate systems describe the same vector differently. |
| 14 | Eigenvectors and eigenvalues | Vectors that don't change direction under a transformation — only scale. The scaling factor is the eigenvalue. |
| 15 | A quick trick for computing eigenvalues | Efficient formula for 2×2 matrices. |
| 16 | Abstract vector spaces | Generalizing beyond arrows in space: functions, polynomials, and other mathematical objects that obey vector rules. |

---

## AI/ML Relevance (Priority Order)

| Episode | Why It Matters for AI/ML |
|---|---|
| Ch 1: Vectors | Every token in a language model is a vector (embedding). The residual stream is a sequence of vectors. |
| Ch 9: Dot products | The attention score `score(q, k) = q·k / √d_k` is literally a dot product. This is the single most-used operation in transformers. |
| Ch 3: Linear transformations | The Q, K, V projection matrices in attention are linear transformations. Every feedforward layer is a linear transformation + nonlinearity. |
| Ch 4: Matrix multiplication | Stacking transformer layers = composing linear transformations. |
| Ch 8: Nonsquare matrices | Projecting from d_model to d_head is a nonsquare matrix multiplication. |
| Ch 13: Change of basis | Q and K projections are changes of basis — they re-express the residual stream in a different coordinate system suited to the task. |
| Ch 14: Eigenvectors/values | Used in PCA (dimensionality reduction for embeddings), SVD (underlying LoRA), and understanding attention pattern structure. |
| Ch 16: Abstract vector spaces | Embeddings live in high-dimensional abstract vector spaces. The intuition from 2D/3D generalizes — you can't visualize 512 dimensions but the rules are the same. |

---

## Recommended Viewing Order for This Wiki

1. Ch 1, 2, 3 — learn the vocabulary
2. Ch 4, 8 — understand composition and projection
3. Ch 9 — understand dot products (unlocks the Attention Mechanism page)
4. Ch 13, 14, 16 — understand basis changes and abstraction (unlocks Embeddings, MLA, LoRA pages)
5. Ch 6, 7 — useful context but not blocking

Chapters 5, 10, 11, 12, 15 can be skipped for AI/ML purposes without loss.
