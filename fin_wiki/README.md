# fin_wiki — Finance Knowledge Base

A curated wiki of 47 pages covering finance, valuation, markets, economics, tax, and investing. Built and maintained through the ingest workflow; updated 2026-05-20.

## Overview

**Scope**: Finance, valuation, M&A, working capital, financial diagnosis, decision support, data sources, economic frameworks.

**Page count**: 47 pages organized into 9 categories (see breakdown below).

**Structure**:
- `index.md` — Table of contents with one-line descriptions
- `log.md` — Append-only record of all ingests and updates
- `*.md` — Individual concept pages (lowercase with hyphens)

**Format**: Every page follows `../templates/page-format.md` — summary, sources, last-updated date, body, related pages.

---

## Categories & Page Count

| Category | Pages | Examples |
|---|---|---|
| Source documents | 3 | Ingested source materials |
| Core VBC concepts | 5 | Value-based concepts and frameworks |
| Methods and frameworks | 5 | Analytical methods, models |
| Working capital | 2 | Cash flow, inventory, receivables |
| Infrastructure and context | 2 | Market structure, macro context |
| Strategic analysis | 4 | Competitive strategy, positioning |
| Financial diagnosis | 3 | Ratio analysis, health checks |
| Decision support | 3 | Valuation, pricing, M&A decisions |
| M&A and valuation | 8 | Acquisition, integration, valuation methods |
| Finance data sources | 11 | Databases, APIs, public sources |
| **Total** | **46** | — |

---

## Key Rules

- **Every factual claim has a source**: Page link (`[[page-name]]`) or external reference (`source: filename.pdf`)
- **No fabricated citations**: Flag missing sources with `[needs verification]`, never invent references
- **Page naming**: Lowercase with hyphens (`economic-value-added.md`)
- **Page format**: Follow `../templates/page-format.md`
- **Never modify `../raw/`**: Source files are immutable

---

## How to Add Pages

1. Add source to `../raw/` (PDF, markdown, or web content)
2. Say **"ingest [filename]"** — workflow auto-creates pages, updates index + log
3. Cross-link with `[[wiki-links]]`
4. Update `index.md` with one-line description
5. Append entry to `log.md`

---

## Navigation

- **Start here**: `index.md` (table of contents)
- **Track changes**: `log.md` (append-only operation history)
- **Search pages**: Use `[[wiki-links]]` and related pages sections to navigate
- **Get oriented**: Read a few pages in your interest area to understand the knowledge base structure

---

**Last Updated:** 2026-05-20  
**Total pages:** 47  
**Wiki type:** Finance, valuation, markets, economics, investing  
**Maintained by:** Claude Code ingest workflow
