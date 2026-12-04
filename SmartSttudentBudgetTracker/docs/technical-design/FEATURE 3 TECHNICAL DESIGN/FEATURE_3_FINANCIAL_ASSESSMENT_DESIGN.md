# F3-TD-01 — FINANCIAL ASSESSMENT: DOMAIN MODEL & FHS AGGREGATION

## Feature 3 Detailed Technical Design — Financial Assessment

| Metadata | Details |
|---|---|
| Project | Smart Student Budget Tracker |
| Course | WIX1002 — Fundamentals of Programming |
| Institution | Universiti Malaya |
| Document | Feature 3 Financial Assessment Design (F3-TD-01) |
| Version | 1.0 |
| Document Status | APPROVED |
| Usage Readiness | Approved for operational use and implementation reference |
| Task ID | F3-TD-01: Financial Assessment — Domain Model & FHS Aggregation |
| Branch | `docs/f3-technical-design` (from `origin/main` @ `5f59330`) |
| Prepared By | Prepared for Khairul — Project Leader, Feature 3 Owner, Backend & Integration Lead |
| Architectural Baseline | `docs/technical-design/FEATURE 3 TECHNICAL DESIGN/FEATURE_3_ARCHITECTURE.md` v1.0 (APPROVED, merged via PR #21) — binding |
| Functional Source | `docs/specifications/FEATURE_3_FINANCIAL_ADVISOR.md` v1.0 (APPROVED, with PR #21 reconciliation) — binding |
| Companion Document | `FEATURE_3_TECHNICAL_DESIGN.md` (planned; will cite this design as its Financial Assessment input) |

> **Design-only status:** This document is a detailed Java technical design, approved by the Feature 3 Owner as the Financial Assessment technical-design baseline. No Java implementation exists; no builds or tests have been executed; document approval is distinct from implementation readiness. Every statement retains its technical maturity label: `CONFIRMED` (approved specification/architecture requirement), `DESIGN` (a confirmed technical-design detail within this approved baseline), `PROPOSED` (a design choice requiring review or project-wide confirmation), `PENDING_CONFIRMATION` (owner/governance confirmation outstanding), or `BLOCKED` (a prerequisite is unresolved). Document approval does not change the status of individual technical decisions or dependencies.

---

## 1. Purpose and Scope

This design translates the approved Architecture v1.0 and the approved Feature 3 specification into a detailed, implementation-oriented design for the **Financial Assessment** domain only: the domain model, indicator and domain assessment pipeline, FHS eligibility and aggregation, data dependencies, validation and error handling, and testing considerations.

**In scope:** the four FHS domains (Spending Management, Budget Performance, Savings Health, Debt Management), the **eleven indicators (seven calibrated + four context-only)** per spec §3.1–3.2, the shared MNRI component, evidence packaging, eligibility logic, aggregation, status propagation, snapshot-ready result objects, and the unit-test design.

**Out of scope:** persistence schemas and stores (later F3-TD task), orchestration/adapters (integration increment), Insights/Guidance/Actions/Monitoring/Advisory domains, GUI. These follow in subsequent tasks per the Architecture §13.5 sequence.

**Binding rules carried forward unchanged** (`CONFIRMED`): all spec §3.1–3.6 rules, §3.3 scoring functions, §3.4 Debt Management aggregation, §3.9 mandatory scoring tests, Architecture v1.0 class responsibilities, layer boundaries, array/counter constraints, BigDecimal precision decisions (TR-13/14/15), and the "missing ≠ zero" invariant.

---

## 2. Domain Model

All class names are `DESIGN` (carried from the Architecture v1.0 class map §4.1, now detailed). Package root: `com.errorocc8.smartsttudentbudgettracker.advisor.assessment` — a proposed sub-package of the **proposed** root `com.errorocc8.smartsttudentbudgettracker.advisor` (Architecture v1.0 §4.1 labels the root `PROPOSED`, extending the repository's existing `com.errorocc8.smartsttudentbudgettracker.service` package convention seen in `AIHelper`; the root is **not approved**). Consistent with the Architecture's actual status, both the root and this design's sub-package are `PROPOSED` pending project-wide package confirmation — no project-wide package approval is claimed.

### 2.1 Enumerations

| Enum | Values | Authority |
|---|---|---|
| `AvailabilityStatus` | `AVAILABLE, MISSING, INSUFFICIENT, NOT_APPLICABLE, STALE` | Spec §19.2 availability statuses — `CONFIRMED` |
| `DomainStatus` | `ASSESSED, PROVISIONAL, INSUFFICIENT_DATA, NOT_APPLICABLE, STALE` | Spec §3.5 — `CONFIRMED` |
| `FhsStatus` | `ASSESSED, PROVISIONAL, NOT_PRODUCED` | Externally observable outcomes per spec §3.5/§3.6 (`CONFIRMED`): `ASSESSED` = all 4 eligible domains; `PROVISIONAL` = exactly 2 or 3 eligible; "fewer than 2 eligible domains → no overall FHS is produced" is the approved outcome. `NOT_PRODUCED` is the **internal Java representation of that approved outcome, retained as `PROPOSED`** (Architecture v1.0 §10.2 labels the third value `PROPOSED`; the observable outcome itself is approved, the enum representation is not). It does **not** introduce a new DomainStatus and does not alter approved FHS eligibility rules — it exists only so the pipeline can represent "no FHS" explicitly instead of via null or an absent value |
| `DomainCode` | `SPENDING, BUDGET, SAVINGS, DEBT` | Spec §3.1 four-domain model — `CONFIRMED` (closed set; Financial Stability deliberately absent) |
| `IndicatorCode` | Calibrated: `ETIR, BUR, BOF, ESC, DCRI, PAS, ODTI` (7). Context-only: `SPENDING_TREND, ESA, NCF, ABC` (4). Total: **11 indicators** | Spec §3.1–3.2 indicator inventory — `CONFIRMED` |

**Design rule:** `SOURCE_MODIFIED`/`SOURCE_DELETED` are **not** `AvailabilityStatus` values — they live on `SourceReference` per the Architecture §10.2 distinction (per the Project Leader's v0.2 status-separation correction). `DESIGN`.

### 2.2 Value Objects (all immutable; plain-array storage with counters where collections occur)

| Class | Fields (essential) | Invariants | Authority |
|---|---|---|---|
| `SourceReference` | `sourceId` (stable, owner-issued, never reused), `ownerFeature` (F1/F2), `sourceStatus` (owner's per-source status) | Identity ≠ status; F3 never mutates owner status | Contracts §10, SW-33/34 — `CONFIRMED` |
| MetricResult | indicator, value (BigDecimal), availability (AvailabilityStatus), SourceReference[] + int count | Value semantics depend on indicator: ordinary calibrated indicators store the unrounded raw metric; PAS stores the final aggregated severity score (0–100) produced by aggregatePasEvidence. A value must be present if and only if availability = AVAILABLE. No intermediate rounding or clamping is applied to ordinary raw metrics. | Spec §3.1–3.3, §19.2; Architecture §10.2 — CONFIRMED semantics, DESIGN representation |
| ContextualEvidence | indicator, value (BigDecimal, optional), description (String), availability (AvailabilityStatus), SourceReference[] + int count | Context-only indicators (Spending Trend, ESA, NCF, ABC) never carry a score. When availability = AVAILABLE, value contains the computed numeric result where applicable; description provides its human-readable interpretation. When availability != AVAILABLE, value must be absent and description carries only the availability explanation. Spending Trend may use a qualitative description without a numeric value. Source provenance is retained through SourceReference[] in all states; Source Status (owner-owned, incl. SOURCE_MODIFIED/SOURCE_DELETED) remains on SourceReference and is never mixed into availability. | Spec §19.2 status vocabulary, CF-03, contracts §8/§10 — `CONFIRMED` semantics, `DESIGN` representation |
| `IndicatorResult` | `metric` (MetricResult) or `context` (ContextualEvidence), `score` (BigDecimal, 2dp display) or absent, `exclusionReason` (String) or absent, `scoringRuleVersion` (String) | **Invariants differ by indicator class.** *Calibrated indicators* (ETIR, BUR, BOF, ESC, DCRI, PAS, ODTI): exactly one of `score` or `exclusionReason` must be present. *Context-only indicators* (Spending Trend, ESA, NCF, ABC): carry `ContextualEvidence`, never have a `score`, and do **not** require an `exclusionReason` merely for being context-only — an exclusion reason appears only when the context evidence itself could not be produced (e.g. insufficient data for the comparison). In both cases a MISSING/STALE/NA calibrated indicator can never receive a score — "missing ≠ zero" is structurally enforced | Spec CF-03, §3.1 calibrated-vs-context split — `CONFIRMED` invariants, `DESIGN` representation |
| `AssessmentDomainResult` | `domain` (DomainCode), `IndicatorResult[3]` + `int count` (fixed capacity 3 = largest domain, Debt Management), `domainScore` (BigDecimal) or absent, `status` (DomainStatus), `coverageDisplay` (String), `exclusionReasons[]` + `int count` | Fixed-size plain array sized for the largest domain (Debt Management: DCRI, PAS, ODTI); per-domain defined counts: Spending 2, Budget 2, Savings 2, Debt 3. No growth needed; no Java Collections storage. **Coverage semantics (three distinct counts, never conflated):** (1) *defined* = indicators the domain contains per spec §3.1; (2) *assessed-with-sufficient-evidence* = indicators whose evidence was available and valid enough to compute a metric; (3) *eligible to contribute* = indicators that both had sufficient evidence **and** passed the domain's eligibility rules (for Debt Management, the §3.4 ODTI gate and whole-indicator insufficiency rules). `coverageDisplay` distinguishes these explicitly so it never implies all indicators were successfully assessed when some are missing, stale, insufficient or excluded. **Grounded Debt Management example:** 3 indicators defined; suppose DCRI has insufficient evidence and ODTI is INSUFFICIENT_DATA per §3.4 — then coverageDisplay reports "defined 3; evidence-sufficient 1 (PAS); eligible to contribute 0", the domain status is `INSUFFICIENT_DATA` (ODTI mandatory gate) and no domain score is produced. In a PROVISIONAL case (ODTI + PAS eligible, DCRI insufficient): "defined 3; evidence-sufficient 2; eligible to contribute 2 (ODTI, PAS)" with domain score = mean of the two eligible scores. | Spec §3.1 domain/indicator model, §3.4–3.5 coverage rules, Architecture §10 array strategy — `CONFIRMED` model/rules, `DESIGN` representation |
| `AssessmentInput` | Evidence fields per §5 below + `SourceReference[]` + `int count` | Immutable; built once by the caller (orchestrator or test); no F1/F2 calls inside the domain | Architecture §4.1 seam — `DESIGN` |
| `FinancialAssessmentResult` | `AssessmentDomainResult[4]` (fixed), `ContextualEvidence[]` + `int contextualEvidenceCount` (plain-array storage with separate counter for the four context indicators — Spending Trend, ESA, NCF, ABC; fixed capacity, no growth needed), `fhsValue` (BigDecimal) or absent, `fhsStatus` (FhsStatus), `metricRuleVersion`, `scoringRuleVersion`, `generatedAt` (ISO), `SourceReference[]` + `int count` | Immutable terminal output; snapshot-ready per spec §19.3 (persistence mapping is a later task); all collections are plain Java arrays with separate integer counters — no Java Collections storage | Architecture §4.1, §10 array strategy, TR-03 — `DESIGN` |
| `MnriResult` | `monthlyAmount` (BigDecimal) or absent, `eligibility` (AvailabilityStatus), `observationCount` (int), `exclusionsApplied` (String), `SourceReference[]` + `int count` | `monthlyAmount` absent or zero ⇒ DCRI and ODTI become INSUFFICIENT_DATA | Spec §3.2/§3.3, Architecture §6 — `CONFIRMED` rules, `DESIGN` representation |

**Array/counter compliance** (`CONFIRMED` constraint): every collection above is a plain Java array with a separate `int` counter; no Java Collections Framework storage anywhere in the domain. `System.arraycopy` growth is used only where volume genuinely varies (`SourceReference[]` in `AssessmentInput`/results); domain and indicator arrays are fixed-size closed sets.

### 2.3 Service Classes (stateless; no I/O; no cross-feature calls)

| Class | Responsibility |
|---|---|
| `FinancialMetricCalculator` | Computes indicator results from AssessmentInput (pure functions; BigDecimal; TR-13/14/15 precision). Ordinary calibrated indicators produce raw metric values; context-only indicators produce ContextualEvidence; aggregatePasEvidence produces the final aggregated PAS value. Methods per indicator, §3 below. |
| `MnriCalculator` | Shared domain-level component (Architecture §6): normalised recurring income from F1 income evidence; eligibility ≥3 observations up to 6; exclusions per spec §3.2. Consumed by this pipeline (via `AssessmentInput`) and later by Goal Management. |
| `ScoringFunction` interface + `EtirScoring, BurScoring, BofScoring, EscScoring, DcriScoring, PasiScoring, OdtiScoring` | One implementation per calibrated indicator; each returns score-or-exclusion and carries its own `ScoringRuleVersion`. `PasiScoring` is the one special case: the PAS severity banding occurs inside `aggregatePasEvidence` (§3), so `PasiScoring` performs an identity mapping and carries the PAS `ScoringRuleVersion` — it never re-bands the already-banded value. Genuine IS-A polymorphism — the F3 candidate for the mandatory inheritance level (placement still `PENDING_CONFIRMATION` project-wide — do **not** claim satisfied). |
| `DebtDomainAggregationPolicy` | Debt Management domain rules (spec §3.4) — see §4.2. |
| `FinancialHealthScoreAggregator` | FHS eligibility gate + two-level equal weighting — see §4.3. |

---

## 3. Indicator Calculations (BigDecimal; no intermediate rounding)

All formulas below are `CONFIRMED` (spec §27.1). **Return types follow the §2.2 indicator-class distinction:** calibrated indicator calculations (ETIR, BUR, BOF, ESC, DCRI and ODTI) return `MetricResult`; context-only indicator calculations (NCF, ABC, ESA and Spending Trend) return `ContextualEvidence`. `aggregatePasEvidence` returns one `MetricResult` for indicator `PAS` after per-obligation DPD derivation, severity banding and arithmetic-mean aggregation. The resulting value is the final PAS score; severity banding must not be applied a second time. Zero/invalid denominators yield `AvailabilityStatus.INSUFFICIENT` on the returned result, never division.

| Method | Formula | Eligibility conditions |
|---|---|---|
| `calculateEtir` | `NE / TI × 100` | `TI > 0`; TI = 0 ⇒ INSUFFICIENT |
| `calculateBur` | `Σ eligible NE / Σ eligible MBA × 100` (aggregate, not per-category average) | Positive aggregate allocation; unbudgeted and zero-budget categories excluded (contracts §6.3) |
| `calculateBof` | `overrun category-months / eligible budgeted category-months × 100` | ≥3 eligible complete category-months — **evidence definition is a F2 contract gap (`PENDING_CONFIRMATION`, Fawwaz)**; F3 must not infer it |
| `calculateEsc` | `LES / AME` (months) | Valid AME required (F1 §9.3: mean NE over up to 3 recent eligible months; provisional fallback if fewer). AME "eligible month" criterion: `PENDING_CONFIRMATION` (Amzar) |
| `calculateDcri` | `Monthly Debt Commitments / MNRI × 100` | MNRI valid and > 0; every relevant monthly commitment verifiable (whole-indicator rule) |
| `calculateOdti` | `Total Outstanding Debt / (12 × MNRI) × 100` | MNRI valid and > 0; every required outstanding-debt input verified (no partial calculation) |
| `calculateNcf` | `Total Income + Refunds Received − Gross Expenses` (spec §27.1 notation: `TI + R − GE`, where R is Refunds Received) | Context-only; never scored |
| `calculateAbc` | `Available Balance / AME` | Context-only; valid AME |
| `calculateEsa` | `Actual ES / EST × 100` | Context/goal-progress only; EST > 0; excluded from FHS (double-counting guard) |
| `assessSpendingTrend` | current complete-month ETIR vs previous | Context-only; two comparable complete months required |
| `aggregatePasEvidence` | per-obligation DPD derivation, **single application of the approved DPD severity band**, and arithmetic mean of obligation severity scores | Complete due-date + payment evidence per obligation; BNPL-supported only today. **Pipeline (`DESIGN` — banding applied exactly once):** (1) derive DPD per applicable obligation; (2) apply the approved DPD severity band (DPD 0/no arrears → 100; 1–30 → 80; 31–60 → 60; 61–90 → 30; >90 → 0) **once per obligation**; (3) compute the arithmetic mean of the resulting obligation severity scores with equal weight (not worst, not amount-weighted). **Output:** a `MetricResult` for indicator `PAS` whose value **is the final PAS score** — the already-banded, aggregated severity mean. It must **not** be passed through a second DPD-band mapping; The MetricResult.value here is a 0–100 score, not a DPD input. Whole-indicator insufficiency: any applicable obligation lacking complete due-date/payment evidence ⇒ `INSUFFICIENT` (no partial average). Complete evidence confirming no current arrears ⇒ mean over obligations scoring 100 ⇒ PAS 100. **Role separation:** `aggregatePasEvidence` performs the approved PAS computation end-to-end; `PasiScoring` does **not** re-band its output (see §4.1 role note). |

**PAS DPD derivation** (`DESIGN`): `DPD = Assessment Date − Due Date` per current overdue obligation, computed in F3 from the validated due date and assessment date (Architecture §7.2(e)); F1 supplies due dates, payment records and completeness confirmation — not a precomputed DPD.

---

## 4. Scoring, Domain Assessment and FHS Aggregation

### 4.1 Scoring functions (`CONFIRMED` formulas; clamped 0–100; raw metrics untouched)

| Function | Approved model (spec §3.3) |
|---|---|
| `EtirScoring` | `100 − 0.99×ETIR` for 0 ≤ ETIR ≤ 100; 0 for ETIR > 100. Discontinuity at 100% is deliberate (ETIR = 100 → 1.00). |
| `BurScoring` | Binary: 100 if BUR ≤ 100; 0 if BUR > 100. |
| `BofScoring` | Linear: `100 − BOF`. |
| `EscScoring` | Capped linear: `min(100, ESC/6 × 100)`. |
| `DcriScoring` | Piecewise: x ≤ 20 → 100; 20 < x ≤ 40 → `100 − 2(x−20)`; 40 < x ≤ 60 → `60 − 3(x−40)`; x > 60 → 0. |
| `OdtiScoring` | Piecewise: x ≤ 25 → 100; 25 < x ≤ 50 → `100 − 2(x−25)`; 50 < x ≤ 75 → `50 − 2(x−50)`; x > 75 → 0. |
| `PasiScoring` | **Role (`DESIGN` — see §3 `aggregatePasEvidence`):** for PAS, the DPD severity band and the obligation-mean are applied **once**, inside `aggregatePasEvidence`; the `MetricResult` value arriving at `PasiScoring` is therefore already the final PAS score. `PasiScoring` does **not** re-band it: it performs an identity mapping (score → unchanged score) and exists to carry the approved `ScoringRuleVersion` for PAS and to keep `PasiScoring` uniform in the `ScoringFunction` family. **Approved calibration it embodies (spec §3.3):** DPD bands 0/no arrears → 100; 1–30 → 80; 31–60 → 60; 61–90 → 30; >90 → 0, applied per obligation inside the aggregation; PAS = arithmetic mean of obligation severity scores (equal weight; not worst, not amount-weighted); complete evidence of no current arrears → 100. The banding logic itself lives in the aggregation pipeline; this class must never apply it a second time. |

These are **approved calibration models** (spec §3.3), subject to further review/revision from testing evidence; operational FHS use additionally requires the five mandatory test categories and evidence conditions. They are not universal validated scales. `CONFIRMED`.

### 4.2 Debt Management domain aggregation — `DebtDomainAggregationPolicy`

Implements spec §3.4 exactly (`CONFIRMED`), evaluated in order:

1. No applicable debt remains after lifecycle/evidence rules → `NOT_APPLICABLE` (no domain score). Lifecycle eligibility: CLOSED accounts excluded from current calculations; ARCHIVED accounts **not** excluded per se — eligible when their relevant outstanding balance/obligations remain current (F1 §22.5).
2. ODTI gate: ODTI INSUFFICIENT_DATA → domain `INSUFFICIENT_DATA`; ODTI STALE → domain `STALE`. DCRI/PAS can never substitute.
3. Eligible-indicator count: all three eligible → `ASSESSED`; ODTI + exactly one of DCRI/PAS → `PROVISIONAL`; only ODTI → `INSUFFICIENT_DATA` (no score).
4. Domain score = arithmetic mean of eligible indicator scores, equal weight.

### 4.3 FHS aggregation — `FinancialHealthScoreAggregator`

Implements spec §3.5–3.6 (`CONFIRMED`):

1. Eligible domains = `ASSESSED` or `PROVISIONAL` domains (each produced under §4.1/§4.2 rules).
2. Count < 2 → the approved outcome applies: **no overall FHS is produced** (`CONFIRMED` spec §3.5). Internally this outcome is represented by `FhsStatus.NOT_PRODUCED`, which is a **`PROPOSED` technical representation** (Architecture v1.0 §10.2) — the enum value itself is not `CONFIRMED` and does not introduce a new DomainStatus or alter FHS eligibility. No FHS value is produced in this case.
3. Count = 2 or 3 → `PROVISIONAL` FHS; count = 4 → `ASSESSED` FHS.
4. FHS = arithmetic mean of eligible domain scores, equal weight regardless of indicator counts.
5. Coverage and exclusion reasons are carried on the result and displayed independently of the score (`CONFIRMED`).

### 4.4 Whole-indicator insufficiency rules (`CONFIRMED` spec §3.3)

- DCRI: any unverifiable relevant monthly commitment ⇒ INSUFFICIENT_DATA (no partial calculation, never PROVISIONAL). MNRI = 0/invalid also ⇒ DCRI INSUFFICIENT_DATA.
- ODTI: any unverifiable required outstanding-debt input ⇒ INSUFFICIENT_DATA (no partial). MNRI = 0/invalid ⇒ INSUFFICIENT_DATA. Commitment incompleteness affects **DCRI only** — ODTI stays eligible when its own evidence and MNRI are valid.
- PAS: any obligation lacking complete due-date/payment evidence ⇒ INSUFFICIENT_DATA (no partial average); complete evidence confirming no arrears ⇒ 100; missing payment record never proves no arrears.
- Debt Management with ODTI + one eligible supporter is PROVISIONAL even if the other indicator is unavailable.

---

## 5. Data Dependencies (evidence → pipeline input)

`AssessmentInput` fields and their owners (`CONFIRMED` owners; concrete retrieval interfaces `PROPOSED`, final shape TBD per contracts §12):

| Evidence | Owner | Consumed by | Notes |
|---|---|---|---|
| Total Income, Net Expenses, Gross Expenses, Refunds | F1 | ETIR, NCF, Spending Trend | Period/complete-month definition per F1 summary formulas |
| Aggregate eligible Net Expenses; aggregate eligible Monthly Budgets | F1 + F2 | BUR | Unbudgeted/zero-budget excluded |
| Overrun/eligible category-months | F2 | BOF | **GAP:** category-month eligibility definition pending (Fawwaz) — `PENDING_CONFIRMATION` |
| Liquid Emergency Savings; AME inputs | F1 | ESC, ABC, ESA | AME = mean NE over up to 3 recent eligible months (F1 §9.3); eligible-month criterion pending (Amzar) |
| Actual income records (for MNRI) | F1 | MnriCalculator | Recurring-eligibility rules F3-owned; F1 income-category mapping to "recurring" pending (Amzar) |
| Monthly Debt Commitments; completeness attestation | F1 | DCRI | Attestation mechanism pending (Amzar) |
| Verified Outstanding Debt per account; lifecycle state; balance verification (source/status/as-of) | F1 | ODTI | Verification triple pending (Amzar); BNPL basis pending (Amzar) — BNPL current-balance calcs `BLOCKED` for BNPL accounts |
| Obligation due dates; payment records; payment-completeness through assessment date | F1 | PAS | DPD computed in F3; coverage beyond BNPL pending (Amzar) — non-BNPL categories INSUFFICIENT_DATA |
| Budget periods/categories/mappings context | F2 | BUR, BOF, Spending Trend comparability | Pending BOF definition |

**Insufficiency propagation rule** (`CONFIRMED`): each evidence item enters with an explicit `AvailabilityStatus`; unavailable evidence yields an unscored indicator with a reason — never zero — and propagates indicator → domain → FHS with reasons preserved at every level. Unrelated indicators are never poisoned by one domain's data gap.

---

## 6. Validation and Error Handling (design-level)

| Condition | Handling |
|---|---|
| Zero/invalid denominators (TI=0, zero aggregate budget, MNRI=0, invalid AME) | `INSUFFICIENT` metric result; no division ever occurs (`CONFIRMED`) |
| Missing/stale/not-applicable evidence | Explicit availability status; indicator unscored with reason; domain coverage reflects it (`CONFIRMED` CF-03) |
| Unverified debt balance / incomplete obligation evidence | Whole-indicator INSUFFICIENT_DATA for DCRI/ODTI/PAS respectively (owner-clarification direction; spec §3.3) |
| Invalid or inconsistent inputs (e.g. negative amounts) | Evidence rejected at packaging: the affected metric becomes `INSUFFICIENT` with reason; pipeline never throws on data problems (`PROPOSED`) |
| Persistence failure (later task) | Not reported as success; prior valid state preserved (Architecture §9.3) |
| BNPL balance basis unresolved | BNPL current-balance calculations (ODTI) `BLOCKED` for BNPL accounts; PAS proceeds on its own evidence (`CONFIRMED` per Architecture §7.2(c)) |
| Context-only indicators | Computed for context/risk; never scored; carried as `ContextualEvidence` (`CONFIRMED` spec §3.1) |

---

## 7. Testing Design (`PROPOSED` test cases; none executed — no test evidence exists or is claimed)

Mandatory categories per spec §3.9 (`CONFIRMED` requirement), applied to all seven scoring functions, plus the boundary values the spec names for debt:

| Category | Key cases |
|---|---|
| Boundary | ETIR 0/100/100+; BUR exactly 100; ESC exactly 6; BOF 0/100; **DCRI 0, 20, 20.01, 40, 40.01, 60, 60.01; ODTI 0, 25, 25.01, 50, 50.01, 75, 75.01; PAS DPD 0, 1, 30, 31, 60, 61, 90, 91** |
| Monotonicity | ETIR/BOF scores non-increasing as metrics worsen; DCRI/ODTI non-increasing as ratios rise; PAS non-increasing as DPD rises; BUR binary direction |
| Extreme-value | Clamping at 0/100; very large/small ratios; ESC far beyond 6 months |
| Missing-data | Every availability-status path; TI=0; MNRI=0; zero aggregate budget; whole-indicator rules for DCRI/ODTI/PAS; PAS complete-evidence-no-arrears → 100 vs incomplete → INSUFFICIENT_DATA |
| Regression | Golden values per approved formula, versioned by MetricRuleVersion/ScoringRuleVersion |

Aggregation tests (`PROPOSED`): all seven Debt Management §3.4 outcomes (including NOT_APPLICABLE via lifecycle rules, ODTI-STALE → domain STALE); FHS gate <2/2–3/4; equal weighting (a 2-indicator domain never outweighs a 1-indicator domain); coverage/exclusion display; context indicators never scored.

Acceptance-criteria mapping (`CONFIRMED` targets): FA-AC-01 (<2 domains → no FHS), FA-AC-02 (≥2 → FHS + coverage), FA-AC-03 (missing ≠ 0), FA-AC-04 (stale excluded, snapshot untouched), FA-AC-05 (TI=0 → INSUFFICIENT_DATA), FA-AC-06 (ETIR=100 → 1.00), FA-AC-07 (ETIR>100 → 0).

Independently testable without F1/F2: the entire pipeline via synthetic `AssessmentInput` fixtures — MNRI, all metrics, all scoring functions, both aggregation classes.

---

## 8. Unresolved Dependencies and Pending Confirmations

| Item | Owner | Effect on this design |
|---|---|---|
| BOF "eligible complete category-month" definition | Fawwaz | `BLOCKED` for BOF evidence packaging only; scoring function unaffected |
| AME "eligible month" criterion; provisional-AME → ESC status | Amzar | ESC edge-case eligibility pending; formula unaffected |
| F1 income-category → "recurring" mapping for MNRI | Amzar | MNRI eligibility rules finalisation pending; calculator structure unaffected |
| Balance verification triple (source/status/as-of) | Amzar + change control | ODTI evidence validation pending; formula unaffected |
| BNPL authoritative balance basis (account-level vs instalment-sum) | Amzar | BNPL current-balance calculations `BLOCKED`; PAS unaffected |
| Debt evidence completeness attestation (schema/mechanism) | Amzar + change control | DCRI/ODTI end-to-end evidence completeness pending; whole-indicator rules already designed |
| Exact debt-category inclusion mapping | Amzar + change control | Final category-eligibility rules pending; aggregation rules unaffected |
| PAS evidence coverage beyond BNPL | Amzar | Non-BNPL categories remain INSUFFICIENT_DATA; BNPL PAS assessable under its own evidence gates |
| Concrete F1/F2 retrieval interfaces | Amzar + Fawwaz | Pipeline consumes `AssessmentInput`; no dependency in this design |
| Inheritance-hierarchy project-wide placement | Khairul (Project Leader) | `ScoringFunction` family is the F3 candidate — **not claimed satisfied** |
| ODTI/DCRI operational FHS use | Testing + evidence conditions | Calibration is approved; operational use gated on §7 tests and evidence conditions (`CONFIRMED`) |

---

## 9. Traceability Summary

| Approved source | Sections consumed |
|---|---|
| F3 Specification v1.0 | §3.1–3.6 (domains, scoring, aggregation, FHS), §3.9 (tests), §19.1–19.2 (precision, statuses), §27 (formulas), FA-AC-01–07 |
| Architecture v1.0 (PR #21) | §4.1 class map, §5 data flow, §6 MNRI placement, §7.1–7.3 debt boundary, §10 array/status strategy, §12 trade-offs |
| Cross-Feature Data Contracts v1.0 | §5 (F1→F3), §6.3 (BUR aggregate), §8 (status separation), §10 (provenance), §12 (TBD interfaces) |
| Feature 1 Specification | §9.3 (AME), §22.5 (lifecycle), §22.7 (DCRI/MNRI) |

---

## 10. Revision History

| Version | Date | Change | Status |
|---|---|---|---|
| 1.0 (draft development) | 4 December 2026 | Initial detailed design developed through correction passes 1–5 (indicator inventory alignment, array capacity, package-root status, `FhsStatus.NOT_PRODUCED` semantics, coverage semantics, PAS double-scoring resolution, context-evidence availability representation) | DRAFT |
| 1.0 | 4 December 2026 | **Approved by the Feature 3 Owner** as the Financial Assessment technical-design baseline (administrative status alignment STA-01 to STA-05; no technical content changed) | APPROVED |

## 11. Owner Approval Record

| Item | Details |
|---|---|
| Document | F3-TD-01 — Financial Assessment Technical Design |
| Version | 1.0 |
| Status | APPROVED |
| Approving Authority | Feature 3 Owner |
| Approval Date | 4 December 2026 |
| Approval Scope | Financial Assessment technical design baseline |

Approval of this baseline does not alter the status of individual `PROPOSED`, `PENDING_CONFIRMATION`, `BLOCKED` or `TBD` technical items recorded in §8, nor does it constitute implementation readiness.

---

**End of Document — Version 1.0 (APPROVED)**
