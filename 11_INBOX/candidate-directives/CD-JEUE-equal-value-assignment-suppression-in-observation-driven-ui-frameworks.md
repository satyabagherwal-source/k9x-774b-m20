# Candidate Directive: [CD-JEUE] Equal-Value Assignment Suppression in Observation-Driven UI Frameworks

<!-- PROVENANCE_START
{
  "source_repository": "anymorph-ai/morph-code",
  "source_url": "https://github.com/anymorph-ai/morph-code",
  "source_version": "d7fefc57",
  "license": "MIT",
  "timestamp": "2026-12-16T08:34:15.398Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-anymorph-ai-morph-code",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [anymorph-ai/morph-code](https://github.com/anymorph-ai/morph-code) (Revision: `d7fefc57`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:34:15.398Z`  
> **Learning ID**: `learn-github-anymorph-ai-morph-code`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When updating state properties inside reactive observation systems (such as Swift's `@Observable`, Vue 3 `reactive`, or MobX), the mutation logic **MUST** compare incoming models against existing values before assignment (`assignIfChanged`) or perform pointer-equality buffer checks. The system **MUST NOT** reassign equal reference-value compounds or identical struct models to observable properties.

**WHY**:
Modern reactive observation engines intercept property setters at the macro/getter/setter level. Swift 6's `@Observable` macro flags a property as mutated on *every* setter invocation—even when assigning an identical struct value (`lhs == rhs`). If an application receives recurring polling updates, WebSocket frames, or server-sent state updates (SSE) that contain partially identical states (e.g., project lists, schedule maps, or metadata arrays), naive reassignment triggers broad invalidation across the entire view tree. This causes:
1. High CPU utilization (100% core saturation on continuous SSE syncs).
2. Continuous re-rendering of visible list cells and text fields.
3. Loss of input focus and broken interactive selection states.

**WHEN TO APPLY**:
All reactive architectures where central models receive frequent background sync snapshots, particularly in desktop/mobile workspaces receiving telemetry from autonomous background engines.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Swift 6 Architecture: Mutation Suppression via assignIfChanged and Buffer Identity
@MainActor
@Observable
public final class AgentWorkspaceState {
    public internal(set) var threads: [CodeThread] = []
    public internal(set) var projects: [CodeProject] = []
    
    /// Compares equatable values prior to assignment to avoid triggering
    /// SwiftUI Observation graph invalidation on identical values.
    func assignIfChanged<Value: Equatable>(_ keyPath: ReferenceWritableKeyPath<AgentWorkspaceState, Value>, _ value: Value) {
        if self[keyPath: keyPath] != value {
            self[keyPath: keyPath] = value
        }
    }
    
    /// Fast O(1) buffer address verification to short-circuit expensive O(N) array traversals
    private static func arraysShareBuffer<T>(_ lhs: [T], _ rhs: [T]) -> Bool {
        guard lhs.count == rhs.count else { return false }
        if lhs.isEmpty { return true }
        let lhsPtr = lhs.withUnsafeBufferPointer(\.baseAddress)
        let rhsPtr = rhs.withUnsafeBufferPointer(\.baseAddress)
        return lhsPtr != nil && lhsPtr == rhsPtr
    }
    
    func applySyncSnapshot(_ snapshot: StateSnapshot) {
        assignIfChanged(\.projects, snapshot.projects)
        
        // Short-circuit using buffer pointer identity
        if !Self.arraysShareBuffer(self.threads, snapshot.threads) {
            assignIfChanged(\.threads, snapshot.threads)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Direct blind assignment causing cascading UI re-renders
func applySyncSnapshotUnsafe(_ snapshot: StateSnapshot) {
    // BUG: Even if snapshot.threads is identical, @Observable flags a mutation
    // causing every View observing `threads` to re-execute body.
    self.threads = snapshot.threads
    self.projects = snapshot.projects
}
```

**VERIFICATION METHOD**:
Track observation invalidations with an automated mock subscriber:
```swift
func testObservationSuppressionOnIdenticalSnapshot() {
    let state = AgentWorkspaceState()
    state.threads = [CodeThread(id: "T1", title: "Refactor")]
    
    var invalidationCount = 0
    withObservationTracking {
        _ = state.threads
    } onChange: {
        invalidationCount += 1
    }
    
    // Applying identical state must not trigger onChange
    state.assignIfChanged(\.threads, [CodeThread(id: "T1", title: "Refactor")])
    XCTAssertEqual(invalidationCount, 0, "Observation triggered on identical value assignment!")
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
    "title": "Equal-Value Assignment Suppression in Observation-Driven UI Frameworks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anymorph-ai/morph-code",
    "source_uri": "https://github.com/anymorph-ai/morph-code",
    "source_version": "HEAD",
    "content_hash": "81c8530060d80ee9599d03486df68634be8b91f6c3fd1f62fa8cb7ddc2acb3e7"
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
  "auth_token": "a04588e90054e41dc48ed217d321606b4243de84bca0587348d4823f101058f9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
