---
title: "gao-rag-survey-2023"
type: paper
tags: [rag, survey, retrieval, generation, naive-rag, advanced-rag, modular-rag, evaluation]
created: 2026-04-07
updated: 2026-04-07
sources: [gao-rag-survey-2023]
related: [[Retrieval-Augmented Generation]], [[AI Agents]]
status: current
---

## Summary

Gao et al. (2023) provide a comprehensive survey of the RAG landscape from the original Lewis et al. (2020) formulation through the modular and agentic systems emerging in 2023. The paper introduces a three-tier taxonomy — Naive RAG, Advanced RAG, Modular RAG — and a tripartite analytic framework covering retrieval, generation, and augmentation techniques. The survey also introduces evaluation frameworks (RGB, RECALL, CRUD, RAGAS) and identifies the core capability requirements and open challenges for production RAG systems.

## Key Points

- **Venue**: arXiv 2312.10997. Submitted December 18, 2023; revised March 27, 2024.
- **Authors**: Yunfan Gao, Yun Xiong, Xinyu Gao, Kangxiang Jia, Jinliu Pan, Yuxi Bi, Yi Dai, Jiawei Sun, Meng Wang, Haofen Wang (Tongji University / Wuhan University)
- **Core claim**: RAG addresses the three LLM failure modes — hallucination, knowledge staleness, and non-transparent reasoning — via external knowledge augmentation
- **Taxonomy**: Three paradigm generations (Naive → Advanced → Modular) represent increasing sophistication in how retrieval and generation interact
- **Framework**: Tripartite analysis of retrieval component, generation component, and augmentation strategies
- **Evaluation**: 26+ downstream task categories; four key RAG-specific quality dimensions; multiple automated evaluation frameworks
- **Future directions**: Multi-modal RAG, long-context vs. RAG tradeoffs, robustness under adversarial conditions

## Detail

### Three-Paradigm Taxonomy

#### Naive RAG

The foundational "Retrieve-Read" pipeline:

1. **Indexing**: Documents → clean → chunk → embed → store in vector DB
2. **Retrieval**: Query → embed → similarity search → top-K passages
3. **Generation**: Query + passages → LLM prompt → output

Limitations documented in the survey:
- Retrieval precision/recall ceiling from single-pass retrieval
- No context optimization before generation
- Fails on multi-step reasoning requiring chained document retrieval
- Context window constraints limit passage count and length

#### Advanced RAG

Addresses Naive RAG limitations via pre- and post-retrieval optimization layers.

**Pre-retrieval**:
- **Query rewriting**: Reformulating user queries to better match corpus language distribution
- **HyDE**: Generate a hypothetical answer via the LLM; retrieve using the hypothetical answer's embedding (answer-to-answer similarity, not question-to-document). Substantially improves recall for complex queries.
- **Step-back prompting**: Abstract the original query to higher-level concepts before retrieval
- **Multi-query expansion**: LLM generates N query variants; retrieve independently; merge and deduplicate results
- **Sub-query decomposition**: Decompose complex questions into atomic simpler queries; retrieve per sub-query
- **Chain-of-Verification**: Validate expanded queries to prevent hallucination amplification
- **Enhanced indexing**: Metadata attachments (timestamps, authors), artificial metadata (chunk summaries, reverse HyDE hypothetical questions), temporal weighting for freshness

**Post-retrieval**:
- **Reranking**: Cross-encoder models (Cohere, BERT-series) reorder retrieved passages by joint relevance. Filter-Reranker paradigm uses small LMs to filter, large LMs to reorder.
- **Context compression**: LLMLingua uses a small language model to identify and drop low-information tokens while preserving LLM readability. RECOMP trains contrastive information condensers.
- **Selective inclusion**: LLM critique of retrieved content before generation

#### Modular RAG

Moves beyond linear pipelines to a configurable graph of interoperable modules. Enables production-scale orchestration.

**New module types**:
- **Search module**: Access to web search APIs, SQL databases, knowledge graphs — not just a single vector index
- **Memory module**: Stores past outputs; iterative self-enhancement via LLM-generated context (ITER-RETGEN)
- **Routing module**: Query classification directing to optimal pathway (dense retrieval, keyword search, structured DB, etc.)
- **Predict module**: LLM-generated synthetic context as a fallback when retrieval fails
- **Task adapters**: Zero-shot and few-shot task customization without re-indexing (UPRISE, AAR)
- **External adapters**: Bridge components between retriever and LLM (BGM Seq2Seq bridge, PRCA reward-driven adapter, PKG directive fine-tuning integration)

**Modular RAG patterns**:
- **Rewrite-Retrieve-Read (RRR)**: Explicit query rewrite step before retrieval
- **Generate-Read**: Synthetic context generation → retrieval over synthetic context
- **Recite-Read**: Model recalls parametric knowledge before grounding with retrieval
- **ITER-RETGEN**: Alternating retrieval-enhanced generation and generation-enhanced retrieval over multiple iterations
- **IRCoT**: Chain-of-thought reasoning guides retrieval; retrieval grounds chain-of-thought — mutual reinforcement
- **FLARE**: Forward-Looking Active REtrieval; monitors token probability during generation; triggers retrieval when confidence drops below threshold; avoids retrieving when unnecessary
- **Self-RAG**: Introduces learned reflection tokens (`[Retrieve]`, `[IsREL]`, `[IsSUP]`, `[IsUSE]`) into the generation vocabulary; model autonomously decides whether to retrieve, evaluates passage relevance, assesses support level, and rates overall usefulness; enables fragment-level beam search over retrieval decisions

### Retrieval Component Analysis

**Data sources**:
- Unstructured: text corpora, cross-lingual documents
- Semi-structured: PDFs, tables (requiring Text-2-SQL or text extraction)
- Structured: knowledge graphs (entity-triplet relationships, verified facts)
- LLM-generated: synthetic context via GenRead, SKR (selective knowledge retrieval), Self-Mem

**Retrieval granularity spectrum**:
- Text: Token → Phrase → Sentence → Proposition → Chunk → Document
- Knowledge graph: Entity → Triplet → Sub-Graph
- Finer granularity: reduces noise per unit, increases retrieval burden, may lose context
- Coarser granularity: richer context per unit, higher irrelevant content probability

**Chunking strategies**:
- Fixed-size token windows (100–512 tokens) with optional overlap
- Sliding window for context continuity
- Small2Big: retrieve small units (sentences), pass surrounding context to generator
- Hierarchical: parent-child chunk relationships with summarized nodes
- KGP: inter-document knowledge graph indices capturing logical relationships

**Embedding models**:
- Dense: BERT-based bi-encoders (AngIE, Voyage, BGE, E5)
- Sparse: BM25 (TF-IDF weighted)
- Hybrid: score fusion of sparse + dense (RRF); sparse improves dense on rare entities
- Fine-tuning: LM-supervised Retriever, PROMPTAGATOR, LLM-Embedder (dual-signal: hard labels + soft LLM rewards)

### Generation Component Analysis

**LLM fine-tuning strategies**:
- Domain adaptation when pre-training distribution diverges from application domain
- SANTA: tripartite training (retriever contrastive learning, generator fine-tuning, joint integration)
- RLHF alignment: matching outputs to retrieval-grounded preferences
- RA-DIT: Retrieval-Augmented Dual Instruction Tuning — KL-divergence based joint training of retriever and generator

### Augmentation Strategy Analysis

**Iterative retrieval**: Fixed multiple retrieval rounds; ITER-RETGEN alternates generation and retrieval improving both
**Recursive retrieval**: Progressive refinement; IRCoT, Tree of Clarifications (ToC) for ambiguous queries
**Adaptive retrieval**: Model-driven retrieval triggering; FLARE (confidence threshold), Self-RAG (reflection tokens)

### Evaluation Framework

**Downstream task categories** (26+ covered):
- QA: single-hop (NQ, TriviaQA, SQuAD), multi-hop (HotpotQA, 2WikiMultiHopQA, MuSiQue), long-form (ELI5, NarrativeQA), domain-specific (Qasper, COVID-QA), multi-choice (QuALITY, ARC)
- Information extraction: event argument extraction (WikiEvent, RAMS), relation extraction (T-REx, ZsRE)
- Dialogue: Wizard of Wikipedia, CamRest
- Other: recommendation, fact-checking (FEVER, PubHealth), summarization, reasoning, code search, MMLU

**RAG quality dimensions**:
- **Context Relevance**: Retrieved passages precision and specificity vs. the query
- **Answer Faithfulness**: Generated answer remains grounded in retrieved passages
- **Answer Relevance**: Generated answer directly addresses the user's question

**Required robustness capabilities**:
- **Noise robustness**: Handling topically-related but non-answering retrieved passages
- **Negative rejection**: Correctly abstaining when no retrieved passage enables an answer
- **Information integration**: Synthesizing complementary facts from multiple passages
- **Counterfactual robustness**: Recognizing and overriding known inaccuracies in retrieved content

**Automated evaluation tools**:
- RAGAS: LLM-as-judge for context relevance, faithfulness, answer relevance
- ARES: LLM-based evaluation with calibration against human judgments
- TruLens: RAG triad evaluation (context relevance, groundedness, answer relevance)
- RALLE: Task-specific metric framework
- Benchmarks: RGB (noise/integration/rejection/counterfactual), RECALL, CRUD

### Challenges and Future Directions

1. **RAG vs. long context**: 200K+ token context windows reduce but do not eliminate RAG's advantage — inference cost and the "lost in the middle" attention degradation remain
2. **Robustness**: Adversarial corpus injection, noise handling, and counterfactual robustness are undersolved
3. **Hybrid RAG + fine-tuning**: Principled methods for combining RAG's factual grounding with fine-tuning's behavioral adaptation
4. **Multi-modal RAG**: Text-centric retrieval must extend to images, tables, audio, and mixed modalities
5. **Production deployment**: Latency, index maintenance, evaluation at scale, domain adaptation costs

## Connections

- [[Retrieval-Augmented Generation]] — This survey provides the three-paradigm taxonomy that structures the concept page's Detail section.
- [[AI Agents]] — Self-RAG and FLARE (Modular RAG patterns) represent the convergence of RAG with agentic architectures.

## Open Questions

- What is the empirical boundary where long context makes retrieval unnecessary for a given task?
- Can Self-RAG's reflection token approach be reliably generalized across model families?
- How should RAG systems be evaluated when the corpus itself contains conflicting information?

## Sources

- `gao-rag-survey-2023` — arXiv:2312.10997. Submitted December 2023.
