# Changelog

## v1.2 — 2026-12-24

Open Knowledge Format (OKF) v0.3 native bundle adoption, inter-report concept graph cross-linking, and deterministic build/parity verification across all packs and manifests.

- **OKF v0.3 Native Knowledge Bundle (`knowledge-packs/by-report/`):**
  - Established `knowledge-packs/by-report/` as the self-contained OKF v0.3 bundle root (`index.md` with `okf_version: "0.3"`, `license: CC-BY-4.0`, and four-part/volume progressive-disclosure catalog; frontmatter-free `log.md`).
  - Kept `compiled-packs/` and `omnibus/` outside the OKF bundle root so OKF-aware agents never double-ingest derived tiers.
  - Added conformant YAML 1.2 frontmatter (`type: Reference` for 12 foundational/domain canons and `type: Playbook` for 2 diagnostic/execution workflow reports `M, N`, plus `title`, `description`, `tags`, `status: stable`, `generated`, `verified`, 91 internal `/<slug>.md` `sources` lineage edges, Zenodo DOI, exact Primary Anchor Bibliography counts, and `x-cd-*` metadata) across all 14 source reports.
  - Converted 142 standalone inter-report prose mentions into relative Markdown links (`./<slug>.md`), verified 100% prose-identical to v1.1 `HEAD` and `0 errors, 0 warnings, 0 info` under upstream OKF `validate.py --strict`.
- **Deterministic Build & Parity Enforcement (`scripts/build_and_verify.py`):**
  - Added `scripts/build_and_verify.py` (`--build` / `--check`) and deterministically regenerated `by-report/index.md`, all 3 compiled packs (`345 KB`), and the omnibus (`344 KB`) with YAML frontmatter stripped, intra-file links mapped to GFM anchors, cross-volume links mapped to `../by-report/...`, and pure LF (`
`) line endings enforced.
  - Reconciled all counts, verified sizes, and `v1.2` (`2026-12-24`) metadata across manifests, citation metadata, support docs, README, and GitHub Pages docs.
- **AI/Web Discovery & CI Automation Standards:**
  - Added `docs/llms.txt` (`llmstxt.org` index), root `AGENTS.md` (cross-harness agent contract), `context7.json` (deduplicated indexing rules), and `.zenodo.json` (`cc-by-4.0` archival metadata).
  - Added Schema.org `Dataset` JSON-LD, `rel="canonical"`, `rel="alternate"` (`llms.txt`), `jekyll-sitemap`, `docs/robots.txt`, and `.github/workflows/verify-canon.yml` CI verification gate.

## v1.1 — 2026-12-22

Comprehensive substantive-accuracy, financial-math, legal-precision, citation-hygiene, packaging, and architectural unification pass across all 14 source reports, compiled packs, omnibus, and repository metadata.

- **Repository & Packaging Hygiene:**
  - Removed accidental duplicate `README copy.md` carrying obsolete `CC BY-NC-SA 4.0` license terms and removed non-public `COPY_CONTEXT.md`.
  - Fixed broken scheme-less `(stunspot.com/#guides)` link in `README.md`, reconciled license strictly to `CC BY 4.0` across all metadata and `docs/knowledge-packs.md` (which still carried an obsolete `CC BY-NC-SA 4.0` JSON snippet), and removed stale placeholder notes about brand hero assets now shipped in `docs/assets/brand/`.
  - Restored complete file index and clean source-to-output mapping in `MANIFEST.md` and synchronized `manifest.json`, `CITATION.cff`, `STATUS.md`, `README.md`, `docs/`, and `knowledge-packs/README.md` (removing raw `[[KNOWLEDGE] - ...]` bracket labels).
  - Fixed copy-pasted out-of-scope *"macroeconomic"* boilerplate in `SECURITY.md` to fit business venture formulation cleanly.
  - Standardized compiled-pack and omnibus headings, generated valid GFM TOC anchors, and deterministically regenerated all 3 compiled packs and the omnibus from the 14 canonical source reports with pure LF line endings.
- **Substantive Factual, Financial, Legal & Structural Repairs (Reports A–N):**
  - **Report A:** Replaced broken `![][image1]` Google Docs placeholder with exact Brandenburger & Stuart surplus identity (`Total Value Created = WTP − SOC`, `Firm Capture Ratio = (P − C) / (WTP − SOC)`), purged Web3 `"on-chain"`/`Asset Integrity` blog leaks and ungrounded SaaS cost percentages.
  - **Report B:** Replaced contradictory arithmetic SITG point weights with a calibrated 5-tier ordinal Evidence-Commitment Ladder, scoped Bewley inertia strictly to irreversible Type 1 bets so reversible Type 2 probes are never paralyzed, and fixed punctuation/typo defects.
  - **Report C:** Replaced raw LaTeX with plain-text/Unicode formulas, clarified `DOL` applies to Operating Income (EBIT) and monopoly pricing sets `MR = MC` (Lerner index), corrected Helmer's *7 Powers* Cornered Resource fiat/Network/Counter-Positioning definitions, and tempered overstatement that contradicted Reports A and D.
  - **Report D:** Fixed inverted economics on Recurring Annoyance (`High price sensitivity`, not low), removed stale 2024–2025 marketing-blog statistics, and purged mismatched game-dev archive citations for *The Mom Test*.
  - **Report E (Major Structural Restoration):** Rebuilt Report E on its true canonical subject—**Venture States, Stage Transitions, and Scaling Logic** (`State 0`–`State 5`, Search vs. Execution regime shift, Moore's Chasm & Bowling Alley, Premature Scaling dimensional sync, Penrose/Greiner scaling inflections)—migrating the displaced Offer Architecture material cleanly into Report F and fixing v1.0's mathematically broken `Capture Ratio = Revenue / (WTP − SOC)` formula.
  - **Report F:** Integrated Offer Architecture (Minimal Functional Unit vs. Whole Product, Value Stack, friction reduction, bundling) with Dunford Positioning and Category Design; converted unbounded `"probability"` formula `P_a = (C × D) / F` into an explicitly directional Adoption Pull heuristic; qualified *Play Bigger*'s 76% empirical skew.
  - **Report G:** Added critical LTV mathematical guardrails (matching time periods + Gross Revenue Churn + discount rate `r` so NRR ≥ 100% never divides by zero/negative churn), distinguished GAAP Gross Margin vs. Contribution Margin and AI inference COGS, replaced inaccurate Netflix negative working capital claim with Amazon/Costco/classic Dell/prepaid B2B SaaS, and repaired Danny Miller's *The Icarus Paradox* prose and floating period.
  - **Report H:** Fixed exact 1-quarter lagged SaaS Magic Number formula, replaced inflated 83%–84% no-decision claim with *The JOLT Effect*'s empirical 40%–60% buyer-indecision finding, removed 2021 ZIRP 24x EV/Revenue distortion and ungrounded marketing-blog percentages, and removed raw LaTeX.
  - **Report I:** Purged mathematically impossible `"120% tomato-farm yield loss"` and `"packing/packing services"` SEO-blog scrapes plus speculative crypto/TEE preprint leaks; anchored delivery physics in Little's Law, Kingman's VUT utilization nonlinearity, Theory of Constraints, Heath & Staudenmayer's Coordination Neglect, Feigenbaum's Hidden Factory, Team Topologies, and SRE/NHI operational controls.
  - **Report J:** Purged copy-pasted Report F positioning formula (`Pa = (C * D) / F`) and geochemistry/UK-biotech leaks, fixed `"Series B = consistent profitability"` inaccuracy, and added rigorous dilution, post-money SAFE stacking, liquidation preference, RBF effective-APR, Burn Multiple, and Default Alive/Dead mechanics.
  - **Report K:** Eliminated all 84 floating periods (` .`), corrected Wasserman's *The Founder's Dilemmas* statistics and Rich-vs.-King nuances, fixed the dangerous Type 1 auto-approval escalation trap (strictly bifurcating Type 2 Default-Approve vs. Type 1 Default-HOLD + upward escalation), and aligned Mintzberg/Greiner stage forms with Report E.
  - **Report L:** Corrected Delaware corporate law (Business Judgment Rule, *Revlon*, *eBay v. Newmark*, PBCs, and *Caremark*/*Marchand* board oversight), added AI copyright/trade-secret legal boundaries, removed stale future-tense 2026 predictions, bogus 40% Zero-Trust debt stat, Nigerian mining `"Alake Doctrine"` leak, and dental-blog `"aged patient credits"` leak.
  - **Report M:** Scoped financial distress metrics accurately (original 1968 Altman Z-Score strictly for public manufacturing; Z''-Score & deferred-revenue-adjusted liquidity for private non-manufacturing/SaaS; Runway/Burn Multiple/Default Alive for pre-profit startups), purged motor/pump/sensor engineering leaks and typos, and added anti-panic common-cause calibration.
- **Citation Hygiene & Source Reconciliation:**
  - Purged 500+ noisy Deep Research link dumps (including Scribd, Medium, pirate PDF mirrors, SEO blogs, press releases, local filenames, and off-topic COVID/Instagram/tomato-farm/Croatia/game-dev URLs) plus 1,200+ fused Google Docs footnote numbers (`word.14`) and bold-wrapped headings across Reports A–N.
  - Replaced with curated, verifiable **Primary Anchor Bibliographies** across all 14 reports.
- **Execution-Layer Unification (Report N):**
  - Rebuilt Report N to unify all 13 preceding reports' operational artifacts (`A-ONT` through `M-DXR`) into a Three-Tier Runtime Architecture, VFC Lens-Trigger Routing Matrix, 5-Gate Go/Pivot/Redesign/Hold/Terminate Protocol (`N-GOV`), Simons' Four Levers + SPC 6-12 cadences, and the Steering Utility Test.

## v1.0 — 2026-06-28

Initial public release of *Stunspot's Guide to Business Venture Formulation*.

- Added 14 canonical source reports in `knowledge-packs/by-report/`.
- Added 3 compiled packs in `knowledge-packs/compiled-packs/`.
- Added 1 omnibus file in `knowledge-packs/omnibus/`.
- Added public documentation pages for the canon map, usage guide, and knowledge-pack selection in `docs/`.
- Added release metadata via `CITATION.cff`, `STATUS.md`, `MANIFEST.md`, `manifest.json`, and Zenodo DOI (`10.5281/zenodo.21039191`).
