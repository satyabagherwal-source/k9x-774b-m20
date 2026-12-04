# Candidate Directive: [CD-THAC] Guarded Asynchronous Task Join with Two-Phase Channel Handshake

<!-- PROVENANCE_START
{
  "source_repository": "typedb-typedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T13:57:57.691Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typedb-typedb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typedb-typedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T13:57:57.691Z`  
> **Learning ID**: `LEARN-EVO-typedb-typedb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:57:57.827Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392677827",
    "title": "Guarded Asynchronous Task Join with Two-Phase Channel Handshake",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "typedb-typedb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9708af2aa29fb692794f57dca86825e994be6220d2bdae14bf3016c1d2d2fc5e"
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:57:57.827Z"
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
  "auth_token": "e527b0d43943d94c4568de7409ee0722f3e0b6856c2bde59db090a638a7dfb3f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
