# Candidate Directive: [CD-ODL8] Cross-Platform App Store Deep Linking Scheme Invariant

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When constructing universal deep links to Apple App Store endpoints (e.g., for reviews, product pages, or write-action intents), client applications targeting unified multi-platform codebases (iOS, iPadOS, macOS, Simulator) **MUST NOT** hardcode a single URL scheme (such as `https:` or `itms-apps:`). The URL factory **MUST** compile-time or runtime multiplex the URI scheme between `macappstore:` (macOS AppKit/Catalyst), `https:` (Simulator environments lacking StoreKit/AppStore binaries), and `itms-apps:` (physical iOS hardware).

**WHY**:
Invoking `itms-apps://` on macOS fails to open the Mac App Store or produces an unhandled URI error. Invoking `itms-apps:` or `macappstore:` inside an iOS Simulator causes `UIApplication.shared.open()` to fail silently or crash because simulator runtimes do not bundle the native App Store application target. Fallback to `https://` on simulators ensures browser routing without dead clicks.

**WHEN TO APPLY**:
Every multi-platform Swift/SwiftUI application targeting macOS and iOS that contains review prompts, subscription management links, or developer attribution shortcuts.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Shared/Utilities/StoreURLFactory.swift
import Foundation

public struct StoreURLFactory {
    public static func makeStoreURL(appID: String, action: String? = nil) -> URL {
        #if os(macOS)
        let scheme = "macappstore:"
        #elseif targetEnvironment(simulator)
        let scheme = "https:"
        #else
        let scheme = "itms-apps:"
        #endif

        var components = URLComponents()
        components.scheme = scheme.replacingOccurrences(of: ":", with: "")
        components.host = "apps.apple.com"
        components.path = "/app/id\(appID)"
        
        if let action = action, !action.isEmpty {
            components.queryItems = [URLQueryItem(name: "action", value: action)]
        }

        guard let url = components.url else {
            fatalError("Invariant violated: Failed to construct valid App Store URL for appID: \(appID)")
        }
        return url
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Static URL string with iOS-specific protocol scheme
let reviewURL = URL(string: "itms-apps://apps.apple.com/app/id1544743900?action=write-review")!
// Crashes or dead-clicks on macOS and iOS Simulators!
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:50:26.635Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797324626635",
    "title": "Cross-Platform App Store Deep Linking Scheme Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oblador-hush-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "674a779c49065a85db0f6fe153d6a8a11a9763b38fb6d451eeceb6ddd3d6ca51"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:50:26.635Z"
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
  "auth_token": "fbb7d7865173f4f20b12c24059e851a14086542d120da4430c1aee83c21933eb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
