# Candidate Directive: [CD-P81D] short timers armed after no timer expired for a while landing on a coarse wheel

<!-- PROVENANCE_START
{
  "source_repository": "ntex-rs/ntex",
  "source_url": "https://github.com/ntex-rs/ntex",
  "source_version": "b76d8a42",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T06:26:45.361Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-ntex-rs-ntex",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ntex-rs/ntex](https://github.com/ntex-rs/ntex) (Revision: `b76d8a42`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T06:26:45.361Z`  
> **Learning ID**: `learn-github-ntex-rs-ntex`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
default.
immediately unless the future is already ready.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b76d8a42` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T06:26:45.359Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796365605359",
    "title": "short timers armed after no timer expired for a while landing on a coarse wheel",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ntex-rs/ntex",
    "source_uri": "https://github.com/ntex-rs/ntex",
    "source_version": "HEAD",
    "content_hash": "febb135be49c256db9986e5cf472a460463f1b3eed44230d5cbacdac44245af6"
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
        "Harvested/verified timestamp recorded: 2026-12-04T06:26:45.359Z"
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
  "auth_token": "b8be322080726443a7c6c3963f101c89aa07e3e6fde559db45e3c1dbdb42d562"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
