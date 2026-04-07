---
title: "Chris Olah"
type: person
tags: [interpretability, circuits, mechanistic-interpretability, anthropic, openai]
created: 2026-04-07
updated: 2026-04-07
sources: [olah-zoom-in-2020, elhage-framework-2021, elhage-superposition-2022, olsson-induction-heads-2022]
related: [[Mechanistic Interpretability]], [[Circuits Framework]], [[Superposition]], [[Induction Heads]], [[Anthropic]]
status: current
---

## Summary

Chris Olah is the principal architect of the mechanistic interpretability research program. He founded the Distill Circuits project at OpenAI (2020), which first demonstrated that neural network circuits — weight-level computational subgraphs — are interpretable and implement meaningful algorithms. He then moved to Anthropic, where he leads the Transformer Circuits Thread, extending the circuits program from vision CNNs to transformer language models. The core questions he pursues: Can neural networks be fully reverse-engineered? Can this be done systematically rather than case-by-case? What would this enable for AI safety?

## Key Points

- **Primary affiliation**: Anthropic (prior: OpenAI, Google Brain).
- **Core contribution**: The circuits framework — the claim that features (directions in activation space) connect via interpretable circuits, and that analogous circuits form universally across models.
- **Three speculative claims** (Zoom In, 2020): Features are the fundamental unit; features form circuits; circuits are universal. These became the research program.
- **Transformer Circuits Thread**: A series of technical papers (2021–present) applying circuit analysis to transformers: the Mathematical Framework (2021), Induction Heads (2022), Toy Models of Superposition (2022), and subsequent work on sparse autoencoders and feature analysis.
- **Distill**: Co-created the Distill journal for interactive, deeply explained machine learning research; pioneered the "exploratory" format for interpretability papers.
- **Safety motivation**: Interpretability as a path to systematically identifying dangerous model behaviors, rather than discovering them from outputs post-deployment.

## Connections

- [[Mechanistic Interpretability]] — Founded the program; continues to lead the primary research thread.
- [[Circuits Framework]] — Inventor of the circuits concept and its mathematical formalization for transformers.
- [[Anthropic]] — Current institutional home.
- [[Induction Heads]] — Key discovery from the Transformer Circuits Thread.
- [[Superposition]] — Core problem identified as the primary obstacle for the circuits program.

## Sources

- `olah-zoom-in-2020`, `elhage-framework-2021`, `elhage-superposition-2022`, `olsson-induction-heads-2022`
