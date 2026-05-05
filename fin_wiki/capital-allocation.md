# Capital Allocation

**Summary**: Capital allocation is the process of deciding where to deploy financial resources — across business units, projects, and time horizons — to maximise long-term value creation; it is the primary strategic expression of VBC in action.

**Sources**: General knowledge — no single source document.

**Last updated**: 2026-04-14

---

## Why Capital Allocation Is a Strategic Choice

Capital is finite. Every euro invested in one activity is unavailable for another. Poor capital allocation — investing in activities where ROIC < [[wacc|WACC]] — destroys value even when the business is profitable in accounting terms.

Peter Drucker's observation: *"Management is about doing things right; capital allocation is about doing the right things."*

In [[value-based-controlling|VBC]], capital allocation is the operationalisation of the EVA framework: capital flows to activities that are expected to generate ROIC above WACC, and is withdrawn from those that do not.

---

## The Capital Allocation Framework

### Step 1 — Classify the Portfolio

Segment the business into units or activities using a portfolio lens:

| Quadrant | ROIC vs WACC | Growth | Strategic Response |
|---|---|---|---|
| **Stars / Invest** | ROIC > WACC | High | Allocate aggressively; scale quickly |
| **Cash Cows / Harvest** | ROIC > WACC | Low | Harvest cash; invest only for maintenance |
| **Question Marks / Fix or Exit** | ROIC < WACC | High | Invest conditionally — only if there is a credible path to ROIC > WACC |
| **Dogs / Divest** | ROIC < WACC | Low | Divest, wind down, or restructure; capital is destroying value |

This is the BCG Growth-Share Matrix updated for a VBC lens: the axis is not market share, it is **value creation vs destruction**.

---

### Step 2 — Set Hurdle Rates

Every investment must clear a minimum return hurdle before capital is allocated:

| Investment Type | Hurdle Rate Logic | Typical Premium over WACC |
|---|---|---|
| Maintenance capex (sustaining capacity) | WACC | 0% — must at least preserve value |
| Growth capex (expanding capacity) | WACC + risk premium | +1–3% |
| New product / new market | WACC + higher risk premium | +3–5% |
| M&A / acquisition | WACC + deal risk + integration risk | +3–7% |
| R&D / innovation | Very high hurdle or portfolio approach | Often not IRR-gated — use strategic options logic |

See [[dcf-valuation]] for how to evaluate investments against hurdle rates using DCF/NPV.

---

### Step 3 — Evaluate and Rank Projects

Apply a consistent ranking methodology:

| Criterion | Method | Notes |
|---|---|---|
| **NPV** | DCF at hurdle rate | Primary criterion — positive NPV required |
| **EVA impact** | Incremental NOPAT − (WACC × ΔCapital) | Shows year-by-year value creation |
| **Payback period** | Years to recover invested capital | Secondary; useful for liquidity constraint |
| **Strategic fit** | [[swot-analysis|SWOT]] and [[porters-five-forces|Five Forces]] | Not quantitative but necessary context |
| **Risk** | [[scenario-and-sensitivity-analysis|Scenario analysis]] | Downside scenario NPV must be acceptable |

Rank all candidate investments by NPV. Allocate capital starting from the highest NPV project until the capital budget is exhausted. Reject everything below the cut-off.

---

### Step 4 — Capital Structure Optimisation

Capital allocation also includes the **right-hand side of the balance sheet**: how the capital base is financed.

| Lever | Description | WACC Effect |
|---|---|---|
| **Debt capacity** | Use debt up to the point where tax shield benefits exceed financial distress risk | Lowers WACC (tax deductibility of interest) |
| **Equity buybacks** | Return excess capital to shareholders when internal investment opportunities are scarce | Increases leverage; reduces equity base |
| **Dividends** | Predictable return to shareholders | Signal of financial health; reduces equity buffer |
| **Working capital discipline** | Reduce NWC to free cash for investment | Reduces capital base; improves FCF without raising debt |

The **optimal capital structure** minimises WACC, which minimises the EVA hurdle.

---

## The Four Capital Allocation Archetypes

| Archetype | Behaviour | Outcome |
|---|---|---|
| **Value creator** | Invests only when ROIC > WACC; divests underperformers; returns surplus cash | Rising EVA and MVA over time |
| **Empire builder** | Invests for growth regardless of ROIC; grows revenue but destroys value | Growing revenue, shrinking EVA — common in poorly incentivised management |
| **Capital hoarder** | Keeps cash on the balance sheet instead of investing or returning it | Opportunity cost; excess cash earns below WACC |
| **Forced allocator** | Allocates based on budget politics, seniority, or history rather than value creation | Random EVA outcomes; misallocation endemic |

VBC aligns incentives so management behaves as value creators: bonus systems tied to EVA improvement penalise empire-building and capital hoarding.

---

## Working Capital as Capital Allocation

A frequently overlooked point: **releasing working capital is equivalent to a capital allocation decision**. Every euro freed from [[working-capital-management|NWC]] can be:

- Used to fund a growth investment (replaces external financing)
- Used to reduce debt (lowers WACC)
- Returned to shareholders

WCM is therefore not just an operational tool — it is a capital allocation lever. A [[cash-conversion-cycle|CCC]] reduction of 10 days on €200M revenue frees ~€5.5M capital. At 8% WACC, this saves €0.44M per year in capital charge — permanently.

---

## Capital Allocation in the VBC Cycle

| VBC Process | Capital Allocation Role |
|---|---|
| [[value-based-budgeting|Annual planning]] | Rank and approve capital projects; set business unit capital budgets |
| [[balanced-scorecard|Performance management]] | Track ROIC by business unit; compare to WACC hurdle |
| [[implementation-vbc|Strategic review]] | Re-assess portfolio; divest or restructure value-destroyers |
| [[dcf-valuation|M&A evaluation]] | Full DCF with synergies; compare to hurdle rate |
| Working capital review | Identify and release trapped capital; redeploy or return |

---

## Related Pages

- [[economic-value-added]]
- [[wacc]]
- [[dcf-valuation]]
- [[value-based-budgeting]]
- [[financial-metrics]]
- [[working-capital-management]]
- [[scenario-and-sensitivity-analysis]]
- [[balanced-scorecard]]
- [[business-overview-and-model]]
- [[dupont-analysis]]
- [[swot-analysis]]
