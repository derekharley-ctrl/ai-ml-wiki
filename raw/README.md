# Raw Sources

Drop source files here. They are **immutable** — never edited after ingestion.

## Subdirectories

- `papers/` — academic papers (PDF converted to markdown, or direct markdown)
- `articles/` — web articles, blog posts (use Obsidian Web Clipper to convert)
- `books/` — book chapters, highlights, notes
- `talks/` — transcripts, talk notes, video summaries
- `assets/` — images referenced by sources (set as Obsidian attachment folder)

## Naming Convention

Use the source slug as filename: `author-keyword-year.md`

Examples:
- `vaswani-attention-2017.md`
- `openai-gpt4-techreport-2023.md`
- `karpathy-makemore-2022.md`

## Ingestion

After dropping a file here, tell the agent: **"ingest raw/papers/filename.md"**

The agent will read it, discuss takeaways with you, and update the wiki.
