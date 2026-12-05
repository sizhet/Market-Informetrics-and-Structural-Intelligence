# SPEC-003 — CCC, Differential Tree and Encoding

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes [MI-SESI-004](../papers/MI-SESI-004-Metric-Distance-and-Structural-Organization.md) and [MI-SESI-005](../papers/MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md). It defines the structural organization responsibilities of BU-03 and the encoding-assisted localization responsibilities of BU-04. It consumes [SPEC-001](SPEC-001-Market-Event-and-Event-Sentence.md) and [SPEC-002](SPEC-002-Normalization-and-Metric-Perspective.md).

The objective is an addressable, evidence-preserving and evolving organization of market structures, not merely clustering or vector retrieval. CCC retains its inherited SI meaning; this specification defines a market adapter, not a replacement definition. MUST, MUST NOT, SHOULD and MAY denote requirements, prohibitions, recommendations and optional capabilities in this proposed contract. YAML records below are logical schemas, not executable schemas.

## 2. Common invariants and identity

All objects MUST retain immutable versioned references, typed metrics, evidence lineage, availability timestamps and decision cutoffs under SPEC-001. Every fitted policy MUST declare its fit cutoff, training evidence and availability. Native observations and SPEC-002 comparison records remain authoritative. Vector coordinates, cluster labels and index positions MUST NOT serve as object identities.

Structural qualification, encoding-policy qualification and trading-method qualification are separate scopes. An accepted structural call is not a trading recommendation. A qualified encoding policy is qualified only for its declared retrieval task and validation regime.

## 3. Native relations and candidate population construction

BU-03 MUST consume SPEC-002 ComparisonResult records, including perspective, component scores, correspondence, objective score, coverage, residuals and status. Only admissible comparisons may enter admissible-neighbor ranking. The perspective MUST identify the exact score field and threshold rule used. Directional comparisons MUST preserve query/reference order; symmetrization requires a separately versioned rule.

```yaml
PopulationConstruction:
  construction_id: immutable-instance-reference
  method_ref: versioned-construction-policy
  perspective_ref: versioned-metric-perspective
  input_population_ref: immutable-snapshot
  comparison_refs: [reference]
  grouping_rule: single_linkage | diameter_bounded | other_declared
  threshold_rule_ref: versioned-reference
  candidate_population_refs: [reference]
  unassigned_refs: [reference]
  unresolved_relation_refs: [reference]
  decision_cutoff: timestamp
  available_at: timestamp
  residual_refs: [reference]
```

Missing comparisons are unknown, not zero distance. Neighborhood membership MUST NOT be assumed transitive. A diameter-bounded population MUST satisfy the declared bound for every required pair; incomplete comparisons require deferral or explicit incomplete status. For directed relations the rule MUST specify whether one or both directions are required. Single-linkage connectivity alone does not establish a CCC common structure.

## 4. CCC organization contract

```yaml
CCCOrganization:
  ccc_utn: structural-type-reference
  version: immutable-version
  perspective_ref: versioned-metric-perspective
  scope_ref: versioned-scope
  construction_ref: population-construction-reference
  member_refs: [immutable-object-reference]
  shared_relation_refs: [structural-relation-reference]
  native_comparison_refs: [reference]
  permitted_variation_refs: [constraint-reference]
  protected_distinction_refs: [constraint-reference]
  representative_refs: [reference]
  exception_refs: [reference]
  counterexample_refs: [reference]
  unresolved_refs: [reference]
  evidence_refs: [reference]
  residual_refs: [reference]
  parent_refs: [versioned-reference]
  related_refs: [versioned-reference]
  branch_refs: [versioned-reference]
  validation_refs: [reference]
  available_at: timestamp
  lifecycle_state: candidate | under_validation | qualified | suspended | retired
```

The common structural relations MUST be inspectable and linked to native evidence. A representative MAY be a medoid, prototype set or descriptor; it MUST NOT replace the members or their exceptions. Membership can overlap across CCCs and perspectives. A candidate lacking sufficient evidence for its shared relations MUST remain candidate or unresolved. Qualification MUST state the structural scope and MUST NOT imply causal equivalence or positive return.

## 5. Differential Tree contract

```yaml
DifferentialTree:
  tree_utn: structural-type-reference
  version: immutable-version
  root_ref: node-reference
  perspective_ref: versioned-reference
  scope_ref: versioned-scope
  node_refs: [versioned-node-reference]
  routing_policy_ref: versioned-reference
  available_at: timestamp
DifferentialNode:
  node_utn: structural-type-reference
  version: immutable-version
  parent_ref: node-reference-or-null
  child_refs: [node-reference]
  perspective_ref: versioned-reference
  membership_rule_ref: versioned-reference
  differentiating_feature_refs: [reference]
  ccc_refs: [reference]
  member_refs: [reference]
  others_ref: node-or-population-reference-or-null
  cross_perspective_refs: [reference]
  evidence_refs: [reference]
  residual_refs: [reference]
  lifecycle_state: candidate | under_validation | qualified | suspended | retired
```

Within a tree snapshot, the root has no parent, every other node has one parent, all nodes are reachable, and parent-child edges are acyclic. Child membership MUST respect parent scope. Routing MUST declare whether siblings are exclusive or overlapping and how ties and unknowns are handled. OTHERS retains eligible but unclassified objects; insufficient evidence MUST be distinguishable from a known exception. Cross-perspective links are not parent-child edges. Traversal MUST use visited-state tracking and bounded budgets.

## 6. Node Intelligence, Link Intelligence and Trajectory Channels

```yaml
NodeIntelligence:
  node_ref: versioned-node-or-CCC-reference
  policy_ref: versioned-reference
  supported_perspective_refs: [reference]
  representative_refs: [reference]
  local_comparison_policy_ref: versioned-reference
  coverage_ref: reference
  known_exception_refs: [reference]
  calling_rule_ref: versioned-reference
  evidence_refs: [reference]
  residual_refs: [reference]
LinkIntelligence:
  link_id: immutable-instance-reference
  source_ref: versioned-object-reference
  target_ref: versioned-object-reference
  relation_type: native_similarity | differentiation | transfer_candidate | trigger_impact | other_declared
  perspective_ref: versioned-reference
  direction: directed | symmetric
  native_comparison_ref: reference-or-null
  encoded_relation_ref: reference-or-null
  evidence_refs: [reference]
  residual_refs: [reference]
  available_at: timestamp
```

Node Intelligence governs local routing, supported views, evidence and exceptions. Link Intelligence preserves relations that a single Euclidean vector may not express, including direction and functional distinctions. Neither requires a trained model at every node. Missing relation evidence MUST remain unknown. Transfer and trigger-impact links are hypotheses until independently validated for their declared purpose.

Trajectory Channels retain member trajectories, horizons, native duration and amplitude, branch references, dispersion, missing outcomes and evidence lineage. BU-03 organizes these populations; BU-05 proposes trigger-impact associations; BU-07 evaluates them independently. Future impact trajectories MUST NOT enter online recognition features.

## 7. Encoding policy and encoded object contracts

```yaml
EncodingPolicy:
  policy_utn: callable-type-reference
  version: immutable-version
  perspective_ref: versioned-reference
  native_score_field: declared-comparison-score
  scale_rule_ref: versioned-reference
  target_types: [declared-object-type]
  dimension: positive-integer
  objective_ref: versioned-reference
  fit_population_ref: immutable-snapshot
  fit_cutoff: timestamp-or-null
  available_at: timestamp
  query_mapping_ref: versioned-reference
  domain_check_ref: versioned-reference
  validation_refs: [reference]
  lifecycle_state: candidate | under_validation | qualified | suspended | retired
EncodedObject:
  encoding_id: immutable-instance-reference
  target_ref: versioned-native-object-reference
  policy_ref: versioned-encoding-policy
  representative_role: direct | medoid | prototype | descriptor
  coordinates: finite-numeric-vector
  member_coverage_ref: reference-or-null
  native_snapshot_ref: immutable-snapshot
  available_at: timestamp
  residual_refs: [reference]
```

Eligible targets include Event Words, Concepts, Event Sentences, CCCs, Differential Tree Nodes and Trajectory Channels. Coordinates MUST match declared dimension and be finite. Comparisons across incompatible encoders or perspectives MUST NOT be performed without a validated mapping. Multiple prototypes MAY represent one CCC; the call trace MUST preserve which prototype produced each candidate and deduplicate native IDs before verification.

For an initial symmetric baseline, minimize weighted stress over observed eligible pairs: L = sum(w_ij (||z_i-z_j|| - d_P(i,j))^2) / sum(w_ij). Weights are nonnegative with positive total. Missing pairs are excluded. Directional native relations cannot generally be represented exactly by symmetric Euclidean distances; retain directed link evidence and declare any approximation or symmetrization. Fit and dimension selection use development data only. Classical multidimensional scaling and exact vector scanning are baseline candidates, not mandatory production algorithms.

## 8. Index snapshot and Calling Policy

```yaml
CallingPolicy:
  policy_utn: callable-type-reference
  version: immutable-version
  encoder_ref: versioned-reference
  routing_rule_ref: versioned-reference
  initial_k: positive-integer
  max_native_comparisons: nonnegative-integer
  max_route_steps: nonnegative-integer
  expansion_rule_ref: versioned-reference
  fallback_rule_ref: versioned-reference
  audit_rule_ref: versioned-reference
  tie_break_rule_ref: versioned-reference
  available_at: timestamp
IndexSnapshot:
  index_id: immutable-instance-reference
  encoder_ref: versioned-reference
  native_snapshot_ref: immutable-snapshot
  encoding_refs: [reference]
  index_algorithm_ref: versioned-reference
  build_cutoff: timestamp
  available_at: timestamp
  coverage_ref: reference
```

The index is derived and rebuildable. Native version mismatch MUST invalidate the affected entry for the requested snapshot. Exact vector search is the first retrieval baseline; approximate indexing MUST be evaluated for additional recall loss. Candidate budgets include expansion and fallback, and all costs MUST be recorded. Unsupported queries MUST invoke declared native fallback or return explicit unknown/unsupported status.

## 9. Two-Phase Localization contract

Phase I maps an eligible query under a frozen encoder, then calls a bounded candidate set using vector distance, node routing, authorized perspectives or prototype references. Phase II resolves each candidate to native evidence and applies SPEC-002 comparison, protected-feature checks and temporal eligibility.

```yaml
LocalizationResult:
  call_id: immutable-instance-reference
  query_ref: versioned-object-reference
  perspective_ref: versioned-reference
  calling_policy_ref: versioned-reference
  index_ref: reference-or-null
  native_snapshot_ref: immutable-snapshot
  decision_cutoff: timestamp
  mode: historical_discovery | point_in_time_recognition
  candidate_trace_refs: [reference]
  verification_records:
    - candidate_ref: versioned-reference
      comparison_ref: reference-or-null
      decision: ACCEPTED | REJECTED | CONFLICT | UNKNOWN | NOT_COMPARABLE
      reason_codes: [code]
      evidence_refs: [reference]
      residual_refs: [reference]
  fallback_status: not_needed | executed | unavailable | budget_exhausted
  coverage_status: exhaustive | audited_estimate | unknown
  native_comparison_count: nonnegative-integer
  residual_refs: [reference]
  available_at: timestamp
```

ACCEPTED requires admissible native comparison, threshold satisfaction, protected-feature compliance and sufficient evidence. REJECTED denotes a known failure; CONFLICT denotes incompatible relevant evidence; UNKNOWN denotes insufficient evidence or incomplete search; NOT_COMPARABLE denotes incompatible contracts or invalid comparison domain. SPEC-002 deferred results MUST NOT become accepted. No accepted candidate under incomplete coverage is not proof of an empty native neighborhood. An exhaustive claim requires all eligible objects to be resolved with no outstanding unknowns or conflicts. Audited estimates MUST state the sampling method and uncertainty.

## 10. Encoding residual and coverage contract

For comparable pairs on a declared common scale, r_ij = ||z_i-z_j|| - d_P(i,j). Negative values indicate compression; positive values indicate expansion. A residual alone does not prove a retrieval failure.

```yaml
EncodingResidual:
  residual_id: immutable-instance-reference
  source_ref: call-or-encoding-or-comparison-reference
  kind: compression | expansion | false_neighbor | missed_neighbor | prototype_folding | perspective_conflict | stale_encoding | unsupported_query | other
  affected_refs: [reference]
  native_score: number-or-null
  encoded_score: number-or-null
  signed_residual: number-or-null
  evidence_refs: [reference]
  explanation_status: observed | hypothesized | unresolved
  disposition: retained | investigation_candidate | rejected | deferred
```

False neighbors require native rejection under the declared calling criterion; missed neighbors require an independent native audit or known synthetic reference set. Unknown candidates MUST NOT be counted as confirmed false neighbors. Report candidate precision/recall, verified precision/recall, protected-feature violations, coverage by rare branch, distortion and computational cost separately. Empty denominators are undefined, not perfect scores. Audit sampling and exact native reference sets MUST be distinguished.

## 11. Temporal evidence and snapshot governance

Every transitive input, including native member evidence, normalization policy, fitted encoder, prototype, routing rule and index snapshot, MUST satisfy SPEC-001 availability at the decision cutoff. Historical reconstruction MUST NOT be passed off as a point-in-time call. Outcome-labeled CCCs may support historical discovery, but unavailable outcomes MUST NOT enter online features, membership decisions or query routing. A revised index built with later information cannot replace an earlier snapshot in replay. Development, audit and independent qualification populations MUST remain separated according to SPEC-007.

## 12. BU-03 and BU-04 interfaces

| Operation | Input | Output |
|---|---|---|
| BU-03 Compare | Sentence refs, perspective, cutoff | SPEC-002 ComparisonResult |
| BU-03 Organize | Native snapshot, construction policy | Candidate populations, CCCs, residuals |
| BU-03 Route | Query, tree snapshot, budget | Node calls, OTHERS and unresolved trace |
| BU-04 Fit | Development snapshot, encoding policy | Candidate encoder and validation requirements |
| BU-04 Index | Frozen encoder, eligible native snapshot | IndexSnapshot and coverage |
| BU-04 Localize | Query, cutoff, snapshots, calling policy | LocalizationResult |
| BU-04 Audit | Frozen call trace, independent native reference | Coverage and residual records |
| BU-09 ProposeDelta | Localized residual, dependency graph | Candidate revision and rollback plan |

BU-05 receives verified structural candidates, BU-06 receives conflicts and counterevidence, BU-07 independently qualifies methods, and BU-09 coordinates evolution. No BU may silently promote its own candidate to qualified trading status.

## 13. Reference algorithm

```text
Organize(snapshot, perspective, construction_policy):
  check evidence availability and version compatibility
  compare eligible objects under bounded native comparison policy
  construct candidate populations; retain unknown relations
  test proposed shared relations and protected distinctions
  create candidate CCC records and differential-tree views
  retain OTHERS, exceptions and evidence lineage
  return immutable organization snapshot

Localize(query, cutoff, perspective, index, policy):
  validate cutoff, versions, query domain and budget
  if encoding eligible: map query and call ranked candidates
  else: invoke declared native fallback or return UNKNOWN
  deduplicate candidate IDs; preserve all routing traces
  verify each candidate against native evidence within budget
  expand or audit according to frozen coverage policy
  retain rejection, conflict, unknown and missed-call evidence
  return decisions, coverage status, costs and residuals
```

Exact native scanning is the MVP reference. For N objects, exhaustive pair construction can require O(N²) comparisons; an exact vector query costs O(Nd) for dimension d, plus native verification of K unique candidates. These counts exclude fitting, alignment complexity, index maintenance and audits. No speedup is assumed without measurement.

## 14. Residual-driven CDE and dependency governance

Localize the residual before selecting a Delta. Candidate responses include adding a prototype, revising local routing, expanding K, changing an encoder, refining a metric perspective or branching a CCC. Encoding disagreement alone MUST NOT authorize a structural split. A proposed split requires native evidence of a meaningful distinction. A merge requires evidence that protected distinctions remain intact.

Each Delta MUST identify parent version, affected objects, rationale, supporting and opposing evidence, affected downstream dependencies, validation plan and rollback reference. Preserve the old snapshot; build a candidate snapshot; run conformance and independent task validation before activation. Rollback restores a coherent compatible snapshot, not isolated coordinates. Suspended or retired objects remain available for historical replay and potential transfer but not active calling unless explicitly authorized by a qualified policy.

## 15. Bottom-Up conformance fixtures

### A — Non-transitive neighborhoods (MI-SESI-004)

Use A=(100,110,105), B=(200,220,210), C=(100,110,102), D=(100,105,110), with durations 10,12,10,10 minutes. Normalize by subtracting first value and dividing by range. D = 0.8 mean absolute normalized difference + 0.2 min(1, duration difference/10).

| Pair | Expected D |
|---|---:|
| A–B | 0.0400 |
| A–C | 0.0800 |
| A–D | 0.2667 |
| B–C | 0.1200 |
| B–D | 0.3067 |
| C–D | 0.3467 |

At threshold 0.10, single-linkage connects A,B,C; a diameter-bounded group cannot contain all three. D remains separate. No impact labels are supplied, so no trading qualification follows.

### B — False and missed calls (MI-SESI-005)

Query coordinate 0; native threshold 0.30; all pairs comparable and no protected-feature failures.

| Candidate | Vector distance | Native distance | Residual |
|---|---:|---:|---:|
| A | 0.10 | 0.80 | -0.70 |
| B | 0.20 | 0.20 | 0.00 |
| C | 0.45 | 0.25 | +0.20 |
| D | 0.90 | 0.90 | 0.00 |

Native reference set {B,C}. K=2 calls A,B and accepts B: candidate precision and recall 0.5; verified precision 1, recall 0.5. K=3 calls A,B,C and accepts B,C: candidate precision 2/3, recall 1; verified precision and recall 1. Mean absolute residual 0.225. Native comparison counts 2 and 3 versus 4 for exhaustive search, excluding audit and fitting overhead. Without the reference audit, missed C is not known to the caller.

### C — Governance and protected distinctions

Use fixture B but mark B as violating a protected feature: B MUST be rejected despite native score 0.20. Mark C's evidence available after the query cutoff: C MUST be excluded from the eligible online population. Change A's native version without rebuilding its index entry: A MUST NOT be accepted through the stale entry. If remaining coverage is incomplete, return unknown coverage, not a proven empty neighborhood. These are independent synthetic modifications, not empirical findings.

## 16. Conformance requirements

| ID | Requirement | Expected test |
|---|---|---|
| C001 | Immutable identity and lineage | Resolve exact native revision; reject ambiguous ref |
| C002 | Perspective compatibility | Reject incompatible comparison or encoder |
| C003 | Missing relations remain unknown | Missing pair cannot become zero |
| C004 | Non-transitive neighborhoods | Fixture A distinguishes grouping rules |
| C005 | CCC shared relations inspectable | Centroid-only record fails contract |
| C006 | Protected distinctions retained | Fixture C rejects protected-feature violation |
| C007 | Tree integrity | Reject cycle, orphan or multiple parents |
| C008 | OTHERS and unresolved retention | Unclassified object remains addressable |
| C009 | Directional link preservation | Reverse link not inferred automatically |
| C010 | Encoding dimension and finiteness | Reject invalid vector |
| C011 | Frozen out-of-sample mapping | Query cannot refit encoder silently |
| C012 | Snapshot freshness | Fixture C detects stale native revision |
| C013 | Native verification mandatory | Vector-only match cannot be ACCEPTED |
| C014 | Coverage distinction | Incomplete empty result remains unknown |
| C015 | False/missed call accounting | Fixture B reproduces precision and recall |
| C016 | Budget and deduplication | Unique verification count stays within limit |
| C017 | Temporal eligibility | Fixture C excludes unavailable evidence |
| C018 | Scoped qualification | Structural match cannot qualify trading method |
| C019 | Controlled evolution | Candidate Delta cannot overwrite parent snapshot |
| C020 | Reproducible rollback | Restore compatible versions and calling trace |

All applicable requirements MUST pass before the corresponding runtime capability is enabled. Tests are proposed acceptance criteria; no implementation or executed test suite is claimed.

## 17. MVP boundaries, validation and Relay

MVP-0 establishes native comparisons and replay. MVP-1 adds candidate CCCs, differential trees and native organization. MVP-2 connects structural evidence to growing method intelligence. MVP-3 introduces frozen encoding, exact vector retrieval, native verification and coverage audits. MVP-4 investigates multi-perspective calling, incremental encoding and context/subject-aware branches. Each stage requires its own conformance and independent evaluation.

Compare native exhaustive retrieval, tree-assisted native retrieval, vector-only diagnostic retrieval, two-phase retrieval and residual-driven variants under matched evidence and budgets. Vector-only retrieval is an experimental baseline, not an authorized qualification path. Evaluate local recall, rare-branch coverage, native verification cost, total compute, update cost and downstream method discovery. Falsify the proposed advantage if encoding overhead outweighs savings or protected distinctions and coverage deteriorate beyond predeclared tolerances.

Open residuals include CCC construction semantics across perspectives, directional embedding distortion, prototype coverage, incremental stability, scalable native audits and the optimal division of intelligence among vectors, nodes and links. These are research openings, not established capabilities.

**Related repository assets (planned where not yet generated):**

- [SPEC-004 — Triggering Pattern and Impact Contract](SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-007 — Execution and Independent Validation](SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-003 — Pattern CCC and Two-Phase Search](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

![Native structural organization](../figures/Fig-004-Metric-CCC-and-Differential-Tree-Organization.png)

![Encoding and two-phase localization](../figures/Fig-005-Encoding-and-Two-Phase-Localization.png)

*Figures 4 and 5 are planned architectural illustrations, not empirical results.*

**Closing principle:** Euclidean encoding accelerates the calling of structural intelligence; native relations and evidence determine the admissibility of the call. Both the organization and the calling method remain subject to independent falsification and controlled evolution.
