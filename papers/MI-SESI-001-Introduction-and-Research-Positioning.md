# MI-SESI-001 — Introduction and Research Positioning

**Market Informetrics — Self-Learning and Evolving Structural Intelligence**  
*An Applied Research Program for Growing Method Intelligence in Temporal, Multi-Subject, and Competitive Environments*

| Metadata | Value |
|---|---|
| Authors | Sizhe Tan & GPT-Obot |
| Version | v0.1.0 |
| Date | 2026-12-05 |
| Document type | Foundational research paper |
| Status | Proposed; specification-first research release |
| License | Apache-2.0 |

## Abstract

Market Informetrics investigates how an intelligent system can discover, validate, organize, reuse, falsify, and evolve trading methods from market observations. Rather than treating financial prediction as a fixed mapping from inputs to outputs, MI-SESI treats methods themselves as growing structural intelligence objects. Its proposed architecture combines multi-granularity events, overlapping event sentences, trajectory channels, X–Y normalization, native metric relations, Two-Ways CCC, differential trees, Euclidean-assisted localization, independent execution validation, and residual-driven method evolution. Large language models (LLMs) contribute exploratory and interpretive intelligence, while explicit structural mechanisms preserve evidence, method identity, qualification boundaries, and evolutionary history.

The research program also addresses human method inheritance, normalization as front-loaded intelligence, strategic subject intervention, intervention-driven method branching, and the relationship between LLM scaling and structured method learning. Market Informetrics is positioned as the first integrated Structural Intelligence (SI) graduation project, with a future cross-domain relay to AI Geometrics. The architecture is proposed, not empirically established; neither trading profitability nor superiority over existing methods is claimed.

**Keywords:** Market Informetrics; Structural Intelligence; Method Learning; Event Language; Two-Ways CCC; Normalization Intelligence; Differential Trees; Subject Intervention; Method Branching; LLM Scaling.

## 1. Research question and positioning

The central question is not simply whether an AI can predict a price movement. It is whether an AI can learn how to discover and improve the methods by which such movements are recognized, evaluated, and acted upon.

A conventional trading system may implement a fixed rule, optimize parameters, or train a predictive model. Many existing adaptive systems already perform model selection, strategy discovery, online learning, and regime adaptation. MI-SESI does not claim these capabilities as new in isolation. Its proposed research contribution is their explicit organization into an evidence-preserving, falsifiable, locally evolvable method-learning architecture.

Three distinct learning targets are considered:

| Target | Example |
|---|---|
| Object-level method | Recognize a triggering pattern and estimate its conditional impact. |
| Meta-method | Learn which segmentation, normalization, metric, or search action improves recognition. |
| Competitive method | Learn when changing subject behavior invalidates an existing method and whether a branch is warranted. |

The intended result is a growing method library rather than a single permanently optimized strategy. A method that loses qualification remains a potential source of negative evidence, reusable components, and new research questions.

## 2. Why market information is an appropriate experimental domain

Markets provide temporal observations, heterogeneous information, measurable execution outcomes, repeated opportunities for hypothesis testing, and changing conditions. They also expose the limitations of learning from historical regularities: observations are noisy, outcomes are dependent, participants adapt, and successful methods may alter the environment in which they operate.

These properties make markets a useful but demanding testbed for SI. Historical data permit reproducible replay, but historical replay is not equivalent to reproducing the future market. A profitable backtest may result from leakage, selection bias, unrealistic execution, or chance. Conversely, an unsuccessful trading experiment can still provide useful method-learning evidence if its failure is localized and independently documented.

The initial research scope is deliberately limited to offline analysis and simulation. Live trading, guaranteed returns, real-world actor identification, and autonomous capital allocation are outside the initial release scope.

## 3. From observations to an event language

The initial representation converts market observations into events at configurable temporal granularities. Events may describe local movement, duration, amplitude, slope, volatility, or other declared features. Overlapping event sentences organize sequences without imposing a single irreversible segmentation. Trajectory channels represent families of possible developments under a declared perspective.

An event sentence is both a computational object and a candidate language-mediated intermediate representation. It can be processed by SI algorithms and interpreted by an LLM, provided its definitions and evidence references remain accessible.

The representation must retain native observations, observation availability times, segmentation policies, and provenance. Low-interest or low-return sentences may receive lower exploration priority, but they must not be silently removed from the evidence population used for validation. Negative and neutral cases are essential to falsification.

The event language is itself a potential learning object. Its granularity, vocabulary, segmentation, and composition may evolve, subject to versioning and independent validation. This connects the application to Language Scaling without assuming that natural-language descriptions replace numerical evidence.

## 4. Normalization as front-loaded intelligence

X-axis normalization governs temporal origin, duration, event correspondence, and permissible local warping. Y-axis normalization governs offsets, amplitude, relative movement, volatility scaling, and other declared transformations. Their coupling changes slope and potentially changes the functional meaning of a pattern.

A normalization action therefore expresses a conditional judgment about which differences may be ignored and which must remain protected. Under-normalization may fragment related patterns; over-normalization may fold distinct mechanisms into a misleading equivalence.

A proposed normalization interface is:

```text
Normalize(native_structure, policy)
    -> normalized_structure
    -> transformation_record
    -> residual_and_protected_features
```

The transformation record and native evidence must remain available even when the transformation is lossy. Normalization policies may eventually be attached to individual nodes, CCCs, or method families, rather than imposed globally.

A controlled sensitivity laboratory should test positive perturbations that preserve declared structural properties and negative perturbations that violate them. The goal is to identify robust operating regions, transformation costs, and failure boundaries, not merely the best-fitting parameters on a historical dataset.

The broader Normalization Intelligence and Structural Sensitivity Analysis (NISSA) research direction is reserved for an independent relay. MI-SESI retains only the application-specific requirements, initial experiments, and interfaces.

## 5. Structural organization and localization

Native metric relations organize event sentences according to declared perspectives. CCC structures and differential trees provide proposed mechanisms for representing shared structure, meaningful differences, and progressively refined candidate families. CCC is used here as an SI structural construct, not as a synonym for a centroid or an averaged price curve.

Metric policies may combine temporal, amplitude, slope, event, and relational differences. A dissimilarity function must not be assumed to satisfy mathematical metric axioms unless those properties are established.

Euclidean encoding introduces a second organizational plane for candidate retrieval:

1. Retrieve plausible candidates in the encoded space.
2. Verify them using native metric relations, structural constraints, and evidence.

Encoding distortion, missed candidates, and incorrect retrievals become explicit residuals. The encoded representation does not replace native evidence or determine method qualification by itself. Native-only localization remains a necessary baseline.

## 6. Triggering pattern, triggering zone, and impact zone

A proposed trading-method representation separates three temporal components:

```text
[ Triggering Pattern ] -> [ Triggering Zone ] -> [ Impact Zone ]
      recognition           decision boundary      subsequent outcome
```

The triggering pattern represents preceding structural conditions. The triggering zone represents the conditions under which a decision becomes eligible. The impact zone represents subsequent observed or hypothesized developments, including alternative outcomes and uncertainty.

This decomposition allows the system to distinguish recognition errors, trigger-timing errors, and impact-estimation errors. Each may require a different local correction or method branch.

**Temporal evidence boundary:** At a decision time, only information actually available at that time may influence recognition, normalization, confidence, or execution. Future impact observations may be used as historical learning labels after they become available, but never as inputs to the corresponding historical decision. This constraint applies to fitted transformations, segmentation, candidate selection, and validation as well as to explicit features.

Two-Ways CCC organizes supporting and opposing evidence. Similar triggering patterns may produce different impacts. High support with high opposition indicates conflict rather than automatic confidence; weak support and weak opposition indicate insufficient evidence. Confidence is conditional on the method perspective and must not be interpreted as a calibrated probability unless calibration has been demonstrated.

## 7. Human inheritance, native discovery, and LLM participation

Traditional trading patterns and theories constitute a historical stock of candidate method intelligence. Neither wholesale rejection nor unconditional adoption is appropriate. Their value may lie in structural vocabulary, segmentation ideas, metric hypotheses, candidate rules, or falsification targets even when their trading claims fail.

Three discovery paths enter a common candidate method space:

- **Inherited:** translate historical methods into explicit, testable structural contracts.
- **Native:** discover candidates from observations without predefined pattern templates.
- **Hybrid:** imitate, modify, combine, or transfer inherited and newly discovered components.

The governing principle is **Method Source Diversity, Method Qualification Equality**. Reputation and prior evidence may influence exploration priority, but all candidates must satisfy the same declared qualification standards.

LLMs contribute front-end exploration, method proposals, semantic interpretation, and back-end explanation. Their proposals may include traditional patterns, new metrics, alternative decompositions, and competing explanations. An LLM-generated explanation is not independent empirical evidence. Source attribution, reproducible specifications, and validation remain necessary.

## 8. The growing method-learning architecture

MI-SESI adopts DGML-IFL as its proposed method-learning skeleton. The following nine logical Brain Units (BUs) establish the initial responsibility boundaries.

| BU | Responsibility | Primary output |
|---|---|---|
| BU-01 | Event Representation | Multi-granularity events |
| BU-02 | Sentence Discovery | Event sentences and trajectory channels |
| BU-03 | Structural Organization | Normalization policies, metrics, CCCs, differential trees |
| BU-04 | Encoding and Localization | Retrieved candidates and native verification evidence |
| BU-05 | Method Discovery and Proposal | Candidate Method SOS |
| BU-06 | Two-Ways Evidence and Falsification | Supporting, opposing, conflicting, and unknown evidence |
| BU-07 | Execution and Independent Validation | Execution records and qualification decisions |
| BU-08 | Method Intelligence Library | Versioned methods and lifecycle states |
| BU-09 | Method Evolution | Local corrections, branches, suspension, and transfer proposals |

These are logical responsibilities, not mandatory deployment boundaries or a strictly sequential pipeline. Multi-center calls, feedback, and iterative localization are permitted. Normalization initially operates within BU-03; subject intelligence initially enters through BU-06 and BU-09. Independent validation must remain protected from candidate-generation feedback that would contaminate evaluation.

![Proposed MI-SESI overview](../figures/Fig-001-Market-Informetrics-Overview.png)

*Figure 1. Planned architecture illustration; conceptual, not an implementation or empirical result.*

A Method SOS is a proposed versioned structural object with a UTN identity, source, applicability perspective, normalization policy, triggering structure, impact channel, evidence, execution rules, validation history, residuals, and parent/branch references. Its lifecycle distinguishes candidate, under-validation, qualified, suspended, branched, and retired states. Qualification is conditional and revocable. A changed method must not inherit its parent's qualification automatically.

CDE supports the proposal of localized changes rather than indiscriminate replacement. Each change should preserve lineage and specify what evidence motivated it, what changed, and what remains unresolved.

## 9. Residual-driven information integration and subject intervention

The initial system begins with a single price series. Volume, companion lines, market indices, macroeconomic events, and other information may be introduced progressively when residuals justify the additional complexity. New sources initially serve as potential opposing evidence or competing explanations; they may later support positive discovery if independently validated.

Three overlapping residual families guide localization:

| Residual family | Candidate explanation |
|---|---|
| Structural | Incorrect segmentation, normalization, metric, or triggering structure |
| Contextual | Missing external events, companion information, or regime conditions |
| Subject intervention | Changing participant behavior, execution pressure, or strategic interaction |

Markets are not passive numerical environments. Participants can influence observed patterns through legitimate allocation, liquidity provision, hedging, risk control, and adaptive competition. Strategic behavior does not by itself imply illegal manipulation.

The proposed inverse intelligence path begins with behavior detection and candidate mechanism localization, then considers subject classes and methods. Specific actor identification requires independent identifying evidence and may be impossible from public market observations. Unknown and mixed mechanisms must remain explicit alternatives.

**Intervention-Driven Method Branching** is a central research hypothesis:

```text
Suspected intervention
  -> residual localization
  -> competing explanations and falsification
  -> candidate conditional method branch
  -> independent validation
  -> qualify, reject, suspend, or retain as unresolved
```

Discovery of intervention is a reason to investigate branching, not proof that a branch is valid. Abstention, suspension, and continued observation are legitimate outcomes. The broader Adversarial and Competitive Method Intelligence (ACMI) direction is reserved for independent research.

## 10. Bottom-up illustration: a candidate breakout method

Consider a synthetic price sequence containing a consolidation, a breakout trigger, and a subsequent impact window. Some historical instances continue upward, while structurally similar instances reverse. The example is illustrative and contains no measured market result.

BU-01 and BU-02 represent the observations as events and overlapping sentences. BU-03 groups candidates under a declared normalization and metric policy. BU-04 retrieves related structures and checks native evidence. BU-05 proposes a breakout method with an explicit trigger and exit contract. BU-06 retains both continuation and reversal evidence. BU-07 evaluates a frozen candidate on later, unseen observations with declared execution assumptions and costs. BU-08 records the resulting qualification state.

Suppose later reversals cluster under a new liquidity or volatility condition. BU-09 may propose a narrower applicability condition or a separate method branch. A subject-intervention hypothesis can be investigated alongside ordinary regime change and structural misspecification. If the observations cannot distinguish these explanations, the residual remains unresolved. The parent method and proposed branch are evaluated separately.

This example illustrates the intended learning loop: the system learns not only a candidate trading rule, but also when its representation, applicability, and evidence require revision.

## 11. Validation and falsification

Two independent evaluation dimensions are required.

| Dimension | Example measures |
|---|---|
| Trading performance | Net simulated return, drawdown, risk-adjusted performance, turnover, costs, regime stability |
| Method intelligence | Discovery cost, time to qualification, false qualification rate, retrieval recall, residual localization accuracy where ground truth exists, branch utility, reuse and transfer cost |

Experiments should use chronological partitions, walk-forward evaluation, separation of overlapping outcome windows where required, realistic executable-price assumptions, transaction costs, and controls for repeated candidate testing. Final evaluation data must not be reused for iterative tuning. Synthetic experiments establish controlled structural or mechanism ground truth, not real-market profitability.

Baselines should include simple fixed rules, conventional time-series similarity methods, standard predictive or adaptive methods, native-only localization, and LLM-only method discovery under comparable conditions. The later related-work document must distinguish established techniques from proposed SI-specific integration.

The following hypotheses define the initial research agenda. Detailed metrics, acceptance thresholds, and falsification conditions belong in the research governance documents and must be fixed before confirmatory evaluation.

| ID | Proposed hypothesis |
|---|---|
| H01 | Event sentences can reduce method search and expression cost. |
| H02 | Appropriate normalization can contribute substantial front-loaded recognition intelligence. |
| H03 | Two-Ways CCC can improve candidate-method falsification. |
| H04 | Encoding with native verification can improve localization efficiency. |
| H05 | Human method seeding and native discovery can provide complementary value. |
| H06 | Residual-driven information integration can outperform uncontrolled information accumulation under comparable budgets. |
| H07 | Subject-intervention evidence can help localize some method failures. |
| H08 | Intervention-driven local branching can improve method adaptability. |
| H09 | Structured method learning can reduce repeated LLM exploration cost. |
| H10 | Selected method-learning components can transfer to AI Geometrics. |

All ten hypotheses remain open. A negative result is a valid research outcome and must not be hidden by changing the evaluation criteria after inspection.

## 12. LLM scaling and structured method learning

Future LLMs may independently discover architectures equivalent or superior to MI-SESI. The research program does not depend on denying that possibility. It distinguishes implementation from a given specification, architecture discovery from a given goal, autonomous problem formulation, and sustained method evolution.

The proposed comparison includes goal-only LLM exploration, increased inference budgets, generic method-learning support, SI specification support, and SI with persistent falsification and evolution. Experiments should control model versions, data access, tool access, prior exposure, and resource budgets. A budget sweep can compare the cost of reaching equivalent independently evaluated outcomes. Giving one group a mature specification introduces prior research investment; that investment must be reported rather than treated as free intelligence.

The hypothesis is that explicit organization, directional exploration, and reusable method objects may complement model scaling. This is not a claim that parameter scaling cannot produce method intelligence. If a baseline LLM discovers a superior method, the SI system should be able to propose its adoption through the same qualification process.

## 13. Graduation project and staged implementation

| Stage | Scope | Exit evidence |
|---|---|---|
| MVP-0 | Single price series, fixed representation and metric, simulated execution | Reproducible minimal loop with temporal evidence checks |
| MVP-1 | Event sentences, structural organization, trigger–impact decomposition | Inspectable candidate families and recognition tests |
| MVP-2 | LLM proposals, Two-Ways CCC, method registry, limited branching | Independently evaluated candidates and auditable lifecycle changes |
| MVP-3 | Encoding-assisted two-phase localization | Comparison with native-only retrieval, including missed candidates and costs |
| MVP-4 | Multi-granularity, companion information, subject intervention, transfer | Controlled adaptation experiments and documented identifiability limits |

Each stage should be independently executable, falsifiable, and archivable. Advancement depends on conformance and evidence, not completion of a calendar milestone. The first release provides research specifications and laboratory designs, not an operational trading system.

## 14. Limitations and explicit residuals

The initial architecture leaves several important questions open: which event vocabulary is sufficient; how normalization policies should be learned without overfitting; how CCC confidence should be calibrated; whether encoding preserves useful retrieval neighborhoods; how competing causal mechanisms can be distinguished; when branching improves adaptation rather than multiplying spurious strategies; and whether method learning yields measurable advantages over strong conventional or LLM baselines.

Data licensing, survivorship bias, corporate actions, historical availability, market impact, capacity, and execution realism require explicit treatment before empirical claims are made. The initial price-taker simulation assumption limits conclusions about strategies whose own actions affect prices. Real-world actor attribution is not an initial deliverable.

These limitations are research inputs, not defects to conceal. They define the boundary between proposed architecture and validated intelligence.

## 15. Research lineage and relay opportunities

MI-SESI integrates prior SI directions rather than reproducing their full theoretical development. The following research repositories provide conceptual lineage; their inclusion does not establish empirical validation of this application.

- [Dynamic Growing Method Learning and Iterative Localization (DGML-IFL)](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization): method discovery, falsification, and evolution.
- [Method Evolution and Transfer (MET)](https://github.com/sizhet/Method-Evolution-and-Transfer) and [Imitation-Based Method Transfer (IBMT)](https://github.com/sizhet/Imitation-Based-Method-Transfer): method reuse, imitation, and transfer.
- [Growing Rule and Method Intelligence (GRMI)](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence): rule and method growth.
- [Language-Mediated Structural Intelligence (LMSI)](https://github.com/sizhet/Language-Mediated-Structural-Intelligence): event language and language-mediated organization.
- [Metric Space CCC Words Encoding and Applications (MSCWEA)](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications): encoding and native metric evidence.
- [Subjective Structural Intelligence (SSI)](https://github.com/sizhet/Subjective-Structural-Intelligence) and [Strategic Structural Intelligence and Competitive UIRTU Relay](https://github.com/sizhet/Strategic-Structural-Intelligence-and-Competitive-UIRTU-Relay): subject perspectives and competitive intelligence.

CICWE, CDE, and other SI foundations also inform the proposed architecture. Their precise integration contracts are developed in subsequent documents. Repository references above identify research lineage, not an exhaustive related-work survey or verified dependency list.

Future independent research directions include NISSA, ACMI, and AI Geometrics. AI Geometrics provides a proposed second graduation project in spatial, sparse-evidence, natural-generative environments. Transfer should target shared method-learning interfaces rather than assume that temporal market structures and geological structures are equivalent.

The repository boundary follows a retrieval-oriented principle: retain application-specific requirements and deltas here; place independently developing foundational algorithms in separately addressable research repositories. Explicit interfaces and references should replace unnecessary duplication.

## 16. Reading and implementation paths

The following links refer to planned companion assets in the v0.1.0 repository and may not resolve until those assets are generated.

| Purpose | Companion document |
|---|---|
| Event representation | [MI-SESI-002](MI-SESI-002-Market-Event-Language-and-Representation.md) |
| Normalization | [MI-SESI-003](MI-SESI-003-XY-Normalization-and-Structural-Alignment.md) |
| Trigger–impact model | [MI-SESI-006](MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md) |
| Human method inheritance | [MI-SESI-008](MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md) |
| Independent validation | [MI-SESI-009](MI-SESI-009-Execution-Validation-and-Method-Qualification.md) |
| Subject intervention | [MI-SESI-011](MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md) |
| Integrated architecture | [MI-SESI-012](MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md) |
| Method object contract | [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md) |
| End-to-end laboratory | [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md) |
| Scaling comparison | [EXT-005](../extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md) |
| Research governance | [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md) |

## 17. Conclusion

Market Informetrics is not merely a system that learns trading methods. It is an experimental system for learning how intelligence discovers, validates, organizes, and evolves methods in a changing and competitive world.

Its proposed contribution is an explicit method-learning loop in which representation, normalization, structural organization, localization, proposal, falsification, independent validation, and evolution cooperate while preserving native evidence and unresolved residuals. Human intelligence inheritance and LLM scaling are potential sources of growth rather than competing doctrines.

The decisive question is empirical: can this organization produce useful, reusable, independently qualified method intelligence at acceptable cost, and can it improve its own learning mechanisms without compromising validation? The graduation project exists to answer that question, including the possibility of a negative answer.
