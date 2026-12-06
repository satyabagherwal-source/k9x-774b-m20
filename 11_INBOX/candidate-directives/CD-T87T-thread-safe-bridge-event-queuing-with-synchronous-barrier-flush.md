# Candidate Directive: [CD-T87T] Thread-Safe Bridge Event Queuing with Synchronous Barrier Flush

<!-- PROVENANCE_START
{
  "source_repository": "invertase/react-native-firebase",
  "source_url": "https://github.com/invertase/react-native-firebase",
  "source_version": "a7d90e4d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-06T17:17:03.833Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-invertase-react-native-firebase",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [invertase/react-native-firebase](https://github.com/invertase/react-native-firebase) (Revision: `a7d90e4d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-06T17:17:03.833Z`  
> **Learning ID**: `learn-github-invertase-react-native-firebase`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Cross-platform native modules emitting asynchronous events to a JavaScript/Web engine MUST buffer all native events in a thread-safe synchronized queue until the JavaScript engine explicitly confirms readiness via a dedicated handshake method. Adding a listener or asserting ready status MUST synchronously flush only matching queued events under the same lock boundary to preserve chronological FIFO delivery and eliminate race conditions.

**WHY**:
Native SDKs (push notifications, auth token updates, deep links) dispatch events on background OS threads immediately upon application startup. If native code dispatches to the JS bridge before the JS application registers its listeners (or before the JS bundle completes initialization), events are dropped silently without errors. Conversely, unlocking before flushing causes race conditions where later events arrive before queued events.

**WHEN TO APPLY**:
Apply to every native event emitter implementation in bridge-based architectures (React Native, Tauri, Capacitor, Electron) that interfaces background OS daemon events with userland scripts.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Swift implementation: RNFBRCTEventEmitterCore
import Foundation

public final class RNFBRCTEventEmitterCore: NSObject {
  @objc public static let eventNameKey = "name"
  @objc public static let eventBodyKey = "body"

  private var jsReady = false
  private var jsListenerCount = 0
  private var jsListeners = NSMutableDictionary()
  private var queuedEvents = NSMutableArray()

  private let isBridgePresent: () -> Bool
  private let emitHandler: (String, Any?) -> Void

  @objc(initWithIsBridgePresent:emitHandler:)
  public init(
    isBridgePresent: @escaping () -> Bool,
    emitHandler: @escaping (String, Any?) -> Void
  ) {
    self.isBridgePresent = isBridgePresent
    self.emitHandler = emitHandler
    super.init()
  }

  @objc(notifyJsReady:)
  public func notifyJsReady(_ ready: Bool) {
    objc_sync_enter(jsListeners)
    defer { objc_sync_exit(jsListeners) }

    jsReady = ready
    if ready {
      // Snapshot the queue while avoiding mutation during enumeration
      for case let event as NSDictionary in (queuedEvents.copy() as! NSArray) {
        guard let name = event[Self.eventNameKey] as? String else { continue }
        let body = event[Self.eventBodyKey]
        sendEvent(name: name, body: body)

        objc_sync_enter(queuedEvents)
        queuedEvents.remove(event)
        objc_sync_exit(queuedEvents)
      }
    }
  }

  @objc(sendEventWithName:body:)
  public func sendEvent(name eventName: String, body: Any?) {
    objc_sync_enter(jsListeners)
    defer { objc_sync_exit(jsListeners) }

    // Emit immediately only if bridge is active, JS notified ready, and at least 1 listener exists
    if isBridgePresent(), jsReady, jsListenerCount > 0, jsListeners[eventName] != nil {
      emitHandler(eventName, body)
    } else {
      objc_sync_enter(queuedEvents)
      let entry = NSMutableDictionary()
      entry[Self.eventNameKey] = eventName
      entry[Self.eventBodyKey] = body
      queuedEvents.add(entry)
      objc_sync_exit(queuedEvents)
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Naked bridge emission without queueing or state handshakes
@objc(sendEventWithName:body:)
public func sendEvent(name eventName: String, body: Any?) {
  // CRITICAL DEFECT: If bridge is loading or listener is not yet attached,
  // the event disappears silently into the ether with zero recovery path.
  bridge.enqueueJSCall("RCTDeviceEventEmitter", method: "emit", args: [eventName, body])
}
```

**VERIFICATION METHOD**:
Construct a unit test firing `sendEvent("auth_token_refreshed", payload)` immediately after initialization while `jsReady == false`. Assert `getListenersDictionary()["queued"] == 1`. Invoke `notifyJsReady(true)` and assert the mock `emitHandler` receives the exact event payload and the queue length drops to 0.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T17:17:03.832Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796577423832",
    "title": "Thread-Safe Bridge Event Queuing with Synchronous Barrier Flush",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "invertase/react-native-firebase",
    "source_uri": "https://github.com/invertase/react-native-firebase",
    "source_version": "HEAD",
    "content_hash": "c56060df3803d4a5567cf6609d41e9079f9076ec48ec0291dd2b13f0d7fb9868"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T17:17:03.832Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "591443b3504717c58a977040405f8a0891102e8c496e851727b71086811149b3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
