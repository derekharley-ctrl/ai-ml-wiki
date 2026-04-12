# Model Family Deltas

Checked on 2026-04-12 against the current contents of `wiki/models`.

Compared pages:
- `wiki/models/gpt-family.md`
- `wiki/models/openai-o-series.md`
- `wiki/models/claude-family.md`
- `wiki/models/gemini-family.md`
- `wiki/models/llama-family.md`
- `wiki/models/deepseek-v3.md`
- `wiki/models/gpt-oss-120b.md`
- `wiki/models/gpt-oss-20b.md`
- `wiki/models/mixtral-8x7b.md`

## High-Priority Deltas for Existing Family Pages

### OpenAI GPT Family

Wiki currently stops at `GPT-4.1` (April 2025).

Confirmed delta:
- `GPT-5` launched on **August 7, 2025** as a unified system with a router that switches between fast and deeper reasoning paths.
- `GPT-5 pro` launched alongside it as the longer-thinking top tier.
- `GPT-5.4` launched on **March 5, 2026** and is now the current OpenAI frontier model for professional work.
- OpenAI's current docs list a **1,050,000-token context window** for `GPT-5.4`, with `GPT-5.4 mini` and `GPT-5.4 nano` as the efficiency tiers.

Why this matters:
- `wiki/models/gpt-family.md` still frames `GPT-4.1` as the latest family state.
- The family now has a new top-level generation and a new naming baseline (`GPT-5.x` rather than `GPT-4.x`).

Sources:
- OpenAI: Introducing GPT-5 — https://openai.com/index/introducing-gpt-5/
- OpenAI: Introducing GPT-5.4 — https://openai.com/index/introducing-gpt-5-4/
- OpenAI: GPT-5.4 model docs — https://developers.openai.com/api/docs/models/gpt-5.4

### OpenAI o-Series

Wiki currently stops at `o4-mini` (April 2025).

Confirmed delta:
- `o3-pro` launched on **June 10, 2025**.
- OpenAI describes it as a version of `o3` that is designed to think longer and deliver more reliable answers.
- OpenAI explicitly notes tool access inside the product experience for `o3-pro`: web search, file analysis, vision reasoning, Python, and memory-backed personalization.

Why this matters:
- The current page covers `o1`, `o3`, `o3-mini`, and `o4-mini`, but misses the reliability-tier follow-up to `o3`.
- GPT-5 also partially collapses the old chat/reasoning split, so the `o-series` page now needs a stronger "parallel but converging" framing.

Sources:
- OpenAI model release notes — https://help.openai.com/en/articles/9624314-model-release-notes/

### Claude Family

The current wiki page already includes `Claude Mythos Preview`, but its numbered-family snapshot is behind Anthropic's current model lineup.

Confirmed delta:
- Anthropic's current model docs now present **Claude Opus 4.6**, **Claude Sonnet 4.6**, and **Claude Haiku 4.5** as the active family state.
- Anthropic positions `Claude Opus 4.6` as the best choice for the most complex tasks.
- `Claude Opus 4.6` and `Claude Sonnet 4.6` support **200K context by default** and **1M context in beta**.
- The current docs show newer model IDs and cutoffs than the 2025-era Claude 4 snapshot implied by the wiki page.

Why this matters:
- The wiki page correctly sees the Mythos branch, but the main Claude product-family timeline needs to move from generic `Claude 4` language to the current `4.5` / `4.6` state.

Sources:
- Anthropic: models overview — https://platform.claude.com/docs/en/about-claude/models/overview
- Anthropic: Project Glasswing / Claude Mythos Preview — https://www.anthropic.com/glasswing

### Gemini Family

Wiki currently stops at `Gemini 2.5`.

Confirmed delta:
- Google introduced `Gemini 3` on **November 18, 2025**.
- Google's current Gemini page now highlights **Gemini 3.1 Pro**, **Gemini 3 Flash**, **Gemini 3.1 Flash-Lite**, and **Gemini 3.1 Deep Think**.
- Google frames Gemini 3 as combining Gemini 1's multimodality and long context with Gemini 2's thinking, reasoning, and tool use.
- `Gemini 3.1 Deep Think` is now the explicit specialized reasoning mode for the family.

Why this matters:
- `wiki/models/gemini-family.md` is currently missing an entire generation.
- The family also now has a clearer split between generalist, flash, lite, and specialized deep-reasoning tiers than the 2.5 page reflects.

Sources:
- Google: Introducing Gemini 3 — https://blog.google/products-and-platforms/products/gemini/gemini-3-collection/
- Google DeepMind: Gemini models page — https://deepmind.google/models/gemini/

### Llama Family

Wiki currently stops at `Llama 3.1`.

Confirmed delta:
- `Llama 4` released on **April 5, 2025**.
- The official Meta model card describes `Llama 4` as **natively multimodal** and the first Llama generation built on **Mixture of Experts**.
- `Llama 4 Scout` is listed as **17B activated / 109B total**, with **10M context**.
- `Llama 4 Maverick` is listed as **17B activated / 400B total**, with **1M context**.

Why this matters:
- The wiki page still describes Meta's family as dense and MoE-free; that stopped being true with Llama 4.
- The family moved from open dense text-first models to open-weight multimodal MoE models.

Sources:
- Meta Llama 4 Scout model card — https://huggingface.co/meta-llama/Llama-4-Scout-17B-16E

### DeepSeek

`wiki/models/deepseek-v3.md` is still a draft centered on the original `V3`.

Confirmed delta:
- `DeepSeek-V3.1` released on **August 21, 2025** as a hybrid inference model with think / non-think modes in one family.
- `DeepSeek-V3.1` maps `deepseek-chat` to non-thinking mode and `deepseek-reasoner` to thinking mode, both with **128K context**.
- `DeepSeek-V3.2` released on **December 1, 2025** as the official successor, with `DeepSeek-V3.2-Speciale` as a stronger reasoning branch.
- DeepSeek says `V3.2` is its first model with **thinking integrated directly into tool use**.

Why this matters:
- The current draft captures the original architectural story, but not the reasoning/agent turn the family took later in 2025.
- There is now enough material for a true `DeepSeek family` page rather than only a `DeepSeek-V3` page.

Sources:
- DeepSeek: V3.1 release — https://api-docs.deepseek.com/news/news250821
- DeepSeek: V3.2 release — https://api-docs.deepseek.com/news/news251201

## Major Missing Families Worth New Wiki Pages

### Qwen Family

No family page exists in `wiki/models`.

Confirmed delta:
- `Qwen3` released on **April 29, 2025**.
- Qwen3 ships both **dense** and **MoE** models.
- Qwen3 introduced seamless switching between **thinking** and **non-thinking** modes.
- `Qwen3-2507` later split into dedicated `Instruct` and `Thinking` branches, with **235B-A22B**, **30B-A3B**, and **4B** sizes and **256K long-context**, extendable to **1M**.

Source:
- Qwen3 repository — https://github.com/QwenLM/Qwen3

### Gemma Family

No family page exists in `wiki/models`.

Confirmed delta:
- `Gemma 3n` launched on **June 26, 2025** as Google's mobile-first open model family.
- It uses **E2B** and **E4B** effective-size variants built around **MatFormer**.
- Google says the models can run with as little as **2GB / 3GB** memory, support **140 languages** for text, and give multimodal understanding in **35 languages**.

Source:
- Introducing Gemma 3n — https://developers.googleblog.com/en/introducing-gemma-3n-developer-guide/

### Mistral Family

Only `Mixtral 8x7B` exists today, which is too narrow to represent the current Mistral lineup.

Confirmed delta from current docs:
- `Mistral Large 3` is now listed as an **open-weight**, general-purpose multimodal model.
- `Mistral Medium 3.1` is the current premier frontier-class multimodal model.
- `Mistral Small 4` is positioned as an open hybrid model that unifies instruct, reasoning, and coding.
- `Magistral Medium 1.2` and `Magistral Small 1.2` now represent the reasoning branch of the Mistral family.

Source:
- Mistral models overview — https://docs.mistral.ai/getting-started/models

### Grok Family

No family page exists in `wiki/models`.

Confirmed delta:
- xAI's current docs present `Grok 4.20` as the newest flagship model.
- xAI lists a **2,000,000-token context window** for `Grok 4.20`.
- xAI states that `Grok 4` is a **reasoning model** with no non-reasoning mode.

Source:
- xAI models and pricing — https://docs.x.ai/developers/models?cluster=us-west-1

## Lower-Priority Notes

- `wiki/models/gpt-oss-120b.md` and `wiki/models/gpt-oss-20b.md` already look materially current against the high-signal public sources reviewed here.
- `wiki/models/mixtral-8x7b.md` is still useful, but it now under-represents the wider Mistral family landscape.

## Suggested Ingest Order

1. `GPT Family (OpenAI)` — new top-level generation and current frontier status changed.
2. `Gemini Family` — missing an entire generation.
3. `Llama Family` — architectural story changed from dense to MoE + native multimodality.
4. `Claude Family` — current active lineup has advanced to 4.5 / 4.6.
5. `DeepSeek family` — V3-only framing is now too narrow.
6. New family pages: `Qwen`, `Gemma`, `Mistral`, `Grok`.
