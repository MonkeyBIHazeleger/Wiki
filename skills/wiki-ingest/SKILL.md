---
name: wiki-ingest
type: workflow
description: Ingest source files into wiki pages with auto-categorization
triggers:
  - keyword: "ingest"
  - keyword: "import"
agent: general-purpose
model: haiku
hooks:
  pre-task: get-context
  post-task: record-wiki-changes
related: [wiki-search, wiki-sync]
---

# Wiki Ingest Skill

Automatically ingests external files into the appropriate wiki (fin_wiki, code_wiki, tools_wiki, other_wiki) based on content type.

## Activation

Trigger automatically when you say:
- "ingest [filename]"
- "import [filename]"
- "add to wiki [filename]"

## What It Does

1. **Read source** — Load the file you want to ingest
2. **Categorize** — Determine which wiki it belongs in (financial, code, tools, other)
3. **Parse & split** — Extract sections and metadata
4. **Create pages** — Write formatted markdown pages to wiki
5. **Update index** — Add entries to wiki index.md
6. **Log changes** — Record in wiki log.md

## Configuration

Via `.claude/settings.json`:
```json
{
  "skills": {
    "wiki-ingest": {
      "auto_categorize": true,
      "max_pages_per_source": 30,
      "default_wiki": "other_wiki"
    }
  }
}
```

## See Also

- `obsidian/CLAUDE.md` — Wiki ingestion workflow
- `obsidian/index.md` — Master wiki index
