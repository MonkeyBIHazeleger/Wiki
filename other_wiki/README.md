# other_wiki — General Knowledge Base

A curated wiki for productivity, learning, health, philosophy, and everything else not covered by fin_wiki or code_wiki. Built through the ingest workflow.

## Overview

**Scope**: Productivity systems, learning methods, health and wellness, philosophy, personal development, creative thinking, communication, lifestyle, and any topics outside finance or code.

**Page count**: Varies by ingest (see log.md for current count).

**Structure**:
- `index.md` — Table of contents with descriptions
- `log.md` — Append-only record of ingests and updates
- `*.md` — Individual concept pages (lowercase with hyphens)

**Format**: Every page follows `../templates/page-format.md` — summary, sources, last-updated date, body, related pages.

---

## Categorization

Use `other_wiki/` for:
- Productivity and time management
- Learning techniques and study methods
- Health, fitness, and wellness
- Philosophy and critical thinking
- Personal development and mindset
- Communication and influence
- Creativity and innovation
- Lifestyle, habits, and routines
- Any other topics not in fin_wiki or code_wiki

---

## Key Rules

- **Every factual claim has a source**: Page link or external reference
- **No fabricated citations**: Use `[needs verification]` for gaps
- **Page naming**: Lowercase with hyphens (`example-topic.md`)
- **Page format**: Follow `../templates/page-format.md`
- **Never modify `../raw/`**: Immutable source files only

---

## How to Add Pages

1. Add source to `../raw/` (PDF, markdown, web content)
2. Say **"ingest [filename]"** — workflow auto-creates pages
3. Cross-link with `[[wiki-links]]`
4. Update `index.md` with one-line description
5. Append entry to `log.md`

---

## Navigation

- **Start here**: `index.md` (table of contents)
- **Track changes**: `log.md` (operation history)
- **Browse categories**: Use index to explore by topic
- **Search pages**: Use `[[wiki-links]]` and related pages sections

---

**Last Updated:** See `log.md` for most recent ingest date  
**Maintained by:** Claude Code ingest workflow  
**Scope**: Everything outside finance and code
