# Candidate Directive: [CD-KH3D] Empirical Invariant Guard in 04633_async_insert_select_accounting.sh

<!-- PROVENANCE_START
{
  "source_repository": "clickhouse-clickhouse-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T05:15:47.014Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-clickhouse-clickhouse-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clickhouse-clickhouse-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T05:15:47.014Z`  
> **Learning ID**: `LEARN-EVO-clickhouse-clickhouse-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/queries/0_stateless/04633_async_insert_select_accounting.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClickHouse/ClickHouse. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c324fc05`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/queries/0_stateless/04633_async_insert_select_accounting.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
# A slow start can let the limit cut the query short before its block is queued, leaving no wait to
# check. Retry such a run; any other unqueued run is asserted below.
BREAK_PREFIX="test_04633_break_$RANDOM"
for attempt in 1 2 3 4 5; do
    BREAK_ID="${BREAK_PREFIX}_${attempt}"
    ${CLICKHOUSE_CLIENT} --query_id="$BREAK_ID" -q "
        INSERT INTO test_04633_break SELECT number FROM numbers(3)
        SETTINGS async_insert = 1, wait_for_async_insert = 1,
                 async_insert_use_adaptive_busy_timeout = 0,
                 async_insert_busy_timeout_min_ms = 2000, async_insert_busy_timeout_max_ms = 2000,
                 max_execution_time = 1, timeout_overflow_mode = 'break',
                 $PINNED_SETTINGS_SQL
    "
    wait_for_log_rows query_log 1 "
        SELECT count()
        FROM system.query_log
        WHERE event_date >= yesterday() AND event_time >= now() - 600
          AND current_database = currentDatabase() AND type = 'QueryFinish'
          AND query_id = '$BREAK_ID'
    "
    BREAK_STARTED_LATE=$(${CLICKHOUSE_CLIENT} -q "
        SELECT ProfileEvents['AsyncInsertQuery'] = 0 AND ProfileEvents['OverflowBreak'] > 0
        FROM system.query_log
        W
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
BREAK_ID="test_04633_break_$RANDOM"
${CLICKHOUSE_CLIENT} --query_id="$BREAK_ID" -q "
    INSERT INTO test_04633_break SELECT number FROM numbers(3)
    SETTINGS async_insert = 1, wait_for_async_insert = 1,
             async_insert_use_adaptive_busy_timeout = 0,
             async_insert_busy_timeout_min_ms = 2000, async_insert_busy_timeout_max_ms = 2000,
             max_execution_time = 1, timeout_overflow_mode = 'break',

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T05:15:47.204Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797225347204",
    "title": "Empirical Invariant Guard in 04633_async_insert_select_accounting.sh",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "clickhouse-clickhouse-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8d6a2142da6ab973a997d483e7192d374bdacfe4c21d2a199e970e7a663b3ef8"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T05:15:47.205Z"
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
  "auth_token": "8c3f4bfc0c17280df5af8a2d9b40b8f346eabc71bbe46c225452576690dcae7e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
