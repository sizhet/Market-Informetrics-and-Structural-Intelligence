# EX-008 — End-to-End Growing Method Intelligence Lab

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Executable synthetic integration fixture; full system validation pending  
**License:** Apache-2.0

## 1. Purpose and success criteria

This capstone connects EX-001 through EX-007 into a minimal nine-BU calling loop. Its primary objective is to demonstrate the accumulation of traceable method intelligence, including failed hypotheses, rather than to demonstrate profitable trading. A candidate must remain a candidate until independent qualification and admission. A completed loop with no qualified methods is a legitimate experimental outcome.

The experiment uses a new synthetic fixture rather than concatenating the previous examples' incompatible populations. All prices, timestamps, thresholds, outcomes and data partitions below are constructed for this laboratory. No market data, LLM service, brokerage interface or external dependency is required.

## 2. Frozen experimental design

Use a single synthetic instrument, one unit of exposure, no leverage, a deterministic next-tick entry, a fixed exit and a round-trip cost of 0.20 price units. Every episode has six price observations at ticks 0 through 5 relative to its start. Observations are available at their occurrence ticks unless explicitly delayed. The trigger decision occurs at tick 3; entry at tick 4 and exit at tick 5. A completed episode becomes evidence only after tick 5. Episodes start ten ticks apart; thus their native evidence does not overlap. The simulator assumes price-taking and full fills; these are laboratory assumptions, not market guarantees.

| Partition | Episodes | Role |
|---|---|---|
| D0 | A–F | Initial discovery and local contrast |
| V0 | G–J | Frozen parent challenge |
| V1 | K–N | Fresh child challenge |
| Final holdout | Not supplied | Reserved for future work |

All discovery outcomes precede the first validation decision. V0 diagnostics may inform a later child, but V0 is then consumed and cannot be reused as independent child evidence. V1 must remain unavailable until the child is frozen. The code enforces logical access ordering, not process-level isolation; the printed fixture is visible to the reader.

## 3. Native evidence and expected results

Every episode begins at 100, rises to 102, falls to 101, then rises to a trigger price of 101 + c. The confirmation c is expressed in price units. Entry is 102; the exit is constructed to produce the declared net outcome after the 0.20 cost. The discontinuity between trigger and entry is intentional: the trigger price is not a fill price.

| Episode | Partition | c | Net outcome if executed |
|---|---|---:|---:|
| A | D0 | 0.8 | 1.2 |
| B | D0 | 0.75 | 0.9 |
| C | D0 | 0.3 | -1.1 |
| D | D0 | 0.35 | -0.8 |
| E | D0 | 0.55 | 0.1 |
| F | D0 | 0.85 | -0.7 |
| G | V0 | 0.8 | -0.8 |
| H | V0 | 0.4 | 0.4 |
| I | V0 | 0.75 | 0.2 |
| J | V0 | 0.3 | -0.6 |
| K | V1 | 0.8 | -0.8 |
| L | V1 | 0.4 | 1.0 |
| M | V1 | 0.75 | -0.8 |
| N | V1 | 0.3 | 1.0 |

Outcome labels are support for net outcome >= 0.5, opposition for <= -0.5, and neutral otherwise. These labels are economic evidence under this execution policy, not intrinsic properties of a geometric pattern.

## 4. BU-01 and BU-02: representation and sentence discovery

Construct three signed adjacent events from the prefix [100,102,101,101+c]. Retain each event's endpoints, delta, duration, direction, evidence references and availability. Form overlapping sentences [E1,E2], [E2,E3] and [E1,E2,E3]. The last is the trigger pattern candidate. Its direction word is RISE–FALL–RISE. All three sentences share an episode dependency group and cannot count as three independent outcomes. The impact channel [entry,exit] is stored separately and never enters the online trigger prefix.

## 5. BU-03: normalization, native distance and CCC organization

Use origin subtraction and divide by the first rise (2 units); preserve original prices, durations and confirmation c. The normalized prefix is [0,1,0.5,0.5+c/2]. Protect direction order and duration; reject zero first rise. The native distance between compatible prefixes is the maximum absolute coordinate difference. This fixed perspective is deliberately simple, not a learned normalization policy.

For a query with c=0.8, the native acceptance threshold is 0.25. Build a candidate reference-centered neighborhood, not a complete-linkage equivalence class. Keep support and opposition groups separate even when their geometry overlaps. A candidate CCC here is a fixture-level organization, not a qualified CCC. Differential localization compares the confirmation component between outcome groups; no assumption of transitivity is needed.

## 6. BU-04: encoding and two-phase localization

E0 encodes the first rise only, making all six discovery episodes identical in the calling plane. Stable identifier ordering breaks ties. Top-2 calls A and B, both supporting. Native exhaustive verification accepts A,B,C,D,E,F (C lies exactly on the boundary). Thus Top-2 recall is 2/6, not 100%. The omitted opposing evidence is a blocking coverage residual, not evidence of absence.

E1 adds the normalized confirmation coordinate. Top-2 now calls A and B or F depending on ties; the deterministic implementation below calls A,F. Native verification accepts both. The encoding change improves directional diversity in this fixture but does not repair exhaustive recall. The policy therefore falls back to exhaustive native verification before issuing the evidence judgment. Record candidate count, verified count, audit coverage and fallback cost. No speedup claim follows from this small experiment.

## 7. BU-05 and BU-06: proposal and two-way evidence

M0 is a deliberately broad candidate: execute on the compatible RISE–FALL–RISE pattern with c >= 0.30. The trigger zone is tick 3; impact zone ticks 4–5. A high-confidence structural match is not a trade authorization. The historical simulation may evaluate a candidate even when its operational evidence state is CONFLICT; this is sandbox-only and must be recorded as such.

D0 yields two supporting, three opposing and one neutral occurrence. Both directional groups are populated; the experiment uses a simple presence-based conflict rule, not the calibrated confidence policy of SPEC-005. BU-06 returns CONFLICT and ABSTAIN for operational use. BU-09 may nevertheless request a controlled independent challenge of the frozen definition to investigate its limitations.

## 8. BU-08 and BU-07: freeze, evaluate, archive

Register M0 as CANDIDATE with immutable definition, digest, scope, provenance and parent reference. Freeze the execution and validation protocol before accessing V0. The lab gate G4 requires strictly positive mean net outcome per opportunity, with abstentions included as zero; G5 requires nonnegative mean under cost stress of +0.10 per executed episode. Other gates remain INCONCLUSIVE because full specification conformance, access isolation, execution realism, evidence adequacy and falsification coverage are not established.

V0 parent outcomes sum to -0.8, mean -0.20. G4 and G5 fail. BU-07 returns FAIL, BU-08 archives the report and returns the method to CANDIDATE. No live execution is authorized. The discovery population is not an independent validation population.

## 9. BU-09: residual localization and bounded CDE

Record R1 (encoding coverage), R2 (conflicting economic evidence), R3 (negative independent utility) and R4 (insufficient validation). D0 shows that the low-confirmation region contains two opposing cases, but F remains opposing at high confirmation. Candidate Delta: change only minimum confirmation from 0.30 to 0.70. Preserve normalization, native evidence, trigger/impact zones, cost and validation criteria. The threshold is a human-designed probe inspired by contrast, not autonomous discovery.

Competing explanations include inadequate structural granularity, environmental context, subject intervention and ordinary variation. No companion or subject data is supplied; those explanations remain unresolved, not rejected. The next investigation may call EX-007-style plugins with explicit timing and coverage. Do not invent participant identities.

M1 receives a new digest and parent M0 reference; it inherits no qualification. D0 mean per opportunity improves from -0.0667 to +0.2333 (three abstentions). F remains an explicit counterexample. Freeze M1 before V1 access. The candidate is evaluated against the same registered gate criteria. V1 gives -1.6 total, -0.40 per opportunity, whereas a frozen parent comparator gives +0.40 total, +0.10 per opportunity. The child fails G4 and G5. Archive the failed Delta and its evidence, rather than deleting the method or tuning against V1. Stop because no fresh challenge partition remains.

## 10. Integrated calling path and responsibility matrix

| BU | Operation | Output in this lab |
|---|---|---|
| 01 | build_events | Native event records |
| 02 | segment | Overlapping sentences and dependency group |
| 03 | normalize, compare, organize | Protected normalized view and candidate neighborhood |
| 04 | call, verify, audit_coverage | Top-K results, coverage residual and fallback |
| 05 | propose | M0 candidate definition |
| 06 | assess, localize | Two-way conflict and contrast evidence |
| 08 | register, freeze | Immutable candidate digest and lineage |
| 07 | evaluate_frozen | V0 report and gate decision |
| 08 | archive | Non-admission and preserved report |
| 09 | investigate, propose_delta | M1 candidate, residuals and stopping decision |
| 08 → 07 → 08 | freeze, evaluate, archive | Fresh V1 failure, preserved lineage |

This is a logical calling graph, not a claim of nine deployed services. The six control-plane responsibilities in SPEC-008 remain applicable: temporal evidence, metric/granularity, confidence, risk/execution, lifecycle and budget/governance. Every adapter should ultimately use the common calling envelope, including request ID, exact dependencies, cutoff, budget, status, evidence and residual references. The compact reference code below demonstrates selected invariants only.

## 11. Executable reference implementation

Save the following block as `ex008.py` and run `python3 ex008.py`. It uses only the Python standard library. Decimal arithmetic makes boundary comparisons exact. The access ledger models logical separation, not security enforcement.

```python
from decimal import Decimal as D
from hashlib import sha256
import json

rows = [
    ("A","D0",".8","1.2"),("B","D0",".75",".9"),
    ("C","D0",".3","-1.1"),("D","D0",".35","-.8"),
    ("E","D0",".55",".1"),("F","D0",".85","-.7"),
    ("G","V0",".8","-.8"),("H","V0",".4",".4"),
    ("I","V0",".75",".2"),("J","V0",".3","-.6"),
    ("K","V1",".8","-.8"),("L","V1",".4","1"),
    ("M","V1",".75","-.8"),("N","V1",".3","1"),
]
COST = D('.20')

def build(row, index):
    name, part, c, net = row
    c, net = D(c), D(net)
    prices = [D(100), D(102), D(101), D(101)+c,
              D(102), D(102)+net+COST]
    start = index*10
    return dict(id=name, part=part, prices=prices,
                available=[start+i for i in range(6)], start=start)

# Fixture storage; in production this belongs to a separate validator.
store = [build(r,i) for i,r in enumerate(rows)]

def events(ep, cutoff):
    assert all(t <= cutoff for t in ep['available'][:4])
    p = ep['prices'][:4]
    return [dict(delta=p[i+1]-p[i], duration=1,
                 direction='R' if p[i+1]>p[i] else 'F',
                 refs=(ep['id'],i,i+1), available=ep['available'][i+1])
            for i in range(3)]

def sentence(ep):
    ev = events(ep, ep['start']+3)
    return dict(group=ep['id'], events=ev,
                slices=[ev[:2],ev[1:],ev],
                word=''.join(e['direction'] for e in ev))

def view(ep):
    s = sentence(ep)
    assert s['word']=='RFR'
    p=ep['prices'][:4]; scale=p[1]-p[0]
    assert scale>0
    return tuple((v-p[0])/scale for v in p)

def distance(a,b):
    return max(abs(x-y) for x,y in zip(a,b))

def confirmation(ep):
    return ep['prices'][3]-ep['prices'][2]

def outcome(ep, cost=COST):
    assert ep['available'][3] < ep['available'][4] < ep['available'][5]
    return ep['prices'][5]-ep['prices'][4]-cost

def label(ep):
    n=outcome(ep)
    return 'support' if n>=D('.5') else 'oppose' if n<=D('-.5') else 'neutral'

# BU-01..04: discovery only.
dev=[e for e in store if e['part']=='D0']
query=view(dev[0]); threshold=D('.25')
truth=[e for e in dev if distance(view(e),query)<=threshold]
assert len(truth)==6

def call(encoding,k):
    ranked=sorted(dev,key=lambda e:(abs(encoding(e)-encoding(dev[0])),-encoding(e),e['id']))
    return [e for e in ranked[:k] if distance(view(e),query)<=threshold]

coarse=call(lambda e:e['prices'][1]-e['prices'][0],2)
refined=call(lambda e:view(e)[-1],2)
assert [e['id'] for e in coarse]==['A','B']
assert [e['id'] for e in refined]==['A','F']
assert len(coarse)==len(refined)==2
assert len({sentence(e)['group'] for e in dev})==6
counts={k:sum(label(e)==k for e in truth) for k in ('support','oppose','neutral')}
assert counts=={'support':2,'oppose':3,'neutral':1}
assert counts['support'] and counts['oppose']  # operational conflict

# BU-05/08: immutable serialized method definitions and protocol.
registry={}; reports=[]; accessed=set(); frozen={}
protocol=json.dumps(dict(cost='.20',stress='.10',utility='mean>0',
                         stress_gate='mean>=0',entry=4,exit=5),sort_keys=True)

def register(name, minimum, parent=None):
    definition=json.dumps(dict(id=name, minimum=minimum,parent=parent,
                               perspective='origin-first-rise-v1',
                               trigger=3,protocol=protocol),sort_keys=True)
    digest=sha256(definition.encode()).hexdigest()
    assert name not in registry
    registry[name]=(definition,digest)
    return digest

def freeze(name, part, tick):
    assert part not in accessed and part not in frozen
    frozen[part]=(name,registry[name][1],tick)

def score(name, episodes, extra=D(0)):
    definition=json.loads(registry[name][0])
    minimum=D(definition['minimum'])
    ledger=[(e['id'],confirmation(e)>=minimum,
             outcome(e,COST+extra) if confirmation(e)>=minimum else D(0))
            for e in episodes]
    return sum((r[2] for r in ledger),D(0))/len(ledger),ledger

def evaluate(name,part):
    assert part not in accessed
    expected,digest,tick=frozen[part]
    assert expected==name and registry[name][1]==digest
    episodes=[e for e in store if e['part']==part]
    assert tick < min(e['start'] for e in episodes)
    accessed.add(part)
    mean,ledger=score(name,episodes)
    stress,_=score(name,episodes,D('.10'))
    gates={f'G{i}':'INCONCLUSIVE' for i in range(7)}
    gates['G4']='PASS' if mean>0 else 'FAIL'
    gates['G5']='PASS' if stress>=0 else 'FAIL'
    decision='FAIL' if 'FAIL' in gates.values() else 'INCONCLUSIVE'
    report=dict(method=name,digest=digest,partition=part,mean=mean,
                stress=stress,gates=gates,decision=decision,ledger=ledger,
                lifecycle='CANDIDATE',admitted=False)
    reports.append(report)
    return report

parent=register('M0','.30')
freeze('M0','V0',59)
r0=evaluate('M0','V0')
assert r0['mean']==D('-.20') and r0['stress']==D('-.30')
assert r0['decision']=='FAIL' and not r0['admitted']
# BU-09: bounded delta; retain parent and counterexample F.
child=register('M1','.70',parent)
assert parent!=child and registry['M0'][1]==parent
assert score('M0',dev)[0]==D('-.4')/6
assert score('M1',dev)[0]==D('1.4')/6
assert any(e['id']=='F' and label(e)=='oppose' and confirmation(e)>=D('.70') for e in dev)
try:
    freeze('M1','V0',99)
except AssertionError:
    pass
else:
    raise AssertionError('Consumed partition reused')
freeze('M1','V1',99)
r1=evaluate('M1','V1')
assert r1['mean']==D('-.40') and r1['stress']==D('-.45')
assert r1['decision']=='FAIL' and not r1['admitted']
# Parent comparator was defined before V1; not a new qualification.
assert score('M0',[e for e in store if e['part']=='V1'])[0]==D('.10')
# Delayed observation must block the prefix.
late=dict(dev[0],available=list(dev[0]['available']))
late['available'][3]=4
try:
    sentence(late)
except AssertionError:
    pass
else:
    raise AssertionError('Future evidence admitted')
assert len(registry)==2 and len(reports)==2 and accessed=={'V0','V1'}
print('Native recall:',len(coarse),'/',len(truth))
print('Two-way counts:',counts)
for r in reports:
    print(r['method'],r['partition'],r['mean'],r['stress'],r['decision'])
print('STOP: no fresh challenge partition; zero admitted methods')
print('EX-008 core assertions PASS')
```

## 12. Expected output and dual scorecards

```text
Native recall: 2 / 6
Two-way counts: {'support': 2, 'oppose': 3, 'neutral': 1}
M0 V0 -0.20 -0.30 FAIL
M1 V1 -0.40 -0.45 FAIL
STOP: no fresh challenge partition; zero admitted methods
EX-008 core assertions PASS
```

Decimal formatting may differ in trailing zeros. The parent comparator on V1 is descriptive only. Comparing M0 on V0 with M1 on V1 is not a controlled estimate of improvement; the same-partition V1 comparator is provided to expose that distinction.

| Trading scorecard | M0/V0 | M1/V1 |
|---|---:|---:|
| Opportunities | 4 | 4 |
| Executed | 4 | 2 |
| Mean net per opportunity | -0.20 | -0.40 |
| Stressed mean | -0.30 | -0.45 |
| Admission | No | No |

| Method-learning scorecard | Observed fixture result |
|---|---|
| Native coverage audit | 2/6 recalled by each Top-2 policy; fallback to 6/6 |
| Opposing evidence preserved | Three discovery occurrences, including F after branch |
| Candidate lineage | Two immutable definitions; one bounded Delta |
| Independent challenges | Two logically separated partitions consumed |
| Failed candidates archived | Two reports retained |
| Qualified methods | Zero |
| Stop condition | No fresh evidence; no iterative reuse of V1 |

No annualized returns, statistical significance, runtime speedup or autonomous learning claim is warranted.

## 13. Conformance and falsification matrix

| Test | Expected | Coverage |
|---|---|---|
| T01 | Native prefix excludes impact | Core code |
| T02 | Delayed prefix rejected | Executed assertion |
| T03 | Overlapping sentences share dependency group | Executed assertion |
| T04 | Native threshold includes boundary | Executed assertion |
| T05 | Top-K omission detected | Executed assertion |
| T06 | Encoding Delta does not imply complete recall | Executed assertion |
| T07 | Both evidence directions retained | Executed assertion |
| T08 | Conflict blocks operational authorization | Logical design; no live execution |
| T09 | Frozen method digest checked | Core code |
| T10 | Entry occurs after decision | Executed assertion |
| T11 | Cost stress recomputed | Executed assertion |
| T12 | Failed gate blocks admission | Executed assertion |
| T13 | Child has distinct identity and lineage | Executed assertion |
| T14 | Exposed partition cannot be reused | Executed assertion |
| T15 | Counterexample F survives branch | Executed assertion |
| T16 | Fresh challenge may falsify discovery improvement | Executed assertion |
| T17 | Registry and reports preserved | Executed assertion |
| T18 | Actual permission isolation and full schemas | Deferred |
| T19 | Realistic fills, risk and statistical adequacy | Deferred |
| T20 | Autonomous residual localization and plugin discovery | Deferred |

The assertions are laboratory checks, not a substitute for the normative MUST requirements of SPEC-001 through SPEC-008. Python assertions must not be disabled for this demonstration; production guards require explicit exceptions and audit records.

## 14. Explicit residuals and next MVP increments

The fixture integrates selected behavior from MVP-0 through MVP-3, with only a placeholder for MVP-4. It does not establish completion of any MVP stage. The code does not implement full UTN schemas, dynamic differential trees, a trained encoding, calibrated confidence, automatic landmark discovery, persistent registry, asynchronous BU calls, real order handling or autonomous CDE. The fixed confirmation threshold and synthetic outcome generator are experimenter choices. V0 and V1 are fresh by logical protocol only, not statistically independent real-world samples. All exposed data must be retired from future independent qualification of descendants informed by it.

Next increments: implement SPEC adapters and immutable evidence store; replace the fixed segmentation with independently tested alternatives; compare native exhaustive and indexed retrieval on held-out populations; introduce dependency-aware confidence and genuine validator access isolation; add companion and subject plugins only against named residuals; reserve untouched chronological evaluation. Evaluate discovery cost and learning utility separately from trading outcomes. If a stronger baseline outperforms the SI loop, archive that result and investigate transferable methods rather than protecting the architecture from falsification.

## 15. Related documents and relay

- [Integrated architecture](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md)
- [Residual localization and BU interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [Method SOS](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md) and [independent validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [Event language](EX-001-From-Price-Series-to-Event-Sentences.md), [normalization](EX-002-XY-Normalization-and-Sensitivity-Lab.md), [two-phase search](EX-003-Pattern-CCC-and-Two-Phase-Search.md)
- [Imitation](EX-004-Traditional-Pattern-Imitation-and-Falsification.md), [two-way learning](EX-005-Two-Ways-Triggering-Method-Learning.md), [execution](EX-006-Independent-Execution-and-Validation-Lab.md), [subject intervention](EX-007-Subject-Intervention-and-Method-Branching.md)
- Planned: [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md), [falsification protocol](../research/FALSIFICATION-PROTOCOL.md), [implementation](../implementation/README.md), [nine-BU figure](../figures/Fig-011-Nine-BU-Growing-Method-Intelligence-Loop.png).

**A growing method intelligence system must preserve what it learned from failure without confusing that learning with permission to act.**
