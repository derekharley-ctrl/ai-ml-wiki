---
title: "Constitutional AI"
type: concept
tags: [alignment, rlaif, anthropic, safety, self-critique]
created: 2026-04-07
updated: 2026-04-07
sources: [bai-constitutional-ai-2022]
related: [[RLHF]], [[RLAIF]], [[Alignment]], [[InstructGPT]], [[Anthropic]]
status: current
---

## Summary

Constitutional AI (CAI) is Anthropic's method for training harmless AI systems without requiring human-labeled harmlessness data. A set of principles (the "constitution") guides the model to critique and revise its own outputs in a supervised phase, then AI-generated preference judgments replace human annotators in the RL phase (RLAIF). Achieves comparable alignment quality to RLHF at dramatically lower labeling cost.

**Paper:** Bai et al. (Anthropic, 2022), arXiv:2212.08073

## Key Points

- Replaces human harm-labeling with **AI feedback** — the model evaluates its own outputs against constitutional principles
- Two phases: (1) supervised self-critique and revision, (2) RL with AI-generated preference labels
- The "constitution" is the only human input — a list of principles like "choose the response that is least likely to cause harm"
- Produces models that are non-evasive — they engage with difficult topics rather than refusing everything
- Enables **transparent** AI decision-making: the constitution is explicit and auditable
- The RLAIF variant scales better than pure RLHF since AI labels are cheap to generate

## The Two Phases

### Phase 1: Supervised Learning with Self-Critique

1. Sample initial model outputs (including harmful ones, via red-teaming prompts)
2. Ask the model to **critique** each output against a constitutional principle
3. Ask the model to **revise** the output to address the critique
4. Repeat critique-revision up to N times
5. Fine-tune the model on the final revised outputs (supervised)

### Phase 2: RLAIF (RL from AI Feedback)

1. Generate pairs of responses to the same prompt
2. Ask the model (or a separate "feedback model") which response better follows a constitutional principle
3. Use these AI-generated preference labels to train a **preference model**
4. Fine-tune with RL using the preference model as reward signal

## Difference from RLHF

| | RLHF | Constitutional AI |
|--|------|-------------------|
| Preference labels | Human annotators | AI model |
| Harmlessness signal | Human harm ratings | Constitutional principles |
| Scalability | Limited by human labeling | Scales cheaply |
| Transparency | Implicit human preferences | Explicit written constitution |
| Evasion behavior | Models often over-refuse | Models engage non-evasively |

## Connections

- [[RLHF]] — predecessor; CAI replaces the human labeling component with RLAIF
- [[Alignment]] — CAI is a specific alignment technique
- [[Anthropic]] — developed by Anthropic; underlies Claude models

## Sources

- `bai-constitutional-ai-2022` — arXiv:2212.08073
