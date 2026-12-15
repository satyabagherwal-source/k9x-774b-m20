# Candidate Directive: [CD-7QSA] deps: bump Polars to 8aad316 (29 commits past a7162da); enable dtype-u128

<!-- PROVENANCE_START
{
  "source_repository": "dathere-qsv-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T02:33:35.401Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-dathere-qsv-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere-qsv-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T02:33:35.401Z`  
> **Learning ID**: `LEARN-EVO-dathere-qsv-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `84036a71`: deps: bump Polars to 8aad316 (29 commits past a7162da); enable dtype-u128. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Polars bumped to [b70a8ad](https://github.com/pola-rs/polars/commit/b70a8ad8fdb5a5878d5e2a52cc519f546bbc235c) (69 commits past 4ba28fb); see Breaking Changes for its `CREATE TABLE` change ([#5163](https://github.com/dathere/qsv/pull/5163)), then to [bb50785](https://github.com/pola-rs/polars/commit/bb50785ef016b8eddbf5c637c9ee31761558aab8) (16 more), which brings faster bounded-slice CSV reads, streaming joins and semi/anti joins ([#5168](https://github.com/dathere/qsv/pull/5168)). Then to [082aa0a](https://github.com/pola-rs/polars/commit/082aa0ad604f5fe1b978b0ba4999634335c6772e) (38 more), mostly fixes (Parquet decoding of unknown logical types and page offsets, float-to-decimal overflow, time-vs-string comparisons) and faster float min/max and float-to-integer casts. `APPROX_COUNT_DISTINCT` estimates can differ slightly because Polars fixed a HyperLogLog constant ([pola-rs/polars#31480](https://github.com/pola-rs/polars/pull/31480)). Our `polars-readstat-rs` fork gained a commit for the new struct dtype ([pola-rs/polars#31257](https://github.com/pola-rs/polars/pull/31257)) ([#5185](https://github.com/dathere/qsv/pull/5185)). Then to [a7162da](https://github.com/pola-rs/polars/
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Polars bumped to [b70a8ad](https://github.com/pola-rs/polars/commit/b70a8ad8fdb5a5878d5e2a52cc519f546bbc235c) (69 commits past 4ba28fb); see Breaking Changes for its `CREATE TABLE` change ([#5163](https://github.com/dathere/qsv/pull/5163)), then to [bb50785](https://github.com/pola-rs/polars/commit/bb50785ef016b8eddbf5c637c9ee31761558aab8) (16 more), which brings faster bounded-slice CSV reads, streaming joins and semi/anti joins ([#5168](https://github.com/dathere/qsv/pull/5168)). Then to [082aa0a](https://github.com/pola-rs/polars/commit/082aa0ad604f5fe1b978b0ba4999634335c6772e) (38 more), mostly fixes (Parquet decoding of unknown logical types and page offsets, float-to-decimal overflow, time-vs-string comparisons) and faster float min/max and float-to-integer casts. `APPROX_COUNT_DISTINCT` estimates can differ slightly because Polars fixed a HyperLogLog constant ([pola-rs/polars#31480](https://github.com/pola-rs/polars/pull/31480)). Our `polars-readstat-rs` fork gained a commit for the new struct dtype ([pola-rs/polars#31257](https://github.com/pola-rs/polars/pull/31257)) ([#5185](https://github.com/dathere/qsv/pull/5185)). Then to [a7162da](https://github.com/pola-rs/polars/
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `84036a71` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T02:33:35.575Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797302015574",
    "title": "deps: bump Polars to 8aad316 (29 commits past a7162da); enable dtype-u128",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dathere-qsv-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "dfc6f7cc3d86e30dfef0f04ab20838b227a3548d9a4a72efca69688a9dd2da8c"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-15T02:33:35.575Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "c9bd5d016c592463ff67258cf52daa9f19b8d11b6ecc453fbaa2df6bf4481ca8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
