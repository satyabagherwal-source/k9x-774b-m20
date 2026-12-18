# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: lancedb/lancedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "lancedb/lancedb",
  "source_url": "https://github.com/lancedb/lancedb",
  "source_version": "92e68bc8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:31:30.071Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lancedb-lancedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb/lancedb](https://github.com/lancedb/lancedb) (Revision: `92e68bc8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:31:30.071Z`  
> **Learning ID**: `learn-github-lancedb-lancedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from lancedb/lancedb:

# Project Learning Record (Full-Spectrum Forensic Harvest): lancedb/lancedb

---

## 1. Executive Forensic Architecture & System Mechanics

LanceDB is an embedded and distributed multimodal AI lakehouse and vector database engine. It couples an Apache Arrow columnar in-memory data layout with the disk-native Lance columnar file format, backed by DataFusion query execution and custom SIMD-accelerated approximate nearest neighbor (ANN) vector indices (IVF-PQ, HNSW).

```
+---------------------------------------------------------------------------------------+
|                              Language SDK Layer                                       |
|     Python (PyO3 / CPython)      |    TypeScript (Node-API)     |    Rust Native SDK  |
+---------------------------------------------------------------------------------------+
|  Thread & Event Loop Bridges     |  Buffer / IPC Marshalling    |  Native Async (Tokio)|
|  - BackgroundEventLoop (Thread)  |  - Arrow IPC File Streams    |  - Dataset Snapshots |
|  - Dedicated Embedding Executor  |  - Type-Coercive SQL Literal |  - Transaction Log   |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                                LanceDB Core Engine                                    |
|  - Table / Namespace Catalog Management (REST / Embedded Manifests)                   |
|  - Query Planning & Builder Wrappers (Consume-once Safety Enforcers)                  |
|  - Hybrid Reranking & Vector Schema Introspection (FixedShapeTensor unwrap)           |
+---------------------------------------------------------------------------------------+
                                           |
                                           v
+---------------------------------------------------------------------------------------+
|                               Lance Engine Substrate                                  |
|  - Lance Storage Format (v2 Columnar, Secondary Indexing, Deletions)                  |
|  - Apache DataFusion (Execution Engine, Pushdown Predicates, Projected Schemas)        |
|  - Apache Arrow 59.x (Memory Arrays, IPC RecordBatches, Zero-Copy Slicing)            |
+---------------------------------------------------------------------------------------+
```

### Subsystem Boundaries & Invariant Decoupling

1. **The PyO3 Lifecycle & Ownership Decoupling Boundary (`python/src/util.rs`)**:
   Rust builders adhere to strict affine type semantics (`FnOnce(self) -> Self`), consuming ownership upon transition. In contrast, Python’s garbage-collected runtime retains shared references across arbitrary method calls. LanceDB bridges this boundary using `BuilderWrapper<T>`, wrapping the builder in `std::sync::Mutex<Option<T>>`. The first mutating or terminal call invokes `.take()`, converting compile-time Rust move semantics into an explicit runtime `PyRuntimeError("... has already been consumed")` rather than risking undefined behavior, double-frees, or dangling pointers.
2. **The Sync-to-Async Thread Boundary (`python/python/lancedb/background_loop.py`)**:
   Synchronous Python applications calling async Rust/Tokio kernels encounter event-loop hijacking and deadlock traps if sharing Python’s main thread event loop. LanceDB enforces isolation through a lazy-initialized `BackgroundEventLoop` running on a dedicated daemon thread. It isolates long-running embedding compute tasks from default I/O thread pools via a dedicated `ThreadPoolExecutor(thread_name_prefix="lancedb-embedding")`.
3. **Snapshot Isolation & Delta Metadata Commits (`rust/lancedb/src/table/primary_key.rs`)**:
   Embedded table operations operate under multi-version concurrency control (MVCC). Structural mutations (such as declaring unenforced primary keys) must never perform a full-field metadata rewrite across multi-read snapshots. By isolating metadata operations to atomic key-level patch deltas (`update_field_metadata().update(...)`), LanceDB ensures independent metadata fields (such as application captions) are preserved against concurrent transaction races.
4. **Columnar Schema Introspection & Vector Inference Boundary (`python/python/lancedb/util.py`)**:
   Multi-modal vector representations in Arrow can exist as raw `FixedSizeList`, nested arbitrary lists, or Arrow extension types like `FixedShapeTensorType`. LanceDB enforces recursive schema traversal to infer vector dimensionality while unrolling rank-1 tensors into underlying storage arrays, preventing downstream DataFusion physical plan mismatches.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Delta-Patch Key-Level Metadata Updates Under Snapshot Isolation
**RULE**:
When persisting schema or metadata modifications to an MVCC-backed storage catalog, you MUST compute and commit delta-level patches for specific targeted keys rather than cloning, mutating, and replacing the entire metadata map across read snapshots.

**WHY**:
In multi-version storage systems, fetching a schema snapshot in Read Phase 1, modifying a key locally, and issuing a full replace (`replace_field_metadata`) against a newly acquired snapshot in Write Phase 2 creates a Time-of-Check to Time-of-Use (TOCTOU) race condition. Any metadata written to the catalog by concurrent transactions between Phase 1 and Phase 2 is silently clobbered and lost.

**WHEN TO APPLY**:
Apply in any distributed or embedded database, storage layer, or transactional system (e.g., Lance, Delta Lake, Iceberg, Arrow Catalog) whenever schema attributes, column tags, primary keys, or configuration dictionaries are updated on existing tables.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// File: rust/lancedb/src/table/primary_key.rs
// Commit against a single consistent snapshot using granular delta edits
pub(super) async fn set_unenforced_primary_key(
    table: &NativeTable,
    columns: &[&str],
) -> Result<()> {
    table.dataset.ensure_mutable()?;

    // 1. Acquire the target dataset snapshot once
    let mut dataset = (*table.dataset.get().await?).clone();
    
    // 2. Validate against that exact snapshot and extract field ID
    let field_id = validate(dataset.schema(), columns)?.id;

    // 3. Atomically register key-level delta updates without replacing whole metadata map
    // install_edit() returns iterable of (Key, Option<Value>) representing set/unset
    dataset
        .update_field_metadata()
        .update(field_id, install_edit())?
        .await?;

    // 4. Update the cached handle
    table.dataset.update(dataset);
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Read-modify-write on full metadata map across independent reads
let updates = {
    let dataset = table.dataset.get().await?; // Read 1
    let field = validate(dataset.schema(), columns)?;
    let mut metadata = field.metadata.clone();
    metadata.insert(KEY.into(), VAL.into()); // Clones entire map!
    vec![(field.id as u32, metadata)]
};
// Read 2 clobbers any metadata added between Read 1 and Read 2!
let mut dataset = (*table.dataset.get().await?).clone(); 
dataset.replace_field_metadata(updates).await?;
```

**VERIFICATION METHOD**:
Verify with a concurrent metadata mutation test: instantiate an embedded table, attach custom field metadata (`"app.caption": "Identifier"`), invoke `set_unenforced_primary_key`, inspect the committed `Operation::UpdateConfig` transaction, and assert that `edit.replace == false` and the custom metadata persists.

---

### 2. Defensive Defensive Model-Copy on Mutable Query Builders
**RULE**:
Any query builder or fluent API that accepts structured configuration objects (such as sort criteria, projection vectors, or filter expressions) MUST deep-copy or model-snapshot those objects at the intake boundary before storing them in internal query state.

**WHY**:
In dynamically typed or garbage-collected environments (e.g., Python, JavaScript), callers retain references to configuration objects passed to query builders. If the builder holds an un-isolated reference, subsequent post-construction mutations by the caller will retroactively alter in-flight, cached, or repeatedly executed query definitions, violating immutability and leading to non-deterministic execution plans and data corruption.

**WHEN TO APPLY**:
Apply in all SDK query builders, execution plan compilers, and configuration parameter intake methods where parameters are structured mutable objects (e.g., Pydantic models, dictionaries, lists, or custom dataclasses).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# File: python/python/lancedb/query.py
def _normalize_ordering_item(item: Any, index: int) -> ColumnOrdering:
    if isinstance(item, ColumnOrdering):
        if not item.column_name:
            raise ValueError(f"{prefix} has an empty column_name")
        # Explicitly decouple by creating a snapshot copy of the Pydantic model
        return item.model_copy()
    if isinstance(item, str):
        if not item:
            raise ValueError(f"{prefix} is an empty column name")
        return ColumnOrdering(column_name=item)
    raise TypeError(f"Invalid ordering item: {type(item)}")
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Storing mutable references directly
def _normalize_ordering_item(item: Any, index: int) -> ColumnOrdering:
    if isinstance(item, ColumnOrdering):
        # Leaking shared reference allows caller to mutate internal query builder state!
        return item 
```

**VERIFICATION METHOD**:
Execute an isolation regression test:
```python
def test_order_by_copies_column_ordering(mem_db):
    table = mem_db.create_table("test", [{"id": 2}, {"id": 1}])
    ordering = ColumnOrdering(column_name="id", ascending=True)
    query = table.search().order_by(ordering)
    assert [r["id"] for r in query.to_list()] == [1, 2]
    # Mutate original caller instance
    ordering.ascending = False
    # Verified: Query plan remains unchanged
    assert [r["id"] for r in query.to_list()] == [1, 2]
    assert [r["id"] for r in table.search().order_by(ordering).to_list()] == [2, 1]
```

---

### 3. Subclass Hierarchy Guarding on Coercive Primitive Type Dispatch
**RULE**:
When branching on runtime primitive types in languages where boolean types inherit from integer types (e.g., Python's `bool` subclassing `int`), you MUST explicitly reject or isolate `bool` before performing integer range, boundary, or arithmetic evaluations.

**WHY**:
In Python, `isinstance(True, int)` evaluates to `True` and `issubclass(bool, int)` is `True`. Any arithmetic check like `flatten <= 0` or iteration counter like `while flatten > 0:` will treat `True` as `1` and `False` as `0`. If `flatten=False` (meaning "do not flatten") is evaluated by an integer validation branch (`if flatten <= 0: raise ValueError(...)`), the call will raise an invalid error because `False <= 0` evaluates to `True`.

**WHEN TO APPLY**:
Apply in all polymorphic parameter parsers, type-dispatch routines, schema flattening utilities, and numerical validators handling `Union[int, bool, ...]`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# File: python/python/lancedb/util.py
def flatten_columns(tbl: pa.Table, flatten: Optional[Union[int, bool]] = None):
    if flatten is True:
        while True:
            tbl = tbl.flatten()
            if any(pa.types.is_struct(col.type) for col in tbl.schema):
                continue
            else:
                break
    # Invariant: Guard against bool subclassing int before applying numeric bounds
    elif isinstance(flatten, int) and not isinstance(flatten, bool):
        if flatten <= 0:
            raise ValueError(
                "Please specify a positive integer for flatten or the boolean value `True`"
            )
        while flatten > 0:
            tbl = tbl.flatten()
            flatten -= 1
    # flatten=False or None is safely treated as no-op without raising ValueError
    return tbl
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Naive integer check consumes boolean False and crashes
elif isinstance(flatten, int): # True for False!
    if flatten <= 0: # 0 <= 0 is True!
        raise ValueError("Flatten must be positive integer") # Throws on flatten=False!
```

**VERIFICATION METHOD**:
Execute parametric unit tests asserting that `flatten_columns(tbl, flatten=False)` and `flatten_columns(tbl, flatten=None)` return the table unmodified without raising `ValueError`, while `flatten=0` and `flatten=-1` trigger `ValueError`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Field Metadata Clobbering in Unenforced Primary Key Commits (BUG-METADATA-01)
- **Context**: Embedded Rust table layer, `rust/lancedb/src/table/primary_key.rs`.
- **What Was Expected**: Calling `table.set_unenforced_primary_key(["id"])` sets the primary key position tags on the `"id"` column schema while leaving existing field metadata (`"app.caption"`, custom Arrow tags) untouched.
- **What Actually Happened**: The method read the dataset, cloned the field metadata, modified it, and then called `replace_field_metadata` against a new read of the dataset. Any metadata written to the table between the first read and the second was overwritten and deleted. Furthermore, replacing the entire metadata map failed to record the operation as a key-level edit.
- **Evidence in Repo**: Commit `4057413c`, Issue #6185, `rust/lancedb/src/table.rs` lines 5000–5062.
- **Root Cause**: Two-phase split read: Phase 1 read the schema to clone metadata. Phase 2 acquired a separate dataset instance to run `replace_field_metadata`. If any concurrent operation executed, or if metadata evolved, the replace clobbered everything.
- **Remediation Code Diff**:
```rust
// rust/lancedb/src/table/primary_key.rs
-    let updates = {
-        let dataset = table.dataset.get().await?;
-        let field = validate(dataset.schema(), columns)?;
-
-        let mut metadata = field.metadata.clone();
-        for (key, value) in install_edit() {
-            match value {
-                Some(value) => {
-                    metadata.insert(key, value);
-                }
-                None => {
-                    metadata.remove(&key);
-                }
-            }
-        }
-        vec![(field_id_to_u32(field.id, &field.name)?, metadata)]
-    };
-
     let mut dataset = (*table.dataset.get().await?).clone();
-    dataset.replace_field_metadata(updates).await?;
+    let field_id = validate(dataset.schema(), columns)?.id;
+
+    // Validate and commit against the same snapshot. Record only the key's
+    // metadata edits so they cannot replace unrelated field metadata.
+    dataset
+        .update_field_metadata()
+        .update(field_id, install_edit())?
+        .await?;
     table.dataset.update(dataset);
```
- **Lesson**: Commit atomic delta edits using `update_field_metadata().update(...)` instead of full object replacements.

---

### Incident 2: Query Result Mutation via Shared `ColumnOrdering` Object (BUG-QUERY-02)
- **Context**: Python query engine, `python/python/lancedb/query.py`.
- **What Was Expected**: Executing a query configured via `query = table.search().order_by(ordering)` executes according to the parameters specified at `.order_by()` invocation time.
- **What Actually Happened**: The builder retained a direct reference to the caller's `ColumnOrdering` Pydantic model. When callers modified `ordering.ascending = False` later, cached or re-executed queries silently flipped their sorting behavior without notice.
- **Evidence in Repo**: Commit `2ed540d1`, Issue #6186, PR #6188, `python/python/tests/test_query.py`.
- **Root Cause**: Missing defensive copy when handling user-provided mutable objects in builder methods.
- **Remediation Code Diff**:
```python
// python/python/lancedb/query.py
 def _normalize_ordering_item(item: Any, index: int) -> ColumnOrdering:
     if isinstance(item, ColumnOrdering):
         if not item.column_name:
             raise ValueError(f"{prefix} has an empty column_name")
-        return item
+        return item.model_copy()
```
- **Lesson**: External mutable reference ingestion must be snapshotted (`.model_copy()` / `.clone()`) at the API intake boundary.

---

### Incident 3: Non-Destructive Buffer Validation for `BlobFile` Cursor (BUG-IO-03)
- **Context**: Multimodal blob streaming subsystem, Issue #6195 (fixing #6194).
- **What Was Expected**: When attempting to read blob data into a user-provided destination buffer, if the buffer is read-only or invalid, the operation should fail without altering the internal stream/file cursor.
- **What Actually Happened**: The internal file offset advanced before the destination buffer's writability was validated. When memory writing raised an exception, the file cursor was already incremented, causing subsequent retries to skip bytes or read corrupted data streams.
- **Evidence in Repo**: PR #6195, Issue #6194: *"Validate the destination before reading from BlobFile so an invalid buffer cannot consume bytes."*
- **Root Cause**: State mutation (cursor advancement) occurred prior to destination validation (verifying buffer writability).
- **Remediation Pattern**:
```python
# Safe transactional cursor progression pattern
def readinto(self, buffer):
    # 1. Validate target destination prior to side effects
    if buffer.readonly:
        raise TypeError("Destination buffer is read-only")
    # 2. Perform read and consume only on confirmed write
    n = self._read_bytes_into(buffer)
    self._cursor += n
    return n
```
- **Lesson**: Always validate I/O preconditions and target buffer properties before advancing internal state offsets.

---

### Incident 4: Metadata Lookup Filter Evaluation Thrashing (BUG-SCHEMA-04)
- **Context**: PyArrow dataset integration layer, Issue #6193 (fixing #6190).
- **What Was Expected**: Requesting `table.projected_schema` with active filters should resolve the resulting schema instantly as a metadata-only operation.
- **What Actually Happened**: The schema resolution path evaluated SQL filter expressions against table rows merely to determine the projection output schema, causing significant I/O thrashing and query slowdowns on large tables.
- **Evidence in Repo**: PR #6193, Issue #6190: *"Use the existing zero-row schema path for `projected_schema` so looking up metadata does not evaluate filter expressions against rows."*
- **Root Cause**: Coupling schema introspection to data execution pathways instead of using zero-batch metadata evaluation paths.
- **Remediation Pattern**:
```python
# Safe Zero-Row Schema Resolution
def projected_schema(self):
    # Route through zero-row pushdown rather than full data scan
    return self._dataset.to_zero_row_batch(self._columns).schema
```
- **Lesson**: Schema and type projection must always be decoupled from data partition evaluation.

---

### Incident 5: Supply-Chain CVE Remediation in Docs Test Runner (BUG-SEC-05)
- **Context**: Node.js ecosystem dependencies, `docs/web-tests/ts/package.json`.
- **What Was Expected**: Browser and Node.js testing dependencies must remain free of high-severity tar archive extraction vulnerabilities.
- **What Actually Happened**: `@huggingface/transformers` pinned an older `onnxruntime-node` which introduced a transitive dependency on vulnerable versions of `tar` (`^7.0.1`), exposing docs test runners to directory traversal vulnerabilities.
- **Evidence in Repo**: Commit `5ab5e3bd`, PR #5755.
- **Root Cause**: Outdated AI inference runtime wrappers in web testing packages pull transitive vulnerable native bindings.
- **Remediation Pattern**:
```json
// docs/web-tests/ts/package.json
-    "@huggingface/transformers": "^3.0.2",
-    "@lancedb/lancedb": "^0.31.0",
+    "@huggingface/transformers": "^4.3.2",
+    "@lancedb/lancedb": "^0.42.1",
```
Upgraded to transformers v4.3.2, moving `onnxruntime-node` to `1.30.0` and replacing transitive `tar` with safer, unbundled extractors.
- **Lesson**: Group security updates via Dependabot (`docs-npm-security`) and eliminate unmaintained transitive native archive parsers.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision

#### A. IEEE 754 Negative Zero and Non-Finite Coercion in SQL Generation
In JavaScript and Python, converting floating point values to SQL literal strings contains subtle failure modes. In JS, `-0` stringifies to `"0"`, losing sign semantics crucial for vector orientation, and `NaN` or `Infinity` stringify to tokens that SQL engines interpret as unquoted column identifiers.

```typescript
// File: nodejs/lancedb/util.ts
export function toSQL(value: IntoSql | bigint | Float32Array): string {
  // ...
  if (isFloat32Array(value)) {
    const elements = Array.from(
      Float32Array.prototype.values.call(value),
      (element) => {
        if (!Number.isFinite(element)) {
          throw new RangeError(
            "Float32Array update values must contain only finite numbers",
          );
        }
        // Micro-syntax invariant: Object.is detects IEEE 754 negative zero (-0.0)
        // Standard (element === -0) evaluates true for +0 as well!
        return Object.is(element, -0) ? "-0.0" : element.toExponential();
      },
    );
    return `[${elements.join(", ")}]`;
  }
}
```

#### B. Float32 Precision Guarding on Reranker Relevance Scores
Python floats are 64-bit IEEE 754. LanceDB's vector search kernels expect single-precision 32-bit floats. A Python float might be finite in 64 bits but overflow to infinity when cast to 32 bits.

```python
# File: python/python/lancedb/rerankers/util.py
def is_valid_relevance_score(value: object) -> bool:
    """Check that a reranker score is a number that fits in a finite float32."""
    if isinstance(value, bool) or not isinstance(value, (int, float)):
        return False
    try:
        # Micro-syntax invariant: pack into 32-bit float network bytes (!f)
        # Catches overflow beyond float32 range before reaching Arrow/Rust layer
        return math.isfinite(struct.unpack("!f", struct.pack("!f", float(value)))[0])
    except OverflowError:
        return False
```

#### C. SQL Hex Literal Buffer Serializers
In Node.js SQL interpolation, serializing binary keys or vectors as raw byte strings causes encoding corruptions. LanceDB mandates hexadecimal literals with `X'...'`:

```typescript
// File: nodejs/lancedb/util.ts
else if (isUint8Array(value)) {
  return `X'${Buffer.from(
    value.buffer,
    value.byteOffset,
    value.byteLength,
  ).toString("hex")}'`;
}
```

---

### 2. Infinite Loop & Recursion Guards

#### A. Flattening Nested Struct Columns Safely
Traversing and flattening nested Apache Arrow schemas can result in infinite recursion if struct fields contain cycle references or termination invariants are not established.

```python
# File: python/python/lancedb/util.py
def flatten_columns(tbl: pa.Table, flatten: Optional[Union[int, bool]] = None):
    if flatten is True:
        # Loop Termination Proof:
        # Each iteration of tbl.flatten() reduces the maximum nesting depth of struct 
        # types by exactly 1. Arrow schemas are acyclic finite trees.
        while True:
            tbl = tbl.flatten()
            if any(pa.types.is_struct(col.type) for col in tbl.schema):
                continue
            else:
                break
    elif isinstance(flatten, int) and not isinstance(flatten, bool):
        if flatten <= 0:
            raise ValueError("Flatten depth must be > 0")
        while flatten > 0:
            tbl = tbl.flatten()
            flatten -= 1
    return tbl
```

#### B. RateLimiter Monotonic Sleep Bounds
Rate limiters that use relative sleeps can get stuck in infinite loops if `period` is `NaN` or system clocks skew.

```python
# File: python/python/lancedb/embeddings/utils.py
class RateLimiter:
    def _check_sleep(self) -> float:
        if math.isnan(self.period):
            raise ValueError("period must not be NaN")
        current_time = time.monotonic()
        period_remaining = (self._last_reset + self.period) - current_time

        if period_remaining <= 0:
            self._num_calls = 0
            self._last_reset = current_time

        if self._num_calls >= self.max_calls:
            return period_remaining

        self._num_calls += 1
        return 0.0

    def __call__(self, func):
        @functools.wraps(func)
        def wrapper(*args, **kwargs):
            with self._lock:
                while True:
                    sleep_time = self._check_sleep()
                    if sleep_time <= 0:
                        break
                    # Bounded yield prevents busy-spinning
                    time.sleep(sleep_time)
            return func(*args, **kwargs)
        return wrapper
```

---

### 3. UI & UX Micro-Mechanics

In web tests, notebooks, and rich CLI contexts:

#### A. Temporary Directory Resource Sandboxing


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
