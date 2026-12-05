# SPEC-002 — Normalization and Metric Perspective

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes [MI-SESI-003](../papers/MI-SESI-003-XY-Normalization-and-Structural-Alignment.md) and [MI-SESI-004](../papers/MI-SESI-004-Metric-Distance-and-Structural-Organization.md). It defines the normalization and native comparison service of BU-03, consuming the Event and Event Sentence contracts of [SPEC-001](SPEC-001-Market-Event-and-Event-Sentence.md).

Normalization is a candidate source of front-loaded intelligence: it determines which differences may be removed, which must survive, and which require investigation. A Metric Perspective determines how remaining differences are compared. Neither operation establishes trading validity. The proposed contracts support fixed policies first and independently validated policy evolution later.

MUST, MUST NOT, SHOULD and MAY denote requirements, prohibitions, recommendations and optional capabilities within this proposed specification. Passing conformance tests is not evidence of predictive value.

## 2. Common conventions and invariants

Identity, immutable revisions, typed metrics, evidence lineage, UTC timestamps, availability and replay semantics follow SPEC-001. A versioned reference MUST resolve to one immutable revision. Every operation MUST declare its decision cutoff, mode (historical discovery or point-in-time recognition), and input policy versions.

The native sentence, transformed view, correspondence, action record, comparison result and residual record are separate addressable objects. A transformed view MUST NOT overwrite native evidence. Noninvertible transformations are allowed only if declared and the native evidence remains accessible. Missing values MUST NOT become measured zero. A protected-feature failure MUST NOT be hidden by a low scalar distance.

## 3. Normalization Action contract

Each action is a callable candidate method, not merely a numerical function. The following YAML is a logical schema, not executable validation code.

```yaml
NormalizationAction:
  action_utn: callable-type-reference
  version: immutable-version
  library_code: NA-001
  input_contract: versioned-contract-reference
  output_contract: versioned-contract-reference
  algorithm_ref: deterministic-definition-reference
  axis_scope: X | Y | XY | multi_view
  parameter_schema: typed-parameters-and-bounds
  preconditions: [predicate-reference]
  protected_features: [feature-constraint-reference]
  permitted_distortions: [constraint-reference]
  correspondence_rule_ref: versioned-reference
  cost_rule_ref: versioned-reference
  loss_rule_ref: versioned-reference
  missing_data_rule: reject | defer | declared-treatment
  inverse_kind: exact | partial | none
  fit_cutoff: timestamp-or-null
  available_at: timestamp
  lifecycle_state: candidate | under_validation | qualified | suspended | retired
  evidence_refs: [reference]
  residual_refs: [reference]
  parent_refs: [versioned-reference]
```

Parameter units, admissible domains, numerical precision and deterministic tie-breaking MUST be declared. A fitted action MUST retain training evidence and fit cutoff. An action with no fitted parameters MAY use a null fit cutoff, but its version and availability remain mandatory. Qualification is scoped to the declared representation, purpose and validation regime.

## 4. Candidate Normalization Action Library

The following codes preserve the action vocabulary in MI-SESI-003. Codes identify action families, not qualified algorithms.

| Code | Action | Minimum contract and safeguard |
|---|---|---|
| NA-001 | Origin Alignment | Record reference origin; preserve native timestamps and levels. |
| NA-002 | Global X Scaling | Positive scale; retain elapsed duration and clock definition. |
| NA-003 | Landmark Alignment | Explicit landmark identities, unmatched landmarks and order constraints. |
| NA-004 | Bounded Local Warping | Monotone correspondence, declared warp and slope bounds, unmatched coverage. |
| NA-005 | Relative Y Scaling | Declare denominator and units; reject zero or invalid denominator. |
| NA-006 | Volatility Scaling | Declare estimator, eligible fit window and variance floor or rejection rule. |
| NA-007 | Local Slope Preservation | Enforce native or transformed slope constraints as explicitly declared. |
| NA-008 | Multi-Perspective Normalization | Return separately identified views; do not silently pool their distances. |
| NA-009 | Residual-Preserving Normalization | Attach loss and distortion records to every transformed view. |
| NA-010 | Joint XY Normalization | Enforce coupled rate, duration and dynamic constraints. |

NA-007 and NA-009 may act as constraints or wrappers rather than coordinate transformations. NA-008 may produce a collection of views. The MVP MUST implement only a declared subset; unsupported actions return an explicit status rather than an approximate substitute.

## 5. Normalization Policy and Calling Path

```yaml
NormalizationPolicy:
  policy_utn: callable-type-reference
  version: immutable-version
  scope_ref: global-or-node-or-CCC-reference
  parent_policy_ref: versioned-reference-or-null
  purpose: shape_retrieval | functional_comparison | other_declared
  clock_ref: versioned-clock-and-calendar
  granularity_ref: versioned-perspective
  action_path:
    - action_ref: versioned-action-reference
      parameters: typed-parameter-map
  protected_feature_refs: [constraint-reference]
  alignment_budget: {max_candidates: integer, max_steps: integer}
  fit_cutoff: timestamp-or-null
  available_at: timestamp
  lifecycle_state: candidate | under_validation | qualified | suspended | retired
  validation_refs: [reference]
  residual_refs: [reference]
```

Actions execute in declared order; composition is not assumed commutative. The policy MUST check compatibility of adjacent contracts and record actual parameters, including query-dependent choices. Search over alternative action paths MUST use a finite budget and a deterministic tie rule. If the budget is exhausted, return the best admissible result found with a search-incomplete flag; do not claim global optimality.

A node or CCC MAY inherit a parent policy. A local override MUST explicitly identify the changed fields, reason, affected population and validation scope. Inheritance does not automatically confer qualification. Cross-policy comparisons require a common declared perspective or a separately validated bridge.

## 6. X, Y and coupled control planes

X alignment MUST declare clock (physical, trading, event or other), origin, scale, landmark correspondence and allowable warping. Trading-session gaps MUST NOT be silently treated as ordinary elapsed trading time. For local warping, mappings MUST preserve event order unless a separate explicitly non-temporal comparison is declared. Insertions, deletions and unmatched landmarks are recorded, not erased.

Y alignment MUST declare units, baseline, denominator, scaling convention and treatment of missing or constant values. Relative return, log return, range scaling, z-score and volatility scaling are distinct actions or parameterized variants. Log transforms require positive inputs. Zero-range and zero-variance cases MUST use a predeclared rejection or explicit constant-series policy; arbitrary epsilon substitution is prohibited.

For affine transformations x' = ax(x − x0), y' = ay(y − y0), with ax and ay positive, the transformed slope equals (ay/ax) times the native slope. The XY coupling plane MUST check any protected duration, native rate, slope, acceleration, amplitude or event-order constraints. Nonlinear transformations require local checks appropriate to their correspondence and derivatives; a derivative MUST NOT be fabricated across a discontinuity.

A protected feature contract records feature UTN, native or transformed domain, units, evaluation rule, threshold or tolerance, hard/soft classification and missingness behavior. Hard violations make the result inadmissible. Soft violations enter a declared residual and penalty. Unknown hard constraints defer the comparison unless a predeclared conservative rejection applies.

## 7. Transformed View and action execution record

```yaml
NormalizedView:
  view_id: immutable-instance-reference
  sentence_ref: immutable-event-sentence-reference
  policy_ref: versioned-normalization-policy
  decision_cutoff: timestamp
  available_at: timestamp
  mode: historical_discovery | point_in_time_recognition
  coordinates: typed-coordinate-sequence
  correspondence_ref: immutable-mapping-reference
  native_feature_snapshot: typed-metric-map
  action_records: [immutable-action-execution-reference]
  protected_feature_results: [constraint-result-reference]
  residual_refs: [reference]
  evidence_refs: [reference]
  status: admissible | rejected | deferred | invalid
```

Each action execution record MUST include input and output references, action version, actual parameters, correspondence changes, native evidence lineage, cost components, loss components, status and reason codes. A correspondence MUST identify matched landmarks or events, unmatched elements and coverage. Interpolated values MUST be marked as derived, with interpolation rule and evidence references.

Availability is no earlier than the latest availability of transitive inputs, required confirmation and eligible policy revisions, plus any actual processing delay relevant to the declared execution model. A rejected or deferred view may be archived for research but MUST NOT be silently returned as an admissible match.

## 8. Normalization cost and residual contract

Transformation cost C measures the declared effort or magnitude of alignment, not necessarily computational runtime. Information-loss penalty R measures declared distortion or loss. Both MUST be nonnegative and scaled consistently with the comparison objective. Runtime and resource consumption are recorded separately. A policy MUST declare whether cost is per action, path-level or both, and avoid accidental double counting.

```yaml
NormalizationResidual:
  residual_id: immutable-instance-reference
  source_ref: view-or-action-or-comparison-reference
  kind: timing | amplitude | slope | unmatched | missing | protected_feature | mechanism_unknown | other
  affected_refs: [event-or-landmark-or-feature-reference]
  native_value: typed-value-or-null
  transformed_value: typed-value-or-null
  magnitude: typed-value-or-null
  severity: hard | soft | informational
  evidence_refs: [reference]
  explanation_status: observed | hypothesized | unresolved
  disposition: retained | rejected | deferred | investigation_candidate
```

Unknown mechanism differences are not numeric zero-loss evidence. The scalar R MUST NOT replace the residual vector. Normalization residuals remain distinct from encoding residuals (SPEC-003) and outcome or subject-intervention residuals (SPEC-008). A residual may reference multiple candidate explanations without asserting causality.

## 9. Metric Perspective contract

```yaml
MetricPerspective:
  perspective_utn: callable-type-reference
  version: immutable-version
  domain_contract_ref: versioned-reference
  normalization_policy_ref: versioned-reference
  correspondence_rule_ref: versioned-reference
  components:
    - component_id: d_y
      definition_ref: versioned-reference
      weight: 0.8
      scale_ref: versioned-reference
      missing_rule: reject
  direction: query_to_reference | symmetric
  metric_claim: dissimilarity | proven_metric
  metric_proof_ref: reference-or-null
  lambda_cost: nonnegative-number
  gamma_loss: nonnegative-number
  threshold_rule_ref: versioned-reference
  fit_cutoff: timestamp-or-null
  available_at: timestamp
  validation_refs: [reference]
  lifecycle_state: candidate | under_validation | qualified | suspended | retired
```

The candidate composite from MI-SESI-004 is:

`D_P(A,B) = w_y d_y + w_x d_x + w_s d_s + w_e d_e + w_r d_r`

| Component | Meaning | Candidate baseline |
|---|---|---|
| d_y | Value/amplitude mismatch | Mean absolute aligned value difference |
| d_x | Timing/duration mismatch | Scaled absolute native duration difference |
| d_s | Slope/rate mismatch | Scaled difference of corresponding local rates |
| d_e | Event sequence mismatch | Declared edit cost with insertion/deletion/substitution |
| d_r | Structural relation mismatch | Declared relation disagreement cost |

Active weights MUST be finite, nonnegative and sum to one within declared numerical tolerance. Omitted components have zero weight and are explicitly recorded as inactive. Missing active components MUST trigger rejection, deferral or a separately declared missingness policy. Silent weight renormalization is prohibited. Component scales and any clipping MUST be versioned; clipping may remove distinctions and must be documented.

The default is dissimilarity, not a mathematical metric. A proven_metric claim requires justification of nonnegativity, identity of indiscernibles, symmetry and triangle inequality on the exact declared domain. A symmetric score alone is insufficient. A retrieval algorithm relying on metric axioms MUST reject incompatible perspectives or use a safe alternative. Neighborhood membership is not transitive equivalence.

## 10. Alignment objective and comparison result

For admissible candidate transformations, use the proposed objective:

`J_P(A,B; theta) = D_P(N_theta(A), B) + lambda C(theta) + gamma R(theta)`

Here B denotes the declared reference view; if both inputs are normalized, the policy MUST explicitly define both transformations and account for their costs and losses. Minimize over the finite admissible candidate set in the MVP. Hard constraints take precedence over minimization. The result MUST distinguish raw/native features, normalized mismatch, cost, loss and final score. Directional results MUST retain query/reference roles.

```yaml
ComparisonResult:
  comparison_id: immutable-instance-reference
  query_ref: reference
  reference_ref: reference
  perspective_ref: versioned-reference
  view_refs: [reference]
  correspondence_ref: reference-or-null
  component_scores: typed-score-map
  shape_distance: number-or-null
  transformation_cost: number-or-null
  loss_penalty: number-or-null
  objective_score: number-or-null
  coverage: number-or-null
  residual_refs: [reference]
  decision_cutoff: timestamp
  search_complete: boolean
  status: admissible | rejected | deferred | invalid
  reason_codes: [code]
```

A score threshold is a calling rule, not a trading confidence or a qualification gate. A rejected comparison may retain diagnostic scores, but MUST be excluded from admissible candidate ranking. No comparable data is not a perfect match.

## 11. Temporal evidence boundary

For point-in-time recognition at cutoff t, every transitive evidence input and applicable policy MUST be eligible at t under SPEC-001. This includes landmark confirmation, fitted scales, volatility estimates, correspondence, normalization policy selection and metric weights. A completed sentence's eventual duration MUST NOT normalize an earlier prefix. A retrospective view may use completed duration only in historical discovery or after completion becomes available.

Future outcomes may label historical training populations but MUST NOT enter online recognition features or held-out policy fitting. Historical discovery and online views have distinct identity and lineage. Chronological partitioning, overlap purging and embargo where appropriate MUST be specified by the independent validation contract (SPEC-007). Repeated optimization against a held-out set invalidates its independence; subsequent qualification requires fresh evidence.

## 12. BU-03 service interfaces and reference algorithm

| Operation | Input | Output |
|---|---|---|
| normalize | sentence, policy, cutoff, mode | NormalizedView and action records |
| compare | query, reference, perspective, cutoff, mode | ComparisonResult |
| evaluate_constraints | native features, view, constraint set | individual results and admissibility |
| sensitivity_probe | fixture, policy family, experiment contract | sensitivity report and residuals |
| propose_policy_delta | policy, localized residuals, budget | candidate revision and dependency impact |

```text
compare(A, B, P, cutoff, mode):
    validate identity, domain, policy versions and evidence eligibility
    if invalid: return INVALID or DEFERRED with reasons
    construct eligible reference view under P
    enumerate bounded candidate action paths for query
    for each path:
        construct view and correspondence; retain native evidence
        evaluate hard constraints and coverage
        if inadmissible: archive diagnostic result; continue
        compute active components under declared scales
        if required component unavailable: apply declared missing rule
        compute C, R and J; retain full residual vector
        retain admissible candidate and deterministic ranking key
    if no admissible candidate: return REJECTED or DEFERRED with reasons
    return best admissible result with search completeness and lineage
```

BU-01/02 provide eligible Event Sentences. BU-03 owns normalization and native comparison; BU-04 consumes versioned native comparisons for encoding and native verification. BU-05/06 use admissible comparisons for proposals and evidence calling, not qualification. BU-07 independently validates frozen policies and methods. BU-08 archives policy identity and lineage; BU-09 proposes constrained evolution. LLMs MAY propose actions or explain residuals but MUST NOT bypass deterministic checks.

## 13. XYNSI sensitivity experiment contract

The laboratory uses synthetic fixtures with declared structure-preserving and structure-changing perturbations. Labels express experimental assumptions, not market truth. Each experiment MUST freeze fixture generator, seed, perturbation ranges, reference labels, policy versions, comparison budget, train/validation partition and evaluation measures.

Test X offset/scale/warp, Y offset/scale, coupled slope/rate, noise/sampling, landmark insertion/deletion and event mutation. Start with one-factor sweeps; then test interactions and randomized replicates. Record false acceptance, false rejection, coverage, residual localization, transformation cost, runtime and robust parameter regions. A robust region is a declared contiguous or otherwise characterized set satisfying predeclared tolerances across perturbations; it is not merely the best observed point.

Compare no normalization, fixed normalization and candidate adaptive normalization against simple and stronger comparison algorithms under matched data and resource budgets. Report interactions and uncertainty rather than assigning a fixed percentage of intelligence to normalization. Synthetic success does not establish market performance. See [EX-002](../examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md) and [EXT-001](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md).

## 14. Policy evolution and dependency governance

A normalization or metric residual MAY initiate a CDE proposal: localize the affected action, parameter, feature or perspective; compare competing explanations; propose a bounded delta; record parent version, changed fields, expected benefit, opposing evidence and affected dependencies. The parent remains immutable. Candidate branches MUST NOT inherit qualified status automatically.

Changes to normalization, correspondence, component scales or weights may invalidate CCC membership, differential-tree organization, encoding indexes and downstream trading methods. The dependency graph MUST identify affected artifacts and mark them stale or pending revalidation before reuse. Rollback restores an eligible prior version, not a rewritten history. Simultaneous CCC and policy optimization requires bounded iterations, independent evidence and explicit stopping conditions. Unresolved residuals remain archived rather than forcing a merge or split.

## 15. Bottom-Up conformance fixtures

### Fixture A — same normalized shape, different native dynamics

Reproduce MI-SESI-003 using synthetic completed sentences:

| Landmark | A time (min) | A price | B time (min) | B price |
|---|---:|---:|---:|---:|
| Start | 0 | 100 | 0 | 200 |
| Rise | 5 | 102 | 10 | 204 |
| Pullback | 10 | 101 | 20 | 202 |
| Breakout | 15 | 104 | 30 | 208 |

With u=t/T and r=(p−p0)/p0, both views have u=[0,1/3,2/3,1] and r=[0,.02,.01,.04]. Expected shape mismatch: zero within numerical tolerance. Native durations are 15 and 30 minutes; average relative rates are 0.266667 and 0.133333 percentage points/minute. Under a hard maximum-duration constraint of 20 minutes, A passes and B fails. A zero shape distance MUST NOT override this failure. At minute 10, eventual durations are not eligible for either unfinished sentence; use a declared prefix policy or defer.

### Fixture B — native comparison and nontransitive calling

Reproduce MI-SESI-004 with range-normalized values and native durations:

| Sentence | Native values | Duration (min) | Normalized values |
|---|---|---:|---|
| A | 100,110,105 | 10 | 0,1,.5 |
| B | 200,220,210 | 12 | 0,1,.5 |
| C | 100,110,102 | 10 | 0,1,.2 |
| D | 100,105,110 | 10 | 0,.5,1 |

Set d_y to mean absolute aligned difference, d_x=min(1, absolute duration difference/10), D=.8 d_y+.2 d_x, lambda=gamma=0. Expected scores:

| Pair | D |
|---|---:|
| A–B | .040000 |
| A–C | .080000 |
| A–D | .266667 |
| B–C | .120000 |
| B–D | .306667 |
| C–D | .346667 |

At threshold .10, A–B and A–C are neighbors, but B–C is not. A connected component is not automatically a diameter-bounded CCC. No trading outcome is supplied.

### Fixture C — residual-aware selection

Two admissible candidate paths have (D,C,R) of (.02,.30,.10) and (.08,.05,.02). With lambda=.4 and gamma=.5, objectives are .19 and .11 respectively. The second path wins despite worse shape mismatch. If its hard constraint fails, it is excluded regardless of score. These dimensionless values are synthetic test inputs, not fitted weights.

## 16. Conformance requirements and acceptance

| ID | Required behavior | Test oracle |
|---|---|---|
| C001 | Immutable identity and lineage | Resolve native evidence and every policy version from a result. |
| C002 | Typed units and missingness | Reject invalid denominator; distinguish missing from zero. |
| C003 | Action compatibility | Reject incompatible ordered action composition. |
| C004 | Temporal eligibility | Reject/defer future-dependent prefix normalization in Fixture A. |
| C005 | X correspondence | Reject prohibited nonmonotone or out-of-bound warp. |
| C006 | Y scaling | Apply declared constant-series rule; no silent epsilon. |
| C007 | XY coupling | Preserve native rates and detect Fixture A duration violation. |
| C008 | Hard constraint precedence | Exclude failed candidate even with zero mismatch. |
| C009 | Residual retention | Resolve unmatched landmarks and declared loss components. |
| C010 | Component weighting | Reject negative or invalid weight sum and undeclared missingness treatment. |
| C011 | Metric compatibility | Reject metric-only index use for unproven dissimilarity. |
| C012 | Numerical reproducibility | Match Fixture B within absolute tolerance 1e-6. |
| C013 | Objective ranking | Reproduce Fixture C and hard-constraint exclusion. |
| C014 | Bounded search | Report incomplete search on budget exhaustion; deterministic ties. |
| C015 | Sensitivity reproducibility | Same fixture seed and policy reproduce declared test population. |
| C016 | Versioned evolution | Candidate delta preserves parent and does not inherit qualification. |
| C017 | Dependency invalidation | Policy change marks affected artifacts pending revalidation. |
| C018 | Evidence/qualification separation | No trading qualification from a comparison score alone. |

MVP-0 requires fixed, inspectable normalization and comparison policies, native evidence preservation, temporal eligibility and applicable conformance tests. Unsupported optional actions MUST be declared. Later stages add CCC-local policies, bounded alignment search, encoding-assisted calling and controlled policy evolution. Every supported capability MUST pass its applicable tests before runtime use; test execution and empirical validation remain pending.

## 17. Explicit residuals and related assets

Open research includes optimal action composition, sensitivity under regime changes, stable per-CCC policies, causal identifiability of mechanism differences, interaction between normalization and encoding, nonmetric search efficiency, and cross-domain transfer. NISSA is the proposed independent research destination for general normalization intelligence; MI-SESI retains the market-specific contract and experimental interface.

- [SPEC-001 — Market Event and Event Sentence](SPEC-001-Market-Event-and-Event-Sentence.md)
- [SPEC-003 — CCC, Differential Tree and Encoding](SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC-007 — Execution and Independent Validation](SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [Fig-003 — XY Normalization and Sensitivity Intelligence](../figures/Fig-003-XY-Normalization-and-Sensitivity-Intelligence.png)
- [Fig-004 — Metric CCC and Differential Tree Organization](../figures/Fig-004-Metric-CCC-and-Differential-Tree-Organization.png)

Some linked assets are planned for subsequent generation in v0.1.0. The logical schemas, numerical fixtures and conformance requirements are proposed engineering contracts, not implemented or empirically validated results.

**Normalize selectively, compare explicitly, preserve evidence, and qualify independently.**
