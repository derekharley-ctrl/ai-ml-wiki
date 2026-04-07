---
title: "AI Agents"
type: concept
tags: [agents, rl, tool-use, context-management, coding-agent, harness]
created: 2026-04-07
updated: 2026-04-07
sources: [raschka-coding-agent-2026]
related: [[Transformer Architecture]], [[RLHF]], [[Scaling Laws]], [[raschka-coding-agent-2026]]
status: draft
---

## Summary

An AI agent is a system that repeatedly calls a model inside an environment, making decisions about which tools to invoke, what context to maintain, and when to stop. Agents extend language models beyond single-turn text generation into multi-step, stateful task execution. The key insight (Raschka 2026): "a lot of apparent 'model quality' is really context quality" — harness design can match or exceed the impact of model scale in real-world task performance.

## Key Points

- An agent is distinct from an LLM: the LLM is the engine; the agent is the control loop wrapped around it.
- Four-level hierarchy: LLM → Reasoning Model → Agent → Agent Harness.
- Agent harnesses manage context, tools, prompts, state, and control flow — the software layer that makes LLMs useful on real tasks.
- Tool use is the key capability unlocked by the harness: agents can read files, execute code, browse the web, call APIs.
- Memory in agents is typically two-tiered: working memory (small, distilled, actively maintained) + full transcript (complete, durable, resumable).
- Subagent delegation (spawning bounded sub-tasks) enables parallelism and specialization.
- Leading implementations: Claude Code, Codex CLI (coding domain); OpenClaw (multi-workspace, general).

## Taxonomy

### By Architecture

**Tool-using LLM** — Single-turn model call with tool definitions. Model emits a structured action; harness executes it; result fed back. No persistent state between user turns.

**ReAct-style agent** — Reasoning + Acting interleaved in a single prompt context. Model produces a chain of thought, emits an action, observes result, continues. State lives entirely in the context window.

**Harness-based agent** — Full software scaffold managing multi-turn context, tool approval, memory compression, session resumption. Claude Code, Codex CLI are examples.

**Multi-agent system** — Parent agent spawns bounded subagents for parallel subtasks. Context is inherited but scoped.

### By Domain

- **Coding agents** — Repo-aware, tool-heavy; primary evaluation metric is SWE-bench (see [[SWE-bench]]).
- **Research agents** — Web search, document analysis, synthesis.
- **Task/workflow agents** — Multi-step pipelines with human approval gates.

## The Six Harness Components (Raschka 2026)

1. **Live repo context** — Understand the workspace (file structure, git state, docs) before acting.
2. **Prompt caching** — Stable prefix (instructions + tool descriptions) cached; only dynamic content changes per turn.
3. **Structured tool access** — Pre-defined tool schemas; validation + optional approval before execution.
4. **Context reduction** — Clipping, compression, deduplication to prevent context bloat.
5. **Session memory** — Working memory (distilled summary) + full transcript (durable record).
6. **Bounded subagents** — Delegation with scope constraints; prevent recursion and context duplication.

## Connections

- [[RLHF]] — Agents trained via RL from human feedback learn to use tools and manage context; RLHF at the harness level is an open research direction.
- [[Scaling Laws]] — Tension: scaling improves the engine (LLM), but harness quality is orthogonal to model size. A well-harnessed small model can outperform a poorly-harnessed large one.
- [[SWE-bench]] — The primary benchmark for coding agent capability.
- [[Transformer Architecture]] — The backbone model architecture inside most current agents.

## Open Questions

- When does agent performance saturate with model scale? Does harness quality become more important than model size past a certain threshold?
- How should agents handle trust: approving sub-agent actions, validating tool outputs, detecting prompt injection from environment observations?
- What is the right abstraction for multi-agent systems? Hierarchical? Peer-to-peer? Market-based?
- Reasoning models (o1-style) produce long internal chains of thought — how does this interact with context management in harnesses?

## Sources

- raschka-coding-agent-2026
