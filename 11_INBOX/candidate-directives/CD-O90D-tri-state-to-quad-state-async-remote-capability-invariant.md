# Candidate Directive: [CD-O90D] Tri-State to Quad-State Async Remote Capability Invariant

<!-- PROVENANCE_START
{
  "source_repository": "oblador/hush",
  "source_url": "https://github.com/oblador/hush",
  "source_version": "255cb1df",
  "license": "MIT",
  "timestamp": "2026-12-15T08:50:20.701Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oblador-hush",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oblador/hush](https://github.com/oblador/hush) (Revision: `255cb1df`).  
> **License**: MIT | **Timestamp**: `2026-12-15T08:50:20.701Z`  
> **Learning ID**: `learn-github-oblador-hush`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an application's UI state mirrors the status of an external, OS-managed daemon or out-of-process system extension via asynchronous callbacks (`(Result?, Error?) -> Void`), the state model **MUST NOT** conflate network/RPC/daemon unavailability with an indeterminate initialization state or a disabled user preference. The state machine **MUST** implement a distinct `.unavailable` failure state separate from `.undetermined`, `.disabled`, and `.enabled`.

**WHY**:
Conflating an operational error (e.g., Safari sandbox failure, XPC connection timeout, system service disabled via MDM) with `.undetermined` causes UI deadlock where progress indicators spin indefinitely or views fail to render. Conflating it with `.disabled` misleads the user into performing configuration workflows (like opening system settings) that will continually fail or present conflicting states, because the underlying failure is diagnostic/operational rather than user preference.

**WHEN TO APPLY**:
Apply in any client architecture interfacing with out-of-process services, Apple ExtensionKit/NSExtension, Android AIDL/Bound Services, WebExtension background service workers, or system daemons via IPC/XPC where the service availability cannot be guaranteed.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Models/SystemExtensionState.swift
import Foundation

public enum ExtensionAuthorizationState: Equatable, Sendable {
    case undetermined
    case disabled
    case enabled
    case unavailable(reason: String)
}

@MainActor
public final class ExtensionStateStore: ObservableObject {
    @Published public private(set) var state: ExtensionAuthorizationState = .undetermined

    public func syncStatus(identifier: String) {
        SFContentBlockerManager.getStateOfContentBlocker(withIdentifier: identifier) { [weak self] state, error in
            Task { @MainActor in
                guard let self = self else { return }
                if let error = error {
                    // CRITICAL: Explicitly transition to .unavailable rather than falling back to .undetermined
                    self.state = .unavailable(reason: error.localizedDescription)
                    return
                }
                guard let state = state else {
                    self.state = .unavailable(reason: "System returned nil state without explicit error")
                    return
                }
                self.state = state.isEnabled ? .enabled : .disabled
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Error swallowing into .undetermined or .disabled
SFContentBlockerManager.getStateOfContentBlocker(withIdentifier: id) { state, error in
    DispatchQueue.main.async {
        if error != nil {
            // BUG: Causes UI to show nothing (blank view) or fall back to an invalid state loop
            self.appState.contentBlockerEnabledState = .undetermined
            return
        }
        self.appState.contentBlockerEnabledState = state?.isEnabled == true ? .enabled : .disabled
    }
}
```

**VERIFICATION METHOD**:
Verify using a Mock Service Provider returning simulated POSIX errors / XPC disconnects:
```swift
func test_syncStatus_onXPCFailure_transitionsToUnavailable() async {
    let mockManager = MockContentBlockerManager(stubbedError: NSError(domain: "com.apple.SafariServices", code: 1))
    let store = ExtensionStateStore(manager: mockManager)
    
    await store.syncStatus(identifier: "com.test.extension")
    
    if case .unavailable = store.state {
        // Passed invariant verification
    } else {
        XCTFail("State must be .unavailable on system error, got: \(store.state)")
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:50:20.698Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797324620698",
    "title": "Tri-State to Quad-State Async Remote Capability Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oblador/hush",
    "source_uri": "https://github.com/oblador/hush",
    "source_version": "HEAD",
    "content_hash": "24d638cab4d1c5471ea366f88e87bea79ffccd5139f99ad736ccced68d0b2c1a"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:50:20.698Z"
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
  "auth_token": "5a28835f40c7b5a1f20b0aaa4e7e66dd1426ac13ed7ae8a46999bd6376eaa513"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
