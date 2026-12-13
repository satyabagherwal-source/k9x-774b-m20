# Candidate Directive: [CD-UISP] Guarded Asynchronous Wake-Up Invariant for Mailboxless Sinks

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:47:51.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:47:51.970Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an asynchronous monitor or background actor needs to wake an idle coordinator that lacks an incoming mailbox, the wake trigger MUST pass an exhaustive, multi-variable gate checking: (1) host thread ownership, (2) turn cancellation status, (3) pending user/external work queues, and (4) active turn acquisition locks BEFORE synthesizing a resumption turn. If admitted, the handoff payload MUST contain solely the monitor sequence/metadata, and MUST NOT inline raw worker evidence bodies into the prompt context.

**WHY**:
Allowing an asynchronous background monitor to resume a root session blindly leads to: (a) waking a coordinator while a user is actively steering or submitting a message, creating lock contention or race conditions; (b) waking a coordinator on an unmonitored or cancelled session; (c) duplicating conversational context by injecting large worker logs directly into the coordinator prompt instead of indexing them through a persistent blackboard (`FleetBoardPost`), exhausting context windows and token budgets.

**WHEN TO APPLY**:
Apply in multi-agent orchestrators, reactive control loops, long-polling background monitors, and supervisory watchdog threads.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct CoordinatorTurnAdviser {
    active_thread_id: Option<String>,
    turn_active: bool,
    pending_queue_len: usize,
    cancelled: bool,
    fleet_coordination_enabled: bool,
}

impl CoordinatorTurnAdviser {
    #[must_use]
    pub fn can_admit_monitor_nudge(&self, target_session: &str, current_session: &str) -> bool {
        // 1. Session alignment guard
        if target_session != current_session {
            return false;
        }
        // 2. Cancellation and external thread management guards
        if self.cancelled || self.active_thread_id.is_some() {
            return false;
        }
        // 3. Busy and contention guards
        if self.turn_active || self.pending_queue_len > 0 {
            return false;
        }
        // 4. Autonomous mode validation
        self.fleet_coordination_enabled
    }
}

// In the engine turn dispatch:
pub async fn deliver_fleet_stall(&mut self, post: FleetBoardPost) {
    if !self.coordinator_busy() && self.adviser.can_admit_monitor_nudge(&post.session_id, &self.session.id) {
        // Synthesize minimal metadata token; worker evidence stays on the shared board
        let marker = format!("Fleet monitor #{}", post.seq);
        self.resume_idle_coordinator_with_handoff(marker, UserInputProvenance::SubAgentHandoff).await;
    }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:47:52.104Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797155272104",
    "title": "Guarded Asynchronous Wake-Up Invariant for Mailboxless Sinks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hmbown-codewhale-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "12dcdd41822bb9f4edeca6f2cd81c728d0633e14db685bb1855e92021dac0a07"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:47:52.105Z"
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
  "auth_token": "7e7f97ce721e0dd9647a1820a8ea31b01fd1f21bee73febe847143fb85a32f86"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
