# MI-SESI-002 — Market Event Language and Representation

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed research architecture; empirical validation pending  
**License:** Apache-2.0

## Abstract

Market observations are not yet method intelligence. A price series contains numerical changes, but the identification of meaningful changes, their temporal boundaries, their relationships and their relevance to a candidate method requires additional intelligence. This paper proposes a multi-granularity Market Event Language that transforms observations into typed Events, overlapping Event Sentences and Trajectory Channels while preserving native evidence. The language serves as a shared intermediate representation for numerical structural algorithms, large language models (LLMs), independent validation and growing method intelligence. Event definitions and segmentation policies are themselves candidate methods subject to qualification, falsification and evolution. The proposed architecture starts with a single price series and progressively admits companion series, external events and evidence of subject intervention. Its central hypothesis is that explicit, reusable representation intelligence can reduce repeated numerical programming and method discovery costs without concealing economically or structurally significant differences.

**Keywords:** Event Language, Event Sentence, Trajectory Channel, granularity, UTN, temporal evidence, Language Scaling, structural intelligence, method learning.

## 1. Research question and scope

How can a market information system transform continuous and discrete observations into reusable structural objects that support discovery, localization, comparison, execution and evolution of methods?

The objective is not to replace numerical time-series analysis with textual descriptions. It is to establish a common representation through which numerical computation and language-mediated intelligence can cooperate. A numerical algorithm must be able to inspect the exact measurements underlying a sentence; an LLM must be able to interpret its typed structure without reconstructing every primitive calculation.

This paper owns the representation layer and the responsibilities of BU-01 (Event Representation) and BU-02 (Sentence Discovery). Normalization, metric comparison, CCC construction, encoding, trigger qualification and execution are delegated to subsequent papers and specifications.

## 2. From observations to intelligence-bearing objects

An observation is a recorded measurement or report. An Event is a typed interpretation of one or more observations under an explicit definition. An Event Sentence is an ordered or partially ordered composition of Events under a segmentation perspective. A Trajectory Channel represents a family of possible or observed temporal evolutions under a stated perspective and evidence population.

```mermaid
flowchart TD
    A[Native market observations] --> B[BU-01 Event representation]
    B --> C[Multi-granularity Events]
    C --> D[BU-02 Sentence discovery]
    D --> E[Overlapping Event Sentences]
    E --> F[BU-03 Structural organization]
    F --> G[CCC and Trajectory Channel candidates]
    E --> H[LLM interpretation and proposals]
    H --> D
    G --> I[Native evidence verification]
    I --> A
```

![Multi-granularity Event Sentence Language](../figures/Fig-002-Multi-Granularity-Event-Sentence-Language.png)

*Figure 2. Planned illustration of multi-granularity representation and overlapping sentence construction. The diagram describes a proposed architecture, not measured performance.*

The transformation is not necessarily lossless. Instead, it must be evidence-preserving: every derived object retains a reference to the native observations, definition version and transformation history needed to inspect what was omitted.

## 3. Native observation layer

The initial MVP uses one instrument and a versioned price series. Later inputs may include volume, bid/ask observations, market indices, related instruments and external announcements.

Each observation should retain an instrument identifier, source identifier, measurement units, observation time, availability time, revision identifier, value and quality status. Interval bars additionally record their interval boundaries. Adjusted and unadjusted prices must be distinguished; corporate-action adjustments must not silently introduce information unavailable at the simulated decision time.

Missing values, market closures, stale observations and data corrections are explicit states, not automatically zero-valued measurements. The native evidence store is immutable or versioned. Derived representations may be rebuilt without rewriting historical evidence.

## 4. Events as typed intelligence units

An Event may describe a state, a change, a relationship or an externally reported occurrence. Initial vocabulary candidates include Rise, Fall, Consolidation, LocalTurningPoint, RangeExpansion and RangeContraction. Later vocabularies may include RelativeStrengthChange, VolumeExpansion and ExternalAnnouncement.

An Event is not inherently a trading signal. Its type indicates a definition-dependent observation, not an established economic consequence.

A conceptual Event contract is:

```yaml
Event:
  event_id: stable-instance-identifier
  type_utn: versioned-event-type-reference
  definition_version: version-reference
  subject_ref: instrument-or-observed-entity
  interval: {start: timestamp, end: timestamp}
  available_at: timestamp
  granularity: perspective-reference
  metrics: typed-measurements-with-units
  evidence_refs: native-observation-references
  quality: observed-or-derived-quality-status
  perspective_ref: representation-policy-reference
  residuals: unresolved-or-omitted-information
```

This is an illustrative contract; SPEC-001 will define the normative fields and conformance rules. Type identity, instance identity and definition version must remain distinct. UTN (Universal Type and Name) provides the intended identity and calling mechanism.

A Rise Event may contain relative amplitude, duration, slope, volatility and internal turning points. Its node intelligence includes reusable measurements and applicable operations, not merely a label. A downstream algorithm can request a metric or inspect the native evidence without reimplementing the Event definition.

## 5. Multi-granularity representation

The same market interval may be represented at five-minute, hourly and daily scales. These are examples of perspectives, not a mandatory set of scales. Event-driven segmentation may later complement fixed-clock aggregation.

A coarse Event can contain or reference finer Events. Parent-child links must identify actual temporal coverage and aggregation rules; they must not imply that all fine-scale structures are equivalent to the coarse structure.

| Perspective | Potential utility | Information at risk |
|---|---|---|
| Fine-grained | Local transitions and execution timing | Noise and redundant candidates |
| Intermediate | Pattern organization and local context | Short-lived interventions |
| Coarse | Regime and longer-term trajectory | Trigger timing and internal structure |

Granularity selection is a candidate intelligence action. A method may inherit a default perspective and later branch when evidence indicates that a different scale improves qualification. Cross-scale comparisons must account for units, duration and availability rather than treating scale changes as free equivalences.

## 6. Event Sentences and overlapping segmentation

An Event Sentence is a structured composition of Event references and relationships. A sentence can include temporal order, overlap, containment, relative amplitude, duration, slope, recurrence and contextual links. A simple sequence is sufficient for MVP-0; a partially ordered graph may be introduced when simultaneous observations become important.

For Events E1 through E6, candidate sentences may include [E1,E2,E3], [E2,E3,E4] and [E3,E4,E5,E6]. These overlapping sentences express alternative views of the same evidence. They are not independent statistical samples.

Segmentation policies may use fixed windows, sliding windows, landmark boundaries, event counts or variable-length structural boundaries. Each sentence records the policy version, coverage interval, availability time, constituent Events and evidence references. The same observations may support several competing sentence perspectives.

The system should distinguish completed sentences from provisional online prefixes. A turning point confirmed by later observations cannot be represented as known at its earlier occurrence time. Retrospective segmentation may support discovery but must be reconstructed causally before use in execution.

### 6.1 Candidate selection without evidence deletion

Not every sentence warrants expensive structural search. Candidate selection may prioritize novelty, expected information gain, structural relevance or previously qualified method applicability. However, low-return, neutral and failed cases must remain available for falsification and unbiased evaluation.

The active search pool is therefore distinct from the evidence population. A rejected search candidate is not deleted from the latter. Outcome-based selection is permissible only within the designated discovery partition and must be recorded; it must not leak future outcomes into online candidate selection.

## 7. Event Language as a shared intermediate representation

The proposed language has three coordinated views:

| View | Primary consumer | Content |
|---|---|---|
| Native evidence | Numerical algorithms and auditors | Measurements, timestamps, provenance |
| Structured Event Language | SI Brain Units | Typed Events, relations, metrics and references |
| Language rendering | LLMs and human researchers | Controlled descriptions of the same structures |

For example, a structured sentence might be rendered as: “A rise of 3% over two intervals was followed by a decline of approximately 1%, then a renewed rise.” The exact values and units remain in the structured object. The rendering is not the authoritative numerical record.

LLMs may propose vocabulary, sentence boundaries, relationships and candidate methods. Such proposals must be translated into explicit, executable definitions and independently checked. Generated descriptions cannot introduce unsupported causal claims or overwrite measured evidence.

This is an application of the LMSI Language Scaling hypothesis: expanding a language with domain-specific, computationally grounded expressions may increase the intelligence that can be communicated, called and reused. Whether it improves discovery efficiency is an empirical question.

## 8. Trajectory Channels

An Event Sentence describes a particular structural occurrence or candidate composition. A Trajectory Channel describes a population or family of evolutions under an explicit alignment and metric perspective. It may include representative paths, dispersion, quantiles, alternative branches and links to supporting and opposing evidence.

A channel is not necessarily a single average curve or an envelope. Multimodal outcomes may require multiple branches rather than one broad band. Channel membership, construction policy, sample population, uncertainty and native evidence references must be retained.

BU-02 supplies trajectory-bearing sentence objects. BU-03 constructs or organizes candidate channels and CCC structures using explicit metric perspectives. BU-05 may associate a triggering structure with an expected Impact Channel. BU-07 independently tests that association.

An observed historical impact is not an available online input. An expected channel learned from earlier qualified evidence may be called online, provided its version and training cutoff precede the decision.

## 9. Relationships and progressive information integration

A single price line is the initial representation domain. Companion lines and external Events are introduced through typed plugins rather than by requiring a complete multi-source ontology before the first experiment.

Cross-source relations may include temporal precedence, overlap, relative movement and conditional co-occurrence. These are descriptive relationships; causation requires additional evidence. An external announcement records both the occurrence time and the time at which its contents became available. Revisions and reporting delays remain explicit.

When a price-only method fails, residual localization may request volume, a companion index or external event evidence. The additional representation is retained only when its relevance can be evaluated. This is the application-level entry to residual-driven progressive information integration.

Subject intervention is another possible explanation of a residual. The representation layer may record observable anomalies and candidate behavioral evidence, but must not assign an actor identity or strategic intention from price shape alone. Competing explanations and unknown states are preserved for BU-06 and BU-09.

## 10. Temporal evidence boundary

Let a(o) denote the availability time of observation o, and let t be a simulated decision time. A representation used at t may depend only on observations satisfying a(o) <= t and on definition versions available at t. For a derived Event or Sentence, its earliest availability is no earlier than the latest availability of its required inputs and any necessary confirmation.

This rule applies to segmentation, normalization parameters, vocabulary learning, CCC membership, encoding training and candidate selection. It is not sufficient merely to remove future prices from the final trading rule.

Historical discovery and online recognition are separate modes. Training, validation and final test partitions are chronological; overlapping sentences and impact windows require appropriate purge or embargo rules where they cross partition boundaries. The precise validation contract belongs to SPEC-007.

## 11. Bottom-up illustration

Consider a synthetic price series, with one observation available at each integer time. The numbers below are invented for representation testing, not market evidence.

| Time | Price |
|---:|---:|
| 0 | 100 |
| 1 | 102 |
| 2 | 104 |
| 3 | 103 |
| 4 | 102 |
| 5 | 105 |
| 6 | 107 |
| 7 | 106 |

For illustration, use a fixed two-interval segmentation policy with endpoint return r = P_end / P_start - 1. Define Rise as r > 0.5%, Fall as r < -0.5%, and Consolidation otherwise. These arbitrary thresholds are test fixtures, not recommended trading parameters.

| Event | Interval | Endpoint return | Type | Earliest availability |
|---|---|---:|---|---:|
| E1 | 0–2 | +4.000% | Rise | 2 |
| E2 | 2–4 | -1.923% | Fall | 4 |
| E3 | 4–6 | +4.902% | Rise | 6 |

Sentence S1 = [E1,E2] is available at time 4; S2 = [E2,E3] and S3 = [E1,E2,E3] are available at time 6. Their overlap is explicit. At time 5, E3 is incomplete and cannot be called as a completed Rise Event. The observation at time 7 is not evidence available to a decision at time 6.

A second segmentation policy could use a sliding two-interval window. It would produce additional Events and potentially different sentences without changing the underlying observations. A comparison experiment should evaluate whether the additional candidates improve localization or simply increase redundancy.

This example demonstrates deterministic construction and evidence timing only. It does not establish a profitable pattern, a qualified CCC or a statistically reliable Trajectory Channel.

## 12. Learning the representation methods

Event definitions, granularity choices and sentence segmentation policies can themselves become Method SOS objects. Their proposed lifecycle follows the broader DGML-IFL approach:

1. Propose a definition or segmentation policy from human knowledge, LLM suggestions or native residuals.
2. Construct candidate representations on the discovery partition.
3. Evaluate structural consistency, evidence coverage, cost and downstream usefulness.
4. Localize failures using supporting and opposing evidence.
5. Apply a bounded CDE (Constrained Delta Evolution) change or create a candidate branch.
6. Independently validate the changed policy before promotion.
7. Retain parent references, failed variants and known residuals.

Representation learning and trading method learning are distinct but interacting levels. Changing the representation changes the input space of downstream methods; affected methods must be revalidated or explicitly suspended. A policy must not be promoted merely because it makes a historical trading result appear better.

## 13. BU interfaces and conformance responsibilities

| Brain Unit | Input | Output and responsibility |
|---|---|---|
| BU-01 Event Representation | Versioned observations and definition policies | Typed Events, metrics, availability and evidence links |
| BU-02 Sentence Discovery | Events and segmentation policies | Candidate sentences, trajectory-bearing objects, coverage and residuals |
| BU-03 Structural Organization | Sentences and native evidence | Normalization, metric perspectives, CCC and channel organization |
| BU-04 Encoding and Localization | Structural objects and queries | Candidate retrieval with native verification |
| BU-05 Method Discovery | Structural candidates and proposals | Candidate trigger-impact methods |
| BU-06 Evidence and Falsification | Candidates and counterevidence | Conflicts, unknowns and localized residuals |
| BU-07 Independent Validation | Frozen policies and candidate methods | Qualification evidence under temporal constraints |
| BU-08 Method Library | Versioned methods and qualification records | Callable method identities and lifecycle states |
| BU-09 Method Evolution | Residuals and method history | Candidate changes, branches and transfer proposals |

The table describes logical responsibilities, not a mandatory linear pipeline. Feedback from downstream BUs may request a new representation, but cannot silently modify a frozen validation run.

## 14. Validation and falsification plan

The primary hypothesis H01 is that Event Language reduces representation and method search costs while preserving relevant structural distinctions. It is not established by the proposed architecture.

Compare raw numerical windows, fixed Event Language and adaptive Event Language under identical chronological partitions, search budgets and evaluation criteria. Include a simple numerical baseline that does not require an LLM. Evaluate representation construction cost, candidate redundancy, native-evidence reconstruction, retrieval recall, false equivalence, method discovery cost and out-of-sample stability. Report both computational and downstream outcomes.

A conformance test suite should check deterministic reconstruction, versioned identity, units, missing-data handling, overlap tracking, availability propagation, provisional versus completed states and rejection of future-dependent features. Synthetic fixtures provide known boundaries; real market data tests practical usefulness but does not supply causal ground truth automatically.

The hypothesis is weakened if Event Language increases total cost without improving relevant outcomes, loses distinctions needed for validation, or produces gains that disappear after leakage controls and independent testing. Negative results and failed vocabulary variants are research assets.

## 15. Explicit residuals and future relay

Open questions include how to choose granularity adaptively, how to define meaningful sentence boundaries without outcome leakage, how to measure information lost through abstraction, how to organize cross-scale relationships, and how to preserve rare but consequential Events. Trajectory Channel construction, uncertainty calibration and the treatment of nonstationary populations require further work.

The MVP deliberately leaves multi-source causal inference, actor identification, unrestricted adaptive segmentation and live trading outside its initial scope. These are not assumed solved by Event Language.

A future Relay may study transferable Event vocabularies and segmentation methods across Market Informetrics, robotics, weather and AI Geometrics. Transfer must preserve domain-specific units, temporal or spatial constraints and qualification standards rather than merely reuse terminology.

## 16. Related repository assets

The following relative links identify planned companion assets in the v0.1.0 repository; they become active as those files are generated.

- [MI-SESI-001 — Introduction and Research Positioning](MI-SESI-001-Introduction-and-Research-Positioning.md)
- [MI-SESI-003 — XY Normalization and Structural Alignment](MI-SESI-003-XY-Normalization-and-Structural-Alignment.md)
- [MI-SESI-004 — Metric Distance and Structural Organization](MI-SESI-004-Metric-Distance-and-Structural-Organization.md)
- [MI-SESI-006 — Triggering Pattern, Zone and Impact](MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md)
- [SPEC-001 — Market Event and Event Sentence](../specs/SPEC-001-Market-Event-and-Event-Sentence.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [EX-001 — From Price Series to Event Sentences](../examples/EX-001-From-Price-Series-to-Event-Sentences.md)
- [EXT-002 — Residual-Driven Companion Information Integration](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)

Conceptual research antecedents include [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [Dynamic-Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), and [Metric Space CCC Words Encoding and Applications](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications). These references identify research lineage, not independent empirical confirmation of the present hypotheses.

## 17. Conclusion

Market Event Language is proposed as an intelligence-bearing interface between native observations, numerical structural computation, LLM interpretation and growing method intelligence. Its value depends on explicit definitions, multi-granularity perspectives, overlapping but traceable sentence construction, native evidence preservation and strict temporal qualification.

The representation should grow with the methods that use it, while remaining independently testable. The objective is not to replace the market with a convenient language, but to make market structures callable and learnable without losing the evidence needed to challenge them.
