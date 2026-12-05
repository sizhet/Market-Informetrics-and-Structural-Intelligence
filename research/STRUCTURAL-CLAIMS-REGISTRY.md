# Structural Claims Registry — MI-SESI

**Market Informetrics — Self-Learning and Evolving Structural Intelligence (MI-SESI)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | December 2026  
**Status:** Proposed research governance baseline; integrated conformance pending  
**License:** Apache-2.0

## 1. Purpose and authority

This registry makes structural commitments individually addressable, reviewable and evolvable. It expands the CE-01–CE-11 anchors in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) without renumbering them. Specifications govern candidate runtime contracts; this registry governs research claims about those contracts. H01–H10 remain open comparative hypotheses, not structural requirements. EV-01–EV-14 retain their original evidence identities. No new empirical evidence is asserted here.

A claim is not a trading method SOS. Claim acceptance, software conformance and method qualification are three separate decisions. A conformance failure shows that an implementation violates a declared contract; it does not by itself disprove the contract's usefulness. A counterexample to a universal logical statement can defeat that statement without a market experiment.

## 2. Identity, scope and status

Use the proposed UTN-style local identifier `MI-SESI:claim:CE-01` and an immutable revision, initially `v0.1.0`. This naming convention is local to this repository and does not claim registration in an external UTN authority. References must pin the revision when used in validation. Scope changes that alter meaning require a new revision or a distinct child identity; editorial corrections preserve the original meaning.

All eleven entries below are proposed design or normative commitments (D/N or N). Their evidence is E0 with scoped E1 illustrations; no E2 integrated conformance, E3 independent domain validation or E4 prospective replication is claimed. A linked fixture is not a complete conformance suite. Dependencies are proposed logical review prerequisites, not runtime calling order or proof of the dependent claim.

## 3. Registry entries

### CE-01 — Native evidence integrity

- **Identity:** `MI-SESI:claim:CE-01@v0.1.0`; class D/N; status `proposed`.
- **Commitment:** Native evidence and as-of availability survive derived representations.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** None.
- **Violation witness:** A derived sentence loses a source revision or uses a value published after its decision cutoff.
- **Required conformance challenge:** Round-trip source references and replay at multiple cutoffs; reject missing or future evidence.
- **Evidence:** EV-01; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H01.
- **Explicit residual:** Optimal segmentation and storage cost remain open.
- **Traceability:** [MI-SESI-002](../papers/MI-SESI-002-Market-Event-Language-and-Representation.md), [SPEC-001](../specs/SPEC-001-Market-Event-and-Event-Sentence.md), [EX-001](../examples/EX-001-From-Price-Series-to-Event-Sentences.md)

### CE-02 — Protected normalization

- **Identity:** `MI-SESI:claim:CE-02@v0.1.0`; class N; status `proposed`.
- **Commitment:** Normalization preserves protected distinctions and records transformation loss.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01.
- **Violation witness:** Two shapes become close only by erasing a protected duration, amplitude or slope distinction.
- **Required conformance challenge:** Perturb X, Y and joint XY; audit action cost, loss and admissibility independently of shape score.
- **Evidence:** EV-02, EV-09; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H02.
- **Explicit residual:** Policy selection, robust regions and transfer require independent tests.
- **Traceability:** [MI-SESI-003](../papers/MI-SESI-003-XY-Normalization-and-Structural-Alignment.md), [SPEC-002](../specs/SPEC-002-Normalization-and-Metric-Perspective.md), [EX-002](../examples/EX-002-XY-Normalization-and-Sensitivity-Lab.md)

### CE-03 — Perspective-scoped organization

- **Identity:** `MI-SESI:claim:CE-03@v0.1.0`; class D/N; status `proposed`.
- **Commitment:** CCC membership is perspective-dependent; pairwise proximity does not imply transitive equivalence.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01, CE-02.
- **Violation witness:** A proximity chain is treated as an equivalence class without a declared closure rule.
- **Required conformance challenge:** Replay nontransitive distances under distinct construction policies; preserve exceptions and scope.
- **Evidence:** EV-03; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H03, H04.
- **Explicit residual:** Choice of closure, granularity and tree organization is open.
- **Traceability:** [MI-SESI-004](../papers/MI-SESI-004-Metric-Distance-and-Structural-Organization.md), [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md), [EX-003](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md)

### CE-04 — Encoding is candidate calling

- **Identity:** `MI-SESI:claim:CE-04@v0.1.0`; class N; status `proposed`.
- **Commitment:** Encoding calls candidates; native verification decides structural acceptance.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01, CE-02, CE-03.
- **Violation witness:** An encoded neighbor is accepted despite native rejection, or an omitted candidate is declared absent without coverage evidence.
- **Required conformance challenge:** Compare top-K against exhaustive native verification; test stale index, unknown coverage and fallback.
- **Evidence:** EV-03, EV-14; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H04.
- **Explicit residual:** Recall-cost frontier and residual-driven index evolution remain open.
- **Traceability:** [MI-SESI-005](../papers/MI-SESI-005-CCC-Encoding-and-Two-Phase-Localization.md), [SPEC-003](../specs/SPEC-003-CCC-Differential-Tree-and-Encoding.md), [EX-003](../examples/EX-003-Pattern-CCC-and-Two-Phase-Search.md)

### CE-05 — Trigger and impact separation

- **Identity:** `MI-SESI:claim:CE-05@v0.1.0`; class D/N; status `proposed`.
- **Commitment:** Triggering pattern, triggering zone and impact channel have distinct contracts.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01, CE-02.
- **Violation witness:** Future impact is used to recognize the trigger, or a pattern match is treated as an executable order.
- **Required conformance challenge:** Replay trigger state transitions, expiry, delayed observations and executable price constraints.
- **Evidence:** EV-04, EV-06; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H01, H03.
- **Explicit residual:** Learnable zone boundaries and impact distributions remain open.
- **Traceability:** [MI-SESI-006](../papers/MI-SESI-006-Triggering-Pattern-Zone-and-Impact.md), [SPEC-004](../specs/SPEC-004-Triggering-Pattern-and-Impact-Contract.md), [EX-004](../examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md)

### CE-06 — Independent opposing evidence

- **Identity:** `MI-SESI:claim:CE-06@v0.1.0`; class N; status `proposed`.
- **Commitment:** Support and opposition remain independently callable; missing evidence is not zero.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01, CE-03, CE-05.
- **Violation witness:** Missing opposition is set to zero or high support hides high opposition.
- **Required conformance challenge:** Replay conflict, ignorance, dependence groups and compositional three-valued evidence.
- **Evidence:** EV-05; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H03.
- **Explicit residual:** Score calibration and coverage thresholds require independent validation.
- **Traceability:** [MI-SESI-007](../papers/MI-SESI-007-Two-Ways-CCC-and-Method-Discovery.md), [SPEC-005](../specs/SPEC-005-Two-Ways-Evidence-and-Confidence.md), [EX-005](../examples/EX-005-Two-Ways-Triggering-Method-Learning.md)

### CE-07 — Source-neutral qualification

- **Identity:** `MI-SESI:claim:CE-07@v0.1.0`; class N; status `proposed`.
- **Commitment:** Method sources may differ; qualification standards remain common.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-05, CE-06.
- **Violation witness:** A human-seeded, native or LLM-proposed method bypasses a gate because of its origin.
- **Required conformance challenge:** Submit identical candidates with different provenance; require identical gate policy and preserve source.
- **Evidence:** EV-04, EV-05; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H05.
- **Explicit residual:** Complementarity and negative transfer remain empirical questions.
- **Traceability:** [MI-SESI-008](../papers/MI-SESI-008-Human-Method-Inheritance-and-Native-Discovery.md), [SPEC-006](../specs/SPEC-006-Trading-Method-SOS-and-Lifecycle.md), [EX-004](../examples/EX-004-Traditional-Pattern-Imitation-and-Falsification.md)

### CE-08 — Independent execution and admission

- **Identity:** `MI-SESI:claim:CE-08@v0.1.0`; class N; status `proposed`.
- **Commitment:** Execution, validation and admission are distinct responsibilities.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01, CE-05, CE-06, CE-07.
- **Violation witness:** A discovery return, impossible fill or failed gate results in active admission.
- **Required conformance challenge:** Audit temporal replay, execution costs, protected partitions and G0–G6 decisions.
- **Evidence:** EV-06, EV-08; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H03, H05, H08.
- **Explicit residual:** Realistic execution and independent market utility are unestablished.
- **Traceability:** [MI-SESI-009](../papers/MI-SESI-009-Execution-Validation-and-Method-Qualification.md), [SPEC-007](../specs/SPEC-007-Execution-and-Independent-Validation.md), [EX-006](../examples/EX-006-Independent-Execution-and-Validation-Lab.md)

### CE-09 — Reversible method evolution

- **Identity:** `MI-SESI:claim:CE-09@v0.1.0`; class N; status `proposed`.
- **Commitment:** CDE preserves parent, delta, lineage, rollback and fresh validation requirements.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-06, CE-08.
- **Violation witness:** A branch overwrites its parent, inherits qualification or reuses a consumed holdout as fresh evidence.
- **Required conformance challenge:** Replay lineage, delta, rollback and separate qualification; stop when fresh evidence is exhausted.
- **Evidence:** EV-07, EV-08, EV-10; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H06, H08.
- **Explicit residual:** Branch search efficiency and adaptation benefit remain open.
- **Traceability:** [MI-SESI-010](../papers/MI-SESI-010-Residual-Driven-Method-Evolution.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md)

### CE-10 — Subject inference boundary

- **Identity:** `MI-SESI:claim:CE-10@v0.1.0`; class N; status `proposed`.
- **Commitment:** Behavior inference does not establish identity, intent or illegality.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01, CE-06, CE-09.
- **Violation witness:** A price anomaly or candidate mechanism is reported as identified actor, intent or illegality without independent evidence.
- **Required conformance challenge:** Test observationally equivalent mechanisms, delayed evidence and explicit candidate sets; audit attribution.
- **Evidence:** EV-07, EV-11, EV-12; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H07, H08.
- **Explicit residual:** Open-world identifiability and competitive causal inference remain unresolved.
- **Traceability:** [MI-SESI-011](../papers/MI-SESI-011-Subject-Intervention-and-Competitive-Intelligence.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-007](../examples/EX-007-Subject-Intervention-and-Method-Branching.md)

### CE-11 — Logical BU separation

- **Identity:** `MI-SESI:claim:CE-11@v0.1.0`; class D/N; status `proposed`.
- **Commitment:** Nine BUs exchange versioned evidence; logical responsibilities need not be separate processes.
- **Scope:** MI-SESI research architecture and applicable candidate contracts; no assertion of empirical superiority.
- **Review dependencies:** CE-01, CE-04, CE-08, CE-09, CE-10.
- **Violation witness:** A proposal service self-authorizes execution, or a BU drops evidence/version references across an interface.
- **Required conformance challenge:** Trace all nine logical responsibilities, envelope validation and independent evaluator permissions.
- **Evidence:** EV-08, EV-13, EV-14; E0/E1 only. See the evidence inventory for fixture limitations.
- **Related open hypotheses:** H09, H10.
- **Explicit residual:** Physical deployment topology and shared-kernel economics remain open.
- **Traceability:** [MI-SESI-012](../papers/MI-SESI-012-Integrated-Architecture-and-Graduation-Project.md), [SPEC-008](../specs/SPEC-008-Residual-Localization-and-BU-Interfaces.md), [EX-008](../examples/EX-008-End-to-End-Growing-Method-Intelligence-Lab.md)

## 4. Dependency and impact governance

The review graph is directed from prerequisite to dependent. A changed claim triggers an impact review of its transitive dependents, not automatic rejection of every dependent. CE-01 is foundational for evidence availability. CE-08 is the admission boundary; CE-09 must not weaken it. CE-10 constrains subject attribution even when a branch appears profitable. CE-11 organizes responsibilities rather than prescribing nine separate services.

A revision of normalization (CE-02) may invalidate prior comparisons, CCC membership, index snapshots and trigger recognition. Recompute only the affected objects where dependency evidence permits; otherwise widen the review. Preserve old evidence and its original perspective. A change in evidence scoring (CE-06) requires review of qualification and branch decisions, not retroactive rewriting of outcomes.

## 5. Claim record contract

The following YAML is an illustrative research envelope, not a deployed schema or an additional normative runtime specification.

```yaml
claim_utn: MI-SESI:claim:CE-06
revision: v0.1.0
class: N
status: proposed
scope_ref: MI-SESI-v0.1.0
statement: Support and opposition remain independently callable; missing evidence is not zero.
dependency_refs:
  - MI-SESI:claim:CE-01@v0.1.0
  - MI-SESI:claim:CE-03@v0.1.0
  - MI-SESI:claim:CE-05@v0.1.0
supporting_evidence_refs: [EV-05]
opposing_evidence_refs: []
evidence_tier: E1
opposition_search_coverage: unknown
conformance_status: not_assessed
empirical_hypothesis_refs: [H03]
residual_refs: []
parent_revision_refs: []
review_decision_refs: []
```

An empty opposition list is not evidence of absence. The evidence tier denotes the strongest linked illustration, not qualification of the full claim. Future records should add immutable evidence revisions, timestamps, availability cutoffs, reviewer identity or role, challenge protocol and residual identifiers. Unknown fields must remain unknown; do not invent provenance to satisfy a schema.

## 6. Lifecycle and independent review

| Claim status | Meaning | Permitted transition |
|---|---|---|
| proposed | Initial scoped commitment | under_review, withdrawn |
| under_review | Evidence and challenges being assessed | retained, contested, revised, withdrawn |
| retained | Accepted as a design commitment within a declared scope | under_review, contested, superseded |
| contested | Material unresolved challenge | under_review, revised, withdrawn |
| revised | Historical revision replaced by a new proposal | superseded |
| superseded | Historical record with successor reference | historical only |
| withdrawn | Claim no longer endorsed in stated scope | historical only; new proposal requires new record |

These states are separate from candidate, under_validation, qualified_active, suspended and retired in SPEC-006. Retained does not mean empirically confirmed. A review must identify the exact claim, challenge, evidence availability, scope, decision and reviewer. Proposal authors may submit evidence but should not be the sole independent adjudicator of empirical qualification. Record conflicts of interest and unresolved disagreement.

## 7. Two-Ways evidence and falsification

Keep supporting and opposing evidence independently retrievable. Classify each challenge as logical counterexample, contract violation, empirical null/negative result, scope mismatch, or insufficient evidence. A fixture designed to violate a contract is useful opposition to an implementation, not necessarily to the requirement. An empirical negative result must not be hidden by successful software tests. A failed hypothesis may leave its associated structural contract useful for auditability, but its claimed comparative advantage must be revised or withdrawn.

For example, EV-03 demonstrates that pairwise proximity need not be transitive and that top-K calling can omit native-accepted candidates. It supports the need for explicit closure and coverage policies in CE-03/04. It does not establish H04. If a future benchmark shows that exhaustive native search is cheaper at equal recall, retain that result and reassess the encoding policy rather than redefine efficiency after evaluation.

## 8. CDE claim evolution and rollback

1. Freeze the challenged revision and evidence references.
2. Localize the failing statement, scope, dependency or implementation.
3. Propose a minimal delta with an explicit rationale and affected dependents.
4. Preserve the parent and competing alternatives; distinguish correction, scope restriction and genuinely new claim.
5. Register fresh challenges and independent review requirements before evaluating the delta.
6. Retain, revise, contest or withdraw; archive negative outcomes and unresolved residuals.
7. Reassess affected specifications and methods separately. Never inherit active trading permission from a claim revision.

Rollback restores a prior design revision for review; it does not restore stale evidence, consumed validation partitions or suspended execution authorization. A child claim may coexist with its parent in a distinct scope. Record lineage rather than silently replacing history.

## 9. Bottom-up governance fixture

Consider CE-04 and a candidate index that calls two of three native-accepted objects. The called objects pass native verification. The third was never called. This is a coverage residual, not a native rejection. A report claiming exhaustive acceptance violates CE-04. A corrected report can state two verified acceptances and incomplete coverage; an index modification remains a candidate until independently evaluated. The example is constructed, not a new measured experiment.

The following reference check tests the dependency graph and identifier inventory only. It does not test the runtime or the truth of any research claim.

```python

deps = {'CE-01': [], 'CE-02': ['CE-01'], 'CE-03': ['CE-01', 'CE-02'], 'CE-04': ['CE-01', 'CE-02', 'CE-03'], 'CE-05': ['CE-01', 'CE-02'], 'CE-06': ['CE-01', 'CE-03', 'CE-05'], 'CE-07': ['CE-05', 'CE-06'], 'CE-08': ['CE-01', 'CE-05', 'CE-06', 'CE-07'], 'CE-09': ['CE-06', 'CE-08'], 'CE-10': ['CE-01', 'CE-06', 'CE-09'], 'CE-11': ['CE-01', 'CE-04', 'CE-08', 'CE-09', 'CE-10']}
assert set(deps) == {f"CE-{i:02d}" for i in range(1, 12)}
assert all(p in deps for parents in deps.values() for p in parents)
def visit(node, path):
    assert node not in path, "dependency cycle"
    for parent in deps[node]:
        visit(parent, path | {node})
for node in deps:
    visit(node, set())
assert "CE-08" in deps["CE-09"]
assert "CE-09" in deps["CE-10"]
print("Registry dependency checks passed")
```

## 10. Release review checklist

Before release, verify unique claim IDs, revision pinning, dependency consistency, evidence scope, explicit opposition coverage, traceability and residual preservation. Before an E2 assertion, require integrated conformance evidence. Before an E3/E4 assertion, require independent domain validation and replication as applicable. Before any active method admission, apply SPEC-007 G0–G6 independently. No registry status bypasses those gates.

## 11. Related research governance and Relay

- [Claims and Evidence](CLAIMS-AND-EVIDENCE.md): canonical CE/H/EV inventory and evidence maturity.
- [Testable Hypotheses](TESTABLE-HYPOTHESES.md): planned detailed empirical protocols.
- [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md): planned comparison landscape.
- [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md): planned residual inventory.
- [MVP Validation Roadmap](MVP-VALIDATION-ROADMAP.md): planned staged conformance and domain evaluation.
- [Falsification Protocol](FALSIFICATION-PROTOCOL.md): planned challenge and independent review procedure.

The five companion governance documents above are planned at the time of drafting. Future revisions should connect their stable identifiers without changing the meaning of existing CE/H/EV records. NISSA and ACMI may adopt compatible registries with separate namespaces and target-specific evidence. Cross-domain reuse of a claim contract is not transfer of its empirical validity.

**A structural claim should be as addressable, challengeable and evolvable as the intelligence structure it describes.**
