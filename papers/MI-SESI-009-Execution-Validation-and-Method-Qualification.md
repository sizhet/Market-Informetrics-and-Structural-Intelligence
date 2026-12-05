# MI-SESI-009 — Execution, Validation and Method Qualification

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Proposed research architecture; not empirically validated  
**License:** Apache-2.0

## Abstract

A recognizable market pattern, a persuasive LLM explanation, and a favorable historical trajectory are not sufficient grounds for qualifying a trading method. This paper specifies the conceptual role of independent execution and validation in MI-SESI. BU-07 evaluates frozen candidate methods against temporally admissible evidence, executable market assumptions, competing baselines and explicit falsification criteria. BU-08 archives qualified methods and their limitations; BU-09 learns from localized failures without silently modifying the validation standard. Two complementary scorecards distinguish trading performance from the growth of method intelligence. The proposed architecture is a research design, not a claim of profitability or an implemented trading system.

## 1. Research question and positioning

How can a growing method-learning system distinguish genuine transferable method intelligence from historical coincidence, selection bias, execution artifacts and temporary market conditions?

MI-SESI inherits the iterative falsification and localization orientation of [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization). Its market-specific contribution is to connect that orientation to a temporally governed execution laboratory and an explicit qualification lifecycle.

**Method Source Diversity, Method Qualification Equality:** human-seeded, LLM-proposed, native SI and hybrid methods may have different discovery priorities, but must satisfy the same applicable qualification contract.

The initial scope is offline, price-taker simulation with no live orders. Market impact, capacity and adaptive competitors remain explicit residuals.

## 2. Discovery and qualification are different responsibilities

BU-05 proposes a Trigger–Impact Method; BU-06 organizes supporting and opposing evidence; BU-07 independently tests the frozen candidate; BU-08 maintains the registry; BU-09 proposes controlled changes. Independence is a logical and information-access boundary, not necessarily a separate organization or machine.

The proposer must not choose evaluation windows, costs, thresholds or excluded observations after seeing the protected results. An LLM may explain a validation report but may not override its qualification decision. A failed candidate remains an intelligence asset with a failure record, not a qualified trading method.

![Planned qualification architecture](../figures/Fig-007-Two-Ways-CCC-and-Method-Qualification.png)

## 3. Candidate Method SOS and frozen contract

Before evaluation, register a versioned candidate containing:

| Contract element | Required content |
|---|---|
| Identity | UTN, version, source, parent and branch references |
| Structural definition | Triggering Pattern CCC, Triggering Zone, Impact CCC or Trajectory Channel |
| Recognition | Event segmentation, normalization, metric perspective, encoding and native verification versions |
| Decision | Supporting/opposing evidence policy, thresholds, conflict and abstention rules |
| Execution | Entry, exit, sizing, timing, order assumptions and risk limits |
| Scope | Instruments, sessions, granularity, applicability and known exclusions |
| Validation | Data snapshot, split manifest, baselines, cost model, acceptance and falsification criteria |
| Provenance | Evidence references, search history, candidate count and unresolved residuals |

A change to any decision-relevant field creates a new candidate version. A frozen evaluation references immutable versions of both the method and its validation contract.

## 4. Temporal Evidence Boundary

For a decision at time t, only observations whose availability time is at or before t may contribute to the decision. Occurrence time and availability time are distinct. A revised macroeconomic observation, a corporate-action adjustment or a delayed publication must be represented as it was knowable at the decision time.

Historical Impact Zones may label training examples but must never enter online triggering features. Event segmentation, normalization, CCC membership, embedding training, threshold selection and LLM retrieval are all subject to this boundary. A bar-close signal cannot assume execution at that same close unless a defensible order protocol establishes that possibility.

Each sample carries its feature interval, decision time, outcome interval and evidence references. Missing or delayed evidence produces an explicit unknown state rather than an invented value.

## 5. Chronological validation and contamination control

Use chronological discovery, development validation and protected final evaluation partitions. Within development, use walk-forward folds: fit only on information available before each evaluation window. Fit normalization statistics, CCCs, encoders and thresholds inside each training fold.

Purge training samples whose outcome or relevant information intervals overlap protected evaluation intervals. Apply an embargo where the dependence structure and overlapping windows justify it; determine its duration before evaluation. Random shuffling is not the default for temporal market observations.

Preserve point-in-time instrument membership, delistings, corporate actions and trading calendars when applicable. Record all attempted candidates and parameter searches. Multiple testing and adaptive search can manufacture apparent success; report selection-adjusted evidence where feasible and reserve a genuinely untouched final evaluation. If a protected result informs a new branch, that result becomes development evidence for the branch, not fresh independent confirmation.

## 6. Execution laboratory

The MVP uses a deterministic replay engine with a declared event clock. For each decision:

1. Materialize only the admissible observation snapshot.
2. Call the frozen method and record evidence, confidence and decision.
3. Apply risk and position constraints; record any rejection.
4. Submit a simulated order according to the execution contract.
5. Resolve fills using available subsequent market observations and the declared fill model.
6. Update positions, cash, costs and risk; retain unfilled orders and abstentions.
7. Archive realized outcomes and execution residuals.

Account for commissions, spread, slippage and, where relevant, financing, borrow fees and liquidity constraints. Avoid counting spread twice when simulated fill prices already include it. Bar-only data cannot establish intrabar order sequence; use conservative assumptions or mark the outcome ambiguous. Do not silently assume fills at favorable extrema.

For signed position q, entry price p_e and exit price p_x, a simple round-trip net P&L is `q × (p_x − p_e) − explicit costs`, with prices reflecting the declared fill model. Portfolio returns must use consistent capital and exposure accounting, including overlapping positions.

## 7. Two-Ways evidence and abstention

Supporting and opposing CCCs remain separately observable. A scalar net score must not erase conflict or lack of coverage.

| Supporting evidence | Opposing evidence | Candidate decision policy |
|---|---|---|
| High | Low | Eligible for risk and execution checks |
| Low | High | Reject |
| High | High | Conflict; abstain and localize |
| Low | Low | Unknown; observe or probe offline |

These are proposed policy states, not calibrated probabilities. Neutral outcomes, missing evidence and conflicting evidence are distinct. A qualification test must include non-triggered, rejected and abstained opportunities in its coverage accounting. Otherwise selective execution can conceal failure modes.

## 8. Independent qualification gates

The following gates are conjunctive for a declared deployment scope; exact numerical thresholds belong to SPEC-007 and a preregistered experiment manifest.

| Gate | Required evidence |
|---|---|
| G0 — Conformance | Complete frozen contract, reproducible identifiers and valid interfaces |
| G1 — Temporal integrity | No detected future leakage or protected-set contamination |
| G2 — Execution integrity | Feasible timing, costs, fills and position accounting |
| G3 — Evidence adequacy | Sufficient independent information, coverage and uncertainty reporting |
| G4 — Comparative utility | Prespecified net utility and risk requirements relative to relevant baselines |
| G5 — Robustness | Sensitivity, regime and cost stress tests within declared scope |
| G6 — Falsification | Counterexamples, failure boundaries and unresolved residuals documented |

Outcomes are PASS, FAIL or INCONCLUSIVE for each gate. Missing evidence is not a pass. A method qualifies only for its declared scope and version after all mandatory gates pass. Research usefulness may be recorded independently of trading qualification. A paper-trading qualification does not authorize real-money execution.

## 9. Dual evaluation scorecards

### 9.1 Trading performance

Report net return, maximum drawdown, risk-adjusted return (with sampling and annualization conventions), turnover, costs, exposure, fill rate, tail losses, regime stability and uncertainty. Compare with cash/no-trade, buy-and-hold where relevant, and simple momentum or mean-reversion baselines under comparable risk and execution assumptions. Report gross and net results separately.

### 9.2 Method-learning intelligence

Report time and compute to first qualified method; number of candidates attempted and rejected; falsification efficiency; residual localization accuracy on controlled ground truth; branch improvement on fresh evidence; method diversity; transfer success; negative transfer; and reproducibility of the discovery path. Report denominators, uncertainty and budget constraints.

A profitable simulation does not establish that the system learned a reusable method. Conversely, a negative trading result may still yield valuable falsification or localization intelligence. Neither scorecard substitutes for the other.

## 10. Bottom-up numerical illustration

The following is synthetic, hand-checkable evidence, not a market experiment. A frozen long-only candidate trades one share per non-overlapping opportunity. Assume executable entry at 100 and a fixed total round-trip cost of 0.30 per trade; no financing or overlapping exposure. The candidate has a predetermined abstention rule.

| Opportunity | Evidence state | Decision | Exit if executed | Net P&L |
|---|---|---|---:|---:|
| A | Supporting | Execute | 102.00 | +1.70 |
| B | Supporting | Execute | 99.00 | −1.30 |
| C | Conflicting | Abstain | — | 0.00 |
| D | Supporting | Execute | 100.20 | −0.10 |
| E | Unknown | Abstain | — | 0.00 |
| F | Supporting | Execute | 101.00 | +0.70 |

Gross P&L = 2.20; total costs = 1.20; net P&L = 1.00. Executed-trade win rate after costs = 2/4; execution coverage = 4/6. Break-even average round-trip cost is 2.20/4 = 0.55 under these fixed fills. At cost 0.60, net P&L becomes −0.20. Opportunity D illustrates a positive gross move that is negative after costs.

This tiny sample is inadequate for qualification. It cannot establish a robust advantage, and no portfolio return or annualized Sharpe ratio is inferred. B and D become candidate residuals for investigation; C and E remain in the opportunity population. Their hypothetical outcomes, if later examined, are labeled counterfactual and are not realized trading results.

## 11. Residual localization and controlled evolution

A failure report should distinguish candidate explanations rather than force a single cause:

- Structural residual: segmentation, normalization, metric, CCC or triggering definition mismatch.
- Context residual: omitted companion information, external events or regime change.
- Subject-intervention residual: possible adaptive behavior, crowding or competitive interaction; identity is not inferred from price alone.
- Execution residual: costs, liquidity, timing, fill assumptions or capacity.
- Statistical/governance residual: insufficient evidence, selection bias, leakage or contract violation.

BU-09 uses CDE to propose a localized, reversible Delta, preserving parent evidence and the old version. A branch must be independently evaluated; the parent remains unchanged. A detected intervention is a reason to investigate, suspend or propose a branch, not proof of its cause or the new method's validity.

## 12. Method lifecycle and requalification

| State | Meaning |
|---|---|
| Candidate | Proposed, not qualified |
| Under validation | Frozen version undergoing independent evaluation |
| Qualified active | Passed mandatory gates for a specified research/execution scope |
| Suspended | Confidence, data quality, risk or applicability concern blocks use |
| Branched | Lineage record identifies a derived candidate; no inherited qualification |
| Retired | No longer eligible for active use; evidence and reusable components retained |

A failed or inconclusive candidate retains its validation report and remains ineligible for active execution. A suspended method may return to active status only through the declared requalification procedure. Material changes to market scope, method definition, execution assumptions or risk policy require reassessment. Lifecycle transitions are auditable and must not erase historical failures.

## 13. BU interfaces and governance

| BU | Validation responsibility |
|---|---|
| BU-01 Event Representation | Point-in-time observation and event provenance |
| BU-02 Sentence Discovery | Admissible segmentation and opportunity population |
| BU-03 Structural Organization | Frozen normalization, metrics, CCCs and tree versions |
| BU-04 Encoding and Localization | Frozen calling policy and native verification coverage |
| BU-05 Method Discovery | Candidate proposal and search-history manifest |
| BU-06 Evidence and Falsification | Separate positive, negative, conflict and unknown evidence |
| BU-07 Execution and Independent Validation | Replay, scorecards, gate decisions and residual reports |
| BU-08 Method Intelligence Library | Immutable evidence references and lifecycle registry |
| BU-09 Method Evolution | Reversible Delta proposals and requalification requests |

Cross-cutting control planes govern temporal evidence, risk, confidence, budgets, human authorization and lifecycle. Validation standards may themselves be researched, but a revised standard is versioned and tested separately; it cannot retroactively rescue a failed candidate.

## 14. Proposed validation algorithm

```text
qualify(candidate, contract, protected_snapshot):
    verify_frozen_versions_and_access_boundaries()
    if conformance_or_temporal_integrity_fails:
        return FAIL with governance residual
    replay = execute_point_in_time(candidate, contract, protected_snapshot)
    if execution_integrity_fails:
        return FAIL with execution residual
    trading = compute_trading_scorecard(replay)
    learning = compute_learning_scorecard(discovery_and_lineage_logs)
    gates = evaluate_preregistered_gates(replay, trading, contract)
    report = archive(gates, trading, learning, counterexamples, residuals)
    if every mandatory gate passes:
        register_qualified_version_with_scope(report)
    else:
        register_nonqualification(report)
        relay_residuals_to_BU09(report)
    return report
```

The pseudocode is a conceptual contract, not runnable software. The learning scorecard is reported independently and cannot override a failed trading gate.

## 15. Comparative experiments and testable hypotheses

| Experiment | Comparison | Primary observation |
|---|---|---|
| E1 | Chronological leakage-safe pipeline vs deliberately contaminated synthetic control | Detection of invalid evidence and optimism bias |
| E2 | Idealized fills vs executable cost-aware replay | Execution sensitivity and qualification changes |
| E3 | Supporting-only vs Two-Ways CCC | False qualification, conflict handling and coverage |
| E4 | Fixed method vs residual-driven local branching | Fresh-window stability and branch cost |
| E5 | Human-seeded vs native vs hybrid discovery | Qualified-method yield per comparable budget |
| E6 | Generic LLM proposal loop vs structured method-learning loop | Repeated exploration cost, reproducibility and transfer |

Use matched data, comparable budgets and identical qualification criteria within each experiment. E1's contaminated control is an offline diagnostic, never an eligible method. E4 must evaluate branches on fresh evidence. E6 separates inference budget from access to architecture and prior knowledge; it does not establish claims about model-training scaling.

Hypotheses: independent qualification reduces false acceptance; explicit execution residuals improve failure localization; and a versioned falsification archive reduces repeated exploration cost. All are untested in MI-SESI v0.1.0. Negative results must be retained.

## 16. MVP progression and explicit limitations

MVP-0 establishes a single-instrument, single-scale deterministic replay and baseline. MVP-1 adds structural candidates and Two-Ways evidence. MVP-2 introduces independent qualification, registry and bounded branching. MVP-3 evaluates encoding-assisted calling without weakening the native baseline. MVP-4 adds companion information, regime and subject-intervention evidence.

Each stage is independently stoppable and auditable. The first release does not implement live execution, establish profitability, resolve causal attribution, or guarantee robustness under market adaptation. Sparse observations, overlapping samples, multiple testing, data revisions, market impact and unknown participant behavior remain material limitations. A real-money system would require separate operational, legal, risk and security review.

## 17. Related specifications, examples and relay

- [MI-SESI-006 — Triggering Pattern, Zone and Impact](MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md)
- [MI-SESI-007 — Two-Ways CCC and Method Discovery](MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md)
- [MI-SESI-008 — Human Method Inheritance and Native Discovery](MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md)
- [MI-SESI-010 — Residual-Driven Method Evolution](MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [EX-006 — Independent Execution and Validation Lab](../examples/EX-006-Independent-Execution-and-Validation-Lab.md)
- [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to future assets are planned repository-relative references. Relay opportunities include execution-model sensitivity, independent qualification services, competitive method decay, and cross-domain qualification contracts for AI Geometrics. The transferable object is the validation method and evidence governance, not a presumed equivalence between market replay and geological field validation.

**A method is not qualified because it has been discovered. It is qualified only within the boundaries established by independent evidence, executable conditions and explicit falsification.**
