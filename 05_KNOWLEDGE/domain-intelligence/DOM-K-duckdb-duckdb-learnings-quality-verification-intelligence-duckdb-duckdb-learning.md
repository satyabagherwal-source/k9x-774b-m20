# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: duckdb-duckdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "duckdb-duckdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T09:29:33.758Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duckdb-duckdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb-duckdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T09:29:33.758Z`  
> **Learning ID**: `LEARN-EVO-duckdb-duckdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from duckdb-duckdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/duckdb-duckdb-learnings.md`  
> **Source**: github ([https://github.com/duckdb/duckdb](https://github.com/duckdb/duckdb))  
> **Source Version**: `bdceff3c`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-12T09:28:30.184Z  
> **Learning ID**: `learn-github-duckdb-duckdb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): duckdb/duckdb

---

## 1. Executive Forensic Architecture & System Mechanics

DuckDB is an in-process, columnar, vectorized analytical database management system (OLAP) engineered to execute relational queries against heterogenous physical layouts (Parquet, CSV, Arrow, DuckDB native persistent storage) within the host address space without inter-process communication overhead.

```
+--------------------------------------------------------------------------------------------------+
|                                     CLIENT INTERFACE LAYER                                       |
|               (C/C++, Python, R, Java, Rust, WASM, Node.js - In-Memory C API)                    |
+--------------------------------------------------------------------------------------------------+
                                                 │
                                                 ▼
+--------------------------------------------------------------------------------------------------+
|                            PARSER & PLANNER SUBSYSTEM (Transform)                                |
|  SQL String ──► Postgres-derived AST ──► Logical Binder ──► Logical Plan (Relational Operators)  |
+--------------------------------------------------------------------------------------------------+
                                                 │
                                                 ▼
+--------------------------------------------------------------------------------------------------+
|                              OPTIMIZER PIPELINE (Rule-Driven Tree Rewrites)                      |
|  - Expression Simplification & Rule Matching (Filter Pushdown, Conjunction/Disjunction Factoring)|
|  - Dynamic Runtime Filters (Composite Bloom Filter Publication, Adaptive Min/Max Zonemaps)     |
|  - Join Ordering & Build/Probe Placement (HyperGraph Join Enumerator)                            |
+--------------------------------------------------------------------------------------------------+
                                                 │
                                                 ▼
+--------------------------------------------------------------------------------------------------+
|                     PHYSICAL EXECUTION ENGINE (Vectorized Push/Pull Volcano)                     |
|  - Morsel-Driven Parallelism (Pipeline, Source -> Operators -> Sink Architecture)                |
|  - Vector Execution Model: DataChunk (Collection of Vector primitives, STANDARD_VECTOR_SIZE=2048)|
|  - Dynamic Selection Vectors (sel_t indirection without physical row shuffling)                  |
|  - Custom Arena Allocations (ArenaAllocator per operator thread, unmanaged heap bypass)          |
+--------------------------------------------------------------------------------------------------+
                                                 │
                                                 ▼
+--------------------------------------------------------------------------------------------------+
|                         STORAGE ENGINE & TRANSACTION MANAGER (MVCC & WAL)                        |
|  - Block Manager & Buffer Pool (Managed 256KB-scoped fixed-size blocks, LRU/Tiered Eviction)     |
|  - ColumnData & Row Groups (RowGroupCollection: RowGroups -> ColumnChunks -> Compressed Segments)|
|  - Encodings: BitPacking, RLE, Dictionary, FSST, Chimp, Patas, Constant Compression             |
|  - Undo-Buffer MVCC & Group Commit WAL (Shared fsync grouping via VirtualFileSystem abstractions)|
+--------------------------------------------------------------------------------------------------+
```

### Core Subsystem Boundaries & Invariant Contracts

1. **Vector & DataChunk Subsystem (`src/common/vector.cpp`, `src/common/types/data_chunk.cpp`)**:
   - The fundamental data transport unit is the `DataChunk`, wrapping a fixed horizontal slice of rows (typically 2048 rows, defined by `STANDARD_VECTOR_SIZE`) across $N$ typed `Vector` columns.
   - Vector states are non-materializing where possible: `VectorType::FLAT`, `VectorType::CONSTANT`, `VectorType::DICTIONARY`, and `VectorType::SEQUENCE`. A dictionary vector references child buffer memory via a `SelectionVector` (`const sel_t *sel`), avoiding memcpy operations during filtering and joins.
2. **Buffer Management & Storage Subsystem (`src/storage/`)**:
   - Storage is partitioned horizontally into `RowGroup`s (default 122,880 rows per group, bounded to 2048 in micro-fixtures). Each row group contains zoned column statistics (`BaseStatistics`: min, max, null count, has_null).
   - Columns are decomposed into `ColumnSegment`s mapped to persistent block IDs or transient memory blocks managed by `BlockManager`.
3. **Execution Pipeline Model (`src/execution/`)**:
   - Implements morsel-driven scheduling over a Directed Acyclic Graph (DAG) of `Pipeline`s. 
   - Each pipeline divides processing into a `SourceOperator` (e.g., TableScan), intermediate `PhysicalOperator` instances (e.g., Filter, Projection), and a terminal `SinkOperator` (e.g., HashJoin Build, Aggregate Sink). Threads execute localized pipeline instances with private `OperatorState` to ensure lock-free execution until synchronizing at the sink.
4. **Transaction & Durability Engine (`src/transaction/`, `src/storage/write_ahead_log.cpp`)**:
   - Concurrency is controlled via optimistic multi-version concurrency control (MVCC) utilizing in-memory undo logs for uncommitted tuples.
   - Durability is guaranteed through a Write-Ahead Log (WAL) supporting group commit pipelines where concurrent transactional commits coalesce fsync requests over virtual file system handles.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant Separation of Predicate Proof vs. Pruning Evidence in Query Planners
**RULE**:
When building compile-time or scan-time static expression evaluators using zonemap/min-max/null row-group statistics, an engine **MUST NOT** propagate optional optimization hints or heuristic filter-prune callbacks as formal logic truth-values for disjunctions (`OR` branches). Optional pruning callbacks **MUST** only be applied to conjunctions (`AND`) where a false result guarantees total row-group exclusion.

**WHY**:
An optional filter wrapper (such as a runtime Bloom filter or a heuristic prefix match) has a private contract: if the check fails, the candidate row group does *not* contain matches for that specific clause. However, if the filter is evaluated as part of a disjunctive expression (`A OR B`), treating an unverified or optional pruning check on `A` as logically `FALSE` forces the engine to assume the disjunction hinges entirely on `B`. If `A` is an optional filter that technically allows every row through at scan time (e.g., an uninitialized bloom filter, dynamic probe hint, or loose prefix check), proving `A` false via heuristic pruning erroneously drops row groups where `A` might actually produce valid matches, causing silent query result corruption.

**WHEN TO APPLY**:
Apply in any query optimizer, storage pushdown evaluator, or columnar pruning framework whenever abstract expression statistics (`CanDeriveExpressionStatistics`) evaluate composite predicates combining exact domain comparisons (`<`, `<=`, `>`, `>=`, `=`, `IS NULL`) with scalar functions (`prefix()`) or dynamic runtime filters.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern derived from src/planner/filter/expression_filter.cpp
bool CanPropagateExpressionStatistics(const Expression &expr) {
    switch (expr.GetExpressionClass()) {
    case ExpressionClass::BOUND_COMPARISON: {
        const auto &comp = expr.Cast<BoundComparisonExpression>();
        return CanDeriveExpressionStatistics(*comp.left) &&
               CanDeriveExpressionStatistics(*comp.right);
    }
    case ExpressionClass::BOUND_OPERATOR: {
        const auto &op = expr.Cast<BoundOperatorExpression>();
        if (expr.GetExpressionType() == ExpressionType::OPERATOR_IS_NULL ||
            expr.GetExpressionType() == ExpressionType::OPERATOR_IS_NOT_NULL) {
            return CanDeriveExpressionStatistics(*op.GetChildren()[0]);
        }
        return false;
    }
    case ExpressionClass::BOUND_FUNCTION: {
        const auto &func = expr.Cast<BoundFunctionExpression>();
        // CRITICAL INVARIANT: Optional wrapper functions describe private pruning predicates.
        // The wrapper itself is permissible to pass every row; it CANNOT serve as proof
        // of falsity inside an OR-branch.
        if (!func.Function().HasFilterPruneCallback() || IsOptionalInternalFunction(func)) {
            return false;
        }
        for (const auto &child : func.GetChildren()) {
            if (!CanDeriveExpressionStatistics(*child)) {
                return false;
            }
        }
        return true;
    }
    case ExpressionClass::BOUND_CONJUNCTION: {
        const auto &conj = expr.Cast<BoundConjunctionExpression>();
        for (const auto &child : conj.GetChildren()) {
            if (!CanPropagateExpressionStatistics(*child)) {
                return false;
            }
        }
        return true;
    }
    default:
        return false;
    }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Blindly delegating bound function evaluation to pruning callbacks
// within arbitrary logical nodes.
bool CanPropagateExpressionStatistics(const Expression &expr) {
    if (expr.GetExpressionClass() == ExpressionClass::BOUND_FUNCTION) {
        // DEFECT: If this function is part of an OR tree (e.g., `prefix(s, 'foo') OR a > 10`),
        // returning true here allows CheckRowStatistics to evaluate an optional filter.
        // If the optional filter has no statistics, it defaults to FILTER_ALWAYS_FALSE,
        // corrupting disjunction logic!
        return true; 
    }
    return false;
}
```

**VERIFICATION METHOD**:
Enforce compliance via AST property tests comparing unoptimized sequential scans against pushed-down row-group pruned scans on synthetic tables with skewed data distributions across disjunctive boundaries:
```cpp
// Concrete verification harness
auto query = "SELECT sum(a) FROM table WHERE a > b OR c IS NULL;";
auto unoptimized = con.Query("SET disabled_optimizers='filter_pushdown'; " + query);
auto optimized = con.Query("PRAGMA enable_verification; " + query);
REQUIRE(unoptimized->Equals(*optimized));
```

---

### 2. Mandatory Validation of Dropped Type Invariants in Columnar Projections
**RULE**:
When an engine scans physical storage with a projection list omitting a column, but that column is evaluated by a residual or pushed-down filter, any domain-restricted types (e.g., `ENUM`, bounded integers, fixed-width UTF-8, sanitized nested lists) present in the filtered-only column **MUST** undergo physical validity and range verification before discarding the vector.

**WHY**:
Optimizers optimize I/O by executing a "filter-only scan", where columns required only for predicates (`WHERE m <> 'b'`) are read, filtered, and never passed up the physical operator tree. If an on-disk block contains corrupt data (e.g., an `ENUM` physical integer index of `86` in an enum typed with only 2 variants), skipping the type validation on the projection pass causes inconsistent engine behavior:
1. `SELECT m FROM t WHERE m <> 'b'` throws `Data Corruption Error: ENUM value 86 is out of range`.
2. `SELECT a FROM t WHERE m <> 'b'` silently returns wrong data or crashes downstream SIMD vectorized filters that assume internal integer indices never exceed dictionary bounds.
Dropping a column from the final output does not exempt its storage segments from schema domain integrity validation.

**WHEN TO APPLY**:
In columnar execution engines, parquet readers, or table storage scanners whenever the physical scanning layer implements projection pruning (`ProjectedScanColumns`) where scanned columns are disjoint from returned columns.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern derived from src/include/duckdb/storage/table/scan_state.hpp
// and test/optimizer/filter_pushdown_existing_filters.cpp
class ProjectedScanColumns {
public:
    ProjectedScanColumns(ClientContext &context, 
                         const vector<LogicalType> &types, 
                         const vector<idx_t> &returned_ids) 
        : types(types), returned(types.size(), false) {
        for (auto id : returned_ids) {
            returned[id] = true;
        }
    }

    bool ReturnsColumn(idx_t scan_index) const {
        return returned[scan_index];
    }

    bool NeedsFullValidation(idx_t scan_index) const {
        // If the column is NOT returned to the query result, we MUST still validate
        // if the physical storage layout encapsulates domain restrictions that can be violated.
        if (!ReturnsColumn(scan_index)) {
            return TypeRequiresIntegrityCheck(types[scan_index]);
        }
        return false;
    }

private:
    static bool TypeRequiresIntegrityCheck(const LogicalType &type) {
        switch (type.id()) {
        case LogicalTypeId::ENUM:
            return true;
        case LogicalTypeId::LIST:
            // Recursive check for nested restricted types (e.g., LIST of ENUM)
            return TypeRequiresIntegrityCheck(ListType::GetChildType(type));
        case LogicalTypeId::STRUCT:
            for (auto &child : StructType::GetChildTypes(type)) {
                if (TypeRequiresIntegrityCheck(child.second)) {
                    return true;
                }
            }
            return false;
        default:
            return false;
        }
    }

    vector<LogicalType> types;
    vector<bool> returned;
};
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Bypassing decoding and validation for unprojected scan columns
void ScanColumnSegment(ColumnSegment &segment, Vector &result, idx_t scan_idx, const ProjectedScanColumns &proj) {
    if (!proj.ReturnsColumn(scan_idx)) {
        // DEFECT: Directly reading raw unvalidated memory offsets into filter buffers
        // without running domain sanity checks allows out-of-bounds enum indices
        // to bypass the storage consistency contract.
        segment.FilterFetchRaw(result); 
        return;
    }
    segment.FetchAndValidate(result);
}
```

**VERIFICATION METHOD**:
Automated storage fault injection test. Persist an intentional out-of-range value into an enum storage segment, issue a query projecting an unrelated column, and verify an exception is thrown:
```cpp
TEST_CASE("Projected scans must validate ENUM elements in dropped LIST columns", "[storage][filter_pushdown]") {
    DuckDB db;
    Connection con(db);
    auto columns = con.Query("SELECT NULL::INTEGER, NULL::ENUM('a', 'b')[]");
    REQUIRE_NO_FAIL(*columns);
    const vector<idx_t> returned {0}; // Only column 0 (INTEGER) returned
    ProjectedScanColumns projection(*con.context, columns->GetTypes(), returned);
    REQUIRE(projection.NeedsFullValidation(1)); // Column 1 MUST demand validation
}
```

---

### 3. Open-Addressing Hash Table Shift-Deletion Invariant Under Quadratic/Linear Probing
**RULE**:
When implementing an open-addressing hash table with linear probing that uses value displacement instead of tombstones (such as in-memory state tracking for frequent items or approx-top-k sketches), an element deletion **MUST** shift subsequent cluster elements back toward their natural hash slots using circular distance modulo arithmetic. The backward shift loop **MUST NOT** terminate until an empty slot is encountered or an element whose natural hash slot already equals or precedes the target slot is found.

**WHY**:
Tombstones degrade performance in memory-constrained streaming aggregates (such as `approx_top_k` using the Space-Saving algorithm) by consuming lookup capacity and requiring table re-hashes. If an entry is removed and cleared to `0` without backward-shifting the downstream collision chain, subsequent probes searching for keys placed after that entry via collision resolution will hit the `0` slot and prematurely terminate, reporting that a key does not exist when it is physically present in the table. Furthermore, naive backward shifting without circular modular distance comparison (`((next - home) & mask) >= ((next - pos) & mask)`) moves keys across the probe barrier incorrectly, breaking lookup idempotency and triggering infinite probe loops.

**WHEN TO APPLY**:
In all high-performance, tombstone-free open-addressing hash sets, hash maps, and frequency filters built on fixed-size arenas or cache-conscious contiguous arrays.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern derived from extension/core_functions/aggregate/holistic/approx_top_k.cpp
void Erase(const ApproxTopKValue &value) {
    const auto id = SlotId(value) + 1;
    idx_t pos = value.str_val.hash & lookup_mask;
    
    // 1. Locate the item in the probe chain
    while (lookup[pos] != id) {
        if (lookup[pos] == 0) {
            throw InternalException("approx_top_k: erased value is not in the lookup table");
        }
        pos = (pos + 1) & lookup_mask;
    }
    
    // 2. Mark initial slot empty
    lookup[pos] = 0;
    lookup_count--;
    
    // 3. Backward shift cluster elements to maintain probe continuity
    for (idx_t next = (pos + 1) & lookup_mask; lookup[next] != 0; next = (next + 1) & lookup_mask) {
        const idx_t home = stored_values[lookup[next] - 1].str_val.hash & lookup_mask;
        // Circular modular distance verification:
        // Does 'home' lie outside the interval (pos, next]?
        if (((next - home) & lookup_mask) >= ((next - pos) & lookup_mask)) {
            lookup[pos] = lookup[next];
            lookup[next] = 0;
            pos = next; // New vacant slot to fill
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Zeroing slot without shifting, or shifting without distance validation
void EraseBad(const ApproxTopKValue &value) {
    idx_t pos = value.str_val.hash & lookup_mask;
    while (lookup[pos] != SlotId(value) + 1) {
        pos = (pos + 1) & lookup_mask;
    }
    // DEFECT: Leaves an empty hole (0). Any key hashed to 'pos' that collided
    // and was stored at 'pos + 1' can never be found again!
    lookup[pos] = 0; 
    lookup_count--;
}
```

**VERIFICATION METHOD**:
Invariant unit testing: Insert $N$ distinct items designed to hash to identical base slots (`hash & mask == 0`), erase alternating elements, and verify via assertions that every remaining un-erased key continues to probe successfully.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Flaky Multi-Key Bloom Filter Publication Due to Dynamic Operator Memory Budgets (BUG-BLOOM-01)
- **Context**: `test/optimizer/composite_join_bloom.cpp`, `test/optimizer/pushdown/composite_join_bloom.test`, `test/sql/join/inner/adaptive_minmax_native_cache.test`
- **What Was Expected**: Deterministic generation and publication of a composite join Bloom filter during hash join optimization when probe side keys match build side composite tuples within budgeted bounds.
- **What Actually Happened**: The test harness randomly passed or failed depending on the executing machine's host memory topology and available RAM. In low-RAM environments or concurrent CI runs, the query planner decided against allocating the composite Bloom filter state, skipping the publication event and failing assertions expecting `count(*) = 1` in `duckdb_logs_parsed('PhysicalOperator')`.
- **Evidence in Repo**: Commit `b920935c`. Patches in `test/optimizer/composite_join_bloom.cpp` explicitly setting `SET memory_limit='2GiB';`.
- **Root Cause**: The physical hash join optimizer dynamically sizes Bloom filters based on total system memory retrieved via `BufferManager::GetMaxMemory()`. When available memory was unpinned, machines running CI with constrained cgroups or varying physical hardware scaled down intermediate operator caches, dropping composite bloom filter creation heuristics below the threshold required to trigger runtime filter publication.
- **Remediation Code Diff**:
```cpp
@@ -152,6 +152,7 @@ TEST_CASE("Composite targets require complete same-row provenance and reader acc
 	DuckDB db;
 	Connection con(db);
+	REQUIRE_NO_FAIL(con.Query("SET memory_limit='2GiB'"));
 	auto capture = make_shared_ptr<CompositeTargetCapture>();
 	OptimizerExtension extension;
```
- **Lesson**: Any architectural heuristic or optimizer rule that sizes internal execution artifacts based on ambient runtime state (RAM, CPU cores) **must** be pinned to deterministic synthetic limits in test fixtures.

---

### Incident 2: Silent Data Corruption Bypass in Projected Scan Column Dropping (BUG-SCAN-02)
- **Context**: `src/include/duckdb/storage/table/scan_state.hpp`, `test/sql/types/enum/enum_corrupt_value.test`
- **What Was Expected**: Querying a table containing physically corrupted data in an `ENUM` column (an integer value not present in the type catalog) must throw a `Data Corruption Error` regardless of whether the `ENUM` column is projected into the query's final `SELECT` list.
- **What Actually Happened**: When executing `SELECT a FROM t0 WHERE m <> 'b'`, the scan engine projected only column `a`. Because `m` was only utilized in a pushdown filter, the storage engine discarded column `m`'s metadata validation stage. If the filter condition passed, the corrupted physical data was ignored, returning invalid data without alerting the client.
- **Evidence in Repo**: Commit `6eecb7b4`. Added validation logic inside `ProjectedScanColumns` and added microbenchmark `benchmark/micro/filter/native_filter_only_column.benchmark`.
- **Root Cause**: `ProjectedScanColumns` maintained a bitmask of returned vs omitted columns. Omitted columns were executed via a fast-path scan that omitted range checking on restricted types such as `LogicalTypeId::ENUM` and `LogicalTypeId::LIST` of enums.
- **Remediation Code Diff**:
```cpp
@@ -315,6 +315,8 @@ class ProjectedScanColumns {
 	DataChunk scratch;
 	const vector<idx_t> &column_ids;
+public:
+	bool ReturnsColumn(idx_t scan_index) const {
+		return returned[scan_index];
+	}
```
And updated test validation:
```sql
@@ -25,7 +25,7 @@ Data Corruption Error: ENUM value 86 is out of range for an ENUM type with 2 val
 statement error
-SELECT a FROM t0 WHERE m IS NOT NULL
+SELECT a FROM t0 WHERE m <> 'b'
 ----
 Data Corruption Error: ENUM value 86 is out of range for an ENUM type with 2 values
```
- **Lesson**: Filter-only scans must never bypass domain validation. Dropping a column from projection affects row reconstruction, not type integrity enforcement.

---

### Incident 3: Disjunctive Statistics Fallback Leading to Full-Table Scans (BUG-OPT-03)
- **Context**: `src/planner/filter/expression_filter.cpp`, Issue `#30201`
- **What Was Expected**: Evaluating multi-column predicates with disjunctions (e.g., `WHERE a > b OR c IS NULL`) should leverage row-group statistics (min/max zonemaps and null counts) to skip row groups where both disjunction arms are provably false.
- **What Actually Happened**: The scan fell back to reading every single row group across the entire table. Adding `OR c IS NULL` or function calls like `OR prefix(s, 'foo')` completely disabled statistics propagation for the entire expression.
- **Evidence in Repo**: Commit `d088b242`, Issue `#30201`.
- **Root Cause**: `CanPropagateExpressionStatisticsInternal` had no handlers for `ExpressionType::OPERATOR_IS_NULL`, `OPERATOR_IS_NOT_NULL`, or `ExpressionClass::BOUND_FUNCTION`. When traversing the AST, encountering an `IS NULL` operator returned `false`. For disjunctions, if any child expression returns `false` from `CanPropagateExpressionStatistics`, the optimizer aborted pruning for the whole expression tree.
- **Remediation Code Diff**:
```cpp
@@ -624,6 +624,24 @@ static bool CanPropagateExpressionStatisticsInternal(const Expression &expr) {
 		return CanDeriveExpressionStatistics(BoundComparisonExpression::Left(comparison)) &&
 		       CanDeriveExpressionStatistics(BoundComparisonExpression::Right(comparison));
 	}
+	if (expr.GetExpressionType() == ExpressionType::OPERATOR_IS_NULL ||
+	    expr.GetExpressionType() == ExpressionType::OPERATOR_IS_NOT_NULL) {
+		const auto &op = expr.Cast<BoundOperatorExpression>();
+		return CanDeriveExpressionStatistics(*op.GetChildren()[0]);
+	}
+	if (expr.GetExpressionClass() == ExpressionClass::BOUND_FUNCTION) {
+		const auto &function = expr.Cast<BoundFunctionExpression>();
+		// An optional wrapper's callback describes its private predicate. The wrapper itself can pass every row.
+		if (!function.Function().HasFilterPruneCallback() || IsOptionalInternalFunction(function)) {
+			return false;
+		}
+		for (const auto &child : function.GetChildren()) {
+			if (!CanDeriveExpressionStatistics(*child)) {
+				return false;
+			}
+		}
+		return true;
+	}
```
- **Lesson**: AST visitor coverage for optimizer statistics propagation must handle non-comparison unary operator nodes (`IS NULL`) and functional predicates uniformly; otherwise, composite logical rewrites degrade exponentially into brute-force scans.

---

### Incident 4: Hash Table Collision Probing Lock-Up on Entry Erasure (BUG-AGG-04)
- **Context**: `extension/core_functions/aggregate/holistic/approx_top_k.cpp`
- **What Was Expected**: Replacing an evicted frequent-item key in the `approx_top_k` aggregate state must remove the existing key and re-insert the new key without corrupting subsequent lookups.
- **What Actually Happened**: When keys were evicted, circular backward shifting did not properly account for probe wrap-around relative to each entry's home slot. Keys shifted into earlier slots broke lookup invariants, causing lookups for valid keys to loop continuously over the entire lookup table mask or report false negatives.
- **Evidence in Repo**: `InternalApproxTopKState::Erase` implementation in `approx_top_k.cpp`.
- **Root Cause**: In an open-addressed hash table using power-of-two mask sizing (`lookup_mask`), determining whether an entry at `next` can be shifted backward into vacant slot `pos` requires circular distance calculation modulo `lookup_size`. Using standard integer inequalities (`next >= home && home <= pos`) fails when the collision cluster wraps across index 0.
- **Remediation Code Diff**:
```cpp
- // Faulty linear index comparison
- if (home <= pos) { lookup[pos] = lookup[next]; }
+ // Exact circular distance modulo invariant
+ const idx_t home = stored_values[lookup[next] - 1].str_val.hash & lookup_mask;
+ if (((next - home) & lookup_mask) >= ((next - pos) & lookup_mask)) {
+     lookup[pos] = lookup[next];
+     lookup[next] = 0;
+     pos = next;
+ }
```
- **Lesson**: In tombstone-free linear probing tables, backward shifting must calculate circular displacement via `(next - home) & mask >= (next - pos) & mask`. Anything else produces table corruption under hash wrap-around.

---

### Incident 5: State Corruption and Precision Loss in Nanosecond Timestamp Averages (BUG-TYPE-05)
- **Context**: `extension/core_functions/aggregate/algebraic/avg.cpp`
- **What Was Expected**: Computing the average of timestamp columns containing special infinity values (`timestamp_t::infinity()`, `timestamp_t::ninfinity()`) across parallel threads must correctly produce `+infinity`, `-infinity`, or `NULL` (if both positive and negative infinities exist).
- **What Actually Happened**: Intermediate parallel states combined using standard `hugeint_t` addition overflowed or corrupted the special marker bitmask, resulting in erratic date outputs or arithmetic overflow exceptions during `Combine` operations.
- **Evidence in Repo**: `TimestampAverageOperation` and `TimestampNSAverageOperation` in `extension/core_functions/aggregate/algebraic/avg.cpp`.
- **Root Cause**: Infinity representations in timestamps are encoded as `INT64_MAX` and `INT64_MIN`. Adding these values directly into standard accumulator sums overflows the 128-bit `hugeint_t` state.
- **Remediation Code Diff**:
```cpp
+ static constexpr uint64_t INFINITE_COUNT = NumericLimits<uint64_t>::Maximum();
+ static constexpr uint64_t POSITIVE_INFINITY = 1;
+ static constexpr uint64_t NEGATIVE_INFINITY = 2;
+
+ template <class STATE>
+ static void AddInfinities(STATE &state, uint64_t infinities) {
+     if (state.count != INFINITE_COUNT) {
+         state.count = INFINITE_COUNT;
+         state.value = hugeint_t(0);
+     }
+     state.value.lower |= infinities;
+ }
```
- **Lesson**: Sentinel or domain-extreme values (e.g., IEEE float infinities, timestamp infinities) must never be passed to numeric arithmetic state accumulators; they require explicit out-of-band state flag encoding in aggregate accumulators.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Sign Bit Masking on Bitwise Conversions**:
  When downsampling or projecting axes, casting a timestamp (which internally uses signed 64-bit microsecond/nanosecond offsets) to a double can lose precision on the 53-bit mantissa.
  ```cpp
  // Exact invariant from lttb.cpp
  template <>
  struct LTTBAxis<int64_t> {
      explicit LTTBAxis(const int64_t *values) : origin(values[0]) {}
      double operator()(const int64_t value) const {
          // Subtracting origin within int64_t can overflow if value is near INT64_MIN / INT64_MAX.
          // Calculation MUST be promoted to hugeint_t prior to subtraction.
          return Hugeint::Cast<double>(hugeint_t(value) - hugeint_t(origin));
      }
      int64_t origin;
  };
  ```
- **Unsafe Numeric Casts vs. Checked Casts**:
  In DuckDB, implicit conversions between signed and unsigned integers (`idx_t` vs `int64_t` vs `uint32_t`) are strictly forbidden by `-Wconversion` compiler flags. Instead, `UnsafeNumericCast<T>()` is used when and only when boundary proofs have been established by upstream assertions:
  ```cpp
  D_ASSERT(&value >= stored

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
