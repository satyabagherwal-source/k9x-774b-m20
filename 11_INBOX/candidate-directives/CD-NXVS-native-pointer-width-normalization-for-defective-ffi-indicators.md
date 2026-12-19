# Candidate Directive: [CD-NXVS] Native Pointer-Width Normalization for Defective FFI Indicators

<!-- PROVENANCE_START
{
  "source_repository": "ShayanAbbas1/dbdelve",
  "source_url": "https://github.com/ShayanAbbas1/dbdelve",
  "source_version": "ed6b6dee",
  "license": "GPL-3.0",
  "timestamp": "2026-12-19T08:56:47.176Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-shayanabbas1-dbdelve",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve) (Revision: `ed6b6dee`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-19T08:56:47.176Z`  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**VERIFICATION METHOD**:
Property test asserting that all negative values within 32-bit signed space map precisely to their 64-bit sign-extended representation when high bits are zero.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:56:47.175Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670607175",
    "title": "Native Pointer-Width Normalization for Defective FFI Indicators",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ShayanAbbas1/dbdelve",
    "source_uri": "https://github.com/ShayanAbbas1/dbdelve",
    "source_version": "HEAD",
    "content_hash": "ea444946901bdb850b059b7a620a52cd246b0e82c71734f76f429fa804687903"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:56:47.175Z"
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
  "auth_token": "5b8314d731f6014fd19e0b0da0e521879a9db2fa446b7ae82e15d53ec4deb495"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
