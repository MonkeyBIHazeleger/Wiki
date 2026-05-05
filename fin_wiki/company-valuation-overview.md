# Company Valuation Overview

**Summary**: An overview of the three families of company valuation methods — income-based, market-based, and asset-based — with guidance on when to use each and how to triangulate across methods to arrive at a defensible value range.

**Sources**: `valuation-guide-2026.md`

**Last updated**: 2026-04-14

---

## Why Multiple Methods Are Needed

No single valuation method is correct in all circumstances. Each approach reflects a different economic logic and relies on different inputs. Best practice is to apply at least two methods and cross-check the results — significant divergence signals either a data problem or a nuance that the analysis has not yet captured.

The output of a valuation is always a **range**, not a point estimate. The range should be anchored by the strongest applicable methods and stress-tested via [[scenario-and-sensitivity-analysis|scenario analysis]].

---

## Family 1 — Income-Based Approaches

Value the business based on the cash flows it is expected to generate in the future, discounted to present value.

| Method | Core Logic | Best Used For |
|---|---|---|
| **DCF (FCFF)** | PV of future free cash flows to the firm, discounted at WACC | Full business valuation; M&A; strategic investments |
| **DCF (FCFE)** | PV of free cash flows to equity, discounted at cost of equity | Equity valuation; minority stake analysis |
| **APV** | Unlevered DCF + PV of tax shields − distress costs | LBOs; transactions with changing capital structure |
| **NPV** | PV of incremental cash flows from an investment | Project and acquisition evaluation by the buyer |
| **Earnings capitalisation** | Normalised earnings / capitalisation rate | Simple, stable, mature businesses; smaller deals |

**Key input**: reliable long-term cash flow forecasts and a well-calibrated [[wacc|WACC]]. See [[dcf-valuation]] for full methodology.

**Main risk**: terminal value often represents 60–80% of total DCF value — assumptions about long-term growth (g) must be stress-tested. See [[scenario-and-sensitivity-analysis]].

---

## Family 2 — Market-Based Approaches

Value the business by reference to what comparable companies trade at or what comparable transactions have closed at.

| Method | Core Logic | Best Used For |
|---|---|---|
| **Trading comparables** | Apply peer group multiples (EV/EBITDA, P/E, EV/Rev) to target | Quick benchmarking; cross-check for DCF |
| **Precedent transactions** | Apply multiples from recent M&A deals in same sector | Setting expectations for control premiums |
| **Industry-specific multiples** | Sector-standard metrics (EV/ARR for SaaS, per-bed for healthcare) | Early screening; sector-specialist buyers |

**Key input**: a well-selected, normalised peer group. See [[competitive-benchmarking]] for peer selection and normalisation methodology, and [[valuation-multiples]] for the full multiples reference.

**Main risk**: assumes the market (or recent deal prices) correctly values comparables. In distressed or euphoric markets, multiples can be structurally misleading.

---

## Family 3 — Asset-Based Approaches

Value the business based on the fair value of its assets minus its liabilities.

| Method | Core Logic | Best Used For |
|---|---|---|
| **Net Asset Value (NAV)** | Fair value of assets − liabilities | Asset-heavy businesses; holding companies; real estate |
| **Liquidation value** | Realisable value of assets in a sale, net of costs | Distressed sales; insolvency; floor value |
| **Replacement / entry cost** | Cost to recreate the business from scratch | Regulated sectors; capital-intensive industries |
| **Sum-of-the-Parts (SOTP)** | Value each division separately, then sum | Conglomerates; diversified groups |
| **Real options** | Treat strategic flexibility as an option with quantifiable value | R&D-intensive; staged investments; exploration |

**Key input**: current fair values of tangible and intangible assets; identification of off-balance-sheet items. See [[organizational-capabilities]] for intangible asset treatment.

**Main risk**: asset values may not reflect the earnings power of the business as a going concern — asset-based methods typically produce floor values, not control values.

---

## Special / Hybrid Methods

| Method | Best Used For |
|---|---|
| **Venture Capital Method** | Startups; value backwards from expected exit |
| **First Chicago Method** | High-uncertainty businesses; probability-weighted scenario DCF |
| **Berkus / Scorecard** | Pre-revenue startups; qualitative scoring |
| **EVA-based valuation** | Enterprise Value = Book value of invested capital + PV of future EVAs; where PV of future EVAs = MVA — see [[economic-value-added]] |

---

## The Valuation Triangle — How to Cross-Check

In practice, apply three reference points:

1. **DCF** (income-based) — your fundamental, intrinsic value view
2. **Trading multiples** (market-based) — market's current pricing of comparable businesses
3. **Precedent transactions** (market-based) — what buyers have actually paid for control

| Relationship | Interpretation |
|---|---|
| DCF > trading multiples | Market may be undervaluing the sector, or DCF assumptions are too optimistic |
| DCF < transaction comps | Control premium and synergies not yet reflected in your DCF — adjust |
| Wide spread across all three | High uncertainty; present as a range; revisit key assumptions |
| Tight convergence | High confidence in the valuation range |

---

## Adjusting for Transaction Type

The appropriate method and output depends on whether you are valuing for a full or partial sale:

| Context | Primary Method | Adjustment |
|---|---|---|
| Full sale (100%) | DCF + transaction comps | Include control premium (20–40%); add synergy value |
| Minority stake | DCF + trading comps | Apply DLOC and DLOM discounts; see [[minority-discounts]] |
| M&A buy-side | DCF (NPV of incremental value) | Compare to offer price; assess whether deal creates value |
| Financial reporting (IFRS / US GAAP) | PPA / fair value hierarchy | Regulatory framework determines method |
| Dispute / litigation | Court-preferred method per jurisdiction | Often DCF or NAV; expert testimony |

See [[full-vs-partial-sale]] for the full comparison of full and partial sale valuation dynamics.

---

## Valuation Adjustments — Always Required

Raw financials are rarely ready for valuation. Standard adjustments:

| Adjustment | Why |
|---|---|
| **Normalise EBITDA** | Remove non-recurring items, owner compensation, accounting one-offs (Quality of Earnings / QoE) |
| **Net debt bridge** | Enterprise Value → Equity Value requires deducting net financial debt |
| **Working capital peg** | Define a "normal" NWC level; deviations at closing adjust the price |
| **Off-balance-sheet items** | Leases (IFRS 16), pensions, contingent liabilities must be included |
| **Minority interests** | Deduct non-controlling interests from Enterprise Value to reach equity value |
| **Intangible assets** | Capitalise R&D and brand investment for economic value — see [[organizational-capabilities]] |

---

## Related Pages

- [[dcf-valuation]]
- [[valuation-multiples]]
- [[wacc]]
- [[full-vs-partial-sale]]
- [[minority-discounts]]
- [[scenario-and-sensitivity-analysis]]
- [[competitive-benchmarking]]
- [[economic-value-added]]
- [[organizational-capabilities]]
- [[due-diligence]]
- [[ma-deal-structure]]
- [[valuation-guide-2026]]
