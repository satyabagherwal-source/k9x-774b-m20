# Candidate Directive: [CD-EOOH] Tolerance-Bounded Float-to-Integer Downgrading

<!-- PROVENANCE_START
{
  "source_repository": "medialab-xan-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T10:15:52.135Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-medialab-xan-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [medialab-xan-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T10:15:52.135Z`  
> **Learning ID**: `LEARN-EVO-medialab-xan-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an untyped or dynamic runtime downgrades IEEE-754 64-bit floating point numbers to 64-bit signed integers for indexing, hashing, or formatting, it MUST NOT rely on raw truncation (`f as i64`) or strict equality (`f.fract() == 0.0`). It MUST evaluate whether the fractional dust falls within an expanded machine epsilon guard band (`dust + 2*EPSILON >= 1.0 || dust - 2*EPSILON <= 0.0`) and invoke round-to-nearest before casting.

**WHY**:
Floating-point arithmetic accumulators introduce numerical drift (e.g., `1.0 - f64::EPSILON` or `0.9999999999999999`). Casting directly via `as i64` truncates `0.9999999999999999` to `0`, causing catastrophic off-by-one errors in table indexing, binning, and grouped aggregation keys. Strict zero checks (`f.fract() == 0.0`) fail to coalesce mathematically integer values produced by trigonometric or transcendental functions.

**WHEN TO APPLY**:
Apply to dynamic value parsers, expression language runtimes, histogram bining engines, and database engines where untyped inputs are parsed as `f64` but must interoperate with integer indices or hash sets.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In numeric utility modules (e.g., moonblade/utils.rs)
pub const LARGE_EPSILON: f64 = f64::EPSILON * 2.0;

/// Safely downgrades a float to an integer if it falls within the tolerance window
/// of a whole number. Returns None if the float represents a true fractional value.
#[inline]
pub fn downgrade_float(f: f64) -> Option<i64> {
    // Check for non-finite values to prevent undefined behavior during casting
    if !f.is_finite() {
        return None;
    }

    let dust = f.fract().abs();

    if dust + LARGE_EPSILON >= 1.0 || dust <= LARGE_EPSILON {
        Some(f.round() as i64)
    } else {
        None
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct truncation or exact fractional matching
pub fn bad_downgrade_float(f: f64) -> Option<i64> {
    // Fails on 0.9999999999999999 (returns 0 instead of 1)
    if f.fract() == 0.0 {
        Some(f as i64)
    } else {
        None
    }
}
```

**VERIFICATION METHOD**:
Implement property-based tests checking the boundary conditions around unit boundaries:
```rust

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T10:15:52.412Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797070552412",
    "title": "Tolerance-Bounded Float-to-Integer Downgrading",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "medialab-xan-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f6df1f51c60f02a708faacae6d9bfd51c030066e47aa93fdbb0567202234f58d"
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
        "Harvested/verified timestamp recorded: 2026-12-12T10:15:52.412Z"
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
  "auth_token": "6a8558e49826b69175aa8a2b0f561604df3af9c7570a6bbfc3cecaced683bc39"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
