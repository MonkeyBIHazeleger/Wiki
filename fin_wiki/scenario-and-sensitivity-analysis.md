# Scenario and Sensitivity Analysis

**Summary**: Techniques for stress-testing financial models by varying key assumptions — sensitivity analysis changes one variable at a time; scenario analysis changes multiple variables together to represent coherent futures; both are essential for sound VBC decision-making under uncertainty.

**Sources**: General knowledge — no single source document.

**Last updated**: 2026-04-14

---

## Why Stress-Testing Is Non-Negotiable

A single-point forecast (base case only) is almost always wrong. The question is not *whether* assumptions will deviate, but *by how much* and *in which direction*. Without stress-testing:

- Investment decisions are made on false certainty
- [[economic-value-added|EVA]] and [[dcf-valuation|DCF]] results carry hidden risk
- Management is surprised by outcomes that should have been anticipated
- [[wacc|WACC]] changes, working capital deterioration, or margin compression become crises rather than managed risks

Sensitivity and scenario analysis quantify the risk embedded in every financial plan.

---

## Sensitivity Analysis

### What it is
One variable changes while all others are held constant. Output: how much does the target metric (EVA, NPV, ROIC, FCF) change per unit change in the input?

### One-Way Sensitivity Table

Example: EVA sensitivity to WACC

| WACC | Capital Charge (IC = €200M) | EVA (NOPAT = €20M) |
|---|---|---|
| 7% | €14M | **€6M** |
| 8% | €16M | **€4M** ← base |
| 9% | €18M | **€2M** |
| 10% | €20M | **€0M** |
| 11% | €22M | **−€2M** |

At WACC 10%, this business destroys value. The model identifies the **break-even WACC** (10% here).

### Two-Way Sensitivity Table (Tornado)

Two variables vary simultaneously. Common pairs for EVA:

| | NOPAT Margin 8% | 9% (base) | 10% | 11% |
|---|---|---|---|---|
| **WACC 7%** | €2M | €4M | €6M | €8M |
| **WACC 8% (base)** | €0M | €2M | €4M | €6M |
| **WACC 9%** | −€2M | €0M | €2M | €4M |
| **WACC 10%** | −€4M | −€2M | €0M | €2M |

This shows which combinations of NOPAT margin and WACC produce positive EVA. The base case sits in the middle; risk is the zone to the bottom-left.

### Tornado Chart

A tornado chart ranks inputs by their impact on the output — the variable with the largest swing appears at the top. Used to identify the **top 3–5 drivers** that warrant the most attention.

Typical VBC tornado inputs (ranked by impact):
1. Revenue growth rate
2. Terminal growth rate (g) — in DCF
3. WACC
4. EBIT margin
5. NWC days (via CCC)
6. Capex intensity

---

## Scenario Analysis

### What it is
Multiple assumptions change together to represent a **coherent, internally consistent future state**. Scenarios are narratives, not just numbers.

### Standard Three-Scenario Structure

| Scenario | Description | Probability (indicative) |
|---|---|---|
| **Base case** | Most likely outcome; current plan assumptions | ~50–60% |
| **Upside case** | Favourable conditions materialise | ~20–25% |
| **Downside case** | Adverse conditions materialise | ~20–25% |

Optionally add a **stress scenario** (tail risk, low probability but high impact) — e.g. recession + rate shock + major customer loss simultaneously.

### Building a Coherent Scenario

A scenario must be internally consistent. For example, a **recession scenario** implies:

| Assumption | Base | Recession Scenario |
|---|---|---|
| Revenue growth | +5% | −8% |
| EBIT margin | 10% | 7% |
| WACC | 8% | 9.5% (risk premium rises) |
| CCC | 60 days | 75 days (customers pay slower) |
| Capex | Normal | Deferred (cut 30%) |

**Scenario EVA:**
- Base: NOPAT €20M, Capital €200M, WACC 8% → EVA **€4M**
- Recession: NOPAT €12M, Capital €210M (WC deterioration), WACC 9.5% → EVA **−€7.95M**

The swing from +€4M to −€8M quantifies the downside risk exposure.

---

## Scenario Analysis in Practice

### For Investment Decisions ([[dcf-valuation|DCF]])
Build base, upside, and downside DCF models. Rule of thumb: invest only if the **downside scenario** NPV is acceptable (positive or marginally negative), not only the base case.

### For Annual Planning ([[value-based-budgeting|VBB]])
Present the board with three budget scenarios. Agree on the base plan but pre-authorise actions that will be triggered in the downside scenario (cost freeze, WCM acceleration, capex deferral).

### For Working Capital ([[working-capital-management|WCM]])
What if the largest customer extends their payment terms by 15 days? Quantify the DSO impact → NWC increase → capital charge → EVA drag.

### For WACC Sensitivity ([[wacc|WACC]])
What if the risk-free rate rises by 150 basis points (as happened in 2022–2023)? Recalculate WACC and re-run EVA on all current investments to identify which ones become value-destroying.

---

## Monte Carlo Simulation

When assumptions are not independent (which is almost always), a Monte Carlo simulation generates thousands of random combinations of input values and produces a **probability distribution of outcomes**.

Output: "There is a 25% probability that EVA is negative in year 3 under current plans."

Inputs:
- For each key variable: define a distribution (normal, triangular, uniform) and its mean and standard deviation
- Specify correlations between variables (e.g. revenue growth and margin tend to move together)

Tools: Excel with @RISK or Crystal Ball; Power BI custom visuals; Python (numpy/scipy).

---

## Communicating Scenarios to Management

Best practice for management reporting:

1. **Waterfall chart**: show base EVA, then bars for each scenario assumption's impact (revenue, margin, WC, WACC)
2. **Traffic light**: red/amber/green per scenario per KPI
3. **Break-even table**: at what level of [revenue / margin / WACC] does EVA turn negative?
4. **Pre-agreed responses**: link each scenario to a pre-defined management action plan — avoids delay when the scenario materialises

See [[data-and-bi]] for Power BI dashboard design guidance.

---

## Related Pages

- [[economic-value-added]]
- [[dcf-valuation]]
- [[wacc]]
- [[working-capital-management]]
- [[cash-conversion-cycle]]
- [[capital-allocation]]
- [[value-based-budgeting]]
- [[financial-metrics]]
- [[data-and-bi]]
- [[swot-analysis]]
