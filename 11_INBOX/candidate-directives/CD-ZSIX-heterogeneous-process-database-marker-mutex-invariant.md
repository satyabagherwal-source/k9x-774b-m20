# Candidate Directive: [CD-ZSIX] Heterogeneous Process Database-Marker Mutex Invariant

<!-- PROVENANCE_START
{
  "source_repository": "doobidoo/mcp-memory-service",
  "source_url": "https://github.com/doobidoo/mcp-memory-service",
  "source_version": "53a5293c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T08:06:40.425Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-doobidoo-mcp-memory-service",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [doobidoo/mcp-memory-service](https://github.com/doobidoo/mcp-memory-service) (Revision: `53a5293c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T08:06:40.425Z`  
> **Learning ID**: `learn-github-doobidoo-mcp-memory-service`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            if existing_mode != configured_mode.value:
                # Fatal invariant breach: Incompatible vector topologies detected
                raise RuntimeError(
                    f"Vector Storage Mode Mismatch: Database is locked to '{existing_mode}', "
                    f"but current process runtime initialized with '{configured_mode.value}'. "
                    "Refusing startup to prevent cross-contamination of vector space."
                )
        await db.commit()
    except Exception:
        await db.rollback()
        raise
```

**NEGATIVE CONSTRAINT**:
```python
async def initialize_and_verify_vector_mode_BAD(db, configured_mode):
    # ANTI-PATTERN: Read without write-lock, branch in Python memory, write later.
    # Vulnerable to TOCTOU multi-process races.
    cursor = await db.execute("SELECT marker FROM meta WHERE key = 'hash_fallback'")
    row = await cursor.fetchone()
    
    # Process A and Process B evaluate this simultaneously:
    if row and configured_mode == "neural_dense":
        # Process B deletes the marker, unaware that Process A is actively inserting hash vectors
        await db.execute("DELETE FROM meta WHERE key = 'hash_fallback'")
        await db.commit()
```

**VERIFICATION METHOD**:
Implement a multi-process integration test executing simultaneous operations across differing engine configurations:
```python
import pytest
import asyncio

@pytest.mark.asyncio
async def test_heterogeneous_process_rejection(tmp_path):
    db_file = tmp_path / "shared_memories.db"
    
    # 1. Initialize DB with fallback hash mode
    async with aiosqlite.connect(db_file) as db1:
        await initialize_and_verify_vector_mode(db1, StorageVectorMode.HASH_PSEUDO)
        
    # 2. Open DB with neural dense mode - must reject immediately
    async with aiosqlite.connect(db_file) as db2:
        with pytest.raises(RuntimeError, match="Vector Storage Mode Mismatch"):
            await initialize_and_verify_vector_mode(db2, StorageVectorMode.NEURAL_DENSE)
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:06:40.425Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494800425",
    "title": "Heterogeneous Process Database-Marker Mutex Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "doobidoo/mcp-memory-service",
    "source_uri": "https://github.com/doobidoo/mcp-memory-service",
    "source_version": "HEAD",
    "content_hash": "41f4bcccce1801d26a3c970e7ec798e22da4d77df8bf4190fd226c8f30d3011d"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:06:40.425Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ed80c4cfe9418739f077f370f224399a23a5e1584c3b0e9318672178b25ffe15"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
