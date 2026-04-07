---
title: "Llama Family"
type: model
tags: [meta, open-weight, decoder-only, llama, foundational]
created: 2026-04-07
updated: 2026-04-07
sources: [touvron-llama2-2023, meta-llama3-blog-2024, meta-llama31-blog-2024]
related: [[Transformer Architecture]], [[RLHF]], [[Grouped-Query Attention]], [[Mixture of Experts]], [[QLoRA]], [[LoRA]]
status: current
---

## Summary

The Llama family is Meta's series of open-weight decoder-only transformer models. Starting with Llama 1 (2023), it has become the dominant base model for open-source fine-tuning, research, and deployment. Llama 2 introduced RLHF-aligned chat variants and GQA; Llama 3 expanded to 15T training tokens and 128K context (3.1); Llama 3.1 405B is the largest openly available dense model as of mid-2024. Permissive licensing (with scale restrictions for Llama 2; more open for Llama 3) made it the foundation for most open-weight ecosystem work.

## Model Generations

### Llama 2 (July 2023)

**Sizes:** 7B, 13B, 34B, 70B | **Variants:** Base + Chat (RLHF-tuned)

| Spec | Value |
|------|-------|
| Context length | 4,096 tokens |
| Training tokens | 2.0 trillion |
| Attention | GQA (70B); MHA (smaller) |
| License | Llama 2 Community License (commercial ok; >700M MAU requires separate agreement) |
| Training period | Jan–Jul 2023 |

**Alignment:** Chat variants trained with SFT + RLHF. Documented in detail in the paper (Touvron et al., 2023, arXiv:2307.09288). One of the first open models with a fully documented RLHF recipe.

**Key benchmarks (70B):**
- MMLU: 68.9%
- HumanEval: 37.5%
- GSM8K: 35.2%
- TruthfulQA: 64.1%

### Llama 3 (April 2024)

**Sizes:** 8B, 70B (plus 400B+ still training at release)

| Spec | Value |
|------|-------|
| Context length | 8,192 tokens (base) |
| Training tokens | 15+ trillion (7× Llama 2) |
| Tokenizer | 128K vocabulary (15% fewer tokens than Llama 2) |
| Attention | GQA (both sizes) |
| Code training data | 4× more than Llama 2 |

**Key improvements over Llama 2:**
- Substantially reduced false refusals
- Better reasoning and code generation
- 128K vocabulary tokenizer (more efficient for code and multilingual)
- Combined post-training: SFT + rejection sampling + PPO + DPO

**70B instruction model** outperforms Claude Sonnet, Mistral Medium, and GPT-3.5 in human evals across 12 real-world tasks.

### Llama 3.1 (July 2024)

**Sizes:** 8B, 70B, 405B

| Spec | Value |
|------|-------|
| Context length | **128K tokens** (16× Llama 3) |
| 405B training | 15T+ tokens on 16,000 H100 GPUs |
| Multilingual | 8 languages (8B and 70B) |
| Architecture | Standard decoder-only (no MoE — deliberate choice for stability) |
| Licensing | Outputs may be used to improve other models |

**405B** is the largest openly available dense model. Benchmarks competitive with GPT-4, GPT-4o, Claude 3.5 Sonnet.

**Agentic stack:** Llama Stack (standardised interfaces), Llama Guard 3 (multilingual safety), Prompt Guard (injection filtering).

## Architecture Notes

All Llama models are **decoder-only transformers** using:
- **RoPE** positional embeddings (rotary, enabling length extrapolation)
- **SwiGLU** activation in FFN layers
- **RMSNorm** (pre-norm) instead of LayerNorm
- **GQA** (Grouped-Query Attention) for inference efficiency — fewer KV heads than Q heads, reducing KV cache size

Meta deliberately chose **dense architecture** for Llama 3.1 over MoE for training stability — a contrast with [[GPT-OSS 120B]] and [[DeepSeek-V3]] which use MoE at similar parameter budgets.

## Why Llama Matters for the Ecosystem

1. **Most fine-tuned base model**: The majority of open-source fine-tuned models (Vicuna, WizardLM, Guanaco, Orca, etc.) use Llama as base
2. **LoRA/QLoRA target**: Most PEFT fine-tuning tutorials and tooling target Llama
3. **Research baseline**: Academic papers benchmark against Llama variants
4. **Chinchilla compliance**: Llama 3's 15T token training is far beyond Chinchilla-optimal for its sizes — demonstrating that over-training (beyond compute-optimal) produces better inference-time models when deployment cost matters

## Connections

- [[RLHF]] — Llama 2 Chat training; documented in detail
- [[Grouped-Query Attention]] — used across Llama 2 70B and all Llama 3
- [[QLoRA]] — Guanaco (QLoRA paper) used Llama as its base; Llama is the primary QLoRA target
- [[LoRA]] — Llama is the dominant LoRA fine-tuning base
- [[Scaling Laws]] — Llama 3's training strategy (over-trained for inference efficiency) represents a deliberate deviation from Chinchilla compute-optimal; optimising for inference cost rather than training cost
- [[Mixture of Experts]] — contrast: Meta chose dense for stability while others chose MoE at comparable scale

## Open Questions

- Will Llama 4 adopt MoE? (Rumoured as of early 2025)
- How does Llama 3.1 405B compare to GPT-4 on reasoning benchmarks?
- What is the true extent of the alignment tax across Llama generations?

## Sources

- `touvron-llama2-2023` — arXiv:2307.09288
- `meta-llama3-blog-2024` — ai.meta.com/blog/meta-llama-3/
- `meta-llama31-blog-2024` — ai.meta.com/blog/meta-llama-3-1/
