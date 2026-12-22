# Candidate Directive: [CD-6CIP] Finite Stream Termination Invariant on Asynchronous Shutdown Signals

<!-- PROVENANCE_START
{
  "source_repository": "kube-rs/kube",
  "source_url": "https://github.com/kube-rs/kube",
  "source_version": "3dfbbd50",
  "license": "Apache-2.0",
  "timestamp": "2026-12-22T09:58:06.049Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kube-rs-kube",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kube-rs/kube](https://github.com/kube-rs/kube) (Revision: `3dfbbd50`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-22T09:58:06.049Z`  
> **Learning ID**: `learn-github-kube-rs-kube`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When wrapping an asynchronous stream runner with a graceful shutdown trigger, the coordinator loop **MUST** evaluate termination readiness using a tri-state poll check: pending shutdown, draining active work, and terminal completion. Specifically, if the shutdown trigger fires before the underlying source stream has produced its initial event or completed initialization, the runner **MUST NOT** unconditionally yield `Poll::Pending` awaiting downstream worker completion when no active worker slots are executing. It **MUST** immediately terminate and return `Poll::Ready(None)`.

**WHY**:
In asynchronous event-driven state machines, if a shutdown signal fires before an internal store/buffer is primed (e.g., startup connection error or immediate test shutdown via `ready(())`), an invariant requiring "wait for all active tasks to drain" will deadlock the coordinator if it does not differentiate between "active tasks running" (`has_active_slots == true`) and "stream closed with zero active tasks" (`has_active_slots == false`). The consumer's `.await` on the stream never resolves, leaking memory, threads, and causing orchestrators to forcefully SIGKILL the container.

**WHEN TO APPLY**:
Apply to any asynchronous event stream, runner, controller, or worker pool (especially in Rust `futures::Stream` implementations or Go channel workers) that accepts an external cancellation/shutdown signal and orchestrates concurrent processing pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::pin::Pin;
use std::task::{Context, Poll};
use futures::Stream;

pub struct ControlledRunner<S, F> {
    scheduler: S,
    shutdown_signal: F,
    active_worker_count: usize,
    shutdown_triggered: bool,
}

impl<S, F> Stream for ControlledRunner<S, F>
where
    S: Stream + Unpin,
    F: std::future::Future<Output = ()> + Unpin,
{
    type Item = S::Item;

    fn poll_next(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Option<Self::Item>> {
        let this = &mut *self;

        // 1. Check if shutdown has been signalled
        if !this.shutdown_triggered && Pin::new(&mut this.shutdown_signal).poll(cx).is_ready() {
            this.shutdown_triggered = true;
        }

        // 2. Drive the upstream scheduler/event stream
        match Pin::new(&mut this.scheduler).poll_next(cx) {
            Poll::Ready(Some(item)) => {
                this.active_worker_count += 1;
                Poll::Ready(Some(item))
            }
            Poll::Pending => {
                // Upstream has no items right now. If shutting down and active workers
                // are still finishing, wait for them. If shutting down and ZERO workers
                // are active, terminate the stream immediately.
                if this.shutdown_triggered {
                    if this.active_worker_count == 0 {
                        Poll::Ready(None) // Correctly close stream
                    } else {
                        Poll::Pending // Wait for active worker decrement wakeups
                    }
                } else {
                    Poll::Pending
                }
            }
            Poll::Ready(None) => {
                // Stream exhausted naturally
                if this.active_worker_count > 0 {
                    Poll::Pending // Wait for remaining slots to drain
                } else {
                    Poll::Ready(None)
                }
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Indefinite lock when shutdown resolves before scheduler yields
match scheduler.as_mut().poll_next(cx) {
    Poll::Pending => Poll::Pending,
    Poll::Ready(None) if has_active_slots => Poll::Pending,
    // BUG: Missing `Poll::Ready(None) => Poll::Ready(None)` branch!
    // If scheduler completes while has_active_slots is false, it drops down or stalls in Poll::Pending:
    _ => Poll::Pending, 
}
```

**VERIFICATION METHOD**:
Verify with a deterministic unit test supplying `std::future::ready(())` directly into the shutdown future before the stream source executes any I/O:
```rust
#[tokio::test]
async fn test_immediate_graceful_shutdown_terminates_promptly() {
    let mock_stream = futures::stream::pending::<()>();
    let runner = Controller::new(mock_stream)
        .graceful_shutdown_on(std::future::ready(()));

    // Must resolve within bounded timeout without hung task
    tokio::time::timeout(std::time::Duration::from_millis(50), runner.run())
        .await
        .expect("Runner deadlocked on immediate graceful shutdown");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T09:58:06.046Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797933486046",
    "title": "Finite Stream Termination Invariant on Asynchronous Shutdown Signals",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kube-rs/kube",
    "source_uri": "https://github.com/kube-rs/kube",
    "source_version": "HEAD",
    "content_hash": "b0eb2ec58d2c2dfcd556fcff979272c13312c7f7455ad1db4f253f3c8ea1e8c9"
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
        "Harvested/verified timestamp recorded: 2026-12-22T09:58:06.046Z"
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
  "auth_token": "b1dde139e498bd25b381787b653962211b01cccd8931aa909ee0a43441c79645"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
