# Candidate Directive: [CD-DMMS] Upfront Predicate Pushdown Across CTE Union Branches

<!-- PROVENANCE_START
{
  "source_repository": "MaterializeInc/materialize",
  "source_url": "https://github.com/MaterializeInc/materialize",
  "source_version": "b60d5c5e",
  "license": "NOASSERTION",
  "timestamp": "2026-12-21T08:24:06.868Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-materializeinc-materialize",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MaterializeInc/materialize](https://github.com/MaterializeInc/materialize) (Revision: `b60d5c5e`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-21T08:24:06.868Z`  
> **Learning ID**: `learn-github-materializeinc-materialize`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When building complex relational queries spanning multiple Common Table Expressions (CTEs) that culminate in heavy analytical operations (such as Top-1 / `DISTINCT ON` window aggregations), filters on partitioning keys (e.g., `cluster_id`, `tenant_id`) MUST be explicitly pushed down into every branch of underlying `UNION` CTE definitions, rather than applied in outer queries or final join clauses.

**WHY**:
Relational query planners frequently fail to push outer selection predicates across CTE borders containing `UNION` / `UNION ALL` boundaries when recursive or shared CTE reuse optimization is active. When the predicate is omitted inside the CTE, the engine performs expensive full-fleet metric scans, full-table disk joins, and top-1 ranking over all cluster entities before discarding irrelevant partitions at the terminal projection.

**WHEN TO APPLY**:
Multi-tenant analytics queries, SQL builders generating CTE pipelines (e.g., Kysely, SeaORM, Diesel), and high-frequency monitoring views.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Production pattern extracted from console/src/api/materialize/cluster/replicaUtilizationHistory.ts
export function buildReplicaUtilizationHistoryQuery({
  clusterIds,
  bucketSizeMs,
  startDate,
}: ReplicaUtilizationHistoryParameters) {
  return queryBuilder.with("replica_history", (qb) => {
    let history = qb
      .selectFrom("mz_cluster_replica_history")
      .select(["replica_id", "cluster_id", "size"]);

    let current = qb
      .selectFrom("mz_cluster_replicas")
      .select(["id as replica_id", "cluster_id", "size"]);

    // CRITICAL: Push the filter into BOTH union branches up front.
    // Otherwise, the optimizer evaluates all five Top-1 passes over the whole fleet.
    if (clusterIds !== undefined && clusterIds.length > 0) {
      history = history.where("cluster_id", "in", clusterIds);
      current = current.where("cluster_id", "in", clusterIds);
    }
    return history.union(current);
  })
  .with("replica_metrics_history", (qb) => {
    return qb
      .selectFrom("replica_history as r")
      .innerJoin("mz_cluster_replica_sizes as s", "r.size", "s.size")
      .innerJoin("mz_cluster_replica_metrics_history as m", "m.replica_id", "r.replica_id")
      // Scoped execution allows index joins only on filtered replicas
      .select(["m.occurred_at", "m.replica_id", "r.size"]);
  });
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Delaying partition filtering to the outer query
export function buildUnoptimizedQuery(clusterIds: string[]) {
  return queryBuilder
    .with("replica_history", (qb) => {
      // Scans every cluster replica across entire enterprise fleet
      return qb
        .selectFrom("mz_cluster_replica_history")
        .select(["replica_id", "cluster_id"])
        .union(qb.selectFrom("mz_cluster_replicas").select(["id as replica_id", "cluster_id"]));
    })
    // CTE evaluates fleet-wide aggregations here...
    .selectFrom("huge_aggregated_cte")
    // Filter applied too late; billions of tuples already processed
    .where("cluster_id", "in", clusterIds);
}
```

**VERIFICATION METHOD**:
Execute an EXPLAIN plan verification test asserting that the scan operators on `mz_cluster_replica_history` and `mz_cluster_replica_metrics_history` contain the pushed-down filter predicates:
```rust
#[mz_ore::test]
fn test_query_plan_predicate_pushdown() {
    let plan = explain_sql("SELECT ... WHERE cluster_id = 'c123'");
    assert!(
        plan.contains("Scan mz_cluster_replica_history filter=(cluster_id = 'c123')"),
        "Predicate failed to push down into CTE union: {plan}"
    );
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T08:24:06.867Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797841446867",
    "title": "Upfront Predicate Pushdown Across CTE Union Branches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MaterializeInc/materialize",
    "source_uri": "https://github.com/MaterializeInc/materialize",
    "source_version": "HEAD",
    "content_hash": "8ec5bef1dfe1e706c74ceef282f63c4b581ed6bd60fec04b65cd7ebfc2502f16"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-21T08:24:06.867Z"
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
  "auth_token": "51ce94542e040655e19b4a866760ae7c1fcb4cd985d3f7b6a214c67d1048abd6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
