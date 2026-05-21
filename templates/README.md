# templates — Wiki Page Format Standards

Standard templates and format specifications for all wiki pages. Every new page must follow the format defined in this directory.

## Overview

This directory defines how wiki pages are structured and formatted. Consistency across all wikis (fin_wiki, code_wiki, other_wiki) makes pages predictable and easy to navigate.

## Template Files

### `page-format.md`

**Purpose**: Template for all individual wiki pages.

**Sections** (in order):
1. **Title** — Page name as H1 heading
2. **Summary** — 2–3 sentence overview (the "if you read nothing else" summary)
3. **Sources** — Where this page's content came from (page links, PDFs, URLs, external references)
4. **Last Updated** — Date in YYYY-MM-DD format
5. **Body** — Main content (definitions, frameworks, examples, explanations)
6. **Related Pages** — Cross-links using `[[wiki-link]]` format to related concepts

**Formatting rules**:
- Page names: lowercase with hyphens (`economic-value-added.md`)
- No fabricated citations — flag missing sources with `[needs verification]`
- Every factual claim references its source
- Cross-link liberally — help readers navigate between related concepts
- Use examples to illustrate abstract concepts
- Keep paragraphs short (max 10 sentences)
- Use plain language; explain jargon when first introduced

---

## Key Rules

- **Always use this template** for new pages — consistency is essential
- **Never modify the template format** without updating all three wikis
- **Check page-format.md** when creating new pages
- **Cross-link with `[[page-name]]`** — links are the skeleton of the wiki

---

## How to Use

When creating a new wiki page:
1. Open `page-format.md`
2. Copy the template structure
3. Fill in title, summary, sources, body, and related pages
4. Use lowercase-hyphenated filenames
5. Add cross-links using `[[wiki-link]]` format
6. Update the wiki's `index.md` with a one-line description
7. Append an entry to the wiki's `log.md`

---

## Files in This Directory

```
templates/
├── README.md                ← this file
└── page-format.md           ← standard page template
```

---

**Last Updated:** 2026-05-20  
**Purpose:** Maintain consistency across all wiki pages  
**Mandatory for:** fin_wiki, code_wiki, other_wiki
