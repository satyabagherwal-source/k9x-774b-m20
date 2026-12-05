# Candidate Directive: [CD-YWDE] Identity-Coupled ActivityKit Push Registration Eviction

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi-hermex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:13:55.513Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-uzairansaruzi-hermex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi-hermex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:13:55.513Z`  
> **Learning ID**: `LEARN-EVO-uzairansaruzi-hermex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an iOS application tracks ephemeral background tasks via ActivityKit and APNs push channels, the client MUST register push identities with a unique session-turn tuple and MUST explicitly release (`forget`) the push identity when the turn completes without an active OS-managed `Activity<Attributes>` instance. 

**WHY**:
If a user runs an agent turn with Live Activities disabled at the OS level or if the system rejects activity creation, the internal dictionary mapping push session IDs to attributes remains populated. On subsequent turns, the client sends outdated or mismatched push keys to the agent push relay, causing remote wakeups to route to dead session contexts or leak notifications across distinct chat lineages.

**WHEN TO APPLY**:
Any iOS client integrating ActivityKit push tokens (`Activity<Attributes>.pushTokenUpdates`) and background push notification keys mapped across sequential tasks.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Derived from HermesMobile/LiveActivities/AgentLiveActivityManager.swift
final class LiveActivityPushOrchestrator {
    private var activity: Activity<AgentRunActivityAttributes>?
    private var drivenPushIdentity: LiveActivityPushKeys.Identity?
    private let pushKeys: LiveActivityPushKeys
    
    func endSession(status: TurnStatus) {
        let endingActivity = activity
        self.activity = nil
        
        // Invariant: If no OS activity was active, release the push key immediately.
        // If an OS activity was active, release occurs post dismissal acknowledgment.
        if endingActivity == nil {
            releasePushKey(drivenPushIdentity)
        }
        
        Task { [weak self, endingActivity] in
            await self?.terminateOSActivity(endingActivity)
        }
    }
    
    private func releasePushKey(_ identity: LiveActivityPushKeys.Identity?) {
        guard let identity else { return }
        // Verify identity is not owned by another concurrent live OS activity
        let isClaimedByActiveOSActivity = Activity<AgentRunActivityAttributes>.activities.contains {
            $0.activityState != .ended && $0.activityState != .dismissed &&
            LiveActivityPushKeys.Identity(of: $0.attributes) == identity
        }
        guard !isClaimedByActiveOSActivity else { return }
        pushKeys.forget(identity)
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Forgetting push keys only inside OS Activity completion handlers
func endSession() {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:55.681Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458435681",
    "title": "Identity-Coupled ActivityKit Push Registration Eviction",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi-hermex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "80377b041793838c17ce52115c8dc59850d98a0a5e9516f69c53f16b0a4d2d72"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:55.681Z"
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
  "auth_token": "767d05651a3cb7c571104798aa71314577290cc18f1d2639432c20e921312bfe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
