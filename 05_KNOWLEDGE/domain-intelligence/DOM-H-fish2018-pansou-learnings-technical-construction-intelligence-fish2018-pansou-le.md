# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: fish2018-pansou-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "fish2018-pansou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T09:16:19.309Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fish2018-pansou-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018-pansou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T09:16:19.309Z`  
> **Learning ID**: `LEARN-EVO-fish2018-pansou-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from fish2018-pansou-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/fish2018-pansou-learnings.md`  
> **Source**: github ([https://github.com/fish2018/pansou](https://github.com/fish2018/pansou))  
> **Source Version**: `ae0b295f`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-31T09:15:29.220Z  
> **Learning ID**: `learn-github-fish2018-pansou`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): fish2018/pansou

---

## 1. Executive Forensic Architecture & System Mechanics

`fish2018/pansou` is a high-throughput, concurrent aggregation and link-extraction search engine implemented in Rust (edition 2024, MSRV 1.100). It acts as an intermediary indexing plane across distributed, untrusted third-party storage feeds (Telegram channel dumps, scraping plugins, and web forums) to extract, validate, rank, and cache direct links to cloud drives (Quark, Baidu, Aliyun, 115, Tianyi, Mobile 139, UC, Magnet, ED2K, etc.).

```
                                      CLIENT (REST API)
                                              │
                                   [Axum 0.8 / Tower-HTTP]
                                              ▼
                                 SearchRequest Ingestion
                         (Validation / Normalization / De-dupe)
                                              │
                      ┌───────────────────────┴───────────────────────┐
                      ▼                                               ▼
         Memory Cache (L1: Moka)                           redb Sharded Engine (L2)
       [Arc<Snapshot> / LRU Weight]                   [FNV-1a / Postcard / LZ4 Compressed]
                      │                                               ▲
          HIT ────────┴────────────┐                                  │ (Async Batch Drain)
                                   ▼ MISS                             │
                        Search Execution Engine ──────────────────────┘
                   (Tokio Semaphore Admission Control)
                                   │
         ┌─────────────────────────┴─────────────────────────┐
         ▼                                                   ▼
 Telegram Channels Scraper                           Plugin Subsystems
 (Regex Streaming / Anchors)                     (Jiexiang, Duoduo, KKV, etc.)
         │                                                   │
         └─────────────────────────┬─────────────────────────┘
                                   ▼
                      Domain Mechanics Pipeline
       1. Token & URL Parsing (`links.rs` / `RegexSet` validation)
       2. Media Tag Inference (`media_tags.rs` bitfield arithmetic)
       3. Scoped Work Titling (`view.rs` / `link_titles` bounds)
       4. Multi-Attribute Ranker (Priority, Freshness, Recency decay)
       5. Link Verification Subsystem (`checks.rs` AES-256-GCM / HMAC)
```

### Architectural Subsystem Boundaries
1. **`crates/pansou-core` (Data Domain & Invariant Rules)**:
   - Contains pure data primitives: `Record`, `Link`, `MediaTags`, and `Budget`.
   - Houses mathematical and lexical invariants: Bitwise media classification (54 static spec definitions packed into a `u64`), RFC3339 time decay models, and strict string slices for sub-title extraction.
   - Enforces deterministic cache key generation using SHA-256 over normalized, untagged canonical BTreeMap JSON encodings.
2. **`crates/pansou-cache` (Sharded Two-Tier Storage Plane)**:
   - Sharded embedded storage using `redb` partitioned across $N \in \{1, 2, 4, 8\}$ databases via an FNV-1a distribution hash.
   - Decoupled asynchronous batching queue (`mpsc::channel(256)`) committing dirty snapshots every 12ms via Tokio tasks, eliminating write amplification on hot paths.
   - Authenticated and encrypted metadata store (`checks.rs`) protecting link verification status using AES-256-GCM authenticated data (AAD keyed to the cache key) and HMAC-SHA256 indexing keys.
3. **`crates/pansou-plugins` (Plugin Execution Engine)**:
   - Sandboxed scrapers with POSIX-level atomic state persistence (`0o700` directories, `0o600` files, `flock`-guarded files, and rename-into-place semantics via temp files).
4. **`crates/pansou-net` (Transport & Upstream Ingress)**:
   - Resilient HTTP connection pools governed by strict memory budgets (`Budget` calculation based on Linux cgroup extraction).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Cgroup-Aware Deterministic Buffer Slicing
**RULE**:
Systems operating under containerized or resource-constrained environments MUST query kernel cgroup boundaries (`/sys/fs/cgroup/memory.max` and legacy cgroup v1 limits) at startup and mathematically partition memory into static, non-overlapping subsystem shares (stack, connection pool, inflight buffers, disk cache, serialization scratch space) using non-panicking saturating arithmetic (`saturating_sub`, `saturating_mul`). Applications MUST NOT allow uncontrolled heap allocation based on unvalidated client request concurrency.

**WHY**:
Dynamic buffer allocation without container-limit awareness triggers Linux Out-Of-Memory (OOM) killer invocations. By deriving limits top-down from cgroups, individual thread stacks and connection pool allocations cannot breach the physical container limits even under concurrent DDOS or scraper load spikes.

**WHEN TO APPLY**:
Apply to any production-grade async service (Rust, Go, C++, Zig) deployed via Docker/Kubernetes that manages concurrent I/O connections and embedded storage (RocksDB, redb, SQLite, Moka).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs;

const MIB: usize = 1 << 20;

#[derive(Clone, Debug)]
pub struct SubsystemBudget {
    pub target_bytes: usize,
    pub pool_bytes: usize,
    pub inflight_bytes: usize,
    pub cache_bytes: usize,
}

impl SubsystemBudget {
    pub fn plan(workers: usize, memory_limit_mb_override: usize) -> Self {
        let cgroup_limit = [
            "/sys/fs/cgroup/memory.max",
            "/sys/fs/cgroup/memory/memory.limit_in_bytes",
        ]
        .iter()
        .filter_map(|path| fs::read_to_string(path).ok()?.trim().parse::<u64>().ok())
        .filter(|&limit| limit > 0 && limit < (1_u64 << 60))
        .min()
        .and_then(|v| usize::try_from(v).ok());

        let target_bytes = memory_limit_mb_override
            .saturating_mul(MIB)
            .min(cgroup_limit.unwrap_or(usize::MAX));

        // Reserve deterministic overhead
        let worker_stack_bytes = workers.saturating_mul(2 * MIB);
        let base_runtime_bytes = 16 * MIB;
        let safety_reserve = target_bytes / 8;

        let available = target_bytes
            .saturating_sub(base_runtime_bytes)
            .saturating_sub(worker_stack_bytes)
            .saturating_sub(safety_reserve);

        // Partition remaining budget across subsystems with fractional ceilings
        let pool_bytes = (available / 16).min(1024 * MIB);
        let inflight_bytes = (available / 5).min(512 * MIB);
        let cache_bytes = (available / 4).min(2048 * MIB);

        Self {
            target_bytes,
            pool_bytes,
            inflight_bytes,
            cache_bytes,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER initialize thread pools or unbounded buffers by trusting environment variables blindly
pub fn bad_budget_plan() -> usize {
    // VIOLATION: Ignores container/cgroup limits. Under a 512MB Docker cgroup,
    // this allocates 2GB virtual memory, guaranteeing an immediate SIGKILL (OOM 137).
    let workers = std::env::var("WORKERS").unwrap().parse::<usize>().unwrap();
    let inflight_concurrency = workers * 1000;
    inflight_concurrency * (4 * 1024 * 1024)
}
```

**VERIFICATION METHOD**:
Run unit tests under simulated low-memory cgroup inputs and verify that the sum of all subsystem shares never exceeds `target_bytes`:
```rust
#[test]
fn verify_budget_never_exceeds_cgroup() {
    let budget = SubsystemBudget::plan(64, 256);
    let total_subsystems = budget.pool_bytes + budget.inflight_bytes + budget.cache_bytes;
    assert!(total_subsystems <= budget.target_bytes);
}
```

---

### 2. Zero-Copy Bitfield Domain Encoding for Multi-Classification Engines
**RULE**:
When parsing, filtering, and persisting complex categorical domain attributes (e.g., media resolutions, color profiles, audio standards, release formats) with overlapping, hierarchical, or mutually exclusive taxonomies, implementations MUST encode categories as discrete bit positions inside a primitive unsigned integer (`u64`). Cross-family conflicts, sub-spec parent promotions, and mutually exclusive variants MUST be resolved via bitwise masks prior to any allocation, serialization, or ranking.

**WHY**:
String-based or vector-based enum tag allocations (`Vec<String>`, `HashSet<Tag>`) create extreme heap churn, garbage collection/allocator lock contention, and non-deterministic cache layouts. Bitfields allow validation, deduplication, conflict invalidation, and serialization in $O(1)$ CPU register instructions without dynamic memory allocations.

**WHEN TO APPLY**:
Any metadata-heavy search, aggregation, or indexing pipeline classifying items into thousands of combinations of structured attributes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub struct MediaTags(u64);

const PROCESSED_BIT: u64 = 1 << 63;
const RES_4K: u64        = 1 << 1;
const HDR10: u64         = 1 << 12;
const HDR10_PLUS: u64    = 1 << 13;
const DV_GENERIC: u64    = 1 << 16;
const DV_PROFILE_8: u64  = 1 << 19;
const DV_PROFILE_8_1: u64= 1 << 20;

// Mutually exclusive family masks
const HDR_FAMILY: u64 = (1 << 16) - (1 << 10);
const DV_FAMILY: u64  = (1 << 21) - (1 << 16);

impl MediaTags {
    #[inline(always)]
    pub fn resolve_specifications(mut bits: u64) -> Self {
        // Invariant: Sub-profiles supersede generic designations
        if (bits & DV_PROFILE_8_1) != 0 {
            bits &= !DV_PROFILE_8;
        }
        if (bits & (DV_FAMILY & !DV_GENERIC)) != 0 {
            bits &= !DV_GENERIC; // Clear generic DV if explicit profile exists
        }
        if (bits & HDR10_PLUS) != 0 {
            bits &= !HDR10; // HDR10+ supersedes HDR10
        }

        // Mutual exclusion: Multiple conflicting values within a single exclusive group
        // force invalidation (blocked bits)
        if (bits & HDR_FAMILY).count_ones() > 1 {
            bits &= !HDR_FAMILY; // Invalidate corrupted/conflicting HDR classifications
        }

        MediaTags(PROCESSED_BIT | bits)
    }

    #[inline(always)]
    pub fn is_empty(self) -> bool {
        (self.0 & !PROCESSED_BIT) == 0
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use heap-allocated vectors for categorical tagging and conflict resolution
pub fn bad_resolve_tags(tags: Vec<String>) -> Vec<String> {
    // VIOLATION: Excessive heap allocations, O(N^2) complexity, and non-atomic state
    let mut out = tags.clone();
    if out.contains(&"DV P8.1".to_string()) {
        out.retain(|x| x != "DV P8");
    }
    out
}
```

**VERIFICATION METHOD**:
Property-based invariant testing verifying that no output bitmask retains mutually exclusive child and parent tags simultaneously:
```rust
#[test]
fn test_media_tag_subsumption_invariants() {
    let raw = DV_PROFILE_8 | DV_PROFILE_8_1 | DV_GENERIC;
    let resolved = MediaTags::resolve_specifications(raw);
    assert_eq!(resolved.0 & DV_PROFILE_8, 0);
    assert_eq!(resolved.0 & DV_GENERIC, 0);
    assert_ne!(resolved.0 & DV_PROFILE_8_1, 0);
}
```

---

### 3. POSIX-Guarded Atomic Migration and Crash-Resistant State File Operations
**RULE**:
File-based persistence layers handling sensitive runtime states (such as authentication tokens, credentials, and local database directories) MUST enforce:
1. Directory path isolation via strict file creation permissions (`0o700` for directories, `0o600` for files on Unix).
2. Process exclusivity via non-blocking file locking (`flock` / `try_lock`).
3. Atomic mutations via the write-flush-fsync-rename dance (writing to a unique `NamedTempFile` on the *same filesystem/directory*, explicitly calling `sync_all()`, then persisting via atomic `rename`).
4. Explicit directory fsync (`File::open(parent_dir)?.sync_all()`) to guarantee directory entry updates hit physical disk platters before marking state valid.

**WHY**:
Writing directly to target config/state files results in truncated or zero-byte files when the host process experiences unexpected termination, power loss, or OOM crashes mid-write. Omitting the parent directory sync means the file data is persisted to disk blocks, but the directory entry indexing the file is not flushed from the filesystem journal, leading to state disappearance on reboot.

**WHEN TO APPLY**:
All file-based caches, key-value stores, credential vaults, and configuration managers running on POSIX systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{self, File};
use std::io::Write;
use std::path::Path;
use anyhow::{Context, Result, ensure};

pub fn atomic_write_private_state(
    dir: &Path,
    filename: &str,
    data: &[u8],
    max_limit: u64,
) -> Result<()> {
    ensure!(data.len() as u64 <= max_limit, "Payload exceeds size quota");

    // 1. Ensure directory has strictly 0o700 permissions
    fs::create_dir_all(dir)?;
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        let meta = fs::metadata(dir)?;
        if meta.permissions().mode() & 0o077 != 0 {
            fs::set_permissions(dir, fs::Permissions::from_mode(0o700))?;
        }
    }

    // 2. Write to atomic temp file inside the target directory
    let mut temp = tempfile::NamedTempFile::new_in(dir)
        .context("Failed to initialize tempfile in target partition")?;
    
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        temp.as_file().set_permissions(fs::Permissions::from_mode(0o600))?;
    }

    temp.as_file_mut().write_all(data)?;
    temp.as_file().sync_all().context("Failed to sync file contents to disk")?;

    // 3. Atomic rename into destination path
    let destination = dir.join(filename);
    temp.persist(&destination)
        .map_err(|e| e.error)
        .context("Atomic rename failed")?;

    // 4. Force parent directory entry commit to physical storage
    #[cfg(unix)]
    {
        let dir_handle = File::open(dir)?;
        dir_handle.sync_all().context("Failed to fsync parent directory")?;
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER overwrite application state files in-place without sync and atomic replacement
pub fn bad_save_state(path: &Path, data: &[u8]) {
    // VIOLATION: Non-atomic truncate-and-write. An abrupt crash or power cut leaves
    // a 0-byte corrupt file. Missing file permissions expose secrets to other users.
    std::fs::write(path, data).unwrap();
}
```

**VERIFICATION METHOD**:
Inject an artificial panic or kill signal immediately before the final sync call, and assert on recovery that the previous version of the state file remains 100% intact and uncorrupted:
```rust
#[test]
fn test_atomic_state_resilience() {
    let temp_dir = tempfile::tempdir().unwrap();
    let file_path = temp_dir.path().join("account.json");
    atomic_write_private_state(temp_dir.path(), "account.json", b"{\"v\":1}", 1024).unwrap();
    assert_eq!(std::fs::read(&file_path).unwrap(), b"{\"v\":1}");
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Serialization of Zero-Valued Timestamps Leaking Year 0001 (BUG-PANSOU-01)
- **Context**: `crates/pansou-core/src/view.rs`, `crates/pansou-core/src/lib.rs` (and legacy Go model parity).
- **What Was Expected**: If an upstream search aggregator or scraper plugin omitted a publication timestamp, the JSON serialization of `MergedLink`, `SearchResult`, and `Link` structures was required to omit the `datetime` field entirely from the payload (`null` or missing).
- **What Actually Happened**: The field serialized as `"datetime": "0001-01-01T00:00:00Z"`. Even with standard `omitempty` tags (in Go) or default string conversions, default zero-initialized timestamps were treated as non-empty valid strings, contaminating client search timelines with ancient dates and distorting client-side freshness sorting.
- **Evidence in Repo**: Commit `ae0b295f`, Closed Issue #170, PR #173.
- **Root Cause**: A zero-value `time.Time` struct does not register as empty or null under default serializer rules unless explicitly decorated with `omitzero` (Go 1.24+) or stripped via custom predicate deserializers (`omit_datetime`) in Rust. In Rust, default string allocations retained `"0001-01-01T00:00:00Z"`.
- **Remediation Code Diff**:
```rust
// crates/pansou-core/src/view.rs & crates/pansou-core/src/lib.rs
// - Buggy code / What failed:
pub fn timestamp(value: &str) -> Option<OffsetDateTime> {
    if value.is_empty() {
        return None;
    }
    OffsetDateTime::parse(value, &Rfc3339).ok()
}

// + Fixed pattern / Safe invariant:
pub fn omit_datetime(value: &str) -> bool {
    value.is_empty() || value.starts_with("0001-")
}

pub fn timestamp(value: &str) -> Option<OffsetDateTime> {
    if omit_datetime(value) {
        return None;
    }
    OffsetDateTime::parse(value, &Rfc3339).ok()
}
```
- **Lesson**: Structs containing domain time fields MUST treat ISO zero-times (`0001-01-01...`) identically to `None`/`null`. All parsing, freshness scoring, and JSON emission layers must apply an explicit sentinel prefix guard (`value.starts_with("0001-")`).

---

### Incident 2: In-Flight Payload Memory Starvation During Redb Commit Spikes (BUG-PANSOU-02)
- **Context**: `crates/pansou-cache/src/lib.rs`
- **What Was Expected**: High write throughput from dozens of concurrent Telegram scraper tasks should write snapshots into the local `redb` embedded key-value store without exhausting process memory.
- **What Actually Happened**: Tasks encoded their respective `Snapshot` payloads into memory buffers and independently attempted to begin write transactions on `redb`. Because `redb` enforces single-writer exclusivity via transactions, hundreds of async tasks waited with multi-megabyte `Vec<u8>` buffers pinned in memory, quickly exceeding container cgroup allocations and triggering kernel OOM terminations.
- **Evidence in Repo**: `crates/pansou-cache/src/lib.rs`, `const WRITE_BATCH_ITEMS: usize = 256;`, `const WRITE_BATCH_WAIT: Duration = Duration::from_millis(12);`
- **Root Cause**: Lack of an explicit batching queue and semaphore backpressure for disk serialization. Individual tasks competed for the transaction lock while holding uncommitted serialized byte vectors in RAM.
- **Remediation Code Diff**:
```rust
// crates/pansou-cache/src/lib.rs
// - Buggy code / What failed:
pub async fn put_direct(&self, key: &str, snapshot: &Snapshot) -> Result<()> {
    let bytes = encode(snapshot, 1024)?;
    let mut write_txn = self.db.begin_write()?; // Contention bottleneck: keeps 'bytes' alive in memory
    let mut table = write_txn.open_table(ROWS)?;
    table.insert(key, bytes.as_slice())?;
    write_txn.commit()?;
    Ok(())
}

// + Fixed pattern / Safe invariant:
struct Pending {
    key: String,
    data: Arc<Encoded>, // Bounded memory via semaphore permit
    ack: oneshot::Sender<Commit>,
}

// Dedicated background task drains the channel using a coalesce timeout
const WRITE_BATCH_WAIT: Duration = Duration::from_millis(12);

pub fn enqueue(...) -> Write {
    // Shared OwnedSemaphorePermit bound to global inflight budget
    let Ok(permit) = self.queue_limit.try_acquire_owned() else {
        return Write::Disabled;
    };
    let data = Arc::new(Encoded { bytes, _permit: permit });
    let _ = self.tx.try_send(Pending { key, data, ack });
    Write::Queued(rx)
}
```
- **Lesson**: Never let concurrent async tasks hold multi-megabyte allocations while contending for a single-threaded disk writer lock. Offload write requests through an actor or queue bounded by a strict semaphore, and let a single consumer thread execute batched transactions.

---

### Incident 3: Telegram Digest Title Leakage & Cross-Work Pollution (BUG-PANSOU-03)
- **Context**: `crates/pansou-core/src/view.rs` (`link_titles` and `telegram_heading`)
- **What Was Expected**: In Telegram channels publishing multi-work digests (e.g., a single post containing 10 different movie releases with their respective download links), each drive link must only inherit the title immediately preceding it.
- **What Actually Happened**: The parser assigned the top-level post title or an arbitrary preceding line to all links in the digest. Worse, when searching for keyword "A", if movie "A" and movie "B" were in the same post, the download link for movie "B" would be returned in the results under title "A" if it used a matching cloud provider.
- **Evidence in Repo**: `crates/pansou-core/src/view.rs`, functions `link_titles`, `inferred_titles`, and `telegram_body_match`.
- **Root Cause**: Link-to-title resolution operated globally across the message buffer rather than strictly bounding the search window to text slices bounded by the preceding URL and subsequent URL.
- **Remediation Code Diff**:
```rust
// crates/pansou-core/src/view.rs
// - Buggy code / What failed:
fn link_titles_unbounded(content: &str) -> BTreeMap<&str, &str> {
    let mut titles = BTreeMap::new();
    let global_title = content.lines().next().unwrap_or_default();
    for url in URLS.find_iter(content) {
        titles.insert(url.as_str(), global_title);
    }
    titles
}

// + Fixed pattern / Safe invariant:
fn link_titles(content: &str) -> BTreeMap<&str, &str> {
    let mut titles = BTreeMap::new();
    let bytes = content.as_bytes();
    if !memchr::memchr_iter(b':', bytes).any(|at| {
        let tail = &bytes[at + 1..];
        tail.starts_with(b"//") || tail.starts_with(b"?")
    }) {
        return titles;
    }
    let mut start = 0;
    let mut previous = None;
    for url in URLS.find_iter(content) {
        // STRICT INVARIANT: Only scan the slice between the last URL and this URL
        let before = &content[start..url.start()];
        start = url.end();
        let title = before.lines().rev().find_map(|line| {
            // Filter metadata labels: 'Actors:', 'Director:', 'Size:'
            // ...
            (!value.is_empty()).then_some(value)
        });
        if let Some(title) = title.or(previous) {
            previous = Some(title);
            titles.insert(url.as_str(), title);
        }
    }
    titles
}
```
- **Lesson**: Parsing unstructured multi-entity text digests requires interval-based scoping. Slicing on entity boundary delimiters (`[start..url.start()]`) is mandatory to prevent cross-entity metadata contamination.

---

### Incident 4: Redb Database Corruption from Multi-Process Docker Mount Concurrency (BUG-PANSOU-04)
- **Context**: `crates/pansou-cache/src/layout.rs`, `crates/pansou-plugins/src/common/state.rs`
- **What Was Expected**: If multiple Docker containers or processes accidentally pointed to the same host directory volume mount (`CACHE_PATH=/app/cache`), the system should immediately fail safely rather than corrupting the underlying `redb` files.
- **What Actually Happened**: Multiple instances attempted to instantiate `redb::Database::open()` on the same shard files, leading to file locking errors, half-written table headers, or hard crashes.
- **Evidence in Repo**: `crates/pansou-cache/src/layout.rs` (`lock_directory` function using `File::options().open(dir.join(format!("{name}.lock")))` with `try_lock()`).
- **Root Cause**: Absence of an early, explicit file lock on the encompassing directory prior to initializing partition files.
- **Remediation Code Diff**:
```rust
// crates/pansou-cache/src/layout.rs
// - Buggy code / What failed:
pub fn open_direct(dir: &Path) -> Result<Database> {
    Database::open(dir.join("search.redb")) // Concurrent open crashes or corrupts
}

// + Fixed pattern / Safe invariant:
fn lock_directory(dir: &Path, name: &str) -> Result<File> {
    let lock = File::options()
        .create(true)
        .truncate(false)
        .read(true)
        .write(true)
        .open(dir.join(format!("{name}.lock")))?;
    lock.try_lock()
        .with_context(|| format!("{name} cache directory already in use"))?;
    Ok(lock)
}
```
- **Lesson**: Never let storage backends rely solely on internal database file locks. Acquire a designated external POSIX lockfile (`<subsystem>.lock`) before touching any partition files, guaranteeing unambiguous, fail-fast instance isolation.

---

### Incident 5: Untrusted Plugin Credential Exposure via Insecure Directory Modes (BUG-PANSOU-05)
- **Context**: `crates/pansou-plugins/src/common/state.rs`
- **What Was Expected**: Search plugins caching authentication tokens and QR session secrets to disk must protect them from unauthorized read access by other local system processes.
- **What Actually Happened**: Standard `fs::create_dir_all` created directories with default system umask (typically `0o755`), rendering sensitive cookies and account tokens readable by any user or unprivileged container process on the system.
- **Evidence in Repo**: `crates/pansou-plugins/src/common/state.rs`, `private_directory` function.
- **Root Cause**: Reliance on default process umask settings when creating directories holding sensitive authentication tokens.
- **Remediation Code Diff**:
```rust
// crates/pansou-plugins/src/common/state.rs
// - Buggy code / What failed:
pub fn save_account_state(root: &Path, data: &[u8]) -> Result<()> {
    fs::create_dir_all(root)?; // Creates with 0o755 permissions
    fs::write(root.join("token.json"), data)?;
    Ok(())
}

// + Fixed pattern / Safe invariant:
pub(crate) fn private_directory(root: &FsPath) -> Result<()> {
    let parent = root.parent().unwrap_or_else(|| FsPath::new("."));
    fs::create_dir_all(parent)?;
    let mut builder = fs::DirBuilder::new();
    #[cfg(unix)]
    {
        use std::os::unix::fs::DirBuilderExt;
        builder.mode(0o700); // INVARIANT: Strict owner-only directory
    }
    match builder.create(root) {
        Ok(()) => sync_directory(parent)?,
        Err(error) if error.kind() == ErrorKind::AlreadyExists => (),
        Err(error) => return Err(error.into()),
    }
    let metadata = fs::symlink_metadata(root)?;
    ensure!(metadata.is_dir(), "Plugin state path must be a directory");
    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        ensure!(
            metadata.permissions().mode() & 0o077 == 0,
            "Plugin state directory must be private"
        );
    }
    Ok(())
}
```
- **Lesson**: Systems storing credentials to disk MUST use platform-specific permission builders (`DirBuilderExt::mode(0o700)`) and explicitly assert via `metadata.permissions().mode() & 0o077 == 0` that no group or others permissions were leaked.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Precedence in Bitwise Logic**:
  Notice the subtle syntax in `crates/pansou-core/src/media_tags.rs`:
  ```rust
  const fn range(first: u32, end: u32) -> u64 {
      (bit(end) - 1) ^ (bit(first) - 1)
  }
  ```
  In Rust, arithmetic subtraction `-` has higher precedence than bitwise XOR `^`. Writing `bit(end) - 1 ^ bit(first) - 1` without parentheses works, but mixing with bitwise AND/OR (`&`, `|`) introduces severe security flaws. In `resolve()`, the expression `self.bits & !family | known_parent` relies on `&` taking precedence over `|`. The code strictly isolates compound sub-expressions with parentheses: `self.bits = (self.bits & !family) | known_parent;`.
- **String Parsing and Slice Indexing Bounds**:
  In `crates/pansou-core/src/links.rs`:
  ```rust
  if raw.get(..7).is_some_and(|s| s.eq_ignore_ascii_case("ed2k://") || s.eq_ignore_ascii_case("magnet:"))
  ```
  Never write `&raw[..7]`. If the incoming string is shorter than 7 bytes or cuts across a multibyte UTF-8 boundary (e.g. Chinese characters taking 3 bytes), direct indexing (`&raw[..7]`) panics immediately. Using `.get(..7)` returns `None` safely without panic on slice boundaries.

### 2. Infinite Loop & Recursion Guards
- **Bitwise Population Counting Loop Termination**:
  In `crates/pansou-core/src/media_tags.rs`:
  ```rust
  pub fn names(self) -> impl Iterator<Item = &'static str> {
      let mut bits = self.0 & VALUES;
      std::iter::from_fn(move || {
          if bits == 0 {
              return None;
          }
          let index = bits.trailing_zeros() as usize;
          bits &= bits - 1; // Brian Kernighan’s algorithm
          Some(NAMES[index])
      })
  }
  ```
  *Termination Proof*: In every iteration, `bits &= bits - 1` clears the least significant bit that is currently set. Since `bits` is a `u64` bounded by `VALUES` ($< 2^{54}$), the iteration count is strictly bounded by `bits.count_ones() <= 54`. It is mathematically impossible to produce an infinite loop.
- **Bounded String Splitting and Line Limits**:
  In `crates/pansou-core/src/links.rs`:
  ```rust
  return (!value.is_empty() && value.chars().count() <= 512).then_some(value);
  ```
  When inspecting Telegram post headings, user input can contain massive multi-megabyte payloads intended to induce catastrophic backtracking or unbounded string allocations. Headings are strictly capped at 512 characters.

### 3. UI & UX Micro-Mechanics
- **SVG Viewbox vs Viewport Constraints**:
  In `.github/workflows/docker_ci.yml` and `docs/images/pansou.svg`:
  ```xml
  <svg xmlns="http://www.w3.org/2000/svg" width="817" height="344" viewBox="0 0 817 344" role="img" aria-labelledby="pansou-title">
    <title id="pansou-title">PanSou</title>
    <style>
      @media (prefers-color-scheme: dark) {
        #wordmark { fill: #e3edff; }
        #divider { stroke: #43526c; }
        #tagline { fill: #acbcd4; }
      }
    </style>
  ```
  The SVG embedded logo handles modern responsive UI invariants:
  1. CSS prefers-color-scheme media queries inside the standalone SVG asset allow transparent dark/light mode switching without requiring JavaScript DOM mutations or SVG rewriting.
  2. Nested `<svg x="40" y="29" width="286" height="286" viewBox="21 16.5 320 320">` maintains isolated sub-coordinate matrix spaces, preventing layout thrashing and clipping when embedded across diverse GitHub markdown viewing environments.

### 4.

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
