# EX-006 — Independent Execution and Validation Lab

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Synthetic executable reference fixture; full implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose

This laboratory implements a deliberately small boundary between method discovery and method qualification. A candidate may exhibit convincing structural evidence and positive retrospective returns yet fail execution integrity, evidence adequacy or robustness. The laboratory makes those distinctions observable and testable without requiring a live market, brokerage connection or proprietary data.

The experiment follows MI-SESI-009 and SPEC-007 Fixtures A–D. It tests deterministic accounting, point-in-time evidence, order latency, conservative ambiguity handling, protected evaluation isolation, qualification gates and lifecycle handoff. It does not implement an autonomous pattern recognizer or claim that any trading method is profitable.

## 2. Research questions and responsibilities

1. Can an independently frozen candidate be replayed without using information unavailable at the decision cutoff?
2. Can execution cost reverse a seemingly useful method's result?
3. Can the system retain abstentions, failed orders and opposing outcomes rather than selectively reporting successes?
4. Can validation failure become a reusable residual without granting the proposer access to protected data for repeated tuning?
5. Can the registry prevent a child from inheriting the parent's qualification?

BU-05 proposes; BU-06 assembles two-way evidence; BU-07 evaluates the frozen candidate; BU-08 independently checks admission and lifecycle; BU-09 proposes constrained deltas. These are logical authority boundaries, not necessarily separate computers. The reference program uses one process for reproducibility and therefore does not demonstrate operational access isolation.

## 3. Frozen experimental contract

The following abbreviated contract is a fixture, not a replacement for the complete SPEC-006 and SPEC-007 schemas. Time in the replay is represented by integer seconds relative to a synthetic session; a production implementation uses UTC timestamps and explicit availability times.

```yaml
method_ref: MI-LAB-M0:v1
source: native_discovery
lifecycle_state: under_validation
instrument: SYNTHETIC-ONE
execution:
  direction: long_only
  quantity: 1
  leverage: false
  concurrent_positions: 0_or_1
  entry_price: 100.00
  round_trip_cost: 0.30
  latency_seconds: 2
  ambiguous_bar_policy: conservative_stop_first
  financing: 0
validation:
  population: [A, B, C, D, E, F]
  required_gates: [G0, G1, G2, G3, G4, G5, G6]
  gate_aggregation: all_pass
  discovery_and_evaluation: disjoint
  protected_results_reuse: prohibited_for_fresh_child_validation
  admission_authority: BU-08
```

Freeze the method, dependencies, outcome definition, costs, baselines, split boundaries, gate criteria and candidate budget before opening evaluation data. Record a canonical digest; a digest proves equality of serialized bytes, not correctness or authenticity. Production manifests must also include data revisions, code versions and policy references. The fixture hashes only a small policy dictionary.

## 4. Fixture A — Complete opportunity ledger

All opportunities are non-overlapping. Entry and exit prices are stipulated executable prices in this synthetic fixture, not bar-close fill assumptions. A, B, D and F are eligible for execution; C is conflicting and E unknown. Their decisions are supplied inputs, not outputs of a learned confidence model.

| Opportunity | Decision | Entry | Exit | Gross P&L | Cost | Net P&L |
|---|---|---:|---:|---:|---:|---:|
| A | Execute | 100 | 102 | 2.00 | 0.30 | 1.70 |
| B | Execute | 100 | 99 | -1.00 | 0.30 | -1.30 |
| C | Conflict / abstain | — | — | 0 | 0 | 0 |
| D | Execute | 100 | 100.20 | 0.20 | 0.30 | -0.10 |
| E | Unknown / abstain | — | — | 0 | 0 | 0 |
| F | Execute | 100 | 101 | 1.00 | 0.30 | 0.70 |
| Total | 4 of 6 | | | 2.20 | 1.20 | 1.00 |

The executed-trade net win rate is 2/4; execution coverage is 4/6. The opportunity-normalized net result is 1/6 currency units, not a percentage portfolio return. With initial cash 1000 and sequential completed trades, realized equity is 1000, 1001.70, 1000.40, 1000.40, 1000.30, 1000.30, 1001.00. Maximum realized-equity drawdown is 1.40 currency units (approximately 0.1398% of the peak). Intratrade drawdown is unknown. Abstentions have zero realized trading P&L, not zero opportunity cost or evidence of a correct forecast.

### Cost sensitivity

Holding fills and decisions fixed, net P&L is 2.20 − 4c, where c is round-trip cost per executed opportunity.

| Cost | Net P&L |
|---:|---:|
| 0.00 | 2.20 |
| 0.15 | 1.60 |
| 0.30 | 1.00 |
| 0.45 | 0.40 |
| 0.55 | 0.00 |
| 0.60 | -0.20 |
| 0.75 | -0.80 |

Break-even cost is 0.55. A hypothetical preregistered stress requirement of nonnegative net result at cost 0.60 fails. This is a sensitivity result, not a calibrated estimate of market friction. Changing costs may also change eligibility and execution behavior in a real system; the fixed-decision experiment isolates one factor.

## 5. Fixture B — Temporal integrity and execution integrity

A bar closes at 10:05:00 and becomes available at 10:05:01. A decision at 10:05:00 using its close is invalid. A decision at 10:05:02 may use it, provided every dependency is also available. Submission at 10:05:03 with two seconds latency permits the earliest fill at 10:05:05, not 10:05:04.

| Check | Expected |
|---|---|
| Decision at close before availability | G1 violation |
| Decision after availability | Temporal check passes |
| Fill one second too early | G2 violation |
| Fill at earliest permitted instant | Timing check passes |
| Two-share order, fills of one and two | Overfill rejected |
| Two-share order, one-share fill | Partial fill, remaining quantity one |
| Both stop 98 and target 103 touched in one bar | Conservative stop 98 under frozen policy |

The last example assumes a synthetic bar with low 97, high 104 and no gap or intrabar ordering information. The stop-first convention is a registered simulation assumption, not a claim about actual fill prices. An alternative policy may return AMBIGUOUS and defer scoring. Choosing the favorable target after observing the outcome is prohibited. Real fills require liquidity, spread, gap and queue modeling; a timing pass alone does not establish executability.

## 6. Fixture C — Protected data and dependence

A discovery occurrence uses features [1,5] and outcomes [6,10], with inclusive endpoints. Protected evaluation starts at 8. The occurrence is purged because its information interval overlaps protected time. A separate embargo may exclude additional nearby observations under the frozen split policy. All fitted transformations, CCCs, encodings and thresholds must obey the same split, not only the final trading rule.

Two evaluation sentences sharing outcome evidence O-1 are two structural occurrences but only one distinct outcome group in this fixture. Distinct group count is a diagnostic, not a general estimator of effective sample size. Overlap, serial dependence and regime changes require stronger statistical analysis.

Once protected results are revealed and used to modify a threshold, that population is development evidence for the child. It cannot provide fresh qualification evidence for the child, even if the parent had been independently qualified. Use a new protected population or return INCONCLUSIVE. Record all attempted candidates to expose adaptive multiple testing.

## 7. Fixture D — Seven gates and registry handoff

| Gate | Responsibility | Example status for Fixture A |
|---|---|---|
| G0 | Conformance | INCONCLUSIVE: partial fixture only |
| G1 | Temporal Integrity | INCONCLUSIVE: no full dependency audit |
| G2 | Execution Integrity | INCONCLUSIVE: stipulated fills only |
| G3 | Evidence Adequacy | INCONCLUSIVE: four synthetic trades |
| G4 | Comparative Utility | INCONCLUSIVE: no protected baseline comparison |
| G5 | Robustness | FAIL under the illustrative cost stress rule |
| G6 | Falsification | INCONCLUSIVE: no independent challenge population |

Aggregate FAIL if any required gate fails; otherwise INCONCLUSIVE if any is missing or inconclusive; otherwise PASS. No weighted average can compensate for a failed gate. The actual fixture cannot qualify a trading method.

Separately test the lifecycle with mock reports: six PASS and G3 INCONCLUSIVE must not admit; G2 FAIL overrides all other PASS; seven PASS permits admission checks but not automatic activation. A report available at t3 and admitted at t4 permits new simulated exposure only from t4, within scope and subject to current risk checks. A child starts as a candidate; a suspended parent cannot initiate new exposure. Existing positions require a separately frozen risk/exit policy. Mock PASS values exercise control flow only and are not evidence of actual qualification.

## 8. Dual evaluation scorecards

Trading performance records gross and net P&L, explicit costs, execution coverage, realized drawdown and net win rate. Record unavailable metrics explicitly: intratrade risk, capacity, benchmark-relative utility, statistical uncertainty and annualized risk-adjusted returns. Four trades do not support a reliable Sharpe estimate.

Method learning performance is separate: number of proposed candidates, rejected or inconclusive candidates, residual localization cost, independently validated branches, time to qualification, reusable failure evidence and transfer success. In this fixture one candidate is replayed, one cost-sensitive residual is exposed, and zero methods are independently qualified. No claim of faster discovery or better learning is warranted without matched baselines and repeated experiments.

A no-trade baseline has zero realized P&L under these assumptions, but comparing one synthetic positive result against it does not establish comparative utility. Future experiments should include frozen simple rules, human-seeded methods and native SI methods with matched data, cost and candidate budgets.

## 9. Residual-driven handoff

```yaml
residual_utn: MI-LAB-R-COST-001
method_ref: MI-LAB-M0:v1
category: execution_cost_sensitivity
observation: net_result_changes_sign_at_cost_above_0.55
competing_explanations:
  - insufficient_gross_edge
  - unrealistic_cost_assumption
  - low_value_triggering_occurrences
status: detected
proposed_calling_paths:
  - audit_cost_and_fill_model
  - localize_low_margin_occurrences
  - propose_frozen_cost_aware_candidate
qualification_effect: no_admission
```

The cost residual does not establish a unique cause. For example, D has positive gross and negative net outcome; excluding D after seeing evaluation results is a candidate delta, not an improvement proven by independent evidence. BU-09 may propose a cost-aware trigger or abstention policy using development data, preserve lineage, and request fresh validation. BU-07 should expose only authorized diagnostics until the protected set is retired. BU-08 must not transfer qualification automatically.

## 10. Python reference implementation

Save the following block as `ex006.py` and run `python3 ex006.py`. It uses the standard library and decimal arithmetic. It is a fixture runner, not an order management system or a complete implementation of the normative specifications.

```python
from decimal import Decimal as D
from hashlib import sha256
import json

OPPS = [('A','EXECUTE','102'), ('B','EXECUTE','99'),
        ('C','CONFLICT',None), ('D','EXECUTE','100.20'),
        ('E','UNKNOWN',None), ('F','EXECUTE','101')]
GATES = tuple('G'+str(i) for i in range(7))

def digest(policy):
    return sha256(json.dumps(policy, sort_keys=True,
                             separators=(',', ':')).encode()).hexdigest()

def replay(cost):
    cost = D(cost)
    assert cost >= 0
    rows, equity = [], [D('1000')]
    for key, decision, exit_price in OPPS:
        executed = decision == 'EXECUTE'
        gross = D(exit_price)-D('100') if executed else D(0)
        fee = cost if executed else D(0)
        net = gross-fee
        rows.append((key, decision, gross, fee, net))
        equity.append(equity[-1]+net)
    peak, dd = equity[0], D(0)
    for value in equity:
        peak = max(peak, value)
        dd = max(dd, peak-value)
    return rows, equity, dd

def temporal_ok(availability, decision):
    return all(t <= decision for t in availability)

def fill_ok(decision, submit, latency, fill):
    return latency >= 0 and decision <= submit and fill >= submit+latency

def remaining(order_qty, fills):
    if order_qty <= 0 or any(q <= 0 for q in fills) or sum(fills)>order_qty:
        raise ValueError('invalid fill quantity')
    return order_qty-sum(fills)

def ambiguous_exit(low, high, stop, target, policy):
    if low <= stop and high >= target:
        if policy == 'conservative_stop_first':
            return stop
        if policy == 'mark_ambiguous':
            return None
        raise ValueError('unregistered policy')
    raise ValueError('fixture requires both levels touched')

def overlaps(a, b):
    return max(a[0], b[0]) <= min(a[1], b[1])

def purge(feature, outcome, protected):
    return overlaps(feature, protected) or overlaps(outcome, protected)

def fresh_for_child(population, exposed_populations):
    return population not in exposed_populations

def aggregate(report):
    if any(v not in ('PASS','FAIL','INCONCLUSIVE') for v in report.values()):
        raise ValueError('invalid gate status')
    if set(report)-set(GATES):
        raise ValueError('unknown gate')
    states = [report.get(g,'INCONCLUSIVE') for g in GATES]
    if 'FAIL' in states:
        return 'FAIL'
    return 'PASS' if all(s=='PASS' for s in states) else 'INCONCLUSIVE'

def can_admit(report, report_ref, method_ref, available, admission, scope_ok):
    return (aggregate(report)=='PASS' and report_ref==method_ref
            and available<=admission and scope_ok)

def can_open(state, admission, now, scope_ok, risk_ok):
    return (state=='qualified_active' and admission is not None
            and admission<=now and scope_ok and risk_ok)

def run():
    policy = {'method':'MI-LAB-M0:v1','cost':'0.30','quantity':1}
    frozen = digest(policy)
    assert digest(dict(reversed(list(policy.items())))) == frozen
    assert digest(dict(policy,cost='0.60')) != frozen
    rows, equity, dd = replay('0.30')
    assert len(rows)==6
    executed = [r for r in rows if r[1]=='EXECUTE']
    assert len(executed)==4 and sum(r[4]>0 for r in executed)==2
    assert sum(r[2] for r in rows)==D('2.20')
    assert sum(r[3] for r in rows)==D('1.20')
    assert sum(r[4] for r in rows)==D('1.00')
    assert equity[-1]==D('1001.00') and dd==D('1.40')
    assert all(r[2:]==(D(0),D(0),D(0)) for r in rows if r[1]!='EXECUTE')
    for cost, expected in [('0','2.20'),('0.15','1.60'),('0.30','1.00'),
                           ('0.45','0.40'),('0.55','0'),('0.60','-0.20'),('0.75','-0.80')]:
        actual = sum(r[4] for r in replay(cost)[0])
        assert actual==D(expected)
        print('cost',cost,'net',actual)
    assert not temporal_ok([301],300)
    assert temporal_ok([301],302)
    assert not temporal_ok([301,303],302)
    assert not fill_ok(302,303,2,304)
    assert fill_ok(302,303,2,305)
    assert remaining(2,[1])==1 and remaining(2,[1,1])==0
    try:
        remaining(2,[1,2])
    except ValueError:
        pass
    else:
        raise AssertionError('overfill accepted')
    assert ambiguous_exit(97,104,98,103,'conservative_stop_first')==98
    assert ambiguous_exit(97,104,98,103,'mark_ambiguous') is None
    assert purge((1,5),(6,10),(8,20))
    assert not purge((1,3),(4,7),(8,20))
    assert len(set(['O-1','O-1']))==1
    assert not fresh_for_child('P1',{'P1'})
    assert fresh_for_child('P2',{'P1'})
    mock = dict.fromkeys(GATES,'PASS')
    assert aggregate(dict(mock,G3='INCONCLUSIVE'))=='INCONCLUSIVE'
    assert aggregate(dict(mock,G2='FAIL',G3='INCONCLUSIVE'))=='FAIL'
    assert aggregate({})=='INCONCLUSIVE'
    assert aggregate(mock)=='PASS'
    actual = dict.fromkeys(GATES,'INCONCLUSIVE')
    actual['G5']='FAIL'
    assert aggregate(actual)=='FAIL'
    assert not can_admit(actual,'M0:v1','M0:v1',3,4,True)
    assert can_admit(mock,'M0:v1','M0:v1',3,4,True)
    assert not can_admit(mock,'M0:v1','M1:v1',3,4,True)
    assert not can_admit(mock,'M0:v1','M0:v1',3,2,True)
    assert not can_open('qualified_active',4,3,True,True)
    assert can_open('qualified_active',4,4,True,True)
    assert not can_open('suspended',4,5,True,True)
    assert not can_open('candidate',None,5,True,True)
    assert not can_open('qualified_active',4,5,True,False)
    assert not can_open('qualified_active',4,5,False,True)
    print('EX-006 core assertions: PASS')

if __name__ == '__main__':
    run()
```

## 11. Conformance and falsification matrix

These local test identifiers are not replacements for SPEC-007 normative identifiers. Passing an executable fixture tests the listed narrow behavior only.

| Test | Expected | Coverage |
|---|---|---|
| T01 | Canonical policy digest stable; change detected | Executable |
| T02 | Complete six-opportunity ledger | Executable |
| T03 | Gross minus cost equals net | Executable |
| T04 | Abstentions retained and not charged | Executable |
| T05 | Cost break-even and sign reversal | Executable |
| T06 | Realized equity drawdown | Executable |
| T07 | Future or delayed dependency rejected | Executable |
| T08 | Early fill rejected | Executable |
| T09 | Partial fill and overfill checks | Executable |
| T10 | Ambiguous bar follows registered policy | Executable |
| T11 | Overlapping discovery occurrence purged | Executable |
| T12 | Shared outcome group not double-counted | Executable |
| T13 | Exposed population not fresh for child | Executable |
| T14 | Missing, failed or inconclusive gates block admission | Executable |
| T15 | Child, suspension, scope and risk checks | Executable |
| T16 | Independent access controls and immutable audit log | Planned |
| T17 | Realistic fill calibration and statistical validation | Planned |
| T18 | Complete Method SOS and BU interface conformance | Planned |

## 12. Integration and next experiment

BU-07 consumes a frozen Method SOS, decision trace, execution policy and protected evaluation manifest. It returns a version-bound evaluation report, gate statuses, scorecards and residual references. BU-08 checks report provenance, scope, timing and lifecycle authorization. BU-09 receives permitted residuals and proposes candidate deltas. BU-05 and BU-06 cannot override validation gates. The next lab, EX-007, introduces subject intervention hypotheses and tests whether they help localize failures without claiming identity from price alone.

## 13. Explicit residuals and limitations

The fixture does not model actual market data, short selling, order books, spread variation, partial-fill prices, portfolio interactions, financing, corporate actions or market impact. It does not estimate statistical significance, demonstrate secure independent roles, or implement a full temporal dependency graph. Cost thresholds and mock reports are pedagogical choices. No actual qualification, investment recommendation or real-world profitability claim follows. Future work must preregister gate thresholds, calibrate execution, test independent data, audit repeated searches and compare matched baselines.

## 14. Related documents

- [MI-SESI-009 — Execution, Validation and Method Qualification](../papers/MI-SESI-009-Execution-Validation-and-Method-Qualification.md)
- [SPEC-006 — Trading Method SOS and Lifecycle](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md)
- [SPEC-007 — Execution and Independent Validation](../specs/SPEC-007-Execution-and-Independent-Validation.md)
- [SPEC-008 — Residual Localization and BU Interfaces](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EX-005 — Two-Ways Triggering Method Learning](EX-005-Two-Ways-Triggering-Method-Learning.md)
- [EX-007 — Subject Intervention and Method Branching](EX-007-Subject-Intervention-and-Method-Branching.md) (planned)
- [Falsification Protocol](../research/FALSIFICATION-PROTOCOL.md) (planned)

**Execution produces evidence; independent validation evaluates it; qualification governs its use. Failure remains a source of method intelligence, not a license to trade.**
