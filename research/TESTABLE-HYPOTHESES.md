# Testable Hypotheses — MI-SESI

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed experimental research protocol; all comparative hypotheses open  
**License:** Apache-2.0

## 1. Purpose and epistemic boundary

This document operationalizes H01–H10 from the integrated architecture and [Claims and Evidence](CLAIMS-AND-EVIDENCE.md). It complements the [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md): conformance to CE-01–CE-11 is not evidence of comparative advantage. E0 proposals and E1 synthetic fixtures are available; integrated conformance (E2), independent domain validation (E3), and prospective replication (E4) remain future work. No profitability, actor identification, or superiority to future LLMs is established.

The experimental unit, intervention, baseline, primary endpoint, minimum meaningful effect, uncertainty procedure, budget and stopping rule must be frozen before protected evaluation. The designs below are candidate protocols, not completed preregistrations. Priority is H02, H07, H08 and H09; prerequisite engineering may precede them.

## 2. Common experimental contract

- Partition chronologically into development, tuning and protected evaluation; purge overlapping event/impact windows and apply a registered embargo where appropriate. For synthetic tasks split by generator family, not merely random rows. Preserve point-in-time availability and revision histories.
- Match data access, task scope, tuning opportunity, execution assumptions and relevant resource budgets. Record deviations and report quality–cost frontiers where exact matching is impossible. Include failures and abstentions in denominators.
- Freeze native comparison, execution and qualification contracts. Keep the independent evaluator separate from proposal and evolution BUs. Use G0–G6 from SPEC-007 for trading method admission; a research endpoint is not admission.
- Register one primary endpoint per confirmatory contrast, a minimum practically meaningful effect, noninferiority margins for protected features, sample size or power rationale, dependence-aware uncertainty and multiplicity policy. Report effect sizes and intervals, not just significance. Use block bootstrap or clustered analysis where justified; synthetic seeds and task families are replication units, not overlapping windows.
- Preserve negative evidence, failed runs, unknowns, resource exhaustion and data provenance. Do not silently retune on protected results. A changed hypothesis or method requires a new version and fresh evidence.

## 3. Hypothesis protocols

### H01 — Event Language Efficiency

**Status:** Open. **Structural dependencies:** CE-01, CE-03.

**Hypothesis:** Event sentences reduce total representation and retrieval cost at matched structural fidelity.

**Controls and experimental arms:** Raw numerical windows; fixed segmentation; adaptive event sentences with native drilldown.

**Intervention and design:** Vary granularity, overlap, event vocabulary and query complexity. Use identical raw observations and protected event labels. Include extraction, storage, indexing, LLM tokens and native verification costs.

**Endpoints:** Total cost per correct retrieved structure; protected-event recall; reconstruction coverage. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Hold out instruments, periods and event families; freeze vocabulary and segmentation policy before evaluation.

**Defeating result:** No material cost reduction at matched recall, or systematic loss of protected events. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Segmentation, vocabulary, overlap or event-boundary residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-002](../papers/MI-SESI-002-Market-Event-Language-and-Representation.md), [SPEC-001](../specs/SPEC-001-Market-Event-and-Event-Sentence.md), [EX-001](../examples/EX-001-From-Price-Series-to-Event-Sentences.md).

### H02 — Normalization Intelligence Contribution

**Status:** Open. **Structural dependencies:** CE-02, CE-03.

**Hypothesis:** Learned X/Y normalization contributes materially to recognition quality and cost, beyond downstream recognizer complexity.

**Controls and experimental arms:** Three normalization levels (none, fixed, learned/protected) crossed with simple and complex recognizers; matched tuning budgets.

**Intervention and design:** Use controlled X origin, scale, bounded warp, Y offset, amplitude, volatility, slope, sampling and noise perturbations. Cross positive structure-preserving and negative protected-feature-changing cases. Fit only on development data.

**Endpoints:** Balanced error at fixed coverage; false folding; total cost; normalization main effect and interaction with recognizer. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Hold out perturbation combinations, pattern families and market periods. Report raw duration/amplitude and native evidence.

**Defeating result:** Negligible incremental contribution, unacceptable folding, or negative transfer on fresh families. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Action order, coupling, transformation cost, protected feature or CCC-local policy residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-003](../papers/MI-SESI-003-XY-Normalization-and-Structural-Alignment.md), [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md), [EX-002](../examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md), [EXT-001](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md).

### H03 — Two-Ways CCC Falsification

**Status:** Open. **Structural dependencies:** CE-06, CE-08.

**Hypothesis:** Independently callable support and opposition improve counterexample discovery and rejection of unsuitable methods.

**Controls and experimental arms:** Ordinary signed classifier; calibrated positive/negative evidence model; Two-Ways CCC with matched evidence and budgets.

**Intervention and design:** Vary counterexample prevalence, evidence dependence, missingness and conflicting evidence. Keep support/opposition groups and neutral observations separate.

**Endpoints:** Counterexample recall at matched coverage; false acceptance; localization cost; conflict and unknown calibration. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Use fresh counterexamples and disjoint evidence groups; test high-high conflict and low-low ignorance separately.

**Defeating result:** No improvement over matched alternatives, or apparent gains explained by excessive abstention. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Evidence grouping, coverage, Boolean composition or confidence-policy residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-007](../papers/MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md), [SPEC-005](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md), [EX-005](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md).

### H04 — Encoding-Assisted Localization

**Status:** Open. **Structural dependencies:** CE-03, CE-04.

**Hypothesis:** Encoding-assisted calling followed by native verification improves the recall-cost frontier.

**Controls and experimental arms:** Exhaustive native search; conventional approximate nearest-neighbor retrieval; SI encoding plus native verification and fallback.

**Intervention and design:** Vary index size, dimension, distortion, candidate budget, stale revisions and protected distinctions. Include index build/update and fallback cost.

**Endpoints:** Recall against exhaustive native accepted set; total latency and resource cost; false native acceptance; unknown coverage. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Freeze native acceptance contract and evaluate held-out queries, index updates and out-of-distribution structures.

**Defeating result:** Recall loss beyond registered tolerance or verification and maintenance overhead erase savings. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Encoding distortion, calling budget, index freshness or native comparison residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-005](../papers/MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md), [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md), [EX-003](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md).

### H05 — Human–Native Method Complementarity

**Status:** Open. **Structural dependencies:** CE-07, CE-08.

**Hypothesis:** Human-seeded and native discovery provide complementary method intelligence under common qualification.

**Controls and experimental arms:** Human-seeded only; native discovery without supplied traditional patterns; hybrid discovery.

**Intervention and design:** Match data, candidate counts, model/tool access and exploration budgets. Log inherited vocabulary and method provenance; distinguish explicit seeding from pretrained knowledge.

**Endpoints:** Time and cost to first qualified method; diversity of independently qualified methods; falsification cost; negative transfer. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Use protected chronological partitions and identical G0–G6 gates; repeat across regimes and random seeds.

**Defeating result:** Hybrid has no material advantage over best single-source arm or persistent negative transfer. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Seed quality, source bias, search allocation or structural imitation residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-008](../papers/MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md), [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [EX-004](../examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md).

### H06 — Residual-Driven Information Integration

**Status:** Open. **Structural dependencies:** CE-01, CE-09.

**Hypothesis:** Selective residual-driven companion acquisition improves cost-adjusted performance relative to fixed or indiscriminate integration.

**Controls and experimental arms:** Price-only; fixed companions; regularized joint model; residual-driven; residual-driven plus proactive exploration; learned acquisition.

**Intervention and design:** Vary source cost, delay, reliability, redundancy and interaction strength. Permit only as-of observations; log every call, rejected source and rollback.

**Endpoints:** Fresh opportunity-level utility net of execution and acquisition costs; diagnostic accuracy; coverage; acquisition cost. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Hold out regimes and source availability changes; evaluate fresh branch candidates independently.

**Defeating result:** No incremental benefit over matched alternatives or gains disappear after source costs and temporal audit. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Source selection, alignment, missingness, interaction or stopping-policy residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-010](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md), [EXT-002](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md).

### H07 — Subject-Aware Failure Localization

**Status:** Open. **Structural dependencies:** CE-10, CE-06.

**Hypothesis:** Subject-behavior evidence improves localization of some method failures without unjustified attribution.

**Controls and experimental arms:** Price-only; price plus context; price/context plus subject-behavior evidence; oracle mechanism diagnostic upper bound (not deployable).

**Intervention and design:** Use AMSIL controlled mechanisms with hidden truth; vary mixtures, observational equivalence, noise and information delays. Include ordinary nonstrategic causes.

**Endpoints:** True mechanism candidate-set coverage; set size at matched coverage; false attribution; diagnostic cost; abstention. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Hold out agent policies and mixtures; independent evaluator accesses hidden truth only after predictions freeze. Real-market tests require independently corroborated labels.

**Defeating result:** No incremental localization value or higher false attribution at matched coverage. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Identifiability, observation, competing explanation or subject-behavior representation residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-011](../papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md), [EXT-003](../extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md).

### H08 — Intervention-Driven Method Branching

**Status:** Open. **Structural dependencies:** CE-09, CE-10, CE-08.

**Hypothesis:** Residual-localized branching improves adaptation relative to frozen or globally regenerated methods.

**Controls and experimental arms:** Frozen parent; periodic retraining; global regeneration; localized CDE branch with independent qualification.

**Intervention and design:** Introduce controlled environment, crowding, execution and subject-policy changes. Match adaptation budget and access to new evidence; include false alarms and no-change controls.

**Endpoints:** Fresh net opportunity utility and risk; time to qualified adaptation; total adaptation cost; false branch rate; rollback frequency. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Separate detection/development from fresh branch qualification; include unseen regimes and recurrence of parent applicability.

**Defeating result:** Branches fail fresh tests, overfit, or incur higher cost/risk than alternatives without compensating benefit. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Decay mechanism, branch scope, change detection, qualification or rollback residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-010](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md), [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md), [EXT-004](../extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md).

### H09 — Structured Method Learning Efficiency

**Status:** Open. **Structural dependencies:** CE-09, CE-11.

**Hypothesis:** Explicit structured method intelligence reduces repeated LLM exploration at matched independently evaluated quality.

**Controls and experimental arms:** A general LLM; B inference scaling; C generic method framework; D MI-SESI specs; E persistent MI-SESI method intelligence. Add knowledge-matched prose and raw transcript memory controls.

**Intervention and design:** Cross model versions and inference budgets separately; use goal-given tasks and repeated task families. Account for setup, human research, retrieval, validation, maintenance and failed runs.

**Endpoints:** Cumulative cost to matched quality; qualification rate; repeated discovery cost; counterexample reuse; transfer success. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Use private novel tasks, contamination audit, frozen model/tool versions and independent blind functional evaluation. Do not require SI terminology.

**Defeating result:** No reusable advantage, quality loss, or setup and maintenance offset savings over registered task horizon. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Knowledge supply, organization, memory, inference budget or transfer residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-012](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md), [EXT-005](../extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md).

### H10 — Cross-Domain Method Transfer

**Status:** Open. **Structural dependencies:** CE-02, CE-04, CE-09, CE-11.

**Hypothesis:** A subset of the SI kernel transfers to AI Geometrics with useful adaptation savings and preserved target-domain distinctions.

**Controls and experimental arms:** Target-native implementation; generic transfer; SI kernel reuse/adaptation; source-only transfer as negative control.

**Intervention and design:** Transfer contracts and intelligence responsibilities, not market conclusions. Vary spatial orientation, anisotropy, scale, sparse sampling and uncertainty. Record reuse/adapt/rediscover/defer/reject dispositions.

**Endpoints:** Target conformance; native localization quality; total adaptation cost; protected-feature violations; target-domain qualification. Register the primary contrast and guardrails before evaluation.

**Independent evidence:** Use held-out geological structures and independent geological expertise; real exploration claims require independent survey/assay evidence.

**Defeating result:** Adaptation cost exceeds reuse benefit or protected distinctions fail; target-native methods outperform without compensating savings. An imprecise estimate alone is inconclusive, not proof of equivalence.

**Method Learning Residual:** Role correspondence, spatial metric, generative mechanism or target evidence residual. Archive both supporting and opposing evidence and propose only scoped candidate deltas.

**Traceability:** [MI-SESI-012](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md), [EXT-006](../extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md).

## 4. Priority laboratory designs

### 4.1 H02: XYNSI factorial sensitivity laboratory

Use the EX-002 synthetic fixture as a regression test, not as the confirmatory population. Construct independent pattern families and perturbation distributions with known labels. The 3 × 2 factorial separates normalization and recognition complexity. For an error endpoint L (lower is better), estimate the normalization contrast at each complexity level as L(fixed,c) − L(learned,c). The interaction is the difference between those contrasts. Report both effects with uncertainty; do not assign a universal percentage of intelligence to normalization. Record transformation loss and protected-feature violations independently of average distance. A robust operating region is preferable to a single tuned optimum. NISSA is a prospective independent research relay.

### 4.2 H07–H08: AMSIL mechanism and adaptation laboratory

Use hidden simulator truth to evaluate inverse candidate sets, never to generate operational predictions. First test localization (H07), then test whether that localization actually improves adaptation (H08). Include observationally equivalent mechanisms, delayed information, false alarms and unchanged regimes. A smaller candidate set is useful only when coverage is preserved. A successful diagnosis does not authorize a branch. Freeze parent, delta and candidate scope; independently evaluate the child. Preserve parent applicability where warranted, and stop when no fresh evaluation partition remains. ACMI is a prospective independent research relay.

### 4.3 H09: scaling and cumulative method intelligence

Distinguish training-scale comparisons (different model checkpoints with potentially different data), inference-scale comparisons (same checkpoint, varying inference budget), and organizational comparisons (same model and comparable budget, different method assets). D versus E tests persistent organization only when both receive equivalent initial knowledge. B versus D compares resource–quality frontiers, not a pure causal effect of architecture. Include all human specification and maintenance costs in full-cost accounting, and separately report marginal reuse cost. Evaluate functionally equivalent alternative architectures without requiring SI vocabulary. Public repository exposure cannot be ruled out merely by prompting a model not to use it; use novel private tasks and disclose remaining contamination uncertainty.

## 5. Decision rules and statistical interpretation

For a registered benefit endpoint, orient the effect so positive means improvement. Let delta be the minimum meaningful improvement and [L,U] the registered uncertainty interval. A scoped supportive result requires L > delta and all guardrails passed. A result with U < delta defeats the registered minimum-benefit claim within the tested scope, provided the design is valid and adequately precise. Otherwise the result is inconclusive. A guardrail violation blocks operational qualification regardless of benefit; it may also defeat a hypothesis whose claim explicitly requires that guardrail. Invalid temporal or experimental integrity yields an invalid experiment, not a negative scientific result. These are proposed decision conventions, not universal statistical laws. Register confidence level and multiplicity adjustments in advance.

Illustrative executable decision fixture (synthetic intervals only):

```python
def classify(lo, hi, delta, valid=True, guardrails=True):
    if lo > hi:
        raise ValueError("invalid interval")
    if not valid:
        return "INVALID"
    if not guardrails:
        return "GUARDRAIL_FAILED"
    if lo > delta:
        return "SUPPORTIVE_IN_SCOPE"
    if hi < delta:
        return "DEFEATED_IN_SCOPE"
    return "INCONCLUSIVE"

assert classify(.12, .25, .10) == "SUPPORTIVE_IN_SCOPE"
assert classify(-.04, .08, .10) == "DEFEATED_IN_SCOPE"
assert classify(.02, .18, .10) == "INCONCLUSIVE"
assert classify(.10, .20, .10) == "INCONCLUSIVE"
assert classify(.12, .25, .10, guardrails=False) == "GUARDRAIL_FAILED"
assert classify(.12, .25, .10, valid=False) == "INVALID"
```

## 6. Dual evaluation scorecards

| Application performance | Method intelligence performance |
|---|---|
| Net opportunity-level utility, including abstentions | Cost and time to first qualified method |
| Executable prices, costs, liquidity and capacity | Counterexample discovery and rejection efficiency |
| Risk, drawdown and regime robustness | Residual localization and candidate-set coverage |
| Independent forward validation | Branch survival, rollback and failure reuse |
| Target-domain protected features | Transfer quality and cumulative resource cost |

Report both scorecards; do not combine them into a single score without a registered weighting policy. A failed trading candidate may still provide valuable falsification evidence. A profitable backtest alone does not establish method learning.

## 7. Experiment record and evolution

Each experiment should archive the following candidate record, with immutable references rather than mutable labels:

```yaml
experiment_id: MI-SESI:experiment:H02:001
hypothesis_ref: H02@0.1.0
status: planned
protocol_revision: 1
population_ref: null
partition_refs: []
arm_refs: []
primary_endpoint: null
minimum_meaningful_effect: null
uncertainty_and_multiplicity_policy: null
budget_ref: null
stopping_rule_ref: null
protected_feature_policy_ref: null
model_and_code_revision_refs: []
evidence_refs: []
opposing_evidence_refs: []
residual_refs: []
independent_evaluator_ref: null
result: not_run
```

Null fields are deliberately unresolved, not defaults. A protocol with unresolved essential fields is not ready for confirmatory execution. After evaluation, archive the result and uncertainty, then localize residuals through BU-06/BU-09. A CDE proposal may revise the method or the research claim, but must retain lineage and require fresh evaluation. Do not erase failed hypotheses or overwrite evidence.

## 8. Staged execution and dependencies

| Stage | Primary work | Hypotheses enabled |
|---|---|---|
| MVP-0 | Native event, metric and execution conformance | H01 pilot, H02 fixed-policy baseline |
| MVP-1 | CCC, differential tree, triggering and two-way evidence | H01–H03, H05 pilots |
| MVP-2 | Method registry, independent validation and CDE | H05, H08, H09 pilots |
| MVP-3 | Encoding, index and native verification | H04 |
| MVP-4 | Companion and subject plugins, competitive adaptation | H06–H08 |
| Cross-domain relay | Independent target-domain contracts and evaluation | H10 |

The XYNSI and AMSIL synthetic laboratories can proceed in parallel with engineering prerequisites. H09 may begin with bounded non-trading tasks before integrated evaluation. Stage completion does not settle a hypothesis. Sample sizes, market datasets, model versions, thresholds and geological partners remain open until protocol registration.

## 9. Research governance and relay

Maintain H01–H10 as stable identifiers. Extension-local hypotheses refine rather than replace them. Link evidence to the corresponding EV records in Claims and Evidence. Future governance documents (planned in this release sequence): `BASELINES-AND-RELATED-WORK.md`, `OPEN-RESIDUALS-AND-RELAY.md`, `MVP-VALIDATION-ROADMAP.md`, and `FALSIFICATION-PROTOCOL.md`.

The goal is not to protect SI from falsification. It is to make comparative advantages, failures and boundaries explicit enough to become reusable method intelligence. A better competing architecture is a research result and a potential source of IBMT and DGML-IFL relay.
