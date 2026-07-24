---
title: "nanoGPT"
type: concept
tags: [codebase, education, pretraining, gpt, karpathy]
created: 2026-06-25
updated: 2026-06-25
sources: [karpathy-nanochat-2025]
related: [[nanochat]], [[Andrej Karpathy]], [[Pre-Training]], [[Transformer Architecture]], [[GPT Family (OpenAI)]]
status: stub
---

## Summary

nanoGPT is [[Andrej Karpathy]]'s minimal, readable codebase for **pretraining** GPT-style decoder-only Transformers — the direct predecessor of [[nanochat]]. Where nanoGPT covers only the pretraining stage (next-token prediction from a corpus to a base model), nanochat extends the same minimalist philosophy across the entire chat-model lifecycle (tokenization, SFT, RL, eval, inference, UI). nanoGPT is also the namesake and conceptual root of the broader "nano" lineage, including Keller Jordan's **modded-nanoGPT**, which gamified nanoGPT pretraining with a metrics-driven speedrun leaderboard — an idea nanochat adopts for its "time-to-GPT-2" leaderboard.

## Key Points

- Minimal GPT **pretraining** in a small, hackable PyTorch codebase.
- Predecessor to [[nanochat]]; nanochat reuses the philosophy and some pretraining implementation ideas.
- **modded-nanoGPT** (Keller Jordan) is a community fork that introduced the speedrun/leaderboard format and popularized the [[Muon Optimizer]].

## Connections

- [[nanochat]] — successor; full-stack rather than pretraining-only.
- [[Muon Optimizer]] — surfaced via the modded-nanoGPT speedrun community.
- [[Pre-Training]] — nanoGPT is a canonical minimal implementation.

## Open Questions

- Stub seeded from the nanochat source. Specifics (model sizes, supported datasets, exact lineage to modded-nanoGPT) should be confirmed from the nanoGPT repo directly.

## Sources

- karpathy-nanochat-2025
