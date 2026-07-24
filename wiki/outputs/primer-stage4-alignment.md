---
title: "Primer: Stage 4 — Alignment"
type: output
tags: [primer, beginner, learning-path]
created: 2026-04-07
updated: 2026-04-12
sources: []
related: [[Alignment]], [[RLHF]], [[Reward Model]], [[Fine-Tuning]], [[InstructGPT]], [[Constitutional AI]], [[RLAIF]], [[Direct Preference Optimization]]
status: current
---

## Summary

A capable language model that has just finished training on internet text is not the same thing as a helpful assistant. It has learned to predict what text looks like — and internet text includes everything: brilliant analysis and dangerous nonsense, clear instructions and deliberate deception, helpful answers and manipulative rhetoric. The model has no idea what "helpful" means. Alignment is the work of changing that.

---

## The Starting Problem: A Model That Just Predicts

Imagine you trained a student by having them read every book, article, forum post, and comment thread ever written. They've absorbed it all. Now you ask them: "How do I make a soufflé?"

If that student's only goal was to produce text that looks like the text they read, they might respond with another question ("Do you have a ramekin?") — because in the training data, cooking questions were often followed by clarifying questions. Or they might continue writing a recipe blog post rather than answering you directly.

The student isn't broken. They're just doing exactly what they were trained to do: produce plausible-looking text. They were never told that *your specific goal* was a clear, direct answer.

This is exactly where a base language model starts. It predicts the next token. It doesn't know what you want.

**Alignment** is the process of reshaping a model's behaviour so that it pursues the right goals: being genuinely helpful, honest, and avoiding harm.

---

## Step One: Showing the Model What Good Looks Like

The most direct approach: teach by example.

Hire a team of human annotators. Ask them to write high-quality responses to thousands of different requests. "Explain black holes to a ten-year-old." "Help me debug this Python function." "Summarise this article." They write careful, thoughtful, well-structured answers.

Now take the base model and fine-tune it on these (instruction, good response) pairs — the same kind of fine-tuning described in [[Fine-Tuning]]. You're not retraining from scratch; you're nudging the model toward the format and style of helpful responses.

This is called **Supervised Fine-Tuning**, or **SFT**.

After SFT, the model is noticeably better. It follows the format of instructions. It answers rather than continuing a monologue. It's starting to feel like an assistant.

But there's a problem SFT doesn't solve.

---

## The Problem SFT Doesn't Solve

After SFT, the model has learned the *shape* of helpful responses. It knows it should answer the question rather than ask a different one. It knows it should be structured and clear.

What it doesn't have is a sense of *quality*.

Put two responses in front of the model and ask "which of these is better?" It can't reliably answer. It can produce responses in the right ballpark, but it doesn't have an internal compass for distinguishing a merely adequate response from an excellent one — or for distinguishing a subtly harmful response from a safe one.

To give the model that compass, you need to build a separate tool: a **reward model**.

---

## The Reward Model: Teaching a Machine to Judge

Here's the idea. You're going to train a second model whose entire job is to score responses.

You start by collecting data. For each prompt, you generate multiple candidate responses from the model. Then you show pairs of these responses to human raters and ask a simple question: "Which of these two responses is better?"

Over thousands and thousands of such comparisons, you accumulate a dataset of human preferences. Response A was preferred over Response B. Response C was preferred over Response D. And so on.

From this data, you train a model that predicts which response humans would prefer — and assigns a numerical score to any given response. Higher scores mean better responses. This is the **reward model**.

Think of it as a trained judge. It watched thousands of human verdicts and learned what patterns tend to make one response better than another: being more accurate, more helpful, less harmful, clearer. Now it can issue its own verdicts without requiring a human on every call.

The [[Reward Model]] page goes much deeper on how this training works and where it can go wrong.

---

## RLHF: Using the Judge to Train the Student

Now you have two things: a language model that's okay-but-not-great at following instructions (after SFT), and a reward model that can judge how good a response is.

The next step: use the reward model as a training signal to improve the language model.

This is **Reinforcement Learning from Human Feedback** — **RLHF**.

Here's how the loop works:

1. Give the language model a prompt.
2. The language model generates a response.
3. The reward model scores that response.
4. Update the language model's weights to make it slightly more likely to generate high-scoring responses in the future.
5. Repeat, tens of thousands of times.

The language model is learning by trial and error, guided by feedback. It doesn't receive explicit instructions for every situation — it gradually discovers what kinds of responses earn higher scores, and shifts toward producing more of those.

The analogy that makes this click: **training a dog**.

The dog (the language model) tries various behaviours. The trainer (the reward model, which has absorbed human preferences) gives treats for good behaviours and withholds them for bad ones. Over many repetitions, the dog adjusts — not because anyone spelled out a rulebook, but because certain behaviours reliably earned rewards.

This approach is described in full in [[RLHF]], and the specific algorithm used to do the weight updates is covered in [[Proximal Policy Optimization (PPO)]].

---

## InstructGPT: The Result That Made Everyone Pay Attention

In 2022, OpenAI published a paper demonstrating what RLHF could do in practice.

They had a base model with 175 billion parameters (GPT-3 — enormously large and expensive). They also had a model with just 1.3 billion parameters that had been trained with RLHF.

When they asked human evaluators which model they preferred, the humans consistently chose the 1.3 billion parameter RLHF model over the 175 billion parameter base model.

A model 100 times smaller was better — because it had been aligned.

This result landed hard. It showed that alignment wasn't just a nice-to-have or a safety measure — it was a capability multiplier. A well-aligned small model beats an unaligned giant. The full story is on the [[InstructGPT]] page.

---

## Constitutional AI: Anthropic's Approach

RLHF as described above requires a lot of human labour. You need people to rate pairs of responses — thousands of times, for many different kinds of prompts, including potentially disturbing content. It doesn't scale easily, and human raters can be inconsistent.

Anthropic developed an approach called **Constitutional AI** that reduces this burden.

Instead of having humans rate every response, you give the model a written **constitution** — a set of principles. Things like: "Prefer responses that are helpful and honest." "Avoid responses that could assist with creating weapons." "Don't assist in deceiving people."

Then you ask the model to *evaluate its own responses* against these principles. Does this response violate anyone's privacy? Is this honest? The model critiques itself and revises its output.

This self-critique process generates the preference data that would otherwise require human raters. The model is essentially performing its own alignment, guided by the written principles.

The result is a system that can be steered by updating the constitution — rather than by collecting more human ratings from scratch. It also reduces the amount of harmful content that human annotators have to read and judge. The full technique is covered in [[Constitutional AI]].

This approach — where an AI model generates the preference labels instead of a human — has a name: **Reinforcement Learning from AI Feedback**, or **RLAIF**. Constitutional AI is Anthropic's specific implementation of RLAIF. The broader principle is now widely used: instead of paying human raters to compare thousands of response pairs, you use a capable model as the judge. This scales better and is cheaper, though it introduces a new question: does the AI judge share the same blind spots and biases as the model being trained?

See [[RLAIF]] for coverage of how AI-generated feedback compares to human feedback across different tasks.

---

## DPO: The Simpler Alternative

Running a full RLHF pipeline is technically complex. At the point where you're fine-tuning the main model using reward scores, you actually need to maintain four separate models in memory simultaneously — the model being trained, the reward model, a reference version of the model, and a critic. That's expensive and fiddly to get right.

In 2023, a paper showed you could get similar results with a much simpler approach: **Direct Preference Optimization**, or **DPO**.

The core insight was mathematical. It turns out that the reward-learning step and the policy-update step in RLHF can be collapsed into a single training objective. Instead of training a reward model first and then doing reinforcement learning, you train directly on the preference pairs — "humans preferred response A over response B" — using a straightforward classification-style loss.

No reward model. No PPO. One clean training step.

DPO achieves results comparable to RLHF on most tasks and has become widely used because of its simplicity. See [[Direct Preference Optimization]] for the technical details.

---

## Why Alignment Matters Beyond Chatbots

It's easy to think of alignment as "how we make chatbots polite." That undersells it considerably.

The techniques described here — RLHF, Constitutional AI, DPO — are the current state of the art for specifying what we want AI systems to do. They're how we encode human values and preferences into model behaviour.

As AI systems become more capable, and as they begin to take actions in the world rather than just generating text, the question of "does this system actually pursue the goals we intended?" becomes more urgent. A highly capable system with subtly misaligned goals could be dangerous not because it's malicious, but because it's optimising for the wrong thing.

This is why alignment is considered a research priority by labs like Anthropic. The current techniques work well enough for conversational assistants. Whether they scale to much more capable systems is an open question — and a pressing one. See [[Alignment]] for the broader research agenda.

---

## Connections

- [[Fine-Tuning]] — SFT is the first stage of alignment; it shares techniques with fine-tuning for other tasks.
- [[RLHF]] — The full three-stage pipeline: SFT → reward model → PPO.
- [[Reward Model]] — The trained judge at the heart of RLHF; also a potential target of manipulation.
- [[InstructGPT]] — The proof of concept that RLHF-aligned small models beat large base models.
- [[Constitutional AI]] — Anthropic's variant; self-critique replaces human pairwise labelling.
- [[RLAIF]] — The general technique of using an AI judge to generate preference labels; Constitutional AI is one implementation.
- [[Direct Preference Optimization]] — Simpler alternative to RLHF; trains directly on preference pairs.
- [[Proximal Policy Optimization (PPO)]] — The RL algorithm used in the third stage of RLHF.
- [[Reasoning Models]] — Alignment considerations apply to reasoning models too; DeepSeek-R1 exposes its chain of thought, which has alignment implications.

---

## Open Questions

- Do current alignment techniques scale to much more capable systems, or do we need fundamentally new approaches?
- RLHF optimises for what humans *say* they prefer — does that reliably track what is actually good?
- The reward model can be fooled. How do we build reward models robust to reward hacking?
- Constitutional AI requires writing a constitution. Who decides what goes in it?

---

## Before Moving On, You Should Understand...

- [ ] Why a base language model trained on next-token prediction is not the same as a helpful assistant.
- [ ] What Supervised Fine-Tuning (SFT) does, and what problem it leaves unsolved.
- [ ] What a reward model is, how it is trained on human preference data, and what it does.
- [ ] The basic loop of RLHF: generate → score → update → repeat.
- [ ] Why the InstructGPT result (1.3B beats 175B) was significant.
- [ ] How Constitutional AI reduces reliance on human labellers.
- [ ] What RLAIF is — using an AI model as the preference judge — and why it scales better than human labelling.
- [ ] Why DPO is simpler than RLHF, and what it replaces.
- [ ] Why alignment matters beyond making chatbots polite.
