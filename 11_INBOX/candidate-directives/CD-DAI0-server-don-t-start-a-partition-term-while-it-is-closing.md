# Candidate Directive: [CD-DAI0] server): don't start a partition term while it is closing

<!-- PROVENANCE_START
{
  "source_repository": "liftbridge-io-liftbridge-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T00:47:11.826Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-liftbridge-io-liftbridge-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [liftbridge-io-liftbridge-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T00:47:11.826Z`  
> **Learning ID**: `LEARN-EVO-liftbridge-io-liftbridge-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in liftbridge-io/liftbridge. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e6b49fad`: server): don't start a partition term while it is closing. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
- **Partition leader step-down didn't wait for its goroutines**: the helpers
  that register partition goroutines took their `sync.WaitGroup` by value
  (since 2022), so a partition stepping down as leader returned without waiting
  for its message processing loop, commit loop and replicators to exit. Stepping
  down now waits for them.
- **Log segment could be wiped on shutdown during a leader change**: if server
  shutdown closed a partition while the Raft FSM was stepping it down, the
  step-down could continue on the closed partition and truncate its closed log,
  replacing the segment on disk with an empty one. A closing partition no longer
  starts a new leader or follower term, and truncating a closed commit log now
  returns `ErrCommitLogClosed`.
- **Failed leader transition leaked goroutines**: if becoming leader failed after
  the leader goroutines started (e.g. a NATS subscription error), they kept
  running with no way to stop them. They are now stopped and any subscriptions
  already made are removed.
- **Duplicate replication and auto-pause loops**: becoming follower (and the
  auto-pause timer on becoming leader) started goroutines that read the leader,
  epoch and s
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
- **Partition leader shutdown didn't wait for its goroutines**: the helpers that
  register partition goroutines took their `sync.WaitGroup` by value, so a
  partition stepping down as leader returned without waiting for its message
  processing loop, commit loop and replicators to exit. Stepping down now waits
  for them. A concurrent close during step-down (e.g. server shutdown while a
  leader change is applied) now sees leadership already relinquished instead of
  failing.
- **Duplicate follower replication loops**: a partition becoming follower started
  its replication goroutine with values read after the partition lock was
  released. Under rapid leader changes, a late goroutine could pick up the next
  term's stop channel and never stop, leaving two replication loops running.
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T00:47:11.973Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795913231972",
    "title": "server): don't start a partition term while it is closing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "liftbridge-io-liftbridge-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ea7f3b73b8ad4eb9a7929366a6547dbe60eb70adf95313582ce965c6802b8056"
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
        "Harvested/verified timestamp recorded: 2026-11-29T00:47:11.973Z"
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
  "auth_token": "9bea0dcc7f27f687507c6fdf1a19187bbfba15e1fb4a008afacdd78eb9de96e5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
