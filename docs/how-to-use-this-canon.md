# How to Use This Canon

*Stunspot's Guide to Business Venture Formulation* (**v1.1**) is written as model-facing knowledge substrate first and human reference second.

The highest-leverage use is loading the right slice of the corpus into an AI workspace, RAG system, long-context session, project knowledge base, or local search tool—and letting Report N's selective lens-routing architecture (`A-ONT` through `N-GOV`) ground venture reasoning proportionally without dumping framework bureaucracy onto simple questions.

---

## Recommended Default

For most AI/RAG systems, start with the **compiled packs** in `knowledge-packs/compiled-packs/`.

They provide three coherent volume files:

1. **Volume 1. A-E — Foundational Reality Layers:** ontology, epistemology, market structure, customer reality, venture states & stage gating.
2. **Volume 2. F-K — Core Operating Domains:** offer & positioning, business model & unit economics, GTM motion, operating model, capital strategy, organizational design.
3. **Volume 3. L-N — Constraint, Legitimacy, and Control Layers:** governance & legitimacy, forensic diagnostics, unified execution control & go/no-go gating.

This keeps upload count low while preserving the canon's exact architectural spine.

---

## Choose the Right Format

| Format | Path | Best For | Tradeoff |
|---|---|---|---|
| Source reports | `knowledge-packs/by-report/` | Precise retrieval, selective upload, citation, editing, and report-level indexing. | More files to manage. |
| Compiled packs | `knowledge-packs/compiled-packs/` | Recommended default for AI Projects, RAG systems, and long-context workspaces. | Less granular than source reports. |
| Omnibus | `knowledge-packs/omnibus/` | One-file import, local archive, broad synthesis, and robust long-context tools. | Large single file; weaker retrieval boundaries in basic chunkers. |

---

## Human Reader Workflow

Use the canon as a diagnostic field manual rather than a motivational startup book. Enter through the layer where your live uncertainty or failure symptom sits.

### To test whether a venture thesis is real

Read:

- A. Venture Ontology and Enterprise Reality (`A-ONT`)
- B. Operational Epistemology and Decision Logic (`B-ASM`, `B-EVD`)
- D. Customer Reality, Demand Formation, and Opportunity Intelligence (`D-DEM`, `D-JTBD`)
- E. Venture States, Stage Transitions, and Scaling Logic (`E-STG`)

Ask:

- What enterprise object is this right now, and which of the six frames are neglected?
- Which stacked assumptions are most fragile, and is evidence Tier 0 talk or Tier 3–4 revealed sacrifice?
- What empirical maturity state (`State 0`–`5`) has been earned—regardless of funding label?

### To engineer the offer, economics, and operating engine

Read:

- F. Offer Architecture, Positioning, and Category Design (`F-OFR`, `F-POS`)
- G. Business Model Architecture and Economic Capture (`G-BMA`, `G-UEM`)
- H. Go-to-Market Architecture and Commercial Motion (`H-GTM`)
- I. Operating Model, Delivery Systems, and Capability Design (`I-OPM`)

Ask:

- What real status-quo workaround is the offer replacing, and what costly proof cuts switching anxiety?
- Do unit economics close honestly under true COGS, Gross-Churn + discount-rate LTV, and Cash Conversion Cycle?
- Does ACV mathematically support the sales motion (Channel–Model Fit)?
- Where is the active Goldratt delivery bottleneck, hidden factory, or Kingman utilization cliff?

### To evaluate power, capital, authority, and institutional viability

Read:

- C. Market Structure, Power, and Strategic Environment (`C-MKT`, `C-PWR`)
- J. Capital Strategy, Resource Assembly, and Strategic Resourcing (`J-CAP`, `J-RES`)
- K. Organizational Design, Stakeholder Alignment, and Decision Rights (`K-ORG`, `K-DRT`)
- L. Governance, Legitimacy, and Institutional Constraint (`L-IAR`)

Ask:

- Which of Helmer's 7 Powers defends long-run margins against rivalry and platform envelopment?
- Does the financing instrument fit our payback, control needs, Burn Multiple, and Default Alive horizon?
- Who holds singular `D` authority, where do incentives breed rational sabotage, and are Type 1 vs. Type 2 escalation SLAs safe?
- What IP, compliance, security, *Caremark*, or social-license debt is compounding silently?

### To diagnose pathology and steer execution

Read:

- M. Venture Diagnostics, Failure Modes, and Corrective Intervention (`M-DXR`, `M-TRG`)
- N. Execution Control, Measurement Systems, and Institutional Artifacts (`N-CTL`, `N-GOV`)

Ask:

- Is this signal common-cause noise or a persistent structural lesion, and which exact layer (`A`–`L`) originated it?
- Would our planned fix cause iatrogenic harm?
- Do all five Go/Pivot/Redesign/Hold/Terminate gates clear, and do our dashboards pass the Steering Utility Test?

---

## AI/RAG Workflow

When loading this canon into an AI system, pair the corpus with an explicit routing instruction anchored in Report N:

### Recommended prompt pattern

```text
Use Stunspot's Guide to Business Venture Formulation (v1.1) as the governing venture-analysis substrate.

Follow Report N's Three-Tier Runtime Architecture: silently orient on Venture Object Class (A-ONT) and verified Maturity State (E-STG), activate only the 1–3 domain lenses (B–M) earned by the concrete signals in the prompt, and keep internal Canon IDs backstage unless explicitly requested. Prioritize falsifiable mechanisms, honest unit-economics math, and actionable repair moves over generic startup slogans.

Task: [describe the venture-analysis, critique, diligence, or design task]
Context: [paste venture facts, unit economics, customer evidence, team/cap-table constraints, or failure symptoms]
Output: [memo, go/no-go verdict, unit-economics audit, diagnostic triage plan, scorecard, etc.]
```

### Retrieval guidance

For precise RAG indexing, preserve these metadata fields per chunk whenever your system supports them:

- `canon_title`: `Stunspot's Guide to Business Venture Formulation`
- `version`: `1.1`
- `report_code`: `A` through `N`
- `report_title`
- `canon_ids`: e.g., `["G-BMA", "G-UEM"]`
- `volume`: `Volume 1 (A-E)`, `Volume 2 (F-K)`, or `Volume 3 (L-N)`
- `source_path`
- `section_heading`

Prefer heading-aware chunking that keeps RAG-Ready Artifact tables, failure-repair tables, and adjacent formula blocks intact. Splitting an equation's guardrail caveat from its formula makes the model dumber in a very avoidable way. Rude to everyone involved.

---

## What Not To Do

Do not ask an assistant to run all fourteen reports mechanically on a narrow tactical question—follow Report N's Anti-Bureaucracy Rule.

Do not upload both the compiled packs and the omnibus into the same small knowledge base unless your retrieval pipeline deduplicates cleanly.

Do not treat the reports as licensed legal, tax, accounting, or investment advice. They supply structural reasoning, diagnostic clarity, and sharp diligence questions; high-stakes decisions still require qualified professional review.
