# Candidate Directive: [CD-STM8] Oracle LOB Driver Output Handler Invariant

<!-- PROVENANCE_START
{
  "source_repository": "oracle-devrel/oracle-ai-developer-hub",
  "source_url": "https://github.com/oracle-devrel/oracle-ai-developer-hub",
  "source_version": "5ea8ccdc",
  "license": "PERMISSIVE_OPEN_SOURCE",
  "timestamp": "2026-12-09T08:15:53.072Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oracle-devrel-oracle-ai-developer-hub",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oracle-devrel/oracle-ai-developer-hub](https://github.com/oracle-devrel/oracle-ai-developer-hub) (Revision: `5ea8ccdc`).  
> **License**: PERMISSIVE_OPEN_SOURCE | **Timestamp**: `2026-12-09T08:15:53.072Z`  
> **Learning ID**: `learn-github-oracle-devrel-oracle-ai-developer-hub`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When initializing an enterprise connection pool or client connection via `python-oracledb`, the application **MUST** register an explicit `outputtypehandler` interceptor on the connection or cursor to convert `DB_TYPE_CLOB` to `DB_TYPE_LONG`, `DB_TYPE_BLOB` to `DB_TYPE_LONG_RAW`, and `DB_TYPE_JSON` to native strings. Furthermore, reading code **MUST NOT** assume LOBs return pure strings without an explicit `hasattr(val, "read")` safety fallback.

**WHY**:
Default Oracle drivers return LOB locators (pointers to the database temporary tablespace) instead of in-memory byte/string sequences. If an unbuffered cursor is closed or released back to the connection pool before `.read()` is evaluated, the pointer becomes invalid, raising `oracledb.InterfaceError: LOB locator is invalid`. Conversely, holding thousands of unread LOB locators open exhausts Oracle server temporary tablespaces and blocks thread garbage collection.

**WHEN TO APPLY**:
Every Python backend communicating with Oracle Database 19c/21c/23ai/26ai using `python-oracledb`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from collections.abc import Generator
from contextlib import contextmanager
from typing import Any
import oracledb


def oracle_lob_interceptor(cursor: oracledb.Cursor, metadata: Any) -> Any:
    """Intersects output column mapping, coercing locators directly to memory primitives."""
    if metadata.type_code is oracledb.DB_TYPE_CLOB:
        return cursor.var(oracledb.DB_TYPE_LONG, arraysize=cursor.arraysize)
    if metadata.type_code is oracledb.DB_TYPE_BLOB:
        return cursor.var(oracledb.DB_TYPE_LONG_RAW, arraysize=cursor.arraysize)
    if metadata.type_code is oracledb.DB_TYPE_JSON:
        return cursor.var(str, arraysize=cursor.arraysize)


@contextmanager
def acquire_safe_connection(
    pool: oracledb.ConnectionPool,
) -> Generator[oracledb.Connection, None, None]:
    connection = pool.acquire()
    connection.outputtypehandler = oracle_lob_interceptor
    try:
        yield connection
    finally:
        pool.release(connection)


def unpack_column_value(value: Any) -> Any:
    """Secondary defense-in-depth: unpack unexpected locators or binary buffers."""
    if hasattr(value, "read"):
        content = value.read()
        if isinstance(content, bytes):
            return content.decode("utf-8")
        return content
    return value
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Naked query on Oracle connection pool without outputtypehandler.
# Yields raw LOB locator; fails immediately after cursor context exit.
with pool.acquire() as conn:
    with conn.cursor() as cur:
        cur.execute("SELECT large_payload_clob FROM system_events")
        row = cur.fetchone()
        lob_locator = row[0]
# Outside cursor block:
data = lob_locator.read()  # CRASH: oracledb.DatabaseError / DPI-1040: LOB was closed!
```

**VERIFICATION METHOD**:
Integration test executing `SELECT TO_CLOB('test_data') FROM DUAL`. Assert `isinstance(result, str)` is `True` directly from `cursor.fetchone()[0]` without invoking `.read()`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:15:53.072Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804153072",
    "title": "Oracle LOB Driver Output Handler Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oracle-devrel/oracle-ai-developer-hub",
    "source_uri": "https://github.com/oracle-devrel/oracle-ai-developer-hub",
    "source_version": "HEAD",
    "content_hash": "a8b5dd11efd52f38c7e0a3bd1f5ed73985380d60d6ce65fdc1a6a9f95bc094ed"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:15:53.072Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "689cfe32195348a4424ec5e43b0f918ad42350830a06dc3cd73e1b8d7c03a34e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
