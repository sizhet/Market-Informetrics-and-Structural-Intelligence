# Baselines and Related Work

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed comparative research protocol; no comparative market results  
**License:** Apache-2.0

## 1. Purpose and positioning

MI-SESI is an applied research program for discovering, qualifying, falsifying and evolving methods in temporal, multi-subject environments. It is not a claim that technical analysis, statistical learning, deep learning or existing agent systems are inadequate. Its proposed contribution is the explicit organization of method identity, evidence, applicability, counterexamples, residuals and reversible evolution into a growing intelligence system.

The comparison must therefore address both application utility and method intelligence. A profitable baseline may outperform SI without maintaining an explicit method registry. Conversely, an SI system may organize failures effectively without producing a profitable strategy. Neither result should be concealed or converted into a claim about the other scorecard.

This document is a selective research map, not a systematic literature review or a state-of-the-art leaderboard. References identify intellectual precedents and implementation candidates; they do not establish MI-SESI novelty or superiority. All H01–H10 remain open.

## 2. Baseline selection principles

- **Competitive strength:** include well-tuned established methods, not merely deliberately weak controls.
- **Common opportunity population:** identical eligible instruments, decision times, information availability, outcome definitions and execution constraints.
- **Functional neutrality:** do not require competing systems to use SI terminology or internal architecture.
- **Equal qualification:** historical reputation, model scale and source of a candidate do not bypass independent evaluation.
- **Resource transparency:** report data, tuning trials, human labor, inference tokens, hardware time, storage and maintenance separately; compare resource–quality frontiers rather than one arbitrary budget.
- **Independent challenge:** freeze candidates before evaluation, preserve failed trials and use fresh evidence for subsequent revisions.
- **Scope discipline:** a classification benchmark is not a trading benchmark; a simulator is not a real-market causal identification experiment.

Use simple controls for diagnosis, strong external comparators for competitive evaluation, and internal ablations for attribution. No single baseline serves all three purposes.

## 3. Related research and candidate implementations

### 3.1 Market efficiency, historical trading methods and empirical finance

Market efficiency, risk premia and behavioral explanations provide alternative accounts of apparent predictability. Fama (1970) [R01] is a foundational reference for efficiency and its empirical testing; Lo (2004) [R02] offers an adaptive-market perspective. Neither implies that any specific MI-SESI pattern has economic value.

Lo, Mamaysky and Wang (2000) [R03] formalized chart-pattern recognition using nonparametric methods and examined conditional return distributions. This is a direct precedent for computational treatment of inherited chart patterns. Their historical evidence is not a guarantee of future executable profit. MI-SESI should inherit useful pattern definitions while independently testing their applicability, costs and opposing evidence.

Candidate controls: cash/no trade, passive buy-and-hold, moving-average crossover, momentum, mean reversion, volatility-scaled versions, and formalized head-and-shoulders/double-bottom recognition. Include simple regularized predictive models and a strong nonlinear learner. Separate market exposure from incremental signal utility using risk-matched comparisons. Do not treat buy-and-hold as the sole benchmark for an intraday strategy.

### 3.2 Event representation and time-series classification

Time-series classification already includes elastic distances, shapelets, interval and dictionary representations, convolutional features and ensembles. Bagnall et al. (2017) [R04] and Middlehurst et al. (2024) [R05] provide comparative research anchors. Candidate methods include Euclidean and constrained DTW nearest neighbors, shapelet transforms, ROCKET-style features and a strong ensemble such as HIVE-COTE 2.0 where computationally feasible.

MI-SESI Event Sentences are proposed as typed, overlapping, evidence-linked representations. Their value must be tested against raw windows, standard segmentation, change-point detection, learned representations and event-based features. Overlapping sentences must not be counted as independent evidence. Measure representation cost, information loss, retrieval quality and downstream utility separately.

### 3.3 Normalization, alignment and metric learning

Compare raw values, relative/log returns, z-normalization, volatility scaling, robust scaling, global resampling and bounded local alignment. Fit population-dependent parameters on permitted historical data only. Window-local transformations may use only samples available at the relevant decision cutoff. Preserve native duration, amplitude and other protected features for all arms where required by the task.

DTW [R04] is an important alignment comparator; learned metric methods and contrastive representation learning are additional candidates. MI-SESI's proposed distinction is not normalization itself, but explicit policy identity, protected distinctions, transformation costs, residuals and localized policy evolution. EXT-001 and EX-002 define a controlled synthetic entry point. The constructed labels in that fixture cannot establish market relevance.

Use the 3×2 design from EXT-001: no/fixed/adaptive structural normalization crossed with simple/complex comparison. Match downstream capacity within each contrast. Estimate interaction effects, not a universal percentage of intelligence attributable to normalization. Test both invariance and sensitivity to meaningful changes.

### 3.4 Structural organization and two-phase localization

Clustering, hierarchical organization, metric indexing and approximate nearest-neighbor search are established tools. Candidate controls include complete-linkage and density-based clustering, exhaustive native search, exact vector search and HNSW [R06]. Use identical native acceptance criteria when comparing candidate-calling algorithms.

CCC and Differential Trees are proposed to organize perspective-scoped relations, exceptions and residuals; they should be compared with conventional clusters enriched with equivalent metadata. Do not assume transitive similarity. Encoding is candidate calling, not native verification. Measure accepted-set recall, verified precision, index build/update cost, native comparison count, memory, latency and fallback coverage. Audit missed candidates against exhaustive native search on tractable subsets. An approximate index may be excellent even if it uses no SI-specific structure.

### 3.5 Triggering, opposing evidence and decision confidence

Compare fixed thresholds, regularized logistic models, calibrated nonlinear classifiers, explicit abstention, cost-sensitive decisions and ensembles. Positive and negative examples, uncertainty and selective prediction are not unique to SI. The proposed Two-Ways CCC contribution is independently addressable supporting and opposing evidence, explicit conflict versus ignorance, and localized falsification.

Use the same labeled opportunities and outcome horizons. Compare one-score models with calibrated abstention against two-direction evidence models; equalize coverage or report risk–coverage curves. Evaluate calibration, missed opportunities, false acceptance, counterexample retrieval and time to localize a failure. Unknown evidence must not be silently replaced by zero opposition. Recognition, triggering, execution and method qualification remain distinct.

### 3.6 Execution, backtesting and multiple testing

The probability of backtest overfitting [R07] and data-snooping tests [R08] are important methodological precedents. Chronological evaluation, purging overlapping information/outcome intervals, embargo where appropriate, and untouched final challenges are required by the proposed protocol. Report the full candidate search history, not only winners.

Use identical transaction cost, spread, slippage, latency, fill and position rules. Begin with a price-taker simulation; later test liquidity and capacity assumptions. A signal computed at a bar close cannot automatically execute at that same close. Corporate actions, delistings, survivorship, historical universe membership and revised data require explicit treatment. Compare net opportunity utility, portfolio returns, drawdown, turnover, exposure and uncertainty; do not equate per-opportunity synthetic outcomes with portfolio performance.

### 3.7 Adaptive learning and method decay

Concept drift research [R09] provides a direct comparison family for changing input–target relationships. Candidate baselines include fixed models, rolling retraining, expanding-window retraining, change-point-triggered updates, adaptive ensembles and global regeneration. ADWIN [R10] is a candidate drift detector.

MI-SESI proposes residual localization followed by reversible CDE and independently qualified child methods. Compare against well-tuned drift-aware systems, including those with explicit memory and rollback. Measure detection delay, false alarms, adaptation cost, recovery time, regret, retained performance in unaffected regimes and recurring-failure reuse. A change detector is not a causal explanation of decay; statistical, environmental, crowding, competitive, execution and self-induced mechanisms may overlap.

### 3.8 Multi-source evidence and information acquisition

Compare native-only, fixed companion features, regularized joint models, feature selection, uncertainty-driven acquisition and learned acquisition policies. The six arms in EXT-002 distinguish selective residual-driven integration from proactive exploration and adaptive information acquisition. Match data access and charge acquisition/alignment costs. A strong joint model is essential when interactions are dense and information is inexpensive.

Evaluate incremental out-of-sample utility, acquisition cost, coverage, latency, stability and negative transfer. An explanatory companion may fail as a predictive feature. Preserve the difference between diagnosis, prediction and authorization.

### 3.9 Multi-agent markets and inverse subject intelligence

Market microstructure, agent-based computational finance and inverse inference provide precedents. ABIDES [R11] is a candidate discrete-event simulation environment; it should be considered before building a new simulator. Inverse reinforcement learning [R12] is a related framework for inferring objectives from behavior, subject to model and identifiability assumptions.

AMSIL should compare price-only anomaly detection, context-aware detection, probabilistic latent-mechanism inference, and subject-aware SI under the same observations. Keep simulator ground truth inaccessible to inference agents. Report candidate-set coverage and size, false attribution, abstention, mechanism localization and adaptation utility. Include out-of-library and mixed mechanisms. Legal strategic behavior is not evidence of wrongdoing. Real-world actor identity requires independently adequate evidence; simulator identifiability does not establish real-market identifiability.

### 3.10 LLM scaling, agents and persistent method learning

Scaling-law research [R13], ReAct [R14] and Reflexion [R15] are relevant precedents for model scaling, tool-mediated reasoning and feedback-based agent improvement. They do not settle whether a future model will autonomously discover MI-SESI or a better system.

EXT-005 defines five primary arms: A general LLM, B increased inference scaling, C generic method-learning framework, D MI-SESI architecture/specifications, E persistent growing method intelligence. Include matched-information unstructured text and raw transcript memory controls. Distinguish training scale from inference budget, tools, orchestration, external knowledge and persistent state. Report model version, prompts, context limits, seeds, tool access and failures. Use hidden tasks and contamination checks; public repository exposure can invalidate a claimed independent rediscovery comparison. Evaluate cumulative costs including the cost of creating and maintaining the supplied knowledge.

### 3.11 Cross-domain transfer and AI Geometrics

Transfer learning [R16], spatial statistics and mineral prospectivity modeling are relevant comparison families. Use target-only learning, direct source transfer, conventional fine-tuning or feature transfer, and IBMT-guided structural adaptation. Compare on the same target-domain evidence and acquisition budget. A spatially blocked evaluation is preferable to random neighboring sample splits when spatial dependence would inflate results.

Transfer the intelligence responsibility, not the source-domain conclusion. Geological orientation, stratigraphy, anisotropy, sampling support and uncertainty require native validation. No market-derived method inherits geological qualification. EXT-006 supplies a synthetic transfer fixture, not mineral discovery evidence.

## 4. Baseline registry and hypothesis mapping

| ID | Baseline family | Primary hypotheses | Required comparison |
|---|---|---|---|
| B01 | Raw windows / standard segmentation | H01 | Event Sentences at matched coverage |
| B02 | Fixed normalization / bounded DTW / learned metrics | H02 | Protected adaptive normalization; factorial ablation |
| B03 | Calibrated classifiers / selective prediction | H03 | Two-Ways evidence at matched coverage |
| B04 | Exhaustive native / exact vector / ANN search | H04 | Encoding plus native verification |
| B05 | Human-seeded / native / hybrid discovery | H05 | Equal candidate and validation budgets |
| B06 | Fixed features / regularized joint / active acquisition | H06 | Residual-driven selective integration |
| B07 | Anomaly detection / latent-mechanism inference | H07 | Subject-aware localization with unknowns |
| B08 | Rolling retraining / drift-aware adaptation | H08 | Local CDE branching and rollback |
| B09 | LLM A–E and knowledge/memory controls | H09 | Resource–quality and cumulative-cost frontiers |
| B10 | Target-only / conventional transfer | H10 | IBMT adaptation and independent target validation |
| B11 | Cash / passive / rule-based trading | H01–H09 where applicable | Common execution and risk assumptions |
| B12 | Regularized linear / boosted-tree / temporal neural models | H01–H08 where applicable | Strong predictive and adaptive comparators |

B11–B12 are cross-cutting application controls, not mandatory comparators for every synthetic component experiment. Register exact algorithms and hyperparameter spaces before evaluation. If a family is infeasible, record why and narrow the claim; do not silently replace it with a weaker method.

## 5. Experimental protocol

1. Freeze the research question, estimand, meaningful effect threshold, guardrails and evaluation population.
2. Register data versions, availability timestamps, splits, feature policies, label horizons and dependence groups.
3. Implement common evaluation interfaces; run conformance tests before comparing utility.
4. Allocate tuning resources and record every candidate trial, including failures and early stopping.
5. Select on development data only; freeze versions and run independent challenges.
6. Report paired effects and uncertainty using dependence-aware procedures (e.g., block resampling where justified). Correct or explicitly control multiple comparisons.
7. Archive support, opposition, missing evidence, costs and residuals; do not reuse final test evidence as independent evidence for a revised method.

Report both matched-resource and matched-quality comparisons when feasible. If a method never reaches the required quality, report that fact rather than extrapolating its cost. Timeouts and invalid runs must be visible. Use repeated seeds for stochastic systems and independent temporal/regime partitions for market evaluation. The experiment registration determines sample sizes and statistical procedures; this document does not invent them.

## 6. Dual scorecards and qualification

| Application scorecard | Method intelligence scorecard |
|---|---|
| Net utility and risk-adjusted performance | Cost to first independently qualified method |
| Drawdown, exposure and turnover | Candidate diversity and discovery cost |
| Execution feasibility and capacity | Counterexample retrieval and falsification cost |
| Stability across independent regimes | Residual localization and adaptation delay |
| Coverage and abstention cost | Reuse, rollback and negative transfer |

SPEC-007 G0–G6 remain the admission gates for MI-SESI methods. External baselines should be evaluated using equivalent functional integrity requirements, not forced to implement internal SI records. A baseline may have high utility but fail an integrity gate; report both. A method-intelligence advantage does not authorize trading.

## 7. Baseline record contract

```yaml
baseline_id: B04-HNSW-candidate
revision: 0.1.0
status: planned
hypothesis_refs: [H04]
role: strong_external_comparator
algorithm: HNSW
implementation_ref: null
implementation_version: null
information_scope_ref: null
native_acceptance_policy_ref: null
split_manifest_ref: null
search_budget_ref: null
hyperparameter_space_ref: null
seed_manifest_ref: null
qualification_policy_ref: null
resource_accounting_ref: null
result_refs: []
residual_refs: []
```

Nulls are explicit unresolved registration fields, not defaults. A baseline with missing mandatory fields is not ready for a comparative run. Preserve source licenses, software versions and reproducibility instructions. Baseline revisions require new evaluation records; never overwrite prior results.

## 8. MVP sequencing and relay

| Stage | Minimum comparison package |
|---|---|
| MVP-0 | B01, B02 fixed controls, B11; deterministic execution integrity |
| MVP-1 | B02–B05, B12; structural recognition and opposing evidence |
| MVP-2 | B05, B08, B09; discovery, registry and local evolution |
| MVP-3 | B04 exact/exhaustive/ANN; recall–cost frontier |
| MVP-4 | B06–B08; multi-source and competitive adaptation |
| Cross-domain relay | B10; independent geological evaluation |

Prioritize H02 (XYNSI), H07–H08 (AMSIL) and H09 (scaling versus structured learning). NISSA and ACMI are prospective research destinations, not prerequisites for the first market MVP. If an external method outperforms SI, archive its comparative advantage and investigate IBMT transfer. If SI performs better, localize the responsible component using ablation before making broader claims.

## 9. Selected references and reading map

The following bibliography combines publisher-checked anchors (R03–R05, R09) and established candidate references whose bibliographic details should be checked during release review. It is deliberately non-exhaustive.

- **R01.** Fama, E. F. (1970). Efficient Capital Markets: A Review of Theory and Empirical Work. *Journal of Finance*, 25(2), 383–417. https://doi.org/10.2307/2325486
- **R02.** Lo, A. W. (2004). The Adaptive Markets Hypothesis: Market Efficiency from an Evolutionary Perspective. *Journal of Portfolio Management*, 30(5), 15–29. https://doi.org/10.3905/jpm.2004.442611
- **R03.** Lo, A. W., Mamaysky, H., & Wang, J. (2000). Foundations of Technical Analysis: Computational Algorithms, Statistical Inference, and Empirical Implementation. *Journal of Finance*, 55(4), 1705–1765. https://doi.org/10.1111/0022-1082.00265
- **R04.** Bagnall, A., Lines, J., Bostrom, A., Large, J., & Keogh, E. (2017). The great time series classification bake off: a review and experimental evaluation of recent algorithmic advances. *Data Mining and Knowledge Discovery*, 31, 606–660. https://doi.org/10.1007/s10618-016-0483-9
- **R05.** Middlehurst, M., Schäfer, P., & Bagnall, A. (2024). Bake off redux: a review and experimental evaluation of recent time series classification algorithms. *Data Mining and Knowledge Discovery*, 38, 1958–2031. https://doi.org/10.1007/s10618-024-01022-1 (consult the publisher's correction as well).
- **R06.** Malkov, Y. A., & Yashunin, D. A. (2020). Efficient and Robust Approximate Nearest Neighbor Search Using Hierarchical Navigable Small World Graphs. *IEEE TPAMI*, 42(4), 824–836. https://doi.org/10.1109/TPAMI.2018.2889473
- **R07.** Bailey, D. H., Borwein, J. M., López de Prado, M., & Zhu, Q. J. (2017). The Probability of Backtest Overfitting. *Journal of Computational Finance*, 20(4), 39–69. https://doi.org/10.21314/JCF.2016.322
- **R08.** White, H. (2000). A Reality Check for Data Snooping. *Econometrica*, 68(5), 1097–1126. https://doi.org/10.1111/1468-0262.00152
- **R09.** Gama, J., Žliobaitė, I., Bifet, A., Pechenizkiy, M., & Bouchachia, A. (2014). A survey on concept drift adaptation. *ACM Computing Surveys*, 46(4), Article 44. https://doi.org/10.1145/2523813
- **R10.** Bifet, A., & Gavaldà, R. (2007). Learning from Time-Changing Data with Adaptive Windowing. *SDM*. https://doi.org/10.1137/1.9781611972771.42
- **R11.** Byrd, D., Hybinette, M., & Balch, T. H. (2019). ABIDES: Towards High-Fidelity Market Simulation for AI Research. Preprint. https://arxiv.org/abs/1904.12066
- **R12.** Ng, A. Y., & Russell, S. J. (2000). Algorithms for Inverse Reinforcement Learning. *ICML*.
- **R13.** Kaplan, J., et al. (2020). Scaling Laws for Neural Language Models. Preprint. https://arxiv.org/abs/2001.08361
- **R14.** Yao, S., et al. (2023). ReAct: Synergizing Reasoning and Acting in Language Models. *ICLR*. https://arxiv.org/abs/2210.03629
- **R15.** Shinn, N., et al. (2023). Reflexion: Language Agents with Verbal Reinforcement Learning. *NeurIPS*. https://arxiv.org/abs/2303.11366
- **R16.** Pan, S. J., & Yang, Q. (2010). A Survey on Transfer Learning. *IEEE TKDE*, 22(10), 1345–1359. https://doi.org/10.1109/TKDE.2009.191

## 10. Internal SI research lineage

These repositories are intellectual dependencies and relay opportunities, not independent evidence of MI-SESI performance. Pin release versions and DOI identifiers when integrating them.

- [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization): method learning and iterative falsification/localization.
- [MET](https://github.com/sizhet/Method-Evolution-and-Transfer): method evolution and transfer.
- [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer): functional role correspondence and imitation-based transfer.
- [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence): growing rule/method intelligence and compositional evidence.
- [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence): language-mediated representation and Language Scaling.
- [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications): metric-space encoding, native verification and residuals.
- [MES-SI](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence): selective calling and organizational planes.

## 11. Explicit residuals and release policy

Open work includes a systematic literature search; current strong implementations and licenses; normalization-specific comparative literature; market microstructure and causal inference baselines; modern financial forecasting and agent-learning benchmarks; geological prospectivity literature; data availability and cost models; and independent replication. No baseline is reported as executed in this document. No superiority, profitability, novelty priority or future scaling timeline is established. A future release should add benchmark manifests, reproducible code and complete result records, including unfavorable results.

## 12. Repository calling paths

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md)
- [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md)
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md)
- [Integrated Architecture](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md)
- [Normalization Research](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md)
- [Companion Information](../extensions/EXT-002-Residual-Driven-Companion-Information-Integration.md)
- [Inverse Subject Intelligence](../extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md)
- [Competitive Method Decay](../extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md)
- [Scaling versus Structured Method Learning](../extensions/EXT-005-LLM-Scaling-versus-Structured-Method-Learning.md)
- [Cross-Domain Relay](../extensions/EXT-006-Cross-Domain-Relay-to-AI-Geometrics.md)
- [Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)

**A strong baseline is not an obstacle to Structural Intelligence. It is a source of counterevidence, transferable methods and better research direction.**
