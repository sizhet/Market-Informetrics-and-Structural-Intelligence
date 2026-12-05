# EXT-004 — Competitive Method Decay and Reflexivity

**Series:** Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 · December 2026  
**Status:** Proposed research extension and ACMI research seed; synthetic reference fixture tested; empirical validation pending  
**License:** Apache-2.0

## Abstract

A method can lose utility because its original evidence was misleading, its environment changed, its execution became expensive, or other intelligent subjects adapted to it. In a competitive environment, the use of a method may itself modify the process that generated its historical evidence. This extension proposes Competitive Method Decay Intelligence as a research layer of MI-SESI: detect degradation, localize competing explanations, govern applicability, preserve historical evidence, and evolve methods through independently falsifiable Constrained Delta Evolution (CDE). It distinguishes competitive adaptation from ordinary distribution shift and separates method failure from causal attribution. A small deterministic laboratory illustrates crowding, anticipatory response, execution friction, and positive feedback under explicitly stipulated mechanisms. The proposed architecture is not a claim of market profitability, a calibrated market model, or a prescription for influencing other market participants.

## 1. Research question and scope

The central question is whether a growing method intelligence system can learn not only a method's current utility but also the conditions under which its utility changes as other subjects learn and act. EXT-003 addresses inverse subject intelligence; this extension addresses the evolution of the relationship between methods and their environment. The two are complementary: a system may detect competitive degradation without identifying an actor, and may identify a behavior without establishing that it caused degradation.

Three levels of learning are distinguished:

- Object-level: learn a Triggering Pattern, Triggering Zone, Impact Channel and execution contract.
- Meta-level: learn normalization, localization, evidence acquisition and method qualification procedures.
- Competitive-level: learn how adoption, adaptation, resource constraints and interactions change the applicability of the first two levels.

The third level is not a mandate to outsmart every participant. Abstention, reduced exposure under a prequalified risk policy, suspension and retirement are legitimate outcomes. The MVP remains a price-taker simulation; endogenous market impact is an advanced research extension. Competitive intelligence is a proposed logical service spanning BU-06, BU-07, BU-08 and BU-09, not an additional mandatory Brain Unit.

## 2. Six families of method decay

| Family | Candidate mechanism | Diagnostic evidence | Possible response, subject to qualification |
|---|---|---|---|
| Statistical | Original result was noise, selection bias or leakage | Fresh holdout failure, multiple-testing audit | Reject claim, revise discovery protocol |
| Environmental | Exogenous regime or generating process changes | Point-in-time context, regime-conditioned outcomes | Restrict scope, propose context branch |
| Crowding | Many subjects pursue similar opportunities | Independent participation proxies, capacity and timing evidence | Reassess capacity and applicability |
| Competitive | Other subjects adapt to the method or its observable consequences | Changed response timing, competing mechanism evidence | Investigate behavior-aware branch |
| Execution | Spread, latency, fees, liquidity or fill quality changes | Execution ledger, matched cost and fill comparisons | Suspend or revalidate execution contract |
| Self-induced | The system's own actions alter attainable outcomes | Controlled simulator or independently supported impact estimates | Reassess capacity and risk; avoid extrapolation |

These families are overlapping candidate explanations, not mutually exclusive classes or established causes. Crowding can alter execution, an environmental shift can attract new participants, and statistical error can mimic every other family. Maintain OTHERS, mixed explanations and unresolved attribution. A declining return series alone does not identify competitive decay.

## 3. Reflexivity and endogenous evidence

Let S_t denote environment and latent subject states, M_t the population of methods, A_t aggregate actions, O_t observations, and U_t realized method utility. A conceptual model is:

```text
A_t       = Policy(S_t, M_t, information_available_t)
O_(t+1)   = Observation(Transition(S_t, A_t, external_shocks_t))
U_t       = Evaluation(O_(t+1), execution_t, risk_t)
M_(t+1)   = Learning(M_t, admissible_evidence_through_t)
```

The time index is schematic: outcome availability, action submission and evaluation must be explicitly ordered in an implementation. The feedback path from methods to actions to observations to methods is the proposed reflexivity mechanism. It does not imply that all market observations are endogenous or that feedback is always negative.

Positive feedback may temporarily reinforce an observed pattern. Negative feedback may compress an opportunity or change its timing. Delayed feedback can create oscillations; resource constraints can limit amplification. The same adoption measure may have different effects across regimes. A historical correlation between adoption and utility is not causal identification: successful methods may attract adoption, and a common external cause may drive both.

The price-taker approximation suppresses the focal system's own feedback on market prices. It does not imply that other participants have no impact. Its validity is a scoped assumption to be checked before any capacity extrapolation.

## 4. Method lifecycle as an evidence-governed process

A possible research trajectory is discovery, qualification, adoption, changing applicability, suspension and renewed investigation. This is not a mandatory market law or a replacement for SPEC-006 lifecycle states.

| SPEC-006 state | Competitive interpretation |
|---|---|
| CANDIDATE | A method or local Delta is proposed; no operational permission |
| UNDER_VALIDATION | Frozen version evaluated under a protected protocol |
| QUALIFIED_ACTIVE | Eligible only within its independently qualified scope and risk controls |
| SUSPENDED | Operational eligibility withdrawn pending evidence review |
| RETIRED | Terminal version; components remain research-addressable |

Branching is a lineage event, not a lifecycle state. A child receives a new immutable identity/version and no inherited qualification. A parent may remain eligible in a separately supported scope; suspension is a distinct governance decision. A suspended method may return only through the applicable revalidation and authorization procedure. A retired version cannot be silently reactivated. Existing positions follow the predefined exit/risk contract.

A decay alarm is evidence for review, not proof of cause. A candidate explanation is not a trading signal. A new version cannot use the protected population that motivated its design as fresh independent validation.

## 5. Method Decay Localization service

The proposed service receives immutable Method SOS references, complete opportunity ledgers, point-in-time observations, qualification scope and baseline reports. It produces an advisory Decay Assessment with evidence and residual references. It does not directly mutate a method or execute an order.

A useful first decomposition compares recognition coverage, trigger frequency, conditional gross outcomes, execution costs, net outcomes, and abstention frequency. A change in conditional outcome among executed trades may reflect a change in selection rather than degradation. Report both per-opportunity and per-executed-trade measures, alongside coverage and risk. Use comparable opportunity definitions and retain missed, rejected and unknown cases.

A candidate localization path is:

1. Audit data revisions, temporal availability, normalization and execution integrity.
2. Compare frozen method behavior against its qualified scope and prespecified monitoring limits.
3. Localize the earliest supported change in the Event Sentence, Triggering Zone, Impact Channel or execution contract.
4. Call structural, contextual and subject explanations in parallel under a budget.
5. Preserve supporting, opposing and unavailable evidence separately; retain mixed explanations and OTHERS.
6. Issue an advisory review, suspension request or research proposal according to the existing governance contract.
7. Archive the assessment and propose a bounded CDE only when its evidence and falsification plan are explicit.

Monitoring may use rolling estimates, change-point detectors or sequential tests, but thresholds, dependence handling and repeated-testing budgets must be specified in advance. A detector tuned after observing a failure is a discovery artifact, not an independent confirmation of that failure. No universal alarm threshold is proposed.

## 6. Two-Ways CCC and competitive explanations

Construct separate CCC perspectives for stable method applicability, observed decay episodes, and candidate generative mechanisms. A decay episode may include a timing displacement, reduced impact amplitude, changed liquidity or a cost increase. Native evidence and normalization residuals remain accessible; a normalized shape match cannot erase the economically meaningful duration or amplitude of an impact.

For each candidate mechanism, call supporting and opposing evidence independently. SPEC-005 confidence and coverage rules govern any numeric aggregation. An unavailable direction is not zero opposition. A high-support/high-opposition result remains conflict. A low-coverage result remains unresolved even if the observed examples are persuasive. Compositional evidence may combine a market-context CCC, behavior CCC and execution CCC under explicit three-valued logic; unknown inputs must not become affirmative evidence through negation.

The mechanism differential tree can branch by the six families in Section 2, with links for overlapping explanations. A branch should be created because a protected distinction or validated residual justifies it, not merely because a new label is available. Maintain separate phenomenon, mechanism and subject-behavior organizations as specified in EXT-003. The service may learn a useful applicability boundary without resolving the true cause.

## 7. Quantitative laboratory: controlled feedback and observational ambiguity

This laboratory uses a deliberately simple structural model, not historical market data. Adoption p lies in [0,1]. All quantities are synthetic payoff units per opportunity. A method executes one unit in each opportunity; no portfolio compounding, leverage, fill uncertainty or strategic order placement is modeled.

Define gross opportunity g = 1.2 + a*p - b*p - d, execution cost c = 0.2 + k*p + e, and net utility u = g-c. Parameters a and b are stipulated positive-feedback and compression coefficients, d an external gross-outcome loss, k adoption-related cost sensitivity, and e an external cost increment. These are separate experimental controls, not estimated causal effects. The laboratory does not model how adoption arises.

| Scenario | a | b | d | k | e | Net at p=0 | Net at p=0.5 | Net at p=1 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Stable | 0 | 0 | 0 | 0 | 0 | 1.00 | 1.00 | 1.00 |
| Compression | 0 | 1.2 | 0 | 0.4 | 0 | 1.00 | 0.20 | -0.60 |
| Reinforcement | 0.8 | 0 | 0 | 0.4 | 0 | 1.00 | 1.20 | 1.40 |
| Execution-only | 0 | 0 | 0 | 1.6 | 0 | 1.00 | 0.20 | -0.60 |

Compression and execution-only have identical net curves, but different gross and cost components. At p=0.5, compression has gross 0.60 and cost 0.40; execution-only has gross 1.20 and cost 1.00. An execution ledger distinguishes these stipulated mechanisms; net utility alone cannot. Even gross and cost evidence cannot generally identify causality: an external shock d=0.6 and e=0.2 at p=0.5 reproduces the compression observation exactly. Independent evidence or controlled intervention is needed.

For compression the zero-net boundary is p=0.625. If a hypothetical prespecified review floor is 0.25, review is triggered when p>0.46875. Neither boundary is a recommended trading threshold. The positive-feedback case demonstrates why adoption does not necessarily imply decay.

A paired simulator experiment can hold external shocks fixed while varying adoption or feedback response. This estimates a contrast within the simulator, not a real-market causal effect. A later factorial experiment should vary adoption, latency, exogenous regime, resource limits and feedback strength independently, then test interactions and held-out mechanisms.

## 8. Executable reference fixture

Save the following Python 3 standard-library block as a local script. Decimal arithmetic makes the deliberately constructed equality checks exact. The script tests numerical and governance logic only, not runtime conformance or empirical validity.

```python
from decimal import Decimal as D

ZERO = D('0')
ONE = D('1')

def outcome(p, a='0', b='0', d='0', k='0', e='0'):
    p, a, b, d, k, e = map(D, (p, a, b, d, k, e))
    if not ZERO <= p <= ONE or min(a,b,d,k,e) < ZERO:
        raise ValueError('invalid synthetic parameters')
    gross = D('1.2') + (a-b)*p-d
    cost = D('0.2') + k*p+e
    return gross, cost, gross-cost

scenarios = {
    'stable': {},
    'compression': {'b':'1.2','k':'0.4'},
    'reinforcement': {'a':'0.8','k':'0.4'},
    'execution_only': {'k':'1.6'},
}
ps = ['0','0.5','1']
curves = {n:[outcome(p, **kw)[2] for p in ps]
          for n,kw in scenarios.items()}
assert curves['stable'] == list(map(D,['1','1','1']))
assert curves['compression'] == list(map(D,['1','.2','-.6']))
assert curves['reinforcement'] == list(map(D,['1','1.2','1.4']))
assert curves['compression'] == curves['execution_only']
c = outcome('.5', **scenarios['compression'])
x = outcome('.5', **scenarios['execution_only'])
assert c == tuple(map(D,['.6','.4','.2']))
assert x == tuple(map(D,['1.2','1','.2']))
assert c == outcome('.5', d='.6', e='.2')
assert outcome('.625', **scenarios['compression'])[2] == ZERO
assert outcome('.46875', **scenarios['compression'])[2] == D('.25')

def review(net, floor=D('.25')):
    return 'UNKNOWN' if net is None else ('REVIEW' if net < floor else 'NO_ALARM')
assert review(c[2]) == 'REVIEW'
assert review(None) == 'UNKNOWN'
assert review(D('.25')) == 'NO_ALARM'

def admissible(records, cutoff):
    return [r for r in records if r['event'] <= cutoff and r['available'] <= cutoff]
records = [{'id':'context','event':2,'available':3},
           {'id':'adoption_proxy','event':2,'available':4}]
assert [r['id'] for r in admissible(records,3)] == ['context']

def qualify(gates):
    if len(gates)!=7 or any(g not in {'PASS','FAIL','INCONCLUSIVE'} for g in gates):
        raise ValueError('seven valid gates required')
    return 'FAIL' if 'FAIL' in gates else ('INCONCLUSIVE' if 'INCONCLUSIVE' in gates else 'PASS')
assert qualify(['PASS']*6+['FAIL']) == 'FAIL'
assert qualify(['PASS']*6+['INCONCLUSIVE']) == 'INCONCLUSIVE'
assert qualify(['PASS']*7) == 'PASS'
for n, values in curves.items():
    print(n, ', '.join(str(v) for v in values))
print('EXT-004: 16 core assertions PASS')
```

The review function is intentionally advisory. NO_ALARM is not proof of continued qualification. The qualification function aggregates gate results but does not evaluate their evidence. No real method is admitted by this fixture.

## 9. Competitive method branching and stopping

A decay investigation may yield alternative Deltas: a narrower scope, a revised trigger timing, a protected duration feature, a different execution assumption or a context predicate. Each proposal records parent, affected components, preconditions, expected effect, counterexamples, evaluation protocol and rollback reference. Changes to risk or execution require their own review; an adaptive branch cannot bypass a safety control.

Compare a frozen parent, candidate child and abstention baseline on the same fresh opportunities with equal cost assumptions. Evaluate opportunity coverage and tail risk, not merely the mean of selected successful cases. If a child is proposed after viewing the challenge set, that set becomes development evidence for the child. If no protected evidence remains, stop and archive the residual. Repeated branching without fresh evidence is not growing intelligence.

A suspension policy may be triggered by a prespecified risk breach before causal attribution is complete. Re-entry requires a supported applicability scope, fresh evidence and the applicable qualification process. Do not infer re-entry solely from an apparent recovery in a rolling statistic. A retired component can seed a new candidate through IBMT, with source provenance and explicit negative-transfer checks.

## 10. Candidate interfaces and Brain Unit responsibilities

The following is a research-level extension to SPEC-008, not a new normative schema.

| Object | Required research content |
|---|---|
| DecayAssessment | assessment ID, method version, scope, cutoff, monitoring policy, observed change, uncertainty, evidence and residual references |
| MechanismCandidate | hypothesis ID, mechanism family, supporting/opposing evidence, coverage, competing hypotheses, identifiability limitations |
| CompetitiveContext | point-in-time observations, proxy definitions, provenance, availability, missingness, protected features |
| EvolutionProposal | parent and candidate references, bounded Delta, affected contracts, expected benefit, falsification plan, rollback reference |
| GovernanceDecision | authorized role, decision time, scope, lifecycle transition, reason, validation references |

BU-01/02 preserve time and event evidence; BU-03/04 preserve native comparability and audit encoding omissions; BU-05 proposes methods; BU-06 investigates two-way evidence and decay; BU-07 independently evaluates execution and qualification; BU-08 freezes and archives versions and decisions; BU-09 localizes residuals and proposes CDE. Human governance or an explicitly authorized policy owns operational decisions. The discovery service cannot grant itself qualification.

## 11. AMSIL competitive research experiments

Extend the proposed AMSIL laboratory of EXT-003 with controlled adoption and response experiments. The simulator maintains latent ground truth separately from the learner's observable evidence. All agents operate under stated lawful, bounded research policies; the objective is robustness and understanding, not manipulation of real markets.

| Experiment | Controlled change | Primary evaluation |
|---|---|---|
| CD-01 | Exogenous regime shift, no adaptation | False competitive attribution rate |
| CD-02 | Adoption increases with fixed response | Decay detection and capacity sensitivity |
| CD-03 | Adaptive response with fixed adoption | Mechanism candidate coverage and delay |
| CD-04 | Positive versus negative feedback | Sign discrimination, false alarms |
| CD-05 | Execution friction versus gross compression | Localization accuracy under matched net curves |
| CD-06 | Focal agent impact enabled/disabled | Price-taker approximation error |
| CD-07 | Hidden or delayed context | Abstention and uncertainty calibration |
| CD-08 | Recovery, recurrence and novel mechanisms | Revalidation cost, branch stability, unknown handling |

Use paired random seeds where meaningful, independent scenario families, protected evaluation and multiple repetitions. Avoid treating simulator-specific labels as general market truth. Record simulator assumptions and version, and include misspecified and unseen mechanisms. A learned detector that merely memorizes the simulator is a failed transfer result.

## 12. Comparative evaluation and falsification

Compare six arms with matched observation access, candidate budgets and evaluation windows: fixed method; periodic retraining; generic drift detector with suspension; structural residual localization; structural localization plus subject/context evidence; and the latter plus bounded CDE and a persistent method registry. Include simple abstention and static baselines. Separate the benefit of additional data from the benefit of organization by running matched-information comparisons. Report compute, information cost and human intervention as well as performance.

Trading scorecard: net per opportunity, conditional net per execution, coverage, costs, drawdown under an explicit capital model, and risk-adjusted measures only when sample size and assumptions permit. Method-learning scorecard: detection delay, false alarm rate, mechanism candidate recall and set size, false attribution, correct abstention, time to falsification, branch cost, recurrence recognition, negative transfer, and reuse of archived evidence. For unknown ground truth, report evidence consistency and uncertainty rather than fabricated localization accuracy.

| Hypothesis | Proposed falsification condition |
|---|---|
| CD-H01: component localization improves decay diagnosis | No improvement over net-only detection at matched false alarm rate |
| CD-H02: independent opposition reduces false attribution | No reduction or unacceptable loss of mechanism coverage |
| CD-H03: context/subject evidence improves applicability governance | No fresh-sample improvement after acquisition cost and coverage are accounted for |
| CD-H04: bounded CDE improves adaptation efficiency | Full retraining matches or exceeds utility and learning cost under matched budgets |
| CD-H05: abstention improves robustness in ambiguous regimes | Prespecified risk/utility trade-off worsens relative to baseline |
| CD-H06: archived failures reduce repeated exploration | No reduction in repeated failed proposals or discovery cost |
| CD-H07: feedback-aware simulation reveals price-taker limitations | No useful predictive distinction on held-out simulator regimes |
| CD-H08: competitive learning transfers across domains | Transferred components fail against domain-native baselines or introduce negative transfer |

These are directional hypotheses, not numerical claims. Freeze operational endpoints, minimum meaningful effects, uncertainty intervals and multiple-testing procedures before evaluation. Report negative and inconclusive outcomes.

## 13. Staged implementation and explicit residuals

MVP-0/1: retain complete opportunity and execution ledgers, native evidence, and simple monitoring; do not infer actors. MVP-2: archive failure and competing residuals, implement advisory suspension and bounded branch proposals with independent validation. MVP-3: audit encoding recall for rare decay episodes; preserve opposing evidence and native fallback. MVP-4: introduce point-in-time context and subject plugins and compare against fixed-information baselines. Advanced ACMI/AMSIL: simulate endogenous adoption, strategic adaptation and focal impact, then investigate transfer under independently supported assumptions.

Open residuals include causal identifiability, unreliable adoption proxies, overlapping outcomes, nonstationary thresholds, delayed observations, selection effects, capacity estimation, simulator misspecification, repeated testing, validation exhaustion, and governance of adaptive risk controls. Actual actor identification, live execution, persistent autonomous learning, and empirical profitability are outside this release. No result in the synthetic fixture establishes a real-world mechanism or advantage.

## 14. Research relay and cross-domain relevance

This extension and EXT-003 seed the proposed **Adversarial and Competitive Method Intelligence (ACMI)** program. MI-SESI retains the market-specific contracts and minimal experiments; ACMI may develop general multi-subject method decay, inverse intelligence, competition and reflexivity. In security, defensive methods may lose utility as adversaries adapt; in robotics, interacting agents may change each other's feasible trajectories; in AI agent ecosystems, shared methods may create correlated failures. Transfer the diagnostic and qualification architecture, not the market-specific payoff equation. AI Geometrics may use related decay localization for changing instruments, sampling policies and exploration environments, but strategic reflexivity is not automatically present in geological processes.

Related MI-SESI reading paths:

- [MI-SESI-010 — Residual-Driven Method Evolution](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md)
- [MI-SESI-011 — Subject Intervention and Competitive Intelligence](../papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md), [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md), [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-006 — Independent Execution and Validation Lab](../examples/EX-006-Independent-Execution-and-Validation-Lab.md), [EX-007 — Subject Intervention and Method Branching](../examples/EX-007-Subject-Intervention-and-Method-Branching.md), [EX-008 — End-to-End Growing Method Intelligence Lab](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md)
- [EXT-002 — Residual-Driven Companion Information Integration](EXT-002-Residual-Driven-Companion-Information-Integration.md), [EXT-003 — Adversarial Market and Inverse Subject Intelligence](EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md)

Related research programs include [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [ASSI](https://github.com/sizhet/Adversarial-Structural-Security-Intelligence), and [SSICR](https://github.com/sizhet/Strategic-Structural-Intelligence-and-Competitive-UIRTU-Relay). These are conceptual research connections, not independent empirical support. Conventional comparison families include concept drift, sequential change detection, market impact and capacity models, adaptive markets, and multi-agent simulation; detailed literature verification is deferred to the related-work research asset.

## 15. Conclusion

A method's success may change the environment in which it succeeds. A growing intelligence system should therefore learn the conditions of method validity, the mechanisms and uncertainty of decay, and the governance of suspension, revalidation and evolution. Competitive adaptation is one possible explanation, not the default explanation for every failure. Preserve the distinction between observed degradation, inferred mechanism, actor attribution and operational permission.

**Learn not only how a method works, but how its use may change the conditions under which it works. Preserve failure as intelligence, and require fresh evidence before granting renewed permission to act.**
