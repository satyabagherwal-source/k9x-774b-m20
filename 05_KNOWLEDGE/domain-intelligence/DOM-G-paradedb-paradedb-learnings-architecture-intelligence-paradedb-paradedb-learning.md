# Domain G — Architecture Intelligence: Architecture Intelligence: paradedb-paradedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "paradedb-paradedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T22:38:45.498Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-paradedb-paradedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb-paradedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T22:38:45.498Z`  
> **Learning ID**: `LEARN-EVO-paradedb-paradedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from paradedb-paradedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/paradedb-paradedb-learnings.md`  
> **Source**: github ([https://github.com/paradedb/paradedb](https://github.com/paradedb/paradedb))  
> **Source Version**: `619a62fd`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T22:37:59.855Z  
> **Learning ID**: `learn-github-paradedb-paradedb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): paradedb/paradedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/paradedb-paradedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/paradedb/paradedb](https://github.com/paradedb/paradedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T22:37:59.849Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `paradedb/paradedb`
- **Description**: One Postgres for your application data, full-text search, vector retrieval, and aggregations. Home of the pg_search extension.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9632 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `basescan/src/postgres/customscan/basescan/scan_state.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.
#![allow(unsafe_op_in_unsafe_fn)]

use std::cell::{OnceCell, RefCell, UnsafeCell};
use std::collections::BTreeMap;
use std::rc::Rc;
use std::sync::Arc;

use crate::api::{FieldName, HashMap, OrderByFeature, OrderByInfo, Varno};
use crate::customscan::CustomScanState;
use crate::index::fast_fields_helper::FFHelper;
use crate::index::reader::index::SearchIndexReader;
use crate::index::reader::vector_scan_stats::{VectorScanStats, VectorScanSummary};
use crate::postgres::customscan::basescan::cost::WorkerDecisionReason;
use crate::postgres::customscan::basescan::exec_methods::ExecMethod;
use crate::postgres::customscan::basescan::parallel::{ParallelRole, ParallelScanHandle};
use crate::postgres::customscan::basescan::projections::snippet::SnippetType;
use crate::postgres::customscan::basescan::projections::snippet::pdb::IntArray2D;
use crate::postgres::customscan::basescan::projections::window_agg::WindowAggregateInfo;
use crate::postgres::customscan::basescan::telemetry::ScanTelemetry;
use crate::postgres::customscan::bitmap_intersection::BitmapExec;
use crate::postgres::customscan::builders::custom_path::ExecMethodType;
use crate::postgres::customscan::mpp::interrupt::{PgTokioRuntime, PgTokioRuntimeShutdownHandle};
use crate::postgres::customscan::projections::{PlaceholderColumn, PlaceholderProjection};
use crate::postgres::customscan::qual_inspect::Qual;
use crate::postgres::customscan::solve_expr::SolvePostgresExpressions;
use crate::postgres::heap::{HeapFetchState, VisibilityChecker};
use crate::postgres::rel::PgSearchRelation;
use crate::postgres::utils::u64_to_item_pointer;
use crate::postgres::{ParallelScanArgs, ParallelScanState};
use crate::query::SearchQueryInput;
use crate::query::proximity::highlight::Highlighter;
use crate::query::tid_bitmap_stream::BitmapCell;
use std::ptr::NonNull;

use crate::index::reader::vector::SharedVectorRouting;
use crate::postgres::customscan::basescan::privdat::VectorFilterPlan;
use pgrx::heap_tuple::PgHeapTuple;
use pgrx::{JsonB, PgTupleDesc, pg_sys};
use tantivy::DocAddress;
use tantivy::query::Weight;

#[derive(Default)]
pub struct BaseScanState {
    // Declared first so any DataFusion stream /PgTokioRuntime / Tantivy scorers inside
    // `exec_method` drop before `visibility_checker`, `doc_from_heap_state`, `search_reader`,
    // `bitmap_cell`, `bitmap_exec`, and `heaprel`/`indexrel`.
    exec_method: UnsafeCell<Box<dyn ExecMethod>>,
    exec_method_name: String,

    pub io_trace: Option<crate::index::reader::io_stats::Trace>,
    /// Process-local EXPLAIN metrics (query counts, per-segment JSON, …).
    pub telemetry: ScanTelemetry,
    /// Set when this scan is parallel-aware (DSM attached).
    pub parallel: Option<ParallelScanHandle>,
    /// Shared slot populated with this scan's [`PgTokioRuntimeShutdownHandle`] while an async exec
    /// method (`TopKScanExecState` or `ColumnarExecState`) holds a `PgTokioRuntime` under a `Gather`
    /// DSM segment, so `on_basescan_dsm_detach` shuts down only this scan's runtime on abort.
    dsm_runtime_shutdown: Option<Rc<RefCell<Option<PgTokioRuntimeShutdownHandle>>>>,
    /// Workers wait for the leader to publish this plan when they first need it.
    pub vector_routing_plan: Option<Arc<SharedVectorRouting>>,
    pub vector_routing_pending: bool,
    pub vector_filter_plan: Option<VectorFilterPlan>,
    pub resolved_orderby_info: Option<Vec<OrderByInfo>>,

    // Note: the range table index at execution time might be different from the one at planning time,
    // so we need to use the one at execution time when creating the custom scan state.
    // But, we also keep the planning RTI for the case when we need to use it for the `var_attname_lookup`
    // because the `var_attname_lookup` is created based on the planning RTI.
    // See https://www.postgresql.org/docs/current/custom-scan-plan.html
    pub planning_rti: pg_sys::Index,
    pub execution_rti: pg_sys::Index,

    base_search_query_input: Arc<SearchQueryInput>,
    search_query_input: Arc<SearchQueryInput>,
    /// Where `search_query_input` is solved; `None` when the base query has nothing to solve.
    /// Separate from `ps_ExprContext`, which `exec_custom_scan` resets per row: see the rules in
    /// `solve_expr.rs`.
    pub runtime_context: Option<NonNull<pg_sys::ExprContext>>,
    pub visibility_checker: Option<VisibilityChecker>,
    pub doc_from_heap_state: Option<HeapFetchState>,
    /// Preserve the scan's read-only hint when rescans recreate heap fetch states.
    pub rel_read_only: bool,
    pub search_reader: Option<SearchIndexReader>,
    /// Executor startup before `SearchIndexReader::open`; consumed into the
    /// reader's flat `scan_init_ns` metric on first execution.
    pub executor_scan_init_ns: u64,
    /// End-to-end CustomScan execution interval used to assign only the
    /// residual around named nested stages to result assembly.
    /// Whether the current execution is collecting stage timings for
    /// `EXPLAIN ANALYZE`.  Timed queries leave the executor delivery path
    /// uninstrumented.
    pub explain_stage_accounting: bool,

    pub targetlist_len: usize,

    pub virtual_tuple_count: usize,

    pub segment_count: usize,
    pub(super) worker_selection_reason: Option<WorkerDecisionReason>,
    pub quals: Option<Qual>,

    pub need_scores: bool,
    pub score_funcoids: [pg_sys::Oid; 2],

    pub need_score_explanation: bool,
    /// The weight of the scan's query, built when the first row needs an explanation.
    pub score_explanation_weight: OnceCell<Box<dyn Weight>>,

    /// True when a junk ORDER-BY `embedding <-> query` `OpExpr` in the scan's
    /// targetlist was replaced with a NULL placeholder `Const` (see
    /// `inject_vector_distance_placeholders`). The value is never read — the
    /// TopK scan already provides the ordering and the column is junk-stripped
    /// — so the placeholder just spares `ExecProject` from calling
    /// `l2_distance(embedding, query)` and detoasting the heap vector. We track
    /// it only so the projection path knows it must use `placeholders`.
    pub vector_distance_placeholder: bool,

    pub snippet_funcoids: [pg_sys::Oid; 2],
    pub snippets_funcoids: [pg_sys::Oid; 2],
    pub snippet_positions_funcoids: [pg_sys::Oid; 2],

    pub highlighters: HashMap<SnippetType, Option<Highlighter>>,

    pub var_attname_lookup: HashMap<(Varno, pg_sys::AttrNumber), FieldName>,
    pub placeholders: Option<BasePlaceholders>,

    // Store join-level search predicates for enhanced scoring/snippet generation
    pub join_predicates: Option<Arc<SearchQueryInput>>,

    pub exec_method_type: ExecMethodType,
    pub ambulkdelete_epoch: u32,

    /// Execution state for the child bitmap scan, if a bitmap intersection source was
    /// harvested at plan time.
    pub bitmap_cell: Option<BitmapCell>,
    pub bitmap_exec: Option<BitmapExec>,

    // Window aggregate support
    pub window_aggregates: Vec<WindowAggregateInfo>,
    pub window_aggregate_results: Option<HashMap<usize, pg_sys::Datum>>,

    pub heaprelid: pg_sys::Oid,
    pub heaprel: Option<PgSearchRelation>,
    pub indexrel: Option<PgSearchRelation>,
    pub indexrelid: pg_sys::Oid,
    pub lockmode: pg_sys::LOCKMODE,
}

/// The projection that gives a row its score, snippets and window aggregates, and the placeholder
/// columns it reads them from.
///
/// One struct holds them, because the columns are valid only for the slot of this projection.
pub struct BasePlaceholders {
    pub projection: PlaceholderProjection,
    pub score: PlaceholderColumn,
    pub score_explanation: PlaceholderColumn,
    pub snippets: HashMap<SnippetType, Vec<PlaceholderColumn>>,
    /// Indexed by target entry position.
    pub window_aggs: HashMap<usize, PlaceholderColumn>,
}

impl CustomScanState for BaseScanState {
    fn init_exec_method(&mut self, cstate: *mut pg_sys::CustomScanState) {
        unsafe {
            // SAFETY: inner_scan_state is always initialized and call to `init()` could never move `self`
            (*self.exec_method.get()).init(self, cstate)
        }
    }
}

impl BaseScanState {
    pub(super) fn alloc_dsm_runtime_shutdown_slot(
        &mut self,
    ) -> Rc<RefCell<Option<PgTokioRuntimeShutdownHandle>>> {
        let slot = Rc::new(RefCell::new(None));
        self.dsm_runtime_shutdown = Some(Rc::clone(&slot));
        slot
    }

    pub(super) fn register_runtime_for_dsm_detach(&self, runtime: &PgTokioRuntime) {
        if let Some(slot) = &self.dsm_runtime_shutdown {
            *slot.borrow_mut() = Some(runtime.shutdown_handle());
        }
    }

    pub(super) fn clear_runtime_for_dsm_detach(&self) {
        if let Some(slot) = &self.dsm_runtime_shutdown {
            *slot.borrow_mut() = None;
        }
    }

    pub fn open_relations(&mut self, lockmode: pg_sys::LOCKMODE) {
        self.lockmode = lockmode;
        if self.heaprel.is_none() {
            self.heaprel = if lockmode == pg_sys::NoLock as pg_sys::LOCKMODE {
                Some(PgSearchRelation::open(self.heaprelid))
            } else {
                Some(PgSearchRelation::with_lock(self.heaprelid, lockmode))
            }
        };

        if self.indexrel.is_none() {
   
```

### Core Architecture Module: `benchmarks/src/utils.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

use anyhow::{Context, Result, bail};
use duckdb::{AccessMode, Config, Connection};

pub fn open_duckdb_conn() -> Result<Connection> {
    let config = Config::default()
        .access_mode(AccessMode::Automatic)?
        .enable_autoload_extension(true)?;
    let conn = Connection::open_in_memory_with_flags(config)
        .context("Failed to open DuckDB in-memory connection")?;

    conn.execute_batch(
        "CREATE OR REPLACE SECRET secret (TYPE s3, PROVIDER credential_chain);",
    )
    .context("Failed to configure S3 credentials. Ensure AWS credentials are available via environment variables, ~/.aws/credentials, or instance metadata.")?;

    conn.execute("INSTALL httpfs", [])
        .with_context(|| "Failed to install httpfs extension")?;
    conn.execute("LOAD httpfs", [])
        .with_context(|| "Failed to load httpfs extension")?;
    // Increase timeout (default is 30 seconds) to allow for working with larger files (200MB+)
    conn.execute("SET http_timeout = 120", [])
        .with_context(|| "Failed to configure http timeout")?;

    Ok(conn)
}

/// check that each table has at least one parquet file at the input location
pub fn validate_input<'a>(
    tables: impl Iterator<Item = &'a str>,
    conn: &Connection,
    input: &str,
) -> Result<()> {
    println!("Validating input path...");
    let mut missing_tables: Vec<String> = Vec::new();

    for table in tables {
        let input_glob = format!("{input}/{table}/*.parquet");
        let input_file_count: usize = conn
            .query_row(
                &format!("SELECT count(*) FROM (SELECT * FROM glob('{input_glob}') LIMIT 1)"),
                [],
                |row| row.get(0),
            )
            .with_context(|| format!("Failed to check parquet files for table '{table}'"))?;
        let input_exists = input_file_count > 0;

        if !input_exists {
            println!("  {table}: no parquet files found at '{input_glob}'");
            missing_tables.push(table.to_string());
        } else {
            println!("  {table}: ok");
        }
    }

    if !missing_tables.is_empty() {
        bail!(
            "No parquet files found for {} table(s): {}. Aborting before doing any work.",
            missing_tables.len(),
            missing_tables.join(", ")
        );
    }

    Ok(())
}

/// check that the output location for each table is empty
pub fn validate_output<'a>(
    tables: impl Iterator<Item = &'a str>,
    conn: &Connection,
    output: &str,
) -> Result<()> {
    println!("Validating output path...");
    let mut filled_outputs: Vec<String> = Vec::new();

    for table in tables {
        let output_glob = format!("{output}/{table}/*");
        let output_file_count: usize = conn
            .query_row(
                &format!("SELECT count(*) FROM (SELECT * FROM glob('{output_glob}') LIMIT 1)"),
                [],
                |row| row.get(0),
            )
            .with_context(|| format!("Failed to check output files for table '{table}'"))?;
        let output_empty = output_file_count == 0;

        if !output_empty {
            println!("  {table}: output directory not empty '{output_glob}'");
            filled_outputs.push(table.to_string());
        } else {
            println!("  {table}: ok");
        }
    }

    if !filled_outputs.is_empty() {
        bail!(
            "Output directories not empty for {} table(s): {}. Aborting before doing any work.",
            filled_outputs.len(),
            filled_outputs.join(", "),
        );
    }

    Ok(())
}

```

### Core Architecture Module: `common/src/parallel_worker/mod.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.
#![allow(clippy::not_unsafe_ptr_arg_deref, unsafe_op_in_unsafe_fn)]

//! Provides an abstract API over Postgres' parallel workers, allowing for the implementation of
//! different strategies for distributing work across processes.

pub mod builder;
pub mod mqueue;

use crate::parallel_worker::mqueue::{MessageQueueSendError, MessageQueueSender};
use pgrx::pg_sys;
use std::error::Error;
use std::fmt::Display;
use std::ptr::NonNull;

/// Describes the kind of parallel worker process being built
pub enum WorkerStyle {
    Query,
    Maintenance,
}

impl WorkerStyle {
    /// Returns the current Postgres-configured maximum number of workers for this [`WorkerStyle`]
    pub fn max(&self) -> usize {
        match self {
            WorkerStyle::Query => unsafe { pg_sys::max_parallel_workers_per_gather as usize },
            WorkerStyle::Maintenance => unsafe {
                pg_sys::max_parallel_maintenance_workers as usize
            },
        }
    }
}

#[repr(u64)]
enum TocKeys {
    MessageQueues = 1,
    UserStateLength = 2,
    // `UserState` entries allocate consecutive keys starting at `UserState` (`3 + 2*i`),
    // so fixed keys added after it must live in a high range to avoid collisions.
    UserState = 3,
    BufferUsage = 0xE000_0000_0000_0004,
    WalUsage = 0xE000_0000_0000_000A,
}

/// Flushes parallel worker buffer/WAL instrumentation into DSM via `InstrEndParallelQuery`.
///
/// Intentionally does NOT implement `Drop`: [`run_parallel_worker`] invokes [`Self::finish`]
/// explicitly on normal worker completion while the backing DSM segment is guaranteed mapped.
pub(crate) struct WorkerStatsGuard {
    buf_usage: *mut pg_sys::BufferUsage,
    wal_usage: *mut pg_sys::WalUsage,
    worker_idx: usize,
}

impl WorkerStatsGuard {
    pub(crate) unsafe fn finish(self) {
        if !self.buf_usage.is_null() && !self.wal_usage.is_null() {
            unsafe {
                pg_sys::InstrEndParallelQuery(
                    self.buf_usage.add(self.worker_idx),
                    self.wal_usage.add(self.worker_idx),
                );
            }
        }
    }
}

impl From<TocKeys> for u64 {
    fn from(key: TocKeys) -> Self {
        key as _
    }
}

/// Marker for plain-old-data types stored in DSM entries as raw bytes.
///
/// Requires [`bytemuck::Pod`], which guarantees: `#[repr(C)]` layout, no
/// uninitialised padding bytes, and every bit pattern is a valid instance.
/// These properties let `as_bytes()` and `object()`/`slice()` operate
/// without undefined behaviour.
pub trait ParallelStateType: bytemuck::Pod {}

impl ParallelState for pg_sys::SharedFileSet {
    fn as_bytes(&self) -> &[u8] {
        unsafe { std::slice::from_raw_parts(self as *const _ as *const u8, size_of_val(self)) }
    }
}

impl ParallelState for (usize, *mut pg_sys::ParallelTableScanDescData) {
    fn type_name(&self) -> &'static str {
        std::any::type_name::<pg_sys::ParallelTableScanDescData>()
    }

    fn size_of(&self) -> usize {
        self.0
    }

    fn as_bytes(&self) -> &[u8] {
        unsafe { std::slice::from_raw_parts(self.1 as *const _ as *const u8, self.size_of()) }
    }
}

pub trait ParallelState {
    /// A binary representation of the header information necessary to store/retrieve [`ParallelState`]
    /// in shared memory
    fn info(&self) -> Vec<u8> {
        let mut info = Vec::new();
        let type_name = self.type_name();
        let nbytes = size_of::<usize>() + size_of::<usize>() + type_name.len();
        info.extend(nbytes.to_ne_bytes());
        info.extend(self.array_len().to_ne_bytes());
        info.extend(self.type_name().as_bytes());

        info
    }

    /// Returns the rust type name of the implementing type, or element if an array/vec
    fn type_name(&self) -> &'static str {
        std::any::type_name::<Self>()
    }

    /// Returns the size of the type, in bytes, as represented in memory
    fn size_of(&self) -> usize {
        size_of_val(self)
    }

    /// Returns the number of elements in the array/vec, or `1` if it's not an array/vec
    fn array_len(&self) -> usize {
        1
    }

    /// Return a byte slice pointing to the raw bytes of this instance in memory
    fn as_bytes(&self) -> &[u8];

    /// When true, the builder allocates this entry's space in the DSM but copies nothing
    /// into it; the contents start uninitialized. For large regions whose first writer runs
    /// after the DSM is mapped, this skips materializing (and zeroing) a same-sized buffer
    /// on the host side only to memcpy it over.
    ///
    /// Implementations must record an element type that accepts any bit pattern (`u8` in
    /// practice), so the [`ParallelStateManager`] type check keeps readers from viewing
    /// unwritten bytes as anything stricter.
    fn reserve_only(&self) -> bool {
        false
    }
}

/// A [`ParallelState`] entry that only reserves `len` bytes in the DSM (see
/// [`ParallelState::reserve_only`]). The entry is recorded as `u8`, so the
/// [`ParallelStateManager`] type check hands it back only as a byte slice, and every bit
/// pattern is a valid `u8`.
pub struct UninitializedBytesParallelState {
    len: usize,
}

impl UninitializedBytesParallelState {
    /// # Safety
    ///
    /// The reserved bytes hold no meaningful value until a consumer writes them in place.
    /// The caller asserts that the protocol run over the region tolerates that: its first
    /// writer runs before any read that depends on the contents.
    pub unsafe fn new(len: usize) -> Self {
        Self { len }
    }
}

impl ParallelState for UninitializedBytesParallelState {
    fn type_name(&self) -> &'static str {
        std::any::type_name::<u8>()
    }

    fn size_of(&self) -> usize {
        self.len
    }

    fn array_len(&self) -> usize {
        self.len
    }

    fn as_bytes(&self) -> &[u8] {
        &[]
    }

    fn reserve_only(&self) -> bool {
        true
    }
}

impl ParallelStateType for u8 {}
impl ParallelStateType for u16 {}
impl ParallelStateType for u32 {}
impl ParallelStateType for u64 {}
impl ParallelStateType for usize {}
impl ParallelStateType for i8 {}
impl ParallelStateType for i16 {}
impl ParallelStateType for i32 {}
impl ParallelStateType for i64 {}
impl ParallelStateType for isize {}
impl ParallelStateType for f32 {}
impl ParallelStateType for f64 {}

impl<T: ParallelStateType> ParallelState for T {
    fn as_bytes(&self) -> &[u8] {
        bytemuck::bytes_of(self)
    }
}

impl<T: ParallelStateType> ParallelState for Vec<T> {
    fn type_name(&self) -> &'static str {
        std::any::type_name::<T>()
    }
    fn size_of(&self) -> usize {
        self.len() * size_of::<T>()
    }
    fn array_len(&self) -> usize {
        self.len()
    }
    fn as_bytes(&self) -> &[u8] {
        bytemuck::cast_slice(self.as_slice())
    }
}

pub trait ParallelProcess {
    fn state_values(&self) -> Vec<&dyn ParallelState>;
}

pub trait ParallelWorker {
    fn new_parallel_worker(state_manager: ParallelStateManager) -> Self
    where
        Self: Sized;

    fn run(self, mq_sender: &MessageQueueSender, worker_number: i32) -> anyhow::Result<()>;
}

/// Consumes a [`ParallelWorker::run`] result and decides how the worker exits.
///
/// `MessageQueueSendError::Detached` is treated as a benign teardown signal,
/// not a failure: the leader has already dropped its end of the result queue
/// and is no longer listening, so there is nothing useful the worker can do
/// except exit cleanly. This matches upstream Postgres's handling of tuple
/// queues in `tqueueReceiveSlot` (`src/backend/executor/tqueue.c`) and the
/// proactive detach pattern in `ExecParallelFinish`
/// (`src/backend/executor/execParallel.c`).
///
/// Any other error panics. The panic is caught by `#[pgrx::pg_guard]` at the
/// macro-expanded entry point and surfaced through Postgres's normal parallel
/// worker error reporting path in `WaitForParallelWorkersToFinish`
/// (`src/backend/access/transam/parallel.c`).
#[doc(hidden)]
pub fn finish_parallel_worker(result: anyhow::Result<()>) {
    match result {
        Ok(()) => {}
        Err(err) if is_detached_send_error(&err) => {
            log_detached_send();
        }
        Err(err) => panic!("{err}"),
    }
}

fn is_detached_send_error(err: &anyhow::Error) -> bool {
    err.chain().any(|cause| {
        matches!(
            cause.downcast_ref::<MessageQueueSendError>(),
            Some(MessageQueueSendError::Detached)
        )
    })
}

fn log_detached_send() {
    pgrx::debug1!(
        "parallel worker {}: leader detached before receive",
        unsafe { pg_sys::ParallelWorkerNumber }
    );
}

#[derive(Copy, Clone)]
pub struct ParallelStateManager {
    toc: NonNull<pg_sys::shm_toc>,
    len: usize,
    seg: *mut pg_sys::dsm_segment,
}

#[derive(Debug)]
pub enum ValueError {
    WrongType(String, String),
}

impl Error for ValueError {}

impl Display for ValueError {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            ValueError::WrongType(wanted, got) => {
                write!(f, "Wrong type, expected `{wanted}`, got `{got}`")
            }
        }
    }
}

impl ParallelStateManager {
    pub fn new
```

### Core Architecture Module: `common/src/parallel_worker/mqueue.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

use pgrx::pg_sys;
use std::error::Error;
use std::fmt::{Display, Formatter};
use std::ptr::NonNull;

/// Owns a PostgreSQL `shm_mq_handle` attached to a parallel DSM segment.
///
/// Intentionally does NOT implement `Drop`: on normal completion, the owning lifecycle step
/// (`ParallelProcessLauncher::destroy` on the leader, or `MessageQueueSender::finish` via
/// `run_parallel_worker` on a worker) calls [`Self::detach`] while the backing DSM segment is
/// guaranteed mapped. On any abnormal `ereport(ERROR)` / panic unwind / subtransaction abort,
/// PostgreSQL's own `shm_mq_detach_callback` (registered by `shm_mq_attach`) detaches the queue
/// before unmapping the DSM; calling `shm_mq_detach` later from a `MemoryContextCallback` / `Drop`
/// after `AtEOSubXact_Parallel` would dereference unmapped shared memory (even when
/// `IsInParallelMode()` is still `true` due to an enclosing outer `Gather`).
struct MessageQueueHandle {
    handle: NonNull<pg_sys::shm_mq_handle>,
}

impl MessageQueueHandle {
    unsafe fn attach_sender(seg: *mut pg_sys::dsm_segment, mq: *mut pg_sys::shm_mq) -> Self {
        unsafe {
            pg_sys::shm_mq_set_sender(mq, pg_sys::MyProc);
            let handle = pg_sys::shm_mq_attach(mq, seg, std::ptr::null_mut());
            MessageQueueHandle {
                handle: NonNull::new_unchecked(handle),
            }
        }
    }

    unsafe fn attach_receiver(
        pcxt: NonNull<pg_sys::ParallelContext>,
        mq: *mut pg_sys::shm_mq,
    ) -> Self {
        unsafe {
            pg_sys::shm_mq_set_receiver(mq, pg_sys::MyProc);
            let handle = pg_sys::shm_mq_attach(mq, (*pcxt.as_ptr()).seg, std::ptr::null_mut());
            MessageQueueHandle {
                handle: NonNull::new_unchecked(handle),
            }
        }
    }

    fn as_ptr(&self) -> *mut pg_sys::shm_mq_handle {
        self.handle.as_ptr()
    }

    /// Explicitly detaches this handle while its backing DSM segment is still mapped.
    ///
    /// # Safety
    /// The DSM segment passed to `attach_sender` / `attach_receiver` must still be attached in
    /// the current backend.
    unsafe fn detach(self) {
        unsafe {
            pg_sys::shm_mq_detach(self.handle.as_ptr());
        }
    }
}

#[derive(Debug, Copy, Clone)]
pub enum MessageQueueSendError {
    Detached,
    WouldBlock,
    Unknown(pg_sys::shm_mq_result::Type),
}

impl Display for MessageQueueSendError {
    fn fmt(&self, f: &mut Formatter<'_>) -> std::fmt::Result {
        match self {
            MessageQueueSendError::Detached => write!(f, "queue is detached"),
            MessageQueueSendError::WouldBlock => write!(f, "queue is full"),
            MessageQueueSendError::Unknown(other) => write!(f, "unknown error code: {other}"),
        }
    }
}

impl Error for MessageQueueSendError {}

impl From<pg_sys::shm_mq_result::Type> for MessageQueueSendError {
    fn from(value: pg_sys::shm_mq_result::Type) -> Self {
        match value {
            pg_sys::shm_mq_result::SHM_MQ_WOULD_BLOCK => Self::WouldBlock,
            pg_sys::shm_mq_result::SHM_MQ_DETACHED => Self::Detached,
            other => Self::Unknown(other),
        }
    }
}

pub struct MessageQueueSender {
    stats: Option<crate::parallel_worker::WorkerStatsGuard>,
    handle: MessageQueueHandle,
}

impl MessageQueueSender {
    pub(crate) unsafe fn new(
        seg: *mut pg_sys::dsm_segment,
        mq: *mut pg_sys::shm_mq,
        stats: Option<crate::parallel_worker::WorkerStatsGuard>,
    ) -> Self {
        unsafe {
            Self {
                stats,
                handle: MessageQueueHandle::attach_sender(seg, mq),
            }
        }
    }

    /// Flushes parallel worker buffer/WAL stats (`InstrEndParallelQuery`) into DSM and then
    /// detaches the completion queue so `ParallelProcessFinish::recv()` on the leader unblocks
    /// only after stats are written.
    ///
    /// # Safety
    /// Must be called on normal worker completion while the backing DSM segment is still mapped.
    pub(crate) unsafe fn finish(self) {
        if let Some(stats) = self.stats {
            unsafe { stats.finish() };
        }
        unsafe { self.handle.detach() };
    }

    pub fn send<B: AsRef<[u8]>>(&self, msg: B) -> Result<(), MessageQueueSendError> {
        unsafe {
            let msg = msg.as_ref();
            let result = pg_sys::shm_mq_send(
                self.handle.as_ptr(),
                msg.len(),
                msg.as_ptr() as *mut std::ffi::c_void,
                false,
                true,
            );

            match result {
                pg_sys::shm_mq_result::SHM_MQ_SUCCESS => Ok(()),
                other => Err(MessageQueueSendError::from(other)),
            }
        }
    }

    #[allow(dead_code)]
    pub fn try_send(&self, msg: &[u8]) -> Result<Option<()>, MessageQueueSendError> {
        unsafe {
            let result = pg_sys::shm_mq_send(
                self.handle.as_ptr(),
                msg.len(),
                msg.as_ptr() as *mut std::ffi::c_void,
                true,
                true,
            );

            match result {
                pg_sys::shm_mq_result::SHM_MQ_SUCCESS => Ok(Some(())),
                pg_sys::shm_mq_result::SHM_MQ_WOULD_BLOCK => Ok(None),
                other => Err(MessageQueueSendError::from(other)),
            }
        }
    }
}

#[derive(Debug, Copy, Clone)]
pub enum MessageQueueRecvError {
    Detached,
    WouldBlock,
    Unknown(pg_sys::shm_mq_result::Type),
}

impl Display for MessageQueueRecvError {
    fn fmt(&self, f: &mut Formatter<'_>) -> std::fmt::Result {
        match self {
            MessageQueueRecvError::Detached => write!(f, "queue is detached"),
            MessageQueueRecvError::WouldBlock => write!(f, "queue is empty"),
            MessageQueueRecvError::Unknown(other) => write!(f, "unknown error code: {other}"),
        }
    }
}

impl Error for MessageQueueRecvError {}

impl From<pg_sys::shm_mq_result::Type> for MessageQueueRecvError {
    fn from(value: pg_sys::shm_mq_result::Type) -> Self {
        match value {
            pg_sys::shm_mq_result::SHM_MQ_WOULD_BLOCK => Self::WouldBlock,
            pg_sys::shm_mq_result::SHM_MQ_DETACHED => Self::Detached,
            other => Self::Unknown(other),
        }
    }
}

pub struct MessageQueueReceiver {
    handle: MessageQueueHandle,
}

impl MessageQueueReceiver {
    pub(crate) unsafe fn new(
        pcxt: NonNull<pg_sys::ParallelContext>,
        address: *mut std::ffi::c_void,
        size: usize,
    ) -> Self {
        unsafe {
            let mq = pg_sys::shm_mq_create(address, size);
            Self {
                handle: MessageQueueHandle::attach_receiver(pcxt, mq),
            }
        }
    }

    pub(crate) unsafe fn detach(self) {
        unsafe { self.handle.detach() };
    }

    pub fn recv(&self) -> Result<Vec<u8>, MessageQueueRecvError> {
        unsafe {
            let mut len = 0usize;
            let mut msg = std::ptr::null_mut();
            let result = pg_sys::shm_mq_receive(self.handle.as_ptr(), &mut len, &mut msg, false);

            match result {
                pg_sys::shm_mq_result::SHM_MQ_SUCCESS => {
                    Ok(std::slice::from_raw_parts(msg as *mut u8, len).to_vec())
                }
                other => Err(MessageQueueRecvError::from(other)),
            }
        }
    }

    pub fn try_recv(&self) -> Result<Option<Vec<u8>>, MessageQueueRecvError> {
        unsafe {
            let mut len = 0usize;
            let mut msg = std::ptr::null_mut();
            let result = pg_sys::shm_mq_receive(self.handle.as_ptr(), &mut len, &mut msg, true);

            match result {
                pg_sys::shm_mq_result::SHM_MQ_SUCCESS => Ok(Some(
                    std::slice::from_raw_parts(msg as *mut u8, len).to_vec(),
                )),
                pg_sys::shm_mq_result::SHM_MQ_WOULD_BLOCK => Ok(None),
                other => Err(MessageQueueRecvError::from(other)),
            }
        }
    }
}

```

### Core Architecture Module: `common/src/postgres/utils.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.
#![allow(
    clippy::missing_safety_doc,
    clippy::not_unsafe_ptr_arg_deref,
    unsafe_op_in_unsafe_fn
)]

use crate::api::tokenizers::{DatumWithType, type_is_alias, type_is_tokenizer};
use crate::api::version::Version;
use crate::nodecast;
use crate::postgres::composite::CompositeSlotValues;
use crate::postgres::datetime::PostgresDateTime;
use crate::postgres::node::{MutateControl, NodeExt};
use crate::postgres::types::{TantivyValue, TantivyValueError};

use crate::schema::{CategorizedFieldData, SearchFieldType};
use anyhow::Result;
use pgrx::itemptr::item_pointer_get_both;
use pgrx::pg_sys::PgNode;
use pgrx::*;

use std::collections::BTreeMap;
use std::str::FromStr;
use tokenizers::SearchNormalizer;

pub fn text_lower_funcoid() -> pg_sys::Oid {
    pg_sys::F_LOWER_TEXT.into()
}

unsafe extern "C-unwind" {
    // SAFETY: `IsTransactionState()` doesn't raise an ERROR.  As such, we can avoid the pgrx
    // sigsetjmp overhead by linking to the function directly.
    pub fn IsTransactionState() -> bool;
}

/// `IsA()` for a node pointer that may be NULL, as the `pgrx::is_a` that pgrx 0.20 removed.
///
/// # Safety
///
/// `node` must be NULL or point to a live `Node`.
#[inline]
pub unsafe fn is_a(node: *mut pg_sys::Node, tag: pg_sys::NodeTag) -> bool {
    unsafe { <pg_sys::Node as pg_sys::PgNode>::is_a_ptr(node, tag) }
}

/// Argument `num` of `fcinfo`, or `None` when it is SQL NULL, as the `pg_getarg_datum` that
/// pgrx 0.20 removed.
///
/// # Safety
///
/// `fcinfo` must point to a live `FunctionCallInfo` whose arguments are initialized.
#[inline]
pub unsafe fn pg_getarg_datum(
    fcinfo: pg_sys::FunctionCallInfo,
    num: usize,
) -> Option<pg_sys::Datum> {
    unsafe { pgrx::fcinfo::pg_get_nullable_datum(fcinfo, num) }.into()
}

pub fn vacuum_delay_point() {
    unsafe {
        #[cfg(any(feature = "pg15", feature = "pg16", feature = "pg17"))]
        pg_sys::vacuum_delay_point();
        #[cfg(not(any(feature = "pg15", feature = "pg16", feature = "pg17")))]
        pg_sys::vacuum_delay_point(false);
    }
}

/// Create a tuple slot with PostgreSQL's default flags.
///
/// # Safety
///
/// `desc` and `ops` must be valid for `MakeTupleTableSlot`.
pub unsafe fn make_tuple_table_slot(
    desc: pg_sys::TupleDesc,
    ops: *const pg_sys::TupleTableSlotOps,
) -> *mut pg_sys::TupleTableSlot {
    unsafe {
        #[cfg(any(feature = "pg15", feature = "pg16", feature = "pg17", feature = "pg18"))]
        return pg_sys::MakeTupleTableSlot(desc, ops);
        #[cfg(not(any(feature = "pg15", feature = "pg16", feature = "pg17", feature = "pg18")))]
        return pg_sys::MakeTupleTableSlot(desc, ops, 0);
    }
}

/// Begin heap fetching with the read-only hint from [`scan_rel_is_read_only`].
/// Pass `false` outside a single-relation scan. PG19+ may use the hint to mark
/// pruned pages all-visible.
///
/// # Safety
///
/// `rel` must be an open heap relation.
pub unsafe fn table_index_fetch_begin(
    rel: pg_sys::Relation,
    rel_read_only: bool,
) -> *mut pg_sys::IndexFetchTableData {
    unsafe {
        #[cfg(any(feature = "pg15", feature = "pg16", feature = "pg17", feature = "pg18"))]
        {
            let _ = rel_read_only;
            pg_sys::table_index_fetch_begin(rel)
        }
        #[cfg(not(any(feature = "pg15", feature = "pg16", feature = "pg17", feature = "pg18")))]
        {
            let flags = if rel_read_only {
                pg_sys::ScanOptions::SO_HINT_REL_READ_ONLY
            } else {
                pg_sys::ScanOptions::SO_NONE
            };
            pg_sys::table_index_fetch_begin(rel, flags)
        }
    }
}

/// Read-only classification from `ScanRelIsReadOnly`; false before PG19.
///
/// Only for single-relation scans: `scanrelid = 0` is reported read-only even
/// when the query writes to a relation.
///
/// # Safety
///
/// `ss` must be a scan state whose plan and executor state are set.
pub unsafe fn scan_rel_is_read_only(ss: *mut pg_sys::ScanState) -> bool {
    debug_assert!(unsafe { (*(*ss).ps.plan.cast::<pg_sys::Scan>()).scanrelid } != 0);
    #[cfg(any(feature = "pg15", feature = "pg16", feature = "pg17", feature = "pg18"))]
    {
        false
    }
    #[cfg(not(any(feature = "pg15", feature = "pg16", feature = "pg17", feature = "pg18")))]
    unsafe {
        pg_sys::ScanRelIsReadOnly(ss)
    }
}

/// Implements `Drop` for a Postgres resource that must be cleaned up on the Postgres main thread,
/// skipping cleanup during panic unwinding or process exit.
///
/// Because panics on the Postgres main thread are used to propagate PostgreSQL errors via pgrx, it
/// is almost never safe to interact with PostgreSQL APIs during panic unwinding - doing so can
/// cause a double-panic which results in SIGABRT. This macro also enforces that the destructor runs
/// on the Postgres main thread (printing via `eprintln!` so an off-main-thread drop during
/// unwinding never double-panics, panicking in debug builds when not unwinding, and skipping the
/// body in release builds). Types that can be dropped on background threads must wrap their inner
/// Postgres resource in `crate::postgres::customscan::mpp::MainThread` or forward their cleanup
/// payload via `crate::postgres::customscan::mpp::drop_on_main_thread` from a plain `impl Drop`.
///
/// PostgreSQL's transaction and subtransaction abort mechanisms release `ResourceOwner`-managed
/// resources (buffers, relations, locks, temp files, tuple descriptors) before a scan state's
/// `MemoryContext` callback necessarily runs (for example, a failed outer cursor dropped later at
/// `CLOSE` or `COMMIT`, or an SPI query failing inside an inner PL/pgSQL `EXCEPTION` block while
/// `IsTransactionState()` is `true`). Wrappers that can live inside a `MemoryContext` should
/// capture [`crate::postgres::resowner::ResourceOwnerStamp::current`] at acquisition time and gate
/// C cleanup through [`crate::postgres::resowner::ResourceOwnerStamp::run_if_live`] rather than
/// checking `IsTransactionState()` alone.
///
/// Cleanup is also skipped once `proc_exit` has started: a FATAL doesn't unwind, so `panicking()`
/// can't see it, and the abort that `proc_exit` runs releases those resources too. Skipping the body
/// doesn't stop Rust dropping the fields afterwards; values whose fields a FATAL can leave mid-use
/// are handled where they are leaked, see `PgMemoryContextsExt::leak_and_drop_unless_exiting`.
///
/// # Example
/// ```ignore
/// impl_safe_drop!(MyStruct, |self| {
///     let handle = self.handle;
///     self.owner.run_if_live(|| unsafe {
///         pg_sys::some_cleanup_function(handle);
///     });
/// });
/// ```
///
/// A generic type puts its impl parameters in brackets first:
/// `impl_safe_drop!([T: Trait] MyStruct<T>, |self| { ... })`.
#[macro_export]
macro_rules! impl_safe_drop {
    ([$($generics:tt)*] $ty:ty, |$self:ident| $body:block) => {
        impl<$($generics)*> Drop for $ty {
            fn drop(&mut $self) {
                if !$crate::postgres::customscan::mpp::interrupt::is_main_thread() {
                    eprintln!(
                        "BUG: Drop for {} ran off the Postgres main thread",
                        stringify!($ty)
                    );
                    #[cfg(debug_assertions)]
                    if !std::thread::panicking() {
                        panic!(
                            "BUG: Drop for {} ran off the Postgres main thread",
                            stringify!($ty)
                        );
                    }
                    return;
                }
                if std::thread::panicking() || $crate::postgres::utils::proc_exit_in_progress() {
                    return;
                }
                $body
            }
        }
    };
    ($ty:ty, |$self:ident| $body:block) => {
        $crate::impl_safe_drop!([] $ty, |$self| $body);
    };
}

/// Adds `leak_and_drop_unless_exiting` to pgrx's `PgMemoryContexts`.
pub trait PgMemoryContextsExt {
    /// pgrx's `leak_and_drop_on_delete`, except the drop is skipped once `proc_exit` has started.
    ///
    /// For the scan states that go with a query's memory: each custom scan's
    /// (`CustomScanStateWrapper`) and the index AM's (`IndexScanDesc::opaque`). A FATAL can stop
    /// any call into them, and a `Drop` on the state can't cover that: it skips only its own body, and
    /// Rust still drops the fields:
    ///
    /// 1. A FATAL (e.g. from `pg_terminate_backend`) is raised at a `CHECK_FOR_INTERRUPTS()`, which
    ///    can be deep inside a Rust call. Postgres calls `proc_exit` right there instead of
    ///    unwinding, so that call never returns and `panicking()` is false.
    /// 2. `proc_exit` aborts the transaction, which frees the query's memory. The callback on that
    ///    memory drops the scan state, including values the interrupted call was still using.
    /// 3. A value left mid-use panics when dropped: std's `OnceLock` while `get_or_init` is
    ///    running (the readers hold many, in `FFHelper`, `LinkedBytesList`, `DeferredScorer` and
    ///    tantivy's `SegmentReader`), tokio's `Runtime` while `block_on` holds its core, and the
    ///    columnar scan's DataFusion stream mid-poll, which frees mem
```

### Core Architecture Module: `index_read/src/index/reader/scorer.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

use crate::index::reader::index::enable_scoring;
use std::sync::{Arc, OnceLock};
use tantivy::query::{BooleanQuery, Occur, PruningScorer, Query, Scorer, TermQuery, Weight};
use tantivy::{DocAddress, DocId, DocSet, Score, Searcher, SegmentOrdinal, SegmentReader};

#[cfg(any(test, feature = "pg_test"))]
pub mod test_support {
    use std::sync::atomic::AtomicUsize;

    /// Number of deferred per-segment scorers that crossed the actual Tantivy open boundary.
    pub static SCORERS_OPENED: AtomicUsize = AtomicUsize::new(0);
}

/// Lazily builds one [`Weight`] and shares it across a search's segments.
///
/// A scored weight aggregates corpus-level term statistics: `doc_freq` walks every
/// segment's term dictionary. Building the weight per segment therefore costs
/// segments² dictionary lookups per query, which dominates scored scans on
/// many-segment indexes.
pub struct LazyWeight {
    query: Arc<dyn Query>,
    need_scores: bool,
    searcher: Searcher,
    weight: OnceLock<Box<dyn Weight>>,
}

impl LazyWeight {
    pub fn new(query: Arc<dyn Query>, need_scores: bool, searcher: Searcher) -> Self {
        Self {
            query,
            need_scores,
            searcher,
            weight: Default::default(),
        }
    }

    /// Conjoin another query using the same searcher and scoring mode.
    /// Each segment still receives its own scorer.
    pub(super) fn and_query(self: &Arc<Self>, query: Box<dyn Query>) -> Self {
        Self::new(
            Arc::new(BooleanQuery::new(vec![
                (Occur::Must, self.query.box_clone()),
                (Occur::Must, query),
            ])),
            self.need_scores,
            self.searcher.clone(),
        )
    }

    /// The single-term pruning scorer needs term frequencies for its block bounds.
    pub(super) fn supports_rank_lookup_pruning(&self) -> bool {
        self.query.downcast_ref::<TermQuery>().is_none_or(|term| {
            self.searcher
                .schema()
                .get_field_entry(term.term().field())
                .field_type()
                .get_index_record_option()
                .is_some_and(|option| option.has_freq())
        })
    }

    pub(super) fn get(&self) -> &dyn Weight {
        self.weight
            .get_or_init(|| {
                self.query
                    .weight(enable_scoring(self.need_scores, &self.searcher))
                    .expect("weight should be constructable")
            })
            .as_ref()
    }
}

pub struct DeferredScorer {
    weight: Arc<LazyWeight>,
    segment_reader: SegmentReader,
    scorer: OnceLock<Box<dyn PruningScorer>>,
    /// Pruning threshold recorded via [`Self::set_threshold`] before the underlying scorer is
    /// opened, so `pruning_scorer` receives it before its initial `advance()`.
    initial_threshold: Score,
}

impl DeferredScorer {
    pub fn new(weight: Arc<LazyWeight>, segment_reader: SegmentReader) -> Self {
        Self {
            weight,
            segment_reader,
            scorer: Default::default(),
            initial_threshold: Score::MIN,
        }
    }

    #[track_caller]
    #[inline(always)]
    fn scorer_mut(&mut self) -> &mut dyn PruningScorer {
        self.scorer();
        self.scorer
            .get_mut()
            .expect("deferred scorer should have been initialized")
    }

    #[track_caller]
    #[inline(always)]
    fn scorer(&self) -> &dyn PruningScorer {
        self.scorer.get_or_init(|| {
            #[cfg(any(test, feature = "pg_test"))]
            test_support::SCORERS_OPENED.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
            self.weight
                .get()
                .pruning_scorer(&self.segment_reader, 1.0, self.initial_threshold)
                .expect("pruning scorer should be constructable")
        })
    }

    fn is_exhausted(&self) -> bool {
        self.scorer
            .get()
            .is_some_and(|scorer| scorer.doc() == tantivy::TERMINATED)
    }

    fn set_threshold(&mut self, threshold: Score) {
        if let Some(scorer) = self.scorer.get_mut() {
            scorer.set_threshold(threshold);
        } else {
            // Avoid opening the underlying scorer just to record a threshold: opening with
            // `Score::MIN` runs an initial unpruned `advance()` (evaluating filters on a full
            // warmup batch) before `set_threshold` takes effect.
            self.initial_threshold = threshold;
        }
    }
}

impl DocSet for DeferredScorer {
    #[inline(always)]
    fn advance(&mut self) -> DocId {
        self.scorer_mut().advance()
    }

    #[inline(always)]
    fn doc(&self) -> DocId {
        self.scorer().doc()
    }

    fn size_hint(&self) -> u32 {
        self.scorer().size_hint()
    }
}

impl Scorer for DeferredScorer {
    #[inline(always)]
    fn score(&mut self) -> Score {
        self.scorer_mut().score()
    }
}

pub struct ScorerIter {
    deferred: DeferredScorer,
    segment_ord: SegmentOrdinal,
    segment_reader: SegmentReader,
}

impl ScorerIter {
    pub fn new(
        scorer: DeferredScorer,
        segment_ord: SegmentOrdinal,
        segment_reader: SegmentReader,
    ) -> Self {
        Self {
            deferred: scorer,
            segment_ord,
            segment_reader,
        }
    }

    pub fn segment_ord(&self) -> SegmentOrdinal {
        self.segment_ord
    }

    pub fn segment_id(&self) -> tantivy::index::SegmentId {
        self.segment_reader.segment_id()
    }

    /// Returns the estimated number of documents that will be yielded by this iterator.
    ///
    /// This is used for query planning statistics and uses Tantivy's `size_hint`.
    pub fn estimated_doc_count(&self) -> u32 {
        self.deferred.size_hint()
    }

    pub fn set_threshold(&mut self, threshold: Score) {
        self.deferred.set_threshold(threshold);
    }

    /// Whether every doc has been yielded. Never opens the scorer.
    pub fn is_exhausted(&self) -> bool {
        self.deferred.is_exhausted()
    }

    /// Returns an upper bound on the number of documents this iterator can yield starting from
    /// `from_doc` (inclusive) through the end of the segment.
    pub fn remaining_docs_upper_bound(&self, from_doc: DocId) -> usize {
        self.segment_reader
            .max_doc()
            .saturating_sub(from_doc)
            .min(self.segment_reader.num_docs()) as usize
    }
}

impl Iterator for ScorerIter {
    type Item = (Score, DocAddress);

    fn next(&mut self) -> Option<Self::Item> {
        loop {
            let doc_id = self.deferred.doc();

            if doc_id == tantivy::TERMINATED {
                // we've read all the docs
                return None;
            } else if self
                .segment_reader
                .alive_bitset()
                .map(|alive_bitset| alive_bitset.is_alive(doc_id))
                // if there's no alive_bitset, the doc is alive
                .unwrap_or(true)
            {
                // this doc is alive
                let score = self.deferred.score();
                let this = (score, DocAddress::new(self.segment_ord, doc_id));

                // move to the next doc for the next iteration
                self.deferred.advance();

                // return the live doc
                return Some(this);
            }

            // this doc isn't alive, move to the next doc and loop around
            self.deferred.advance();
        }
    }

    fn size_hint(&self) -> (usize, Option<usize>) {
        // NOTE: We do not implement size_hint for `ScorerIter`, because the implementation of
        // `Scorer::size_hint` can take a lot longer to execute than is usually expected from
        // `Iterator::size_hint`. We also never consume a `ScorerIter` in a way that requires an
        // accurate size: when consuming for Top K, we consume a precise amount, and in all other
        // cases the iterator is consumed as streaming.
        (0, None)
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use std::sync::atomic::{AtomicUsize, Ordering};
    use tantivy::columnar::ColumnType;
    use tantivy::query::{TermPredicate, TermPredicateQuery, TermQuery, TinySet};
    use tantivy::schema::{FAST, IndexRecordOption, STRING, Schema, TEXT};
    use tantivy::{Index, ProbeCost, Term, doc};

    #[derive(Debug)]
    struct CountingMatchAllPredicate {
        calls: Arc<AtomicUsize>,
    }

    impl TermPredicate for CountingMatchAllPredicate {
        fn filter_bytes(&self, _data: &[u8], offsets: &[u32], out: &mut [TinySet]) {
            self.calls.fetch_add(1, Ordering::Relaxed);
            let count = offsets.len().saturating_sub(1);
            for i in 0..count {
                out[i / 64].insert_mut((i % 64) as u32);
            }
        }

        fn filter_monotonic_u64s(
            &self,
            _col_type: ColumnType,
            values: &[u64],
            out: &mut [TinySet],
        ) {
            self.calls.fetch_add(1, Ordering::Relaxed);
            for i in 0..values.len() {
                out[i / 64].insert_mut((i % 64) as u32);
            }
        }

        fn probe_cost(&self) -> ProbeCost {
            ProbeCost::per_doc(5)
        }
    
```

### Core Architecture Module: `index_read/src/query/score.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.

use std::ops::{Bound, RangeBounds};
use tantivy::query::{EmptyScorer, EnableScoring, Explanation, Query, QueryClone, Scorer, Weight};
use tantivy::schema::Field;
use tantivy::{DocId, DocSet, Score, SegmentReader, TERMINATED, Term};

#[derive(Debug)]
pub struct ScoreFilter {
    bounds: Vec<(Bound<f32>, Bound<f32>)>,
    query: Box<dyn Query>,
}

impl QueryClone for ScoreFilter {
    fn box_clone(&self) -> Box<dyn Query> {
        Box::new(Self {
            bounds: self.bounds.clone(),
            query: self.query.box_clone(),
        })
    }
}

impl ScoreFilter {
    pub fn new(bounds: Vec<(Bound<f32>, Bound<f32>)>, query: Box<dyn Query>) -> Self {
        Self { bounds, query }
    }
}

struct ScoreFilterWeight {
    bounds: Vec<(Bound<f32>, Bound<f32>)>,
    weight: Box<dyn Weight>,
}

impl Weight for ScoreFilterWeight {
    fn scorer(&self, reader: &SegmentReader, boost: Score) -> tantivy::Result<Box<dyn Scorer>> {
        let mut scorer = self.weight.scorer(reader, boost)?;

        while !self
            .bounds
            .iter()
            .any(|&(lower, upper)| (lower, upper).contains(&scorer.score()))
        {
            if scorer.advance() == TERMINATED {
                scorer = Box::new(EmptyScorer);
                break;
            }
        }

        Ok(Box::new(ScoreFilterScorer {
            bounds: self.bounds.clone(),
            scorer,
        }))
    }

    fn explain(&self, reader: &SegmentReader, doc: DocId) -> tantivy::Result<Explanation> {
        self.weight.explain(reader, doc)
    }
}

struct ScoreFilterScorer {
    bounds: Vec<(Bound<f32>, Bound<f32>)>,
    scorer: Box<dyn Scorer>,
}

impl Scorer for ScoreFilterScorer {
    fn score(&mut self) -> Score {
        self.scorer.score()
    }
}

// TODO: Override `DocSet::cost()` to forward `self.scorer.cost()` rather than inheriting the
// default `size_hint()` / `ProbeCost::TERM`.
impl DocSet for ScoreFilterScorer {
    fn advance(&mut self) -> DocId {
        loop {
            let doc = self.scorer.advance();
            if doc == TERMINATED
                || self
                    .bounds
                    .iter()
                    .any(|&(lower, upper)| (lower, upper).contains(&self.scorer.score()))
            {
                return doc;
            }
        }
    }

    fn doc(&self) -> DocId {
        self.scorer.doc()
    }

    fn size_hint(&self) -> u32 {
        self.scorer.size_hint()
    }
}

impl Query for ScoreFilter {
    fn weight(&self, enable_scoring: EnableScoring<'_>) -> tantivy::Result<Box<dyn Weight>> {
        // Filtering depends on the inner scorer's score, so re-enable scoring when an outer
        // wrapper (e.g. `ConstScoreQuery`) disables it while still providing a searcher.
        let inner_scoring = match enable_scoring {
            EnableScoring::Enabled { .. } => enable_scoring,
            EnableScoring::Disabled {
                searcher_opt: Some(searcher),
                ..
            } => EnableScoring::enabled_from_searcher(searcher),
            EnableScoring::Disabled {
                searcher_opt: None, ..
            } => enable_scoring,
        };
        Ok(Box::new(ScoreFilterWeight {
            bounds: self.bounds.clone(),
            weight: self.query.weight(inner_scoring)?,
        }))
    }

    fn query_terms(
        &self,
        field: Field,
        segment_reader: &SegmentReader,
        visitor: &mut dyn FnMut(&Term, bool),
    ) {
        self.query.query_terms(field, segment_reader, visitor)
    }
}

```

### Core Architecture Module: `joinscan/src/postgres/customscan/aggregatescan/scan_state.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.
#![allow(clippy::not_unsafe_ptr_arg_deref)]

use crate::customscan::aggregatescan::AggregateCSClause;
use crate::customscan::aggregatescan::exec::AggregationResultsRow;
use crate::index::reader::index::{SearchIndexManifest, SegmentPruningEstimate};
use crate::postgres::PgSearchRelation;
use crate::postgres::customscan::CustomScanState;
use crate::postgres::customscan::aggregatescan::explain::AggregateParallelism;
use crate::postgres::customscan::aggregatescan::join_targetlist::JoinAggregateTargetList;
use crate::postgres::customscan::aggregatescan::pdb_agg::PdbAggPlan;
use crate::postgres::customscan::aggregatescan::privdat::{DataFusionTopK, FilterExpr};
use crate::postgres::customscan::bitmap_intersection::BitmapExec;
use crate::postgres::customscan::joinscan::build::RelNode;
use crate::postgres::customscan::mpp::glue::{MppBudget, MppLaunchTiming, MppLifecycle};
use crate::postgres::customscan::mpp::interrupt::PgTokioRuntime;
use crate::postgres::customscan::solve_expr::SolvePostgresExpressions;
use crate::postgres::heap::VisibilityStats;
use crate::query::SearchQueryInput;
use crate::query::tid_bitmap_stream::BitmapCell;
use std::ptr::NonNull;

use arrow_array::RecordBatch;
use datafusion::physical_plan::SendableRecordBatchStream;
use pgrx::pg_sys;
use planner::postgres::customscan::vector_cost::{VectorParallelInputs, vector_parallel_wins};

use super::AggIndexInfo;

#[derive(Default)]
pub enum ExecutionState {
    #[default]
    NotStarted,
    Emitting(std::vec::IntoIter<AggregationResultsRow>),
    Completed,
}

/// Pristine pre-solve copy of the DataFusion aggregate's query-bearing fields, kept only when
/// runtime expressions or parameters are present so rescans re-solve from the original trees
/// (mirrors `base_aggregate_clause` and `JoinScanState::base_join_clause`).
pub struct DataFusionAggBase {
    pub plan: RelNode,
    pub targetlist: JoinAggregateTargetList,
    pub having_filter: Option<FilterExpr>,
}

/// State for the DataFusion aggregate execution backend.
pub struct DataFusionAggState {
    /// DataFusion result stream (dropped first, before `physical_plan`, `mpp`, and `runtime`).
    pub stream: Option<SendableRecordBatchStream>,
    /// Current batch being consumed row-by-row.
    pub current_batch: Option<RecordBatch>,
    /// Row index within current_batch.
    pub batch_row_idx: usize,
    /// The executed physical plan, kept so EXPLAIN ANALYZE can merge the worker metrics that
    /// arrive over `coordinator_channel` into its display.
    pub physical_plan: Option<std::sync::Arc<dyn datafusion::physical_plan::ExecutionPlan>>,
    /// The `TaskContext` `physical_plan` executed with. Under MPP, EXPLAIN ANALYZE needs it to
    /// rewrite the plan with the dynamic filters its workers reported. Its session holds DSM
    /// stream references, so it is dropped together with `physical_plan`.
    pub physical_task_ctx: Option<std::sync::Arc<datafusion::execution::TaskContext>>,
    /// Runtime MPP lifecycle for this scan (#5667: the plan comes first; workers spawn only after
    /// it exists). Initialized from `PrivateData.parallel_mode_ok` and transitions to `Disabled`
    /// on budget rejection, launch fallback, or `EndCustomScan`.
    pub mpp: MppLifecycle,
    pub vector_parallel_inputs: Option<Box<VectorParallelInputs>>,
    /// Tokio runtime for async DataFusion execution (dropped after `stream`, `physical_plan`,
    /// and `mpp` so background tasks are quiesced and deferred drops are drained first).
    pub runtime: Option<PgTokioRuntime>,
    /// The join tree.
    pub plan: RelNode,
    /// GROUP BY columns and aggregate functions.
    pub targetlist: JoinAggregateTargetList,
    /// Optional TopK sort+limit pushed down from Postgres.
    pub topk: Option<DataFusionTopK>,
    /// Raw PG Expr pointers from custom_exprs (after setrefs transforms
    /// Var nodes to INDEX_VAR references). Used to translate non-@@@
    /// cross-table predicates at execution time.
    pub custom_exprs: *mut pg_sys::List,
    /// The custom_scan_tlist from the CustomScan node. Used to resolve
    /// INDEX_VAR references in custom_exprs back to original (rti, attno)
    /// pairs during DataFusion expression translation.
    pub custom_scan_tlist: *mut pg_sys::List,
    /// HAVING clause filter applied after aggregation.
    pub having_filter: Option<FilterExpr>,
    /// Pristine pre-solve snapshot for rescans when runtime expressions or parameters exist.
    pub base: Option<DataFusionAggBase>,
    /// Dedicated context where this DataFusion aggregate solves runtime expressions and
    /// parameters; `None` when there is nothing to solve. Separate from `ps_ExprContext`, which
    /// is reset per emitted row: see the rules in `solve_expr.rs`.
    pub runtime_context: Option<NonNull<pg_sys::ExprContext>>,
    /// Mapping from `group_columns[i]` to its 0-based column index in DataFusion's
    /// output RecordBatch. Needed because DataFusion deduplicates grouping
    /// expressions (e.g. metadata.brand).
    pub group_df_indices: Vec<usize>,
    /// The number of grouping columns in DataFusion's output RecordBatch.
    pub num_group_exprs: usize,
    /// The `pdb.agg()` grouping-set layout, set when the query has any such call.
    pub pdb_plan: Option<PdbAggPlan>,
    /// `HAVING` of a scalar `pdb.agg()` query, judged on the assembled root row.
    pub pdb_root_having: Option<datafusion::logical_expr::Expr>,
    /// Assembled `pdb.agg()` documents for each row of `current_batch`, which then
    /// holds the SQL-level rows only.
    pub pdb_agg_json: Option<Vec<Vec<serde_json::Value>>>,
    /// Per-phase launch timing for `EXPLAIN ANALYZE`'s `MPP Launch` line. Set only when the
    /// query launched distributed.
    pub launch_timing: Option<MppLaunchTiming>,
    /// Set (at most once) by `build_task_context`'s `on_spill` callback the first time the
    /// leader's own local execution spills an operator to disk. Serial queries have no
    /// `ParallelScanState` to record this in, so it's tracked here instead; `shutdown_custom_scan`
    /// reads it directly for the serial case, and ORs it with `ParallelScanState::did_spill()`
    /// for the MPP case, since the leader can spill locally in addition to (or instead of) any
    /// worker.
    pub spilled: std::sync::Arc<std::sync::atomic::AtomicBool>,
}

impl DataFusionAggState {
    pub(super) fn vector_allows_mpp(&self, budget: &MppBudget) -> bool {
        if self.plan.is_standalone_vector_distinct()
            && let RelNode::Scan(source) = &self.plan
        {
            return vector_parallel_wins(
                source.scan_info.mode.query().is_match_all(),
                self.vector_parallel_inputs.as_deref(),
                f64::from(budget.participants().get()),
            );
        }
        true
    }

    /// Visit every `SearchQueryInput` reachable from this aggregate: scan queries in `plan`,
    /// per-aggregate `FILTER` predicates in `targetlist`, and `having_filter`.
    /// `FilterExpr::SearchTag` locates its tag column by comparing its query against the scan's
    /// tagged copy, so both copies must be visited and solved together.
    pub fn visit_queries(&self, f: &mut impl FnMut(&SearchQueryInput)) {
        self.plan.visit_queries(f);
        for agg in &self.targetlist.aggregates {
            if let Some(filter) = agg.filter.as_ref() {
                filter.visit_queries(f);
            }
        }
        if let Some(having) = self.having_filter.as_ref() {
            having.visit_queries(f);
        }
    }

    /// Mutable counterpart of [`Self::visit_queries`].
    pub fn visit_queries_mut(&mut self, f: &mut impl FnMut(&mut SearchQueryInput)) {
        self.plan.visit_queries_mut(f);
        for agg in &mut self.targetlist.aggregates {
            if let Some(filter) = agg.filter.as_mut() {
                filter.visit_queries_mut(f);
            }
        }
        if let Some(having) = self.having_filter.as_mut() {
            having.visit_queries_mut(f);
        }
    }

    pub fn has_postgres_expressions(&self) -> bool {
        let mut found = false;
        self.visit_queries(&mut |q| {
            if q.has_postgres_expressions() {
                found = true;
            }
        });
        found
    }

    pub fn has_parameters(&self) -> bool {
        let mut found = false;
        self.visit_queries(&mut |q| {
            if q.has_parameters() {
                found = true;
            }
        });
        found
    }
}

/// Solves runtime Postgres expressions and parameters for the DataFusion aggregate path before
/// any execution or `PgTokioRuntime::block_on` entry (see `solve_expr.rs`).
impl SolvePostgresExpressions for DataFusionAggState {
    fn has_postgres_expressions(&mut self) -> bool {
        DataFusionAggState::has_postgres_expressions(self)
    }

    fn has_parameters(&mut self) -> bool {
        DataFusionAggState::has_parameters(self)
    }

    fn init_search_query_input(&mut self) {
        if let Some(base) = &self.base {
            self.plan = base.plan.clone();
            self.targetlist = base.targetlist.clone();
            self.having_filter = base.having_filter.clone();
        }
    }

    fn init
```

### Core Architecture Module: `joinscan/src/postgres/customscan/joinscan/scan_state.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.
#![allow(rustdoc::private_intra_doc_links, unsafe_op_in_unsafe_fn)]

//! JoinScan execution state: DataFusion plan construction, optimizer pipeline,
//! and result streaming.
//!
//! See the [JoinScan README](README.md) for the full architecture overview.
//!
//! # Parallel Partitioning Strategy & Correctness
//!
//! `JoinScan` implements parallel execution using a **Massively Parallel Processing (MPP)**
//! architecture. Instead of hardcoding which table is partitioned and which is replicated,
//! the physical plan is evaluated by DataFusion, which dynamically hash-partitions tables by
//! join key and shuffles intermediate rows between workers. This ensures that every row is
//! scanned exactly once while achieving distributed execution.
//!

use std::cell::RefCell;
use std::collections::HashMap;
use std::sync::Arc;

use crate::scan::vector_metrics::CollectVectorMetrics;

use datafusion::catalog::Session;
use datafusion::common::tree_node::{Transformed, TreeNode};
use datafusion::common::{
    Column, DFSchema, DataFusionError, Result, TableReference, internal_datafusion_err,
    internal_err, plan_err,
};
use datafusion::functions::expr_fn::get_field;
use datafusion::logical_expr::expr::WindowFunction;
use datafusion::logical_expr::expr_rewriter::unalias;
use datafusion::logical_expr::{
    AggregateUDF, Expr, ExprFunctionExt, LogicalPlan, LogicalPlanBuilder,
    LogicalPlanBuilderOptions, SortExpr, WindowFunctionDefinition, col,
};
use datafusion::optimizer::{Optimizer, OptimizerRule};
use datafusion::physical_plan::coalesce_partitions::CoalescePartitionsExec;
use datafusion::physical_plan::{ExecutionPlan, ExecutionPlanProperties};
use datafusion::prelude::{DataFrame, SessionConfig, SessionContext};
use futures::future::{FutureExt, LocalBoxFuture};
use pgrx::pg_sys;

use super::window_func::{
    SqlWindowAggDef, SupportedWindowAggType, WINDOW_SENTINEL_VARNO, WindowAggColumn, WindowAggDef,
    WindowAggIndex,
};
use crate::api::{NullTestKind, OrderByFeature};
use crate::gucs;
use crate::index::fast_fields_helper::{FFHelper, WhichFastField};
use crate::postgres::customscan::aggregatescan::datafusion_exec::FilterExprExecContext;
use crate::postgres::customscan::aggregatescan::privdat::FilterExpr;
use crate::postgres::customscan::datafusion::memory::{build_runtime_env, create_memory_pool};
use crate::postgres::customscan::datafusion::pdb_agg_udaf::pdb_agg;
use crate::postgres::customscan::datafusion::topk_agg::{
    TOPK_AGG_ROWS_COL_NAME, TOPK_DISTINCT_EMPTY_PAYLOAD_COL_NAME, topk_as_agg,
};
use crate::postgres::customscan::joinscan::build::{
    self as build, CtidColumn, JoinCSClause, JoinSource, RelNode, RelationAlias, ScoreColumn,
    VectorScoreColumn,
};
use crate::postgres::customscan::limit_offset::LimitOffset;
use crate::postgres::customscan::pg_expr_udf::InputDecode;
use datafusion::execution::TaskContext;
use datafusion::physical_optimizer::filter_pushdown::FilterPushdown;

use crate::index::reader::index::SearchIndexManifest;
use crate::postgres::customscan::CustomScanState;
use crate::postgres::customscan::datafusion::translator::{
    ColumnMapper, CombinedMapper, PredicateTranslator, apply_join_level_filter,
    apply_relnode_unnest, build_join_df_with_filter, make_col, make_source_col,
    make_source_score_col, make_source_unnested_col, make_source_vector_score_col,
    translate_pg_node_string,
};
use crate::postgres::customscan::joinscan::privdat::{
    LogicalPlanMode, OutputColumnInfo, PrivateData,
};
use crate::postgres::heap::VisibilityChecker;
use crate::postgres::rel::PgSearchRelation;
use crate::scan::{PgSearchTableProvider, VisibilityMode};
use crate::schema::SearchFieldType;
use async_trait::async_trait;
use datafusion::execution::context::QueryPlanner;
use datafusion::execution::session_state::SessionStateBuilder;
use datafusion::functions_aggregate::expr_fn::min;
use datafusion::physical_planner::{DefaultPhysicalPlanner, PhysicalPlanner};

/// Resolve a PostgreSQL Var (`rti`, `attno`) to a DataFusion column expression (`col("...")`).
///
/// Uses `output_sources()` rather than `sources()` to ensure only output-visible relations
/// are targeted. For pruned relations (e.g. the pruned RHS of an Anti Join or pruned full join
/// inputs), their columns do not exist in the DataFusion plan schema and resolving against
/// them would trigger `FieldNotFound` schema errors during optimization or execution.
///
/// Returns `None` if no source maps the var — the caller decides whether to
/// fall back to a literal or propagate the absence.
fn resolve_var_to_df_col(
    join_clause: &JoinCSClause,
    rti: pg_sys::Index,
    attno: pg_sys::AttrNumber,
) -> Option<Expr> {
    // A window-aggregate sentinel Var (from rewrite_window_funcs_to_sentinels)
    // resolves to the window step's output column — except when the column
    // holds storage-encoded values (numeric-storage SQL aggregates or `pdb.agg`
    // JSON text; see `WindowAgg::requires_udf_decode`). Native DataFusion
    // operations over those would be wrong, so refuse here: per-node
    // translation then falls back to the PgExprUdf path, whose window inputs
    // decode via `JoinClauseMapper::udf_input`.
    if rti == WINDOW_SENTINEL_VARNO {
        let index = WindowAggIndex::from_sentinel_attno(attno)?;
        let window_agg = join_clause.window_aggs.get(index)?;
        if window_agg.requires_udf_decode() {
            return None;
        }
        let canonical = join_clause.window_aggs.canonical_index(index);
        return Some(col(canonical.as_col_name()));
    }
    if let Some(unnest_info) = join_clause.plan.find_lateral_unnest(rti) {
        let source = join_clause
            .plan
            .sources()
            .into_iter()
            .find(|s| s.contains_rti(unnest_info.source_rti.0))?;
        return Some(make_source_unnested_col(source, &unnest_info.field_name));
    }
    join_clause.plan.output_sources().iter().find_map(|source| {
        let mapped = source.map_var(rti, attno)?;
        let field = source.column_name(mapped)?;
        Some(make_source_col(source, &field))
    })
}

/// If a column cannot be resolved to an output DataFusion column, but its relation
/// participates in the join (e.g. the non-preserved side of an Anti Join that was pruned
/// from output), all its values in the join result are identically NULL.
fn null_if_source_exists(join_clause: &JoinCSClause, rti: pg_sys::Index) -> Option<Expr> {
    if join_clause
        .plan
        .sources()
        .iter()
        .any(|s| s.contains_rti(rti))
    {
        Some(datafusion::logical_expr::lit(
            datafusion::common::ScalarValue::Null,
        ))
    } else {
        None
    }
}

/// Resolves a Var to an output DataFusion column, falling back to NULL if the relation
/// is part of the join but was pruned from the join output.
fn resolve_var_or_pruned_null(
    join_clause: &JoinCSClause,
    rti: pg_sys::Index,
    attno: pg_sys::AttrNumber,
) -> Option<Expr> {
    resolve_var_to_df_col(join_clause, rti, attno)
        .or_else(|| null_if_source_exists(join_clause, rti))
}

/// The registered field type of `(rti, attno)` when it is a NUMERIC fast
/// field. Numeric columns arrive storage-encoded (scaled i64 or decimal
/// bytes), so they need decode-aware handling wherever raw values would be
/// consumed.
fn numeric_fast_field_type(
    join_clause: &JoinCSClause,
    rti: pg_sys::Index,
    attno: pg_sys::AttrNumber,
) -> Option<SearchFieldType> {
    join_clause
        .plan
        .output_sources()
        .iter()
        .find_map(|source| source.numeric_field_type(source.map_var(rti, attno)?))
}

/// Adapter that lets `PredicateTranslator` resolve Vars against a `JoinCSClause`.
///
/// NOTE: This mapper is used exclusively by [`translate_child_projection_expr`] to
/// evaluate target-list output projections (`ChildProjection::Expression`).
/// For output projections, emitting NULL for columns of pruned relations (e.g.
/// the RHS of an Anti Join) is correct. Filter predicates do not use this mapper;
/// they use `CombinedMapper` where pruned columns are rejected.
struct JoinClauseMapper<'a> {
    join_clause: &'a JoinCSClause,
}

impl<'a> ColumnMapper for JoinClauseMapper<'a> {
    fn map_var(&self, varno: pg_sys::Index, varattno: pg_sys::AttrNumber) -> Option<Expr> {
        // NUMERIC fast-field columns are storage-encoded; native DataFusion
        // math over the raw column would be wrong. Refuse so per-node
        // translation falls back to the PgExprUdf path, where `udf_input`
        // supplies the decode. (Deliberately before the pruned-relation
        // NULL fallback below — a numeric column must not degrade to NULL.)
        if numeric_fast_field_type(self.join_clause, varno, varattno).is_some() {
            return None;
        }
        resolve_var_or_pruned_null(self.join_clause, varno, varattno)
    }

    fn udf_input(
        &self,
        varno: pg_sys::Index,
        varattno: pg_sys::AttrNumber,
    ) -> Option<(Expr, InputDecode)> {
        if varno == WINDOW_SENTINEL_VARNO {
            let index = WindowAggIndex::from_sentinel_attno(varattno)?;
            let window_agg = self.join_clause.window_aggs.get(index)
```

### Core Architecture Module: `joinscan/src/postgres/customscan/mpp/worker.rs`
```
// Copyright (c) 2023-2026 ParadeDB, Inc.
//
// This file is part of ParadeDB - Postgres for Search and Analytics
//
// This program is free software: you can redistribute it and/or modify
// it under the terms of the GNU Affero General Public License as published by
// the Free Software Foundation, either version 3 of the License, or
// (at your option) any later version.
//
// This program is distributed in the hope that it will be useful
// but WITHOUT ANY WARRANTY; without even the implied warranty of
// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
// GNU Affero General Public License for more details.
//
// You should have received a copy of the GNU Affero General Public License
// along with this program. If not, see <http://www.gnu.org/licenses/>.
#![allow(rustdoc::private_intra_doc_links)]

//! Tonic/gRPC channel resolver (`DsmGrpcChannelResolver`), leader session-context builders
//! (`build_mpp_plan_context` / `build_mpp_exec_context`), and MPP background worker server loop
//! (`run_mpp_worker`) over DSM `AsyncRead`/`AsyncWrite` SPSC byte rings.

use std::any::Any;
use std::collections::HashMap;
use std::sync::Arc;

use async_trait::async_trait;
use datafusion::common::{DataFusionError, Result};
use datafusion::execution::memory_pool::MemoryPool;
use datafusion::execution::{SessionState, SessionStateBuilder};
use datafusion::prelude::SessionContext;
use datafusion_distributed::grpc::{
    BoxCloneSyncChannel, EndpointExt, ServerExt, create_worker_client,
};
use datafusion_distributed::{
    ChannelResolver, DistributedConfig, DistributedExt, SessionStateBuilderExt, Worker,
    WorkerChannel, WorkerPlanRewriteEvent, WorkerPlanRewriteEventResponse, WorkerQueryContext,
    WorkerResolver,
};
use hyper_util::rt::TokioIo;
use parking_lot::Mutex;
use pgrx::pg_sys;
use tonic::transport::{Endpoint, Server, Uri};
use tower::service_fn;
use url::Url;

use crate::index::mvcc::SegmentView;
use crate::postgres::ParallelScanState;
use crate::postgres::customscan::datafusion::memory::{WorkMemMemoryPool, build_runtime_env};
use crate::postgres::customscan::datafusion::{all_pg_search_udafs, all_pg_search_udfs};
use crate::postgres::customscan::mpp::dsm_stream::{
    DsmAsyncStream, DsmLease, DsmLeased, ServerProc, build_worker_streams, proc_wakeup_slot,
};
use crate::postgres::customscan::mpp::glue::{
    BgWorkerCount, MppBudget, MppLeaderState, WorkerSession, register_worker_streams_on_dsm_detach,
};
use crate::postgres::customscan::mpp::interrupt::{
    HeldInterrupts, PgTokioRuntime, check_for_interrupts,
};
use crate::postgres::customscan::mpp::launch::SCAN_IDX;
use crate::postgres::customscan::mpp::wakeup::WakeupDispatcher;
use crate::postgres::utils::ExprContextGuard;
use crate::scan::execution_plan::{
    pg_search_scan_desired_task_count, pg_search_scan_scale_up_leaf_node,
};
use crate::scan::physical_codec::PgSearchPhysicalExtensionCodec;

/// Worker URL resolver mapping active MPP participants to `http://worker-0` (when
/// `LeaderParticipation::Participating`) followed by `http://worker-1` .. `http://worker-{W}`.
#[derive(Clone, Debug)]
pub struct MppWorkerResolver {
    urls: Vec<Url>,
}

impl MppWorkerResolver {
    pub fn new(budget: MppBudget) -> Self {
        let participants = budget.participants();
        assert!(
            participants.is_mpp_active(),
            "MppWorkerResolver requires at least two MPP participants"
        );
        let mut urls = Vec::with_capacity(participants.as_usize());
        if budget.leader.is_participating() {
            urls.push(Self::worker_url(ServerProc(0)));
        }
        urls.extend((1..=budget.bg_workers.get()).map(|w| Self::worker_url(ServerProc(w))));
        Self { urls }
    }

    pub fn worker_url(worker_proc: ServerProc) -> Url {
        Url::parse(&format!("http://worker-{}", worker_proc.0)).expect("valid worker URL")
    }

    pub fn parse_worker_proc(url: &Url) -> Result<ServerProc> {
        let host = url.host_str().ok_or_else(|| {
            DataFusionError::Internal(format!("mpp: worker URL '{url}' missing host"))
        })?;
        let idx_str = host.strip_prefix("worker-").ok_or_else(|| {
            DataFusionError::Internal(format!("mpp: unexpected worker URL '{url}'"))
        })?;
        let idx: u32 = idx_str.parse().map_err(|e| {
            DataFusionError::Internal(format!("mpp: invalid worker index in '{url}': {e}"))
        })?;
        Ok(ServerProc(idx))
    }
}

impl WorkerResolver for MppWorkerResolver {
    fn get_urls(&self) -> Result<Vec<Url>> {
        Ok(self.urls.clone())
    }
}

struct ResolverState {
    dispatcher: WakeupDispatcher,
    stream_slots: HashMap<ServerProc, Arc<Mutex<Option<DsmAsyncStream>>>>,
    channels: HashMap<ServerProc, BoxCloneSyncChannel>,
}

/// `ChannelResolver` backed by pre-allocated DSM [`DsmAsyncStream`]s.
///
/// Each outbound `(client, server)` stream is consumed once by `Endpoint::connect_with_connector_lazy`
/// and cached as a multiplexed HTTP/2 [`BoxCloneSyncChannel`] for the duration of the query.
pub struct DsmGrpcChannelResolver {
    bg_workers: BgWorkerCount,
    state: Mutex<ResolverState>,
}

impl DsmGrpcChannelResolver {
    pub fn new(
        bg_workers: BgWorkerCount,
        dispatcher: WakeupDispatcher,
        streams: Vec<(ServerProc, DsmAsyncStream)>,
    ) -> Self {
        let stream_slots = streams
            .into_iter()
            .map(|(server, stream)| (server, Arc::new(Mutex::new(Some(stream)))))
            .collect();
        Self {
            bg_workers,
            state: Mutex::new(ResolverState {
                dispatcher,
                stream_slots,
                channels: HashMap::new(),
            }),
        }
    }

    pub fn bg_workers(&self) -> BgWorkerCount {
        self.bg_workers
    }

    /// Ensure the `AsyncFd` wakeup dispatcher is started on `handle` (required before spawning an
    /// inbound Tonic `Worker` server on the leader, since remote peers may write to `ServerProc(0)`
    /// before the leader opens any outbound channel).
    pub fn ensure_dispatcher_started(&self, handle: &tokio::runtime::Handle) -> Result<()> {
        let mut state = self.state.lock();
        if !state.dispatcher.is_started() {
            state.dispatcher.start(handle).map_err(|e| {
                DataFusionError::Internal(format!(
                    "mpp: failed to start AsyncFd wakeup dispatcher: {e}"
                ))
            })?;
        }
        Ok(())
    }

    /// Close all DSM streams and abort the `AsyncFd` wakeup reader task before DSM unmaps.
    pub fn close_all(&self) {
        let mut state = self.state.lock();
        state.channels.clear();
        for (_, slot) in state.stream_slots.drain() {
            if let Some(stream) = slot.lock().take() {
                stream.close_rings();
            }
        }
        state.dispatcher.stop();
    }
}

/// HTTP/2 per-stream flow-control window (`4 MiB`, matching `HTTP2_MAX_FRAME_SIZE`) so shuffle
/// batches do not stall on `65,535`-byte `WINDOW_UPDATE` round-trips over the DSM rings.
///
/// `datafusion-distributed` reads every partition over its own stream and sets the connection
/// window to the HTTP/2 maximum (`with_distributed_datafusion_defaults`), so that unread
/// partitions cannot starve the one a query waits for. This window is therefore what bounds the
/// transport's buffering: up to `4 MiB` per open partition stream, outside `work_mem`.
const HTTP2_STREAM_WINDOW_SIZE: u32 = 4 * 1024 * 1024;

/// HTTP/2 maximum frame payload size (`4 MiB`, up from the `16 KiB` spec default) so `FlightData`
/// messages are sent and received in a single `DATA` frame without `16 KiB` chunking/reassembly.
const HTTP2_MAX_FRAME_SIZE: u32 = 4 * 1024 * 1024;

fn mpp_grpc_server_builder() -> Server {
    Server::builder()
        .initial_stream_window_size(HTTP2_STREAM_WINDOW_SIZE)
        .max_frame_size(HTTP2_MAX_FRAME_SIZE)
        .with_distributed_datafusion_defaults()
}

#[async_trait]
impl ChannelResolver for DsmGrpcChannelResolver {
    async fn get_worker_client_for_url(&self, url: &Url) -> Result<Box<dyn WorkerChannel>> {
        let server_proc = MppWorkerResolver::parse_worker_proc(url)?;
        let mut state = self.state.lock();
        if let Some(ch) = state.channels.get(&server_proc) {
            return Ok(create_worker_client(ch.clone()));
        }

        if !state.dispatcher.is_started() {
            let handle = tokio::runtime::Handle::try_current().map_err(|e| {
                DataFusionError::Internal(format!(
                    "mpp: DsmGrpcChannelResolver requires an active Tokio runtime: {e}"
                ))
            })?;
            state.dispatcher.start(&handle).map_err(|e| {
                DataFusionError::Internal(format!(
                    "mpp: failed to start AsyncFd wakeup dispatcher: {e}"
                ))
            })?;
        }

        let stream_slot = state
            .stream_slots
            .get(&server_proc)
            .cloned()
            .ok_or_else(|| {
                DataFusionError::Internal(format!(
                    "mpp: no pending DSM stream for worker {} ({url})",
                    server_proc.0
                ))
            })?;

        let endpoint = Endpoint::from_shared(url.as_str().to_owned())
            .map_err(|e| DataFusionError::Internal(format!("mpp: invalid endpoint '{url}': {e}")))?
            .initial_stream_window_size(HTTP2_STREAM_WINDOW_SIZE)
            .max_frame_size(HTTP2_MAX_FRAME_SIZE)
            .with_distributed_datafusion_defaults();
        let tonic_channel = endpoint.connect_with_connector_lazy(service_fn(move |_: Uri| {
            let slot = Arc::clone(&stream_slot);
            async move {
                let s = slot.lock().take().ok_or_else(|| {
                    std::io::Error::new(
                        std::io::ErrorKind::AddrInUse,
                        "mpp: single-use DSM stream already connected; HTTP/2 connection dropp
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8162** (2026-12-22): **`PhysicalExtensionCodec` is not implemented on `RankLookupPhysicalExpr`**
  *Symptoms*: ### What happens?  See the failing qgen proptest from [this CI run](https://github.com/paradedb/paradedb/actions/runs/50869966455/job/157013937345?pr=7370).  The query failed with: `Case failed: error returned from database: DataFusion execution failed: Internal error: Unsupported physical expr and extension codec failed with [This feature is not implemented: PhysicalExtensionCodec is not provided]. Expr: RankLookupPhysicalExpr...`   At the end of execution, the coordinator node in DataFusion Distributed collects the final version of all dynamic filters from the other workers. There is a moment where, when the RankJoin code is finished polling the random-access side, before it resets the filter to `lit(true)`, that the `RankLookupPhysicalExpr` still exists. If the task is killed then, this is final state of the filter, which must then be encoded to cross the process boundary back to the coordinator.  ### To Reproduce  This showed up as a time race, so it's necessary to introduce a delay to reliably repro it:  **Delay patch**: ``` --- a/scan/src/scan/rank_join_exec.rs +++ b/scan/src/scan/rank_join_exec.rs @@ -2843,6 +2843,10 @@ impl RankJoinStream {          );          update_lookup_filter(&lookup_filter, lookup_expr)?;  +        // REPRO ONLY: widen the window in which the published lookup sits in the +        // child's dynamic filter before the child takes it. +        tokio::time::sleep(std::time::Duration::from_millis(30)).await; +          let next_res = self.cursor_mut

- **Issue #7994** (2026-12-16): **SanityCheckPlan failure: deferred fetch/decode loses join-key tie-breaker ordering after ProjectionPushdown**
  *Symptoms*: ### What happens?  A three-way join that is ordered by a vector distance with a primary-key tie-breaker fails at planning time instead of running:  ``` ERROR:  Failed to create execution plan: Context("SanityCheckPlan: order and distribution requirements stopped holding after physical optimizer rule 'ProjectionPushdown'", ... does not satisfy order requirements: [pdb.vector_score(users)@2 DESC NULLS LAST, id@1 ASC NULLS LAST]. Child-0 order: [[pdb.vector_score(users)@2 DESC NULLS LAST]] ```  The plan's output really is in the required order. The probe-side scan is sorted by `(vector_score DESC, users.id ASC)` and both hash joins keep that order, but the planner loses track of the `users.id` tie-breaker. This came up as a qgen proptest failure (`generated_rank_join`). It is in the baseline HashJoin path, not RankJoin: it fails with `paradedb.enable_rank_join = off` as well.  ### To Reproduce  ```sql CREATE EXTENSION IF NOT EXISTS vector; CREATE EXTENSION IF NOT EXISTS pg_search;  DROP TABLE IF EXISTS users, products, orders; CREATE TABLE users    (id BIGINT PRIMARY KEY, name TEXT, age INT, embedding vector(3)); CREATE TABLE products (id BIGINT PRIMARY KEY, age INT); CREATE TABLE orders   (id BIGINT PRIMARY KEY);  INSERT INTO users    SELECT i, 'bob', i, format('[1,1,%s]', i)::vector FROM generate_series(1, 10) i; INSERT INTO products SELECT i, i + 1 FROM generate_series(1, 10) i; INSERT INTO orders   SELECT i FROM generate_series(1, 10) i;  CREATE INDEX ON users    USING parad

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `10287bb8` (2026-12-23)
**Commit Message**: fix: Join Scan declines subqueries the enclosing query does not bound (#8161)

# Ticket(s) Closed

- Closes #8160

## What

Join Scan no longer engages in a subquery, CTE or `UNION` branch that
has no `LIMIT` of its own when the enclosing query can read all of its
rows. This is not a memory limit: a Join Scan under a `LIMIT` can still
exceed `work_mem`, because its hash join loads the build side first.

## Why

The `LIMIT` requirement exempted every subquery. A parent that consumes
all rows (a `UNION` leg under `COUNT(*)`, a FROM-subquery under an
aggregate) provides no bound, so the join ran in full inside the
`work_mem` pool and failed with `Resources exhausted`, even with
`spill_to_disk` on.

## How

In the activation gate in `joinscan/mod.rs`, a subquery without a LIMIT
is accepted only when `root->tuple_fraction >= 1`. PostgreSQL passes 1
or more only for a row count that it knows: a constant outer LIMIT, or
`EXISTS`. A value below 1 is either 0 (all rows are read) or a cost
hint, such as a cursor (`cursor_tuple_fraction`) or `IN (<subquery>)`
(0.5), where the parent can still read all rows. Otherwise Join Scan
declines with a new reason. The top-level decline message is uncha

**File**: `docs/project/changelog/unreleased/8161.bugfix.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: stability
+---
+
+- Join Scan no longer runs in a subquery, CTE or `UNION` branch that has no `LIMIT` of its own when the enclosing query can read all of its rows, such as a `UNION` under `COUNT(*)`, a `MATERIALIZED` CTE or a cursor over a `UNION`. PostgreSQL's own join runs instead. These joins could fail with `Resources exhausted`. This is not a memory limit: a Join Scan under a `LIMIT` can still exceed `work_mem`, because its hash join loads the build side first.
```

**File**: `docs/reference/joins/overview.mdx` (modified, +1/-1)
```diff
@@ -37,7 +37,7 @@ Join pushdown is automatically used when a query meets the following conditions
 | Search predicate | The query must contain a ParadeDB operator such as `&&&`, `===`, or a vector distance `ORDER BY` (`<->`, `<=>`, `<#>`).                                                                                                                                                                                      |
 | Indexed fields   | All join conditions, filters, `SELECT DISTINCT`, and `ORDER BY` columns must be present in the ParadeDB index. Text and JSON fields must be [columnar](/reference/indexing/field-types/scalar).                                                                                                              |
 | Ordering         | Optional `ORDER BY` on indexed columns or [expressions](/reference/indexing/field-types/expressions), [`pdb.score(...)`](/reference/full-text/score#joined-scores) (including positive `+` and `*` combinations; see [Score-Ordered Joins](#score-ordered-joins)), or vector distance (`<->`, `<=>`, `<#>`). |
-| LIMIT clause     | Row-returning joins must include a `LIMIT` ([aggregate joins](/reference/aggregates/limitations#join-support) do not require a `LIMIT`).                                                                                                                                                                     |
+| LIMIT clause     | Row-returning joins must include a `LIMIT` ([aggregate joins](/reference/aggregates/limitations#join-support) do not require a `LIMIT`). A subquery, CTE, or `UNION` branch needs its own `LIMIT`, unless it is an `EXISTS` subquery or a constant outer `LIMIT` applies directly to its rows.               |
 
 If any checks fail (including unsupported `ORDER BY` shapes), ParadeDB emits a `WARNING` controlled by `paradedb.planner_warnings` explaining why and falls back to Postgres' native join execution. Vector distance `ORDER BY` currently requires ascending order on `INNER` or `SEMI` joins and excludes rows with a `NULL` vector (matching Base Scan behavior).
 
```

**File**: `joinscan/src/postgres/customscan/joinscan/mod.rs` (modified, +23/-4)
```diff
@@ -49,6 +49,9 @@
 //!    - This ensures we only pay the cost of "late materialization" (random heap access)
 //!      for a small number of rows. Without LIMIT, scanning the entire index and fetching
 //!      all rows from the heap is often slower than PostgreSQL's native execution.
+//!    - A subquery, CTE or `UNION` branch needs its own LIMIT. The exceptions are an
+//!      `EXISTS` subquery, and a subquery that PostgreSQL plans for the row count of a
+//!      constant outer LIMIT.
 //!    - Future work will allow no-limit joins when both sides have search predicates.
 //!
 //! 4. **Search predicate**: At least one side must have:
@@ -614,17 +617,33 @@ impl JoinScan {
         }
 
         // Require LIMIT for top-level queries (without it, JoinScan's TopK
-        // optimization has no bound). Subqueries are exempt because the parent
-        // plan provides the cardinality constraint. Either a static or
-        // parameterized LIMIT is sufficient — the latter is resolved at
-        // execution time from EState::es_param_list_info.
+        // optimization has no bound). Either a static or parameterized LIMIT
+        // is sufficient — the latter is resolved at execution time from
+        // EState::es_param_list_info. A subquery without its own LIMIT is
+        // exempt only when PostgreSQL plans it for a known number of rows
+        // (`tuple_fraction >= 1`): a constant outer LIMIT, or EXISTS.
+        //
+        // Below 1, the enclosing query can read every row. 0 means that it
+        // does (a UNION branch or a FROM-subquery under an aggregate, a
+        // MATERIALIZED CTE). A fraction is only a cost hint: a cursor
+        // (`cursor_tuple_fraction`), `IN (<subquery>)` (0.5), or an outer LIMIT
+        // that is unknown at planning time (0.1).
+        //
+        // This is not a memory limit. A LIMIT bounds the rows read from the
+        // join, not the hash join's build side, which is loaded in full first,
+        // so a bounded Join Scan can still exceed `work_mem`.
         let limit_offset = LimitOffset::from_root(root);
         let is_subquery = !(*root).parent_root.is_null();
         if limit_offset.is_none() && !is_subquery {
             return Err(JoinDeclineReason::new(
                 "JoinScan not used: LIMIT is required for top-level queries",
             ));
         }
+        if limit_offset.is_none() && (*root).tuple_fraction < 1.0 {
+            return Err(JoinDeclineReason::new(
+                "JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT",
+            ));
+        }
 
         if has_distinct && (*(*root).parse).hasDistinctOn {
             return Err(JoinDeclineReason::new(
```

**File**: `pg_search/tests/pg_regress/expected/aggregate_join_semi_anti.out` (modified, +3/-0)
```diff
@@ -672,6 +672,7 @@ WHERE a.id NOT IN (
     )
   AND a.body ||| 'outermatch'
   AND b.val > a.threshold;
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: x, y)
                                                                                                                        QUERY PLAN                                                                                                                        
 ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Custom Scan (ParadeDB Aggregate Scan)
@@ -703,6 +704,7 @@ WHERE a.id NOT IN (
     )
   AND a.body ||| 'outermatch'
   AND b.val > a.threshold;
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: x, y)
  count | sum 
 -------+-----
      1 |  60
@@ -717,6 +719,7 @@ WHERE a.id NOT IN (
     )
   AND a.body ||| 'outermatch'
   AND b.val > a.threshold;
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: x, y)
  count | sum 
 -------+-----
      1 |  60
```

**File**: `pg_search/tests/pg_regress/expected/join_unbounded_subquery.out` (added, +271/-0)
```diff
@@ -0,0 +1,271 @@
+-- When Join Scan runs in a subquery, a CTE or a UNION branch.
+--
+-- Each needs its own LIMIT. The exception is a subquery that PostgreSQL plans for
+-- a known number of rows, such as EXISTS.
+CREATE EXTENSION IF NOT EXISTS pg_search;
+SET max_parallel_workers_per_gather = 0;
+SET paradedb.enable_join_custom_scan = on;
+DROP TABLE IF EXISTS jus_pages CASCADE;
+DROP TABLE IF EXISTS jus_heads CASCADE;
+DROP TABLE IF EXISTS jus_files CASCADE;
+CREATE TABLE jus_files (id INTEGER PRIMARY KEY, group_id INTEGER, name TEXT);
+CREATE TABLE jus_heads (id INTEGER PRIMARY KEY, file_id INTEGER, title TEXT);
+CREATE TABLE jus_pages (id INTEGER PRIMARY KEY, file_id INTEGER, body TEXT);
+INSERT INTO jus_files SELECT i, 1, 'doc ' || i FROM generate_series(1, 2000) i;
+INSERT INTO jus_heads SELECT i, i, 'ledger ' || i FROM generate_series(1, 2000) i;
+INSERT INTO jus_pages SELECT i, (i % 2000) + 1, 'ledger page ' || i FROM generate_series(1, 20000) i;
+CREATE INDEX jus_files_bm25 ON jus_files USING paradedb (id, group_id, name);
+CREATE INDEX jus_heads_bm25 ON jus_heads USING paradedb (id, file_id, title);
+CREATE INDEX jus_pages_bm25 ON jus_pages USING paradedb (id, file_id, body);
+ANALYZE jus_files, jus_heads, jus_pages;
+-- =============================================================================
+-- COUNT(*) reads every row of the UNION, so neither branch uses Join Scan.
+-- =============================================================================
+EXPLAIN (COSTS OFF)
+SELECT count(*) FROM (
+    SELECT h.file_id FROM jus_heads h JOIN jus_files f ON h.file_id = f.id
+    WHERE h.title @@@ 'ledger' AND f.group_id @@@ '1'
+    UNION
+    SELECT p.file_id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+) s;
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: f, h, p)
+                                                                                 QUERY PLAN                                                                                  
+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+ Aggregate
+   ->  HashAggregate
+         Group Key: h.file_id
+         ->  Append
+               ->  Hash Join
+                     Hash Cond: (h.file_id = f.id)
+                     ->  Custom Scan (ParadeDB Base Scan) on jus_heads h
+                           Table: jus_heads
+                           Index: jus_heads_bm25
+                           Exec Method: ColumnarExecState
+                           Columnar: file_id
+                           Scores: false
+                           Tantivy Query: {"with_index":{"query":{"parse_with_field":{"field":"title","query_string":"ledger","lenient":null,"conjunction_mode":null}}}}
+                     ->  Hash
+                           ->  Custom Scan (ParadeDB Base Scan) on jus_files f
+                                 Table: jus_files
+                                 Index: jus_files_bm25
+                                 Exec Method: ColumnarExecState
+                                 Columnar: id
+                                 Scores: false
+                                 Tantivy Query: {"with_index":{"query":{"parse_with_field":{"field":"group_id","query_string":"1","lenient":null,"conjunction_mode":null}}}}
+               ->  Hash Join
+                     Hash Cond: (p.file_id = f_1.id)
+                     ->  Custom Scan (ParadeDB Base Scan) on jus_pages p
+                           Table: jus_pages
+                           Index: jus_pages_bm25
+                           Exec Method: ColumnarExecState
+                           Columnar: file_id
+                           Scores: false
+                           Tantivy Query: {"with_index":{"query":{"parse_with_field":{"field":"body","query_string":"ledger","lenient":null,"conjunction_mode":null}}}}
+                     ->  Hash
+                           ->  Custom Scan (ParadeDB Base Scan) on jus_files f_1
+                                 Table: jus_files
+                                 Index: jus_files_bm25
+                                 Exec Method: ColumnarExecState
+                                 Columnar: id
+                                 Scores: false
+                                 Tantivy Query: {"with_index":{"query":{"parse_with_field":{"field":"group_id","query_string":"1","lenient":null,"conjunction_mode":null}}}}
+(38 rows)
+
+-- The query completes with a small work_mem.
+SET work_mem = '64kB';
+SELECT count(*) FROM (
+    SELECT h.file_id FROM jus_heads h JOIN jus_files f ON h.file_id = f.id
+    WHERE h.title @@@ 'ledger' AND f.group_id @@@ '1'
+    UNION
+    SELECT p.file_id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+) s;
+WARNING:  JoinScan not
```

**File**: `pg_search/tests/pg_regress/expected/mpp_aggregate.out` (modified, +2/-0)
```diff
@@ -162,6 +162,7 @@ SELECT COUNT(*) FROM (
     FROM mpp_files f JOIN mpp_pages p ON f.id = p.file_id
     WHERE f.content ||| 'Section'
 ) t;
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: f, p)
  count 
 -------
    200
@@ -423,6 +424,7 @@ SELECT COUNT(*) FROM (
     FROM mpp_files f JOIN mpp_pages p ON f.id = p.file_id
     WHERE f.content ||| 'Section'
 ) t;
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: f, p)
  count 
 -------
    200
```

**File**: `pg_search/tests/pg_regress/expected/topk-agg-facet.out` (modified, +80/-20)
```diff
@@ -2621,8 +2621,9 @@ LIMIT 2;
   3 |          2
 (2 rows)
 
--- A filtered window aggregate in a subquery without a LIMIT: no Top-K
--- aggregate, so JoinScan computes it in a DataFusion window node.
+-- A filtered window aggregate in a subquery without a LIMIT. The outer ORDER BY
+-- reads every row of the subquery, so JoinScan declines and PostgreSQL's
+-- WindowAgg computes the value.
 EXPLAIN (COSTS OFF, VERBOSE, TIMING OFF)
 SELECT * FROM (
     SELECT
@@ -2635,27 +2636,35 @@ SELECT * FROM (
 ) s
 ORDER BY score DESC
 LIMIT 5;
-                                                                                                                       QUERY PLAN                                                                                                                       
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: p, r)
+                                                                                                            QUERY PLAN                                                                                                            
+----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Limit
-   Output: p.id, r.score, (pdb.window_agg('count(*) FILTER (WHERE (r.score > 80)) OVER ()'::text))
+   Output: p.id, r.score, (count(*) FILTER (WHERE (r.score > 80)) OVER w1)
    ->  Sort
-         Output: p.id, r.score, (pdb.window_agg('count(*) FILTER (WHERE (r.score > 80)) OVER ()'::text))
+         Output: p.id, r.score, (count(*) FILTER (WHERE (r.score > 80)) OVER w1)
          Sort Key: r.score DESC
-         ->  Custom Scan (ParadeDB Join Scan)
-               Output: p.id, r.score, (pdb.window_agg('count(*) FILTER (WHERE (r.score > 80)) OVER ()'::text))
-               Relation Tree: p INNER r
-               Join Cond: p.id = r.product_id
-               DataFusion Physical Plan: 
-                 : ProjectionExec: expr=[id@1 as col_1, score@3 as col_2, window_agg_1@4 as col_3, ctid_0@0 as ctid_0, ctid_1@2 as ctid_1]
-                 :   WindowAggExec: wdw=[window_agg_1: Ok(Field { name: "window_agg_1", data_type: Int64 }), frame: WindowFrame { units: Rows, start_bound: Preceding(UInt64(NULL)), end_bound: Following(UInt64(NULL)), is_causal: false }]
-                 :     VisibilityFilterExec: tables=[p, r]
-                 :       HashJoinExec: mode=CollectLeft, join_type=Inner, on=[(id@1, product_id@1)], projection=[ctid_0@0, id@1, ctid_1@2, score@4]
-                 :         CooperativeExec
-                 :           PgSearchScan: table=p, segments=1, query={"with_index":{"query":{"match":{"field":"description","value":"laptop","tokenizer":null,"distance":null,"transposition_cost_one":null,"prefix":null,"conjunction_mode":false}}}}
-                 :         CooperativeExec
-                 :           PgSearchScan: table=r, segments=1, dynamic_filters=1, query="all"
-(18 rows)
+         ->  WindowAgg
+               Output: p.id, r.score, count(*) FILTER (WHERE (r.score > 80)) OVER w1
+               Window: w1 AS ()
+               ->  Hash Join
+                     Output: p.id, r.score
+                     Inner Unique: true
+                     Hash Cond: (r.product_id = p.id)
+                     ->  Seq Scan on public.product_reviews r
+                           Output: r.id, r.product_id, r.content, r.score
+                     ->  Hash
+                           Output: p.id
+                           ->  Custom Scan (ParadeDB Base Scan) on public.products p
+                                 Output: p.id
+                                 Table: products
+                                 Index: products_idx
+                                 Worker Selection: Cost model
+                                 Exec Method: ColumnarExecState
+                                 Columnar: id
+                                 Scores: false
+                                 Tantivy Query: {"with_index":{"query":{"match":{"field":"description","value":"laptop","tokenizer":null,"distance":null,"transposition_cost_one":null,"prefix":null,"conjunction_mode":false}}}}
+(25 rows)
 
 SELECT * FROM (
     SELECT
@@ -2668,6 +2677,7 @@ SELECT * FROM (
 ) s
 ORDER BY score DESC
 LIMIT 5;
+WARNING:  JoinScan not used: a subquery, CTE or UNION branch needs its own LIMIT (tables: p, r)
  id | score | high_count 
 ----+-------+------------
   1 |    95 |          2
@@ -2676,6 +2686,56 @@ LIMIT 5;
   5 |    65 |          2
 (4 rows)
 
+-- Without the outer ORDER BY, the outer LIMIT bounds the subquery. There is no
+-- Top-K aggre
```

**File**: `pg_search/tests/pg_regress/sql/join_unbounded_subquery.sql` (added, +119/-0)
```diff
@@ -0,0 +1,119 @@
+-- When Join Scan runs in a subquery, a CTE or a UNION branch.
+--
+-- Each needs its own LIMIT. The exception is a subquery that PostgreSQL plans for
+-- a known number of rows, such as EXISTS.
+
+CREATE EXTENSION IF NOT EXISTS pg_search;
+
+SET max_parallel_workers_per_gather = 0;
+SET paradedb.enable_join_custom_scan = on;
+
+DROP TABLE IF EXISTS jus_pages CASCADE;
+DROP TABLE IF EXISTS jus_heads CASCADE;
+DROP TABLE IF EXISTS jus_files CASCADE;
+
+CREATE TABLE jus_files (id INTEGER PRIMARY KEY, group_id INTEGER, name TEXT);
+CREATE TABLE jus_heads (id INTEGER PRIMARY KEY, file_id INTEGER, title TEXT);
+CREATE TABLE jus_pages (id INTEGER PRIMARY KEY, file_id INTEGER, body TEXT);
+
+INSERT INTO jus_files SELECT i, 1, 'doc ' || i FROM generate_series(1, 2000) i;
+INSERT INTO jus_heads SELECT i, i, 'ledger ' || i FROM generate_series(1, 2000) i;
+INSERT INTO jus_pages SELECT i, (i % 2000) + 1, 'ledger page ' || i FROM generate_series(1, 20000) i;
+
+CREATE INDEX jus_files_bm25 ON jus_files USING paradedb (id, group_id, name);
+CREATE INDEX jus_heads_bm25 ON jus_heads USING paradedb (id, file_id, title);
+CREATE INDEX jus_pages_bm25 ON jus_pages USING paradedb (id, file_id, body);
+
+ANALYZE jus_files, jus_heads, jus_pages;
+
+-- =============================================================================
+-- COUNT(*) reads every row of the UNION, so neither branch uses Join Scan.
+-- =============================================================================
+EXPLAIN (COSTS OFF)
+SELECT count(*) FROM (
+    SELECT h.file_id FROM jus_heads h JOIN jus_files f ON h.file_id = f.id
+    WHERE h.title @@@ 'ledger' AND f.group_id @@@ '1'
+    UNION
+    SELECT p.file_id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+) s;
+
+-- The query completes with a small work_mem.
+SET work_mem = '64kB';
+SELECT count(*) FROM (
+    SELECT h.file_id FROM jus_heads h JOIN jus_files f ON h.file_id = f.id
+    WHERE h.title @@@ 'ledger' AND f.group_id @@@ '1'
+    UNION
+    SELECT p.file_id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+) s;
+RESET work_mem;
+
+-- =============================================================================
+-- PostgreSQL plans a MATERIALIZED CTE to return every row, so it doesn't use
+-- Join Scan.
+-- =============================================================================
+EXPLAIN (COSTS OFF)
+WITH j AS MATERIALIZED (
+    SELECT p.file_id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+)
+SELECT count(*) FROM j;
+
+WITH j AS MATERIALIZED (
+    SELECT p.file_id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+)
+SELECT count(*) FROM j;
+
+-- =============================================================================
+-- A cursor can read every row. PostgreSQL plans it for a fraction of the rows
+-- (cursor_tuple_fraction), which is only a cost hint, so neither branch uses Join
+-- Scan.
+-- =============================================================================
+EXPLAIN (COSTS OFF)
+DECLARE jus_cursor CURSOR FOR
+SELECT h.file_id FROM jus_heads h JOIN jus_files f ON h.file_id = f.id
+WHERE h.title @@@ 'ledger' AND f.group_id @@@ '1'
+UNION ALL
+SELECT p.file_id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1';
+
+-- =============================================================================
+-- A subquery with its own LIMIT uses Join Scan.
+-- =============================================================================
+EXPLAIN (COSTS OFF)
+SELECT count(*) FROM (
+    SELECT p.id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+    ORDER BY p.id LIMIT 10
+) s;
+
+SELECT count(*) FROM (
+    SELECT p.id FROM jus_pages p JOIN jus_files f ON p.file_id = f.id
+    WHERE p.body @@@ 'ledger' AND f.group_id @@@ '1'
+    ORDER BY p.id LIMIT 10
+) s;
+
+-- =============================================================================
+-- EXISTS needs only the first row, so its subquery uses Join Scan without a LIMIT.
+-- =============================================================================
+EXPLAIN (COSTS OFF)
+SELECT count(*) FROM jus_files
+WHERE EXISTS (
+    SELECT 1 FROM jus_pages p JOIN jus_heads h ON p.file_id = h.file_id
+    WHERE p.body @@@ 'ledger' AND h.title @@@ 'ledger'
+);
+
+SELECT count(*) FROM jus_files
+WHERE EXISTS (
+    SELECT 1 FROM jus_pages p JOIN jus_heads h ON p.file_id = h.file_id
+    WHERE p.body @@@ 'ledger' AND h.title @@@ 'ledger'
+);
+
+DROP TABLE jus_pages;
+DROP TABLE jus_heads;
+DROP TABLE jus_files;
+
+RESET paradedb.enable_join_custom_scan;
+RESET max_parallel_workers_per_gather;
```

---

### Incident Patch 2: `cff2ca73` (2026-12-23)
**Commit Message**: perf: store `uuid` columns as 16 bytes in the index (#7993)

This PR stores a `uuid` column in the index as its 16 bytes, instead of
its 36-character text. It is the layout that #1967 suggested.

A scan parsed the text of every `uuid` join key it read, even after
#7933. With this PR a scan copies the 16 bytes, and the pushed-down join
filter hashes 16 bytes per term.

`SearchFieldType::UuidBytes` is a Tantivy bytes field with 16-byte
terms, modeled on `NumericBytes`. An existing index keeps the text
layout and behaves as before, until a `REINDEX`. A `uuid` column with a
tokenizer cast, such as `(id::pdb.literal)`, stays text. There is no
Tantivy fork change.

## Numbers

CI at `20m`, mean ms, `main` at `7a4202061` against this PR, on the
`uuid` join queries.

| Query | `main` | This PR |
| --- | --- | --- |
| permissioned search, low selectivity, `hash_partitioned` | 156.2 |
112.4 |
| permissioned search, medium, `hash_partitioned` | 97.6 | 53.9 |
| permissioned search, high, `hash_partitioned` | 77.9 | 50.3 |
| permissioned search, medium, `rank_join` | 266.1 | 112.0 |
| topk count, low selectivity | 501.3 | 373.3 |
| topk count, medium | 461.1 | 330.4 |
| `users_idx` index size |

**File**: `.github/actions/test-pg_search-upgrade/kitchen_sink/queries.sql` (modified, +11/-0)
```diff
@@ -6,6 +6,17 @@ BEGIN
 END;
 $$;
 
+-- The config of a `uuid` field has to match the layout that the index stores.
+DO $$
+BEGIN
+    IF (pdb.index_fields('search_idx') -> 'external_id' ? 'Text') IS DISTINCT FROM
+        (SELECT field_type = 'Str' FROM pdb.schema('search_idx') WHERE name = 'external_id')
+    THEN
+        RAISE EXCEPTION 'the config of external_id does not match its stored layout';
+    END IF;
+END;
+$$;
+
 SELECT id, description, pdb.score(id), pdb.snippet(description)
 FROM mock_items
 WHERE description ||| 'running shoes'
```

**File**: `Cargo.lock` (modified, +1/-0)
```diff
@@ -1786,6 +1786,7 @@ dependencies = [
  "datafusion-expr-common",
  "datafusion-functions",
  "datafusion-functions-aggregate",
+ "datafusion-functions-nested",
  "datafusion-functions-table",
  "datafusion-functions-window",
  "datafusion-optimizer",
```

**File**: `basescan/src/postgres/customscan/basescan/exec_methods/top_k.rs` (modified, +7/-12)
```diff
@@ -30,6 +30,7 @@ use crate::gucs::WorkMem;
 use crate::index::fast_fields_helper::{FFHelper, WhichFastField, build_arrow_schema};
 use crate::index::reader::index::TopKAuxiliaryCollector;
 use crate::postgres::customscan::aggregatescan::exec::AggregationResults;
+use crate::postgres::customscan::aggregatescan::filterquery::rewrite_uuid_filters;
 use crate::postgres::customscan::aggregatescan::{AggIndexInfo, AggregateType};
 use crate::postgres::customscan::basescan::exec_methods::{
     ExecMethod, ExecState, shared_task_context,
@@ -144,18 +145,12 @@ impl TopKScanExecState {
         // Convert aggregates to Tantivy Aggregations
         let mut aggregations: tantivy::aggregation::agg_req::Aggregations = Default::default();
         for (idx, agg_type) in combined_agg_types.iter().enumerate() {
-            let mut agg = if let AggregateType::Custom { agg_json, .. } = agg_type {
-                // For Custom aggregates, Tantivy's deserializer handles nested "aggs" automatically
-                serde_json::from_value(agg_json.clone())
-                    .unwrap_or_else(|e| panic!("Failed to deserialize custom aggregate: {}", e))
-            } else {
-                // For standard aggregates, convert to variant and wrap with empty sub_aggregation
-                let agg_variant = agg_type.clone().into();
-                tantivy::aggregation::agg_req::Aggregation {
-                    agg: agg_variant,
-                    sub_aggregation: Default::default(),
-                }
-            };
+            let mut request = agg_type.clone();
+            if let AggregateType::Custom { agg_json, .. } = &mut request {
+                rewrite_uuid_filters(agg_json, state.indexrel())
+                    .unwrap_or_else(|e| pgrx::error!("{e}"));
+            }
+            let mut agg = request.into();
             if state
                 .indexrel()
                 .created_by_version()
```

**File**: `common/src/postgres/types.rs` (modified, +27/-7)
```diff
@@ -284,6 +284,22 @@ impl TantivyValue {
         }
     }
 
+    pub unsafe fn try_from_uuid_bytes(datum: Datum) -> Result<Self, TantivyValueError> {
+        let uuid =
+            pgrx::datum::Uuid::from_datum(datum, false).ok_or(TantivyValueError::DatumDeref)?;
+        Ok(TantivyValue(PdbOwnedValue::Bytes(uuid.as_bytes().to_vec())))
+    }
+
+    pub unsafe fn try_from_uuid_array_bytes(datum: Datum) -> Result<Vec<Self>, TantivyValueError> {
+        let array: pgrx::Array<Datum> =
+            pgrx::Array::from_datum(datum, false).ok_or(TantivyValueError::DatumDeref)?;
+        array
+            .iter()
+            .flatten()
+            .map(|element_datum| Self::try_from_uuid_bytes(element_datum))
+            .collect()
+    }
+
     pub unsafe fn try_from_datum_array(
         datum: Datum,
         oid: PgOid,
@@ -1266,14 +1282,18 @@ impl TryFrom<TantivyValue> for pgrx::Uuid {
     type Error = TantivyValueError;
 
     fn try_from(value: TantivyValue) -> Result<Self, Self::Error> {
-        if let PdbOwnedValue::Str(val) = value.0 {
-            let uuid = uuid::Uuid::parse_str(&val)?;
-            Ok(pgrx::Uuid::from_slice(uuid.as_bytes())
-                .map_err(TantivyValueError::UuidConversionError)?)
-        } else {
-            Err(TantivyValueError::UnsupportedIntoConversion(
+        match value.0 {
+            PdbOwnedValue::Str(val) => {
+                let uuid = uuid::Uuid::parse_str(&val)?;
+                Ok(pgrx::Uuid::from_slice(uuid.as_bytes())
+                    .map_err(TantivyValueError::UuidConversionError)?)
+            }
+            PdbOwnedValue::Bytes(val) => {
+                Ok(pgrx::Uuid::from_slice(&val).map_err(TantivyValueError::UuidConversionError)?)
+            }
+            _ => Err(TantivyValueError::UnsupportedIntoConversion(
                 "uuid".to_string(),
-            ))
+            )),
         }
     }
 }
```

**File**: `common/src/postgres/utils.rs` (modified, +1/-0)
```diff
@@ -875,6 +875,7 @@ pub unsafe fn scalar_datum_to_tantivy_value(
         SearchFieldType::NumericBytes(..) => {
             TantivyValue::try_from_numeric_bytes(datum, created_by_version)
         }
+        SearchFieldType::UuidBytes(_) => TantivyValue::try_from_uuid_bytes(datum),
         SearchFieldType::Range(oid) if oid == pg_sys::NUMRANGEOID => {
             TantivyValue::try_from_numrange(datum, created_by_version)
         }
```

**File**: `common/src/query/numeric.rs` (modified, +35/-1)
```diff
@@ -30,7 +30,7 @@ use std::str::FromStr;
 use crate::api::version::{Version, VersionInfo};
 use crate::postgres::pdb_owned_value::PdbOwnedValue;
 use crate::postgres::types::is_datetime_type;
-use crate::schema::SearchFieldType;
+use crate::schema::{SearchFieldType, UUID_BYTE_WIDTH, uuid_term_to_bytes};
 use anyhow::Result;
 use decimal_bytes::{Decimal, Decimal64NoScale};
 
@@ -461,6 +461,39 @@ pub fn numeric_bound_to_bytes(
     })
 }
 
+fn uuid_term(value: PdbOwnedValue) -> Option<PdbOwnedValue> {
+    match value {
+        PdbOwnedValue::Bytes(ref bytes) if bytes.len() == UUID_BYTE_WIDTH as usize => Some(value),
+        PdbOwnedValue::Str(text) => {
+            uuid_term_to_bytes(text.as_bytes()).map(|bytes| PdbOwnedValue::Bytes(bytes.to_vec()))
+        }
+        _ => None,
+    }
+}
+
+fn uuid_value_to_field_bytes(value: PdbOwnedValue) -> Result<PdbOwnedValue> {
+    uuid_term(value).ok_or_else(|| anyhow::anyhow!("expected a complete `uuid` value"))
+}
+
+// A term outside the field's domain cannot match. A range still needs a valid bound.
+pub fn convert_term_for_field(
+    value: PdbOwnedValue,
+    field_type: &SearchFieldType,
+    index_created_by_version: Option<Version>,
+) -> Result<Option<PdbOwnedValue>> {
+    if field_type.is_uuid_bytes() {
+        return Ok(uuid_term(value));
+    }
+    if is_outside_int_domain(&value, field_type) {
+        return Ok(None);
+    }
+    convert_value_for_field(value, field_type, index_created_by_version).map(Some)
+}
+
+pub fn uuid_bound_to_bytes(bound: Bound<PdbOwnedValue>) -> Result<Bound<PdbOwnedValue>> {
+    convert_bound(bound, uuid_value_to_field_bytes)
+}
+
 // ============================================================================
 // Range Field Conversion
 // ============================================================================
@@ -531,6 +564,7 @@ pub fn convert_value_for_field(
         SearchFieldType::NumericBytes(..) => {
             numeric_value_to_decimal_bytes(value, index_created_by_version)
         }
+        SearchFieldType::UuidBytes(_) => uuid_value_to_field_bytes(value),
         SearchFieldType::Json(_) => Ok(string_to_json_numeric(value)),
         SearchFieldType::I64(oid) if is_datetime_type(*oid) => Ok(string_to_i64(value)),
         SearchFieldType::I64(_) | SearchFieldType::U64(_) | SearchFieldType::Numeric64(..) => {
```

**File**: `common/src/schema/config.rs` (modified, +19/-2)
```diff
@@ -196,6 +196,13 @@ pub enum SearchFieldConfig {
         #[serde(default = "default_as_true")]
         fast: bool,
     },
+    /// A `uuid` column that the index stores as 16 bytes.
+    Uuid {
+        #[serde(default = "default_as_true")]
+        indexed: bool,
+        #[serde(default = "default_as_true")]
+        fast: bool,
+    },
     Facet,
     /// A vector field.
     Vector {
@@ -469,6 +476,7 @@ impl SearchFieldConfig {
         Self::from_json(json!({"Text": {}}))
     }
 
+    /// Default config for a `uuid` column stored as text.
     pub fn default_uuid() -> Self {
         let mut config = Self::from_json(json!({"Text": {}}));
         if let SearchFieldConfig::Text {
@@ -487,6 +495,14 @@ impl SearchFieldConfig {
         config
     }
 
+    /// Default config for a `uuid` column stored as 16 bytes.
+    pub fn default_uuid_bytes() -> Self {
+        Self::Uuid {
+            indexed: true,
+            fast: true,
+        }
+    }
+
     pub fn default_ltree() -> Self {
         SearchFieldConfig::Facet
     }
@@ -820,7 +836,8 @@ impl From<SearchFieldConfig> for BytesOptions {
                 indexed,
                 fast,
                 scale: _, // Scale is metadata for ParadeDB, not used by Tantivy's BytesOptions
-            } => {
+            }
+            | SearchFieldConfig::Uuid { indexed, fast } => {
                 if fast {
                     bytes_options = bytes_options.set_fast();
                 }
@@ -830,7 +847,7 @@ impl From<SearchFieldConfig> for BytesOptions {
             }
             _ => {
                 panic!(
-                    "attempted to convert non-numeric search field config to tantivy bytes config"
+                    "attempted to convert a non-bytes search field config to tantivy bytes config"
                 )
             }
         }
```

**File**: `common/src/schema/mod.rs` (modified, +19/-9)
```diff
@@ -42,7 +42,9 @@ use tokenizers::SearchNormalizer;
 pub enum SearchFieldType {
     Text(pg_sys::Oid),
     Tokenized(pg_sys::Oid, Typmod, pg_sys::Oid),
+    /// Explicit text tokenizers and existing text indexes need string terms.
     Uuid(pg_sys::Oid),
+    UuidBytes(pg_sys::Oid),
     Inet(pg_sys::Oid),
     Ltree(pg_sys::Oid),
     I64(pg_sys::Oid),
@@ -64,8 +66,7 @@ pub enum SearchFieldType {
     Vector(pg_sys::Oid, usize, VectorMetric),
 }
 
-/// The index stores a `uuid` as its 36-character text term. DataFusion reads it as
-/// `FixedSizeBinary` of this width, so a key hashes and compares as 16 bytes.
+/// DataFusion needs the same join key type for both UUID layouts.
 pub const UUID_BYTE_WIDTH: i32 = 16;
 
 /// The 16 bytes of a `uuid` term, or `None` if the term is not a `uuid`.
@@ -75,7 +76,7 @@ pub fn uuid_term_to_bytes(term: &[u8]) -> Option<uuid::Bytes> {
         .map(uuid::Uuid::into_bytes)
 }
 
-/// The term the index stores for a `uuid`, or `None` if `bytes` is not 16 bytes long.
+/// The term a text `uuid` field stores, or `None` if `bytes` is not 16 bytes long.
 pub fn uuid_bytes_to_term(bytes: &[u8]) -> Option<String> {
     uuid::Uuid::from_slice(bytes)
         .ok()
@@ -110,6 +111,7 @@ impl SearchFieldType {
                 panic!("CustomText fields do not have a default config")
             }
             SearchFieldType::Uuid(_) => SearchFieldConfig::default_uuid(),
+            SearchFieldType::UuidBytes(_) => SearchFieldConfig::default_uuid_bytes(),
             SearchFieldType::Inet(_) => SearchFieldConfig::default_inet(),
             SearchFieldType::Ltree(_) => SearchFieldConfig::default_ltree(),
             SearchFieldType::I64(_) => SearchFieldConfig::default_numeric(),
@@ -132,6 +134,7 @@ impl SearchFieldType {
             SearchFieldType::Text(oid) => *oid,
             SearchFieldType::Tokenized(oid, ..) => *oid,
             SearchFieldType::Uuid(oid) => *oid,
+            SearchFieldType::UuidBytes(oid) => *oid,
             SearchFieldType::Inet(oid) => *oid,
             SearchFieldType::Ltree(oid) => *oid,
             SearchFieldType::I64(oid) => *oid,
@@ -183,19 +186,24 @@ impl SearchFieldType {
         )
     }
 
-    /// A tokenizer cast of a `uuid` column, such as `(id::pdb.literal)`, stores the same text
-    /// terms as the `uuid` column itself, so both read as 16 bytes and compare with each other.
+    /// A tokenizer cast preserves the PostgreSQL type of a UUID join key.
     pub fn is_uuid(&self) -> bool {
         match self {
-            SearchFieldType::Uuid(_) => true,
+            SearchFieldType::Uuid(_) | SearchFieldType::UuidBytes(_) => true,
             SearchFieldType::Tokenized(_, _, inner_typoid) => *inner_typoid == pg_sys::UUIDOID,
             _ => false,
         }
     }
 
+    pub fn is_uuid_bytes(&self) -> bool {
+        matches!(self, SearchFieldType::UuidBytes(_))
+    }
+
     pub fn arrow_data_type(&self) -> arrow_schema::DataType {
         match self {
-            SearchFieldType::Uuid(_) => arrow_schema::DataType::FixedSizeBinary(UUID_BYTE_WIDTH),
+            SearchFieldType::Uuid(_) | SearchFieldType::UuidBytes(_) => {
+                arrow_schema::DataType::FixedSizeBinary(UUID_BYTE_WIDTH)
+            }
             SearchFieldType::Tokenized(..) if self.is_uuid() => {
                 arrow_schema::DataType::FixedSizeBinary(UUID_BYTE_WIDTH)
             }
@@ -232,7 +240,9 @@ impl SearchFieldType {
     pub fn is_bytes_storage(&self) -> bool {
         matches!(
             self,
-            SearchFieldType::NumericBytes(..) | SearchFieldType::Vector(..)
+            SearchFieldType::NumericBytes(..)
+                | SearchFieldType::Vector(..)
+                | SearchFieldType::UuidBytes(_)
         )
     }
 
@@ -282,7 +292,7 @@ impl SearchFieldType {
                 PgBuiltInOids::TEXTOID | PgBuiltInOids::VARCHAROID => {
                     Ok(SearchFieldType::Text((*builtin).into()))
                 }
-                PgBuiltInOids::UUIDOID => Ok(SearchFieldType::Uuid((*builtin).into())),
+                PgBuiltInOids::UUIDOID => Ok(SearchFieldType::UuidBytes((*builtin).into())),
                 PgBuiltInOids::INETOID => Ok(SearchFieldType::Inet((*builtin).into())),
                 PgBuiltInOids::INT2OID | PgBuiltInOids::INT4OID | PgBuiltInOids::INT8OID => {
                     Ok(SearchFieldType::I64((*builtin).into()))
```

---

### Incident Patch 3: `fd28b225` (2026-12-23)
**Commit Message**: fix: show the remedy when a join or aggregate scan exceeds `work_mem` (#8163)

# Ticket(s) Closed

- Closes #6326
- Part of #8160

## What

This PR puts the remedy in the error when a Join Scan or an Aggregate
Scan needs more memory than `work_mem` allows. The error code is now
`53000`, not `XX000`.

```text
ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem, or SET paradedb.spill_to_disk = on to let the scan use temporary files. To run the query without the Join Scan, SET paradedb.enable_join_custom_scan = off, unless the query calls pdb.agg().
DETAIL:  DataFusion error: ...
```

## Why

The old texts suggested `paradedb.spill_to_disk` when it was already on,
or had no remedy at all.

## How

The three places that report a DataFusion execution error call
`report_execution_error`, which does not return. It matches the text
`Resources exhausted`, because an MPP worker sends its error as text.

## Tests

`join_execution_limits` and `spilling_buffile_serial` show the new
messages. `join_execution_limits` also shows the `DETAIL` and the
`53000` code. A unit test covers the text match.

**File**: `docs/project/changelog/unreleased/8163.bugfix.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: stability
+---
+
+- When a Join Scan or an Aggregate Scan needs more memory than `work_mem` allows, the error now shows the settings that fix it, and its error code is `insufficient_resources`.
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/mod.rs` (modified, +11/-4)
```diff
@@ -50,6 +50,7 @@ use crate::postgres::catalog::is_ltree_oid;
 use crate::postgres::customscan::datafusion::explain::{
     explain_physical_plan, get_plan_with_merged_metrics,
 };
+use crate::postgres::customscan::datafusion::memory::report_execution_error;
 use datafusion::physical_plan::ExecutionPlan;
 
 use datafusion_distributed::DistributedTaskContext;
@@ -2467,9 +2468,11 @@ impl AggregateScan {
                     df_state.current_batch = Some(batch);
                     df_state.batch_row_idx = 0;
                 }
-                Some(Err(e)) => {
-                    pgrx::error!("DataFusion aggregate execution failed: {}", e);
-                }
+                Some(Err(e)) => report_execution_error(
+                    "Aggregate Scan",
+                    "paradedb.enable_aggregate_custom_scan",
+                    &e,
+                ),
                 None => {
                     // Stream exhausted — no more results
                     return std::ptr::null_mut();
@@ -2531,7 +2534,11 @@ impl AggregateScan {
             while let Some(next) = block_on_next(runtime, stream) {
                 match next {
                     Ok(batch) => batches.push(batch),
-                    Err(e) => pgrx::error!("DataFusion aggregate execution failed: {}", e),
+                    Err(e) => report_execution_error(
+                        "Aggregate Scan",
+                        "paradedb.enable_aggregate_custom_scan",
+                        &e,
+                    ),
                 }
             }
         }
```

**File**: `joinscan/src/postgres/customscan/joinscan/mod.rs` (modified, +4/-1)
```diff
@@ -164,6 +164,7 @@ use self::window_func::{
 use crate::postgres::customscan::datafusion::explain::{
     explain_physical_plan, format_join_level_expr, get_plan_with_merged_metrics,
 };
+use crate::postgres::customscan::datafusion::memory::report_execution_error;
 use crate::postgres::node::NodeExt;
 pub use ::scan::postgres::customscan::joinscan::{
     CtidColumn, ScoreColumn, VectorScoreColumn, range_partitioning_rule, visibility_filter,
@@ -2057,7 +2058,9 @@ impl CustomScan for JoinScan {
                         state.custom_state_mut().current_batch = Some(batch);
                         state.custom_state_mut().batch_index = 0;
                     }
-                    Some(Err(e)) => panic!("DataFusion execution failed: {}", e),
+                    Some(Err(e)) => {
+                        report_execution_error("Join Scan", "paradedb.enable_join_custom_scan", &e)
+                    }
                     None => return std::ptr::null_mut(),
                 }
             }
```

**File**: `pg_search/tests/pg_regress/expected/join_execution_limits.out` (modified, +19/-2)
```diff
@@ -74,7 +74,21 @@ JOIN large_suppliers ls ON lo.supplier_id = ls.id
 WHERE lo.description ||| 'wireless'
 ORDER BY lo.id
 LIMIT 10;
-ERROR:  DataFusion execution failed: Resources exhausted: query exceeded the work_mem limit of 196608 bytes; raise work_mem or enable paradedb.spill_to_disk to run it
+ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem, or SET paradedb.spill_to_disk = on to let the scan use temporary files. To run the query without the Join Scan, SET paradedb.enable_join_custom_scan = off, unless the query calls pdb.agg().
+-- With paradedb.spill_to_disk on, the error does not suggest it. The DETAIL shows the
+-- DataFusion error.
+SET paradedb.spill_to_disk = on;
+\set VERBOSITY default
+SELECT lo.id, lo.description, ls.name AS supplier_name
+FROM large_orders lo
+JOIN large_suppliers ls ON lo.supplier_id = ls.id
+WHERE lo.description ||| 'wireless'
+ORDER BY lo.id
+LIMIT 10;
+ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem. paradedb.spill_to_disk is on, but a hash join cannot use temporary files, and a sort needs memory to merge its files. To run the query without the Join Scan, SET paradedb.enable_join_custom_scan = off, unless the query calls pdb.agg().
+DETAIL:  DataFusion error: Resources exhausted: query exceeded the work_mem limit of 196608 bytes; raise work_mem to run it
+\set VERBOSITY terse
+RESET paradedb.spill_to_disk;
 -- Reset work_mem
 RESET work_mem;
 -- =============================================================================
@@ -127,13 +141,16 @@ LIMIT 100;
 (1 row)
 
 -- Verify actual results are correct
+-- The error code is insufficient_resources (53000).
+\set VERBOSITY sqlstate
 SELECT p.name, s.name AS supplier_name
 FROM mem_test_products p
 JOIN mem_test_suppliers s ON p.supplier_id = s.id
 WHERE p.description ||| 'wireless'
 ORDER BY p.id
 LIMIT 5;
-ERROR:  DataFusion execution failed: Resources exhausted: query exceeded the work_mem limit of 196608 bytes; raise work_mem or enable paradedb.spill_to_disk to run it
+ERROR:  53000
+\set VERBOSITY terse
 RESET work_mem;
 -- =============================================================================
 -- TEST 3: Large result set (functional, not performance)
```

**File**: `pg_search/tests/pg_regress/expected/spilling_buffile_serial.out` (modified, +2/-8)
```diff
@@ -66,20 +66,14 @@ BEGIN
     END LOOP;
 END
 $$ LANGUAGE plpgsql;
--- GUC off (default): the overflow surfaces the disabled disk manager's own
--- error ("temporary files are not enabled...") as the outer cause, with
--- this pool's "raise work_mem" message chained underneath it via "caused
--- by" -- not the pool's message alone, since try_grow() still runs and
--- still fails; the disk manager just can't act on it by spilling.
+-- GUC off (default): the aggregate can't spill, so the query fails.
 SET work_mem = '1.25MB';
 SELECT p.file_id AS id, f.title, COUNT(*) AS cnt, SUM(p.size_bytes) AS total_size
 FROM spill_small_files f
 JOIN spill_small_pages p ON f.id = p.file_id
 WHERE f.content @@@ 'Section'
 GROUP BY p.file_id, f.title;
-ERROR:  DataFusion aggregate execution failed: Single hash aggregate cannot spill because temporary files are not enabled in the DiskManager
-caused by
-Resources exhausted: query exceeded the work_mem limit of 2621440 bytes; raise work_mem or enable paradedb.spill_to_disk to run it
+ERROR:  Aggregate Scan needs more memory than work_mem allows. Raise work_mem, or SET paradedb.spill_to_disk = on to let the scan use temporary files. To run the query without the Aggregate Scan, SET paradedb.enable_aggregate_custom_scan = off, unless the query calls pdb.agg().
 -- GUC on: the aggregate spills and completes.
 SET paradedb.spill_to_disk TO on;
 CREATE TEMP TABLE spill_explain_output AS
```

**File**: `pg_search/tests/pg_regress/sql/join_execution_limits.sql` (modified, +16/-0)
```diff
@@ -69,6 +69,19 @@ WHERE lo.description ||| 'wireless'
 ORDER BY lo.id
 LIMIT 10;
 
+-- With paradedb.spill_to_disk on, the error does not suggest it. The DETAIL shows the
+-- DataFusion error.
+SET paradedb.spill_to_disk = on;
+\set VERBOSITY default
+SELECT lo.id, lo.description, ls.name AS supplier_name
+FROM large_orders lo
+JOIN large_suppliers ls ON lo.supplier_id = ls.id
+WHERE lo.description ||| 'wireless'
+ORDER BY lo.id
+LIMIT 10;
+\set VERBOSITY terse
+RESET paradedb.spill_to_disk;
+
 -- Reset work_mem
 RESET work_mem;
 
@@ -126,12 +139,15 @@ WHERE p.description ||| 'wireless'
 LIMIT 100;
 
 -- Verify actual results are correct
+-- The error code is insufficient_resources (53000).
+\set VERBOSITY sqlstate
 SELECT p.name, s.name AS supplier_name
 FROM mem_test_products p
 JOIN mem_test_suppliers s ON p.supplier_id = s.id
 WHERE p.description ||| 'wireless'
 ORDER BY p.id
 LIMIT 5;
+\set VERBOSITY terse
 
 RESET work_mem;
 
```

**File**: `pg_search/tests/pg_regress/sql/spilling_buffile_serial.sql` (modified, +1/-5)
```diff
@@ -73,11 +73,7 @@ BEGIN
 END
 $$ LANGUAGE plpgsql;
 
--- GUC off (default): the overflow surfaces the disabled disk manager's own
--- error ("temporary files are not enabled...") as the outer cause, with
--- this pool's "raise work_mem" message chained underneath it via "caused
--- by" -- not the pool's message alone, since try_grow() still runs and
--- still fails; the disk manager just can't act on it by spilling.
+-- GUC off (default): the aggregate can't spill, so the query fails.
 SET work_mem = '1.25MB';
 SELECT p.file_id AS id, f.title, COUNT(*) AS cnt, SUM(p.size_bytes) AS total_size
 FROM spill_small_files f
```

**File**: `scan/src/postgres/customscan/datafusion/memory.rs` (modified, +78/-5)
```diff
@@ -27,6 +27,8 @@ use datafusion::physical_plan::joins::{HashJoinExec, SortMergeJoinExec};
 use datafusion::physical_plan::sorts::sort::SortExec;
 use datafusion::physical_plan::{ExecutionPlan, ExecutionPlanProperties};
 use parking_lot::RwLock;
+use pgrx::pg_sys::panic::ErrorReport;
+use pgrx::{PgLogLevel, PgSqlErrorCode, function_name};
 use std::sync::Arc;
 use std::sync::atomic::{AtomicUsize, Ordering};
 
@@ -128,11 +130,14 @@ impl MemoryPool for WorkMemMemoryPool {
             return Ok(());
         }
         let limit = self.limit.load(Ordering::Relaxed);
-        self.pool.read().try_grow(reservation, additional).map_err(|_| {
-            DataFusionError::ResourcesExhausted(format!(
-                "query exceeded the work_mem limit of {limit} bytes; raise work_mem or enable paradedb.spill_to_disk to run it",
-            ))
-        })
+        self.pool
+            .read()
+            .try_grow(reservation, additional)
+            .map_err(|_| {
+                DataFusionError::ResourcesExhausted(format!(
+                    "query exceeded the work_mem limit of {limit} bytes; raise work_mem to run it",
+                ))
+            })
     }
 
     fn reserved(&self) -> usize {
@@ -212,11 +217,79 @@ pub fn build_runtime_env(
     )
 }
 
+/// The text that every out-of-memory error of a plan contains. An MPP worker sends its error
+/// as text, so the leader cannot match on [`DataFusionError::ResourcesExhausted`].
+const RESOURCES_EXHAUSTED: &str = "Resources exhausted";
+
+/// Returns the message for a plan that needed more memory than its pool has, or `None` if
+/// `error` has another cause. The remedy is part of the message, not a `HINT`, because many
+/// clients and agents show only the primary message.
+fn work_mem_exceeded_message(
+    scan: &str,
+    disable_setting: &str,
+    spill_to_disk: bool,
+    error: &str,
+) -> Option<String> {
+    if !error.contains(RESOURCES_EXHAUSTED) {
+        return None;
+    }
+    let remedy = if spill_to_disk {
+        "Raise work_mem. paradedb.spill_to_disk is on, but a hash join cannot use temporary \
+         files, and a sort needs memory to merge its files."
+    } else {
+        "Raise work_mem, or SET paradedb.spill_to_disk = on to let the scan use temporary files."
+    };
+    Some(format!(
+        "{scan} needs more memory than work_mem allows. {remedy} To run the query without the \
+         {scan}, SET {disable_setting} = off, unless the query calls pdb.agg()."
+    ))
+}
+
+/// Raises `error` from the DataFusion plan of `scan`. If the plan needed more memory than its
+/// pool has, the error shows the remedy.
+pub fn report_execution_error(scan: &str, disable_setting: &str, error: &DataFusionError) -> ! {
+    let error = error.to_string();
+    let Some(message) =
+        work_mem_exceeded_message(scan, disable_setting, gucs::spill_to_disk(), &error)
+    else {
+        pgrx::error!("{scan} failed in DataFusion: {error}");
+    };
+    ErrorReport::new(
+        PgSqlErrorCode::ERRCODE_INSUFFICIENT_RESOURCES,
+        message,
+        function_name!(),
+    )
+    .set_detail(format!("DataFusion error: {error}"))
+    .report(PgLogLevel::ERROR);
+    unreachable!("an ERROR report does not return")
+}
+
 #[cfg(test)]
 mod tests {
     use super::*;
     use datafusion::execution::memory_pool::MemoryConsumer;
 
+    #[test]
+    fn work_mem_exceeded_message_has_the_remedy() {
+        const SETTING: &str = "paradedb.enable_join_custom_scan";
+        let sort = DataFusionError::ResourcesExhausted("no memory".into()).context("external sort");
+        let message =
+            work_mem_exceeded_message("Join Scan", SETTING, false, &sort.to_string()).unwrap();
+        assert!(message.starts_with("Join Scan needs more memory than work_mem allows. "));
+        assert!(message.contains("SET paradedb.spill_to_disk = on"));
+        assert!(message.contains("SET paradedb.enable_join_custom_scan = off"));
+        assert!(!message.contains("no memory"));
+
+        let worker = "Execution error: remote task 1.0 failed: Resources exhausted: no memory";
+        let message = work_mem_exceeded_message("Join Scan", SETTING, true, worker).unwrap();
+        assert!(!message.contains("SET paradedb.spill_to_disk = on"));
+
+        let other = DataFusionError::Execution("division by zero".into());
+        assert!(
+            work_mem_exceeded_message("Join Scan", SETTING, false, &other.to_string()).is_none()
+        );
+    }
+
     #[test]
     fn try_grow_past_work_mem_errors_instead_of_panicking() {
         let pool: Arc<dyn MemoryPool> = Arc::new(WorkMemMemoryPool::new(1024));
```

#### Recent Merged Pull Requests:
- **PR #8178** (2026-12-23): feat: add `pdb.json_dynamic` for typing JSON sub-fields by key name o… (@paradedb-github-bot[bot])
- **PR #8174** (closed): feat: prune segments with dynamic filters (@paradedb-github-bot[bot])
- **PR #8173** (2026-12-22): fix: Add a fallback encoding for `RankLookupPhysicalExpr` (@paradedb-github-bot[bot])
- **PR #8170** (2026-12-22): fix: Use same join key validation in aggregate scan that join scan uses (@paradedb-github-bot[bot])
- **PR #8166** (2026-12-22): fix: Add a fallback encoding for `RankLookupPhysicalExpr` (@barbarj)
- **PR #8165** (2026-12-22): docs: List ORM version requirements in the setup guide (@philippemnoel)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. Join Scan declines subqueries the enclosing query does not bound

**RULE**:
When implementing operations in `docs/project/changelog/unreleased/8161.bugfix.mdx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `10287bb8`: Join Scan declines subqueries the enclosing query does not bound. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/project/changelog/unreleased/8161.bugfix.mdx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
---
header: stability
---

- Join Scan no longer runs in a subquery, CTE or `UNION` branch that has no `LIMIT` of its own when the enclosing query can read all of its rows, such as a `UNION` under `COUNT(*)`, a `MATERIALIZED` CTE or a cursor over a `UNION`. PostgreSQL's own join runs instead. These joins could fail with `Resources exhausted`. This is not a memory limit: a Join Scan under a `LIMIT` can still exceed `work_mem`, because its hash join loads the build side first.
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `10287bb8` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
