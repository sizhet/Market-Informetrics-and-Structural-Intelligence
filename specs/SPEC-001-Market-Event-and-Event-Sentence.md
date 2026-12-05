# SPEC-001 — Market Event and Event Sentence

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes [MI-SESI-002](../papers/MI-SESI-002-Market-Event-Language-and-Representation.md). It defines the representation contracts for BU-01 (Event Representation) and BU-02 (Sentence Discovery), including native evidence, multi-granularity Events, overlapping Event Sentences, temporal eligibility, and representation-policy evolution.

The objective is a computationally grounded Event Language shared by numerical algorithms, SI Brain Units and LLMs. A representation is not a trading recommendation or a qualified trading method. Normalization, structural comparison, CCC construction, channel population learning and execution are governed by subsequent specifications.

MUST, MUST NOT, SHOULD and MAY express requirements, prohibitions, recommendations and optional capabilities within this proposed specification. Conformance to this contract does not establish empirical usefulness.

## 2. Identity, time and evidence conventions

- `*_id` identifies an immutable object instance; `*_utn` identifies a type or callable policy in the Universal Type and Name namespace. A versioned reference resolves to exactly one immutable revision.
- Every time is an unambiguous UTC instant in production; the synthetic fixture in Section 12 uses integer ticks instead. Calendar and session conventions are explicit policy inputs.
- `interval` records the phenomenon's temporal extent. `available_at` records when the represented information first becomes usable under the declared replay or live mode. These are not interchangeable.
- A point observation has an occurrence instant; interval bars use half-open sampling intervals `[start,end)`. Endpoint-to-endpoint Events may reference point observations at both boundaries. Shared endpoints are allowed and must be recorded in overlap accounting.
- Every derived object MUST retain transitive native evidence references, directly or through resolvable immutable lineage. A summary or embedding is not a substitute for evidence.
- Identifiers and deterministic serialization are implementation choices, but repeated construction with identical inputs and policy versions MUST yield identical semantic content and stable identity.

## 3. Native Observation contract

The following tables define logical fields, not a mandatory storage format. Required fields may not be silently omitted; optional fields have explicit absence semantics.

| Field | Type | Requirement |
|---|---|---|
| observation_id | immutable reference | Required |
| subject_ref | instrument/entity reference | Required |
| source_ref | source and dataset revision | Required |
| observation_time | instant | Required |
| interval | start/end | Required for interval observations |
| available_at | instant | Required |
| revision_id | immutable revision | Required |
| supersedes_ref | observation reference | Optional |
| measurements | typed metric map | Required |
| quality | quality state | Required |
| adjustment_policy_ref | versioned reference | Required for adjusted prices |
| evidence_ref | resolvable source locator | Required |

A metric entry contains `metric_utn`, `value`, `unit`, `quality`, and, for derived measurements, `definition_ref` and input references. Missing, stale, invalid and not-applicable values MUST be distinguished from measured zero. A missing numeric value is null, not a fabricated number. Price currency and return convention MUST be explicit.

Corrections create new revisions; they MUST NOT overwrite the point-in-time evidence used by previous decisions. Corporate actions, session gaps and data outages must be distinguishable. A source adapter unable to establish historical availability MUST flag that limitation and exclude the affected data from claims of leakage-safe validation.

## 4. Representation Policy contract

Both Event Definition and Sentence Segmentation are versioned candidate methods. Each policy MUST record:

| Field | Meaning |
|---|---|
| policy_utn, version | Callable identity and immutable revision |
| policy_kind | event_definition / sentence_segmentation / granularity / selection |
| input_contract | Accepted types, units, required evidence |
| parameters | Explicit values, units and bounds |
| algorithm_ref | Executable or deterministic algorithm definition |
| clock_and_granularity | Calendar, scale and boundary conventions |
| confirmation_rule | Evidence needed before completion |
| missing_data_rule | Reject, defer or explicitly permitted treatment |
| fit_cutoff, available_at | Latest training evidence and policy eligibility time |
| parent_refs | Lineage, if any |
| lifecycle_state | Candidate, under validation, qualified, suspended, retired |
| residual_refs | Known limitations and unresolved issues |

A policy used for online recognition MUST be frozen and eligible at the decision time. Research replay may use a predeclared experimental policy with a simulated activation time after its fit cutoff; this must be distinguished from a claim that the policy historically existed. Policy parameters MUST NOT be fitted using held-out outcomes. LLM-generated policies remain proposals until translated into inspectable definitions and checked.

## 5. Market Event contract

```yaml
Event:
  event_id: immutable-instance-reference
  type_utn: event-type-reference
  definition_version: version-reference
  subject_ref: instrument-or-entity
  interval: {start: timestamp, end: timestamp}
  available_at: timestamp
  granularity: versioned-perspective-reference
  metrics: typed-metric-map
  evidence_refs: [native-observation-reference]
  quality: valid | partial | suspect | invalid
  perspective_ref: versioned-representation-policy
  state: provisional | completed | invalidated
  child_event_refs: []
  residuals: []
```

All fields shown are required except `child_event_refs`, which may be empty or absent. `residuals` may be empty. Type, definition version and instance identity MUST remain distinct. Invalidated objects are preserved as historical revisions; their invalidation record has its own availability time.

Initial vocabulary candidates include Rise, Fall, Consolidation, LocalTurningPoint, RangeExpansion and RangeContraction. ExternalAnnouncement and RelativeStrengthChange are optional plugin types. Type labels express definition-dependent observations, not economic consequences or actor intentions.

A completed Event MUST satisfy its definition, confirmation rule, evidence requirements and temporal eligibility. A provisional Event MUST NOT be passed as a completed Event. A turning point confirmed two observations later is available only after that confirmation. An explicit provisional recognition method may use a prefix, but it must be independently validated as such.

Node Intelligence consists of callable metrics and operations grounded in the Event's evidence. Implementations SHOULD cache reusable metrics under versioned keys rather than repeatedly derive them; cache keys must include evidence revision and policy version.

## 6. Multi-granularity and relationships

MVP-0 requires one fixed granularity. Later policies MAY construct five-minute, hourly, daily or event-driven representations. Parent-child relations MUST record aggregation policy, coverage, missing intervals and availability. A coarse Event does not establish equivalence among its fine-scale children.

A relationship record contains `relation_id`, `type_utn`, `from_ref`, `to_ref`, `definition_ref`, `available_at`, `evidence_refs` and `quality`. Initial relation types are PRECEDES, OVERLAPS, CONTAINS and descriptive RELATIVE_MOVEMENT. PRECEDES must respect declared temporal boundaries; overlap and containment must be checked against interval conventions. Causal relations are outside the initial contract and require separate evidence.

Cross-scale relations MUST preserve native duration, units and source identity. Missing or incompatible perspectives produce an explicit residual rather than an implicit conversion.

## 7. Event Sentence contract

```yaml
EventSentence:
  sentence_id: immutable-instance-reference
  type_utn: sentence-type-reference
  subject_refs: [instrument-or-entity]
  event_refs: [ordered-event-reference]
  relation_refs: []
  interval: {start: timestamp, end: timestamp}
  available_at: timestamp
  segmentation_policy_ref: versioned-policy-reference
  perspective_ref: versioned-perspective-reference
  granularity_refs: [versioned-granularity-reference]
  evidence_refs: [native-observation-reference]
  state: provisional | completed | invalidated
  quality: valid | partial | suspect | invalid
  residuals: []
```

All fields shown are required; relation and residual lists may be empty. MVP-0 uses ordered sequences. A later graph extension MAY represent partial order and simultaneous Events, provided graph semantics are versioned and precedence constraints are acyclic. A sentence MUST have at least one Event. Its coverage interval MUST contain every constituent Event; gaps must be explicit where relevant. A completed sentence MUST contain only eligible completed Events and satisfy its segmentation policy.

Fixed windows, sliding windows, landmark boundaries and variable-length segmentation are candidate policies. Overlapping sentences are allowed and expected. Shared native evidence MUST be identifiable; overlap MUST NOT be counted as independent statistical support. SPEC-007 owns partition purging and dependence-aware validation.

## 8. Evidence population and active search pool

BU-02 MUST distinguish the eligible evidence population from the subset selected for expensive search. A selection record contains sentence reference, selection policy version, decision time, inclusion/exclusion status, reason and evidence references.

Neutral, failed and low-interest cases MUST remain accessible in the evidence population. Outcome-based selection is permitted only in the discovery partition and must be logged; it MUST NOT be used to select online inputs or to remove adverse cases from independent evaluation. A search exclusion is not a falsification verdict.

**Exclude from expensive search, but not from the evidence population.**

## 9. Temporal Evidence Boundary

For derived object d, required inputs I(d), policy versions P(d), and confirmation availability c(d), define the earliest eligible time:

```
a_min(d) = max({available_at(i): i in I(d)},
               {available_at(p): p in P(d)}, c(d))
```

The recorded availability MUST be at least this bound and include any relevant processing delay. At decision time t, a caller MUST reject or defer any object whose availability exceeds t, whose required evidence is unavailable, or whose state is incompatible with the requested operation. Eligibility checks MUST traverse dependencies, including fitted policies and revisions.

Historical discovery may use completed outcomes, but must mark them as outcome evidence rather than online features. The decision-time view MUST be reconstructed from eligible evidence only. Later corrections, retrospective landmarks and future-derived normalization or vocabulary parameters MUST NOT enter an earlier decision view. An expected Impact Channel trained on eligible historical evidence is distinct from the subsequently observed impact.

## 10. Language rendering and Trajectory Channel interface

The structured object is authoritative. Human-readable or LLM-oriented rendering MUST preserve metric units, uncertainty and source references and MUST NOT invent observations or causal explanations. A rendering may omit details if the omission is explicit or the original object remains callable. Generated proposals MUST NOT modify native evidence.

BU-02 exports trajectory-bearing sentences with native time coordinates, metric values, masks for missing observations and evidence references. BU-03 owns population-level Trajectory Channel construction under SPEC-003. A channel reference must resolve to a versioned object with membership, perspective, construction policy, uncertainty, branches and native evidence. Historical impact channels and expected channels must be separately typed. SPEC-004 owns their use in trigger-impact contracts.

## 11. BU interfaces and reference algorithm

| Operation | Owner | Inputs | Output |
|---|---|---|---|
| ingest | BU-01 | source records, adapter version | immutable observations or rejection records |
| build_events | BU-01 | evidence snapshot, definition, cutoff | Events and residuals |
| build_sentences | BU-02 | eligible Events, segmentation policy, cutoff | sentences and coverage records |
| select_candidates | BU-02 | sentence population, selection policy | active pool and selection records |
| resolve_evidence | BU-01/02 | object reference, cutoff | eligible native evidence or explicit failure |
| request_representation_delta | BU-09 | residual, policy reference | candidate policy branch |
| validate_policy | BU-07 | frozen policy, independent evidence | qualification record |

All operations return explicit status (`OK`, `DEFERRED`, `REJECTED`, `PARTIAL`) and diagnostic records; partial outputs must not be treated as completed by default. Logical interfaces do not prescribe a programming language or transport.

```text
build_representation(snapshot, policies, cutoff):
    verify snapshot provenance and policy eligibility
    observations = point_in_time_view(snapshot, cutoff)
    for definition in eligible_event_definitions:
        events += construct_and_check(observations, definition, cutoff)
    for segmentation in eligible_segmentation_policies:
        sentences += construct_and_check(events, segmentation, cutoff)
    record evidence coverage, shared dependencies and residuals
    active_pool = select_with_logged_policy(sentences, cutoff)
    return events, sentences, active_pool, diagnostics
```

BU-03 receives sentences for normalization and native comparison; BU-04 may index them; BU-05/06 use them for method proposal and falsification. BU-07 checks the temporal boundary independently. BU-08 registers policy identities and qualification records. BU-09 may propose changes but cannot mutate a frozen validation run.

## 12. Bottom-up conformance fixture

Use the synthetic point prices from MI-SESI-002: 100, 102, 104, 103, 102, 105, 107, 106 at ticks 0–7, each available at its own tick. Assume the fixed policy is eligible at tick 0. Construct non-overlapping two-interval Events with shared endpoints. Endpoint return is `P_end / P_start - 1`; Rise if greater than 0.005, Fall if less than -0.005, Consolidation otherwise.

| Event | Interval | Return | Type | Earliest availability |
|---|---|---:|---|---:|
| E1 | 0–2 | 0.040000 | Rise | 2 |
| E2 | 2–4 | -0.019231 | Fall | 4 |
| E3 | 4–6 | 0.049020 | Rise | 6 |

S1=[E1,E2] is eligible at 4; S2=[E2,E3] and S3=[E1,E2,E3] at 6. At tick 5, E3 may be provisional but its completed return and type are not eligible. At tick 6, the observation at 7 is unavailable. S1 and S2 share E2 and cannot be counted as independent evidence. If the tick-6 observation is delayed to tick 8, E3 and S2/S3 cannot be completed before 8. If the tick-4 price is missing, the fixture's strict missing-data policy defers or rejects E2 and E3 rather than inventing an endpoint.

These are deterministic expected results, not executed tests or evidence of trading performance.

## 13. Conformance requirements

| ID | Test | Required outcome |
|---|---|---|
| C001 | Rebuild identical snapshot and policies | Stable identity and semantic content |
| C002 | Change definition version | Distinct derived revision and retained lineage |
| C003 | Resolve Event/Sentence evidence | Exact eligible source revisions recoverable |
| C004 | Missing price or invalid unit | Explicit rejection/defer; no fabricated zero |
| C005 | Delayed observation | Availability propagated through all dependents |
| C006 | Retrospective turning point | Not eligible before confirmation |
| C007 | Provisional Event in completed sentence | Reject or defer |
| C008 | Overlapping sentences | Shared evidence identifiable |
| C009 | Coarse/fine relationship | Coverage and aggregation policy verifiable |
| C010 | Future-fitted policy or corrected record | Reject from earlier decision view |
| C011 | Search-excluded adverse case | Retained and callable for evaluation |
| C012 | LLM rendering with invented metric | Reject unsupported content |
| C013 | Policy evolution during frozen validation | Original run unchanged; new candidate revision |
| C014 | Historical impact requested as online feature | Reject future-dependent evidence |
| C015 | Fixture in Section 12 | Expected returns, types and eligibility reproduced |

MVP-0 MUST pass applicable tests before downstream runtime experiments. Unsupported optional features must be declared, not reported as passed. Test reports MUST identify input fixtures, policy versions, expected/actual outputs and unresolved failures. Empirical validation of H01 remains separate.

## 14. Representation evolution and governance

A representation residual records object reference, policy version, observed discrepancy, evidence, suspected location, alternative explanations and status. BU-09 may propose a bounded CDE change to a definition, granularity or segmentation policy. The change creates a candidate version with parent lineage; BU-07 independently validates it and BU-08 records the resulting lifecycle decision.

A changed representation may invalidate downstream assumptions. Affected CCCs, encodings and trading methods MUST be identified through dependency references and revalidated or suspended where compatibility is not established. Failed variants remain available for falsification and transfer. No automatic promotion is permitted merely because a change improves discovery-partition returns.

## 15. MVP boundary and explicit residuals

The first implementation requires one instrument, one fixed scale, deterministic endpoint Events, ordered overlapping sentences, versioned evidence and causal replay. Multi-source plugins, adaptive granularity, graph sentences and learned segmentation are staged extensions. Full causal inference, subject identification, channel uncertainty calibration and live execution are not solved here.

Open research includes segmentation sensitivity, rare-event preservation, optimal vocabulary, information loss through abstraction, cross-scale correspondence and total computational benefit. Compare raw windows, fixed Event Language and adaptive Event Language under matched budgets and chronological validation. A conformant representation may still fail to improve method discovery; such a result must be retained.

## 16. Related assets and dependencies

- [MI-SESI-002 — Market Event Language and Representation](../papers/MI-SESI-002-Market-Event-Language-and-Representation.md)
- [MI-SESI-012 — Integrated Architecture](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md)
- [SPEC-002 — Normalization and Metric Perspective](SPEC-002-Normalization-and-Metric-Perspective.md)
- [SPEC-003 — CCC, Differential Tree and Encoding](SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC-004 — Triggering Pattern and Impact Contract](SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-001 — From Price Series to Event Sentences](../examples/EX-001-From-Price-Series-to-Event-Sentences.md)
- [EXT-002 — Residual-Driven Companion Information Integration](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md)
- [Fig-002 — Multi-Granularity Event Sentence Language](../figures/Fig-002-Multi-Granularity-Event-Sentence-Language.png)

Companion assets not yet generated are planned relative links. Field names and logical interfaces in this document are proposed v0.1.0 contracts; executable schemas and test harnesses remain implementation work.

**Conformance before runtime; native evidence before interpretation; representation evolution before uncontrolled abstraction.**
