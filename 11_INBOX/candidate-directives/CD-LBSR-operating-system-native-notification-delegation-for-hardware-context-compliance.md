# Candidate Directive: [CD-LBSR] Operating-System Native Notification Delegation for Hardware & Context Compliance

<!-- PROVENANCE_START
{
  "source_repository": "anymorph-ai-morph-code-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:44.608Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-anymorph-ai-morph-code-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anymorph-ai-morph-code-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:44.608Z`  
> **Learning ID**: `LEARN-EVO-anymorph-ai-morph-code-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching local notifications from a desktop application, the system **MUST** delegate alert delivery and sound reproduction entirely to the operating system's platform notification manager (e.g., `UNUserNotificationCenter` with `content.sound = .default`). The system **MUST NOT** invoke low-level audio APIs (such as macOS `NSSound.play()`, Windows `PlaySound`, or Linux `libcanberra`) directly from user-space code to signal notification delivery.

**WHY**:
Invoking audio APIs (`NSSound.play()`) bypasses the OS-level notification subsystem entirely. This causes serious user-experience and safety violations:
1. **Focus & Do Not Disturb Bypass**: The sound will play aloud even if the user has activated macOS Focus Mode / Do Not Disturb.
2. **Audio Routing Violations**: Low-level audio APIs output sound through default system audio paths or external Bluetooth headsets instead of honoring the system's specialized "Play sound effects through" routing preferences.
3. **Alert Volume Independence**: Bypasses the user's specific alert volume slider in System Settings.
4. **Application Foreground Sound Contamination**: Playing audio concurrently when the app is active leads to sound doubling if the notification center also displays a banner.

**WHEN TO APPLY**:
All native desktop agent clients that alert developers about completed tasks, approval requests, failed turns, or tool executions.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Swift 6 Architecture: Platform Notification Delegation
import UserNotifications

public enum NotificationPolicy {
    public struct ForegroundPresentation: Equatable, Sendable {
        public let banner: Bool
        public let list: Bool
        public let sound: Bool
    }
    
    public static func usesDefaultSystemSound(soundEnabled: Bool) -> Bool {
        soundEnabled
    }
    
    public static func foregroundPresentation(hasSound: Bool) -> ForegroundPresentation {
        ForegroundPresentation(banner: true, list: true, sound: hasSound)
    }
}

final class AppNotificationManager: NSObject, UNUserNotificationCenterDelegate {
    func deliverEvent(title: String, body: String, soundEnabled: Bool) {
        let content = UNMutableNotificationContent()
        content.title = title
        content.body = body
        // Delegate sound playback directly to OS Notification Center
        content.sound = NotificationPolicy.usesDefaultSystemSound(soundEnabled: soundEnabled) ? .default : nil
        
        let request = UNNotificationRequest(
            identifier: UUID().uuidString,
            content: content,
            trigger: nil // Deliver immediately
        )
        UNUserNotificationCenter.current().add(request)
    }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:44.763Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410144763",
    "title": "Operating-System Native Notification Delegation for Hardware & Context Compliance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anymorph-ai-morph-code-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "75547fa89e2ff6561c29dbc83c5440d79f77321bcb1c03a3b8363dc664b6d819"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:44.763Z"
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
  "auth_token": "64f1167fffd3a8308bb355f6c1120814fad1a5453a91ee7842f9b2994c1f55ce"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
