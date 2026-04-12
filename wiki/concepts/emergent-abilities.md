---
title: "Emergent Abilities"
type: concept
tags: [scaling, emergence, capabilities, phase-change, benchmarks]
created: 2026-04-12
updated: 2026-04-12
sources: [kaplan-scaling-laws-2020, hoffmann-chinchilla-2022, deepseek-r1-2025, olsson-induction-heads-2022]
related: [[Scaling Laws]], [[Reasoning Models]], [[Induction Heads]], [[Benchmarks Overview]], [[Transformer Era]]
status: draft
---

## Summary

Emergent abilities are capabilities that appear in LLMs only above a certain scale threshold and are absent (or near-random) in smaller models. The term was popularized by Wei et al. (2022), who documented dozens of tasks on which models showed sharp, unpredicted jumps in performance as parameter count crossed some threshold. Emergent abilities are scientifically important because they challenge the smooth power-law narrative of [[Scaling Laws]] — if capabilities genuinely switch on discontinuously, the performance of very large models is harder to forecast from small-model experiments. The debate over whether emergence is real or a measurement artifact is active and unresolved.

## Key Points

- **Definition:** A capability is "emergent" if it is not present at small scale and appears sharply (rather than gradually) at larger scale, without explicit training toward that capability.
- **Examples:** Multi-step arithmetic, chain-of-thought reasoning, analogical reasoning, code generation at zero-shot.
- **The Wei et al. (2022) finding:** Across 137 tasks on BIG-Bench, many show near-random performance until a scale threshold, then jump to far-above-random within a small parameter increase.
- **The measurement artifact hypothesis (Schaeffer et al., 2023):** Emergent abilities may be a consequence of nonlinear, discontinuous evaluation metrics. If you measure on a per-token basis (a smooth metric), the curve is smooth; if you measure "is the full answer exactly right?" (a hard threshold metric), the same underlying capability appears to jump. This would make emergence a property of how we measure, not of model internals.
- **Grokking as a mechanistic counterpart:** [[Induction Heads]] and grokking (Neel Nanda's work) show that circuits *do* form discontinuously during training — suggesting some real phase-change behavior exists even if benchmark-level emergence is partly a measurement artifact.
- **Safety relevance:** If dangerous capabilities (e.g., deception, situational awareness, bioweapon assistance) emerge suddenly rather than gradually, monitoring and capability evaluations need to detect them before deployment, not after.

## The Core Debate

### "Emergence is real"
- Model internals change discontinuously: induction heads form in a phase transition during training (see [[Induction Heads]]); grokking shows sudden generalization after prolonged memorization.
- Qualitatively new behaviors (few-shot chain-of-thought, tool use, code execution) appear at scale thresholds without gradient signal pointing at them.
- Practitioners repeatedly observe that moving from e.g. 7B → 70B produces qualitative, not just quantitative, behavioral changes.

### "Emergence is a measurement artifact"
- Schaeffer, Miranda, and Koyejo (2023) showed that changing MMLU from exact-match to probabilistic scoring eliminates apparent phase transitions; the underlying capability curve is smooth.
- The definition of "emergent" is relative to the choice of benchmark and metric — change the metric, change whether something looks emergent.
- Neural scaling law curves are smooth in loss; discontinuities at task level may just be where the loss crosses a threshold needed for the task.

### Current state
Both sides capture something real. The measurement-artifact critique is correct that many reported emergent abilities are artefacts of hard thresholding. But mechanistic evidence (induction heads, grokking) shows genuine phase transitions in internal representations. The reconciliation: the capability gradient is smooth; the expression of that capability on discrete tasks is threshold-gated.

## Relationship to Scaling Laws

[[Scaling Laws]] predict smooth, continuous improvement in cross-entropy loss. Emergent abilities appear to contradict this by showing discontinuous improvement in task accuracy. The resolution: **loss is smooth; task performance is not.** Any task that requires all of several sub-capabilities to succeed simultaneously will appear to jump once the last sub-capability crosses its threshold — even if each sub-capability improved gradually.

## Safety Implications

If genuinely dangerous capabilities (sophisticated deception, autonomous replication, CBRN assistance) are emergent:
1. They may not be detectable in smaller models used for pre-deployment testing.
2. The jump could be sharp enough that a model that "passes" at scale N fails dangerously at scale 2N.
3. The [[Circuits Framework]] and mechanistic interpretability work offer the most principled path to early detection: monitoring for the formation of specific circuits rather than waiting for behavioral thresholds to be crossed.

## Connections

- [[Scaling Laws]] — The smooth-power-law picture that emergent abilities complicate.
- [[Induction Heads]] — A mechanistic example of a capability that forms discontinuously during training.
- [[Benchmarks Overview]] — Benchmark metric choice determines whether a capability looks emergent.
- [[Reasoning Models]] — Extended chain-of-thought reasoning is often cited as an emergent capability at scale.
- [[Circuits Framework]] — The interpretability lens for detecting capability formation early.

## Open Questions

- Can the measurement-artifact hypothesis fully account for all documented emergent abilities, or do some survive careful probabilistic measurement?
- Are there reliable behavioral signals that predict emergent dangerous capability before it manifests?
- Does emergence still occur when training is explicitly scaled with Chinchilla-optimal compute? Or was it partly a consequence of the undertrained pre-Chinchilla model regime?

## Sources

- `kaplan-scaling-laws-2020` — Background on smooth power-law scaling.
- `hoffmann-chinchilla-2022` — Chinchilla compute-optimal training context.
- `olsson-induction-heads-2022` — Mechanistic example of a phase-change capability formation.
- `deepseek-r1-2025` — Emergent reasoning in R1-Zero (no SFT) as a case study.
