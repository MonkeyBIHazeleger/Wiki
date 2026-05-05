# DuPont Analysis

**Summary**: DuPont analysis decomposes return on equity (ROE) or return on invested capital (ROIC) into its component drivers — margin, asset turnover, and leverage — making it possible to diagnose *why* a company's returns are above or below target, and where to focus improvement efforts.

**Sources**: General knowledge — no single source document.

**Last updated**: 2026-04-14

---

## What DuPont Does

A single ROIC or ROE number tells you the result. DuPont tells you **why**. Two companies can both show ROIC of 12% but arrive there in completely different ways:

- Company A: thin margin (3%) on high turnover (4×) — a retailer model
- Company B: fat margin (20%) on low turnover (0.6×) — a luxury goods or pharma model

The decomposition matters because the **improvement path is different** in each case. Trying to improve turnover at Company B is the wrong lever; the focus should be on protecting margin.

---

## Three-Factor DuPont (ROIC)

**ROIC = Net Profit Margin × Asset Turnover**

Or more precisely:

| Factor                | Formula                    | What it measures                                       |
| --------------------- | -------------------------- | ------------------------------------------------------ |
| **NOPAT Margin**      | NOPAT / Revenue            | How much after-tax operating profit is extracted from each euro of revenue |
| **Asset Turnover**    | Revenue / Invested Capital | How efficiently the asset base generates revenue       |
| **ROIC**              | NOPAT / Invested Capital   | = NOPAT Margin × Asset Turnover                        |

**Example:**

| Company  | Revenue | NOPAT | Invested Capital | NOPAT Margin | Turnover | ROIC    |
| -------- | ------- | ----- | ---------------- | ------------ | -------- | ------- |
| Retailer | €500M   | €15M  | €100M            | 3%           | 5.0×     | **15%** |
| Pharma   | €200M   | €40M  | €267M            | 20%          | 0.75×    | **15%** |

Same ROIC, entirely different business models and improvement paths.

---

## Five-Factor DuPont (ROE)

Extending to ROE adds the **financial leverage** dimension:

**ROE = Net Profit Margin × Asset Turnover × Financial Leverage**

| Factor             | Formula                | What it measures               |
| ------------------ | ---------------------- | ------------------------------ |
| Net Profit Margin  | Net Income / Revenue   | After-tax profitability        |
| Asset Turnover     | Revenue / Total Assets | Capital efficiency             |
| Financial Leverage | Total Assets / Equity  | Degree of debt financing       |
| **ROE**            | Net Income / Equity    | = Margin × Turnover × Leverage |

A more granular five-factor version further splits margin into:
1. **Tax burden** (Net Income / Pre-tax Income)
2. **Interest burden** (Pre-tax Income / EBIT) — impact of debt cost
3. **EBIT margin** (EBIT / Revenue)
4. **Asset turnover** (Revenue / Assets)
5. **Leverage** (Assets / Equity)

This allows precise attribution: is ROE low because of tax, interest cost, operating margin, or capital structure?

---

## DuPont in a VBC Context

In [[value-based-controlling|VBC]], ROIC is more analytically useful than ROE because it excludes financing decisions and focuses on operational value creation. The DuPont decomposition links directly to the [[economic-value-added|EVA]] framework:

**EVA > 0 when ROIC > [[wacc|WACC]]**

DuPont tells you *which driver* is pulling ROIC below WACC:

| Problem                  | DuPont Signal                     | VBC Response                                                  |                                                                           |
| ------------------------ | --------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------------------- |
| Low margin               | NOPAT Margin (NOPAT / Revenue) is weak | Pricing strategy, cost reduction, [[activity-based-management | ABM]] to cut NVA costs                                               |
| Low asset turnover       | Revenue / Invested Capital is low | [[working-capital-management                                  | WCM]] (reduce NWC), divest underused assets, improve capacity utilisation |
| High leverage (ROE only) | Assets / Equity is high           | Debt reduction, [[capital-allocation                          | capital structure optimisation]]                                          |

---

## Working Capital as an Asset Turnover Lever

The most direct WCM link to DuPont:

**Asset Turnover = Revenue / (Fixed Assets + Net Working Capital)**

Reducing NWC reduces the denominator → asset turnover improves → ROIC improves — *without any change to margins*.

**Numerical example:**
- Revenue: €200M, NOPAT: €20M, Fixed Assets: €80M, NWC: €40M
- Invested Capital = €120M → ROIC = 16.7%
- After WCM: NWC cut to €20M → Invested Capital = €100M → ROIC = **20%**

This is exactly the mechanism described in [[financial-metrics|financial-metrics]] and [[cash-conversion-cycle|CCC]] pages. DuPont makes the lever visible in a single formula.

---

## DuPont vs. Competitor Benchmarking

DuPont is most powerful when used comparatively. For a given set of peers, decompose ROIC for each company and build a table:

| Company            | Margin | Turnover | ROIC  | vs. WACC           |
| ------------------ | ------ | -------- | ----- | ------------------ |
| Target company     | 8%     | 1.4×     | 11.2% | −0.8% (below WACC) |
| Best-in-class peer | 10%    | 1.4×     | 14.0% | +2.0%              |
| Sector average     | 9%     | 1.2×     | 10.8% | −1.2%              |

Conclusion: the target company's margin is the gap — not turnover. The improvement path is clear.

See [[competitive-benchmarking]] for methodology on sourcing and normalising peer data.

---

## Limitations

- **Backward-looking**: DuPont uses historical financial statements; it does not capture forward-looking growth or intangible value
- **Accounting distortions**: margin and turnover can be affected by accounting choices (depreciation, capitalisation) — EVA adjustments help correct this
- **Ignores risk**: two firms with the same ROIC but very different volatility have different EVA profiles — needs [[wacc|WACC]] to complete the picture
- **Short-term focus**: optimising turnover by cutting WC or assets can destroy long-term value if it impairs capacity or customer service

---

## Related Pages

- [[financial-metrics]]
- [[economic-value-added]]
- [[wacc]]
- [[working-capital-management]]
- [[cash-conversion-cycle]]
- [[activity-based-management]]
- [[competitive-benchmarking]]
- [[scenario-and-sensitivity-analysis]]
- [[capital-allocation]]
- [[value-drivers]]
