# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T12:31:06.302Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T12:31:06.302Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 81%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `83b23318`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-21T12:30:57.041Z  
> **Learning ID**: `learn-github-falkordb-falkordb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): FalkorDB/FalkorDB

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Problem Statement & Operational Niche
FalkorDB is an ultra-low-latency, multi-tenant property graph database engine constructed as an extension module for Redis/Valkey. It addresses the computational bottleneck of graph traversal (such as deep path finding, cyclic subquery matching, and complex pattern comprehensions) by modeling the property graph's adjacency structure as sparse matrices using **GraphBLAS** linear algebraic formulations ($C = A \cdot B$ semiring operations) combined with secondary indexing via **RediSearch** and inverted indices.

The architectural challenge centers on embedding a complex, formal-semantics query compiler and virtual machine (OpenCypher) inside a host runtime (Redis/Valkey event loop) where long-running queries, deeply nested recursion, corrupted persistence frames, or concurrent data mutations can either crash the parent process (via stack overflows, assertion failures, or memory corruption) or cause unrecoverable state divergence across replicas.

```
                      +-------------------------------------------------------------+
                      |                 Redis / Valkey Host Process                 |
                      |                                                             |
                      |  [ Module ABI / Command Dispatch ]                          |
                      |      | GRAPH.QUERY / GRAPH.RO_QUERY                         |
                      |      v                                                      |
                      |  +-------------------------------------------------------+  |
                      |  |                   FalkorDB Module                     |  |
                      |  |                                                       |  |
                      |  |   +-----------------------------------------------+   |  |
                      |  |   |           Cypher Query Pipeline               |   |  |
                      |  |   | Parser (AST) -> Planner (IR) -> Optimizer (IR)|   |  |
                      |  |   |  - Dynamic Stack Sizing (stacker::grow)       |   |  |
                      |  |   |  - AST/IR Depth Caps (MAX_PLAN_DEPTH=10,000)  |   |  |
                      |  |   |  - Lean-Verified Rewrite Invariants           |   |  |
                      |  |   +-----------------------------------------------+   |  |
                      |  |                           |                           |  |
                      |  |                           v                           |  |
                      |  |   +-----------------------------------------------+   |  |
                      |  |   |               Runtime Engine                  |   |  |
                      |  |   | Operator Tree (Pipelined Iterator: .next())   |   |  |
                      |  |   | Volcano Execution / Batch Operations          |   |  |
                      |  |   +-----------------------------------------------+   |  |
                      |  |            |                             |            |  |
                      |  +------------|-----------------------------|------------+  |
                      |               v                             v               |
                      |  +------------------------+    +-------------------------+  |
                      |  |   Graph Storage Subsys |    | Indexing Engine         |  |
                      |  |   - SuiteSparse:       |    | - RediSearch FFI        |  |
                      |  |     GraphBLAS Matrices |    |   (Wide Schema 32-bit   |  |
                      |  |   - Entity Property    |    |    vs 64-bit Bitmasks)  |  |
                      |  |     Store (Tape/Blob)  |    | - Native Range Indexes  |  |
                      |  |   - Roaring Bitmap IDs |    | - Vector HNSW Indices   |  |
                      |  +------------------------+    +-------------------------+  |
                      |               |                             |               |
                      |               +--------------+--------------+               |
                      |                              v                              |
                      |  +-------------------------------------------------------+  |
                      |  |         RDB Persistence / Wire Serialization          |  |
                      |  |  - NUL-terminated byte checking                      |  |
                      |  |  - REDISMODULE_OPTIONS_HANDLE_IO_ERRORS               |  |
                      |  |  - Monotonic schema sequence verification              |  |
                      |  +-------------------------------------------------------+  |
                      +-------------------------------------------------------------+
```

### 1.2 Subsystem Decomposition & State Ownership

1. **Parser & Intermediate Representation (`graph/src/parser`, `graph/src/planner`)**:
   - Parses openCypher syntax into an Abstract Syntax Tree (AST), then lowers it to an untyped tree Intermediate Representation (`IR`) managed by `orx_tree::DynTree<IR>`.
   - Node identifiers, edge labels, and attribute keys are interned into `arcstr::ArcStr` references to eliminate heap reallocation during cross-operator token movement.
   - Enforces query nesting limits (`MAX_PLAN_DEPTH = 10_000`, parser depth checks `TOO_DEEP`) to reject pathological AST generation before optimization passes.

2. **Cost-Based & Rule-Based Optimizer (`graph/src/planner/optimizer`)**:
   - Executes multi-pass tree transformations: predicate pushdown (`push_filters_down`), index selection (`utilize_index`), ID seek lowering (`utilize_node_by_id`), join reordering, and Cartesian product minimization.
   - Utilizes formal mathematical specification proofs written in **Lean 4** (`proofs/optimizer_rewrites/`) that formally verify equivalence, non-dropping of filters, and safety of operator reordering (e.g., verifying `blocks_filters` boundaries).

3. **Volcano/Batch Runtime VM (`graph/src/runtime`)**:
   - Compiles optimized `DynTree<IR>` into an executable operator tree implementing a pull-based iterator interface (`next()`).
   - Executes on bounded stack threads: runtime planning and query pulls operate under `stacker::grow` stack allocation wrappers, bypassing the host thread's limited 2 MiB OS stack for deeply chained queries (such as 5,000 chained `UNWIND` clauses).

4. **Matrix Storage Layer (`graph/src/graph/graphblas`)**:
   - Adjacency structures for each distinct node label and relationship type are stored in SuiteSparse:GraphBLAS sparse matrices.
   - Edge transversals compute vector-matrix multiplications. Graph mutations write directly into matrix indices, tracked by dirty-page tracking flags synchronized with Redis RDB snapshot hooks.

5. **Serialization & RDB Persistence (`graph/src/serializers`, `src/redis_type.rs`)**:
   - Encodes matrices, entity properties, indexes, and UDF catalogs into custom RDB serialization formats.
   - Guarded by strict deserialization state machines: short reads fail gracefully via `REDISMODULE_OPTIONS_HANDLE_IO_ERRORS` rather than invoking `panic!`, protecting Redis replication links and dump restores from poison pills.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Dynamic Stack Segmentation for Arbitrary-Depth AST Recursion
**RULE**:
Recursive tree transformations (planning, optimization, runtime evaluation, tree destruction) over syntax trees or execution plans MUST NOT execute directly on the thread's default OS call stack if tree depth can be influenced by external user input. When AST/IR depth exceeds a shallow threshold $K$, the engine MUST transfer execution to a dynamically grown stack segment sized proportionally to tree depth via memory-mapped guards (`stacker::grow`), capped by an absolute ceiling.

**WHY**:
In embedded host architectures (e.g., Redis/Valkey modules, C/C++ FFI harnesses, WASM host runners), the execution thread stack is typically bounded at 2 MiB to 8 MiB. When queries chain deep relational operators (e.g., 5,000 chained `UNWIND` statements or 1,000 nested `OPTIONAL MATCH` clauses), recursive optimizer passes, tree cloning, and nested `Drop::drop` cascades consume between 7 KiB (in release builds) and 19 KiB (in debug/AddressSanitizer builds) per stack frame. Unbounded recursion produces immediate `SIGSEGV` via stack guard page violation, terminating the entire host engine.

**WHEN TO APPLY**:
- Language runtimes, query engines, compilers, or AST interpreters executing recursive visitor/walk patterns.
- Systems running inside host processes with constrained or fixed stack allocations (e.g., Redis modules, embedded database workers, actor runtimes).
- When ASan/debug instrumentation inflates stack frame redzones by $2.5\times$ to $4\times$.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use orx_tree::DynTree;

pub const MAX_PLAN_DEPTH: usize = 10_000;
const INSTRUMENTED_FRAMES: bool = cfg!(debug_assertions);

// 32 levels safe for debug/ASan frames (19 KiB/level); 128 safe for release (7 KiB/level)
const SHALLOW_PLAN: usize = if INSTRUMENTED_FRAMES { 32 } else { 128 };

const STACK_PER_LEVEL: usize = if INSTRUMENTED_FRAMES {
    64 * 1024
} else {
    16 * 1024
};

const STACK_BASE: usize = 1024 * 1024; // 1 MiB headroom for outer host frames

#[inline]
const fn stack_size_for(levels: usize) -> usize {
    STACK_BASE.saturating_add(levels.saturating_mul(STACK_PER_LEVEL))
}

pub fn with_plan_stack<R, T>(
    plan: &DynTree<T>,
    f: impl FnOnce() -> R,
) -> R {
    // Fast O(1) shallow check: bypass stacker overhead for standard queries
    if plan.len() <= SHALLOW_PLAN {
        return f();
    }
    let height = plan.root().height();
    if height <= SHALLOW_PLAN {
        return f();
    }
    
    // Allocate mmap-backed stack segment on the same OS thread
    // Thread-locals, Redis contexts, and pointers remain valid
    stacker::grow(stack_size_for(height), f)
}

// Optimization boundary with depth gating
pub fn optimize<T: Clone>(plan: &DynTree<T>) -> Result<DynTree<T>, String> {
    if plan.root().height() > MAX_PLAN_DEPTH {
        return Err(format!("Query plan height exceeds absolute limit of {MAX_PLAN_DEPTH}"));
    }
    
    with_plan_stack(plan, || {
        // Safe to execute deep recursive optimizer passes without overflowing OS stack
        run_recursive_optimization_passes(plan)
    })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct recursive traversal on ambient thread stack
fn optimize_tree<T>(node: &DynNode<T>) -> DynTree<T> {
    // VULNERABLE: Chained clauses (e.g., 2000 UNWINDs) exhaust 2 MiB thread stack.
    // Frame size ~7 KiB * 2000 = 14 MiB -> SIGSEGV crash.
    let mut transformed = transform_node(node);
    for child in node.children() {
        transformed.push_child(optimize_tree(&child)); // Unprotected recursion
    }
    transformed
}
```

**VERIFICATION METHOD**:
Run an automated stress test generating a query with 5,000 chained `UNWIND` or 1,000 chained `OPTIONAL MATCH` clauses against a worker thread initialized with a restricted 2 MiB stack:
```python
def test_deep_stack_growth(client):
    clause = " ".join([f"UNWIND [1] AS x{i}" for i in range(5000)])
    query = f"{clause} RETURN x4999"
    # Must succeed without SIGSEGV / stack overflow
    res = client.execute_command("GRAPH.QUERY", "g", query)
    assert res[1][0][0] == 1
```

---

### 2. Dual-Engine Configuration Parity and Persistence Invariance
**RULE**:
Any configurable runtime parameter accepted via dynamic configuration commands (e.g., `GRAPH.CONFIG SET`) or initialization arguments MUST enforce boundaries that are mathematically identical to or strictly tighter than the host configuration validation engine. The module MUST NOT accept, store, or serialize any parameter whose value exceeds the host system's persistence validator ceiling.

**WHY**:
In Redis/Valkey architecture, `CONFIG REWRITE` serializes the current runtime configuration back into the persistent configuration file (`redis.conf` / `valkey.conf`) under module-prefixed directives (e.g., `graph.CACHE_SIZE`). When the server restarts, the host's native parser executes strict range validation against the module's registered descriptor bounds. If the module's dynamic command allowed setting a value above its registration bounds (e.g., setting `JS_HEAP_SIZE` to 5 GB when the registered host maximum is 4 GB), `CONFIG REWRITE` writes the invalid value to disk. The subsequent server startup fails validation, refusing to boot and causing prolonged, unrecoverable operational downtime.

**WHEN TO APPLY**:
- Daemon plugins, database extensions, and modular software running inside hosts that perform automated configuration rewriting (Redis, Valkey, Envoy, PostgreSQL extensions).
- Any configuration pipeline having multiple ingestion paths (CLI args, live runtime RPC, config file reloads).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Shared source-of-truth constants in config module
pub const CACHE_SIZE_MAX: i64 = 1_000;
pub const THREAD_COUNT_MAX: i64 = 1_024;
pub const NODE_CREATION_BUFFER_MAX: i64 = 1 << 30; // 1 GB
pub const JS_SIZE_MAX: i64 = 1 << 32;              // 4 GB
pub const JS_MIN_SIZE: i64 = 1 << 20;              // 1 MB

// Registration with host engine (Valkey / Redis)
valkey_module! {
    configurations: [
        i64: [
            ["CACHE_SIZE", &*CONFIGURATION_CACHE_SIZE, 25, 0, CACHE_SIZE_MAX, ConfigurationFlags::IMMUTABLE, None],
            ["JS_HEAP_SIZE", &*CONFIGURATION_JS_HEAP_SIZE, 268_435_456, 0, JS_SIZE_MAX, ConfigurationFlags::DEFAULT, None],
        ],
    ]
}

// Runtime validator applied during dynamic RPC execution (GRAPH.CONFIG SET)
pub fn validate_config_set(name: &str, value: &str) -> Result<ConfigValue, String> {
    match name {
        "CACHE_SIZE" => match value.parse::<i64>() {
            Ok(v) if v >= 0 && v <= CACHE_SIZE_MAX => Ok(ConfigValue::Int(v)),
            _ => Err(format!("CACHE_SIZE must be between 0 and {CACHE_SIZE_MAX}")),
        },
        "JS_HEAP_SIZE" | "JS_STACK_SIZE" => match value.parse::<i64>() {
            // Guard: Reject values higher than the registered max to protect CONFIG REWRITE
            Ok(v) if v > JS_SIZE_MAX => Err(format!("{name} must be at most 4GB ({JS_SIZE_MAX})")),
            Ok(v) if v >= JS_MIN_SIZE => Ok(ConfigValue::Int(v)),
            _ => Err(format!("{name} must be at least 1MB ({JS_MIN_SIZE})")),
        },
        _ => Err(format!("Unknown configuration parameter: {name}")),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Checking only internal minimums while ignoring host registration ceiling
"JS_HEAP_SIZE" => match value.parse::<i64>() {
    // Permitted 10 GB at runtime, but registered max is 4 GB!
    // CONFIG REWRITE writes 'graph.JS_HEAP_SIZE 10737418240' to redis.conf.
    // On restart, Redis refuses the line and exits with error code 1.
    Ok(v) if v >= JS_MIN_SIZE => Ok(ConfigValue::Int(v)),
    _ => Err(format!("{name} must be >= 1MB")),
}
```

**VERIFICATION METHOD**:
Implement a round-trip configuration lifecycle test:
```python
def test_config_rewrite_restart_invariance(server, client):
    limit = 4294967296  # Registered ceiling
    # 1. Assert rejection above ceiling
    with pytest.raises(redis.ResponseError):
        client.execute_command("GRAPH.CONFIG", "SET", "JS_HEAP_SIZE", limit + 1)
    
    # 2. Set to maximum allowed
    assert client.execute_command("GRAPH.CONFIG", "SET", "JS_HEAP_SIZE", limit) == "OK"
    
    # 3. Trigger rewrite and restart
    client.execute_command("CONFIG", "REWRITE")
    server.restart()
    
    # 4. Assert server boots successfully and value is preserved
    assert client.execute_command("GRAPH.CONFIG", "GET", "JS_HEAP_SIZE")[1] == limit
```

---

### 3. Fail-Fast Binary Deserialization with Structural Invariant Gates
**RULE**:
Binary deserialization routines parsing serialized database states, replication streams, or network buffers MUST NOT rely on implicit length termination or unvalidated element counts. Every deserialized string MUST enforce exact termination invariants (e.g., mandatory NUL delimiter), sequence indices MUST validate strict monotonic ordering against current buffer capacity, and unrecoverable I/O errors MUST signal failure to the host framework (`REDISMODULE_OPTIONS_HANDLE_IO_ERRORS`) rather than unwinding via `panic!`.

**WHY**:
When reading truncated snapshots (e.g., broken network pipe during Redis replica sync or cut-off `RESTORE` payload), naïve deserializers panic on unexpected EOF or read garbage bytes into the heap. Furthermore, if the parser accepts non-terminated strings or unordered matrix IDs, silent memory corruption or graph state desynchronization occurs between replicas, leading to divergent query answers and silent index corruption.

**WHEN TO APPLY**:
- Network protocol decoders, disk-based state restorers, database storage engines.
- FFI boundaries processing raw byte buffers from external host runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub trait Reader {
    fn read_buffer(&mut self) -> Result<Vec<u8>, String>;
    fn read_unsigned(&mut self) -> Result<u64, String>;
}

/// Reads a strict C-style NUL-terminated byte buffer
pub fn read_cstring_bytes(r: &mut dyn Reader) -> Result<Vec<u8>, String> {
    let mut buf = r.read_buffer()?;
    // Reject empty buffer or missing NUL terminator
    if buf.last() != Some(&0) {
        return Err(format!(
            "string of {} bytes is not NUL-terminated (corrupted payload)",
            buf.len()
        ));
    }
    buf.pop(); // Remove trailing NUL
    Ok(buf)
}

/// Decodes an indexed array of matrices enforcing monotonic positional order
pub fn decode_label_matrices<T, D>(
    r: &mut dyn Reader,
    count: usize,
    decode_item: D,
) -> Result<Vec<T>, String> 
where 
    D: Fn(&mut dyn Reader) -> Result<T, String>,
{
    let mut out = Vec::with_capacity(count);
    for _ in 0..count {
        let id = r.read_unsigned()? as usize;
        // Invariant: Matrix ID must strictly match its positional index in the array
        if id != out.len() {
            return Err(format!(
                "Corrupted payload: label matrix id {id} out of order, expected {}",
                out.len()
            ));
        }
        out.push(decode_item(r)?);
    }
    Ok(out)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Forgiving decoder that accepts unterminated or truncated strings
pub fn decode_string_sloppy(r: &mut dyn Reader) -> Result<String, String> {
    let buf = r.read_buffer()?;
    // BUG: Silently accepts unterminated buffer, causing divergence between engines
    let s = if buf.last() == Some(&0) {
        String::from_utf8_lossy(&buf[..buf.len() - 1]).to_string()
    } else {
        String::from_utf8_lossy(&buf).to_string() // Swallows corruption!
    };
    Ok(s)
}
```

**VERIFICATION METHOD**:
Property-based / fuzz test validating that truncated and non-NUL byte sequences return `Err` without panicking:
```rust
#[test]
fn test_deserializer_rejects_corrupted_payloads() {
    let test_cases: &[(&[u8], &str)] = &[
        (b"unterminated", "not NUL-terminated"),
        (b"", "not NUL-terminated"),
    ];
    for (bytes, expected_err) in test_cases {
        let mut tape = Tape::from_slice(bytes);
        let result = read_cstring_bytes(&mut tape);
        assert!(result.is_err());
        assert!(result.unwrap_err().contains(expected_err));
    }
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Stack Overflow on Deep Clause Chains via Recursive Optimizer & Runtime Drops (BUG-STACK-01)
- **Context**: `graph/src/planner/mod.rs`, `graph/src/planner/optimizer/mod.rs`, `graph/src/runtime/runtime.rs`
- **What Was Expected**: Long Cypher query chains (e.g., 5,000 chained `UNWIND`s or 1,000 `OPTIONAL MATCH`es) must plan, optimize, and execute safely within standard Redis pool worker threads (2 MiB stack).
- **What Actually Happened**: The server suffered an immediate segmentation fault (`SIGSEGV`) when running 2,000 chained `UNWIND`s or ~285 `OPTIONAL MATCH ... WHERE / CALL {}` clauses. AddressSanitizer builds crashed even earlier (~100 clauses) due to ~19 KiB frame overhead per level.
- **Evidence in Repo**: Commit `6dcba7af`, Issue #3304, PR #3305.
- **Root Cause**: Every Cypher clause stacks an intermediate representation operator atop the previous one. Optimization passes (`DynTree` traversal), runtime operator graph instantiation, pull-based iteration (`next()`), and recursively dropping the operator tree (`Drop::drop`) recurse once per plan level. A 2 MiB thread stack is exhausted after ~285 levels of ~7 KiB frames.
- **Remediation Code Diff**:
```rust
// graph/src/runtime/runtime.rs
-    pub fn query(&'a self) -> Result<ResultSummary<'a>, String> {
-        let start = Instant::now();
-        let idx = self.plan.root().idx();
+    pub fn query(&'a self) -> Result<ResultSummary<'a>, String> {
+        // Building, pulling and dropping the operator tree all recurse once per plan level.
+        with_plan_stack(&self.plan, || self.query_inner())
+    }
+
+    fn query_inner(&'a self) -> Result<ResultSummary<'a>, String> {
+        let start = Instant::now();
```
```rust
// graph/src/planner/optimizer/mod.rs
-pub fn optimize(
-    plan: &DynTree<IR>,
-    graph: &Graph,
-    params: &HashMap<String, Value>,
-) -> DynTree<IR> {
+pub fn optimize(
+    plan: &DynTree<IR>,
+    graph: &Graph,
+    params: &HashMap<String, Value>,
+) -> Result<DynTree<IR>, String> {
+    Planner::check_depth(plan)?;
+    let optimized = with_optimizer_stack(plan, || optimize_tree(plan, graph, params));
+    Planner::check_height(&optimized)?;
+    Ok(optimized)
+}
```
- **Lesson**: Do not rely on OS thread stack limits for user-definable recursive data structures; implement proactive dynamic stack growth (`stacker::grow`) combined with static plan height bounds (`MAX_PLAN_DEPTH`).

---

### Incident 2: Server Crash on Corrupted or Truncated RDB Graph Payloads (BUG-RDB-02)
- **Context**: `graph/src/graph/graphblas/serialization.rs`, `graph/src/runtime/value.rs`, `src/redis_type.rs`
- **What Was Expected**: Corrupted, truncated, or malformed RDB snapshots (e.g., interrupted replica sync, cut-off `RESTORE` command) must be safely refused with an error message and leave the database operational.
- **What Actually Happened**: Truncated payloads triggered Rust `panic!`, taking down the entire Redis server process. Additionally, 19 distinct forms of damaged content (e.g., non-NUL-terminated strings, out-of-order label matrices, missing indexes for unique constraints) loaded without error, producing corrupted in-memory graph state.
- **Evidence in Repo**: Commit `5ee453cc`, PR #4341, Lean formal proofs in `proofs/graph_persist/GraphPersist/Persist/Payload.lean`.
- **Root Cause**: `r.read_buffer()?` accepted strings lacking trailing NUL bytes, and `decode_label_matrices` discarded IDs without validating whether `id == out.len()`. Furthermore, the module did not configure RedisModule I/O error handlers, causing short reads to be treated as fatal panics instead of standard I/O errors.
- **Remediation Code Diff**:
```rust
// graph/src/graph/graphblas/serialization.rs
+pub fn read_cstring_bytes(r: &mut dyn Reader) -> Result<Vec<u8>, String> {
+    let mut buf = r.read_buffer()?;
+    if buf.last() != Some(&0) {
+        return Err(format!(
+            "string of {} bytes is not NUL-terminated",
+            buf.len()
+        ));
+    }
+    buf.pop();
+    Ok(buf)
+}
```
```rust
// graph/src/runtime/value.rs
-            let buf = r.read_buffer()?;
-            let s = if buf.last() == Some(&0) {
-                String::from_utf8_lossy(&buf[..buf.len() - 1]).to_string()
-            } else {
-                String::from_utf8_lossy(&buf).to_string()
-            };
+            let s = read_cstring(r)?;
```
- **Lesson**: Binary serialization protocols across C/Rust boundaries must enforce byte-level contract verifications (such as explicit NUL terminators and positional sequence numbers), accompanied by formal proof validation of the decoder state machine in Lean/Coq.

---

### Incident 3: Unbootable Server Post `CONFIG REWRITE` Due to Configuration Ceiling Asymmetry (BUG-CFG-03)
- **Context**: `src/config.rs`, `src/commands/config_cmd.rs`, `src/lib.rs`
- **What Was Expected**: Any valid configuration set via `GRAPH.CONFIG SET` or module arguments must survive a subsequent `CONFIG REWRITE` and server restart.
- **What Actually Happened**: Users configured `JS_HEAP_SIZE` or `JS_STACK_SIZE` above 4 GB (or `CACHE_SIZE` above 1,000) using `GRAPH.CONFIG SET`. The command succeeded. However, `CONFIG REWRITE` appended `graph.JS_HEAP_SIZE <value>` to `redis.conf`. Upon server restart, Redis checked the line against the registered module bounds (`JS_SIZE_MAX = 4GB`), rejected the value, and aborted startup with a fatal error.
- **Evidence in Repo**: Commit `089f1438`, Issue #4046, PR #4369, `tests/flow/test_module_args.py`.
- **Root Cause**: Validation in `validate_config_set` checked only the minimum value (`v >= JS_MIN_SIZE`), failing to check the upper bound registered with the Redis host (`JS_SIZE_MAX`).
- **Remediation Code Diff**:
```rust
// src/commands/config_cmd.rs
         "JS_HEAP_SIZE" | "JS_STACK_SIZE" => match value.parse::<i64>() {
+            Ok(v) if v > JS_SIZE_MAX => Err(format!("{name} must be at most 4GB ({JS_SIZE_MAX})")),
             Ok(v) if v >= JS_MIN_SIZE => Ok(ConfigValue::Int(v)),
             _ => Err(format!("{name} must be at least 1MB ({JS_MIN_SIZE})")),
         },
```
```rust
// src/config.rs
+pub const CACHE_SIZE_MAX: i64 = 1000;
+pub const THREAD_COUNT_MAX: i64 = 1024;
+pub const NODE_CREATION_BUFFER_MAX: i64 = 1 << 30;
+pub const JS_SIZE_MAX: i64 = 1 << 32;
```
- **Lesson**: Module-level runtime configuration validators must share the exact same constant declarations as the host registration descriptors; any gap creates an unbootable state trap after config persistence.

---

### Incident 4: Wide Schema Bitmask Overflow Crash on 33rd Fulltext Index (BUG-IDX-04)
- **Context**: `inverted_index/src/full.rs`, `graph/src/index/mod.rs`


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
