# SPEC-004 — Triggering Pattern and Impact Contract

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes [MI-SESI-006](../papers/MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md). It defines the three-part temporal structure consumed and proposed by BU-05: `<Triggering Pattern> [Triggering Zone] <Impact Zone>`. It separates recognition, action eligibility and subsequent outcome observation, allowing each responsibility to be learned and evolved independently while preserving joint validation.

MUST, MUST NOT, SHOULD and MAY denote requirements, prohibitions, recommendations and optional capabilities of this proposed contract. YAML examples are logical schemas, not executable schemas. Fields are required unless explicitly nullable; lists may be empty where semantically appropriate. SPEC-001 through SPEC-003 supply evidence, metric and structural contracts. SPEC-005 owns Two-Ways confidence, SPEC-006 owns method identity and lifecycle, and SPEC-007 owns execution and independent qualification. This specification neither authorizes live trading nor establishes profitability.

## 2. Common identity, scope and temporal semantics

Definitions carry UTN, immutable version, scope, provenance, availability and dependency references. Instances carry immutable instance identifiers and references to exact definition versions. A pattern, zone, channel or trigger instance is not a qualified trading method.

Time intervals MUST declare clock perspective, timezone/calendar where applicable, endpoint inclusivity and units. The MVP uses an ordered observation clock with a deterministic sequence number to break timestamp ties. A duration in bars is not interchangeable with elapsed seconds. Missing observations, closed sessions and gaps MUST be represented, not silently compressed into a different clock.

The three structures need not occupy disjoint fixed-length windows. P may develop during Z, but only its causally available prefix may be used at each decision. H for that decision contains subsequent observations strictly after the decision. Economic outcomes begin at a feasible fill, not at a retrospectively selected pattern landmark.

Every fitted definition MUST declare training snapshot, fit cutoff and availability. A definition created from future observations cannot be replayed as if available earlier. A historical discovery artifact is not automatically eligible for point-in-time recognition.

![Three-part temporal model](../figures/Fig-006-Triggering-Pattern-Zone-and-Impact.png)

*Planned Figure 006: structural recognition, triggering conditions, subsequent impact and local evolution.*

## 3. Triggering Pattern definition

```yaml
TriggeringPattern:
  pattern_utn: structural-type-reference
  version: immutable-version
  scope_ref: versioned-scope
  event_grammar_ref: versioned-grammar
  segmentation_policy_ref: versioned-policy
  pattern_ccc_refs: [versioned-CCC-reference]
  normalization_policy_ref: versioned-policy
  metric_perspective_ref: versioned-perspective
  native_acceptance_rule_ref: versioned-rule
  protected_feature_refs: [constraint-reference]
  landmark_rule_refs: [versioned-rule]
  admissible_variation_refs: [constraint-reference]
  applicability_rule_ref: versioned-rule
  training_snapshot_ref: immutable-snapshot
  fit_cutoff: timestamp
  available_at: timestamp
  provenance_refs: [reference]
  residual_refs: [reference]
```

The grammar MUST specify ordered Events or explicitly supported graph relations, required versus optional features, and landmark confirmation conditions. A trough that requires a later rebound is provisional until the rebound is observable. Pattern definitions MAY originate from historical human methods, LLM proposals, native discovery or hybrid evolution. Origin does not change the native verification requirement.

## 4. Pattern instance and recognition result

```yaml
PatternRecognition:
  recognition_id: immutable-instance-reference
  pattern_ref: versioned-pattern-reference
  sentence_ref: immutable-EventSentence-reference
  observed_prefix_refs: [immutable-event-reference]
  landmark_records:
    - landmark_ref: reference
      occurrence_time: timestamp
      available_at: timestamp
      state: provisional | confirmed | invalidated
  comparison_ref: reference-or-null
  localization_ref: reference-or-null
  decision_cutoff: timestamp
  available_at: timestamp
  status: matched | rejected | deferred | invalid
  reason_codes: [code]
  evidence_refs: [reference]
  residual_refs: [reference]
```

`matched` requires admissible native comparison and satisfaction of the declared acceptance rule, protected features and required landmark conditions. A SPEC-003 vector candidate is not a match. An incomplete prefix MAY be deferred and revisited at a later cutoff. Unknown coverage or unavailable evidence MUST remain explicit. Recognition records are append-only; later confirmation creates a new record rather than changing what was known earlier.

## 5. Triggering Zone definition

```yaml
TriggeringZone:
  zone_utn: structural-type-reference
  version: immutable-version
  pattern_ref: versioned-pattern-reference
  anchor_rule_ref: versioned-rule
  clock_ref: versioned-clock
  earliest_offset: typed-duration
  latest_offset: typed-duration
  endpoint_policy: inclusive | exclusive | declared-mixed
  confirmation_rule_ref: versioned-rule
  invalidation_rule_ref: versioned-rule
  evidence_sufficiency_rule_ref: versioned-rule
  metric_perspective_ref: versioned-perspective
  zone_ccc_refs: [versioned-CCC-reference]
  timing_tolerance_ref: versioned-constraint
  decision_schedule_ref: versioned-policy
  repeat_policy_ref: versioned-policy
  abstention_rule_ref: versioned-rule
  execution_contract_ref: versioned-contract
  training_snapshot_ref: immutable-snapshot
  fit_cutoff: timestamp
  available_at: timestamp
  residual_refs: [reference]
```

Offsets MUST be comparable and earliest MUST NOT exceed latest. The anchor rule MUST define whether the anchor is an observed occurrence, confirmed landmark or another causal event. A retrospectively known anchor cannot create earlier eligibility. The confirmation rule MUST declare strict versus inclusive inequalities, missing-input behavior and any persistence requirements. MVP defaults to one trigger per zone instance, evaluated at observation availability times. Repeated triggers require a separately declared policy and distinct decision IDs.

## 6. Zone instance and state machine

```yaml
ZoneInstance:
  zone_instance_id: immutable-instance-reference
  zone_ref: versioned-zone-reference
  pattern_recognition_ref: immutable-reference
  anchor_ref: immutable-reference
  earliest_eligible_at: timestamp
  latest_eligible_at: timestamp
  transition_log_refs: [immutable-reference]
  state: observing | eligible | triggered | invalidated | expired | abstained
  available_at: timestamp
```

| From | To | Condition |
|---|---|---|
| observing | eligible | Within zone; native pattern and evidence requirements satisfied |
| eligible | observing | Eligibility lost without terminal invalidation |
| eligible | triggered | Confirmation true, evidence sufficient, no invalidation or abstention |
| observing / eligible | invalidated | Declared invalidation rule true |
| observing / eligible | expired | Deadline passed without trigger |
| observing / eligible | abstained | Declared terminal abstention decision |

A transition log records prior and next state, cutoff, rule versions, input snapshot, reason codes and availability. Terminal states MUST NOT be reopened under the same instance ID. A new attempt requires a new instance and repeat-policy authorization. Eligibility and triggering MAY occur in the same evaluation, but both transitions MUST be auditable.

For the MVP, precedence is: reject invalid input; expire if outside the deadline; evaluate invalidation; evaluate eligibility; evaluate confirmation and abstention. At an inclusive final endpoint, confirmation remains possible; if no trigger occurs, close the instance as expired after its final evaluation. Missing required inputs MUST NOT be interpreted as true confirmation or false invalidation; defer or abstain according to policy. A later correction is appended, never backdated into a prior decision.

## 7. Trigger decision contract

```yaml
TriggerDecision:
  decision_id: immutable-instance-reference
  candidate_method_ref: versioned-method-reference
  zone_instance_ref: immutable-reference
  recognition_ref: immutable-reference
  decision_cutoff: timestamp
  available_at: timestamp
  evidence_snapshot_ref: immutable-snapshot
  confidence_record_ref: reference-or-null
  policy_refs: [versioned-reference]
  decision: trigger_proposal | observe | reject | abstain | expire
  action_intent_ref: reference-or-null
  reason_codes: [code]
  residual_refs: [reference]
```

A trigger proposal MUST include an action intent and execution contract reference. It is not an order, fill, recommendation or qualification. BU-07 independently evaluates feasibility and risk under SPEC-007. Non-trigger decisions MUST NOT carry executable action intents. Historical discovery MAY produce hypothetical proposals, explicitly tagged by the enclosing run mode. An execution rejection does not rewrite a trigger proposal; it is a separate outcome.

## 8. Impact Zone definition and observation contract

```yaml
ImpactZone:
  impact_utn: structural-type-reference
  version: immutable-version
  anchor_kind: decision | feasible_fill
  clock_ref: versioned-clock
  horizon_offsets: [typed-duration]
  observation_rule_ref: versioned-rule
  outcome_contract_ref: versioned-contract
  metric_perspective_ref: versioned-perspective
  censoring_rule_ref: versioned-rule
  channel_refs: [versioned-channel-reference]
  impact_ccc_refs: [versioned-CCC-reference]
  training_snapshot_ref: immutable-snapshot
  fit_cutoff: timestamp
  available_at: timestamp
ImpactObservation:
  impact_id: immutable-instance-reference
  impact_ref: versioned-impact-reference
  decision_ref: immutable-reference
  execution_ref: reference-or-null
  anchor_at: timestamp-or-null
  planned_end_at: timestamp-or-null
  observation_refs: [immutable-native-reference]
  maturity_at: timestamp-or-null
  available_at: timestamp
  observation_state: pending | matured | censored | missing | not_applicable
  execution_state: not_requested | pending | rejected | no_fill | filled | partial_fill
  metrics: typed-metric-map
  residual_refs: [reference]
```

Horizon offsets MUST be positive, ordered and unique in their declared clock. A decision-anchored channel can study subsequent market behavior even when no trade occurs; it MUST NOT be reported as realized trade performance. A fill-anchored economic outcome without a fill is not applicable, with explicit execution state. Pending or censored outcomes MUST NOT be converted to zero returns. Partial fills require the SPEC-007 accounting contract. Maturity requires the observation horizon to have elapsed and required evidence to be available; missing or censored outcomes retain their status and reasons.

For a simple long-side single-fill illustration, gross return at horizon h is `P_exit / P_fill - 1`. Net return subtracts costs expressed in compatible units. MFE and MAE are respectively the maximum and minimum observed return relative to fill, including the zero baseline. Sampling-based excursions are not claims about unobserved intrabar extrema. Actual execution and payoff definitions are delegated to SPEC-007.

## 9. Impact CCC and Trajectory Channel

```yaml
ImpactTrajectoryChannel:
  channel_utn: structural-type-reference
  version: immutable-version
  impact_ref: versioned-impact-reference
  conditioning_scope_ref: versioned-scope
  perspective_ref: versioned-perspective
  eligible_population_ref: immutable-snapshot
  member_impact_refs: [immutable-reference]
  path_group_refs: [versioned-CCC-reference]
  outcome_summary_ref: immutable-reference
  dependence_policy_ref: versioned-policy
  unresolved_refs: [reference]
  evidence_refs: [reference]
  residual_refs: [reference]
  available_at: timestamp
```

A channel preserves alternative response trajectories, their empirical support, native evidence, horizons and uncertainty. Adverse, neutral, missing and censored cases MUST remain addressable. Group memberships may overlap; counts MUST NOT be presented as mutually exclusive probabilities unless the grouping rule guarantees exclusivity. A channel is not a calibrated forecast interval unless separately validated. The eligible population and selection process MUST be recorded, including no-fill and non-trigger cases where relevant to the declared estimand.

## 10. Joint Trigger–Impact structure and evidence handoff

```yaml
TriggerImpactStructure:
  structure_utn: structural-type-reference
  version: immutable-version
  pattern_ref: versioned-pattern-reference
  zone_ref: versioned-zone-reference
  impact_ref: versioned-impact-reference
  hypothesis_ref: versioned-hypothesis
  positive_triggering_ccc_refs: [versioned-CCC-reference]
  negative_triggering_ccc_refs: [versioned-CCC-reference]
  zone_ccc_refs: [versioned-CCC-reference]
  impact_channel_refs: [versioned-channel-reference]
  applicability_ref: versioned-scope
  evidence_population_ref: immutable-snapshot
  provenance_refs: [reference]
  residual_refs: [reference]
  available_at: timestamp
```

All component versions MUST be compatible with the declared scope and clocks. Positive and negative CCC membership is relative to a hypothesis and outcome contract, not inherent in shape. SPEC-005 assigns evidence roles and confidence; SPEC-004 supplies immutable observations and decision records. Neutral and unknown cases MUST NOT be silently assigned to opposition or support. Conflicting evidence remains explicit. No component or joint structure may bypass SPEC-006/007 qualification.

## 11. Metric perspectives and temporal evidence boundary

P, Z and H MAY use different SPEC-002 metric perspectives. A historical joint dissimilarity may be `a D_P + b D_Z + c D_H` with nonnegative weights, compatible scales and declared missing-component handling. This is not necessarily a mathematical metric. At online cutoff t, the current instance's future H is unavailable. A separate versioned online score MUST use only P, observed Z and previously available learned summaries. Dropping H and silently renormalizing a historical score is prohibited unless the online rule explicitly defines and validates that operation.

All transitive evidence dependencies MUST satisfy SPEC-001 availability checks, including normalization fits, landmark confirmation, index versions, CCC membership, threshold selection, external publication and revisions. Outcome-conditioned discovery is permitted only in declared discovery data. Labels become usable for fitting only after maturity and availability. Independent evaluation MUST replay the full eligible population and preserve non-events, failures and overlap lineage. SPEC-007 governs chronological partitions, purging, embargo and untouched final tests.

## 12. BU interfaces and reference algorithm

| Service | Owner | Inputs | Outputs |
|---|---|---|---|
| recognize_pattern | BU-05 with BU-03/04 | sentence prefix, pattern version, cutoff | PatternRecognition |
| evaluate_zone | BU-05 | zone instance, recognition, causal snapshot | transition records, TriggerDecision |
| evaluate_execution | BU-07 | trigger proposal, execution contract | execution outcome |
| observe_impact | BU-07 with BU-01/02 | decision, execution, impact definition, cutoff | ImpactObservation |
| organize_response | BU-03/05 | matured eligible outcomes, perspective | channel and CCC candidates |
| evaluate_evidence | BU-06 | hypothesis, decisions, outcomes | SPEC-005 evidence records |
| register_candidate | BU-08 | joint structure, method contract | versioned candidate reference |
| propose_delta | BU-09 | residuals, dependency graph | versioned change proposal |

Every call MUST identify run mode (`historical_discovery` or `point_in_time_recognition`), cutoff, immutable snapshot and policy versions. Repeated calls with identical deterministic inputs SHOULD yield equivalent results; stochastic calls MUST record seed and configuration. Budget exhaustion and incomplete search MUST be explicit.

```text
for each scheduled cutoff t:
    snapshot = causal_snapshot(t)
    for each eligible candidate and zone instance:
        recognition = native_verify(causal_prefix, candidate.pattern, snapshot)
        decision = evaluate_zone(recognition, candidate.zone, snapshot)
        append recognition, transitions, decision
        if decision is trigger_proposal:
            append independent_execution_evaluation(decision)
    for each pending impact whose horizon is observable:
        append outcome_record_without_rewriting_decision()
    if discovery_or_update_protocol_permits:
        organize_matured_outcomes_and_explicit_unknowns()
        submit evidence to BU-06
        propose versioned changes through BU-09
        register candidates; submit to independent validation
```

The loop is logical, not a requirement for synchronous services. Replay MUST preserve event ordering and decision-time snapshots. A historical simulator MUST NOT expose later observations to recognition through an unrestricted data handle.

## 13. Residuals, CDE and lifecycle governance

| Residual | Candidate localization | Candidate Delta |
|---|---|---|
| Shape mismatch | P, normalization, metric | protected feature or CCC refinement |
| Premature confirmation | Z | confirmation or timing change |
| Heterogeneous response | H, context | channel split or conditioning refinement |
| No fill or cost failure | execution | feasibility review or suspension |
| Unexplained directional change | context or subject | competing hypothesis and evidence probe |

Residuals are competing explanations, not automatic diagnoses. Each Delta MUST record parent versions, changed fields, rationale, evidence, constraints, dependency impact and rollback reference. P, Z and H can evolve separately, but the resulting joint structure and dependent Method SOS require revalidation. A change to the outcome contract or horizon MUST NOT retroactively relabel an independent test to improve its result. Preserve the old outcome definition and create a new evaluation plan. A parent method's qualification MUST NOT transfer automatically to a branch. Subject intervention inference remains subject to identifiability limits and SPEC-008 governance.

## 14. Conformance requirements

The following proposed checks apply before runtime authorization. Passing structural conformance does not establish empirical validity.

| ID | Required check |
|---|---|
| C001 | Definitions and instances use immutable typed references and exact versions. |
| C002 | Clock, units, endpoint semantics and ordering are explicit. |
| C003 | Recognition uses only causally available evidence and policies. |
| C004 | Required landmarks are confirmed before a match is accepted. |
| C005 | Encoded retrieval alone cannot establish a native match. |
| C006 | Protected-feature violations cannot be hidden by aggregate distance. |
| C007 | Zone bounds and anchor rules are valid and causal. |
| C008 | State transitions obey the declared precedence and terminal-state rules. |
| C009 | Unknown required inputs do not become affirmative confirmation. |
| C010 | Repeat policy prevents unauthorized duplicate triggers. |
| C011 | Decision snapshots and transition logs are immutable and replayable. |
| C012 | Trigger proposal and execution outcome are separate records. |
| C013 | Impact observations follow the decision; economic returns use feasible fills. |
| C014 | Pending, missing, censored and no-fill cases remain distinguishable. |
| C015 | Current-instance future impact is excluded from online recognition. |
| C016 | Channels preserve adverse paths, population lineage and dependence. |
| C017 | Evidence roles are hypothesis-relative; confidence is delegated to SPEC-005. |
| C018 | Historical discovery and independent evaluation are separated. |
| C019 | Component changes invalidate affected qualification dependencies. |
| C020 | Budget exhaustion, unresolved evidence and abstention are explicit. |

## 15. Bottom-up conformance fixtures

All fixtures are synthetic and manually checkable; they are not executed test results. For Fixture A, assume observations become available at their listed integer times, the second trough requires the rebound at time 4, the zone is inclusive at times 4–5, and confirmation requires price strictly greater than 99.5. Assume no invalidation or abstention and one trigger per instance.

| Time | Price | Expected interpretation |
|---:|---:|---|
| 0 | 100 | initial level |
| 1 | 96 | first trough |
| 2 | 99 | rebound |
| 3 | 96.5 | provisional second trough |
| 4 | 100 | confirmed pattern; eligible and triggered |
| 5 | 100.2 | hypothetical feasible fill |
| 6 | 102 | impact observation |
| 7 | 99 | adverse observation |
| 8 | 103 | terminal observation |

**Fixture A — Causal recognition and impact.** At t=3, no confirmed match or trigger is allowed. At t=4, the second trough becomes confirmed; its occurrence remains t=3. A proposal is recorded at t=4, with assumed fill at t=5. The fill-anchored horizon is three observations, ending at t=8. Gross return is 2.7944%; MFE is 2.7944%; MAE is -1.1976%. With illustrative round-trip costs of 0.20 percentage points of entry notional, net return is 2.5944%. At t=7 the terminal label is pending. The t=4 snapshot must remain unchanged at t=8. Expected checks: C003–C005, C008, C011–C015.

**Fixture B — Indistinguishable prefixes and opposition.** Keep observations through t=5 identical to A and replace terminal price with 97. Gross return is -3.1936%. Under a predeclared positive-net-return hypothesis, A supports and B opposes. The t=4 decisions must be identical under identical policy and causal inputs; the different outcomes cannot justify retrospectively inventing a feature. If no additional causal discriminator is found, retain conflict or uncertainty. Expected checks: C015–C018.

**Fixture C — Boundary and execution failures.** Use a separately confirmed pattern and the same zone. If the confirmation input equals 99.5 at both t=4 and t=5, no trigger occurs and the instance expires after t=5. If confirmation and invalidation are both true at t=4, invalidation wins. If a valid proposal occurs but execution returns `no_fill`, a fill-anchored return is null and impact state is `not_applicable`; a separate decision-anchored observation may still mature. A second trigger in the original single-trigger instance must be rejected. Expected checks: C007–C014, C020.

**Fixture D — Version and leakage.** Change the zone threshold after examining A and B, or fit a normalization scale using t=8. The changed rule must receive a new version and candidate qualification path; the future-fitted scale is inadmissible for the t=4 replay. Neither change may overwrite prior snapshots or claim the same evaluation population as untouched validation. Expected checks: C003, C011, C015, C018, C019.

## 16. MVP boundary and explicit residuals

MVP-0 SHOULD implement one instrument, one observation scale, fixed causal segmentation, native comparison, bounded zones, one trigger per instance, fixed impact horizons and a deterministic simulated execution contract. MVP-1 adds organized CCCs and channels; MVP-2 adds controlled proposal, evidence and evolution; MVP-3 adds encoding-assisted calling; MVP-4 adds companion information and competitive context. Each stage requires independent conformance and validation.

Open residuals include ambiguous landmarks, asynchronous companion observations, overlapping windows, horizon selection bias, intrabar execution ambiguity, rare adverse trajectories, calibration drift, subject identifiability and the statistical contribution of independently learning P, Z and H. Thresholds, state precedence and single-trigger defaults in this document are proposed engineering choices, not empirically established optima. No actual runtime or market test has been performed.

## 17. Related specifications and Relay

- [SPEC-001 — Market Event and Event Sentence](SPEC-001-Market-Event-and-Event-Sentence.md)
- [SPEC-002 — Normalization and Metric Perspective](SPEC-002-Normalization-and-Metric-Perspective.md)
- [SPEC-003 — CCC, Differential Tree and Encoding](SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [MI-SESI-007 — Two-Ways CCC and Method Discovery](../papers/MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md)
- [MI-SESI-009 — Execution, Validation and Method Qualification](../papers/MI-SESI-009-Execution-Validation-and-Method-Qualification.md)
- [EX-005 — Two-Ways Triggering Method Learning](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md)
- [EX-006 — Independent Execution and Validation Lab](../examples/EX-006-Independent-Execution-and-Validation-Lab.md)
- [EXT-006 — Cross-Domain Relay to AI Geometrics](../extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md)

Planned links become active as repository assets are generated. The temporal contract may be adapted to other domains through explicit observation, action and outcome interfaces, not by assuming that temporal and spatial structures are equivalent.

**Recognition is not triggering; triggering is not execution; execution is not qualification. Each transition requires its own evidence and contract.**
