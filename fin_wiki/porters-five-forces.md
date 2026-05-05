# Porter's Five Forces

**Summary**: A framework for analysing the competitive structure of an industry — the five forces that determine long-run profitability and margin sustainability, and therefore set the context for realistic VBC targets.

**Sources**: General knowledge — no single source document.

**Last updated**: 2026-04-14

---

## Why Five Forces Matters for VBC

[[value-based-controlling|VBC]] targets (EVA, WACC, ROIC, margin) are only meaningful relative to the competitive environment. A firm cannot sustain ROIC above WACC indefinitely if its industry structure is highly competitive. Five Forces analysis answers: *how attractive is this industry, and for how long?*

The output directly informs:
- **[[wacc|WACC]]**: High competitive uncertainty raises beta → higher equity risk premium → higher WACC hurdle
- **Margin assumptions**: Structural pricing pressure constrains achievable NOPAT
- **Value driver prioritisation**: Identifies where to focus (cost efficiency vs. customer lock-in vs. supplier terms)
- **[[capital-allocation|Capital allocation]]**: Whether to invest for growth or harvest cash in a structurally unattractive industry

---

## The Five Forces

### 1. Threat of New Entrants

New entrants bring capacity and pressure on prices. The strength of this threat depends on **barriers to entry**:

| Barrier | Examples | VBC Implication |
|---|---|---|
| Economies of scale | Manufacturing, cloud infrastructure | Incumbents defend margin through cost; scale investment may be EVA-positive |
| Capital requirements | Utilities, aerospace, telecoms | High invested capital → lower ROIC thresholds acceptable |
| Brand loyalty / switching costs | Consumer goods, enterprise software | Pricing power sustainable; lower WACC beta |
| Regulatory licenses | Banking, pharma, energy | Structural protection; stable but often capped margins |
| Network effects | Platforms, social networks | Winner-takes-most dynamics; EVA can be extreme once critical mass reached |
| Access to distribution | FMCG, fast fashion | Incumbents control shelf/channel; new entrants face high cost to enter |

**High threat**: margins erode over time; set conservative NOPAT growth assumptions.
**Low threat**: durable margins; higher terminal value in [[dcf-valuation|DCF]].

---

### 2. Bargaining Power of Suppliers

Strong suppliers can raise input costs, compress gross margin, or impose unfavourable payment terms. This force directly affects:
- **DPO** (Days Payable Outstanding): weak buyer position → shorter payment terms → higher [[cash-conversion-cycle|CCC]]
- **COGS**: supplier pricing power → compressed gross margin → lower NOPAT

| High supplier power | Low supplier power |
|---|---|
| Few suppliers, many buyers | Many suppliers, few buyers |
| Unique / differentiated inputs | Commodity inputs |
| Switching costs are high | Easy to switch supplier |
| Suppliers can integrate forward | Buyers can integrate backward |

**Example**: Zara's scale and integrated supply chain give it significant leverage over suppliers → extended DPO → negative CCC.

---

### 3. Bargaining Power of Buyers

Strong buyers push for lower prices, better terms, or higher service levels. This force affects:
- **DSO** (Days Sales Outstanding): large customers dictate payment terms → higher CCC
- **Pricing power**: strong buyers compress margin
- **Revenue concentration**: dependency on a few large buyers creates risk → higher WACC beta

| High buyer power | Low buyer power |
|---|---|
| Buyers purchase large volumes | Fragmented buyer base |
| Products are undifferentiated | Proprietary or unique product |
| Low switching costs for buyer | High switching costs |
| Buyers can integrate backward | Buyers cannot produce themselves |

**Example**: Automotive OEM suppliers face high buyer power (few major car manufacturers) → thin margins, tight payment terms, high CCC.

---

### 4. Threat of Substitute Products

Substitutes set a **price ceiling** — customers will switch if the price/performance ratio tips. High substitution threat:
- Caps long-term pricing power
- Compresses terminal growth assumptions in [[dcf-valuation|DCF]]
- Requires constant reinvestment in product differentiation (raises capital requirements)

**Examples**: Physical retail substituted by e-commerce; DVDs substituted by streaming; diesel engines by EV powertrains.

In VBC terms: if substitution risk is high, be conservative with long-term NOPAT growth and use shorter forecast horizons in DCF.

---

### 5. Rivalry Among Existing Competitors

The intensity of direct competition determines how much value is captured by firms vs. distributed to customers through price competition:

| High rivalry | Low rivalry |
|---|---|
| Many roughly equal competitors | Few dominant players |
| Slow industry growth (share is zero-sum) | Fast growing market |
| Low differentiation / high price transparency | Differentiated products |
| High fixed costs → pressure to run at capacity | Low fixed costs |
| High exit barriers (assets hard to redeploy) | Easy to exit |

High rivalry compresses EBIT margins and pushes ROIC toward WACC, destroying EVA. Low rivalry allows sustained positive EVA.

---

## Synthesising the Five Forces

After assessing each force (High / Medium / Low), summarise the overall **industry attractiveness**:

| Industry Attractiveness | Implication for VBC Analysis |
|---|---|
| **High** (most forces weak) | Sustainable positive EVA likely; invest for growth; use aggressive NOPAT growth in DCF |
| **Medium** (mixed forces) | EVA creation requires clear competitive advantage; benchmark carefully |
| **Low** (most forces strong) | Structural margin pressure; EVA likely near zero long-run; focus on WCM and capital efficiency |

---

## Linking Five Forces to VBC Configuration

| Force Assessment | VBC Priority |
|---|---|
| High entry barriers, low rivalry | Grow invested capital; EVA focus on revenue growth |
| Strong buyer power, long DSO | Prioritise [[working-capital-management|WCM]]; DSO reduction is direct EVA lever |
| Strong supplier power, short DPO | Negotiate harder or find alternative suppliers; DPO improvement → lower CCC |
| High substitution threat | Invest in R&D and differentiation; track as non-financial value driver in [[balanced-scorecard]] |
| Capital-intensive with low rivalry | Focus on cost efficiency and ROCE; manage capex via [[value-based-budgeting]] |

---

## Five Forces and WACC

Five Forces analysis feeds directly into the **equity beta** used in WACC:

- **High rivalry + low barriers** → high business risk → high beta → high cost of equity → high WACC
- **Protected industry + switching costs** → low business risk → low beta → lower WACC
- **Regulatory protection** → very low beta (utilities) → WACC 5–7%

This means that a firm in an unattractive industry must clear a *lower* absolute WACC hurdle, but *struggles more* to generate NOPAT above it — the EVA challenge is structural.

---

## Related Pages

- [[business-overview-and-model]]
- [[value-chain-analysis]]
- [[wacc]]
- [[economic-value-added]]
- [[competitive-benchmarking]]
- [[capital-allocation]]
- [[dcf-valuation]]
- [[working-capital-management]]
- [[value-drivers]]
- [[swot-analysis]]
