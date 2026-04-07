---
title: "DeepSeek-V3"
type: model
tags: [deepseek, moe, fp8, efficiency, open-weight]
created: 2026-04-07
updated: 2026-04-07
sources: [wolfe-moe-llms-2024]
related: [[Mixture of Experts]], [[Expert Routing]], [[DeepSeek-V2]], [[Multi-Head Latent Attention]], [[Multi-Token Prediction]], [[GPT-OSS 120B]]
status: draft
---

## Summary

DeepSeek-V3 is a 671B total / 37B active MoE model from DeepSeek (2024), notable for several training and architectural innovations: auxiliary-loss-free load balancing, the first large-scale FP8 training, multi-head latent attention (MLA) for KV cache compression, and multi-token prediction (MTP) as a training objective. Estimated training cost ~$5.6M — a fraction of comparable Western lab models.

## Key Points

- **Total params**: 671B | **Active params**: 37B (~18:1 sparsity ratio)
- **Auxiliary-loss-free load balancing**: per-expert bias terms adjusted dynamically based on recent load, avoiding the quality/balance tension of auxiliary losses
- **First large-scale FP8 training**: 8-bit floating point mixed-precision; reduces memory and speeds training with minimal quality loss
- **Multi-head latent attention (MLA)**: compresses KV cache into a low-dimensional latent vector; achieves GQA-level cache efficiency with near-MHA quality
- **Multi-token prediction (MTP)**: predicts multiple future tokens per step, providing richer gradient signal
- **Shared experts**: some experts process all tokens (universal transforms); routed experts handle token-specific patterns
- **Fine-grained MoE**: smaller individual experts, more total experts — greater combinatorial routing diversity
- Training cost ~$5.6M — striking cost-efficiency vs. contemporaries
- Preceded by [[DeepSeek-V2]]: 236B total / 21B active; introduced MLA and fine-grained MoE

## Key Innovations in Detail

### Auxiliary-Loss-Free Load Balancing
Standard MoE training adds an auxiliary loss term to encourage uniform expert utilization, creating tension: higher auxiliary loss weight → better balance but lower model quality. DeepSeek-V3 eliminates this by maintaining per-expert bias terms `b_i` in the router. If expert i is overloaded, `b_i` decreases (making it less likely to be selected); if underloaded, `b_i` increases. Balance emerges from the feedback loop, not a loss penalty.

### FP8 Training
Training at 8-bit floating point significantly reduces memory bandwidth requirements and speeds up matrix multiplications on modern hardware (H100, MI300X have dedicated FP8 tensor cores). DeepSeek-V3 is the first large-scale public validation that FP8 training converges reliably without quality degradation.

### Multi-Token Prediction
Rather than predicting only the next token, the model predicts multiple future tokens simultaneously during training. This provides denser gradient signal per training step, effectively increasing the information extracted from each sample.

## Cost Context

The ~$5.6M training cost was widely noted because it is orders of magnitude lower than comparable Western models. Likely reflects: efficient use of FP8, fine-grained MoE reducing active compute per token, and lower datacenter costs. Not necessarily reproducible at the same cost by others without the same infrastructure.

## Connections

- [[Mixture of Experts]] — architecture foundation; fine-grained shared + routed experts
- [[Expert Routing]] — introduced auxiliary-loss-free bias balancing
- [[Multi-Head Latent Attention]] — KV cache compression technique (stub)
- [[Multi-Token Prediction]] — training objective (stub)
- [[DeepSeek-V2]] — predecessor; introduced MLA and fine-grained MoE
- [[GPT-OSS 120B]] — comparable MoE scale; different sparsity ratio (~18:1 vs. ~23:1)

## Open Questions

- Exact expert count and per-expert architecture not confirmed in ingested sources — ingest DeepSeek-V3 technical report.
- How does auxiliary-loss-free balancing interact with fine-tuning?
- Is the $5.6M figure for pre-training only, or does it include alignment/RLHF?

## Sources

- `wolfe-moe-llms-2024`
