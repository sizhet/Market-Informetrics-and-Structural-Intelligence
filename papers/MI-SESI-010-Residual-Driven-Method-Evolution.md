# MI-SESI-010 — Residual-Driven Method Evolution

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Proposed research architecture | **License:** Apache-2.0

## Abstract

A market method is neither permanently valid nor necessarily worthless after failure. Its residuals may reveal deficiencies in representation, normalization, structural recognition, contextual coverage, execution, or assumptions about interacting subjects. This paper proposes a residual-driven method evolution loop in which failures and unresolved evidence become explicit research objects. Dynamic Growing Method Learning and Iterative Falsification/Localization (DGML-IFL), Constrained Delta Evolution (CDE), Two-Ways CCC, Differential Trees and versioned Method SOS records provide the proposed structural foundation. Evolution is constrained by independent validation, temporal evidence boundaries, resource budgets and reversible lifecycle transitions. The objective is to learn how to improve methods, not merely to optimize historical trading returns. No empirical superiority or profitability is claimed.

## 1. Research question and scope

How can a system learn from the difference between what a method expects and what actually occurs, without confusing retrospective explanation with prospective intelligence?

MI-SESI treats a residual as a candidate source of intelligence rather than an instruction to modify a method. A failed trade alone is not sufficient evidence of a defective method; a profitable trade alone is not evidence of correctness. Residuals must be localized, compared against competing explanations, and tested under a frozen qualification contract.

This paper specifies the market-facing evolution architecture. Detailed subject inference belongs to MI-SESI-011; general normalization research is reserved for the proposed NISSA program.

## 2. Position in the nine-BU architecture

BU-09 (Method Evolution) coordinates the evolution loop. BU-08 preserves immutable method versions and lineage; BU-07 independently evaluates candidates; BU-06 organizes supporting and opposing evidence. BU-09 may call BU-01 through BU-05 to investigate representation, segmentation, normalization, native organization, encoding or method proposal defects.

The logical calling path is:

```text
Observation / validation result
  -> Residual registration (BU-06 / BU-07)
  -> Localization and competing explanations (BU-09)
  -> Targeted calls to relevant BUs
  -> Constrained Delta / candidate branch (BU-09)
  -> Candidate registration (BU-08)
  -> Independent qualification (BU-07)
  -> Lifecycle decision and evidence archive (BU-08)
  -> Continued observation
```

This is a multi-center feedback architecture, not a mandatory linear pipeline. LLMs may propose explanations and deltas but cannot confer qualification.

## 3. Residual as a first-class research object

A residual is a documented discrepancy between an expectation, a contract or a structural relation and the available evidence. Its representation should include:

| Field | Responsibility |
|---|---|
| Residual UTN | Stable identity and type |
| Method reference | Exact method version and perspective |
| Expected / observed | Comparable quantities or structural statements |
| Evidence references | Native observations, provenance and availability times |
| Localization candidates | Affected nodes, links, paths, BUs or assumptions |
| Severity and uncertainty | Operational significance and evidence quality |
| Competing explanations | Supporting, opposing and unresolved evidence |
| Status | Open, under investigation, localized, addressed or unresolved |
| Lineage | Related residuals, candidate deltas and validation records |

Residuals may be numerical, structural, semantic or operational. A numerical discrepancy must be interpreted relative to the method's predictive distribution or tolerance, not simply its point estimate.

## 4. Residual taxonomy and localization

Three principal explanatory families organize the initial Differential Tree:

- **Structural residual:** event definition, segmentation, X–Y normalization, metric perspective, CCC membership, encoding or trigger–impact mismatch.
- **Context residual:** missing companion lines, external events, regime variables or interactions between contextual factors.
- **Subject intervention residual:** evidence consistent with changing participant behavior, strategic interaction, crowding or adaptive competition.

Execution residuals (cost, latency, liquidity, fills and capacity) and validation residuals (leakage, sampling error, multiple testing or protocol defects) are cross-cutting diagnostic categories. They must not be disguised as predictive failures. Multiple families may explain one observation; OTHERS retains unresolved or novel explanations.

Localization proceeds from method to component, node, link and calling path where evidence permits. The system should prefer a small, testable explanation to a broad untestable narrative, without assuming that the smallest explanation is true.

## 5. Two-Ways CCC as a localization mechanism

For each proposed explanation, organize supporting and opposing populations under an explicit perspective. Preserve neutral, conflicting and unknown observations rather than forcing binary membership. Distinguish evidence against the trading method from evidence against an explanation of its failure.

For example, failed breakout instances may cluster under high volatility. Successful high-volatility instances are essential opposing evidence against a blanket volatility explanation. A narrower interaction involving liquidity or market regime may be proposed, but must be tested separately.

Confidence in an explanation and confidence in a trading method are distinct quantities. Neither is automatically a calibrated probability. Correlated or overlapping evidence must not be counted as independent support.

## 6. Constrained Delta Evolution

Let a frozen method version be M, and let a candidate delta be d. The candidate M' = Apply(M,d) is a new version, not an overwrite of M. A delta may change one or several explicitly identified components: normalization policy, metric weights, CCC membership rule, trigger condition, impact horizon, applicability domain or execution policy.

Each delta records preconditions, affected components, expected benefit, protected invariants, computational cost, evidence references and a rollback reference. The admissible delta space is bounded by the research budget and the method contract. Qualification thresholds and validation data cannot be changed merely to rescue a failed candidate.

The initial MVP should prefer single-component changes and bounded parameter ranges. Joint changes are permitted when interactions are the research question, with appropriate controls and explicit attribution uncertainty.

## 7. Evolution decisions and method lineage

| Decision | Meaning |
|---|---|
| Retain | Evidence does not justify a change |
| Observe / abstain | Uncertainty or risk warrants more evidence or no execution |
| Repair | Propose a local correction within the intended applicability domain |
| Branch | Propose a distinct method for a narrower or different domain |
| Merge | Propose consolidation of independently characterized methods |
| Suspend / retire | Remove execution eligibility while retaining evidence and lineage |

Repair, branch and merge create candidates requiring independent qualification. A branch does not inherit the parent's validated status. A merge must preserve provenance and be reversible at the registry level. Rollback restores a prior specification, not historical market conditions or executed trades; restored execution eligibility requires current applicability checks.

## 8. Residual-driven companion information integration

The MVP begins with a single price series. Additional information should enter through explicit research questions rather than uncontrolled feature accumulation. A companion index, volume series, interest-rate announcement or other event stream may explain a residual, oppose an existing method or suggest a new branch.

![Residual-driven information integration](../figures/Fig-009-Residual-Driven-Information-Integration.png)

*Figure 009 (planned): Progressive integration of companion information through residual localization, candidate plugins and independent validation.*

A plugin declares its source, observation and availability timestamps, alignment rules, missing-data behavior, cost and permitted use. Its incremental contribution is tested against a price-only baseline and plausible alternative explanations. A plugin may be retained, restricted to a branch, rejected or left unresolved. Later research may also permit proactive discovery from companion streams; the initial residual-first policy is a resource-control choice, not a universal law.

## 9. Subject intervention and competitive evolution

Market observations can be generated by adaptive subjects as well as environmental changes. An unexplained pattern shift is not proof of manipulation or evidence of a specific actor. BU-09 may call subject-intelligence plugins to evaluate behavioral hypotheses and alternative explanations.

The first operational use of subject evidence is confidence control: abstain, suspend, reduce permitted exposure under a predefined risk policy, or request revalidation. New predictive branches require independent evidence. Identity attribution requires evidence beyond price-pattern similarity. See MI-SESI-011 and EXT-003 for the inverse problem and EXT-004 for competitive method decay.

## 10. Method decay and lifecycle governance

Distinguish statistical decay (an initially spurious result), environmental decay, crowding, competitive adaptation, execution deterioration and self-induced market impact. These are candidate mechanisms, not mutually exclusive diagnoses.

BU-08 records candidate, under-validation, qualified-active, suspended, branched and retired states. Branch lineage is recorded separately from execution eligibility: a parent may remain active within its qualified domain while a child is evaluated. Monitoring thresholds are predefined; repeated monitoring requires sequential-testing or other multiplicity controls. A retired method's components may remain useful for transfer, even when its trading contract is no longer valid.

## 11. Bottom-up illustrative example

Consider a hypothetical long breakout method with a frozen five-bar impact horizon and round-trip cost of 0.20 percentage points. All numbers below are synthetic and represent gross returns before that cost.

| Discovery case | Companion volatility flag at trigger | Gross return (%) | Net return (%) |
|---|---|---:|---:|
| A | Low | 1.20 | 1.00 |
| B | Low | 0.80 | 0.60 |
| C | High | -0.70 | -0.90 |
| D | High | -0.50 | -0.70 |
| E | High | 0.90 | 0.70 |
| F | Low | -0.40 | -0.60 |

Mean net return is 0.10/6 = 0.0167% (the six net returns sum to 0.10%). Low-volatility cases average 1.00/3 = 0.3333%; high-volatility cases average -0.90/3 = -0.30%. Case E opposes the hypothesis that high volatility always invalidates the method; case F opposes the hypothesis that low volatility guarantees success.

A candidate delta restricts execution to the low-volatility domain, using a flag computed exclusively from information available at trigger time. This is a branch hypothesis, not a qualified improvement. Its apparent discovery-sample gain may be selection bias. Compare the frozen parent and branch on later untouched observations, including abstentions, opportunity cost, risk, coverage and execution costs. If independent evidence fails to support the branch, reject or retain it as unresolved. Do not repeatedly tune it against the same test set.

## 12. BU-09 algorithmic skeleton

```text
EVOLVE(method_version, residual_batch, budget):
    register residuals with provenance and availability times
    check protocol integrity and immediate risk constraints
    if protocol invalid: quarantine affected results; return
    generate competing localization hypotheses within budget
    collect supporting, opposing and unknown evidence
    if evidence insufficient: archive unresolved; observe or suspend
    else:
        propose bounded deltas with protected invariants
        register each candidate and its parent lineage
        freeze candidate and independent evaluation contract
        call BU-07 for qualification
        record all outcomes, including rejected candidates
        update BU-08 lifecycle only through authorized decisions
    return residual records, candidate references, validation results
```

The evolution controller must enforce stopping conditions: exhausted budget, insufficient new evidence, repeated equivalent candidates, failed conformance or unavailable independent data. No automatic retry may convert held-out evidence into an unrecorded training set.

## 13. Learning the evolution method itself

Object-level learning changes trading methods. Meta-level learning changes how residuals are localized, which BUs are called, which deltas are proposed and when exploration stops. Competitive learning studies how changing subjects alter method validity.

Record successful and failed evolution calling paths as candidate method-learning assets. Compare their cost, localization accuracy where ground truth exists, rejection efficiency and transferability. Meta-method changes require their own evaluation episodes and versioning. A single successful repair is not sufficient evidence of a generally effective repair strategy.

## 14. Validation and falsification program

Use chronological discovery, validation and untouched final test periods, with purging or embargo where overlapping windows would leak information. Freeze costs, risk constraints, candidate budgets and qualification rules before comparison. Compare the following proposed arms:

| Arm | Evolution policy |
|---|---|
| A | Frozen method, no evolution |
| B | Scheduled parameter retuning |
| C | Residual-driven local CDE |
| D | C plus Two-Ways CCC localization |
| E | D plus residual-driven companion plugins |
| F | E plus subject-aware confidence control and branching |

These nested arms test incremental contributions, not complete causal attribution; factorial ablations may be needed to separate interactions. Match information access where appropriate, and report added data and compute costs separately. Synthetic regime shifts provide known mechanisms for localization tests; real market data do not generally provide causal ground truth.

Use dual scorecards: net returns, drawdown, risk-adjusted performance, coverage and costs; plus localization accuracy, time to reject a defective candidate, candidate count, validation cost, lineage completeness, transfer and recurrence of failures. Report uncertainty and all attempted variants. Falsify the proposed advantage if residual-driven evolution does not improve the prespecified learning or performance measures relative to matched baselines, or if gains disappear under independent testing.

## 15. MVP sequence and conformance

MVP-0 records residuals without automatic evolution. MVP-1 adds structural localization and opposing populations. MVP-2 introduces bounded deltas, candidate branches, registry and independent qualification. MVP-3 incorporates encoding residuals and retrieval coverage checks. MVP-4 adds companion plugins and subject-aware competitive evolution.

Conformance before runtime requires immutable version references, time-safe evidence, explicit candidate status, complete validation records, bounded budgets and authorized lifecycle transitions. A failed conformance check blocks qualification. Initial implementation is simulation-only; live execution is outside the first release.

## 16. Explicit residuals and relay opportunities

Open questions include attribution under overlapping mechanisms, reliable decay detection under sparse observations, interaction between normalization and context, evidence dependence, safe reuse of failed methods, and the cost of recursive meta-learning. Market impact and adaptive competitors limit extrapolation from historical simulation.

The proposed NISSA and ACMI programs may investigate normalization and competitive method evolution independently. AI Geometrics offers a future test of transfer of the residual-localization and method-lineage kernel to a different domain. These are research opportunities, not demonstrated transfers.

## 17. Conclusion and related documents

**A residual is not merely an error to remove. It is a candidate source of intelligence whose value depends on localization, competing evidence, constrained evolution and independent falsification.**

MI-SESI proposes to preserve the history of failed and successful methods as an evolving intelligence resource, rather than continually replacing one opaque optimized model with another. Whether this architecture improves learning efficiency or market performance remains an empirical question.

Related repository documents (links to planned assets become active as the repository is assembled):

- [MI-SESI-007 — Two-Ways CCC and Method Discovery](MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md)
- [MI-SESI-009 — Execution, Validation and Method Qualification](MI-SESI-009-Execution-Validation-and-Method-Qualification.md)
- [MI-SESI-011 — Subject Intervention and Competitive Intelligence](MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-007 — Subject Intervention and Method Branching](../examples/EX-007-Subject-Intervention-and-Method-Branching.md)
- [EX-008 — End-to-End Growing Method Intelligence Lab](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md)
- [EXT-002 — Residual-Driven Companion Information Integration](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md)
- [EXT-004 — Competitive Method Decay and Reflexivity](../extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md)
- [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md)

Conceptual antecedents: [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), and [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence). These are research-framework references, not evidence of empirical trading performance.
