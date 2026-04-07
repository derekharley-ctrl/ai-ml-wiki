---
title: "raschka-coding-agent-2026"
type: paper
tags: [agents, coding-agent, harness, context-management, tool-use, memory]
created: 2026-04-07
updated: 2026-04-07
sources: [raschka-coding-agent-2026]
related: [[AI Agents]], [[Transformer Architecture]], [[Multi-Head Attention]]
status: current
---

## Summary

Raschka (April 2026) dissects the architecture of coding agents — systems that wrap LLMs in a software scaffold to handle software engineering tasks. The central argument: "a lot of apparent 'model quality' is really context quality." The article defines a clean four-level hierarchy (LLM → Reasoning Model → Agent → Agent Harness) and identifies six core components of effective coding harnesses, illustrated with Claude Code and Codex CLI as reference implementations.

**Source:** Ahead of AI newsletter. URL: https://magazine.sebastianraschka.com/p/components-of-a-coding-agent

## Key Points

- The LLM is the engine; a coding agent is the engine plus a control loop, context manager, tool set, and memory system.
- "The agent is the system that repeatedly calls the model inside an environment."
- Much of apparent model quality in benchmarks is harness quality — context construction determines performance.
- Six core harness components: (1) live repo context, (2) prompt caching, (3) structured tool access, (4) context reduction, (5) session memory, (6) bounded subagents.
- Claude Code and Codex CLI are cited as sophisticated implementations of these six principles.
- Raschka's "Mini Coding Agent" (pure Python, no dependencies) is a reference implementation available on GitHub.

## Key Terminology

| Term | Definition |
|---|---|
| LLM | Raw next-token prediction model — the engine |
| Reasoning Model | LLM trained to produce intermediate reasoning traces; more capable but more expensive |
| Agent | A control loop that repeatedly calls the model, decides what tools to invoke, and manages state |
| Agent Harness | Software scaffold managing context, prompts, tools, state, and control flow |
| Coding Harness | Task-specific harness for software engineering |

## The Six Components

### 1. Live Repo Context
Before processing any request, the agent gathers workspace information: repo structure, git status, branch, project docs. The harness must understand its environment before acting. Example: "fix the tests" is incomplete without knowing which test command to run — discovered through project documentation.

### 2. Prompt Shape and Cache Reuse
Maintain a stable prompt prefix (instructions + tool descriptions + workspace summary) across turns. Only the conversation history and latest user message change per turn. Avoids recomputing expensive prompt prefixes on every call.

### 3. Structured Tool Access
Agents select from pre-defined tools with clear schemas. The execution loop:
`model emits structured action → harness validates → (optional) approval gate → safe execution → bounded result fed back`
Pre-defined tools with validation improve both safety and reliability simultaneously.

### 4. Context Reduction
Long contexts are expensive and noisy. Three strategies:
- **Clipping:** Truncate verbose tool outputs before they dominate the prompt budget.
- **Transcript compression:** Compress older events more aggressively than recent ones.
- **Deduplication:** Prevent repeated identical reads from inflating context size.

### 5. Structured Session Memory
Two layers:
- **Working memory:** Small, distilled summary of currently important state — actively maintained.
- **Full transcript:** Complete durable record — supports session resumption.

### 6. Delegation with Bounded Subagents
Spawn subagents for parallel subtasks (e.g., "find all usages of this symbol"). Design challenge: give enough context for usefulness, prevent context duplication and unbounded recursion.

## Key Quote

> "Much of the recent progress in practical LLM systems is not just about better models, but about how we use them."

> "A lot of apparent 'model quality' is really context quality."

## Connections

- [[AI Agents]] — Concept page; the broader category this article addresses.
- [[Transformer Architecture]] — The underlying model architecture these harnesses wrap.
- [[Scaling Laws]] — Tension with the harness framing: scale improves the engine, but harness design improves real-world performance independent of model size.

## Sources

- raschka-coding-agent-2026
