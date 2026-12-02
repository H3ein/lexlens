# LexLens

**Transparent, citation-grounded comparative lens on AI regulation.**

LexLens is an open-source project that lets anyone ask clear questions about how different countries and regions regulate artificial intelligence — and get answers grounded only in primary legal sources, with precise citations.

> **This is information, not legal advice.**

## Why LexLens exists

General-purpose AI models often give plausible but weakly sourced or outdated answers about regulation. Existing trackers are useful catalogues, but most do not offer high-quality, citation-strict question answering over the actual legal text.

LexLens prioritises:

- **Primary sources only** in the core index
- **Exact citations** (jurisdiction + instrument + article/section + official link)
- **Transparency** of both the data and the retrieval process
- **Maintainability** so the corpus stays current without heroic effort

## Core Principles

1. Ground every answer in retrieved primary text.
2. Prefer under-claiming over over-claiming.
3. Show the source chunks and official links.
4. Keep the corpus versioned and auditable.
5. Design for continuous, low-friction updates.

## Current Status

**Early foundation stage** (December 2026).

- Repository structure and principles established
- Data schema and ingestion pipeline under active development
- Initial jurisdictions planned: EU, China, Singapore, United States, and one more

## Project Structure (planned)

```
lexlens/
├── corpus/                 # Versioned legal text chunks + metadata
├── ingest/                 # Scripts to fetch, clean, and chunk primary sources
├── src/                    # Core RAG and comparison logic
├── ui/                     # Interface (web or local)
├── docs/                   # Design decisions, data standards, changelogs
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Contributing

We welcome contributions, especially:

- High-quality primary source additions (with official links and clean metadata)
- Improvements to chunking, retrieval, or citation fidelity
- Better comparison interfaces
- Monitoring / update automation

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Legal data contributions have strict quality requirements.

## License

MIT License — see [LICENSE](LICENSE).

---

Built in the open. Inspect everything.
