# tools_wiki — Development Tools & AI Services Reference

A curated wiki of 25 pages covering AI research services, agent orchestration, development tools, version control, knowledge management, and game development infrastructure. Built through the ingest workflow; updated 2026-05-19.

## Overview

**Scope**: AI research APIs (Claude, Perplexity, Tavily), agent orchestration (Ruflo, swarms, federation), vector memory systems, MCP integration, GitHub automation, development tools (Python, Godot), compliance modes, infrastructure setup, and agent concepts.

**Page count**: 25 pages organized into 7 categories.

**Structure**:
- `index.md` — Quick reference table and detailed tool categorization
- `log.md` — Append-only record of ingests and updates (see below)
- `*.md` — Individual tool/service pages (lowercase with hyphens)

**Format**: Every page follows `../templates/page-format.md` — summary, sources, last-updated date, body, related pages.

---

## Categories & Page Count

| Category | Pages | Scope |
|---|---|---|
| AI Research Services | 3 | Claude, Perplexity, Tavily APIs and integrations |
| AI Orchestration & Agent Systems | 6 | Ruflo platform, swarms, federation, MCP, GOAP |
| Vector Memory & Embeddings | 3 | Vector memory, ruvector, HNSW indexing |
| Development & Automation | 4 | Python, Godot, ORM frameworks, automation patterns |
| Infrastructure & Deployment | 4 | Ruflo infrastructure, free stack, minimal setup, integration |
| Compliance & Security | 2 | Compliance modes, security patterns |
| Supporting Tools & Concepts | 3 | GitHub automation, Ollama, agent patterns |
| **Total** | **25** | — |

---

## Recent Ingests

### 2026-05-19 — LinkedIn Banner Update
**Source**: LinkedIn content export  
**Pages updated**: 1 (banner asset cache)

### 2026-05-18 — Integration & Setup Guides
**Source**: Ruflo documentation  
**Pages created** (2 total):
- `ruflo-integration.md` — Ruflo + custom tools + external APIs
- `ollama-integration.md` — Local LLM setup with Ruflo

### 2026-05-17 — Minimal Stack Reference
**Source**: Ruflo free-stack documentation  
**Pages created**: 1
- `ruflo-free-stack.md` — Minimal Ruflo deployment without cloud dependencies

### 2026-05-08 — Ruflo v3.7.0 Updates
**Source**: Ruflo release notes  
**Pages created** (3 total):
- `ruflo-infrastructure.md` — Cloud/on-prem deployment architecture
- Feature updates and capability matrix

### 2026-05-07 — Ruflo Platform Core (8 pages)
**Source**: Ruflo official documentation  
**Pages created**:
- `tool-ruflo.md` — Ruflo overview and core concepts
- `agent-swarms.md` — Swarm coordination patterns
- `agent-federation.md` — Cross-agent federation and mesh networks
- `vector-memory.md` — Vector storage and similarity search
- `mcp-protocol.md` — Model Context Protocol integration
- `ruflo-setup-minimal.md` — Minimal setup guide
- `compliance-modes.md` — Compliance and security configurations
- `ruvector.md` — RuVector embeddings and HNSW indexing

### Earlier Ingests (2026-05-05 to 2026-05-06)
Sources ingested:
- Claude API documentation
- Perplexity and Tavily service guides
- GitHub automation patterns
- Python development frameworks
- Godot engine reference

---

## Key Rules

- **Every factual claim has a source**: Page link or external reference
- **No fabricated citations**: Use `[needs verification]` for gaps
- **Page naming**: Lowercase with hyphens
- **Page format**: Follow `../templates/page-format.md`
- **Never modify `../raw/`**: Immutable sources only

---

## How to Add Pages

1. Add source to `../raw/` (documentation, API reference, tutorial)
2. Say **"ingest [filename]"** — workflow auto-creates pages
3. Cross-link with `[[wiki-links]]`
4. Update `index.md` and `log.md`

---

## Navigation

- **Start here**: `index.md` (quick reference table + detailed tool categories)
- **Track changes**: `log.md` (operation history with dates and sources)
- **Browse by category**: Use index to find tools by domain
- **Search across pages**: Use `[[wiki-links]]` and related pages

---

**Last Updated:** 2026-05-19 (LinkedIn banner + Ollama integration)  
**Total pages:** 25  
**Active since:** 2026-05-05  
**Largest ingest**: 2026-05-07 (8 pages on Ruflo platform core)  
**Maintained by:** Claude Code ingest workflow
