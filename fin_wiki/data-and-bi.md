# Data and Business Intelligence for VBC

**Summary**: High-quality, integrated data and BI tooling (primarily Power BI / DAX) are the operational backbone of VBC, enabling real-time tracking of EVA and value drivers through dashboards that support the navigator role.

**Sources**: Value Based Controlling_ een diepgaand rapport.pdf

**Last updated**: 2026-04-13

---

## Why Data Infrastructure Matters

[[value-based-controlling]] depends on reliable, timely data. Without it:
- [[economic-value-added\|EVA]] calculations become inconsistent and untrustworthy
- [[value-drivers]] cannot be tracked in near-real-time
- The controller cannot play the navigator role — only the scorekeeper role

Data quality and governance are therefore not IT concerns — they are controlling concerns.

## Data Requirements for VBC

| Data Category | Examples | Source System |
|---|---|---|
| Financial | NOPAT, invested capital, [[wacc]], EBITDA | ERP (SAP, Dynamics) |
| Customer | NPS, retention rate, CLV, market share | CRM |
| Operational | Throughput time, defect rate, productivity | Production systems / MES |
| People | Employee satisfaction, turnover, training | HRM |
| Market | Benchmark rates, interest rates, industry KPIs | External / Bloomberg |

Integration between these systems is typically the main technical challenge. A data warehouse or a unified semantic layer (e.g., Power BI dataflows) is needed to bring these together consistently.

## Power BI and DAX in VBC

Controllers increasingly build dashboard applications in Power BI with DAX (Data Analysis Expressions) formulas to:
- Calculate [[economic-value-added\|EVA]] dynamically across time periods and business units
- Drill down into [[value-drivers]] by segment, region, or product
- Show trend lines, variance analysis, and EVA bridges
- Run what-if scenarios (how does EVA change if margin improves by 1%?)

DAX measures allow complex financial logic — like adjusted NOPAT or capital base reconciliation — to be embedded directly in the data model, ensuring consistency across all reports.

## Dashboard Design Principles

A good VBC dashboard is:
- **Stratified** — strategic KPIs at the top, operational detail one click deeper
- **Forward-looking** — includes forecasts and leading indicators, not just actuals
- **Actionable** — every number links to a decision or accountable owner
- **Timely** — updated frequently enough to enable course correction

Common dashboard elements:
- EVA bridge (waterfall chart showing drivers of EVA change)
- KPI scorecards with RAG (Red/Amber/Green) status
- Value driver trend charts
- Rolling forecast vs actuals

## Predictive and Prescriptive Analytics

The report describes a progression:
1. **Descriptive** — what happened? (historical dashboards)
2. **Diagnostic** — why did it happen? (variance analysis, drill-down)
3. **Predictive** — what will happen? (forecasting models, scenario analysis)
4. **Prescriptive** — what should we do? (optimisation, decision support)

VBC controllers aim for predictive and prescriptive levels — this is what it means to be a navigator rather than a scorekeeper.

## Data Governance

For VBC data to be trustworthy, governance is required:
- **Single definitions** — "invested capital" means the same thing in every business unit
- **Ownership** — every KPI has a defined owner responsible for data quality
- **Audit trail** — adjustments to EVA inputs are documented and consistent over time
- **Access control** — sensitive financial data is accessible to the right people

See also the data governance principle in [[implementation-vbc]] (step 4).

## Related Pages

- [[value-based-controlling]]
- [[economic-value-added]]
- [[value-drivers]]
- [[balanced-scorecard]]
- [[implementation-vbc]]
- [[value-based-controlling-rapport]]
