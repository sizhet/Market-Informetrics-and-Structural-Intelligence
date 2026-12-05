# EX-004 — Traditional Pattern Imitation and Falsification

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Synthetic laboratory example; executable reference fixture, not market validation  
**License:** Apache-2.0

## 1. Objective

This laboratory demonstrates how an inherited human trading pattern becomes a callable, falsifiable and evolving Method Intelligence Asset. It follows MI-SESI-008 and uses the head-and-shoulders pattern as a vocabulary seed, not as an established profitable rule. The experiment separates structural imitation, trigger recognition, economic outcome labeling, residual localization and independent qualification.

The primary question is whether a human-supplied structure can reduce the cost of initial discovery without imposing its historical conclusions on native intelligence. A secondary question is whether a localized failure can generate a bounded candidate branch rather than require wholesale rejection of the inherited asset.

All prices, episodes and outcomes below are synthetic. No live trading, market-data access or investment recommendation is involved.

## 2. Interfaces and responsibility boundaries

| BU | Laboratory responsibility | Output |
|---|---|---|
| BU-01/02 | Express landmarks and events | Event Sentence with native references |
| BU-03 | Organize geometric neighborhoods | Candidate pattern CCC and Differential Tree |
| BU-04 | Call and verify similar structures | Native verification record |
| BU-05 | Propose trigger and method | Candidate Method SOS |
| BU-06 | Call support and opposition | Evidence populations and residuals |
| BU-07 | Independently evaluate frozen method | Qualification report, not supplied by this lab |
| BU-08 | Archive versions and evidence | Candidate registry record |
| BU-09 | Propose bounded CDE change | Child candidate and validation request |

The LLM may translate human terminology into candidate landmarks, propose tolerances and suggest counterexamples. Its interpretation is a proposal with provenance, not a market observation. The deterministic reference implementation below makes the proposed interpretation inspectable. It does not implement all nine BUs.

![Human-seeded and native discovery](../figures/Fig-008-Human-Seeded-and-Native-Method-Discovery.png)

*Planned illustration; not an empirical result.*

## 3. Fixture A — inherited geometry

Reuse the five landmarks from MI-SESI-008. Times are abstract equally spaced ticks, not exchange timestamps.

| Landmark | A | B | C | D | E | F |
|---|---:|---:|---:|---:|---:|---:|
| Tick | 0 | 1 | 2 | 3 | 4 | 5 |
| Price | 105 | 100 | 110 | 101 | 106 | 101 |
| Role | Left shoulder | Left trough | Head | Right trough | Right shoulder | Trigger observation |

The five-landmark Event Sentence is `Peak → Trough → Higher Peak → Trough → Peak`. Its source is a synthetic observation sequence; the human pattern name is a separate annotation. The native range is 10. Shoulder mismatch is 1/10 = 0.10; head prominence above the higher shoulder is 4/10 = 0.40. The neckline slope is (101−100)/(3−1) = 0.5 price units per tick. Its extrapolated value at F is 102. Penetration is (102−101)/10 = 0.10.

For this lab only, the supplied landmarks are candidate landmarks with explicit availability. E is confirmed at F by the downward observation. A through D are assumed confirmed by their next landmark; A's left context is supplied as an assumption, not inferred from this truncated series. A production detector must verify both sides of each extremum and retain the raw intermediate observations. No retrospective pivot may be treated as known before confirmation.

## 4. Frozen imitation policy P0

The following tolerances are invented laboratory parameters, not historical trading standards. Freeze them before inspecting the outcomes.

| Feature | Acceptance rule |
|---|---|
| Time order | Strictly increasing ticks |
| Native range | Positive, finite |
| Geometry | A>B, C>B, C>D, E>D; C>A and C>E |
| Shoulder mismatch / range | ≤ 0.20 |
| Head prominence / range | ≥ 0.25 |
| Duration asymmetry | abs((C−A time)−(E−C time))/(E−A time) ≤ 0.25 |
| Neckline slope magnitude × pattern duration / range | ≤ 0.30 |
| Trigger | Confirmed E and F strictly below extrapolated neckline |
| Trigger zone | First observation after E, at most 1.5 nominal ticks later |

The reference clock has a declared nominal tick of one. Under a permitted global X scaling, the nominal tick scales with the time coordinates. This is a controlled perspective transformation, not permission to ignore actual duration or execution constraints. Raw duration, price range, neckline slope and transformation record remain available. The geometric thresholds are dimensionless, but functional equivalence is not assumed.

The pattern and trigger contracts are separate: a matching shape without a trigger remains a structural match. A trigger is not an order, fill or qualification. An unavailable observation produces UNKNOWN, not a negative economic label.

## 5. Fixture B — active imitation and counterexamples

Apply positive affine transformations to the entire native price sequence and a positive global scaling to time. Under P0, the normalized shape features and trigger penetration should be preserved. Retain the transformed native evidence and the transformation parameters.

| Case | Transformation or change | Expected structural / trigger result |
|---|---|---|
| B1 | Y = 2Y + 30 | Match / trigger |
| B2 | X = 3X + 10, nominal tick = 3 | Match / trigger |
| B3 | Both B1 and B2 | Match / trigger |
| B4 | Replace head C with 106 | Reject / no trigger |
| B5 | Replace F with 102 | Match / no trigger (strict boundary) |
| B6 | Replace F with 103 | Match / no trigger |
| B7 | F unavailable at cutoff | UNKNOWN / no decision |
| B8 | Move F to tick 7 | Match / expired trigger zone |
| B9 | Move E to tick 6 and F to 7 | Reject asymmetric geometry |
| B10 | Duplicate a timestamp | Invalid input |

B1–B3 are positive structural perturbations under the declared policy, not proof of equivalent financial utility. A real short-side execution policy may respond differently to different prices, durations, spreads or borrow availability. B4–B10 distinguish structural rejection, non-trigger, expiration, missing evidence and invalid input. These states must not collapse into one negative CCC.

## 6. Fixture C — Two-Ways economic evidence

Reuse the four hypothetical net outcomes from MI-SESI-008. Each episode has a distinct synthetic identifier and is assumed to satisfy P0. The returns are supplied outcome labels under a hypothetical frozen execution policy; they are not computed fills or backtest results. The additional penetration values are invented pre-decision features for this experiment.

| Episode | Penetration | Net outcome (%) | Evidence direction |
|---|---:|---:|---|
| H1 | 0.12 | +2 | Support |
| H2 | 0.10 | +1 | Support |
| H3 | 0.03 | −1 | Opposition |
| H4 | 0.05 | 0 | Neutral |

Use the strict zero outcome boundary for this fixture, not the ±0.5% policy of SPEC-005 Fixture A. The mean is +0.5%; the support, opposition and neutral counts are 2, 1 and 1. All four belong to the candidate geometric population; only the resolved positive and negative outcomes contribute to their respective economic evidence roles. Neutral remains callable. Unmatured outcomes would remain unresolved.

A positive mean does not eliminate H3. Under a confidence policy requiring two distinct dependence groups per direction, the opposition direction has insufficient groups. Its score is unavailable, not zero. This lab reports counts, not calibrated confidence or probability of profit. It does not assume statistical independence merely because episode identifiers differ.

The evidence structure references the four roles of SPEC-004/005: Positive Triggering CCC, Negative Triggering CCC, Triggering Zone CCC and Impact CCC/Trajectory Channel. Here the first two are candidate evidence populations; the third is represented by P0's zone contract; the fourth has only terminal outcome labels. Full impact trajectories are an explicit leftover, not fabricated from terminal returns.

## 7. Residual localization and Differential Tree

H3 contradicts a universal positive-outcome interpretation of the inherited pattern. Its lower penetration suggests one possible structural distinction. Other explanations include volatility, execution costs, regime, companion information, subject intervention or random variation. No causal conclusion follows from four labels.

A candidate Differential Tree under the penetration perspective is:

```text
Inherited head-and-shoulders geometry (P0)
├── penetration >= 0.08: H1, H2
├── 0 < penetration < 0.08: H3, H4
└── OTHERS / unresolved: missing or incompatible feature evidence
```

The split is chosen after observing discovery labels and is therefore a fitted hypothesis. The original CCC and all excluded occurrences remain recoverable. The tree is a view, not a claim that the split identifies a generative mechanism. A different perspective may reorganize the same episodes.

## 8. Fixture D — CDE branch and fresh falsification

Propose P1 as a child of P0 with one change: require penetration ≥ 0.08 in addition to P0. Preserve geometry, trigger timing, native evidence, outcome definition and hypothetical execution policy. On discovery data P1 retains H1 and H2, with mean +1.5%. It excludes H3 and H4 from its eligible trigger population, not from the parent evidence archive. Zero observed opposition in the selected subset is not proof of safety.

Freeze P1 and introduce a separate synthetic challenge population. These cases are designed counterexamples, not a random independent market sample.

| Episode | Penetration | Net outcome (%) | P0 | P1 |
|---|---:|---:|---|---|
| J1 | 0.11 | −2 | Eligible | Eligible |
| J2 | 0.04 | +2 | Eligible | Excluded |
| J3 | 0.09 | +1 | Eligible | Eligible |
| J4 | 0.02 | −1 | Eligible | Excluded |

P0 has mean 0%; P1 has mean −0.5% on its eligible cases. P1 also misses a favorable outcome J2. The branch does not remove the counterexample and cannot be qualified. The challenge demonstrates why post-selection improvement is not independent evidence. It is not a statistically sufficient rejection of the pattern in real markets.

Archive J1 as a new opposition occurrence and J2 as a missed-opportunity residual relative to the parent. Do not tune P1 on J and then reuse J as an untouched test. A new branch would require a new frozen protocol and fresh evidence. Stop after one delta in this lab.

## 9. Candidate Method SOS and lineage

The following is a compact illustrative projection of SPEC-006, not a complete serialized conformant object. All references are local laboratory aliases.

```yaml
method_utn: lab:method:head-shoulders:P0
version: 0.1.0
source: human_inherited
source_refs: [MI-SESI-008-section-7]
lifecycle_state: candidate
normalization_policy_ref: lab:affine-xy-v1
metric_perspective_ref: lab:geometry-v1
triggering_pattern_ref: lab:five-landmarks-v1
triggering_zone_ref: lab:next-tick-v1
expected_impact_ref: lab:positive-net-outcome-hypothesis
support_refs: [H1, H2]
opposition_refs: [H3]
neutral_refs: [H4]
execution_policy_ref: null
validation_refs: []
qualification_ref: null
residual_refs: [lab:low-penetration-counterexample]
```

P1 has its own UTN, source `hybrid_evolution` (illustrative alias), parent P0, delta record, and candidate state. It cannot inherit qualification. The missing execution contract and full trajectory evidence block independent qualification. The registry must use the complete SPEC-006 schema in production.

The CDE record stores parent, changed predicate, intended effect, protected dependencies, discovery references, challenge references, rollback target P0 and status `not qualified`. Rollback means restoring the prior definition, not activating a trading method. Even if the complete method fails, the landmark vocabulary and geometry functions may remain reusable candidate assets.

## 10. Executable Python reference fixture

Python 3 standard library only. The code tests the declared synthetic geometry, temporal cutoff, evidence classification and one branch. It is not a trading simulator, automatic pivot detector, full CCC engine or complete Method SOS implementation.

```python
from math import isfinite, isclose

BASE = (105, 100, 110, 101, 106, 101)
T = (0, 1, 2, 3, 4, 5)

def recognize(p, t=T, nominal=1, cutoff=5, available=None):
    if len(p) != 6 or len(t) != 6 or nominal <= 0:
        return 'INVALID', None
    if not all(isfinite(v) for v in (*p, *t, nominal, cutoff)):
        return 'INVALID', None
    if any(b <= a for a, b in zip(t, t[1:])):
        return 'INVALID', None
    av = t if available is None else available
    if len(av) != 6 or any(not isfinite(v) for v in av):
        return 'INVALID', None
    if any(a < b for a, b in zip(av, t)):
        return 'INVALID', None
    if any(a > cutoff for a in av):
        return 'UNKNOWN', None
    a,b,c,d,e,f = p
    ta,tb,tc,td,te,tf = t
    r = max(p[:5]) - min(p[:5])
    if r <= 0:
        return 'REJECT', None
    slope = (d-b)/(td-tb)
    neckline = d + slope*(tf-td)
    features = dict(mismatch=abs(a-e)/r,
                    prominence=(c-max(a,e))/r,
                    asymmetry=abs((tc-ta)-(te-tc))/(te-ta),
                    slope_scaled=abs(slope)*(te-ta)/r,
                    penetration=(neckline-f)/r,
                    native_range=r, native_slope=slope,
                    native_duration=te-ta)
    if not (a>b and c>b and c>d and e>d and c>a and c>e
            and features['mismatch'] <= .20
            and features['prominence'] >= .25
            and features['asymmetry'] <= .25
            and features['slope_scaled'] <= .30):
        return 'REJECT', features
    if tf-te > 1.5*nominal:
        return 'EXPIRED', features
    # E confirmation is deliberately minimal for this supplied-landmark lab.
    if f >= e or f >= neckline:
        return 'NO_TRIGGER', features
    return 'TRIGGER', features

status, feat = recognize(BASE)
assert status == 'TRIGGER'
assert isclose(feat['mismatch'], .1)
assert isclose(feat['prominence'], .4)
assert isclose(feat['native_slope'], .5)
assert isclose(feat['penetration'], .1)
for sx, sy in ((1,2),(3,1),(3,2)):
    pp = tuple(sy*v+30 for v in BASE)
    tt = tuple(sx*v+10 for v in T)
    s, g = recognize(pp, tt, sx, cutoff=tt[-1])
    assert s == 'TRIGGER'
    for k in ('mismatch','prominence','asymmetry','slope_scaled','penetration'):
        assert isclose(g[k], feat[k], abs_tol=1e-12)
assert recognize((105,100,106,101,106,101))[0] == 'REJECT'
assert recognize(BASE[:-1]+(102,))[0] == 'NO_TRIGGER'
assert recognize(BASE[:-1]+(103,))[0] == 'NO_TRIGGER'
assert recognize(BASE, cutoff=4)[0] == 'UNKNOWN'
assert recognize(BASE, available=(0,1,2,3,4,6))[0] == 'UNKNOWN'
assert recognize(BASE, (0,1,2,3,4,7), cutoff=7)[0] == 'EXPIRED'
assert recognize(BASE, (0,1,2,3,6,7), cutoff=7)[0] == 'REJECT'
assert recognize(BASE, (0,1,2,3,3,5))[0] == 'INVALID'

H = [('H1',.12,2),('H2',.10,1),('H3',.03,-1),('H4',.05,0)]
J = [('J1',.11,-2),('J2',.04,2),('J3',.09,1),('J4',.02,-1)]

def evaluate(rows, minimum=0):
    eligible = [r for r in rows if r[1] >= minimum]
    groups = {k: [] for k in ('support','opposition','neutral')}
    for ident, penetration, net in eligible:
        groups['support' if net>0 else 'opposition' if net<0 else 'neutral'].append(ident)
    mean = sum(r[2] for r in eligible)/len(eligible) if eligible else None
    return groups, mean

h0,m0 = evaluate(H)
h1,m1 = evaluate(H,.08)
j0,n0 = evaluate(J)
j1,n1 = evaluate(J,.08)
assert (len(h0['support']),len(h0['opposition']),len(h0['neutral'])) == (2,1,1)
assert m0 == .5 and m1 == 1.5
assert h1['opposition'] == []  # not proof of absence
assert n0 == 0 and n1 == -.5
assert j1['opposition'] == ['J1'] and 'J2' not in j1['support']
assert len(H) == len(J) == 4  # archive not mutated
print('Geometry and temporal fixtures: PASS')
print('Discovery means P0/P1:', m0,m1)
print('Challenge means P0/P1:', n0,n1)
print('Evidence and branch fixtures: PASS')
```

## 11. Expected outputs and interpretation

```text
Geometry and temporal fixtures: PASS
Discovery means P0/P1: 0.5 1.5
Challenge means P0/P1: 0.0 -0.5
Evidence and branch fixtures: PASS
```

The means are percentage points per eligible synthetic episode, not portfolio returns. Different coverage means that comparing means alone is insufficient: a full validation must include opportunity count, exposure, costs, risk and matched baselines. The P1 discovery improvement and challenge deterioration are intentionally constructed to demonstrate selection risk. They do not estimate the prevalence of such failures.

## 12. Three-path comparative experiment (planned)

Extend the laboratory into a chronological market-data experiment with three discovery arms:

| Arm | Allowed initial knowledge | Discovery mechanism |
|---|---|---|
| Human-seeded | Frozen traditional vocabulary and candidate rules | Controlled imitation and falsification |
| Native SI | Generic event/metric primitives, no named pattern templates | CCC, Differential Tree and trigger-impact discovery |
| Hybrid | Both sources | Component transfer and bounded CDE |

Use identical point-in-time data, execution model, independent validation partitions, candidate limits and comparable computational budgets. Record all attempted candidates, including failures. Compare time to first qualified method, discovery cost, false acceptance, novel structural diversity, out-of-sample utility, residual localization and transfer. Include simple momentum/mean-reversion and no-trade baselines. A no-qualified-method outcome is valid. LLM prior knowledge may contaminate the native arm; isolate template access, record prompts and report residual contamination rather than claim perfect independence.

Freeze the final test before discovery. Purge overlapping feature and impact windows, use chronological development and evaluation, and account for multiple comparisons. Real short-side simulation requires executable prices, borrow availability, financing, spread, slippage and capacity. This experiment is a proposed protocol, not performed here.

## 13. Conformance and falsification matrix

| ID | Test | Expected | Coverage |
|---|---|---|---|
| T01 | Base geometry | Trigger, declared features | Executable |
| T02 | Y affine imitation | Normalized features preserved | Executable |
| T03 | X scaling | Normalized features preserved | Executable |
| T04 | Joint XY | Normalized features preserved | Executable |
| T05 | Head prominence failure | Reject | Executable |
| T06 | Strict neckline boundary | No trigger | Executable |
| T07 | Above neckline | No trigger | Executable |
| T08 | Future or delayed observation | Unknown | Executable |
| T09 | Expired zone | Expired | Executable |
| T10 | Asymmetric geometry | Reject | Executable |
| T11 | Invalid time order | Invalid | Executable |
| T12 | Two-Ways labels | 2 support, 1 opposition, 1 neutral | Executable |
| T13 | Discovery branch | Mean +1.5%, archive preserved | Executable |
| T14 | Fresh challenge | Mean −0.5%, J1 opposition | Executable |
| T15 | Full Method SOS admission | Reject incomplete qualification | Planned |
| T16 | Independent real-data evaluation | All seven gates required | Planned |

T01–T11 exercise selected aspects of SPEC-001/002/004; T12–T14 exercise selected aspects of SPEC-005/008. T15–T16 require SPEC-006/007 implementation. Passing these fixtures does not establish full conformance. Falsify the reference implementation if it accepts a future observation, erases a negative occurrence, or treats the discovery branch as qualified. A real-data result showing no benefit from human seeding must be retained as evidence against the proposed advantage.

## 14. Explicit residuals and relay opportunities

The laboratory assumes supplied landmarks and a simplified confirmation rule. Automatic event segmentation, multiple candidate neckline fits, intrabar ambiguity, irregular sampling, calibrated metric distances, actual CCC membership policies, full trajectory channels and confidence coverage remain open. Affine invariance does not establish functional equivalence. Subject intent cannot be inferred from this shape. The branch threshold is hand-selected and the challenge is deliberately adversarial; neither establishes market performance.

Potential relays include active imitation of other human patterns, native discovery of unnamed geometries, multi-perspective normalization, residual-driven companion integration and competitive method decay. Reuse structural components without inheriting their economic claims. Retain negative results and OTHERS populations as intelligence sources.

## 15. Reading and implementation links

- [MI-SESI-008 — Human Method Inheritance and Native Discovery](../papers/MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md)
- [SPEC-002 — Normalization and Metric Perspective](../specs/SPEC-002-Normalization-and-Metric-Perspective.md)
- [SPEC-003 — CCC, Differential Tree and Encoding](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC-004 — Triggering Pattern and Impact Contract](../specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-005 — Two-Ways Triggering Method Learning](EX-005-Two-Ways-Triggering-Method-Learning.md) (planned)
- [IBMT — Imitation-Based Method Transfer](https://github.com/sizhet/Imitation-Based-Method-Transfer)
- [DGML-IFL — Dynamic Growing Method Learning](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)

**Core invariant:** Inherit the structure and the questions, not the unvalidated confidence. Imitation opens a discovery path; independent falsification governs its qualification.
