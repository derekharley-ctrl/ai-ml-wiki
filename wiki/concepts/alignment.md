---
title: "Alignment"
type: concept
tags: [alignment, safety, rlhf, values, anthropic, openai]
created: 2026-04-07
updated: 2026-04-07
sources: [ouyang-instructgpt-2022, bai-constitutional-ai-2022, huggingface-rlhf-blog, rafailov-dpo-2023]
related: [[RLHF]], [[Constitutional AI]], [[Reward Model]], [[InstructGPT]], [[AI Safety]], [[Direct Preference Optimization]]
status: draft
---

## Summary

AI alignment is the problem of ensuring that an AI system's behaviour matches the intentions, values, and goals of its operators and users. In the context of LLMs: a pretrained model is a powerful next-token predictor but is not inherently helpful, harmless, or honest — it will happily produce toxic, false, or dangerous outputs if that is what follows statistically. Alignment training (RLHF, RLAIF, Constitutional AI, DPO) shapes this behaviour toward desired properties.

## Key Points

- Pretrained models are not aligned: they predict likely text, not helpful or safe text
- Alignment = fine-tuning to make model behaviour match human intent
- The "alignment tax": alignment training sometimes hurts raw capability benchmarks
- Three desiderata (Anthropic's HHH): **Helpful**, **Harmless**, **Honest**
- Key techniques: [[RLHF]], [[Constitutional AI]] (RLAIF), DPO (Direct Preference Optimization)
- Active debate: is current alignment (RLHF) sufficient for frontier models, or does it break down at high capability?

## Techniques

| Technique | Description | Key Paper |
|-----------|-------------|-----------|
| RLHF | Human preference rankings → reward model → PPO | InstructGPT (2022) |
| RLAIF / Constitutional AI | AI-generated preference labels via principles | Bai et al. (2022) |
| [[Direct Preference Optimization\|DPO]] | RL-free; reparameterizes reward as log-ratio of policy/reference; binary cross-entropy loss on preference pairs | Rafailov et al. (2023) |
| SFT | Supervised fine-tuning on demonstrations; first stage of all alignment pipelines | Various |

## Connections

- [[RLHF]] — primary alignment training method; PPO-based
- [[Direct Preference Optimization]] — RL-free alternative to RLHF; same objective without reward model or PPO loop
- [[Constitutional AI]] — Anthropic's RLAIF variant; AI-generated preference labels
- [[AI Safety]] — alignment is a subset of the broader safety problem
- [[InstructGPT]] — defining paper for RLHF-based alignment

## Open Questions

- Does RLHF produce genuine value alignment or surface-level compliance?
- Will alignment methods scale to superhuman capability?
- What is the right "constitution" — who decides the values?

## Sources

- `ouyang-instructgpt-2022`
- `bai-constitutional-ai-2022`
- `huggingface-rlhf-blog`
- `rafailov-dpo-2023`
