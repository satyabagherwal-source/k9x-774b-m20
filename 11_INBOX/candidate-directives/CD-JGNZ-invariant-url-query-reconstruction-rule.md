# Candidate Directive: [CD-JGNZ] Invariant URL Query Reconstruction Rule

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db/connector-x",
  "source_url": "https://github.com/sfu-db/connector-x",
  "source_version": "5ffb9831",
  "license": "MIT",
  "timestamp": "2026-12-16T08:34:17.759Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sfu-db-connector-x",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db/connector-x](https://github.com/sfu-db/connector-x) (Revision: `5ffb9831`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:34:17.759Z`  
> **Learning ID**: `learn-github-sfu-db-connector-x`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
pub fn dangerous_strip_params(url: &mut Url, params: &[&str]) {
    // VIOLATION: This invokes application/x-www-form-urlencoded re-serialization!
    // ' ' becomes '+', which breaks Postgres options, Trino tags, and SSL parameters.
    let remaining: Vec<(String, String)> = url
        .query_pairs()
        .filter(|(k, _)| !params.contains(&k.as_ref()))
        .map(|(k, v)| (k.into_owned(), v.into_owned()))
        .collect();
    
    url.query_pairs_mut().clear().extend_pairs(remaining); // CORRUPTS URL PARAMETERS
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn verify_url_space_encoding_fidelity() {
    let raw = "postgresql://user:pass@host/db?options=-c%20statement_timeout%3D1s&strip_me=1";
    let parsed = url::Url::parse(raw).unwrap();
    let cleaned = remove_query_params_lossless(&parsed, &["strip_me"]);
    assert_eq!(
        cleaned.as_str(),
        "postgresql://user:pass@host/db?options=-c%20statement_timeout%3D1s"
    );
    assert!(!cleaned.as_str().contains('+'));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:34:17.757Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410057757",
    "title": "Invariant URL Query Reconstruction Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sfu-db/connector-x",
    "source_uri": "https://github.com/sfu-db/connector-x",
    "source_version": "HEAD",
    "content_hash": "fd0c83bc646c494f15db0aae86faa912196ae661e2e376789d48ac5cfa9f66c3"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:34:17.757Z"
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
  "auth_token": "47ac430a91e2930a7a10217bfcd257c1d8dfafe9ead5eaf92aa9f2f4460e7071"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
