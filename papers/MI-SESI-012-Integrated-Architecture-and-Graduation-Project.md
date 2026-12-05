# MI-SESI-012 — Integrated Architecture and Graduation Project

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Status:** Proposed research architecture  
**License:** Apache-2.0

## Abstract

MI-SESI is an applied research program investigating how intelligence discovers, qualifies, organizes and evolves methods in temporal, multi-subject and competitive environments. Rather than proposing a particular trading strategy, it integrates event language, normalization, native metric organization, CCC encoding, two-phase localization, bidirectional evidence, independent execution validation and residual-driven evolution into a growing method intelligence system. This paper consolidates the preceding eleven papers into seven logical layers, nine Brain Units (BUs), cross-cutting control planes and five independently testable MVP stages. It also proposes a controlled comparison of LLM scaling and structured method learning, and a prospective shared kernel for Market Informetrics and AI Geometrics. All performance advantages remain hypotheses; no implemented system or profitable strategy is claimed.

## 1. Research positioning

The first SI integrated graduation project uses markets as an experimental environment, not as a promise of investment returns. Markets offer repeated observations, measurable outcomes, changing conditions and adaptive participants. These properties make them useful but demanding environments for testing method learning.

The central research question is whether a system can accumulate reusable intelligence from both successful and unsuccessful methods, rather than repeatedly optimize isolated predictions. A failed trading hypothesis may yield useful falsification or localization intelligence; profitable historical results alone do not establish growing method intelligence.

The architecture inherits DGML-IFL (Dynamic-Growing Method Learning and Iterative Falsification/Localization), CDE (Constrained Delta Evolution), Two-Ways CCC, Differential Trees (DT), UTN (Universal Type and Name), IBMT, GRMI, LMSI, MSCWEA and CICWE. These are inherited research constructs, not independently established performance guarantees. Their integration and qualification are the responsibility of this project.

## 2. Integration of the preceding papers

| Paper | Architectural responsibility |
|---|---|
| [001](MI-SESI-001-Introduction-and-Research-Positioning.md) | Research positioning and boundaries |
| [002](MI-SESI-002-Market-Event-Language-and-Representation.md) | Event language, sentences and trajectory channels |
| [003](MI-SESI-003-XY-Normalization-and-Structural-Alignment.md) | Normalization and alignment intelligence |
| [004](MI-SESI-004-Metric-Distance-and-Structural-Organization.md) | Native metrics, CCC and differential organization |
| [005](MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md) | Auxiliary encoding and native verification |
| [006](MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md) | Trigger–impact structure |
| [007](MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md) | Bidirectional evidence and method discovery |
| [008](MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md) | Inherited, native and hybrid discovery |
| [009](MI-SESI-009-Execution-Validation-and-Method-Qualification.md) | Independent qualification |
| [010](MI-SESI-010-Residual-Driven-Method-Evolution.md) | Residual localization and controlled evolution |
| [011](MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md) | Subject intervention and competitive intelligence |

## 3. Seven logical layers

| Layer | Responsibility | Principal BUs |
|---|---|---|
| L1 Market Information Representation | Point-in-time observations, events and sentences | 01, 02 |
| L2 Normalization and Alignment | X, Y and coupled transformations; protected features and residuals | 03 |
| L3 Structural Organization | Native metric perspectives, CCC, DT and trajectory populations | 03 |
| L4 Encoding and Structural Localization | Auxiliary Euclidean calling and native evidence verification | 04 |
| L5 Triggering Method Discovery | Triggering pattern, zone, impact and opposing evidence | 05, 06 |
| L6 Execution and Independent Validation | Executability, costs, risk, falsification and qualification | 07 |
| L7 Competitive and Growing Method Intelligence | Registry, residuals, branching, transfer and competitive adaptation | 08, 09 |

Layers are responsibility boundaries, not mandatory deployment tiers. A BU may serve multiple layers. The architecture supports multi-center calling and feedback rather than a rigid pipeline.

## 4. Nine Brain Units and interface contracts

| BU | Input | Output and responsibility |
|---|---|---|
| BU-01 Event Representation | Timestamped observations | Versioned multi-granularity events with native evidence references |
| BU-02 Sentence Discovery | Events and segmentation policy | Overlapping sentences, trajectory candidates, coverage records |
| BU-03 Structural Organization | Sentences and normalization/metric policies | Native CCC and DT structures, alignment records, residuals |
| BU-04 Encoding and Localization | Query and versioned structural index | Candidate calls, native verification, coverage and encoding residuals |
| BU-05 Method Discovery and Proposal | Structural populations, inherited methods, LLM proposals | Candidate Trigger–Impact Method SOS |
| BU-06 Two-Ways Evidence and Falsification | Candidate methods and eligible evidence | Supporting/opposing CCC, conflicts, unknowns, investigation requests |
| BU-07 Execution and Independent Validation | Frozen candidate and protected evaluation data | Reproducible execution report and scoped qualification decision |
| BU-08 Method Intelligence Library | Candidate versions, decisions and evidence | UTN-addressable registry, lifecycle and lineage |
| BU-09 Method Evolution | Residuals, failures, registry and budgets | Competing explanations, constrained Delta proposals, candidate branches |

Every interface must carry object identity, schema and policy versions, evidence references, observation/availability times, applicable perspective and explicit residuals. Missing evidence must be represented as unknown, not silently converted to zero. BU-09 cannot grant qualification; BU-07 owns that decision under a frozen protocol. See [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md).

![Nine-BU growing method intelligence loop](../figures/Fig-011-Nine-BU-Growing-Method-Intelligence-Loop.png)

## 5. Cross-cutting control planes

- **Temporal Evidence Governance:** distinguish occurrence time, availability time, decision time and outcome horizon. Enforce point-in-time data and prohibit future-derived features in online calling.
- **Perspective and Granularity Control:** version segmentation, X–Y normalization, metric definitions and protected native features. Prevent silent equivalence changes.
- **Evidence and Confidence Control:** preserve independent supporting and opposing evidence, coverage, dependence, conflicts and unknowns. Confidence scores require calibration before probabilistic interpretation.
- **Execution and Risk Control:** enforce executable prices, costs, liquidity, exposure limits and abstention; simulation is not live authorization.
- **Lifecycle and Provenance Control:** immutable method versions, lineage, scoped qualification, suspension, rollback and retirement.
- **Resource and Human Governance:** bound search, LLM calls, simulation and branching; record approvals and stop conditions. Changes to qualification criteria require a separately versioned protocol, not candidate-driven relaxation.

## 6. Integrated calling and learning loop

The default path is observations → events → sentences → native organization → auxiliary calling → native verification → candidate method → two-ways evidence → independent validation → registry → residual-driven evolution. In MVP-0 through MVP-2, direct native calling substitutes for auxiliary encoding.

```text
for each permitted discovery cycle:
    build point-in-time events and sentences (BU-01, BU-02)
    organize under frozen perspectives (BU-03)
    call candidates and verify native evidence (BU-04 or native baseline)
    propose methods from inherited, native and hybrid paths (BU-05)
    construct supporting/opposing evidence and residuals (BU-06)
    freeze candidate version and evaluation protocol (BU-08)
    evaluate on protected data (BU-07)
    archive decision, evidence and scope (BU-08)
    localize residuals and propose bounded Deltas (BU-09)
    return changed candidates to discovery and fresh qualification
    stop on budget, evidence exhaustion or no justified Delta
```

Historical impact observations may guide discovery but cannot enter online triggering features. Evaluation outcomes may guide subsequent discovery only after that evaluation partition is retired from independent use. The final holdout is not an iterative feedback source.

## 7. Method SOS and lifecycle

A Method SOS is a versioned structural method object, not merely a strategy name or executable script. Its minimum contents are UTN, version, origin, applicable perspectives, normalization policy, triggering pattern CCC, triggering zone, impact CCC/trajectory channel, supporting and opposing evidence, execution and exit contract, validation history, subject-intervention evidence, residuals, parent/branch references and lifecycle state.

Candidate → Under Validation → Qualified Active is the normal admission path. Failed candidates remain archived as unqualified. Qualified methods may become Suspended or Retired; a branch is a new candidate with its own identity and lineage, not an inherited qualification. Reactivation requires appropriate fresh evidence. Qualified Active means eligible within a declared research scope, not permission to trade real capital.

The registry retains transferable components of failed and retired methods, including calling paths, negative evidence and evolution experience. See [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md).

## 8. Four integration principles

1. **Method Source Diversity, Method Qualification Equality.** Historical human methods, LLM proposals, native SI discovery and hybrids enter the same qualification process. Source reputation may guide exploration, not replace evidence.
2. **Normalization as Front-Loaded Intelligence.** Learn which differences to remove, preserve or investigate. Evaluate the contribution of normalization separately from downstream recognition and encoding.
3. **Intervention-Driven Method Branching.** Detect unexplained behavior, localize residuals, compare explanations, falsify and propose a branch. Intervention evidence does not itself qualify a method or identify a participant.
4. **Scaling and Structured Method Learning as Complementary Intelligence Growth.** Test whether explicit reusable method structures reduce repeated exploration or improve evolution relative to general LLM capability alone. Complementarity is a hypothesis, not an assumed result.

LLMs serve front-end exploration, method proposal, semantic translation and back-end interpretation. Deterministic contracts and independent validation govern admission. A fluent explanation is not a substitute for evidence.

## 9. Five-stage MVP roadmap

| Stage | Minimum scope | Exit evidence |
|---|---|---|
| MVP-0 Minimal Native Loop | One instrument, one time scale, fixed segmentation and metric, simple execution simulator | Hand-checkable event-to-outcome replay; temporal and execution conformance tests pass |
| MVP-1 Structural Pattern Intelligence | CCC, DT, trigger–impact model and two-ways evidence | Reproducible positive/negative populations; comparison with simple pattern baseline |
| MVP-2 Growing Method Intelligence | LLM proposals, frozen qualification, registry, residual localization and bounded branching | At least one complete candidate–decision–residual–branch–revalidation cycle, including negative outcomes |
| MVP-3 Encoding-Assisted Intelligence | Auxiliary Euclidean calling, native verification and coverage audit | Measured recall, false calls, missed calls and end-to-end cost versus native search |
| MVP-4 Contextual and Competitive Evolution | Multi-scale events, companion plugins, subject hypotheses, regime changes and transfer | Controlled incremental comparisons and independent tests of adaptation; unresolved causes retained |

Each stage is independently stoppable, reproducible and archivable. Stage completion demonstrates engineering conformance, not necessarily empirical superiority. Failure to meet a performance hypothesis is a valid research result. Start with a price-taker simulator; market impact and adaptive multi-agent interaction are later extensions.

## 10. Bottom-up integrated laboratory

Consider a synthetic instrument with decision-time prices 100, 98, 100, 102 at times 0–3. A candidate identifies a recovery pattern and confirms at time 3. It may enter only at the next executable observation, not retroactively at 102. Suppose the next executable price is 103 and the fixed-horizon exit is 105. With illustrative round-trip costs of 0.4 price units per share, net P&L is 1.6 per share, or approximately 1.55% of entry price. A second independent occurrence with entry 103 and exit 100 produces −3.4 per share, or approximately −3.30%. Equal one-share trades yield total net P&L −1.8.

BU-01/02 express the observable recovery; BU-03 groups the structure under a fixed metric; BU-04 calls comparable historical structures; BU-05 proposes the trigger and horizon; BU-06 retains both outcomes; BU-07 records execution and costs; BU-08 archives the candidate; BU-09 investigates the conflicting impact population. A volume-based filter may be proposed if discovery evidence supports it, but must be frozen and evaluated on fresh data. Two examples cannot establish statistical validity, and the second outcome does not prove an inverse strategy.

This is a hand-checkable synthetic illustration, not an executed experiment. The full lab is [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md).

## 11. Independent validation and dual scorecards

Use chronological discovery, development and protected test partitions; walk-forward evaluation; purging and embargo where overlapping feature/outcome windows create leakage; point-in-time universe membership and corporate-action handling; realistic execution assumptions; and multiple-testing controls. Fit normalization, encoding and thresholds only on permitted data. Report sample size, uncertainty, dependence and regime sensitivity. Compare with no-trade, simple momentum/reversal and fixed-pattern baselines as appropriate to the task.

| Trading scorecard | Method intelligence scorecard |
|---|---|
| Net returns after costs; drawdown; risk-adjusted performance | Cost and time to first qualified method |
| Turnover, liquidity and capacity sensitivity | Falsification efficiency and residual localization accuracy where truth is known |
| Out-of-sample stability and execution feasibility | Branch usefulness, reuse, diversity, transfer and repeated-search reduction |
| Exposure and failure severity | Provenance completeness, abstention quality and evolution cost |

Report both scorecards separately. Do not hide trading failure behind an aggregate intelligence score, or equate trading success with method-learning success. Predeclare evaluation thresholds and resource budgets. See [SPEC-007](../specs/SPEC-007-Execution-and-Independent-Validation.md) and [FALSIFICATION-PROTOCOL](../research/FALSIFICATION-PROTOCOL.md).

## 12. Scaling versus structured method learning

The question is not whether future LLMs will reproduce this exact architecture, but whether explicit method organization changes the cost, reliability and cumulative character of solving the same research problem.

| Arm | Research condition |
|---|---|
| A | General LLM, goal only, fixed baseline inference budget |
| B | Same LLM and goal, increased inference/exploration budget |
| C | Same LLM with generic method-learning framework |
| D | Same LLM with MI-SESI architecture and specifications |
| E | Same architecture plus persistent falsification, archiving and controlled evolution |

Use identical task definitions, permissible data and independent evaluation; compare A/C/D/E at matched resource budgets and B over a budget curve. Record tokens, tool calls, wall time, compute and human intervention separately. Measure architecture completeness, executable conformance, discovery cost, falsification, reuse and longitudinal growth as well as trading outcomes. Control for public-repository contamination with held-out novel tasks and report uncertainty about training exposure. Distinguish inference-budget scaling from model-training scaling; comparisons across model generations require a separate protocol. D receives more explicit prior knowledge than A, so the comparison measures the value of that intervention, not intrinsic model intelligence. E must account for accumulated historical compute and storage.

If unstructured approaches outperform SI, archive their methods and investigate transfer. No timetable for autonomous discovery or AGI follows from this experiment. See [EXT-005](../extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md).

## 13. Competitive environments and progressive information integration

Begin with price-only methods. Introduce volume, companion lines, macroeconomic events and subject evidence when residuals justify investigation. Compare each addition against the frozen simpler baseline; retain, reject or branch according to fresh evidence. Context may also seed independent discoveries in later stages.

Subject intelligence prioritizes behavior and method hypotheses over identity attribution. Similar observed patterns may arise from different mechanisms. Legal strategic behavior, ordinary liquidity effects, noise and manipulation must not be conflated. Public observations generally cannot uniquely identify actors or causal intent. Maintain competing explanations and explicit unknowns. Subject evidence initially controls confidence, abstention and investigation rather than directly authorizing trades.

## 14. Shared SI kernel and AI Geometrics relay

![Scaling, structured learning and cross-domain relay](../figures/Fig-012-Scaling-Structured-Learning-and-Cross-Domain-Relay.png)

| Shared kernel | Market Informetrics | AI Geometrics (prospective) |
|---|---|---|
| Event/structural language | Temporal market sentences | Spatial geological structural sentences |
| Normalization and metrics | Time, amplitude and slope | Spatial scale, orientation, strata and measurement uncertainty |
| CCC/DT and encoding | Pattern and trajectory populations | Geological feature and anomaly populations |
| Candidate methods | Trigger–impact hypotheses | Indicator–target hypotheses |
| Independent validation | Historical execution and forward tests | Held-out surveys, sampling and drilling evidence where available |
| Residual evolution | Regime and subject changes | Geological heterogeneity and incomplete observations |

Share contracts, registry, calling, evidence organization and constrained evolution where conformance permits. Do not assume temporal and spatial metrics, causality, sampling costs or validation horizons are equivalent. AI Geometrics is a separate proposed graduation project and repository. Transfer is itself a testable hypothesis, not a prerequisite for MI-SESI success. See [EXT-006](../extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md).

## 15. Research hypotheses and falsification priorities

| ID | Hypothesis | Evidence that would weaken it |
|---|---|---|
| H01 | Event language reduces expression/search cost | No savings at comparable recognition quality |
| H02 | Normalization carries substantial recognition intelligence | Ablation shows negligible contribution or excessive folding |
| H03 | Two-Ways CCC improves falsification | No improvement over matched ordinary evidence models |
| H04 | Encoding plus native verification improves localization efficiency | Recall loss or verification cost offsets gains |
| H05 | Human seeding and native discovery are complementary | Hybrid search offers no benefit or persistent negative transfer |
| H06 | Residual-driven context integration is preferable to uncontrolled stacking | No improvement in cost-adjusted independent performance |
| H07 | Subject evidence helps localize some failures | No incremental localization value under controlled tests |
| H08 | Intervention-driven branching improves adaptability | Branches overfit or fail fresh regime tests |
| H09 | Structured method learning reduces repeated LLM exploration | Matched-budget experiments show no reusable advantage |
| H10 | Part of the kernel transfers to AI Geometrics | Domain adaptation cost exceeds reuse benefit |

Prioritize H02, H07, H08 and H09 while maintaining a minimal native baseline. These are proposed hypotheses, not established claims. Detailed protocols belong in [TESTABLE-HYPOTHESES](../research/TESTABLE-HYPOTHESES.md) and [MVP-VALIDATION-ROADMAP](../research/MVP-VALIDATION-ROADMAP.md).

## 16. Graduation project deliverables and repository boundaries

The initial release delivers research papers, eight interface specifications, eight bottom-up laboratory designs, six extensions, research governance documents and architectural figures. It is a specification-first release, not a runtime distribution. Implementation should begin with typed contracts, deterministic replay, synthetic fixtures and conformance tests before introducing expensive models or live data integrations. Suggested implementation modules are described in [implementation/README](../implementation/README.md).

Each MVP stage should archive code/configuration versions, dataset manifests, evidence availability rules, seeds, execution assumptions, test results, resource budgets and negative results. No fabricated experiment output or placeholder implementation should be presented as completed work.

Keep foundational research separate: NISSA (Normalization Intelligence and Structural Sensitivity Analysis) develops general normalization and sensitivity methods; ACMI (Adversarial and Competitive Method Intelligence) develops general multi-subject and competitive learning. MI-SESI retains domain interfaces and experiments rather than duplicating these prospective repositories. Future relay destinations are proposed, not published DOI claims. See [relay/README](../relay/README.md), [EXT-001](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md) and [EXT-003](../extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md).

## 17. Explicit residuals and conclusion

Open residuals include nonstationarity, selection bias, metric validity, normalization–CCC co-adaptation, encoding coverage, evidence dependence, causal non-identifiability, market impact, multiple testing, resource-bounded search, method decay, and the cost of maintaining a growing registry. The restricted MVP is intended to be tractable; the complexity of a competitive live system is not established and may be substantially greater. The nine BUs and seven layers are proposed logical decompositions, subject to revision through conformance and empirical results.

**Market Informetrics is not merely a system that learns trading methods. It is an experimental system for learning how intelligence discovers, validates, organizes and evolves methods in a changing and competitive world.**

The graduation project succeeds as a research program by making its hypotheses testable, its failures informative, and its method intelligence reusable. It must earn any stronger claims through independent evidence.

---

**Navigation:** [Previous paper](MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md) · [Repository contents](../CONTENTS.md) · [First specification](../specs/SPEC-001-Market-Event-and-Event-Sentence.md)

*Relative links to specifications, figures and other planned assets follow the agreed v0.1.0 repository structure and become active as those assets are generated.*
