# Candidate Directive: [CD-S1GK] Guarded Asynchronous Task Join with Two-Phase Channel Handshake

<!-- PROVENANCE_START
{
  "source_repository": "typedb/typedb",
  "source_url": "https://github.com/typedb/typedb",
  "source_version": "2b9509fa",
  "license": "MPL-2.0",
  "timestamp": "2026-12-04T13:56:50.660Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-typedb-typedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typedb/typedb](https://github.com/typedb/typedb) (Revision: `2b9509fa`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-04T13:56:50.660Z`  
> **Learning ID**: `learn-github-typedb-typedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Background worker tasks executing on asynchronous runtimes (e.g., Tokio) MUST NOT rely solely on `Drop` implementations or uncoordinated cancellation tokens for graceful termination. Long-running supervisors MUST implement a coordinated two-phase handshake:
1. Signal termination via a cloned `watch::Receiver<()>` or `sync_channel`.
2. Await task completion via an explicit `oneshot` or join handle before allowing the runtime supervisor to drop.
Tasks executing periodic work MUST expose an explicit `act_on_shutdown: bool` contract to ensure final dirty buffer flushes or watermark commits run once and only once before total process termination.

**WHY**:
Relying on standard async `Drop` to wait for background execution causes deadlocks if executed within an asynchronous worker context (blocking an async thread). Conversely, detaching background tasks (`tokio::spawn` without join handles) causes silent data loss on process shutdown, leaving WAL buffers uncommitted, checkpoints partially written, and transactions unrolled.

**WHEN TO APPLY**:
All daemon processes, database storage supervisors, asynchronous write-behind queues, connection pools, and diagnostic flushers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use tokio::sync::{oneshot, watch};
use tokio_util::task::task_tracker::TaskTracker;
use std::time::Duration;

#[derive(Debug)]
pub struct SupervisedTaskTracker {
    tracker: TaskTracker,
    shutdown_receiver: watch::Receiver<()>,
    done_receiver: oneshot::Receiver<()>,
    shutdown_supervisor: tokio::task::JoinHandle<()>,
}

impl SupervisedTaskTracker {
    pub fn new(shutdown_receiver: watch::Receiver<()>) -> Self {
        let tracker = TaskTracker::new();
        let (done_sender, done_receiver) = oneshot::channel();
        let mut shutdown_rx = shutdown_receiver.clone();
        let tracker_clone = tracker.clone();

        let shutdown_supervisor = tokio::spawn(async move {
            let _ = shutdown_rx.changed().await;
            tracker_clone.close(); // Reject any future tasks
            tracker_clone.wait().await; // Await tracked tasks
            let _ = done_sender.send(());
        });

        Self {
            tracker,
            shutdown_receiver,
            done_receiver,
            shutdown_supervisor,
        }
    }

    pub fn spawn_interval<F, Fut>(
        &self,
        mut action: F,
        interval: Duration,
        act_on_shutdown: bool,
    ) where
        F: FnMut() -> Fut + Send + 'static,
        Fut: std::future::Future<Output = ()> + Send + 'static,
    {
        let mut shutdown_rx = self.shutdown_receiver.clone();
        self.tracker.spawn(async move {
            let mut ticker = tokio::time::interval(interval);
            loop {
                tokio::select! {
                    _ = ticker.tick() => {
                        action().await;
                    }
                    _ = shutdown_rx.changed() => {
                        if act_on_shutdown {
                            action().await;
                        }
                        break;
                    }
                }
            }
        });
    }

    pub async fn graceful_shutdown(self) {
        let _ = self.shutdown_supervisor.await;
        let _ = self.done_receiver.await;
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Spawning unmonitored periodic background tasks that abort ungracefully.
pub fn spawn_leaky_service(mut flusher: Flusher) {
    tokio::spawn(async move {
        loop {
            tokio::time::sleep(Duration::from_secs(5)).await;
            flusher.flush_all(); // Dropped unceremoniously on SIGTERM: DATA LOSS
        }
    });
}
```

**VERIFICATION METHOD**:
Assert with paused virtual time (`tokio::test(start_paused = true)`) that invoking shutdown with `act_on_shutdown = true` triggers an increment on atomic flush counters precisely during tracker termination.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:56:50.659Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392610659",
    "title": "Guarded Asynchronous Task Join with Two-Phase Channel Handshake",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "typedb/typedb",
    "source_uri": "https://github.com/typedb/typedb",
    "source_version": "HEAD",
    "content_hash": "0bb38b1a16c5c54dbdd99a6448e6d02a828cf101821f570adc58d63a2c1b9399"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:56:50.659Z"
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
  "auth_token": "66846477ad4b454cda3c1ef71316b889e3658e41fdeba8b4bace7b3b72e9c0a8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
