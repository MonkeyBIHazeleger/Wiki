# Minority Discounts — DLOC and DLOM

**Summary**: Minority stakes in private companies are typically valued at a discount to their pro-rata share of total enterprise value — due to lack of control (DLOC) and lack of marketability (DLOM). Understanding and quantifying these discounts is essential for partial sale valuation and shareholder dispute resolution.

**Sources**: `valuation-guide-2026.md`

**Last updated**: 2026-04-14

---

## Why Minority Stakes Are Worth Less

A 30% stake in a company worth €100M is not automatically worth €30M. The minority shareholder:
- **Cannot control** strategic decisions, management appointments, or capital allocation
- **Cannot force a sale** or an exit on their preferred timeline
- **Cannot easily sell** the stake to a third party (no ready market for private shares)

These economic realities reduce the value a rational investor would pay for a minority stake. The two primary discounts that capture this are **DLOC** and **DLOM**.

---

## DLOC — Discount for Lack of Control

### Definition
DLOC reflects the reduced value of shares that carry no ability to control the business. A controlling stake can:
- Set dividend policy
- Appoint and remove management
- Direct capital allocation and investment strategy
- Approve or block major transactions (M&A, asset sales)
- Effect a sale of the entire company

Without these rights, a minority investor is a passive passenger dependent on the goodwill of the majority.

### Estimating DLOC

**Method 1 — Control Premium Approach (most common)**

If transactions show that buyers pay a 30% control premium over minority prices:

DLOC = 1 − (1 / (1 + Control Premium)) = 1 − (1 / 1.30) ≈ **23%**

Empirical control premiums from databases (Mergerstat, FactSet) typically range **20–40%** for public companies. For private mid-market deals, ranges are similar but less data-driven.

**Method 2 — Governance Adjustment**

Adjust the raw DLOC based on what governance rights the minority investor actually holds:

| Governance Right | DLOC Reduction |
|---|---|
| Board seat(s) with meaningful influence | Moderate reduction |
| Veto rights on major decisions | Meaningful reduction |
| Tag-along rights (guaranteed co-exit) | Small reduction |
| Put option with defined price formula | Meaningful reduction |
| None of the above | Full DLOC applies |

A minority stake with strong protections may warrant a DLOC of only 10–15%; a completely unprotected minority stake may warrant 30%+. See [[full-vs-partial-sale]] for governance right details.

### Typical DLOC Ranges

| Stake Size | Governance Rights | Typical DLOC |
|---|---|---|
| 40–49% (near-majority) | Limited | 10–20% |
| 25–39% | Limited | 20–30% |
| 10–24% | Limited | 25–35% |
| Any size | Strong veto + tag-along + put option | 5–15% |

---

## DLOM — Discount for Lack of Marketability

### Definition
DLOM reflects the cost of illiquidity — a private company share cannot be sold on a public exchange. To realise value, the investor must:
- Find a willing buyer (often difficult for minority stakes)
- Negotiate price (often at a further discount)
- Wait for an exit event (IPO, trade sale, or redemption)

This illiquidity premium is the mirror image of a liquidity discount: investors demand a lower price to compensate for the time and uncertainty of exit.

### Estimating DLOM

**Method 1 — Restricted Stock Studies**
Compare prices of restricted shares (which cannot be traded for a period) to freely tradeable shares of the same company. Typical discounts observed: **20–40%**, varying with restriction period and company size.

**Method 2 — Pre-IPO Studies**
Compare prices of private placements made just before an IPO to the IPO price. Typical discounts: **30–50%** for early pre-IPO rounds; smaller as IPO approaches.

**Method 3 — Option-Based Models (Longstaff, Finnerty)**
Quantify the value of the option to sell freely (which the investor lacks). DLOM = value of that option. Requires assumptions on volatility and restriction period.

**Method 4 — Qualitative Adjustment**
Adjust a benchmark DLOM (e.g. 25%) based on company-specific factors:

| Factor | Direction |
|---|---|
| Clear, defined exit timeline (e.g. PE fund with 5-year horizon) | ↓ DLOM |
| Strong contractual exit rights (put option, tag-along) | ↓ DLOM |
| Large, liquid business (easier to find buyers) | ↓ DLOM |
| Small, niche business with few potential buyers | ↑ DLOM |
| No defined exit mechanism | ↑ DLOM |
| Dividend-paying business (partial return on investment) | ↓ DLOM |

### Typical DLOM Ranges

| Situation | Typical DLOM |
|---|---|
| PE minority with defined fund exit (4–7 years) | 15–25% |
| Strategic minority with no defined exit | 25–35% |
| Family company minority, no exit mechanism | 30–45% |
| Pre-IPO stake (within 12 months of expected IPO) | 5–15% |
| Listed company restricted stock | 15–25% |

---

## Combining DLOC and DLOM

Both discounts are typically applied sequentially, not additively — applying them additively overstates the total discount:

**Minority Value = Control Value × (1 − DLOC) × (1 − DLOM)**

**Example:**
- Enterprise Value (control basis): €100M
- Pro-rata minority value (30% stake): €30M
- Apply DLOC of 25%: €30M × (1 − 0.25) = €22.5M
- Apply DLOM of 20%: €22.5M × (1 − 0.20) = **€18.0M**

The 30% stake, worth €30M on a pro-rata basis, is valued at **€18M** — a total combined discount of 40%.

**Warning**: avoid double-counting. If the DLOC was derived from a control premium method that already reflects marketability, do not then also apply a full DLOM. Ensure the two discounts are conceptually distinct in the specific context.

---

## Jurisdiction Considerations

| Jurisdiction | Notes |
|---|---|
| **Netherlands** | Courts and tax authorities accept DLOC/DLOM in dispute resolution; empirical databases are often US-sourced so adjustments for Dutch market conditions are needed |
| **United States** | Extensive empirical databases (Mergerstat, BVR); DLOC and DLOM well-established in case law |
| **United Kingdom** | Similar to US; FRC guidance on fair value; courts apply discounts in minority buy-out disputes |
| **EU** | IFRS 13 fair value hierarchy governs financial reporting; transaction-based discounts apply in M&A |

---

## Minority Discounts in a VBC Context

In [[value-based-controlling|VBC]], minority discounts surface in three contexts:

1. **Partial sale preparation**: sellers and their advisors quantify expected DLOC/DLOM to set realistic price expectations; strong governance rights in the shareholder agreement are the primary lever to reduce the discount
2. **Acquisition of minority stakes**: buyers use DLOC/DLOM to justify lower prices; sellers should push back with governance rights as mitigants
3. **Internal share valuation**: for employee equity schemes, tax valuations, or internal transfers, DLOC/DLOM determine the fair value of minority blocks

---

## Related Pages

- [[full-vs-partial-sale]]
- [[company-valuation-overview]]
- [[valuation-multiples]]
- [[ma-deal-structure]]
- [[dcf-valuation]]
- [[scenario-and-sensitivity-analysis]]
- [[wacc]]
- [[valuation-guide-2026]]
