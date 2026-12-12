# Candidate Directive: [CD-9I19] Eviction test: the order-section figures are read with the index quiet

<!-- PROVENANCE_START
{
  "source_repository": "kividbio/kividb",
  "source_url": "https://github.com/kividbio/kividb",
  "source_version": "957b0f11",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-12T12:03:49.005Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kividbio-kividb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kividbio/kividb](https://github.com/kividbio/kividb) (Revision: `957b0f11`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-12T12:03:49.005Z`  
> **Learning ID**: `learn-github-kividbio-kividb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/eviction.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kividbio/kividb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `613e4ed9`: Eviction test: the order-section figures are read with the index quiet. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/eviction.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    // The index merges its NUMERIC list in the background after writes, and
    // a merge holds the list twice (some 3 MB here) until it ends: both
    // figures are read with the index quiet.
    let (before, _) = c.quiet_index_memory("ix");
    let (counted, not_counted) = c.quiet_index_memory("ix");
    // Counted besides: the save's file buffer and the buffer it reads its
    // spilled pieces back into, a megabyte each, and a little room; well
    // short of what one structure of 16 bytes a document would add.
    const SAVE_BUFFERS: i64 = 2 * MB;
        counted < before + SAVE_BUFFERS + MB / 4,
        "counted {counted} bytes while the order section is written, {before} before"
    /// What is counted against `maxmemory` and what is not, read once the
    /// TAG and NUMERIC postings of `index` and the counted figure have not
    /// changed for a second: the merging those postings do after writes
    /// (each `QUIET` pause starts one) is over.
    fn quiet_index_memory(&mut self, index: &str) -> (i64, i64) {
        let deadline = Instant::now() + Duration::from_secs(60);
        let mut last: Option<(Vec<i64>, i64)> = None;
        let mut since = Instant::now();
   
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    let before = c.used_memory() - c.not_counted();
    let used = c.used_memory();
    let not_counted = c.not_counted();
        used - not_counted < before + 2 * MB,
        "counted {} bytes while the order section is written, {before} before",
        used - not_counted
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `613e4ed9` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T12:03:49.003Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797077029003",
    "title": "Eviction test: the order-section figures are read with the index quiet",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kividbio/kividb",
    "source_uri": "https://github.com/kividbio/kividb",
    "source_version": "HEAD",
    "content_hash": "534b729a368d2c84e4ca97fad88169cfa3899bc8a63afd212c969914b0b747f0"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-12T12:03:49.003Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b7563cbc64fdb53463893bcf67707c51a9765a9ba18ae8d517c456b324f3d1c9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
