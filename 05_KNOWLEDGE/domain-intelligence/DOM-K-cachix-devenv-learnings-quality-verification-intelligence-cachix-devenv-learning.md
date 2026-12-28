# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: cachix-devenv-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "cachix-devenv-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T18:13:07.245Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cachix-devenv-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cachix-devenv-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T18:13:07.245Z`  
> **Learning ID**: `LEARN-EVO-cachix-devenv-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from cachix-devenv-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/cachix-devenv-learnings.md`  
> **Source**: github ([https://github.com/cachix/devenv](https://github.com/cachix/devenv))  
> **Source Version**: `3e7e6941`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T18:12:46.018Z  
> **Learning ID**: `learn-github-cachix-devenv`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): cachix/devenv

> **Canonical Artifact**: `07_PROJECT_LEARNING/cachix-devenv-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/cachix/devenv](https://github.com/cachix/devenv))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T18:12:45.895Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `cachix/devenv`
- **Description**: Fast, Declarative, Reproducible, and Composable Developer Environments using Nix
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 7918 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `devenv-cache-core/src/db.rs`
```
use crate::error::{CacheError, CacheResult};
use libsqlite3_sys::{
    SQLITE_BUSY, SQLITE_CORRUPT, SQLITE_IOERR_DELETE_NOENT, SQLITE_IOERR_SHMMAP, SQLITE_LOCKED,
    SQLITE_NOTADB,
};
use sqlx::migrate::{MigrateError, Migrator};
use sqlx::sqlite::{
    SqliteConnectOptions, SqliteJournalMode, SqlitePool, SqlitePoolOptions, SqliteSynchronous,
};
use std::fs::OpenOptions;
use std::path::{Path, PathBuf};
use std::time::Duration;
use tracing::{debug, error, trace, warn};

/// Database connection manager
#[derive(Debug, Clone)]
pub struct Database {
    pool: SqlitePool,
    recovered_path: Option<PathBuf>,
}

impl Database {
    /// Create a new database connection with the given path and run migrations
    ///
    /// * `path` - Path to the SQLite database file
    /// * `migrator` - The migrator containing database migrations to apply
    pub async fn new(path: PathBuf, migrator: &Migrator) -> CacheResult<Self> {
        if let Some(parent) = path.parent() {
            std::fs::create_dir_all(parent)?;
        }

        // Serialize create + migrate across processes. Concurrent cold
        // `devenv shell` entries race on this window: SQLite's busy timeout does
        // not serialize the whole migration sequence, and SQLx's SQLite
        // migration lock is a no-op. A migration error used to delete the
        // database out from under the process that created it (#3133).
        let _init_lock = acquire_init_lock(&path).await?;

        trace!("Running migrations");

        // Try WAL journal mode first, falling back to DELETE (the default) on
        // SQLITE_IOERR_SHMMAP. WAL is preferred for concurrency, but requires
        // shared-memory support the VFS doesn't always have (e.g. some
        // virtiofs/9p/network mounts). See
        // https://github.com/cachix/devenv/issues/2947.
        let mut recovered_path = None;
        let pool = match open_pool(&path, SqliteJournalMode::Wal).await {
            Ok(pool) => pool,
            Err(e) if is_shmmap_error(&e) => fall_back_to_delete_mode(&path, &e).await?,
            Err(e) if is_corruption_error(&e) => {
                error!(
                    error = %e,
                    path = %path.display(),
                    "Database file is corrupt on open. Attempting to recreate the database."
                );
                recovered_path = Some(path.clone());
                remove_sqlite_files(&path);
                open_pool_with_fallback(&path).await?
            }
            Err(e) => return Err(CacheError::Database(e)),
        };

        if let Err(err) = migrator.run(&pool).await {
            // Same shm-mmap failure, just surfacing during migration instead of
            // at connect time (SQLite can defer opening the `-shm` file until
            // the first real transaction).
            if migrate_error_is_shmmap(&err) {
                pool.close().await;
                let pool = fall_back_to_delete_mode(&path, &err).await?;
                migrator
                    .run(&pool)
                    .await
                    .map_err(|e| CacheError::Database(e.into()))?;
                return Ok(Self {
                    pool,
                    recovered_path,
                });
            }

            // A lock/busy error means another connection is using the file.
            // Never delete it — that is how concurrent cold entry turned a
            // recoverable SQLITE_BUSY into SQLITE_IOERR_DELETE_NOENT (#3133).
            if migrate_error_is_busy(&err) {
                warn!(
                    error = %err,
                    path = %path.display(),
                    "database locked during migration, retrying without recreating"
                );
                migrator
                    .run(&pool)
                    .await
                    .map_err(|e| CacheError::Database(e.into()))?;
                return Ok(Self {
                    pool,
                    recovered_path,
                });
            }

            // Some other migration failure (corruption, a partially-applied
            // prior migration run, etc). Delete and recreate once. No other
            // process is in Database::new while we hold the init lock; this
            // remains last-resort recovery if a process that already opened
            // the pool is still using the file.
            error!(error = %err, "Failed to migrate the database. Attempting to recreate the database.");
            if migrate_error_sqlx(&err).is_some_and(is_corruption_error) {
                recovered_path = Some(path.clone());
            }
            pool.close().await;
            remove_sqlite_files(&path);

            let new_pool = open_pool_with_fallback(&path).await?;
            if let Err(e) = migrator.run(&new_pool).await {
                error!("Migration failed after recreating database: {}", e);
                return Err(CacheError::Database(e.into()));
            }
            return Ok(Self {
                pool: new_pool,
                recovered_path,
            });
        }

        Ok(Self {
            pool,
            recovered_path,
        })
    }

    /// Recreate a corrupt database file under the init lock.
    ///
    /// Checks `PRAGMA integrity_check(1)` and migrations first so that if
    /// another process already recreated a healthy database while we waited
    /// for the lock, we reuse it instead of deleting it again.
    pub async fn recreate_if_corrupt(path: PathBuf, migrator: &Migrator) -> CacheResult<Self> {
        if let Some(parent) = path.parent() {
            std::fs::create_dir_all(parent)?;
        }

        let _init_lock = acquire_init_lock(&path).await?;

        match open_pool_with_fallback(&path).await {
            Ok(pool) => {
                match sqlx::query_scalar::<_, String>("PRAGMA integrity_check(1)")
                    .fetch_one(&pool)
                    .await
                {
                    Ok(res) if res.eq_ignore_ascii_case("ok") => match migrator.run(&pool).await {
                        Ok(()) => {
                            return Ok(Self {
                                pool,
                                recovered_path: None,
                            });
                        }
                        Err(err) if migrate_error_is_shmmap(&err) => {
                            pool.close().await;
                            let pool = fall_back_to_delete_mode(&path, &err).await?;
                            migrator
                                .run(&pool)
                                .await
                                .map_err(|e| CacheError::Database(e.into()))?;
                            return Ok(Self {
                                pool,
                                recovered_path: None,
                            });
                        }
                        Err(err) if migrate_error_sqlx(&err).is_some_and(is_corruption_error) => {
                            pool.close().await;
                        }
                        Err(err) => {
                            pool.close().await;
                            return Err(CacheError::Database(err.into()));
                        }
                    },
                    Ok(_) => {
                        pool.close().await;
                    }
                    Err(e) if is_corruption_error(&e) => {
                        pool.close().await;
                    }
                    Err(e) => {
                        pool.close().await;
                        return Err(CacheError::Database(e));
                    }
                }
            }
            Err(CacheError::Database(ref e)) if is_corruption_error(e) => {}
            Err(e) => return Err(e),
        }

        remove_sqlite_files(&path);
        let pool = open_pool_with_fallback(&path).await?;
        if let Err(err) = migrator.run(&pool).await {
            if migrate_error_is_shmmap(&err) {
                pool.close().await;
                let pool = fall_back_to_delete_mode(&path, &err).await?;
                migrator
                    .run(&pool)
                    .await
                    .map_err(|e| CacheError::Database(e.into()))?;
                return Ok(Self {
                    pool,
                    recovered_path: Some(path),
                });
            }
            error!(
                "Migration failed after recreating corrupt database: {}",
                err
            );
            return Err(CacheError::Database(err.into()));
        }

        Ok(Self {
            pool,
            recovered_path: Some(path),
        })
    }

    /// Only the caller that actually replaced a corrupt file reports recovery.
    pub fn recovered_path(&self) -> Option<&Path> {
        self.recovered_path.as_deref()
    }

    /// Get a reference to the connection pool
    pub fn pool(&self) -> &SqlitePool {
        &self.pool
    }

    /// Close the database connection
    pub async fn close(self) {
        self.pool.close().await;
    }
}

/// Connections kept open per `Database`. Also referenced by tests that need to
/// force real contention on the pool.
const MAX_CONNECTIONS: u32 = 5;

async fn open_pool(
    path: &Path,
    journal_mode: SqliteJournalMode,
) -> Result<SqlitePool, sqlx::Error> {
    let options = SqliteConnectOptions::new()
        .filename(path)
        .journal_mode(journal_mode)
        .synchronous(SqliteSynchronous::Normal)
        .busy_timeout(Duration::from_secs(10))
        .create_if_missing(true)
        .foreign_keys(true)
        .pragma("wal_autocheckpoint", "1000")
        .pragma("journal_size_limit", (64 * 1024 * 1024).to_string()) // 64 MB
        .pragma("cache_size", "2000"); // 2000 pages

    SqlitePoolOptions::new()
        .max_connections(MAX_CONNECTIONS)
        .connect_with(options)
        .await
}

async fn open_pool_with_fallback(path: &Path) -> CacheResult<SqlitePoo
```

### Core Architecture Module: `devenv-cache-core/src/error.rs`
```
use miette::Diagnostic;
use std::path::PathBuf;
use thiserror::Error;

/// Common error type for cache operations
#[derive(Error, Diagnostic, Debug)]
pub enum CacheError {
    #[error("Database error: {0}")]
    Database(#[from] sqlx::Error),

    #[error("I/O error: {0}")]
    Io(#[from] std::io::Error),

    #[error("Failed to initialize cache: {0}")]
    Initialization(String),

    #[error("JSON serialization error: {0}")]
    Json(#[from] serde_json::Error),

    #[error("File not found: {0}")]
    FileNotFound(PathBuf),

    #[error("Environment variable not set: {0}")]
    MissingEnvVar(String),

    #[error("Invalid path: {0}")]
    InvalidPath(PathBuf),

    #[error("Content hash calculation failed for {path}: {reason}")]
    HashFailure { path: PathBuf, reason: String },
}

impl CacheError {
    /// Create a new initialization error
    pub fn initialization<S: ToString>(message: S) -> Self {
        Self::Initialization(message.to_string())
    }

    /// Create a new missing environment variable error
    pub fn missing_env_var<S: ToString>(var_name: S) -> Self {
        Self::MissingEnvVar(var_name.to_string())
    }
}

/// A specialized result type for cache operations
pub type CacheResult<T> = std::result::Result<T, CacheError>;

```

### Core Architecture Module: `devenv-cache-core/src/file.rs`
```
use crate::error::{CacheError, CacheResult};
use crate::time;
use blake3::Hasher;
use std::io;
use std::os::unix::fs::PermissionsExt;
use std::path::{Path, PathBuf};
use std::time::SystemTime;
use walkdir::WalkDir;

// Keep directory scans bounded now that walkdir 3 leaves handles open by default.
const MAX_OPEN_DIRECTORIES: usize = 10;

/// Represents a file that's being tracked for changes
#[derive(Debug, Clone)]
pub struct TrackedFile {
    /// Path to the file
    pub path: PathBuf,
    /// Whether the path is a directory
    pub is_directory: bool,
    /// Content hash of the file (or directory)
    pub content_hash: Option<String>,
    /// Last modified time
    pub modified_at: SystemTime,
    /// When this file was last checked
    pub checked_at: SystemTime,
}

/// Get file metadata with consistent error handling
fn get_metadata<P: AsRef<Path>>(path: P) -> CacheResult<std::fs::Metadata> {
    let path = path.as_ref();
    std::fs::metadata(path).map_err(|e| {
        if e.kind() == io::ErrorKind::NotFound {
            CacheError::FileNotFound(path.to_path_buf())
        } else {
            e.into()
        }
    })
}

impl TrackedFile {
    /// Create a new TrackedFile from a path
    pub fn new<P: AsRef<Path>>(path: P) -> CacheResult<Self> {
        let path = path.as_ref().to_path_buf();
        let metadata = get_metadata(&path)?;

        let is_directory = metadata.is_dir();
        let modified_at = metadata.modified().map_err(|e| CacheError::HashFailure {
            path: path.clone(),
            reason: format!("Failed to get modification time: {e}"),
        })?;

        let content_hash = if is_directory {
            compute_directory_hash(&path)?
        } else {
            Some(compute_file_hash(&path)?)
        };

        Ok(Self {
            path,
            is_directory,
            content_hash,
            modified_at,
            checked_at: SystemTime::now(),
        })
    }

    /// Check if this file has been modified since it was last tracked
    pub fn is_modified(&self) -> CacheResult<bool> {
        // Get current file state
        let current = TrackedFile::new(&self.path)?;

        // Quick check: if content hashes are different, the file has changed
        if current.content_hash != self.content_hash {
            return Ok(true);
        }

        // Check if the file type changed (directory vs file)
        if current.is_directory != self.is_directory {
            return Ok(true);
        }

        // If modification time hasn't changed, file definitely hasn't changed
        if current.modified_at <= self.modified_at {
            return Ok(false);
        }

        // Modification time changed but hashes are the same:
        // This can happen when a file is touched or saved without changes
        // Return false as the file content hasn't actually changed
        Ok(false)
    }

    /// Update the file's content hash and modification time
    pub fn update(&mut self) -> CacheResult<()> {
        let current = TrackedFile::new(&self.path)?;
        self.content_hash = current.content_hash;
        self.modified_at = current.modified_at;
        self.checked_at = SystemTime::now();
        Ok(())
    }

    /// Get the content hash of the file
    pub fn hash(&self) -> Option<&str> {
        self.content_hash.as_deref()
    }

    /// Get the modified time as Unix seconds
    pub fn modified_time(&self) -> i64 {
        time::system_time_to_unix_seconds(self.modified_at)
    }

    /// Convert to a database-friendly representation
    pub fn to_db_values(&self) -> (PathBuf, bool, Option<String>, i64, i64) {
        (
            self.path.clone(),
            self.is_directory,
            self.content_hash.clone(),
            self.modified_time(),
            time::system_time_to_unix_seconds(self.checked_at),
        )
    }
}

/// Helper to open a file with consistent error handling
fn open_file<P: AsRef<Path>>(path: P) -> CacheResult<std::fs::File> {
    let path = path.as_ref();
    std::fs::File::open(path).map_err(|e| {
        if e.kind() == io::ErrorKind::NotFound {
            CacheError::FileNotFound(path.to_path_buf())
        } else {
            e.into()
        }
    })
}

/// Compute a hash of a file's contents
pub fn compute_file_hash<P: AsRef<Path>>(path: P) -> CacheResult<String> {
    let path = path.as_ref();
    let mut file = open_file(path)?;
    let mut hasher = Hasher::new();

    io::copy(&mut file, &mut hasher).map_err(|e| CacheError::HashFailure {
        path: path.to_path_buf(),
        reason: format!("Failed to read file: {e}"),
    })?;

    Ok(hasher.finalize().to_hex().to_string())
}

/// Compute the content identity of a regular file copied into the Nix store.
///
/// Nix archives preserve the owner's executable bit in addition to file
/// contents. Other permission bits are normalized and therefore intentionally
/// ignored.
pub fn compute_source_file_hash<P: AsRef<Path>>(path: P) -> CacheResult<String> {
    let path = path.as_ref();
    let content_hash = compute_file_hash(path)?;
    let metadata = get_metadata(path)?;
    let executable = metadata.permissions().mode() & 0o100 != 0;

    Ok(compute_string_hash(&format!(
        "file {content_hash} executable={executable}"
    )))
}

/// Compute a hash of a directory's contents.
///
/// Returns `Ok(None)` for an empty directory.
pub fn compute_directory_hash<P: AsRef<Path>>(path: P) -> CacheResult<Option<String>> {
    let path = path.as_ref();
    let mut entries = Vec::new();

    // Skip the root directory itself, sort by file name for consistent ordering
    for entry in WalkDir::new(path)
        .min_depth(1)
        .sort_by_file_name()
        .max_open(MAX_OPEN_DIRECTORIES)
    {
        match entry {
            Ok(entry) => {
                let entry_path = entry.path().to_string_lossy().into_owned();
                let meta = entry.metadata();

                if let Ok(meta) = meta {
                    let entry_type = if meta.is_dir() { "dir" } else { "file" };
                    let modified = meta
                        .modified()
                        .map(time::system_time_to_unix_seconds)
                        .unwrap_or(0);

                    entries.push(format!("{entry_type} {modified} {entry_path}"));

                    // For files, also include content hash for maximum detection sensitivity
                    if meta.is_file() {
                        match compute_file_hash(entry.path()) {
                            Ok(hash) => entries.push(format!("hash {hash}")),
                            Err(_) => entries.push(format!("hash_error {entry_path}")),
                        }
                    }
                } else {
                    // Fall back to just the path if metadata is unavailable
                    entries.push(entry_path);
                }
            }
            Err(e) => {
                // Include error entries as well to detect when errors change
                entries.push(format!("error {e}"));
            }
        }
    }

    if entries.is_empty() {
        return Ok(None);
    }

    Ok(Some(compute_string_hash(&entries.join("\n"))))
}

/// Compute a content-only hash of a directory's contents, recursively.
///
/// Unlike [`compute_directory_hash`], this ignores modification times, so
/// touching a file without changing its contents does not change the hash. It
/// also keys entries by their path relative to `path`, so the same tree hashes
/// identically regardless of where it lives on disk. This mirrors how Nix
/// hashes a source tree copied into the store, and is what the eval cache needs
/// to detect edits to files nested inside a copied source directory.
///
/// Returns the hash of the empty string for an empty directory.
pub fn compute_directory_content_hash<P: AsRef<Path>>(path: P) -> CacheResult<String> {
    let path = path.as_ref();
    let mut entries = Vec::new();

    // Skip the root directory itself, sort by file name for consistent ordering
    for entry in WalkDir::new(path)
        .min_depth(1)
        .sort_by_file_name()
        .max_open(MAX_OPEN_DIRECTORIES)
    {
        match entry {
            Ok(entry) => {
                let rel = entry
                    .path()
                    .strip_prefix(path)
                    .unwrap_or_else(|_| entry.path())
                    .to_string_lossy()
                    .into_owned();
                let file_type = entry.file_type();

                if file_type.is_dir() {
                    entries.push(format!("dir {rel}"));
                } else if file_type.is_symlink() {
                    // Record the link target, not its contents, matching Nix.
                    let target = std::fs::read_link(entry.path())
                        .map(|p| p.to_string_lossy().into_owned())
                        .unwrap_or_default();
                    entries.push(format!("symlink {rel} -> {target}"));
                } else {
                    match compute_source_file_hash(entry.path()) {
                        Ok(hash) => entries.push(format!("file {rel} {hash}")),
                        Err(_) => entries.push(format!("file_error {rel}")),
                    }
                }
            }
            Err(e) => {
                // Include error entries as well to detect when errors change
                entries.push(format!("error {e}"));
            }
        }
    }

    Ok(compute_string_hash(&entries.join("\n")))
}

/// Compute a hash of a string
pub fn compute_string_hash(content: &str) -> String {
    let hash = blake3::hash(content.as_bytes());
    hash.to_hex().to_string()
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::fs::File;
    use std::io::Write;
    use std::os::unix::fs::PermissionsExt;
    use tempfile::TempDir;

    #[test]
    fn test_file_hash() {
        let temp_dir = TempDir::new().unwrap();
        let file_path = temp_dir.path().join("test.txt");

       
```

### Core Architecture Module: `devenv-cache-core/src/lib.rs`
```
//! # devenv-cache-core
//!
//! Core utilities for file tracking and caching in devenv.
//!
//! This library provides shared functionality that can be used by both
//! the task cache and eval cache implementations, including:
//!
//! - File hashing and change detection
//! - SQLite database utilities
//! - Time conversion utilities
//! - Common error types

pub mod db;
pub mod error;
pub mod file;
pub mod time;

// Re-export common types for convenience
pub use db::{Database, is_corruption_error};
pub use error::{CacheError, CacheResult};
pub use file::{
    TrackedFile, compute_directory_content_hash, compute_file_hash, compute_source_file_hash,
    compute_string_hash,
};

```

### Core Architecture Module: `devenv-cache-core/src/time.rs`
```
use std::time::{Duration, SystemTime, UNIX_EPOCH};

/// Convert a SystemTime to Unix seconds.
///
/// Returns an i64 because SQLite doesn't support u64.
/// Values larger than i64::MAX are clamped to i64::MAX.
pub fn system_time_to_unix_seconds(time: SystemTime) -> i64 {
    time.duration_since(UNIX_EPOCH)
        .unwrap_or_default()
        .as_secs()
        .min(i64::MAX as u64) as i64
}

/// Convert an integer unix timestamp in seconds to a SystemTime.
///
/// Takes an i64 because SQLite doesn't support u64.
pub fn system_time_from_unix_seconds(seconds: i64) -> SystemTime {
    UNIX_EPOCH + Duration::from_secs(seconds.max(0) as u64)
}

/// Get the current system time as Unix seconds.
pub fn now_as_unix_seconds() -> i64 {
    system_time_to_unix_seconds(SystemTime::now())
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_time_conversion_roundtrip() {
        let now = SystemTime::now();
        let seconds = system_time_to_unix_seconds(now);
        let roundtrip = system_time_from_unix_seconds(seconds);

        // Compare durations since UNIX_EPOCH to handle rounding issues
        let original_duration = now.duration_since(UNIX_EPOCH).unwrap();
        let roundtrip_duration = roundtrip.duration_since(UNIX_EPOCH).unwrap();

        // They should be within 1 second of each other (due to second-level precision)
        assert!(
            original_duration.as_secs() == roundtrip_duration.as_secs(),
            "Time conversion roundtrip failed: original: {original_duration:?}, roundtrip: {roundtrip_duration:?}"
        );
    }

    #[test]
    fn test_negative_seconds_handled() {
        // Test with negative seconds (invalid but could happen with bad data)
        let time = system_time_from_unix_seconds(-1);
        // Should be clamped to UNIX_EPOCH
        assert_eq!(time, UNIX_EPOCH);
    }
}

```

### Core Architecture Module: `devenv-core/src/backend.rs`
```
//! Devenv-flavored adapter over an [`Evaluator`].
//!
//! Holds the bootstrap-args reference (for external consumers like LSP,
//! MCP, and shell-cache-key lookups) and exposes devenv-shaped methods
//! that delegate to the underlying `Evaluator`. The evaluator owns its
//! own clone of the bootstrap args at construction time.

use std::path::{Path, PathBuf};
use std::sync::Arc;

use miette::{Result, WrapErr, miette};

use crate::bootstrap_args::BootstrapArgs;
use crate::evaluator::{BuildOptions, Evaluator};
use crate::store::{Store, StorePath};

pub struct Backend<E: Evaluator + ?Sized> {
    nix: Arc<E>,
    bootstrap_args: Arc<BootstrapArgs>,
}

impl<E: Evaluator + ?Sized> Backend<E> {
    pub fn new(nix: Arc<E>, bootstrap_args: Arc<BootstrapArgs>) -> Self {
        Self {
            nix,
            bootstrap_args,
        }
    }

    pub fn evaluator(&self) -> &E {
        &self.nix
    }

    /// Recover the concrete backend type for evaluator-specific
    /// operations (lock updates, REPL, native dev-env, search). Returns
    /// `None` when the underlying evaluator isn't `T`.
    pub fn as_concrete<T: 'static>(&self) -> Option<&T> {
        self.nix.as_any().downcast_ref::<T>()
    }

    pub fn store(&self) -> &dyn Store {
        self.nix.store()
    }

    pub fn bootstrap_args(&self) -> &Arc<BootstrapArgs> {
        &self.bootstrap_args
    }

    pub async fn eval_devenv(&self, attrs: &[&str]) -> Result<String> {
        self.nix.eval(attrs).await
    }

    pub async fn build_devenv(&self, attrs: &[&str], opts: BuildOptions) -> Result<Vec<StorePath>> {
        self.nix.build(attrs, opts).await
    }

    pub async fn gc(&self, paths: Vec<PathBuf>) -> Result<crate::store::GcStats> {
        let store_paths: Vec<StorePath> = paths.into_iter().map(StorePath::from).collect();
        let opts = crate::store::GcOptions {
            paths: Some(store_paths),
            max_freed: 0,
        };
        self.store().collect_garbage(opts).await
    }

    pub async fn is_trusted_user(&self) -> Result<bool> {
        self.store().is_trusted_user().await
    }

    /// Return the path to bash, using a cached GC-root symlink when
    /// available so repeat calls don't surface a per-call activity.
    ///
    /// `gc_root` is the base name passed to `build_devenv`; the
    /// realized symlink is at `<gc_root>-bash` (the `bash` attribute
    /// suffix is appended by the build pipeline).
    pub async fn get_bash(&self, gc_root: &Path, refresh: bool) -> Result<PathBuf> {
        let cached_symlink = gc_root.with_file_name(format!(
            "{}-bash",
            gc_root.file_name().unwrap_or_default().to_string_lossy()
        ));
        if !refresh
            && cached_symlink.exists()
            && let Ok(target) = std::fs::read_link(&cached_symlink)
            && target.exists()
        {
            return Ok(target.join("bin").join("bash"));
        }

        let opts = BuildOptions {
            gc_root: Some(gc_root.to_path_buf()),
        };
        let outs = self
            .build_devenv(&["bash"], opts)
            .await
            .wrap_err("Failed to build bash")?;
        let first = outs
            .into_iter()
            .next()
            .ok_or_else(|| miette!("bash build produced no outputs"))?;
        Ok(first.0.join("bin").join("bash"))
    }
}

```

### Core Architecture Module: `devenv-core/src/bootstrap_args.rs`
```
//! Pre-serialized arguments for the Nix bootstrap entry point.
//!
//! The framework owns the schema (today: [`crate::nix_args::NixArgs<'a>`]),
//! serializes it once via [`BootstrapArgs::from_serializable`], and shares
//! the resulting value with the backend. Backends never see
//! [`crate::nix_args::NixArgs`] — the payload is opaque Nix code by the
//! time it crosses the seam.

use miette::Result;
use std::sync::Arc;

/// Pre-serialized argument attrset for `import bootstrap/default.nix <args>`.
///
/// Cheaply cloneable: the underlying serialized string is shared via
/// reference counting, so callers that need their own handle can `.clone()`
/// without duplicating the payload.
#[derive(Clone)]
pub struct BootstrapArgs {
    serialized: Arc<str>,
}

impl BootstrapArgs {
    /// Serialize any [`serde::Serialize`] value via `ser_nix`.
    pub fn from_serializable<T: serde::Serialize>(value: &T) -> Result<Self> {
        let serialized = ser_nix::to_string(value)
            .map_err(|e| miette::miette!("Failed to serialize bootstrap args: {}", e))?;
        Ok(Self {
            serialized: Arc::from(serialized),
        })
    }

    /// Borrow the serialized Nix expression. Used both as the payload
    /// spliced into the bootstrap import call and as the eval-cache key seed.
    pub fn as_str(&self) -> &str {
        &self.serialized
    }
}

impl AsRef<str> for BootstrapArgs {
    fn as_ref(&self) -> &str {
        self.as_str()
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use serde::Serialize;

    #[derive(Serialize)]
    struct TinyArgs<'a> {
        version: &'a str,
        system: &'a str,
    }

    #[test]
    fn from_serializable_round_trips_a_simple_attrset() {
        let args = TinyArgs {
            version: "1.0.0",
            system: "x86_64-linux",
        };
        let b = BootstrapArgs::from_serializable(&args).expect("serialize");
        assert!(b.as_str().contains("\"1.0.0\""));
        assert!(b.as_str().contains("\"x86_64-linux\""));
    }

    #[test]
    fn clone_shares_the_underlying_payload() {
        let args = TinyArgs {
            version: "1.0.0",
            system: "x86_64-linux",
        };
        let a = BootstrapArgs::from_serializable(&args).expect("serialize");
        let b = a.clone();
        assert_eq!(a.as_str().as_ptr(), b.as_str().as_ptr());
    }
}

```

### Core Architecture Module: `devenv-core/src/cachix.rs`
```
//! Cachix binary cache integration for devenv.
//!
//! This module handles fetching and configuring Cachix substituters and trusted keys
//! for Nix operations, including authentication token management and API integration.

use miette::{IntoDiagnostic, Result, WrapErr, miette};
use nix_conf_parser::NixConf;
use serde::{Deserialize, Deserializer};
use std::collections::BTreeMap;
use std::env;
use std::io::ErrorKind;
use std::os::unix::fs::OpenOptionsExt as _;
use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicBool, AtomicU64, Ordering};
use std::sync::{Arc, Mutex};
use tokio::sync::OnceCell;
use tracing::{debug, warn};

/// Name of the environment variable holding the Cachix auth token, and
/// the built-in SecretSpec secret name when that requirement is enabled.
///
/// The env-read and the child-process env passed to the cachix push
/// daemon both always use this exact name (that's what the cachix CLI
/// reads). The SecretSpec requirement is enabled, disabled, or renamed via
/// `secretspec.cachix_auth_token` in `devenv.yaml`.
pub const CACHIX_AUTH_TOKEN_ENV: &str = "CACHIX_AUTH_TOKEN";

/// Paths specific to Cachix operations
#[derive(Debug, Clone)]
pub struct CachixPaths {
    pub trusted_keys: PathBuf,
    /// Where the managed netrc is written. It merges the project's Cachix
    /// credentials with whatever Nix already had configured, so callers
    /// should pick a path that is private to this process and outside the
    /// project tree.
    pub netrc: PathBuf,
    /// Optional custom daemon socket path (for testing)
    pub daemon_socket: Option<PathBuf>,
}

/// Manages Cachix binary cache configuration and integration
pub struct CachixManager {
    pub paths: CachixPaths,
    netrc_path: Arc<OnceCell<String>>,
    /// Set after the generated Cachix entries have been written. The netrc
    /// path is initialized earlier, before the Nix store opens, so the
    /// backend can preserve credentials from Nix's existing netrc first.
    netrc_populated: Arc<OnceCell<()>>,
    /// Auth token supplied out of band (e.g. resolved from secretspec), plus
    /// its memoized resolution. Resolution can Dhall-evaluate cachix config,
    /// while a deferred machine-install override must invalidate the result.
    auth_token: Mutex<AuthTokenState>,
    deferred_auth: AtomicBool,
}

struct AuthTokenState {
    override_token: Option<String>,
    resolved: Option<Option<String>>,
}

impl CachixManager {
    /// Create a new CachixManager.
    ///
    /// `auth_token_override` is an optional token from an external secret
    /// store (secretspec); see [`CachixManager::resolve_auth_token`] for
    /// how it slots into the resolution precedence.
    pub fn new(paths: CachixPaths, auth_token_override: Option<String>) -> Self {
        Self {
            paths,
            netrc_path: Arc::new(OnceCell::new()),
            netrc_populated: Arc::new(OnceCell::new()),
            auth_token: Mutex::new(AuthTokenState {
                override_token: auth_token_override,
                resolved: None,
            }),
            deferred_auth: AtomicBool::new(false),
        }
    }

    /// Keep the managed netrc available for a token supplied after the Nix
    /// store opens. This is intentionally opt-in for deferred machine installs.
    pub fn enable_deferred_auth(&self) {
        self.deferred_auth.store(true, Ordering::Release);
    }

    /// Replace the out-of-band token and invalidate token resolution.
    ///
    /// Machine installs use this after their execution mode is known: local
    /// installs can then contribute an opportunistic project SecretSpec token
    /// without making target-only installs contact a workstation provider.
    pub fn set_auth_token_override(&self, auth_token_override: Option<String>) {
        let mut state = self.auth_token.lock().unwrap_or_else(|e| e.into_inner());
        state.override_token = auth_token_override;
        state.resolved = None;
    }

    /// Resolve the Cachix auth token used for authenticating pulls
    /// (netrc) and pushes (the daemon subprocess env).
    ///
    /// Precedence:
    /// 1. `CACHIX_AUTH_TOKEN` environment variable (non-empty).
    /// 2. A token supplied out of band (secretspec) via [`CachixManager::new`].
    /// 3. `authToken` from the cachix CLI config (`cachix.dhall`), as
    ///    written by `cachix authtoken`.
    ///
    /// Returns `None` when no source yields a token, in which case
    /// access falls back to unauthenticated (public caches still work).
    ///
    /// The result is memoized: the precedence sources are stable for the
    /// lifetime of an invocation, so we resolve once and reuse it across
    /// the (several) call sites.
    pub fn resolve_auth_token(&self) -> Option<String> {
        let mut state = self.auth_token.lock().unwrap_or_else(|e| e.into_inner());
        if let Some(resolved) = &state.resolved {
            return resolved.clone();
        }
        let resolved = Self::resolve_auth_token_uncached(state.override_token.as_deref());
        state.resolved = Some(resolved.clone());
        resolved
    }

    fn resolve_auth_token_uncached(auth_token_override: Option<&str>) -> Option<String> {
        if let Ok(token) = env::var(CACHIX_AUTH_TOKEN_ENV)
            && !token.is_empty()
        {
            return Some(token);
        }
        if let Some(token) = auth_token_override.filter(|token| !token.is_empty()) {
            debug!("cachix: CACHIX_AUTH_TOKEN unset, using token from secretspec");
            return Some(token.to_string());
        }
        let token = read_dhall_auth_token();
        if token.is_some() {
            debug!("cachix: CACHIX_AUTH_TOKEN unset, using authToken from cachix config");
        }
        token
    }

    /// Ensure the managed netrc file exists and return its path.
    ///
    /// This happens before the Nix store opens. The backend can then copy
    /// credentials from Nix's existing `netrc-file` into this file before
    /// switching the process-global setting to it.
    async fn ensure_netrc_path(&self) -> Result<&String> {
        self.netrc_path
            .get_or_try_init(|| async {
                let netrc_path = self.paths.netrc.clone();
                write_netrc_file(&netrc_path, &[])?;
                Ok(netrc_path.to_string_lossy().to_string())
            })
            .await
    }

    /// Ensure netrc file is created and populated with cache credentials.
    ///
    /// The backend may already have seeded the file with credentials from
    /// Nix's previously configured netrc. Generated entries are written
    /// first so the explicitly resolved Cachix token wins for project caches,
    /// while credentials for unrelated global substituters remain available.
    pub async fn ensure_netrc_file(&self, pull_caches: &[String]) -> Result<()> {
        if let Some(auth_token) = self.resolve_auth_token() {
            let netrc_path = PathBuf::from(self.ensure_netrc_path().await?);
            if !pull_caches.is_empty() {
                self.netrc_populated
                    .get_or_try_init(|| async {
                        self.create_netrc_file(&netrc_path, pull_caches, &auth_token)
                            .await
                    })
                    .await?;
            }
        }
        Ok(())
    }

    /// Get Nix settings (--option flags) needed for Cachix substituters
    ///
    /// Returns a HashMap where keys are Nix option names and values are the option values.
    /// For example: `"extra-substituters" => "https://cache1.cachix.org https://cache2.cachix.org"`
    ///
    /// Note: This returns substituters and keys but NOT netrc-file. The
    /// netrc-file path is carried on [`crate::StoreSettings`] (see
    /// [`CachixManager::store_settings`]) and applied to the Nix settings
    /// registry before the store opens.
    pub async fn get_nix_settings(
        &self,
        cachix_caches: &CachixCacheInfo,
    ) -> Result<BTreeMap<String, String>> {
        let mut settings = BTreeMap::new();

        // Configure pull caches (substituters and trusted keys)
        if !cachix_caches.caches.pull.is_empty() {
            let mut pull_caches = cachix_caches
                .caches
                .pull
                .iter()
                .map(|cache| format!("https://{cache}.cachix.org"))
                .collect::<Vec<String>>();
            pull_caches.sort();
            settings.insert("extra-substituters".to_string(), pull_caches.join(" "));

            let mut keys = cachix_caches
                .known_keys
                .values()
                .cloned()
                .collect::<Vec<String>>();
            keys.sort();
            settings.insert("extra-trusted-public-keys".to_string(), keys.join(" "));

            // Ensure netrc file is created with cache credentials
            // (the netrc-file path is applied before the store opens; see
            // `store_settings`)
            if let Err(e) = self.ensure_netrc_file(&cachix_caches.caches.pull).await {
                warn!("Failed to create netrc file: {}", e);
            }
        }

        Ok(settings)
    }

    /// Create a netrc file with Cachix authentication
    async fn create_netrc_file(
        &self,
        netrc_path: &Path,
        pull_caches: &[String],
        auth_token: &str,
    ) -> Result<()> {
        let existing_content = match std::fs::read(netrc_path) {
            Ok(content) => content,
            Err(e) if e.kind() == ErrorKind::NotFound => Vec::new(),
            Err(e) => {
                return Err(e).into_diagnostic().wrap_err_with(|| {
                    format!("Failed to read netrc file at {}", netrc_path.display())
                });
            }
        };
        let mut netrc_content = Vec::new();

        for cache in pull_caches {
            netrc_content.extend_from_slice(
                format!("machine {cache}.cachix.org\nlogin token\npassword {auth_token}\n\n")
```

### Core Architecture Module: `devenv-core/src/config.rs`
```
use miette::{IntoDiagnostic, Result, WrapErr, bail};
use pathdiff;
use schemars::JsonSchema;
use schematic::ConfigLoader as SchematicLoader;
use semver::{Version, VersionReq};
use serde::{Deserialize, Serialize};
use std::{
    collections::{BTreeMap, BTreeSet, HashMap, HashSet},
    fmt,
    path::{Path, PathBuf},
};

const YAML_CONFIG: &str = "devenv.yaml";
const YAML_LOCAL_CONFIG: &str = "devenv.local.yaml";

#[derive(Clone, Copy)]
struct ImportRoots<'a> {
    git_root: Option<&'a Path>,
    input_sources: &'a BTreeMap<String, PathBuf>,
}

/// Version requirement for the devenv CLI.
///
/// - `true`: CLI version must match the modules version (checked during Nix evaluation)
/// - A constraint string like `">=2.0.0"`: checked before Nix evaluation
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema, schematic::Schematic)]
#[serde(untagged)]
pub enum RequireVersion {
    /// When true, CLI version must match the modules version
    Match(bool),
    /// Version constraint string (e.g., ">=2.0.0", "2.0.7")
    Constraint(String),
}

/// Configure the built-in SecretSpec requirement for the Cachix auth token.
///
/// - `true`: require the default `CACHIX_AUTH_TOKEN` secret.
/// - `false`: disable SecretSpec lookup for the Cachix auth token.
/// - A string: require a secret with that name.
#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema, schematic::Schematic)]
#[serde(untagged)]
pub enum CachixAuthToken {
    Enabled(bool),
    Name(String),
}

impl CachixAuthToken {
    /// The SecretSpec lookup name, if lookup is enabled.
    pub fn secret_name(&self) -> Option<&str> {
        match self {
            Self::Enabled(true) => Some("CACHIX_AUTH_TOKEN"),
            Self::Enabled(false) => None,
            Self::Name(name) if !name.is_empty() => Some(name),
            Self::Name(_) => None,
        }
    }

    /// Whether a missing secret should trigger the built-in requirement.
    pub fn is_required(&self) -> bool {
        match self {
            Self::Enabled(enabled) => *enabled,
            Self::Name(name) => !name.is_empty(),
        }
    }
}

#[derive(Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema, schematic::Schematic)]
#[cfg_attr(feature = "clap", derive(clap::ValueEnum))]
#[serde(rename_all = "lowercase")]
#[derive(Default)]
pub enum NixBackendType {
    #[default]
    Nix,
}

#[derive(schematic::Config, Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
#[serde(rename_all = "snake_case")]
pub struct AndroidSdkConfig {
    /// Accept the Android SDK license.
    /// Can also be set via the `NIXPKGS_ACCEPT_ANDROID_SDK_LICENSE=1` environment variable.
    ///
    /// Default: `false`.
    #[serde(skip_serializing_if = "is_false", default = "false_default")]
    #[setting(alias = "acceptLicense", merge = schematic::merge::replace)]
    pub accept_license: bool,
}

#[derive(schematic::Config, Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
#[serde(rename_all = "snake_case")]
pub struct NixpkgsConfig {
    /// Allow unfree packages.
    ///
    /// Default: `false`.
    ///
    /// Added in 1.7.
    #[serde(skip_serializing_if = "is_false", default = "false_default")]
    #[setting(alias = "allowUnfree", merge = schematic::merge::replace)]
    pub allow_unfree: bool,
    /// Allow packages that are not supported on the current system.
    ///
    /// Default: `false`.
    ///
    /// Added in 2.0.5.
    #[serde(skip_serializing_if = "is_false", default = "false_default")]
    #[setting(alias = "allowUnsupportedSystem", merge = schematic::merge::replace)]
    pub allow_unsupported_system: bool,
    /// Allow packages marked as broken.
    ///
    /// Default: `false`.
    ///
    /// Added in 1.7.
    #[serde(skip_serializing_if = "is_false", default = "false_default")]
    #[setting(alias = "allowBroken", merge = schematic::merge::replace)]
    pub allow_broken: bool,
    /// Allow packages not built from source.
    ///
    /// Default: `true` (nixpkgs default).
    #[serde(skip_serializing_if = "is_false", default = "false_default")]
    #[setting(alias = "allowNonSource", merge = schematic::merge::replace)]
    pub allow_non_source: bool,
    /// Enable CUDA support for nixpkgs.
    ///
    /// Default: `false`.
    ///
    /// Added in 1.7.
    #[serde(skip_serializing_if = "is_false", default = "false_default")]
    #[setting(alias = "cudaSupport", merge = schematic::merge::replace)]
    pub cuda_support: bool,
    /// Select CUDA capabilities for nixpkgs.
    ///
    /// Default: `[]`.
    ///
    /// Added in 1.7.
    #[serde(skip_serializing_if = "Vec::is_empty", default)]
    #[setting(alias = "cudaCapabilities", merge = schematic::merge::append_vec)]
    pub cuda_capabilities: Vec<String>,
    /// Enable ROCm support for nixpkgs.
    ///
    /// Default: `false`.
    ///
    /// Added in 2.0.7.
    #[serde(skip_serializing_if = "is_false", default = "false_default")]
    #[setting(alias = "rocmSupport", merge = schematic::merge::replace)]
    pub rocm_support: bool,
    /// A list of insecure permitted packages.
    ///
    /// Default: `[]`.
    ///
    /// Added in 1.7.
    #[serde(skip_serializing_if = "Vec::is_empty", default)]
    #[setting(alias = "permittedInsecurePackages", merge = schematic::merge::append_vec)]
    pub permitted_insecure_packages: Vec<String>,
    /// A list of unfree packages to allow by name.
    ///
    /// Default: `[]`.
    ///
    /// Added in 1.9.
    #[serde(skip_serializing_if = "Vec::is_empty", default)]
    #[setting(alias = "permittedUnfreePackages")]
    pub permitted_unfree_packages: Vec<String>,
    /// A list of license names to allow.
    /// Uses nixpkgs license attribute names (e.g. `gpl3Only`, `mit`, `asl20`).
    /// See [nixpkgs license list](https://github.com/NixOS/nixpkgs/blob/master/lib/licenses/licenses.nix).
    ///
    /// Default: `[]`.
    #[serde(skip_serializing, default)]
    #[setting(alias = "allowlistedLicenses", merge = schematic::merge::append_vec)]
    pub allowlisted_licenses: Vec<String>,
    /// A list of license names to block.
    /// Uses nixpkgs license attribute names (e.g. `unfree`, `bsl11`).
    /// See [nixpkgs license list](https://github.com/NixOS/nixpkgs/blob/master/lib/licenses/licenses.nix).
    ///
    /// Default: `[]`.
    #[serde(skip_serializing, default)]
    #[setting(alias = "blocklistedLicenses", merge = schematic::merge::append_vec)]
    pub blocklisted_licenses: Vec<String>,
    #[serde(skip_serializing_if = "Option::is_none", default)]
    #[setting(nested)]
    pub android_sdk: Option<AndroidSdkConfig>,
}

#[derive(schematic::Config, Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
#[serde(rename_all = "snake_case")]
pub struct Input {
    /// URI specification of the input.
    /// See [Supported URI formats](/inputs/#supported-uri-formats).
    #[serde(skip_serializing_if = "Option::is_none", default)]
    pub url: Option<String>,
    /// Does the input contain `flake.nix` or `devenv.nix`.
    ///
    /// Default: `true`.
    #[serde(skip_serializing_if = "is_true", default = "true_default")]
    #[setting(default = true)]
    pub flake: bool,
    /// Another input to "inherit" from by name.
    /// See [Following inputs](/inputs/#following-inputs).
    #[serde(skip_serializing_if = "Option::is_none", default)]
    pub follows: Option<String>,
    /// Override nested inputs by name.
    /// See [Following inputs](/inputs/#following-inputs).
    ///
    /// Opaque.
    #[serde(skip_serializing_if = "BTreeMap::is_empty", default)]
    pub inputs: BTreeMap<String, Input>,
    /// A list of overlays to include from the input.
    /// See [Overlays](/overlays/).
    ///
    /// Default: `[]`.
    #[serde(skip_serializing_if = "Vec::is_empty", default)]
    pub overlays: Vec<String>,
}

#[derive(Serialize, Deserialize, Debug, JsonSchema)]
pub struct FlakeInput {
    #[serde(skip_serializing_if = "Option::is_none", default)]
    pub url: Option<String>,
    #[serde(skip_serializing_if = "Option::is_none", default)]
    pub follows: Option<String>,
    #[serde(skip_serializing_if = "BTreeMap::is_empty", default)]
    pub inputs: BTreeMap<String, Input>,
    #[serde(skip_serializing_if = "is_true", default = "true_default")]
    pub flake: bool,
}

#[derive(Debug, Eq, PartialEq)]
pub enum FlakeInputError {
    UrlAndFollowsBothSet,
}

impl fmt::Display for FlakeInputError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            FlakeInputError::UrlAndFollowsBothSet => {
                write!(f, "url and follows cannot both be set for the same input")
            }
        }
    }
}

impl TryFrom<&Input> for FlakeInput {
    type Error = FlakeInputError;

    fn try_from(input: &Input) -> Result<Self, Self::Error> {
        if input.url.is_some() && input.follows.is_some() {
            return Err(Self::Error::UrlAndFollowsBothSet);
        }

        Ok(FlakeInput {
            url: input.url.clone(),
            follows: input.follows.clone(),
            inputs: input.inputs.clone(),
            flake: input.flake,
        })
    }
}

#[derive(schematic::Config, Clone, Debug, PartialEq, Eq, Serialize, Deserialize, JsonSchema)]
pub struct Clean {
    /// Clean the environment when entering the shell.
    ///
    /// Default: `false`.
    ///
    /// Added in 1.0.
    pub enabled: bool,
    /// A list of environment variables to keep when cleaning the environment.
    ///
    /// Default: `[]`.
    ///
    /// Added in 1.0.
    pub keep: Vec<String>,
    // TODO: executables?
}

impl Clean {
    /// Variables devenv requires internally and must survive env cleaning.
    /// `_DEVENV_HOOK_DIR` marks shells spawned by `devenv hook`; the shell
    /// hooks rely on its presence to know whether `cd`-ing out of the
    /// project should exit the current shell.
    const ALWAYS_KEEP: &'static [&'static str] = &["_DEVENV_HOOK_DIR"];

    /// Return host environmen
```

### Core Architecture Module: `devenv-core/src/dotenv.rs`
```
//! Shared dotenv loading and evaluation-cache tracking.

use std::collections::BTreeMap;
use std::fs;
use std::path::{Path, PathBuf};

use dotenv::{EnvLoader, EnvSequence};
use miette::{IntoDiagnostic, Result, WrapErr, bail};
use sha2::{Digest, Sha256};

use crate::eval_op::{EvalInputState, OpObserver};

/// Transient file state used to reject dotenv changes during a load.
#[derive(Clone, Debug, PartialEq, Eq)]
struct DotenvFileSpec {
    path: PathBuf,
    state: DotenvFileState,
}

#[derive(Clone, Debug, PartialEq, Eq)]
enum DotenvFileState {
    Missing,
    Present { sha256: String },
}

/// Load dotenv files with the same parser used by both the CLI runtime path
/// and the Nix primop.
pub fn load_dotenv(paths: &[PathBuf], substitution: bool) -> Result<BTreeMap<String, String>> {
    load_dotenv_inner(paths, substitution).map(|(variables, _, _)| variables)
}

/// Load dotenv files and report ordinary file/env observations to the
/// evaluation input tracker. This prevents cached Nix values from surviving a
/// dotenv or substitution-source edit.
pub fn load_dotenv_tracked(
    paths: &[PathBuf],
    substitution: bool,
    observer: &dyn OpObserver,
) -> Result<BTreeMap<String, String>> {
    let before = capture_files(paths.iter().map(PathBuf::as_path))?;
    let (variables, substitution_dependencies, substitutions) =
        load_dotenv_inner(paths, substitution)?;
    let after = capture_files(paths.iter().map(PathBuf::as_path))?;

    if before != after {
        bail!("A dotenv file changed while it was being loaded; retry the command");
    }

    for file in before {
        observer.record_input_state(EvalInputState::File {
            path: file.path,
            content_sha256: match file.state {
                DotenvFileState::Missing => None,
                DotenvFileState::Present { sha256 } => Some(sha256),
            },
        });
    }
    for name in substitution_dependencies {
        let content_sha256 = substitutions
            .as_ref()
            .and_then(|values| values.get(&name))
            .map(|value| hex::encode(Sha256::digest(value.as_bytes())));
        observer.record_input_state(EvalInputState::Env {
            name,
            content_sha256,
        });
    }
    Ok(variables)
}

fn load_dotenv_inner(
    paths: &[PathBuf],
    substitution: bool,
) -> Result<(
    BTreeMap<String, String>,
    Vec<String>,
    Option<BTreeMap<String, String>>,
)> {
    if paths.is_empty() {
        return Ok((BTreeMap::new(), Vec::new(), None));
    }

    let substitutions = substitution.then(inherited_substitutions);
    let loader = EnvLoader::with_paths(paths)
        .sequence(EnvSequence::InputOnly)
        .required(false)
        .substitution(substitution)
        .substitutions(substitutions.as_ref().into_iter().flat_map(|values| {
            values
                .iter()
                .map(|(name, value)| (name.clone(), value.clone()))
        }));
    let (loaded, dependencies) = if substitution {
        loader.load_with_substitution_dependencies()
    } else {
        loader
            .load()
            .map(|variables| (variables, Default::default()))
    }
    .into_diagnostic()
    .wrap_err("Failed to load dotenv files")?;

    let mut variables = BTreeMap::new();
    for (name, value) in loaded {
        if !is_valid_env_name(&name) {
            bail!(
                "Invalid environment variable name '{name}' in dotenv file: names must match [A-Za-z_][A-Za-z0-9_]*"
            );
        }
        variables.insert(name, value);
    }

    let mut dependencies: Vec<_> = dependencies.into_iter().collect();
    dependencies.sort();
    Ok((variables, dependencies, substitutions))
}

fn capture_files<'a>(paths: impl IntoIterator<Item = &'a Path>) -> Result<Vec<DotenvFileSpec>> {
    paths
        .into_iter()
        .map(|path| {
            let state = match fs::read(path) {
                Ok(contents) => DotenvFileState::Present {
                    sha256: hex::encode(Sha256::digest(contents)),
                },
                Err(error) if error.kind() == std::io::ErrorKind::NotFound => {
                    DotenvFileState::Missing
                }
                Err(error) => {
                    return Err(error).into_diagnostic().wrap_err_with(|| {
                        format!("Failed to hash dotenv file '{}'", path.display())
                    });
                }
            };
            Ok(DotenvFileSpec {
                path: path.to_path_buf(),
                state,
            })
        })
        .collect::<Result<Vec<_>>>()
}

fn inherited_substitutions() -> BTreeMap<String, String> {
    std::env::vars_os()
        .filter_map(|(name, value)| Some((name.into_string().ok()?, value.into_string().ok()?)))
        .collect()
}

fn is_valid_env_name(name: &str) -> bool {
    let mut chars = name.chars();
    match chars.next() {
        Some(c) if c.is_ascii_alphabetic() || c == '_' => {}
        _ => return false,
    }
    chars.all(|c| c.is_ascii_alphanumeric() || c == '_')
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::eval_op::EvalOp;
    use std::sync::Mutex;
    use tempfile::TempDir;

    #[derive(Default)]
    struct RecordingObserver(Mutex<Vec<EvalOp>>);

    impl OpObserver for RecordingObserver {
        fn record(&self, op: EvalOp) {
            self.0.lock().unwrap().push(op);
        }
    }

    #[test]
    fn tracked_load_records_present_and_missing_files() {
        let root = TempDir::new().unwrap();
        let present = root.path().join(".env");
        let missing = root.path().join(".env.local");
        fs::write(&present, "VALUE=one\n").unwrap();

        let observer = RecordingObserver::default();
        load_dotenv_tracked(&[present.clone(), missing.clone()], false, &observer).unwrap();
        let observations = observer.0.lock().unwrap();
        assert!(observations.contains(&EvalOp::ReadFile { source: present }));
        assert!(observations.contains(&EvalOp::ReadFile { source: missing }));
    }

    #[test]
    fn tracked_load_records_substitution_names_without_values() {
        let root = TempDir::new().unwrap();
        let path = root.path().join(".env");
        fs::write(&path, "VALUE=$HOME\n").unwrap();

        let observer = RecordingObserver::default();
        load_dotenv_tracked(&[path], true, &observer).unwrap();
        assert!(observer.0.lock().unwrap().contains(&EvalOp::GetEnv {
            name: "HOME".into()
        }));
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #3474** (2026-12-27): **'devenv container copy' passes a copy arg with whitespace to skopeo as two arguments**
  *Symptoms*: **Describe the bug** I'm trying to deploy to Fly.io using devenv, and when I set the `defaultCopyArgs` of the processes container to the following, `devenv container copy processes` fails with "Error: exactly two arguments expected".  ```nix     defaultCopyArgs = [       "--dest-creds"       ''"x:$(${lib.getExe pkgs.flyctl} tokens create deploy -x 10m)"''     ]; ```  Presumably the same error happens when you use the `--copy-args` flag of the CLI command (but I couldn't figure out how to specify "--dest-creds" as an argument of "--copy-args").  I wanted to use the `flyctl tokens create` command instead of `flyctl auth token` as it's deprecated.  > The 'fly auth token' command is deprecated. Use 'fly tokens create' instead.  However, `flyctl tokens create` returns a token that contains a space:  ```sh $ flyctl tokens create deploy -x 1m | cut -c-16 FlyV1 fm2_lJPECA ```  **To reproduce** Clone the devenv repo and make the following change:  ```diff diff --git a/examples/fly.io/devenv.nix b/examples/fly.io/devenv.nix index dc0bb645..f2d64367 100644 --- a/examples/fly.io/devenv.nix +++ b/examples/fly.io/devenv.nix @@ -20,7 +20,7 @@ in      registry = "docker://registry.fly.io/";      defaultCopyArgs = [        "--dest-creds" -      ''x:"$(${lib.getExe pkgs.flyctl} auth token)"'' +      ''x:"$(${lib.getExe pkgs.flyctl} tokens create deploy -x 10m)"''      ];    };  } ```  Follow the deployment steps in the README - or I think you can even skip to the `devenv container copy process

- **Issue #3431** (2026-12-08): **Tests failing early on wait_for_port give no verbose reason why they failed**
  *Symptoms*: **Describe the bug**   I debugged a silently failing test for quite a while until realizing (with some AI help) that it was stuck on a typo in the wait_for_port number and then failed with a timeout.  **To reproduce**  Create an enterTest with `wait_for_port` that waits on a port that never opens.  **Version**  devenv 2.0.6 (aarch64-darwin) 
  **Post-Mortem & Fix Analysis**:
  > Thanks for reporting this. devenv 2.1.0 added a diagnostic that shows the port number and timeout when `wait_for_port` fails. The report uses 2.0.6, which predates that change. [Fix in 2232bac](https://github.com/cachix/devenv/commit/2232bac693d7db7083d6b4372e149d6c8a0c4a65)  I verified with devenv 2.4.1 on x86_64 Linux that `devenv test` exits with status 1 and prints `Error: Port 65534 did not become available within 1 seconds.` both in the default TUI and with `--no-tui`.  Closing as fixed. If the timeout is still silent on macOS after upgrading the CLI and running `devenv update`, please reply with the version and test output so we can take another look.

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `bc1c3a99` (2026-12-27)
**Commit Message**: fix(test): distinguish an unprobed restart from a crash loop

A short test could finish between spawn and the next failed exit. Give a replacement without a readiness check up to one second to stay running, sharing the deadline across retries so a crash loop cannot block teardown. A clean exit or explicit readiness still resolves the failure immediately.

Refs #3168

**File**: `CHANGELOG.md` (modified, +1/-1)
```diff
@@ -69,7 +69,7 @@
 - `devenv test` with the native process manager now reports a process dependency on `start.enable = false` before starting services, instead of waiting indefinitely for the disabled process ([#3215](https://github.com/cachix/devenv/issues/3215)).
 - Fixed auto-activation starting the devenv shell at the project root when you `cd` into a subdirectory. The shell now starts in the directory you entered, like `devenv shell` run from that directory ([#3041](https://github.com/cachix/devenv/issues/3041)).
 - `devenv shell` no longer hangs when the file watcher cannot start, for example when the inotify instance limit (`fs.inotify.max_user_instances`) is reached. The shell now starts without hot reload ([#3281](https://github.com/cachix/devenv/issues/3281)).
-- `devenv test` now fails if a native process is still failing when the test ends. A successful restart counts as recovery even without a readiness probe ([#3168](https://github.com/cachix/devenv/issues/3168)).
+- `devenv test` now fails if a native process keeps crashing even when the test script succeeds. A worker without a readiness probe or watchdog must stay running for one second after a failed attempt to count as recovered ([#3168](https://github.com/cachix/devenv/issues/3168)).
 - `devenv test` now honours `strict_ports: true` and fails on a port conflict, as `devenv up` does, instead of silently moving the service to the next free port ([#3163](https://github.com/cachix/devenv/issues/3163)).
 - `enterShell` now runs from the project root when `devenv shell` starts in a subdirectory, before the shell moves to that subdirectory. Previously it ran in the subdirectory, so commands with relative paths, such as the JavaScript package install, looked in the wrong place.
 - Fixed auto-activation waiting for the next prompt when you `cd` from one devenv project directly into another, so you had to press Enter before the second project's shell started. It now starts right away ([#3129](https://github.com/cachix/devenv/issues/3129)).
```

**File**: `devenv-processes/src/manager.rs` (modified, +2/-2)
```diff
@@ -1713,7 +1713,7 @@ impl ProcessRunner {
             phase: initial_phase(config),
             restart_count: 0,
             exit_status: None,
-            unresolved_failure: false,
+            failure: crate::supervisor_state::FailureState::None,
         };
         let (status_tx, status_rx) = tokio::sync::watch::channel(initial_status);
 
@@ -2070,7 +2070,7 @@ impl ProcessRunner {
                     phase: initial_phase(&handle.resources.config),
                     restart_count: 0,
                     exit_status: None,
-                    unresolved_failure: false,
+                    failure: crate::supervisor_state::FailureState::None,
                 });
             let (cmd_tx, cmd_rx) = mpsc::channel(8);
             handle.supervisor_task = crate::supervisor::spawn_supervisor(
```

**File**: `devenv-processes/src/supervisor.rs` (modified, +2/-2)
```diff
@@ -21,7 +21,7 @@ use crate::config::{ListenKind, ProcessConfig, SupervisionMode};
 use crate::manager::ProcessResources;
 use crate::process_guardian::ProcessScopeRegistry;
 use crate::supervisor_state::{
-    Action, Event, ExitStatus, JobStatus, SupervisorPhase, SupervisorState,
+    Action, Event, ExitStatus, FailureState, JobStatus, SupervisorPhase, SupervisorState,
 };
 
 /// Lifecycle requests serialized with automatic policy in the supervisor loop.
@@ -604,7 +604,7 @@ impl SupervisorRuntime {
         // Scope cleanup can outlive a short test. Make the outcome observable
         // now, without publishing a terminal phase before cleanup completes.
         self.status_tx.send_modify(|status| {
-            status.unresolved_failure = exit_status == ExitStatus::Failure;
+            status.failure = FailureState::from_exit(exit_status);
         });
         self.activity
             .exited(matches!(exit_status, ExitStatus::Success));
```

**File**: `devenv-processes/src/supervisor_state.rs` (modified, +37/-17)
```diff
@@ -74,15 +74,32 @@ impl RestartTrigger {
     }
 }
 
+/// Recovery from a failed exit, independent of the displayed process phase.
+#[derive(Clone, Copy, Debug, PartialEq, Eq)]
+pub enum FailureState {
+    None,
+    Unresolved,
+    /// The replacement has started, but has no readiness signal.
+    UnprobedRetry(Instant),
+}
+
+impl FailureState {
+    pub fn from_exit(status: ExitStatus) -> Self {
+        match status {
+            ExitStatus::Success => Self::None,
+            ExitStatus::Failure => Self::Unresolved,
+        }
+    }
+}
+
 /// Snapshot of supervisor state for external observation.
 #[derive(Clone, Debug)]
 pub struct JobStatus {
     pub phase: SupervisorPhase,
     pub restart_count: usize,
     /// Exit result for the most recently settled child, if one has exited.
     pub exit_status: Option<ExitStatus>,
-    /// A failed child has not yet been followed by readiness or a clean exit.
-    pub unresolved_failure: bool,
+    pub failure: FailureState,
 }
 
 impl JobStatus {
@@ -109,7 +126,7 @@ pub struct SupervisorState {
     startup_deadline: Option<Instant>,
     phase: SupervisorPhase,
     last_exit_status: Option<ExitStatus>,
-    unresolved_failure: bool,
+    failure: FailureState,
 
     watchdog_timeout: Option<Duration>,
     watchdog_require_ready: bool,
@@ -159,7 +176,7 @@ impl SupervisorState {
             startup_deadline: startup_timeout.map(|d: Duration| now + d),
             phase: SupervisorPhase::Starting,
             last_exit_status: None,
-            unresolved_failure: false,
+            failure: FailureState::None,
             watchdog_timeout,
             watchdog_require_ready,
             ready_on_restart: !config.has_readiness_probe() && config.watchdog.is_none(),
@@ -199,7 +216,7 @@ impl SupervisorState {
                     self.watchdog_deadline = Some(now + timeout);
                 }
                 self.phase = SupervisorPhase::Ready;
-                self.unresolved_failure = false;
+                self.failure = FailureState::None;
                 Action::None
             }
             Event::WatchdogPing => {
@@ -209,7 +226,7 @@ impl SupervisorState {
                     if !self.watchdog_require_ready {
                         self.watchdog_armed = true;
                         self.phase = SupervisorPhase::Ready;
-                        self.unresolved_failure = false;
+                        self.failure = FailureState::None;
                     }
                 }
                 Action::None
@@ -227,7 +244,7 @@ impl SupervisorState {
             }
             Event::ProcessExit { status } => {
                 self.last_exit_status = Some(status);
-                self.unresolved_failure = status == ExitStatus::Failure;
+                self.failure = FailureState::from_exit(status);
                 let should_restart = match self.restart_policy {
                     RestartPolicy::Never => false,
                     RestartPolicy::Always => true,
@@ -247,7 +264,7 @@ impl SupervisorState {
     /// Reset after an explicit restart, including its restart budget.
     pub fn reset_for_explicit_restart(&mut self, now: Instant) {
         self.restart_timestamps.clear();
-        self.unresolved_failure = false;
+        self.failure = FailureState::None;
         self.restart_count = 0;
         self.watchdog_armed = false;
         self.watchdog_deadline = None;
@@ -266,10 +283,13 @@ impl SupervisorState {
         self.last_exit_status = None;
         self.startup_deadline = self.startup_timeout.map(|d| now + d);
         self.arm_initial_watchdog(now);
-        // A replacement without a probe or watchdog has no later readiness
-        // signal. As on first launch, starting it is sufficient.
+        // The manager treats an unprobed child as ready on launch. Keep the
+        // retry timestamp so a test can distinguish recovery from a crash loop.
         if self.ready_on_restart {
-            let _ = self.on_event(Event::Ready, now);
+            self.phase = SupervisorPhase::Ready;
+            if self.failure != FailureState::None {
+                self.failure = FailureState::UnprobedRetry(now);
+            }
         }
     }
 
@@ -306,7 +326,7 @@ impl SupervisorState {
             phase: self.phase,
             restart_count: self.restart_count,
             exit_status: self.last_exit_status,
-            unresolved_failure: self.unresolved_failure,
+            failure: self.failure,
         }
     }
 
@@ -1322,7 +1342,7 @@ mod tests {
     }
 
     #[test]
-    fn automatic_restart_without_a_probe_recovers_on_start() {
+    fn unprobed_retry_keeps_the_failure_until_recovery_is_confirmed() {
         let now = Instant::now();
         let mut state = SupervisorState::new(&config_default(), now);
         assert_eq!(
@@ -1334,12 +1354,12 @@ mod tests {
             ),
             Action::Restart
         );
-        assert!(state.status().unresolved_failure);
+        assert_eq!(state.status()
```

**File**: `devenv-tasks/src/tasks.rs` (modified, +26/-8)
```diff
@@ -309,23 +309,41 @@ impl Tasks {
     /// Check for failed children still being cleaned up or restarted. After
     /// teardown these jobs look like normal stops, so sample them before down.
     pub async fn has_unresolved_process_failure(&self) -> bool {
+        use devenv_processes::supervisor_state::FailureState;
+
+        // Only a failed worker without a readiness signal needs a stability
+        // check. Share one bounded wait across all recent retries.
+        const STABLE_FOR: std::time::Duration = std::time::Duration::from_secs(1);
+        let mut statuses = Vec::new();
+        let mut deadline = Instant::now();
         let scheduled: HashSet<_> = self.tasks_order.iter().copied().collect();
         for index in &self.tasks_order {
             let task = self.graph[*index].read().await;
             if task.task.r#type != TaskType::Process || self.is_soft_failure(index, &scheduled) {
                 continue;
             }
             let name = crate::types::process_name(&task.task.name);
-            if self
-                .process_runner
-                .job_state(name)
-                .await
-                .is_some_and(|s| s.unresolved_failure)
-            {
-                return true;
+            if let Some(rx) = self.process_runner.subscribe_status(name).await {
+                match rx.borrow().failure {
+                    FailureState::Unresolved => return true,
+                    FailureState::UnprobedRetry(start) => {
+                        deadline = deadline.max(Instant::from_std(start) + STABLE_FOR);
+                    }
+                    FailureState::None => {}
+                }
+                statuses.push(rx);
             }
         }
-        false
+        if deadline > Instant::now() {
+            tokio::time::sleep_until(deadline).await;
+        }
+        // A further failure can start another retry during the wait. Do not
+        // extend the deadline indefinitely for a repeatedly crashing worker.
+        statuses.iter().any(|rx| match rx.borrow().failure {
+            FailureState::None => false,
+            FailureState::Unresolved => true,
+            FailureState::UnprobedRetry(start) => start.elapsed() < STABLE_FOR,
+        })
     }
 
     /// Get the current task completion status
```

**File**: `tests/test-process-exit/.test.sh` (modified, +12/-2)
```diff
@@ -7,6 +7,16 @@ if [ -f outcome ]; then
   if [ "$phase" = no-probe ]; then phase=ready; fi
   touch release-worker
   for _ in {1..100}; do
+    # Finish as soon as the unprobed replacement starts. A retry that
+    # immediately fails again must not turn a crash loop into a passing test.
+    if [[ "$phase" = crash-loop ]]; then
+      if [ -f retried ]; then
+        touch script-passed
+        exit 0
+      fi
+      sleep 0.05
+      continue
+    fi
     # Don't mistake the first worker's ready state for a successful restart.
     if [[ "$phase" != ready || -f retried ]] &&
       devenv processes list | grep -Eq "^worker[[:space:]]+$phase"; then
@@ -19,7 +29,7 @@ if [ -f outcome ]; then
   exit 1
 fi
 
-for phase in exited gave_up starting ready no-probe; do
+for phase in exited gave_up starting ready no-probe crash-loop; do
   rm -f release-worker script-passed retried worker-ready worker-started
   echo "$phase" > outcome
   status=0
@@ -28,7 +38,7 @@ for phase in exited gave_up starting ready no-probe; do
   test -f script-passed
   case "$phase" in
     exited|ready|no-probe) test "$status" = 0 ;;
-    gave_up|starting)
+    gave_up|starting|crash-loop)
       test "$status" != 0
       grep -q 'A process failed during devenv test' test.log
       ;;
```

**File**: `tests/test-process-exit/devenv.nix` (modified, +8/-1)
```diff
@@ -7,6 +7,7 @@
       if [ -f worker-started ]; then
         case "$(cat outcome)" in
           gave_up) exit 23 ;;
+          crash-loop) touch retried; sleep 0.25; exit 23 ;;
           ready) touch worker-ready ;;
         esac
         touch retried
@@ -19,7 +20,13 @@
       exit 23
     '';
     ready =
-      if builtins.pathExists ./outcome && builtins.readFile ./outcome == "no-probe\n" then
+      if
+        builtins.pathExists ./outcome
+        && builtins.elem (builtins.readFile ./outcome) [
+          "no-probe\n"
+          "crash-loop\n"
+        ]
+      then
         null
       else
         { exec = "test -f worker-ready"; };
```

---

### Incident Patch 2: `fefa081a` (2026-12-27)
**Commit Message**: Merge pull request #3475 from pcbeingused33/fix/deterministic-build-environment

Reuse shell scripts when the build environment is unchanged.

Fixes #3470

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -18,6 +18,7 @@
 ### Bug Fixes
 
 - Restored pure evaluation by default and with `--no-impure`. Projects that need `builtins.getEnv`, `builtins.currentSystem` or `builtins.currentTime` can set `impure: true` in `devenv.yaml` ([#3457](https://github.com/cachix/devenv/issues/3457)).
+- Fixed `devenv shell -- <command>` creating a new `.devenv/shell-<hash>.sh` file on every run when the environment has not changed ([#3470](https://github.com/cachix/devenv/issues/3470)).
 - Fixed concurrent projects claiming the same port while a service waits for its startup dependencies in `devenv up`, `devenv test`, or `devenv tasks run`.
 - Updated bundled Nix to 2.36.1, which fixes downloads that could stall and errors when a binary cache is missing store paths.
 - SecretSpec `as_path` files now stay available while detached processes run under external managers such as
```

**File**: `devenv-nix-backend/src/build_environment.rs` (modified, +42/-4)
```diff
@@ -4,15 +4,15 @@
 //! bypassing the expensive FFI call to get_dev_environment.
 
 use serde::Deserialize;
-use std::collections::HashMap;
+use std::collections::BTreeMap;
 use std::path::Path;
 
 /// A captured build environment from a Nix shell derivation.
 #[derive(Debug, Deserialize)]
 pub struct BuildEnvironment {
-    pub variables: HashMap<String, Variable>,
+    pub variables: BTreeMap<String, Variable>,
     #[serde(rename = "bashFunctions", default)]
-    pub bash_functions: HashMap<String, String>,
+    pub bash_functions: BTreeMap<String, String>,
 }
 
 /// A bash variable with its type and value.
@@ -29,7 +29,7 @@ pub enum Variable {
         value: Vec<String>,
     },
     Associative {
-        value: HashMap<String, String>,
+        value: BTreeMap<String, String>,
     },
     #[serde(other)]
     Unknown,
@@ -238,4 +238,42 @@ mod tests {
         assert!(!bash.contains("HOME="));
         assert!(bash.contains("PATH="));
     }
+
+    #[test]
+    fn test_to_bash_deterministic() {
+        let mut vars = Vec::new();
+        for i in 0..20 {
+            vars.push(format!(
+                r#""VAR_{i:02}": {{"type": "exported", "value": "val_{i}"}}"#
+            ));
+        }
+        let mut assoc_entries = Vec::new();
+        for i in 0..20 {
+            assoc_entries.push(format!(r#""key_{i:02}": "v_{i}""#));
+        }
+        vars.push(format!(
+            r#""ASSOC": {{"type": "associative", "value": {{{}}}}}"#,
+            assoc_entries.join(", ")
+        ));
+
+        let mut funcs = Vec::new();
+        for i in 0..20 {
+            funcs.push(format!(r#""fn_{i:02}": "echo {i}\n""#));
+        }
+
+        let json = format!(
+            r#"{{"variables": {{{}}}, "bashFunctions": {{{}}}}}"#,
+            vars.join(", "),
+            funcs.join(", ")
+        );
+
+        let first = BuildEnvironment::from_json(&json)
+            .expect("parse failed")
+            .to_bash();
+        let second = BuildEnvironment::from_json(&json)
+            .expect("parse failed")
+            .to_bash();
+
+        assert_eq!(first, second);
+    }
 }
```

---

### Incident Patch 3: `eec3258b` (2026-12-25)
**Commit Message**: fix(hook): skip unnecessary devenv launches at Fish prompts

Check physical ancestors for a project file on every prompt. Fall back to the CLI when a trust entry could supply an out-of-tree project, so new markers and bindings work without a directory change.

Refs #3367

Assisted-by: Codex (GPT-6.3 Astra)

**File**: `CHANGELOG.md` (modified, +1/-0)
```diff
@@ -4,6 +4,7 @@
 
 ### Improvements
 
+- Fish prompts now skip starting devenv when there is no local project or possible out-of-tree binding ([#3367](https://github.com/cachix/devenv/issues/3367)).
 - Updated the bundled SecretSpec CLI and library to 0.22.0.
 - Made cache directory traversal more resilient when directories are renamed during a scan.
 - Machines now accept existing NixOS, nix-darwin, and Home Manager configurations from flake inputs.
```

**File**: `devenv/hooks/hook.fish` (modified, +34/-3)
```diff
@@ -3,9 +3,8 @@
 
 # The project dir we last auto-activated. Lets you `exit` a devenv shell back to
 # the parent shell without it immediately re-spawning; cleared once you cd
-# elsewhere. `devenv hook-should-activate` is cheap (static binary), so apart
-# from this guard the hook runs it every prompt — no result caching, so
-# `devenv allow`/`revoke` take effect on the next prompt without a re-`cd`.
+# elsewhere. Recheck project markers and trust on every prompt so changes
+# take effect without a re-`cd`.
 set -q _DEVENV_HOOK_ACTIVATED; or set -g _DEVENV_HOOK_ACTIVATED ""
 # Last directory reported as untrusted, so the "not allowed" hint is shown once
 # per entry rather than on every prompt.
@@ -106,6 +105,33 @@ function _devenv_hook --on-event fish_prompt
     end
 end
 
+# Rust still decides trust, including out-of-tree projects from allow --from.
+function _devenv_hook_may_activate
+    set -l dir (builtin pwd -P)
+    test (count $dir) -eq 1; or return 0
+    while true
+        test -e "$dir/devenv.nix"; and return 0
+        test "$dir" = /; and break
+        set dir (builtin path dirname "$dir"); or return 0
+    end
+
+    set -l home "$DEVENV_HOME"
+    if test -z "$home"
+        if string match -q '/*' -- "$XDG_DATA_HOME"
+            set home "$XDG_DATA_HOME/devenv"
+        else
+            test -n "$HOME"; or return 0
+            set home "$HOME/.local/share/devenv"
+        end
+    end
+    test -e "$home/allowed"; or return 1
+    # A JSON entry with a source can activate without a local marker.
+    # Defer to the CLI on escaped keys, unusual files or read errors.
+    test -f "$home/allowed"; and test -r "$home/allowed"; or return 0
+    string match -rq '"from"|\x5c' <"$home/allowed"
+    test $status -ne 1
+end
+
 # One activation check for $PWD; `_devenv_hook` repeats it after following the
 # user out of a devenv shell.
 function _devenv_hook_check
@@ -115,6 +141,11 @@ function _devenv_hook_check
     end
     set -g _DEVENV_HOOK_ACTIVATED ""
 
+    if not _devenv_hook_may_activate
+        set -g _DEVENV_HOOK_UNTRUSTED ""
+        return
+    end
+
     # Suppress stderr when re-checking the same untrusted PWD (hint already shown).
     set -l project_dir
     if test "$_DEVENV_HOOK_UNTRUSTED" = "$PWD"
```

**File**: `devenv/src/commands/hook.rs` (modified, +4/-5)
```diff
@@ -27,9 +27,9 @@ const HOOK_NU: &str = include_str!(concat!(env!("OUT_DIR"), "/hook.nu"));
 
 /// The hook script template for `shell`.
 ///
-/// The hook runs `devenv hook-should-activate` on every prompt — cheap with the
-/// static binary — so there's no per-directory activation cache to invalidate;
-/// `devenv allow`/`revoke` take effect on the next prompt automatically.
+/// Hooks recheck activation on each prompt so `devenv allow` and `devenv revoke`
+/// take effect without a directory change. Fish skips the CLI when it can
+/// rule out both a local project and an out-of-tree binding.
 fn hook_template(shell: &HookShell) -> &'static str {
     match shell {
         HookShell::Bash => HOOK_BASH,
@@ -455,8 +455,7 @@ mod tests {
 
     #[test]
     fn test_hook_script_runs_should_activate() {
-        // The hook calls `hook-should-activate` every prompt; there's no trust-DB
-        // path baked into the script anymore (no caching to invalidate).
+        // The CLI makes the final activation decision for every shell.
         for shell in [
             HookShell::Bash,
             HookShell::Zsh,
```

**File**: `devenv/tests/hook_outer_shell_survives.rs` (modified, +43/-0)
```diff
@@ -35,6 +35,7 @@ fn have(shell: &str) -> bool {
 fn fake_project() -> tempfile::TempDir {
     let tmp = tempfile::tempdir().unwrap();
     fs::create_dir_all(tmp.path().join(".devenv")).unwrap();
+    fs::write(tmp.path().join("devenv.nix"), "{}").unwrap();
     tmp
 }
 
@@ -486,6 +487,46 @@ esac
     }
 }
 
+#[test]
+fn fish_skips_empty_directories_but_rechecks_markers_and_bindings() {
+    if !have("fish") {
+        return;
+    }
+    let tmp = tempfile::tempdir().unwrap();
+    let child = tmp.path().join("child");
+    fs::create_dir(&child).unwrap();
+    let (shim, calls) = devenv_shim();
+    let script = format!(
+        r#"set -e DEVENV_ROOT; set -e _DEVENV_HOOK_DIR
+set -gx DEVENV_HOME {root:?}
+{bin} hook fish | source
+{path}
+builtin cd {child:?}
+emit fish_prompt
+emit fish_prompt
+test -e {calls:?}; and exit 1
+touch ../devenv.nix
+emit fish_prompt
+test -e {calls:?}; or exit 2
+rm ../devenv.nix {calls:?}
+echo '{{"path":"/elsewhere"}}' >../allowed
+emit fish_prompt
+test -e {calls:?}; and exit 3
+echo '{{"path":"/elsewhere","from":"github:example/demo"}}' >../allowed
+emit fish_prompt"#,
+        root = tmp.path(),
+        bin = devenv_bin(),
+        path = fish_path_override(shim.path()),
+    );
+    let out = run("fish", &script);
+    assert!(
+        out.status.success(),
+        "{}",
+        String::from_utf8_lossy(&out.stderr)
+    );
+    assert_eq!(fs::read_to_string(calls).unwrap(), "hook-should-activate\n");
+}
+
 #[test]
 fn fish_activation_skips_if_already_active() {
     // `_devenv_hook_activate` is the final guard before spawning. It must
@@ -794,6 +835,8 @@ fn activates_sibling_without_waiting_for_the_next_prompt() {
         let project_b = parent.path().join("project-b");
         fs::create_dir_all(project_a.join(".devenv")).unwrap();
         fs::create_dir_all(project_b.join(".devenv")).unwrap();
+        fs::write(project_a.join("devenv.nix"), "{}").unwrap();
+        fs::write(project_b.join("devenv.nix"), "{}").unwrap();
         let hook_dir = tempfile::tempdir().unwrap();
         let hook = generated_hook(shell, &[], hook_dir.path());
         let (shim_dir, calls) = sibling_activation_shim(&project_a, &project_b);
```

#### Recent Merged Pull Requests:
- **PR #3477** (2026-12-27): fix(containers): quote args array in copyScript (@pcbeingused33)
- **PR #3476** (2026-12-27): fix(eval-cache): recreate corrupt sqlite cache and warn user (@pcbeingused33)
- **PR #3475** (2026-12-27): fix(nix-backend): use BTreeMap for deterministic BuildEnvironment scripts (@pcbeingused33)
- **PR #3471** (2026-12-27): fix(hook): skip unnecessary devenv launches at Fish prompts (@repparw)
- **PR #3467** (2026-12-27): fix(nix): enforce project purity on each evaluator (@domenkozar)
- **PR #3463** (2026-12-25): fix(git-hooks): recognize hooks registered by prek in Git config (@domenkozar)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. test): distinguish an unprobed restart from a crash loop

**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in cachix/devenv. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bc1c3a99`: test): distinguish an unprobed restart from a crash loop. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- `devenv test` now fails if a native process keeps crashing even when the test script succeeds. A worker without a readiness probe or watchdog must stay running for one second after a failed attempt to count as recovered ([#3168](https://github.com/cachix/devenv/issues/3168)).
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- `devenv test` now fails if a native process is still failing when the test ends. A successful restart counts as recovery even without a readiness probe ([#3168](https://github.com/cachix/devenv/issues/3168)).
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bc1c3a99` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
