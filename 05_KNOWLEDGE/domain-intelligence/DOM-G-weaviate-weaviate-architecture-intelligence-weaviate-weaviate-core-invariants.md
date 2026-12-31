# Domain G — Architecture Intelligence: Architecture Intelligence: weaviate/weaviate Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "weaviate/weaviate",
  "source_url": "https://github.com/weaviate/weaviate",
  "source_version": "4c7c2a8c",
  "license": "NOASSERTION",
  "timestamp": "2026-12-31T03:11:30.147Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-weaviate-weaviate",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [weaviate/weaviate](https://github.com/weaviate/weaviate) (Revision: `4c7c2a8c`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-31T03:11:30.147Z`  
> **Learning ID**: `learn-github-weaviate-weaviate`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 80%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from weaviate/weaviate:

# Forensic Learning Record (Deep Inspection): weaviate/weaviate

> **Canonical Artifact**: `07_PROJECT_LEARNING/weaviate-weaviate-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/weaviate/weaviate](https://github.com/weaviate/weaviate))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-31T03:11:28.755Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `weaviate/weaviate`
- **Description**: Weaviate is an open-source vector database that stores both objects and vectors, allowing for the combination of vector search with structured filtering with the fault tolerance and scalability of a cloud-native database​.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: pyproject.toml, go.mod, README.md, Dockerfile
- **Stars / Engagement**: 17023 stars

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
			var reply *pb.BatchObjectsReply
			err := enterrors.RunRecovered(w.logger, func() (err error) {
				reply, err = w.batcher.BatchObjects(ctx, &pb.BatchObjectsRequest{
					Objects:          subBatch,
					ConsistencyLevel: cl,
				})
				return err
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
			outer := outerIdx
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
- **Issue #14184** (2026-12-18): **ref2vec-centroid: vector isn't updated when references are added in a batch**
  *Symptoms*: ### How to reproduce this bug?  1. Start Weaviate:  ```bash docker run -d --name weaviate-repro -p 8080:8080 -p 50051:50051 \   -e AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED=true \   -e PERSISTENCE_DATA_PATH=/var/lib/weaviate \   -e CLUSTER_HOSTNAME=node1 \   -e ENABLE_MODULES=ref2vec-centroid \   cr.weaviate.io/semitechnologies/weaviate:1.41.0 ```  2. Save this as `ref2vec.py`:  ```python import time  import weaviate from weaviate.classes.config import Configure, ReferenceProperty from weaviate.classes.data import DataReference  with weaviate.connect_to_local() as client:     client.collections.delete(["Viewer", "Video"])     videos = client.collections.create("Video", vector_config=Configure.Vectors.self_provided())     viewers = client.collections.create(         "Viewer",         references=[ReferenceProperty(name="watched", target_collection="Video")],         vectorizer_config=Configure.Vectorizer.ref2vec_centroid(reference_properties=["watched"]),     )     a = videos.data.insert({}, vector=[1.0, 0.0])     b = videos.data.insert({}, vector=[0.0, 1.0])      def show(label, viewer):         time.sleep(1)         o = viewers.query.fetch_object_by_id(viewer, include_vector=True, return_references=weaviate.classes.query.QueryReference(link_on="watched"))         print(f"{label}: {len(o.references['watched'].objects)} references, vector {o.vector}")      viewer = viewers.data.insert({}, references={"watched": [a, b]})     show("insert with references", viewer)      viewer = vie

- **Issue #14114** (2026-12-01): **`sum(vector)` accumulates in float32 and silently loses small addends, while `avg(vector)` (float8 state) is correct on the same input**
  *Symptoms*: ### How to reproduce this bug?  ```sql WITH rows AS (     SELECT '[100000000]'::vector AS v     UNION ALL     SELECT '[1]'::vector FROM generate_series(1, 100) ) SELECT sum(v)::text AS sum_result,        (avg(v) * '[101]'::vector)::text AS avg_times_101 FROM rows; ```  Actual (pgvector 0.8.7, sequential scan):  | sum_result | avg_times_101 | |---|---| | `[1e+08]` | `[1.00000096e+08]` |  The true sum is `100000100`. **Every one of the 100 addends of magnitude 1 vanished** from `sum`, while `avg` (×101) is correct to float4 precision. A second shape shows the absorption threshold: with a running total of `16777216 = 2^24`, ten addends of `0.5` are lost entirely:  ```sql WITH rows AS (     SELECT '[16777216]'::vector AS v     UNION ALL     SELECT '[0.5]'::vector FROM generate_series(1, 10) ) SELECT sum(v)::text AS sum_result,        (avg(v) * '[11]'::vector)::text AS avg_times_11 FROM rows; -- sum = [1.6777216e+07], true value 16777221; avg * 11 = [16777220] (correct to float4) ```  The two aggregates disagree because they accumulate at different precisions on the same data — one of them must be wrong, and it is `sum`.  ### What is the expected behavior?  `sum` over vectors should not silently drop input rows. Either accumulate in `float8[]` (like `vector_accum` already does for `avg`, and like `halfvec_accum` does for `avg(halfvec)`), or document the float32 absorption behavior explicitly. At minimum, `sum` and `avg * n` should not contradict each other on data where the differ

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

### Incident Patch 1: `e4239eb7` (2026-12-30)
**Commit Message**: Merge pull request #14411 from weaviate/fix/nodes-status-pin-shard

Read node status off the live shard without a pin or a shard lock

**File**: `adapters/repos/db/index.go` (modified, +0/-4)
```diff
@@ -4074,11 +4074,7 @@ func (i *Index) getLoadedShard(shardName string) (shard ShardLike, release func(
 	if i.closed {
 		return nil, func() {}, fmt.Errorf("local shard %q: %w", shardName, errAlreadyShutdown)
 	}
-	return i.getLoadedShardCloseLocked(shardName)
-}
 
-// getLoadedShardCloseLocked is getLoadedShard for a caller already holding closeLock.RLock with i.closed checked; re-taking the RLock deadlocks behind a queued writer.
-func (i *Index) getLoadedShardCloseLocked(shardName string) (shard ShardLike, release func(), err error) {
 	i.shardCreateLocks.RLock(shardName)
 	defer i.shardCreateLocks.RUnlock(shardName)
 
```

**File**: `adapters/repos/db/nodes.go` (modified, +106/-77)
```diff
@@ -15,6 +15,7 @@ import (
 	"context"
 	"fmt"
 	"maps"
+	"runtime"
 	"slices"
 	"sort"
 
@@ -306,7 +307,6 @@ func (i *Index) getShardsNodeStatus(ctx context.Context,
 
 	// the state is read once the shard list is fixed, so a shard created while
 	// the scan runs is left out instead of reported with a guessed replica count
-	className := i.Config.ClassName.String()
 	replicationFactor, replicaCounts := i.readReplicationDetails()
 	replicaCountOf := func(name string) int64 {
 		if count, ok := replicaCounts[name]; ok {
@@ -321,41 +321,48 @@ func (i *Index) getShardsNodeStatus(ctx context.Context,
 		if ctx.Err() != nil {
 			return totalCount, shardCount, context.Cause(ctx)
 		}
-		shard := shards[name]
-
-		// Report RECOVERING without forcing a load.
-		if rec, ok := shard.(*RecoveringShard); ok && rec.IsRecovering() {
-			shardStatus := &models.NodeShardStatus{
-				Name:                 name,
-				Class:                className,
-				VectorIndexingStatus: storagestate.StatusRecovering.String(),
-				Loaded:               false,
-				ReplicationFactor:    replicationFactor,
-				NumberOfReplicas:     replicaCountOf(name),
-			}
-			*status = append(*status, shardStatus)
-			shardCount++
-			continue
-		}
-
-		shardStatus, objectCount := i.shardNodeStatus(ctx, name, shard, replicationFactor, replicaCountOf(name))
+		shardStatus, objectCount := i.shardNodeStatus(ctx, name, shards[name], replicationFactor, replicaCountOf(name))
 		totalCount += objectCount
 		*status = append(*status, shardStatus)
 		shardCount++
 	}
 	return totalCount, shardCount, nil
 }
 
-// shardNodeStatus reports one shard without loading it; a cold lazy shard is
-// reported unloaded, and objectCount counts only a loaded shard's objects.
+// shardNodeStatus reports one shard from the loaded *Shard behind its map entry; it takes no create lock, load mutex or pin.
 func (i *Index) shardNodeStatus(ctx context.Context, name string, shard ShardLike,
 	replicationFactor, replicas int64,
 ) (status *models.NodeShardStatus, objectCount int64) {
-	shard, release, cold := i.resolveNodeStatusShard(name, shard, replicationFactor, replicas)
-	defer release()
+	entry, live := i.nodeStatusShard(name, shard)
+	// An unload still deciding moves its shut shard on to a teardown or back to open, so the read waits for that until cancelled.
+	for live != nil {
+		if status, ok := i.loadedShardNodeStatus(ctx, name, live, replicationFactor, replicas); ok {
+			return status, status.ObjectCount
+		}
+		if ctx.Err() != nil || !shutByDecidingUnload(entry, live) {
+			break
+		}
+		runtime.Gosched()
+		entry, live = i.nodeStatusShard(name, shard)
+	}
+	status = i.coldShardNodeStatus(name, entry, replicationFactor, replicas)
+	return status, status.ObjectCount
+}
 
-	if cold != nil {
-		return cold, cold.ObjectCount
+// shutByDecidingUnload reports a shard shut by an unload still deciding, whose phase moves to Tearing next or back to None on any other exit.
+func shutByDecidingUnload(entry, live ShardLike) bool {
+	inner, isShard := live.(*Shard)
+	lazy, isLazy := asLazyLoadShard(entry)
+	return isShard && isLazy && inner.shut.Load() && lazy.unloadPhase.Load() == unloadPhaseDeciding
+}
+
+// loadedShardNodeStatus reads a loaded shard and takes no create lock, load mutex or pin; ok is false once its teardown or drop started.
+func (i *Index) loadedShardNodeStatus(ctx context.Context, name string, shard ShardLike,
+	replicationFactor, replicas int64,
+) (status *models.NodeShardStatus, ok bool) {
+	inner, isShard := shard.(*Shard)
+	if isShard && inner.shutOrDropRequested() {
+		return nil, false
 	}
 
 	count, err := shard.ObjectCountAsync(ctx)
@@ -374,7 +381,7 @@ func (i *Index) shardNodeStatus(ctx context.Context, name string, shard ShardLik
 		return nil
 	})
 
-	return &models.NodeShardStatus{
+	status = &models.NodeShardStatus{
 		Name:                   name,
 		Class:                  i.Config.ClassName.String(),
 		ObjectCount:            count,
@@ -385,67 +392,75 @@ func (i *Index) shardNodeStatus(ctx context.Context, name string, shard ShardLik
 		AsyncReplicationStatus: shard.getAsyncReplicationStats(ctx),
 		ReplicationFactor:      replicationFactor,
 		NumberOfReplicas:       replicas,
-	}, count
+	}
+	// Both flags only go true, so a shard still open here was open for every read above.
+	if isShard && inner.shutOrDropRequested() {
+		return nil, false
+	}
+	return status, true
 }
 
-// resolveNodeStatusShard is nodeStatusShard that reports a shard to report as unloaded in cold, and
-// resolves again when the shard loaded meanwhile, as a reload clears the saved figures once it publishes.
-func (i *Index) resolveNodeStatusShard(name string, shard ShardLike, replicationFactor, replicas int64,
-) (resolved ShardLike, release func(), cold *models.NodeShardStatus) {
-	for attempt := 1; ; attempt++ {
-		resolved, release, loaded := i.nodeStatusShard(name, shard)
-		if loaded {
-			return resolved, release, nil
-		}
-		status, stable := i.coldShardNodeSt
```

**File**: `adapters/repos/db/nodes_status_read_test.go` (added, +314/-0)
```diff
@@ -0,0 +1,314 @@
+//                           _       _
+// __      _____  __ ___   ___  __ _| |_ ___
+// \ \ /\ / / _ \/ _` \ \ / / |/ _` | __/ _ \
+//  \ V  V /  __/ (_| |\ V /| | (_| | ||  __/
+//   \_/\_/ \___|\__,_| \_/ |_|\__,_|\__\___|
+//
+//  Copyright © 2016 - 2026 Weaviate B.V. All rights reserved.
+//
+//  CONTACT: hello@weaviate.io
+//
+
+package db
+
+import (
+	"context"
+	"sync"
+	"sync/atomic"
+	"testing"
+
+	"github.com/prometheus/client_golang/prometheus"
+	"github.com/stretchr/testify/require"
+
+	enterrors "github.com/weaviate/weaviate/entities/errors"
+	"github.com/weaviate/weaviate/entities/loadlimiter"
+	"github.com/weaviate/weaviate/entities/models"
+	"github.com/weaviate/weaviate/entities/schema"
+	"github.com/weaviate/weaviate/entities/storagestate"
+	dynamicent "github.com/weaviate/weaviate/entities/vectorindex/dynamic"
+)
+
+// compressedProbe runs onCompressed whenever a status read asks the index whether it is compressed.
+type compressedProbe struct {
+	VectorIndex
+	onCompressed func()
+}
+
+func (p compressedProbe) Compressed() bool {
+	p.onCompressed()
+	return p.VectorIndex.Compressed()
+}
+
+// loadedInner loads shard and returns the *Shard a status read works on.
+func loadedInner(t *testing.T, shard ShardLike) *Shard {
+	t.Helper()
+	lazy, ok := shard.(*LazyLoadShard)
+	if !ok {
+		return shard.(*Shard)
+	}
+	_, _, err := lazy.loadIfCold(testCtx())
+	require.NoError(t, err)
+	return lazy.currentShard()
+}
+
+// statusShardConfig is one way an index holds its shards.
+type statusShardConfig struct {
+	name            string
+	lazy, collector bool
+}
+
+var statusShardConfigs = []statusShardConfig{
+	{name: "bare shard"},
+	{name: "lazy shard, collector off", lazy: true},
+	{name: "lazy shard, collector on", lazy: true, collector: true},
+}
+
+// nodeStatusFixture returns the only shard of an index built as c says, cold when lazy, with a dynamic vector index compressed at load if asked.
+func nodeStatusFixture(t *testing.T, c statusShardConfig, compressed bool) (*Index, string, ShardLike) {
+	t.Helper()
+	opts := []func(*Config){func(cfg *Config) {
+		cfg.EnableLazyLoadShards = boolPtr(c.lazy)
+		cfg.AsyncIndexingEnabled = compressed
+	}}
+	if c.collector {
+		opts = append(opts, withShardUnloader(newFakeShardUnloader()))
+	}
+	state := singleShardState()
+	repo, migrator, schemaGetter := newLazyLoadRepo(t, state, opts...)
+	t.Cleanup(func() { require.NoError(t, repo.Shutdown(context.Background())) })
+	class := newClassWithWarmProp("StatusPin")
+	if compressed {
+		uc := dynamicent.NewDefaultUserConfig()
+		uc.FlatUC.BQ.Enabled = true
+		class.VectorIndexType, class.VectorIndexConfig = "dynamic", uc
+	}
+	require.NoError(t, migrator.AddClass(testCtx(), class))
+	schemaGetter.schema = schema.Schema{Objects: &models.Schema{Classes: []*models.Class{class}}}
+	index := repo.GetIndex(testCtx(), schema.ClassName(class.Class))
+	name := state.AllPhysicalShards()[0]
+	return index, name, index.shards.Load(name)
+}
+
+func TestShardNodeStatusNeverWaits(t *testing.T) {
+	parkLoad := func(t *testing.T, _ *Index, _ string, lazy *LazyLoadShard) func() {
+		permit := loadlimiter.NewLoadLimiter(prometheus.NewRegistry(), "status_pin", 1)
+		require.NoError(t, permit.Acquire(context.Background()))
+		lazy.shardLoadLimiter = permit
+		done := make(chan error, 1)
+		enterrors.GoWrapper(func() {
+			_, _, err := lazy.loadIfCold(context.Background())
+			done <- err
+		}, lazy.shardOpts.index.logger)
+		awaitGoroutines(1, "(*LoadLimiter).Acquire(", "db.TestShardNodeStatusNeverWaits.func")
+		return func() {
+			permit.Release()
+			require.NoError(t, <-done)
+		}
+	}
+	for _, tt := range []struct {
+		name                                       string
+		cold, recovering, listedBefore, compressed bool
+		hold                                       func(t *testing.T, index *Index, name string, lazy *LazyLoadShard) func()
+		wantCompressed                             bool
+		want                                       storagestate.Status
+	}{
+		{
+			name: "create lock held on a loaded shard", want: storagestate.StatusReady,
+			hold: func(t *testing.T, index *Index, name string, _ *LazyLoadShard) func() {
+				index.shardCreateLocks.Lock(name)
+				return func() { index.shardCreateLocks.Unlock(name) }
+			},
+		},
+		{
+			name: "compressed dynamic index with its lock free on a loaded shard", compressed: true,
+			wantCompressed: true, want: storagestate.StatusReady,
+			hold: func(*testing.T, *Index, string, *LazyLoadShard) func() { return func() {} },
+		},
+		{
+			name: "compressed dynamic index write lock held on a loaded shard", compressed: true,
+			want: storagestate.StatusReady,
+			hold: func(t *testing.T, index *Index, name string, _ *LazyLoadShard) func() {
+				var locker sync.Locker
+				require.NoError(t, loadedInner(t, index.shards.Load(name)).ForEachVectorIndex(func(_ string, v VectorIndex) error {
+					locker = v.(sync.Locker)
+					return nil
+				}))
+				locker.Lock()
+
```

**File**: `adapters/repos/db/nodes_test.go` (modified, +0/-82)
```diff
@@ -16,9 +16,7 @@ import (
 	"errors"
 	"fmt"
 	"net/http"
-	"runtime"
 	"slices"
-	"strings"
 	"sync"
 	"sync/atomic"
 	"testing"
@@ -920,83 +918,3 @@ func TestGetOneNodeStatusSendsTheLocalClassVersion(t *testing.T) {
 		})
 	}
 }
-
-func TestNodeStatusScanDoesNotDeadlockAPendingCloseLockWriter(t *testing.T) {
-	repo, migrator, schemaGetter := newLazyLoadRepo(t, multiShardState(), withShardUnloader(newFakeShardUnloader()))
-	selector, ok := repo.nodeSelector.(*cluster.MockNodeSelector)
-	require.True(t, ok)
-	selector.EXPECT().ClusterHealthScore().Return(0).Maybe()
-	var deadlocked atomic.Bool
-	t.Cleanup(func() {
-		if !deadlocked.Load() {
-			require.NoError(t, repo.Shutdown(context.Background()))
-		}
-	})
-	class := newClassWithWarmProp("NodesCloseLock")
-	require.NoError(t, migrator.AddClass(testCtx(), class))
-	schemaGetter.schema = schema.Schema{Objects: &models.Schema{Classes: []*models.Class{class}}}
-	idx := repo.GetIndex(testCtx(), schema.ClassName(class.Class))
-	var names []string
-	require.NoError(t, idx.shards.Range(func(name string, _ ShardLike) error {
-		_, release, err := idx.GetShard(testCtx(), name)
-		release()
-		names = append(names, name)
-		return err
-	}))
-	slices.Sort(names)
-	require.Greater(t, len(names), 1)
-
-	idx.shardCreateLocks.Lock(names[0])
-	var unlock sync.Once
-	release := func() { unlock.Do(func() { idx.shardCreateLocks.Unlock(names[0]) }) }
-	defer release()
-	scanDone, writeDone := make(chan error, 1), make(chan error, 1)
-	enterrors.GoWrapper(func() {
-		_, err := repo.LocalNodeStatus(testCtx(), "", "", verbosity.OutputVerbose)
-		scanDone <- err
-	}, idx.logger)
-	require.Eventually(t, func() bool {
-		return goroutineParkedIn("(*Index).nodeStatusShard(", "(*KeyRWLocker).RLock(")
-	}, 10*time.Second, time.Millisecond)
-	enterrors.GoWrapper(func() {
-		idx.closeLock.Lock()
-		defer idx.closeLock.Unlock()
-		writeDone <- nil
-	}, idx.logger)
-	require.Eventually(t, func() bool {
-		if idx.closeLock.TryRLock() {
-			idx.closeLock.RUnlock()
-			return false
-		}
-		return true
-	}, 10*time.Second, time.Millisecond)
-
-	release()
-	for name, done := range map[string]chan error{"scan": scanDone, "writer": writeDone} {
-		select {
-		case err := <-done:
-			require.NoError(t, err, name)
-		case <-time.After(10 * time.Second):
-			deadlocked.Store(true)
-			t.Fatalf("%s deadlocked on closeLock", name)
-		}
-	}
-}
-
-func goroutineParkedIn(frames ...string) bool {
-	buf := make([]byte, 1<<22)
-	n := runtime.Stack(buf, true)
-	for ; n == len(buf); n = runtime.Stack(buf, true) {
-		buf = make([]byte, 2*len(buf))
-	}
-	for _, g := range strings.Split(string(buf[:n]), "\n\n") {
-		parked := true
-		for _, frame := range frames {
-			parked = parked && strings.Contains(g, frame)
-		}
-		if parked {
-			return true
-		}
-	}
-	return false
-}
```

**File**: `adapters/repos/db/shard_lazyloader_coldstatus_test.go` (modified, +0/-6)
```diff
@@ -291,12 +291,6 @@ func TestIdleUnloadedShardReportsTheSavedStatusAcrossAReload(t *testing.T) {
 			require.NoError(t, err)
 			require.Equal(t, cold.Local, local)
 		}},
-		{name: "a node status that read the shard unloaded reports it once reloaded", run: func(t *testing.T, f *unloadFixture, cold statusSurfaces) {
-			forceLoad(t, f)
-			_, stable := f.index.coldShardNodeStatus(f.name, f.lazy, 1, 1)
-			require.False(t, stable, "a shard loaded since it read as unloaded is resolved again")
-			require.Equal(t, cold, readStatusSurfaces(t, f))
-		}},
 		{name: "a later load forgets the saved status", run: func(t *testing.T, f *unloadFixture, _ statusSurfaces) {
 			forceLoad(t, f)
 			setManualStatus(storagestate.StatusReady)(t, f)
```

**File**: `adapters/repos/db/shard_lazyloader_reload_test.go` (modified, +2/-5)
```diff
@@ -178,11 +178,8 @@ func (c *expiringContext) Err() error {
 	}
 }
 
-// Wait-reason headers of a goroutine dump, for a goroutine parked on a mutex.
-const (
-	parkedOnMutex   = "[sync.Mutex.Lock"
-	parkedOnRWRLock = "[sync.RWMutex.RLock"
-)
+// parkedOnMutex is the wait-reason header of a goroutine dump, for a goroutine parked on a mutex.
+const parkedOnMutex = "[sync.Mutex.Lock"
 
 // awaitGoroutines polls the goroutine dump with no deadline until n goroutines show every part;
 // callers pass a frame of their own so goroutines of other tests never match.
```

**File**: `adapters/repos/db/shard_lazyloader_unload_window_test.go` (modified, +7/-9)
```diff
@@ -72,21 +72,19 @@ func readUnloadWindow(f *unloadFixture) unloadWindowReads {
 	return reads
 }
 
-// readDuringTheCapture reads the count inline while an unload is parked in its capture, and the reads that wait it out once parked on it.
+// readDuringTheCapture reads the count and node status inline while an unload is parked in its capture, and the dimensions once parked on it.
 func readDuringTheCapture(t *testing.T, f *unloadFixture) unloadWindowReads {
 	t.Helper()
 	release, unloaded := unloadParkedInCapture(t, f)
 	var reads unloadWindowReads
 	readLocalCount(f, &reads)
+	readNodeStatus(f, &reads)
 	var wg sync.WaitGroup
-	for _, read := range []func(*unloadFixture, *unloadWindowReads){readNodeStatus, readDimensions} {
-		wg.Add(1)
-		enterrors.GoWrapper(func() {
-			defer wg.Done()
-			read(f, &reads)
-		}, f.index.logger)
-	}
-	awaitGoroutines(1, parkedOnRWRLock, "(*Index).getLoadedShardCloseLocked", "db.readNodeStatus(")
+	wg.Add(1)
+	enterrors.GoWrapper(func() {
+		defer wg.Done()
+		readDimensions(f, &reads)
+	}, f.index.logger)
 	awaitGoroutines(1, "runtime.Gosched(", "(*LazyLoadShard).loadState(", "db.readDimensions(")
 	release()
 	require.True(t, <-unloaded)
```

**File**: `adapters/repos/db/shard_shutdown.go` (modified, +8/-3)
```diff
@@ -583,13 +583,18 @@ func (s *Shard) drainRefsForDrop() error {
 
 const msgReleasedMoreThanOnce = "shard reference released more than once per acquire"
 
-// shutOrDropped reports shard teardown: drop() cancels shutCtx as its first
-// statement but never sets shut, so both signals must be checked. A nil
-// shutCtx (bare test fixtures) reads as not dropped.
+// shutOrDropped reports shard teardown: drop() never sets shut and cancels
+// shutCtx only after drainRefsForDrop, which sets dropRequested, so both shut
+// and shutCtx are checked. A nil shutCtx (bare test fixtures) reads as not dropped.
 func (s *Shard) shutOrDropped() bool {
 	return s.shut.Load() || (s.shutCtx != nil && s.shutCtx.Err() != nil)
 }
 
+// shutOrDropRequested is shutOrDropped that also reports a drop still draining references; use it for a lock-free read that must not report a shard a drop has started on.
+func (s *Shard) shutOrDropRequested() bool {
+	return s.shut.Load() || s.dropRequested.Load()
+}
+
 // teardownFinished reports that a shutdown has run to completion. shut alone
 // only says one has started: performShutdown sets it before flushing anything
 // and holds shutdownLock for writing until the store is closed, so taking the
```

---

### Incident Patch 2: `23afca41` (2026-12-30)
**Commit Message**: fix(replica): end a failing replica's count backoff once a majority answered

A replica that failed before the majority answered still slept through its
backoff, and one that failed after it was dropped on the first error, so a
single connection reset could change which count wins. The majority answering
now ends the backoff instead, which keeps the immediate first retry.

**File**: `usecases/replica/coordinator.go` (modified, +5/-4)
```diff
@@ -68,6 +68,8 @@ type (
 		deletionStrategy              string
 		// skipReachabilityCheck is passed to Pull's read plan. Only Finder.CountObjects sets it.
 		skipReachabilityCheck bool
+		// enough, once closed, gives up on hosts that are backing off. Only Finder.CountObjects sets it.
+		enough <-chan struct{}
 	}
 )
 
@@ -355,7 +357,7 @@ func replicaCannotServe(err error) bool {
 		return false
 	}
 	if errors.Is(err, ErrReplicaBooting) || errors.Is(err, ErrReplicaMaintenance) ||
-		errors.Is(err, errNotNeeded) || enterrors.IsShardRecovering(err) {
+		enterrors.IsShardRecovering(err) {
 		return true
 	}
 	msg := strings.ToLower(err.Error())
@@ -366,9 +368,6 @@ func replicaCannotServe(err error) bool {
 // shardRecoveringMsg is ErrShardRecovering's text, all a remote replica's refusal carries of it.
 var shardRecoveringMsg = strings.ToLower(enterrors.ErrShardRecovering.Error())
 
-// errNotNeeded marks the failure of a replica the read can do without, so it is not retried.
-var errNotNeeded = errors.New("enough other replicas answered")
-
 var corruptIndexMsg = strings.ToLower(lsmkv.ErrCorruptIndex.Error())
 
 // Pull data from replica depending on consistency level, trying to reach level successful calls
@@ -532,6 +531,8 @@ func (c *coordinator[T, any]) pull(ctx context.Context,
 						timer.Stop()
 						replyCh <- Result[T]{resp, err}
 						return
+					case <-c.enough:
+						hostSettled()
 					case <-timer.C:
 						hostRetryQueue <- hostRetry{hr.host, hr.currentBackOff}
 					}
```

**File**: `usecases/replica/finder.go` (modified, +5/-4)
```diff
@@ -658,6 +658,8 @@ func (f *Finder) CountObjects(ctx context.Context, plan types.ReadRoutingPlan) (
 	c.skipReachabilityCheck = true
 
 	var answered atomic.Int32
+	majorityAnswered := make(chan struct{})
+	c.enough = majorityAnswered
 
 	// NOTE(dyma): Why do we need to pass both the context and the timeout?
 	results, _ := c.pull(ctx, plan, func(ctx context.Context, host string, _ bool) (int, error) {
@@ -667,12 +669,11 @@ func (f *Finder) CountObjects(ctx context.Context, plan types.ReadRoutingPlan) (
 				"shard": shard,
 				"host":  host,
 			}).Infof("poll object count for count(*) aggregation: %v", err)
-			if int(answered.Load()) > plan.IntConsistencyLevel/2 {
-				return 0, fmt.Errorf("%w: %w", errNotNeeded, err)
-			}
 			return 0, err
 		}
-		answered.Add(1)
+		if int(answered.Add(1)) == plan.IntConsistencyLevel/2+1 {
+			close(majorityAnswered)
+		}
 		return count, nil
 	}, time.Minute)
 
```

**File**: `usecases/replica/finder_test.go` (modified, +24/-0)
```diff
@@ -1211,6 +1211,7 @@ func TestFinderCountObjects(t *testing.T) {
 		nodeErr  error          // what errNodes answer; nil for errAny
 		timeout  time.Duration  // caller deadline; zero for none
 		slow     map[string]int // counts answered after 5s
+		flaky    map[string]int // counts answered after one failure
 		maxTook  time.Duration  // zero if not checked
 		want     int
 		wantErr  string // substring the call must fail with; empty if it must succeed
@@ -1287,6 +1288,21 @@ func TestFinderCountObjects(t *testing.T) {
 			slow:   map[string]int{"B": 92},
 			want:   92,
 		},
+		{
+			name:     "ALL ends a failing replica's backoff once a majority answered",
+			cl:       types.ConsistencyLevelAll,
+			errNodes: []string{"B"},
+			slow:     map[string]int{"A": 92, "C": 92},
+			want:     92,
+			maxTook:  5 * time.Second,
+		},
+		{
+			name:   "ALL asks a replica again after one failure",
+			cl:     types.ConsistencyLevelAll,
+			counts: map[string]int{"A": 100, "C": 92},
+			flaky:  map[string]int{"B": 92},
+			want:   92,
+		},
 	} {
 		t.Run(tt.name, func(t *testing.T) {
 			synctest.Test(t, func(t *testing.T) {
@@ -1306,6 +1322,14 @@ func TestFinderCountObjects(t *testing.T) {
 							}
 						})
 				}
+				for node, count := range tt.flaky {
+					f.RClient.EXPECT().CountObjects(anyVal, node, cls, shard).RunAndReturn(
+						func(context.Context, string, string, string) (int, error) {
+							time.Sleep(time.Millisecond) // fail after the others answered
+							return 0, errAny
+						}).Once()
+					f.RClient.EXPECT().CountObjects(anyVal, node, cls, shard).Return(count, nil).Once()
+				}
 				// Maybe: which replicas the retry queue reaches before the deadline
 				// is timing-dependent; the counts above carry the fan-out assertions.
 				for _, node := range tt.errNodes {
```

---

### Incident Patch 3: `d0e0924e` (2026-12-30)
**Commit Message**: Merge pull request #14509 from weaviate/fix_finduuid_panic

Return an error for an incomplete filter instead of crashing the node

**File**: `adapters/repos/db/inverted/searcher.go` (modified, +9/-0)
```diff
@@ -293,6 +293,11 @@ func (s *Searcher) DocIDsLimited(ctx context.Context, filter *filters.LocalFilte
 func (s *Searcher) docIDs(ctx context.Context, filter *filters.LocalFilter,
 	className schema.ClassName, limit int,
 ) (helpers.AllowList, error) {
+	// A filter another node sent arrives here unchecked, so any part can be missing.
+	if filter == nil || filter.Root == nil {
+		return nil, errors.New("filter has no root clause")
+	}
+
 	pv, err := s.extractPropValuePair(ctx, filter.Root, className)
 	if err != nil {
 		return nil, err
@@ -489,6 +494,10 @@ func (s *Searcher) buildPropValuePair(
 		return out, nil
 	}
 
+	if filter.On == nil || filter.Value == nil {
+		return nil, fmt.Errorf("filter clause with operator %q is missing its path, value or operands", filter.Operator.Name())
+	}
+
 	switch filter.Operator {
 	case filters.ContainsAll, filters.ContainsAny, filters.ContainsNone:
 		pv, err := s.extractContains(ctx, filter.On, filter.Value, filter.Operator, class)
```

**File**: `adapters/repos/db/shard_write_batch_delete_test.go` (modified, +38/-0)
```diff
@@ -204,6 +204,44 @@ func TestShardFindUUIDs(t *testing.T) {
 	}
 }
 
+// TestShardFindUUIDsRefusesIncompleteFilter pins that a filter missing a part the
+// searcher reads fails the call instead of panicking, which would end the process.
+func TestShardFindUUIDsRefusesIncompleteFilter(t *testing.T) {
+	ctx := context.Background()
+	class := textNameClass("FindUUIDsIncompleteFilterTest")
+	shard, _ := testShardWithSettings(t, ctx, class, hnsw.UserConfig{Distance: common.DefaultDistanceMetric}, false, false)
+	putNamedObject(t, ctx, shard, class, "match")
+
+	complete := *nameEquals(class, "match").Root
+	noPath := filters.Clause{Operator: filters.OperatorEqual, Value: complete.Value}
+	noValue := filters.Clause{Operator: filters.OperatorEqual, On: complete.On}
+
+	cases := []struct {
+		name    string
+		filter  *filters.LocalFilter
+		wantErr string
+	}{
+		{name: "no filter", wantErr: "filter has no root clause"},
+		{name: "no root clause", filter: &filters.LocalFilter{}, wantErr: "filter has no root clause"},
+		{name: "clause without a path", filter: &filters.LocalFilter{Root: &noPath}, wantErr: `"Equal" is missing its path, value or operands`},
+		{name: "clause without a value", filter: &filters.LocalFilter{Root: &noValue}, wantErr: `"Equal" is missing its path, value or operands`},
+		{
+			name: "one operand without a path",
+			filter: &filters.LocalFilter{Root: &filters.Clause{
+				Operator: filters.OperatorOr, Operands: []filters.Clause{complete, noPath},
+			}},
+			wantErr: `"Equal" is missing its path, value or operands`,
+		},
+	}
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			uuids, err := shard.FindUUIDs(ctx, tc.filter, 0)
+			require.ErrorContains(t, err, tc.wantErr)
+			require.Nil(t, uuids)
+		})
+	}
+}
+
 // requireSkipWarn asserts the one summary line the unreadable-id branch writes,
 // or its absence when nothing was skipped.
 func requireSkipWarn(t *testing.T, hook *test.Hook, wantSkipped int) {
```

#### Recent Merged Pull Requests:
- **PR #14519** (2026-12-30): Merge stable/v1.41 into main (@dirkkul)
- **PR #14517** (2026-12-30): Fix nearText limit test that fails when the search misses close notes (@dirkkul)
- **PR #14516** (2026-12-30): Merge stable/v1.40 into stable/v1.41 (@dirkkul)
- **PR #14515** (2026-12-30): Read restored objects in parallel in the backup dedupe tests (@dirkkul)
- **PR #14514** (2026-12-30): Remove unneeded waits from the licensed acceptance tests (@dirkkul)
- **PR #14512** (2026-12-30): Shorten the metrics stability test by importing 5 batches per class (@dirkkul)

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
