# EX-001 — From Price Series to Event Sentences

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Version:** v0.1.0 | **Authors:** Sizhe Tan & GPT-Obot  
**Status:** Proposed bottom-up laboratory; synthetic fixture, not market validation  
**Primary units:** BU-01 Event Representation; BU-02 Sentence Discovery

## 1. Objective and scope

Demonstrate a reproducible transformation from native price observations to callable, evidence-bound Event Sentences. The experiment operationalizes MI-SESI-002 and SPEC-001. It tests representation correctness before investigating whether Event Language improves method discovery (H01).

The first laboratory uses one synthetic instrument, a fixed clock, deterministic endpoint Events and overlapping sentences. A second granularity and a segmentation-policy Delta illustrate extensions. No trading signal, profitability claim, learned CCC or qualified method is produced.

## 2. Native observation fixture

Reuse the exact eight-point fixture in SPEC-001 §12. Integer ticks stand for equally spaced observation instants; price is in synthetic currency units (SCU). All records are valid point observations in dataset revision D1. Each observation is available at its own tick; there are no processing delays in the base fixture.

| Observation | Tick | Price (SCU) | Available at |
|---|---:|---:|---:|
| O0 | 0 | 100 | 0 |
| O1 | 1 | 102 | 1 |
| O2 | 2 | 104 | 2 |
| O3 | 3 | 103 | 3 |
| O4 | 4 | 102 | 4 |
| O5 | 5 | 105 | 5 |
| O6 | 6 | 107 | 6 |
| O7 | 7 | 106 | 7 |

Each Oi resolves to an immutable source record. The following illustrative YAML uses the logical field names of SPEC-001; aliases are local to this fixture, not production UTNs.

```yaml
observation_id: O2
subject_ref: SYN-01
source_ref: D1
observation_time: 2
available_at: 2
revision_id: D1-O2
measurements:
  price:
    metric_utn: market.metric.price
    value: 104
    unit: SCU
    quality: valid
quality: valid
evidence_ref: D1/row/2
```

Production adapters must supply UTC timestamps, calendar conventions, source provenance and point-in-time revision semantics. This laboratory uses unadjusted synthetic prices.

## 3. Freeze the representation policies

| Policy alias | Definition | Parameters |
|---|---|---|
| ED2@1 | Endpoint Event | Width 2 ticks; origin 0; stride 2 |
| SG2@1 | Sliding sentence | 2 consecutive completed Events; stride 1 Event |
| SG3@1 | Sliding sentence | 3 consecutive completed Events; stride 1 Event |
| SEL@1 | Search selection | At least one Rise and one Fall; length 2 |

All policies are fixed before replay and eligible at tick 0; no outcome fitting is performed. The selection policy is a deliberately simple laboratory rule, not a recommendation. A production policy record must include the remaining SPEC-001 fields, including algorithm reference, fit cutoff, confirmation and missing-data rules, lineage and lifecycle. These fixture policies are experimental, not qualified trading methods.

For an interval from tick a to b:

- Return r = P(b)/P(a) - 1 (dimensionless).
- Delta = P(b) - P(a) (SCU).
- Slope = Delta/(b-a) (SCU/tick).
- Rise if r > 0.005; Fall if r < -0.005; Consolidation otherwise.

Use all native points in the interval as evidence. Require every scheduled point to be valid and available before completion. No interpolation is permitted in this fixture. Shared endpoint observations are allowed. Use full precision for classification and round only displayed results.

## 4. BU-01: construct Events

| Event | Interval | Evidence | Delta | Return | Slope | Type | Available |
|---|---|---|---:|---:|---:|---|---:|
| E1 | 0–2 | O0,O1,O2 | 4 | 0.040000 | 2 | Rise | 2 |
| E2 | 2–4 | O2,O3,O4 | -2 | -0.019231 | -1 | Fall | 4 |
| E3 | 4–6 | O4,O5,O6 | 5 | 0.049020 | 2.5 | Rise | 6 |

At tick 7 the interval 6–8 is incomplete. It may be recorded as a provisional prefix, but no completed Event is emitted. E1 and E2 share O2; E2 and E3 share O4. These are not disjoint evidence sets.

Example completed Event (metric definition references resolve to ED2@1):

```yaml
event_id: E2
type_utn: market.event.Fall
definition_version: ED2@1
subject_ref: SYN-01
interval: {start: 2, end: 4}
available_at: 4
granularity: ticks-2@1
metrics:
  return:
    metric_utn: market.metric.endpoint_return
    value: -0.019230769230769232
    unit: ratio
    quality: valid
    definition_ref: ED2@1
    input_refs: [O2, O4]
  slope:
    metric_utn: market.metric.endpoint_slope
    value: -1
    unit: SCU/tick
    quality: valid
    definition_ref: ED2@1
    input_refs: [O2, O4]
evidence_refs: [O2, O3, O4]
quality: valid
perspective_ref: ED2@1
state: completed
child_event_refs: []
residuals: []
```

Node Intelligence is the reusable ability to call metrics, evidence and definition-dependent operations from this object. It is not merely the string `Fall`. The native trajectory remains recoverable even when a metric summary omits intermediate values.

## 5. BU-02: overlapping Event Sentences

Apply both segmentation policies to completed Events in chronological order.

| Sentence | Event sequence | Policy | Interval | Native evidence | Available |
|---|---|---|---|---|---:|
| S1 | Rise, Fall | SG2@1 | 0–4 | O0–O4 | 4 |
| S2 | Fall, Rise | SG2@1 | 2–6 | O2–O6 | 6 |
| S3 | Rise, Fall, Rise | SG3@1 | 0–6 | O0–O6 | 6 |

S1 and S2 share E2 and three observations. S3 contains both sentences' evidence. All three are legitimate structural views, but they are not three independent statistical trials.

```yaml
sentence_id: S2
type_utn: market.sentence.ordered
subject_refs: [SYN-01]
event_refs: [E2, E3]
relation_refs: []
interval: {start: 2, end: 6}
available_at: 6
segmentation_policy_ref: SG2@1
perspective_ref: ED2@1
granularity_refs: [ticks-2@1]
evidence_refs: [O2, O3, O4, O5, O6]
state: completed
quality: valid
residuals: []
```

Ordered membership is sufficient for this MVP. Explicit relation objects may be added under SPEC-001 without changing the underlying observations.

## 6. Evidence population versus active search

At tick 6, the eligible sentence population is {S1,S2,S3}. SEL@1 selects S1 and S2 for expensive search and excludes S3 solely because its length is three. The selection record for S3 contains policy SEL@1, decision time 6, reason `length_not_2`, and its evidence references.

The population remains unchanged. S3 is callable for later comparisons, falsification or alternative selection policies. A discovery-only outcome-based filter could be studied later, but must never remove adverse cases from independent evaluation or use future outcomes in online selection.

## 7. Temporal replay and confirmation

| Cutoff | Completed Events | Completed Sentences |
|---:|---|---|
| 0–1 | none | none |
| 2–3 | E1 | none |
| 4–5 | E1,E2 | S1 |
| 6–7 | E1,E2,E3 | S1,S2,S3 |

At tick 5, E3's prefix may be visible, but its final return and Rise classification are unavailable. A local minimum at tick 4 requiring two subsequent observations for confirmation is first eligible at tick 6, not tick 4. At tick 6, O7 cannot be used as an online feature.

Availability propagates through every evidence and policy dependency: a derived object is eligible no earlier than the maximum availability of its inputs and confirmation, plus processing delay if applicable. Later source corrections create new revisions; they do not rewrite the earlier replay.

## 8. Multi-granularity extension

Enable a separate fixed policy ED4@1 with width and stride four ticks, origin 0, and identical return thresholds. At tick 4 it constructs C1 over ticks 0–4, with return 0.02, slope 0.5 SCU/tick, and type Rise. Its children are E1 and E2, with shared endpoint O2 and full coverage O0–O4.

The coarse Rise does not erase the fine-scale Fall. C1 becomes available at tick 4; it cannot serve as a completed feature at tick 2. The next coarse interval 4–8 is incomplete in this dataset. This extension demonstrates perspective-dependent representation, not a requirement for MVP-0.

## 9. Trajectory-bearing export and language rendering

BU-02 exports S2 with native coordinates [2,3,4,5,6], prices [104,103,102,105,107], validity mask [true,true,true,true,true], units SCU, evidence O2–O6, and availability 6. The endpoint trajectory [104,102,107] is a separate reduced view, not a replacement for the native sequence.

An admissible language rendering is: “S2 contains a two-tick Fall of approximately 1.923%, followed by a two-tick Rise of approximately 4.902%; both are completed at tick 6 or earlier under ED2@1. Native evidence: O2–O6.”

An inadmissible rendering is: “Institutional buying caused a profitable reversal.” Neither actor identity, causal mechanism nor executable profitability is established by the fixture.

BU-03 may later organize a population of comparable trajectories into a versioned Trajectory Channel under SPEC-003. This single export is not a learned channel. Expected channels and observed future impacts must remain distinct under SPEC-004.

## 10. Reference implementation (Python, standard library)

The following executable core checks the deterministic fixture. It is intentionally smaller than a production SPEC-001 implementation: it does not implement persistent UTNs, source revisions, full YAML contracts or qualification governance.

```python
from fractions import Fraction

P = [100, 102, 104, 103, 102, 105, 107, 106]
A = list(range(len(P)))

def events(cutoff, prices=P, availability=A):
    out = []
    for a in range(0, len(prices)-2, 2):
        b = a + 2
        if any(prices[i] is None or availability[i] > cutoff
               for i in range(a, b+1)):
            continue
        r = Fraction(prices[b], prices[a]) - 1
        label = ('Rise' if r > Fraction(5, 1000) else
                 'Fall' if r < -Fraction(5, 1000) else 'Consolidation')
        out.append(dict(id=f'E{a//2+1}', a=a, b=b, r=r, label=label,
                        evidence=set(range(a,b+1)),
                        available=max(availability[a:b+1])))
    return out

def sentences(es):
    out = []
    for k in (2, 3):
        for i in range(len(es)-k+1):
            w = es[i:i+k]
            if any(x['b'] != y['a'] for x,y in zip(w,w[1:])):
                continue
            out.append(dict(ids=tuple(e['id'] for e in w),
                            evidence=set.union(*(e['evidence'] for e in w)),
                            available=max(e['available'] for e in w)))
    return out

assert [e['r'] for e in events(6)] == [Fraction(1,25), Fraction(-1,52), Fraction(5,102)]
assert [e['label'] for e in events(6)] == ['Rise','Fall','Rise']
assert [len(sentences(events(t))) for t in range(8)] == [0,0,0,0,1,1,3,3]
s1,s2,s3 = sentences(events(6))
assert s1['evidence'] & s2['evidence'] == {2,3,4}
late = A.copy(); late[6] = 8
assert len(sentences(events(6, availability=late))) == 1
assert len(sentences(events(8, availability=late))) == 3
missing = P.copy(); missing[4] = None
assert [e['id'] for e in events(7, prices=missing)] == ['E1']
print('EX-001 core fixture: PASS')
```

## 11. Conformance and falsification matrix

| Test | Perturbation | Expected result | SPEC-001 mapping |
|---|---|---|---|
| T01 | Replay identical input | Same semantic content and stable IDs | C001,C015 |
| T02 | Resolve S2 evidence | O2–O6, exact revisions | C003 |
| T03 | Remove O4 | E2/E3 deferred or rejected; no fabricated zero | C004 |
| T04 | Delay O6 to tick 8 | E3/S2/S3 unavailable until 8 | C005 |
| T05 | Confirm turning point at tick 6 | No completed turning point at tick 4 | C006 |
| T06 | Insert provisional E3 into S2 at tick 5 | Reject/defer | C007 |
| T07 | Compare S1/S2 | Shared E2 and O2–O4 recorded | C008 |
| T08 | Build C1 | Fine/coarse coverage verifiable | C009 |
| T09 | Supply future-fitted policy or later revision | Reject from earlier view | C010 |
| T10 | Exclude S3 from active pool | S3 remains callable | C011 |
| T11 | Invent causal LLM explanation | Reject unsupported claim | C012 |
| T12 | Change SG2 during frozen run | New candidate; original unchanged | C002,C013 |
| T13 | Request O7 as feature at tick 6 | Reject | C014 |

The reference code covers a subset of these tests. Full conformance requires explicit statuses, immutable revisions, policy eligibility, provenance, and independent checks. Unsupported tests must be marked NOT RUN, not PASS.

## 12. Residual-driven representation evolution

Suppose downstream discovery reports that SG2@1 repeatedly truncates a meaningful three-Event structure. Record a representation residual with affected sentences, policy version, evidence, competing explanations (segmentation length, event granularity, metric choice), and unresolved status. BU-09 may propose a CDE Delta: enable SG3@1 alongside SG2@1, rather than overwrite existing sentences. BU-07 must independently evaluate the changed representation; BU-08 records the decision. Downstream CCCs and encodings must be version-aware.

The existence of S3 does not establish that longer sentences improve prediction. Retain both views and test their value under matched budgets. Failed variants remain reusable evidence.

## 13. Empirical experiment and exit criteria

Compare raw price windows, fixed Event Sentences, and adaptive segmentation on chronological data partitions. Match observation coverage, search budget, downstream algorithm and validation protocol. Measure representation construction cost, candidate search cost, native retrieval recall, rare-event retention, downstream falsification and independent method utility. Track shared evidence and purge overlapping train/test dependencies under SPEC-007. Fit all adaptive policies on discovery data only.

H01 is weakened if Event Language adds cost without improving retrieval or discovery, loses important rare structures, or appears beneficial only under leakage or unequal budgets. A successful synthetic fixture establishes arithmetic and temporal consistency, not H01.

MVP-0 exit requires applicable SPEC-001 conformance tests, deterministic replay, evidence resolution and explicit failure handling. Multi-granularity, learned segmentation and population-level channels are staged extensions.

## 14. Related assets and relay

- [MI-SESI-002 — Market Event Language and Representation](../papers/MI-SESI-002-Market-Event-Language-and-Representation.md)
- [SPEC-001 — Market Event and Event Sentence](../specs/SPEC-001-Market-Event-and-Event-Sentence.md)
- [SPEC-002 — Normalization and Metric Perspective](../specs/SPEC-002-Normalization-and-Metric-Perspective.md)
- [SPEC-003 — CCC, Differential Tree and Encoding](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-002 — XY Normalization and Sensitivity Lab](EX-002-XY-Normalization-and-Sensitivity-Lab.md)
- [Fig-002 — Multi-Granularity Event Sentence Language](../figures/Fig-002-Multi-Granularity-Event-Sentence-Language.png)

Planned companion links become active as assets are generated. Open residuals include adaptive granularity, irregular sampling, vocabulary growth, information loss and cross-domain transfer.

**An Event Sentence is a callable structural view of native evidence, not a substitute for that evidence.**
