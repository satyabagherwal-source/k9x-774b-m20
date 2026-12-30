# Candidate Directive: [CD-2S9T] Inode-Verified Non-Mutating Storage Preflight Invariant

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "561a0d32",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T08:44:42.785Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `561a0d32`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T08:44:42.785Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:  
Before initializing any persistent transactional storage engine (e.g., SQLite, RocksDB, DuckDB) or applying schema migrations, the runtime MUST inspect the raw file header using an out-of-process or read-only capability-isolated probe verified by filesystem device and inode IDs (`dev`/`ino`). The host process MUST NOT open a read-write handle or trigger WAL/journal recovery on databases that exhibit schema versions higher than the compiled runtime capability.

**WHY**:  
Opening a newer SQLite database with standard connection flags—even under read-only mode in standard configurations—can inadvertently touch the file, invalidate or delete newer WAL (`-wal`) and shared memory (`-shm`) indexes, trigger implicit rollbacks of transactions created by newer software versions, or misdiagnose an intentional forward-version schema as database corruption.

**WHEN TO APPLY**:  
In all client-side, embedded, or multi-tenant desktop and CLI applications where databases can be shared, upgraded, downgraded, or accessed across multiple process boundaries or tool versions.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[cfg(unix)]
use std::os::unix::fs::MetadataExt;
use std::fs::File;
use std::io::{self, Read, Seek, SeekFrom};
use std::path::Path;

pub const LATEST_SUPPORTED_SCHEMA_VERSION: u32 = 4;
const SQLITE_HEADER_SIZE: usize = 100;
const USER_VERSION_OFFSET: u64 = 60;

#[derive(Debug)]
pub enum StoragePreflightError {
    UnsupportedSchemaVersion { found: u32, supported: u32 },
    CorruptedHeader(String),
    InoMismatch,
    Io(io::Error),
}

/// Safely inspects the SQLite user_version without mutating or locking the database.
pub fn inspect_sqlite_version_safe(path: &Path) -> Result<u32, StoragePreflightError> {
    let mut file = File::open(path).map_err(StoragePreflightError::Io)?;
    
    // Inode invariant: Verify descriptor points to the expected file metadata
    #[cfg(unix)]
    {
        let expected_meta = std::fs::metadata(path).map_err(StoragePreflightError::Io)?;
        let fd_meta = file.metadata().map_err(StoragePreflightError::Io)?;
        if (expected_meta.dev(), expected_meta.ino()) != (fd_meta.dev(), fd_meta.ino()) {
            return Err(StoragePreflightError::InoMismatch);
        }
    }

    let mut header = [0u8; SQLITE_HEADER_SIZE];
    if file.read_exact(&mut header).is_err() {
        return Err(StoragePreflightError::CorruptedHeader("File shorter than 100 bytes".into()));
    }

    if &header[0..16] != b"SQLite format 3\0" {
        return Err(StoragePreflightError::CorruptedHeader("Invalid magic bytes".into()));
    }

    file.seek(SeekFrom::Start(USER_VERSION_OFFSET))
        .map_err(StoragePreflightError::Io)?;
    let mut version_bytes = [0u8; 4];
    file.read_exact(&mut version_bytes)
        .map_err(StoragePreflightError::Io)?;

    let found_version = u32::from_be_bytes(version_bytes);
    if found_version > LATEST_SUPPORTED_SCHEMA_VERSION {
        return Err(StoragePreflightError::UnsupportedSchemaVersion {
            found: found_version,
            supported: LATEST_SUPPORTED_SCHEMA_VERSION,
        });
    }

    Ok(found_version)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct initialization without preflight.
// This triggers SQLite journal rollback, truncates WAL logs of newer binaries,
// and reports a version mismatch as SQLITE_CORRUPT or panics inside migrations.
let conn = rusqlite::Connection::open(&db_path).unwrap();
let user_version: u32 = conn.query_row("PRAGMA user_version;", [], |r| r.get(0)).unwrap();
if user_version > LATEST_SUPPORTED_SCHEMA_VERSION {
    // Too late: The SQLite driver has already modified WAL headers or created -shm files!
    panic!("Unsupported database version!");
}
```

**VERIFICATION METHOD**:
Verify using an automated integration test: Initialize a valid database, overwrite its user_version bytes at offset `60..64` to `LATEST + 1`, and attempt opening it via CLI commands. Assert exit code matches exit classification (Exit 5 `StorageError::UnsupportedSchemaVersion`), assert that the file SHA-256 remains identical before and after invocation, and ensure no `-wal` or `-shm` sidecars are generated.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:44:42.783Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620282783",
    "title": "Inode-Verified Non-Mutating Storage Preflight Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "71e98e668121118b348a298595b4bb7b78bdbdfd34acee1e35ab3589a1f6d63d"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:44:42.783Z"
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
  "auth_token": "3220d315f0a2ffb8574d17d1c6eb56f366e0510930d87995d14df05ebdf8dc16"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
