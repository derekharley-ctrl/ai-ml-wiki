---
title: "Noam Shazeer"
type: person
tags: [researcher, transformer, moe, google-brain, character-ai, attention-variants]
created: 2026-04-07
updated: 2026-04-07
sources: [vaswani-attention-2017, cai-moe-survey-2024]
related: [[Transformer Architecture]], [[Mixture of Experts]], [[Switch Transformer]], [[Grouped-Query Attention]], [[Multi-Head Attention]], [[Google Brain]], [[Ashish Vaswani]], [[vaswani-attention-2017]]
status: current
---

## Summary

Noam Shazeer is one of the most impactful and underappreciated researchers in modern AI. In a single year (2017), he co-authored both "Attention Is All You Need" (co-inventor of the Transformer) and "Outrageously Large Neural Networks" (inventor of sparsely-gated MoE for Transformers). Every major LLM today descends from these two papers. He also invented Multi-Query Attention (MQA) and the SwiGLU activation function — both now used in most large models. After a long career at Google Brain, he co-founded Character.AI in 2021 and returned to Google in 2024.

## Key Contributions

### Transformer Architecture (2017)
Co-author of [[vaswani-attention-2017]]; contributed the scaled dot-product attention formulation and overall architecture design. One of eight co-authors; recognized as a central technical contributor.

### Sparsely-Gated Mixture of Experts (2017)
Lead author of "Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer" (Shazeer et al., 2017). Introduced top-K routing with a noisy gating mechanism to Transformer FFN layers. The direct ancestor of [[Switch Transformer]] (2022), [[Mixtral 8x7B]] (2023), [[DeepSeek-V3]] (2024), and [[GPT-OSS 120B]] (2025). Enabled scaling to 137B parameters in 2017 at a fraction of the compute cost of dense models.

### Multi-Query Attention (MQA, 2019)
A single shared K/V head used by all Q heads — the extreme of KV cache reduction. Reduces KV cache size by a factor of H (number of heads). Traded some quality for inference speed. Adopted in Falcon, PaLM, and early production LLMs. Predecessor to [[Grouped-Query Attention]] (GQA), which generalizes MQA to G shared groups.

### SwiGLU Activation (2020)
"GLU Variants Improve Transformers" introduced SwiGLU: `SwiGLU(x) = Swish(xW) ⊙ (xV)`. A gated linear unit variant that consistently outperforms ReLU and GELU in transformer FFN layers. Now standard in LLaMA (all versions), PaLM, and most modern LLMs.

## Affiliations

| Period | Organization | Notes |
|---|---|---|
| ~1999–2021 | [[Google Brain]] / Google Research | Two decades; papers on MoE, attention, activations, distributed training |
| 2021–2024 | Character.AI | Co-founded with Daniel de Freitas |
| 2024+ | Google DeepMind | Returned after Character.AI licensed technology to Google |

**Character.AI**: co-founded in 2021 with Daniel de Freitas (also formerly Google). Builds character-based conversational AI. Reached a multi-billion dollar valuation; in 2024, the company licensed its model technology to Google and Shazeer returned to Google.

## Significance

Shazeer's two 2017 papers — the Transformer and sparsely-gated MoE — represent the two architectural pillars of all frontier LLMs: the attention-based backbone and the MoE scaling strategy. His subsequent contributions (MQA, SwiGLU) became de facto standards in model design. The combination of Transformer + MoE is the architecture of GPT-OSS, Mixtral, DeepSeek-V3, and Gemini — i.e., most of the frontier.

## Connections

- [[vaswani-attention-2017]] — co-author; Transformer co-inventor
- [[Mixture of Experts]] — invented sparsely-gated MoE for Transformers (2017)
- [[Switch Transformer]] — Google's 2022 simplification of his 2017 MoE design
- [[Grouped-Query Attention]] — GQA generalizes his Multi-Query Attention
- [[Google Brain]] — long-term research home
- [[Ashish Vaswani]] — co-author on the Transformer paper

## Sources

- `vaswani-attention-2017` — arXiv:1706.03762
- `cai-moe-survey-2024` — IEEE TKDE 2025 MoE survey
