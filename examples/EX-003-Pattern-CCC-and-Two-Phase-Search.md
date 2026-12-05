# EX-003 — Pattern CCC and Two-Phase Search

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Synthetic laboratory example; executable reference fixture, not market validation  
**License:** Apache-2.0

## 1. Research objective

This laboratory connects the Event Sentence representation of EX-001 and the normalization perspective of EX-002 to the native structural organization and encoding contracts of SPEC-003. It asks whether a low-cost organizational plane can call useful native structures without replacing their evidence or silently erasing protected distinctions.

The experiment separates three questions: which objects belong together under a declared native perspective; which objects an encoding calls; and which called objects survive native verification. These are not equivalent questions. The eventual trading utility of a pattern is a fourth, independent question, deliberately outside this lab.

The lab uses two independent synthetic fixtures from SPEC-003 and a third constructed trajectory experiment. No market data, fitted trading strategy or future returns are required. The reference implementation uses Python 3 and its standard library.

## 2. Architectural boundary and prerequisites

Read [SPEC-001](../specs/SPEC-001-Market-Event-and-Event-Sentence.md), [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md), and [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md). The native plane is authoritative for structural comparison; the encoding plane is a candidate generator. A native decision is itself conditional on a versioned perspective and is not absolute truth.

BU-03 constructs candidate CCCs and Differential Trees. BU-04 performs encoding-assisted calling and native verification. BU-06 may later use the verified structures as evidence, while BU-09 investigates residuals and proposes CDE changes. Neither BU-03 nor BU-04 can qualify a trading method.

![Native organization](../figures/Fig-004-Metric-CCC-and-Differential-Tree-Organization.png)

*Planned architectural illustration; not a measured result.*

## 3. Fixture A — Native metric perspective

Use four synthetic Event Sentence trajectories, each with three ordered landmarks. Landmark correspondence is fixed by the fixture; the timestamps are represented by total duration. This simplification is not a general alignment algorithm.

| Object | Native prices | Duration (min) | Normalized landmarks |
|---|---|---:|---|
| A | 100, 110, 105 | 10 | 0, 1, 0.5 |
| B | 200, 220, 210 | 12 | 0, 1, 0.5 |
| C | 100, 110, 102 | 10 | 0, 1, 0.2 |
| D | 100, 105, 110 | 10 | 0, 0.5, 1 |

For nonconstant trajectories define z_i=(p_i-p_0)/(max(p)-min(p)). Constant trajectories require a separate policy and are rejected by this fixture. Define the perspective P-A-v1:

```
D(A,B) = 0.8 * mean(abs(z_A - z_B))
       + 0.2 * min(1, abs(duration_A-duration_B)/10)
```

Native price amplitude, duration, source revision and landmark order remain inspectable. The formula is a scoped dissimilarity, not a claim that every SI comparison is a mathematical metric. In particular, offset and amplitude normalization can collapse distinct native trajectories.

| Pair | Native dissimilarity |
|---|---:|
| A–B | 0.0400 |
| A–C | 0.0800 |
| A–D | 0.2667 |
| B–C | 0.1200 |
| B–D | 0.3067 |
| C–D | 0.3467 |

At threshold 0.10, A is close to B and C, but B is not close to C. Thus a threshold neighborhood is not a transitive equivalence class.

## 4. Candidate CCC construction and Differential Tree

Compare single-linkage connectivity against deterministic complete-linkage agglomeration, using lexicographic tie-breaking. The former returns {A,B,C} and {D}; the latter returns {A,B}, {C}, {D}. The first merge is A–B at 0.04. Adding C would raise the group diameter to 0.12 and violates the declared 0.10 bound.

A candidate CCC is more than the cluster ID. Record shared ordered relations, permitted variation, protected distinctions, member references, pairwise comparisons and unresolved relations. For the A–B candidate, the shared relation is rise then fall, the normalized terminal landmark is 0.5, and the duration difference is two minutes. The amplitude difference is retained in native evidence; its functional significance remains unresolved. C is a nearby alternative with a deeper normalized retracement. D is a different monotonic trajectory. None has impact evidence.

An illustrative tree view is:

```
ROOT / P-A-v1
  RISE_THEN_FALL
    CCC-AB (candidate)
      A@1
      B@1
    C@1 (unresolved nearby alternative)
  MONOTONIC_RISE
    D@1
  OTHERS (reserved for unresolved classification)
```

This is a logical routing tree, not a proof of a universal taxonomy. Preserve A–C and B–C cross-links with their own scores; tree membership must not erase them. The empty OTHERS node is a reserved address, not an invented observation. A directional calling link does not automatically imply its reverse. A missing pairwise comparison is unknown, not zero.

Example candidate record (illustrative subset of SPEC-003):

```yaml
ccc_utn: lab:pattern:AB
version: 1
perspective_ref: P-A-v1
construction_ref: complete-linkage-0.10-v1
member_refs: [A@1, B@1]
shared_relation_refs: [rise-then-fall, terminal-normalized-0.5]
native_comparison_refs: [AB-distance-0.04]
permitted_variation_refs: [duration-difference-2min]
protected_distinction_refs: [native-amplitude, landmark-order]
unresolved_refs: [functional-impact, C-neighborhood]
lifecycle_state: candidate
```

The record is a projection for teaching, not a complete serialized CCCOrganization contract. A production record also needs scope, evidence, availability, lineage and other fields specified in SPEC-003.

## 5. Fixture B — Encoding distortion and candidate calling

Use the independent SPEC-003 fixture below. Its distances are stipulated, not calculated from Fixture A or learned by an embedding model. Query coordinate is zero; the native acceptance threshold is 0.30. All candidates initially have available, compatible evidence and no protected-feature violations.

| Candidate | Euclidean distance | Native distance | Signed residual (vector minus native) |
|---|---:|---:|---:|
| A | 0.10 | 0.80 | -0.70 |
| B | 0.20 | 0.20 | 0.00 |
| C | 0.45 | 0.25 | +0.20 |
| D | 0.90 | 0.90 | 0.00 |

Negative residual means compression in this common illustrative scale; positive residual means expansion. In general, compare calibrated distances rather than subtracting arbitrary incomparable scales. The mean absolute residual is 0.225. A is a false call; C is a missed call at K=2. Neither is proof that the native structure itself should be changed.

## 6. Two-phase search and coverage

Phase I ranks eligible vectors by Euclidean distance, with stable ID tie-breaking. Phase II verifies unique called objects against the native perspective, protected features, availability and exact revisions. Verification decisions are ACCEPTED, REJECTED, CONFLICT, UNKNOWN or NOT_COMPARABLE. The minimal fixture implements the first, second and fourth; the remaining decisions are required in a full implementation.

Exhaustive native reference: {B,C}. Define candidate precision as relevant called objects divided by calls; candidate recall as relevant called objects divided by all reference matches. Verified precision and recall use the accepted set. An empty denominator is undefined, not perfect performance.

| Policy | Called | Accepted | Candidate precision | Verified precision | Verified recall | Native comparisons |
|---|---|---|---:|---:|---:|---:|
| Native exhaustive | A,B,C,D | B,C | 0.50 | 1.00 | 1.00 | 4 |
| Top-2 + native | A,B | B | 0.50 | 1.00 | 0.50 | 2 |
| Top-3 + native | A,B,C | B,C | 0.667 | 1.00 | 1.00 | 3 |

Candidate recall equals verified recall in this clean fixture. The comparison counts exclude index construction, vector search, governance checks and reference audits. They are not measured wall-clock savings. Without the exhaustive reference audit, the caller cannot know C was missed. Report coverage as unknown when the budget prevents a complete scan and no valid audit estimate exists.

![Two-phase search](../figures/Fig-005-Encoding-and-Two-Phase-Localization.png)

*Planned illustration of the calling and verification planes.*

## 7. Fixture C — A computed encoding, not a stipulated table

Reuse the native distance of Fixture A. Construct a query Q=(100,110,105), duration 10. Create four new reference trajectories:

| ID | Prices | Duration | Interpretation |
|---|---|---:|---|
| F | 100,110,105 | 40 | Same shape, different duration |
| G | 200,220,210 | 10 | Same shape and duration |
| H | 100,110,103 | 10 | Nearby shape |
| I | 100,105,110 | 10 | Different landmark structure |

Define frozen encoder E0 as the one-dimensional terminal normalized landmark. Its Euclidean distance is the absolute difference in terminal landmark. Use native threshold 0.10. Native distances F=0.20, G=0, H=0.053333..., I=0.266666.... The exact reference is {G,H}. E0 ranks F,G,H,I (ties by ID). K=2 misses H and calls F unnecessarily.

Propose E1=(terminal normalized landmark, 0.1*duration_minutes). E1 ranks G,H,I,F for this fixture. K=2 calls G,H. Native verification is unchanged. This is a candidate encoder Delta designed after seeing E0's failure; it is not independent evidence of generalization. The duration weight is an authored experimental choice, not a learned optimum. A separate held-out population must test the Delta, including longer-duration legitimate matches and cases where terminal landmarks hide different internal paths.

## 8. Governance and counterexamples

Apply the following independent changes to Fixture B:

- B violates a protected feature: reject B even though its scalar distance is 0.20.
- C becomes available after the decision cutoff: exclude it before ranking. Historical discovery may inspect it later, but cannot retroactively insert it into the online result.
- A's native revision changes while its index entry remains stale: mark the call UNKNOWN, require rebuild or an explicitly authorized native fallback.
- K=1 returns only A, which fails native verification: the accepted set is empty but coverage is unknown. Do not assert that no matching structure exists.
- Duplicate routes call B twice: count one unique native verification, preserve both routing traces in a full implementation.
- A missing native comparison cannot be accepted merely because its encoded distance is small.

These cases demonstrate why a fast index alone cannot serve as a qualification mechanism. Availability is an attribute of evidence, not simply the timestamp of the underlying event.

## 9. Executable reference implementation

Save the following code as `ex003.py` and run `python3 ex003.py`. It is intentionally a small deterministic fixture, not a production index or a complete implementation of the SPEC-003 schemas.

```python
from itertools import combinations
from math import isclose, dist
from statistics import mean


def norm(p):
    span = max(p) - min(p)
    if span == 0:
        raise ValueError('constant trajectory requires separate policy')
    return tuple((v - p[0]) / span for v in p)


def native(a, b):
    p, t = a
    q, u = b
    x, y = norm(p), norm(q)
    if len(x) != len(y):
        raise ValueError('landmark correspondence required')
    return .8 * mean(abs(i-j) for i,j in zip(x,y)) + .2 * min(1,abs(t-u)/10)


def groups(objects, threshold, complete):
    g = [(k,) for k in sorted(objects)]
    while True:
        options = []
        for i,j in combinations(range(len(g)),2):
            ds = [native(objects[a],objects[b]) for a in g[i] for b in g[j]]
            score = max(ds) if complete else min(ds)
            if score <= threshold + 1e-12:
                options.append((score,g[i],g[j],i,j))
        if not options:
            return sorted(g)
        _,a,b,i,j = min(options)
        g = sorted([v for k,v in enumerate(g) if k not in (i,j)] + [tuple(sorted(a+b))])


def search(rows, k, cutoff=10, threshold=.30):
    # row: (id, vector distance, native distance, available_at,
    #       protected_ok, index_revision, native_revision)
    if k < 0:
        raise ValueError('negative budget')
    eligible = [r for r in rows if r[3] <= cutoff]
    unique = {}
    for r in eligible:
        if r[0] in unique and unique[r[0]] != r:
            raise ValueError('ambiguous duplicate reference')
        unique[r[0]] = r
    ranked = sorted(unique.values(), key=lambda r:(r[1],r[0]))
    decisions = {}
    comparisons = 0
    for name,vd,nd,at,protected,iv,nv in ranked[:k]:
        if iv != nv or nd is None:
            decisions[name] = 'UNKNOWN'
            continue
        comparisons += 1
        decisions[name] = 'ACCEPTED' if protected and nd <= threshold else 'REJECTED'
    accepted = {n for n,v in decisions.items() if v == 'ACCEPTED'}
    coverage = 'exhaustive' if len(decisions)==len(ranked) and 'UNKNOWN' not in decisions.values() else 'unknown'
    return list(decisions), accepted, decisions, coverage, comparisons


def ratio(a,b):
    return a/b if b else None


def metrics(called, accepted, truth):
    c = set(called)
    return (ratio(len(c & truth),len(c)), ratio(len(c & truth),len(truth)),
            ratio(len(accepted & truth),len(accepted)),ratio(len(accepted & truth),len(truth)))


a = {'A':((100,110,105),10),'B':((200,220,210),12),
     'C':((100,110,102),10),'D':((100,105,110),10)}
expected = [.04,.08, .8/3,.12,.8/3+.04,.8*1.3/3]
for (i,j),v in zip(combinations(a,2),expected):
    assert isclose(native(a[i],a[j]),v,abs_tol=1e-12)
assert groups(a,.10,False)==[('A','B','C'),('D',)]
assert groups(a,.10,True)==[('A','B'),('C',),('D',)]

b = [(n,v,d,0,True,1,1) for n,v,d in
     [('A',.10,.80),('B',.20,.20),('C',.45,.25),('D',.90,.90)]]
truth = search(b,4)[1]
assert truth == {'B','C'}
assert isclose(mean(abs(r[1]-r[2]) for r in b),.225)
for k in (2,3,4):
    c,s,dec,cov,count = search(b,k)
    print('B',k,c,sorted(s),metrics(c,s,truth),cov,count)
assert metrics(*search(b,2)[:2],truth)==(.5,.5,1.,.5)
assert metrics(*search(b,3)[:2],truth)==(2/3,1.,1.,1.)
assert search(b,1)[1]==set() and search(b,1)[3]=='unknown'
assert search(b+[b[1]],3)[4]==3

def change(rows,name,index,value):
    return [tuple(value if j==index else x for j,x in enumerate(r)) if r[0]==name else r for r in rows]

assert search(change(b,'B',4,False),4)[2]['B']=='REJECTED'
assert 'C' not in search(change(b,'C',3,11),4)[0]
assert search(change(b,'A',6,2),4)[2]['A']=='UNKNOWN'
assert search(change(b,'B',2,None),4)[2]['B']=='UNKNOWN'

q = ((100,110,105),10)
refs = {'F':((100,110,105),40),'G':((200,220,210),10),
        'H':((100,110,103),10),'I':((100,105,110),10)}

def encode(obj, version):
    p,t = obj
    z = norm(p)[-1]
    return (z,) if version==0 else (z,.1*t)

for version in (0,1):
    rows = [(n,dist(encode(q,version),encode(obj,version)),native(q,obj),0,True,1,1)
            for n,obj in refs.items()]
    truth = search(rows,4,threshold=.10)[1]
    assert truth=={'G','H'}
    called,accepted,_,coverage,count = search(rows,2,threshold=.10)
    assert called == (['F','G'] if version==0 else ['G','H'])
    assert accepted == ({'G'} if version==0 else {'G','H'})
    print('C',version,called,sorted(accepted),metrics(called,accepted,truth),coverage,count)
print('EX-003 core assertions PASS')
```

## 10. Expected results and interpretation

Fixture A exposes the difference between local neighborhood connectivity and bounded CCC membership. Fixture B shows that native verification can eliminate a false call without recovering a missed call. Fixture C demonstrates a concrete feature omission: duration was absent from E0, and adding it changes the calling order. The native definition remains frozen.

In Fixture C, E0 and E1 both spend two native comparisons. Verified recall rises from 0.5 to 1 on the design fixture; verified precision is 1 in both. This is a diagnostic result, not an independent performance claim. The extra coordinate may increase indexing costs and cause new distortions elsewhere. Both policies report unknown runtime coverage at K=2 despite the laboratory audit knowing the truth.

## 11. Residual localization and constrained evolution

Maintain separate residual classes: native structural ambiguity, encoding distortion, calling budget/coverage, stale dependencies, and missing or conflicting evidence. A false call can arise from compression, a poor prototype, an inappropriate perspective or an outdated index. A missed call can arise from expansion, a routing gate or insufficient K. Do not collapse these explanations into a single error count.

Example Delta record (illustrative):

```yaml
delta_id: EX003-E0-E1
parent_encoder_ref: E0@1
candidate_encoder_ref: E1@1
residual_refs: [F-false-call, H-missed-call]
change: add-scaled-duration-coordinate
protected_dependencies: [native-perspective, native-threshold, evidence-revisions]
validation_status: candidate
rollback_ref: E0@1-compatible-index
```

Freeze the candidate encoder and rebuild its index as one compatible snapshot. Evaluate on new data before activation. If the new encoder fails, restore the parent snapshot, not merely its vector coordinates. Alternative Deltas include increasing K, adding a local prototype, tree-assisted routing or native fallback. Compare costs and coverage before selecting a change. A CCC split requires native evidence of a protected structural distinction; encoding error alone is insufficient.

## 12. Sensitivity and independent validation plan

Use a separate development population to choose encoder dimensions, scale factors, K and routing policies. Freeze the selected policy before testing. Generate held-out trajectories with different duration, amplitude, local warping, landmark order and rare branches; use EX-002 perturbation families where applicable. Include incompatible and missing evidence. For each query, establish a native exhaustive reference using only eligible evidence. Evaluate candidate recall, verified recall, false-call rate, rare-branch recall, abstention, total latency, memory, index update cost and native comparisons. Stratify by perspective and branch, not only pooled averages.

Compare exhaustive native, tree-assisted native, vector-only diagnostic, two-phase E0, two-phase E1 and adaptive K with a frozen budget policy. Count all fitting, indexing, audit and fallback costs separately and in total. A vector-only baseline must never issue structural ACCEPTED decisions in operational use. Falsify the proposed advantage if coverage falls below a preregistered bound, protected distinctions are lost, or total costs exceed native search at matched quality. No threshold for market deployment is established here.

## 13. Conformance and falsification matrix

| Test | SPEC-003 relationship | Expected result | Scope |
|---|---|---|---|
| T01 | C004 | Non-transitive A/B/C neighborhood | Executable |
| T02 | C004,C005 | Different grouping policies produce different groups | Executable grouping only |
| T03 | C003 | Missing native comparison is UNKNOWN | Executable |
| T04 | C006 | Protected violation rejects B | Executable |
| T05 | C012 | Stale revision is UNKNOWN | Executable |
| T06 | C013 | Native threshold rejects false call A | Executable |
| T07 | C014 | Empty partial result has unknown coverage | Executable |
| T08 | C015 | K=2 and K=3 reproduce reference metrics | Executable |
| T09 | C016 | Duplicate call consumes one verification | Executable |
| T10 | C017 | Future C excluded | Executable |
| T11 | C011,C015 | Frozen computed E0/E1 ranking and recall | Executable fixture |
| T12 | C007,C008,C009 | Tree integrity, OTHERS and directional links | Planned full contract test |
| T13 | C018 | Structural match cannot qualify trading method | Planned integration test |
| T14 | C019,C020 | Candidate snapshot isolation and rollback | Planned integration test |
| T15 | C001,C002,C010 | Exact identity, perspective and finite vector checks | Planned full contract test |

The reference code covers only the indicated fixture behavior. It does not implement full schema validation, persistence, directional links, approximate indexing, confidence, production data isolation or lifecycle governance. Passing these assertions is not full SPEC-003 conformance.

## 14. Relay and next experiment

The experiment supports a concrete research opening: distribute intelligence across native relations, normalization, encoding, Node Intelligence and Link Intelligence, rather than demanding that a vector alone preserve every relation. Investigate local encoders, professional BU specialization, residual-driven index repair and cross-perspective calling. Preserve native evidence for all such experiments.

Related work within this repository:

- [MI-SESI-004 — Metric Distance and Structural Organization](../papers/MI-SESI-004-Metric-Distance-and-Structural-Organization.md)
- [MI-SESI-005 — CCC Encoding and Two-Phase Localization](../papers/MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md)
- [EX-002 — XY Normalization and Sensitivity Lab](EX-002-XY-Normalization-and-Sensitivity-Lab.md)
- [EX-004 — Traditional Pattern Imitation and Falsification](EX-004-Traditional-Pattern-Imitation-and-Falsification.md) (planned)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)

**Closing principle:** Encoding calls intelligence; native evidence verifies the call; residuals guide the evolution of both planes. Neither proximity nor structural membership alone establishes trading utility.
