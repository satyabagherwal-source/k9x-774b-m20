# Candidate Directive: [CD-E3UC] Dedicated-Thread Sibling-File Locking Invariant for Multi-Process Database Initialization

<!-- PROVENANCE_START
{
  "source_repository": "cachix/devenv",
  "source_url": "https://github.com/cachix/devenv",
  "source_version": "16e9fae1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T11:40:26.484Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-cachix-devenv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cachix/devenv](https://github.com/cachix/devenv) (Revision: `16e9fae1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T11:40:26.484Z`  
> **Learning ID**: `learn-github-cachix-devenv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

        let mut lock = fd_lock::RwLock::new(file);
        let _guard = match lock.write() {
            Ok(g) => g,
            Err(e) => {
                let _ = acquired_tx.send(Err(e.to_string()));
                return;
            }
        };

        if acquired_tx.send(Ok(())).is_err() {
            return;
        }

        // Keep lock held until receiver drops release_tx
        let _ = release_rx.recv();
    });

    match acquired_rx.await {
        Ok(Ok(())) => Ok(InitLock { _release: release_tx }),
        Ok(Err(e)) => Err(format!("Lock failure: {e}")),
        Err(_) => Err("Lock sender dropped prematurely".to_string()),
    }
}

pub async fn initialize_database(path: &Path, migrator: &Migrator) -> Result<SqlitePool, String> {
    if let Some(parent) = path.parent() {
        std::fs::create_dir_all(parent).map_err(|e| e.to_string())?;
    }

    // Step 1: Hold the OS flock across initialization and migration
    let _init_lock = acquire_init_lock(path).await?;

    // Step 2: Attempt WAL mode, fallback to DELETE if shared-memory mapping fails (e.g., VirtioFS)
    let pool = match open_pool(path, SqliteJournalMode::Wal).await {
        Ok(p) => p,
        Err(e) if is_shmmap_error(&e) => fall_back_to_delete_mode(path, &e).await?,
        Err(e) => return Err(e.to_string()),
    };

    // Step 3: Handle migration collisions safely without clobbering active DBs
    if let Err(err) = migrator.run(&pool).await {
        if migrate_error_is_busy(&err) {
            // NEVER DELETE ON BUSY: Re-attempt migration once under active lock
            migrator.run(&pool).await.map_err(|e| e.to_string())?;
            return Ok(pool);
        }
        return Err(err.to_string());
    }

    Ok(pool)
}

fn is_shmmap_error(error: &sqlx::Error) -> bool {
    match error {
        sqlx::Error::Database(db_err) => db_err.code().and_then(|c| c.parse::<i32>().ok()) == Some(SQLITE_IOERR_SHMMAP),
        _ => false,
    }
}

fn migrate_error_is_busy(err: &sqlx::migrate::MigrateError) -> bool {
    match err {
        sqlx::migrate::MigrateError::Execute(e) | sqlx::migrate::MigrateError::ExecuteMigration(e, _) => {
            match e {
                sqlx::Error::PoolTimedOut => true,
                sqlx::Error::Database(db_err) => {
                    db_err.code().and_then(|c| c.parse::<i32>().ok()).is_some_and(|code| {
                        matches!(code & 0xff, SQLITE_BUSY | SQLITE_LOCKED) || code == SQLITE_IOERR_DELETE_NOENT
                    })
                }
                _ => false,
            }
        }
        _ => false,
    }
}

async fn open_pool(path: &Path, journal_mode: SqliteJournalMode) -> Result<SqlitePool, sqlx::Error> {
    let options = SqliteConnectOptions::new()
        .filename(path)
        .journal_mode(journal_mode)
        .synchronous(SqliteSynchronous::Normal)
        .busy_timeout(Duration::from_secs(10))
        .create_if_missing(true)
        .foreign_keys(true);

    SqlitePoolOptions::new()
        .max_connections(5)
        .connect_with(options)
        .await
}

async fn fall_back_to_delete_mode(path: &Path, _err: &sqlx::Error) -> Result<SqlitePool, String> {
    remove_sqlite_files(path);
    open_pool(path, SqliteJournalMode::Delete).await.map_err(|e| e.to_string())
}

fn remove_sqlite_files(path: &Path) {
    for suffix in ["", "-wal", "-shm"] {
        let mut file = path.as_os_str().to_owned();
        file.push(suffix);
        let _ = std::fs::remove_file(Path::new(&file));
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Locking primary DB inode inside an async worker thread and deleting on SQLITE_BUSY
pub async fn bad_database_init(path: &Path) {
    // VIOLATION 1: Direct lock on DB file conflicts with SQLite WAL POSIX locks
    let file = std::fs::File::open(path).unwrap();
    // VIOLATION 2: Synchronous blocking lock in Tokio worker thread blocks executor threads!
    nix::fcntl::flock(file.as_raw_fd(), nix::fcntl::FlockArg::LockExclusive).unwrap();

    let pool = SqlitePool::connect(&path.to_string_lossy()).await.unwrap();
    if let Err(e) = migrator.run(&pool).await {
        // VIOLATION 3: Deleting the database on BUSY destroys other processes' data and creates NOENT crashes!
        std::fs::remove_file(path).unwrap(); 
        let fresh_pool = SqlitePool::connect(&path.to_string_lossy()).await.unwrap();
        migrator.run(&fresh_pool).await.unwrap();
    }
}
```

**VERIFICATION METHOD**:
Implement an automated stress test spawning 16 concurrent processes targeting an uninitialized database on a tmpfs path:
```bash
cargo test --package devenv-cache-core -- test_concurrent_cold_init --exact --nocapture
```
Validate that no `SQLITE_IOERR_DELETE_NOENT`, `SQLITE_BUSY`, or panic traces appear in the trace log.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T11:40:26.481Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797853226481",
    "title": "Dedicated-Thread Sibling-File Locking Invariant for Multi-Process Database Initialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cachix/devenv",
    "source_uri": "https://github.com/cachix/devenv",
    "source_version": "HEAD",
    "content_hash": "0e65194a7bf511d64ec19c069f491c036a5e32af69a5f688916eb8a2aa450d38"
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
        "Harvested/verified timestamp recorded: 2026-12-21T11:40:26.482Z"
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
  "auth_token": "ab63d4391b46fa36076a2688f18277e4a53a3365facb5b4dfa08549cb8f3d870"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
