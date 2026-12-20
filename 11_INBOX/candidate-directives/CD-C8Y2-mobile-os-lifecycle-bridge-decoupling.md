# Candidate Directive: [CD-C8Y2] Mobile OS Lifecycle Bridge Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "berty-berty-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:07:22.243Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-berty-berty-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [berty-berty-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:07:22.243Z`  
> **Learning ID**: `LEARN-EVO-berty-berty-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When bridging managed language environments (JavaScript, Dart, Kotlin, Swift) to an embedded native or foreign runtime (Go via GoMobile, Rust via FFI, C++), the native bridge **MUST NEVER** execute lifecycle state transitions or blocking runtime coordination synchronously on the OS main thread or directly inside OS delegate callbacks. Any state synchronization call **MUST** be offloaded to an ordered, serial background dispatch queue wrapped within an OS-level background task execution assertion (`beginBackgroundTaskWithName` / `WakeLock`).

**WHY**:
Mobile operating systems (particularly iOS `SpringBoard` and Android `ActivityManager`) enforce hard watchdog limits ($\sim 5\text{ s}$ on iOS, $5\text{ s}$ ANR on Android) on main thread execution during backgrounding, foregrounding, and termination. Foreign runtimes executing runtime spin-downs, channel draining, socket tear-downs, or database flushes easily exceed this limit, leading to kernel termination (`0x8badf00d` crash on iOS). Accessing `UIApplication.shared.applicationState` off-main also crashes if not explicitly dispatched or guarded by main thread verification checks.

**WHEN TO APPLY**:
All mobile cross-platform bridges (React Native, Flutter, Expo, NativeScript) orchestrating embedded systems languages (Go, Rust, C++) through FFI/JNI/GoMobile.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation
import UIKit
import BackgroundTasks

public final class ThreadSafeLifecycleCoordinator: NSObject {
    public static let shared = ThreadSafeLifecycleCoordinator()
    
    // Dedicated serial queue preserves execution order of state transitions
    private let stateQueue = DispatchQueue(label: "tech.system.lifecycle.serial", qos: .userInitiated)
    private var foreignBridgeHandler: ForeignRuntimeHandlerProtocol?

    public func registerHandler(_ handler: ForeignRuntimeHandlerProtocol) {
        self.foreignBridgeHandler = handler
    }

    // Invariant: Main-thread-safe state read
    public func fetchCurrentPlatformState() -> Int32 {
        if Thread.isMainThread {
            return UIApplication.shared.applicationState.toBridgeEnum()
        }
        var state: Int32 = 0
        DispatchQueue.main.sync {
            state = UIApplication.shared.applicationState.toBridgeEnum()
        }
        return state
    }

    // Invariant: Wrap blocking FFI calls in background execution assertion
    public func transitionState(to newState: UIApplication.State) {
        var bgTaskID: UIBackgroundTaskIdentifier = .invalid
        bgTaskID = UIApplication.shared.beginBackgroundTask(withName: "tech.system.lifecycle.transition") {
            if bgTaskID != .invalid {
                UIApplication.shared.endBackgroundTask(bgTaskID)
                bgTaskID = .invalid
            }
        }

        self.stateQueue.async { [weak self] in

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:07:22.439Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754042439",
    "title": "Mobile OS Lifecycle Bridge Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "berty-berty-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "281fee5ed5cfcc0fda8121bfcff5b8f750324a2d1896725e3f2414d028678e8d"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:07:22.439Z"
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
  "auth_token": "57baa6fc570bb69fe104e5b5fdc7f4abfae9457749229559f163cef56780a6d5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
