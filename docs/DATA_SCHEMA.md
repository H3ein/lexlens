# Data Schema (v0.1)

Every chunk in the LexLens corpus carries the following metadata:

```json
{
  "id": "unique-chunk-id",
  "jurisdiction": "EU | CN | SG | US | ...",
  "instrument": "Full official name of the law/regulation",
  "instrument_short": "Short name (e.g. AI Act)",
  "version_date": "YYYY-MM-DD",
  "status": "in_force | adopted | proposed | repealed",
  "language": "en | zh | ...",
  "original_language": "en | zh | ...",
  "article": "Article 5 or Section 3.2 etc.",
  "title": "Title of the article/section if available",
  "text": "The actual text of the chunk",
  "text_original": "Original language text if different",
  "source_url": "Official URL",
  "source_type": "official_gazette | official_consolidated | official_translation",
  "corpus_version": "2026-12-03",
  "notes": "Optional free-text notes about the chunk"
}
```

### Chunking Rules

- Prefer natural legal units (articles, sections, annex entries).
- Avoid extremely long or extremely short chunks when possible.
- Keep related definitions together when they form a coherent unit.
- Always preserve enough context so the chunk is understandable on its own.

This schema will evolve. Breaking changes will be versioned.
