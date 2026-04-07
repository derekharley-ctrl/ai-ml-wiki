---
title: "GPQA"
type: benchmark
tags: [benchmarks, gpqa, expert-level, biology, chemistry, physics, google-proof]
created: 2026-04-07
updated: 2026-04-07
sources: [wolfe-llm-benchmarks-2026]
related: [[MMLU]], [[BIG-Bench]], [[Statistical Evaluation]], [[Benchmarks Overview]]
status: current
---

## Summary

GPQA (Graduate-level Google-Proof Q&A) is a small, expert-curated benchmark of 596 multiple-choice questions in biology, chemistry, and physics. Unlike MMLU (broad, sourced from exam banks), GPQA is narrow but extremely hard: questions are written from scratch by PhD-level domain experts, validated by other experts, and stress-tested against non-expert validators with unrestricted internet access for 30+ minutes. If a non-expert can answer it with Google, it doesn't qualify. Expert accuracy: ~65–80%; non-expert with web access: ~34%.

## Key Points

- 596 total questions (Extended); 448 (Main); 198 (Diamond — the hardest, most validated subset).
- Domains: Biology, Chemistry, Physics; subdivided into sub-domains.
- Format: multiple-choice, 4 options. Questions designed to also support open-ended answering (for future formats).
- 61 domain expert contributors (PhD-level or PhD-pursuing).
- Expert accuracy: 70–80% on Diamond; non-expert with unrestricted web access: ~34% (spending ~40 minutes average).
- Construction pipeline: (1) expert writes question, (2) expert validates + revises, (3) second expert answers, (4) three non-expert validators attempt with web access.
- The Diamond subset applies the tightest filter: both experts agree on the answer AND at most 1 non-expert answers correctly.
- As of 2025–2026, frontier reasoning models score in the expert range on GPQA Diamond; it remains active but approaching saturation at the top.

## Subset Definitions

| Subset | Size | Criteria |
|---|---|---|
| GPQA Extended | 546 | Full dataset |
| GPQA Main | 448 | ≥1 expert agrees + ≤2 non-experts correct |
| GPQA Diamond | 198 | Both experts agree + ≤1 non-expert correct |

## Construction Pipeline

### Step 1: Question Writing
Experts write candidate questions from scratch following these principles:
- Question must be difficult for non-experts even with web access
- Answerable by same-domain experts without web access
- Supports open-ended answering in addition to multiple-choice
- Includes written explanations for both correct and incorrect options

### Step 2: Expert Validation
A second domain expert (not the author) reviews and provides feedback. The question is revised based on this input.

### Step 3: Second Expert Verification
A third domain expert answers the (revised) question independently. This confirms the answer is correct and unambiguous to domain experts.

### Step 4: Non-Expert Validation
Three non-expert validators attempt each question with:
- No domain restrictions (any background)
- Unrestricted internet access
- Minimum 15 minutes per question (average ~40 minutes)

Non-expert performance defines which subset the question enters.

## Statistical Considerations

GPQA Diamond has only 198 questions. Per [[Statistical Evaluation]]:
- SE for a binary benchmark at 70% accuracy, n=198: SE ≈ √(0.7 × 0.3 / 198) ≈ 3.3%
- 95% CI is approximately ±6.4%
- Small improvements (e.g., 71% vs 72%) are not statistically significant at this scale
- Power to detect a 2% improvement at n=198 is low; need ~1,000+ questions for that sensitivity

## Connections

- [[MMLU]] — Complementary: MMLU is broad and large; GPQA is narrow and small but much harder.
- [[Statistical Evaluation]] — Small n (198 for Diamond) means confidence intervals are wide; important to keep in mind when comparing model scores.
- [[Benchmarks Overview]] — Landscape context.

## Open Questions

- GPQA was released in 2023. As reasoning models approach expert-level, will a GPQA-Diamond variant (GPQA-Platinum?) be needed?
- How do the three domains compare in difficulty, saturation rate, and expert calibration?
- Does the "non-expert with internet access" test adequately capture what "Google-proof" means in the era of LLM-assisted search?

## Sources

- wolfe-llm-benchmarks-2026
