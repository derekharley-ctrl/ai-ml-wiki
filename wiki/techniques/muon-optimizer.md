---
title: "Muon Optimizer"
type: technique
tags: [optimization, training, pretraining, second-order, modded-nanogpt]
created: 2026-06-25
updated: 2026-06-25
sources: [karpathy-nanochat-2025]
related: [[nanochat]], [[nanoGPT]], [[Pre-Training]], [[Transformer Architecture]]
status: stub
---

## Summary

Muon is a neural-network optimizer that emerged from the **modded-nanoGPT** speedrun community (Keller Jordan and collaborators) and is used — alongside AdamW — in [[nanochat]]'s `optim.py`. Its core idea is to take the momentum update for 2D weight matrices and **orthogonalize** it (via a few Newton–Schulz iterations) before applying it, which empirically accelerates Transformer pretraining relative to AdamW alone. In practice it is typically applied to the hidden-layer weight matrices while scalar/vector parameters (embeddings, biases, norms, the output head) stay on AdamW.

## Key Points

- Name: "MomentUm Orthogonalized by Newton–Schulz."
- Operates on 2D parameter matrices; replaces the raw momentum step with its (approximately) orthogonal factor.
- Popularized by the modded-nanoGPT GPT-2 speedruns, where it cut wall-clock training time; adopted into [[nanochat]].
- Usually paired with AdamW for the parameters Muon does not handle (embeddings, norms, head).

## Connections

- [[nanochat]] — `optim.py` implements "AdamW + Muon" for single-GPU and distributed training.
- [[nanoGPT]] / modded-nanoGPT — the lineage where Muon was developed and benchmarked.
- [[Pre-Training]] — Muon's wins are demonstrated on pretraining throughput.

## Open Questions

- The exact Muon variant, hyperparameters, and parameter-group split used in nanochat are not given in the README — confirm against `nanochat/optim.py`.
- Muon post-dates this wiki's primary knowledge cutoff; the mechanism described here should be verified against the original modded-nanoGPT / Muon write-ups.

## Sources

- karpathy-nanochat-2025
