# Candidate Directive: [CD-9CAG] Tolerance-Bounded Float-to-Integer Downgrading

<!-- PROVENANCE_START
{
  "source_repository": "medialab/xan",
  "source_url": "https://github.com/medialab/xan",
  "source_version": "807eac77",
  "license": "Unlicense",
  "timestamp": "2026-12-12T10:11:43.096Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-medialab-xan",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [medialab/xan](https://github.com/medialab/xan) (Revision: `807eac77`).  
> **License**: Unlicense | **Timestamp**: `2026-12-12T10:11:43.096Z`  
> **Learning ID**: `learn-github-medialab-xan`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
#[test]
fn test_downgrade_float_invariants() {
    assert_eq!(downgrade_float(0.0), Some(0i64));
    assert_eq!(downgrade_float(f64::EPSILON), Some(0i64));
    assert_eq!(downgrade_float(1.0 - f64::EPSILON), Some(1i64));
    assert_eq!(downgrade_float(1.0 + f64::EPSILON), Some(1i64));
    assert_eq!(downgrade_float(-1.0 + f64::EPSILON), Some(-1i64));
    assert_eq!(downgrade_float(-1.0 - f64::EPSILON), Some(-1i64));
    assert_eq!(downgrade_float(0.5), None);
    assert_eq!(downgrade_float(f64::NAN), None);
    assert_eq!(downgrade_float(f64::INFINITY), None);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T10:11:43.096Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797070303096",
    "title": "Tolerance-Bounded Float-to-Integer Downgrading",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "medialab/xan",
    "source_uri": "https://github.com/medialab/xan",
    "source_version": "HEAD",
    "content_hash": "9900b1bb6b0e4404c416265965c08347893c0eb559823bf59707f28cf970180c"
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
        "Harvested/verified timestamp recorded: 2026-12-12T10:11:43.096Z"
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
  "auth_token": "c18962d2fe8a3a6db4807cbd824d13f5ec70db1cb43b3663d8c94f389074c19d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
