# Source: nanochat (Andrej Karpathy)

- **URL:** https://github.com/karpathy/nanochat
- **Author:** Andrej Karpathy
- **Type:** Open-source code repository (README + file structure)
- **License:** MIT
- **Captured:** 2026-06-25
- **Cite:** @misc{nanochat, author = {Andrej Karpathy}, title = {nanochat: The best ChatGPT that \$100 can buy}, year = {2025}, publisher = {GitHub}, url = {https://github.com/karpathy/nanochat}}

---

## Tagline

"The best ChatGPT that $100 can buy." nanochat is the simplest experimental harness for training LLMs. Designed to run on a single GPU node; minimal/hackable code covering all major LLM stages: tokenization, pretraining, finetuning, evaluation, inference, and a chat UI.

Example: train your own GPT-2-capability LLM (cost ~$43,000 in 2019) for ~$48 (~2 hours of an 8XH100 node), then talk to it in a ChatGPT-like web UI. On a spot instance total cost can be closer to ~$15.

nanochat trains a miniseries of compute-optimal models via one complexity dial: `--depth` (number of transformer layers). GPT-2 capability is ~depth 26. All other hyperparameters (width, number of heads, learning-rate adjustments, training horizon, weight decay) are derived automatically to stay compute-optimal.

## Time-to-GPT-2 Leaderboard (the "GPT-2 speedrun")

Inspired by modded-nanogpt. The metric is wall-clock time to train a nanochat model to GPT-2-grade capability, measured by the DCLM CORE score (GPT-2 reference CORE = 0.256525) on an 8XH100 node. `runs/speedrun.sh` is the reference recipe.

Leaderboard (selected rows):
- #0 — 168 hours — CORE 0.2565 — Original OpenAI GPT-2 checkpoint (2019, OpenAI)
- #1 — 3.04 h — val_bpb 0.74833 — CORE 0.2585 — d24 baseline (Jan 29 2026, @karpathy)
- #2 — 2.91 h — CORE 0.2578 — d26 +fp8 (Feb 2 2026)
- #3 — 2.76 h — CORE 0.2602 — bump total batch size to 1M tokens (Feb 5 2026)
- #4 — 2.02 h — CORE 0.2571 — change dataset to NVIDIA ClimbMix (Mar 4 2026)
- #5 — 1.80 h — CORE 0.2690 — autoresearch round 1 (Mar 9 2026)
- #6 — 1.65 h — CORE 0.2626 — autoresearch round 2 (Mar 14 2026)

In 2019 GPT-2 training cost ~$43,000; at ~$3/GPU/hr an 8XH100 node is ~$24/hr, so ~2 hours ≈ ~$48.

## Getting started

Dependency management via `uv`.
- `uv sync --extra gpu` (CUDA A100/H100), `uv sync --extra cpu` (CPU/MPS), then `source .venv/bin/activate`.
- Dev extras add pytest, matplotlib, ipykernel, transformers.

Reproduce + talk to GPT-2: the entire pipeline is in the single file `runs/speedrun.sh`, designed for an 8XH100 node. `bash runs/speedrun.sh` (~3 hours). Then `python -m scripts.chat_web` to serve the ChatGPT-like web UI. The speedrun produces a ~4e19 FLOPs capability model ("a bit like talking to a kindergartener").

Notes: runs on 8XA100 (slower); runs on a single GPU by omitting `torchrun` (auto gradient accumulation, ~8× longer); <80GB GPUs need `--device-batch-size` reduced (32 → 16/8/4/2/1) to avoid OOM. Mostly vanilla PyTorch (xpu/mps supported but not all exercised).

## Research

Scripts of interest: `runs/scaling_laws.sh`, `runs/miniseries.sh`. Favorite quick-experiment scale: a 12-layer (GPT-1 sized) model, ~5 min pretraining runs, via `scripts.base_train --depth=12`. Monitor in wandb: `val_bpb` (bits per byte, vocab-size-invariant), `core_metric` (DCLM CORE), VRAM, `train/mfu` (Model FLOPs Utilization), `train/tok_per_sec`. nanochat is configured around the single complexity dial of transformer depth; any change must work principled across all depths.

## Precision / dtype

No `torch.amp.autocast`. Precision managed explicitly via a single global `COMPUTE_DTYPE` in `nanochat/common.py`, auto-detected:
- CUDA SM 80+ (A100/H100): bfloat16 (native bf16 tensor cores)
- CUDA SM <80 (V100/T4): float32 (fp16 available via NANOCHAT_DTYPE=float16, uses GradScaler)
- CPU/MPS: float32

Override via `NANOCHAT_DTYPE`. Weights stored in fp32 (optimizer precision); a custom `Linear` layer casts to COMPUTE_DTYPE during forward; embeddings stored directly in COMPUTE_DTYPE to save memory. Same mixed-precision benefit as autocast but explicit. float16 training auto-enables GradScaler in base_train.py; SFT supports it, RL currently does not; fp16 inference works everywhere.

## Guides (linked from the repo, most→least recent)

- Feb 1 2026: "Beating GPT-2 for <<$100: the nanochat journey" (Discussions #481)
- Jan 7 miniseries v1 (Discussions #420)
- "counting r in strawberry (and how to add abilities generally)" (Discussions #164)
- "infusing identity to your nanochat" — tune personality via synthetic data into the SFT stage (Discussions #139)
- Oct 13 2025: original nanochat post (Discussions #1)

## File structure (annotated)

```
nanochat/
├── checkpoint_manager.py   # Save/Load model checkpoints
├── common.py               # Misc utilities; defines COMPUTE_DTYPE
├── core_eval.py            # Evaluates base model CORE score (DCLM paper)
├── dataloader.py           # Tokenizing distributed data loader
├── dataset.py              # Download/read pretraining data
├── engine.py               # Efficient inference with KV Cache
├── execution.py            # Lets the LLM execute Python code as a tool
├── gpt.py                  # The GPT nn.Module Transformer
├── loss_eval.py            # Evaluate bits per byte (instead of loss)
├── optim.py                # AdamW + Muon optimizer, 1GPU and distributed
├── report.py               # Writes the nanochat Report
├── tokenizer.py            # BPE Tokenizer wrapper in style of GPT-4
└── ui.html                 # HTML/CSS/JS for nanochat frontend
scripts/
├── base_eval.py            # Base model: CORE score, bits per byte, samples
├── base_train.py           # Base model: train
├── chat_cli.py             # Chat model: talk over CLI
├── chat_eval.py            # Chat model: eval tasks
├── chat_rl.py              # Chat model: reinforcement learning
├── chat_sft.py             # Chat model: train SFT
├── chat_web.py             # Chat model: talk over WebUI
├── tok_eval.py             # Tokenizer: evaluate compression rate
└── tok_train.py            # Tokenizer: train it
tasks/
├── arc.py                  # Multiple-choice science questions
├── common.py               # TaskMixture | TaskSequence
├── customjson.py           # Task from arbitrary jsonl convos
├── gsm8k.py                # Grade-school math
├── humaneval.py            # Simple Python coding task (misnomer)
├── mmlu.py                 # Multiple-choice broad-topic questions
├── smoltalk.py             # SmolTalk conglomerate dataset (HF)
└── spellingbee.py          # Teaches model to spell/count letters
runs/
├── miniseries.sh           # Miniseries training
├── runcpu.sh               # Run on CPU/MPS (tiny)
├── scaling_laws.sh         # Scaling-law experiments
└── speedrun.sh             # Train the ~$100 nanochat d20
```

## Contributing / philosophy

Goal: improve the state of the art in micro-models accessible end-to-end on budgets < $1000. Accessibility = cost AND cognitive complexity. Not an exhaustively configurable framework: no giant config objects, model factories, or if-then-else monsters. A single, cohesive, minimal, readable, hackable, maximally-forkable "strong baseline" codebase that runs start to end and produces a ChatGPT model you can talk to. AI policy: disclose substantial LLM contribution in PRs that you have not written or do not fully understand.

## Acknowledgements

- Name derives from nanoGPT (which only covered pretraining).
- Inspired by modded-nanoGPT (Keller Jordan) — gamified nanoGPT with metrics + a leaderboard; borrows ideas and some pretraining implementation.
- HuggingFace for fineweb and smoltalk; Lambda for compute; Alec Radford for advice; Sofie (@svlandeg) repo management.

## Languages

Python 76.4%, Jupyter Notebook 16.7%, HTML 3.8%, Shell 3.1%.
