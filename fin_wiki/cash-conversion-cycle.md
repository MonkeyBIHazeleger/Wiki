# Cash Conversion Cycle (CCC)

**Summary**: The CCC measures the net number of days cash is tied up in operations — from paying for inventory to collecting from customers; shortening it is the primary operational lever for reducing invested capital and improving EVA.

**Sources**: Executive Summary - Working capital management.pdf

**Last updated**: 2026-04-14

---

## Definition and Formula

**CCC = DIO + DSO − DPO**

| Component                            | Formula                       | What it measures               |
| ------------------------------------ | ----------------------------- | ------------------------------ |
| **DIO** — Days Inventory Outstanding | (Inventory / COGS) × 365      | Days to sell inventory         |
| **DSO** — Days Sales Outstanding     | (Receivables / Revenue) × 365 | Days to collect from customers |
| **DPO** — Days Payables Outstanding  | (Payables / COGS) × 365       | Days before paying suppliers   |

Equivalently: CCC = Inventory Conversion Period + Receivables Collection Period − Payables Deferral Period.

A **shorter CCC** means the firm recovers cash more quickly. A **longer CCC** means more capital is locked in receivables and inventory, raising funding needs and [[wacc|capital charges]].

A **negative CCC** means the firm collects from customers before it pays suppliers — effectively financing its operations with supplier credit. This is the gold standard for [[working-capital-management|WCM]].

## Why CCC Matters for Value

CCC is the operational expression of how much Net Working Capital (NWC) a business requires. Since NWC is part of Invested Capital in the [[economic-value-added|EVA]] formula:

**↓ CCC ⇒ ↓ NWC ⇒ ↓ Invested Capital ⇒ ↑ EVA**

**Quantification rule of thumb:**
- 1-day CCC reduction ≈ Sales/365 cash freed
- Example: €200M revenue → 1 day = **~€0.55M** cash released per day reduced
- At 8% [[wacc|WACC]]: cutting 10 days on €200M sales frees €5.5M WC → **+€0.44M EVA per year**

**EVA sensitivity example** (source: WCM Executive Summary):

| Scenario           | Invested Capital | Capital Charge (8% WACC) | EVA     |
| ------------------ | ---------------- | ------------------------ | ------- |
| Base (NOPAT €20M)  | €200M            | €16M                     | **€4M** |
| Cut WC by €25M     | €175M            | €14M                     | **€6M** |
| Stretch WC by €25M | €225M            | €18M                     | **€2M** |

Every €1M WC reduction adds €0.08M EVA (at 8% WACC). The relationship is linear and direct.

## Industry Benchmarks

CCC norms vary significantly by sector. These are indicative ranges:

| Sector                       | Typical CCC  | Notes                                          |
| ---------------------------- | ------------ | ---------------------------------------------- |
| Grocery / fast-moving retail | 10–20 days   | High inventory turns, immediate cash sales     |
| Fast fashion (e.g. Inditex)  | Negative     | Negative NWC — supplier credit finances growth |
| Technology hardware          | 35–55 days   | Moderate inventory, strong supplier terms      |
| General retail               | 60–90 days   | Varies by credit terms offered to customers    |
| Manufacturing (midcap)       | 60–100 days  | WIP and raw material buffers                   |
| Pharma / healthcare          | 100+ days    | Regulatory minimum stock requirements          |
| Aerospace / defence          | 150–300 days | Long production cycles, lumpy demand           |

Benchmarking against sector peers is the starting point for setting CCC targets.

## Notable Examples

### Negative CCC — Best in Class

**Inditex (Zara):** Operating WC of −€4.17 billion in FY2025. RFID-enabled JIT inventory (~2-week cycle) combined with strong supplier bargaining power on DPO. ROIC ~20%, FCF €4.7B.

**Apple:** CCC of approximately −60 to −70 days. Collects from customers (via retailers/carriers) immediately; pays component suppliers on extended terms. ROIC >100%.

**Amazon:** Collects from customers before paying suppliers. Negative CCC finances rapid growth investment without proportional equity raising.

### Failure — Excessive CCC

**Sears Holdings:** Excess inventory (slow DIO) combined with declining sales locked capital in unsold goods. Cash flow collapsed. A textbook case of WCM neglect contributing to business failure.

## Optimising CCC

Each component can be improved independently — but each has a trade-off ceiling:

| Component | Optimisation direction                  | Risk of over-optimisation          |
| --------- | --------------------------------------- | ---------------------------------- |
| DSO ↓     | Tighten credit, accelerate collections  | Customer attrition, lost sales     |
| DIO ↓     | Lean inventory, JIT, better forecasting | Stockouts, emergency procurement   |
| DPO ↑     | Extend supplier payment terms           | Supplier strain, supply disruption |

Best practice is to optimise all three together. A logistics firm example from the source: improving DIO by 3 days, DSO by 2 days, DPO by 4 days → net 1-day CCC reduction → €1.2M cash released → €0.096M EVA gain.

## CCC in the Management Cycle

CCC should be embedded in the regular [[data-and-bi|reporting dashboard]] and management meeting agenda:

- Track weekly/monthly: DSO, DIO, DPO, CCC trend, NWC as % of sales
- Run "what-if" scenarios: e.g. "how does a 5-day customer payment delay affect liquidity?"
- Link CCC targets to budget planning ("CCC quotas" per business unit)
- Tie a portion of incentives to CCC improvement

## Related Pages

- [[working-capital-management]]
- [[economic-value-added]]
- [[wacc]]
- [[financial-metrics]]
- [[data-and-bi]]
- [[value-based-budgeting]]
- [[working-capital-management-executive-summary]]
