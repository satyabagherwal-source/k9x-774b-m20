# Domain G — Architecture Intelligence: Architecture Intelligence: paradedb-paradedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "paradedb-paradedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T22:30:08.497Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-paradedb-paradedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb-paradedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T22:30:08.497Z`  
> **Learning ID**: `LEARN-EVO-paradedb-paradedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from paradedb-paradedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/paradedb-paradedb-learnings.md`  
> **Source**: github ([https://github.com/paradedb/paradedb](https://github.com/paradedb/paradedb))  
> **Source Version**: `46900454`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T22:29:13.015Z  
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
> **Harvest Timestamp**: 2026-12-15T22:29:13.007Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `paradedb/paradedb`
- **Description**: One Postgres for your application data, full-text search, vector retrieval, and aggregations. Home of the pg_search extension.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9617 stars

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
use crate::query::tid_bitmap_stream::BitmapCell;
use std::ptr::NonNull;

use crate::index::reader::vector::SharedVectorRouting;
use crate::postgres::customscan::basescan::privdat::VectorFilterPlan;
use pgrx::heap_tuple::PgHeapTuple;
use pgrx::{JsonB, PgTupleDesc, pg_sys};
use tantivy::DocAddress;
use tantivy::query::Weight;
use tantivy::snippet::SnippetGenerator;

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

    pub snippet_generators: HashMap<SnippetType, Option<SnippetGenerator>>,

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
    }

    #[test]
    fn deferred_scorer_applies_threshold_before_opening() {
        let mut schema_builder = Schema::builder();
        let title = schema_builder.add_text_field("title", TEXT);
        let key = schema_builder.add_text_field("key", STRING | FAST);
        let schema = schema_builder.build()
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
use crate::postgres::customscan::projections::{PlaceholderColumn, PlaceholderProjection};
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
- **Issue #7773** (2026-12-12): **A vector Top K scan with a large `LIMIT` takes minutes, ignores cancels, and ends a rank join early**
  *Symptoms*: # What happens?  A vector `ORDER BY ... LIMIT n` scan has three problems when `n` is in the thousands. I found them with the Stack Overflow vector benchmark (#7742) on real embeddings. The single-table part of all three reproduces on synthetic data. The rank join part needs the benchmark data.  1. The time grows with about `n` squared. On 100,000 rows of 1,024 dimensions, `LIMIT 2000` takes 0.8 s and `LIMIT 40000` takes 195 s. 2. The scan does not check for interrupts. With `statement_timeout = '10s'`, a scan that takes 33 s stops after 33 s. 3. The scan reaches only the rows of the clusters that the `paradedb.vector_cluster_max_probe` budget pays for, and then it returns fewer rows than `LIMIT`. A rank join takes the short window as the end of the index, so a join with a selective filter on the other table returns too few rows.  For a single-table scan, the third point may be the documented approximation. For a rank join it is a wrong result. The `SA` side has no filter, so the budget does not grow. Then `execute_sa_window` (`scan/src/scan/lazy_sort.rs`) marks the scan exhausted when `results.len() < limit`.  ## To Reproduce  Setup (about 90 s on a debug build):  ```sql CREATE EXTENSION IF NOT EXISTS vector; CREATE EXTENSION IF NOT EXISTS pg_search;  SELECT setseed(0.42); CREATE TABLE centers AS SELECT c, array_agg(random() - 0.5) AS v FROM generate_series(1, 300) c, generate_series(1, 1024) d GROUP BY c;  -- Each vector is one of 300 centers plus noise. CREATE TABLE items (

- **Issue #7769** (2026-12-09): **Allow bounded merges during CREATE INDEX CONCURRENTLY (validate_index) to prevent unbounded segment accumulation**
  *Symptoms*: ## Problem  During `CREATE INDEX CONCURRENTLY` (and `REINDEX INDEX CONCURRENTLY`), Phase 2 sets `indisready = true, indisvalid = false` while Postgres runs `validate_index()` over the full heap. On large tables (e.g. ~2.95 TB / 564M rows in #7763), `validate_index()` can run for hours while the table continues receiving live writes.  Today, **all LSM merging is completely paused whenever `!index.is_valid()`**: - `do_merge()` (`index_write/src/postgres/merge.rs:333`) returns early if `!index.is_valid()`. - `mutable_sweep` (`index_write/src/postgres/mutable_sweep.rs:248, 290`) skips any index where `!index.is_valid()`.  As a result, throughout the entire `validate_index()` phase: 1. Every `1,000` live writes via `aminsert` freezes another unindexed mutable segment on disk with zero compaction (accumulating 1,000+ mutable segments). 2. `validate_index()` itself replays rows missed during Phase 1 (`ambuild`), switching to `InsertMode::Immutable` after 1,000 rows and flushing unmerged, flat (unclustered) immutable segments. 3. Once `indisvalid` flips to `true`, `LayeredMergePolicy::compute_merge_candidates_inner` (`index_write/src/index/merge_policy.rs:277-296`) bundles **all** accumulated mutable segments into a single unbounded `MergeCandidate` on `MUTABLE_SEGMENT_LAYER`, and `SearchIndexMerger::merge_segments_with_progress` (`storage/src/index/writer/index.rs:999-1001`) eagerly materializes all of them into `RamDirectory`s upfront — making the post-build catch-up merge slow, me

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

### Incident Patch 1: `9746aa26` (2026-12-14)
**Commit Message**: fix: discard mutable segment log entries past max_doc before appending (#7127)

# Ticket(s) Closed

- Closes #7123

## What

Stops a crash from permanently removing committed rows from a BM25
index, by discarding stale mutable segment log entries before each
append.

This doesn't restore rows that are already lost, so affected indexes
still need a `REINDEX`. `verify_index` can't detect those indexes today.

## Why

A mutable segment's ctid log append and its `max_doc` update reach WAL
as separate records. A crash between them leaves an orphan entry past
the prefix that `mutable_snapshot` reads. Each later row shifts along by
one and the newest falls outside the prefix, until the row that fills
the segment is lost for good.

#7123 has the full analysis and reproduction.

## How

- Adds `LinkedItemList::truncate_and_add_items(keep, items)`, which
removes every item after the first `keep`, and starts adding `items` at
that point.
- `mutable_add_items` now truncates the log to `max_doc +
num_deleted_docs` just before appending, while holding the metadata
page's exclusive lock.

A few properties this relies on:

- **Concurrent readers:** they only read up to their own `max_doc`, so
they

**File**: `storage/src/postgres/storage/block.rs` (modified, +41/-1)
```diff
@@ -528,7 +528,17 @@ impl SegmentMetaEntry {
         let new_max_doc = self.header.max_doc + items_len;
         match &mut self.content {
             SegmentMetaEntryContent::Mutable(content) if !content.frozen => {
-                unsafe { content.open(indexrel).add_items(items, None) };
+                // The log append and the `max_doc` update below reach WAL as separate records, so a
+                // crash between them leaves entries past the prefix that readers consume. Any new
+                // entry appended after those would fall outside that prefix and be lost, so drop
+                // them first. We hold the metadata page's exclusive lock, so no other writer can
+                // be mid-append, and readers never look beyond their own prefix.
+                let mut log = content.open(indexrel);
+                let valid_entries =
+                    self.header.max_doc as usize + content.num_deleted_docs as usize;
+                unsafe {
+                    log.truncate_and_add_items(valid_entries, items);
+                }
                 let row_limit = indexrel
                     .mutable_segment_rows()
                     .map(|v| v.get())
@@ -1187,6 +1197,36 @@ mod tests {
         PgItem(bytes.as_ptr() as Item, bytes.len()).into()
     }
 
+    /// A crash between the log append and the `max_doc` update leaves an entry past the prefix
+    /// that readers consume. Rows inserted afterwards must still land inside that prefix.
+    #[pg_test]
+    unsafe fn mutable_add_items_discards_entries_past_max_doc() {
+        Spi::run("CREATE TABLE orphan_log (id SERIAL PRIMARY KEY, body TEXT);").unwrap();
+        Spi::run("CREATE INDEX orphan_log_idx ON orphan_log USING paradedb (id, body);").unwrap();
+        let oid = Spi::get_one::<pg_sys::Oid>("SELECT 'orphan_log_idx'::regclass::oid")
+            .unwrap()
+            .unwrap();
+        let indexrel = PgSearchRelation::open(oid);
+
+        let (content, mut log) = SegmentMetaEntryMutable::create(&indexrel);
+        log.add_items(&[MutableSegmentEntry::Add(1)], None);
+        let mut entry = SegmentMetaEntry::new_mutable(
+            SegmentId::generate_random(),
+            1,
+            pg_sys::InvalidTransactionId,
+            content,
+        );
+
+        // What a crash leaves behind: the append survived, the metadata update didn't.
+        log.add_items(&[MutableSegmentEntry::Add(99)], None);
+        assert_eq!(entry.mutable_snapshot(&indexrel).unwrap(), vec![1]);
+
+        entry
+            .mutable_add_items(&indexrel, &[MutableSegmentEntry::Add(2)])
+            .unwrap();
+        assert_eq!(entry.mutable_snapshot(&indexrel).unwrap(), vec![1, 2]);
+    }
+
     /// Entries written before a trailing component existed are shorter by that component's
     /// `None` marker. Each generation must decode to `None` for what it never wrote.
     #[pg_test]
```

**File**: `storage/src/postgres/storage/linked_items.rs` (modified, +107/-1)
```diff
@@ -362,6 +362,75 @@ impl<T: From<PgItem> + Into<PgItem> + Debug + Clone> LinkedItemList<T> {
         }
     }
 
+    /// Removes every item after the first `keep` items, returning how many were removed.
+    /// Afterwards, it adds items, beginning after `keep` items, reusing any truncated pages.
+    ///
+    /// Only a suffix is removed, so the offsets of the items that remain don't move. The caller
+    /// must prevent concurrent appends to this list.
+    pub unsafe fn truncate_and_add_items(&mut self, keep: usize, items: &[T]) -> usize {
+        let mut seen = 0;
+        let mut removed = 0;
+        // Hold header lock for iteration safety. See comment in `list()`.
+        let (_header_lock, mut blockno) = self.get_header_and_start_blockno();
+        let mut blockno_to_start_add_items = None;
+
+        // traverse to 'keep'
+        while blockno != pg_sys::InvalidBlockNumber {
+            let buffer = self.bman.get_buffer(blockno);
+            let page = buffer.page();
+            let max_offset = page.max_offset_number();
+            let next_blockno = page.next_blockno();
+            drop(buffer);
+
+            // truncate that page
+            if seen + max_offset as usize > keep {
+                let first_stale = keep.saturating_sub(seen) as pg_sys::OffsetNumber + 1;
+                let mut stale = (first_stale..=max_offset).collect::<Vec<_>>();
+                if !stale.is_empty() {
+                    let mut buffer = self.bman.get_buffer_mut(blockno);
+                    buffer.page_mut().delete_items(&mut stale);
+                }
+                removed += stale.len();
+                blockno_to_start_add_items = Some(blockno);
+            } else if seen + max_offset as usize == keep {
+                blockno_to_start_add_items = Some(blockno);
+            }
+
+            seen += max_offset as usize;
+            blockno = next_blockno;
+            if blockno_to_start_add_items.is_some() {
+                break;
+            }
+        }
+        assert!(
+            blockno_to_start_add_items.is_some(),
+            "we should always reach `keep` before running out of blocks. Otherwise `keep` is likely incorrect"
+        );
+
+        // clear all pages after
+        while blockno != pg_sys::InvalidBlockNumber {
+            let mut buffer = self.bman.get_buffer_mut(blockno);
+            let mut page = buffer.page_mut();
+            let max_offset = page.max_offset_number();
+            let next_blockno = page.next_blockno();
+
+            let mut stale = (pg_sys::FirstOffsetNumber..=max_offset).collect::<Vec<_>>();
+            if !stale.is_empty() {
+                page.delete_items(&mut stale);
+                removed += stale.len();
+            }
+
+            blockno = next_blockno;
+        }
+
+        // add items, starting at the first truncated buffer
+        let write_at_blockno = blockno_to_start_add_items.expect("should always exist by now");
+        let buffer = self.bman.get_buffer_mut(write_at_blockno);
+        self.add_items(items, Some(buffer));
+
+        removed
+    }
+
     /// Adds the given items to the list.
     pub unsafe fn add_items(&mut self, items: &[T], buffer: Option<BufferMut>) {
         let mut buffer = if let Some(buffer) = buffer {
@@ -762,7 +831,9 @@ mod tests {
     use tantivy::index::SegmentId;
 
     use crate::postgres::rel::PgSearchRelation;
-    use crate::postgres::storage::block::{FileEntry, SegmentMetaEntry, SegmentMetaEntryImmutable};
+    use crate::postgres::storage::block::{
+        FileEntry, MutableSegmentEntry, SegmentMetaEntry, SegmentMetaEntryImmutable,
+    };
 
     fn random_segment_id() -> SegmentId {
         SegmentId::generate_random()
@@ -784,6 +855,41 @@ mod tests {
         block_numbers
     }
 
+    #[pg_test]
+    unsafe fn test_linked_items_truncate_across_pages() {
+        let relation_oid = init_paradedb_index();
+        let indexrel = PgSearchRelation::open(relation_oid);
+
+        let ctids =
+            |range: std::ops::Range<u64>| range.map(MutableSegmentEntry::Add).collect::<Vec<_>>();
+        let listed = |list: &LinkedItemList<MutableSegmentEntry>| {
+            list.list(None)
+                .into_iter()
+                .map(|entry| match entry {
+                    MutableSegmentEntry::Add(ctid) => ctid,
+                    MutableSegmentEntry::Remove(_) => panic!("expected only adds"),
+                })
+                .collect::<Vec<_>>()
+        };
+
+        // Enough items to need several pages, cut in the middle of one of them.
+        let mut list = LinkedItemList::<MutableSegmentEntry>::create_with_fsm(&indexrel);
+        list.add_items(&ctids(0..5000), None);
+        assert_eq!(list.truncate_and_add_items(5000, &[]), 0);
+        assert_eq!(list.truncate_and_add_items(1234, &[]), 3766);
+        assert_eq!(listed(&list), (0..1234).collect::<Vec<_>>());
+        assert_eq!(list.truncate_and_add_items(1234, &[]), 0);
+
+        // New item
```

---

### Incident Patch 2: `e762d3df` (2026-12-14)
**Commit Message**: perf(vector): fold distinct-key IS NOT NULL into admission (#7981)

## Changes

- Pin the Tantivy changes in
[#477](https://github.com/paradedb/tantivy/pull/477), including deferred
decoding for dictionary-encoded text and UUID group keys.
- Use Tantivy's `distinct_by` collector, which skips null keys at heap
admission. Elide a required `IS NOT NULL` predicate on the same key.
- Preserve SQL grouping semantics by using the ordinary aggregate when
the distinct key can be null.

## Stack Overflow embedding

Warm p50 for grouped `top_k_vector_chunked`, in milliseconds. The
follow-up benchmark ran before the collector API cleanup. The benchmark
query has a required `post_id IS NOT NULL` predicate.

| Dataset | #7941 baseline | This change |
| --- | ---: | ---: |
| 100K | 2.96 | 6.01 |
| 1M | 2.98 | 5.79 |
| 20M | 13.19 | 7.89 |

At 20M both plans probed 100 clusters and scored 45,329 vectors in the
first layer. Second-layer scoring fell from 30,061 to 446 vectors. At
100K and 1M the match-all query used 99 probes, up from 10 and 11 under
the prefilter. Each query returned 100 posts. The runs did not measure
recall.

[Baseline
run](https://github.com/paradedb/paradedb/actions/runs/48763

**File**: `Cargo.lock` (modified, +10/-10)
```diff
@@ -5099,7 +5099,7 @@ dependencies = [
 [[package]]
 name = "ownedbytes"
 version = "0.9.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "stable_deref_trait",
 ]
@@ -7333,7 +7333,7 @@ checksum = "7b2093cf4c8eb1e67749a6762251bc9cd836b6fc171623bd0a9d324d37af2417"
 [[package]]
 name = "tantivy"
 version = "0.27.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "aho-corasick",
  "arc-swap",
@@ -7393,15 +7393,15 @@ dependencies = [
 [[package]]
 name = "tantivy-bitpacker"
 version = "0.27.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "bitpacking",
 ]
 
 [[package]]
 name = "tantivy-columnar"
 version = "0.27.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "downcast-rs",
  "fastdivide",
@@ -7417,7 +7417,7 @@ dependencies = [
 [[package]]
 name = "tantivy-common"
 version = "0.27.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "async-trait",
  "byteorder",
@@ -7451,7 +7451,7 @@ dependencies = [
 [[package]]
 name = "tantivy-quant"
 version = "0.1.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "rand_chacha 0.3.1",
  "rand_core 0.6.4",
@@ -7460,7 +7460,7 @@ dependencies = [
 [[package]]
 name = "tantivy-query-grammar"
 version = "0.27.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "fnv",
  "nom 7.1.3",
@@ -7472,7 +7472,7 @@ dependencies = [
 [[package]]
 name = "tantivy-sstable"
 version = "0.27.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "futures-util",
  "itertools 0.14.0",
@@ -7485,7 +7485,7 @@ dependencies = [
 [[package]]
 name = "tantivy-stacker"
 version = "0.27.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "fixedbitset",
  "murmurhash32",
@@ -7521,7 +7521,7 @@ dependencies = [
 [[package]]
 name = "tantivy-tokenizer-api"
 version = "0.7.0"
-source = "git+https://github.com/paradedb/tantivy.git?rev=be36b0eb267367d2c137dfc08ab33f20755787a0#be36b0eb267367d2c137dfc08ab33f20755787a0"
+source = "git+https://github.com/paradedb/tantivy.git?rev=25dadaae6ab339c922e9f888ae48e49f61c7a5a4#25dadaae6ab339c922e9f888ae48e49f61c7a5a4"
 dependencies = [
  "serde",
 ]
```

**File**: `Cargo.toml` (modified, +4/-4)
```diff
@@ -95,7 +95,7 @@ pgrx-tests = "=0.20.1"
 
 # Keep the Git revisions for `tantivy`, `tantivy-common`, and the crates.io
 # patches in sync.
-tantivy = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy", rev = "be36b0eb267367d2c137dfc08ab33f20755787a0", features = [
+tantivy = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy", rev = "25dadaae6ab339c922e9f888ae48e49f61c7a5a4", features = [
   "columnar-zstd-compression",
   "lz4-compression",
   "paradedb",
@@ -104,7 +104,7 @@ tantivy = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy"
   "stemmer",
   "stopwords",
 ], default-features = false }
-tantivy-common = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy-common", rev = "be36b0eb267367d2c137dfc08ab33f20755787a0" }
+tantivy-common = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy-common", rev = "25dadaae6ab339c922e9f888ae48e49f61c7a5a4" }
 tantivy-jieba = "0.21.0"
 
 async-trait = "0.1.92"
@@ -190,8 +190,8 @@ rstest = "0.29.0"
 postgres = "0.19.14"
 
 [patch.crates-io]
-tantivy-common = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy-common", rev = "be36b0eb267367d2c137dfc08ab33f20755787a0" }
-tantivy-tokenizer-api = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy-tokenizer-api", rev = "be36b0eb267367d2c137dfc08ab33f20755787a0" }
+tantivy-common = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy-common", rev = "25dadaae6ab339c922e9f888ae48e49f61c7a5a4" }
+tantivy-tokenizer-api = { git = "https://github.com/paradedb/tantivy.git", package = "tantivy-tokenizer-api", rev = "25dadaae6ab339c922e9f888ae48e49f61c7a5a4" }
 
 [workspace.lints.cargo]
 missing_lints_inheritance = "deny"
```

**File**: `common/src/api/mod.rs` (modified, +8/-1)
```diff
@@ -39,6 +39,7 @@ use std::ffi::CStr;
 use std::fmt::{Debug, Display, Formatter};
 use std::ops::Deref;
 use tantivy::json_utils::split_json_path;
+use tantivy::vector::Nulls;
 
 use crate::postgres::customscan::expr_eval::PreparedPgExpr;
 use crate::postgres::customscan::parameterized_value::fetch_extern_param;
@@ -468,6 +469,12 @@ impl ScoreOrderExpr {
     }
 }
 
+#[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
+pub struct VectorDistinctKey {
+    pub field: FieldName,
+    pub nulls: Nulls,
+}
+
 #[derive(Debug, Clone, serde::Serialize, serde::Deserialize)]
 pub enum OrderByFeature {
     Score {
@@ -497,7 +504,7 @@ pub enum OrderByFeature {
         metric: VectorMetric,
         /// A fast field the search keeps one hit per value of: each value's nearest document.
         /// `LIMIT` and `OFFSET` then count values.
-        distinct_by: Option<FieldName>,
+        distinct_by: Option<VectorDistinctKey>,
     },
 }
 
```

**File**: `index_read/src/index/reader/index.rs` (modified, +4/-4)
```diff
@@ -2742,12 +2742,12 @@ impl SearchIndexReader {
                     .with_probe_params(probe_params(self))
                     .with_max_scan_levels(max_scan_levels);
                 if let Some(key) = distinct_by {
-                    let key = self
+                    let field = self
                         .schema
                         .tantivy_schema()
-                        .get_field(&key.root())
+                        .get_field(&key.field.root())
                         .expect("distinct key should exist in index schema");
-                    collector = collector.distinct_by(key);
+                    collector = collector.distinct_by(field, key.nulls);
                 }
                 if let Some(state) = parallel_state_holding_shared_threshold {
                     collector = collector.with_shared_threshold(std::sync::Arc::new(
@@ -3669,7 +3669,7 @@ impl SearchIndexReader {
         });
         (
             collector
-                .merge_fruits(fruits)
+                .merge_segments(fruits, on_segment)
                 .expect("vector results should merge"),
             aggregation,
         )
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/datafusion_exec.rs` (modified, +1/-1)
```diff
@@ -1558,7 +1558,7 @@ async fn build_source_df(
         .as_ref()
         .map(|ob| &ob.feature)
     {
-        required_early.insert(key.to_string());
+        required_early.insert(key.field.to_string());
     }
     provider.set_score_alias(&ScoreColumn::new(&display_alias).to_string());
     provider.set_vector_score_alias(&VectorScoreColumn::new(&display_alias).to_string());
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/vector_distinct.rs` (modified, +89/-5)
```diff
@@ -26,20 +26,24 @@ use super::join_targetlist::{
     extract_aggregate_targetlist,
 };
 use super::privdat::{DataFusionTopK, TopKSortTarget};
-use crate::api::{FieldName, OrderByFeature, SortDirection};
+use crate::api::{FieldName, OrderByFeature, SortDirection, VectorDistinctKey};
 use crate::postgres::customscan::CreateUpperPathsHookArgs;
 use crate::postgres::customscan::joinscan::build::RelNode;
 use crate::postgres::customscan::pullup::SourceContext;
+use crate::query::SearchQueryInput;
+use crate::query::pdb_query::pdb;
+use crate::scan::info::ScanMode;
 use pgrx::pg_sys;
+use std::sync::Arc;
+use tantivy::vector::Nulls;
 
 /// Extracts the query for the pushdown, returning its target list and the distinct key, when the
-/// setting is on and the query has the shape the pushdown takes. `None` leaves the query to the
-/// extraction without the pushdown, which plans it as if the setting were off.
+/// query has the shape the pushdown takes. `None` leaves the query to ordinary aggregation.
 ///
 /// The shape: one group column, a fast field of the table that owns the vector; a
 /// `MIN(vec <op> query)` as the only aggregate, with no `FILTER`; no `HAVING`; ordered by the
 /// aggregate ascending, optionally then the key; a constant `LIMIT` and `OFFSET`. Under a join the
-/// key is that table's join key and nothing filters the table's rows after its scan.
+/// key must be the vector table's equality join key, and nothing filters its rows after its scan.
 ///
 /// # Safety
 ///
@@ -164,11 +168,91 @@ pub(super) fn attach_distinct_key(
         .expect("the vector distance aggregate's source is in the plan");
     let mut order_by = order_by.clone();
     if let OrderByFeature::VectorDistance { distinct_by, .. } = &mut order_by.feature {
-        *distinct_by = Some(key);
+        let nulls = if let ScanMode::Standard { query } = &mut source.scan_info.mode
+            && let Some(query_without_exists) = query.without_required_exists(&key)
+        {
+            *query = Arc::new(query_without_exists);
+            Nulls::Exclude
+        } else {
+            Nulls::Group
+        };
+        *distinct_by = Some(VectorDistinctKey { field: key, nulls });
     }
     source.scan_info.vector_order_by = Some(order_by);
 }
 
+trait VectorDistinctQueryExt {
+    /// Returns the filter with required `Exists(field)` clauses removed, or `None` if no such
+    /// clause exists. The caller must enforce field existence separately.
+    fn without_required_exists(&self, field: &FieldName) -> Option<SearchQueryInput>;
+}
+
+impl VectorDistinctQueryExt for SearchQueryInput {
+    fn without_required_exists(&self, field: &FieldName) -> Option<Self> {
+        match self {
+            Self::FieldedQuery {
+                field: query_field,
+                query: pdb::Query::Exists,
+            } if query_field == field => Some(Self::All),
+            Self::WithIndex { oid, query } => Some(Self::WithIndex {
+                oid: *oid,
+                query: Box::new(query.without_required_exists(field)?),
+            }),
+            Self::HeapFilter {
+                indexed_query,
+                always_filters,
+                recheck_filters,
+                uses_tid_bitmap,
+                bitmap_consumer_id,
+                bitmap_cell,
+            } => Some(Self::HeapFilter {
+                indexed_query: Box::new(indexed_query.without_required_exists(field)?),
+                always_filters: always_filters.clone(),
+                recheck_filters: recheck_filters.clone(),
+                uses_tid_bitmap: *uses_tid_bitmap,
+                bitmap_consumer_id: *bitmap_consumer_id,
+                bitmap_cell: bitmap_cell.clone(),
+            }),
+            Self::Boolean {
+                must,
+                should,
+                must_not,
+                minimum_should_match,
+            } => {
+                let mut clauses = must.iter().enumerate();
+                let (first_changed, replacement) = clauses.find_map(|(index, clause)| {
+                    clause
+                        .without_required_exists(field)
+                        .map(|query| (index, query))
+                })?;
+                let mut rewritten = must[..first_changed].to_vec();
+                rewritten.push(replacement);
+                rewritten.extend(clauses.map(|(_, clause)| {
+                    clause
+                        .without_required_exists(field)
+                        .unwrap_or_else(|| clause.clone())
+                }));
+
+                if should.is_empty() && must_not.is_empty() && minimum_should_match.is_none() {
+                    rewritten.retain(|clause| !matches!(clause, Self::All));
+                    match rewritten.len() {
+                        0 => return Some(Self::All),
+                        1 => return rewritten.pop(),
+                        _ => {}
+                    }
+                }
+                Some(Self::Boolean {
+         
```

**File**: `pg_search/tests/pg_regress/expected/vector_distinct_pushdown.out` (modified, +252/-84)
```diff
@@ -82,8 +82,7 @@ $$;
 -- ============================================================
 CREATE INDEX vdp_idx ON vdp
     USING paradedb (id, doc_id, (doc_name::pdb.literal), doc_uuid, tags, vec vector_l2_ops);
--- An integer key. Key 1's nearest chunk is the query vector: its distance is 0, not NaN. The
--- NULL keys are one group.
+-- The collector includes a single NULL group by default.
 \set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp GROUP BY doc_id ORDER BY d, doc_id LIMIT 5'
 EXPLAIN (COSTS OFF) :q;
                                                          QUERY PLAN                                                          
@@ -108,6 +107,56 @@ SELECT * FROM vdp_compare(:'q');
  1:0.00000, NULL:0.01414, 2:0.07071, 6:0.50990, 4:0.76158 | 1:0.00000, NULL:0.01414, 2:0.07071, 6:0.50990, 4:0.76158 | t
 (1 row)
 
+-- An optional IS NOT NULL also permits a NULL group.
+\set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_id IS NOT NULL OR id = 10 GROUP BY doc_id ORDER BY d, doc_id LIMIT 5'
+EXPLAIN (COSTS OFF) :q;
+                                                                                                  QUERY PLAN                                                                                                  
+--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+ Limit
+   ->  Custom Scan (ParadeDB Aggregate Scan)
+         Backend: DataFusion
+         Indexes: vdp_idx (vdp)
+         Group By: doc_id
+         Aggregates: MIN(<-> distance)(pdb.vector_score(vdp))
+         DataFusion Physical Plan: 
+           : SortExec: TopK(fetch=5), expr=[agg_0@1 DESC NULLS LAST, doc_id@0 ASC NULLS LAST], preserve_partitioning=[false]
+           :   AggregateExec: mode=Single, gby=[doc_id@0 as doc_id], aggr=[max(vdp_0.pdb.vector_score(vdp)) as agg_0]
+           :     DistinctKeyLimitExec: key=doc_id@0, keys=5
+           :       CooperativeExec
+           :         PgSearchScan: table=vdp, segments=1, lazy_sort=10, distinct_by=doc_id, visibility=eager, query={"boolean":{"should":[{"exists":{"field":"doc_id"}},{"term":{"field":"id","value":10}}]}}
+(12 rows)
+
+SELECT * FROM vdp_compare(:'q');
+                          pushed                          |                        reference                         | same 
+----------------------------------------------------------+----------------------------------------------------------+------
+ 1:0.00000, NULL:0.01414, 2:0.07071, 6:0.50990, 4:0.76158 | 1:0.00000, NULL:0.01414, 2:0.07071, 6:0.50990, 4:0.76158 | t
+(1 row)
+
+-- The closest NULL key can be skipped by the collector when the query excludes it.
+\set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_id IS NOT NULL GROUP BY doc_id ORDER BY d, doc_id LIMIT 5'
+EXPLAIN (COSTS OFF) :q;
+                                                                QUERY PLAN                                                                 
+-------------------------------------------------------------------------------------------------------------------------------------------
+ Limit
+   ->  Custom Scan (ParadeDB Aggregate Scan)
+         Backend: DataFusion
+         Indexes: vdp_idx (vdp)
+         Group By: doc_id
+         Aggregates: MIN(<-> distance)(pdb.vector_score(vdp))
+         DataFusion Physical Plan: 
+           : SortExec: TopK(fetch=5), expr=[agg_0@1 DESC NULLS LAST, doc_id@0 ASC NULLS LAST], preserve_partitioning=[false]
+           :   AggregateExec: mode=Single, gby=[doc_id@0 as doc_id], aggr=[max(vdp_0.pdb.vector_score(vdp)) as agg_0]
+           :     DistinctKeyLimitExec: key=doc_id@0, keys=5
+           :       CooperativeExec
+           :         PgSearchScan: table=vdp, segments=1, lazy_sort=10, distinct_by=doc_id (excludes nulls), visibility=eager, query="all"
+(12 rows)
+
+SELECT * FROM vdp_compare(:'q');
+                        pushed                         |                       reference                       | same 
+-------------------------------------------------------+-------------------------------------------------------+------
+ 1:0.00000, 2:0.07071, 6:0.50990, 4:0.76158, 3:1.13137 | 1:0.00000, 2:0.07071, 6:0.50990, 4:0.76158, 3:1.13137 | t
+(1 row)
+
 SELECT * FROM vdp_vector_search(:'q');
                vdp_vector_search                
 ------------------------------------------------
@@ -120,15 +169,80 @@ SELECT * FROM vdp_vector_search(:'q');
  Rows Visited: total=0 filter=0 deleted=0
  Access: routed=0 located=0
  Work: charged=0.0 budget=0.0
- Distinct: groups=7 key_reads=13 term_decodes=0
+ Distinct: groups=6 key_reads=13 term_decodes=0
  Windows: 1
 (11 rows)
 
+-- Move the null check into the collector while retaining the heap filter.
+\set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_id IS NOT NULL AND id % 2 = 1 GROUP BY doc_id ORDER BY d
```

**File**: `pg_search/tests/pg_regress/sql/vector_distinct_pushdown.sql` (modified, +74/-23)
```diff
@@ -90,40 +90,82 @@ $$;
 CREATE INDEX vdp_idx ON vdp
     USING paradedb (id, doc_id, (doc_name::pdb.literal), doc_uuid, tags, vec vector_l2_ops);
 
--- An integer key. Key 1's nearest chunk is the query vector: its distance is 0, not NaN. The
--- NULL keys are one group.
+-- The collector includes a single NULL group by default.
 \set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp GROUP BY doc_id ORDER BY d, doc_id LIMIT 5'
 EXPLAIN (COSTS OFF) :q;
 SELECT * FROM vdp_compare(:'q');
+
+-- An optional IS NOT NULL also permits a NULL group.
+\set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_id IS NOT NULL OR id = 10 GROUP BY doc_id ORDER BY d, doc_id LIMIT 5'
+EXPLAIN (COSTS OFF) :q;
+SELECT * FROM vdp_compare(:'q');
+
+-- The closest NULL key can be skipped by the collector when the query excludes it.
+\set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_id IS NOT NULL GROUP BY doc_id ORDER BY d, doc_id LIMIT 5'
+EXPLAIN (COSTS OFF) :q;
+SELECT * FROM vdp_compare(:'q');
 SELECT * FROM vdp_vector_search(:'q');
 
+-- Move the null check into the collector while retaining the heap filter.
+\set q 'SELECT doc_id, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_id IS NOT NULL AND id % 2 = 1 GROUP BY doc_id ORDER BY d, doc_id LIMIT 5'
+EXPLAIN (COSTS OFF) :q;
+SELECT * FROM vdp_compare(:'q');
+
+-- A non-nullable key needs no predicate.
+EXPLAIN (COSTS OFF)
+SELECT id, MIN(vec <-> '[1,0,0]') AS d FROM vdp GROUP BY id ORDER BY d, id LIMIT 5;
+
+-- An unvalidated NOT NULL constraint still allows old rows to form a NULL group.
+DO $$
+BEGIN
+    IF current_setting('server_version_num')::int >= 180000 THEN
+        PERFORM set_config('paradedb.planner_warnings', 'off', true);
+        EXECUTE 'ALTER TABLE vdp ADD CONSTRAINT vdp_doc_id_nn NOT NULL doc_id NOT VALID';
+        IF NOT EXISTS (
+            SELECT FROM (
+                SELECT doc_id, MIN(vec <-> '[1,0,0]') AS d
+                FROM vdp GROUP BY doc_id ORDER BY d, doc_id LIMIT 5
+            ) AS nearest
+            WHERE doc_id IS NULL
+        ) THEN
+            RAISE EXCEPTION 'the unvalidated NOT NULL constraint hid the NULL group';
+        END IF;
+        ALTER TABLE vdp DROP CONSTRAINT vdp_doc_id_nn;
+    END IF;
+END
+$$;
+
 -- OFFSET, a search predicate, and the distance as the only sort key.
-\set q 'SELECT doc_id, MIN(vec <-> ''[0,0,1]'') AS d FROM vdp WHERE id @@@ pdb.all() GROUP BY doc_id ORDER BY d LIMIT 3 OFFSET 1'
+\set q 'SELECT doc_id, MIN(vec <-> ''[0,0,1]'') AS d FROM vdp WHERE id @@@ pdb.all() AND doc_id IS NOT NULL GROUP BY doc_id ORDER BY d LIMIT 3 OFFSET 1'
 EXPLAIN (COSTS OFF) :q;
 SELECT * FROM vdp_compare(:'q');
 
 -- A query vector bound as a parameter.
 PREPARE vdp_prep(vector) AS
-SELECT doc_id, MIN(vec <-> $1) AS d FROM vdp GROUP BY doc_id ORDER BY d, doc_id LIMIT 4;
+SELECT doc_id, MIN(vec <-> $1) AS d FROM vdp WHERE doc_id IS NOT NULL GROUP BY doc_id ORDER BY d, doc_id LIMIT 4;
 SET plan_cache_mode = force_generic_plan;
 EXPLAIN (COSTS OFF) EXECUTE vdp_prep('[0,1,0]');
 CREATE TEMP TABLE vdp_prepared AS EXECUTE vdp_prep('[0,1,0]');
 RESET plan_cache_mode;
 DEALLOCATE vdp_prep;
 SELECT string_agg(format('%s:%s', coalesce(doc_id::text, 'NULL'), round(d::numeric, 5)), ', ') AS prepared
 FROM vdp_prepared;
-\set q 'SELECT doc_id, MIN(vec <-> ''[0,1,0]'') AS d FROM vdp GROUP BY doc_id ORDER BY d, doc_id LIMIT 4'
+\set q 'SELECT doc_id, MIN(vec <-> ''[0,1,0]'') AS d FROM vdp WHERE doc_id IS NOT NULL GROUP BY doc_id ORDER BY d, doc_id LIMIT 4'
 SELECT * FROM vdp_compare(:'q');
 DROP TABLE vdp_prepared;
 
--- A text key.
+-- A missing text key forms a group without decoding a dictionary term.
 \set q 'SELECT doc_name, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp GROUP BY doc_name ORDER BY d, doc_name LIMIT 5'
+SELECT * FROM vdp_compare(:'q');
+
+-- Exclude the missing text key.
+\set q 'SELECT doc_name, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_name IS NOT NULL GROUP BY doc_name ORDER BY d, doc_name LIMIT 5'
 EXPLAIN (COSTS OFF) :q;
 SELECT * FROM vdp_compare(:'q');
 SELECT * FROM vdp_vector_search(:'q');
 
 -- A uuid key.
-\set q 'SELECT doc_uuid, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp GROUP BY doc_uuid ORDER BY d, doc_uuid LIMIT 5'
+\set q 'SELECT doc_uuid, MIN(vec <-> ''[1,0,0]'') AS d FROM vdp WHERE doc_uuid IS NOT NULL GROUP BY doc_uuid ORDER BY d, doc_uuid LIMIT 5'
 EXPLAIN (COSTS OFF) :q;
 SELECT * FROM vdp_compare(:'q');
 SELECT * FROM vdp_vector_search(:'q');
@@ -139,8 +181,12 @@ CREATE TABLE vdj (
 );
 CREATE INDEX vdj_idx ON vdj USING paradedb (id, doc_id, vec vector_l2_ops);
 SET paradedb.global_mutable_segment_rows = 0;
-INSERT INTO vdj SELECT k, k, format('[1,%s,0]', k / 100.0)::vector FROM generate_series(1, 30) k;
-INSERT INTO vdj SELECT 100 + k, k, format('[1,%s,0.5]', k / 100.0)::vector FROM generate_series(1, 30) k;
+INSERT INTO vdj
+SELECT k, k, format('[1,%s,0]', k / 100.0)::vector FROM generate_series(1, 30) k
+UNION ALL SELECT 0, NULL, '[1,0,0]'::vecto
```

---

### Incident Patch 3: `67b7d7d4` (2026-12-15)
**Commit Message**: fix: preserve indexed expression values across scans (#7531)

# Ticket(s) Closed

- Closes #7054
- Supersedes #7423 and addresses its review feedback.

## What

Preserve PostgreSQL's computed values when reading indexed text
expressions. New indexes on `lower(text)` keep the PostgreSQL result
unchanged. Existing or explicitly normalized computed-expression indexes
fall back to PostgreSQL evaluation across Base, Join, and Aggregate
scans. Text range pushdown also declines fields whose columnar
normalizer changes their values.

## Why

Under C collation, PostgreSQL leaves `Å` unchanged in `lower(text)`,
while Unicode lowercasing changes it to `å`. Applying both
transformations reverses the expected order of `Å` and `ä`, can select
the wrong row with `LIMIT 1`, can merge the distinct `Å` and `å` groups,
and can return incorrect range-filter matches.

## How

- Remove the inferred lowercase columnar normalizer and reject
value-changing normalization in the shared computed-expression resolver.
Explicit normalizer settings are retained.
- Match plain columns by their heap identity, rather than confusing a
computed expression's name with its source column.
- In the planner hook, only matc

**File**: `docs/project/changelog/unreleased/7531.breaking.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: breaking
+---
+
+- Indexes on unaliased `lower(text)` expressions no longer infer a Unicode lowercase columnar normalizer. Existing indexes with the inferred normalizer fall back to PostgreSQL evaluation and lose Top K, join, and aggregate optimizations on these expressions until rebuilt with `REINDEX`. Inspect `SELECT name, normalizer FROM paradedb.schema('<index>');` for `lowercase` fields and check the index definition for `lower(text)` expressions to identify affected indexes. Explicitly configured normalizers are retained; changing them requires recreating the index (#7054).
```

**File**: `docs/project/changelog/unreleased/7531.stability.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: stability
+---
+
+- Fixed incorrect sorting, grouping, and range filtering of indexed text expressions when their columnar values apply additional normalization. Base, join, and aggregate scans now fall back to PostgreSQL evaluation for these expressions, including indexes created before the upgrade (#7054).
```

**File**: `pg_search/tests/pg_regress/expected/issue_4028.out` (modified, +1/-1)
```diff
@@ -15,7 +15,7 @@ SELECT * FROM pdb.schema('test_bm25');
     name     | field_type | stored | indexed | fast | fieldnorms | expand_dots |               tokenizer                | record | normalizer 
 -------------+------------+--------+---------+------+------------+-------------+----------------------------------------+--------+------------
  ctid        | U64        | f      | t       | t    | f          |             |                                        |        | 
- description | Str        | f      | t       | t    | f          |             | literal_normalized[ascii_folding=true] | basic  | lowercase
+ description | Str        | f      | t       | t    | f          |             | literal_normalized[ascii_folding=true] | basic  | raw
  id          | I64        | f      | t       | t    | f          |             |                                        |        | 
 (3 rows)
 
```

**File**: `pg_search/tests/pg_regress/expected/issue_7054.out` (added, +802/-0)
```diff
@@ -0,0 +1,802 @@
+\i common/common_setup.sql
+CREATE EXTENSION IF NOT EXISTS pg_search;
+-- Disable parallel workers to avoid differences in plans
+SET max_parallel_workers_per_gather = 0;
+SET enable_indexscan to OFF;
+SET paradedb.enable_columnar_exec = true;
+SET paradedb.planner_warnings = 'off';
+CREATE TABLE issue_7054 (
+    id integer PRIMARY KEY,
+    body text,
+    category text COLLATE "C"
+);
+INSERT INTO issue_7054 VALUES (1, 'wireless', 'ä'), (2, 'wireless', 'Å');
+CREATE FUNCTION pg_temp.check_7054_order(sort_by text, k integer)
+RETURNS TABLE (custom_ids integer[], postgres_ids integer[], topk boolean)
+LANGUAGE plpgsql AS $$
+DECLARE
+    query text := format(
+        'SELECT id FROM issue_7054 WHERE body ||| %L ORDER BY %s LIMIT %s',
+        'wireless', sort_by, k
+    );
+    plan json;
+BEGIN
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    EXECUTE 'EXPLAIN (FORMAT JSON, COSTS OFF) ' || query INTO plan;
+    topk := plan::text LIKE '%TopKScanExecState%';
+    EXECUTE 'SELECT ARRAY(' || query || ')' INTO custom_ids;
+    PERFORM set_config('paradedb.enable_custom_scan', 'off', true);
+    EXECUTE 'SELECT ARRAY(' || query || ')' INTO postgres_ids;
+    IF custom_ids IS DISTINCT FROM postgres_ids THEN
+        RAISE EXCEPTION 'custom scan returned %, PostgreSQL returned %', custom_ids, postgres_ids;
+    END IF;
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    RETURN NEXT;
+END;
+$$;
+CREATE FUNCTION pg_temp.check_7054_query(query text)
+RETURNS jsonb LANGUAGE plpgsql AS $$
+DECLARE
+    custom_rows jsonb;
+    postgres_rows jsonb;
+BEGIN
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_join_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_aggregate_custom_scan', 'on', true);
+    EXECUTE 'SELECT jsonb_agg(to_jsonb(q)) FROM (' || query || ') q' INTO custom_rows;
+    PERFORM set_config('paradedb.enable_custom_scan', 'off', true);
+    PERFORM set_config('paradedb.enable_join_custom_scan', 'off', true);
+    PERFORM set_config('paradedb.enable_aggregate_custom_scan', 'off', true);
+    EXECUTE 'SELECT jsonb_agg(to_jsonb(q)) FROM (' || query || ') q' INTO postgres_rows;
+    IF custom_rows IS DISTINCT FROM postgres_rows THEN
+        RAISE EXCEPTION 'custom scans returned %, PostgreSQL returned %', custom_rows, postgres_rows;
+    END IF;
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_join_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_aggregate_custom_scan', 'on', true);
+    RETURN custom_rows;
+END;
+$$;
+CREATE TABLE issue_7054_other (id integer PRIMARY KEY, bug_id integer, note text);
+INSERT INTO issue_7054_other VALUES (1, 1, 'wireless'), (2, 2, 'wireless'), (3, 3, 'wireless');
+CREATE INDEX issue_7054_other_idx ON issue_7054_other USING paradedb (id, bug_id, note);
+CREATE INDEX issue_7054_idx ON issue_7054 USING paradedb (
+    id, body, (lower(category)::pdb.literal)
+);
+EXPLAIN (COSTS OFF)
+SELECT id FROM issue_7054 WHERE body ||| 'wireless'
+ORDER BY lower(category) COLLATE "C", id LIMIT 2;
+                                                                                             QUERY PLAN                                                                                              
+-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+ Limit
+   ->  Custom Scan (ParadeDB Base Scan) on issue_7054
+         Table: issue_7054
+         Index: issue_7054_idx
+         Exec Method: TopKScanExecState
+         Scores: false
+            TopK Order By: category asc, id asc
+            TopK Limit: 2
+         Tantivy Query: {"with_index":{"query":{"match":{"field":"body","value":"wireless","tokenizer":null,"distance":null,"transposition_cost_one":null,"prefix":null,"conjunction_mode":false}}}}
+(9 rows)
+
+SELECT * FROM pg_temp.check_7054_order('lower(category) COLLATE "C", id', 2);
+ custom_ids | postgres_ids | topk 
+------------+--------------+------
+ {2,1}      | {2,1}        | t
+(1 row)
+
+SELECT * FROM pg_temp.check_7054_order('lower(category) COLLATE "C", id', 1);
+ custom_ids | postgres_ids | topk 
+------------+--------------+------
+ {2}        | {2}          | t
+(1 row)
+
+SELECT * FROM pg_temp.check_7054_order('lower(category) COLLATE "C" DESC, id', 2);
+ custom_ids | postgres_ids | topk 
+------------+--------------+------
+ {1,2}      | {1,2}        | t
+(1 row)
+
+EXPLAIN (COSTS OFF)
+SELECT id FROM issue_7054
+WHERE body ||| 'wireless' AND lower(category) >= 'ä' ORDER BY id;
+                                                                                                                                                 QUERY PLAN                                                                                    
```

**File**: `pg_search/tests/pg_regress/expected/tokenizer-indexed-expressions-require-tokenizer.out` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ SELECT * FROM pdb.schema('idxexpr') ORDER BY name;
 ------+------------+--------+---------+------+------------+-------------+--------------------------+--------+------------
  ctid | U64        | f      | t       | t    | f          |             |                          |        | 
  id   | I64        | f      | t       | t    | f          |             |                          |        | 
- t    | Str        | f      | t       | t    | f          |             | keyword[lowercase=false] | basic  | lowercase
+ t    | Str        | f      | t       | t    | f          |             | keyword[lowercase=false] | basic  | raw
 (3 rows)
 
 SELECT * FROM expr WHERE lower(t) &&& 'This is a TEST';
```

**File**: `pg_search/tests/pg_regress/sql/issue_7054.sql` (added, +355/-0)
```diff
@@ -0,0 +1,355 @@
+\i common/common_setup.sql
+
+SET paradedb.planner_warnings = 'off';
+
+CREATE TABLE issue_7054 (
+    id integer PRIMARY KEY,
+    body text,
+    category text COLLATE "C"
+);
+INSERT INTO issue_7054 VALUES (1, 'wireless', 'ä'), (2, 'wireless', 'Å');
+
+CREATE FUNCTION pg_temp.check_7054_order(sort_by text, k integer)
+RETURNS TABLE (custom_ids integer[], postgres_ids integer[], topk boolean)
+LANGUAGE plpgsql AS $$
+DECLARE
+    query text := format(
+        'SELECT id FROM issue_7054 WHERE body ||| %L ORDER BY %s LIMIT %s',
+        'wireless', sort_by, k
+    );
+    plan json;
+BEGIN
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    EXECUTE 'EXPLAIN (FORMAT JSON, COSTS OFF) ' || query INTO plan;
+    topk := plan::text LIKE '%TopKScanExecState%';
+    EXECUTE 'SELECT ARRAY(' || query || ')' INTO custom_ids;
+    PERFORM set_config('paradedb.enable_custom_scan', 'off', true);
+    EXECUTE 'SELECT ARRAY(' || query || ')' INTO postgres_ids;
+    IF custom_ids IS DISTINCT FROM postgres_ids THEN
+        RAISE EXCEPTION 'custom scan returned %, PostgreSQL returned %', custom_ids, postgres_ids;
+    END IF;
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    RETURN NEXT;
+END;
+$$;
+
+CREATE FUNCTION pg_temp.check_7054_query(query text)
+RETURNS jsonb LANGUAGE plpgsql AS $$
+DECLARE
+    custom_rows jsonb;
+    postgres_rows jsonb;
+BEGIN
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_join_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_aggregate_custom_scan', 'on', true);
+    EXECUTE 'SELECT jsonb_agg(to_jsonb(q)) FROM (' || query || ') q' INTO custom_rows;
+    PERFORM set_config('paradedb.enable_custom_scan', 'off', true);
+    PERFORM set_config('paradedb.enable_join_custom_scan', 'off', true);
+    PERFORM set_config('paradedb.enable_aggregate_custom_scan', 'off', true);
+    EXECUTE 'SELECT jsonb_agg(to_jsonb(q)) FROM (' || query || ') q' INTO postgres_rows;
+    IF custom_rows IS DISTINCT FROM postgres_rows THEN
+        RAISE EXCEPTION 'custom scans returned %, PostgreSQL returned %', custom_rows, postgres_rows;
+    END IF;
+    PERFORM set_config('paradedb.enable_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_join_custom_scan', 'on', true);
+    PERFORM set_config('paradedb.enable_aggregate_custom_scan', 'on', true);
+    RETURN custom_rows;
+END;
+$$;
+
+CREATE TABLE issue_7054_other (id integer PRIMARY KEY, bug_id integer, note text);
+INSERT INTO issue_7054_other VALUES (1, 1, 'wireless'), (2, 2, 'wireless'), (3, 3, 'wireless');
+CREATE INDEX issue_7054_other_idx ON issue_7054_other USING paradedb (id, bug_id, note);
+
+CREATE INDEX issue_7054_idx ON issue_7054 USING paradedb (
+    id, body, (lower(category)::pdb.literal)
+);
+EXPLAIN (COSTS OFF)
+SELECT id FROM issue_7054 WHERE body ||| 'wireless'
+ORDER BY lower(category) COLLATE "C", id LIMIT 2;
+SELECT * FROM pg_temp.check_7054_order('lower(category) COLLATE "C", id', 2);
+SELECT * FROM pg_temp.check_7054_order('lower(category) COLLATE "C", id', 1);
+SELECT * FROM pg_temp.check_7054_order('lower(category) COLLATE "C" DESC, id', 2);
+EXPLAIN (COSTS OFF)
+SELECT id FROM issue_7054
+WHERE body ||| 'wireless' AND lower(category) >= 'ä' ORDER BY id;
+SELECT pg_temp.check_7054_query($q$
+    SELECT id FROM issue_7054
+    WHERE body ||| 'wireless' AND lower(category) >= 'ä' ORDER BY id
+$q$);
+
+
+EXPLAIN (COSTS OFF)
+SELECT id, count(*) OVER () AS total
+FROM issue_7054
+WHERE body ||| 'wireless'
+ORDER BY lower(category), id
+LIMIT 1;
+SELECT id, count(*) OVER () AS total
+FROM issue_7054
+WHERE body ||| 'wireless'
+ORDER BY lower(category), id
+LIMIT 1;
+
+INSERT INTO issue_7054 VALUES (3, 'wireless', 'a'), (4, 'wireless', 'Z');
+SELECT * FROM pg_temp.check_7054_order('category COLLATE "C", id', 4);
+SELECT pg_temp.check_7054_query($q$
+    SELECT id FROM issue_7054
+    WHERE body ||| 'wireless' AND category >= 'a' ORDER BY id
+$q$);
+DELETE FROM issue_7054 WHERE id > 2;
+INSERT INTO issue_7054 VALUES (3, 'wireless', 'å');
+DROP INDEX issue_7054_idx;
+
+CREATE INDEX issue_7054_idx ON issue_7054 USING paradedb (
+    id, body, (lower(category)::pdb.literal('alias=lower_category'))
+);
+EXPLAIN (COSTS OFF)
+SELECT id FROM issue_7054 WHERE body ||| 'wireless'
+ORDER BY lower(category) COLLATE "C", id LIMIT 2;
+SELECT * FROM pg_temp.check_7054_order('lower(category) COLLATE "C", id', 2);
+INSERT INTO issue_7054 VALUES (4, 'wireless', 'Z');
+SELECT pg_temp.check_7054_query($q$
+    SELECT id FROM issue_7054
+    WHERE body ||| 'wireless' AND category = 'Z' ORDER BY id
+$q$);
+DELETE FROM issue_7054 WHERE id = 4;
+SELECT pg_temp.check_7054_query($q$
+    SELECT a.id, lower(a.category) AS lc
+    FROM issue_7054 a JOIN issue_7054_other b ON a.id = b.bug_id
+    WHERE a.body ||| 'wireless' AND b.note ||| 'wireless'
+    ORDER BY lower(a.category) COLLATE "C", a.id LIMIT 2
+$q$);
+SELE
```

**File**: `planner/src/postgres/customscan/orderby.rs` (modified, +43/-61)
```diff
@@ -42,6 +42,7 @@ use crate::postgres::index::is_partitioned_index;
 use crate::postgres::node::{NodeExt, WalkControl};
 use crate::postgres::rel::PgSearchRelation;
 use crate::postgres::rel_get_paradedb_index;
+use crate::postgres::search_operator_relations::translate_ancestor_expression;
 use crate::postgres::var::{
     VarContext, fieldname_from_var, find_one_fieldname, find_one_var, strip_identity_wrappers,
 };
@@ -384,34 +385,6 @@ fn extract_funcexpr_from_placeholder(
     None
 }
 
-/// Check if a varno is valid for the current relation (rti).
-///
-/// Returns true if:
-/// 1. varno matches rti (exact match)
-/// 2. varno is the parent of rti (partitioned/inheritance case)
-unsafe fn is_varno_valid_for_relation(
-    root: *mut pg_sys::PlannerInfo,
-    varno: pg_sys::Index,
-    current_rti: pg_sys::Index,
-) -> bool {
-    // 1. Exact match
-    if varno == current_rti {
-        return true;
-    }
-
-    // 2. Check if varno is parent of current_rti
-    if !(*root).append_rel_list.is_null() {
-        let append_rels = PgList::<pg_sys::AppendRelInfo>::from_pg((*root).append_rel_list);
-        for appinfo in append_rels.iter_ptr() {
-            if (*appinfo).parent_relid == varno && (*appinfo).child_relid == current_rti {
-                return true;
-            }
-        }
-    }
-
-    false
-}
-
 /// Find TargetEntry by ressortgroupref
 unsafe fn find_target_entry_by_ref(
     target_list: &PgList<pg_sys::TargetEntry>,
@@ -475,21 +448,26 @@ where
                 expr_to_analyze = funcexpr.cast();
             }
 
-            if let Some((sort_type, var, field_name_opt)) = analyze_sort_expression(
+            let Some(var) = extract_any_var_from_expr(expr_to_analyze.cast()) else {
+                continue;
+            };
+            let varno = (*var).varno as pg_sys::Index;
+            let Some(translated) = translate_ancestor_expression(
+                root,
+                expr_to_analyze.cast(),
+                varno,
+                context.heap_rti,
+            ) else {
+                continue;
+            };
+            expr_to_analyze = translated.cast();
+
+            if let Some((sort_type, _, field_name_opt)) = analyze_sort_expression(
                 expr_to_analyze.cast(),
                 VarContext::from_planner(root),
                 Some(context),
                 true,
             ) {
-                // Verify the var belongs to the correct relation (either the relation itself or its parent)
-                if !is_varno_valid_for_relation(
-                    root,
-                    (*var).varno as pg_sys::Index,
-                    context.heap_rti,
-                ) {
-                    continue;
-                }
-
                 match sort_type {
                     SortExpressionType::Score => {
                         if matches!(
@@ -507,8 +485,7 @@ where
                     }
                     SortExpressionType::Lower => {
                         if let Some(field_name) = field_name_opt
-                            && let Some(hf) =
-                                context.resolve_heap_field(ResTarget::Field(&field_name))
+                            && let Some(hf) = context.resolve_column_field(&field_name)
                             && lower_sortability_check(&hf.field)
                             && sortable_at_position(&hf.field.field_type(), pathkey_styles.len())
                         {
@@ -523,8 +500,7 @@ where
                     }
                     SortExpressionType::Raw => {
                         if let Some(field_name) = field_name_opt
-                            && let Some(hf) =
-                                context.resolve_heap_field(ResTarget::Field(&field_name))
+                            && let Some(hf) = context.resolve_column_field(&field_name)
                             && regular_sortability_check(&hf.field)
                             && sortable_at_position(&hf.field.field_type(), pathkey_styles.len())
                         {
@@ -539,10 +515,10 @@ where
                     }
                     SortExpressionType::IndexedExpression => {
                         if let Some(field_name) = field_name_opt
-                            && let Some(resolved) = context
-                                .resolve_fast_field(ResTarget::Field(&field_name), Access::Any)
-                            && let Some(field_type) = resolved.field.field_type()
-                            && sortable_at_position(field_type, pathkey_styles.len())
+                            && let Some(hf) =
+                                context.resolve_heap_field(ResTarget::Field(&field_name))
+                            && hf.field.is_raw_sortable()
+                            && sortable_at_position(&hf.field.field_type(), pathkey_styles.len())
                         {
                             pathkey_styles.push(OrderByStyle::Field {
                                 pathkey,
@@ -655,16 +631,7 @@ 
```

**File**: `planner/src/postgres/customscan/pullup.rs` (modified, +26/-13)
```diff
@@ -171,6 +171,13 @@ impl SourceContext {
         }
     }
 
+    // An unaliased computed expression can share a column's name without holding its value.
+    pub fn resolve_column_field(&self, name: &str) -> Option<ResolvedHeapField> {
+        let field = self.resolve_heap_field(ResTarget::Field(name))?;
+        let heap_name = self.get_attname(field.attno?)?;
+        (heap_name.into_inner() == field.name.root()).then_some(field)
+    }
+
     /// The zero-based heap attribute a composite field reads. A `ROW(...)` argument
     /// that is a column, plain or under a tokenizer cast, keeps the column's value.
     fn composite_field_heap_attno(&self, source: FieldSource) -> Option<usize> {
@@ -314,17 +321,23 @@ fn find_matching_fast_field(
         }
     };
 
-    let to_fast_field = |search_field: &SearchField, is_array: bool| -> Option<WhichFastField> {
-        if search_field.is_fast() {
-            return Some(WhichFastField::named(
-                search_field.field_name().to_string(),
-                search_field.field_type(),
-                FieldCardinality::from_arrayness(is_array),
-                FieldDelivery::Eager,
-            ));
-        }
-        None
-    };
+    let to_fast_field =
+        |search_field: &SearchField, data: &CategorizedFieldData| -> Option<WhichFastField> {
+            // A computed field must preserve PostgreSQL's value; a normalizer can change it.
+            if search_field.is_fast()
+                && (data.source.heap_attno().is_some()
+                    || !search_field.is_text()
+                    || search_field.is_raw_sortable())
+            {
+                return Some(WhichFastField::named(
+                    search_field.field_name().to_string(),
+                    search_field.field_type(),
+                    FieldCardinality::from_arrayness(data.is_array),
+                    FieldDelivery::Eager,
+                ));
+            }
+            None
+        };
 
     for (i, expr) in index.index_expressions().iter_ptr().enumerate() {
         if let Some(row_expr) = unsafe { row_expr_from_indexed_expr(expr) } {
@@ -351,15 +364,15 @@ fn find_matching_fast_field(
                         } if expression_idx == i && idx == field_idx
                     )
                 }) && matches_node(arg)
-                    && let Some(ff) = to_fast_field(search_field, data.is_array)
+                    && let Some(ff) = to_fast_field(search_field, data)
                 {
                     return Some((ff, data.is_json));
                 }
             }
         } else if let Some((search_field, data)) = categorized_fields.iter().find(
             |(_, data)| matches!(data.source, FieldSource::Expression { att_idx, .. } if att_idx == i),
         ) && matches_node(expr as *mut pg_sys::Node)
-            && let Some(ff) = to_fast_field(search_field, data.is_array)
+            && let Some(ff) = to_fast_field(search_field, data)
         {
             return Some((ff, data.is_json));
         }
```

#### Recent Merged Pull Requests:
- **PR #8053** (2026-12-15): test: Display final dynamic filter values in `EXPLAIN ANALYZE` output (@paradedb-github-bot[bot])
- **PR #8052** (2026-12-15): test: Display maximum score pushed down in explain analyze output (@paradedb-github-bot[bot])
- **PR #8050** (2026-12-15): perf(vector): cost parallel standalone grouped queries (@rebasedming)
- **PR #8049** (2026-12-15): chore: bump df-d snapshot and remove `HTTP2_CONNECTION_WINDOW_SIZE` (@paradedb-github-bot[bot])
- **PR #8045** (2026-12-15): fix: preserve scores under join filter pushdown (@rebasedming)
- **PR #8044** (2026-12-15): fix(vector): gate a scalar partition_by behind a GUC (@paradedb-github-bot[bot])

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

## X. discard mutable segment log entries past max_doc before appending

**RULE**:
When implementing operations in `storage/src/postgres/storage/block.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `9746aa26`: discard mutable segment log entries past max_doc before appending. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `storage/src/postgres/storage/block.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
                // The log append and the `max_doc` update below reach WAL as separate records, so a
                // crash between them leaves entries past the prefix that readers consume. Any new
                // entry appended after those would fall outside that prefix and be lost, so drop
                // them first. We hold the metadata page's exclusive lock, so no other writer can
                // be mid-append, and readers never look beyond their own prefix.
                let mut log = content.open(indexrel);
                let valid_entries =
                    self.header.max_doc as usize + content.num_deleted_docs as usize;
                unsafe {
                    log.truncate_and_add_items(valid_entries, items);
                }
    /// A crash between the log append and the `max_doc` update leaves an entry past the prefix
    /// that readers consume. Rows inserted afterwards must still land inside that prefix.
    #[pg_test]
    unsafe fn mutable_add_items_discards_entries_past_max_doc() {
        Spi::run("CREATE TABLE orphan_log (id SERIAL PRIMARY KEY, body TEXT);").unwrap();
        Spi::run("CREATE INDEX orphan_log_idx ON orphan_log USING paradedb 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
                unsafe { content.open(indexrel).add_items(items, None) };
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `9746aa26` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
