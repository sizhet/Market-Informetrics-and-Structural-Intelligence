# MVP Validation Roadmap

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed engineering and research roadmap; integrated runtime and independent market validation pending  
**License:** Apache-2.0

## 1. Purpose and graduation-project boundary

The objective is to demonstrate a system that discovers, represents, challenges, preserves and evolves methods, using market information as an applied research environment. The objective is not to guarantee profitable trading. A negative market result can be a successful research outcome if the system correctly localizes failure, preserves counterevidence and proposes a testable next step. Conversely, profitable historical replay does not establish growing method intelligence.

The roadmap follows Spec-First, Conformance Before Runtime, Independent Validation Before Qualification and Explicit Leftover. Each stage is independently stoppable, reproducible and relayable. The five stages are engineering milestones, not evidence maturity levels or method lifecycle states. A stage may pass engineering acceptance while every method remains unqualified.

The minimum graduation-project demonstration is MVP-2. MVP-3 and MVP-4 extend it rather than blocking its completion. No stage authorizes live trading. The initial scope is one instrument, one price series, one fixed granularity, fixed position size, no leverage and deterministic simulation. Multi-instrument, portfolio, live execution and capacity claims require separate research and operational authorization.

See [integrated architecture](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md), [claims and evidence](CLAIMS-AND-EVIDENCE.md), [testable hypotheses](TESTABLE-HYPOTHESES.md) and [baselines](BASELINES-AND-RELATED-WORK.md).

## 2. Stage map and dependency order

| Stage | Minimum capability | Exit artifact | Research emphasis |
|---|---|---|---|
| MVP-0 | Minimal Native Loop | Reproducible causal replay | H01 foundation; B01/B11 |
| MVP-1 | Structural Pattern Intelligence | Native pattern and evidence dossier | H01–H03, H05 |
| MVP-2 | Growing Method Intelligence | Frozen parent, evaluation, residual and independently evaluated child | H03, H05, H08 foundation, H09 foundation |
| MVP-3 | Encoding-Assisted Intelligence | Native versus encoded localization audit | H04; H02 interaction |
| MVP-4 | Contextual and Competitive Evolution | Versioned plugin and scoped evolution report | H06–H08; H10 relay |

H09 requires a separate matched-resource LLM experiment; H10 requires receiving-domain evaluation. Neither is established by completion of a stage. H02 sensitivity research may run in parallel from MVP-0, but learned normalization is introduced only after its policy and validation partition are frozen. AMSIL may likewise run independently of market-data integration.

Dependency path: MVP-0 → MVP-1 → MVP-2 → MVP-3 → MVP-4. A native-only MVP-4 plugin experiment may branch from MVP-2 if it records the encoding bypass and does not claim MVP-3 completion. Every branch retains its exact dependency versions.

## 3. Common engineering contract

| Brain Unit | Responsibility | First substantive implementation |
|---|---|---|
| BU-01 | Event Representation | MVP-0 |
| BU-02 | Sentence Discovery | MVP-0 |
| BU-03 | Structural Organization, normalization and metric perspectives | MVP-0 fixed comparison; MVP-1 organization |
| BU-04 | Encoding and Localization | MVP-0 native bypass; MVP-3 encoded calling |
| BU-05 | Method Discovery and Proposal | MVP-0 fixed candidate; MVP-2 growing proposal |
| BU-06 | Two-Ways Evidence and Falsification | MVP-1 |
| BU-07 | Execution and Independent Validation | MVP-0 |
| BU-08 | Method Intelligence Library | MVP-0 minimal freeze/archive; MVP-2 lifecycle |
| BU-09 | Method Evolution | MVP-2 |

These are logical responsibilities, not a requirement for nine processes or nine agents. A single deterministic program can implement early stages if role boundaries, access controls and immutable artifacts are enforceable. LLM assistance is cross-cutting and has no qualification authority. Normalization belongs to BU-03; companion and subject plugins are called under SPEC-008. BU-04 may be bypassed with a recorded native search policy.

Use the existing contracts rather than inventing parallel runtime schemas:

- [SPEC-001](../specs/SPEC-001-Market-Event-and-Event-Sentence.md): native observations, event revisions, sentence coverage and availability.
- [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md): protected features, comparison perspectives, transformation costs and residuals.
- [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md): CCC, differential trees, native verification and coverage.
- [SPEC-004](../specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md): pattern, zone, impact and recognition state.
- [SPEC-005](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md): independent directional evidence and unknown/conflict handling.
- [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md): Method SOS, freeze, admission and lineage.
- [SPEC-007](../specs/SPEC-007-Execution-and-Independent-Validation.md): causal execution and qualification gates.
- [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md): residuals, CDE, plugin and BU interfaces.

All artifacts carry exact version references, source provenance, availability, scope and evidence dependencies. Record input digests, code/configuration digests, random seeds, environment, resource usage and output digests. A deterministic fixture must reproduce semantic outputs; nondeterministic experiments require registered tolerances and repeated trials. Never overwrite a failed run.

## 4. MVP-0 — Minimal Native Loop

**Question:** Can a minimal price-only candidate be represented and evaluated without temporal or execution violations?

Implement ingestion with explicit missingness and availability; fixed event segmentation and overlapping sentences; one fixed normalization/metric perspective; one predeclared trigger, zone, impact horizon and exit; causal simulator with costs; minimal frozen method manifest and immutable report. Native exhaustive search or a direct fixed trigger is sufficient. No learned segmentation, LLM discovery, ANN, companion information or inverse subject inference is required.

Reference fixtures: [EX-001](../examples/EX-001-From-Price-Series-to-Event-Sentences.md) and [EX-006](../examples/EX-006-Independent-Execution-and-Validation-Lab.md). Reproduce the eight-price event fixture and the availability/decision/order/fill ordering. Replay costs and reconcile cash, position and net result. Reject a fill before its permitted time; reject future evidence even if it improves the result. Test missing observations, duplicate timestamps, revisions, overlapping outcome windows and unavailable prices.

**Acceptance:** all mandatory scoped contract tests pass; replay and ledger reconcile; deliberately invalid temporal and execution cases are rejected; all seven qualification gates are reported, with unavailable evidence explicitly inconclusive. No requirement for a qualified method. A synthetic replay pass is E1 evidence, not integrated E2 until the actual runtime and its scoped interfaces pass independent conformance.

**Stop/rollback:** block progression on unresolved temporal or ledger errors. Restore the last verified data/configuration revision; preserve the failed run. Deliver a replay manifest, event/sentence records, frozen candidate, ledger, gate report and failure log.

## 5. MVP-1 — Structural Pattern Intelligence

**Question:** Can native structural organization discover and distinguish candidate patterns without confusing shape similarity with trading utility?

Implement perspective-scoped CCCs, differential trees, protected normalization, metric components and coverage. Keep overlapping event sentences with dependency groups. Build positive triggering CCC, negative triggering CCC, triggering-zone CCC and impact CCC/trajectory channel as distinct but related objects. Preserve neutral and unresolved occurrences. Use native exhaustive localization as the reference. Introduce human-seeded and native candidate patterns under identical qualification requirements; hybrid discovery is an optional third arm.

Reference fixtures: [EX-002](../examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md), [EX-003](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md), [EX-004](../examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md), [EX-005](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md). Test nontransitive similarity, protected-feature rejection, incomplete coverage, neutral outcomes, high support plus high opposition, and insufficient directional evidence. In EX-005 the initial directional scores are approximately 0.900 and 0.877: conflict, not authorization. A branch with insufficient opposition evidence must not manufacture a zero score.

**Acceptance:** native comparisons reproducible; every CCC member traceable; all protected-feature and conflict challenges handled; trigger recognition, zone eligibility, impact observation and execution remain distinct. Report B01–B03/B05 comparisons under registered policies, without requiring superiority to pass engineering acceptance.

**Stop/rollback:** stop if future outcomes leak into recognition, if CCC construction silently drops opposition, or if a normalized representation loses protected distinctions. Preserve the old perspective and propose a new revision rather than mutating it. Deliver structural organization, native search oracle, evidence dossier and sensitivity report.

## 6. MVP-2 — Growing Method Intelligence

**Question:** Can the system complete a bounded discovery–falsification–evolution loop while preserving independent qualification?

Implement candidate proposal (deterministic rules first; optional LLM proposals with recorded prompts and outputs), complete Method SOS registry, immutable freeze manifests, independent evaluation, residual localization, competing explanations and bounded CDE. A parent may be retained, suspended or retired according to SPEC-006; branching is a lineage event, not a lifecycle state. A child begins as a candidate and never inherits qualification. A rollback restores a definition, not past market conditions or automatic authorization.

Reference [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md) as the minimum end-to-end challenge. Reproduce the discovery conflict, native fallback, parent failure, candidate child and fresh child failure. Archive both failed methods and stop when no unused evaluation partition remains. A system that correctly refuses to qualify both methods passes this particular learning-loop challenge.

Minimum closed loop:

1. BU-05 proposes a versioned candidate from development evidence.
2. BU-08 freezes all dependencies and registers the evaluation protocol.
3. BU-07 independently evaluates the frozen candidate on protected evidence.
4. BU-06/09 preserve opposing evidence and localize candidate explanations.
5. BU-09 proposes a bounded delta with affected dependencies, expected benefit, cost, counterexamples and rollback plan.
6. BU-08 registers a new candidate revision; BU-07 evaluates it on fresh evidence.
7. Archive the outcome, lineage, remaining uncertainty and stop reason.

**Acceptance:** complete the loop at least once, including a failed parent and a separately evaluated child; reproduce lineage and audit history; enforce evaluator isolation and budget exhaustion; demonstrate that neither LLM nor registry can override qualification. Report discovery cost, rejection quality, localization evidence and reuse potential separately from trading utility. This is the minimum graduation-project milestone, not proof of autonomous open-ended research.

**Stop/rollback:** stop when fresh data, validation budget or admissible deltas are exhausted; do not repeatedly tune on a protected partition. Deliver a runnable loop, method registry snapshot, evaluation reports, residual records and replayable evolution history.

## 7. MVP-3 — Encoding-Assisted Intelligence

**Question:** Can encoding reduce localization cost without silently replacing native structural truth?

Implement versioned encoding policy, encoded objects, index snapshots, candidate calling, native verification and coverage audits. Begin with exact vector search before approximate indexes. Compare with the frozen native exhaustive oracle from MVP-1. Record index build/update cost, memory, query latency, native verification cost, candidate budget, accepted-set recall and unknown coverage. Evaluate stale indexes, future objects, protected-feature violations, distortion and fallback exhaustion.

EX-003 provides a reference challenge: top-2 calling can miss a native-accepted object; increasing the budget or adapting representation can recover it in the constructed fixture. The numerical fixture does not establish real-world efficiency. Report both the pre-fallback and final recall/cost. An exhaustive fallback may improve recall while eliminating speed advantage.

**Acceptance:** no encoded candidate receives structural acceptance without native verification; stale and unavailable objects are handled; coverage is exhaustive, audited estimate or unknown as appropriate; fallback and budget are explicit. Compare B04 exact/ANN/native alternatives on identical queries and reference sets. Register meaningful recall and cost thresholds before comparative testing. A negative efficiency result is archived, not hidden.

**Stop/rollback:** revert to native calling when coverage, index integrity or protected-feature requirements fail. Encoding residuals may motivate a new encoding policy; they do not alone justify splitting a native CCC. Deliver index manifest, native oracle, localization audit and resource report.

## 8. MVP-4 — Contextual and Competitive Evolution

**Question:** Can the system selectively call additional information, distinguish competing failure explanations and evolve methods under changing conditions?

Start with a single timestamped companion stream (for example volume or benchmark information), preserving the price-only baseline. Add release-time events and subject-behavior evidence only after provenance, missingness and alignment tests pass. Distinguish structural, context and subject-intervention residuals; retain competing explanations and cross-layer execution residuals. Use Behavior First, Identity Later. Price patterns do not identify actors, intent or illegality. Subject evidence initially controls applicability and confidence, not direct trading authorization.

Use [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md) and [EXT-002](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md), [EXT-003](../extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md), [EXT-004](../extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md). Run delayed-release and missing-plugin challenges, same-pattern/different-mechanism challenges, context versus subject competing explanations, and a fresh evaluation of a local branch. Test whether information improves diagnosis without improving prediction. Preserve both outcomes.

**Acceptance:** plugin removal restores the baseline definition; unavailable data cannot alter historical decisions; ambiguous mechanisms remain ambiguous; branches receive independent evaluation; comparison with fixed companion sets, joint models and rolling retraining is documented. AMSIL simulator ground truth remains inaccessible to the inference system. No real-world causal or identity claim follows from simulation.

**Stop/rollback:** disable invalid plugins, suspend affected methods when blocking evidence arises, and return to a valid scoped baseline only after current admission guards are checked. Deliver plugin manifests, comparison report, subject evidence dossier, method-decay records and relay package.

## 9. Independent validation and qualification

The following gates are inherited from SPEC-007, not new stage gates.

| Gate | Required evidence |
|---|---|
| G0 Conformance | Exact frozen dependencies, schemas, reproducibility |
| G1 Temporal Integrity | Point-in-time availability, isolation, fit cutoffs, purge/embargo |
| G2 Execution Integrity | Causal orders and fills, costs, risk, reconciled ledger |
| G3 Evidence Adequacy | Mature outcomes, coverage, dependence and uncertainty |
| G4 Comparative Utility | Registered absolute and comparative utility criteria, multiplicity control |
| G5 Robustness | Registered stress tests for costs, latency, regimes and parameters |
| G6 Falsification | Counterexamples, competing explanations, no blocking residual |

All gates must pass for a PASS report. Any FAIL yields FAIL; otherwise missing or inconclusive evidence yields INCONCLUSIVE. BU-08 checks the report, scope, validity and admission guards before recording qualified_active. A PASS report alone is not a lifecycle transition. Initial unsuccessful evaluation returns to candidate; unsuccessful requalification returns to suspended. Nonblocking residuals remain explicit. No high return compensates for leakage or invalid execution.

### Data partition protocol

Register chronological development, validation and untouched final challenge partitions. Fit segmentation, normalization, metrics, CCCs, encoding and method policies only on allowed data. Purge overlapping feature/outcome intervals and apply a justified embargo where required. Track dependency groups and effective information; overlapping sentences are not independent samples. Use point-in-time corporate actions, universe membership, release timestamps and revisions. Include delisted instruments when the declared universe requires them. Do not use a later corrected dataset as if it were historically available.

Walk-forward folds may support development and validation, but once inspected they are no longer untouched for a revised candidate. Freeze before each protected evaluation. Register costs, execution assumptions, risk limits, outcome horizon, sample adequacy, meaningful benefit and multiplicity procedures before inspection. Exact thresholds depend on instrument, horizon and experimental design; this roadmap deliberately does not prescribe arbitrary universal values.

## 10. Dual scorecards and experiment accounting

| Application scorecard | Method intelligence scorecard |
|---|---|
| Net utility after costs; opportunity-level and executed-only results | Time and resources to first qualified method (or censored if none) |
| Drawdown and risk-adjusted performance when sample supports estimation | Candidate discovery, rejection and false admission rates |
| Execution feasibility, turnover, capacity assumptions | Residual localization accuracy on known-mechanism fixtures |
| Regime and cost stress | Branch success on fresh evidence; negative transfer |
| Coverage, uncertainty, abstention | Registry reuse, maintenance cost and transfer cost |

Report denominators, missingness, uncertainty, dependence and resource budgets. Do not annualize tiny synthetic samples. Count rejected candidates and failed experiments in total research cost. Use diagnostic, competitive and ablation baselines from BASELINES-AND-RELATED-WORK. Separate knowledge supply, inference scaling and persistent method storage in H09; use equal evaluation access and report total setup and maintenance costs. A comparison is not supportive merely because one arm has more resources.

## 11. Acceptance matrix and challenge suite

| Test | Stage | Required challenge |
|---|---|---|
| T01 | 0 | Reproduce event/sentence references and overlap |
| T02 | 0 | Reject future availability and premature fill |
| T03 | 0 | Reconcile ledger and cost stress |
| T04 | 1 | Reject protected-feature violation despite low distance |
| T05 | 1 | Handle nontransitive similarity and explicit coverage |
| T06 | 1 | Preserve conflict, neutral and unavailable opposition |
| T07 | 2 | Freeze complete dependency graph; reject mutation |
| T08 | 2 | Failed parent and independently evaluated child |
| T09 | 2 | Stop at exhausted fresh partition or budget |
| T10 | 3 | Native oracle versus encoded recall and cost |
| T11 | 3 | Stale index, fallback and unknown coverage |
| T12 | 4 | Delayed companion, missingness and reversible removal |
| T13 | 4 | Same pattern, different mechanism; explicit ambiguity |
| T14 | 4 | Subject-aware branch and fresh challenge |
| T15 | All | No gate override; reproducible audit and failure archive |

These are proposed integration tests, not a claim that a runtime exists. Existing examples provide reference fixtures. Each stage runs all applicable earlier regression tests. An inapplicable test must have a documented scope reason; an unimplemented mandatory test is not a pass.

## 12. Executable governance reference fixture

The following dependency-free Python fixture tests only the roadmap's decision aggregation. It is not a runtime validator and cannot issue qualification.

```python
GATES = tuple(f'G{i}' for i in range(7))

def qualification(gates):
    if set(gates) != set(GATES):
        raise ValueError('Incomplete or unexpected gate set')
    if any(v not in {'PASS', 'FAIL', 'INCONCLUSIVE'} for v in gates.values()):
        raise ValueError('Invalid gate status')
    if 'FAIL' in gates.values():
        return 'FAIL'
    return 'PASS' if all(v == 'PASS' for v in gates.values()) else 'INCONCLUSIVE'

def stage_acceptance(required, results, prior_accepted=True):
    if not prior_accepted:
        return 'BLOCKED'
    if any(results.get(t) == 'FAIL' for t in required):
        return 'FAIL'
    if any(results.get(t) != 'PASS' for t in required):
        return 'INCOMPLETE'
    return 'ACCEPTED'

p = dict.fromkeys(GATES, 'PASS')
assert qualification(p) == 'PASS'
assert qualification(dict(p, G1='FAIL')) == 'FAIL'
assert qualification(dict(p, G3='INCONCLUSIVE')) == 'INCONCLUSIVE'
assert qualification(dict(p, G3='INCONCLUSIVE', G5='FAIL')) == 'FAIL'
assert stage_acceptance(['T01','T02'], {'T01':'PASS','T02':'PASS'}) == 'ACCEPTED'
assert stage_acceptance(['T01','T02'], {'T01':'PASS'}) == 'INCOMPLETE'
assert stage_acceptance(['T01'], {'T01':'FAIL'}) == 'FAIL'
assert stage_acceptance(['T01'], {'T01':'PASS'}, False) == 'BLOCKED'
# Engineering acceptance and method qualification are independent.
assert stage_acceptance(['T08'], {'T08':'PASS'}) == 'ACCEPTED' and qualification(dict(p, G4='FAIL')) == 'FAIL'
try:
    qualification({'G0':'PASS'})
except ValueError:
    pass
else:
    raise AssertionError('Incomplete gate set accepted')
```

The fixture intentionally does not implement BU-08 admission, evidence adequacy, runtime conformance or actual market execution.

## 13. Resource control and delivery packages

Use small bounded work packages: contract tests and data replay; native structural organization; method registry and independent evaluation; encoding; contextual plugins. Start with a single process and local reproducible storage. Separate evaluator access logically before adding distributed services. Prefer standard numerical libraries and simple data structures until profiling establishes a bottleneck. Avoid premature multi-agent orchestration.

Each package includes source revision, dependency lock, run instructions, fixture inputs, expected outputs, actual logs, known failures, test report, resource ledger and open residuals. Keep raw licensed market data outside public releases where redistribution is prohibited; publish synthetic fixtures, schemas, hashes and acquisition instructions instead. Record licensing and reproducibility limits. Do not publish credentials or private participant information.

Register maximum candidate count, compute/time budget, branching depth, plugin calls and protected evaluation attempts. Stop on exhausted budget, missing evidence, invalid conformance or no admissible delta. Archive incomplete runs. Reopen only with a new authorized budget or evidence partition. Calendar estimates are intentionally omitted until staffing, data and implementation constraints are known.

## 14. Parallel research laboratories and relay

- XYNSI / NISSA: H02, controlled X/Y/XY perturbations, protected distinctions, factorial ablations and robust operating regions. See [EXT-001](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md).
- AMSIL / ACMI: H07/H08, hidden mechanism simulation, competing explanations, decay and bounded branching. Do not confuse simulated identifiability with real market attribution.
- Scaling versus Structured Method Learning: H09, matched-resource comparison and persistent registry economics. See [EXT-005](../extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md).
- AI Geometrics: H10, receiving-domain contracts, native spatial verification and independent qualification. See [EXT-006](../extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md).

These laboratories may proceed independently. Their results return as versioned methods, counterexamples, interfaces and residuals, not automatic changes to qualified market methods. Follow [open residuals and relay](OPEN-RESIDUALS-AND-RELAY.md). The proposed implementation directory and falsification protocol will be documented in the planned `implementation/README.md` and `research/FALSIFICATION-PROTOCOL.md`.

## 15. Release and graduation acceptance

The v0.1.0 release is a specification-first research release with synthetic reference fixtures (E0–E1). Integrated runtime conformance (E2), independent domain validation (E3) and prospective independent replication (E4) remain future evidence goals. Evidence maturity is assigned to specific claims and scopes, not automatically to the whole repository.

A graduation demonstration should show a reproducible native loop, structural evidence, immutable candidate and validation records, a failed method, a localized residual, a candidate delta, fresh independent evaluation, and a justified stopping decision. A successful child is welcome but not required. Publish both scorecards and all blocking residuals. Any claim of economic utility, scaling advantage, autonomous evolution or cross-domain transfer requires its own independent evidence.

**Build the smallest complete learning loop before expanding the intelligence system. Preserve every valid failure, and never confuse engineering completion with permission to act.**
