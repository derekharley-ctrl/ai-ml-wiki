---
title: "SWE-bench"
type: benchmark
tags: [benchmark, coding, agents, software-engineering]
created: 2026-04-07
updated: 2026-04-07
sources: [openai-gpt-oss-hf-2025]
related: [[GPT-OSS 120B]], [[Reasoning Models]], [[Agentic AI]]
status: stub
---

## Summary

SWE-bench is a benchmark evaluating LLMs on real-world software engineering tasks: given a GitHub issue and codebase, the model must generate a patch that resolves the issue. Tests end-to-end coding ability in a way that is difficult to game — requires understanding existing code, identifying bugs, and writing correct fixes.

## Key Points

- Tasks drawn from real GitHub issues in popular Python repositories
- Evaluated by whether the generated patch passes the repository's existing test suite
- Two variants: **SWE-bench** (full) and **SWE-bench Verified** (human-curated subset)
- Scores vary significantly with scaffolding (agentic loop, retries, tools) — not just raw model capability
- As of 2025, strong scores: GPT-OSS 120B (47.9–62.4%), Claude 3.5 Sonnet, GPT-4o variants

## Relevance

SWE-bench has become the primary signal for "agentic coding" capability. High scores correlate with real-world software development usefulness. The variance across evals (e.g., 47.9% vs. 62.4% for GPT-OSS 120B) reflects scaffolding choices more than model differences.

## Open Questions

- Expand with full paper citation and methodology when ingested.
- What scaffolding produces the highest scores? Is benchmark performance reproducible across implementations?

## Sources

- `openai-gpt-oss-hf-2025`
