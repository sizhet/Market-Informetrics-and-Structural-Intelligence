# MI-SESI-006 — Triggering Pattern, Zone, and Impact

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Proposed research architecture | **License:** Apache-2.0

## Abstract

A recognizable market pattern is not yet an executable or qualified trading method. This paper proposes a three-part temporal structural model separating the triggering pattern, triggering zone, and impact zone. Each component has its own metric perspective, evidence population, uncertainty, and evolution policy. Their joint organization enables candidate method discovery, Two-Ways CCC evidence accumulation, independent execution validation, and residual-driven method evolution. The architecture treats timing, normalization, outcome variability, and abstention as explicit intelligence responsibilities. No profitability or empirical superiority is asserted.

## 1. Research question and positioning

Can a system learn not only which historical shapes recur, but also when their evidence becomes actionable, what subsequent trajectories are plausible, and under which conditions the resulting method should be rejected or revised?

MI-SESI-002 establishes Event Language; MI-SESI-003 establishes normalization; MI-SESI-004 and 005 establish native organization and encoding-assisted localization. This paper connects those capabilities to BU-05 (Method Discovery and Proposal), with BU-06 and BU-07 retaining independent evidence and qualification responsibilities.

The proposed contribution is the explicit separation and co-evolution of three temporal structures, rather than a claim that pattern-based prediction or event studies are new.

## 2. Three-part temporal structural model

Represent a candidate trigger–impact instance as

`I = <P, Z, H; perspective, evidence, boundary, provenance>`

| Component | Responsibility | Typical representation |
|---|---|---|
| P — Triggering Pattern | Recognizable preceding structure | Event Sentence, CCC reference, native metrics |
| Z — Triggering Zone | Interval and conditions under which action may become eligible | Temporal bounds, confirmation, expiry, invalidation |
| H — Impact Zone | Subsequent outcome observation and evaluation | Trajectory Channel, outcome distribution, horizon |

The notation `<triggering pattern> [triggering zone] <impact zone>` denotes logical responsibilities, not necessarily three fixed-length disjoint windows. A pattern may continue developing during the triggering zone. Each decision must nevertheless use only evidence available at that decision time. The evaluated impact for a decision starts strictly after that decision, with execution outcomes measured from feasible fills.

![Triggering Pattern, Zone and Impact](../figures/Fig-006-Triggering-Pattern-Zone-and-Impact.png)

*Figure 006 (planned): three temporal structures, online evidence boundary, supporting and opposing outcomes, and local evolution paths.*

## 3. Triggering Pattern intelligence

P is an organized structural hypothesis, not a deterministic buy or sell instruction. It may contain trend segments, turning points, local slopes, amplitude relations, durations, event order, and protected features. Multiple overlapping Event Sentences may describe the same observations under different perspectives.

A pattern definition records its UTN, version, event grammar, native metric perspective, normalization policy, admissible deviations, evidence references, and applicability conditions. Euclidean encoding may retrieve candidates; native verification remains authoritative for structural matching.

Traditional patterns can seed P, while native discovery may produce structures with no familiar human name. Both enter the same qualification process (MI-SESI-008).

## 4. Triggering Zone intelligence

Z is a learnable decision region rather than a single retrospectively selected point. It defines:

- earliest eligibility and latest expiry;
- observable confirmation and invalidation conditions;
- permitted timing and amplitude tolerances;
- evidence sufficiency and uncertainty requirements;
- decision frequency, repeated-trigger policy, and abstention;
- execution feasibility constraints delegated to BU-07.

A candidate may transition through `observing -> eligible -> triggered`, or terminate as `invalidated`, `expired`, or `abstained`. These are instance states, distinct from the lifecycle of the method itself. A trigger is a proposal to the execution policy, not a guaranteed fill or a qualified method.

Z may be learned independently of P: a structurally stable pattern can have an unstable confirmation rule. Changing Z must create a versioned candidate and require fresh validation.

## 5. Impact Zone and Trajectory Channels

H records the conditional distribution of subsequent trajectories, not merely the average return. Useful descriptors include direction, magnitude, time to threshold, maximum favorable and adverse excursion, volatility, reversals, and terminal outcome. Economic evaluation additionally includes feasible execution prices, costs, liquidity, and risk.

For a long-side illustrative outcome, a gross return at horizon h is `r(h) = price(t_fill+h)/price(t_fill)-1`. Short-side and other instruments require their own execution and payoff contracts. No fill means no realized trade return; it is retained as an execution outcome, not silently discarded.

An Impact CCC may organize recurring response structures, while a Trajectory Channel preserves multiple plausible paths and their empirical support. Adverse, neutral, censored, and missing outcomes must remain distinguishable. A channel is not a confidence guarantee or a prediction interval unless separately calibrated.

## 6. Temporal Evidence Boundary

For every decision at time t, the admissible information set contains only records whose availability time is at or before t. Event occurrence time, publication time, ingestion time, and revision time may differ. A historical segmentation using a future turning point cannot be replayed as an online event before that turning point becomes observable.

All fitted transformations, CCC definitions, encoding indexes, thresholds, and method selection policies must be constructed from permitted training data and frozen or updated under a declared causal protocol. H may label historical training instances after outcomes mature; it must not enter the features used to trigger those same instances. Unmatured labels are excluded from fitting until available.

Use chronological partitions, purge overlapping label windows across partitions, and apply an appropriate embargo where dependence warrants it. Keep final evaluation data separate from repeated method search. Store the decision-time evidence snapshot and all relevant versions.

## 7. Joint structural organization and Two-Ways evidence

Maintain four logical structures:

| Structure | Role |
|---|---|
| Positive Triggering CCC | Pattern/context instances supporting a declared method hypothesis |
| Negative Triggering CCC | Relevant instances opposing that hypothesis |
| Triggering Zone CCC | Common confirmation, timing, expiry and invalidation structures |
| Impact CCC / Trajectory Channel | Conditional outcome structures, including adverse and neutral paths |

Positive and negative membership is relative to a specific hypothesis and outcome contract, not intrinsic to a price shape. Neutral or insufficient observations remain explicit. Structural similarity does not imply functional or economic equivalence.

BU-06 evaluates support and opposition separately. Strong support with weak opposition may justify a candidate proposal; strong opposition may reject it; strong support and opposition indicate conflict requiring localization; weak evidence in both directions indicates uncertainty. Evidence thresholds and sample adequacy must be specified and validated. Neither the absence of opposition nor a high similarity score establishes confidence by itself.

## 8. Metric perspectives and X–Y alignment

P, Z, and H need not share the same metric. P may emphasize shape and event relations; Z may emphasize landmark timing, confirmation slope, and delay; H may emphasize economically relevant magnitude, duration, and adverse excursion.

A candidate historical comparison can use `D_joint = a D_P + b D_Z + c D_H`, with nonnegative weights and compatible scaled components. This is a research dissimilarity, not necessarily a mathematical metric. At online decision time D_H is unavailable for the current instance; only P, observed Z, and previously learned conditional outcome summaries may be used.

Normalization must preserve native duration, amplitude, protected landmarks, and transformation residuals. Identical normalized shapes may have different economic or dynamic significance. See MI-SESI-003 and SPEC-002.

## 9. Bottom-up illustration (synthetic)

Consider a hypothetical long-side candidate with five observed prices forming a simple two-trough structure. All numbers are invented for manual verification.

| Time | Price | Interpretation |
|---|---:|---|
| 0 | 100 | Initial level |
| 1 | 96 | First trough |
| 2 | 99 | Intermediate rebound |
| 3 | 96.5 | Second trough candidate |
| 4 | 100 | Confirmation observation |
| 5 | 100.2 | Assumed feasible fill |
| 6 | 102 | Impact observation |
| 7 | 99 | Impact observation |
| 8 | 103 | Terminal observation |

Let P contain observations 0–3, with the second trough confirmed only when later evidence becomes available. Let Z permit confirmation at time 4 or 5 if the observed price exceeds 99.5, with expiry at 5. At time 4 the threshold is met; a hypothetical next-observation fill occurs at 5. The fill assumption is illustrative, not a market execution guarantee. H observes times 6–8.

The trough difference is 0.5 price units; the terminal gross return is `(103/100.2)-1 = 2.7944%`. The observed adverse excursion from fill is `(99/100.2)-1 = -1.1976%`. With an illustrative round-trip cost of 0.20 percentage points of entry notional, net return is approximately 2.5944% under this simplified contract.

A second instance with the same observations through time 5 but terminal price 97 yields approximately -3.1936% gross return. It may provide opposing evidence under a declared positive-return hypothesis. The two instances are indistinguishable at decision time from the stated inputs; the system must not retrospectively invent a discriminating feature. Further evidence or a broader population may reveal a useful distinction, or the ambiguity may remain unresolved.

## 10. Candidate discovery algorithm

```text
for each causally available Event Sentence:
    retrieve candidate pattern structures (native or two-phase calling)
    verify native pattern evidence and applicable perspective
    update observable triggering-zone state
    if eligible and not expired or invalidated:
        record decision snapshot and candidate action
        apply independent execution and risk contract
    else:
        record rejection, expiry, observation or abstention

when historical or prospective impact windows mature:
    attach outcomes without rewriting decision snapshots
    organize positive, negative, neutral and unknown evidence
    propose localized changes to P, Z or H
    register each change as a new candidate method version
    submit to independent falsification and validation
```

Discovery may also work backward from historical impact populations to propose preceding patterns. Such outcome-conditioned search is permitted only in discovery data and must be tested forward on the full eligible population, including failures and non-events. Overlapping instances require explicit dependence handling and deduplication policies.

## 11. From temporal structure to Method SOS

A Method SOS links P, Z, and H with source, UTN, version, applicability, normalization and metric perspectives, evidence, execution/exit contract, validation history, residuals, parent/branch references, and lifecycle state. A structural candidate becomes a qualified method only after the independent protocol of SPEC-007. Qualification is conditional on the tested domain and does not guarantee future performance.

LLMs may propose event descriptions, traditional pattern seeds, candidate zone rules, alternative impact hypotheses, and counterexamples. Their output is a proposal, not a substitute for native evidence, reproducible execution, or independent validation.

## 12. Residual-driven local evolution

| Observed residual | Candidate localization | Possible constrained Delta |
|---|---|---|
| Repeated shape mismatch | P / metric / normalization | Refine protected landmark or split pattern CCC |
| Correct shape but premature confirmation | Z | Revise confirmation or expiry |
| Correct trigger but heterogeneous responses | H / context | Split impact channel or revise horizon |
| Simulated gain disappears after costs | Execution | Reassess feasibility; suspend candidate |
| New unexplained directional behavior | Subject/context hypothesis | Investigate companion evidence and candidate branch |

These are competing hypotheses, not automatic diagnoses. CDE changes are versioned, reversible where applicable, and constrained by evidence. A changed component does not inherit the parent's qualification automatically. Preserve the parent, failed branches, and explicit leftovers. Subject intervention is an inference problem; a price anomaly alone cannot establish a particular actor or intent (MI-SESI-011).

## 13. Brain Unit interfaces

BU-01/02 supply causal events and sentences; BU-03 supplies native structural organization and normalization; BU-04 supplies candidate localization and coverage information; BU-05 proposes P–Z–H method structures; BU-06 maintains supporting/opposing evidence and falsification; BU-07 independently evaluates execution and qualification; BU-08 archives versioned methods; BU-09 localizes residuals and proposes evolution. Feedback is allowed, but validation evidence must not be silently recycled into a supposedly untouched test.

## 14. Validation and falsification program

Compare under matched data, candidate-search budgets, cost assumptions, and chronological evaluation:

1. Fixed pattern and fixed trigger/horizon baseline.
2. Learned P with fixed Z and H.
3. Fixed P with learned Z.
4. Learned P and Z with a fixed outcome contract.
5. Joint P–Z–H organization with Two-Ways evidence.
6. Joint organization with residual-driven local branching.

Evaluate trigger precision/coverage under declared labels, outcome calibration, false-trigger rate, abstention, net returns, drawdown, turnover, stability across regimes, discovery cost, and localization/branching efficiency. Compare with simple non-pattern baselines, including no-trade and suitable market exposure or simple momentum/reversion policies. Fix primary economic evaluation endpoints before testing; learning H must not move the evaluation goalposts. Account for multiple testing, selection bias, overlapping observations, and realistic transaction costs.

Falsify the proposed advantage if separation or joint organization fails to improve relevant held-out measures at comparable cost, or if apparent improvements vanish under causal replay. Report negative results and uncertainty, not just successful methods.

## 15. MVP boundaries and explicit residuals

Start with one instrument, one sampling scale, fixed causal segmentation, a small set of pattern candidates, bounded trigger zones, and fixed evaluation horizons. Add multiple impact channels, learned timing, encoding, companion information and subject-aware branches only after the native loop is reproducible.

Open residuals include identifiability of mechanisms, nonstationarity, rare events, dependence among overlapping patterns, zone-boundary ambiguity, calibration under drift, cost/capacity limits, and the contribution of each learned component. Historical association is not causal identification. No live trading deployment or profitability is established by this specification.

## 16. Related specifications, examples and Relay

- [MI-SESI-002 — Market Event Language](MI-SESI-002-Market-Event-Language-and-Representation.md)
- [MI-SESI-003 — XY Normalization](MI-SESI-003-XY-Normalization-and-Structural-Alignment.md)
- [MI-SESI-004 — Metric Distance and Structural Organization](MI-SESI-004-Metric-Distance-and-Structural-Organization.md)
- [MI-SESI-005 — CCC Encoding](MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md)
- [MI-SESI-007 — Two-Ways CCC and Method Discovery](MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md)
- [SPEC-004 — Triggering Pattern and Impact Contract](../specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [EX-005 — Two-Ways Triggering Method Learning](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md)
- [EX-006 — Independent Execution and Validation Lab](../examples/EX-006-Independent-Execution-and-Validation-Lab.md)
- [EXT-002 — Residual-Driven Companion Information Integration](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md)

Related research foundations: [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), and [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence). Future Relay may generalize temporal trigger–impact structures to industrial monitoring, robotics and spatial indicator–outcome structures in AI Geometrics, subject to domain-specific validation. Links to planned repository assets become active as those assets are generated.

## 17. Conclusion

A triggering pattern describes what is recognizable; a triggering zone describes when the available evidence may justify action; an impact zone describes what follows and how the hypothesis is evaluated. Their separation enables localized learning, while their joint evidence organization supports method discovery and evolution.

**A recognizable pattern is not a qualified method. The intelligence lies in learning its actionable conditions, conditional consequences, and boundaries of validity.**
