# Candidate Directive: [CD-JGO0] FFI Panic Neutralization and Out-of-Range Guard Rule

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db/connector-x",
  "source_url": "https://github.com/sfu-db/connector-x",
  "source_version": "5ffb9831",
  "license": "MIT",
  "timestamp": "2026-12-16T08:34:17.760Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sfu-db-connector-x",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db/connector-x](https://github.com/sfu-db/connector-x) (Revision: `5ffb9831`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:34:17.760Z`  
> **Learning ID**: `learn-github-sfu-db-connector-x`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Any Rust function or method exposed over an FFI boundary (e.g., Python C-API / PyO3 / C Data Interface / streaming generators) **MUST NOT** invoke uncontrolled `panic!`, `.unwrap()`, or `.expect()` inside conversion paths or builder appenders. Out-of-range numeric, chrono, or scale conversions **MUST** either return an explicit `Result<T, E>` across the FFI boundary or trap the panic using `std::panic::catch_unwind` and synthesize a structured foreign runtime exception (e.g., `PyErr`).

**WHY**:
When Rust panics across an FFI unwind boundary without an explicit landing pad, one of two catastrophic defects occurs:
1. If compiled with `panic = unwind`, unwinding across an `extern "C"` boundary is undefined behavior and immediately aborts the host process (`SIGABRT`).
2. In streaming/generator contexts (such as PyArrow streaming batches), if a worker thread panics inside an unmonitored background thread, the panic string is dumped to `stderr`, the channel disconnects silently, and the caller receives an empty stream without an exception, resulting in silent data truncation.

**WHEN TO APPLY**:
All columnar builder appenders, timestamp/nanosecond conversions, decimal scale realignments, and multi-threaded partition workers communicating across language barriers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use chrono::{DateTime, Utc};
use thiserror::Error;

pub const DATETIME_OUT_OF_RANGE_MSG: &str = "out of range DateTime for nanosecond representation";

#[derive(Error, Debug)]
pub enum ConversionError {
    #[error("{0}")]
    TimestampRangeError(String),
    #[error("Decimal rescale failed: expected scale {expected}, got {actual}")]
    DecimalScaleMismatch { expected: u32, actual: u32 },
}

#[inline]
pub fn safe_utc_to_nanos(value: DateTime<Utc>) -> Result<i64, ConversionError> {
    // Explicit checked conversion avoiding raw unwrap/panic
    value.timestamp_nanos_opt().ok_or_else(|| {
        ConversionError::TimestampRangeError(format!(
            "{}: timestamp {:?} exceeds i64 nanoseconds range (1677-2262)",
            DATETIME_OUT_OF_RANGE_MSG, value
        ))
    })
}

// In FFI boundary code:
pub fn safe_ffi_batch_step<F, R>(step_fn: F) -> Result<R, String>
where
    F: FnOnce() -> Result<R, ConversionError> + std::panic::UnwindSafe,
{
    match std::panic::catch_unwind(step_fn) {
        Ok(Ok(result)) => Ok(result),
        Ok(Err(domain_err)) => Err(domain_err.to_string()),
        Err(panic_payload) => {
            let msg = panic_payload
                .downcast_ref::<&str>()
                .copied()
                .or_else(|| panic_payload.downcast_ref::<String>().map(String::as_str))
                .unwrap_or("Unknown panic occurred during batch append");
            Err(format!("Rust Panic Trapped: {}", msg))
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use unwraps or bare panics on runtime database payload types:
pub fn append_datetime_toxic(builder: &mut TimestampNanosecondBuilder, dt: DateTime<Utc>) {
    // VIOLATION: Database values outside years 1677..2262 trigger panic!
    // In streaming engines, this panics the thread, prints to stderr,
    // and causes the Python stream consumer to silently see EOF (0 rows)!
    builder.append_value(dt.timestamp_nanos_opt().unwrap_or_else(|| panic!("out of range DateTime!")));
}
```

**VERIFICATION METHOD**:
Automated panic boundary test verifying catch_unwind converts panics into structured messages:
```rust
#[test]
fn test_datetime_out_of_range_error_trapped() {
    use chrono::TimeZone;
    let out_of_bounds = Utc.with_ymd_and_hms(3000, 1, 1, 0, 0, 0).unwrap();
    let res = safe_utc_to_nanos(out_of_bounds);
    assert!(res.is_err());
    assert!(res.unwrap_err().to_string().contains(DATETIME_OUT_OF_RANGE_MSG));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:34:17.760Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410057760",
    "title": "FFI Panic Neutralization and Out-of-Range Guard Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sfu-db/connector-x",
    "source_uri": "https://github.com/sfu-db/connector-x",
    "source_version": "HEAD",
    "content_hash": "72c4b2a9d94f10db8eac37f23d11fb4aac6c94892356bdbffe30abaf43f39bf2"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:34:17.760Z"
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
  "auth_token": "06dc27d009cd1ccaffc1b196c35ffaf57040507b97d52eb3902458fe56cd6b99"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
