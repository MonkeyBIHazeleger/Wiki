# Bank for International Settlements (BIS)

**Summary**: The BIS is the world's oldest international financial institution (est. 1930), providing the most authoritative global datasets on international banking, credit, debt securities, derivatives, and financial stability — essential for cross-border analysis and understanding macro financial conditions.

**Sources**: Web research — bis.org, data.bis.org, April 2026.

**Last updated**: 2026-04-16

---

## What It Is

The Bank for International Settlements (BIS) is headquartered in Basel, Switzerland. It serves as the "central banks' bank" — it holds deposits from and facilitates cooperation between the world's central banks. Beyond its operational role, the BIS is one of the world's most important producers of financial statistics and monetary economics research.

**Update frequency**: Varies — quarterly (banking statistics), semi-annual (OTC derivatives), annual (debt securities).

**Access**: Fully free. Data portal at data.bis.org contains ~18,000 series. Research papers (BIS Working Papers, BIS Quarterly Review) freely downloadable.

**URL**: bis.org / data.bis.org

---

## Key Statistical Databases

### International Banking Statistics (IBS) — Core Dataset

The most widely used BIS dataset. Tracks cross-border bank lending and positions:

| Statistics Type | What It Covers | VBC Use |
|---|---|---|
| **Locational Banking Statistics (LBS)** | Cross-border bank claims and liabilities by country and currency | Global credit availability; funding cost context |
| **Consolidated Banking Statistics (CBS)** | Ultimate risk exposure of internationally active banks by nationality | Banking sector risk assessment |
| **Global Liquidity Indicators** | Cross-border credit to non-bank borrowers in foreign currencies | Early warning of credit tightening |

**Practical use**: when a company has significant cross-border exposure (subsidiaries, foreign customers, foreign debt), IBS data shows whether credit conditions are tightening in specific markets — relevant to [[working-capital-management|WCM]] (customers paying slower) and [[wacc|WACC]] (cost of foreign borrowing).

### Debt Securities Statistics

| Dataset | What It Covers | VBC Use |
|---|---|---|
| **International debt securities** | Issuance and outstanding amounts by country, currency, sector, and maturity | Bond market context; corporate funding conditions |
| **Domestic debt securities** | Local currency issuance by country | Domestic capital market depth |
| **Sectoral breakdown** | Financials vs. non-financials vs. government | Corporate funding mix |

Useful for understanding the **credit spread environment** — when corporate bond issuance is expensive, WACC rises.

### Credit to the Private Non-Financial Sector

| Dataset | What It Covers | VBC Use |
|---|---|---|
| **Credit-to-GDP ratios** | Bank and total credit as % of GDP by country | Leverage cycle positioning |
| **Credit gaps** | Deviation of credit from long-run trend (Basel III buffer guide) | Early warning of credit boom/bust |
| **Debt service ratios** | Debt service as % of income — households and non-financial corporations | Corporate financial health; NWC payment risk |

**Debt service ratios** are particularly valuable for [[scenario-and-sensitivity-analysis|scenario analysis]] — rising DSRs signal financial stress across the corporate sector, which flows through to higher DSO and customer credit risk.

### BIS Effective Exchange Rate (EER) Indices

Nominal and real effective exchange rate indices for 60+ currencies — more analytically useful than bilateral rates for assessing competitiveness:
- **Nominal EER**: trade-weighted average of bilateral rates
- **Real EER**: adjusts for relative inflation — measures true price competitiveness

### Property Prices

Residential and commercial property price indices for 60+ countries, quarterly, back to the 1970s for some markets. Useful for:
- Real estate valuation context
- Asset-based valuation (NAV) for property-heavy businesses
- Macro cycle analysis (property busts precede recessions)

### OTC Derivatives Statistics

Semi-annual survey of over-the-counter derivatives market — notional amounts and gross market values by asset class (interest rate, FX, equity, credit, commodity). Useful for understanding systemic risk and hedging costs.

---

## BIS Research Publications

Beyond data, BIS publishes high-quality independent research:

| Publication | Frequency | Content |
|---|---|---|
| **BIS Quarterly Review** | Quarterly | Financial market analysis, banking system, feature articles — highly readable |
| **BIS Working Papers** | ~100/year | Academic-quality research on monetary policy, financial stability, macro |
| **Annual Economic Report** | Annual | Comprehensive review of global economy and financial system |
| **FSI (Financial Stability Institute) Insights** | Occasional | Banking regulation and supervision topics |
| **BIS Papers** | Occasional | Multi-country research projects |

**BIS Quarterly Review** is the most practically useful — written for central bankers and finance professionals, not academics. Covers credit conditions, banking system stress, market structure developments.

---

## Key Indicators for Finance Analysis

| Indicator | Where | Why It Matters |
|---|---|---|
| **Global credit-to-GDP gap** | Credit statistics | Leading indicator of financial crises |
| **Debt service ratios by country** | DSR statistics | Corporate sector financial stress early warning |
| **Cross-border USD credit to non-banks** | Global liquidity | USD funding cost; relevant for multi-currency businesses |
| **Corporate bond issuance volumes** | Debt securities | Capital market access and cost context |
| **BIS policy rates database** | BIS data portal | Central bank rate history for 40+ countries |

---

## Limitations

- **No company-level data**: all statistics are aggregate/sectoral
- **Quarterly lag**: most datasets released 6–12 weeks after reference quarter
- **Focus on macro-financial stability**: less relevant for operational or single-company analysis
- **Technical interface**: the data portal requires familiarity with statistical series codes — less user-friendly than consumer tools

---

## Related Pages

- [[source-ecb-data-portal]]
- [[source-fred]]
- [[source-damodaran-online]]
- [[wacc]]
- [[dcf-valuation]]
- [[scenario-and-sensitivity-analysis]]
- [[finance-data-sources]]
