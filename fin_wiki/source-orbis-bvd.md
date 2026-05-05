# Orbis — Bureau van Dijk (Moody's Analytics)

**Summary**: Orbis is the world's most comprehensive database of private company financial information — covering 625+ million companies globally, with standardised financials, ownership structures, and peer comparison tools; it is the primary source for benchmarking private and midcap European companies.

**Sources**: Web research — moodys.com/orbis, April 2026.

**Last updated**: 2026-04-16

---

## What It Is

Orbis is produced by Bureau van Dijk, acquired by Moody's Analytics in 2017. It aggregates financial data from 170+ local sources (company registers, credit bureaus, annual filings, stock exchanges) and standardises it into a comparable format across countries.

**Coverage**: 625+ million companies across all countries.

**Access**: Subscription required. However, **many university libraries and some public libraries provide free access** — check your institution. In the Netherlands, access is available via major Dutch universities (UvA, Erasmus, TU Delft, etc.).

**URL**: moodys.com/orbis | bvdinfo.com

---

## Why Orbis Is Critical for VBC Analysis

Most VBC work involves **private companies** — the bulk of the Dutch and European midcap market. These companies are not on Bloomberg, Capital IQ, or Macrotrends. Orbis is the primary source for:

1. **Peer benchmarking**: find comparable private companies by sector, size, geography, and financial profile
2. **CCC benchmarking**: compute DSO, DIO, DPO from raw balance sheet data for private peers
3. **ROIC comparison**: calculate ROIC for private peers using standardised NOPAT and invested capital
4. **Ownership analysis**: trace ownership structures and beneficial owners
5. **Credit assessment**: Moody's financial strength indicators and credit scores

---

## Key Data Available per Company

### Financial Statements (Standardised)

| Data Type               | Detail                                                    | Years Available         |
| ----------------------- | --------------------------------------------------------- | ----------------------- |
| **Income Statement**    | Revenue, COGS, EBIT, EBITDA, net income                   | Up to 10 years          |
| **Balance Sheet**       | Assets, equity, debt, receivables, inventory, payables    | Up to 10 years          |
| **Cash Flow Statement** | Operating, investing, financing CF                        | Where available         |
| **Key Ratios**          | Pre-calculated: margins, ROE, ROA, debt/equity, liquidity | Derived from financials |

**Standardised format**: Orbis normalises financial statements across different national accounting standards — making Dutch GAAP, German HGB, French PCG, and IFRS companies directly comparable. This is the core analytical value.

### Company Reference Data

- Legal name, registration number, address, website
- NACE/SIC industry codes
- Company type (listed, private, subsidiary, etc.)
- Number of employees and revenue range
- Date of incorporation

### Ownership and Group Structure

- Shareholders and percentage holdings
- Ultimate Beneficial Owner (UBO) — critical for AML / KYC
- Subsidiary tree — parent, sister companies, subsidiaries
- Global Ultimate Owner (GUO)

**Use in M&A**: understanding the ownership structure of a target and its group context is essential early in [[ma-process|M&A process]] preparation.

### Financial Strength Indicators

Moody's integrates credit scoring:
- **Orbis Score**: proprietary creditworthiness indicator
- **Failure Score**: probability of default within 12 months
- **Financial strength ratings**: comparable to credit ratings for non-rated companies

---

## Country-Specific Products

Bureau van Dijk also offers dedicated national databases with deeper local data:

| Product     | Country      | Special Features                                           |
| ----------- | ------------ | ---------------------------------------------------------- |
| **REACH**   | Netherlands  | Full Dutch Chamber of Commerce (KvK) data; annual accounts |
| **FAME**    | UK           | Full Companies House filings; directors; charges           |
| **AIDA**    | Italy        | Full Italian company register                              |
| **DIANE**   | France       | Full French company data                                   |
| **Amadeus** | Pan-European | 21 million European companies in one database              |

**For Dutch analysis**: REACH (Orbis for the Netherlands) is the most detailed source for Dutch private companies, drawing directly from the KvK register. Often available through Dutch university library access.

---

## Peer Benchmarking Workflow

To benchmark a Dutch midcap against peers using Orbis:

1. **Define peer criteria**: NACE code, country, revenue range (e.g. €50M–€500M), ownership type (private)
2. **Run search**: Orbis's search filters allow multi-criteria screening
3. **Export financials**: select target metrics for all peers → export to Excel
4. **Calculate benchmarks**: compute DSO, DIO, DPO, ROIC, EBIT margin for each peer
5. **Build comparison table**: see [[competitive-benchmarking]] for the output format

**Working capital benchmarking** is particularly powerful — Orbis provides the raw balance sheet data (receivables, inventory, payables) needed to calculate CCC for private peers that do not publish detailed annual reports.

---

## Limitations

| Limitation                                                      | Workaround                                                                       |
| --------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| **Subscription required**                                       | Use university library access; or [[source-macrotrends]] for listed peers        |
| **Data completeness varies**                                    | Small companies often file abbreviated accounts; larger companies have full data |
| **Lag**: annual accounts often filed 6–12 months after year-end | Cross-check with more recent management information where available              |
| **No narrative context**                                        | Financial data only — combine with annual report reading for strategic context   |
| **IFRS 16 consistency**                                         | Check whether lease data is included or excluded consistently across peers       |

---

## Related Pages

- [[competitive-benchmarking]]
- [[working-capital-management]]
- [[cash-conversion-cycle]]
- [[dupont-analysis]]
- [[due-diligence]]
- [[ma-process]]
- [[source-macrotrends]]
- [[source-lseg-refinitiv]]
- [[finance-data-sources]]
