# WACC (Weighted Average Cost of Capital)

**Summary**: WACC is the blended cost of all capital — both debt and equity — that a company must earn on its investments to maintain its value; it is the hurdle rate at the heart of EVA and VBC.

**Sources**: Value Based Controlling_ een diepgaand rapport.pdf; `valuation-guide-2026.md`

**Last updated**: 2026-04-14

---

## Definition

WACC (Weighted Average Cost of Capital) is the minimum return a company must earn on its invested capital to satisfy all its capital providers — both lenders (debt) and shareholders (equity).

**WACC = (E/V × Re) + (D/V × Rd × (1 – tax rate))**

Where:
- **E** = market value of equity
- **D** = market value of debt
- **V** = E + D (total capital)
- **Re** = cost of equity (e.g., via CAPM)
- **Rd** = cost of debt (interest rate)
- **Tax rate** = corporate tax rate (interest is tax-deductible)

## Role in VBC

WACC is the **hurdle rate** in [[value-based-controlling]]:
- A project creates value only if its return > WACC
- [[economic-value-added]] uses WACC directly: EVA = NOPAT – (WACC × Invested Capital)
- Investment decisions are assessed by comparing expected return to WACC

The fundamental insight of VBC: **accounting profit is not enough**. A company must earn above WACC to truly add value.

## Components

### Cost of Equity (Re)
The return shareholders expect for bearing equity risk. Estimated via **CAPM (Capital Asset Pricing Model)**:

**Re = Rf + β × (Rm − Rf)**

Where:
- **Rf** = risk-free rate (typically 10-year government bond yield — e.g. German Bund for EU)
- **β (beta)** = sensitivity of the company's returns to the broader market; measures systematic risk
  - β = 1.0: moves with the market
  - β > 1.0: more volatile than market (e.g. tech, growth stocks) → higher Re
  - β < 1.0: less volatile (e.g. utilities, regulated assets) → lower Re
- **(Rm − Rf)** = equity risk premium (ERP) — the extra return investors demand for holding equities over risk-free assets; typically 4–6% for developed markets

**Unlevered vs. levered beta**: public betas reflect a company's actual capital structure (levered). To compare across companies with different leverage, beta must be unlevered (strip out financial risk) and then re-levered for the target capital structure using the Hamada equation.

**For private companies**: use the beta of a peer group of listed companies, unlevered, then re-lever for the target's capital structure. Add a **size premium** (small companies are less liquid and carry more risk — typically +1–4% for SMEs) and optionally a **company-specific risk premium** for concentration, key person risk, or limited track record.

### Cost of Debt (Rd)
The effective interest rate on the company's debt. Tax-adjusted because interest payments are deductible.

### Capital Structure Weights
The proportions of debt and equity in the total capital structure. These change over time and can be optimised.

## WACC in Investment Decisions

| Investment scenario | Decision rule |
|---|---|
| Expected return > WACC | Creates value — invest |
| Expected return = WACC | Neutral — breaks even on value |
| Expected return < WACC | Destroys value — reject |

This logic applies to both project evaluation (NPV / IRR) and to assessing business unit performance.

## ESG and WACC

An emerging development: sustainability risks can be reflected in WACC. For example:
- CO₂ liabilities raise the risk premium → higher WACC
- Strong ESG credentials may lower the cost of debt (green bonds, sustainability-linked loans)

See [[esg-and-value]] for more.

## Pitfalls

- WACC is derived from market data and assumptions — small changes in inputs (especially equity risk premium or beta) can significantly shift the result
- Using a single WACC across all business units ignores different risk profiles; business unit-specific WACCs are more accurate
- WACC is backward-looking in practice; forward-looking estimates require judgment

## WACC and APV — When WACC Breaks Down

WACC assumes a **constant** debt/equity ratio throughout the forecast period — the weights E/V and D/V stay fixed. This works well for stable, mature businesses.

When capital structure changes significantly (e.g. a leveraged buyout where debt is rapidly repaid, or a growth company taking on debt for the first time), WACC becomes unstable. In those cases, use **APV (Adjusted Present Value)** instead:

**APV = Unlevered NPV + PV of tax shields − PV of distress costs**

See [[dcf-valuation]] for full APV methodology.

## WACC in M&A Transactions

In M&A, WACC appears in three distinct roles:

| Role | Description |
|---|---|
| **Buyer's hurdle rate** | The minimum ROIC the acquired business must earn to justify the price paid |
| **DCF discount rate** | Used to discount the target's future FCFs to present value |
| **Synergy discount rate** | Synergy cash flows are often discounted at a higher rate than base business (higher uncertainty) |

For a transaction to create value: **ROIC of acquired business (post-synergies) > Buyer's WACC**. If this condition is not met, the acquisition destroys value regardless of accounting profit. See [[full-vs-partial-sale]] and [[dcf-valuation]].

## Related Pages

- [[economic-value-added]]
- [[value-based-controlling]]
- [[financial-metrics]]
- [[esg-and-value]]
- [[dcf-valuation]]
- [[company-valuation-overview]]
- [[full-vs-partial-sale]]
- [[capital-allocation]]
- [[competitive-benchmarking]]
- [[value-based-controlling-rapport]]
- [[valuation-guide-2026]]
