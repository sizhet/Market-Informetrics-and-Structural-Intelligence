# MI-SESI-011 — Subject Intervention and Competitive Intelligence

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | Specification-first research proposal  
**License:** Apache-2.0

## Abstract

Markets are not passive numerical environments. Their observed trajectories emerge from external events, collective responses, resource constraints, and interacting subjects whose methods may themselves evolve. A method-learning system must therefore learn not only recurring price structures but also the conditions under which intelligent participants alter those structures. This paper proposes behavior-first inverse inference, subject-aware Two-Ways CCC, competitive residual localization, confidence control, and intervention-driven method branching. The objective is not to identify every participant or infer intent from price alone, but to improve the ability to detect, investigate, abstain, and adapt under incomplete evidence. An incremental simulation laboratory and independent validation protocol are proposed. No empirical market performance or attribution capability is claimed.

## 1. Research positioning

MI-SESI-006 defines the Triggering Pattern–Triggering Zone–Impact Zone structure; MI-SESI-007 organizes supporting and opposing evidence; MI-SESI-009 separates discovery from qualification; MI-SESI-010 turns localized residuals into candidate method evolution. This paper extends that loop to environments populated by adaptive subjects.

The central research question is: **How should a growing method-intelligence system respond when other intelligent subjects change the conditions that made its methods valid?**

Unlike a passive physical observation process, a market can respond to the widespread use of a prediction or execution method. This difference is a motivation for investigation, not proof that every market change is strategic.

## 2. Five layers of market generation

| Layer | Candidate source | Examples |
|---|---|---|
| L1 | Stochastic variation and measurement noise | Sampling variation, transient fluctuations |
| L2 | External events | Economic announcements, earnings surprises |
| L3 | Collective behavior | Broad risk aversion, trend following |
| L4 | Subject-directed behavior | Portfolio rebalancing, inventory adjustment |
| L5 | Strategic interaction | Adaptive responses to liquidity and competing methods |

These are overlapping explanatory perspectives, not mutually exclusive labels. A single trajectory may involve all five. OTHERS retains unresolved or mixed mechanisms.

Directed behavior, strategic interaction, and unlawful manipulation are distinct concepts. Legitimate execution, hedging, market making and portfolio allocation can materially affect prices. A statistical anomaly does not establish intent, identity, coordination, or illegality. Legal conclusions require independent evidence and appropriate legal analysis.

## 3. Forward generation and inverse intelligence

A conceptual observation model is

$$O_t=F(E_{\le t},S_{\le t},M_{\le t},C_{\le t})+\epsilon_t,$$

where $O_t$ denotes observations, $E$ environmental conditions, $S$ latent subject states, $M$ subject methods, $C$ competitive interactions, and $\epsilon_t$ unresolved variation. This is a modeling abstraction, not an identified causal equation.

Forward intelligence estimates conditional outcomes given candidate conditions. Inverse intelligence searches for candidate conditions consistent with observations. The inverse problem is generally many-to-many and ill-posed. Similar price paths can arise from different mechanisms, and the same mechanism can produce different paths.

The output of inverse inference is a versioned set of competing explanations, evidence references, uncertainty, and explicit residuals—not a compulsory single answer.

## 4. Three complementary CCC perspectives

| CCC perspective | Organizing question |
|---|---|
| Phenomenon CCC | Which observable structures are similar? |
| Generative Mechanism CCC | Which candidate processes could generate them? |
| Subject Behavior CCC | Which observable behavioral signatures are consistent with candidate subject classes? |

The mappings among these CCCs are many-to-many. A breakout phenomenon may be consistent with broad demand, short covering, rebalancing, an external announcement, or unresolved variation. Membership in a phenomenon CCC does not establish membership in a mechanism CCC.

Each CCC retains its native metric perspective, supporting and opposing evidence, provenance, version, and unresolved members. Encoding may accelerate calling but cannot establish mechanism equivalence. See [MI-SESI-005](MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md).

## 5. Behavior-first inverse inference

The proposed inference ladder separates increasingly demanding claims:

1. **Intervention detection:** identify departures from a reference distribution or expected impact channel.
2. **Behavior localization:** locate affected intervals, instruments, event structures, and observable features.
3. **Subject-type inference:** propose behavioral classes consistent with available evidence.
4. **Method inference:** propose conditional explanations of how a behavior may have been generated.
5. **Subject identification:** associate a specific actor only when independently attributable evidence permits it.
6. **Competitive evolution inference:** investigate changes in behavior or interaction over time.

The ladder is not a mandatory progression. Levels 1–3 may suffice to suspend a method. Level 5 is neither a prerequisite for adaptation nor generally identifiable from public price and volume data. Even order-book observations need not reveal beneficial ownership or intent. Inverse method inference remains conditional on the observation model and available evidence.

## 6. Subject Behavior Differential Tree

An initial research taxonomy may organize candidate signatures as follows:

```text
Subject Behavior Candidates
├── Allocation and Rebalancing
├── Liquidity and Inventory Management
├── Risk-Control and Hedging
├── Trend and Collective Response
├── Adaptive Competitive Behavior
└── OTHERS / Mixed / Unresolved
```

This is a seed taxonomy, not an exhaustive classification of actual actors. Nodes represent candidate behavioral structures rather than named people. A node may retain temporal signatures, resource constraints, cross-instrument relationships, positive and negative CCC references, and a statement of identifiability limits.

Differential trees can split, merge, or reorganize candidate classes under CDE, subject to independent validation. Multiple perspectives may coexist. Unknown behavior is not automatically classified as adversarial.

## 7. Two-Ways CCC and competing explanations

For each candidate explanation $h$, maintain separate supporting and opposing evidence scores $s_h^+$ and $s_h^-$. These scores are not probabilities unless separately calibrated. Evidence quality, availability, dependency, and coverage must be retained.

| Support | Opposition | Proposed disposition |
|---|---|---|
| High | Low | Retain as a plausible candidate |
| Low | High | Reject or deprioritize within the tested scope |
| High | High | Localize conflict; investigate competing perspectives |
| Low | Low | Retain uncertainty; observe or probe |

Absence of a feed is missing evidence, not opposition. Correlated observations must not be counted as independent confirmations. Competing explanations may coexist or interact. Composite evidence expressions may be learned, but their thresholds and combination rules must be frozen before qualification.

## 8. Subject intervention residual and confidence control

MI-SESI distinguishes three primary residual sources: Structural Residual, Context Residual, and Subject Intervention Residual. Execution and validation residuals may cut across these categories. A Subject Intervention Residual is a candidate explanation of a mismatch, not proof of deliberate interference.

BU-06 compares observations with the qualified method's expected evidence and impact channels. BU-09 investigates persistent residuals using competing hypotheses. Subject-aware evidence initially enters the **Method Confidence Control Plane**, rather than directly becoming a trading signal.

Possible dispositions include Execute (only under existing qualified conditions and risk gates), Reject, Observe, and Learn. Suspension or reduced exposure may be appropriate under predefined risk policies even when causal attribution is unresolved. A new subject-aware trading rule requires independent qualification.

## 9. Intervention-driven method branching

The proposed evolution path is:

```text
Observed deviation
  → Residual registration
  → Competing structural, contextual and subject explanations
  → Two-Ways evidence localization
  → Constrained candidate Delta or branch
  → Independent falsification and execution validation
  → Qualified branch, rejection, or unresolved archive
```

![Subject intervention and method branching](../figures/Fig-010-Subject-Intervention-and-Method-Branching.png)

*Figure 10 (planned): Intervention detection initiates investigation, not automatic qualification.*

A branch may modify the applicability predicate, trigger confirmation, impact expectation, normalization policy, or risk-control interface. The parent Method SOS remains immutable in the registry; its operational state may be suspended. Candidate branches receive new versioned identities and retain lineage. Failed branches remain evidence assets. Rollback restores an earlier configuration only if it remains independently eligible for use.

## 10. Method decay and competitive reflexivity

| Candidate decay source | Investigation direction |
|---|---|
| Statistical | Sampling error, selection bias, overfitting |
| Environmental | Changed volatility, macro conditions, regime |
| Crowding | Increased use of similar methods |
| Competitive | Adaptive responses by other subjects |
| Execution | Costs, capacity, liquidity, latency |
| Self-induced | Effects of the system's own execution |

These sources can overlap. A decline in performance does not identify crowding or competition by itself. Method decay localization must compare alternatives, including the possibility that the original method never possessed a durable advantage.

Reflexivity creates a possible feedback loop: method adoption changes behavior, behavior changes observations, and observations change method validity. This is a testable mechanism, not a universal law. Early MVPs assume a price-taking simulated participant; later experiments must explicitly relax that assumption.

## 11. Subject-aware normalization and information integration

Normalization can remove differences that are irrelevant to shape recognition but relevant to mechanism inference. Two similarly normalized trajectories may differ materially in actual duration, volume, amplitude, liquidity, or cross-market timing.

Subject-aware perspectives should preserve native evidence, normalization actions and residuals. Begin with price-only observations; introduce volume, benchmark series, external events, or order-flow summaries through versioned plugins when residuals justify their investigation. Each plugin must document availability timestamps, coverage, cost, and missingness. New information must demonstrate incremental value against a matched baseline.

The normalization research boundary is retained in [EXT-001](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md); companion information integration is developed in [EXT-002](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md).

## 12. Bottom-up illustrative example

Consider a synthetic breakout method whose historical development sample suggests a five-bar impact return of +1.0%. A later observation yields -0.6%, giving a signed impact residual of -1.6 percentage points. The residual exceeds an illustrative predeclared investigation threshold of 1.2 percentage points.

| Candidate explanation | Support score | Opposition score |
|---|---:|---:|
| H1: broad environmental change | 0.75 | 0.20 |
| H2: subject-directed liquidity change | 0.65 | 0.55 |
| H3: ordinary statistical variation | 0.35 | 0.40 |

With illustrative high and low thresholds of 0.60 and 0.30, H1 is a plausible candidate; H2 has material opposition and remains unresolved (its opposition is below the high threshold but above the low threshold); H3 is also unresolved. No identity or intent is inferred.

A candidate branch proposes a benchmark-context eligibility condition. Another proposes a liquidity-sensitive condition. Both are frozen and evaluated on subsequent untouched observations, against the unchanged parent and a simple abstention baseline. The observed five-bar outcome is available only after the impact window closes and cannot be used to revise the original trigger retrospectively.

All values are synthetic, scores are uncalibrated, and no profitability or attribution result is implied.

## 13. Adversarial Market and Subject Intelligence Laboratory (AMSIL)

A proposed laboratory generates observable market streams from controlled simulated subjects: allocation, liquidity provision, trend response, risk control, adaptive competition, and stochastic behavior. The simulator retains latent ground truth separately from the inference system. The latter receives only the observations permitted by its experiment contract.

| Experiment | Controlled research question |
|---|---|
| EXP-01 | Can a single behavioral source be distinguished from noise? |
| EXP-02 | Can overlapping sources remain represented as competing candidates? |
| EXP-03 | Can a change of subject method be localized? |
| EXP-04 | Can similar phenomena with different mechanisms be distinguished? |
| EXP-05 | Does entry of a competing agent alter method validity? |
| EXP-06 | Can exit and re-entry be distinguished from ordinary regime changes? |
| EXP-07 | How does limited observation affect identifiability and abstention? |
| EXP-08 | Can method learning remain stable under evolving multi-agent conditions? |

Use multiple seeds, held-out simulator configurations, matched budgets, and non-adversarial controls. Report detection delay, false alarms, candidate-set coverage, attribution error where ground truth exists, abstention quality, branch qualification rate, and compute cost. Simulator success is not evidence of real-market causal identification.

## 14. BU interfaces and algorithmic skeleton

| BU | Subject-aware responsibility |
|---|---|
| BU-01 Event Representation | Timestamped observations and provenance |
| BU-02 Sentence Discovery | Candidate behavioral intervals and event sequences |
| BU-03 Structural Organization | Native metrics, CCCs and differential trees |
| BU-04 Encoding and Localization | Candidate calling followed by native verification |
| BU-05 Method Discovery | Propose subject-aware applicability and method variants |
| BU-06 Evidence and Falsification | Competing explanations and confidence control |
| BU-07 Independent Validation | Frozen branch evaluation and qualification |
| BU-08 Method Library | Versioned Method SOS, evidence, lineage and state |
| BU-09 Method Evolution | Residual localization, constrained branching and relay |

```text
for each decision time t:
    observations = available_evidence_as_of(t)
    state = evaluate_qualified_method(observations)
    candidates = call_behavior_hypotheses(observations)
    evidence = native_verify_two_ways(candidates, observations)
    disposition = apply_frozen_confidence_and_risk_policy(state, evidence)
    record(disposition, evidence, unresolved_candidates)

when impact evidence becomes available:
    residual = compare_observed_and_expected_impact()
    if investigation_policy_accepts(residual):
        localize_competing_explanations(residual)
        propose_bounded_delta_or_branch()
        submit_frozen_candidate_to_independent_validation()
        archive_outcome_and_lineage()
```

LLM assistance may propose explanations and summarize evidence, but cannot invent attribution evidence, bypass temporal constraints, or grant qualification. Investigation budgets and stopping conditions are part of the method contract.

## 15. Incremental engineering roadmap

The following subject-intelligence milestones align with the overall MI-SESI MVP roadmap; they are not a requirement to implement subject inference before the native loop works.

- **MVP-0:** retain unexplained residuals in the single-series native loop; no subject inference.
- **MVP-1:** detect deviations and compare simple non-subject explanations.
- **MVP-2:** introduce candidate behavioral classes, confidence control, and limited branch experiments.
- **MVP-3:** optionally accelerate candidate localization through encoding, while preserving native verification.
- **MVP-4:** introduce companion and subject plugins, behavior CCCs, method decay localization and controlled multi-agent simulation.

Advanced identity inference is outside the initial MVP. No live execution, personal identification, or real-world manipulation experiment is required.

## 16. Validation, falsification and explicit residuals

The principal hypothesis is that subject-aware evidence can improve localization of some method failures and that intervention-driven branching can improve adaptation. Both claims are conditional and unvalidated.

Compare (A) price-only fixed methods, (B) ordinary regime-aware methods, (C) context-aware methods without subject inference, (D) subject-aware confidence control without branching, and (E) subject-aware confidence control with constrained branching. Use identical chronological splits, execution assumptions, risk budgets, and comparable search budgets. Include a simple abstention baseline and report uncertainty across independent runs. Use purging and embargo where overlapping windows require them. Keep final test data untouched by method evolution.

Falsification conditions include no incremental localization value, excessive false intervention alarms, inferior abstention-adjusted outcomes, unstable branch qualification, or benefits explained entirely by added information or compute. Report both net execution outcomes and method-learning outcomes. Separate simulation ground truth from observational market evidence.

Explicit residuals include latent subject non-identifiability, correlated evidence, changing participant populations, simulator realism, causal ambiguity, endogenous market impact, and the possibility that adaptive learning increases overfitting. These are research openings rather than assumed solved problems.

## 17. Relay opportunities and related assets

This paper fixes the market-domain interface for a future independent research program, **Adversarial and Competitive Method Intelligence (ACMI)**. Its broader scope may include multi-subject security, business competition, games, robotics and adaptive AI systems. ASSI, SSI and SSICR provide conceptual antecedents within the SI research program; DGML-IFL and CDE supply the method-learning and constrained-evolution direction. These relationships are research lineage, not empirical confirmation.

Related repository assets (planned for this release):

- [MI-SESI-010 — Residual-Driven Method Evolution](MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-007 — Subject Intervention and Method Branching](../examples/EX-007-Subject-Intervention-and-Method-Branching.md)
- [EXT-003 — Adversarial Market and Inverse Subject Intelligence](../extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md)
- [EXT-004 — Competitive Method Decay and Reflexivity](../extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md)
- [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md)

**Concluding principle:** A growing method-intelligence system must learn not only how to recognize recurring phenomena, but also how to investigate changing generators of those phenomena, preserve uncertainty, and evolve its methods without confusing intervention hypotheses with established facts.
