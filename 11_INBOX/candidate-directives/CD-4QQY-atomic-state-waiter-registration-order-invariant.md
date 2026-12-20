# Candidate Directive: [CD-4QQY] Atomic State Waiter Registration Order Invariant

<!-- PROVENANCE_START
{
  "source_repository": "salvo-rs/salvo",
  "source_url": "https://github.com/salvo-rs/salvo",
  "source_version": "e40971dd",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T08:29:31.882Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-salvo-rs-salvo",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [salvo-rs/salvo](https://github.com/salvo-rs/salvo) (Revision: `e40971dd`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T08:29:31.882Z`  
> **Learning ID**: `learn-github-salvo-rs-salvo`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing an asynchronous state-transition monitor using an atomic state variable paired with an edge-triggered or broadcast notification primitive (e.g., `tokio::sync::Notify`), the observer MUST register/enable the notification listener BEFORE reading the atomic state in its evaluation loop.

**WHY**:
If the atomic state is loaded before the notification waiter is registered, a concurrent state transition can occur immediately after the load. The state transition triggers the notification, waking existing waiters; the observing thread then registers its waiter *after* the broadcast has fired, missing the wake-up entirely. This creates an unrecoverable async deadlock where the task hangs waiting for an event that already occurred.

**WHEN TO APPLY**:
In all asynchronous Rust/C++ networking drivers, connection controllers, teardown managers, and consensus state machines where an atomic variable dictates lifecycle state and an event notifier signals updates.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::atomic::{AtomicU8, Ordering};
use std::sync::Arc;
use tokio::sync::Notify;

const RUNNING: u8 = 0;
const GRACEFUL_SHUTDOWN: u8 = 1;
const ABORT: u8 = 2;

pub struct LifecycleWatcher {
    state: Arc<AtomicU8>,
    notify: Arc<Notify>,
}

impl LifecycleWatcher {
    pub async fn wait_for_terminal_state(&self, abort_only: bool) -> u8 {
        loop {
            // STEP 1: Enable the waiter BEFORE checking atomic state.
            // This pins the notification registration into the queue.
            let notified = self.notify.notified();
            tokio::pin!(notified);
            notified.as_mut().enable();

            // STEP 2: Acquire the state with proper memory ordering.
            let current = self.state.load(Ordering::Acquire);
            if current == ABORT || (!abort_only && current == GRACEFUL_SHUTDOWN) {
                return current;
            }

            // STEP 3: Await the notification. If a transition occurred
            // between step 1 and step 2, notified is already signaled.
            notified.await;
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: State check before registration.
// Susceptible to missed-signal deadlock under high concurrency.
pub async fn flawed_wait(state: &AtomicU8, notify: &Notify) {
    loop {
        let current = state.load(Ordering::Acquire);
        if current == ABORT {
            return;
        }
        // DEADLOCK WINDOW: Concurrency race!
        // Another thread executes: state.store(ABORT); notify.notify_waiters();
        // The notification is lost before we start waiting below:
        notify.notified().await; 
    }
}
```

**VERIFICATION METHOD**:
Automated stress test asserting that state changes dispatched concurrently with waiter initialization are never missed:
```rust
#[tokio::test(flavor = "multi_thread", worker_threads = 4)]
async fn test_race_free_waiter() {
    for _ in 0..10_000 {
        let ctrl = LifecycleWatcher::new();
        let watcher = ctrl.clone();
        let handle = tokio::spawn(async move { watcher.wait_for_terminal_state(true).await });
        tokio::task::yield_now().await;
        ctrl.abort(); // state.store(ABORT, Ordering::AcqRel); notify.notify_waiters();
        tokio::time::timeout(std::time::Duration::from_millis(50), handle)
            .await
            .expect("Waiter deadlocked due to missed notification race!")
            .unwrap();
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:29:31.880Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797755371880",
    "title": "Atomic State Waiter Registration Order Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "salvo-rs/salvo",
    "source_uri": "https://github.com/salvo-rs/salvo",
    "source_version": "HEAD",
    "content_hash": "607a53716b50bbc98b61b34af8eb252575e91643fd8c9b5979a2c57aa942540e"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:29:31.880Z"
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
  "auth_token": "78e74b66b4b5264e70857799023d47ca00fc4ac28395d318644fe006f9f7c03b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
