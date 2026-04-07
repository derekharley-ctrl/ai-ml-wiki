---
title: "Codex"
type: model
tags: [code-generation, codex, gpt, fine-tuning, github-copilot]
created: 2026-04-07
updated: 2026-04-07
sources: [chen-codex-2021]
related: [[HumanEval]], [[GPT-OSS 120B]], [[Llama Family]], [[LoRA]], [[Scaling Laws]]
status: current
---

## Summary

Codex is OpenAI's family of code generation models, introduced in Chen et al. (2021). The base model is GPT-3 fine-tuned on 159 GB of filtered GitHub Python. At 12B parameters, it achieves 28.8% pass@1 on HumanEval — compared to 0% for GPT-3 (175B), demonstrating that domain fine-tuning is ~20× more parameter-efficient than raw scale for code tasks. Codex powers GitHub Copilot (a multilingual variant) and directly established the template for all subsequent code LLMs.

## Key Points

- Architecture: GPT-3 decoder-only Transformer. Largest published variant: 12B parameters.
- Training: Fine-tuned on 159 GB of filtered GitHub Python (100B tokens).
- Custom tokenizer: whitespace tokens for indentation; ~30% token reduction vs. standard GPT-3 tokenizer.
- 4,096 token context window.
- Key finding: GPT-J (6B general) ≈ Codex-300M (20× fewer params). Fine-tuning beats scaling for domain-specific tasks.
- Introduced HumanEval benchmark and the unbiased pass@k estimator — both now field standards.
- Variants: Codex-S (supervised fine-tune on ~50K verified functions; +6.5 pp pass@1), Codex-D (docstring generation from code).

## Architecture

| Aspect | Detail |
|---|---|
| Base | GPT-3 decoder-only Transformer |
| Max size | 12B parameters |
| Sizes evaluated | 12M, 25M, 42M, 85M, 300M, 679M, 2.5B, 12B |
| Context window | 4,096 tokens |
| Tokenizer | Custom whitespace tokens for Python indentation |
| Training data | 159 GB filtered GitHub Python (54M repos, May 2020 snapshot) |
| Training tokens | 100B |

## Performance

| Model | pass@1 | pass@100 |
|---|---|---|
| Codex-12B (base) | 28.8% | 72.3% |
| Codex-S-12B (SFT) | 37.7% | — |
| GPT-3 175B (baseline) | 0% | 0% |

With 100 samples, Codex-12B solves **70.2% of HumanEval problems** — the basis for GitHub Copilot's suggestion ranking strategy.

## Historical Significance

Codex (July 2021) preceded and motivated:
- **GitHub Copilot** (June 2021 preview, October 2022 GA): the first mainstream LLM coding product, reaching millions of users.
- **All subsequent code LLMs**: StarCoder, CodeLlama, DeepSeek-Coder, Qwen2.5-Coder all follow the same fine-tune-on-code paradigm.
- **HumanEval benchmark**: still the most cited code generation benchmark, now extended as HumanEval+ via EvalPlus.

## Connections

- [[HumanEval]] — Benchmark introduced alongside Codex; see that page for full evaluation details.
- [[Scaling Laws]] — Codex confirms power-law scaling in the code domain; the fine-tuning multiplier is a domain-specific scaling law effect.
- [[GPT-OSS 120B]] — OpenAI's 2025 open-weight MoE; successor generation to Codex-era models.
- [[Llama Family]] — Meta's open-weight models followed the same fine-tune-for-code recipe with CodeLlama.

## Open Questions

- Is the ~20× fine-tuning efficiency advantage over general models stable at larger scales (>12B)?
- How much of Codex's performance reflects memorisation of GitHub code vs. generalised code reasoning?
- The alignment gap (semantically wrong despite syntactic correctness) grows with model size — does this saturate or continue?

## Sources

- chen-codex-2021
