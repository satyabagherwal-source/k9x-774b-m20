# Candidate Directive: [CD-4W5B] Inode-Verified Non-Mutating Storage Preflight Invariant

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T08:46:20.969Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T08:46:20.969Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:46:21.116Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620381116",
    "title": "Inode-Verified Non-Mutating Storage Preflight Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fb43c8d5bc6da73b719adf6ab063abaf8a7910fb688d74fc4a659cd85e4b5f74"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:46:21.117Z"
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
  "auth_token": "b375d41ab2f8a0efeb0f1e80c2e027678c42bf01fd690b946eced36ff36bf0cc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
