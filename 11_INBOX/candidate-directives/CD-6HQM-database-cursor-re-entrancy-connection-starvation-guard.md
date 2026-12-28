# Candidate Directive: [CD-6HQM] Database Cursor Re-entrancy & Connection Starvation Guard

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage/SQLPage",
  "source_url": "https://github.com/sqlpage/SQLPage",
  "source_version": "32e79de6",
  "license": "MIT",
  "timestamp": "2026-12-28T23:12:03.406Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sqlpage-sqlpage",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage/SQLPage](https://github.com/sqlpage/SQLPage) (Revision: `32e79de6`).  
> **License**: MIT | **Timestamp**: `2026-12-28T23:12:03.406Z`  
> **Learning ID**: `learn-github-sqlpage-sqlpage`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an SQL evaluation pipeline allows nested, row-level SQL queries (e.g., calling `sqlpage.run_sql(query)` inside column projection), the query planner MUST classify queries into streaming vs. buffered execution plans. If a query's projection expressions require a database connection during row processing, the engine MUST buffer the entire outer query's recordset into memory before evaluating row expressions, preventing deadlocks on connection pools of size $N=1$.

**WHY**:
Database connection pools are finite. If statement execution opens an active cursor/stream over connection $C_1$, and row-level evaluation invokes an auxiliary SQL call that attempts to check out a connection from the pool, an application with a pool size of 1 will instantly deadlock. If the pool is shared, concurrent requests executing nested queries will exhaust the pool, precipitating cascading starvation.

**WHEN TO APPLY**:
Any query processing engine, ORM, or database proxy that allows expressions inside a `SELECT` projection to invoke secondary database queries via the same connection pool.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
impl DatabaseQuery {
    /// Inspect the AST before execution to determine if row processing re-enters the pool
    pub(crate) fn must_buffer_rows(&self) -> bool {
        self.computed_columns
            .iter()
            .any(|column| column.value.contains_function(SqlPageFunctionName::run_sql))
    }
}

pub async fn execute_query(
    pool: &DbPool, 
    query: &DatabaseQuery
) -> Result<BoxStream<'static, RowData>, AppError> {
    if query.must_buffer_rows() {
        // Buffer all rows to release the active cursor and connection back to the pool
        let mut conn = pool.acquire().await?;
        let rows: Vec<RowData> = conn.fetch_all(&query.sql, &query.bindings).await?;
        drop(conn); // Connection returned before row-level evaluation starts
        
        Ok(futures::stream::iter(rows).boxed())
    } else {
        // Zero-copy streaming when no re-entrant calls exist in the projection
        let stream = pool.fetch_stream(&query.sql, &query.bindings);
        Ok(stream.boxed())
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Streaming rows while executing inner queries on the same pool
pub async fn execute_bad(pool: &DbPool, query: &DatabaseQuery) {
    let mut stream = pool.fetch_stream(&query.sql);
    while let Some(row) = stream.next().await {
        // DEADLOCK HAZARD: If pool size is 1, run_sql will hang indefinitely
        // waiting for the connection held by stream to be released!
        let nested_data = pool.acquire().await.unwrap().query(&row.subquery).await;
        render(row, nested_data);
    }
}
```

**VERIFICATION METHOD**:
Initialize the application with `DATABASE_URL="sqlite://:memory:?max_connections=1"`. Execute a page containing:
```sql
SELECT 
    name,
    sqlpage.run_sql('SELECT count(*) AS total FROM users') AS stats
FROM departments;
```
Verify the request completes successfully without hitting connection checkout timeouts.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T23:12:03.406Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798499523406",
    "title": "Database Cursor Re-entrancy & Connection Starvation Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage/SQLPage",
    "source_uri": "https://github.com/sqlpage/SQLPage",
    "source_version": "HEAD",
    "content_hash": "d6fb43a711b8a956098c506a37847557029b551c1e5d510c4fc9559ff8125b4f"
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
        "Harvested/verified timestamp recorded: 2026-12-28T23:12:03.406Z"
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
  "auth_token": "2bd8118d6fcc88ad2b383bbed0868969f7018cd6d4ab70eb429203f754f63d50"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
