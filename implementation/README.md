# Implementation — From Specifications to Growing Method Intelligence

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed implementation roadmap; runtime implementation and conformance pending  
**License:** Apache-2.0

## 1. Purpose and scope

This directory is the engineering entry point for the MI-SESI graduation project. Its purpose is to translate the research program into a bounded, reproducible system that can discover candidate methods, challenge them, independently evaluate them, localize failures and preserve reusable method intelligence. It is not a production trading platform, an investment recommendation or a claim of profitability.

The minimum complete graduation milestone is MVP-2. MVP-3 and MVP-4 extend the same native learning loop rather than replace it. A correct rejection of every candidate may be a successful engineering demonstration; it is not evidence of trading utility.

Read [MI-SESI-012](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md), the [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md) before implementing. The eight specifications govern interfaces and semantics; this README proposes packaging and implementation order, not replacement contracts.

## 2. Engineering principles

- **Spec-First:** establish versioned object contracts and acceptance fixtures before runtime code.
- **Conformance Before Runtime:** test temporal integrity, protected distinctions, authority boundaries and failure behavior before integration or optimization.
- **Bottom-Up:** begin with small deterministic fixtures and a native exhaustive reference implementation.
- **Explicit Leftover:** retain unknown coverage, counterexamples, competing explanations, resource exhaustion and failed candidates.
- **Native Evidence First:** retain raw observations and transformation lineage; encoding is a calling aid, not an independent qualification authority.
- **Independent Qualification:** separate proposal, frozen evaluation and scoped registry admission.
- **Bounded Growth:** every evolution run has a finite budget, stopping policy and reversible definition changes.
- **Collective Learning:** archive reproducible methods and negative results as well as successful outcomes.

## 3. Proposed source layout

The following is a future layout, not an inventory of existing source files. Start with a modular single-process implementation; separate services only when measured resource, isolation or deployment needs justify them.

```text
implementation/
├── README.md
├── contracts/
├── market_data/
├── event_language/
├── normalization/
├── structural_organization/
├── encoding_localization/
├── method_discovery/
├── evidence_falsification/
├── execution_validation/
├── method_registry/
├── method_evolution/
├── plugins/
│   ├── companion_information/
│   └── subject_intelligence/
├── simulation/
└── tests/
    ├── fixtures/
    ├── conformance/
    ├── integration/
    └── replay/
```

A practical starting stack is Python, typed records, NumPy for numerical operations, SQLite for a local append-only registry and immutable JSON/CSV artifacts for small fixtures. These are recommendations, not requirements. Pin dependency versions and record numerical tolerances. Introduce vector indexes, distributed execution and external LLM providers only after the native baseline is reproducible. No credentials, live brokerage integration or proprietary datasets are required for MVP-2.

## 4. Nine logical Brain Units

| BU | Responsibility | Proposed module | Governing SPEC |
|---|---|---|---|
| BU-01 | Event Representation | market_data, event_language | 001 |
| BU-02 | Sentence Discovery | event_language | 001 |
| BU-03 | Structural Organization | normalization, structural_organization | 002, 003 |
| BU-04 | Encoding and Localization | encoding_localization | 003 |
| BU-05 | Method Discovery and Proposal | method_discovery | 004, 005, 006 |
| BU-06 | Two-Ways Evidence and Falsification | evidence_falsification | 005 |
| BU-07 | Execution and Independent Validation | execution_validation, simulation | 007 |
| BU-08 | Method Intelligence Library | method_registry | 006 |
| BU-09 | Method Evolution | method_evolution | 008 |

BU identifiers denote logical responsibilities, not nine mandatory processes. Normalization is initially a service of BU-03. Subject intelligence is an optional evidence plugin called by BU-06 and BU-09. LLM assistance is cross-cutting and is not a tenth BU. BU-08 freezes candidates before evaluation and archives decisions afterward; it cannot override BU-07 gate results.

```mermaid
flowchart TD
 A[BU-01 Event Representation] --> B[BU-02 Sentence Discovery]
 B --> C[BU-03 Structural Organization]
 C --> D[BU-04 Encoding and Localization]
 C -->|Native bypass| E[BU-05 Method Discovery and Proposal]
 D --> E
 E --> F[BU-06 Two-Ways Evidence and Falsification]
 F --> G[BU-08 Freeze candidate and protocol]
 G --> H[BU-07 Execution and Independent Validation]
 H --> I[BU-08 Archive decision and scoped admission]
 I --> J[BU-09 Method Evolution]
 J -->|Bounded candidate delta| E
 J -->|Representation residual| C
```

The two BU-08 boxes represent the same logical unit. Feedback may target any affected BU under SPEC-008. The graph is not a mandatory synchronous pipeline.

## 5. Contract-first implementation backlog

| Contract | First deliverable | Required negative challenge |
|---|---|---|
| [SPEC-001](../specs/SPEC-001-Market-Event-and-Event-Sentence.md) | Immutable observations, events, overlapping sentences | Future availability, missing data, duplicate evidence |
| [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md) | Versioned X/time, Y/amplitude and coupled comparison | Protected-feature violation despite low distance |
| [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md) | Native CCC/DT and localization records | Nontransitive similarity, stale index, missed candidates |
| [SPEC-004](../specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md) | Separate pattern, zone and impact contracts | Expired zone, premature trigger, future impact leakage |
| [SPEC-005](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md) | Independent directional evidence and coverage | High/high conflict, missing opposition, dependence |
| [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md) | Method SOS, immutable versions and lineage | Unauthorized activation, inherited qualification |
| [SPEC-007](../specs/SPEC-007-Execution-and-Independent-Validation.md) | Frozen protocol, ledger and G0–G6 report | Premature fill, hidden costs, reused holdout |
| [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md) | Calling envelope, residuals, bounded delta and rollback | Mutated dependencies, duplicate calls, budget exhaustion |

Use the exact normative fields and enumerations from the specifications. An adapter may translate storage formats but must not silently change meaning. Schema checks alone are insufficient: temporal, lineage and authority invariants require behavioral tests.

## 6. Calling and storage architecture

Implement the common BUCallRequest and BUCallResult envelopes in SPEC-008. Requests resolve immutable inputs, dependency manifests, evidence access, as-of time, control snapshots, budgets and idempotency keys. Results retain output and residual references, coverage, resource usage and trace references. OK means completion, not qualification; PARTIAL, UNKNOWN and BUDGET_EXHAUSTED must retain their limitations.

Suggested local persistence design:

| Artifact family | Persistence responsibility |
|---|---|
| Native observations | Immutable source revision, observed time, available time, provenance and quality |
| Derived structural objects | Exact parent references, perspective, transformation and protected distinctions |
| Candidate methods | UTN, version, frozen dependencies, source, trigger/zone/impact, execution policy |
| Evidence | Direction, occurrence and dependency group, availability, scope and coverage |
| Evaluation | Frozen protocol, partition references, ledger, gate results, permitted diagnostics |
| Evolution | Residuals, competing hypotheses, delta, parent/child references, rollback and disposition |
| Run trace | Code/configuration versions, random seeds, calls, resource use and stop reason |

Use transactional writes for registry admission and append-only lifecycle events. Derived indexes and caches are rebuildable; native evidence and historical decisions are not disposable. Canonical serialization and content digests are recommended for immutable manifests. Reject idempotency-key reuse with different inputs. Record nondeterministic model outputs for replay rather than assuming regeneration will be identical.

### Six cross-cutting control planes

| Plane | Enforcement |
|---|---|
| Temporal evidence | Recursive availability and fit-cutoff checks |
| Perspective and granularity | Versioned normalization, metric, granularity and protected features |
| Evidence and confidence | Separate support/opposition, conflict, unknown and dependence |
| Execution and risk | Simulation-only authorization, exposure, exits and costs |
| Lifecycle and provenance | Scoped qualification, immutable lineage and authorized transitions |
| Resource and human governance | Bounded calls, probes, branches, compute and explicit stops |

## 7. Five-stage implementation plan

### MVP-0 — Minimal Native Loop

Use a single price series, fixed segmentation, fixed normalization and a predeclared trigger/zone/impact/exit. Implement native calling, deterministic simulation, freeze and archive. Reproduce [EX-001](../examples/EX-001-From-Price-Series-to-Event-Sentences.md) and [EX-006](../examples/EX-006-Independent-Execution-and-Validation-Lab.md). Reject future evidence and premature fills. Reconcile the ledger including costs. Report all gates even when evidence is insufficient. Deliver a reproducible run manifest and failure log.

### MVP-1 — Structural Pattern Intelligence

Add native CCCs, differential trees, protected XY alignment and distinct positive triggering, negative triggering, triggering-zone and impact structures. Preserve neutral and unresolved observations. Compare human-seeded and native discovery under equal qualification rules. Use [EX-002](../examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md), [EX-003](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md), [EX-004](../examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md) and [EX-005](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md). Deliver a native exhaustive oracle, evidence dossier and sensitivity report. Encoding is not required yet.

### MVP-2 — Growing Method Intelligence (minimum graduation milestone)

Add proposal, Method SOS registry, independent frozen evaluation, residual localization, bounded CDE and candidate branching. A failed parent and independently evaluated child must be demonstrated. Archive both failures when neither qualifies. Stop when fresh evidence or budget is exhausted. Reproduce EX-008 before introducing optional LLM proposals. Deliver a runnable closed loop, lineage graph, evaluation reports and replayable evolution history.

### MVP-3 — Encoding-Assisted Intelligence

Introduce versioned encoding, exact vector calling first, native verification, coverage audits and fallback. Compare with the native exhaustive oracle under identical query/reference sets. Report accepted-set recall, pre/post-fallback cost, index build/update cost and memory. Do not equate encoded proximity with native acceptance. An encoding residual alone does not justify splitting a native CCC. Revert to native calling when index integrity fails.

### MVP-4 — Contextual and Competitive Evolution

Introduce one companion stream at a time, preserving the price-only baseline. Add subject evidence only after timing, missingness and alignment tests pass. Use [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md) and EXT-002–004. Test competing structural, context and subject-intervention explanations, delayed evidence, reversible plugin removal and fresh branch evaluation. Behavior First, Identity Later: observed patterns cannot establish actor identity, intent or illegality. Subject evidence initially informs confidence and falsification, not direct execution authorization.

## 8. Independent validation and admission

| Gate | Responsibility |
|---|---|
| G0 | Conformance |
| G1 | Temporal Integrity |
| G2 | Execution Integrity |
| G3 | Evidence Adequacy |
| G4 | Comparative Utility |
| G5 | Robustness |
| G6 | Falsification |

All gates are conjunctive under SPEC-007. Any FAIL yields FAIL; otherwise insufficient evidence yields INCONCLUSIVE; all PASS permits scoped admission checks by BU-08. No scalar score compensates for a failed gate. Freeze the candidate, dependencies, baseline, thresholds, cost model and partition policy before evaluation. The evaluator cannot tune the candidate. Protect chronological splits, purge overlapping outcome windows and apply embargo where required. Retire exposed partitions from independent use for descendants that inherit the information. Never use the final holdout iteratively.

Maintain two distinct scorecards: trading utility (net returns, drawdown, costs, stability and risk) and method intelligence (discovery cost, falsification quality, localization, branching, reuse and resource consumption). Engineering acceptance is not method qualification. A negative utility result is not grounds for deleting the run.

## 9. Bounded learning-loop orchestration

Illustrative pseudocode only; operation signatures are governed by SPEC-008.

```text
while budget permits and admissible development evidence exists:
    propose candidate using BU-05 and eligible development evidence
    assess supporting/opposing evidence and coverage using BU-06
    register candidate and freeze dependencies/protocol using BU-08
    if no independent evaluation partition remains:
        archive deferred candidate and stop
    evaluate frozen candidate using BU-07
    archive all gate results using BU-08
    if all gates PASS:
        perform scoped admission checks using BU-08
    investigate residuals and competing explanations using BU-06/09
    if no admissible bounded delta exists:
        archive stop reason and stop
    propose delta using BU-09
    reject duplicate candidate digest or incompatible dependencies
    register child as candidate using BU-08
    retire exposed evaluation evidence from independent reuse
    continue with fresh eligible evidence
```

Lifecycle states are candidate, under_validation, qualified_active, suspended and retired. Branching is a lineage event, not a state. A child never inherits qualification. Rollback restores a definition reference, not historical market conditions or automatic activation. Retain parent and child evidence even when the child fails.

## 10. Integration and conformance matrix

The following T01–T15 identifiers are inherited from the MVP roadmap. Implement the scoped specification tests as well; this matrix is not a substitute for them.

| Test | Stage | Acceptance challenge |
|---|---|---|
| T01 | 0 | Reproduce event/sentence references and overlap |
| T02 | 0 | Reject future availability and premature fill |
| T03 | 0 | Reconcile ledger and cost stress |
| T04 | 1 | Reject protected-feature violation despite low distance |
| T05 | 1 | Handle nontransitive similarity and explicit coverage |
| T06 | 1 | Preserve conflict, neutral and unavailable opposition |
| T07 | 2 | Freeze complete dependency graph; reject mutation |
| T08 | 2 | Failed parent and independently evaluated child |
| T09 | 2 | Stop at exhausted fresh partition or budget |
| T10 | 3 | Native oracle versus encoded recall and cost |
| T11 | 3 | Stale index, fallback and unknown coverage |
| T12 | 4 | Delayed companion, missingness and reversible removal |
| T13 | 4 | Same pattern, different mechanism; explicit ambiguity |
| T14 | 4 | Subject-aware branch and fresh challenge |
| T15 | All | No gate override; reproducible audit and failure archive |

Regression anchors: EX-001 uses eight price observations; EX-005 yields approximately 0.900 support and 0.877 opposition, a conflict rather than authorization; EX-006 rejects a fill earlier than the permitted time; EX-008 archives failed parent and child and stops at exhausted fresh partitions. These are synthetic fixture expectations, not measured market performance.

Test order: contract unit tests → negative and property tests → deterministic replay → cross-BU integration → independent stage review. Run relevant earlier-stage regression tests at each stage. Report incomplete tests explicitly. No integrated runtime conformance has yet been demonstrated by this README.

## 11. Plugins and LLM governance

Companion plugins must return timestamped provenance, coverage, missingness and alignment residuals under SPEC-008. Do not forward-fill information across unavailable releases. Record the incremental cost and hypothesis motivating acquisition. Retain the price-only baseline and test removal.

Subject plugins produce behavioral candidates and competing explanations, not allegations. Keep simulator ground truth inaccessible to inference. Distinguish structural, context and subject-intervention residuals; more than one explanation may remain plausible.

LLM assistance may propose event vocabulary, human-method seeds, candidate structures, counterexamples, normalization actions and explanations. Store model identifier, prompts, outputs, settings, input references and cost. Treat generated content as untrusted candidate material; deterministic contract checks and independent evaluation govern its use. Do not give the model access to protected evaluation partitions or registry admission authority. Compare against deterministic and generic LLM baselines under registered budgets when testing H09.

## 12. Reproducible run and graduation deliverables

Each run should produce a manifest with code revision, environment, dataset and partition digests, time zone/availability policy, perspective versions, candidate and protocol references, random seeds, control snapshot, resource budget, outputs, residuals and stop reason. Record the actual invocation and dependency lockfile once a runtime exists. No executable CLI is promised by this release.

Minimum graduation package:

- Runnable MVP-2 implementation and pinned environment.
- Contract and integration test reports with negative cases.
- Native evidence, event sentences, CCC/DT and comparison records.
- Frozen parent/child methods, independent evaluation reports and ledger.
- Residual localization, bounded delta, lineage and failure archive.
- Separate engineering acceptance and method-qualification reports.
- Resource and baseline comparison report, known limitations and next Relay.

For external datasets document license, acquisition time, revision, corporate actions, survivorship limitations and availability assumptions. Begin with synthetic fixtures; use historical data only under an explicit protocol. Live trading, leverage, market-impact modeling and real actor identification are outside the initial implementation scope.

## 13. Research integration and open boundaries

Use [CLAIMS-AND-EVIDENCE](../research/CLAIMS-AND-EVIDENCE.md), [TESTABLE-HYPOTHESES](../research/TESTABLE-HYPOTHESES.md), [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md), [FALSIFICATION-PROTOCOL](../research/FALSIFICATION-PROTOCOL.md) and [OPEN-RESIDUALS-AND-RELAY](../research/OPEN-RESIDUALS-AND-RELAY.md) to register experiments and preserve negative results. The initial release contains E0 design and E1 synthetic evidence; E2 integrated conformance, E3 independent domain validation and E4 prospective independent replication remain open.

NISSA may return validated normalization actions; ACMI may return subject-behavior and competitive-evolution contracts; AI Geometrics may challenge the portability of the shared method-learning kernel. Transfer requires target-domain validation. See [FUTURE-DIRECTIONS](../FUTURE-DIRECTIONS.md) and [RELAY-INVITATION](../RELAY-INVITATION.md).

The first engineering objective is a trustworthy native loop, not a sophisticated trading engine. Complexity is admitted only when it addresses an explicit residual and can be challenged against a simpler baseline.

**Implement the contract before optimizing the algorithm; validate the method before activating it; preserve the failure before evolving the next method.**
