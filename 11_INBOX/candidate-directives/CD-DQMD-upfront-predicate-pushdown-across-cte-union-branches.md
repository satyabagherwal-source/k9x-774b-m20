# Candidate Directive: [CD-DQMD] Upfront Predicate Pushdown Across CTE Union Branches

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T08:24:12.037Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797841452037",
    "title": "Upfront Predicate Pushdown Across CTE Union Branches",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "materializeinc-materialize-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7cae6c61750178cae23e8a31619a1d7ea398df5a91799016892343407a4e91e9"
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
        "Harvested/verified timestamp recorded: 2026-12-21T08:24:12.037Z"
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
  "auth_token": "cff0d88ff46af2f267a44f1734009af3aac3056bfdce493587bc499976b9dae2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
