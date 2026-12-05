# Candidate Directive: [CD-VT1Y] Fix coordinator panic on huge wallclock lag histogram period

<!-- PROVENANCE_START
{
  "source_repository": "MaterializeInc/materialize",
  "source_url": "https://github.com/MaterializeInc/materialize",
  "source_version": "ee52b9a7",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T12:51:27.574Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-materializeinc-materialize",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MaterializeInc/materialize](https://github.com/MaterializeInc/materialize) (Revision: `ee52b9a7`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T12:51:27.574Z`  
> **Learning ID**: `learn-github-materializeinc-materialize`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/storage-client/src/controller.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MaterializeInc/materialize. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9acb614f`: storage: Fix coordinator panic on huge wallclock lag histogram period. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/storage-client/src/controller.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        Self::try_from_interval(epoch_ms, interval).unwrap_or_else(|| {
            let default = *WALLCLOCK_LAG_HISTOGRAM_PERIOD_INTERVAL.default();
            Self::try_from_interval(epoch_ms, default).expect("default interval is valid")
        })
    }
    /// Returns `None` if the period's bounds are not representable as timestamps.
    fn try_from_interval(epoch_ms: u64, interval: Duration) -> Option<Self> {
        let interval_ms = std::cmp::max(u64::try_from(interval.as_millis()).ok()?, 1);
        let to_timestamp = |ms: u64| {
            let dt = DateTime::from_timestamp_millis(i64::try_from(ms).ok()?)?;
            dt.try_into().ok()
        };
        let start_ms = epoch_ms - (epoch_ms % interval_ms);
        let end_ms = start_ms.checked_add(interval_ms)?;
        Some(Self {
            start: to_timestamp(start_ms)?,
            end: to_timestamp(end_ms)?,
        })
    use mz_ore::assert_none;


    const NOW_MS: u64 = 1_700_000_000_000;
    const DAY: Duration = Duration::from_secs(86_400);
    /// `wallclock_lag_histogram_period_interval = '100000000d'`, which puts the period end past
    /// the maximum representable timestamp.
    const HUGE: Duration = Dur
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let interval_ms = u64::try_from(interval.as_millis()).unwrap_or_else(|_| {
            let default = WALLCLOCK_LAG_HISTOGRAM_PERIOD_INTERVAL.default();
            u64::try_from(default.as_millis()).unwrap()
        });
        let interval_ms = std::cmp::max(interval_ms, 1);

        let start_ms = epoch_ms - (epoch_ms % interval_ms);
        let start_dt = mz_ore::now::to_datetime(start_ms);
        let start = start_dt.try_into().expect("must fit");
        let end_ms = start_ms + interval_ms;
        let end_dt = mz_ore::now::to_datetime(end_ms);
        let end = end_dt.try_into().expect("must fit");
        Self { start, end }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9acb614f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T12:51:27.572Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796475087572",
    "title": "Fix coordinator panic on huge wallclock lag histogram period",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MaterializeInc/materialize",
    "source_uri": "https://github.com/MaterializeInc/materialize",
    "source_version": "HEAD",
    "content_hash": "cdd14eea85358251fe81b76e2baee964072bb8af6a2b8c04ce5bf43e5a173520"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T12:51:27.572Z"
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
  "auth_token": "13a9544626f6b35645b7614cc28a78c24815b741de838f5d33ff69ee24d5c0dd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
