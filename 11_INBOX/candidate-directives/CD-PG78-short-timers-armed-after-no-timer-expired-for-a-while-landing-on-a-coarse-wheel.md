# Candidate Directive: [CD-PG78] short timers armed after no timer expired for a while landing on a coarse wheel

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs-ntex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T06:26:55.783Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-ntex-rs-ntex-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs-ntex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T06:26:55.783Z`  
> **Learning ID**: `LEARN-EVO-ntex-rs-ntex-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/12-time.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ntex-rs/ntex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b76d8a42`: short timers armed after no timer expired for a while landing on a coarse wheel level and firing late, the wheel clock now moves forward when a timer is armed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/12-time.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Arming a timer also moves the clock forward to the current time, but not past
a bucket that is still due. A short timer armed after the wheel sat idle for
minutes therefore still lands on level 0.
resolution and arm those timers on the precise wheel. [`sleep_precise`] works
like [`sleep`], and [`Sleep::precise`], [`Deadline::precise`],
[`Interval::precise`], [`Timeout::precise`] and [`CallbackTimer::precise`]
create the other timers on the precise wheel:
use ntex::time::{Interval, Millis, Timeout, sleep_precise};
    // the first tick completes immediately, later ticks every 2 ms
    let int = Interval::precise(Millis(2));
    for _ in 0..3 {
        int.tick().await;
    }

    // fails 3 ms from now and drops the 10 ms sleep
    let res = Timeout::precise(Millis(3), sleep_precise(Millis(10))).await;
millisecond after its delay at any delay. A zero duration waits 1 ms (a zero
[`Deadline`] never completes, as on the default wheel), and delays longer than
about 36 hours are clamped.
runtime and the operating system add their own wake-up latency. With the
tokio runtime, the precise wheel waits on a tokio timer, which rounds its
deadline up to its own 1 ms tick, so precise timers fire
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
resolution and arm those timers on the precise wheel. [`sleep_precise`] and
[`timeout_precise`] work like [`sleep`] and [`timeout`], and
[`Sleep::precise`] creates such a sleep for a hand-written future:
use ntex::time::{Millis, sleep_precise, timeout_precise};
    let res = timeout_precise(Millis(3), std::future::pending::<()>()).await;
millisecond after its delay at any delay. A zero duration waits 1 ms, and
delays longer than about 36 hours are clamped.
runtime and the operating system add their own wake-up latency. On Windows,
waits commonly round to the system timer interrupt, about 15.6 ms by

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T06:26:55.936Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796365615936",
    "title": "short timers armed after no timer expired for a while landing on a coarse wheel",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs-ntex-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fa17def1e941b7ce02911d4ca7d1148611310d047e313f0a04440a88eb2bf7c1"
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
        "Harvested/verified timestamp recorded: 2026-12-04T06:26:55.937Z"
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
  "auth_token": "4a20f07ff30ceb29b7a7949153ef8f8a6491f9bf029d7e4bc79ac305ec98ea30"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
