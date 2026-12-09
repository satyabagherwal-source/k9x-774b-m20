# Candidate Directive: [CD-TGX3] hosting): re-establish restored delegate subscriptions for hosted contracts loca

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T17:08:15.796Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T17:08:15.796Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain L

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/contract/delegate_restore.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f15a7e62`: hosting): re-establish restored delegate subscriptions for hosted contracts locally. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/contract/delegate_restore.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
//! A restored pair must then take the demand a LIVE subscribe to the same
//! contract takes. Which that is depends on whether this node already hosts
//! the contract.
//! **Hosted with state.** The live delegate SUBSCRIBE arm (`contract.rs`, its
//! `local_key` case) takes one `InterestManager::add_local_client` refcount
//! and records the hold through `contract::record_delegate_demand`, with no
//! network subscribe; the renewal sweep subscribes upstream later
//! (`contracts_needing_renewal`, branch 2). Restore does the same, in
//! [`establish_hosted_locally`], synchronously in [`spawn_reestablish`] before
//! the event loop runs, so from the first eviction decision the contract
//! ranks as local demand (#6733). Which pairs qualify, and where that test
//! differs from the live arm's, is on [`establish_hosted_locally`]. Durable
//! delegate subscriptions exist only on the redb backend, so nothing is
//! restored on a sqlite-only build.
//! Before #6733 every pair went through `run_executor_subscribe`, which
//! completes locally only while the node has not joined; at the first attempt
//! (15 s in) it has usually joined, so a hosted pair waited for a network
//! subscribe a
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
//! A LIVE subscribe also takes two more things, and a restored one must take
//! exactly the same two, no more:
//!  1. a network subscription, so updates to the contract reach this node;
//!  2. one `InterestManager::add_local_client` refcount, recorded in
//!     [`delegate_interest`] so the ordinary removal paths
//!     (`UnregisterDelegate`, contract removal) give it back.
//! Both come from `run_executor_subscribe`, the same entry point the live
//! network path uses (`contract::run_contract_op_off_loop`), which also covers
//! the local-hit case. The hold is recorded through
//! `contract::record_delegate_demand`, the same function the live paths use,
//! so a restored subscription also counts as local demand (`contract_in_use`,
//! the eviction ranking's local tier, #4669) exactly as a live one does.
//! Nothing here registers demand a live subscribe would not.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T17:08:15.974Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796836095974",
    "title": "hosting): re-establish restored delegate subscriptions for hosted contracts loca",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet-freenet-core-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "73680abde6feb4e815cd319f2e6643854b3c60ab68919c3373795acee622c814"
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
        "Harvested/verified timestamp recorded: 2026-12-09T17:08:15.974Z"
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
  "auth_token": "37e71eb97cfb7bf190a051587d694bc3faf9bdbfda4309c716fdc979c584d2d1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
