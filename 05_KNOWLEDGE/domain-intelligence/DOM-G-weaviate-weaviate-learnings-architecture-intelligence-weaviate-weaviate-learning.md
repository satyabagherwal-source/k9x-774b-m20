# Domain G — Architecture Intelligence: Architecture Intelligence: weaviate-weaviate-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "weaviate-weaviate-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T07:45:30.562Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-weaviate-weaviate-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [weaviate-weaviate-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T07:45:30.562Z`  
> **Learning ID**: `LEARN-EVO-weaviate-weaviate-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from weaviate-weaviate-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/weaviate-weaviate-learnings.md`  
> **Source**: github ([https://github.com/weaviate/weaviate](https://github.com/weaviate/weaviate))  
> **Source Version**: `8220b05c`  
> **License**: NOASSERTION  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T07:45:24.935Z  
> **Learning ID**: `learn-github-weaviate-weaviate`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): weaviate/weaviate

> **Canonical Artifact**: `07_PROJECT_LEARNING/weaviate-weaviate-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/weaviate/weaviate](https://github.com/weaviate/weaviate))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-02T07:45:24.929Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `weaviate/weaviate`
- **Description**: Weaviate is an open-source vector database that stores both objects and vectors, allowing for the combination of vector search with structured filtering with the fault tolerance and scalability of a cloud-native database​.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: pyproject.toml, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 16976 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: pyproject.toml, go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `adapters/handlers/graphql/utils/helper_objects.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

// Package utils provides utility methods and classes to support the graphql endpoint for Weaviate
package utils

import (
	"errors"

	"github.com/tailor-platform/graphql"
)

// GraphQLNetworkFieldContents contains all objects regarding GraphQL fields
type GraphQLNetworkFieldContents struct {
	NetworkGetObject        *graphql.Object // Object containing all fields for GraphQL Network Get schema generation
	NetworkMetaObject       *graphql.Object // Object containing all fields for GraphQL Network Meta schema generation
	NetworkFetchObject      *graphql.Object // Object containing all fields for GraphQL Network Fetch schema generation
	NetworkIntrospectObject *graphql.Object // Object containing all fields for GraphQL Network Introspect schema generation
	NetworkAggregateObject  *graphql.Object // Object containing all fields for GraphQL Network Aggregate schema generation
}

// FilterContainer contains all objects regarding GraphQL filters. Some filter elements are declared as global variables in the prototype, this struct achieves the same goal.
type FilterContainer struct {
	WhereOperatorEnum                           *graphql.Enum                   // Object containing all fields for the Where filter
	Operands                                    *graphql.InputObject            // Object containing all Operands
	LocalFilterOptions                          map[string]*graphql.InputObject // Object containing all fields for Local filters
	NetworkFilterOptions                        map[string]*graphql.InputObject // Object containing all fields for Network filters
	FetchThingsActionsWhereFilterArgConf        *graphql.ArgumentConfig         // Object containing the Where filter fields for Fetch Objects
	IntrospectThingsActionsWhereFilterArgConf   *graphql.ArgumentConfig         // Object containing the Where filter fields for Introspect Objects
	WeaviateNetworkWhereKeywordsInpObj          *graphql.InputObject            // Object containing a global filter element
	WeaviateNetworkIntrospectPropertiesObjField *graphql.Field                  // Object containing a global filter element
}

var ErrEmptySchema = errors.New("there are no classes defined yet")

```

### Core Architecture Module: `adapters/handlers/grpc/v1/batch/queues.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

package batch

import (
	"context"
	"errors"
	"fmt"
	"math"
	"sync"
	"time"

	pb "github.com/weaviate/weaviate/grpc/generated/protocol/v1"
)

var errReportingQueueClosed = errors.New("reporting queue closed")

const OOM_WAIT_TIME = 300

func newBatchAcksMessage(uuids, beacons []string) *pb.BatchStreamReply {
	return &pb.BatchStreamReply{
		Message: &pb.BatchStreamReply_Acks_{
			Acks: &pb.BatchStreamReply_Acks{
				Uuids:   uuids,
				Beacons: beacons,
			},
		},
	}
}

func newBatchResultsMessage(successes []*pb.BatchStreamReply_Results_Success, errors []*pb.BatchStreamReply_Results_Error) *pb.BatchStreamReply {
	return &pb.BatchStreamReply{
		Message: &pb.BatchStreamReply_Results_{
			Results: &pb.BatchStreamReply_Results{
				Errors:    errors,
				Successes: successes,
			},
		},
	}
}

// newBatchResultsErrorMessage reports one error per uuid and per beacon.
func newBatchResultsErrorMessage(uuids, beacons []string, msg string) *pb.BatchStreamReply {
	errs := make([]*pb.BatchStreamReply_Results_Error, 0, len(uuids)+len(beacons))
	for _, uuid := range uuids {
		errs = append(errs, &pb.BatchStreamReply_Results_Error{
			Error:  msg,
			Detail: &pb.BatchStreamReply_Results_Error_Uuid{Uuid: uuid},
		})
	}
	for _, beacon := range beacons {
		errs = append(errs, &pb.BatchStreamReply_Results_Error{
			Error:  msg,
			Detail: &pb.BatchStreamReply_Results_Error_Beacon{Beacon: beacon},
		})
	}
	return newBatchResultsMessage(nil, errs)
}

func newBatchShuttingDownMessage() *pb.BatchStreamReply {
	return &pb.BatchStreamReply{
		Message: &pb.BatchStreamReply_ShuttingDown_{
			ShuttingDown: &pb.BatchStreamReply_ShuttingDown{},
		},
	}
}

func newBatchStartedMessage() *pb.BatchStreamReply {
	return &pb.BatchStreamReply{
		Message: &pb.BatchStreamReply_Started_{
			Started: &pb.BatchStreamReply_Started{},
		},
	}
}

func newBatchOutOfMemoryMessage(uuids, beacons []string) *pb.BatchStreamReply {
	return &pb.BatchStreamReply{
		Message: &pb.BatchStreamReply_OutOfMemory_{
			OutOfMemory: &pb.BatchStreamReply_OutOfMemory{
				Uuids:    uuids,
				Beacons:  beacons,
				WaitTime: OOM_WAIT_TIME,
			},
		},
	}
}

func newBatchBackoffMessage(batchSize int) *pb.BatchStreamReply {
	return &pb.BatchStreamReply{
		Message: &pb.BatchStreamReply_Backoff_{
			Backoff: &pb.BatchStreamReply_Backoff{
				BatchSize: int32(batchSize),
			},
		},
	}
}

type report struct {
	Errors    []*pb.BatchStreamReply_Results_Error
	Successes []*pb.BatchStreamReply_Results_Success
	Stats     *workerStats
}

type (
	processingQueue chan *processRequest
	reportingQueue  chan *report
)

// NewProcessingQueue creates a channel for batch writing.
func NewProcessingQueue() processingQueue {
	return make(processingQueue)
}

func NewReportingQueues() *reportingQueues {
	return &reportingQueues{}
}

// reportingQueues is a registry of per-stream reporting channels. Each stream owns its
// own lifecycle synchronization via streamQueue, so a slow consumer on one stream does
// not block operations on any other.
type reportingQueues struct {
	queues sync.Map // map[string]*streamQueue
}

// streamQueue is a per-stream reporting channel with done-channel + sends-WG semantics
// so that close can signal in-flight senders to abort, wait for them to release, and
// then close the underlying channel — without holding any cross-stream lock.
type streamQueue struct {
	ch        reportingQueue
	done      chan struct{}
	sendsWg   sync.WaitGroup
	mu        sync.Mutex
	closed    bool
	closeOnce sync.Once
}

func newStreamQueue() *streamQueue {
	return &streamQueue{
		ch:   make(reportingQueue),
		done: make(chan struct{}),
	}
}

func (sq *streamQueue) send(streamCtx context.Context, r *report) error {
	sq.mu.Lock()
	if sq.closed {
		sq.mu.Unlock()
		return errReportingQueueClosed
	}
	sq.sendsWg.Add(1)
	sq.mu.Unlock()
	defer sq.sendsWg.Done()

	select {
	case sq.ch <- r:
		return nil
	case <-sq.done:
		return errReportingQueueClosed
	case <-streamCtx.Done():
		return streamCtx.Err()
	}
}

func (sq *streamQueue) close() {
	sq.closeOnce.Do(func() {
		sq.mu.Lock()
		sq.closed = true
		sq.mu.Unlock()
		close(sq.done)
		sq.sendsWg.Wait()
		close(sq.ch)
	})
}

// Get returns the read end of the reporting channel for streamId.
func (r *reportingQueues) Get(streamId string) (reportingQueue, bool) {
	v, ok := r.queues.Load(streamId)
	if !ok {
		return nil, false
	}
	return v.(*streamQueue).ch, true
}

func (r *reportingQueues) close(streamId string) {
	if v, ok := r.queues.Load(streamId); ok {
		v.(*streamQueue).close()
	}
}

func (r *reportingQueues) delete(streamId string) {
	r.queues.Delete(streamId)
}

func (r *reportingQueues) send(streamCtx context.Context, streamId string, successes []*pb.BatchStreamReply_Results_Success, errs []*pb.BatchStreamReply_Results_Error, stats *workerStats) error {
	v, ok := r.queues.Load(streamId)
	if !ok {
		return fmt.Errorf("reporting queue not found for stream ID: %s", streamId)
	}
	return v.(*streamQueue).send(streamCtx, &report{Successes: successes, Errors: errs, Stats: stats})
}

// Make initializes a reporting queue for the given stream ID if it does not already exist.
func (r *reportingQueues) Make(streamId string) {
	r.queues.LoadOrStore(streamId, newStreamQueue())
}

type workerStats struct {
	processingTime time.Duration
}

func newWorkersStats(processingTime time.Duration) *workerStats {
	return &workerStats{
		processingTime: processingTime,
	}
}

type stats struct {
	lock              sync.RWMutex
	processingTimeEma float64
	batchSizeEma      float64
	throughputEma     float64
}

func newStats() *stats {
	return &stats{
		// Start assuming the batch size is correct. This will reduce if the batch size should be larger.
		processingTimeEma: time.Second.Seconds(),
		// Start with a lower range batch size of 200 (min 100, max 1000)
		batchSizeEma: 200,
		// Start at default batchSizeEma / default processingTimeEma
		throughputEma: 200,
	}
}

// Optimum is that each worker takes at most 1s to process a batch so that shutdown does not take too long
var IDEAL_PROCESSING_TIME = time.Second.Seconds()

// Update EMAs using standard formula
// newEma = alpha*newValue + (1-alpha)*oldEma
func (s *stats) ema(new float64, ema float64) float64 {
	alpha := 0.25
	return alpha*new + (1-alpha)*ema
}

func (s *stats) updateBatchSize(processingTime time.Duration) {
	// Set alpha to favour historic data more heavily to smooth out spikes
	s.lock.Lock()
	defer s.lock.Unlock()

	s.processingTimeEma = s.ema(processingTime.Seconds(), s.processingTimeEma)
	if s.processingTimeEma-IDEAL_PROCESSING_TIME > 0.1 {
		s.batchSizeEma = s.ema(s.batchSizeEma-100, s.batchSizeEma)
	} else if s.processingTimeEma-IDEAL_PROCESSING_TIME < -0.1 {
		s.batchSizeEma = s.ema(s.batchSizeEma+100, s.batchSizeEma)
	}
	s.throughputEma = s.ema(s.batchSizeEma/s.processingTimeEma, s.throughputEma)

	if s.batchSizeEma < 100 {
		s.batchSizeEma = 100
	}
	if s.batchSizeEma > 1000 {
		s.batchSizeEma = 1000
	}
}

func (s *stats) getBatchSize() int {
	s.lock.RLock()
	defer s.lock.RUnlock()
	return int(math.Ceil(s.batchSizeEma))
}

func (s *stats) getThroughputEma() float64 {
	s.lock.RLock()
	defer s.lock.RUnlock()
	return s.throughputEma
}

```

### Core Architecture Module: `adapters/handlers/grpc/v1/batch/worker.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

package batch

import (
	"bytes"
	"context"
	"math"
	"strings"
	"sync"
	"time"

	"github.com/google/uuid"
	"github.com/sirupsen/logrus"
	enterrors "github.com/weaviate/weaviate/entities/errors"
	pb "github.com/weaviate/weaviate/grpc/generated/protocol/v1"
	replicaerrors "github.com/weaviate/weaviate/usecases/replica/errors"
)

const (
	PER_PROCESS_TIMEOUT = 60 * time.Second
	MAX_RETRIES         = 5
	BACKOFF_RETRY_TIME  = 100 * time.Millisecond
)

// batcher implementations must not mutate the objects or references in the request.
// The retry re-sends the same pointers, so any rewrite makes the retry a different
// request from the first attempt.
type Batcher interface {
	BatchObjects(ctx context.Context, req *pb.BatchObjectsRequest) (*pb.BatchObjectsReply, error)
	BatchReferences(ctx context.Context, req *pb.BatchReferencesRequest) (*pb.BatchReferencesReply, error)
}

type worker struct {
	batcher         Batcher
	logger          logrus.FieldLogger
	reportingQueues *reportingQueues
	processingQueue processingQueue
}

type processRequest struct {
	streamId         string
	consistencyLevel *pb.ConsistencyLevel
	objects          []*pb.BatchObject
	references       []*pb.BatchReference
	// If the collections of the objects within this request use vectorisation or not;
	// this should be accounted for by fanning out the objects to better improve I/O concurrency
	// to the third-party vectoriser for the specific classes that use it.
	usesVectorisationByCollection map[string]bool
	// This context contains metadata relevant to the stream as a whole, e.g. auth info,
	// that is required for downstream authZ checks by the workers, e.g. data-specific RBAC.
	streamCtx context.Context
	// Callback to signal process completion and perform any necessary cleanup
	onComplete func()
	// Callback to signal process beginning
	onStart func()
}

// StartBatchWorkers launches a specified number of worker goroutines to process batch requests.
//
// Each worker listens on the provided processing queue for incoming batch requests, processes them
// using the provided batcher, and results any errors or statistics to the resulting queues.
//
// The function takes a wait group to track the completion of all workers, the number of workers to start,
// the processing queue from which to read batch requests, the resulting queues for sending back results,
// the batcher interface for processing the requests, and a logger for logging purposes.
//
// This waitgroup is used by the drain shutdown logic to ensure that all workers have completed processing
// before any open server-side streams can be fully closed since ongoing workers may produce errors that need
// resulting to clients before the server shuts down completely.
func StartBatchWorkers(
	wg *sync.WaitGroup,
	concurrency int,
	processingQueue processingQueue,
	reportingQueues *reportingQueues,
	batcher Batcher,
	logger logrus.FieldLogger,
) {
	eg := enterrors.NewErrorGroupWrapper(logger)
	logger.WithField("action", "batch_workers_start").WithField("concurrency", concurrency).Debug("entering worker loop(s)")
	for range concurrency {
		wg.Add(1)
		eg.Go(func() error {
			defer wg.Done()
			w := &worker{
				batcher:         batcher,
				logger:          logger,
				reportingQueues: reportingQueues,
				processingQueue: processingQueue,
			}
			return w.Loop()
		})
	}
}

func (w *worker) isTransientReplicationError(err string) bool {
	return strings.Contains(err, replicaerrors.ErrReplicas.Error()) || // coordinator: any error due to replicating to shutdown node
		strings.Contains(err, "connect: Post") || // rest: failed to connect to shutdown node
		strings.Contains(err, "status code: 404, error: request not found") || // rest: failed to find request on shutdown node
		(strings.Contains(err, "resolve node name") && strings.Contains(err, "to host")) || // memberlist: failed to resolve to other shutdown node in cluster
		strings.Contains(err, "the client connection is closing") || // grpc: connection to other shutdown node is closed
		strings.Contains(err, "Node not ready") // rest: node is not ready to accept requests (still starting up or shutting down)
}

// fanoutReply carries the sub-batch it answers, because replies arrive in
// whatever order the concurrent calls finish. subBatch gives the range of valid
// error indices. offset is where the sub-batch starts in the collection's object
// list. Together they trace every error index back to its object.
type fanoutReply struct {
	reply    *pb.BatchObjectsReply
	err      error
	subBatch []*pb.BatchObject
	offset   int
}

func (w *worker) fanoutObjects(
	ctx context.Context,
	objs []*pb.BatchObject,
	cl *pb.ConsistencyLevel,
	fanoutAmount int,
) chan fanoutReply {
	ch := make(chan fanoutReply, fanoutAmount)
	var wg sync.WaitGroup

	subBatchLen := int(math.Ceil(float64(len(objs)) / float64(fanoutAmount)))
	for i := 0; i < fanoutAmount; i++ {
		start := i * subBatchLen
		if start >= len(objs) {
			break
		}
		end := (i + 1) * subBatchLen
		if end > len(objs) {
			end = len(objs)
		}
		subBatch := objs[start:end]
		wg.Add(1)
		enterrors.GoWrapper(func() {
			defer wg.Done()
			reply, err := w.batcher.BatchObjects(ctx, &pb.BatchObjectsRequest{
				Objects:          subBatch,
				ConsistencyLevel: cl,
			})
			ch <- fanoutReply{reply: reply, err: err, subBatch: subBatch, offset: start}
		}, w.logger)
	}

	enterrors.GoWrapper(func() {
		wg.Wait()
		close(ch)
	}, w.logger)

	return ch
}

func (w *worker) sendObjects(
	ctx context.Context,
	streamId string,
	objs []*pb.BatchObject,
	cl *pb.ConsistencyLevel,
	usesVectorisationByCollection map[string]bool,
	retries int,
) ([]*pb.BatchStreamReply_Results_Success, []*pb.BatchStreamReply_Results_Error) {
	if ctx.Err() != nil {
		w.logger.WithField("streamId", streamId).Warnf("context error before sending objects: %s", ctx.Err())
		errors := make([]*pb.BatchStreamReply_Results_Error, 0, len(objs))
		for _, obj := range objs {
			errors = append(errors, &pb.BatchStreamReply_Results_Error{
				Error:  ctx.Err().Error(),
				Detail: &pb.BatchStreamReply_Results_Error_Uuid{Uuid: obj.Uuid},
			})
		}
		return nil, errors
	}

	// Assumption is no errors, so don't preallocate error slice
	errors := make([]*pb.BatchStreamReply_Results_Error, 0)
	// Assumption is all successes, so preallocate success slice
	successes := make([]*pb.BatchStreamReply_Results_Success, 0, len(objs))
	// keyed by index into objs, the same indexing the success loop below uses
	failed := make(map[int]struct{})
	// Keep track of retriable errors to send again
	retriable := make([]*pb.BatchObject, 0)

	idxsByCollection := make(map[string][]int)
	for i, obj := range objs {
		idxsByCollection[obj.Collection] = append(idxsByCollection[obj.Collection], i)
	}

	for collection, outerIdxs := range idxsByCollection {
		fanoutAmount := 1
		if usesVectorisationByCollection[collection] {
			fanoutAmount = 10
		}
		collectionObjs := make([]*pb.BatchObject, 0, len(outerIdxs))
		for _, i := range outerIdxs {
			collectionObjs = append(collectionObjs, objs[i])
		}
		replies := w.fanoutObjects(ctx, collectionObjs, cl, fanoutAmount)
		errorsInner, retriableInner := w.fanInReplies(streamId, replies, objs, outerIdxs, retries, failed)
		errors = append(errors, errorsInner...)
		retriable = append(retriable, retriableInner...)
	}
	if len(retriable) > 0 {
		// exponential backoff with 2 ** n
		if retries > 0 {
			// retry immediately on first retry
			<-time.After(time.Duration(math.Pow(2, float64(retries))) * BACKOFF_RETRY_TIME)
		}
		w.logger.WithField("streamId", streamId).Warnf("retrying %d transient replication errors for objects", len(retriable))
		successesInner, errorsInner := w.sendObjects(ctx, streamId, retriable, cl, usesVectorisationByCollection, retries+1)
		successes = append(successes, successesInner...)
		errors = append(errors, errorsInner...)
	}
	// Handle successes
	for i, obj := range objs {
		if _, ok := failed[i]; ok {
			continue
		}
		successes = append(successes, &pb.BatchStreamReply_Results_Success{
			Detail: &pb.BatchStreamReply_Results_Success_Uuid{Uuid: obj.Uuid},
		})
	}
	return successes, errors
}

// fanInReplies drains one collection's fanout replies and records every
// reply error on the object it belongs to. outerIdxs[j] is the position of the
// collection's j-th object in the full batch. failed is keyed by that position
// and is mutated in place. A reply's error indices only mean something
// inside its own sub-batch, so an out-of-range index is ignored.
func (w *worker) fanInReplies(
	streamId string,
	replies <-chan fanoutReply,
	objs []*pb.BatchObject,
	outerIdxs []int,
	retries int,
	failed map[int]struct{},
) (errs []*pb.BatchStreamReply_Results_Error, retriable []*pb.BatchObject) {
	log := w.logger.WithField("streamId", streamId)
	for resp := range replies {
		if resp.err != nil {
			log.Errorf("failed to batch objects: %s", resp.err)
			for k := range resp.subBatch {
				outer := outerIdxs[resp.offset+k]
				failed[outer] = struct{}{}
				errs = append(errs, &pb.BatchStreamReply_Results_Error{
					Error:  enterrors.MessageWithDocsLink(resp.err),
					Detail: &pb.BatchStreamReply_Results_Error_Uuid{Uuid: objs[outer].Uuid},
				})
			}
			continue
		}
		for _, err := range resp.reply.GetErrors() {
			if err == nil {
				continue
			}
			if err.Index < 0 || int(err.Index) >= len(resp.subBatch) {
				log.Errorf("dropping batch reply error with index %d outside the sub-batch of %d objects: %s", err.Index, len(resp.subBatch), err.Error)
				continue
			}
			outer := outerIdxs[resp.offset+int(err.Index)]
			obj := objs[outer]
			failed[outer] = struct{}{}
			if w.isTransientReplicationError(err.E
```

### Core Architecture Module: `adapters/handlers/rest/clusterapi/shared/util.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

package shared

import (
	"errors"

	"github.com/go-openapi/strfmt"

	"github.com/weaviate/weaviate/usecases/replica"
	replicaerrors "github.com/weaviate/weaviate/usecases/replica/errors"
)

// CompareHashTreeRootsMultiPath is node-level; the leading underscore cannot collide with a class segment.
const CompareHashTreeRootsMultiPath = "/replicas/indices/_compareHashTreeRootsMulti"

func LocalIndexNotReady(resp replica.SimpleResponse) bool {
	if err := resp.FirstError(); err != nil {
		var replicaErr *replicaerrors.Error
		if errors.As(err, &replicaErr) && replicaErr.IsStatusCode(replicaerrors.StatusNotReady) {
			return true
		}
	}
	return false
}

func StringsToUUIDs(ss []string) []strfmt.UUID {
	uuids := make([]strfmt.UUID, len(ss))
	for i, s := range ss {
		uuids[i] = strfmt.UUID(s)
	}
	return uuids
}

func UUIDsToStrings(uuids []strfmt.UUID) []string {
	ss := make([]string, len(uuids))
	for i, u := range uuids {
		ss[i] = u.String()
	}
	return ss
}

```

### Core Architecture Module: `adapters/handlers/rest/drop_vector_index_enqueuer.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

package rest

import (
	"context"
	"fmt"
	"sort"
	"time"

	"github.com/google/uuid"
	"github.com/sirupsen/logrus"
	"github.com/weaviate/weaviate/adapters/repos/db"
	"github.com/weaviate/weaviate/cluster/distributedtask"
	"github.com/weaviate/weaviate/cluster/schema/leader"
	"github.com/weaviate/weaviate/cluster/schema/local"
	"github.com/weaviate/weaviate/entities/models"
	"github.com/weaviate/weaviate/entities/modelsext"
	entschema "github.com/weaviate/weaviate/entities/schema"
	"github.com/weaviate/weaviate/usecases/namespaces"
	"github.com/weaviate/weaviate/usecases/schema"
	"github.com/weaviate/weaviate/usecases/schema/namespacing"
	"github.com/weaviate/weaviate/usecases/sharding"
)

// dropVectorIndexEnqueuer implements schema.DropVectorIndexEnqueuer. It submits
// the background cleanup distributed task and reports whether one is in flight,
// using the cluster DTM client + sharding state. Lives in the REST wiring layer
// so it can reuse buildUnitMaps/buildUnitSpecs.
type dropVectorIndexEnqueuer struct {
	clusterService clusterDropTaskClient
	schemaState    leader.SchemaReader
	logger         logrus.FieldLogger // nil-safe: only used for skip warnings
	// finalizer removes dropped VectorConfig entries directly — the escape
	// for MT collections with ZERO tenants, where no cleanup task can ever
	// exist to drive the finalize. Nothing else may use it: a collection with
	// shards finalizes through a round, which checks each node is drained. Installed post-construction
	// (SetVectorConfigFinalizer): the schema manager does not exist yet when the
	// enqueuer is built. Nil-safe.
	finalizer dropVectorFinalizer
}

// dropVectorFinalizer is the slice of the schema finalizer the enqueuer uses.
type dropVectorFinalizer interface {
	RemoveDroppedVectorConfig(ctx context.Context, collection string, targets []string) error
}

// clusterDropTaskClient is the slice of the cluster service the enqueuer uses.
type clusterDropTaskClient interface {
	distributedtask.TaskLister
	AddDistributedTaskWithGroups(ctx context.Context, namespace, taskID string,
		taskPayload any, unitSpecs []distributedtask.UnitSpec) error
}

func newDropVectorIndexEnqueuer(clusterService clusterDropTaskClient, schemaState leader.SchemaReader, logger logrus.FieldLogger) *dropVectorIndexEnqueuer {
	return &dropVectorIndexEnqueuer{clusterService: clusterService, schemaState: schemaState, logger: logger}
}

// SetVectorConfigFinalizer installs the direct-finalize hook (see the field
// doc). Must be called before the drop-vector reconcile loop starts and
// before the REST API serves — the only two paths that enqueue (restore-time
// shard loads during ClusterService.Open use LiveOpIDs, never this).
func (e *dropVectorIndexEnqueuer) SetVectorConfigFinalizer(f dropVectorFinalizer) {
	e.finalizer = f
}

// logInfo logs an enqueue-path decision (nil-safe like every logger use here).
func (e *dropVectorIndexEnqueuer) logInfo(collection, msg string) {
	if e.logger != nil {
		e.logger.WithField("collection", collection).Info(msg)
	}
}

// warnSkippedPayload surfaces an undecodable active-task payload instead of
// silently skipping it (the skip itself is deliberate fail-open behavior).
// Package-level so no skip site can silently re-inline a divergent copy.
func warnSkippedPayload(logger logrus.FieldLogger, where, taskID string, err error) {
	if logger != nil {
		logger.WithField("task", taskID).
			Warnf("drop-vector %s: skipping active task with unparseable payload: %v", where, err)
	}
}

// ListDistributedTasks exposes the cluster task list for the reconcile loop
// (one fetch per round) and its startup readiness probe.
func (e *dropVectorIndexEnqueuer) ListDistributedTasks(ctx context.Context) (map[string][]*distributedtask.Task, error) {
	return e.clusterService.ListDistributedTasks(ctx)
}

// HasActiveDrop reports whether a non-terminal drop task already covers
// targetVector on collection.
func (e *dropVectorIndexEnqueuer) HasActiveDrop(ctx context.Context, collection, targetVector string) (bool, error) {
	tasks, err := e.clusterService.ListDistributedTasks(ctx)
	if err != nil {
		return false, err
	}
	return activeDropCovers(tasks, collection, targetVector, e.logger), nil
}

// activeDropCovers reports whether a non-terminal drop task in tasks covers
// targetVector on collection. Shared by HasActiveDrop and the reconcile loop
// (which fetches the task list once per round instead of once per marker).
func activeDropCovers(tasks map[string][]*distributedtask.Task, collection, targetVector string,
	logger logrus.FieldLogger,
) bool {
	return db.ActiveDropCovers(tasks[db.DropVectorIndexNamespace], collection, targetVector, logger)
}

// EnqueueDropVectorIndex submits a fresh cleanup task with one unit per
// (shard, replica) grouped by shard. Shards already cleaned by this drop's
// earlier tasks get no unit.
func (e *dropVectorIndexEnqueuer) EnqueueDropVectorIndex(ctx context.Context, collection string, targets []string) error {
	tasks, err := e.clusterService.ListDistributedTasks(ctx)
	if err != nil {
		return fmt.Errorf("drop-vector enqueue: list tasks for %q: %w", collection, err)
	}
	return e.EnqueueDropVectorIndexWithTasks(ctx, collection, targets, tasks)
}

// EnqueueDropVectorIndexWithTasks is EnqueueDropVectorIndex against an
// already-fetched task list, so the reconcile loop pays ONE ListDistributedTasks
// per round instead of one per marker. A slightly stale list is safe: the
// AddTask-apply guard (CheckConflict) re-proves the coverage claim against the
// FSM's live records, and any rejection is retried by the next round.
func (e *dropVectorIndexEnqueuer) EnqueueDropVectorIndexWithTasks(ctx context.Context, collection string,
	targets []string, tasks map[string][]*distributedtask.Task,
) error {
	// Re-validate against the leader-consistent class: the marker commit and this
	// enqueue are not atomic, and reconciliation may run off a stale local schema
	// snapshot. A target that is no longer marked dropped (class deleted and
	// re-created, or already finalized elsewhere) must not get a cleanup task —
	// that task would strip a live vector.
	targets, err := e.stillDroppedTargets(collection, targets)
	if err != nil {
		return fmt.Errorf("drop-vector enqueue: verify targets for %q: %w", collection, err)
	}
	if len(targets) == 0 {
		return nil // nothing (still) marked dropped — no-op
	}

	state, _, err := e.schemaState.ShardingStateFromLeader(collection)
	if err != nil {
		return fmt.Errorf("drop-vector enqueue: sharding state for %q: %w", collection, err)
	}
	if state == nil {
		return fmt.Errorf("drop-vector enqueue: no sharding state for collection %q", collection)
	}
	shardOwnership := activeShardOwnership(state)
	if len(shardOwnership) == 0 {
		// A non-MT collection always has shards, so an empty map there is a
		// real problem.
		if !state.PartitioningEnabled {
			return fmt.Errorf("drop-vector enqueue: no shards for collection %q", collection)
		}
		if len(state.Physical) == 0 {
			// ZERO tenants (never created, or all deleted after the marker
			// landed): no cleanup task can ever exist, so nothing would
			// drive the finalize — remove the entries directly. There is no
			// data to strip, and the FSM removal gate explicitly allows the
			// empty-shard-set case for exactly this reason.
			if e.finalizer == nil {
				// An error, not a logged no-op: with no finalizer, NOTHING
				// can ever remove this marker — a wiring regression that
				// returned success here would hand the client a 200 for a
				// drop that silently never completes.
				return fmt.Errorf("drop-vector enqueue: collection %q has no tenants and no finalizer is wired; cannot remove the dropped vector entries", collection)
			}
			if err := e.finalizer.RemoveDroppedVectorConfig(ctx, collection, targets); err != nil {
				return fmt.Errorf("drop-vector enqueue: finalize tenant-less collection %q: %w", collection, err)
			}
			e.logInfo(collection, fmt.Sprintf(
				"drop-vector enqueue: collection has no tenants; direct removal of dropped vector entries %v applied "+
					"(a no-op on a lagging local view — reconciliation retries then)", targets))
			return nil
		}
		// Tenants exist but none is active: the marker is already applied —
		// a no-op success, not an error. Reconciliation re-enqueues once a
		// tenant is activated.
		e.logInfo(collection, "drop-vector enqueue: all tenants inactive; the marker stays until a tenant is activated")
		return nil
	}

	epoch, cleaned, verifyOnly := db.EpochAndInheritedCoverage(collection, targets, state, tasks, e.logger)
	if verifyOnly {
		// Every current shard is covered and what the chain still owed was
		// deleted, so nothing is left to strip. A verify-only round lets each
		// node confirm it is drained, then finalizes like any other round.
		shardOwnership = oneShardPerNode(shardOwnership)
		e.logInfo(collection, fmt.Sprintf(
			"drop-vector enqueue: every remaining shard is covered and the uncleaned ones were deleted; "+
				"submitting a verify-only round on %d node(s) to finalize %v without re-cleaning",
			len(shardOwnership), targets))
	} else {
		var deferredShards int
		shardOwnership = withoutCleanedShards(shardOwnership, cleaned)
		shardOwnership, deferredShards = capShardOwnership(shardOwnership, maxShardsPerDropRound)
		if deferredShards > 0 {
			e.logInfo(collection, fmt.Sprintf(
				"drop-vector enqueue: round capped at %d shards, %d deferred to follow-up rounds (coverage chains via cleaned shards)",
				maxShardsPerDropRound, deferredShards))
		}
		if len(shardOwnership) == 0 {
			// Inherited coverage is always incomplete (a complete chain mints a
			// fresh epoch w
```

### Core Architecture Module: `adapters/handlers/rest/operations/replication/get_collection_sharding_state.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

// Code generated by go-swagger; DO NOT EDIT.

package replication

// This file was generated by the swagger tool.
// Editing this file might prove futile when you re-run the generate command

import (
	"net/http"

	"github.com/go-openapi/runtime/middleware"

	"github.com/weaviate/weaviate/entities/models"
)

// GetCollectionShardingStateHandlerFunc turns a function with the right signature into a get collection sharding state handler
type GetCollectionShardingStateHandlerFunc func(GetCollectionShardingStateParams, *models.Principal) middleware.Responder

// Handle executing the request and returning a response
func (fn GetCollectionShardingStateHandlerFunc) Handle(params GetCollectionShardingStateParams, principal *models.Principal) middleware.Responder {
	return fn(params, principal)
}

// GetCollectionShardingStateHandler interface for that can handle valid get collection sharding state params
type GetCollectionShardingStateHandler interface {
	Handle(GetCollectionShardingStateParams, *models.Principal) middleware.Responder
}

// NewGetCollectionShardingState creates a new http.Handler for the get collection sharding state operation
func NewGetCollectionShardingState(ctx *middleware.Context, handler GetCollectionShardingStateHandler) *GetCollectionShardingState {
	return &GetCollectionShardingState{Context: ctx, Handler: handler}
}

/*
	GetCollectionShardingState swagger:route GET /replication/sharding-state replication getCollectionShardingState

# Get sharding state

Fetches the current sharding state, including replica locations and statuses, for all collections or a specified collection. If a shard name is provided along with a collection, the state for that specific shard is returned.
*/
type GetCollectionShardingState struct {
	Context *middleware.Context
	Handler GetCollectionShardingStateHandler
}

func (o *GetCollectionShardingState) ServeHTTP(rw http.ResponseWriter, r *http.Request) {
	route, rCtx, _ := o.Context.RouteInfo(r)
	if rCtx != nil {
		*r = *rCtx
	}
	var Params = NewGetCollectionShardingStateParams()
	uprinc, aCtx, err := o.Context.Authorize(r, route)
	if err != nil {
		o.Context.Respond(rw, r, route.Produces, route, err)
		return
	}
	if aCtx != nil {
		*r = *aCtx
	}
	var principal *models.Principal
	if uprinc != nil {
		principal = uprinc.(*models.Principal) // this is really a models.Principal, I promise
	}

	if err := o.Context.BindValidRequest(r, route, &Params); err != nil { // bind params
		o.Context.Respond(rw, r, route.Produces, route, err)
		return
	}

	res := o.Handler.Handle(Params, principal) // actually handle the request
	o.Context.Respond(rw, r, route.Produces, route, res)

}

```

### Core Architecture Module: `adapters/handlers/rest/operations/replication/get_collection_sharding_state_parameters.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

// Code generated by go-swagger; DO NOT EDIT.

package replication

// This file was generated by the swagger tool.
// Editing this file might prove futile when you re-run the swagger generate command

import (
	"net/http"

	"github.com/go-openapi/errors"
	"github.com/go-openapi/runtime"
	"github.com/go-openapi/runtime/middleware"
	"github.com/go-openapi/strfmt"
)

// NewGetCollectionShardingStateParams creates a new GetCollectionShardingStateParams object
//
// There are no default values defined in the spec.
func NewGetCollectionShardingStateParams() GetCollectionShardingStateParams {

	return GetCollectionShardingStateParams{}
}

// GetCollectionShardingStateParams contains all the bound params for the get collection sharding state operation
// typically these are obtained from a http.Request
//
// swagger:parameters getCollectionShardingState
type GetCollectionShardingStateParams struct {

	// HTTP Request Object
	HTTPRequest *http.Request `json:"-"`

	/*The collection name to get the sharding state for.
	  In: query
	*/
	Collection *string
	/*The shard to get the sharding state for.
	  In: query
	*/
	Shard *string
}

// BindRequest both binds and validates a request, it assumes that complex things implement a Validatable(strfmt.Registry) error interface
// for simple values it will use straight method calls.
//
// To ensure default values, the struct must have been initialized with NewGetCollectionShardingStateParams() beforehand.
func (o *GetCollectionShardingStateParams) BindRequest(r *http.Request, route *middleware.MatchedRoute) error {
	var res []error

	o.HTTPRequest = r

	qs := runtime.Values(r.URL.Query())

	qCollection, qhkCollection, _ := qs.GetOK("collection")
	if err := o.bindCollection(qCollection, qhkCollection, route.Formats); err != nil {
		res = append(res, err)
	}

	qShard, qhkShard, _ := qs.GetOK("shard")
	if err := o.bindShard(qShard, qhkShard, route.Formats); err != nil {
		res = append(res, err)
	}
	if len(res) > 0 {
		return errors.CompositeValidationError(res...)
	}
	return nil
}

// bindCollection binds and validates parameter Collection from query.
func (o *GetCollectionShardingStateParams) bindCollection(rawData []string, hasKey bool, formats strfmt.Registry) error {
	var raw string
	if len(rawData) > 0 {
		raw = rawData[len(rawData)-1]
	}

	// Required: false
	// AllowEmptyValue: false

	if raw == "" { // empty values pass all other validations
		return nil
	}
	o.Collection = &raw

	return nil
}

// bindShard binds and validates parameter Shard from query.
func (o *GetCollectionShardingStateParams) bindShard(rawData []string, hasKey bool, formats strfmt.Registry) error {
	var raw string
	if len(rawData) > 0 {
		raw = rawData[len(rawData)-1]
	}

	// Required: false
	// AllowEmptyValue: false

	if raw == "" { // empty values pass all other validations
		return nil
	}
	o.Shard = &raw

	return nil
}

```

### Core Architecture Module: `adapters/handlers/rest/operations/replication/get_collection_sharding_state_responses.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

// Code generated by go-swagger; DO NOT EDIT.

package replication

// This file was generated by the swagger tool.
// Editing this file might prove futile when you re-run the swagger generate command

import (
	"net/http"

	"github.com/go-openapi/runtime"

	"github.com/weaviate/weaviate/entities/models"
)

// GetCollectionShardingStateOKCode is the HTTP code returned for type GetCollectionShardingStateOK
const GetCollectionShardingStateOKCode int = 200

/*
GetCollectionShardingStateOK Successfully retrieved sharding state.

swagger:response getCollectionShardingStateOK
*/
type GetCollectionShardingStateOK struct {

	/*
	  In: Body
	*/
	Payload *models.ReplicationShardingStateResponse `json:"body,omitempty"`
}

// NewGetCollectionShardingStateOK creates GetCollectionShardingStateOK with default headers values
func NewGetCollectionShardingStateOK() *GetCollectionShardingStateOK {

	return &GetCollectionShardingStateOK{}
}

// WithPayload adds the payload to the get collection sharding state o k response
func (o *GetCollectionShardingStateOK) WithPayload(payload *models.ReplicationShardingStateResponse) *GetCollectionShardingStateOK {
	o.Payload = payload
	return o
}

// SetPayload sets the payload to the get collection sharding state o k response
func (o *GetCollectionShardingStateOK) SetPayload(payload *models.ReplicationShardingStateResponse) {
	o.Payload = payload
}

// WriteResponse to the client
func (o *GetCollectionShardingStateOK) WriteResponse(rw http.ResponseWriter, producer runtime.Producer) {

	rw.WriteHeader(200)
	if o.Payload != nil {
		payload := o.Payload
		if err := producer.Produce(rw, payload); err != nil {
			panic(err) // let the recovery middleware deal with this
		}
	}
}

// GetCollectionShardingStateBadRequestCode is the HTTP code returned for type GetCollectionShardingStateBadRequest
const GetCollectionShardingStateBadRequestCode int = 400

/*
GetCollectionShardingStateBadRequest Bad request.

swagger:response getCollectionShardingStateBadRequest
*/
type GetCollectionShardingStateBadRequest struct {

	/*
	  In: Body
	*/
	Payload *models.ErrorResponse `json:"body,omitempty"`
}

// NewGetCollectionShardingStateBadRequest creates GetCollectionShardingStateBadRequest with default headers values
func NewGetCollectionShardingStateBadRequest() *GetCollectionShardingStateBadRequest {

	return &GetCollectionShardingStateBadRequest{}
}

// WithPayload adds the payload to the get collection sharding state bad request response
func (o *GetCollectionShardingStateBadRequest) WithPayload(payload *models.ErrorResponse) *GetCollectionShardingStateBadRequest {
	o.Payload = payload
	return o
}

// SetPayload sets the payload to the get collection sharding state bad request response
func (o *GetCollectionShardingStateBadRequest) SetPayload(payload *models.ErrorResponse) {
	o.Payload = payload
}

// WriteResponse to the client
func (o *GetCollectionShardingStateBadRequest) WriteResponse(rw http.ResponseWriter, producer runtime.Producer) {

	rw.WriteHeader(400)
	if o.Payload != nil {
		payload := o.Payload
		if err := producer.Produce(rw, payload); err != nil {
			panic(err) // let the recovery middleware deal with this
		}
	}
}

// GetCollectionShardingStateUnauthorizedCode is the HTTP code returned for type GetCollectionShardingStateUnauthorized
const GetCollectionShardingStateUnauthorizedCode int = 401

/*
GetCollectionShardingStateUnauthorized Unauthorized or invalid credentials.

swagger:response getCollectionShardingStateUnauthorized
*/
type GetCollectionShardingStateUnauthorized struct {
}

// NewGetCollectionShardingStateUnauthorized creates GetCollectionShardingStateUnauthorized with default headers values
func NewGetCollectionShardingStateUnauthorized() *GetCollectionShardingStateUnauthorized {

	return &GetCollectionShardingStateUnauthorized{}
}

// WriteResponse to the client
func (o *GetCollectionShardingStateUnauthorized) WriteResponse(rw http.ResponseWriter, producer runtime.Producer) {

	rw.Header().Del(runtime.HeaderContentType) //Remove Content-Type on empty responses

	rw.WriteHeader(401)
}

// GetCollectionShardingStateForbiddenCode is the HTTP code returned for type GetCollectionShardingStateForbidden
const GetCollectionShardingStateForbiddenCode int = 403

/*
GetCollectionShardingStateForbidden Forbidden

swagger:response getCollectionShardingStateForbidden
*/
type GetCollectionShardingStateForbidden struct {

	/*
	  In: Body
	*/
	Payload *models.ErrorResponse `json:"body,omitempty"`
}

// NewGetCollectionShardingStateForbidden creates GetCollectionShardingStateForbidden with default headers values
func NewGetCollectionShardingStateForbidden() *GetCollectionShardingStateForbidden {

	return &GetCollectionShardingStateForbidden{}
}

// WithPayload adds the payload to the get collection sharding state forbidden response
func (o *GetCollectionShardingStateForbidden) WithPayload(payload *models.ErrorResponse) *GetCollectionShardingStateForbidden {
	o.Payload = payload
	return o
}

// SetPayload sets the payload to the get collection sharding state forbidden response
func (o *GetCollectionShardingStateForbidden) SetPayload(payload *models.ErrorResponse) {
	o.Payload = payload
}

// WriteResponse to the client
func (o *GetCollectionShardingStateForbidden) WriteResponse(rw http.ResponseWriter, producer runtime.Producer) {

	rw.WriteHeader(403)
	if o.Payload != nil {
		payload := o.Payload
		if err := producer.Produce(rw, payload); err != nil {
			panic(err) // let the recovery middleware deal with this
		}
	}
}

// GetCollectionShardingStateNotFoundCode is the HTTP code returned for type GetCollectionShardingStateNotFound
const GetCollectionShardingStateNotFoundCode int = 404

/*
GetCollectionShardingStateNotFound Collection or shard not found.

swagger:response getCollectionShardingStateNotFound
*/
type GetCollectionShardingStateNotFound struct {

	/*
	  In: Body
	*/
	Payload *models.ErrorResponse `json:"body,omitempty"`
}

// NewGetCollectionShardingStateNotFound creates GetCollectionShardingStateNotFound with default headers values
func NewGetCollectionShardingStateNotFound() *GetCollectionShardingStateNotFound {

	return &GetCollectionShardingStateNotFound{}
}

// WithPayload adds the payload to the get collection sharding state not found response
func (o *GetCollectionShardingStateNotFound) WithPayload(payload *models.ErrorResponse) *GetCollectionShardingStateNotFound {
	o.Payload = payload
	return o
}

// SetPayload sets the payload to the get collection sharding state not found response
func (o *GetCollectionShardingStateNotFound) SetPayload(payload *models.ErrorResponse) {
	o.Payload = payload
}

// WriteResponse to the client
func (o *GetCollectionShardingStateNotFound) WriteResponse(rw http.ResponseWriter, producer runtime.Producer) {

	rw.WriteHeader(404)
	if o.Payload != nil {
		payload := o.Payload
		if err := producer.Produce(rw, payload); err != nil {
			panic(err) // let the recovery middleware deal with this
		}
	}
}

// GetCollectionShardingStateInternalServerErrorCode is the HTTP code returned for type GetCollectionShardingStateInternalServerError
const GetCollectionShardingStateInternalServerErrorCode int = 500

/*
GetCollectionShardingStateInternalServerError An error has occurred while trying to fulfill the request. Most likely the ErrorResponse will contain more information about the error.

swagger:response getCollectionShardingStateInternalServerError
*/
type GetCollectionShardingStateInternalServerError struct {

	/*
	  In: Body
	*/
	Payload *models.ErrorResponse `json:"body,omitempty"`
}

// NewGetCollectionShardingStateInternalServerError creates GetCollectionShardingStateInternalServerError with default headers values
func NewGetCollectionShardingStateInternalServerError() *GetCollectionShardingStateInternalServerError {

	return &GetCollectionShardingStateInternalServerError{}
}

// WithPayload adds the payload to the get collection sharding state internal server error response
func (o *GetCollectionShardingStateInternalServerError) WithPayload(payload *models.ErrorResponse) *GetCollectionShardingStateInternalServerError {
	o.Payload = payload
	return o
}

// SetPayload sets the payload to the get collection sharding state internal server error response
func (o *GetCollectionShardingStateInternalServerError) SetPayload(payload *models.ErrorResponse) {
	o.Payload = payload
}

// WriteResponse to the client
func (o *GetCollectionShardingStateInternalServerError) WriteResponse(rw http.ResponseWriter, producer runtime.Producer) {

	rw.WriteHeader(500)
	if o.Payload != nil {
		payload := o.Payload
		if err := producer.Produce(rw, payload); err != nil {
			panic(err) // let the recovery middleware deal with this
		}
	}
}

// GetCollectionShardingStateNotImplementedCode is the HTTP code returned for type GetCollectionShardingStateNotImplemented
const GetCollectionShardingStateNotImplementedCode int = 501

/*
GetCollectionShardingStateNotImplemented Replica movement operations are disabled.

swagger:response getCollectionShardingStateNotImplemented
*/
type GetCollectionShardingStateNotImplemented struct {

	/*
	  In: Body
	*/
	Payload *models.ErrorResponse `json:"body,omitempty"`
}

// NewGetCollectionShardingStateNotImplemented creates GetCollectionShardingStateNotImplemented with default headers values
func NewGetCollectionShardingStateNotImplemented() *GetCollectionShardingStateNotImplemented {

	return &GetCollectionShardingStateNotImplemented{}
}

// WithPayload adds the payload to the get collection sharding state not implemented response
func (o *GetCollectionShardingStateNotImplemented) WithPayload(payload *models.ErrorResponse) *GetCollection
```

### Core Architecture Module: `adapters/handlers/rest/state/reindex_submit_locks.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

package state

import (
	"strings"
	"sync"
)

// ReindexSubmitLocks is the shared per-(collection, property) lock
// manager used by the REST handlers that mutate per-property schema
// state.
//
// The motivating bug is documented on State.ReindexSubmitLocks. This
// type is a plain wrapper around a `map[string]*sync.Mutex` guarded
// by an outer mutex; the inner mutexes are returned to the caller and
// the caller is responsible for Lock/Unlock pairing (see
// SubmitLockFor).
//
// Key shape: `strings.ToLower(collection) + "/" + property`. The
// case-folding matches the rest of the conflict-detection logic,
// which lowercases collection names before comparing.
type ReindexSubmitLocks struct {
	mu    sync.Mutex
	locks map[string]*sync.Mutex
}

// NewReindexSubmitLocks returns an initialised ReindexSubmitLocks
// ready for use.
func NewReindexSubmitLocks() *ReindexSubmitLocks {
	return &ReindexSubmitLocks{locks: map[string]*sync.Mutex{}}
}

// SubmitLockFor returns the *sync.Mutex for the given (collection,
// property) tuple, allocating one on first use. Callers MUST
// Lock/Unlock the returned mutex around their critical section.
//
// SubmitLockFor itself is safe for concurrent use; the returned
// mutex is the per-property lock.
func (r *ReindexSubmitLocks) SubmitLockFor(collection, property string) *sync.Mutex {
	key := strings.ToLower(collection) + "/" + property
	r.mu.Lock()
	defer r.mu.Unlock()
	if r.locks == nil {
		r.locks = map[string]*sync.Mutex{}
	}
	m, ok := r.locks[key]
	if !ok {
		m = &sync.Mutex{}
		r.locks[key] = m
	}
	return m
}

```

### Core Architecture Module: `adapters/handlers/rest/state/state.go`
```
//                           _       _
// __      _____  __ ___   ___  __ _| |_ ___
// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
//
//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
//
//  CONTACT: hello@weaviate.io
//

package state

import (
	"net/http"
	"sync"

	"github.com/sirupsen/logrus"
	"github.com/weaviate/weaviate/usecases/cron"

	"github.com/weaviate/weaviate/adapters/handlers/graphql"
	"github.com/weaviate/weaviate/adapters/handlers/rest/tenantactivity"
	"github.com/weaviate/weaviate/adapters/handlers/rest/types"
	"github.com/weaviate/weaviate/adapters/repos/classifications"
	"github.com/weaviate/weaviate/adapters/repos/db"
	rCluster "github.com/weaviate/weaviate/cluster"
	"github.com/weaviate/weaviate/cluster/distributedtask"
	grpcconn "github.com/weaviate/weaviate/grpc/conn"
	"github.com/weaviate/weaviate/usecases/auth/authentication/anonymous"
	"github.com/weaviate/weaviate/usecases/auth/authentication/apikey"
	"github.com/weaviate/weaviate/usecases/auth/authentication/oidc"
	"github.com/weaviate/weaviate/usecases/auth/authorization"
	"github.com/weaviate/weaviate/usecases/auth/authorization/rbac"
	"github.com/weaviate/weaviate/usecases/backup"
	"github.com/weaviate/weaviate/usecases/cluster"
	"github.com/weaviate/weaviate/usecases/config"
	configRuntime "github.com/weaviate/weaviate/usecases/config/runtime"
	exportUsecase "github.com/weaviate/weaviate/usecases/export"
	"github.com/weaviate/weaviate/usecases/license"
	"github.com/weaviate/weaviate/usecases/memwatch"
	"github.com/weaviate/weaviate/usecases/modules"
	"github.com/weaviate/weaviate/usecases/monitoring"
	usecasesNamespaces "github.com/weaviate/weaviate/usecases/namespaces"
	objectttl "github.com/weaviate/weaviate/usecases/object_ttl"
	"github.com/weaviate/weaviate/usecases/objects"
	"github.com/weaviate/weaviate/usecases/schema"
	"github.com/weaviate/weaviate/usecases/schema/namespacing"
	"github.com/weaviate/weaviate/usecases/sharding"
	"github.com/weaviate/weaviate/usecases/sharding/remote"
	"github.com/weaviate/weaviate/usecases/traverser"
	"github.com/weaviate/weaviate/usecases/usagelimits"
)

// State is the only source of application-wide state
// NOTE: This is not true yet, see gh-723
// TODO: remove dependencies to anything that's not an ent or uc
type State struct {
	OIDC            *oidc.Client
	AnonymousAccess *anonymous.Client
	APIKey          *apikey.ApiKey
	APIKeyRemote    *apikey.RemoteApiKey
	Authorizer      authorization.Authorizer
	// RBAC is the RBAC state the RAFT FSM applies, snapshots and restores.
	// configureAuthorizer always sets it, even with RBAC disabled.
	// A non-nil RBAC does not mean RBAC is enabled: check Authorization.Rbac.Enabled.
	RBAC  *rbac.Manager
	Crons *cron.Crons

	ServerConfig  *config.WeaviateConfig
	License       *license.State
	LDIntegration *configRuntime.LDIntegration
	Logger        *logrus.Logger
	gqlMutex      sync.Mutex
	GraphQL       graphql.GraphQL
	gqlGen        uint64
	Modules       *modules.Provider
	SchemaManager *schema.Manager
	Cluster       *cluster.State

	RemoteIndexIncoming *remote.IndexIncoming
	RemoteNodeIncoming  *sharding.RemoteNodeIncoming
	Traverser           *traverser.Traverser

	ClassificationRepo *classifications.DistributedRepo
	Metrics            *monitoring.PrometheusMetrics
	HTTPServerMetrics  *monitoring.HTTPServerMetrics
	GRPCServerMetrics  *monitoring.GRPCServerMetrics
	BackupManager      *backup.Handler
	ExportParticipant  *exportUsecase.Participant
	ExportMetrics      *exportUsecase.ExportMetrics
	DB                 *db.DB
	BatchManager       *objects.BatchManager
	AutoSchemaManager  *objects.AutoSchemaManager
	ClusterHttpClient  *http.Client
	MemWatch           *memwatch.Monitor

	ClusterService       *rCluster.Service
	TenantActivity       *tenantactivity.Handler
	InternalServer       types.ClusterServer
	NamespacesController *usecasesNamespaces.Controller
	NamespaceQualifier   namespacing.Qualifier

	ObjectTTLCoordinator *objectttl.Coordinator
	ObjectTTLLocalStatus *objectttl.LocalStatus

	DistributedTaskScheduler *distributedtask.Scheduler

	// ReindexProvider is the local handle for the runtime-reindex
	// distributed-task provider. Exposed here so the REST cancel handler
	// can wait for a cancelled task's local goroutine to drain first.
	ReindexProvider *db.ReindexProvider

	// ReindexSubmitLocks serializes mutating REST operations on the same
	// (collection, property) tuple across BOTH the reindex-submit
	// handler (PUT /v1/schema/{class}/properties/{prop}/index/{indexType})
	// and the destructive property-index handler (DELETE
	// /v1/schema/{class}/properties/{prop}/index/{indexName}).
	//
	// Motivating failure mode (pinned by
	// test/acceptance/reindex_concurrent's
	// change_tokenization_both__delete_searchable_parallel matrix
	// sub-test): two parallel REST requests on the same property race
	// at the RAFT serializer. If DELETE searchable's UPDATE_PROPERTY
	// command commits BEFORE change-tokenization's DISTRIBUTED_TASK_ADD,
	// the apply-time MutationGuard cannot reject DELETE because no
	// task is in-flight yet; the bucket is dropped; the change-tok
	// task is then admitted, runs against a missing canonical bucket,
	// and FAILS — leaving a torn filterable bucket on the shard.
	//
	// The shared lock closes the race at the REST layer: change-tok
	// holds the lock across the AddDistributedTask RAFT commit, so a
	// concurrent DELETE on the same property waits, and then T1 sees
	// the task in-flight and rejects it deterministically. Conversely,
	// if DELETE wins the lock, change-tok's downstream validation
	// (e.g., validateTokenizationChange) sees IndexSearchable=false
	// and rejects with 400.
	//
	// Multi-node caveat: this lock is local. Two simultaneous submits
	// from two different REST nodes against the same property are
	// still possible. The RAFT apply-time MutationGuard remains the
	// authoritative defense; this lock just collapses the local
	// single-node race window that any realistic UI/CLI flow can hit.
	ReindexSubmitLocks *ReindexSubmitLocks

	// UsageLimits gates the object-count cap only. Collections/tenants/
	// shards caps are read directly at the schema-handler use sites.
	UsageLimits *usagelimits.Manager

	// GRPCConnManager is a general connection manager for any/all gRPC connections used by the application. It implements retry logic and connection pooling.
	GRPCConnManager *grpcconn.ConnManager
	// ReplGRPCConnManager is a separate connection manager that implements retry logic to each RPC call on top of connection pooling, specifically for replication traffic.
	ReplGRPCConnManager *grpcconn.ConnManager
}

// GetGraphQL is the safe way to retrieve GraphQL from the state as it can be
// replaced at runtime. Instead of passing appState.GraphQL to your adapters,
// pass appState itself which you can abstract with a local interface such as:
//
// type gqlProvider interface { GetGraphQL graphql.GraphQL }
func (s *State) GetGraphQL() graphql.GraphQL {
	s.gqlMutex.Lock()
	gql := s.GraphQL
	s.gqlMutex.Unlock()
	return gql
}

// SetGraphQL replaces the served graph authoritatively — used by the serial
// RAFT schema-apply path and the disable hook. It bumps the generation so an
// in-flight lock-free rebuild that started earlier is discarded by
// SetGraphQLIfCurrent rather than clobbering this newer graph.
func (s *State) SetGraphQL(gql graphql.GraphQL) {
	s.gqlMutex.Lock()
	s.GraphQL = gql
	s.gqlGen++
	s.gqlMutex.Unlock()
}

// GraphQLGeneration returns the current graph generation. Capture it before a
// lock-free rebuild and pass it to SetGraphQLIfCurrent.
func (s *State) GraphQLGeneration() uint64 {
	s.gqlMutex.Lock()
	defer s.gqlMutex.Unlock()
	return s.gqlGen
}

// SetGraphQLIfCurrent stores gql only if no authoritative SetGraphQL happened
// since gen was captured. The DisableGraphQL enable hook rebuilds off the RAFT
// apply goroutine; this stops a slow build from an older schema snapshot from
// overwriting a newer, apply-built graph. Returns false if the store was skipped.
func (s *State) SetGraphQLIfCurrent(gql graphql.GraphQL, gen uint64) bool {
	s.gqlMutex.Lock()
	defer s.gqlMutex.Unlock()
	if s.gqlGen != gen {
		return false
	}
	s.GraphQL = gql
	s.gqlGen++
	return true
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #14114** (2026-12-01): **`sum(vector)` accumulates in float32 and silently loses small addends, while `avg(vector)` (float8 state) is correct on the same input**
  *Symptoms*: ### How to reproduce this bug?  ```sql WITH rows AS (     SELECT '[100000000]'::vector AS v     UNION ALL     SELECT '[1]'::vector FROM generate_series(1, 100) ) SELECT sum(v)::text AS sum_result,        (avg(v) * '[101]'::vector)::text AS avg_times_101 FROM rows; ```  Actual (pgvector 0.8.7, sequential scan):  | sum_result | avg_times_101 | |---|---| | `[1e+08]` | `[1.00000096e+08]` |  The true sum is `100000100`. **Every one of the 100 addends of magnitude 1 vanished** from `sum`, while `avg` (×101) is correct to float4 precision. A second shape shows the absorption threshold: with a running total of `16777216 = 2^24`, ten addends of `0.5` are lost entirely:  ```sql WITH rows AS (     SELECT '[16777216]'::vector AS v     UNION ALL     SELECT '[0.5]'::vector FROM generate_series(1, 10) ) SELECT sum(v)::text AS sum_result,        (avg(v) * '[11]'::vector)::text AS avg_times_11 FROM rows; -- sum = [1.6777216e+07], true value 16777221; avg * 11 = [16777220] (correct to float4) ```  The two aggregates disagree because they accumulate at different precisions on the same data — one of them must be wrong, and it is `sum`.  ### What is the expected behavior?  `sum` over vectors should not silently drop input rows. Either accumulate in `float8[]` (like `vector_accum` already does for `avg`, and like `halfvec_accum` does for `avg(halfvec)`), or document the float32 absorption behavior explicitly. At minimum, `sum` and `avg * n` should not contradict each other on data where the differ

- **Issue #14100** (2026-11-30): **GraphQL nearObject: a beacon that names an alias returns "not found"**
  *Symptoms*: ### How to reproduce this bug?  1. Create a collection `Books` (vectorizer `none`) and add an object with a vector, for example with id `11111111-0000-0000-0000-000000000001`. 2. Create an alias `BooksAlias` that points at `Books`. 3. Run a GraphQL `nearObject` search whose beacon names the alias:  ```graphql {   Get {     Books(       nearObject: { beacon: "weaviate://localhost/BooksAlias/11111111-0000-0000-0000-000000000001" }       limit: 5     ) {       _additional { id }     }   } } ```  The same happens when the searched collection is also addressed through the alias (`Get { BooksAlias(nearObject: {beacon: ".../BooksAlias/<id>"}) }`), with `Aggregate`, and with `Explore`.  ### What is the expected behavior?  The beacon resolves through the alias and the search returns results, the same as with a beacon that names the collection directly (`weaviate://localhost/Books/<id>`). Aliases are accepted in place of the collection name elsewhere in the same request, for example `Get { BooksAlias(nearObject: {id: "<id>"}) }` works.  ### What is the actual behavior?  The request fails with a "not found" error although the object exists, also for an admin user:  ``` explorer: get class: concurrentTargetVectorSearch: explorer: get class: vectorize search vector: nearObject params: nearObject search-object with id 11111111-0000-0000-0000-000000000001 not found ```  With `Explore`:  ``` vectorize params: nearObject params: nearObject search-object with id 22222222-0000-0000-0000-0000000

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

### Incident Patch 1: `4250042e` (2026-11-30)
**Commit Message**: fix(db): GetIndex waits on the caller's context, never inside the apply loop

GetIndex waited for a missing class version on context.Background(), so
callers could not cancel it. A wait from inside the RAFT apply loop
blocked the loop for up to RAFT_CONSISTENCY_WAIT_TIMEOUT (10s): the
version it waits for is applied only after that apply returns.

GetIndex now takes a ctx and waits on it. SchemaManager.apply passes a
ctx marked with types.WithinApply, and a version wait on a marked ctx
fails at once with ErrWaitWithinApply. It is logged and counted under the
within_apply outcome of the wait metric.

**File**: `adapters/handlers/rest/handlers_debug.go` (modified, +7/-7)
```diff
@@ -92,7 +92,7 @@ func setupDebugHandlers(appState *state.State) {
 
 	http.HandleFunc("/debug/index/rebuild/vector", newRebuildVectorIndexHandler(logger, appState.DB.AsyncIndexingEnabled,
 		func(name schema.ClassName) debugVectorIndexResetter {
-			idx := appState.DB.GetIndex(name)
+			idx := appState.DB.GetIndex(context.Background(), name)
 			if idx == nil {
 				return nil
 			}
@@ -119,7 +119,7 @@ func setupDebugHandlers(appState *state.State) {
 			return
 		}
 
-		idx := appState.DB.GetIndex(schema.ClassName(colName))
+		idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
 		if idx == nil {
 			logger.WithField("collection", colName).Error("collection not found")
 			http.Error(w, "collection not found", http.StatusNotFound)
@@ -164,7 +164,7 @@ func setupDebugHandlers(appState *state.State) {
 			return
 		}
 
-		idx := appState.DB.GetIndex(schema.ClassName(colName))
+		idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
 		if idx == nil {
 			logger.WithField("collection", colName).Error("collection not found")
 			http.Error(w, "collection not found", http.StatusNotFound)
@@ -202,7 +202,7 @@ func setupDebugHandlers(appState *state.State) {
 	// curl -X POST "localhost:6060/debug/index/reassign/vector?collection=Foo&shard=abc123&vector=default"
 	// Omit shard to enqueue all local shards of the collection.
 	http.HandleFunc("/debug/index/reassign/vector", newHFreshReassignHandler(logger, func(name schema.ClassName) hfreshReassignIndex {
-		idx := appState.DB.GetIndex(name)
+		idx := appState.DB.GetIndex(context.Background(), name)
 		if idx == nil {
 			return nil
 		}
@@ -224,7 +224,7 @@ func setupDebugHandlers(appState *state.State) {
 			targetVector = parts[3]
 		}
 
-		idx := appState.DB.GetIndex(schema.ClassName(colName))
+		idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
 		if idx == nil {
 			logger.WithField("collection", colName).Error("collection not found")
 			http.Error(w, "collection not found", http.StatusNotFound)
@@ -438,7 +438,7 @@ func setupDebugHandlers(appState *state.State) {
 		}
 
 		className := schema.ClassName(colName)
-		idx := appState.DB.GetIndex(className)
+		idx := appState.DB.GetIndex(r.Context(), className)
 
 		if idx == nil {
 			logger.WithField("collection", colName).Error("collection not found or not ready")
@@ -695,7 +695,7 @@ func setupDebugHandlers(appState *state.State) {
 		switch r.Method {
 		case http.MethodPost:
 			// Resolve bucket
-			idx := appState.DB.GetIndex(schema.ClassName(colName))
+			idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
 			if idx == nil {
 				writeJSON(w, http.StatusNotFound, map[string]any{"error": "collection not found"})
 				return
```

**File**: `adapters/repos/db/backup.go` (modified, +3/-3)
```diff
@@ -98,7 +98,7 @@ func (db *DB) Backupable(ctx context.Context, classes []string) error {
 	var errs []error
 	for _, c := range classes {
 		className := schema.ClassName(c)
-		idx := db.GetIndex(className)
+		idx := db.GetIndex(ctx, className)
 		if idx == nil || idx.Config.ClassName != className {
 			// No node/class prefix here: the message already names the
 			// class, and the integration test casing-permutation case
@@ -155,7 +155,7 @@ func (db *DB) BackupDescriptors(ctx context.Context, bakid string, classes []str
 			}
 			desc := backup.ClassDescriptor{Name: c, BackupID: bakid}
 			func() {
-				idx := db.GetIndex(schema.ClassName(c))
+				idx := db.GetIndex(ctx, schema.ClassName(c))
 				if idx == nil {
 					desc.Error = fmt.Errorf("class %v doesn't exist any more", c)
 					return
@@ -208,7 +208,7 @@ func (db *DB) ReleaseBackup(ctx context.Context, bakID, class string) (err error
 		l.Debug("finish")
 	}()
 
-	idx := db.GetIndex(schema.ClassName(class))
+	idx := db.GetIndex(ctx, schema.ClassName(class))
 	if idx != nil {
 		return idx.ReleaseBackup(ctx, bakID)
 	}
```

**File**: `adapters/repos/db/backup_integration_test.go` (modified, +1/-1)
```diff
@@ -78,7 +78,7 @@ func TestBackup_DBLevel(t *testing.T) {
 		shards, err := db.schemaReader.Shards(className)
 		require.Nil(t, err)
 		expectedShardName := shards[0]
-		testShd := db.GetIndex(schema.ClassName(className)).shards.Load(expectedShardName)
+		testShd := db.GetIndex(context.Background(), schema.ClassName(className)).shards.Load(expectedShardName)
 		expectedCounterPath, _ := filepath.Rel(testShd.Index().Config.RootPath, testShd.Counter().FileName())
 		expectedCounter, err := os.ReadFile(testShd.Counter().FileName())
 		require.Nil(t, err)
```

**File**: `adapters/repos/db/backup_test.go` (modified, +1/-1)
```diff
@@ -1625,7 +1625,7 @@ func backupTestDBWithLoadedShards(t *testing.T, classNames []string, state *shar
 	db := openTestDatabase(t, t.TempDir(), state, monitoring.GetMetrics(), nil, nil, classes...)
 	t.Cleanup(func() { require.NoError(t, db.Shutdown(context.Background())) })
 	for _, className := range classNames {
-		idx := db.GetIndex(schema.ClassName(className))
+		idx := db.GetIndex(context.Background(), schema.ClassName(className))
 		require.NotNil(t, idx)
 		for _, name := range state.AllPhysicalShards() {
 			require.NoError(t, idx.LoadLocalShardForTenantAdd(context.Background(), name))
```

**File**: `adapters/repos/db/batch.go` (modified, +1/-1)
```diff
@@ -204,7 +204,7 @@ func (db *DB) BatchDeleteObjects(ctx context.Context, params objects.BatchDelete
 	start := time.Now()
 	// get index for a given class
 	className := params.ClassName
-	idx := db.GetIndex(className)
+	idx := db.GetIndex(ctx, className)
 	if idx == nil {
 		return objects.BatchDeleteResult{}, errors.Errorf("cannot find index for class %v", className)
 	}
```

**File**: `adapters/repos/db/batch_delete_limit_integration_test.go` (modified, +3/-3)
```diff
@@ -397,7 +397,7 @@ func shardsAtTheResolveLimit(t *testing.T, repo *DB, className string, limit int
 	perShard := perShardResolveLimit(limit)
 	require.Positive(t, perShard, "an uncapped resolve caps no shard")
 
-	index := repo.GetIndex(schema.ClassName(className))
+	index := repo.GetIndex(context.Background(), schema.ClassName(className))
 	require.NotNil(t, index)
 
 	atLimit := 0
@@ -864,7 +864,7 @@ func TestObjectsTTLSweepResolvesPastDeadDocIDs(t *testing.T) {
 			repo = newTTLRepo()
 			t.Cleanup(func() { require.NoError(t, repo.Shutdown(context.Background())) })
 
-			index := repo.GetIndex(schema.ClassName(batchDeleteTTLClassName))
+			index := repo.GetIndex(context.Background(), schema.ClassName(batchDeleteTTLClassName))
 			require.NotNil(t, index)
 			logger, ok := repo.logger.(*logrus.Logger)
 			require.True(t, ok, "the test DB logs through a *logrus.Logger")
@@ -1102,7 +1102,7 @@ func corruptObjectRow(t *testing.T, repo *DB, className string, id strfmt.UUID)
 func loadedShard(t *testing.T, repo *DB, className string) *Shard {
 	t.Helper()
 
-	idx := repo.GetIndex(schema.ClassName(className))
+	idx := repo.GetIndex(context.Background(), schema.ClassName(className))
 	require.NotNil(t, idx)
 
 	var found *Shard
```

**File**: `adapters/repos/db/batch_integration_test.go` (modified, +1/-1)
```diff
@@ -1566,7 +1566,7 @@ func testBatchDeleteObjectsJourney(repo *DB, queryMaximumResults int64) func(t *
 func storedObjectCount(t *testing.T, repo *DB, className string) int {
 	t.Helper()
 
-	index := repo.GetIndex(schema.ClassName(className))
+	index := repo.GetIndex(context.Background(), schema.ClassName(className))
 	require.NotNil(t, index)
 
 	stored := 0
```

**File**: `adapters/repos/db/bm25_block_memtable_prune_test.go` (modified, +1/-1)
```diff
@@ -184,7 +184,7 @@ func setupSingleTextClass(t *testing.T, repo *DB, schemaGetter *fakeSchemaGetter
 	migrator := NewMigrator(repo, logger, "node1")
 	migrator.AddClass(context.Background(), class)
 
-	idx := repo.GetIndex(schema.ClassName(className))
+	idx := repo.GetIndex(context.Background(), schema.ClassName(className))
 	require.NotNil(t, idx)
 	var shard ShardLike
 	require.NoError(t, idx.ForEachShard(func(_ string, s ShardLike) error {
```

---

### Incident Patch 2: `6f960c62` (2026-12-01)
**Commit Message**: fix(db): a sorted class-less list skips a class a delete took out

Review on #14109: validateSort ran before the class-less list's guard and
read the schema again, under indexLock. A class a delete had taken out of
the schema, before its index was dropped, failed the whole sorted list
with "class does not exist in schema", even for a sort by an internal
property.

The list now reads each class once, leaves out classes already gone, and
validates the sort against that same snapshot before it scans it.

**File**: `adapters/repos/db/lookups_without_class_test.go` (modified, +58/-25)
```diff
@@ -31,6 +31,7 @@ import (
 	enthnsw "github.com/weaviate/weaviate/entities/vectorindex/hnsw"
 	"github.com/weaviate/weaviate/usecases/monitoring"
 	"github.com/weaviate/weaviate/usecases/namespaces"
+	schemaUC "github.com/weaviate/weaviate/usecases/schema"
 )
 
 // TestLookupsWithoutClass pins that a lookup naming no collection searches
@@ -153,17 +154,20 @@ func TestObjectSearchWithoutClassRunsOutsideIndexLock(t *testing.T) {
 	assert.Equal(t, int64(len(classes)), probe.reads.Load())
 }
 
-// TestObjectSearchWithoutClassDuringADelete pins that the list, which walks a
-// copy of the index map, leaves out a collection whose delete has begun.
+// TestObjectSearchWithoutClassDuringADelete pins that the list, sorted or not,
+// which walks a copy of the index map, leaves out a collection whose delete
+// has begun.
 func TestObjectSearchWithoutClassDuringADelete(t *testing.T) {
 	unreadable := func(t *testing.T, idx *Index) {
 		wrapShards(t, idx, func(s ShardLike) ShardLike { return unreadableShard{s} })
 	}
 	cases := []struct {
-		name    string
-		second  func(t *testing.T, idx *Index)
-		want    []string
-		wantErr error
+		name   string
+		second func(t *testing.T, idx *Index)
+		// leftNodeSchema also takes Second out of the DB's schema
+		leftNodeSchema bool
+		want           []string
+		wantErr        error
 	}{
 		{
 			name: "every collection is listed",
@@ -182,32 +186,61 @@ func TestObjectSearchWithoutClassDuringADelete(t *testing.T) {
 			second: func(_ *testing.T, idx *Index) { idx.getSchema = withoutClass{idx.getSchema} },
 			want:   []string{"First"},
 		},
+		{
+			// the sort was validated against the node's schema, not the collection's
+			name:           "a collection whose class left the node's schema too is left out",
+			second:         func(_ *testing.T, idx *Index) { idx.getSchema = withoutClass{idx.getSchema} },
+			leftNodeSchema: true,
+			want:           []string{"First"},
+		},
 		{
 			name:    "a collection that cannot be read fails the list",
 			second:  unreadable,
 			wantErr: errAlreadyShutdown,
 		},
 	}
-	for _, tc := range cases {
-		t.Run(tc.name, func(t *testing.T) {
-			db := listTestDB(t, "First", "Second")
-			if tc.second != nil {
-				tc.second(t, db.indices[indexID("Second")])
-			}
-
-			results, err := db.ObjectSearch(t.Context(), 0, 10, nil, nil, additional.Properties{}, "")
-			if tc.wantErr != nil {
-				require.ErrorIs(t, err, tc.wantErr)
-				return
-			}
-			require.NoError(t, err)
-			var got []string
-			for _, res := range results {
-				got = append(got, res.ClassName)
-			}
-			assert.ElementsMatch(t, tc.want, got)
-		})
+	sorts := map[string][]filters.Sort{
+		"unsorted":       nil,
+		"sorted by time": {{Path: []string{filters.InternalPropCreationTimeUnix}, Order: "asc"}},
+	}
+	for sortName, sort := range sorts {
+		for _, tc := range cases {
+			t.Run(sortName+"/"+tc.name, func(t *testing.T) {
+				db := listTestDB(t, "First", "Second")
+				if tc.second != nil {
+					tc.second(t, db.indices[indexID("Second")])
+				}
+				if tc.leftNodeSchema {
+					db.schemaGetter = withoutClassNamed{SchemaGetter: db.schemaGetter, name: "Second"}
+				}
+
+				results, err := db.ObjectSearch(t.Context(), 0, 10, nil, sort, additional.Properties{}, "")
+				if tc.wantErr != nil {
+					require.ErrorIs(t, err, tc.wantErr)
+					return
+				}
+				require.NoError(t, err)
+				var got []string
+				for _, res := range results {
+					got = append(got, res.ClassName)
+				}
+				assert.ElementsMatch(t, tc.want, got)
+			})
+		}
+	}
+}
+
+// withoutClassNamed is a schema that no longer holds the class name.
+type withoutClassNamed struct {
+	schemaUC.SchemaGetter
+	name string
+}
+
+func (s withoutClassNamed) ReadOnlyClass(name string) *models.Class {
+	if name == s.name {
+		return nil
 	}
+	return s.SchemaGetter.ReadOnlyClass(name)
 }
 
 type unreadableShard struct{ ShardLike }
```

**File**: `adapters/repos/db/search.go` (modified, +32/-15)
```diff
@@ -385,21 +385,18 @@ func (db *DB) objectSearch(ctx context.Context, offset, limit int,
 
 	var found []*storobj.Object
 
-	if err := db.validateSort(sort); err != nil {
+	// Not under indexLock: a remote read can wait on a lagging peer, and a
+	// queued collection create/drop then blocks every lookup on this node.
+	collections := db.listedCollections()
+	if err := validateSort(collections, sort); err != nil {
 		return nil, errors.Wrap(err, "search")
 	}
 
 	totalLimit := offset + limit
 	// TODO: Search in parallel, rather than sequentially or this will be
 	// painfully slow on large schemas
-	// Not under indexLock: a remote read can wait on a lagging peer, and a
-	// queued collection create/drop then blocks every lookup on this node.
-	for _, index := range db.copyIndices() {
-		class := index.getSchema.ReadOnlyClass(string(index.Config.ClassName))
-		if class == nil {
-			// a delete took the class out of the schema; the drop follows
-			continue
-		}
+	for _, c := range collections {
+		index, class := c.index, c.class
 		// TODO support all additional props
 		propsNames := make([]string, len(class.Properties))
 		for i, prop := range class.Properties {
@@ -481,18 +478,38 @@ func (db *DB) ResolveReferences(ctx context.Context, objs search.Results,
 	return res, nil
 }
 
-func (db *DB) validateSort(sort []filters.Sort) error {
+// listedCollection is a collection the class-less list reads, with its class
+// read once.
+type listedCollection struct {
+	index *Index
+	class *models.Class
+}
+
+// listedCollections reads each collection's class once, so a delete that lands
+// later cannot fail the list after its sort was validated. A collection whose
+// class already left the schema is left out: the drop follows.
+func (db *DB) listedCollections() []listedCollection {
+	indices := db.copyIndices()
+	collections := make([]listedCollection, 0, len(indices))
+	for _, index := range indices {
+		if class := index.getSchema.ReadOnlyClass(string(index.Config.ClassName)); class != nil {
+			collections = append(collections, listedCollection{index: index, class: class})
+		}
+	}
+	return collections
+}
+
+func validateSort(collections []listedCollection, sort []filters.Sort) error {
 	if len(sort) > 0 {
 		var errorMsgs []string
-		db.indexLock.RLock()
-		for _, index := range db.indices {
-			err := filters.ValidateSort(db.schemaGetter.ReadOnlyClass, index.Config.ClassName, sort)
+		for _, c := range collections {
+			getClass := func(string) *models.Class { return c.class }
+			err := filters.ValidateSort(getClass, c.index.Config.ClassName, sort)
 			if err != nil {
-				errorMsg := errors.Wrapf(err, "search index %s", index.ID()).Error()
+				errorMsg := errors.Wrapf(err, "search index %s", c.index.ID()).Error()
 				errorMsgs = append(errorMsgs, errorMsg)
 			}
 		}
-		db.indexLock.RUnlock()
 		if len(errorMsgs) > 0 {
 			return errors.Errorf("%s", strings.Join(errorMsgs, ", "))
 		}
```

---

### Incident Patch 3: `e2cb0c89` (2026-11-30)
**Commit Message**: fix(db): list objects without a class outside indexLock

objectSearch held db.indexLock across every collection's reads, remote
ones included. A collection create or delete queued for the write lock
then blocked every lookup on the node, the apply loop included, until a
slow peer answered. Walk copyIndices() as Exists, ObjectsByID and
MultiGet do, and leave out a collection being dropped.

**File**: `adapters/repos/db/crud_exists_test.go` (modified, +10/-0)
```diff
@@ -26,10 +26,12 @@ import (
 	"github.com/stretchr/testify/require"
 
 	"github.com/weaviate/weaviate/entities/additional"
+	"github.com/weaviate/weaviate/entities/filters"
 	"github.com/weaviate/weaviate/entities/models"
 	"github.com/weaviate/weaviate/entities/multi"
 	"github.com/weaviate/weaviate/entities/schema"
 	"github.com/weaviate/weaviate/entities/search"
+	"github.com/weaviate/weaviate/entities/searchparams"
 	"github.com/weaviate/weaviate/entities/storobj"
 	schemaUC "github.com/weaviate/weaviate/usecases/schema"
 )
@@ -438,6 +440,14 @@ func (s lockProbeShard) ObjectByID(ctx context.Context, id strfmt.UUID,
 	return s.ShardLike.ObjectByID(ctx, id, props, addl)
 }
 
+func (s lockProbeShard) ObjectSearch(ctx context.Context, limit int, filters *filters.LocalFilter,
+	keywordRanking *searchparams.KeywordRanking, sort []filters.Sort, cursor *filters.Cursor,
+	addl additional.Properties, properties []string,
+) ([]*storobj.Object, []float32, error) {
+	s.probe.check()
+	return s.ShardLike.ObjectSearch(ctx, limit, filters, keywordRanking, sort, cursor, addl, properties)
+}
+
 func (s lockProbeShard) MultiObjectByID(ctx context.Context, query []multi.Identifier) ([]*storobj.Object, error) {
 	s.probe.check()
 	return s.ShardLike.MultiObjectByID(ctx, query)
```

**File**: `adapters/repos/db/lookups_without_class_test.go` (modified, +111/-0)
```diff
@@ -16,14 +16,18 @@ import (
 	"testing"
 
 	"github.com/go-openapi/strfmt"
+	"github.com/google/uuid"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/mock"
 	"github.com/stretchr/testify/require"
 
 	"github.com/weaviate/weaviate/cluster/proto/api"
 	"github.com/weaviate/weaviate/entities/additional"
+	"github.com/weaviate/weaviate/entities/filters"
 	"github.com/weaviate/weaviate/entities/models"
 	"github.com/weaviate/weaviate/entities/search"
+	"github.com/weaviate/weaviate/entities/searchparams"
+	"github.com/weaviate/weaviate/entities/storobj"
 	enthnsw "github.com/weaviate/weaviate/entities/vectorindex/hnsw"
 	"github.com/weaviate/weaviate/usecases/monitoring"
 	"github.com/weaviate/weaviate/usecases/namespaces"
@@ -101,3 +105,110 @@ func TestLookupsWithoutClass(t *testing.T) {
 		})
 	}
 }
+
+// listTestDB holds one object in each of the given collections.
+func listTestDB(t *testing.T, classes ...string) *DB {
+	t.Helper()
+	var classModels []*models.Class
+	for _, name := range classes {
+		classModels = append(classModels, &models.Class{
+			Class:               name,
+			VectorIndexConfig:   enthnsw.NewDefaultUserConfig(),
+			InvertedIndexConfig: invertedConfig(),
+		})
+	}
+	db := createTestDatabaseWithClass(t, monitoring.GetMetrics(), classModels...)
+	for _, name := range classes {
+		require.NoError(t, db.PutObject(t.Context(), &models.Object{Class: name, ID: strfmt.UUID(uuid.NewString())},
+			[]float32{1, 0, 0}, nil, nil, nil, 0))
+	}
+	return db
+}
+
+// wrapShards replaces every shard of the collection with wrap(shard).
+func wrapShards(t *testing.T, idx *Index, wrap func(ShardLike) ShardLike) {
+	t.Helper()
+	var names []string
+	require.NoError(t, idx.ForEachShard(func(name string, _ ShardLike) error {
+		names = append(names, name)
+		return nil
+	}))
+	for _, name := range names {
+		idx.shards.Store(name, wrap(idx.shards.Load(name)))
+	}
+}
+
+// A remote read can wait on a lagging peer, so the list must not hold indexLock.
+func TestObjectSearchWithoutClassRunsOutsideIndexLock(t *testing.T) {
+	classes := []string{"First", "Second", "Third"}
+	db := listTestDB(t, classes...)
+	probe := &indexLockProbe{t: t, db: db}
+	for _, idx := range db.copyIndices() {
+		wrapShards(t, idx, func(s ShardLike) ShardLike { return lockProbeShard{ShardLike: s, probe: probe} })
+	}
+
+	results, err := db.ObjectSearch(t.Context(), 0, 10, nil, nil, additional.Properties{}, "")
+	require.NoError(t, err)
+	assert.Len(t, results, len(classes))
+	assert.Equal(t, int64(len(classes)), probe.reads.Load())
+}
+
+// TestObjectSearchWithoutClassDuringADelete pins that the list, which walks a
+// copy of the index map, leaves out a collection whose delete has begun.
+func TestObjectSearchWithoutClassDuringADelete(t *testing.T) {
+	unreadable := func(t *testing.T, idx *Index) {
+		wrapShards(t, idx, func(s ShardLike) ShardLike { return unreadableShard{s} })
+	}
+	cases := []struct {
+		name    string
+		second  func(t *testing.T, idx *Index)
+		want    []string
+		wantErr error
+	}{
+		{
+			name: "every collection is listed",
+			want: []string{"First", "Second"},
+		},
+		{
+			name: "a collection being dropped is left out",
+			second: func(t *testing.T, idx *Index) {
+				unreadable(t, idx)
+				idx.signalCloseRequested(errIndexDropped)
+			},
+			want: []string{"First"},
+		},
+		{
+			name:    "a collection that cannot be read fails the list",
+			second:  unreadable,
+			wantErr: errAlreadyShutdown,
+		},
+	}
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			db := listTestDB(t, "First", "Second")
+			if tc.second != nil {
+				tc.second(t, db.indices[indexID("Second")])
+			}
+
+			results, err := db.ObjectSearch(t.Context(), 0, 10, nil, nil, additional.Properties{}, "")
+			if tc.wantErr != nil {
+				require.ErrorIs(t, err, tc.wantErr)
+				return
+			}
+			require.NoError(t, err)
+			var got []string
+			for _, res := range results {
+				got = append(got, res.ClassName)
+			}
+			assert.ElementsMatch(t, tc.want, got)
+		})
+	}
+}
+
+type unreadableShard struct{ ShardLike }
+
+func (unreadableShard) ObjectSearch(context.Context, int, *filters.LocalFilter, *searchparams.KeywordRanking,
+	[]filters.Sort, *filters.Cursor, additional.Properties, []string,
+) ([]*storobj.Object, []float32, error) {
+	return nil, nil, errAlreadyShutdown
+}
```

**File**: `adapters/repos/db/search.go` (modified, +35/-39)
```diff
@@ -392,50 +392,46 @@ func (db *DB) objectSearch(ctx context.Context, offset, limit int,
 	totalLimit := offset + limit
 	// TODO: Search in parallel, rather than sequentially or this will be
 	// painfully slow on large schemas
-	// wrapped in func to unlock mutex within defer
-	if err := func() error {
-		db.indexLock.RLock()
-		defer db.indexLock.RUnlock()
-
-		for _, index := range db.indices {
-			// TODO support all additional props
-			props := index.getSchema.ReadOnlyClass(string(index.Config.ClassName)).Properties
-			propsNames := make([]string, len(props))
-			for i, prop := range props {
-				propsNames[i] = prop.Name
-			}
+	// Not under indexLock: a remote read can wait on a lagging peer, and a
+	// queued collection create/drop then blocks every lookup on this node.
+	for _, index := range db.copyIndices() {
+		// TODO support all additional props
+		props := index.getSchema.ReadOnlyClass(string(index.Config.ClassName)).Properties
+		propsNames := make([]string, len(props))
+		for i, prop := range props {
+			propsNames[i] = prop.Name
+		}
 
-			res, _, err := index.objectSearch(ctx, totalLimit,
-				filters, nil, sort, nil, additional, nil, tenant, 0, propsNames)
-			if err != nil {
-				// Multi tenancy specific errors
-				if errors.As(err, &objects.ErrMultiTenancy{}) {
-					// validation failed (either MT class without tenant or non-MT class with tenant)
-					if strings.Contains(err.Error(), "has multi-tenancy enabled, but request was without tenant") ||
-						strings.Contains(err.Error(), "has multi-tenancy disabled, but request was with tenant") {
-						continue
-					}
-					// tenant not added to class
-					if strings.Contains(err.Error(), "no tenant found with key") {
-						continue
-					}
-					// tenant does belong to this class
-					if errors.Is(err, enterrors.ErrTenantNotFound) {
-						continue // tenant does belong to this class
-					}
+		res, _, err := index.objectSearch(ctx, totalLimit,
+			filters, nil, sort, nil, additional, nil, tenant, 0, propsNames)
+		if err != nil {
+			// Multi tenancy specific errors
+			if errors.As(err, &objects.ErrMultiTenancy{}) {
+				// validation failed (either MT class without tenant or non-MT class with tenant)
+				if strings.Contains(err.Error(), "has multi-tenancy enabled, but request was without tenant") ||
+					strings.Contains(err.Error(), "has multi-tenancy disabled, but request was with tenant") {
+					continue
+				}
+				// tenant not added to class
+				if strings.Contains(err.Error(), "no tenant found with key") {
+					continue
+				}
+				// tenant does belong to this class
+				if errors.Is(err, enterrors.ErrTenantNotFound) {
+					continue // tenant does belong to this class
 				}
-				return errors.Wrapf(err, "search index %s", index.ID())
 			}
-
-			found = append(found, res...)
-			if len(found) >= totalLimit {
-				// we are done
-				break
+			if ctx.Err() == nil && index.beingDropped() {
+				continue
 			}
+			return nil, errors.Wrapf(err, "search index %s", index.ID())
+		}
+
+		found = append(found, res...)
+		if len(found) >= totalLimit {
+			// we are done
+			break
 		}
-		return nil
-	}(); err != nil {
-		return nil, err
 	}
 
 	return db.getSearchResults(storobj.SearchResults(found, additional, tenant), offset, limit), nil
```

#### Recent Merged Pull Requests:
- **PR #14135** (2026-12-01): test(acceptance): stop asserting the transient drop-vector "none" marker (@antas-marcin)
- **PR #14132** (2026-12-01): Merge stable/v1.40 into stable/v1.41 (@antas-marcin)
- **PR #14123** (2026-12-01): Merge stable/v1.39 into stable/v1.40 (@antas-marcin)
- **PR #14121** (2026-12-01): Merge stable/v1.38 into stable/v1.39 (@antas-marcin)
- **PR #14120** (2026-12-01): fix(auth): stop reading request bodies when looking up bearer tokens (@antas-marcin)
- **PR #14118** (2026-12-01): Use OIDC to pull from and push to Dockerhub (@dirkkul)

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

## X. db): GetIndex waits on the caller's context, never inside the apply loop

**RULE**:
When implementing operations in `adapters/handlers/rest/handlers_debug.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in weaviate/weaviate. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4250042e`: db): GetIndex waits on the caller's context, never inside the apply loop. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `adapters/handlers/rest/handlers_debug.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			idx := appState.DB.GetIndex(context.Background(), name)
		idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
		idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
		idx := appState.DB.GetIndex(context.Background(), name)
		idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
		idx := appState.DB.GetIndex(r.Context(), className)
			idx := appState.DB.GetIndex(r.Context(), schema.ClassName(colName))
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			idx := appState.DB.GetIndex(name)
		idx := appState.DB.GetIndex(schema.ClassName(colName))
		idx := appState.DB.GetIndex(schema.ClassName(colName))
		idx := appState.DB.GetIndex(name)
		idx := appState.DB.GetIndex(schema.ClassName(colName))
		idx := appState.DB.GetIndex(className)
			idx := appState.DB.GetIndex(schema.ClassName(colName))
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4250042e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
