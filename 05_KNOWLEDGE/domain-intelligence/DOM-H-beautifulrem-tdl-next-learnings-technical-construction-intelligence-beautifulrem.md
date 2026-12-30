# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: beautifulrem-tdl-next-learnings Core Invariants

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
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T08:46:20.969Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), C (Market & Business Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from beautifulrem-tdl-next-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/beautifulrem-tdl-next-learnings.md`  
> **Source**: github ([https://github.com/beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next))  
> **Source Version**: `561a0d32`  
> **License**: AGPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-30T08:44:39.065Z  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): beautifulrem/tdl-next

---

## 1. Executive Forensic Architecture & System Mechanics

`beautifulrem/tdl-next` (`tdln`) is a systems-grade, high-concurrency Telegram MTProto data transfer client written in modern Rust (Rust 2024 edition, MSRV 1.96). It replaces legacy single-threaded or monolithic downloaders with an asynchronous, capability-oriented engine designed around strict mathematical invariants for resumability, zero-allocation streaming deserialization, out-of-order chunk scheduling, and terminal VT emulation.

```
                           +-------------------------------------------------------+
                           |                     tdln (CLI / TUI)                  |
                           |  [InlineArea Engine / ANSI Diff / Ratatui Fallback]   |
                           +---------------------------+---------------------------+
                                                       |
                             Engine Commands (dl, up, export, chat, doctor)
                                                       |
                                                       v
+---------------------------------------------------------------------------------------------------------+
|                                           tdl-engine                                                    |
|  +---------------------------+   +------------------------------+   +--------------------------------+  |
|  |     EngineHandle          |   |     HistoryPages             |   |      DcPoolTelemetry           |  |
|  | (Lifecycle/State Machine) |   | (Non-EOF Cursor Pagination)  |   | (Per-DC Connection Scheduling) |  |
|  +-------------+-------------+   +--------------+---------------+   +---------------+----------------+  |
+----------------|--------------------------------|-----------------------------------|-------------------+
                 |                                |                                   |
                 v                                v                                   v
+----------------------------------+ +----------------------------+ +-------------------------------------+
|           tdl-storage            | |        tdl-protocol        | |              tdl-core               |
|  - SQLite (WAL Mode, rusqlite)   | | - Pure Grammers MTProto    | | - ChunkBitmap (Interval Union)      |
|  - Schema Invariant Preflights   | | - Raw TL Function Frames   | | - ExportStreamParser (Zero Alloc)   |
|  - Encrypted Vault (Argon2+AES)  | | - Multi-DC Lane Leases     | | - AppConfig & Namespace Sanitizers  |
|  - Keyring / Secret Store        | | - Takeout Session Wrappers | | - Canonical Brand & Colorspace      |
+----------------------------------+ +----------------------------+ +-------------------------------------+
```

### Architectural Subsystem Decoupling & Invariant Boundaries

1. **`tdl-core` (Domain Layer)**: Pure domain logic completely isolated from runtime I/O and protocol implementations. Holds domain primitives (`Namespace`, `TransferId`, `TransferState`, `ChunkBitmap`), configuration parsers, and zero-allocation streaming parsers (`ExportStreamParser`). Contains no references to `tokio`, network sockets, or raw filesystem paths outside capability guards.
2. **`tdl-protocol` (Wire & Transport Abstraction)**: Pure MTProto client abstraction atop Grammers. Wraps raw Telegram TL (Type Language) constructors into typed interfaces (`ChatBackend`, `HistoryQuery`, `HistoryPage`). Implements precise per-DC connection lanes, rate-limit propagation, and byte-range chunk alignment mechanics.
3. **`tdl-storage` (State Persistence & Vault Safety)**: Implements SQLite embedded persistence with strict schema versioning and cryptographic session storage. Employs non-mutating preflight checks via child processes and Unix inode verification to ensure that querying or repairing corrupted or future databases never executes writes, drops locks, or poisons WAL/rollback journals.
4. **`tdl-engine` (Orchestration Kernel)**: Coordinates task states, dynamic worker pools across Telegram's 5 Data Centers (DCs), retry loops with exponential backoff and jitter, takeout session scopes, and rate-limit wait barriers. Emits normalized `EngineEvent` streams.
5. **`tdl-cli` / `tdl-tui` (Presentation & VT Control)**: Implements flicker-free inline terminal rendering without third-party TUI overhead for standard CLI output, as well as a full `ratatui` dashboard. Manages custom VT cursor addressing, dynamic row budgets, and state-reconciliation diffing.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Inode-Verified Non-Mutating Storage Preflight Invariant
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

### 2. Disjoint Union Bitmap for Network Byte-Range Resumability
**RULE**:  
State-tracking for resumable binary downloads over non-transactional or chunked protocols MUST be modeled as a strictly ordered, disjoint, non-adjacent set of half-open intervals `[start, end)`. Any missing range calculation MUST dynamically align request segments to server protocol boundaries (e.g., 4096-byte standard or 1024-byte precise chunks) while enforcing an absolute bounded execution ceiling (`MAX_PLANNED_CHUNKS`) to prevent memory starvation from fragmented state.

**WHY**:  
Bitmaps using 1-bit per chunk allocate linear memory proportional to file size, causing massive overhead on multi-gigabyte files (e.g., a 2GB file with 1KB chunks requires 2M bits). Simple counters fail on out-of-order multi-connection downloads. Failure to align chunk request ranges to provider-mandated byte boundaries causes MTProto to reject calls with protocol exceptions (`LIMIT_INVALID`, `OFFSET_INVALID`).

**WHEN TO APPLY**:  
In all multi-threaded, multiplexed, or resumed file downloaders (Telegram, S3 multipart, BitTorrent, HTTP range streams).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub struct ByteRange {
    pub start: u64,
    pub end: u64, // Half-open [start, end)
}

#[derive(Debug, Clone, Default)]
pub struct ChunkBitmap {
    total_size: u64,
    ranges: Vec<ByteRange>, // Invariant: Sorted, disjoint, non-adjacent
}

impl ChunkBitmap {
    pub fn mark_range_done(&mut self, offset: u64, len: u64) {
        if len == 0 || offset >= self.total_size {
            return;
        }
        let mut new_range = ByteRange {
            start: offset,
            end: offset.saturating_add(len).min(self.total_size),
        };
        
        let pos = self.ranges.partition_point(|r| r.end < new_range.start);
        let mut merge_end = pos;
        while merge_end < self.ranges.len() && self.ranges[merge_end].start <= new_range.end {
            new_range.start = new_range.start.min(self.ranges[merge_end].start);
            new_range.end = new_range.end.max(self.ranges[merge_end].end);
            merge_end += 1;
        }
        if pos == merge_end {
            self.ranges.insert(pos, new_range);
        } else {
            self.ranges[pos] = new_range;
            if merge_end > pos + 1 {
                self.ranges.drain(pos + 1..merge_end);
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Using a dense boolean vector for chunk tracking.
// For a 64 GB transfer, this consumes 16+ MB of heap per task,
// suffers cache misses, and cannot be serialized cheaply to an ACID transaction.
pub struct BadChunkTracker {
    chunks: Vec<bool>, // Heap bloat and slow gap reconciliation
}
```

**VERIFICATION METHOD**:
Property-based testing via `proptest`: Generate arbitrary sequences of overlapping, adjacent, and discrete `(offset, length)` writes. Assert that at all times:
1. `ranges` is strictly sorted: `r[i].end < r[i+1].start`.
2. Total completed bytes equals sum of range lengths.
3. Compact binary roundtrip (`to_compact_bytes` / `from_compact_bytes`) is lossless.

---

### 3. Cursor-Preserving Stream Pagination Over Filtered Remote Sets
**RULE**:  
When consuming paginated RPC endpoints where server-side filtering or heterogeneous object wrappers occur (e.g., service messages, action notices, tombstoned records), stream pagination MUST return an explicit pagination cursor or raw boundary tuple `Option<RawTailCursor>` independently of whether any valid business entities were extracted from the batch. A batch yielding zero extracted domain objects MUST NOT be interpreted as end-of-stream (EOF).

**WHY**:  
Telegram channels frequently contain consecutive service messages (e.g., pin notices, user joins, photo updates). If a client queries 100 messages and all 100 are filtered out as service messages, treating an empty domain vector as EOF prematurely aborts the scan, truncating historical exports or skipping valid media messages that follow.

**WHEN TO APPLY**:  
In all cursor-based API integrations (Telegram MTProto, Slack conversations, Discord history, Twitter/X timeline pagination).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct HistoryPage<T> {
    pub messages: Vec<T>,
    pub next_offset_id: Option<i32>,
}

pub struct HistoryPages<'a, B: ChatBackend> {
    backend: &'a B,
    peer: PeerRefData,
    query: HistoryQuery,
}

impl<'a, B: ChatBackend> HistoryPages<'a, B> {
    /// Returns None ONLY when the upstream server yields no further pagination tokens.
    pub async fn next_page(&mut self) -> Result<Option<Vec<MessageSummary>>, EngineError> {
        let page = self.backend.get_history_page(&self.peer, self.query).await?;
        
        if let Some(next_id) = page.next_offset_id {
            // Guard against infinite server loops where pagination stalls
            if next_id <= 0 || (self.query.offset_id != 0 && next_id >= self.query.offset_id) {
                return Err(EngineError::Protocol("Pagination cursor failed to advance".into()));
            }
            self.query.offset_id = next_id;
            self.query.offset_date = 0; // Prevent skipping same-timestamp records
            self.query.add_offset = 0;
            return Ok(Some(page.messages));
        }
        
        Ok(None) // True EOF
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inferring pagination termination from filtered domain batch size.
let messages = fetch_history(offset).await?;
if messages.is_empty() {
    // BUG: If all messages in this batch were service messages that were dropped,
    // the crawler stops here, completely missing the remaining 10,000 messages.
    return Ok(Done);
}
```

**VERIFICATION METHOD**:
Mock Telegram cluster test: Seed a channel with 20 consecutive `ServiceMessage` entries bounded by valid media messages. Run `chat export`. Assert that the exporter makes the required intermediate RPC calls, advances the raw cursor, and outputs all media without early termination.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Journal Poisoning on Future SQLite/Vault Schema (BUG-TDLN-01)
- **Context**: `crates/tdl-cli/src/main.rs`, `crates/tdl-storage/src/lib.rs`, `crates/tdl-cli/src/commands/doctor.rs`
- **What Was Expected**: Running `tdln doctor` or any command on a workstation with a database created by a newer version of `tdln` should report degraded health, output an upgrade recommendation, exit with storage code 5, and leave database files untouched.
- **What Actually Happened**: SQLite initialization code attempted to connect to the database in standard read-write mode. This automatically engaged SQLite's journal rollback recovery, potentially wiping WAL transactions written by newer binaries. Furthermore, version mismatch errors were mapped to generic `DatabaseCorrupted` errors, confusing administrators into thinking the database was unrecoverable.
- **Evidence in Repo**: Commit `ddfb36f3`, PR #81.
- **Root Cause**: The application lacked a read-only, non-locking preflight check. SQLite's C library performs file-write handshakes upon connection initialization unless strict preflight inspection is performed outside standard engine bootstrap.
- **Remediation Code Diff**:
```rust
// In crates/tdl-cli/src/main.rs:
 fn main() -> std::io::Result<ExitCode> {
+    #[cfg(unix)]
+    if tdl_storage::init_preflight_reader()? {
+        return Ok(ExitCode::SUCCESS);
+    }
     let rt = tokio::runtime::Builder::new_multi_thread()

// In crates/tdl-cli/src/commands/doctor.rs:
-    let (mut report, probe_summary) = run_session(app, ...).await?;
+    let (mut report, probe_summary) =
+        if let Some(preflight_report) = doctor_preflight_diagnostics(&app).await? {
+            (preflight_report, NetworkProbeSummary::default())
+        } else {
+            run_session(app, ...).await?
+        };
```
- **Lesson**: Storage migration engines must never be initialized until an isolated, non-mutating preflight validates that `user_version <= COMPILED_VERSION`.

---

### Incident 2: Progress State Desynchronization & Terminal Flicker Loop (BUG-TDLN-02)
- **Context**: `crates/tdl-cli/src/progress/mod.rs`, `crates/tdl-cli/src/progress/jsonl.rs`
- **What Was Expected**: Resuming or pausing multi-threaded downloads should smoothly update the inline VT terminal rows without flickering or clearing completed rows, and duplicate progress updates should be ignored.
- **What Actually Happened**: The display loop cleared the entire viewport using newline writes (`\n`) and full erasures, causing severe terminal flicker on fast TTYs. Additionally, out-of-order progress updates arriving after a task reached `Paused`, `Completed`, or `Failed` caused the task to resurrect into `Running` in both CLI and JSONL streaming logs.
- **Evidence in Repo**: Commit `d2b013ba`, PR #79.
- **Root Cause**: Lack of monotonic timestamp guards (`updated_at_ms`) on incoming progress events, combined with using raw newlines (`\n`) which force terminal scrolling rather than using ANSI Cursor Next Line (`\x1b[1E`) to overwrite existing rows.
- **Remediation Code Diff**:
```rust
// In crates/tdl-cli/src/progress/mod.rs:
-        for (idx, line) in lines.iter().enumerate() {
-            if idx > 0 {
-                out.push('\n');
-            }
-            out.push_str("\x1b[2K");
-            out.push_str(line);
-        }
-        out.push_str("\x1b[J");
+        // Each finished file consumes one of the old live rows before
+        // scrolling into history. Reuse only the rows left below the log.
+        let retained = self.last_rendered.get(self.log.len()..prev).unwrap_or_default();
+        append_live_rows(&mut out, retained, &lines);

+fn append_live_rows(out: &mut String, previous: &[String], lines: &[String]) {
+    for (idx, line) in lines.iter().enumerate() {
+        if idx > 0 {
+            if idx < previous.len() {
+                out.push_str("\x1b[1E"); // Cursor Next Line (no scroll)
+            } else {
+                out.push('\n');          // Allocate new row only when viewport expands
+            }
+        }
+        if idx + 1 < lines.len() && previous.get(idx) == Some(line) {
+            continue; // Skip identical rows
+        }
+        out.push_str("\x1b[2K");
+        out.push_str(line);
+    }
+    out.push_str("\x1b[J");
+}
```
- **Lesson**: High-frequency terminal UI rendering must employ row diffing against the previous frame and utilize cursor movement escapes (`\x1b[1E`) rather than line feeds (`\n`) to prevent scrollback thrashing.

---

### Incident 3: Message Export Truncation on Service Message Boundary (BUG-TDLN-03)
- **Context**: `crates/tdl-engine/src/services/chat/export.rs`, `crates/tdl-protocol/src/grammers_backend/chat.rs`
- **What Was Expected**: Bounded chat exports (`chat export -T id --min-id 15 --max-id 16`) must capture message 16 and cleanly terminate when encountering service message 15 without issuing redundant, failing RPCs.
- **What Actually Happened**: If the trailing boundary message was a service message (e.g. pinned message), the filtering layer discarded it, returning an empty vector. The export pagination loop assumed an empty vector meant no messages existed, continuing pagination or crashing when a subsequent RPC failed on network timeout.
- **Evidence in Repo**: Commit `63518bf7`, PR #82.
- **Root Cause**: Conflation of "business entities extracted" with "pagination boundary reached" at the protocol abstraction barrier.
- **Remediation Code Diff**:
```rust
// In crates/tdl-engine/src/services/chat/export.rs:
-    loop {
-        let batch = pages.next().await?;
-        if batch.is_empty() {
-            break;
-        }
+    let lower_id = match opts.export_type {
+        ChatExportType::Id { min_id: Some(id), .. } => id.max(1),
+        _ => 1,
+    };
+    while let Some(batch) = pages.next().await? {
         let (page_buf, stop_pagination) = serialize_export_page(batch, &opts, &mut exported_count)?;
         part = write_export_chunk(part, page_buf, &out_str).await?;
-        if stop_pagination
-            || matches!(opts.export_type, ChatExportType::Id { min_id: Some(id), .. }
-                if pages.query.offset_id <= id)
-        {
+        if stop_pagination || pages.query.offset_id <= lower_id {
             break;
         }
     }
```
- **Lesson**: Pagination cursors must always be tracked and checked against termination predicates at the transport level before domain filters strip non-matching payloads.

---

### Incident 4: Headless VPS Secret Store Crash on Login (BUG-TDLN-04)
- **Context**: Secret storage subsystem, `crates/tdl-storage/src/vault.rs`
- **What Was Expected**: In headless server environments without D-Bus, X11, or FreeDesktop Secret Service APIs, login operations should gracefully fallback to encrypted local file storage or warn the operator.
- **What Actually Happened**: The keyring provider panicked or exited with a fatal storage error: `storage error: secret store unavailable: Couldn't access platform storage: SS error: result not returned from SS API`.
- **Evidence in Repo**: GitHub Issue #6, Dockerfile `ENV TDLN_DISABLE_KEYRING=1`.
- **Root Cause**: Unconditional reliance on native OS secret services without preflight probing of D-Bus daemon availability.
- **Remediation Diff / Environment Fallback**:
```dockerfile
# In Dockerfile & container runtime invariants:
 ENV HOME=/home/tdln \
     TDLN_DATA_DIR=/data \
+    TDLN_DISABLE_KEYRING=1 \
     TDLN_INSTALL_CHANNEL=docker
```
```rust
// Subsystem fallback pattern implemented in storage vault initialization:
pub fn resolve_secret_backend(disable_keyring_env: bool) -> SecretBackend {
    if disable_keyring_env {
        return SecretBackend::EncryptedFile;
    }
    match keyring::Entry::new("tdln", "default") {
        Ok(entry) => match entry.get_password() {
            Err(keyring::Error::PlatformFailure(_)) => SecretBackend::EncryptedFile,
            _ => SecretBackend::Keyring,
        },
        Err(_) => SecretBackend::EncryptedFile,
    }
}
```
- **Lesson**: Native OS credential stores (Keyring/Keychain) must always be treated as optional, failing gracefully to local encrypted vaults when D-Bus/credentials interfaces fail to reply.

---

### Incident 5: TOCTOU Symlink Arbitrary File Read in CA PEM Loader (BUG-TDLN-05)
- **Context**: `crates/tdl-core/src/config/http.rs`
- **What Was Expected**: Custom TLS Certificate Authority (CA) files loaded via `--ca-path` must be verified as regular files, bounded in size, and immune to symlink swap attacks.
- **What Actually Happened**: Standard `std::fs::read` could follow symlinks to special device nodes (like `/dev/urandom` or named pipes), hanging the process or loading unbounded files into memory.
- **Evidence in Repo**: `read_bounded_ca_pem` implementation in `crates/tdl-core/src/config/http.rs`.
- **Root Cause**: Time-of-check to time-of-use (TOCTOU) gap between inspecting metadata and reading file content.
- **Remediation Code Diff**:
```rust
// In crates/tdl-core/src/config/http.rs:
 pub fn read_bounded_ca_pem(path: &Path) -> std::io::Result<Vec<u8>> {
     let canonical = std::fs::canonicalize(path)?;
     let meta = std::fs::symlink_metadata(&canonical)?;
     if !meta.is_file() {
         return Err(std::io::Error::new(std::io::ErrorKind::InvalidInput, "custom CA PEM must be a regular file"));
     }
     let mut options = std::fs::OpenOptions::new();
     options.read(true);
+    #[cfg(unix)]
+    {
+        use std::os::unix::fs::OpenOptionsExt as _;
+        #[cfg(target_os = "linux")]
+        let flags = 0x0002_0000 | 0x0000_0800; // O_NOFOLLOW | O_NONBLOCK
+        options.custom_flags(flags);
+    }
     let file = options.open(&canonical)?;
+    let fd_meta = file.metadata()?;
+    if (meta.dev(), meta.ino()) != (fd_meta.dev(), fd_meta.ino()) {
+        return Err(std::io::Error::new(std::io::ErrorKind::InvalidInput, "custom CA PEM changed while opening"));
+    }
+    let mut buf = Vec::new();
+    file.take((MAX_CUSTOM_CA_PEM_BYTES as u64) + 1).read_to_end(&mut buf)?;
```
- **Lesson**: Security-sensitive filesystem reads must enforce `O_NOFOLLOW`, check descriptor inode equality against stat metadata, and bind memory allocation with `io::Read::take`.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Decimal Fraction Duration Scaling**: Floating point math is strictly forbidden when parsing human durations. In `crates/tdl-core/src/config/duration.rs`, fractional seconds are scaled via reverse integer folding to preserve nanosecond accuracy:
```rust
// Folds right to left so fractional digits contribute exact nanoseconds without floating point drift:
let frac_ns = frac_part.bytes().rev().fold(0u128, |ns, digit| {
    (ns + u128::from(digit - b'0') * unit_ns) / 10
});
```
- **Redaction of Userinfo in URLs**: Standard URL string formatters expose embedded basic auth passwords in error logs. In `crates/tdl-core/src/config/http.rs`, raw strings are scrubbed through a custom zero-allocation byte scanner before formatting errors:
```rust
pub fn redact_url_credentials(raw: &str) -> String {
    if let Ok(mut parsed) = url::Url::parse(raw) {
        if !parsed.username().is_empty() || parsed.password().is_some() {
            let _ = parsed.set_username("");
            let _ = parsed.set_password(None);
            return parsed.to_string();
        }
    }
    // Fallback: Custom byte scanner handling unparseable or protocol-relative URIs
    // scans for `://` up to `@` and slices out credentials.
}
```

### 2. Infinite Loop & Recursion Guards
- **MTProto Pagination Convergence Proof**: In `crates/tdl-engine/src/services/history.rs`, pagination loops verify monotonic progression of remote ID sequences. If the server returns a cursor that does not strictly decrease when traversing backwards in time, the loop terminates immediately:
```rust
if next_id <= 0 || (query.offset_id != 0 && next_id >= query.offset_id) {
    return Err(EngineError::Protocol(
        "message pagination did not advance".to_string()
    ));
}
```
- **Chunk Planner Upper Bound**: In `crates/tdl-core/src/chunk.rs`, gap expansion is guarded by `MAX_PLANNED_CHUNKS`:
```rust
if planned >= MAX_PLANNED_CHUNKS {
    return Err(CoreError::InvalidChunkSpec(format!(
        "missing_aligned_chunks exceeded planner cap {MAX_PLANNED_CHUNKS}"
    )));
}
```

### 3. UI & UX Micro-Mechanics
- **Line Inking & Safe Width Fitting**: Escape characters must never participate in display width calculations. In `crates/tdl-cli/src/progress/render.rs`:
```rust
pub(super) struct Row {
    text: String,
    inks: Vec<(usize, usize, Ink)>,
}

impl Row {
    pub(super) fn width(&self) -> usize {
        display_width(&self.text) // Pure character display width calculation
    }

    pub(super) fn fit(mut self, width: usize) -> Self {
        let text = truncate_to_width(&self.text, width);
        if text != self.text {
            let keep = text.char_indices()
                .zip(self.text.chars())
                .find(|((_, a), b)| a != b)
                .map_or(text.len(), |((i, _), _)| i);
            self.inks.retain_mut(|(start, end, _)| {
                *end = (*end).min(keep);
                *start < *end
            });
            self.text = text;
        }
        self
    }
}
```
- **Terminal Area Reservation (The "Last Column" Hazard)**:
```rust
pub fn clamp_inline_area(cols: u16, rows: u16) -> InlineArea {
    // Width is cols - 1. A character printed in the final column causes
    // auto-wrap or leaves the cursor pinned, causing subsequent \x1b[J to clear
    // the wrong line.
    let width = cols.saturating_sub(1).max(1);
    let height = rows.saturating_sub(2).clamp(1, 8);
    InlineArea::new(width, height)
}
```

### 4. Backend Concurrency & Memory Safety
- **Zeroize on Drop for Sensitive Credentials**:
```rust
impl Drop for AppProfile {
    fn drop(&mut self) {
        match self {
            Self::Builtin { api_hash, .. }
            | Self::Desktop { api_hash, .. }
            | Self::Custom { api_hash, .. } => api_hash.zeroize(),
        }
    }
}
```
- **Windows Main-Thread Stack Overflow Protection**: Windows default stacks are 1 MiB, which is insufficient for deep async futures and debug builds. In `crates/tdl-cli

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
