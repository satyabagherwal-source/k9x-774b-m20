# Candidate Directive: [CD-LBSR] Equal-Value Assignment Suppression in Observation-Driven UI Frameworks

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:44.762Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410144762",
    "title": "Equal-Value Assignment Suppression in Observation-Driven UI Frameworks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "anymorph-ai-morph-code-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c90534ea8dde30539521f1e513737e1848523a14e285ba85c74f6aff4e3b47de"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:44.762Z"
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
  "auth_token": "278c4e1dc90cea85ab25855bd137205895049213d6d68f081495bb7edc43b0f5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
