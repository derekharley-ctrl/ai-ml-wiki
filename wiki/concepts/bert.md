---
title: "BERT"
type: concept
tags: [bert, encoder, nlp, pre-training, transfer-learning, google, transformers]
created: 2026-04-12
updated: 2026-04-12
sources: [vaswani-attention-2017, kaplan-scaling-laws-2020]
related: [[Transformer Architecture]], [[Transformer Era]], [[GPT Family (OpenAI)]], [[Attention Mechanism]], [[Fine-Tuning]], [[Embeddings]]
status: draft
---

## Summary

BERT (Bidirectional Encoder Representations from Transformers) is a Transformer-based encoder model introduced by Devlin et al. at Google in 2018. It established the dominant NLP paradigm for 2018–2020: pre-train a large bidirectional model on massive unlabeled text, then fine-tune on any downstream task. Fine-tuning BERT immediately surpassed prior state of the art across 11 diverse NLP tasks on release. BERT represents the encoder-only branch of the Transformer family; its decoder-only counterpart (GPT) has since won at scale for generation tasks, but BERT-style models remain important for classification, retrieval, and embedding tasks.

## Key Points

- **Bidirectionality is BERT's defining property**: unlike GPT (left-to-right only), BERT's attention is bidirectional — each token attends to all other tokens simultaneously. This requires a different training objective.
- **Masked Language Modeling (MLM)**: 15% of tokens are masked; the model predicts the masked tokens from surrounding context. This forces bidirectional context learning.
- **Next Sentence Prediction (NSP)**: The model also predicts whether two sentences are consecutive (later found to be less useful; dropped in RoBERTa).
- **Pre-train once, fine-tune many**: One pre-trained BERT checkpoint is fine-tuned with a small task-specific head (classification layer, span extractor) for each downstream task. The pre-training cost is amortized across all downstream uses.
- **On release (2018)**: BERT-Large achieves SOTA on SQuAD (QA), MNLI, SST-2, and 8 other benchmarks — often by large margins. The fine-tuning paradigm immediately becomes the default.
- **Why decoder-only won at scale**: Autoregressive (decoder-only) training objective generalizes to generation; bidirectional (encoder) training does not. As the field shifted toward generating text (ChatGPT, instruction following), decoder-only models scaled more naturally. For retrieval and classification tasks, encoder models remain competitive.

## Architecture

BERT uses the Transformer encoder stack from [[Transformer Architecture]] (no decoder). The input is a [CLS] token followed by the sentence(s), with [SEP] separating segments.

```
Input: [CLS] token1 token2 ... [SEP] token_n [SEP]
↓
N × Transformer Encoder Layers (bidirectional self-attention + FFN + LayerNorm)
↓
Output: contextual embeddings for every token
↓
Task head: [CLS] embedding → classification logit
           span embeddings → QA start/end predictions
           token embeddings → NER tags
```

| Variant | Layers | Hidden Size | Attention Heads | Parameters |
|---|---|---|---|---|
| BERT-Base | 12 | 768 | 12 | 110M |
| BERT-Large | 24 | 1024 | 16 | 340M |

## Training Objectives

### Masked Language Modeling (MLM)
For each training example, 15% of tokens are selected. Of those:
- 80% are replaced with the `[MASK]` token
- 10% are replaced with a random token
- 10% are left unchanged (but the model is still asked to predict the correct token)

The 10% variants prevent the model from learning that `[MASK]` always means "predict here" — it must attend to all positions.

### Next Sentence Prediction (NSP)
The model receives two sentences A and B, concatenated with [SEP]. Label is IsNext (50%) or NotNext (50%). The [CLS] embedding is trained to classify this.

NSP was shown by RoBERTa (2019) to be mostly unhelpful; removing it and training longer on MLM alone improves performance. This is a common revision in BERT-derived models.

## Key Variants and Successors

| Model | Key Change | Effect |
|---|---|---|
| **RoBERTa** (Facebook, 2019) | Remove NSP; larger batch; more data | Better performance across benchmarks |
| **DistilBERT** (HuggingFace, 2019) | Knowledge distillation; 40% smaller | 60% faster; retains 97% of performance |
| **ALBERT** (Google, 2019) | Parameter sharing across layers | Same performance; dramatically fewer unique parameters |
| **DeBERTa** (Microsoft, 2020) | Disentangled attention (position/content) | Strong GLUE/SuperGLUE performance |
| **Sentence-BERT** (2019) | Siamese network for sentence similarity | Fast semantic similarity without cross-encoder |

## BERT vs. GPT

| Property | BERT (Encoder) | GPT (Decoder) |
|---|---|---|
| Attention direction | Bidirectional | Left-to-right only |
| Training objective | Masked language modeling | Causal language modeling |
| Strengths | Classification, QA, NER, retrieval | Generation, instruction following |
| Fine-tuning | Task head added to [CLS] token | Prompt-based or fine-tuned |
| Scaling behavior | Good to ~340M; harder to scale to billions | Scales cleanly to hundreds of billions |
| Current status | Active in retrieval/embedding tasks | Dominant for frontier models |

The decoder-only architecture won for frontier LLMs primarily because causal language modeling is a natural generation objective and scales efficiently to very large models. BERT-style models still dominate in applications where speed matters and the task is classification or retrieval (e.g., dense retrieval in RAG systems — see [[Retrieval-Augmented Generation]]).

## Role in the Wiki

BERT completes the history of the Transformer's initial adoption (2017 → Transformer paper; 2018 → BERT + GPT-1; 2019 → GPT-2). It is the model that actually proved fine-tuning a pre-trained Transformer on downstream tasks works reliably. Without BERT, the pre-train → fine-tune paradigm might have taken longer to crystallize.

## Connections

- [[Transformer Architecture]] — BERT is a pure encoder stack from the Transformer paper.
- [[Transformer Era]] — BERT's 2018 release is the first major Transformer adoption in NLP.
- [[GPT Family (OpenAI)]] — Parallel decoder-only branch; eventually dominates at scale.
- [[Fine-Tuning]] — The fine-tuning paradigm BERT established is still in use.
- [[Embeddings]] — BERT produces contextual token embeddings widely used for retrieval.
- [[Retrieval-Augmented Generation]] — Dense retrieval (DPR, a BERT derivative) is a standard RAG component.
- [[Deep Learning Revolution]] — BERT is the direct product of that era: Transformer + NLP pre-training at scale.

## Open Questions

- Is there a regime (task type, scale) where encoder-only models make a decisive comeback over decoder-only?
- Modern embedding models (e.g., text-embedding-3, GTE, Nomic) are often encoder-based; how do they compare to early BERT-style approaches at equivalent scale?
- What would a "BERT at GPT-4 scale" look like, and is there any reason to build one?

## Sources

- `vaswani-attention-2017` — The Transformer architecture BERT builds on.
- `kaplan-scaling-laws-2020` — Provides the scaling context in which BERT's early success (110M–340M) looks small.
