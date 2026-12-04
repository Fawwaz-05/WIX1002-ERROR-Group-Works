# FEATURE 3 ARCHITECTURE PROPOSAL

## Smart Student Budget Tracker — Feature 3 (Financial Advisor)

| Metadata | Details |
|---|---|
| Project | Smart Student Budget Tracker |
| Course | WIX1002 — Fundamentals of Programming |
| Institution | Universiti Malaya |
| Document | Feature 3 Architecture Proposal |
| Version | 1.0 |
| Document Status | APPROVED |
| Usage Readiness | Approved for operational use and implementation reference |
| Task ID | Feature 3 Technical Planning — Stage 1 (finalised v1.0) |
| Prepared For | Khairul — Project Leader, Feature 3 Owner, Backend & Integration Lead |
| Approved By | Khairul — Project Leader, Feature 3 Owner, Backend & Integration Lead (approval of v0.8 content recorded) |
| Primary Sources | `docs/specifications/FEATURE_3_FINANCIAL_ADVISOR.md` — Version 1.0, APPROVED, together with its current working-tree revision (see Source Status Note); committed baseline last modified in Git commit `82313b6da7a12e8b60cf9899a83f13e5e01808d1` (amended via PR #18, merge `1697d57`); `CROSS_FEATURE_DATA_CONTRACTS.md` v1.0 (APPROVED); `INTEGRATION_ARCHITECTURE.md` v1.0 (APPROVED); `FEATURE_1_FINANCIAL_TRACKER.md` consolidated (APPROVED); `FEATURE_2_BUDGET_PLANNER.md` (APPROVED) |
| Feature 1 Owner Clarifications | Initial Feature 1 debt-contract direction reviewed in PR #18. Exact category inclusion, authoritative balance/source verification and evidence-completeness requirements remain pending owner confirmation. Further clarifications on debt categories, ODTI, balance verification and evidence completeness were relayed via Khairul and are incorporated as working direction only, not as confirmed Feature 1 contracts. MNRI ownership is separately supported by the approved Feature 1 and Feature 3 specifications; formalisation in the cross-feature contract remains pending. |
| v1.0 Changes | Document finalised from approved v0.8: Version 1.0, Document Status APPROVED; all draft/review-process indicators removed; technical maturity labels (`PROPOSED`, `PENDING_CONFIRMATION`, `BLOCKED`, `TBD`) retained unchanged; approved technical content preserved without redesign; document approval is distinct from implementation readiness — no implementation, build or test execution has occurred |
| v0.8 Changes | §1.4/§12 "future calibration as a deferred workstream" wording corrected to testing-based review and potential revision of the approved baselines (approved status preserved; pluggable scoring architecture retained); new §13.3 pending-confirmation row for PAS evidence coverage across non-BNPL debt categories (blocks PAS operational scoring for unsupported categories only; BNPL evidence requirements unaffected); §13.3 SPEC-01 and inheritance rows corrected to the three-column table structure with explicit blocking effects |
| v1.0 | Finalised from approved v0.8: Version 1.0, Document Status APPROVED; draft/review-process indicators removed; technical maturity labels retained; approved technical content preserved; document approval distinct from implementation readiness |
| v0.7 Changes | SPEC-01 recorded as RESOLVED against the current working-tree specification (all six rule locations now consistent with the four-domain 2-of-4 model); debt scoring calibration recorded as APPROVED project-defined baseline (spec §3.3), clearly distinguished from implementation readiness, evidence completeness and operational validation; source-status note rewritten against the working-tree source; §11/§13.3/§13.5/§14 calibration wording corrected |
| v0.6 Changes | §14 self-check wording corrected (five-domain/3-of-5 removal applies to the operative architecture model; old wording retained only as SPEC-01 evidence, which was at that time unresolved); §13.5 blocking scope clarified (unresolved items do not block unrelated technical design; affected components stay provisional/blocked; implementation blocked per-component on unresolved dependencies) |
| v0.5 Changes | TR-01 Option A (Layered Modular Monolith) recorded as an approved project decision in §1.1; the v0.1 "terminology gap" report and the §13.3 pending-terminology row removed as incorrect; implementation-level layering remains `PROPOSED` |
| v0.4 Changes | PAS/DPD ownership clarified: Feature 1 provides the underlying obligation evidence (due date, payment records, completeness confirmation); Feature 3 computes DPD (`DPD = Assessment Date − Due Date`), applies the approved severity bands and calculates PAS. No conflict with any approved document (the specification defines DPD but assigns no calculator; F1 spec and integration documents do not mention DPD) |
| v0.3 Changes | Functional-structure terminology corrected (six functional domains + one Goal Management subsystem + one Cross-Cutting Requirements group — never "seven functional domains"); source-version traceability recorded; `AssessmentSnapshotStore` separated from `AssessmentHistoryStore`; debt lifecycle eligibility clarified (CLOSED excluded, ARCHIVED not excluded per se); PAS no-arrears vs incomplete-evidence test scenarios added; ODTI-STALE domain behaviour confirmed per spec §3.4 rule 2; MNRI-vs-DCRI-vs-ODTI evidence dependencies separated |
| v0.2 Changes | FHS corrected to four domains (2-of-4 eligibility); Debt Management domain scoring added (DCRI/PAS/ODTI, ODTI mandatory); DCRI/PAS whole-indicator INSUFFICIENT_DATA on incomplete evidence; MNRI moved to a shared domain-level component; Conversation History vs AI Log persistence clarified; AssessmentHistoryStore vs snapshot storage clarified |

> **Status discipline:** This Architecture Proposal is formally approved as a technical-design baseline (Version 1.0). Within it, technical maturity labels remain accurate and in force: `CONFIRMED` items are supported by authoritative approved requirements; class names, file names, DTOs, interfaces and internal layering marked `PROPOSED` remain proposed technical-design elements subject to detailed technical design; `PENDING_CONFIRMATION` cross-feature dependencies remain pending; `BLOCKED` components remain blocked where their dependencies are unresolved. Document approval is distinct from implementation readiness: no Java implementation exists yet; no tests have been executed.

> **Source status note (v1.0):** The Financial Assessment rules in this document follow the approved Feature 3 specification **together with its current working-tree revision**, which is intended to precede this Architecture document in the publication sequence (two-commit PR). The repository-relative path is `docs/specifications/FEATURE_3_FINANCIAL_ADVISOR.md`, Version 1.0, Document Status APPROVED. The committed baseline was last modified in Git commit `82313b6da7a12e8b60cf9899a83f13e5e01808d1` (via PR #18, merge `1697d57`); the Project Leader has since applied local working-tree revisions (7 changed lines) that are treated here as the authoritative current source and were **not yet committed** at the time this document was finalised. **SPEC-01 is RESOLVED:** the revised specification defines the four-domain FHS model consistently across §3.1–§3.6, BR-07, the Version 1.0 Change Summary (clarification 5, "at least two eligible domains"), §27.1 (the "DCRI is contextual" sentence removed), §27.2 (prose "at least two of the four" with formula `m ≥ 2`) and §28 FA-AC-01/02 ("fewer than two" / "two or more"). The specification retains the deliberate calibration-status distinction in §3.3: the DCRI/PAS/ODTI scoring rules are **approved project-defined calibration models**, serving as the current approved baseline, subject to further review and potential revision based on testing evidence, with operational application subject to data sufficiency, evidence completeness, eligibility and validation requirements — not represented as universally validated financial health scales.
>
> **Feature 1 review scope (PR #21 review clarification):** The Feature 1 Owner's PR #18 review approved the **proposed direction** of the Feature 1 debt-data contract only; it explicitly did not finalise the exact debt-category mapping, authoritative balance source/as-of-date or evidence-completeness requirements, and it did **not** approve Feature 3 scoring rules or project-level FHS changes. All Feature 3 scoring, calibration and FHS decisions in this document derive their approval from the Feature 3 specification and Project Governance (Project Leader) approval records, not from the Feature 1 review.

---

## 1. Architecture Overview

### 1.1 Architecture style

`CONFIRMED` (approved architectural direction) — The project's approved architecture decision **TR-01, Option A — Layered Modular Monolith** governs the system style: a single integrated Java backend in which the features are logically separated modules. Feature 3 is therefore implemented as a **layered feature module inside the project's single integrated Java backend**, consistent with the approved integration architecture's description of "one integrated single-user local desktop application" with "a single Java backend" in which the three features are "logically separated by responsibility and ownership" (INTEGRATION_ARCHITECTURE.md §2.1, §5.1).

`PROPOSED` (implementation-level detail, remains open) — The internal layering of the Feature 3 module (the specific layers, class boundaries and package structure in this document) is an implementation refinement of TR-01, not itself fixed by the approved decision; it remains subject to technical-design review as documented in §13.2/§13.3.

> **Traceability note (v0.5):** TR-01 Option A (Layered Modular Monolith) is recorded here as an approved project decision on the Project Leader's authority. The TR decision register itself was not locatable in the shared documentation accessible to this agent (README, PROJECT_OVERVIEW, INTEGRATION_ARCHITECTURE, DEVELOPMENT_WORKFLOW, specifications, integration documents); recording where the TR register resides would improve traceability for the technical design document.

### 1.2 How Feature 3 fits the project architecture

`CONFIRMED` (placement), `PROPOSED` (internal layering):

```text
GUI (Nizar)  →  Java backend
                 ├── Feature 1 module  (Amzar) — owns actuals
                 ├── Feature 2 module  (Fawwaz) — owns planning
                 ├── Feature 3 module  (Khairul) — advisory; consumes F1/F2 validated data
                 │     ├── Presentation boundary (backend-facing service API for GUI)
                 │     ├── Application/orchestration layer
                 │     ├── Domain layer (assessment, insights, guidance, actions, monitoring, goals)
                 │     ├── Persistence layer (F3-owned TXT files)
                 │     └── External integration boundary (AIHelper)
                 └── Shared components (id counters, persistence conventions, AIHelper impl by Amzar)
```

- Feature 3 never calls Feature 1 or Feature 2 persistence directly; it goes through the agreed read/action contracts (`CONFIRMED`, contracts §2.3, §5.3).
- The GUI never calls F3 domain classes directly for business outcomes; it calls the backend service boundary (`CONFIRMED`, WIX1002 guidelines §3; integration acceptance IA-GUI-11/12).
- AI requests pass through the single central `AIHelper.ask(String)`; AI output is advisory text only (`CONFIRMED`, spec §20.1, CF-02).

### 1.3 Design principles (each traced to authority)

| Principle | Authority | Label |
|---|---|---|
| Java is authoritative for calculations, validation, severity, lifecycle, execution status | F3 spec CF-01, BR-01 | `CONFIRMED` |
| No direct cross-feature mutation; actions via owner contract | Contracts §2.3/§9; IA §5.4 | `CONFIRMED` |
| Missing data is never zero; statuses stay distinct | Spec CF-03, §19.2 | `CONFIRMED` |
| Plain arrays + counters; no Collections Framework storage | WIX1002 §4.2 | `CONFIRMED` |
| BigDecimal money; internal precision; round at display; 2dp | Spec §19.1, §27.7; TR-13/14/15 (per Khairul review) | `CONFIRMED` |
| Immutable historical records and snapshots | Spec BR-23, §19.3, DR-06 | `CONFIRMED` |
| One bounded component at a time; preserve component IDs | Spec §22 | `CONFIRMED` |
| F3 computation separated from persistence; scoring pluggable for future calibration | Technical judgement | `PROPOSED` |
| Every significant dependency explicitly injected or named — no hidden singletons | Testability | `PROPOSED` |

### 1.4 Why this structure is appropriate

Feature 3 has one business core (deterministic Java rules over validated evidence) plus two kinds of boundary (owner-feature contracts and the AI service). Keeping the domain core pure (no I/O, no cross-feature calls inside the domain layer) means the 97 functional components' rules can be built and tested incrementally, the GUI wiring can change freely later (Nizar owns that), and any testing-driven calibration revision (per spec §3.3: the approved DCRI/PAS/ODTI baselines "remain subject to further review and potential revision based on testing evidence") becomes additive — a revised model is a new scoring-function implementation and rule version, not an architectural change. An alternative — one big Feature 3 "manager" class per GUI screen — would couple domain rules to GUI events and make the mandatory scoring tests (boundary/monotonicity/extreme/missing-data/regression) impractical.

---

## 2. Layer Responsibilities

`PROPOSED` layering; `CONFIRMED` where the authority is quoted.

| Layer | Responsibility | Explicitly NOT responsible | Justification |
|---|---|---|---|
| **Presentation boundary** | The backend-facing API surface that Nizar's GUI calls: one F3 service façade exposing assessment, insight, guidance, action, monitoring, goal operations; returns result objects carrying status, coverage, errors | No business rules; no status fabrication; GUI must not manufacture success (IA-GUI rules) | IA §15: GUI displays backend status, never manufactures it. A single façade keeps the GUI contract stable while domain modules evolve |
| **Application / orchestration** | Sequences the §16.2 processing contract: acquire evidence → validate → compute → persist → (optionally) explain via AI; owns use-case transactions within F3 | No formulas; no owner-feature mutation; no persistence format decisions | Spec §16.2 is a DOCUMENTED logical sequence; orchestration is its Java realization (`PROPOSED`) |
| **Domain (business logic)** | All formulas, scoring, eligibility, severity, lifecycle, feasibility, identity matching; the authority for FHS, insight detection, goal progress | No file I/O; no GUI concerns; no direct F1/F2 calls (consumes prepared `AssessmentInput`-style evidence) | CF-01; this is where the five mandatory scoring test categories live |
| **Data access / persistence** | TXT read/write for F3-owned files; schema validation; load/reload; snapshot append; source-status updates on snapshots | No business rules; no cross-feature file access — F3 touches only F3-owned files | IA §11.1 feature-owned persistence; contracts §13 invariant 11 |
| **External integration boundary** | `AIHelper` usage (Amzar's implementation, Khairul's integration); sanitised prompts; log-before-display discipline; F1/F2 retrieval adapters implementing the agreed contracts | No AI autonomy; no invented provider details (timeouts/endpoints TBD per spec §20.5) | Spec §20; §7.2 of my instruction |

**Layer count discipline (per task §5.2):** not every layer is a separate class or interface. The presentation boundary is one service façade set; the integration boundary for AI is already implemented (`AIHelper` exists in `src/main/java/.../service/`) — F3 adds a thin caller, not a new abstraction. The F1/F2 retrieval boundary is the one place where real interfaces will be needed (`PENDING_CONFIRMATION` with Amzar/Fawwaz on their sides).

---

## 3. Feature 3 Module Decomposition

`CONFIRMED` module set — per the approved functional structure: **six functional domains** (Financial Assessment, Financial Insights, Financial Guidance, Financial Action Planning, Progress Monitoring, Advisory Management), **one Financial Goal Management subsystem**, and **one Cross-Cutting Requirements group** (spec §2/§2.3 `CONFIRMED`). The seven implementation modules below map to that structure (Goal Management is the subsystem module; Cross-Cutting Requirements are architecture-wide principles, not a module). This functional structure must not be conflated with the **four FHS scoring domains** (spec §3.1), which are a separate, smaller set used only within Financial Assessment. `PROPOSED` decomposition details.

| Module | Owns | Reads | Writes |
|---|---|---|---|
| **Assessment** | FHS, domain/indicator results, snapshots | F1 evidence, F2 evidence | Assessments, snapshots |
| **Insights** | Insight records, families, severity, lifecycle | Assessment results, F1/F2 evidence, goals | Insights, history |
| **Guidance** | Safe context building, disclosure, fallback behaviour | Validated findings, user preferences (consent-aware) | Conversation history, AI log entries (via AIHelper) |
| **Action Planning** | Plans, proposals, ActionIDs, reconciliation | Insights, goals, F1/F2 state | Plans, action records |
| **Progress Monitoring** | Goal/action/financial progress views | Goals, plans, assessments, F1/F2 evidence | Monitoring records |
| **Advisory Management** | Sessions, context minimisation, consent, retention, log-before-display | Conversation history | Sessions, history |
| **Goal Management** | Goal definitions, lifecycle, progress, feasibility, history | F1 savings/debt/transaction evidence, F2 planning context | Goals, goal history |

Collaboration rules (keeping coupling low):

1. Modules communicate through **domain result objects**, not shared mutable state (`PROPOSED`). E.g. Insights consume immutable `FinancialAssessmentResult`; Guidance consumes validated findings; Action Planning consumes insight records.
2. No module calls another module's persistence. Each module owns its TXT files (`CONFIRMED`, IA §11.1).
3. Goal Management is a subsystem of F3, not a peer domain (spec §2.3 `CONFIRMED`); it exposes goal evidence to Assessment/Insights/Monitoring through result objects.
4. Shared F3 services (ID generation, evidence retrieval adapters) are injected, not globals (`PROPOSED`).

Dependency direction: Guidance/Insights/ActionPlanning depend on Assessment and Goal results — never the reverse. This keeps the dependency graph acyclic (`PROPOSED`).

---

## 4. Proposed Java Class Responsibility Map

All names `PROPOSED`; package root `com.errorocc8.smartsttudentbudgettracker.advisor` (`PROPOSED`, extending the existing `service` convention seen in `AIHelper`).

### 4.1 Domain core — Assessment (grounded in the accepted F3-TD-01 v0.2 planning report)

| Class | Responsibility | Why necessary | Inputs → Outputs | Dependencies | Kind | Immutable |
|---|---|---|---|---|---|---|
| `FinancialMetricCalculator` | Raw metric math: ETIR, BUR (aggregate per contracts §6.3), BOF, ESC, DCRI, ODTI, NCF, ABC, ESA, Spending Trend; PAS obligation aggregation | Single formula authority; the unit-test target for all boundary tests | Evidence values → `MetricResult`s | none (pure) | Business logic | n/a (stateless) |
| `ScoringFunction` (interface) + `EtirScoring`, `BurScoring`, `BofScoring`, `EscScoring`, `DcriScoring`, `PasiScoring`, `OdtiScoring` | Raw metric → clamped 0–100 score; each carries its ScoringRuleVersion | Seven calibrated scoring functions across the four FHS domains (ETIR, BUR, BOF, ESC, DCRI, PAS, ODTI — spec §3.3), each with a genuinely different curve: linear-with-discontinuity, binary, linear, capped-linear, and three piecewise debt functions; the extension point for future calibrations; natural home for the justified-inheritance requirement — see §4.6 | `MetricResult` → score or explicit exclusion | none | Business logic | n/a |
| `MetricResult` | Numeric metric: BigDecimal raw value + `AvailabilityStatus` + source references | Separates numeric metrics from contextual evidence | calculated values → result | none | Data | Yes |
| `ContextualEvidence` | Non-numeric contextual evidence (e.g. NCF direction, ABC coverage description) | Keeps context indicators (Spending Trend, ESA, NCF, ABC) distinct from scored metrics without forcing them into the scoring path | evidence refs → record | none | Data | Yes |
| `IndicatorResult` | Metric/evidence + score-or-absent + exclusion reason | Makes "missing ≠ zero" structurally enforced | MetricResult/ContextualEvidence + scoring → result | ScoringFunction | Data | Yes |
| `AssessmentDomainResult` | Per-domain: `IndicatorResult[]` + counter, domain score, `DomainStatus`, coverage | Exactly **4 FHS domains**, closed set (Spending Management, Budget Performance, Savings Health, Debt Management); Financial Stability is contextual, not a domain | indicators → domain result | IndicatorResult | Data | Yes |
| `DebtDomainAggregationPolicy` | Implements the Debt Management domain rules (spec §3.4): ODTI mandatory gate; ODTI INSUFFICIENT_DATA → domain INSUFFICIENT_DATA, ODTI STALE → domain STALE; minimum two of three eligible; NOT_APPLICABLE only when no applicable debt remains after lifecycle and evidence rules; equal-weight mean of eligible indicator scores | Debt Management has domain-specific aggregation rules that the generic mean cannot express; isolating them keeps `AssessmentDomainResult` uniform | 3 indicator results → domain status + score-or-none | IndicatorResult | Business logic | n/a (stateless) |
| `FinancialHealthScoreAggregator` | FHS eligibility gate (≥2 of 4 eligible domains) + equal-weight mean of eligible domain scores; PROVISIONAL (2–3 eligible) / ASSESSED (4 eligible) / no FHS (<2) | The §3.5–3.6 rules in one testable place | domains → FHS or explicit not-produced | AssessmentDomainResult | Business logic | n/a (stateless) |
| `AssessmentInput` | Validated F1/F2 evidence aggregate with `SourceReference[]` + counter | The seam that keeps the domain pure; the contract object between retrieval and computation | retrieval results → input | SourceReference | Data | Yes |
| `SourceReference` | Stable owner ID + owner feature + per-source status | Provenance and identity-vs-status separation (contracts §10) | owner data → reference | none | Data | Yes |
| `FinancialAssessmentResult` | The four FHS domains, contextual Financial Stability indicators, FHS-or-absent, coverage, exclusion reasons, rule versions, timestamp | Terminal immutable output; input to Insights/Monitoring/snapshots | pipeline output → result | all above | Data | Yes |

### 4.2 Domain core — other modules (responsibility-level; detailed class design follows in later stages)

| Module | Proposed classes (indicative) | Notes |
|---|---|---|
| Shared domain calculation | `MnriCalculator` (shared component — see §6) | Consumed by Debt Management indicators and Goal Management feasibility; placement decision in §6 |
| Insights | `InsightDetectionEngine`, `InsightRecord`, `InsightFamily`, `TriggerFingerprint`, `SeverityEvaluator`, `InsightLifecycleManager` | Java-authoritative detection (CF-01); identity/recurrence per DR-03; composite identity algorithm is a deferred decision (spec §24) |
| Guidance | `GuidanceContextBuilder`, `GuidanceBoundaryFilter`, `GuidanceResponseHandler` | Enforces safety scope (§5.2 of spec); builds minimum context; handles log-before-display via AIHelper |
| Action Planning | `ActionPlan`, `ActionRequest`, `ActionReconciliationService`, `ActionIdGenerator` | Contract fields per §17.1 (ActionID, OwnerModule, ActionType, SourceReference, ExpectedState, ProposedChange, UserConfirmation, ImpactSummary — `CONFIRMED`); dispatch mechanism TBD (spec §24) |
| Monitoring | `ProgressMonitorService`, progress view records for goal/action/financial progress | Three progress meanings kept separate (BR-18 `CONFIRMED`) |
| Advisory Mgmt | `AdvisorySessionManager`, `ConsentPolicy`, `RetentionPolicy` | Separate Conversation History vs AI Log controls (BR-22 `CONFIRMED`) |
| Goal Mgmt | `FinancialGoal`, `GoalLifecycleManager`, `GoalProgressCalculator`, `FeasibilityAssessor` | Goal lifecycle per §18.4 `CONFIRMED`; consumes the shared `MnriCalculator` for feasibility |

### 4.3 Orchestration

| Class | Responsibility | Notes |
|---|---|---|
| `FinancialAssessmentService` | Assessment use case: acquire evidence → validate → compute → persist → return result | Implements spec §16.2 sequence (`CONFIRMED` sequence, `PROPOSED` class) |
| `AdvisoryFacade` (service façade, one per module or one grouped) | The presentation boundary for the GUI | Keeps GUI contract stable; no business logic inside |
| `Feature3EvidenceRetriever` (interface) + F1/F2 adapter implementations | Retrieval over the agreed contracts | Interface `PROPOSED`; the concrete cross-feature method signatures are TBD per contracts §12 — `PENDING_CONFIRMATION` with Amzar/Fawwaz |

### 4.4 Persistence

| Class | Responsibility | Notes |
|---|---|---|
| `AssessmentSnapshot` | §19.3 minimum fields as an immutable object | Fields `CONFIRMED`; serialisation TBD |
| `AssessmentHistoryStore` | Assessment **result** records and history: `FinancialAssessmentResult[]` + `int count`, `System.arraycopy` growth; append, retrieval, save/load of the result register (backed by `f3_assessments.txt` per §9.1) | Owns results only — no snapshot array (see `AssessmentSnapshotStore`); append-only history register |
| `AssessmentSnapshotStore` | Immutable snapshot **evidence**: snapshot append, snapshot retrieval, and the **permitted** source-status updates on existing snapshots (CURRENT → SOURCE_MODIFIED/SOURCE_DELETED) — never rewrites captured `RelevantValues` (backed by `f3_assessment_snapshots.txt` per §9.1.2) | Separate responsibility from result history (`CONFIRMED` separation rationale in §9.1.2; both class names `PROPOSED`) |
| `TxtRecordCodec` (shared, `PROPOSED`) | UTF-8, pipe-delimited, one record/line, escaping, null token `\N`, schema/version header validation | Conventions `CONFIRMED` (README §7, IA §10); codec reuse across F3 files is a proposal to avoid duplicating escaping logic |
| `IdCounterManager` (shared) | Stable non-reused IDs via `id_counters.txt` | `CONFIRMED` resource; concrete ID format TBD (spec §24) |

### 4.5 Inheritance & polymorphism opportunities (justified only)

- `ScoringFunction` hierarchy: one interface, seven implementations with genuinely different overridden scoring behaviour (ETIR discontinuity, BUR binary, BOF/ESC capped/linear, DCRI/ODTI/PAS piecewise) — natural polymorphism (`PROPOSED`, recommended-practice justification given in F3-TD-01 v0.2 §5).
- `Feature3EvidenceRetriever` implementations (F1 adapter vs F2 adapter vs test fixture adapter) — meaningful polymorphism for testability (`PROPOSED`).
- No artificial superclass for class-count purposes (`CONFIRMED` principle, WIX1002 §12.2).

### 4.6 Inheritance placement note

The mandatory "at least one justified level" is best satisfied system-wide by a genuine IS-A hierarchy; F3's `ScoringFunction` family is a strong candidate, but the project-wide placement should be confirmed so all seven members can cite it consistently — `PENDING_CONFIRMATION` (Project governance, Khairul as Project Leader).

---

## 5. Financial Assessment Data Flow

The sequence below is `CONFIRMED` as the logical contract (spec §16.2); the Java realisation is `PROPOSED`.

```text
[1] Assessment initiation (user/GUI or monitoring trigger)
      ↓
[2] Input data acquisition
      Feature3EvidenceRetriever → F1 adapter → validated actuals (TI, NE, GE, R, AB,
      LES, AME inputs, income records for MNRI, debt accounts/commitments/
      outstanding debt/payment evidence)
                                → F2 adapter → budgets, allocation, utilisation, mapping
      Every item carries a SourceReference (owner ID + Source Status).
      MISSING/STALE/UNAVAILABLE is preserved per item — never substituted.
      ↓
[3] Input validation & eligibility checks
      Per-source: exists? current? sufficient? applicable? verified?
      → per-indicator AvailabilityStatus: AVAILABLE / MISSING / INSUFFICIENT /
        NOT_APPLICABLE / STALE
      ↓
[4] Metric calculations (FinancialMetricCalculator + MnriCalculator, BigDecimal,
      TR-13/14/15)
      Zero denominators never divided: TI=0 → ETIR INSUFFICIENT_DATA;
      zero aggregate budget → BUR excluded; invalid AME → ESC excluded;
      MNRI=0/insufficient → DCRI and ODTI INSUFFICIENT_DATA.
      ↓
[5] Indicator scoring (ScoringFunction × 7 calibrated: ETIR, BUR, BOF, ESC,
      DCRI, PAS, ODTI — spec §3.3)
      Whole-indicator insufficiency rules (independent per indicator):
        DCRI: INSUFFICIENT_DATA if any relevant monthly debt commitment is
        unverifiable OR if MNRI = 0 / cannot be validly established.
        ODTI: INSUFFICIENT_DATA if any required outstanding-debt input is
        unverifiable (no partial calculation) OR if MNRI = 0 / cannot be
        validly established. Incomplete monthly debt commitments affect DCRI
        only; they do NOT by themselves invalidate ODTI when ODTI's own
        outstanding-debt evidence and MNRI remain valid.
        PAS: INSUFFICIENT_DATA if any relevant obligation lacks complete
        due-date or payment evidence (no partial average). Complete evidence
        confirming no current arrears → PAS scores 100. A missing payment
        record is never proof that no arrears exist.
        — all spec §3.3 CONFIRMED.
      Context-only indicators (Spending Trend, ESA, NCF, ABC) computed for context;
      NEVER scored; carry exclusion reason.
      ↓
[6] Domain scoring
      Spending Management / Budget Performance / Savings Health: mean of eligible
      calibrated indicator scores (§3.6).
      Debt Management: DebtDomainAggregationPolicy (§3.4) —
        no applicable debt remains after lifecycle and evidence rules → NOT_APPLICABLE
        (CLOSED accounts are excluded from current calculations, CONFIRMED F1 §22.5;
        ARCHIVED accounts are NOT excluded merely because they are archived and
        remain eligible for ODTI when their outstanding balance is verified);
        ODTI INSUFFICIENT_DATA → whole domain INSUFFICIENT_DATA;
        ODTI STALE → whole domain STALE (spec §3.4 rule 2 CONFIRMED);
        DCRI/PAS scores can never bypass the ODTI mandatory gate;
        ODTI + exactly one of DCRI/PAS eligible → PROVISIONAL
        (DCRI unavailability alone does not prevent PROVISIONAL when ODTI
        and PAS are eligible, and vice versa);
        all three eligible → ASSESSED;
        only ODTI eligible → INSUFFICIENT_DATA, no domain score.
      DomainStatus: ASSESSED / PROVISIONAL / INSUFFICIENT_DATA / NOT_APPLICABLE / STALE
      Coverage recorded (e.g. "2/3 indicators assessed") with exclusion reasons.
      ↓
[7] FHS eligibility & aggregation (FinancialHealthScoreAggregator, §3.5–3.6)
      Eligible domains counted → <2 of 4: no FHS (explicit NOT_PRODUCED)
      → 2–3 eligible: PROVISIONAL FHS → 4 eligible: ASSESSED FHS
      ↓
[8] Result & snapshot creation
      Immutable FinancialAssessmentResult (4 FHS domains + contextual Financial
      Stability indicators) → new AssessmentSnapshot appended
      (only on a genuinely new assessment; source changes later only update
      snapshot SourceStatus, never captured values — CONFIRMED DR-06/§19.3)
      ↓
[9] Optional AI explanation (only after result exists; log-before-display; advisory only)
```

**Missing/incomplete evidence propagation (the "never zero" path):**

- Each evidence item enters the pipeline with an explicit status; unavailable evidence yields an indicator with `AvailabilityStatus != AVAILABLE` and **no score** — structurally impossible to assign zero because `IndicatorResult` separates score-or-exclusion (`PROPOSED`, enforcing `CONFIRMED` CF-03).
- The debt indicators apply stricter whole-indicator rules: a single unverifiable commitment, outstanding-debt input or obligation evidence item makes DCRI, ODTI or PAS respectively INSUFFICIENT_DATA in full — no partial value is calculated and no partial result is labelled PROVISIONAL (`CONFIRMED` spec §3.3).
- An indicator excluded for missing data does not poison the other domains: each domain computes coverage from its own indicators; in Debt Management the ODTI gate determines whether the domain is scoreable at all (`CONFIRMED` spec §3.4).
- A domain with no eligible calibrated indicators is excluded from FHS with an explicit reason; it does not contribute a fabricated score. Debt Management with no applicable debt remaining (after lifecycle and evidence rules: CLOSED excluded; ARCHIVED not excluded per se) is NOT_APPLICABLE rather than zero-scored (`CONFIRMED` spec §3.3/§3.4).
- INSUFFICIENT_DATA propagates upward unchanged: indicator → domain → FHS → display, with the reason preserved at each level.

---

## 6. MNRI Component Boundary

**Ownership:** `CONFIRMED` per the F1 spec §22.7 formula reference and the F3 spec §3.2 definition: MNRI (Monthly Normalised Recurring Income) is calculated by **Feature 3**; Feature 1 provides actual income records only. A consistent direction was also relayed via Khairul (not an owner-confirmed contract). It is not yet a formally updated approved contract — `PENDING_CONFIRMATION` for contract-formalisation (change control), but the ownership itself is supported by the approved specifications. The current F3 specification also defines MNRI's exclusion rules explicitly (§3.2: one-off income, refunds, savings interest and internal transfers excluded, consistent with the Feature 1 definition).

**Placement (v0.2 correction):** `MnriCalculator` is a **shared domain-level component**, not owned by Goal Management. It was previously proposed inside Goal Management because goal feasibility (DR-04) needs it; that placement is now rejected because MNRI is also a direct input to two Debt Management FHS indicators — DCRI (`Monthly Debt Commitments / MNRI`) and ODTI (`Total Outstanding Debt / (12 × MNRI)`, spec §3.2 `CONFIRMED`). Placing it in Goal Management would make Financial Assessment depend on the Goal Management module merely to obtain MNRI, inverting the intended dependency direction (Assessment/Goals feed Insights/Actions/Monitoring, never the reverse) and coupling the FHS pipeline to the goal subsystem's evolution. `PROPOSED` placement: a small shared domain-calculation component (e.g. `advisor/assessment/income/`) that both the Assessment pipeline and Goal Management feasibility call; neither module owns it.

**Isolation design:**

- **Input:** actual income records from F1 (validated amounts, dates, categories). Retrieval is via the F1 adapter; F3 does not read F1 files.
- **Eligibility rules (F3-owned, `PROPOSED` rule set pending governance):** recurring income is identified from income actually received, up to six latest scheduled observations with at least three observations (spec §8.2 `CONFIRMED` principles); excluded from the denominator: one-off income, refunds, savings interest, internal transfers (spec §27.1 DCRI definition `CONFIRMED`). Which concrete F1 income categories map to "regular/recurring" needs a shared classification agreement — `PENDING_CONFIRMATION` with Amzar.
- **Normalisation:** irregular income is not normalised without a defensible method (spec §8.2 `CONFIRMED`); income variability (CV) is contextual only and does not automatically reduce Reliable Income (`CONFIRMED`).
- **Output:** `MnriResult` carrying: normalised monthly amount (BigDecimal), eligibility status, observation count/periods, exclusions applied, source references.
- **Downstream effects (dependency separation, v0.3):** MNRI insufficiency and debt-commitment insufficiency are **separate failure cases**:
  - **MNRI = 0 or cannot be validly established:** both DCRI and ODTI are INSUFFICIENT_DATA (both divide by MNRI; spec §3.3 `CONFIRMED`), and goal feasibility computations needing reliable income report INSUFFICIENT_DATA rather than a fabricated capacity. Under the ODTI-mandatory rule this makes the whole Debt Management domain INSUFFICIENT_DATA (`CONFIRMED` spec §3.4) — an honest consequence, not a silent failure.
  - **Monthly debt commitments incomplete or unverifiable:** DCRI alone is INSUFFICIENT_DATA (whole-indicator rule, spec §3.3 `CONFIRMED`). This does **not** by itself invalidate ODTI: if ODTI's own required outstanding-debt evidence and MNRI remain valid, ODTI stays eligible — and the domain may still be PROVISIONAL when ODTI and PAS are eligible (spec §3.4 rule 5 `CONFIRMED`).
  - **PAS evidence incomplete:** PAS alone is INSUFFICIENT_DATA; DCRI/ODTI are unaffected.
  - MNRI insufficiency does **not** block unrelated indicators (ETIR, BUR, ESC, PAS are independent) — failure isolation by design.

---

## 7. Debt Management Integration Boundary

Feature 1 owns debt records, validation, lifecycle and persistence (`CONFIRMED`, F1 §22.1). Feature 3 consumes validated debt information and requests mutations only through the owner contract (`CONFIRMED`, DM-12).

### 7.1 Responsibility split

Feature 1 owns debt records, validation, lifecycle and persistence (`CONFIRMED`, F1 §22.1). Feature 3 computes the three **scoreable** Debt Management indicators (DCRI, PAS, ODTI — spec §3.1 `CONFIRMED`) from validated F1 evidence; none of the three is context-only.

| Concern | Feature 1 provides / is responsible for providing | Feature 3 computes/owns |
|---|---|---|
| DCRI | Monthly Commitments (validated, per account), income records | MNRI (shared F3 component), DCRI metric + piecewise scoring (§3.3); whole-indicator INSUFFICIENT_DATA on any unverifiable commitment |
| PAS (Payment Arrears Score) | Underlying obligation evidence: obligation due date; payment records and relevant payment amounts/statuses; confirmation that payment records are complete through the assessment date; account lifecycle state; other required obligation evidence | **DPD calculation and PAS** (v0.4): Feature 3 computes `DPD = Assessment Date − Due Date` from the validated due date and the assessment date, applies the approved DPD severity bands (§3.3) and calculates PAS as the arithmetic mean of obligation severity scores (equal weight per obligation); whole-indicator INSUFFICIENT_DATA on any incomplete obligation evidence. Feature 1 owns the underlying debt and payment records and does not need to provide a separately calculated DPD value unless an approved contract explicitly requires it |
| ODTI (Outstanding Debt-to-Income Ratio) | Verified Outstanding Debt per account, lifecycle state, balance verification status + as-of | ODTI metric (`Total Outstanding Debt / (12 × MNRI)`) + piecewise scoring (§3.3); no partial calculation; mandatory for the domain (§3.4) |
| Debt account lifecycle | OPEN/CLOSED/ARCHIVED transitions, closure validation | Consumption rules: CLOSED excluded from current calculations (`CONFIRMED` F1 §22.5); ARCHIVED is a record-management state that does NOT itself exclude an account — an ARCHIVED account with a verified outstanding balance remains eligible for ODTI (`CONFIRMED` F1 §22.5 "archiving must not itself erase history or change Outstanding Debt") |
| Outstanding balance verification | Verification basis/context on Outstanding Debt records | Trusting only verified balances for current calculations |
| Domain aggregation | — | `DebtDomainAggregationPolicy`: ODTI mandatory gate, minimum-two-of-three, NOT_APPLICABLE only when **no applicable debt remains after lifecycle and evidence rules are applied** (`CONFIRMED` spec §3.4: "no applicable active debt", where lifecycle eligibility = non-CLOSED accounts plus ARCHIVED accounts with verified outstanding balances, per F1 §22.5; the working direction on ARCHIVED-with-verified-balance eligibility is subject to the pending category-mapping confirmation) |

### 7.2 Incorporating the Feature 1 Owner clarifications

Each item below is one of four distinct evidence classes, kept separate throughout this section:

1. **Approved Feature 1 specification requirements** — marked `CONFIRMED` with an F1 specification section reference; these are authoritative regardless of any review.
2. **Feature 1 Owner direction reviewed in PR #18** — the initial debt-contract direction; the review approved the direction only, explicitly leaving exact debt-category mapping, authoritative balance source/as-of-date and evidence-completeness requirements to be finalised with the affected owners.
3. **Clarifications relayed through Khairul** — treated as working direction for the architecture, not as confirmed Feature 1 contracts.
4. **Formal Feature 1 contract confirmation** — still `PENDING_CONFIRMATION` for every item in the §13.3 register (category mapping, balance verification triple, BNPL basis, completeness attestation, PAS evidence coverage).

No item below claims formal Feature 1 contract confirmation.

**(a) ODTI eligibility across the six debt categories.** ODTI (Outstanding Debt-to-Income Ratio, `Total Outstanding Debt / (12 × MNRI) × 100%`) is a `CONFIRMED` spec §3.2 indicator and the mandatory Debt Management indicator (§3.4). The **exact category-inclusion mapping remains pending owner confirmation** (PR #18 approved the debt-contract direction only); the working direction is that all six categories may be eligible when an account is applicable and its outstanding balance is verified. Applicable account + unidentified/unverified balance must NOT be treated as zero: ODTI is INSUFFICIENT_DATA with no partial calculation (`CONFIRMED` spec §3.3 "ODTI is INSUFFICIENT_DATA if any required outstanding-debt input cannot be verified; do not calculate from partial debt records"). CLOSED accounts are excluded from current calculations (`CONFIRMED`, F1 §22.5). ARCHIVED is record-management only; an ARCHIVED account with a verified outstanding balance remains ODTI-eligible (`CONFIRMED`, F1 §22.5 "archiving must not itself change Outstanding Debt"). Architecture response: ODTI computation gates on (applicable AND balance-verified) per account; any failing account makes the whole indicator INSUFFICIENT_DATA — verified accounts are never partially summed around an unverifiable one (`PROPOSED` implementation of the `CONFIRMED` no-partial rule; final category inclusion is subject to the pending confirmation).

**(b) Balance verification mechanism.** Ordinary debt accounts currently have optional current balance + user context note; no dedicated balance source reference, verification status or as-of date exists yet. BNPL accounts have instalment-level outstanding amounts, verification dates and notes. Working direction relayed via Khairul (not an owner-confirmed contract): a balance is considered verified when the user confirms it against a current creditor statement or account record, with the source description and confirmation date retained. The **authoritative balance source and as-of-date/verification mechanism remain pending owner confirmation.** Architecture response: F3 needs an agreed **source-reference + as-of-date + verification-status** triple on balance evidence to satisfy its own provenance rules (contracts §10.2 `CONFIRMED` requirement to retain source references). The exact fields live in F1's schema — required F1-side change identified, not invented by F3: `PENDING_CONFIRMATION` (Amzar + change control). F3 will treat "verified" as a required evidence property; unverified balances are INSUFFICIENT_DATA for current calculations (`PROPOSED`).

**(c) BNPL balance ambiguity (avoid double counting).** The authoritative BNPL balance source is unresolved: account-level outstanding balance vs sum of verified instalment-level outstanding amounts. Both must not be added together. Architecture response: F3 consumes exactly **one** balance basis per BNPL account, determined by the contract, and never sums account-level + instalment-level figures. Until resolved, BNPL current-balance calculations that depend on the authoritative balance basis — particularly ODTI — are `BLOCKED` for BNPL accounts specifically. This does not automatically block PAS assessment, which may proceed when its separate obligation, due-date, payment and completeness evidence requirements are satisfied. `PENDING_CONFIRMATION` with Amzar.

**(d) Evidence completeness.** F1 cannot currently confirm that all debt accounts or commitments have been entered. Explicit completeness confirmation is needed for ODTI and DCRI — the **evidence-completeness requirements and mechanism remain pending owner confirmation** (PR #18 left them to be finalised with the affected owners). Architecture response: the F1→F3 debt evidence contract must carry a **completeness attestation** as a first-class evidence property; the need is recognised working direction, while its **final schema and mechanism remain uninvented** — `PENDING_CONFIRMATION` (contract design, Amzar + change control). Effect on DCRI: if any relevant monthly debt commitment cannot be verified, the **entire DCRI indicator is INSUFFICIENT_DATA** — a partially attested commitment set is never partially calculated and never labelled PROVISIONAL (`CONFIRMED` spec §3.3). Effect on ODTI: unattested completeness likewise leaves required outstanding-debt evidence incomplete → ODTI INSUFFICIENT_DATA → the whole Debt Management domain INSUFFICIENT_DATA under the ODTI-mandatory rule (`CONFIRMED` §3.4). The incompleteness is disclosed to the user as the exclusion reason rather than silently degrading the score.

**(e) PAS evidence scope.** PAS is a `CONFIRMED` spec §3.3 scored indicator: the arithmetic mean of severity scores for all current overdue obligations with complete due-date and payment evidence (equal weight per obligation, not amount-weighted; DPD banded 100/80/60/30/0; no current arrears with complete evidence scores 100). **DPD ownership (v0.4):** the specification defines DPD as "days past due for a current overdue obligation" (§3.3) and assigns the PAS calculation to Feature 3, but is silent on who computes the DPD value itself; neither the Feature 1 specification nor the integration documents mention DPD. This design assigns DPD calculation to Feature 3: `DPD = Assessment Date − Due Date`, computed from the validated due date and the assessment date; Feature 3 then applies the approved DPD severity bands and calculates PAS. Feature 1 provides the underlying evidence (due date, payment records and relevant payment amounts/statuses, payment-completeness confirmation through the assessment date, other required obligation evidence) and remains the owner of the debt and payment records — it does not need to provide a separately calculated DPD value unless an approved contract explicitly requires it (`PROPOSED` boundary; no new F1 contract field introduced). Current evidence support: PAS supports BNPL arrears evidence only; other debt categories return `INSUFFICIENT_DATA` until the necessary payment and obligation evidence is available — they must not be assumed arrears-free (`CONFIRMED` spec §3.3 "missing evidence is not proof that no debt/arrears exist"; broader PAS evidence coverage **remains pending owner confirmation** — the Feature 1 Owner has not approved evidence coverage beyond BNPL). BNPL arrears assessment requires: balance verified on the assessment date AND payment records confirmed complete through the assessment date; if relevant evidence is incomplete, PAS is INSUFFICIENT_DATA with no partial average (`CONFIRMED` spec §3.3). Additional `CONFIRMED` rules carried into the design: PAS includes current overdue obligations only (paid-late obligations remain historical evidence but are excluded); a partial payment remains overdue while an unpaid balance remains; informal debt without a due date must not be asserted as arrears.

### 7.3 Insufficient-data propagation in the debt boundary

Each indicator's insufficiency is **independent** and **whole-indicator** (`CONFIRMED` spec §3.3): any unverifiable commitment (DCRI), any incomplete outstanding-debt input (ODTI), or any incomplete obligation evidence (PAS) makes that indicator INSUFFICIENT_DATA in full — no partial calculation, no partial labelling. A shared-input failure propagates only to the indicators that consume it: MNRI failure invalidates DCRI **and** ODTI (both divide by MNRI); commitment-evidence failure invalidates DCRI **only**; obligation-evidence failure invalidates PAS **only**. At domain level the ODTI gate then determines the domain (`CONFIRMED` §3.4): ODTI INSUFFICIENT_DATA → domain INSUFFICIENT_DATA; ODTI STALE → domain STALE; DCRI/PAS can never substitute for ODTI, and ODTI + one eligible supporting indicator still yields PROVISIONAL. Feature 3 never marks a debt source record's status; Source Status stays with F1 (`CONFIRMED`, contracts §8.2).

---

## 8. Feature 1 and Feature 2 Dependencies

All cross-feature interactions below go through agreed contracts; no Java API methods or DTOs are invented as existing — every concrete interface is `PROPOSED` and its final shape is TBD per contracts §12.

| # | Consuming F3 component | Provider | Required information / operation | Availability today | Unresolved contract question |
|---|---|---|---|---|---|
| D1 | Assessment (ETIR, NCF) | F1 | Total Income, Net Expenses, Gross Expenses, Refunds for a period | Defined in F1 spec (Financial Summary formulas) | Concrete retrieval interface (TBD); period/complete-month definition |
| D2 | Assessment (ESC, ESA, ABC) | F1 | Liquid Emergency Savings, Actual ES, EST, AME; AME definition = mean NE over up to three recent eligible months, provisional fallback if fewer (`CONFIRMED` F1 §9.3) | Documented | Which months are "eligible"; whether provisional AME makes ESC PROVISIONAL — `PENDING_CONFIRMATION` (Amzar) |
| D3 | Assessment (BUR) | F1 + F2 | Aggregate eligible Net Expenses (F1); aggregate eligible Monthly Budgets, unbudgeted/zero excluded (`CONFIRMED` contracts §6.3) | Documented | Retrieval interface; period alignment between F1 expenses and F2 budget periods |
| D4 | Assessment (BOF) | F2 | Overrun category-months; eligible budgeted category-months | F2 defines per-category utilisation, excess, zero-budget, unbudgeted treatment | **GAP:** no document defines "eligible complete category-month" for BOF — `BLOCKED` for BOF only; raise with Fawwaz |
| D5 | Assessment (DCRI, MNRI), Goal feasibility | F1 | Monthly Debt Commitments (validated, per account), income records, completeness attestation | Commitments defined (F1 §22.3); completeness attestation not yet defined | Completeness attestation mechanism — `PENDING_CONFIRMATION` (any unverifiable commitment → whole DCRI INSUFFICIENT_DATA, spec §3.3 `CONFIRMED`) |
| D6 | Assessment (ODTI, PAS), Goal Mgmt (debt-repayment goals) | F1 | Verified Outstanding Debt per account (category inclusion per pending mapping), lifecycle state, balance verification status + as-of; BNPL instalment-level evidence; per-obligation due dates, payment records (amounts/statuses) and payment-completeness confirmation through the assessment date — from which F3 computes DPD itself (`DPD = Assessment Date − Due Date`, §7.2(e)) | Balance verification basis partially described (relayed direction; pending owner confirmation); fields not yet schema-fixed | Verification triple (source, status, as-of) on balances; BNPL balance basis (account-level vs instalment-sum); evidence-completeness attestation; exact debt-category inclusion — `PENDING_CONFIRMATION` |
| D7 | Insights, Monitoring | F1 | Source-change notifications/evidence for re-evaluation (transaction corrected/deleted; savings changed) | Defined logically (contracts §4.4, IA §7) | Notification mechanism TBD (contracts §12) |
| D8 | Insights, Monitoring | F2 | Budget/allocation/mapping change notifications | Defined logically | Notification mechanism TBD |
| D9 | Guidance context | F1 | Subscription commitments as forecast context (validated, consent-aware) | Defined (F1 §24 scope enhancement; IA-F1-SR-05) | Consent representation in the contract |
| D10 | Action Planning → F1 | F1 | Controlled action requests (mutations F3 initiates, F1 executes) | Contract fields `CONFIRMED` (§17.1); DM-12 | Dispatch mechanism, confirmation UX in owning module — TBD |
| D11 | Action Planning → F2 | F2 | Controlled action requests for budget/allocation changes | Contract fields `CONFIRMED` | Dispatch mechanism — TBD |
| D12 | Goal Management | F1 | Linked Custom Saving Target balance for SAVINGS goals (one-to-one) | Defined (spec §8.3) | Linkage identifier representation |
| D13 | Goal Management | F1 | Baseline/current Outstanding Debt for DEBT_REPAYMENT goals | Defined | Balance verification triple (shared with D6) |

**Dependency principles:** F3 retrieves minimum required data only (`CONFIRMED`, contracts §5.2); one unavailable source never fabricates a combined result (`CONFIRMED`, §7.3); Source Status and Processing Status remain separate (`CONFIRMED`, §8).

---

## 9. Persistence and Assessment Snapshot Design

### 9.1 Proposed F3 TXT files

All conventions below are `CONFIRMED` project standards (README §7, IA §10): UTF-8; pipe-delimited fields with escaping; one record per line; explicit file headers identifying format, schema version and entity type; null token `\N` distinguishing null from empty string; validation of supported schema versions; no silent overwrite of corrupted/unsupported data. Names and file split are `PROPOSED`; **the concrete schema is deliberately not invented here** (spec §24 defers TXT schemas to technical design).

| Proposed file (name PROPOSED) | Entity | Notes |
|---|---|---|
| `f3_assessments.txt` | Assessment records (result + coverage + rule versions) | One row per assessment; append-only |
| `f3_assessment_snapshots.txt` | §19.3 snapshots (SnapshotID, RecordType, SourceRecordIDs, GeneratedTimestamp, RelevantValues, DataPeriod, MetricRuleVersion, SourceStatus, SnapshotPurpose) | New snapshot only on new assessment; later source changes update SourceStatus only |
| `f3_insights.txt` | Insight records incl. family linkage, severity history | Fields per §13.3 suggested record fields |
| `f3_goals.txt` | Goal definitions, lifecycle, progress, commitments | Goals with history are never physically deleted (`CONFIRMED` §8.2) |
| `f3_action_plans.txt` | Plans and per-action execution records | ResponseCode and ExecutionStatus recorded separately (`CONFIRMED` §17.2) |
| `f3_conversation_history.txt` | User-visible conversation records (transcripts) | Retention/deletion controlled separately from the AI Log (`CONFIRMED` BR-22, DR-05) |
| `ai_log.txt` | AI response log (final responses + minimal source evidence) | **Not an F3-owned planning artefact:** the AI Log is written by the AIHelper boundary (log-before-display, spec §20.4) and has its own separate retention/deletion control from Conversation History (`CONFIRMED` BR-22/§9). Listed here only to make the separation explicit |
| `id_counters.txt` | Shared ID counter resource | `CONFIRMED`; F3 allocates IDs through the shared mechanism |

### 9.1.1 Conversation History vs AI Log (v0.2 clarification)

Two distinct records, never merged (`CONFIRMED` spec §9, BR-22, DR-05):

- **Conversation History** (`f3_conversation_history.txt`): user-visible, persisted, user-controllable deletion; an F3-owned Advisory Management record.
- **AI Log** (`ai_log.txt`): every AI response displayed to the user is appended here **before** display (log-before-display, spec §20.4 `CONFIRMED`); logging failure suppresses the response. It is the AI integration boundary's operational log with its **own separate retention/deletion control**; it is not the conversation transcript and is not duplicated into Conversation History.
- The persistence layer for Advisory Management persists Conversation History only; AI Log writes happen in the AIHelper calling path, coordinated so both satisfy their separate retention rules.

### 9.1.2 AssessmentHistoryStore vs snapshot storage (v0.2 clarification)

Two complementary F3-owned assessment artefacts (`PROPOSED` split, grounded in `CONFIRMED` §19.3/DR-06):

- **`AssessmentHistoryStore`** (in-memory + `f3_assessments.txt`): the append-only register of assessment *results* — FHS, domain scores/statuses, coverage, exclusion reasons, rule versions. It answers "what assessments exist and what did each conclude?" and supports history retrieval and new-assessment gating.
- **`AssessmentSnapshotStore`** (`f3_assessment_snapshots.txt`): the immutable *evidence* records per §19.3 — SnapshotID, RecordType, SourceRecordIDs, GeneratedTimestamp, **RelevantValues** (the minimum values needed to explain the result, incl. raw metric values and source values relied upon), DataPeriod, MetricRuleVersion, aggregate SourceStatus with per-source status, SnapshotPurpose. It answers "what evidence supported this result at that time?" Its only permitted mutation is the source-status update on existing snapshots when sources change; captured values are never rewritten.
- **Historical interpretation requirement:** when a source record later changes, historical interpretation relies on the snapshot retaining the captured values and source references; the snapshot's SourceStatus is updated (CURRENT → SOURCE_MODIFIED/SOURCE_DELETED) but its captured RelevantValues are never rewritten (`CONFIRMED` §19.3, DR-06). The assessment result record and its snapshot reference each other; neither replaces the other.
- Exact `RelevantValues` serialisation, SnapshotID format and per-source status representation remain deferred to the detailed technical design (spec §24/§29) — not invented here.

### 9.2 Entity ownership and boundaries

- F3 writes only F3-owned files; never F1/F2 files (`CONFIRMED`, IA §11.1).
- `id_counters.txt` is shared; F3's writes must preserve uniqueness and non-reuse (`CONFIRMED`, IA §11.2).
- Snapshot `RelevantValues` serialisation and per-source status retention are technical-design items — TBD, to be fixed in the detailed TD.

### 9.3 Load/save and error handling

- On startup, F3 loads its files, validates headers/schema versions, and refuses to silently rewrite unsupported or corrupted data (`CONFIRMED`, README §7).
- Persistence failure ⇒ the affected operation is not reported successful (`CONFIRMED`, IA §9.2). An assessment that computed successfully but failed to persist is disclosed as computed-but-not-persisted, never as a completed assessment.
- Atomic file operations within F3's owner-module boundary are required (`CONFIRMED`, spec §6.4); the concrete write-replacement/backup/recovery mechanism is TBD (spec §24, F1 OI-06 parallel).

---

## 10. Error and Insufficient-Data Propagation

### 10.1 Distinction table

| Condition | Example | Representation | Propagation behaviour |
|---|---|---|---|
| Invalid user input | Malformed GUI submission | Validation error result (not an exception crash) | Rejected at the boundary; GUI displays backend validation (`CONFIRMED` IA-GUI-02 principle) |
| Missing evidence | No budget record for period | `AvailabilityStatus.MISSING` on the evidence item | Indicator unscored with reason; domain coverage reflects it; never zero (`CONFIRMED` CF-03) |
| Incomplete source records | Unverified debt balance; incomplete monthly debt commitments | Evidence property (verification status/completeness) | INSUFFICIENT_DATA for the indicators whose own required evidence is incomplete — DCRI for commitments, ODTI for outstanding-debt inputs, PAS for obligation evidence; each failure is isolated to its indicator and never treated as zero (spec §3.3 `CONFIRMED`) |
| Unavailable external service | AIHelper/network down | `AIServiceException` (`CONFIRMED`, mandatory) | Advisory-only impact; disclosed fallback; core F1/F2/F3 computation unaffected (`CONFIRMED` CF-10) |
| Persistence failure | TXT write fails | Operation result = failed | No false success; prior valid state preserved; recovery per approved procedure (`CONFIRMED` IA §9.2) |
| Business-rule violation | Action on stale expected state | `STALE_STATE_CONFLICT` ResponseCode (`CONFIRMED` §17.2) | Request rejected by owner; F3 refreshes proposal + re-confirmation (`CONFIRMED` §17.3) |

### 10.2 Status vocabularies

- Source Status: owner-owned, per-source; snapshot aggregate = `CURRENT / SOURCE_MODIFIED / SOURCE_DELETED` with per-source status retained (`CONFIRMED` §19.3). F3 never alters an owner's source status.
- Processing Status: F3's own dependent-processing record; values TBD (`CONFIRMED` deferral, contracts §8.3).
- Assessment coverage statuses: `ASSESSED / PROVISIONAL / INSUFFICIENT_DATA / NOT_APPLICABLE / STALE` (`CONFIRMED` §3.4).
- Indicator availability: `AVAILABLE / MISSING / INSUFFICIENT / NOT_APPLICABLE / STALE` (+ `SOURCE_MODIFIED / SOURCE_DELETED` handled on `SourceReference`, not mixed into availability — `PROPOSED`, per Khairul's v0.2 correction).
- FHS: `ASSESSED / PROVISIONAL / NOT_PRODUCED` (third value `PROPOSED` as the explicit <2-of-4-domains outcome; PROVISIONAL = 2–3 eligible domains, ASSESSED = 4 — per `CONFIRMED` spec §3.5).
- The three status groups (Source / Processing / Coverage) are never collapsed (`CONFIRMED`, contracts §8.1).

---

## 11. Testing Architecture

No tests have been executed; the following is design (`PROPOSED` throughout, mapped to `CONFIRMED` requirements).

| Test kind | Supported by | Key targets |
|---|---|---|
| Unit | Pure domain core (no I/O, injected inputs) | `FinancialMetricCalculator` (every formula), each `ScoringFunction` (5 mandatory test categories — boundary, monotonicity, extreme, missing-data, regression; `CONFIRMED` §3.9), `FinancialHealthScoreAggregator` (FHS eligibility: <2/2–3/4 domains), `DebtDomainAggregationPolicy` (all §3.4 rows), MNRI eligibility |
| Integration | Orchestrator + adapters against fixture evidence | FA-AC-03/04/05; FHS coverage display; evidence-status propagation; D1–D13 contract behaviours once interfaces exist |
| Persistence | Store classes with temp TXT fixtures | Snapshot round-trip; `\N` and escaping; restart reload; schema-version rejection; counter non-reuse; snapshot SourceStatus-update-only behaviour (IA-PER series) |
| Boundary/edge | Domain core | ETIR exactly 100 → 1.00; ETIR >100 → 0; BUR exactly 100; ESC exactly 6; BOF 0/100; TI=0; zero aggregate budget; **DCRI 0%, 20%, 20.01%, 40%, 40.01%, 60%, 60.01%; ODTI 0%, 25%, 25.01%, 50%, 50.01%, 75%, 75.01%; PAS DPD 0, 1, 30, 31, 60, 61, 90, 91** (all `CONFIRMED` spec §3.9 debt boundary values); monotonicity: DCRI/ODTI scores non-increasing as ratios rise, PAS non-increasing as DPD rises; ARCHIVED-with-verified-balance ODTI (not excluded merely by archive state); CLOSED account excluded; BNPL single-balance-basis; whole-indicator insufficiency for DCRI/ODTI/PAS |
| Missing-data (debt-specific, v0.3) | Domain core | **PAS complete evidence confirming no current arrears → scores 100** (a valid zero-arrears result, not missing data); **PAS evidence missing/incomplete so arrears cannot be ruled out → INSUFFICIENT_DATA — a missing payment record is never proof that no arrears exist**; MNRI=0/invalid → DCRI and ODTI INSUFFICIENT_DATA, domain INSUFFICIENT_DATA via ODTI gate; commitments unverifiable but outstanding-debt evidence + MNRI valid → DCRI INSUFFICIENT_DATA only, ODTI eligible, domain PROVISIONAL possible (ODTI+PAS); ODTI STALE → domain STALE (not INSUFFICIENT_DATA); obligation evidence incomplete → PAS INSUFFICIENT_DATA only |
| Regression | Golden-value tests versioned by MetricRuleVersion/ScoringRuleVersion | Future calibration changes show as intentional, reviewable test changes; the DCRI/PAS/ODTI models are the **approved** calibration baseline (spec §3.3) — but a scoring function cannot contribute to operational FHS use until all five test categories pass and the applicable evidence conditions are satisfied; these models are not universally validated financial-health scales |

Independently testable components: the entire domain core (via synthetic `AssessmentInput` fixtures — no F1/F2 needed); persistence (via result fixtures — no domain core needed); MNRI (pure). This supports the increments in §13.3.

Fabrication guard: per project rules, no test is reported PASS without recorded execution evidence.

---

## 12. Architectural Alternatives and Trade-offs

| Decision | Alternatives considered | Recommendation & rationale |
|---|---|---|
| Layered feature module vs flat feature package | Single `advisor` package with no layer separation; per-GUI-screen manager classes | Layered (`PROPOSED`): separates formula authority from orchestration and I/O, making the mandatory scoring tests practical and the GUI contract stable. Cost: more classes — justified by the ≥10-class requirement being genuinely satisfied by domain content, not padding |
| Pluggable scoring functions vs hardcoded score switch | One class with a `switch` over indicator → score | Pluggable (`PROPOSED`): the seven approved calibrations and any future testing-driven revision (spec §3.3 review/revision path) become additive new implementations and rule versions; each function carries its own rule version; polymorphism is genuinely justified |
| Evidence packaged as input aggregate vs domain querying features directly | Domain classes calling F1/F2 retrievers inline | Input aggregate (`PROPOSED`): keeps the domain pure (unit-testable without F1/F2), makes evidence status explicit at one seam, and concentrates contract changes in one adapter layer |
| F3-owned shared MNRI component vs Goal-Management-owned or F1-owned | MNRI inside Goal Management; F1 computing normalised recurring income | Shared domain-level component (`PROPOSED`): MNRI feeds two Debt Management FHS indicators (DCRI, ODTI) AND goal feasibility; owning it in Goal Management would invert the dependency direction (Assessment would depend on Goals); F1 ownership is rejected (`CONFIRMED` per spec §3.2, which defines MNRI as an F3 assessment input, with consistent direction relayed via Khairul; the F1 Owner's PR #18 review approved the debt-contract direction only and is not the approval source here). A shared calculation component keeps both consumers decoupled from each other |
| Snapshot-per-assessment vs mutable current-assessment record | One overwritable "latest assessment" row | Snapshot append-only (`CONFIRMED` DR-06): history integrity, change explanation (§3.7), and source-modification tracking all require immutable history |
| One TXT codec shared vs per-file custom parsers | Hand-rolled parsing per file | Shared codec (`PROPOSED`): escaping/null-token rules are easy to get subtly wrong; one tested codec beats four divergent parsers |

---

## 13. Risks, Unresolved Questions and External Dependencies

### 13.1 Decisions already supported by authoritative requirements (`CONFIRMED`)

- Functional structure: **six functional domains + one Financial Goal Management subsystem + one Cross-Cutting Requirements group** (spec §2/§2.3), 97-component inventory as traceability baseline; the **four FHS scoring domains** (spec §3.1) are a separate, smaller set — never conflate the two.
- Four-domain FHS with 2-of-4 eligibility: 2–3 eligible → PROVISIONAL FHS; 4 → ASSESSED; <2 → no FHS (spec §3.5–3.6 `CONFIRMED`).
- Debt Management domain: DCRI, PAS, ODTI are all calibrated scoreable indicators; ODTI mandatory; if ODTI is INSUFFICIENT_DATA or STALE the whole domain is INSUFFICIENT_DATA or STALE respectively (spec §3.4 rule 2 `CONFIRMED`); minimum two of three eligible; NOT_APPLICABLE only when no applicable debt remains after lifecycle and evidence rules (CLOSED excluded; ARCHIVED not excluded per se — F1 §22.5).
- Whole-indicator insufficiency for DCRI/ODTI/PAS on incomplete evidence; no partial calculation (spec §3.3 `CONFIRMED`).
- Java authority; AI advisory-only via single AIHelper; log-before-display; Conversation History and AI Log separate controls.
- Action contract minimum fields; ResponseCode/ExecutionStatus separation; idempotency.
- Array storage + counters; TXT conventions; BigDecimal + TR-13/14/15.
- Immutable snapshots; CLOSED-debt exclusion; ARCHIVED does not change Outstanding Debt.
- MNRI owned by F3 (spec §3.2 definition; consistent direction relayed via Khairul); MNRI = 0 or unsupported → DCRI/ODTI INSUFFICIENT_DATA.

### 13.2 Proposed technical decisions (this document — `PROPOSED`)

- Layered structure and package placement under `advisor`.
- All class names in §4; `FhsStatus.NOT_PRODUCED`; `ScoringFunction` (seven implementations) as the inheritance candidate; `DebtDomainAggregationPolicy` as a separate domain rule class.
- Shared domain-level `MnriCalculator` placement (§6).
- Input-aggregate seam (`AssessmentInput`) and shared `TxtRecordCodec`.
- Proposed F3 file set (§9.1) and the `AssessmentHistoryStore` vs snapshot-storage split (§9.1.2); computation/persistence separation.

### 13.3 Pending confirmations

| Question | Owner | Blocking effect |
|---|---|---|
| ~~**SPEC-01**~~ **RESOLVED (v0.7):** the Project Leader's working-tree specification revisions align all previously inconsistent locations with the §3.1–§3.6 four-domain 2-of-4 model — BR-07 ("at least two"), the Version 1.0 Change Summary (clarification 5), §27.1 (the "DCRI is contextual" sentence removed; the block is now silent on treatment, which is a minor omission, not a contradiction), §27.2 (prose "at least two of the four" with formula `m ≥ 2`), and FA-AC-01/02 ("fewer than two" / "two or more"). Resolution evidence retained; historical record preserved, not removed. Minor residual: the §27.1 DCRI block states no treatment sentence (the calibrated treatment lives in §3.2/§3.3) — optional future clarification | Khairul (F3 Owner, as specification authority) | Resolved — no longer blocks any work; the residual §27.1 silence is an optional documentation clarification only |
| Debt Management calibration status (v0.7): the DCRI piecewise and PAS DPD-band scoring models are **APPROVED** as the current project-defined calibration baseline (spec §3.3), subject to further review and potential revision based on testing evidence. Approval authority: Feature 3 specification / Project Governance (Project Leader) — **not** the Feature 1 Owner's PR #18 review, which approved the Feature 1 debt-contract direction only. Distinguished: calibration approval ≠ implementation readiness ≠ evidence completeness/eligibility ≠ operational validation — operational FHS use still requires the five mandatory test categories and applicable evidence conditions. Not represented as universally validated scales | Khairul (F3 Owner / Project governance) — approval recorded in the specification and Project Leader's v0.8 architecture approval | No longer blocks: calibration is approved. Remaining blocks on operational FHS use are testing and evidence conditions only (§11, §13.5) |
| AME "eligible month" criterion; provisional-AME → ESC status | Amzar | Blocks ESC edge-case tests only |
| BOF "eligible complete category-month" definition (documentation gap; spec §3.2 now states it "follows the Feature 2 contract and must not be inferred by Feature 3" but the Feature 2 specification does not yet define it) | Fawwaz | Blocks BOF implementation only |
| Exact debt-category inclusion mapping for debt indicators (which of the six F1 categories participate in ODTI/DCRI/PAS and under which conditions) — PR #18 approved the debt-contract direction only; exact category inclusion was explicitly left for finalisation with the affected owners | Amzar + change control | Blocks final ODTI/DCRI/PAS category-eligibility rules; does not block other technical design |
| Authoritative balance source and as-of-date / verification mechanism (source/status/as-of triple) on F1 debt balances | Amzar + change control | Blocks ODTI finalisation; goal DEBT_REPAYMENT evidence |
| BNPL authoritative balance basis (account-level vs instalment-sum) | Amzar | Blocks BNPL current-balance calculations |
| Debt evidence completeness attestation — requirements and mechanism (PR #18 left evidence-completeness requirements for finalisation with the affected owners; schema/mechanism TBD) | Amzar + change control | Blocks DCRI/ODTI end-to-end evidence completeness |
| PAS evidence coverage across non-BNPL debt categories: current evidence support is limited to supported BNPL arrears evidence; unsupported categories (Education Loan, Personal Loan, Credit Card, Informal Debt, Other Debt) remain `INSUFFICIENT_DATA` until the required due-date, payment and obligation evidence is supported, and must not be assumed arrears-free. This blocks PAS **operational scoring for those unsupported categories only** — it does not block PAS assessment for BNPL, which remains subject to its own evidence requirements (balance verified on the assessment date; payment records confirmed complete through the assessment date). The domain-level effect follows the §3.4 aggregation rules (PAS insufficiency alone leaves ODTI and DCRI unaffected) | Amzar (F1 evidence support) + Fawwaz where categories intersect budget evidence | Blocks PAS operational scoring only for unsupported debt categories; BNPL-supported PAS assessment is not automatically blocked (its own evidence requirements still apply) |
| Concrete F1/F2 retrieval interfaces and change-notification mechanism | Amzar + Fawwaz (contracts §12 TBD) | Blocks integration increment; domain core unaffected |
| Inheritance-level project-wide placement of the justified IS-A hierarchy (F3's `ScoringFunction` family is the candidate) | Khairul (Project Leader) | Does not block unrelated Feature 3 technical design. However, a justified project-wide IS-A hierarchy must be confirmed and implemented before the project can claim that the mandatory inheritance requirement has been satisfied. |
| Action dispatch mechanism; atomic persistence strategy; ID format | Technical design (later stage) | Blocks persistence/action increments |

### 13.4 Technical risks

1. **MNRI single-point dependency:** two of three Debt Management indicators (DCRI, ODTI) divide by MNRI, and ODTI is domain-mandatory — an MNRI that is zero or cannot be validly established makes both DCRI and ODTI INSUFFICIENT_DATA and therefore the entire Debt Management domain INSUFFICIENT_DATA. This is correct per the specification but concentrates evidence risk in one calculation; the GUI must surface the reason clearly. Mitigation: explicit coverage/exclusion display. (Note: this is the MNRI-failure case only — incomplete debt *commitments* invalidate DCRI alone and leave ODTI eligible; see §7.3.)
2. **Debt evidence completeness is currently unattainable:** until the completeness attestation and balance-verification mechanisms exist on the F1 side, DCRI/ODTI will in practice be INSUFFICIENT_DATA and Debt Management unscoreable — meaning FHS is at best PROVISIONAL over the remaining three domains. Honest but limited early behaviour; resolves when contracts land.
3. **Contract churn:** F1/F2 retrieval interfaces are TBD; adapters must isolate the domain core so interface changes don't cascade.
4. **Escaping/schema errors in TXT persistence** — mitigated by the single tested codec proposal.
5. **Double counting in debt evidence** (account vs instalment balances; payment vs principal) — mitigated by single-basis consumption rules and F1's DM-05/DM-16.
6. **Scope magnitude:** 97 components; mitigated by the module decomposition and one-bounded-component-at-a-time rule (`CONFIRMED` §22.2).

### 13.5 Recommended implementation sequence (dependency-ordered)

**Blocking scope (v0.6 clarification, updated v0.7):** the unresolved cross-feature items in §13.3 do **not** block all technical design work. Detailed technical design may proceed for any component whose design does not depend on an unresolved decision. Components affected by incomplete F1/F2 contracts must remain explicitly **provisional** or **blocked** in the design, as appropriate; SPEC-01 is resolved and the debt calibration is approved, so only testing/evidence conditions gate operational FHS use. **Implementation** (Java code) must not proceed for a component whose required specification, contract or approval remains unresolved. Unrelated technical design work is not made dependent on closing every outstanding issue.

1. ~~Resolve SPEC-01 and record the debt calibration baseline approval~~ — **both resolved** (v0.7): the working-tree specification now aligns all FHS rule locations with the four-domain 2-of-4 model (SPEC-01 resolved), and the DCRI/PAS/ODTI calibration models are the approved baseline (spec §3.3). Remaining: record the owner-clarification contract changes (change control); commit the specification revisions through the normal workflow. *Residual blocks: operational FHS use of debt scoring awaits the five mandatory test categories and evidence conditions, not calibration approval.*
2. Detailed technical design document (schemas, IDs, interfaces) — the next stage after this proposal; may start for unblocked components (per the blocking scope above).
3. Increment A: domain core Assessment (enums, result types, calculator, seven scoring functions, `DebtDomainAggregationPolicy`, aggregator) + unit tests — **not blocked** by F1/F2 interfaces; debt scoring rules are unit-testable against the approved calibration baseline, whose operational FHS use remains gated on test and evidence completion (spec §3.3).
4. Increment B: shared MNRI component + Goal evidence types (unit-testable, pure).
5. Increment C: persistence (codec, snapshots, history store) once schema/ID decisions are approved.
6. Increment D: adapters/orchestration after contract interfaces agreed with Amzar/Fawwaz.
7. Increment E: Insights, then Guidance/Actions/Monitoring/Advisory per bounded-component rule.

---

## 14. Self-Check Record (v0.3–v0.8 development audits; finalised at v1.0)

- All 13 required sections present (1–13 above).
- Every significant decision labelled `CONFIRMED` / `PROPOSED` / `PENDING_CONFIRMATION` / `BLOCKED`.
- Project constraints checked: no Collections storage proposed; arrays+counters; BigDecimal; TXT conventions respected; no cross-feature file access; AI advisory-only; no fabricated test results.
- v0.7 pre-approval review: SPEC-01 recorded as RESOLVED against the current working-tree specification (all six FHS rule locations verified consistent; historical §13.3 evidence preserved); DCRI/PAS/ODTI calibration recorded as the APPROVED project-defined baseline (spec §3.3) — approval distinguished from implementation readiness, evidence completeness and operational validation; the models are not universal validated scales. Architecture style: TR-01 Option A (Layered Modular Monolith) recorded as approved in v0.5 (§1.1) — only implementation-level layering remains `PROPOSED`. Genuinely unresolved items retained: F1 balance-verification triple, BNPL balance basis, evidence-completeness attestation, PAS category evidence coverage, concrete F1/F2 retrieval interfaces, deferred TD items.
- v0.2 consistency audit performed against the current specification as amended by PR #18: the obsolete five-domain / 3-of-5 model was removed from the **operative architecture model** (all sections describing how Feature 3 is designed and built); DCRI/PAS/ODTI no longer described as context-only; partial-DCRI-as-PROVISIONAL removed; Debt Management included in FHS scoring; MNRI no longer owned by Goal Management; the implementation modules kept distinct from the four FHS domains throughout. Old three-of-five wording appeared **only** in the evidence quotes documenting SPEC-01 and its source-level inconsistency (§13.3, source-status note) — deliberate evidence, not an oversight; **SPEC-01 was subsequently RESOLVED by the Project Leader's working-tree specification revisions (recorded v0.7)**, and the historical evidence in §13.3 is preserved rather than removed.
- v0.3 consistency audit: "seven functional domains" corrected everywhere to "six functional domains + one Financial Goal Management subsystem + one Cross-Cutting Requirements group"; `AssessmentSnapshotStore` separated from `AssessmentHistoryStore` (§4.4 now consistent with §9.1.2); "active debt" ambiguity resolved (CLOSED excluded, ARCHIVED not excluded per se — §5/§7); PAS complete-evidence/no-arrears vs incomplete-evidence test scenarios added (§11); ODTI-STALE domain behaviour recorded as `CONFIRMED` per spec §3.4 rule 2 (domain STALE — not INSUFFICIENT_DATA); MNRI/DCRI/ODTI evidence dependencies separated so incomplete commitments invalidate DCRI only, not ODTI.
- v0.4 targeted audit: PAS/DPD ownership wording checked across §5, §7.1, §7.2(e), §7.3 and §11 — Feature 3 consistently owns DPD calculation and PAS; Feature 1 consistently provides due dates, payment records and completeness confirmation only; no new F1 contract field introduced; no approved requirement changed. All v0.3 corrections and unresolved governance issues (SPEC-01, debt calibration approval, F1/F2 pending confirmations) retained unchanged.
- Finalisation (v1.0): the approved v0.8 content was preserved without redesign; all draft/review-process indicators were removed; technical maturity labels remain accurate; document approval is distinct from implementation readiness.
- No Java implementation has been introduced; no build or test execution has occurred; no Git publication has been performed by this document's preparation process. Document approval does not constitute implementation readiness.

---

# End of Document — Version 1.0 (APPROVED)
