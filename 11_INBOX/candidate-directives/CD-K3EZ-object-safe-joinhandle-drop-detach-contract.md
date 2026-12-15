# Candidate Directive: [CD-K3EZ] Object-Safe JoinHandle Drop-Detach Contract

<!-- PROVENANCE_START
{
  "source_repository": "webrtc-rs/webrtc",
  "source_url": "https://github.com/webrtc-rs/webrtc",
  "source_version": "cb0c6dcf",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T08:19:07.211Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-webrtc-rs-webrtc",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrtc-rs/webrtc](https://github.com/webrtc-rs/webrtc) (Revision: `cb0c6dcf`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T08:19:07.211Z`  
> **Learning ID**: `learn-github-webrtc-rs-webrtc`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Any custom async task handle that wraps a cancellation-on-drop underlying future (such as `async_executor::Task` or `tokio::task::JoinHandle`) MUST explicitly implement `Drop` to call `.detach()`, UNLESS cancellation on scope drop is an explicit, verified contract of the design.

**WHY**:
In asynchronous runtime abstractions, different executor libraries enforce conflicting default behaviors upon dropping a task handle. For instance, dropping an `async_executor::Task` immediately cancels and aborts the task at its next await point, whereas dropping a `tokio::task::JoinHandle` leaves the task running in the background (detached). When authoring a generic `Runtime` trait with a custom `JoinHandle` abstraction, failing to implement `Drop` with an explicit `detach()` invocation causes internal driver loops and background workers to be silently terminated the moment the caller ignores the return value of `runtime.spawn(...)`.

**WHEN TO APPLY**:
Apply to any Rust codebase writing runtime-agnostic executor shims, custom task pools, or wrapper types over `async-task`, `smol`, or `async-executor`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::Mutex;

pub trait JoinHandle: Send + Sync {
    fn detach(&self);
    fn abort(&self);
    fn is_finished(&self) -> bool;
}

pub struct CustomJoinHandle {
    // Wrap the internal cancel-on-drop task handle in an option guarded by a mutex
    task: Mutex<Option<async_executor::Task<()>>>,
}

impl CustomJoinHandle {
    pub fn new(task: async_executor::Task<()>) -> Self {
        Self {
            task: Mutex::new(Some(task)),
        }
    }
}

// Invariant: Dropping the JoinHandle wrapper must DETACH rather than abort
impl Drop for CustomJoinHandle {
    fn drop(&mut self) {
        self.detach();
    }
}

impl JoinHandle for CustomJoinHandle {
    fn detach(&self) {
        if let Ok(mut guard) = self.task.lock() {
            if let Some(task) = guard.take() {
                task.detach();
            }
        }
    }

    fn abort(&self) {
        if let Ok(mut guard) = self.task.lock() {
            // Dropping an async_executor::Task aborts it at its next yield point
            guard.take();
        }
    }

    fn is_finished(&self) -> bool {
        self.task
            .lock()
            .map(|guard| guard.as_ref().map_or(true, |t| t.is_finished()))
            .unwrap_or(true)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// CRITICAL BUG: Omitting Drop causes async-executor tasks to cancel 
// immediately if the caller does not store the JoinHandle!
pub struct LeakyJoinHandle {
    task: Mutex<Option<async_executor::Task<()>>>,
}

impl JoinHandle for LeakyJoinHandle {
    fn detach(&self) {
        if let Some(task) = self.task.lock().unwrap().take() {
            task.detach();
        }
    }
    fn abort(&self) {
        self.task.lock().unwrap().take();
    }
    fn is_finished(&self) -> bool {
        self.task.lock().unwrap().as_ref().is_none_or(|t| t.is_finished())
    }
}
// When `runtime.spawn(Box::pin(async { ... }))` is called and the handle is dropped,
// `task` is dropped without `.detach()`, killing the background worker immediately!
```

**VERIFICATION METHOD**:
Enforce via an automated unit test that spawns a task onto the runtime, immediately drops the returned `JoinHandle`, and asserts that a side-effect (e.g., writing to an `async_channel` or atomic counter) successfully occurs within a deterministic timeout:
```rust
#[test]
fn verify_join_handle_drop_detaches() {
    let rt = MyRuntime::new();
    let (tx, rx) = async_channel::bounded::<()>(1);
    
    // Drop the returned handle immediately
    let _ = rt.spawn(Box::pin(async move {
        let _ = tx.send(()).await;
    }));
    
    futures_lite::future::block_on(async {
        let res = async_io::Timer::after(std::time::Duration::from_millis(100)).await;
        assert!(rx.try_recv().is_ok(), "Task was canceled on handle drop instead of detached!");
    });
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:19:07.209Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322747209",
    "title": "Object-Safe JoinHandle Drop-Detach Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrtc-rs/webrtc",
    "source_uri": "https://github.com/webrtc-rs/webrtc",
    "source_version": "HEAD",
    "content_hash": "63d6810c01c0f2ddd62045f697056c300f8d2c8101516ab0e5c600bc1a681b99"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:19:07.209Z"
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
  "auth_token": "e31f7895ba61720ad1b8e237b6b20637cbb7e26e0b63be1e4f311270429ebec4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
