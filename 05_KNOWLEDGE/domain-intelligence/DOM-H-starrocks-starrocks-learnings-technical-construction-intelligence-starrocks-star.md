# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: starrocks-starrocks-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:18:21.605Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:18:21.605Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 74%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from starrocks-starrocks-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/starrocks-starrocks-learnings.md`  
> **Source**: github ([https://github.com/StarRocks/starrocks](https://github.com/StarRocks/starrocks))  
> **Source Version**: `ad8eb220`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-19T09:16:09.498Z  
> **Learning ID**: `learn-github-starrocks-starrocks`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): StarRocks/starrocks

---

## 1. Executive Forensic Architecture & System Mechanics

StarRocks is a massively parallel processing (MPP) analytical database designed for sub-second, multi-dimensional analytics at petabyte scale. The core system architecture decouples query planning and cluster coordination (Frontend, written in Java) from vectorized execution and storage management (Backend, written in C++20).

```
+---------------------------------------------------------------------------------------+
|                                    Frontend (Java)                                    |
|  +--------------------+     +------------------------+     +-----------------------+  |
|  | SQL Parser / Lexer | --> | Cost-Based Optimizer   | --> | Fragment & Pipeline   |  |
|  | (Trino / MySQL)    |     | (Memo, Rewrites, MVs)  |     | Plan Scheduler        |  |
|  +--------------------+     +------------------------+     +-----------------------+  |
+------------------------------------------+--------------------------------------------+
                                           | Thrift RPC / Master Client
+------------------------------------------v--------------------------------------------+
|                                    Backend (C++20)                                    |
|  +---------------------------------------------------------------------------------+  |
|  | TaskWorkerPool Subsystem (Push, PublishVersion, Report, ResourceUsage, DataCache) |  |
|  +---------------------------------------------------------------------------------+  |
|  +-----------------------------+                     +-----------------------------+  |
|  | Vectorized Execution Engine |                     | Storage Engine Subsystem    |  |
|  | - Pipeline Query Context    | <--- Chunk / Data - | - Tablet / Rowset / Segment |  |
|  | - SIMD Operators & Filters  |      Streaming      | - Page Cache & Lake Storage |  |
|  | - bthread Concurrency Mesh  |                     | - Builtin Inverted / Bitmap |  |
|  +-----------------------------+                     +-----------------------------+  |
|  +---------------------------------------------------------------------------------+  |
|  | Low-Level Primitive Layer: BitUtil, BatchedBitReader, VLQ/ZigZag, FastString    |  |
|  +---------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------+
```

### Subsystem Boundaries & Decoupling

1. **FE Coordinator & Cost-Based Optimizer (CBO)**:
   - Houses the MySQL client protocol engine, catalog metadata, metadata checkpointing (BDB-JE / local image), and the Cascades-style Volcano/Memo Cost-Based Optimizer.
   - Computes query physical execution DAGs, partitioning work into `PlanFragment` structures scheduled across available BE nodes.
   - Manages asynchronous Materialized Views (MVs), query rewrites through structural view matching, and schema change orchestration.

2. **Backend (BE) Agent Worker Subsystem**:
   - Implemented via `TaskWorkerPool<AgentTaskRequest>` templates (`be/src/agent/task_worker_pool.h`).
   - Dispatches tasks initiated by the FE (push, version publishing, disk reporting, tablet cleanup).
   - Tasks undergo high-performance deduplication via SIMD-accelerated non-zero vector counting (`SIMD::count_nonzero`) before ingestion into the concurrent dequeue buffer.

3. **Storage Subsystem (Segment / Rowset Layer)**:
   - Implements columnar layouts backed by immutable Segments comprising pages (Data Pages, Dictionary Pages, Ordinal Index Pages, Bloom Filter Pages, ZoneMap Pages, and Builtin Inverted/Bitmap Index Pages).
   - Data access abstracts columns via polymorphic hierarchies (`Column`, `NullableColumn`, `ConstColumn`, `ArrayColumn`, `GeoColumn`).
   - Shared-data storage ("Lake" architecture) separates local cache layers (DataCache) from remote object storage (S3/GCS/HDFS), requiring aggressive prefetching and metadata pipelining to hide network latency.

4. **Vectorized Primitive Subsystem**:
   - Bitwise manipulation (`BitUtil`, `BitReader`, `BitWriter`), Elias/VLQ/ZigZag encoding, and dictionary token evaluation execute with zero dynamic allocations via cacheline-aligned buffers (`safe_aligned_alloc`, `faststring`).
   - SIMD primitives process AVX2/AVX-512 vector chunks (typically 4096 tuples) without branching in inner scan loops.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Vectorized Column Variant Unwrapping Invariant
**RULE**:
When validating or downcasting a polymorphic column destination (`Column*`) in vectorized readers or storage iterators, code MUST NOT assume non-nullability or query-side nullable wrappers directly via direct downcast; it MUST peel the container layers using canonical wrapper inspectors (`ColumnHelper::get_data_column`) while explicitly validating nullability parity and constant constraints.

**WHY**:
In vectorized execution engines, columns frequently transition between `NullableColumn`, `ConstColumn`, and bare concrete types (e.g., `GeoColumn`, `BinaryColumn`, `Int32Column`) depending on schema definition, projection pushes, and SIMD batch materialization. Assuming that a target column is wrapped inside a `NullableColumn` causes a `dynamic_cast` to return `nullptr` when the table column is defined as `NOT NULL`. This leads to silent destination descriptor mismatches, unhandled fatal branch assertions, or segment scan aborts.

**WHEN TO APPLY**:
Apply in any vectorized columnar storage engine (C++, Rust) during block iteration, iterator binding, and type-check phases where physical storage column schemas intersect with projection batch buffers.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern from be/src/storage/rowset/scalar_column_iterator.cpp
bool ScalarColumnIterator::_geo_destination_matches(const Column* dst) const {
    if (descriptor == nullptr) {
        return true;
    }
    // 1. Guard against constant columns and nullability violations
    if (dst->is_constant() || (_reader->is_nullable() && !dst->is_nullable())) {
        return false;
    }
    // 2. Unpack underlying concrete data column regardless of whether dst is wrapped in NullableColumn
    const auto* geo = dynamic_cast<const GeoColumn*>(ColumnHelper::get_data_column(dst));
    
    // 3. Match logical spatial/geometric descriptor contracts
    return geo != nullptr && geo->descriptor().type == *descriptor;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Blindly assumes destination column is wrapped in NullableColumn!
// Fails completely when reading a schema where the column is NOT NULL.
bool ScalarColumnIterator::_geo_destination_matches_bad(const Column* dst) const {
    if (descriptor == nullptr) return true;
    const auto* nullable = dynamic_cast<const NullableColumn*>(dst);
    // BUG: If dst is a non-nullable GeoColumn, nullable is nullptr, and geo becomes nullptr!
    const auto* geo = nullable == nullptr ? nullptr : dynamic_cast<const GeoColumn*>(nullable->data_column_raw_ptr());
    return geo != nullptr && geo->descriptor().type == *descriptor;
}
```

**VERIFICATION METHOD**:
Enforce dynamic analysis via unit test suites compiling with undefined behavior sanitizers (`UBSan`) and Google Test Death Tests checking for descriptor matching when reading non-nullable tables:
```cpp
TEST_F(SegmentReaderWriterTest, non_nullable_geo_plain_v2_scan_and_rowids) {
    // Assert non-nullable column read does not trip descriptor mismatch assertions
    auto bare_dst = GeoColumn::create(GeoColumnDescriptor{descriptor});
    ASSERT_OK(col->seek_to_first());
    size_t bare_count = 1;
    ASSERT_OK(col->next_batch(&bare_count, bare_dst.get()));
}
```

---

### 2. Disjoint Range-Coalesced Prefetching for Remote Cold Lookups
**RULE**:
When issuing read-ahead or prefetch requests for remote/cold block storage (e.g., S3, Lake storage, object stores) over a set of discrete identifiers or dictionary ordinals, the system MUST sort the ordinals, collapse adjacent or overlapping indices into continuous runs (`SparseRange`), and execute batched block fetches in ascending ordinal order.

**WHY**:
Individual random lookups against object store-backed storage incur tens to hundreds of milliseconds of HTTP handshake/roundtrip latency. Issuing un-coalesced or unordered prefetch calls saturates thread pools, causes redundant page-level cache eviction thrashing, and forces the underlying I/O layers to perform repeated small network fetches rather than single vector block reads.

**WHEN TO APPLY**:
All secondary index readers, GIN / inverted index readers, and bitmap index traversals running on remote/shared-data lake storage backends.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern from be/src/storage/index/inverted/builtin/builtin_inverted_index_iterator.cpp
void BuiltinInvertedIndexIterator::_prefetch_bitmaps(const Buffer<rowid_t>& ordinals) {
    if (ordinals.size() <= 1 || !_bitmap_itr->prefetch_enabled()) {
        return;
    }

    // 1. Sort ordinals to ensure linear SparseRange insertion
    std::vector<rowid_t> sorted(ordinals.begin(), ordinals.end());
    if (!std::is_sorted(sorted.begin(), sorted.end())) {
        std::sort(sorted.begin(), sorted.end());
    }

    // 2. Coalesce contiguous runs of ordinals into discrete Ranges
    SparseRange<> ranges;
    rowid_t begin = sorted[0];
    rowid_t end = begin + 1;
    for (size_t i = 1; i < sorted.size(); i++) {
        if (sorted[i] < end) {
            continue; // Skip duplicate ordinals
        }
        if (sorted[i] == end) {
            end++;    // Expand existing contiguous run
        } else {
            ranges.add(Range<>(begin, end));
            begin = sorted[i];
            end = begin + 1;
        }
    }
    ranges.add(Range<>(begin, end));

    // 3. Issue single coalesced batch I/O to storage engine
    _bitmap_itr->prefetch_bitmap_pages(ranges);
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Issuing individual un-coalesced page reads across an unsorted collection.
// Causes O(N) network round-trips to remote object storage instead of O(K) coalesced reads.
void BadPrefetch(const Buffer<rowid_t>& ordinals, BitmapIterator* iter) {
    for (rowid_t ord : ordinals) {
        // Synchronously or independently triggers single page reads
        iter->prefetch_single_page(ord);
    }
}
```

**VERIFICATION METHOD**:
Monitor I/O metrics using OlapReaderStatistics:
`stats->gin_predicate_dict_filtered` and network call counters. Assert that `ranges.size() <= ordinals.size()` and that the number of dispatched remote storage RPC requests matches `ranges.size()`.

---

### 3. Deferral and Callback-Synchronized Secondary Index Memory Accounting
**RULE**:
Auxiliary multi-stage index sub-readers (such as n-gram models, phrase indexes, or wildcard maps) MUST defer their disk loading until the first explicit predicate evaluation that requires them, and MUST synchronize newly allocated bytes with both local memory trackers and parent container memory trackers via atomic callbacks.

**WHY**:
Pre-loading complex index components (e.g., n-gram dictionaries and n-gram bitmaps) during basic segment open operations leads to memory exhaustion (OOM) on high-cardinality tables, even when incoming queries only require standard equality/range scans. If lazy loading does not invoke memory consumption tracking on the parent reader, the memory tracker becomes stale, leading to runaway processes that evade process memory limits.

**WHEN TO APPLY**:
Sub-indexing systems, inverted indices, full-text tokenizers, and multi-component caching wrappers in database storage engines.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern from be/src/storage/rowset/bitmap_index_reader.cpp & column_reader.cpp
Status BitmapIndexReader::load_ngram(const IndexReadOptions& opts) {
    if (_ngram_dict_meta == nullptr) {
        return Status::OK();
    }
    // Thread-safe one-time load invocation
    return success_once(_ngram_load_once, [&]() { return _do_load_ngram(opts); }).status();
}

Status BitmapIndexReader::_do_load_ngram(const IndexReadOptions& opts) {
    auto dict_reader = std::make_unique<IndexedColumnReader>(*_ngram_dict_meta);
    auto bitmap_reader = std::make_unique<IndexedColumnReader>(*_ngram_bitmap_meta);
    RETURN_IF_ERROR(dict_reader->load(opts));
    RETURN_IF_ERROR(bitmap_reader->load(opts));
    _ngram_dict_column_reader = std::move(dict_reader);
    _ngram_bitmap_column_reader = std::move(bitmap_reader);

    const size_t bytes = _ngram_dict_column_reader->mem_usage() + _ngram_bitmap_column_reader->mem_usage();
    if (_owned_mem_tracker) {
        MEM_TRACKER_SAFE_CONSUME(RuntimeEnv::GetInstance()->bitmap_index_mem_tracker(), bytes);
    } else {
        MEM_TRACKER_SAFE_CONSUME(RuntimeEnv::GetInstance()->builtin_inverted_index_mem_tracker(), bytes);
    }
    // Propagate memory growth to parent reader via callback
    if (_on_ngram_load) {
        _on_ngram_load(bytes);
    }
    return Status::OK();
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Eagerly loading auxiliary index readers during initial index load,
// and failing to notify parent memory-accounting hierarchies.
Status BadBitmapIndexReader::_do_load(const IndexReadOptions& opts, const BitmapIndexPB& meta) {
    // Eagerly loading ngram reader even if the query is a simple equality match!
    if (meta.has_ngram_dict_column()) {
        _ngram_dict_column_reader = std::make_unique<IndexedColumnReader>(meta.ngram_dict_column());
        RETURN_IF_ERROR(_ngram_dict_column_reader->load(opts)); // WASTES MEMORY
    }
    return Status::OK();
}
```

**VERIFICATION METHOD**:
Unit testing memory footprint tracking before and after invoking wildcard lookups:
```cpp
ASSERT_EQ(initial_mem, reader->mem_usage());
ASSERT_OK(iter->seek_dict_by_ngram("target", &bitmap));
ASSERT_GT(reader->mem_usage(), initial_mem);
ASSERT_TRUE(reader->ngram_loaded());
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Native Non-Nullable GEO Column Scan Failure in Backend (BUG-STARROCKS-87488)
- **Context**: Subsystem: BE Storage Engine Rowset Reader. File: `be/src/storage/rowset/scalar_column_iterator.cpp`
- **What Was Expected**: Querying non-nullable `GEOMETRY` or `GEOGRAPHY` columns should stream native WKB points/polygons into `GeoColumn` chunks without assertion crashes.
- **What Actually Happened**: Reads on non-nullable GEO columns failed with runtime errors or crashed in debug builds with `"GEO read destination descriptor mismatch"`.
- **Evidence in Repo**: Commit `ae2bd2f7`. PR #87488. Regression test added: `SegmentReaderWriterTest.non_nullable_geo_plain_v2_scan_and_rowids` in `be/test/storage/rowset/segment_test.cpp`.
- **Root Cause**: In `ScalarColumnIterator::_geo_destination_matches()`, the code directly downcast the destination pointer using `dynamic_cast<const NullableColumn*>(dst)`. When a table was created with a non-nullable column (`is_nullable = false`), the destination column passed by the chunk factory was a raw `GeoColumn`, not a `NullableColumn`. The `dynamic_cast` returned `nullptr`, leading to an erroneous check failure.
- **Remediation Code Diff**:
```cpp
--- a/be/src/storage/rowset/scalar_column_iterator.cpp
+++ b/be/src/storage/rowset/scalar_column_iterator.cpp
@@ -265,8 +265,10 @@ bool ScalarColumnIterator::_geo_destination_matches(const Column* dst) const {
     if (descriptor == nullptr) {
         return true;
     }
-    const auto* nullable = dynamic_cast<const NullableColumn*>(dst);
-    const auto* geo = nullable == nullptr ? nullptr : dynamic_cast<const GeoColumn*>(nullable->data_column_raw_ptr());
+    if (dst->is_constant() || (_reader->is_nullable() && !dst->is_nullable())) {
+        return false;
+    }
+    const auto* geo = dynamic_cast<const GeoColumn*>(ColumnHelper::get_data_column(dst));
     return geo != nullptr && geo->descriptor().type == *descriptor;
 }
```
- **Lesson**: Never use structural wrapper downcasts (`NullableColumn*`) as an intermediate step to locate underlying domain data. Always peel wrappers via helper methods like `ColumnHelper::get_data_column()`.

---

### Incident 2: Cold Read Latency Choke in Builtin Inverted Index on Lake Storage (BUG-STARROCKS-87505)
- **Context**: Subsystem: Storage Inverted Index Lakehouse Read Path. File: `be/src/storage/index/inverted/builtin/builtin_inverted_index_iterator.cpp`
- **What Was Expected**: Evaluating text queries with multiple terms (`MATCH_ALL` / `MATCH_ANY`) over remote shared data should stream dictionary and bitmap index pages concurrently.
- **What Actually Happened**: High cold lookup latency on shared data. Looking up multiple terms resulted in serial I/O round trips per term (2 network read rounds per term), causing significant query stalls. Furthermore, eager loading of n-gram index structures wasted RAM and I/O when wildcard queries were not present.
- **Evidence in Repo**: Commit `20536cd2`. PR #87505. Modifies `builtin_inverted_index_iterator.cpp`, `bitmap_index_reader.cpp`, `tablet_reader.cpp`.
- **Root Cause**:
  1. Term iterations were serialized: dictionary lookups and bitmap fetches happened one term at a time.
  2. N-gram readers were eagerly initialized in `BitmapIndexReader::_do_load()`, loading metadata and pages even for non-wildcard queries.
  3. Index roots for GIN indexes were not prefetched during the tablet read state preparation phase in lake storage.
- **Remediation Code Diff**:
```cpp
--- a/be/src/storage/index/inverted/builtin/builtin_inverted_index_iterator.cpp
+++ b/be/src/storage/index/inverted/builtin/builtin_inverted_index_iterator.cpp
@@ -54,15 +55,91 @@
-Status BuiltinInvertedIndexIterator::_equal_query(const Slice* search_query, roaring::Roaring* bitmap) {
+StatusOr<std::optional<rowid_t>> BuiltinInvertedIndexIterator::_seek_term(const Slice& term) {
     bool exact_match = false;
-    Status st = _bitmap_itr->seek_dictionary(search_query, &exact_match);
+    Status st = _bitmap_itr->seek_dictionary(&term, &exact_match);
     if (st.ok() && exact_match) {
-        rowid_t ordinal = _bitmap_itr->current_ordinal();
-        RETURN_IF_ERROR(_bitmap_itr->read_bitmap(ordinal, bitmap));
+        return std::optional<rowid_t>(_bitmap_itr->current_ordinal());
     } else if (!st.ok() && !st.is_not_found()) {
         return st;
     }
+    return std::optional<rowid_t>();
+}
+
+Status BuiltinInvertedIndexIterator::_term_query(const std::vector<std::string>& terms, bool match_all,
+                                                 roaring::Roaring* bitmap) {
+    if (terms.size() > 1 && _bitmap_itr->prefetch_enabled()) {
+        for (const auto& term : terms) {
+            Slice s(term);
+            _bitmap_itr->prefetch_dictionary_page(&s);
+        }
+    }
+    Buffer<rowid_t> ordinals;
+    ordinals.reserve(terms.size());
+    for (const auto& term : terms) {
+        ASSIGN_OR_RETURN(auto ordinal, _seek_term(Slice(term)));
+        if (ordinal.has_value()) {
+            ordinals.push_back(*ordinal);
+        } else if (match_all) {
+            return Status::OK();
+        }
+    }
+    _prefetch_bitmaps(ordinals);
+    // Process bitmaps sequentially from cached/prefetched pages...
```
- **Lesson**: Batch prefetching must be divided into clear protocol phases (Prefetch All Dict Pages -> Seek Ordinals -> Prefetch All Bitmap Pages -> Merge Bitmaps) to minimize remote network round trips.

---

### Incident 3: Arithmetic Operator Precedence Stripping in EXPLAIN Plan Serializer (BUG-STARROCKS-86539)
- **Context**: Subsystem: Frontend Query Planner & SQL Explainer. Files: `fe-core/src/main/java/com/starrocks/planner/expression/ExecExprExplain.java`, `ExprExplainVisitor.java`
- **What Was Expected**: Output from `EXPLAIN` statements must accurately represent the evaluation AST, preserving arithmetic grouping semantics such as `(a + 1) * 2` and `a - (b - 1)`.
- **What Actually Happened**: The explain visitors traversed binary arithmetic trees and emitted flat strings without grouping parentheses: `a + 1 * 2` and `a - b - 1`. This led to invalid semantic representations during explain plan reviews and caused Materialized View rewriting tests to produce misleading matching patterns.
- **Evidence in Repo**: Commit `893b54e1`. PR #86539. Modifies `ExecExprExplain.java`, `ExprExplainVisitor.java`, and tests in `ExecExprTest.java`.
- **Root Cause**: `visitExecArithmetic` and `visitArithmeticExpr` directly concatenated left and right child recursive visits with the operator without checking whether the child nodes were also binary arithmetic expressions requiring structural grouping.
- **Remediation Code Diff**:
```java
--- a/fe/fe-core/src/main/java/com/starrocks/planner/expression/ExecExprExplain.java
+++ b/fe/fe-core/src/main/java/com/starrocks/planner/expression/ExecExprExplain.java
@@ -474,13 +474,23 @@ public class ExecExprExplain {
     public String visitExecArithmetic(ExecArithmetic expr, Void context) {
         ArithmeticExpr.Operator op = expr.getOp();
         if (expr.getNumChildren() == 1) {
-            return op.toString() + " " + expr.getChild(0).accept(this, context);
+            return op.toString() + " " + printArithmeticOperand(expr, 0, context);
         }
-        String left = expr.getChild(0).accept(this, context);
-        String right = expr.getChild(1).accept(this, context);
+        String left = printArithmeticOperand(expr, 0, context);
+        String right = printArithmeticOperand(expr, 1, context);
         return left + " " + op.toString() + " " + right;
     }

+    // Groups a nested binary arithmetic operand, as MySQL does: (a + 1) * 2, (a + b) + c, a - (b - 1).
+    private String printArithmeticOperand(ExecArithmetic expr, int index, Void context) {
+        ExecExpr operand = expr.getChild(index);
+        String sql = operand.accept(this, context);
+        if (operand instanceof ExecArithmetic arithmetic && arithmetic.getOp().isBinary()) {
+            return "(" + sql + ")";
+        }
+        return sql;
+    }
```
- **Lesson**: AST-to-text formatters must maintain expression precedence invariants. Any recursive pretty-printer must check child node operator classes and emit explicit grouping parentheses when ambiguity could arise.

---

### Incident 4: Materialized View Rewrite Failure on Complex Join Predicates with Aggregates (BUG-STARROCKS-39507 / 39506)
- **Context**: Subsystem: Frontend CBO Materialized View Transparent Rewrite. Files: Optimizer MV rewrite rules.
- **What Was Expected**: Queries matching an async Materialized View definition containing `COUNT(DISTINCT ...)`, `COALESCE`, and multi-table inner joins (e.g., TPC-DS Query 94 and Query 49) must be rewritten to scan the MV directly rather than recalculating base tables.
- **What Actually Happened**: The optimizer failed to match the query plan against the MV plan (`MV_REWRITE_FAIL`), falling back to expensive scans of large base tables (`web_sales`, `catalog_sales`).
- **Evidence in Repo**: Closed Issues #39507 and #39506.
- **Root Cause**: The CBO rewrite rule failed to unify expressions when predicates contained nested `COALESCE` expressions or when complex aggregate expressions (`count(DISTINCT ...)`) were paired with multi-join trees. The expression equivalence normalizer failed to account for associative and commutative reordering across nullable joined columns, causing plan equivalence verification to reject the substitution.
- **Remediation Pattern**:
  Enhanced the Materialized View rewrite rule framework by introducing an expression normalizer that systematically canonicalizes expressions:
  1. Pulls type-widening casts up to common ancestor positions.
  2. Normalizes null-handling expressions (`COALESCE(x, 0)` matched via structural canonicalization).
  3. Applies join-pruning equivalences before attempting view-delta matching.
- **Lesson**: Never perform syntactic or rigid AST equality checks during query optimization rewrites. Equivalence checks must be semantic, normalizing commutativity, associativity, and redundant

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
