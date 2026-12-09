# Candidate Directive: [CD-T9NY] re-establish restored delegate subscriptions for hosted contracts loca

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "f15a7e62",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T17:08:06.574Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `f15a7e62`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T17:08:06.574Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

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
//! One background task per node, and it re-establishes pairs ONE AT A TIME,
//! so a restart never has more than one restore subscribe in flight. It waits
//! [`FIRST_ATTEMPT_DELAY`] (jittered) before the first attempt so the node has
//! joined the ring, spaces attempts by [`BETWEEN_ATTEMPTS`], and re-establishes

```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f15a7e62` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T17:08:06.572Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796836086572",
    "title": "re-establish restored delegate subscriptions for hosted contracts loca",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "7455f48e333167cd0f8d86639e33445e4ca5b72488ad520582e17b814f521c4a"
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
        "Harvested/verified timestamp recorded: 2026-12-09T17:08:06.572Z"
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
  "auth_token": "24406960a4da5e47e2ee78b0620fcc2722c410bbc1e5acf672f9c5f1f37569df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
