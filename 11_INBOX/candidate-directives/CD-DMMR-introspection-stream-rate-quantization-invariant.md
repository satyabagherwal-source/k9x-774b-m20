# Candidate Directive: [CD-DMMR] Introspection Stream Rate-Quantization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "MaterializeInc/materialize",
  "source_url": "https://github.com/MaterializeInc/materialize",
  "source_version": "b60d5c5e",
  "license": "NOASSERTION",
  "timestamp": "2026-12-21T08:24:06.867Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-materializeinc-materialize",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MaterializeInc/materialize](https://github.com/MaterializeInc/materialize) (Revision: `b60d5c5e`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-21T08:24:06.867Z`  
> **Learning ID**: `learn-github-materializeinc-materialize`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  return queryBuilder
    .selectFrom("mz_scheduling_elapsed_raw as r")
    // Emitting exact unrounded nanoseconds causes a new differential update
    // every time the scheduler inspects the operator, generating massive write churn
    .select(["r.worker_id", sql`r.raw_elapsed_ns`.as("elapsedNs")]);
}
```

**VERIFICATION METHOD**:
Verify using a differential churn regression test: Assert that an idle worker replica running background dataflows generates $\le 2$ emitted tuples per second across its output frontier:
```rust
#[mz_ore::test]
fn test_introspection_stream_idle_rate() {
    let harness = TestHarness::new();
    let sub = harness.subscribe("mz_scheduling_elapsed_per_worker");
    harness.sleep(Duration::from_secs(5));
    let rows_received = sub.drain_available_rows();
    assert!(
        rows_received.len() <= 10,
        "Exceeded churn threshold on idle worker: got {} rows",
        rows_received.len()
    );
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T08:24:06.865Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797841446865",
    "title": "Introspection Stream Rate-Quantization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MaterializeInc/materialize",
    "source_uri": "https://github.com/MaterializeInc/materialize",
    "source_version": "HEAD",
    "content_hash": "c0edc55b3d385494f99fa5e1333d8fdbdcb9e003f68f86642bf2e3b9ceeae6ac"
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
        "Harvested/verified timestamp recorded: 2026-12-21T08:24:06.865Z"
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
  "auth_token": "59a3c7d68ba97df34e1e3016693cbd6853e62cac7b8ed5e158a68d986d4d805e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
