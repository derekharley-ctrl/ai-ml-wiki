---
title: "Proximal Policy Optimization (PPO)"
type: technique
tags: [reinforcement-learning, ppo, rlhf, policy-gradient, alignment]
created: 2026-04-07
updated: 2026-04-07
sources: [ouyang-instructgpt-2022, rafailov-dpo-2023, huggingface-rlhf-blog]
related: [[RLHF]], [[Direct Preference Optimization]], [[Reward Model]], [[Fine-Tuning]], [[Alignment]], [[InstructGPT]]
status: current
---

## Summary

Proximal Policy Optimization (PPO) is an on-policy actor-critic reinforcement learning algorithm introduced by Schulman et al. (OpenAI, 2017). In the context of LLMs, it is the RL algorithm used in Stage 3 of the RLHF pipeline to optimize a language model policy against a trained reward model. Its key contribution is a clipped surrogate objective that prevents excessively large policy updates, making training more stable than vanilla policy gradient while avoiding the complexity of trust-region methods like TRPO. PPO is the algorithm behind InstructGPT, ChatGPT, and most RLHF-trained models — though it is increasingly being replaced by simpler offline methods like [[Direct Preference Optimization]].

## Key Points

- On-policy: policy must generate new samples each gradient step — computationally expensive
- Clipped surrogate objective prevents large destructive updates without solving a constrained optimization problem
- In RLHF: the policy is the LLM, the reward signal comes from the trained reward model, the KL penalty prevents reward hacking
- Required four large models to run simultaneously: policy, reference policy (frozen), reward model, critic/value model
- DPO eliminates PPO entirely by reparameterizing the RLHF objective as a supervised loss on preference pairs
- PPO may retain advantages at frontier scale where on-policy exploration matters — open research question

## The Algorithm

### Standard PPO Objective

The clipped surrogate loss:

```
L_CLIP(θ) = E_t [ min(r_t(θ) Â_t, clip(r_t(θ), 1-ε, 1+ε) Â_t) ]
```

Where:
- `r_t(θ) = π_θ(a_t | s_t) / π_θ_old(a_t | s_t)` — probability ratio (new policy / old policy)
- `Â_t` — advantage estimate at timestep t
- `ε` — clip ratio (typically 0.1–0.2)

The clip prevents the new policy from deviating too far from the old policy in a single update step.

### PPO in RLHF

Applied to language model fine-tuning, the "action" is generating a token, the "state" is the prompt + tokens generated so far, and the "reward" comes from the reward model at the end of generation.

The total reward signal at each response:

```
r = r_RM(x, y) - λ · KL(π_RL(y|x) || π_SFT(y|x))
```

Where:
- `r_RM(x, y)` — reward model score for response `y` to prompt `x`
- `λ · KL(...)` — KL penalty that penalizes deviation from the SFT reference policy
- `λ` — KL coefficient (typically 0.01–0.1)

The KL penalty is critical: without it, the policy learns to produce reward-hacking outputs (confident-sounding gibberish that fools the reward model but is useless).

### Computational Requirements

Running PPO for RLHF requires four models in memory simultaneously:
1. **Policy** (the LLM being trained) — receives gradient updates
2. **Reference policy** (frozen SFT model) — used to compute KL divergence
3. **Reward model** — scores completions
4. **Critic / value model** — estimates advantages for PPO updates

This quadruples the memory footprint vs. standard fine-tuning, making PPO expensive and infrastructure-intensive.

## Key Hyperparameters

| Hyperparameter | Typical Value | Effect |
|---|---|---|
| Clip ratio ε | 0.1–0.2 | How far policy can move per step |
| KL coefficient λ | 0.01–0.1 | Strength of reward-hacking prevention |
| Learning rate | 1e-6 to 1e-5 | Smaller than SFT; RL is noisy |
| Mini-batch size | 64–256 | Affects variance of gradient estimates |
| Epochs per rollout | 1–4 | How many times to reuse collected samples |

## PPO vs. DPO

[[Direct Preference Optimization]] (Rafailov et al., 2023) showed that the RLHF objective can be reparameterized without an explicit reward model or RL loop. The key mathematical insight: the optimal RLHF policy implies a reward function that cancels the partition function, yielding a simple binary cross-entropy loss on preference pairs.

| Aspect | PPO | DPO |
|---|---|---|
| Reward model | Explicit, trained separately | Implicit (in loss function) |
| Training | On-policy RL | Supervised (offline) |
| Memory | 4× model copies | ~1× model copy |
| Exploration | Yes (generates samples) | No (trains on fixed dataset) |
| Implementation complexity | High | Low |
| Performance | Matched or exceeded by DPO on standard tasks | Matches PPO; frontier advantage unclear |

DPO is now the default choice for most alignment work. PPO may retain advantages for tasks requiring online adaptive sampling, very large models, or when an explicit reward model is needed independently (e.g., for Best-of-N inference at serving time).

## Connections

- [[RLHF]] — PPO is Stage 3 of the RLHF pipeline; the policy optimizer
- [[Reward Model]] — the external model that provides the reward signal PPO optimizes
- [[Direct Preference Optimization]] — offline alternative that eliminates PPO; derived from the same RLHF objective
- [[Fine-Tuning]] — PPO is a fine-tuning method; specifically an RL-based one on top of SFT
- [[InstructGPT]] — first large-scale validation of PPO-RLHF for instruction following
- [[Alignment]] — PPO is the primary mechanism by which models are aligned to human preferences in the RLHF era

## Open Questions

- Does on-policy exploration via PPO produce meaningfully better alignment than offline DPO at frontier scale (>70B)?
- How sensitive is PPO performance to the quality and size of the reward model?
- Can PPO-based methods be made as simple to run as DPO without sacrificing its potential advantages?

## Sources

- `ouyang-instructgpt-2022` — arXiv:2203.02155
- `rafailov-dpo-2023` — arXiv:2305.18290
- `huggingface-rlhf-blog` — huggingface.co/blog/rlhf
