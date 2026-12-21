# Candidate Directive: [CD-F42P] Dedicated-Thread Sibling-File Locking Invariant for Multi-Process Database Initialization

<!-- PROVENANCE_START
{
  "source_repository": "cachix-devenv-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T11:41:13.215Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cachix-devenv-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cachix-devenv-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T11:41:13.215Z`  
> **Learning ID**: `LEARN-EVO-cachix-devenv-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When initializing and migrating an embedded SQLite database shared across concurrent processes, an application MUST NOT acquire an OS file lock directly on the SQLite database file (`.db`), and MUST NOT execute blocking file locks directly within an asynchronous runtime worker thread. The application MUST acquire an exclusive flock on an isolated sibling lockfile (e.g., `<dbname>.init.lock`) executed inside an isolated, dedicated OS thread (`std::thread::spawn`), communicating state back to the async runtime via oneshot/mpsc channels. Furthermore, if database migration encounters `SQLITE_BUSY`, `SQLITE_LOCKED`, or `SQLITE_IOERR_DELETE_NOENT`, the application MUST NOT delete or recreate database files on disk.

**WHY**:
1. SQLite internally manages its own complex POSIX record locks and WAL shared-memory (`-shm`) mappings on the primary database file. Acquiring an application-level `flock` or `fcntl` lock on the same inode conflicts with SQLite's internal locking mechanisms, triggering undefined locking states or immediate failure on network filesystems.
2. Invoking blocking `flock` on a Tokio async worker thread starves the runtime executor thread pool. If an async task holding an I/O resource awaits lock acquisition on a saturated worker thread, deadlocks occur.
3. During concurrent cold process starts, if process A creates the database and process B hits `SQLITE_BUSY` while attempting migration, deleting the database out of desperation drops the files from underneath process A, leading to unrecoverable `SQLITE_IOERR_DELETE_NOENT` and corrupted WAL state.

**WHEN TO APPLY**:
Apply to all multi-process, multi-threaded CLI tools, language runtimes, and local developer daemons embedding SQLite/DuckDB on Linux, macOS, and containerized mount environments (VirtioFS, 9p, NFS).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::OpenOptions;
use std::path::{Path, PathBuf};
use std::time::Duration;
use sqlx::sqlite::{SqliteConnectOptions, SqliteJournalMode, SqlitePool, SqlitePoolOptions, SqliteSynchronous};
use sqlx::migrate::Migrator;
use libsqlite3_sys::{SQLITE_BUSY, SQLITE_IOERR_DELETE_NOENT, SQLITE_IOERR_SHMMAP, SQLITE_LOCKED};

pub struct InitLock {
    _release: std::sync::mpsc::Sender<()>,
}

fn init_lock_path(db_path: &Path) -> PathBuf {
    let mut path = db_path.as_os_str().to_owned();
    path.push(".init.lock");
    PathBuf::from(path)
}

pub async fn acquire_init_lock(db_path: &Path) -> Result<InitLock, String> {
    let lock_path = init_lock_path(db_path);
    let (acquired_tx, acquired_rx) = tokio::sync::oneshot::channel();
    let (release_tx, release_rx) = std::sync::mpsc::channel();

    // Spawn on OS thread to guarantee Tokio workers are NEVER blocked
    std::thread::spawn(move || {
        let file = match OpenOptions::new()
            .create(true)
            .read(true)
            .write(true)
            .truncate(false)
            .open(&lock_path) {
                Ok(f) => f,
                Err(e) => {
                    let _ = acquired_tx.send(Err(e.to_string()));
                    return;
                }
            };

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T11:41:13.436Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797853273436",
    "title": "Dedicated-Thread Sibling-File Locking Invariant for Multi-Process Database Initialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cachix-devenv-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "05d5ab0f701b2c961e77ca26c1290e5fcf209d9331708e00d296c787f532257f"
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
        "Harvested/verified timestamp recorded: 2026-12-21T11:41:13.437Z"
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
  "auth_token": "6b278f2aaf5056186ea635dad3e8cb5020d98c65d5816146c21ba1d352ec9596"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
