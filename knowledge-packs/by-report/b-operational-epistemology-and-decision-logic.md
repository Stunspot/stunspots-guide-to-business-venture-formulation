---
type: Reference
title: "B. Operational Epistemology and Decision Logic"
description: "Establishes assumption stacks, Knightian uncertainty discipline, five-tier revealed-preference grading (Tier 0–4), pretotyping, and Type 1/Type 2 reversibility thresholds (B-ASM, B-EVD)."
tags:
  - venture-formulation
  - enterprise-systems
  - operational
  - epistemology
  - decision
  - logic
  - b-asm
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
  - id: zenodo-canon
    resource: "https://doi.org/10.5281/zenodo.21039191"
    title: "Stunspot's Guide to Business Venture Formulation (Zenodo archive)"
    author: "human:stunspot"
  - id: primary-anchor-bibliography
    resource: "Curated Primary Anchor Bibliography in Report B (10 canonical works)"
    title: "Primary Anchor Bibliography"
x-cd-canon: "Stunspot's Guide to Business Venture Formulation"
x-cd-canon-version: "1.2"
x-cd-report-code: "B"
x-cd-artifact-id: "B-ASM"
x-cd-volume: "Volume 1. A-E — Foundational Reality Layers"
---
# B. Operational Epistemology and Decision Logic

## 1. Abstract

Report B establishes the **epistemic operating system** of the Venture Formulation Canon. Early ventures rarely collapse solely from insufficient capital or poor effort; they fail when founders, operators, and investors commit irreversible resources to claims they have not earned through disciplined inference. Grounded in Frank Knight's distinction between measurable risk and radical uncertainty, Truman Bewley's Knightian decision theory, Rita McGrath & Ian MacMillan's discovery-driven planning, the "entrepreneurs as scientists" framework (Camuffo et al.), and revealed-preference validation, Report B turns early-stage judgment into an auditable discipline of decomposing assumption stacks, grading evidence by real sacrifice, sizing proof to decision reversibility, and enforcing pre-committed pivot or kill thresholds.

---

## 2. Inherited Foundations from Report A

- **From [Report A](./a-venture-ontology-and-enterprise-reality.md) (`A-ONT`):** A venture spans six interacting enterprise frames (value creation, value capture, coordination, resource conversion, legitimacy, and adaptive discovery). Claims inside each frame carry distinct failure modes and cannot be validated with a single generic proxy.
- **Operational Bridge:** Where [Report A](./a-venture-ontology-and-enterprise-reality.md) defines *what* a venture is, Report B defines *how we know* whether any claim about those six frames is warranted enough to justify commitment.

---

## 3. Governing Question and Foundational Thesis

**Thesis:** A venture under uncertainty is a hierarchical stack of falsifiable assumptions, not a monolithic idea to be defended by conviction. Warranted commitment scales proportionally to **decision irreversibility** and **revealed behavioral sacrifice**, never to narrative fluency, social enthusiasm, or prestige signals.

**Governing Question:** *Which stacked assumptions must hold for this venture to work, what kind of uncertainty governs each one, what tier of revealed evidence currently supports or disconfirms them, and does that evidence earn this specific irreversible or reversible commitment?*

---

## 4. The Venture as a Layered Assumption Stack

Treating a venture as a single big bet hides where fragility actually lives. Epistemic discipline decomposes every venture thesis into four stacked layers—where failure in a lower layer invalidates plans built above it:

| Assumption Layer | Core Question | Primary Grounding Mode | Cascade Impact if False |
|---|---|---|---|
| **1. Behavioral / Demand** | Does a costly, recurring struggle exist strongly enough to overcome habit and anxiety? | Direct observation of current workarounds and revealed sacrifice. | Fatal: destroys downstream offer, GTM, and scaling logic. |
| **2. Technical / Delivery** | Can a solution satisfy the problem's functional, reliability, and latency constraints? | Working prototypes, technical spikes, production benchmarks. | Blocks delivery or forces expensive architectural rewrites. |
| **3. Market / Economic** | Can the solution be acquired, delivered, and priced with positive unit economics (`P > C`, viable payback) inside a reachable segment? | Real-cohort pricing tests, CAC/margin accounting, competitive structure audit. | Produces revenue without viability ("burning machine"). |
| **4. Institutional / Strategic** | Will regulators, incumbents, channels, and partners permit sustainable capture and scale? | Legal/regulatory review, partner terms, structural power analysis. | Triggers compliance walls, platform cutoffs, or margin arbitrage. |

Every load-bearing assumption is scored along four diagnostic axes (McGrath & MacMillan, 1995):
- **Fragility:** How severely does a small deviation break the venture?
- **Importance (Leverage):** How much total enterprise value depends on this claim?
- **Observability:** How cheaply and quickly can the claim be tested against reality?
- **Reversibility:** How costly is recovery if the claim proves false after commitment?

**Testing Priority Rule:** Target the **highest-fragility, highest-importance, lowest-evidence** assumptions first—not the easiest technical tasks or most flattering narratives.

---

## 5. Topology of Uncertainty: Risk vs. Knightian Uncertainty

Disciplined operators classify *how* they do not know before selecting a decision method (Knight, 1921):

- **Measurable Risk:** Outcome probabilities can be estimated reliably from stable historical distributions (e.g., credit-card processing defaults on mature cohorts, actuarial equipment failure). Managed via statistical modeling, pricing buffers, and insurance.
- **Knightian (Radical) Uncertainty:** Outcome distributions are unknown or non-stationary because the venture, product-market pairing, or structural regime is effectively novel (`n = 1`). Standard point-forecast spreadsheets produce **false precision** here.

Under Truman Bewley's (2002) formalization of Knightian decision theory, a rational agent holds not one prior probability distribution, but a **set of plausible distributions** `F`. An **irreversible** new commitment strictly dominates the status quo only when it remains acceptable across the plausible set—creating disciplined **inertia on irreversible bets** until new evidence narrows the set `F`. Crucially, Bewley inertia governs *irreversible commitments* (Type 1 doors), **not** cheap reversible probes (Type 2 doors), which exist specifically to shrink `F` rapidly!

### Reducible (Epistemic) vs. Irreducible (Aleatory) Uncertainty

| Uncertainty Domain | Example Question | Reducibility | Correct Epistemic Move |
|---|---|---|---|
| **Technical** | Can our model hit <200ms latency at target cost? | High (Epistemic) | Build a narrow technical spike; measure directly. |
| **Behavioral / Demand** | Will target buyers pay and change workflow? | Moderate–High (Epistemic) | Run revealed-preference tests (pre-orders, pilots, deposits). |
| **Market / Competitive** | How fast will incumbents match pricing? | Moderate | Analyze structural incentives and counter-positioning ([Report C](./c-market-structure-power-and-strategic-environment.md)). |
| **Macro Timing** | Will enterprise adoption tip in 12 vs. 36 months? | Low (Largely Aleatory) | Preserve runway optionality; tie spend to adoption triggers rather than calendar forecasts. |
| **Regulatory / Political** | Will an unpassed bill enact strict licensing rules? | Low | Build modular compliance contingencies; avoid betting survival on one legislative outcome. |

Confusing irreducible uncertainty for reducible uncertainty wastes runway on endless analysis theater; treating reducible uncertainty as irreducible surrenders controllable failure to blind luck.

---

## 6. Evidence Hierarchy: Stated vs. Revealed Preference

Evidence quality is measured by its distance from **costless talk** (surveys, polite praise, hypothetical willingness-to-pay) to **costly revealed sacrifice** (Samuelson, 1938; Fitzpatrick, 2013; Savoia, 2019).

Because point-scoring heuristics (such as Alberto Savoia's informal Skin-in-the-Game points) can distort comparisons if treated as fungible currency—for example, treating 60 minutes of polite chat as equivalent to a binding cash deposit—the VFC enforces an **ordinal five-tier Evidence-Commitment Ladder**:

| Evidence Tier | Label | Concrete Behavioral Examples | Epistemic Weight & Permissible Commitment |
|---|---|---|---|
| **Tier 0** | **Stated Opinion / Compliment** | *"Great idea!"*, hypothetical survey answers, social media likes, investor/accelerator applause. | **Zero demand warrant.** May inspire inquiry; licenses zero buildout or hiring. |
| **Tier 1** | **Unpriced Exploration / Time** | Clicking a fake-door ad, downloading a guide, taking a discovery call, free trial sign-up. | **Weak–Moderate interest signal.** Licenses cheap prototypes and deeper discovery—not scaling. |
| **Tier 2** | **Reputational / Access Sacrifice** | Introducing the team to a budget holder, sharing real proprietary workflow data, granting co-branded case-study permission, signing a specific pilot charter. | **Moderate–High validation.** Licenses scoped MVP or paid-pilot build. |
| **Tier 3** | **Binding Initial Economic Commitment** | Non-refundable deposit, paid pilot fee, signed purchase order, annual contract prepayment, retiring a legacy workaround. | **Strong commercial warrant.** Licenses targeted delivery and initial GTM iteration. |
| **Tier 4** | **Repeated Unsubsidized Cohort Retention** | Multi-cycle renewals, organic referrals, unprompted expansion spend after introductory discounts expire. | **Decisive market warrant.** Licenses repeatable GTM investment and stage-gate scaling ([Report E](./e-venture-states-stage-transitions-and-scaling-logic.md)). |

**Prestige Contamination Rule:** Elite investor interest, awards, press coverage, or accelerator admission are **Tier 0 proxies for customer demand**—they measure capital-market sentiment, never customer pull.

---

## 7. Hypothesis Construction, Falsification, and Pretotyping

Following the **Entrepreneurs as Scientists** paradigm (Camuffo et al., 2020), disciplined operators treat a venture strategy as a testable theory executing an explicit cycle:

1. **Abduction:** Formulate an explicit causal theory linking a specific customer struggle to a proposed value-creation/capture mechanism.
2. **Deduction:** Derive the exact `"what must be true"` conditions (measurable predictions and explicit disconfirming thresholds) *before* collecting data.
3. **Testing & Induction:** Run the cheapest test capable of falsifying the highest-fragility assumption, then update belief systematically.

### Pretotyping Before Over-Building
To avoid building an expensive Minimum Viable Product nobody wants, test desirability before full functionality using lightweight **pretotypes** (Savoia, 2019):
- **Fake Door / Painted Door:** Measure real click-through and checkout-intent drop-off on a specific value proposition and price point before coding the backend (clearly disclosing waitlist/unavailability to preserve trust).
- **Concierge / Wizard-of-Oz:** Deliver the promised output manually behind the scenes to test willingness to pay and workflow integration before automating.
- **Pinocchio / Mock Artifact:** Put a non-functional physical or interactive proxy into real daily routines to verify whether users actually reach for it.
- **Pre-Sale / Paid Pilot Charter:** Require an upfront payment or formal acceptance criteria tied to a scoped outcome before engineering full scale.

**Informative Testing Rule:** An experiment is informative only when a **negative result would actually change your next decision**. Tests designed so every outcome can be spun as `"great learning"` are validation theater.

---

## 8. Decision Thresholds: Reversibility, Real Options, and Kill Criteria

Warranted commitment scales with **irreversibility** (Jeff Bezos's Type 1 / Type 2 distinction):

| Decision Class | Characteristics | Required Evidence Standard | Governance Tempo & Owner |
|---|---|---|---|
| **Type 2 (Two-Way Door)** | Reversible at low financial, operational, and reputational cost (e.g., landing-page copy, pricing experiment, pilot workflow). | Directional evidence (Tier 1–2); 60%–70% confidence sufficient. | Fast; delegated to single accountable operator. |
| **Type 1 (One-Way Door)** | Irreversible or highly costly to unwind (e.g., core legal/cap-table structure, hardware tooling, long-term lease, major acquisition, public brand re-architecture). | High corroborating evidence (Tier 3–4) surviving pessimistic scenarios (Bewley stress test) + pre-mortem. | Deliberate; senior leadership / board review with explicit contingency. |

### Real-Options Stage Gating & Pre-Committed Disengagement
Manage early-stage capital as a sequence of **real options** (McGrath, 1999): each tranche purchases the *right*, not the obligation, to expand investment once specified uncertainty drops.

- **Pre-Registered Kill / Pivot Criteria:** Define quantitative thresholds *before* launching an experiment or stage tranche (e.g., *"If fewer than 3 of 15 qualified target buyers sign a paid $5,000 pilot within 60 days, halt buildout and pivot segment or kill"*).
- **Probability-Weighted Expected Value Check:** Before deploying capital into a milestone, test whether resolving the targeted uncertainty materially increases the probability-weighted value of the venture relative to cost—avoiding expensive tests that barely move survival odds.
- **Bayesian Surprise Discipline:** Internal narrative coherence is not external truth. Track **Decision Journals** (recording predictions and priors at decision time to defeat hindsight bias) and run **Pre-Mortems** (Klein, 2007—assuming the venture failed 12 months from now and enumerating the most plausible causes before committing). If an experiment cycle produces zero surprises, the test likely lacked falsifying power.
- **Decouple Project Failure from Team Competence:** Reward teams that invalidate a doomed assumption cheaply and disengage cleanly; punishing honest disconfirmation trains organizations to manufacture false positives.

---

## 9. RAG-Ready Operational Artifacts

### Assumption Stack Ledger (`B-ASM`)

| Field | Format / Values | Example |
|---|---|---|
| `assumption_id` | `ASM-01`, `ASM-02`, ... | `ASM-01` |
| `layer` | `Behavioral` \| `Technical` \| `Market/Economic` \| `Institutional` | `Behavioral` |
| `claim` | Falsifiable statement of what must be true | `"Mid-market controllers spend >6 hrs/mo on manual multi-entity reconciliation and will pay $1,500/mo to cut it by 80%."` |
| `uncertainty_type` | `Measurable_Risk` \| `Knightian_Reducible` \| `Irreducible` | `Knightian_Reducible` |
| `fragility_importance` | `Critical` \| `High` \| `Medium` \| `Low` | `Critical` |
| `decision_door` | `Type_1_Irreversible` \| `Type_2_Reversible` | `Type_1_Irreversible (gating $400k engineering build)` |
| `falsifying_test` | Exact experiment + sample + timeframe | `"15 target CFO/controller outreach calls + concierge pilot offer at $1,500/mo over 45 days"` |
| `pass_pivot_kill_gate` | Pre-registered numeric threshold | `Pass: ≥4 paid pilots; Pivot: <4 but strong alternate pain; Kill: ≤1 after segment check` |

### Evidence-Commitment Record (`B-EVD`)

| Field | Format / Values | Example |
|---|---|---|
| `assumption_ref` | Links to `B-ASM` ID | `ASM-01` |
| `evidence_tier` | `Tier_0` to `Tier_4` | `Tier_3 (Binding Initial Economic Commitment)` |
| `observed_behavior` | Specific sacrifice / metric observed (dated) | `"5 of 14 controllers signed 90-day $1,500/mo concierge pilot POs (2026-11-15)"` |
| `disconfirming_signals` | Anomalies, objections, or failed sub-cohorts | `"3 prospects blocked by NetSuite SSO requirement; 2 cited Q4 freeze"` |
| `prior_update` | Direction and magnitude of belief revision | `"Upgraded demand warrant; flagged ERP SSO as new Critical Technical/GTM assumption (ASM-07)"` |
| `licensed_action` | Next commitment legitimately unlocked | `"Authorize scoped v1 engineering build + NetSuite SSO spike"` |

---

## 10. Epistemic Failure Modes and Repair Moves

| Failure Mode | Mechanism | Operational Consequence | Targeted Repair Move |
|---|---|---|---|
| **Intuition Theater** | Substituting founder charisma and narrative coherence for tested priors. | Capital committed to unverified assumptions; fragile strategy. | Force explicit `B-ASM` stack with falsifiable predictions before budget release. |
| **Stated-as-Revealed Collapse** | Treating surveys, waitlists, or polite praise (Tier 0–1) as purchase demand (Tier 3–4). | Product launches to silence despite glowing early feedback. | Demand costly sacrifice (deposits, data access, workflow switch, renewals). |
| **Prestige Contamination** | Reading top-tier investor, media, or accelerator backing as customer validation. | Premature scaling on capital momentum rather than market pull. | Classify all non-customer prestige signals strictly as Tier 0 demand evidence. |
| **Sunk-Cost Escalation** | Continuing spend to justify past investment despite disconfirming data. | Zombie projects consume runway and leadership focus. | Enforce pre-registered kill/pivot gates audited by an independent reviewer. |
| **False Precision** | Building 5-year decimal financial models under Knightian uncertainty. | Management mistakes spreadsheet arithmetic for reality. | Replace point projections with assumption-sensitivity bands and stage-gate milestones. |
| **Metric / Validation Theater** | Designing soft tests that cannot fail or reporting vanity totals (sign-ups, clicks). | High perceived progress while survival probability stays flat. | Require every test to pass the decision-change rule: *"What result stops us?"* |
| **Door Misclassification** | Applying Type 1 bureaucracy to Type 2 experiments, or Type 2 haste to Type 1 bets. | Either fatal slowness or catastrophic irreversible lock-in. | Explicitly tag every consequential decision `Type_1` or `Type_2` in the Decision Log. |
| **Over-Testing Irreducibles** | Spending months researching aleatory timing/macro uncertainty that cannot be resolved ex ante. | Paralysis and missed market window. | Separate reducible from irreducible uncertainty; use cheap options and triggers for irreducibles. |

---

## 11. Assistant Imitation Patterns

### Scenario 1: Survey Validation Before Major Buildout
- **Naive AI Response:** *"78% of your 200 survey respondents said they would definitely pay $49/month—that is strong validation! Go ahead and hire two engineers to build the full platform."*
- **VFC-Governed Response (Activating `B-ASM` & `B-EVD`):** *"Hold the engineering hire—that survey is **Tier 0 (Stated Opinion)** evidence subject to severe hypothetical and social-desirability bias, while hiring two engineers is a costly **Type 1–adjacent** burn commitment. Before committing headcount, run a **Tier 3 revealed-preference test**: offer a scoped concierge pilot or paid founding-member prepayment at $49/month to those same respondents with an explicit pre-registered gate (e.g., ≥10% paid conversion within 21 days)."*

### Scenario 2: Evaluating a Stalled Corporate Venture After Sunk Investment
- **Naive AI Response:** *"Since you've already invested $1.8M over 14 months, you shouldn't waste that work—try extending the pilot another two quarters with a new marketing campaign."*
- **VFC-Governed Response (Activating `B-ASM` & `B-EVD`):** *"Past $1.8M spend is a sunk cost and provides zero forward warrant. Audit the assumption stack: if 14 months of pilots produced zero **Tier 3–4** paid renewals or workflow replacements, adding marketing spend risks **iatrogenic escalation**. Separate the team's competence from the thesis, identify the single unvalidated critical assumption, and either run one bounded 30-day falsification test with a hard kill gate or execute a disciplined disengagement now to redeploy capital."*

---

## 12. Boundary Discipline

Report B governs **epistemic reasoning, evidence grading, and decision thresholds** across uncertainty. It remains distinct from:
- **What the venture object is** → [Report A](./a-venture-ontology-and-enterprise-reality.md) (*Venture Ontology*).
- **External industry structure and competitive power** → [Report C](./c-market-structure-power-and-strategic-environment.md) (*Market Structure*).
- **Customer behavior, Jobs-to-be-Done, and demand mechanics** → [Report D](./d-customer-reality-demand-formation-and-opportunity-intelligence.md) (*Customer Reality*).
- **Stage-gate progression from Concept to Scale** → [Report E](./e-venture-states-stage-transitions-and-scaling-logic.md) (*Venture States & Scaling Logic*).
- **Ongoing operating dashboards and cadence reviews once repeatable logic is chosen** → [Report N](./n-execution-control-measurement-systems-and-institutional-artifacts.md) (*Execution Control*).

---

## 13. Source Conflict and Trade-off Map

- **Scientific Falsification (Camuffo et al.; Popper) vs. Entrepreneurial Conviction / Vision:** Strict falsification kills fragile bad ideas early, yet breakthrough "future vision" innovations can initially fail naive customer surveys because buyers cannot imagine an unfamiliar category. **VFC Integration:** Never reject an idea solely on Tier 0 survey skepticism, and never fund irreversible scale solely on vision. Test visionary concepts via concrete behavioral prototypes, analog workarounds, and staged real options that keep early burn bounded while proving real pull.
- **Bewley Ambiguity Inertia vs. Lean Bias for Action:** Excessive caution stalls learning; reckless speed locks in fatal errors. **VFC Integration:** Partition strictly by reversibility—bias for high-velocity action on **Type 2** probes; enforce Bewley stress-testing and high evidence tiers on **Type 1** commitments.

---

## 14. Doctrine Capsule

1. Decompose every venture narrative into a **four-layer assumption stack** (`Behavioral → Technical → Market/Economic → Institutional`) before allocating capital.
2. Distinguish **measurable risk** from **Knightian uncertainty**, and **reducible** from **irreducible** uncertainty.
3. Grade all evidence on the **five-tier Revealed-Preference Ladder (`Tier 0`–`Tier 4`)**; treat opinions, surveys, and investor prestige strictly as Tier 0 demand evidence.
4. Test the **most fragile, highest-leverage assumption first** with the cheapest falsifying pretotype.
5. Enforce **pre-registered pass/pivot/kill criteria** before running any test so outcomes cannot be retroactively rationalized.
6. Size proof to **reversibility**: move fast on Type 2 reversible probes; require Tier 3–4 evidence and Bewley stress-testing on Type 1 irreversible bets.
7. Maintain **Decision Journals** and run **Pre-Mortems** to defeat hindsight bias and sunk-cost escalation.
8. Kill invalidated theses cleanly without punishing the operators who surfaced disconfirming truth.

---

## 15. What Report B Gives the Canon

Report B supplies the canon's **inferential immune system (`B-ASM` + `B-EVD`)**, immunizing every subsequent domain against vanity validation, false precision, and sunk-cost drift. [Report C](./c-market-structure-power-and-strategic-environment.md) next maps the **external competitive arena**—market structure, aggregation power, operating leverage, substitution elasticity, and durable strategic moats—that bounds what any validated venture can actually capture.

---

## Primary Anchor Bibliography

- Knight, F. H. (1921). *Risk, Uncertainty, and Profit*. Houghton Mifflin.
- Samuelson, P. A. (1938). "A Note on the Pure Theory of Consumer's Behaviour." *Economica*, 5(17), 61–71.
- Bewley, T. F. (2002). "Knightian Decision Theory: Part I." *Decisions in Economics and Finance*, 25(2), 79–110.
- McGrath, R. G., & MacMillan, I. C. (1995). "Discovery-Driven Planning." *Harvard Business Review*, 73(4), 44–54; and (2009) *Discovery-Driven Growth*. Harvard Business Press.
- McGrath, R. G. (1999). "Falling Forward: Real Options Reasoning and Entrepreneurial Failure." *Academy of Management Review*, 24(1), 13–30.
- Camuffo, A., Cordova, A., Gambardella, A., & Spina, C. (2020). "A Scientific Approach to Entrepreneurial Decision Making: Evidence from a Randomized Control Trial." *Management Science*, 66(2), 564–586.
- Fitzpatrick, R. (2013). *The Mom Test: How to Talk to Customers & Learn If Your Business Is a Good Idea When Everyone Is Lying to You*. CreateSpace.
- Savoia, A. (2019). *The Right It: Why So Many Ideas Fail and How to Make Sure Yours Succeed*. HarperOne.
- Klein, G. (2007). "Performing a Project Premortem." *Harvard Business Review*, 85(9), 18–19.
- Kahneman, D. (2011). *Thinking, Fast and Slow*. Farrar, Straus and Giroux.
