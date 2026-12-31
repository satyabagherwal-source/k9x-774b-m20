# Candidate Directive: [CD-L89N] keep the location of a peer that connects during cleanup

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "aacddff9",
  "license": "NOASSERTION",
  "timestamp": "2026-12-31T20:26:34.139Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `aacddff9`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-31T20:26:34.139Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `crates/core/src/ring/connection_manager.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in freenet/freenet-core. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2818162a`: ring): keep the location of a peer that connects during cleanup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/core/src/ring/connection_manager.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        // Held from before the reservation goes until the ring entry is in
        // place: a `cleanup_stale_reservations` that got in between would take
        // the mapping for an orphan and remove it.
        let mut lop = self.location_for_peer.write();
        // preserved: `location_for_peer` (lock #1) is acquired above and held
        // throughout, so the rollback below reuses that guard (locking it again
        // would deadlock); the over-cap admission check reads the already-held
        // `connections_by_location` map (#2) and BRIEFLY acquires `pending_reservations` (#3) for its
                    // Roll back bookkeeping since we're refusing the connection.
                    lop.remove(&addr);
                    drop(lop);
        drop(lop);
                // No mapping. Adds and cleanups keep the two maps in step, but
                // should an established entry exist anyway, remove it rather
                // than leave a ghost connection that blocks zero-connection
                // recovery.
        // Phase 1: Clean expired pending reservations.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let mut lop = self.location_for_peer.write();
        drop(lop);
        // preserved: `location_for_peer` (lock #1) is inserted above and rolled
        // back below OUTSIDE this guard (never acquired while it is held); the
        // over-cap admission check reads the already-held `connections_by_location`
        // map (#2) and BRIEFLY acquires `pending_reservations` (#3) for its
                    // Release the ring write lock BEFORE touching lock #1
                    // (`location_for_peer`): acquiring it while holding
                    // `connections_by_location` would reverse the documented lock
                    // ordering.
                    // Roll back bookkeeping since we're refusing the connection.
                    self.location_for_peer.write().remove(&addr);
                    if was_reserved {
                        self.pending_reservations.write().remove(&addr);
                    }
                // No mapping, but an established entry may still exist (its
                // mapping lost to a concurrent reservation cleanup between an
                // add's two locks). Remove it rather than leave a ghost
                // connection 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2818162a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T20:26:34.137Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798748794137",
    "title": "keep the location of a peer that connects during cleanup",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "7b202c2cf4c3e2c2f7fa17b634fa4e2438ef3b85b0da4f32f3bc6ba986e301da"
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
        "Harvested/verified timestamp recorded: 2026-12-31T20:26:34.137Z"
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
  "auth_token": "3eeac55305d6573839873caed54ab097f8e122bf1c1ece9af4c3b60ee16206cf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
