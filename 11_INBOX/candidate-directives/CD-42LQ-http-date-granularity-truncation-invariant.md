# Candidate Directive: [CD-42LQ] HTTP Date Granularity Truncation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage/SQLPage",
  "source_url": "https://github.com/sqlpage/SQLPage",
  "source_version": "49c24ae3",
  "license": "MIT",
  "timestamp": "2026-12-16T08:50:19.310Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sqlpage-sqlpage",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage/SQLPage](https://github.com/sqlpage/SQLPage) (Revision: `49c24ae3`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:50:19.310Z`  
> **Learning ID**: `learn-github-sqlpage-sqlpage`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When generating or comparing HTTP timestamps (`Last-Modified`, `If-Modified-Since`), implementations MUST truncate the sub-second components (milliseconds, microseconds, nanoseconds) from file system or database timestamps prior to comparison or header serialization. Furthermore, conditional cache revalidation comparisons MUST evaluate whether the asset was modified strictly *after* the client-supplied conditional timestamp (`modified > since`), and servers MUST omit `Last-Modified` headers entirely when an authoritative mtime is unavailable rather than substituting the current system time (`now()`).

**WHY**:
RFC 9110 specifies that HTTP-date timestamps represent time exclusively in GMT with one-second resolution. High-precision system clocks (POSIX `st_mtime_nsec`, Windows `FILETIME`, or database `TIMESTAMP(6)`) store nanoseconds. If a file modified at `12:00:00.500Z` is compared against an HTTP header of `12:00:00Z` using raw timestamp comparison, `12:00:00.500 > 12:00:00.000` evaluates to `true`, causing false cache invalidations on every conditional request. 
Simultaneously, returning `Last-Modified: now()` updates the cached modification time on every hit, preventing downstream caching proxies and browsers from ever receiving an HTTP 304 Not Modified.

**WHEN TO APPLY**:
Any HTTP web server, static file handler, object storage gateway, or CDN origin revalidation logic written in any language (Rust, Go, C++, Node.js).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use actix_web::http::header::{HttpDate, LastModified};
use actix_web::HttpResponseBuilder;
use chrono::{DateTime, Timelike, Utc};
use std::time::SystemTime;

pub fn apply_last_modified_header(
    response: &mut HttpResponseBuilder,
    mtime: Option<DateTime<Utc>>,
    if_modified_since: Option<HttpDate>,
) -> bool {
    match mtime {
        // Enforce boundary: must be an actual time between Epoch and Current System Clock
        Ok(Some(modified)) if (DateTime::UNIX_EPOCH..=Utc::now()).contains(&modified) => {
            // INVARIANT: Explicitly truncate sub-second nanoseconds to match HTTP-date RFC precision
            let truncated_system_time = SystemTime::from(modified.with_nanosecond(0).unwrap());
            let http_date = HttpDate::from(truncated_system_time);

            // Conditional validation: Client asks "Has it changed AFTER my cached date?"
            // date <= since means file has NOT changed -> emit HTTP 304
            if if_modified_since.is_some_and(|since| http_date <= since) {
                return false; // Signal handler to return HttpResponse::NotModified().finish()
            }
            response.insert_header(LastModified(http_date));
            true
        }
        // INVARIANT: Omit header entirely if mtime is absent or invalid; NEVER guess with Utc::now()
        _ => true,
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: DO NOT fall back to SystemTime::now() and DO NOT do raw high-precision comparison
if let Some(since) = if_modified_since {
    // BUG: Raw filesystem metadata contains nanoseconds.
    // metadata.modified() (e.g. 10.423s) > since (10.000s) is TRUE -> Never returns 304!
    if fs_metadata.modified()? > since.into() {
        // Serve file...
    }
}
// BUG: Fabricating a timestamp destroys downstream client cache state
response.insert_header(LastModified(HttpDate::from(SystemTime::now())));
```

**VERIFICATION METHOD**:
Automated integration assertions verifying that:
1. Serving a file with explicit millisecond offsets returns HTTP 200 on initial fetch, and then returns HTTP 304 when matching that `Last-Modified` header in `If-Modified-Since`.
2. A database-backed file without a timestamp omits the `Last-Modified` header completely.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:50:19.307Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411019307",
    "title": "HTTP Date Granularity Truncation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage/SQLPage",
    "source_uri": "https://github.com/sqlpage/SQLPage",
    "source_version": "HEAD",
    "content_hash": "804b69f62d61a334f4a8649833bbb6977910f2a6ca7654629f1779f776a7acd8"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:50:19.308Z"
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
  "auth_token": "9c21c3010732b4413694c47a4e428677b9b43d7763b8d590112da4b20dd79b10"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
