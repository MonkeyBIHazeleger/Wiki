# Damodaran Online (NYU)

**Summary**: The single most comprehensive free source for valuation inputs — Aswath Damodaran's NYU website provides annually updated datasets on betas, equity risk premiums, country risk, WACC by sector, valuation multiples, and working capital norms for thousands of companies across global markets.

**Sources**: Web research — pages.stern.nyu.edu/~adamodar/, April 2026.

**Last updated**: 2026-04-16

---

## What It Is

Aswath Damodaran is Professor of Finance at the Stern School of Business, New York University. His website is the gold standard free resource for valuation inputs. It aggregates data from thousands of listed companies across the US, Europe, Japan, Australia/NZ/Canada, emerging markets (including China and India), and global markets.

**Update frequency**: Once per year, at the start of the year. Reflects trailing 12-month data through Q3 of the prior year.

**Access**: Fully free, no login required. All datasets downloadable as Excel files.

**URL**: pages.stern.nyu.edu/~adamodar/

---

## Dataset Catalogue

### WACC and Cost of Capital

| Dataset | What It Contains | VBC Use |
|---|---|---|
| **Costs of Capital by Industry Sector** | Cost of equity, cost of debt, debt ratios, WACC — by sector across all geographies | Directly calibrate [[wacc\|WACC]] for a company by finding its sector peer group |
| **Levered and Unlevered Betas by Industry** | Beta by sector, levered and unlevered, for US / Europe / Japan / EM / Global | Re-lever to target capital structure for CAPM |
| **Total Beta by Industry Sector** | Adjusted for total risk (not just market risk) — relevant for private companies | Use for private company cost of equity where owner is not diversified |
| **Implied Equity Risk Premiums** | ERP derived from current market valuations (dividend discount model) | Updated view of what the market currently prices as ERP |
| **Risk Premiums for Other Markets** | Country-specific ERPs based on Moody's credit ratings and CDS spreads | Add country risk premium when valuing non-US companies |
| **Historical Returns on Stocks, Bonds, Bills** | Annual returns 1928 to present for US | Long-run ERP calibration; historical context |
| **Ratings, Spreads and Interest Coverage** | S&P rating classes with default spreads and interest coverage ratios | Estimate cost of debt from coverage ratio when market data unavailable |

### Valuation Multiples

| Dataset | What It Contains | VBC Use |
|---|---|---|
| **EV/EBIT and EV/EBITDA Multiples** | Enterprise value multiples by sector | Sector benchmarks for [[valuation-multiples\|multiple-based valuation]] |
| **PE Ratios, PEG Ratios** | Price/earnings and price/earnings-to-growth by sector with analyst growth estimates | Equity valuation cross-check |
| **Price and EV to Book Ratios** | Price/book and EV/invested capital with ROE — by sector | Identify sectors where intangibles drive premium |
| **Price and EV to Sales** | Revenue multiples with margin data — by sector | SaaS and high-growth valuation context |
| **Multiples by Market Cap Class** | Same multiples stratified by firm size | Small/midcap premium or discount context |
| **Multiples by Country** | PE, P/Book, P/Sales, EV multiples per country | Cross-border valuation; country-level context |

### Working Capital and Capital Structure

| Dataset | What It Contains | VBC Use |
|---|---|---|
| **Working Capital Requirements by Industry** | Inventory, receivables, payables, NWC as % of revenue by sector | Benchmark [[cash-conversion-cycle\|CCC]] and [[working-capital-management\|NWC norms]] by industry |
| **Capital Expenditures, Depreciation, Reinvestment Rate** | Capex and D&A as % of revenue and operating income by sector | FCF conversion benchmarks for [[dcf-valuation\|DCF]] |
| **Debt Ratio Trade Off Variables** | Debt ratios, tax benefits, operating risk, fixed assets — by sector | Capital structure benchmarking |
| **Operating and Net Margins by Industry** | Gross, pre-tax, net margin by sector | Benchmarking operating performance |
| **Financing Flows by Sector** | Dividends, buybacks, equity issuance, debt flows — by sector | Capital return policy analysis |

### Growth and Profitability

| Dataset | What It Contains | VBC Use |
|---|---|---|
| **EVA and Equity EVA by Industry** | EVA (spread of ROIC over WACC) by sector | Benchmark whether your company's EVA is competitive |
| **Fundamental Growth Rate in EPS** | Sustainable EPS growth (ROE × retention ratio) by sector | Terminal growth rate calibration in [[dcf-valuation\|DCF]] |
| **Historical Growth Rate in Earnings** | 5-year historical earnings and revenue growth by sector | Sanity-check management projections |
| **Return on Equity Decomposition** | ROE broken into capital returns and leverage — by sector | [[dupont-analysis\|DuPont]] benchmarking |

### Tax and Regulatory

| Dataset | What It Contains | VBC Use |
|---|---|---|
| **Marginal Tax Rate by Country** | Corporate tax rates from KPMG survey | Tax rate assumption in WACC and NOPAT |
| **Effective Tax Rate by Industry** | Average effective rates for profitable firms — by sector | More realistic than statutory rate |

### Macro Data

| Dataset | What It Contains | VBC Use |
|---|---|---|
| **Macro Economic Data for Debt Design** | Annual interest rates, inflation, GNP growth, USD index 1981–present | Historical rate environment context |
| **Duration, Cyclicality, Inflation Measures** | Sector sensitivity to interest rates, GNP, inflation | Macro scenario analysis inputs |

---

## How to Use for WACC Calculation

Step-by-step using Damodaran data:

1. **Find sector**: identify your company's primary sector from the sector list
2. **Unlevered beta**: download the beta dataset; take the unlevered beta for your sector
3. **Re-lever**: apply the Hamada equation: βL = βU × (1 + (1−T) × D/E) using your target D/E ratio
4. **Risk-free rate**: use the current 10-year government bond yield for your currency (ECB for EUR, see [[source-ecb-data-portal]])
5. **ERP**: use the implied ERP from Damodaran's annual update, plus country risk premium if non-US
6. **Cost of equity**: Re = Rf + βL × ERP
7. **Cost of debt**: use the ratings/spreads table — find coverage ratio bracket → read off default spread → add to Rf
8. **WACC**: combine using target D/E weights

This produces a market-consistent WACC directly comparable to published benchmarks. See [[wacc]] for the full formula.

---

## Limitations

- Data covers listed companies only — not directly applicable to very small private companies without adjustment
- Updated once per year — can lag market conditions (particularly relevant when rates move sharply)
- US-centric by default; European data available but less granular than US
- Sector classifications do not always map cleanly to specific company activities
- Historical returns reflect US capital markets — apply judgment for other geographies

---

## Related Pages

- [[wacc]]
- [[dcf-valuation]]
- [[dupont-analysis]]
- [[valuation-multiples]]
- [[competitive-benchmarking]]
- [[working-capital-management]]
- [[economic-value-added]]
- [[finance-data-sources]]
