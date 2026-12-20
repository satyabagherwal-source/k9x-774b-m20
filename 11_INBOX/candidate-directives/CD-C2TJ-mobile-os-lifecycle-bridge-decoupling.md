# Candidate Directive: [CD-C2TJ] Mobile OS Lifecycle Bridge Decoupling

<!-- PROVENANCE_START
{
  "source_repository": "berty/berty",
  "source_url": "https://github.com/berty/berty",
  "source_version": "86cccc9d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-20T08:07:14.503Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-berty-berty",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [berty/berty](https://github.com/berty/berty) (Revision: `86cccc9d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-20T08:07:14.503Z`  
> **Learning ID**: `learn-github-berty-berty`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            guard let self = self else { return }
            defer {
                if bgTaskID != .invalid {
                    UIApplication.shared.endBackgroundTask(bgTaskID)
                    bgTaskID = .invalid
                }
            }
            // Blocking foreign call executed safely off-main with granted 30s execution window
            self.foreignBridgeHandler?.handleStateChange(newState.toBridgeEnum())
        }
    }
}

extension UIApplication.State {
    func toBridgeEnum() -> Int32 {
        switch self {
        case .active: return 1
        case .inactive: return 2
        case .background: return 3
        @unknown default: return 0
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Direct invocation inside AppDelegate or ViewController lifecycle
func applicationDidEnterBackground(_ application: UIApplication) {
    // VIOLATION: Calling blocking foreign Go/Rust runtime directly on the Main Thread.
    // If the foreign engine takes >5s to write WAL, flush sockets, or pause DHT,
    // iOS terminates the app with watchdog crash code 0x8badf00d!
    ForeignBridge.shared().updateState(UIApplication.shared.applicationState.rawValue)
}
```

**VERIFICATION METHOD**:
Run an automated XCTest asserting that `transitionState` executes asynchronously:
```swift
func testLifecycleTransitionDoesNotBlockMainThread() {
    let exp = expectation(description: "State transition completes off-main")
    let start = DispatchTime.now()
    ThreadSafeLifecycleCoordinator.shared.transitionState(to: .background)
    let elapsed = DispatchTime.now().uptimeNanoseconds - start.uptimeNanoseconds
    // Main thread execution time must be near-instant (< 5 milliseconds)
    XCTAssertTrue(elapsed < 5_000_000, "Main thread blocked by lifecycle transition!")
    exp.fulfill()
    wait(for: [exp], timeout: 1.0)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:07:14.500Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754034500",
    "title": "Mobile OS Lifecycle Bridge Decoupling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "berty/berty",
    "source_uri": "https://github.com/berty/berty",
    "source_version": "HEAD",
    "content_hash": "e4b4de2690c64912cb317022d176370516994340aca4c8b0ffd229c67a6c9502"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:07:14.500Z"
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
  "auth_token": "366cf1e466e2d944bfbf559acd4fd8b70be389166803307597c06da453c444c4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
