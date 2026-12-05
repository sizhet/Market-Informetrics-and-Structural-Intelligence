# EX-002 — XY Normalization and Sensitivity Lab

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Synthetic laboratory example; core reference assertions executed; empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and research question

This example operationalizes [MI-SESI-003](../papers/MI-SESI-003-XY-Normalization-and-Structural-Alignment.md) and [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md). It follows [EX-001](EX-001-From-Price-Series-to-Event-Sentences.md), moving from native Event Sentences to controlled comparison experiments in BU-03.

The research question is whether a substantial part of structural recognition intelligence can be moved upstream into the choice, composition and qualification of normalization actions. A good action removes irrelevant variation without destroying distinctions needed for subsequent calling, triggering, execution or method transfer. A poor action either creates redundant structures or folds distinct structures into the same representation.

This laboratory does not estimate the percentage of intelligence attributable to normalization. It establishes an experimental interface for measuring that contribution. It does not discover a profitable trading strategy. All trajectories, labels and thresholds below are synthetic and deliberately inspectable.

## 2. Laboratory architecture and responsibilities

```text
Native Event Sentences (BU-01/02)
  -> Controlled perturbation generator
  -> Versioned normalization action paths (BU-03)
  -> Native correspondence and protected-feature checks
  -> Shape distance + transformation cost + loss penalty
  -> Positive / opposing evidence and sensitivity maps (BU-06)
  -> Independent frozen-policy validation (BU-07)
  -> Policy registry (BU-08) and candidate CDE proposals (BU-09)
```

BU-04 consumes eligible comparison records for CCC organization and encoding-assisted calling. BU-05 may propose method-specific perspectives. Neither a good shape match nor a synthetic laboratory pass confers trading qualification. The laboratory is a market-specific seed for the proposed independent Normalization Intelligence and Structural Sensitivity Analysis (NISSA) research program.

## 3. Native fixture A: same shape, different dynamics

Use the four landmarks in SPEC-002 Fixture A. Times are elapsed physical minutes and prices are synthetic positive currency-unit values. Landmark identities are supplied by the generator, not inferred by the algorithm.

| Landmark | A time | A price | B time | B price |
|---|---:|---:|---:|---:|
| Start | 0 | 100 | 0 | 200 |
| Rise | 5 | 102 | 10 | 204 |
| Pullback | 10 | 101 | 20 | 202 |
| Breakout | 15 | 104 | 30 | 208 |

For a completed sentence, let T be elapsed duration, p0 the first price, u=(t-t0)/T and r=(p-p0)/p0. Both sentences yield u=[0,1/3,2/3,1] and r=[0,.02,.01,.04]. The shape mismatch is zero within numerical tolerance.

| Native feature | A | B |
|---|---:|---:|
| Duration (min) | 15 | 30 |
| Net relative return (%) | 4 | 4 |
| Average relative rate (percentage points/min) | .266667 | .133333 |
| First-leg relative rate (percentage points/min) | .4 | .2 |
| Maximum duration 20 min | pass | fail |

A shape-retrieval perspective may accept both. A functional perspective with a hard 20-minute duration bound rejects B. The normalized view must preserve the native duration, amplitude, rate and source references. This is a concrete demonstration of structural similarity not implying functional similarity.

## 4. X, Y and XY action paths

The following subset of SPEC-002 is used in the core laboratory. The identifiers denote action families; no family is claimed to be qualified.

| Action | Laboratory operation | Retained distinction |
|---|---|---|
| NA-001 | Align origins | Native time and price origins |
| NA-002 | Divide elapsed time by completed duration | Duration and clock |
| NA-003 | Match supplied ordered landmarks | Correspondence and unmatched landmarks |
| NA-005 | Divide price change by first price | Baseline, native return and amplitude |
| NA-007 | Check native rate and duration | Hard or soft constraint results |
| NA-009 | Retain transformation and residual record | Native evidence and loss components |
| NA-010 | Joint X/Y constraints | Coupled dynamics |

NA-004 bounded local warping, NA-006 volatility scaling and NA-008 multiple views are extension experiments, not implemented capabilities of the core reference script.

For x'=ax(x-x0), y'=ay(y-y0), transformed slope is ay/ax times native slope. An action that changes the X scale independently of Y can therefore change apparent speed. For non-affine warping, local rates must be checked against actual correspondence; a global scale cannot certify every segment.

Compare four diagnostic views: native coordinates, X-only, Y-only, and joint XY. Distances in these views have different units and cannot be pooled without a declared scale. The core shape score below uses dimensionless relative returns and normalized time. A later functional perspective may add native rate and duration components rather than silently renormalizing them away.

## 5. Controlled perturbation generator

Let reference times be (0,5,10,15), reference returns (0,.02,.01,.04), and reference baseline 100. Generate a query by

```text
t_i = offset + a * t_ref_i + warp * I(i == 1)
p_i = baseline * (1 + b * r_ref_i + mutation * I(i == 2))
```

Here a is a positive time-scale factor, b is a positive return-amplitude factor, warp is a local timing displacement in minutes, and mutation is a signed change in the pullback return. Reject nonmonotone timestamps or nonpositive prices. Do not sort invalid landmarks to make them appear valid.

| Factor | Core sweep | Interpretation |
|---|---|---|
| a | .5, .75, 1, 1.25, 1.5, 2 | Global X scaling |
| b | .5, .75, 1, 1.25, 1.5, 2 | Y return amplitude |
| offset | 0, 60 | X origin |
| baseline | 100, 200 | Y origin/level |
| warp | -2, 0, 2 | Local landmark displacement |
| mutation | -.03, 0, .03 | Structural pullback mutation |

The full factorial core grid has 1,296 cases. Its purpose is deterministic sensitivity inspection, not estimation of the frequency of market patterns. For example, a mutation of +.03 eliminates the original pullback (the third landmark becomes higher than the second for the declared b grid except where it becomes equal); a mutation of -.03 deepens it. A change can be structurally significant without changing the sign sequence. Retain these distinctions as separate labels and residuals.

## 6. Positive and opposing evidence design

Define two experimental label systems before evaluating the algorithms.

**Shape label:** the generator regards unmutated positive affine time/return scaling and baseline changes as shape-preserving, provided landmark order survives. Local warp is treated as a separate tolerance challenge. Mutated pullbacks are opposing examples for the strict generator-defined template. This is a deliberately narrow experimental definition, not an assertion about real market equivalence.

**Functional label:** for the core controlled task, require no mutation, duration between 10 and 20 minutes inclusive, net return between 3% and 5% inclusive, and local warp magnitude no greater than 2 minutes. This is an externally declared synthetic target. It is not derived from the comparison score and is not a trading rule.

Retain four evidence populations: accepted positive, rejected positive, accepted opposing and rejected opposing. The second and third populations are especially useful for residual localization. Unknown or unavailable data is a separate population, not automatically negative evidence. Repeated transformations of one reference are dependent observations; they must not be counted as independent market occurrences.

## 7. Comparison policies and sensitivity surfaces

Use ordered landmark correspondence. Let q and A denote the query and reference. For policy P0, use native elapsed times divided by the fixed reference duration 15 and price changes divided by the fixed reference baseline 100. P1 uses each sentence's own duration and baseline. P2 additionally divides relative returns by their positive maximum absolute value. P3 uses P2 shape comparison with explicit native functional constraints.

For each policy compute d_x and d_y as the mean absolute differences of corresponding transformed time and return coordinates. Define D = .5*d_x + .5*d_y. P0 and P1 retain relative return units; P2 and P3 use amplitude-normalized units. A common threshold .025 is used solely for this diagnostic exercise; the score distributions are not calibrated to equal false-positive rates. A fair later comparison must calibrate each policy on a separate development set and freeze it before evaluation.

P3 hard constraints are duration [10,20], net return [.03,.05], and preservation of the rise–fall–rise sign sequence. These are candidate protected features, not the full generator label: mutation and local distortion can still escape detection. A hard failure overrides any scalar score. For the core script lambda and gamma are zero; transformation cost and loss remain separately recorded. Fixture C below exercises nonzero weights.

For a one-factor sweep with b=1, warp=0, mutation=0, baseline=100 and offset=0, P2 has zero mismatch for every a. P3 accepts only a=.75,1,1.25. With a=1 and varying b, P3 accepts b=.75,1,1.25. At zero warp and mutation, the 6-by-6 joint grid has 9 accepted P3 cells, all of which satisfy the synthetic functional label. This is a finite grid result, not a proof of continuous robustness or predictive value.

## 8. Fixture B: normalization and nontransitive CCC calling

Reproduce SPEC-002 Fixture B independently of the policy sweep. Range-normalize the values and use native duration difference scaled by 10 and capped at 1. Set D=.8*d_y+.2*d_x.

| Sentence | Native values | Duration | Normalized values |
|---|---|---:|---|
| A | 100,110,105 | 10 | 0,1,.5 |
| B | 200,220,210 | 12 | 0,1,.5 |
| C | 100,110,102 | 10 | 0,1,.2 |
| D | 100,105,110 | 10 | 0,.5,1 |

Expected distances: AB=.04, AC=.08, AD=.266667, BC=.12, BD=.306667, CD=.346667. At threshold .10, AB and AC are neighbors but BC is not. A connected component cannot be treated as a diameter-bounded CCC without further checks. This fixture is the handoff to [EX-003](EX-003-Pattern-CCC-and-Two-Phase-Search.md).

## 9. Fixture C: cost, residual and admissibility

For candidate paths with (D,C,R) equal to (.02,.30,.10) and (.08,.05,.02), choose lambda=.4 and gamma=.5. The objectives are .19 and .11. The second candidate wins unless a protected feature fails. In that case the first is the only admissible path. A small score cannot compensate for an inadmissible transformation.

A production action record must retain native references, actual action parameters, correspondence, policy version, cutoff, cost components, loss components and protected-feature results. For this laboratory, log-scale departure from reference duration and return amplitude is an illustrative nonnegative transformation magnitude; it is not computational runtime or an empirically calibrated cost. Loss of native duration and return distinctions in the view is recorded even when native evidence remains accessible. Unknown mechanism differences remain explicit residuals rather than zero loss.

## 10. Temporal replay and failure handling

Fixture A is completed only when its final landmark and required confirmation are available. At cutoff minute 10, neither A nor B has completed. Using the eventual duration to normalize a prefix would leak future information. A prefix policy may use a fixed reference horizon, but it must have a distinct version and must not be compared silently with completed-sentence views.

Test delayed confirmation separately from event time: if the final A landmark occurs at minute 15 but arrives at minute 17, the completed view is unavailable at minute 16. Missing landmarks defer or reject the declared comparison; they are not zeros. Constant-price series cannot undergo amplitude division with a zero denominator. Nonmonotone time, invalid price, or unmatched required landmarks must return explicit failure. No arbitrary epsilon substitution is permitted.

## 11. Executable Python reference algorithm

The following standard-library script is intentionally limited to synthetic, completed, four-landmark sentences. It demonstrates numeric comparison, protected features, finite sensitivity enumeration and selected temporal guards. It is not a complete SPEC-002 implementation. Save the code as `ex002.py` and run `python3 ex002.py`.

```python
from itertools import product, combinations
from math import isclose, log

T = (0, 5, 10, 15)
R = (0, .02, .01, .04)
GRID = (.5, .75, 1, 1.25, 1.5, 2)
EPS = 1e-10


def make(a=1, b=1, offset=0, baseline=100, warp=0, mutation=0):
    t = tuple(offset + a*x + (warp if i == 1 else 0)
              for i, x in enumerate(T))
    p = tuple(baseline*(1+b*r+(mutation if i == 2 else 0))
              for i, r in enumerate(R))
    return t, p


def features(s):
    t, p = s
    if len(t) != 4 or len(p) != 4 or any(v <= 0 for v in p):
        raise ValueError('invalid fixture')
    if any(y <= x for x, y in zip(t, t[1:])):
        raise ValueError('nonmonotone time')
    duration = t[-1]-t[0]
    r = tuple((v-p[0])/p[0] for v in p)
    signs = tuple(1 if y-x > EPS else -1 if x-y > EPS else 0
                  for x, y in zip(r, r[1:]))
    return duration, r, signs


def view(s, policy):
    t, p = s
    duration, r, _ = features(s)
    if policy == 'P0':
        return tuple((x-t[0])/15 for x in t), tuple((v-p[0])/100 for v in p)
    u = tuple((x-t[0])/duration for x in t)
    if policy == 'P1':
        return u, r
    if policy not in ('P2', 'P3'):
        raise ValueError('unknown policy')
    amplitude = max(map(abs, r))
    if amplitude == 0:
        raise ValueError('zero amplitude')
    return u, tuple(v/amplitude for v in r)


def mae(a, b):
    if len(a) != len(b) or not a:
        raise ValueError('unmatched coordinates')
    return sum(abs(x-y) for x, y in zip(a, b))/len(a)


def compare(s, policy):
    duration, r, signs = features(s)
    u, v = view(s, policy)
    ur, vr = view(make(), policy)
    dx, dy = mae(u, ur), mae(v, vr)
    d = .5*(dx+dy)
    failures = []
    if policy == 'P3':
        if not 10-EPS <= duration <= 20+EPS:
            failures.append('DURATION')
        if not .03-EPS <= r[-1] <= .05+EPS:
            failures.append('RETURN')
        if signs != (1, -1, 1):
            failures.append('EVENT_ORDER')
    amplitude = max(map(abs, r))
    cost = abs(log(duration/15)) + abs(log(amplitude/.04)) if amplitude else None
    return dict(distance=d, dx=dx, dy=dy, failures=failures,
                accepted=not failures and d <= .025+EPS,
                native_duration=duration, native_return=r[-1],
                native_rate=r[-1]/duration, transform_magnitude=cost)


def eligible(s, cutoff, confirmation_available):
    return max(s[0][-1], confirmation_available) <= cutoff


def target(a, b, warp, mutation):
    return mutation == 0 and 10 <= 15*a <= 20 and .03-EPS <= .04*b <= .05+EPS and abs(warp) <= 2


def range_view(p):
    span = max(p)-min(p)
    if span == 0:
        raise ValueError('zero range')
    return tuple((x-min(p))/span for x in p)


def native_distance(a, b):
    return .8*mae(range_view(a[0]), range_view(b[0])) + .2*min(1, abs(a[1]-b[1])/10)


def run():
    a, b = make(), make(a=2, baseline=200)
    assert isclose(compare(b, 'P1')['distance'], 0, abs_tol=EPS)
    assert isclose(compare(a, 'P3')['native_rate'], .04/15)
    assert isclose(compare(b, 'P3')['native_rate'], .04/30)
    assert compare(a, 'P3')['accepted']
    assert compare(b, 'P3')['failures'] == ['DURATION']
    assert not eligible(a, 10, 15) and not eligible(b, 10, 30)
    assert not eligible(a, 16, 17) and eligible(a, 17, 17)
    assert all(compare(make(a=x), 'P2')['accepted'] for x in GRID)
    accepted = [(x,y) for x,y in product(GRID, repeat=2)
                if compare(make(a=x,b=y), 'P3')['accepted']]
    assert len(accepted) == 9
    assert all(target(x,y,0,0) for x,y in accepted)
    assert not compare(make(mutation=.03), 'P3')['accepted']
    assert isclose(compare(make(offset=60,baseline=200), 'P2')['distance'], 0, abs_tol=EPS)
    for invalid in [((0,5,5,15),(100,102,101,104)), (T,(100,100,100,100))]:
        try:
            view(invalid, 'P2')
        except ValueError:
            pass
        else:
            raise AssertionError('invalid input accepted')
    items = [((100,110,105),10), ((200,220,210),12),
             ((100,110,102),10), ((100,105,110),10)]
    expected = (.04,.08,.2666666667,.12,.3066666667,.3466666667)
    for (x,y), e in zip(combinations(items,2),expected):
        assert isclose(native_distance(x,y),e,abs_tol=1e-6)
    j1 = .02+.4*.30+.5*.10
    j2 = .08+.4*.05+.5*.02
    assert isclose(j1,.19) and isclose(j2,.11) and j2 < j1
    scores = {p: dict(TP=0,FP=0,TN=0,FN=0) for p in ('P0','P1','P2','P3')}
    count = 0
    for x,y,o,l,w,m in product(GRID,GRID,(0,60),(100,200),(-2,0,2),(-.03,0,.03)):
        s = make(x,y,o,l,w,m)
        truth = target(x,y,w,m)
        for p, table in scores.items():
            pred = compare(s,p)['accepted']
            table[('T' if pred == truth else 'F')+('P' if pred else 'N')] += 1
        count += 1
    assert count == 1296
    assert all(sum(table.values()) == count for table in scores.values())
    print('Core assertions PASS; grid cases:', count)
    print('P3 zero-warp accepted cells:', accepted)
    for p, table in scores.items():
        print(p, table)


if __name__ == '__main__':
    run()
```

### Recorded reference execution

The embedded script was executed with Python 3 during document generation. Its output was:

```text
Core assertions PASS; grid cases: 1296
P3 zero-warp accepted cells: [(0.75, 0.75), (0.75, 1), (0.75, 1.25), (1, 0.75), (1, 1), (1, 1.25), (1.25, 0.75), (1.25, 1), (1.25, 1.25)]
P0 {'TP': 28, 'FP': 114, 'TN': 1074, 'FN': 80}
P1 {'TP': 108, 'FP': 892, 'TN': 296, 'FN': 0}
P2 {'TP': 108, 'FP': 276, 'TN': 912, 'FN': 0}
P3 {'TP': 108, 'FP': 0, 'TN': 1188, 'FN': 0}
```

These counts use the synthetic functional label for every policy, including shape-only policies. They are diagnostic, not a fair calibrated ranking or market performance evidence.

## 12. Sensitivity analysis beyond the core fixture

Start with one-factor sweeps to localize action-specific failure, then use factorial designs to measure interactions. For local warping, enumerate a finite set of monotone correspondences with explicit maximum displacement, local slope bounds and unmatched coverage. Compare no warping against bounded warping; unrestricted warping is a diagnostic negative control, not a default policy. Include event insertion, deletion and reorder tests. Preserve unmatched landmarks as residuals.

For stochastic extension, use a declared seed (candidate: 20261205), perturb relative returns with independent zero-mean noise at scales 0, .001, .003, .005 and .01, and vary sampling frequency and missingness. Add correlated noise and heteroskedastic regimes separately. Generate multiple independent base trajectories (trend, reversal, oscillation, shock-recovery, double-bottom) before splitting by base trajectory identity. Do not split transformed copies of the same base between development and validation. Freeze thresholds, weights and search budgets before the validation run. Report uncertainty by base-trajectory resampling, not by treating every transformed copy as independent.

A robust action region is a set of parameters satisfying predeclared limits on false acceptance, false rejection, coverage, protected-feature failures, transformation cost and runtime across a declared perturbation population. For example, a future experiment may require both error rates below 5%, coverage above 95%, and zero hard-constraint bypasses. These are proposed research thresholds, not observed results. Report disconnected regions and boundary uncertainty rather than forcing a single optimum. Evaluate neighboring parameter points and repeat with fresh trajectories.

## 13. Measuring the intelligence contribution of normalization

Use a factorial ablation with fixed data, comparable budgets and frozen qualification rules.

| Arm | Normalization | Comparison |
|---|---|---|
| A | Minimal | Simple aligned distance |
| B | Fixed | Simple aligned distance |
| C | Learned, constrained | Simple aligned distance |
| D | Fixed | Stronger structural comparison |
| E | Learned, constrained | Stronger structural comparison |

Compare C with B to isolate the incremental effect under simple comparison; E with D for stronger comparison; D with B for comparison complexity; and the difference of those improvements for interaction. C versus D tests the front-loaded intelligence hypothesis. A versus B measures the fixed-action contribution. Use identical source partitions and report compute spent fitting policies as well as runtime. If the stronger comparator has different expressiveness, document the difference rather than claiming a pure computational comparison.

Measure false calling, missed calling, native verification recall, redundant CCC count at a fixed error target, branch count, residual localization accuracy on synthetic ground truth, search cost and transfer to fresh trajectory families. Count neither a smaller CCC library nor a larger one as inherently better. Downstream method learning and execution require independent evaluation under SPEC-007. No fixed fraction of intelligence can be inferred from these synthetic experiments.

## 14. Conformance and falsification matrix

| Test | Expected behavior | SPEC-002 mapping | Coverage |
|---|---|---|---|
| T01 | Same shape A/B, different native rate | C007 | core executed |
| T02 | Hard duration overrides zero shape distance | C008 | core executed |
| T03 | Future duration and delayed confirmation unavailable | C004 | core guard executed |
| T04 | Nonmonotone time rejected | C005 | core executed |
| T05 | Zero amplitude rejected | C006 | core executed |
| T06 | Origin and baseline variation under P2 | C012 | core executed |
| T07 | Nine admissible joint grid cells | C015 | core executed |
| T08 | Pullback mutation rejected in designated case | C008 | core executed |
| T09 | Nontransitive neighborhood fixture | C012 | core executed |
| T10 | Cost-aware ranking | C013 | numeric assertion executed |
| T11 | Hard failure excludes lower objective candidate | C013 | manual oracle; pending automated integration |
| T12 | Missing and unmatched landmarks retain residuals | C009 | planned full contract test |
| T13 | Finite action budget and deterministic ties | C014 | planned |
| T14 | Parent policy immutable; child candidate only | C016 | planned |
| T15 | Dependent CCC/index/method invalidation | C017 | planned |
| T16 | No trading qualification from comparison | C018 | architectural rule; integration pending |

Passing the core assertions verifies the specified arithmetic and limited guards, not full normative conformance. The reference implementation does not provide immutable UTN storage, full action execution records, real-time replay, calibrated confidence or production dependency invalidation.

## 15. Residual-driven action learning and BU handoff

Suppose a fixed policy admits a shape match but fails functional duration. Preserve the original comparison and create a residual with native duration, normalized duration, affected landmarks, policy reference and competing explanations. A candidate CDE delta may add a duration constraint to a functional perspective while leaving shape retrieval unchanged. Do not modify all CCCs globally to solve a local failure.

```yaml
candidate_policy_delta:
  parent_ref: lab/P2@0.1.0
  candidate_ref: lab/P3@0.1.0
  scope: synthetic-functional-comparison
  changed_fields: [protected_duration, protected_return, event_sign_sequence]
  reason: native-dynamics-folding
  evidence_refs: [fixture-A, joint-grid]
  affected_dependencies: [comparison-results, CCC-membership, encoding-indexes, method-candidates]
  lifecycle_state: candidate
  validation_status: pending-independent-validation
```

This illustrative record is not a complete production schema. BU-09 proposes the change, BU-03 implements a versioned candidate, BU-07 evaluates frozen policy on fresh evidence, and BU-08 retains both versions and their lineage. A rejected candidate remains useful opposing evidence. The same mechanism can learn action composition, local warping tolerance, per-CCC normalization and protected-feature selection. Bound the number of candidate paths and iterations; preserve unresolved residuals when the budget expires.

## 16. Explicit residuals and relay opportunities

The core fixture assumes known landmark correspondence and positive prices. Real event segmentation, trading-session gaps, irregular sampling, changing volatility, corporate actions, missing data, and subject-driven changes are not solved here. Normalization may hide differences in generative mechanism even when native rates match. Subject-aware protection is a future research interface, not a claim of causal identification.

Transfer experiments may use weather trajectories, robot motion and geological spatial sections. Each domain must redefine protected dynamics and clocks: a robot's geometric path can be identical at different speeds while violating actuator limits; a geological section can align geometrically while concealing different strata thicknesses or formation processes. Transfer the action contract and experimental methodology, not unvalidated market thresholds.

Related assets:

- [SPEC-001](../specs/SPEC-001-Market-Event-and-Event-Sentence.md), [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md), [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md)
- [SPEC-007](../specs/SPEC-007-Execution-and-Independent-Validation.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md)
- [EXT-001 — Normalization Intelligence and Sensitivity Research](../extensions/EXT-001-Normalization-Intelligence-and-Sensitivity-Research.md)
- [Fig-003 — XY Normalization and Sensitivity Intelligence](../figures/Fig-003-XY-Normalization-and-Sensitivity-Intelligence.png)

Some linked assets are planned. The NISSA relay should expand the sensitivity laboratory without making MI-SESI dependent on a complete general-purpose normalization research program.

**Normalization intelligence is the ability to learn which differences may be removed, which distinctions must survive, and under what evidence-bound conditions those decisions remain valid.**
