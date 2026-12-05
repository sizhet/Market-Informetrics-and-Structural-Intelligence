# EXT-001 — Normalization Intelligence and Sensitivity Research

**Series:** Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · December 2026  
**Status:** Research extension and prospective independent DOI seed; hypotheses pending independent validation  
**License:** Apache-2.0

## Abstract

Normalization determines which differences a recognition system treats as irrelevant, which differences it retains, and which differences it exposes for further investigation. This extension proposes that normalization may carry a substantial share of structural recognition, localization, generalization and method-transfer intelligence. Rather than treating normalization as a fixed preprocessing recipe, we investigate it as a family of callable, composable, independently testable and evolving methods. Controlled perturbation, Two-Ways CCC, structural sensitivity analysis and constrained delta evolution provide a proposed learning loop. Market Informetrics supplies the first temporal laboratory; weather forecasting, robotics and geological exploration motivate broader transfer. The proposed independent research program is **Normalization Intelligence and Structural Sensitivity Analysis (NISSA)**. Neither a universal normalization policy nor a numerical share of intelligence is asserted.

**Keywords:** normalization intelligence, structural sensitivity, conditional equivalence, protected features, action learning, Two-Ways CCC, CDE, method transfer.

## 1. Research positioning and boundary

[MI-SESI-003](../papers/MI-SESI-003-XY-Normalization-and-Structural-Alignment.md) establishes the market-specific principles. [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md) defines the candidate engineering contract. [EX-002](../examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md) provides a deterministic synthetic laboratory. This extension asks a different question: how can a system discover, measure, qualify and reuse normalization methods themselves?

The market implementation remains a service of BU-03, not a tenth Brain Unit. NISSA is a proposed independent research repository, not a published or implemented dependency of MI-SESI. Its purpose is to investigate general principles and reusable laboratory methods without enlarging the graduation project beyond its practical scope.

The central conjecture is that a simpler recognition algorithm supplied with a well-qualified normalization policy may sometimes outperform a more expensive recognition algorithm supplied with a poorly chosen representation. This is a falsifiable resource-performance hypothesis, not an argument that normalization replaces reasoning, evidence, or domain knowledge.

## 2. Normalization as a decision about differences

Every normalization embodies a decision about the relevance of a difference. Translating a trajectory removes an origin distinction; scaling its time axis removes a duration distinction from its shape representation; scaling its amplitude removes a magnitude distinction. These decisions are useful only relative to a purpose.

Distinguish three kinds of comparison:

- **Geometric comparability:** can two objects be aligned in a declared representation?
- **Structural comparability:** do they preserve the relations and landmarks required by a perspective?
- **Functional comparability:** can a method be transferred between them without violating its operating constraints?

The third cannot be inferred from the first two alone. Two geometrically identical market movements may have different liquidity, cost or generating mechanisms. Two identical robot paths may have different actuator feasibility. Approximate similarity need not be transitive; a CCC construction policy must therefore be explicit.

Under-normalization fragments reusable intelligence into redundant nodes, CCCs and methods. Over-normalization folds distinctions that matter into apparently homogeneous structures. Both failure modes generate residuals. The research objective is not maximal invariance, but qualified invariance under an explicit perspective.

## 3. Three coupled control planes

| Plane | Candidate actions | Protected distinctions |
|---|---|---|
| X | Origin alignment, global time scaling, landmark alignment, bounded local warping, granularity conversion, alternative clocks | Order, native duration, session boundaries, landmark availability |
| Y | Offset, relative/log return, amplitude scaling, Z-score, volatility scaling, detrending, local scaling | Native magnitude, units, risk, reference level, fit interval |
| XY | Joint alignment, slope constraints, rate and acceleration checks, dynamic feasibility | Coupled temporal-amplitude relations, execution horizon, physical constraints |

For positive affine scales, x′ = aₓ(x − x₀), y′ = aᵧ(y − y₀), the transformed slope is (aᵧ/aₓ) times the native slope. Thus a valid X action and a valid Y action do not necessarily form a valid XY action. For nonlinear time mappings, local derivatives and acceleration must be checked rather than assuming a global scale factor.

Event correspondence precedes within-event numerical alignment. A warping algorithm must not invent correspondence between semantically incompatible events. Clock time, trading time, event time and volume time are alternative perspectives, not interchangeable measurements. Physical duration remains available to execution and validation.

![X–Y normalization and sensitivity intelligence](../figures/Fig-003-XY-Normalization-and-Sensitivity-Intelligence.png)

*Figure 003 (planned release illustration): the three planes and the proposed sensitivity feedback loop.*

## 4. Action records, costs and residuals

Use the SPEC-002 contract N(S; θ, P) → (S′, A, R): native sentence S, policy perspective P, transformed view S′, action record A and explicit residuals R. The native object remains immutable. A noninvertible transformation is acceptable only when its information loss is declared and native evidence remains callable.

A candidate comparison objective is:

`J(A,B | P) = minθ [Dshape(Nθ(A), B | P) + λ C(θ) + γ Rloss(θ)]`

subject to admissibility, correspondence, protected-feature and temporal constraints. The cost term can include computational work, number of actions, displacement of landmarks and policy complexity, with units and scaling explicitly declared. The loss term is a diagnostic scalar, not a substitute for the residual record. Hard constraint violations cannot be compensated by a low objective value. Directional dissimilarity is not automatically a mathematical metric.

Retain at least four residual classes: alignment mismatch, removed or distorted information, protected-feature failure, and unresolved functional or mechanism difference. Missing evidence and budget exhaustion are separate unknown states. Normalization residuals arise before encoding; encoding residuals measure the subsequent mapping of native relations. Their interaction can be studied, but they must not be conflated.

## 5. XYNSI Laboratory: controlled perturbation

The proposed X–Y Normalization and Structural Intelligence Laboratory (XYNSI Lab) starts with small, interpretable synthetic trajectories: trends, reversals, double bottoms, oscillations, breakouts and shock-recovery sequences. Each generator records a latent construction recipe and an independently specified task label.

| Perturbation family | Examples | Research question |
|---|---|---|
| X | Origin shift, global scaling, bounded local warp | Which temporal differences are tolerable? |
| Y | Offset, scale, local amplitude, background drift | Which amplitude distinctions are essential? |
| Sampling | Missing points, jitter, granularity changes | Does the policy preserve evidence adequacy? |
| Event structure | Insertion, deletion, order swap, landmark mutation | Does the policy incorrectly fold different structures? |
| Context | Regime change, cost change, subject behavior | Does geometric invariance survive functional change? |

Construct supporting perturbations that preserve the declared target and opposing perturbations that change it. The generator label must not simply repeat the policy's acceptance predicate. Include ambiguous cases where the correct response is UNKNOWN. Use separate generator families and parameter ranges for discovery and protected evaluation; keep random seeds, generator versions and all rejected cases.

Begin with one-factor sweeps for interpretability, then factorial XY interactions, then randomized multi-factor stress tests. For continuous domains, use space-filling designs and global sensitivity estimates with uncertainty; do not extrapolate a finite grid into a continuous guarantee. Near boundaries, increase sampling density under a predeclared budget. Keep an untouched challenge population for the resulting policy.

## 6. Existing bottom-up evidence and its limitations

EX-002 uses 1,296 deterministic synthetic cases. Its recorded core results are reproduced here for research continuity, not as a new experiment:

| Policy | TP | FP | TN | FN |
|---|---:|---:|---:|---:|
| P0 — Fixed reference | 28 | 114 | 1074 | 80 |
| P1 — XY relative | 108 | 892 | 296 | 0 |
| P2 — Shape scaling | 108 | 276 | 912 | 0 |
| P3 — Protected XY | 108 | 0 | 1188 | 0 |

At zero warp and mutation, P3 accepts nine of 36 XY grid cells: both scaling factors belong to {0.75, 1, 1.25}. Its native constraints include duration [10,20], net return [0.03,0.05] and rise–fall–rise sign preservation. These constraints are closely related to the generator's task label. The perfect synthetic classification is therefore a contract demonstration, not independent evidence of superiority. A common distance threshold across differently scaled representations is also not a calibrated comparison.

The next experiment must separate generator design, policy development, threshold calibration and challenge evaluation. Use a second generator with different noise, landmark and outcome mechanisms. In market data, use chronological partitions and SPEC-007 evidence protection. Do not tune on the protected results and then report the same results as independent evidence.

## 7. Robust Normalization Action Region

Define a candidate region R(P) in action-parameter space for a declared population, perspective and budget. A region is admissible only when protected constraints hold, false acceptance and false rejection satisfy predeclared limits, coverage is sufficient, and computational cost is within budget. For statistical claims, use uncertainty bounds rather than point estimates alone.

Report the region as sampled cells or a fitted boundary with its validation status. Distinguish a point optimum from a stable neighborhood. A region may be disconnected; forcing a rectangular interval can hide interactions. Report boundary counterexamples and unknown regions explicitly. A policy should abstain outside its qualified scope, not silently extrapolate.

A useful sensitivity record contains parameter units, perturbation range, sample dependence, response metric, local changes, interaction estimates, protected-feature failures, uncertainty, cost and evidence references. Sensitivity to an action is not necessarily causal sensitivity of the underlying market.

## 8. Normalization Action Library and composition

The initial candidate library follows SPEC-002:

| Code | Action family |
|---|---|
| NA-001 | Origin alignment |
| NA-002 | Global X scaling |
| NA-003 | Landmark alignment |
| NA-004 | Bounded local warping |
| NA-005 | Relative Y scaling |
| NA-006 | Volatility scaling |
| NA-007 | Local slope preservation |
| NA-008 | Multi-perspective normalization |
| NA-009 | Residual-preserving normalization |
| NA-010 | Joint XY normalization |

These are families, not claims of qualification. A method record uses UTN, immutable version, input/output contracts, action parameters, preconditions, protected features, cost and loss rules, evidence, residuals, fit cutoff and lifecycle. A research extension can attach sensitivity maps, robust-region references, composition constraints and transfer evidence without changing the normative SPEC-002 schema.

A Calling Path is itself a candidate method: origin alignment followed by scaling may differ from scaling followed by origin alignment; local warping may invalidate a previously established slope constraint. Check intermediate states and the final composite. Learn action selection, order, stopping and fallback separately. Bound the path length and transformation budget; preserve rejected paths for reuse in falsification.

## 9. CCC-local policy learning and CDE

A global policy is a useful MVP baseline. Later, a Differential Tree node or CCC may reference a scoped policy inherited from its parent. A child can propose a bounded delta when residuals concentrate in a particular subpopulation. The parent remains immutable. An exception is not automatically a new CCC; a policy change is not automatically a structural split.

Proposed learning loop:

```text
freeze native evidence, perspective and baseline policy
collect supporting, opposing and unresolved comparisons
localize recurrent residuals by feature, node and action
propose a bounded action or Calling Path delta
check protected features and temporal admissibility
freeze candidate and evaluation protocol
run independent challenge and compare against baseline
archive result, cost, counterexamples and lineage
qualify only within demonstrated scope; otherwise reject or defer
stop when budget or fresh evidence is exhausted
```

CCC organization and normalization can co-evolve, but simultaneous unconstrained fitting creates circular confirmation. Freeze CCC membership or the normalization policy during a diagnostic step, then independently validate any joint revision. Qualification of a normalization action is distinct from qualification of a trading method that calls it.

## 10. Measuring the intelligence contribution

Use a factorial experiment with normalization policy and downstream recognizer as independent design factors. Include the following minimum arms:

| Arm | Normalization | Recognition |
|---|---|---|
| A | None or minimal unit conversion | Simple |
| B | Fixed conventional | Simple |
| C | Learned structural policy | Simple |
| D | Fixed conventional | Complex |
| E | Learned structural policy | Complex |

Add a no-normalization complex arm for a complete 3-by-2 design. Compare at matched total resource budgets and also report unconstrained resource-performance curves. Charge policy learning, fitting, search, memory, native verification and maintenance costs. Use identical data partitions and comparable threshold calibration. Repeat across seeds, generators and regimes. If C matches or exceeds D, that supports the front-loading conjecture in the tested setting; it does not establish a universal allocation of intelligence.

Measure false folds, false splits, coverage, retrieval recall, CCC redundancy, candidate search cost, method discovery cost, independent task performance, transfer success, and abstention. Report latency and compute rather than inferring speed from comparison counts alone. For a response metric U with higher values preferred, a normalization effect at a fixed recognizer is U(C) − U(B); an interaction contrast is [U(E) − U(D)] − [U(C) − U(B)]. These are experimental contrasts, not percentages of intelligence. Different metrics may yield different conclusions. Include uncertainty and negative results.

## 11. Relationship to encoding and subject intelligence

Normalization chooses which native differences are treated as relevant. CCC organization expresses common relations under a perspective. Encoding maps selected relations into a computational representation for calling. Node and Link Intelligence can carry complementary information, including duration, amplitude, protected relations and residual references. The three mechanisms should be evaluated separately and jointly.

A two-phase retrieval system must preserve native verification even when normalization and encoding appear successful. An omitted candidate cannot be recovered merely by verifying the candidates that were called. See [EX-003](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md).

Subject-aware normalization introduces an additional caution: identical observed patterns may be produced by different mechanisms. Preserve available context, order-flow features, timing and uncertainty rather than interpreting shape equivalence as causal equivalence. Subject evidence must satisfy the same temporal boundary as price evidence. See [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md) and the planned [EXT-003](EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md). No identity or intent may be inferred solely from a normalization residual.

## 12. Cross-domain transfer: shared kernel, different physics

| Domain | Candidate normalization | Distinction that must survive |
|---|---|---|
| Market Informetrics | Relative price and bounded time alignment | Cost, duration, risk, regime, subject behavior |
| Weather | Spatial registration, seasonal anomaly, scale alignment | Physical units, conservation, forecast lead time, extremes |
| Robotics | Pose alignment, path parameterization, bounded time scaling | Velocity, acceleration, torque, collision and contact constraints |
| AI Geometrics | Spatial coordinates, scale, stratigraphic alignment | Geological orientation, thickness, uncertainty, sampling support |
| Industrial monitoring | Cycle alignment, operating-point scaling | Load, safety limits, sensor calibration |
| Music | Tempo and pitch-relative representation | Rhythm, articulation, harmonic function and performance context |

A robot traversing the same path in one second instead of three may have three times the velocity and nine times the acceleration under uniform time compression; feasibility must be checked separately. Weather normalization cannot remove physical extremes merely because they are rare. Geological coordinate alignment must not imply that different formations have the same genesis.

Transfer the action contract, perturbation laboratory, residual taxonomy, qualification procedure and learning loop before transferring numerical thresholds. Use IBMT-style active imitation and fresh target-domain falsification. A failed transfer is an informative residual, not a reason to conceal the source method.

## 13. Testable hypotheses and falsification

| ID | Hypothesis | Evidence against it |
|---|---|---|
| N-H01 | Qualified normalization reduces redundant structural organization | Redundancy persists or false folds increase at matched task quality |
| N-H02 | Learned normalization with simple recognition can match complex recognition at lower total cost | No advantage on independent resource-performance curves |
| N-H03 | Joint XY constraints reduce functional false equivalence | No reduction relative to independent X/Y policies at matched coverage |
| N-H04 | Two-Ways perturbation evidence improves policy falsification | Counterexample discovery or challenge performance does not improve |
| N-H05 | CCC-local policies improve adaptation | Local policies overfit or increase maintenance cost without benefit |
| N-H06 | Sensitivity regions predict stability under unseen perturbations | Frequent failure inside the declared region |
| N-H07 | Residual-preserving actions improve native retrieval and diagnosis | No improvement in recall or localization at comparable budget |
| N-H08 | The laboratory and action contracts transfer across domains | Target adaptation requires essentially complete redesign |

Predeclare effect sizes, tolerances, evaluation metrics and stopping rules per experiment. These local extension identifiers do not replace the repository-wide hypothesis registry. N-H02 and N-H03 are priority research questions. No hypothesis is considered confirmed by EX-002 alone.

## 14. Proposed independent NISSA research program

**Normalization Intelligence and Structural Sensitivity Analysis (NISSA)**  
*Learning, Validating, and Evolving Normalization Methods for Structural Intelligence.*

Suggested research modules (provisional, not existing files):

| Module | Focus |
|---|---|
| NISSA-01 | Principles and conditional structural equivalence |
| NISSA-02 | X-axis and temporal alignment |
| NISSA-03 | Y-axis and amplitude intelligence |
| NISSA-04 | XY coupling and dynamic constraints |
| NISSA-05 | Event correspondence and landmark alignment |
| NISSA-06 | Transformation cost and explicit residuals |
| NISSA-07 | Two-Ways CCC and normalization qualification |
| NISSA-08 | Simulation and structural sensitivity laboratory |
| NISSA-09 | Node-local and CCC-local policies |
| NISSA-10 | Action composition and growing method intelligence |
| NISSA-11 | Normalization, CCC encoding and native verification |
| NISSA-12 | Cross-domain transfer and comparative evaluation |

The first relay should be a small executable XYNSI laboratory, not twelve simultaneous implementations. Phase A reproduces EX-002 and adds independent generator challenges. Phase B introduces calibrated comparisons and factorial ablation. Phase C studies scoped policy evolution. Phase D transfers the contracts to one non-market domain. Each phase is independently stoppable and archives its failures. A future DOI should describe the evidence actually available at release, not imply completion of the roadmap.

## 15. Explicit residuals and relay invitation

Open questions include how to discover protected features without circular labels, how to learn event correspondence under partial observations, how to estimate robust regions in high dimensions, how to account for policy maintenance cost, and how to separate normalization effects from downstream representation effects. Real market outcomes are noisy, nonstationary and affected by execution and other subjects; a synthetic ground truth does not resolve these issues. Full runtime conformance, statistical validation and cross-domain experiments remain pending.

Related research entry points: [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer), [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer), and [Metric Space CCC Words Encoding and Applications](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications). These are conceptual relay references, not independent empirical evidence for the present hypotheses.

Within MI-SESI, follow SPEC-002, EX-002, [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md), [SPEC-007](../specs/SPEC-007-Execution-and-Independent-Validation.md), and [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md). The prospective NISSA relay should preserve these interfaces while allowing independent evolution of the general research program.

**Closing principle:** CCC research asks how different objects can participate in common structural intelligence. Normalization Intelligence asks how those objects acquire the conditions for such participation, and where those conditions cease to hold. Both questions require evidence, counterexamples and explicit boundaries.
