# Candidate Directive: [CD-PN2T] Route-Specific Semantic Filtering on API Fallback Chains

<!-- PROVENANCE_START
{
  "source_repository": "aome510/spotify-player",
  "source_url": "https://github.com/aome510/spotify-player",
  "source_version": "9bf5323b",
  "license": "MIT",
  "timestamp": "2026-12-26T07:03:49.781Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-aome510-spotify-player",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510/spotify-player](https://github.com/aome510/spotify-player) (Revision: `9bf5323b`).  
> **License**: MIT | **Timestamp**: `2026-12-26T07:03:49.781Z`  
> **Learning ID**: `learn-github-aome510-spotify-player`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing an automated fallback client or credential proxy triggered by HTTP `4xx` error codes, the proxy **MUST** exclude endpoints where client-side missing entity errors represent valid domain state (such as `404 Not Found` on player/device state routes). The proxy **MUST NOT** route semantic domain errors to fallback authentication credentials.

**WHY**:
In Spotify’s API, a `404 Not Found` on `/v1/me/player/*` does not mean the API credential lacks scope or hit a dead route. It indicates that no playback device is currently active. If a client unconditionally intercepts all `4xx` responses to retry against a fallback client (e.g., an extended-quota client ID), the second client will query the exact same inactive device, receive an identical `404`, consume double the rate limit quota, and mask the actionable device failure beneath secondary errors such as `429 Too Many Requests`.

**WHEN TO APPLY**:
Apply to any multi-client proxy, resilient HTTP transport, API gateway, or OAuth client pooling mechanism that relies on error interception to fallback across credentials, tenants, or proxies.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use reqwest::StatusCode;
use rspotify::ClientError;

#[derive(Debug)]
pub enum HttpError {
    StatusCode(reqwest::Response),
    Client(reqwest::Error),
}

pub struct FallbackRouter {
    primary: reqwest::Client,
    fallback: Option<reqwest::Client>,
}

impl FallbackRouter {
    /// Evaluates if an error should trigger the secondary client.
    /// Invariant: 404 from "me/player" represents device lifecycle, NOT credential invalidity.
    fn fallback_status(url: &str, error: &ClientError) -> Option<StatusCode> {
        match error {
            ClientError::Http(boxed_err) => match boxed_err.as_ref() {
                // EXCLUSION INVARIANT:
                // Device absence is not fixable by client elevation/re-authentication.
                rspotify::http::HttpError::StatusCode(response)
                    if response.status() == StatusCode::NOT_FOUND
                        && url.starts_with("me/player") =>
                {
                    None
                }
                rspotify::http::HttpError::StatusCode(response)
                    if response.status().is_client_error() =>
                {
                    Some(response.status())
                }
                _ => None,
            },
            _ => None,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly routing any 4xx error through secondary credentials
fn fallback_status_broken(url: &str, error: &ClientError) -> Option<StatusCode> {
    if let ClientError::Http(e) = error {
        if let rspotify::http::HttpError::StatusCode(resp) = e.as_ref() {
            // BUG: 404 on /me/player causes ncspot fallback exhaustion, masking device disconnection!
            if resp.status().is_client_error() {
                return Some(resp.status());
            }
        }
    }
    None
}
```

**VERIFICATION METHOD**:
Mock the primary server to return HTTP 404 on `/v1/me/player/play`. Assert that the mock server for the primary receives exactly 1 request, while the fallback server receives 0 requests, and the client error preserves the raw 404 status.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T07:03:49.779Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798268629779",
    "title": "Route-Specific Semantic Filtering on API Fallback Chains",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aome510/spotify-player",
    "source_uri": "https://github.com/aome510/spotify-player",
    "source_version": "HEAD",
    "content_hash": "cf5a739cefbae8be1cea471867334004ca788678c482972ccc4c9cb32de7cefa"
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
        "Harvested/verified timestamp recorded: 2026-12-26T07:03:49.779Z"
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
  "auth_token": "4634533f2075bd570b3c1ca0a42fe0dc1281d9eeecf95fcd0b80b31f9b7db7df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
