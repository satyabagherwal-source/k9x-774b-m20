# Candidate Directive: [CD-JAHY] Allow cross-segment compactions to commit out of order

<!-- PROVENANCE_START
{
  "source_repository": "slatedb/slatedb",
  "source_url": "https://github.com/slatedb/slatedb",
  "source_version": "0213853a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T15:42:00.934Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-slatedb-slatedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [slatedb/slatedb](https://github.com/slatedb/slatedb) (Revision: `0213853a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T15:42:00.934Z`  
> **Learning ID**: `learn-github-slatedb-slatedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `slatedb/src/compactor.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in slatedb/slatedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `0213853a`: Allow cross-segment compactions to commit out of order. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `slatedb/src/compactor.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// validity. Destination collisions are checked for Submitted specs here as
    /// well as in [`CompactorState::add_compaction`], because
    /// `Admin::submit_compaction` bypasses `add_compaction`. Concurrent drains on
    /// the same segment are still enforced only by `add_compaction`.
    /// - L0-only tiered compactions have a destination > highest SR id in their segment
    /// - Submitted tiered compactions do not reuse a destination claimed by an active job
        // Validate L0-only compactions place the new SR ahead of every committed
        // SR in the target segment. Cross-segment L0 compactions can validate and
        // commit out of global SR order as long as each segment keeps descending
        // SR IDs and destination IDs stay globally unique.
            let highest_id = if matches!(
                compaction.status(),
                CompactionStatus::Submitted | CompactionStatus::Compacted
            ) {
        // Admin specs skip `add_compaction`, so re-check destination claims here.
        // Ignore Submitted entries (including this one), or two Submitted duplicates
        // would reject each other; the first one to become Scheduled wins.
  
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    /// validity. Cross-compaction conflicts (destination collisions across active
    /// compactions, concurrent drains on the same segment) are enforced upstream in
    /// [`CompactorState::add_compaction`] and are not re-checked here.
    /// - Submitted L0-only tiered compactions have a destination > highest SR id across all trees
    /// - Compacted L0-only tiered compactions have a destination > highest SR id in their segment
        // Validate L0-only compactions create a new SR after every SR that matters
        // for their lifecycle stage. Submitted specs reserve a fresh globally
        // unique SR id, so they must be above every committed SR in every segment.
        // Compacted entries are being committed into one target segment and may
        // validly finish after a different segment has already committed a higher
        // SR id, but they still must preserve local SR ordering within the target
        // segment.
            let highest_id = if compaction.status() == CompactionStatus::Submitted {
                db_state
                    .trees()
                    .flat_map(|t| t.compacted.iter())
                    .map(|sr| sr.id)
                  
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `0213853a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T15:42:00.932Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796398920932",
    "title": "Allow cross-segment compactions to commit out of order",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "slatedb/slatedb",
    "source_uri": "https://github.com/slatedb/slatedb",
    "source_version": "HEAD",
    "content_hash": "b69bfb5fdcfcf2a5ce82d8a2bc40a6ecc347a38cb0a93714f50c2258c0c81750"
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
        "Harvested/verified timestamp recorded: 2026-12-04T15:42:00.932Z"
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
  "auth_token": "f89519d5cbf2b7a2c9b2bb2f75c7f9fc1d09933e406b9010f60bc5d95b73f299"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
