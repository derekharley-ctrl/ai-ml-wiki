---
title: "Circuits Framework"
type: concept
tags: [interpretability, transformers, attention, residual-stream, QK-OV, virtual-weights]
created: 2026-04-07
updated: 2026-04-07
sources: [elhage-framework-2021, olah-zoom-in-2020]
related: [[Mechanistic Interpretability]], [[Superposition]], [[Induction Heads]], [[Attention Mechanism]], [[Transformer Architecture]]
status: current
---

## Summary

The Circuits Framework (Elhage et al., 2021) is a mathematical reformulation of transformer computations designed to make them amenable to reverse-engineering. The key moves are: (1) treating the residual stream as a linear communication channel between all components; (2) decomposing each attention head into two separable circuits — a QK circuit governing what to attend to and an OV circuit governing what information to move; (3) defining "virtual weights" as products of weight matrices across layers, enabling direct analysis of how any component influences any other without running the model; (4) expanding transformer computations as sums over interpretable "paths" through the model. Together these reformulations reveal enormous amounts of linear structure that was hidden in the standard formulation and make systematic reverse-engineering tractable for small models.

## Key Points

- **Residual stream as communication channel**: Every component reads from and writes to the residual stream via linear projections. The stream has no privileged basis; information from different components lives in different subspaces.
- **Attention heads are independent and additive**: Each head in a layer operates independently and adds its result to the residual stream. The "concatenate and multiply" formulation is computationally equivalent but hides this independence.
- **The OV and QK circuits**: An attention head is really two separable operations: W_QK = W_Q^T W_K (determines attention pattern from source and destination tokens) and W_OV = W_O W_V (determines what information is moved and how it is written). These can be analyzed independently by "freezing" the attention pattern.
- **Keys, queries, and values are superficial intermediates**: The actual parameters of interest are W_QK and W_OV — the products. Keys, queries, and values are just intermediate computational artifacts; many reparameterizations give the same behavior.
- **Virtual weights**: Multiplying the output weights of one layer by the input weights of another gives "virtual weights" that directly describe information flow between non-adjacent components, bypassing the residual stream.
- **Path expansion trick**: A transformer can be expanded into a sum of interpretable paths (e.g., token embedding → attention head → unembedding), where each path is a linear function of the tokens if attention patterns are fixed. This turns the whole model into a tractable sum of understandable terms.
- **Zero-layer models encode bigram statistics; one-layer models encode skip-trigrams**: These can be read directly from weights without running the model. Two-layer models implement complex compositions via induction heads.

## Detail

### The Residual Stream

A transformer is a sequence of components (embedding, attention layers, MLP layers, unembedding) where each component **reads** from the residual stream via a linear projection and **writes** its result back by adding another linear projection. The residual stream is not processed — it is purely a communication channel.

This creates several important properties:

**No privileged basis**: The residual stream can be rotated arbitrarily (by rotating all the matrices that read from and write to it) without changing model behavior. This means raw residual stream dimensions don't correspond to meaningful directions — you need to find the right basis.

**Deeply linear structure**: The residual stream is a *completely* linear transformation: layers add to it, and everything accesses it via linear projections (modulo layer norm, which can be approximately folded in). This is unique — even ResNets apply non-linearities to their residual connections. Transformers are thus far more amenable to linear algebraic analysis than any other major architecture.

**Subspace communication**: High-dimensional residual streams allow different components to communicate in different subspaces. A pair of attention heads that never interact can write and read from completely disjoint subspaces and coexist without interference.

**Memory management**: Some components appear to perform "memory deletion" — having large negative eigenvalues in their W_OV matrix and attending primarily to the present token, effectively writing the negative of what they read to clear residual stream subspaces.

### The QK / OV Decomposition

Standard attention is formulated as:
```
v_i = W_V x_i
r_i = Σⱼ A_{i,j} v_j
h(x)_i = W_O r_i
```

Reformulating using tensor products (A acts on positions; W_OW_V acts on each vector independently):
```
h(x) = (A ⊗ W_O W_V) · x
```

where A = softmax(x^T W_Q^T W_K x).

This reveals:
- **A** is computed entirely from W_QK = W_Q^T W_K and governs *which tokens' information gets moved where*.
- **W_OV = W_O W_V** governs *what information gets read from source tokens and how it gets written to destination tokens*.
- These are fundamentally separable: fix A (by "freezing" attention patterns) and the head performs a purely linear operation.
- W_QK and W_OV are both low-rank matrices (rank = d_head < d_model). The K, Q, V vectors are just intermediate steps in computing these products.

**QK circuit**: For a one-layer model, the full QK circuit is W_E^T W_QK W_E — a vocabulary × vocabulary matrix where each entry gives the attention score for every (destination token, source token) pair. Readable directly from weights.

**OV circuit**: For a one-layer model, the full OV circuit is W_U W_OV W_E — a vocabulary × vocabulary matrix where each entry gives the effect on logits if the corresponding source token is attended to. Also readable directly from weights.

### Virtual Weights and Path Expansion

**Virtual weights**: Since the residual stream is linear, any layer's output can be seen as influencing any later layer's input via the product of their interaction matrices. The virtual weight from layer L1 to layer L2 is W_I^{L2} W_O^{L1} — a direct measure of how much L2 reads what L1 wrote. These "skip connections" in information flow can be computed without running the model.

**Products of attention heads**: By the distributive property:
```
(A^{h2} ⊗ W_OV^{h2}) · (A^{h1} ⊗ W_OV^{h1}) = (A^{h2} A^{h1}) ⊗ (W_OV^{h2} W_OV^{h1})
```
The result is a "virtual attention head" with composite attention pattern A^{h2}A^{h1} and composite OV matrix W_OV^{h2}W_OV^{h1}. This is how induction heads work: a previous-token head (h1) and an induction head (h2) compose to form a virtual head with the right attention pattern and OV behavior.

**Path expansion trick**: For a one-layer attention-only transformer:
```
T = W_U (Id + Σ_h (A^h ⊗ W_OV^h)) W_E
  = W_U W_E  +  Σ_h A^h ⊗ (W_U W_OV^h W_E)
```
The first term is the bigram contribution (zero-layer behavior). Each subsequent term is a skip-trigram table: W_U W_OV^h W_E is the OV circuit, telling you what each source token does to logits; A^h captures which source tokens are attended to from which destination tokens.

This makes a one-layer transformer completely transparent: it is exactly an ensemble of a bigram model and several skip-trigram models, all readable from weights.

### What Each Model Complexity Enables

**Zero-layer**: `T = W_U W_E`. Can only represent bigram statistics (probability of next token given current token). Directly reads off the bigram log-likelihood table.

**One-layer attention-only**: Adds skip-trigram tables via the OV and QK circuits of each attention head. Can implement primitive in-context learning via copying (attend to the previous occurrence of a pattern, predict its continuation). Bugs arise from the "factored" form: if a head increases P("mind" | "keep…in") and P("bay" | "keep…at"), it must also increase P("bay" | "keep…in") and P("mind" | "keep…at").

**Two-layer attention-only**: Attention heads compose. The Q/K/V circuits of layer-2 heads can use information written by layer-1 heads. This enables induction heads — a qualitatively richer class of algorithm that can copy and complete arbitrary patterns, not just fixed skip-trigrams.

### Three Types of Head Composition

Two-layer models have three types of attention head composition, corresponding to which weight matrix of the layer-2 head reads from layer-1 output:

- **Q-composition**: Layer-1 output influences the query of a layer-2 head (what layer-2 attends "from")
- **K-composition**: Layer-1 output influences the key of a layer-2 head (what layer-2 attends "to")
- **V-composition**: Layer-1 output influences the value of a layer-2 head (what information gets moved)

Q- and K-composition are qualitatively different from V-composition: they affect the attention pattern (where information is moved from/to) while V-composition affects what information is moved. Induction heads use K-composition: the previous-token head writes to the key, allowing the induction head to search for tokens that were *preceded* by the current token.

### Residual Stream Bandwidth

The residual stream is a bottleneck. At any mid-depth layer, there are far more computational units (MLP neurons, attention head outputs) than residual stream dimensions: a single MLP layer typically has 4× more neurons than the residual stream has dimensions. At layer 25 of a 50-layer model, there have been 100× more computational inputs than residual stream dimensions.

This bottleneck forces components to communicate "in superposition" — storing information in non-orthogonal subspaces. This is why directly analyzing residual stream vectors is extremely difficult, and why the "virtual weights" and path decomposition approaches (which bypass the residual stream) are more productive.

## Connections

- [[Mechanistic Interpretability]] — The circuits framework is the formal foundation of the Anthropic mechanistic interpretability program.
- [[Induction Heads]] — The canonical example of composition exploited by the framework: virtual weights between the previous-token head and induction head, combined with K-composition, implement pattern-completion.
- [[Superposition]] — The framework reveals why direct residual stream analysis fails: the stream operates in superposition due to bandwidth constraints.
- [[Attention Mechanism]] — The QK/OV decomposition is a non-standard reformulation of standard attention that surfaces its underlying structure.
- [[Transformer Architecture]] — The framework applies to decoder-only, autoregressive transformers (GPT-family), with simplifications: no biases, no layer norm, attention-only (no MLPs).

## Open Questions

- The framework gives near-complete accounts of zero-, one-, and two-layer attention-only models. Does the path expansion approach remain tractable with MLPs? How does nonlinearity in MLP layers compound the complexity?
- Virtual weights become intractable to enumerate in deep models (exponentially many paths). Are there principled ways to prune the path expansion to find the most important paths?
- Layer normalization was ignored in the framework (approximately folded into adjacent weights). How much does this approximation distort the analysis of real models?
- The QK/OK circuit decomposition assumes W_QK and W_OV are the right objects of study. Are there other decompositions that might be more natural for larger models?

## Sources

- `elhage-framework-2021` — Elhage et al. (2021). "A Mathematical Framework for Transformer Circuits." Transformer Circuits Thread.
- `olah-zoom-in-2020` — Olah et al. (2020). "Zoom In: An Introduction to Circuits." Distill.
