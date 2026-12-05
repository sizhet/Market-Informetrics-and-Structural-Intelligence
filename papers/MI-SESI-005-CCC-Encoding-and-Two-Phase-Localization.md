# MI-SESI-005 — CCC Encoding and Two-Phase Localization

**Series:** Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · 2026-12-05  
**Status:** Proposed research architecture; empirical validation pending  
**License:** Apache-2.0

## Abstract

MI-SESI proposes a two-phase localization architecture for retrieving market Event Sentences, CCC populations and structural method candidates. The first phase uses Euclidean encoding of declared native comparison relations to call promising candidates efficiently. The second phase returns to native evidence, bounded alignment, protected structural features and applicable evidence contracts to verify those candidates. Encoding is an auxiliary organizational plane, not a replacement for the native information space. Distortion, folding, missed calls and stale representations become explicit residuals that can drive local node, link and encoding-policy evolution. This paper defines the BU-04 architecture, a reproducible numerical illustration and a staged validation program. No retrieval advantage or trading profitability is asserted without experimental evidence.

**Keywords:** CCC encoding, Euclidean embedding, native metric space, two-phase localization, Node Intelligence, Link Intelligence, folding, encoding residual, method learning.

## 1. Research question and scope

How can a growing population of market structures be called efficiently without sacrificing the native distinctions needed for falsification and method qualification?

[MI-SESI-002](MI-SESI-002-Market-Event-Language-and-Representation.md) defines Event Sentences; [MI-SESI-003](MI-SESI-003-XY-Normalization-and-Structural-Alignment.md) defines normalization; [MI-SESI-004](MI-SESI-004-Metric-Distance-and-Structural-Organization.md) defines native comparison and structural organization. This paper owns BU-04 Encoding and Localization. It produces candidate calls, verified native matches, evidence references and localization residuals. It neither qualifies trading methods nor authorizes execution.

The conceptual antecedent is Metric Space CCC Words Encoding and Applications (MSCWEA). Here, the encoding object may be a CCC, concept, event word, Event Sentence, trajectory-channel descriptor or differential-tree node. Each object type requires a declared comparison contract. A heterogeneous collection must not be embedded as if every pairwise relation had the same meaning.

## 2. Native space and auxiliary Euclidean plane

The native space contains versioned objects, original observations, comparison records, CCC membership, differential-tree views and evidence references. A perspective P determines eligible relations, normalization policies, units, protected differences and missingness rules.

For eligible pairs, let d_P(i,j) denote native dissimilarity. An encoder maps object i to z_i in R^k. Euclidean distance between z_i and z_j approximates selected native relations, rather than necessarily reproducing them.

A general dissimilarity may be asymmetric, incomplete or non-Euclidean. A single symmetric Euclidean embedding cannot exactly preserve arbitrary directional relations. The MVP uses a declared symmetric subset for encoding; directional comparisons remain native. Later experiments may use separate query and target encoders or multiple perspective-specific spaces, with explicit validation of their retrieval semantics.

![Proposed encoding and two-phase localization architecture](../figures/Fig-005-Encoding-and-Two-Phase-Localization.png)

*Figure 005. Auxiliary encoding calls candidates; native verification determines structural eligibility. Feedback from both phases drives encoding evolution. Planned illustration.*

## 3. Encoding targets and identity

| Target | Candidate calling purpose | Native information retained |
|---|---|---|
| Event word or concept | Vocabulary and event-type retrieval | Definition, type, version and examples |
| Event Sentence | Similar sequence retrieval | Original time series, event boundaries and alignment |
| CCC | Population-level localization | Members, evidence, coverage and protected distinctions |
| Differential-tree node | Coarse-to-fine calling | Parent/child relations and local comparison policy |
| Trajectory channel | Candidate impact or trajectory retrieval | Time horizon, dispersion, branching and evidence |

An encoded vector is not the identity of an object. UTN-based identifiers, versions and native references remain authoritative. A CCC representative may be a medoid, several prototypes or a learned descriptor; none is assumed to preserve all member-level distinctions. Rare branches may require separate representatives. A trajectory channel containing future outcomes must never be used as an online query feature before those outcomes become available.

## 4. Candidate encoding objective

A simple initial experiment uses weighted stress minimization over eligible pairs E:

$$L(Z)=\frac{\sum_{(i,j)\in E}w_{ij}(\|z_i-z_j\|_2-d_P(i,j))^2}{\sum_{(i,j)\in E}w_{ij}}.$$

Weights are nonnegative and their sum is positive. They may prioritize reliable relations, local neighborhoods or rare structural distinctions. Missing relations are excluded, not replaced by zero. A perspective-specific scale must be fixed using development data.

Classical multidimensional scaling is a useful baseline for complete symmetric dissimilarity matrices; weighted stress optimization can address sparse observations. Negative eigenvalues in the classical centered Gram matrix can indicate non-Euclidean structure. A low-dimensional approximation introduces additional distortion even for Euclidean data. Learned encoders and landmark-based out-of-sample mappings are later candidates, not mandatory components.

Global stress alone is insufficient: an embedding can have small average error while losing critical neighbors. Evaluate local recall, protected-feature collisions and long-tail coverage separately. Select dimension, weights and regularization on development data only.

## 5. Phase I — Euclidean-assisted calling

Phase I transforms a query under its declared perspective and calls a bounded candidate set. The query encoder must support out-of-sample mapping without using future observations or refitting on held-out labels. If the query is outside the supported domain, return an explicit unsupported status or invoke native fallback.

Candidate generation may combine nearest-neighbor search, CCC prototypes, differential-tree branches and multiple authorized perspectives. A simple exact vector scan is the initial baseline; approximate nearest-neighbor indexing is introduced only after its additional recall loss can be measured.

A candidate budget K controls verification cost. The system may expand K or call an alternative branch when coverage is insufficient. No fixed K guarantees retrieval of all native matches. A missing Phase I candidate cannot be recovered by Phase II unless a separate fallback or audit calls it.

## 6. Phase II — native verification

Each called candidate is resolved to its native object and evaluated using the versioned comparison contract from MI-SESI-004. Verification includes admissible alignment, component distances, protected-feature checks, evidence coverage and temporal availability.

```text
Verify(query, candidate, perspective, cutoff) ->
    ACCEPTED | REJECTED | CONFLICT | UNKNOWN | NOT_COMPARABLE,
    native_comparison_record, evidence_refs, residuals
```

ACCEPTED means that the candidate meets the declared structural calling criteria. It does not establish common generating mechanism, positive expected return or qualified method status. Supporting and opposing evidence for a proposed trading method belong to BU-06; independent execution validation belongs to BU-07.

When a candidate fails, retain the reason. When no candidate passes, distinguish an empty native neighborhood from insufficient search coverage. The latter may require budget expansion, another perspective or an exhaustive native audit.

## 7. Distortion, folding and missed calls

For a known eligible pair define signed encoding residual:

$$r_{ij}=\|z_i-z_j\|_2-d_P(i,j).$$

A negative residual indicates compression relative to the native relation; a positive residual indicates expansion. A large negative residual can cause a false neighbor or folding. A large positive residual can cause a missed call. Neither sign alone proves an operational error: relevance depends on thresholds, rank, protected features and the calling task.

| Residual | Detection | Candidate response |
|---|---|---|
| False neighbor | Native rejection after a vector call | Refine local descriptor or add a protected-feature gate |
| Missed native neighbor | Native audit or known synthetic truth | Expand budget, revise encoder or add a calling path |
| Prototype folding | Incompatible CCC members share a representative | Add prototypes or investigate a structural branch |
| Perspective conflict | Different views give incompatible rankings | Retain separate views and investigate the conflict |
| Stale encoding | Native version differs from indexed version | Invalidate or refresh affected representations |
| Unsupported query | Insufficient mapping coverage | Abstain or use native comparison |

A residual can originate in the encoder, native comparison, normalization, data quality or population definition. Localize its source before changing the system. Encoding disagreement is not automatically evidence that a CCC should split.

## 8. Node Intelligence and Link Intelligence

Node Intelligence carries local information about object type, representative vectors, supported perspectives, native evidence, coverage, confidence in the mapping, and valid calling policies. A node can decide whether to use a coarse representative, descend to children or request native verification.

Link Intelligence carries information about pairwise relations: native dissimilarity, direction, component evidence, embedding approximation, residual and version. A link can express that two nodes are close in shape but distant in functional relevance, or that a relation is supported only under a specific normalization policy.

This division distributes intelligence across vectors, nodes, links and native verification. It avoids requiring the vector alone to encode every relevant non-phenomenal, directional or multi-perspective relation. Node and link policies are candidate learnable methods; their utility and cost must be tested. No biological equivalence is claimed.

## 9. Bottom-Up numerical illustration

Consider a synthetic query Q and four candidate Event Sentences. Assume all are comparable under one frozen perspective, with a native acceptance threshold of 0.30 and no additional protected-feature violation. The coordinates below are illustrative encoder outputs, not fitted results.

| Object | One-dimensional coordinate | Euclidean distance to Q | Native dissimilarity to Q | Residual | Native eligibility |
|---|---:|---:|---:|---:|---|
| Q | 0.00 | 0.00 | 0.00 | 0.00 | Query |
| A | 0.10 | 0.10 | 0.80 | -0.70 | Reject |
| B | 0.20 | 0.20 | 0.20 | 0.00 | Accept |
| C | 0.45 | 0.45 | 0.25 | +0.20 | Accept |
| D | 0.90 | 0.90 | 0.90 | 0.00 | Reject |

With K=2, Phase I calls A and B. Phase II rejects A and accepts B. The exhaustive native reference set is {B,C}; therefore candidate recall is 1/2, candidate precision is 1/2, and verified precision is 1/1. Verified recall remains 1/2. Verification removed the false positive but did not recover C.

With K=3, C is also called and accepted. Candidate recall becomes 2/2, candidate precision 2/3, and verified precision and recall both become 1. Verification cost increases from two to three native comparisons, versus four for exhaustive retrieval. These counts exclude encoder construction, query mapping and index overhead.

The mean absolute query-pair residual is (0.70+0+0.20+0)/4 = 0.225. The example shows why average distortion, retrieval recall and verification precision must be reported together. It does not demonstrate real-market performance or establish an optimal K.

## 10. Multi-perspective and differential-tree calling

A single Event Sentence can be represented under shape, duration, volatility or event-relation perspectives. The MVP keeps separate perspective identifiers and compares candidates only under compatible contracts. Multi-perspective calling may union candidate sets, intersect them when all views are required, or use a versioned routing policy. Scores from distinct spaces must not be averaged without calibration.

Differential-tree nodes may provide coarse calls followed by local search. A parent representative does not necessarily bound every child distance. Pruning based on triangle inequality requires a valid metric and a proven bound; otherwise it is heuristic and must be audited for missed branches. OTHERS and rare nodes remain eligible for explicit exploration rather than being discarded as inconvenient residuals.

## 11. Residual-driven encoding evolution

A candidate CDE loop is:

```text
Observe residual -> localize affected node/link/perspective
 -> propose bounded Delta -> evaluate against frozen baseline
 -> accept, reject, branch or rollback -> publish versioned snapshot
```

Candidate Deltas include adding a landmark, changing local weights, increasing dimension, adding a prototype, creating a separate perspective or changing a calling budget. Structural changes to CCC membership require BU-03 review; method qualification changes require independent evidence. The original encoding snapshot remains available for reproducibility and rollback.

Incremental updates may be cheaper than rebuilding the entire space, but can introduce drift and inconsistent neighborhoods. New nodes should be mapped against a fixed reference where feasible. A global re-embedding requires coordinated index replacement; vectors from incompatible coordinate versions must not be compared. Cross-BU alignment and reversible merging are later research opportunities, not initial requirements.

## 12. Encoding as a learnable method

The encoding policy itself can be represented as a candidate Method SOS: UTN, target type, perspective, training cutoff, algorithm, dimension, landmarks, objective, query mapping, index configuration, calling budget, fallback policy, validation record, residuals and lifecycle state.

DGML-IFL can organize experiments that discover which encoding and calling methods work for which structural populations. A successful method may be transferred to another population through IBMT, subject to compatibility and independent validation. A failed transfer becomes evidence rather than a silent parameter adjustment.

LLMs may propose descriptors, alternative perspectives and residual explanations. They do not replace native comparison or confer qualification. An LLM embedding can be tested as a baseline or auxiliary view, with explicit provenance and temporal constraints.

## 13. BU-04 algorithmic skeleton and interfaces

```text
INPUT: query, cutoff, perspective, native snapshot, encoding snapshot
1. Check type, version, temporal eligibility and mapping coverage.
2. Map query using the frozen encoder or choose native fallback.
3. Call candidate IDs under declared budget and routing policy.
4. Resolve candidate IDs to native evidence and comparison contracts.
5. Verify candidates; retain rejected, conflicting and unknown records.
6. Expand or audit calls according to the declared coverage policy.
7. Return verified matches, candidate trace and localization residuals.
OUTPUT: localization evidence, not qualified trading methods
```

| Interface | Responsibility |
|---|---|
| BU-03 → BU-04 | Native relations, CCC/node IDs, perspective and snapshot |
| BU-04 → BU-05 | Verified structural candidates and evidence trace |
| BU-04 → BU-06 | Rejected calls, conflicts and uncertainty for investigation |
| BU-06 / BU-07 → BU-09 | Falsification and independent validation evidence |
| BU-09 → BU-04 | Authorized candidate encoding Deltas and rollback policy |

Every call record includes query ID, cutoff, perspective version, native and encoder versions, candidate budget, candidate ranks, native decisions, fallback status and evidence references. The index is a derived artifact; the native store remains the authoritative evidence source.

## 14. Temporal governance and computational boundaries

Fit encoders, landmarks, normalizers, CCCs and routing policies on information available at the declared construction cutoff. Historical evaluation must reconstruct the eligible snapshot at each decision time. Future impact labels may support retrospective method learning only after they mature; they must not enter online query construction. Purge overlapping feature/label intervals where necessary and use chronological independent evaluation.

For n vectors of dimension k, an exact vector scan costs O(nk) arithmetic operations, excluding query mapping and verification. Exhaustive native retrieval requires n native comparisons; constructing a complete native pairwise relation matrix requires n(n−1)/2 comparisons for symmetric relations. Encoding construction can dominate savings for small or rapidly changing populations. Report construction, storage, update, query and verification costs, and amortize them over a declared workload. Approximate indexes introduce additional accuracy and maintenance trade-offs.

## 15. Validation and falsification plan

| Experiment | Comparison | Measurements |
|---|---|---|
| E05-A | Exhaustive native vs exact vector calling plus verification | Recall, precision, end-to-end latency and cost |
| E05-B | Dimensions and embedding objectives | Stress, local rank preservation, protected-feature collisions |
| E05-C | Exact vector scan vs approximate index | Incremental index recall loss, memory, latency |
| E05-D | Single vs multi-prototype CCC representation | Rare-member recall, folding and storage |
| E05-E | Single vs multiple perspectives and tree routing | Coverage, conflict, candidate budget and missed branches |
| E05-F | Full rebuild vs incremental CDE update | Drift, consistency, update cost and rollback |
| E05-G | Fixed vs learned calling policy | Held-out recall-cost frontier and transfer stability |

Start with synthetic perturbations and a small exhaustive native reference. Then use chronological market development and held-out datasets. For each query define the native eligible set using a frozen contract. Report candidate recall and verified recall separately; if the reference set is empty, report empty-query behavior separately rather than silently assigning perfect recall. Include per-family and long-tail metrics, uncertainty, fallback frequency and failed queries.

H04 (encoding-assisted localization efficiency) is supported only if the proposed system improves a predeclared recall-cost trade-off relative to credible native baselines. If it misses important structures, fails to amortize construction cost or provides no held-out improvement, reject or restrict the encoding policy. Downstream method qualification and trading outcomes are separate evaluations under SPEC-007.

## 16. Limitations and explicit residuals

Open research questions include the appropriate dimensionality for heterogeneous structures; out-of-sample mapping under regime change; directional and incomplete relation encoding; preservation of rare branches; local versus global objectives; reliable routing between perspectives; and the incremental cost of preserving native evidence. Native comparison itself is a modeling contract, not absolute market truth.

Encoding cannot uniquely infer a market participant or generating mechanism from price shape. Normalization may already have removed important distinctions; a faithful encoding of that normalized space cannot restore them without native evidence. Subject-aware protected features and intervention residuals belong to MI-SESI-011 and future ACMI research.

The MVP should first establish native retrieval, then introduce encoding as an optional acceleration. A negative result is useful evidence for selecting the appropriate calling method.

## 17. Related specifications, examples and relay opportunities

- [SPEC-003 — CCC, Differential Tree and Encoding](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [EX-003 — Pattern CCC and Two-Phase Search](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md)
- [MI-SESI-006 — Triggering Pattern, Zone and Impact](MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md)
- [MI-SESI-010 — Residual-Driven Method Evolution](MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [EXT-006 — Cross-Domain Relay to AI Geometrics](../extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md)

Conceptual lineage: [Metric Space CCC Words Encoding and Applications](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications), [Dynamic-Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), and [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer). These are research antecedents, not empirical validation of MI-SESI. The related CICWE research direction motivates the division of encoding responsibilities among node and link intelligence.

A future AI Geometrics adapter may use spatial or stratigraphic structural relations in place of temporal market relations. The transferable object is the two-phase calling and verification contract, not the market-specific embedding or distance thresholds. Related planned files and figures are linked according to the v0.1.0 repository structure.

## Conclusion

Euclidean encoding should accelerate the calling of structural intelligence, not replace the evidence that defines it. Native verification protects against false neighbors; coverage audits expose missed calls; residual-driven evolution turns both into opportunities for method learning. MI-SESI therefore treats encoding as a growing, perspective-aware organizational plane whose value must be demonstrated against native retrieval under explicit accuracy, cost and temporal constraints.
