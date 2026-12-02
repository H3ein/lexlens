# LexLens Design Principles

These principles guide every decision.

## 1. Primary Sources Only (Core Corpus)

The searchable index contains only primary legal instruments and official consolidations/translations. Secondary analysis, news, and law-firm summaries may be used for research but are never the source of truth for answers.

## 2. Citation First

Every generated answer must cite:
- Jurisdiction
- Instrument name
- Specific article / section / annex
- Official source link
- Corpus version used

If the system cannot support a claim with retrieved text, it must say so.

## 3. Transparency

- The full corpus is public and versioned.
- Ingestion scripts and prompts are public.
- Major design decisions are documented.
- Changes to legal text go through review.

## 4. Maintainability Over Completeness

It is better to cover fewer jurisdictions extremely well and keep them current than to claim broad coverage that becomes stale.

## 5. Information, Not Advice

LexLens is a research and comparison tool. It is not a substitute for professional legal advice. This is stated clearly in the interface and documentation.

## 6. Open by Default

Code, data schema, corpus versions, and process are open so that others can inspect, reuse, improve, or fork.
