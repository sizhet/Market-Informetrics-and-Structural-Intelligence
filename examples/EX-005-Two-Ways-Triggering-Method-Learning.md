# EX-005 — Two-Ways Triggering Method Learning

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Synthetic bottom-up laboratory; reference assertions executed; full conformance pending  
**License:** Apache-2.0

## 1. Purpose and research question

Can opposing evidence become a constructive source of method intelligence rather than merely a rejection statistic? This laboratory connects the Triggering Pattern–Zone–Impact contract to separately callable supporting and opposing CCCs, differential localization, constrained delta evolution (CDE), and independent qualification. It follows MI-SESI-007 and SPEC-005, reusing their six-occurrence fixture. Unlike EX-004, the initial candidate has no inherited chart-pattern name. Its structure is a generic Event Sentence followed by a confirmation zone and a fixed impact observation horizon.

The experiment is not a trading recommendation. All observations, similarities, timestamps and economic outcomes are synthetic. The supplied similarities stand in for already verified native comparisons; this lab does not implement a general CCC constructor or discover landmarks from raw prices. EX-001 through EX-003 cover those upstream responsibilities.

## 2. Frozen experimental contract

Use one synthetic instrument, one granularity, one versioned normalization and metric perspective, and one long-direction candidate M0. A recognized Event Sentence contains a rise, a pullback and a recovery; a separate confirmation measurement is available at the trigger decision. The outcome is a completed, cost-adjusted percentage return under a fixed hypothetical execution and exit policy. The numerical outcomes are inputs, not simulated fills. For this lab, label returns greater than 0.2 percentage points SUPPORT, less than -0.2 OPPOSITION, and the inclusive interval between them NEUTRAL. Missing or immature outcomes are UNRESOLVED. These illustrative thresholds are not universal trading thresholds.

Each occurrence has an immutable reference, dependence group, native similarity, confirmation strength, decision tick, feature availability tick, impact maturity tick, outcome availability tick and partition. Ticks are synthetic monotonic time units, not production timestamps. Production adapters must use the UTC and recursive availability contracts of SPEC-001. The current query's features must be available at its decision; historical labels must be mature and available at the query cutoff. Never read the current query's future outcome.

## 3. Fixture A — Native evidence population

| ID | Similarity | Confirmation | Net outcome (%) | Evidence |
|---|---:|---:|---:|---|
| A | .92 | .80 | 1.2 | SUPPORT |
| B | .88 | .75 | .9 | SUPPORT |
| C | .90 | .30 | -1.1 | OPPOSITION |
| D | .86 | .35 | -.8 | OPPOSITION |
| E | .91 | .55 | .1 | NEUTRAL |
| F | .87 | .85 | -.7 | OPPOSITION |

Each row initially belongs to its own dependence group. The four CCC roles are positive triggering, negative triggering, triggering zone and impact channel. For the first two roles the fixture uses membership lists as a minimal callable evidence adapter, not as proof that the members satisfy every native CCC closure criterion. The zone role carries confirmation strength; the impact role retains the outcome and maturity references. Neutral and unresolved records remain visible outside the two directional scores. Membership is determined by the frozen outcome contract, never by embedding proximity alone.

## 4. Fixture B — Bidirectional calling and conflict

Call each direction independently with the same frozen native perspective. For this fixture all six comparisons are supplied, verified and exhaustively covered. Use equal dependence-group weights, average similarity within each group, minimum two groups per direction, LOW <= .40 and HIGH >= .85. The score is conditional resemblance, not probability of profit.

Support = (.92 + .88)/2 = .90. Opposition = (.90 + .86 + .87)/3 = .8766667. Both are HIGH; the result is CONFLICT, recommendation ABSTAIN. A support-only baseline would propose on .90, overlooking opposition. Neither proposal is authorization to execute. Low scores in both directions mean unrecognized; a missing score means indeterminate, not low. Incomplete coverage must be explicit even if the retrieved matches appear compelling.

## 5. Fixture C — Contrastive localization and candidate CDE

Compare confirmation strengths across evidence roles. The two supporting records have strengths .80 and .75; two opposing records have .30 and .35. A bounded discovery action proposes a confirmation threshold of .70. This is a manually selected contrastive hypothesis, not an optimized or autonomously discovered threshold. The third opposing record F has .85 and falsifies any claim that high confirmation guarantees favorable impact.

| Method | Retained | Support | Opposition | Neutral | Mean outcome (%) |
|---|---|---:|---:|---:|---:|
| M0 | A B C D E F | 2 | 3 | 1 | -0.066667 |
| M1 | A B F | 2 | 1 | 0 | 0.466667 |

M1 is a child candidate with one changed trigger-zone predicate. The excluded rows remain in the discovery snapshot and in the branch's exclusion ledger. Its support score remains .90; opposition is UNAVAILABLE because only one group remains. Therefore its recommendation is ABSTAIN, not favorable. The mean improvement is a retrospective descriptive result on the selection population, not independent evidence of improvement. The mean is per retained occurrence, not portfolio return.

F becomes an explicit residual with competing explanations: insufficient zone representation, omitted companion context, different generative mechanism, execution mismatch or stochastic variation. No actor or causal mechanism is identified. The next research call may request a companion feature or a refined structural perspective, but cannot erase F or grant M1 qualification.

## 6. Fixture D — Fresh challenge and stopping

Freeze M1 before opening a disjoint synthetic challenge population. The challenge is deliberately constructed to test a failure mode; it is not a statistically representative market holdout.

| ID | Similarity | Confirmation | Net outcome (%) |
|---|---:|---:|---:|
| G | .91 | .82 | -1.0 |
| H | .89 | .76 | -.6 |
| I | .90 | .45 | 1.4 |
| J | .88 | .60 | .6 |

M0 retains all four (mean .10%); M1 retains G and H (mean -.80%). M1 fails the predeclared illustrative comparative check: mean must be nonnegative and no lower than M0 on this challenge. The result is a failed challenge, not a full SPEC-007 gate assessment. Archive M1 and its residuals; do not tune the threshold on these four records and then call them fresh evidence. A new branch would require a new untouched population. The parent is not qualified by the child's failure.

## 7. Fixture E — Dependence, coverage and time

Add A2, an overlapping slice in A's dependence group, with identical similarity and outcome. Support raw count rises from two to three, group count remains two, score remains .90. Equal group weighting is a simple dependence control, not proof of statistical independence. In production, group assignment must derive from overlapping feature and impact intervals and other dependence information.

Mark opposition search incomplete: its score becomes unavailable. Add a record with outcome availability later than the query cutoff: exclude it from the eligible population and record the reason. If the record was required by a frozen snapshot, invalidate the snapshot rather than silently treating the filtered population as complete. A feature unavailable at its own decision is likewise invalid for point-in-time recognition. An immature outcome is unresolved. These distinctions prevent optimistic confidence caused by missing or future evidence.

## 8. Fixture F — Compositional Two-Ways CCC

A candidate expression is `Pattern AND Confirmation AND NOT(Invalidation)`. Leaves represent versioned CCC predicates with native verification and coverage. Strong Kleene logic preserves unknowns. With Pattern=T, Confirmation=T and Invalidation=U, the expression is U and the system abstains. Invalidation=T produces F and blocks the proposal; Invalidation=F produces T, permitting a proposal only if all required checks pass. A mandatory veto or unresolved required conflict blocks a favorable proposal even if an OR expression evaluates T. A true veto must not be skipped by short-circuit evaluation.

The expression is an example of the GRMI compositional research direction. It does not multiply correlated CCC scores as probabilities. Learning expression topology, predicate order, cost-aware calling and veto semantics remains a separate method-learning problem.

## 9. Candidate Method SOS and residual handoff

The following is a compact illustrative projection, not a complete serialized SPEC-006 object. Production records must resolve all versioned dependencies, provenance, qualification and lifecycle fields.

```yaml
method_utn: MI-SESI.TradingMethod.GenericRecovery
version: M1
parent_ref: MI-SESI.TradingMethod.GenericRecovery@M0
source: native_discovery
lifecycle_state: candidate
triggering_pattern_ref: generic-recovery@0.1
triggering_zone_delta: confirmation >= 0.70
impact_contract_ref: synthetic-fixed-horizon@0.1
metric_perspective_ref: frozen-native-fixture@0.1
positive_evidence_refs: [A, B]
negative_evidence_refs: [F]
excluded_discovery_refs: [C, D, E]
residual_refs: [R-F, R-SPARSE-OPPOSITION, R-CHALLENGE]
qualification: none
```

BU-06 emits the conflict and contrastive residual; BU-05 proposes the candidate; BU-09 records the constrained delta, unchanged dependencies and rollback reference; BU-07 owns fresh validation; BU-08 preserves the immutable lineage and decisions. No method discovery service can grant qualification. The local delta changes only confirmation; pattern, outcome contract, normalization, metric and execution assumptions remain fixed. Branching does not inherit qualification.

## 10. Reference implementation (Python 3.10+)

The standard-library program below is a runnable laboratory adapter. It intentionally separates discovery and challenge calls, preserves excluded IDs, and tests unknowns. It is not a production trading engine or a full implementation of SPEC-005. Save the code as `ex005.py` and run `python3 ex005.py`.

```python
from dataclasses import dataclass, replace
from collections import defaultdict
from statistics import mean
from math import isclose

@dataclass(frozen=True)
class Occurrence:
    id: str
    group: str
    similarity: float
    confirmation: float
    outcome: float | None
    decision: int
    feature_at: int
    maturity: int
    outcome_at: int
    partition: str


def make(id, sim, conf, outcome, t, partition='discovery'):
    return Occurrence(id, id, sim, conf, outcome, t, t, t+2, t+2, partition)

D = [make(*r, 10+i*5) for i,r in enumerate([
    ('A',.92,.80,1.2), ('B',.88,.75,.9),
    ('C',.90,.30,-1.1), ('D',.86,.35,-.8),
    ('E',.91,.55,.1), ('F',.87,.85,-.7)])]


def label(r, cutoff):
    if r.decision > cutoff or r.feature_at > r.decision:
        return 'INVALID'
    if r.outcome is None or max(r.maturity,r.outcome_at)>cutoff:
        return 'UNRESOLVED'
    return ('SUPPORT' if r.outcome>.2 else
            'OPPOSITION' if r.outcome<-.2 else 'NEUTRAL')


def organize(rows, cutoff, partition):
    assert all(r.partition == partition for r in rows)
    assert len({r.id for r in rows}) == len(rows)
    roles = defaultdict(list)
    for r in rows:
        assert 0 <= r.similarity <= 1
        roles[label(r,cutoff)].append(r)
    return roles


def direction(rows, covered=True, minimum=2):
    groups = defaultdict(list)
    for r in rows:
        groups[r.group].append(r.similarity)
    n = len(groups)
    score = mean(mean(v) for v in groups.values()) if covered and n>=minimum else None
    band = ('UNAVAILABLE' if score is None else 'HIGH' if score>=.85
            else 'LOW' if score<=.40 else 'MID')
    return dict(score=score, band=band, raw=len(rows), groups=n, covered=covered)


def confidence(roles, opposition_covered=True):
    s = direction(roles['SUPPORT'])
    o = direction(roles['OPPOSITION'],opposition_covered)
    pair = s['band'],o['band']
    interpretation,recommendation = {
        ('HIGH','HIGH'):('conflict','abstain'),
        ('HIGH','LOW'):('favorable','propose'),
        ('LOW','HIGH'):('unfavorable','reject'),
        ('LOW','LOW'):('unrecognized','observe')
    }.get(pair,('indeterminate','abstain'))
    return s,o,interpretation,recommendation


def branch(rows, threshold):
    return ([r for r in rows if r.confirmation>=threshold],
            [r.id for r in rows if r.confirmation<threshold])


def neg(x):
    return {'T':'F','F':'T','U':'U'}[x]


def conjunction(*xs):
    assert xs and all(x in ('T','F','U') for x in xs)
    return 'F' if 'F' in xs else 'U' if 'U' in xs else 'T'


def disjunction(*xs):
    assert xs and all(x in ('T','F','U') for x in xs)
    return 'T' if 'T' in xs else 'U' if 'U' in xs else 'F'


def proposal(expr, veto='F', conflict=False):
    if veto=='T': return 'reject'
    if conflict or veto=='U' or expr=='U': return 'abstain'
    return 'propose' if expr=='T' else 'reject'


roles = organize(D, 50, 'discovery')
s,o,state,rec = confidence(roles)
assert [r.id for r in roles['SUPPORT']]==['A','B']
assert [r.id for r in roles['OPPOSITION']]==['C','D','F']
assert [r.id for r in roles['NEUTRAL']]==['E']
assert isclose(s['score'],.90) and isclose(o['score'],.877,abs_tol=.00034)
assert (state,rec)==('conflict','abstain')
# Freeze the proposed threshold before challenge construction.
threshold=.70
child,excluded=branch(D,threshold)
assert [r.id for r in child]==['A','B','F'] and excluded==['C','D','E']
cs,co,cstate,crec=confidence(organize(child,50,'discovery'))
assert co['score'] is None and co['groups']==1 and crec=='abstain'
assert isclose(mean(r.outcome for r in D),-1/15)
assert isclose(mean(r.outcome for r in child),7/15)

H=[make(*r,100+i*5,partition='challenge') for i,r in enumerate([
    ('G',.91,.82,-1.),('H',.89,.76,-.6),
    ('I',.90,.45,1.4),('J',.88,.60,.6)])]
assert max(r.outcome_at for r in D)<min(r.decision for r in H)
assert not ({r.group for r in D}&{r.group for r in H})
hchild,_=branch(H,threshold)
base_mean=mean(r.outcome for r in H)
child_mean=mean(r.outcome for r in hchild)
assert isclose(base_mean,.10) and isclose(child_mean,-.80)
assert not (child_mean>=0 and child_mean>=base_mean)

A2=replace(D[0],id='A2')
ds=confidence(organize(D+[A2],50,'discovery'))[0]
assert ds['raw']==3 and ds['groups']==2 and isclose(ds['score'],.90)
assert confidence(roles,False)[1]['score'] is None
assert confidence(roles,False)[3]=='abstain'
assert label(replace(D[0],outcome_at=51),50)=='UNRESOLVED'
assert label(replace(D[0],feature_at=11),50)=='INVALID'
assert label(replace(D[0],outcome=None),50)=='UNRESOLVED'
assert label(replace(D[0],outcome=.2),50)=='NEUTRAL'
assert label(replace(D[0],outcome=-.2),50)=='NEUTRAL'
for invalidation,expected in [('U','abstain'),('T','reject'),('F','propose')]:
    assert proposal(conjunction('T','T',neg(invalidation)))==expected
assert proposal(disjunction('T','U'),conflict=True)=='abstain'
assert proposal('T',veto='T')=='reject'
assert proposal('T',veto='U')=='abstain'
print(f'M0 support={s["score"]:.6f} opposition={o["score"]:.6f}: {state}')
print(f'M1 retained={[r.id for r in child]} opposition={co["band"]}: {crec}')
print(f'Challenge M0={base_mean:.2f}% M1={child_mean:.2f}%: FAIL')
print('EX-005 core assertions: PASS')
```

## 11. Expected reference output

```text
M0 support=0.900000 opposition=0.876667: conflict
M1 retained=['A', 'B', 'F'] opposition=UNAVAILABLE: abstain
Challenge M0=0.10% M1=-0.80%: FAIL
EX-005 core assertions: PASS
```

The failed challenge is an expected successful falsification test. It must not be confused with a failed software assertion. The program uses explicit synthetic coverage flags; it does not audit an actual index or validate a frozen snapshot's cryptographic integrity.

## 12. Conformance and falsification matrix

| Test | Expected behavior | Coverage |
|---|---|---|
| T01 | Separate support, opposition and neutral labels | Executable |
| T02 | High-high conflict causes abstention | Executable |
| T03 | Branch retains F and exclusion ledger | Executable |
| T04 | Sparse opposition remains unavailable | Executable |
| T05 | Discovery improvement not challenge improvement | Executable |
| T06 | Chronological and group separation | Executable |
| T07 | Duplicate slice does not inflate group count | Executable |
| T08 | Incomplete opposition coverage blocks proposal | Executable |
| T09 | Future-available outcome unresolved | Executable |
| T10 | Late feature invalid for recognition | Executable |
| T11 | Missing outcome unresolved; neutral boundaries inclusive | Executable |
| T12 | Unknown negation preserved | Executable |
| T13 | Required conflict blocks OR proposal | Executable |
| T14 | True or unknown mandatory veto blocks proposal | Executable |
| T15 | Native CCC closure, index audit and recursive snapshot validation | Planned |
| T16 | Independent execution, seven gates and registry authorization | Planned |

These tests exercise selected SPEC-005 semantics, not all normative requirements. T15 and T16 require actual upstream and downstream adapters. See SPEC-003, SPEC-006 and SPEC-007.

## 13. Comparative research and sensitivity roadmap

Compare (A) support-only retrieval, (B) static two-way retrieval, (C) contrastive localization with bounded CDE, and (D) compositional evidence with bounded CDE. Freeze data partitions, native metric, execution contract, candidate budget and compute accounting before comparison. Include conventional supervised classifiers and simple fixed rules as baselines. Record all attempted thresholds, including failures. Vary confirmation threshold, group minimum, similarity mapping, coverage budget and outcome deadband in development only; measure conflict detection, false favorable recommendations, unresolved rate, retained opposition, discovery cost, candidate diversity and fresh challenge stability. Report independent economic performance separately. Use multiple independent synthetic generators, then chronological market evaluation with purge/embargo and costs. No result here establishes superiority over statistical learning.

## 14. Explicit residuals and relay

The six records do not establish reliable statistical estimates. The challenge is hand-designed, not blinded; code ordering demonstrates a freeze protocol but cannot enforce organizational independence. The manually chosen threshold does not demonstrate autonomous method discovery. Native comparisons, CCC construction, actual impact computation, calibrated confidence, full dependence estimation and production execution remain open. The appropriate next step is to replace supplied similarities with EX-003 native verification, supply EX-001 event references, and pass frozen candidates to EX-006. A failed branch remains useful evidence and may suggest a new research question; it must not be relabeled a qualified method.

## 15. Related documents

- [MI-SESI-007 — Two-Ways CCC and Method Discovery](../papers/MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md)
- [SPEC-004 — Triggering Pattern and Impact Contract](../specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md)
- [SPEC-005 — Two-Ways Evidence and Confidence](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-003 — Pattern CCC and Two-Phase Search](EX-003-Pattern-CCC-and-Two-Phase-Search.md)
- [EX-006 — Independent Execution and Validation Lab](EX-006-Independent-Execution-and-Validation-Lab.md) (planned)
- [Fig-007 — Two-Ways CCC and Method Qualification](../figures/Fig-007-Two-Ways-CCC-and-Method-Qualification.png) (planned)
- [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence) and [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization).

**Core invariant:** Opposition is not merely a penalty to confidence. It is an independently callable source of method discovery, constrained evolution and falsification. Neither reduced opposition nor a favorable score substitutes for independent qualification.
