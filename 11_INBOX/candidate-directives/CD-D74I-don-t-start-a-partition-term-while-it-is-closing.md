# Candidate Directive: [CD-D74I] don't start a partition term while it is closing

<!-- PROVENANCE_START
{
  "source_repository": "liftbridge-io/liftbridge",
  "source_url": "https://github.com/liftbridge-io/liftbridge",
  "source_version": "0f7a8df8",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T00:47:07.602Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-liftbridge-io-liftbridge",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge) (Revision: `0f7a8df8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T00:47:07.602Z`  
> **Learning ID**: `learn-github-liftbridge-io-liftbridge`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e6b49fad` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T00:47:07.600Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795913227600",
    "title": "don't start a partition term while it is closing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "liftbridge-io/liftbridge",
    "source_uri": "https://github.com/liftbridge-io/liftbridge",
    "source_version": "HEAD",
    "content_hash": "c72b04106a2e1857af7307113054593f46e6ca4ce5e2518aaa46a433e647ca7c"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-11-29T00:47:07.600Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a4ea38a996d57c9acdb476164baadbd6f91cdbbbdd5297c15938fa6bdaedb98c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
