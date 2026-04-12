---
title: "Benchmarks Overview"
type: benchmark
tags: [benchmarks, evaluation, methodology, leaderboards]
created: 2026-04-12
updated: 2026-04-12
sources: [wolfe-llm-benchmarks-2026, wolfe-eval-statistics-2026, chen-codex-2021]
related: [[MMLU]], [[GPQA]], [[BIG-Bench]], [[HumanEval]], [[SWE-bench]], [[Statistical Evaluation]]
status: current
---

## Summary

LLM benchmarks are structured test suites that reduce model capability to a scalar score. They serve as the primary currency of research comparisons and product announcements, but nearly all have known failure modes: saturation, data contamination, inconsistent prompting protocols, and inadequate statistical rigor. Understanding what a benchmark actually measures — and what it doesn't — is as important as knowing the scores.

## Key Points

- **All benchmarks eventually saturate.** MMLU (~90%+ frontier), BIG-Bench Hard (~90%+), and HumanEval (~96%+) now discriminate poorly among top models. The field responds by creating harder successors (MMLU-Pro, BIG-Bench Extra Hard, HumanEval+).
- **Benchmark scores are estimates, not facts.** Standard errors matter. On small benchmarks (GPQA Diamond = 198 questions, AIME = 30 problems), the Central Limit Theorem doesn't hold — narrow confidence intervals are overconfident. See [[Statistical Evaluation]].
- **Prompting protocol matters enormously.** Gemini 1.0's 90.0% MMLU used CoT@32; GPT-4's 86.4% used 5-shot. These are not comparable numbers. Always check shot count, CoT vs. direct, and temperature.
- **Contamination is pervasive and underreported.** MMLU-Redux found a 6.49% error rate in the original questions, which changes model rankings. Training data cutoffs rarely guarantee benchmark exclusion.
- **Leaderboards create Goodhart's Law pressure.** Once a benchmark becomes the target, models are tuned toward it; the benchmark stops measuring what it was designed to measure.

## The Benchmark Landscape

### General Knowledge
- [[MMLU]] — 57-subject multiple choice; most cited general benchmark; saturating at frontier. Variants: MMLU-Pro (harder, chain-of-thought required), MMLU-Redux (quality-audited subset).
- [[GPQA]] — 596 expert-written questions in biology/chemistry/physics; designed to resist Google; Diamond subset (198 questions) is the active hard target.
- [[BIG-Bench]] — 204-task community benchmark; saturated → Hard (23 tasks, saturated) → Extra Hard (2025, active).

### Coding
- [[HumanEval]] — 164 hand-crafted Python problems; execution-based; pass@k metric. Saturated at frontier (~96%); HumanEval+ (80× more tests) has more headroom. Introduced by [[Codex]].
- [[SWE-bench]] — Real GitHub issue resolution; the primary signal for agentic coding capability. SWE-bench Verified (500 human-validated issues) is the current reliable subset.

### Reasoning (no dedicated page yet)
- **AIME** — American Invitational Mathematics Examination; 30 problems; used as a hard math reasoning signal. Small n (30) means wide CIs; treat scores as rough signals, not precise measurements.
- **ARC-AGI** — Abstraction and Reasoning Corpus; fluid intelligence tasks; o3 scored 87.5% in late 2024 ending four-year stagnation.

### Instruction-Following
- **IFEval** — Verifiable instruction-following (format constraints, word counts); objective scoring.
- **AlpacaEval** — LLM-judged win-rate against reference completions; critic model bias is a known issue.

## Failure Modes

| Failure Mode | Description | Mitigation |
|---|---|---|
| Saturation | Frontier models hit ceiling; benchmark loses discriminative power | Move to harder successors |
| Contamination | Test set leaked into training data | Held-out dates, dynamic benchmarks |
| Protocol inconsistency | Different shot counts, CoT settings make scores incomparable | Standardise evaluation harness |
| Statistical overconfidence | Small n + narrow CIs at odds with CLT assumptions | Report SE, use clustered errors |
| Goodhart's Law | Benchmark becomes training target; signal degrades | Rotate benchmarks; use held-out sets |

## What Good Evaluation Looks Like

Per [[wolfe-eval-statistics-2026]]:
- Report standard errors alongside point estimates
- Use clustered standard errors when items share context (conversations, documents)
- Run power analysis before deciding how many examples are needed
- At n < 100, treat percentages as rough estimates, not precise measurements
- Prefer multiple diverse benchmarks over any single score

## Connections

- [[Statistical Evaluation]] — The rigorous statistical framework underlying all benchmark interpretation.
- [[MMLU]], [[GPQA]], [[BIG-Bench]], [[HumanEval]], [[SWE-bench]] — Individual benchmark pages with methodology and saturation detail.
- [[Reasoning Models]] — Heavy benchmark use; AIME and GPQA Diamond are the primary hard-reasoning signals.

## Open Questions

- Can dynamic/adversarial benchmarks (where test items are generated after training cutoff) resist contamination long-term?
- How should the community handle the gap between benchmark performance and real-world deployment quality?
- What is the right statistical threshold for claiming meaningful model improvement?

## Sources

- `wolfe-llm-benchmarks-2026` — Primary source; taxonomy of benchmark types and failure modes.
- `wolfe-eval-statistics-2026` — Statistical framework for benchmark interpretation.
- `chen-codex-2021` — Introduced HumanEval and the pass@k estimator.
