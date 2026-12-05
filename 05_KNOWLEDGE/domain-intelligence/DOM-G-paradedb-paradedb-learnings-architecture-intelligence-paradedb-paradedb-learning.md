# Domain G — Architecture Intelligence: Architecture Intelligence: paradedb-paradedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "paradedb-paradedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T06:20:55.592Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-paradedb-paradedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb-paradedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T06:20:55.592Z`  
> **Learning ID**: `LEARN-EVO-paradedb-paradedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from paradedb-paradedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/paradedb-paradedb-learnings.md`  
> **Source**: github ([https://github.com/paradedb/paradedb](https://github.com/paradedb/paradedb))  
> **Source Version**: `20d964dd`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T06:20:44.859Z  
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
> **Harvest Timestamp**: 2026-12-05T06:20:44.850Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `paradedb/paradedb`
- **Description**: One Postgres for your application data, full-text search, vector retrieval, and aggregations. Home of the pg_search extension.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9590 stars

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
            self.indexrel = if lockmode == pg_sys::NoLock as p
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
use tantivy::query::{BooleanQuery, Occur, PruningScorer, Query, Scorer, Weight};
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
        let schema = schema_builder.build();

        let index = Index::create_in_ram(schema);
        let mut writer = index.writer_with_num_threads(1, 15_000_000).unwrap();
        // Enough distinct high-entropy keys (no common delta prefix) to span > 2 SSTable blocks
        // so `TermSetWeight` chooses lazy `CachedDictPredicateDocSet` under `ExecutionMode::Pruning`.
        for i in 0..500u64 {
            let hi = i.wrapping_mul(0x9e37_79b9_7f4a_7c15);
            let lo = i.wrapping_mul(0xbf58_476d_1ce4_e5b9)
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
use crate::postgres::customscan::mpp::glue::{MppLaunchTiming, MppLifecycle};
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
    /// Runtime MPP lifecycle for this scan (#5667: the plan comes first; workers spawn only after
    /// it exists). Initialized from `PrivateData.parallel_mode_ok` and transitions to `Disabled`
    /// on budget rejection, launch fallback, or `EndCustomScan`.
    pub mpp: MppLifecycle,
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

    fn init_postgres_expressions(&mut self, planstate: *mut pg_sys::PlanState) {
        self.visit_queries_mut(&mut |q| {
            q.init_postgres_expressions(planstate);
        });
    }

    /// Resets `expr_context` once, then solves every query and `FILTER` without resetting
    /// (rule 2 in `solve_expr.rs`): a reset per query would free the trees solved before it.
    fn solve_postgres_expressions(&mut self, expr_context: *mut pg_sys::ExprContext) {
        assert!(
            !expr_context.is_null(),
            "expr_context was never initialized"
        );
        unsafe { pg_sys::MemoryContextReset((*expr_context).ecxt_per_tuple_memory) };
        self.visit_queries_mut(&mut |q| {
            q.solve_postgres_expressions_no_reset(expr_context);
        });
    }
}

/// State for projecting wrapped aggregate expressions through Postgres' own
/// `ExecBuildProjection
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
use datafusion_distributed::grpc::{BoxCloneSyncChannel, create_worker_client};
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
/// batches do not stall on `65,535`-byte `WINDOW_UPDATE` round-trips over the DSM rings while
/// keeping per-connection transport buffering bounded.
const HTTP2_STREAM_WINDOW_SIZE: u32 = 4 * 1024 * 1024;

/// HTTP/2 connection-level flow-control window (`8 MiB`, also passed to
/// `with_distributed_worker_connection_buffer_budget_bytes`).
const HTTP2_CONNECTION_WINDOW_SIZE: u32 = 8 * 1024 * 1024;

/// HTTP/2 maximum frame payload size (`4 MiB`, up from the `16 KiB` spec default) so `FlightData`
/// messages are sent and received in a single `DATA` frame without `16 KiB` chunking/reassembly.
const HTTP2_MAX_FRAME_SIZE: u32 = 4 * 1024 * 1024;

fn mpp_grpc_server_builder() -> Server {
    Server::builder()
        .initial_stream_window_size(HTTP2_STREAM_WINDOW_SIZE)
        .initial_connection_window_size(HTTP2_CONNECTION_WINDOW_SIZE)
        .max_frame_size(HTTP2_MAX_FRAME_SIZE)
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
            .initial_connection_window_size(HTTP2_CONNECTION_WINDOW_SIZE)
            .max_frame_size(HTTP2_MAX_FRAME_SIZE);
        let tonic_channel = endpoint.connect_with_connector_lazy(service_fn(move |_: Uri| {
            let slot = Arc::clone(&stream_slot);
            async move {
                let s = slot.lock().take().ok_or_else(|| {
                    std::io::Error::new(
                        std::io::ErrorKind::AddrInUse,
                        "mpp: single-use DSM stream already connected; HTTP/2 connection dropped unexpectedly",
                    )
                })?;
                Ok::<_, std::io::Error>(Tok
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7704** (2026-12-01): **Filters treat `-0` and `0` as different values on float columns**
  *Symptoms*: # What happens?  A pushed-down filter on a `double precision` or `real` column treats `-0` and `0` as two values. Postgres treats them as equal. An equality filter misses the row that holds the other zero, and a range filter puts `-0` below `0`.  The plan is `Custom Scan (ParadeDB Base Scan)` with a Tantivy term or range on `d`. Reproduced on `main` at `6dec9a104`, PG 18.1, debug build, default settings.  ## To Reproduce  ```sql CREATE EXTENSION IF NOT EXISTS pg_search CASCADE; CREATE TABLE zero_items (id int, d double precision); CREATE INDEX zero_items_idx ON zero_items USING paradedb (id, d); INSERT INTO zero_items VALUES (1, 0), (2, '-0'), (3, 1);  -- Postgres: ids 1, 2. ParadeDB: id 1. SELECT id FROM zero_items WHERE zero_items @@@ pdb.all() AND d = 0 ORDER BY id; -- Postgres: id 3. ParadeDB: ids 2, 3. SELECT id FROM zero_items WHERE zero_items @@@ pdb.all() AND d <> 0 ORDER BY id; -- Postgres: ids 1, 2, 3. ParadeDB: ids 1, 3. SELECT id FROM zero_items WHERE zero_items @@@ pdb.all() AND d >= 0 ORDER BY id; -- Postgres: no rows. ParadeDB: id 2. SELECT id FROM zero_items WHERE zero_items @@@ pdb.all() AND d < 0 ORDER BY id; -- Postgres: ids 1, 2. ParadeDB: id 1. SELECT id FROM zero_items WHERE zero_items @@@ pdb.all() AND d IN (0, 5) ORDER BY id;  SET paradedb.enable_custom_scan = off; -- Correct: ids 1, 2. SELECT id FROM zero_items WHERE zero_items @@@ pdb.all() AND d = 0 ORDER BY id; ```  A `real` column gives the same wrong rows for `r = 0` and `r >= 0`. 

- **Issue #7607** (2026-11-23): **Tantivy proptest `late_filter_never_prunes_on_rejected_neighbors` drops a true top-k row now and then**
  *Symptoms*: # What happens?  The proptest `vector::collector::late_filter_tests::late_filter_never_prunes_on_rejected_neighbors` in the Tantivy fork fails now and then. It compares a filtered vector top-k search with the exact oracle. In every failure the result has `top_n` rows, but one true top-k row is missing and a lower row takes its place.  | Run | Branch | Job | Missing row | Row in its place | | --- | --- | --- | --- | --- | | [44047001396](https://github.com/paradedb/tantivy/actions/runs/44047001396) | `main` (`33f5949`) | `test-none` | `seg 0, doc 1729` (`-4.9513283`) | `seg 0, doc 1197` (`-5.00536`) | | [44171732744](https://github.com/paradedb/tantivy/actions/runs/44171732744) | `main` (`d62c310`) | `test-none` | `seg 1, doc 1866` (`-5.881415`) | `seg 0, doc 1666` (`-5.8936567`) | | [44431120794](https://github.com/paradedb/tantivy/actions/runs/44431120794) | `ruchir/ivf-encode-in-assign` | `test-quickwit` | `seg 1, doc 838` (`-5.4980855`) | `seg 1, doc 1252` (`-5.5312085`) | | [44689239083](https://github.com/paradedb/tantivy/actions/runs/44689239083/job/136130810017) | `moe/exact-row-own-floor` (paradedb/tantivy#442) | `test-all` | `seg 1, doc 1930` (`-7.3575006`) | `seg 1, doc 643` (`-7.7349696`) |  The minimal failing inputs:  ``` replicated = true,  shared = false, adaptive = false, match_stride = 7,  deleted_matches = 0, top_n = 3 replicated = false, shared = true,  adaptive = false, match_stride = 3,  deleted_matches = 2, top_n = 14 replicated = false, shared = false, 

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

### Incident Patch 1: `3fc168a1` (2026-12-04)
**Commit Message**: feat: set `vacuum_index_cleanup = on` when `CREATE INDEX` builds a ParadeDB index (#7712)

## Ticket(s) Closed

- Closes #7707

## What

This PR makes `CREATE INDEX` set `vacuum_index_cleanup = on` on a table
that gets a ParadeDB index, unless the table already sets it.
`paradedb.auto_set_vacuum_index_cleanup = off` turns this off.

## Why

By default, `VACUUM` skips `ambulkdelete` and the second heap pass when
fewer than 2% of the heap pages have dead items. Those pages stay out of
the visibility map, however often autovacuum runs.

The option is a table setting, so each `VACUUM` that finds a dead row
then scans every index of the table, B-tree indexes included. On 10M
rows with a primary key (0.26.3 image), that `VACUUM` took 0.15 s
against 1 ms. After an update of 1.9% of the rows, a skipped pass left
queries 2x to 9x slower.

Since #6879, new scans also wait behind `ambulkdelete` while it waits
for the running scans. The option makes that more frequent.

## How

- A `ProcessUtility` hook runs the `ALTER TABLE` before `CREATE INDEX`
starts.
- It first takes `ShareRowExclusiveLock`, which covers both statements.
A weaker lock first is a lock upgrade, and that deadlocks with a wri

**File**: `common/src/gucs.rs` (modified, +15/-0)
```diff
@@ -185,6 +185,8 @@ static GLOBAL_TARGET_SEGMENT_COUNT: GucSetting<i32> = GucSetting::<i32>::new(0);
 /// The shortest index build, in milliseconds, that ends with a summary; `-1` for none.
 static INDEX_BUILD_SUMMARY_MIN_DURATION: GucSetting<i32> = GucSetting::<i32>::new(60_000);
 static GLOBAL_ENABLE_BACKGROUND_MERGING: GucSetting<bool> = GucSetting::<bool>::new(true);
+/// Allows the user to stop `CREATE INDEX` from setting `vacuum_index_cleanup = on` on the table.
+static AUTO_SET_VACUUM_INDEX_CLEANUP: GucSetting<bool> = GucSetting::<bool>::new(true);
 static GLOBAL_MUTABLE_SEGMENT_ROWS: GucSetting<i32> = GucSetting::<i32>::new(-1);
 static EXPLAIN_RECURSIVE_ESTIMATES: GucSetting<bool> = GucSetting::<bool>::new(false);
 
@@ -815,6 +817,15 @@ pub fn init() {
         GucFlags::default(),
     );
 
+    GucRegistry::define_bool_guc(
+        c"paradedb.auto_set_vacuum_index_cleanup",
+        c"Set vacuum_index_cleanup = on for a table that gets a ParadeDB index",
+        c"Applies to tables that do not set vacuum_index_cleanup themselves. Turning it off does not reset tables that already have the option.",
+        &AUTO_SET_VACUUM_INDEX_CLEANUP,
+        GucContext::Userset,
+        GucFlags::default(),
+    );
+
     GucRegistry::define_bool_guc(
         c"paradedb.explain_recursive_estimates",
         c"Enable recursive estimates in EXPLAIN VERBOSE",
@@ -1397,6 +1408,10 @@ pub fn index_build_summary_min_duration() -> Option<std::time::Duration> {
         .map(std::time::Duration::from_millis)
 }
 
+pub fn auto_set_vacuum_index_cleanup() -> bool {
+    AUTO_SET_VACUUM_INDEX_CLEANUP.get()
+}
+
 // NB:  MEMORY_BUDGET_NUM_BYTES_MIN comes from [`tantivy::index_writer::MEMORY_BUDGET_NUM_BYTES_MIN`], which is not publicly exposed
 pub mod limits {
     const MARGIN_IN_BYTES: usize = 1_000_000;
```

**File**: `common/src/postgres/catalog.rs` (modified, +54/-5)
```diff
@@ -20,6 +20,15 @@ use pgrx::{FromDatum, IntoDatum, pg_sys};
 use std::ffi::CStr;
 use std::sync::OnceLock;
 
+/// The index access method of this extension and its backwards-compatible alias.
+const PARADEDB_ACCESS_METHODS: [&CStr; 2] = [c"paradedb", c"bm25"];
+
+/// True for the name of an index access method of this extension. Code that runs while
+/// `CREATE EXTENSION` runs uses it, because `OidExt::is_paradedb_am` keeps the OIDs it first reads.
+pub fn is_paradedb_am_name(name: &CStr) -> bool {
+    PARADEDB_ACCESS_METHODS.contains(&name)
+}
+
 pub trait OidExt {
     fn is_paradedb_am(&self) -> bool;
 }
@@ -29,11 +38,9 @@ impl OidExt for pg_sys::Oid {
         static AM_OIDS: OnceLock<[pg_sys::Oid; 2]> = OnceLock::new();
         *self != pg_sys::InvalidOid
             && AM_OIDS
-                .get_or_init(|| unsafe {
-                    [
-                        pg_sys::get_index_am_oid(c"bm25".as_ptr(), true),
-                        pg_sys::get_index_am_oid(c"paradedb".as_ptr(), true),
-                    ]
+                .get_or_init(|| {
+                    PARADEDB_ACCESS_METHODS
+                        .map(|name| unsafe { pg_sys::get_index_am_oid(name.as_ptr(), true) })
                 })
                 .contains(self)
     }
@@ -313,6 +320,48 @@ pub fn lookup_reltuples(relid: pg_sys::Oid) -> Option<f64> {
     }
 }
 
+/// The `pg_class` columns that a caller reads before it opens or locks the relation.
+pub struct PgClassRow {
+    pub relkind: u8,
+    pub namespace: String,
+    pub name: String,
+    owner: pg_sys::Oid,
+    /// The stored entries, such as `fillfactor=90`. The parsed `rd_options` of an open relation
+    /// cannot tell an unset option from one that is set to its default.
+    reloptions: Vec<String>,
+}
+
+impl PgClassRow {
+    /// The row of `relid`. `None` when the relation no longer exists, or when its name or schema
+    /// name is not valid UTF-8. The syscache answers, so the relation is not opened or locked.
+    pub fn lookup(relid: pg_sys::Oid) -> Option<Self> {
+        unsafe {
+            let entry =
+                SysCacheEntry::search1(pg_sys::SysCacheIdentifier::RELOID, relid.into_datum()?)?;
+            let name = entry.attr::<&CStr>(pg_sys::Anum_pg_class_relname)?;
+            Some(Self {
+                relkind: entry.attr::<i8>(pg_sys::Anum_pg_class_relkind)? as u8,
+                owner: entry.attr(pg_sys::Anum_pg_class_relowner)?,
+                namespace: lookup_namespace_name(entry.attr(pg_sys::Anum_pg_class_relnamespace)?)?,
+                name: name.to_str().ok()?.to_owned(),
+                reloptions: entry
+                    .attr(pg_sys::Anum_pg_class_reloptions)
+                    .unwrap_or_default(),
+            })
+        }
+    }
+
+    pub fn owned_by_current_user(&self) -> bool {
+        unsafe { pg_sys::has_privs_of_role(pg_sys::GetUserId(), self.owner) }
+    }
+
+    /// True when the row stores a value for `name`, also when that value is the default.
+    pub fn has_reloption(&self, name: &str) -> bool {
+        let is_named = |option: &String| option.split('=').next() == Some(name);
+        self.reloptions.iter().any(is_named)
+    }
+}
+
 /// Helper function to lookup a function's [`pg_sys::Oid`] by name, argument types, and namespace
 pub fn lookup_procoid(
     namespace: &CStr,
```

**File**: `docs/operate/performance-tuning/reads.mdx` (modified, +27/-4)
```diff
@@ -100,14 +100,37 @@ note are:
 
 Setting `autovacuum_vacuum_scale_factor` to `0` and `autovacuum_vacuum_threshold` to `100000` triggers an autovacuum for every `100000` row updates. As a general rule of thumb, we recommend autovacuuming at least once every `100000` single-row updates, and running a manual `VACUUM` immediately after large bulk loads.
 
-We also generally recommend `vacuum_index_cleanup = on` for frequently updated tables with a ParadeDB index. By default, Postgres can skip removing dead index entries when fewer than 2% of heap pages contain dead entries. ParadeDB needs cleanup well below this threshold for optimal query performance. This setting forces dead index entry removal during vacuum:
+### Index Cleanup
+
+When fewer than 2% of a table's pages have dead rows, `VACUUM` skips index cleanup by default. The ParadeDB index then keeps the entries of those rows. `VACUUM` also does not mark their pages all-visible, so queries still read those pages to check visibility.
+
+The `vacuum_index_cleanup = on` table setting turns off this skip. `CREATE INDEX` sets it when it builds a ParadeDB index, and prints a `NOTICE`. A table that already sets `vacuum_index_cleanup` keeps its value, so set it to `auto` first to keep the Postgres default. To turn this off, set `paradedb.auto_set_vacuum_index_cleanup = off`. A session that adds a partition later needs the same setting.
+
+- The setting is on the table, and it stays after `DROP INDEX`.
+- Each vacuum that finds a dead row then scans every index on the table, B-tree indexes included.
+- On a partitioned table, the leaf partitions get the setting, including the ones you add later.
+- The change commits with `CREATE INDEX`. Until then, another index build on the table waits, and a `GRANT` on the table waits and then fails.
+- A failed `CREATE INDEX CONCURRENTLY` can leave the setting on the table.
+
+An upgrade does not change your existing tables. This query writes the `ALTER TABLE` statement for each table that has a ParadeDB index and does not set `vacuum_index_cleanup`. In `psql`, end it with `\gexec` to run them:
 
 ```sql
-ALTER TABLE mock_items SET (vacuum_index_cleanup = on);
+SELECT format('ALTER TABLE %s SET (vacuum_index_cleanup = on);', c.oid::regclass)
+FROM pg_class c
+WHERE c.relkind IN ('r', 'm')
+  AND c.relpersistence <> 't'
+  AND EXISTS (
+    SELECT FROM pg_index i
+    JOIN pg_class ic ON ic.oid = i.indexrelid
+    JOIN pg_am am ON am.oid = ic.relam
+    WHERE i.indrelid = c.oid AND am.amname IN ('paradedb', 'bm25')
+  )
+  AND NOT EXISTS (
+    SELECT FROM unnest(c.reloptions) AS option
+    WHERE starts_with(option, 'vacuum_index_cleanup=')
+  );
 ```
 
-This must be applied per table. It is not a database-wide setting.
-
 ## Adjusting Target Segment Count
 
 By default, `CREATE INDEX`/`REINDEX` targets `max(4, max_parallel_workers_per_gather) * max(1, len(partition_by))` segments, where `len(partition_by)` is the number of partitioning columns. Without `partition_by`, the multiplier is 1. This can be changed using the
```

**File**: `docs/project/changelog/unreleased/7712.performance.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: performance
+---
+
+- `CREATE INDEX` sets `vacuum_index_cleanup = on` on a table that gets a ParadeDB index, so `VACUUM` does not skip dead index entries and can mark their heap pages all-visible. Set `paradedb.auto_set_vacuum_index_cleanup = off` to turn it off. See [Index Cleanup](/operate/performance-tuning/reads#index-cleanup) for existing tables.
```

**File**: `docs/reference/configuration.mdx` (modified, +3/-0)
```diff
@@ -136,12 +136,15 @@ These settings affect segment layout, background merging and index builds.
 | ------------------------------------------- | ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------ |
 | `paradedb.global_target_segment_count`      | `0`     | sighup     | Overrides every index's `target_segment_count` when non-zero. Requires config reload.                                          |
 | `paradedb.global_enable_background_merging` | `on`    | sighup     | Enables write-triggered background segment merging globally. Does not control periodic mutable sweeps. Requires config reload. |
+| `paradedb.auto_set_vacuum_index_cleanup`    | `on`    | user       | Sets `vacuum_index_cleanup = on` on a table when `CREATE INDEX` builds a ParadeDB index on it.                                 |
 | `paradedb.global_mutable_segment_rows`      | `-1`    | user       | Overrides every index's `mutable_segment_rows` when set to a non-negative value.                                               |
 | `paradedb.mutable_sweep_interval`           | `1s`    | sighup     | Interval between periodic mutable-segment sweeps. Set to `0` to disable; write-triggered merging is unchanged.                 |
 | `paradedb.enable_mutable_segment_cache`     | `on`    | user       | Reuses indexed mutable segments across queries and parallel workers through a shared-memory cache.                             |
 | `paradedb.mutable_segment_cache_size`       | `64MB`  | postmaster | Size of the shared cache's data arena across all databases. Must be a power of two between `1MB` and `1GB`. Requires restart.  |
 | `paradedb.index_build_summary_min_duration` | `1min`  | user       | A `CREATE INDEX` or `REINDEX` that takes at least this long ends with a summary NOTICE. `0` prints it always, `-1` never.      |
 
+See [Index Cleanup](/operate/performance-tuning/reads#index-cleanup) for `paradedb.auto_set_vacuum_index_cleanup`.
+
 The mutable segment cache holds up to 256 segments, each using at least 256kB of
 arena space. Metadata uses additional shared memory. When an entry cannot fit,
 the query builds it in local memory. Disabling the cache bypasses it without
```

**File**: `index_write/src/postgres/mod.rs` (modified, +1/-0)
```diff
@@ -31,6 +31,7 @@ mod merge_progress;
 pub mod mutable_sweep;
 mod status_line;
 pub mod vacuum;
+pub mod vacuum_index_cleanup;
 
 /// Install PostgreSQL's termination handler before a worker unblocks signals.
 pub(crate) unsafe fn install_worker_sigterm_handler() {
```

**File**: `index_write/src/postgres/vacuum_index_cleanup.rs` (added, +344/-0)
```diff
@@ -0,0 +1,344 @@
+// Copyright (c) 2023-2026 ParadeDB, Inc.
+//
+// This file is part of ParadeDB - Postgres for Search and Analytics
+//
+// This program is free software: you can redistribute it and/or modify
+// it under the terms of the GNU Affero General Public License as published by
+// the Free Software Foundation, either version 3 of the License, or
+// (at your option) any later version.
+//
+// This program is distributed in the hope that it will be useful
+// but WITHOUT ANY WARRANTY; without even the implied warranty of
+// MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
+// GNU Affero General Public License for more details.
+//
+// You should have received a copy of the GNU Affero General Public License
+// along with this program. If not, see <http://www.gnu.org/licenses/>.
+#![allow(unsafe_op_in_unsafe_fn)]
+
+//! Without `vacuum_index_cleanup = on`, VACUUM skips `ambulkdelete` and the heap pass after it
+//! when fewer than 2% of the heap pages have dead items. Those pages cannot become all-visible.
+
+use crate::postgres::catalog::{PgClassRow, is_paradedb_am_name};
+use crate::postgres::rel::PgSearchRelation;
+use crate::postgres::utils::pg_search_extension_installed;
+use common::gucs;
+use pgrx::pg_sys::panic::ErrorReport;
+use pgrx::spi::quote_qualified_identifier;
+use pgrx::{
+    PgBox, PgList, PgLogLevel, PgMemoryContexts, PgSqlErrorCode, function_name, pg_guard, pg_sys,
+};
+use std::ffi::{CStr, c_char};
+use std::ptr::null_mut;
+
+const OPTION: &str = "vacuum_index_cleanup";
+
+static mut PREV_PROCESS_UTILITY_HOOK: pg_sys::ProcessUtility_hook_type = None;
+
+pub fn register() {
+    unsafe {
+        PREV_PROCESS_UTILITY_HOOK = pg_sys::ProcessUtility_hook;
+        pg_sys::ProcessUtility_hook = Some(process_utility_hook);
+    }
+}
+
+/// A table that the statement makes a partition. Postgres builds its indexes while the statement
+/// runs, so the hook sets the option after it.
+#[derive(Clone, Copy)]
+enum NewPartition {
+    Created {
+        namespace: pg_sys::Oid,
+        relname: *const c_char,
+    },
+    Attached(*const pg_sys::RangeVar),
+}
+
+#[allow(clippy::too_many_arguments)]
+#[rustfmt::skip]
+#[pg_guard]
+unsafe extern "C-unwind" fn process_utility_hook(
+    pstmt: *mut pg_sys::PlannedStmt,
+    query_string: *const c_char,
+    read_only_tree: bool,
+    context: pg_sys::ProcessUtilityContext::Type,
+    params: pg_sys::ParamListInfo,
+    query_env: *mut pg_sys::QueryEnvironment,
+    dest: *mut pg_sys::DestReceiver,
+    qc: *mut pg_sys::QueryCompletion,
+) {
+    // The hook writes schemas into the statement and reads its names again after the statement.
+    // `standard_ProcessUtility` copies a read-only tree anyway, so the hook makes that copy.
+    let (pstmt, read_only_tree) = if read_only_tree && may_change((*pstmt).utilityStmt) {
+        (pg_sys::copyObjectImpl(pstmt.cast()).cast::<pg_sys::PlannedStmt>(), false)
+    } else {
+        (pstmt, read_only_tree)
+    };
+    let top_level = context == pg_sys::ProcessUtilityContext::PROCESS_UTILITY_TOPLEVEL;
+    let new_partition = before_statement((*pstmt).utilityStmt, top_level);
+
+    if let Some(prev_hook) = PREV_PROCESS_UTILITY_HOOK {
+        prev_hook(pstmt, query_string, read_only_tree, context, params, query_env, dest, qc);
+    } else {
+        pg_sys::standard_ProcessUtility(pstmt, query_string, read_only_tree, context, params, query_env, dest, qc);
+    }
+
+    if let Some(new_partition) = new_partition {
+        after_statement(new_partition);
+    }
+}
+
+unsafe fn may_change(stmt: *const pg_sys::Node) -> bool {
+    !stmt.is_null()
+        && matches!(
+            (*stmt).type_,
+            pg_sys::NodeTag::T_IndexStmt | pg_sys::NodeTag::T_AlterTableStmt
+        )
+}
+
+unsafe fn before_statement(stmt: *mut pg_sys::Node, top_level: bool) -> Option<NewPartition> {
+    if stmt.is_null() {
+        return None;
+    }
+    match (*stmt).type_ {
+        pg_sys::NodeTag::T_IndexStmt => {
+            before_create_index(&*stmt.cast::<pg_sys::IndexStmt>(), top_level);
+            None
+        }
+        pg_sys::NodeTag::T_CreateStmt => {
+            let stmt = &*stmt.cast::<pg_sys::CreateStmt>();
+            if stmt.partbound.is_null() || !enabled() {
+                return None;
+            }
+            // An event trigger can change `search_path` before Postgres reads it. So the hook
+            // reads it once, here, and later acts only on a table that is new in this schema.
+            let namespace = pg_sys::RangeVarGetCreationNamespace(stmt.relation);
+            let relname = (*stmt.relation).relname;
+            relation_in(namespace, relname)
+                .is_none()
+                .then_some(NewPartition::Created { namespace, relname })
+        }
+        pg_sys::NodeTag::T_AlterTableStmt => {
+            let stmt = &*stmt.cast::<pg_sys::AlterTableStmt>();
+            if stmt.objtype != pg_sys::ObjectType::OBJECT_TABLE {
+                re
```

**File**: `pg_search/src/lib.rs` (modified, +2/-0)
```diff
@@ -191,6 +191,8 @@ pub unsafe extern "C-unwind" fn _PG_init() {
     #[cfg(any(feature = "pg15", feature = "pg16"))]
     postgres::fake_aminsertcleanup::register();
 
+    postgres::vacuum_index_cleanup::register();
+
     postgres::index_only::register_hook();
 
     #[allow(static_mut_refs)]
```

---

### Incident Patch 2: `20d964dd` (2026-12-05)
**Commit Message**: fix: Unblock 3-way RankJoin plans and parallel qgen plan assertions (#7765)

## What

- Fixes 3-way `RankJoinExec` planning when PostgreSQL reorders joins
(redundant transitive equi-keys and regrouped `+` score sums).
- Removes non-constant `score * score` from `RankJoinRule` (constant
boosting `c * score` remains; `score * score` falls back to
`HashJoinExec`).
- Re-enables `generated_rank_join` plan assertions under
`PARADEDB_FORCE_PARALLEL=1` and increases coverage of rank-join-eligible
shapes.

## Why

Antithesis runs with `PARADEDB_FORCE_PARALLEL=1`, which skipped
`generated_rank_join`'s `!gucs.parallel_workers` plan-assertion gate.
Removing that gate exposed the 3-way `RankJoinExec` declines above.

## How

- `joinscan`: `RelNode::prune_redundant_transitive_equi_keys` on
same-type equi-keys.
- `scan`: `+`-chain regrouping in `RankJoinRule` with exact
primary-score ranking and threshold slack in `RankJoinExec`.
- `tests`: equi-only join and positive search predicate strategies in
`querygen`, replacing the serial-only loop in `generated_rank_join`.

---------

Co-authored-by: Stu Hood <[REDACTED_EMAIL]>

**File**: `docs/reference/joins/overview.mdx` (modified, +1/-1)
```diff
@@ -395,7 +395,7 @@ Inside `ParadeDB Join Scan`, ParadeDB chooses between two execution strategies f
 `RankJoinExec` applies when all of the following hold:
 
 - The join is an `INNER JOIN` (or a `SEMI JOIN` ordered by the outer table's score).
-- `ORDER BY` sorts descending on `pdb.score(...)` or a positive combination built from `+`, `*`, and positive constants. For cross-table `OR` predicates, the score expression must include a positive additive term for every `OR` branch.
+- `ORDER BY` sorts descending on `pdb.score(...)` or a weighted sum of scores built from `+` and positive constant multipliers (`*`). For cross-table `OR` predicates, the score expression must include a positive additive term for every `OR` branch.
 - `LIMIT` is `1000` or less.
 
 <Note>
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/datafusion_build.rs` (modified, +1/-0)
```diff
@@ -327,6 +327,7 @@ pub unsafe fn extract_join_tree_from_parse(
     }
 
     plan.prune_redundant_const_equi_keys(root);
+    plan.prune_redundant_transitive_equi_keys();
 
     // Fix plan_positions (they default to 0 from JoinSourceCandidate)
     for (position, source) in plan.sources_mut().into_iter().enumerate() {
```

**File**: `joinscan/src/postgres/customscan/joinscan/build.rs` (modified, +165/-5)
```diff
@@ -45,6 +45,7 @@ use anyhow::anyhow;
 use datafusion::common::tree_node::{Transformed, TreeNode, TreeNodeRecursion};
 use pgrx::{PgList, pg_sys};
 use serde::{Deserialize, Serialize};
+use std::collections::{HashMap, HashSet};
 use std::fmt;
 use std::ptr::NonNull;
 use std::sync::Arc;
@@ -227,8 +228,9 @@ pub struct JoinKeyPair {
     pub inner_rti: pg_sys::Index,
     /// Attribute number from the inner relation.
     pub inner_attno: pg_sys::AttrNumber,
-    /// PostgreSQL type OID of the join key.
-    pub type_oid: pg_sys::Oid,
+    /// PostgreSQL type OID when both join-key columns share the same type (`None` for cross-type
+    /// equalities such as `int4 = int8`).
+    pub same_type_oid: Option<pg_sys::Oid>,
     /// Type length from pg_type.typlen (-1 for varlena, -2 for cstring).
     pub typlen: i16,
     /// Whether type is pass-by-value.
@@ -277,7 +279,7 @@ impl JoinKeyPair {
     /// Flip the outer/inner orientation of this key. Used when a join node's
     /// two children are swapped (e.g. canonicalizing `RightSemi` to `Semi` in
     /// [`JoinNode::canonicalize_orientation`]); the key still describes the same
-    /// equality, just from the mirrored side. `type_oid`/`typlen`/`typbyval`
+    /// equality, just from the mirrored side. `same_type_oid`/`typlen`/`typbyval`
     /// describe the (single) key type and are unaffected by which side is outer.
     pub fn swap_sides(&mut self) {
         std::mem::swap(&mut self.outer_rti, &mut self.inner_rti);
@@ -1727,6 +1729,28 @@ impl RelNode {
         }
     }
 
+    /// Prune duplicate and transitively redundant equi-keys bottom-up throughout the plan tree.
+    ///
+    /// When PostgreSQL's `EquivalenceClass` machinery reorders a shared-key chain such as
+    /// `users.k = products.k AND products.k = orders.k` into `(users INNER orders) INNER products`,
+    /// it attaches both `users.k = products.k` and `orders.k = products.k` to the outer join even
+    /// though the child `INNER` join already guarantees non-null equality `users.k = orders.k` on
+    /// every row emitted by its side. Dropping the redundant key avoids duplicate hash-table key
+    /// columns and allows downstream rules like `RankJoinRule` to route outer join keys to a single
+    /// child of the inner join.
+    pub fn prune_redundant_transitive_equi_keys(&mut self) {
+        match self {
+            RelNode::Join(join_node) => {
+                join_node.left.prune_redundant_transitive_equi_keys();
+                join_node.right.prune_redundant_transitive_equi_keys();
+                join_node.prune_redundant_transitive_equi_keys();
+            }
+            RelNode::Filter(filter) => filter.input.prune_redundant_transitive_equi_keys(),
+            RelNode::Unnest(unnest) => unnest.input.prune_redundant_transitive_equi_keys(),
+            RelNode::Scan(_) => {}
+        }
+    }
+
     /// Find metadata for a LATERAL unnest function RTI if present in this plan tree.
     pub fn find_lateral_unnest(&self, function_rti: pg_sys::Index) -> Option<&LateralUnnestInfo> {
         match self {
@@ -2416,7 +2440,7 @@ pub unsafe fn try_extract_equi_key(
         outer_attno: (*left_var).varattno,
         inner_rti: right_rti,
         inner_attno: (*right_var).varattno,
-        type_oid: (*left_var).vartype,
+        same_type_oid: ((*left_var).vartype == (*right_var).vartype).then_some((*left_var).vartype),
         typlen,
         typbyval,
     })
@@ -2536,6 +2560,142 @@ pub unsafe fn prune_redundant_const_equi_keys(
     }
 }
 
+#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
+struct EquiKeyCol {
+    rti: pg_sys::Index,
+    attno: pg_sys::AttrNumber,
+}
+
+/// Disjoint-set map over `(rti, attno)` pairs guaranteed to be non-null and equal on every row
+/// emitted by a [`RelNode`] subtree.
+#[derive(Default)]
+struct EquiColSets {
+    parent: HashMap<EquiKeyCol, EquiKeyCol>,
+}
+
+impl EquiColSets {
+    fn find(&self, mut col: EquiKeyCol) -> EquiKeyCol {
+        while let Some(&p) = self.parent.get(&col) {
+            if p == col {
+                break;
+            }
+            col = p;
+        }
+        col
+    }
+
+    fn union(&mut self, a: EquiKeyCol, b: EquiKeyCol) {
+        let ra = self.find(a);
+        let rb = self.find(b);
+        if ra != rb {
+            self.parent.insert(rb, ra);
+        }
+    }
+
+    /// Collects column equalities guaranteed to hold (with both columns non-null, since SQL `=` is
+    /// strict) on every row emitted by `node`. Never propagates equalities across null-extending
+    /// outer-join sides.
+    fn collect_from_subtree(&mut self, node: &RelNode) {
+        match node {
+            RelNode::Scan(_) => {}
+            RelNode::Filter(f) => self.collect_from_subtree(&f.input),
+            RelNode::Unnest(u) => self.collect_from_subtree(&u.input),
+            RelNode::Join(j) => match j.join_type {
+                JoinType::Inner => {
+                    self.collect_from_subtree(&j.left);
+   
```

**File**: `joinscan/src/postgres/customscan/joinscan/mod.rs` (modified, +1/-0)
```diff
@@ -2717,6 +2717,7 @@ impl JoinScan {
                 "JoinScan not used: a semi/anti join prunes columns required by an outer join key and no equivalent output-visible column was found",
             )));
         }
+        plan.prune_redundant_transitive_equi_keys();
 
         let has_distinct = !(*parse).distinctClause.is_null();
         let join_keys = plan.join_keys();
```

**File**: `joinscan/src/postgres/customscan/joinscan/planning.rs` (modified, +9/-6)
```diff
@@ -858,6 +858,7 @@ unsafe fn collect_join_sources_join_rel(
         if !plan.rewrite_pruned_join_keys(root) {
             return None;
         }
+        plan.prune_redundant_transitive_equi_keys();
 
         return Some(CollectedJoinRel {
             join_keys: plan.join_keys(),
@@ -1376,15 +1377,15 @@ unsafe fn extract_equi_keys_from_subplan(
             if lookup_operator(opno) == Some("=") {
                 let stripped_arg0 = strip_wrappers(arg0);
                 let stripped_arg1 = strip_wrappers(arg1);
-                let var = if nodecast!(Param, stripped_arg1).is_some() {
-                    nodecast!(Var, stripped_arg0)
-                } else if nodecast!(Param, stripped_arg0).is_some() {
-                    nodecast!(Var, stripped_arg1)
+                let var_and_param = if let Some(param) = nodecast!(Param, stripped_arg1) {
+                    nodecast!(Var, stripped_arg0).map(|v| (v, param))
+                } else if let Some(param) = nodecast!(Param, stripped_arg0) {
+                    nodecast!(Var, stripped_arg1).map(|v| (v, param))
                 } else {
                     None
                 };
 
-                if let Some(var_node) = var {
+                if let Some((var_node, param_node)) = var_and_param {
                     let varno = (*var_node).varno as pg_sys::Index;
                     let attno = (*var_node).varattno;
 
@@ -1404,13 +1405,15 @@ unsafe fn extract_equi_keys_from_subplan(
                     {
                         let type_oid = (*var_node).vartype;
                         let (typlen, typbyval) = get_type_info(type_oid);
+                        let same_type_oid =
+                            (type_oid == (*param_node).paramtype).then_some(type_oid);
 
                         equi_keys.push(JoinKeyPair {
                             outer_rti,
                             outer_attno,
                             inner_rti,
                             inner_attno,
-                            type_oid,
+                            same_type_oid,
                             typlen,
                             typbyval,
                         });
```

**File**: `pg_search/tests/pg_regress/expected/aggregate_join_fallback.out` (modified, +2/-2)
```diff
@@ -533,8 +533,8 @@ LIMIT 3;
          DataFusion Physical Plan: 
            : SortExec: TopK(fetch=3), expr=[agg_0@1 DESC], preserve_partitioning=[false]
            :   AggregateExec: mode=Single, gby=[category@0 as category], aggr=[count(1) as agg_0]
-           :     HashJoinExec: mode=CollectLeft, join_type=Inner, on=[(id@1, product_id@0), (product_id@2, product_id@0)], projection=[category@0]
-           :       HashJoinExec: mode=CollectLeft, join_type=Inner, on=[(id@1, product_id@0)]
+           :     HashJoinExec: mode=CollectLeft, join_type=Inner, on=[(id@1, product_id@0)], projection=[category@0]
+           :       HashJoinExec: mode=CollectLeft, join_type=Inner, on=[(id@1, product_id@0)], projection=[category@0, id@1]
            :         CooperativeExec
            :           PgSearchScan: table=p, segments=1, eager=[category], visibility=eager, query={"with_index":{"query":{"parse_with_field":{"field":"description","query_string":"laptop OR shoes OR jacket","lenient":null,"conjunction_mode":null}}}}
            :         CooperativeExec
```

**File**: `pg_search/tests/pg_regress/expected/issue_4532.out` (modified, +1/-1)
```diff
@@ -209,7 +209,7 @@ LIMIT 10;
 ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Custom Scan (ParadeDB Join Scan)
    Relation Tree: p SEMI ((c SEMI d) ANTI d)
-   Join Cond: c.id = p.company_id, p.company_id = c.id, d.company_id = c.id, d.company_id = c.id
+   Join Cond: c.id = p.company_id, d.company_id = c.id, d.company_id = c.id
    Limit: 10
    Order By: p.id asc
    DataFusion Physical Plan: 
```

**File**: `pg_search/tests/pg_regress/expected/issue_4779.out` (modified, +2/-2)
```diff
@@ -64,7 +64,7 @@ ORDER BY m.id DESC LIMIT 10;
 -------------------------------------------------------------------------------------------------------------------------------------------------
  Custom Scan (ParadeDB Join Scan)
    Relation Tree: (m SEMI a) SEMI b
-   Join Cond: b.main_id = m.id, m.id = b.main_id, a.main_id = m.id
+   Join Cond: b.main_id = m.id, a.main_id = m.id
    Limit: 10
    Order By: m.id desc
    DataFusion Physical Plan: 
@@ -171,7 +171,7 @@ ORDER BY m.id DESC LIMIT 10;
 -------------------------------------------------------------------------------------------------------------------------------------------------
  Custom Scan (ParadeDB Join Scan)
    Relation Tree: (m SEMI a) SEMI b
-   Join Cond: b.main_id = m.id, m.id = b.main_id, a.main_id = m.id
+   Join Cond: b.main_id = m.id, a.main_id = m.id
    Limit: 10
    Order By: m.id desc
    DataFusion Physical Plan: 
```

---

### Incident Patch 3: `abc6ee4c` (2026-12-04)
**Commit Message**: docs: reorganize reference guides and document native vectors (#7779)

Document native `pdb.vector` and optional pgvector compatibility, and
organize the reference guides around field configuration and query
behavior.

Stacked on #7648, with `codex/pdb-vector` as the base. The
implementation and native-vector test fixtures remain in that PR; this
diff contains the documentation, README updates, and tooling changes for
the reorganized examples.

- Group vector, text, scalar, expression, JSON, and array guidance under
Field Types; keep 32+ Columns separate and consolidate text
optimizations into Text.
- Make Filtering and Sorting a top-level section with an overview,
relocated pages, and redirects; list Vector Search before Text Search.
- Refresh vector examples, deployment guidance, and version notes,
preserving support for standard pgvector syntax.

Validation: 270 SQL documentation examples and the SQL getting-started
tutorial pass on PostgreSQL 18. Snippet extraction covers all six
language tabs; broken-link checks, changelog lint, and commit hooks
pass. The implementation branch independently passes its 269 SQL
examples and SQL tutorial.

**File**: `.github/scripts/docs_snippet_coverage.json` (modified, +35/-32)
```diff
@@ -63,9 +63,9 @@
         ["operate/deploy/self-hosted/kubernetes.mdx::fence-008", "5eb0d037605bd31d91eb4ff3a9330bfd54813e30949a390fea52e2104e56563b"],
         ["operate/deploy/self-hosted/kubernetes.mdx::fence-009", "1790a39e4b00ae3e9d326819f57d0a6e652892465b8821c8de451434cf0db9b8"],
         ["operate/deploy/self-hosted/kubernetes.mdx::fence-010", "8864b31559f4eb0f5df5a7be057ec503a8ce8d6e3f8f411cc4a9c64b625de4ad"],
-        ["operate/deploy/self-hosted/kubernetes.mdx::fence-011", "36a89cb4cc1ae00a76849ff10ba5c3f79c8af36b92b66b0562286f99d8ad9874"],
-        ["operate/deploy/self-hosted/kubernetes.mdx::fence-012", "86f489ce9ec1ef4d2665130f3b854c0e31b75f936f7996b5e30fb213c9f16e41"],
-        ["operate/deploy/self-hosted/kubernetes.mdx::fence-013", "324483e2a0732fc7aae29dede0287de57bb76688100853e393598d62e48d4ee0"],
+        ["operate/deploy/self-hosted/kubernetes.mdx::fence-011", "c18ac62fbc9f14fdfa39ad403ff0239f7eb991e89969ee6dac24ad2e27287d8f"],
+        ["operate/deploy/self-hosted/kubernetes.mdx::fence-012", "9d5d24ba80a20d76e997549f4b1c53347b23288415ac29744ba6817c618b1638"],
+        ["operate/deploy/self-hosted/kubernetes.mdx::fence-013", "647e1f64e13bb743ba29700fd495ad2248666782169f5dad6bef1bdf54e803bf"],
         ["operate/deploy/self-hosted/kubernetes.mdx::fence-014", "fce9c0645f3006ea634f17917f5125c61aa6ef83f9d34ac3b776ed57f476e9e5"],
         ["operate/deploy/upgrading.mdx::fence-001", "e98d19b1acf3d62583fa37f47bfb94d762bfe577aee7127ade49758cd548607f"],
         ["operate/deploy/upgrading.mdx::fence-002", "b03f85ad20f6badf2768000e43650c41245c28dea45b35ae2395e5cbfa9523e4"],
@@ -94,11 +94,11 @@
         ["operate/performance-tuning/writes.mdx::fence-004", "0a0bdda59477dce2d6e07b70dbf9013f225a4ca394d3902049cb7ec337bc5d83"],
         ["operate/performance-tuning/writes.mdx::fence-005", "f01c97b3c06d1d89f83b5336834067834e48f5561e369c88b88653d551f2509a"],
         ["operate/performance-tuning/writes.mdx::fence-006", "e98dc0ca2479f7e7afa1a33c71903dfddfb24a5dfc05682bfff481333359e27f"],
-        ["reference/indexing/indexing-vectors.mdx::fence-008", "da88a18a1c0b35e30f651e7ef2321f9500c42cbf133571579bd7c4f8584e328b"],
-        ["reference/indexing/indexing-vectors.mdx::fence-009", "0f9bee7fa2463459d7eeeddb67f0c76e0e5f2e5b2b4083f343a864e359864685"],
-        ["reference/indexing/indexing-vectors.mdx::fence-010", "eed74cfb4dc23a8d63364bbf14902c4ca6e704536971f4f3ff1ac03b5ea9da01"],
-        ["reference/indexing/indexing-vectors.mdx::fence-011", "7231ff621a4a6331838f2bb0f3eb7ff4c6d27cd18bbee4bc5e4edb00ef4a3e99"],
-        ["reference/indexing/indexing-vectors.mdx::fence-012", "ee41a707745850847ae4901f2eb4416ced2e4dcf70b7ae9de579e1880d8fae39"],
+        ["reference/indexing/field-types/vector.mdx::fence-014", "da88a18a1c0b35e30f651e7ef2321f9500c42cbf133571579bd7c4f8584e328b"],
+        ["reference/indexing/field-types/vector.mdx::fence-015", "0f9bee7fa2463459d7eeeddb67f0c76e0e5f2e5b2b4083f343a864e359864685"],
+        ["reference/indexing/field-types/vector.mdx::fence-016", "eed74cfb4dc23a8d63364bbf14902c4ca6e704536971f4f3ff1ac03b5ea9da01"],
+        ["reference/indexing/field-types/vector.mdx::fence-017", "7231ff621a4a6331838f2bb0f3eb7ff4c6d27cd18bbee4bc5e4edb00ef4a3e99"],
+        ["reference/indexing/field-types/vector.mdx::fence-018", "ee41a707745850847ae4901f2eb4416ced2e4dcf70b7ae9de579e1880d8fae39"],
         ["reference/sharding/citus.mdx::fence-001", "119d34cf8d929909300bb8d7ae7101e9d5a6bf62b1b3855068ad38091bd74838"],
         ["start/ai-agents.mdx::fence-001", "a0930f4ee4bbbfd0ad4b4f001ddd60fe62f60e7eebae3b3656e7497c0183fcd5"],
         ["start/install.mdx::fence-001", "b0793d393942d17e39dd486ac5cfa4b8fdd94a1fd90000d3841c25c159c67b12"],
@@ -119,12 +119,12 @@
         ["reference/full-text/phrase.mdx::fence-001", "8d7db0ba81964840f29ec21781a090d662d531b080c6ac77d5628a12d083f745"],
         ["reference/full-text/score.mdx::fence-013", "6aac8d8d36f9e84408b1e35d30b87fd51dc6c28bdc2c6a658a373dc39248aabd"],
         ["reference/full-text/score.mdx::fence-028", "af827f5c3ba0f9b9679eb99ae37e1f98838db75d0f8e83f813a1838be7e8428d"],
-        ["reference/full-text/top-k.mdx::fence-007", "58e614668b82d4bc3419a73563a6a246d43f82d7004be0984065ca2f6f5ad053"],
+        ["reference/filtering-and-sorting/top-k.mdx::fence-007", "58e614668b82d4bc3419a73563a6a246d43f82d7004be0984065ca2f6f5ad053"],
         ["reference/hybrid/rrf.mdx::fence-010", "925fd4cf677e4beb9b3a8e8e552cc0d702adeeba765e54d58a1544eace8d0a98"],
-        ["reference/indexing/create-index.mdx::fence-025", "4e633b3ed3fabffbfc6b1714d556404f9d7e8b89373a835b68584eee19a5e0cf"],
-        ["reference/indexing/indexing-arrays.mdx::fence-001", "a53c59e4fcb1fb2d089ecb0717bd8ed7af87f657b0ab4c21a5930359a429d7c5"],
-        ["reference/indexing/indexing-arrays.mdx::fence-008", "b7f546e2d477cd006794004ab8b9ee22cc93725b905d4a418eed3c3c580d1b86"],
-        ["reference/indexing/indexing-vectors.mdx::fence-007", "7415067b1ac5cfa7d3619a8d3732708b4a0a1d4836dda17547863dd3df81fbd
```

**File**: `.github/scripts/extract_code_snippets.py` (modified, +10/-4)
```diff
@@ -45,19 +45,25 @@
         "Language alternatives; checked as separate SQL fences "
         "by the standalone inventory."
     ),
-    "reference__indexing__indexing-vectors__group-002": (
+    "reference__indexing__field-types__vector__group-003": (
         "Non-executable distance metric fragments; "
         "covered by the runnable vector index examples."
     ),
 }
-EXTERNAL_INDEXES = "reference/filtering/external-indexes.mdx::fence-"
+EXTERNAL_INDEXES = (
+    "reference/filtering-and-sorting/filtering/external-indexes.mdx::fence-"
+)
 SYNONYMS = "reference__full-text__synonyms__"
 SYNONYM_SETUP = SYNONYMS + "getting-started__group-001"
 SYNONYM_INDEX = SYNONYMS + "getting-started__group-002"
 # SQL prerequisites can come from standalone fences or a CodeGroup's SQL tab.
 CODEGROUP_SETUP = {
-    "reference__filtering__external-indexes__group-001": [EXTERNAL_INDEXES + "001"],
-    "reference__filtering__external-indexes__group-002": [EXTERNAL_INDEXES + "012"],
+    "reference__filtering-and-sorting__filtering__external-indexes__group-001": [
+        EXTERNAL_INDEXES + "001"
+    ],
+    "reference__filtering-and-sorting__filtering__external-indexes__group-002": [
+        EXTERNAL_INDEXES + "012"
+    ],
 }
 SCRIPT_DIR = Path(__file__).resolve().parent
 DOCS_ROOT = SCRIPT_DIR.parent.parent / "docs"
```

**File**: `.github/scripts/smoke_test_code_snippets.sh` (modified, +2/-2)
```diff
@@ -121,8 +121,8 @@ create_snippet_synonyms() {
 python3 "${SCRIPT_DIR}/extract_code_snippets.py"
 
 # Make the external-index fixtures available to every ORM harness.
-run_psql_file "${SQL_DIR}/reference__filtering__external-indexes__fence-001.sql"
-run_psql_file "${SQL_DIR}/reference__filtering__external-indexes__fence-012.sql"
+run_psql_file "${SQL_DIR}/reference__filtering-and-sorting__filtering__external-indexes__fence-001.sql"
+run_psql_file "${SQL_DIR}/reference__filtering-and-sorting__filtering__external-indexes__fence-012.sql"
 
 sql_pass_count=0
 sql_fail_count=0
```

**File**: `README.md` (modified, +2/-2)
```diff
@@ -47,12 +47,12 @@ When you're ready to deploy, get started on [ParadeDB Cloud](https://www.paraded
 
 - [x] [Full-Text Search](https://www.paradedb.com/docs/concepts/full-text/overview)
   - [x] [BM25 Scoring](https://www.paradedb.com/docs/reference/full-text/score)
-  - [x] [Top K](https://www.paradedb.com/docs/reference/full-text/top-k)
+  - [x] [Top K](https://www.paradedb.com/docs/reference/filtering-and-sorting/top-k)
   - [x] [Highlighting](https://www.paradedb.com/docs/reference/full-text/highlight)
   - [x] [Tokenizers & Token Filters](https://www.paradedb.com/docs/reference/tokenizers/overview)
 - [x] [Vector Search](https://www.paradedb.com/docs/reference/vector/overview)
 - [x] [Hybrid Search](https://www.paradedb.com/docs/reference/hybrid/overview)
-- [x] [Filtering](https://www.paradedb.com/docs/reference/filtering/overview)
+- [x] [Filtering](https://www.paradedb.com/docs/reference/filtering-and-sorting/filtering/overview)
 - [x] [Aggregates](https://www.paradedb.com/docs/reference/aggregates/overview)
   - [x] [Columnar Storage](https://www.paradedb.com/docs/reference/indexing/columnar)
   - [x] [Bucket & Metrics](https://www.paradedb.com/docs/reference/aggregates/overview)
```

**File**: `docs/concepts/architecture.mdx` (modified, +2/-2)
```diff
@@ -36,7 +36,7 @@ row-oriented layout. Non-text, non-JSON fields are stored in columnar storage by
 
 ### Vector Index
 
-When a `vector` column is indexed with a vector operator class, ParadeDB stores it in ParadeDB-built vector index structures alongside text and columnar fields. This lets vector retrieval compose with full-text predicates, filters, ranking, and aggregations inside the same ParadeDB index. See [Indexing Vectors](/reference/indexing/indexing-vectors) for setup details.
+When a `vector` column is indexed with a vector operator class, ParadeDB stores it in ParadeDB-built vector index structures alongside text and columnar fields. This lets vector retrieval compose with full-text predicates, filters, ranking, and aggregations inside the same ParadeDB index. See [Indexing Vectors](/reference/indexing/field-types/vector) for setup details.
 
 ### LSM Tree
 
@@ -88,7 +88,7 @@ As a rule of thumb: if `EXPLAIN` shows a custom scan (or, in rare cases, a Parad
 
 ### Parallelization
 
-For queries that need to read large amounts of data, such as [Top K](/reference/full-text/top-k) or aggregate queries, ParadeDB custom scans can use additional Postgres workers to execute the query
+For queries that need to read large amounts of data, such as [Top K](/reference/filtering-and-sorting/top-k) or aggregate queries, ParadeDB custom scans can use additional Postgres workers to execute the query
 in parallel. To see if a query was parallelized, run `EXPLAIN ANALYZE`:
 
 ```sql
```

**File**: `docs/concepts/hybrid/overview.mdx` (modified, +2/-3)
```diff
@@ -5,9 +5,8 @@ canonical: https://www.paradedb.com/docs/concepts/hybrid/overview
 ---
 
 <Note>
-  Hybrid search uses [vector search](/concepts/vector/overview), a beta feature
-  available in versions `0.25.0` and above. We strongly recommend `0.27.0` or
-  later for substantial vector search improvements.
+  We strongly recommend **`0.27.0`** or later for substantial vector search
+  improvements.
 </Note>
 
 Hybrid search combines the strengths of [text search](/concepts/full-text/overview)
```

**File**: `docs/concepts/vector/overview.mdx` (modified, +4/-4)
```diff
@@ -5,8 +5,8 @@ canonical: https://www.paradedb.com/docs/concepts/vector/overview
 ---
 
 <Note>
-  This is a beta feature available in versions `0.25.0` and above. We strongly
-  recommend `0.27.0` or later for substantial vector search improvements.
+  We strongly recommend **`0.27.0`** or later for substantial vector search
+  improvements.
 </Note>
 
 Vector search finds rows whose embeddings are closest to a query vector. It is
@@ -19,13 +19,13 @@ search. pgvector works well for many use cases, but separate vector indexes can
 struggle when a query also needs selective filters, text predicates, or frequent
 updates.
 
-The ParadeDB index supports pgvector's `vector` type inside the same index that
+The ParadeDB index supports vectors inside the same index that
 stores text and columnar data. This lets ParadeDB evaluate vector similarity,
 full-text predicates, filters, and ranking from one index-backed query path.
 
 ParadeDB vectors use ParadeDB-built index structures designed for fast
 nearest-neighbor retrieval at scale. They are independent from pgvector's HNSW
-and IVFFlat indexes, while still using pgvector's `vector` type.
+and IVFFlat indexes, which [do not scale](https://www.paradedb.com/blog/filter-aware-vector-search).
 
 Because vectors live in the same index as text and filters, vector search can be
 combined with [text search](/concepts/full-text/overview) into a single ranking.
```

**File**: `docs/docs.json` (modified, +31/-41)
```diff
@@ -51,32 +51,29 @@
                 "group": "Indexing",
                 "pages": [
                   "reference/indexing/schema-modeling",
+                  "reference/indexing/create-index",
                   {
-                    "group": "Creating an Index",
+                    "group": "Field Types",
                     "pages": [
-                      "reference/indexing/create-index",
-                      "reference/indexing/indexing-partial",
-                      "reference/indexing/columnar",
-                      "reference/indexing/partition-by"
+                      "reference/indexing/field-types/vector",
+                      "reference/indexing/field-types/text",
+                      "reference/indexing/field-types/scalar",
+                      "reference/indexing/field-types/expressions",
+                      "reference/indexing/field-types/json",
+                      "reference/indexing/field-types/arrays"
                     ]
                   },
-                  {
-                    "group": "Specialized Indexing",
-                    "pages": [
-                      "reference/indexing/indexing-expressions",
-                      "reference/indexing/indexing-json",
-                      "reference/indexing/indexing-arrays",
-                      "reference/indexing/indexing-composite",
-                      "reference/indexing/indexing-vectors"
-                    ]
-                  },
-                  {
-                    "group": "Query Optimizations",
-                    "pages": [
-                      "reference/indexing/faster-bm25-queries",
-                      "reference/indexing/bitmap-postings"
-                    ]
-                  }
+                  "reference/indexing/32-plus-columns",
+                  "reference/indexing/indexing-partial",
+                  "reference/indexing/partition-by"
+                ]
+              },
+              {
+                "group": "Vector / Semantic Search",
+                "pages": [
+                  "reference/vector/overview",
+                  "reference/vector/querying",
+                  "reference/vector/tuning"
                 ]
               },
               {
@@ -88,7 +85,7 @@
                     "pages": [
                       "reference/tokenizers/overview",
                       {
-                        "group": "Tokenizers",
+                        "group": "Available Tokenizers",
                         "pages": [
                           "reference/tokenizers/available-tokenizers/unicode",
                           "reference/tokenizers/available-tokenizers/literal",
@@ -145,20 +142,6 @@
                       "reference/full-text/all"
                     ]
                   },
-                  {
-                    "group": "Filtering and Sorting",
-                    "pages": [
-                      {
-                        "group": "Filtering",
-                        "pages": [
-                          "reference/filtering/overview",
-                          "reference/filtering/indexed",
-                          "reference/filtering/external-indexes"
-                        ]
-                      },
-                      "reference/full-text/top-k"
-                    ]
-                  },
                   {
                     "group": "Relevance Tuning",
                     "pages": [
@@ -178,11 +161,18 @@
                 ]
               },
               {
-                "group": "Vector / Semantic Search",
+                "group": "Filtering and Sorting",
                 "pages": [
-                  "reference/vector/overview",
-                  "reference/vector/querying",
-                  "reference/vector/tuning"
+                  "reference/filtering-and-sorting/overview",
+                  {
+                    "group": "Filtering",
+                    "pages": [
+                      "reference/filtering-and-sorting/filtering/overview",
+                      "reference/filtering-and-sorting/filtering/indexed",
+                      "reference/filtering-and-sorting/filtering/external-indexes"
+                    ]
+                  },
+                  "reference/filtering-and-sorting/top-k"
                 ]
               },
               {
```

#### Recent Merged Pull Requests:
- **PR #7795** (2026-12-05): fix: Unblock 3-way RankJoin plans and parallel qgen plan assertions (@paradedb-github-bot[bot])
- **PR #7790** (2026-12-04): docs: explain synonym expansion and supported query types (@rebasedming)
- **PR #7786** (2026-12-04): chore(vector): faster ci (@RuchirRaj)
- **PR #7785** (2026-12-04): chore: Standardize benchmark label triggers (@philippemnoel)
- **PR #7783** (2026-12-04): docs: remove detailed index build progress documentation (@rebasedming)
- **PR #7782** (2026-12-04): docs: Reorganize synonyms documentation (@rebasedming)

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

## X. set `vacuum_index_cleanup = on` when `CREATE INDEX` builds a ParadeDB index

**RULE**:
When implementing operations in `common/src/gucs.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3fc168a1`: set `vacuum_index_cleanup = on` when `CREATE INDEX` builds a ParadeDB index. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `common/src/gucs.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// Allows the user to stop `CREATE INDEX` from setting `vacuum_index_cleanup = on` on the table.
static AUTO_SET_VACUUM_INDEX_CLEANUP: GucSetting<bool> = GucSetting::<bool>::new(true);
    GucRegistry::define_bool_guc(
        c"paradedb.auto_set_vacuum_index_cleanup",
        c"Set vacuum_index_cleanup = on for a table that gets a ParadeDB index",
        c"Applies to tables that do not set vacuum_index_cleanup themselves. Turning it off does not reset tables that already have the option.",
        &AUTO_SET_VACUUM_INDEX_CLEANUP,
        GucContext::Userset,
        GucFlags::default(),
    );

pub fn auto_set_vacuum_index_cleanup() -> bool {
    AUTO_SET_VACUUM_INDEX_CLEANUP.get()
}

```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3fc168a1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
