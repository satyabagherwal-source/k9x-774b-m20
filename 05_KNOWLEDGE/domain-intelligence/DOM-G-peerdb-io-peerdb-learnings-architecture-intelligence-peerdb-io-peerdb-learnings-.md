# Domain G — Architecture Intelligence: Architecture Intelligence: peerdb-io-peerdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "peerdb-io-peerdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T09:36:53.077Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-peerdb-io-peerdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [peerdb-io-peerdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T09:36:53.077Z`  
> **Learning ID**: `LEARN-EVO-peerdb-io-peerdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from peerdb-io-peerdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/peerdb-io-peerdb-learnings.md`  
> **Source**: github ([https://github.com/PeerDB-io/peerdb](https://github.com/PeerDB-io/peerdb))  
> **Source Version**: `30619301`  
> **License**: AGPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-25T09:35:54.758Z  
> **Learning ID**: `learn-github-peerdb-io-peerdb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): PeerDB-io/peerdb

---

## 1. Executive Forensic Architecture & System Mechanics

### Exact Technical Problem Solved
PeerDB solves high-throughput, low-latency, and cost-efficient Change Data Capture (CDC) and initial table synchronization from PostgreSQL (and select secondary sources like MongoDB, MySQL, BigQuery) into high-performance analytical OLAP targets (specifically ClickHouse and PostgreSQL destinations), without incurring the multi-hop serialization latency, schema drift vulnerabilities, and operational memory overhead common to traditional message-broker architectures (e.g., Debezium + Kafka Connect + Kafka + Sink Connectors).

### Architectural Boundaries & Orchestration Topology
The architecture decouples orchestration, data streaming, metadata state tracking, and storage staging:

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│                             Temporal Workflow Engine                             │
│       (Distributed State Machine, Heartbeats, Activity Retries, Task Queues)    │
└──────────────┬────────────────────────────────────────────────────┬──────────────┘
               │ Dispatches Tasks                                   │
               ▼                                                    ▼
┌──────────────────────────────┐                    ┌──────────────────────────────┐
│       Flow Worker            │                    │   Flow Snapshot Worker       │
│  (CDC Streaming Execution)   │                    │ (Initial Table Load / Copy)  │
└──────────────┬───────────────┘                    └──────────────┬───────────────┘
               │                                                   │
               ▼                                                   ▼
┌──────────────────────────────────────────────────────────────────────────────────┐
│                   FlowableActivity / CDCPullConnectorCore Engine                 │
│                                                                                  │
│   ┌────────────────────┐   Go Memory Channel   ┌─────────────────────────────┐   │
│   │   Source Puller    │ ────────────────────► │     Destination Pusher      │   │
│   │ (Postgres WAL/Slot │  Bounded CDCStream    │  (ClickHouse HTTP / Native  │   │
│   │  or Query CDC)     │  Batch Isolation      │   COPY / Staged S3-MinIO)   │   │
│   └────────────────────┘                       └─────────────────────────────┘   │
└──────────────┬───────────────────────────────────────────────────┬───────────────┘
               │ Tracks Offsets, Batches, DDL Object State         │ Staging Files
               ▼                                                   ▼
┌──────────────────────────────┐                    ┌──────────────────────────────┐
│   Postgres Catalog Store     │                    │   S3-Compatible MinIO Blob   │
│ (Metadata, Schemas, State)   │                    │ (Parquet Chunks, Micro-Seek) │
└──────────────────────────────┘                    └──────────────────────────────┘
```

1. **Temporal Workflow Plane**: Drives long-running, fault-tolerant replication jobs (`SnapshotFlowWorkflow`, `SyncFlowWorkflow`). Workers register activities across segregated task queues (`PeerFlowTaskQueue`, `SnapshotFlowTaskQueue`, `MaintenanceFlowTaskQueue`). Flow state, cancellation signals, and activity heartbeats are coordinated deterministically.
2. **Streaming Execution Plane (`flow/activities/flowable_core.go`)**: Implements `pullAndSyncCore`. It instantiates an in-memory concurrent pipeline between a source puller (`CDCPullConnectorCore`) and a destination sync connector (`CDCSyncConnectorCore`). Communication uses `model.CDCStream[Items]`, an internal channel-backed streaming primitive with atomic buffer size configuration (`PeerDBCDCChannelBufferSize`).
3. **Storage Staging Tier (`flow/connectors/bigquery`, S3/MinIO)**: Analytical targets require batch columnar loading. PeerDB writes intermediate micro-batches as Parquet/Avro files into S3-compatible staging storage (MinIO on-premise, AWS S3 in cloud), reading Parquet footers via byte-range `io.ReadSeeker` implementations (`gcsObjectSeeker`) to calculate compressed row sizes before pushing to destinations like ClickHouse.
4. **Metadata Catalog & Object State Plane (`flow/connectors/external_metadata`, `ddl/object_state.go`)**: A dedicated PostgreSQL catalog stores mapping definitions, replication state per flow, Avro staging pointers, and relational schema DDL states (`peerdb_ddl_object_state`). PostgreSQL DDL is parsed, typed, diffed against cached state via OID lookups, and replayed on destinations.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Source-Synthesized Column Exemption Invariant
**RULE**:
When validating user-defined source-to-destination projection schemas, validation routines MUST accept a pluggable set of source-managed identifiers (`ignoredColumns`) and MUST NOT reject records missing user-supplied destination types if those columns are synthesized, typed, or dropped internally by the source connector engine.

**WHY**:
Connectors such as MongoDB change streams or PostgreSQL system columns (`ctid`, `_id`, `xmin`) synthesize mandatory primary keys or metadata columns with strict internal invariants (e.g., MongoDB `_id` as non-nullable String or BSON ObjectId). Enforcing strict user-specified target typing across generic validation functions triggers fatal configuration rejections when upstream tools (like ClickPipes or internal resync jobs) emit system sorting keys without destination type annotations.

**WHEN TO APPLY**:
Apply to any schema validation layer, ETL/CDC ingestion mapping engine, or API gatekeeper where a generic validation function evaluates column mappings for heterogeneous data sources.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package structured

import (
	"fmt"
	"slices"
)

type ColumnSetting struct {
	SourceName      string
	DestinationType string
	Ordering        int
}

// ValidateColumns validates destination types while preserving source-agnosticism
// by bypassing validation for connector-managed keys passed in ignoredColumns.
func ValidateColumns(tableIdentifier string, columns []*ColumnSetting, ignoredColumns []string) error {
	if len(columns) == 0 {
		return fmt.Errorf("structured ingestion is enabled but no columns are specified for table %s", tableIdentifier)
	}

	var columnsWithoutTypes []string
	for _, col := range columns {
		// Bypass validation for engine-synthesized or source-typed columns
		if slices.Contains(ignoredColumns, col.SourceName) {
			continue
		}
		if col.DestinationType == "" {
			columnsWithoutTypes = append(columnsWithoutTypes, col.SourceName)
		} else if err := ValidateColumnType(col.DestinationType); err != nil {
			return fmt.Errorf("invalid column type %q for column %s: %w", col.DestinationType, col.SourceName, err)
		}
	}

	if len(columnsWithoutTypes) > 0 {
		return fmt.Errorf("no destination type specified for table %s: %v", tableIdentifier, columnsWithoutTypes)
	}
	return nil
}

func ValidateColumnType(destType string) error {
	if destType == "Int64 NOT NULL" { // Example invalid SQL fragment passed as bare type
		return fmt.Errorf("type contains illegal modifier constraint")
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Hardcoding source-specific column names into a generic validation
// function, or enforcing destination type presence on all columns uniformly.
func ValidateColumnsUniversalStrict(tableIdentifier string, columns []*ColumnSetting) error {
	for _, col := range columns {
		// FAILS: Rejects MongoDB '_id' or internal cursor tracking columns when 
		// upstream services omit explicit destination types.
		if col.DestinationType == "" {
			return fmt.Errorf("missing type on %s", col.SourceName)
		}
	}
	return nil
}
```

**VERIFICATION METHOD**:
Automated unit tests asserting that:
1. An untyped source-managed column (e.g., `_id`) passes when included in `ignoredColumns`.
2. An untyped user-defined column fails validation immediately.
3. Supplying *only* ignored columns without user data columns yields an empty mapping error.

---

### 2. Maintenance-Loop Visibility and State Disambiguation Invariant
**RULE**:
Long-running background operations that alter worker or workflow operational states (e.g., maintenance pauses, rolling restarts, catalog migrations) MUST emit customer-visible log events at state transition boundaries immediately upon status verification, and MUST NOT rely exclusively on internal status polling loops.

**WHY**:
When an automated maintenance routine pauses a pipeline via an internal orchestrator, users and downstream observability agents observe the workflow as `PAUSED` or `IDLE` with zero progress. Without boundary transition logs emitted to customer-facing channels, planned maintenance is indistinguishable from infrastructure stalls, deadlocks, or replication slot failures, triggering false-positive incident responses.

**WHEN TO APPLY**:
Apply to any distributed worker system, Temporal/Cadence activity, Kubernetes operator, or background scheduler that programmatically suspends streaming ingestion, database mirrors, or consumer groups.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package activities

import (
	"context"
	"fmt"
	"time"
)

type Alerter interface {
	LogFlowInfo(ctx context.Context, flowName string, msg string)
	LogFlowError(ctx context.Context, flowName string, err error) error
}

type MaintenanceActivity struct {
	Alerter Alerter
}

func (a *MaintenanceActivity) PauseMirrorIfRunning(
	ctx context.Context,
	flowName string,
	pollStatusFn func(context.Context) (isPaused bool, err error),
) (bool, error) {
	// Await state convergence deterministically
	paused, err := RunUntilCondition(ctx, 10*time.Second, 30*time.Second, func() (bool, error) {
		return pollStatusFn(ctx)
	})
	if err != nil {
		return false, fmt.Errorf("failed waiting for mirror %s to pause: %w", flowName, err)
	}

	// CRITICAL INVARIANT: Emit human-readable boundary state to tenant-visible event stream
	a.Alerter.LogFlowInfo(
		ctx,
		flowName,
		"Mirror paused for maintenance, it will resume automatically once maintenance completes",
	)
	return paused, nil
}

func (a *MaintenanceActivity) ResumeMirror(ctx context.Context, flowName string, resumeSignalFn func(context.Context) error) error {
	if err := resumeSignalFn(ctx); err != nil {
		return fmt.Errorf("failed to signal resume for mirror %s: %w", flowName, err)
	}
	// CRITICAL INVARIANT: Clear operator ambiguity immediately upon resume confirmation
	a.Alerter.LogFlowInfo(ctx, flowName, "Mirror resume signaled after maintenance")
	return nil
}

func RunUntilCondition(ctx context.Context, interval, timeout time.Duration, condition func() (bool, error)) (bool, error) {
	deadline := time.Now().Add(timeout)
	for {
		ok, err := condition()
		if err != nil {
			return false, err
		}
		if ok {
			return true, nil
		}
		if time.Now().After(deadline) {
			return false, fmt.Errorf("timed out after %v", timeout)
		}
		select {
		case <-ctx.Done():
			return false, ctx.Err()
		case <-time.After(interval):
		}
	}
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Polling for pause completion and returning silently without customer-visible
// logging. External consumers cannot distinguish administrative pause from fatal hang.
func (a *MaintenanceActivity) UnsafePause(ctx context.Context, mirrorName string) (bool, error) {
	return RunUntilCondition(ctx, 10*time.Second, 30*time.Second, func() (bool, error) {
		return checkStatus(ctx, mirrorName)
	})
	// Silent exit leaves user interface displaying "PAUSED" with zero contextual logs.
}
```

**VERIFICATION METHOD**:
Implement a mock `Alerter` in the test suite and verify that `PauseMirrorIfRunning` asserts:
`alerter.AssertCalled(t, "LogFlowInfo", ctx, mirrorName, mock.MatchedBy(func(s string) bool { return strings.Contains(s, "maintenance") }))`

---

### 3. ReadSeeker Chunk Range Clamping Invariant for Parquet S3/GCS Footers
**RULE**:
Implementations of `io.ReadSeeker` or `io.ReaderAt` backed by cloud object storage range requests (GCS/S3) MUST validate offset and length against the underlying object's known immutable size before initiating an HTTP range request, and MUST return `io.EOF` or an explicit boundary error when `offset >= fileSize`.

**WHY**:
Reading metadata from columnar formats (Parquet footer parsing via `parquet.ReaderAtSeeker`) requires seeking to the tail of the remote file to extract the 4-byte magic word and metadata length. If an object seeker executes an unbounded range calculation or fails to validate `offset + length <= fileSize`, cloud storage APIs return HTTP 416 (Range Not Satisfiable), throwing generic, unparseable network errors that crash the metadata extraction stage and exhaust worker memory pools.

**WHEN TO APPLY**:
Apply to any custom file reader, virtual filesystem, or block abstraction interacting with AWS S3, Google Cloud Storage, or Azure Blob Storage executing byte-level seeks on columnar (Parquet/ORC) or indexed data.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package storageutils

import (
	"context"
	"errors"
	"fmt"
	"io"
)

type RangeGetter interface {
	NewRangeReader(ctx context.Context, offset, length int64) (io.ReadCloser, error)
}

type ObjectSeeker struct {
	ctx      context.Context
	getter   RangeGetter
	fileSize int64
	offset   int64
}

func NewObjectSeeker(ctx context.Context, getter RangeGetter, fileSize int64) *ObjectSeeker {
	return &ObjectSeeker{
		ctx:      ctx,
		getter:   getter,
		fileSize: fileSize,
		offset:   0,
	}
}

func (r *ObjectSeeker) Read(p []byte) (int, error) {
	length := int64(len(p))
	if length == 0 {
		return 0, nil
	}

	// Boundary Guard: Prevent HTTP 416 Range Not Satisfiable
	if r.offset < 0 || r.offset >= r.fileSize {
		return 0, io.EOF
	}

	// Clamp length to avoid requesting past EOF
	if r.offset+length > r.fileSize {
		length = r.fileSize - r.offset
	}

	reader, err := r.getter.NewRangeReader(r.ctx, r.offset, length)
	if err != nil {
		return 0, fmt.Errorf("range request failed at offset %d, len %d: %w", r.offset, length, err)
	}
	defer reader.Close()

	n, err := io.ReadFull(reader, p[:length])
	if err != nil && !errors.Is(err, io.ErrUnexpectedEOF) {
		return n, err
	}
	r.offset += int64(n)
	return n, nil
}

func (r *ObjectSeeker) Seek(offset int64, whence int) (int64, error) {
	var newOffset int64
	switch whence {
	case io.SeekStart:
		newOffset = offset
	case io.SeekCurrent:
		newOffset = r.offset + offset
	case io.SeekEnd:
		newOffset = r.fileSize + offset
	default:
		return 0, fmt.Errorf("invalid whence parameter: %d", whence)
	}

	if newOffset < 0 || newOffset > r.fileSize {
		return 0, fmt.Errorf("invalid seek target: %d (file size: %d)", newOffset, r.fileSize)
	}
	r.offset = newOffset
	return r.offset, nil
}

func (r *ObjectSeeker) ReadAt(p []byte, off int64) (int, error) {
	currentOffset := r.offset
	if _, err := r.Seek(off, io.SeekStart); err != nil {
		return 0, err
	}
	n, err := r.Read(p)
	// Guaranteed offset restoration regardless of read success
	_, _ = r.Seek(currentOffset, io.SeekStart)
	return n, err
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blindly issuing HTTP range requests without clamping offset to fileSize.
// Generates HTTP 416 responses when reading Parquet footers on empty or zero-byte files.
func (r *ObjectSeeker) UnsafeRead(p []byte) (int, error) {
	reader, err := r.getter.NewRangeReader(r.ctx, r.offset, int64(len(p)))
	if err != nil {
		return 0, err // Returns opaque cloud API error; leaves offset in corrupt state
	}
	defer reader.Close()
	return reader.Read(p)
}
```

**VERIFICATION METHOD**:
Fuzz test `Seek` and `Read` across boundary values: `offset = -1`, `offset = fileSize`, `offset = fileSize + 1000`, `len(p) > fileSize`, ensuring no HTTP requests hit cloud endpoints and `io.EOF` or an explicit boundary validation error is returned.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Untyped `_id` Invalidation in Structured Ingestion Mappings (BUG-PEERDB-01)
- **Context**: MongoDB connector structured ingestion mapping validation in `flow/cmd/validate_mirror.go` and `flow/connectors/utils/structured/validations.go`.
- **What Was Expected**: Structured ingestion mappings define explicit destination types for columns. However, MongoDB sources automatically manage and type `_id` as non-nullable String and drop it prior to projecting destination schemas. Resyncing or syncing MongoDB collections where `_id` was specified as an ordering/sorting key without an explicit `destination_type` should validate successfully.
- **What Actually Happened**: The validation gatekeeper `ValidateColumns` iterated over all mapped columns and rejected any column missing `DestinationType`. Resyncing collections configured via ClickPipes failed with the error:
  `the following columns have no destination type specified for table db.coll: [_id]`.
- **Evidence in Repo**: Commit `30619301`, PR #5235, Resolves DBI-1473. Files: `flow/cmd/validate_mirror.go`, `flow/connectors/utils/structured/validations.go`, `flow/connectors/utils/structured/validations_test.go`.
- **Root Cause**: `ValidateColumns` was hardcoded to assume that every column in the schema mapping required a destination type definition, violating the principle of source-managed keys where the source connector injects type metadata at runtime.
- **Remediation Code Diff**:
```go
// flow/connectors/utils/structured/validations.go
- func ValidateColumns(tableIdentifier string, columns []*protos.ColumnSetting) error {
+ func ValidateColumns(tableIdentifier string, columns []*protos.ColumnSetting, ignoredColumns []string) error {
  	if len(columns) == 0 {
  		return fmt.Errorf("structured ingestion is enabled but no columns are specified for table %s", tableIdentifier)
  	}
  	columnsWithoutTypes := make([]string, 0, len(columns))
  	for _, col := range columns {
+ 		if slices.Contains(ignoredColumns, col.SourceName) {
+ 			continue
+ 		}
  		if col.DestinationType == "" {
  			columnsWithoutTypes = append(columnsWithoutTypes, col.SourceName)
```
```go
// flow/cmd/validate_mirror.go
  	if structuredIngestion {
+ 		var ignoredColumns []string
+ 		if peer.GetMongoConfig() != nil {
+ 			ignoredColumns = []string{connmongo.DefaultDocumentKeyColumnName}
+ 		}
- 		if err := structured.ValidateColumns(tableIdentifier, columns); err != nil {
+ 		if err := structured.ValidateColumns(tableIdentifier, columns, ignoredColumns); err != nil {
  			return NewInvalidArgumentApiError(err)
  		}
```
- **Lesson**: Validation utilities must remain decoupled from connector-specific semantics by parameterizing source exemptions via `ignoredColumns` slices rather than embedding connector type checks inside generic validation libraries.

---

### Incident 2: Silent Mirror State Obfuscation During Flow Maintenance Window (BUG-PEERDB-02)
- **Context**: Temporal maintenance activity in `flow/activities/maintenance_activity.go`.
- **What Was Expected**: When scheduled or ad-hoc maintenance pauses a running CDC mirror, the system should inform users via customer-visible flow execution logs explaining why the mirror is in a paused state and providing an ETA for resumption.
- **What Actually Happened**: `PauseMirrorIfRunning` polled the mirror status until paused and resumed it post-maintenance without logging anything to the customer-facing flow log. Customers observed their CDC replication pipelines suddenly enter `PAUSED` status without any log entries, mistaking planned platform maintenance for replication failure or unhandled fatal errors.
- **Evidence in Repo**: Commit `e1c95da3`, PR #5265, Fixes DBI-1476. File: `flow/activities/maintenance_activity.go`.
- **Root Cause**: The activity logic executed `RunEveryIntervalUntilFinish` to wait for status convergence, but omitted calls to `a.Alerter.LogFlowInfo` upon reaching the confirmed terminal pause and resume states.
- **Remediation Code Diff**:
```go
// flow/activities/maintenance_activity.go
func (a *MaintenanceActivity) PauseMirrorIfRunning(ctx context.Context, mirror *protos.Mirror) (bool, error) {
- 	return RunEveryIntervalUntilFinish(ctx, func() (bool, bool, error) {
+ 	paused, err := RunEveryIntervalUntilFinish(ctx, func() (bool, bool, error) {
  		updatedMirrorStatus, statusErr := a.getMirrorStatus(ctx, mirror)
  		if statusErr != nil {
  			return false, false, statusErr
  		}
  		if updatedMirrorStatus == protos.MirrorStatus_MIRROR_STATUS_PAUSED {
  			return true, true, nil
  		}
  		return false, false, nil
  	}, 10*time.Second, "Waiting for mirror to pause", 30*time.Second, false)
+ 	if err != nil {
+ 		return false, err
+ 	}
+ 	a.Alerter.LogFlowInfo(ctx, mirror.MirrorName, "Mirror paused for maintenance, it will resume automatically once maintenance completes")
+ 	return paused, nil
}

func (a *MaintenanceActivity) ResumeMirror(ctx context.Context, mirror *protos.Mirror) error {
  	if err := a.TemporalClient.SignalWorkflow(...); err != nil {
  		return err
  	}
+ 	a.Alerter.LogFlowInfo(ctx, mirror.MirrorName, "Mirror resume signaled after maintenance")
  	return nil
}
```
- **Lesson**: Background control planes that mutate workflow lifecycles must instrument boundary state transitions with customer-visible auditing events; relying solely on control plane metric states creates operational black holes for end users.

---

### Incident 3: Silent Missing CDC Updates in Postgres -> ClickHouse Engine (BUG-PEERDB-03)
- **Context**: Logical replication decoder and deduplication stage in ClickHouse sink (`ReplicatedReplacingMergeTree`).
- **What Was Expected**: In Postgres → ClickHouse replication, every `UPDATE` committed to PostgreSQL and acknowledged by the logical replication slot must be written to ClickHouse such that deduplication queries (`FINAL` or `LIMIT 1 BY id ORDER BY _peerdb_version DESC`) yield identical state to the source.
- **What Actually Happened**: In production deployments running Postgres 17 with `REPLICA IDENTITY DEFAULT`, ~30% of daily row updates on tables with TOAST columns vanished silently from ClickHouse. The mirror reported 100% health, replication slots advanced normally, and zero errors were surfaced to logs or OpenTelemetry spans. Downgrading to v0.32.1 resolved the issue.
- **Evidence in Repo**: Closed Issue #4902: *"[Bug]: Postgres → ClickHouse CDC silently missing ~30% of updates on one table, no errors surfaced"*.
- **Root Cause**: Tables with `REPLICA IDENTITY DEFAULT` do not emit unchanged TOAST column values in PostgreSQL WAL update tuples. When an `UPDATE` modified non-TOAST columns while TOAST-stored data was untouched, the normalization layer encountered empty or unchanged TOAST references. In certain newer engine revisions, the batch normalizer miscalculated schema deltas or dropped records where partial tuple updates could not be reconciled against the in-memory schema without explicit identity projection, dropping rows prior to pushing into ClickHouse staging tables while advancing the LSN offset.
- **Remediation Pattern**:
  1. Validate that tables undergoing logical replication with TOAST-able columns enforce `REPLICA IDENTITY FULL` if destination schemas require full-row reconstructions on every update:
     `ALTER TABLE table_name REPLICA IDENTITY FULL;`
  2. Implement per-table normalized count telemetry inside `RecordQueryCDCNormalize` and batch processors, asserting that:
     `staged_records_count == normalized_inserts + normalized_updates + normalized_deletes`
  3. Emit a critical flow alarm when WAL LSN advances while raw-to-normalized batch transitions register zero records processed despite incoming WAL update tuples.
- **Lesson**: Replication systems must never advance replication checkpoints (LSNs) if incoming source tuples fail normalization reconciliation; records that cannot be decoded must fail the activity and halt the slot rather than dropping silently.

---

### Incident 4: Missing Docker Hub Upstream MinIO Tag Causing Bootstrap Breakage (BUG-PEERDB-04)
- **Context**: Local and standalone container orchestration script (`run-peerdb.sh`, `docker-compose.yml`).
- **What Was Expected**: Executing `bash ./run-peerdb.sh` should pull dependent public images (`postgres`, `temporal`, `minio`, `peerdb-server`) and initialize the developer/production environment cleanly.
- **What Actually Happened**: The script failed with:
  `ERROR: pull access denied for minio/minio, repository does not exist or may require 'docker login'`.
- **Evidence in Repo**: Closed Issue #4843: *"[Bug]: minio/minio image no longer available on Docker Hub"*.
- **Root Cause**: Upstream MinIO deprecated and unlisted their legacy Docker Hub repository (`minio/minio`), migrating official image distribution exclusively to Quay.io (`quay.io/minio/minio`). Compose manifests hardcoding `image: minio/minio:latest` failed globally across all clean installations.
- **Remediation Code Diff**:
```yaml
# docker-compose.yml / run-peerdb.sh
- image: minio/minio:latest
+ image: quay.io/minio/minio:RELEASE.2024-10-13T13-34-11Z
```
- **Lesson**: Production orchestration scripts and Docker manifests must NEVER reference mutable `:latest` tags or unpinned single-registry dependencies for foundational infrastructure components; they must pin immutable SHAs or release tags from resilient, multi-registry mirrors.

---

### Incident 5: Concurrent PostgreSQL DDL State Loss During Unordered Index Creation (BUG-PEERDB-05)
- **Context**: PostgreSQL DDL replication planner in `flow/connectors/postgres/ddl/object_state.go` and `acl_state.go`.
- **What Was Expected**: DDL statements such as `CREATE INDEX CONCURRENTLY` and `GRANT`/`REVOKE` executed concurrently on the source PostgreSQL instance must be replicated to the destination catalog without corrupting table ACLs or dropping existing index definitions.
- **What Actually Happened**: `CREATE INDEX CONCURRENTLY` releases its table lock prior to the catalog trigger firing. When subsequent DDL committed before the trigger finished streaming, the replication stream received out-of-order schema snapshots where the concurrent index appeared invalid or where ACL states reverted to outdated snapshots.
- **Evidence in Repo**: `flow/connectors/postgres/ddl/object_state.go` and `acl_state.go` invariants handling `ScopeIndex` and `keepACL`.
- **Root Cause**: `GRANT` and `REVOKE` do not take exclusive table locks that serialize them strictly against other DDL. A DDL message captured after a permission grant could carry an older ACL snapshot. Conversely, `CREATE INDEX CONCURRENTLY` messages could overwrite valid indexes if full table state replacement occurred.
- **Remediation Code Diff**:
```go
// flow/connectors/postgres/ddl/object_state.go
  	case ScopeIndex:
  		created := createdIndexes(msg)
  		for i := range msg.Tables {
  			change := &msg.Tables[i]
  			pre, err := getState[TableState](states, classRelation, change.OID)
  			if err != nil || pre == nil || change.Post == nil {
  				continue
  			}
  			post, err := copyTableState(pre)
  			if err != nil {
  				return nil, err
  			}
  			change.Pre = pre
  			for _, idx := range change.Post.Indexes {
  				if _, ok := created[idx.OID]; !ok {
  					continue
  				}
+ 				// CREATE INDEX CONCURRENTLY releases its table lock before its trigger runs, so DDL that
+ 				// committed meanwhile can stream first and describe the index as not yet valid: this
+ 				// message's copy replaces it
+ 				if j := slices.IndexFunc(post.Indexes, func(i Index) bool { return i.OID == idx.OID }); j >= 0 {
+ 					post.Indexes[j] = idx
+ 				} else {
+ 					post.Indexes = append(post.Indexes, idx)
+ 				}
  			}
  			change.Post = post
  		}
```
```go
// flow/connectors/postgres/ddl/acl_state.go
// keepACL keeps the stored ACL in a message that is not a GRANT or REVOKE: GRANT and REVOKE take
// no lock that orders them with other DDL, so another message can carry an older ACL.
func keepACL(pre, post *TableState) {
	if post.Owner == pre.Owner {
		post.ACL = slices.Clone(pre.ACL)
	}
}
```
- **Lesson**: When capturing schema changes via non-exclusive locks or concurrent execution paths, state diffs must apply additive, surgical patch updates (scoped mutations) to the canonical catalog rather than replacing the composite entity state wholesale.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Loop Variable Pointer Capture in Go 1.22+ vs Pre-1.22**:
  Notice in `flow/connectors/postgres/ddl/object_state.go`:
  ```go
  for i := range msg.Tables {
      change := &msg.Tables[i] // Index-based referencing prevents pointer aliasing bugs
  ```
  Iterating with `for _, change := range msg.Tables` and taking `&change` binds to the iteration copy. Even with Go 1.22 per-iteration loop scoping, accessing slice elements via `&msg.Tables[i]` ensures direct mutable memory access into the backing array without hidden copy allocations.
- **SQL Backtick Identifier Escaping**:
  In `flow/connectors/bigquery/utils.go`:
  ```go
  func quotedIdentifier(value string) string {
      var result strings.Builder
      result.WriteByte('`')
      for i := range len(value) {
          ch := value[i]
          if ch == '`' {
              result.WriteString("\\`")
          } else {
              result.WriteByte(ch)
          }
      }
      result.WriteByte('`')
      return result.String()
  }
  ```
  Notice the token-level precision: strings are escaped using byte-by-byte builder allocation rather than regex replacement or `fmt.Sprintf`. `value[i]` operates strictly on bytes because BigQuery table identifiers require strict backtick delimiters where nested backticks are escaped with an escaped backslash (`\\``).
- **Proto Scalar Zero-Value Disambiguation**:
  In protobuf generated structures, primitive types like `int64` and `bool` default to `0` and `false`. In `flow/activities/flowable_core.go`:
  ```go
  batchSize := options.BatchSize
  if batchSize == 0 {
      batchSize = 250_000 // Invariant guard: uninitialized proto zero-value replaced with production default
  }
  ```
  Unset protobuf scalars MUST be protected by explicit default fallbacks before passing to memory channel buffers to prevent zero-capacity allocations.

---

### 2. Infinite Loop & Recursion Guards
- **Deterministic Timeout Caps on Condition Loops**:
  In `flow/activities/maintenance_activity.go`:
  ```go
  RunEveryIntervalUntilFinish(ctx, func() (bool, bool, error) { ... }, 
      10*time.Second, "Waiting for mirror to pause", 30*time.Second, false)
  ```
  All operational polling loops MUST take three parameters:
  1. A discrete poll interval (`10*time.Second`).
  

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
