---
title: "deepseek-r1-2025"
type: paper
tags: [reasoning, reinforcement-learning, grpo, chain-of-thought, test-time-compute, distillation, open-weights]
created: 2026-04-07
updated: 2026-04-07
sources: [deepseek-r1-2025]
related: [[Reasoning Models]], [[RLHF]], [[DeepSeek-V3]], [[Scaling Laws]], [[Mixture of Experts]], [[GPQA]], [[HumanEval]], [[Alignment]], [[Direct Preference Optimization]]
status: current
---

## Summary

DeepSeek-R1 (arXiv:2501.12948, published Nature vol. 645, 2025) demonstrates that advanced reasoning capability — including spontaneous self-reflection, backtracking, and strategy revision — can be developed in LLMs through reinforcement learning with verifiable outcome rewards, without requiring human-annotated reasoning traces. The paper presents two models: DeepSeek-R1-Zero (pure RL, no supervised CoT data) and DeepSeek-R1 (multi-stage pipeline adding cold-start SFT and rejection sampling). DeepSeek-R1 matches OpenAI o1-1217 on AIME 2024 (79.8% vs. 79.2%) and exceeds it on several benchmarks. All weights are released under MIT license; the training recipe is fully published — the first complete open disclosure of a frontier reasoning model.

## Key Points

- Pure RL from a base model produces emergent reasoning behaviors (R1-Zero): self-reflection, verification, and backtracking arise without any supervised chain-of-thought data.
- The "aha moment" phenomenon — a model verbally recognizing it needs to reconsider — emerges organically from outcome rewards, not from training on such patterns.
- R1-Zero has two failure modes addressed in R1: language mixing in the CoT (switches mid-reasoning between languages) and poor readability.
- DeepSeek-R1's four-stage pipeline (cold-start SFT → reasoning RL → rejection-sampling SFT → general RL) produces a model competitive with OpenAI o1-1217 at comparable or lower inference cost.
- GRPO eliminates the critic model required by PPO; advantage is estimated from the group of sampled completions per prompt, reducing memory and compute overhead.
- Distillation into small dense models (7B–70B) is highly effective: R1-Distill-Qwen-7B (7B parameters) outperforms QwQ-32B-Preview (32B) on AIME 2024. Distilled reasoning patterns generalize far beyond what RL on the small model achieves directly.
- Weights for both DeepSeek-R1 and six distilled variants (1.5B, 7B, 8B, 14B, 32B, 70B on Qwen and Llama bases) are MIT-licensed.

## Architecture and Training

### Base Model

DeepSeek-R1 is built on [[DeepSeek-V3]]-Base: a 671B total parameter / 37B active parameter Mixture of Experts Transformer. Each forward pass activates 37B parameters via top-2 routing across 256 experts per layer. The reasoning training adds no architectural changes; it is entirely a training-regime innovation layered on an existing MoE.

### GRPO Algorithm

Group Relative Policy Optimization replaces PPO's separate value/critic network with group-based advantage estimation:

```
A_i = (r_i - mean({r_1,...,r_G})) / std({r_1,...,r_G})

J_GRPO(θ) = E[(1/G) Σ_i min(ratio_i·A_i, clip(ratio_i, 1-ε, 1+ε)·A_i) - β·KL(π_θ||π_ref)]
```

Where `ratio_i = π_θ(o_i|q) / π_θ_old(o_i|q)` is the importance weight for sampled output `o_i`.

Training hyperparameters:
- Learning rate: 3e-6
- KL coefficient β: 0.001
- Clip ratio ε: 10
- Group size G: 16 samples per prompt
- Max output length: 32,768 tokens
- Batch: 32 unique questions × 16 = 512 rollouts per step

### Reward Functions

Two reward components, summed directly:

**Accuracy rewards:** Rule-based correctness checking.
- Math: final answer in a boxed format, checked against ground truth
- Code (LeetCode problems): compiler execution against predefined test cases
- Multiple choice: answer token matching

**Format rewards:** Enforce `<think>...</think>` tags wrapping the reasoning trace.

Stage 2 adds a third component: **language consistency reward** — proportion of target language words in the CoT. This addresses R1-Zero's language mixing problem.

No process rewards (step-level supervision) are used anywhere in training. All reward signal is outcome-based.

### Four-Stage Training Pipeline (DeepSeek-R1)

**Stage 1 — Cold Start SFT:**
Fine-tune DeepSeek-V3-Base on thousands of curated long-CoT examples. Format:
```
|<special_token>|<reasoning_process>|<special_token>|<summary>
```
Collection methods: few-shot prompting with long-CoT exemplars; prompting models to generate detailed answers with explicit reflection/verification; DeepSeek-R1-Zero outputs refined by human annotators; filtered for readability (no mixed-language, no overlong paragraphs, no unstructured code blocks).

Purpose: provide a stable initialization for RL rather than starting from a raw base model, which reduces early-RL instability.

**Stage 2 — Reasoning-Oriented RL:**
Apply GRPO (same process as R1-Zero) from the Stage 1 checkpoint. Reward = accuracy reward + language consistency reward (summed). Train until convergence on reasoning tasks (math, code, logic).

**Stage 3 — Rejection Sampling + SFT:**
Sample multiple completions from the Stage 2 RL checkpoint; retain only correct completions (rule-based for math/code; generative reward model using DeepSeek-V3 as judge for other tasks). Produces ~600k reasoning samples. Add ~200k non-reasoning samples from DeepSeek-V3's SFT data (writing, factual QA, translation, self-cognition). Fine-tune DeepSeek-V3-Base for 2 epochs on the combined ~800k sample dataset.

**Stage 4 — Secondary RL (All Scenarios):**
Second RL pass combining:
- Reasoning rewards: rule-based accuracy for math, code, and logic puzzles
- General rewards: helpfulness and harmlessness from a trained reward model

Helpfulness signal focuses on the final answer summary; harmlessness signal evaluates the entire response including the CoT.

### DeepSeek-R1-Zero (Ablation/Baseline)

Same GRPO setup but applied directly to DeepSeek-V3-Base without Stage 1 cold-start data and without Stage 3 rejection sampling. Reward = accuracy + format only (no language consistency reward). Demonstrates that reasoning emerges from outcome rewards alone. Reaches 71.0% pass@1 on AIME 2024 and 86.7% with majority voting (cons@64).

### Distillation

Knowledge distillation from DeepSeek-R1 into dense base models (Qwen2.5 and Llama-3 series). Method: generate 800k reasoning traces from R1 via rejection sampling; SFT the target small model on these traces. No RL is applied to the distilled models — they learn the reasoning *pattern* as a supervised signal. This is cheaper and more effective than running GRPO directly on the small models.

## Results

### Flagship Model: DeepSeek-R1 vs. Contemporaries (Table 4)

**Reasoning Benchmarks:**

| Benchmark | DeepSeek-R1 | o1-1217 | o1-mini | DeepSeek-V3 |
|-----------|-------------|---------|---------|-------------|
| AIME 2024 pass@1 | **79.8%** | 79.2% | 63.6% | 39.2% |
| MATH-500 | **97.3%** | 96.4% | 90.0% | 90.2% |
| GPQA Diamond | 71.5% | **75.7%** | 60.0% | 59.1% |
| LiveCodeBench (CoT) | **65.9%** | 63.4% | 53.8% | 40.5% |
| Codeforces rating | 2029 (96.3%ile) | **2061 (96.6%ile)** | 1820 (93.4%ile) | 1417 |
| SWE-Bench Verified | 49.2% | **48.9%** | — | 42.0% |

Note: SWE-Bench result uses an undisclosed agentic harness and may not be directly comparable to published results from other labs.

**Knowledge and General Capability:**

| Benchmark | DeepSeek-R1 | o1-1217 | o1-mini | DeepSeek-V3 |
|-----------|-------------|---------|---------|-------------|
| MMLU | 90.8% | **91.8%** | 85.2% | 88.5% |
| MMLU-Redux | 92.9% | — | 86.7% | 89.1% |
| MMLU-Pro | **84.0%** | — | 80.3% | 75.9% |
| SimpleQA | 30.1% | **47.0%** | — | 24.9% |
| AlpacaEval 2.0 (LC) | **87.6%** | — | — | 70.0% |
| ArenaHard | 92.3% | — | 92.0% | 85.5% |
| C-Eval | **91.8%** | — | — | 86.5% |

SimpleQA gap (30.1% vs. o1's 47.0%) is notable: R1 is weaker on factual retrieval questions, likely because RL training optimizes for reasoning on verifiable tasks rather than factual recall.

### Distilled Models vs. o1-mini (Table 5)

| Model | Params | AIME 2024 | MATH-500 | GPQA Diamond | Codeforces |
|-------|--------|-----------|----------|--------------|------------|
| QwQ-32B-Preview | 32B | 50.0% | 90.6% | 65.2% | 1316 |
| R1-Distill-Qwen-1.5B | 1.5B | 28.9% | 83.9% | 59.1% | 954 |
| R1-Distill-Qwen-7B | 7B | **55.5%** | 92.8% | 59.1% | 1189 |
| R1-Distill-Llama-8B | 8B | 50.4% | 89.1% | 55.0% | 1205 |
| R1-Distill-Qwen-14B | 14B | 69.7% | 93.9% | 59.1% | 1481 |
| R1-Distill-Qwen-32B | 32B | **72.6%** | 94.3% | 62.1% | 1691 |
| R1-Distill-Llama-70B | 70B | 70.0% | 94.5% | 65.2% | 1633 |
| o1-mini | ~? | 63.6% | 90.0% | 60.0% | 1820 |

R1-Distill-Qwen-32B exceeds o1-mini on AIME (72.6% vs. 63.6%), MATH-500 (94.3% vs. 90.0%), and LiveCodeBench (62.1% vs. 53.8%). o1-mini retains an edge on Codeforces rating.

### AIME 2024 Deep Dive (Table 2)

| Model | pass@1 | maj@16 | cons@64 |
|-------|--------|--------|---------|
| o1-0912 | 74.4% | — | — |
| DeepSeek-R1-Zero | 71.0% | — | 86.7% |
| DeepSeek-R1 | 79.8% | — | — |

The jump from R1-Zero (71.0%) to R1 (79.8%) on pass@1 reflects the benefit of the cold-start + rejection sampling pipeline. The cons@64 result for R1-Zero (86.7%) — matching o1-0912's reported single-sample performance — demonstrates the power of test-time compute scaling.

## Significance

**For the field:**
1. Confirms the RL-with-verifiable-rewards paradigm for reasoning is reproducible and scalable outside OpenAI. o1's results are no longer unique to a closed organization.
2. Establishes that reasoning capability can be efficiently transferred via distillation. A 7B model can acquire frontier reasoning patterns without direct RL training.
3. Provides the first fully open training recipe for a reasoning model at this performance tier. This enables ablation studies, extensions, and safety research by the broader community.
4. Demonstrates GRPO as a practical alternative to PPO for reasoning RL — simpler implementation, no critic model, competitive results.

**Cost context:** DeepSeek-R1 is built on DeepSeek-V3, which cost approximately $5.6M to pre-train. The entire DeepSeek-R1 reasoning training pipeline was reported to add modest additional cost atop this. Contrast with estimated $100M+ training costs for comparable Western frontier models.

**Open source impact:** Within weeks of release, R1's weights and recipe inspired dozens of community reproductions and extensions, including attempts to replicate R1-Zero from scratch ("open-r1", "TinyZero", etc.) and fine-tuned variants.

## Connections

- [[Reasoning Models]] — comprehensive concept page covering R1, o1, and the reasoning model paradigm
- [[DeepSeek-V3]] — the base MoE model that R1 is built on; 671B/37B active
- [[RLHF]] — R1's RL training shares policy gradient machinery with RLHF but uses verifiable rewards instead of human preference labels; no reward model is needed for math/code
- [[Direct Preference Optimization]] — DPO is an RLHF alternative but is not used for reasoning training; operates on fixed preference pairs rather than on-policy rollouts
- [[Scaling Laws]] — reasoning models introduce a test-time compute scaling axis orthogonal to pre-training compute; R1 pushes on this axis explicitly
- [[Mixture of Experts]] — DeepSeek-V3-Base is a MoE model; reasoning training atop MoE base demonstrates composability of the two architectural/training innovations
- [[GPQA]] — GPQA Diamond (198 expert-level questions) is a primary evaluation target; R1's 71.5% vs. human PhD 69.7% is a headline result
- [[HumanEval]] — R1's coding capability is evaluated on LiveCodeBench (more current than HumanEval); SWE-Bench Verified is the agentic coding signal
- [[Alignment]] — hidden vs. visible CoT is an alignment-relevant design choice; R1's exposed `<think>` blocks have different safety properties than o1's hidden reasoning

## Open Questions

- R1-Zero's language mixing failure: why does outcome-only RL produce multi-language CoT from a multilingual base? Is the base model's code-switching an efficiency shortcut the RL policy exploits?
- The gap between R1's GPQA Diamond (71.5%) and o1-1217's (75.7%) persists even at matched AIME performance. Is this explained by training data distribution or by a fundamental difference in how the models acquire scientific knowledge?
- Distillation without RL: distilled models inherit the reasoning *pattern* but not the RL-learned *policy* for when to use it. Do distilled models over-use the CoT format on simple problems? This is an unexplored cost-quality trade-off.
- Process reward models (PRMs): this paper uses only outcome rewards. Would adding step-level process supervision (a PRM scoring each reasoning step) improve performance further, or does it introduce supervision bottlenecks that cancel the benefit?
- Does the four-stage pipeline generalize to other base models, or is it specifically calibrated to DeepSeek-V3's capabilities and failure modes?

## Sources

- `deepseek-r1-2025` — DeepSeek-AI (2025). "DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning." arXiv:2501.12948. Nature vol. 645, pp. 633–638 (2025).
