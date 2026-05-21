# Personal Knowledge Base — README

Personal wiki and AI-assisted workflow system maintained by Claude Code.
Based on Andrej Karpathy's LLM Wiki pattern, extended with skill-based automation.

---

## Folder Structure

```
Obsidian/
│
├── README.md                 ← this file — structure and skills overview
├── claude.md                 ← Claude instructions: routing, categorization, rules
├── tasks.md                  ← backlog of pending improvements and to-dos
├── Finance.md                ← standalone finance reference note
│
├── raw/                      ← source documents (immutable — never modified)
│   ├── *.pdf                 ← ingested PDFs
│   └── *.md                  ← ingested markdown source files
│
├── fin_wiki/                 ← finance knowledge base (47 pages)
│   ├── index.md              ← table of contents
│   ├── log.md                ← append-only operation history
│   └── *.md                  ← concept pages
│
├── code_wiki/                ← code, SQL, Python, BI, data knowledge base
│   ├── index.md
│   ├── log.md
│   └── *.md
│
├── other_wiki/               ← everything else (productivity, health, learning, etc.)
│   ├── index.md
│   ├── log.md
│   └── *.md
│
├── templates/
│   └── page-format.md        ← standard format every wiki page must follow
│
└── skills/                   ← Claude workflow definitions
    ├── academic-paper/       ← write structured academic and professional papers
    │   ├── SKILL.md
    │   └── agents/
    │       ├── intake-agent.md
    │       ├── structure-agent.md
    │       ├── draft-agent.md
    │       ├── citation-agent.md
    │       ├── review-agent.md
    │       └── revision-agent.md
    ├── humanizer/            ← identify and remove AI writing patterns
    │   └── SKILL.md
    └── game-dev/             ← design, build, and ship 2D games (7-phase workflow)
        ├── SKILL.md
        └── agents/
            ├── concept-agent.md
            ├── fun-validator-agent.md
            ├── gdd-agent.md
            ├── architecture-agent.md
            ├── build-agent.md
            ├── qa-agent.md
            └── polish-agent.md
```

---

## How the System Works

### Wikis
Three knowledge bases, each with its own `index.md` and `log.md`:

| Wiki | Topic scope |
|---|---|
| `fin_wiki/` | Finance, valuation, markets, economics, tax, investing |
| `code_wiki/` | Code, SQL, Python, BI, data engineering, tools, architecture |
| `other_wiki/` | Productivity, learning, health, philosophy — anything else |

Pages are linked with `[[wiki-links]]`. Every page follows the template in `templates/page-format.md`: a summary, sources, last-updated date, body, and related pages.

### `raw/`
Source documents dropped here trigger an ingest. Claude reads the source and creates or updates wiki pages from it. Files in `raw/` are never modified.

### `skills/`
Structured workflows Claude follows for specific tasks. Each skill has:
- `SKILL.md` — the full workflow: modes, steps, rules, output format
- `agents/` — specialist sub-agents the skill calls in sequence

Skills are invoked by trigger phrases (see Routing below).

---

## Routing — How to Trigger Each Workflow

| What you say | Workflow triggered |
|---|---|
| `"ingest [filename]"` | Ingest workflow (in claude.md) |
| Any question | Question answering workflow (in claude.md) |
| `"lint"` or `"audit the wiki"` | Lint/audit workflow (in claude.md) |
| `"write a paper"` / `"academic paper"` / `"draft a paper"` | `skills/academic-paper/SKILL.md` |
| `"humanize"` / `"make this sound human"` / `"remove AI patterns"` / `/humanizer` | `skills/humanizer/SKILL.md` |
| `"make a game"` / `"start a game"` / `"new game"` / `"game dev"` / `/game-dev` | `skills/game-dev/SKILL.md` |

---

## Skills Reference

### `skills/academic-paper/`

Write structured academic and professional papers using wiki knowledge as the primary source base.

**Trigger:** `"write a paper"`, `"academic paper"`, `"draft a paper"`

**Modes:**

| Mode | What it produces |
|---|---|
| `full` | Complete paper, all sections, cited |
| `outline-only` | Detailed section outline with argument flow — user approves before drafting |
| `abstract-only` | Structured abstract only |
| `lit-review` | Literature review section only |
| `revision` | Revised version of an existing draft based on feedback |
| `citation-check` | Audit existing citations for format, completeness, verifiability |

**Paper types:** Research paper (IMRaD) · Literature review · Case study · Analytical essay · Policy brief · Theoretical paper

**Citation formats:** APA 7 · Chicago 17 · MLA 9 · IEEE · Vancouver

**Workflow:** Intake → Structure (outline approval) → Draft (section by section) → Citation audit → Internal review → Revision

---

## Agents Reference

### `academic-paper` agents

| Agent | Role | Waits for user? |
|---|---|---|
| `intake-agent` | Collects topic, paper type, word count, audience, citation format | Yes — confirms configuration before anything starts |
| `structure-agent` | Builds full outline with section headings, word counts, source mapping | Yes — user approves outline before drafting begins |
| `draft-agent` | Writes paper section by section; marks unverified claims | Yes — pauses after each major section (unless user says "all at once") |
| `citation-agent` | Audits all citations; formats reference list; flags missing or unverifiable sources | No — delivers audit report |
| `review-agent` | Internal quality check: argument logic, evidence quality, devil's advocate, completeness | No — read-only; delivers review note |
| `revision-agent` | Applies targeted revisions based on review findings or user/external feedback | No — applies changes then delivers updated draft |

---

## Key Rules

- **Never modify `raw/`** — source files are immutable
- **Always update `{wiki}/index.md` and `{wiki}/log.md`** after any wiki changes
- **Every factual claim needs a source** — wiki page link or external reference; mark gaps as `[needs verification]`
- **No fabricated citations** — flag missing sources, never invent them
- **Page names:** lowercase with hyphens (`economic-value-added.md`)
- **Page format:** follow `templates/page-format.md`
- **AI Disclosure is mandatory** in all academic papers produced by the academic-paper skill

---

---

### `skills/humanizer/`

Identify and remove AI writing patterns to make text sound natural and human. Based on Wikipedia's "Signs of AI writing" page (WikiProject AI Cleanup).

**Trigger:** `"humanize"`, `"make this sound human"`, `"remove AI patterns"`, `/humanizer`

**Process:**
1. Identify all AI patterns in the input text
2. Rewrite problematic sections
3. Add personality and voice — not just clean, but alive
4. Present a draft rewrite
5. Run a final audit: *"What makes this so obviously AI generated?"* → answer briefly → revise → deliver final version

**Voice calibration (optional):** Provide a sample of your own writing and the humanizer will match your voice in the rewrite — sentence rhythm, word choice, punctuation habits, and all.

**29 pattern categories covered:**

| Category | Examples |
|---|---|
| Content patterns | Significance inflation, notability puffing, -ing phrase overuse, promotional language, weasel words, "Challenges" sections |
| Language patterns | AI vocabulary words, copula avoidance (serves as / stands as), negative parallelisms, rule of three, synonym cycling, false ranges, passive voice fragments |
| Style patterns | Em dash overuse, boldface overuse, inline-header lists, title case headings, emojis, curly quotes |
| Communication patterns | Chatbot artifacts, knowledge-cutoff disclaimers, sycophantic tone |
| Filler and hedging | Filler phrases, excessive hedging, generic positive conclusions, hyphenated word pairs, persuasive authority tropes, signposting announcements, fragmented headers |

---

### `skills/game-dev/`

Design, build, and ship 2D games using a 7-phase workflow that prevents rework and bugs. Combines phase-gate documentation, vertical slice fun validation, and architecture-first system design.

**Trigger:** `"make a game"`, `"start a game"`, `"new game"`, `"game dev"`, `/game-dev`

**Modes:** `full` (new project) · `resume` (existing project) · `feature` (add one feature) · `audit` (QA only)

**Phases:**

| Phase | Agent | Gate |
|---|---|---|
| 1 — Concept | `concept-agent` | Elevator pitch + design pillars + out-of-scope list approved |
| 2 — Fun Proof | `fun-validator-agent` | Core mechanic playtested and confirmed fun before GDD |
| 3 — GDD | `gdd-agent` | Full design document locked (12 sections) |
| 4 — Architecture | `architecture-agent` | System map, interfaces, patterns approved |
| 5 — Build (loop) | `build-agent` | Per-slice: done criteria met, scope compliant, architecture compliant |
| 6 — QA (loop) | `qa-agent` | Smoke + functional + edge case + regression + feel — Go/Rework/Cut verdict |
| 7 — Polish + Release | `polish-agent` | Game feel, UX, platform build, store page, zero P0/P1 bugs |

**Candidate structures reviewed** (kept in `skills/game-dev-A/`, `game-dev-B/`, `game-dev-C/`):
- A: Phase-Gate Pipeline — strong gates, weak at validating fun early
- B: Vertical Slice Loop — validates fun early, weak architecture planning
- C: Architecture-First — cleanest code, validates fun too late

---

## Planned Skills (Backlog)

See `tasks.md` for full details.

| Skill | Purpose | Status |
|---|---|---|
| `skills/ingest/` | Migrate ingest workflow out of claude.md | Backlog |
| `skills/research/` | Multi-mode research: quick / deep / fact-check / synthesis | Backlog |
| `skills/lint/` | Migrate lint/audit workflow out of claude.md | Backlog |

---

## fin_wiki — Page Count by Category

| Category | Pages |
|---|---|
| Source documents | 3 |
| Core VBC concepts | 5 |
| Methods and frameworks | 5 |
| Working capital | 2 |
| Infrastructure and context | 2 |
| Strategic analysis | 4 |
| Financial diagnosis | 3 |
| Decision support | 3 |
| M&A and valuation | 8 |
| Finance data sources | 11 |
| **Total** | **46** |

---

## code_wiki — Page Count by Category

| Category | Pages |
|---|---|
| Context engineering (overview & strategy) | 3 |
| Context engineering (concepts) | 8 |
| 2D game development (hub) | 1 |
| Game engines | 1 |
| Godot engine (deep dive) | 1 |
| Learning path | 1 |
| Assets and tools | 1 |
| Programming patterns | 1 |
| AI-assisted game development | 1 |
| MCP & Godot integration | 1 |
| **Total** | **19** |

**Sources ingested**:
- 2026-04-27: awesome-learn-gamedev, GameDev-Resources, godot-make-pro-2d-games, 2D-Game-Development (GitHub repos)
- 2026-05-20: Kenny Liao "Make Claude Code 100x BETTER (Context Engineering)" (video transcript) — 11 new pages on context engineering, prompting, RAG, and attention mechanisms

---

*Last updated: 2026-05-20 — context engineering pages ingested (context-engineering-overview, context-engineering-strategies, claude-code-context-mechanics, system-prompts-with-role-clarity, craft-framework, rag-and-context-engines, prompt-injection, adaptive-compression, flash-attention, few-shot-learning, tree-rag-architecture)*
