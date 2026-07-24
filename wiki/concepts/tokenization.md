---
title: "Tokenization"
type: concept
tags: [tokenization, tokens, bpe, vocabulary, preprocessing, subword]
created: 2026-06-02
updated: 2026-06-02
sources: [brown-gpt3-2020, kamath-llms-deep-dive-2024]
related: [[Transformer Architecture]], [[Embeddings]], [[Pre-Training]], [[Context Window]]
status: draft
---

## Summary

Tokenization is the process of converting raw text into discrete tokens — the atomic units LLMs process. A token is not a word: it is a subword unit produced by a learned compression algorithm trained on the target corpus. Tokenization shapes how efficiently text fits in the context window, how models handle rare words and code, and where models fail (arithmetic, spelling, non-English text). The model and its tokenizer are inseparable — one cannot be swapped without the other.

## Key Points

- The dominant algorithm is **Byte Pair Encoding (BPE):** iteratively merge the most frequent adjacent byte pair in the corpus until a target vocabulary size is reached (~32K–200K tokens).
- A token is roughly ¾ of an English word. One page of English text ≈ 750–800 tokens.
- Common words are typically single tokens. Rare or non-English words fragment into multiple tokens.
- Code, maths, and non-Latin scripts tokenize less efficiently — more tokens per unit of information.
- All LLM APIs charge by token. Tokenization determines cost and context window consumption.
- The tokenizer is fixed at training time. A model cannot use a tokenizer it was not trained with.

## Byte Pair Encoding (BPE)

Starting from individual bytes (or characters), BPE:
1. Counts all adjacent pairs in the training corpus.
2. Merges the most frequent pair into a single new token.
3. Repeats until the target vocabulary size is reached.

Result: common sequences become single tokens; rare sequences remain as multiple small tokens. The vocabulary is learned from data — not hand-crafted.

Example (illustrative):
- "training" → common enough to be one token: `training`
- "tokenization" → might split: `token` + `ization`
- "Srebrenica" → likely fragments: `S` + `re` + `bre` + `nica`

## The Full Pipeline

```
Raw text
  → byte-level normalisation (Unicode handling)
  → BPE merge rules applied
  → vocabulary lookup → integer IDs
  → embedding lookup → dense vectors (see [[Embeddings]])
  → Transformer forward pass
```

## Why Tokenization Causes Model Failures

Tokenization mismatches explain several well-known LLM failure modes:

- **Arithmetic:** "102 + 97" may tokenize so that digit boundaries do not align with token boundaries. The model must perform arithmetic across token-level representations not designed for it.
- **Spelling:** models never see individual characters in isolation — they see subword tokens. "How many e's in 'necessary'?" requires reconstructing character-level information from token-level representations, which models struggle with.
- **Non-English languages:** languages underrepresented in the training corpus have worse tokenization efficiency (more tokens per word) and correspondingly weaker performance per token of context.
- **Random strings / UUIDs:** fragment into many tokens, consuming context window rapidly.
- **Repetition traps:** some token sequences create pathological patterns that degrade generation quality.

## Tokenization Efficiency by Domain

| Domain | Approx. tokens per 1K characters |
|---|---|
| English prose | ~250 |
| Python code | ~300 |
| JSON/XML | ~350 |
| Mathematical notation | ~400 |
| Chinese / Japanese | ~400–600 |
| Arbitrary binary / UUID | ~600+ |

(Numbers vary by tokenizer; indicative only.)

## Vocabulary Size Trade-offs

| Smaller vocabulary | Larger vocabulary |
|---|---|
| More tokens per word | Fewer tokens per word |
| Better compression of rare languages | Better compression of common patterns |
| Larger embedding table | Larger embedding table |
| Common in older models (32K) | Common in frontier models (100K–200K) |

GPT-3: 50,257-token vocabulary (BPE). GPT-4 / Claude: ~100K. Llama 3: 128K.

## Connections

- [[Embeddings]] — tokenization output (integer IDs) feeds directly into the embedding lookup layer
- [[Context Window]] — token count determines how much text fits; efficient tokenization = more content per window
- [[Pre-Training]] — the tokenizer is trained jointly with or immediately prior to the model; they are inseparable
- [[Transformer Architecture]] — the model operates entirely on token sequences; no raw text ever enters
- [[nanochat]] — `tokenizer.py` is a minimal GPT-4-style BPE tokenizer trained and evaluated end-to-end (`tok_train.py`/`tok_eval.py`)

## Open Questions

- Could byte-level models (no tokenizer, processing individual bytes) match BPE-tokenized models at scale?
- Does tokenization quality meaningfully affect arithmetic and symbolic reasoning capability?
- Can a tokenizer be updated (expanded vocabulary) without full model retraining?
- Do models develop internal character-level representations despite token-level inputs?

## Sources

- `brown-gpt3-2020`
- `kamath-llms-deep-dive-2024`
