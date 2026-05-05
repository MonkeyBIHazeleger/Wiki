# LLM Wiki

Personal knowledge base maintained by Claude Code.
Based on Andrej Karpathy's LLM Wiki pattern.

> **{wiki}** = `fin_wiki/` | `code_wiki/` | `other_wiki/` — chosen based on topic (see Categorization)

## Quick Reference

| Trigger | Action |
|---|---|
| "ingest [file]" | Run → Ingest workflow |
| User asks a question | Run → Question answering |
| "lint" or "audit" | Run → Lint workflow |
| "write a paper", "academic paper", "draft a paper" | Run → skills/academic-paper/SKILL.md |
| "humanize", "make this sound human", "remove AI patterns", `/humanizer` | Run → skills/humanizer/SKILL.md |
| "make a game", "start a game", "new game", "game dev", `/game-dev` | Run → skills/game-dev/SKILL.md |

## Categorization

- Financial numbers, markets, tax, investing, economics → `fin_wiki/`
- Code, SQL, Python, BI, data, tools, architecture → `code_wiki/`
- Anything else (productivity, health, philosophy, etc.) → `other_wiki/`
- Overlapping topics → pick dominant theme, add cross-link to the other wiki

When uncertain about categorization: ask the user.

## Folder Structure

```
raw/                  -- source documents (immutable — never modify)
{wiki}/               -- markdown pages maintained by Claude
{wiki}/index.md       -- table of contents for the wiki
{wiki}/log.md         -- append-only record of all operations
templates/            -- page templates (see templates/page-format.md)
```

## Ingest Workflow

Triggered when user adds a file to `raw/` and says "ingest [filename]".

1. Read the full source document
2. Determine `{wiki}` using Categorization rules above
3. Create a summary page in `{wiki}/` named after the source
4. Create or update concept pages for each major idea or entity
5. Add `[[wiki-links]]` to connect related pages
6. Update `{wiki}/index.md` with new pages and one-line descriptions
7. Append entry to `{wiki}/log.md` with date, source name, and what changed

**Do NOT pause to discuss structure or takeaways — go straight to creating pages.**
A single source may touch 10–15 wiki pages. That is normal. This is not a restriction for larger sources with 30 pages or more. 

## Question Answering

When the user asks a question:

### Step 1 — Research
1. Determine `{wiki}` using Categorization rules above (may span multiple wikis)
2. Read `{wiki}/index.md` (and other relevant wiki index files) to identify relevant pages
3. Read all relevant pages — follow cross-links where they lead to material context

### Step 2 — Plan (before answering)
4. Enter plan mode and propose a structured answer plan:
   - Which pages contain the core answer
   - Which angles or sub-questions need to be addressed
   - What the answer structure will look like (e.g. definition → mechanism → example → trade-offs)
   - Any gaps where the wiki has no coverage (flag explicitly)
5. Wait for the user to agree with or adjust the plan before proceeding

### Step 3 — Execute
6. Answer the question according to the agreed plan
7. Cite specific wiki pages in your response (e.g. `[[economic-value-added]]`)
8. If a source gap exists, say so clearly and mark claims `[needs verification]`
9. If the answer reveals valuable new content, offer to save it as a new wiki page

## Lint Workflow

When user says "lint" or "audit the wiki":

- Check for contradictions between pages
- Find orphan pages (no inbound links)
- Identify concepts mentioned but lacking their own page
- Flag potentially outdated claims based on newer sources
- Check all pages follow the page format (see `templates/page-format.md`)
- Report findings as a numbered list with suggested fixes

## Writing Style

- Plain language, no jargon unless domain-specific, also meantion the jargon in order for me to know the jargon as well. 
- Short paragraphs, max 10 sentences
- Make use of examples
- Use the source language (Dutch or English) unless instructed otherwise
- Every factual claim references its source: `(source: filename.pdf)`
- If two sources disagree, note the contradiction explicitly
- If a claim has no source, mark it `[needs verification]`

## Rules

- Never modify anything in `raw/`
- Always update `{wiki}/index.md` and `{wiki}/log.md` after any changes
- Page names: lowercase with hyphens (e.g. `machine-learning.md`)
- Page format: follow `templates/page-format.md`
- After adding a new skill, agent, or wiki — update `README.md` to reflect the change
