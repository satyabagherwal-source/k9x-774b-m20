# Candidate Directive: [CD-JEUF] Operating-System Native Notification Delegation for Hardware & Context Compliance

<!-- PROVENANCE_START
{
  "source_repository": "anymorph-ai/morph-code",
  "source_url": "https://github.com/anymorph-ai/morph-code",
  "source_version": "d7fefc57",
  "license": "MIT",
  "timestamp": "2026-12-16T08:34:15.399Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-anymorph-ai-morph-code",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anymorph-ai/morph-code](https://github.com/anymorph-ai/morph-code) (Revision: `d7fefc57`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:34:15.399Z`  
> **Learning ID**: `learn-github-anymorph-ai-morph-code`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    
    // Delegate controls foreground presentation behavior
    nonisolated func userNotificationCenter(
        _ center: UNUserNotificationCenter,
        willPresent notification: UNNotification
    ) async -> UNNotificationPresentationOptions {
        let policy = NotificationPolicy.foregroundPresentation(
            hasSound: notification.request.content.sound != nil
        )
        var options: UNNotificationPresentationOptions = []
        if policy.banner { options.insert(.banner) }
        if policy.list { options.insert(.list) }
        if policy.sound { options.insert(.sound) }
        return options
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Direct invocation of low-level audio APIs for notifications
func deliverEventBad(title: String, body: String, soundEnabled: Bool) {
    if soundEnabled {
        // FATAL FLAW: Ignores OS Focus Mode, DND, Alert Volume, and Audio Device routing!
        NSSound(named: NSSound.Name("Glass"))?.play()
    }
    let content = UNMutableNotificationContent()
    content.sound = nil // Sound was played directly above
    UNUserNotificationCenter.current().add(UNNotificationRequest(identifier: "id", content: content, trigger: nil))
}
```

**VERIFICATION METHOD**:
Unit testing notification presentation policies without requiring hardware audio runs:
```swift
func testNotificationDelegationPolicy() {
    XCTAssertTrue(NotificationPolicy.usesDefaultSystemSound(soundEnabled: true))
    XCTAssertFalse(NotificationPolicy.usesDefaultSystemSound(soundEnabled: false))
    
    let foregroundWithOptions = NotificationPolicy.foregroundPresentation(hasSound: true)
    XCTAssertEqual(foregroundWithOptions, .init(banner: true, list: true, sound: true))
    
    let foregroundSilent = NotificationPolicy.foregroundPresentation(hasSound: false)
    XCTAssertEqual(foregroundSilent, .init(banner: true, list: true, sound: false))
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:34:15.398Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410055398",
    "title": "Operating-System Native Notification Delegation for Hardware & Context Compliance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anymorph-ai/morph-code",
    "source_uri": "https://github.com/anymorph-ai/morph-code",
    "source_version": "HEAD",
    "content_hash": "b0011dbdc75df4b61011dd3b129a50202100c2ed9d24d1a386e1aa4e9fbce65e"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:34:15.398Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ed35b6e02fdaf2fd0f15a49ab8bb9fdc784275d56617cf7be60f561952a14b6a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
