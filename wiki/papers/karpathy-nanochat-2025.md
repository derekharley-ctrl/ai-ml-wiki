---
title: "nanochat"
type: paper
tags: [codebase, education, full-stack-llm, gpt-2, pretraining, sft, rl, inference, karpathy, speedrun]
created: 2026-06-25
updated: 2026-06-25
sources: [karpathy-nanochat-2025]
related: [[Andrej Karpathy]], [[nanoGPT]], [[Muon Optimizer]], [[Pre-Training]], [[Tokenization]], [[Fine-Tuning]], [[Inference]], [[Scaling Laws]], [[Transformer Architecture]], [[GPT Family (OpenAI)]], [[HumanEval]], [[MMLU]]
status: current
---

## Summary

**nanochat** is Andrej Karpathy's minimal, end-to-end codebase for training a ChatGPT-style LLM on a single GPU node, billed as "the best ChatGPT that $100 can buy." Unlike its predecessor [[nanoGPT]] (which only covered pretraining), nanochat is *full-stack*: it walks through every major stage of building a conversational LLM — tokenizer training, pretraining, supervised finetuning, reinforcement learning, evaluation, efficient inference, and a ChatGPT-like web UI — in a single, readable, hackable repository (MIT licensed, ~76% Python). The headline demonstration: reproduce GPT-2-grade capability in ~2–3 hours on an 8×H100 node for roughly $48 (a model that cost ~$43,000 to train in 2019). Its defining design choice is a single complexity dial — `--depth`, the number of transformer layers — from which all other hyperparameters are derived to keep the model compute-optimal.

## Key Points

- **Full pipeline in one repo.** Tokenization → pretraining → midtraining/SFT → RL → eval → inference → chat UI. Each stage is a small, separate script under `scripts/` backed by library modules under `nanochat/`.
- **One dial: `--depth`.** The user only chooses the number of layers; width, head count, learning-rate schedule, training horizon, and weight decay are all computed automatically to stay [[Scaling Laws|compute-optimal]]. Sweeping depth yields a "miniseries" of models. GPT-2 capability ≈ depth 24–26; GPT-1 size ≈ depth 12.
- **GPT-2 speedrun leaderboard.** The flagship metric is *wall-clock time to GPT-2 capability*, measured by the DCLM **CORE score** (GPT-2 reference = 0.256525) on an 8×H100 node. Reference recipe is `runs/speedrun.sh`. Times have dropped from ~3.04 h (Jan 2026) to ~1.65 h (Mar 2026) via batch-size, dataset (NVIDIA ClimbMix), and fp8 changes.
- **Cheap and accessible by design.** ~$48 on-demand, ~$15 spot. Runs on 8×A100 (slower), a single GPU (omit `torchrun`, ~8× longer, auto gradient accumulation), or even CPU/MPS for a tiny toy model (`runs/runcpu.sh`).
- **Custom optimizer stack.** `optim.py` uses **AdamW + [[Muon Optimizer|Muon]]** (the latter borrowed from Keller Jordan's modded-nanoGPT lineage), supporting both single-GPU and distributed training.
- **Explicit precision control.** No `torch.amp.autocast`; a single global `COMPUTE_DTYPE` (auto-detected: bf16 on A100/H100, fp32 on older/CPU). Weights kept in fp32 for the optimizer; a custom `Linear` casts to compute dtype in the forward pass; embeddings stored in compute dtype to save memory.
- **GPT-4-style BPE tokenizer.** `tokenizer.py` is a BPE wrapper in the style of GPT-4; `tok_train.py` / `tok_eval.py` train and measure its compression rate.
- **KV-cache inference + tool use.** `engine.py` implements efficient inference with a [[Inference|KV cache]]; `execution.py` lets the model run Python as a tool.
- **Built-in eval tasks.** `tasks/` includes [[HumanEval]] (simple Python coding), [[MMLU]], ARC, GSM8K, SmolTalk, and a SpellingBee task that teaches letter spelling/counting (the "strawberry" problem).
- **Philosophy: maximally forkable strong baseline.** No giant config objects, model factories, or if/else monsters. Accessibility means low cost *and* low cognitive complexity. PRs must disclose substantial LLM contributions the author doesn't fully understand.

## Detail

### The pipeline, stage by stage

nanochat is best understood as the concrete code realization of the LLM lifecycle the wiki already documents abstractly. The stages map cleanly onto existing pages:

1. **Tokenizer training** (`tok_train.py`) — trains a byte-pair-encoding tokenizer (GPT-4 style). See [[Tokenization]]. Compression rate is evaluated by `tok_eval.py`.
2. **Pretraining** (`base_train.py`) — next-token prediction on a large web corpus (FineWeb / NVIDIA ClimbMix). The base model is evaluated (`base_eval.py`) by CORE score and **bits per byte** (`loss_eval.py`), a vocab-size-invariant loss unit. See [[Pre-Training]].
3. **Midtraining / SFT** (`chat_sft.py`) — supervised finetuning on conversational data (SmolTalk and custom JSONL conversations) turns the base model into an instructable chat model. See [[Fine-Tuning]].
4. **Reinforcement learning** (`chat_rl.py`) — an RL stage over verifiable tasks (e.g. GSM8K math). Conceptually adjacent to [[RLHF]] and [[Reasoning Models]], though nanochat's RL targets task reward rather than a learned preference model.
5. **Evaluation** (`chat_eval.py`, `tasks/`) — runs ARC, MMLU, GSM8K, HumanEval, SpellingBee.
6. **Inference** (`engine.py`) — KV-cache decoding, optional Python tool execution.
7. **Serving** (`chat_web.py`, `ui.html`) — a ChatGPT-like web UI; `chat_cli.py` for terminal.

### Why `--depth` matters

nanochat operationalizes [[Scaling Laws]]: rather than exposing dozens of hyperparameters, it treats depth as the proxy for model scale and derives the compute-optimal width, head count, and training horizon from it. This is a pedagogical embodiment of Chinchilla-style thinking — the user asks for "bigger" or "smaller," and the recipe keeps the compute allocation near-optimal automatically. A consequence for contributors: any code change must remain principled across *all* depths, not just one.

### The speedrun as a research vehicle

The "time-to-GPT-2" leaderboard reframes pretraining progress as a community speedrun (explicitly modeled on Keller Jordan's modded-nanoGPT). Improvements logged so far include larger total batch size (1M tokens), a dataset swap to NVIDIA ClimbMix, fp8 compute, and "autoresearch" rounds — driving wall-clock time from ~3 h toward ~1.65 h while holding CORE ≥ the GPT-2 reference.

### Relationship to the rest of the field

nanochat is not a frontier system — the speedrun model is ~4×10¹⁹ FLOPs, "a bit like talking to a kindergartener." Its value is *legibility*: it is the smallest complete artifact that exhibits the entire modern LLM training stack, making it the ideal object for someone who wants to understand and then modify each stage rather than treat models as black boxes.

## Connections

- [[nanoGPT]] — direct predecessor; pretraining-only. nanochat extends it to the full chat pipeline.
- [[Andrej Karpathy]] — author; former Tesla AI / OpenAI; known for educational LLM code and lectures.
- [[Muon Optimizer]] — second-order-flavored optimizer used alongside AdamW in `optim.py`.
- [[Pre-Training]], [[Fine-Tuning]], [[Tokenization]], [[Inference]] — nanochat is a working implementation of each.
- [[Scaling Laws]] — the `--depth` dial is compute-optimal scaling made concrete.
- [[GPT Family (OpenAI)]] — GPT-2 is the capability target; the tokenizer is GPT-4-style.
- [[HumanEval]], [[MMLU]] — included as evaluation tasks.
- [[Transformer Architecture]] — `gpt.py` is a compact decoder-only Transformer.

## Open Questions

- **Muon details:** the precise Muon variant and its interaction with AdamW across the parameter groups in `optim.py` is not specified in the README — worth reading the source to confirm. (Flagged; not yet verified against code.)
- **RL stage scope:** how nanochat's `chat_rl.py` reward is defined (verifiable-task reward vs. preference model) needs confirmation from source; described here from the README's task list and general design.
- nanochat post-dates this wiki's primary knowledge cutoff; leaderboard figures are as captured 2026-06-25 and will move.

## Sources

- karpathy-nanochat-2025
