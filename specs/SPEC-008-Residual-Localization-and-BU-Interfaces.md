# SPEC-008 — Residual Localization and BU Interfaces

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification integrates the nine Brain Units (BUs) through versioned calling contracts and establishes the residual-driven learning loop of MI-SESI-010–012. It operationalizes DGML-IFL through competing explanations, Two-Ways CCC, Differential Trees (DT), Constrained Delta Evolution (CDE), and independent qualification. It supplements rather than replaces SPEC-001–007.

MUST, MUST NOT, SHOULD and MAY express requirements of this proposed specification. YAML blocks are logical schemas, not executable schemas. All fields are required unless nullable; references identify exact immutable records or versions. The MVP is simulation-only. No architecture, residual diagnosis or candidate branch constitutes evidence of profitability.

## 2. Residual identity and taxonomy

A residual is an observed discrepancy relative to a declared expectation, tolerance, contract or structural relation. A losing trade alone is not necessarily a residual: losses may be consistent with the expected distribution. A successful trade may nevertheless expose a contract violation.

| Family | Candidate localization targets |
|---|---|
| STRUCTURAL | Event definitions, segmentation, normalization, metric, CCC, DT, encoding, trigger or impact model |
| CONTEXT | Companion lines, external events, regimes, missing interactions |
| SUBJECT_INTERVENTION | Participant behavior, crowding, strategic adaptation, competing methods |
| EXECUTION | Cross-cutting: fill, latency, cost, liquidity, capacity, accounting |
| VALIDATION | Cross-cutting: leakage, dependency, sampling, protocol or conformance defect |
| OTHERS | Unclassified, mixed or presently unidentifiable mechanisms |

These are nonexclusive explanatory families, not proven causes. The observation, its diagnostic category and its candidate explanation MUST remain distinguishable. An unexplained discrepancy MUST NOT default to SUBJECT_INTERVENTION.

## 3. Residual record contract

```yaml
ResidualRecord:
  residual_utn: type-reference
  residual_id: stable-id
  version: immutable-version
  schema_version: version-reference
  method_ref: exact-method-version-or-null
  origin_bu: BU-01..BU-09
  affected_refs: [exact-dependency-reference]
  perspective_refs: [versioned-perspective]
  expectation_ref: immutable-reference
  observation_refs: [immutable-reference]
  discrepancy_ref: typed-comparison-record
  evidence_snapshot_ref: immutable-reference
  occurred_at: timestamp-or-null
  available_at: timestamp
  recorded_at: timestamp
  candidate_families: [family]
  severity: INFO | MATERIAL | BLOCKING
  uncertainty_ref: immutable-reference
  blocking_scope_ref: versioned-scope-or-null
  related_residual_refs: [immutable-reference]
  provenance_refs: [immutable-reference]
```

A typed comparison records expected and observed quantities or structural statements, units, tolerance, comparison policy, and whether the expectation was frozen before observation. Numerical differences MUST preserve units and sign. A missing measurement is UNKNOWN, not zero. A retrospective expectation MUST be marked as such. Residuals can exist before a Method SOS is constructed; in that case `method_ref` is null and affected structural references remain mandatory.

Severity is governed by a versioned policy and is independent of explanatory confidence. BLOCKING prevents affected use until an authorized disposition; a protocol defect quarantines the affected evaluation, whereas a risk breach invokes the applicable suspension or exit policy. Neither action requires identification of the cause.

## 4. Localization and competing explanations

```yaml
LocalizationHypothesis:
  hypothesis_id: stable-id
  version: immutable-version
  residual_refs: [immutable-reference]
  family: family
  target_refs: [exact-node-link-path-or-contract-reference]
  proposed_mechanism: structured-statement
  predicted_observations_ref: immutable-reference
  falsifier_ref: immutable-reference
  supporting_evidence_refs: [immutable-reference]
  opposing_evidence_refs: [immutable-reference]
  neutral_evidence_refs: [immutable-reference]
  unknown_evidence_refs: [immutable-reference]
  confidence_record_ref: SPEC-005-record-or-null
  coverage_ref: immutable-reference
  identifiability_limits: [statement]
  next_probe_ref: versioned-probe-or-null
```

Localization proceeds from affected method or contract to component, node, link and calling path. The initial diagnostic DT uses the families in Section 2, with cross-links for mixed explanations and an OTHERS branch. It MUST NOT force a unique leaf. Multiple hypotheses may remain viable. A localization report records attempted paths, rejected explanations, unresolved alternatives, cost and evidence coverage.

BU-06 applies SPEC-005 to each explanatory proposition. Evidence against a method is not automatically evidence for a particular explanation. Confidence in an explanation is distinct from confidence in a trigger. Prefer small testable probes, but do not equate simplicity with truth. Correlated observations and overlapping sentences retain their dependency groups.

## 5. Residual lifecycle and disposition

Residual status is an append-only event projection, independent of the method lifecycle in SPEC-006.

| State | Meaning | Permitted next states |
|---|---|---|
| OPEN | Registered, not yet investigated | UNDER_INVESTIGATION, UNRESOLVED |
| UNDER_INVESTIGATION | Competing explanations being evaluated | LOCALIZED, UNRESOLVED |
| LOCALIZED | Actionable localization supported within a declared scope | ADDRESSED, UNDER_INVESTIGATION, UNRESOLVED |
| ADDRESSED | Remedy or disposition verified against declared criteria | UNDER_INVESTIGATION |
| UNRESOLVED | Evidence or budget insufficient, or no justified action | UNDER_INVESTIGATION |

Each transition records actor, time, reason, prior event, evidence and policy version. LOCALIZED does not imply causal certainty. ADDRESSED does not imply trading qualification: a verified accounting repair may address an execution defect while the method remains suspended. A new contradictory observation can reopen a residual. No record is deleted on closure. Duplicate observations MAY be linked to a common residual, but distinct evidence and dependency groups MUST be preserved.

## 6. Constrained Delta Evolution contract

```yaml
DeltaProposal:
  delta_id: stable-id
  version: immutable-version
  parent_refs: [exact-version-reference]
  residual_refs: [immutable-reference]
  hypothesis_refs: [immutable-reference]
  operation: REPAIR | BRANCH | MERGE | TRANSFER
  preconditions_ref: versioned-contract
  patch_ref: immutable-typed-patch
  affected_refs: [exact-reference]
  protected_invariants_ref: versioned-contract
  expected_benefit_ref: testable-hypothesis
  adverse_effects_ref: testable-hypothesis
  budget_ref: versioned-budget
  rollback_refs: [exact-version-reference]
  evaluation_plan_ref: versioned-protocol
  created_at: timestamp
```

Apply a delta to an immutable parent snapshot in an isolated candidate workspace. Check preconditions, dependency closure and protected invariants before registering the result. The candidate MUST have a new immutable version and digest; a distinct branch has its own registry identity and lineage. Merge preserves all parent references and evidence provenance. Transfer records source and target applicability differences.

The MVP SHOULD prefer one-component deltas with bounded parameter ranges. Joint deltas require explicit interaction hypotheses and attribution limits. No delta may silently relax qualification gates, temporal integrity, risk limits or evidence protection. A changed validation protocol requires separate governance and cannot retroactively rescue a failed run.

Rollback restores a prior definition reference, not market conditions, fills or automatic eligibility. BU-08 checks current scope, qualification validity and risk policy before any restored activation. Branching is a lineage event, not an eligibility state.

## 7. Common BU calling envelope

The following integration envelope wraps existing domain contracts; it does not rename their payload fields.

```yaml
BUCallRequest:
  call_id: unique-id
  parent_call_id: id-or-null
  run_id: immutable-run-id
  caller: authorized-role
  target_bu: BU-01..BU-09
  operation: versioned-operation-name
  mode: DISCOVERY | VALIDATION | SIMULATION_REPLAY
  as_of: timestamp
  input_refs: [immutable-reference]
  dependency_manifest_ref: immutable-reference
  evidence_access_ref: versioned-access-policy
  control_plane_ref: versioned-control-snapshot
  budget_ref: versioned-budget
  idempotency_key: stable-key
BUCallResult:
  call_id: matching-id
  status: OK | PARTIAL | UNKNOWN | REJECTED | ERROR | BUDGET_EXHAUSTED
  output_refs: [immutable-reference]
  residual_refs: [immutable-reference]
  coverage_ref: immutable-reference-or-null
  resource_usage_ref: immutable-reference
  trace_ref: immutable-reference
  completed_at: timestamp
```

OK means the requested operation completed, not that a method qualified. PARTIAL and UNKNOWN MUST preserve coverage limitations and cannot be interpreted as negative evidence. REJECTED denotes a contract or authorization rejection; ERROR denotes execution failure. A budget stop returns retained partial evidence without silently converting missing results into a successful search.

Repeated calls with the same idempotency key and identical inputs MUST NOT duplicate registry mutations or evidence counts. A key reused with different inputs MUST be rejected. Each call resolves its exact dependency versions before execution. Nondeterministic LLM calls retain model identifier, prompt and response references, settings and observed output; replay may use recorded outputs rather than claim deterministic regeneration.

## 8. Nine-BU interface responsibility matrix

| BU | Logical operations (adapter names) | Required outputs / authority | Governing SPEC |
|---|---|---|---|
| BU-01 Event Representation | build_events | Versioned events, native evidence, quality residuals | 001 |
| BU-02 Sentence Discovery | segment, render | Sentences, trajectory candidates, coverage | 001 |
| BU-03 Structural Organization | normalize, compare, organize | Native CCC/DT, metric and alignment records | 002, 003 |
| BU-04 Encoding and Localization | call, verify, audit_coverage | Candidate calls, native verification, encoding residuals | 003 |
| BU-05 Method Discovery and Proposal | propose | Candidate trigger–impact structure and Method SOS | 004, 005, 006 |
| BU-06 Two-Ways Evidence and Falsification | assess, localize | Supporting/opposing evidence, conflict, unknown, hypotheses | 005 |
| BU-07 Execution and Independent Validation | evaluate_frozen | Simulation report and scoped gate decision | 007 |
| BU-08 Method Intelligence Library | register, freeze, admit, suspend, archive | Immutable versions, lineage, authorized lifecycle events | 006 |
| BU-09 Method Evolution | investigate, propose_delta | Residual dispositions and bounded candidate changes | 008 |

Operation names above are proposed integration adapters, not replacements for prior SPEC interfaces. BU-09 orchestrates investigation but cannot issue qualification. BU-07 cannot tune a frozen candidate. BU-08 cannot override failed gates. BU-04 may be bypassed by direct native calling in early MVP stages, with the bypass recorded. LLM assistance is cross-cutting, not a tenth BU or an authority to execute.

## 9. Cross-cutting control planes

| Plane | Enforced invariant |
|---|---|
| Temporal evidence | All transitive feature dependencies available at decision time; outcome evidence restricted to eligible use |
| Perspective and granularity | Exact representation, normalization, metric and protected-feature versions |
| Evidence and confidence | Separate support, opposition, conflict, unknown and coverage; no duplicated evidence |
| Execution and risk | Simulation only; applicable exposure, abstention, exit and cost contracts |
| Lifecycle and provenance | Immutable definitions, scoped qualification, append-only lineage |
| Resource and human governance | Authorized roles, bounded calls, compute, probes and branches; explicit stop reasons |

A control snapshot identifies all six policies and their versions. Downstream BUs MUST reject incompatible snapshots rather than silently reinterpret inputs. Decision-time availability is checked recursively, including plugin transformations, model fit cutoffs and revised external releases. A validation call may observe matured outcomes for scoring, but these cannot become features for an earlier simulated decision.

## 10. Companion information plugin contract

```yaml
CompanionPlugin:
  plugin_id: stable-id
  version: immutable-version
  source_ref: versioned-source
  observation_schema_ref: versioned-schema
  availability_policy_ref: versioned-policy
  alignment_policy_ref: versioned-policy
  missing_data_policy_ref: versioned-policy
  fit_manifest_ref: immutable-reference-or-null
  permitted_use: [DISCOVERY, FALSIFICATION, VALIDATION_FEATURE]
  cost_model_ref: versioned-policy
  hypothesis_ref: immutable-reference
```

The initial price-only baseline remains callable. BU-09 proposes companion streams to investigate a named residual; BU-03 aligns them under SPEC-002 and BU-06 evaluates their incremental evidence. A plugin returns timestamped values, provenance, coverage, missingness and alignment residuals. It MUST NOT forward-fill across an unavailable release or use later revised values as if known earlier.

Compare price-only and augmented candidates under matched evaluation protocols and budgets. Retain, restrict, reject or leave unresolved the plugin contribution. A decision-relevant plugin addition creates a new Method SOS version and requires fresh qualification. Later proactive discovery from companion streams is permitted under a separately declared research policy.

![Residual-driven information integration](../figures/Fig-009-Residual-Driven-Information-Integration.png)

*Figure 009 (planned): Residual-driven progressive information integration.*

## 11. Subject intelligence plugin contract

```yaml
SubjectEvidenceReport:
  report_id: immutable-id
  plugin_ref: exact-version-reference
  observation_refs: [immutable-reference]
  as_of: timestamp
  behavior_hypothesis_refs: [immutable-reference]
  alternative_explanation_refs: [immutable-reference]
  supporting_refs: [immutable-reference]
  opposing_refs: [immutable-reference]
  coverage_ref: immutable-reference
  identifiability_limits: [statement]
  recommended_action: OBSERVE | ABSTAIN | REVIEW_RISK | REQUEST_REVALIDATION
```

The plugin shares source, timing, alignment and missingness obligations with companion plugins. Its first purpose is confidence control and falsification, not direct trade authorization. BU-06 and BU-09 may call it to investigate behavioral classes, possible methods and competitive change. Phenomenon similarity does not establish generative mechanism similarity. Legal strategic behavior, ordinary liquidity needs, environmental changes and noise remain competing explanations.

Concrete identity attribution requires independent lawful evidence sufficient for that claim; price or volume similarity alone is insufficient. The MVP report contains behavior hypotheses, not named-actor accusations. A plugin recommendation is advisory; authorized risk and lifecycle policies determine action. A predictive branch derived from subject evidence requires independent validation.

![Subject intervention and branching](../figures/Fig-010-Subject-Intervention-and-Method-Branching.png)

*Figure 010 (planned): Intervention discovery, localization, falsification and candidate branching.*

## 12. Integrated orchestration and reference algorithm

```text
EVOLVE(method_ref, residual_batch, control, budget):
    register residuals and exact evidence references
    verify access, temporal integrity and dependency versions
    if protocol invalid:
        quarantine affected evaluation; record blocking residual; stop
    apply authorized immediate risk controls if required
    while budget permits and a justified investigation exists:
        generate competing hypotheses (BU-09)
        call native evidence and relevant plugins (BU-01..04, BU-06)
        assess support, opposition, conflict and coverage (BU-06)
        if insufficient evidence:
            archive UNRESOLVED; observe or abstain; continue within budget
        record scoped localization and bounded DeltaProposal (BU-09)
        if no admissible delta: archive disposition; continue
        apply delta in isolated candidate workspace
        check conformance and register candidate lineage (BU-08)
        prepare candidate evidence and freeze exact dependencies (BU-05,06,08)
        if no independent eligible evaluation data: defer; stop
        evaluate frozen candidate (BU-07)
        archive PASS / FAIL / INCONCLUSIVE and all gate results (BU-08)
        if PASS: perform scoped admission checks (BU-08)
        else: retain candidate failure and residuals; no admission
    return trace, residual states, candidate refs, decisions, stop reason
```

The default discovery calling path is BU-01 → 02 → 03 → 04 (optional) → 05 → 06 → 08 (freeze) → 07 → 08 (archive/admit) → 09. Feedback may target any affected BU. This is a logical graph, not a mandatory synchronous pipeline. A dependency change invalidates affected derived artifacts for future use until rebuilt or shown compatible; historical records remain intact. Use a visited candidate-digest set and bounded call depth to avoid cyclic re-proposals.

![Nine-BU growing method intelligence loop](../figures/Fig-011-Nine-BU-Growing-Method-Intelligence-Loop.png)

*Figure 011 (planned): Integrated calling and feedback loop.*

## 13. Validation isolation, stopping and audit

The protected validation partition is not a free feedback source. BU-07 returns a scoped decision and permitted diagnostics under SPEC-007. If protected evidence informs a subsequent candidate, retire the exposed partition from independent use for that candidate and its descendants that inherit the information. The final holdout MUST NOT be used iteratively. If fresh evidence is unavailable, defer qualification rather than recycle a test.

Stop on exhausted compute or call budget, unavailable independent data, repeated equivalent candidates, unresolved blocking violations, no justified delta, or authorized human stop. Record all attempted hypotheses and candidates, including failures and abstentions. A budget policy specifies maximum calls, candidate count, depth, elapsed time and resource cost; enforcement is cumulative across nested calls. A stopped run may resume only with a new authorized budget or evidence snapshot and explicit lineage.

Registry mutations require atomic commit of version, lineage and decision references; partial failures must not expose a qualified state. Audit records include input/output digests, policy versions, caller identity, data access, timing, resource use and stop reason. Historical auditability does not guarantee current validity.

## 14. Conformance requirements

| ID | Requirement | Expected verification |
|---|---|---|
| C001 | Residual identity, version and provenance preserved | Schema and replay check |
| C002 | Expected/observed comparison includes units and tolerance | Typed comparison test |
| C003 | Missing data not converted to zero or opposition | Missingness fixture |
| C004 | Multiple explanations and OTHERS supported | Mixed-family fixture |
| C005 | Explanation confidence distinct from method confidence | Reference/type check |
| C006 | Support and opposition retain dependency groups | Duplicate/overlap test |
| C007 | Blocking defect prevents affected use | Quarantine test |
| C008 | Residual lifecycle append-only and reopenable | Transition replay |
| C009 | Delta preconditions and protected invariants enforced | Invalid patch rejection |
| C010 | Parent definition immutable; child qualification not inherited | Digest and lineage test |
| C011 | Rollback does not automatically restore eligibility | Suspension fixture |
| C012 | BU calls resolve exact versions and authorized roles | Invalid reference/role test |
| C013 | Idempotent mutation and evidence counting | Retry fixture |
| C014 | Partial search and budget stops preserve unknowns | Exhaustion fixture |
| C015 | Recursive availability and fit cutoffs enforced | Future-data fixture |
| C016 | Companion plugin contribution compared with baseline | Matched experiment manifest |
| C017 | Subject hypotheses do not imply identity or execution authority | Advisory report test |
| C018 | Protected evaluation exposure prevents reuse as independent evidence | Contamination fixture |
| C019 | BU-07 gate authority and BU-08 admission remain separate | Unauthorized admission rejection |
| C020 | Bounded orchestration, atomic registry updates and complete trace | Cycle and interrupted-commit tests |

All applicable requirements MUST pass before runtime use of the corresponding feature. Unsupported features remain explicitly disabled. These are proposed test obligations, not completed tests.

## 15. Bottom-up conformance fixtures

### A — Competing explanations and companion integration

Reuse the synthetic five-bar breakout example in MI-SESI-010. Round-trip cost is 0.20 percentage points.

| Case | Volatility flag at trigger | Gross return (%) | Net return (%) |
|---|---|---:|---:|
| A | Low | 1.20 | 1.00 |
| B | Low | 0.80 | 0.60 |
| C | High | -0.70 | -0.90 |
| D | High | -0.50 | -0.70 |
| E | High | 0.90 | 0.70 |
| F | Low | -0.40 | -0.60 |

Overall mean = 0.10/6 = 0.0167%; low mean = 1.00/3 = 0.3333%; high mean = -0.90/3 = -0.30%. These are discovery statistics only. Case E opposes a universal high-volatility failure hypothesis; F opposes a guaranteed low-volatility success hypothesis. The low-volatility branch is a new candidate, not qualified. On the same six opportunities, its hypothetical net sum is 1.00 percentage point with three abstentions, not six independent profitable trades. Opportunity-level mean with zero return on abstentions is 1.00/6 = 0.1667%, ignoring capital interactions. Fresh evaluation is mandatory.

### B — Temporal and subject evidence

At simulated decision time 10:00, a companion release occurring at 09:55 is available at 10:02. Expected: reject it as a 10:00 feature. A price anomaly is observed at 10:00 with no independent subject evidence. Expected: preserve competing structural/context/subject/OTHERS hypotheses; no named identity or automatic branch qualification. A later report may inform discovery, not retroactively change the earlier decision.

### C — Delta, qualification and rollback

Parent P@1 is qualified for scope S. A proposed normalization change creates P@2 or a distinct child B@1 with parent P@1. Expected: new digest, candidate state, unchanged historical P@1, no inherited qualification. BU-07 returns G5 INCONCLUSIVE with all other gates PASS. Expected: no admission. If P@1 is suspended for a risk breach, rollback to its definition does not reactivate it. A validation partition exposed during repair cannot be reused as fresh independent evidence for the repaired candidate.

### D — Calling budget and idempotency

A run permits three diagnostic calls. The first returns two candidate hypotheses; the second verifies one; the third is a partial search with incomplete coverage. Expected: budget exhausted, second hypothesis remains unresolved, missing opposition is not zero, no fabricated complete result. Retrying a committed registry request with identical key and inputs creates no duplicate candidate; changing inputs under that key is rejected. An interrupted registry commit exposes no active qualification.

## 16. MVP sequence and explicit residuals

| Stage | Required integration |
|---|---|
| MVP-0 | Native price-only path, basic residual log, fixed policies, simulation and temporal checks |
| MVP-1 | CCC/DT, Two-Ways evidence, structural localization and coverage |
| MVP-2 | Versioned registry, bounded CDE, independent revalidation and lineage |
| MVP-3 | Encoding-assisted calling, native verification and encoding residual feedback |
| MVP-4 | Companion and subject plugins, competitive decay hypotheses and controlled transfer |

The initial implementation may use a single process and local immutable records; distributed BUs are not required. Logical separation of validation authority and data access is required from the first evaluation. Remaining research includes causal identifiability, calibration of explanation confidence, adaptive probe selection, multi-residual interaction, dynamic budget allocation, robust sequential monitoring and multi-agent competitive simulation. Method learning itself may become a Method SOS in a later stage, subject to the same evidence and governance boundaries.

## 17. Related documents and relay

- [MI-SESI-010 — Residual-Driven Method Evolution](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [MI-SESI-011 — Subject Intervention and Competitive Intelligence](../papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md)
- [MI-SESI-012 — Integrated Architecture and Graduation Project](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](SPEC-005-Two-Ways-Evidence-and-Confidence.md), [SPEC-006 — Trading Method SOS and Lifecycle](SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [SPEC-007 — Execution and Independent Validation](SPEC-007-Execution-and-Independent-Validation.md)
- [EX-007 — Subject Intervention and Method Branching](../examples/EX-007-Subject-Intervention-and-Method-Branching.md), [EX-008 — End-to-End Growing Method Intelligence Lab](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md)
- [EXT-002 — Residual-Driven Companion Information Integration](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md), [EXT-003 — Adversarial Market and Inverse Subject Intelligence](../extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md), [EXT-004 — Competitive Method Decay and Reflexivity](../extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md)
- [Implementation entry](../implementation/README.md), [Falsification protocol](../research/FALSIFICATION-PROTOCOL.md)

Links to later assets and figures are planned repository references. The shared residual and BU calling contracts are candidates for relay to NISSA, ACMI and AI Geometrics; domain-specific observation, execution and validation contracts remain separate.

**A residual becomes reusable intelligence only through traceable localization, competing evidence, constrained change and independent verification. A growing system must preserve what it has learned without granting itself the authority to declare every change successful.**
