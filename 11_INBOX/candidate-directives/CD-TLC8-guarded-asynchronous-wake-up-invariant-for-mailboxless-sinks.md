# Candidate Directive: [CD-TLC8] Guarded Asynchronous Wake-Up Invariant for Mailboxless Sinks

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/Hmbown/Codewhale",
  "source_version": "5ebe5dbf",
  "license": "MIT",
  "timestamp": "2026-12-13T09:47:08.744Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/Hmbown/Codewhale) (Revision: `5ebe5dbf`).  
> **License**: MIT | **Timestamp**: `2026-12-13T09:47:08.744Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Bare nudge dispatch blindly waking the engine
pub async fn deliver_fleet_stall_broken(&mut self, post: FleetBoardPost) {
    // BUG: Inlines entire raw worker payload into model prompt, blowing up context budget
    let prompt = format!("Worker stalled! Evidence: {}", post.raw_worker_trace);
    // BUG: Does not check if user already cancelled or if a human message is queued in pending
    self.start_turn(prompt).await; 
}
```

**VERIFICATION METHOD**:
Integration test injecting a stall post across 6 distinct states: (1) active thread present, (2) session mismatch, (3) pending queue populated, (4) cancellation token tripped, (5) coordination disabled, and (6) legitimate idle. Assert `model.call_count() == 0` for states 1–5, and exactly `1` for state 6.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:47:08.744Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797155228744",
    "title": "Guarded Asynchronous Wake-Up Invariant for Mailboxless Sinks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/Hmbown/Codewhale",
    "source_version": "HEAD",
    "content_hash": "ac20d875ac00454d9ce958f330763a4a41ebed5f0add621155a3f8634225cc4c"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:47:08.744Z"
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
  "auth_token": "92c03f3aa1b2e89ad2102299b438f48905b646bb47bdb0043a424d524b74ea19"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
