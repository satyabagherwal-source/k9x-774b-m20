# Candidate Directive: [CD-QCSR] Route-Specific Semantic Filtering on API Fallback Chains

<!-- PROVENANCE_START
{
  "source_repository": "aome510-spotify-player-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T07:04:22.953Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-aome510-spotify-player-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [aome510-spotify-player-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T07:04:22.953Z`  
> **Learning ID**: `LEARN-EVO-aome510-spotify-player-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T07:04:23.112Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798268663111",
    "title": "Route-Specific Semantic Filtering on API Fallback Chains",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "aome510-spotify-player-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c1e6261a681d5f0d37e87a176c09e877b707b2e93a6d8b1ca0e186799d3b38b9"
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
        "Harvested/verified timestamp recorded: 2026-12-26T07:04:23.112Z"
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
  "auth_token": "be60bd290325acacdc1a36926c1dd49ef7b799f32eda1788314aa4f04db17098"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
