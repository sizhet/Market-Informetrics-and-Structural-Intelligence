# SPEC-006 — Trading Method SOS and Lifecycle

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines the persistent Method SOS object and the BU-08 Method Intelligence Library. It connects discovery (BU-05), two-ways evidence (BU-06), independent qualification (BU-07) and constrained evolution (BU-09). A method is a versioned structural intelligence object, not merely a pattern name, confidence score, executable script or embedding.

MUST, MUST NOT, SHOULD and MAY express requirements of this proposed contract. YAML blocks are logical schemas, not executable schemas. Fields are required unless explicitly nullable; empty collections mean no recorded members, not proof of absence. All references MUST resolve to immutable instances or exact definition versions. SPEC-001–005 define upstream contracts; SPEC-007 owns qualification tests and execution semantics; SPEC-008 owns residual and BU interface integration.

## 2. Identity and source diversity

A Method SOS has a Universal Type and Name (UTN), a stable registry identity and an immutable version. A registry key is `(method_id, version)`. UTN naming follows the shared SI vocabulary; this specification does not impose a new universal UTN syntax. Human-readable names and aliases are not unique keys. A branch receives a distinct method identity; a repair may retain the identity with a new version. Neither inherits qualification automatically.

| Source | Required provenance |
|---|---|
| Human inherited | Original source, edition or retrieval reference, interpretation and translation assumptions |
| LLM proposed | Model identifier where available, prompt/context references, output and uncertainty |
| Native SI | Discovery policy, data snapshot, search path and budget |
| Hybrid | Component sources, imitation/transfer actions and local deltas |

Method Source Diversity, Method Qualification Equality: origin may guide exploration priority but MUST NOT bypass any mandatory gate. An unknown historical source is recorded explicitly, not fabricated. Source confidence and trading qualification are separate.

## 3. Method SOS definition contract

```yaml
TradingMethodSOS:
  method_utn: type-reference
  method_id: stable-registry-id
  version: immutable-version
  schema_version: version-reference
  definition_digest: canonical-content-digest
  created_at: timestamp
  available_at: timestamp
  source_kind: HUMAN | LLM | NATIVE_SI | HYBRID
  provenance_refs: [immutable-reference]
  hypothesis_ref: versioned-hypothesis
  applicability_ref: versioned-scope
  representation_policy_ref: versioned-policy
  normalization_policy_ref: versioned-policy
  metric_perspective_refs: [versioned-perspective]
  encoding_policy_ref: versioned-policy-or-null
  native_verification_policy_ref: versioned-policy
  trigger_impact_structure_ref: versioned-structure
  confidence_policy_ref: versioned-policy
  outcome_contract_ref: versioned-contract
  decision_policy_ref: versioned-policy
  execution_contract_ref: versioned-contract
  risk_policy_ref: versioned-policy
  discovery_manifest_ref: immutable-reference
  initial_evidence_snapshot_ref: immutable-reference
  initial_residual_refs: [immutable-reference]
  lineage_edge_refs: [immutable-reference]
```

The trigger–impact reference resolves the SPEC-004 TriggerImpactStructure, including pattern, zone, impact definition, positive and negative triggering CCCs, zone CCCs and impact channels. It MUST NOT be replaced by a vector or an LLM description. A null encoding policy explicitly selects native-only calling. The initial evidence snapshot records discovery evidence, not independent qualification.

A draft lacking required components may be archived as a proposal but MUST NOT enter independent validation until the frozen contract conforms. Decision-relevant definitions are immutable after registration. The digest covers the canonical definition and exact dependency references; the implementation MUST declare its serialization and digest algorithm. Mutable registry status is deliberately excluded from this digest.

## 4. Applicability and decision contract

```yaml
MethodApplicability:
  scope_id: stable-id
  version: immutable-version
  instrument_universe_ref: versioned-reference
  venue_and_session_ref: versioned-reference
  granularity_refs: [versioned-reference]
  clock_perspective_ref: versioned-reference
  regime_predicate_ref: versioned-rule-or-null
  companion_requirements: [versioned-plugin-reference]
  subject_evidence_policy_ref: versioned-policy-or-null
  exclusions_ref: versioned-rule
  missing_data_policy_ref: versioned-policy
  permitted_execution_mode: SIMULATION
```

The MVP is simulation-only. Applicability is evaluated from information available at decision time; retrospective regime labels cannot serve as online features. Scope predicates return applicable, not applicable or unknown. Unknown MUST NOT be treated as applicable. A method can have multiple independently evaluated scopes, but each qualification MUST identify its exact scope. Scope expansion requires new evaluation; a narrower scope selected after seeing protected results is a new candidate, not a retrospective rescue.

Decision policies preserve the SPEC-005 distinction between supporting evidence, opposition, conflict and unknown. Recognition, triggering, execution and qualification remain separate. The decision policy defines abstention, invalidation, expiration and risk handoff. Entry, exit, sizing, fill assumptions, costs and exposure limits resolve through the execution and risk contracts.

## 5. Evidence and method intelligence record

The immutable definition is joined to an append-only registry projection. This separation allows intelligence to grow without silently changing the evaluated method.

```yaml
MethodIntelligenceRecord:
  method_ref: exact-method-version
  evidence_snapshot_refs: [immutable-reference]
  confidence_record_refs: [immutable-reference]
  validation_report_refs: [immutable-reference]
  qualification_refs: [immutable-reference]
  subject_intervention_evidence_refs: [immutable-reference]
  residual_refs: [immutable-reference]
  monitoring_record_refs: [immutable-reference]
  lineage_edge_refs: [immutable-reference]
  lifecycle_event_refs: [immutable-reference]
  reusable_component_refs: [versioned-reference]
  projection_as_of: timestamp
```

Evidence MUST preserve native provenance, occurrence and availability times, outcome contract, population membership and dependence information. Supporting and opposing CCC roles remain independently callable. New evidence may update monitoring or generate a residual, but MUST NOT silently replace a frozen CCC, confidence policy or qualification report. If a new population changes online decisions, it creates a candidate version. Subject intervention evidence records hypotheses and uncertainty, not unsupported identity attribution.

## 6. Freeze and independent qualification handoff

BU-08 registers a conforming candidate and issues a freeze manifest before BU-07 accesses protected evaluation data.

```yaml
MethodFreezeManifest:
  freeze_id: immutable-id
  method_ref: exact-method-version
  definition_digest: digest
  dependency_manifest_ref: immutable-reference
  discovery_manifest_ref: immutable-reference
  validation_protocol_ref: exact-version
  data_split_manifest_ref: immutable-reference
  scope_ref: exact-version
  frozen_at: timestamp
  proposer_ref: actor-or-BU-reference
  validator_role_ref: authorized-role-reference
```

The dependency manifest MUST include segmentation, normalization, metric, encoding (if used), native verification, CCC populations, confidence, trigger, outcome, execution and risk definitions. Freeze includes learned artifacts and their training cutoff. A missing or changed dependency blocks evaluation. BU-07 MUST evaluate the frozen contract, not the latest registry alias. Proposer access to protected outcomes is controlled; independent validation is a role and data-access boundary, not necessarily a separate physical computer.

## 7. Qualification record and admission gates

```yaml
MethodQualification:
  qualification_id: immutable-id
  method_ref: exact-method-version
  freeze_ref: immutable-reference
  scope_ref: exact-version
  validation_report_ref: immutable-reference
  gate_results_ref: immutable-reference
  decision: PASS | FAIL | INCONCLUSIVE
  validator_ref: authorized-BU-07-role
  decided_at: timestamp
  available_at: timestamp
  valid_from: timestamp-or-null
  review_due_at: timestamp-or-null
  limitations_ref: immutable-reference
  permitted_execution_mode: SIMULATION
```

The seven gates inherited from MI-SESI-009 are G0 conformance, G1 temporal integrity, G2 execution integrity, G3 evidence adequacy, G4 comparative utility, G5 robustness and G6 falsification. All mandatory gates MUST pass for qualification. FAIL and INCONCLUSIVE are not admission. Exact thresholds and validation procedures belong to SPEC-007. A pass is scoped, version-bound and time-bound by the declared review policy; it is not a guarantee of future performance. Research usefulness is recorded separately from trading qualification.

BU-07 owns the qualification decision; BU-08 verifies the report and records the lifecycle transition. BU-05, BU-06, BU-09 and LLM components MUST NOT grant qualification. A validation protocol revision cannot retroactively turn a failed report into a pass.

## 8. Lifecycle state model

The operational state is maintained per exact method version and scope. Branching is an orthogonal lineage event, not an execution permission state. This resolves the conceptual Branched label in the papers without forcing a parent to stop when a child is proposed.

| State | Meaning | Eligible for simulation execution? |
|---|---|---|
| CANDIDATE | Registered, unqualified; includes failed or inconclusive evaluations | No, except controlled validation replay |
| UNDER_VALIDATION | Frozen evaluation or requalification underway | No, except controlled validation replay |
| QUALIFIED_ACTIVE | All mandatory gates passed for this exact scope | Conditional on current checks |
| SUSPENDED | Eligibility blocked pending investigation or requalification | No new method-driven exposure |
| RETIRED | Operational use ended; archive retained | No |

Validation replay is an isolated research operation, not active execution. A suspended or retired method's open simulated positions are handled by a predefined risk/exit protocol, not by silently abandoning them. Retired versions are terminal in this MVP; reusable components may seed a new candidate.

## 9. Authorized transitions and event log

| From | To | Required event and guard |
|---|---|---|
| CANDIDATE | UNDER_VALIDATION | Conforming freeze, authorized validation start |
| UNDER_VALIDATION | QUALIFIED_ACTIVE | BU-07 PASS, matching scope/version, current admission checks |
| UNDER_VALIDATION | CANDIDATE | Initial FAIL, INCONCLUSIVE or cancelled evaluation; archive reason |
| QUALIFIED_ACTIVE | SUSPENDED | Monitoring, risk, data integrity, expiry or applicability concern |
| SUSPENDED | UNDER_VALIDATION | Authorized requalification with declared fresh evidence |
| UNDER_VALIDATION | SUSPENDED | Failed, inconclusive or cancelled requalification |
| CANDIDATE / QUALIFIED_ACTIVE / SUSPENDED | RETIRED | Authorized retirement with reason and position disposition |

All other transitions are prohibited in the MVP. An ongoing evaluation must be closed or cancelled before retirement. No direct CANDIDATE-to-QUALIFIED_ACTIVE or SUSPENDED-to-QUALIFIED_ACTIVE shortcut exists.

```yaml
LifecycleEvent:
  event_id: immutable-id
  method_ref: exact-method-version
  scope_ref: exact-version
  previous_state: state-or-null
  next_state: state
  event_kind: versioned-event-type
  reason_refs: [immutable-reference]
  authority_ref: authorized-role-reference
  qualification_ref: immutable-reference-or-null
  effective_at: timestamp
  recorded_at: timestamp
  available_at: timestamp
  expected_registry_revision: integer
```

Initial registration records null → CANDIDATE. Events MUST be append-only, idempotent by event ID and checked against the current registry revision. Conflicting concurrent updates MUST fail or be reconciled before admission. The as-of projection uses only events effective and available by the requested time; late corrections are new events, never overwritten history.

## 10. Runtime eligibility and confidence control

Active status is necessary but insufficient. Before each simulated order, the runtime MUST resolve the exact version and verify qualification scope, temporal availability, review validity, current applicability, dependency integrity, confidence decision, risk constraints and execution mode. Missing, conflicting or stale authorization evidence fails closed. Confidence alone cannot activate a candidate.

Subject intervention residuals, companion information and method decay may trigger investigation, abstention or suspension. A reduction of permitted exposure is allowed only under an already frozen risk policy; a new decision rule requires a candidate version. A suspension MUST take precedence over an otherwise favorable trigger. Runtime checks MUST be repeated at submission; registry changes between decision and submission cannot be ignored.

## 11. Lineage, CDE and reversible evolution

```yaml
MethodLineageEdge:
  edge_id: immutable-id
  parent_refs: [exact-method-version]
  child_ref: exact-method-version
  action: REPAIR | BRANCH | MERGE | TRANSFER | ROLLBACK_PROPOSAL
  delta_ref: immutable-reference
  residual_refs: [immutable-reference]
  competing_explanation_refs: [immutable-reference]
  affected_dependency_refs: [versioned-reference]
  retained_counterexample_refs: [immutable-reference]
  created_at: timestamp
```

BU-09 proposes a bounded CDE delta with preconditions, affected components, cost, expected improvement, falsification criteria and rollback information. The registry MUST preserve the parent and reject cyclic lineage. A merge retains all parent provenance and conflicting evidence; it is not an automatic union of qualified scopes. A branch may coexist with an active parent. Repair, branch, merge and transfer all create unqualified candidates when decision-relevant content changes.

Rollback restores a prior specification reference, not past market conditions, fills or cash. Reusing a prior version requires current eligibility checks and, where necessary, fresh qualification. A registry rollback MUST NOT erase a failed experiment or reinstate an expired permission. Candidate budgets and stopping conditions prevent unbounded branch generation.

## 12. Method Intelligence Library and retrieval

BU-08 maintains exact-version lookup, UTN and alias lookup, scope search, lineage traversal, residual search, component retrieval and as-of lifecycle projections. A default operational query MUST exclude noneligible methods; research queries MAY retrieve failed, suspended and retired versions with explicit status. Encoding-assisted retrieval is optional and follows SPEC-003: candidate calling is not proof of applicability or qualification.

Reusable assets include event definitions, normalization actions, metric perspectives, CCCs, calling paths, negative evidence, execution lessons and evolution procedures. Each component carries provenance and its own applicability limitations. Transfer into another method or domain MUST NOT carry trading authorization. OTHERS and unresolved residuals remain searchable rather than being discarded.

## 13. BU interfaces and reference algorithm

| Interface | Owner | Result |
|---|---|---|
| `register_candidate(definition, provenance)` | BU-08 | Exact method reference or conformance rejection |
| `freeze_candidate(method_ref, protocol, split)` | BU-08 | Freeze manifest |
| `validate_frozen(freeze_ref)` | BU-07 | Immutable report and qualification decision |
| `record_decision(report_ref, expected_revision)` | BU-08 | Lifecycle event or rejection |
| `resolve_as_of(method_ref, scope_ref, t)` | BU-08 | Time-safe registry projection |
| `check_eligibility(method_ref, scope_ref, context)` | BU-08 + risk control | Eligible / blocked with reasons |
| `propose_delta(method_ref, residuals, budget)` | BU-09 | Candidate definition and lineage |
| `retrieve_components(query, as_of)` | BU-08 | Versioned assets with limitations |

BU-01–04 provide versioned representation and localization dependencies. BU-05 proposes; BU-06 provides two-ways evidence; BU-07 independently evaluates; BU-08 governs identity and admission; BU-09 evolves. All calls carry trace identity, exact versions, time boundary, evidence and explicit residuals. Errors distinguish invalid contract, unresolved reference, temporal violation, authorization failure, stale revision and insufficient evidence.

```text
register candidate as CANDIDATE
freeze definition and dependency graph
transition to UNDER_VALIDATION
report = BU07.validate_frozen(freeze)
verify report authority, exact references and mandatory gates
if report passes and admission checks pass:
    append QUALIFIED_ACTIVE event
else:
    append CANDIDATE or SUSPENDED event according to evaluation origin
    archive report and residuals
for each subsequent admissible observation:
    resolve current state and scope
    if monitoring or risk requires suspension: append SUSPENDED event
    if active and all runtime guards pass: permit simulation risk handoff
    if residual warrants investigation:
        propose bounded delta or retain unresolved residual
        register any decision-changing child as CANDIDATE
```

## 14. Conformance requirements

| ID | Mandatory requirement |
|---|---|
| C001 | Exact identity/version resolves uniquely; aliases cannot substitute for identity. |
| C002 | Frozen definitions and dependencies cannot be mutated. |
| C003 | Source provenance and uncertainty are preserved. |
| C004 | All source kinds face the same mandatory qualification gates. |
| C005 | Trigger–impact and upstream references conform to SPEC-001–005. |
| C006 | Native-only mode is explicit; encoding never replaces native verification. |
| C007 | Applicability is point-in-time and unknown blocks execution. |
| C008 | Freeze manifest pins every decision-relevant dependency. |
| C009 | Protected validation data cannot influence the frozen candidate. |
| C010 | Only authorized BU-07 decisions can support qualification. |
| C011 | Any mandatory FAIL or INCONCLUSIVE blocks admission. |
| C012 | Qualification binds exact method, scope, protocol and report. |
| C013 | Lifecycle transitions follow the declared state machine. |
| C014 | Event history is append-only, idempotent and revision-checked. |
| C015 | As-of retrieval excludes unavailable future evidence and decisions. |
| C016 | Suspension, expiry and risk blocks override favorable triggers. |
| C017 | Decision-changing deltas create unqualified versions or branches. |
| C018 | Lineage is acyclic; merge and transfer preserve provenance. |
| C019 | Rollback cannot erase history or restore expired qualification. |
| C020 | Failed and retired assets remain research-addressable but not operationally eligible. |

A failed mandatory conformance check blocks admission. These requirements are proposed acceptance tests, not executed test results.

## 15. Bottom-up conformance fixtures

All values below are synthetic. Gate outcomes are stipulated inputs to test registry behavior, not evidence of market utility.

### Fixture A — Qualification and scope

Register M1:v1 with scope S1 (instrument A, five-minute bars, simulation). At t1 freeze; at t2 BU-07 returns seven PASS results. At t3 the admission event becomes available. Expected: CANDIDATE before t1, UNDER_VALIDATION from t1 until t3, QUALIFIED_ACTIVE from t3 subject to runtime guards. Query at t2 cannot use the t3 admission. Query for instrument B is blocked. A second candidate with G3 INCONCLUSIVE remains unqualified even if the other six gates pass.

### Fixture B — Local branch without inherited qualification

M1:v1 is active. Ten discovery occurrences in a synthetic residual investigation contain six low-volatility cases with four supporting outcomes and four high-volatility cases with one supporting outcome. BU-09 proposes child M2:v1 with a point-in-time low-volatility predicate. The descriptive support fractions are 4/6 and 1/4; neither establishes independent utility. Expected: M2:v1 is CANDIDATE, M1:v1 retains its existing state unless separately suspended, all ten cases remain archived, and the child requires fresh protected evaluation. The parent report cannot qualify the child.

### Fixture C — Suspension and rollback

At t4 a data-integrity alarm suspends M1:v1. A favorable trigger at t5 is blocked. At t6 requalification starts; at t7 the result is INCONCLUSIVE. Expected: SUSPENDED after t7. A request to restore an older specification does not reactivate M1:v1. Only a subsequent authorized fresh PASS and admission checks can reactivate it. Replaying the same suspension event ID is idempotent; a different event using a stale registry revision is rejected.

### Fixture D — Transfer and temporal integrity

A retired M3:v2 contains a useful normalization action and an opposing CCC. A hybrid proposal M4:v1 references both. One source record occurred at t8 but became available at t10. Expected: an as-of t9 discovery cannot use that record; t10 or later may use it if otherwise admissible. M4 remains unqualified regardless of M3's historical status. A lineage edge that makes M4 its own ancestor is rejected. Research retrieval returns M3 with RETIRED status; operational retrieval excludes it.

## 16. MVP boundary and explicit residuals

MVP-0 may use a minimal frozen method record and isolated replay. MVP-1 adds explicit structural and evidence references. MVP-2 introduces the full registry, scoped qualification, event log, bounded branching and requalification. MVP-3 adds encoding-assisted calling and dependency coverage; MVP-4 adds companion and subject-aware monitoring. Live capital execution is outside this release.

Open residuals include cross-registry UTN resolution, canonical serialization interoperability, semantic equivalence of versions, automated dependency impact analysis, sequential monitoring calibration, efficient event-log projections, multi-center registry governance, and the empirical utility of transferred components. Qualification validity windows and numerical monitoring thresholds remain protocol-specific. No implementation, market performance or conformance pass is claimed.

## 17. Related specifications and Relay

- [MI-SESI-008 — Human Method Inheritance and Native Discovery](../papers/MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md)
- [MI-SESI-009 — Execution, Validation and Method Qualification](../papers/MI-SESI-009-Execution-Validation-and-Method-Qualification.md)
- [MI-SESI-010 — Residual-Driven Method Evolution](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [MI-SESI-012 — Integrated Architecture](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md)
- [SPEC-004 — Triggering Pattern and Impact Contract](SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-007 — Execution and Independent Validation](SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-008 — End-to-End Growing Method Intelligence Lab](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md)
- [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) and [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer)

Planned figure: [Fig-011 — Nine-BU Growing Method Intelligence Loop](../figures/Fig-011-Nine-BU-Growing-Method-Intelligence-Loop.png). Future Relay may develop a Growing Trading Method Registry and transfer the domain-independent lifecycle kernel to AI Geometrics. Planned links resolve as the repository is completed.

**Method intelligence may be inherited, accumulated and evolved; qualification must remain independently earned, explicitly scoped and continuously governed.**
