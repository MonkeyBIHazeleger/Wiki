# Tasks

---

## Done

### ✅ Add Academic Paper Writing Skill
Created `skills/academic-paper/` with SKILL.md and 6 agents (intake, structure, draft, citation, review, revision). Routing added to claude.md.

---

## Backlog

### Migrate Workflows into Skills Folder
Following the skill-based folder recommendation, the remaining workflows in claude.md should be extracted into their own skill folders:

- `skills/ingest/SKILL.md` — move ingest workflow from claude.md
- `skills/research/SKILL.md` + agents (wiki-reader, synthesis, source-verification, devils-advocate) — replaces current question-answering section with multi-mode research
- `skills/lint/SKILL.md` — move lint/audit workflow from claude.md

After each migration, remove the corresponding section from claude.md so it stays a thin dispatcher.

**Priority**: medium
**Effort**: low per skill (~15 min each)
**Dependencies**: none — can be done one at a time

### Create CLI Tools

At some point you may want to build small tools that help the LLM operate on the wiki more efficiently. A search engine over the wiki pages is the most obvious one — at small scale the index file is enough, but as the wiki grows you want proper search.

**qmd** is a good option: it's a local search engine for markdown files with hybrid BM25/vector search and LLM re-ranking, all on-device. It has both a CLI (so the LLM can shell out to it) and an MCP server (so the LLM can use it as a native tool).

You could also build something simpler yourself — the LLM can help you vibe-code a naive search script as the need arises.

**Priority**: low — not needed until the wiki grows significantly beyond current size
**Effort**: medium
**Dependencies**: none
