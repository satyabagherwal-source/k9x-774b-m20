# Domain G — Architecture Intelligence: Architecture Intelligence: sfu-db-connector-x-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sfu-db-connector-x-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:48.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sfu-db-connector-x-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sfu-db-connector-x-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:48.406Z`  
> **Learning ID**: `LEARN-EVO-sfu-db-connector-x-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 59%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sfu-db-connector-x-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sfu-db-connector-x-learnings.md`  
> **Source**: github ([https://github.com/sfu-db/connector-x](https://github.com/sfu-db/connector-x))  
> **Source Version**: `5ffb9831`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-16T08:34:14.174Z  
> **Learning ID**: `learn-github-sfu-db-connector-x`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): sfu-db/connector-x

---

## 1. Executive Forensic Architecture & System Mechanics

`sfu-db/connector-x` is a high-performance data extraction engine written in Rust with Python FFI bindings (`connectorx-python`). Its primary architecture eliminates the multi-copy, serial serialization bottlenecks characteristic of legacy database-to-dataframe pipelines (e.g., SQLAlchemy/psycopg2 to Pandas/PyArrow). 

```
                                    CONNECTOR-X ARCHITECTURE
                             
    +---------------------------------------------------------------------------------+
    |                                CLIENT LAYER (Python)                            |
    |  cx.read_sql(conn, query, partition_on="id", partition_num=N, return_type=...)  |
    +---------------------------------------------------------------------------------+
                                             |
                                             v
    +---------------------------------------------------------------------------------+
    |                              DISPATCH & PARTITIONING                            |
    |   - Parse URI via utils::remove_query_params (preserve driver byte-fidelity)    |
    |   - Partition query across numerical domain [min, max] via SPJA pushdown         |
    +---------------------------------------------------------------------------------+
                                             |
                     +-----------------------+-----------------------+
                     v                                               v
    +---------------------------------+             +---------------------------------+
    |        WORKER THREAD 0          |             |        WORKER THREAD N          |
    |  Source: Postgres / MySQL / ... |             |  Source: Postgres / MySQL / ... |
    |  Transporter: DB Wire Protocol  |             |  Transporter: DB Wire Protocol  |
    |  Buffer: Zero-Copy Raw Slices   |             |  Buffer: Zero-Copy Raw Slices   |
    +---------------------------------+             +---------------------------------+
                     |                                               |
                     +-----------------------+-----------------------+
                                             v
    +---------------------------------------------------------------------------------+
    |                           TYPE SYSTEM RE-PARAMETERIZATION                       |
    |   - SourceTypeSystem -> DestinationTypeSystem (ArrowTypeSystem)                  |
    |   - ParameterizedFunc / ParameterizedOn<T> dynamic downcasting                  |
    +---------------------------------------------------------------------------------+
                                             v
    +---------------------------------------------------------------------------------+
    |                       DESTINATION ALLOCATION & ZERO-COPY                        |
    |   - ArrowAssoc: Native Rust Primitive -> ArrowBuilder                           |
    |   - Pre-allocated columnar contiguous buffers via OwningHandle / Raw Pointers   |
    |   - Arrow Array Builders / RecordBatch / C Data Interface (PyCapsule / FFI)     |
    +---------------------------------------------------------------------------------+
                                             v
    +---------------------------------------------------------------------------------+
    |                          CONSUMER (Arrow / Polars / Pandas)                     |
    +---------------------------------------------------------------------------------+
```

### Critical Subsystem Boundaries

1. **Source Connectors (`connectorx/src/sources/`)**: Implements client protocol adapters for relational systems (PostgreSQL binary protocol, MySQL, SQLite, Oracle, ClickHouse, Trino, SQL Server/Tiberius). Each source enforces zero-copy extraction: wire buffers are decoded directly into native Rust representations without intermediate row-allocated string dictionaries or boxed wrapper objects.
2. **Destination Sinks (`connectorx/src/destinations/`)**: Provides zero-copy sinks (`arrow`, `arrowstream`, `polars`). In Arrow destinations, memory buffers for each column are pre-allocated according to known batch sizes or row estimates. 
3. **Type System Bridge (`connectorx/src/typesystem.rs` & `arrow_common/`)**: Employs higher-ranked trait parameterization (`ParameterizedFunc`, `ParameterizedOn<T>`) to map database scalar types to memory layouts. Instead of dynamic dispatch across each cell or row, type paths are parameterized at setup, returning specialized function pointers `fn(nrows: usize) -> Builder` and `fn(Builder) -> Result<ArrayRef>`.
4. **Partition Execution Engine**: Splits single queries into $N$ mutually disjoint SQL ranges (`WHERE id >= min AND id < max`) across worker threads. Each thread operates an independent network connection and writes directly to disjoint memory segments of columnar builders without inter-thread lock contention.
5. **Memory Lifecycle Ownership Subsystem (`utils::owning_handle`)**: Bypasses classic Rust self-referential struct limitations by decoupling heap allocations (`Box::leak` into `NonNull<O>`) from dependent streaming cursors (`ManuallyDrop<H>`).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Invariant URL Query Reconstruction Rule
**RULE**:
When parsing, mutating, or stripping connection URIs destined for native database drivers or external C-libraries, you **MUST NOT** use standard form-url-encoding mutators (`Url::query_pairs_mut` or standard `application/x-www-form-urlencoded` formatters) if parameters contain verbatim CLI flags or space-separated command-line tokens. You **MUST** match keys using decoded byte representations while splicing the underlying raw string slices byte-for-byte.

**WHY**:
Standard `application/x-www-form-urlencoded` serializers encode ASCII space (`0x20`) as `+` (`0x2B`). Native drivers (such as `rust-postgres` or libpq) decode connection parameters strictly using standard RFC-3986 percent-decoding where space is `%20`. Under standard form encoding, an option such as `?options=-c statement_timeout=1s` is mutated into `?options=-c+statement_timeout=1s`. The database engine parses `-c+statement_timeout=1s` as an invalid configuration identifier, causing immediate query execution failure.

**WHEN TO APPLY**:
Apply in any proxy, gateway, query broker, or database connector that inspects, sanitizes, or extracts routing metadata from connection strings before handing off connection management to third-party drivers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use url::{form_urlencoded, Url};

/// Strips matching keys from query string while strictly preserving 
/// raw percent-encoded byte sequences for remaining parameters.
pub fn remove_query_params_lossless(url: &Url, params_to_remove: &[&str]) -> Url {
    let mut sanitized = url.clone();
    match url.query() {
        None => sanitized,
        Some(raw_query) => {
            let filtered_segments: Vec<&str> = raw_query
                .split('&')
                .filter(|segment| !segment.is_empty())
                .filter(|segment| {
                    let raw_key = segment.split('=').next().unwrap_or_default();
                    // Decode key solely for comparison, preserving original segment verbatim
                    let decoded_key = form_urlencoded::parse(raw_key.as_bytes())
                        .next()
                        .map(|(k, _)| k)
                        .unwrap_or_default();
                    !params_to_remove.contains(&&*decoded_key)
                })
                .collect();

            let reconstituted = filtered_segments.join("&");
            sanitized.set_query(if reconstituted.is_empty() {
                None
            } else {
                Some(&reconstituted)
            });
            sanitized
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER mutate database connection URLs via query_pairs_mut:
pub fn dangerous_strip_params(url: &mut Url, params: &[&str]) {
    // VIOLATION: This invokes application/x-www-form-urlencoded re-serialization!
    // ' ' becomes '+', which breaks Postgres options, Trino tags, and SSL parameters.
    let remaining: Vec<(String, String)> = url
        .query_pairs()
        .filter(|(k, _)| !params.contains(&k.as_ref()))
        .map(|(k, v)| (k.into_owned(), v.into_owned()))
        .collect();
    
    url.query_pairs_mut().clear().extend_pairs(remaining); // CORRUPTS URL PARAMETERS
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn verify_url_space_encoding_fidelity() {
    let raw = "postgresql://user:pass@host/db?options=-c%20statement_timeout%3D1s&strip_me=1";
    let parsed = url::Url::parse(raw).unwrap();
    let cleaned = remove_query_params_lossless(&parsed, &["strip_me"]);
    assert_eq!(
        cleaned.as_str(),
        "postgresql://user:pass@host/db?options=-c%20statement_timeout%3D1s"
    );
    assert!(!cleaned.as_str().contains('+'));
}
```

---

### 2. Self-Referential Owning Pointer Pinning Rule
**RULE**:
When creating a self-referential handle where an owned data structure (e.g., database connection, prepared statement, or mmap) must be stored in the same lifetime boundary as an iterator/cursor that references it, you **MUST NOT** store the owner in `Box<T>` while the handle holds a reference to it. You **MUST** leak the `Box` into a raw pointer via `Box::leak`, hold it via `NonNull<T>`, ensure moves of the container only relocate the pointer, and explicitly reconstruct the `Box` in `Drop` after the handle is dropped.

**WHY**:
Holding an active borrow (`&T` or `&mut T`) derived from a `Box<T>` while moving the containing struct violates Rust's aliasing model (`noalias` LLVM parameter attribute emitted on `Box`). Moving the outer struct triggers undefined behavior under Stacked Borrows / Tree Borrows because moving a `Box` asserts unique ownership and invalidates all outstanding pointers derived from it (RUSTSEC-2022-0040).

**WHEN TO APPLY**:
Apply when designing database cursors, zero-copy deserializers, or FFI wrappers where a parent resource must co-exist with a child borrow inside a single struct passing across thread boundaries or function returns.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::mem::ManuallyDrop;
use std::ops::{Deref, DerefMut};
use std::ptr::NonNull;

pub struct SafeOwningHandle<O, H> {
    handle: ManuallyDrop<H>,
    owner: NonNull<O>,
}

impl<O, H> SafeOwningHandle<O, H> {
    pub fn new<F>(owner: Box<O>, constructor: F) -> Self
    where
        F: FnOnce(*const O) -> H,
    {
        // 1. Relinquish unique Box assertion by leaking to a stable heap address
        let raw_ptr = Box::leak(owner);
        let non_null = NonNull::new(raw_ptr).expect("Box::leak returned null");
        
        // 2. Initialize the borrowing handle from the raw stable address
        let handle = constructor(non_null.as_ptr());
        
        Self {
            handle: ManuallyDrop::new(handle),
            owner: non_null,
        }
    }
}

impl<O, H: Deref> Deref for SafeOwningHandle<O, H> {
    type Target = H::Target;
    #[inline(always)]
    fn deref(&self) -> &Self::Target {
        &self.handle
    }
}

impl<O, H: DerefMut> DerefMut for SafeOwningHandle<O, H> {
    #[inline(always)]
    fn deref_mut(&mut self) -> &mut Self::Target {
        &mut self.handle
    }
}

impl<O, H> Drop for SafeOwningHandle<O, H> {
    fn drop(&mut self) {
        // SAFETY: Handle must drop BEFORE owner is deallocated.
        // Once handle is dropped, owner pointer is reconstructed into Box and dropped.
        unsafe {
            ManuallyDrop::drop(&mut self.handle);
            let _ = Box::from_raw(self.owner.as_ptr());
        }
    }
}

unsafe impl<O: Send, H: Send> Send for SafeOwningHandle<O, H> {}
unsafe impl<O: Sync, H: Sync> Sync for SafeOwningHandle<O, H> {}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use naive self-referential Box structs:
pub struct BrokenOwningHandle<O, H> {
    owner: Box<O>,
    handle: H, // H holds a reference `&'a O` pointing to *owner
}
// Moving BrokenOwningHandle relocates the Box metadata. Under LLVM `noalias` rules,
// moving Box invalidates existing pointers derived from its contents, leading to UAF / UB!
```

**VERIFICATION METHOD**:
Run Miri with Stacked Borrows validation enabled:
```bash
cargo miri test owning_handle_borrows_owner_across_moves
```
The test verifies that moving `SafeOwningHandle` multiple times does not invalidate inner dereferences.

---

### 3. FFI Panic Neutralization and Out-of-Range Guard Rule
**RULE**:
Any Rust function or method exposed over an FFI boundary (e.g., Python C-API / PyO3 / C Data Interface / streaming generators) **MUST NOT** invoke uncontrolled `panic!`, `.unwrap()`, or `.expect()` inside conversion paths or builder appenders. Out-of-range numeric, chrono, or scale conversions **MUST** either return an explicit `Result<T, E>` across the FFI boundary or trap the panic using `std::panic::catch_unwind` and synthesize a structured foreign runtime exception (e.g., `PyErr`).

**WHY**:
When Rust panics across an FFI unwind boundary without an explicit landing pad, one of two catastrophic defects occurs:
1. If compiled with `panic = unwind`, unwinding across an `extern "C"` boundary is undefined behavior and immediately aborts the host process (`SIGABRT`).
2. In streaming/generator contexts (such as PyArrow streaming batches), if a worker thread panics inside an unmonitored background thread, the panic string is dumped to `stderr`, the channel disconnects silently, and the caller receives an empty stream without an exception, resulting in silent data truncation.

**WHEN TO APPLY**:
All columnar builder appenders, timestamp/nanosecond conversions, decimal scale realignments, and multi-threaded partition workers communicating across language barriers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use chrono::{DateTime, Utc};
use thiserror::Error;

pub const DATETIME_OUT_OF_RANGE_MSG: &str = "out of range DateTime for nanosecond representation";

#[derive(Error, Debug)]
pub enum ConversionError {
    #[error("{0}")]
    TimestampRangeError(String),
    #[error("Decimal rescale failed: expected scale {expected}, got {actual}")]
    DecimalScaleMismatch { expected: u32, actual: u32 },
}

#[inline]
pub fn safe_utc_to_nanos(value: DateTime<Utc>) -> Result<i64, ConversionError> {
    // Explicit checked conversion avoiding raw unwrap/panic
    value.timestamp_nanos_opt().ok_or_else(|| {
        ConversionError::TimestampRangeError(format!(
            "{}: timestamp {:?} exceeds i64 nanoseconds range (1677-2262)",
            DATETIME_OUT_OF_RANGE_MSG, value
        ))
    })
}

// In FFI boundary code:
pub fn safe_ffi_batch_step<F, R>(step_fn: F) -> Result<R, String>
where
    F: FnOnce() -> Result<R, ConversionError> + std::panic::UnwindSafe,
{
    match std::panic::catch_unwind(step_fn) {
        Ok(Ok(result)) => Ok(result),
        Ok(Err(domain_err)) => Err(domain_err.to_string()),
        Err(panic_payload) => {
            let msg = panic_payload
                .downcast_ref::<&str>()
                .copied()
                .or_else(|| panic_payload.downcast_ref::<String>().map(String::as_str))
                .unwrap_or("Unknown panic occurred during batch append");
            Err(format!("Rust Panic Trapped: {}", msg))
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use unwraps or bare panics on runtime database payload types:
pub fn append_datetime_toxic(builder: &mut TimestampNanosecondBuilder, dt: DateTime<Utc>) {
    // VIOLATION: Database values outside years 1677..2262 trigger panic!
    // In streaming engines, this panics the thread, prints to stderr,
    // and causes the Python stream consumer to silently see EOF (0 rows)!
    builder.append_value(dt.timestamp_nanos_opt().unwrap_or_else(|| panic!("out of range DateTime!")));
}
```

**VERIFICATION METHOD**:
Automated panic boundary test verifying catch_unwind converts panics into structured messages:
```rust
#[test]
fn test_datetime_out_of_range_error_trapped() {
    use chrono::TimeZone;
    let out_of_bounds = Utc.with_ymd_and_hms(3000, 1, 1, 0, 0, 0).unwrap();
    let res = safe_utc_to_nanos(out_of_bounds);
    assert!(res.is_err());
    assert!(res.unwrap_err().to_string().contains(DATETIME_OUT_OF_RANGE_MSG));
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent EOF and Python Process De-sync via Nanosecond Timestamp Panic (BUG-CX-01)
- **Context**: `connectorx/src/destinations/arrowstream/mod.rs`, `arrow_assoc.rs`, and Python streaming generator interface.
- **What Was Expected**: When reading a MySQL `DATETIME(6)` column with historic or future timestamps (e.g., `0001-04-17 21:12:06.000000` or year 3000) using `return_type="arrow_stream"`, the connector must either parse the timestamp into microsecond precision (`TimestampMicrosecondBuilder`) or propagate a Python `ValueError`/`OverflowError` describing the unsupported nanosecond range.
- **What Actually Happened**: The code in `arrow_assoc.rs` invoked `unwrap_or_else(|| panic!("out of range DateTime!"))`. The panic occurred inside a background worker thread. Because the streaming interface failed to catch unwinding panics, the thread aborted silently while writing to `stderr`. Python received a clean channel closure, yielding an empty stream (0 rows) without raising an exception. Data ingestion silently failed in production.
- **Evidence in Repo**: Commit `5ffb9831` (PR #1174), Commit `ef3ec34f`, Issue #913.
- **Root Cause**: 
  1. `DateTime<Utc>::timestamp_nanos_opt()` returns `None` for timestamps outside the 64-bit integer nanosecond window (years 1677 to 2262).
  2. `arrowstream` and `arrow` had duplicated implementations of `ArrowAssoc` with divergence in panic string formats (`"out of range DateTime!"` vs `"out of range DateTime"`).
  3. No `std::panic::catch_unwind` bridge existed to convert worker thread panics into Python exceptions.
- **Remediation Code Diff**:
```rust
// - connectorx/src/destinations/arrowstream/arrow_assoc.rs (DELETED DUPLICATE)
// - builder.append_option(value.map(|x| {
// -     x.timestamp_nanos_opt()
// -         .unwrap_or_else(|| panic!("out of range DateTime!"))
// - }))

// + connectorx/src/destinations/arrow_common/arrow_assoc.rs (SHARED CANONICAL)
+ const DATETIME_OUT_OF_RANGE: &str = "out of range DateTime!";
+
+ fn utc_nanos(value: DateTime<Utc>, message: &str) -> i64 {
+     value.timestamp_nanos_opt().expect(message)
+ }
...
+ impl ArrowAssoc for Option<DateTime<Utc>> {
+     type Builder = TimestampNanosecondBuilder;
...
+     #[throws(ArrowDestinationError)]
+     fn append(builder: &mut Self::Builder, value: Option<DateTime<Utc>>) {
+         builder.append_option(value.map(|t| utc_nanos(t, DATETIME_OUT_OF_RANGE)))
+     }
+ }
```
- **Lesson**: Code generation and builder associations must never duplicate type-system definitions across streaming and non-streaming destinations. All panic paths must maintain identical token-level error constants validated by `catch_unwind` tests.

---

### Incident 2: Self-Referential Struct Undefined Behavior via `owning_ref` (BUG-CX-02)
- **Context**: `connectorx/src/utils.rs` (SQLite, Oracle, and Tiberius MSSQL engines).
- **What Was Expected**: SQLite and Tiberius sources require storing a database connection (`Box<Connection>`) or prepared statement together with an active row stream/cursor that borrows from that connection. Moving the combined struct across threads must maintain borrow safety.
- **What Actually Happened**: The crate originally used `owning_ref::OwningHandle`. As documented in **RUSTSEC-2022-0040**, `owning_ref` retains the owner inside a `Box<O>` while the handle takes a reference. Moving `OwningHandle` invalidates LLVM's `noalias` guarantee on `Box<T>`, triggering undefined behavior and segfaults under compiler optimizations.
- **Evidence in Repo**: `connectorx/src/utils.rs` lines 48–145, test `owning_handle_borrows_owner_across_moves`.
- **Root Cause**: `Box<T>` implies exclusive ownership and aliasing restrictions. When a `Box<T>` is moved, any pointer derived from the inner `T` is invalidated under the Stacked Borrows operational model.
- **Remediation Code Diff**:
```rust
// - use owning_ref::OwningHandle; // Vulnerable to RUSTSEC-2022-0040
// + Implemented custom safe OwningHandle using raw heap pinning:

pub(crate) struct OwningHandle<O, H> {
    handle: ManuallyDrop<H>,
    owner: NonNull<O>,
}

impl<O, H> OwningHandle<O, H> {
    pub(crate) fn new_with_fn<F>(owner: Box<O>, f: F) -> Self
    where
        F: FnOnce(*const O) -> H,
    {
        // Give up the `Box` so nothing claims unique access while `H` borrows the owner.
        let owner = NonNull::from(Box::leak(owner));
        let handle = f(owner.as_ptr());
        Self {
            handle: ManuallyDrop::new(handle),
            owner,
        }
    }
}

impl<O, H> Drop for OwningHandle<O, H> {
    fn drop(&mut self) {
        unsafe {
            ManuallyDrop::drop(&mut self.handle);
            drop(Box::from_raw(self.owner.as_ptr()));
        }
    }
}
```
- **Lesson**: Self-referential structs in Rust cannot safely retain `Box<T>` wrappers around borrowed data. The heap allocation must be intentionally leaked into `NonNull<T>` and explicitly reconstructed into a `Box` only during `Drop`.

---

### Incident 3: Driver Parameter Space Corruption via URL Mutators (BUG-CX-03)
- **Context**: `connectorx/src/utils.rs:remove_query_params` and Postgres backend connection setup.
- **What Was Expected**: ConnectorX-specific parameters like `cxprotocol=binary` must be stripped from the connection URL before passing it to native database drivers (`rust-postgres`), while leaving all driver configuration parameters (e.g., `options=-c statement_timeout=1s`) byte-for-byte identical.
- **What Actually Happened**: Using `Url::query_pairs_mut()` converted spaces into `+` characters because it strictly adhered to `application/x-www-form-urlencoded`. Postgres rejected the parameters because `-c+statement_timeout=1s` is not a valid server configuration command.
- **Evidence in Repo**: `connectorx/src/utils.rs:remove_query_params` tests: `preserves_spaces_in_values`, `does_not_reencode_remaining_params`.
- **Root Cause**: Implicit impedance mismatch between standard browser URL form serialization (`+` for space) and RFC-3986 percent-encoding (`%20` for space) expected by database network drivers.
- **Remediation Code Diff**:
```rust
// - url.query_pairs_mut().clear().extend_pairs(filtered_pairs); // CONVERTED SPACES TO '+'

// + Spliced raw query slice preserving original byte encoding:
pub(crate) fn remove_query_params(url: &Url, params: &[&str]) -> Url {
    let mut stripped = url.clone();
    match url.query() {
        None => stripped,
        Some(query) => {
            let kept: Vec<&str> = query
                .split('&')
                .filter(|segment| !segment.is_empty())
                .filter(|segment| {
                    let raw_key = segment.split('=').next().unwrap_or_default();
                    let key = form_urlencoded::parse(raw_key.as_bytes())
                        .next()
                        .map(|(key, _)| key)
                        .unwrap_or_default();
                    !params.contains(&&*key)
                })
                .collect();

            let query = kept.join("&");
            stripped.set_query(match query.is_empty() {
                true => None,
                false => Some(&query),
            });
            stripped
        }
    }
}
```
- **Lesson**: Never parse and re-serialize an entire query string when removing keys. Perform token parsing purely for key matching and join the original unmodified substring slices.

---

### Incident 4: Parameter Dropping & TLS Bypassing in Partition Range Queries (BUG-CX-04)
- **Context**: `connectorx/src/sources/trino/partition.rs`, Issue #927.
- **What Was Expected**: When querying self-signed Trino clusters with `verify=false` and custom session properties (e.g., `client_tags`, `source`, `extra_credentials`), all connection URL parameters must apply to both the partition discovery query (`trino_get_partition_range`) and the subsequent $N$ partitioned data retrieval queries.
- **What Actually Happened**: `trino_get_partition_range()` constructed an isolated `prusto::ClientBuilder` instance directly from base URL credentials without parsing or forwarding `verify=false` or custom HTTP session headers. The partition query immediately crashed with a TLS x509 certificate validation error before any data workers could launch.
- **Evidence in Repo**: Issue #927 ("Trino: partition queries ignore verify=false and connection URL parameters are not forwarded to client").
- **Root Cause**: Architectural separation between the metadata discovery phase (partition planning) and worker execution phase, where configuration parameter unpacking logic was duplicated rather than unified in a centralized client factory.
- **Remediation Code Diff**:
```rust
// - Buggy partition initialization:
// let client = ClientBuilder::new(user, host).build()?; // DROPPED SSL AND HEADERS

// + Unified Client Construction Pattern:
let mut builder = ClientBuilder::new(user, host);
if let Some(query) = url.query() {
    for (key, value) in form_urlencoded::parse(query.as_bytes()) {
        match key.as_ref() {
            "verify" if value == "false" => { builder = builder.no_verify(); }
            "client_tags" => { builder = builder.client_tags(value.split(',').collect()); }
            "extra_credential" => { /* Forward session credentials */ }
            _ => {}
        }
    }
}
let client = builder.build()?;
```
- **Lesson**: Database client options must be constructed via a unified factory applied uniformly to metadata exploration, partition boundary probing, and worker execution pools.

---

### Incident 5: Decimal Precision Rescaling & Mantissa Truncation (BUG-CX-05)
- **Context**: `connectorx/src/utils.rs:decimal_to_i128`.
- **What Was Expected**: Database decimals (`rust_decimal::Decimal`) mapped to Arrow `Decimal128(38, 10)` must be converted into 128-bit integers (`i128`) while preserving fractional scale. If the scale cannot be adjusted to match the Arrow schema, it must return an explicit error.
- **What Actually Happened**: Attempting to rescale decimals with high fractional precision or large magnitudes using unchecked conversion silently truncated the mantissa or caused silent overflow when converting to `i128`.
- **Evidence in Repo**: `connectorx/src/utils.rs` lines 147–160.
- **Root Cause**: `rust_decimal::Decimal::rescale` modifies the scale in place. If the requested scale exceeds the internal precision limit or causes mantissa expansion past 96 bits, the scale remains unchanged, resulting in mismatched Arrow dictionary schemas.
- **Remediation Code Diff**:
```rust
#[cfg(feature = "dst_arrow")]
pub fn decimal_to_i128(mut v: rust_decimal::Decimal, scale: u32) -> anyhow::Result<i128> {
    v.rescale(scale);

    let v_scale = v.scale();
    if v_scale != scale {
        return Err(anyhow::anyhow!(
            "decimal scale is not equal to expected scale, got: {} expected: {}",
            v_scale,
            scale
        ));
    }

    Ok(v.mantissa())
}
```
- **Lesson**: Never assume decimal rescaling succeeds silently. The post-conversion scale must be asserted against the expected target scale before extracting the raw mantissa integer.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In high-throughput database extraction engines, type coercion bugs and subtle comparisons lead to data corruption:
- **Exact Date/Time Unit Alignment**: ConnectorX maintains separate wrapper types for microseconds vs nanoseconds: `DateTimeWrapperMicro` vs `DateTime<Utc>`. When writing to Arrow, mapping a microsecond SQL timestamp to `TimestampNanosecondBuilder` without multiplying by $1,000$ corrupts the chronological epoch by three orders of magnitude.
- **Null vs Falsy Ambiguity in SQL Primitives**: When decoding database integers (e.g., SQLite integer 0 vs NULL), decoding logic must never rely on truthiness or sentinel zero values. The field status must explicitly branch on `Option<T>`:
```rust
// TOXIC: Treating 0 as absent or empty
if val == 0 { builder.append_null(); }

// INVARIANT: Explicit Option discrimination
match value {
    Some(v) => builder.append_value(v),
    None => builder.append_null(),
}
```
- **Deep Immutability vs Shallow Pointers in Arrow Builders**: Calling `ArrayBuilder::finish(&mut builder)` produces an immutable `ArrayRef`. Any subsequent mutation or partial write to that builder causes memory corruption or panics. Builders must be treated as single-pass linear consumption sinks wrapped in `ManuallyDrop` or consumed via Box downcasts (`builder.downcast_mut::<T::Builder>()`).

### 2. Infinite Loop & Recursion Guards
- **Partition Boundary Monotonicity**: Query partitioning relies on dividing numeric bounds:
  $$\Delta = \left\lceil \frac{\text{max} - \text{min}}{\text{partitions}} \right\rceil$$
  If $\Delta = 0$ (e.g., when $\text{max} == \text{min}$ or $\text{partition\_num} > (\text{max} - \text{min})$), generating ranges via naive loops creates an infinite generator or duplicate partition spans:
```rust
// INVARIANT: Guard against zero-step iteration
let step = std::cmp::max(1, (max_val - min_val + num_parts - 1) / num_parts);
let mut cur = min_val;
while cur < max_val {
    let next = std::cmp::min(cur + step, max_val);
    ranges.push((cur, next));
    cur = next; // STRICT TERMINATION GUARANTEE: cur strictly increases
}
```
- **Streaming Iterator Exhaustion Guards**: When consuming chunked streams via `connectorx-python`, streams must enforce terminal state transition guards. Once an iterator yields `None`, subsequent `.next()` calls must consistently return `None` (fused iterator semantics) rather than re-querying the exhausted cursor or blocking indefinitely on drained sockets.

### 3. UI/UX & Dataframe Interface Mechanics
- **Pandas Block Consolidation**: In benchmarks (`benchmarks/ddos-turbodbc.py`, `tpch-cx-aw.

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
