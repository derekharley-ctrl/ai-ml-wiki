---
title: "Embeddings"
type: concept
tags: [embeddings, representations, word2vec, bert, dense-retrieval, semantic-similarity]
created: 2026-04-07
updated: 2026-04-07
sources: [lewis-rag-2020, gao-rag-survey-2023, vaswani-attention-2017, elhage-framework-2021]
related: [[Transformer Architecture]], [[Attention Mechanism]], [[Positional Encoding]], [[Retrieval-Augmented Generation]], [[Mechanistic Interpretability]], [[Superposition]]
status: current
---

## Summary

Embeddings are dense, continuous vector representations of discrete objects — tokens, words, sentences, or documents — that encode semantic and syntactic relationships in geometric structure. A good embedding maps similar meanings to nearby points in vector space. Embeddings are the interface between discrete symbolic inputs (text) and the continuous linear algebra of neural networks. In Transformers, every token is represented as an embedding throughout the forward pass; the final layer's embeddings are decoded back to token probabilities. Beyond individual tokens, sentence and document embeddings power semantic search and retrieval-augmented generation.

## Key Points

- Embeddings transform discrete tokens into continuous vectors that neural networks can process via linear operations
- Geometric properties: **cosine similarity** measures semantic similarity; **linear analogies** (king − man + woman ≈ queen) emerge from training
- Static embeddings (Word2Vec, GloVe): one vector per word regardless of context
- Contextual embeddings (BERT, GPT): the same word has different embeddings depending on surrounding tokens — far more expressive
- Transformer hidden states at each layer are embeddings; the residual stream is a sequence of evolving token representations
- Sentence/document embeddings aggregate token embeddings for retrieval: mean pooling, CLS token, or dedicated encoder fine-tuning (DPR, E5, BGE)
- Dense retrieval uses embedding similarity (approximate nearest neighbor search) instead of keyword matching (BM25)

## Types of Embeddings

### Token / Word Embeddings

The input embedding layer maps each token ID to a learned vector `e ∈ ℝ^d`. In a 4096-dim model with 100K vocabulary, the embedding matrix is 100K × 4096 = 400M parameters. This is the first representation every input token receives.

**Static word embeddings** (pre-Transformer era):
- **Word2Vec** (Mikolov et al., 2013): trained to predict neighboring words; captures distributional semantics; single vector per word
- **GloVe** (Pennington et al., 2014): trained on word co-occurrence statistics globally

Limitation: polysemy is lost. "Bank" (river) and "bank" (financial) have the same vector.

### Contextual Embeddings (Transformer Hidden States)

In Transformers, each token's representation is updated at every layer by attention and feed-forward operations. The same word "bank" in different contexts produces different final-layer embeddings. This is the key advantage of Transformers over static embeddings.

The **residual stream** (Elhage et al., 2021) is the evolving representation of each token through the model — a running sum that each layer reads from and writes to. In the [[Circuits Framework]], analyzing what information these intermediate embeddings encode is central to mechanistic interpretability.

### Sentence / Document Embeddings

Aggregate token embeddings into a single vector representing the full input:

- **CLS token**: a special `[CLS]` token at the sequence start; its final-layer embedding is trained to represent the whole input (BERT-style encoders)
- **Mean pooling**: average all token embeddings; simpler, often comparable quality
- **Contrastive training**: dedicated fine-tuning with positive/negative pairs (sentence-transformers, E5, BGE)

Used for: semantic similarity, clustering, classification, and — critically — dense retrieval.

### Positional Embeddings

Transformers are permutation-invariant; positional information is injected by adding or concatenating a position-dependent vector to token embeddings. See [[Positional Encoding]] for the full treatment (sinusoidal, RoPE, ALiBi).

## Geometric Properties

Well-trained embeddings encode semantic relationships geometrically:

- **Cosine similarity**: `cos(u, v) = (u·v) / (|u| |v|)` measures semantic similarity (1 = identical direction, 0 = orthogonal, -1 = opposite)
- **Linear analogies**: `king - man + woman ≈ queen` — relational structure is encoded as vector offsets
- **Clustering**: semantically similar words cluster in embedding space; topics form geometric regions
- **Superposition**: neural networks encode more concepts than dimensions by using near-orthogonal directions ([[Superposition]])

## Embeddings in Retrieval-Augmented Generation

[[Retrieval-Augmented Generation]] relies on dense embeddings for the retrieval step. The DPR (Dense Passage Retrieval) system in Lewis et al. (2020):

1. **Offline**: encode all documents in a corpus into embedding vectors; store in a vector index (FAISS)
2. **Online**: encode the query into an embedding; find the k nearest document embeddings by dot product
3. **Generate**: feed retrieved documents + query to the generator

Quality of embeddings directly determines retrieval quality, which is the binding constraint on RAG performance (Gao et al., 2023).

**BM25 vs. dense retrieval:**
- BM25 (keyword matching): exact word overlap; no semantic understanding; fast
- Dense retrieval: semantic similarity; handles paraphrase, synonyms, conceptual similarity; requires GPU at scale
- Modern RAG often hybridizes both

## Embeddings in Interpretability

The [[Mechanistic Interpretability]] program treats transformer embeddings as a key object of analysis:

- **Residual stream**: each position's embedding evolves through layers; circuits write information into it via attention outputs and MLP outputs
- **Linear representation hypothesis**: many high-level features (sentiment, part-of-speech, factual attributes) are encoded as linear directions in embedding space
- **Superposition**: embeddings represent more features than their dimensionality via near-orthogonal directions — the central obstacle in mechanistic interpretability

## Connections

- [[Transformer Architecture]] — token embeddings are the input and output representations of every Transformer layer
- [[Positional Encoding]] — adds positional information to token embeddings at the model input
- [[Attention Mechanism]] — operates on token embeddings; produces new embeddings via weighted sum of values
- [[Retrieval-Augmented Generation]] — dense retrieval is powered by sentence/document embeddings
- [[Superposition]] — embeddings represent more features than dimensions; explains polysemanticity
- [[Circuits Framework]] — the residual stream of evolving embeddings is the central object of analysis in circuit-level interpretability
- [[Mechanistic Interpretability]] — embedding geometry is where many interpretability experiments operate

## Open Questions

- What is the relationship between the embedding dimension and the number of distinct features a layer can represent?
- Can we reliably read out specific factual knowledge from embedding directions in large models?
- Do linear representation hypotheses hold for all feature types, or only for certain kinds (e.g., syntactic more than semantic)?
- What is the optimal aggregation strategy for sentence embeddings, and does it depend on the downstream task?

## Sources

- `lewis-rag-2020` — arXiv:2005.11401
- `gao-rag-survey-2023` — arXiv:2312.10997
- `vaswani-attention-2017` — arXiv:1706.03762
- `elhage-framework-2021` — Transformer Circuits Thread
