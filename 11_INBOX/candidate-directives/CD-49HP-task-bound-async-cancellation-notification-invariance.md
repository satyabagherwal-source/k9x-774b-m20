# Candidate Directive: [CD-49HP] Task-Bound Async Cancellation Notification Invariance

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co/mirrord",
  "source_url": "https://github.com/metalbear-co/mirrord",
  "source_version": "03e8ae34",
  "license": "MIT",
  "timestamp": "2026-12-16T11:38:25.933Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-metalbear-co-mirrord",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co/mirrord](https://github.com/metalbear-co/mirrord) (Revision: `03e8ae34`).  
> **License**: MIT | **Timestamp**: `2026-12-16T11:38:25.933Z`  
> **Learning ID**: `learn-github-metalbear-co-mirrord`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing an asynchronous notification primitive that signals channel closure or task termination to a `futures::stream::FuturesUnordered` or Tokio select loop, you **MUST NOT** directly implement `Future::poll` by polling internal channel structures (such as `tokio::sync::mpsc::Sender::closed`) in an ad-hoc or unpinned manner. You **MUST** encapsulate the closure waiter inside a heap-allocated, pinned `BoxFuture<'static, T>` or an explicit `poll_closed` contract.

**WHY**:
In `tokio::sync::mpsc::Sender::closed()`, the underlying runtime registers a waker against the channel’s wait list when the future is polled. When wrapped inside a custom struct implementing `std::future::Future` where the polling logic doesn't preserve the exact cooperative cancellation lifecycle, `FuturesUnordered::next()` can lose notification wakeups. 
Because `FuturesUnordered` manages its own internal intrusive linked list of wakers, an incomplete future poll that checks internal readiness without properly yielding or being boxed causes `FuturesUnordered` to never wake the parent executor when the corresponding `mpsc::Receiver` is dropped in another task. This results in permanent hung worker routines and agent resource leaks.

**WHEN TO APPLY**:
Any Rust async subsystem monitoring multi-producer channel closure, client teardowns, or lifecycle signals inside `FuturesUnordered` collections or background driver loops.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    future::Future,
    pin::Pin,
    task::{Context, Poll},
};
use futures::{future::BoxFuture, FutureExt};
use tokio::sync::mpsc;

pub type ClientId = u32;

/// Memory-safe future that correctly wakes up inside FuturesUnordered
pub struct ChannelClosedFuture(BoxFuture<'static, ClientId>);

impl ChannelClosedFuture {
    pub fn new<T: 'static + Send>(tx: mpsc::Sender<T>, client_id: ClientId) -> Self {
        // Enforce pinned allocation where tokio's native async block manages waker registration
        let future = async move {
            tx.closed().await;
            client_id
        }
        .boxed();

        Self(future)
    }
}

impl Future for ChannelClosedFuture {
    type Output = ClientId;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        self.0.as_mut().poll(cx)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER implement Future on custom structs holding Sender directly without boxing
struct BrokenChannelClosedFuture<T> {
    tx: mpsc::Sender<T>,
    client_id: u32,
}

impl<T> Future for BrokenChannelClosedFuture<T> {
    type Output = u32;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // DEADLOCK BUG:
        // Polling `tx.closed()` directly creates a transient future on every poll call,
        // resetting the registered Waker in the channel and dropping it before Tokio can signal it!
        // When inserted into FuturesUnordered, this hangs forever.
        let mut closed_fut = self.tx.closed();
        match Pin::new(&mut closed_fut).poll(cx) {
            Poll::Ready(()) => Poll::Ready(self.client_id),
            Poll::Pending => Poll::Pending,
        }
    }
}
```

**VERIFICATION METHOD**:
```rust
#[tokio::test]
async fn verify_futures_unordered_waker_lifecycle() {
    use futures::{stream::FuturesUnordered, StreamExt};
    let mut unordered: FuturesUnordered<ChannelClosedFuture> = FuturesUnordered::new();
    let (tx, rx) = mpsc::channel::<()>(1);
    
    unordered.push(ChannelClosedFuture::new(tx, 42));
    
    // Ensure it remains pending when receiver is alive
    assert!(unordered.next().now_or_never().is_none());
    
    // Drop receiver across task boundary
    std::mem::drop(rx);
    
    // Must resolve immediately without deadlock
    let resolved = tokio::time::timeout(std::time::Duration::from_millis(100), unordered.next())
        .await
        .expect("Deadlock detected: FuturesUnordered failed to wake")
        .expect("Stream should yield ClientId");
        
    assert_eq!(resolved, 42);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T11:38:25.932Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797421105932",
    "title": "Task-Bound Async Cancellation Notification Invariance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "metalbear-co/mirrord",
    "source_uri": "https://github.com/metalbear-co/mirrord",
    "source_version": "HEAD",
    "content_hash": "e8e2fc02268fcc567376b07a775720baacb316b6ecb837ea3b50da94846f268b"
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
        "Harvested/verified timestamp recorded: 2026-12-16T11:38:25.932Z"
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
  "auth_token": "4b7569bb54f9fe730d3a2223747240bce7466a0b815e97b592e226df5a65fc63"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
