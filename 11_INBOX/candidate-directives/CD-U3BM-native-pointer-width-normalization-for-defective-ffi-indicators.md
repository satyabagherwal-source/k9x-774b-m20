# Candidate Directive: [CD-U3BM] Native Pointer-Width Normalization for Defective FFI Indicators

<!-- PROVENANCE_START
{
  "source_repository": "shayanabbas1-dbdelve-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:01:33.945Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shayanabbas1-dbdelve-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shayanabbas1-dbdelve-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:01:33.945Z`  
> **Learning ID**: `LEARN-EVO-shayanabbas1-dbdelve-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: When interfacing with foreign C ABI functions via FFI (such as ODBC `SQLGetData`, `SQLBindCol`, or POSIX system calls) where vendor libraries may violate the native 64-bit ABI by only writing the lower 32 bits of an out-parameter, the consumer MUST pre-zero the destination memory and normalize the returned value by explicitly sign-extending the lower 32 bits whenever the high 32 bits remain zero.

**WHY**: Certain legacy drivers (specifically observed with IBM Db2 CLI 12.1 on macOS 64-bit architectures) define `SQLLEN` internally as a 32-bit integer while compiling against a 64-bit driver manager header. When returning indicators like `SQL_NULL_DATA` (`-1`), the driver only writes `0x00000000FFFFFFFF` to memory. A naive 64-bit read evaluates this as `4,294,967,295` instead of `-1`, resulting in buffer overruns, false non-null assertions, and memory crashes.

**WHEN TO APPLY**:
- Low-level FFI bindings to C libraries where 32-bit/64-bit pointer or scalar size ambiguity exists.
- ODBC, JDBC, or legacy POSIX drivers running on 64-bit OS kernels.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified implementation from plugins/odbc/src/raw.rs
/// Normalizes an SQLLEN out-parameter from an FFI driver call.
/// If the upper 32 bits are zero, sign-extend the low 32 bits as an i32.
/// Ensures 0x0000_0000_FFFF_FFFF correctly becomes -1isize (SQL_NULL_DATA).
#[inline(always)]
pub fn normalize_sqllen(raw: isize) -> isize {
    match (raw as u64) >> 32 {
        0 => (raw as i32) as isize,
        _ => raw,
    }
}

#[cfg(test)]
#[test]
fn test_sqllen_normalization_fixes_32bit_driver_bug() {
    // Simulating IBM Db2 macOS 64-bit bug where -1 is written as 0x00000000FFFFFFFF
    let truncated_negative_one: isize = 0x0000_0000_FFFF_FFFF_u64 as isize;
    assert_eq!(normalize_sqllen(truncated_negative_one), -1);

    // Standard valid 64-bit -1
    let standard_negative_one: isize = -1;
    assert_eq!(normalize_sqllen(standard_negative_one), -1);

    // Legitimate positive 32-bit value (e.g. 100 bytes)
    let length_100: isize = 100;
    assert_eq!(normalize_sqllen(length_100), 100);
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly trusting raw FFI out-parameters on 64-bit platforms
let mut indicator: isize = 0;
unsafe {
    SQLGetData(stmt, col, c_type, buf, buf_len, &mut indicator);
}
if indicator == -1 { // BUG: On broken drivers, indicator is 0x00000000FFFFFFFF (4294967295 != -1)
    return Null;     // Never reached! Evaluates as a valid 4GB string length, causing segfault.
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:01:34.161Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670894161",
    "title": "Native Pointer-Width Normalization for Defective FFI Indicators",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "shayanabbas1-dbdelve-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e88bb063f1a3b1f487c68e142680a54559d4e4c95fd24da4e92c1d2efe9e7f5d"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:01:34.161Z"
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
  "auth_token": "da81da0fe17069dff5fa15f5fcd0aeb0f6949f7db2e5f0ecd756a3c3977cb75a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
