# Glossary — MI-SESI

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · December 2026  
**Status:** Specification-first research vocabulary; implementation and empirical validation pending  
**License:** Apache-2.0

[README](README.md) · [Start here](START-HERE.md) · [Contents](CONTENTS.md)

## 1. Reading conventions and authority

This glossary aligns the vocabulary of the Market Informetrics research program. Definitions are scoped to this repository, not proposed as universal replacements for financial, mathematical or AI terminology. The eight specifications govern normative contracts; the papers explain motivation; examples illustrate behavior under constructed conditions. If an illustration or this glossary conflicts with a specification, the specification controls. A terminology correction does not silently revise a contract.

A named capability is not evidence that the capability has been implemented. A proposed algorithm is not a validated method. A synthetic counterexample can establish a limitation of a particular construction without establishing its frequency in real markets.

## 2. Program and research vocabulary

| Term | Working definition |
|---|---|
| Market Informetrics | The representation, measurement, organization and investigation of market information for growing method intelligence. Not synonymous with price prediction or automated trading. |
| MI-SESI | Market Informetrics — Self-Learning and Evolving Structural Intelligence; the proposed applied research program in temporal, multi-subject and competitive environments. |
| SI — Structural Intelligence | Intelligence expressed through addressable structures, relations, operations, evidence and their controlled evolution. Here it complements statistical and neural methods rather than excluding them. |
| SIF — Structural Intelligence Framework | The broader SI architectural research context in which this applied project is situated. |
| Method Intelligence | The ability to represent, call, assess, apply and reuse methods with explicit applicability and evidence boundaries. |
| Method Learning | Discovery or revision of methods, including their recognition, execution and validation policies; not merely fitting parameters within a fixed model. Parameter learning may be a component. |
| Growing Method Intelligence (GMI) | A proposed cumulative capability to discover, challenge, qualify, archive, retrieve and evolve methods and their boundaries. Growth does not imply monotonic utility improvement. |
| DGML-IFL | Dynamic-Growing Method Learning and Iterative Falsification/Localization; the research skeleton connecting method discovery, counterevidence, localization and controlled evolution. |
| MET | Method Evolution and Transfer; the study of method reuse and adaptation across tasks and structures. |
| IBMT | Imitation-Based Method Transfer; the use of imitation and controlled relaxation of equivalence to propose transferable methods. |
| GRMI | Growing Rule and Method Intelligence; a related program on rule and method discovery with evidence and confidence governance. |
| LMSI | Language-Mediated Structural Intelligence; language as an interface for structural representation and method learning. |
| Language Scaling | Expansion and improvement of the expressive vocabulary and compositional language available to intelligent systems; distinct from increasing model parameter count. |
| MSCWEA | Metric Space CCC Words Encoding and Applications; research on Euclidean encoding of native metric relations with residual-aware verification. |
| CICWE | Related CCC/concept/word encoding research emphasizing the allocation of intelligence between nodes, links and representations. The acronym is retained without introducing a new expansion here. |
| Graduation Project | A bounded integrated engineering research demonstrator with independently assessable milestones, not a claim of production readiness. |

## 3. Market observations and event language

| Term | Working definition |
|---|---|
| Native Evidence | Source observations and their immutable revisions, units, provenance and availability records. Derived views retain references to this evidence. |
| Market Event | A typed, time-bounded representation of an observed or derived occurrence with metric values, evidence and availability. |
| Event Sentence | An ordered, possibly overlapping composition of events and relations; a computable and language-readable intermediate representation. |
| Event Language | The vocabulary, grammar, typing and composition rules used to express market events and event sentences. |
| Event Granularity | The temporal or structural resolution at which events are defined, such as five-minute, hourly or daily views. |
| Segmentation | The policy that selects event or sentence boundaries. It is a potential method-learning object, not a uniquely correct partition. |
| Overlapping Sentence | A sentence sharing source events or observation intervals with another sentence. Overlap must be recorded for dependence and leakage control. |
| Trajectory | An ordered sequence of states or metric observations in a specified coordinate and time perspective. |
| Trajectory Channel | A representation of a family of trajectories, their permitted variation, evidence and unresolved exceptions. It is not a guaranteed future price envelope. |
| Companion Information | Additional streams such as volume, benchmark prices, macroeconomic releases or other events used to investigate a named residual or propose a new method. |
| Historical Discovery | Retrospective investigation using explicitly identified development data. Its outputs do not establish point-in-time availability. |
| Point-in-Time Recognition | Recognition using only evidence and fitted artifacts admissible at the recorded decision cutoff. |
| Availability Time | Earliest time a particular source revision or derived artifact is actually available to the relevant decision process. Distinct from event occurrence time. |
| Decision Cutoff | Latest admissible information time for a decision. Future observations and later revisions are excluded. |
| Outcome Maturity | The point at which the specified outcome can be assessed under its observation and execution contract. |
| Temporal Evidence Boundary | The governance boundary preventing future information from entering recognition, fitting, normalization, indexing or execution decisions. |
| Dependency Group | A recorded grouping of observations whose shared sources, overlapping windows or other dependence prevent treating them as independent evidence. |

Authority: [SPEC-001](specs/SPEC-001-Market-Event-and-Event-Sentence.md), [EX-001](examples/EX-001-From-Price-Series-to-Event-Sentences.md).

## 4. Normalization, alignment and metric perspectives

| Term | Working definition |
|---|---|
| Normalization Intelligence | Selection, composition, validation and evolution of transformations that preserve relevant structural distinctions while removing permitted variation. |
| X-Axis Normalization | Alignment or transformation of time, duration, event position or another declared horizontal coordinate. |
| Y-Axis Normalization | Alignment or transformation of price, amplitude, return, volatility or another declared vertical metric. |
| XY Coupling | Joint effects of X and Y transformations on slope, rate, acceleration and other relational features. |
| Landmark Alignment | Correspondence based on identified structural landmarks rather than solely on sample indices. |
| Bounded Local Warping | Local coordinate alignment constrained by declared distortion limits and protected features. |
| Metric Perspective | Versioned choice of features, units, alignment, distance components, weights, tolerances and protected distinctions. |
| Metric Distance | A declared measure of discrepancy under a perspective. A composite dissimilarity is not assumed to satisfy all mathematical metric axioms. |
| Shape Distance | Discrepancy between aligned representations, distinct from transformation cost and information loss. |
| Transformation Cost | Declared penalty or resource cost of achieving an alignment; prevents treating arbitrarily expensive transformations as free equivalence. |
| Loss Penalty | A declared assessment of information discarded or distorted by a transformation. |
| Protected Feature | A distinction that must remain within an explicit admissibility constraint; a favorable aggregate score cannot override its violation. |
| Normalization Residual | Information lost, distorted or left unmatched by normalization, retained with native evidence references. |
| Structural Similarity | Similarity of selected relations or shapes under a stated perspective. |
| Functional Similarity | Similarity of behavior or utility under a stated task and environment; not entailed by structural similarity. |
| Structural Equivalence | A scoped equivalence assertion under explicit conditions; ordinary threshold similarity need not be transitive. |
| Folding | Mapping distinct native structures to indistinguishable or misleadingly close representations. |
| Sensitivity Analysis | Controlled investigation of how perturbations and policy parameters affect recognition, evidence and downstream outcomes. |
| Robust Operating Region | A region of policy parameters satisfying predefined performance and protection constraints across tested perturbations, not necessarily a single optimum. |
| Normalization Action Library | Versioned collection of callable transformations with preconditions, parameters, costs, protected features and evidence. |
| XYNSI | X–Y Normalization and Structural Intelligence Laboratory; proposed controlled perturbation and sensitivity research environment. |
| NISSA | Normalization Intelligence and Structural Sensitivity Analysis; proposed independent research program receiving and returning normalization relays. |

For affine transforms x' = a_x x + b_x and y' = a_y y + b_y, with nonzero a_x, the transformed slope is (a_y/a_x) times the original slope. Thus independently removing duration and amplitude can change a functionally relevant rate. Native duration and amplitude must remain available.

Authority: [SPEC-002](specs/SPEC-002-Normalization-and-Metric-Perspective.md), [EX-002](examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md), [EXT-001](extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md).

## 5. Structural organization and encoding

| Term | Working definition |
|---|---|
| CCC | An SI structural organization of objects around shared relations under a declared perspective, including permitted variation, protected distinctions, exceptions, counterexamples and evidence. Not simply a centroid or an average curve. |
| CCC Member | An object admitted to a specified CCC revision under its construction and comparison policy; membership does not establish trading qualification. |
| Differential Tree (DT) | A hierarchical organization of distinctions among objects or groups, supporting localization, inherited policies and local structural evolution. |
| Node Intelligence | Intelligence associated with an addressable node, such as its representation, comparison policy, evidence or callable operations. |
| Link Intelligence | Intelligence associated with relations between nodes, including correspondence, direction, distance, constraints and evidence. |
| Perspective | An explicit viewpoint defining which distinctions and relations matter for a task. Multiple perspectives may coexist. |
| OTHERS | An explicit unresolved or not-yet-organized region, not a claim that all remaining objects form a coherent class. |
| UTN | Universal Type and Name; the shared SI namespace for typed, callable and addressable objects or policies. Distinct from an immutable instance identifier. |
| Encoding | Mapping native objects or relations into a representation suitable for efficient candidate retrieval, such as Euclidean vectors. |
| Encoding Residual | Disagreement or loss between encoded relations and the native comparison perspective. |
| Candidate Calling | Retrieval of objects worth investigating; a call is not an acceptance decision. |
| Two-Phase Localization | Encoded candidate calling followed by native comparison and evidence verification. |
| Native Verification | Evaluation of a called candidate under the authoritative native perspective and protected constraints. |
| Coverage | The extent to which a search or evidence population has been examined; exhaustive, audited estimate or unknown as appropriate to the contract. |
| Recall | Fraction of eligible reference matches retrieved, measured against a declared reference population. Unknown reference coverage cannot establish perfect recall. |
| Index Snapshot | Versioned retrieval index with source, encoding policy and availability boundaries. |
| Fallback | A declared alternative search route, such as direct native search, used when encoding coverage or admissibility is insufficient. |

Authority: [SPEC-003](specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md), [EX-003](examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md).

## 6. Triggering and impact

| Term | Working definition |
|---|---|
| Triggering Pattern | The antecedent structural configuration that a method attempts to recognize using admissible evidence. |
| Triggering Zone | The bounded region of time, state or conditions in which a recognized pattern may trigger a specified action. |
| Impact Zone | The separately specified post-trigger observation region used to assess consequences. It is not input to earlier recognition. |
| Trigger–Zone–Impact Model | The three-part temporal contract separating pattern recognition, trigger eligibility and subsequent impact assessment. |
| Triggering Pattern CCC | Organization of antecedent patterns and their structural variations. |
| Triggering Zone CCC | Organization of trigger conditions, boundaries and variations. |
| Impact CCC | Organization of observed post-trigger outcomes or impact trajectories under a declared outcome perspective. |
| Recognition | Structural identification of a candidate pattern. It does not imply a trigger has fired. |
| Trigger Eligibility | Satisfaction of the declared trigger-zone and method conditions using admissible evidence. It does not authorize execution by itself. |
| Execution | A separately governed simulated or actual action under an execution contract; this release concerns research simulation. |
| Abstention | A deliberate decision not to act when evidence, eligibility, coverage or risk constraints do not support action. |
| Opportunity-Level Utility | Utility aggregated over declared eligible opportunities, including abstentions under a specified accounting policy. |
| Executed-Only Utility | Utility conditional on executed actions. It must not be silently substituted for opportunity-level utility. |

Authority: [SPEC-004](specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md), [EX-005](examples/EX-005-Two-Ways-Triggering-Method-Learning.md).

## 7. Two-Ways evidence and confidence

| Term | Working definition |
|---|---|
| Two-Ways CCC | Paired organization and assessment of supporting and opposing evidence for a scoped proposition or method. In this application it is not merely forward prediction followed by reverse explanation. |
| Positive Triggering CCC | Structural organization of antecedent occurrences supporting a specified triggering proposition under its outcome policy. |
| Negative Triggering CCC | Structural organization of antecedent occurrences opposing that proposition under the same declared scope and outcome policy. |
| Neutral Evidence | Admissible evidence classified as neither supporting nor opposing under the registered policy. |
| Unknown Evidence | Missing, insufficient, unresolved or inadmissible information; not equivalent to neutral evidence or numeric zero. |
| Support Score | Independently computed assessment of supporting evidence under a declared policy and coverage requirement. |
| Opposition Score | Independently computed assessment of opposing evidence; not automatically one minus support. |
| Conflict | Substantial evidence in both directions under a declared assessment policy. |
| Ignorance | Insufficient information to establish either direction reliably. Distinct from conflict. |
| Weak Evidence | Limited or uncertain evidence that may guide investigation but cannot independently establish a stronger conclusion. |
| Confidence | A scoped evidence assessment with provenance and uncertainty. It is not necessarily a calibrated probability or authorization. |
| Boolean-Compositional Evidence | Combination of multiple evidence propositions using declared logical rules, retaining unknown values and dependence information. |
| Counterexample | An admissible observation or construction that challenges a specified claim or method within its stated scope. |
| Falsification | Independent challenge against a frozen claim, method or contract using predefined criteria; failure is localized to the tested scope. |

A high support score and high opposition score may coexist. A low score and an unavailable score are distinct. Missing opposing evidence must never be converted into proof of safety or correctness.

Authority: [SPEC-005](specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md), [Falsification Protocol](research/FALSIFICATION-PROTOCOL.md).

## 8. Method discovery, registry and evolution

| Term | Working definition |
|---|---|
| Human-Seeded Discovery | Candidate discovery initiated from human knowledge, traditional patterns, theories or heuristics. Historical popularity is not qualification. |
| Native Discovery | Candidate discovery from native data and structural organization without requiring a predefined traditional pattern. |
| Hybrid Discovery | Controlled combination or adaptation of human-seeded and native candidates. |
| Method Source Diversity | Preservation of multiple proposal sources and their provenance. |
| Method Qualification Equality | Application of common scoped qualification requirements regardless of proposal source. |
| Method SOS | Versioned structured method object containing identity, applicability, recognition and execution contracts, evidence, validation, residuals and lineage. This glossary retains the SI term without redefining its broader acronym. |
| Method Intelligence Library | Registry and retrieval environment for method definitions, versions, evidence, qualification decisions and failed candidates. |
| Candidate Method | Proposed method revision that has not yet acquired active qualification. |
| Frozen Method | Immutable method revision bound to a specified validation protocol before protected evaluation. |
| CDE | Constrained Delta Evolution; controlled modification of an immutable parent structure with explicit preconditions, dependencies, lineage and rollback. |
| Delta Proposal | A candidate structural change with rationale, affected scope, expected effect and verification obligations. |
| Branch | A distinct candidate identity derived from a parent; a lineage event rather than a lifecycle state. |
| Merge | A candidate combination of structures retaining all relevant parent and evidence references. |
| Rollback | Restoration of a prior definition reference; does not reverse market actions or automatically restore qualification. |
| Calling Path | An ordered or conditionally composed sequence of callable operations or methods with declared responsibilities and stopping conditions. |
| Object-Level Method Learning | Learning methods that act on domain objects, such as triggering patterns. |
| Meta-Level Method Learning | Learning policies for discovery, normalization, comparison, evidence assessment or method evolution itself. |
| Competitive Method Learning | Learning how methods interact with adaptive subjects and how such interaction changes their applicability. |
| Negative Learning | Preservation and reuse of valid failures, counterexamples and boundaries without claiming the failed method succeeded. |

### 8.1 Method lifecycle states

| Contract state | Meaning |
|---|---|
| `candidate` | Registered proposal without active qualification. |
| `under_validation` | Frozen revision undergoing the applicable validation protocol. |
| `qualified_active` | Revision admitted within its authorized scope, subject to ongoing controls. |
| `suspended` | Activation withheld pending review, changed conditions or revalidation. |
| `retired` | Removed from active use; retained for audit, learning and possible component transfer. |

A child revision never automatically inherits parent qualification. A failed candidate can remain archived without becoming an active method. Branching, merging and rollback are lineage or governance events, not extra qualification grades.

Authority: [SPEC-006](specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [EX-004](examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md), [EX-008](examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md).

## 9. Execution and independent validation

| Term | Working definition |
|---|---|
| Backtest | Historical replay under explicit information, execution and cost assumptions; not proof of future performance. |
| Execution Integrity | Compliance with time ordering, executable prices, fill assumptions, position accounting and declared costs. |
| Independent Validation | Evaluation of a frozen method by a logically independent validation responsibility using protected evidence and predefined criteria. |
| Development Partition | Data available for discovery, tuning and investigation. |
| Protected Validation Partition | Data withheld from candidate fitting and selection until the registered evaluation. Once exposed for tuning it cannot serve as fresh independent evidence for that revision. |
| Walk-Forward Evaluation | Chronologically ordered fitting and evaluation across successive time partitions. |
| Purging | Removing training or comparison observations whose information or outcome intervals overlap protected evaluation intervals under the protocol. |
| Embargo | A declared temporal separation intended to reduce contamination or dependence near partition boundaries. |
| Baseline | A comparison method evaluated under comparable data, resource and execution constraints. |
| Ablation | Controlled removal or replacement of a component to investigate its contribution and interactions. |
| Net Utility | Utility after declared costs and constraints; its units, aggregation and denominator must be stated. |
| Robustness | Stability of acceptable behavior across predefined perturbations, regimes and stress conditions. |
| Method Qualification | Scoped admission decision after all applicable independent gates pass; distinct from recognition, confidence or engineering completion. |
| Engineering Acceptance | Evidence that a defined implementation milestone satisfies its engineering tests. It may coexist with zero qualified trading methods. |

### 9.1 Seven qualification gates (not grades)

| Gate | Responsibility |
|---|---|
| G0 | Conformance |
| G1 | Temporal Integrity |
| G2 | Execution Integrity |
| G3 | Evidence Adequacy |
| G4 | Comparative Utility |
| G5 | Robustness |
| G6 | Falsification |

The gate decision is conjunctive: any failed gate yields FAIL; otherwise insufficient evidence yields INCONCLUSIVE; all seven must pass for admission review. No weighted average may compensate for a failed gate. The registry records the authorized lifecycle decision separately.

Authority: [SPEC-007](specs/SPEC-007-Execution-and-Independent-Validation.md), [EX-006](examples/EX-006-Independent-Execution-and-Validation-Lab.md).

## 10. Residuals, subjects and competitive intelligence

| Term | Working definition |
|---|---|
| Residual | An explicit discrepancy, unresolved distinction, missing capability or unmet expectation relative to a specified reference. Not every residual is a scalar prediction error. |
| Structural Residual | Discrepancy potentially attributable to representation, segmentation, normalization, comparison, organization or method structure. |
| Context Residual | Discrepancy potentially attributable to environmental conditions or companion information. |
| Subject Intervention Residual | Discrepancy potentially attributable to behavior or strategic interaction of external market participants. It is a candidate explanation, not proof of manipulation. |
| Residual Localization | Investigation of the smallest defensible responsibility or explanatory region, preserving competing explanations and uncertainty. |
| Explicit Leftover | Deliberately retained unresolved information, limitations or research questions. |
| Residual-Driven Information Integration | Selective acquisition and evaluation of additional information motivated by named discrepancies, with cost, timing and incremental evidence controls. |
| Market Subject | A participant or collective actor whose behavior may influence observed market structures. |
| Subject Intervention | External participant behavior affecting the observed market process; may be ordinary, strategic, lawful or otherwise. Distinct from an internal system operator changing a method. |
| Behavior-First Inference | Investigation of behavioral patterns and candidate mechanisms before attempting identification of specific actors. |
| Inverse Subject Intelligence | Inference of candidate subject types, behaviors or methods from observable effects under explicit identifiability limits. |
| Phenomenon CCC | Organization of observable patterns. |
| Generative Mechanism CCC | Organization of candidate mechanisms capable of generating observations. |
| Subject Behavior CCC | Organization of behavioral structures with evidence, constraints and unresolved alternatives. |
| Identifiability | Whether available observations and assumptions distinguish candidate explanations. Similar observations may arise from different mechanisms. |
| Competitive Environment | Environment where multiple adaptive actors may respond to each other and to deployed methods. |
| Reflexivity | Feedback in which beliefs, predictions or actions influence the process being predicted. |
| Method Decay | Reduction in a method's scoped validity or utility; possible sources include statistical error, environmental change, crowding, competition, execution costs and self-induced impact. |
| Regime | A declared context or behavioral condition relevant to method applicability; not necessarily a uniquely observable latent state. |
| AMSIL | Adversarial Market and Subject Intelligence Laboratory; proposed multi-agent simulation and inverse-inference research environment. |
| ACMI | Adversarial and Competitive Method Intelligence; proposed independent program on method learning in adaptive multi-subject environments. |

An unexplained price movement does not identify an actor, establish intent or prove unlawful behavior. Evidence against a method is not automatically evidence for a subject-intervention hypothesis. Simulated ground truth is not real-market causal evidence.

Authority: [SPEC-008](specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-007](examples/EX-007-Subject-Intervention-and-Method-Branching.md), [EXT-002](extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md), [EXT-003](extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md), [EXT-004](extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md).

## 11. Nine Brain Units and cross-cutting controls

A Brain Unit (BU) is a logical intelligence responsibility with explicit interfaces and evidence obligations. It need not be a separate process, model or agent.

| BU | Canonical responsibility | Primary output |
|---|---|---|
| BU-01 | Event Representation | Versioned events and native evidence |
| BU-02 | Sentence Discovery | Event sentences and trajectory candidates |
| BU-03 | Structural Organization | Normalization records, native comparisons, CCC and DT |
| BU-04 | Encoding and Localization | Candidate calls, native verification and coverage |
| BU-05 | Method Discovery and Proposal | Candidate Method SOS |
| BU-06 | Two-Ways Evidence and Falsification | Support, opposition, conflict and localization hypotheses |
| BU-07 | Execution and Independent Validation | Frozen-method evaluation and gate decision |
| BU-08 | Method Intelligence Library | Registry, freezing, admission, suspension and archive |
| BU-09 | Method Evolution | Residual dispositions and bounded delta proposals |

**LLM assistance:** cross-cutting language interpretation, hypothesis proposal, exploration and explanation; not a tenth BU, independent validator or execution authority by default.

**Control plane:** cross-cutting governance of temporal evidence, metric and granularity policy, confidence, risk and execution, lifecycle, resources and human oversight. It is not a substitute for BU evidence contracts.

**Plugin:** a bounded extension providing versioned information or capability under the host contract. Companion and subject plugins cannot bypass temporal or qualification controls.

The canonical BU table in SPEC-008 controls over inconsistent figure labels. BU-08 can freeze a candidate before BU-07 evaluates it and archive the decision afterward; this is one logical BU invoked at different points.

## 12. Scaling, transfer and research governance

| Term | Working definition |
|---|---|
| LLM Scaling | Expansion of model training resources, model capacity or inference resources; these dimensions must be distinguished experimentally. |
| Structured Method Learning | Explicit organization of method objects, evidence, calling paths, validation and controlled evolution, potentially assisted by LLMs. |
| Inference Scaling | Increasing computation or exploration at inference time for a fixed model; not equivalent to training a larger model. |
| Knowledge Supply | Specifications, examples, retrieved records or other information provided to a system; a separate experimental variable from compute. |
| Method Transfer | Reuse or adaptation of a method in a target scope with explicit source–target differences and fresh qualification. |
| Cross-Domain Relay | Transfer of methods, specifications, evidence and residuals between research domains; may be bidirectional. |
| AI Geometrics | Planned sibling applied research program for spatial structural intelligence and mineral exploration. |
| Shared Method Learning Kernel | Proposed reusable contracts for evidence, organization, method discovery, validation, registry and evolution; domain semantics remain plugin responsibilities. |
| Relay Piece (RP) | Bounded research package with a question, source evidence, proposed contribution, limitations and receiving research direction. |
| Return Relay | Transfer of newly learned methods, failures or boundary information back to the originating research program. |
| Collective Learning | Accumulation and exchange of addressable research assets, including counterevidence and unresolved questions. |
| Research Residual | An open research question, assumption, missing capability or unresolved limitation; distinct from a runtime discrepancy. |
| Structural Claim | Versioned assertion about a structural property, design or normative commitment with explicit scope and challenge conditions. |
| Testable Hypothesis | Empirical proposition with predefined comparison, metrics, guardrails and falsification conditions. |
| Spec-First | Define interfaces, invariants and acceptance criteria before relying on runtime behavior. |
| Conformance Before Runtime | Establish contract compliance before treating runtime output as admissible evidence for qualification. |
| Dual Scorecards | Separate assessment of application performance and method-intelligence performance; neither substitutes for the other. |
| Research-Cost Ledger | Accounting of computation, human effort, data acquisition, validation and maintenance used in comparative research. |

Authority: [EXT-005](extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md), [EXT-006](extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md), [Open Residuals](research/OPEN-RESIDUALS-AND-RELAY.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md).

### 12.1 Evidence tiers

| Tier | Meaning |
|---|---|
| E0 | Argument, architectural proposal or research question |
| E1 | Hand-checkable or executable synthetic illustration |
| E2 | Integrated runtime conformance |
| E3 | Independent historical or controlled domain validation |
| E4 | Prospective independent replication |

These are evidence categories, not confidence scores. This release contains E0–E1 material; it does not establish system-wide E2–E4 evidence. See [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) and [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md).

### 12.2 MVP vocabulary

| Stage | Scope |
|---|---|
| MVP-0 | Minimal Native Loop |
| MVP-1 | Structural Pattern Intelligence |
| MVP-2 | Growing Method Intelligence |
| MVP-3 | Encoding-Assisted Intelligence |
| MVP-4 | Contextual and Competitive Evolution |

MVP-2 is the proposed minimum complete graduation-project milestone, not a profitability milestone. See [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md).

## 13. Distinctions that must survive implementation

| Do not equate | With |
|---|---|
| Similar normalized shapes | Equivalent functional or economic behavior |
| Encoded proximity | Native structural acceptance |
| Native CCC membership | Trading-method qualification |
| Pattern recognition | Trigger eligibility or execution authorization |
| High support | Absence of opposition |
| Missing evidence | Zero evidence score or neutral outcome |
| Historical reputation | Independent qualification |
| Backtest success | Prospective profitability |
| Method failure | Proof of a particular causal explanation |
| Subject behavior inference | Actor identity, intent or illegality |
| CDE branch | Validated improvement |
| Rollback of definition | Reversal of executed actions |
| Engineering acceptance | Active method qualification |
| More candidates | More qualified intelligence |
| Larger inference budget | Training scaling or permanent learning |
| Transferable contract | Transferable domain conclusion |
| Synthetic experiment | Independent real-market validation |
| Research relay | Resolution of the relayed question |

## 14. Vocabulary evolution policy

New terms should record their scope, authoritative source, aliases, distinctions, evidence status and affected contracts. A terminology change affecting a normative field or state requires an explicit specification revision and compatibility review. Preserve prior meanings for historical records. Do not silently rename BU responsibilities or qualification gates to fit a diagram. Cross-domain reuse requires checking semantic correspondence rather than matching names alone.

A glossary entry is an addressable starting point for understanding, not a substitute for its evidence or specification.

> Preserve the distinction before learning the relation; preserve the evidence before evolving the method.
