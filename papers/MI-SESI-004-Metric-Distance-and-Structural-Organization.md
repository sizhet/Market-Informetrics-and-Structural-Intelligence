# MI-SESI-004 — Metric Distance and Structural Organization

**Series:** Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · 2026-12-05  
**Status:** Proposed research architecture; empirical validation pending  
**License:** Apache-2.0

## Abstract

Market Event Sentences require more than a numerical similarity score to become reusable intelligence. MI-SESI proposes a native structural organization layer in which declared metric perspectives, bounded normalization, clustering, CCC structures and differential trees jointly support localization, evidence retrieval and growing method discovery. The layer preserves native observations and distinguishes shared shape, functional relevance and generating mechanism. It permits overlapping candidate families, explicit unknowns and localized structural changes instead of forcing every observation into a permanent classification. This paper defines a candidate BU-03 algorithmic skeleton, illustrates it with a reproducible numerical example, and establishes interfaces to encoding-assisted retrieval, Two-Ways CCC, method discovery and independent validation. The proposed mechanisms are hypotheses, not demonstrated trading advantages.

**Keywords:** metric distance, Event Sentence, CCC, differential tree, structural localization, perspective, normalization, trajectory channel, CDE, method learning.

## 1. Research question and scope

How can a population of market Event Sentences become a growing, addressable structural intelligence space rather than a collection of isolated numerical windows?

[MI-SESI-002](MI-SESI-002-Market-Event-Language-and-Representation.md) establishes the representation layer; [MI-SESI-003](MI-SESI-003-XY-Normalization-and-Structural-Alignment.md) establishes bounded normalization and alignment. This paper owns BU-03 Structural Organization. Its outputs are candidate structural families, native comparison relations, CCC references, differential-tree views and explicit residuals. It does not qualify trading methods, establish causal mechanisms or authorize execution.

The initial MVP uses a fixed perspective and a small population of single-price-line sentences. More complex perspectives and adaptive organization must earn their place through controlled experiments.

## 2. Native metric perspectives

A metric perspective P is a versioned comparison contract, not merely a vector of weights. It specifies object type, event granularity, eligible evidence, alignment policy, feature definitions, units, missingness rules, component weights, protected differences and admissible thresholds.

A comparison between A and B returns a structured record:

```text
Compare(A, B, P, cutoff) ->
    status, dissimilarity, component_distances,
    alignment_record, coverage, protected_feature_checks,
    residuals, evidence_refs, perspective_version
```

A scalar distance is a useful calling interface, but the component record carries the evidence needed to understand why a candidate was called or rejected. Comparisons under different perspectives need not be numerically interchangeable. Missing evidence is not zero distance; incompatible objects may return NOT_COMPARABLE.

## 3. Composite dissimilarity

A candidate family of comparison functions is:

$$D_P(A,B)=w_y d_y+w_x d_x+w_s d_s+w_e d_e+w_r d_r,$$

where the nonnegative weights sum to one and each component is scaled according to the declared perspective.

| Component | Candidate meaning | Important constraint |
|---|---|---|
| d_y | Amplitude or normalized value difference | Retain native price, range and volatility |
| d_x | Event timing or duration difference | Respect causal alignment and warp bounds |
| d_s | Local slope or rate difference | Preserve relevant native dynamics |
| d_e | Event type and sequence difference | Distinguish missing, inserted and substituted events |
| d_r | Structural relation difference | Preserve order, landmark and dependency constraints |

For a fixed correspondence, weighted absolute differences can provide a simple baseline. Edit distance, bounded time warping and relation-specific comparison may be tested later. Components may be correlated; their weights are not independent measures of intelligence contribution.

The general composite is called a dissimilarity unless nonnegativity, identity of indiscernibles, symmetry and triangle inequality have been established on its declared domain. Directional normalization, missingness and optimized alignment can invalidate metric axioms. A retrieval algorithm requiring a true metric must not silently consume a nonmetric comparison.

## 4. Normalization and comparison must remain distinguishable

Normalization selects which differences may be removed. Comparison evaluates the differences remaining under that policy. A candidate alignment objective can include shape mismatch, transformation cost and information-loss residual:

$$J_P(A,B;\theta)=D_P(N_\theta(A),B)+\lambda C(\theta)+\gamma R(\theta).$$

Only admissible transformations are considered. A protected-feature violation may reject a comparison regardless of its scalar score. The minimum objective need not be symmetric and must not be called a metric without proof.

The native evidence, action record and transformed view remain separately addressable. A low shape distance obtained by removing an economically important duration or amplitude is not sufficient evidence of functional similarity. This distinction is central to future NISSA research.

## 5. From pairwise relations to candidate populations

BU-03 may construct a sparse neighborhood graph whose vertices are Event Sentences and whose edges are versioned comparison records. A threshold, nearest-neighbor rule or density-based procedure can propose candidate populations. The choice of algorithm is itself a research variable.

A graph edge does not establish a transitive equivalence relation. If A resembles B and B resembles C, A need not resemble C. Connected components may therefore contain structurally incompatible endpoints. Complete-linkage, bounded diameter, medoid coverage and explicit bridge detection are alternative controls to test.

Clustering is a proposal mechanism, not a definition of CCC. Membership may overlap across perspectives, and a sentence may remain unassigned. Preserve isolated and rejected observations as evidence, even when they are excluded from expensive active search. Record the selection policy so that downstream validation can account for sampling bias.

## 6. CCC as an addressable structural intelligence object

CCC is inherited as an SI structural construct; it is not redefined as a centroid, mean curve, confidence interval or conventional cluster. The market adapter proposes the following minimum organization record without replacing the underlying CCC semantics:

```text
CCC organization record
  UTN / version / perspective reference
  candidate member and evidence references
  declared shared structural relations
  native metric relation references
  permitted variations and protected distinctions
  representative references (optional)
  exceptions, counterexamples and unresolved residuals
  construction method and provenance
  parent / related / branch references
  qualification status
```

Representatives and summary statistics can accelerate calling, but must not replace the original relational evidence. A CCC may support a node, subtree or overlapping population according to its declared scope. Membership alone does not establish profitability or causal equivalence.

A candidate CCC can be refined when new evidence reveals a stable distinction, or retired when its proposed common structure is unsupported. Changes are versioned rather than silently overwriting previous interpretations.

## 7. Differential trees and multi-perspective organization

A differential tree organizes progressively meaningful distinctions. Its root declares a comparison scope; children express explicit differentiating conditions, not arbitrary labels. For example, a broad reversal-like family may branch by landmark order, duration tolerance or native amplitude regime. The split criterion must remain inspectable and tied to evidence.

A proposed node record contains UTN, parent, perspective, membership rule, differentiating feature, CCC references, evidence, residuals and lifecycle state. OTHERS and unresolved cases remain first-class populations. A node may call a separate perspective tree when the current differentiating vocabulary is inadequate.

Trees are views over evidence, not exclusive ownership of observations. The same sentence can be referenced in several trees. A graph of cross-perspective references may complement the trees without turning their parent-child relations into cycles. No globally optimal tree or fixed taxonomy is assumed.

![Metric CCC and differential-tree organization](../figures/Fig-004-Metric-CCC-and-Differential-Tree-Organization.png)

*Figure 4 (planned). Native relations, candidate CCCs and differential-tree views; the diagram represents the proposed architecture, not empirical clusters.*

## 8. Node, link and trajectory intelligence

Node intelligence may include a local comparison policy, relevant landmarks, membership conditions, native evidence and known exceptions. Link intelligence may include directional similarity, a differentiating condition, permitted transfer, or a relation between triggering and impact structures. These are candidate responsibilities rather than a requirement that every node contain a trained model.

Trajectory Channels organize related trajectory observations and their variation, alternatives and evidence. They need not be represented by one average path. A channel may retain multiple branches, durations, amplitudes and unresolved outcomes. BU-03 can organize trajectory populations; BU-05 proposes trigger-to-impact associations; BU-07 independently evaluates them.

The same apparent shape may participate in different impact channels. Conversely, different shapes may support a similar functional outcome. Phenomenon similarity, functional similarity and mechanism similarity are separate hypotheses.

## 9. Two-Ways evidence and the organization boundary

Structural organization must support both positive and negative evidence. A candidate trigger family can have supporting and opposing CCC references under an explicit outcome definition and observation horizon. Outcomes unavailable at the decision cutoff cannot be used in online recognition.

| Supporting evidence | Opposing evidence | Candidate interpretation |
|---|---|---|
| Strong | Weak | Consider proposal; independent qualification required |
| Weak | Strong | Reject or revise candidate |
| Strong | Strong | Conflict; localize differentiating residuals |
| Weak | Weak | Unknown; abstain or collect evidence |

These are qualitative states, not calibrated probabilities. BU-06 owns evidence interpretation and falsification; BU-07 owns independent validation. The CCC construction algorithm must not use the final validation population to optimize membership or thresholds. Detailed Two-Ways CCC method discovery belongs to [MI-SESI-007](MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md).

## 10. Bottom-Up numerical illustration

Consider four synthetic sentences with three corresponding landmarks. For this illustration only, normalized values are obtained by subtracting the first value and dividing by the range. Native duration is retained. All observations are assumed available at the construction cutoff.

| Sentence | Native values | Duration (minutes) | Normalized values |
|---|---|---:|---|
| A | 100, 110, 105 | 10 | 0, 1, 0.5 |
| B | 200, 220, 210 | 12 | 0, 1, 0.5 |
| C | 100, 110, 102 | 10 | 0, 1, 0.2 |
| D | 100, 105, 110 | 10 | 0, 0.5, 1 |

Use mean absolute normalized value difference d_y, and d_x = min(1, absolute duration difference / 10 minutes). Set D = 0.8 d_y + 0.2 d_x. The other components are deliberately omitted in this toy perspective.

| Pair | d_y | d_x | D |
|---|---:|---:|---:|
| A–B | 0 | 0.2 | 0.0400 |
| A–C | 0.1 | 0 | 0.0800 |
| A–D | 0.3333 | 0 | 0.2667 |
| B–C | 0.1 | 0.2 | 0.1200 |
| B–D | 0.3333 | 0.2 | 0.3067 |
| C–D | 0.4333 | 0 | 0.3467 |

At a proposed threshold of 0.10, A–B and A–C are neighbors but B–C is not. Single-linkage joins A, B and C; a diameter-bounded family cannot contain all three. This illustrates why a neighborhood graph must not be mistaken for a transitive equivalence relation.

A candidate differential-tree view might separate rise-then-fall from monotonic rise, then refine the former by retracement magnitude or duration. The choice is illustrative, not learned. A and B share normalized shape but differ in duration and absolute price change. No impact outcomes were supplied, so no supporting or opposing trading CCC and no qualified method can be inferred.

## 11. Residual-driven organization and CDE

New evidence may expose a representation residual, alignment residual, metric residual, membership conflict, context residual or possible subject-intervention residual. These explanations can compete; none should be assumed from distance alone.

A proposed local evolution loop is:

```text
Observe residual -> localize affected relations / nodes
 -> propose bounded Delta (metric, membership, split, merge, perspective)
 -> check protected features and evidence lineage
 -> compare against unchanged parent on development evidence
 -> accept candidate version, reject, or retain unresolved residual
 -> independent validation where method qualification is affected
```

A Delta may alter one node without rebuilding the entire organization. However, changes to shared normalization or metric definitions can invalidate many cached relations and downstream encodings. Dependency tracking and version-aware invalidation are required. Parent versions remain recoverable. A branch is a candidate, not a new qualified method.

## 12. Encoding interface and two-phase localization

Native comparison relations are the reference substrate for BU-04. Encoding may map words, concepts, CCCs or other eligible structural objects into Euclidean space to accelerate candidate calling. The native relation record and perspective identity must survive the mapping.

Phase I retrieves approximate candidates; Phase II recomputes or verifies native relations and protected-feature constraints. Approximate search may miss relevant candidates, so recall against a native exhaustive baseline must be measured. Encoding distortion and folding residuals return to the organization layer. A low embedding distance cannot independently establish membership, confidence or qualification.

See [MI-SESI-005](MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md) for the encoding-specific design.

## 13. BU-03 algorithmic skeleton and interfaces

```text
INPUT: eligible sentences, native evidence, fixed perspective, cutoff
1. Check provenance, eligibility and evidence availability.
2. Apply admissible normalization; retain action records and residuals.
3. Construct native comparison records for eligible pairs.
4. Propose neighborhoods and candidate populations.
5. Check protected distinctions, coverage and population coherence.
6. Construct candidate CCC references and differential-tree views.
7. Retain rejected, conflicting and unassigned evidence references.
8. Publish versioned organization snapshot and residual registry.
OUTPUT: candidate structural organization, not qualified trading methods
```

| Interface | Responsibility |
|---|---|
| BU-01 / BU-02 → BU-03 | Event Sentences, evidence, granularity and cutoff |
| BU-03 → BU-04 | Native relations, perspective, CCC and node references |
| BU-03 / BU-04 → BU-05 | Candidate families and localized evidence |
| BU-06 → BU-03 | Counterexamples, conflicts and residual localization |
| BU-07 → BU-08 / BU-09 | Independent qualification evidence and evolution constraints |
| BU-09 → BU-03 | Authorized candidate structural Deltas |

LLM suggestions may seed vocabulary, differentiating features and comparison policies. They must be translated into explicit contracts and evaluated; narrative plausibility does not override native evidence.

## 14. Temporal evidence governance and scalability

Every comparison, membership decision and organization snapshot must declare its data cutoff and construction version. Fit normalization, metric weights, thresholds and trees on eligible development evidence only. Online recognition uses a frozen or explicitly updated snapshot based solely on information available at that time. Outcome labels enter retrospective learning only after their availability time.

Overlapping Event Sentences create dependent samples. Chronological partitions, purging of overlapping feature/label intervals where appropriate, and independent evaluation are necessary. A naive random split can substantially overstate performance.

An exhaustive pairwise comparison of n sentences requires n(n−1)/2 comparisons; actual cost depends on alignment and feature complexity. The small MVP should establish this native baseline before introducing blocking, sparse neighborhoods, incremental updates or encoding. Any acceleration must report missed candidates and invalidation cost, not merely speed.

## 15. Validation and falsification plan

| Experiment | Comparison | Measurements |
|---|---|---|
| E04-A | Fixed raw distance vs normalized composite | Controlled perturbation recognition, false matches, cost |
| E04-B | Single-linkage vs diameter/coverage controls | Bridge errors, coverage, unresolved population |
| E04-C | Flat retrieval vs differential-tree localization | Recall, comparisons, update cost |
| E04-D | Global vs node-specific metric policy | Held-out recognition, redundancy, complexity |
| E04-E | Full rebuild vs bounded CDE update | Consistency, affected relations, rollback, runtime |
| E04-F | Native exhaustive vs encoding-assisted calling | Recall@k, latency, distortion, native verification cost |

Use synthetic perturbations with declared ground truth first, then chronological market development and held-out evaluation. Report both recognition and downstream functional outcomes separately. Equalize data access and tune budgets; report uncertainty and repeated trials where feasible. A more complex tree or adaptive metric is not an improvement if its held-out benefit disappears after accounting for complexity and search cost.

These experiments contribute to H01–H04 and H08 in the program-level hypothesis registry. They are planned, not completed. Trading performance requires the independent protocol in SPEC-007 and MI-SESI-009.

## 16. Limitations and explicit residuals

Open questions include how to choose component scales and weights; how to preserve rare but important structures; when overlapping CCC membership is useful; how to distinguish a meaningful split from sampling noise; whether node-specific metrics transfer across regimes; how to handle incomplete observations; and how to measure the incremental contribution of structural organization beyond strong conventional baselines.

The native comparison is a declared modeling choice, not ground truth about the market. Subject identity and generating mechanism generally cannot be inferred uniquely from price similarity. Intervention-related branching requires competing explanations and independent evidence. The broader competitive problem belongs to MI-SESI-011 and the future ACMI research direction.

## 17. Related specifications, examples and relay opportunities

- [SPEC-002 — Normalization and Metric Perspective](../specs/SPEC-002-Normalization-and-Metric-Perspective.md)
- [SPEC-003 — CCC, Differential Tree and Encoding](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [EX-003 — Pattern CCC and Two-Phase Search](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md)
- [MI-SESI-006 — Triggering Pattern, Zone and Impact](MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md)
- [MI-SESI-010 — Residual-Driven Method Evolution](MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [EXT-001 — Normalization Intelligence and Sensitivity Research](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md)

Research lineage: [Structural Intelligence Framework](https://github.com/sizhet/Structural-Intelligence-Framework), [Dynamic-Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [Metric Space CCC Words Encoding and Applications](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications), and [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer). These are conceptual antecedents, not independent evidence of comparative performance.

The transferable research object is the perspective-aware organization mechanism, not a particular stock pattern. A future AI Geometrics adapter may replace temporal landmarks with spatial or stratigraphic relations while preserving evidence contracts, candidate organization and residual-driven evolution. Such transfer must be tested rather than presumed.

## Conclusion

Metric distance provides a calling relation; clustering proposes populations; CCC preserves shared structural intelligence and its evidence; differential trees organize meaningful differences. Their combined purpose is to make structural knowledge addressable and evolvable, while retaining the distinctions needed to falsify it. MI-SESI treats this organization as a growing method-learning substrate, not a finished taxonomy or a trading signal.
