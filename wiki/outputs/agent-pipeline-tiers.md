---
title: "Agent Pipeline Design: The Code–SLM–LLM Hierarchy"
type: output
tags: [agents, slm, llm, inference, tool-use, system-design, pipeline, code]
created: 2026-07-24
updated: 2026-07-24
sources: [belcak-slm-agents-2025]
related: [[Small Language Models]], [[AI Agents]], [[Tool Use / Function Calling]], [[Inference]]
status: current
---

## Summary

Most agentic pipelines waste money and latency putting models in the loop for work that needs no model at all. The correct design hierarchy — cheapest to most expensive — is: pure code first, SLM only if inputs are variable in ways code cannot handle, LLM only if judgment is required. In practice, the majority of steps in any real pipeline are pure code.

## The Four Tiers

| Tier | When to use | Examples |
|---|---|---|
| **Code** | Fully specified, deterministic — the correct output can always be produced by a rule or function | API calls with fixed schemas, file I/O, arithmetic, timestamp checks, conditional branches, script execution, regex extraction, hash comparison, JSON serialisation |
| **SLM** | Variable inputs that still follow a structure — the task is bounded but parameters change based on context | Fuzzy entity matching, template fills with variable content, deciding which tool to call based on changing inputs |
| **LLM** | Judgment required — no rule reliably produces the correct output for all valid inputs | Classifying natural language intent, synthesising coherent output from disparate inputs, debugging failures, handling genuine ambiguity |
| **Human** | Business authority, relationship context, or accountability that cannot be delegated | Sign-off decisions, exception handling, anything where the human is responsible for the outcome |

## The Decision Test

Apply in order. Stop at the first tier that works:

1. **Could I write a function that reliably produces the correct output for any valid input?** → Code
2. **Are inputs variable in ways code can't predict, but the task is still structured?** → SLM
3. **Does the step require understanding the meaning of language, or synthesising something with no single right answer?** → LLM
4. **Does it require authority, accountability, or judgment only a human can provide?** → Human

## Observed in Practice

### Morning Engine pipeline (15 steps)

| Tier | Count | Steps | Share |
|---|---|---|---|
| Code | 12 | 1, 2, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15 | 80% |
| SLM | 1 | 4 (match messages to projects — fuzzy lookup) | 7% |
| LLM | 2 | 3 (classify messages), 5 (write briefing) | 13% |

A business operations pipeline is almost entirely I/O — fetching, checking, writing, filing. The model only touches it where human language must be understood or synthesised.

### Coding agent pipeline (9 steps)

| Tier | Count | Steps | Share |
|---|---|---|---|
| Code | 2 | 6 (run tests), 7 (parse exit code) | 22% |
| SLM | 4 | 2, 3, 5, 9 (read files, search, boilerplate, PR) | 44% |
| LLM | 3 | 1, 4, 8 (plan, core logic, debug) | 33% |

Software development pipelines show more SLM work because file selection, boilerplate generation, and PR descriptions involve variable natural-language outputs that templates cannot fully specify.

## Key Insight

The reason code appears so prominently: most of what automated systems do is transform structured data between known states. Tool execution — running a script, calling an API, writing a file — has always been code. The model (LLM or SLM) is only in the loop when something must be *understood* or *decided* with inputs that vary in ways a rule cannot capture. When a tool call has fixed, predictable parameters, the model is unnecessary middleware.

> A step is CODE if a human could describe it as a numbered procedure with no judgment calls.  
> A step is SLM if the procedure is known but the parameters change.  
> A step is LLM if the procedure itself has to be invented.

## Connections

- [[Small Language Models]] — the SLM tier; sits between code and LLM in the hierarchy
- [[AI Agents]] — the broader pattern; tool use drives much of the code-tier work
- [[Tool Use / Function Calling]] — when an SLM calls a tool, the tool execution itself is code-tier
- [[Inference]] — inference cost is the economic reason this hierarchy matters; code has no inference cost

## Open Questions

- At what point of parameter variability does a lookup table become an SLM fuzzy-match problem?
- Can static analysis tools replace LLM debugging for structured, typed languages?
- Do future sub-1B SLMs compress the SLM/code boundary further — or do they blur it by making model inference cheap enough to not care?

## Sources

- `belcak-slm-agents-2025`
