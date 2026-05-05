# FRED — Federal Reserve Economic Data (St. Louis Fed)

**Summary**: FRED is the Federal Reserve Bank of St. Louis's free economic data platform — over 800,000 data series from 100+ sources, covering US and international macro indicators, interest rates, credit spreads, and financial conditions; it is the most comprehensive free macro database available.

**Sources**: Web research — fred.stlouisfed.org, April 2026.

**Last updated**: 2026-04-16

---

## What It Is

FRED (Federal Reserve Economic Data) is maintained by the Federal Reserve Bank of St. Louis. It aggregates data from the Federal Reserve, BLS, BEA, Census Bureau, IMF, World Bank, OECD, ECB, and dozens of other sources — all in one searchable, charting-enabled interface.

**Scale**: 800,000+ time series from 100+ sources.

**Update frequency**: Varies — daily (financial market data), monthly (inflation, employment), quarterly (GDP, national accounts).

**Access**: Fully free, no login required. Full data download in Excel, CSV, JSON. API available (free, requires free API key).

**URL**: fred.stlouisfed.org

---

## Key Data Categories

### Interest Rates and Monetary Policy

| Series | Code | VBC Use |
|---|---|---|
| **Federal Funds Rate (effective)** | FEDFUNDS | US monetary policy rate; risk-free floor context |
| **10-Year US Treasury Yield** | DGS10 | Standard US risk-free rate for USD WACC |
| **30-Year US Treasury Yield** | DGS30 | Long-duration risk-free rate |
| **SOFR (Secured Overnight Financing Rate)** | SOFR | Replaces LIBOR as benchmark floating rate |
| **Real interest rates (TIPS)** | DFII10 | Real risk-free rate; nominal vs. real DCF |
| **ECB Deposit Facility Rate** | ECBDFR | EU monetary policy context (sourced from ECB) |

### Credit Spreads — Critical for Cost of Debt

| Series | Code | VBC Use |
|---|---|---|
| **ICE BofA US Corporate Bond Spreads (IG)** | BAMLC0A0CM | Investment grade spread over treasury — cost of debt input |
| **ICE BofA US High Yield Spread** | BAMLH0A0HYM2 | HY spread; cost of debt for leveraged companies |
| **ICE BofA EUR Corporate Spreads (IG)** | BAMLHE00EHY0CM | EUR investment grade spread — EU company cost of debt |
| **ICE BofA EUR High Yield Spread** | BAMLHE00EHY0CM | EUR HY spread |
| **TED Spread** | TEDRATE | Interbank lending stress indicator |

**How to use credit spreads for WACC**: WACC cost of debt = Risk-free rate + Credit spread (from FRED) + Liquidity premium for private company. More precise than using a single benchmark lending rate.

### Inflation

| Series | VBC Use |
|---|---|
| CPI (headline and core) | Nominal vs. real growth assumption in DCF terminal value |
| PCE (Personal Consumption Expenditures) | Fed's preferred inflation measure |
| PPI (Producer Price Index) | Input cost inflation; margin pressure indicator |
| Breakeven inflation rates (5yr, 10yr) | Market-implied long-run inflation expectation |

**Practical use**: use the 5-year or 10-year breakeven inflation rate (from TIPS market) as the inflation assumption embedded in your DCF terminal growth rate. This is more forward-looking than trailing CPI.

### GDP and Economic Activity

| Series | VBC Use |
|---|---|
| US Real GDP (quarterly) | Economic cycle context; terminal growth ceiling |
| US GDP growth rate | YoY and QoQ growth |
| US Industrial Production Index | Manufacturing sector activity |
| ISM Manufacturing / Services PMI | Leading economic indicator |
| Retail Sales | Consumer spending trend |

### Employment and Labour

| Series | VBC Use |
|---|---|
| Unemployment rate (U3) | Business cycle indicator |
| Non-farm payrolls | Employment health |
| Average hourly earnings | Labour cost inflation |
| Job openings (JOLTS) | Labour market tightness; wage pressure |

### Financial Conditions

| Series | VBC Use |
|---|---|
| **Chicago Fed National Financial Conditions Index (NFCI)** | Composite measure of credit, risk, and leverage conditions — negative = accommodative | Macro risk environment |
| **St. Louis Fed Financial Stress Index (STLFSI)** | Financial market stress | Tail risk assessment |
| Loan Officer Survey (SLOOS) | Bank lending standards tightening/loosening | Credit availability for WCM analysis |
| Commercial and Industrial Loans | Bank credit to businesses | Capital availability context |

### International Data

FRED aggregates data from IMF, World Bank, OECD, ECB, and many national statistical agencies — making it a one-stop shop for international macro:
- GDP by country (World Bank)
- Inflation by country
- Exchange rates (daily)
- Central bank policy rates (40+ countries)
- Debt-to-GDP by country

---

## FRED API

For analytical workflows that require automated data retrieval:

- **API endpoint**: api.stlouisfed.org
- **Free API key**: register at fred.stlouisfed.org/docs/api
- **Python**: `fredapi` library (pip install fredapi)
- **R**: `fredr` package
- **Excel**: FRED Excel add-in available

This enables automated WACC and macro assumption updates in financial models linked to live FRED data. See [[data-and-bi]] for integration with Power BI.

---

## FRED vs. ECB Data Portal — When to Use Each

| Need | FRED | ECB Data Portal |
|---|---|---|
| USD risk-free rate | FRED — directly | — |
| EUR risk-free rate | FRED (sources from ECB) | ECB — authoritative primary source |
| US credit spreads | FRED — comprehensive | — |
| EUR credit spreads | FRED has ICE BofA EUR series | ECB has some series |
| EU bank lending rates | ECB | — |
| Global macro (GDP, inflation, trade) | FRED — most comprehensive | ECB — euro area focus |
| Historical depth (pre-1999) | FRED — often back to 1950s+ | ECB — limited pre-1999 |

In practice: use FRED as the primary macro data hub; cross-check EU-specific rates against [[source-ecb-data-portal]] when precision matters.

---

## Limitations

- **US-centric for financial market data**: credit spreads, Fed rates, and employment are US; international macro is aggregated from other sources
- **No company-level data**: macro and aggregate only
- **Interface**: powerful but requires knowing what to search for — less guided than consumer tools

---

## Related Pages

- [[source-ecb-data-portal]]
- [[source-bis]]
- [[source-damodaran-online]]
- [[wacc]]
- [[dcf-valuation]]
- [[scenario-and-sensitivity-analysis]]
- [[data-and-bi]]
- [[finance-data-sources]]
