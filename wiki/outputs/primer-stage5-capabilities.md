---
title: "Primer: Stage 5 — Modern Capabilities"
type: output
tags: [primer, beginner, learning-path]
created: 2026-04-07
updated: 2026-04-12
sources: []
related: [[Mixture of Experts]], [[Expert Routing]], [[DeepSeek-V3]], [[Retrieval-Augmented Generation]], [[Reasoning Models]], [[AI Agents]], [[Transformer Architecture]]
status: current
---

## Summary

Aligned transformers are powerful. But the systems people actually use today — GPT-4, Claude, Gemini — are not just aligned transformers. They have been made dramatically more efficient through architectural changes, far more knowledgeable through real-time retrieval, more capable of hard reasoning through reinforcement learning, and more useful through the ability to take actions in the world. This stage covers those four developments: sparse activation, retrieval, reasoning, and agency.

---

## The Problem With Running Big Models

A transformer has two main components that repeat in every layer: an attention mechanism (which lets the model consider all positions in the context) and a feed-forward network (a simple multi-layer neural network applied to each token independently).

The feed-forward networks are where most of the model's *knowledge* lives. And they're big. GPT-3 had 175 billion parameters, most of them in these feed-forward layers. Running 175 billion multiply-and-add operations for *every single token* of output is expensive. If you scale to models ten times larger — GPT-4 and its contemporaries are estimated to be in this range — running billions of user requests per day becomes extraordinarily costly.

The deeper problem: for most tokens, most of that knowledge is irrelevant. If the model is translating a sentence from French, it doesn't need its knowledge about protein folding. If it's writing Python, it doesn't need its knowledge about Renaissance painting. A 175-billion-parameter model fires all 175 billion parameters for every token, regardless.

There had to be a better way to use large amounts of knowledge without paying the cost of activating all of it every time.

---

## Mixture of Experts: Activate Only What You Need

The solution: split the feed-forward layers into many smaller **expert networks**, and for each token, only activate a small number of them.

Here's the structure. Instead of one large feed-forward network, you have, say, 256 separate smaller networks — the "experts." A small learned component called a **router** looks at each token and decides: "for this token, expert 14, expert 73, and expert 201 are probably most relevant." The token is processed only by those three experts. The other 253 experts don't fire at all.

The result is remarkable. A model like [[DeepSeek-V3]] has 671 billion total parameters — more than three times GPT-3 — but only activates 37 billion of them per token. You get the knowledge capacity of a 671-billion-parameter model at roughly the compute cost of a 37-billion-parameter model.

The technical name for this is **Mixture of Experts**, or **MoE**. The [[Mixture of Experts]] page covers it in detail, and [[Expert Routing]] covers the mechanics of how the router decides which experts to activate.

The hospital analogy makes this concrete. Imagine a hospital with 256 specialists on staff — cardiologists, neurologists, oncologists, podiatrists, and so on. For each patient, a triage nurse looks at their symptoms and routes them to the 8 most relevant specialists. The patient gets excellent, targeted care. The hospital's collective expertise is enormous. But each individual patient interaction only uses a small fraction of the total staff. Nobody expects the podiatrist to weigh in on every patient.

Tokens are the patients. Experts are the specialists. The router is the triage nurse.

This architecture has become dominant in frontier models. It's how you scale to hundreds of billions of parameters without making inference ruinously expensive. See also [[Sparse Activation]] for the broader principle.

---

## Retrieval-Augmented Generation: Giving the Model a Library

There's something fundamentally limiting about a model that only knows what was in its training data.

Training a large model takes weeks or months. By the time it's deployed, the training data has a cutoff date — sometimes a year or more in the past. Ask it about something that happened last month and it simply doesn't know. Ask it about a document in your company's internal database and it definitely doesn't know — that document was never in its training set.

More fundamentally: a model's "knowledge" is not stored like entries in a database. It's encoded in billions of floating-point weights, smeared across the network in ways that can't be cleanly updated. You can't add a fact to a trained model the way you'd add a row to a spreadsheet.

**Retrieval-Augmented Generation** — **RAG** — solves this by changing the architecture of the system rather than the model itself.

The idea: when a user asks a question, before the model generates a response, search a database of documents for relevant information. Retrieve the most relevant passages. Insert them into the model's context window. Then ask the model to answer, with those retrieved passages visible to it.

The model doesn't "know" the facts in the retrieved documents — it reads them in real time, just like a person reading reference material. But it's good enough at reading comprehension to synthesise an accurate answer from what it finds.

The analogy: think of the model as a brilliant analyst. Without RAG, the analyst is locked in a room with nothing but their own memory and must answer from whatever they happened to absorb over years of reading. With RAG, you unlock the door and give them access to the library right before they write their report. They can cite sources, incorporate recent developments, and ground their answers in evidence.

RAG is now a foundational pattern in production AI systems. It's how customer-support bots stay up to date, how research tools cite sources, and how enterprise AI systems work with internal documents. [[Retrieval-Augmented Generation]] covers the full architecture including how documents are indexed, how retrieval works using embeddings, and the main variants.

---

## Reasoning Models: Teaching the Model to Show Its Working

Standard transformers generate output one token at a time, left to right, without any explicit planning or deliberation. The "thinking" — to whatever extent it happens — is buried inside the forward pass of the network. The model doesn't stop to plan.

For many tasks — conversational responses, creative writing, summarisation — this is fine. But for hard problems that require sequential reasoning (multi-step maths, logic puzzles, complex code, long-horizon planning), something important is missing. You can't solve a hard differential equation in one step, and a model that only gets one implicit "thinking pass" is at a disadvantage.

The observation that changed this: if you train a model with reinforcement learning to produce long **chains of thought** before giving its final answer — and you reward it for getting correct answers on problems that require careful reasoning — the model learns to think out loud. It generates intermediate steps. It reconsiders. It tries approaches, notices they don't work, backtracks, and tries others.

This is what **reasoning models** do.

The key surprise from the research is that you don't have to teach the model *how* to reason. You don't have to annotate training data with "good reasoning steps." If you simply reward the model for correct final answers on problems where reasoning helps, it *discovers* effective reasoning strategies on its own — including self-checking, problem decomposition, and backtracking.

DeepSeek's R1 model demonstrated this compellingly. Models trained this way even exhibit something researchers call an **"aha moment"** — a point during training where the model spontaneously begins to revisit and revise its own in-progress reasoning, a behaviour that was never explicitly trained in. More thinking steps generally equals better answers for hard problems. See [[Reasoning Models]] and [[deepseek-r1-2025]] for the full picture.

The practical implication: for problems where accuracy matters and latency is acceptable, letting the model "think longer" before answering dramatically improves results. This is called **test-time compute scaling** — you can improve performance after training by spending more compute at inference time, not just during training.

---

## AI Agents: Models That Take Actions

Most LLM interactions are simple: you send text in, text comes back out. The model is passive — it generates, you act.

An **AI agent** changes this arrangement. The model is embedded in a loop where it can *do things* — and then observe what happened and decide what to do next.

A typical agent loop looks like this:

1. The agent receives a task.
2. It decides what action to take (search the web, read a file, run code, call an API, send a message).
3. It executes that action via a tool.
4. It observes the result.
5. It decides on the next action, incorporating what it just learned.
6. It repeats until the task is done.

This is not so different from how a human tackles a complex task: you have a goal, you take actions, you see what happens, you adjust. The model is now operating more like an agent with goals than like a calculator that produces outputs.

**Claude Code — the tool you're currently using — is an AI agent.** It reads files, searches codebases, writes code, runs tests, and observes the results. It operates across many turns, with memory of what it's done so far.

The properties that make agents effective (or fragile) map closely onto the capabilities covered in this stage. An agent that can retrieve up-to-date information (RAG) is more reliable than one relying on stale weights. An agent that can reason (chain of thought) handles unexpected situations better than one that reacts without deliberation. An agent built on an MoE model is more economical to run continuously.

See [[AI Agents]] for the full architecture, including tool use, memory types, and multi-agent coordination.

---

## The Most Important Practical Insight: Context Quality

Here's a finding that applies to every system that uses language models in production.

The most reliable lever for improving model output quality is not a bigger model or a smarter architecture. It's the quality of the information in the **context window** — the text the model can see when it's generating a response.

A mediocre model with excellent context will usually outperform a brilliant model with poor context. This is why:

- **Prompting** matters so much — clear, well-structured instructions help the model understand what's wanted.
- **RAG** is so effective — relevant retrieved documents give the model the facts it needs, right when it needs them.
- **Tool design** in agents is critical — if the tools return noisy, irrelevant, or malformatted information, the agent suffers immediately.

This principle is concisely captured in a phrase from the [[raschka-coding-agent-2026]] paper on coding agent harnesses: **"context quality = model quality."**

When something goes wrong in an LLM-powered system, the first place to look is the context. What did the model actually see? Was it complete? Relevant? Well-structured? Was there contradictory information in it? Answering these questions diagnoses most failures.

---

## Connections

- [[Mixture of Experts]] — The architecture that makes very large models economical to run.
- [[Hybrid Architectures]] — Models like Jamba that interleave MoE layers with efficient state-space layers for O(n) cost with full-attention capability at key positions.
- [[Expert Routing]] — How the router decides which experts process each token.
- [[DeepSeek-V3]] — 671B total / 37B active MoE model; current state of the art in efficient frontier models.
- [[Sparse Activation]] — The broader principle: don't activate parameters you don't need.
- [[Retrieval-Augmented Generation]] — Grounding generation in retrieved evidence; solves knowledge cutoff and private data problems.
- [[Embeddings]] — How RAG retrieval works: documents and queries are encoded as vectors and compared.
- [[Reasoning Models]] — RL-trained models that generate extended chains of thought before answering.
- [[AI Agents]] — LLMs in action loops, with tools, memory, and observation.

---

## Open Questions

- MoE routing is learned, not hand-designed. Do experts actually specialise, or is the division of labour more distributed and harder to interpret?
- How do you evaluate RAG systems? When the retrieved context is wrong, the model often "follows" the context rather than its own weights — is that good or bad?
- Reasoning chains can be long and expensive. How do you decide when extended reasoning is worth the cost?
- Do reasoning models' chain-of-thought outputs faithfully reflect their actual computation, or are they post-hoc rationalisations? (This connects directly to [[Mechanistic Interpretability]].)
- Multi-agent systems — networks of collaborating AI agents — introduce new coordination and trust problems. This is an active research area.

---

## Before Moving On, You Should Understand...

- [ ] Why dense transformers become expensive at scale, and what specific cost MoE addresses.
- [ ] How MoE works: many expert networks, a router activates a small subset per token.
- [ ] Why DeepSeek-V3's "671B total / 37B active" statistic is meaningful and impressive.
- [ ] What RAG is, why it exists (knowledge cutoff, private data), and the library-access analogy.
- [ ] What reasoning models do differently from standard models, and why chain-of-thought helps on hard problems.
- [ ] The surprising finding: models discover reasoning strategies through RL reward, without being taught them explicitly.
- [ ] What an AI agent is: a model in a perceive-decide-act-observe loop with access to tools.
- [ ] Why "context quality = model quality" is the most actionable insight in practical AI engineering.
