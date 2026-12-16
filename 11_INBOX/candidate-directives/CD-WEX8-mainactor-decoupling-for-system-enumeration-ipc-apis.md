# Candidate Directive: [CD-WEX8] MainActor Decoupling for System-Enumeration IPC APIs

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi/hermex",
  "source_url": "https://github.com/uzairansaruzi/hermex",
  "source_version": "bfe7fe41",
  "license": "MIT",
  "timestamp": "2026-12-16T08:16:22.412Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-uzairansaruzi-hermex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex) (Revision: `bfe7fe41`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:16:22.412Z`  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Code running on `@MainActor` MUST NOT synchronously query OS-level daemon-backed enumeration properties (such as iOS `Activity<T>.activities`, `HKHealthStore`, or system keychain queries) within user interaction loops or state transition branches. All system enumerations MUST be dispatched across concurrent executor boundaries (`@concurrent` / detached task) while retaining ownership checks after resumption.

**WHY**:
System services communicate via synchronous IPC over Mach ports or XPC. When system services (`activityservicesd`, `securityd`) experience lock contention, synchronous property getters freeze the main thread for multi-second periods, causing frame drops, deadlocks, and Watchdog terminations (`0x8badf00d`). Furthermore, if a view transition triggers a synchronous enumeration while a dismissal or network task is completing, the run loop stalls completely.

**WHEN TO APPLY**:
Any native desktop or mobile runtime querying OS-managed system collections (ActivityKit, CoreBluetooth peripheral tables, Keychain item lists, or AVCaptureDevice enumerations).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
@MainActor
final class SystemResourceManager {
    private let resourceSource: @Sendable () -> [SystemResource]
    private var inFlightLookupTask: Task<Void, Never>?
    private var activeOwnerID: String?

    init(resourceSource: @escaping @Sendable () -> [SystemResource] = { SystemResource.all }) {
        self.resourceSource = resourceSource
    }

    // Isolate execution to concurrent executor without locking MainActor
    @concurrent private func fetchResourcesConcurrently() async -> sending [SystemResource] {
        return resourceSource()
    }

    func transition(ownerID: String) {
        self.activeOwnerID = ownerID
        
        // Cancel superseded work
        inFlightLookupTask?.cancel()
        
        inFlightLookupTask = Task { [weak self] in
            // Execute blocking enumeration off the main thread
            let resources = await self?.fetchResourcesConcurrently() ?? []
            
            // Re-verify ownership invariant after suspension
            guard let self, !Task.isCancelled, self.activeOwnerID == ownerID else {
                // Perform detached cleanup of displaced resources if superseded
                await self?.cleanupDisplacedResources(resources, expectedOwner: ownerID)
                return
            }
            
            self.applyResources(resources)
        }
    }

    private func cleanupDisplacedResources(_ resources: [SystemResource], expectedOwner: String) async {
        // Safe orphan cleanup logic
    }

    private func applyResources(_ resources: [SystemResource]) {
        // Update local state bound to UI
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Direct synchronous access on @MainActor
@MainActor
final class BadResourceManager {
    func updateState() {
        // Direct property call blocks MainActor run loop via synchronous Mach IPC!
        let activeList = SystemResource.all // <-- STALLS MAIN THREAD FOR SECONDS
        for item in activeList {
            item.synchronize()
        }
    }
}
```

**VERIFICATION METHOD**:
Implement a unit regression test injecting an artificial multi-second sleep into the injected `resourceSource` closure. Execute concurrent state mutations on the main thread and verify that the main actor remains responsive:
```swift
func testResourceEnumerationDoesNotBlockMainActor() async {
    let reading = XCTestExpectation(description: "Reading started")
    let blockSemaphore = DispatchGroup()
    blockSemaphore.enter()

    let manager = SystemResourceManager(resourceSource: {
        reading.fulfill()
        _ = blockSemaphore.wait(timeout: .now() + 10)
        return []
    })

    manager.transition(ownerID: "test-run")
    await fulfillment(of: [reading], timeout: 2.0)
    
    // Main actor must execute synchronously without being blocked by resourceSource
    let mainActorDidExecute = XCTestExpectation(description: "MainActor responsive")
    Task { @MainActor in
        mainActorDidExecute.fulfill()
    }
    await fulfillment(of: [mainActorDidExecute], timeout: 0.1)
    blockSemaphore.leave()
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:22.410Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797408982410",
    "title": "MainActor Decoupling for System-Enumeration IPC APIs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi/hermex",
    "source_uri": "https://github.com/uzairansaruzi/hermex",
    "source_version": "HEAD",
    "content_hash": "eaf28ac695c3b2ba877ac4be97f2cfb132b5c082bef5ffc469b060831764356c"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:22.410Z"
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
  "auth_token": "779f6fdc382125c99404f66bfdad9329abec5ac1d2b89e5d27ca89113af52fd0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
