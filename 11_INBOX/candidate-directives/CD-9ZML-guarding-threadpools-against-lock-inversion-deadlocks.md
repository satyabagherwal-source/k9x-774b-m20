# Candidate Directive: [CD-9ZML] Guarding Threadpools Against Lock-Inversion Deadlocks

<!-- PROVENANCE_START
{
  "source_repository": "aleo-labs-protocol/snarkOS",
  "source_url": "https://github.com/ProvableHQ/snarkOS",
  "source_version": "741e511b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:02:16.605Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aleo-labs-protocol-snarkos",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aleo-labs-protocol/snarkOS](https://github.com/ProvableHQ/snarkOS) (Revision: `741e511b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:02:16.605Z`  
> **Learning ID**: `learn-github-aleo-labs-protocol-snarkos`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
pub fn verify_transmissions_parallel<N: Network>(
    ready_queue: &parking_lot::RwLock<Ready<N>>,
) -> Result<bool> {
    // 1. Snapshot items under lock quickly
    let items_to_verify: Vec<_> = {
        let guard = ready_queue.read();
        guard.transmissions().values().cloned().collect()
    }; // Lock guard dropped here!

    // 2. Assert invariant before entering Rayon
    assert_no_lock_held();

    // 3. Execute parallel computation on Rayon worker pool without lock contention
    let all_valid = items_to_verify.par_iter().all(|tx| tx.verify_proof());
    Ok(all_valid)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER invoke parallel compute closures or Rayon iterators inside a locked scope:
pub fn verify_bad<N: Network>(ready_queue: &parking_lot::RwLock<Ready<N>>) -> bool {
    let guard = ready_queue.read();
    // DEADLOCK HAZARD: Rayon threads processing `par_iter()` may attempt
    // to access ready_queue, hanging the entire node if another writer is queued.
    guard.transmissions().par_iter().all(|(id, tx)| tx.verify_proof())
}
```

**VERIFICATION METHOD**:
Implement a custom `RawMutex` / `RawRwLock` adapter wrapping `parking_lot::RawMutex` using `lock_api::RawMutex`. In `lock()` and `try_lock()`, increment the thread-local counter; in `unlock()`, decrement it. In CI, run unit and property tests with `debug_assertions = true`. Any parallelized loop execution that fails to release locks beforehand will immediately abort the process with an explicit backtrace.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:02:16.604Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797580936604",
    "title": "Guarding Threadpools Against Lock-Inversion Deadlocks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aleo-labs-protocol/snarkOS",
    "source_uri": "https://github.com/ProvableHQ/snarkOS",
    "source_version": "HEAD",
    "content_hash": "b8cd502ad49d742037e2e1134da07600e6b194a145edf8f2f552d39f75558a4a"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:02:16.604Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "e6968acec3db0659816972fbef245913544fb1117752096128543e2ea592eba4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
