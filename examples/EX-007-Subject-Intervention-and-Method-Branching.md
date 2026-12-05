# EX-007 — Subject Intervention and Method Branching

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Synthetic executable laboratory; market validation pending  
**License:** Apache-2.0

## 1. Purpose and research question

Can a growing method intelligence system respond to changes in the behavior of market participants without pretending to know their identities or intentions? This laboratory implements a small, deterministic slice of the proposed Adversarial Market and Subject Intelligence Laboratory (AMSIL). It connects a failed breakout method to competing explanations, point-in-time subject evidence, confidence control, candidate branching and independent falsification.

The laboratory is not a strategy recommendation or a market manipulation simulator. It tests the observer and method governance, not the design of adversarial trading tactics. Subject intervention includes ordinary lawful allocation, liquidity provision and risk management. A directional effect is not proof of strategic intent or unlawful conduct.

**Behavior first, identity later.** Even a useful behavioral classification need not identify a participant. A candidate explanation is not a causal finding.

Related: [MI-SESI-011](../papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md), [MI-SESI-010](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md).

## 2. Frozen experimental contract

| Item | Laboratory policy |
|---|---|
| Object | One synthetic instrument, one breakout Event Sentence |
| Native pattern | Prices 100, 101, 100.5, 102 at ticks 0–3 |
| Decision cutoff | Tick 3; only observations available by that tick |
| Impact window | Five subsequent ticks, ending at tick 8 |
| Expected impact | +1.0%, inherited development estimate, not calibrated forecast |
| Investigation threshold | Absolute signed residual >= 1.2 percentage points |
| Execution | Abstract one-unit exposure; outcome is a supplied synthetic net return |
| Subject observation | Optional liquidity-stress indicator and benchmark return |
| Evidence thresholds | High 0.60; low 0.30, inclusive |
| Budget | Three explanation candidates, two branch proposals, one fresh challenge |
| Qualification | No live authorization; seven gates required under SPEC-007 |

The price prefix is shared by all episodes. The simulator's mechanism label is held separately and never passed to the decision function. The supplied outcomes are not derived from an order book or executable fills. No future outcome or simulator label is an online feature. All thresholds are laboratory choices, not learned market parameters.

## 3. Fixture A — Phenomenon versus generative mechanism

| Episode | Observable prefix | Latent simulator mechanism (audit only) | Five-bar impact |
|---|---|---|---:|
| A | 100,101,100.5,102 | Allocation | +1.0% |
| B | 100,101,100.5,102 | Liquidity change | -0.6% |
| C | 100,101,100.5,102 | Broad environment | -0.6% |
| D | 100,101,100.5,102 | Stochastic variation | -0.6% |

All four belong to the same candidate Phenomenon CCC under exact prefix comparison. The mechanism labels are different, and the impact channels need not agree. B, C and D are observationally indistinguishable using the prefix and final outcome alone. No deterministic inverse function of those observations can correctly distinguish all three mechanisms.

Maintain three separately versioned organizations:

- Phenomenon CCC: observed pattern and native metric perspective.
- Generative Mechanism CCC: candidate causal explanations with explicit assumptions and counterexamples.
- Subject Behavior CCC: observed behavioral signatures and their permitted variation, not personal identities.

Relations between these organizations are many-to-many. Do not merge mechanism classes because their encoded patterns coincide. Do not split the phenomenon CCC merely because impact differs. A joint trigger-impact method may need a narrower applicability scope instead.

![Subject intervention and method branching](../figures/Fig-010-Subject-Intervention-and-Method-Branching.png)

## 4. Fixture B — Residual and competing explanations

Reuse the numerical example in MI-SESI-011. The expected impact is +1.0%; B realizes -0.6%. Signed residual = -0.6 - 1.0 = -1.6 percentage points. Its magnitude exceeds 1.2, initiating investigation after tick 8, not at the original trigger.

| Hypothesis | Support | Opposition | Disposition |
|---|---:|---:|---|
| H1 Broad environmental change | 0.75 | 0.20 | PLAUSIBLE |
| H2 Subject-directed liquidity change | 0.65 | 0.55 | UNRESOLVED |
| H3 Ordinary statistical variation | 0.35 | 0.40 | UNRESOLVED |

These scores are supplied uncalibrated evidence summaries, not estimated probabilities. They do not sum to one. H2 has substantial opposition even though it is below the high threshold. Do not label it as established or as a high/high conflict. If both scores reach 0.60, record CONFLICT. If both are <= 0.30, record UNKNOWN; missing or insufficient evidence is also UNKNOWN. High opposition and low support reject a candidate only within the tested scope. All intermediate combinations remain unresolved.

Structural residuals (segmentation, metric, normalization), contextual residuals (benchmark or events) and subject intervention residuals may coexist. A fourth OTHERS slot retains explanations not yet represented. The investigation budget does not imply completeness. The three scored hypotheses do not exhaust possible causes.

## 5. Fixture C — Point-in-time observation and abstention

Use optional stress and benchmark observations with independent availability ticks. An observation with event tick 2 but availability tick 4 is not available at cutoff 3. A retrospective investigation at tick 8 may use it, but must not rewrite the historical decision.

| Observation | Event tick | Available tick | Usable at cutoff 3? |
|---|---:|---:|---|
| Benchmark return -0.8% | 2 | 3 | Yes |
| Liquidity stress 0.85 | 2 | 4 | No |
| Impact -0.6% | 8 | 8 | No |

A frozen subject-aware control policy may abstain when a required indicator is missing, or when observed stress exceeds its permitted bound. This is an applicability and risk control, not evidence of an identified adversary. Preserve the original trigger, abstention reason, missing evidence and subsequent observation as separate records.

## 6. Fixture D — Branch proposals and fresh falsification

Propose two sibling CDE branches from M0, the unchanged parent. M1 requires benchmark return >= -0.5%; M2 requires liquidity stress <= 0.60. Both require the respective feature to be available at decision cutoff. All policies are frozen before the challenge. Neither branch inherits qualification.

| Development episode | Benchmark % | Stress | Net outcome % |
|---|---:|---:|---:|
| D1 | 0.2 | 0.2 | 1.0 |
| D2 | -0.8 | 0.8 | -0.6 |
| D3 | -0.7 | 0.3 | -0.8 |
| D4 | 0.1 | 0.9 | -0.4 |

| Fresh challenge episode | Benchmark % | Stress | Net outcome % |
|---|---:|---:|---:|
| T1 | 0.1 | 0.2 | -0.8 |
| T2 | -0.8 | 0.2 | 1.0 |
| T3 | 0.2 | 0.9 | -0.6 |
| T4 | -0.9 | 0.9 | -0.4 |

All features in these tables are available at tick 3. All outcomes mature at tick 8. Episodes are independent synthetic scenarios, not consecutive trades. Compare total opportunity-normalized net outcome: sum of accepted episode returns divided by all four opportunities, assigning zero to abstention. This is not portfolio return. Also report accepted count and conditional mean; do not hide reduced coverage.

| Policy | Development accepted | Development opportunity mean % | Challenge accepted | Challenge opportunity mean % |
|---|---:|---:|---:|---:|
| M0 parent | 4 | -0.20 | 4 | -0.20 |
| M1 benchmark | 2 | 0.15 | 2 | -0.35 |
| M2 liquidity | 2 | 0.05 | 2 | 0.05 |
| Abstain all | 0 | 0 | 0 | 0 |

M1 improves development performance but fails fresh comparison against the parent and abstention. M2 passes the toy comparative screen but remains inconclusive for qualification: four scenarios cannot establish robustness, evidence adequacy or market utility. The fresh challenge is hand-authored and separated in the reference procedure, not an independently administered holdout. Once examined, it becomes development evidence for subsequent proposals.

## 7. Residual object and method lineage

Illustrative projection of SPEC-008 and SPEC-006 objects (not complete normative serialization):

```yaml
residual_utn: lab:residual:impact-B
version: 1
method_ref: lab:method:M0@1
available_at: 8
expected_impact_pct: 1.0
observed_impact_pct: -0.6
signed_residual_pp: -1.6
candidate_explanations: [H1, H2, H3, OTHERS]
identity_status: unknown
localization_status: unresolved
proposed_branch_refs: [lab:method:M1@1, lab:method:M2@1]
```

M1 changes context eligibility; M2 changes subject-aware eligibility. Both retain the original pattern, impact horizon and execution assumptions. Record parent reference, changed field, rationale, evidence cutoff, frozen policy, validation record and remaining residuals. Branching is a lineage event, not a lifecycle state. M1 and M2 remain candidates after the laboratory. A qualified parent could be suspended under its existing risk policy, but the synthetic M0 is not qualified in the first place. Do not manufacture a qualified parent to demonstrate suspension.

## 8. Subject Intelligence plugin and BU calling path

| BU | Responsibility in this laboratory |
|---|---|
| BU-01 | Timestamped price and optional context observations |
| BU-02 | Breakout Event Sentence |
| BU-03 | Phenomenon CCC and separate behavior perspectives |
| BU-04 | Candidate calling; native verification required in full system |
| BU-05 | Propose bounded eligibility changes |
| BU-06 | Competing evidence, uncertainty and abstention |
| BU-07 | Frozen challenge comparison; no automatic qualification |
| BU-08 | Archive candidate lineage and validation status |
| BU-09 | Residual localization and CDE proposals |

Plugin input: method reference, observation snapshot, decision cutoff, permitted feature types and budget. Output: candidate behavior references, supporting/opposing evidence references, missing evidence, confidence disposition, residual references and suggested investigation. Identity and intent remain unknown unless independently established. Plugin output cannot authorize execution or change method versions. The full common calling envelope and typed evidence objects remain governed by SPEC-008.

## 9. Python reference implementation

Save the following block as `ex007.py` and run `python ex007.py`. Python 3.10+; standard library only. The code is a deterministic observer fixture, not a full simulator, CCC engine or broker.

```python
from dataclasses import dataclass
from decimal import Decimal as D

@dataclass(frozen=True)
class Observation:
    value: D
    event_tick: int
    available_tick: int

    def as_of(self, cutoff):
        if self.event_tick <= self.available_tick <= cutoff:
            return self.value
        return None

@dataclass(frozen=True)
class Episode:
    key: str
    benchmark: Observation
    stress: Observation
    outcome: Observation

@dataclass(frozen=True)
class Policy:
    key: str
    parent: str | None = None
    feature: str | None = None
    bound: D | None = None

    def decide(self, episode, cutoff=3):
        if self.key == 'ABSTAIN':
            return 'ABSTAIN'
        if self.feature is None:
            return 'EXECUTE'
        value = getattr(episode, self.feature).as_of(cutoff)
        if value is None:
            return 'UNKNOWN'
        ok = value >= self.bound if self.feature == 'benchmark' else value <= self.bound
        return 'EXECUTE' if ok else 'ABSTAIN'

def evidence_state(s, o, adequate=True):
    if not adequate or s is None or o is None:
        return 'UNKNOWN'
    if not (0 <= s <= 1 and 0 <= o <= 1):
        raise ValueError('invalid evidence score')
    hi, lo = D('.60'), D('.30')
    if s >= hi and o >= hi:
        return 'CONFLICT'
    if s >= hi and o <= lo:
        return 'PLAUSIBLE'
    if o >= hi and s <= lo:
        return 'REJECTED'
    if s <= lo and o <= lo:
        return 'UNKNOWN'
    return 'UNRESOLVED'

def ep(key, benchmark, stress, outcome, stress_available=3):
    return Episode(key, Observation(D(benchmark), 2, 3),
                   Observation(D(stress), 2, stress_available),
                   Observation(D(outcome), 8, 8))

P = (Policy('M0'), Policy('M1', 'M0', 'benchmark', D('-.5')),
     Policy('M2', 'M0', 'stress', D('.60')), Policy('ABSTAIN'))
DEV = (ep('D1','.2','.2','1'), ep('D2','-.8','.8','-.6'),
       ep('D3','-.7','.3','-.8'), ep('D4','.1','.9','-.4'))
TEST = (ep('T1','.1','.2','-.8'), ep('T2','-.8','.2','1'),
        ep('T3','.2','.9','-.6'), ep('T4','-.9','.9','-.4'))

def evaluate(policy, population):
    if not population or len({e.key for e in population}) != len(population):
        raise ValueError('empty or duplicate population')
    decisions = [(e, policy.decide(e)) for e in population]
    accepted = [e.outcome.as_of(8) for e, decision in decisions
                if decision == 'EXECUTE']
    if any(v is None for v in accepted):
        raise ValueError('immature outcome')
    total = sum(accepted, D(0))
    return len(accepted), total / len(population), (total / len(accepted) if accepted else None)

# A: identical observable prefix; no unique inverse.
prefix = (100, 101, 100.5, 102)
audit_truth = {'A':'allocation', 'B':'liquidity', 'C':'environment', 'D':'stochastic'}
observed = {k:(prefix, D('1') if k == 'A' else D('-.6')) for k in audit_truth}
assert len({v[0] for v in observed.values()}) == 1
assert observed['B'] == observed['C'] == observed['D']
assert len({audit_truth[k] for k in ('B','C','D')}) == 3

# B: signed residual and two-way evidence.
residual = D('-.6') - D('1.0')
assert residual == D('-1.6') and abs(residual) >= D('1.2')
assert evidence_state(D('.75'), D('.20')) == 'PLAUSIBLE'
assert evidence_state(D('.65'), D('.55')) == 'UNRESOLVED'
assert evidence_state(D('.35'), D('.40')) == 'UNRESOLVED'
assert evidence_state(D('.60'), D('.60')) == 'CONFLICT'
assert evidence_state(D('.30'), D('.30')) == 'UNKNOWN'
assert evidence_state(D('.20'), D('.70')) == 'REJECTED'
assert evidence_state(D('.75'), None) == 'UNKNOWN'
assert evidence_state(D('.75'), D('.20'), False) == 'UNKNOWN'

# C: delayed and future observations cannot enter a decision.
late = ep('late','-.8','.85','-.6',4)
assert late.stress.as_of(3) is None
assert late.stress.as_of(8) == D('.85')
assert late.outcome.as_of(3) is None
assert P[2].decide(late) == 'UNKNOWN'
assert P[2].decide(late, 8) == 'ABSTAIN'  # retrospective only
assert P[2].decide(late) == 'UNKNOWN'  # original decision unchanged
assert Observation(D(1), 4, 3).as_of(3) is None

# D: frozen sibling branches; fresh challenge evaluated once.
assert not ({e.key for e in DEV} & {e.key for e in TEST})
expected_dev = [(4,D('-.20')), (2,D('.15')), (2,D('.05')), (0,D(0))]
expected_test = [(4,D('-.20')), (2,D('-.35')), (2,D('.05')), (0,D(0))]
for p, a, b in zip(P, expected_dev, expected_test):
    dev, test = evaluate(p, DEV), evaluate(p, TEST)
    assert dev[:2] == a and test[:2] == b
    print(p.key, 'development', dev, 'challenge', test)
assert P[1].parent == P[2].parent == 'M0'
assert evaluate(P[1], TEST)[1] < evaluate(P[0], TEST)[1]
assert evaluate(P[2], TEST)[1] > evaluate(P[3], TEST)[1]
# No complete seven-gate validation has been performed.
for p in P[1:3]:
    gates = ['INCONCLUSIVE'] * 7
    gates[4] = 'FAIL' if p.key == 'M1' else 'INCONCLUSIVE'
    qualified = all(g == 'PASS' for g in gates)
    assert not qualified
print('EX-007 core assertions: PASS')
```

## 10. Conformance and falsification matrix

| ID | Test | Expected | Coverage |
|---|---|---|---|
| T01 | Identical prefixes | Same phenomenon group | Executable |
| T02 | Different latent mechanisms | Non-identifiability retained | Executable |
| T03 | Signed residual | -1.6 pp; investigation | Executable |
| T04 | High support, low opposition | Plausible only | Executable |
| T05 | Intermediate opposition | Unresolved | Executable |
| T06 | High/high evidence | Conflict | Executable |
| T07 | Low/low or missing evidence | Unknown | Executable |
| T08 | Delayed feature | Not available | Executable |
| T09 | Future outcome | Not available | Executable |
| T10 | Retrospective observation | No historical rewrite | Executable |
| T11 | Parent/child lineage | Separate sibling policies | Executable |
| T12 | Fresh comparison | M1 fails; M2 toy improvement | Executable |
| T13 | Qualification | Neither child qualified | Executable |
| T14 | Full plugin authorization | Cannot grant execution | Design only |
| T15 | Protected holdout administration | Independent access control | Design only |
| T16 | Real subject identification | Independent evidence required | Design only |

These tests exercise selected principles of SPEC-004 through SPEC-008. They do not constitute full conformance certification. The fixture's identity separation is conceptual and by function signature, not a security boundary.

## 11. Dual evaluation and interpretation

Trading scorecard: opportunity mean, conditional mean, accepted count and abstention count. Method-learning scorecard: residual detected, competing explanations retained, two candidate branches generated by design, one branch falsified by the toy comparative screen, zero qualified branches. No measured discovery latency, autonomous branch generation or causal attribution accuracy is claimed.

A negative outcome does not by itself establish method decay. A decay investigation should compare sampling variation, environmental change, crowding, competitive adaptation, execution costs and self-induced market impact. The current experiment does not discriminate those sources. In a future system, suspension should depend on a predeclared risk policy and sufficient evidence, not a single unfavorable return unless that policy explicitly requires it.

## 12. Next-stage AMSIL experiments

Extend the fixture to independently generated multi-agent streams with allocation, liquidity, trend, risk-control, adaptive and stochastic agents. Separate simulator truth from observer inputs through access control. Use matched non-adversarial controls, multiple random seeds, unseen simulator configurations and frozen inference policies. Evaluate detection delay, false alarms, candidate-set coverage, abstention quality, mechanism confusion, branch validation rate and computational cost. Include mixed mechanisms, missing data and changes in agent population. Compare price-only, price-plus-context and subject-aware policies at matched budgets. Do not treat synthetic mechanism recovery as proof of real-market identifiability.

## 13. Explicit residuals and relay opportunities

- No actual market, order-book or participant data; no participant identity or intent inference.
- Scores and branches are supplied by the designer; autonomous Two-Ways CCC construction and CDE proposal generation remain open.
- No full execution model, statistical power analysis, or independently administered protected dataset.
- Subject indicators may be proxies for contextual change; causal identification remains unresolved.
- Explore adversarial normalization: preserve duration, amplitude and behavioral distinctions that shape-only encoding could erase.
- Relay the broader methodology to the proposed ACMI research program and AMSIL laboratory without making them prerequisites for MI-SESI MVP-0.

## 14. Related assets and conclusion

- [EX-005 — Two-Ways Triggering Method Learning](EX-005-Two-Ways-Triggering-Method-Learning.md)
- [EX-006 — Independent Execution and Validation](EX-006-Independent-Execution-and-Validation-Lab.md)
- [EX-008 — End-to-End Growing Method Intelligence](EX-008-End-to-End-Growing-Method-Intelligence-Lab.md) (planned)
- [SPEC-006 — Trading Method SOS](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [EXT-003 — Adversarial Market and Inverse Subject Intelligence](../extensions/EXT-003-Adversarial-Market-and-Inverse-Subject-Intelligence.md) (planned)
- [EXT-004 — Competitive Method Decay and Reflexivity](../extensions/EXT-004-Competitive-Method-Decay-and-Reflexivity.md) (planned)

**Subject intelligence should first improve the governance of method applicability, uncertainty and failure. Attribution and qualification require their own independent evidence.**

A growing system need not solve every inverse problem to benefit from subject-aware intelligence. It must preserve uncertainty, recognize when to abstain, and convert unresolved failures into bounded, falsifiable research directions.
