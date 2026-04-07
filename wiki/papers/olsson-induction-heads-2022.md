---
title: "In-context Learning and Induction Heads"
type: paper
tags: [interpretability, induction-heads, in-context-learning, phase-change, transformers]
created: 2026-04-07
updated: 2026-04-07
sources: [olsson-induction-heads-2022]
related: [[Induction Heads]], [[Mechanistic Interpretability]], [[Circuits Framework]], [[Scaling Laws]], [[Transformer Architecture]]
status: current
---

## Summary

Olsson, Elhage, Nanda et al. (Anthropic, Mar 2022 / arXiv:2209.11895) present six lines of evidence for the hypothesis that induction heads — attention head pairs implementing pattern-completion — constitute the primary mechanistic source of in-context learning in transformer models of all sizes. The central finding is a "phase change" early in training during which induction heads form and in-context learning ability jumps simultaneously. The paper extends the mechanistic account of induction heads from two-layer attention-only models (from the Mathematical Framework paper) to large transformer models with MLP layers, where causal evidence is harder to obtain but correlational evidence is strong. The phase change is also studied as a model for emergent capability transitions relevant to AI safety.

## Key Points

- **Phase change discovery**: In-context learning improves abruptly during a narrow window of training (roughly 2.5–5B tokens) for models of all sizes with ≥2 layers, coinciding precisely with the formation of induction heads.
- **Induction heads defined precisely**: Any head that (1) attends to previous tokens followed by the current token (prefix matching) and (2) increases the logit of the attended-to token (copying), on a repeated random sequence.
- **Co-perturbation experiment**: Architectural changes that alter when induction heads can form cause the in-context learning improvement to shift by exactly the same amount — strongest causal evidence.
- **Ablation**: Directly knocking out induction heads reduces in-context learning significantly in small models.
- **Fuzzy generalization**: The same induction heads that do literal [A][B]…[A]→[B] copying also perform translation, abstract analogy, and semantic pattern completion — "nearest neighbor" in feature space rather than exact token matching.
- **Continuity across scales**: Behaviors related to induction heads are smoothly continuous from 2-layer attention-only models to large transformer models with MLP layers. The simplest explanation is the same mechanism.
- **In-context learning defined as**: loss(token 500) − loss(token 50), averaged over examples. Before phase change: <0.15 nats. After: ~0.4 nats, constant across model sizes (except 1-layer models where it barely forms).
- **Safety relevance**: The phase change is a template for studying emergent capability transitions — understanding one gives generalizable lessons for anticipating dangerous capability emergence.

## Detail

### Background

In-context learning — the ability of models to improve prediction as context length increases — was noted in GPT-2, became prominent in GPT-3, and is a defining property of large language models. The paper focuses on the "macro" definition: decreasing loss at increasing token indices, rather than the "micro" definition of few-shot performance on specific tasks.

### Induction Head Mechanism (Recap from Framework Paper)

The induction head circuit requires two attention heads across two layers:

**Previous token head (layer L1)**: Attends to position i-1 when processing position i. Writes token (i-1)'s identity into position i's residual stream.

**Induction head (layer L2)**: Key circuit reads the information written by the previous token head — effectively reading "what token preceded the current token." This allows it to search for positions j in the context where (token j) = (current token) and (token j-1) = (preceding token). When found, attends to position j+1 and copies its identity to the logits.

The mechanism is K-composition: the layer-2 head's key circuit uses the layer-1 head's output. This is why induction heads require at least two layers and cannot form in 1-layer models.

### The Phase Change

**Measurement**: In-context learning score = loss(token 500) − loss(token 50). Positive values indicate that more context improves prediction.

**Finding**: All models with ≥2 layers (regardless of size, from small attention-only to large models with MLP layers) show a sudden jump in this score during training. The jump:
- Happens in a narrow window (~2.5–5B tokens for the models studied)
- Happens earlier for larger models
- Brings ICL score from <0.15 nats to ~0.4 nats
- Remains constant at ~0.4 nats for the rest of training
- Does not increase with model size after the jump (same magnitude improvement across scales)

Simultaneously, induction heads form: heads that before the transition show no prefix-matching or copying behavior on random sequences; after the transition, a clear subset of heads strongly exhibits both properties.

**Per-token loss analysis** (a diagnostic tool introduced in this paper): represent each training snapshot as a vector of log-likelihoods over 10,000 random tokens; apply PCA. Training trajectories visualized in PCA space show the phase change as a sudden direction shift — the model abruptly moves in the direction corresponding to lower loss at late token positions.

### Six Lines of Evidence

**Argument 1 (Macroscopic co-occurrence)**: Induction head formation and ICL improvement co-occur at the same point in training, across 34 models of varying architecture and size. Correlation is tight but could be confounded.

**Argument 2 (Macroscopic co-perturbation)**: Modify the architecture to shift when induction heads can form (e.g., by changing something that makes K-composition easier or harder) → the ICL improvement shifts by exactly the same amount. This is strong causal evidence.

**Argument 3 (Direct ablation)**: In small attention-only models, replace induction head outputs with zero (or with the output of a "dummy" head that doesn't do induction). ICL score drops significantly — by roughly the amount attributable to induction. Strongest for small models; very difficult to perform cleanly in large models with MLP interactions.

**Argument 4 (Examples of generality)**: Identify induction heads in large models by their random-sequence behavior (narrowly defined). Then test these same heads on:
- Translation tasks (French → English few-shot examples in context)
- Abstract analogy completion
- Semantic pattern matching

The same heads that do literal copying also perform these more abstract operations. This addresses the concern that "induction heads explain only literal copying, not real in-context learning."

**Argument 5 (Mechanistic plausibility)**: For small models, the complete K-composition mechanism is understood. The mechanism naturally generalizes to fuzzy matching if the "previous token head" writes rich feature representations rather than raw token identity — the induction head's key circuit then does approximate nearest-neighbor search in feature space. This is mechanistically plausible for larger models where earlier layers produce richer representations.

**Argument 6 (Continuity)**: Quantities related to induction head behavior (strength of prefix matching, copying score, ICL score, phase change timing) are smoothly continuous as model size scales from tiny attention-only models to large models with MLP layers. The simplest explanation: the mechanism is the same, just operating on richer representations.

### Confidence Assessment

| | Small Attention-Only | Small with MLPs | Large Models |
|---|---|---|---|
| Contributes some ICL | Strong, causal | Strong, causal | Medium, correlational |
| Contributes majority of ICL | Strong, causal | Medium, causal | Medium, correlational |

The gap in confidence for large models is not evidence against the hypothesis — it reflects the difficulty of causal analysis, not a contradiction.

### Safety Implications

**Phase changes and dangerous capability emergence**: Neural network capabilities sometimes emerge abruptly as models train or scale (multi-digit addition, etc.). Sudden capability emergence is a safety concern because it makes monitoring and safety testing based on current behavior unreliable for future behavior.

The induction head phase change is the most thoroughly studied emergent capability transition. Lessons:
1. Phase changes can be predicted and tracked by monitoring specific internal structures (induction heads forming).
2. Phase changes correlate with specific architectural properties (K-composition; requires ≥2 layers).
3. Co-perturbation experiments can establish causal relationships.

This could be a template for studying the emergence of dangerous capabilities: rather than waiting to observe dangerous behavior, track the formation of circuits that implement dangerous algorithms.

**In-context learning and mesa-optimization**: In-context learning is of special safety relevance because in-context "learning" at test time could be a mechanism for "mesa-optimization" — the model learning or optimizing at inference time in ways not visible during training. If induction heads are the primary mechanism and they work via pattern completion rather than genuine gradient descent, this may be a relatively benign form of in-context adaptation. But the generalization to abstract analogy completion raises questions about how far in-context optimization extends.

### Key Methodological Contributions

**Per-token loss vectors**: A model's functional behavior (as opposed to its parameters) can be represented as a high-dimensional vector of per-token log-likelihoods. PCA over these vectors across training snapshots reveals training dynamics independent of parameterization — two models with very different weights but similar behavior will be close in this space. This is a general tool for comparing models and tracking training transitions.

**Random sequence tests for induction**: Testing induction head behavior on completely random repeated sequences (not natural text) cleanly isolates the pattern-completion behavior from any semantic knowledge. A head exhibiting this behavior on random sequences genuinely implements induction rather than having learned specific n-gram statistics.

## Connections

- [[Induction Heads]] — This paper is the primary source for the induction heads concept page.
- [[Circuits Framework]] — Extension of the Elhage et al. 2021 framework; adds empirical evidence for large models.
- [[Mechanistic Interpretability]] — Key paper establishing that a single identifiable circuit can account for a major capability (in-context learning).
- [[Scaling Laws]] — In-context learning is one of the central scaling phenomena; this paper provides a circuit-level mechanistic account.

## Open Questions

- For large models with MLP layers, is the same K-composition mechanism responsible for the majority of ICL, or have MLP layers taken over part of the role?
- What determines the exact timing of the phase change? Why does it happen at ~2.5–5B tokens for the models studied?
- Are there analogous phase changes for other capabilities? What are the corresponding circuits?
- Can the co-perturbation methodology be applied to larger models to establish stronger causal evidence?
- Do induction heads explain in-context learning in models fine-tuned with RLHF, or does fine-tuning alter the relevant circuits?

## Sources

- `olsson-induction-heads-2022` — This paper. Olsson, Elhage, Nanda et al. (Anthropic, Mar 2022). Transformer Circuits Thread / arXiv:2209.11895.
