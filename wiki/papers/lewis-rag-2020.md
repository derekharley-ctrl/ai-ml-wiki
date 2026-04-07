---
title: "lewis-rag-2020"
type: paper
tags: [rag, retrieval, generation, knowledge, nlp, open-domain-qa, dpr, bart]
created: 2026-04-07
updated: 2026-04-07
sources: [lewis-rag-2020]
related: [[Retrieval-Augmented Generation]], [[Transformer Architecture]], [[Attention Mechanism]]
status: current
---

## Summary

Lewis et al. (2020) introduced Retrieval-Augmented Generation, a general-purpose fine-tuning recipe that combines a pre-trained seq2seq generator (BART-large) with a pre-trained dense retriever (DPR) over a non-parametric Wikipedia index. The key framing is that retrieved documents are treated as latent variables and marginalized during training — no document-level supervision is needed. The paper set state-of-the-art on three open-domain QA benchmarks and demonstrated that RAG models generate more factual, specific, and diverse language than parametric-only baselines.

## Key Points

- **Venue**: NeurIPS 2020 (arXiv 2005.11401, submitted May 22, 2020)
- **Authors**: Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela (Facebook AI Research / UCL)
- **Retriever**: DPR (Dense Passage Retriever); dual-encoder BERT; inner product similarity; FAISS-indexed 21M Wikipedia passages
- **Generator**: BART-large (400M parameters); total system 626M parameters — outperforms T5-11B (11B parameters) on knowledge-intensive tasks
- **Training**: Joint end-to-end with frozen document encoder; only query encoder and BART generator receive gradients; no document supervision
- **Two variants**: RAG-Sequence (same documents for all tokens), RAG-Token (per-token document selection via marginalization)
- **SOTA results**: Natural Questions (44.5% EM), WebQuestions (68.0% EM), CuratedTrec (45.2% EM), TriviaQA (56.8% EM)
- **Key finding**: Hot-swapping the Wikipedia index updates knowledge without retraining; mismatched dates cause 4–12× accuracy collapse confirming retrieval is load-bearing

## Detail

### Problem Framing

The authors frame the gap between (a) task-specific architectures that retrieve-then-extract and (b) general-purpose parametric seq2seq models that cannot access external knowledge. Prior models with non-parametric memory (REALM, kNN-LM) were restricted to extractive tasks. RAG is the first general-purpose generative retrieval-augmented architecture.

Key claim: "Pre-trained models with a differentiable access mechanism to explicit non-parametric memory can overcome [the knowledge access limitation], but have so far been only investigated for extractive downstream tasks."

### Architecture

**Retriever — DPR**
- BERT_base document encoder: encodes 100-word Wikipedia passage chunks into 768-dim embeddings
- BERT_base query encoder: encodes input query into same embedding space
- Relevance: dot product of query and passage embeddings
- Corpus: 21 million passages from December 2018 Wikipedia dump
- Retrieval: exact and approximate MIPS via FAISS; top-K candidates returned (K=5 or K=10)
- Pre-trained on Natural Questions and TriviaQA retrieval supervision before fine-tuning

**Generator — BART-large**
- 400M parameter seq2seq model with denoising pre-training
- Input: concatenation of query with each retrieved passage (processed independently per passage)
- Output: generated sequence marginalizing over documents
- 626M total trainable parameters across the full system

**RAG-Sequence model**:
```
p(y|x) ≈ Σ_{z ∈ top-K(p(·|x))} p_η(z|x) · p_θ(y|x, z)
```
Runs beam search once per candidate document. Final output hypotheses merged across documents. "Thorough Decoding" reruns beam search for each candidate hypothesis; "Fast Decoding" approximates by scoring hypotheses only for documents they appeared in.

**RAG-Token model**:
```
p(y|x) ≈ Π_i Σ_{z ∈ top-K(p(·|x))} p_η(z|x) · p_θ(y_i|x, z, y_{1:i-1})
```
Marginalizes at each token step. Standard beam search with marginalized transition probabilities.

### Training Procedure

- Maximize marginal log-likelihood of ground-truth answers
- Document encoder frozen throughout training (critical for efficiency — avoids re-encoding 21M passages per gradient step)
- Query encoder and BART generator fine-tuned jointly
- Stochastic top-K: for efficiency, K is fixed and the same top-K documents are reused within a batch

### Results

**Open-Domain QA (Exact Match)**:

| Dataset | RAG-Seq | RAG-Token | T5-11B | REALM | DPR (extractive) |
|---------|---------|-----------|--------|-------|------------------|
| NQ | **44.5** | 44.1 | 36.6 | 40.4 | 41.5 |
| TriviaQA | 56.8 | **55.2** | 60.5 | — | 57.9 |
| WebQ | **68.0** | 45.2 | 37.4 | — | 42.4 |
| CuratedTrec | **45.2** | 39.7 | — | — | — |

Note: T5-11B does better on TriviaQA — likely because TriviaQA answers are well-represented in T5's large pre-training corpus. RAG wins decisively on tasks requiring fresh or less common knowledge.

**Abstractive QA — MS-MARCO NLG**: RAG-Sequence +2.6 BLEU, +2.6 ROUGE-L vs. BART baseline. Approaches gold-passage models despite unanswerable questions and Wikipedia-only knowledge.

**Jeopardy Question Generation**: RAG-Token achieves superior Q-BLEU-1. Human evaluation: RAG judged more factual in 42.7% of comparisons vs. 7.1% for BART. More specific and information-dense outputs.

**FEVER Fact Verification**:
- 3-way: 72.5% accuracy (within 4.3% of specialized pipeline)
- 2-way: 89.5% accuracy (within 2.7% of supervised baselines)
- 71% top-1 and 90% top-10 retrieval overlap with gold evidence annotations — without retrieval supervision

**Diversity (distinct trigram ratio)**:
- MS-MARCO: 83.5% (RAG-Seq) vs. 70.7% (BART)
- Jeopardy: 53.8% (RAG-Seq) vs. 32.4% (BART)

**Unanswerable questions**: RAG achieves 11.8% accuracy on questions where the correct answer appears nowhere in retrieved documents. Extractive systems are strictly 0% on this subset.

### Key Ablations

1. **Freezing retriever**: Substantial performance drop across all tasks — task-specific retrieval adaptation matters
2. **DPR vs. BM25**: DPR outperforms BM25 on most tasks; BM25 is competitive on FEVER (entity/keyword centric)
3. **Index hot-swapping**: 2016 vs. 2018 Wikipedia index correctly updates knowledge. Mismatched indices: accuracy drops to 4–12% from ~70% on entity-tracking questions
4. **Document count (K)**: Monotonically improving for RAG-Sequence on open-domain QA; RAG-Token peaks at K=10

### Significance

This paper established the RAG paradigm that now underlies the majority of production LLM deployment stacks. The core insights — treat documents as latent variables, freeze the document encoder, hot-swappable knowledge index — remain influential in 2025. The 626M parameter RAG system outperforming 11B T5 on multiple knowledge-intensive benchmarks was a striking demonstration that knowledge location matters more than raw model scale.

## Connections

- [[Retrieval-Augmented Generation]] — This paper is the origin of the RAG concept; the concept page contains extended discussion of modern variants and the full three-paradigm taxonomy.
- [[Transformer Architecture]] — Both DPR encoders and BART generator are Transformer-based.

## Open Questions

- What is the optimal document encoder architecture beyond BERT_base?
- Does freezing the document encoder leave significant performance on the table for specialized domains?
- How does the approach scale when the retrieval corpus is larger (web-scale vs. Wikipedia)?

## Sources

- `lewis-rag-2020` — arXiv:2005.11401. NeurIPS 2020.
