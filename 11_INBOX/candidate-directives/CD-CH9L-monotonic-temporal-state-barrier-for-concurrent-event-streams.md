# Candidate Directive: [CD-CH9L] Monotonic Temporal State Barrier for Concurrent Event Streams

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:16:54.023Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:16:54.023Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:16:54.245Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798449414244",
    "title": "Monotonic Temporal State Barrier for Concurrent Event Streams",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fbb9e99455dcae52217e90300f18902388ca564a63a19c499ebb3a1adce78ec3"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:16:54.245Z"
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
  "auth_token": "5a3d3a4a935c636ae5fb74ac98b20fcc5f09b9d1d8fd8840142a25cbfb2f5737"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
