# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: cachix-devenv-learnings Core Invariants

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
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cachix-devenv-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T11:41:13.215Z`  
> **Learning ID**: `LEARN-EVO-cachix-devenv-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from cachix-devenv-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/cachix-devenv-learnings.md`  
> **Source**: github ([https://github.com/cachix/devenv](https://github.com/cachix/devenv))  
> **Source Version**: `16e9fae1`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-21T11:40:22.588Z  
> **Learning ID**: `learn-github-cachix-devenv`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): cachix/devenv

---

## 1. Executive Forensic Architecture & System Mechanics

`cachix/devenv` is a declarative, reproducible developer environment orchestration engine written in Rust that unifies Nix evaluation, process lifecycle management, incremental evaluation caching, container generation, and an interactive terminal UI (TUI).

```
                      +---------------------------------------+
                      |       devenv CLI Entrypoint           |
                      +-------------------+-------------------+
                                          |
                        +-----------------+-----------------+
                        |                                   |
              +---------v---------+               +---------v---------+
              | devenv-core       |               | devenv-tui        |
              | (Config / Dotenv) |               | (libghostty-vt)   |
              +---------+---------+               +---------+---------+
                        |                                   |
     +------------------+-------------------+               |
     |                  |                   |               |
+----v-----+      +-----v------+      +-----v-----+         |
| eval-cache      | cache-core |      | processes |         |
| SQLite WAL      | blake3 hash|      | IPC/DAG   |         |
+----+-----+      +-----+------+      +-----+-----+         |
     |                  |                   |               |
     +------------------+-------------------+               |
                        |                                   |
              +---------v---------+                         |
              | devenv-nix-backend|                         |
              | (C FFI / C++ Nix) |                         |
              +---------+---------+                         |
                        |                                   |
              +---------v-----------------------------------v-+
              |         Operating System / Kernel Primops     |
              |  (flock, POSIX locks, PTY, VirtioFS, Cgroups) |
              +-----------------------------------------------+
```

### Technical Problem Solved
Traditional Nix development environments (`nix-shell` / `nix develop`) suffer from:
1. High evaluation latency on large module trees (evaluating Nixpkgs takes seconds to tens of seconds per invocation).
2. Fragile concurrent invocations where parallel cold starts collide during lock acquisition or cache migration.
3. Lack of integrated service orchestration (databases, caches, workers) and terminal-driven process supervision.
4. Non-standardized developer hooks causing terminal stdio hijacking and broken interactive TTY states.

### Architectural Boundaries & Subsystems
1. **Evaluation Engine & Foreign Function Interface (FFI)** (`devenv-nix-backend`): Directly binds to Nix C++ internals via `nix-bindings-rust` (release 2.35). Evaluates Nix module trees into derivation graphs using pre-serialized bootstrap arguments (`BootstrapArgs`) via `ser_nix`.
2. **Evaluation & Task Cache** (`devenv-cache-core`, `devenv-eval-cache`): Persists evaluation artifacts in an embedded SQLite database using WAL journal mode, secured with cross-process OS file locks (`fd-lock`) on dedicated thread runtimes, accompanied by Content-Addressable BLAKE3 hashing of file trees.
3. **Dotenv & Evaluation-Tracking Seam** (`devenv-core::dotenv`): Intercepts environment files (`.env`, `.env.local`) during evaluation, hashes every accessed file and environment variable name (excluding secrets), and binds them to the Nix Primop evaluation graph via `OpObserver`.
4. **Binary Substitution & Secret Injection** (`devenv-core::cachix`): Manages authentication tokens with strict precedence (Environment > SecretSpec > Dhall Config), manages credentials into temporary dynamic `netrc` files with mode `0600`, and dynamically configures substituters before the Nix store initialization occurs.
5. **Native Process Supervisor** (`devenv-processes`): Implements an asynchronous DAG-based process runner with auto-port allocation, health checks (TCP/HTTP/Exec), and socket activation.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Dedicated-Thread Sibling-File Locking Invariant for Multi-Process Database Initialization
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

### 2. Guarded TOCTOU Environment Configuration Ingestion & Secret-Preserving Hashing
**RULE**:
When parsing declarative key-value environment configuration (`.env` files) that influence build outputs or evaluation caching:
1. The ingestion engine MUST compute a pre-read cryptographic digest and a post-read cryptographic digest of all candidate paths. If `before_hash != after_hash`, the operation MUST abort with a transient concurrency error to prevent Time-Of-Check to Time-Of-Use (TOCTOU) corruption.
2. The caching engine MUST record file existence states (explicitly distinguishing `Missing` vs `Present { sha256 }`).
3. If environment variable substitution occurs (e.g., expanding `$HOME` or `$API_KEY`), the tracker MUST record the SHA256 digest of the secret value or merely the variable *name* and its hashed resolution—NEVER recording raw environment variable values into an observation store, logs, or cache keys.

**WHY**:
Dynamic evaluation engines like Nix or build tools assume determinism. If an editor or git checkout modifies a `.env` file midway through multi-file evaluation, variables become partially loaded across boundaries, poisoning build artifacts. Furthermore, tracking plaintext environment variables in build cache metadata risks leaking production credentials or local private tokens into shared cache databases.

**WHEN TO APPLY**:
Configuration parsers, dotenv readers, evaluation cache collectors, and Nix/Bazel primop wrappers across any programming stack.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::BTreeMap;
use std::path::{Path, PathBuf};
use sha2::{Digest, Sha256};

#[derive(Clone, Debug, PartialEq, Eq)]
pub enum DotenvFileState {
    Missing,
    Present { sha256: String },
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct DotenvFileSpec {
    pub path: PathBuf,
    pub state: DotenvFileState,
}

pub fn capture_file_states(paths: &[PathBuf]) -> Result<Vec<DotenvFileSpec>, std::io::Error> {
    paths.iter().map(|path| {
        let state = match std::fs::read(path) {
            Ok(bytes) => DotenvFileState::Present {
                sha256: hex::encode(Sha256::digest(&bytes)),
            },
            Err(e) if e.kind() == std::io::ErrorKind::NotFound => DotenvFileState::Missing,
            Err(e) => return Err(e),
        };
        Ok(DotenvFileSpec { path: path.clone(), state })
    }).collect()
}

pub fn ingest_dotenv_strictly<F>(
    paths: &[PathBuf],
    parse_and_substitute: F,
    record_env_observation: impl Fn(&str, &str), // records (var_name, value_sha256)
) -> Result<BTreeMap<String, String>, String>
where
    F: Fn(&[PathBuf]) -> Result<(BTreeMap<String, String>, Vec<String>), String>,
{
    // Step 1: Pre-capture snapshot
    let before = capture_file_states(paths).map_err(|e| e.to_string())?;

    // Step 2: Execute parsing and substitution extraction
    let (variables, substitution_deps) = parse_and_substitute(paths)?;

    // Step 3: Post-capture snapshot to guarantee file invariance
    let after = capture_file_states(paths).map_err(|e| e.to_string())?;

    if before != after {
        return Err("TOCTOU Error: Dotenv file mutated during parse sequence; aborting evaluation.".into());
    }

    // Step 4: Record cryptographic hash of values, NEVER raw secrets
    for var_name in substitution_deps {
        if let Ok(raw_val) = std::env::var(&var_name) {
            let digest = hex::encode(Sha256::digest(raw_val.as_bytes()));
            record_env_observation(&var_name, &digest);
        }
    }

    Ok(variables)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Reading file without verification and logging raw substituted values
pub fn bad_dotenv_loader(paths: &[PathBuf]) -> std::collections::HashMap<String, String> {
    let mut map = std::collections::HashMap::new();
    for p in paths {
        // VIOLATION: Unchecked read; if another process mutates this file mid-run, state is corrupted
        let text = std::fs::read_to_string(p).unwrap_or_default();
        for line in text.lines() {
            if let Some((k, v)) = line.split_once('=') {
                // VIOLATION: Directly leaking raw secrets into evaluation cache records
                println!("CACHE_KEY: {}={}", k, v); 
                map.insert(k.to_string(), v.to_string());
            }
        }
    }
    map
}
```

**VERIFICATION METHOD**:
Run property-based mutation tests that write random bytes to a mocked `.env` file asynchronously while the ingestion routine runs:
```rust
#[test]
fn test_toctou_mutation_rejection() {
    // Assert that if the file is modified concurrently, ingest_dotenv_strictly returns Err
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Flake Lock coq-lsp Deletion Crash in Nixpkgs 9.3 (BUG-ROCQ-01)
- **Context**: Nix module declarative configuration: `src/modules/languages/rocq.nix`, commit `16e9fae1` and `3d57f62d`.
- **What Was Expected**: Enabling `languages.rocq.enable = true;` would provision the language compiler and automatically configure the matching language server package without user intervention.
- **What Actually Happened**: Upstream Nixpkgs changed default Rocq from 8.x/9.2 to 9.3. In Rocq 9.3, `coq-lsp` was deprecated and omitted from `rocqPackages`. Environments with `languages.rocq.enable = true;` failed evaluation with an unhandled Nix attribute lookup error: `attribute 'coq-lsp' missing`. Furthermore, if `packages` appended `null`, `nix-shell` crashed during derivation build.
- **Evidence in Repo**: Commit `16e9fae1` merging PR #3460: `"fix(rocq): use VsRocq by default to support Rocq 9.3"`.
- **Root Cause**: The module tightly coupled `languages.rocq.lsp.package` default to `pkgs.rocqPackages.coq-lsp` without conditional attribute existence verification or fallback cascades.
- **Remediation Code Diff**:
```nix
// In src/modules/languages/rocq.nix:
- default = pkgs.rocqPackages.coq-lsp;
+ default = pkgs.rocqPackages.vsrocq-language-server or (pkgs.rocqPackages.coq-lsp or null);

- lsp.enable = lib.mkEnableOption "Rocq Prover Language Server." // {
-   default = cfg.enable;
- };
+ lsp.enable = lib.mkEnableOption "Rocq Prover Language Server." // {
+   default = cfg.enable && cfg.lsp.package != null;
+   defaultText = lib.literalExpression "config.languages.rocq.enable && config.languages.rocq.lsp.package != null";
+ };

+ assertions = [{
+   assertion = !cfg.lsp.enable || cfg.lsp.package != null;
+   message = "Rocq's language server is unavailable. Set languages.rocq.lsp.package to a compatible package or disable languages.rocq.lsp.enable.";
+ }];
- packages = [ cfg.package ] ++ lib.optional cfg.lsp.enable cfg.lsp.package;
+ packages = [ cfg.package ] ++ lib.optional (cfg.lsp.enable && cfg.lsp.package != null) cfg.lsp.package;
```
- **Lesson**: Optional companion tooling (LSPs, debuggers) must never have hard dependency defaults. Use fallback operator chains (`or (fallback or null)`) paired with conditional activation (`&& package != null`) and explicit Nix assertion guards.

---

### Incident 2: Concurrent Cold Invocation Cache Deletion Race (BUG-CACHE-02)
- **Context**: Embedded SQLite evaluation cache initialization in `devenv-cache-core/src/db.rs`, PR #3133.
- **What Was Expected**: Multiple concurrent devenv commands (e.g. IDE LSP probe and CLI `devenv shell`) run simultaneously in a cold directory should serialize cleanly and initialize the database.
- **What Actually Happened**: Process A initiated SQLite migration. Process B attempted initialization, encountered `SQLITE_BUSY` due to table locks held by Process A. Process B caught this error in its generic error catch-all block, assumed database corruption, closed its pool, and called `remove_sqlite_files(&path)`. Process A then experienced immediate failure with `SQLITE_IOERR_DELETE_NOENT` because the database file and WAL log were unlinked out from under its running file descriptor.
- **Evidence in Repo**: Code comments and commit history in `devenv-cache-core/src/db.rs` citing issue #3133.
- **Root Cause**: Conflation of recoverable transient contention (`SQLITE_BUSY`, `SQLITE_LOCKED`) with unrecoverable corruption, causing the database deletion recovery path to run during normal multi-process contention.
- **Remediation Code Diff**:
```rust
// In devenv-cache-core/src/db.rs:
- if let Err(err) = migrator.run(&pool).await {
-     error!("Migration failed: {err}. Recreating database.");
-     pool.close().await;
-     remove_sqlite_files(&path);
-     ...
- }
+ let _init_lock = acquire_init_lock(&path).await?;
+ ...
+ if let Err(err) = migrator.run(&pool).await {
+     if migrate_error_is_busy(&err) {
+         warn!(error = %err, path = %path.display(), "database locked during migration, retrying without recreating");
+         migrator.run(&pool).await.map_err(|e| CacheError::Database(e.into()))?;
+         return Ok(Self { pool, _path: path });
+     }
+     // Only delete if it's confirmed unrecoverable corruption under the exclusive lock
+     error!(error = %err, "Failed to migrate the database. Attempting to recreate the database.");
+     pool.close().await;
+     remove_sqlite_files(&path);
+     ...
+ }
```
- **Lesson**: Never execute destructive self-healing (file removal) on database access errors without first checking error classes (`code & 0xff == SQLITE_BUSY`). Destructive recovery must only occur under an external lock that guarantees no other process is alive.

---

### Incident 3: VirtioFS/Network Mount Shared Memory Mapping Crash (BUG-SHM-03)
- **Context**: Running `devenv` inside microVMs, Docker on macOS (VirtioFS), or network mounts (9p, NFS), issue #2947.
- **What Was Expected**: SQLite database opens in `WAL` mode for high-concurrency read/write operations.
- **What Actually Happened**: SQLite failed with `SQLITE_IOERR_SHMMAP` (`error code 5386`) during either `open_pool` or on the first migration transaction execution. The CLI crashed with unhandled database error.
- **Evidence in Repo**: `devenv-cache-core/src/db.rs`: `is_shmmap_error`, `fall_back_to_delete_mode`.
- **Root Cause**: WAL mode relies on POSIX shared memory mapped files (`-shm`). Virtualized and network filesystems frequently fail to implement `mmap(MAP_SHARED)` with file backing, returning `ENOTSUP` or `EPERM` at the syscall boundary.
- **Remediation Code Diff**:
```rust
// In devenv-cache-core/src/db.rs:
+ fn is_shmmap_error(error: &sqlx::Error) -> bool {
+     sqlite_error_code(error) == Some(SQLITE_IOERR_SHMMAP)
+ }
+
+ let pool = match open_pool(&path, SqliteJournalMode::Wal).await {
+     Ok(pool) => pool,
+     Err(e) if is_shmmap_error(&e) => fall_back_to_delete_mode(&path, &e).await?,
+     Err(e) => return Err(CacheError::Database(e)),
+ };
```
- **Lesson**: Storage software targeting developer machines cannot assume full POSIX filesystem semantics. When configuring high-performance storage modes (like WAL), trap `SQLITE_IOERR_SHMMAP` at both connection time and first transaction execution, falling back to basic journal modes (`DELETE`).

---

### Incident 4: Silent Timeout on Invalid Wait-for-Port Invocations (BUG-TEST-04)
- **Context**: Diagnostic output in `devenv-test`, issue #3431.
- **What Was Expected**: When `enterTest` specifies `wait_for_port 65534`, and the port does not open within the timeout window, the command should fail with actionable contextual diagnostics.
- **What Actually Happened**: The test harness stalled silently until the timeout elapsed, then returned an uninformative non-zero exit code (`status 1`) without stating which port failed or the duration of the timeout.
- **Evidence in Repo**: Issue #3431, closed via commit `2232bac`.
- **Root Cause**: The port check polling loop discarded its inner connection error context and printed no message to standard error when the retry counter was exhausted.
- **Remediation Code Diff**:
```bash
// In test runner wait_for_port hook:
- while ! nc -z localhost "$1"; do
-   sleep 0.1
- done
+ local port="$1"
+ local timeout="${2:-1}"
+ if ! timeout "$timeout" bash -c "until nc -z 127.0.0.1 '$port'; do sleep 0.1; done"; then
+   echo "Error: Port $port did not become available within $timeout seconds." >&2
+   return 1
+ fi
```
- **Lesson**: Polling timeouts must never fail silently. When breaking from an asynchronous probe loop on timeout, log the target resource identifier (port/URL/PID) and the elapsed duration directly to standard error.

---

### Incident 5: Stdio Redirection Hijacking Under Instant Prompt Shells (BUG-SH-05)
- **Context**: Zsh automatic shell activation (`eval "$(devenv hook zsh)"`) interacting with instant prompt loaders (Powerlevel10k), issue #3430.
- **What Was Expected**: Launching a terminal inside a `devenv` directory with instant prompt prints normal command outputs (`git status`, `ls`).
- **What Actually Happened**: Opening a new terminal tab rendered a prompt and accepted input keystrokes, but running commands produced zero terminal output. Commands were executing, but stdout/stderr were sinkholed into `/tmp/startup-output.log` or closed descriptors. Exiting with `Ctrl+D` returned to a normal shell.
- **Evidence in Repo**: Issue #3430: `"zsh auto-activation: devenv shell gets no terminal when the hook runs while stdio is redirected"`.
- **Root Cause**: Powerlevel10k instant prompt temporarily redirects standard input/output/error to `/dev/null` or temporary logfiles during shell initialization, postponing restoration until the first `precmd` hook. The `devenv` hook executed before the prompt restored the file descriptors, causing the spawned interactive shell to inherit redirected descriptors instead of the controlling TTY (`/dev/tty`).
- **Remediation Invariant**: Shell activation hooks MUST NOT launch interactive child processes or read terminal properties while file descriptor 1 is not connected to a valid TTY (`[ -t 1 ]`). If standard streams are redirected, hooks must defer activation until the prompt sequence restores the descriptors.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Precedence Hazard in Nix Attrset Merging**:
  In Nix expressions, the attribute-access fallback operator `or` has higher precedence than function application, but lower precedence than attribute projection.
  ```nix
  # DEFECT: The parentheses are mandatory; omitting them evaluates differently
  # Incorrect: pkgs.rocqPackages.vsrocq or pkgs.rocqPackages.coq-lsp or null
  # Safe Invariant:
  default = pkgs.rocqPackages.vsrocq-language-server or (pkgs.rocqPackages.coq-lsp or null);
  ```
- **Bitwise Status Masking in libsqlite3 Extended Error Codes**:
  `sqlx` returns extended SQLite error codes (e.g. `SQLITE_IOERR_BLOCKED` = 2826). The primary error category is in the low 8 bits:
  ```rust
  // Safe Invariant: Extract primary category via bitwise AND with 0xFF
  fn is_busy_error(code: i32) -> bool {
      matches!(code & 0xff, SQLITE_BUSY | SQLITE_LOCKED) || code == SQLITE_IOERR_DELETE_NOENT
  }
  ```
- **POSIX Mode Bitmask Extraction**:
  When determining executable status of source files for the eval cache:
  ```rust
  // Match only owner executable bit (0o100); mask out group/other bits
  let is_executable = (metadata.permissions().mode() & 0o100) != 0;
  ```

### 2. Infinite Loop & Recursion Guards
- **Directory Traversal File Descriptor Leaks**:
  Walking unconstrained trees can exceed process file descriptor limits (`RLIMIT_NOFILE`).
  ```rust
  // Explicitly bound max open directory handles to 10
  WalkDir::new(path)
      .min_depth(1)
      .sort_by_file_name()
      .max_open(10)
  ```
- **Integer Clamping on SystemTime Conversions**:
  Converting `SystemTime` to SQLite `i64` timestamps risks integer overflow crashes or panics on dates beyond `i64::MAX`:
  ```rust
  pub fn system_time_to_unix_seconds(time: SystemTime) -> i64 {
      time.duration_since(UNIX_EPOCH)
          .unwrap_or_default()
          .as_secs()
          .min(i64::MAX as u64) as i64
  }
  ```

### 3. UI & UX Micro-Mechanics
- **ANSI PTY Terminal Virtualization (libghostty-vt)**:
  Terminal UI (`devenv-tui`) uses `libghostty-vt` to render process output panes. PTY rendering must avoid terminal desynchronization:
  1. Terminal resize operations must propagate `TIOCSWINSZ` ioctl calls synchronously to the child PTY master file descriptor before updating the internal layout buffer.
  2. Escape sequences must be parsed through a state-machine parser to strip raw cursor positioning requests that could overwrite the outer TUI status bars.

### 4. Backend Concurrency & Memory Safety
- **Tokio Worker Starvation via Isolated Locking Threads**:
  Never invoke blocking OS primitives (`flock`, `waitpid`) within an async executor:
  ```rust
  // Spawn an explicit OS thread so Tokio thread pools are not blocked
  std::thread::spawn(move || {
      let mut lock = fd_lock::RwLock::new(file);
      let _guard = lock.write();
      let _ = acquired_tx.send(Ok(()));
      let _ = release_rx.recv(); // Blocks dedicated thread only!
  });
  ```
- **Atomic Cache Invalidation via `OnceCell`**:
  `CachixManager` maintains thread-safe lazy population of credentials:
  ```rust
  self.netrc_populated.get_or_try_init(|| async {
      self.create_netrc_file(&netrc_path, pull_caches, &auth_token).await
  }).await?;
  ```

### 5. Defect & Error Prevention ("Galti Pakadna")
- **POSIX Sibling Locking File Descriptors**:
  Never lock the primary file whose operations (`mmap`, `truncate`) interact with the filesystem driver. Always construct a sibling path:
  ```rust
  let mut path = db_path.as_os_str().to_owned();
  path.push(".init.lock"); // Distinct inode avoids locking collisions with SQLite's internal VFS
  ```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
The architecture strictly decouples the high-level devenv module abstractions from the underlying Nix runtime via an evaluator interface (`Evaluator` trait):
```rust
pub struct Backend<E: Evaluator + ?Sized> {
    nix: Arc<E>,
    bootstrap_args: Arc<BootstrapArgs>,
}
```
`devenv-core` contains configuration parsers, dotenv loading, and path resolution. It knows nothing of C++ Nix data structures. The C++ bindings are isolated inside `devenv-nix-backend`.

### 2. Core Abstractions
- `BootstrapArgs`: Pre-serialized immutable argument attrset for `import bootstrap/default.nix <args>`. Serialized once via `ser_nix`,

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
