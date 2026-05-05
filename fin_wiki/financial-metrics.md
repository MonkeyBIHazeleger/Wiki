# Financial Metrics for Value-Based Controlling

**Summary**: An overview of the main value-oriented financial performance metrics used in VBC — ROI, ROCE, EVA, CFROI, MVA, SVA, IRR/NPV — with their formulas, strengths, and blind spots.

**Sources**: Value Based Controlling_ een diepgaand rapport.pdf; Executive Summary - Working capital management.pdf

**Last updated**: 2026-04-14

---

## Overview

No single metric captures the full picture. Best practice in [[value-based-controlling]] is **multi-metric steering**: use simpler metrics for quick screening, then deeper metrics for decision-making.

| Metric | Formula (approximate) | Strength | Weakness / Blind Spot |
|---|---|---|---|
| **ROI** | Profit before interest / Avg. invested capital | Simple, widely understood | Ignores capital cost ([[wacc]]) |
| **ROCE** | EBIT / (Total assets – Current liabilities) | Focuses on operating return | Can discourage growth investment |
| **EVA** | NOPAT – (WACC × Invested Capital) | Explicitly measures value above capital cost | Complex calculation, sensitive to adjustments |
| **MVA** | Enterprise Value − Book Value of Invested Capital (= PV of future EVAs) | Reflects market's growth expectations above invested capital | Lagging, affected by market sentiment |
| **CFROI** | Adjusted cash flow / Avg. invested capital | Cash-focused, smooths investment cycles | Requires significant data; hard to interpret |
| **SVA** | Similar to EVA, sometimes broader | Captures shareholder value growth | Less standardised definition |
| **NPV** | Sum of discounted future cash flows | Gold standard for project evaluation | Requires reliable cash flow forecasts |
| **IRR** | Discount rate at which NPV = 0 | Intuitive percentage return | Can mislead with non-conventional cash flows |

## Deep Dives

### ROI and ROCE
Classic return metrics. Quick to calculate from standard financial statements. The main limitation: they measure return against historical book value of assets. During growth phases, new investments temporarily depress ROI/ROCE even when they are value-creating.

**ROIC (Return on Invested Capital)** is a stronger variant: ROIC = NOPAT / Invested Capital, where Invested Capital = Fixed Assets + Net Working Capital. This makes ROIC directly sensitive to [[working-capital-management|working capital efficiency]]: cutting NWC reduces the denominator and raises ROIC without any change to operating profit. Example: NOPAT €10M, Invested Capital €100M → ROIC 10%. Cut €10M WC → Invested Capital €90M → ROIC 11.1%.

Use for: quick screening, benchmarking against industry peers.

### EVA
The flagship VBC metric. See [[economic-value-added]] for full detail. By subtracting [[wacc]] × capital, EVA makes visible whether the business is truly creating or destroying value.

Use for: annual performance assessment, investment decisions, bonus systems.

### MVA (Market Value Added)
**MVA = Enterprise Value − Book Value of Invested Capital = PV of all future EVAs.** This is the standard Stewart/EVA definition: MVA is the value the market places above the capital already invested in the business. For listed companies it can also be approximated as market capitalisation minus book equity, but this equity-only view differs numerically when the company carries significant debt — the enterprise definition is more consistent with EVA arithmetic. MVA is useful for publicly listed companies, but driven partly by market sentiment and macroeconomic factors outside management control.

Use for: long-term value creation narrative to investors.

### CFROI (Cash Flow Return on Investment)
Developed as an alternative that smooths out the impact of accounting choices. Calculated as adjusted operating cash flow divided by gross invested capital (using economic depreciation). Used by organisations that prefer cash-based metrics to accrual accounting.

Use for: capital-intensive businesses where depreciation choices distort ROCE/ROI.

### NPV / IRR
Project-level metrics. NPV discounts all future cash flows at the cost of capital ([[wacc]]) to determine whether a project creates value. IRR is the implicit return rate. Both are used in [[value-based-budgeting]] and investment analysis.

Use for: investment decisions, capital budgeting, project evaluation.

## Recommended Combination

| Decision context | Primary metric | Secondary check |
|---|---|---|
| Monthly management reporting | ROCE or ROI | Operational KPIs |
| Annual performance review | EVA | Balanced Scorecard |
| Investment / project approval | NPV / IRR | EVA bridge |
| Investor communication | MVA | EVA trend |

## Related Pages

- [[economic-value-added]]
- [[wacc]]
- [[working-capital-management]]
- [[cash-conversion-cycle]]
- [[value-drivers]]
- [[balanced-scorecard]]
- [[value-based-budgeting]]
- [[value-based-controlling-rapport]]
