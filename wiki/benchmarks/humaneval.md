---
title: "HumanEval"
type: benchmark
tags: [benchmarks, humaneval, code-generation, pass-at-k, functional-correctness]
created: 2026-04-07
updated: 2026-04-07
sources: [chen-codex-2021, liu-evalplus-2023, zheng-humaneval-x-2023]
related: [[SWE-bench]], [[MMLU]], [[Codex]], [[Statistical Evaluation]], [[Benchmarks Overview]]
status: current
---

## Summary

HumanEval is OpenAI's benchmark for evaluating code generation models on functional correctness. Introduced with the Codex paper (Chen et al., 2021), it consists of 164 hand-crafted Python programming problems, each evaluated by executing the model's completion against a hidden unit-test suite. The primary metric is **pass@k** — the probability that at least one of k samples passes all tests. HumanEval has been substantially extended by EvalPlus (80× more test cases) and HumanEval-X (5 languages), which both reveal lower scores than the original.

## Key Points

- 164 hand-crafted Python problems; 7.7 unit tests per problem on average.
- Evaluation is execution-based: the completion is concatenated with the prompt and test suite, then run in a sandbox.
- pass@k uses an unbiased estimator based on binomial coefficients, not naive "did any sample pass" counting.
- GPT-3 (175B) scores **0%** on HumanEval — general language modeling does not transfer to code generation.
- Codex-12B (GPT-3 fine-tuned on 100B tokens of GitHub Python) scores **28.8% pass@1**, **72.3% pass@100**.
- EvalPlus (HumanEval+): adds 80× more tests to the same 164 problems; scores drop **~7–9 pp** across all models, revealing previously undetected bugs.
- As of early 2026: frontier models (o1, Qwen2.5-Coder-32B, GPT-4o) score ~87–96% on original HumanEval; ~80–89% on HumanEval+.
- HumanEval does **not** cover: multi-file projects, external libraries beyond stdlib, debugging, or system-level programming.

## Problem Format

Each problem is a JSONL record with:
```
task_id         — unique identifier (e.g. "HumanEval/42")
prompt          — function signature + docstring with 1–3 input/output examples
canonical_solution — reference implementation
test            — assertion-based test suite (hidden during generation)
entry_point     — function name to test
```

Problems cover: string manipulation, list operations, basic algorithms, arithmetic, simple math. Deliberately accessible — no domain-specific knowledge required.

## pass@k Metric

**Naive** approach (check if any of k samples passes) introduces selection bias and high variance.

**Unbiased estimator** (Chen et al.):
```
pass@k = E_problems [ 1 − C(n−c, k) / C(n, k) ]
```
Where:
- `n` = total samples generated per problem (paper uses n=200)
- `c` = number of correct samples among n
- `k` ≤ n

Numerically stable implementation:
```python
1.0 - np.prod(1.0 - k / np.arange(n - c + 1, n + 1))
```

**Temperature guidance:** T=0.2 optimises pass@1; T=0.8 optimises pass@100; T=0.6 is a practical compromise for computing all three in one pass.

## Results Table

| Model | pass@1 | pass@10 | pass@100 |
|---|---|---|---|
| GPT-3 175B | 0% | — | — |
| GPT-J 6B | 11.4% | — | — |
| Codex-12B (base) | 28.8% | 46.8% | 72.3% |
| Codex-S-12B (SFT) | 37.7% | — | — |
| GPT-4o (2024) | 87.2% | — | — |
| Qwen2.5-Coder-32B | 87.2% | — | — |
| Claude 3.5 Sonnet | 81.7% | — | — |
| o1 Preview | 96.3% | — | — |

Gap between base HumanEval and HumanEval+ scores is consistently ~7–8 pp across all models.

## Extensions

### HumanEval+ (EvalPlus, Liu et al. 2023 — arXiv:2305.01210)
- Same 164 problems, 80× more test cases (generated via LLM seed inputs + type-aware mutation).
- Reduces pass@k scores by 19–29% across major models.
- Found 18 defects in original HumanEval ground truth (11% of problems).
- Changes model rankings: WizardCoder-CodeLlama and Phind-CodeLlama both outperform ChatGPT on HumanEval+ despite not doing so on the original.

### HumanEval-X (Zheng et al. 2023 — arXiv:2303.17568, KDD 2023)
- All 164 problems hand-rewritten for Python, C++, Java, JavaScript, Go — 820 problems total.
- Supports both code generation and code translation tasks.
- Associated model: CodeGeeX (13B parameters, 850B tokens across 23 languages).

## Saturation and Limitations

- Original HumanEval is effectively saturated at frontier scale (~96% for o1).
- HumanEval+ remains useful with more headroom.
- Structural limitations:
  - 164 problems is small — CLT CIs are wide; see [[Statistical Evaluation]].
  - Only Python (original); single-file, single-function scope.
  - No external library dependencies; no real-world complexity.
  - Contamination risk: problems are public, likely in training data for all frontier models.
  - Does not test debugging, code review, or multi-step engineering tasks — see [[SWE-bench]] for that.

## Connections

- [[SWE-bench]] — The harder, more realistic code benchmark: real GitHub issues, full repositories, multi-file changes.
- [[Codex]] — The model introduced alongside HumanEval; still the reference implementation for the benchmark.
- [[Statistical Evaluation]] — At 164 problems, CIs are wide. EvalPlus's 18 found defects (11%) underscore the need for quality auditing.
- [[MMLU]] — Analogous role in knowledge benchmarks: dominant, widely cited, partially saturated, extended via harder variants.

## Open Questions

- Does HumanEval performance predict real-world coding assistant quality, or does SWE-bench capture different skills?
- How much of frontier model HumanEval performance is genuine code understanding vs. memorisation of the public problems?
- When HumanEval+ (with 80× tests) becomes the standard, will the remaining ~7–9 pp gap close, or does it represent genuine model limitations?

## Sources

- chen-codex-2021
- liu-evalplus-2023
- zheng-humaneval-x-2023
