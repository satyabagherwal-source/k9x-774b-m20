# Candidate Directive: [CD-QZ0J] flaky test_refresh_lock_cleared_by_another_replica_during_refresh

<!-- PROVENANCE_START
{
  "source_repository": "ClickHouse/ClickHouse",
  "source_url": "https://github.com/ClickHouse/ClickHouse",
  "source_version": "ec6115df",
  "license": "Apache-2.0",
  "timestamp": "2027-01-02T19:10:23.683Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clickhouse-clickhouse",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ClickHouse/ClickHouse](https://github.com/ClickHouse/ClickHouse) (Revision: `ec6115df`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-02T19:10:23.683Z`  
> **Learning ID**: `learn-github-clickhouse-clickhouse`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/integration/test_refreshable_mv_keeper_loss/test.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1ff98f85`: flaky test_refresh_lock_cleared_by_another_replica_during_refresh. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/integration/test_refreshable_mv_keeper_loss/test.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
from helpers.test_tools import assert_logs_contain_with_retry
        AS SELECT now() AS t, toUInt64(1) AS i
    # Holds node2's refresh until node2 has reconnected and cancelled it, however long that takes.
    failpoint = "refresh_mv_pause_after_executor_published"
    node2.query(f"SYSTEM ENABLE FAILPOINT {failpoint}")
    try:
        node2.query(f"SYSTEM TEST VIEW re2.{view} SET FAKE TIME '{next_refresh}'")
        node2.query(f"SYSTEM WAIT FAILPOINT {failpoint} PAUSE", timeout=60)
        wait_for_status(node2, view, "Running", timeout=30)
        wait_for_status(node1, view, "RunningOnAnotherReplica", timeout=30)

        with PartitionManager() as pm:
            pm.drop_instance_zk_connections(node2)
            # node1 is on the real clock, so its grace period elapses. It then clears
            # node2's lock and, being stopped, goes to Disabled.
            wait_for_status(node1, view, "Disabled", timeout=60)
            pm.restore_instance_zk_connections(node2)

        assert_logs_contain_with_retry(
            node2, f"Cancelling refresh in re2.{view}", retry_count=240
        )
    finally:
        # Resumes the held refresh.
        node2.query(f"SYSTEM DISABLE FA
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
        AS SELECT now() AS t, sum(sleepEachRow(1) + 1) AS i
           FROM numbers(30) SETTINGS max_block_size = 1
    node2.query(f"SYSTEM TEST VIEW re2.{view} SET FAKE TIME '{next_refresh}'")
    wait_for_status(node2, view, "Running", timeout=30)
    wait_for_status(node1, view, "RunningOnAnotherReplica", timeout=30)
    with PartitionManager() as pm:
        pm.drop_instance_zk_connections(node2)
        # node1 is on the real clock, so its grace period elapses. It then clears
        # node2's lock and, being stopped, goes to Disabled.
        wait_for_status(node1, view, "Disabled", timeout=60)
        pm.restore_instance_zk_connections(node2)
    # node2 comes back while its SELECT still runs, and keeper says it holds no lock.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1ff98f85` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T19:10:23.681Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798917023681",
    "title": "flaky test_refresh_lock_cleared_by_another_replica_during_refresh",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ClickHouse/ClickHouse",
    "source_uri": "https://github.com/ClickHouse/ClickHouse",
    "source_version": "HEAD",
    "content_hash": "b3240b64108c22a46dab009a90906c4d62d520e7e6cf46c30c9ab88ea8b6c8d0"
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
        "Harvested/verified timestamp recorded: 2027-01-02T19:10:23.681Z"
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
  "auth_token": "f1d1cc4160d29ee6e08ace3b0f37db46cbf04764ed057b5737685b4dbb1e3ba5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
