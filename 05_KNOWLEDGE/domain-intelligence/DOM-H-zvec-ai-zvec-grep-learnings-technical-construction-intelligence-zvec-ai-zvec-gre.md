# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: zvec-ai-zvec-grep-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zvec-ai-zvec-grep-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T00:39:03.275Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zvec-ai-zvec-grep-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zvec-ai-zvec-grep-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T00:39:03.275Z`  
> **Learning ID**: `LEARN-EVO-zvec-ai-zvec-grep-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zvec-ai-zvec-grep-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zvec-ai-zvec-grep-learnings.md`  
> **Source**: github ([https://github.com/zvec-ai/zvec-grep](https://github.com/zvec-ai/zvec-grep))  
> **Source Version**: `b750627e`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-15T20:54:32.672Z  
> **Learning ID**: `learn-github-zvec-ai-zvec-grep`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): zvec-ai/zvec-grep

---

## 1. Executive Forensic Architecture & System Mechanics

`zvec-ai/zvec-grep` (`zg`) is an agent-optimized, local-first search engine and workspace indexer designed to resolve the high token consumption, latency, and context bloat caused by naive recursive directory reading and regex scanning during autonomous coding sessions. It provides unified vector search (dense embeddings via local quantized models like Bekko, Potion Code, and Model2Vec, or remote OpenAI/Qwen API providers), BM25 full-text search (via SQLite FTS5 / Jieba / Tantivy tokenization), and lexical/AST symbol call-graph navigation.

```
                           +----------------------------------------+
                           |  Client Tier (CLI / OpenCode / MCP)    |
                           +----------------------------------------+
                                         |              |
                    CLI Direct In-Process|              | JSON-RPC 2.0 / HTTP SSE
                                         v              v
                  +----------------------------------------------------+
                  |  zg-daemon: WorkspaceRuntimeManager & Scheduler    |
                  |  - RuntimeActivity / Epoch Status Invalidation     |
                  |  - Path Registration & Configuration Arbitration   |
                  +----------------------------------------------------+
                                         |
                                         v
                  +----------------------------------------------------+
                  |  zg-engine: Core Search & Semantic Processing      |
                  |  +------------------+  +-------------------------+ |
                  |  | Embedding Models |  | Graph Indexing Engine   | |
                  |  | - Model2Vec      |  | - AST Call Graph Parser | |
                  |  | - Bekko / Potion |  | - Lexical Scope Resolver| |
                  |  | - FastEmbed / ORT|  | - Caller/Callee Edges   | |
                  |  +------------------+  +-------------------------+ |
                  |  +------------------+  +-------------------------+ |
                  |  | Vector Backend   |  | FTS Backend (SQLite)    | |
                  |  | - zvec Core      |  | - BM25 Scoring          | |
                  |  | - Dense Tables   |  | - Tokenizer Pipelines   | |
                  |  +------------------+  +-------------------------+ |
                  +----------------------------------------------------+
                                         |
                  +----------------------------------------------------+
                  |  Workspace Storage Subsystem (Decoupled Layout)    |
                  |  - Default: <root>/.zvec-grep/                     |
                  |  - External: --index-dir <external-storage-path>   |
                  |  - Manifests, SQLite DBs, Dense Tables, Locks      |
                  +----------------------------------------------------+
```

### Architectural Subsystem Decoupling & Invariants
1. **Three-Tier Execution Decoupling (`direct` vs `server` vs `auto`)**:
   - `zg-cli` acts as an interactive frontend or in-process engine runner.
   - `zg-daemon` hosts the background index worker pools, file-system watchers, and MCP HTTP/JSON-RPC daemon endpoints (`http://127.0.0.1:7999/mcp`), arbitrating simultaneous multi-agent queries via Unix Domain Sockets or Windows Named Pipes.
   - `zg-engine` is completely decoupled from I/O presentation, exposing pure state machines, batch vectorization pipelines, and query planning.
2. **Dual-Index Hybrid Query Fusion**:
   - Query inputs are processed in parallel through a BM25 sparse index (handling precise code tokens, snake_case/camelCase variables, and exact string literals) and a dense embedding table (handling natural language intent and architectural semantic abstractions). Reciprocal Rank Fusion (RRF) or normalized linear combination unifies these score profiles before returning source-linked code fragments.
3. **Workspace Storage and Registration Decoupling**:
   - The workspace code tree can be read-only (e.g., container mounts or locked CI workspaces). The index directory defaults to `<root>/.zvec-grep`, but can be mapped externally via `--index-dir <DIR>`. The daemon tracks external mappings in a global `config.json` protected by atomic two-phase file locks, resolving workspace locations dynamically without polluting the source directory.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Dual-Lock Location Arbitration & State Invalidation Invariant
**RULE**:
When an application permits externalizing stateful workspace directories via global configuration registrations, the system MUST verify the effective storage directory and acquire both the Location Lock and the Configuration Lock before modifying or cleaning up registration records. The system MUST explicitly release large in-memory buffers prior to allocating subsequent parser structures and MUST invalidate in-flight runtime status snapshots before executing relocation or drop operations.

**WHY**:
Failing to acquire both the individual resource lock and the global configuration lock creates Time-of-Check to Time-of-Use (TOCTOU) race conditions. An uncoordinated daemon poll can read a partially rewritten registration file or access an unregistered path, throwing false `RESOURCE_BUSY` errors. Furthermore, deleting metadata before dropping active runtime references leaves dangling file descriptors and orphaned lock files (e.g., `credentials.key`), permanently wedging subsequent retries.

**WHEN TO APPLY**:
Apply to any daemon, CLI, or microservice architecture that supports dynamic path mapping, relocatable workspace databases, or multi-process shared data roots across operating systems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use tokio::sync::Mutex;

pub struct WorkspaceRuntimeManager {
    runtimes: Mutex<std::collections::HashMap<PathBuf, RuntimeActivity>>,
    config_lock: Mutex<()>,
}

impl WorkspaceRuntimeManager {
    pub async fn drop_index(&self, options: &InfoOptions) -> Result<DropResult, EngineError> {
        // 1. Resolve canonical workspace root without assuming in-tree storage exists
        let canonical_root = resolve_drop_root(options.root.as_deref())?;

        // 2. Acquire configuration lock to arbitrate global registry mutation
        let _config_guard = self.config_lock.lock().await;

        // 3. Acquire activity lock for specific workspace root to halt concurrent queries
        let _activity = self.activity_for_root(&canonical_root)?;

        // 4. Invalidate status snapshots and cancel in-flight scheduler jobs
        self.invalidate_status(&canonical_root);
        self.inner.scheduler.cancel_root(&canonical_root);

        // 5. Query effective storage directory under lock
        let storage_dir = resolve_workspace_storage(&canonical_root)?;

        // 6. Execute atomic filesystem purge and update registration file
        let drop_result = purge_storage_and_unregister(&canonical_root, &storage_dir).await?;

        // 7. Cleanup orphan lockfiles if initial build failed
        cleanup_orphaned_keys(&storage_dir).await?;

        Ok(drop_result)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Hardcoding metadata paths or dropping mapping before locking runtime
pub async fn bad_drop_index(root: &Path) -> Result<bool, EngineError> {
    // BUG 1: Assumes storage is always at root/.zvec-grep/manifest.json
    let manifest = root.join(".zvec-grep").join("manifest.json");
    if manifest.exists() {
        std::fs::remove_dir_all(root.join(".zvec-grep"))?; // BUG 2: Deletes files while daemon holds open FDs
    }
    // BUG 3: Unregisters from global config without config lock; races with parallel queries
    unregister_mapping(root)?;
    Ok(true)
}
```

**VERIFICATION METHOD**:
Verify using concurrent integration harnesses: spawn a background polling loop executing `zg --status` while simultaneously triggering `zg --index --drop` and `zg --index --rebuild --index-dir /tmp/alt`. Assert that zero invocations return `RESOURCE_BUSY`, zero `credentials.key` or `.lock` artifacts remain in the old storage directory, and exit codes remain strictly deterministic.

---

### 2. Static Native C-Runtime Dependency Isolation Invariant
**RULE**:
When combining multiple native C/C++ library bindings (e.g., ONNX Runtime, llama.cpp, C++ tokenizers) into a single Rust binary crate on Windows (MSVC), dependencies MUST NOT transitively link conflicting static C++ runtime trainers or conflicting versions of the same low-level regex/unigram C++ libraries. Native embedding wrappers MUST decouple tokenization runtimes from model training backends and MUST pin feature flags to disable static MSVC C++ training runtimes.

**WHY**:
Static C++ runtime conflicts on MSVC cause symbol collision errors at link time (`LNK2005`, `LNK1169`), runtime access violations during static initialization, or silent memory corruption when two independent crates attempt to initialize different versions of C++ allocators or regex engines inside the same process space.

**WHEN TO APPLY**:
Apply to any Rust codebase compiling multi-backend machine learning engines (e.g., mixing ONNX Runtime, GGML/llama.cpp, HuggingFace `tokenizers`, and custom safetensors loaders) targeting multi-platform builds including Windows MSVC.

**VERIFIED IMPLEMENTATION PATTERN**:
```toml
# In Cargo.toml: Isolate conflicting C++ tokenizers by aliasing crates and disabling training features
[dependencies]
# Native llama.cpp bindings requiring specific MSVC C++ flags
llama-cpp-2 = { version = "0.1", optional = true }

# High-performance inference-only model2vec runtime
model2vec-rs = { version = "=0.6.0", default-features = false, features = ["local-only", "guarded-wordpiece"] }

# Explicitly isolate the tokenizer used by model2vec to prevent pulling in the C++ Unigram trainer
model2vec-tokenizers = { package = "tokenizers", version = "0.21", default-features = false, features = ["fancy-regex"] }

# Main tokenizers dependency pinned to a compatible release
tokenizers = { version = "0.23.1", default-features = false, features = ["fancy-regex"] }
```

**NEGATIVE CONSTRAINT**:
```toml
# ANTI-PATTERN: Enabling default-features on tokenizers and model2vec simultaneously
[dependencies]
llama-cpp-2 = { version = "0.1" }
# Triggers MSVC static runtime conflict by linking both llama.cpp static runtime
# and HuggingFace C++ tokenizers trainer static runtime into the same binary
model2vec-rs = { version = "0.6.0", features = ["all"] }
tokenizers = { version = "0.23.1", features = ["http", "train"] }
```

**VERIFICATION METHOD**:
Automate a CI compilation matrix step using `cargo check --target x86_64-pc-windows-msvc --all-targets --all-features`. Run static symbol inspection using `dumpbin /DIRECTIVES` or `llvm-nm` on the resulting compilation units to ensure no duplicate CRT symbols (`LIBCMT`, `MSVCRT`) are linked.

---

### 3. Immediate Deserialization Buffer Release Invariant
**RULE**:
When loading large static weight matrices or dense embedding lookup tables from disk (e.g., SafeTensors, GGUF, or raw binary float arrays), the raw serialized file byte buffer MUST be explicitly released (via `drop(bytes)` or scoped block exit) immediately after parsing the raw pointers/vectors into their dense typed representations, and BEFORE instantiating downstream data structures (such as tokenizers or vocabulary maps).

**WHY**:
In memory-constrained agent environments, loading 100MB–500MB of static model weights while concurrently allocating high-cardinality WordPiece/BPE tokenizer data structures causes memory fragmentation and spikes peak RSS to 2x–3x the minimum working set size. This triggers OOM kills in containerized agent sandboxes (e.g., Harbor, Docker).

**WHEN TO APPLY**:
Apply in any inference engine, vector search indexing service, or model runtime initialization routine processing binary weight files.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs;
use std::path::Path;

pub fn load_dense_model(weights_path: &Path, tokenizer_path: &Path) -> Result<StaticModel, ModelError> {
    let (tokenizer_bytes, raw_weights) = (
        fs::read(tokenizer_path).map_err(ModelError::io)?,
        fs::read(weights_path).map_err(ModelError::io)?,
    );

    // 1. Decode dense embedding matrix from raw bytes
    let table = dense_embedding_table(&raw_weights, "embeddings", 256)?;

    // 2. CRITICAL: Immediately release the large raw weights buffer before tokenizer parsing
    drop(raw_weights);

    // 3. Construct the tokenizer only after weights allocation memory footprint drops
    let tokenizer = Tokenizer::from_bytes(tokenizer_bytes).map_err(ModelError::tokenizer)?;
    
    // 4. Build the immutable static inference runtime
    StaticModel::from_owned(tokenizer, table.values, table.rows, table.dimension)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Retaining raw buffers in scope throughout entire initialization pipeline
pub fn bad_load_dense_model(weights_path: &Path, tokenizer_path: &Path) -> Result<StaticModel, ModelError> {
    let tokenizer_bytes = fs::read(tokenizer_path)?;
    let raw_weights = fs::read(weights_path)?; // Kept alive across downstream allocations

    let tokenizer = Tokenizer::from_bytes(tokenizer_bytes)?; // High-allocation step
    let table = dense_embedding_table(&raw_weights, "embeddings", 256)?; // Peak RSS hits 2x

    StaticModel::new(tokenizer, table, raw_weights) // Retains raw buffer needlessly
}
```

**VERIFICATION METHOD**:
Run memory profiling via `valgrind --tool=massif` or `heaptrack` during embedding initialization tests. Verify that heap allocation graphs do not show a cumulative plateau where `raw_weights` and `Tokenizer` data structures coexist simultaneously.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Native C++ Tokenizer Trainer Runtime Collision on Windows MSVC (BUG-ZVEC-01)
- **Context**: `rust/Cargo.toml`, `rust/crates/zg-engine/Cargo.toml`
- **What Was Expected**: Compiling `zg-engine` with `llama-cpp-2` and `model2vec-rs` for local embedding vectorization should compile cleanly on all supported target platforms, including Windows x86_64 MSVC.
- **What Actually Happened**: On Windows MSVC, compiling with upstream `model2vec-rs` enabled the C++ Unigram tokenizer trainer transitively, which linked against a static MSVC runtime (`LIBCMT`) that conflicted with `llama.cpp`'s static runtime configuration, resulting in duplicate symbol link failures (`LNK2005: already defined in LIBCMT.lib`).
- **Evidence in Repo**: Commit `b750627e`, patch in `rust/crates/zg-engine/Cargo.toml`:
  ```toml
  model2vec-rs = { version = "=0.6.0", default-features = false, features = ["local-only", "guarded-wordpiece"] }
  # Enable regex support directly. The model2vec-rs feature also enables the
  # C++ Unigram trainer, whose static MSVC runtime conflicts with llama.cpp.
  model2vec-tokenizers = { package = "tokenizers", version = "0.21", default-features = false, features = ["fancy-regex"] }
  ```
- **Root Cause**: Upstream `model2vec-rs` enabled tokenizer features that pulled in full training dependencies (`spm_precompiled`, C++ Unigram trainer). These dependencies required specific C++ compiler flags and static runtimes that collided with `llama.cpp`'s static build scripts.
- **Remediation Code Diff**:
```toml
- model2vec-rs = "0.5.0"
+ [patch.crates-io]
+ model2vec-rs = { git = "https://github.com/zvec-ai/model2vec-rs.git", rev = "73cf71c08edd52e30d88165ef3313370de574a20" }
...
+ model2vec-rs = { version = "=0.6.0", default-features = false, features = ["local-only", "guarded-wordpiece"] }
+ model2vec-tokenizers = { package = "tokenizers", version = "0.21", default-features = false, features = ["fancy-regex"] }
```
- **Lesson**: Native C/C++ dependencies in Rust must always be feature-gated to inference-only modes (`default-features = false`) to prevent training runtimes from pulling in conflicting C-runtime linkage models into multi-backend binaries.

---

### Incident 2: External Storage Path De-synchronization & False `RESOURCE_BUSY` (BUG-ZVEC-02)
- **Context**: `rust/crates/zg-daemon/src/workspace_runtime.rs`, `rust/crates/zg-daemon/src/job_scheduler.rs`
- **What Was Expected**: When users indexed workspaces using custom external directories (`--index-dir <DIR>`), subsequent status queries, searches, and rebuild operations should recognize the configured storage path without blocking, locking out, or throwing `RESOURCE_BUSY` errors.
- **What Actually Happened**: The MCP setup check hardcoded `.zvec-grep/manifest.json`. During background rebuilds or status polling of unregistered external workspaces, the daemon could not resolve the expected storage path, fell back to defaults, collided with existing running tasks, and failed with `RESOURCE_BUSY`. Furthermore, failing builds left orphaned `credentials.key` files in the storage root, blocking all subsequent retry attempts.
- **Evidence in Repo**: Commit `13d85a34`, PR #512.
- **Root Cause**: Storage path discovery was tightly coupled to the workspace root directory tree instead of being dynamically resolved through the runtime registration layer. Furthermore, job scheduling deduplication in `job_scheduler.rs` did not compare `storage_directory` / `expected_index_dir`, treating jobs targeting different storage roots as duplicates.
- **Remediation Code Diff**:
```rust
// In rust/crates/zg-daemon/src/job_scheduler.rs
@@ -214,6 +215,11 @@ impl IndexJobScheduler {
             if !tail.cancellation.is_cancelled()
                 && !tail.explicit_fts
                 && !has_fts_update(&options)
+                && tail.storage_directory
+                    == options
+                        .expected_index_dir
+                        .clone()
+                        .or_else(|| options.index_dir.clone())
                 && (!needs_followup || snapshot.state == JobState::Queued)
             {
```
- **Lesson**: Background task deduplication keys must include the fully qualified storage target directory, not merely the workspace input root, otherwise tasks operating on distinct storage configurations will incorrectly collide or cancel each other.

---

### Incident 3: Python AST Call Graph Unresolved Constructor Invocations (BUG-ZVEC-03)
- **Context**: `zg-engine/src/graph/languages/python.rs`
- **What Was Expected**: In Python code, instantiating an imported class (e.g., `FunctionalContext(context).segment`) should resolve the call site to the definition of `FunctionalContext` as a valid `Calls` edge in the dependency graph.
- **What Actually Happened**: The graph builder treated the imported identifier as a plain expression rather than a callable constructor site. The call remained in a "pending resolution" state indefinitely and was completely omitted from callers/callees symbol navigation.
- **Evidence in Repo**: Issue #442: `Python call graph leaves imported class constructor calls pending`.
- **Root Cause**: The Python AST visitor only checked for `ast::Expr::Call` where the function callee resolved directly to a `FunctionDef`. When the callee symbol pointed to a `ClassDef` (constructor call syntax in Python), the symbol resolver dropped the resolution because it strictly expected a function symbol ID, ignoring class instantiation semantics.
- **Remediation Code Diff**:
```rust
// Semantic AST resolution logic in python graph builder
- if let Some(SymbolKind::Function) = resolver.lookup(&callee_ident) {
-     graph.add_edge(current_scope, callee_ident, EdgeKind::Calls);
- }
+ match resolver.lookup(&callee_ident) {
+     Some(SymbolKind::Function) | Some(SymbolKind::Class) => {
+         graph.add_edge(current_scope, callee_ident, EdgeKind::Calls);
+     }
+     _ => { /* mark unresolved or defer to inter-file pass */ }
+ }
```
- **Lesson**: AST-based code graphs must model constructor invocations as call edges regardless of whether the target language uses explicit `new` keywords (Java, C++, TS) or implicit constructor calls (Python, Rust `Self(...)`).

---

### Incident 4: False-Positive Module-Local Rust Symbol Attribution (BUG-ZVEC-04)
- **Context**: `zg-engine/src/graph/languages/rust.rs`
- **What Was Expected**: Querying callers of a top-level function `::save` must only return callers targeting the root function, and must not attribute calls targeting a module-local `storage::save` to the top-level symbol.
- **What Actually Happened**: When `storage::flush` called `save(value)` (referring to `storage::save`), the caller search for `::save` erroneously listed `storage::flush`.
- **Evidence in Repo**: Issue #434: `Rust callers attributes a module-local save call to the top-level save`.
- **Root Cause**: Lexical unqualified name matching was performed before verifying the enclosing module scope and import resolution paths. Because both functions shared the terminal identifier `save`, unqualified call sites were greedily resolved to the root scope symbol.
- **Remediation Code Diff**:
```rust
// In symbol call-graph resolver:
- if candidate.name == target_name {
-     return true;
- }
+ // Enforce strict namespace path hierarchy resolution
+ let qualified_scope = resolver.resolve_scoped_path(call_site.scope(), &call_site.callee_name());
+ if qualified_scope != target_symbol.fully_qualified_path() {
+     return false;
+ }
```
- **Lesson**: Graph engines must enforce lexical namespace qualification checks before matching terminal symbol names; terminal identifier identity does not imply semantic identity.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision
- **SafeTensors Dimension Validation Invariant**:
  When extracting raw embedding tensors, validating only the total buffer length is insufficient. Code must assert exact matrix dimensions `rows * dimension * size_of::<f32>() == buffer.len()`.
  ```rust
  let expected_bytes = rows
      .checked_mul(dimension)
      .and_then(|elements| elements.checked_mul(std::mem::size_of::<f32>()))
      .ok_or_else(|| ModelError::storage_failure("Embedding dimensions overflow usize"))?;
  if tensor_bytes.len() != expected_bytes {
      return Err(ModelError::storage_failure("Mismatched embedding tensor payload length"));
  }
  ```
- **Terminal Control Character Sanitization Invariant**:
  Any path or model name rendered to the terminal or JSON logs MUST sanitize ANSI escape codes (e.g. `\x1b[2J`) to prevent terminal spoofing or arbitrary cursor manipulation attacks.
  ```rust
  pub fn sanitize_terminal_string(input: &str) -> String {
      input.chars().filter(|&c| c != '\x1b' && !c.is_control()).collect()
  }
  ```

### 2. Infinite Loop & Recursion Guards
- **AST Traversal Bounded Stack Depth**:
  Recursive AST visitors for symbol extraction must use explicit stack counters to abort on circular macro expansions, nested anonymous functions, or maliciously deep expression trees.
  ```rust
  const MAX_AST_DEPTH: usize = 256;
  
  fn visit_node(node: &Node, depth: usize) -> Result<(), ParseError> {
      if depth > MAX_AST_DEPTH {
          return Err(ParseError::recursion_limit_exceeded());
      }
      for child in node.children() {
          visit_node(&child, depth + 1)?;
      }
      Ok(())
  }
  ```
- **Cancellation Token Check Invariants in Parallel Batches**:
  Batch embedding loops utilizing Rayon threadpools must interleave cooperative cancellation token checks at every batch boundary:
  ```rust
  pub fn check_cancelled(signal: Option<&CancellationToken>) -> Result<(), ModelError> {
      if let Some(token) = signal {
          if token.is_cancelled() {
              return Err(ModelError::cancelled("Embedding operation aborted"));
          }
      }
      Ok(())
  }
  ```

### 3. UI & UX Micro-Mechanics
- **Progress Reporting Rate-Limiting**:
  High-throughput batch indexing emits thousands of progress events per second. Emitting every tick causes terminal flicker and IO thrashing. Progress updates must be throttled to a minimum interval (e.g., 50ms):
  ```rust
  pub struct ProgressThrottler {
      last_emitted: std::time::Instant,
      interval: std::time::Duration,
  }
  impl ProgressThrottler {
      pub fn should_emit(&mut self) -> bool {
          let now = std::time::Instant::now();
          if now.duration_since(self.last_emitted) >= self.interval {
              self.last_emitted = now;
              true
          } else {
              false
          }
      }
  }
  ```

### 4. Backend Concurrency & Memory Safety
- **Dual Lock Hierarchy to Prevent Deadlocks**:
  When managing workspace runtimes, the lock order MUST ALWAYS be:
  `1. WorkspaceRuntimeManager::config_lock` -> `2. WorkspaceRuntime::status_inspection` -> `3. WorkspaceRuntime::state`.
  Acquiring locks out of this hierarchical sequence across threads leads to fatal deadlocks.
- **Atomic File Writing**:
  Configuration and metadata writes must never write directly to destination paths. Writes use `tempfile` within the same filesystem mount and execute an atomic rename (`renameat2` / `MoveFileExW`) to guarantee crash consistency.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Truncation Retention Flag Verification**:
  When encoding sequences for embeddings with a hard token limit `limit`, the slice must be strictly evaluated:
  ```rust
  let is_truncated = ids.len() > limit;
  let vector = table.embed(&ids[..ids.len().min(limit)], signal)?;
  Ok((vector, is_truncated))
  ```
  *Defect Avoided*: Using `ids.len() >= limit` causes false positive truncation flags when input length matches the limit exactly.

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
- **Boundary Separation**: Decoupled crates: `zg-engine` (domain rules, indexing algorithms, search fusion), `zg-daemon` (process management, concurrent scheduler, socket transports), `zg-cli` (argument parsing, terminal rendering), and `zg-daemon-protocol` (typed wire contracts).
- **State Ownership**: Workspace storage lives in `<root>/.zvec-grep` or an arbitrary external directory tracked via registered paths in `~/.zvec-grep/config.json`. State is protected by flock-based location locks.

### Dimension 2: Core Abstractions
- `StaticModel`: Immutable, zero-copy inference struct wrapping dense float weight arrays and static vocabulary tokenizers.
- `IndexExecutor`: Async trait abstracting index builds, differential refreshes, and index drop actions across execution engines.
- `EmbeddingResult`: Canonical carrier of float vector matrices, truncation flags, and token consumption metrics.

### Dimension 3: Error Handling
- Comprehensive error hierarchy rooted in `zg_engine::EngineError` and `ModelError`.
- Error categories: `StorageFailure`, `InvalidArgument`, `ResourceClosed`, `ResourceBusy`, `Cancelled`.
- Rich error contexts: Every failure chains underlying I/O or JSON errors via `.with_cause(...)`.

### Dimension 4: Testing
- Multi-tier testing suite:
  - Unit tests with mock dependencies (`FixtureDependencies`) verifying zero duplicate disk downloads.
  - Property tests verifying vector normalization invariants (`sum(v_i^2) ≈ 1.0`).
  - Cross-language oracle checks matching Rust Model2Vec inference outputs against TypeScript/Python reference implementations to within $1\times 10^{-7}$ floating point precision.

### Dimension 5: Security
- **Threat Model**: Hostile repository execution mitigation.
- **Sanitization**: Paths, symbol names, and diagnostics stripped of ANSI escape codes before rendering.
- **Network Boundaries**: Local inference by default. Remote embedding calls require explicit user grants recorded in `authorization.json`. Web access explicitly blocked in agent configs (`"websearch": "deny"`, `"webfetch": "deny"`).

### Dimension 6: Performance
- Memory-mapped dense tables (`SafeTensors`) for zero-copy vector lookups.
- Rayon parallel iterators for CPU-bound WordPiece tokenization batches.
- Single-pass raw tokenization (`tokenize_raw`) eliminating intermediate heap allocations.

### Dimension 7: Deployment
- Single self-contained native binary with static CRT where possible.
- Multi-target CI producing binaries for Linux x86_64/aarch64, macOS arm64/x86_64, Windows x64.
- Optional Node.js wrapper via npm (`@zvec/zvec-grep`) using platform-specific optional binary packages.

### Dimension 8: Agent Patterns
- Direct MCP (Model Context Protocol) 2.0 integration over stdio and HTTP/SSE (`/mcp`).
- Tooling surfaces tailored for agents: `zvec_grep_search`, `zvec_grep_callers`, `zvec_grep_callees`, `zvec_grep_file_outline`.
- Output formatting designed to minimize context window saturation (returning code coordinate snippets rather than raw dumps).

### Dimension 9: Data Flow
- Pipeline: Raw Code -> Language-Aware Chunking (Tree-Sitter AST / Markdown) -> Parallel Batch Tokenization -> Dense Vector Lookup -> Storage Persistence (SQLite FTS5 + zvec Dense File Index).
- Query: User Query -> Parallel (BM25 Match + Vector KNN) -> Reciprocal Rank Fusion -> AST Scope Filter -> Ranked Result Payloads.

---

## 6. The 8 Learning Extraction Artifacts

### 1. Pattern: Two-Phase Dual-Locked Resource Unregistration
```rust
pub async fn drop_external_resource<F, T>(
    registry_lock: &Mutex<()>,
    resource_id: &Path,
    action: F,
) -> Result<T, EngineError>
where
    F: FnOnce(&Path) -> Result<T, EngineError>,
{
    let _reg_guard = registry_lock.lock().await;
    // Verify target resource under lock to prevent TOCTOU
    let resolved_path = resolve_resource_path(resource

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
