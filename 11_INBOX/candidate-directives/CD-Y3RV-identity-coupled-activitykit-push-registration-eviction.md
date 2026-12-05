# Candidate Directive: [CD-Y3RV] Identity-Coupled ActivityKit Push Registration Eviction

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi/hermex",
  "source_url": "https://github.com/uzairansaruzi/hermex",
  "source_version": "c6ffcabd",
  "license": "MIT",
  "timestamp": "2026-12-05T08:13:18.619Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-uzairansaruzi-hermex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex) (Revision: `c6ffcabd`).  
> **License**: MIT | **Timestamp**: `2026-12-05T08:13:18.619Z`  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    if let activity = self.activity {
        Task {
            await activity.end(nil, dismissalPolicy: .immediate)
            pushKeys.forget(identity)
        }
    }
    self.activity = nil
    // VIOLATION: If self.activity was nil (user disabled Live Activities), 
    // the push key is NEVER evicted from UserDefaults/Keychain, corrupting future turns.
}
```

**VERIFICATION METHOD**:
Simulate an agent turn with ActivityKit permissions denied. Execute `startSession()`, mutate push session keys via `movePushSession()`, call `endSession()`, and assert via `UserDefaults` inspection that `pushKeys.pushTarget(for:)` returns `nil`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:13:18.619Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796458398619",
    "title": "Identity-Coupled ActivityKit Push Registration Eviction",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi/hermex",
    "source_uri": "https://github.com/uzairansaruzi/hermex",
    "source_version": "HEAD",
    "content_hash": "daa2bcc2fe193df53ae42c1dbb21bb166e368faece571c25195b40a0421e90ad"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:13:18.619Z"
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
  "auth_token": "cec3821131652c97b7effc71b22d8d2e51fb370e440e624542d4035e4e705f7f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
