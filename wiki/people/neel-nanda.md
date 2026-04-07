---
title: "Neel Nanda"
type: person
tags: [interpretability, mechanistic-interpretability, transformers, anthropic, deepmind, transforemrlens, grokking]
created: 2026-04-07
updated: 2026-04-07
sources: [elhage-framework-2021, olsson-induction-heads-2022]
related: [[Mechanistic Interpretability]], [[Circuits Framework]], [[Induction Heads]], [[Superposition]], [[Anthropic]], [[Chris Olah]]
status: current
---

## Summary

Neel Nanda is a leading mechanistic interpretability researcher, known for co-authoring two foundational Transformer Circuits Thread papers at Anthropic and for creating TransformerLens — the primary open-source library for mechanistic interpretability research. He is one of the most prolific contributors to making interpretability research accessible, through both tooling and extensive educational writing. After Anthropic, he joined Google DeepMind's mechanistic interpretability team.

## Key Contributions

### Foundational Papers (Anthropic)
- **Mathematical Framework for Transformer Circuits** (Elhage et al., 2021) — co-author; established the QK/OV decomposition, virtual weights, path expansion, and the residual stream framing. The foundational mathematical language of the field.
- **In-context Learning and Induction Heads** (Olsson et al., 2022) — co-author; provided six lines of evidence that induction heads are the primary mechanism of in-context learning; documented the phase-change formation during training.

### TransformerLens
Created and maintains TransformerLens, a Python library for mechanistic interpretability of GPT-style language models. Key features:
- **Activation caching**: store and access all intermediate residual stream states, attention patterns, and MLP activations
- **Hook-based interventions**: patch any activation at any position with arbitrary functions
- **Logit lens**: project intermediate embeddings onto the vocabulary at any layer to see what the model is "thinking" mid-computation
- **Wide model support**: most open-weight transformer architectures

TransformerLens lowered the barrier to entry for interpretability research substantially; most published mechanistic interpretability work since 2022 uses it.

### Grokking Research
Investigated the phenomenon of **grokking** — sudden generalization appearing late in training on algorithmic tasks (modular arithmetic) well after overfitting. Key findings:
- Grokking is caused by the model learning a genuine generalizing algorithm (e.g., Fourier frequency representations for modular addition) after initially memorizing training data
- The transition corresponds to internal circuits forming — connecting grokking to the broader circuits hypothesis
- Grokking demonstrates that capabilities can emerge from weights suddenly, making it a model system for studying emergent abilities

### Monosemanticity and Feature Work
Early contributor to research on finding monosemantic (interpretable, single-concept) features in neural networks. The scaling monosemanticity work (Anthropic) that followed builds on his earlier probing and feature identification research.

## Affiliations

| Period | Organization |
|---|---|
| ~2021–2023 | [[Anthropic]] — Transformer Circuits Thread |
| 2023+ | Google DeepMind — mechanistic interpretability team |

## Educational Contributions

Neel Nanda has produced an unusually large volume of accessible MI content:
- Comprehensive blog posts and tutorials on mechanistic interpretability
- The "200 Concrete Open Problems in Mechanistic Interpretability" post — a widely-used research agenda document
- Regular video lectures and workshop sessions at AI safety and interpretability events

## Connections

- [[Mechanistic Interpretability]] — core contributor; foundational papers and tooling
- [[Circuits Framework]] — co-author of the mathematical framework
- [[Induction Heads]] — co-discoverer of the two-head K-composition circuit
- [[Superposition]] — contributor to understanding feature geometry
- [[Chris Olah]] — mentor and collaborator; founded the circuits program Neel joined at Anthropic
- [[Anthropic]] — where foundational interpretability work was done

## Sources

- `elhage-framework-2021` — Transformer Circuits Thread
- `olsson-induction-heads-2022` — arXiv:2209.11895
