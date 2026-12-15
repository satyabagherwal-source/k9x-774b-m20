# Candidate Directive: [CD-M4II] Object-Safe JoinHandle Drop-Detach Contract

<!-- PROVENANCE_START
{
  "source_repository": "webrtc-rs-webrtc-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:20:41.744Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-webrtc-rs-webrtc-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [webrtc-rs-webrtc-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:20:41.744Z`  
> **Learning ID**: `LEARN-EVO-webrtc-rs-webrtc-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:20:41.943Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322841942",
    "title": "Object-Safe JoinHandle Drop-Detach Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "webrtc-rs-webrtc-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "38779d07e710128ba6affd3d0686c15410919acea7c723143fe825d78cc05f84"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:20:41.943Z"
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
  "auth_token": "257a3f33dc1785a0211b13f6d2c23ff182cfb461510d7b2b397c2da090de59cd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
