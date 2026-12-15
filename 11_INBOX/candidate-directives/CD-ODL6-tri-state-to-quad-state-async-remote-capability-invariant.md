# Candidate Directive: [CD-ODL6] Tri-State to Quad-State Async Remote Capability Invariant

<!-- PROVENANCE_START
{
  "source_repository": "oblador-hush-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:50:26.430Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-oblador-hush-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oblador-hush-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:50:26.430Z`  
> **Learning ID**: `LEARN-EVO-oblador-hush-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:50:26.623Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797324626622",
    "title": "Tri-State to Quad-State Async Remote Capability Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oblador-hush-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e56a7fbd9dbf209f097bd5c66554c577b0e5a2a1b4637aa82d010d0e8c3d4d54"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:50:26.624Z"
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
  "auth_token": "15223b46f10ed6da27d70e1b63241d3d35698bf861ff637163544b91cc190387"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
