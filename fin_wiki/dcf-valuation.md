# DCF Valuation

**Summary**: Discounted Cash Flow (DCF) is the fundamental method for valuing a business or investment by discounting future free cash flows at the cost of capital — it is the long-form expression of what EVA and NPV measure at the transaction level.

**Sources**: General knowledge — no single source document; `valuation-guide-2026.md`

**Last updated**: 2026-04-14

---

## Core Principle

A euro received in the future is worth less than a euro today, because:
1. It could be invested now at the cost of capital ([[wacc|WACC]])
2. There is risk it will not be received at all

DCF translates this principle into a valuation:

**Enterprise Value = Σ (Free Cash Flow_t / (1 + WACC)^t) + Terminal Value / (1 + WACC)^n**

Where:
- **Free Cash Flow (FCF)** = NOPAT + D&A − Capex − ΔNWC
- **WACC** = discount rate; the hurdle rate for value creation
- **Terminal Value** = value of all cash flows beyond the forecast horizon
- **n** = forecast horizon (typically 5–10 years)

## FCFF vs. FCFE — Which Cash Flow to Discount

| | FCFF (Free Cash Flow to Firm) | FCFE (Free Cash Flow to Equity) |
|---|---|---|
| **What it is** | Cash available to *all* capital providers (debt + equity) | Cash available to equity holders only (after debt service) |
| **Discount rate** | WACC (blended cost of debt + equity) | Cost of equity only |
| **Output** | Enterprise Value | Equity Value directly |
| **Best used for** | Full business / M&A valuation; capital-structure-neutral analysis | Equity stake valuation; banks and financial firms |
| **Formula** | NOPAT + D&A − Capex − ΔNWC | FCFF − Interest × (1−T) + Net borrowing |

In M&A and corporate finance, FCFF discounted at WACC is standard. FCFE is preferred for valuing minority equity stakes or financial institutions where the financing structure is integral to the business model.

## APV — Adjusted Present Value

APV is an alternative to WACC-based DCF used when the **capital structure changes materially** over the forecast period — common in leveraged buyouts (LBOs) and structured transactions.

**APV = NPV (unlevered) + PV (tax shields) − PV (financial distress costs)**

| Component | Description |
|---|---|
| **NPV unlevered** | DCF of FCFF discounted at the unlevered cost of equity (as if 100% equity-financed) |
| **PV tax shields** | Present value of interest tax deductions on debt (discounted at cost of debt or unlevered Ke) |
| **PV distress costs** | Expected cost of financial distress, probability-weighted |

**When to use APV vs. WACC-DCF:**
- WACC assumes a constant debt/equity ratio — it reruns WACC every year, which is impractical when debt is being rapidly paid down (e.g. LBO)
- APV explicitly models the tax shield as it changes each year — more accurate for LBO modelling or project finance
- For stable capital structures, WACC-DCF and APV give identical results

---

## Free Cash Flow — Building the Forecast

| Line Item | Calculation | VBC Link |
|---|---|---|
| Revenue | Volume × price, growth rate assumption | Market and competitive analysis |
| − COGS | Gross margin assumption | [[dupont-analysis|DuPont]] margin driver |
| − Operating expenses | Opex as % of revenue, or driver-based | [[activity-based-management|ABM]] cost allocation |
| = **EBIT** | Operating profit | |
| − Tax (NOPAT) | EBIT × (1 − effective tax rate) | = NOPAT; also used in [[economic-value-added|EVA]] |
| + D&A | Non-cash add-back | |
| − Capex | Maintenance + growth capex | [[value-based-budgeting|VBB]] capital decisions |
| − ΔNWC | Change in Net Working Capital | [[working-capital-management|WCM]] lever — reducing NWC growth *increases* FCF |
| = **Free Cash Flow** | Cash available to debt and equity holders | |

---

## The WACC-FCF Relationship

WACC is used twice in DCF:
1. As the **discount rate** — a higher WACC reduces present value of future cash flows
2. As the **implicit performance hurdle** — FCF only creates value when the underlying ROIC > WACC

This means DCF and [[economic-value-added|EVA]] are mathematically equivalent:
- **DCF**: sum of discounted FCFs
- **EVA approach**: Book value of invested capital + PV of all future EVAs = Enterprise Value (the PV of future EVAs alone = [[financial-metrics|MVA]])

Both methods give the same enterprise value when applied consistently. EVA is more useful for *management decisions*; DCF is more useful for *external valuation and M&A*.

---

## Terminal Value

Terminal value typically represents 60–80% of total DCF value — it is the most sensitive assumption in the model.

Two methods:

### Gordon Growth Model (Perpetuity)
**Terminal Value = FCF_{n+1} / (WACC − g)**

Where **g** = long-term sustainable growth rate. Rules of thumb:
- **g** should not exceed long-term nominal GDP growth (typically 2–3% for mature economies)
- **g** must be less than WACC (otherwise the formula breaks)
- A higher **g** dramatically increases terminal value — always [[scenario-and-sensitivity-analysis|sensitivity-test]] this assumption

### Exit Multiple Method
**Terminal Value = EBITDA_{n} × EV/EBITDA multiple**

Based on current sector trading multiples. Cross-check with the Gordon Growth Model: if the implied growth rate from the multiple seems unrealistic, revisit.

---

## DCF Sensitivity — Key Assumptions

| Assumption | Impact on Valuation | Stress Test |
|---|---|---|
| Revenue growth rate | High — directly drives FCF | +/−1–2 percentage points |
| EBIT margin | High — affects NOPAT and FCF | +/−1–3 percentage points |
| WACC | Very high — affects *every* year of discounting | +/−0.5–1% (e.g. 8% vs 9% vs 10%) |
| Terminal growth rate (g) | Extreme — 60–80% of value is terminal | +/−0.5% (e.g. 2% vs 2.5% vs 3%) |
| Capex intensity | Medium — drives free cash flow conversion | High vs low capex scenario |
| NWC improvement | Medium — one-time and recurring cash effect | WCM scenario: −10 / −20 days CCC |

Always present DCF results as a range, not a point estimate. See [[scenario-and-sensitivity-analysis]] for methodology.

---

## Enterprise Value to Equity Value Bridge

DCF produces **Enterprise Value** (value of the whole business). To get **Equity Value**:

**Equity Value = Enterprise Value − Net Debt + Non-operating Assets**

Where:
- **Net Debt** = financial debt − cash and cash equivalents
- **Non-operating Assets** = investments, pension surplus, other non-core assets

Equity Value per share = Equity Value / Number of shares outstanding (for listed companies)

---

## DCF vs EVA vs Multiples — When to Use Each

| Method | Best Used For | Limitation |
|---|---|---|
| **DCF** | M&A valuation, strategic investment decisions, full business valuation | Highly sensitive to terminal value; requires reliable long-term forecasts |
| **EVA** | Internal management, annual performance review, bonus systems | Requires accounting adjustments; less intuitive for external parties |
| **Multiples (EV/EBITDA, P/E)** | Quick benchmarking, market-relative valuation, sanity check | Implicitly assumes peers are correctly valued; ignores individual risk profile |
| **NPV/IRR** | Project-level investment decisions | Requires well-defined incremental cash flows |

In practice: use DCF as the primary method, multiples as a cross-check, and EVA for ongoing management.

---

## DCF in the VBC Cycle

DCF integrates into the VBC management cycle at two points:

1. **Investment decisions** ([[value-based-budgeting|value-based budgeting]]): every major investment is evaluated using DCF; approved only if NPV > 0 (i.e. ROIC > WACC over the forecast period)
2. **Strategic planning**: the enterprise DCF is the long-form expression of the value creation strategy; a rising DCF value over time confirms that the VBC programme is working

---

## Common Pitfalls

- **Circular WACC**: capital structure affects WACC, which affects value, which affects capital structure — use an iterative model or APV approach
- **Optimism bias**: management forecasts tend to be too optimistic on revenue growth and margins; always triangulate with [[competitive-benchmarking|benchmarks]] and [[scenario-and-sensitivity-analysis|scenarios]]
- **Double-counting**: if NWC improvement is modelled in both FCF and the terminal value, cash is counted twice
- **Ignoring integration risk**: in M&A DCF, synergies are often overestimated and integration costs underestimated
- **False precision**: a DCF showing "€1,234.7M value" implies accuracy that the underlying assumptions do not support — always present as a range

---

## Related Pages

- [[wacc]]
- [[economic-value-added]]
- [[financial-metrics]]
- [[scenario-and-sensitivity-analysis]]
- [[value-based-budgeting]]
- [[capital-allocation]]
- [[working-capital-management]]
- [[dupont-analysis]]
- [[competitive-benchmarking]]
- [[business-overview-and-model]]
- [[company-valuation-overview]]
- [[valuation-multiples]]
- [[full-vs-partial-sale]]
- [[valuation-guide-2026]]
