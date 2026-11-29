# Candidate Directive: [CD-PY89] keep follower truncation no worse than before in failure cases

<!-- PROVENANCE_START
{
  "source_repository": "liftbridge-io/liftbridge",
  "source_url": "https://github.com/liftbridge-io/liftbridge",
  "source_version": "125e9129",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T23:20:44.169Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-liftbridge-io-liftbridge",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge) (Revision: `125e9129`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T23:20:44.169Z`  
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
Prevents defects observed in production commit `4259109a`: server): keep follower truncation no worse than before in failure cases. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  requests with its own log end, which could include uncommitted messages.
  Requests now carry the requester's leader epoch, and only a server leading in
  that epoch (or a later one) answers; anyone else stays silent, so a stale
  server can't beat the real leader's answer either. Requests from replicas on
  earlier versions are answered if leading, as before.
- **A follower term that never reconciled with its leader ends by truncating
  to the high watermark.** A follower that never reached its leader (and so
  never truncated) could otherwise carry an uncommitted tail that diverges from
  what that leader wrote into whatever comes next: leading, following a later
  leader, or a restart. The partition truncates to its high watermark when such
  a term ends, and a marker file in the partition directory makes a restart do
  the same if the server stopped before that. This matches the previous
  behavior for that case.
  overlaps the next leader or follower term. Closing or deleting a partition
  stops it and, if that succeeded, waits for all of its leader and follower
  goroutines (including a term being stopped concurrently by a leader change)
  before closing or deleting the log
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  requests with its own log end, which could include uncommitted messages. Only
  the leader for the requester's leader epoch answers now; others reply "not
  leader". Replicas on earlier versions get the previous behavior.
  overlaps the next leader or follower term, and partitions stop leading or
  following before their log is closed or deleted. A follower appending to a
  closed log during shutdown or stream deletion could panic.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4259109a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T23:20:44.167Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795994444167",
    "title": "keep follower truncation no worse than before in failure cases",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "liftbridge-io/liftbridge",
    "source_uri": "https://github.com/liftbridge-io/liftbridge",
    "source_version": "HEAD",
    "content_hash": "f9af2e0810235b3b29f907f2fd6d92101413de6d598e09c2915ae5729199ce0b"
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
        "Harvested/verified timestamp recorded: 2026-11-29T23:20:44.167Z"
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
  "auth_token": "b2b13c17939c7a853a4fa6bc9cce1656f44f13764103cacfd7e932988d2426d9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
