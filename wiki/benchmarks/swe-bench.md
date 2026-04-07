---
title: "SWE-bench"
type: benchmark
tags: [benchmark, coding, agents, software-engineering, github, agentic]
created: 2026-04-07
updated: 2026-04-07
sources: [openai-gpt-oss-hf-2025, raschka-coding-agent-2026]
related: [[HumanEval]], [[AI Agents]], [[Codex]], [[Statistical Evaluation]], [[GPT-OSS 120B]]
status: draft
---

## Summary

SWE-bench (Software Engineering Benchmark) evaluates language models on real-world software engineering: given a GitHub issue description and the corresponding repository, the model must generate a code patch that resolves the issue. Introduced by Jimenez et al. (2024, Princeton/CMU), it contains 2,294 tasks drawn from 12 popular Python repositories. Evaluated by whether the generated patch passes the repository's existing test suite — a meaningful functional correctness signal that is difficult to game. SWE-bench has become the primary signal for "agentic coding" capability; scores are highly sensitive to scaffolding architecture, not just raw model quality.

## Key Points

- Tasks are real GitHub issues, not hand-crafted problems; requires understanding existing codebases, not just writing isolated functions
- Evaluation: does the patch pass the pre-existing test suite? No partial credit; binary pass/fail per task
- Typical requirement: read multiple files, understand dependencies, make changes across files, avoid regressions
- **SWE-bench Verified** (500-task subset): human-verified that the task is solvable and the tests are reliable; preferred for published comparisons
- Scaffolding architecture (agent loop design, tool selection, retry budget) can double performance for the same base model
- As of 2025, frontier models with good scaffolding achieve 47–65% on Verified; Claude 3.5 Sonnet, GPT-4o, GPT-OSS 120B are at the frontier
- Contrast with [[HumanEval]]: HumanEval tests self-contained function generation; SWE-bench tests full-system code modification

## Dataset Construction

**Source repositories** (12 Python projects): sympy, scikit-learn, matplotlib, astropy, django, flask, pytest, requests, sphinx-doc, pylint, pydicom, and others. Selected for: active maintenance, good test coverage, well-scoped issues.

**Task construction:**
1. Identify merged PRs that resolve a GitHub issue
2. The "oracle patch" is the actual PR diff that resolved the issue
3. Task: given the issue text + repository at the state before the fix, produce a patch that passes the test suite added by the PR

**Dataset splits:**
- Full SWE-bench: 2,294 tasks
- SWE-bench Verified: 500 tasks (human-verified as solvable with the test suite)
- SWE-bench Lite: 300 tasks (subset used early in the benchmark's history; largely superseded by Verified)

## What Makes It Hard

1. **Repository context**: solving an issue requires understanding the existing codebase — imports, class hierarchies, conventions — not just the issue text
2. **Multi-file edits**: most real fixes touch 2–5 files; models must identify *which* files to change
3. **Regression avoidance**: a patch must pass new tests without breaking existing tests
4. **Ambiguity**: issue descriptions are written for human developers; they reference concepts and implicit context
5. **No partial credit**: a patch that almost works scores the same as a completely wrong attempt

## Performance Landscape (2025)

| System | SWE-bench Verified | Notes |
|---|---|---|
| GPT-OSS 120B (best scaffolding) | 62.4% | OpenAI report; with Unsloth scaffolding |
| GPT-OSS 120B (standard) | 47.9% | Direct OpenAI evaluation |
| Claude 3.5 Sonnet | ~49% | Anthropic report |
| GPT-4o | ~38% | OpenAI |
| Early frontier (2024) | <20% | Shows rapid improvement curve |

**Critical note:** The gap between 47.9% and 62.4% for the same model shows scaffolding contributes as much as model quality. Published scores are not comparable without controlling for scaffolding design. This is documented in [[Statistical Evaluation]] — without knowing agent loop architecture, scores are not directly interpretable.

## Scaffolding Sensitivity

SWE-bench scores are heavily influenced by:
- **Retrieval strategy**: how the agent identifies which files to read (BM25 keyword search vs. embedding search vs. LLM-guided navigation)
- **Edit format**: unified diffs vs. full file rewrites vs. search-replace instructions
- **Retry budget**: how many attempts the agent gets before submitting
- **Tool access**: shell access, test execution, linters all improve scores
- **Context window**: larger context lets the agent read more of the codebase

The [[AI Agents]] harness-quality principle directly applies: "context quality = model quality." A well-engineered agent scaffold on a weaker model can outperform a poorly-scaffolded stronger model.

## Relationship to HumanEval

| Dimension | HumanEval | SWE-bench |
|---|---|---|
| Task type | Write a function from docstring | Fix a real GitHub issue |
| Codebase | Self-contained | Large existing repo |
| Evaluation | Unit tests on generated code | Existing test suite |
| Multi-file | No | Yes |
| Saturation | Yes (~96% at frontier) | No (65% at frontier) |
| Scaffolding sensitivity | Low | Very high |

SWE-bench is the better signal for real-world software engineering capability. [[HumanEval]] is better for comparing raw code generation ability on isolated tasks.

## Connections

- [[HumanEval]] — the predecessor benchmark for code generation; now saturated at frontier
- [[AI Agents]] — SWE-bench is the primary benchmark for agentic coding systems
- [[Codex]] — the model that established HumanEval as a benchmark; Codex-era methodology led to SWE-bench
- [[Statistical Evaluation]] — scaffolding variance makes statistical rigor essential for SWE-bench comparisons
- [[GPT-OSS 120B]] — one of the top-performing systems on SWE-bench Verified

## Open Questions

- Can scaffolding improvements alone reach 80%+ or is model quality the binding constraint beyond a threshold?
- How much does SWE-bench Verified represent real-world software engineering, given its Python-only, open-source-only scope?
- Do SWE-bench improvements transfer to other programming languages and closed-source codebases?

## Sources

- `openai-gpt-oss-hf-2025` — GPT-OSS technical report
- `raschka-coding-agent-2026` — coding agent harness components; scaffolding quality analysis
