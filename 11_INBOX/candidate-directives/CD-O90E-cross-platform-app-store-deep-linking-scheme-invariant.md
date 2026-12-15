# Candidate Directive: [CD-O90E] Cross-Platform App Store Deep Linking Scheme Invariant

<!-- PROVENANCE_START
{
  "source_repository": "oblador/hush",
  "source_url": "https://github.com/oblador/hush",
  "source_version": "255cb1df",
  "license": "MIT",
  "timestamp": "2026-12-15T08:50:20.702Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oblador-hush",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oblador/hush](https://github.com/oblador/hush) (Revision: `255cb1df`).  
> **License**: MIT | **Timestamp**: `2026-12-15T08:50:20.702Z`  
> **Learning ID**: `learn-github-oblador-hush`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Unit testing with target environment assertions:
```swift
func test_storeURLConstruction() {
    let url = StoreURLFactory.makeStoreURL(appID: "1544743900", action: "write-review")
    #if os(macOS)
    XCTAssertEqual(url.scheme, "macappstore")
    #elseif targetEnvironment(simulator)
    XCTAssertEqual(url.scheme, "https")
    #else
    XCTAssertEqual(url.scheme, "itms-apps")
    #endif
    XCTAssertTrue(url.absoluteString.contains("id1544743900"))
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:50:20.702Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797324620702",
    "title": "Cross-Platform App Store Deep Linking Scheme Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oblador/hush",
    "source_uri": "https://github.com/oblador/hush",
    "source_version": "HEAD",
    "content_hash": "b29d62c2b8916516c9203e0a0aabfe0eb4b953e2da1f5e93de7cd2542a7402f4"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:50:20.702Z"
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
  "auth_token": "ff0f99dd99e8b8462dd62829c62459395d69531b1ff13cd96624b896194b0af2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
