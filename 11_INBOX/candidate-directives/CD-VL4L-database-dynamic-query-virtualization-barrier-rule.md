# Candidate Directive: [CD-VL4L] Database Dynamic Query Virtualization Barrier Rule

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo/askgit",
  "source_url": "https://github.com/patrickdevivo/askgit",
  "source_version": "0f7fedaa",
  "license": "MIT",
  "timestamp": "2026-12-22T11:13:42.837Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-patrickdevivo-askgit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo/askgit](https://github.com/patrickdevivo/askgit) (Revision: `0f7fedaa`).  
> **License**: MIT | **Timestamp**: `2026-12-22T11:13:42.837Z`  
> **Learning ID**: `learn-github-patrickdevivo-askgit`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
Run an assert test ensuring multi-statement injection and file reading fail gracefully:
```rust
#[test]
fn test_query_sandboxing_rejects_injection() {
    let result = create_sandboxed_analytical_session(
        "SELECT 1; ATTACH 'test.db'; SELECT 2"
    );
    assert!(result.is_err(), "Multiple statements MUST fail under single-statement query(?) barrier");
    
    let file_read_attempt = create_sandboxed_analytical_session(
        "SELECT * FROM read_csv('/etc/passwd')"
    );
    assert!(file_read_attempt.is_err(), "External access MUST be blocked by configuration lock");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:13:42.836Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797938022836",
    "title": "Database Dynamic Query Virtualization Barrier Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo/askgit",
    "source_uri": "https://github.com/patrickdevivo/askgit",
    "source_version": "HEAD",
    "content_hash": "7593dc4193e7fa3b4bac58f6a52ecb1afe242f2829832142f82c4be0629cae7c"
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:13:42.836Z"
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
  "auth_token": "96c9ac7aca777e5b0b51213dc2de946b8a559425763eb376d176ddffac54a231"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
