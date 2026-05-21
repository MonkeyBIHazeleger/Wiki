# raw — Immutable Source Documents

Directory for storing original source documents (PDFs, markdown files, web content exports). Files in this directory are never modified — they are the immutable foundation for wiki ingests.

## Overview

**Purpose**: Store source materials that feed the ingest workflow. When you drop a document here and say "ingest [filename]", Claude reads the source and creates or updates wiki pages from it.

**Key rule**: Files in `raw/` are **always immutable**. They are never edited, deleted, or overwritten by the ingest workflow. Once ingested, the source remains unchanged as a historical record.

## How It Works

### Source Lifecycle

1. **Add source** — Drop a PDF, markdown, or web export into `raw/`
2. **Trigger ingest** — Say "ingest [filename]"
3. **Claude ingests** — Reads source, creates concept pages, cross-links, updates index + log
4. **Source remains** — Original file stays unchanged in `raw/`

### Supported Formats

- **PDF** (.pdf) — Academic papers, reports, books
- **Markdown** (.md) — Articles, documentation, blog posts
- **Web exports** (.md, .html) — Saved web content, converted to markdown
- **Plain text** (.txt) — Notes, transcripts, raw content

---

## File Organization

Organize sources by topic or source type:

```
raw/
├── README.md                 ← this file
├── [source-name].pdf         ← academic papers, reports
├── [source-name].md          ← markdown articles, content
├── [transcript].md           ← video transcripts, interview notes
└── ...
```

Example sources (from prior ingests):
- `kenny-liao-context-engineering.md` (video transcript → 11 wiki pages)
- `awesome-learn-gamedev.md` (GitHub repo → 8 wiki pages)
- Financial frameworks PDFs (ingested → fin_wiki pages)

---

## Ingest Workflow

When you ingest a source:

1. **Research phase** — Claude reads the full source
2. **Determine wiki** — Financial? Code? Other?
3. **Create pages** — One page per major concept/entity
4. **Cross-link** — Add `[[wiki-links]]` between related pages
5. **Update index** — Add new pages to `{wiki}/index.md` with descriptions
6. **Update log** — Append entry to `{wiki}/log.md` with date, source, and changes

---

## Key Rules

- **NEVER modify files in this directory** — They are immutable
- **NEVER delete sources** — Even after ingesting, keep the original as a historical record
- **NEVER add derived content to `raw/`** — This directory is sources only, not output
- **Always keep source filenames** — Use clear, descriptive names (`author-topic.pdf`)

---

## How to Trigger an Ingest

Say to Claude:

> ingest [filename]

Example:
> ingest kenny-liao-context-engineering.md

Claude will:
1. Read the source
2. Create wiki pages automatically
3. Update index.md and log.md
4. Report what was created

---

## Navigation

- **Check what's ingested**: See `{wiki}/log.md` for ingest history with dates and source names
- **Find a concept page**: Look in `{wiki}/index.md` (find the original source name in the log)
- **See all sources**: This directory (`raw/`) lists all source materials

---

**Last Updated:** 2026-05-20  
**Purpose:** Store immutable source documents for wiki ingests  
**Key rule:** Never modify or delete files in this directory
