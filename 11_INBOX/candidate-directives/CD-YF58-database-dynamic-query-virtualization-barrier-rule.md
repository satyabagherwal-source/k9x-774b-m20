# Candidate Directive: [CD-YF58] Database Dynamic Query Virtualization Barrier Rule

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo-askgit-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T11:15:54.823Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-patrickdevivo-askgit-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo-askgit-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T11:15:54.823Z`  
> **Learning ID**: `LEARN-EVO-patrickdevivo-askgit-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an embedded database engine (DuckDB, SQLite) is exposed to ad-hoc, caller-specified analytical queries, the caller's query MUST NOT be executed as a top-level unparameterized script. The query MUST be parameterized and wrapped within a synthesized single-statement table function wrapper (`SELECT * FROM query(?)`), and the database configuration MUST be sealed using `lock_configuration=true` and `enable_external_access=false` prior to statement preparation.

**WHY**:
Allowing callers to pass raw strings to `execute_batch` or `db.execute()` permits arbitrary semicolon-separated statement injection (`SELECT 1; DROP TABLE commits; ATTACH DATABASE '/etc/shadow'`). Wrapping the query string into DuckDB's parameterized `query(?)` primitive ensures:
1. Only a single relational projection can be parsed.
2. DuckDB parser rejects multi-statement payloads and DDL.
3. System configuration commands (`SET`, `ATTACH`, `LOAD`) cannot be executed.

**WHEN TO APPLY**:
All embedded analytical systems (DuckDB, SQLite) querying local datasets, files, or Git repositories from untrusted user inputs or agentic LLM tools.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use duckdb::{Config, Connection, Result};

pub fn create_sandboxed_analytical_session(sql_user_input: &str) -> Result<duckdb::Arrow> {
    anyhow::ensure!(!sql_user_input.contains('\0'), "NUL byte detected in query");

    let config = Config::default()
        .enable_autoload_extension(false)?;
    let db = Connection::open_in_memory_with_flags(config)?;

    // Lock down disk spill, outbound connections, and setting mutations
    db.execute_batch("
        SET temp_directory='';
        SET enable_external_access=false;
        SET lock_configuration=true;
    ")?;

    // query(?) wraps user input as a single parameter, enforcing single SELECT semantics
    let mut stmt = db.prepare("SELECT * FROM query(?)")?;
    let arrow_result = stmt.query_arrow([sql_user_input])?;
    Ok(arrow_result)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct batch execution or raw interpolation of user SQL
// Allows DDL injection, file system writes, and configuration manipulation!
pub fn vulnerable_analytical_session(db: &Connection, sql_user_input: &str) -> Result<()> {
    // Malicious payload: "SELECT * FROM commits; ATTACH 'malicious.db'; COPY ... TO '/tmp/pwn'"
    db.execute_batch(sql_user_input)?; // CATASTROPHIC
    Ok(())
}
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:15:55.052Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797938155052",
    "title": "Database Dynamic Query Virtualization Barrier Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo-askgit-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c8d306906907d9eeee39da83fc931ce1f18ac843e4bc80eeb3808111422f4c55"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:15:55.052Z"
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
  "auth_token": "7049c2e53e4659c5f4260afde95a409ad8bb1eb41f625ae9ef869be2a0a7f847"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
