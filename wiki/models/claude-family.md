---
title: "Claude Family (Anthropic)"
type: model
tags: [anthropic, claude, frontier-model, alignment, constitutional-ai, safety, cybersecurity]
created: 2026-04-08
updated: 2026-04-12
sources: [bai-constitutional-ai-2022, anthropic-claude3-techreport-2024, anthropic-mythos-glasswing-2026, model-family-deltas-2026-04-12]
related: [[Anthropic]], [[Constitutional AI]], [[RLHF]], [[Alignment]], [[Mechanistic Interpretability]], [[Reasoning Models]], [[SWE-bench]]
status: current
---

## Summary

The Claude family is Anthropic's series of frontier language models, spanning four named generations (Claude 1 through Claude 4.6) plus a restricted-preview successor (Claude Mythos), released from 2023 through 2026. Claude models are distinguished by their grounding in Constitutional AI and Anthropic's HHH (Helpful, Harmless, Honest) framework, their unusually long context windows from early in the lineage, and a consistent safety-first release philosophy that includes limited or staged access for the most capable variants. Claude 3 (2024) established the Haiku/Sonnet/Opus tier vocabulary that has persisted across generations; the current public docs now center the active numbered lineup on Claude Haiku 4.5, Claude Sonnet 4.6, and Claude Opus 4.6, while Claude Mythos Preview (April 2026) sits above them as a restricted-access branch.

---

## The Tier Structure

Beginning with Claude 3, Anthropic uses a consistent three-tier vocabulary:

| Tier | Target | Positioning |
|------|--------|-------------|
| **Haiku** | Production / high-throughput | Fastest and most cost-efficient; optimized for latency-sensitive tasks |
| **Sonnet** | General API use | Primary workhorse; best capability-per-cost for most production use cases |
| **Opus** | Research / complex reasoning | Highest capability; most compute-intensive |

Not every tier is released simultaneously, and capability has increased substantially within each tier across generations — Sonnet 3.7 outperforms Opus 3 on most benchmarks, for example.

---

## Model Lineage Table

| Model | Release | Context Window | Standout Feature |
|-------|---------|----------------|-----------------|
| Claude 1 | Mar 2023 | 9K tokens | Initial launch; HHH alignment via Constitutional AI |
| Claude 1.2 | Apr 2023 | 9K tokens | Incremental quality improvements |
| Claude 2 | Jul 2023 | 100K tokens | Dramatically expanded context; improved instruction following |
| Claude 2.1 | Nov 2023 | 200K tokens | Reduced hallucination; doubled context window |
| Claude 3 Haiku | Mar 2024 | 200K tokens | Fastest/cheapest Claude 3; competitive with prior-gen Opus |
| Claude 3 Sonnet | Mar 2024 | 200K tokens | Balanced capability/cost; primary production tier |
| Claude 3 Opus | Mar 2024 | 200K tokens | SOTA across most benchmarks at launch |
| Claude 3.5 Sonnet | Jun 2024 | 200K tokens | Surpassed Opus 3 on most tasks at lower cost; computer use |
| Claude 3.5 Haiku | Oct 2024 | 200K tokens | Fastest Claude 3.5; matched prior Sonnet quality |
| Claude 3.5 Sonnet v2 | Oct 2024 | 200K tokens | Improved coding; enhanced computer use |
| Claude 3.7 Sonnet | Feb 2025 | 200K tokens | First Claude with extended thinking (hybrid CoT); SOTA SWE-bench |
| Claude Haiku 4.5 | 2025-2026 | 200K tokens | Current efficient tier in public docs |
| Claude Sonnet 4.6 | Early 2026 | 200K tokens (1M beta) | Current workhorse frontier tier |
| Claude Opus 4.6 | Early 2026 | 200K tokens (1M beta) | Current top public Claude model |
| **Claude Mythos Preview** | **Apr 2026** | **TBD** | **"Step change" above Claude 4; restricted preview only** |

---

## Claude 1 and 2 (2023)

### Claude 1 (March 2023)

Claude 1 was Anthropic's initial public release, trained using [[Constitutional AI]] (RLAIF) — replacing human harm-labeling with an AI self-critique loop guided by a written constitution. The context window at 9K tokens was already substantially longer than GPT-3.5 at launch.

### Claude 2 (July 2023)

Claude 2 marked Anthropic's first serious long-context push: 100K tokens (roughly a short novel or a large codebase), which at launch was the longest context of any commercial model. This window was expanded to **200K tokens** in Claude 2.1 (November 2023) alongside work to reduce hallucination rates on long documents — a known failure mode when relevant context is buried deep in the window.

Claude 2 also demonstrated substantially improved performance on reasoning benchmarks and showed reduced tendency toward sycophancy compared to Claude 1, a documented concern in RLHF-aligned models.

---

## Claude 3 (March 2024)

### The Three-Model Launch

Claude 3 introduced the Haiku/Sonnet/Opus tier vocabulary and launched all three variants simultaneously:

- **Haiku**: Fastest and cheapest. Despite its position as the "small" model, it performed comparably to Claude 2 on many benchmarks — demonstrating the efficiency gains of the third generation.
- **Sonnet**: Balanced capability and cost; the intended default for most production use cases.
- **Opus**: Anthropic's most capable model at launch. At release it surpassed GPT-4 and Gemini Ultra on a majority of reported benchmarks including MMLU, GPQA, HumanEval, and GSM8K.

### Benchmark Performance (Claude 3 Opus at Launch)

| Benchmark | Claude 3 Opus | GPT-4 (Turbo) | Gemini 1.0 Ultra |
|-----------|---------------|---------------|-----------------|
| MMLU | 86.8% | 87.3% | 83.7% |
| GPQA Diamond | 50.4% | 35.7% | — |
| HumanEval | 84.9% | 87.0% | 74.4% |
| GSM8K | 95.0% | 92.0% | 94.4% |
| MATH | 60.1% | 52.9% | 53.2% |

*Scores as reported in the Claude 3 model card. Cross-lab comparisons require methodological caution — see [[MMLU]] and [[Statistical Evaluation]].*

### Constitutional AI and Safety Architecture

All Claude 3 models are trained using a multi-stage process: supervised fine-tuning → Constitutional AI (RLAIF) → RLHF with human feedback. The Constitutional AI stage replaces human harm-labeling with AI self-critique guided by a written list of principles (the "constitution"), reducing the burden on human annotators for harmful content classification. See [[Constitutional AI]] for the full methodology.

---

## Claude 3.5 (June–October 2024)

### Claude 3.5 Sonnet (June 2024)

The defining feature of Claude 3.5 Sonnet at launch was that it **surpassed Claude 3 Opus on most benchmarks while sitting in the mid-tier cost bracket** — compressing the prior Sonnet-to-Opus capability gap. This has become a recurring pattern in frontier model families (analogous to Gemini 2.0 Flash outperforming Gemini 1.5 Pro).

Claude 3.5 Sonnet also introduced **computer use** in public beta: the ability to interact with graphical user interfaces — clicking, typing, and scrolling — as part of agentic task completion. See [[AI Agents]] for the broader architectural context.

**SWE-bench Verified**: 49.0% (self-reported with internal scaffolding; Anthropic's first strong showing on real GitHub issue resolution).

### Claude 3.5 Haiku and Sonnet v2 (October 2024)

Two simultaneous releases:
- **3.5 Haiku**: A Haiku-tier model matching the quality of the original 3.5 Sonnet while being substantially faster and cheaper.
- **3.5 Sonnet v2**: Enhanced coding and improved computer use capability.

---

## Claude 3.7 Sonnet (February 2025)

Claude 3.7 Sonnet introduced **extended thinking** — a hybrid mode where the model can spend variable amounts of compute on internal chain-of-thought deliberation before producing an answer. This places it in the [[Reasoning Models]] category alongside OpenAI's o1 family and DeepSeek-R1.

Key characteristics:
- **Hybrid model**: Can be queried without extended thinking (standard mode) or with a configurable thinking budget (reasoning mode).
- **SWE-bench Verified**: 70.3% — top result at time of release, demonstrating that extended thinking delivers substantial gains on agentic coding tasks.
- **Coding**: Strong performance on HumanEval and LiveCodeBench; designed with software engineering workflows as a primary target.

The extended thinking approach is architecturally distinct from DeepSeek-R1's pure RL-from-verifiable-rewards method; Anthropic has not fully disclosed the training methodology, but the hybrid (thinking on/off) design suggests a different training objective than DeepSeek's pure reasoning model approach.

---

## Claude 4.5 / 4.6 (2025-2026)

The earlier version of this page treated "Claude 4" as a coarse generational snapshot. Anthropic's current model docs are more specific: the active numbered family state is now expressed as **Claude Haiku 4.5**, **Claude Sonnet 4.6**, and **Claude Opus 4.6**.

This is a meaningful update, not a cosmetic rename:

- `Claude Opus 4.6` is presented as the best choice for the most complex work.
- `Claude Sonnet 4.6` is the current general-purpose production tier.
- `Claude Haiku 4.5` is the active efficiency tier.
- `Opus 4.6` and `Sonnet 4.6` support **200K context by default** and **1M context in beta**.

The family therefore now has a clearer split between public product tiers and the separate restricted Mythos branch.

**Claude Opus 4.6 benchmark reference points** (used for Mythos comparison below):
- SWE-bench Pro: 53.4%
- SWE-bench Verified: 80.8%
- Terminal-Bench 2.0: 65.4%
- CyberGym (Vulnerability Reproduction): 66.6%

---

## Claude Mythos Preview (2026)

### Overview

Announced April 7, 2026, simultaneously with **Project Glasswing** — a cybersecurity initiative — Claude Mythos Preview is Anthropic's most capable model to date. Anthropic describes it as a **"step change" above Claude 4**, not an incremental improvement. As of announcement it is **not publicly available**: access is restricted to approximately 40+ vetted security organizations plus Project Glasswing founding partners, with Anthropic stating that general availability will require new safeguards to be developed and validated first.

Source: `anthropic-mythos-glasswing-2026` — https://www.anthropic.com/glasswing

### Benchmark Performance

| Benchmark | Mythos Preview | Claude Opus 4.6 | Notes |
|-----------|---------------|-----------------|-------|
| CyberGym (Vulnerability Reproduction) | **83.1%** | 66.6% | +16.5 pp |
| SWE-bench Pro | **77.8%** | 53.4% | +24.4 pp |
| Terminal-Bench 2.0 | **82.0%** | 65.4% | +16.6 pp |
| SWE-bench Verified | **93.9%** | 80.8% | +13.1 pp |

The SWE-bench Pro gain (+24.4 pp) is particularly notable — SWE-bench Pro is a harder, less-saturated variant of the standard SWE-bench benchmark, making large gains on it a stronger signal than gains on the increasingly saturated Verified subset.

### Security Capabilities

Mythos Preview's security capabilities are **emergent from strong coding and reasoning**, not the result of specific cybersecurity training. Demonstrated capabilities include:

- **Zero-day discovery**: Found thousands of zero-day vulnerabilities in major operating systems and browsers.
- **Historical depth**: Oldest confirmed find is a 27-year-old bug in OpenBSD; also identified a 16-year-old vulnerability in FFmpeg and multiple Linux kernel exploits.
- **Full-chain autonomy**: Can autonomously identify vulnerabilities AND develop working exploits with minimal human guidance.

The full-chain autonomy is the primary reason for restricted access — a model that can both find and exploit vulnerabilities with minimal human involvement represents a qualitatively different risk profile than prior frontier models.

### Project Glasswing

Project Glasswing is Anthropic's cybersecurity partnership initiative launched alongside Mythos Preview. It provides vetted security organizations controlled access to Mythos for legitimate security research — vulnerability hunting, patch development, threat intelligence.

**Founding partners:**

| Sector | Organizations |
|--------|--------------|
| Cloud / Hyperscalers | AWS, Google, Microsoft |
| Hardware / Semiconductors | Apple, Broadcom, NVIDIA |
| Networking / Security | Cisco, CrowdStrike, Palo Alto Networks |
| Finance | JPMorganChase |
| Open Source | Linux Foundation |

**Financial commitments:**
- $100M in model usage credits to Glasswing partner organizations
- $2.5M to Alpha-Omega / OpenSSF (open-source software security)
- $1.5M to Apache Software Foundation

Beyond the founding partners, approximately 40+ additional vetted security organizations have been granted access under the Glasswing framework.

### Safety Approach

Anthropic's stated rationale for restricted access:
1. **No general availability pending new safeguards**: The existing safety framework (Constitutional AI, HHH, standard trust-and-safety tooling) is considered insufficient for a model with full-chain autonomous exploit capability.
2. **Cyber Verification Program**: A planned credentialing process for legitimate security professionals to eventually gain broader access — analogous to how dual-use research is managed in biosafety.
3. **Asymmetric risk framing**: Anthropic's position is that the defensive value (finding and patching vulnerabilities before adversarial actors do) justifies restricted access to offensive-capable systems — but only with institutional controls.

This represents a notable shift in Anthropic's release philosophy: prior Claude generations have been generally available via API. Mythos Preview is, as of April 2026, the first Claude model without a public API release path at the time of announcement.

---

## Architecture Notes

### What Anthropic Has Disclosed

| Feature | Status | Notes |
|---------|--------|-------|
| Constitutional AI | Confirmed, all generations | RLAIF self-critique; replaces human harm labeling |
| RLHF | Confirmed, all generations | Used in combination with CAI |
| Extended thinking | Confirmed from 3.7 | Hybrid on/off; variable compute budget |
| Context window | Confirmed | 200K from Claude 2.1 onward; 1M beta on Opus 4.6 and Sonnet 4.6 |
| Architecture (Transformer) | Implicit | Never explicitly confirmed but consistent with all evidence |
| MoE usage | Undisclosed | Whether any Claude model uses sparse MoE has not been confirmed |
| Parameter counts | Undisclosed | No Claude model has had parameter counts officially disclosed |
| Mythos training approach | Undisclosed | Whether Mythos uses RL from verifiable rewards (a la o1/R1) is not confirmed |

### Undisclosed

Anthropic has not published parameter counts, expert counts (if MoE), or granular training data composition for any Claude model. The extended thinking training methodology in 3.7 and presumably Mythos has not been disclosed at the level of DeepSeek-R1's open paper. This opacity is consistent with frontier lab norms but contrasts with DeepSeek's fully open training recipe.

---

## Connections

- [[Constitutional AI]] — The alignment method at the core of every Claude generation; Anthropic's primary contribution to alignment methodology.
- [[Anthropic]] — Parent organization; founded by ex-OpenAI researchers; all Claude research, safety, and deployment work originates here.
- [[RLHF]] — Combined with Constitutional AI in Claude's training pipeline; see also [[Reward Model]] for the reward modeling component.
- [[Reasoning Models]] — Claude 3.7 Sonnet and likely Mythos Preview belong to the extended-thinking/reasoning model category alongside o1 and DeepSeek-R1.
- [[SWE-bench]] — Claude 3.7 (70.3%), Opus 4.6 (80.8%), and Mythos (93.9%) trace Anthropic's trajectory as the primary coding benchmark signal for this family.
- [[AI Agents]] — Computer use (3.5 Sonnet) and Mythos's autonomous exploit capability both represent agentic deployment; the context quality / scaffolding design principles apply.
- [[Alignment]] — Claude's development arc is an applied case study in alignment research: Constitutional AI → RLHF → extended thinking → safety-restricted access as capability grows.
- [[Mechanistic Interpretability]] — Anthropic's interpretability research (Transformer Circuits Thread, sparse autoencoders) runs parallel to Claude model development; [[Chris Olah]] leads this work.

---

## Open Questions

1. **Mythos architecture**: Does Mythos use sparse MoE? RL-from-verifiable-rewards like DeepSeek-R1? The "step change" framing implies architectural or training-recipe novelty beyond scaling, but nothing has been disclosed.
2. **General availability timeline**: When and under what conditions will Mythos be made generally available? The "new safeguards" requirement is stated but not specified.
3. **MoE across the family**: Does any Claude model use sparse MoE? Anthropic's unusual efficiency at long context (200K standard) could be consistent with MoE, but there is no public confirmation.
4. **Alignment under extended thinking**: Does the extended thinking chain honor Constitutional AI constraints, or is there a risk that the reasoning trace finds constraint-circumventing paths? This is an active concern in the reasoning model safety literature.
5. **Defensive vs. offensive balance**: Project Glasswing is predicated on Mythos's offensive capability being more valuable for defense than for attack in the hands of vetted actors. Whether this asymmetry holds at scale — and how it changes if adversaries access equivalent models — is an open empirical and policy question.
6. **Parameter counts**: No Claude model has ever had parameters officially disclosed; rough estimates from inference latency and pricing signals range from ~50B for Haiku-tier to several hundred billion for Opus-tier, but these remain speculative.

---

## Sources

- `bai-constitutional-ai-2022` — Bai et al. (2022). *Constitutional AI: Harmlessness from AI Feedback.* arXiv:2212.08073. Primary methodology paper for Claude's alignment approach.
- `anthropic-claude3-techreport-2024` — Anthropic (2024). *Claude 3 Model Card.* Benchmark comparisons, safety evaluations, Constitutional AI pipeline description.
- `anthropic-mythos-glasswing-2026` — Anthropic (2026-04-07). *Project Glasswing and Claude Mythos Preview announcement.* https://www.anthropic.com/glasswing
- `model-family-deltas-2026-04-12` — Update memo capturing the public-family shift to Claude Haiku 4.5, Sonnet 4.6, and Opus 4.6.
