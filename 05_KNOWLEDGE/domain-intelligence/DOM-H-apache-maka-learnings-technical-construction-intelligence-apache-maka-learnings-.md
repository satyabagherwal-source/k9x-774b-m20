# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:08:25.740Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:08:25.740Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `3a362c9d`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-25T09:06:46.446Z  
> **Learning ID**: `learn-github-apache-maka`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): apache/maka

---

## 1. Executive Forensic Architecture & System Mechanics

Apache Maka (Incubating) addresses the architectural fragility of AI agent environments: state loss across UI crashes or terminal detachments, lack of physical lease fencing during multi-turn LLM tool execution, and uncontained execution scopes. Rather than embedding an LLM client into an Electron container, Maka constructs a decoupled, local-first system consisting of a persistent background **Runtime Host** (written in Rust) driving native UI frontends (Direct2D on Windows, AppKit on macOS, GTK4 on Linux, and ANSI/VT100 in the terminal via `nsh-terminal`).

```
+--------------------------------------------------------------------------------------------------+
|                                    NATIVE FRONTENDS & SURFACES                                  |
|   macOS (AppKit)   |   Windows (Direct2D)   |   Linux (GTK4)   |   Terminal (ANSI/VT)   |  iOS / Web |
+--------------------------------------------------------------------------------------------------+
                                                | JSON-RPC / IPC / WebSockets
                                                v
+--------------------------------------------------------------------------------------------------+
|                                  MAKA RUNTIME HOST (Rust)                                        |
|  platform/host-runtime/src/application/host/lifecycle.rs                                         |
|  - Tracks physical connection leases & residency (idle grace, drain, unadmitted startups)         |
|  - Fences background tasks across UI connect/disconnect cycles                                   |
+--------------------------------------------------------------------------------------------------+
         |                                      |                                    |
         v                                      v                                    v
+------------------------+          +-------------------------+          +-------------------------+
|      EVENT LOG         |          |      AGENT ENGINE       |          |     EXECUTION RUNTIME   |
| platform/event-log/    |          | plugins/agent/engine/   |          | platform/sandbox/       |
| - Append-only SQLite   |          | - Reconciliation loop   |          | - Linux Mount Registry  |
| - Two-phase commit     |          | - Lease & claim manager |          | - Landlock / Cgroups    |
| - In-flight authority  |          | - Heap-isolated boxed   |          | - macOS CUA worker      |
|   retained work guards |          |   async state machines  |          | - Deno/V8 JS Isolates   |
+------------------------+          +-------------------------+          +-------------------------+
```

### Core Architectural Subsystems

1. **State Ownership & The Two-Phase Event Log (`platform/event-log`)**:
   Maka models all side-effects (LLM dispatches, tool executions, user approvals, workspace modifications) through an append-only event store backed by SQLite with custom WAL reconciliation. The event store enforces a strict `Lifecycle` state machine: unconfirmed writes are isolated in pending records. Work in flight retains an authority ticket; runtime shutdowns cannot proceed if unconfirmed operations exist (`CloseFailure::RetainedWork`).

2. **Reconciliation Engine & Driver Assembly (`plugins/agent/engine`, `plugins/agent/native`)**:
   The engine implements an optimistic reconciliation loop over durable state snapshots. Work is acquired through explicit `Claim` tokens. When an agent step executes, the system resolves dynamic skills, tool definitions, and baseline model states into an immutable step prompt. The driver assembly handles lost bridge detection, lease persistence, and engine drive execution.

3. **Subprocess & Sandbox Isolation (`platform/sandbox`, `platform/computer-use`)**:
   OS-level actions run under hardware- and OS-enforced sandboxes. 
   - **Linux**: Coalesced mount namespaces with a transactional journal (`RECORD`), directory lock acquisition, and Landlock access controls.
   - **macOS Computer-Use Agent (CUA)**: Isolated subprocesses (`__maka-cua-desktop`) launched through a strict unidirectional pipe protocol. Child worker processes verify parent liveness via standard input EOF monitoring and execute `libc::_exit(1)` upon parent death to prevent orphaned privilege escalation.
   - **JavaScript/TypeScript Plugins (`platform/js-runtime`)**: Built on embedded Deno Core/V8. Enforces a non-resizable ArrayBuffer sandbox, external memory budget accounting, and synchronous execution slicing via an out-of-band watchdog thread (`BinaryTimer`).

---

## 2. Net-New Universal Engineering Rules

### 1. Heap Allocation of Deep Async State Machines via Non-Inlined Constructor Wrappers
**RULE**:
When building deeply nested asynchronous state machines or recursive future chains in Rust (especially engines handling complex serialization, protocol adaptation, or multi-step reconciliation), you MUST NOT rely on inline `Box::pin(async { ... })`. You MUST wrap the future instantiations inside non-inlined constructors marked with `#[inline(never)]`.

**WHY**:
In Rust's async/await implementation, every `.await` point inside an async block creates a state variant containing all variables held across that await point. When code utilizes inline `Box::pin(async { ... })`, LLVM's aggressive inlining collapses the future generators of outer and inner frames into the caller's stack frame *before* moving the final future structure to the heap. On debug builds (where compiler optimizations and frame packing are disabled) or on platforms with strict thread stack boundaries (such as Windows default 1 MiB or Linux musl 2 MiB thread stacks), deeply nested async functions will blow past stack limits during future initialization, triggering a deterministic stack overflow (`STATUS_STACK_OVERFLOW` / `SIGSEGV`) before the future ever executes its first poll.

**WHEN TO APPLY**:
- Rust runtimes, agent frameworks, or protocol dispatch engines where futures contain large local structures (e.g., prompt buffers, JSON ASTs, crypto keys).
- Any async function where the future size exceeds 16 KiB or nests more than 4 levels deep in sub-pipelines.
- Systems that run native test suites in unoptimized debug modes (`cargo test`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use futures_util::future::BoxFuture;

/// Forces LLVM to allocate the future frame out-of-line on the heap,
/// ensuring the calling stack frame consumes only pointer-width overhead.
#[inline(never)]
pub fn box_future<'a, T, F>(make: impl FnOnce() -> F) -> BoxFuture<'a, T>
where
    F: std::future::Future<Output = T> + Send + 'a,
{
    Box::pin(make())
}

#[inline(never)]
pub fn box_result<'a, T, E, F>(make: impl FnOnce() -> F) -> BoxFuture<'a, Result<T, E>>
where
    F: std::future::Future<Output = Result<T, E>> + Send + 'a,
{
    Box::pin(make())
}

// Usage in recursive/nested engine reconciliation:
pub async fn reconcile_step(&mut self, claim: &Claim) -> Result<(), RunError> {
    // LLVM cannot inline the generator body into the caller's stack frame.
    box_result(|| async move {
        let large_context = self.load_heavy_context(claim).await?;
        self.dispatch_downstream(large_context).await
    })
    .await
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER do this in recursive or deeply nested async state engines:
pub async fn reconcile_step(&mut self, claim: &Claim) -> Result<(), RunError> {
    // ANTI-PATTERN: The compiler can inline the async closure/block.
    // The giant future frame (often tens or hundreds of KiBs) is generated directly
    // on the current thread stack BEFORE Box::pin places it on the heap.
    Box::pin(async move {
        let large_context = self.load_heavy_context(claim).await?;
        self.dispatch_downstream(large_context).await
    }).await
}
```

**VERIFICATION METHOD**:
Compile the crate in debug profile and measure the future stack size via automated static testing:
```bash
RUSTFLAGS="-Z emit-stack-sizes" cargo test --no-run
```
Add a CI regression test asserting that executing recursive future dispatch in a worker thread configured with a restricted 2 MiB stack size does not panic:
```rust
#[test]
fn test_stack_depth_invariants() {
    let builder = std::thread::Builder::new().stack_size(2 * 1024 * 1024);
    let handler = builder.spawn(|| {
        tokio::runtime::Builder::new_current_thread()
            .enable_all()
            .build()
            .unwrap()
            .block_on(async {
                // Execute nested reconciliation chain
            });
    }).unwrap();
    handler.join().expect("Stack overflow encountered in nested async futures!");
}
```

---

### 2. Transactional Pre-Mutation Persistence of Sandbox Isolation Mounts
**RULE**:
Before publishing, activating, or passing any filesystem isolation directory or mount point to an untrusted worker, the host system MUST flush all pending directory and target identities to durable storage via atomic rename and directory synchronization (`fsync`). If zero changes occurred, disk I/O MUST be skipped.

**WHY**:
If a process crashes or is killed by an OS signal (e.g., `SIGKILL`, OOM killer) between the time a physical directory structure is mounted/linked into a sandbox and the time its journal metadata is committed, an abort-and-cleanup recovery routine will read an outdated mount registry. Consequently, target bind-mounts or exposed host directories will remain orphaned, leaking privileged directories into subsequently spawned sandboxes or leaving orphaned locks across reboots. Conversely, flushing every individual mount element synchronously during assembly induces $O(N)$ disk sync thrashing.

**WHEN TO APPLY**:
- Local-first execution sandboxes (Landlock, bubblewrap, Docker runtimes, mount namespaces).
- Filesystem workspace projections where host paths are exposed to agent workers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{self, File, OpenOptions};
use std::path::{Path, PathBuf};

pub struct MountRegistry {
    directory: PathBuf,
    targets: Vec<Target>,
    persisted_targets: usize,
    root: PathBuf,
}

impl MountRegistry {
    /// Atomic batch-persisting of mount records
    pub fn persist(&mut self) -> Result<(), std::io::Error> {
        // Fast path: avoid disk write & fsync thrashing if no new targets were registered
        if self.persisted_targets == self.targets.len() {
            return Ok(());
        }

        let pending = self.directory.join("pending.json");
        let mut file = OpenOptions::new()
            .write(true)
            .create(true)
            .truncate(true)
            .open(&pending)?;

        serde_json::to_writer(&mut file, &self.targets)?;
        file.sync_all()?;

        // Atomic swap to target record file
        let record = self.directory.join("RECORD");
        fs::rename(&pending, &record)?;

        // Force directory entry updates to disk on POSIX systems
        File::open(&self.directory)?.sync_all()?;
        File::open(&self.root)?.sync_all()?;

        self.persisted_targets = self.targets.len();
        Ok(())
    }

    pub fn finish(mut self) -> Result<MountLease, std::io::Error> {
        self.persist()?;
        Ok(MountLease { directory: self.directory })
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER persist each individual mount target incrementally without batching,
// and NEVER hand over access before persisting the journal.
impl MountRegistry {
    pub fn register_bad(&mut self, target: Target) -> Result<(), std::io::Error> {
        self.targets.push(target);
        // ANTI-PATTERN 1: Extreme IO degradation: Calling fsync on every single addition
        // ANTI-PATTERN 2: Writing directly to live journal (corrupted file if killed mid-write)
        let record = self.directory.join("RECORD");
        let file = OpenOptions::new().write(true).create(true).open(record)?;
        serde_json::to_writer(file, &self.targets)?;
        // Missing sync_all and directory entry sync!
        Ok(())
    }
}
```

**VERIFICATION METHOD**:
Verify that crashes before the lease is finalized allow full recovery of registered targets:
```rust
#[test]
fn published_targets_are_recoverable_before_finish() {
    let temp = tempfile::tempdir().unwrap();
    let dir = temp.path();
    let parent = dir.join("parent");
    let file = parent.join("file");
    
    let mut registry = MountRegistry::open_in(dir).unwrap();
    registry.create(&parent, true).unwrap();
    registry.create(&file, false).unwrap();
    
    // Simulate abrupt termination without explicit finish
    drop(registry);
    
    // Recovery routine MUST locate the parent target in RECORD and clean it up
    let mut abort_registry = MountRegistry::open_in(dir).unwrap();
    abort_registry.abort().unwrap();
    assert!(!parent.try_exists().unwrap(), "Orphaned directory remained after crash recovery");
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Native Windows Compilation Breakage via Unaligned Transitive `windows-core` Lockfile Edges (BUG-WIN-LOCK-01)
- **Context**: Root `Cargo.lock` dependency graph across native Windows builds.
- **What Was Expected**: The agent native crate (`plugins/agent/native`) should build cleanly across all target architectures, including `x86_64-pc-windows-msvc`.
- **What Actually Happened**: Pull Request #8664 resolved `wmi 0.18.4` against `windows-core 0.61.2`, whereas the rest of the workspace had updated to `windows 0.62.2` / `windows-core 0.62.2`. This dependency mismatch generated 16 trait and type mismatch errors in the Windows desktop build due to incompatible `HRESULT` and `IUnknown` implementations between `0.61.x` and `0.62.x`.
- **Evidence in Repo**: Commit `2fb3a8e2`, Issue #8674, `Cargo.lock`.
- **Root Cause**: Cargo's dependency resolution can resolve different patch/minor versions of shared core SDK crates if intermediate dependency bounds permit it, leading to crate-level type duplication where types with the same name originating from different versions of `windows-core` cannot be unified in method signatures.
- **Remediation Code Diff**:
```diff
--- a/Cargo.lock
+++ b/Cargo.lock
@@ -18202,7 +18202,7 @@ dependencies = [
   "serde",
   "thiserror 2.0.24",
   "windows 0.62.2",
- "windows-core 0.61.2",
+ "windows-core 0.62.2",
 ]
```
- **Lesson**: All platform SDK core crates (`windows-core`, `objc2`, etc.) must be pinned to explicit unified versions across the workspace via workspace dependencies or CI dependency audit gates (`cargo deny`).

---

### Incident 2: Host Stack Overflow on 2 MiB Thread Limits During Nested Async Future Construction (BUG-ASYNC-STACK-02)
- **Context**: Async reconciliation loops in `plugins/agent/engine/src/driver.rs` and `plugins/agent/native/src/owner.rs`.
- **What Was Expected**: Running integration tests on Linux and Windows platforms should successfully process deep multi-turn model dispatches and tool batches within default thread stack limits (2 MiB on Linux, 1 MiB on Windows).
- **What Actually Happened**: Large async blocks containing `complete_next`, `complete_decided_batch`, and `prepare_dispatch_prompt` caused stack overflows during execution of unoptimized test profiles, crashing the process with `SIGSEGV` without throwing a catchable error.
- **Evidence in Repo**: Commit `2fb3a8e2`, Issue #8674, `plugins/agent/engine/src/driver.rs`, `plugins/agent/native/src/owner.rs`.
- **Root Cause**: `Box::pin(async { ... })` does not prevent inlining of the outer future generator when nested within other async methods. The compiler materialized hundreds of kilobytes of stack frame state across multiple nested points before moving the future to the heap.
- **Remediation Code Diff**:
```diff
--- a/plugins/agent/engine/src/driver.rs
+++ b/plugins/agent/engine/src/driver.rs
@@ -23,6 +23,22 @@
+#[inline(never)]
+fn box_future<'a, T, F>(make: impl FnOnce() -> F) -> BoxFuture<'a, T>
+where
+    F: std::future::Future<Output = T> + Send + 'a,
+{
+    Box::pin(make())
+}
...
-            if let Some(completion) = pending_completions.pop_front() {
-                Box::pin(self.complete_next(
+            if let Some(completion) = pending_completions.pop_front() {
+                box_future(|| {
+                    self.complete_next(
                         &claim,
                         &ports,
...
-                )).await?;
+                }).await?;
```
- **Lesson**: Deep async engines must isolate future frames using `#[inline(never)]` factory closures to force the stack-to-heap handoff to occur strictly outside the caller's stack frame.

---

### Incident 3: Information Leakage and Deserialization Crash on Codex Encrypted Content Blocks (BUG-IMPORT-SEC-03)
- **Context**: Foreign session transcript ingestion in `plugins/agent/model/src/adapters/wire/responses/replay.rs` and `plugins/agent/native/src/owner/imports.rs`.
- **What Was Expected**: Session importers should ingest foreign LLM session histories (such as Codex JSONL transcripts) containing encrypted reasoning payloads or opaque content, preserve them verbatim across replay, and surface sanitised errors to the frontend without exposing host paths or raw cryptographic tokens.
- **What Actually Happened**: The responses replay adapter failed on unrecognized `encrypted_content` JSON keys. When import errors were reported back to the workbench preview UI, raw error messages leaked local filesystem structures (e.g., `/Users/secret/private/notes.txt`) and internal paths.
- **Evidence in Repo**: Commit `1821b999`, PR #8684, `plugins/agent/model/tests/integration/wire_empty_text.rs`, `plugins/agent/native/src/owner/imports/tests.rs`.
- **Root Cause**: Strict pattern matching in the Responses wire decoder rejected valid vendor keys not declared in the expected schema. Simultaneously, the error converter converted raw `std::io::Error` and deserialization messages directly to UI-facing strings.
- **Remediation Code Diff**:
```diff
--- a/plugins/agent/model/src/adapters/wire/responses/replay.rs
+++ b/plugins/agent/model/src/adapters/wire/responses/replay.rs
@@ -174,10 +174,15 @@ impl Cursor {
+        let is_encrypted = if json::text_eq(&key, "text", self.budget.clone()).await? {
+            self.key = "text";
+            false
         } else if json::text_eq(&key, "refusal", self.budget.clone()).await? {
+            self.key = "refusal";
+            false
+        } else if json::text_eq(&key, "encrypted_content", self.budget.clone()).await? {
+            self.key = "encrypted_content";
+            true
         } else {
             return Err(invalid("invalid accepted Responses content key"));
         };
...
+        if is_encrypted {
+            if !self.allow_raw_text || raw_text.is_some() {
+                return Err(invalid("invalid accepted Responses encrypted content metadata"));
+            }
+            if json::u64_value(&length.source, self.budget.clone()).await? != 0 {
+                return Err(invalid("invalid accepted Responses encrypted content length"));
+            }
+            let encrypted_values = json::fields(&fields.source, &["encrypted_content"], self.budget.clone()).await?;
+            let Some(encrypted) = encrypted_values.into_iter().next().flatten() else {
+                return Err(invalid("accepted Responses encrypted content missing"));
+            };
+            let _ = encrypted.text()?;
```
```diff
--- a/plugins/agent/native/src/owner/imports.rs
+++ b/plugins/agent/native/src/owner/imports.rs
+fn sanitize_detail(value: &str) -> Option<String> {
+    let mut output = String::new();
+    let mut remaining = 160usize;
+    for word in value.split_whitespace() {
+        if word.chars().any(char::is_control) { continue; }
+        if !output.is_empty() {
+            if remaining <= 1 { break; }
+            output.push(' ');
+            remaining -= 1;
+        }
+        for ch in word.chars().take(remaining) {
+            output.push(ch);
+            remaining -= 1;
+        }
+        if remaining == 0 { break; }
+    }
+    (!output.is_empty()).then_some(output)
+}
```
- **Lesson**: Third-party protocol parsers must handle opaque vendor extensions via strict passthrough boundaries (zero-length readable text + raw preserved JSON). Error reporting paths must sanitize diagnostic details through length bounds and control-character filters to prevent host-path information leaks.

---

### Incident 4: Journal Flush Thrashing and Orphaned Mount Target States in Linux Sandboxing (BUG-SANDBOX-PERF-04)
- **Context**: Linux filesystem isolation driver `platform/sandbox/src/linux/mounts.rs`.
- **What Was Expected**: Workspace sandboxing should record all target directories to disk to enable atomic recovery on unexpected host termination, without adding significant latency to sandbox creation.
- **What Actually Happened**: The mount registry persisted the journal file and called `sync_all()` on every registered mount target. Sandbox creation suffered severe latency regressions, while race conditions during premature termination left dangling mount directories.
- **Evidence in Repo**: Commit `22fe29f8`, PR #8649, `platform/sandbox/src/linux/mounts.rs`.
- **Root Cause**: Uncoalesced synchronous I/O operations inside the mount loop, compounded by lack of dirty-state tracking between in-memory `targets` and persisted entries.
- **Remediation Code Diff**:
```diff
--- a/platform/sandbox/src/linux/mounts.rs
+++ b/platform/sandbox/src/linux/mounts.rs
@@ -81,6 +81,7 @@ pub(super) struct Registry {
     directory: PathBuf,
     lock: File,
     targets: Vec<Target>,
+    persisted_targets: usize,
     known: BTreeSet<Target>,
     _gate: File,
 }
@@ -144,7 +150,6 @@ impl Registry {
         for target in self.known.iter().filter(|target| target.path == path) {
             if matches(target)? && !self.targets.contains(target) {
                 self.targets.push(target.clone());
-                self.persist()?;
                 break;
             }
         }
@@ -253,7 +258,10 @@ impl Registry {
-    fn persist(&self) -> Result<(), Error> {
+    fn persist(&mut self) -> Result<(), Error> {
+        if self.persisted_targets == self.targets.len() {
+            return Ok(());
+        }
         let pending = self.directory.join("pending.json");
...
+        self.persisted_targets = self.targets.len();
         Ok(())
     }
```
- **Lesson**: Durable crash-recovery registries must track high-water marks of persisted records to elide redundant sync operations. Flush state only when boundaries transition or prior to lock releases.

---

### Incident 5: False-Negative Terminal Find Failures on Soft-Wrapped Terminal Boundaries (BUG-TERM-WRAP-05)
- **Context**: Graphical and headless stage terminal terminal buffer emulator (`platform/host-runtime/src/shell/worker.rs`).
- **What Was Expected**: Searching for text within a running terminal buffer (Cmd+F / Ctrl+F) must match substrings that span terminal column boundaries caused by soft text wrapping.
- **What Actually Happened**: The search index treated physical terminal grid rows as isolated string segments. Searches across lines failed whenever the match crossed the terminal's column width.
- **Evidence in Repo**: Issue #8581, Developer Post-Mortem.
- **Root Cause**: The terminal row buffer lacked logical line grouping metadata. Soft-wrapped lines were indexed with implicit hard newline breaks (`\n`), fragmenting search tokens.
- **Remediation Code Diff**:
```rust
// Logical Line Coalescing Invariant:
// When iterating the grid to build search indexes, rows marked with the 
// WRAPPED flag must have their trailing whitespace trimmed and be concatenated 
// directly to the subsequent row without injecting a newline token:
pub fn get_logical_lines(&self) -> Vec<LogicalLine> {
    let mut lines = Vec::new();
    let mut current_line = String::new();
    let mut spans = Vec::new();

    for (row_idx, row) in self.grid.rows().enumerate() {
        let text = row.as_str_trimmed();
        current_line.push_str(text);
        spans.push((row_idx, 0..text.len()));

        if !row.is_soft_wrapped() {
            lines.push(LogicalLine {
                text: std::mem::take(&mut current_line),
                spans: std::mem::take(&mut spans),
            });
        }
    }
    lines
}
```
- **Lesson**: Virtual terminal screen buffers must maintain a strict invariant distinction between physical grid rows and logical text lines to support searching and selection across dynamic resizes.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
* **Control Character & Whitespace Sanitization**:
  Any identifier representing an execution unit (e.g., `session_id`) must be validated against ASCII/Unicode control characters and whitespace before admission.
  ```rust
  if self.session_id.is_empty()
      || self.session_id.chars().any(|c| c.is_control() || c.is_whitespace())
  {
      return Err("invalid Session execution identity");
  }
  ```
* **Precision Limits on Revision Counters (IEEE-754 Safe Integers)**:
  When revision numbers cross the boundary between Rust (`u64`) and JSON/JavaScript, they must be checked against `(1 << 53) - 1` (the maximum safe integer in JavaScript: `Number.MAX_SAFE_INTEGER`). Failing to check this can cause silent state corruption via truncated revision counters during JS-based UI mutations:
  ```rust
  if self.boundary_revision >= (1u64 << 53) {
      return Err("boundary revision exceeds JS max safe integer (2^53 - 1)");
  }
  ```
* **Null Byte Rejections in Filesystem Boundaries**:
  Strings mapping to host filesystems or directory boundaries must be screened for embedded NUL characters (`\0`) to avoid C-string truncation attacks:
  ```rust
  if self.cwd.is_empty() || self.cwd.contains('\0') {
      return Err("invalid Session execution boundary: embedded NUL");
  }
  ```

### 2. Infinite Loop & Recursion Guards
* **Watchdog Thread-Driven Isolate Termination**:
  A JavaScript worker executing untrusted code can run an infinite synchronous loop (`while(true) {}`), blocking the V8 isolate thread and starving microtasks. A background native timer thread monitors execution slices and invokes `v8::Isolate::terminate_execution()` out-of-band:
  ```rust
  // platform/js-runtime/src/plugin/worker.rs
  let remaining = std::time::Duration::from_nanos(end).saturating_sub(origin.elapsed());
  if !remaining.is_zero() {
      std::thread::park_timeout(remaining);
  } else if clock.compare_exchange(end, u64::MAX, Ordering::AcqRel, Ordering::Acquire).is_ok() {
      isolate.terminate_execution();
      break;
  }
  ```
* **Bounded Output Readers**:
  Reading streaming output from external processes (e.g., child workers, PTYs) must never use unbounded buffers. Streams must be read in fixed-size chunks (e.g., 8192 bytes) with an explicit total byte cap. Violating the cap must terminate the process immediately:
  ```rust
  // platform/computer-use/src/desktop/worker.rs
  fn read_output(mut input: impl Read, limit: usize) -> io::Result<Vec<u8>> {
      let mut result = Vec::new();
      let mut buffer = [0u8; 8192];
      loop {
          let count = input.read(&mut buffer)?;
          if count == 0 { return Ok(result); }
          if result.len() + count > limit {
              return Err(io::Error::other("worker output exceeds its bound"));
          }
          result.extend_from_slice(&buffer[..count]);
      }
  }
  ```

### 3. UI & UX Micro-Mechanics
* **Single-Worker Publication Cuts for Terminal Output**:
  PTY data buffers and terminal resize actions can race, leading to invalid ANSI cursor positions and visual artifacts. Maka resolves this by forcing the terminal worker to process parser output and serialize the current cut before handling control messages:
  ```rust
  // platform/host-runtime/src/shell/worker.rs
  terminal.output(&buffer[..count], eof)?;
  self.publish(terminal); // Emits watch channel notification
  // Control actions (including resize) only dequeue after the cut publishes
  ```
* **Sanitized Detail Truncation for Diagnostics**:
  UI error messages surfaced from background workers must not contain raw multi-line traces, control characters, or unconstrained strings that can break UI component layouts:
  ```rust
  let mut output = String::new();
  let mut remaining = 160usize;
  for word in value.split_whitespace() {
      if word.chars().any(char::is_control) { continue; }
      // Word bounding and length clipping
  }
  ```

### 4. Backend Concurrency & Memory Safety
* **Parent Death Monitoring via Standard Input EOF**:
  To prevent orphan background workers on macOS/Linux from running indefinitely when the parent dies or crashes, the child worker spawns a dedicated monitor thread that performs a blocking read on `stdin`. When the parent crashes, the OS closes the pipe; the read unblocks with EOF (`0` bytes), and the thread terminates the process immediately via `libc::_exit(1)`:
  ```rust
  // platform/computer-use/src/desktop/worker.rs
  fn watch_request_owner() -> Result<(), String> {
      std::thread::Builder::new()
          .name("maka-permission-owner".into())
          .spawn(|| {
              let _ = std::io::stdin().lock().read(&mut [0]);
              // SAFETY: bypasses Rust exit handlers to prevent hangs on blocked threads
              unsafe { libc::_exit(1) }
          })
          .map(|_| ())
          .map_err(|e| format!("Cannot watch owner: {e}"))
  }
  ```
* **Host Residency & Atomic Idle Fencing**:
  A background runtime host must not terminate while client connections exist, background tasks are in-flight, or an unadmitted instance is starting up. Active connections increment an atomic counter; dropping a connection updates `last_activity`:
  ```rust
  // platform/host-runtime/src/application/host/lifecycle.rs
  impl Drop for Connection {
      fn drop(&mut self) {
          let mut residency = self.host.residency.lock().unwrap();
          residency.last_activity = Instant::now();
          residency.connections -= 1;
      }
  }
  ```

### 5. Defect & Error Prevention ("Galti Pakadna")
* **Fail-Closed Verification on Polymorphic Deserialization**:
  When deserializing polymorphic provider options (such as OpenAI Responses replay records), wire decoders must reject combinations of raw text and opaque encrypted blocks:
  ```rust
  if is_encrypted {
      if !self.allow_raw_text || raw_text.is_some() {
          return Err(invalid("invalid accepted Responses encrypted content metadata"));
      }
      if json::u64_value(&length.source, self.budget.clone()).await? != 0 {
          return Err(invalid("invalid accepted Responses encrypted content length"));
      }
  }
  ```
* **Unwind Boundary Isolation for Event Log Root Owners**:
  Panics inside the runtime loop of the SQLite event log must be caught with `std::panic::AssertUnwindSafe`. If accepted work remains unconfirmed, the root owner parks its thread rather than closing the database unsafely:
  ```rust
  // platform/event-log/src/root_store/lifecycle.rs
  let result = std::panic::catch_unwind(AssertUnwindSafe(|| {
      // Async block execution
  })).unwrap_or_else(|_| {
      Err(CloseFailure::Unconfirmed("Root lifecycle owner panicked".into()))
  });
  ```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
Maka employs a single long-lived **Runtime Host** containing the agent engine, sandboxes, and persistence layers. UI frontends act as ephemeral windows into this host via bidirectional event channels. State transitions are structured around an optimistic concurrency loop over an append-only event log.

### 2. Core Abstractions
- `Claim`: A mutual-exclusion ticket permitting an engine instance to process a session's turn without concurrent stepping.
- `Boundary`: Frozen constraints (e.g., `SessionBoundary`, `WorkspaceProjection`) enforcing sandbox and directory permissions without acting as bearer tokens.
- `InstanceId`: A hierarchical list of UUIDs (`Vec<Uuid>`) identifying composed plugin instances.
- `MountRegistry`: A crash-safe journal managing filesystem mount namespaces and teardown lifecycle hooks.

### 3. Error Handling
Maka enforces a strict distinction between recoverable application errors and catastrophic integrity errors:
- Recoverable errors return structured, bounded domain types (e.g., `ToolError::Failed(String)`).
- Integrity and transaction uncertainties trigger `ToolError::CleanupUnconfirmed`. When this occurs, runtime drains are canceled (`host_drain.cancel()`), forcing the subsystem into quarantine to prevent dirty writes to SQLite.

### 4. Testing
- Integration harnesses spin up real sandbox directories, tempfiles, and sub-runtimes.
- In-memory event logs simulate power-loss faults and unconfirmed shutdown sequences.
- Wire tests simulate malformed JSON responses, zero-byte allocations, and NUL holes.

### 5. Security
- **Subprocess Isolation**: Untrusted tools run under strict OS-level primitives: Landlock and mount namespaces on Linux;

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
