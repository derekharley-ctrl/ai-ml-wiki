---
title: "Tool Use / Function Calling"
type: technique
tags: [tool-use, function-calling, agents, structured-output, grounding, api]
created: 2026-07-24
updated: 2026-07-24
sources: [raschka-coding-agent-2026, belcak-slm-agents-2025]
related: [[AI Agents]], [[Small Language Models]], [[Fine-Tuning]], [[Retrieval-Augmented Generation]], [[Context Window]], [[Transformer Architecture]]
status: draft
---

## Summary

Tool use (also called function calling) is the capability of a language model to emit a structured call to an external function — a code interpreter, web search, file system, API, or any defined interface — receive the result, and incorporate it into its next generation. It is the mechanism that transforms a text-completion model into an agent capable of acting on real-world state. The model does not execute tools itself; the **agent harness** does. The model emits a structured action; the harness validates and runs it; the result is fed back into context. Both the selection problem (which tool to call) and the schema problem (how to format the call) are teachable via fine-tuning and work reliably at SLM scale with targeted training.

## Key Points

- Tool use bridges the gap between parametric knowledge (what the model learned at training time) and non-parametric, real-time state (current file contents, live search results, database records).
- The model emits a structured action matching a defined JSON schema; the harness executes the underlying function.
- Tool definitions are provided in context as JSON schemas with descriptions. The quality of those descriptions directly determines selection accuracy.
- **Two failure modes**: wrong tool selected (selection failure) and malformed call (schema failure). Both are addressable via fine-tuning.
- [[Retrieval-Augmented Generation]] is a specific instance of tool use where the tool is a retrieval system.
- Fine-tuned SLMs match LLM performance on fixed, known tool sets (Belcak et al. 2025); the task is narrow and repetitive, ideal for SLM specialisation.
- Tool results must fit within the [[Context Window]]; long outputs require truncation or summarisation before being fed back.

## The Tool-Use Loop

```
1. Model receives: prompt + system message + tool schemas in context
2. Model generates: either a tool call (structured JSON) or a final answer
3. If tool call:
   a. Harness parses and validates the JSON against the schema
   b. Harness executes the underlying function
   c. Result appended to context as a "tool result" message
   d. Model generates again from the updated context
4. If final answer: loop ends
```

Steps 3a–3d can repeat many times before step 4; complex agentic tasks may involve dozens of tool calls in sequence.

## Tool Definition Format

Tools are defined as JSON schemas provided in the model's context. Example:

```json
{
  "name": "read_file",
  "description": "Read the full contents of a file at the given path.",
  "parameters": {
    "type": "object",
    "properties": {
      "path": {
        "type": "string",
        "description": "Absolute or repo-relative file path."
      }
    },
    "required": ["path"]
  }
}
```

The description field is critical: vague descriptions cause selection failures (wrong tool chosen) and schema failures (arguments misunderstood). Clear, precise descriptions with examples reduce both failure modes.

## Common Tool Types

| Tool | Function | Typical agent use |
|---|---|---|
| **Code interpreter** | Execute Python/bash; return stdout/stderr | Computation, data analysis, file manipulation |
| **Web search** | Query a search engine; return result snippets | Current information, factual grounding |
| **File system** | Read/write/list files and directories | Coding agents, document processing |
| **Database / vector store** | SQL query or vector search | Structured retrieval, RAG |
| **External API** | HTTP call to a third-party service | Calendar, email, product data, services |
| **Subagent spawn** | Delegate a bounded subtask to another agent | Multi-agent systems, parallelism |

## Tool Use at SLM Scale

The dominant assumption has been that reliable tool use requires frontier-scale models (GPT-4-class). Belcak et al. (2025) challenge this directly:

- For **fixed, known tool sets** — a defined list of tools the agent will always have — fine-tuning an SLM on representative (prompt, tool call) pairs achieves reliable schema adherence.
- The task is narrow and repetitive: a coding agent always selects from the same 5–10 tools. This is exactly the distribution an SLM can specialise on.
- Fine-tuned SLMs are *more reliable* on their trained tool set than a general LLM, because their weights are optimised for this specific distribution.

**Key trade-off**: an LLM can generalise to *novel* tool schemas from description alone (zero-shot); a fine-tuned SLM performs better on *known* tools but degrades on schemas not seen during training.

This suggests a natural division in heterogeneous systems: SLMs for stable, recurring tool calls; LLMs when new tools are added dynamically or the tool set is unknown at training time.

## Reliability Considerations

Tool use introduces several failure modes not present in standard generation:

| Failure | Cause | Mitigation |
|---|---|---|
| Selection failure | Wrong tool chosen | Clear descriptions; fine-tuning; reduce tool set size |
| Schema failure | Malformed JSON or wrong argument types | Strict schema validation in harness; retry with error feedback |
| Hallucinated tool | Model invents a non-existent tool name | Constrained decoding or harness-level rejection |
| Cascading errors | Tool N error causes Tool N+1 to fail | Error handling and recovery logic in harness |
| Context overflow | Tool result too long | Truncation, summarisation, or streaming in the harness |

The harness is responsible for mitigating all of these. The model is responsible for correct selection and schema formatting.

## Connections

- [[AI Agents]] — tool use is the core mechanism enabling agents to act on real-world state; the harness manages the execution loop
- [[Small Language Models]] — fine-tuned SLMs match LLMs on specific fixed tool sets; the key argument of Belcak et al. (2025)
- [[Retrieval-Augmented Generation]] — RAG is a specific case of tool use where the tool is a retrieval system over a corpus
- [[Fine-Tuning]] — the mechanism for teaching SLMs reliable tool use on a known tool set; SFT on (prompt, tool call) pairs
- [[Context Window]] — tool results consume context; long outputs require summarisation before feeding back
- [[Transformer Architecture]] — the underlying architecture that generates both tool calls and final answers

## Open Questions

- What is the minimum model size for reliable zero-shot tool use with novel schemas?
- How does tool use quality degrade as the number of available tools grows?
- Can fine-tuned SLMs generalise to schemas not seen during training if the description is sufficiently clear?
- How should harnesses handle cascading tool errors — when tool N's output causes tool N+1 to fail?
- Does constrained decoding (forcing valid JSON) improve reliability more than fine-tuning, or do they compound?

## Sources

- `raschka-coding-agent-2026`
- `belcak-slm-agents-2025`
