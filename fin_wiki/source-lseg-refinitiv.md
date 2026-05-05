# LSEG Workspace (formerly Refinitiv)

**Summary**: LSEG Workspace is a professional-grade financial data and analytics platform — the institutional standard for listed company financials, M&A deal comps, analyst forecasts, ESG ratings, and real-time market data; access is subscription-based but available free through many university and library institutions.

**Sources**: Web research — lseg.com, April 2026.

**Last updated**: 2026-04-16

---

## What It Is

LSEG Workspace (London Stock Exchange Group) is the successor to Refinitiv Workspace, which itself was the successor to Thomson Reuters Eikon. It is one of the two dominant professional financial data terminals (alongside Bloomberg). LSEG acquired Refinitiv from Blackstone in 2021.

**Access model**: Subscription required. **Not free for individuals.** However:
- Available at many universities and business schools via institutional license
- Available at some public libraries in the Netherlands (check with local library)
- Some institutions offer student/staff access via remote login

**Cost**: Professional licenses are expensive (several thousand EUR/year per seat). University access is typically free for affiliated students and staff.

**URL**: lseg.com/en/data-analytics/products/workspace

---

## What It Contains

LSEG Workspace is a comprehensive data platform:

### Company Financial Data

| Data Type | Coverage | Detail Level |
|---|---|---|
| **Financial statements** | 100,000+ listed companies globally | Standardised; 20+ years history |
| **Estimates and forecasts** | Analyst consensus (EPS, revenue, EBITDA) | Forward-looking; consensus + individual analysts |
| **Key ratios** | Pre-calculated ROIC, EVA, margin series | Comparable across companies |
| **Segment data** | Business unit and geographic breakdown | Where reported by company |

### M&A and Deals

| Data Type | VBC Use |
|---|---|
| **Precedent transactions** | Full deal database with transaction multiples (EV/EBITDA, EV/Revenue) |
| **Deal terms** | Purchase price, stake acquired, deal structure, earn-out details |
| **Synergy estimates** | Buyer-announced synergy targets |
| **M&A league tables** | Advisor rankings — identify who works in your sector |

For [[valuation-multiples|transaction comparable analysis]], LSEG is the most comprehensive source for deal multiples — more complete than S&P Capital IQ for European transactions.

### Credit and Fixed Income

- Corporate bond pricing (real-time and historical)
- Credit default swap spreads
- Bond issuance data
- Credit ratings (Moody's, S&P, Fitch)

**WACC use**: LSEG provides current corporate bond yields by rating and sector — the most precise source for [[wacc|cost of debt]] calibration.

### ESG Data

- ESG scores for 10,000+ companies (LSEG proprietary scoring)
- CO₂ emissions, energy intensity, water use
- Board diversity, governance scores
- Controversy tracking

**VBC use**: ESG data feeds directly into [[esg-and-value|ESG as a value driver]] analysis and [[wacc|WACC]] risk premium adjustments.

### Ownership Data

- Institutional shareholdings (13F filings, equivalent EU disclosures)
- Short interest
- Insider transactions
- Fund holdings

### Economic and Macro Data

- Datastream (part of LSEG) provides one of the longest economic time series databases — equity prices back to the 1950s, macro data back decades
- Country data, sector data, thematic indices

---

## LSEG vs. Bloomberg vs. Capital IQ

| Dimension | LSEG | Bloomberg | S&P Capital IQ |
|---|---|---|---|
| Company financials | Strong | Strong | Strong |
| M&A deal comps | Strong (esp. Europe) | Moderate | Strong (esp. US) |
| Real-time market data | Strong | Gold standard | Limited |
| Credit/fixed income | Strong | Gold standard | Moderate |
| Private company data | Limited | Limited | Strong |
| ESG data | Strong (proprietary) | Moderate | Moderate |
| Macro/economic data | Strong (Datastream) | Strong | Limited |
| Ease of use | Good | Steep learning curve | Intuitive |
| Cost | High | Very high | High |
| Free/institutional access | Universities | Rare | Some universities |

For European M&A analysis, LSEG is often preferred over Bloomberg due to better European deal coverage. For private company data, [[source-orbis-bvd|Orbis]] is superior.

---

## Accessing Through Institutions

If you are affiliated with a Dutch university or research institution:

1. Check your library's **database access page** (e.g. UvA library, Erasmus library)
2. Search for "LSEG Workspace" or "Refinitiv"
3. Most provide remote access via VPN or web login with institutional credentials
4. Common access includes: Workspace for Office (Excel add-in), web browser access

**Excel add-in (Workspace for Office)**: allows pulling live and historical LSEG data directly into Excel using formula syntax — highly useful for automated financial models.

---

## Limitations

- **Not free for individuals outside institutional access**
- **Learning curve**: LSEG Workspace has a complex interface — allow time to learn navigation
- **Private companies**: weak on private company financials — use [[source-orbis-bvd]] instead
- **Data quality**: for some smaller companies and emerging markets, data may be incomplete or have errors — always cross-check against source filings

---

## Related Pages

- [[source-orbis-bvd]]
- [[source-macrotrends]]
- [[competitive-benchmarking]]
- [[valuation-multiples]]
- [[wacc]]
- [[esg-and-value]]
- [[due-diligence]]
- [[finance-data-sources]]
