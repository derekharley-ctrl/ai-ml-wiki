---
title: "Fine-Tuning"
type: technique
tags: [fine-tuning, sft, peft, adaptation, training, lora]
created: 2026-04-07
updated: 2026-06-02
sources: [hu-lora-2021, dettmers-qlora-2023, chen-codex-2021, ouyang-instructgpt-2022, touvron-llama2-2023]
related: [[LoRA]], [[QLoRA]], [[RLHF]], [[Codex]], [[Llama Family]], [[Transformer Architecture]], [[Scaling Laws]], [[Reward Model]]
status: current
---

## Summary

Fine-tuning is the process of continuing training a pretrained model on a smaller, task-specific dataset to adapt its weights for a target domain, task, or behavioral style. All modern instruction-following and code models (ChatGPT, Claude, Codex, CodeLlama) are pretrained models adapted via fine-tuning. The key insight from InstructGPT and Codex: fine-tuning on domain-specific data is dramatically more parameter-efficient than raw pretraining scale — a well-tuned 1.3B model can outperform a 175B base model on instruction-following tasks.

## Key Points

- Fine-tuning always starts from a pretrained base model; the pretraining provides general language understanding as a foundation.
- **Full fine-tuning** updates all model weights; computationally expensive, risks catastrophic forgetting, but allows maximum adaptation.
- **Instruction fine-tuning (SFT)** is the dominant form: train on (instruction, response) pairs to produce a helpful assistant from a base LM.
- **PEFT methods** (LoRA, QLoRA, adapters) freeze most weights and train only small additions; 10,000× fewer parameters, minimal quality loss.
- Codex demonstrated that fine-tuning on code is ~20× more parameter-efficient than raw scale: 6B general LM ≈ 300M fine-tuned code LM.
- InstructGPT demonstrated that a 1.3B aligned model outperforms 175B base GPT-3 — alignment training multiplies effective capability.
- RLHF (SFT → reward model → PPO) is a multi-stage fine-tuning pipeline that adds preference alignment on top of instruction tuning.
- Catastrophic forgetting: fine-tuning on narrow data can degrade performance on the tasks the model was originally pretrained for.

## Types of Fine-Tuning

### Full Fine-Tuning

All model weights are updated via gradient descent on the target dataset. Maximum flexibility but:
- Requires training infrastructure comparable to pretraining
- Stores a full copy of model weights per fine-tuned variant
- Risks catastrophic forgetting of general capabilities
- Standard for small models; rarely used for models >13B outside large labs

### Supervised Fine-Tuning (SFT) / Instruction Tuning

Fine-tune on curated (prompt, response) pairs with standard cross-entropy loss. The first stage of the RLHF pipeline. Creates an instruction-following model from a raw language model. Used by: InstructGPT, Llama 2 Chat, Llama 3 Instruct, all Claude models.

Quality of demonstration data matters more than quantity. InstructGPT used ~13K demonstrations; Llama 2 used ~27K.

### Parameter-Efficient Fine-Tuning (PEFT)

Freeze base model weights; train only small, added modules. Primary methods:

| Method | Approach | Parameters | Notes |
|---|---|---|---|
| **LoRA** | Low-rank matrices injected into attention layers | ~0.01–1% of base | No inference latency; can be merged |
| **QLoRA** | LoRA + 4-bit NF4 base quantization | ~0.01–1% + 4-bit base | Fine-tune 65B on single 48GB GPU |
| **Adapters** | Small FFN modules inserted between layers | ~3–4% | Adds inference latency |
| **Prefix tuning** | Trainable prefix tokens prepended to input | <1% | Task prefix without modifying weights |

[[LoRA]] is now the dominant PEFT method due to zero inference latency and strong performance. [[QLoRA]] extends it to enable fine-tuning very large models on consumer hardware.

### Reinforcement Learning from Human Feedback (RLHF)

A multi-stage pipeline: SFT → reward model training → PPO optimization. See [[RLHF]] for full details. The additional stages teach the model to follow human preferences, not just imitate demonstrations. This is how ChatGPT, Claude, and InstructGPT differ from raw LLMs.

## Compute & Memory Requirements

Fine-tuning compute varies enormously by method — from datacenter-scale to consumer laptop.

### Full fine-tuning
- Requires the same GPU infrastructure as pre-training for large models: all weights must fit in VRAM plus optimizer states (~3× model weight memory for Adam in FP32).
- Practical upper limit for individual researchers: ~7–13B models on multi-GPU setups with 80 GB cards.
- Duration: hours to days rather than weeks, because fine-tuning datasets are small and learning rates are low.

### SFT (instruction fine-tuning)
- Same memory profile as full fine-tuning; often run on 8–64 A100/H100 GPUs.
- Dataset sizes are small (13K–500K examples), so wall-clock time is short even at scale.
- Large labs run SFT on full model weights; researchers typically use PEFT.

### PEFT / LoRA
- Freezes base model weights; trains only small rank-r matrices (~0.01–1% of parameters).
- Memory: base model weights (read-only, can be quantized) + small adapter gradients.
- **LoRA on 7B (FP16):** ~14 GB base + adapter gradients — fits single 24 GB GPU.
- **LoRA on 13B (FP16):** ~26 GB — requires 2× 24 GB or 1× 80 GB GPU.
- **QLoRA on 65B:** base in 4-bit NF4 (~33 GB) + adapters — fits single 48 GB GPU.

### RLHF (SFT + reward model + PPO)
- Most memory-intensive fine-tuning pipeline: requires simultaneous access to the policy model, reference model (for KL penalty), and reward model.
- Full RLHF on a 7B model requires ~4× the single-model VRAM footprint.
- DPO eliminates the reward model and PPO, reducing this to a single-model training loop comparable to SFT.

### Rule of thumb

| Method | 7B model | 70B model |
|---|---|---|
| Full fine-tuning | 4× A100 80 GB | 32+ A100 80 GB |
| SFT | 4× A100 80 GB | 32+ A100 80 GB |
| LoRA (FP16) | 1× RTX 4090 24 GB | 2× A100 80 GB |
| QLoRA (INT4) | 1× RTX 3090 24 GB | 1× A100 80 GB |

## Fine-Tuning vs. Alternatives

| Approach | When to use | Trade-off |
|---|---|---|
| **Prompting** | Task definition clear; few examples sufficient | No training cost; limited control |
| **RAG** | Factual knowledge needs updating without retraining | Fast, external knowledge; retrieval quality is binding constraint |
| **Fine-tuning** | Consistent behavior, style, or domain needed | Training cost; data curation required |
| **Pretraining from scratch** | Domain is fundamentally different from existing data | Maximum adaptation; enormous cost |

For most production use cases, fine-tuning (usually via LoRA) is the right tool when prompting is insufficient but full pretraining is impractical.

## Catastrophic Forgetting

When fine-tuning on narrow data, models can degrade on tasks they previously handled well. Mitigations:
- **Data mixing**: include a fraction of general pretraining data during fine-tuning (Llama 2's approach)
- **PEFT methods**: LoRA avoids forgetting almost entirely because base weights are frozen
- **Regularization**: elastic weight consolidation (EWC) constrains which weights can change

## Domain Fine-Tuning Multiplier

Codex quantified the efficiency gain from domain-specific fine-tuning: GPT-J (6B general) ≈ Codex (300M code-fine-tuned). A 20× parameter reduction with equivalent code task performance. This "fine-tuning multiplier" is not universal — it depends on how different the target domain is from the pretraining distribution. For closely related domains, the multiplier is smaller.

## Connections

- [[LoRA]] — dominant PEFT method; low-rank matrices added to frozen weights
- [[QLoRA]] — LoRA + 4-bit quantization; enables large-model fine-tuning on consumer hardware
- [[RLHF]] — multi-stage fine-tuning pipeline for preference alignment; SFT is its first stage
- [[Codex]] — demonstrated the ~20× domain fine-tuning efficiency multiplier for code
- [[Llama Family]] — released base + instruction-tuned variants; instruction-tuned uses SFT + RLHF
- [[Scaling Laws]] — fine-tuning can be seen as domain-specific scaling; multiplier effect is a scaling law for adaptation
- [[Retrieval-Augmented Generation]] — the main alternative to fine-tuning for knowledge injection
- [[nanochat]] — `chat_sft.py` is a minimal, readable SFT implementation turning a base model into a chat model
- [[Small Language Models]] — targeted SFT is the primary mechanism for specialising SLMs for agent tasks; fine-tuning narrows the gap with LLMs on specific invocation types
- [[Tool Use / Function Calling]] — SFT on (prompt, tool call) pairs is how SLMs are trained to reliably select and format tool calls

## Open Questions

- At what scale does full fine-tuning become irreplaceable over PEFT?
- Does the fine-tuning efficiency multiplier degrade with model size or data scale?
- Can continual fine-tuning on new data avoid catastrophic forgetting entirely?
- How much does data quality vs. data quantity drive fine-tuning gains?

## Sources

- `hu-lora-2021` — arXiv:2106.09685
- `dettmers-qlora-2023` — arXiv:2305.14314
- `chen-codex-2021` — arXiv:2107.03374
- `ouyang-instructgpt-2022` — arXiv:2203.02155
- `touvron-llama2-2023` — arXiv:2307.09288
