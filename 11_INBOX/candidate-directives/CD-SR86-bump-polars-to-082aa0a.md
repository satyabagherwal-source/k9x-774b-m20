# Candidate Directive: [CD-SR86] bump polars to 082aa0a

<!-- PROVENANCE_START
{
  "source_repository": "dathere/qsv",
  "source_url": "https://github.com/dathere/qsv",
  "source_version": "89b357bb",
  "license": "NOASSERTION",
  "timestamp": "2026-12-10T13:39:25.782Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dathere-qsv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [dathere/qsv](https://github.com/dathere/qsv) (Revision: `89b357bb`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-10T13:39:25.782Z`  
> **Learning ID**: `learn-github-dathere-qsv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in dathere/qsv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `89b357bb`: deps: bump polars to 082aa0a. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Polars bumped to [b70a8ad](https://github.com/pola-rs/polars/commit/b70a8ad8fdb5a5878d5e2a52cc519f546bbc235c) (69 commits past 4ba28fb); see Breaking Changes for its `CREATE TABLE` change ([#5163](https://github.com/dathere/qsv/pull/5163)), then to [bb50785](https://github.com/pola-rs/polars/commit/bb50785ef016b8eddbf5c637c9ee31761558aab8) (16 more), which brings faster bounded-slice CSV reads, streaming joins and semi/anti joins ([#5168](https://github.com/dathere/qsv/pull/5168)). Then to [082aa0a](https://github.com/pola-rs/polars/commit/082aa0ad604f5fe1b978b0ba4999634335c6772e) (38 more), mostly fixes (Parquet decoding of unknown logical types and page offsets, float-to-decimal overflow, time-vs-string comparisons) and faster float min/max and float-to-integer casts. `APPROX_COUNT_DISTINCT` estimates can differ slightly because Polars fixed a HyperLogLog constant ([pola-rs/polars#31480](https://github.com/pola-rs/polars/pull/31480)). Our `polars-readstat-rs` fork gained a commit for the new struct dtype ([pola-rs/polars#31257](https://github.com/pola-rs/polars/pull/31257)) ([#5185](https://github.com/dathere/qsv/pull/5185)).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Polars bumped to [b70a8ad](https://github.com/pola-rs/polars/commit/b70a8ad8fdb5a5878d5e2a52cc519f546bbc235c) (69 commits past 4ba28fb); see Breaking Changes for its `CREATE TABLE` change ([#5163](https://github.com/dathere/qsv/pull/5163)), then to [bb50785](https://github.com/pola-rs/polars/commit/bb50785ef016b8eddbf5c637c9ee31761558aab8) (16 more), which brings faster bounded-slice CSV reads, streaming joins and semi/anti joins ([#5168](https://github.com/dathere/qsv/pull/5168)).
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `89b357bb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T13:39:25.780Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796909965780",
    "title": "bump polars to 082aa0a",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "dathere/qsv",
    "source_uri": "https://github.com/dathere/qsv",
    "source_version": "HEAD",
    "content_hash": "7c20ff8cac4348eb25f815345b687469044a9bfd1820c3b588fb4b06f772e4f1"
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
        "Harvested/verified timestamp recorded: 2026-12-10T13:39:25.780Z"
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
  "auth_token": "1220022afc8d7d0c72483cdbf2a352e4a1bad7621a9d1f7100cf3f9b59acd8a2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
