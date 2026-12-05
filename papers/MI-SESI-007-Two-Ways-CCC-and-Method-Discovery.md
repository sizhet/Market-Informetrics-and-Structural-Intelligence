# MI-SESI-007 — Two-Ways CCC and Method Discovery

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Proposed research architecture | **License:** Apache-2.0

## Abstract

This paper proposes a Two-Ways CCC mechanism for discovering, challenging and evolving market methods. Instead of treating a recognizable price pattern as a sufficient trading signal, the system organizes supporting and opposing populations, localizes their structural differences, and proposes conditional trigger–impact methods. Positive and negative evidence remain independently addressable; conflict and ignorance are not collapsed into a single similarity score. Differential trees, native metric perspectives, constrained delta evolution (CDE), and independent execution validation jointly support a growing Method Intelligence Library. The proposed mechanism is an application of Structural Intelligence (SI), not a demonstrated profitable trading strategy.

## 1. Research question and positioning

Can a system learn not only which market structures recur, but also the conditions under which a proposed method succeeds, fails, becomes ambiguous, or should be suspended? MI-SESI treats this as a method-discovery problem rather than merely a binary classification problem.

The central hypothesis is that explicit, independently callable supporting and opposing CCC structures can improve failure localization and method evolution relative to a one-sided pattern library. Conventional supervised learning already uses positive and negative examples; the proposed research delta is the persistent structural organization, evidence drilldown, local revision and reuse of those populations as method intelligence. Comparative advantage remains to be tested.

## 2. From structural similarity to functional evidence

The preceding [trigger–impact model](MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md) separates a triggering pattern P, triggering zone Z and impact zone I. A method candidate M adds a metric perspective, normalization policy, execution and exit rules, applicability conditions, and a qualification contract.

A historical occurrence similar to P is not automatically evidence supporting M. Support depends on the declared trigger, feasible execution, outcome horizon, costs, risk constraints and applicable context. A geometrically similar occurrence can oppose the proposed method; a geometrically different occurrence may support a related method under another perspective.

For each candidate, freeze the outcome contract before evaluating its designated validation population. Define support, opposition, neutral outcomes and unresolved observations explicitly. A failed data feed is not evidence of a failed market method.

## 3. Two-Ways CCC structural model

![Proposed Two-Ways CCC and method qualification architecture](../figures/Fig-007-Two-Ways-CCC-and-Method-Qualification.png)

*Figure 7. Supporting and opposing evidence drive candidate discovery and falsification; independent validation controls qualification. Planned figure.*

Four related structural roles are proposed:

| Structure | Responsibility |
|---|---|
| Positive Triggering CCC | Organize pre-trigger structures associated with supporting outcomes under a specified method contract. |
| Negative Triggering CCC | Organize comparable pre-trigger structures associated with opposing outcomes. |
| Triggering Zone CCC | Organize confirmation, timing, invalidation and expiration conditions. |
| Impact CCC / Trajectory Channel | Organize subsequent outcome trajectories, dispersion, risk and alternative branches. |

These are logical roles, not necessarily four physical data stores. Each CCC retains its identity, perspective, membership, representative structures, evidence references, version and residuals. Supporting and opposing structures may overlap in feature space without assigning contradictory labels to the same observation under the same frozen contract.

Neutral and unresolved populations remain available for coverage checks and further investigation. Exclusion from expensive discovery does not imply exclusion from the evidence population.

## 4. Evidence records and temporal boundaries

An occurrence record should include an immutable occurrence identifier, instrument, observation interval, decision time, availability timestamps, source references, feature and normalization versions, trigger status, execution assumptions, outcome horizon, outcome label and uncertainty flags.

Historical impact information may be used to construct training labels after the horizon closes. Online calling may use only information available at the decision time. CCC membership, feature scaling, embedding training, thresholds and confidence calibration must respect the same boundary. Retrospectively confirmed turning points cannot be treated as contemporaneously known events.

Overlapping Event Sentences may share observations. Record their dependence groups; do not count repeated slices of one episode as independent evidence. Retain missing, censored and ambiguous outcomes separately.

## 5. Bidirectional calling and confidence

For a query q and candidate M, retrieve supporting and opposing neighbors using the declared native perspective. Encoding may accelerate candidate calling, but native verification remains authoritative for the declared matching contract.

Let s+(q,M) and s−(q,M) denote separately estimated support and opposition scores. For an initial implementation, each can be a weighted mean of verified neighbor similarities within its respective evidence population, with weights fixed on discovery data. Report sample coverage, effective evidence count, recency, dependence and uncertainty alongside each score. An empty or inadequate population produces an unavailable score, not zero opposition. These scores are not probabilities of profit unless independently calibrated for that purpose.

| Support | Opposition | Proposed interpretation |
|---|---|---|
| High | Low | Candidate for further qualification or, if already qualified, execution checks. |
| Low | High | Reject the current candidate under this perspective. |
| High | High | Structural conflict: localize differences, investigate or abstain. |
| Low | Low | Insufficient recognition: observe, probe or abstain. |
| Unavailable | Any | Evidence insufficiency; no automatic qualification. |

Thresholds and minimum coverage are method-specific, versioned and selected without access to the final test population. High support alone never authorizes a trade. Risk and execution controls remain separate.

## 6. Differential localization of opposing populations

A useful opposition CCC is more than a collection of losing trades. It can reveal where a proposed method ceases to generalize. Compare matched supporting and opposing occurrences using differential trees and native evidence.

Candidate differences include amplitude, slope, duration, landmark alignment, trigger delay, confirmation strength, volatility, companion information and subject-behavior indicators. Search first for a small, interpretable distinction under the existing perspective. If no stable distinction is found, retain an explicit residual rather than inventing a rule.

A differential node may organize a candidate distinction, its supporting and opposing populations, uncertainty, inherited constraints and unresolved OTHERS. Node and link intelligence can support local metric selection and evidence calling. A split must demonstrate value on independent data before it becomes a qualified method distinction.

## 7. Active method discovery

Two-Ways CCC enables several candidate-generation operations:

- **Positive closure:** identify recurring structures and conditional impact channels among supporting occurrences.
- **Negative localization:** identify shared characteristics of failures and candidate invalidation conditions.
- **Contrastive discovery:** propose a discriminating condition from differences between matched populations.
- **Structural transfer:** imitate a qualified method's structure in another instrument, granularity or perspective without inheriting its confidence.
- **Opposition reuse:** investigate whether a stable failure population supports a distinct method under a separately defined outcome contract. Failure of a long method does not establish profitability of a short method.
- **Unknown-space probing:** sample poorly covered structures to reduce uncertainty, subject to a research budget.

Human-seeded, LLM-proposed and native SI-discovered candidates enter a common qualification process. Their provenance remains explicit. See [MI-SESI-008](MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md).

## 8. Compositional Two-Ways evidence

A method can call multiple CCCs rather than depend on a single pair. For example, a candidate may require pattern support AND trigger confirmation, while opposing evidence from an invalidation CCC or a context CCC may veto it. Alternative valid perspectives may be combined by an explicitly defined OR operation.

Represent such combinations as versioned Boolean or graded evidence expressions with declared semantics. In an MVP, use three-valued logic (true, false, unknown) and explicit conflict flags; an unknown prerequisite cannot silently become true. A graded composition requires a separately specified aggregation and calibration policy. Correlated CCC calls must not be multiplied as though they were independent probabilities.

The expression itself is a learnable method component. Record the calling path, evidence sources, short-circuit behavior, cost and residuals. Changes to composition require revalidation. This provides a domain-specific relay to Growing Rule and Method Intelligence (GRMI).

## 9. Bottom-up numerical illustration

Consider a synthetic breakout candidate. Its frozen contract requires a confirmed trigger, a fixed horizon and a net return above 0.5% for support; a net return below −0.5% is opposition; intermediate returns are neutral. Assume all six triggers are executable and returns already include simulated costs. These assumptions are illustrative, not market findings.

| Occurrence | Native pattern similarity | Confirmation strength | Net return | Evidence |
|---|---:|---:|---:|---|
| A | 0.92 | 0.80 | +1.2% | Support |
| B | 0.88 | 0.75 | +0.9% | Support |
| C | 0.90 | 0.30 | −1.1% | Opposition |
| D | 0.86 | 0.35 | −0.8% | Opposition |
| E | 0.91 | 0.55 | +0.1% | Neutral |
| F | 0.87 | 0.85 | −0.7% | Opposition |

With equal weights, the illustrative support similarity is (0.92 + 0.88)/2 = 0.90; opposition similarity is (0.90 + 0.86 + 0.87)/3 ≈ 0.877. Under a hypothetical high threshold of 0.85, both are high. The sample is far too small for qualification; the scores merely demonstrate structural conflict.

A candidate split at confirmation strength ≥ 0.70 retains A, B and F: two supporting outcomes and one opposing outcome. C and D fall below the split; E remains neutral and below the split. The proposed distinction reduces some observed opposition but does not eliminate it. F becomes an explicit residual for further investigation. The split was discovered on these six records and must not be evaluated as an out-of-sample success on the same records.

## 10. Residual-driven method evolution

Use CDE to propose a constrained local delta rather than immediately replace the entire method. A delta may revise the trigger zone, normalization policy, metric perspective, evidence expression, applicability boundary or impact horizon.

Distinguish structural residuals, context residuals and subject-intervention residuals. These are competing or overlapping explanations, not mutually exclusive ground-truth labels. A suspected intervention can motivate a candidate branch, but does not prove an actor's identity or intent.

Archive the parent version, delta, affected evidence, rationale, constraints, expected improvement and rollback path. Evaluate the branch against its parent and a no-change baseline. Reject, retain as unresolved, or qualify the branch through independent validation. Do not overwrite the parent's historical record.

## 11. BU-05 and BU-06 algorithmic skeleton

```text
INPUT: versioned discovery population, frozen outcome contract,
       native perspectives, candidate sources, research budget

1. Propose candidate trigger–impact structures (BU-05).
2. Label completed discovery occurrences under the contract.
3. Construct supporting, opposing, neutral and unresolved populations.
4. Organize CCCs and differential trees through BU-03.
5. Retrieve candidates through BU-04; verify in native space.
6. Compute separate evidence scores, coverage and conflict flags (BU-06).
7. Localize residuals; propose bounded candidate deltas (BU-09).
8. Freeze candidate versions and submit to independent BU-07 validation.
9. Record qualification decisions and evidence in BU-08.
10. Continue only within declared iteration and resource limits.

OUTPUT: candidate Method SOS records, evidence structures,
        residuals, validation requests and provenance
```

BU-01 and BU-02 supply temporally valid Event and Event Sentence records. BU-03 owns structural organization and normalization services; BU-04 owns calling and native verification. BU-05 proposes methods; BU-06 organizes evidence and falsification; BU-07 controls independent execution validation; BU-08 maintains the registry; BU-09 manages evolution. These are logical responsibilities, not mandatory process boundaries.

LLMs may propose distinctions, translate historical methods into candidate contracts, and summarize residuals. They must not fabricate evidence, change held-out labels or grant qualification.

## 12. Method SOS and lifecycle

A candidate Method SOS records UTN, version, source, applicability, normalization and metric perspectives, triggering pattern and zone, impact channel, supporting and opposing CCC references, evidence expression, execution and exit rules, validation history, confidence and uncertainty, residuals, parent/branch links and lifecycle state.

Use the lifecycle candidate → under validation → qualified active, with suspension, branching and retirement governed by explicit transitions. A branch is a new candidate; suspension is not proof of permanent invalidity. Qualification is conditional on a declared market scope and validation contract, not a universal guarantee. See [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md).

## 13. Independent validation and falsification

The discovery loop must not repeatedly consult the final test set. Use chronological discovery, development and held-out evaluation partitions; purge or embargo overlapping feature/outcome windows where necessary. Fit transformations and evidence structures only on allowed data. Model feasible fills, costs, latency and risk; document missing data and survivorship effects.

Evaluate at least these proposed experimental arms under comparable data and search budgets:

| Arm | Mechanism |
|---|---|
| A | One-sided pattern matching |
| B | Conventional supervised positive/negative classifier |
| C | Static Two-Ways CCC |
| D | Two-Ways CCC with differential localization |
| E | D plus constrained method branching |
| F | E plus compositional evidence calling |

Compare net performance and drawdown alongside discovery cost, false qualification rate, coverage, conflict detection, failure localization accuracy (where ground truth exists), branch stability and transfer cost. Report uncertainty, repeated-search effects and negative results. Synthetic ground truth tests localization; real-market evaluation tests conditional utility, not necessarily causal attribution.

## 14. Testable hypotheses and failure conditions

The principal hypothesis is that explicit Two-Ways CCC organization improves falsification and residual localization at comparable cost. Secondary hypotheses concern stable local branching, reuse of opposition structures and compositional calling. These refine H03 and relate to H08 in the repository's research program.

The proposal is weakened if ordinary classifiers match or exceed its localization and evolution utility at lower cost; if opposing CCCs merely duplicate labels without reusable structure; if discovered splits fail independent evaluation; or if evidence composition increases false confidence. Preserve these outcomes as research evidence rather than relaxing qualification standards after the fact.

## 15. Limitations and explicit residuals

Sparse opposition evidence, regime drift, correlated occurrences, nonstationary execution costs, encoding omissions, normalization-induced folding and multiple testing can all undermine the mechanism. Two-Ways CCC cannot resolve observational non-identifiability by itself. Supporting and opposing populations may be unstable or incomparable across perspectives. No universal scoring formula, threshold or branching policy is established here.

MVP implementation should begin with one instrument, one granularity, fixed perspectives and simple evidence contracts. Add dynamic composition, companion information and subject intelligence only after the native loop is independently testable.

## 16. Related specifications, examples and relay

Internal links below refer to the planned v0.1.0 repository assets; some may not yet exist during staged generation.

- [MI-SESI-004 — Metric Distance and Structural Organization](MI-SESI-004-Metric-Distance-and-Structural-Organization.md)
- [MI-SESI-005 — CCC Encoding and Two-Phase Localization](MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md)
- [MI-SESI-009 — Execution, Validation and Method Qualification](MI-SESI-009-Execution-Validation-and-Method-Qualification.md)
- [MI-SESI-010 — Residual-Driven Method Evolution](MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [EX-005 — Two-Ways Triggering Method Learning](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md)
- [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md)

Research lineage: [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), and [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications). These are conceptual inheritance references, not empirical validation of MI-SESI.

Future relay opportunities include opposition-population reuse, adaptive evidence budgets, cross-domain transfer to AI Geometrics, and competitive method evolution. General-purpose theory should be developed in appropriately scoped independent research repositories rather than duplicated here.

## 17. Conclusion

**Supporting evidence suggests where a method may work; opposing evidence helps discover where, why and how its validity may end. Their structural differences provide a source of new method intelligence.**

Two-Ways CCC is proposed as a persistent, callable evidence organization for discovery, falsification and evolution. Its value must be established through independent experiments, not inferred from architectural elegance. A method that learns to abstain, localize its failures or propose a testable branch can contribute to growing intelligence even when no profitable trading method is qualified.
