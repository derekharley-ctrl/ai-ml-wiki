---
title: "Google DeepMind"
type: organization
tags: [lab, google, research, frontier-model, alignment, interpretability]
created: 2026-04-12
updated: 2026-04-12
sources: [hoffmann-chinchilla-2022, vaswani-attention-2017, google-gemini1-techreport-2023, google-gemini15-techreport-2024, google-gemini25-techreport-2025]
related: [[Google Brain]], [[Gemini Family (Google DeepMind)]], [[Gemma Family]], [[Scaling Laws]], [[Neel Nanda]], [[Transformer Architecture]]
status: draft
---

## Summary

Google DeepMind is the AI research division of Alphabet formed in April 2023 by merging Google Brain and DeepMind. It is responsible for the Gemini and Gemma model families, and combines two of the most historically productive AI research groups: DeepMind (founded London 2010, acquired by Google 2014) contributed AlphaGo, AlphaFold, and the Chinchilla scaling laws; Google Brain (founded 2011) contributed the Transformer, Word2Vec, and TensorFlow.

## Key Points

- Formed April 2023 by merging [[Google Brain]] (Mountain View) and DeepMind (London) under Demis Hassabis as CEO.
- Responsible for the [[Gemini Family (Google DeepMind)]] and [[Gemma Family]] model lines.
- The Chinchilla paper ([[hoffmann-chinchilla-2022]]) came from DeepMind before the merger; it revised the field's understanding of compute-optimal training.
- The Transformer ([[vaswani-attention-2017]]) came from Google Brain before the merger; it is the foundational architecture of the current era.
- AlphaGo (2016) and AlphaFold (2020/2021) — landmark DeepMind contributions — demonstrate non-LLM applications of deep RL and protein structure prediction.
- [[Neel Nanda]] leads Google DeepMind's mechanistic interpretability team, making it one of the two primary sites of that research (alongside Anthropic).

## Lineage

### DeepMind (2010–2023)
Founded in London by Demis Hassabis, Shane Legg, and Mustafa Suleyman. Acquired by Google in 2014 for ~$500M. Known for:
- **AlphaGo** (2016) — defeated world Go champion Lee Sedol; used deep RL + MCTS.
- **AlphaFold** (2020) and **AlphaFold 2** (2021) — solved the protein structure prediction problem; considered one of the most impactful scientific results in recent decades.
- **Chinchilla** ([[hoffmann-chinchilla-2022]], 2022) — revised compute-optimal scaling laws; 70B model outperformed 280B Gopher.
- **Gopher** (2021), **Flamingo** (2022), multimodal and RL research.

### Google Brain (2011–2023)
Founded at Google by Andrew Ng, Jeff Dean, and Greg Corrado. Known for:
- **Transformer** ([[vaswani-attention-2017]], 2017) — the universal architecture.
- **Word2Vec** (Mikolov et al., 2013) — dense word embeddings; established distributed representations.
- **TensorFlow** (2015) — dominant ML framework until PyTorch.
- **BERT** (Devlin et al., 2018) — bidirectional pre-training; established transfer learning in NLP.

### Google DeepMind (2023–present)
- **Gemini 1.0** (2023) — multimodal frontier model; benchmark controversy (CoT@32 vs. 5-shot comparisons to GPT-4).
- **Gemini 1.5 Pro** (2024) — confirmed sparse MoE; 1M token context with 100% recall to 530K tokens.
- **Gemini 2.5** (2025) — integrated thinking mode; GPQA Diamond 84.0%, AIME 2025 86.7%.
- **Gemini 3 / 3.1** (2026) — current flagship; adds Deep Think reasoning tier.
- **Gemma** family — open mobile-first models; Gemma 3n targets multilingual multimodal deployment on-device.

## Key People

- **Demis Hassabis** — CEO of Google DeepMind; co-founded DeepMind; 2024 Nobel Prize in Chemistry (AlphaFold).
- **[[Neel Nanda]]** — leads mechanistic interpretability; creator of TransformerLens; joined from Anthropic 2023.
- **Jeff Dean** — former Google Brain lead; now Chief Scientist at Google.

## Connections

- [[Gemini Family (Google DeepMind)]] — current flagship LLM family.
- [[Gemma Family]] — open-weight derivative family.
- [[Google Brain]] — predecessor organization; historical page.
- [[Scaling Laws]] — Chinchilla (DeepMind, 2022) is the most important revision to the scaling law literature.
- [[Neel Nanda]] — leads mechanistic interpretability research at GDM.
- [[Transformer Architecture]] — originated at Google Brain (2017).

## Open Questions

- How does the organizational merger affect research culture? (The two labs had different styles: DeepMind was RL-focused; Brain was infrastructure and NLP-focused.)
- Will Google DeepMind close the gap with OpenAI and Anthropic on alignment research?

## Sources

- `hoffmann-chinchilla-2022` — DeepMind's compute-optimal scaling law paper.
- `vaswani-attention-2017` — Google Brain's Transformer paper.
- `google-gemini1-techreport-2023`, `google-gemini15-techreport-2024`, `google-gemini25-techreport-2025` — Gemini family tech reports.
