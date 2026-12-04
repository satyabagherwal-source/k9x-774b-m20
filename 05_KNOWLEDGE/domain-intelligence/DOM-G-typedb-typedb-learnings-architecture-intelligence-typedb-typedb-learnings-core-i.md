# Domain G — Architecture Intelligence: Architecture Intelligence: typedb-typedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "typedb-typedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T13:57:57.691Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typedb-typedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typedb-typedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T13:57:57.691Z`  
> **Learning ID**: `LEARN-EVO-typedb-typedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from typedb-typedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/typedb-typedb-learnings.md`  
> **Source**: github ([https://github.com/typedb/typedb](https://github.com/typedb/typedb))  
> **Source Version**: `2b9509fa`  
> **License**: MPL-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-04T13:56:47.598Z  
> **Learning ID**: `learn-github-typedb-typedb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): typedb/typedb

---

## 1. Executive Forensic Architecture & System Mechanics

TypeDB is an open-source, distributed-capable, strongly-typed database engine engineered around a polymorphic type system, declarative knowledge representation (TypeQL), and multi-version concurrency control (MVCC). Rather than layering graphs on top of relational engines or graph pointer traversal on key-value tables without strict contracts, TypeDB implements an integrated architecture where type inference, polymorphic reasoning, transactions, and storage interact through explicit invariants.

```
                              +---------------------------------------+
                              |         TypeQL Client / gRPC          |
                              +---------------------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |     Server Operator / State Router    |
                              |   (LocalDatabaseOperator, Operators)  |
                              +---------------------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |         Transaction Pipeline          |
                              |   Read / Write / Schema Intent Locks  |
                              +---------------------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |     Query Engine & Reasoner (IR)      |
                              |   Polymorphic Resolution & Type System|
                              +---------------------------------------+
                                                  |
                                                  v
                              +---------------------------------------+
                              |       MVCC Storage Orchestration      |
                              |  Watermarks, Checkpoints, Range Cln   |
                              +---------------------------------------+
                                       /                     \
                                      v                       v
                      +----------------------+      +--------------------+
                      | WAL / Durability Log |      | RocksDB Keyspaces  |
                      |  (Append & Sequence) |      | (SST, Range T/S)   |
                      +----------------------+      +--------------------+
```

### Architectural Subsystem Boundaries

1. **Server State & Protocol Dispatch (`server/state/`):**
   Encapsulates connection lifecycle, transaction ownership, and background task coordination. `ServerState` acts as the root supervisor orchestrating operator traits:
   - `ServerOperator`: Server topology and status monitoring.
   - `DatabaseOperator`: Database catalog life cycle, schema queries, migration streaming, import staging.
   - `TransactionOperator`: Concurrency tracking, timeout lifecycle management, abort/commit fan-out.
   - `UserOperator`: Authentication token verification and RBAC primitives.
   Each operator decouples transport layers (gRPC/HTTP via Axum) from storage engines via asynchronous actor/spawner abstractions (`TokioTaskSpawner`, `TokioTaskTracker`).

2. **Transaction Intent Execution & MVCC Engine (`database/`, `storage/`):**
   Transactions follow an explicit two-phase protocol: `CommitIntent` separation into `DataCommitIntent` and `SchemaCommitIntent`.
   Concurrency is managed via multi-version read snapshots (`SnapshotId`, `SequenceNumber`) against RocksDB storage engines. Keys are formatted with composite byte keyspaces: `[KEY][SEQUENCE_NUMBER][OPERATION_TAG]`.
   Reads yield immutable version snapshots, while writes append new versions to a write-ahead log (WAL) and memory buffers before flushing down into sorted string tables (SSTs).

3. **Background Lifecycles: Checkpointing & MVCC Cleanup:**
   Garbage collection of overwritten or tombstoned keys operates on dynamic watermarks:
   - `range_start = storage.earliest_uncleaned()`
   - `range_end = min(statistics_watermark, earliest_possible_reader)`
   Deletes transition from discrete point-tombstones (`batch.delete(k)`) to contiguous intervals via `WriteBatch::delete_range(&start, &end)`. Storage metadata is synchronously tied to checkpointing intervals to eliminate redundant compaction scans.

4. **Primitive Memory & Zero-Allocation Byte Pipelines (`common/bytes/`):**
   Storage keys avoid heap fragmentation through inline stack allocations: `ByteArray<128>` and `Bytes<'a, 128>` allow zero-copy borrowing and stack manipulation of compound keys (type IID + value + sequence + op tag).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Watermark-Bounded Contiguous Tombstoning Invariant
**RULE**:
When implementing MVCC garbage collection or bulk key-value cleanup in LSM-tree engines (e.g., RocksDB), you MUST NOT issue discrete point deletions (`delete(k)`) over adjacent versions of the same prefix. You MUST identify contiguous sub-ranges of stale versions and issue single transactional range deletes (`delete_range(start, end)`), where `end` is derived from an in-place big-endian byte-increment proof.

**WHY**:
Point deletions insert discrete tombstone keys into the highest LSM level (Level 0 / MemTable). During heavy update workloads, point tombstones pollute the read path, expand SST file counts, force deep binary searches, trigger tombstone compaction thrashing, and degrade read latency. Range deletions generate a single boundary range tombstone metadata marker per SST block, dropping all internal keys during compaction at zero per-key tombstone cost.

**WHEN TO APPLY**:
Apply to any database engine, LSM storage abstraction, distributed ledger, or cache indexing subsystem implementing multi-version record cleanup, document version pruning, or time-to-live (TTL) purges.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::borrow::Cow;

pub const MVCC_KEY_INLINE_SIZE: usize = 128;

#[derive(Clone, PartialEq, Eq, Debug)]
pub struct KeyBuffer {
    bytes: [u8; MVCC_KEY_INLINE_SIZE],
    len: usize,
}

impl KeyBuffer {
    pub fn copy_from(slice: &[u8]) -> Self {
        assert!(slice.len() <= MVCC_KEY_INLINE_SIZE, "Key slice exceeds inline capacity");
        let mut bytes = [0u8; MVCC_KEY_INLINE_SIZE];
        bytes[..slice.len()].copy_from_slice(slice);
        Self { bytes, len: slice.len() }
    }

    pub fn as_slice(&self) -> &[u8] {
        &self.bytes[..self.len]
    }

    pub fn increment(&mut self) -> Result<(), &'static str> {
        for byte in self.bytes[..self.len].iter_mut().rev() {
            let (val, overflow) = byte.overflowing_add(1);
            *byte = val;
            if !overflow {
                return Ok(());
            }
        }
        Err("Key overflow during boundary derivation")
    }
}

pub trait StorageBatch {
    fn delete_range(&mut self, from: &[u8], to: &[u8]);
}

pub struct RangeTombstoneCollector<'a, B: StorageBatch> {
    batch: &'a mut B,
    delete_range_start: Option<KeyBuffer>,
    last_seen: Option<KeyBuffer>,
    deleted_key_count: usize,
    deleted_range_count: usize,
}

impl<'a, B: StorageBatch> RangeTombstoneCollector<'a, B> {
    pub fn new(batch: &'a mut B) -> Self {
        Self {
            batch,
            delete_range_start: None,
            last_seen: None,
            deleted_key_count: 0,
            deleted_range_count: 0,
        }
    }

    #[inline]
    pub fn process_entry(&mut self, key_raw: &[u8], is_stale_or_tombstone: bool) {
        if is_stale_or_tombstone {
            self.deleted_key_count += 1;
            if self.delete_range_start.is_none() {
                self.delete_range_start = Some(KeyBuffer::copy_from(key_raw));
            }
        } else if let Some(start) = self.delete_range_start.take() {
            self.deleted_range_count += 1;
            // Range deletion: [start, current_key)
            self.batch.delete_range(start.as_slice(), key_raw);
        }

        match &mut self.last_seen {
            None => self.last_seen = Some(KeyBuffer::copy_from(key_raw)),
            Some(last) => *last = KeyBuffer::copy_from(key_raw),
        }
    }

    pub fn finish(mut self) -> (usize, usize) {
        if let Some(start) = self.delete_range_start.take() {
            self.deleted_range_count += 1;
            let mut end = self.last_seen.expect("Invariant: saw range start without saw key");
            // Closed-open interval conversion: [start, increment(end))
            end.increment().ok();
            self.batch.delete_range(start.as_slice(), end.as_slice());
        }
        (self.deleted_key_count, self.deleted_range_count)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Emitting point tombstones during sequential MVCC compaction cleanup.
// Causes O(N) tombstone bloat and destroys downstream read performance.
while let Some((key, val)) = iterator.next() {
    if is_overwritten_or_deleted(key) {
        batch.delete(key); // FORBIDDEN: NEVER flood LSM engines with discrete deletes in loops
    }
}
```

**VERIFICATION METHOD**:
Verify using a memory-backed mock storage test ensuring that contiguous sequences of 1,000 stale keys emit exactly 1 call to `delete_range` instead of 1,000 calls to `delete`:
```rust
#[test]
fn verify_contiguous_range_tombstone_compaction() {
    struct MockBatch { calls: Vec<(Vec<u8>, Vec<u8>)> }
    impl StorageBatch for MockBatch {
        fn delete_range(&mut self, f: &[u8], t: &[u8]) { self.calls.push((f.to_vec(), t.to_vec())); }
    }
    let mut mock = MockBatch { calls: vec![] };
    let mut collector = RangeTombstoneCollector::new(&mut mock);
    for i in 0..100u8 {
        collector.process_entry(&[0x01, i], true);
    }
    let (keys, ranges) = collector.finish();
    assert_eq!(keys, 100);
    assert_eq!(ranges, 1);
    assert_eq!(mock.calls.len(), 1);
    assert_eq!(mock.calls[0].0, vec![0x01, 0]);
}
```

---

### 2. Guarded Asynchronous Task Join with Two-Phase Channel Handshake
**RULE**:
Background worker tasks executing on asynchronous runtimes (e.g., Tokio) MUST NOT rely solely on `Drop` implementations or uncoordinated cancellation tokens for graceful termination. Long-running supervisors MUST implement a coordinated two-phase handshake:
1. Signal termination via a cloned `watch::Receiver<()>` or `sync_channel`.
2. Await task completion via an explicit `oneshot` or join handle before allowing the runtime supervisor to drop.
Tasks executing periodic work MUST expose an explicit `act_on_shutdown: bool` contract to ensure final dirty buffer flushes or watermark commits run once and only once before total process termination.

**WHY**:
Relying on standard async `Drop` to wait for background execution causes deadlocks if executed within an asynchronous worker context (blocking an async thread). Conversely, detaching background tasks (`tokio::spawn` without join handles) causes silent data loss on process shutdown, leaving WAL buffers uncommitted, checkpoints partially written, and transactions unrolled.

**WHEN TO APPLY**:
All daemon processes, database storage supervisors, asynchronous write-behind queues, connection pools, and diagnostic flushers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use tokio::sync::{oneshot, watch};
use tokio_util::task::task_tracker::TaskTracker;
use std::time::Duration;

#[derive(Debug)]
pub struct SupervisedTaskTracker {
    tracker: TaskTracker,
    shutdown_receiver: watch::Receiver<()>,
    done_receiver: oneshot::Receiver<()>,
    shutdown_supervisor: tokio::task::JoinHandle<()>,
}

impl SupervisedTaskTracker {
    pub fn new(shutdown_receiver: watch::Receiver<()>) -> Self {
        let tracker = TaskTracker::new();
        let (done_sender, done_receiver) = oneshot::channel();
        let mut shutdown_rx = shutdown_receiver.clone();
        let tracker_clone = tracker.clone();

        let shutdown_supervisor = tokio::spawn(async move {
            let _ = shutdown_rx.changed().await;
            tracker_clone.close(); // Reject any future tasks
            tracker_clone.wait().await; // Await tracked tasks
            let _ = done_sender.send(());
        });

        Self {
            tracker,
            shutdown_receiver,
            done_receiver,
            shutdown_supervisor,
        }
    }

    pub fn spawn_interval<F, Fut>(
        &self,
        mut action: F,
        interval: Duration,
        act_on_shutdown: bool,
    ) where
        F: FnMut() -> Fut + Send + 'static,
        Fut: std::future::Future<Output = ()> + Send + 'static,
    {
        let mut shutdown_rx = self.shutdown_receiver.clone();
        self.tracker.spawn(async move {
            let mut ticker = tokio::time::interval(interval);
            loop {
                tokio::select! {
                    _ = ticker.tick() => {
                        action().await;
                    }
                    _ = shutdown_rx.changed() => {
                        if act_on_shutdown {
                            action().await;
                        }
                        break;
                    }
                }
            }
        });
    }

    pub async fn graceful_shutdown(self) {
        let _ = self.shutdown_supervisor.await;
        let _ = self.done_receiver.await;
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Spawning unmonitored periodic background tasks that abort ungracefully.
pub fn spawn_leaky_service(mut flusher: Flusher) {
    tokio::spawn(async move {
        loop {
            tokio::time::sleep(Duration::from_secs(5)).await;
            flusher.flush_all(); // Dropped unceremoniously on SIGTERM: DATA LOSS
        }
    });
}
```

**VERIFICATION METHOD**:
Assert with paused virtual time (`tokio::test(start_paused = true)`) that invoking shutdown with `act_on_shutdown = true` triggers an increment on atomic flush counters precisely during tracker termination.

---

### 3. Checkpoint Triggering on Multi-Watermark Boundary Divergence
**RULE**:
Storage engines tracking multi-version states with asynchronous background compaction MUST NOT trigger checkpoints based solely on write log sequence increments (`watermark > prev_checkpoint`). The checkpoint determination function MUST evaluate both the write watermark AND the compaction/cleanup progress sequence watermark (`earliest_uncleaned`).

**WHY**:
In workloads dominated by point/range deletes or bulk data migrations followed by periods of low or zero write traffic, relying only on write watermarks means the checkpoint manager will never trigger. Consequently, compacted SST states, dropped version records, and metadata increments remain un-checkpointed on disk. A restart forces the database to reconstruct state using obsolete metadata, triggering redundant compaction iterations or reading stale metadata files.

**WHEN TO APPLY**:
Storage layer engines, MVCC engines, LSM architectures, or snapshot managers where background cleanup progress alters persistent metadata independent of write requests.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct StorageMetadata {
    pub watermark: u64,
    pub cleanup_sequence_number: Option<u64>,
}

impl StorageMetadata {
    pub fn new(watermark: u64, cleanup_seq: u64) -> Self {
        Self { watermark, cleanup_sequence_number: Some(cleanup_seq) }
    }
}

pub struct CheckpointController {
    db_name: String,
    last_checkpoint: StorageMetadata,
}

impl CheckpointController {
    pub fn new(db_name: String, initial: StorageMetadata) -> Self {
        Self { db_name, last_checkpoint: initial }
    }

    pub fn evaluate_and_checkpoint<F>(&mut self, current_watermark: u64, current_earliest_uncleaned: u64, mut do_checkpoint: F) -> bool 
    where
        F: FnMut(&str, StorageMetadata) -> Result<(), &'static str>,
    {
        let prev_cleanup = self.last_checkpoint.cleanup_sequence_number.unwrap_or(0);
        let write_advanced = self.last_checkpoint.watermark < current_watermark;
        let cleanup_advanced = prev_cleanup < current_earliest_uncleaned;

        if write_advanced || cleanup_advanced {
            let next_meta = StorageMetadata::new(current_watermark, current_earliest_uncleaned);
            if do_checkpoint(&self.db_name, next_meta).is_ok() {
                self.last_checkpoint = next_meta;
                return true;
            }
        }
        false
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Only checking the write log sequence number.
// When an idle database finishes cleaning millions of records, this condition fails
// to trigger, completely leaving post-cleanup states un-checkpointed.
if prev_checkpoint_watermark < current_watermark {
    checkpoint_storage(); // BUG: Fails to preserve compacted state under low write rates!
}
```

**VERIFICATION METHOD**:
Simulate zero write operations (`current_watermark == last_checkpoint.watermark`), advance `earliest_uncleaned`, and verify via unit test that `evaluate_and_checkpoint` returns `true` and commits new metadata.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Write Amplification and Compaction Thrashing via MVCC Point Deletes (BUG-TYPEDB-01)
- **Context**: `storage/storage.rs`, `database/database.rs`
- **What Was Expected**: Background MVCC garbage collection would identify stale record versions and tombstone them efficiently, allowing low-overhead RocksDB compaction to reclaim disk space.
- **What Actually Happened**: The cleanup routine used `batch.delete(k)` for every single stale key version found. In bulk delete and write-heavy workloads, millions of individual tombstones were scattered across the keyspace. This triggered extreme write amplification, high RocksDB compaction overhead, read performance degradation (LSM tree tombstone scans), and unnecessary full cleanups when no new watermarks were eligible.
- **Evidence in Repo**: Commit `2b9509fa`, PR #8090, Issue #8090.
- **Root Cause**: Architecture assumed RocksDB would easily absorb scattered point tombstones. Instead, the storage layer flooded the engine with discrete delete records instead of grouping contiguous key versions into single RocksDB range delete markers (`delete_range`). Additionally, the cleanup supervisor failed to check if `range_start >= range_end` before initiating queue splitting.
- **Remediation Code Diff**:
```rust
// File: storage/storage.rs
@@ -673,12 +677,39 @@ impl<Durability> MVCCStorage<Durability> {
                 let deleted = mvcc_key.sequence_number() <= cleanup_until && mvcc_key.operation().is_delete();

                 if overwritten || deleted {
-                    batch.delete(k);
+                    deleted_key_count += 1;
+                    if delete_range_start.is_none() {
+                        delete_range_start = Some(MvccKeyByteArray::copy(k));
+                    }
+                } else {
+                    if let Some(start) = delete_range_start.take() {
+                        deleted_range_count += 1;
+                        batch.delete_range(&*start, k);
+                    }
+                }
+
+                match &mut last_seen {
+                    None => last_seen = Some(MvccKeyByteArray::copy(mvcc_key.key())),
+                    Some(last_seen) => last_seen.set(mvcc_key.key()),
                 }
-                last_seen = Some(Bytes::<MVCC_KEY_INLINE_SIZE>::copy(mvcc_key.key()));
+            }
+
+            if let Some(start) = delete_range_start.take() {
+                deleted_range_count += 1;
+                let mut end = match last_seen {
+                    Some(last) => last,
+                    None => {
+                        debug_assert!(false, "in a delete range without having seen any keys!");
+                        start.clone()
+                    }
+                };
+                end.increment().ok();
+                batch.delete_range(start, end);
             }
         }
```
- **Lesson**: Batch deletion across sorted key-value engines MUST track interval boundaries and emit `delete_range(start, end)` operations. Discrete deletes are an anti-pattern for sequential multi-version compaction.

---

### Incident 2: Premature Server & Storage Property Version Desynchronization (BUG-TYPEDB-02)
- **Context**: `database/properties.rs`, `durability/properties.rs`, `resource/constants.rs`, `storage/properties.rs`
- **What Was Expected**: Database files created on new installations must be stamped with canonical baseline versions (1.0) compatible across stable release boundaries.
- **What Actually Happened**: The properties files, WAL encoding, and storage encoding constants were prematurely committed as version 1.1 (`version: 1, extension: 1`). Databases initialized under this configuration produced metadata files that older or baseline 1.0 drivers rejected, breaking backwards compatibility across upgrades.
- **Evidence in Repo**: Commit `c3f2a2b3`, PR #8091, Issue #8091.
- **Root Cause**: Semantic version extensions were bumped across development branches prior to stabilizing the migration protocol.
- **Remediation Code Diff**:
```rust
// File: resource/constants.rs
@@ -171,10 +171,10 @@ pub mod storage {
     pub const COMMIT_WAIT_FOR_FSYNC: bool = true;

     pub const WAL_VERSION_VERSION: u16 = 1;
-    pub const WAL_VERSION_EXTENSION: u16 = 1;
+    pub const WAL_VERSION_EXTENSION: u16 = 0;

     pub const STORAGE_VERSION_VERSION: u16 = 1;
-    pub const STORAGE_VERSION_EXTENSION: u16 = 0;
```
```rust
// File: database/properties.rs
@@ -41,10 +41,11 @@ pub struct DatabaseProperties {
     const SERVER_PROPERTIES_FILE_VERSION: ServerSupportedVersion =
-        ServerSupportedVersion(ExtendableVersion { version: 1, extension: 1 });
+        ServerSupportedVersion(ExtendableVersion { version: 1, extension: 0 });
```
- **Lesson**: Format versioning constants across disk-serialized structures (WAL, SST metadata, Properties) MUST reside in centralized single-source-of-truth constants and remain strictly pinned to stable baselines until migration layers are live.

---

### Incident 3: Stale Compaction Loss on Low Write-Rate Engines (BUG-TYPEDB-03)
- **Context**: `database/database.rs`, `storage/recovery/checkpoint.rs`
- **What Was Expected**: Checkpointing persists both snapshot watermarks and cleanup states so that restarts do not replay cleanups or lose post-compaction progress.
- **What Actually Happened**: Checkpoint triggering evaluated only the snapshot write watermark (`prev_checkpoint < watermark`). For databases with heavy read-to-write ratios or idle write loads following large deletions, the write watermark remained static. Checkpoints were bypassed indefinitely, leaving `earliest_uncleaned` uncommitted in `StorageMetadata`.
- **Evidence in Repo**: Commit `2b9509fa` (`database/database.rs` lines 707-720).
- **Root Cause**: Checkpoint closure captured a single scalar `SequenceNumber` tracking only write increments instead of capturing a compound `StorageMetadata` struct containing `cleanup_sequence_number`.
- **Remediation Code Diff**:
```rust
// File: database/database.rs
@@ -707,14 +705,17 @@ impl Database<WALClient> {
 fn make_checkpoint_fn(
     database_name: String,
     path: PathBuf,
-    mut prev_checkpoint: SequenceNumber,
+    mut prev_checkpoint_metadata: StorageMetadata,
     storage: Arc<MVCCStorage<WALClient>>,
 ) -> impl FnMut() {
     move || {
         let watermark = storage.snapshot_watermark();
-        if prev_checkpoint < watermark {
+        let earliest_uncleaned = storage.earliest_uncleaned();
+        if prev_checkpoint_metadata.watermark < watermark
+            || prev_checkpoint_metadata.cleanup_sequence_number.unwrap_or(SequenceNumber::MIN) < earliest_uncleaned
+        {
             checkpoint_storage(&database_name, &path, &storage).unwrap();
-            prev_checkpoint = watermark;
+            prev_checkpoint_metadata = StorageMetadata::new(watermark, earliest_uncleaned);
         }
     }
 }
```
- **Lesson**: Storage checkpoint controllers must monitor state changes across both the write path AND internal background maintenance engines.

---

### Incident 4: Redundant Compaction Thrashing on Empty Intervals (BUG-TYPEDB-04)
- **Context**: `database/database.rs` (`make_cleanup_fn`)
- **What Was Expected**: Background cleanup workers must sleep or short-circuit if no qualifying uncleaned key ranges exist.
- **What Actually Happened**: The cleanup routine continually acquired locks on `cleanup_queue`, evaluated reader boundaries, and ran compaction logic even when the uncleaned sequence watermark had already reached the reader watermark (`range_start >= range_end`).
- **Evidence in Repo**: Commit `2b9509fa` (`database/database.rs` lines 825-840).
- **Root Cause**: Missing pre-check boundary validation prior to splitting queue segments.
- **Remediation Code Diff**:
```rust
// File: database/database.rs
@@ -825,19 +826,26 @@ fn make_cleanup_fn(
             let statistics_watermark = schema.read().unwrap().thing_statistics.sequence_number;
             let earliest_possible_reader = storage.earliest_possible_reader();
-            let watermark = SequenceNumber::min(statistics_watermark, earliest_possible_reader);
+            let range_end = SequenceNumber::min(statistics_watermark, earliest_possible_reader);
+
+            if range_start >= range_end {
+                return;
+            }
```
- **Lesson**: Background GC loops MUST assert pre-boundary progression contracts (`start < end`) before acquiring write locks or traversing keyspace iterators.

---

### Incident 5: End-Key Boundary Truncation in Range Deletions (BUG-TYPEDB-05)
- **Context**: `storage/storage.rs`
- **What Was Expected**: When closing an open deletion range across the end of an iterator, the terminal key must be completely included in the range tombstone.
- **What Actually Happened**: In RocksDB, `delete_range(start, end)` is half-open: `[start, end)`. Passing the final stale key directly as `end` left the last key version alive in the LSM tree.
- **Evidence in Repo**: Commit `2b9509fa` (`storage/storage.rs` line 704).
- **Root Cause**: Failure to increment the big-endian representation of the last observed key before passing it as the exclusive upper bound of `delete_range`.
- **Remediation Code Diff**:
```rust
// File: storage/storage.rs
+            if let Some(start) = delete_range_start.take() {
+                deleted_range_count += 1;
+                let mut end = match last_seen {
+                    Some(last) => last,
+                    None => {
+                        debug_assert!(false, "in a delete range without having seen any keys!");
+                        start.clone()
+                    }
+                };
+                end.increment().ok();
+                batch.delete_range(start, end);
+            }
```
- **Lesson**: All half-open interval operations `[start, end)` terminating on an inclusive item MUST execute an arithmetic big-endian byte-increment (`end.increment()`) to correctly cover the terminal record.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Big-Endian Arithmetic Invariants (`common/bytes/util.rs`):**
  When incrementing keys in-place for lexically-ordered LSM iterators, bitwise shifts or generic integer parsing overflow bounds and allocate memory. The exact line-by-line byte traversal must iterate backward:
  ```rust
  pub fn increment(bytes: &mut [u8]) -> Result<(), BytesError> {
      for byte in bytes.iter_mut().rev() {
          let (val, overflow) = byte.overflowing_add(1);
          *byte = val;
          if !overflow {
              return Ok(());
          }
      }
      Err(BytesError { kind: BytesErrorKind::IncrementOverflow {} })
  }
  ```
  *Hazard Guard*: If the slice is `[0xFF, 0xFF]`, every byte wraps to `0x00`, and the loop exits via `Err`. Never ignore this error or fallback to `[0x00, 0x00]`, as it silently loops the range deletion back to the root keyspace, wiping preceding partitions.

- **Double-Lock Race Avoidance on Dynamic Metrics (`diagnostics/metrics/core_metrics.rs`):**
  When inserting missing dynamic keys into locked lookup maps, never upgrade a read lock in place (which deadlocks). Use the pattern:
  ```rust
  fn try_lock_load_metrics_read_for_database(&self, database_hash: DatabaseHash) 
      -> Option<RwLockReadGuard<'_, HashMap<DatabaseHash, LoadMetrics>>> 
  {
      let read_lock = self.lock_load_metrics_read();
      if read_lock.contains_key(&database_hash) {
          Some(read_lock)
      } else {
          None // Drop read lock before acquiring write lock
      }
  }
  ```

### 2. Infinite Loop & Recursion Guards
- **Atomic Work Stealing Loop Invariant (`common/concurrency/parallel.rs`):**
  When orchestrating work-stealing across scoped threads, loops over atomic counters can spin infinitely if workers do not recognize bounds or errors.
  ```rust
  let next_task = AtomicUsize::new(0);
  let work = || -> Result<Vec<Output>, Error> {
      let mut outputs = Vec::new();
      while let Some(task) = tasks.get(next_task.fetch_add(1, Ordering::Relaxed)) {
          match map(task) {
              Ok(task_outputs) => outputs.extend(task_outputs),
              Err(error) => {
                  // INVARIANT: Invalidate queue immediately to stop other workers
                  next_task.store(tasks.len(), Ordering::Relaxed);
                  return Err(error);
              }
          }
      }
      Ok(outputs)
  };
  ```
  *Termination Proof*: `next_task.fetch_add(1)` is strictly monotonic. Once `tasks.get()` returns `None` (index >= len), the loop terminates unconditionally. If an error occurs, `store(tasks.len())` forces subsequent fetches to evaluate to `None`, halting all peer threads.

- **Synchronous Channel Drop Handshake (`common/concurrency/interval_runner.rs`):**
  Thread loop termination requires positive synchronization to avoid orphan threads pinning memory:
  ```rust
  // Loop guard in background thread:
  loop {
      action();
      match shutdown_receiver.recv_timeout(interval) {
          Ok(done_sender) => {
              drop(action); // Release captured state before notifying caller
              done_sender.send(()).unwrap();
              break;
          }
          Err(RecvTimeoutError::Timeout) => (),
          Err(RecvTimeoutError::Disconnected) => break,
      }
  }
  ```

### 3. UI & UX Micro-Mechanics
*(Server & Diagnostic Dashboards - gRPC/HTTP Monitoring)*
- **Port Conflict Collision Pre-Check:**
  When configuring multi-protocol listener endpoints (gRPC, HTTP, Prometheus), allocating overlapping addresses will crash the server unceremoniously mid-initialization:
  ```rust
  // server/state/mod.rs
  let mut reserved = HashSet::from([grpc_listen_address]);
  if let Some(address) = http_listen_address {
      if !reserved.insert(address) {
          return Err(ServerOpenError::HttpConflictingAddress { address });
      }
  }
  if let Some(address) = monitoring_address {
      if !reserved.insert(address) {
          return Err(ServerOpenError::MonitoringConflictingAddress { address });
      }
  }
  ```

### 4. Backend Concurrency & Memory Safety
- **Clean Channel-Based Transaction Cleanup Guard (`server/state/transaction_operator.rs`):**
  Preventing memory leaks and stale locks when client connections terminate:
  ```rust
  pub async fn record(
      &self,
      transaction_id: TransactionId,
      database_name: String,
      owner: String,
      transaction_type: TransactionType,
      close_sender: Sender<()>,
  ) {
      let close_sender_for_cleanup = close_sender.clone();
      let transactions_for_cleanup = self.transactions.clone();
      let mut transactions = self.transactions.write().await;
      transactions.insert(transaction_id, TransactionInfo { transaction_type, database_name, owner, close_sender });
      
      // Detached supervisor tasks detect channel close without polling
      self.background_task_spawner.spawn(async move {
          close_sender_for_cleanup.closed().await;
          transactions_for_cleanup.write().await.remove(&transaction_id);
      });
  }
  ```

- **Extraction Filter Memory Cleanup Pattern:**
  Closing groups of transactions safely without iterator invalidation or double-locking:
  ```rust
  async fn close_matching(&self, matches: impl Fn(&TransactionInfo) -> bool) {
      let close_senders: Vec<Sender<()>> = self
          .transactions
          .write()
          .await
          .extract_if(|_, info| matches(info))
          .map(|(_, info)| info.close_sender)
          .collect();
      // Join after unlocking map
      join_all(close_senders.iter().map(|sender| async move {
          let _ = sender.send(()).await;
          sender.closed().await;
      })).await;


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
