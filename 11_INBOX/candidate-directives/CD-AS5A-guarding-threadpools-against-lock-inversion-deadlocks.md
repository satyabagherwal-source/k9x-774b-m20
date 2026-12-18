# Candidate Directive: [CD-AS5A] Guarding Threadpools Against Lock-Inversion Deadlocks

<!-- PROVENANCE_START
{
  "source_repository": "provablehq-snarkos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:02:53.387Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-provablehq-snarkos-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [provablehq-snarkos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:02:53.387Z`  
> **Learning ID**: `LEARN-EVO-provablehq-snarkos-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Any synchronous or asynchronous execution thread MUST NOT hold any synchronization lock (`Mutex`, `RwLock`, or custom lock guard) when submitting tasks to or blocking on a multi-threaded parallel compute work pool (e.g., `rayon::ThreadPool`, `tokio::task::spawn_blocking`). Furthermore, software architectures MUST implement thread-local lock guard counters that actively panic in debug and test profiles if parallel compute invocation occurs while lock counts are non-zero.

**WHY**:
Work pools like Rayon rely on cooperative work-stealing across fixed worker threads (often bound 1:1 to physical CPU cores). If thread $A$ acquires a read or write lock $L$ and calls `rayon::join` or a parallel iterator, the Rayon worker threads needed to complete that operation may be executing another task that is blocked trying to acquire lock $L$. Because `parking_lot::RwLock` is write-fair (queued writers block new readers), even holding a read lock causes circular wait deadlocks:
1. Thread $A$ holds read lock $L$, waits for Rayon pool to complete parallel verification.
2. Thread $B$ (in Rayon pool) requests write lock $L$, queueing behind Thread $A$.
3. Thread $C$ (in Rayon pool) requests read lock $L$, queueing behind Thread $B$.
4. Rayon work pool threads are exhausted waiting on lock $L$; Thread $A$ hangs permanently.

**WHEN TO APPLY**:
Applies to any high-performance Rust, C++, or Go application combining compute work-stealing pools with data structure locks (e.g., cryptographic SNARK/STARK verifiers, transaction signature verifiers, image/video processors).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::cell::Cell;
use parking_lot::lock_api::{self, GuardNoSend};

thread_local! {
    static HELD_GUARDS: Cell<usize> = const { Cell::new(0) };
}

#[inline]
pub fn inc_guard_count() {
    HELD_GUARDS.with(|h| h.set(h.get() + 1));
}

#[inline]
pub fn dec_guard_count() {
    HELD_GUARDS.with(|h| {
        let count = h.get().checked_sub(1).expect("Guard count underflow detected");
        h.set(count);
    });
}

#[track_caller]
#[inline]
pub fn assert_no_lock_held() {
    #[cfg(debug_assertions)]
    {
        let held = HELD_GUARDS.with(Cell::get);
        assert!(
            held == 0,
            "Deadlock hazard: Current thread enters parallel work pool while holding {held} lock guard(s)!"
        );
    }
}

// Complete usage pattern: Copy data out, drop guard, THEN parallelize

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:02:53.565Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797580973565",
    "title": "Guarding Threadpools Against Lock-Inversion Deadlocks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "provablehq-snarkos-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7ee742d8dcabd23851db56257033916c5e6c9f20414a86705a2d59654dd8d9d0"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-18T08:02:53.565Z"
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
  "auth_token": "9c03d6d28ae17ac7207d434c9f250135ec7280ccbfa39d84eabc73425d8503b3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
