# SPEC-007 — Execution and Independent Validation

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed normative specification; implementation and conformance testing pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines BU-07, the Execution and Independent Validation Brain Unit. Its responsibility is to convert a frozen candidate Method SOS into an auditable evaluation and a scoped qualification decision, not to optimize that candidate during its examination. It operationalizes MI-SESI-009 and the admission contract of SPEC-006.

MUST, MUST NOT, SHOULD and MAY denote requirements of this proposed specification. YAML blocks are logical schemas rather than executable schemas. References resolve to immutable records or exact definition versions. Fields are required unless explicitly nullable. The initial execution mode is SIMULATION only. A passing research simulation does not authorize real-money trading or establish future profitability.

## 2. Separation of responsibilities and trust boundaries

| Role | Responsibility | Prohibited shortcut |
|---|---|---|
| BU-01–04 | Representation, organization and localization | Use protected outcomes to fit evaluation features |
| BU-05 | Propose candidate methods | Grant qualification |
| BU-06 | Organize supporting and opposing evidence | Treat confidence as authorization |
| BU-07 | Replay, independent evaluation and gate decisions | Tune the frozen candidate on protected evidence |
| BU-08 | Register definitions, freeze manifests and lifecycle events | Override a failed or inconclusive gate |
| BU-09 | Localize residuals and propose CDE changes | Transfer qualification to a changed method |

Independence is an enforceable role, information-access and decision boundary; separate hardware is not sufficient or necessary. The validator MUST record its identity, protocol version, access history and any conflicts. LLM assistance MAY explain results or propose future experiments but MUST NOT change protected tests, issue admission, or supply unverified fills. If isolation cannot be demonstrated, G1 cannot pass.

## 3. Frozen evaluation request and protocol

BU-07 consumes the `MethodFreezeManifest` of SPEC-006, not a mutable method alias. The freeze MUST cover the complete dependency graph, including learned parameters, normalization, CCC populations, encoding indexes, trigger and confidence policies, outcome definition, execution rules and risk limits. Fit cutoffs and data versions are mandatory. A changed digest requires a new freeze and evaluation.

```yaml
ValidationProtocol:
  protocol_id: immutable-id
  version: immutable-version
  scope_ref: exact-version
  execution_mode: SIMULATION
  split_policy_ref: exact-version
  execution_policy_ref: exact-version
  risk_policy_ref: exact-version
  outcome_policy_ref: exact-version
  baseline_refs: [exact-version]
  gate_policy_refs: [exact-version]
  uncertainty_policy_ref: exact-version
  multiplicity_policy_ref: exact-version
  stress_scenario_refs: [exact-version]
  budget_ref: exact-version
  review_policy_ref: exact-version
  registered_at: timestamp
  authority_ref: authorized-role-reference

ValidationRequest:
  request_id: immutable-id
  freeze_ref: immutable-reference
  protocol_ref: exact-version
  data_split_manifest_ref: immutable-reference
  requested_at: timestamp
  validator_role_ref: authorized-role-reference
```

The protocol MUST be registered before protected outcomes are accessed. Gate thresholds, utility objectives, risk bounds, required sample information, uncertainty methods and stopping rules are declared in advance. No universal profitability threshold is asserted by this specification. Missing mandatory policy values block qualification.

## 4. Temporal evidence and data isolation

For decision time t, every input and transitive dependency MUST have been available by t under the declared market clock and processing latency. Observation time is not availability time. A bar close is not known at its opening; a revised economic release is not known at the original release time. A scheduled event may be known in advance, but its realized value is not. Outcome labels, future extrema and later CCC memberships MUST NOT enter online features.

```yaml
DataSplitManifest:
  split_id: immutable-id
  dataset_snapshot_ref: immutable-reference
  universe_policy_ref: exact-version
  calendar_ref: exact-version
  discovery_intervals: [interval]
  tuning_intervals: [interval]
  protected_evaluation_intervals: [interval]
  final_holdout_intervals: [interval]
  dependency_window_policy_ref: exact-version
  purge_policy_ref: exact-version
  embargo_policy_ref: exact-version
  access_log_ref: immutable-reference
  registered_at: timestamp
```

Use chronological discovery, tuning and protected evaluation. For walk-forward tests, each fold freezes all fitted artifacts before its evaluation interval. A fold-specific refit is allowed only as an explicitly frozen training procedure using earlier admissible data; it is not discretionary tuning on evaluation outcomes. Purge training examples whose feature or outcome dependencies overlap protected evaluation dependencies when that overlap causes contamination; embargo adjacent intervals according to the declared horizon and dependence policy. Historical warm-up data may be read as causal context but MUST NOT be counted again as protected outcomes. Overlapping Event Sentences are not independent samples merely because they have distinct UTNs.

Preserve point-in-time universe membership, delistings, corporate actions, publication delays and data revisions where applicable. Adjusted series MUST be point-in-time safe. Record missing observations rather than silently filling them with future values. Once protected results inform a new candidate, those results become development evidence for that candidate; a fresh protected evaluation is required. A final holdout is not a reusable tuning service.

## 5. Execution and risk policy contracts

```yaml
ExecutionPolicy:
  policy_id: immutable-id
  version: immutable-version
  clock_ref: exact-version
  order_types: [supported-order-type]
  latency_model_ref: exact-version
  fill_model_ref: exact-version
  cost_model_ref: exact-version
  liquidity_model_ref: exact-version
  intrabar_ambiguity_policy_ref: exact-version
  expiry_policy_ref: exact-version
  corporate_action_policy_ref: exact-version
  random_seed_ref: immutable-reference-or-null

RiskPolicy:
  policy_id: immutable-id
  version: immutable-version
  initial_capital: positive-number
  currency: currency-code
  position_limit_ref: exact-version
  exposure_limit_ref: exact-version
  loss_limit_ref: exact-version
  sizing_policy_ref: exact-version
  suspension_exit_policy_ref: exact-version
  missing_data_policy_ref: exact-version
```

MVP-0 SHOULD use one instrument, one position at a time, long-only, no leverage, fixed size, a declared session calendar and deterministic next-eligible-observation fills. These are proposed implementation defaults, not restrictions on the general architecture. Shorting, financing, margin, market impact and multi-asset allocation require explicit extensions. If a feature is unsupported, reject the requested scope rather than silently approximating it.

A confirmed trigger is an input to execution checks, not a fill. In validation replay an unqualified candidate may submit simulated orders only within the isolated experiment. In active simulation, SPEC-006 eligibility MUST also be checked at submission. Risk rejection and abstention are valid outcomes. Suspension blocks new exposure; existing positions follow the frozen risk/exit protocol.

## 6. Replay clock, orders and fills

Process observations in availability order with deterministic tie-breaking. At each decision boundary: materialize the admissible snapshot; evaluate the frozen method; apply confidence and risk checks; submit eligible simulated orders; resolve fills only on eligible observations after submission and latency; update the ledger. A fill event cannot be used as evidence for an earlier decision. Same-timestamp events require a documented causal sequence.

```yaml
SimulatedOrder:
  order_id: immutable-id
  run_ref: immutable-reference
  method_ref: exact-method-version
  trigger_decision_ref: immutable-reference
  instrument_ref: exact-version
  side: BUY | SELL
  quantity: positive-number
  order_type: supported-order-type
  limit_price: number-or-null
  submitted_at: timestamp
  earliest_fill_at: timestamp
  expires_at: timestamp-or-null

SimulatedFill:
  fill_id: immutable-id
  order_ref: immutable-reference
  observation_ref: immutable-reference
  filled_at: timestamp
  quantity: positive-number
  price: positive-number
  explicit_cost: nonnegative-number
  cost_breakdown_ref: immutable-reference
  fill_model_ref: exact-version
```

Order states: SUBMITTED, PARTIALLY_FILLED, FILLED, CANCELLED, EXPIRED, REJECTED. Total fill quantity MUST NOT exceed order quantity. A terminal order cannot receive a new fill. Partial fills affect actual position size, not intended size. Unfilled orders remain in the record. If only OHLC bars are available and both a stop and target are crossed, their order is unknown; apply a preregistered conservative rule or mark the outcome ambiguous and report bounds. Never select the favorable ordering retrospectively. A limit touched is not proof of execution; queue and liquidity assumptions must be declared.

## 7. Accounting, costs and opportunity population

For signed round-trip quantity q, entry price p_e, exit price p_x and explicit costs C:

`net_pnl = q * (p_x - p_e) - C`.

Fill prices may already include spread and slippage; do not subtract those again. Report commissions, financing, borrow and other applicable costs separately. Maintain cash, inventory, realized and unrealized P&L and equity at each valuation time. For signed fill quantity dq, `cash_new = cash_old - dq * fill_price - explicit_cost`; `position_new = position_old + dq`. Equity is cash plus marked inventory under a declared valuation policy. Corporate actions and external cash flows require separate ledger events. Ledger reconciliation MUST hold within a declared numerical tolerance. Portfolio return uses capital and cash-flow conventions, not a sum of overlapping trade percentages.

Every eligible opportunity under the frozen population definition receives an occurrence record, including no recognition, rejection, abstention, unfilled order, executed trade, and missing or immature outcome. A non-trade has zero realized trade P&L, not necessarily zero opportunity cost. Counterfactual returns are separately labeled and MUST NOT enter realized performance. Preserve the evidence population even when expensive search is restricted. Do not count overlapping occurrences as independent evidence without a justified dependence model.

## 8. Evidence and run record

```yaml
ValidationRun:
  run_id: immutable-id
  request_ref: immutable-reference
  freeze_ref: immutable-reference
  data_snapshot_ref: immutable-reference
  software_manifest_ref: immutable-reference
  environment_ref: immutable-reference
  started_at: timestamp
  completed_at: timestamp-or-null
  status: RUNNING | COMPLETED | FAILED | CANCELLED
  decision_log_ref: immutable-reference
  order_log_ref: immutable-reference
  fill_log_ref: immutable-reference
  ledger_ref: immutable-reference
  opportunity_population_ref: immutable-reference
  evidence_occurrence_refs: [immutable-reference]
  residual_refs: [immutable-reference]
```

Evidence occurrences follow SPEC-005; trigger and impact records follow SPEC-004. Each outcome has an observation horizon and maturity/availability boundary. An immature outcome is not a negative label. Supporting, opposing, neutral, conflicting and unknown evidence remain distinguishable. The validation report MUST preserve denominators, excluded observations and reasons, coverage, missingness and dependence groups. An interrupted run cannot silently become a completed pass. Replaying the same manifest and deterministic seed SHOULD reproduce decisions and accounting within declared tolerances; stochastic results require declared seeds and distributions.

## 9. Seven independent qualification gates

All seven gates are mandatory for the declared scope. Each returns PASS, FAIL or INCONCLUSIVE. FAIL means a demonstrated violation or failure of a registered criterion; INCONCLUSIVE means evidence or test completion is insufficient. A hard integrity failure may terminate the run; untested gates are INCONCLUSIVE, never fabricated passes.

| Gate | Required checks | PASS condition |
|---|---|---|
| G0 Conformance | Exact frozen versions, schemas, dependencies, reproducibility | All mandatory contract checks pass |
| G1 Temporal integrity | As-of availability, access isolation, purge/embargo, fit cutoffs | Required audit complete; no detected violation |
| G2 Execution integrity | Causal orders/fills, risk, costs, ledger reconciliation | All mandatory execution tests pass |
| G3 Evidence adequacy | Coverage, mature outcomes, dependence, effective information, uncertainty | All registered adequacy criteria met |
| G4 Comparative utility | Net utility, risk and relevant baselines, multiplicity control | Registered comparative and absolute criteria met |
| G5 Robustness | Cost, latency, parameter, regime and data stress | Registered stress criteria met within scope |
| G6 Falsification | Counterexamples, competing explanations, failure boundaries, residuals | Required falsification tests completed and no blocking residual remains |

G6 does not require eliminating all unknowns. Nonblocking residuals MUST be explicit and reflected in scope and limitations. A method with unresolved blocking evidence cannot pass. G1 and G2 cannot be compensated by high returns. G3 cannot be satisfied by duplicating overlapping samples. G4 and G5 use thresholds registered before evaluation, not thresholds selected to rescue a result.

```yaml
GateResult:
  gate_id: G0 | G1 | G2 | G3 | G4 | G5 | G6
  policy_ref: exact-version
  decision: PASS | FAIL | INCONCLUSIVE
  test_result_refs: [immutable-reference]
  evidence_refs: [immutable-reference]
  residual_refs: [immutable-reference]
  reason: text
  evaluated_at: timestamp
```

Aggregate decision: FAIL if any mandatory gate fails; PASS only if every mandatory gate passes; otherwise INCONCLUSIVE. No weighted averaging of gates is permitted.

## 10. Dual evaluation scorecards

Trading performance and method-learning intelligence are distinct report objects. Each metric records definition version, units, population, denominator, value or null, uncertainty, and reason for unavailable values.

| Trading scorecard | Definition or reporting requirement |
|---|---|
| Gross/net P&L and return | Declared capital, costs, valuation and cash-flow treatment |
| Maximum drawdown | Maximum peak-to-trough decline relative to positive prior equity peak |
| Risk-adjusted return | Declared return sampling, risk-free convention and annualization; null if unsupported |
| Turnover and exposure | Declared notional/capital and time conventions |
| Fill and execution coverage | Filled quantity/submitted quantity; executed opportunities/eligible opportunities |
| Tail loss and regime stability | Declared quantile, regime definition and uncertainty |

| Method-learning scorecard | Definition or reporting requirement |
|---|---|
| Discovery cost | Time, compute and candidate attempts to first qualified method; censored if none |
| Falsification efficiency | Independently substantiated rejected candidates or localized failures per declared budget |
| Localization accuracy | Agreement with controlled ground truth; unknown for unidentifiable real-market causes |
| Branch improvement | Fresh-evidence utility and robustness relative to frozen parent |
| Diversity and transfer | Distinct method families, successful and negative transfer with denominators |
| Reproducibility | Replayed discovery paths and qualification outcomes under declared tolerances |

A negative trading result may still produce valuable falsification intelligence. Research usefulness is not a substitute for G4. A profitable run alone does not establish reusable method learning. Do not invent annualized statistics from a handful of trades.

## 11. Baselines, uncertainty and stress testing

Include cash/no-trade, buy-and-hold where applicable, and simple momentum or mean-reversion baselines. Use identical point-in-time data, comparable risk/exposure constraints and cost/fill assumptions. Explain any unavoidable mismatch. For comparisons of discovery architectures, record search budget, number of tested candidates and data access. A baseline must not be deliberately weakened.

Register the primary utility measure and comparison procedure before protected testing. Account for multiple candidate searches and repeated comparisons through a declared correction or independent confirmation design. Use dependence-aware uncertainty estimation (for example, a block bootstrap with preregistered block policy where justified); report limitations if the sample is too small. Do not interpret raw trade count as effective sample size.

Stress scenarios SHOULD include higher costs, delayed execution, reduced liquidity, missing observations, bounded normalization/metric perturbations and predefined market regimes. Synthetic subject interventions may test localization under known ground truth; they do not prove real-market actor identity. Report scenario-level results rather than only their mean. Stress outcomes may restrict the proposed scope, but any revised scope selected using protected results requires fresh confirmation.

## 12. Qualification report and lifecycle handoff

```yaml
ValidationReport:
  report_id: immutable-id
  method_ref: exact-method-version
  freeze_ref: immutable-reference
  scope_ref: exact-version
  protocol_ref: exact-version
  run_refs: [immutable-reference]
  gate_results_ref: immutable-reference
  trading_scorecard_ref: immutable-reference
  method_learning_scorecard_ref: immutable-reference
  limitations_ref: immutable-reference
  residual_refs: [immutable-reference]
  decision: PASS | FAIL | INCONCLUSIVE
  validator_ref: authorized-BU-07-role
  decided_at: timestamp
  available_at: timestamp
```

BU-07 issues the `MethodQualification` record defined by SPEC-006, referencing this report. For non-PASS decisions, `valid_from` is null. For PASS, validity begins no earlier than availability and follows the registered review policy. BU-08 independently checks scope, version, current admission guards and report integrity before recording QUALIFIED_ACTIVE. A PASS is not itself a lifecycle transition. Initial FAIL/INCONCLUSIVE returns to CANDIDATE; unsuccessful requalification returns to SUSPENDED. A branch is a lineage event, not an admission state. Retired methods remain archived. No qualification is inherited by a new version or child.

## 13. Residual handoff and controlled evolution

Record structural, context and subject-intervention residuals, plus cross-layer execution and validation residuals, as candidate explanations rather than established causes. Preserve failed runs and conflicting evidence. BU-09 receives evidence references, affected dependency versions, observed-versus-expected behavior, severity, alternative explanations and blocking status. SPEC-008 will define the integrated residual contract.

A CDE repair, branch, merge or transfer produces a new candidate and freeze. Protected evidence used to propose the change becomes development evidence for that candidate. The new candidate requires independent fresh validation; a favorable retrospective repair cannot erase the parent's failure. Suspension and exit controls follow SPEC-006. Repeated failures may justify stopping search or retiring a method; no obligation exists to manufacture a profitable branch.

## 14. BU-07 interfaces and reference algorithm

| Interface | Input | Output |
|---|---|---|
| check_freeze | ValidationRequest | integrity result |
| audit_temporal | freeze, split, dependency graph | temporal audit |
| replay | frozen method, admissible data, policies | ValidationRun |
| evaluate | runs, baselines, protocol | gate results and scorecards |
| issue_qualification | completed report | MethodQualification |
| export_residuals | report and run evidence | residual handoff to BU-09 |

```text
validate(request):
    resolve exact freeze, protocol and scope
    initialize all seven gates to INCONCLUSIVE
    check G0 and G1 before protected replay
    if either is not PASS:
        archive blocked report; issue non-PASS qualification
        return
    for each registered fold and scenario within budget:
        materialize causal snapshots
        replay frozen method and risk/execution policies
        archive every opportunity, order, fill and ledger event
        run comparable baselines
    evaluate G2 through G6 against registered criteria
    if integrity violation discovered: update relevant gate to FAIL
    aggregate mandatory gate decisions
    archive report, scorecards, limitations and residuals
    issue scoped qualification record to BU-08
    export residuals to BU-09 without changing candidate
```

Budget exhaustion, missing required data, cancellation and unsupported execution models are explicit results. A validator MUST NOT silently drop difficult scenarios to meet a deadline. Reports and logs are append-only; corrections are new versioned records with provenance. Access controls must protect held-out data from proposer-facing explanations until the declared release point.

## 15. Conformance requirements

| ID | Mandatory requirement | Verification |
|---|---|---|
| C001 | Resolve exact frozen method and dependencies | Digest mismatch rejected |
| C002 | Register protocol before protected access | Late registration blocked |
| C003 | Enforce independent validator role | Proposer admission denied |
| C004 | Enforce transitive as-of availability | Future-derived feature rejected |
| C005 | Enforce chronological split and fit cutoffs | Contaminated fold rejected |
| C006 | Apply purge/embargo and dependence policy | Overlapping labels audited |
| C007 | Protect holdout from repeated tuning | Reused holdout flagged |
| C008 | Separate validation replay from active simulation | Candidate active order blocked |
| C009 | Enforce order timing and latency | Premature fill rejected |
| C010 | Enforce quantity and terminal order states | Overfill rejected |
| C011 | Handle intrabar ambiguity explicitly | Favorable hindsight ordering rejected |
| C012 | Account for costs once and reconcile ledger | Known ledger fixture matches |
| C013 | Apply risk and suspension controls | New exposure blocked |
| C014 | Preserve all eligible opportunities | Abstentions and unfilled orders retained |
| C015 | Separate immature and counterfactual outcomes | Neither enters realized labels improperly |
| C016 | Report dependence, coverage and uncertainty | Missing adequacy yields non-PASS |
| C017 | Use registered comparable baselines and stress tests | Missing mandatory test yields non-PASS |
| C018 | Require all seven gates to pass | One failed or unknown gate blocks admission |
| C019 | Separate trading and learning scorecards | Research usefulness cannot override G4 |
| C020 | Preserve versioned reports and require fresh branch validation | Child cannot inherit qualification |

## 16. Bottom-up conformance fixtures

All fixtures are synthetic and hand-checkable; they are expected test outcomes, not executed conformance tests or evidence of market utility.

### Fixture A — Execution and cost sensitivity (MI-SESI-009)

One share, entry 100, fixed round-trip explicit cost 0.30, non-overlapping opportunities, no financing. A, B, D and F execute; C is conflicting and E unknown, so both abstain.

| Opportunity | Exit | Gross P&L | Net P&L |
|---|---:|---:|---:|
| A | 102.00 | 2.00 | 1.70 |
| B | 99.00 | -1.00 | -1.30 |
| C | — | 0.00 | 0.00 |
| D | 100.20 | 0.20 | -0.10 |
| E | — | 0.00 | 0.00 |
| F | 101.00 | 1.00 | 0.70 |

Expected: gross 2.20, costs 1.20, net 1.00, executed-trade net win rate 2/4, execution coverage 4/6. Break-even average cost 0.55; at 0.60 cost net is -0.20. C and E remain in the opportunity population. G3 cannot pass merely from these four trades; no annualized Sharpe or robust advantage is inferred.

### Fixture B — Causal timing and ambiguous fills

A five-minute bar closes at 10:05 and becomes available at 10:05:01. Decision at 10:05:00 using that close violates G1. A valid decision at 10:05:02 submits at 10:05:03 with two-second latency; earliest fill is 10:05:05. A fill at 10:05:04 violates G2. A later bar crosses both a stop and target without intrabar sequence. Expected: apply the registered conservative rule or mark ambiguous; do not select the favorable fill. An order of two shares with fills of one and two shares is rejected as an overfill.

### Fixture C — Split contamination and fresh evidence

A discovery occurrence has feature interval [1, 5] and outcome interval [6, 10]; protected evaluation starts at 8. The outcome overlaps protected time and the occurrence is purged from fitting. Two evaluation sentences share the same underlying outcome; they remain two occurrences but not automatically two independent observations. If the proposer receives protected results and changes a threshold, the old protected set becomes development evidence for that child. Expected: old qualification does not transfer; fresh protected evaluation is mandatory.

### Fixture D — Gate and lifecycle handoff

Candidate M1:v1 has G0, G1, G2, G4, G5 and G6 PASS but G3 INCONCLUSIVE. Expected aggregate INCONCLUSIVE, no admission, return to CANDIDATE for initial validation. If G2 FAIL, aggregate FAIL regardless of G4. A fresh complete seven-PASS report becomes available at t3; BU-08 admission at t4 permits active simulation only from t4, subject to current checks. A child M2:v1 inherits lineage but not qualification. A subsequent suspension blocks new exposure even if confidence is high.

## 17. MVP boundary, explicit residuals and related documents

Start with deterministic single-line replay and hand-checked accounting before introducing complex order books, portfolio optimization or competitive agents. MVP-1 adds structural evidence and independent candidate comparisons; MVP-2 adds controlled method evolution and fresh branch tests; MVP-3 adds encoding-assisted discovery without changing qualification standards; MVP-4 adds contextual and subject-aware stress scenarios. Every stage is independently stoppable and auditable.

Open residuals include realistic fill calibration, market impact, effective sample size under changing regimes, repeated adaptive testing, causal identifiability, independent evaluation cost and cross-domain transfer of qualification protocols. Numerical thresholds, concrete schemas, executable tests and empirical results remain future work. The specification is not a trading recommendation.

Related documents:
- [MI-SESI-009 — Execution, Validation and Method Qualification](../papers/MI-SESI-009-Execution-Validation-and-Method-Qualification.md)
- [MI-SESI-012 — Integrated Architecture and Graduation Project](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md)
- [SPEC-004 — Triggering Pattern and Impact Contract](SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-008 — Residual Localization and BU Interfaces](SPEC-008-Residual-Localization-and-BU-Interfaces.md) (planned)
- [EX-006 — Independent Execution and Validation Lab](../examples/EX-006-Independent-Execution-and-Validation-Lab.md) (planned)
- [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md) (planned)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md) (planned)

**Qualification is earned by independent evidence, not by discovery confidence, retrospective profit or architectural sophistication.**
