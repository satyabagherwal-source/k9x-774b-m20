# Candidate Directive: [CD-FILA] merge-train(wave-18A+18B+18C): fix P0 f7s4 segment-0/CrateScope commit bugs, cor

<!-- PROVENANCE_START
{
  "source_repository": "indexable-inc/blaze",
  "source_url": "https://github.com/indexable-inc/blaze",
  "source_version": "4dadcd5a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-09T04:21:35.326Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-indexable-inc-blaze",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [indexable-inc/blaze](https://github.com/indexable-inc/blaze) (Revision: `4dadcd5a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-09T04:21:35.326Z`  
> **Learning ID**: `learn-github-indexable-inc-blaze`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `agents/kb/facts.jsonl`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in indexable-inc/blaze. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `26ddb950`: merge-train(wave-18A+18B+18C): fix P0 f7s4 segment-0/CrateScope commit bugs, corpus/widened-anchor fixes, and ~82+ Top-1000 unlocks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `agents/kb/facts.jsonl`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
{"crates":["blaze-cas"],"detail":"Plain store state transitions emit Effects and accept Completions so simulation exercises the production core. During compaction a k-way merge selects survivors and saves an eight-byte input location for each survivor. The copy streams payload and index bytes into a temporary file before sync and publication. merge_holds_most also includes per-input cursors; survivor locations and pruning reachability tables are counted separately.","id":"blaze-cas-plain-core-sansio","kind":"invariant","path_hashes":{"crates/blaze-cas/src/plain/core.rs":"44b244e4d41d0a5b0ab0d1c1cfc434f636fc40deac5dc6b293c60fe5253c4e1b"},"paths":["crates/blaze-cas/src/plain/core.rs"],"summary":"The blaze-cas plain store core is sans-IO and streams compaction with 8 MiB payload and 1 MiB index windows.","symbols":["EffectList","Plain::stream_segment","Tiers","merge_holds_most"],"verified_commit":"c3df955bd4","verified_date":"2026-12-08"}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
{"crates":["blaze-cas"],"detail":"Plain store state transitions emit Effects and accept Completions so simulation exercises the production core. During compaction a k-way merge selects survivors and saves an eight-byte input location for each survivor. The copy streams payload and index bytes into a temporary file before sync and publication. merge_holds_most also includes per-input cursors; survivor locations and pruning reachability tables are counted separately.","id":"blaze-cas-plain-core-sansio","kind":"invariant","path_hashes":{"crates/blaze-cas/src/plain/core.rs":"3003aa9ed5f3b0d583843707d50f169a73b008e12fae96b252d958b59dbb926f"},"paths":["crates/blaze-cas/src/plain/core.rs"],"summary":"The blaze-cas plain store core is sans-IO and streams compaction with 8 MiB payload and 1 MiB index windows.","symbols":["EffectList","Plain::stream_segment","Tiers","merge_holds_most"],"verified_commit":"36edd9936b","verified_date":"2026-12-08"}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `26ddb950` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T04:21:35.324Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796790095324",
    "title": "merge-train(wave-18A+18B+18C): fix P0 f7s4 segment-0/CrateScope commit bugs, cor",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "indexable-inc/blaze",
    "source_uri": "https://github.com/indexable-inc/blaze",
    "source_version": "HEAD",
    "content_hash": "10fe0fb57a5cb8ad89ced89f3fe7dca757538c59f14ea561f08a14eb40c20948"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T04:21:35.324Z"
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
  "auth_token": "4c74f25a67544a7a8b815c70f23335b973e9fa23ca702583ec05029793273e04"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
