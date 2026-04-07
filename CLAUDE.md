# CLAUDE.md — AI/ML Wiki Schema

This file governs every interaction in this session. Read it fully before doing anything.

---

## Purpose

This is a **personal knowledge wiki** for deep, compounding learning about:
- Artificial Intelligence (AI)
- Machine Learning (ML)
- Deep Learning (DL)
- Natural Language Processing (NLP)
- Reinforcement Learning (RL)
- AI Safety & Alignment
- AI Systems & Infrastructure
- Cognitive Science (as it relates to AI)
- Mathematics & Statistics underpinning the above

The LLM (Claude) writes and maintains all wiki content. The human curates sources, directs analysis, and asks questions. The wiki accumulates knowledge permanently — nothing is re-derived from scratch on every query.

---

## Directory Layout

```
AI-LLM/                        ← vault root
├── CLAUDE.md                  ← this file (schema/rules)
├── raw/                       ← immutable source documents
│   ├── papers/                ← PDF or markdown of academic papers
│   ├── articles/              ← web articles, blog posts (clipped to markdown)
│   ├── books/                 ← book chapters, notes
│   ├── talks/                 ← transcripts, talk notes
│   └── assets/                ← downloaded images referenced in sources
├── wiki/                      ← LLM-maintained knowledge base
│   ├── index.md               ← content catalog (updated every ingest)
│   ├── log.md                 ← append-only chronological log
│   ├── overview.md            ← high-level evolving synthesis of the field
│   ├── concepts/              ← fundamental ideas (attention, backprop, etc.)
│   ├── models/                ← specific model pages (GPT-4, Claude 3, etc.)
│   ├── papers/                ← paper summaries and analysis
│   ├── people/                ← researchers, key figures
│   ├── organizations/         ← labs, companies, institutes
│   ├── techniques/            ← methods, algorithms, training recipes
│   ├── benchmarks/            ← evaluations, leaderboards, datasets
│   ├── history/               ← timeline pages, AI winters, breakthroughs
│   └── outputs/               ← analyses, comparisons, synthesized answers
└── outputs/                   ← generated artifacts (slide decks, charts)
```

**Rules:**
- `raw/` is immutable. Never edit source files.
- `wiki/` is entirely LLM-owned. The human reads; the LLM writes.
- `outputs/` inside `wiki/` stores valuable query answers as permanent pages.
- Every file in `wiki/` (except index.md and log.md) has YAML frontmatter.

---

## Page Format

### YAML Frontmatter (required on all wiki pages except index.md and log.md)

```yaml
---
title: "Page Title"
type: concept | model | paper | person | organization | technique | benchmark | history | output | overview
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: [source-slug-1, source-slug-2]
related: [[Page Name 1]], [[Page Name 2]]
status: stub | draft | current | archived
---
```

**status meanings:**
- `stub` — placeholder, minimal content, needs expansion
- `draft` — substantive content but may have gaps
- `current` — reasonably complete and up-to-date
- `archived` — superseded or historical, kept for reference

### Body Structure

Each page should follow this general structure (adapt as needed for type):

```markdown
## Summary
One paragraph. The most important thing to know about this topic.

## Key Points
- Bullet list of the 5–10 most important facts or ideas.

## Detail
Subsections as needed. Go deep here.

## Connections
Links to related pages with one-line notes on the relationship.

## Open Questions
Things we don't know yet, contradictions, active debates.

## Sources
List of source slugs that informed this page.
```

**Cross-links:** Always use `[[Page Name]]` Obsidian-style wikilinks. Never bare URLs in wiki pages — use source slugs instead.

---

## Operations

### 1. Ingest

**Trigger:** Human drops a file in `raw/` (or pastes content) and says "ingest" or "process this."

**Steps (always in this order):**

1. **Read** the source fully.
2. **Discuss** with the human: What are the 3–5 most important takeaways? Any surprises? Anything that contradicts what's already in the wiki?
3. **Write summary page** in `wiki/papers/` or the appropriate subfolder. Use the source slug as filename (e.g., `attention-is-all-you-need-2017.md`).
4. **Update or create** entity/concept pages touched by the source. A single source may touch 5–15 pages. Be thorough.
   - If a page doesn't exist: create a stub, or a full page if the source supports it.
   - If a page exists: add new information, note contradictions, update status.
5. **Update `wiki/overview.md`** if the source shifts the big picture.
6. **Update `wiki/index.md`** — add the new page(s), update counts.
7. **Append to `wiki/log.md`** — one entry per ingest.

**Source slugs:** `author-keyword-year` for papers, `domain-title-year` for articles. All lowercase, hyphens only. Examples:
- `vaswani-attention-2017`
- `openai-gpt4-techreport-2023`
- `karpathy-makemore-2022`

### 2. Query

**Trigger:** Human asks a question.

**Steps:**

1. Read `wiki/index.md` to find relevant pages.
2. Read those pages.
3. Synthesize an answer with `[[citations]]` to wiki pages.
4. **If the answer is substantial** (a comparison, deep analysis, new synthesis): save it as a new page in `wiki/outputs/` and add to index.
5. **If the answer reveals a gap**: note it in the response and flag it in the relevant page's Open Questions section.

### 3. Lint

**Trigger:** Human says "lint" or "health check the wiki."

**Check for:**
- Pages with `status: stub` that could be expanded from existing sources
- Claims in one page that contradict another page
- Pages with no inbound `[[links]]` (orphans)
- Concepts mentioned in multiple pages but lacking their own page
- Missing cross-references between related pages
- Stale `updated` dates on frequently-referenced pages
- Gaps in coverage: important topics in the field with no wiki page

**Output:** A triage list — what's most important to fix or add next.

### 4. Explore

**Trigger:** Human asks "what should I learn next?" or "what's missing?"

The LLM reads the index, considers the current depth of coverage, and suggests:
- The next 3 sources worth ingesting (with why)
- The next 3 concepts worth going deeper on
- Any emerging threads that multiple sources are circling

---

## Index Format (`wiki/index.md`)

The index is a flat catalog organized by type. Format:

```markdown
# Wiki Index

_Last updated: YYYY-MM-DD | Pages: N | Sources ingested: N_

## Concepts
- [[Page Name]] — one-line summary

## Models
- [[Page Name]] — one-line summary

## Papers
- [[Paper Slug]] — Author et al. (Year). One-line summary.

## People
...

## Organizations
...

## Techniques
...

## Benchmarks
...

## History
...

## Outputs
- [[Output Name]] — query or analysis that generated this page
```

---

## Log Format (`wiki/log.md`)

Append-only. Newest entries at top. Each entry:

```markdown
## [YYYY-MM-DD] TYPE | Title

**Type:** ingest | query | lint | explore
**Source:** source-slug (for ingests)
**Pages touched:** [[Page1]], [[Page2]], ...
**Notes:** Brief note on what was added, changed, or discovered.
```

---

## Conventions

- **Wikilinks:** Always `[[Exact Page Title]]`. If the page doesn't exist yet, create a stub.
- **No bare facts without sources:** Every claim in a wiki page should trace to a `sources:` entry in frontmatter.
- **Contradictions are explicit:** When a new source contradicts an existing claim, don't silently overwrite. Add a note: `> **Contradiction (source-slug):** ...` and update Open Questions.
- **Dates:** Always ISO format: `YYYY-MM-DD`.
- **Tone:** Encyclopedic, precise, no hedging filler. Write as if for a knowledgeable peer, not a beginner.
- **No duplication:** Before creating a new page, search the index. If a page covers the topic, update it.
- **Page naming:** Title case for display names. Filenames are lowercase-hyphenated versions.

---

## Scope Notes

This wiki covers AI/ML broadly. Priority areas for depth:
1. Foundation models and scaling
2. Training dynamics and optimization
3. Alignment and safety
4. Inference and deployment
5. Multimodal systems
6. RL and agent systems
7. Interpretability and mechanistic analysis
8. The history of the field (key papers, people, moments)

Adjacent areas (cognitive science, statistics, systems engineering) are welcome when directly relevant.

---

## Session Start Checklist

At the start of every new session:
1. Read this file (CLAUDE.md).
2. Read `wiki/index.md` to orient to current wiki state.
3. Read the last 5 entries of `wiki/log.md` to know what's been done recently and the last ingest date.
4. **Sweep ongoing sources** for posts newer than the last log date. Fetch each and check publication dates:
   - Ahead of AI (Sebastian Raschka): https://magazine.sebastianraschka.com
   - Interconnects (Nathan Lambert): https://nathanlambert.substack.com
   - Deep Learning Focus (Cameron Wolfe): https://cameronrwolfe.substack.com
   - The Batch (DeepLearning.AI): https://deeplearning.ai/the-batch
   If new posts exist, list them and offer to ingest before proceeding.
5. Ask the human: "What would you like to do — ingest, query, lint, or explore?"

This file is the contract. Every interaction follows it.
