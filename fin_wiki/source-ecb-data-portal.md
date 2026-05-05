# ECB Data Portal (formerly Statistical Data Warehouse)

**Summary**: The European Central Bank's free data portal provides authoritative EU and euro area statistics — interest rates, inflation, exchange rates, credit, banking data, and macro indicators — essential for any WACC calculation or macro scenario analysis involving European companies.

**Sources**: Web research — data.ecb.europa.eu, April 2026.

**Last updated**: 2026-04-16

---

## What It Is

The ECB Data Portal (data.ecb.europa.eu) is the official data publication platform of the European Central Bank. It provides access to all ECB statistics, covering monetary policy, financial markets, banking, payments, and macro indicators for the euro area and EU member states.

**Update frequency**: Varies by series — daily (rates, exchange rates), monthly (credit, banking), quarterly (GDP components), annual (structural data).

**Access**: Fully free, no login required. Data downloadable via browser, CSV, or SDMX API.

**URL**: data.ecb.europa.eu (newer interface) / sdw.ecb.europa.eu (legacy SDW, still accessible)

---

## Key Data Categories

### Interest Rates — Critical for WACC

| Dataset | Key Series | VBC Use |
|---|---|---|
| **ECB Key Policy Rates** | Deposit facility rate, MRO rate, marginal lending rate | Risk-free rate benchmark; WACC floor |
| **Euro area government bond yields** | 10-year yields by country (Germany, Netherlands, France, Italy, Spain) | Risk-free rate for EUR-denominated DCF |
| **EURIBOR rates** | 1M, 3M, 6M, 12M interbank rates | Cost of debt reference for floating-rate debt |
| **Corporate bond yields by rating** | Investment grade and high yield spreads | Cost of debt by credit rating |
| **IRS1 — Interest Rate Statistics** | Bank lending rates to NFCs and households by country | Actual borrowing cost for SMEs/midcaps |

**Practical use**: for a Netherlands-based company, the German Bund 10-year yield is the standard risk-free rate in EUR. Combine with Damodaran's ERP to get the CAPM cost of equity.

### Inflation and Prices

| Dataset | Key Series | VBC Use |
|---|---|---|
| **HICP** | Headline and core inflation by country and euro area | Macro scenario input; real vs. nominal growth |
| **PPI — Producer Price Index** | Industrial producer prices by sector | Input cost inflation for margin assumptions |
| **Property prices** | Residential and commercial price indices | Real estate asset valuation context |

### Credit and Banking — Key for Financial Analysis

| Dataset | Key Series | VBC Use |
|---|---|---|
| **MFI Balance Sheet Items (BSI)** | Bank loans by sector, maturity, and country | Credit availability context |
| **MFI Interest Rates** | Lending and deposit rates by loan type and country | Cost of debt benchmarks for specific loan types |
| **Financial accounts** | Sectoral balance sheets — households, corporates, government | Economy-wide leverage and balance sheet context |
| **Consolidated Banking Data (CBD)** | Capital ratios, NPL ratios, profitability — by country | Banking sector health context |

### Exchange Rates

| Dataset | Key Series | VBC Use |
|---|---|---|
| **Daily EUR exchange rates** | EUR/USD, EUR/GBP, EUR/CHF, EUR/JPY, 40+ pairs | Currency risk in cross-border valuation |
| **Effective exchange rate indices** | Nominal and real EER — euro area | Macro competitiveness context |

### Macro and Structural Indicators

| Dataset | Key Series | VBC Use |
|---|---|---|
| **GDP and components** | GDP growth, consumption, investment, trade — quarterly | Terminal growth rate context; economic cycle |
| **Employment and labour costs** | Unemployment, unit labour costs by country | Cost structure and labour market context |
| **External sector** | Current account, capital account, FDI flows | International exposure analysis |
| **Supervisory data (SSM)** | CET1 ratios, leverage ratios for significant banks | Banking sector benchmarks |

---

## How to Navigate the Portal

1. Go to **data.ecb.europa.eu**
2. Use **Data Categories** to browse by theme (Interest Rates, Prices, Banking, etc.)
3. Or use the **Search** bar with a series code (e.g. "IRS1" for interest rate statistics)
4. Select the series → choose date range → download as CSV or Excel
5. For bulk downloads or automated updates, use the **SDMX API** (well-documented, free)

**Useful direct paths:**
- Key interest rates: Data Categories → Monetary Policy → Key ECB Interest Rates
- Government bond yields: Data Categories → Financial Markets → Government Bond Yields
- Bank lending rates: Data Categories → Money and Credit → MFI Interest Rates

---

## Practical Applications

### WACC Calibration
- **Risk-free rate (EUR)**: use the German 10-year Bund yield from the ECB portal — the euro area's benchmark risk-free rate
- **Credit spread**: use IRS1 lending rate minus EURIBOR — gives a market-based cost of debt for the specific lending segment
- **Inflation assumption**: use HICP trend for nominal vs. real growth rate decisions in [[dcf-valuation|DCF]]

### Scenario Analysis
- **Rate stress test**: the ECB portal shows historical rate cycles back to 1999; use to build a "rate shock" scenario for [[scenario-and-sensitivity-analysis|sensitivity analysis]]
- **Credit cycle**: BSI data shows credit growth/contraction — early warning for working capital deterioration in customers

### Macro Context
- **GDP growth**: quarterly GDP gives the terminal growth rate ceiling — no company can sustainably grow faster than the economy long-term
- **Country risk**: compare bond yield spreads across EU countries to assess country-specific risk premia

---

## Limitations

- **Euro area focus**: predominantly euro area data; limited data for non-EU countries (use [[source-bis]] for global)
- **Company-level data**: no company financials — macro and aggregate only
- **Lag**: most monthly series published 3–6 weeks after reference month; quarterly series lag by ~60–90 days
- **Historical depth**: many series start from 1999 (euro introduction); limited pre-euro data

---

## Related Pages

- [[wacc]]
- [[dcf-valuation]]
- [[scenario-and-sensitivity-analysis]]
- [[source-bis]]
- [[source-fred]]
- [[source-damodaran-online]]
- [[finance-data-sources]]
