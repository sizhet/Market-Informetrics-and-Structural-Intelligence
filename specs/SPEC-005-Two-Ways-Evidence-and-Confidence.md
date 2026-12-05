# SPEC-005 — Two-Ways Evidence and Confidence

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes [MI-SESI-007](../papers/MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md) for BU-05 (Method Discovery and Proposal) and BU-06 (Two-Ways Evidence and Falsification). It defines independently callable supporting and opposing evidence, confidence records, compositional calling, residual localization and candidate discovery. It does not grant trading authority or method qualification.

MUST, MUST NOT, SHOULD and MAY denote requirements, prohibitions, recommendations and optional capabilities of this proposed contract. YAML blocks are logical schemas, not executable schemas. Fields are required unless explicitly nullable. References resolve to immutable instances or exact definition versions. SPEC-001 through SPEC-004 govern evidence, metrics, structural organization and trigger–impact objects; SPEC-006 and SPEC-007 govern method lifecycle and independent qualification.

## 2. Structural roles and identity

A Two-Ways evidence structure is scoped to a method version, outcome contract, population snapshot, metric perspective and decision clock. It MUST retain four independently addressable roles:

| Role | Responsibility |
|---|---|
| Positive Triggering CCC | Pre-trigger structures associated with supporting outcomes |
| Negative Triggering CCC | Pre-trigger structures associated with opposing outcomes |
| Triggering Zone CCC | Confirmation, timing, invalidation and expiration |
| Impact CCC / Trajectory Channel | Conditional subsequent outcomes, dispersion and risk |

These roles reference SPEC-003 CCCs and SPEC-004 channels rather than redefine them. A role may have multiple CCCs or no qualified population yet. A missing role MUST NOT be interpreted as evidence of absence. Neutral and unresolved occurrences remain addressable. Geometric overlap of positive and negative CCCs is permissible; contradictory labels on the same occurrence under one frozen outcome contract require reconciliation or an explicit residual.

![Two-Ways CCC and method qualification](../figures/Fig-007-Two-Ways-CCC-and-Method-Qualification.png)

*Planned Figure 007: evidence organization, candidate discovery and independent qualification.*

## 3. Outcome contract

```yaml
OutcomeContract:
  contract_utn: type-reference
  version: immutable-version
  scope_ref: versioned-scope
  impact_ref: versioned-impact-reference
  execution_contract_ref: versioned-contract
  required_metric_refs: [typed-metric-reference]
  support_rule_ref: versioned-rule
  opposition_rule_ref: versioned-rule
  neutral_rule_ref: versioned-rule
  missing_and_censoring_rule_ref: versioned-rule
  available_at: timestamp
  provenance_refs: [reference]
```

Rules MUST be mutually exclusive for resolved, eligible outcomes and collectively cover that domain. Boundaries, units, cost assumptions, risk conditions and horizon MUST be explicit. Unfilled, missing or immature outcomes cannot silently become zero-return observations. Execution failure MAY oppose an explicitly declared feasibility claim, but MUST NOT be fabricated as a realized trading loss. Freeze the contract before evaluation; changes create a new version and invalidate dependent qualification claims until reviewed.

## 4. Occurrence evidence contract

```yaml
EvidenceOccurrence:
  occurrence_id: immutable-instance-reference
  method_ref: versioned-method-reference
  outcome_contract_ref: versioned-contract
  sentence_ref: immutable-EventSentence-reference
  decision_ref: immutable-TriggerDecision-reference
  impact_observation_ref: reference-or-null
  feature_snapshot_ref: immutable-snapshot
  decision_cutoff: timestamp
  label_available_at: timestamp-or-null
  available_at: timestamp
  dependence_group_refs: [reference]
  partition_ref: immutable-partition-reference
  label: support | opposition | neutral | unresolved
  eligibility: eligible | ineligible | unknown
  evidence_refs: [immutable-reference]
  reason_codes: [code]
  residual_refs: [reference]
```

Only eligible, matured and admissible outcomes may contribute resolved economic labels. An occurrence's feature snapshot MUST contain only information available at its historical decision cutoff. Its label may become available later. Revisions are append-only and preserve supersession links. Multiple slices sharing an episode MUST retain dependence links; grouping does not establish independence between groups.

## 5. Temporal evidence and population governance

Every online confidence call MUST recursively verify availability of query features, fitted policies, CCC versions, historical labels, calibration artifacts and evidence indexes at the decision cutoff. A historical label may enter a later model only after its maturity and availability. Historical discovery may use later outcomes for labels, but never as contemporaneous features. Point-in-time replay MUST use the versions actually eligible at that cutoff.

Discovery, development and held-out evaluation partitions MUST be declared before use. Purge or embargo overlapping feature/outcome windows as appropriate. Final test outcomes MUST NOT enter discovery, threshold tuning, calibration or branching. Record all attempted candidates and repeated searches. Excluding an occurrence from active search MUST NOT erase it from the evidence population or its coverage accounting.

## 6. Two-Ways evidence structure

```yaml
TwoWaysEvidence:
  evidence_utn: type-reference
  version: immutable-version
  method_ref: versioned-method-reference
  outcome_contract_ref: versioned-contract
  metric_perspective_ref: versioned-perspective
  population_snapshot_ref: immutable-snapshot
  positive_triggering_ccc_refs: [versioned-CCC-reference]
  negative_triggering_ccc_refs: [versioned-CCC-reference]
  triggering_zone_ccc_refs: [versioned-CCC-reference]
  impact_ccc_or_channel_refs: [versioned-reference]
  neutral_occurrence_refs: [immutable-reference]
  unresolved_occurrence_refs: [immutable-reference]
  fit_cutoff: timestamp
  available_at: timestamp
  residual_refs: [reference]
```

Population membership MUST be reproducible from the snapshot and rules. Positive and negative populations MUST remain separately callable, even if a later policy computes a joint statistic. Clustering or encoding membership alone does not determine outcome labels. Record rejected, omitted and unresolved cases and their reasons.

## 7. Bidirectional calling contract

BU-04 retrieves candidates for each evidence direction under the declared SPEC-002 perspective and SPEC-003 localization contract. Native verification MUST precede contribution to confidence. Each direction reports verified matches, rejected candidates, search budget, coverage status and residuals. An exhausted budget or missing index MUST NOT be represented as low opposition. Supplementary native calling SHOULD be used when coverage is insufficient and budget permits.

A query MUST bind an exact method version, recognition/zone instance, decision cutoff and evidence snapshot. Both directions use the same outcome contract and compatible perspectives; any intentional asymmetry must be declared and separately validated. Distances are not automatically similarities: a versioned mapping to [0,1] is required for the MVP scoring rule.

## 8. Confidence policy and MVP scoring

```yaml
ConfidencePolicy:
  policy_utn: type-reference
  version: immutable-version
  similarity_mapping_ref: versioned-rule
  weight_rule_ref: versioned-rule
  dependence_policy_ref: versioned-rule
  minimum_group_count: positive-integer
  coverage_rule_ref: versioned-rule
  support_low: number
  support_high: number
  opposition_low: number
  opposition_high: number
  calibration_ref: reference-or-null
  fit_cutoff: timestamp
  available_at: timestamp
```

For direction d in {support, opposition}, the initial score is `s_d = sum(w_g * a_g) / sum(w_g)`, where g is a dependence group, `a_g` is its declared aggregate verified similarity and weights are nonnegative, finite and fixed by policy. MVP default: mean similarity within each group and equal group weights. Zero total weight, inadequate group count or failed coverage yields an unavailable score. Report raw occurrence count and group count; neither is automatically an independent statistical sample size. If groups overlap, the policy MUST resolve them deterministically or mark the score unavailable.

Scores measure conditional structural resemblance to the respective evidence populations, not probabilities of profit. Probability claims require a separate calibrated model and held-out calibration assessment. Thresholds MUST satisfy `0 <= low < high <= 1` in each direction. Scores at or below low are LOW; at or above high are HIGH; intermediate values are MID. Thresholds are candidate policies, not universal constants.

## 9. Confidence record and decision semantics

```yaml
ConfidenceRecord:
  confidence_id: immutable-instance-reference
  method_ref: versioned-method-reference
  evidence_ref: versioned-TwoWaysEvidence-reference
  policy_ref: versioned-policy
  query_ref: immutable-reference
  decision_cutoff: timestamp
  available_at: timestamp
  support: direction-result
  opposition: direction-result
  composition_ref: reference-or-null
  interpretation: favorable | unfavorable | conflict | unrecognized | indeterminate
  recommendation: propose | reject | observe | abstain
  reason_codes: [code]
  residual_refs: [reference]
```

Each direction-result contains nullable score, band (`HIGH | MID | LOW | UNAVAILABLE`), occurrence count, group count, coverage status, localization references and uncertainty flags. An unavailable score is null, never numeric zero.

| Support | Opposition | Interpretation | Default BU-06 recommendation |
|---|---|---|---|
| HIGH | LOW | favorable | propose |
| LOW | HIGH | unfavorable | reject |
| HIGH | HIGH | conflict | abstain and localize |
| LOW | LOW | unrecognized | observe |
| Any MID or UNAVAILABLE | any, unless a prior row applies | indeterminate | abstain or observe |

The last row also covers MID or UNAVAILABLE opposition. A policy MAY define more conservative vetoes. A favorable result only permits further checks; it does not bypass SPEC-004 trigger conditions, SPEC-006 lifecycle or SPEC-007 execution and risk gates. Conflict is not ignorance: both high scores provide a different research signal from both low scores or missing evidence.

## 10. Boolean/Binary compositional evidence

Following the GRMI research direction, multiple CCC calls MAY form a versioned expression. The MVP uses an acyclic typed expression tree with leaf predicates referencing exact CCC, perspective, threshold and coverage policies. Each leaf returns T, F or U (unknown) plus independent conflict flags and provenance.

Use strong Kleene logic: NOT(T)=F, NOT(F)=T, NOT(U)=U; AND is F if any operand is F, T if all are T, otherwise U; OR is T if any operand is T, F if all are F, otherwise U. Empty AND/OR expressions are prohibited in the MVP. NOT of missing evidence is U, not T. Conflict flags remain separately propagated; a required conflicting leaf blocks a favorable recommendation unless a separately validated resolution policy applies. A true veto blocks a proposal; an unknown mandatory veto requires abstention. Short-circuiting MAY reduce cost but MUST NOT skip mandatory veto or conflict checks. Skipped leaves are recorded as not evaluated, not false.

```yaml
EvidenceExpression:
  expression_utn: type-reference
  version: immutable-version
  root: typed-expression-tree
  mandatory_veto_refs: [predicate-reference]
  conflict_policy_ref: versioned-rule
  calling_budget_ref: versioned-budget
  available_at: timestamp
```

Graded aggregation is deferred unless its semantics and calibration are independently specified. Correlated CCC calls MUST NOT be multiplied as independent probabilities. Expression changes are method deltas requiring revalidation.

## 11. Differential localization and active discovery

BU-06 compares matched positive and negative populations using native features, normalization records, differential trees and evidence drilldown. Candidate distinctions MUST record affected populations, retained counterexamples, alternative explanations and uncertainty. BU-05 may propose positive closure, negative localization, contrastive distinctions, structural transfer, opposition reuse and unknown-space probing. All sources (human, LLM, native or hybrid) use the same qualification contract.

```yaml
EvidenceResidual:
  residual_id: immutable-instance-reference
  method_ref: versioned-method-reference
  confidence_ref: reference-or-null
  kind: conflict | coverage | structural | context | subject_intervention | execution | validation
  evidence_refs: [reference]
  competing_explanation_refs: [reference]
  proposed_delta_refs: [reference]
  status: open | investigating | resolved | deferred
  available_at: timestamp
```

Residual categories may overlap; they are hypotheses, not causal findings. Opposition to a long method does not establish a profitable short method. An LLM MAY suggest a distinction but MUST NOT fabricate evidence or authorize qualification.

## 12. BU interfaces and reference algorithm

| Service | Logical owner | Output |
|---|---|---|
| `label_occurrence(impact, contract)` | BU-06 | EvidenceOccurrence or explicit unresolved result |
| `organize_evidence(population, method)` | BU-06 with BU-03 | TwoWaysEvidence and residuals |
| `call_direction(query, role, budget)` | BU-04 | Verified localization and coverage |
| `evaluate_confidence(query, evidence, policy)` | BU-06 | ConfidenceRecord |
| `evaluate_expression(query, expression)` | BU-06 | Truth state, conflict flags, trace |
| `propose_methods(evidence, residuals, budget)` | BU-05 | Candidate Method SOS references |
| `submit_validation(candidate)` | BU-05 / BU-09 to BU-07 | Frozen validation request |

```text
verify versions, scope, partition and recursive availability
if invalid: return explicit invalid result; no proposal
for direction in [support, opposition]:
    call candidates; verify natively; record coverage
    aggregate verified evidence by dependence policy
    if insufficient: set score unavailable
    else: compute score and band
interpret both directions; evaluate mandatory expression checks
record confidence, reasons, provenance and residuals
if conflict or insufficient evidence: localize or probe within budget
if a candidate distinction is proposed: freeze a new candidate version
submit candidate to independent validation; never self-qualify
```

All calls MUST report status (`ok`, `partial`, `deferred`, `invalid`), reason codes and consumed budget. Partial results cannot silently satisfy mandatory evidence checks. BU-08 archives immutable versions; BU-09 owns constrained evolution.

## 13. Residual-driven evolution and dependency governance

CDE deltas MAY change a CCC membership policy, metric perspective, normalization, trigger condition, evidence expression or confidence policy. Each delta MUST identify its parent, affected dependencies, evidence, protected constraints, expected effect, rollback path and validation request. A branch is a candidate, not an active qualified method. Preserve the parent and no-change baseline. Refit dependent structures only on permitted data; invalidate stale confidence/calibration records for the new version. Stop at declared iteration, compute or evidence limits and archive unresolved residuals. Subject intervention evidence may motivate investigation but does not establish identity or intent.

## 14. Conformance requirements

| ID | Requirement | Expected rejection or behavior |
|---|---|---|
| C001 | Exact method, contract and perspective references | Reject mismatched versions |
| C002 | Outcome rules mutually exclusive and exhaustive on resolved domain | Reject ambiguous boundary |
| C003 | Missing/censored outcomes remain unresolved | No fabricated zero return |
| C004 | Four structural roles independently addressable | Missing role explicit |
| C005 | Positive and negative populations independently callable | No one-sided substitution |
| C006 | Neutral/unresolved evidence retained | No population deletion by search filter |
| C007 | Point-in-time feature availability | Reject future feature |
| C008 | Label and fitted artifact availability | Reject future-trained CCC |
| C009 | Held-out partition isolation | Reject discovery access |
| C010 | Native verification before scoring | Reject vector-only match |
| C011 | Coverage and budget recorded per direction | Insufficient coverage unavailable |
| C012 | Dependence groups accounted for | Duplicate slice does not inflate group count |
| C013 | Finite nonnegative weights and valid similarity range | Reject invalid policy/input |
| C014 | Minimum evidence and null semantics | Empty opposition is unavailable |
| C015 | Ordered thresholds and deterministic boundary bands | Reject invalid thresholds |
| C016 | Conflict distinct from ignorance | HIGH/HIGH yields conflict |
| C017 | No uncalibrated probability claim | Score labeled resemblance |
| C018 | Three-valued composition and mandatory veto checks | NOT(U)=U; unknown veto blocks |
| C019 | Traceable candidate distinctions and retained counterexamples | Reject unsupported qualification |
| C020 | Independent validation and immutable evolution | Branch remains candidate; parent preserved |

## 15. Bottom-up conformance fixtures

All fixtures are synthetic and specify expected behavior, not executed test results.

**A — Conflicting evidence (from MI-SESI-007).** Six executable historical occurrences have similarities A=.92, B=.88, C=.90, D=.86, E=.91, F=.87 and net returns +1.2%, +.9%, -1.1%, -.8%, +.1%, -.7%, respectively. Support is strictly above +.5%, opposition strictly below -.5%, otherwise neutral. Assume distinct groups, complete coverage, equal weights and minimum two groups per direction. With high=.85 and low=.40, support=.90 and opposition=.8766667; result conflict, abstain. E stays neutral. This is not qualification.

**B — Local distinction and sparse opposition.** Confirmation strengths A=.80, B=.75, C=.30, D=.35, E=.55, F=.85. A candidate split at >=.70 retains A, B and F. F remains opposition. Under the fixture A minimum of two groups, the new opposition score is unavailable, not zero; no favorable confidence. The split was discovered on these records and requires fresh validation.

**C — Dependence and coverage.** Add a duplicate slice A2 with similarity .92 to A's group. The equal-group support score remains .90 and group count remains two, although raw count becomes three. If the opposition index is incomplete and coverage fails, opposition is unavailable even if some verified neighbors exist. A future-available label is excluded and logged; if required by the frozen snapshot, reject that snapshot for the cutoff.

**D — Compositional evidence.** Pattern=T, confirmation=T, invalidation=U. `pattern AND confirmation AND NOT(invalidation)` evaluates U; abstain. If invalidation=T, result F; reject proposal. If invalidation=F and all mandatory checks pass, result T permits proposal only. If a required leaf carries unresolved conflict, abstain even when an OR expression evaluates T.

## 16. MVP validation and explicit residuals

Start with one instrument, fixed granularity, fixed metric and normalization, simple outcome contract and native search. Compare one-sided matching, conventional supervised classification, static Two-Ways CCC, differential localization, constrained branching and compositional evidence under comparable budgets. Report coverage, false qualification, discovery cost, localization accuracy on synthetic ground truth, branch stability and independent economic performance. See [MI-SESI-009](../papers/MI-SESI-009-Execution-Validation-and-Method-Qualification.md).

Open residuals include sparse opposing populations, dependence estimation, regime drift, score calibration, threshold sensitivity, non-identifiability, encoding omissions and multiple testing. The proposed scoring rule is intentionally simple; its adequacy is a testable question. No empirical advantage or profitability is asserted. Executable schemas, adapters and automated conformance tests remain implementation work.

## 17. Related specifications and relay

- [SPEC-001 — Market Event and Event Sentence](SPEC-001-Market-Event-and-Event-Sentence.md)
- [SPEC-002 — Normalization and Metric Perspective](SPEC-002-Normalization-and-Metric-Perspective.md)
- [SPEC-003 — CCC, Differential Tree and Encoding](SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC-004 — Triggering Pattern and Impact Contract](SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-005 — Two-Ways Triggering Method Learning](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md)
- [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md)
- Related research: [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization).

**Core invariant:** Confidence is a versioned, evidence-bound judgment, not an authorization. Opposition is an independently callable source of falsification and candidate method intelligence.
