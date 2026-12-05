# EXT-002 — Residual-Driven Companion Information Integration

**Series:** Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · December 2026  
**Status:** Proposed research extension; independent empirical validation pending  
**License:** Apache-2.0

## Abstract

A market method can fail because its native structural representation is inadequate, because its environment has changed, or because adaptive subjects have altered the relationship between observed patterns and subsequent impacts. Adding every available information stream to a single model is one possible response, but it can increase acquisition cost, search complexity, leakage exposure and the difficulty of localizing failure. This extension proposes residual-driven progressive information integration: start with a native price-only method, preserve its failures, generate competing explanations, call selected companion information, and test bounded changes to the method under independent validation. Companion information may become an opposing evidence source, an applicability constraint, a separate structural perspective, or a seed for new method discovery. The integration policy itself becomes a candidate learning object. The proposed advantage is conditional and falsifiable; it is not an assertion that sparse information is universally superior to joint modeling.

**Keywords:** companion information, residual localization, progressive integration, Two-Ways CCC, information selection, temporal evidence, CDE, method learning.

## 1. Research question and positioning

The original MI-SESI design starts with a single price series, then introduces companion lines and external events where they can resolve a meaningful uncertainty. This is a research and engineering strategy, not a claim that price contains all relevant information. A price-only baseline provides a reproducible reference against which incremental intelligence can be measured.

The central question is whether a system can learn not only a method for a problem, but also which additional information to call, when to call it, at what granularity, and how to incorporate it without destroying the traceability of the original method.

Three distinct objectives must remain visible:

- **Diagnostic utility:** explain or localize a failure sufficiently to guide further investigation.
- **Operational utility:** improve point-in-time applicability, abstention, risk control or prediction.
- **Learning utility:** reduce the cost of future discovery, falsification and transfer.

A stream may be valuable for one objective and useless for another. A late report may explain a past failure without being available for the original decision. A timely market index may improve prediction without identifying the causal mechanism. Neither result should be discarded merely because it fails the other objective.

The proposal complements, rather than replaces, conventional multivariate time-series modeling, feature selection, conditional models, event studies and adaptive data acquisition. Its distinguishing research question is the explicit organization of information selection as a versioned, residual-driven method-learning process.

## 2. Companion information as a structural object

A companion is an information stream or event collection related to a native object through a declared perspective. It is not necessarily a second price line. A companion may itself contain Events, Event Sentences, CCCs, Differential Trees and Trajectory Channels.

| Companion family | Example | Candidate contribution |
|---|---|---|
| Same-instrument activity | Volume, spread, trade count | Liquidity and execution context |
| Related market | Sector or broad benchmark | Common movement, relative strength |
| Cross-market | Rates, currency, commodity | Conditional exposure or regime context |
| Scheduled event | Policy announcement, earnings release | Event-relative timing and uncertainty |
| Unscheduled event | Public disclosure, unexpected interruption | New contextual evidence |
| Derived structural stream | Volatility or trend regime | Applicability and normalization perspective |
| Subject-behavior evidence | Lawfully available aggregate order-flow features | Competing behavioral hypotheses |

A derived stream computed from the native series is not an independent external source. Its provenance must expose shared observations. A companion benchmark can contain the native instrument, creating mechanical dependence. A common event may affect many instruments; counting each affected instrument as independent confirmation can exaggerate evidence.

The initial MVP uses a small allowlist of versioned sources. Source licensing, historical availability, reliability, revision policy and acquisition cost are part of the integration decision. Subject intelligence remains governed by SPEC-008 and EXT-003; no participant identity or intent is inferred from price similarity alone.

## 3. Progressive integration and information roles

The proposed progression is deliberately reversible.

| Level | Information organization | Typical research action |
|---|---|---|
| L0 | Native price only | Establish baseline and failure ledger |
| L1 | Native-derived companion | Test whether a missing native metric explains failure |
| L2 | One synchronized external stream | Test incremental contextual information |
| L3 | Event-conditioned companion | Compare pre-event and post-event applicability |
| L4 | Multiple selected companions | Test interactions and redundant evidence |
| L5 | Adaptive calling policy | Learn when further information is worth its cost |

These levels are proposed research stages, not mandatory dependencies for every application. A risk-critical event feed may be required from the beginning by an independent risk policy. Residual-first research must never override such a requirement.

A companion may be introduced in six roles:

1. Opposing evidence against a native method or a localization hypothesis.
2. Supporting evidence for a previously uncertain structural relation.
3. Applicability control, including abstention when context is incompatible or unavailable.
4. A new metric or normalization perspective, preserving native evidence.
5. An execution or risk constraint under its own authorized policy.
6. A discovery seed for a new method with an independent identity.

The initial MI-SESI research prioritizes opposition and applicability control. Later proactive companion discovery is a legitimate alternative and must be compared experimentally. A companion that is useful only for diagnosis should not be silently promoted to an online feature.

![Residual-driven information integration](../figures/Fig-009-Residual-Driven-Information-Integration.png)

*Figure 009 (planned): Native baseline, residual localization, selective companion calling, independent falsification and reversible integration.*

## 4. Residual localization before information expansion

A residual is a discrepancy relative to a declared expectation, not a diagnosis. An unexpectedly negative impact may arise from an incorrect trigger, a poor metric, execution cost, ordinary variation, a contextual change, a subject intervention, or combinations of these.

For a frozen method M, define an illustrative signed impact residual r_i = y_i - yhat_i, where y_i is the observed outcome and yhat_i is the frozen expected outcome for opportunity i. The expectation and outcome must use compatible units, horizon and execution assumptions. A large residual is a reason to investigate, not proof of a missing feature. Other residuals include retrieval omissions, protected-feature violations, confidence conflicts, missingness and execution discrepancies.

A localization record should retain at least the following competing hypotheses:

| Hypothesis | Initial diagnostic call | Counterevidence to seek |
|---|---|---|
| Structural | Native events, alignment, CCC membership | Similar native structure with different outcomes |
| Contextual | Relevant companion or external event | Successful cases in allegedly adverse context |
| Subject-related | Permitted behavior evidence | Ordinary liquidity or environmental alternatives |
| Execution-related | Fill, spread, cost and latency records | Failures persisting under comparable execution |
| Statistical / OTHERS | Sampling, uncertainty and unknown mechanisms | Stable recurrence on fresh observations |

Execution and statistical explanations may overlap the three principal residual families in SPEC-008; they are diagnostic refinements, not replacement taxonomy. Preserve mixed explanations and unresolved alternatives. Do not require every residual to produce a new feature.

A Differential Tree may organize residuals by method, structural node, time regime, impact type and candidate context. These are perspectives on shared evidence, not independent sample populations. Localize the smallest scope that the evidence supports; a failure in one subtree does not automatically invalidate the entire method family.

## 5. Temporal alignment and information integrity

A companion record must distinguish occurrence time, observation interval, publication time, ingestion time and the earliest time the exact revision is usable. For point-in-time recognition, every dependency must be available at or before the decision cutoff, including normalization fits, event classifications and derived features.

An as-of join selects only eligible revisions. A later correction must not replace the version that was actually available at the historical decision. A stale observation is not necessarily usable merely because it predates the cutoff. The alignment policy declares a maximum age, session calendar, timezone, lag convention and missingness behavior.

| Alignment perspective | Example | Protected distinction |
|---|---|---|
| Clock time | Price and benchmark at a common timestamp | Different market sessions |
| Trading time | Match active trading intervals | Holidays and halts |
| Event time | Time relative to a release | Scheduled time versus actual availability |
| Structural progress | Match corresponding event landmarks | Native elapsed duration |
| Lagged relation | Compare earlier companion movement | Lag selected only on development data |

Never backfill a future observation into an earlier decision. Interpolation using a later endpoint is retrospective unless that endpoint was already available. Forward filling is permissible only under an explicit staleness policy. Missing, stale, unavailable and invalid observations remain distinguishable; none automatically means zero or favorable context.

Example: an announcement occurs at 09:55, is received at 10:02, and is later corrected at 10:10. At 10:00 it is unavailable; at 10:05 only the first received revision is eligible. A preannounced calendar entry may be known before 09:55, but the actual announcement content is not. This is the temporal fixture in SPEC-008, extended to revision handling.

## 6. Companion plugin and learning-object contracts

SPEC-008 remains the normative interface. The following research-level manifest supplements its companion plugin with experimental metadata; it does not replace its field names or status vocabulary.

```yaml
CompanionIntegrationStudy:
  study_id: immutable-id
  parent_method_ref: immutable-reference
  residual_refs: [immutable-reference]
  competing_hypothesis_refs: [immutable-reference]
  companion_plugin_ref: immutable-reference
  source_snapshot_ref: immutable-reference
  alignment_policy_ref: immutable-reference
  permitted_role: diagnostic | applicability | discovery | execution_research
  fit_cutoff: timestamp
  decision_cutoff_policy_ref: immutable-reference
  baseline_protocol_ref: immutable-reference
  missingness_policy_ref: immutable-reference
  candidate_delta_refs: [immutable-reference]
  acquisition_cost_model_ref: immutable-reference
  calling_budget_ref: immutable-reference
  protected_feature_refs: [immutable-reference]
  dependence_group_refs: [immutable-reference]
  validation_protocol_ref: immutable-reference
  disposition: proposed | retained | restricted | rejected | unresolved
```

The disposition describes the study, not the trading method lifecycle. Retained diagnostic utility does not imply qualified operational use. A new predictive or applicability branch must be registered, frozen and independently evaluated under SPEC-006 and SPEC-007.

The plugin returns evidence and uncertainty, not an authorization. It should support native drilldown, versioned transformation records, availability checks and explicit coverage. It may expose a companion Event Sentence or CCC reference instead of a flat numerical feature. BU-03 and BU-04 can then organize and call the companion in its own perspective; BU-06 compares supporting and opposing evidence; BU-09 proposes bounded changes. BU-07 retains validation authority and BU-08 controls admission.

## 7. Two-Ways CCC and compositional context

Let C_P denote a native triggering pattern CCC, C_Z its triggering zone, C_I its impact organization, and C_V a candidate companion-context CCC. The native method may be investigated under a conditional context expression such as:

```text
Candidate applicability = C_P AND C_Z AND C_V
Opposing context = C_P AND C_Z AND C_adverse
```

This is a schematic Boolean expression, not an assertion that CCC membership is always binary. SPEC-005 governs three-valued evaluation, evidence sufficiency, conflict and veto. In particular, NOT(adverse) is not equivalent to favorable when adverse evidence is unknown. A missing context observation must not become a positive confirmation.

For each contextual hypothesis, organize both favorable and unfavorable outcomes under the same frozen native method. Seek counterexamples in both directions: failures in the proposed favorable domain and successes in the proposed adverse domain. Neutral outcomes, unresolved labels and incomplete calling coverage remain explicit.

A multi-companion expression may combine market regime, event timing and liquidity, but every added predicate increases the candidate search space. Shared provenance and correlated evidence require dependence-aware aggregation. No multiplication of uncalibrated confidence scores is justified by the mere existence of multiple streams.

Context CCCs may be shared across methods, while the mapping from context to method applicability remains method-specific. A volatility regime that opposes one breakout method may support another method; context is not universally favorable or unfavorable.

## 8. Information acquisition as a method-learning problem

A calling policy can itself become a Method SOS candidate. Its object is not the market outcome directly, but the decision to acquire or investigate additional evidence. It specifies preconditions, candidate sources, expected diagnostic contribution, cost, stopping rules and validation history.

For research prioritization, a proposed utility score is:

`J(a | R, M) = E[Delta U(a)] - lambda_d C_data(a) - lambda_c C_compute(a) - lambda_t C_delay(a) - lambda_r C_risk(a)`.

Here a is an information action, R the residual set, M the frozen method, and Delta U a prespecified improvement in diagnostic or operational utility. The costs and weights must be expressed in compatible utility units or treated as separate Pareto objectives. The expectation is a candidate estimate from development evidence, not a known future benefit. If it cannot be estimated reliably, use bounded exploration and report uncertainty instead of fabricating a ranking.

Examples of actions include querying an already cached benchmark, constructing an event-aligned companion sentence, obtaining a more detailed licensed data stream, or deferring until an observation becomes available. Delay matters: an expensive call may be worthwhile for offline learning and useless for an online decision deadline.

The policy should distinguish mandatory risk calls from optional research calls. Budget exhaustion preserves unresolved hypotheses; it cannot establish absence of opposition. The system should also reserve a bounded exploration budget for novel sources not suggested by known residuals, preventing an exclusively reactive policy from becoming trapped in its existing representation.

## 9. Bottom-up numerical illustration

Reuse MI-SESI-010 and SPEC-008 Fixture A. All values are synthetic percentage-point outcomes for a fixed five-bar horizon; round-trip cost is 0.20 percentage points. The volatility flag is assumed available at trigger time for this fixture.

| Case | Volatility | Gross (%) | Net (%) | Parent executes | Low-volatility branch executes |
|---|---|---:|---:|---|---|
| A | Low | 1.20 | 1.00 | Yes | Yes |
| B | Low | 0.80 | 0.60 | Yes | Yes |
| C | High | -0.70 | -0.90 | Yes | No |
| D | High | -0.50 | -0.70 | Yes | No |
| E | High | 0.90 | 0.70 | Yes | No |
| F | Low | -0.40 | -0.60 | Yes | Yes |

The parent net sum is 0.10 and mean per opportunity is 0.0167%. The low-volatility conditional mean is 0.3333%; the high-volatility conditional mean is -0.30%. The branch net sum is 1.00, or 0.1667% per original opportunity with abstentions counted as zero. The branch executes three of six opportunities. These sums are not compounded portfolio returns and ignore capital interactions.

Case E falsifies a universal claim that high volatility implies failure. Case F falsifies a universal claim that low volatility implies success. The evidence supports a narrower discovery question, not a deterministic rule. The candidate branch restricts applicability to low volatility; it does not delete the high-volatility population from the evidence ledger.

### 9.1 Fresh synthetic challenge

Freeze the branch before evaluating the following separately constructed challenge. It is a pedagogical counterexample, not independently sampled market evidence. Values are net percentage-point outcomes under the same assumed cost policy.

| Case | Volatility | Net (%) |
|---|---|---:|
| G | Low | -0.80 |
| H | Low | 0.20 |
| I | High | 0.90 |
| J | High | 0.10 |

The parent mean is 0.10%; the branch mean per original opportunity is -0.15%. The apparent discovery improvement reverses. A candidate criterion requiring improvement over the parent on this challenge therefore fails. No qualification is granted. The failed branch, the retained counterexamples and the context hypothesis remain available for future research. The challenge must not be reused as fresh evidence for a repair derived from it.

### 9.2 Reproducible arithmetic fixture

```python
from decimal import Decimal as D

# Net outcomes; labels are synthetic and available by construction.
discovery = [("Low", D("1.00")), ("Low", D("0.60")),
             ("High", D("-0.90")), ("High", D("-0.70")),
             ("High", D("0.70")), ("Low", D("-0.60"))]
challenge = [("Low", D("-0.80")), ("Low", D("0.20")),
             ("High", D("0.90")), ("High", D("0.10"))]

def evaluate(rows, branch=False):
    executed = [v for flag, v in rows if not branch or flag == "Low"]
    total = sum(executed, D(0))
    return total, total / len(rows), len(executed)

assert evaluate(discovery)[0] == D("0.10")
assert evaluate(discovery, True)[0] == D("1.00")
assert evaluate(discovery, True)[2] == 3
assert evaluate(challenge)[1] == D("0.10")
assert evaluate(challenge, True)[1] == D("-0.15")
assert evaluate(challenge, True)[1] < evaluate(challenge)[1]
print("EXT-002 arithmetic fixture: PASS")
```

This code checks arithmetic and the intended counterexample only. It does not implement temporal joins, CCC construction, autonomous source selection or independent qualification.

## 10. CDE and reversible integration

A companion proposal must identify the affected component: normalization, metric perspective, trigger condition, applicability scope, expected impact, execution constraint or diagnostic calling policy. Preserve the original native method and its evidence references. A local applicability branch is often the smallest useful first delta.

```text
INVESTIGATE_COMPANION(parent, residuals, budget):
    register residuals and competing explanations
    check temporal integrity and authorized risk controls
    call native evidence before attributing a missing-context cause
    select bounded companion probes under declared policy
    for each probe while budget permits:
        obtain versioned observations and availability records
        align under frozen perspective; preserve missingness and provenance
        collect support, opposition, coverage and competing explanations
        if diagnostic only: archive diagnostic result; continue
        if insufficient evidence: retain unresolved hypothesis; continue
        propose bounded delta; preserve protected invariants
        register new candidate with parent lineage
        freeze method, plugin and evaluation protocol
        if no fresh eligible validation data: defer; stop
        call BU-07; archive all gate results in BU-08
        if PASS: request scoped admission checks
        else: preserve failure and residuals; no admission
    return trace, costs, dispositions and stop reason
```

A plugin may be retained globally for diagnostic calling, restricted to a specific branch, rejected for a specified use, or left unresolved. Removal is also a candidate delta: an expensive or redundant companion may cease to justify its cost. Rollback restores a prior definition, not automatically its active qualification. Historical decisions and evidence remain immutable.

## 11. Comparative experiment design

Separate the question of information availability from the question of integration architecture. A price-only arm and a multivariate arm have different information access; their comparison measures the combined effect of additional information and modeling. A fair architectural comparison gives competing policies the same permitted source universe, temporal constraints and acquisition-cost model.

| Arm | Integration strategy |
|---|---|
| A | Native price-only baseline |
| B | Fixed small companion set |
| C | All eligible companions with regularized joint model |
| D | Residual-driven selective integration |
| E | D plus bounded proactive exploration |
| F | Adaptive acquisition with learned calling policy |

Match chronological partitions, opportunity definitions, execution assumptions, validation criteria and candidate-search budgets. Report actual data acquired, compute, delay and number of hypotheses attempted. Compare both equal-resource and performance-versus-cost curves. Include conventional feature selection and conditional models as credible baselines, not deliberately weak alternatives.

A factorial subexperiment can vary information set (native versus expanded), integration policy (fixed versus adaptive) and model capacity (simple versus complex). Some combinations may be degenerate; document them. To test residual-first ordering specifically, compare D against a proactive policy with the same available streams and budget. Freeze source selection, transformations and hyperparameters before protected evaluation. Use chronological walk-forward, purge and embargo as appropriate to overlapping windows; account for multiple comparisons and adaptive monitoring.

Synthetic laboratories should include known contextual mechanisms, irrelevant companions, redundant proxies, delayed observations, regime reversals and interaction-only effects. Real market evaluation should not treat unknown causal mechanisms as labeled ground truth. Report confidence intervals or other justified uncertainty estimates and retain all attempted variants.

## 12. Dual scorecards and falsification hypotheses

Trading performance measures include net outcome per opportunity, portfolio risk where a portfolio simulator exists, coverage, abstention, execution cost, turnover and regime stability. Learning measures include localization accuracy on known-mechanism simulations, time to reject a false explanation, data acquisition cost, diagnostic calls, candidate count, validation cost, recurrence of failure and reusable information-policy components.

| ID | Proposed hypothesis | Falsification condition |
|---|---|---|
| CI-H01 | Residual-driven integration reduces discovery cost | Matched fixed or proactive policies achieve equal utility at lower cost |
| CI-H02 | Two-Ways context evidence improves rejection of false explanations | No improvement in false-explanation rejection or excessive missed valid explanations |
| CI-H03 | Local applicability branches improve adaptation | Gains disappear on fresh chronological partitions or risk-adjusted utility worsens |
| CI-H04 | Explicit availability governance reduces leakage | Audit finds equivalent or worse temporal violations than baseline |
| CI-H05 | Learned acquisition improves utility per resource | Calling overhead or delay offsets incremental benefit |
| CI-H06 | Local companion policies reduce redundant information | Redundancy and complexity are unchanged or increased at matched utility |
| CI-H07 | Proactive exploration complements residual-first discovery | Additional exploration yields no incremental discovery benefit at matched budget |
| CI-H08 | Information-selection methods transfer across domains | Adaptation cost or target-domain failure outweighs reuse benefit |

These are proposed testable hypotheses, not registered empirical findings. Before evaluation, define primary endpoints, practical effect sizes, uncertainty procedures and stopping criteria. An improvement in one scorecard does not automatically compensate for failure of a qualification gate. Negative results may still contribute reusable intelligence about when not to call a source.

## 13. MVP implementation and conformance priorities

MVP-0 retains native-only evidence and a residual ledger. MVP-1 organizes supporting and opposing structural populations. MVP-2 introduces candidate lineage and independent validation. MVP-3 audits encoding coverage. MVP-4 adds the companion plugin and selective calling policy. Earlier stages may use synthetic companion fixtures for interface testing without claiming full MVP-4 implementation.

Suggested implementation entry: `implementation/plugins/companion_information/` (planned). Start with a deterministic as-of join, one benchmark or volatility stream, explicit missingness, and one bounded applicability delta. Avoid building a universal data platform before the minimal experiment is falsifiable.

| Test | Expected behavior |
|---|---|
| Late publication | Not eligible at earlier cutoff |
| Revised observation | Earlier decision retains original eligible revision |
| Stale or missing companion | Explicit unknown or declared conservative action |
| Shared native provenance | No independent evidence double count |
| Opposing context counterexample | Retained in evidence ledger |
| Candidate branch | New identity/version; no inherited qualification |
| Protected partition exposed | No reuse as fresh validation for derived repair |
| Calling budget exhausted | Unresolved coverage and stop reason recorded |
| Plugin failure | No fabricated favorable context or unauthorized action |
| Rejected companion | Historical evidence and rollback references preserved |

These are planned conformance tests except for the arithmetic fixture in Section 9. SPEC-008 C016 and the temporal, budget and qualification requirements in SPEC-001, SPEC-005, SPEC-006 and SPEC-007 remain authoritative.

## 14. Explicit residuals and cross-domain relay

Residual-driven integration can miss a useful variable that does not produce an obvious residual under the current representation. It can also chase noise, select correlated proxies, mistake retrospective explanations for predictive features, or create excessive local branches. Joint modeling may be preferable where interactions are dense, information is cheap and timely, and reliable regularization is available. The research must retain these alternatives.

Open questions include causal identifiability, adaptive acquisition under uncertainty, multi-source dependence, context drift, delayed labels, information licensing and the tradeoff between diagnostic precision and online latency. The effect of repeated residual-driven searches on statistical error requires explicit study. A source that becomes unavailable in production can invalidate a method's qualified scope even when its historical performance was strong.

The transferable abstraction is a native object plus optional companion perspectives, residual-guided acquisition, protected evidence and independently tested integration. In AI Geometrics, a native geological structure might call geochemical, geophysical or remote-sensing evidence to investigate a spatial residual. Spatial alignment, sampling bias, survey resolution and drilling validation differ from market time-series execution. In robotics, companion sensor calls may resolve trajectory uncertainty, but safety-critical sensing cannot be made optional by a research budget. In weather forecasting, additional observations may constrain a model residual, with physical consistency and forecast issuance time as protected boundaries.

Relay opportunities include a shared Information Acquisition Method Library, companion CCC interoperability, multi-plane organizational calling, and cross-domain tests of diagnostic versus operational utility. NISSA can contribute alignment methods; ACMI can contribute subject-aware evidence governance. Keep these as modular research directions rather than expanding the initial graduation project into an all-domain platform.

## 15. Related documents and closing principle

- [MI-SESI-010 — Residual-Driven Method Evolution](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [MI-SESI-011 — Subject Intervention and Competitive Intelligence](../papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md)
- [SPEC-001 — Market Event and Event Sentence](../specs/SPEC-001-Market-Event-and-Event-Sentence.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-007 — Subject Intervention and Method Branching](../examples/EX-007-Subject-Intervention-and-Method-Branching.md)
- [EXT-001 — Normalization Intelligence and Sensitivity Research](EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md)
- [EXT-003 — Adversarial Market and Inverse Subject Intelligence](EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md)
- [EXT-006 — Cross-Domain Relay to AI Geometrics](EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md)
- [DGML-IFL research program](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)
- [Mountain Echo Search and Structural Intelligence](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence)

Later assets and Figure 009 are planned repository references. The present extension is a research proposal with a synthetic arithmetic fixture, not an implemented information-acquisition system or evidence of trading profitability.

**A growing intelligence system should learn not only how to solve a problem, but also what information to call, when to call it, what it can legitimately change, and when further information is not worth its cost.**
