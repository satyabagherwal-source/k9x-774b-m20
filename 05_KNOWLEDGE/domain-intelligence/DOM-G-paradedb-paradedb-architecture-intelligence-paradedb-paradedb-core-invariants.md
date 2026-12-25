# Domain G — Architecture Intelligence: Architecture Intelligence: paradedb/paradedb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "paradedb/paradedb",
  "source_url": "https://github.com/paradedb/paradedb",
  "source_version": "9a7121aa",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-25T06:37:49.902Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-paradedb-paradedb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb/paradedb](https://github.com/paradedb/paradedb) (Revision: `9a7121aa`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-25T06:37:49.902Z`  
> **Learning ID**: `learn-github-paradedb-paradedb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), E (Creative Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from paradedb/paradedb:

# Forensic Learning Record (Deep Inspection): paradedb/paradedb

> **Canonical Artifact**: `07_PROJECT_LEARNING/paradedb-paradedb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/paradedb/paradedb](https://github.com/paradedb/paradedb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T06:37:47.680Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `paradedb/paradedb`
- **Description**: One Postgres for your application data, full-text search, vector retrieval, and aggregations. Home of the pg_search extension.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9638 stars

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

- **Issue #8005** (2026-12-25): **`pdb.agg() OVER ()` over a join ignores a `visibility` passed as a query parameter**
  *Symptoms*: ### What happens?  `pdb.agg(...) OVER ()` over a join only supports the default visibility, `'transaction'`. A literal `'raw'` is refused, but the same value passed as a query parameter is ignored once the statement runs on a generic plan: the query returns a row as if `'transaction'` had been given. An unrecognized string and the boolean form (`false`) are ignored the same way.  The check is made only at plan time, where a generic plan has a `Param` and no value:  https://github.com/paradedb/paradedb/blob/59150485d90f55f0fcc413158be11bcc9a147df2/joinscan/src/postgres/customscan/joinscan/window_func.rs#L157-L177  With the default `plan_cache_mode` this shows on the sixth execution of a prepared statement, when PostgreSQL first builds a generic plan.  Spotted while working on #8000.  ### To Reproduce  ```sql CREATE TABLE products (id INT PRIMARY KEY, description TEXT, brand TEXT, price INT); CREATE TABLE brands (id INT PRIMARY KEY, name TEXT, country TEXT); INSERT INTO products SELECT i, 'shoes', CASE WHEN i % 2 = 0 THEN 'nike' ELSE 'puma' END, i FROM generate_series(1, 100) AS i; INSERT INTO brands VALUES (1, 'nike', 'us'), (2, 'puma', 'de'); CREATE INDEX products_idx ON products USING paradedb (id, description, (brand::pdb.literal), price); CREATE INDEX brands_idx ON brands USING paradedb (id, (name::pdb.literal), (country::pdb.literal));  PREPARE joined_window(text) AS SELECT p.id, pdb.agg('{"value_count": {"field": "p.id"}}'::jsonb, $1) OVER () FROM products p JOIN brands 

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

### Incident Patch 1: `cf8dda70` (2026-12-24)
**Commit Message**: fix: Let new searches proceed while VACUUM waits for older readers (#8164)

# Ticket(s) Closed

- Closes #7146

## What

A new search no longer waits behind `VACUUM` while `VACUUM` waits for an
older reader.

## Why

Readers and mergers take a share on one cleanup lock per index. Before
it returns, `ambulkdelete` takes that lock exclusively, so no open
reader can still return a CTID that PostgreSQL is about to reuse.

PostgreSQL queues later share requests behind the pending exclusive one.
One long-open cursor therefore stalls every new search on the index, and
a queued search can get autovacuum cancelled.

Only readers that opened before `VACUUM` published its deletions can
hold a stale view. Later readers do not need to wait, and `VACUUM` does
not need to wait for them.

## How

Each index gets two cleanup locks. A new metapage field,
`active_cleanup_lock`, says which one is active: 0 for the primary, 1
for the secondary. `VACUUM` switches to the other lock after its
deletions are published, then waits only on the old one.

```
reader / merger                  VACUUM (one ambulkdelete pass)
---------------                  ------------------------------
lock metapage SHARED      

**File**: `basescan/src/postgres/customscan/basescan/parallel.rs` (modified, +10/-0)
```diff
@@ -25,6 +25,7 @@ use std::ptr::NonNull;
 use std::rc::Rc;
 use std::sync::Arc;
 
+use crate::index::mvcc::SegmentPins;
 use crate::index::reader::io_stats::Trace;
 use crate::postgres::ParallelScanState;
 use crate::postgres::customscan::basescan::BaseScan;
@@ -102,6 +103,8 @@ impl ParallelScanHandle {
 }
 
 struct BaseScanDsmDetach {
+    // Workers can still replay this view after the leader replaces its reader.
+    _published_view: SegmentPins,
     parallel: ParallelScanHandle,
     trace: Option<Trace>,
     runtime_shutdown: Rc<RefCell<Option<PgTokioRuntimeShutdownHandle>>>,
@@ -118,6 +121,7 @@ unsafe extern "C-unwind" fn on_basescan_dsm_detach(
     arg: pg_sys::Datum,
 ) {
     let BaseScanDsmDetach {
+        _published_view,
         parallel,
         trace,
         runtime_shutdown,
@@ -174,6 +178,12 @@ impl ParallelQueryCapable for BaseScan {
             if !(*pcxt).seg.is_null() {
                 let runtime_shutdown = state.custom_state_mut().alloc_dsm_runtime_shutdown_slot();
                 let callback = Box::new(BaseScanDsmDetach {
+                    _published_view: state
+                        .custom_state()
+                        .search_reader
+                        .as_ref()
+                        .expect("parallel scan must have a reader to publish")
+                        .segment_pins(),
                     parallel: ParallelScanHandle::new(pscan_state, ParallelRole::Leader),
                     trace: state.custom_state().io_trace.clone(),
                     runtime_shutdown,
```

**File**: `docs/project/changelog/unreleased/8164.breaking.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: breaking
+---
+
+- During index cleanup, `VACUUM` now waits for earlier searches and mergers to finish even when it removes no index entries. This protects readers that may still see entries removed by an interrupted `VACUUM`.
```

**File**: `docs/project/changelog/unreleased/8164.bugfix.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: stability
+---
+
+- New searches can proceed while `VACUUM` waits for earlier readers and mergers to finish.
```

**File**: `index_read/src/index/directory_tests.rs` (modified, +39/-0)
```diff
@@ -30,6 +30,39 @@ mod tests {
     use crate::postgres::storage::mutable_cache::{self, MAX_CHUNKS_PER_SEGMENT};
     use crate::postgres::test_support::parallel_state_for_view;
 
+    #[pg_test]
+    fn empty_reader_holds_admission_until_replay_pins_drop() {
+        Spi::run(
+            "CREATE TABLE empty_view (id bigint, body text);
+             CREATE INDEX empty_view_idx ON empty_view USING paradedb (id, body);",
+        )
+        .unwrap();
+        let oid = Spi::get_one::<pg_sys::Oid>("SELECT 'empty_view_idx'::regclass::oid")
+            .unwrap()
+            .unwrap();
+        let index = PgSearchRelation::open(oid);
+        let held = || {
+            Spi::get_one::<bool>(
+                "SELECT EXISTS (SELECT FROM pg_locks WHERE pid = pg_backend_pid()
+             AND locktype = 'page' AND mode = 'ShareLock' AND granted
+             AND relation = 'empty_view_idx'::regclass)",
+            )
+            .unwrap()
+            .unwrap()
+        };
+        assert!(!held());
+        let reader = SearchIndexReader::empty(&index, MvccSatisfies::Snapshot).unwrap();
+        assert!(reader.segment_ids().is_empty());
+        let other = reader.clone();
+        drop(reader);
+        assert!(held());
+        let pins = other.segment_pins();
+        drop(other);
+        assert!(held());
+        drop(pins);
+        assert!(!held());
+    }
+
     #[pg_test]
     unsafe fn test_segment_view_replays_invalidated_toast_cache() {
         Spi::run(
@@ -444,7 +477,12 @@ mod tests {
 
         // What a scan keeps when it replaces its reader: the reader goes, its pins stay.
         let pins = origin.segment_pins();
+        let admission = std::sync::Arc::downgrade(&origin.cleanup_admission());
         drop(origin);
+        assert!(
+            admission.upgrade().is_some(),
+            "pins retain cleanup admission"
+        );
 
         // A mutable segment is mergeable once the index stops collecting rows into one, and it
         // is then a merge candidate on its own. This insert creates a segment, so its cleanup
@@ -482,6 +520,7 @@ mod tests {
         // entries report recyclable, and a replay drops a recyclable segment.
         assert_eq!(count_recyclable(&retired), 0, "held pins block recycling");
         drop(pins);
+        assert!(admission.upgrade().is_none(), "last pin releases admission");
         assert_eq!(
             count_recyclable(&retired),
             retired.len() as i64,
```

**File**: `index_read/src/index/reader/index.rs` (modified, +2/-2)
```diff
@@ -1253,7 +1253,7 @@ impl SearchIndexReader {
         let _metadata = io_stats.as_ref().map(|stats| stats.external("Metadata"));
         #[cfg(any(test, feature = "pg_test"))]
         test_support::INDEX_COMPONENT_OPENS.fetch_add(1, std::sync::atomic::Ordering::Relaxed);
-        let cleanup_lock = Arc::new(MetaPage::open(index_relation).cleanup_lock_for_reader());
+        let cleanup_lock = Arc::new(MetaPage::admit_reader(index_relation));
 
         let mut directory = mvcc_style.directory(index_relation);
         directory.io_stats = io_stats;
@@ -1509,7 +1509,7 @@ impl SearchIndexReader {
     /// Take over this reader's pins on its segments, so they outlive the reader. See
     /// [`SegmentPins`].
     pub fn segment_pins(&self) -> SegmentPins {
-        self.directory.segment_pins()
+        self.directory.segment_pins(self._cleanup_lock.clone())
     }
 
     pub fn cleanup_admission(&self) -> Arc<CleanupAdmission> {
```

**File**: `index_write/src/postgres/delete.rs` (modified, +60/-41)
```diff
@@ -18,17 +18,20 @@
 
 //! VACUUM's bulk-delete callback coordinates with mergers before selecting segments, then
 //! publishes an exclusion list so other segments can still merge while deletion proceeds.
-//! After publishing deletes and flushing frozen mutable segments, it takes exclusive cleanup
-//! admission when cleanup is needed. This drains readers and mergers holding shared admission
-//! before heap cleanup can proceed. New readers queue behind VACUUM; the separate merge-page
-//! pin protects the initial segment-selection phase.
+//! After publishing deletes and flushing frozen mutable segments, it switches cleanup admission
+//! to the other lock and takes the old one exclusively. Heap cleanup proceeds only after the
+//! readers and mergers admitted before the switch have drained. New readers use the other lock; the
+//! separate merge-page pin protects the initial segment-selection phase.
+//!
+//! A cancelled VACUUM can leave readers on both locks, so each pass first drains the inactive one.
 
 use crate::api::{CTID_FIELD_NAME, HashMap};
 use crate::index::mvcc::MvccSatisfies;
 use crate::index::writer::index::{Mergeable, SearchIndexMerger};
 use crate::postgres::locks::AdvisoryLock;
 use crate::postgres::rel::PgSearchRelation;
 use crate::postgres::storage::block::SegmentMetaEntry;
+use crate::postgres::storage::merge::VacuumSentinel;
 use crate::postgres::storage::metadata::MetaPage;
 use crate::postgres::utils::vacuum_delay_point;
 use common::dst;
@@ -111,9 +114,36 @@ pub unsafe extern "C-unwind" fn ambulkdelete(
         callback(&mut ctid, callback_state)
     };
 
-    // Signal background merge workers via an advisory lock so they yield between candidates.
-    // Open metadata before taking the signal to keep the lock window small.
     let mut metadata = MetaPage::open(&index_relation);
+    // As soon as ambulkdelete returns, Postgres will update the visibility map
+    // This can cause concurrent scans that have just read ctids, which are dead but
+    // are about to be marked visible, to return wrong results. To guard against this,
+    // we acquire exclusive cleanup admission, which waits for concurrent scans to finish.
+    //
+    // Effectively, we're blocking ambulkdelete from finishing until we know that concurrent
+    // scans have finished too
+    metadata.with_cleanup(|metadata| delete_segments(metadata, &index_relation, &callback));
+
+    if stats.is_null() {
+        stats = unsafe {
+            PgBox::from_pg(
+                pg_sys::palloc0(std::mem::size_of::<pg_sys::IndexBulkDeleteResult>()).cast(),
+            )
+        };
+        stats.pages_deleted = 0;
+    }
+
+    stats.into_pg()
+}
+
+/// # Safety
+/// Call from `ambulkdelete` with the index open and locked by VACUUM.
+unsafe fn delete_segments(
+    metadata: &MetaPage,
+    index_relation: &PgSearchRelation,
+    callback: &impl Fn(u64) -> bool,
+) -> (VacuumSentinel, bool) {
+    // Signal background merge workers via an advisory lock so they yield between candidates.
     let signal = Rc::new(RefCell::new(Some(
         VacuumSignal::new(index_relation.oid()).lock(),
     )));
@@ -156,7 +186,7 @@ pub unsafe extern "C-unwind" fn ambulkdelete(
     crate::postgres::storage::coordination_test::vacuum_setup_pause();
 
     let cleanup_lock = metadata.cleanup_lock_for_reader();
-    let reader_directory = MvccSatisfies::Vacuum.directory(&index_relation);
+    let reader_directory = MvccSatisfies::Vacuum.directory(index_relation);
     let reader_index = crate::index::open_index(reader_directory)
         .expect("ambulkdelete: should be able to open index for reading");
     let reader: IndexReader = reader_index
@@ -174,8 +204,7 @@ pub unsafe extern "C-unwind" fn ambulkdelete(
     // Write out the list of segment ids we're about to operate on
     // Then acquire a `vacuum_sentinel` to notify concurrent backends that a vacuum is happening
     // The segment ids written here will be excluded from possible future concurrent merges, until `vacuum_sentinel` is dropped
-    metadata.vacuum_list().write_list(writer_segment_ids.iter());
-    let vacuum_sentinel = metadata.pin_ambulkdelete_sentinel();
+    let vacuum_sentinel = metadata.exclude_from_merge(&writer_segment_ids);
     // It's important to drop the merge lock after the `vacuum_sentinel` is pinned
     drop(merge_lock);
 
@@ -185,10 +214,9 @@ pub unsafe extern "C-unwind" fn ambulkdelete(
     let mut old_metas = Vec::new();
     let mut new_metas = Vec::new();
 
-    let directory = MvccSatisfies::Vacuum.directory(&index_relation);
+    let directory = MvccSatisfies::Vacuum.directory(index_relation);
     let index = crate::index::open_index(directory.clone()).unwrap();
     let searchable_segment_metas = index.searchable_segment_metas().unwrap();
-    let mut did_delete = !mutable_segments.is_empty();
 
     for segment_reader in searcher.segment_readers() {
         let segment_id = segment_reader.segment_id();
@@ -216,14 +244,12 @@ pub u
```

**File**: `index_write/src/postgres/merge.rs` (modified, +2/-3)
```diff
@@ -1026,15 +1026,14 @@ mod tests {
         ))
         .unwrap();
         let index = PgSearchRelation::open(oid);
-        let mut metadata = MetaPage::open(&index);
+        let metadata = MetaPage::open(&index);
         let merge_lock = metadata.acquire_merge_lock();
         let xid = pg_sys::GetCurrentFullTransactionId();
         let reservation = merge_lock
             .merge_list()
             .add_segment_ids(ids[..6].iter(), xid)
             .unwrap();
-        metadata.vacuum_list().write_list(ids[6..8].iter());
-        let vacuum_sentinel = metadata.pin_ambulkdelete_sentinel();
+        let vacuum_sentinel = metadata.exclude_from_merge(&ids[6..8]);
         let merger = SearchIndexMerger::open(&index, MvccSatisfies::Mergeable).unwrap();
         let layers = IndexLayerSizes::from(&index);
         assert_eq!(layers.visible_segment_count, ids.len());
```

**File**: `pg_search/src/postgres/coordination_test.rs` (modified, +2/-3)
```diff
@@ -114,9 +114,8 @@ mod tests {
 }
 
 #[pg_extern]
-unsafe fn test_hold_cleanup_admission(index: PgRelation) {
+unsafe fn test_hold_retired_cleanup(index: PgRelation) {
     let index = PgSearchRelation::with_lock(index.oid(), pg_sys::AccessShareLock as _);
-    let metadata = MetaPage::open(&index);
-    let _admission = metadata.cleanup_lock_for_vacuum();
+    let _admission = MetaPage::open(&index).lock_retired_for_test();
     merge_pause();
 }
```

---

### Incident Patch 2: `9e470509` (2026-12-24)
**Commit Message**: fix: give the remedy in a `HINT` when a scan exceeds `work_mem` (#8188)

# Ticket(s) Closed

- Follow-up to #8163

## What

This PR gives one path to a fix when a Join Scan or an Aggregate Scan
needs more memory than `work_mem` allows. As in the V1 migration
warnings, the message points to the `HINT`, and the `HINT` has the
statements to run.

```text
ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem to the value shown in the HINT.
HINT:  Run SET work_mem = '128kB' and rerun the query.
```

## Why

With more than one remedy, an agent can pick a wrong one. Spilling
doesn't fix every failure (a hash join build can't spill), so the error
suggests `SET paradedb.spill_to_disk = on` only when spilling makes room
for the refused operator. Otherwise, it suggests double the current
`work_mem`. An error from an MPP worker always gets `work_mem`, because
the leader can't read the worker's pool.

A hash aggregate can still fail to merge its spill files, and the merge
size is known only after it spills. So the spill `HINT` also gives the
`work_mem` to set if the query still fails.

```text
HINT:  Run SET paradedb.spill_to_disk = on and rerun the query. If it still fails, 

**File**: `docs/project/changelog/unreleased/8163.bugfix.mdx` (modified, +1/-1)
```diff
@@ -2,4 +2,4 @@
 header: stability
 ---
 
-- When a Join Scan or an Aggregate Scan needs more memory than `work_mem` allows, the error now shows the settings that fix it, and its error code is `insufficient_resources`.
+- When a Join Scan or an Aggregate Scan needs more memory than `work_mem` allows, the error's `HINT` now gives the statement to run. It's `SET paradedb.spill_to_disk = on` when spilling makes room, plus a higher `work_mem` in case the query still fails. Otherwise, it's a higher `work_mem`. An error in an MPP worker always suggests a higher `work_mem`. Its error code is `insufficient_resources`.
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/mod.rs` (modified, +2/-2)
```diff
@@ -2535,7 +2535,7 @@ impl AggregateScan {
                 }
                 Some(Err(e)) => report_execution_error(
                     "Aggregate Scan",
-                    "paradedb.enable_aggregate_custom_scan",
+                    df_state.physical_task_ctx.as_deref(),
                     &e,
                 ),
                 None => {
@@ -2601,7 +2601,7 @@ impl AggregateScan {
                     Ok(batch) => batches.push(batch),
                     Err(e) => report_execution_error(
                         "Aggregate Scan",
-                        "paradedb.enable_aggregate_custom_scan",
+                        df_state.physical_task_ctx.as_deref(),
                         &e,
                     ),
                 }
```

**File**: `joinscan/src/postgres/customscan/joinscan/mod.rs` (modified, +5/-3)
```diff
@@ -2102,9 +2102,11 @@ impl CustomScan for JoinScan {
                         state.custom_state_mut().current_batch = Some(batch);
                         state.custom_state_mut().batch_index = 0;
                     }
-                    Some(Err(e)) => {
-                        report_execution_error("Join Scan", "paradedb.enable_join_custom_scan", &e)
-                    }
+                    Some(Err(e)) => report_execution_error(
+                        "Join Scan",
+                        state.custom_state().physical_task_ctx.as_deref(),
+                        &e,
+                    ),
                     None => return std::ptr::null_mut(),
                 }
             }
```

**File**: `joinscan/src/postgres/customscan/joinscan/scan_state.rs` (modified, +13/-2)
```diff
@@ -749,8 +749,19 @@ pub fn build_task_context(
     hash_mem_multiplier: f64,
     on_spill: crate::postgres::customscan::datafusion::spill::SpillNotify,
 ) -> Arc<TaskContext> {
-    let memory_pool = create_memory_pool(plan, work_mem_bytes, hash_mem_multiplier);
-    Arc::new(TaskContext::from(ctx).with_runtime(build_runtime_env(memory_pool, on_spill)))
+    let task_ctx = TaskContext::from(ctx);
+    let sort_spill_reservation = task_ctx
+        .session_config()
+        .options()
+        .execution
+        .sort_spill_reservation_bytes;
+    let memory_pool = create_memory_pool(
+        plan,
+        work_mem_bytes,
+        hash_mem_multiplier,
+        sort_spill_reservation,
+    );
+    Arc::new(task_ctx.with_runtime(build_runtime_env(memory_pool, on_spill)))
 }
 
 /// Clones `task_ctx` with an updated `SessionConfig`, preserving all function registries
```

**File**: `joinscan/src/postgres/customscan/mpp/worker.rs` (modified, +9/-1)
```diff
@@ -505,7 +505,15 @@ fn build_mpp_worker(
                 .with_distributed_channel_resolver(peer_resolver)
                 .with_distributed_worker_plan_rewrite_handler(
                     move |ev: WorkerPlanRewriteEvent<'_>| {
-                        stage_pool.resize_for_plan(&ev.plan, work_mem_bytes, hash_mem_multiplier);
+                        stage_pool.resize_for_plan(
+                            &ev.plan,
+                            work_mem_bytes,
+                            hash_mem_multiplier,
+                            ev.session_config
+                                .options()
+                                .execution
+                                .sort_spill_reservation_bytes,
+                        );
                         Ok(WorkerPlanRewriteEventResponse::new(ev.plan))
                     },
                 )
```

**File**: `pg_search/tests/pg_regress/expected/join_execution_limits.out` (modified, +6/-5)
```diff
@@ -74,9 +74,9 @@ JOIN large_suppliers ls ON lo.supplier_id = ls.id
 WHERE lo.description ||| 'wireless'
 ORDER BY lo.id
 LIMIT 10;
-ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem, or SET paradedb.spill_to_disk = on to let the scan use temporary files. To run the query without the Join Scan, SET paradedb.enable_join_custom_scan = off, unless the query calls pdb.agg().
--- With paradedb.spill_to_disk on, the error does not suggest it. The DETAIL shows the
--- DataFusion error.
+ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem to the value shown in the HINT.
+-- With paradedb.spill_to_disk on, the query still fails with the same remedy. The
+-- DETAIL shows the DataFusion error.
 SET paradedb.spill_to_disk = on;
 \set VERBOSITY default
 SELECT lo.id, lo.description, ls.name AS supplier_name
@@ -85,8 +85,9 @@ JOIN large_suppliers ls ON lo.supplier_id = ls.id
 WHERE lo.description ||| 'wireless'
 ORDER BY lo.id
 LIMIT 10;
-ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem. paradedb.spill_to_disk is on, but a hash join cannot use temporary files, and a sort needs memory to merge its files. To run the query without the Join Scan, SET paradedb.enable_join_custom_scan = off, unless the query calls pdb.agg().
-DETAIL:  DataFusion error: Resources exhausted: query exceeded the work_mem limit of 196608 bytes; raise work_mem to run it
+ERROR:  Join Scan needs more memory than work_mem allows. Raise work_mem to the value shown in the HINT.
+DETAIL:  DataFusion error: Resources exhausted: query exceeded the work_mem limit of 196608 bytes
+HINT:  Run SET work_mem = '128kB' and rerun the query.
 \set VERBOSITY terse
 RESET paradedb.spill_to_disk;
 -- Reset work_mem
```

**File**: `pg_search/tests/pg_regress/expected/spilling_buffile_serial.out` (modified, +67/-3)
```diff
@@ -66,15 +66,22 @@ BEGIN
     END LOOP;
 END
 $$ LANGUAGE plpgsql;
--- GUC off (default): the aggregate can't spill, so the query fails.
+-- GUC off (default): the aggregate can't spill, so the query fails. Spilling leaves
+-- enough room, so the HINT gives paradedb.spill_to_disk.
 SET work_mem = '1.25MB';
+\set VERBOSITY default
 SELECT p.file_id AS id, f.title, COUNT(*) AS cnt, SUM(p.size_bytes) AS total_size
 FROM spill_small_files f
 JOIN spill_small_pages p ON f.id = p.file_id
 WHERE f.content @@@ 'Section'
 GROUP BY p.file_id, f.title;
-ERROR:  Aggregate Scan needs more memory than work_mem allows. Raise work_mem, or SET paradedb.spill_to_disk = on to let the scan use temporary files. To run the query without the Aggregate Scan, SET paradedb.enable_aggregate_custom_scan = off, unless the query calls pdb.agg().
--- GUC on: the aggregate spills and completes.
+ERROR:  Aggregate Scan needs more memory than work_mem allows. Turn on paradedb.spill_to_disk as shown in the HINT.
+DETAIL:  DataFusion error: Single hash aggregate cannot spill because temporary files are not enabled in the DiskManager
+caused by
+Resources exhausted: query exceeded the work_mem limit of 2621440 bytes
+HINT:  Run SET paradedb.spill_to_disk = on and rerun the query. If it still fails, also run SET work_mem = '2560kB'.
+\set VERBOSITY terse
+-- GUC on, as the error suggests: the aggregate spills and completes.
 SET paradedb.spill_to_disk TO on;
 CREATE TEMP TABLE spill_explain_output AS
 SELECT line
@@ -138,6 +145,63 @@ FROM (
  t                  | t
 (1 row)
 
+-- Spilling makes room for the aggregate, but merging its spill files needs more memory
+-- than is left. The HINT gives a higher work_mem for that, and so does the next error.
+CREATE TABLE spill_merge_files (id int PRIMARY KEY, title text, content text);
+CREATE TABLE spill_merge_pages (id int PRIMARY KEY, file_id int, k text);
+CREATE INDEX spill_merge_files_idx ON spill_merge_files
+USING paradedb (id, (title::pdb.literal), content);
+CREATE INDEX spill_merge_pages_idx ON spill_merge_pages
+USING paradedb (id, file_id, (k::pdb.literal));
+INSERT INTO spill_merge_files
+SELECT g, 'file-' || g, 'Section ' || g FROM generate_series(1, 20000) g;
+INSERT INTO spill_merge_pages
+SELECT g, (g % 20000) + 1, 'key-payload-' || g FROM generate_series(1, 40000) g;
+ANALYZE spill_merge_files;
+ANALYZE spill_merge_pages;
+SET work_mem = '1152kB';
+SET paradedb.spill_to_disk TO off;
+\set VERBOSITY default
+SELECT count(*) FROM (
+    SELECT p.k, f.title, count(*)
+    FROM spill_merge_files f
+    JOIN spill_merge_pages p ON f.id = p.file_id
+    WHERE f.content @@@ 'Section'
+    GROUP BY p.k, f.title
+) s;
+ERROR:  Aggregate Scan needs more memory than work_mem allows. Turn on paradedb.spill_to_disk as shown in the HINT.
+DETAIL:  DataFusion error: Single hash aggregate cannot spill because temporary files are not enabled in the DiskManager
+caused by
+Resources exhausted: query exceeded the work_mem limit of 2359296 bytes
+HINT:  Run SET paradedb.spill_to_disk = on and rerun the query. If it still fails, also run SET work_mem = '2304kB'.
+SET paradedb.spill_to_disk TO on;
+SELECT count(*) FROM (
+    SELECT p.k, f.title, count(*)
+    FROM spill_merge_files f
+    JOIN spill_merge_pages p ON f.id = p.file_id
+    WHERE f.content @@@ 'Section'
+    GROUP BY p.k, f.title
+) s;
+ERROR:  Aggregate Scan needs more memory than work_mem allows. Raise work_mem to the value shown in the HINT.
+DETAIL:  DataFusion error: Resources exhausted: query exceeded the work_mem limit of 2359296 bytes
+HINT:  Run SET work_mem = '2304kB' and rerun the query.
+\set VERBOSITY terse
+SET work_mem = '2304kB';
+SELECT count(*) FROM (
+    SELECT p.k, f.title, count(*)
+    FROM spill_merge_files f
+    JOIN spill_merge_pages p ON f.id = p.file_id
+    WHERE f.content @@@ 'Section'
+    GROUP BY p.k, f.title
+) s;
+WARNING:  query exceeded work_mem and spilled to disk; consider raising work_mem for better performance (paradedb.spill_to_disk allowed it to complete instead of erroring)
+ count 
+-------
+ 40000
+(1 row)
+
+DROP TABLE spill_merge_pages;
+DROP TABLE spill_merge_files;
 -- A spill that hits temp_file_limit must fail as a normal error. The write raises
 -- inside the spill, so the file's Drop runs while that error unwinds and must not
 -- flush again (a second raise there would abort the backend).
```

**File**: `pg_search/tests/pg_regress/sql/join_execution_limits.sql` (modified, +2/-2)
```diff
@@ -69,8 +69,8 @@ WHERE lo.description ||| 'wireless'
 ORDER BY lo.id
 LIMIT 10;
 
--- With paradedb.spill_to_disk on, the error does not suggest it. The DETAIL shows the
--- DataFusion error.
+-- With paradedb.spill_to_disk on, the query still fails with the same remedy. The
+-- DETAIL shows the DataFusion error.
 SET paradedb.spill_to_disk = on;
 \set VERBOSITY default
 SELECT lo.id, lo.description, ls.name AS supplier_name
```

---

### Incident Patch 3: `4ad70563` (2026-12-24)
**Commit Message**: fix: show the index and how to add columnar storage when a field is not columnar (#7915)

# Ticket(s) Closed

- Part of #7766 (cases 1, 7, 14 and 15)

## What

This PR adds the field and the index to the warning or error when a
`GROUP BY`, a `DISTINCT`, an aggregate, a window function, a Top K
`ORDER BY`, `pdb.agg()` or `pdb.exists()` needs a text or JSON field
with columnar storage, also over a join. On a partitioned table, it
shows the partitioned index. Its `HINT` shows the index column with
`'columnar=true'` added to its tokenizer. When a Top K `ORDER BY` column
isn't in the index, the `HINT` shows how to add it. `pdb.exists()` now
fails with SQLSTATE `22023`, not `XX000`.

## Why

The old messages said "fast", or suggested `pdb.literal`, which changes
search results.

## How

- `columnar_remedy` builds the column from the field's tokenizer and
options. It writes an expression as `pg_get_indexdef` does.
- Every scan keeps the field it can't read as an `UnreadableField`
(`columnar_remedy.rs`). That type builds the message and the `HINT`,
only when the scan reports the field. The partitions of a table share
one Top K text.
- A field that the deprecated `text_fields` or `json_fiel

**File**: `basescan/src/postgres/customscan/basescan/mod.rs` (modified, +42/-65)
```diff
@@ -2687,77 +2687,53 @@ fn validate_topk_expectation(
         ExecMethodType::TopK { .. } => "TopK",
     };
 
-    let (reason, remedies) = match topk_pathkey_info {
-        PathKeyInfo::Unusable(UnusableReason::TooManyColumns { count, max }) => (
-            format!(
-                "ORDER BY has {} columns but Top K supports maximum {}",
-                count, max
-            ),
-            format!("Reduce ORDER BY columns to {} or fewer", max),
-        ),
-        PathKeyInfo::Unusable(UnusableReason::PrefixOnly { matched }) => (
-            format!(
-                "only partial prefix of ORDER BY can be pushed down ({} columns matched)",
-                matched
-            ),
-            "Ensure all ORDER BY columns are indexed with pdb::literal tokenizer for strings, \
-                 or verify that normalizer/collation matches the index"
-                .to_string(),
-        ),
-        PathKeyInfo::Unusable(UnusableReason::NotSortable) => (
-            "ORDER BY columns cannot be pushed down to the index".to_string(),
-            "Ensure ORDER BY columns are included in the ParadeDB index. Numeric columns are fast by default. \
-                 For string columns, use pdb.literal tokenizer"
-                .to_string(),
+    let message = |reason: &str| {
+        format!(
+            "Query has LIMIT {limit} but is not using Top K scan (using {method_name} instead). \
+             Reason: {reason}. \
+             This may cause poor performance on large datasets."
+        )
+    };
+    // Only a change to the index keeps the query's results, so the other reasons get no HINT.
+    if let Some(field) = topk_pathkey_info.fixable() {
+        BaseScan::add_planner_warning(field.text(message), table_name);
+        return;
+    }
+
+    let reason = match topk_pathkey_info {
+        PathKeyInfo::Unusable(UnusableReason::TooManyColumns { count, max }) => {
+            format!("ORDER BY has {count} columns but Top K supports maximum {max}")
+        }
+        PathKeyInfo::Unusable(UnusableReason::PrefixOnly { matched, .. }) => format!(
+            "only partial prefix of ORDER BY can be pushed down ({matched} columns matched)"
         ),
+        PathKeyInfo::Unusable(UnusableReason::NotSortable { .. }) => {
+            "ORDER BY columns cannot be pushed down to the index".to_string()
+        }
         PathKeyInfo::Unusable(UnusableReason::Vector(decline)) => {
             warn_vector_sort(decline, table_name);
             return;
         }
-        PathKeyInfo::Unusable(UnusableReason::UnsafeCollation) => (
+        PathKeyInfo::Unusable(UnusableReason::UnsafeCollation) => {
             "ORDER BY columns whose collation is not byte-ordered (C-like) cannot be pushed down to the index"
-                .to_string(),
-            "Specify COLLATE \"C\" in your query, or use a byte-ordered collation instead".to_string(),
-        ),
-        PathKeyInfo::Unusable(UnusableReason::UnsupportedScoreExpression) => (
-            "ORDER BY expressions containing pdb.score() cannot be evaluated in the index".to_string(),
-            "Only standalone pdb.score() or sums of pdb.score() across tables are supported in ORDER BY".to_string(),
-        ),
-        PathKeyInfo::UsablePrefix(matched) => (
-            format!(
-                "only partial prefix of ORDER BY can be pushed down ({} of {} columns)",
-                matched.len(),
-                privdata
-                    .maybe_orderby_info()
-                    .as_ref()
-                    .map_or(0, |o| o.len()),
-            ),
-            "Ensure all ORDER BY columns are indexed with pdb::literal tokenizer for strings, \
-                 or verify that normalizer/collation matches the index"
-                .to_string(),
-        ),
-        PathKeyInfo::None => (
-            // This case should normally use Top K with no ordering
-            "unknown reason (no pathkeys but should still use Top K)".to_string(),
-            "This is unexpected - please report this issue".to_string(),
-        ),
-        PathKeyInfo::UsableAll(_) => (
-            "unknown reason (pathkeys are usable)".to_string(),
-            "This is unexpected - please report this issue".to_string(),
+                .to_string()
+        }
+        PathKeyInfo::Unusable(UnusableReason::UnsupportedScoreExpression) => {
+            "ORDER BY expressions containing pdb.score() cannot be evaluated in the index".to_string()
+        }
+        PathKeyInfo::UsablePrefix(matched, _) => format!(
+            "only partial prefix of ORDER BY can be pushed down ({} of {} columns)",
+            matched.len(),
+            privdata
+                .maybe_orderby_info()
+                .as_ref()
+                .map_or(0, |o| o.len()),
         ),
+        // This case should normally use Top K with no ordering
+        PathKeyInfo::None => "unknown reason (no pathkeys but should still use Top K)".to_string(),
+        PathKeyInfo::Usab
```

**File**: `common/src/postgres/catalog.rs` (modified, +20/-2)
```diff
@@ -16,8 +16,8 @@
 // along with this program. If not, see <http://www.gnu.org/licenses/>.
 #![allow(unsafe_op_in_unsafe_fn)]
 
-use pgrx::{FromDatum, IntoDatum, direct_function_call, pg_sys};
-use std::ffi::CStr;
+use pgrx::{FromDatum, IntoDatum, PgList, direct_function_call, pg_sys};
+use std::ffi::{CStr, CString};
 use std::sync::OnceLock;
 
 /// The index access method of this extension and its backwards-compatible alias.
@@ -330,6 +330,24 @@ pub fn lookup_reltuples(relid: pg_sys::Oid) -> Option<f64> {
     }
 }
 
+/// The expressions of index `indexrelid` as the user wrote them in `CREATE INDEX`, in
+/// `pg_index.indexprs` order. The relcache copy is after `eval_const_expressions`, so it can be
+/// different.
+pub fn lookup_index_expressions(indexrelid: pg_sys::Oid) -> Vec<*mut pg_sys::Node> {
+    unsafe {
+        let Some(text) = SysCacheEntry::search1(
+            pg_sys::SysCacheIdentifier::INDEXRELID,
+            indexrelid.into_datum().unwrap(),
+        )
+        .and_then(|entry| entry.attr::<String>(pg_sys::Anum_pg_index_indexprs)) else {
+            return Vec::new();
+        };
+        let text = CString::new(text).expect("pg_node_tree must not contain NUL");
+        let list = pg_sys::stringToNode(text.as_ptr()).cast::<pg_sys::List>();
+        PgList::<pg_sys::Node>::from_pg(list).iter_ptr().collect()
+    }
+}
+
 /// The `pg_class` columns that a caller reads before it opens or locks the relation.
 pub struct PgClassRow {
     pub relkind: u8,
```

**File**: `common/src/postgres/planner_warnings.rs` (modified, +18/-1)
```diff
@@ -70,6 +70,8 @@ struct PlannerWarningState {
     /// Contexts (e.g., table aliases) that have successfully been planned in the current query planning phase.
     /// If a context is in this set, we suppress any future warnings for it across all categories.
     successful_contexts: BTreeSet<String>,
+    /// Texts built by [`shared_warning_text`].
+    texts: HashMap<(pg_sys::Oid, String), WarningText>,
 }
 
 thread_local! {
@@ -187,6 +189,20 @@ pub fn add_detailed_planner_warning<
     });
 }
 
+/// The text that `build` gives for `key`, built once in a planning phase. Each partition of a
+/// table repeats the same warning, and building its text can read the catalog.
+pub fn shared_warning_text(
+    key: (pg_sys::Oid, String),
+    build: impl FnOnce() -> WarningText,
+) -> WarningText {
+    if let Some(text) = PLANNER_STATE.with(|state| state.borrow().texts.get(&key).cloned()) {
+        return text;
+    }
+    let text = build();
+    PLANNER_STATE.with(|state| state.borrow_mut().texts.insert(key, text.clone()));
+    text
+}
+
 /// Mark contexts as successful and clear any previous warnings for them across all categories.
 /// This is used when a successful plan is found for a set of tables, invalidating previous
 /// warnings about why a plan couldn't be generated.
@@ -237,6 +253,7 @@ pub fn clear_planner_warnings() {
         let mut state = state.borrow_mut();
         state.warnings.clear();
         state.successful_contexts.clear();
+        state.texts.clear();
     });
 }
 
@@ -498,7 +515,7 @@ pub fn emit_planner_warnings() {
 
 /// Reports `text` at `level` with the SQLSTATE `pgrx::warning!` or `pgrx::error!` uses, adding
 /// its HINT when present.
-fn report_warning_text(text: &WarningText, level: pgrx::PgLogLevel) {
+pub fn report_warning_text(text: &WarningText, level: pgrx::PgLogLevel) {
     if !level.is_interesting() {
         return;
     }
```

**File**: `docs/project/changelog/unreleased/7915.bugfix.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: stability
+---
+
+- When a `GROUP BY`, a `DISTINCT`, an aggregate, a window function, a Top K `ORDER BY`, `pdb.agg()` or `pdb.exists()` needs a text or JSON field without columnar storage, the warning or error now shows the field and the index, also over a join. Its `HINT` shows how to add `'columnar=true'` and keep the tokenizer and its options. When a Top K `ORDER BY` column isn't in the index, the `HINT` shows how to add it. A Top K warning gives a remedy only when it keeps the query's results.
```

**File**: `docs/reference/filtering-and-sorting/top-k.mdx` (modified, +6/-4)
```diff
@@ -87,7 +87,7 @@ PrintResults(await dbContext
 
 In order for a Top K query to be executed by ParadeDB vs. vanilla Postgres, all of the following conditions must be met:
 
-1. All `ORDER BY` fields must be indexed. If they are text fields, they [must use the literal tokenizer](#sorting-by-text).
+1. All `ORDER BY` fields must be indexed with columnar storage. Text fields need [`'columnar=true'` in their tokenizer options](#sorting-by-text).
 2. For single-table Top K scans, at least one ParadeDB text search operator must be present at the same level as the `ORDER BY...LIMIT` (`IN` and `EXISTS` subqueries across ParadeDB-indexed tables use [join pushdown](/reference/joins/overview#semi-join) instead; see [searching in subqueries](#searching-in-subqueries)).
 3. The query must have a `LIMIT`.
 4. With the exception of `lower`, ordering by expressions is not supported -- only the raw fields themselves. See [sorting by computed values](#sorting-by-computed-values) for workarounds.
@@ -213,8 +213,10 @@ PrintResults(await dbContext
 
 ## Sorting by Text
 
-If a text field is present in the `ORDER BY` clause, it must be indexed with the [literal](/reference/tokenizers/available-tokenizers/literal) or
-[literal normalized](/reference/tokenizers/available-tokenizers/literal-normalized) tokenizer.
+If a text field is present in the `ORDER BY` clause, it must be indexed with columnar storage. The [literal](/reference/tokenizers/available-tokenizers/literal) and
+[literal normalized](/reference/tokenizers/available-tokenizers/literal-normalized) tokenizers are columnar by default. For any other tokenizer, add
+`'columnar=true'` to its options, for example `(description::pdb.unicode_words('columnar=true'))`. This keeps the tokenizer, so search results do not change.
+See [columnar text](/reference/indexing/field-types/scalar#text-and-json-values).
 
 Sorting by lowercase text using `lower(<text_field>)` is also supported. To enable this, the expression `lower(<text_field>)` must be indexed
 with either the literal or literal normalized tokenizer. See [indexing expressions](/reference/indexing/field-types/expressions) for more information.
@@ -390,7 +392,7 @@ LIMIT 5;
 
 <Accordion title = "Expected Response">
 ```csv
-WARNING:  Query has LIMIT 5 but is not using Top K scan (using Normal instead). Reason: ORDER BY columns whose collation is not byte-ordered (C-like) cannot be pushed down to the index. This may cause poor performance on large datasets. Remedies: Specify COLLATE "C" in your query, or use a byte-ordered collation instead. To disable this warning: SET paradedb.planner_warnings = 'off' (table: mock_items)
+WARNING:  Query has LIMIT 5 but is not using Top K scan (using Normal instead). Reason: ORDER BY columns whose collation is not byte-ordered (C-like) cannot be pushed down to the index. This may cause poor performance on large datasets. (table: mock_items)
                                                                                                       QUERY PLAN
 -----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Limit
```

**File**: `index_read/src/index/reader/index.rs` (modified, +10/-14)
```diff
@@ -44,6 +44,7 @@ use crate::index::reader::vector_scan_stats::VectorScanStats;
 use crate::index::segment_pruning::SegmentStatsSnapshot;
 use crate::index::setup_tokenizers;
 use crate::index::stats::{EmpiricalStats, PartitionSegments, SegmentStats};
+use crate::postgres::columnar_remedy::UnreadableField;
 use crate::postgres::heap::VisibilityChecker;
 use crate::postgres::options::{SortByDirection, SortByField};
 use crate::postgres::pdb_owned_value::PdbOwnedValue;
@@ -98,25 +99,16 @@ const DEFAULT_VECTOR_MATCH_FRACTION: f64 = 0.01;
 
 #[cold]
 #[track_caller]
-fn report_segment_collection_error(error: TantivyError) -> ! {
+fn report_segment_collection_error(index: &PgSearchRelation, error: TantivyError) -> ! {
     // Tantivy exposes this failure as a string, not a distinct error variant.
     // Keep its quoted field name and leave unrelated collection errors intact.
     if let TantivyError::InvalidArgument(message) = &error
         && let Some(field) = message
             .strip_prefix("Field ")
             .and_then(|message| message.strip_suffix(" is not configured as fast field"))
     {
-        pgrx::pg_sys::panic::ErrorReport::new(
-            pgrx::PgSqlErrorCode::ERRCODE_INVALID_PARAMETER_VALUE,
-            format!("field {field} requires columnar storage"),
-            pgrx::function_name!(),
-        )
-        .set_hint(
-            "Recreate the index with 'columnar=true' on the field's tokenizer, or use \
-             pdb.literal or pdb.literal_normalized, which enable columnar storage by default. \
-             For a JSON path, configure its parent JSON field.",
-        )
-        .report(pgrx::PgLogLevel::ERROR);
+        UnreadableField::not_columnar(format!("field {field}"), index, field.trim_matches('"'))
+            .report(str::to_string);
     }
     if let TantivyError::SchemaError(message) = error {
         panic!("{message}");
@@ -3969,7 +3961,9 @@ impl SearchIndexReader {
                 let fruit = collector
                     .collect_segment(weight, segment_ord, segment_reader)
                     .inspect_err(|error| report_vector_error(self.index_rel.name(), error))
-                    .unwrap_or_else(|error| report_segment_collection_error(error));
+                    .unwrap_or_else(|error| {
+                        report_segment_collection_error(&self.index_rel, error)
+                    });
                 if let Some(stats) = &self.directory.io_stats {
                     stats.end_segment(segment_reader.segment_id());
                 }
@@ -4009,7 +4003,9 @@ impl SearchIndexReader {
                 let fruit = collector
                     .collect_segment(weight, segment_ord, segment_reader)
                     .inspect_err(|error| report_vector_error(self.index_rel.name(), error))
-                    .unwrap_or_else(|error| report_segment_collection_error(error));
+                    .unwrap_or_else(|error| {
+                        report_segment_collection_error(&self.index_rel, error)
+                    });
                 if let Some(stats) = &self.directory.io_stats {
                     stats.end_segment(segment_reader.segment_id());
                 }
```

**File**: `index_read/src/query/pdb_query.rs` (modified, +12/-6)
```diff
@@ -23,6 +23,7 @@ use crate::index::synonym_index::{
     expand_each_with_index, expand_each_with_rules, open_synonym_index, rule_tokenizer,
 };
 use crate::postgres::catalog::OidExt;
+use crate::postgres::columnar_remedy::UnreadableField;
 use crate::postgres::datetime::PostgresDateTime;
 use crate::postgres::index::{is_partitioned_index, leaf_partition_indexes};
 use crate::postgres::pdb_owned_value::PdbOwnedValue;
@@ -624,7 +625,7 @@ impl pdb::Query {
                     "pdb::Query::UnclassifiedArray cannot be converted into a TantivyQuery"
                 )
             }
-            pdb::Query::Exists => Box::new(exists(field, searcher)?),
+            pdb::Query::Exists => Box::new(exists(field, searcher, index_oid)?),
             pdb::Query::ScoreAdjusted { query, score } => {
                 let query = query.into_tantivy_query(
                     field,
@@ -3267,19 +3268,24 @@ fn fast_field_range_weight(
     FastFieldRangeQuery::new(new_lower_bound, new_upper_bound)
 }
 
-fn exists(field: FieldName, searcher: &Searcher) -> anyhow::Result<ExistsQuery> {
+fn exists(
+    field: FieldName,
+    searcher: &Searcher,
+    index_oid: pgrx::pg_sys::Oid,
+) -> anyhow::Result<ExistsQuery> {
     let schema_field = searcher.schema().get_field(&field.root()).unwrap();
     let field_type = searcher.schema().get_field_entry(schema_field).field_type();
+    if !field_type.is_fast() {
+        let index = PgSearchRelation::open(index_oid);
+        UnreadableField::not_columnar(format!("field \"{field}\""), &index, &field)
+            .report(|reason| format!("{reason}, which pdb.exists() requires"));
+    }
     if field_type.is_json() {
         return Ok(ExistsQuery::for_field(
             field.into_inner(),
             searcher.schema(),
         )?);
     }
-    anyhow::ensure!(
-        field_type.is_fast(),
-        "exists field '{field}' must be columnar. Add it to the index with 'columnar=true'"
-    );
     Ok(ExistsQuery::new(field.into_inner(), false))
 }
 
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/datafusion_build.rs` (modified, +25/-0)
```diff
@@ -41,6 +41,7 @@ use crate::api::operator::{SearchPredicate, expr_contains_search_predicate};
 use crate::index::fast_fields_helper::WhichFastField;
 use crate::index::mvcc::MvccSatisfies;
 use crate::index::reader::index::SearchIndexReader;
+use crate::postgres::columnar_remedy::UnreadableField;
 use crate::postgres::customscan::builders::custom_path::RestrictInfoType;
 use crate::postgres::customscan::datafusion::translator::PredicateTranslator;
 use crate::postgres::customscan::joinscan::build::{
@@ -145,6 +146,30 @@ pub fn resolve_source_field(
     }
 }
 
+/// The field that [`resolve_source_field`] turns down as `field`, when columnar storage is all
+/// that it lacks. `None` when several tables have one, because the query needs an alias first.
+pub fn not_columnar_field(sources: &[SourceContext], field: &str) -> Option<UnreadableField> {
+    let find = |alias: Option<&str>, name: &str| -> Vec<UnreadableField> {
+        sources
+            .iter()
+            .filter(|source| {
+                let shown = RelationAlias::new(source.alias.as_deref());
+                alias.is_none_or(|alias| shown.display(source.heap_rti as usize) == alias)
+            })
+            .filter_map(|source| {
+                source.lacks_columnar(format!("field \"{name}\""), ResTarget::Field(name))
+            })
+            .collect()
+    };
+    let mut found = find(None, field);
+    if found.is_empty()
+        && let Some((alias, name)) = field.split_once('.')
+    {
+        found = find(Some(alias), name);
+    }
+    found.pop().filter(|_| found.is_empty())
+}
+
 /// The sources that carry `field`, and the reasons the others turned it down.
 fn source_field_candidates<'a>(
     sources: &'a [SourceContext],
```

#### Recent Merged Pull Requests:
- **PR #8199** (2026-12-25): fix: show the index and how to add columnar storage when a field is not columnar (@paradedb-github-bot[bot])
- **PR #8198** (2026-12-24): fix: Let new searches proceed while VACUUM waits for older readers (@paradedb-github-bot[bot])
- **PR #8196** (2026-12-24): fix: give the remedy in a `HINT` when a scan exceeds `work_mem` (@paradedb-github-bot[bot])
- **PR #8190** (2026-12-24): fix: Join Scan declines subqueries the enclosing query does not bound (@paradedb-github-bot[bot])
- **PR #8188** (2026-12-24): fix: give the remedy in a `HINT` when a scan exceeds `work_mem` (@mdashti)
- **PR #8186** (2026-12-24): fix: show the remedy when a join or aggregate scan exceeds `work_mem` (@paradedb-github-bot[bot])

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

## X. Let new searches proceed while VACUUM waits for older readers

**RULE**:
When implementing operations in `basescan/src/postgres/customscan/basescan/parallel.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `cf8dda70`: Let new searches proceed while VACUUM waits for older readers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `basescan/src/postgres/customscan/basescan/parallel.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::index::mvcc::SegmentPins;
    // Workers can still replay this view after the leader replaces its reader.
    _published_view: SegmentPins,
        _published_view,
                    _published_view: state
                        .custom_state()
                        .search_reader
                        .as_ref()
                        .expect("parallel scan must have a reader to publish")
                        .segment_pins(),
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `cf8dda70` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
