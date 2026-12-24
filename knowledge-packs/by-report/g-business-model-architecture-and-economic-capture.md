---
type: Reference
title: "G. Business Model Architecture and Economic Capture"
description: "Defines value configurations, pricing-to-value alignment, honest unit economics (Gross-Churn + discount LTV, Payback, AI vs. SaaS COGS), Cash Conversion Cycle, leakage controls, and moat durability (G-BMA, G-UEM)."
tags:
  - venture-formulation
  - enterprise-systems
  - business
  - architecture
  - economic
  - capture
  - g-bma
status: stable
generated:
  by: "team:collaborative-dynamics"
  at: "2026-12-22T09:30:00Z"
verified:
  - by: "process:cd-canon-v1.1-reconciliation"
    at: "2026-12-22T09:30:00Z"
sources:
  - id: canon-a-ont
    resource: "/a-venture-ontology-and-enterprise-reality.md"
    title: "A. Venture Ontology and Enterprise Reality"
  - id: canon-b-asm
    resource: "/b-operational-epistemology-and-decision-logic.md"
    title: "B. Operational Epistemology and Decision Logic"
  - id: canon-c-mkt
    resource: "/c-market-structure-power-and-strategic-environment.md"
    title: "C. Market Structure, Power, and Strategic Environment"
  - id: canon-d-dem
    resource: "/d-customer-reality-demand-formation-and-opportunity-intelligence.md"
    title: "D. Customer Reality, Demand Formation, and Opportunity Intelligence"
  - id: canon-e-stg
    resource: "/e-venture-states-stage-transitions-and-scaling-logic.md"
    title: "E. Venture States, Stage Transitions, and Scaling Logic"
  - id: canon-f-ofr
    resource: "/f-offer-architecture-positioning-and-category-design.md"
    title: "F. Offer Architecture, Positioning, and Category Design"
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039191"
    title: "Stunspot's Guide to Business Venture Formulation (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report G (10 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Business Venture Formulation"
x-cd-canon-version: "1.2"
x-cd-report-code: "G"
x-cd-artifact-id: "G-BMA"
x-cd-volume: "Volume 2. F-K — Core Operating Domains"
---
# G. Business Model Architecture and Economic Capture

## 1. Abstract

Report G establishes the **economic engine** of the Venture Formulation Canon. Many ventures achieve real customer utility ([Report D](./d-customer-reality-demand-formation-and-opportunity-intelligence.md)) and sharp positioning ([Report F](./f-offer-architecture-positioning-and-category-design.md)) yet fail catastrophically because their business model cannot convert created value into durable, cash-generating margin. Synthesizing value-based strategy (Brandenburger & Stuart), business-model configurations (Stabell & Fjeldstad; Osterwalder & Pigneur), managerial unit economics, operating leverage, Cash Conversion Cycle dynamics, revenue-leakage controls, and moat-backed margin protection (inheriting `C-PWR`), Report G formalizes exact financial equations—including crucial unit-economics guardrails against LTV division-by-zero errors and unallocated COGS illusions—so operators and AI assistants audit economic viability without spreadsheet theater.

---

## 2. Inherited Foundations from Reports A–F

- **From [Report A](./a-venture-ontology-and-enterprise-reality.md) (`A-ONT`):** Inherits the exact economic identity `Total Value Created = WTP − SOC = (WTP − P) + (P − C) + (C − SOC)` and `Firm Capture Ratio = (P − C) / (WTP − SOC)`. Value creation is positive-sum; value capture determines enterprise survival.
- **From [Report C](./c-market-structure-power-and-strategic-environment.md) (`C-MKT` / `C-PWR`):** Inherits market pricing-power bounds, `DOL = Contribution Margin / EBIT`, cross-elasticity ceilings, and Helmer's 7 Powers as the structural guardrails protecting long-run margins.
- **From [Report E](./e-venture-states-stage-transitions-and-scaling-logic.md) (`E-STG`):** Unit economics must turn structurally positive on core cohorts *before* scaling fixed acquisition and delivery spend (States 3–4).
- **From [Report F](./f-offer-architecture-positioning-and-category-design.md) (`F-OFR` / `F-POS`):** Offer packaging, bundling, and category framing determine the price anchor and comparison budget pool (software budget vs. labor budget vs. capital budget).

---

## 3. Governing Question and Foundational Thesis

**Thesis:** A business model is not a revenue label ("SaaS", "marketplace", "AI"); it is the **structural architecture linking value configuration, pricing metric, cost behavior, unit economics, working-capital timing, and competitive margin protection**. Revenue is merely throughput—economic viability exists only when each incremental customer unit recovers acquisition cost within capital bounds, throws off durable contribution margin, prevents contract leakage, and resists competitive arbitrage.

**Governing Question:** *How does value enter as cash, which cost drivers scale variably versus fixedly, do unit economics (`LTV`, `CAC`, `Payback`, `Contribution Margin`) close rigorously under honest churn and discount assumptions, does working capital fund or drain growth, and what structural barriers protect margins against erosion?*

---

## 4. Value Configuration Logic and Revenue Architecture

Stabell and Fjeldstad (1998) demonstrate that enterprises do not all create and capture value via linear factory chains. Four distinct **value configurations** impose radically different cost curves, margin ceilings, and scaling laws:

| Value Configuration | Core Mechanism | Typical Revenue Logic | Cost & Margin Behavior | Primary Capture Moat |
|---|---|---|---|---|
| **1. Value Chain** | Transforms physical or digital inputs sequentially into standardized output (manufacturing, retail, traditional packaged software). | Unit sales, subscriptions, tiered licenses. | High upfront R&D/CapEx; declining unit cost with volume (Scale Economies). | Scale Economies, Process Power, IP, Branding. |
| **2. Value Shop** | Mobilizes specialized expertise to resolve unique, asymmetric customer problems (consulting, custom engineering, legal, specialized healthcare). | Time & materials, retainers, outcome/contingency fees. | High variable labor cost; linear scaling; prone to diseconomies of coordination. | Reputation/Brand, Talent Density, Proprietary Methods. |
| **3. Value Network** | Mediates direct or cross-side exchanges among linked participants (marketplaces, payments rails, exchanges, social/comms networks). | Transaction take rate, listing fees, interchange, spread. | Low asset intensity per transaction; heavy upfront liquidity/trust investment. | Network Economies, Switching Costs, Liquidity Depth. |
| **4. Shared-Resource / Platform Access** | Pools capital-intensive infrastructure or compute and rents elastic access (cloud IaaS, logistics networks, equipment pools, API platforms). | Usage/metered billing, hybrid base + overage. | Heavy fixed utilization requirement; thin margins at low utilization, strong operating leverage at density. | Scale Economies, Utilization Density, Ecosystem Lock-in. |

### The Shift from Seat Budgets to Outcome & Labor Budgets (AI-Era Economics)
Traditional B2B SaaS sold productivity tools into software budgets with near-zero marginal serving costs, commonly sustaining **70%–85% GAAP gross margins**. AI-native and agentic ventures that execute workflows directly often target far larger **labor or services budgets**, but carry meaningful recurring **variable inference, compute, orchestration, data-licensing, and human-in-the-loop verification costs**—frequently producing **40%–65% gross margins** until model routing, caching, and workflow automation compress marginal serving cost. Mistaking a 50%-margin AI-service business for an 80%-margin SaaS business distorts valuation, pricing, and sustainable CAC budgets immediately.

---

## 5. Unit of Value vs. Unit of Pricing (Pricing Architecture)

The highest-leverage architectural choice in monetization is aligning the **pricing metric (unit of price)** tightly with the **value metric (unit of value)**—the observable unit by which customer utility actually scales.

- **The Per-Seat Fallacy:** Defaulting to per-user pricing when value scales with transaction volume, processed records, risk covered, or automated tasks breaks alignment in two fatal directions: (1) high-value customers capture massive surplus without expanding revenue, and (2) **automation cannibalization** occurs—the better an automated or AI tool eliminates manual labor, the *fewer* human seats the customer needs!
- **Selecting a Sound Value Metric:** A strong pricing metric (a) scales proportionally with realized customer value, (b) is easily understood and budgeted by the buyer, (c) is auditable without disputes, and (d) grows organically as the customer succeeds (powering Net Revenue Retention).

| Pricing Structure | Economic Mechanics | Best Structural Fit | Primary Failure Mode |
|---|---|---|---|
| **Flat / Unlimited** | Fixed fee regardless of consumption. | Homogeneous small-variance cohorts prioritizing budget simplicity. | Heavy users destroy margin; zero natural expansion upside. |
| **Seat / User-Based** | Scales with active human accounts. | Collaborative human workflows where value rises with team participation. | Seat sharing; automation directly shrinks your revenue base. |
| **Tiered Good-Better-Best** | Segments buyers by feature depth, governance, or volume bands. | Multi-segment markets with clear WTP dispersion across sizes. | Bloated top tiers or crippling core value in entry tier. |
| **Usage / Metered** | Charges directly per API call, transaction, GB, or task completed. | Variable consumption, infrastructure, AI inference, high-variance demand. | Buyer budget unpredictability ("meter anxiety") slows procurement. |
| **Hybrid (Base Platform + Usage)** | Predictable base fee covering fixed value/access + usage band scaling. | **Dominant resilient model** for modern B2B & AI platforms. | Overly complex rate cards that confuse buyers and billing ops. |
| **Outcome / Gain-Share** | Fee tied directly to verified savings, revenue lift, or resolved cases. | High-trust, cleanly attributable financial outcomes (e.g., chargeback recovery). | Attribution disputes, audit overhead, delayed cash collection. |

---

## 6. Cost Structure, Margin Formation, and Unit Economics Math

### GAAP Gross Margin vs. True Contribution Margin
Never evaluate unit viability on revenue alone—and never confuse optimistic accounting classifications with real variable economics:

```text
Gross Margin %        = (Revenue − COGS) / Revenue
  COGS includes: hosting/cloud, AI model inference, payment processing, third-party data/API fees,
                 direct delivery/implementation labor, and customer support tied directly to serving.

Contribution Margin   = Revenue − All Variable Costs (COGS + variable sales commissions/shipping/fulfillment)
Contribution Margin % = Contribution Margin / Revenue
```

### Rigorous Unit Economics: LTV, CAC, and Payback Guardrails
Unit economics tests whether acquiring and serving one marginal customer generates net present value:

```text
1. Fully Loaded CAC:
   CAC = (Total Sales & Marketing Spend: salaries, commissions, benefits, ads, tools, agency fees,
          allocated S&M overhead) / New Customers Acquired in Matched Cohort Window

2. Standard Gross-Margin LTV (Finite-Churn Case — MUST match time units, e.g., Monthly / Monthly):
   Simple LTV      = (ARPA × Gross Margin %) / Gross Revenue Churn Rate
   Discounted LTV  = (ARPA × Gross Margin %) / (Gross Revenue Churn Rate + Period Discount Rate r)

   CRITICAL GUARDRAIL — Why Never Divide by Net Churn:
   If Net Revenue Retention (NRR) ≥ 100%, Net Churn ≤ 0%, causing `1 / Net Churn` to explode
   to infinity or flip negative! For high-NRR businesses, ALWAYS compute LTV using either:
     (a) Gross Revenue Churn + WACC/discount rate `r` (conservative floor), OR
     (b) Explicit multi-year cohort DCF (typically capped at 5–7 years) modeling actual expansion
         and gross logo decay.

3. CAC Payback Period (Months):
   CAC Payback = Fully Loaded CAC / (Monthly ARPA × Gross Margin %)
   (For businesses with meaningful variable fulfillment outside COGS, use Monthly Contribution Margin.)
```

| Unit Metric | Healthy Indicative Range (Context-Dependent) | What Breakage Signals |
|---|---|---|
| **LTV : CAC Ratio** | `≥ 3 : 1` (using Gross Margin & realistic churn/discounting). | `< 2 : 1` signals structural capture failure; `> 8 : 1` may signal under-investment in growth. |
| **CAC Payback Period** | `< 12 months` (SMB/Mid-Market); `< 18–24 months` (high-retention Enterprise). | Long payback traps cash in working capital and explodes funding needs as growth accelerates. |
| **Gross Margin %** | `70%–85%` (pure SaaS); `40%–65%` (AI-native / managed); `20%–50%` (commerce/hardware). | Declining GM% with scale exposes hidden manual labor or unpriced variable compute. |
| **Gross Revenue Retention (GRR)** | `≥ 85%–90%` (B2B Enterprise); `≥ 75%–85%` (SMB). | Low GRR cannot be hidden forever by expansion; indicates shaky core fit. |

### Operating Leverage (`DOL`) and Diseconomies of Complexity
Inheriting [Report C](./c-market-structure-power-and-strategic-environment.md)'s exact identity (`DOL = Contribution Margin / EBIT`), high fixed-cost leverage amplifies EBIT rapidly past break-even—**until complexity costs strike**. When rapid growth outpaces systems and coordination, **diseconomies of scale** (bureaucratic layers, rework, exceptions, coordination drag) convert supposedly fixed overhead into runaway step-fixed expenses.

---

## 7. Working Capital Dynamics and Revenue Leakage

### The Cash Conversion Cycle (CCC)
Profitable P&Ls still go bankrupt if cash leaves faster than it arrives. The **Cash Conversion Cycle** measures how many days cash sits trapped in operations:

```text
CCC = DIO (Days Inventory Outstanding) + DSO (Days Sales Outstanding) − DPO (Days Payable Outstanding)
```

- **Positive CCC (`CCC > 0`):** Growth *consumes* working capital—you pay suppliers and payroll before customers pay invoices (common in hardware, wholesale, net-60 B2B services). Fast growth without working-capital financing can trigger cash insolvency right in the middle of a sales boom!
- **Negative CCC (`CCC < 0`) & Negative Working Capital:** Customers pay upfront before suppliers or ongoing delivery costs are paid—creating a structural **self-funding growth engine** that minimizes equity dilution. In commerce and hardware, canonical negative-CCC models include **Amazon, Costco, and classic build-to-order Dell** (`DPO > DIO + DSO`). In **annual-prepaid B2B SaaS**, upfront 12-month billing creates **Deferred Revenue** liabilities that generate structural **Negative Net Working Capital** ahead of delivery (by contrast, content-heavy subscription platforms like Netflix face large multi-year upfront content cash outlays despite monthly subscriber prepayments).

### Revenue Leakage Audit
Even sound pricing architectures lose an estimated **1%–5% of entitled revenue (often 5%–20%+ of EBITDA/EBITA)** in scaling firms through unmonitored operational leakage:

| Leakage Mechanism | Root Operational Cause | Structural Control |
|---|---|---|
| **Unenforced Price Escalations / Renewals** | Legacy contracts roll over automatically at outdated rates without CLM alerts. | Automated contract-lifecycle renewal and CPI/uplift triggers. |
| **Scope Creep & Unbilled Overages** | Delivery teams perform out-of-scope work or ignore usage caps without billing sync. | Automated metering tied directly to invoicing; formal change-order gates. |
| **Zombie Discounts** | Introductory promotional discounts never expire in billing systems. | Time-bound coupon expiry enforced programmatically in billing engine. |
| **Involuntary Churn** | Expired cards, soft bank declines, broken dunning workflows. | Automated smart retries, account-updater rails, proactive pre-expiry alerts. |
| **Billing & ERP Disconnection** | Manual spreadsheet handoffs between CRM, usage logs, and invoicing. | Single source of truth linking CPQ/CRM → Metering → Billing → GL. |

---

## 8. Durable Margin Protection: Connecting `G-BMA` to `C-PWR`

Unit economics measures **current** capture efficiency; **durability** measures whether margins survive three years of competitive entry. Inheriting Helmer's 7 Powers (`C-PWR`) and Fundamental Equation of Strategy:

```text
Helmer's Fundamental Equation of Strategy:
  Enterprise Value = M_0 × g × s × m
  Where M_0 = current market size, g = market growth factor, s = long-run market share,
        m = differential operating margin (driven structurally by Power).
  Conceptually: Value = Market Scale × Power.
```

Audit how the business model actively **compiles** margin into Power rather than merely hoping margins hold:
- Does growing volume lower unit COGS materially (**Scale Economies**)?
- Does each new customer lift retention or WTP for existing customers (**Network Economies**)?
- Does billing/workflow integration deepen migration barriers (**Switching Costs**)?
- Does our pricing/cost structure force incumbents to destroy core profits to match us (**Counter-Positioning**)?

---

## 9. RAG-Ready Operational Artifacts

### Business Model & Unit Economics Ledger (`G-BMA` / `G-UEM`)

| Field | Format / Values | Example |
|---|---|---|
| `value_configuration` | `Value_Chain` \| `Value_Shop` \| `Value_Network` \| `Shared_Access` \| `Hybrid` | `Value_Chain (SaaS) + AI Inference Variable Layer` |
| `budget_pool_targeted` | `Software/IT` \| `Labor/Services` \| `COGS/Procurement` \| `Discretionary` | `COGS/Procurement (recovered freight overcharges)` |
| `unit_of_value_vs_price` | Alignment audit (`Aligned` \| `Partially_Aligned` \| `Inverted`) | `Aligned: Base platform fee + tiered annual freight-spend band` |
| `gross_and_contribution_margin` | Exact GAAP GM% + Variable Contribution Margin% (dated) | `GM: 74% (after 11% AI/cloud + 15% onboarding/support COGS)` |
| `ltv_cac_payback` | Fully loaded CAC, Gross-Churn-discounted LTV, LTV:CAC, Payback mos | `CAC $9,600; Monthly ARPA $1,500; GM 74% → Payback 8.6 mos; 12% ann. gross churn + 15% disc → LTV $49.3k (5.1:1)` |
| `dol_and_ccc` | Operating leverage profile + Working Capital / CCC posture | `High DOL; Structural Negative Net Working Capital via annual upfront invoicing (deferred revenue)` |
| `leakage_and_moat_status` | Active leakage gaps + linked `C-PWR` margin defense | `"Leakage: 8% unbilled tier overages (fix via billing sync); Moat: Switching Costs"` |

---

## 10. Economic Failure Modes and Repair Moves

| Failure Mode | Mechanism | Observable Symptom | Targeted Repair Move |
|---|---|---|---|
| **High Revenue / Negative Margin** | Scaling customer acquisition where `P < Variable Cost` or LTV < CAC. | Exploding top-line ARR paired with accelerating cash burn per customer. | Freeze paid growth; re-price, strip variable serving costs, or pivot segment. |
| **LTV Infinity / Net-Churn Illusion** | Dividing ARPA × GM by Net Churn (≤0%) or unverified 2-month early churn. | Spreadsheet claims "infinite LTV" or "18:1 LTV:CAC" on 6 months of data. | Enforce **Gross Revenue Churn + discount rate `r`** (or capped 5-yr DCF) and matched cohort windows. |
| **Pricing–Value Inversion** | Charging per human seat for a product whose core value eliminates human seats. | Customer success reduces seat count and triggers contraction churn. | Migrate pricing metric to **Hybrid Base + Value/Usage Unit** (tasks, volume, savings). |
| **Working-Capital Squeeze (Growth Bankruptcy)** | Rapid revenue growth with `CCC >> 0` drains cash faster than profit arrives. | Profitable P&L running out of cash to meet payroll or inventory POs. | Shift to upfront deposits/annual prepay, negotiate supplier DPO, or secure dedicated working-capital credit. |
| **The Icarus Paradox (Miller, 1990)** | Over-extending the exact capability or margin engine that drove early success into rigid obsession. | Incumbent or scale-up doubles down on legacy pricing/margin model while counter-positioned rivals steal the market. | Run periodic Value-Curve & Counter-Positioning reviews (`C-PWR`, `F-POS`) before margins peak. |
| **Unpriced Compute / Services Creep** | Treating recurring AI inference, data APIs, or human onboarding labor as "R&D" instead of COGS. | Artificially inflated 80% deck GM% hiding real 45% contribution margin. | Reclassify all delivery-linked variable compute and labor honestly into COGS/Contribution Margin. |

---

## 11. Assistant Imitation Patterns

### Scenario 1: AI Startup Reporting "82% SaaS Gross Margin" and "Infinite LTV"
- **Naive AI Response:** *"An 82% gross margin and 115% Net Revenue Retention giving infinite LTV puts you in top-decile SaaS territory—aggressively increase CAC spend up to $40k per customer."*
- **VFC-Governed Response (Activating `G-BMA` / `G-UEM`):** *"Audit two dangerous accounting illusions before raising CAC spend: (1) **COGS Classification Check:** Are LLM inference bills, vector hosting, and the customer-onboarding engineers currently parked in R&D instead of COGS? Reclassifying them often drops true AI gross margin into the 45%–60% range, slashing affordable CAC immediately. (2) **LTV Guardrail:** Never divide by negative Net Churn (`NRR = 115%`) to claim infinite LTV. Recalculate LTV using **Gross Revenue Churn + a 12%–20% discount rate** (or a capped 5-year cohort DCF) and verify **CAC Payback** stays within your cash runway."*

### Scenario 2: Fast-Growing Physical / Managed Venture Running Out of Cash Despite 30% Gross Margin
- **Naive AI Response:** *"Since your business is profitable on paper, cut marketing spend slightly and wait for profits to accumulate."*
- **VFC-Governed Response (Activating `G-UEM`):** *"This is a **Cash Conversion Cycle (`CCC = DIO + DSO − DPO`)** trap, not merely a profitability issue. Paying suppliers in 15 days while carrying 45 days of inventory and collecting Net-60 customer invoices leaves cash trapped for 90 days on every dollar of growth—so growing faster actually accelerates cash exhaustion. Attack the CCC directly: require upfront customer deposits or milestone billing (cut DSO), negotiate Net-45/60 supplier terms (extend DPO), tighten inventory turns (cut DIO), and separate working-capital credit from equity burn."*

---

## 12. Boundary Discipline

Report G governs **value configuration, monetization logic, pricing metrics, cost structure, unit economics, working capital, and margin durability**. It hands off cleanly to:
- **Customer acquisition channels, sales motions, Magic Number, and retention execution** → [Report H](./h-go-to-market-architecture-and-commercial-motion.md) (*Go-to-Market Architecture*).
- **Delivery capacity, queueing bottlenecks, and production operations** → [Report I](./i-operating-model-delivery-systems-and-capability-design.md) (*Operating Model*).
- **Equity/debt financing instruments, dilution, Burn Multiple, and resource assembly** → [Report J](./j-capital-strategy-resource-assembly-and-strategic-resourcing.md) (*Capital Strategy*).
- **Financial distress diagnostics and turnaround triage** → [Report M](./m-venture-diagnostics-failure-modes-and-corrective-intervention.md) (*Venture Diagnostics*).

---

## 13. Source Conflict and Trade-off Map

- **Subscription Predictability vs. Usage-Based Value Alignment:** Fixed subscriptions please enterprise CFOs and maximize upfront negative working capital (annual prepay), while pure usage pricing maximizes value alignment and NRR expansion at the cost of revenue volatility and buyer "meter anxiety." **VFC Integration:** Use **Hybrid Base + Committed Usage Bands** whenever consumption varies materially across accounts—capturing upfront predictability *and* automatic expansion.
- **High Early Margin Capture vs. Penetration / Network Liquidity:** Extracting maximum price early maximizes immediate unit margin (`P − C`), but can starve network liquidity or slow adoption in winner-take-most categories. **VFC Integration:** Subsidize early pricing *only* with an explicit, dated path to positive unit economics (`G-UEM`) and verified `C-PWR` lock-in; never confuse subsidized volume with organic unit viability.

---

## 14. Doctrine Capsule

1. Separate **value creation (`WTP − SOC`)** from **value capture (`P − C`)**—revenue without positive contribution margin is merely subsidized throughput.
2. Classify the venture's true **value configuration** (Chain, Shop, Network, Shared Access) so margin ceilings and scaling curves match structural reality.
3. Align the **unit of price** directly to the **unit of value**; avoid per-seat traps where automation cannibalizes revenue.
4. Compute unit economics honestly: **Fully Loaded CAC**, true **COGS/Contribution Margin** (including AI inference and serving labor), and **Gross-Churn + Discount-Rate LTV** (never divide by negative Net Churn!).
5. Manage the **Cash Conversion Cycle (`DIO + DSO − DPO`)** deliberately—negative working capital funds growth without dilution; positive CCC can bankrupt profitable fast growers.
6. Audit **revenue leakage** (unbilled overages, zombie discounts, involuntary churn, missed escalations) before chasing expensive new logos.
7. Tie margin protection explicitly to **Helmer's 7 Powers (`C-PWR`)** and guard against **The Icarus Paradox** of over-extending yesterday's winning model.

---

## 15. What Report G Gives the Canon

Report G gives the canon its **economic-capture and unit-economics engine (`G-BMA` + `G-UEM`)**, converting offer value into honest financial physics. [Report H](./h-go-to-market-architecture-and-commercial-motion.md) next designs **Go-to-Market Architecture and Commercial Motion**—how attention, channels, sales motions, onboarding velocity, and expansion loops convert that economic model into repeatable commercial throughput.

---

## Primary Anchor Bibliography

- Osterwalder, A., & Pigneur, Y. (2010). *Business Model Generation*. Wiley.
- Stabell, C. B., & Fjeldstad, Ø. D. (1998). "Configuring Value for Competitive Advantage: On Chains, Shops, and Networks." *Strategic Management Journal*, 19(5), 413–437.
- Brandenburger, A. M., & Stuart, H. W. (1996). "Value-Based Business Strategy." *Journal of Economics & Management Strategy*, 5(1), 5–24.
- Helmer, H. (2016). *7 Powers: The Foundations of Business Strategy*. Deep Strategy.
- Miller, D. (1990). *The Icarus Paradox: How Exceptional Companies Bring About Their Own Downfall*. HarperBusiness.
- Nagle, T. T., Müller, G., & Gruyaert, E. (2023). *The Strategy and Tactics of Pricing* (7th ed.). Routledge.
- Damodaran, A. (2012). *Investment Valuation* (3rd ed.). Wiley.
- Mauboussin, M. J. (2012). "The True Measures of Success." *Harvard Business Review*, 90(10), 46–56.
- Mauboussin, M. J., & Callahan, D. (2016 [orig. 2002]). *Measuring the Moat: Assessing the Magnitude and Sustainability of Value Creation*. Credit Suisse Global Financial Strategies.
- FASB Accounting Standards Codification (ASC 606 — *Revenue from Contracts with Customers*).
