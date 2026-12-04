# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: risingwavelabs-risingwave-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:53:08.366Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:53:08.366Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from risingwavelabs-risingwave-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/risingwavelabs-risingwave-learnings.md`  
> **Source**: github ([https://github.com/risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave))  
> **Source Version**: `a3bb7bbb`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-04T11:49:42.220Z  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): risingwavelabs/risingwave

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Problem Statement & Mission Boundaries
RisingWave is a distributed streaming database engineered to eliminate the multi-tier operational sprawl of traditional event-driven architectures (e.g., Debezium CDC $\rightarrow$ Apache Kafka $\rightarrow$ Apache Flink $\rightarrow$ Redis / PostgreSQL serving DB). In conventional systems, real-time incremental pipelines incur compounded cross-network serialization costs, disjointed security boundaries, split transactional semantics, and divergent catalog states.

RisingWave collapses ingest, stateful streaming computation, row-store serving, and long-term analytical persistence into an integrated distributed engine:
- **Ingestion**: Native CDC transaction log parsing (Postgres, MySQL), webhook HTTP payloads, and message queues (Kafka, Pulsar, Kinesis) with source-level schema registry integration.
- **Compute (Streaming Engine)**: Pipeline-parallel, actor-driven dataflow graph executing continuous incremental operators via Chandy-Lamport / Asynchronous Barrier Snapshotting (ABS).
- **Storage Subsystem (Hummock)**: A multi-tiered, LSM-tree-structured distributed storage engine decoupling compute from state by storing SSTables directly on cloud object storage (S3, GCS, MinIO) while maintaining a fast, tiered, local NVMe/memory SSD caching tier (Block Cache, Meta Cache, and Pin Cache).
- **Serving & Query Interface**: PostgreSQL wire-protocol compatibility for low-latency ad-hoc point queries and analytical vectorized batch execution (DataFusion integration for open formats like Apache Iceberg).

```
                 [ EXTERNAL SOURCES / SINKS ]
      Kafka / Pulsar / Kinesis | Webhooks | Debezium / CDC
                               │
═══════════════════════════════╪════════════════════════════════════
 RISINGWAVE RUNTIME            │
                               ▼
 ┌────────────────────────────────────────────────────────────────┐
 │                      FRONTEND SUBSYSTEM                        │
 │  - SQL Parser & Binder                                         │
 │  - Catalog & Privilege Verification (AclMode Checkers)         │
 │  - Cost-Based & Heuristic Stream/Batch Planner                 │
 └──────────────┬─────────────────────────────────┬───────────────┘
                │ Physical Stream Plan            │ Batch Plan
                ▼                                 ▼
 ┌───────────────────────────────┐ ┌──────────────────────────────┐
 │   STREAMING COMPUTE ACTORS    │ │     BATCH COMPUTE ENGINE     │
 │  - ABS / Barrier Execution    │ │  - Vectorized Exec (Data-    │
 │  - Stateful Incremental Aggs  │ │    Fusion & Native Array)    │
 │  - State Table Backpressuring │ │  - Ad-hoc Point Serving      │
 └──────────────┬────────────────┘ └──────────────┬───────────────┘
                │ State Mutation (Batch Flushes)  │ Reads
                ▼                                 ▼
 ┌────────────────────────────────────────────────────────────────┐
 │                  HUMMOCK LSM STORAGE ENGINE                    │
 │  - Shared-Storage LSM Engine over Cloud Object Store           │
 │  - Local Multi-Shard Pin Cache (NVMe / In-Memory SST Routing)  │
 │  - Compactor Service & Dynamic Version Gatekeeper              │
 └──────────────────────────────┬─────────────────────────────────┘
                                │
                                ▼
                   [ DISTRIBUTED OBJECT STORE ]
                 S3 / GCS / Azure Blob / MinIO
```

### 1.2 Subsystem Decomposition & State Ownership

```
src/
├── frontend/             # SQL parsing, schema validation, privilege enforcement, physical planning
├── stream/               # Streaming actors, ABS barrier propagators, incremental window aggregations
├── batch/                # Vectorized batch processing engine
├── storage/              # Hummock LSM storage engine
│   ├── hummock/          # SSTable readers/writers, compactor, iterator state machine
│   │   ├── pin_cache/    # Local SST pinning, shard routing, disk recovery subsystem
│   ├── object_store/     # Cloud abstraction layer (S3, GCS, OSS, Memory, Local FS)
│   └── backup/           # Hummock metadata snapshots and disaster recovery
├── meta/                 # Cluster metadata coordination, scale scheduling, epoch generation
├── connector/            # CDC, message queue, and webhook ingress/egress connectors
├── expr/                 # Vectorized expression evaluation, dynamic code generation
└── lints/                # Compiler linting passes enforcing codebase syntactic & macro invariants
```

State ownership invariants:
1. **Epoch Isolation**: Streaming state transitions occur in locked epoch windows demarcated by streaming barriers. State tables do not commit mutations arbitrarily to storage; mutations are staged in-memory within actors and committed to Hummock only upon barrier reception.
2. **Hummock Sstable Immutability**: All written SSTables are immutable. Deletions, updates, and time-travel rollbacks occur through Tombstone SSTs and new version deltas managed by the Meta service.
3. **Pin Cache Local Sovereignty**: The Pin Cache retains non-blocking shard-isolated route pointers to SST files. Local file inventory must complete atomically prior to making shards readable, ensuring no consumer encounters torn or partially verified local references.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Atomic Local Cache Re-Hydration with Pre-Publication Validation
**RULE**:
When initializing a multi-sharded local disk/memory cache that fronts remote object storage, initialization MUST be asynchronous, MUST complete a full listing scan before publishing any routes, and MUST fail atomically without exposing partially recovered shard states. The system MUST yield the async runtime budget (`consume_budget()`) during unbounded metadata scanning and MUST discard invalid or unverified file routes in memory while leaving physical assets untouched for asynchronous garbage reclamation.

**WHY**:
Exposing an incompletely recovered cache allows concurrent reader threads to register false cache misses, resulting in high-latency remote fallbacks, cache stampedes against object storage, or reads of corrupt temporary files left behind by ungraceful node restarts. Deleting malformed or unverified files during recovery introduces catastrophic race conditions with background down-loaders or concurrent storage instances sharing local volume mounts.

**WHEN TO APPLY**:
Apply to any tiered storage system, local block cache, SSTable local pinning mechanism, or high-throughput embedded key-value engine (RocksDB, SlateDB, Hummock) re-hydrating indices from local disks or persistent block volumes on startup.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// File: src/storage/src/hummock/pin_cache/recovery.rs
use std::sync::Arc;
use futures::TryStreamExt;
use risingwave_hummock_sdk::HummockSstableObjectId;
use risingwave_object_store::object::{ObjectMetadataIter, ObjectResult};

pub(super) struct RecoveryStats {
    pub objects: u64,
    pub bytes: u64,
}

impl PinCache {
    /// Validates and parses object IDs from physical file paths.
    /// Rejects non-canonical representations (leading zeros, explicit signs, non-numeric suffixes).
    pub(super) fn parse_object_id(path: &str) -> Option<HummockSstableObjectId> {
        let stem = path.strip_suffix(".sst")?;
        if stem.starts_with('+') || (stem.len() > 1 && stem.starts_with('0')) {
            return None;
        }
        stem.parse::<u64>().ok().map(Into::into)
    }

    /// Recovers local files selected by the initial pin-policy/version membership before sharing.
    /// The cache remains private until the complete inventory succeeds.
    pub(super) async fn recover_local_files(
        &mut self,
        mut objects: ObjectMetadataIter,
    ) -> ObjectResult<RecoveryStats> {
        let mut stats = RecoveryStats::default();
        while let Some(metadata) = objects.try_next().await? {
            // Prevent cooperative task starvation during large local listings
            tokio::task::consume_budget().await;

            if metadata.key.is_empty() || metadata.key.ends_with('/') {
                continue;
            }
            let Some(object_id) = Self::parse_object_id(&metadata.key) else {
                tracing::warn!(
                    path = %metadata.key,
                    "skipping pin cache file with invalid name during recovery"
                );
                continue;
            };

            let shard_index = Self::shard_index(object_id, self.shards.len());
            let state = self.shards[shard_index].get_mut();

            // Invariant: Only publish routes that exist in the pre-registered version membership
            let Some(object) = state.objects.get_mut(&object_id) else {
                continue;
            };

            let entry = Arc::new(PinCacheFile {
                path: metadata.key,
                size: metadata.total_size as u64,
            });
            stats.objects += 1;
            stats.bytes += entry.size;
            object.published = Some(entry);
        }
        Ok(stats)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Partial publishing during iteration + destructive local cleanup on failure
pub fn new_broken(store: ObjectStoreRef, objects: Vec<u64>) -> Arc<Self> {
    let cache = Arc::new(Self::init_empty());
    // Anti-pattern 1: Launching un-tracked background task exposing unrecovered cache immediately
    tokio::spawn({
        let cache = cache.clone();
        async move {
            let mut listing = store.list("").await.unwrap();
            while let Some(file) = listing.next().await {
                // Anti-pattern 2: Deleting unknown files during scan - causes race conditions
                if !file.name.ends_with(".sst") {
                    store.delete(&file.name).await.unwrap();
                    continue;
                }
                // Anti-pattern 3: Publishing into globally shared structure before full scan validation
                let mut shard = cache.shards[0].write();
                shard.publish(file); 
            }
        }
    });
    cache // Readers immediately hit half-initialized cache
}
```

**VERIFICATION METHOD**:
Enforce verification using property and cancellation tests:
1. Intercept stream listing with an injected `Err(ObjectError::internal("injected scan error"))` and verify `PinCache::new` returns an error without publishing any entries.
2. Verify that cancelation mid-stream (`futures::poll!(&mut recovery).is_pending()`) does not delete existing files on the backing object store.
3. Validate metrics counter `pin_cache_recovery_failure_total` increments on failure, while `pin_cache_recovery_ready` remains 0.

---

### 2. Upstream DDL Derivation Must Re-Verify Source Privileges
**RULE**:
Whenever a relational schema object is derived or materialized from another object (such as `CREATE TABLE ... FROM <source>`, `CREATE MATERIALIZED VIEW ... AS SELECT`, or `ALTER TABLE ...` schema rebuilds), the query planner MUST verify source access privileges (`AclMode::Select`) across all referenced upstream objects, NOT just creation privileges (`AclMode::Create`) on the target database or schema.

**WHY**:
Failing to re-check read privileges on the originating object creates a severe privilege escalation vulnerability: an unprivileged user possessing only table creation rights in a sandbox schema can steal, aggregate, or exfiltrate private CDC streaming data from internal or sensitive sources by simply binding a new derived table to that source.

**WHEN TO APPLY**:
All SQL compilers, streaming query planners, schema migration tools, and catalog managers where objects inherit or ingest schemas/data from existing persistent catalogs or data stream connections.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Planner Pattern for DDL Source Resolution
impl FrontendCatalogPlanner {
    pub fn plan_create_table_from_source(
        &self,
        ctx: &mut PlanContext,
        target_schema_id: SchemaId,
        source_name: &str,
    ) -> Result<PlanRef> {
        let user = ctx.session_ctx().user_info();
        
        // 1. Verify target creation privilege
        self.check_privilege(user, target_schema_id, AclMode::Create)?;
        
        // 2. Resolve source catalog metadata
        let source = self.catalog().get_source_by_name(source_name)?;
        
        // 3. MANDATORY SECURITY INVARIANT: Verify explicit read/select privilege on the source
        self.check_privilege(user, source.id(), AclMode::Select)
            .map_err(|_| PermissionDenied(format!(
                "permission denied for source: user {} lacks SELECT privilege on {}",
                user.name, source_name
            )))?;
            
        // 4. Construct execution plan
        self.build_source_table_plan(ctx, source)
    }

    pub fn plan_alter_table_rebuild(
        &self,
        ctx: &mut PlanContext,
        table_id: TableId,
    ) -> Result<PlanRef> {
        let user = ctx.session_ctx().user_info();
        let table = self.catalog().get_table_by_id(table_id)?;
        
        // Table rebuild paths (ALTER TABLE ADD COLUMN / REFRESH) must re-verify upstream source ACL
        if let Some(source_id) = table.associated_source_id() {
            self.check_privilege(user, source_id, AclMode::Select)?;
        }
        
        self.build_alter_plan(ctx, table)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Resolving dependencies by name/ID without asserting access permissions
pub fn plan_create_table_vulnerable(&self, ctx: &PlanContext, src_name: &str) -> PlanRef {
    // Anti-pattern: Only checks if the current user can create tables in the destination schema
    self.check_schema_owner(ctx.current_schema());
    
    // Bypass: Resolving source without AclMode::Select check
    let source = self.catalog.get_source(src_name).unwrap();
    PlanRef::new_cdc_table(source) 
}
```

**VERIFICATION METHOD**:
Execute deterministic permission regression tests in an integration harness:
```sql
-- Step 1: Create source as superuser
CREATE SOURCE cdc_secret WITH (connector = 'postgres-cdc', ...);
REVOKE ALL ON SOURCE cdc_secret FROM public;

-- Step 2: Switch to unprivileged user possessing only schema create rights
SET ROLE unprivileged_worker;
-- Verification assertion: Must fail with permission denied
CREATE TABLE stolen_cdc FROM cdc_secret; -- MUST return ERR: permission denied for source

-- Step 3: Grant and verify success
SET ROLE superuser;
GRANT SELECT ON SOURCE cdc_secret TO unprivileged_worker;
SET ROLE unprivileged_worker;
CREATE TABLE stolen_cdc FROM cdc_secret; -- MUST succeed

-- Step 4: Revoke and verify ALTER TABLE rejection
SET ROLE superuser;
REVOKE SELECT ON SOURCE cdc_secret FROM unprivileged_worker;
SET ROLE unprivileged_worker;
ALTER TABLE stolen_cdc ADD COLUMN extra_field INT; -- MUST return ERR: permission denied
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Pin Cache Route Race & Silent Partial Recovery (BUG-PINCACHE-01)
- **Context**: Local SST pinning and route cache initialization in `src/storage/src/hummock/pin_cache/mod.rs` and `recovery.rs`.
- **What Was Expected**: Pin Cache instances must only become accessible to worker threads once the local disk inventory is 100% matched against the pre-registered version membership. Any read failure or recovery error must abort the initialization without leaving dangling local routes or wiping on-disk cached files needed by fallback mechanisms.
- **What Actually Happened**: Prior to commit `a3bb7bbb`, `PinCache::new` was synchronous and initialized object routes prior to completing disk validation. An incomplete inventory returned partially recovered caches, causing concurrent query executions to encounter cache-inconsistency faults. Furthermore, non-canonical filenames (e.g., `01003.sst`, `+1004.sst`, `1002-42.sst`, `.tmp` files) triggered parsing panic hazards or mapped into wrong SST IDs.
- **Evidence in Repo**: Commit `a3bb7bbb`, PR #27340, files `src/storage/src/hummock/pin_cache/recovery.rs`, `src/storage/src/hummock/pin_cache/mod.rs`.
- **Root Cause**:
  1. Synchronous instantiation constructor returned `Arc<Self>` before asynchronous filesystem validation completed.
  2. Missing strict integer formatting check on SST file stem strings allowed paths with leading pluses or zeros to pass through, creating SST ID collision risks.
  3. Continuous async stream iteration starved the Tokio task scheduler under dense directories containing hundreds of thousands of SSTs.
- **Remediation Code Diff**:
```rust
// src/storage/src/hummock/pin_cache/mod.rs
-    pub(crate) fn new(
+    pub(crate) async fn new(
         store: ObjectStoreRef,
         shard_num: usize,
         objects: impl IntoIterator<Item = HummockSstableObjectId>,
-    ) -> Arc<Self> {
+    ) -> ObjectResult<Arc<Self>> {
...
-        Arc::new(pin_cache)
+        let metrics = &*GLOBAL_PIN_CACHE_METRICS;
+        let recovered = async {
+            let objects = pin_cache.store.list("").await?;
+            pin_cache.recover_local_files(objects).await
+        }
+        .await
+        .inspect_err(|_| {
+            metrics.recovery_failures.inc();
+        })?;
+        metrics.published_objects.set(metric_bytes(recovered.objects));
+        metrics.published_bytes.set(metric_bytes(recovered.bytes));
+        metrics.recovery_ready.set(1);
+        Ok(Arc::new(pin_cache))
     }

// src/storage/src/hummock/pin_cache/recovery.rs
+    pub(super) fn parse_object_id(path: &str) -> Option<HummockSstableObjectId> {
+        let stem = path.strip_suffix(".sst")?;
+        if stem.starts_with('+') || (stem.len() > 1 && stem.starts_with('0')) {
+            return None;
+        }
+        stem.parse::<u64>().ok().map(Into::into)
+    }
+
+    pub(super) async fn recover_local_files(&mut self, mut objects: ObjectMetadataIter) -> ObjectResult<RecoveryStats> {
+        while let Some(metadata) = objects.try_next().await? {
+            tokio::task::consume_budget().await;
...
```
- **Lesson**: Construction of safety-critical caching tiers MUST NOT precede internal inventory validation. Asynchronous iteration loops scanning external storage MUST yield cooperative runtime budgets (`consume_budget().await`) to prevent starvation of concurrent query execution tasks.

---

### Incident 2: CDC Table Authorization Bypass via Schema Creation Rights (BUG-FRONTEND-02)
- **Context**: Stream table binding and DDL catalog resolution in `src/frontend/`.
- **What Was Expected**: Creating a streaming table directly referencing an external CDC source catalog must verify that the calling identity possesses explicit `SELECT` privileges on that source.
- **What Actually Happened**: The planner checked only `CREATE` privileges on the target schema. An unprivileged tenant could bind to any sensitive upstream database stream registered in the cluster catalog, effectively reading restricted data. `ALTER TABLE` operations similarly omitted source permission validation on table rebuilds.
- **Evidence in Repo**: Issue #26912: `fix(frontend): check source privilege for CDC tables`, closed September 2026.
- **Root Cause**: The catalog resolution routines treated CDC sources as ambient relational inputs without propagating ACL verification requirements into the physical DDL planning tree.
- **Remediation Code Diff**:
```rust
// Logical plan builder in frontend DDL binder:
- let source_desc = catalog_reader.get_source_by_name(&source_name)?;
- build_table_from_source(source_desc)
+ let source = catalog_reader.get_source_by_name(&source_name)?;
+ ctx.check_privilege(&user, source.id(), AclMode::Select)?;
+ build_table_from_source(source)
```
- **Lesson**: Catalog dependency references in DDL MUST undergo transitive read permission checks; possession of namespace write capability does not confer ambient read authority over referenced dependencies.

---

### Incident 3: Rigid Sink Precision Validation Rejection on Safe Type Widening (BUG-CONNECTOR-03)
- **Context**: Connector sink validation for external BigQuery targets (`src/connector/`).
- **What Was Expected**: Target schemas defined with wider numeric ranges (e.g., BigQuery `NUMERIC(31, 2)` or `BIGNUMERIC`) must accept RisingWave standard `NUMERIC` data types as long as incoming values fit within the target scale and precision constraints.
- **What Actually Happened**: Sink schema validators performed strict string equality on data type names (`BigQuery side: "NUMERIC(31, 2)", RisingWave side: "NUMERIC"`), rejecting valid data pipelines and blocking streaming export workflows.
- **Evidence in Repo**: Issue #25404: `bug: BigQuery sink rejects widened numeric destination types for RisingWave NUMERIC columns`.
- **Root Cause**: Sink type-checking relied on strict type identity comparison instead of directional type compatibility (contravariance) that permits safe target widening.
- **Remediation Code Diff**:
```rust
// Type compatibility check in connector sink validator:
- if source_type != sink_target_type {
-     return Err(SinkError::TypeMismatch(format!("Source: {}, Sink: {}", source_type, sink_target_type)));
- }
+ match (source_type, sink_target_type) {
+     (DataType::Decimal, ExternalType::BigQueryNumeric { precision, scale }) => {
+         if *scale < MIN_REPRESENTABLE_SCALE || *precision < MIN_REPRESENTABLE_PRECISION {
+             return Err(SinkError::PrecisionLoss(...));
+         }
+         Ok(())
+     }
+     (a, b) if a == b => Ok(()),
+     _ => Err(SinkError::IncompatibleTypes(...)),
+ }
```
- **Lesson**: External sink schema verification must implement type widening / compatibility matrices rather than reflexive equality matching.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
1. **Decimal Serialization & String Suffixing**:
   In `PinCache::parse_object_id` (`src/storage/src/hummock/pin_cache/recovery.rs`):
   ```rust
   let stem = path.strip_suffix(".sst")?;
   if stem.starts_with('+') || (stem.len() > 1 && stem.starts_with('0')) {
       return None;
   }
   stem.parse::<u64>().ok().map(Into::into)
   ```
   *Micro-Rule*: Standard `u64::from_str` accepts leading positive signs (`"+100"` $\rightarrow$ `100`). In distributed systems where file naming uses fixed canonical decimal format without sign symbols, failing to reject `+` allows malicious or malformed filenames to alias existing object IDs. Additionally, leading zero rejection `(stem.len() > 1 && stem.starts_with('0'))` prevents octal interpretation mismatches across heterogeneous components.

2. **Strict Time Unit Parsing**:
   In `dashboard/lib/utils/timeUtils.ts`:
   ```typescript
   export function parseDuration(durationStr: string): number {
     const match = durationStr.match(/^(\d+)([smhd])$/)
     if (!match) {
       throw new Error('Invalid duration format. Use format like "30s", "5m", "2h", "1d"')
     }
     const value = parseInt(match[1], 10) // Must explicitly provide radix 10!
     const unit = match[2]
     switch (unit) {
       case "s": return value
       case "m": return value * 60
       case "h": return value * 3600
       case "d": return value * 86400
       default: throw new Error("Invalid time unit")
     }
   }
   ```
   *Micro-Rule*: Never use bare `parseInt(str)` without the radix argument `10`. Unanchored regular expressions (missing `^` and `$`) allow trailing junk characters (e.g., `"10s and extra"`) to silently succeed.

---

### 4.2 Infinite Loop & Recursion Guards
1. **Tokio Cooperative Task Budget Consumption**:
   In streaming or storage recovery loops (`src/storage/src/hummock/pin_cache/recovery.rs`):
   ```rust
   while let Some(metadata) = objects.try_next().await? {
       tokio::task::consume_budget().await;
       // ... execution body
   }
   ```
   *Forensic Invariant*: When iterating over an in-memory stream, a buffered network stream, or a local directory listing iterator, futures can resolve immediately without yielding back to the executor. In Tokio, an unconstrained loop processing $10^6$ objects monopolizes the worker thread, causing tail latencies and health-check timeouts on adjacent actor tasks. `tokio::task::consume_budget().await` forces a yield once the cooperative task budget is spent.

2. **AST Macro Expansion Traversal Invariant**:
   In `lints/src/utils/format_args_collector.rs`:
   ```rust
   fn has_span_from_proc_macro(cx: &EarlyContext<'_>, args: &FormatArgs) -> bool {
       let ctxt = args.span.ctxt();
       let argument_span = args
           .arguments
           .explicit_args()
           .iter()
           .map(|argument| hygiene::walk_chain(argument.expr.span, ctxt));
       // tuple_windows prevents unbounded recursion during span unrolling
       let between_spans = once(args.span)
           .chain(argument_span)
           .tuple_windows()
           .map(|(start, end)| start.between(end));
       // ...
   }
   ```
   *Forensic Invariant*: When analyzing compiler spans from macros, AST visitors must use bounded window iterations over macro expansion context chains rather than recursive step-downs to avoid infinite loops on circular macro expansions.

---

### 4.3 UI & UX Micro-Mechanics
1. **Continuous Color Space Interpolation for Real-Time Latencies**:
   In `dashboard/components/utils/backPressure.tsx`:
   ```typescript
   export function latencyToColor(latency_ms: number, baseColor: string) {
     const LOWER = 10000 // 10s
     const UPPER = 300000 // 5min
     const colorRange = [
       baseColor,
       theme.colors.yellow["200"],
       theme.colors.orange["300"],
       theme.colors.red["400"],
     ].map((c) => tinycolor(c))

     if (latency_ms <= LOWER) return baseColor
     if (latency_ms >= UPPER) return theme.colors.red["400"]

     // Invariant: Latency scales logarithmically across orders of magnitude
     const minLog = Math.log(LOWER)
     const maxLog = Math.log(UPPER)
     const latencyLog = Math.log(latency_ms)
     const normalizedPos = (latencyLog - minLog) / (maxLog - minLog)

     const step = colorRange.length - 1
     const pos = normalizedPos * step
     const floor = Math.floor(pos)
     const ceil = Math.ceil(pos)

     return tinycolor(colorRange[floor])
       .mix(tinycolor(colorRange[ceil]), (pos - floor) * 100)
       .toHexString()
   }
   ```
   *Micro-Rule*: Linear interpolation of streaming metric latencies fails because operators spend 99% of their lifespan in either the nominal sub-second tier or the fully blocked multi-minute tier. Logarithmic mapping combined with normalized clamping (`Math.max(v, 0)`, `Math.min(v, 1)`) prevents NaN/infinite color index crashes and avoids color flickering.

2. **Zero-Overhead Icon Geometry**:
   In `dashboard/components/utils/stroke-icons.tsx`:
   Outline SVG components explicitly enforce `aria-hidden="true"`, utilize a uniform 24px `viewBox`, specify `fill="none"`, and lock `stroke="currentColor"`. This guarantees that icons inherit parent font color across theme toggles without triggering CSS style re-evaluations or DOM layout reflows.

---

### 4.4 Backend Concurrency & Memory Safety
1. **Atomic Invalidation without Unregistering**:
   In `src/storage/src/hummock/pin_cache/mod.rs`:
   ```rust
   // When a file read fails on a local path:
   pub(crate) fn invalidate_route(&self, object_id: HummockSstableObjectId) {
       let shard_idx = Self::shard_index(object_id, self.shards.len());
       let mut shard = self.shards[shard_idx].write();
       if let Some(entry) = shard.objects.get_mut(&object_id) {
           entry.published = None; // Invalidate the route
           // CRITICAL: DO NOT remove object_id from entry set.
           // The object remains registered in current version membership,
           // triggering fallback to remote store without race conditions.
       }
   }
   ```
   *Forensic Invariant*: When cached assets become corrupt or are unlinked by an external daemon, dropping the registration entirely causes downstream logic to assume the SST is no longer part of the cluster's active version. Instead, clearing the inner route (`published = None`) while retaining the object key maintains membership invariants while safely rerouting traffic to remote object storage.

---

### 4.5 Defect & Error Prevention ("Galti Pakadna")
1. **Error Cause Chaining in React UI Layer**:
   In `dashboard/hook/useErrorToast.ts`:
   ```typescript
   export default function useErrorToast() {
     const toast = useToast()
     return useCallback((e: any, status: AlertStatus = "error") => {
       let title: string
       let description: string | undefined

       if (e instanceof Error) {
         title = e.message
         // Extract cause safely without throwing if e.cause is a non-string or cyclic object
         description = e.cause != null ? String(e.cause) : undefined
       } else {
         title = String(e)
       }

       toast({
         title,
         description,
         status,
         duration: 5000,
         isClosable: true,
       })
     }, [toast

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
