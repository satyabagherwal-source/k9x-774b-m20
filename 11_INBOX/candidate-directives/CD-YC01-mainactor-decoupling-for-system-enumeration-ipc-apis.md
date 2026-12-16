# Candidate Directive: [CD-YC01] MainActor Decoupling for System-Enumeration IPC APIs

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi-hermex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:17:51.756Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-uzairansaruzi-hermex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi-hermex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:17:51.756Z`  
> **Learning ID**: `LEARN-EVO-uzairansaruzi-hermex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:17:51.936Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797409071936",
    "title": "MainActor Decoupling for System-Enumeration IPC APIs",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "uzairansaruzi-hermex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "88b6bb6c458eb28124cafe66d4772f8cee5dabced6cf0f494fc745d2ebf680c6"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:17:51.937Z"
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
  "auth_token": "8384f9af3ea9a7af6fc90c0ad64717de13f91a752b5f83dc1da2b47dc2acc984"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
