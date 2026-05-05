# Skill: Academic Paper Writing

**Purpose**: Write structured academic and professional papers using wiki knowledge as the primary source base. Produces full manuscripts, outlines, abstracts, literature reviews, and revisions — with proper citations, argument structure, and user approval at each stage.

**Triggered by**: "write a paper", "draft a paper", "academic paper", "write a report" (academic style), or explicit mode invocation.

---

## Modes

| Mode | What it produces | When to use |
|---|---|---|
| `full` | Complete paper, all sections, cited | Writing a full paper from scratch |
| `outline-only` | Detailed section-by-section outline with argument flow | Before committing to full draft; user reviews structure first |
| `abstract-only` | Structured abstract (background / objective / method / results / conclusion) | Standalone abstract or preview |
| `lit-review` | Literature review section only, with synthesis and gaps | When only the review component is needed |
| `revision` | Revised version of an existing draft based on feedback | Incorporating reviewer comments or self-edit notes |
| `citation-check` | Audit existing citations for format, completeness, verifiability | Cleaning up a draft before submission |

**Default mode**: if not specified, ask the user which mode to use before proceeding.

---

## Paper Types Supported

| Type | Structure | Typical use |
|---|---|---|
| **Research paper (IMRaD)** | Introduction → Method → Results → Discussion → Conclusion | Empirical or analytical studies |
| **Literature review** | Introduction → Thematic sections → Synthesis → Gaps → Conclusion | Surveying a field |
| **Case study** | Introduction → Context → Analysis → Findings → Lessons → Conclusion | Single-company or single-event analysis |
| **Analytical essay** | Introduction → Arguments (3–5) → Counter-argument → Conclusion | Position or argument paper |
| **Policy brief** | Executive summary → Problem → Evidence → Options → Recommendation | Decision-makers; concise action-oriented |
| **Theoretical paper** | Introduction → Framework → Propositions → Implications → Conclusion | Conceptual contribution |

---

## Citation Formats Supported

APA 7 | Chicago 17 | MLA 9 | IEEE | Vancouver

**Default**: APA 7 unless user specifies otherwise.

---

## Workflow

### Step 1 — Intake (intake-agent)
Collect from the user:
- Topic or thesis
- Paper type (see table above)
- Target word count
- Target audience (academic / professional / general)
- Citation format
- Key sources to include (optional — wiki pages, raw files, external references)
- Any sections to prioritise or skip

**Wait for user confirmation before proceeding.**

### Step 2 — Structure (structure-agent)
Produce a detailed outline:
- All section headings and sub-headings
- Argument or content mapped to each section
- Estimated word count per section
- Which wiki pages / sources will be drawn upon per section

**Present outline to user. Wait for approval or adjustment before drafting.**

### Step 3 — Draft (draft-agent)
Write the paper section by section, following the approved outline:
- Use wiki pages as primary source base
- Cite wiki pages as `([[page-name]])` inline; cite external sources in the chosen format
- Mark unverifiable claims as `[needs verification]`
- Flag where the wiki has no coverage and external research is needed
- Maintain consistent register throughout (academic or professional)

### Step 4 — Citation Check (citation-agent)
Review all citations in the draft:
- Confirm every claim has a source
- Format all references in the chosen citation style
- Flag duplicate citations, formatting errors, or missing page numbers
- Produce a formatted reference list

### Step 5 — Internal Review (review-agent)
Assess the draft before delivery:
- Argument logic and flow
- Section balance (identify sections that are too thin or too long)
- Consistency of register and terminology
- Missing counter-arguments or limitations
- Produce a short review note (not a full rewrite — flag and recommend)

**Present review findings to user. User decides which issues to address.**

### Step 6 — Revision (revision-agent) — only if needed
Apply targeted revisions based on:
- Internal review findings from Step 5
- User's own feedback
- External reviewer comments (if revising an existing paper)

Revision is section-level, not full rewrites unless the user requests it.

---

## Output Format

Default output: Markdown with:
- YAML frontmatter (title, date, author, paper type, citation format)
- Inline citations in chosen format
- Formatted reference list at the end
- `[needs verification]` markers for unverified claims
- AI Disclosure section at the end (see Iron Rules)

---

## Iron Rules

1. **User confirms intake before any writing begins** — no exceptions.
2. **User approves outline before drafting** — structure drives everything; fixing it later is expensive.
3. **Every factual claim requires a source** — wiki page link or external reference. If none exists, mark `[needs verification]`.
4. **No fabricated citations** — if a source cannot be verified, it is not cited; it is flagged.
5. **AI Disclosure is mandatory** — every paper must end with an AI Disclosure section stating that Claude assisted in drafting. This section is non-removable.
6. **Register consistency** — do not mix academic and colloquial language within a section.
7. **Revision loops capped at 2 per section** — if a section is not resolving after 2 revision rounds, flag it to the user rather than continuing to loop.

---

## AI Disclosure Template

> *This paper was drafted with the assistance of Claude (Anthropic), an AI language model. The author is responsible for all intellectual content, claims, and conclusions. AI assistance was used for: [drafting / citation formatting / structural organisation / other — specify]. Final review and verification of all factual claims was conducted by the author.*

---

## Related Skills

- `skills/research/` — for deeper source research before writing
- `skills/lint/` — for auditing the final wiki pages referenced in the paper
