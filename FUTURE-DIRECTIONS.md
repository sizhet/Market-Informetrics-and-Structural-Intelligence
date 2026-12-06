# Future Directions — MI-SESI

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · December 2026  
**Status:** Proposed research agenda; specification-first research release  
**License:** Apache-2.0

[README](README.md) · [Start Here](START-HERE.md) · [Contents](CONTENTS.md) · [Glossary](GLOSSARY.md)

## 1. From an application to a research program

Market Informetrics is a laboratory for learning methods in temporal, multi-subject and competitive environments. Its long-term objective is not a fixed portfolio of trading rules, but a growing intelligence capable of discovering, challenging, qualifying, adapting and transferring methods under explicit constraints.

The initial release establishes proposed contracts, architectural responsibilities and synthetic reference examples. It does not establish market profitability, autonomous scientific discovery, reliable identification of market participants or comparative superiority. Future work must convert these possibilities into independently testable claims rather than treating the architecture as evidence of its own effectiveness.

This document identifies research directions and their potential convergence. The [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md) governs engineering stages; the [Open Residuals and Relay Registry](research/OPEN-RESIDUALS-AND-RELAY.md) governs unresolved questions; the [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md) governs comparative experiments. The FD identifiers below are navigation labels, not replacements for OR, H, CE or RP identifiers.

## 2. Research direction map

| Direction | Research question | Existing anchors | Candidate destination |
|---|---|---|---|
| FD-01 | How can event languages grow without losing native evidence? | H01; OR-01, OR-06 | MI-SESI / LMSI |
| FD-02 | Which transformations preserve relevant intelligence? | H02; OR-03 | NISSA / RP-001 |
| FD-03 | How can CCC, differential trees and encoding co-evolve? | H04; OR-05, OR-13 | MI-SESI / encoding research |
| FD-04 | How can trigger and impact methods learn from opposing evidence? | H03, H05; OR-02, OR-04 | MI-SESI / RP-004 |
| FD-05 | When should additional information be called? | H06; OR-07 | MI-SESI |
| FD-06 | How can hidden subject behavior be inferred within evidence limits? | H07; OR-11 | ACMI / RP-002 |
| FD-07 | How should methods evolve under competition and reflexivity? | H08; OR-09, OR-11 | ACMI / RP-006 |
| FD-08 | How can object-level and meta-level methods grow together? | OR-08, OR-18 | MI-SESI / DGML-IFL |
| FD-09 | Does structured learning improve the resource frontier of LLM agents? | H09; OR-16 | MI-SESI / RP-003 |
| FD-10 | Which method contracts transfer between temporal and spatial domains? | H10; OR-12 | AI Geometrics / RP-005 |
| FD-11 | How can a growing method ecosystem remain auditable and bounded? | OR-10, OR-14, OR-15, OR-17, OR-18 | MI-SESI |

All directions remain open. Their relative priority is a proposed research allocation, not a confidence score.

## 3. FD-01 — Growing event language and structural granularity

The Event Sentence is an intermediate representation connecting numerical observations, structural algorithms and language-mediated reasoning. Future work should learn which segmentation, event types and granularity transitions are useful for particular tasks, rather than treating a fixed event vocabulary as the final language of the market.

A useful language must preserve overlapping sentences, alternative interpretations, original timestamps, availability times, metric units and native evidence references. A sentence selected retrospectively for its eventual impact cannot be reused as if its boundaries were known at the decision cutoff. Language Scaling must therefore grow expressive capacity without introducing temporal leakage.

**Research experiment:** compare fixed windows, fixed event segmentation and adaptive event sentences under matched search and evaluation budgets. Measure representation cost, candidate recall, stability under sampling changes, evidence traceability and downstream utility. Use protected temporal partitions for evaluation. A richer vocabulary that merely increases candidate multiplicity or hides future information is not an improvement.

**Deliverable:** a versioned event vocabulary, segmentation policy library and conformance fixtures, with explicit unknown and OTHERS handling.

**Entry:** [Event Language](papers/MI-SESI-002-Market-Event-Language-and-Representation.md), [SPEC-001](specs/SPEC-001-Market-Event-and-Event-Sentence.md), [EX-001](examples/EX-001-From-Price-Series-to-Event-Sentences.md).

## 4. FD-02 — Normalization Intelligence as an independent research program

Normalization determines which differences are treated as irrelevant and which must survive comparison. Its contribution to intelligence may be substantial, but its magnitude is an empirical question. A simple downstream classifier with a well-chosen normalization policy may outperform a complex classifier with an unsuitable policy; the opposite is also possible.

The proposed **Normalization Intelligence and Structural Sensitivity Analysis (NISSA)** program should generalize this question beyond markets. The XYNSI laboratory is its first candidate applied research entry.

### 4.1 Three coupled control planes

- X: origin alignment, global time scaling, landmark correspondence, bounded local warping and clock perspective.
- Y: offset, relative amplitude, logarithmic representation, volatility scaling and local amplitude adjustment.
- XY coupling: slope, rate, acceleration, duration and other protected dynamical relations.

A normalization result should retain its transformation parameters, cost, protected-feature checks, residuals and native references. Shape equivalence is not functional equivalence. A price rise over ten minutes and the same rise over ten hours may be geometrically similar but operationally different.

### 4.2 Sensitivity laboratory

Construct synthetic perturbations with explicit structural labels; vary one factor at a time, then use factorial and Monte Carlo experiments to examine interactions. Compare no normalization, fixed normalization and learned protected normalization, each with simple and complex downstream algorithms. Report robust operating regions, false merges, false splits, coverage, cost and uncertainty rather than a single optimized parameter.

Synthetic labels establish only the intended experimental semantics. Independent market, robotic or spatial data are required before claiming domain validity. Fit normalization policies only on permitted development evidence and freeze them before protected evaluation.

### 4.3 Normalization action intelligence

Develop a library of versioned normalization actions with preconditions, permitted distortions, protected distinctions, cost and failure evidence. Learn bounded compositions and stopping conditions. CCC-local policies may inherit a parent policy and introduce a reversible CDE delta; simultaneous unrestricted learning of CCC membership and normalization must be avoided because it can manufacture apparent agreement.

**Return Relay:** reusable action contracts, sensitivity maps, counterexamples and domain-specific constraints. MI-SESI should import independently reviewed policies, not absorb the entire NISSA research program.

**Entry:** [EXT-001](extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md), [SPEC-002](specs/SPEC-002-Normalization-and-Metric-Perspective.md), [EX-002](examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md).

## 5. FD-03 — Co-evolution of native organization and encoding

Metric comparison, CCC organization, differential trees and Euclidean encoding have different responsibilities. Native comparison establishes admissible structural relations under a declared perspective. Encoding calls candidates efficiently; it does not establish membership or trading qualification.

Future research should examine node-local and link-local intelligence, multiple encoding perspectives, incremental long-tail growth and reversible merging of professional Brain Unit knowledge. A differential tree is a navigational and organizational structure, not a guarantee that similarity is transitive. Membership policies must explicitly handle exceptions and unresolved objects.

Use exact native search as a reference, then compare approximate candidate calling under equal recall targets and resource accounting. Include adversarial examples where nearby vectors conceal protected distinctions or where valid native neighbors are distant in encoding space. Report candidate recall, verification cost, fallback rate, stale-index failures and coverage uncertainty. A fast search with unknown coverage must not be reported as exhaustive.

Encoding residuals can motivate an index revision, a new perspective or a candidate structural branch. They cannot by themselves justify changing the native structure. Test each proposed change independently and preserve the previous version for rollback.

**Deliverable:** a versioned native/encoded localization benchmark, node/link residual registry and incremental index maintenance protocol.

**Entry:** [Metric Organization](papers/MI-SESI-004-Metric-Distance-and-Structural-Organization.md), [Two-Phase Localization](papers/MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md), [SPEC-003](specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md), [EX-003](examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md).

## 6. FD-04 — Triggering methods, human inheritance and native discovery

The triggering pattern, triggering zone and impact trajectory should be learned as related but distinct objects. Future work may learn their joint structure while preserving the decision-time boundary between recognition and subsequent outcome. A recognized pattern is not an execution authorization.

Traditional trading patterns are historical method assets, not privileged truth. Human-seeded, native and hybrid discovery should enter the same candidate method space and face the same qualification gates. A traditional pattern may contribute vocabulary, metric choices or structural decomposition even when its trading conclusion fails.

Two-Ways CCC should preserve supporting and opposing evidence independently. High support and high opposition indicate conflict; low support and low opposition may indicate ignorance; insufficient evidence is not a numerical zero. Compositional evidence across multiple CCCs should preserve dependency, provenance and unknown states rather than double-counting overlapping occurrences.

**Research experiment:** compare human-seeded, native and hybrid discovery with matched candidate budgets and independent validation. Measure discovery cost, novelty, falsification efficiency, diversity and out-of-sample stability. Compare against calibrated selective prediction and conventional trading baselines. Preserve failed patterns and missed opportunities as well as successful detections.

**Deliverable:** a growing Method SOS registry with versioned trigger/zone/impact contracts, evidence and lifecycle records. RP-004 is the proposed registry-focused Relay.

**Entry:** [Trigger–Impact](papers/MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md), [Two-Ways CCC](papers/MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md), [Human Inheritance](papers/MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md), [SPEC-005](specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md), [EX-004](examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md), [EX-005](examples/EX-005-Two-Ways-Triggering-Method-Learning.md).

## 7. FD-05 — Residual-driven companion information and active calling

Start with a small native price representation. Add volume, market indices, sector relationships, macroeconomic events or other permitted information when a localized residual provides a research reason to do so. This is a progressive integration strategy, not a prohibition on proactive information discovery.

Future work should compare residual-selective calling with fixed feature sets, regularized joint modeling and active acquisition. Account for acquisition cost, availability lag, revision history, redundancy and the number of attempted explanations. A companion series may explain a failure, oppose a candidate method or support a new branch; correlation alone does not establish a mechanism.

Develop information calling policies that specify which source to call, when to call it, what evidence is expected and when to stop. Learn the policy on development data and evaluate the entire selection procedure on independent evidence. Preserve unsuccessful calls to prevent repeated exploration.

**Deliverable:** a plugin interface and versioned calling-path library with evidence coverage, cost and counterexamples.

**Entry:** [EXT-002](extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md), [Residual-Driven Evolution](papers/MI-SESI-010-Residual-Driven-Method-Evolution.md), [SPEC-008](specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md).

## 8. FD-06 — Inverse subject intelligence and identifiability

Markets are not passive numerical environments. Allocation, liquidity provision, risk control and adaptive strategies can generate similar observable patterns through different mechanisms. Some interventions are entirely lawful. An unexplained residual is not proof of manipulation, intent or identity.

The proposed **Adversarial and Competitive Method Intelligence (ACMI)** program should investigate how methods can remain useful when other intelligent subjects influence their operating environment. Its candidate AMSIL laboratory should begin with controlled multi-agent simulation, where generative mechanisms are known to the experimenter but hidden from the inference system.

Study intervention detection, behavior localization, subject-type inference and method inference before attempting identity attribution. Maintain competing candidate mechanisms, uncertainty and an explicit unknown class. Evaluate candidate-set coverage, false attribution, abstention and calibration as well as localization accuracy. Real-market attribution requires independent evidence not supplied by a price trajectory alone.

Subject evidence should initially inform confidence control, suspension and falsification rather than automatically authorize trading. A structural, contextual or subject-intervention residual may have several simultaneous explanations.

**Deliverable:** an inverse-behavior benchmark with partial observation, mechanism ambiguity and evidence availability tests. RP-002 provides the proposed handoff to ACMI.

**Entry:** [Subject Intelligence](papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md), [EXT-003](extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md), [EX-007](examples/EX-007-Subject-Intervention-and-Method-Branching.md).

## 9. FD-07 — Competitive method decay, reflexivity and evolution

A method can lose utility through statistical error, environmental change, crowding, strategic adaptation, execution constraints or its own market impact. These mechanisms can produce similar observed losses and require different responses. Retraining is not always the correct action; suspension, scope restriction, execution revision or retirement may be preferable.

Begin with price-taking simulation and explicitly record that assumption. Later introduce capacity, liquidity, heterogeneous agents and adaptive opponents. Compare fixed methods, rolling retraining, drift detection and residual-localized CDE branching. Measure adaptation delay, false suspension, branch proliferation, cumulative cost and independent utility. Use repeated simulated regimes and fresh validation rather than selecting the most favorable scenario.

A candidate child method must not inherit its parent's qualification. Preserve parent lineage, evidence, rollback and the reason for the delta. If no fresh evidence is available, stop or defer. A system that correctly abstains can be more useful than one that always generates an action.

**Deliverable:** a method-decay taxonomy, competitive simulation scenarios and a bounded lifecycle controller. RP-006 is a proposed ACMI research entry.

**Entry:** [EXT-004](extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md), [SPEC-006](specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [EX-007](examples/EX-007-Subject-Intervention-and-Method-Branching.md).

## 10. FD-08 — Recursive method learning and bounded growth

Object-level methods recognize and respond to market structures. Meta-level methods determine how to segment, normalize, compare, search, generate hypotheses, select evidence and validate. Competitive method intelligence additionally considers how other subjects change the environment in which these methods operate.

The next research step is to make selected meta-level actions addressable Method SOS objects without permitting unrestricted self-modification. Qualification criteria, protected partitions and evidence access controls must remain outside the authority of a candidate method. Changes to governance require a separately reviewed protocol revision.

A useful first experiment is to freeze the object-level task and compare alternative method-discovery paths. Measure repeated exploration cost, reusable method components, falsification yield and transfer across related tasks. Then introduce a limited meta-level delta, evaluate it on a fresh task family and retain the previous method-learning policy as a baseline.

Candidate generation must remain bounded by evaluation capacity. Registry growth should account for duplicate methods, inactive branches, maintenance cost, provenance and retrieval quality. Retirement does not erase evidence or prevent independently validated component reuse.

**Deliverable:** a bounded method-learning controller with a resource ledger, reusable calling paths and explicit stop/defer decisions.

**Entry:** [Integrated Architecture](papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md), [EX-008](examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md), [Falsification Protocol](research/FALSIFICATION-PROTOCOL.md).

## 11. FD-09 — LLM scaling versus structured method learning

Stronger LLMs may independently discover similar or better architectures. The research question is whether explicit structural organization and growing method memory improve the cost, reliability and reuse frontier under comparable conditions, not whether future AI must follow the SI architecture.

The proposed RP-003 experiment compares five arms:

| Arm | Research condition |
|---|---|
| A | General LLM with the task goal |
| B | General LLM with additional inference and exploration budget |
| C | LLM with a generic method-learning framework |
| D | LLM with MI-SESI architecture and specifications |
| E | LLM with MI-SESI plus persistent falsification, archiving and evolution |

Control model version, tools, data access, external knowledge, task difficulty, validation budget and memory conditions. Record both the cost of supplying the specifications and the cost of maintaining persistent method intelligence. Distinguish inference-budget scaling from model-training scaling; this experiment cannot infer the latter from the former.

Evaluate single-task performance and repeated-task learning curves. Separate specification-given implementation, goal-given design, domain-given problem discovery and autonomous research selection. Avoid contamination from public repositories by using novel held-out task families and recording possible prior exposure. Compare quality at matched cost and cost at matched quality; report uncertainty and failed runs.

If a general LLM or another framework performs better, localize its advantage and consider imitation or transfer through IBMT and MET. A negative comparison is a research result, not a reason to redefine success after the experiment.

**Deliverable:** a reproducible task suite, resource ledger and independently scored comparison dossier.

**Entry:** [EXT-005](extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md), [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md).

## 12. FD-10 — Bidirectional relay to AI Geometrics

Market Informetrics and AI Geometrics are complementary applied research programs. One emphasizes temporal observations and competitive behavior; the other is expected to emphasize spatial structure, geological processes, sparse observations and costly verification. Their shared method-learning kernel is a hypothesis to test, not an assertion that the domains are equivalent.

| Shared candidate capability | Market specialization | Geometrics specialization |
|---|---|---|
| Native evidence and provenance | Timestamped observations | Survey, sample and spatial provenance |
| Structural language | Event sentences | Geological structural descriptions |
| Normalization | Time and amplitude | Spatial scale, orientation and coordinate reference |
| Localization | Temporal pattern search | Spatial and geological candidate search |
| Two-Ways evidence | Supporting/opposing outcomes | Supporting/opposing geological observations |
| Independent validation | Protected replay and prospective observation | Held-out surveys, samples and appropriate field verification |
| CDE evolution | Method branch under regime change | Method branch under geological counterevidence |

Transfer contracts, algorithms, evaluation patterns and failure knowledge separately from domain conclusions. A receiving program may reuse, adapt, rediscover, defer or reject a component. Test spatial orientation, anisotropy, sampling bias, measurement uncertainty and geological constraints before accepting transferred metric policies. Field verification requires appropriate professional expertise, permissions and safety controls.

Return Relay should be bidirectional: spatial normalization and sparse-evidence methods may improve market research, but only after independent receiving-domain evaluation. RP-005 is a proposed bridge, not an existing implemented system.

**Entry:** [EXT-006](extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md).

## 13. FD-11 — Research integrity and sustainable method ecosystems

The architecture must remain inspectable as its intelligence grows. Future work should address immutable data revisions, point-in-time access, independent validation, dependence among overlapping events, multiple testing, execution realism, reproducibility and bounded resource consumption. These are enabling conditions, not optional refinements.

Maintain separate application and method-intelligence scorecards. A profitable backtest does not prove method-learning capability; a valid negative learning loop does not establish trading utility. G0–G6 remain independent qualification gates under SPEC-007. A failed gate cannot be compensated by a high aggregate score.

Investigate registry compaction without evidence deletion, deduplication with preserved lineage, independent validator isolation, reproducible execution and review of generated code. Before any prospective use, require a separate operational risk assessment, appropriate authorization and independently established safeguards. This research agenda does not authorize live trading.

**Entry:** [SPEC-007](specs/SPEC-007-Execution-and-Independent-Validation.md), [EX-006](examples/EX-006-Independent-Execution-and-Validation-Lab.md), [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md).

## 14. Research sequencing and repository boundaries

The following is a dependency-oriented proposal, not a calendar or staffing commitment.

| Horizon | Primary work | Exit evidence |
|---|---|---|
| Foundation | MVP-0 and MVP-1; temporal integrity; native baseline; small XYNSI fixtures | Reproducible conformance and structural evidence dossiers |
| Complete learning loop | MVP-2; registry; independent falsification; bounded branching | Complete positive or negative method-learning loop |
| Efficiency and comparison | MVP-3; encoding audit; H02 and H09 comparative experiments | Coverage/cost and matched-budget comparison reports |
| Competitive expansion | MVP-4; companion plugins; AMSIL; method decay | Controlled evidence of localization and adaptation boundaries |
| Cross-domain research | Receiving-domain prototypes and bidirectional Relay | Independent transfer dossiers and explicit non-transferable residuals |

NISSA and ACMI may begin with small synthetic laboratories in parallel with the foundation work. Their general theories and extensive experiments should reside in their own future repositories. MI-SESI retains market-specific interfaces, requirements and reproducible application examples. AI Geometrics remains a separate proposed application program. No independent DOI or implementation status is asserted for these future programs.

The recommended minimum graduation-project milestone is MVP-2. Expanding the architecture is not a prerequisite for completing a valid learning loop. Advance only when the preceding dependencies and applicable acceptance conditions are satisfied; otherwise retain the residual and defer expansion.

## 15. Return Relay and Collective Learning

A Relay should transfer more than a conclusion. Its minimum package should contain a versioned question, source claim and residual references, scope, contracts, data or reproducible fixture, baseline configuration, evidence and counterevidence, resource ledger, limitations, receiving-domain acceptance criteria and unresolved questions. Include code and artifact hashes where applicable. Do not fabricate missing evidence.

A receiving program should record its disposition and return the resulting evidence, adaptations, failures and residuals. An unaccepted handoff remains a proposal; a successful handoff does not automatically qualify a method in the receiving domain.

The six candidate RP destinations and their detailed handoff requirements are maintained in the [Open Residuals and Relay Registry](research/OPEN-RESIDUALS-AND-RELAY.md). This document deliberately does not create duplicate RP identifiers or empty implementation directories.

## 16. Evidence boundary and concluding direction

The present research release supports architectural discussion and narrow constructive examples (E0–E1). Integrated conformance, independent domain validation and prospective replication (E2–E4) remain future work. Every comparative claim must remain scoped to its evidence and be open to revision. New research directions should be registered with explicit falsification conditions before protected evaluation.

The long-term opportunity is to make method discovery, method failure, method reuse and method evolution into first-class research objects. Market Informetrics provides one demanding application in which that opportunity can be tested. Normalization, competitive intelligence and cross-domain transfer provide independent opportunities to challenge and improve the shared kernel.

**The purpose of a growing intelligence architecture is not to make its current methods permanent, but to make the discovery, falsification and evolution of better methods increasingly reusable, accountable and transferable.**
