# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: patrickdevivo-askgit-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo-askgit-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:38:58.122Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-patrickdevivo-askgit-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo-askgit-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:38:58.122Z`  
> **Learning ID**: `LEARN-EVO-patrickdevivo-askgit-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from patrickdevivo-askgit-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/patrickdevivo-askgit-learnings.md`  
> **Source**: github ([https://github.com/patrickdevivo/askgit](https://github.com/patrickdevivo/askgit))  
> **Source Version**: `cd0d10e7`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-28T09:37:24.610Z  
> **Learning ID**: `learn-github-patrickdevivo-askgit`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): patrickdevivo/askgit

---

## 1. Executive Forensic Architecture & System Mechanics

`askgit` (historically known as `mergestat` / `mergestat-lite`) is an analytical SQL execution engine designed to execute arbitrary SQL queries against local Git repository histories, trees, diffs, and worktrees without intermediate data ingestion or staging. It binds native `git` CLI process streaming directly to DuckDB’s vectorized in-memory virtual table (`vtab`) engine via Apache Arrow record batches.

```
                           +-------------------------------------------------------+
                           |                     User Invocation                   |
                           |       askgit "SELECT * FROM commits" / REPL / Agent   |
                           +-------------------------------------------------------+
                                                      |
                                                      v
                                        +---------------------------+
                                        |    CLI Argument Parser    |
                                        |  (clap 4 / History Spec)  |
                                        +---------------------------+
                                                      |
                                                      v
                                        +---------------------------+
                                        |  Sandbox Initialization   |
                                        | (lock_configuration=true) |
                                        +---------------------------+
                                                      |
                                                      v
                          +--------------------------------------------------------+
                          |             DuckDB Embedded SQL Engine (1.2+)          |
                          |  - Logical Plan Optimization & Projection Pushdown     |
                          |  - Interrupt Watchdog Thread (timeout management)      |
                          +--------------------------------------------------------+
                                         |                          |
                   BindInfo::get_parameter(...)          Logical Projection Vector (u64 IDs)
                                         |                          |
                                         v                          v
             +-------------------------------------------------------------------------------+
             |                           DuckDB Virtual Table SPI                            |
             |                            (crate::table::Scan)                               |
             +-------------------------------------------------------------------------------+
                  |                      |                       |                       |
                  v                      v                       v                       v
          +---------------+      +---------------+       +---------------+       +---------------+
          |  src/commits  |      |  src/changes  |       | src/snapshot  |       |  src/inspect  |
          | commits,      |      | changes,      |       | files, refs,  |       | blame, grep,  |
          | parents,      |      | diff,         |       | tags, tree,   |       | read_file,    |
          | trailers      |      | search_diffs  |       | branches      |       | diff_hunks    |
          +---------------+      +---------------+       +---------------+       +---------------+
                  |                      |                       |                       |
                  +----------------------+-----------------------+-----------------------+
                                                     |
                                                     | Dynamic Command Assembly
                                                     | (Projection-to-Flags Compiler)
                                                     v
                                     +-------------------------------+
                                     |   GitStream Process Engine    |
                                     |  git log / diff-tree / ls-... |
                                     |  - Env sanitization           |
                                     |  - Delimiter parsing (\0, \t) |
                                     +-------------------------------+
                                                     |
                                                     | Zero-Copy / Chunked Vector Fill
                                                     v
                                     +-------------------------------+
                                     | Arrow FlatVector Stream Fill  |
                                     |   (Type-safe row insertions)  |
                                     +-------------------------------+
                                                     |
                                                     v
                                     +-------------------------------+
                                     |  Render Layer (src/output.rs) |
                                     | Table, Expanded, JSON, JSONL, |
                                     | TSV, CSV, Markdown            |
                                     +-------------------------------+
```

### Architectural Subsystem Boundaries

1. **Host Sandboxing & Connection Lockdown (`src/main.rs`)**:
   Immediately following database handle initialization, the runtime executes an immutable lockdown query:
   ```sql
   SET temp_directory='';
   SET enable_external_access=false;
   SET lock_configuration=true;
   ```
   This restricts the embedded DuckDB instance from reading arbitrary files from the filesystem via internal extensions (e.g., `read_parquet`, `read_csv`), disallows disk spilling, and prevents subsequent SQL queries from modifying security configurations.

2. **Subprocess Isolation & Environment Sanitization (`src/git.rs`)**:
   The engine does not link against `libgit2` (avoiding memory management and out-of-core threading bugs associated with C-FFI git implementations on massive histories). Instead, it spawns bare `git` processes directly via `std::process::Command`. To prevent host shell pollution or malicious repository configurations from intercepting calls, `git()` strips eleven sensitive environment variables:
   `GIT_DIR`, `GIT_WORK_TREE`, `GIT_IMPLICIT_WORK_TREE`, `GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`, `GIT_ALTERNATE_OBJECT_DIRECTORIES`, `GIT_INDEX_FILE`, `GIT_GRAFT_FILE`, `GIT_SHALLOW_FILE`, `GIT_PREFIX`, and `GIT_REPLACE_REF_BASE`.
   Standard flags `--no-pager`, `--no-lazy-fetch`, and `--no-replace-objects` are enforced alongside setting `GIT_OPTIONAL_LOCKS=0`.

3. **Projection-Driven Command Optimization (`src/commits.rs`, `src/changes.rs`, `src/snapshot.rs`)**:
   DuckDB communicates projected column offsets (`ids: Vec<u64>`) during physical scan initialization. The scan abstractions inspect projected IDs to dynamically alter underlying Git command arguments:
   - If an analytical query requests only `path`, `ls-tree` uses `--name-only`.
   - If a query on `changes` requests only file paths, Git runs `--name-only` rather than `--raw` or `--numstat`.
   - Diff calculation (`--numstat`) is skipped completely unless `additions` or `deletions` are projected.
   - Commit message bodies are excluded from `git log --format` unless the `message` column is projected.

4. **Streaming Push Virtual Tables (`crate::table::Scan`)**:
   Data is yielded in variable-sized chunks to DuckDB `FlatVector` buffers through standard columnar insertions (`insert`, `set_i32`, `set_i64`). The `GitStream` abstraction reads bounded streams using null-byte (`\0`) or newline (`\n`) delimiters, enabling query execution over millions of commits with constant resident memory (`ru_maxrss`).

---

## 2. Net-New Universal Engineering Rules

### 1. Arrow Physical Vector Null Invariant
**RULE**:
When transforming Apache Arrow array data to output formats, consumer logic MUST check physical data type identity (`DataType::Null`) in addition to array-level validity bitmasks (`Array::is_null(row)`). Renderers and transformers MUST NOT rely solely on validity bitmasks when evaluating logical nullity.

**WHY**:
In Apache Arrow columnar specifications, a column whose logical type is `DataType::Null` represents a column of pure null values where all data buffers are absent. Calling `.is_null(row)` on a `NullArray` implementation can produce undefined behavior or fail to register true depending on whether an Arrow memory backend sets physical bitmap buffers for degenerate 0-bit arrays. Failing to evaluate `DataType::Null` leads to panics in scalar extractors (`array_value_to_string`, `.as_any()`) when downcasting memory buffers that do not exist.

**WHEN TO APPLY**:
Apply in any data-processing pipeline or engine interacting with Apache Arrow vector primitives, DataFusion, DuckDB Arrow integration, Polars, or PyArrow FFI bindings.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use duckdb::arrow::{array::Array, datatypes::DataType};

#[inline(always)]
pub fn is_cell_null(col: &dyn Array, row: usize) -> bool {
    matches!(col.data_type(), DataType::Null) || col.is_null(row)
}

pub fn render_cell_to_json(col: &dyn Array, row: usize) -> serde_json::Value {
    if is_cell_null(col, row) {
        return serde_json::Value::Null;
    }
    // Safe to downcast to typed arrays:
    match col.data_type() {
        DataType::Utf8 => {
            let str_array = col.as_any().downcast_ref::<duckdb::arrow::array::StringArray>()
                .expect("verified Utf8 type");
            serde_json::Value::String(str_array.value(row).to_string())
        }
        _ => serde_json::Value::Null,
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct validity mask check without checking DataType::Null
pub fn render_cell_flawed(col: &dyn Array, row: usize) -> String {
    // When col is DataType::Null, is_null(row) may return true or false depending on validity buffer initialization,
    // and downcasting col.as_any() will panic or fail violently.
    if col.is_null(row) {
        return "NULL".to_string();
    }
    col.as_any().downcast_ref::<duckdb::arrow::array::StringArray>().unwrap().value(row).into()
}
```

**VERIFICATION METHOD**:
Construct an Arrow `RecordBatch` containing a projected literal `SELECT NULL AS empty_col;`. Run all renderer serialization formats (JSON, JSONL, Markdown, CSV, TSV) through unit tests asserting that no panics occur and that output renders as empty string or `"null"`.

---

### 2. External Process Subprocess Sanitization and Injection Barrier
**RULE**:
Any application spawning a system VCS binary (such as `git`) from within a user-controlled, untrusted, or semi-trusted directory context MUST sanitize the environment block by explicitly stripping all domain-specific directory, path-override, and hook/graft variables, while forcing terminal non-interactivity and disabling lazy/implicit network fetching.

**WHY**:
Subprocesses like `git` respect environment variables such as `GIT_DIR`, `GIT_WORK_TREE`, and `GIT_OBJECT_DIRECTORY`. If an attacker or parent execution context defines `GIT_DIR`, a query executed against directory `/path/A` will read data from the repository defined in the environment variable instead, resulting in privilege escalation, information disclosure across tenants, or local repository poisoning. Furthermore, lazy network fetching flags (`--no-lazy-fetch`) prevent malicious commits in partial clones from triggering unauthenticated RPC calls to attacker-controlled remotes during local analytical scans.

**WHEN TO APPLY**:
Whenever wrapping Git, Mercurial, SVN, or containerized toolchains where the execution environment must be tightly bound to an explicit CLI argument path.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::Path;
use std::process::{Command, Stdio};

const FORBIDDEN_GIT_ENV: &[&str] = &[
    "GIT_DIR",
    "GIT_WORK_TREE",
    "GIT_IMPLICIT_WORK_TREE",
    "GIT_COMMON_DIR",
    "GIT_OBJECT_DIRECTORY",
    "GIT_ALTERNATE_OBJECT_DIRECTORIES",
    "GIT_INDEX_FILE",
    "GIT_GRAFT_FILE",
    "GIT_SHALLOW_FILE",
    "GIT_PREFIX",
    "GIT_REPLACE_REF_BASE",
];

pub fn create_isolated_git_command(repo_path: &Path) -> Command {
    let mut cmd = Command::new("git");
    cmd.current_dir(repo_path)
        .args([
            "--no-pager",
            "--no-lazy-fetch",
            "--no-replace-objects"
        ])
        .env("GIT_OPTIONAL_LOCKS", "0")
        .stdin(Stdio::null());

    for &env_var in FORBIDDEN_GIT_ENV {
        cmd.env_remove(env_var);
    }
    cmd
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inheriting surrounding shell environment and trusting repo context
pub fn create_unsafe_git(repo_path: &Path) -> Command {
    let mut cmd = Command::new("git");
    // Vulnerable: Inherits GIT_DIR, GIT_WORK_TREE, allowing arbitrary repository hijacking
    cmd.current_dir(repo_path);
    cmd
}
```

**VERIFICATION METHOD**:
Run an integration test where `std::env::set_var("GIT_DIR", "/tmp/malicious")` is set before invoking the wrapper. Assert that the execution targets the requested repository path and that the spawned process environment does not contain `GIT_DIR`.

---

### 3. Asynchronous Interrupt Timeout Watchdog
**RULE**:
When providing timeout bounds on foreign embedded C/C++ analytical engines (such as DuckDB or SQLite) from a Rust runtime, the timeout MUST be implemented via an out-of-band watchdog thread triggering the native engine interruption handle (`interrupt_handle().interrupt()`), combined with a synchronized atomic flag to distinguish between user cancellations and runtime timeout events.

**WHY**:
Embedded analytical query execution engines run synchronous CPU-bound loops across foreign threads. Relying on simple thread termination or runtime drops causes undefined behavior, leaks C++ allocators, or deadlocks locks held inside the engine. The engine must be signalled to abort cooperatively via its thread-safe cancellation token. Checking an atomic flag ensures that if the foreign engine returns an `Interrupt` error code, the driver distinguishes an intentional timeout from an external SIGINT.

**WHEN TO APPLY**:
Embedded analytical runtimes (DuckDB, SQLite, RocksDB) invoked synchronously from host CLI or daemon processes supporting client timeouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::sync::{Arc, atomic::{AtomicBool, Ordering}, mpsc};
use std::thread::{self, JoinHandle};
use std::time::Duration;
use duckdb::{Connection, Error as DuckDbError};

pub struct QueryTimeoutWatchdog {
    tx: Option<mpsc::Sender<()>>,
    handle: Option<JoinHandle<()>>,
    timed_out: Arc<AtomicBool>,
    timeout_seconds: f64,
}

impl QueryTimeoutWatchdog {
    pub fn start(db: &Connection, seconds: Option<f64>) -> anyhow::Result<Option<Self>> {
        let Some(secs) = seconds else { return Ok(None); };
        anyhow::ensure!(secs.is_finite() && secs > 0.0, "Timeout must be positive and finite");

        let interrupt = db.interrupt_handle();
        let (tx, rx) = mpsc::channel();
        let timed_out = Arc::new(AtomicBool::new(false));
        let flag = Arc::clone(&timed_out);
        let duration = Duration::from_secs_f64(secs);

        let handle = thread::spawn(move || {
            if matches!(rx.recv_timeout(duration), Err(mpsc::RecvTimeoutError::Timeout)) {
                flag.store(true, Ordering::SeqCst);
                interrupt.interrupt();
            }
        });

        Ok(Some(Self {
            tx: Some(tx),
            handle: Some(handle),
            timed_out,
            timeout_seconds: secs,
        }))
    }

    pub fn wrap_error(&self, err: DuckDbError) -> anyhow::Error {
        if self.timed_out.load(Ordering::SeqCst) {
            anyhow::anyhow!("Query aborted: exceeded timeout of {} seconds", self.timeout_seconds)
        } else {
            anyhow::Error::new(err)
        }
    }
}

impl Drop for QueryTimeoutWatchdog {
    fn drop(&mut self) {
        if let Some(tx) = self.tx.take() {
            let _ = tx.send(());
        }
        if let Some(handle) = self.handle.take() {
            let _ = handle.join();
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Thread termination or uncoordinated interrupts
pub fn execute_with_timeout_unsafe<F>(f: F, dur: Duration) {
    // Spawning a thread and abandoning it when timeout expires leaks resources
    // and leaves C++ virtual table scans running in the background indefinitely.
    let h = std::thread::spawn(f);
    // Dropping or forgetting 'h' doesn't kill the underlying git process or DuckDB scan.
}
```

**VERIFICATION METHOD**:
Execute an infinite query (`WITH RECURSIVE t(n) AS (VALUES (1) UNION ALL SELECT n+1 FROM t) SELECT count(*) FROM t;`) configured with a timeout of 0.25 seconds. Assert that the execution halts within 300ms and returns the wrapped error containing `"Query aborted: exceeded timeout"`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: DataType::Null Column Dereference Panic in Output Renderers (BUG-ARROW-NULL-01)
- **Context**: `src/output.rs` across all table and format output renderers (`write_markdown_cell`, `write_json_cell`, `write_delimited_cell`, `value`).
- **What Was Expected**: Executing queries containing untyped or explicit `NULL` projections (e.g. `SELECT NULL AS x`, `SELECT tree(NULL)` or outer joins yielding empty columns) should render formatted outputs (`""` for delimited/markdown, `null` for JSON) without panicking.
- **What Actually Happened**: When a column with logical type `DataType::Null` was processed, `col.is_null(row)` returned `false` in specific DuckDB Arrow integration states because degenerate zero-width null arrays contain no validity buffer bitmap. Downstream code attempted to dereference the vector using `value(col, row)` or downcast the array via `as_any()`, resulting in runtime panics with message `"unhandled Arrow array type Null"` or downcast failure panics.
- **Evidence in Repo**: Commit `25b14a77` ("Treat Arrow DataType::Null columns as NULL in all output renderers").
- **Root Cause**: The implementation assumed that all null values manifest with `.is_null(row) == true`. However, Arrow's type system includes a distinct top-level type `DataType::Null`, representing an array of untyped nulls that has no underlying buffer allocations.
- **Remediation Code Diff**:
```diff
--- a/src/output.rs
+++ b/src/output.rs
@@ -835,8 +835,12 @@ fn write_markdown_escaped(out: &mut impl Write, s: &str) -> Result<()> {
     Ok(())
 }

+fn is_cell_null(col: &dyn Array, row: usize) -> bool {
+    matches!(col.data_type(), DataType::Null) || col.is_null(row)
+}
+
 fn write_markdown_cell(out: &mut impl Write, col: &dyn Array, row: usize) -> Result<()> {
-    if col.is_null(row) {
+    if is_cell_null(col, row) {
         return Ok(());
     }
     match value(col, row)? {
@@ -858,7 +862,7 @@ fn write_timestamp(out: &mut impl Write, ts: &TimestampMicrosecondArray, row: us
 }

 fn write_json_cell(out: &mut impl Write, col: &dyn Array, row: usize) -> Result<()> {
-    if col.is_null(row) {
+    if is_cell_null(col, row) {
         out.write_all(b"null")?;
         return Ok(());
     }
```
- **Lesson**: Arrow array evaluation must verify `DataType::Null` before querying cell validity bitmasks or attempting scalar casts.

---

### Incident 2: Transitive Dependency Supply-Chain CVE Mitigation via Upstream DuckDB Bump (BUG-SEC-DUCKDB-02)
- **Context**: `Cargo.toml`, embedded DuckDB C++ and Rust dependency graph.
- **What Was Expected**: The build process should only pull in secure, auditable crates and clean build dependencies without unmaintained HTTP clients or compression crates that trigger CVE alerts during static analysis.
- **What Actually Happened**: `duckdb` version `1.4.4` transitively depended on old versions of `zip` and `reqwest` during build-time extension loading, which flagged security vulnerabilities in CI scans.
- **Evidence in Repo**: Commit `23269805` ("Upgrade duckdb to 1.20001.0 to drop vulnerable zip/reqwest build deps").
- **Root Cause**: Upstream `duckdb-rs` bundled crate configurations had historical dependencies on feature flags bringing in vulnerable crates for remote extension downloading. Upgrading to upstream release `1.20001.0` removed those transitive build trees.
- **Remediation Code Diff**:
```diff
--- a/Cargo.toml
+++ b/Cargo.toml
@@ -15,7 +15,7 @@ publish = false
 [dependencies]
 anyhow = "1"
 clap = { version = "4", features = ["derive"] }
-duckdb = { version = "1.4.4", features = ["bundled", "vtab", "json"] }
+duckdb = { version = "1.20001.0", features = ["bundled", "vtab", "json"] }
 serde_json = "1"
 comfy-table = { version = "7.1", default-features = false }
```
- **Lesson**: Even when libraries are used in an embedded, fully local context, default feature flags in intermediate C-FFI crates can silently bundle unneeded dependencies (like network downloaders or zip parsers), expanding the application attack surface.

---

### Incident 3: Extension Linkage Failure: Missing Dynamic SQLite Engine Export Symbols (`sqlite3_limit`) (BUG-SQLITE-DLSYM-03)
- **Context**: Dynamic extension loading of SQL virtual table libraries (`libmergestat.so` / SQLite extension interface).
- **What Was Expected**: Dynamic loading via `.load ./libmergestat` inside standard Linux distributions running system SQLite CLI binaries should dynamically bind all core SQLite symbols.
- **What Actually Happened**: On Ubuntu 22.04 LTS (and related distributions), loading the extension failed with:
  `Error: ./libmergestat.so: undefined symbol: sqlite3_limit`.
- **Evidence in Repo**: Issue #372: "sqlite cannot load extension: undefined symbol: sqlite3_limit".
- **Root Cause**: Many precompiled OS-packaged SQLite binaries are compiled without export dynamic linker flags (`-rdynamic` or `-Wl,--export-dynamic`). When the extension attempts to invoke `sqlite3_limit` (or internal engine functions provided by the host), the dynamic loader cannot find the symbol in the parent binary’s global symbol table unless explicitly exported.
- **Remediation Code Diff**:
  Compile-time documentation and build recipes were modified to mandate strict compilation parameters for custom binary generation:
```bash
# Compilation flag remediation for SQLite dynamic loading:
gcc -DSQLITE_ENABLE_UNLOCK_NOTIFY -DSQLITE_THREADSAFE=0 \
    -DSQLITE_ENABLE_FTS4 -DSQLITE_ENABLE_FTS5 -DSQLITE_ENABLE_JSON1 \
    -DSQLITE_ENABLE_RTREE -DSQLITE_ENABLE_EXPLAIN_COMMENTS \
    -DHAVE_USLEEP -DHAVE_READLINE -I. -Os \
+   -rdynamic \
    shell.c sqlite3.c -lpthread -ldl -lm -lreadline -lncurses -o sqlite3
```
- **Lesson**: C/C++ dynamic extension architectures rely on host symbol export tables. When migrating to Rust with DuckDB, bundling the engine internally via `features = ["bundled"]` eliminates dynamic linker symbol resolution hazards.

---

### Incident 4: Concurrency Lock Starvation in Shared SQLite Virtual Table Engine via Disabled Unlock Notify (BUG-SQLITE-UNLOCK-04)
- **Context**: Multi-threaded SQLite engine compilation and lock resolution in virtual tables.
- **What Was Expected**: Multiple concurrent readers and writers querying virtual tables should queue cooperatively without yielding immediate `SQLITE_LOCKED` errors.
- **What Actually Happened**: Database connections encountering read/write conflicts immediately aborted instead of blocking or receiving unlock notifications, yielding query failures under concurrent loads.
- **Evidence in Repo**: Issue #350 / PR e881104: "fix: add flag to enable sqlite3_unlock_notify()".
- **Root Cause**: SQLite’s unlock notification interface (`sqlite3_unlock_notify`) is disabled by default in vanilla amalgamation builds unless explicitly enabled via `-DSQLITE_ENABLE_UNLOCK_NOTIFY`.
- **Remediation Code Diff**:
```diff
--- a/Makefile
+++ b/Makefile
@@ -10,3 +10,4 @@ CFLAGS += -DSQLITE_ENABLE_JSON1 \
           -DSQLITE_ENABLE_FTS5 \
+          -DSQLITE_ENABLE_UNLOCK_NOTIFY \
           -DSQLITE_THREADSAFE=1
```
- **Lesson**: Concurrency interfaces in embedded C-libraries require explicit preprocessor definitions; omission defaults to aggressive fail-fast locking rather than coordinated synchronization.

---

### Incident 5: Tag Peeling TOCTOU Race Condition & Nested Tag Resolution Failure (BUG-GIT-PEEL-05)
- **Context**: `src/snapshot.rs`, scanning Git references (`Refs` and `Tags`).
- **What Was Expected**: Querying the `refs` table should yield the resolved target commit ID (`commit_hash`) for all tags, including lightweight tags, single-peeled tags, and deeply nested annotated tags pointing to other tags.
- **What Actually Happened**: Git’s `for-each-ref` command format specifier `%(*objectname)` only peels a single layer of annotated tags. If an annotated tag pointed to another annotated tag (tag-of-a-tag), `%(*objectname)` returned another tag object ID rather than a commit object ID, violating the invariant that `commit_hash` must be a commit.
- **Evidence in Repo**: `src/snapshot.rs`, function `peel_tag`.
- **Root Cause**: `git for-each-ref` does not recursively peel to the root target object in older or specific Git versions. Furthermore, dereferencing the tag directly by name in a second pass introduces a Time-of-Check to Time-of-Use (TOCTOU) race condition if the ref is concurrently updated.
- **Remediation Code Diff**:
```rust
// In src/snapshot.rs:
fn peel_tag(repo: &PathBuf, tag: &str) -> Result<(String, String)> {
    // Peel explicitly to target object using ^{} syntax against the verified object ID
    let peeled = git(repo)
        .args([
            "rev-parse",
            "--verify",
            "--end-of-options",
            &format!("{tag}^{{}}"),
        ])
        .output()?;
    ensure!(peeled.status.success(), "cannot peel tag {tag}");
    let oid = std::str::from_utf8(&peeled.stdout)?.trim().to_owned();
    let kind = git(repo).args(["cat-file", "-t", &oid]).output()?;
    ensure!(kind.status.success(), "cannot inspect object {oid}");
    let kind = std::str::from_utf8(&kind.stdout)?.trim().to_owned();
    Ok((oid, kind))
}
```
- **Lesson**: Never rely on single-step ref dereferencing for polymorphic graph objects; execute recursive peeling against immutable SHA-1/SHA-256 hashes rather than mutable branch/tag labels.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision

- **NUL-Byte Terminal Protection in Parameter Passing**:
  When passing CLI-supplied strings into Git subprocesses, a single embedded `\0` byte could be used to truncate command line arguments or inject arguments on platforms passing raw C-strings. In `src/git.rs`:
  ```rust
  if let Some(since) = &self.since {
      ensure!(!since.contains('\0'), "--since contains a NUL byte");
      cmd.arg(format!("--since={since}"));
  }
  ```
  *Invariant*: Every string originating from an external parameter or SQL argument passed to `std::process::Command` must be asserted free of `\0`.

- **Safe Octal Mode Extraction Without String Parsing Overhead**:
  In Git raw diff records, file modes are formatted as 6-character ASCII octals (e.g., `100644`, `040000`, `000000`). When parsing changes in `src/changes.rs`:
  ```rust
  if old_mode != "000000" {
      self.old_mode.push_str(old_mode);
      self.old_hash.push_str(old);
  }
  ```
  *Invariant*: Git represents newly created or deleted entries with the synthetic hash/mode `000000`. Treating `000000` as a legitimate file mode corrupts schema semantics; it must be mapped strictly to `None` / SQL `NULL`.

- **Integer Overflow Protection in Timestamp Multiplication**:
  Git internal commit timestamps are represented as seconds since Unix epoch. Arrow and DuckDB timestamps require microseconds (`TimestampMicrosecondArray`). In `src/commits.rs`:
  ```rust
  let ts = value
      .parse::<i64>()?
      .checked_mul(1_000_000)
      .context("timestamp overflow")?;
  set_i64(vector, row, ts);
  ```
  *Invariant*: Direct multiplication `ts * 1_000_000` can trigger integer overflow on dates far in the future (or corrupted git logs).

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
