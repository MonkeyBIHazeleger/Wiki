# Skills — Structured Workflows

Specialized Claude workflow definitions that automate complex, multi-step tasks. Each skill combines a master workflow definition (SKILL.md) with sequenced specialist sub-agents.

## Skill System Overview

| Skill | Purpose | Agents | Status |
|---|---|---|---|
| `academic-paper/` | Write structured research papers, literature reviews, case studies using wiki knowledge | 6 agents | Active |
| `humanizer/` | Identify and remove AI writing patterns; add personality and voice | 1 (integrated) | Active |
| `game-dev/` | Design, build, and ship 2D games using phase-gate workflow | 7 agents | Active |
| `game-dev-A/`, `B/`, `C/` | Archived candidates (gate comparison, vertical slice, architecture-first) | — | Reference only |
| `backend-development/` | Multi-mode backend development (planned) | TBD | Backlog |
| `wiki-ingest/` | Automate document ingestion into wikis (planned) | TBD | Backlog |

---

## Active Skills

### `academic-paper/`

**Purpose**: Write full research papers, literature reviews, case studies, and policy briefs with structured outlines, citations, and internal review.

**Agents** (6 sequential):
- `intake-agent` — Collects topic, paper type, word count, audience, citation format; waits for user confirmation
- `structure-agent` — Builds detailed outline with section headings, word counts, source mapping; user approves before drafting
- `draft-agent` — Writes paper section by section, marks unverified claims; pauses after major sections (unless user says "all at once")
- `citation-agent` — Audits all citations, formats reference list, flags missing/unverifiable sources
- `review-agent` — Internal quality check: argument logic, evidence quality, devil's advocate
- `revision-agent` — Applies targeted revisions based on review findings or user feedback

**Modes**: `full` (complete paper) · `outline-only` · `abstract-only` · `lit-review` · `revision` · `citation-check`

**Paper types**: Research paper (IMRaD) · Literature review · Case study · Analytical essay · Policy brief · Theoretical paper

**Citation formats**: APA 7 · Chicago 17 · MLA 9 · IEEE · Vancouver

**Workflow**: Intake → Structure (approval) → Draft (section-by-section, pauses) → Citation Audit → Review → Revision

**Key rule**: AI disclosure is mandatory in all papers produced by this skill.

---

### `humanizer/`

**Purpose**: Rewrite text to remove AI patterns and add human voice. Based on Wikipedia's "Signs of AI writing" project.

**Process** (5 steps):
1. Identify all AI writing patterns in input text
2. Rewrite problematic sections
3. Add personality and voice — not just clean, but alive
4. Present draft rewrite
5. Run final audit: "What makes this still obviously AI?" → revise → deliver final

**Voice calibration** (optional): Provide a writing sample; humanizer matches your voice (sentence rhythm, word choice, punctuation, tone).

**29 pattern categories covered**:
- Content: Significance inflation, notability puffing, -ing phrase overuse, promotional language, weasel words, "Challenges" sections
- Language: AI vocabulary, copula avoidance, negative parallelisms, rule of three, synonym cycling, false ranges, passive voice fragments
- Style: Em dash overuse, boldface overuse, inline-header lists, title case headings, emojis, curly quotes
- Communication: Chatbot artifacts, knowledge-cutoff disclaimers, sycophantic tone
- Filler & hedging: Generic filler, excessive hedging, generic positive conclusions, hyphenated pairs, persuasive authority tropes, signposting, fragmented headers

---

### `game-dev/`

**Purpose**: Design, build, and ship 2D games using a 7-phase gate-driven workflow that validates fun early and prevents rework.

**Agents** (7 sequential):
- Phase 1: `concept-agent` — Elevator pitch, design pillars, out-of-scope list (gate: all approved)
- Phase 2: `fun-validator-agent` — Core mechanic playtested and confirmed fun (gate: mechanics validated)
- Phase 3: `gdd-agent` — Full 12-section design document (gate: GDD locked)
- Phase 4: `architecture-agent` — System map, interfaces, patterns (gate: architecture approved)
- Phase 5: `build-agent` — Vertical slices; per-slice done criteria, scope compliance (gate: slice complete)
- Phase 6: `qa-agent` — Smoke + functional + edge case + regression + feel testing (gate: Go/Rework/Cut)
- Phase 7: `polish-agent` — Game feel, UX, platform builds, store page, zero P0/P1 bugs (gate: release ready)

**Modes**: `full` (new project) · `resume` (existing project) · `feature` (add one feature) · `audit` (QA only)

**Workflow**: Concept → Fun Proof → GDD → Architecture → Build (looped per slice) → QA (looped per slice) → Polish + Release

**Key rules**:
- Each phase has a gate; next phase cannot start until gate passes
- Fun validation happens BEFORE full GDD (prevents designing unfun mechanics)
- No rework between phases — each phase is self-contained
- Scope must stay within design pillars

---

## Archived Candidates (Reference)

These alternative game-dev structures were evaluated and kept for reference. They are NOT used for current projects.

- **game-dev-A/**: Phase-Gate Pipeline — strong gates, weak at validating fun early
- **game-dev-B/**: Vertical Slice Loop — validates fun early, weak architecture planning
- **game-dev-C/**: Architecture-First — cleanest code, validates fun too late

---

## Planned Skills (Backlog)

### `backend-development/` (planned)
Multi-mode backend development workflow combining test-driven development, architecture review, and performance validation. Modes: API design · service refactor · database schema · caching layer · integration testing. Status: Design phase.

### `wiki-ingest/` (planned)
Migrate ingest workflow from `obsidian/CLAUDE.md` into a dedicated skill. Will support multiple source formats (PDF, markdown, web) and auto-categorization into fin_wiki / code_wiki / tools_wiki / other_wiki. Status: Specification phase.

---

## Routing — How to Trigger Skills

| What you say | Skill triggered |
|---|---|
| `"write a paper"`, `"academic paper"`, `"draft a paper"` | `academic-paper/SKILL.md` |
| `"humanize"`, `"make this sound human"`, `"remove AI patterns"`, `/humanizer` | `humanizer/SKILL.md` |
| `"make a game"`, `"start a game"`, `"new game"`, `"game dev"`, `/game-dev` | `game-dev/SKILL.md` |

---

## File Structure

```
skills/
├── README.md                    ← this file
├── academic-paper/
│   ├── SKILL.md                 ← full workflow definition
│   └── agents/
│       ├── intake-agent.md
│       ├── structure-agent.md
│       ├── draft-agent.md
│       ├── citation-agent.md
│       ├── review-agent.md
│       └── revision-agent.md
├── humanizer/
│   └── SKILL.md                 ← full workflow definition (integrated, no sub-agents)
├── game-dev/
│   ├── SKILL.md                 ← full workflow definition
│   └── agents/
│       ├── concept-agent.md
│       ├── fun-validator-agent.md
│       ├── gdd-agent.md
│       ├── architecture-agent.md
│       ├── build-agent.md
│       ├── qa-agent.md
│       └── polish-agent.md
├── game-dev-A/                  ← archived candidate (reference)
├── game-dev-B/                  ← archived candidate (reference)
├── game-dev-C/                  ← archived candidate (reference)
└── [backend-development/]       ← planned (backlog)
    [wiki-ingest/]              ← planned (backlog)
```

---

**Last Updated:** 2026-05-20  
**Total active skills:** 3  
**Total planned:** 2  
**Total archived candidates:** 3
