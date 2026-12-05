# MI-SESI-003 — X–Y Normalization and Structural Alignment

**Series:** Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · 2026-12-05  
**Status:** Proposed research architecture; empirical validation pending  
**License:** Apache-2.0

## Abstract

Normalization is commonly treated as preprocessing. MI-SESI instead proposes that normalization may carry a substantial portion of the intelligence required for structural recognition, localization, generalization and method transfer. Choosing which differences to remove, preserve or expose determines which market Event Sentences can meaningfully participate in a common CCC and which must remain distinct. This paper separates temporal (X), amplitude (Y), and coupled X–Y transformations; introduces bounded alignment, transformation costs, protected features and explicit residuals; and proposes a simulation-based sensitivity laboratory for learning reusable normalization actions. The market application is deliberately separated from the broader future research program, Normalization Intelligence and Structural Sensitivity Analysis (NISSA). No empirical superiority or trading profitability is claimed.

**Keywords:** normalization intelligence, temporal alignment, structural equivalence, sensitivity analysis, Two-Ways CCC, differential trees, method learning, residual localization.

## 1. Research question and positioning

How much of the recognition and method-learning burden can be moved into a well-designed normalization layer before expensive structural search begins?

The working hypothesis is not that more normalization is always better. It is that selecting appropriate invariances can reduce unnecessary structural distinctions while preserving differences that determine functional outcomes. Under-normalization may generate redundant nodes, CCCs and candidate methods. Over-normalization may fold incompatible structures together and produce misleading confidence.

Normalization is therefore a candidate intelligence mechanism, not merely a numerical convenience. Its contribution must be measured against fixed and unnormalized baselines, including its computational cost and information loss. No fixed percentage of total intelligence is assumed.

This paper follows [MI-SESI-002](MI-SESI-002-Market-Event-Language-and-Representation.md) and supplies the representation-to-organization bridge for [MI-SESI-004](MI-SESI-004-Metric-Distance-and-Structural-Organization.md).

## 2. Native evidence and conditional equivalence

Let an Event Sentence S contain ordered events, native timestamps, measurements, event types, evidence references and a declared perspective. A normalization action produces:

`N(S; θ, P) → (S′, A, R)`

where S′ is a normalized view, A is the action record including parameters θ and perspective P, and R records unresolved differences, distortion and information loss. Native evidence remains immutable and addressable. A transformation need not be mathematically invertible if its original evidence is retained and its loss is declared.

Two sentences may be structurally comparable under one perspective and incompatible under another. Approximate similarity is not necessarily transitive and must not be promoted automatically into a mathematical equivalence relation. Structural similarity also does not imply equal trading value, equal generating mechanism or equal subject behavior.

## 3. X-axis normalization: temporal intelligence

| Action family | Purpose | Protected information / risk |
|---|---|---|
| Origin alignment | Compare relative event positions | Preserve actual timestamps and session context |
| Global time scaling | Compare shapes across durations | Preserve native duration and execution horizon |
| Bounded local warping | Accommodate local timing variation | Preserve order, landmarks and maximum warp |
| Landmark alignment | Align corresponding peaks, troughs or events | Reject unsupported landmark correspondence |
| Granularity conversion | Compare compatible event resolutions | Record aggregation and lost detail |
| Clock perspective | Compare clock, trading, event or volume time | Do not confuse alternative clocks with physical duration |

The initial MVP uses physical or trading time with fixed, bounded transformations. Event time and volume time are later perspectives. Alignment first establishes event-to-event correspondence, then permits numerical adjustment within corresponding events. A bounded dynamic time warping baseline may be tested, but unconstrained warping is not the default: it can erase economically significant timing differences.

A landmark requiring future observations cannot be used before its confirmation time. A partial online sentence must be aligned using only landmarks available at the decision cutoff.

## 4. Y-axis normalization: amplitude intelligence

| Action family | Intended invariance | Information that must remain accessible |
|---|---|---|
| Offset removal | Absolute level | Native price and reference level |
| Relative return | Price scale | Absolute change, currency and execution price |
| Log return | Multiplicative price movement | Native prices; valid positive-price domain |
| Amplitude scaling | Shape across amplitudes | Native range and economically relevant magnitude |
| Z-score | Location and dispersion | Mean, variance, fit interval and near-zero variance status |
| Volatility scaling | Movement relative to historical variability | Volatility estimate, regime and estimation window |
| Detrending | Background trend | Removed trend and its uncertainty |
| Local amplitude scaling | Local shape variation | Segment-specific scale and distortion |

A 0.5%, 5% and 20% movement can share a normalized shape without sharing risk, transaction-cost sensitivity or expected return. Y normalization should expose this distinction rather than suppress it. Zero denominators, missing observations and nonpositive inputs to logarithms require explicit invalid or fallback states, not silent repairs.

## 5. Coupled X–Y alignment

For affine transformations x′ = aₓ(x − x₀), y′ = aᵧ(y − y₀), with positive scale factors:

`dy′/dx′ = (aᵧ/aₓ) · dy/dx`

Consequently, independent X and Y decisions jointly alter slope. For nonlinear transformations the local derivative factors vary across the sentence; slope and acceleration must be reassessed locally.

MI-SESI proposes three logical control planes: X alignment, Y alignment and X–Y coupling. The third checks protected slope, rate, duration, acceleration, event ordering and other method-specific dynamic features. A rapid breakout and a slow drift may share normalized geometry but require different execution and impact models.

![X–Y normalization and sensitivity intelligence](../figures/Fig-003-XY-Normalization-and-Sensitivity-Intelligence.png)

*Figure 003. Proposed architecture; illustration planned for this release, not experimental evidence.*

## 6. Transformation cost and residual-aware comparison

A candidate alignment can be evaluated by the proposed objective:

`J(A,B | P) = minθ [Dshape(Nθ(A), B | P) + λ C(θ) + γ Rloss(θ)]`

subject to permitted actions, protected features and temporal evidence constraints. Dshape measures remaining structural mismatch; C measures transformation effort; Rloss measures declared loss or distortion. All terms require compatible scaling and independently selected weights. The scalar loss penalty does not replace the full residual record.

This objective is a candidate dissimilarity, not necessarily a metric: symmetry and triangle inequality are not guaranteed. Directional alignment may be useful for retrieval, but its direction must be explicit. A symmetric variant can be tested where required.

Normalization residuals include unmatched landmarks, timing distortion, amplitude distortion, missing data, protected-feature violations and unresolved mechanism differences. These residuals are distinct from later Euclidean encoding residuals.

## 7. Bottom-up numerical illustration

Consider two synthetic Event Sentences:

| Event | A: time (min) | A: price | B: time (min) | B: price |
|---|---:|---:|---:|---:|
| Start | 0 | 100 | 0 | 200 |
| Rise | 5 | 102 | 10 | 204 |
| Pullback | 10 | 101 | 20 | 202 |
| Breakout | 15 | 104 | 30 | 208 |

Use relative time u = t/T and relative price r = (p − p₀)/p₀. Both sentences yield u = [0, 1/3, 2/3, 1] and r = [0, .02, .01, .04]. Their normalized shape mismatch is zero under this representation.

However, A rises 4% in 15 minutes and B rises 4% in 30 minutes. Their average native relative rates are approximately 0.267 and 0.133 percentage points per minute. A method requiring completion within 20 minutes accepts A but not B. This difference must survive normalization as a protected feature or explicit residual.

The example is retrospective: T is known only when the sentence ends. At an earlier decision cutoff, use elapsed time, a fixed reference horizon or an independently fitted duration hypothesis; never substitute the eventual duration. This illustration demonstrates a representational distinction, not a profitable pattern.

## 8. Normalization policies at node and CCC levels

A global fixed policy is a useful starting point, not a permanent constraint. A parent differential-tree node may supply an inherited normalization policy; a child may propose a bounded Delta when evidence reveals a localized mismatch. CCC-specific policies may protect different features, for example duration in one family and relative amplitude in another.

The proposed co-evolution loop is:

1. Apply a versioned baseline policy and organize candidate structures.
2. Localize supporting and opposing evidence and normalization residuals.
3. Propose a limited policy Delta or candidate branch.
4. Recompute affected structures without silently rewriting historical evidence.
5. Independently validate the changed policy and downstream method.
6. Retain, reject, suspend or branch the policy with provenance.

CCC and normalization must not be allowed to fit each other indefinitely on the same evidence. Use finite search budgets, frozen evaluation sets and independent qualification. A candidate branch inherits no automatic qualification from its parent.

## 9. Two-Ways CCC and normalization falsification

Supporting evidence includes transformations that preserve declared structural and functional features within a perspective. Opposing evidence includes superficially similar structures that violate protected features or fail the intended functional test. Conflict and unknown states remain explicit; absence of opposition is not positive evidence.

The normalization layer should distinguish representation-level tests from trading-method tests. Synthetic perturbations can establish whether a transformation preserves a designed structure; only appropriately isolated market evidence can evaluate the corresponding trading hypothesis. Two-Ways CCC supplies an evidence organization mechanism, not a substitute for independent validation.

## 10. X–Y Normalization and Structural Intelligence Laboratory (XYNSI)

The proposed laboratory isolates normalization from the complexity of the complete trading system. Its first stage uses synthetic trends, reversals, oscillations, double bottoms, breakouts and shock-recovery trajectories with declared structural properties.

| Experiment | Controlled variation | Measurement |
|---|---|---|
| N01 | X origin and global scale | Recognition stability and duration retention |
| N02 | Local timing and landmark displacement | Alignment error and false merging |
| N03 | Y offset and amplitude | Shape recognition and magnitude retention |
| N04 | Joint X–Y scaling | Slope/rate preservation |
| N05 | Noise, sampling and missing events | Robustness and unknown-state handling |
| N06 | Event insertion, deletion and reordering | Detection of structural change |
| N07 | Combined perturbations | Interaction effects and robust operating regions |
| N08 | Same shape, different mechanism | Dangerous folding and residual retention |

Positive perturbations preserve explicitly declared properties; negative perturbations alter at least one protected property. These labels are experimental design choices, not universal market truths. Begin with one-factor sweeps, then factorial combinations and seeded Monte Carlo trials. Global sensitivity analysis may follow when the parameter space warrants it.

Report sensitivity surfaces, false merge/split rates, candidate recall, transformation cost, residual distributions and robust parameter regions rather than a single fragile optimum. Separate calibration and evaluation seeds and report uncertainty across repeated trials.

## 11. Reusable normalization action library

| Candidate ID | Action |
|---|---|
| NA-001 | Origin Alignment |
| NA-002 | Global X Scaling |
| NA-003 | Landmark Alignment |
| NA-004 | Bounded Local Warping |
| NA-005 | Relative Y Scaling |
| NA-006 | Volatility Scaling |
| NA-007 | Local Slope Preservation |
| NA-008 | Multi-Perspective Normalization |
| NA-009 | Residual-Preserving Normalization |
| NA-010 | Joint X–Y Normalization |

These are proposed library identifiers, not registered or validated methods. Each action should have a UTN, version, applicable object types, preconditions, parameters, protected features, permitted distortion, cost model, supporting/opposing evidence, sensitivity map, robust region, known residuals and lifecycle state.

Actions may be composed into Calling Paths. Their order matters: detrending followed by amplitude scaling need not equal the reverse order. Method learning may discover action selection, ordering, compatibility and stopping criteria. Composition must preserve provenance and accumulate loss records.

## 12. Measuring the intelligence contribution

Use a factorial comparison with a common evidence population and evaluation protocol:

| Group | Normalization | Downstream recognition |
|---|---|---|
| A | None | Simple baseline |
| B | Fixed conventional | Simple baseline |
| C | Learned SI policy | Simple baseline |
| D | Fixed conventional | More complex recognizer |
| E | Learned SI policy | More complex recognizer |
| F | None | More complex recognizer |

Compare recognition quality, false merges and splits, redundant nodes, candidate search cost, native verification recall, erroneous branches, transfer and total computation including policy learning. The complete design permits estimation of normalization and recognizer effects and their interaction. Report uncertainty and resource-matched comparisons; C outperforming D would support, but not prove generally, the front-loaded intelligence hypothesis.

For market evaluation, add net execution outcomes, risk, turnover and stability across chronological regimes. Do not infer trading performance from synthetic shape accuracy.

## 13. Temporal evidence and competitive safeguards

Every action record must identify its fitting interval, observation availability cutoff, version and evidence references. Fit parameters only on permitted historical data; apply frozen policies during independent evaluation. Use chronological splits, purge overlapping label windows and apply an appropriate embargo where dependencies require it. A normalization window must not contain future observations relative to its decision time.

Subject intervention adds another risk: similar normalized patterns may be generated by different participants, mechanisms or competitive conditions. Preserve native duration, amplitude, volume and available context rather than forcing a common explanation. An anomaly may motivate intervention hypotheses, not prove actor identity or intent. Where evidence supports a localized difference, propose a candidate method branch and validate independently; otherwise retain uncertainty or abstain.

## 14. Integration with the nine Brain Units

BU-01 and BU-02 provide native events and sentences. BU-03 owns the normalization and structural organization interface in the MVP. BU-04 consumes normalized structures for candidate calling while retaining native verification. BU-05 proposes methods and their policies; BU-06 organizes supporting and opposing evidence; BU-07 independently validates; BU-08 registers qualified policy versions and method associations; BU-09 proposes bounded evolution and transfer.

LLM intelligence may suggest actions, protected features and experiments, but cannot bypass qualification. Normalization precedes native structural comparison and optional Euclidean encoding; encoding is a separate mapping with separate residuals. Feedback can revise either layer without conflating them.

## 15. MVP scope and acceptance conditions

MVP-0 uses one price line, one granularity, fixed origin/relative-price normalization and a simple metric. MVP-1 adds bounded alignment and structural comparison. MVP-2 introduces limited policy proposals and independent qualification. MVP-3 examines interaction with encoding. MVP-4 extends to multi-granularity, companion information and competitive evidence.

Minimum conformance requires reproducible transformations, immutable native references, declared parameters and cutoff, protected-feature checks, explicit invalid/unknown states and no future leakage. Performance acceptance thresholds must be specified before evaluation in the relevant experiment; no numerical superiority threshold is asserted here.

## 16. Explicit residuals and future NISSA relay

Open questions include the measurable share of recognition burden carried by normalization; policy selection across nodes; cost calibration; robust alignment under sparse evidence; coupled nonlinear transformations; and transfer across domains. Weather trajectories, robotic motion, geological spatial structures and musical sequences offer candidate comparative laboratories, but their invariances and physical constraints differ.

NISSA — *Normalization Intelligence and Structural Sensitivity Analysis* — is proposed as a future independent research repository. Its scope includes general action learning, sensitivity methods, normalization composition and cross-domain transfer. MI-SESI retains only market-specific requirements, interfaces and initial experiments. No independent NISSA release or DOI is asserted.

## 17. Related assets and conclusion

- [SPEC-002 — Normalization and Metric Perspective](../specs/SPEC-002-Normalization-and-Metric-Perspective.md)
- [EX-002 — XY Normalization and Sensitivity Lab](../examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md)
- [EXT-001 — Normalization Intelligence and Sensitivity Research](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md)
- [MI-SESI-005 — CCC Encoding and Two-Phase Localization](MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md)
- [MI-SESI-011 — Subject Intervention and Competitive Intelligence](MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) — especially H02.

These relative links follow the planned v0.1.0 repository structure and may remain unresolved until the corresponding assets are generated.

CCC research concerns how different objects can participate in shared structural intelligence. Normalization Intelligence concerns how those objects become eligible for such participation, which differences may be tolerated, and where that eligibility ends. Its proposed value is not the elimination of differences, but the intelligent selection of differences to eliminate, preserve or investigate.

The central claim remains falsifiable: a learned normalization layer may reduce downstream recognition and method-discovery burden without sacrificing relevant functional distinctions. The laboratory and independent validation program are intended to determine whether, when and at what cost this claim holds.
