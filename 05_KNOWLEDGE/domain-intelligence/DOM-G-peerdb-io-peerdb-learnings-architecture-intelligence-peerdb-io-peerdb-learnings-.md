# Domain G — Architecture Intelligence: Architecture Intelligence: peerdb-io-peerdb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "peerdb-io-peerdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T00:01:33.299Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-peerdb-io-peerdb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [peerdb-io-peerdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T00:01:33.299Z`  
> **Learning ID**: `LEARN-EVO-peerdb-io-peerdb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from peerdb-io-peerdb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/peerdb-io-peerdb-learnings.md`  
> **Source**: github ([https://github.com/PeerDB-io/peerdb](https://github.com/PeerDB-io/peerdb))  
> **Source Version**: `4e3dc3ed`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T00:00:47.392Z  
> **Learning ID**: `learn-github-peerdb-io-peerdb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): PeerDB-io/peerdb

> **Canonical Artifact**: `07_PROJECT_LEARNING/peerdb-io-peerdb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/PeerDB-io/peerdb](https://github.com/PeerDB-io/peerdb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-29T00:00:47.385Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `PeerDB-io/peerdb`
- **Description**: Fast, Simple and a cost effective tool to replicate data from Postgres to Data Warehouses, Queues and Storage
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 3328 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `flow/activities/flowable_core.go`
```
// internal methods for flowable.go
package activities

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"sync/atomic"
	"time"

	"github.com/jackc/pgerrcode"
	"github.com/jackc/pgx/v5"
	"go.opentelemetry.io/otel/attribute"
	"go.opentelemetry.io/otel/codes"
	"go.opentelemetry.io/otel/metric"
	"go.opentelemetry.io/otel/trace"
	"go.temporal.io/sdk/activity"
	"go.temporal.io/sdk/log"
	"golang.org/x/sync/errgroup"
	"google.golang.org/protobuf/proto"

	"github.com/PeerDB-io/peerdb/flow/connectors"
	connmetadata "github.com/PeerDB-io/peerdb/flow/connectors/external_metadata"
	connpostgres "github.com/PeerDB-io/peerdb/flow/connectors/postgres"
	"github.com/PeerDB-io/peerdb/flow/connectors/utils/monitoring"
	"github.com/PeerDB-io/peerdb/flow/generated/protos"
	"github.com/PeerDB-io/peerdb/flow/internal"
	"github.com/PeerDB-io/peerdb/flow/model"
	"github.com/PeerDB-io/peerdb/flow/otel_metrics"
	"github.com/PeerDB-io/peerdb/flow/shared"
	"github.com/PeerDB-io/peerdb/flow/shared/exceptions"
)

type PeerType string

const (
	Source      PeerType = "source"
	Destination PeerType = "destination"
)

func (a *FlowableActivity) getTableNameSchemaMapping(ctx context.Context, flowName string) (map[string]*protos.TableSchema, error) {
	rows, err := a.CatalogPool.Query(ctx, "select table_name, table_schema from table_schema_mapping where flow_name = $1", flowName)
	if err != nil {
		return nil, err
	}

	var tableName string
	var tableSchemaBytes []byte
	tableNameSchemaMapping := make(map[string]*protos.TableSchema)
	if _, err := pgx.ForEachRow(rows, []any{&tableName, &tableSchemaBytes}, func() error {
		tableSchema := &protos.TableSchema{}
		if err := proto.Unmarshal(tableSchemaBytes, tableSchema); err != nil {
			return err
		}
		tableNameSchemaMapping[tableName] = tableSchema
		return nil
	}); err != nil {
		return nil, fmt.Errorf("failed to deserialize table schema proto: %w", err)
	}
	return tableNameSchemaMapping, nil
}

func pullAndSyncCore[TPull connectors.CDCPullConnectorCore, TSync connectors.CDCSyncConnectorCore, Items model.Items](
	ctx context.Context,
	a *FlowableActivity,
	config *protos.FlowConnectionConfigsCore,
	sourceType protos.DBType,
	options *protos.SyncFlowOptions,
	srcConn TPull,
	progress *syncNormalizeProgress,
	normBufferSize int64,
	idleTimeout time.Duration,
	syncingBatchID *atomic.Int64,
	syncState *atomic.Pointer[string],
	adaptStream func(*model.CDCStream[Items]) (*model.CDCStream[Items], error),
	pull func(TPull, context.Context, shared.CatalogPool, *otel_metrics.OtelManager, *model.PullRecordsRequest[Items]) error,
	sync func(TSync, context.Context, *model.SyncRecordsRequest[Items]) (*model.SyncResponse, error),
) (*model.SyncResponse, error) {
	flowName := config.FlowJobName
	ctx = context.WithValue(ctx, shared.FlowNameKey, flowName)
	logger := internal.LoggerFromCtx(ctx)

	ctx, batchSpan := a.OtelManager.Tracer.Start(ctx, "cdc.batch", trace.WithAttributes(
		attribute.String(otel_metrics.FlowNameKey, flowName),
	))
	defer batchSpan.End()

	tblNameMapping := make(map[string]model.SourceTableMapping, len(options.TableMappings))
	for _, v := range options.TableMappings {
		mapping := model.NewSourceTableMappingWithStructuredIngestion(
			v.DestinationTableIdentifier, v.Exclude, v.StructuredIngestionConfig,
		)
		mapping.MongoConfiguration = v.MongoConfig
		mapping.Columns = v.Columns
		tblNameMapping[v.SourceTableIdentifier] = mapping
	}

	if err := srcConn.ConnectionActive(ctx); err != nil {
		return nil, a.Alerter.LogFlowError(ctx, flowName, fmt.Errorf("connection to source down: %w", err))
	}

	batchSize := options.BatchSize
	if batchSize == 0 {
		batchSize = 250_000
	}

	lastOffset, err := func() (model.CdcCheckpoint, error) {
		// special case pg-pg replication, where offsets are stored on destination instead of catalog
		if _, isSourcePg := any(srcConn).(*connpostgres.PostgresConnector); isSourcePg {
			dstPgConn, dstPgClose, err := connectors.GetPostgresConnectorByName(ctx, config.Env, a.CatalogPool, config.DestinationName)
			if err != nil {
				if !errors.Is(err, errors.ErrUnsupported) {
					return model.CdcCheckpoint{}, fmt.Errorf("failed to get destination connector to get last offset: %w", err)
				}
				// else fallthrough to loading from catalog
			} else {
				defer dstPgClose(ctx)
				return dstPgConn.GetLastOffset(ctx, config.FlowJobName)
			}
		}
		pgMetadata := connmetadata.NewPostgresMetadataFromCatalog(logger, a.CatalogPool)
		return pgMetadata.GetLastOffset(ctx, flowName)
	}()
	if err != nil {
		return nil, a.Alerter.LogFlowError(ctx, flowName, err)
	}

	logger.Info("pulling records...", slog.Any("LastOffset", lastOffset))
	consumedOffset := atomic.Int64{}
	consumedOffset.Store(lastOffset.ID)

	channelBufferSize, err := internal.PeerDBCDCChannelBufferSize(ctx, config.Env)
	if err != nil {
		return nil, fmt.Errorf("failed to get CDC channel buffer size: %w", err)
	}
	recordBatchPull := model.NewCDCStream[Items](channelBufferSize)
	recordBatchSync := recordBatchPull
	if adaptStream != nil {
		var err error
		if recordBatchSync, err = adaptStream(recordBatchPull); err != nil {
			return nil, err
		}
	}

	tableNameSchemaMapping, err := a.getTableNameSchemaMapping(ctx, flowName)
	if err != nil {
		return nil, err
	}

	syncBatchID, err := func() (int64, error) {
		// when destination is PG, batch ID is stored on destination instead of catalog
		dstPgConn, dstPgClose, err := connectors.GetPostgresConnectorByName(ctx, config.Env, a.CatalogPool, config.DestinationName)
		if err != nil {
			if !errors.Is(err, errors.ErrUnsupported) {
				return 0, fmt.Errorf("failed to get destination connector to get last sync batch ID: %w", err)
			}
			// else fallthrough to loading from catalog
		} else {
			defer dstPgClose(ctx)
			return dstPgConn.GetLastSyncBatchID(ctx, flowName)
		}
		pgMetadata := connmetadata.NewPostgresMetadataFromCatalog(logger, a.CatalogPool)
		return pgMetadata.GetLastSyncBatchID(ctx, flowName)
	}()
	if err != nil {
		batchSpan.RecordError(err)
		batchSpan.SetStatus(codes.Error, err.Error())
		return nil, a.Alerter.LogFlowError(ctx, flowName, err)
	}
	syncBatchID += 1
	batchSpan.SetAttributes(attribute.Int64(otel_metrics.BatchIdKey, syncBatchID))

	startTime := time.Now()
	syncState.Store(new("syncing"))
	errGroup, errCtx := errgroup.WithContext(ctx)
	errGroup.Go(func() error {
		pullCtx, pullSpan := a.OtelManager.Tracer.Start(errCtx, "cdc.pull", trace.WithAttributes(
			attribute.String(otel_metrics.FlowNameKey, flowName),
			attribute.Int(otel_metrics.TableCountKey, len(options.TableMappings)),
			attribute.Int64(otel_metrics.BatchIdKey, syncBatchID),
		))
		defer pullSpan.End()
		err := pull(srcConn, pullCtx, a.CatalogPool, a.OtelManager, &model.PullRecordsRequest[Items]{
			FlowJobName:                 flowName,
			SrcTableIDNameMapping:       options.SrcTableIdNameMapping,
			TableNameMapping:            tblNameMapping,
			LastOffset:                  lastOffset,
			ConsumedOffset:              &consumedOffset,
			MaxBatchSize:                batchSize,
			IdleTimeout:                 idleTimeout,
			TableNameSchemaMapping:      tableNameSchemaMapping,
			OverridePublicationName:     config.PublicationName,
			OverrideReplicationSlotName: config.ReplicationSlotName,
			RecordStream:                recordBatchPull,
			Env:                         config.Env,
			InternalVersion:             config.Version,
			Flags:                       config.Flags,
		})
		if err != nil {
			pullSpan.RecordError(err)
			pullSpan.SetStatus(codes.Error, err.Error())
		}
		return err
	})

	hasRecords := !recordBatchSync.WaitAndCheckEmpty()
	logger.Info("current sync flow has records?", slog.Bool("hasRecords", hasRecords))

	if !hasRecords {
		// wait for the pull goroutine to finish
		if err := errGroup.Wait(); err != nil {
			// don't log flow error for "replState changed" and "slot is already active"
			_, isDesync := errors.AsType[*exceptions.ReplStateDesyncError](err)
			if !(isDesync || shared.IsSQLStateError(err, pgerrcode.ObjectInUse)) {
				_ = a.Alerter.LogFlowError(ctx, flowName, err)
			}
			return nil, fmt.Errorf("failed in pull records when: %w", err)
		}
		logger.Info("no records to push")

		dstConn, dstClose, err := connectors.GetByNameAs[TSync](ctx, config.Env, a.CatalogPool, config.DestinationName)
		if err != nil {
			return nil, fmt.Errorf("failed to recreate destination connector: %w", err)
		}
		defer dstClose(ctx)

		syncState.Store(new("updating schema"))
		if err := dstConn.ReplayTableSchemaDeltas(
			ctx, config.Env, flowName, options.TableMappings, recordBatchSync.SchemaDeltas, config.Flags, config.Version, sourceType,
		); err != nil {
			return nil, fmt.Errorf("failed to sync schema: %w", err)
		}

		return nil, internal.ApplySchemaDeltasToCatalog(ctx, a.CatalogPool, flowName, recordBatchSync.SchemaDeltas)
	}

	var res *model.SyncResponse
	errGroup.Go(func() error {
		syncCtx, syncSpan := a.OtelManager.Tracer.Start(errCtx, "cdc.sync", trace.WithAttributes(
			attribute.String(otel_metrics.FlowNameKey, flowName),
			attribute.Int(otel_metrics.TableCountKey, len(options.TableMappings)),
			attribute.Int64(otel_metrics.BatchIdKey, syncBatchID),
		))
		defer syncSpan.End()
		syncingBatchID.Store(syncBatchID)
		logger.Info("begin pulling records for batch", slog.Int64("syncBatchID", syncBatchID))

		if err := monitoring.AddCDCBatchForFlow(syncCtx, a.CatalogPool, flowName, monitoring.CDCBatchInfo{
			BatchID:     syncBatchID,
			RowsInBatch: 0,
			BatchEndlSN: 0,
			StartTime:   startTime,
		}); err != nil {
			syncSpan.RecordError(err)
			syncSpan.SetStatus(codes.Error, err.Error())
			return a.Alerter.LogFlowError(ctx, flowName, err)
		}

		dstConn, dstClose, err := connectors.GetByNameAs[TSync](syncCtx, config.Env, a.CatalogPool, config.DestinationName)
		if err != nil {
			syncSpan.RecordError(err)
			syncSpan.SetStatus(codes.Error, err.Error())
			return fmt.Errorf("failed to get destination connector: %w", err)
		}
		defer dstClose(ctx)

		res, err = sync(d
```

### Core Architecture Module: `flow/cmd/snapshot_worker.go`
```
package cmd

import (
	"context"
	"fmt"
	"log/slog"
	"os"

	"go.temporal.io/sdk/client"
	temporalotel "go.temporal.io/sdk/contrib/opentelemetry"
	"go.temporal.io/sdk/worker"
	"go.temporal.io/sdk/workflow"

	"github.com/PeerDB-io/peerdb/flow/activities"
	"github.com/PeerDB-io/peerdb/flow/alerting"
	"github.com/PeerDB-io/peerdb/flow/generated/protos"
	"github.com/PeerDB-io/peerdb/flow/internal"
	"github.com/PeerDB-io/peerdb/flow/otel_metrics"
	"github.com/PeerDB-io/peerdb/flow/shared"
	peerflow "github.com/PeerDB-io/peerdb/flow/workflows"
)

type SnapshotWorkerOptions struct {
	TemporalHostPort  string
	TemporalNamespace string
	EnableOtelMetrics bool
	EnableOtelTraces  bool
}

func SnapshotWorkerMain(ctx context.Context, opts *SnapshotWorkerOptions) (*WorkerSetupResponse, error) {
	clientOptions := client.Options{
		HostPort:  opts.TemporalHostPort,
		Namespace: opts.TemporalNamespace,
		Logger:    slog.New(shared.NewSlogHandler(slog.NewJSONHandler(os.Stdout, shared.NewSlogHandlerOptions()))),
		ContextPropagators: []workflow.ContextPropagator{
			internal.NewContextPropagator[*protos.FlowContextMetadata](internal.FlowMetadataKey),
		},
	}

	conn, err := connectWithRetry(ctx, "catalog", internal.GetCatalogConnectionPoolFromEnv)
	if err != nil {
		return nil, fmt.Errorf("unable to create catalog connection pool: %w", err)
	}

	metricsProvider, metricsErr := otel_metrics.SetupTemporalMetricsProvider(
		ctx, otel_metrics.FlowSnapshotWorkerServiceName, opts.EnableOtelMetrics)
	if metricsErr != nil {
		return nil, metricsErr
	}
	clientOptions.MetricsHandler = temporalotel.NewMetricsHandler(temporalotel.MetricsHandlerOptions{
		Meter: metricsProvider.Meter("temporal-sdk-go"),
	})

	tracerProvider, err := otel_metrics.SetupTracerProvider(ctx, otel_metrics.FlowSnapshotWorkerServiceName, opts.EnableOtelTraces)
	if err != nil {
		return nil, fmt.Errorf("unable to setup tracer provider: %w", err)
	}
	if opts.EnableOtelTraces {
		tracingInterceptor, err := temporalotel.NewTracingInterceptor(temporalotel.TracerOptions{
			Tracer: tracerProvider.Tracer("temporal-sdk-go"),
		})
		if err != nil {
			return nil, fmt.Errorf("unable to create tracing interceptor: %w", err)
		}
		clientOptions.Interceptors = append(clientOptions.Interceptors, tracingInterceptor)
	}

	c, err := connectWithRetry(ctx, "temporal", func(ctx context.Context) (client.Client, error) {
		return setupTemporalClient(ctx, clientOptions)
	})
	if err != nil {
		return nil, fmt.Errorf("unable to create Temporal client: %w", err)
	}

	taskQueue := internal.PeerFlowTaskQueueName(shared.SnapshotFlowTaskQueue)
	w := worker.New(c, taskQueue, worker.Options{
		EnableSessionWorker: true,
		OnFatalError: func(err error) {
			slog.ErrorContext(ctx, "Snapshot Worker failed", slog.Any("error", err))
		},
	})

	otelManager, err := otel_metrics.NewOtelManager(ctx, otel_metrics.FlowSnapshotWorkerServiceName, opts.EnableOtelMetrics)
	if err != nil {
		return nil, fmt.Errorf("unable to create otel manager: %w", err)
	}

	w.RegisterWorkflow(peerflow.SnapshotFlowWorkflow)
	// explicitly not initializing mutex, in line with design
	w.RegisterActivity(&activities.SnapshotActivity{
		SlotSnapshotStates: make(map[string]activities.SlotSnapshotState),
		TxSnapshotStates:   make(map[string]activities.TxSnapshotState),
		Alerter:            alerting.NewAlerter(ctx, conn, otelManager),
		CatalogPool:        conn,
	})

	return &WorkerSetupResponse{
		Client:         c,
		Worker:         w,
		OtelManager:    otelManager,
		TracerProvider: tracerProvider,
	}, nil
}

```

### Core Architecture Module: `flow/cmd/worker.go`
```
package cmd

import (
	"context"
	"fmt"
	"log/slog"
	"os"
	"time"

	sdktrace "go.opentelemetry.io/otel/sdk/trace"
	"go.temporal.io/sdk/client"
	temporalotel "go.temporal.io/sdk/contrib/opentelemetry"
	"go.temporal.io/sdk/worker"
	"go.temporal.io/sdk/workflow"

	"github.com/PeerDB-io/peerdb/flow/activities"
	"github.com/PeerDB-io/peerdb/flow/alerting"
	"github.com/PeerDB-io/peerdb/flow/generated/protos"
	"github.com/PeerDB-io/peerdb/flow/internal"
	"github.com/PeerDB-io/peerdb/flow/otel_metrics"
	"github.com/PeerDB-io/peerdb/flow/shared"
	peerflow "github.com/PeerDB-io/peerdb/flow/workflows"
)

type WorkerSetupOptions struct {
	TemporalHostPort                   string
	TemporalNamespace                  string
	TemporalMaxConcurrentActivities    int
	TemporalMaxConcurrentWorkflowTasks int
	EnableOtelMetrics                  bool
	EnableOtelTraces                   bool
	UseMaintenanceTaskQueue            bool
}

type WorkerSetupResponse struct {
	Client         client.Client
	Worker         worker.Worker
	OtelManager    *otel_metrics.OtelManager
	TracerProvider *sdktrace.TracerProvider
}

func (w *WorkerSetupResponse) Close(ctx context.Context) {
	slog.InfoContext(ctx, "Shutting down worker")
	w.Client.Close()
	if err := w.OtelManager.Close(ctx); err != nil {
		slog.ErrorContext(ctx, "Failed to shutdown metrics provider", slog.Any("error", err))
	}
	if w.TracerProvider != nil {
		if err := w.TracerProvider.Shutdown(ctx); err != nil {
			slog.ErrorContext(ctx, "Failed to shutdown tracer provider", slog.Any("error", err))
		}
	}
}

func WorkerSetup(ctx context.Context, opts *WorkerSetupOptions) (*WorkerSetupResponse, error) {
	conn, err := connectWithRetry(ctx, "catalog", internal.GetCatalogConnectionPoolFromEnv)
	if err != nil {
		return nil, fmt.Errorf("unable to create catalog connection pool: %w", err)
	}

	clientOptions := client.Options{
		HostPort:  opts.TemporalHostPort,
		Namespace: opts.TemporalNamespace,
		Logger:    slog.New(shared.NewSlogHandler(slog.NewJSONHandler(os.Stdout, shared.NewSlogHandlerOptions()))),
		ContextPropagators: []workflow.ContextPropagator{
			internal.NewContextPropagator[*protos.FlowContextMetadata](internal.FlowMetadataKey),
		},
	}

	metricsProvider, metricsErr := otel_metrics.SetupTemporalMetricsProvider(
		ctx, otel_metrics.FlowWorkerServiceName, opts.EnableOtelMetrics,
	)
	if metricsErr != nil {
		return nil, metricsErr
	}
	clientOptions.MetricsHandler = temporalotel.NewMetricsHandler(temporalotel.MetricsHandlerOptions{
		Meter: metricsProvider.Meter("temporal-sdk-go"),
	})

	tracerProvider, err := otel_metrics.SetupTracerProvider(ctx, otel_metrics.FlowWorkerServiceName, opts.EnableOtelTraces)
	if err != nil {
		return nil, fmt.Errorf("unable to setup tracer provider: %w", err)
	}
	if opts.EnableOtelTraces {
		tracingInterceptor, err := temporalotel.NewTracingInterceptor(temporalotel.TracerOptions{
			Tracer: tracerProvider.Tracer("temporal-sdk-go"),
		})
		if err != nil {
			return nil, fmt.Errorf("unable to create tracing interceptor: %w", err)
		}
		clientOptions.Interceptors = append(clientOptions.Interceptors, tracingInterceptor)
	}

	c, err := connectWithRetry(ctx, "temporal", func(ctx context.Context) (client.Client, error) {
		return setupTemporalClient(ctx, clientOptions)
	})
	if err != nil {
		return nil, fmt.Errorf("unable to create Temporal client: %w", err)
	}
	slog.InfoContext(ctx, "Created temporal client")
	queueId := shared.PeerFlowTaskQueue
	if opts.UseMaintenanceTaskQueue {
		queueId = shared.MaintenanceFlowTaskQueue
	}
	taskQueue := internal.PeerFlowTaskQueueName(queueId)
	slog.InfoContext(ctx,
		"Creating temporal worker",
		slog.String("taskQueue", taskQueue),
		slog.Int("workflowConcurrency", opts.TemporalMaxConcurrentWorkflowTasks),
		slog.Int("activityConcurrency", opts.TemporalMaxConcurrentActivities),
	)
	w := worker.New(c, taskQueue, worker.Options{
		EnableSessionWorker:                    true,
		MaxConcurrentActivityExecutionSize:     opts.TemporalMaxConcurrentActivities,
		MaxConcurrentWorkflowTaskExecutionSize: opts.TemporalMaxConcurrentWorkflowTasks,
		OnFatalError: func(err error) {
			slog.ErrorContext(ctx, "Peerflow Worker failed", slog.Any("error", err))
		},
		MaxHeartbeatThrottleInterval: 10 * time.Second,
		// on shutdown, give in-flight activities time to drain (SyncFlow watches the
		// worker stop channel) instead of immediate context cancellation.
		WorkerStopTimeout: 30 * time.Second,
	})
	peerflow.RegisterFlowWorkerWorkflows(w)

	otelManager, err := otel_metrics.NewOtelManager(ctx, otel_metrics.FlowWorkerServiceName, opts.EnableOtelMetrics)
	if err != nil {
		return nil, fmt.Errorf("unable to create otel manager: %w", err)
	}

	w.RegisterActivity(&activities.FlowableActivity{
		CatalogPool:    conn,
		Alerter:        alerting.NewAlerter(ctx, conn, otelManager),
		OtelManager:    otelManager,
		TemporalClient: c,
	})

	w.RegisterActivity(&activities.MaintenanceActivity{
		CatalogPool:    conn,
		Alerter:        alerting.NewAlerter(ctx, conn, otelManager),
		OtelManager:    otelManager,
		TemporalClient: c,
	})

	w.RegisterActivity(&activities.CancelTableAdditionActivity{
		CatalogPool:    conn,
		Alerter:        alerting.NewAlerter(ctx, conn, otelManager),
		OtelManager:    otelManager,
		TemporalClient: c,
	})

	return &WorkerSetupResponse{
		Client:         c,
		Worker:         w,
		OtelManager:    otelManager,
		TracerProvider: tracerProvider,
	}, nil
}

```

### Core Architecture Module: `flow/connectors/bigquery/data_format_utils.go`
```
package connbigquery

import (
	"context"
	"fmt"
	"io"
	"log/slog"

	"cloud.google.com/go/storage"
	"github.com/apache/arrow-go/v18/parquet"
	"github.com/apache/arrow-go/v18/parquet/file"
	"go.temporal.io/sdk/log"
)

const defaultCompressedRowSize = 512 // bytes. Should be a reasonable low default for analytical data

// gcsObjectSeeker implements io.ReadSeeker for a GCS object using range reads.
// Designed for a quick reading specific parts of a Parquet file. Like file header.
// Not efficient for many small reads/seeks.
type gcsObjectSeeker struct {
	ctx context.Context //nolint:containedctx // context for GCS operations

	object   *storage.ObjectHandle
	fileSize int64
	offset   int64
}

func (r *gcsObjectSeeker) Read(p []byte) (int, error) {
	length := int64(len(p))

	if r.offset < 0 || length <= 0 || r.offset+length > r.fileSize {
		return 0, fmt.Errorf(
			"invalid offset/length for reading GCS object chunk: offset=%d, length=%d, fileSize=%d",
			r.offset,
			length,
			r.fileSize,
		)
	}

	reader, err := r.object.NewRangeReader(r.ctx, r.offset, length)
	if err != nil {
		return 0, err
	}

	defer reader.Close()

	n, err := io.ReadFull(reader, p)
	if err != nil {
		return n, err
	}
	r.offset += int64(n)
	return n, nil
}

func (r *gcsObjectSeeker) Seek(offset int64, whence int) (int64, error) {
	var newOffset int64
	switch whence {
	case io.SeekStart:
		newOffset = offset
	case io.SeekCurrent:
		newOffset = r.offset + offset
	case io.SeekEnd:
		newOffset = r.fileSize + offset
	default:
		return 0, fmt.Errorf("invalid whence: %d", whence)
	}

	if newOffset < 0 || newOffset > r.fileSize {
		return 0, fmt.Errorf("invalid seek offset: %d", newOffset)
	}

	r.offset = newOffset
	return r.offset, nil
}

func (r *gcsObjectSeeker) ReadAt(p []byte, off int64) (int, error) {
	currentOffset := r.offset
	if _, err := r.Seek(off, io.SeekStart); err != nil {
		return 0, err
	}
	n, err := r.Read(p)
	if _, seekErr := r.Seek(currentOffset, io.SeekStart); seekErr != nil {
		return n, seekErr
	}
	return n, err
}

var _ parquet.ReaderAtSeeker = (*gcsObjectSeeker)(nil)

func readParquetTotalRows(r parquet.ReaderAtSeeker) (int64, error) {
	pr, err := file.NewParquetReader(r)
	if err != nil {
		return 0, fmt.Errorf("failed to create parquet reader: %w", err)
	}

	return pr.NumRows(), nil
}

func parquetObjectAverageRowSize(ctx context.Context, logger log.Logger, object *storage.ObjectHandle) uint64 {
	attrs, err := object.Attrs(ctx)
	if err != nil {
		logger.Error("failed to get object attrs for parquet object, using default compressed row size",
			slog.String("object", object.ObjectName()),
			slog.Int("default_size", defaultCompressedRowSize),
			slog.Any("error", err))

		return defaultCompressedRowSize
	}

	r := &gcsObjectSeeker{
		ctx:      ctx,
		object:   object,
		fileSize: attrs.Size,
		offset:   0,
	}

	n, err := readParquetTotalRows(r)
	if err != nil {
		logger.Error("failed to read parquet object metadata, using default compressed row size",
			slog.String("object", object.ObjectName()),
			slog.Int("default_size", defaultCompressedRowSize),
			slog.Any("error", err))

		return defaultCompressedRowSize
	}

	if n == 0 {
		logger.Info("parquet object has zero rows, using default compressed row size",
			slog.String("object", object.ObjectName()))

		return defaultCompressedRowSize
	}

	return uint64(attrs.Size) / uint64(n)
}

```

### Core Architecture Module: `flow/connectors/bigquery/utils.go`
```
package connbigquery

import (
	"strings"
)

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

### Core Architecture Module: `flow/connectors/core.go`
```
package connectors

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"time"

	"github.com/jackc/pgx/v5"
	"google.golang.org/protobuf/proto"

	connbigquery "github.com/PeerDB-io/peerdb/flow/connectors/bigquery"
	connclickhouse "github.com/PeerDB-io/peerdb/flow/connectors/clickhouse"
	conncockroachdb "github.com/PeerDB-io/peerdb/flow/connectors/cockroachdb"
	connelasticsearch "github.com/PeerDB-io/peerdb/flow/connectors/elasticsearch"
	conneventhub "github.com/PeerDB-io/peerdb/flow/connectors/eventhub"
	connkafka "github.com/PeerDB-io/peerdb/flow/connectors/kafka"
	connmongo "github.com/PeerDB-io/peerdb/flow/connectors/mongo"
	connmysql "github.com/PeerDB-io/peerdb/flow/connectors/mysql"
	connpostgres "github.com/PeerDB-io/peerdb/flow/connectors/postgres"
	connpubsub "github.com/PeerDB-io/peerdb/flow/connectors/pubsub"
	conns3 "github.com/PeerDB-io/peerdb/flow/connectors/s3"
	connsnowflake "github.com/PeerDB-io/peerdb/flow/connectors/snowflake"
	"github.com/PeerDB-io/peerdb/flow/generated/protos"
	"github.com/PeerDB-io/peerdb/flow/internal"
	"github.com/PeerDB-io/peerdb/flow/model"
	"github.com/PeerDB-io/peerdb/flow/otel_metrics"
	"github.com/PeerDB-io/peerdb/flow/shared"
	"github.com/PeerDB-io/peerdb/flow/shared/exceptions"
)

type Connector interface {
	Close() error
	ConnectionActive(context.Context) error
}

type ValidationConnector interface {
	Connector

	// ValidationCheck performs validation for the connectors,
	// usually includes permissions to create and use objects (tables, schema etc).
	ValidateCheck(context.Context) error
}

type MirrorSourceValidationConnector interface {
	GetTableSchemaConnector

	// ValidateMirrorSource checks that the source is ready to replicate the configured tables.
	// MUST return *common.SourceTablesMissingError when a mapped source table is absent.
	ValidateMirrorSource(context.Context, *protos.FlowConnectionConfigsCore) error
}

type MirrorDestinationValidationConnector interface {
	Connector

	ValidateMirrorDestination(context.Context, *protos.FlowConnectionConfigsCore, map[string]*protos.TableSchema) error
}

type DestinationTableValidationConnector interface {
	Connector

	// ValidateDestinationTables checks table mapping settings that need neither the server nor source schemas.
	ValidateDestinationTables(context.Context, []*protos.TableMapping) error
}

type StatActivityConnector interface {
	Connector

	StatActivity(context.Context, *protos.PostgresPeerActivityInfoRequest) (*protos.PeerStatResponse, error)
}

type GetTableSchemaConnector interface {
	Connector

	// GetTableSchema returns the schema of a table in terms of type system.
	GetTableSchema(
		ctx context.Context,
		env map[string]string,
		version uint32,
		system protos.TypeSystem,
		tableMappings []*protos.TableMapping,
	) (map[string]*protos.TableSchema, error)
}

type GetSchemaConnector interface {
	Connector

	GetAllTables(context.Context) (*protos.AllTablesResponse, error)
	GetColumns(ctx context.Context, version uint32, schema string, table string) (*protos.TableColumnsResponse, error)
	GetSchemas(ctx context.Context) (*protos.PeerSchemasResponse, error)
	GetTablesInSchema(ctx context.Context, schema string, cdcEnabled bool) (*protos.SchemaTablesResponse, error)
}

type GetFlagsConnector interface {
	Connector

	// GetFlags detects peer capabilities (e.g., supported types) at flow creation time.
	// Flags are stored on the flow config and used for type mapping backwards compatibility.
	GetFlags(ctx context.Context) ([]string, error)
}

type CDCPullConnectorCore interface {
	GetTableSchemaConnector

	// EnsurePullability ensures that the connector is pullable.
	EnsurePullability(ctx context.Context, req *protos.EnsurePullabilityBatchInput) (
		*protos.EnsurePullabilityBatchOutput, error)

	// For InitialSnapshotOnly correctness without replication slot
	// `any` is for returning transaction if necessary.
	// tableMappings is the snapshotting flow's own table set, which is not always the
	// mirror's: a table addition runs this as a child flow scoped to just the tables being
	// added, and the catalog still holds the mirror's pre-addition config while it runs.
	ExportTxSnapshot(
		ctx context.Context,
		flowName string,
		tableMappings []*protos.TableMapping,
		env map[string]string,
	) (*protos.ExportTxSnapshotOutput, any, error)

	// `any` from ExportSnapshot passed here when done, allowing transaction to commit
	FinishExport(any) error

	// Setup replication in prep for initial copy
	SetupReplication(context.Context, shared.CatalogPool, *protos.SetupReplicationInput) (model.SetupReplicationResult, error)

	// Methods related to retrieving and pushing records for this connector as a source and destination.
	SetupReplConn(context.Context, map[string]string) error

	// Called when offset has been confirmed to destination
	UpdateReplStateLastOffset(ctx context.Context, lastOffset model.CdcCheckpoint) error

	// PullFlowCleanup drops both the Postgres publication and replication slot, as a part of DROP MIRROR
	PullFlowCleanup(ctx context.Context, jobName string) error
}

// TableAdditionSourceConnector is implemented by sources that need per-table setup
// before tables added to a running mirror can be replicated. Sources whose replication
// position already covers every table (e.g. MySQL binlog, MongoDB change streams) don't.
type TableAdditionSourceConnector interface {
	Connector

	// AddTablesToReplication runs before the added tables' initial snapshot, if any, and
	// must be idempotent. Starting replication before the snapshot may re-read rows
	// changed while it runs, which the destination's deduplication absorbs.
	AddTablesToReplication(ctx context.Context, req *protos.AddTablesToReplicationInput) error
}

type CDCPullConnector interface {
	CDCPullConnectorCore

	// This method should be idempotent, and should be able to be called multiple times with the same request.
	PullRecords(
		ctx context.Context,
		catalogPool shared.CatalogPool,
		otelManager *otel_metrics.OtelManager,
		req *model.PullRecordsRequest[model.RecordItems],
	) error
}

// QueryCDCPullConnector is implemented by sources that poll each table
// independently (no shared replication stream to isolate tables on top of),
// letting the activity drive per-table isolation, parallelism, and
// backpressure generically instead of each such connector reimplementing it.
type QueryCDCPullConnector interface {
	CDCPullConnectorCore

	// CurrentSourceTime returns the source clock used to calculate safe pull windows.
	CurrentSourceTime(ctx context.Context) (time.Time, error)

	// PullTableRecords pulls whatever is newly available for one source table
	// and streams it into req.Stream. This method should be idempotent given
	// the same time window.
	PullTableRecords(
		ctx context.Context,
		catalogPool shared.CatalogPool,
		otelManager *otel_metrics.OtelManager,
		req *model.PullTableRecordsRequest,
	) (model.PullTableRecordsResult, error)
}

type CDCPullPgConnector interface {
	CDCPullConnectorCore

	// This method should be idempotent, and should be able to be called multiple times with the same request.
	// It's signature, aside from type parameter, should match CDCPullConnector.PullRecords.
	PullPg(
		ctx context.Context,
		catalogPool shared.CatalogPool,
		otelManager *otel_metrics.OtelManager,
		req *model.PullRecordsRequest[model.PgItems],
	) error
}

type NormalizedTablesConnector interface {
	Connector

	// StartSetupNormalizedTables may be used to have SetupNormalizedTable calls run in a transaction.
	StartSetupNormalizedTables(ctx context.Context) (any, error)

	// CleanupSetupNormalizedTables may be used to rollback transaction started by StartSetupNormalizedTables.
	// Calling CleanupSetupNormalizedTables after FinishSetupNormalizedTables must be a nop.
	CleanupSetupNormalizedTables(ctx context.Context, tx any)

	// FinishSetupNormalizedTables may be used to finish transaction started by StartSetupNormalizedTables.
	FinishSetupNormalizedTables(ctx context.Context, tx any) error

	// SetupNormalizedTable sets up the normalized table on the connector.
	SetupNormalizedTable(
		ctx context.Context,
		tx any,
		config *protos.SetupNormalizedTableBatchInput,
		destinationTableIdentifier string,
		sourceTableSchema *protos.TableSchema,
		sourceType protos.DBType,
	) (bool, error)
}

type CDCSyncConnectorCore interface {
	Connector

	// NeedsSetupMetadataTables checks if the metadata table [PEERDB_MIRROR_JOBS] needs to be created.
	NeedsSetupMetadataTables(ctx context.Context) (bool, error)

	// SetupMetadataTables creates the metadata table [PEERDB_MIRROR_JOBS] if necessary.
	SetupMetadataTables(ctx context.Context) error

	// GetLastSyncBatchID gets the last batch synced to the destination from the metadata table
	GetLastSyncBatchID(ctx context.Context, jobName string) (int64, error)

	// CreateRawTable creates a raw table for the connector with a given name and a fixed schema.
	CreateRawTable(ctx context.Context, req *protos.CreateRawTableInput) (*protos.CreateRawTableOutput, error)

	// SyncFlowCleanup drops metadata tables on the destination, as a part of DROP MIRROR.
	SyncFlowCleanup(ctx context.Context, jobName string) error

	// ReplayTableSchemaDelta changes a destination table to match the schema at source
	// This could involve adding multiple columns.
	// Connectors which are non-normalizing should implement this as a nop.
	ReplayTableSchemaDeltas(ctx context.Context, env map[string]string, flowJobName string,
		tableMappings []*protos.TableMapping, schemaDeltas []*protos.TableSchemaDelta, flags []string, version uint32,
		sourceType protos.DBType,
	) error
}

type CDCSyncConnector interface {
	CDCSyncConnectorCore

	// SyncRecords pushes RecordItems to the destination peer and stores it in PeerDB specific tables.
	// This method should be idempotent, and should be able to be called multiple times with the same request.
	SyncRecords(ctx context.Context, req *model.SyncRecordsRequest[model.RecordItems]) (*model.SyncRe
```

### Core Architecture Module: `flow/connectors/external_metadata/query_cdc_replication_state.go`
```
package connmetadata

import (
	"context"
	"errors"
	"fmt"
	"log/slog"
	"time"

	"github.com/jackc/pgx/v5"

	"github.com/PeerDB-io/peerdb/flow/model"
)

const (
	queryCDCReplicationStateTableName = "query_cdc_replication_state"
	queryCDCAvroStageTableName        = "query_cdc_avro_stage"
)

// QueryCDCReplicationState is one source table's durable progress in the
// query-based CDC path (see connectors.QueryCDCPullConnector).
//
//nolint:govet // logically grouped, fieldalignment confuses things
type QueryCDCReplicationState struct {
	// CursorText is the opaque cursor last returned by PullTableRecords for
	// this table, empty if this table has never been synced.
	CursorText string
	// LastAttemptAt is when the latest poll attempt for this table started,
	// whether or not it completed successfully.
	LastAttemptAt time.Time
	// LastSyncedAt is when this table last completed a poll successfully,
	// zero if never synced.
	LastSyncedAt time.Time
	// SyncedBatchID is the latest batch this table has staged (synced but not
	// necessarily normalized yet).
	SyncedBatchID int64
	// NormalizedBatchID is the latest batch this table has normalized into its
	// final destination table. SyncedBatchID-NormalizedBatchID is this table's
	// own sync/normalize lag, used for per-table backpressure.
	NormalizedBatchID int64
	// LastNormalizedAt is when this table last completed a normalize
	// successfully, zero if never normalized.
	LastNormalizedAt time.Time
	// InsertsCount, UpdatesCount, DeletesCount are this table's cumulative
	// row counts normalized into its final destination table.
	InsertsCount int64
	UpdatesCount int64
	DeletesCount int64
}

// GetQueryCDCReplicationState reads a table's durable progress, defaulting to an
// empty state for a table never seen before.
func (p *PostgresMetadata) GetQueryCDCReplicationState(
	ctx context.Context, jobName string, sourceTableIdentifier string,
) (QueryCDCReplicationState, error) {
	var state QueryCDCReplicationState
	var lastAttemptAt, lastSyncedAt, lastNormalizedAt *time.Time
	if err := p.pool.QueryRow(ctx,
		`SELECT cursor_text, last_attempt_at, last_synced_at, synced_batch_id, normalized_batch_id, last_normalized_at,
			inserts_count, updates_count, deletes_count
		FROM `+queryCDCReplicationStateTableName+` WHERE flow_name = $1 AND source_table_identifier = $2`,
		jobName, sourceTableIdentifier,
	).Scan(&state.CursorText, &lastAttemptAt, &lastSyncedAt, &state.SyncedBatchID, &state.NormalizedBatchID, &lastNormalizedAt,
		&state.InsertsCount, &state.UpdatesCount, &state.DeletesCount); err != nil {
		if errors.Is(err, pgx.ErrNoRows) {
			return QueryCDCReplicationState{}, nil
		}
		return QueryCDCReplicationState{}, fmt.Errorf("failed to get table replication state for %s: %w", sourceTableIdentifier, err)
	}
	if lastAttemptAt != nil {
		state.LastAttemptAt = *lastAttemptAt
	}
	if lastSyncedAt != nil {
		state.LastSyncedAt = *lastSyncedAt
	}
	if lastNormalizedAt != nil {
		state.LastNormalizedAt = *lastNormalizedAt
	}
	return state, nil
}

// InitializeQueryCDCReplicationState seeds a table's cursor from the setup
// checkpoint before any per-table poll starts. Existing progress always wins;
// this only fills an uninitialized state row.
func (p *PostgresMetadata) InitializeQueryCDCReplicationState(
	ctx context.Context, jobName string, sourceTableIdentifier string, cursor string,
) error {
	if _, err := p.pool.Exec(ctx, `
		INSERT INTO `+queryCDCReplicationStateTableName+` (flow_name, source_table_identifier, cursor_text)
		VALUES ($1, $2, $3)
		ON CONFLICT (flow_name, source_table_identifier)
		DO UPDATE SET cursor_text = excluded.cursor_text, updated_at = now()
		WHERE `+queryCDCReplicationStateTableName+`.cursor_text = ''
			AND `+queryCDCReplicationStateTableName+`.synced_batch_id = 0
			AND `+queryCDCReplicationStateTableName+`.normalized_batch_id = 0
	`, jobName, sourceTableIdentifier, cursor); err != nil {
		return fmt.Errorf("failed to initialize table replication state for %s: %w", sourceTableIdentifier, err)
	}
	return nil
}

// RecordQueryCDCAttempt records that a poll attempt for this table
// started at attemptedAt, creating the row if this is the table's first poll.
func (p *PostgresMetadata) RecordQueryCDCAttempt(
	ctx context.Context, jobName string, sourceTableIdentifier string, attemptedAt time.Time,
) error {
	if _, err := p.pool.Exec(ctx, `
		INSERT INTO `+queryCDCReplicationStateTableName+` (flow_name, source_table_identifier, last_attempt_at)
		VALUES ($1, $2, $3)
		ON CONFLICT (flow_name, source_table_identifier)
		DO UPDATE SET last_attempt_at = excluded.last_attempt_at, updated_at = now()
	`, jobName, sourceTableIdentifier, attemptedAt); err != nil {
		p.logger.Error("failed to record table replication attempt", slog.String("table", sourceTableIdentifier), slog.Any("error", err))
		return fmt.Errorf("failed to record table replication attempt for %s: %w", sourceTableIdentifier, err)
	}
	return nil
}

// RecordQueryCDCSync persists a table's new cursor and, if newBatchID
// is non-zero, advances its synced_batch_id after a successful poll that
// produced records staged for normalize. newBatchID is zero for a poll that
// found nothing new; the cursor still advances but there's no batch to
// normalize. The state row always exists by now, RecordQueryCDCAttempt
// created it before the poll started.
func (p *PostgresMetadata) RecordQueryCDCSync(
	ctx context.Context, jobName string, sourceTableIdentifier string, cursor string, syncedAt time.Time, newBatchID int64,
) error {
	if _, err := p.pool.Exec(ctx, `
		UPDATE `+queryCDCReplicationStateTableName+`
		SET cursor_text = $3,
			last_synced_at = $4,
			synced_batch_id = GREATEST(synced_batch_id, $5),
			updated_at = now()
		WHERE flow_name = $1 AND source_table_identifier = $2
	`, jobName, sourceTableIdentifier, cursor, syncedAt, newBatchID); err != nil {
		p.logger.Error("failed to record table replication sync", slog.String("table", sourceTableIdentifier), slog.Any("error", err))
		return fmt.Errorf("failed to record table replication sync for %s: %w", sourceTableIdentifier, err)
	}
	return nil
}

// RecordQueryCDCNormalize advances a table's normalized_batch_id
// after batches up through normalizedBatchID have been inserted into its
// final destination table, records normalizedAt as the completion time, and
// adds rowCounts to the table's cumulative insert/update/delete counts. The
// count increment is skipped alongside last_normalized_at if normalizedBatchID
// was already applied, so a retry replaying the same range doesn't double count.
func (p *PostgresMetadata) RecordQueryCDCNormalize(
	ctx context.Context, jobName string, sourceTableIdentifier string, normalizedBatchID int64,
	rowCounts *model.RecordTypeCounts, normalizedAt time.Time,
) error {
	if _, err := p.pool.Exec(ctx, `
		UPDATE `+queryCDCReplicationStateTableName+`
		SET normalized_batch_id = GREATEST(normalized_batch_id, $3),
			last_normalized_at = CASE WHEN $3 > normalized_batch_id THEN $4 ELSE last_normalized_at END,
			inserts_count = CASE WHEN $3 > normalized_batch_id THEN inserts_count + $5 ELSE inserts_count END,
			updates_count = CASE WHEN $3 > normalized_batch_id THEN updates_count + $6 ELSE updates_count END,
			deletes_count = CASE WHEN $3 > normalized_batch_id THEN deletes_count + $7 ELSE deletes_count END,
			updated_at = now()
		WHERE flow_name = $1 AND source_table_identifier = $2
	`, jobName, sourceTableIdentifier, normalizedBatchID, normalizedAt,
		rowCounts.InsertCount.Load(), rowCounts.UpdateCount.Load(), rowCounts.DeleteCount.Load()); err != nil {
		p.logger.Error("failed to record table replication normalize", slog.String("table", sourceTableIdentifier), slog.Any("error", err))
		return fmt.Errorf("failed to record table replication normalize for %s: %w", sourceTableIdentifier, err)
	}
	return nil
}

// PruneQueryCDCReplicationState deletes rows for source tables no longer in
// activeSourceTables, along with any Avro batches they left staged, which will
// never be normalized now that the table is gone from the mirror.
func (p *PostgresMetadata) PruneQueryCDCReplicationState(
	ctx context.Context, jobName string, activeSourceTables []string,
) error {
	for _, table := range []string{queryCDCReplicationStateTableName, queryCDCAvroStageTableName} {
		if _, err := p.pool.Exec(ctx,
			`DELETE FROM `+table+` WHERE flow_name = $1 AND NOT (source_table_identifier = ANY($2))`,
			jobName, activeSourceTables,
		); err != nil {
			return fmt.Errorf("failed to prune %s: %w", table, err)
		}
	}
	return nil
}

// deleteQueryCDCReplicationStateInTx drops all query-based CDC state for a
// flow: per-table progress plus any Avro batches still staged for normalize.
func deleteQueryCDCReplicationStateInTx(ctx context.Context, tx pgx.Tx, jobName string) error {
	for _, table := range []string{queryCDCReplicationStateTableName, queryCDCAvroStageTableName} {
		if _, err := tx.Exec(ctx, `DELETE FROM `+table+` WHERE flow_name = $1`, jobName); err != nil {
			return err
		}
	}
	return nil
}

```

### Core Architecture Module: `flow/connectors/utils/autoenv.go`
```
package utils

import (
	"testing"

	"github.com/PeerDB-io/peerdb/flow/pkg/testutil"
)

func init() {
	if testing.Testing() {
		testutil.LoadEnv()
	}
}

```

### Core Architecture Module: `flow/connectors/utils/avro_writer.go`
```
package utils

import (
	"compress/flate"
	"context"
	"errors"
	"fmt"
	"io"
	"log/slog"
	"os"
	"runtime/debug"
	"sync/atomic"
	"time"

	"github.com/aws/aws-sdk-go-v2/aws"
	"github.com/aws/aws-sdk-go-v2/feature/s3/transfermanager"
	"github.com/twmb/avro/ocf"

	"github.com/PeerDB-io/peerdb/flow/generated/protos"
	"github.com/PeerDB-io/peerdb/flow/internal"
	"github.com/PeerDB-io/peerdb/flow/model"
	"github.com/PeerDB-io/peerdb/flow/pkg/common"
	"github.com/PeerDB-io/peerdb/flow/shared/exceptions"
	"github.com/PeerDB-io/peerdb/flow/shared/types"
)

type (
	AvroStorageLocation int64
)

const (
	AvroLocalStorage = iota
	AvroS3Storage
	AvroGCSStorage
)

// newOCFCodec returns a fresh codec, the OCF writer takes ownership and closes it
func newOCFCodec(c protos.AvroCodec) (ocf.Codec, error) {
	switch c {
	case protos.AvroCodec_Null:
		return nil, nil
	case protos.AvroCodec_Deflate:
		return ocf.DeflateCodec(flate.DefaultCompression), nil
	case protos.AvroCodec_Snappy:
		return ocf.SnappyCodec(), nil
	case protos.AvroCodec_ZStandard:
		return ocf.ZstdCodec(nil, nil)
	default:
		return nil, fmt.Errorf("unsupported Avro compression codec %s", c)
	}
}

type peerDBOCFWriter struct {
	stream               *model.QRecordStream
	avroSchema           *model.QRecordAvroSchemaDefinition
	sizeTracker          *model.QRecordAvroChunkSizeTracker
	avroCompressionCodec protos.AvroCodec
	targetDWH            protos.DBType
}

type AvroFile struct {
	FilePath        string              `json:"filePath"`
	StorageLocation AvroStorageLocation `json:"storageLocation"`
	NumRecords      int64               `json:"numRecords"`
}

func (l *AvroFile) Cleanup(ctx context.Context) {
	if l.StorageLocation == AvroLocalStorage {
		if err := os.Remove(l.FilePath); err != nil && !os.IsNotExist(err) {
			slog.WarnContext(ctx, "unable to delete temporary Avro file", slog.Any("error", err))
		}
	}
}

func NewPeerDBOCFWriter(
	stream *model.QRecordStream,
	avroSchema *model.QRecordAvroSchemaDefinition,
	avroCompressionCodec protos.AvroCodec,
	targetDWH protos.DBType,
	sizeTracker *model.QRecordAvroChunkSizeTracker,
) *peerDBOCFWriter {
	return &peerDBOCFWriter{
		stream:               stream,
		avroSchema:           avroSchema,
		avroCompressionCodec: avroCompressionCodec,
		targetDWH:            targetDWH,
		sizeTracker:          sizeTracker,
	}
}

func (p *peerDBOCFWriter) WriteOCF(
	ctx context.Context,
	env map[string]string,
	w io.Writer,
	typeConversions map[string]types.TypeConversion,
	numericTruncator model.SnapshotTableNumericTruncator,
) (int64, error) {
	codec, err := newOCFCodec(p.avroCompressionCodec)
	if err != nil {
		return 0, fmt.Errorf("failed to create OCF codec: %w", err)
	}
	ocfWriter, err := ocf.NewWriter(
		w, p.avroSchema.Schema, ocf.WithCodec(codec),
		ocf.WithBlockCount(8192), ocf.WithBlockBytes(1<<26),
	)
	if err != nil {
		return 0, fmt.Errorf("failed to create OCF writer: %w", err)
	}
	defer ocfWriter.Close()

	numRows, err := p.writeRecordsToOCFWriter(ctx, env, ocfWriter, typeConversions, numericTruncator)
	if err != nil {
		return 0, fmt.Errorf("failed to write records to OCF writer: %w", err)
	}
	return numRows, nil
}

func (p *peerDBOCFWriter) WriteRecordsToS3(
	ctx context.Context,
	env map[string]string,
	bucketName string,
	key string,
	s3Creds AWSCredentialsProvider,
	typeConversions map[string]types.TypeConversion,
	numericTruncator model.SnapshotTableNumericTruncator,
) (AvroFile, error) {
	logger := internal.LoggerFromCtx(ctx)
	s3svc, err := CreateS3Client(ctx, s3Creds)
	if err != nil {
		logger.Error("failed to create S3 client", slog.Any("error", err))
		return AvroFile{}, fmt.Errorf("failed to create S3 client: %w", err)
	}

	r, w := io.Pipe()
	defer r.Close()

	var writeOcfError error
	var numRows int64

	go func() {
		defer func() {
			if r := recover(); r != nil {
				writeOcfError = fmt.Errorf("panic occurred during WriteOCF: %v", r)
				stack := string(debug.Stack())
				logger.Error("panic during WriteOCF", slog.Any("error", writeOcfError), slog.String("stack", stack))
			}
			w.Close()
		}()
		numRows, writeOcfError = p.WriteOCF(ctx, env, w, typeConversions, numericTruncator)
	}()

	partSize, err := internal.PeerDBS3PartSize(ctx, env)
	if err != nil {
		return AvroFile{}, fmt.Errorf("could not get s3 part size config: %w", err)
	}

	uploader := transfermanager.New(s3svc, S3TransferOptions(partSize))

	if _, err := uploader.UploadObject(ctx, &transfermanager.UploadObjectInput{
		Bucket: aws.String(bucketName),
		Key:    aws.String(key),
		Body:   r,
	}); err != nil {
		// transfermanager loses the context.Canceled unwrap chain when AbortMultipartUpload also
		// fails on the canceled upload context; rejoin the cause so classifier sees the cancellation
		// https://github.com/aws/aws-sdk-go-v2/blob/feature/s3/transfermanager/v0.3.10/feature/s3/transfermanager/api_op_UploadObject.go#L1204
		if ctxErr := context.Cause(ctx); ctxErr != nil {
			err = errors.Join(err, ctxErr)
		}
		s3Path := "s3://" + bucketName + "/" + key
		logger.Error("failed to upload file", slog.Any("error", err), slog.String("s3_path", s3Path))
		return AvroFile{}, exceptions.NewS3Error(fmt.Errorf("failed to upload file: %w", err))
	}

	if writeOcfError != nil {
		logger.Error("failed to write records to OCF", slog.Any("error", writeOcfError))
		return AvroFile{}, writeOcfError
	}

	logger.Info("finished s3 upload")

	return AvroFile{
		StorageLocation: AvroS3Storage,
		FilePath:        key,
		NumRecords:      numRows,
	}, nil
}

func (p *peerDBOCFWriter) WriteRecordsToAvroFile(ctx context.Context, env map[string]string, filePath string) (AvroFile, error) {
	file, err := os.Create(filePath)
	if err != nil {
		return AvroFile{}, fmt.Errorf("failed to create temporary Avro file: %w", err)
	}
	defer file.Close()
	printFileStats := func(message string) {
		logger := internal.LoggerFromCtx(ctx)
		stats, err := file.Stat()
		if err != nil {
			return
		}
		logger.Info(message, slog.String("file", filePath), slog.Int64("size", stats.Size()))
	}
	shutdown := common.Interval(ctx, time.Minute, func() { printFileStats("writing to temporary Avro file") })
	defer shutdown()

	numRecords, err := p.WriteOCF(ctx, env, file, nil, nil)
	if err != nil {
		return AvroFile{}, fmt.Errorf("failed to write records to temporary Avro file: %w", err)
	}

	printFileStats("finished writing to temporary Avro file")
	return AvroFile{
		NumRecords:      numRecords,
		StorageLocation: AvroLocalStorage,
		FilePath:        filePath,
	}, nil
}

func (p *peerDBOCFWriter) getAvroFieldNamesFromSchema() []string {
	fields := p.avroSchema.Schema.Root().Fields
	avroFieldNames := make([]string, len(fields))
	for i := range fields {
		avroFieldNames[i] = fields[i].Name
	}
	return avroFieldNames
}

func (p *peerDBOCFWriter) writeRecordsToOCFWriter(
	ctx context.Context,
	env map[string]string,
	ocfWriter *ocf.Writer,
	typeConversions map[string]types.TypeConversion,
	numericTruncator model.SnapshotTableNumericTruncator,
) (int64, error) {
	logger := internal.LoggerFromCtx(ctx)

	avroFieldNames := p.getAvroFieldNamesFromSchema()
	avroConverter, err := model.NewQRecordAvroConverter(
		ctx, env, p.avroSchema, p.targetDWH, avroFieldNames, logger,
	)
	if err != nil {
		return 0, err
	}

	// Create null mismatch tracker if in nullable lax mode
	avroConverter.NullMismatchTracker = model.NewNullMismatchTracker(p.stream.SchemaDebug())

	logger.Info("writing records to OCF start",
		slog.Int("channelLen", len(p.stream.Records)))

	numRows := atomic.Int64{}
	writeStart := time.Now()

	shutdown := common.Interval(ctx, time.Minute, func() {
		logger.Info("written records to OCF",
			slog.Int64("records", numRows.Load()),
			slog.Int("channelLen", len(p.stream.Records)),
			slog.Float64("elapsedMinutes", time.Since(writeStart).Minutes()),
			slog.String("compression", p.avroCompressionCodec.String()))
	})
	defer shutdown()

	format, err := internal.PeerDBBinaryFormat(ctx, env)
	if err != nil {
		return 0, err
	}

	calcSize := p.sizeTracker != nil
	for qrecord := range p.stream.Records {
		if err := ctx.Err(); err != nil {
			return numRows.Load(), err
		} else {
			avroMap, size, err := avroConverter.Convert(ctx, env, qrecord, typeConversions, numericTruncator, format, calcSize)
			if err != nil {
				logger.Error("Failed to convert QRecord to Avro compatible map", slog.Any("error", err))
				return numRows.Load(), fmt.Errorf("failed to convert QRecord to Avro compatible map: %w", err)
			}

			if err := ocfWriter.Encode(avroMap); err != nil {
				logger.Error("Failed to write record to OCF", slog.Any("error", err))
				return numRows.Load(), fmt.Errorf("failed to write record to OCF: %w", err)
			}

			if calcSize {
				p.sizeTracker.Bytes.Add(size)
			}

			numRows.Add(1)
		}
	}

	logger.Info("finished writing records to OCF",
		slog.Int64("records", numRows.Load()),
		slog.Float64("elapsedMinutes", time.Since(writeStart).Minutes()),
		slog.String("compression", p.avroCompressionCodec.String()),
	)

	if avroConverter.NullMismatchTracker != nil {
		avroConverter.NullMismatchTracker.LogIfMismatch(ctx, logger)
	}

	if err := p.stream.Err(); err != nil {
		logger.Error("Failed to get record from stream", slog.Any("error", err))
		return numRows.Load(), fmt.Errorf("failed to get record from stream: %w", err)
	}

	return numRows.Load(), nil
}

```

### Core Architecture Module: `flow/connectors/utils/aws.go`
```
package utils

import (
	"context"
	"crypto/tls"
	"fmt"
	"net/http"
	"net/url"
	"os"
	"regexp"
	"strings"
	"time"

	"github.com/aws/aws-sdk-go-v2/aws"
	v4 "github.com/aws/aws-sdk-go-v2/aws/signer/v4"
	"github.com/aws/aws-sdk-go-v2/config"
	"github.com/aws/aws-sdk-go-v2/credentials"
	"github.com/aws/aws-sdk-go-v2/credentials/stscreds"
	"github.com/aws/aws-sdk-go-v2/feature/s3/transfermanager"
	"github.com/aws/aws-sdk-go-v2/service/s3"
	"github.com/aws/aws-sdk-go-v2/service/sts"
	smithyendpoints "github.com/aws/smithy-go/endpoints"
	"github.com/google/uuid"

	"github.com/PeerDB-io/peerdb/flow/generated/protos"
	"github.com/PeerDB-io/peerdb/flow/internal"
	"github.com/PeerDB-io/peerdb/flow/pkg/common"
)

const (
	_peerDBCheck = "peerdb_check"
)

var s3CompatibleServiceEndpointPattern = regexp.MustCompile(`^https?://[a-zA-Z0-9.-]+(:\d+)?$`)

type PeerAWSCredentials struct {
	Credentials    aws.Credentials
	RoleArn        *string
	ChainedRoleArn *string
	EndpointUrl    *string
	Region         string
	RootCAs        *string
	TlsHost        string
}

func NewPeerAWSCredentials(s3 *protos.S3Config) PeerAWSCredentials {
	if s3 == nil {
		return PeerAWSCredentials{}
	}
	return PeerAWSCredentials{
		Credentials: aws.Credentials{
			AccessKeyID:     s3.GetAccessKeyId(),
			SecretAccessKey: s3.GetSecretAccessKey(),
		},
		RoleArn:        s3.RoleArn,
		ChainedRoleArn: nil,
		EndpointUrl:    s3.Endpoint,
		Region:         s3.GetRegion(),
		RootCAs:        s3.RootCa,
		TlsHost:        s3.TlsHost,
	}
}

type AWSCredentials struct {
	EndpointUrl *string
	AWS         aws.Credentials
}

type AWSCredentialsProvider interface {
	Retrieve(ctx context.Context) (AWSCredentials, error)
	GetUnderlyingProvider() aws.CredentialsProvider
	GetRegion() string
	GetEndpointURL() string
	GetTlsConfig() (*string, string)
}

type ConfigBasedAWSCredentialsProvider struct {
	config aws.Config
}

func NewConfigBasedAWSCredentialsProvider(config aws.Config) *ConfigBasedAWSCredentialsProvider {
	return &ConfigBasedAWSCredentialsProvider{config: config}
}

func (r *ConfigBasedAWSCredentialsProvider) GetUnderlyingProvider() aws.CredentialsProvider {
	return r.config.Credentials
}

func (r *ConfigBasedAWSCredentialsProvider) GetRegion() string {
	return r.config.Region
}

func (r *ConfigBasedAWSCredentialsProvider) GetEndpointURL() string {
	endpoint := ""
	if r.config.BaseEndpoint != nil {
		endpoint = *r.config.BaseEndpoint
	}

	return endpoint
}

func (r *ConfigBasedAWSCredentialsProvider) GetTlsConfig() (*string, string) {
	return nil, ""
}

// Retrieve should be called as late as possible in order to have credentials with latest expiry
func (r *ConfigBasedAWSCredentialsProvider) Retrieve(ctx context.Context) (AWSCredentials, error) {
	retrieved, err := r.config.Credentials.Retrieve(ctx)
	if err != nil {
		return AWSCredentials{}, err
	}
	return AWSCredentials{
		AWS:         retrieved,
		EndpointUrl: r.config.BaseEndpoint,
	}, nil
}

type StaticAWSCredentialsProvider struct {
	credentials AWSCredentials
	region      string
	rootCAs     *string
	tlsHost     string
}

func NewStaticAWSCredentialsProvider(credentials AWSCredentials, region string, rootCAs *string, tlsHost string) *StaticAWSCredentialsProvider {
	return &StaticAWSCredentialsProvider{
		credentials: credentials,
		region:      region,
		rootCAs:     rootCAs,
		tlsHost:     tlsHost,
	}
}

func (s *StaticAWSCredentialsProvider) GetUnderlyingProvider() aws.CredentialsProvider {
	return credentials.NewStaticCredentialsProvider(s.credentials.AWS.AccessKeyID, s.credentials.AWS.SecretAccessKey,
		s.credentials.AWS.SessionToken)
}

func (s *StaticAWSCredentialsProvider) GetRegion() string {
	return s.region
}

func (s *StaticAWSCredentialsProvider) Retrieve(ctx context.Context) (AWSCredentials, error) {
	return s.credentials, nil
}

func (s *StaticAWSCredentialsProvider) GetEndpointURL() string {
	if s.credentials.EndpointUrl != nil {
		return *s.credentials.EndpointUrl
	}
	return ""
}

func (s *StaticAWSCredentialsProvider) GetTlsConfig() (*string, string) {
	return s.rootCAs, s.tlsHost
}

type AssumeRoleBasedAWSCredentialsProvider struct {
	Provider aws.CredentialsProvider // New Credentials
	config   aws.Config              // Initial Config
}

func NewAssumeRoleBasedAWSCredentialsProvider(
	ctx context.Context,
	config aws.Config,
	roleArn string,
	sessionName string,
) (*AssumeRoleBasedAWSCredentialsProvider, error) {
	provider := stscreds.NewAssumeRoleProvider(sts.NewFromConfig(config), roleArn, func(o *stscreds.AssumeRoleOptions) {
		o.RoleSessionName = sessionName
	})
	if _, err := provider.Retrieve(ctx); err != nil {
		return nil, fmt.Errorf("failed to retrieve chained AWS credentials: %w", err)
	}
	return &AssumeRoleBasedAWSCredentialsProvider{
		config:   config,
		Provider: aws.NewCredentialsCache(provider),
	}, nil
}

func (a *AssumeRoleBasedAWSCredentialsProvider) Retrieve(ctx context.Context) (AWSCredentials, error) {
	retrieved, err := a.Provider.Retrieve(ctx)
	if err != nil {
		return AWSCredentials{}, err
	}
	return AWSCredentials{
		AWS:         retrieved,
		EndpointUrl: new(a.GetEndpointURL()),
	}, nil
}

func (a *AssumeRoleBasedAWSCredentialsProvider) GetUnderlyingProvider() aws.CredentialsProvider {
	return a.Provider
}

func (a *AssumeRoleBasedAWSCredentialsProvider) GetRegion() string {
	return a.config.Region
}

func (a *AssumeRoleBasedAWSCredentialsProvider) GetEndpointURL() string {
	endpoint := ""
	if a.config.BaseEndpoint != nil {
		endpoint = *a.config.BaseEndpoint
	}

	return endpoint
}

func (a *AssumeRoleBasedAWSCredentialsProvider) GetTlsConfig() (*string, string) {
	return nil, ""
}

func getPeerDBAWSEnv(connectorName string, awsKey string) string {
	return os.Getenv(fmt.Sprintf("PEERDB_%s_AWS_CREDENTIALS_%s", strings.ToUpper(connectorName), awsKey))
}

func LoadPeerDBAWSEnvConfigProvider(connectorName string) *StaticAWSCredentialsProvider {
	accessKeyId := getPeerDBAWSEnv(connectorName, "AWS_ACCESS_KEY_ID")
	secretAccessKey := getPeerDBAWSEnv(connectorName, "AWS_SECRET_ACCESS_KEY")
	sessionToken := getPeerDBAWSEnv(connectorName, "AWS_SESSION_TOKEN")
	region := getPeerDBAWSEnv(connectorName, "AWS_REGION")
	endpointUrl := getPeerDBAWSEnv(connectorName, "AWS_ENDPOINT_URL_S3")
	rootCa := getPeerDBAWSEnv(connectorName, "ROOT_CA")
	tlsHost := getPeerDBAWSEnv(connectorName, "TLS_HOST")
	var endpointUrlPtr *string
	if endpointUrl != "" {
		endpointUrlPtr = &endpointUrl
	}

	if accessKeyId == "" && secretAccessKey == "" && region == "" && endpointUrl == "" {
		return nil
	}

	var rootCAs *string
	if rootCa != "" {
		rootCAs = &rootCa
	}

	return NewStaticAWSCredentialsProvider(AWSCredentials{
		AWS: aws.Credentials{
			AccessKeyID:     accessKeyId,
			SecretAccessKey: secretAccessKey,
			SessionToken:    sessionToken,
		},
		EndpointUrl: endpointUrlPtr,
	}, region, rootCAs, tlsHost)
}

func GetAWSCredentialsProvider(ctx context.Context, connectorName string, peerCredentials PeerAWSCredentials) (AWSCredentialsProvider, error) {
	logger := internal.LoggerFromCtx(ctx)
	if peerCredentials.Credentials.AccessKeyID != "" || peerCredentials.Credentials.SecretAccessKey != "" ||
		peerCredentials.Region != "" || (peerCredentials.RoleArn != nil && *peerCredentials.RoleArn != "") ||
		(peerCredentials.ChainedRoleArn != nil && *peerCredentials.ChainedRoleArn != "") ||
		(peerCredentials.EndpointUrl != nil && *peerCredentials.EndpointUrl != "") {
		staticProvider := NewStaticAWSCredentialsProvider(AWSCredentials{
			AWS:         peerCredentials.Credentials,
			EndpointUrl: peerCredentials.EndpointUrl,
		}, peerCredentials.Region, peerCredentials.RootCAs, peerCredentials.TlsHost)
		if peerCredentials.RoleArn == nil || *peerCredentials.RoleArn == "" {
			logger.Info("Received AWS credentials from peer for connector: " + connectorName)
			return staticProvider, nil
		}
		awsConfig, err := config.LoadDefaultConfig(ctx)
		if err != nil {
			return nil, err
		}
		awsConfig.Credentials = stscreds.NewAssumeRoleProvider(sts.NewFromConfig(awsConfig), *peerCredentials.RoleArn,
			func(options *stscreds.AssumeRoleOptions) {
				options.RoleSessionName = getAssumedRoleSessionName()
			},
		)
		if peerCredentials.ChainedRoleArn != nil && *peerCredentials.ChainedRoleArn != "" {
			logger.Info("Received AWS credentials with chained role from peer for connector: " + connectorName)
			return NewAssumeRoleBasedAWSCredentialsProvider(ctx, awsConfig, *peerCredentials.ChainedRoleArn, getChainedRoleSessionName())
		}
		logger.Info("Received AWS credentials from peer for connector: " + connectorName)
		return NewConfigBasedAWSCredentialsProvider(awsConfig), nil
	}
	envCredentialsProvider := LoadPeerDBAWSEnvConfigProvider(connectorName)
	if envCredentialsProvider != nil {
		logger.Info("Received AWS credentials from PeerDB Env for connector: " + connectorName)
		return envCredentialsProvider, nil
	}

	awsConfig, err := config.LoadDefaultConfig(ctx, func(options *config.LoadOptions) error {
		options.CredentialsCacheOptions = func(options *aws.CredentialsCacheOptions) {
			options.ExpiryWindow = time.Hour
			options.ExpiryWindowJitterFrac = 0
		}
		return nil
	})
	if err != nil {
		return nil, err
	}
	logger.Info("Received AWS credentials from SDK config for connector: " + connectorName)
	return NewConfigBasedAWSCredentialsProvider(awsConfig), nil
}

const MaxAWSSessionNameLength = 63 // Docs mention 64 as limit, but always good to stay under

func getAssumedRoleSessionName() string {
	defaultSessionName := "peeraws"
	if deployUid := internal.PeerDBDeploymentUID(); deployUid != "" {
		defaultSessionName += "-" + deployUid
	}
	sessionName := internal.GetEnvString("PEERDB_AWS_ASSUMED_ROLE_SESSION_NAME", defaultSessionName)
	if len(sessionName) > MaxAWSSessionNameLength {
		sessionName = sessionName[:MaxAWSSessionNameLength-1]
	}
	return sessionName
}

func getChainedRoleSessionName() string {
	defaultSessionName := "peerchain"
	if deployUid := internal.PeerDBDeploymentUID(); deployUid != "" {
		defaultSession
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #4902** (2026-11-06): **[Bug]: Postgres → ClickHouse CDC silently missing ~30% of updates on one table, no errors surfaced**
  *Symptoms*: ### Description  A Postgres → ClickHouse CDC mirror has been silently missing a consistent share of rows on one table.  **Expected**: ClickHouse row state matches Postgres after deduplication to the latest version per PK.  **Actual**: From July 6 onward, ~30% are missing every day (~1000 rows/day). The mirror reports healthy throughout: no errors, no failed syncs, replication slot advancing normally.  **Observations** - Missing rows are absent entirely in CH. - Not occurring after downgrade to stable-v0.32.1:  - Applies to all tables in the same mirror  **How we count:** Same day boundaries on both sides. ClickHouse is deduplicated to the latest version per PK (`LIMIT 1 BY id` ordered by `_peerdb_version DESC`), excluding `_peerdb_is_deleted = 1`. Same result with `FINAL`.  **Environment** - Deployment: self-hosted on K8s, Helm chart - Source: Postgres 17.9, RDS, CDC from replica - `REPLICA IDENTITY` on  affected tables: DEFAULT - TOAST-able columns on table: yes - Destination: ClickHouse 25.12.11.4, self-hosted, `ReplicatedReplacingMergeTree`  **Questions** 1. Are there known cases where an UPDATE is acknowledged (slot advances) but not normalized into ClickHouse, e.g. unchanged-TOAST handling or schema-change replay? 2. Is there a log line or catalog query showing per-table normalize counts per batch, so we can find where rows go missing? 3. Any way to backfill a date range? Resync is table-wide only, and we want to find the trigger before resyncing so we don't recreate the

- **Issue #4843** (2026-10-14): **[Bug]: minio/minio image no longer available on Docker Hub**
  *Symptoms*: ### Description  Minio have removed the image. - https://hub.docker.com/u/minio/minio  ### Steps to reproduce  ```bash bash ./run-peerdb.sh [+] pull 5/10  ⠋ Image ghcr.io/peerdb-io/peerdb-server:stable-v0.37.8                                                                              Pulling                                            1.1s  ⠋ Image ghcr.io/peerdb-io/flow-worker:stable-v0.37.8                                                                                Pulling                                            1.1s  ! Image postgres:18-alpine@sha256:d3e1620b530c944afa6e887d22eb899824da68e19c52024bf98f5220c88a65b2                                  Interrupted                                        1.1s  ⠋ Image ghcr.io/peerdb-io/flow-snapshot-worker:stable-v0.37.8                                                                       Pulling                                            1.1s  ✘ Image minio/minio:latest@sha256:14cea493d9a34af32f524e538b8346cf79f3321eff8e708c1e2960462bd8936e                                  Error pull access denied for minio/minio,...       1.1s  ! Image temporalio/ui:2.54.1@sha256:ff0943fe532b8e33c46cd28b29e81e0ce0b6f55b9ee50a38ef1b437cc4de3fa5                                Interrupted                                        1.1s  ! Image temporalio/admin-tools:1.25.2-tctl-1.18.1-cli-1.1.1@sha256:da0c7a7982b571857173ab8f058e7f139b3054800abb4dcb100445d29a563ee8 Interrupted                                        1.1s  ⠋ Image ghcr.io/peerdb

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

### Incident Patch 1: `4e3dc3ed` (2026-11-28)
**Commit Message**: PG-PG: Apply a batch in source order when MERGE would diverge (#5074)

Normalize previously collapsed each batch to the last change per key and
MERGEd on the new key, causing issues with primary key updates, unique
constraint swaps, TOASTed columns, and tables using `REPLICA IDENTITY
FULL` or `USING INDEX`.

The fix replays affected tables' changes individually in
`_peerdb_timestamp` order, matching old row identities, preserving
unchanged TOAST values, and applying updates, inserts, and deletes
correctly. Tables without a usable key match exactly one row using the
old row image.

MERGE remains the default when safe, with ordered replay as a fallback
for immediate unique or exclusion constraint violations.


### Round trips

A batch now takes the same number of round trips however many tables it
has: BEGIN, one query (`batchTablesSQL`) for every table's index info
and primary key moves, one pipeline with all tables' statements and the
metadata update, then COMMIT.

- A table with another unique or exclusion index runs as one DO block:
the MERGE, and the source order replay in its exception handler if the
MERGE hits 23505/23P01. The server makes that decision, so a conflict
costs no

**File**: `flow/connectors/postgres/client.go` (modified, +0/-30)
```diff
@@ -5,7 +5,6 @@ import (
 	"errors"
 	"fmt"
 	"log/slog"
-	"slices"
 	"strings"
 
 	"github.com/jackc/pgerrcode"
@@ -49,8 +48,6 @@ const (
 	updateMetadataForNormalizeRecordsSQL = "UPDATE %s.%s SET normalize_batch_id=$1 WHERE mirror_job_name=$2"
 	setSessionReplicaRoleSQL             = "SET LOCAL session_replication_role = 'replica'"
 
-	getDistinctDestinationTableNamesSQL = `SELECT DISTINCT _peerdb_destination_table_name FROM %s.%s WHERE
-	_peerdb_batch_id=$1`
 	getTableNameToUnchangedToastColsSQL = `SELECT _peerdb_destination_table_name,
 	ARRAY_AGG(DISTINCT _peerdb_unchanged_toast_columns) FROM %s.%s WHERE
 	_peerdb_batch_id=$1 AND _peerdb_record_type!=2 GROUP BY _peerdb_destination_table_name`
@@ -809,33 +806,6 @@ func (c *PostgresConnector) updateSyncMetadata(ctx context.Context, flowJobName
 	return nil
 }
 
-func (c *PostgresConnector) getDistinctTableNamesInBatch(
-	ctx context.Context,
-	flowJobName string,
-	currentBatchID int64,
-	tableToSchema map[string]*protos.TableSchema,
-) ([]string, error) {
-	rawTableIdentifier := getRawTableIdentifier(flowJobName)
-
-	rows, err := c.conn.Query(ctx, fmt.Sprintf(getDistinctDestinationTableNamesSQL, c.metadataSchema,
-		rawTableIdentifier), currentBatchID)
-	if err != nil {
-		return nil, fmt.Errorf("error while retrieving table names for normalization: %w", err)
-	}
-
-	destinationTableNames, err := pgx.CollectRows[string](rows, pgx.RowTo)
-	if err != nil {
-		return nil, fmt.Errorf("failed to scan row: %w", err)
-	}
-	return slices.DeleteFunc(destinationTableNames, func(name string) bool {
-		if _, ok := tableToSchema[name]; !ok {
-			c.logger.Warn("table not found in table to schema mapping", "table", name)
-			return true
-		}
-		return false
-	}), nil
-}
-
 func (c *PostgresConnector) getTableNametoUnchangedCols(
 	ctx context.Context,
 	flowJobName string,
```

**File**: `flow/connectors/postgres/normalize_apply.go` (modified, +277/-7)
```diff
@@ -2,20 +2,290 @@ package connpostgres
 
 import (
 	"context"
+	"encoding/json"
+	"errors"
+	"fmt"
+	"log/slog"
+	"slices"
+	"strconv"
+	"strings"
 
 	"github.com/jackc/pgx/v5"
+
+	"github.com/PeerDB-io/peerdb/flow/generated/protos"
+	"github.com/PeerDB-io/peerdb/flow/model"
+	"github.com/PeerDB-io/peerdb/flow/pkg/common"
+	"github.com/PeerDB-io/peerdb/flow/shared"
 )
 
-func (c *PostgresConnector) normalizeTable(
-	ctx context.Context, tx pgx.Tx, batchID int64, table string, gen *normalizeStmtGenerator,
+/*
+normalizeBatch applies one batch to the destination in one transaction, with the same number of
+round trips however many tables the batch has:
+
+ 1. BEGIN
+ 2. readBatchTables: one query that lists the batch's tables and reads how each must be applied
+ 3. one pipeline with every table's statements and the metadata update
+ 4. COMMIT
+
+pgx adds a round trip before 2 or 3 when they have statements it hasn't prepared on this connection yet.
+Every decision that needs a result from the server, like replaying a table whose MERGE conflicts, is made
+by the server inside a statement, so a batch never waits on the client in between.
+*/
+func (c *PostgresConnector) normalizeBatch(
+	ctx context.Context,
+	batchID int64,
+	req *model.NormalizeRecordsRequest,
+	gen *normalizeStmtGenerator,
 ) (int, error) {
+	tx, err := c.conn.Begin(ctx)
+	if err != nil {
+		return 0, fmt.Errorf("error starting transaction for normalizing records: %w", err)
+	}
+	defer shared.RollbackTx(tx, c.logger)
+
+	tables, err := c.readBatchTables(ctx, tx, batchID, gen)
+	if err != nil {
+		return 0, err
+	}
+	statements := c.planBatch(batchID, req.FlowJobName, tables, gen)
+	rows, err := c.runBatch(ctx, tx, batchID, statements)
+	if err != nil {
+		return 0, err
+	}
+
+	if err := tx.Commit(ctx); err != nil {
+		return 0, fmt.Errorf("failed to commit normalize transaction: %w", err)
+	}
+	return rows, nil
+}
+
+// batchTable is a destination table with changes in the batch.
+type batchTable struct {
+	name string
+	// an update in the batch changes the row's primary key, or a delete has no primary key; see batchTablesSQL
+	primaryKeyMoves bool
+	destinationTableIndexInfo
+}
+
+type destinationTableIndexInfo struct {
+	// a non-partial unique index on the destination uses only the (source) primary key columns,
+	// so matching on the key finds at most one row
+	isPrimaryKeyUnique bool
+	// the destination has another immediate (non-deferrable) unique or exclusion index,
+	// so a batch-final MERGE can collide on intermediate states (23505/23P01)
+	hasSecondaryUniqueIndex bool
+}
+
+/*
+batchTablesSQL lists the destination tables of batch $1. $2 has every mirror table:
+{"<table>": {"q": "<quoted table name>", "k": ["<primary key column>", ...]}}.
+
+For each table it returns:
+
+primary_key_moves: a MERGE on the primary key would apply the batch wrongly, because of
+ 1. an update whose old tuple has a different primary key than its new tuple, i.e. the row moved to a new key, or
+ 2. a delete without a primary key value. This happens when the source's replica identity was changed to
+    another index after the mirror was set up: pgoutput then sends only that index's columns, and a MERGE on the
+    primary key would never match the row, losing the delete.
+    Only deletes and updates with an old tuple (has_old_tuple) can do either. jsonb || lets the right side win,
+    so _peerdb_data || _peerdb_match_data has the old key if the old tuple has one, else the new key.
+
+pk_unique and secondary_unique, from the destination's indexes, where keyed counts how many of an index's
+key columns are primary key columns:
+  - pk_unique: some non-partial unique index uses only primary key columns.
+  - secondary_unique: some immediate unique/exclusion index other than the one on exactly the primary key.
+  - A table that doesn't exist has neither, and its MERGE reports the error.
+*/
+const batchTablesSQL = `WITH mirror_tables AS (
+	SELECT t.name, t.v->>'q' AS quoted_name, ARRAY(SELECT jsonb_array_elements_text(t.v->'k')) AS keys
+	FROM jsonb_each($2::jsonb) t(name, v)
+), batch_tables AS (
+	SELECT x._peerdb_destination_table_name AS name, m.quoted_name, m.keys,
+		bool_or(x._peerdb_record_type = 2 OR x._peerdb_record_type = 1 AND x._peerdb_match_data <> '{}') AS has_old_tuple,
+		bool_or(x._peerdb_record_type = 1 AND EXISTS(SELECT FROM unnest(m.keys) k
+				WHERE (x._peerdb_data || x._peerdb_match_data)->k IS DISTINCT FROM x._peerdb_data->k)
+			OR x._peerdb_record_type = 2 AND EXISTS(SELECT FROM unnest(m.keys) k WHERE x._peerdb_data->>k IS NULL)) AS key_moved
+	FROM %s.%s x LEFT JOIN mirror_tables m ON m.name = x._peerdb_destination_table_name
+	WHERE x._peerdb_batch_id = $1
+	GROUP BY 1, 2, 3
+)
+SELECT b.name, coalesce(b.has_old_tuple AND b.key_moved, false) AS primary_key_moves,
+	coalesce(d.pk_unique, false), coalesce(d.secondary_unique, false)
+FROM batch_tables b LEFT JOIN LATERAL (
+	SELECT bool_or(indisunique AND indpred IS NULL AND 
```

**File**: `flow/connectors/postgres/normalize_apply_test.go` (modified, +568/-32)
```diff
@@ -4,8 +4,12 @@ package connpostgres
 
 import (
 	"fmt"
+	"os"
+	"slices"
+	"strconv"
 	"strings"
 	"testing"
+	"time"
 
 	"github.com/stretchr/testify/require"
 
@@ -16,13 +20,18 @@ import (
 )
 
 type applyCase struct {
-	table  string
-	ddl    string
-	full   bool
+	table string
+	ddl   string
+	soft  bool
+	full  bool
+	// noKeys leaves the schema without primary key columns, instead of using every column when keys is nil
+	noKeys bool
 	keys   []string
 	cols   [][2]string
 	raw    []string
 	expect string
+	// deleted is id:del:(at is set) for every row, for soft delete cases
+	deleted string
 }
 
 func applySchema(c applyCase) *protos.TableSchema {
@@ -31,7 +40,7 @@ func applySchema(c applyCase) *protos.TableSchema {
 		fields = append(fields, &protos.FieldDescription{Name: col[0], Type: col[1], TypeModifier: -1})
 	}
 	keys := c.keys
-	if keys == nil {
+	if keys == nil && !c.noKeys {
 		for _, col := range c.cols {
 			keys = append(keys, col[0])
 		}
@@ -42,53 +51,580 @@ func applySchema(c applyCase) *protos.TableSchema {
 	}
 }
 
+//nolint:lll // raw change fixtures read best one record per line
 var applyCases = []applyCase{
 	{
-		table: "ida",
-		ddl: "create table ida(id int generated always as identity primary key, " +
-			"n int generated always as identity (maxvalue 5 cycle) unique, v text)",
+		table: "sw", ddl: "create table sw(id int primary key, code text not null unique); insert into sw values (1,'a'),(2,'b')",
+		keys: []string{"id"}, cols: [][2]string{{"id", "int4"}, {"code", "text"}},
+		raw:    []string{`1|{"id":"1","code":"tmp"}|{}|`, `1|{"id":"2","code":"a"}|{}|`, `1|{"id":"1","code":"b"}|{}|`},
+		expect: "1:b 2:a",
+	},
+	{
+		table: "sh", ddl: "create table sh(id int primary key, pos int not null unique); insert into sh values (1,1),(2,2),(3,3)",
+		keys: []string{"id"}, cols: [][2]string{{"id", "int4"}, {"pos", "int4"}},
+		raw: []string{
+			`1|{"id":"1","pos":"-1"}|{}|`, `1|{"id":"2","pos":"-2"}|{}|`, `1|{"id":"3","pos":"-3"}|{}|`,
+			`1|{"id":"1","pos":"2"}|{}|`, `1|{"id":"2","pos":"3"}|{}|`, `1|{"id":"3","pos":"4"}|{}|`,
+		},
+		expect: "1:2 2:3 3:4",
+	},
+	{
+		table: "bk", ddl: "create table bk(id int primary key, room int, during int4range, exclude using gist (room with =, during with &&)); " +
+			"insert into bk values (1,1,'[1,2)'),(2,1,'[2,3)')",
+		keys: []string{"id"}, cols: [][2]string{{"id", "int4"}, {"room", "int4"}, {"during", "int4range"}},
+		raw: []string{
+			`1|{"id":"1","room":"1","during":"[10,11)"}|{}|`, `1|{"id":"2","room":"1","during":"[1,2)"}|{}|`,
+			`1|{"id":"1","room":"1","during":"[2,3)"}|{}|`,
+		},
+		expect: "1:1:[2,3) 2:1:[1,2)",
+	},
+	{
+		table: "pm", ddl: "create table pm(id int primary key, big text not null, s int); insert into pm values (1, 'BIG', 1), (2, 'y', 2)",
+		keys: []string{"id"}, cols: [][2]string{{"id", "int4"}, {"big", "text"}, {"s", "int4"}},
+		raw:    []string{`1|{"id":"1001","s":"5"}|{"id":"1","big":null,"s":null}|big`, `1|{"id":"2","big":"z","s":"7"}|{}|`},
+		expect: "1001:BIG:5 2:z:7",
+	},
+	{
+		table: "pk", ddl: "create table pk(id int primary key, name text unique); insert into pk values (1,'a'),(2,'b')",
+		keys: []string{"id"}, cols: [][2]string{{"id", "int4"}, {"name", "text"}},
+		raw: []string{
+			`1|{"id":"10","name":"a"}|{"id":"1","name":null}|`, `1|{"id":"1","name":"b"}|{"id":"2","name":null}|`,
+			`2|{"id":"10","name":null}|{"id":"10","name":null}|`,
+		},
+		expect: "1:b",
+	},
+	{
+		table: "np", ddl: "create table np(a int, b text, f float8); insert into np values (1,'x',1),(1,'x',1),(2,null,2),(3,'z','NaN')",
+		full: true, cols: [][2]string{{"a", "int4"}, {"b", "text"}, {"f", "float8"}},
+		raw: []string{
+			`2|{"a":"1","b":"x","f":"1"}|{"a":"1","b":"x","f":"1"}|`,
+			`1|{"a":"2","b":"y","f":"2"}|{"a":"2","b":null,"f":"2"}|`, `1|{"a":"3","b":"z","f":"-3"}|{"a":"3","b":"z","f":"NaN"}|`,
+			`0|{"a":"4","b":"w","f":"4"}|{}|`, `0|{"a":"4","b":"w","f":"4"}|{}|`,
+		},
+		expect: "1:x:1 2:y:2 3:z:-3 4:w:4 4:w:4",
+	},
+	{
+		table: "nk", ddl: "create table nk(a int, b text); alter table nk replica identity full; insert into nk values (1,'x'),(2,'y')",
+		full: true, noKeys: true, cols: [][2]string{{"a", "int4"}, {"b", "text"}},
+		raw:    []string{`2|{"a":"1","b":"x"}|{"a":"1","b":"x"}|`, `1|{"a":"2","b":"z"}|{"a":"2","b":"y"}|`, `0|{"a":"3","b":"w"}|{}|`},
+		expect: "2:z 3:w",
+	},
+	{
+		table: "nj", ddl: "create table nj(j json, p point, x xml); insert into nj values ('{\"a\": 1}', '(1,2)', '<a/>'), ('{\"a\": 1}', '(1,2)', '<a/>')",
+		full: true, cols: [][2]string{{"j", "json"}, {"p", "point"}, {"x", "xml"}},
+		raw: []string{
+			`1|{"j":"{\"a\": 2}","p":"(1,2)","x":"<a/>"}|{"j":"{\"a\": 1}","p":"(1,2)","x":"<a/>"}|`,
+			`2|{"j":"{\"a\": 1}","p":"(1,2)","x":"<a/>"}|{"j":"{\"a\": 1}","p":"(1,2)","x":"<a/>"}|`,
+		},
+		expect: `{"a": 2}:(1,2):<a/>`,
+	},
+	{
+		table: "ri", ddl: "create table ri(id int primary key, u int not null unique, v text); insert into ri values (1,10,'a'),(2,20,'
```

**File**: `flow/connectors/postgres/normalize_ordered.go` (added, +178/-0)
```diff
@@ -0,0 +1,178 @@
+package connpostgres
+
+import (
+	"fmt"
+	"slices"
+	"strings"
+
+	"github.com/PeerDB-io/peerdb/flow/connectors/utils"
+	"github.com/PeerDB-io/peerdb/flow/pkg/common"
+)
+
+// generateOrderedStatement returns a DO block that applies the batch's raw rows for dstTable one at a time,
+// in source (_peerdb_timestamp) order, like the logical replication apply worker: updates and deletes match
+// the old key (or the whole old row), and an update that finds no row upserts on its new key.
+func (n *normalizeStmtGenerator) generateOrderedStatement(dstTable string) string {
+	return doBlock("#variable_conflict use_column\n" + n.orderedBlock(dstTable))
+}
+
+// generateMergeOrReplayStatement returns a DO block that runs the table's MERGE (before Postgres 15, the UPSERT and
+// DELETE that stand in for it) and, if that hits a unique or exclusion violation, replays the batch's changes in
+// source order instead, as generateOrderedStatement does. The exception block is a savepoint the server keeps: it
+// undoes the MERGE before the replay, without a round trip to the client.
+//
+// Another unique/exclusion index can reject the MERGE's batch-final rows even though the source got there through
+// valid intermediate states (e.g. swapping two values); replaying the changes in order reaches the same final state.
+func (n *normalizeStmtGenerator) generateMergeOrReplayStatement(dstTable string) string {
+	statements := n.generateNormalizeStatements(dstTable)
+	executes := make([]string, 0, len(statements))
+	for _, sql := range statements {
+		// the statements take the batch ID as $1 and the table as $2
+		executes = append(executes, fmt.Sprintf("EXECUTE %s USING current_setting('%s')::bigint, %s::text;",
+			utils.QuoteLiteral(sql), normalizeBatchIDSetting, utils.QuoteLiteral(dstTable)))
+	}
+	return doBlock(fmt.Sprintf(`#variable_conflict use_column
+BEGIN
+%s
+EXCEPTION WHEN unique_violation OR exclusion_violation THEN
+%s;
+END`, strings.Join(executes, "\n"), n.orderedBlock(dstTable)))
+}
+
+// doBlock returns a DO statement running the PL/pgSQL code, dollar-quoted with a tag that doesn't occur in it.
+func doBlock(code string) string {
+	tag := "$_peerdb_apply$"
+	for strings.Contains(code, tag) {
+		tag = "$_" + tag[1:]
+	}
+	return "DO " + tag + code + tag
+}
+
+// orderedBlock returns the PL/pgSQL block that generateOrderedStatement runs.
+func (n *normalizeStmtGenerator) orderedBlock(dstTable string) string {
+	schema, d := n.tableSchemaMapping[dstTable], n.dst[dstTable]
+	parsed, _ := common.ParseTableIdentifier(dstTable)
+	table := parsed.String()
+	// whole: the key can't identify one row (replica identity full without a unique key on the destination,
+	// or no key at all), so match on every column of the old row and change one row at a time via ctid
+	whole := schema.IsReplicaIdentityFull && !d.isPrimaryKeyUnique || len(schema.PrimaryKeyColumns) == 0
+	// columns that are unchanged TOAST in at least one record of the batch
+	toast := map[string]bool{}
+	for _, cols := range n.unchangedToastColumnsMap[dstTable] {
+		for _, col := range strings.Split(cols, ",") {
+			toast[col] = true
+		}
+	}
+
+	// sel is the loop's SELECT list. Each raw row becomes record r with fields named by column index i,
+	// so any column name works: t = record type, n<i> = new value, o<i> = old value (key columns, or all
+	// columns when whole), p<i> = whether an unchanged-TOAST candidate column is present in _peerdb_data.
+	sel := []string{"x._peerdb_record_type AS t"}
+	var newDefs, oldDefs, cols, vals, sets, image, partial, keyNull []string
+	var keyCols []int
+	quoted := make([]string, len(schema.Columns))
+	// field adds column i from the n (new) or o (old) jsonb_to_record to sel, and returns its record
+	// definition and its qualified loop variable. json/jsonb are stored stringified, so unwrap them.
+	field := func(prefix string, i int) (string, string) {
+		col := schema.Columns[i]
+		typ, v := n.columnTypeToPg(schema, col), fmt.Sprintf("_peerdb_apply.r.%s%d", prefix, i)
+		if col.Type == "json" || col.Type == "jsonb" {
+			sel = append(sel, fmt.Sprintf("(%s.%s #>> '{}')::%s AS %s%d", prefix, quoted[i], col.Type, prefix, i))
+			return quoted[i] + " jsonb", v
+		}
+		sel = append(sel, fmt.Sprintf("%s.%s AS %s%d", prefix, quoted[i], prefix, i))
+		return quoted[i] + " " + typ, v
+	}
+	for i, col := range schema.Columns {
+		q := common.QuoteIdentifier(col.Name)
+		quoted[i] = q
+		def, v := field("n", i)
+		newDefs, cols, vals = append(newDefs, def), append(cols, q), append(vals, v)
+		partial = append(partial, fmt.Sprintf("(%s IS NULL OR x.%s::text = %s::text)", v, q, v))
+		if toast[col.Name] {
+			// an unchanged TOAST value is absent from _peerdb_data: keep the destination's value on update
+			sel = append(sel, fmt.Sprintf("x._peerdb_data ? %s AS p%d", utils.QuoteLiteral(col.Name), i))
+			v = fmt.Sprintf("CASE WHEN _peerdb_apply.r.p%d THEN %s ELSE dst.%s END", i, v, q)
+		}
+		if !n.isAlwaysIdentit
```

**File**: `flow/connectors/postgres/normalize_ordered_test.go` (added, +175/-0)
```diff
@@ -0,0 +1,175 @@
+package connpostgres
+
+import (
+	"flag"
+	"os"
+	"path/filepath"
+	"strings"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/PeerDB-io/peerdb/flow/generated/protos"
+)
+
+var updateGolden = flag.Bool("update", false, "rewrite the golden files in testdata/ordered")
+
+// The DO blocks in testdata/ordered/*.sql are the reviewable form of generateOrderedStatement:
+// read those to see what a given table shape replays. Regenerate after changing the generator with
+//
+//	go test ./connectors/postgres/ -run TestGenerateOrderedStatement -update
+func TestGenerateOrderedStatement(t *testing.T) {
+	col := func(name, typ string) *protos.FieldDescription {
+		return &protos.FieldDescription{Name: name, Type: typ, TypeModifier: -1}
+	}
+	cases := []struct {
+		name    string
+		schema  *protos.TableSchema
+		toast   []string
+		dst     destinationTableIndexInfo
+		cols    *protos.PeerDBColumns
+		alwaysI []string
+	}{
+		{
+			// keyed replay: match the old key, keep unchanged TOAST, upsert on the new key
+			name: "keyed_unchanged_toast",
+			schema: &protos.TableSchema{
+				PrimaryKeyColumns: []string{"id"},
+				Columns:           []*protos.FieldDescription{col("id", "int4"), col("c", "int4"), col("big", "text")},
+			},
+			toast: []string{"", "big"},
+			dst:   destinationTableIndexInfo{isPrimaryKeyUnique: true},
+		},
+		{
+			// whole-row replay: replica identity full without a unique key on the destination
+			name: "whole_row_replica_identity_full",
+			schema: &protos.TableSchema{
+				PrimaryKeyColumns:     []string{"id"},
+				IsReplicaIdentityFull: true,
+				Columns:               []*protos.FieldDescription{col("id", "int4"), col("v", "text"), col("j", "jsonb")},
+			},
+		},
+		{
+			// soft delete and synced-at columns, with an ALWAYS identity key that is never updated
+			name: "soft_delete_always_identity",
+			schema: &protos.TableSchema{
+				PrimaryKeyColumns: []string{"id"},
+				Columns:           []*protos.FieldDescription{col("id", "int8"), col("v", "text")},
+			},
+			dst:     destinationTableIndexInfo{isPrimaryKeyUnique: true},
+			cols:    &protos.PeerDBColumns{SoftDeleteColName: "_PEERDB_IS_DELETED", SyncedAtColName: "_PEERDB_SYNCED_AT"},
+			alwaysI: []string{"id"},
+		},
+		{
+			// every column is ALWAYS identity: an update has nothing to set, so it only probes for the row
+			name: "only_always_identity",
+			schema: &protos.TableSchema{
+				PrimaryKeyColumns: []string{"id"},
+				Columns:           []*protos.FieldDescription{col("id", "int8")},
+			},
+			dst:     destinationTableIndexInfo{isPrimaryKeyUnique: true},
+			alwaysI: []string{"id"},
+		},
+	}
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			const table = "public.t"
+			tc.schema.TableIdentifier, tc.schema.System = table, protos.TypeSystem_PG
+			if tc.cols == nil {
+				tc.cols = &protos.PeerDBColumns{}
+			}
+			gen := normalizeStmtGenerator{
+				rawTableName:             "_peerdb_raw_mirror",
+				metadataSchema:           "_peerdb_internal",
+				peerdbCols:               tc.cols,
+				tableSchemaMapping:       map[string]*protos.TableSchema{table: tc.schema},
+				unchangedToastColumnsMap: map[string][]string{table: tc.toast},
+				alwaysIdentityColumns:    map[string][]string{table: tc.alwaysI},
+				dst:                      map[string]destinationTableIndexInfo{table: tc.dst},
+			}
+			stmt := gen.generateOrderedStatement(table)
+			got := formatOrderedStatement(stmt)
+			require.Equal(t, strings.Join(strings.Fields(stmt), " "), strings.Join(strings.Fields(got), " "),
+				"formatting must only change whitespace")
+
+			path := filepath.Join("testdata", "ordered", tc.name+".sql")
+			if *updateGolden {
+				require.NoError(t, os.MkdirAll(filepath.Dir(path), 0o755))
+				require.NoError(t, os.WriteFile(path, []byte(got), 0o600))
+			}
+			want, err := os.ReadFile(path)
+			require.NoError(t, err, "run with -update to create the golden file")
+			require.Equal(t, string(want), got)
+		})
+	}
+}
+
+// formatOrderedStatement puts each statement of the loop body on its own line and indents IF/ELSE/END IF,
+// changing only whitespace. The IF conditions in the body never contain THEN, so the first THEN ends one.
+func formatOrderedStatement(stmt string) string {
+	head, body, ok := strings.Cut(stmt, "\nLOOP ")
+	if !ok {
+		return stmt
+	}
+	body, tail, _ := strings.Cut(body, " END LOOP;")
+	var b strings.Builder
+	b.WriteString(head + "\nLOOP\n")
+	depth := 1
+	line := func(s string) { b.WriteString(strings.Repeat("  ", depth) + s + "\n") }
+	for _, seg := range strings.SplitAfter(body, "; ") {
+		seg = strings.TrimSpace(seg)
+		for seg != "" {
+			switch {
+			case seg == "END IF;":
+				depth--
+				line(seg)
+				seg = ""
+			case strings.HasPrefix(seg, "ELSE "):
+				depth--
+				line("ELSE")
+				depth++
+				seg = seg[len("ELSE "):]
+			case strings.HasPrefix(seg, "IF "):
+				cond, rest, _ := strings.Cut(seg, " THEN ")
+				line(cond + " THEN")
```

**File**: `flow/connectors/postgres/normalize_roundtrip_test.go` (added, +280/-0)
```diff
@@ -0,0 +1,280 @@
+//go:build tilt
+
+package connpostgres
+
+import (
+	"context"
+	"fmt"
+	"net"
+	"strings"
+	"sync"
+	"testing"
+
+	"github.com/jackc/pgx/v5"
+	"github.com/jackc/pgx/v5/pgconn"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+
+	"github.com/PeerDB-io/peerdb/flow/generated/protos"
+	"github.com/PeerDB-io/peerdb/flow/internal"
+	"github.com/PeerDB-io/peerdb/flow/model"
+	"github.com/PeerDB-io/peerdb/flow/pkg/common"
+)
+
+// roundTripCounter counts client->server round trips on a connection: a round trip starts with the
+// first write after having read from the server (or the first write once counting starts).
+// It also records the SQL pgx sends while counting, to explain the count.
+type roundTripCounter struct {
+	stmts    []string
+	mu       sync.Mutex
+	trips    int
+	counting bool
+	read     bool
+}
+
+func (r *roundTripCounter) start() {
+	r.mu.Lock()
+	defer r.mu.Unlock()
+	r.counting, r.read, r.trips, r.stmts = true, true, 0, nil
+}
+
+func (r *roundTripCounter) stop() (int, []string) {
+	r.mu.Lock()
+	defer r.mu.Unlock()
+	r.counting = false
+	return r.trips, r.stmts
+}
+
+func (r *roundTripCounter) record(kind string, sql string) {
+	r.mu.Lock()
+	defer r.mu.Unlock()
+	if r.counting {
+		sql = strings.Join(strings.Fields(sql), " ")
+		if len(sql) > 90 {
+			sql = sql[:90] + "..."
+		}
+		r.stmts = append(r.stmts, fmt.Sprintf("[rt %d] %s: %s", r.trips, kind, sql))
+	}
+}
+
+func (r *roundTripCounter) TraceQueryStart(ctx context.Context, _ *pgx.Conn, data pgx.TraceQueryStartData) context.Context {
+	r.record("query", data.SQL)
+	return ctx
+}
+
+func (r *roundTripCounter) TraceQueryEnd(context.Context, *pgx.Conn, pgx.TraceQueryEndData) {}
+
+func (r *roundTripCounter) TraceBatchStart(ctx context.Context, _ *pgx.Conn, data pgx.TraceBatchStartData) context.Context {
+	r.record("batch", fmt.Sprintf("%d queries", data.Batch.Len()))
+	return ctx
+}
+
+func (r *roundTripCounter) TraceBatchQuery(_ context.Context, _ *pgx.Conn, data pgx.TraceBatchQueryData) {
+	r.record("  batch query", data.SQL)
+}
+
+func (r *roundTripCounter) TraceBatchEnd(context.Context, *pgx.Conn, pgx.TraceBatchEndData) {}
+
+func (r *roundTripCounter) TracePrepareStart(ctx context.Context, _ *pgx.Conn, data pgx.TracePrepareStartData) context.Context {
+	r.record("prepare", data.SQL)
+	return ctx
+}
+
+func (r *roundTripCounter) TracePrepareEnd(context.Context, *pgx.Conn, pgx.TracePrepareEndData) {}
+
+type roundTripConn struct {
+	net.Conn
+	counter *roundTripCounter
+}
+
+func (c roundTripConn) Read(b []byte) (int, error) {
+	n, err := c.Conn.Read(b)
+	if n > 0 {
+		c.counter.mu.Lock()
+		c.counter.read = true
+		c.counter.mu.Unlock()
+	}
+	return n, err
+}
+
+func (c roundTripConn) Write(b []byte) (int, error) {
+	c.counter.mu.Lock()
+	if c.counter.read {
+		c.counter.read = false
+		if c.counter.counting {
+			c.counter.trips++
+		}
+	}
+	c.counter.mu.Unlock()
+	return c.Conn.Write(b)
+}
+
+// swapInCountingConn replaces c.conn with a connection built from the same config
+// (so RuntimeParams like timezone and standard_conforming_strings are kept) whose net.Conn counts round trips.
+func swapInCountingConn(ctx context.Context, t *testing.T, c *PostgresConnector) *roundTripCounter {
+	t.Helper()
+	counter := &roundTripCounter{}
+	cfg := c.conn.Config().Copy()
+	afterNetConnect := cfg.AfterNetConnect
+	cfg.AfterNetConnect = func(ctx context.Context, cfg *pgconn.Config, conn net.Conn) (net.Conn, error) {
+		if afterNetConnect != nil {
+			var err error
+			if conn, err = afterNetConnect(ctx, cfg, conn); err != nil {
+				return nil, err
+			}
+		}
+		return roundTripConn{Conn: conn, counter: counter}, nil
+	}
+	cfg.Tracer = counter
+	conn, err := NewPostgresConnFromConfig(ctx, cfg, c.Config.TlsHost, c.rdsAuth, c.cloudSQLDialer, c.ssh)
+	require.NoError(t, err)
+	setIdleSessionTimeout(ctx, conn, c.logger)
+	require.NoError(t, c.conn.Close(ctx))
+	c.conn = conn
+	return counter
+}
+
+// roundTripKind is one kind of destination table, each taking a different normalize path.
+// ddl has %[1]s for the table name; raw/expect are per batch (1 then 2), in the applyCase raw format.
+type roundTripKind struct {
+	ddl    string
+	keys   []string
+	cols   [][2]string
+	raw    [2][]string
+	expect [2]string
+	full   bool
+}
+
+var roundTripKinds = []roundTripKind{
+	{ // plain primary key: MERGE
+		ddl:  "create table %[1]s(id int primary key, v text); insert into %[1]s values (1,'a'),(2,'b')",
+		keys: []string{"id"}, cols: [][2]string{{"id", "int4"}, {"v", "text"}},
+		raw: [2][]string{
+			{`1|{"id":"1","v":"x"}|{}|`, `0|{"id":"3","v":"c"}|{}|`, `2|{"id":"2","v":null}|{"id":"2","v":null}|`},
+			{`1|{"id":"1","v":"y"}|{}|`, `2|{"id":"3","v":null}|{"id":"3","v":null}|`},
+		},
+		expect: [2]string{"1:x 3:c", "1:y"},
+	},
+	{ // secondary unique index: MERGE under a savepoint, swapping values conflicts and falls back to ordered replay
+		ddl:  "create table %[1]s(id int primary key, code text 
```

**File**: `flow/connectors/postgres/normalize_stmt_generator.go` (modified, +2/-0)
```diff
@@ -29,6 +29,8 @@ type normalizeStmtGenerator struct {
 	// destination table -> GENERATED ALWAYS AS IDENTITY columns, which need
 	// OVERRIDING SYSTEM VALUE on insert and can't be updated to a non-default value
 	alwaysIdentityColumns map[string][]string
+	// destination table catalog info, read per batch
+	dst map[string]destinationTableIndexInfo
 	// Postgres metadata schema
 	metadataSchema string
 	// Postgres version 15 introduced MERGE, fallback statements before that
```

**File**: `flow/connectors/postgres/postgres_destination.go` (modified, +1/-51)
```diff
@@ -316,12 +316,7 @@ func (c *PostgresConnector) NormalizeRecords(
 		}
 		normalizeStmtGen.unchangedToastColumnsMap = unchangedToastColumnsMap
 
-		destinationTableNames, err := c.getDistinctTableNamesInBatch(
-			ctx, req.FlowJobName, batchID, req.TableNameSchemaMapping)
-		if err != nil {
-			return model.NormalizeResponse{}, err
-		}
-		rowsAffected, err := c.normalizeBatch(ctx, batchID, req, destinationTableNames, &normalizeStmtGen)
+		rowsAffected, err := c.normalizeBatch(ctx, batchID, req, &normalizeStmtGen)
 		if err != nil {
 			return model.NormalizeResponse{}, err
 		}
@@ -412,51 +407,6 @@ func (c *PostgresConnector) getAlwaysIdentityColumns(ctx context.Context, tables
 	return result, nil
 }
 
-func (c *PostgresConnector) normalizeBatch(
-	ctx context.Context,
-	batchID int64,
-	req *model.NormalizeRecordsRequest,
-	destinationTableNames []string,
-	normalizeStmtGen *normalizeStmtGenerator,
-) (int, error) {
-	tx, err := c.conn.Begin(ctx)
-	if err != nil {
-		return 0, fmt.Errorf("error starting transaction for normalizing records: %w", err)
-	}
-	defer shared.RollbackTx(tx, c.logger)
-
-	for _, tableName := range destinationTableNames {
-		if schema, ok := normalizeStmtGen.tableSchemaMapping[tableName]; ok && schema.System == protos.TypeSystem_PG {
-			if _, err := tx.Exec(ctx, setSessionReplicaRoleSQL); err != nil {
-				return 0, fmt.Errorf("failed to set session_replication_role to replica: %w", err)
-			}
-			break
-		}
-	}
-
-	totalRowsAffected := 0
-	for _, table := range destinationTableNames {
-		rows, err := c.normalizeTable(ctx, tx, batchID, table, normalizeStmtGen)
-		if err != nil {
-			c.logger.Error("error executing normalize statement",
-				slog.Int64("batchID", batchID), slog.String("destinationTableName", table), slog.Any("error", err))
-			return 0, fmt.Errorf("error executing normalize statement for table %s: %w", table, err)
-		}
-		totalRowsAffected += rows
-	}
-
-	if _, err := tx.Exec(ctx, fmt.Sprintf(updateMetadataForNormalizeRecordsSQL, c.metadataSchema, mirrorJobsTableIdentifier),
-		batchID, req.FlowJobName); err != nil {
-		return 0, fmt.Errorf("failed to update metadata for NormalizeTables: %w", err)
-	}
-
-	if err := tx.Commit(ctx); err != nil {
-		return 0, fmt.Errorf("failed to commit normalize transaction: %w", err)
-	}
-
-	return totalRowsAffected, nil
-}
-
 // CreateRawTable creates a raw table, implementing the Connector interface.
 func (c *PostgresConnector) CreateRawTable(ctx context.Context, req *protos.CreateRawTableInput) (*protos.CreateRawTableOutput, error) {
 	rawTableIdentifier := getRawTableIdentifier(req.FlowJobName)
```

---

### Incident Patch 2: `6fcb2784` (2026-11-28)
**Commit Message**: Run each table's normalize statements on their own (#5073)

All MERGE statements of a batch were queued in one `pgx.Batch`. pgx
prepares every statement before executing any, so a prepare-time error
in one table was reported against the first table:
  ```
error executing normalize statement for table public.a1: error
preprocessing batch (prepare):
  ERROR: column "v" of relation "a3" does not exist (SQLSTATE 42703)
  ```
Each table's statements now run on their own, so errors are attributed
to the right table.

---------

Co-authored-by: Kaushik Iska <[REDACTED_EMAIL]>
Co-authored-by: Copilot <[REDACTED_EMAIL]>

**File**: `.github/CODEOWNERS` (modified, +4/-3)
```diff
@@ -39,7 +39,9 @@ flow/e2e/snowflake*.go                                  @PeerDB-io/eng
 # PG destination
 flow/connectors/postgres/postgres_destination.go        @PeerDB-io/ch-postgres
 flow/connectors/postgres/qrep_destination.go            @PeerDB-io/ch-postgres
-flow/connectors/postgres/normalize_stmt_generator.go    @PeerDB-io/ch-postgres
+flow/connectors/postgres/normalize_*.go                 @PeerDB-io/ch-postgres
+flow/connectors/postgres/identity_columns_test.go       @PeerDB-io/ch-postgres
+flow/connectors/postgres/testdata/ordered/              @PeerDB-io/ch-postgres
 flow/connectors/postgres/pgdump_schema.go               @PeerDB-io/ch-postgres
 flow/connectors/postgres/pgdump_schema_test.go          @PeerDB-io/ch-postgres
 flow/connectors/postgres/sink_pg.go                     @PeerDB-io/ch-postgres
@@ -49,5 +51,4 @@ flow/pkg/postgres/dest_validation.go                    @PeerDB-io/ch-postgres
 flow/cmd/reset_sequences.go                             @PeerDB-io/ch-postgres
 flow/cmd/row_counts.go                                  @PeerDB-io/ch-postgres
 
-flow/e2e/pg_schema_dump_test.go                         @PeerDB-io/ch-postgres
-flow/e2e/postgres*.go                                   @PeerDB-io/ch-postgres
+flow/e2e/postgres_postgres/                             @PeerDB-io/ch-postgres
```

**File**: `flow/connectors/postgres/normalize_apply.go` (added, +21/-0)
```diff
@@ -0,0 +1,21 @@
+package connpostgres
+
+import (
+	"context"
+
+	"github.com/jackc/pgx/v5"
+)
+
+func (c *PostgresConnector) normalizeTable(
+	ctx context.Context, tx pgx.Tx, batchID int64, table string, gen *normalizeStmtGenerator,
+) (int, error) {
+	rows := 0
+	for _, stmt := range gen.generateNormalizeStatements(table) {
+		ct, err := tx.Exec(ctx, stmt, batchID, table)
+		if err != nil {
+			return 0, err
+		}
+		rows += int(ct.RowsAffected())
+	}
+	return rows, nil
+}
```

**File**: `flow/connectors/postgres/normalize_apply_test.go` (added, +94/-0)
```diff
@@ -0,0 +1,94 @@
+//go:build tilt
+
+package connpostgres
+
+import (
+	"fmt"
+	"strings"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/PeerDB-io/peerdb/flow/generated/protos"
+	"github.com/PeerDB-io/peerdb/flow/internal"
+	"github.com/PeerDB-io/peerdb/flow/model"
+	"github.com/PeerDB-io/peerdb/flow/pkg/common"
+)
+
+type applyCase struct {
+	table  string
+	ddl    string
+	full   bool
+	keys   []string
+	cols   [][2]string
+	raw    []string
+	expect string
+}
+
+func applySchema(c applyCase) *protos.TableSchema {
+	fields := make([]*protos.FieldDescription, 0, len(c.cols))
+	for _, col := range c.cols {
+		fields = append(fields, &protos.FieldDescription{Name: col[0], Type: col[1], TypeModifier: -1})
+	}
+	keys := c.keys
+	if keys == nil {
+		for _, col := range c.cols {
+			keys = append(keys, col[0])
+		}
+	}
+	return &protos.TableSchema{
+		TableIdentifier: c.table, PrimaryKeyColumns: keys, IsReplicaIdentityFull: c.full,
+		Columns: fields, System: protos.TypeSystem_PG,
+	}
+}
+
+var applyCases = []applyCase{
+	{
+		table: "ida",
+		ddl: "create table ida(id int generated always as identity primary key, " +
+			"n int generated always as identity (maxvalue 5 cycle) unique, v text)",
+		keys: []string{"id"}, cols: [][2]string{{"id", "int4"}, {"n", "int4"}, {"v", "text"}},
+		raw:    []string{`0|{"id":"1000","n":"3","v":"x"}|{}|`, `1|{"id":"1000","n":"3","v":"y"}|{}|`},
+		expect: "1000:3:y",
+	},
+}
+
+func TestNormalizeRecords(t *testing.T) {
+	ctx := t.Context()
+	c, err := NewPostgresConnector(ctx, nil, internal.GetCatalogPostgresConfigFromEnv(ctx))
+	require.NoError(t, err)
+	defer c.Close()
+	require.NoError(t, c.SetupMetadataTables(ctx))
+	for _, ac := range applyCases {
+		t.Run(ac.table, func(t *testing.T) {
+			job := "apply_" + strings.ToLower(common.RandomString(8))
+			name := job + "." + ac.table
+			_, err := c.CreateRawTable(ctx, &protos.CreateRawTableInput{FlowJobName: job})
+			require.NoError(t, err)
+			_, err = c.conn.Exec(ctx, fmt.Sprintf("insert into %s.%s values ($1, 0, 1, 0)", c.metadataSchema, mirrorJobsTableIdentifier), job)
+			require.NoError(t, err)
+			_, err = c.conn.Exec(ctx, fmt.Sprintf("create schema %s; set search_path = %s, public; %s", job, job, ac.ddl))
+			require.NoError(t, err)
+			for i, r := range ac.raw {
+				f := strings.SplitN(r, "|", 4)
+				_, err := c.conn.Exec(ctx, fmt.Sprintf(`insert into %s.%s values (gen_random_uuid(), $1, $2, $3, $4::text::int, $5, 1, $6)`,
+					c.metadataSchema, getRawTableIdentifier(job)), i+1, name, f[1], f[0], f[2], f[3])
+				require.NoError(t, err)
+			}
+			_, err = c.NormalizeRecords(ctx, &model.NormalizeRecordsRequest{
+				FlowJobName: job, SyncBatchID: 1,
+				TableNameSchemaMapping: map[string]*protos.TableSchema{name: applySchema(ac)},
+			})
+			require.NoError(t, err)
+			cols := make([]string, 0, len(ac.cols))
+			for _, col := range ac.cols {
+				cols = append(cols, fmt.Sprintf("coalesce(%s::text, '')", col[0]))
+			}
+			row := strings.Join(cols, "||':'||")
+			var got string
+			require.NoError(t, c.conn.QueryRow(ctx, fmt.Sprintf("select coalesce(string_agg(%s, ' ' order by %s), '') from %s",
+				row, row, name)).Scan(&got))
+			require.Equal(t, ac.expect, got)
+		})
+	}
+}
```

**File**: `flow/connectors/postgres/postgres_destination.go` (modified, +7/-36)
```diff
@@ -412,11 +412,6 @@ func (c *PostgresConnector) getAlwaysIdentityColumns(ctx context.Context, tables
 	return result, nil
 }
 
-type batchEntry struct {
-	tableName string
-	statement string
-}
-
 func (c *PostgresConnector) normalizeBatch(
 	ctx context.Context,
 	batchID int64,
@@ -439,46 +434,22 @@ func (c *PostgresConnector) normalizeBatch(
 		}
 	}
 
-	batch := &pgx.Batch{}
-	var entries []batchEntry
-	for _, destinationTableName := range destinationTableNames {
-		normalizeStatements := normalizeStmtGen.generateNormalizeStatements(destinationTableName)
-		for _, stmt := range normalizeStatements {
-			batch.Queue(stmt, batchID, destinationTableName)
-			entries = append(entries, batchEntry{tableName: destinationTableName, statement: stmt})
-		}
-	}
-	batch.Queue(
-		fmt.Sprintf(updateMetadataForNormalizeRecordsSQL, c.metadataSchema, mirrorJobsTableIdentifier),
-		batchID, req.FlowJobName,
-	)
-
-	results := tx.SendBatch(ctx, batch)
-	defer results.Close()
-
 	totalRowsAffected := 0
-	for _, entry := range entries {
-		ct, err := results.Exec()
+	for _, table := range destinationTableNames {
+		rows, err := c.normalizeTable(ctx, tx, batchID, table, normalizeStmtGen)
 		if err != nil {
 			c.logger.Error("error executing normalize statement",
-				slog.String("statement", entry.statement),
-				slog.Int64("batchID", batchID),
-				slog.String("destinationTableName", entry.tableName),
-				slog.Any("error", err),
-			)
-			return 0, fmt.Errorf("error executing normalize statement for table %s: %w", entry.tableName, err)
+				slog.Int64("batchID", batchID), slog.String("destinationTableName", table), slog.Any("error", err))
+			return 0, fmt.Errorf("error executing normalize statement for table %s: %w", table, err)
 		}
-		totalRowsAffected += int(ct.RowsAffected())
+		totalRowsAffected += rows
 	}
 
-	if _, err := results.Exec(); err != nil {
+	if _, err := tx.Exec(ctx, fmt.Sprintf(updateMetadataForNormalizeRecordsSQL, c.metadataSchema, mirrorJobsTableIdentifier),
+		batchID, req.FlowJobName); err != nil {
 		return 0, fmt.Errorf("failed to update metadata for NormalizeTables: %w", err)
 	}
 
-	if err := results.Close(); err != nil {
-		return 0, fmt.Errorf("failed to close batch results: %w", err)
-	}
-
 	if err := tx.Commit(ctx); err != nil {
 		return 0, fmt.Errorf("failed to commit normalize transaction: %w", err)
 	}
```

#### Recent Merged Pull Requests:
- **PR #5137** (closed): Tag source connection failures in slot and stat info APIs (@gheorghepucea)
- **PR #5136** (2026-11-27): fix(delete-tables): Prevent RemoveTableEntriesFromRawTable  from haging due connection inactivity (@pfcoperez)
- **PR #5135** (closed): fix(delete-tables): RemoveTableEntriesFromRawTable now starts a ticket pinging CH each minute to prevent silent connection drops in long query executions (@pfcoperez)
- **PR #5134** (2026-11-27): Allow the Tilt environment to use an external Temporal (@jkaflik)
- **PR #5130** (2026-11-27): Classify TLS record version mismatch as recoverable (@gheorghepucea)
- **PR #5128** (closed): Classify Postgres 'logical decoding requires wal_level' slot error (@dtunikov)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
