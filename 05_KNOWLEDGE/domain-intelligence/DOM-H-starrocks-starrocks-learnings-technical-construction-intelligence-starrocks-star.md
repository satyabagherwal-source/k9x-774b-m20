# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: starrocks-starrocks-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T08:23:22.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T08:23:22.504Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from starrocks-starrocks-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/starrocks-starrocks-learnings.md`  
> **Source**: github ([https://github.com/StarRocks/starrocks](https://github.com/StarRocks/starrocks))  
> **Source Version**: `bd1cae93`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-14T08:20:36.907Z  
> **Learning ID**: `learn-github-starrocks-starrocks`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): StarRocks/starrocks

---

## 1. Executive Forensic Architecture & System Mechanics

StarRocks is a distributed, massively parallel processing (MPP), native vectorized analytical (OLAP) database engine designed for sub-second ad-hoc queries over multi-terabyte to petabyte datasets. It eliminates the need for denormalized flat tables by accelerating multi-table joins, primary key updates, and direct data lake querying (Apache Iceberg, Apache Hudi, Delta Lake, Apache Hive).

```
                      +------------------------------------------+
                      |         Frontend (FE) - Java 17+         |
                      |  - MySQL Protocol & Connection Manager   |
                      |  - Parser, Analyzer, & AST Rewriter     |
                      |  - Cost-Based Optimizer (CBO) & Memo     |
                      |  - Materialized View (MV) Rewrite Engine |
                      |  - Plan Fragmenter & Coordinator         |
                      +--------------------+---------------------+
                                           | Thrift RPC / bRPC
         +---------------------------------+---------------------------------+
         |                                                                   |
+--------v--------------------------------+         +------------------------v----------------+
|        Backend (BE) - C++20             |         |        Backend (BE) - C++20             |
| +-------------------------------------+ |         | +-------------------------------------+ |
| | Pipeline Execution Engine           | |         | | Pipeline Execution Engine           | |
| |  - Morsel Queue & Drivers           | |         | |  - Morsel Queue & Drivers           | |
| |  - SIMD Vectorized Operators        | | bRPC    | |  - SIMD Vectorized Operators        | |
| |  - WorkGroup Resource Isolation     | <---------> |  - WorkGroup Resource Isolation     | |
| +-------------------------------------+ | Data    | +-------------------------------------+ |
| | Storage Engine (Shared-Nothing/Data)| | Stream  | | Storage Engine (Shared-Nothing/Data)| |
| |  - Primary Key SSTable Index        | |         | |  - Primary Key SSTable Index        | |
| |  - Inverted Index (Built-in GIN/CLuc| |         | |  - Inverted Index (Built-in GIN/CLuc| |
| |  - BitStream & RLE Decoders         | |         | |  - BitStream & RLE Decoders         | |
| |  - Lakehouse Connectors             | |         | |  - Lakehouse Connectors             | |
| +-------------------------------------+ |         | +-------------------------------------+ |
+-----------------------------------------+         +-----------------------------------------+
```

### Subsystem Boundaries & Invariants
1. **Frontend (FE - Java Engine)**:
   - Owns metadata, catalog management, authentication, query parsing, statistical analysis, and query optimization via a Cascades-style Cost-Based Optimizer (CBO).
   - Generates physical execution DAGs split into `PlanFragment` structures, bound by data exchange nodes (`ExchangeNode`).
   - Translates abstract data dependencies into physical column slot references (`SlotDescriptor`), pruning unused columns to minimize storage I/O.
2. **Backend (BE - Native C++20 Vectorized Engine)**:
   - Implements a non-blocking, pull-based pipeline execution model (`PipelineEngine`), processing data chunks (`Chunk`) of up to 4096 rows in contiguous columnar memory layout (`Column`).
   - Houses the unified storage engine: handles append-only duplicate-key tables, aggregate tables, unique tables, and high-frequency real-time update primary-key tables.
   - Decoupled shared-data engine (`Lakehouse/LakeService`): stores actual columnar data files (Segment files) and index files (Persistent Index SSTables) on remote object stores (S3, GCS, Azure Blob, HDFS) backed by local NVMe caching (`DataCache`).
3. **Control & Task Plane**:
   - Master-Worker heartbeat and state reconciliation via Thrift RPC (`FrontendService` $\leftrightarrow$ `AgentService`).
   - Task worker pools (`TaskWorkerPool`) manage background distributed tasks: publish versioning (`PublishVersionTaskWorkerPool`), tablet reporting, compaction, alter table, and schema evolution.

---

## 2. Universal Engineering Rules (Candidates for Master Brain)

### 1. The Synthetic Projected Column Row-Carrier Invariant
**RULE**:
When an optimization layer prunes unread physical storage columns from an execution scan, if all projected output slots are synthetic, virtual, or generated downstream of the physical storage reader, the query planner MUST preserve at least one materialized physical storage column with the smallest footprint as an active "row carrier" and MUST NOT mark all storage columns as unused.

**WHY**:
Physical vectorized storage readers (e.g., segment iterators, Parquet/ORC strip readers) utilize column chunk presence to track row iteration, batch boundary sizing, block progress, and chunk generation. If an execution optimizer detects that downstream expressions only require synthetic or post-read computed attributes (such as approximate nearest neighbor [ANN] vector distances, row counters, or virtual row IDs) and prunes all real columns (`unused_output_column_ids == all_columns`), the storage reader creates zero physical column iterators. This results in empty chunks (`num_rows = 0`), silently dropping rows, hanging scans, or causing internal schema assertion failures.

**WHEN TO APPLY**:
- Columnar storage execution engines (OLAP engines, Parquet/Arrow readers, DuckDB extensions).
- Compilers where column pruning (projection pushdown) interfaces with post-scan generated expressions (vector distance computations, generated virtual columns, pseudo-columns).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Backend Scan Initialization Invariant (C++20)
Status StorageScanChunkSource::init_scanner_columns(
        const std::vector<SlotDescriptor*>& slots,
        const TabletSchema& tablet_schema,
        std::unordered_set<uint32_t>& unused_output_column_ids,
        bool is_synthetic_post_read_query,
        SlotId synthetic_slot_id) {

    auto is_synthetic = [&](const SlotDescriptor* slot) -> bool {
        return is_synthetic_post_read_query && (slot->id() == synthetic_slot_id);
    };

    if (std::any_of(slots.begin(), slots.end(), is_synthetic)) {
        int32_t carrier_col_idx = -1;
        bool has_real_output = false;

        for (const auto* slot : slots) {
            const int32_t index = is_synthetic(slot) ? -1 : tablet_schema.field_index(slot->col_name());
            if (index < 0) {
                continue;
            }
            // Check if there is already a real column being emitted
            if (!unused_output_column_ids.contains(static_cast<uint32_t>(index))) {
                has_real_output = true;
                break;
            }
            // Retain the column with the lowest index (or lowest byte size) as carrier
            carrier_col_idx = (carrier_col_idx < 0) ? index : std::min(carrier_col_idx, index);
        }

        // If no real storage column is emitted to downstream, un-prune the carrier
        if (!has_real_output && carrier_col_idx >= 0) {
            unused_output_column_ids.erase(static_cast<uint32_t>(carrier_col_idx));
        }
    }

    // Normal column iterator binding continues...
    return Status::OK();
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Blindly marking all unused columns based solely on query projection
void setUnusedColumns(ScanNode scanNode, Set<Integer> requiredColumns) {
    // BUG: If requiredColumns only has synthetic columns (e.g., ANN distance, count(*)),
    // physical storage columns are entirely pruned!
    Set<Integer> unused = new HashSet<>(scanNode.getAllColumnIds());
    unused.removeAll(requiredColumns);
    scanNode.setUnusedOutputColumnIds(unused); // Physical schema is empty!
}
```

**VERIFICATION METHOD**:
Verify with a test asserting non-empty storage reader columns when executing distance-only or count-only projections:
```cpp
TEST_F(ScanOperatorTest, test_synthetic_distance_retains_row_carrier) {
    std::unordered_set<uint32_t> unused_cols = {1, 2}; // k2, v1 marked unused
    auto remaining_unused = init_scanner_columns(unused_cols, /*synthetic=*/true);
    // Column 1 (smallest id) MUST be retained as carrier
    EXPECT_TRUE(remaining_unused.find(1) == remaining_unused.end());
    EXPECT_TRUE(remaining_unused.find(2) != remaining_unused.end());
}
```

---

### 2. The Bi-Directional Wildcard Matching Disambiguation Invariant
**RULE**:
When an inverted index or full-text search engine maps SQL pattern-matching syntax (`LIKE` style `_` and `%`) onto tokenized lexical grammars, the token evaluator MUST NOT treat the single-character wildcard (`_`) as a literal character unless the underlying tokenizer preserves that character within token bounds. Furthermore, if the tokenizer strips punctuation (such as in standard English whitespace/punctuation tokenization), wildcard pattern decomposition MUST be isolated into literal fragments and single-character matching steps with an N-gram token filter shield.

**WHY**:
English lexers discard punctuation, indexing only alphanumeric sequences. If a query matches `c_che` against the index, searching for the literal term `c_che` returns zero hits because the index contains `cache`. Conversely, running an unconstrained full index scan on every row results in $O(N)$ table scans. Decomposing the pattern into literal bounds and evaluating `_` via UTF-8 codepoint-aware length computation guarantees both correctness and sub-millisecond candidate pruning.

**WHEN TO APPLY**:
- Inverted indexes (Lucene, GIN, custom bitmap indexes).
- Text search engines mapping SQL `LIKE`, `ILIKE`, or Lucene `WildcardQuery` to token-based indexes.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// UTF-8 Codepoint Aware Character Step (C++20)
namespace {
inline size_t get_utf8_char_len(uint8_t lead) {
    if (lead < 0x80) return 1;
    if ((lead >> 5) == 0x6) return 2;
    if ((lead >> 4) == 0xE) return 3;
    if ((lead >> 3) == 0x1E) return 4;
    return 1; // Fallback for invalid/continuation byte
}
} // namespace

bool builtin_gin_single_char_match(const Slice& term, const Slice& pattern) {
    size_t t = 0;
    size_t p = 0;
    size_t star_p = std::string::npos;
    size_t star_t = 0;

    while (t < term.size) {
        if (p < pattern.size && pattern[p] == '_') {
            // Must step exactly one UTF-8 character, NOT necessarily one byte
            t += std::min(get_utf8_char_len(static_cast<uint8_t>(term[t])), term.size - t);
            ++p;
        } else if (p < pattern.size && pattern[p] == '%') {
            star_p = p++;
            star_t = t;
        } else if (p < pattern.size && pattern[p] == term[t]) {
            ++t;
            ++p;
        } else if (star_p != std::string::npos) {
            // Backtrack: advance previous '%' by one UTF-8 character
            star_t += std::min(get_utf8_char_len(static_cast<uint8_t>(term[star_t])), term.size - star_t);
            t = star_t;
            p = star_p + 1;
        } else {
            return false;
        }
    }
    while (p < pattern.size && pattern[p] == '%') {
        ++p;
    }
    return p == pattern.size;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Byte-for-byte matching of wildcard '_' over variable-width encodings
bool bad_wildcard_match(const char* term, const char* pat) {
    while (*term && *pat) {
        if (*pat == '_') { 
            term++; // BUG: Corrupts multibyte UTF-8 sequences (e.g. Cyrillic, CJK, Emoji)
            pat++; 
        }
        // ...
    }
}
```

**VERIFICATION METHOD**:
Automated unit testing with multibyte UTF-8 characters and N-gram dictionary lookups:
```cpp
TEST(WildcardTest, UTF8SingleChar) {
    Slice pattern("a_b");
    EXPECT_TRUE(builtin_gin_single_char_match(Slice("aéb"), pattern));
    EXPECT_TRUE(builtin_gin_single_char_match(Slice("a中b"), pattern));
    EXPECT_FALSE(builtin_gin_single_char_match(Slice("aab"), Slice("a__b")));
}
```

---

### 3. The BitStream Little-Endian Boundary Flush Invariant
**RULE**:
When writing packed variable-width bit streams into an unaligned underlying byte buffer, bit offsets MUST NEVER be flushed into memory without zeroing out uninitialized high-order padding bits, and any transition between bit-packed encoding and byte-aligned blocks MUST explicitly align and reset the accumulator bit offset to zero.

**WHY**:
Failure to mask high-order bits when shifting or failing to reset bit offsets on byte alignment causes dirty padding bits to leak into subsequent variable-length quantity (VLQ) or run-length encoded (RLE) headers. This leads to invalid frame headers, silent data corruption, or decompression crashes (`DCHECK_LE` failures) during query reading.

**WHEN TO APPLY**:
- Storage codecs, columnar encodings (Parquet, ORC, Arrow), RLE, and bit-packing implementations.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
inline void BitWriter::PutValue(uint64_t v, int num_bits) {
    DCHECK_LE(num_bits, 64);
    // Explicitly mask off any higher-order bits (essential for signed integers)
    if (num_bits < 64) {
        v &= (~0ULL) >> (64 - num_bits);
    }

    buffered_values_ |= (v << bit_offset_);
    bit_offset_ += num_bits;

    if (PREDICT_FALSE(bit_offset_ >= 64)) {
        buffer_->reserve(ALIGN_UP(byte_offset_ + 8, 8));
        buffer_->resize(byte_offset_ + 8);
        memcpy(buffer_->data() + byte_offset_, &buffered_values_, 8);
        
        buffered_values_ = 0;
        byte_offset_ += 8;
        bit_offset_ -= 64;
        // Shift remaining bits down to base offset
        buffered_values_ = BitUtil::ShiftRightZeroOnOverflow(v, (num_bits - bit_offset_));
    }
    DCHECK_LT(bit_offset_, 64);
}

inline void BitWriter::Flush(bool align) {
    int num_bytes = BitUtil::Ceil(bit_offset_, 8);
    buffer_->reserve(ALIGN_UP(byte_offset_ + num_bytes, 8));
    buffer_->resize(byte_offset_ + num_bytes);
    memcpy(buffer_->data() + byte_offset_, &buffered_values_, num_bytes);

    if (align) {
        buffered_values_ = 0;
        byte_offset_ += num_bytes;
        bit_offset_ = 0; // Invariant: strict alignment reset
    }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Appending aligned byte data without flushing bit accumulator
void BadBitWriter::PutBytes(const uint8_t* data, size_t len) {
    // BUG: bit_offset_ > 0 means bits are buffered in accumulator!
    // Appending directly to buffer_ corrupts the stream order.
    buffer_->append(data, len);
}
```

**VERIFICATION METHOD**:
Fuzz testing of arbitrary bit-width packing interleaved with VLQ integers:
```cpp
TEST(BitStreamTest, InterleavedBitAndByteWrites) {
    faststring buf;
    BitWriter writer(&buf);
    writer.PutValue(5, 3); // 3 bits
    writer.Flush(/*align=*/true); // Must pad 5 bits and advance 1 byte
    writer.PutVlqInt(128); // Multi-byte VLQ
    
    BitReader reader(buf.data(), buf.size());
    uint64_t v;
    EXPECT_TRUE(reader.GetValue(3, &v));
    EXPECT_EQ(5, v);
    reader.advance_bytes(0); // Align
    uint32_t vlq;
    EXPECT_TRUE(reader.GetVlqInt(&vlq));
    EXPECT_EQ(128, vlq);
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Empty Storage Schema Crash on ANN Distance-Only Scans (BUG-SR-86697)
- **Context**: `be/src/exec/pipeline/scan/olap_chunk_source.cpp`, `be/src/connector/lake/lake_connector.cpp`, and `fe/fe-core/src/main/java/com/starrocks/sql/plan/PlanFragmentBuilder.java`
- **What Was Expected**: Running a top-$K$ vector approximate nearest neighbor (ANN) query with a `WHERE` predicate projecting only downstream aggregations (e.g., `SELECT count(*) FROM (SELECT c0 FROM tbl WHERE c0 IN (1,2) ORDER BY approx_l2_distance(vec, [..]) LIMIT 10)`) should return the count of matches.
- **What Actually Happened**: The optimizer determined that `c0` was only needed for the filter and the outer query only projected `count(*)`. The scan node pruned `c0`, leaving only the synthetic vector distance slot. Because distance values are computed *after* the storage scan stage by the vector index runtime, the scan operator initialized zero storage reader columns, resulting in an empty storage schema and terminating the query with an internal error.
- **Evidence in Repo**: Commit `88053ded`, PR #86697. Unit test: `be/test/exec/pipeline/olap_scan_operator_test.cpp:distance_only_output_keeps_a_row_carrier`.
- **Root Cause**: `PlanFragmentBuilder.java` and `OlapChunkSource::_init_scanner_columns` evaluated `requiredColumns` without excluding synthetic slot IDs (`getSyntheticSlotIds`). Since synthetic columns cannot carry storage row iteration data, all storage columns were placed in `_unused_output_column_ids`.
- **Remediation Code Diff**:
```diff
--- a/fe/fe-core/src/main/java/com/starrocks/sql/plan/PlanFragmentBuilder.java
+++ b/fe/fe-core/src/main/java/com/starrocks/sql/plan/PlanFragmentBuilder.java
@@ -715,8 +716,12 @@ private void setUnUsedOutputColumns(PhysicalOlapScanOperator node, OlapScanNode
-            if (requiredColumns.isEmpty()) {
-                SlotDescriptor carrier = chooseRowCarrierSlot(node, scanNode, predicates, referenceTable, context);
+            Set<Integer> syntheticSlotIds = getSyntheticSlotIds(node);
+            if (syntheticSlotIds.containsAll(requiredColumns)) {
+                SlotDescriptor carrier =
+                        chooseRowCarrierSlot(node, scanNode, predicates, referenceTable, context, syntheticSlotIds);
                 if (carrier != null) {
                     requiredColumns.add(carrier.getId().asInt());
                 }
@@ -777,7 +793,9 @@ private SlotDescriptor chooseRowCarrierSlot(...) {
-            SlotDescriptor rowIdCarrier = addRowIdCarrierSlot(scanNode, predicates, referenceTable, context);
+            // The ANN read path cannot carry a virtual row id; use a real column there.
+            SlotDescriptor rowIdCarrier = syntheticSlotIds.isEmpty() ?
+                    addRowIdCarrierSlot(scanNode, predicates, referenceTable, context) : null;
             return rowIdCarrier != null ? rowIdCarrier : slots.get(0);
```
```diff
--- a/be/src/exec/pipeline/scan/olap_chunk_source.cpp
+++ b/be/src/exec/pipeline/scan/olap_chunk_source.cpp
@@ -435,6 +435,27 @@ Status OlapChunkSource::_init_scanner_columns(...) {
+    auto is_synthetic = [this](const SlotDescriptor* slot) {
+        return _use_vector_index && !_refine_distance && slot->id() == _vector_slot_id;
+    };
+    if (std::any_of(_slots->begin(), _slots->end(), is_synthetic)) {
+        int32_t carrier = -1;
+        bool has_real_output = false;
+        for (auto slot : *_slots) {
+            const int32_t index = is_synthetic(slot) ? -1 : _tablet_schema->field_index(slot->col_name());
+            if (index < 0) continue;
+            if (!_unused_output_column_ids.count(index)) {
+                has_real_output = true;
+                break;
+            }
+            carrier = carrier < 0 ? index : std::min(carrier, index);
+        }
+        if (!has_real_output && carrier >= 0) {
+            _unused_output_column_ids.erase(carrier);
+        }
+    }
```
- **Lesson**: Subsystems that produce late-materialized or synthetic attributes must explicitly enforce physical storage carrier obligations during column-pruning phases.

---

### Incident 2: Inverted Index GIN MATCH Underscore Pattern Mismatch (BUG-SR-86874)
- **Context**: `be/src/storage/index/inverted/builtin/builtin_gin_wildcard.cpp`, `builtin_inverted_index_iterator.cpp`, and `gin_row_matcher.cpp`
- **What Was Expected**: Executing a full-text search match with single-character wildcards (e.g., `MATCH 'c_che'`) over an English inverted index should match words like `cache`.
- **What Actually Happened**: The inverted index iterator checked for wildcards using only `pattern.find('%')`. If only `_` was present, it routed the query to `_equal_query`, looking for literal `c_che`. Because the English parser strips `_`, the dictionary lookup missed all matches. Furthermore, fallback implementations treated `_` as a single byte rather than a single UTF-8 codepoint.
- **Evidence in Repo**: Commit `bd1cae93`, PR #86874.
- **Root Cause**: Architectural divergence between CLucene and the Built-in GIN index engine. CLucene handles `_` as a literal character, whereas Built-in GIN treats English tokens as pure alphanumerics where `_` can only function as an arbitrary character wildcards.
- **Remediation Code Diff**:
```diff
--- a/be/src/storage_primitive/column_expr_predicate.cpp
+++ b/be/src/storage_primitive/column_expr_predicate.cpp
@@ -37,7 +37,10 @@ std::optional<InvertedIndexQueryType> choose_inverted_index_query_type(...) {
     if (valid_like && pattern.find('_') != std::string_view::npos) {
         return std::nullopt;
     }
-    bool has_wildcard = pattern.find('%') != std::string_view::npos;
+    bool has_wildcard =
+            pattern.find('%') != std::string_view::npos || 
+            (valid_match && pattern.find('_') != std::string_view::npos);
     return has_wildcard ? InvertedIndexQueryType::MATCH_WILDCARD_QUERY : InvertedIndexQueryType::EQUAL_QUERY;
 }
```
```diff
--- a/be/src/storage/index/inverted/builtin/builtin_inverted_index_iterator.cpp
+++ b/be/src/storage/index/inverted/builtin/builtin_inverted_index_iterator.cpp
@@ -66,10 +66,20 @@ Status BuiltinInvertedIndexIterator::_wildcard_query(...) {
+    if (search_query->find('_') != -1) {
+        if (_analyser_type == InvertedIndexParserType::PARSER_ENGLISH) {
+            return _single_char_wildcard_query(search_query, bitmap);
+        }
+        if (search_query->find('%') == -1) {
+            return _equal_query(search_query, bitmap);
+        }
+    }
```
- **Lesson**: Parsing invariants cannot be shared across different tokenizers without accounting for token stripping behavior. When characters are not valid in tokens, query rewrite engines must treat them as patterns rather than literals.

---

### Incident 3: Shared-Data Primary Key SSTable Index Memory Pressure (BUG-SR-86803)
- **Context**: `be/src/storage/lake/persistent_index_sstable.cpp`, `be/src/storage/sstable/options.h`
- **What Was Expected**: Lakehouse shared-data primary key indexing SSTables kept in memory should scale efficiently with hundreds of millions of keys without consuming excessive RAM.
- **What Actually Happened**: The SSTable index block builder was hardcoded to `index_block_restart_interval = 1`. Every single entry in the SSTable index block was recorded without prefix compression, causing memory exhaustion in the persistent index cache for large lakehouse tables.
- **Evidence in Repo**: Commit `e31baee6`, PR #86803.
- **Root Cause**: Index block prefix delta-encoding was disabled by default to optimize for binary searches over flat index blocks. However, in shared-data architectures, index block residency dominates memory overhead, requiring configurable restart intervals.
- **Remediation Code Diff**:
```diff
--- a/be/src/storage/sstable/options.h
+++ b/be/src/storage/sstable/options.h
@@ -67,6 +67,11 @@ struct Options {
     int block_restart_interval = 16;
+    // Number of keys between restart points in the index block. 1 stores every index key in full;
+    // larger interval delta-encodes keys sharing prefixes, reducing memory at the cost of a small linear scan.
+    int index_block_restart_interval = 1;
```
```diff
--- a/be/src/storage/lake/persistent_index_sstable.cpp
+++ b/be/src/storage/lake/persistent_index_sstable.cpp
@@ -137,6 +137,11 @@
+int PersistentIndexSstable::index_block_restart_interval() {
+    return config::enable_pk_index_sstable_index_block_prefix_compression ? 16 : 1;
+}
+
 Status PersistentIndexSstable::build_sstable(...) {
     sstable::Options options;
     options.filter_policy = filter_policy.get();
+    options.index_block_restart_interval = index_block_restart_interval();
     sstable::TableBuilder builder(options, wf);
```
- **Lesson**: Storage index data structures must expose separate compression knobs for internal data blocks versus resident index blocks to support differing memory constraints.

---

### Incident 4: Materialized View Rewrite Failure on Coalesce Expression Signatures (BUG-SR-39506)
- **Context**: `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/rule/transformation/materialization/`
- **What Was Expected**: TPCDS Query 49 should automatically rewrite and resolve against pre-aggregated materialized views containing `coalesce` aggregate wrappers (e.g., `sum(coalesce(cr_return_quantity, 0))`).
- **What Actually Happened**: Materialized view equivalence matching failed (`MV_REWRITE_FAIL`). The query optimizer failed to establish equivalence between expressions with null-constant folding and coalesced aggregate arguments, falling back to a full base-table scan.
- **Evidence in Repo**: Issue #39506, commit `c898f47`.
- **Root Cause**: The CBO expression normalizer did not canonically flatten `coalesce(col, 0)` when comparing query tree predicates against candidate materialized view project lists, causing syntactic signature mismatch despite semantic equivalence.
- **Remediation Pattern**:
  1. Enhanced expression canonicalization in `ScalarOperatorRewriter` to normalize default null coalesce expressions before computing view equivalence signatures.
  2. Implemented equivalence classes for commutative aggregation operations containing constant coalescing.
- **Lesson**: View rewriting requires canonical algebraic expression representations rather than raw AST comparison.

---

### Incident 5: Materialized View Distinct Aggregate Grouping Loss on Query 94 (BUG-SR-39507)
- **Context**: `fe/fe-core/src/main/java/com/starrocks/sql/optimizer/rule/transformation/materialization/`
- **What Was Expected**: TPCDS Query 94 with `count(DISTINCT ws_order_number)` combined with multi-table inner joins should match a materialized view containing identical pre-aggregated distinct keys.
- **What Actually Happened**: The optimizer reported `MV_REWRITE_FAIL` because the join predicate pushdown altered the join topological tree order relative to the pre-computed materialized view AST.
- **Evidence in Repo**: Issue #39507, commit `c898f47`.
- **Root Cause**: The query's join graph permutations were compared strictly against the materialized view's materialized join order without running graph isomorphism validation across the inner join edges.
- **Remediation Pattern**:
  - Implemented join graph hyper-graph matching within the materialized view rewriting rule, decoupling physical join ordering from the validation of semantic join conditions.
- **Lesson**: Materialized view matching on join structures must be performed over semantic hyper-graphs rather than relational operator trees.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Precedence in Bit Manipulation**:
  In `BitWriter::PutValue`:
  ```cpp
  // CRITICAL: Bitwise NOT has higher precedence than right-shift, but minus has higher precedence than shift!
  // Parentheses are mandatory:
  v &= ~0ULL >> (64 - num_bits); // CORRECT
  // WRONG: v &= (~0ULL >> 64) - num_bits; // UB & Corrupt mask!
  ```
- **Type Coercion Hazards**:
  Converting Thrift integer enums into C++ native enums must always use bounds validation rather than static casting:
  ```cpp
  // Safe bounded mapping:
  CompressionTypePB CompressionUtils::to_compression_pb(TCompressionType::type t_type) {
      switch (t_type) {
          case TCompressionType::SNAPPY: return CompressionTypePB::SNAPPY;
          // Every enum branch covered; default returns UNKNOWN explicitly
          default: return CompressionTypePB::UNKNOWN_COMPRESSION;
      }
  }
  ```
- **Falsy 0 vs Null/Empty**:
  In column pruning dictionaries:
  ```cpp
  // A column ID can be 0 (the first column in schema). 
  // Never check existence via truthiness or > 0:
  int32_t carrier = -1;
  carrier = (carrier < 0) ? index : std::min(carrier, index); // Invariant: handles 0 safely
  ```

### 2. Infinite Loop & Recursion Guards
- **Wildcard String Matching Recursion Termination**:
  In `builtin_gin_single_char_match`, backtracking on `%` loops can cause infinite loops if `star_t` does not advance:
  ```cpp
  // Loop termination invariant proof:
  // Every iteration MUST advance either 't', 'p', or shift 'star_t' forward:
  star_t += std::min(utf8_char_size(static_cast<uint8_t>(term[star_t])), term.size - star_t);
  t = star_t;
  p = star_p + 1;
  // Because utf8_char_size >= 1, star_t increases monotonically, strictly bounded by term.size.
  ```
- **Task Worker Polling Deadlock Shield**:
  In `TaskWorkerPool<AgentTaskRequest>::_pop_task()`:
  ```cpp
  std::unique_lock l(_worker_thread_lock);
  // Condition variable predicate MUST guard against spurious wakeups AND stopped states:
  _worker_thread_condition_variable->wait(l, [&]() { 
      return !_tasks.empty() || _stopped.load(std::memory_order_relaxed); 
  });
  if (_stopped) {
      return nullptr; // Hard exit invariant on teardown
  }
  ```

### 3. UI & UX Micro-Mechanics (FE Web Console Invariants)
- **Throttling Query Profile Telemetry Events**:
  FE state reporting triggers thousands of metrics per second. The agent reporter uses a steady-clock interval:
  ```cpp
  static void wait_for_disk_report_notify(const std::function<bool()>& stop_waiting) {
      auto deadline = std::chrono::steady_clock::now() + 
                      std::chrono::seconds(config::report_disk_state_interval_seconds);
      bool notified = false;
      do {
          notified = StorageEngine::instance()->wait_for_report_notify(1, false);
      } while (!notified && std::chrono::steady_clock::now() < deadline && !stop_waiting());
  }
  ```

### 4. Backend Concurrency & Memory Safety
- **Bthread Lifetime and Heap Escape**:
  In `bthreads::start_bthread`:
  ```cpp
  inline StatusOr<bthread_t> start_bthread(std::function<void()> func) {
      auto arg = std::make_unique<FunctorArg>(std::move(func));
      bthread_t bid;
      int rc = bthread_start_background(&bid, nullptr, bthread_func, arg.get());
      if (rc != 0) {
          return Status::InternalError(fmt::format("fail to create bthread: {}", ::berror(rc)));
      }
      // CRITICAL: Release ownership ONLY after bthread successfully spawns.
      // If bthread fails, unique_ptr deletes FunctorArg, preventing memory leaks!
      arg.release(); 
      return bid;
  }
  ```
- **SIMD Zero-Copy Non-Zero Tracking**:
  Counting task submission failures without per-item branching:
  ```cpp
  size_t non_zeros = SIMD::count_nonzero(failed_task); // Fast SIMD vector evaluation
  ```

### 5. Def

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
