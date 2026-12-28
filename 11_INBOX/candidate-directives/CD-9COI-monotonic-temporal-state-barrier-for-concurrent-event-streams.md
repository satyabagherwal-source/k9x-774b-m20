# Candidate Directive: [CD-9COI] Monotonic Temporal State Barrier for Concurrent Event Streams

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "f1845e4e",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-28T09:14:28.338Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `f1845e4e`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-28T09:14:28.338Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When aggregating state transitions and telemetry samples across asynchronous, multi-threaded pipelines or distributed event buses, the receiver MUST enforce a strict causal ordering barrier. Late-arriving intermediate samples (such as progress ticks or metrics) MUST NOT overwrite or degrade a known terminal state (`Completed`, `Canceled`, `Terminated`). When reusing deterministic entity IDs across attempts, a successor attempt MUST strictly enforce an incremented temporal floor:
$$\text{incoming\_timestamp} \ge \text{prior\_timestamp} + \mathbb{I}(\text{prior is terminal})$$

**WHY**:
In asynchronous event-driven architectures, progress telemetry generated concurrently on worker threads often races against state transitions emitted on control channels. A worker emitting a 95% progress update at $t_1$ can have its message delivered over a channel after a control task commits $100\%$ `Completed` at $t_0$ ($t_1 > t_0$ in wall-clock time due to channel delays or preemption). Without a monotonic state-priority barrier, the late progress event revives the completed task into an active/incomplete state, corrupting user-facing status indicators, downstream database records, and pipeline automation.

**WHEN TO APPLY**:
Apply to any async CLI progress renderer, distributed job queue worker, streaming WebSocket UI reconciliation loop, or file transfer engine tracking concurrent chunk downloads.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum TransferUpdateKind {
    Progress,
    StateChange,
    Snapshot,
    Claim,
}

impl TransferUpdateKind {
    pub fn transition(from: Option<TransferState>, to: TransferState) -> Self {
        use TransferState::{Canceled, Failed, Paused, Queued, Running};
        match (from, to) {
            (Some(Queued | Paused | Failed), Running) => Self::Claim,
            (None, Paused | Canceled) => Self::Snapshot,
            _ => Self::StateChange,
        }
    }
}

pub fn is_stale_transfer_update(
    existing_ms: i64,
    existing_state: TransferState,
    incoming_ms: i64,
    incoming_state: TransferState,
    kind: TransferUpdateKind,
) -> bool {
    // 1. Clock regression check: older timestamps are unconditionally stale
    if existing_ms > incoming_ms {
        return true;
    }

    // 2. Terminal state immutability barrier
    if existing_state.is_terminal() && incoming_state != existing_state {
        return match kind {
            // A committed claim on a restart can legally revive a terminal ID to Running
            TransferUpdateKind::Claim => incoming_state != TransferState::Running,
            // A snapshot recovery must have a strictly newer timestamp to override
            TransferUpdateKind::Snapshot => existing_ms == incoming_ms,
            // Progress samples or plain StateChanges cannot revive a terminal state
            TransferUpdateKind::StateChange | TransferUpdateKind::Progress => true,
        };
    }

    // 3. Reject active progress samples when the entity is known to be idle/paused
    existing_ms == incoming_ms
        && kind == TransferUpdateKind::Progress
        && is_idle_task_state(existing_state)
        && incoming_state.is_active()
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Overwriting state purely based on timestamp comparison or naive assignment
pub fn record_progress_unsafe(task: &mut Task, incoming: ProgressUpdate) {
    // BUG: If incoming was delayed in an mpsc channel, incoming.timestamp can be >= task.updated_at
    // even though task was already marked 'Completed' by the main coordinator thread.
    // This turns a Completed task back into Running!
    if incoming.timestamp >= task.updated_at {
        task.state = incoming.state;
        task.bytes_done = incoming.bytes_done;
        task.updated_at = incoming.timestamp;
    }
}
```

**VERIFICATION METHOD**:
Property-based concurrency test sending an out-of-order sequence of interleaved `[Progress(50%), Completed(100%), Progress(50%)]` events to verify the terminal status is invariant:
```rust
#[test]
fn test_terminal_state_resists_late_progress_inversion() {
    let mut state = InlineProgressState::default();
    let id = TransferId::new();
    state.apply_event(EngineEvent::TaskAdded { task_id: id, total_bytes: 1000, .. }, false);
    state.apply_event(EngineEvent::TransferProgress(TaskProgressSnapshot { task_id: id, state: TransferState::Running, bytes_done: 500, updated_at_ms: 100, .. }), false);
    state.apply_event(EngineEvent::TaskStateChanged { task_id: id, from: Some(TransferState::Running), to: TransferState::Completed, at_ms: 200, .. }, false);
    // Simulate late progress update delivered at at_ms: 201
    state.apply_event(EngineEvent::TransferProgress(TaskProgressSnapshot { task_id: id, state: TransferState::Running, bytes_done: 500, updated_at_ms: 201, .. }), false);
    assert_eq!(state.tasks[&id].state, TransferState::Completed);
    assert_eq!(state.tasks[&id].bytes_done, 1000);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:14:28.335Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449268335",
    "title": "Monotonic Temporal State Barrier for Concurrent Event Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "73117abb881b45dc849b8d197eeb97eae3211ea4249ecccd61c51592ff72fd96"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:14:28.335Z"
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
  "auth_token": "724d3ad53d4a26a6d83705e8ce4f73055bcceb1e1bd62e48e82979f57cab4b27"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
