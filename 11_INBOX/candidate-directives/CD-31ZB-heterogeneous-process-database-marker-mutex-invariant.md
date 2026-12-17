# Candidate Directive: [CD-31ZB] Heterogeneous Process Database-Marker Mutex Invariant

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo-mcp-memory-service-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:09:12.436Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-doobidoo-mcp-memory-service-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo-mcp-memory-service-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:09:12.436Z`  
> **Learning ID**: `LEARN-EVO-doobidoo-mcp-memory-service-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an embedded database (such as SQLite) supports multiple operating degradation tiers (e.g., real ML neural embeddings vs MD5-derived pseudo-hash embeddings), the system MUST NOT rely on in-memory startup checks or non-atomic file reads to establish schema and data compatibility. The storage backend MUST enforce vector mode metadata invariants inside an atomic transactional write barrier (`BEGIN IMMEDIATE` / `BEGIN EXCLUSIVE`) upon opening, refusing mutation if an incompatible engine tier previously touched the database.

**WHY**:
In SQLite-based multi-agent systems, Process A (running without PyTorch/ONNX on fallback hash embeddings) and Process B (running with dense neural models) can mount the same `.db` file concurrently. If degradation state is handled purely at process startup without strict transactional locking, Process B will clear the fallback flag while Process A continues writing hash pseudo-vectors. This mixes incompatible metric spaces within the same vector index, producing corrupted nearest-neighbor calculations.

**WHEN TO APPLY**:
Any application persisting embeddings, compressed representations, or schema-versioned payloads into an embedded shared datastore (SQLite, DuckDB, RocksDB) that supports degraded fallback operating modes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import aiosqlite
import enum

class StorageVectorMode(enum.Enum):
    NEURAL_DENSE = "neural_dense"
    HASH_PSEUDO = "hash_pseudo"

async def initialize_and_verify_vector_mode(
    db: aiosqlite.Connection,
    configured_mode: StorageVectorMode
) -> None:
    """
    Enforces atomic vector space mutual exclusion inside SQLite.
    Prevents concurrent processes with different capabilities from corrupting vector tables.
    """
    # Execute inside immediate transaction to serialize initialization
    await db.execute("BEGIN IMMEDIATE")
    try:
        await db.execute("""
            CREATE TABLE IF NOT EXISTS schema_vector_control (
                singleton_id INTEGER PRIMARY KEY CHECK (singleton_id = 1),
                active_mode TEXT NOT NULL,
                dimension INTEGER NOT NULL,
                updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
            )
        """)
        
        async with db.execute("SELECT active_mode, dimension FROM schema_vector_control WHERE singleton_id = 1") as cursor:
            row = await cursor.fetchone()
            
        if row is None:
            # First initialization sets the irrevocable vector space invariant
            await db.execute(
                "INSERT INTO schema_vector_control (singleton_id, active_mode, dimension) VALUES (1, ?, ?)",
                (configured_mode.value, 384)
            )
        else:
            existing_mode = row[0]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:09:12.646Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494952646",
    "title": "Heterogeneous Process Database-Marker Mutex Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo-mcp-memory-service-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5aad4fa0e213c35e4a3356b68542b823192c82fe7068ff0251e92ccfd99b0688"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-17T08:09:12.646Z"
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
  "auth_token": "bba4a096354ce8c4996fcee1ae76002c8ab7e41fba8176fa36ac276c0ef3d00e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
