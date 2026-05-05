# Working Capital Management

**Summary**: WCM is the orchestration of receivables, inventory, and payables to minimise the capital tied up in operations; shorter cash conversion cycles directly reduce invested capital and raise both ROIC and EVA.

**Sources**: Executive Summary - Working capital management.pdf

**Last updated**: 2026-04-14

---

## Definition

Working Capital (WC) = Current Assets − Current Liabilities (excluding cash)

Net Working Capital (NWC) = Receivables + Inventory − Payables

WCM is the active management of these three components to optimise the balance between liquidity (operational safety) and capital efficiency (value creation). It is a direct [[value-drivers|value driver]] because NWC is part of Invested Capital in the [[economic-value-added|EVA]] formula.

## The Core Value Mechanism

**Invested Capital = Fixed Assets + Net Working Capital**

Therefore, every euro of WC reduced lowers the capital base, which flows directly into EVA:

| Effect | Direction |
|---|---|
| ↓ Working Capital | ↓ Invested Capital |
| ↓ Invested Capital | ↓ Capital charge (WACC × Capital) |
| ↓ Capital charge | ↑ EVA (if NOPAT held constant) |
| ↓ Working Capital | ↑ Free Cash Flow (cash unlocked from operations) |

**Rule of thumb:** At 8% [[wacc|WACC]], cutting €100M in WC raises EVA by €8M per year.

**Quantification:** Each 1-day reduction in the [[cash-conversion-cycle|Cash Conversion Cycle]] liberates approximately Sales/365 of capital. Example: on €200M revenue, 1 day = ~€0.55M cash freed.

## The Three Levers

### Receivables — Days Sales Outstanding (DSO)

DSO = (Receivables / Revenue) × 365

| Tool | Description | Trade-off |
|---|---|---|
| Credit policy tightening | Shorter payment terms, stricter credit checks | May constrain sales growth |
| Early payment discounts | e.g., 2% discount → 5-day DSO reduction | Discount cost vs. capital saving |
| Factoring | Sell receivables for immediate cash | Fee cost vs. avoided capital charge |
| Dynamic discounting | Fintech platforms; buyer pays early at negotiated rate | Requires system investment |
| Automated dunning / RPA | Faster collections via automation | Implementation cost |

**Benchmark:** B2B companies typically operate 30–90 days DSO by sector. Cutting 5 days on €200M revenue frees ~€2.7M cash.

### Inventory — Days Inventory Outstanding (DIO)

DIO = (Inventory / COGS) × 365

| Tool | Description | Trade-off |
|---|---|---|
| Economic Order Quantity (EOQ) | Balances ordering vs. holding costs | Requires accurate cost data |
| Just-In-Time (JIT) / Lean | Minimal buffer stock; demand-driven replenishment | Vulnerable to supply disruption |
| AI/ML demand forecasting | Reduces safety stock via better prediction | Requires data maturity |
| RFID / real-time tracking | Live inventory visibility (e.g. Zara) | Technology investment |
| Vendor-Managed Inventory (VMI) | Supplier manages replenishment | Requires trust and integration |

**Benchmark:** A move from 4× inventory turns (91 DIO) to 5× turns (73 DIO) on €100M COGS frees €5.9M in WC.

### Payables — Days Payables Outstanding (DPO)

DPO = (Payables / COGS) × 365

| Tool | Description | Trade-off |
|---|---|---|
| Term negotiation | Extend payment terms via volume leverage | Supplier may raise prices |
| Supply Chain Finance (SCF) | Bank pays supplier early; firm pays bank later | Fee cost; off-balance-sheet complexity |
| Reverse factoring | Supplier receives early payment at buyer's credit rate | Regulatory scrutiny in some markets |
| Centralised AP | Standardises and optimises payment flows | Requires ERP integration |

**Risk:** Extending DPO too aggressively strains supplier relationships and can cause supply disruption — particularly for SME suppliers. The 2008 financial crisis showed how abrupt withdrawal of trade credit can cascade through supply chains.

## The Three WCM Strategies

| Strategy | Description | Best for | Risk |
|---|---|---|---|
| **Conservative (Buffer)** | High receivables and inventory; long CCC | Startups, crisis periods, industries where stockouts are unacceptable (hospitals, utilities) | Low ROIC; high capital cost |
| **Aggressive (Lean)** | Minimal WC buffers; short or negative CCC | Large firms with market power (Amazon, Walmart, Apple, Inditex) | Stockouts; supplier strain; customer backlash |
| **Balanced (Optimised)** | Industry-median targets; dynamic seasonal adjustment | Most stable B2B/B2C environments | Requires continuous monitoring |

There is no universal optimum. The right strategy depends on industry, business model, market power, and macroeconomic conditions. Cyclical firms often shift between strategies: lean in boom times, conservative during downturns.

## Case Studies

### Inditex (Zara) — Aggressive / Negative CCC
- FY2025: operating WC = **−€4.17 billion** (payables exceeded receivables + inventory)
- RFID + JIT keeps inventory on ~2-week cycle
- ROIC ~20%; free cash flow €4.7B on €39.9B sales
- Growth financed with supplier credit — no external debt needed

### Apple — Supply-Chain Maestro
- CCC of approximately **−60 to −70 days** in recent years
- Collects from customers immediately; pays component suppliers far later
- ROIC >100%; WCM funds R&D and share buybacks

### Sears Holdings — Poor WCM Failure
- Excess inventory tied up capital; declining sales accelerated the trap
- Slow payables further stressed suppliers
- Contributed to eventual bankruptcy — a case study in WC mismanagement

## Risks and Limitations

| Risk | Description |
|---|---|
| Supplier strain | Over-extended DPO → cash-on-delivery demands or supply cessation |
| Customer backlash | Aggressive DSO tightening → lost customers or market share |
| Stockout costs | Lean DIO → lost sales or emergency procurement at premium |
| Macro shocks | Credit crunches and inflation change optimal WC levels; 2008 freeze in trade credit |
| Industry constraints | Pharma: minimum stock mandates. Late-payment laws limit DPO in some jurisdictions |
| Inverted-U effect | Beyond an optimal point, further WC reduction drags on ROIC and growth |

## Practical Implementation Roadmap

1. **Diagnose** — compute baseline DSO, DIO, DPO, [[cash-conversion-cycle|CCC]], NWC/Sales; compare to sector benchmarks
2. **Target** — set measurable goals (e.g. CCC < industry median); establish cross-functional task force
3. **Improve** — receivables: automate invoicing, credit scoring, dunning; inventory: demand planning, JIT; payables: centralise AP, negotiate terms, implement SCF
4. **Digitise** — ERP dashboards with real-time WC by customer/product; AI forecasting; digital twin modelling
5. **Monitor** — weekly/monthly WC cash flows; variance analysis; "what-if" scenarios in management meetings
6. **Incentivise** — tie a portion of bonuses to CCC or WC improvement targets

## Advanced Levers

- **M&A**: WC normalisation is a key deal metric; PE firms mandate WC reduction as a covenant
- **Supply Chain Finance platforms**: extend DPO without penalising suppliers
- **AI forecasting**: McKinsey finds AI demand planning reduces stockouts by 15–30%
- **Hybrid product models**: subscription/SaaS can invert the cash flow timing entirely (negative CCC by design)

## Related Pages

- [[cash-conversion-cycle]]
- [[economic-value-added]]
- [[wacc]]
- [[financial-metrics]]
- [[value-drivers]]
- [[value-based-budgeting]]
- [[data-and-bi]]
- [[working-capital-management-executive-summary]]
