# Candidate Directive: [CD-L8JZ] Multi-Party OAuth Start Code Non-Destructive Spend Invariant

<!-- PROVENANCE_START
{
  "source_repository": "nasiko-labs-nasiko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:17.750Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nasiko-labs-nasiko-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nasiko-labs-nasiko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:17.750Z`  
> **Learning ID**: `LEARN-EVO-nasiko-labs-nasiko-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:31:17.903Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459477903",
    "title": "Multi-Party OAuth Start Code Non-Destructive Spend Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nasiko-labs-nasiko-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bf0de505c8aaf353caed95c3eb642d02e5edce85ae2fe514b0be513f99bd5df7"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:31:17.903Z"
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
  "auth_token": "0161b4cbdcdad1382e6645e0935376c69df091b382120a4cb2748a030dcf53ee"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
