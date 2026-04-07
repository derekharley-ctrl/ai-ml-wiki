---
title: "Induction Heads"
type: concept
tags: [interpretability, attention, in-context-learning, circuits, phase-change]
created: 2026-04-07
updated: 2026-04-07
sources: [elhage-framework-2021, olsson-induction-heads-2022]
related: [[Mechanistic Interpretability]], [[Circuits Framework]], [[Superposition]], [[Attention Mechanism]], [[Transformer Architecture]], [[Scaling Laws]]
status: current
---

## Summary

Induction heads are a pair of attention heads that compose across two transformer layers to implement the pattern-completion algorithm [A][B]…[A] → [B]: given a prior occurrence of token A followed by B, predict that A will again be followed by B. They are the most thoroughly reverse-engineered computational circuit in transformer language models and represent the current gold standard for what mechanistic interpretability can achieve. Beyond literal token copying, the same heads appear to implement "fuzzy" or analogical pattern completion in larger models, and there is substantial evidence that they are the primary mechanistic source of in-context learning across model scales.

## Key Points

- **Mechanism**: A two-head composition. Head 1 ("previous token head") attends to the immediately prior token and writes that token's identity into the current token's residual stream. Head 2 ("induction head") uses that information to search the entire context for previous occurrences of the current token, and attends to whatever *followed* those occurrences — predicting it will follow again.
- **Requires at least two layers**: Induction heads cannot form in single-layer models because their mechanism requires K-composition — the query/key of layer-2 must read from layer-1 output. A one-layer model cannot implement this cross-layer circuit.
- **Phase change during training**: Induction heads form abruptly early in training (roughly 2.5–5B tokens for the models studied), coinciding with a sudden jump in in-context learning ability visible as a bump in the training loss curve. Before this transition: <0.15 nats of in-context learning. After: ~0.4 nats, constant for the rest of training and constant across model sizes.
- **Formal definition by behavior**: An induction head is any head that, on a repeated random sequence of tokens, (1) attends to previous tokens that were followed by the current token (prefix matching) and (2) increases the logit of the attended-to token (copying).
- **Generalizes beyond literal copying**: The same heads that do exact [A][B]…[A]→[B] copying also perform "fuzzy" matching — completing [A*][B*]…[A]→[B] where A* ≈ A and B* ≈ B in embedding space. This includes abstract analogy and translation.
- **Accounts for most in-context learning**: Six lines of evidence (co-occurrence with ICL improvement, co-perturbation of architecture, direct ablation, examples of generality, mechanistic plausibility, continuity across scales) together constitute strong evidence that induction heads are the primary mechanistic source of in-context learning.
- **Safety-relevant**: Induction heads are an example of a capability that "phase-changes" into existence abruptly. Understanding this mechanism provides a template for studying how emergent dangerous capabilities might arise.

## Detail

### The Mechanism

The induction head circuit requires two attention heads in different layers:

**Layer 1: Previous Token Head**
- Attends primarily to the token at position (i-1) when processing position i.
- Writes the identity (embedding) of token (i-1) into the residual stream at position i.
- This is a K-composition setup: its output will be read by the key circuit of the layer-2 induction head.

**Layer 2: Induction Head**
- The key circuit reads not just the current token x_i but also the information written by the previous token head — effectively reading both "what is the current token" and "what token preceded it."
- This allows it to search the context for positions where the same pattern occurred before: positions j such that token (j-1) = token (i-1) and token j = token i.
- When it finds such a position, it attends to token (j+1) — the token that followed the previous occurrence.
- Its OV circuit copies that attended token's identity into the logits, increasing the probability of token (j+1) as the prediction.

Together: wherever the model has seen [A][B] earlier in context, when it sees [A] again later, the induction head circuit causes it to predict [B].

**Mathematical specification**: The circuit implements W_U W_OV^{h2} W_E applied to the position (j+1) token, with the attention pattern A^{h2} A^{h1} selecting that position. This is the "virtual attention head" from the path expansion: (A^{h2} A^{h1}) ⊗ (W_OV^{h2} W_OV^{h1}).

### The Phase Change

Training on 34 transformer models of varying size and architecture revealed a consistent pattern:

- In-context learning (measured as loss at token 500 minus loss at token 50) improves abruptly within a narrow window early in training.
- At the same point, induction heads form: before the transition, no heads exhibit prefix-matching + copying on random repeated sequences; after, a clear cluster does.
- The transition happens earlier (fewer training tokens) for larger models.
- Models with only one layer never undergo this transition — consistent with the mechanistic requirement for two layers.

**Co-perturbation experiment**: Modifying the transformer architecture to prevent induction heads from forming (or to delay their formation) causes the in-context learning improvement to be delayed by exactly the same amount. This is causal evidence, not mere correlation.

**Ablation**: Directly "knocking out" induction heads in small models reduces in-context learning by an amount matching their contribution — strong causal evidence for small attention-only models.

### Generalization Beyond Literal Copying

Induction heads are defined narrowly (literal [A][B]…[A]→[B] on random tokens), but empirical observation shows the same heads performing:

- **Translation**: Given "maison = house" early in context, attending to "house" when "maison" recurs — implementing word-by-word translation as a form of fuzzy [A*][B*]…[A]→[B] where A and A* are the same word in different languages.
- **Abstract analogy**: Completing analogical patterns involving abstract relationships, not just token-level similarity.
- **Fuzzy matching**: Attending to tokens semantically similar to the current token (not just identical), suggesting the query and key circuits operate in a space where nearby directions correspond to semantically related tokens.

The mechanistic reason this is possible: in larger models with richer residual stream representations, the "token identity" that the previous token head writes may itself encode semantic features. The induction head's key circuit then does approximate nearest-neighbor search in feature space rather than exact token matching.

### Evidence Summary

The six lines of evidence from Olsson et al. (2022), ordered by strength:

1. **Macroscopic co-occurrence**: Induction heads form simultaneously with in-context learning improvement. Observed in all models with ≥2 layers; not in 1-layer models. Strong correlation, across 34 models.

2. **Macroscopic co-perturbation**: Architectural changes that shift when induction heads form shift ICL improvement identically. This is the strongest evidence: a perturbation moves both phenomena together.

3. **Direct ablation**: Knocking out induction heads reduces ICL significantly in small models. Strong causal evidence for small attention-only models; harder to isolate in large models with MLP layers.

4. **Examples of generality**: Same heads do fuzzy matching, translation, abstract analogy. Weakens the concern that induction heads only handle literal token copying.

5. **Mechanistic plausibility**: For small models, the complete mechanism is understood. The K-composition circuit naturally extends to fuzzy matching if the previous-token head writes rich features rather than raw token identity.

6. **Continuity from small to large**: Behaviors related to induction heads (per-token loss structure, presence of the phase change, head behaviors) are smoothly continuous as model size scales from small attention-only to large full models. The simplest explanation is that the mechanism is the same.

**Confidence**: Strong, causal evidence for small attention-only models. Medium, correlational evidence for large models with MLPs. The gap is not a contradiction — it reflects the difficulty of causal analysis in large models, not evidence against the hypothesis.

### Per-Token Loss Analysis

A useful diagnostic tool introduced by Olsson et al.: represent each model as a vector of per-token log-likelihoods across a fixed test set, then apply PCA to the space of such vectors across training snapshots. This allows visualizing training trajectories and the phase change.

The phase change appears as a sudden movement in this PCA space, with the direction of movement corresponding to improved prediction at high token indices (far into the context) relative to low indices — exactly the signature of in-context learning.

### Why This Matters for Safety

Induction heads are a proof of concept that:
1. A specific identifiable circuit can be responsible for a major capability (in-context learning).
2. Capabilities can emerge as phase transitions rather than gradual development.
3. Phase transitions can be studied mechanistically — the circuit forming the transition can be identified and its formation tracked during training.

If dangerous capabilities (deception, reward hacking, situational awareness) also emerge via phase transitions and can be traced to specific circuits, then early detection becomes possible. Induction heads provide the template for what this would look like.

## Connections

- [[Circuits Framework]] — Induction heads are the canonical two-layer composition in the framework; K-composition is the key mechanism.
- [[Mechanistic Interpretability]] — The most complete mechanistic account in transformer language models; the benchmark other circuit analyses aim to match.
- [[Superposition]] — Induction heads operate in the residual stream, which is in superposition; the circuit works despite this because attention pattern computation (A) and information movement (W_OV) are separable.
- [[Scaling Laws]] — In-context learning (the capability explained by induction heads) is one of the most studied scaling phenomena; mechanistic interpretability now provides a circuit-level account.
- [[Attention Mechanism]] — Induction heads are a specific configuration of the QK and OV circuits across two attention layers.

## Open Questions

- Are there analogous "meta-circuits" for other in-context learning capabilities beyond pattern matching — e.g., few-shot classification, chain-of-thought reasoning?
- How does the induction head mechanism change as model size increases and residual streams become richer? Do the same two heads still do the work, or does it distribute?
- The phase change in induction head formation is one of the best-understood emergent capability transitions. What determines when it happens? Can it be predicted or accelerated?
- Do induction heads participate in forming longer in-context dependencies, or do other circuits handle those? What is the architecture of in-context learning beyond the first ~500 tokens?
- Could a model be trained to not form induction heads? What capability would be lost, and what safety properties might that enable?

## Sources

- `elhage-framework-2021` — Elhage et al. (2021). "A Mathematical Framework for Transformer Circuits." Transformer Circuits Thread.
- `olsson-induction-heads-2022` — Olsson et al. (2022). "In-context Learning and Induction Heads." Transformer Circuits Thread / arXiv:2209.11895.
