# code_wiki — Code & Architecture Knowledge Base

A curated wiki of 19 pages covering code, SQL, Python, data engineering, BI, tools, architecture, and game development. Built through the ingest workflow; updated 2026-05-20.

## Overview

**Scope**: Programming, code patterns, databases, data engineering, BI tools, system architecture, 2D game development, Godot engine, context engineering, AI-assisted development.

**Page count**: 19 pages organized into 10 categories.

**Structure**:
- `index.md` — Table of contents with descriptions
- `log.md` — Append-only record of ingests and updates (see below)
- `*.md` — Individual concept pages (lowercase with hyphens)

**Format**: Every page follows `../templates/page-format.md` — summary, sources, last-updated date, body, related pages.

---

## Categories & Page Count

| Category | Pages | Scope |
|---|---|---|
| Context engineering (overview & strategy) | 3 | Definition, bottlenecks, practical strategies |
| Context engineering (concepts) | 8 | Hooks, RAG, compression, attention, few-shot, prompt injection, tree-RAG, CRAFT |
| 2D game development (hub) | 1 | Overview, learning path, resources |
| Game engines | 1 | Comparison (Godot, Unity, Unreal) |
| Godot engine (deep dive) | 1 | Godot-specific patterns and architecture |
| Learning path | 1 | Structured progression from basics to advanced |
| Assets and tools | 1 | Free resources, asset packs, creation tools |
| Programming patterns | 1 | Design patterns, anti-patterns, best practices |
| AI-assisted game development | 1 | Using LLMs and Claude in game development |
| MCP & Godot integration | 1 | Model Context Protocol + Godot workflows |
| **Total** | **19** | — |

---

## Recent Ingests

### 2026-05-20 — Context Engineering for AI & Claude Code

**Source**: Kenny Liao, "Make Claude Code 100x BETTER (Context Engineering)" (video transcript)

**Pages created** (11 total):
- Overview: `context-engineering-overview.md` (definition, three bottlenecks, core insight)
- Strategy: `context-engineering-strategies.md` (hooks, progressive disclosure, sub-agents, memory)
- Architecture: `claude-code-context-mechanics.md` (Anthropic internals, Claude Trace, compaction)
- Prompting: `system-prompts-with-role-clarity.md` (role design, accuracy patterns)
- Framework: `craft-framework.md` (Context → Role → Action → Format → Tone)
- Retrieval: `rag-and-context-engines.md` (unified RAG systems combining knowledge + tools + history)
- Security: `prompt-injection.md` (attack vectors, defenses, real-world examples)
- Optimization: `adaptive-compression.md` (ATACompressor, LCIRC, selective summarization)
- Efficiency: `flash-attention.md` (solves O(n²) complexity, 10x memory reduction, 2.5–7.5x throughput)
- Learning: `few-shot-learning.md` (example-based pattern inference, effective patterns, when to use)
- Retrieval (advanced): `tree-rag-architecture.md` (two-phase search + assembly, advantages)

### 2026-04-27 — 2D Game Development

**Sources ingested**:
- github.com/notpresident35/awesome-learn-gamedev
- github.com/Kavex/GameDev-Resources
- github.com/gdquest-demos/godot-make-pro-2d-games
- github.com/MalharDevasthali/2D-Game-Development

**Pages created** (8 total):
- `2d-game-development.md` — hub and overview
- `game-engines.md` — engine comparison
- `game-dev-learning-path.md` — structured progression
- `game-assets-and-tools.md` — free resources
- `godot-engine.md` — Godot-specific deep dive
- `game-programming-patterns.md` — core patterns
- (Index and log also created)

---

## Key Rules

- **Every factual claim has a source**: Page link or external reference
- **No fabricated citations**: Use `[needs verification]` for gaps
- **Page naming**: Lowercase with hyphens
- **Page format**: Follow `../templates/page-format.md`
- **Never modify `../raw/`**: Immutable sources only

---

## How to Add Pages

1. Add source to `../raw/`
2. Say **"ingest [filename]"** — workflow auto-creates pages
3. Cross-link with `[[wiki-links]]`
4. Update `index.md` and `log.md`

---

## Navigation

- **Start here**: `index.md` (table of contents)
- **Track changes**: `log.md` (operation history with dates and sources)
- **Browse by category**: Use index to find pages by topic
- **Search across pages**: Use `[[wiki-links]]` and related pages

---

**Last Updated:** 2026-05-20 (context engineering pages)  
**Total pages:** 19  
**Largest ingest**: 2026-05-20 (11 pages on context engineering + AI-assisted development)  
**Maintained by:** Claude Code ingest workflow
