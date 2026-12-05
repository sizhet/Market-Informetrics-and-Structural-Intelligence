# Falsification Protocol

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed research governance protocol; integrated runtime and independent market validation pending  
**License:** Apache-2.0

## 1. Purpose and governing principles

Falsification is a productive operation in a growing intelligence system, not merely a terminal verdict. MI-SESI uses market information to investigate how methods can be discovered, challenged, localized, revised and transferred. The protocol connects Two-Ways CCC, Dynamic-Growing Method Learning and Iterative Falsification/Localization (DGML-IFL), Constrained Delta Evolution (CDE), and independent validation. It does not establish profitability or authorize live trading.

A challenge must identify the exact object, revision, scope, expected behavior and admissible evidence. A failed prediction is not automatically a failed method; a failed method is not automatically a failed architecture. Conversely, no architectural principle exempts a method from independent testing. A single valid counterexample may defeat a universal invariant, whereas a probabilistic claim requires evaluation against its registered uncertainty and population assumptions.

Principles:

- Spec-First: define expected behavior and protected distinctions before evaluation.
- Conformance Before Runtime: test the implementation against its contracts before interpreting domain results.
- Two-Ways Evidence: preserve supporting, opposing, neutral, conflicting and unknown observations without forcing them into one scalar.
- Independent Validation Before Qualification: no repair may inherit the qualification of its parent.
- Explicit Leftover: unresolved causes, insufficient coverage and exhausted budgets remain visible.
- Collective Learning: preserve valid failures and their provenance as reusable research assets.

This protocol supplements, rather than overrides, [SPEC-005](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md), [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [SPEC-007](../specs/SPEC-007-Execution-and-Independent-Validation.md) and [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md).

## 2. Four levels of falsification

| Level | Object | Example challenge | Permitted conclusion |
|---|---|---|---|
| F1 | Trading Method SOS | Net utility below a registered threshold on independent data | Method fails qualification in tested scope |
| F2 | Structural representation, normalization, CCC or localization algorithm | Protected distinction erased; exact native match missed | Contract violation or bounded performance failure |
| F3 | Method learning architecture or learning policy | Repeated branching consumes more resources without improving independent outcomes | Comparative learning hypothesis defeated in tested scope |
| F4 | Structural claim or research hypothesis | Reproducible counterexample to an invariant; adequately powered comparative test | Claim revision or scoped hypothesis disposition |

An invalid experiment is not evidence against the target's empirical utility. It may nevertheless be evidence of a protocol or implementation defect at F2 or F3. Record separate challenges for these targets. Do not propagate a verdict upward without an explicit dependency argument and appropriate evidence.

The [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md) governs CE-01–CE-11. [Testable Hypotheses](TESTABLE-HYPOTHESES.md) governs H01–H10. Neither is replaced by a method qualification report.

## 3. Challenge registration and temporal boundary

Before a protected evaluation, freeze the target version, data and configuration hashes, perspective, normalization policy, candidate selection procedure, baseline, evaluation metrics, meaningful effect threshold, guardrails, sample and dependence policy, resource budget and stopping rule. Register whether the challenge concerns a universal invariant, a deterministic contract, a statistical claim or a comparative claim.

Use separate development, protected validation and prospective partitions. Record the event time, availability time, fit cutoff, decision cutoff and outcome maturity time. No feature, sentence boundary, normalization statistic, index snapshot, LLM context or candidate selection decision may use unavailable future information. Outcomes may be inspected after maturity for evaluation only. Overlapping windows require dependence-aware grouping and appropriate purging or embargo; the exact policy must reflect the information and outcome horizons.

An exposed validation partition becomes development evidence for subsequent repairs. A new candidate requires fresh independent evidence. Repeated queries to a protected evaluator can themselves leak information; count queries and restrict feedback. An independent validator must not tune the candidate on protected outcomes. Record any deviations and quarantine affected runs.

## 4. Challenge catalogue

The following proposed identifiers are local to this protocol; they do not replace existing specification conformance identifiers or roadmap T01–T15 tests.

| ID | Challenge | Required observation or oracle | Failure response |
|---|---|---|---|
| FP-01 | Point-in-time evidence | Replay with delayed availability and future-data injection | Quarantine invalid evaluation; repair temporal boundary |
| FP-02 | Normalization folding | Protected feature and controlled perturbation tests | Reject inadmissible comparison; localize policy loss |
| FP-03 | CCC membership | Nontransitive and contradictory native comparisons | Reassess membership or perspective; retain exceptions |
| FP-04 | Encoded calling | Exhaustive native oracle, coverage and budget audit | Report misses; fallback or abstain; investigate encoding |
| FP-05 | Trigger/impact separation | Future impact removed from recognition input | Reject leakage; reconstruct causal trigger contract |
| FP-06 | Two-Ways evidence | Conflicting, missing and dependent evidence groups | Preserve conflict or unknown; block unsupported confidence |
| FP-07 | Human-seeded discovery | Same qualification gates for inherited and native methods | Remove source-dependent admission privilege |
| FP-08 | Execution integrity | Executable fills, latency, costs and position constraints | Invalidate impossible replay; reassess utility |
| FP-09 | Comparative utility | Registered strong baseline and uncertainty analysis | Fail or defer qualification under G4 |
| FP-10 | Robustness | Prespecified stress and regime tests | Fail or defer G5; restrict scope only as a new candidate |
| FP-11 | Companion integration | Availability, ablation and incremental cost | Reject leakage or unsupported information benefit |
| FP-12 | Subject inference | Competing mechanisms and limited-observation tests | Retain candidate set; prohibit unsupported identity claims |
| FP-13 | CDE and lineage | Immutable parent, bounded delta, fresh child evaluation | Reject inherited qualification or invalid rollback |
| FP-14 | Learning efficiency | Matched resources, task sequences and strong baselines | Record scoped H09 result; revise learning policy if warranted |
| FP-15 | Cross-domain transfer | Receiving-domain protected distinctions and independent oracle | Adapt, defer or reject transfer; no inherited qualification |
| FP-16 | Resource and stopping control | Budget exhaustion and no-fresh-data scenarios | Archive partial coverage; stop without fabricating evidence |

These challenges cover the core research commitments without claiming exhaustive fault coverage. Additional challenges should be versioned and linked to affected claims, specifications and residuals.

## 5. Two-Ways CCC and counterevidence handling

Support and opposition are separately constructed evidence channels under a declared perspective and scope. Similarity to a positive pattern does not imply absence of opposition. A missing opposition score is not zero. Neutral outcomes are not negative evidence unless the registered outcome definition explicitly makes them so. Overlapping observations must not be counted as independent confirmations.

| Evidence condition | Interpretation | Default research action |
|---|---|---|
| Strong support, weak opposition with adequate coverage | Candidate support | Submit to independent qualification |
| Weak support, strong opposition with adequate coverage | Candidate rejection | Preserve counterexamples and investigate scope |
| Strong support and strong opposition | Conflict | Abstain; localize competing mechanisms or perspectives |
| Weak or unavailable evidence | Ignorance or insufficient coverage | Defer, observe or probe within budget |

Thresholds and minimum independent-group counts are registered in the applicable policy. No evidence table authorizes execution. Even high support with low opposition requires all applicable qualification and current execution guards.

For compositional evidence, use the registered Boolean/Binary expression and three-valued semantics in SPEC-005. Unknown inputs must not be silently converted into false. Preserve the expression, component evidence and evaluated result so that a counterexample can be localized to the relevant node or relation.

## 6. Independent validation and verdict semantics

Method qualification retains the seven mandatory gates from SPEC-007:

| Gate | Responsibility |
|---|---|
| G0 | Conformance |
| G1 | Temporal Integrity |
| G2 | Execution Integrity |
| G3 | Evidence Adequacy |
| G4 | Comparative Utility |
| G5 | Robustness |
| G6 | Falsification |

Each gate returns PASS, FAIL or INCONCLUSIVE. Any mandatory FAIL yields aggregate FAIL; all seven PASS yields aggregate PASS; otherwise the result is INCONCLUSIVE. G6 is not a claim that all future counterexamples have been eliminated. It requires the registered falsification suite and disposition of blocking residuals. No weighted average can compensate for an integrity violation.

A PASS report is necessary but not sufficient for BU-08 admission. Admission must check exact version, scope, availability, current guards and report integrity. Initial non-PASS returns to CANDIDATE; unsuccessful requalification returns to SUSPENDED, in accordance with SPEC-006. A branch is a lineage event, not a lifecycle state.

For comparative research hypotheses, retain the separate decisions SUPPORTIVE_IN_SCOPE, DEFEATED_IN_SCOPE, INCONCLUSIVE, GUARDRAIL_FAILED and INVALID from TESTABLE-HYPOTHESES. An uncertainty interval wholly below the registered meaningful benefit can defeat that benefit claim; an interval crossing the threshold is inconclusive. Failure to establish superiority does not establish equivalence. Equivalence requires its own registered margin and test. Structural claim revisions follow the registry's review process rather than the method admission state machine.

## 7. Residual localization and competing explanations

A falsification record should preserve the observed-versus-expected discrepancy before proposing a cause. Distinguish three principal runtime residual families from SPEC-008:

- Structural: representation, granularity, normalization, metric, CCC, encoding, trigger or method definition.
- Context: missing or changed companion information, external events or environmental regime.
- Subject intervention: latent behavior, strategic adaptation, crowding or competitive interaction.

Execution and validation defects may cross these families and must be recorded explicitly. The same observation can support multiple explanations. Residual severity and explanatory confidence are independent: a blocking risk breach can justify suspension without identifying its cause.

Localize through controlled replay, ablation, native evidence drilldown, alternative perspectives, sensitivity analysis and low-cost probes. Use differential trees to narrow candidate components, not to force a unique cause. Record both supporting and opposing evidence for each explanation, including tests that fail to distinguish alternatives.

A price pattern cannot by itself establish a participant's identity, intent or unlawful conduct. Subject inference is behavior-first and identity-later; a candidate mechanism may be sufficient to restrict a method's use without asserting who caused the pattern. Simulation ground truth tests the inference procedure only within the simulator's assumptions.

## 8. Bounded CDE and independent requalification

The recommended sequence is:

```text
Frozen target → Independent challenge → Evidence dossier
    → Verdict and blocking disposition → Residual localization
    → Competing explanations → Minimal candidate delta
    → Dependency impact and conformance tests
    → Fresh independent validation → Admission or archive
    → Return Relay / stop / further bounded investigation
```

A delta may change a normalization action, metric perspective, trigger condition, CCC membership rule, companion plugin or method scope. Record its rationale, exact parent, changed components, unchanged components, expected effects, protected features, cost, rollback reference and required fresh tests. A proposed child remains a candidate. Do not modify the frozen parent or erase failed runs.

A narrower scope selected after observing failures is a new hypothesis, not a retroactive rescue. Revalidate on independent data for that scope. Rollback restores a definition or configuration; it does not reactivate a suspended method. A parent may remain qualified only where its existing authorization and current guards remain valid.

If no admissible delta is available, retain the unresolved residual. If the budget or fresh evidence is exhausted, stop. Generating more candidates is not itself evidence of learning.

## 9. Brain Unit responsibilities and independence

| Brain Unit | Falsification responsibility |
|---|---|
| BU-01 Event Representation | Provenance, availability, immutable revisions |
| BU-02 Sentence Discovery | Segmentation and overlap challenges |
| BU-03 Structural Organization | Normalization, metric, CCC and protected-feature challenges |
| BU-04 Encoding and Localization | Native oracle, calling coverage, fallback and distortion audit |
| BU-05 Triggering Method Discovery and Proposal | Frozen candidate, explicit assumptions and proposed counterexamples |
| BU-06 Two-Ways Evidence and Falsification | Evidence organization, conflict, counterexample and challenge dossier |
| BU-07 Execution and Independent Validation | Independent replay, gate verdicts and qualification report |
| BU-08 Method Intelligence Library | Admission checks, versioned archive and lifecycle records |
| BU-09 Method Evolution | Residual investigation, bounded delta, rollback and Relay |

These are logical responsibilities, not a requirement for nine separate services. Independence is enforced by access boundaries, immutable artifacts and review procedures. A proposer (including an LLM) may suggest challenges and explain failures, but must not silently change thresholds, inspect protected outcomes for tuning, or issue its own qualification. Where one person operates all BUs, document procedural separation and its limitations.

## 10. Proposed falsification record contract

The following YAML is an illustrative research envelope, not a replacement for the normative runtime records in SPEC-005–008. All references are exact immutable revisions in an implementation. Null means unavailable or not applicable, never zero or PASS.

```yaml
FalsificationRecord:
  falsification_id: MI-SESI:FP:example:001
  revision: 1
  target_level: F1
  target_ref: method-example@1
  target_scope_ref: scope-example@1
  claim_refs: []
  hypothesis_refs: []
  challenge_refs: [FP-09, FP-10]
  protocol_ref: protocol-example@1
  perspective_ref: perspective-example@1
  expected_behavior_ref: expectation-example@1
  observed_behavior_ref: null
  data_snapshot_ref: null
  configuration_hash: null
  code_revision: null
  partition_role: protected_validation
  fit_cutoff: null
  decision_cutoff: null
  outcome_maturity_at: null
  available_at: null
  baseline_refs: []
  support_refs: []
  opposition_refs: []
  neutral_refs: []
  unknown_refs: []
  independence_group_refs: []
  coverage_status: unknown
  uncertainty_ref: null
  gate_results_ref: null
  hypothesis_result: null
  integrity_status: pending
  blocking_status: pending
  residual_refs: []
  competing_explanation_refs: []
  delta_refs: []
  validator_ref: null
  access_audit_ref: null
  resource_ledger_ref: null
  disposition: proposed
  supersedes_ref: null
```

The example is intentionally incomplete and cannot authorize evaluation or admission. Completed records must resolve mandatory references, satisfy the applicable specification and retain invalidated revisions. Keep evidence tier E0–E4 distinct from verdict, severity and confidence. A synthetic E1 counterexample can demonstrate a logical defect but cannot establish real-market comparative utility.

## 11. Bottom-up falsification laboratory

This constructed example illustrates a complete negative learning cycle. It is not a new market experiment. See [EX-005](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md), [EX-006](../examples/EX-006-Independent-Execution-and-Validation-Lab.md), [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md) and [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md) for the larger existing fixtures.

Suppose a frozen parent M0 has a registered minimum mean net utility of +0.20 percentage points per opportunity. A deliberately constructed development dossier suggests a confirmation filter. On protected validation V0, M0 produces -0.20 pp and fails its registered utility test in this deterministic toy setting. A child M1 is proposed after inspecting V0. V0 is no longer fresh for M1. On a distinct constructed V1, M1 produces -0.40 pp. Neither method qualifies. In an actual statistical study, uncertainty and dependence must be assessed before a utility verdict; these toy numbers are not sufficient empirical evidence.

| Step | Expected disposition |
|---|---|
| M0 frozen | Candidate submitted to BU-07 |
| V0 utility challenge | G4 FAIL in toy oracle; archive report |
| Confirmation filter proposed | New child, no inherited qualification |
| Attempt to reuse V0 | Reject as fresh validation |
| V1 utility challenge | G4 FAIL in toy oracle; archive child |
| No unused partition | Stop; retain residual and both failures |

A second challenge illustrates identifiability: the same price shape can be generated by allocation, liquidity, context or stochastic mechanisms. A liquidity flag may narrow the candidate set in a simulator but does not identify a real participant. Preserve alternative explanations and any unavailable observations. If a risk guard is breached, block affected use independently of causal certainty.

## 12. Executable reference checks

The following standard-library Python fixture checks only protocol decision logic. It is not a runtime implementation, statistical test, market simulator or evidence of conformance across the repository.

```python
GATES = {f"G{i}" for i in range(7)}
VALID = {"PASS", "FAIL", "INCONCLUSIVE"}


def aggregate(gates):
    if set(gates) != GATES or not set(gates.values()) <= VALID:
        raise ValueError("invalid gate record")
    if "FAIL" in gates.values():
        return "FAIL"
    return "PASS" if all(v == "PASS" for v in gates.values()) else "INCONCLUSIVE"


def admissible(gates, exact_version, current_guards, report_integrity):
    return (aggregate(gates) == "PASS" and exact_version
            and current_guards and report_integrity)


def fresh(partition, exposed, available):
    return partition in available and partition not in exposed


def evidence_action(support, opposition, coverage, high=.85, low=.40):
    if not coverage or support is None or opposition is None:
        return "DEFER"
    if support >= high and opposition >= high:
        return "CONFLICT"
    if support >= high and opposition <= low:
        return "PROPOSE"
    if support <= low and opposition >= high:
        return "REJECT"
    return "DEFER"


p = {g: "PASS" for g in GATES}
assert aggregate(p) == "PASS"
assert aggregate(dict(p, G3="INCONCLUSIVE")) == "INCONCLUSIVE"
assert aggregate(dict(p, G3="INCONCLUSIVE", G2="FAIL")) == "FAIL"
assert admissible(p, True, True, True)
assert not admissible(p, False, True, True)
assert not admissible(p, True, False, True)
assert not admissible(p, True, True, False)
assert not fresh("V0", {"V0"}, {"V0", "V1"})
assert fresh("V1", {"V0"}, {"V0", "V1"})
assert not fresh("V2", {"V0", "V1"}, {"V0", "V1"})
assert evidence_action(.90, .877, True) == "CONFLICT"
assert evidence_action(.90, None, True) == "DEFER"
assert evidence_action(.90, .20, False) == "DEFER"
assert evidence_action(.90, .20, True) == "PROPOSE"
assert evidence_action(.20, .90, True) == "REJECT"
try:
    aggregate({"G0": "PASS"})
except ValueError:
    pass
else:
    raise AssertionError("missing gates accepted")
print("16 protocol checks passed")
```

## 13. MVP falsification schedule and acceptance

| Stage | Minimum challenge coverage | Exit evidence |
|---|---|---|
| MVP-0 | FP-01, FP-08, FP-09, FP-16 | Causal native replay and explicit execution limitations |
| MVP-1 | FP-02, FP-03, FP-05, FP-06, FP-07 | Structural counterexamples and evidence dossier |
| MVP-2 | FP-10, FP-13, FP-16 plus inherited tests | Frozen parent, failed or qualified report, residual, child and fresh verdict |
| MVP-3 | FP-04 plus inherited structural challenges | Native-oracle coverage, distortion and resource audit |
| MVP-4 | FP-11, FP-12, FP-13 plus inherited tests | Context/subject alternatives and scoped evolution report |
| Parallel research | FP-14, FP-15 and extended FP-02/12 | Matched-resource and receiving-domain experiments |

This schedule supplements the [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md). It is not a replacement for its T01–T15 integration tests. Each stage must retain regression tests for previously accepted capabilities. MVP-2 is the proposed minimum complete graduation-project learning loop; qualification of a profitable method is not required for engineering acceptance. No stage authorizes live trading.

Maintain two scorecards: application utility, risk, costs and robustness; and method intelligence discovery cost, falsification efficiency, localization accuracy, useful branching, transfer and archive reuse. Report denominators, unknowns, failed runs and resource use. A high rejection rate alone is not a success metric: indiscriminate rejection can destroy valid opportunities. Compare both false acceptance and false rejection under registered constraints.

## 14. Research Relay and explicit residuals

A Relay package includes the original question, exact target revision, challenge and data protocol, evidence and counterevidence, verdict, competing explanations, residuals, attempted deltas, resource ledger, unresolved boundaries and reproducibility instructions. Remove confidential or restricted data where necessary while preserving lawful provenance and limitations.

| Relay destination | Candidate falsification asset |
|---|---|
| NISSA / RP-001 | Normalization perturbation suite, protected distinctions and sensitivity residuals |
| ACMI / RP-002 and RP-006 | Observational equivalence, latent mechanism ambiguity and competitive decay fixtures |
| MI-SESI / DGML-IFL / RP-003 | Matched-budget learning failures and cumulative research cost |
| MI-SESI / RP-004 | Method lineage, admission and rollback counterexamples |
| AI Geometrics / RP-005 | Receiving-domain protected distinctions and transfer failures |

These destinations are prospective research directions, not claims that receiving repositories or laboratories have been implemented. See [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md), [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md) and [Claims and Evidence](CLAIMS-AND-EVIDENCE.md).

Open issues include adaptive multiple testing, nonstationary uncertainty, effective sample size, adversarial simulator fidelity, causal identifiability, realistic execution and capacity, evaluator independence, resource accounting, and the cost of maintaining growing counterexample libraries. OR-06, OR-10, OR-14, OR-15 and OR-17 remain foundational governance concerns. No new empirical claim is established by this document.

## 15. Closing principle

**Falsify the method, localize the residual, preserve the evidence, evolve the smallest admissible structure, and validate again independently.**

A growing intelligence system must learn not only which methods work, but also where, why and under which evidence boundaries they cease to work. When the cause remains unknown, preserving that uncertainty is itself a necessary part of the learning architecture. A valid failure is a potential learning asset, not automatic proof that learning has occurred.
