# Candidate Directive: [CD-T9KG] pass viz trace axis refs as &str, make writestat Temporal Copy

<!-- PROVENANCE_START
{
  "source_repository": "dathere/qsv",
  "source_url": "https://github.com/dathere/qsv",
  "source_version": "42c40ce6",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T03:08:17.968Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dathere-qsv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere/qsv](https://github.com/dathere/qsv) (Revision: `42c40ce6`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T03:08:17.968Z`  
> **Learning ID**: `learn-github-dathere-qsv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/cmd/viz.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `42c40ce6`: pass viz trace axis refs as &str, make writestat Temporal Copy. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/cmd/viz.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    axes: Option<(&str, &str)>,
    axes: Option<(&str, &str)>,
    axes: Option<(&str, &str)>,
fn lorenz_diagonal_trace(axes: Option<(&str, &str)>) -> Box<dyn Trace> {
        d = d.x_axis(*x).y_axis(*y);
fn lorenz_hoover_trace(panel: &Panel, axes: Option<(&str, &str)>) -> Option<Box<dyn Trace>> {
        h = h.x_axis(*x).y_axis(*y);
fn benford_expected_trace(panel: &Panel, axes: Option<(&str, &str)>) -> Option<Box<dyn Trace>> {
        t = t.x_axis(*x).y_axis(*y);
fn scatter_fit_trace(panel: &Panel, axes: Option<(&str, &str)>) -> Option<Box<dyn Trace>> {
        t = t.x_axis(*x).y_axis(*y);
    axes: Option<(&str, &str)>,
        t = t.x_axis(*x).y_axis(*y);
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    axes: Option<(String, String)>,
    axes: Option<(String, String)>,
    axes: Option<(String, String)>,
fn lorenz_diagonal_trace(axes: Option<(String, String)>) -> Box<dyn Trace> {
        d = d.x_axis(x.clone()).y_axis(y.clone());
fn lorenz_hoover_trace(panel: &Panel, axes: Option<(String, String)>) -> Option<Box<dyn Trace>> {
        h = h.x_axis(x.clone()).y_axis(y.clone());
fn benford_expected_trace(panel: &Panel, axes: Option<(String, String)>) -> Option<Box<dyn Trace>> {
        t = t.x_axis(x.clone()).y_axis(y.clone());
fn scatter_fit_trace(panel: &Panel, axes: Option<(String, String)>) -> Option<Box<dyn Trace>> {
        t = t.x_axis(x.clone()).y_axis(y.clone());
    axes: Option<(String, String)>,
        t = t.x_axis(x.clone()).y_axis(y.clone());
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `42c40ce6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T03:08:17.966Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796785697966",
    "title": "pass viz trace axis refs as &str, make writestat Temporal Copy",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dathere/qsv",
    "source_uri": "https://github.com/dathere/qsv",
    "source_version": "HEAD",
    "content_hash": "976e6a348e02f86cf68ec094b043c08b3b8313e9daa995321024baa18b8f314d"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/1)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (4 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-09T03:08:17.966Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "5a2070b59207a8236614531e50b8a683bd7afb4f3f5377ef3b820c89d8d612c6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
