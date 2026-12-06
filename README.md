# Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)

*An Applied Research Program for Growing Method Intelligence in Temporal, Multi-Subject, and Competitive Environments*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · December 2026  
**Status:** Specification-first research release; implementation and empirical validation pending  
**License:** [Apache-2.0](LICENSE)

[Start here](START-HERE.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md) · [Figure index](FIGURE-INDEX.md) · [Implementation roadmap](implementation/README.md) · [Relay invitation](RELAY-INVITATION.md)

## 1. Research positioning

Market Informetrics asks whether an intelligent system can learn not merely to predict market movements, but to discover, test, organize, falsify, reuse and evolve the methods by which it recognizes and responds to those movements.

Markets provide a demanding research environment: continuous observations, measurable outcomes, changing regimes, incomplete evidence, execution constraints and intelligent participants who adapt to one another. A method that worked historically may fail because its structural assumptions were wrong, its environment changed, its execution became costly, or competing subjects changed the process that generated its observations.

MI-SESI is the first proposed integrated Structural Intelligence (SI) graduation project in a paired applied research program. Market Informetrics investigates temporal and competitive structures; the planned AI Geometrics project investigates spatial structures and mineral exploration under sparse evidence. Their shared research objective is growing method intelligence, not a universal domain-independent predictor.

> Learn the method, learn its boundary, preserve its counterevidence, and learn how to evolve it.

This repository is a research architecture and specification package, not a production trading platform, investment recommendation, or demonstration of profitability.

## 2. Core research contributions proposed for investigation

- **Event Language:** express observations as typed, multi-granularity events and overlapping event sentences with native evidence references, rather than repeatedly rebuilding numerical feature pipelines.
- **Normalization Intelligence:** treat X (time), Y (value) and their coupling as learnable comparison policies. Preserve protected distinctions, transformation costs and information-loss residuals.
- **Native Structural Organization:** organize comparable objects using perspective-scoped metric relations, CCC, differential trees and trajectory channels. Do not assume threshold similarity is transitive.
- **Two-Phase Localization:** use Euclidean encoding for candidate calling, then verify candidates against native evidence and structural constraints. Record retrieval coverage and encoding distortion.
- **Triggering Pattern–Zone–Impact:** learn the recognizable antecedent pattern, the admissible triggering zone and the subsequent impact trajectory as distinct objects. Future outcomes are labels for historical learning, not online recognition inputs.
- **Two-Ways CCC:** retain supporting and opposing evidence independently, distinguish conflict from ignorance, and permit abstention rather than forcing a decision.
- **Human-Seeded and Native Discovery:** inherit useful human knowledge without inheriting unvalidated confidence; allow native and hybrid discovery under the same qualification requirements.
- **Residual-Driven Evolution:** localize structural, contextual and subject-intervention residuals; propose bounded, reversible CDE changes and validate child methods independently.
- **Competitive Method Intelligence:** investigate how adaptive participants affect method validity, while distinguishing observable behavior from unidentifiable identity, intent or legality.

These are design commitments and research hypotheses, not established comparative advantages. See [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md).

## 3. Integrated architecture

The seven logical layers are market information representation; normalization and alignment; structural organization; encoding and localization; triggering method discovery; execution and independent validation; and competitive and growing method intelligence. They are responsibilities, not a mandatory deployment topology.

The following nine Brain Units (BUs) implement the logical learning loop described in [MI-SESI-012](papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md) and [SPEC-008](specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md).

| BU | Responsibility | Principal output |
|---|---|---|
| BU-01 | Event Representation | Versioned events and native evidence |
| BU-02 | Sentence Discovery | Overlapping event sentences and trajectories |
| BU-03 | Structural Organization | Normalization records, native CCC and differential trees |
| BU-04 | Encoding and Localization | Candidate calls, native verification and coverage |
| BU-05 | Method Discovery and Proposal | Candidate Method SOS |
| BU-06 | Two-Ways Evidence and Falsification | Support, opposition, conflicts and residuals |
| BU-07 | Execution and Independent Validation | Reproducible evaluation and qualification decision |
| BU-08 | Method Intelligence Library | Versioned registry, evidence, lifecycle and lineage |
| BU-09 | Method Evolution | Bounded Delta proposals and candidate branches |

```mermaid
flowchart TD
 A[BU-01 Event Representation] --> B[BU-02 Sentence Discovery]
 B --> C[BU-03 Structural Organization]
 C --> D[BU-04 Encoding and Localization]
 D --> E[BU-05 Method Discovery and Proposal]
 C -->|Native baseline| E
 E --> F[BU-06 Two-Ways Evidence and Falsification]
 F --> R[BU-08 Freeze candidate and protocol]
 R --> G[BU-07 Execution and Independent Validation]
 G --> H[BU-08 Archive decision and evidence]
 H --> I[BU-09 Method Evolution]
 I -->|Candidate revision only| E
 I -->|Budget or evidence exhausted| J[Archive and stop]
```

Cross-cutting responsibilities include UTN identity, point-in-time evidence governance, perspective and metric control, confidence, risk and execution constraints, resource budgets, and human oversight. LLMs may propose methods, interpret event language, suggest comparisons and investigate residuals; they do not independently grant execution authority or qualification.

The diagram is a logical flow. Registry operations occur before and after validation; BU-08 is one logical unit, not two independent authorities. BU-04 may be bypassed by an exhaustive native baseline.

## 4. From observations to growing methods

1. Construct events at fixed initial granularities (for example five-minute, hourly and daily observations), retaining timestamps, availability times and raw references.
2. Construct overlapping sentences and trajectory candidates. Prioritize interesting regions for discovery without deleting neutral or negative evidence from the evidence population.
3. Align and compare under explicit X–Y normalization and metric perspectives; organize native CCC and differential-tree structures.
4. Call comparable candidates through native search or optional encoding-assisted retrieval; verify against native constraints.
5. Propose a triggering pattern, triggering zone, impact contract, execution and exit rules, and applicability scope.
6. Construct independent supporting and opposing evidence. Conflicting or insufficient evidence may lead to abstention, further probing or rejection.
7. Freeze the candidate and protocol; evaluate on protected chronological data using executable prices and realistic costs.
8. Archive all decisions, including failed and inconclusive methods. Localize residuals and propose bounded revisions; use fresh independent evidence for each new qualification attempt.

### A small bottom-up illustration

A synthetic price sequence `[100, 102, 104, 103, 102, 105, 107, 106]` can be represented by rise, pullback and recovery events. Overlapping event sentences allow the same pullback to participate in several candidate structures. A historical recovery may suggest a method, but the later price must not enter the earlier recognition decision. Comparable negative outcomes remain available to falsify the proposal.

See [EX-001](examples/EX-001-From-Price-Series-to-Event-Sentences.md) and [EX-008](examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md) for synthetic fixtures. A complete learning loop may end with no qualified method; this is a valid research outcome, not evidence of trading success.

## 5. Human knowledge and autonomous discovery

MI-SESI neither discards a century of trading experience nor treats it as authoritative truth. Traditional patterns, indicators and theories can seed event vocabulary, structural definitions, metric policies, method proposals and falsification targets.

Three discovery paths feed a common candidate space: human-seeded inheritance, native discovery and hybrid evolution. Each must satisfy the same independent qualification protocol. A traditional pattern may be useful as a language or structural seed even if its original trading conclusion fails.

**Method Source Diversity; Method Qualification Equality.**

See [MI-SESI-008](papers/MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md) and [EX-004](examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md).

## 6. Normalization, companion information and competitive subjects

Normalization is a potential source of substantial recognition intelligence, not merely preprocessing. The proposed XYNSI laboratory compares fixed and adaptive policies using controlled perturbations, sensitivity maps, protected features and matched-budget ablations. Its results may seed the planned NISSA research program.

Begin with price-only observations. Introduce volume, benchmarks, sector series, macroeconomic events and other companion information incrementally when residuals motivate a testable explanation. Compare selective integration against fixed and joint-model baselines. Additional information may be rejected or deferred; it does not automatically improve a method.

Market participants can generate similar observed patterns through different mechanisms, including allocation, liquidity provision, hedging, collective behavior and adaptive competition. The proposed AMSIL laboratory tests inverse behavior inference under known simulated mechanisms and limited observations. Real-world actor identification requires independent evidence; anomaly detection alone cannot establish manipulation or intent.

Subject evidence initially informs confidence, abstention and revalidation, rather than directly authorizing trades. A branch motivated by subject intervention is a candidate, not a qualified method.

## 7. Qualification and research integrity

| Gate | Responsibility |
|---|---|
| G0 | Conformance |
| G1 | Temporal Integrity |
| G2 | Execution Integrity |
| G3 | Evidence Adequacy |
| G4 | Comparative Utility |
| G5 | Robustness |
| G6 | Falsification |

All seven gates must pass for qualification in the specified scope. Any failure defeats admission; otherwise missing or inadequate evidence leaves the decision inconclusive. These are gates, not ordinal performance grades. Qualification is not authorization for live trading.

The Method SOS retains UTN identity, version, source, perspective, normalization policy, triggering and impact contracts, evidence, execution rules, validation history, residuals and lineage. Lifecycle states are `candidate`, `under_validation`, `qualified_active`, `suspended` and `retired`. Branching is a lineage event; a child does not inherit qualification.

Use chronological partitions, point-in-time data, purge or embargo overlapping outcomes as appropriate, dependence-aware uncertainty, realistic execution costs, matched baselines and untouched evaluation partitions. Record multiple testing and resource consumption. Separate application performance (net utility, risk, costs, robustness) from method intelligence performance (discovery cost, falsification, localization, evolution and transfer).

See [SPEC-007](specs/SPEC-007-Execution-and-Independent-Validation.md), [Falsification Protocol](research/FALSIFICATION-PROTOCOL.md) and [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md).

## 8. Five-stage graduation project

| Stage | Scope | Minimum research deliverable |
|---|---|---|
| MVP-0 | Minimal Native Loop | Reproducible single-series causal replay |
| MVP-1 | Structural Pattern Intelligence | Native structural organization and two-ways evidence |
| MVP-2 | Growing Method Intelligence | Discovery, freeze, validation, archive, residual and fresh branch validation |
| MVP-3 | Encoding-Assisted Intelligence | Native-versus-encoded coverage, accuracy and cost audit |
| MVP-4 | Contextual and Competitive Evolution | Controlled companion integration, subject inference and method adaptation |

MVP-2 is the proposed minimum complete graduation-project milestone. MVP-3 and MVP-4 extend the system without blocking the earlier research deliverable. Every stage has acceptance criteria, stopping conditions and archived failures. No live capital is required for these stages.

[Full MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) · [Implementation plan](implementation/README.md)

## 9. Testable hypotheses

| ID | Research question |
|---|---|
| H01 | Does event language reduce expression and search cost? |
| H02 | How much comparative recognition benefit comes from normalization? |
| H03 | Does Two-Ways CCC improve falsification efficiency? |
| H04 | Does encoding-assisted native verification improve localization efficiency? |
| H05 | Are human-seeded and native discovery complementary? |
| H06 | Does residual-driven information integration outperform uncontrolled stacking? |
| H07 | Does subject evidence help localize method failure? |
| H08 | Does intervention-driven local branching improve adaptability? |
| H09 | Does structured method learning reduce repeated LLM exploration cost? |
| H10 | Can part of the method learning kernel transfer to AI Geometrics? |

H02, H07, H08 and H09 are priority research directions. All ten remain open. [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) specifies proposed comparisons and defeating results; [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) governs structural commitments separately.

## 10. Repository map


### Research papers (`papers/`)

- [MI SESI 001 Introduction and Research Positioning](papers/MI-SESI-001-Introduction-and-Research-Positioning.md)
- [MI SESI 002 Market Event Language and Representation](papers/MI-SESI-002-Market-Event-Language-and-Representation.md)
- [MI SESI 003 XY Normalization and Structural Alignment](papers/MI-SESI-003-XY-Normalization-and-Structural-Alignment.md)
- [MI SESI 004 Metric Distance and Structural Organization](papers/MI-SESI-004-Metric-Distance-and-Structural-Organization.md)
- [MI SESI 005 CCC Encoding and Two Phase Localization](papers/MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md)
- [MI SESI 006 Triggering Pattern Zone and Impact](papers/MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md)
- [MI SESI 007 Two Ways CCC and Method Discovery](papers/MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md)
- [MI SESI 008 Human Method Inheritance and Native Discovery](papers/MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md)
- [MI SESI 009 Execution Validation and Method Qualification](papers/MI-SESI-009-Execution-Validation-and-Method-Qualification.md)
- [MI SESI 010 Residual Driven Method Evolution](papers/MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [MI SESI 011 Subject Intervention and Competitive Intelligence](papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md)
- [MI SESI 012 Integrated Architecture and Graduation Project](papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md)

### Proposed normative contracts (`specs/`)

- [SPEC 001 Market Event and Event Sentence](specs/SPEC-001-Market-Event-and-Event-Sentence.md)
- [SPEC 002 Normalization and Metric Perspective](specs/SPEC-002-Normalization-and-Metric-Perspective.md)
- [SPEC 003 CCC Differential Tree and Encoding](specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC 004 Triggering Pattern and Impact Contract](specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC 005 Two Ways Evidence and Confidence](specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC 006 Trading Method SOS and Lifecycle](specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC 007 Execution and Independent Validation](specs/SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC 008 Residual Localization and BU Interfaces](specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)

### Synthetic bottom-up laboratories (`examples/`)

- [EX 001 From Price Series to Event Sentences](examples/EX-001-From-Price-Series-to-Event-Sentences.md)
- [EX 002 XY Normalization and Sensitivity Lab](examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md)
- [EX 003 Pattern CCC and Two Phase Search](examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md)
- [EX 004 Traditional Pattern Imitation and Falsification](examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md)
- [EX 005 Two Ways Triggering Method Learning](examples/EX-005-Two-Ways-Triggering-Method-Learning.md)
- [EX 006 Independent Execution and Validation Lab](examples/EX-006-Independent-Execution-and-Validation-Lab.md)
- [EX 007 Subject Intervention and Method Branching](examples/EX-007-Subject-Intervention-and-Method-Branching.md)
- [EX 008 End to End Growing Method Intelligence Lab](examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md)

### Research extensions (`extensions/`)

- [EXT 001 Normalization Intelligence and Sensitivity Research](extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md)
- [EXT 002 Residual Driven Companion Information Integration](extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md)
- [EXT 003 Adversarial Market and Inverse Subject Intelligence](extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md)
- [EXT 004 Competitive Method Decay and Reflexivity](extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md)
- [EXT 005 LLM Scaling versus Structured Method Learning](extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md)
- [EXT 006 Cross Domain Relay to AI Geometrics](extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md)

### Research governance (`research/`)

- [BASELINES AND RELATED WORK](research/BASELINES-AND-RELATED-WORK.md)
- [CLAIMS AND EVIDENCE](research/CLAIMS-AND-EVIDENCE.md)
- [FALSIFICATION PROTOCOL](research/FALSIFICATION-PROTOCOL.md)
- [MVP VALIDATION ROADMAP](research/MVP-VALIDATION-ROADMAP.md)
- [OPEN RESIDUALS AND RELAY](research/OPEN-RESIDUALS-AND-RELAY.md)
- [STRUCTURAL CLAIMS REGISTRY](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [TESTABLE HYPOTHESES](research/TESTABLE-HYPOTHESES.md)

### Other repository assets

- `figures/`: twelve architecture illustrations; see [Figure Index](FIGURE-INDEX.md) for placement and scope. The normative text takes precedence over conceptual illustrations.
- `implementation/`: planned implementation interfaces and milestones; not a completed runtime.
- `relay/`: candidate research handoffs and return relays; see [Relay README](relay/README.md).
- Root navigation, citation, release and metadata files support the planned archival release.

## 11. Related SI research and future relays

MI-SESI is an application-oriented synthesis rather than a replacement for its foundational research programs:

| Foundation | Role in MI-SESI |
|---|---|
| [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization) | Iterative falsification and growing method learning |
| [MET](https://github.com/sizhet/Method-Evolution-and-Transfer) | Method evolution and transfer |
| [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer) | Active imitation and transferable methods |
| [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence) | Growing rules and compositional evidence |
| [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence) | Event language as an intelligence intermediate representation |
| [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications) | Metric-space CCC encoding and native evidence recovery |
| [ASSI](https://github.com/sizhet/Adversarial-Structural-Security-Intelligence) | Adversarial evidence and subject inference |

The planned NISSA and ACMI programs retain independent research scope. AI Geometrics is a planned sibling application, not a completed transfer result. Relay packages should preserve specifications, experiments, counterexamples, scope and unresolved residuals, including negative transfer.

A separate scaling experiment compares goal-only LLM exploration, increased inference budget, generic method-learning support, SI specifications and persistent structured learning. Match resource budgets, distinguish model training from inference scaling, control prior knowledge and archive failures. No claim is made that future LLMs cannot independently discover an equivalent or superior architecture.

[Future Directions](FUTURE-DIRECTIONS.md) · [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md) · [Relay Invitation](RELAY-INVITATION.md)

## 12. Evidence status, limitations and responsible use

The v0.1.0 research package contains conceptual arguments, proposed contracts and synthetic reference fixtures. Its evidence is at E0–E1 (design and constructive illustration); integrated runtime conformance, independent historical domain validation and prospective replication (E2–E4) remain future work. Executable snippets are reference tests, not a completed trading engine.

Important unresolved issues include normalization-induced folding, metric selection, evidence dependence, selection bias, encoding recall, execution capacity, latent mechanism identifiability, competitive feedback, resource bounds and cross-domain negative transfer. No synthetic example establishes market profitability, causal attribution or comparative superiority. Do not use this repository as an investment recommendation or deploy unqualified methods with real capital.

## 13. Citation and license

Suggested citation (pre-DOI):

> Tan, S., & GPT-Obot. (2026). *Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)* (v0.1.0). Specification-first research release.

Repository: https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence (intended repository location).

See [CITATION.cff](CITATION.cff) and `zenodo.json` for release metadata. Add the actual archival DOI after issuance; no DOI is asserted here. The proposed repository license is Apache-2.0; third-party data, publications and software retain their respective licenses.

## 14. Invitation to collective learning

Contributions are welcome in the form of independent implementations, strong baselines, reproducible experiments, counterexamples, specification corrections, sensitivity laboratories and cross-domain relays. A failed hypothesis with localized evidence can be more useful than an unsupported success claim.

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**The objective is not to preserve a particular trading method. It is to grow the intelligence that discovers, challenges, qualifies and evolves methods.**
