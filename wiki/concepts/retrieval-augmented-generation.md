---
title: "Retrieval-Augmented Generation"
type: concept
tags: [retrieval, generation, knowledge, grounding, factuality, rag, nlp]
created: 2026-04-07
updated: 2026-04-07
sources: [lewis-rag-2020, gao-rag-survey-2023]
related: [[Transformer Architecture]], [[Attention Mechanism]], [[Alignment]], [[AI Agents]]
status: current
---

## Summary

Retrieval-Augmented Generation (RAG) is an architectural pattern that augments a language model's parametric knowledge with dynamically retrieved non-parametric context at inference time. Rather than relying solely on knowledge compressed into model weights during training, a RAG system queries an external corpus — typically a vector index of documents — and injects the retrieved passages into the generation prompt. This decouples what a model knows from what it can answer, enabling factual grounding, continuous knowledge updates, and traceable provenance without retraining.

## Key Points

- **Parametric vs. non-parametric memory**: LLMs store world knowledge in weights (parametric memory); RAG adds a retrieval component over an explicit text corpus (non-parametric memory). The two are complementary, not competing.
- **Core problem solved**: Pure parametric models hallucinate stale or invented facts. RAG grounds generation in retrieved evidence, reducing hallucination and enabling knowledge that postdates training.
- **Original formulation**: Lewis et al. (2020) introduced RAG using DPR as the retriever and BART-large as the generator, marginalized over top-K retrieved Wikipedia passages. Published at NeurIPS 2020.
- **Two fundamental variants**: RAG-Sequence conditions all generated tokens on the same retrieved documents; RAG-Token allows each token to draw from potentially different documents.
- **Three paradigm generations**: Naive RAG (retrieve-then-read), Advanced RAG (pre- and post-retrieval optimization), and Modular RAG (flexible component orchestration with routing, memory, and adaptive retrieval).
- **Retrieval quality is the binding constraint**: The generator can only be as good as what is retrieved. Retrieval precision, recall, and ranking quality dominate end-to-end performance.
- **Hot-swappable knowledge**: Swapping the document index updates model knowledge without any gradient updates — a major advantage over fine-tuning.
- **Not a substitute for fine-tuning**: RAG excels at factual grounding; fine-tuning excels at adapting style, format, and capability. They are often combined.

## Detail

### The Core Problem: Parametric Memory Limitations

Pre-trained language models encode world knowledge into their parameters during training. This creates three structural problems:

1. **Staleness**: Training has a cutoff date. Facts that change — leaders, prices, scientific findings — cannot be updated without retraining or fine-tuning.
2. **Hallucination**: Models confidently generate plausible-sounding but false statements when their parametric memory is absent or ambiguous.
3. **Opacity**: There is no mechanism to inspect which training facts a model drew on for a given output, making error tracing difficult.

RAG addresses all three by externalizing knowledge into a retrievable corpus.

### Architecture: The Three Components

#### 1. Retriever

The retriever takes a query (typically the user's input, possibly reformulated) and returns a ranked list of relevant passages from the knowledge corpus.

**Sparse retrieval (BM25)**: Classic TF-IDF-weighted keyword matching. Efficient, interpretable, and competitive on entity-heavy queries. Favored for FEVER-style fact-checking where keyword overlap with claims is strong signal.

**Dense retrieval (DPR and successors)**: Dual-encoder architecture. A query encoder and a document encoder (both typically BERT-based) produce dense vector representations. Relevance is the dot product (or cosine similarity) between query and document embeddings. Approximate nearest neighbor search via FAISS enables efficient retrieval over millions of passages.

The original Lewis et al. (2020) RAG used DPR pre-trained on Natural Questions and TriviaQA. The document corpus was 21 million 100-word Wikipedia chunks.

**Hybrid retrieval**: Combining sparse and dense signals via score fusion (e.g., Reciprocal Rank Fusion). Sparse methods improve dense retrievers' zero-shot performance on rare entities and domain-specific terminology.

**Embedding fine-tuning**: Domain-specific adaptation of the retriever's encoder using contrastive learning or LLM-generated reward signals (LLM-Embedder, PROMPTAGATOR) significantly narrows the gap between retrieved and needed content.

#### 2. Index / Knowledge Store

The corpus is pre-processed and indexed offline:

- **Chunking**: Documents are split into fixed-size units (commonly 100–512 tokens). Chunk size is a critical hyperparameter — smaller chunks reduce noise per chunk but may lack sufficient context; larger chunks carry more context but dilute relevance signals.
- **Advanced chunking strategies**: Sliding window (overlapping chunks for context continuity), Small2Big (retrieve small units, pass surrounding context to generator), recursive hierarchical splitting.
- **Metadata attachments**: Timestamps, source identifiers, section headers, and artificially generated summaries or hypothetical questions (Reverse HyDE) enrich chunk representations.
- **Structured knowledge**: Knowledge graphs provide entity-triplet relationships, complementing unstructured text with precise, verifiable facts. Hybrid text + KG indices reduce hallucination on entity-centric tasks.

#### 3. Generator

The generator takes the concatenation of the original query and the retrieved passages as input and produces the final output. In the Lewis et al. formulation, BART-large (400M parameters) was the generator. Modern RAG systems use instruction-tuned LLMs of any scale.

**Prompt structure**: Typically `[System instruction] + [Retrieved passage 1] + [Retrieved passage 2] + ... + [User query]`. The placement and format of retrieved context significantly affects generation quality.

**Context curation before generation**:
- **Reranking**: A cross-encoder model (e.g., Cohere Rerank, BERT-based) scores retrieved candidates jointly with the query, reordering them before they enter the context window. More expensive than bi-encoder retrieval but substantially more accurate.
- **Compression**: Tools like LLMLingua use small language models to identify and remove redundant or irrelevant tokens from retrieved passages, reducing context length while preserving key information.
- **Filtering**: A generator-as-critic evaluates retrieved content relevance before committing it to the prompt.

### RAG-Sequence vs. RAG-Token

Two mathematically distinct formulations from Lewis et al. (2020):

**RAG-Sequence**: The model selects one document per generation and conditions the entire output on that document. The final probability marginalizes over the top-K documents:

```
p_RAG-Sequence(y|x) ≈ Σ_z p_η(z|x) · p_θ(y|x, z)
```

where `z` ranges over top-K retrieved documents. In practice, this requires running a separate beam search per candidate document and then combining the resulting hypotheses — called "Thorough Decoding." A cheaper "Fast Decoding" approximation scores complete hypotheses with the full marginalization.

**RAG-Token**: Each output token can draw from a different document. The model maintains a distribution over top-K documents at every decoding step:

```
p_RAG-Token(y|x) ≈ Π_i Σ_z p_η(z|x) · p_θ(y_i|x, z, y_{1:i-1})
```

This enables the generator to synthesize information across documents at the sub-sentence level. Standard beam search with marginalized transition probabilities. More flexible for multi-document synthesis; RAG-Sequence tends to produce more coherent long-form outputs.

In empirical results, RAG-Sequence outperforms RAG-Token on most open-domain QA benchmarks; RAG-Token is superior on tasks requiring cross-document synthesis (Jeopardy question generation).

### Training

The original Lewis et al. training procedure:

- **No document-level supervision**: The model is trained end-to-end on (query, answer) pairs without knowing which retrieved document contains the answer. Retrieved documents are treated as latent variables.
- **Efficiency**: The document encoder is frozen during training. Only the query encoder and the BART generator receive gradient updates. This avoids the need to re-encode and re-index 21M passages every gradient step.
- **Objective**: Standard maximum likelihood on the target sequence, marginalizing over top-K documents.

Modern adaptations include RLHF-aligned generators, reinforcement learning with retrieval-specific rewards, and joint retriever-generator training via KL divergence alignment (RA-DIT).

### Three Paradigm Generations

#### Naive RAG (Retrieve-Read)

The foundational pipeline: index offline → encode query → retrieve top-K → concatenate to prompt → generate. Straightforward to implement but limited by:

- Retrieval precision/recall ceiling of a single-pass retriever
- No refinement of retrieved context before generation
- Context window constraints limit document count
- Complex multi-hop reasoning requires information synthesis across documents that single-pass retrieval often misses

#### Advanced RAG

Adds optimization layers before and after the core retrieval step:

**Pre-retrieval**:
- Query rewriting: reformulating ambiguous or verbose user queries to better match the retrieval corpus's language
- HyDE (Hypothetical Document Embeddings): prompting the LLM to generate a hypothetical answer, then using that answer's embedding to retrieve — retrieves on answer-to-answer similarity rather than question-to-document similarity
- Step-back prompting: abstracting the query to a higher-level concept before retrieval
- Multi-query expansion: generating multiple query variants in parallel, merging retrieved results
- Sub-query decomposition: breaking complex questions into constituent atomic queries

**Post-retrieval**:
- Reranking (cross-encoder)
- Context compression (LLMLingua, RECOMP)
- Selective passage inclusion based on generator feedback

#### Modular RAG

Moves beyond the linear retrieve-read pipeline to a configurable graph of specialized modules:

- **Search module**: Access to search engines, SQL databases, knowledge graphs beyond a single vector store
- **Memory module**: Stores past generation outputs; iterative retrieval over LLM-generated context enables self-enhancement (ITER-RETGEN)
- **Routing**: Classifies incoming queries and directs them to the appropriate retrieval pathway (dense index, web search, database query, etc.)
- **Predict module**: LLM-generated synthetic context when retrieval fails or is unavailable
- **Task adapters**: Few-shot and zero-shot task customization without re-indexing

Key Modular RAG patterns:
- **Rewrite-Retrieve-Read (RRR)**: Query rewrite → retrieve → generate
- **Generate-Read**: Generate synthetic context → retrieve over that context → read
- **Iterative/Recursive retrieval**: Multiple retrieval rounds, each conditioned on previous outputs (IRCoT, ToC)
- **Adaptive retrieval**: LLM decides when to retrieve rather than always retrieving. FLARE monitors token-level generation confidence and triggers retrieval when probability falls below a threshold. Self-RAG introduces learned "reflection tokens" (special control tokens for retrieve/critique decisions) enabling the model to self-direct its retrieval and evaluate its own outputs.

### Empirical Performance (Lewis et al., 2020)

All results use Wikipedia as the sole knowledge source.

| Task | Dataset | RAG Result | Comparison |
|------|---------|------------|------------|
| Open-domain QA | Natural Questions | 44.5% EM | New SOTA |
| Open-domain QA | TriviaQA | 56.8% EM | New SOTA |
| Open-domain QA | WebQuestions | 68.0% EM | New SOTA |
| Open-domain QA | CuratedTrec | 45.2% EM | New SOTA |
| Abstractive QA | MS-MARCO | +2.6 BLEU vs. BART | Approaches gold-passage models |
| Fact verification | FEVER (3-way) | 72.5% | Within 4.3% of specialized pipelines |
| Fact verification | FEVER (2-way) | 89.5% | Within 2.7% of supervised baselines |
| Question generation | Jeopardy (Q-BLEU-1) | Beats BART | More factual in human eval: 42.7% vs. 7.1% |

Key capability: RAG achieves 11.8% accuracy on questions where the correct answer never appears verbatim in retrieved documents — a task impossible for purely extractive systems.

**Diversity**: RAG generates substantially more diverse outputs than parametric-only BART:
- MS-MARCO distinct trigrams: 83.5% (RAG-Sequence) vs. 70.7% (BART)
- Jeopardy distinct trigrams: 53.8% vs. 32.4%

### Key Ablations

- **Dense vs. sparse retrieval**: DPR outperforms BM25 on most tasks; BM25 is competitive or superior on entity-centric claim verification (FEVER)
- **Learned vs. frozen retrieval**: Freezing the retriever degrades performance significantly across all tasks
- **Index hot-swapping**: Replacing the 2016 Wikipedia index with a 2018 index updated model knowledge without retraining. Mismatched index dates cause dramatic performance collapse (4–12% accuracy), confirming retrieval is load-bearing
- **Document count**: More documents monotonically improve RAG-Sequence on open-domain QA; RAG-Token peaks at 10 documents

### RAG vs. Pure Parametric Models

| Property | Parametric LLM | RAG |
|----------|---------------|-----|
| Knowledge currency | Frozen at training cutoff | Updateable by swapping index |
| Factual provenance | Opaque | Retrieved passages inspectable |
| Hallucination rate | Higher on knowledge-intensive tasks | Reduced when retrieval quality is high |
| Parameter efficiency | Requires large models for broad coverage | Can use smaller generator; knowledge in corpus |
| Knowledge update cost | Full or partial retraining | Re-index new documents only |
| Failure mode | Confident confabulation | Retrieval miss → unanswered or misgrounded |

### RAG vs. Fine-tuning

These are complementary, not competing, strategies:

- **Fine-tuning** adapts model behavior, reasoning style, output format, and capability. Does not reliably inject new factual knowledge (memorization is unreliable, especially for rare facts).
- **RAG** injects specific external knowledge at inference time. Does not change the model's underlying capabilities or style.
- **Combined**: Fine-tune for format/behavior/capability; deploy with RAG for factual grounding. State-of-the-art production systems typically use both.

### RAG vs. Long Context

As context windows expand (200K+ tokens), a natural question is whether simply inserting the full knowledge base into context replaces RAG. Key counterpoints:

- **Inference cost**: Attending over 200K tokens per query is vastly more expensive than dense retrieval + smaller context. RAG retrieves only the relevant subset.
- **"Lost in the middle" problem**: LLM attention degrades for content in the middle of very long contexts; retrieved and ordered passages avoid this.
- **Corpus scale**: Real enterprise knowledge bases contain billions of tokens — orders of magnitude beyond any context window.

RAG and long context are complementary: long context enables richer passage inclusion; retrieval limits what must fit in that context.

### Evaluation Framework

Downstream metrics:
- **Exact Match (EM)**: Standard for open-domain QA
- **BLEU / ROUGE**: Abstractive QA and generation
- **Q-BLEU**: Question generation quality

RAG-specific quality dimensions (from the Gao et al. 2023 survey):
- **Context Relevance**: Do retrieved passages actually address the query?
- **Answer Faithfulness**: Does the generated answer stay within the retrieved evidence (no hallucination beyond context)?
- **Answer Relevance**: Does the generated answer directly address the posed question?

Required robustness abilities:
- **Noise robustness**: Handling retrieved passages that are topically related but non-answering
- **Negative rejection**: Correctly declining when no retrieved passage enables answering
- **Information integration**: Synthesizing complementary facts from multiple passages
- **Counterfactual robustness**: Recognizing and overriding known inaccuracies present in retrieved content

Automated evaluation frameworks: RAGAS, ARES, TruLens, RALLE.

### Challenges

1. **Retrieval-generation gap**: The retriever and generator are trained with different objectives; there is no guarantee retrieved content is in the optimal format for the generator.
2. **Multi-hop reasoning**: Questions requiring chained inference across documents (HotpotQA, MuSiQue) require multi-step retrieval that single-pass naive RAG cannot handle.
3. **Corpus quality**: RAG inherits and propagates biases, errors, and outdated information from the knowledge corpus.
4. **Latency**: Dense retrieval + cross-encoder reranking adds end-to-end latency. Production systems require approximate retrieval (FAISS, ScaNN) and caching.
5. **Security**: Adversarial documents in the corpus can poison retrieved context (indirect prompt injection).
6. **Structured data**: Querying tables, databases, and knowledge graphs requires different retrieval mechanisms (Text-to-SQL, SPARQL generation) than unstructured text retrieval.

## Connections

- [[Transformer Architecture]] — The generator in RAG is always a Transformer; the dense retriever's encoders are also Transformer-based (typically BERT-derived).
- [[Attention Mechanism]] — Cross-attention in the generator over concatenated retrieved passages is what integrates retrieval context into generation.
- [[Alignment]] — Reducing hallucination is a key alignment goal; RAG addresses the factuality dimension of alignment for knowledge-intensive tasks.
- [[AI Agents]] — Agentic RAG is Modular RAG at its limit: agents autonomously select retrieval tools, issue sub-queries, and validate retrieved content via multi-step reasoning loops.
- [[Scaling Laws]] — RAG partially decouples knowledge coverage from model size; a smaller generator + large corpus can outperform a larger parametric-only model on knowledge-intensive tasks.
- [[LoRA]] — Fine-tuning a RAG generator with LoRA is a common production pattern: adapt the generator cheaply while the corpus handles factual grounding.

## Open Questions

- **Optimal retrieval granularity**: The right chunk size and unit (token, sentence, proposition, passage, document) varies by task and remains without a principled answer.
- **End-to-end training**: Fully joint training of retriever and generator (including index updates) at scale is expensive and methodologically unsolved.
- **Adversarial robustness**: How do RAG systems behave when retrieved content is deliberately adversarial (corpus poisoning, indirect injection)?
- **Multi-modal RAG**: Extending retrieval to images, tables, audio, and code; different modalities require different index structures and alignment methods.
- **When not to retrieve**: Deciding when retrieval is unnecessary (for well-parametrically-memorized facts) remains an open routing problem.
- **RAG vs. long context at scale**: As context windows grow, the boundary between "retrieve then read" and "read everything" continues to shift.

## Sources

- `lewis-rag-2020` — Lewis et al. (2020). NeurIPS. Original RAG paper.
- `gao-rag-survey-2023` — Gao et al. (2023). Comprehensive RAG survey covering Naive/Advanced/Modular paradigms.
