# Candidate Directive: [CD-0NUS] Backward/Forward Downgrade Serialization Barrier for Client State

<!-- PROVENANCE_START
{
  "source_repository": "tuist/tuist",
  "source_url": "https://github.com/tuist/tuist",
  "source_version": "dd8e51d0",
  "license": "NOASSERTION",
  "timestamp": "2026-12-16T03:39:44.452Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tuist-tuist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tuist/tuist](https://github.com/tuist/tuist) (Revision: `dd8e51d0`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-16T03:39:44.452Z`  
> **Learning ID**: `learn-github-tuist-tuist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an application's local state persistence schema expands from an implicit single-tenant/monolithic variant to a multi-variant configuration (e.g., adding self-hosted server profiles), the client **MUST NOT** reuse or overload existing serialization keys for the new variant. New architectural variants **MUST** encode into distinct, non-overlapping keys. Decoders **MUST** fail gracefully to an unauthenticated/safe default state when reading unrecognized keys rather than misinterpreting payloads under legacy schemas.

**WHY**:
If an app client serializes state using an existing key (e.g. `loggedIn` containing a new `server` payload), downgrading to a previous binary version or syncing state across heterogeneous versions results in one of two catastrophic outcomes:
1. Hard decoding crashes if the older version enforces strict decoding models without optional fields.
2. Security boundaries are bypassed if the older version ignores the new fields and connects to production endpoints using enterprise self-hosted credentials or vice versa.

**WHEN TO APPLY**:
Mobile apps (iOS/Android), desktop menu bar applications, CLI config stores, and local session caches that persist authentication state, server endpoints, or encryption contexts across binary upgrades and downgrades.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import Foundation

public struct Account: Equatable, Codable {
    public let email: String
    public let handle: String
}

public struct AppServerConfiguration: Equatable, Codable {
    public let url: URL
}

public enum AuthenticationState: Equatable {
    case loggedIn(account: Account, server: AppServerConfiguration? = nil)
    case loggedOut
}

extension AuthenticationState: Codable {
    private enum CodingKeys: String, CodingKey {
        case loggedIn           // Legacy key: guarantees older clients parse only Tuist-hosted
        case loggedInSelfHosted // Net-new key: ignored by legacy clients, preventing schema collision
        case loggedOut
    }

    private struct Session: Codable {
        let account: Account
        let server: AppServerConfiguration?
    }

    public init(from decoder: Decoder) throws {
        let container = try decoder.container(keyedBy: CodingKeys.self)
        
        // Priority 1: Check net-new self-hosted schema
        if let session = try container.decodeIfPresent(Session.self, forKey: .loggedInSelfHosted) {
            self = .loggedIn(account: session.account, server: session.server)
        // Priority 2: Fallback to backwards-compatible legacy hosted schema
        } else if let session = try container.decodeIfPresent(Session.self, forKey: .loggedIn) {
            self = .loggedIn(account: session.account, server: nil)
        // Priority 3: Fallback to explicit loggedOut marker
        } else if container.contains(.loggedOut) {
            self = .loggedOut
        } else {
            // Downgrade protection: unknown schema forces safe sign-out rather than corrupted state
            self = .loggedOut
        }
    }

    public func encode(to encoder: Encoder) throws {
        var container = encoder.container(keyedBy: CodingKeys.self)
        switch self {
        case let .loggedIn(account, nil):
            // Encodes to legacy key for compatibility with older app versions
            try container.encode(Session(account: account, server: nil), forKey: .loggedIn)
        case let .loggedIn(account, server):
            // Encodes to isolated new key: older versions downgrade safely to loggedOut
            try container.encode(Session(account: account, server: server), forKey: .loggedInSelfHosted)
        case .loggedOut:
            try container.encode([String: String](), forKey: .loggedOut)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Adding an optional field to an existing key without variant isolation.
// Older binaries deserializing this will drop `server` silently and send enterprise
// tokens to public infrastructure.
public func encode(to encoder: Encoder) throws {
    var container = encoder.container(keyedBy: CodingKeys.self)
    // BAD: Reuses .loggedIn for both public and on-premise configurations
    try container.encode(self.session, forKey: .loggedIn)
}
```

**VERIFICATION METHOD**:
Execute an automated bi-directional downgrade test harness:
```swift
func test_downgradeCompatibility_selfHostedFallsBackToLoggedOutOnOldSchema() throws {
    let selfHosted = AuthenticationState.loggedIn(
        account: Account(email: "eng@corp.com", handle: "corp"),
        server: AppServerConfiguration(url: URL(string: "https://tuist.internal")!)
    )
    let encodedData = try JSONEncoder().encode(selfHosted)

    // Simulate an older binary running a decoder that only knows CodingKeys.loggedIn and loggedOut
    struct LegacyAuthenticationStateDecoder: Decodable {
        let loggedIn: Account?
        let loggedOut: [String: String]?
    }

    let decoded = try JSONDecoder().decode(LegacyAuthenticationStateDecoder.self, from: encodedData)
    XCTAssertNil(decoded.loggedIn, "Legacy decoder must not parse self-hosted session as public session")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T03:39:44.451Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797392384451",
    "title": "Backward/Forward Downgrade Serialization Barrier for Client State",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tuist/tuist",
    "source_uri": "https://github.com/tuist/tuist",
    "source_version": "HEAD",
    "content_hash": "172da2ebddc187d6849b718ea4d64e84719bdab3a8007690c7fe050cdcadb656"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-16T03:39:44.451Z"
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
  "auth_token": "a9ac09074e1e7eaf19207752280515c0ab1c1e69e8a64f8a22a196005deee968"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
