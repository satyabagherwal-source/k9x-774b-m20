# Candidate Directive: [CD-LEQ0] FFI Panic Neutralization and Out-of-Range Guard Rule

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:48.551Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410148551",
    "title": "FFI Panic Neutralization and Out-of-Range Guard Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sfu-db-connector-x-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c312466e888da8065a4beb0e1bbf4f9e845ad285cfb13a7d73d1f88736ff90b8"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:48.551Z"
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
  "auth_token": "60d6ef8b37bd9bcb5778da2e2448d0e42c5d1b6eb30f3af92b6dac491aac7996"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
