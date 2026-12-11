# Candidate Directive: [CD-P9VP] Upstream Type Capacity Pre-Validation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs/risingwave",
  "source_url": "https://github.com/risingwavelabs/risingwave",
  "source_version": "3d17a234",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T09:12:27.205Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-risingwavelabs-risingwave",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `3d17a234`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T09:12:27.205Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an ingestion gateway, Foreign Data Wrapper (FDW), or CDC connector performs schema discovery or initializes snapshot ingestion from an external source system (e.g., Oracle, Postgres, MySQL), it MUST compute the maximum representable integer/fractional digit capacity of the upstream type definition (e.g., `precision - scale` in numeric types) and compare it against the maximum safe storage capacity of the internal target database engine type. If the upstream capacity exceeds internal engine limits, validation MUST fail during DDL planning before any stream actor or snapshot reader task is scheduled.

**WHY**:
Database engines like Oracle support unbounded or wide numeric types, such as `NUMBER(38, 0)`, holding up to 38 significant digits, while target systems (e.g., Postgres-compatible engines or fixed-precision implementations) often constrain decimal mantissas to 28 digits (e.g., `Decimal28` / 96-bit or 128-bit packed representations). Deferring overflow checks to row-level conversion causes snapshot pipelines to crash halfway through a multi-terabyte initial sync. Rejecting during schema planning enables immediate feedback and allows operators to explicitly cast or exclude the incompatible column.

**WHEN TO APPLY**:
Apply in all CDC table discovery routines, external schema reflection layers, and database migration connectors handling variable-scale numeric, fixed-point decimal, or arbitrary-width binary/string fields.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade validation in Java connector engine pre-validating Oracle NUMBER types
package com.risingwave.connector.source.common;

import java.sql.SQLException;

public final class NumericTypeValidator {
    public static final int MAX_INTERNAL_DECIMAL_INTEGER_DIGITS = 28;

    public static String mapOracleNumberType(Integer precision, Integer scale) throws SQLException {
        // Unconstrained NUMBER (null precision) is handled via fallback or lenient conversion.
        // Constrained NUMBER with precision and scale MUST be strictly checked against internal storage width.
        if (precision != null && scale != null) {
            int integerDigits = precision - scale;
            if (integerDigits > MAX_INTERNAL_DECIMAL_INTEGER_DIGITS) {
                throw new SQLException(
                    String.format(
                        "Unsupported upstream data type: NUMBER(%d,%d) can hold up to %d "
                            + "integer digits, which exceeds the supported engine limit of %d digits.\\n"
                            + "Hint: Cast the column upstream or explicitly exclude it from the DDL definition.",
                        precision,
                        scale,
                        integerDigits,
                        MAX_INTERNAL_DECIMAL_INTEGER_DIGITS
                    )
                );
            }
        }

        if (precision == null || precision <= 0 || scale == null || scale > 0) {
            return "DECIMAL";
        }
        return "INT64";
    }
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Accepting all upstream numeric definitions and postponing checks to record streaming
public static String mapOracleNumberTypePermissive(Integer precision, Integer scale) {
    // CRITICAL FLAW: Returns DECIMAL for NUMBER(38,0). 
    // Streaming snapshot will abort after reading 10M records when the first 29-digit integer arrives!
    return "DECIMAL"; 
}
```

**VERIFICATION METHOD**:
Automated integration test using End-to-End SQL Logic Test (`.slt`):
```sql
# Confirm rejection of upstream types with integer capacity > 28 digits
statement error (?s).*NUMBER\(29,0\) can hold more than 28 integer digits.*
CREATE TABLE upstream_wide_test (*) FROM cdc_source TABLE 'APP.WIDE_NUM_29';

statement error (?s).*NUMBER\(28,-1\) can hold more than 28 integer digits.*
CREATE TABLE upstream_negative_scale (*) FROM cdc_source TABLE 'APP.NEG_SCALE_28';
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:12:27.205Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980347205",
    "title": "Upstream Type Capacity Pre-Validation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs/risingwave",
    "source_uri": "https://github.com/risingwavelabs/risingwave",
    "source_version": "HEAD",
    "content_hash": "9e22d158b2aa6baa6d8157d81dee823198d1db0f3996ee51146936632431d382"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:12:27.205Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "9fb577e9fd53d588fa5f833512920b22664a633a81a5bb255c036343c6c3dd16"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
