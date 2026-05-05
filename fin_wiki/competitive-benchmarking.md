# Competitive Benchmarking

**Summary**: Competitive benchmarking is the systematic comparison of a company's financial and operational performance against selected peers — it contextualises VBC metrics (ROIC, CCC, WACC, margin), identifies performance gaps, and sets credible improvement targets.

**Sources**: General knowledge — no single source document.

**Last updated**: 2026-04-14

---

## Why Benchmarking Matters in VBC

Without external reference points, targets are arbitrary. Is a CCC of 60 days good or bad? An EBIT margin of 8% — is that excellent or mediocre? The answer depends entirely on the sector, business model, and competitive context.

Benchmarking provides:
- **Calibrated targets**: not "improve ROIC by 2%" but "close the gap to sector top quartile"
- **Credible EVA hurdles**: WACC and ROIC expectations grounded in market reality
- **Diagnostic power**: [[dupont-analysis|DuPont decomposition]] against peers reveals *where* the gap lies
- **Board communication**: investors think in relative terms — "we are at 65th percentile for CCC in our sector"

---

## Selecting the Peer Group

The peer group must be **comparable** on the dimensions that matter:

| Dimension | Ideal Match | Why |
|---|---|---|
| **Industry / sector** | Same NACE/SIC code or sub-segment | Structural margin and capital intensity norms differ |
| **Business model** | Asset-light vs asset-heavy; subscription vs transactional | Capital structure and ROIC expectations differ |
| **Geography** | Same or similar markets | Labour cost, tax regime, currency affect metrics |
| **Size** | Roughly comparable revenue/assets | Scale affects unit economics; very large peers distort |
| **Stage** | Mature vs high-growth | Growth companies sacrifice margin for growth — unfair comparison |

Typically: **5–12 peers** is sufficient. Fewer = too much noise from individual outliers. More = group becomes too heterogeneous.

---

## Key Metrics to Benchmark

### Financial Performance

| Metric | Formula | Benchmark Use |
|---|---|---|
| **ROIC** | NOPAT / Invested Capital | Core VBC metric; compare to WACC and to peers |
| **EBIT / EBITDA margin** | EBIT or EBITDA / Revenue | Profitability; normalise for D&A to remove accounting differences |
| **Revenue growth** | YoY revenue change | Volume and pricing power context |
| **Gross margin** | (Revenue − COGS) / Revenue | Pricing power and input cost efficiency |
| **Opex ratio** | Operating expenses / Revenue | Overhead efficiency |

### Working Capital

| Metric | Formula | Benchmark Use |
|---|---|---|
| **CCC** | DIO + DSO − DPO | Overall WC efficiency; sector norms vary widely |
| **DSO** | (Receivables / Revenue) × 365 | Collections efficiency; credit policy |
| **DIO** | (Inventory / COGS) × 365 | Inventory management; demand forecasting quality |
| **DPO** | (Payables / COGS) × 365 | Supplier leverage; payment terms |
| **NWC as % of revenue** | NWC / Revenue | Capital tied in operations |

See [[cash-conversion-cycle]] for sector CCC benchmarks.

### Capital Structure

| Metric | Benchmark Use |
|---|---|
| **Net Debt / EBITDA** | Leverage; financial risk |
| **WACC** | Derived from market data; compare betas to calibrate own risk premium |
| **Interest coverage** | EBIT / Interest expense; safety margin |

---

## Normalisation — The Critical Step

Raw financial data from different companies is rarely directly comparable. Always normalise for:

| Distortion | Normalisation |
|---|---|
| **D&A differences** | Use EBITDA for margin; or standardise D&A life assumptions |
| **Accounting for leases** | Use IFRS 16-adjusted figures consistently across peers |
| **Capitalisation policy** | Add back expensed R&D to capital base for R&D-intensive peers |
| **Goodwill** | Decide whether to include or exclude; be consistent |
| **Non-recurring items** | Strip out one-offs (restructuring, asset sales) from all peers equally |
| **Tax rates** | Use effective tax rate; or compare on NOPAT basis |
| **FX** | Convert to common currency at consistent rates |

Failure to normalise produces false performance gaps and misleading conclusions.

---

## Benchmarking Output — The Peer Comparison Table

| Company | ROIC | EBIT Margin | CCC (days) | NWC % Rev | Net Debt/EBITDA |
|---|---|---|---|---|---|
| **Target company** | 11% | 8% | 72 | 18% | 2.1× |
| Peer A (top quartile) | 16% | 12% | 45 | 11% | 1.4× |
| Peer B | 13% | 10% | 58 | 14% | 1.8× |
| Peer C (sector avg) | 11% | 8% | 68 | 17% | 2.2× |
| Peer D (laggard) | 8% | 6% | 90 | 22% | 3.1× |
| **Gap to top quartile** | **−5pp** | **−4pp** | **+27 days** | **+7pp** | **+0.7×** |

The table immediately shows: the target company's ROIC gap is driven by *both* margin and WC efficiency, not by capital structure.

---

## Linking Benchmarks to Improvement Targets

Benchmarking without action is overhead. The output should directly feed:

| Benchmark Finding | VBC Application |
|---|---|
| CCC 27 days above peer median | Set CCC reduction target of 15 days in 2 years; assign to WCM programme |
| EBIT margin 4pp below top quartile | Decompose via [[value-chain-analysis|value chain]] and [[activity-based-management|ABM]]; identify NVA costs |
| ROIC below WACC | EVA is negative; trigger strategic review; [[capital-allocation|capital allocation]] rethink |
| NWC % revenue above peers | [[working-capital-management|WCM]] programme priority; DSO/DIO/DPO analysis by division |
| WACC above peers | Review capital structure; assess whether higher leverage is feasible |

---

## Data Sources for Benchmarking

| Source | Content | Notes |
|---|---|---|
| **Annual reports / IFRS filings** | Full financial statements | Free; requires manual extraction and normalisation |
| [[source-lseg-refinitiv\|LSEG Refinitiv]] | Standardised financials, ratios, segment data, M&A comps | Professional subscription; see source page for access guide |
| **S&P Capital IQ / Bloomberg** | Deep financial data, M&A comps, credit | Gold standard for M&A benchmarking; paid institutional access |
| [[source-deloitte-cfo-insights\|Deloitte CFO Insights]] / [[source-mckinsey-global-institute\|McKinsey MGI]] / [[source-bcg-henderson-institute\|BCG Henderson Institute]] | Industry-specific operational benchmarks | Free; published periodically; CCC, WCM, margin norms |
| **Trade associations** | Sector KPIs (revenue per FTE, margin norms) | Often free; less granular |
| [[source-orbis-bvd\|Orbis (Bureau van Dijk / Moody's)]] | Private company financials — 625M+ companies, European focus | Subscription (often via university library); see source page |
| [[source-macrotrends\|Macrotrends]] | 10+ years historical financials for listed peers | Free; useful for trend analysis on public comparables |

See [[finance-data-sources]] for the full curated source guide and selection logic.

---

## Operational Benchmarking

Beyond financials, operational benchmarks (non-financial KPIs) can be equally informative:

| Metric | Benchmark Use |
|---|---|
| Revenue per FTE | Labour productivity |
| Inventory turns | DIO expressed as turnover multiple |
| On-time delivery % | Supply chain performance |
| Customer satisfaction (NPS) | Leading indicator of DSO risk and retention |
| R&D as % of revenue | Innovation investment intensity |

These link to [[balanced-scorecard|Balanced Scorecard]] non-financial KPIs and [[value-drivers|leading value drivers]].

---

## Related Pages

- [[dupont-analysis]]
- [[financial-metrics]]
- [[working-capital-management]]
- [[cash-conversion-cycle]]
- [[economic-value-added]]
- [[wacc]]
- [[capital-allocation]]
- [[value-chain-analysis]]
- [[scenario-and-sensitivity-analysis]]
- [[balanced-scorecard]]
- [[value-drivers]]
- [[finance-data-sources]]
