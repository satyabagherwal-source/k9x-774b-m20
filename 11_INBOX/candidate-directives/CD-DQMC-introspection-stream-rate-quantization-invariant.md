# Candidate Directive: [CD-DQMC] Introspection Stream Rate-Quantization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "materializeinc-materialize-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T08:24:11.862Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-materializeinc-materialize-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [materializeinc-materialize-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T08:24:11.862Z`  
> **Learning ID**: `LEARN-EVO-materializeinc-materialize-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
High-frequency introspection dataflows and metrics engines MUST quantize/bucket continuous physical metrics (e.g., CPU nanoseconds, scheduling elapsed clocks) at the source expression using discrete modulo truncations before emitting differential traces. Continuous counter differences MUST NOT be fed into differential operators unquantized.

**WHY**:
In a differential streaming engine (such as Timely/Differential Dataflow), every distinct value transition creates an update tuple `(val_old, time, -1)` and `(val_new, time, +1)`. An unrounded monotonically increasing timer or microsecond counter emits records on every clock tick—even on completely idle workers—causing massive streaming operator churn, memory trace explosion, and downstream subscriber saturation (e.g., 22 updates/sec per idle worker vs. 1.2 updates/sec after 10ms quantization).

**WHEN TO APPLY**:
Any reactive, real-time push-based monitoring system, database introspection engine, or reactive UI subscription consuming high-frequency physical hardware telemetry.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Production pattern extracted from console/src/api/materialize/cluster/workerCpu.ts
import { RawBuilder, sql } from "kysely";

/** The unit subscribes round elapsed time down to, in nanoseconds (10 ms). */
export const ELAPSED_UNIT_NS = 10_000_000;

/**
 * Floors cumulative elapsed nanoseconds to ELAPSED_UNIT_NS boundaries.
 * Prevents Differential Dataflow from streaming row updates on every scheduler
 * tick when an operator is effectively idle.
 */
export const roundedElapsedNs = (elapsedNs: RawBuilder<unknown>) =>
  sql<number | null>`(floor(${elapsedNs} / ${sql.lit(ELAPSED_UNIT_NS)}) * ${sql.lit(ELAPSED_UNIT_NS)})::float8`;

export function buildDataflowElapsedQuery() {
  const dataflowIdOfRoot = sql`${sql.ref("a.address")}[1]`;
  const isRootOperator = sql<boolean>`list_length(${sql.ref("a.address")}) = 1`;

  return queryBuilder
    .selectFrom("mz_scheduling_elapsed_raw as r")
    .innerJoin("mz_dataflow_addresses_per_worker as a", (join) =>
      join.onRef("a.id", "=", "r.id").onRef("a.worker_id", "=", "r.worker_id")
    )
    .where(isRootOperator)
    .groupBy([dataflowIdOfRoot, "r.worker_id"])
    .select([
      sql`'elapsed'`.as("kind"),
      sql`${dataflowIdOfRoot}::text`.as("dataflowId"),
      sql`${sql.ref("r.worker_id")}::int4`.as("workerId"),
      roundedElapsedNs(sql`count(*)`).as("elapsedNs"),
    ]);
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Streaming raw, unquantized monotonic counters
export function buildBuggyDataflowElapsedQuery() {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T08:24:12.033Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797841452033",
    "title": "Introspection Stream Rate-Quantization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "materializeinc-materialize-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "94d7885f3e70e5c4c610accd74a7309e8c34b3200646a389a958a5ab2d96d84b"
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
        "Harvested/verified timestamp recorded: 2026-12-21T08:24:12.033Z"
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
  "auth_token": "fd1084ae9e8c13c7ddddefbafe8df708a4672237cc02ec61b52e9444abf8ddb4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
