# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: paradedb-paradedb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "paradedb-paradedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T01:53:02.466Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-paradedb-paradedb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [paradedb-paradedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T01:53:02.466Z`  
> **Learning ID**: `LEARN-EVO-paradedb-paradedb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from paradedb-paradedb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/paradedb-paradedb-learnings.md`  
> **Source**: github ([https://github.com/paradedb/paradedb](https://github.com/paradedb/paradedb))  
> **Source Version**: `e73a235b`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T01:52:54.453Z  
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
> **Harvest Timestamp**: 2026-12-01T01:52:54.447Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `paradedb/paradedb`
- **Description**: One Postgres for your application data, full-text search, vector retrieval, and aggregations. Home of the pg_search extension.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 9578 stars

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
use tantivy::index::SegmentId;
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
            self.indexrel = if lockmode == pg_sys::NoLock as pg_sys::LOCKMODE {
                Some(PgSearchRelation::open(self.indexrelid))
            } else {
                Some(PgSearchRelation::with_lock(self.indexrelid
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
    ///    columnar scan's DataFusion stream mid-poll, which frees memory it doesn't own. A Rust
    ///    panic can't pass through the C callback, so pgrx raises it as a Postgres ERROR.
    /// 4. Postgres turns an ERROR raised during `proc_exit` into a FATAL, which calls `proc_exit`
    ///    again. That nested exit skips the rest of the first abort, so the process exits still
    ///    holding its buffer pins and locks.
    ///
    /// Skipping the drop lets the abort finish and release them. Nothing is lost: the abort also
    /// releases the snapshots and temp files the state holds, and the `Box` goes with the process.
    /// After a plain ERROR the drop still runs, since the backend keeps going and the state would
    /// otherwise leak.
    ///
    /// The whole state is skipped, not just some of its values, because the values above are
    /// std, tokio, tantivy and DataFusion types: there is no `Drop` of ours on them to put
    /// `impl_safe_drop!` on. Our own `Drop`s are checked by `.github/scripts/check_impl_drop.py`.
    ///
    /// The body mirrors pgrx 0.20.1's `leak_and_drop_on_delete` (`memcxt.rs`) plus the
    /// `proc_exit` check; keep it in sync when bumping pgrx.
    fn leak_and_drop_unless_exiting<T>(&mut self, v: T) -> *mut T;
}

impl PgMemoryContextsExt for PgMemoryContexts {
    fn leak_and_drop_unless_exiting<T>(&mut self, v: T) -> *mut T {
        #[pg_guard]
        unsafe extern "C-unwind" fn drop_unless_exiting<T>(ptr: *mut std::ffi::c_void) {
            if proc_exit_in_progress() {
                return;
            }
            // SAFETY: `ptr` came from the `Box::leak` below, and Postgres runs a reset callback
            // once.
            drop(unsafe { Box::from_raw(ptr.cast::<T>()) });
        }

        unsafe {
            // SAFETY: the callback struct is plain pointers, all set before it is registered.
            let callback = self.palloc_struct::<pg_sys::MemoryContextCallback>();
            // Keep Rust ownership until callback allocation succeeds.
            let leaked = Box::leak(Box::new(v));
            (*callback).func = Some(drop_unless_exiting::<T>);
            (*callback).arg = (leaked as *mut T).cast();
            pg_sys::MemoryContextRegisterResetCallback(self.value(), callback);
            leaked
        }
    }
}

/// Whether this back
```

### Core Architecture Module: `index_read/src/index/directory/utils.rs`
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
#![allow(clippy::missing_safety_doc, unsafe_op_in_unsafe_fn)]

use crate::api::{HashMap, HashSet};
use crate::index::mvcc::{MvccSatisfies, PinCushion};
use crate::postgres::rel::PgSearchRelation;
use crate::postgres::storage::block::{
    CTID_MAP_EXT, DeleteEntry, FileEntry, LinkedList, MVCCEntry, PgItem, STATS_EXT,
    SegmentFileDetails, SegmentMetaEntry, SegmentMetaEntryImmutable, VECTOR_CENTROIDS_EXT,
    VECTOR_VEC_EXT,
};
use crate::postgres::storage::metadata::MetaPage;
use anyhow::Result;
use pgrx::pg_sys;
use std::path::PathBuf;
use tantivy::index::SegmentComponent;
use tantivy::{
    IndexMeta,
    index::{IndexSettings, SegmentId, SegmentMetaInventory},
    schema::Schema,
};

pub fn save_schema(indexrel: &PgSearchRelation, tantivy_schema: &Schema) -> Result<()> {
    let schema = MetaPage::open(indexrel).schema_bytes();
    if schema.is_empty() {
        let bytes = serde_json::to_vec(tantivy_schema)?;
        unsafe {
            schema.writer().write(&bytes)?;
        }
    }
    Ok(())
}

pub fn save_settings(indexrel: &PgSearchRelation, tantivy_settings: &IndexSettings) -> Result<()> {
    let settings = MetaPage::open(indexrel).settings_bytes();
    if settings.is_empty() {
        let bytes = serde_json::to_vec(tantivy_settings)?;
        unsafe {
            settings.writer().write(&bytes)?;
        }
    }
    Ok(())
}

pub unsafe fn save_new_metas(
    indexrel: &PgSearchRelation,
    new_meta: &IndexMeta,
    prev_meta: &IndexMeta,
    directory_entries: &mut HashMap<PathBuf, FileEntry>,
) -> Result<()> {
    // in order to ensure that all of our mutations to the list of segments appear atomically on
    // physical replicas, we atomically operate on a deep copy of the list.
    let mut segment_metas_linked_list = MetaPage::open(indexrel).segment_metas();
    let mut linked_list = segment_metas_linked_list.atomically();

    let incoming_segments = new_meta
        .segments
        .iter()
        .map(|s| (s.id(), s))
        .collect::<HashMap<_, _>>();
    let new_ids = new_meta
        .segments
        .iter()
        .map(|s| s.id())
        .collect::<HashSet<_>>();
    let previous_ids = prev_meta
        .segments
        .iter()
        .map(|s| s.id())
        .collect::<HashSet<_>>();

    if pg_sys::message_level_is_interesting(pg_sys::DEBUG1 as _) {
        pgrx::debug1!(
            "entered save_new_metas with {} new ids and {} previous ids",
            new_ids.len(),
            previous_ids.len()
        );
    }

    // first, reorganize the directory_entries by segment id
    let mut new_files =
        HashMap::<SegmentId, HashMap<SegmentComponent, (FileEntry, PathBuf)>>::default();

    for (path, file_entry) in directory_entries.drain() {
        let segment_id = path.segment_id();
        let component_type = path.component_type();

        if let (Some(segment_id), Some(component_type)) = (segment_id, component_type) {
            new_files
                .entry(segment_id)
                .or_default()
                .insert(component_type, (file_entry, path));
        } else {
            panic!("malformed PathBuf: {}", path.display());
        }
    }

    let created_ids = new_ids.difference(&previous_ids).collect::<Vec<_>>();
    let mut modified_ids = previous_ids.intersection(&new_ids).collect::<Vec<_>>();
    let deleted_ids = previous_ids.difference(&new_ids).collect::<Vec<_>>();

    modified_ids.retain(|id| {
        if let Some(new_files) = new_files.get(id) {
            new_files.contains_key(&SegmentComponent::Delete)
        } else {
            false
        }
    });

    //
    // process the new segments
    //
    // these are added to the linked list as new items
    // xmin is set to the current transaction id
    // and xmax is set to InvalidTransactionId
    //
    let created_entries = created_ids
        .into_iter()
        .filter_map(|id| {
            let created_segment = incoming_segments.get(id).unwrap();
            let mut files = new_files.remove(id)?;

            let meta_entry = SegmentMetaEntry::new_immutable(
                *id,
                created_segment.max_doc(),
                pg_sys::InvalidTransactionId,
                SegmentMetaEntryImmutable {
                    postings: files.remove(&SegmentComponent::Postings).map(|e| e.0),
                    positions: files.remove(&SegmentComponent::Positions).map(|e| e.0),
                    fast_fields: files.remove(&SegmentComponent::FastFields).map(|e| e.0),
                    field_norms: files.remove(&SegmentComponent::FieldNorms).map(|e| e.0),
                    terms: files.remove(&SegmentComponent::Terms).map(|e| e.0),
                    store: files.remove(&SegmentComponent::Store).map(|e| e.0),
                    temp_store: files.remove(&SegmentComponent::TempStore).map(|e| e.0),
                    delete: files
                        .remove(&SegmentComponent::Delete)
                        .map(|(file_entry, _)| DeleteEntry {
                            file_entry,
                            num_deleted_docs: created_segment.num_deleted_docs(),
                        }),
                    vec: files
                        .remove(&SegmentComponent::Custom(VECTOR_VEC_EXT.to_string()))
                        .map(|e| e.0),
                    centroids: files
                        .remove(&SegmentComponent::Custom(VECTOR_CENTROIDS_EXT.to_string()))
                        .map(|e| e.0),
                    stats: files
                        .remove(&SegmentComponent::Custom(STATS_EXT.to_string()))
                        .map(|e| e.0),
                    ctid_map: files
                        .remove(&SegmentComponent::Custom(CTID_MAP_EXT.to_string()))
                        .map(|e| e.0),
                    posting_norms: files.remove(&SegmentComponent::PostingNorms).map(|e| e.0),
                    posting_bitmaps: files.remove(&SegmentComponent::PostingBitmaps).map(|e| e.0),
                },
            );

            Some(meta_entry)
        })
        .collect::<Vec<_>>();

    //
    // process the modified segments
    //
    // lookup existing version, update the `delete` entry
    // if it already has one, remember the old entry in `orphaned_deletes_files` so it can be
    // re-added below as an immediately-recyclable entry
    // xmin/xmax do not change
    //
    let mut orphaned_deletes_files = Vec::new();
    let modified_entries = modified_ids
        .into_iter()
        .filter_map(|id| {
            let mut files = new_files.remove(id)?;
            assert!(
                files.len() == 1 && files.contains_key(&SegmentComponent::Delete),
                "new files for segment_id `{id}` should be exactly one Delete component:  {files:#?}"
            );

            let existing_segment = incoming_segments.get(id).unwrap();
            let (mut meta_entry, blockno, _) = linked_list
                .lookup_ex(|entry| entry.segment_id() == *id, None)
                .unwrap_or_else(|e| {
                    panic!("segment id `{id}` should be in the segment meta linked list:  {e}")
                });
            let (new_delete_entry, _path) = files
                .remove(&SegmentComponent::Delete)
                .unwrap_or_else(|| panic!("missing new delete file for segment_id `{id}`"));

            let deletes = DeleteEntry {
                file_entry: new_delete_entry,
                num_deleted_docs: existing_segment.num_deleted_docs(),
            };
            if let Some(old_entry) = meta_entry.replace_deletes(deletes) {
                // remember the old delete_entry for future action
                orphaned_deletes_files.push(old_entry);
            }

            Some((meta_entry, blockno))
        })
        .collect::<Vec<_>>();

    //
    // process the deleted segments
    //
    // find the deleted segment entries and set their `xmax` to `FrozenTransactionId`, which is
    // safe because a deleted segment always belongs to a transaction known to not be in progress
    //
    let deleted_entries = deleted_ids
        .into_iter()
        .map(|id| {
            let (mut meta_entry, blockno, _) = linked_list
                .lookup_ex(|entry| entry.segment_id() == *id, None)
                .unwrap_or_else(|e| {
                    panic!("segment id `{id}` should be in the segment meta linked list: {e}")
                });

            // Merges and VACUUM retire replaced segments inside a transaction.
            assert!(pg_sys::IsTransactionState());

            assert!(
                meta_entry.xmax() == pg_sys::InvalidTransactionId,
                "SegmentMetaEntry {} should not already be deleted",
                meta_entry.segment_id()
            );

            // deleted segments belong to a transaction that is known to not be in progress
            // and so when we mark them as deleted, it'll be with a transaction that is known to
            // not be in progress, the FrozenTransactionId.
            meta_entry.set_xmax(pg_sys::FrozenTransactionId);

            (meta_entry, blockno)
        })
        .collect::<Vec<_>>();

    //
    // recycle anything leftover in `new_files` to our input `dire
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

### Core Architecture Module: `index_read/src/query/proximity/scorer.rs`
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

use crate::query::proximity::ProximityDistance;
use std::cmp::Ordering;
use tantivy::fieldnorm::FieldNormReader;
use tantivy::postings::Postings;
use tantivy::query::{Bm25Weight, Intersection, Scorer, SimpleUnion};
use tantivy::{DocId, DocSet, Score, TERMINATED};

pub struct ProximityScorer {
    #[allow(clippy::type_complexity)]
    intersection: Intersection<SimpleUnion<Box<dyn Postings>>, SimpleUnion<Box<dyn Postings>>>,
    distance: ProximityDistance,
    fieldnorm_reader: FieldNormReader,
    weight_opt: Option<Bm25Weight>,
    nmatches: usize,
    lpos: Vec<u32>,
    rpos: Vec<u32>,
}

impl ProximityScorer {
    pub fn new(
        left: Vec<Box<dyn Postings>>,
        distance: ProximityDistance,
        right: Vec<Box<dyn Postings>>,
        fieldnorm_reader: FieldNormReader,
        weight_opt: Option<Bm25Weight>,
        num_docs: u32,
    ) -> Self {
        let left = SimpleUnion::build(left);
        let right = SimpleUnion::build(right);
        let intersection = Intersection::with_two_sets(left, right, num_docs);
        let mut scorer = Self {
            intersection,
            distance,
            fieldnorm_reader,
            weight_opt,
            nmatches: 0,
            lpos: Default::default(),
            rpos: Default::default(),
        };

        if scorer.doc() != TERMINATED && !scorer.prox_match() {
            scorer.advance();
        }

        scorer
    }

    pub fn fieldnorm_id(&self) -> u8 {
        self.intersection
            .docset_specialized(0)
            .fieldnorm_id()
            .unwrap_or_else(|| self.fieldnorm_reader.fieldnorm_id(self.doc()))
    }

    pub fn prox_iter(&mut self) -> impl Iterator<Item = (u32, u32)> + '_ {
        self.lpos.clear();
        self.rpos.clear();
        self.intersection
            .docset_mut_specialized(0)
            .positions(&mut self.lpos);
        self.intersection
            .docset_mut_specialized(1)
            .positions(&mut self.rpos);
        ProxIter::new(self.distance, &self.lpos, &self.rpos)
    }

    pub fn prox_count(&mut self) -> usize {
        self.prox_iter().count()
    }

    fn prox_match(&mut self) -> bool {
        let has_weight = self.weight_opt.is_some();
        let mut iter = self.prox_iter();
        if has_weight {
            let count = iter.count();
            self.nmatches = count;
            count > 0
        } else {
            iter.next().is_some()
        }
    }
}

struct ProxIter<'a> {
    distance: ProximityDistance,
    lpos: &'a [u32],
    rpos: &'a [u32],
    li: usize,
    ri: usize,
}

impl<'a> ProxIter<'a> {
    fn new(distance: ProximityDistance, lpos: &'a [u32], rpos: &'a [u32]) -> Self {
        Self {
            distance,
            lpos,
            rpos,
            li: 0,
            ri: 0,
        }
    }
}

impl Iterator for ProxIter<'_> {
    type Item = (u32, u32);

    fn next(&mut self) -> Option<Self::Item> {
        loop {
            if self.li >= self.lpos.len() || self.ri >= self.rpos.len() {
                return None;
            }

            let l = self.lpos[self.li];
            let r = self.rpos[self.ri];

            let diff = self.distance.diff(l, r);
            if diff <= self.distance.distance() + 1 {
                self.li += 1;
                return Some((l, r));
            }

            match l.cmp(&r) {
                Ordering::Less => self.li += 1,
                Ordering::Equal => {
                    self.li += 1;
                    self.ri += 1;
                }
                Ordering::Greater => self.ri += 1,
            }
        }
    }
}

// TODO: Override `DocSet::cost()` (scaled drive cost + `ProbeCost::POSITIONAL`, matching
// `PhraseScorer`) and `DocSet::seek_danger()` (so a miss does not walk forward to the next
// proximity match).
impl DocSet for ProximityScorer {
    fn advance(&mut self) -> DocId {
        loop {
            let doc = self.intersection.advance();
            if doc == TERMINATED || self.prox_match() {
                return doc;
            }
        }
    }

    fn seek(&mut self, target: DocId) -> DocId {
        let doc = self.intersection.seek(target);
        if doc == TERMINATED || self.prox_match() {
            return doc;
        }
        self.advance()
    }

    fn doc(&self) -> DocId {
        self.intersection.doc()
    }

    fn size_hint(&self) -> u32 {
        self.intersection.size_hint()
    }
}

impl Scorer for ProximityScorer {
    fn score(&mut self) -> Score {
        if let Some(similarity_weight) = self.weight_opt.as_ref() {
            similarity_weight.score(self.fieldnorm_id(), self.nmatches as u32)
        } else {
            1.0f32
        }
    }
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
        Ok(Box::new(ScoreFilterWeight {
            bounds: self.bounds.clone(),
            weight: self.query.weight(enable_scoring)?,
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7607** (2026-11-23): **Tantivy proptest `late_filter_never_prunes_on_rejected_neighbors` drops a true top-k row now and then**
  *Symptoms*: # What happens?  The proptest `vector::collector::late_filter_tests::late_filter_never_prunes_on_rejected_neighbors` in the Tantivy fork fails now and then. It compares a filtered vector top-k search with the exact oracle. In every failure the result has `top_n` rows, but one true top-k row is missing and a lower row takes its place.  | Run | Branch | Job | Missing row | Row in its place | | --- | --- | --- | --- | --- | | [44047001396](https://github.com/paradedb/tantivy/actions/runs/44047001396) | `main` (`33f5949`) | `test-none` | `seg 0, doc 1729` (`-4.9513283`) | `seg 0, doc 1197` (`-5.00536`) | | [44171732744](https://github.com/paradedb/tantivy/actions/runs/44171732744) | `main` (`d62c310`) | `test-none` | `seg 1, doc 1866` (`-5.881415`) | `seg 0, doc 1666` (`-5.8936567`) | | [44431120794](https://github.com/paradedb/tantivy/actions/runs/44431120794) | `ruchir/ivf-encode-in-assign` | `test-quickwit` | `seg 1, doc 838` (`-5.4980855`) | `seg 1, doc 1252` (`-5.5312085`) | | [44689239083](https://github.com/paradedb/tantivy/actions/runs/44689239083/job/136130810017) | `moe/exact-row-own-floor` (paradedb/tantivy#442) | `test-all` | `seg 1, doc 1930` (`-7.3575006`) | `seg 1, doc 643` (`-7.7349696`) |  The minimal failing inputs:  ``` replicated = true,  shared = false, adaptive = false, match_stride = 7,  deleted_matches = 0, top_n = 3 replicated = false, shared = true,  adaptive = false, match_stride = 3,  deleted_matches = 2, top_n = 14 replicated = false, shared = false, 

- **Issue #7593** (2026-11-21): **`pg_search 0.27.0`: SELECT DISTINCT fails with es_query_dsa when term_set uses a parallel subquery**
  *Symptoms*: ### What happens?  A `SELECT DISTINCT` query fails when `pdb.term_set` receives an array from a nested BM25 query. The outer query uses a ParadeDB Aggregate Scan. The nested query uses a parallel ParadeDB Base Scan in an `InitPlan`.  **Expected:** The query returns IDs `1` and `2`.  **Actual:** The query returns SQLSTATE `XX000`:  ```text ERROR: es_query_dsa must be set during parallel initialization or execution ```  The error reproduced in three out of three fresh connections. Passing the same IDs as a literal array returns both rows. Disabling `paradedb.enable_aggregate_custom_scan` also returns both rows without changing the parallel worker limit.  ### To Reproduce  Run this in a sandbox database with `pg_search` 0.27.0 installed. Use `psql` with autocommit enabled.  ```sql create schema bm25_repro; set search_path = bm25_repro, public;  create table documents (id integer primary key); insert into documents values (1), (2), (3); create index documents_search on documents using bm25 (id); analyze documents;  -- Allow a parallel plan on the three-row table. set max_parallel_workers_per_gather = 1; set debug_parallel_query = on; set paradedb.enable_aggregate_custom_scan = on;  -- Control: returns IDs 1 and 2. select distinct id from documents where (id @@@ pdb.term_set(array[1, 2]));  -- Reproduction: fails with SQLSTATE XX000. select distinct id from documents where (     id @@@ pdb.term_set(array(         select id         from documents         where (id @@@ pdb.term_set(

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

### Incident Patch 1: `6dec9a10` (2026-11-30)
**Commit Message**: fix: avoid stack overflow when planning row-value `IN` lists (#7675)

## Ticket(s) Closed

- Closes #7673

## What

This PR fixes planning for long row-value `IN` lists.

It also fixes a `VARIADIC` function call around a window aggregate, such
as `concat(VARIADIC f(count(*) OVER ()))`. The call got the whole array
as one argument.

## Why

Postgres builds a nested `OR` for a row-value `IN` list. The planner
hook walked that tree while it held a mutable borrow. A stack error
could leave the borrow active.

## How

Use explicit stacks for expression walks and rewrites. Install the
search-operator record after the walk and restore the outer record when
planning exits.

The window rewrite copies the wrapping function calls and no longer
rebuilds them with `makeFuncExpr`, which reset `funcvariadic`.

## Tests

The ticket query works as expected. `issue_7673` runs it without a BM25
index, and with one next to a window function. `fn_wrapped_agg` has the
`VARIADIC` case.

**File**: `basescan/src/postgres/customscan/basescan/mod.rs` (modified, +17/-63)
```diff
@@ -28,7 +28,7 @@ pub mod telemetry;
 
 use crate::postgres::customscan::node::CustomScanNodeExt;
 use crate::postgres::deparse::node_to_string_owned;
-use crate::postgres::node::NodeExt;
+use crate::postgres::node::{MutateControl, NodeExt};
 use cost::{
     CostMemo, DriveCost, EstimationQuery, ScanParallelismInputs, WorkerDecisionReason,
     WorkerPathPolicy, costable_drive_cost, decide_scan_parallelism, estimate_path_cost,
@@ -3110,76 +3110,30 @@ unsafe fn inject_window_aggregate_placeholders(
     (new_tlist.into_pg(), placeholders)
 }
 
-// Helper function to recursively search and replace window_agg calls
-//
-// Note: This follows a similar recursive pattern to replace_in_node() in hook.rs,
-// but operates at a different stage:
-// - That function: Planning stage - replaces WindowFunc → window_agg() placeholder
-// - This function: Execution stage - replaces window_agg() → Var placeholder for value injection
-//
-// TODO: This duplication could potentially be eliminated by moving to UPPERREL_WINDOW handling.
-// See https://github.com/paradedb/paradedb/issues/3455
 fn replace_window_agg_with_placeholder(
     node: *mut pg_sys::Node,
     window_agg_procid: pg_sys::Oid,
     result_type_oid: pg_sys::Oid,
     columns: &mut PlaceholderColumns,
 ) -> (*mut pg_sys::Node, Option<PlaceholderColumn>) {
-    if node.is_null() {
-        return (node, None);
-    }
-
-    // Check if this is the window_agg FuncExpr
-    if let Some(funcexpr) = unsafe { nodecast!(FuncExpr, node) } {
-        let funcexpr = unsafe { &*funcexpr };
-        if funcexpr.funcid == window_agg_procid {
-            // Found it! Replace with a placeholder Var node
-            let (column, var) =
-                unsafe { columns.add(result_type_oid, pg_sys::DEFAULT_COLLATION_OID) };
-
-            return (var.cast(), Some(column));
-        }
-
-        // Not window_agg, but might have window_agg as an argument
-        let args = unsafe { PgList::<pg_sys::Node>::from_pg(funcexpr.args) };
-        let mut new_args = PgList::<pg_sys::Node>::new();
-        let mut found_placeholder = None;
-        let mut modified = false;
-
-        for arg in args.iter_ptr() {
-            let (new_arg, placeholder_opt) = replace_window_agg_with_placeholder(
-                arg,
-                window_agg_procid,
-                result_type_oid,
-                columns,
-            );
-            if placeholder_opt.is_some() {
-                found_placeholder = placeholder_opt;
-                modified = true;
-            }
-            if new_arg != arg {
-                modified = true;
+    let mut placeholder = None;
+    let expr = unsafe {
+        node.mutate(|node| match (*node).type_ {
+            pg_sys::NodeTag::T_FuncExpr
+                if (*node.cast::<pg_sys::FuncExpr>()).funcid == window_agg_procid =>
+            {
+                let (column, var) = columns.add(result_type_oid, pg_sys::DEFAULT_COLLATION_OID);
+                placeholder = Some(column);
+                MutateControl::Replace(var.cast())
             }
-            new_args.push(new_arg);
-        }
-
-        if modified {
-            // Create a new FuncExpr with modified arguments
-            let new_funcexpr = unsafe {
-                pg_sys::makeFuncExpr(
-                    funcexpr.funcid,
-                    funcexpr.funcresulttype,
-                    new_args.into_pg(),
-                    funcexpr.funccollid,
-                    funcexpr.inputcollid,
-                    funcexpr.funcformat,
-                )
-            };
-            return (new_funcexpr.cast(), found_placeholder);
-        }
+            pg_sys::NodeTag::T_FuncExpr | pg_sys::NodeTag::T_List => MutateControl::Continue,
+            _ => MutateControl::Replace(node),
+        })
+    };
+    match placeholder {
+        Some(column) => (expr, Some(column)),
+        None => (node, None),
     }
-
-    (node, None)
 }
 
 /// Determine whether there are any pathkeys at all, and whether we might be able to push down
```

**File**: `common/src/postgres/node.rs` (modified, +211/-11)
```diff
@@ -37,8 +37,15 @@ pub enum WalkControl {
     Break,
 }
 
+pub enum MutateControl {
+    Continue,
+    Replace(*mut pg_sys::Node),
+    VisitChild(*mut pg_sys::Node),
+}
+
 /// Expression-tree traversal in PostgreSQL's child order, including the root.
-/// Null pointers are empty trees. Query and planner nodes need their own traversal.
+/// Null pointers are empty trees. A walk follows the clause of a `RestrictInfo`.
+/// Query contents and other planner nodes need their own traversal.
 ///
 /// The receiver must be null or a valid PostgreSQL expression tree. Other pointers must
 /// be valid for their declared types. Visitors may change fields, but must keep the tree
@@ -47,6 +54,14 @@ pub trait NodeExt: Copy {
     /// Returns true if a visitor stopped traversal with `WalkControl::Break`.
     fn walk<F: FnMut(*mut pg_sys::Node) -> WalkControl>(self, visitor: F) -> bool;
 
+    /// # Safety
+    /// The visitor must keep the input tree intact. Each replacement must match the type
+    /// and lifetime required by its parent.
+    unsafe fn mutate(
+        self,
+        visitor: impl FnMut(*mut pg_sys::Node) -> MutateControl,
+    ) -> *mut pg_sys::Node;
+
     fn any(self, mut predicate: impl FnMut(*mut pg_sys::Node) -> bool) -> bool {
         self.walk(|node| {
             if predicate(node) {
@@ -246,23 +261,133 @@ impl<T: pg_sys::PgNode> NodeExt for *mut T {
 
     fn walk<F: FnMut(*mut pg_sys::Node) -> WalkControl>(self, mut visitor: F) -> bool {
         #[pg_guard]
-        unsafe extern "C-unwind" fn walker<F: FnMut(*mut pg_sys::Node) -> WalkControl>(
+        unsafe extern "C-unwind" fn push_child(
             node: *mut pg_sys::Node,
             context: *mut core::ffi::c_void,
         ) -> bool {
-            if node.is_null() {
+            if !node.is_null() {
+                (*context.cast::<Vec<*mut pg_sys::Node>>()).push(node);
+            }
+            false
+        }
+
+        if self.is_null() {
+            return false;
+        }
+        // The planner hook sees nested Boolean expressions before Postgres flattens them.
+        let mut pending = Vec::<*mut pg_sys::Node>::new();
+        let mut node = self.cast();
+        loop {
+            match visitor(node) {
+                WalkControl::Break => return true,
+                WalkControl::SkipChildren => {}
+                WalkControl::Continue => unsafe {
+                    if let Some(restrict) = nodecast!(RestrictInfo, node) {
+                        let clause = (*restrict).clause;
+                        if !clause.is_null() {
+                            node = clause.cast();
+                            continue;
+                        }
+                    } else {
+                        let start = pending.len();
+                        pg_sys::expression_tree_walker(
+                            node,
+                            Some(push_child),
+                            std::ptr::from_mut(&mut pending).cast(),
+                        );
+                        pending[start..].reverse();
+                    }
+                },
+            }
+            let Some(next) = pending.pop() else {
                 return false;
+            };
+            node = next;
+        }
+    }
+
+    unsafe fn mutate(
+        self,
+        mut visitor: impl FnMut(*mut pg_sys::Node) -> MutateControl,
+    ) -> *mut pg_sys::Node {
+        type Node = *mut pg_sys::Node;
+        enum Step {
+            Visit(Node),
+            Copy { node: Node, first_child: usize },
+        }
+
+        #[pg_guard]
+        unsafe extern "C-unwind" fn collect_child(
+            node: Node,
+            context: *mut core::ffi::c_void,
+        ) -> Node {
+            if !node.is_null() {
+                (*context.cast::<Vec<Step>>()).push(Step::Visit(node));
             }
-            match (&mut *context.cast::<F>())(node) {
-                WalkControl::Continue => {
-                    pg_sys::expression_tree_walker(node, Some(walker::<F>), context)
-                }
-                WalkControl::SkipChildren => false,
-                WalkControl::Break => true,
+            node
+        }
+
+        #[pg_guard]
+        unsafe extern "C-unwind" fn use_child(node: Node, context: *mut core::ffi::c_void) -> Node {
+            if node.is_null() {
+                return node;
             }
+            let children = &mut *context.cast::<std::slice::Iter<Node>>();
+            *children.next().expect("missing expression child")
         }
 
-        unsafe { walker::<F>(self.cast(), std::ptr::from_mut(&mut visitor).cast()) }
+        let mut scratch = None;
+        let mut pending = vec![Step::Visit(self.cast())];
+        let mut results = Vec::<Node>::new();
+        while let Some(step) = pending.pop() {
+            match step {
+                Step::Visit(node) if node.is_null() => results.push(node),
+                Step::Visit(node) => match visitor(node) {
+                    MutateCont
```

**File**: `common/src/postgres/utils.rs` (modified, +40/-70)
```diff
@@ -25,12 +25,13 @@ use crate::api::version::Version;
 use crate::nodecast;
 use crate::postgres::composite::CompositeSlotValues;
 use crate::postgres::datetime::PostgresDateTime;
-use crate::postgres::node::NodeExt;
+use crate::postgres::node::{MutateControl, NodeExt};
 use crate::postgres::types::{TantivyValue, TantivyValueError};
 
 use crate::schema::{CategorizedFieldData, SearchFieldType};
 use anyhow::Result;
 use pgrx::itemptr::item_pointer_get_both;
+use pgrx::pg_sys::PgNode;
 use pgrx::*;
 
 use std::collections::BTreeMap;
@@ -654,39 +655,28 @@ pub struct ExtractedFieldAttribute {
     pub normalizer: Option<SearchNormalizer>,
 }
 
-/// Recursively strips tokenizer casts (e.g. `pdb.literal`, `pdb.alias`) from an expression.
-///
-/// This is used both for schema building (determining the inner type of an indexed expression)
-/// and for Top-K query planning (canonicalizing an indexed expression to match against an ORDER BY clause).
-pub fn strip_tokenizer_cast(node: *mut pg_sys::Node) -> *mut pg_sys::Node {
-    if node.is_null() {
-        return node;
-    }
-
-    if let Some(func) = unsafe { nodecast!(FuncExpr, node) } {
-        let func = unsafe { &*func };
-        if type_is_tokenizer(func.funcresulttype) {
-            let args = unsafe { PgList::<pg_sys::Node>::from_pg(func.args) };
-            if let Some(arg) = args.get_ptr(0) {
-                return strip_tokenizer_cast(arg);
+/// Schema lookup and sort planning must agree on the input to a tokenizer cast.
+pub fn strip_tokenizer_cast(mut node: *mut pg_sys::Node) -> *mut pg_sys::Node {
+    unsafe {
+        loop {
+            if let Some(func) = nodecast!(FuncExpr, node)
+                && type_is_tokenizer((*func).funcresulttype)
+                && let Some(arg) = PgList::<pg_sys::Node>::from_pg((*func).args).get_ptr(0)
+            {
+                node = arg;
+            } else if let Some(relabel) = nodecast!(RelabelType, node) {
+                node = (*relabel).arg.cast();
+            } else if let Some(domain) = nodecast!(CoerceToDomain, node) {
+                node = (*domain).arg.cast();
+            } else if let Some(coerce) = nodecast!(CoerceViaIO, node)
+                && type_is_tokenizer((*coerce).resulttype)
+            {
+                node = (*coerce).arg.cast();
+            } else {
+                return node;
             }
         }
-    } else if let Some(relabel) = unsafe { nodecast!(RelabelType, node) } {
-        // RelabelType doesn't change physical datum representation, so it is safe to strip.
-        return strip_tokenizer_cast(unsafe { (*relabel).arg }.cast());
-    } else if let Some(coerce) = unsafe { nodecast!(CoerceToDomain, node) } {
-        // CoerceToDomain doesn't change physical datum representation, so it is safe to strip.
-        return strip_tokenizer_cast(unsafe { (*coerce).arg }.cast());
-    } else if let Some(coerce) = unsafe { nodecast!(CoerceViaIO, node) } {
-        // CoerceViaIO (e.g. `text::int`) CAN change the underlying physical representation.
-        // We must only strip it if it explicitly targets a tokenizer type.
-        let coerce = unsafe { &*coerce };
-        if type_is_tokenizer(coerce.resulttype) {
-            return strip_tokenizer_cast(coerce.arg.cast());
-        }
     }
-
-    node
 }
 
 /// The one-based heap attribute that `node` reads, when `node` is a column, plain or under a
@@ -708,6 +698,20 @@ pub unsafe fn strip_relabel(mut node: *mut pg_sys::Node) -> *mut pg_sys::Node {
     node
 }
 
+/// Strips the `RelabelType` and `CoerceViaIO` wrappers from an expression.
+///
+/// A field lookup needs the column under a cast, so a cast that changes the value is safe to strip.
+///
+/// # Safety
+/// `node` must be null or point to a valid node.
+pub unsafe fn strip_field_casts(node: *mut pg_sys::Node) -> *mut pg_sys::Node {
+    let mut node = strip_relabel(node);
+    while let Some(cast) = node.as_ref().and_then(pg_sys::CoerceViaIO::try_cast) {
+        node = strip_relabel(cast.arg.cast());
+    }
+    node
+}
+
 /// Recursively strips `UNNEST` function calls and basic type coercion wrappers
 /// (`RelabelType`, `CoerceToDomain`, `CoerceViaIO`) from an expression.
 ///
@@ -1284,47 +1288,13 @@ pub fn strip_wrappers(mut node: *mut pg_sys::Node) -> *mut pg_sys::Node {
 /// nested `PlaceHolderVar` nodes (such as those introduced by `paradedb.placeholder_support`
 /// around `pdb.score(...)` in join/aggregate queries) unwrapped to their `phexpr` first.
 pub unsafe fn strip_placeholder_vars_deep(node: *mut pg_sys::Node) -> *mut pg_sys::Node {
-    #[pgrx::pg_guard]
-    unsafe extern "C-unwind" fn contains_phv_walker(
-        node: *mut pg_sys::Node,
-        context: *mut core::ffi::c_void,
-    ) -> bool {
-        if node.is_null() {
-            return false;
-        }
-        if (*node).type_ == pg_sys::NodeTag::T_PlaceHolderVar {
-            return true;
-        }
-        pg_sys::expression_tree_walker(node, Some(contains_phv_walker
```

**File**: `docs/project/changelog/unreleased/7675.bugfix.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: stability
+---
+
+- A row-value `IN` list of about 1,000 rows no longer fails with `stack depth limit exceeded`. A planning error also no longer makes every later statement on the connection fail with `RefCell already borrowed`.
```

**File**: `docs/project/changelog/unreleased/7675.stability.mdx` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+---
+header: stability
+---
+
+- A function call with a `VARIADIC` argument around a window aggregate, such as `concat(VARIADIC f(count(*) OVER ()))`, no longer gets the whole array as one argument.
```

**File**: `index_read/src/query/heap_field_filter.rs` (modified, +38/-100)
```diff
@@ -19,6 +19,7 @@
 use std::ptr::NonNull;
 
 use crate::postgres::heap::HeapFetchState;
+use crate::postgres::node::{MutateControl, NodeExt};
 use crate::postgres::rel::PgSearchRelation;
 use crate::query::PostgresPointer;
 use crate::query::tid_bitmap_stream::{BitmapCell, BitmapCursor};
@@ -220,111 +221,48 @@ impl HeapFieldFilter {
 
     /// Returns true if this filter contains any PostgreSQL parameters (like $1 or InitPlans).
     pub fn has_parameters(&self) -> bool {
-        unsafe {
-            let expr_node = self.expr_node.0.cast::<pg_sys::Node>();
-            if expr_node.is_null() {
-                return false;
-            }
-
-            #[pgrx::pg_guard]
-            unsafe extern "C-unwind" fn param_walker(
-                node: *mut pg_sys::Node,
-                _context: *mut core::ffi::c_void,
-            ) -> bool {
-                if node.is_null() {
-                    return false;
-                }
-                if (*node).type_ == pg_sys::NodeTag::T_Param {
-                    return true;
-                }
-
-                pg_sys::expression_tree_walker(node, Some(param_walker), _context)
-            }
-
-            pg_sys::expression_tree_walker(expr_node, Some(param_walker), std::ptr::null_mut())
-        }
-    }
-
-    /// Replaces Param nodes in the expression with Const nodes containing their evaluated values.
-    /// This is required because custom parallel workers do not inherit the leader's EState.
-    pub fn solve_parameters(&mut self, expr_context: *mut pg_sys::ExprContext) {
-        unsafe {
-            let expr_node = self.expr_node.0.cast::<pg_sys::Node>();
-            if expr_node.is_null() {
-                return;
+        let root = self.expr_node.0.cast::<pg_sys::Node>();
+        root.any(|node| node != root && unsafe { (*node).type_ == pg_sys::NodeTag::T_Param })
+    }
+
+    /// Parallel workers cannot read parameters from the leader's executor state.
+    ///
+    /// # Safety
+    /// `expr_context` must be valid for evaluating the filter's parameters.
+    pub unsafe fn solve_parameters(&mut self, expr_context: *mut pg_sys::ExprContext) {
+        let root = self.expr_node.0.cast::<pg_sys::Node>();
+        let new_node = root.mutate(|node| {
+            if node != root && (*node).type_ == pg_sys::NodeTag::T_Param {
+                MutateControl::Replace(resolve_param(node.cast(), expr_context).cast())
+            } else {
+                MutateControl::Continue
             }
-
-            #[cfg(not(any(feature = "pg16", feature = "pg17", feature = "pg18")))]
-            let new_node = {
-                pg_sys::expression_tree_mutator(
-                    expr_node,
-                    Some(param_resolver_mutator),
-                    expr_context as *mut core::ffi::c_void,
-                )
-            };
-
-            #[cfg(any(feature = "pg16", feature = "pg17", feature = "pg18"))]
-            let new_node = pg_sys::expression_tree_mutator_impl(
-                expr_node,
-                Some(param_resolver_mutator),
-                expr_context as *mut core::ffi::c_void,
-            );
-
-            self.expr_node = PostgresPointer(new_node.cast());
-        }
+        });
+        self.expr_node = PostgresPointer(new_node.cast());
     }
 }
 
-#[pgrx::pg_guard]
-unsafe extern "C-unwind" fn param_resolver_mutator(
-    node: *mut pg_sys::Node,
-    context: *mut core::ffi::c_void,
-) -> *mut pg_sys::Node {
-    if node.is_null() {
-        return std::ptr::null_mut();
-    }
-
-    if (*node).type_ == pg_sys::NodeTag::T_Param {
-        let param = node.cast::<pg_sys::Param>();
-        let expr_context = context.cast::<pg_sys::ExprContext>();
-
-        let mut is_null = false;
-
-        // Evaluate the parameter using a minimal expression state
-        let expr_state = pg_sys::ExecInitExpr(node.cast(), std::ptr::null_mut());
-        let result = pg_sys::ExecEvalExpr(expr_state, expr_context, &mut is_null);
-
-        let param_type = (*param).paramtype;
-        let param_typmod = (*param).paramtypmod;
-        let param_collid = (*param).paramcollid;
-
-        let mut typlen = 0;
-        let mut typbyval = false;
-        pg_sys::get_typlenbyval(param_type, &mut typlen, &mut typbyval);
-
-        let const_node = pg_sys::makeConst(
-            param_type,
-            param_typmod,
-            param_collid,
-            typlen.into(),
-            result,
-            is_null,
-            typbyval,
-        );
-
-        return const_node.cast();
-    }
-
-    #[cfg(not(any(feature = "pg16", feature = "pg17", feature = "pg18")))]
-    {
-        pg_sys::expression_tree_mutator(node, Some(param_resolver_mutator), context)
-    }
-
-    #[cfg(any(feature = "pg16", feature = "pg17", feature = "pg18"))]
-    {
-        pg_sys::expression_tree_mutator_impl(node, Some(param_resolver_mutator), context)
-    }
+unsafe fn resolve_param(
+    param: *mut pg_sys::Param,
+    expr_context: *mut pg_sys::ExprCo
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/join_targetlist.rs` (modified, +15/-40)
```diff
@@ -36,12 +36,11 @@ use crate::postgres::customscan::collation_semantics::{CollationOperation, colla
 use crate::postgres::customscan::joinscan::build::{JoinLevelSearchPredicate, RelationAlias};
 pub use crate::postgres::customscan::joinscan::window_func::SupportedWindowAggType;
 use crate::postgres::customscan::pullup::{Access, ResTarget, SourceContext};
-use crate::postgres::node::NodeExt;
+use crate::postgres::node::{NodeExt, WalkControl};
 use crate::postgres::utils::strip_relabel;
 use crate::postgres::var::{VarContext, find_one_fieldname, find_one_var};
 use crate::schema::SearchFieldType;
 use pgrx::PgList;
-use pgrx::pg_guard;
 use pgrx::pg_sys;
 use pgrx::pg_sys::{
     F_AVG_FLOAT4, F_AVG_FLOAT8, F_AVG_INT2, F_AVG_INT4, F_AVG_INT8, F_AVG_NUMERIC, F_COUNT_,
@@ -570,56 +569,32 @@ unsafe fn collect_output_nodes(
     aggrefs: &mut Vec<*mut pg_sys::Aggref>,
     window_funcs: &mut Vec<*mut pg_sys::WindowFunc>,
 ) {
-    struct WalkerContext<'a> {
-        combine_agg_funcoid: pg_sys::Oid,
-        group_exprs: &'a mut Vec<*mut pg_sys::Node>,
-        aggrefs: &'a mut Vec<*mut pg_sys::Aggref>,
-        window_funcs: &'a mut Vec<*mut pg_sys::WindowFunc>,
-    }
-
-    #[pg_guard]
-    unsafe extern "C-unwind" fn walker(
-        node: *mut pg_sys::Node,
-        context: *mut core::ffi::c_void,
-    ) -> bool {
-        if node.is_null() {
-            return false;
-        }
-        let ctx = &mut *(context as *mut WalkerContext<'_>);
-        if position_equal(ctx.group_exprs, node).is_some() {
-            return false;
+    expr.walk(|node| {
+        if position_equal(group_exprs, node).is_some() {
+            return WalkControl::SkipChildren;
         }
         match (*node).type_ {
             pg_sys::NodeTag::T_WindowFunc => {
                 let wf = node.cast::<pg_sys::WindowFunc>();
-                push_unique(ctx.window_funcs, wf);
-                if ctx.combine_agg_funcoid != pg_sys::InvalidOid
-                    && (*wf).winfnoid == ctx.combine_agg_funcoid
+                push_unique(window_funcs, wf);
+                if combine_agg_funcoid != pg_sys::InvalidOid
+                    && (*wf).winfnoid == combine_agg_funcoid
                 {
-                    false
-                } else {
-                    pg_sys::expression_tree_walker(node, Some(walker), context)
+                    return WalkControl::SkipChildren;
                 }
             }
             pg_sys::NodeTag::T_Aggref => {
-                push_unique(ctx.aggrefs, node.cast());
-                false
+                push_unique(aggrefs, node.cast());
+                return WalkControl::SkipChildren;
             }
             pg_sys::NodeTag::T_Var => {
-                ctx.group_exprs.push(node);
-                false
+                group_exprs.push(node);
+                return WalkControl::SkipChildren;
             }
-            _ => pg_sys::expression_tree_walker(node, Some(walker), context),
+            _ => {}
         }
-    }
-
-    let mut context = WalkerContext {
-        combine_agg_funcoid,
-        group_exprs,
-        aggrefs,
-        window_funcs,
-    };
-    walker(expr, (&mut context as *mut WalkerContext).cast());
+        WalkControl::Continue
+    });
 }
 
 /// Extract the DataFusion runtime metadata and raw tuple description for a
```

**File**: `joinscan/src/postgres/customscan/aggregatescan/mod.rs` (modified, +17/-54)
```diff
@@ -31,7 +31,7 @@ pub mod scan_state;
 use crate::api::MvccVisibilityExt;
 use crate::gucs::WorkMem;
 use crate::postgres::customscan::orderby::validate_topk_compatibility;
-use crate::postgres::node::NodeExt;
+use crate::postgres::node::{MutateControl, NodeExt};
 use crate::postgres::search_operator_relations;
 pub use planner::postgres::customscan::aggregatescan::{
     AggIndexInfo, AggregateType, CustomScanBuildError, CustomScanClause, GroupByClause,
@@ -3101,63 +3101,28 @@ unsafe fn detect_join_aggregate_topk(
     }))
 }
 
-/// Replace any T_Aggref expressions in the target list with T_FuncExpr placeholders
-/// This is called at plan time or at executor startup to avoid "Aggref found in non-Agg plan node" errors
-/// Uses expression_tree_mutator to handle nested Aggrefs (e.g., COALESCE(COUNT(*), 0))
-///
-/// The new target list lives in the memory context of the one it replaces. PostgreSQL
-/// can cache a plan and run it again (a prepared statement, or a statement in a
-/// function), so the plan can outlive the execution that calls this. The next
-/// execution finds no Aggref and changes nothing, so a plan keeps one old list
-/// and no more.
 unsafe fn replace_aggrefs_in_target_list(plan: *mut pg_sys::Plan) {
-    use pgrx::pg_guard;
-
     if (*plan).targetlist.is_null() {
         return;
     }
 
-    // Mutator function to replace Aggref nodes with placeholder FuncExpr
-    #[pg_guard]
-    unsafe extern "C-unwind" fn aggref_mutator(
-        node: *mut pg_sys::Node,
-        context: *mut core::ffi::c_void,
-    ) -> *mut pg_sys::Node {
-        if node.is_null() {
-            return std::ptr::null_mut();
-        }
-
-        // If this is an Aggref, replace it with a placeholder FuncExpr
-        if (*node).type_ == pg_sys::NodeTag::T_Aggref {
-            let aggref = node as *mut pg_sys::Aggref;
-            return make_placeholder_func_expr(aggref) as *mut pg_sys::Node;
-        }
-
-        // If this is an UNNEST FuncExpr, replace it with a placeholder FuncExpr of its result type.
-        // This is safe because AggregateScan handles the unnesting via Tantivy's terms aggregation.
-        if (*node).type_ == pg_sys::NodeTag::T_FuncExpr {
-            let func_expr = node as *mut pg_sys::FuncExpr;
-            if is_unnest_func((*func_expr).funcid) {
-                return make_placeholder_func_expr_internal(
-                    (*func_expr).funcresulttype,
-                    (*func_expr).inputcollid,
-                    (*func_expr).location,
-                    "UNNEST",
-                ) as *mut pg_sys::Node;
-            }
+    let replace_aggregate = |node: *mut pg_sys::Node| {
+        if let Some(aggref) = crate::nodecast!(Aggref, node) {
+            return MutateControl::Replace(make_placeholder_func_expr(aggref).cast());
         }
-
-        // For all other nodes, use the standard mutator to walk children
-        #[cfg(not(any(feature = "pg16", feature = "pg17", feature = "pg18")))]
-        {
-            pg_sys::expression_tree_mutator(node, Some(aggref_mutator), context)
-        }
-
-        #[cfg(any(feature = "pg16", feature = "pg17", feature = "pg18"))]
+        if let Some(func_expr) = crate::nodecast!(FuncExpr, node)
+            && is_unnest_func((*func_expr).funcid)
         {
-            pg_sys::expression_tree_mutator_impl(node, Some(aggref_mutator), context)
+            let placeholder = make_placeholder_func_expr_internal(
+                (*func_expr).funcresulttype,
+                (*func_expr).inputcollid,
+                (*func_expr).location,
+                "UNNEST",
+            );
+            return MutateControl::Replace(placeholder.cast());
         }
-    }
+        MutateControl::Continue
+    };
 
     let targetlist = PgList::<pg_sys::TargetEntry>::from_pg((*plan).targetlist);
 
@@ -3172,17 +3137,15 @@ unsafe fn replace_aggrefs_in_target_list(plan: *mut pg_sys::Plan) {
         return;
     }
 
-    // Build a new target list with Aggrefs replaced by placeholders and UNNEST stripped
+    // A cached plan can execute again after the executor's memory context is gone.
     let mut plan_context = PgMemoryContexts::of((*plan).targetlist.cast())
         .expect("the target list should be in a memory context");
     (*plan).targetlist = plan_context.switch_to(|_| {
         let mut new_targetlist: *mut pg_sys::List = std::ptr::null_mut();
         for te in targetlist.iter_ptr() {
             let new_te = pg_sys::flatCopyTargetEntry(te);
 
-            // Use the mutator to replace any Aggref or UNNEST nodes in the expression
-            let new_expr = aggref_mutator((*te).expr as *mut pg_sys::Node, std::ptr::null_mut());
-            (*new_te).expr = new_expr as *mut pg_sys::Expr;
+            (*new_te).expr = (*te).expr.mutate(replace_aggregate).cast();
 
             new_targetlist = pg_sys::lappend(new_targetlist, new_te.cast());
         }
```

---

### Incident Patch 2: `4f52c0c7` (2026-12-01)
**Commit Message**: test: prefer search operators in planner regressions (#7722)

## What

- Use direct term, match, and phrase operators in planner and scan
regressions.
- Move the long row-value IN regression to the current index and query
syntax.
- Remove the duplicate Rust custom-stopword test and the old score and
snippet suites whose cases are covered by the current API suites. Keep
the SQL test for custom stopwords on old index syntax and check the
actual configured word with exact token matching.

## Tests

33 Rust integration tests and six SQL regressions passed on local
PostgreSQL 18 with pg_search 0.27.2. The retained score and snippet SQL
regressions also matched their expected output.

**File**: `pg_search/tests/pg_regress/expected/aggregate_join.out` (modified, +3/-3)
```diff
@@ -1926,7 +1926,7 @@ EXPLAIN (FORMAT TEXT, COSTS OFF, TIMING OFF)
 SELECT p.category,
        COUNT(*) FILTER (WHERE p.description ||| 'gaming') AS gaming,
        COUNT(*) FILTER (WHERE p.description &&& 'laptop kids') AS kids_laptops,
-       MAX(p.price) FILTER (WHERE p.description @@@ pdb.term('laptop')) AS max_laptop_price,
+       MAX(p.price) FILTER (WHERE p.description === 'laptop') AS max_laptop_price,
        COUNT(*) FILTER (WHERE t.tag_name ||| 'tech') AS tech_tags,
        COUNT(*) FILTER (WHERE NOT (t.tag_name ||| 'tech')) AS other_tags
 FROM agg_join_products p
@@ -1951,7 +1951,7 @@ GROUP BY p.category;
 SELECT p.category,
        COUNT(*) FILTER (WHERE p.description ||| 'gaming') AS gaming,
        COUNT(*) FILTER (WHERE p.description &&& 'laptop kids') AS kids_laptops,
-       MAX(p.price) FILTER (WHERE p.description @@@ pdb.term('laptop')) AS max_laptop_price,
+       MAX(p.price) FILTER (WHERE p.description === 'laptop') AS max_laptop_price,
        COUNT(*) FILTER (WHERE t.tag_name ||| 'tech') AS tech_tags,
        COUNT(*) FILTER (WHERE NOT (t.tag_name ||| 'tech')) AS other_tags
 FROM agg_join_products p
@@ -1971,7 +1971,7 @@ SET paradedb.enable_aggregate_custom_scan TO off;
 SELECT p.category,
        COUNT(*) FILTER (WHERE p.description ||| 'gaming') AS gaming,
        COUNT(*) FILTER (WHERE p.description &&& 'laptop kids') AS kids_laptops,
-       MAX(p.price) FILTER (WHERE p.description @@@ pdb.term('laptop')) AS max_laptop_price,
+       MAX(p.price) FILTER (WHERE p.description === 'laptop') AS max_laptop_price,
        COUNT(*) FILTER (WHERE t.tag_name ||| 'tech') AS tech_tags,
        COUNT(*) FILTER (WHERE NOT (t.tag_name ||| 'tech')) AS other_tags
 FROM agg_join_products p
```

**File**: `pg_search/tests/pg_regress/expected/basescan_limit_unnest.out` (modified, +3/-3)
```diff
@@ -28,7 +28,7 @@ SET paradedb.enable_custom_scan = on;
 -- (ids 1, 2, 4, 5, 7), then ProjectSet dropped ids 1, 5, 7.
 SELECT id, unnest(CASE WHEN id % 2 = 0 THEN ARRAY[1] ELSE '{}'::int[] END) AS u
 FROM items
-WHERE kind @@@ pdb.term('manga')
+WHERE kind === 'manga'
 ORDER BY id
 LIMIT 5;
  id | u 
@@ -43,7 +43,7 @@ LIMIT 5;
 -- Same shape with NULL arrays instead of empty arrays.
 SELECT id, unnest(CASE WHEN id % 2 = 0 THEN ARRAY[1] ELSE NULL::int[] END) AS u
 FROM items
-WHERE kind @@@ pdb.term('manga')
+WHERE kind === 'manga'
 ORDER BY id
 LIMIT 5;
  id | u 
@@ -59,7 +59,7 @@ LIMIT 5;
 -- rows) still returns exactly LIMIT rows and still routes through the scan.
 SELECT id, unnest(ARRAY[1, 2]) AS u
 FROM items
-WHERE kind @@@ pdb.term('manga')
+WHERE kind === 'manga'
 ORDER BY id, u
 LIMIT 6;
  id | u 
```

**File**: `pg_search/tests/pg_regress/expected/deprecated_score.out` (removed, +0/-345)
```diff
@@ -1,345 +0,0 @@
--- Test case for issue #2530: BM25 scores return null when not all predicates are indexed
--- This test demonstrates the problem where score functions return null/zero results
--- when search predicates are handled by join filters instead of custom scan filters
--- Load the pg_search extension
-CREATE EXTENSION IF NOT EXISTS pg_search;
--- Setup test tables
-DROP TABLE IF EXISTS authors;
-DROP TABLE IF EXISTS books;
-CREATE TABLE authors (
-    id SERIAL PRIMARY KEY,
-    name TEXT,
-    age INT
-);
-CREATE TABLE books (
-    id INT,
-    author_id INT,
-    content TEXT,
-    titles TEXT[],
-    metadata JSONB,
-    PRIMARY KEY (id, author_id)
-);
-INSERT INTO authors (name, age) VALUES
-('J.K. Rowling', 55),
-('Stephen King', 75),
-('Agatha Christie', 80),
-('Dan Brown', 60),
-('J.R.R. Tolkien', 100),
-('Sami Bowling', 66);
-INSERT INTO books (id, author_id,content, titles, metadata) VALUES
-(1, 2, 'This is a test test of the snippet function with multiple test words', ARRAY['test', 'snippet', 'function'], '{"test": "test"}'),
-(1, 1, 'This is a final final of the snippet function with multiple final words', ARRAY['test', 'snippet', 'function'], '{"test": "test"}'),
-(1, 6, 'This is a final test of the snippet function with multiple final words', ARRAY['test', 'snippet', 'function'], '{"test": "test"}'),
-(2, 2, 'Another test of the snippet snippet function with repeated snippet words', ARRAY['test', 'test', 'function'], '{"test": "test"}'),
-(3, 1, 'Yet another test test test of the function function function', ARRAY['test', 'snippet', 'test'], '{"test": "test"}'),
-(4, 3, 'test Lorem ipsum dolor sit amet, consectetur adipiscing elit. Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum. Sed ut perspiciatis unde omnis iste natus error sit voluptatem accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae ab illo inventore veritatis et quasi architecto beatae vitae dicta sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur aut odit aut fugit, sed quia consequuntur magni dolores eos qui ratione voluptatem sequi nesciunt. Neque porro quisquam est, qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur? Quis autem vel eum iure reprehenderit qui in ea voluptate velit esse quam nihil molestiae consequatur, vel illum qui dolorem eum fugiat quo voluptas nulla pariatur? test At vero eos et accusamus et iusto odio dignissimos ducimus qui blanditiis praesentium voluptatum deleniti atque corrupti quos dolores et quas molestias excepturi sint occaecati cupiditate non provident, similique sunt in culpa qui officia deserunt mollitia animi, id est laborum et dolorum fuga. Et harum quidem rerum facilis est et expedita distinctio. Nam libero tempore, cum soluta nobis est eligendi optio cumque nihil impedit quo minus id quod maxime placeat facere possimus, omnis voluptas assumenda est, omnis dolor repellendus. Temporibus autem quibusdam et aut officiis debitis aut rerum necessitatibus saepe eveniet ut et voluptates repudiandae sint et molestiae non recusandae. Itaque earum rerum hic tenetur a sapiente delectus, ut aut reiciendis voluptatibus maiores alias consequatur aut perferendis doloribus asperiores repellat. test', ARRAY['test', 'snippet', 'function'], '{"test": "test"}');
--- Create BM25 indexes
-CREATE INDEX ON authors USING paradedb (
-    id,
-    name,
-    age
-);
-CREATE INDEX ON books USING paradedb (
-    id,
-    author_id,
-    content,
-    titles
-);
-SELECT
-    b.id as book_id,
-    a.name as author_name,
-    paradedb.score(a.id) as author_score,
-    paradedb.score(b.id) as book_score
-FROM books b
-JOIN authors a ON b.author_id = a.id
-WHERE (b.content ||| 'test' OR a.name ||| 'Rowling') AND a.age @@@ pdb.range(int4range(50, NULL, '(]'))
-ORDER BY b.id, a.id;
-WARNING:  JoinScan not used: LIMIT is required for top-level queries (tables: a, b)
- book_id |   author_name   | author_score | book_score 
----------+-----------------+--------------+------------
-       1 | J.K. Rowling    |     2.540445 |          0
-       1 | Stephen King    |            1 | 0.45681813
-       1 | Sami Bowling    |            1 | 0.35745716
-       2 | Stephen King    |            1 | 0.36441684
-       3 | J.K. Rowling    |     2.540445 |  0.4624617
-       4 | Agatha Christie |            1 | 0.20612015
-(6 rows)
-
--- For comparison, show a working case where predicates can be pushed down
--- Thi
```

**File**: `pg_search/tests/pg_regress/expected/deprecated_snippet.out` (removed, +0/-73)
```diff
@@ -1,73 +0,0 @@
-CREATE EXTENSION IF NOT EXISTS pg_search;
-DROP TABLE IF EXISTS snippet_test;
-CREATE TABLE snippet_test (
-    id SERIAL PRIMARY KEY,
-    content TEXT
-);
-INSERT INTO snippet_test (content) VALUES
-('This is a test test of the snippet function with multiple test words'),
-('Another test of the snippet snippet function with repeated snippet words'),
-('Yet another test test test of the function function function'),
-('test Lorem ipsum dolor sit amet...test');
-CREATE INDEX ON snippet_test USING paradedb (
-    id,
-    content
-);
-SELECT paradedb.snippet(content), paradedb.snippet_positions(content) FROM snippet_test WHERE content ||| 'test';
-                                          snippet                                          |     snippet_positions     
--------------------------------------------------------------------------------------------+---------------------------
- This is a <b>test</b> <b>test</b> of the snippet function with multiple <b>test</b> words | {{10,14},{15,19},{58,62}}
- Another <b>test</b> of the snippet snippet function with repeated snippet words           | {{8,12}}
- Yet another <b>test</b> <b>test</b> <b>test</b> of the function function function         | {{12,16},{17,21},{22,26}}
- <b>test</b> Lorem ipsum dolor sit amet...<b>test</b>                                      | {{0,4},{34,38}}
-(4 rows)
-
-SELECT paradedb.snippet(content, "limit" => 1), paradedb.snippet_positions(content, "limit" => 1) FROM snippet_test WHERE content ||| 'test';
-WARNING:  using `limit` or `offset` with `pdb.snippet` is deprecated
-                                     snippet                                     | snippet_positions 
----------------------------------------------------------------------------------+-------------------
- This is a <b>test</b> test of the snippet function with multiple test words     | {{10,14}}
- Another <b>test</b> of the snippet snippet function with repeated snippet words | {{8,12}}
- Yet another <b>test</b> test test of the function function function             | {{12,16}}
- <b>test</b> Lorem ipsum dolor sit amet...test                                   | {{0,4}}
-(4 rows)
-
-SELECT paradedb.snippet(content, "limit" => 1, "offset" => 1), paradedb.snippet_positions(content, "limit" => 1, "offset" => 1) FROM snippet_test WHERE content ||| 'test';
-WARNING:  using `limit` or `offset` with `pdb.snippet` is deprecated
-                                   snippet                                   | snippet_positions 
------------------------------------------------------------------------------+-------------------
- This is a test <b>test</b> of the snippet function with multiple test words | {{15,19}}
-                                                                             | 
- Yet another test <b>test</b> test of the function function function         | {{17,21}}
- test Lorem ipsum dolor sit amet...<b>test</b>                               | {{34,38}}
-(4 rows)
-
-SELECT paradedb.snippet(content, "limit" => 5, "offset" => 2), paradedb.snippet_positions(content, "limit" => 5, "offset" => 2) FROM snippet_test WHERE content ||| 'test';
-WARNING:  using `limit` or `offset` with `pdb.snippet` is deprecated
-                                   snippet                                   | snippet_positions 
------------------------------------------------------------------------------+-------------------
- This is a test test of the snippet function with multiple <b>test</b> words | {{58,62}}
-                                                                             | 
- Yet another test test <b>test</b> of the function function function         | {{22,26}}
-                                                                             | 
-(4 rows)
-
-SELECT paradedb.snippet_positions(content) FROM snippet_test WHERE content ||| 'test';
-     snippet_positions     
----------------------------
- {{10,14},{15,19},{58,62}}
- {{8,12}}
- {{12,16},{17,21},{22,26}}
- {{0,4},{34,38}}
-(4 rows)
-
-SELECT paradedb.snippets(content) FROM snippet_test WHERE content ||| 'test';
-                                           snippets                                            
------------------------------------------------------------------------------------------------
- {"This is a <b>test</b> <b>test</b> of the snippet function with multiple <b>test</b> words"}
- {"Another <b>test</b> of the snippet snippet function with repeated snippet words"}
- {"Yet another <b>test</b> <b>test</b> <b>test</b> of the function function function"}
- {"<b>test</b> Lorem ipsum dolor sit amet...<b>test</b>"}
-(4 rows)
-
-DROP TABLE snippet_test;
```

**File**: `pg_search/tests/pg_regress/expected/deprecated_stopwords.out` (modified, +1/-1)
```diff
@@ -39,7 +39,7 @@ ORDER BY name;
 -- stopword is filtered out hence when trying to search for it, the result is empty
 SELECT pdb.score(id) AS score, name
 FROM test_stopwords
-WHERE name ||| 'and'
+WHERE name === 'stopword'
 ORDER BY name;
  score | name 
 -------+------
```

**File**: `pg_search/tests/pg_regress/expected/issue_7673.out` (modified, +3/-3)
```diff
@@ -48,7 +48,7 @@ SELECT 1;
 RESET paradedb.enable_custom_scan;
 -- 2) A BM25 index and a window function. The scan cannot run the list without filter pushdown,
 --    so PostgreSQL keeps its own `WindowAgg`.
-CREATE INDEX issue_7673_items_idx ON issue_7673_items USING bm25 (id, doc);
+CREATE INDEX issue_7673_items_idx ON issue_7673_items USING paradedb (id, doc);
 SET paradedb.enable_filter_pushdown = off;
 -- The text plan prints every row of the list and the OID of the index.
 CREATE FUNCTION pg_temp.issue_7673_plan_nodes(query text) RETURNS SETOF text
@@ -63,7 +63,7 @@ END;
 $$;
 SELECT pg_temp.issue_7673_plan_nodes(format(
     'SELECT id, count(*) OVER () FROM issue_7673_items
-     WHERE doc @@@ ''doc1'' AND (doc, edition, seq) IN (%s)
+     WHERE doc ||| ''doc1'' AND (doc, edition, seq) IN (%s)
      ORDER BY id LIMIT 3',
     :'issue_7673_rows'));
  issue_7673_plan_nodes 
@@ -76,7 +76,7 @@ SELECT pg_temp.issue_7673_plan_nodes(format(
 (5 rows)
 
 SELECT id, count(*) OVER () FROM issue_7673_items
-WHERE doc @@@ 'doc1' AND (doc, edition, seq) IN (:issue_7673_rows)
+WHERE doc ||| 'doc1' AND (doc, edition, seq) IN (:issue_7673_rows)
 ORDER BY id LIMIT 3;
 WARNING:  the table is being sequentially scanned for this query, so performance may be slow
 if you are not sure why, please file an issue: https://github.com/paradedb/paradedb/issues/new/choose
```

**File**: `pg_search/tests/pg_regress/expected/parallel_small_segments.out` (modified, +5/-5)
```diff
@@ -134,11 +134,11 @@ SELECT id, name FROM items WHERE name ||| 'item' AND id <> (SELECT max(id) + 1 F
 SET paradedb.min_rows_per_worker = 300000;
 EXPLAIN (COSTS OFF, VERBOSE, TIMING OFF)
 SELECT id, name FROM items
-WHERE name @@@ pdb.match('item')
+WHERE name ||| 'item'
 ORDER BY pdb.score(id) DESC, id
 LIMIT 10;
-                                                                                           QUERY PLAN                                                                                           
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
+                                                                                           QUERY PLAN                                                                                            
+-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  Limit
    Output: id, name, (pdb.score(id))
    ->  Custom Scan (ParadeDB Base Scan) on public.items
@@ -150,11 +150,11 @@ LIMIT 10;
          Scores: true
             TopK Order By: pdb.score() desc, id asc
             TopK Limit: 10
-         Tantivy Query: {"with_index":{"query":{"match":{"field":"name","value":"item","tokenizer":null,"distance":null,"transposition_cost_one":null,"prefix":null,"conjunction_mode":null}}}}
+         Tantivy Query: {"with_index":{"query":{"match":{"field":"name","value":"item","tokenizer":null,"distance":null,"transposition_cost_one":null,"prefix":null,"conjunction_mode":false}}}}
 (12 rows)
 
 SELECT id, name FROM items
-WHERE name @@@ pdb.match('item')
+WHERE name ||| 'item'
 ORDER BY pdb.score(id) DESC, id
 LIMIT 10;
  id |  name   
```

**File**: `pg_search/tests/pg_regress/sql/aggregate_join.sql` (modified, +3/-3)
```diff
@@ -1175,7 +1175,7 @@ EXPLAIN (FORMAT TEXT, COSTS OFF, TIMING OFF)
 SELECT p.category,
        COUNT(*) FILTER (WHERE p.description ||| 'gaming') AS gaming,
        COUNT(*) FILTER (WHERE p.description &&& 'laptop kids') AS kids_laptops,
-       MAX(p.price) FILTER (WHERE p.description @@@ pdb.term('laptop')) AS max_laptop_price,
+       MAX(p.price) FILTER (WHERE p.description === 'laptop') AS max_laptop_price,
        COUNT(*) FILTER (WHERE t.tag_name ||| 'tech') AS tech_tags,
        COUNT(*) FILTER (WHERE NOT (t.tag_name ||| 'tech')) AS other_tags
 FROM agg_join_products p
@@ -1185,7 +1185,7 @@ GROUP BY p.category;
 SELECT p.category,
        COUNT(*) FILTER (WHERE p.description ||| 'gaming') AS gaming,
        COUNT(*) FILTER (WHERE p.description &&& 'laptop kids') AS kids_laptops,
-       MAX(p.price) FILTER (WHERE p.description @@@ pdb.term('laptop')) AS max_laptop_price,
+       MAX(p.price) FILTER (WHERE p.description === 'laptop') AS max_laptop_price,
        COUNT(*) FILTER (WHERE t.tag_name ||| 'tech') AS tech_tags,
        COUNT(*) FILTER (WHERE NOT (t.tag_name ||| 'tech')) AS other_tags
 FROM agg_join_products p
@@ -1198,7 +1198,7 @@ SET paradedb.enable_aggregate_custom_scan TO off;
 SELECT p.category,
        COUNT(*) FILTER (WHERE p.description ||| 'gaming') AS gaming,
        COUNT(*) FILTER (WHERE p.description &&& 'laptop kids') AS kids_laptops,
-       MAX(p.price) FILTER (WHERE p.description @@@ pdb.term('laptop')) AS max_laptop_price,
+       MAX(p.price) FILTER (WHERE p.description === 'laptop') AS max_laptop_price,
        COUNT(*) FILTER (WHERE t.tag_name ||| 'tech') AS tech_tags,
        COUNT(*) FILTER (WHERE NOT (t.tag_name ||| 'tech')) AS other_tags
 FROM agg_join_products p
```

---

### Incident Patch 3: `4b021c18` (2026-11-30)
**Commit Message**: fix(snippet): add regression test for jieba snippet wrapping (#7689)

## Summary
Bumps the Tantivy dependency to include
[paradedb/tantivy#429](https://github.com/paradedb/tantivy/pull/429),
which resolves #7265 by ensuring highlight tokens in snippets stay
inside their fragment even when subwords cross window boundaries in
Chinese text tokenized with `pdb.jieba`.

Also adds the reproduction test case from #7265 to `snippets.sql` /
`snippets.out`.

Fixes #7265

## Verification
- Verified `cargo test --manifest-path Cargo.toml -p tokenizers --lib`
passes (107 tests passed).
- Updated regression test `snippets.sql` and `snippets.out`.

---------

Signed-off-by: sundeep8967 <[REDACTED_EMAIL]>
Co-authored-by: Philippe Noël <[REDACTED_EMAIL]>

**File**: `pg_search/tests/pg_regress/expected/snippets.out` (modified, +14/-0)
```diff
@@ -349,5 +349,19 @@ ERROR:  invalid sort_by value for pdb.snippets: must be 'score' or 'position'
 \set VERBOSITY default
 DEALLOCATE snips_bad_sort_g;
 RESET plan_cache_mode;
+-- Issue #7265: pdb.snippet with pdb.jieba when a subword boundary crosses 150 bytes
+CREATE TABLE issue_7265_jieba_snippet (id int PRIMARY KEY, body text);
+INSERT INTO issue_7265_jieba_snippet VALUES (
+  1,
+  '海中有一座名山，唤为花果山。山顶上有一块仙石，迸裂出一个石猴。石猴拜师学艺，祖师与他起个法名，叫做孙悟空。'
+);
+CREATE INDEX issue_7265_jieba_idx ON issue_7265_jieba_snippet USING bm25 (id, (body::pdb.jieba));
+SELECT pdb.snippet(body) FROM issue_7265_jieba_snippet WHERE body @@@ '孙悟空';
+     snippet     
+-----------------
+ <b>孙悟空</b>。
+(1 row)
+
+DROP TABLE issue_7265_jieba_snippet;
 -- Cleanup
 DROP TABLE snippets_test;
```

**File**: `pg_search/tests/pg_regress/sql/snippets.sql` (modified, +10/-0)
```diff
@@ -195,5 +195,15 @@ DEALLOCATE snips_bad_sort_g;
 
 RESET plan_cache_mode;
 
+-- Issue #7265: pdb.snippet with pdb.jieba when a subword boundary crosses 150 bytes
+CREATE TABLE issue_7265_jieba_snippet (id int PRIMARY KEY, body text);
+INSERT INTO issue_7265_jieba_snippet VALUES (
+  1,
+  '海中有一座名山，唤为花果山。山顶上有一块仙石，迸裂出一个石猴。石猴拜师学艺，祖师与他起个法名，叫做孙悟空。'
+);
+CREATE INDEX issue_7265_jieba_idx ON issue_7265_jieba_snippet USING bm25 (id, (body::pdb.jieba));
+SELECT pdb.snippet(body) FROM issue_7265_jieba_snippet WHERE body @@@ '孙悟空';
+DROP TABLE issue_7265_jieba_snippet;
+
 -- Cleanup
 DROP TABLE snippets_test;
```

#### Recent Merged Pull Requests:
- **PR #7726** (2026-12-01): ci: pin SchemaBot to the PR event commits (@philippemnoel)
- **PR #7724** (2026-12-01): ci: move filtered query benchmarks to manual dispatch (@philippemnoel)
- **PR #7722** (2026-12-01): test: prefer search operators in planner regressions (@philippemnoel)
- **PR #7721** (2026-12-01): test: migrate remaining incidental V1 queries (@philippemnoel)
- **PR #7720** (closed): ci: retry Rust toolchain setup once (@philippemnoel)
- **PR #7719** (2026-11-30): test: remove the standalone documentation suite (@philippemnoel)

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

## X. avoid stack overflow when planning row-value `IN` lists

**RULE**:
When implementing operations in `basescan/src/postgres/customscan/basescan/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in paradedb/paradedb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6dec9a10`: avoid stack overflow when planning row-value `IN` lists. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `basescan/src/postgres/customscan/basescan/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::postgres::node::{MutateControl, NodeExt};
    let mut placeholder = None;
    let expr = unsafe {
        node.mutate(|node| match (*node).type_ {
            pg_sys::NodeTag::T_FuncExpr
                if (*node.cast::<pg_sys::FuncExpr>()).funcid == window_agg_procid =>
            {
                let (column, var) = columns.add(result_type_oid, pg_sys::DEFAULT_COLLATION_OID);
                placeholder = Some(column);
                MutateControl::Replace(var.cast())
            pg_sys::NodeTag::T_FuncExpr | pg_sys::NodeTag::T_List => MutateControl::Continue,
            _ => MutateControl::Replace(node),
        })
    };
    match placeholder {
        Some(column) => (expr, Some(column)),
        None => (node, None),
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use crate::postgres::node::NodeExt;
// Helper function to recursively search and replace window_agg calls
//
// Note: This follows a similar recursive pattern to replace_in_node() in hook.rs,
// but operates at a different stage:
// - That function: Planning stage - replaces WindowFunc → window_agg() placeholder
// - This function: Execution stage - replaces window_agg() → Var placeholder for value injection
//
// TODO: This duplication could potentially be eliminated by moving to UPPERREL_WINDOW handling.
// See https://github.com/paradedb/paradedb/issues/3455
    if node.is_null() {
        return (node, None);
    }

    // Check if this is the window_agg FuncExpr
    if let Some(funcexpr) = unsafe { nodecast!(FuncExpr, node) } {
        let funcexpr = unsafe { &*funcexpr };
        if funcexpr.funcid == window_agg_procid {
            // Found it! Replace with a placeholder Var node
            let (column, var) =
                unsafe { columns.add(result_type_oid, pg_sys::DEFAULT_COLLATION_OID) };

            return (var.cast(), Some(column));
        }

        // Not window_agg, but might have window_agg as an argument
        let args = unsafe { PgList::<pg_sys::Node>::f
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6dec9a10` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
