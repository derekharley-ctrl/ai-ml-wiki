---
title: "chen-codex-2021"
type: paper
tags: [code-generation, codex, humaneval, gpt, fine-tuning, pass-at-k]
created: 2026-04-07
updated: 2026-04-07
sources: [chen-codex-2021]
related: [[Codex]], [[HumanEval]], [[Llama Family]], [[Scaling Laws]], [[GPT-OSS 120B]]
status: current
---

## Summary

Chen et al. (OpenAI, 2021) introduce Codex — GPT-3 fine-tuned on 159 GB of filtered GitHub Python — and HumanEval, a benchmark of 164 hand-crafted Python problems evaluated via functional correctness. The paper establishes: (1) code fine-tuning is dramatically more parameter-efficient than general language pretraining for programming tasks; (2) pass@k scales log-linearly with model size; (3) repeated sampling ("sample then filter") is a viable production strategy, solving 70.2% of HumanEval with 100 samples from Codex-12B.

**Source:** arXiv:2107.03374, July 2021. Published at NeurIPS 2021 evaluation track.

## Key Points

- Codex is GPT-3 architecture, 12B parameters max, fine-tuned on 100B tokens of filtered GitHub Python.
- GPT-3 (175B) scores 0% on HumanEval. Codex-12B scores 28.8% pass@1. Domain fine-tuning matters more than raw scale for code.
- GPT-J (6B general) ≈ Codex-300M (20× fewer parameters) — fine-tuning is ~20× more parameter-efficient than scale for code tasks.
- Codex-S (supervised fine-tune on ~50K verified function-docstring pairs) adds +6.5–15 pp over base Codex.
- pass@k unbiased estimator: `1 − C(n−c, k) / C(n, k)` over n=200 samples. Avoids selection bias of naive max-over-k.
- Custom whitespace tokenizer adds runs-of-spaces as single tokens, reducing Python token count by ~30%.
- Paper honestly catalogues limitations: variable binding failures, long-chain composition failures, alignment gap, security vulnerabilities, bias in training data.

## Architecture and Training

**Base model:** GPT-3 decoder-only Transformer. 8 sizes evaluated: 12M, 25M, 42M, 85M, 300M, 679M, 2.5B, 12B.

**Training data:**
- 54M public GitHub repositories (snapshot: May 2020)
- 179 GB unique Python files < 1 MB → filtered to 159 GB
- Filters: likely auto-generated files, avg line length > 100, max line length > 1000, low alphanumeric ratio
- 100B training tokens total

**Tokenizer:** Custom whitespace tokens for indentation (critical for Python's whitespace-sensitivity; ~30% token count reduction vs. standard GPT-3 tokenizer).

**Fine-tuning variants:**
- **Codex (base):** Fine-tuned on GitHub Python.
- **Codex-S:** Further fine-tuned on ~50K correctly-implemented standalone functions (10K from competitive programming, 40K from open-source projects with CI). Rewarded on function implementations with docstrings.
- **Codex-D:** Trained to generate docstrings from code (reverse task). Evaluated by human graders.

## Results

| Model | pass@1 | pass@10 | pass@100 |
|---|---|---|---|
| Codex-12M | 2.0% | 3.6% | 8.6% |
| Codex-85M | 8.2% | 12.8% | 22.4% |
| Codex-300M | 13.2% | 20.4% | 36.3% |
| Codex-2.5B | 21.4% | 35.4% | 59.5% |
| Codex-12B | 28.8% | 46.8% | 72.3% |
| Codex-S-12B | 37.7% | ~59% | — |

**Key finding:** 100 samples from Codex-12B solve **70.2% of all HumanEval problems** — establishing "sample then filter" as a practical strategy (basis for GitHub Copilot ranking).

**APPS benchmark (Codex-12B, 1-shot):**

| Difficulty | pass@1 | pass@100 | pass@1000 |
|---|---|---|---|
| Introductory | 4.1% | 20.2% | 25.0% |
| Interview | 0.1% | 2.0% | 3.7% |
| Competition | 0.0% | 1.1% | 3.2% |

## Limitations (from the paper)

1. **Long-chain composition:** Performance halves for each additional operation in a chain.
2. **Variable binding:** Fails when many variables are in scope and operations must bind to the right one.
3. **Alignment gap:** Completions may be syntactically correct but semantically wrong relative to the docstring — gap grows with model size.
4. **Security vulnerabilities:** Can produce SQL injection, buffer overflows, other insecure patterns.
5. **Bias:** Can generate racist or denigratory comments reflecting training data biases.
6. **Not sample-efficient:** Has likely been exposed to most public Python on GitHub.

## Significance

- Established HumanEval as the standard code benchmark (still in wide use, now extended as HumanEval+).
- Introduced the unbiased pass@k estimator — now the field standard.
- Demonstrated that domain-specific fine-tuning dramatically outperforms raw general-purpose scale for coding.
- Preceded GitHub Copilot (which uses a multilingual Codex variant) and established the template for all subsequent code LLMs.

## Connections

- [[HumanEval]] — The benchmark introduced in this paper.
- [[Codex]] — The model introduced in this paper.
- [[Scaling Laws]] — Codex results are consistent with power-law scaling; pass@k scales log-linearly with log-parameters.
- [[LoRA]] / [[QLoRA]] — Fine-tuning methods that build on the fine-tuning paradigm Codex demonstrated.

## Sources

- chen-codex-2021
