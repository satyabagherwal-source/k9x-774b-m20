# Candidate Directive: [CD-LEPZ] Invariant URL Query Reconstruction Rule

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db-connector-x-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:48.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sfu-db-connector-x-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db-connector-x-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:48.406Z`  
> **Learning ID**: `LEARN-EVO-sfu-db-connector-x-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing, mutating, or stripping connection URIs destined for native database drivers or external C-libraries, you **MUST NOT** use standard form-url-encoding mutators (`Url::query_pairs_mut` or standard `application/x-www-form-urlencoded` formatters) if parameters contain verbatim CLI flags or space-separated command-line tokens. You **MUST** match keys using decoded byte representations while splicing the underlying raw string slices byte-for-byte.

**WHY**:
Standard `application/x-www-form-urlencoded` serializers encode ASCII space (`0x20`) as `+` (`0x2B`). Native drivers (such as `rust-postgres` or libpq) decode connection parameters strictly using standard RFC-3986 percent-decoding where space is `%20`. Under standard form encoding, an option such as `?options=-c statement_timeout=1s` is mutated into `?options=-c+statement_timeout=1s`. The database engine parses `-c+statement_timeout=1s` as an invalid configuration identifier, causing immediate query execution failure.

**WHEN TO APPLY**:
Apply in any proxy, gateway, query broker, or database connector that inspects, sanitizes, or extracts routing metadata from connection strings before handing off connection management to third-party drivers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use url::{form_urlencoded, Url};

/// Strips matching keys from query string while strictly preserving 
/// raw percent-encoded byte sequences for remaining parameters.
pub fn remove_query_params_lossless(url: &Url, params_to_remove: &[&str]) -> Url {
    let mut sanitized = url.clone();
    match url.query() {
        None => sanitized,
        Some(raw_query) => {
            let filtered_segments: Vec<&str> = raw_query
                .split('&')
                .filter(|segment| !segment.is_empty())
                .filter(|segment| {
                    let raw_key = segment.split('=').next().unwrap_or_default();
                    // Decode key solely for comparison, preserving original segment verbatim
                    let decoded_key = form_urlencoded::parse(raw_key.as_bytes())
                        .next()
                        .map(|(k, _)| k)
                        .unwrap_or_default();
                    !params_to_remove.contains(&&*decoded_key)
                })
                .collect();

            let reconstituted = filtered_segments.join("&");
            sanitized.set_query(if reconstituted.is_empty() {
                None
            } else {
                Some(&reconstituted)
            });
            sanitized
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER mutate database connection URLs via query_pairs_mut:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:48.550Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410148550",
    "title": "Invariant URL Query Reconstruction Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sfu-db-connector-x-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "69a71f9a02726a850fc6d51c8083ee04cee5083482063b7e782a0f85101f9994"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:48.550Z"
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
  "auth_token": "93b3bd362486bae108a65df66b0ea7d41b0a4d61a9780fe69d96001f227ee7ea"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
