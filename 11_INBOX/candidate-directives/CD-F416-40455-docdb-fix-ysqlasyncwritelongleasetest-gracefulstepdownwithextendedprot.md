# Candidate Directive: [CD-F416] [#40455] DocDB: Fix YSqlAsyncWriteLongLeaseTest.GracefulStepDownWithExtendedProt

<!-- PROVENANCE_START
{
  "source_repository": "yugabyte-yugabyte-db-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T19:30:25.781Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yugabyte-yugabyte-db-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yugabyte-yugabyte-db-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T19:30:25.781Z`  
> **Learning ID**: `LEARN-EVO-yugabyte-yugabyte-db-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/yb/integration-tests/async_writes-test.cc`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yugabyte/yugabyte-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `094b5787`: [#40455] DocDB: Fix YSqlAsyncWriteLongLeaseTest.GracefulStepDownWithExtendedProtegeSyncWait startup election stalls. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/yb/integration-tests/async_writes-test.cc`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c
// Verified production-grade fix pattern:
    // can briefly be empty. Wait for the single leader to settle. A leader that replaced another
    // is not ready (as GetLeaderIdx requires) until the old leader's lease expires.
          return tablets.size() == 1 && tablets[0]->IsLeaderAndReady();
        MonoDelta(30s) * kTimeMultiplier + FLAGS_leader_lease_duration_ms * 1ms,
        Format("Wait for a single ready leader for table $0", table_name)));
  // Raise only once the leader exists; earlier it would delay a failed first election by 100
  // heartbeat periods.
  ANNOTATE_UNPROTECTED_WRITE(FLAGS_leader_failure_max_missed_heartbeat_periods) = 100;
  // Keep the leader while the followers are delayed. Raised only once the tablet has a leader, so a
  // failed first election is not delayed by 100 heartbeat periods.
  ASSERT_OK(cluster_->SetFlagOnTServers("leader_failure_max_missed_heartbeat_periods", "100"));
  // Keep the paused followers from electing; a protege that lost an election rejects the stepdown.
  // This skips failure-driven elections cluster-wide until the stepdown completes. Set only now:
  // a raised leader_failure_max_missed_heartbeat_periods would also stall elections that fail
  // while tablets are c
```

**NEGATIVE CONSTRAINT**:
```c
// Induced defect failure mode:
DECLARE_bool(quick_leader_election_on_create);
    // can briefly be empty. Wait for the single leader to settle.
          return tablets.size() == 1;
        30s, Format("Wait for a single leader for table $0", table_name)));
  ANNOTATE_UNPROTECTED_WRITE(FLAGS_leader_failure_max_missed_heartbeat_periods) = 100;
    options->extra_tserver_flags.push_back("--leader_failure_max_missed_heartbeat_periods=100");
    ANNOTATE_UNPROTECTED_WRITE(FLAGS_leader_failure_max_missed_heartbeat_periods) = 100;
    // Speed up test start up.
    ANNOTATE_UNPROTECTED_WRITE(FLAGS_quick_leader_election_on_create) = true;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `094b5787` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T19:30:25.960Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797535825960",
    "title": "[#40455] DocDB: Fix YSqlAsyncWriteLongLeaseTest.GracefulStepDownWithExtendedProt",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "yugabyte-yugabyte-db-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0338c1a67485abec4e5600c107287132ae36ff765ecbaf7c8ce7e6ed4045fe14"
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
        "Harvested/verified timestamp recorded: 2026-12-17T19:30:25.961Z"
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
  "auth_token": "880faa3cc8c336efef87e66ce2bae1ebcc0ef29ba34d34807a91e9c8f2d91ade"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
