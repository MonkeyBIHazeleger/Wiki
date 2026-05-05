# Valuation Multiples

**Summary**: A reference guide to the most common valuation multiples used in M&A and company valuation — EBITDA, EBIT, SDE, P/E, Revenue, EV/ARR — including how to normalise earnings, how multiples are selected, and current sector benchmarks.

**Sources**: `valuation-guide-2026.md`

**Last updated**: 2026-04-14

---

## How Multiples Work

A multiple translates a financial metric into an enterprise or equity value:

**Enterprise Value = Financial Metric × Multiple**

The multiple is derived from comparable companies (trading comps) or comparable transactions (deal comps). It implicitly embeds assumptions about growth, risk, and capital structure — which is why **normalisation of the underlying metric is critical** before applying any multiple.

---

## Enterprise Value Multiples (EV-based)

Enterprise Value multiples are capital-structure neutral — they value the whole business regardless of how it is financed, making cross-company comparison cleaner.

### EV / EBITDA

The most widely used multiple in mid-market and large-cap M&A.

**Why EBITDA**: approximates operating cash flow before the impact of depreciation policy, capital structure (interest), and tax regime — allowing comparison across companies with different asset ages, leverage, and jurisdictions.

| Sector | Typical EV/EBITDA Range (2024–2026) | Notes |
|---|---|---|
| Technology (mature) | 12–20× | Premium for growth and margins |
| SaaS (profitable) | 15–30× | Often quoted on ARR basis instead |
| Healthcare | 10–16× | Regulatory and demographic tailwinds |
| Consumer / branded goods | 10–14× | Brand premium |
| General manufacturing | 6–10× | Capital-intensive; cyclical |
| Logistics / distribution | 6–9× | Asset-heavy; competitive |
| Business services | 8–14× | Recurring revenue commands premium |
| Retail | 5–8× | Under pressure from e-commerce |
| Construction | 4–7× | Cyclical; project risk |

**Normalisation**: before applying the multiple, adjust EBITDA for: non-recurring items, owner compensation above market rate, one-off costs and income, pro-forma for recent acquisitions, run-rate savings already actioned.

### EV / EBIT

Preferred over EV/EBITDA in asset-intensive businesses where depreciation reflects real economic capital consumption (e.g. heavy machinery, infrastructure).

### EV / Revenue

Used when EBITDA is negative or meaningless (high-growth or pre-profit businesses):

| Sector | Typical EV/Revenue (2024–2026) |
|---|---|
| SaaS (high growth, >30% ARR growth) | 5–12× |
| SaaS (mature, <20% growth) | 2–5× |
| Marketplace / platform | 3–8× |
| Healthcare technology | 4–10× |
| Traditional B2B services | 0.5–2× |

### EV / ARR (Annual Recurring Revenue)

The standard for SaaS and subscription businesses. ARR is a forward-looking metric that reflects contracted, predictable revenue — more relevant than trailing EBITDA for growth-stage companies.

**Key modifiers for SaaS EV/ARR multiples**:

| Factor | Impact on Multiple |
|---|---|
| Net Revenue Retention (NRR) > 120% | Significant premium — existing customers are growing |
| NRR < 100% | Discount — customers are churning or downgrading |
| Rule of 40 score > 40 | Premium (growth rate + EBITDA margin ≥ 40%) |
| Rule of 40 score < 20 | Meaningful discount |
| Gross margin > 75% | Premium — high incremental profitability |
| Customer concentration > 20% in one customer | Discount — concentration risk |

---

## Equity Value Multiples

Equity multiples value only the equity portion of the business (after debt). They are affected by capital structure.

### P/E (Price / Earnings)

**Equity Value = Normalised Net Income × P/E Multiple**

Used for stable, profitable businesses or as a cross-check. The inverse of P/E approximates the equity cost of capital implied by the market.

For private company transactions, P/E is typically derived from public comparables and then adjusted for size, liquidity, and control.

### SDE Multiple (Seller's Discretionary Earnings)

Common in small business transactions (typically <€5M revenue). SDE = EBITDA + owner's total compensation (salary, perks, discretionary expenses) — represents the total economic benefit to a full-time owner-operator.

**Equity Value ≈ SDE × Multiple** (typically 2–4× for small businesses, depending on sector and risk profile)

---

## Selecting the Right Multiple

| Situation | Recommended Multiple |
|---|---|
| Mid-market profitable business | EV/EBITDA (normalised) |
| Asset-intensive (manufacturing, real estate) | EV/EBIT or NAV |
| High-growth / pre-profit | EV/Revenue or EV/ARR |
| SaaS / subscription | EV/ARR with NRR and Rule of 40 modifiers |
| Small owner-managed business | SDE multiple |
| Listed company cross-check | P/E or EV/EBITDA vs trading comps |
| Conglomerate | Sum-of-the-Parts (SOTP) — different multiple per segment |

---

## Control Premiums on Transaction Multiples

Transaction (deal) multiples are typically **higher than trading multiples** because:
- They reflect the value of **control** (ability to set strategy, allocate capital, change management)
- They incorporate **synergies** the buyer expects to capture

**Control premium** = (Transaction price − Pre-announcement trading price) / Pre-announcement trading price

Empirical range: **20–40%** above unaffected share price for public targets. For private companies, control is often already assumed in the trading multiple discussion, but deal comps still tend to run ahead of trading comps.

See [[full-vs-partial-sale]] for how premiums and discounts apply differently in partial transactions.

---

## Quality of Earnings (QoE) — Normalising Before Applying Multiples

A QoE analysis adjusts reported EBITDA to reflect sustainable, recurring earnings. Common adjustments:

| Adjustment Type | Direction | Example |
|---|---|---|
| Non-recurring costs | Add back (↑ EBITDA) | One-off legal settlement, restructuring |
| Non-recurring income | Remove (↓ EBITDA) | Asset sale gain, one-time grant |
| Owner excess compensation | Add back (↑ EBITDA) | Owner salary above market replacement cost |
| Accounting reclassification | Adjust | CapEx misclassified as OpEx |
| Pro-forma for acquisitions | Add | Full-year run-rate of acquired revenue/cost |
| Run-rate savings | Add | Proven synergies already implemented |
| Customer losses / wins | Adjust | Revenue no longer present or newly contracted |

QoE is typically performed by an independent accountant as part of [[due-diligence|due diligence]], but sellers should perform their own QoE before going to market to anticipate buyer adjustments.

---

## Multiples vs. DCF — When Each Leads

| Multiples | DCF |
|---|---|
| Quick; requires less data | Theoretically rigorous |
| Market-relative (tells you what the market pays) | Intrinsic (tells you what the business is worth) |
| Sensitive to market sentiment and cycles | Sensitive to long-term growth and WACC assumptions |
| Best as cross-check or initial screen | Best as primary method in M&A analysis |
| Can obscure structural differences between companies | Explicitly models business-specific cash flows |

Best practice: use DCF as the primary method, multiples as the cross-check. When they diverge significantly, investigate why — the reason is usually a data or assumption issue that strengthens the final analysis. See [[company-valuation-overview]] and [[dcf-valuation]].

---

## Related Pages

- [[company-valuation-overview]]
- [[dcf-valuation]]
- [[full-vs-partial-sale]]
- [[minority-discounts]]
- [[competitive-benchmarking]]
- [[due-diligence]]
- [[economic-value-added]]
- [[financial-metrics]]
- [[scenario-and-sensitivity-analysis]]
- [[valuation-guide-2026]]
