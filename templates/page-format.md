# Page Format Template

Use this structure for every wiki page in fin_wiki/, code_wiki/, or other_wiki/.

---

## Template

```markdown
# Page Title

**Summary**: One to two sentences describing this page. Include how to use and how to interpret where relevant.

**Sources**: List of raw source files this page draws from.

**Last updated**: YYYY-MM-DD

---

Main content goes here. Use clear headings and short paragraphs.

Link to related concepts using [[wiki-links]] throughout the text.

## Related pages

- [[related-concept-1]]
- [[related-concept-2]]
```

---

## Rules

- Keep **Summary** to max 2 sentences
- **Sources** must list the exact filename from `raw/` (e.g. `report-2024.pdf`)
- **Last updated** uses ISO format: `YYYY-MM-DD`
- Page name: lowercase with hyphens (e.g. `machine-learning.md`)
- Every factual claim in the body: `(source: filename.pdf)`
- If two sources disagree: note the contradiction explicitly under the relevant heading
- If a claim has no source: mark it `[needs verification]`

---

## Example: Minimal Page

```markdown
# Discounted Cash Flow

**Summary**: A valuation method that estimates the value of an investment based on its expected future cash flows, discounted to present value. Use it to assess whether an asset is over- or underpriced relative to intrinsic value.

**Sources**: valuation-basics.pdf

**Last updated**: 2026-04-16

---

Discounted Cash Flow (DCF) analysis calculates the [[present-value]] of projected future cash flows using a [[discount-rate]]. (source: valuation-basics.pdf)

The formula is: DCF = CF₁/(1+r)¹ + CF₂/(1+r)² + ... where CF = cash flow and r = discount rate. (source: valuation-basics.pdf)

## Related pages

- [[present-value]]
- [[discount-rate]]
- [[intrinsic-value]]
```
