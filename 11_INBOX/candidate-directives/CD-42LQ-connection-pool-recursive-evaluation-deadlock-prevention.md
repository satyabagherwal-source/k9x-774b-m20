# Candidate Directive: [CD-42LQ] Connection Pool Recursive Evaluation Deadlock Prevention

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage/SQLPage",
  "source_url": "https://github.com/sqlpage/SQLPage",
  "source_version": "49c24ae3",
  "license": "MIT",
  "timestamp": "2026-12-16T08:50:19.310Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sqlpage-sqlpage",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage/SQLPage](https://github.com/sqlpage/SQLPage) (Revision: `49c24ae3`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:50:19.310Z`  
> **Learning ID**: `learn-github-sqlpage-sqlpage`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an asynchronous service processes a streaming database cursor, it MUST NOT initiate a secondary query on the same connection pool if the pool's max size can be saturated by pending stream consumers. Any query whose projection contains nested, deferred, or sub-query evaluators (such as dynamic nested SQL functions) MUST buffer all cursor results into memory (`must_buffer_rows`) and release the database connection handle before executing dependent nested statements.

**WHY**:
In asynchronous runtimes, consuming a query row stream retains a checkout lease on a database connection until the stream yields `None`. If the processing of an individual row calls an evaluation hook that checks out *another* connection from the pool (e.g., executing `sqlpage.run_sql(...)`), and the system is under concurrent load where all pool connections are held open by top-level streams waiting for child queries, the application enters an unrecoverable circular wait (Deadlock via Pool Starvation).

**WHEN TO APPLY**:
All systems supporting SQL user-defined functions (UDFs), streaming ORMs, GraphQL resolvers, or event loops where stream consumers execute secondary nested IO queries against the same resource pool.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct DatabaseQuery {
    pub sql: String,
    pub computed_columns: Box<[OutputColumn<RowExpr>]>,
}

impl DatabaseQuery {
    /// INVARIANT: Statically inspect AST for nested execution hooks before executing query
    pub fn must_buffer_rows(&self) -> bool {
        self.computed_columns
            .iter()
            .any(|col| col.value.contains_function(SqlPageFunctionName::run_sql))
    }
}

pub async fn execute_query_stream<'a>(
    pool: &'a sqlx::AnyPool,
    query: &'a DatabaseQuery,
) -> anyhow::Result<Pin<Box<dyn Stream<Item = Result<DbRow, Error>> + 'a>>> {
    if query.must_buffer_rows() {
        // 1. Check out connection, execute, and drain entire result into RAM
        let rows: Vec<DbRow> = sqlx::query(&query.sql).fetch_all(pool).await?;
        // 2. Connection is dropped and returned to pool HERE
        // 3. Return stream over in-memory vector; child run_sql calls now can acquire connections freely
        Ok(Box::pin(tokio_stream::iter(rows.into_iter().map(Ok))))
    } else {
        // Safe to stream directly: no nested queries will be invoked per row
        Ok(Box::pin(sqlx::query(&query.sql).fetch(pool)))
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Streaming rows directly while executing child queries inline per row
let mut stream = sqlx::query("SELECT id FROM users").fetch(&pool); // Holds Conn A
while let Some(row) = stream.next().await {
    // DEADLOCK HAZARD: If concurrency = pool_size, every task holds Conn A 
    // and blocks permanently waiting for Conn B here!
    let details = sqlx::query("SELECT * FROM profiles WHERE user_id = ?")
        .fetch_one(&pool) // Requests Conn B
        .await?;
}
```

**VERIFICATION METHOD**:
Run stress tests configuring a database connection pool limit of 1 (`max_connections=1`). Execute a nested script (`SELECT sqlpage.run_sql('SELECT 1')`). Compliance is verified if the test terminates successfully without timing out or deadlocking.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:50:19.310Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411019310",
    "title": "Connection Pool Recursive Evaluation Deadlock Prevention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage/SQLPage",
    "source_uri": "https://github.com/sqlpage/SQLPage",
    "source_version": "HEAD",
    "content_hash": "133536544f2410caebd6198b58a45e7d4e66c83b0b19eeb460ebc036a7f4a519"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:50:19.310Z"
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
  "auth_token": "116fbc3924e2d65eb014295271a84911d7d101ad0d2a414fbe2a6f545d1f0515"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
