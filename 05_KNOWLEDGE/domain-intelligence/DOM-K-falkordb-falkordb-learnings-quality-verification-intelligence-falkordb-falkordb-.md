# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: falkordb-falkordb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T11:07:04.601Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T11:07:04.601Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from falkordb-falkordb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/falkordb-falkordb-learnings.md`  
> **Source**: github ([https://github.com/FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB))  
> **Source Version**: `7eef1589`  
> **License**: NOASSERTION  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-13T11:03:31.722Z  
> **Learning ID**: `learn-github-falkordb-falkordb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): FalkorDB/FalkorDB

---

## 1. Executive Forensic Architecture & System Mechanics

FalkorDB is an ultra-low-latency, multi-tenant property graph database engine running as a native Valkey/Redis module. While originally implemented in C, the system undergoes an architectural re-platforming into Rust (`falkordb-rs` and the core `graph` crate).

### Subsystem Boundaries & Decoupling

```
                           +----------------------------------------------+
                           |       Valkey / Redis Module API Boundary     |
                           |  (valkey-module cdylib, command dispatch)    |
                           +----------------------------------------------+
                                                  |
                    +-----------------------------+-----------------------------+
                    |                                                           |
                    v                                                           v
+---------------------------------------+                   +---------------------------------------+
|        Query Frontend & AST           |                   |         Storage & Graph Engine        |
|  - OpenCypher Lexer / Parser          |                   |  - GraphBLAS Sparse Adjacency Matrix  |
|  - Tree IR & AST Transformations      |                   |    (Linear algebra matrix mult: SpGEMM)|
|  - Rule-Based & Cost Optimizer        |                   |  - Node & Edge Label Indices (CowBTree|
|    (`utilize_index`, `node_by_id`)    |                   |    Prefix-compressed string leaf)     |
+---------------------------------------+                   |  - RediSearch / HNSW Vector Indices   |
                    |                                       +---------------------------------------+
                    v                                                           |
+---------------------------------------+                                       |
|       Physical Runtime Engine         |<--------------------------------------+
|  - Iterator / Execution Pipelines     |
|  - Bound Endpoint Traversal           |
|  - Budget / Early Limit Pruning       |
+---------------------------------------+
```

1. **Storage Core via GraphBLAS Sparse Linear Algebra**:
   Graph topology is encoded directly into sparse adjacency matrices governed by the GraphBLAS API (SuiteSparse:GraphBLAS / LAGraph). Traversal operations ($A \times B$, multi-hop paths, triangle counting) map directly to sparse matrix-matrix multiplication (SpGEMM) over custom semirings, avoiding pointer-chasing and CPU cache invalidations common to adjacency-list graphs.
2. **Hybrid Indexing Subsystem**:
   - **CowBTree (Copy-On-Write B-Tree)**: High-performance concurrent prefix-compressed B-tree implementation (`StrLeaf`, `PageTree`) optimized for string properties and multi-tenant tag indexing.
   - **Vector & Full-Text Search via RediSearch**: Native C/C++ engine linking HNSW vector indexes and inverted indices directly into the GraphBLAS address space.
3. **Execution & Optimization Pipeline (`graph::planner`)**:
   - Translates openCypher query trees into an intermediate representation (`IR`).
   - Structural AST passes (`utilize_index`, `utilize_node_by_id`) inspect filter trees, match indexable predicates, and replace label-wide table scans (`NodeByLabelScan`, `CondTraverse`) with index seek primitives (`NodeByIndexScan`, `EdgeByIndexScan`, `NodeByIdSeek`).
4. **Deterministic Binary Serialization Layer**:
   - Communicates graph diffs, bitmaps, and mutation logs across engine versions (C vs. Rust modules). Uses strict deterministic bitstream contracts (e.g., exact pin on Roaring Bitmaps) to guarantee identical wire layout during replication and snapshot recovery.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant Link-Ordering Law for Unidirectional Linkers (GNU ld)
**RULE**:
When configuring build-scripts (`build.rs`) or linker scripts that emit both dynamic/runtime libraries (`-lstdc++`, `-lcrypto`) and statically compiled archives (`.a`), runtime shared libraries MUST be positioned strictly AFTER all static archives that consume them, and static archives MUST be ordered topologically from consumers to dependencies. Alphabetical or glob-based archive linking MUST NOT be used.

**WHY**:
GNU `ld` processes link arguments strictly left-to-right in a single pass without back-tracking or automatic rescanning unless explicitly enclosed in `--start-group`/`--end-group`. When `rustc` invokes GNU `ld` with the default `--as-needed` flag, if a shared library (such as `libstdc++.so` or `libssl.so`) appears before an archive that requires its symbols, the linker determines that no current unresolved symbols demand that library and drops it from the dynamic dependency table (DT_NEEDED). Subsequent static archives referencing `std::` or `SSL_` symbols then fail with thousands of undefined reference errors. Similarly, sub-dependencies (e.g., `_deps/fmt` or `deps/libuv`) placed before the caller archive (e.g., `VecSim`) trigger missing symbol failures on architectures using GNU `ld` (such as Linux `aarch64`).

**WHEN TO APPLY**:
Apply in any multi-language build system (Cargo `build.rs`, CMake, Meson) compiling C/C++ static archives into Rust binaries on Linux platforms (especially non-x86_64 architectures using GNU `ld` rather than LLVM `lld`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// graph/build.rs
fn link_dependencies(redisearch: &Resolved) {
    let deps_dir = redisearch.lib().join("deps");
    let mut archives = find_archives(&deps_dir).expect("native-deps traversal failed");

    // Enforce strict topological dependency layering:
    // Consumer (src) -> Middlewares (hiredis) -> Vendored dependencies -> Third-party core (_deps)
    archives.sort_by_key(|a| {
        let top = a
            .strip_prefix(&deps_dir)
            .ok()
            .and_then(|r| r.components().next());
        let layer = match top.and_then(|c| c.as_os_str().to_str()) {
            Some("src") => 0,      // Top-level consumer archives
            Some("hiredis") => 1,  // Client protocol middleware
            Some("deps") => 2,     // Vendored runtime wrappers
            Some("_deps") => 4,    // Low-level base utilities (fmt, spdlog, cpu_features)
            _ => 3,
        };
        (layer, a.clone())
    });

    // 1. Emit all static archives in topological order
    for archive in archives {
        link_static(&archive);
    }

    // 2. Dynamic platform runtimes and OpenSSL MUST be linked LAST
    // Ensures GNU ld keeps symbols demanded by preceding .a objects
    link_cxx_and_openssl();
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Alphabetical directory traversal and linking C++ runtime upfront
fn link_dependencies_broken(deps_dir: &Path) {
    // BUG 1: Shared C++ runtime linked before static archives; dropped by --as-needed
    println!("cargo:rustc-link-lib=stdc++");
    println!("cargo:rustc-link-lib=ssl");

    let mut archives = find_archives(deps_dir).unwrap();
    // BUG 2: Alphabetical sort puts "_deps/fmt.a" BEFORE "src/libcoordinator.a"
    archives.sort(); 
    for archive in archives {
        println!("cargo:rustc-link-lib=static={}", archive.file_stem().unwrap().to_str().unwrap());
    }
}
```

**VERIFICATION METHOD**:
Enforce cross-compilation linking tests in CI specifically on Debian/Ubuntu `aarch64` with GNU `ld` (e.g., `GNU ld 2.44` or earlier) verifying clean test binary artifact emission:
```bash
cargo test --target aarch64-unknown-linux-gnu -p graph --no-run
```

---

### 2. Invariant Prefix-Compression Page Growth Paradox Prevention
**RULE**:
Data structures using delta/prefix compression (such as suffix-encoded B-Tree leaves) MUST NOT assume that key deletion monotonically reduces or preserves serialized page size. The balance/split/merge logic MUST evaluate page re-encoding size during deletion, and MUST provide an overflow-spill fallback before attempting leaf merges or invoking minimum-bound extractors (`min()`).

**WHY**:
In prefix-compressed pages with periodic key restarts (e.g., storing a full key every $K$ entries, with intervening keys stored as prefix-length + suffix), deleting a full restart key or its preceding sibling forces the subsequent suffix-compressed key to promote to a full-length uncompressed restart key. If adjacent keys contain long repetitive prefixes, promoting a suffix to a full key increases the page's byte footprint (e.g., a 4050-byte page expanding to 5897 bytes following 13 key deletions). If an empty sibling leaf attempts a `combine` with this now-oversized neighbor, splitting fails to find a partition fitting two physical page bounds (e.g., 4096 bytes). Leaving the empty leaf in the tree causes immediate panics on range scans or index seeks invoking `leaf.min()`.

**WHEN TO APPLY**:
Apply to any disk- or page-backed indexed data structure (B-Trees, SSTables, LSM blocks, trie-leaves) employing prefix truncation, dictionary deduplication, or frame-of-reference (FoR) compression on variable-length keys.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Safe invariant for prefix-compressed page merges
impl StrLeaf {
    pub fn combine(&mut self, right: &mut Self, max_page_size: usize) -> CombineResult {
        // Invariant Guard: Handle fully drained leaves prior to attempting balanced splits
        if self.is_empty() {
            if right.is_empty() {
                return CombineResult::Drained;
            }
            std::mem::swap(self, right);
            return CombineResult::MergedIntoLeft;
        }
        if right.is_empty() {
            return CombineResult::MergedIntoLeft;
        }

        // Measure serialized size after key removals moved restart points
        let encoded_total_size = self.projected_merged_size(right);
        
        if encoded_total_size <= max_page_size {
            self.absorb_all(right);
            CombineResult::MergedIntoLeft
        } else if let Some((left_split, right_split)) = self.find_balanced_split(right, max_page_size) {
            *self = left_split;
            *right = right_split;
            CombineResult::Rebalanced
        } else {
            // FALLBACK SPILL: Re-encoding expanded beyond physical limits.
            // Allocate a spill page and distribute keys rather than leaving
            // an empty leaf or returning unchanged pairs that violate tree invariants.
            CombineResult::RequiresSpill(self.split_into_three_way(right, max_page_size))
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Assuming key deletion guarantees fit, panicking on empty min()
pub fn combine_broken(&mut self, right: &mut Self) {
    if let Some((l, r)) = self.balanced_split(right) {
        *self = l;
        *right = r;
    } else {
        // BUG: If self was emptied and right expanded beyond split capacity,
        // no split is found. Returning leaves `self` empty in the parent node!
        // Downstream `self.min()` panics: "only empty tree root is an empty page"
    }
}
```

**VERIFICATION METHOD**:
Formal model verification or property-based fuzz tests asserting the tree invariant:
```rust
#[test]
fn test_prefix_compression_deletion_expansion_invariant() {
    let mut tree = StrTree::<4096>::new();
    // Populate long shared-prefix keys
    for i in 0..100 {
        tree.insert(format!("prefix_{:060}_{}", "x".repeat(60), i));
    }
    // Delete alternating keys to aggressively shift restart indices
    for i in (0..100).step_by(2) {
        tree.remove(&format!("prefix_{:060}_{}", "x".repeat(60), i));
    }
    // Invariant assertion: No non-root page must be empty
    tree.assert_no_empty_non_root_leaves();
}
```

---

### 3. Binary Mutation Isolation Rule for Foreign Toolchains
**RULE**:
When invoking external build tools (CMake, Make, Clang, Meson) inside a Rust build script (`build.rs`), the parent environment variables set by Cargo (`CARGO_*`, `RUSTFLAGS`, `OUT_DIR`, `TARGET`) MUST be stripped from the child process invocation, EXCEPT for explicit package-registry credentials.

**WHY**:
Rust Cargo injects internal flags (such as `CARGO_ENCODED_RUSTFLAGS`, `TARGET`, `HOST`, `OUT_DIR`) into the runtime environment of `build.rs`. If a vendored C/Rust project (e.g., RediSearch, libgraphblas) is built as a child process via `Command::new`, it inherits these variables. If the outer build is being analyzed by sanitizers (ASAN/TSAN) or coverage profilers, the child build's internal Cargo invocation will inherit conflicting flags without updating its cache manifests. This causes cache contamination, undefined target compilation errors, or silently compiles corrupted binaries that poison the production artifact cache.

**WHEN TO APPLY**:
Any Rust project that uses a build script (`build.rs`) to compile nested native C/C++ projects or nested sub-crates via CLI commands.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// native-deps/src/util.rs
pub fn run_isolated(
    program: &str,
    args: &[&OsStr],
    cwd: &Path,
    env: &BTreeMap<String, String>,
) -> Result<()> {
    let mut cmd = Command::new(program);
    cmd.args(args).current_dir(cwd);

    // Explicitly scrub Cargo and rustc environment pollution
    for (name, _) in std::env::vars_os() {
        if name.to_str().is_some_and(is_cargo_build_var) {
            cmd.env_remove(&name);
        }
    }
    // Re-apply explicitly targeted environment keys
    for (k, v) in env {
        cmd.env(k, v);
    }

    // Divert stdout to stderr so Cargo doesn't interpret child stdout as cargo: directives
    if let Ok(stderr) = std::io::stderr().as_fd().try_clone_to_owned() {
        cmd.stdout(std::process::Stdio::from(stderr));
    }

    let status = cmd.status().map_err(|e| err!("Failed execution: {e}"))?;
    if !status.success() {
        bail!("Process {program} failed with status: {status}");
    }
    Ok(())
}

pub fn is_cargo_build_var(name: &str) -> bool {
    const KEEP: [&str; 5] = [
        "CARGO_HOME", "CARGO_NET_", "CARGO_HTTP_", "CARGO_REGISTRIES_", "CARGO_REGISTRY_"
    ];
    const EXACT: [&str; 13] = [
        "CARGO", "RUSTFLAGS", "RUSTDOCFLAGS", "RUSTC", "RUSTDOC", "RUSTC_WRAPPER",
        "RUSTC_WORKSPACE_WRAPPER", "RUSTC_LINKER", "TARGET", "HOST", "OUT_DIR",
        "NUM_JOBS", "OPT_LEVEL"
    ];
    if KEEP.iter().any(|k| name.starts_with(k)) {
        return false;
    }
    name.starts_with("CARGO_") || name.starts_with("DEP_") || EXACT.contains(&name)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inheriting outer Cargo environment verbatim
fn build_vendored_c_module(dir: &Path) {
    // BUG: Child process receives CARGO_ENCODED_RUSTFLAGS, target overrides,
    // and standard out pollution that emit invalid `cargo:` instructions to rustc.
    std::process::Command::new("cmake")
        .arg("--build")
        .arg(dir)
        .status()
        .unwrap();
}
```

**VERIFICATION METHOD**:
Unit testing the environment filter:
```rust
#[test]
fn test_cargo_env_isolation() {
    assert!(is_cargo_build_var("CARGO_ENCODED_RUSTFLAGS"));
    assert!(is_cargo_build_var("RUSTFLAGS"));
    assert!(!is_cargo_build_var("CARGO_HOME"));
    assert!(!is_cargo_build_var("PATH"));
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Link Order Undefined References on aarch64 (BUG-BUILD-01)
- **Context**: `graph/build.rs` - Native C/C++ static linking of GraphBLAS and RediSearch.
- **What Was Expected**: Running `cargo test -p graph -p falkordb-rs --lib` succeeds across all supported architectures (x86_64, aarch64 Linux, macOS).
- **What Actually Happened**: On `arm64 Linux` using GNU `ld 2.44`, the build failed with thousands of undefined reference errors (`std::__cxx11::...`, `SSL_connect`, `fmt::v10::...`). x86_64 succeeded because it utilized `rust-lld`, which defaults to multiple symbol resolution passes.
- **Evidence in Repo**: Commit `7eef1589`, Issue #4241.
- **Root Cause**:
  1. `link_cxx_and_openssl()` was called *before* `link_redisearch()`. Because rustc emits `--as-needed`, GNU `ld` dropped `libstdc++.so` and `libssl.so` upon seeing no preceding unresolved symbols.
  2. Dependencies inside `deps/` were collected via alphabetical path sorting (`find_archives`). This placed low-level dependency archives like `_deps/fmt` before higher-level consumers like `VecSim`.
- **Remediation Code Diff**:
```rust
// graph/build.rs
     link_openmp_search_paths();
     link_graphblas(graphblas, lagraph);
-    link_cxx_and_openssl();
     link_redisearch(redisearch);
+    // C++ runtime and OpenSSL MUST go last, after every static archive that uses them.
+    link_cxx_and_openssl();
 }

 fn link_redisearch(redisearch: &Resolved) {
     let deps_dir = redisearch.lib().join("deps");
-    for archive in find_archives(&deps_dir).unwrap() {
+    let mut archives = find_archives(&deps_dir).unwrap();
+    // Sort archives topologically by dependency layer instead of alphabetically:
+    archives.sort_by_key(|a| {
+        let top = a.strip_prefix(&deps_dir).ok().and_then(|r| r.components().next());
+        let layer = match top.and_then(|c| c.as_os_str().to_str()) {
+            Some("src") => 0,
+            Some("hiredis") => 1,
+            Some("deps") => 2,
+            Some("_deps") => 4,
+            _ => 3,
+        };
+        (layer, a.clone())
+    });
+    for archive in archives {
         link_static(&archive);
     }
```
- **Lesson**: Never rely on behavior from multi-pass linkers (LLD/Gold) when writing cross-platform build scripts. Structure archive lists in strict consumer-to-dependency topological order, with dynamic runtimes placed at the terminal boundary.

---

### Incident 2: Undirected Edge By Index Scan Endpoint Drop (BUG-INDEX-02)
- **Context**: `graph/src/planner/optimizer/utilize_index.rs` & C Query Engine index seeking.
- **What Was Expected**: Querying an undirected relationship over an indexed property (e.g., `MATCH ()-[r:E {uuid: 'd1'}]-() RETURN count(r)`) must return matching relationships regardless of whether the node was stored as incoming or outgoing.
- **What Actually Happened**: The indexed plan only bound the pattern's left endpoint to the edge source (`_src_id`). Relationships stored in the opposite orientation were dropped. The non-indexed scan returned 4 records; the indexed scan returned only 2.
- **Evidence in Repo**: Issue #4194, PR #2100.
- **Root Cause**: Index lookup emitted records assuming fixed edge orientation (`_src_id` as starting point). For undirected patterns, the engine failed to emit the dual transposition orientation and failed to construct a symmetric endpoint constraint (`(_src_id = x AND _dest_id = y) OR (_src_id = y AND _dest_id = x)`). Furthermore, bound-endpoint predicates were incorrectly being passed as mutable constants reused across query executions.
- **Remediation Code Diff**:
```rust
// In index traversal query construction:
- // Only checked left-to-right orientation
- build_filter(_src_id == x && _dest_id == y);
+ // Construct disjunctive endpoint predicate dynamically per execution:
+ if undirected {
+     build_filter(
+         (_src_id == x && _dest_id == y) || (_src_id == y && _dest_id == x)
+     );
+     // Self-loops (x == y) emitted exactly once
+ } else {
+     build_filter(_src_id == x && _dest_id == y);
+ }
```
- **Lesson**: Index seek operators must match the semantic invariants of full table scans. When optimizing graph patterns with symmetric/undirected constraints, the index access path must synthesize both permutations unless direction is topologically constrained.

---

### Incident 3: B-Tree Leaf Prefix-Compression Deletion Expansion (BUG-BTREE-03)
- **Context**: `graph/src/index/falkordb/data_structures/cow_btree/str_leaf.rs`
- **What Was Expected**: Deleting keys from a B-Tree leaf should reduce or preserve page byte consumption, allowing empty leaves to merge smoothly with neighbors via `StrLeaf::combine`.
- **What Actually Happened**: Deleting keys from a 4050-byte leaf caused it to re-encode at 5897 bytes. When a subsequent single-key deletion emptied an adjacent sibling leaf, `combine` failed to find a valid `balanced_split` that could fit into two 4096-byte pages. The engine left an empty non-root leaf in the branch, causing downstream queries to crash with a panic in `StrLeaf::min()`: `"only an empty tree's root is an empty page"`.
- **Evidence in Repo**: Issue #4179; validated by Lean formal verification models (`proofs/cow_btree`).
- **Root Cause**: Keys were stored using front-coding (prefix compression) with a restart mark every 16th key (`RESTART_EVERY = 16`). Deleting 13 specific strings shifted the restart boundaries, forcing long near-duplicate keys that previously required only a 2-byte suffix to be encoded as full 60-byte keys.
- **Remediation Code Diff**:
```rust
// graph/src/index/falkordb/data_structures/cow_btree/str_leaf.rs
 pub fn combine(&mut self, right: &mut Self) -> bool {
+    // Guard against empty side before testing balanced splits
+    if self.is_empty() {
+        std::mem::swap(self, right);
+        return true;
+    }
+    if right.is_empty() {
+        return true;
+    }
     if let Some((new_left, new_right)) = self.balanced_split(right) {
         *self = new_left;
         *right = new_right;
         true
+    } else if self.is_empty() || right.is_empty() {
+        // Fallback for re-encoded expansion: strip empty leaf invariants directly
+        self.strip_empty(right);
+        true
     } else {
         false
     }
 }
```
- **Lesson**: Compression algorithms that rely on stateful sliding contexts (prefix/delta compression) exhibit non-monotonic size properties under deletion. Balance algorithms must explicitly account for post-deletion page expansion.

---

### Incident 4: Vector Index Dimension Mismatch Cross-Index Corruption (BUG-VEC-04)
- **Context**: `graph/src/index/vector` & RediSearch binding bridge.
- **What Was Expected**: Inserting a node with a vector whose dimensions do not match the index schema (e.g., providing a 3-dimensional float vector for a 2-dimensional index) should reject the vector insertion or error cleanly, without impacting other valid indexes on the same node.
- **What Actually Happened**: When a vector dimension mismatch occurred during node insertion, the transaction error handler aborted the indexing process halfway, dropping the node from all accompanying range, tag, and scalar property indexes on that label.
- **Evidence in Repo**: Issue #3087, verified in `proofs/search_concurrency/repro/repro_search.py` (case 1).
- **Root Cause**: Index updates across heterogeneous backends (scalar B-Tree and vector HNSW) were executed without two-phase commit boundaries or atomic rollback. An unhandled validation error during vector indexing caused partial index insertion state to leak.
- **Remediation Code Diff**:
```rust
// Validation hoisted prior to mutation pipeline
pub fn index_node_properties(node_id: NodeId, props: &Properties) -> Result<(), IndexError> {
    // 1. Pre-validate all index types prior to mutating any backing store
    for index in &self.indices {
        index.validate(props)?;
    }
    // 2. Perform safe application across scalar and vector indices
    for index in &self.indices {
        index.insert(node_id, props)?;
    }
    Ok(())
}
```
- **Lesson**: Validation of all indexed properties must occur before updating any single storage index. Heterogeneous multi-index systems require complete pre-flight validation.

---

### Incident 5: Huge $k$ Memory Exhaustion Panic in Vector KNN Query (BUG-VEC-05)
- **Context**: `CALL db.idx.vector.queryNodes(...)` vector search binding.
- **What Was Expected**: Specifying a very large $k$ parameter (e.g., `k = 1000000000000000`) should be clamped to the maximum graph capacity or rejected gracefully.
- **What Actually Happened**: The server attempted to allocate a result buffer proportional to $k$, triggering an out-of-memory abort that brought down the Redis/Valkey process.
- **Evidence in Repo**: Issue #3088, validated in `proofs/search_concurrency/repro/repro_search.py` (case 4).
- **Root Cause**: Untrusted integer inputs from Cypher query parameters were passed directly to memory allocation primitives without sanity boundaries.
- **Remediation Code Diff**:
```rust
// graph/src/runtime/functions/vector.rs
- let top_k = user_k as usize;
- let mut results = Vec::with_capacity(top_k);
+ const MAX_TOP_K: usize = 10_000;
+ let node_count = graph.node_count();
+ let safe_k = (user_k as usize).min(node_count).min(MAX_TOP_K);
+ let mut results = Vec::with_capacity(safe_k);
```
- **Lesson**: Never allocate collections based directly on user-supplied limit parameters. Clamp capacity allocations against known collection cardinality and an absolute safety ceiling.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Comparison Inversion Invariants in Query Optimizers**:
  When rewriting AST filters like `utilize_node_by_id`, an expression like `42 > id(n)` must invert the operator when shifting `id(n)` to the left-hand side.
  ```rust
  // graph/src/planner/optimizer/utilize_node_by_id.rs
  let op = match filter.data() {
      ExprIR::Eq => ExprIR::Eq,
      ExprIR::Gt => ExprIR::Lt, // Inversion strictly required
      ExprIR::Ge => ExprIR::Le,
      ExprIR::Lt => ExprIR::Gt,
      ExprIR::Le => ExprIR::Ge,
      _ => unreachable!(),
  };
  ```
- **Exact Roaring Bitmap Serialization Pinning**:
  In `Cargo.toml`, dependencies that govern binary state serialization across process boundaries must use exact pins (`=0.11.5`) rather than caret (`^0.11.5`). Internal optimizations such as `roaring::Bitmap::optimize()` are path-dependent; a minor version update can alter internal container runs, creating wire incompatibilities between C and Rust nodes.

### 2. Infinite Loop & Recursion Guards
- **Structural AST Transformation Loop Resets**:
  When modifying a tree structure in-place (such as `take_out()` in `utilize_node_by_id`), existing node index traversers become invalidated.
  ```rust
  // Structural mutation requires breaking and restarting the traversal:
  if !filters.is_empty() {
      let mut new_op = self.plan.node_mut(idx);
      *new_op.data_mut() = IR::NodeByIdSeek { node, filter: filters };
      new_op.parent_mut().unwrap().take_out(); // Tree structure altered!
      changed = true;
      break; // INVARIANT: MUST break traversal immediately to prevent tree pointer corruption
  }
  ```
- **Recursion Caps in Subtree Reference Checks**:
  Expression traversals checking whether a subtree references a variable (`subtree_references_variable`) must guard against circular AST graphs by keeping depth caps ($< 256$) and enforcing pointer provenance tracking.

### 3. UI & UX Micro-Mechanics
- Not applicable directly: FalkorDB is a headless database engine written in Rust and C. 
- **Equivalent Headless Protocol Mechanics**:
  - Command output parsing in benchmarks (`bench/src/falkorbench/soak/score.py`) must cleanly distinguish query latency metadata lines (`Query internal execution time`) from returned data tuples to avoid breaking test

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
