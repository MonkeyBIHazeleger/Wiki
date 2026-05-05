# M&A Deal Structure

**Summary**: The legal and financial structure of a transaction — asset sale vs. share sale, earn-outs, rollover equity, seller financing, and consideration mix — materially affects net proceeds, risk allocation, and tax outcomes for both buyer and seller across US, UK, and EU/NL jurisdictions.

**Sources**: `valuation-guide-2026.md`

**Last updated**: 2026-04-14

---

## The Core Structural Choice: Asset Sale vs. Share Sale

The first and most consequential structural decision is whether the buyer acquires the **assets of the business** or the **shares of the legal entity**.

| Dimension | Asset Sale | Share Sale |
|---|---|---|
| **What transfers** | Specified assets and liabilities only | The entire legal entity (all assets, liabilities, contracts, obligations) |
| **Hidden liabilities** | Buyer protected — can exclude unknown liabilities | Buyer assumes all historic liabilities (tax, legal, environmental) |
| **Contracts** | Must be novated — third-party consent often required | Contracts transfer automatically (subject to change-of-control clauses) |
| **Employees** | May trigger employment law obligations (TUPE/EU transfer rules) | Employees transfer automatically |
| **Tax — seller** | Less tax-efficient in most jurisdictions (taxed at asset level + entity level in some structures) | Often more tax-efficient; benefits from participation exemption, capital gains rates |
| **Tax — buyer** | Favourable: depreciable asset step-up; goodwill amortisation possible | Less favourable: inherits historic tax basis; no step-up unless specific elections made |
| **Complexity** | Higher — each asset/contract must be identified and transferred | Lower — single share transfer |
| **Typical preference** | Buyers prefer; sellers resist | Sellers prefer; buyers resist |

**In the Netherlands**: share sales benefit from the **deelnemingsvrijstelling** (participation exemption) — capital gains on qualifying shareholdings are exempt from corporate tax. This makes share sales strongly preferred by Dutch sellers.

**In the US**: buyers may elect Section 338(h)(10) to treat a share acquisition as an asset acquisition for tax purposes, giving them the asset step-up while the seller retains share sale treatment — a compromise used in PE transactions.

---

## Consideration Mix

Transactions rarely involve a single, simple cash payment. The consideration mix determines risk, timing, and tax:

| Consideration Type | Description | Seller Implication | Buyer Implication |
|---|---|---|---|
| **Cash at closing** | Full payment on day one | Maximum certainty; fully taxable immediately | Maximum cash outflow; no performance risk |
| **Earn-out** | Deferred payment contingent on future performance | Bridges valuation gap; retains upside; execution risk | Lowers upfront price; aligns incentives |
| **Rollover equity** | Seller reinvests proceeds into buyer's equity | Retains upside in combined business; tax deferral possible | Aligns seller with post-closing value creation |
| **Seller financing / vendor loan** | Seller provides debt financing to buyer | Interest income; subordinated position; default risk | Reduces day-one financing need; no bank involvement |
| **Shares in buyer (listed)** | Seller receives buyer shares | Upside participation; liquidity via market; price risk | No cash outflow; dilution to existing shareholders |
| **Contingent Value Rights (CVRs)** | Future payment tied to specific events (milestone, lawsuit outcome) | Upside participation without operational involvement | Defers payment until event resolves |

---

## Earn-Outs in Detail

Earn-outs are used when buyer and seller have different views on future performance — typically in high-growth, founder-led, or cyclical businesses.

### Structure
**Total consideration = Fixed upfront payment + Variable earn-out (if milestones met)**

Common metrics:
- Revenue or ARR targets (simple; harder to manipulate)
- EBITDA targets (more value-aligned; easier to influence via buyer decisions)
- Customer retention / NRR (for SaaS)
- Regulatory milestones (pharma, tech)

### Earn-Out Risks and Mitigants

| Risk | Mitigant |
|---|---|
| Buyer under-invests post-closing, depressing performance metrics | Minimum investment covenants in SHA |
| Buyer changes accounting treatment of earn-out metric | Define metric precisely in the SPA; agree accounting policies |
| Operational disagreements delay earn-out realisation | Governance rights during earn-out period; dispute resolution mechanism |
| Metric manipulation by either party | Independent auditor to calculate; earn-out escrow |

**Best practice**: use revenue-based earn-outs where possible (harder to manipulate than EBITDA); keep earn-out period short (1–3 years); ensure the seller retains meaningful operational control during the earn-out period.

---

## Rollover Equity

Common in PE buyouts and management buyouts. The seller reinvests a portion of their proceeds into the acquiring vehicle:

**Example**: Company sold for €50M. Seller takes €35M cash, rolls €15M into 15% of the new PE-backed holdco.

**Benefits for seller**:
- Retains upside if the business continues to grow under PE ownership
- Tax deferral possible in some jurisdictions (no gain recognised on the rolled portion until ultimate exit)
- Signals confidence to the buyer

**Benefits for buyer**:
- Aligns management/founder with post-closing performance
- Reduces day-one cash requirement
- Creates a "second bite of the apple" incentive

**Risk for seller**: rollover equity is typically **illiquid** until the PE fund exits (typically 4–7 years); value depends entirely on the buyer's ability to create value.

---

## Price Adjustment Mechanisms

The headline price is rarely the final price. Standard adjustment mechanisms:

### Working Capital Peg
The SPA defines a "target NWC" (net working capital) level based on historical normalised averages. If actual NWC at closing is above/below the peg, the purchase price is adjusted euro-for-euro.

**VBC link**: WCM improvement in the months before a sale is a direct value lever — every euro of NWC reduction either improves the peg baseline or is extracted as extra cash before closing. See [[working-capital-management]].

### Net Debt Adjustment
Actual net financial debt at closing is deducted from enterprise value to arrive at equity value. Items that are often disputed:

| Item | Typically Debt-Like | Seller Argument |
|---|---|---|
| Pension deficit | Yes | Depends on actuarial assumptions |
| Deferred revenue | Depends | Obligation to deliver future services |
| Capital leases (IFRS 16) | Yes | Operational necessity |
| Contingent liabilities | Yes | Only if probable |
| Seller transaction costs | Sometimes | Depends on SPA terms |

### Locked Box vs. Completion Accounts
| Mechanism | Description | Typical Use |
|---|---|---|
| **Locked box** | Price fixed at a historical balance sheet date; seller retains economic benefit from that date | PE deals; seller-preferred |
| **Completion accounts** | Price adjusted based on actual accounts prepared at closing | Trade deals; buyer-preferred |

---

## Tax Structure Considerations (US / UK / EU / NL)

| Jurisdiction | Key Consideration |
|---|---|
| **Netherlands** | Participation exemption: share sale gains tax-free for qualifying corporate sellers. Asset sales taxed at 25.8% CIT. |
| **EU** | Merger directives allow cross-border reorganisations without immediate tax; varies by member state |
| **United Kingdom** | Substantial Shareholding Exemption (SSE) for companies; entrepreneurs' relief (BADR) for individuals — 10% CGT on qualifying gains |
| **United States** | Capital gains rate for individuals (0/15/20% depending on income); qualified small business stock (QSBS) exemption for early investors; Section 338(h)(10) elections |

**Key principle**: structure should follow substance, not be driven purely by tax. However, understanding the tax impact of structure is essential to calculating net proceeds and negotiating the gross price.

---

## Related Pages

- [[full-vs-partial-sale]]
- [[minority-discounts]]
- [[ma-process]]
- [[due-diligence]]
- [[dcf-valuation]]
- [[working-capital-management]]
- [[company-valuation-overview]]
- [[scenario-and-sensitivity-analysis]]
- [[valuation-guide-2026]]
