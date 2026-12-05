# Candidate Directive: [CD-KGQC] Multi-Party OAuth Start Code Non-Destructive Spend Invariant

<!-- PROVENANCE_START
{
  "source_repository": "Nasiko-Labs/nasiko",
  "source_url": "https://github.com/Nasiko-Labs/nasiko",
  "source_version": "983e2188",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T08:30:41.844Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nasiko-labs-nasiko",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) (Revision: `983e2188`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T08:30:41.844Z`  
> **Learning ID**: `learn-github-nasiko-labs-nasiko`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Single-use authentication tickets, start codes, and handoff tokens MUST NOT be consumed or mutated until the incoming request has completed caller authentication, verified session ownership, and established client origin. The consumption operation MUST execute atomically using a Compare-and-Delete (CAD) primitive that checks code ownership against the caller identity in a single round-trip.

**WHY**:
When a single-use code is destroyed immediately on read (`GETDEL` or unconditional database delete) before checking the user's session:
1. Automated URL preview fetchers (Slack, Discord, iMessage) burn user tokens.
2. A user accessing the link in an unauthenticated or alternative browser window invalidates their token, requiring re-authentication.
3. An active user can inadvertently consume another user's ticket, creating account-linking cross-contamination vulnerabilities.

**WHEN TO APPLY**:
Apply to OAuth redirection bridges, CLI-to-Browser handoffs, magic login links, passwordless login tokens, and webhook confirmation routines across distributed identity services.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use axum::{
    extract::{Query, State},
    http::{HeaderMap, StatusCode},
    response::{IntoResponse, Response},
};

pub enum StartCodeResolution {
    Taken,
    OtherUser,
    Unknown,
}

pub async fn take_start_code_atomic(
    redis: &mut redis::aio::ConnectionManager,
    code_key: &str,
    expected_user_id: &str,
) -> Result<StartCodeResolution, redis::RedisError> {
    // KEYS[1]: Token key
    // ARGV[1]: Current caller user_id
    // Returns: 1 = match and consumed, 2 = mismatch (kept), 0 = missing/expired
    const CAD_SCRIPT: &str = r#"
        local val = redis.call('GET', KEYS[1])
        if not val then
            return 0
        end
        if val ~= ARGV[1] then
            return 2
        end
        redis.call('DEL', KEYS[1])
        return 1
    "#;

    let outcome: i64 = redis::cmd("EVAL")
        .arg(CAD_SCRIPT)
        .arg(1)
        .arg(code_key)
        .arg(expected_user_id)
        .query_async(redis)
        .await?;

    Ok(match outcome {
        1 => StartCodeResolution::Taken,
        2 => StartCodeResolution::OtherUser,
        _ => StartCodeResolution::Unknown,
    })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER consume an auth token before verifying identity
pub async fn unsafe_github_start(code: &str, headers: &HeaderMap) -> Response {
    // ANTI-PATTERN: Token is burned unconditionally.
    // Crawlers or unauthenticated browsers permanently destroy the valid code.
    let owner_user_id = redis.cmd("GETDEL").arg(code).query_async().await.unwrap();
    let current_user = match auth_middleware(headers).await {
        Ok(claims) => claims.sub,
        Err(_) => return StatusCode::FORBIDDEN.into_response(), // Link is now gone forever!
    };
    if owner_user_id != current_user {
        return StatusCode::FORBIDDEN.into_response();
    }
    StatusCode::OK.into_response()
}
```

**VERIFICATION METHOD**:
```rust
#[tokio::test]
async fn test_unauthenticated_request_does_not_burn_token() {
    let link = generate_test_start_link("user-alice").await;
    // Step 1: Automated bot or unauthenticated browser visits link
    let bot_resp = visit_link(&link, None).await;
    assert_eq!(bot_resp.status(), StatusCode::FORBIDDEN);

    // Step 2: Rogue/other user visits link
    let bob_resp = visit_link(&link, Some("user-bob")).await;
    assert_eq!(bob_resp.status(), StatusCode::FORBIDDEN);

    // Step 3: Legitimate user visits link -> MUST succeed
    let alice_resp = visit_link(&link, Some("user-alice")).await;
    assert_eq!(alice_resp.status(), StatusCode::SEE_OTHER);

    // Step 4: Token is now consumed
    let replay_resp = visit_link(&link, Some("user-alice")).await;
    assert_eq!(replay_resp.status(), StatusCode::BAD_REQUEST);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:30:41.843Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459441843",
    "title": "Multi-Party OAuth Start Code Non-Destructive Spend Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Nasiko-Labs/nasiko",
    "source_uri": "https://github.com/Nasiko-Labs/nasiko",
    "source_version": "HEAD",
    "content_hash": "d1567945812354960932d5445b57beb93089d23efb35e73d212c79f0d98f21c2"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:30:41.843Z"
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
  "auth_token": "299127a0d5642b5b71663e89941eb6988036568861e9f0f367a3f97d8048dd6e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
