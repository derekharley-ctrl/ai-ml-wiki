---
title: "A Survey on Mixture of Experts in Large Language Models"
type: paper
tags: [moe, survey, scaling, routing, llm]
created: 2026-04-07
updated: 2026-04-07
sources: [cai-moe-survey-2024]
related: [[Mixture of Experts]], [[Expert Routing]], [[Switch Transformer]], [[Mixtral 8x7B]]
status: draft
---

## Summary

Comprehensive survey of MoE methods in LLMs published in IEEE Transactions on Knowledge and Data Engineering (2025). Proposes a novel taxonomy of MoE approaches, compiles open-source implementations and hyperparameter configurations, and covers both algorithmic and systems-level design. Serves as the primary reference for orienting in the MoE literature.

## Key Points

- arXiv: 2407.06204 | IEEE TKDE 2025
- Authors: Weilin Cai, Juyong Jiang, Fan Wang, Jing Tang, Sunghun Kim, Jiayi Huang
- Submitted June 26, 2024
- Core thesis: MoE enables substantial model scaling with minimal computation overhead — critical for the next generation of LLMs
- Provides the most systematic taxonomy of MoE methods available at time of publication
- Maintains a GitHub resource repository for ongoing updates

## Detail

### Contributions

1. **Structural overview** of MoE layer architecture (router, experts, gating)
2. **Novel taxonomy** — systematic classification of MoE approaches across routing, load balancing, expert design, and training strategies
3. **Comprehensive coverage** of both algorithmic (routing, training) and systemic (parallelism, inference) design aspects
4. **Practical compilation** of open-source implementations, reported hyperparameters, and empirical comparisons
5. **Application analysis** across NLP tasks, multimodal systems, and specialized domains

### Why It Matters

Prior to this survey, MoE literature was fragmented — Switch Transformers, GShard, ST-MoE, Mixtral, DeepSeek papers each introduced pieces without a unified framework. This paper provides the conceptual map.

## Connections

- [[Mixture of Experts]] — the concept this paper surveys
- [[Expert Routing]] — taxonomy of routing mechanisms
- [[Switch Transformer]] — key paper covered in survey
- [[Mixtral 8x7B]] — major open-source model covered

## Open Questions

- Does the taxonomy hold for post-2024 models (DeepSeek-V3, GPT-OSS)?
- How do the hyperparameter recommendations compare to what practitioners have found empirically?

## Sources

- `cai-moe-survey-2024` — arXiv:2407.06204
