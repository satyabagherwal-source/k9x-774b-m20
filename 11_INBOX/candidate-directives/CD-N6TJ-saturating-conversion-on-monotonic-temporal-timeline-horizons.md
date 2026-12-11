# Candidate Directive: [CD-N6TJ] Saturating Conversion on Monotonic Temporal Timeline Horizons

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "a1900c7a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T08:14:50.695Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `a1900c7a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T08:14:50.695Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
All conversions between unsigned 64-bit nanosecond timestamps (`u64`) and signed 64-bit temporal offsets (`i64`) MUST utilize saturating bounds checking (`saturating_into::<i64>()` or checked boundary clamps) at the protocol ingestion boundary. Code MUST NOT use unchecked primitive casting (`ts as i64`) on external sensor clock inputs.

**WHY**:
Timestamps originating from corrupted ROS 2 / MCAP drivers or uncalibrated synthetic sensor rigs can supply timestamps exceeding `i64::MAX` ($9,223,372,036,854,775,807$ nanoseconds $\approx$ Year 2262). Unchecked casts (`ts as i64`) wrap into negative numbers, corrupting monotonic sorting invariants in Chunk indices, breaking binary search assumptions, and causing query subsystems to enter non-terminating loops or panic on offset calculations.

**WHEN TO APPLY**:
All message decoders, time serializers, Arrow time-unit converters, and time-scrubbing controllers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/data_flow/re_mcap/src/util.rs
use re_int::SaturatingInto as _;
use re_log_types::{TimeCell, TimeType};

pub struct TimestampCell {
    pub timeline: String,
    pub time: TimeCell,
}

impl TimestampCell {
    pub fn from_nanos_with_type(
        nanos: u64,
        timeline: impl Into<String>,
        time_type: TimeType,
    ) -> Self {
        // Safe, deterministic conversion clamping values > i64::MAX to i64::MAX
        let ns = nanos.saturating_into::<i64>();
        let time = match time_type {
            TimeType::TimestampNs => TimeCell::from_timestamp_nanos_since_epoch(ns),
            TimeType::DurationNs => TimeCell::from_duration_nanos(ns),
            TimeType::Sequence => TimeCell::from_sequence(ns),
        };
        Self {
            timeline: timeline.into(),
            time,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naive, unchecked primitive casting of external telemetry inputs
pub fn unsafe_time_cell(nanos: u64) -> i64 {
    // DANGER: When nanos > i64::MAX (e.g. 0xFFFF_FFFF_FFFF_FFFF),
    // wrapping transforms future timestamps into negative time (Year 1969)!
    nanos as i64 // NEVER cast raw protocol timestamps without range validation!
}
```

**VERIFICATION METHOD**:
Compile with Clippy checking for integer casting wraps, and add bounded unit tests:
```rust
#[test]
fn test_timestamp_saturation_overflow() {
    let overflow_nanos = u64::MAX;
    let cell = TimestampCell::from_nanos_with_type(
        overflow_nanos,
        "test",
        TimeType::TimestampNs
    );
    assert_eq!(cell.time.as_nanos_since_epoch(), Some(i64::MAX));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T08:14:50.694Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796976890694",
    "title": "Saturating Conversion on Monotonic Temporal Timeline Horizons",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io/rerun",
    "source_uri": "https://github.com/rerun-io/rerun",
    "source_version": "HEAD",
    "content_hash": "733b02ee79229756386423b0e89e0bcbe406b8c782598691eeda1e3285b66e3f"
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
        "Harvested/verified timestamp recorded: 2026-12-11T08:14:50.694Z"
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
  "auth_token": "795f01f7c116e2c86e11e9aa6bc434f4ce31a464691a05115f34b98c27ad85b2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
