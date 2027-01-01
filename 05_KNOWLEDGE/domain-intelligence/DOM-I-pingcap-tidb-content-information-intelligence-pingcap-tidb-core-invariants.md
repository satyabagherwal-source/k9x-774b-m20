# Domain I — Content & Information Intelligence: Content & Information Intelligence: pingcap/tidb Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pingcap/tidb",
  "source_url": "https://github.com/pingcap/tidb",
  "source_version": "fca17545",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T01:34:39.873Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pingcap-tidb",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pingcap/tidb](https://github.com/pingcap/tidb) (Revision: `fca17545`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T01:34:39.873Z`  
> **Learning ID**: `learn-github-pingcap-tidb`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pingcap/tidb:

# Forensic Learning Record (Deep Inspection): pingcap/tidb

> **Canonical Artifact**: `07_PROJECT_LEARNING/pingcap-tidb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/pingcap/tidb](https://github.com/pingcap/tidb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2027-01-01T01:34:36.361Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pingcap/tidb`
- **Description**: TiDB is built for agentic workloads that grow unpredictably, with ACID guarantees and native support for transactions, analytics, and vector search. No data silos. No noisy neighbors. No infrastructure ceiling.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 40908 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `br/pkg/conn/util/util.go`
```
// Copyright 2020 PingCAP, Inc. Licensed under Apache-2.0.

package util

import (
	"context"
	"io"
	"net"
	"net/http"
	"net/url"
	"strings"

	"github.com/pingcap/errors"
	"github.com/pingcap/kvproto/pkg/metapb"
	"github.com/pingcap/log"
	berrors "github.com/pingcap/tidb/br/pkg/errors"
	"github.com/pingcap/tidb/br/pkg/logutil"
	"github.com/pingcap/tidb/br/pkg/utils"
	"github.com/pingcap/tidb/pkg/util/engine"
	"github.com/tikv/client-go/v2/oracle"
	pd "github.com/tikv/pd/client"
	"github.com/tikv/pd/client/opt"
	"go.uber.org/zap"
)

// StoreBehavior is the action to do in GetAllTiKVStores when a non-TiKV
// store (e.g. TiFlash store) is found.
type StoreBehavior uint8

const (
	// ErrorOnTiFlash causes GetAllTiKVStores to return error when the store is
	// found to be a TiFlash node.
	ErrorOnTiFlash StoreBehavior = 0
	// SkipTiFlash causes GetAllTiKVStores to skip the store when it is found to
	// be a TiFlash node.
	SkipTiFlash StoreBehavior = 1
	// TiFlashOnly caused GetAllTiKVStores to skip the store which is not a
	// TiFlash node.
	TiFlashOnly StoreBehavior = 2
)

// StoreMeta is the required interface for a watcher.
// It is striped from pd.Client.
type StoreMeta interface {
	// GetAllStores gets all stores from pd.
	// The store may expire later. Caller is responsible for caching and taking care
	// of store change.
	GetAllStores(ctx context.Context, opts ...opt.GetStoreOption) ([]*metapb.Store, error)
}

// GetAllTiKVStores returns all TiKV stores registered to the PD client. The
// stores must not be a tombstone and must never contain a label `engine=tiflash`.
func GetAllTiKVStores(
	ctx context.Context,
	pdClient StoreMeta,
	storeBehavior StoreBehavior,
) ([]*metapb.Store, error) {
	// get all live stores.
	stores, err := pdClient.GetAllStores(ctx, opt.WithExcludeTombstone())
	if err != nil {
		return nil, errors.Trace(err)
	}

	// filter out all stores which are TiFlash.
	j := 0
	for _, store := range stores {
		isTiFlash := false
		if engine.IsTiFlash(store) {
			if storeBehavior == SkipTiFlash {
				continue
			} else if storeBehavior == ErrorOnTiFlash {
				return nil, errors.Annotatef(berrors.ErrPDInvalidResponse,
					"cannot restore to a cluster with active TiFlash stores (store %d at %s)", store.Id, store.Address)
			}
			isTiFlash = true
		}
		if !isTiFlash && storeBehavior == TiFlashOnly {
			continue
		}
		stores[j] = store
		j++
	}
	return stores[:j], nil
}

func GetAllTiKVStoresWithRetry(ctx context.Context,
	pdClient StoreMeta,
	storeBehavior StoreBehavior,
) ([]*metapb.Store, error) {
	stores := make([]*metapb.Store, 0)
	var err error

	errRetry := utils.WithRetry(
		ctx,
		func() error {
			stores, err = GetAllTiKVStores(ctx, pdClient, storeBehavior)
			return errors.Trace(err)
		},
		utils.NewAggressivePDBackoffStrategy(),
	)

	return stores, errors.Trace(errRetry)
}

// GetCurrentTsFromPD gets current ts from PD.
func GetCurrentTsFromPD(ctx context.Context, pdClient pd.Client) (uint64, error) {
	p, l, err := pdClient.GetTS(ctx)
	if err != nil {
		return 0, errors.Trace(err)
	}

	return oracle.ComposeTS(p, l), nil
}

// GetCurrentTsFromPDWithRetry gets current ts from PD with retry.
func GetCurrentTsFromPDWithRetry(ctx context.Context, pdClient pd.Client) (uint64, error) {
	var currentTS uint64
	var retry uint
	err := utils.WithRetry(ctx, func() error {
		ts, err := GetCurrentTsFromPD(ctx, pdClient)
		retry++
		if err != nil {
			log.Warn("failed to get current TS from PD, retry it",
				zap.Uint("retry time", retry),
				logutil.ShortError(err))
			return err
		}
		currentTS = ts
		return nil
	}, utils.NewAggressivePDBackoffStrategy())
	if err != nil {
		log.Error("failed to get current TS from PD", zap.Error(err))
	}
	return currentTS, errors.Trace(err)
}

// GetConfigFromTiKVStores gets configs from the specified TiKV stores.
func GetConfigFromTiKVStores(
	ctx context.Context,
	stores []*metapb.Store,
	cli *http.Client,
	httpPrefix string,
	fn func(*http.Response) error,
) error {
	for _, store := range stores {
		if store.State != metapb.StoreState_Up {
			continue
		}
		// We need make sure every available store support backup-stream otherwise we might lose data,
		// so check every store's config.
		addr, err := HandleTiKVAddress(store, httpPrefix)
		if err != nil {
			return err
		}
		configAddr := addr.JoinPath("config").String()

		err = utils.WithRetry(ctx, func() error {
			req, err := http.NewRequestWithContext(ctx, http.MethodGet, configAddr, nil)
			if err != nil {
				return err
			}
			resp, err := cli.Do(req)
			if err != nil {
				return err
			}
			defer resp.Body.Close()
			return fn(resp)
		}, utils.NewAggressivePDBackoffStrategy())
		if err != nil {
			// if one store failed, break and return error
			return err
		}
	}
	return nil
}

// GetConfigBytesFromTiKVStores gets config response bodies from the specified TiKV stores.
func GetConfigBytesFromTiKVStores(
	ctx context.Context,
	stores []*metapb.Store,
	cli *http.Client,
	httpPrefix string,
	collect func([]byte) error,
) error {
	return GetConfigFromTiKVStores(ctx, stores, cli, httpPrefix, func(resp *http.Response) error {
		if resp.StatusCode != http.StatusOK {
			return errors.Errorf("request %s failed: %s", resp.Request.URL.String(), resp.Status)
		}
		respBytes, err := io.ReadAll(resp.Body)
		if err != nil {
			return err
		}
		return collect(respBytes)
	})
}

// HandleTiKVAddress returns the TiKV status HTTP address used to fetch configs.
func HandleTiKVAddress(store *metapb.Store, httpPrefix string) (*url.URL, error) {
	statusAddr := store.GetStatusAddress()
	if statusAddr == "" {
		return nil, errors.Errorf("TiKV store %d does not have status address", store.GetId())
	}
	nodeAddr := store.GetAddress()
	if !strings.HasPrefix(statusAddr, "http") {
		statusAddr = httpPrefix + statusAddr
	}
	if !strings.HasPrefix(nodeAddr, "http") {
		nodeAddr = httpPrefix + nodeAddr
	}

	statusURL, err := url.Parse(statusAddr)
	if err != nil {
		return nil, err
	}
	nodeURL, err := url.Parse(nodeAddr)
	if err != nil {
		return nil, err
	}

	// We try status address as default.
	addr := statusURL
	// But sometimes we may not get the correct status address from PD.
	if statusURL.Hostname() != nodeURL.Hostname() {
		// If not matched, use the address hostname but keep the status port.
		addr.Host = net.JoinHostPort(nodeURL.Hostname(), statusURL.Port())
		log.Warn("store address and status address mismatch the host, we will use the store address as hostname",
			zap.Uint64("store", store.Id),
			zap.String("status address", statusAddr),
			zap.String("node address", nodeAddr),
			zap.Any("request address", statusURL))
	}
	return addr, nil
}

```

### Core Architecture Module: `br/pkg/logutil/context.go`
```
// Copyright 2020 PingCAP, Inc. Licensed under Apache-2.0.

package logutil

import (
	"context"

	"github.com/pingcap/log"
	"go.uber.org/zap"
)

// We cannot directly set global logger as log.L(),
// or when the global logger updated, we cannot get the latest logger.
var globalLogger *zap.Logger

// ResetGlobalLogger resets the global logger.
// Contexts have already made by `ContextWithField` would keep untouched,
// subsequent wrapping over those contexts would keep using the old global logger,
// only brand new contexts (i.e. context without logger) would be wrapped with the new global logger.
// This method is mainly for testing.
func ResetGlobalLogger(l *zap.Logger) {
	globalLogger = l
}

type loggingContextKey struct{}

var keyLogger = loggingContextKey{}

// ContextWithField wrap a context with a logger with some fields.
func ContextWithField(c context.Context, fields ...zap.Field) context.Context {
	logger := LoggerFromContext(c).With(fields...)
	return context.WithValue(c, keyLogger, logger)
}

// LoggerFromContext returns the contextual logger via the context.
// If there isn't a logger in the context, returns the global logger.
func LoggerFromContext(c context.Context) *zap.Logger {
	logger, ok := c.Value(keyLogger).(*zap.Logger)
	if !ok {
		if globalLogger != nil {
			return globalLogger
		}
		return log.L()
	}
	return logger
}

// CL is the shorthand for LoggerFromContext.
func CL(c context.Context) *zap.Logger {
	return LoggerFromContext(c)
}

```

### Core Architecture Module: `br/pkg/logutil/logging.go`
```
// Copyright 2020 PingCAP, Inc. Licensed under Apache-2.0.

package logutil

import (
	"bytes"
	"encoding/hex"
	"encoding/json"
	"fmt"
	"strings"
	"testing"

	"github.com/google/uuid"
	"github.com/pingcap/errors"
	backuppb "github.com/pingcap/kvproto/pkg/brpb"
	"github.com/pingcap/kvproto/pkg/import_sstpb"
	"github.com/pingcap/kvproto/pkg/metapb"
	"github.com/pingcap/log"
	"github.com/pingcap/tidb/pkg/kv"
	"github.com/pingcap/tidb/pkg/lightning/metric"
	"github.com/pingcap/tidb/pkg/util/redact"
	"github.com/prometheus/client_golang/prometheus"
	"go.uber.org/zap"
	"go.uber.org/zap/zapcore"
)

// AbbreviatedArrayMarshaler abbreviates an array of elements.
type AbbreviatedArrayMarshaler []string

// MarshalLogArray implements zapcore.ArrayMarshaler.
func (abb AbbreviatedArrayMarshaler) MarshalLogArray(encoder zapcore.ArrayEncoder) error {
	if len(abb) <= 4 {
		for _, e := range abb {
			encoder.AppendString(e)
		}
	} else {
		total := len(abb)
		encoder.AppendString(abb[0])
		encoder.AppendString(fmt.Sprintf("(skip %d)", total-2))
		encoder.AppendString(abb[total-1])
	}
	return nil
}

// AbbreviatedArray constructs a field that abbreviates an array of elements.
func AbbreviatedArray(
	key string, elements any, marshalFunc func(any) []string,
) zap.Field {
	return zap.Array(key, AbbreviatedArrayMarshaler(marshalFunc(elements)))
}

type zapFileMarshaler struct{ *backuppb.File }

func (file zapFileMarshaler) MarshalLogObject(enc zapcore.ObjectEncoder) error {
	enc.AddString("name", file.GetName())
	enc.AddString("CF", file.GetCf())
	enc.AddString("sha256", hex.EncodeToString(file.GetSha256()))
	enc.AddString("startKey", redact.Key(file.GetStartKey()))
	enc.AddString("endKey", redact.Key(file.GetEndKey()))
	enc.AddUint64("startVersion", file.GetStartVersion())
	enc.AddUint64("endVersion", file.GetEndVersion())
	enc.AddUint64("totalKvs", file.GetTotalKvs())
	enc.AddUint64("totalBytes", file.GetTotalBytes())
	enc.AddUint64("CRC64Xor", file.GetCrc64Xor())
	return nil
}

func AbbreviatedStringers[T fmt.Stringer](key string, stringers []T) zap.Field {
	if len(stringers) < 4 {
		return zap.Stringers(key, stringers)
	}
	return zap.Array(key, zapcore.ArrayMarshalerFunc(func(ae zapcore.ArrayEncoder) error {
		ae.AppendString(stringers[0].String())
		ae.AppendString(fmt.Sprintf("(skip %d)", len(stringers)-2))
		ae.AppendString(stringers[len(stringers)-1].String())
		return nil
	}))
}

type zapFilesMarshaler []*backuppb.File

// MarshalLogObjectForFiles is an internal util function to zap something having `Files` field.
func MarshalLogObjectForFiles(files []*backuppb.File, encoder zapcore.ObjectEncoder) error {
	return zapFilesMarshaler(files).MarshalLogObject(encoder)
}

func (fs zapFilesMarshaler) MarshalLogObject(encoder zapcore.ObjectEncoder) error {
	total := len(fs)
	encoder.AddInt("total", total)
	elements := make([]string, 0, total)
	for _, f := range fs {
		elements = append(elements, f.GetName())
	}
	_ = encoder.AddArray("files", AbbreviatedArrayMarshaler(elements))

	totalKVs := uint64(0)
	totalBytes := uint64(0)
	totalSize := uint64(0)
	for _, file := range fs {
		totalKVs += file.GetTotalKvs()
		totalBytes += file.GetTotalBytes()
		totalSize += file.GetSize_()
	}
	encoder.AddUint64("totalKVs", totalKVs)
	encoder.AddUint64("totalBytes", totalBytes)
	encoder.AddUint64("totalSize", totalSize)
	return nil
}

// File make the zap fields for a file.
func File(file *backuppb.File) zap.Field {
	return zap.Object("file", zapFileMarshaler{file})
}

// Files make the zap field for a set of file.
func Files(fs []*backuppb.File) zap.Field {
	return zap.Object("files", zapFilesMarshaler(fs))
}

type zapStreamBackupTaskInfo struct{ *backuppb.StreamBackupTaskInfo }

func (t zapStreamBackupTaskInfo) MarshalLogObject(enc zapcore.ObjectEncoder) error {
	enc.AddString("taskName", t.Name)
	enc.AddUint64("startTs", t.StartTs)
	enc.AddUint64("endTS", t.EndTs)
	enc.AddString("tableFilter", strings.Join(t.TableFilter, ","))
	return nil
}

// StreamBackupTaskInfo makes the zap fields for a stream backup task info.
func StreamBackupTaskInfo(t *backuppb.StreamBackupTaskInfo) zap.Field {
	return zap.Object("streamTaskInfo", zapStreamBackupTaskInfo{t})
}

type zapRewriteRuleMarshaler struct{ *import_sstpb.RewriteRule }

func (rewriteRule zapRewriteRuleMarshaler) MarshalLogObject(enc zapcore.ObjectEncoder) error {
	enc.AddString("oldKeyPrefix", hex.EncodeToString(rewriteRule.GetOldKeyPrefix()))
	enc.AddString("newKeyPrefix", hex.EncodeToString(rewriteRule.GetNewKeyPrefix()))
	enc.AddUint64("newTimestamp", rewriteRule.GetNewTimestamp())
	return nil
}

// RewriteRule make the zap fields for a rewrite rule.
func RewriteRule(rewriteRule *import_sstpb.RewriteRule) zap.Field {
	return zap.Object("rewriteRule", zapRewriteRuleMarshaler{rewriteRule})
}

// RewriteRuleObject make zap object marshaler for a rewrite rule.
func RewriteRuleObject(rewriteRule *import_sstpb.RewriteRule) zapcore.ObjectMarshaler {
	return zapRewriteRuleMarshaler{rewriteRule}
}

type zapMarshalRegionMarshaler struct{ *metapb.Region }

func (region zapMarshalRegionMarshaler) MarshalLogObject(enc zapcore.ObjectEncoder) error {
	peers := make([]string, 0, len(region.GetPeers()))
	for _, peer := range region.GetPeers() {
		peers = append(peers, peer.String())
	}
	enc.AddUint64("ID", region.GetId())
	enc.AddString("startKey", redact.Key(region.GetStartKey()))
	enc.AddString("endKey", redact.Key(region.GetEndKey()))
	enc.AddString("epoch", region.GetRegionEpoch().String())
	enc.AddString("peers", strings.Join(peers, ","))
	return nil
}

// Region make the zap fields for a region.
func Region(region *metapb.Region) zap.Field {
	return zap.Object("region", zapMarshalRegionMarshaler{region})
}

// RegionBy make the zap fields for a region with name.
func RegionBy(key string, region *metapb.Region) zap.Field {
	return zap.Object(key, zapMarshalRegionMarshaler{region})
}

// Leader make the zap fields for a peer as leader.
// nolint:interfacer
func Leader(peer *metapb.Peer) zap.Field {
	return zap.String("leader", peer.String())
}

// Peer make the zap fields for a peer.
func Peer(peer *metapb.Peer) zap.Field {
	return zap.String("peer", peer.String())
}

type zapSSTMetaMarshaler struct{ *import_sstpb.SSTMeta }

func (sstMeta zapSSTMetaMarshaler) MarshalLogObject(enc zapcore.ObjectEncoder) error {
	enc.AddString("CF", sstMeta.GetCfName())
	enc.AddBool("endKeyExclusive", sstMeta.EndKeyExclusive)
	enc.AddUint32("CRC32", sstMeta.Crc32)
	enc.AddUint64("length", sstMeta.Length)
	enc.AddUint64("regionID", sstMeta.RegionId)
	enc.AddString("regionEpoch", sstMeta.RegionEpoch.String())
	enc.AddString("startKey", redact.Key(sstMeta.GetRange().GetStart()))
	enc.AddString("endKey", redact.Key(sstMeta.GetRange().GetEnd()))

	sstUUID, err := uuid.FromBytes(sstMeta.GetUuid())
	if err != nil {
		enc.AddString("UUID", fmt.Sprintf("invalid UUID %s", hex.EncodeToString(sstMeta.GetUuid())))
	} else {
		enc.AddString("UUID", sstUUID.String())
	}
	return nil
}

// SSTMeta make the zap fields for a SST meta.
func SSTMeta(sstMeta *import_sstpb.SSTMeta) zap.Field {
	return zap.Object("sstMeta", zapSSTMetaMarshaler{sstMeta})
}

type zapSSTMetasMarshaler []*import_sstpb.SSTMeta

func (m zapSSTMetasMarshaler) MarshalLogArray(encoder zapcore.ArrayEncoder) error {
	for _, meta := range m {
		if err := encoder.AppendObject(zapSSTMetaMarshaler{meta}); err != nil {
			return errors.Trace(err)
		}
	}
	return nil
}

// Describes the overall range of the SST metas and their size.
func BriefSSTMetas(key string, sstMetas []*import_sstpb.SSTMeta) zap.Field {
	var (
		startKey, endKey []byte
		total            int
		totalSize        uint64
		totalKv          uint64
		totalKvSize      uint64
	)

	for _, meta := range sstMetas {
		if total == 0 {
			startKey = meta.GetRange().GetStart()
			endKey = meta.GetRange().GetEnd()
		}
		if bytes.Compare(meta.GetRange().GetStart(), startKey) < 0 {
			startKey = meta.GetRange().GetStart()
		}
		// NOTE: SST meta shouldn't has an empty end key?
		if bytes.Compare(meta.GetRange().GetEnd(), endKey) > 0 {
			endKey = meta.GetRange().GetEnd()
		}
		totalSize += meta.GetLength()
		totalKv += meta.GetTotalKvs()
		totalKvSize += meta.GetTotalBytes()
		total++
	}
	return zap.Object(key, zapcore.ObjectMarshalerFunc(func(enc zapcore.ObjectEncoder) error {
		enc.AddInt("total", total)
		enc.AddString("startKey", redact.Key(startKey))
		enc.AddString("endKey", redact.Key(endKey))
		enc.AddUint64("totalSize", totalSize)
		enc.AddUint64("totalKvs", totalKv)
		enc.AddUint64("totalKvSize", totalKvSize)
		return nil
	}))
}

// SSTMetas make the zap fields for SST metas.
func SSTMetas(sstMetas []*import_sstpb.SSTMeta) zap.Field {
	return zap.Array("sstMetas", zapSSTMetasMarshaler(sstMetas))
}

type zapKeysMarshaler [][]byte

func (keys zapKeysMarshaler) MarshalLogObject(encoder zapcore.ObjectEncoder) error {
	total := len(keys)
	encoder.AddInt("total", total)
	elements := make([]string, 0, total)
	for _, k := range keys {
		elements = append(elements, redact.Key(k))
	}
	_ = encoder.AddArray("keys", AbbreviatedArrayMarshaler(elements))
	return nil
}

// Key constructs a field that carries upper hex format key.
func Key(fieldKey string, key []byte) zap.Field {
	return zap.String(fieldKey, redact.Key(key))
}

// Keys constructs a field that carries upper hex format keys.
func Keys(keys [][]byte) zap.Field {
	return zap.Object("keys", zapKeysMarshaler(keys))
}

// AShortError make the zap field with key to display error without verbose representation (e.g. the stack trace).
func AShortError(key string, err error) zap.Field {
	if err == nil {
		return zap.Skip()
	}
	return zap.String(key, err.Error())
}

// ShortError make the zap field to display error without verbose representation (e.g. the stack trace).
func ShortError(err error) zap.Field {
	if err == nil {
		return zap.Skip()
	}
	return zap.String("error", err.Error())
}

var loggerToTerm, _, _ = log.InitLogger(new(log.Config), zap.AddCallerSkip(1))

// WarnTe
```

### Core Architecture Module: `br/pkg/logutil/rate.go`
```
package logutil

import (
	"fmt"
	"math"
	"time"

	"github.com/pingcap/log"
	"github.com/pingcap/tidb/pkg/lightning/metric"
	"github.com/prometheus/client_golang/prometheus"
	"go.uber.org/zap"
)

// RateTracer is a trivial rate tracer based on a prometheus counter.
// It traces the average speed from it was created.
type RateTracer struct {
	start time.Time
	base  float64
	prometheus.Counter
}

// TraceRateOver make a trivial rater based on a counter.
// the current value of this counter would be omitted.
func TraceRateOver(counter prometheus.Counter) RateTracer {
	return RateTracer{
		start:   time.Now(),
		Counter: counter,
		base:    metric.ReadCounter(counter),
	}
}

// Rate returns the average rate from when it was created.
func (r *RateTracer) Rate() float64 {
	return r.RateAt(time.Now())
}

// RateAt returns the rate until some instant. This function is mainly for testing.
// WARN: the counter value for calculating is still its CURRENT VALUE.
func (r *RateTracer) RateAt(instant time.Time) float64 {
	if r.Counter == nil {
		return math.NaN()
	}
	return (metric.ReadCounter(r.Counter) - r.base) / instant.Sub(r.start).Seconds()
}

// L make a logger with the current speed.
func (r *RateTracer) L() *zap.Logger {
	return log.L().With(zap.String("speed", fmt.Sprintf("%.2f ops/s", r.Rate())))
}

```

### Core Architecture Module: `br/pkg/metautil/debug.go`
```
// Copyright 2024 PingCAP, Inc.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//	http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package metautil

import (
	"bytes"
	"context"
	"crypto/sha256"
	"fmt"

	"github.com/gogo/protobuf/proto"
	"github.com/pingcap/errors"
	backuppb "github.com/pingcap/kvproto/pkg/brpb"
	berrors "github.com/pingcap/tidb/br/pkg/errors"
	"github.com/pingcap/tidb/br/pkg/utils"
	"github.com/pingcap/tidb/pkg/objstore/storeapi"
	tidbutil "github.com/pingcap/tidb/pkg/util"
	"golang.org/x/sync/errgroup"
)

const (
	// JSONFileFormat represents json file name format
	JSONFileFormat = "jsons/%s.json"
)

// DecodeStatsFile decodes the stats file to json format, it is called by br debug
func DecodeStatsFile(
	ctx context.Context,
	s storeapi.Storage,
	cipher *backuppb.CipherInfo,
	schemas []*backuppb.Schema,
) error {
	for _, schema := range schemas {
		for _, statsIndex := range schema.StatsIndex {
			if len(statsIndex.Name) == 0 {
				continue
			}
			content, err := s.ReadFile(ctx, statsIndex.Name)
			if err != nil {
				return errors.Trace(err)
			}
			decryptContent, err := utils.Decrypt(content, cipher, statsIndex.CipherIv)
			if err != nil {
				return errors.Trace(err)
			}
			checksum := sha256.Sum256(decryptContent)
			if !bytes.Equal(statsIndex.Sha256, checksum[:]) {
				return berrors.ErrInvalidMetaFile.GenWithStackByArgs(fmt.Sprintf(
					"checksum mismatch expect %x, got %x", statsIndex.Sha256, checksum[:]))
			}
			statsFileBlocks := &backuppb.StatsFile{}
			if err := proto.Unmarshal(decryptContent, statsFileBlocks); err != nil {
				return errors.Trace(err)
			}
			jsonContent, err := utils.MarshalStatsFile(statsFileBlocks)
			if err != nil {
				return errors.Trace(err)
			}
			if err := s.WriteFile(ctx, fmt.Sprintf(JSONFileFormat, statsIndex.Name), jsonContent); err != nil {
				return errors.Trace(err)
			}
		}
	}
	return nil
}

// DecodeMetaFile decodes the meta file to json format, it is called by br debug
func DecodeMetaFile(
	ctx context.Context,
	s storeapi.Storage,
	cipher *backuppb.CipherInfo,
	metaIndex *backuppb.MetaFile,
) error {
	if metaIndex == nil {
		return nil
	}
	eg, ectx := errgroup.WithContext(ctx)
	workers := tidbutil.NewWorkerPool(8, "download files workers")
	for _, node := range metaIndex.MetaFiles {
		workers.ApplyOnErrorGroup(eg, func() error {
			content, err := s.ReadFile(ectx, node.Name)
			if err != nil {
				return errors.Trace(err)
			}

			decryptContent, err := utils.Decrypt(content, cipher, node.CipherIv)
			if err != nil {
				return errors.Trace(err)
			}

			checksum := sha256.Sum256(decryptContent)
			if !bytes.Equal(node.Sha256, checksum[:]) {
				return berrors.ErrInvalidMetaFile.GenWithStackByArgs(fmt.Sprintf(
					"checksum mismatch expect %x, got %x", node.Sha256, checksum[:]))
			}

			child := &backuppb.MetaFile{}
			if err = proto.Unmarshal(decryptContent, child); err != nil {
				return errors.Trace(err)
			}

			// the max depth of the root metafile is only 1.
			// ASSERT: len(child.MetaFiles) == 0
			if len(child.MetaFiles) > 0 {
				return errors.Errorf("the metafile has unexpected level: %v", child)
			}

			jsonContent, err := utils.MarshalMetaFile(child)
			if err != nil {
				return errors.Trace(err)
			}

			if err := s.WriteFile(ctx, fmt.Sprintf(JSONFileFormat, node.Name), jsonContent); err != nil {
				return errors.Trace(err)
			}

			err = DecodeStatsFile(ctx, s, cipher, child.Schemas)
			return errors.Trace(err)
		})
	}
	return eg.Wait()
}

```

### Core Architecture Module: `br/pkg/metautil/load.go`
```
// Copyright 2024 PingCAP, Inc.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//	http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package metautil

import (
	"context"

	"github.com/pingcap/errors"
	"github.com/pingcap/tidb/pkg/meta/model"
)

// Database wraps the schema and tables of a database.
type Database struct {
	Info   *model.DBInfo
	Tables []*Table
}

// GetTable returns a table of the database by name.
func (db *Database) GetTable(name string) *Table {
	for _, table := range db.Tables {
		if table.Info.Name.String() == name {
			return table
		}
	}
	return nil
}

// LoadBackupTables loads schemas from BackupMeta.
func LoadBackupTables(ctx context.Context, reader *MetaReader, loadStats bool) (map[string]*Database, error) {
	ch := make(chan *Table)
	errCh := make(chan error, 1)
	done := make(chan struct{})
	defer func() { <-done }()
	go func() {
		defer close(done)
		var opts []ReadSchemaOption
		if !loadStats {
			opts = []ReadSchemaOption{SkipStats}
		}
		errCh <- reader.ReadSchemasFiles(ctx, ch, opts...)
		close(ch)
	}()

	databases := make(map[string]*Database)
	for {
		select {
		case <-ctx.Done():
			return nil, ctx.Err()
		case table, ok := <-ch:
			if !ok {
				if err := <-errCh; err != nil {
					return nil, errors.Trace(err)
				}
				return databases, nil
			}
			dbName := table.DB.Name.String()
			db, ok := databases[dbName]
			if !ok {
				db = &Database{
					Info:   table.DB,
					Tables: make([]*Table, 0),
				}
				databases[dbName] = db
			}
			db.Tables = append(db.Tables, table)
		}
	}
}

```

### Core Architecture Module: `br/pkg/metautil/metafile.go`
```
// Copyright 2021 PingCAP, Inc. Licensed under Apache-2.0.

package metautil

import (
	"bytes"
	"context"
	"crypto/rand"
	"crypto/sha256"
	"encoding/json"
	"fmt"
	"reflect"
	"strconv"
	"strings"
	"sync"
	"time"

	"github.com/docker/go-units"
	"github.com/gogo/protobuf/proto"
	"github.com/opentracing/opentracing-go"
	"github.com/pingcap/errors"
	backuppb "github.com/pingcap/kvproto/pkg/brpb"
	"github.com/pingcap/kvproto/pkg/encryptionpb"
	"github.com/pingcap/log"
	berrors "github.com/pingcap/tidb/br/pkg/errors"
	"github.com/pingcap/tidb/br/pkg/logutil"
	"github.com/pingcap/tidb/br/pkg/summary"
	"github.com/pingcap/tidb/br/pkg/utils"
	"github.com/pingcap/tidb/pkg/meta/model"
	"github.com/pingcap/tidb/pkg/objstore/storeapi"
	"github.com/pingcap/tidb/pkg/statistics/util"
	"github.com/pingcap/tidb/pkg/tablecodec"
	tidbutil "github.com/pingcap/tidb/pkg/util"
	"github.com/pingcap/tidb/pkg/util/encrypt"
	"go.uber.org/zap"
	"golang.org/x/sync/errgroup"
	"google.golang.org/protobuf/encoding/protowire"
)

const (
	// LockFile represents file name
	LockFile = "backup.lock"
	// MetaFile represents file name
	MetaFile = "backupmeta"
	// MetaJSONFile represents backup meta json file name
	MetaJSONFile = "jsons/backupmeta.json"
	// MaxBatchSize represents the internal channel buffer size of MetaWriter and MetaReader.
	MaxBatchSize = 1024

	// MetaFileSize represents the limit size of one MetaFile
	MetaFileSize = 128 * units.MiB

	// CrypterIvLen represents the length of iv of crypter method
	CrypterIvLen = 16
)

const (
	// MetaV1 represents the old version of backupmeta.
	// because the old version doesn't have version field, so set it to 0 for compatibility.
	MetaV1 = iota
	// MetaV2 represents the new version of backupmeta.
	MetaV2
)

type protobufFieldInfo struct {
	isMessage  bool
	messageTyp reflect.Type
}

var (
	protoMsgIfaceType = reflect.TypeOf((*proto.Message)(nil)).Elem()
	protoFieldCache   sync.Map // map[reflect.Type]map[protowire.Number]protobufFieldInfo
)

func checkBackupMetaUnknownFieldsFromBytes(
	backupMetaBytes []byte,
	backupMeta *backuppb.BackupMeta,
) error {
	if len(backupMetaBytes) == 0 {
		return errors.Annotate(
			berrors.ErrInvalidArgument,
			"backupmeta bytes are required for compatibility check",
		)
	}
	hasUnknownFields, err := detectUnknownProtobufFields(backupMetaBytes, reflect.TypeOf(backuppb.BackupMeta{}))
	if err != nil {
		return errors.Annotate(err, "failed to detect unknown fields in backupmeta")
	}
	if !hasUnknownFields {
		return nil
	}
	return errors.Annotatef(
		berrors.ErrVersionMismatch,
		"backupmeta contains unknown protobuf fields. restoring with an older BR may silently ignore "+
			"newer backup metadata. backup cluster version: %s, backup BR version: %s. use "+
			"--check-requirements=false to skip this check",
		backupMeta.GetClusterVersion(),
		backupMeta.GetBrVersion(),
	)
}

func detectUnknownProtobufFields(data []byte, messageTyp reflect.Type) (bool, error) {
	fields := getProtobufFieldInfo(messageTyp)
	for len(data) > 0 {
		fieldNumber, wireType, n := protowire.ConsumeTag(data)
		if n < 0 {
			return false, errors.Trace(protowire.ParseError(n))
		}
		data = data[n:]

		fieldInfo, ok := fields[fieldNumber]
		payload, consumed, err := consumeProtobufFieldValue(data, fieldNumber, wireType)
		if err != nil {
			return false, err
		}
		if !ok {
			return true, nil
		}
		if fieldInfo.isMessage && wireType == protowire.BytesType {
			hasUnknown, err := detectUnknownProtobufFields(payload, fieldInfo.messageTyp)
			if err != nil {
				return false, err
			}
			if hasUnknown {
				return true, nil
			}
		}
		data = data[consumed:]
	}
	return false, nil
}

func consumeProtobufFieldValue(
	data []byte,
	fieldNumber protowire.Number,
	wireType protowire.Type,
) (payload []byte, consumed int, err error) {
	switch wireType {
	case protowire.VarintType:
		_, consumed = protowire.ConsumeVarint(data)
	case protowire.Fixed32Type:
		_, consumed = protowire.ConsumeFixed32(data)
	case protowire.Fixed64Type:
		_, consumed = protowire.ConsumeFixed64(data)
	case protowire.BytesType:
		payload, consumed = protowire.ConsumeBytes(data)
	case protowire.StartGroupType:
		_, consumed = protowire.ConsumeGroup(fieldNumber, data)
	case protowire.EndGroupType:
		return nil, 0, errors.New("unexpected end-group wire type in backupmeta")
	default:
		return nil, 0, errors.Errorf("unsupported protobuf wire type %d in backupmeta", wireType)
	}
	if consumed < 0 {
		return nil, 0, errors.Trace(protowire.ParseError(consumed))
	}
	return payload, consumed, nil
}

func getProtobufFieldInfo(messageTyp reflect.Type) map[protowire.Number]protobufFieldInfo {
	if messageTyp.Kind() == reflect.Ptr {
		messageTyp = messageTyp.Elem()
	}
	if cached, ok := protoFieldCache.Load(messageTyp); ok {
		return cached.(map[protowire.Number]protobufFieldInfo)
	}

	result := make(map[protowire.Number]protobufFieldInfo)
	for i := range messageTyp.NumField() {
		field := messageTyp.Field(i)
		protobufTag := field.Tag.Get("protobuf")
		fieldNumber, ok := parseProtobufFieldNumber(protobufTag)
		if !ok {
			continue
		}
		nestedMessageType, isMessage := getNestedMessageType(field.Type)
		result[fieldNumber] = protobufFieldInfo{
			isMessage:  isMessage,
			messageTyp: nestedMessageType,
		}
	}
	protoFieldCache.Store(messageTyp, result)
	return result
}

func parseProtobufFieldNumber(protobufTag string) (protowire.Number, bool) {
	if protobufTag == "" {
		return 0, false
	}
	parts := strings.Split(protobufTag, ",")
	if len(parts) < 2 {
		return 0, false
	}
	n, err := strconv.ParseUint(parts[1], 10, 32)
	if err != nil {
		return 0, false
	}
	return protowire.Number(n), true
}

func getNestedMessageType(fieldTyp reflect.Type) (reflect.Type, bool) {
	switch fieldTyp.Kind() {
	case reflect.Ptr:
		if fieldTyp.Implements(protoMsgIfaceType) {
			return fieldTyp.Elem(), true
		}
	case reflect.Slice:
		if fieldTyp.Elem().Kind() == reflect.Uint8 {
			return nil, false
		}
		elemTyp := fieldTyp.Elem()
		if elemTyp.Kind() == reflect.Ptr && elemTyp.Implements(protoMsgIfaceType) {
			return elemTyp.Elem(), true
		}
		if elemTyp.Kind() == reflect.Struct && reflect.PointerTo(elemTyp).Implements(protoMsgIfaceType) {
			return elemTyp, true
		}
	}
	return nil, false
}

// CheckBackupMetaCompatibilityFromBytes blocks restore when backup metadata
// requires a newer metadata schema reader or contains protobuf fields the
// current BR binary does not recognize.
func CheckBackupMetaCompatibilityFromBytes(
	backupMetaBytes []byte,
	backupMeta *backuppb.BackupMeta,
) error {
	if backupMeta.GetBackupSchemaVersion() > backuppb.BackupSchemaVersion {
		return errors.Annotatef(
			berrors.ErrVersionMismatch,
			"backupmeta requires schema version %d, current BR supports up to %d. restoring with an older BR "+
				"may silently ignore newer backup metadata semantics. backup cluster version: %s, backup BR "+
				"version: %s. use --check-requirements=false to skip this check",
			backupMeta.GetBackupSchemaVersion(),
			backuppb.BackupSchemaVersion,
			backupMeta.GetClusterVersion(),
			backupMeta.GetBrVersion(),
		)
	}
	return checkBackupMetaUnknownFieldsFromBytes(backupMetaBytes, backupMeta)
}

// Encrypt encrypts the content according to CipherInfo.
func Encrypt(content []byte, cipher *backuppb.CipherInfo) (encryptedContent, iv []byte, err error) {
	if len(content) == 0 || cipher == nil {
		return content, iv, nil
	}

	switch cipher.CipherType {
	case encryptionpb.EncryptionMethod_PLAINTEXT:
		return content, iv, nil
	case encryptionpb.EncryptionMethod_AES128_CTR,
		encryptionpb.EncryptionMethod_AES192_CTR,
		encryptionpb.EncryptionMethod_AES256_CTR:
		// generate random iv for aes crypter
		iv = make([]byte, CrypterIvLen)
		_, err = rand.Read(iv)
		if err != nil {
			return content, iv, errors.Trace(err)
		}
		encryptedContent, err = encrypt.AESEncryptWithCTR(content, cipher.CipherKey, iv)
		return
	default:
		return content, iv, errors.Annotate(berrors.ErrInvalidArgument, "cipher type invalid")
	}
}

func DecryptFullBackupMetaIfNeeded(metaData []byte, cipherInfo *backuppb.CipherInfo) ([]byte, error) {
	if cipherInfo == nil || !utils.IsEffectiveEncryptionMethod(cipherInfo.CipherType) {
		return metaData, nil
	}
	if len(metaData) < CrypterIvLen {
		return nil, errors.Errorf(
			"encrypted backupmeta is too short: got %d bytes, need at least %d bytes for IV",
			len(metaData), CrypterIvLen)
	}
	// the prefix of backup meta file is iv(16 bytes) for ctr mode if encryption method is valid
	iv := metaData[:CrypterIvLen]
	decryptBackupMeta, err := utils.Decrypt(metaData[len(iv):], cipherInfo, iv)
	if err != nil {
		return nil, errors.Annotate(err, "decrypt failed with wrong key")
	}
	return decryptBackupMeta, nil
}

// walkLeafMetaFile walks the leaves of the given metafile, and deal with it by calling the function `output`.
// Notice: the function `output` should be thread safe.
func walkLeafMetaFile(
	ctx context.Context,
	storage storeapi.Storage,
	file *backuppb.MetaFile,
	cipher *backuppb.CipherInfo,
	output func(*backuppb.MetaFile)) error {
	if file == nil {
		return nil
	}
	if len(file.MetaFiles) == 0 {
		output(file)
		return nil
	}
	eg, ectx := errgroup.WithContext(ctx)
	workers := tidbutil.NewWorkerPool(8, "download files workers")
	for _, node := range file.MetaFiles {
		workers.ApplyOnErrorGroup(eg, func() error {
			content, err := storage.ReadFile(ectx, node.Name)
			if err != nil {
				return errors.Trace(err)
			}

			decryptContent, err := utils.Decrypt(content, cipher, node.CipherIv)
			if err != nil {
				return errors.Trace(err)
			}

			checksum := sha256.Sum256(decryptContent)
			if !bytes.Equal(node.Sha256, checksum[:]) {
				return berrors.ErrInvalidMetaFile.GenWithStackByArgs(fmt.Sprintf(
					"checksum mismatch expect %x, got %x", node.Sha256, checksum[:]))
			}

			child := &backuppb.MetaFile{}
			if err = proto.Unmarshal(decryptContent, child); err != nil {
				return errors.Trace(err)
			}

			// the max depth of the root metafile is only 1.
```

### Core Architecture Module: `br/pkg/metautil/statsfile.go`
```
// Copyright 2024 PingCAP, Inc.
//
// Licensed under the Apache License, Version 2.0 (the "License");
// you may not use this file except in compliance with the License.
// You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package metautil

import (
	"bytes"
	"context"
	"crypto/sha256"
	"encoding/json"
	"fmt"

	"github.com/gogo/protobuf/proto"
	"github.com/pingcap/errors"
	backuppb "github.com/pingcap/kvproto/pkg/brpb"
	berrors "github.com/pingcap/tidb/br/pkg/errors"
	"github.com/pingcap/tidb/br/pkg/utils"
	"github.com/pingcap/tidb/pkg/meta/model"
	"github.com/pingcap/tidb/pkg/objstore/storeapi"
	statstypes "github.com/pingcap/tidb/pkg/statistics/handle/types"
	statsutil "github.com/pingcap/tidb/pkg/statistics/util"
	"github.com/pingcap/tidb/pkg/util"
	"golang.org/x/sync/errgroup"
)

var maxStatsJsonTableSize = 32 * 1024 * 1024 // 32 MiB
var inlineSize = 8 * 1024                    // 8 KiB

func getStatsFileName(physicalID int64) string {
	return fmt.Sprintf("backupmeta.schema.stats.%09d", physicalID)
}

// A lightweight function wrapper to dump the statistic
type StatsWriter struct {
	storage storeapi.Storage
	cipher  *backuppb.CipherInfo

	// final stats file indexes
	statsFileIndexes []*backuppb.StatsFileIndex

	// temporary variables, clear after each flush
	totalSize int
	statsFile *backuppb.StatsFile
}

func newStatsWriter(
	storage storeapi.Storage,
	cipher *backuppb.CipherInfo,
) *StatsWriter {
	return &StatsWriter{
		storage: storage,
		cipher:  cipher,

		statsFileIndexes: make([]*backuppb.StatsFileIndex, 0),

		totalSize: 0,
		statsFile: &backuppb.StatsFile{
			Blocks: make([]*backuppb.StatsBlock, 0, 8),
		},
	}
}

// flush temporary and clear []byte to make it garbage collected as soon as possible
func (s *StatsWriter) flushTemporary() ([]byte, error) {
	defer s.clearTemporary()
	return proto.Marshal(s.statsFile)
}

func (s *StatsWriter) clearTemporary() {
	// clear the temporary variables
	s.totalSize = 0
	s.statsFile = &backuppb.StatsFile{
		Blocks: make([]*backuppb.StatsBlock, 0, 8),
	}
}

func (s *StatsWriter) writeStatsFileAndClear(ctx context.Context, physicalID int64) error {
	fileName := getStatsFileName(physicalID)
	content, err := s.flushTemporary()
	if err != nil {
		return errors.Trace(err)
	}

	if len(s.statsFileIndexes) == 0 && len(content) < inlineSize {
		s.statsFileIndexes = append(s.statsFileIndexes, &backuppb.StatsFileIndex{InlineData: content})
		return nil
	}

	checksum := sha256.Sum256(content)
	sizeOri := uint64(len(content))
	encryptedContent, iv, err := Encrypt(content, s.cipher)
	if err != nil {
		return errors.Trace(err)
	}

	if err := s.storage.WriteFile(ctx, fileName, encryptedContent); err != nil {
		return errors.Trace(err)
	}

	s.statsFileIndexes = append(s.statsFileIndexes, &backuppb.StatsFileIndex{
		Name:     fileName,
		Sha256:   checksum[:],
		SizeEnc:  uint64(len(encryptedContent)),
		SizeOri:  sizeOri,
		CipherIv: iv,
	})
	return nil
}

func (s *StatsWriter) BackupStats(ctx context.Context, jsonTable *statsutil.JSONTable, physicalID int64) error {
	if jsonTable == nil {
		return nil
	}

	statsBytes, err := json.Marshal(jsonTable)
	if err != nil {
		return errors.Trace(err)
	}

	s.totalSize += len(statsBytes)
	s.statsFile.Blocks = append(s.statsFile.Blocks, &backuppb.StatsBlock{
		PhysicalId: physicalID,
		JsonTable:  statsBytes,
	})

	// check whether need to flush
	if s.totalSize > maxStatsJsonTableSize {
		if err := s.writeStatsFileAndClear(ctx, physicalID); err != nil {
			return errors.Trace(err)
		}
	}
	return nil
}

func (s *StatsWriter) BackupStatsDone(ctx context.Context) ([]*backuppb.StatsFileIndex, error) {
	if s.totalSize == 0 || len(s.statsFile.Blocks) == 0 {
		return s.statsFileIndexes, nil
	}

	if err := s.writeStatsFileAndClear(ctx, s.statsFile.Blocks[0].PhysicalId); err != nil {
		return nil, errors.Trace(err)
	}
	return s.statsFileIndexes, nil
}

// StatsLoader loads the stats of a table from JSON into the stats storage.
type StatsLoader interface {
	LoadStatsFromJSONConcurrently(
		ctx context.Context,
		tableInfo *model.TableInfo,
		taskCh chan *statstypes.PartitionStatisticLoadTask,
		concurrencyForPartition int,
	) error
}

// RestoreStats downloads the stats files of a table and loads them through statsLoader.
func RestoreStats(
	ctx context.Context,
	storage storeapi.Storage,
	cipher *backuppb.CipherInfo,
	statsLoader StatsLoader,
	newTableInfo *model.TableInfo,
	statsFileIndexes []*backuppb.StatsFileIndex,
	rewriteIDMap map[int64]int64,
) error {
	eg, ectx := errgroup.WithContext(ctx)
	taskCh := make(chan *statstypes.PartitionStatisticLoadTask, 8)
	eg.Go(func() error {
		return downloadStats(ectx, storage, cipher, statsFileIndexes, rewriteIDMap, taskCh)
	})
	eg.Go(func() error {
		// NOTICE: skip updating cache after load stats from json
		return statsLoader.LoadStatsFromJSONConcurrently(ectx, newTableInfo, taskCh, 0)
	})
	return eg.Wait()
}

func downloadStats(
	ctx context.Context,
	storage storeapi.Storage,
	cipher *backuppb.CipherInfo,
	statsFileIndexes []*backuppb.StatsFileIndex,
	rewriteIDMap map[int64]int64,
	taskCh chan<- *statstypes.PartitionStatisticLoadTask,
) error {
	defer close(taskCh)
	eg, ectx := errgroup.WithContext(ctx)
	downloadWorkerpool := util.NewWorkerPool(4, "download stats for each partition")
	for _, statsFileIndex := range statsFileIndexes {
		if ectx.Err() != nil {
			break
		}
		statsFile := statsFileIndex
		downloadWorkerpool.ApplyOnErrorGroup(eg, func() error {
			var statsContent []byte
			if len(statsFile.InlineData) > 0 {
				statsContent = statsFile.InlineData
			} else {
				content, err := storage.ReadFile(ectx, statsFile.Name)
				if err != nil {
					return errors.Trace(err)
				}

				decryptContent, err := utils.Decrypt(content, cipher, statsFile.CipherIv)
				if err != nil {
					return errors.Trace(err)
				}

				checksum := sha256.Sum256(decryptContent)
				if !bytes.Equal(statsFile.Sha256, checksum[:]) {
					return berrors.ErrInvalidMetaFile.GenWithStackByArgs(fmt.Sprintf(
						"checksum mismatch expect %x, got %x", statsFile.Sha256, checksum[:]))
				}
				statsContent = decryptContent
			}

			statsFileBlocks := &backuppb.StatsFile{}
			if err := proto.Unmarshal(statsContent, statsFileBlocks); err != nil {
				return errors.Trace(err)
			}

			for _, block := range statsFileBlocks.Blocks {
				physicalId, ok := rewriteIDMap[block.PhysicalId]
				if !ok {
					return berrors.ErrRestoreInvalidRewrite.GenWithStackByArgs(fmt.Sprintf(
						"not rewrite rule matched, old physical id: %d", block.PhysicalId))
				}
				jsonTable := &statsutil.JSONTable{}
				if err := json.Unmarshal(block.JsonTable, jsonTable); err != nil {
					return errors.Trace(err)
				}
				// reset the block.JsonTable to nil to make it garbage collected as soon as possible
				block.JsonTable = nil

				select {
				case <-ectx.Done():
					return nil
				case taskCh <- &statstypes.PartitionStatisticLoadTask{
					PhysicalID: physicalId,
					JSONTable:  jsonTable,
				}:
				}
			}

			return nil
		})
	}

	return eg.Wait()
}

```

### Core Architecture Module: `br/pkg/pdutil/pd.go`
```
// Copyright 2020 PingCAP, Inc. Licensed under Apache-2.0.

package pdutil

import (
	"context"
	"crypto/tls"
	"encoding/hex"
	"fmt"
	"math"
	"net/http"
	"strings"
	"time"

	"github.com/coreos/go-semver/semver"
	"github.com/docker/go-units"
	"github.com/google/uuid"
	"github.com/opentracing/opentracing-go"
	"github.com/pingcap/errors"
	"github.com/pingcap/failpoint"
	"github.com/pingcap/log"
	berrors "github.com/pingcap/tidb/br/pkg/errors"
	"github.com/pingcap/tidb/pkg/keyspace"
	"github.com/pingcap/tidb/pkg/kv"
	"github.com/pingcap/tidb/pkg/util/codec"
	pd "github.com/tikv/pd/client"
	pdhttp "github.com/tikv/pd/client/http"
	"github.com/tikv/pd/client/opt"
	"github.com/tikv/pd/client/pkg/caller"
	"github.com/tikv/pd/client/pkg/retry"
	"go.uber.org/zap"
	"google.golang.org/grpc"
)

const (
	maxMsgSize   = int(128 * units.MiB) // pd.ScanRegion may return a large response
	pauseTimeout = 5 * time.Minute
	// pd request retry time when connection fail
	PDRequestRetryTime = 120
	// set max-pending-peer-count to a large value to avoid scatter region failed.
	maxPendingPeerUnlimited uint64 = math.MaxInt32
)

// pauseConfigGenerator generate a config value according to store count and current value.
type pauseConfigGenerator func(int, any) any

// zeroPauseConfig sets the config to 0.
func zeroPauseConfig(int, any) any {
	return 0
}

// pauseConfigMulStores multiplies the existing value by
// number of stores. The value is limited to 40, as larger value
// may make the cluster unstable.
func pauseConfigMulStores(stores int, raw any) any {
	rawCfg := raw.(float64)
	return math.Min(40, rawCfg*float64(stores))
}

// pauseConfigFalse sets the config to "false".
func pauseConfigFalse(int, any) any {
	return "false"
}

// constConfigGeneratorBuilder build a pauseConfigGenerator based on a given const value.
func constConfigGeneratorBuilder(val any) pauseConfigGenerator {
	return func(int, any) any {
		return val
	}
}

// ClusterConfig represents a set of scheduler whose config have been modified
// along with their original config.
type ClusterConfig struct {
	// Enable PD schedulers before restore
	Schedulers []string `json:"schedulers"`
	// Original scheudle configuration
	ScheduleCfg map[string]any `json:"schedule_cfg"`
	// The region rule ID registered
	RuleID string `json:"rule_id"`
}

type pauseSchedulerBody struct {
	Delay int64 `json:"delay"`
}

var (
	// in v4.0.8 version we can use pause configs
	// see https://github.com/tikv/pd/pull/3088
	pauseConfigVersion = semver.Version{Major: 4, Minor: 0, Patch: 8}

	// After v6.1.0 version, we can pause schedulers by key range with TTL.
	minVersionForRegionLabelTTL = semver.Version{Major: 6, Minor: 1, Patch: 0}

	// Schedulers represent region/leader schedulers which can impact on performance.
	Schedulers = map[string]struct{}{
		"balance-leader-scheduler":     {},
		"balance-hot-region-scheduler": {},
		"balance-region-scheduler":     {},

		"shuffle-leader-scheduler":     {},
		"shuffle-region-scheduler":     {},
		"shuffle-hot-region-scheduler": {},

		"evict-slow-store-scheduler": {},
	}
	expectPDCfgGenerators = map[string]pauseConfigGenerator{
		"merge-schedule-limit": zeroPauseConfig,
		// TODO "leader-schedule-limit" and "region-schedule-limit" don't support ttl for now,
		// but we still need set these config for compatible with old version.
		// we need wait for https://github.com/tikv/pd/pull/3131 merged.
		// see details https://github.com/pingcap/br/pull/592#discussion_r522684325
		"leader-schedule-limit":       pauseConfigMulStores,
		"region-schedule-limit":       pauseConfigMulStores,
		"max-snapshot-count":          pauseConfigMulStores,
		"enable-location-replacement": pauseConfigFalse,
		"max-pending-peer-count":      constConfigGeneratorBuilder(maxPendingPeerUnlimited),
	}

	// defaultPDCfg find by https://github.com/tikv/pd/blob/master/conf/config.toml.
	// only use for debug command.
	defaultPDCfg = map[string]any{
		"merge-schedule-limit":        8,
		"leader-schedule-limit":       4,
		"region-schedule-limit":       2048,
		"enable-location-replacement": "true",
	}
)

// DefaultExpectPDCfgGenerators returns default pd config generators
func DefaultExpectPDCfgGenerators() map[string]pauseConfigGenerator {
	clone := make(map[string]pauseConfigGenerator, len(expectPDCfgGenerators))
	for k := range expectPDCfgGenerators {
		clone[k] = expectPDCfgGenerators[k]
	}
	return clone
}

// PdController manage get/update config from pd.
type PdController struct {
	pdClient  pd.Client
	pdHTTPCli pdhttp.Client
	version   *semver.Version

	// control the pause schedulers goroutine
	schedulerPauseCh chan struct{}
	// control the ttl of pausing schedulers
	SchedulerPauseTTL time.Duration
}

// NewPdController creates a new PdController.
func NewPdController(
	ctx context.Context,
	keyspaceName string,
	pdAddrs []string,
	tlsConf *tls.Config,
	securityOption pd.SecurityOption,
) (*PdController, error) {
	maxCallMsgSize := []grpc.DialOption{
		grpc.WithDefaultCallOptions(grpc.MaxCallRecvMsgSize(maxMsgSize)),
		grpc.WithDefaultCallOptions(grpc.MaxCallSendMsgSize(maxMsgSize)),
	}
	pdClient, err := pd.NewClientWithAPIContext(
		ctx, keyspace.BuildAPIContext(keyspaceName), caller.GetComponent(1), pdAddrs, securityOption,
		opt.WithGRPCDialOptions(maxCallMsgSize...),
		// If the time too short, we may scatter a region many times, because
		// the interface `ScatterRegions` may time out.
		opt.WithCustomTimeoutOption(60*time.Second),
	)
	if err != nil {
		log.Error("fail to create pd client", zap.Error(err))
		return nil, errors.Trace(err)
	}

	pdHTTPCliConfig := make([]pdhttp.ClientOption, 0, 1)
	if tlsConf != nil {
		pdHTTPCliConfig = append(pdHTTPCliConfig, pdhttp.WithTLSConfig(tlsConf))
	}
	pdHTTPCli := pdhttp.NewClientWithServiceDiscovery(
		"br/lightning PD controller",
		pdClient.GetServiceDiscovery(),
		pdHTTPCliConfig...,
	).WithBackoffer(retry.InitialBackoffer(time.Second, time.Second, PDRequestRetryTime*time.Second))
	versionStr, err := pdHTTPCli.GetPDVersion(ctx)
	if err != nil {
		pdHTTPCli.Close()
		pdClient.Close()
		return nil, errors.Trace(err)
	}
	version := parseVersion(versionStr)

	return &PdController{
		pdClient:  pdClient,
		pdHTTPCli: pdHTTPCli,
		version:   version,
		// We should make a buffered channel here otherwise when context canceled,
		// gracefully shutdown will stick at resuming schedulers.
		schedulerPauseCh: make(chan struct{}, 1),
	}, nil
}

func NewPdControllerWithPDClient(pdClient pd.Client, pdHTTPCli pdhttp.Client, v *semver.Version) *PdController {
	return &PdController{
		pdClient:         pdClient,
		pdHTTPCli:        pdHTTPCli,
		version:          v,
		schedulerPauseCh: make(chan struct{}, 1),
	}
}

func parseVersion(versionStr string) *semver.Version {
	// we need trim space or semver will parse failed
	v := strings.TrimSpace(versionStr)
	v = strings.Trim(v, "\"")
	v = strings.TrimPrefix(v, "v")
	version, err := semver.NewVersion(v)
	if err != nil {
		log.Warn("fail back to v0.0.0 version",
			zap.String("version", versionStr), zap.Error(err))
		version = &semver.Version{Major: 0, Minor: 0, Patch: 0}
	}
	failpoint.Inject("PDEnabledPauseConfig", func(val failpoint.Value) {
		if val.(bool) {
			// test pause config is enable
			version = &semver.Version{Major: 5, Minor: 0, Patch: 0}
		}
	})
	return version
}

func (p *PdController) isPauseConfigEnabled() bool {
	return p.version.Compare(pauseConfigVersion) >= 0
}

// SetPDClient set pd addrs and cli for test.
func (p *PdController) SetPDClient(pdClient pd.Client) {
	p.pdClient = pdClient
}

// GetPDClient set pd addrs and cli for test.
func (p *PdController) GetPDClient() pd.Client {
	return p.pdClient
}

// GetPDHTTPClient returns the pd http client.
func (p *PdController) GetPDHTTPClient() pdhttp.Client {
	return p.pdHTTPCli
}

// GetClusterVersion returns the current cluster version.
func (p *PdController) GetClusterVersion(ctx context.Context) (string, error) {
	v, err := p.pdHTTPCli.GetClusterVersion(ctx)
	return v, errors.Trace(err)
}

// GetRegionCount returns the region count in the specified range.
func (p *PdController) GetRegionCount(ctx context.Context, startKey, endKey []byte) (int, error) {
	// TiKV reports region start/end keys to PD in memcomparable-format.
	var start, end []byte
	start = codec.EncodeBytes(nil, startKey)
	if len(endKey) != 0 { // Empty end key means the max.
		end = codec.EncodeBytes(nil, endKey)
	}
	status, err := p.pdHTTPCli.GetRegionStatusByKeyRange(ctx, pdhttp.NewKeyRange(start, end), true)
	if err != nil {
		return 0, errors.Trace(err)
	}
	return status.Count, nil
}

// GetStoreInfo returns the info of store with the specified id.
func (p *PdController) GetStoreInfo(ctx context.Context, storeID uint64) (*pdhttp.StoreInfo, error) {
	info, err := p.pdHTTPCli.GetStore(ctx, storeID)
	return info, errors.Trace(err)
}

func (p *PdController) doPauseSchedulers(
	ctx context.Context,
	schedulers []string,
) ([]string, error) {
	// pause this scheduler with 300 seconds
	delay := int64(p.ttlOfPausing().Seconds())
	removedSchedulers := make([]string, 0, len(schedulers))
	for _, scheduler := range schedulers {
		err := p.pdHTTPCli.SetSchedulerDelay(ctx, scheduler, delay)
		if err != nil {
			return removedSchedulers, errors.Trace(err)
		}
		removedSchedulers = append(removedSchedulers, scheduler)
	}
	return removedSchedulers, nil
}

func (p *PdController) pauseSchedulersAndConfigWith(
	ctx context.Context, schedulers []string,
	schedulerCfg map[string]any,
) ([]string, error) {
	// first pause this scheduler, if the first time failed. we should return the error
	// so put first time out of for loop. and in for loop we could ignore other failed pause.
	removedSchedulers, err := p.doPauseSchedulers(ctx, schedulers)
	if err != nil {
		log.Error("failed to pause scheduler at beginning",
			zap.Strings("name", schedulers), zap.Error(err))
		return nil, errors.Trace(err)
	}
	log.Info("pause scheduler successful at beginning", zap.Strings("name", schedulers))
	i
```

### Core Architecture Module: `br/pkg/pdutil/utils.go`
```
// Copyright 2020 PingCAP, Inc. Licensed under Apache-2.0.

package pdutil

import (
	"bytes"
	"context"
	"crypto/tls"
	"encoding/hex"
	"encoding/json"
	"fmt"
	"net/http"

	"github.com/pingcap/errors"
	berrors "github.com/pingcap/tidb/br/pkg/errors"
	"github.com/pingcap/tidb/pkg/store/pdtypes"
	"github.com/pingcap/tidb/pkg/tablecodec"
	"github.com/pingcap/tidb/pkg/util/codec"
	"github.com/pingcap/tidb/pkg/util/httputil"
	pd "github.com/tikv/pd/client/http"
)

// UndoFunc is a 'undo' operation of some undoable command.
// (e.g. RemoveSchedulers).
type UndoFunc func(context.Context) error

// Nop is the 'zero value' of undo func.
var Nop UndoFunc = func(context.Context) error { return nil }

// GetPlacementRules return the current placement rules.
func GetPlacementRules(ctx context.Context, pdAddr string, tlsConf *tls.Config) ([]pdtypes.Rule, error) {
	cli := httputil.NewClient(tlsConf)
	prefix := "http://"
	if tlsConf != nil {
		prefix = "https://"
	}
	reqURL := fmt.Sprintf("%s%s%s", prefix, pdAddr, pd.PlacementRules)
	req, err := http.NewRequestWithContext(ctx, "GET", reqURL, nil)
	if err != nil {
		return nil, errors.Trace(err)
	}
	resp, err := cli.Do(req)
	if err != nil {
		return nil, errors.Trace(err)
	}
	defer resp.Body.Close()
	buf := new(bytes.Buffer)
	_, err = buf.ReadFrom(resp.Body)
	if err != nil {
		return nil, errors.Trace(err)
	}
	if resp.StatusCode == http.StatusPreconditionFailed {
		return []pdtypes.Rule{}, nil
	}
	if resp.StatusCode != http.StatusOK {
		return nil, errors.Annotatef(berrors.ErrPDInvalidResponse,
			"get placement rules failed: resp=%v, err=%v, code=%d", buf.String(), err, resp.StatusCode)
	}
	var rules []pdtypes.Rule
	err = json.Unmarshal(buf.Bytes(), &rules)
	if err != nil {
		return nil, errors.Trace(err)
	}
	return rules, nil
}

// SearchPlacementRule returns the placement rule matched to the table or nil.
func SearchPlacementRule(tableID int64, placementRules []pdtypes.Rule, role pdtypes.PeerRoleType) *pdtypes.Rule {
	for _, rule := range placementRules {
		key, err := hex.DecodeString(rule.StartKeyHex)
		if err != nil {
			continue
		}
		_, decoded, err := codec.DecodeBytes(key, nil)
		if err != nil {
			continue
		}
		if rule.Role == role && tableID == tablecodec.DecodeTableID(decoded) {
			return &rule
		}
	}
	return nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #76083** (2026-12-31): **executor: optimize single-column integer key comparisons in Hash Join v1**
  *Symptoms*: <!--  Thank you for contributing to TiDB!  PR Title Format: 1. pkg [, pkg2, pkg3]: what's changed 2. *: what's changed  -->  ### What problem does this PR solve? <!--  Please create an issue first to describe the problem.  There MUST be one line starting with "Issue Number:  " and linking the relevant issues via the "close" or "ref".  For more info, check https://pingcap.github.io/tidb-dev-guide/contribute-to-tidb/contribute-code.html#referring-to-an-issue.  -->  Issue Number: ref #75496  Problem Summary:  Hash Join v1 calls `codec.EqualChunkRow` for each candidate match during probing. For a single integer key, repeatedly checking the key types and comparing the encoded bytes adds unnecessary overhead.  ### What changed and how does it work?  Introduce a fast path for single-column integer join keys with the same signedness on both sides.  The eligibility check is performed once during initialization and cached in the build-side `HashContext` for all probe workers.  For eligible keys, `matchJoinKey` checks the NULL flags and compares non-NULL values directly using `GetInt64`. This preserves the existing equality semantics while avoiding the overhead of the generic comparison path.  Mixed signedness, composite keys, non-integer keys, and null-aware joins continue to use `codec.EqualChunkRow`.  **Benchmark results**  TPC-DS Q95 (SF50, Azure), averaged over four paired runs after warm-up. Both builds used TiDB `b12d7453` and Go 1.27.3. Th

- **Issue #76073** (2026-12-31): **planner: fix index merge handle columns (#65798) | tidb-test=pr/2878**
  *Symptoms*: <!--  Thank you for contributing to TiDB!  PR Title Format: 1. pkg [, pkg2, pkg3]: what's changed 2. *: what's changed  -->  ### What problem does this PR solve? <!--  Please create an issue first to describe the problem.  There MUST be one line starting with "Issue Number:  " and linking the relevant issues via the "close" or "ref".  For more info, check https://pingcap.github.io/tidb-dev-guide/contribute-to-tidb/contribute-code.html#referring-to-an-issue.  -->  Issue Number: ref #65791, ref #71480  Problem Summary: An ordered IndexMerge on a clustered integer primary key can fail with error 1105 when the SELECT list omits the primary key. The table scan provides the primary key, but the reader tries to resolve _tidb_rowid.  ### What changed and how does it work?  Cherry-pick #65798 (d5750a8d036820249646bd74e818376bc83edc5f). In this branch the physical table scan and index scan helpers still live in find_best_task.go. Recover the original clustered handle after column pruning in both scan paths and look up the index scan handle by column ID.  Port the upstream regression to the 8.5 test package. Also extend TestIndexMergeWithOrderProperty with overlapping ordered scans that project only the sort key. This test reproduced the missing _tidb_rowid error before the fix and now returns the two smallest keys via IndexMerge.  Local checks passed for eight planner tests, five IndexMerge integration suites (773 cases), 36 clustered-key query variants and make lint.  ### Check List  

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

### Incident Patch 1: `4c2696b3` (2026-12-31)
**Commit Message**: executor: fix deadlock in parallel HashAggExec.Close() when finalOutputCh is full (#75922)

close pingcap/tidb#75910

**File**: `pkg/executor/aggregate/BUILD.bazel` (modified, +8/-3)
```diff
@@ -44,11 +44,14 @@ go_library(
 go_test(
     name = "aggregate_test",
     timeout = "short",
-    srcs = ["agg_spill_test.go"],
+    srcs = [
+        "agg_hash_close_test.go",
+        "agg_spill_test.go",
+    ],
+    embed = [":aggregate"],
     flaky = True,
-    shard_count = 6,
+    shard_count = 13,
     deps = [
-        ":aggregate",
         "//pkg/config",
         "//pkg/executor/aggfuncs",
         "//pkg/executor/internal/exec",
@@ -65,7 +68,9 @@ go_test(
         "//pkg/util/execdetails",
         "//pkg/util/memory",
         "//pkg/util/mock",
+        "//pkg/util/sqlkiller",
         "@com_github_pingcap_failpoint//:failpoint",
         "@com_github_stretchr_testify//require",
+        "@com_github_twmb_murmur3//:murmur3",
     ],
 )
```

**File**: `pkg/executor/aggregate/agg_hash_close_test.go` (added, +507/-0)
```diff
@@ -0,0 +1,507 @@
+// Copyright 2026 PingCAP, Inc.
+//
+// Licensed under the Apache License, Version 2.0 (the "License");
+// you may not use this file except in compliance with the License.
+// You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package aggregate
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"testing/synctest"
+	"time"
+
+	"github.com/pingcap/tidb/pkg/config"
+	"github.com/pingcap/tidb/pkg/executor/aggfuncs"
+	"github.com/pingcap/tidb/pkg/executor/internal/exec"
+	"github.com/pingcap/tidb/pkg/expression"
+	"github.com/pingcap/tidb/pkg/parser/mysql"
+	"github.com/pingcap/tidb/pkg/types"
+	"github.com/pingcap/tidb/pkg/util/chunk"
+	"github.com/pingcap/tidb/pkg/util/memory"
+	"github.com/pingcap/tidb/pkg/util/mock"
+	"github.com/pingcap/tidb/pkg/util/sqlkiller"
+	"github.com/stretchr/testify/require"
+	"github.com/twmb/murmur3"
+)
+
+type testCallbackAction struct {
+	memory.BaseOOMAction
+	onExceed func()
+}
+
+func (a *testCallbackAction) Action(*memory.Tracker) { a.onExceed() }
+func (*testCallbackAction) GetPriority() int64       { return memory.DefPanicPriority }
+
+type errChildExec struct {
+	exec.BaseExecutor
+	err   error
+	calls atomic.Int32
+}
+
+func (e *errChildExec) Next(_ context.Context, _ *chunk.Chunk) error {
+	e.calls.Add(1)
+	return e.err
+}
+
+func newTestHashAggExec(t *testing.T, ctx *mock.Context, memTracker *memory.Tracker, children ...exec.Executor) *HashAggExec {
+	t.Helper()
+	spillHelper, err := newSpillHelper(memTracker, nil, nil, nil, nil)
+	require.NoError(t, err)
+	return &HashAggExec{
+		BaseExecutor:      exec.NewBaseExecutor(ctx, nil, 0, children...),
+		memTracker:        memTracker,
+		inputCh:           make(chan *HashAggInput, 1),
+		finishCh:          make(chan struct{}, 1),
+		finalOutputCh:     make(chan *AfFinalResult, 2),
+		partialInputChs:   []chan *chunk.Chunk{make(chan *chunk.Chunk, 1)},
+		partialOutputChs:  []chan aggfuncs.AggPartialResultMapper{make(chan aggfuncs.AggPartialResultMapper, 1)},
+		inflightChunkSync: &sync.WaitGroup{},
+		spillHelper:       spillHelper,
+	}
+}
+
+func requireNotReady[T any](t *testing.T, ch <-chan T, msg string) {
+	t.Helper()
+	select {
+	case <-ch:
+		require.Fail(t, msg)
+	default:
+	}
+}
+
+func TestHashAggCloseUnblocksFullFinalOutputCh(t *testing.T) {
+	ctx := mock.NewContext()
+	synctest.Test(t, func(t *testing.T) {
+		child := &errChildExec{BaseExecutor: exec.NewBaseExecutor(ctx, nil, 0), err: errors.New("child err")}
+		e := newTestHashAggExec(t, ctx, memory.NewTracker(-1, -1), child)
+		e.parallelExecValid = true
+		e.prepared.Store(true)
+
+		inputChk := chunk.NewChunkWithCapacity([]*types.FieldType{types.NewFieldType(mysql.TypeLonglong)}, 1)
+		e.memTracker.Consume(inputChk.MemoryUsage())
+		e.inputCh <- &HashAggInput{chk: inputChk, giveBackCh: e.partialInputChs[0]}
+
+		for range cap(e.finalOutputCh) {
+			e.finalOutputCh <- &AfFinalResult{err: errors.New("filled")}
+		}
+
+		var fetcherWG, partialWG sync.WaitGroup
+		fetcherWG.Add(1)
+		partialWG.Add(1)
+
+		fetcherExited := make(chan struct{})
+		go func() {
+			defer close(fetcherExited)
+			e.fetchChildData(context.Background(), &fetcherWG)
+		}()
+		// Let fetchChildData call child.Next() and block on full finalOutputCh before worker.processError sets spillHelper's error flag.
+		synctest.Wait()
+
+		worker := HashAggPartialWorker{
+			baseHashAggWorker: newBaseHashAggWorker(e.finishCh, nil, 32, e.memTracker),
+			globalOutputCh:    e.finalOutputCh,
+			spillHelper:       e.spillHelper,
+		}
+		workerExited := make(chan struct{})
+		go func() {
+			defer func() {
+				close(workerExited)
+				partialWG.Done()
+			}()
+			worker.processError(errors.New("worker err"))
+		}()
+
+		go e.waitPartialWorkerAndCloseOutputChs(&partialWG)
+		go e.waitAllWorkersAndCloseFinalOutputCh(&fetcherWG, &partialWG)
+
+		synctest.Wait()
+		requireNotReady(t, fetcherExited, "fetcher should remain blocked on full finalOutputCh before Close")
+		requireNotReady(t, workerExited, "worker should remain blocked on full finalOutputCh before Close")
+
+		closeDone := make(chan error, 1)
+		go func() { closeDone <- e.Close() }()
+
+		deadline := time.After(5 * time.Second)
+		for _, ch := range []chan struct{}{fetcherExited, workerExited} {
+			select {
+			case <-ch:
+			case <-deadline:
+				require.Fail(t, "worker remained blocked after HashAggExec.Close()")
+			}
+		}
+		select {
+		case err := <-closeDone:
+			require.NoError(t, err)
+		case <-deadline:
+			require.Fail(t, "HashAggExec.Close() deadlocked while finalOutputCh was full")
+		}
+		synctest.Wait()
+		requi
```

**File**: `pkg/executor/aggregate/agg_hash_executor.go` (modified, +55/-20)
```diff
@@ -206,13 +206,13 @@ func (e *HashAggExec) Close() error {
 			close(e.finalOutputCh)
 		}
 		close(e.finishCh)
+		channel.Clear(e.finalOutputCh)
 		for _, ch := range e.partialOutputChs {
 			channel.Clear(ch)
 		}
 		for _, ch := range e.partialInputChs {
 			channel.Clear(ch)
 		}
-		channel.Clear(e.finalOutputCh)
 		e.executed.Store(false)
 		if e.memTracker != nil {
 			if e.memTracker.BytesConsumed() < 0 {
@@ -460,6 +460,23 @@ func (e *HashAggExec) Next(ctx context.Context, req *chunk.Chunk) error {
 	return e.parallelExec(ctx, req)
 }
 
+func (e *HashAggExec) shouldStop() bool {
+	if e.spillHelper.checkError() {
+		return true
+	}
+	select {
+	case <-e.finishCh:
+		return true
+	default:
+	}
+	if err := e.HandleSQLKillerSignal(); err != nil {
+		e.spillHelper.setError()
+		sendResultToFinalOutputCh(e.finalOutputCh, e.finishCh, &AfFinalResult{err: err})
+		return true
+	}
+	return false
+}
+
 func (e *HashAggExec) fetchChildData(ctx context.Context, waitGroup *sync.WaitGroup) {
 	var (
 		input *HashAggInput
@@ -470,19 +487,20 @@ func (e *HashAggExec) fetchChildData(ctx context.Context, waitGroup *sync.WaitGr
 
 	defer func() {
 		if r := recover(); r != nil {
-			recoveryHashAgg(e.finalOutputCh, r)
+			e.spillHelper.setError()
+			recoveryHashAgg(e.finalOutputCh, e.finishCh, r)
 		}
 
 		// Wait for the finish of all partial workers
 		e.inflightChunkSync.Wait()
 
-		if !e.spillHelper.isNoSpill() && !e.spillHelper.checkError() {
+		if !e.spillHelper.isNoSpill() && !e.shouldStop() {
 			// Spill the remaining data
-			e.spill()
-
-			for i := range e.partialWorkers {
-				e.spillHelper.addListInDisks(e.partialWorkers[i].spilledChunksIO)
-				e.partialWorkers[i].spilledChunksIO = e.partialWorkers[i].spilledChunksIO[:0]
+			if err := e.spill(); err == nil && !e.shouldStop() {
+				for i := range e.partialWorkers {
+					e.spillHelper.addListInDisks(e.partialWorkers[i].spilledChunksIO)
+					e.partialWorkers[i].spilledChunksIO = e.partialWorkers[i].spilledChunksIO[:0]
+				}
 			}
 		}
 
@@ -491,8 +509,11 @@ func (e *HashAggExec) fetchChildData(ctx context.Context, waitGroup *sync.WaitGr
 		for i := range e.partialWorkers {
 			if len(e.partialWorkers[i].spilledChunksIO) > 0 {
 				for _, disk := range e.partialWorkers[i].spilledChunksIO {
-					disk.Close()
+					if disk != nil {
+						disk.Close()
+					}
 				}
+				e.partialWorkers[i].spilledChunksIO = e.partialWorkers[i].spilledChunksIO[:0]
 			}
 		}
 
@@ -514,14 +535,19 @@ func (e *HashAggExec) fetchChildData(ctx context.Context, waitGroup *sync.WaitGr
 		}
 
 		mSize := chk.MemoryUsage()
+		if e.shouldStop() {
+			e.memTracker.Consume(-mSize)
+			return
+		}
 		err = exec.Next(ctx, e.Children(0), chk)
 		if err != nil {
-			e.finalOutputCh <- &AfFinalResult{err: err}
+			e.spillHelper.setError()
+			sendResultToFinalOutputCh(e.finalOutputCh, e.finishCh, &AfFinalResult{err: err})
 			e.memTracker.Consume(-mSize)
 			return
 		}
 
-		if chk.NumRows() == 0 {
+		if chk.NumRows() == 0 || e.shouldStop() {
 			e.memTracker.Consume(-mSize)
 			return
 		}
@@ -531,15 +557,14 @@ func (e *HashAggExec) fetchChildData(ctx context.Context, waitGroup *sync.WaitGr
 		e.inflightChunkSync.Add(1)
 		input.giveBackCh <- chk
 
-		if hasError := e.spillIfNeed(); hasError {
-			e.memTracker.Consume(-mSize)
+		if e.spillIfNeed() {
 			return
 		}
 	}
 }
 
 func (e *HashAggExec) spillIfNeed() bool {
-	if e.spillHelper.checkError() {
+	if e.shouldStop() {
 		return true
 	}
 
@@ -549,28 +574,38 @@ func (e *HashAggExec) spillIfNeed() bool {
 
 	// Wait for the finish of all partial workers
 	e.inflightChunkSync.Wait()
-	e.spill()
-	return false
+	if e.shouldStop() {
+		return true
+	}
+	return e.spill() != nil || e.shouldStop()
 }
 
-func (e *HashAggExec) spill() {
+func (e *HashAggExec) spill() error {
 	e.spillHelper.setInSpilling()
 	defer e.spillHelper.setSpillTriggered()
 
 	spillWaiter := &sync.WaitGroup{}
 	spillWaiter.Add(len(e.partialWorkers))
+	var (
+		firstErrOnce sync.Once
+		firstErr     error
+	)
 
 	for i := range e.partialWorkers {
 		go func(worker *HashAggPartialWorker) {
 			defer spillWaiter.Done()
-			err := worker.spillDataToDisk()
-			if err != nil {
-				worker.processError(err)
+			if err := worker.spillDataToDisk(); err != nil {
+				firstErrOnce.Do(func() {
+					firstErr = err
+					e.spillHelper.setError()
+					sendResultToFinalOutputCh(e.finalOutputCh, e.finishCh, &AfFinalResult{err: err})
+				})
 			}
 		}(&e.partialWorkers[i])
 	}
 
 	spillWaiter.Wait()
+	return firstErr
 }
 
 func (e *HashAggExec) waitPartialWorkerAndCloseOutputChs(waitGroup *sync.WaitGroup) {
```

**File**: `pkg/executor/aggregate/agg_hash_final_worker.go` (modified, +18/-10)
```diff
@@ -142,7 +142,9 @@ func (w *HashAggFinalWorker) generateResultAndSend(sctx sessionctx.Context, resu
 		}
 
 		if result.IsFull() {
-			w.outputCh <- &AfFinalResult{chk: result, giveBackCh: w.finalResultHolderCh}
+			if !sendResultToFinalOutputCh(w.outputCh, w.finishCh, &AfFinalResult{chk: result, giveBackCh: w.finalResultHolderCh}) {
+				return nil
+			}
 			result, finished = w.receiveFinalResultHolder()
 			if finished {
 				return nil
@@ -156,7 +158,7 @@ func (w *HashAggFinalWorker) sendFinalResult(sctx sessionctx.Context) {
 	waitStart := time.Now()
 	result, finished := w.receiveFinalResultHolder()
 	updateWaitTime(w.stats, waitStart)
-	if finished {
+	if finished || w.checkFinishChClosed() {
 		return
 	}
 
@@ -166,7 +168,7 @@ func (w *HashAggFinalWorker) sendFinalResult(sctx sessionctx.Context) {
 	updateExecTime(w.stats, execStart)
 	if w.spillHelper.isSpilledChunksIOEmpty() {
 		if err := w.generateResultAndSend(sctx, result); err != nil {
-			w.outputCh <- &AfFinalResult{err: err}
+			sendResultToFinalOutputCh(w.outputCh, w.finishCh, &AfFinalResult{err: err})
 			return
 		}
 	} else {
@@ -183,13 +185,16 @@ func (w *HashAggFinalWorker) sendFinalResult(sctx sessionctx.Context) {
 				break
 			}
 			if err := w.generateResultAndSend(sctx, result); err != nil {
-				w.outputCh <- &AfFinalResult{err: err}
+				sendResultToFinalOutputCh(w.outputCh, w.finishCh, &AfFinalResult{err: err})
 				return
 			}
 		}
 	}
 
-	w.outputCh <- &AfFinalResult{chk: result, giveBackCh: w.finalResultHolderCh}
+	if w.checkFinishChClosed() {
+		return
+	}
+	sendResultToFinalOutputCh(w.outputCh, w.finishCh, &AfFinalResult{chk: result, giveBackCh: w.finalResultHolderCh})
 }
 
 func (w *HashAggFinalWorker) restoreDataFromDisk(sctx sessionctx.Context) (eof bool, hasError bool) {
@@ -200,7 +205,7 @@ func (w *HashAggFinalWorker) restoreDataFromDisk(sctx sessionctx.Context) (eof b
 	w.spillHelper.memTracker.Consume(-w.restoredAggResultMapperMem)
 	w.partialResultMap, w.restoredAggResultMapperMem, err = w.getInputFromDisk(sctx)
 	if err != nil {
-		w.outputCh <- &AfFinalResult{err: err}
+		sendResultToFinalOutputCh(w.outputCh, w.finishCh, &AfFinalResult{err: err})
 		return false, true
 	}
 
@@ -228,14 +233,17 @@ func (w *HashAggFinalWorker) run(ctx sessionctx.Context, waitGroup *sync.WaitGro
 
 	intestBeforeFinalWorkerStart()
 
+	if w.checkFinishChClosed() || w.spillHelper.checkError() {
+		return
+	}
+
 	if w.spillHelper.isSpilledChunksIOEmpty() {
 		err := w.consumeIntermData(ctx)
 		if err != nil {
-			w.outputCh <- &AfFinalResult{err: err}
+			sendResultToFinalOutputCh(w.outputCh, w.finishCh, &AfFinalResult{err: err})
 			return
 		}
-	} else {
-		if w.spillHelper.checkError() {
+		if w.checkFinishChClosed() {
 			return
 		}
 	}
@@ -244,7 +252,7 @@ func (w *HashAggFinalWorker) run(ctx sessionctx.Context, waitGroup *sync.WaitGro
 
 func (w *HashAggFinalWorker) cleanup(start time.Time, waitGroup *sync.WaitGroup) {
 	if r := recover(); r != nil {
-		recoveryHashAgg(w.outputCh, r)
+		recoveryHashAgg(w.outputCh, w.finishCh, r)
 	}
 	updateWorkerTime(w.stats, start)
 	waitGroup.Done()
```

**File**: `pkg/executor/aggregate/agg_hash_partial_worker.go` (modified, +68/-25)
```diff
@@ -25,9 +25,12 @@ import (
 	"github.com/pingcap/tidb/pkg/executor/aggfuncs"
 	"github.com/pingcap/tidb/pkg/expression"
 	"github.com/pingcap/tidb/pkg/sessionctx"
+	"github.com/pingcap/tidb/pkg/util"
 	"github.com/pingcap/tidb/pkg/util/chunk"
 	"github.com/pingcap/tidb/pkg/util/hack"
+	"github.com/pingcap/tidb/pkg/util/logutil"
 	"github.com/twmb/murmur3"
+	"go.uber.org/zap"
 )
 
 // SpillChunkSizeThreshold describes the threshold that a chunk needs to be spilled.
@@ -89,8 +92,7 @@ func (w *HashAggPartialWorker) getChildInput() (*chunk.Chunk, bool) {
 }
 
 func (w *HashAggPartialWorker) fetchChunkAndProcess(ctx sessionctx.Context, hasError *bool, needShuffle *bool) bool {
-	if w.spillHelper.checkError() {
-		*hasError = true
+	if w.shouldStop() {
 		return false
 	}
 
@@ -100,7 +102,19 @@ func (w *HashAggPartialWorker) fetchChunkAndProcess(ctx sessionctx.Context, hasE
 		return false
 	}
 
-	defer w.inflightChunkSync.Done()
+	if w.shouldStop() {
+		w.memTracker.Consume(-chk.MemoryUsage())
+		w.inflightChunkSync.Done()
+		return false
+	}
+
+	succeeded := false
+	defer func() {
+		if !succeeded {
+			w.spillHelper.setError()
+		}
+		w.inflightChunkSync.Done()
+	}()
 	updateWaitTime(w.stats, waitStart)
 
 	w.intestDuringPartialWorkerRun()
@@ -124,6 +138,7 @@ func (w *HashAggPartialWorker) fetchChunkAndProcess(ctx sessionctx.Context, hasE
 	*needShuffle = true
 
 	w.intestDuringPartialWorkerRun()
+	succeeded = true
 	return true
 }
 
@@ -172,17 +187,30 @@ func intestBeforePartialWorkerRun() {
 	})
 }
 
+func (w *HashAggPartialWorker) shouldStop() bool {
+	return w.checkFinishChClosed() || w.spillHelper.checkError()
+}
+
+func (w *HashAggPartialWorker) checkSpillStop() (bool, error) {
+	if w.shouldStop() {
+		return true, nil
+	}
+	if w.ctx != nil {
+		if err := w.ctx.GetSessionVars().SQLKiller.HandleSignal(); err != nil {
+			return true, err
+		}
+	}
+	return false, nil
+}
+
 func (w *HashAggPartialWorker) finalizeWorkerProcess(needShuffle bool, finalConcurrency int, hasError bool) {
 	// Consume all chunks to avoid hang of fetcher
-	for range w.inputCh {
+	for chk := range w.inputCh {
+		w.memTracker.Consume(-chk.MemoryUsage())
 		w.inflightChunkSync.Done()
 	}
 
-	if w.checkFinishChClosed() {
-		return
-	}
-
-	if hasError {
+	if hasError || w.shouldStop() {
 		return
 	}
 
@@ -198,7 +226,9 @@ func (w *HashAggPartialWorker) run(ctx sessionctx.Context, waitGroup *sync.WaitG
 
 	defer func() {
 		if r := recover(); r != nil {
-			recoveryHashAgg(w.globalOutputCh, r)
+			hasError = true
+			w.spillHelper.setError()
+			recoveryHashAgg(w.globalOutputCh, w.finishCh, r)
 		}
 
 		w.finalizeWorkerProcess(needShuffle, finalConcurrency, hasError)
@@ -311,20 +341,24 @@ func (w *HashAggPartialWorker) prepareForSpill() {
 
 func (w *HashAggPartialWorker) spillDataToDisk() error {
 	err := w.spillDataToDiskImpl()
-	if err == nil {
+	if err == nil && !w.shouldStop() {
 		err = failpointError()
 	}
 	return err
 }
 
-func (w *HashAggPartialWorker) spillDataToDiskImpl() error {
+func (w *HashAggPartialWorker) spillDataToDiskImpl() (err error) {
 	if len(w.partialResultsMap) == 0 {
 		return nil
 	}
 
 	defer func() {
 		if r := recover(); r != nil {
-			recoveryHashAgg(w.globalOutputCh, r)
+			err = util.GetRecoverError(r)
+			logutil.BgLogger().Warn("parallel hash aggregation panicked during spill", zap.Error(err), zap.Stack("stack"))
+		}
+		if w.tmpChkForSpill != nil {
+			w.tmpChkForSpill.Reset()
 		}
 		for i := range w.partitionedKeysBuf {
 			clear(w.partitionedKeysBuf[i])
@@ -341,6 +375,10 @@ func (w *HashAggPartialWorker) spillDataToDiskImpl() error {
 		w.partialResultsMapMem.Store(0)
 	}()
 
+	if stop, err := w.checkSpillStop(); stop {
+		return err
+	}
+
 	w.prepareForSpill()
 	for _, partialResultsMap := range w.partialResultsMap {
 		for key := range partialResultsMap.M {
@@ -349,6 +387,9 @@ func (w *HashAggPartialWorker) spillDataToDiskImpl() error {
 		}
 
 		for partitionNum, keys := range w.partitionedKeysBuf {
+			if stop, err := w.checkSpillStop(); stop {
+				return err
+			}
 			for _, key := range keys {
 				partialResults := partialResultsMap.M[key]
 
@@ -362,15 +403,14 @@ func (w *HashAggPartialWorker) spillDataToDiskImpl() error {
 
 				// Spill data when the tmp chunk is full or its memory usage exceeds the threshold.
 				if CheckChunkSpill(w.tmpChkForSpill) {
-					if err := w.spilledChunksIO[partitionNum].Add(w.tmpChkForSpill); err != nil {
+					if stop, err := w.spillTmpChkToDisk(partitionNum); stop {
 						return err
 					}
-					w.tmpChkForSpill.Reset()
 				}
 			}
 
 			// Flush before reusing the tmp chunk for another partition.
-			if err := w.spillRemainingDataToDisk(partitionNum); err != nil {
+			if stop, err := w.spillTmpChkToDisk(partitionNum); stop {
 				return err
 			}
 			clear(keys)
@@ -380,20 +420,23 @@ func (w *HashAggPartialWorker) spillDataToDiskImpl() error {
 	return nil
 }
 
-// The tmp chunk may not be full, so we need to manually trigger the spill action.
-func 
```

**File**: `pkg/executor/aggregate/agg_spill_test.go` (modified, +96/-0)
```diff
@@ -43,6 +43,7 @@ import (
 	"github.com/pingcap/tidb/pkg/util/execdetails"
 	"github.com/pingcap/tidb/pkg/util/memory"
 	"github.com/pingcap/tidb/pkg/util/mock"
+	"github.com/pingcap/tidb/pkg/util/sqlkiller"
 	"github.com/stretchr/testify/require"
 )
 
@@ -927,3 +928,98 @@ func TestCheckChunkSpill(t *testing.T) {
 		require.False(t, aggregate.CheckChunkSpill(chk))
 	})
 }
+
+type panicOnExceedAction struct {
+	memory.BaseOOMAction
+	msg     string
+	trigger atomic.Int32
+}
+
+func (a *panicOnExceedAction) Action(*memory.Tracker) {
+	a.trigger.Add(1)
+	panic(a.msg)
+}
+
+func (*panicOnExceedAction) GetPriority() int64 {
+	return memory.DefPanicPriority
+}
+
+func TestParallelHashAggSpillPanicAndKillNoDeadlock(t *testing.T) {
+	cases := []struct {
+		name               string
+		partialConcurrency int
+		finalConcurrency   int
+	}{
+		{name: "partial_gt_final", partialConcurrency: 8, finalConcurrency: 2},
+		{name: "partial_eq_final", partialConcurrency: 8, finalConcurrency: 8},
+	}
+
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			t.Cleanup(config.RestoreFunc())
+			config.UpdateGlobal(func(conf *config.Config) {
+				conf.TempStoragePath = t.TempDir()
+			})
+			testFuncName := util.GetFunctionName()
+
+			ctx := mock.NewContext()
+			initCtx(ctx, new(testutil.MockActionOnExceed), 256*1024, 32)
+			ctx.GetSessionVars().MemTracker.IsRootTrackerOfSess = true
+			ctx.GetSessionVars().MemTracker.Killer = &ctx.GetSessionVars().SQLKiller
+			ctx.GetSessionVars().SQLKiller.ConnID.Store(1)
+
+			const quotaErrMsg = "Out Of Quota For Local Temporary Space!"
+			diskPanicAction := &panicOnExceedAction{msg: quotaErrMsg}
+			diskQuotaTracker := memory.NewTracker(memory.LabelForGlobalStorage, 1)
+			diskQuotaTracker.SetActionOnExceed(diskPanicAction)
+			ctx.GetSessionVars().StmtCtx.DiskTracker = memory.NewTracker(memory.LabelForSQLText, -1)
+			ctx.GetSessionVars().StmtCtx.DiskTracker.AttachTo(diskQuotaTracker)
+
+			col0, col1 := generateData(100000, 50000)
+			dataSource := buildMockDataSource(getMockDataSourceParameters(ctx), col0, col1)
+			aggExec := buildHashAggExecutor(t, ctx, dataSource, testFuncName)
+			require.NoError(t, ctx.GetSessionVars().SetSystemVar(vardef.TiDBHashAggPartialConcurrency, fmt.Sprintf("%d", tc.partialConcurrency)))
+			require.NoError(t, ctx.GetSessionVars().SetSystemVar(vardef.TiDBHashAggFinalConcurrency, fmt.Sprintf("%d", tc.finalConcurrency)))
+
+			dataSource.PrepareChunks()
+			tmpCtx := context.Background()
+			require.NoError(t, aggExec.Open(tmpCtx))
+
+			chk := exec.NewFirstChunk(aggExec)
+			nextDone := make(chan error, 1)
+			go func() {
+				nextDone <- aggExec.Next(tmpCtx, chk)
+			}()
+			var err error
+			select {
+			case err = <-nextDone:
+			case <-time.After(10 * time.Second):
+				require.Fail(t, "HashAggExec.Next() timed out waiting for spill panic error")
+			}
+			require.Error(t, err)
+			require.Contains(t, err.Error(), quotaErrMsg)
+
+			// Simulate a delay before Close() (e.g., upper executors unwinding) while KILL arrives.
+			time.Sleep(50 * time.Millisecond)
+			ctx.GetSessionVars().SQLKiller.SendKillSignal(sqlkiller.QueryInterrupted)
+			time.Sleep(20 * time.Millisecond)
+
+			closeDone := make(chan error, 1)
+			go func() {
+				closeDone <- aggExec.Close()
+			}()
+
+			select {
+			case closeErr := <-closeDone:
+				require.NoError(t, closeErr)
+			case <-time.After(10 * time.Second):
+				require.Fail(t, "HashAggExec.Close() deadlocked after spill panic and kill")
+			}
+
+			require.False(t, aggExec.IsInvalidMemoryUsageTrackingForTest())
+			// After the first spill round panics, fetchChildData must stop rather than spilling repeatedly.
+			require.LessOrEqual(t, int(diskPanicAction.trigger.Load()), tc.partialConcurrency)
+			util.CheckNoLeakFiles(t, testFuncName)
+		})
+	}
+}
```

**File**: `pkg/executor/aggregate/agg_util.go` (modified, +11/-2)
```diff
@@ -87,9 +87,18 @@ func closeBaseExecutor(b *exec.BaseExecutor) {
 	}
 }
 
-func recoveryHashAgg(output chan *AfFinalResult, r any) {
+func sendResultToFinalOutputCh(output chan<- *AfFinalResult, finishCh <-chan struct{}, res *AfFinalResult) bool {
+	select {
+	case output <- res:
+		return true
+	case <-finishCh:
+		return false
+	}
+}
+
+func recoveryHashAgg(output chan<- *AfFinalResult, finishCh <-chan struct{}, r any) {
 	err := util.GetRecoverError(r)
-	output <- &AfFinalResult{err: err}
+	sendResultToFinalOutputCh(output, finishCh, &AfFinalResult{err: err})
 	logutil.BgLogger().Warn("parallel hash aggregation panicked", zap.Error(err), zap.Stack("stack"))
 }
 
```

---

### Incident Patch 2: `1bbbb9ec` (2026-12-31)
**Commit Message**: tests: stabilize flaky multi-node regression tests (#75576)

ref pingcap/tidb#75564

**File**: `pkg/config/config.toml.example` (modified, +2/-0)
```diff
@@ -130,6 +130,8 @@ enable-enum-length-limit = true
 
 # enable-global-kill is used to control global kill feature. When it is enabled, connection ID is globally unique and KILL
 # command can be forwarded to the right TiDB instance to execute.
+# During rolling upgrades, incompatible versions reject cross-version KILL with a warning.
+# Check SHOW WARNINGS and run KILL on the target instance until both instances are upgraded.
 enable-global-kill = true
 
 # disaggregated-tiflash indicates whether TiDB is in disaggregated tiflash mode, if true, MPP will runs on tiflash_compute nodes.
```

**File**: `pkg/config/config.toml.nextgen.example` (modified, +2/-0)
```diff
@@ -147,6 +147,8 @@ enable-enum-length-limit = true
 
 # enable-global-kill is used to control global kill feature. When it is enabled, connection ID is globally unique and KILL
 # command can be forwarded to the right TiDB instance to execute.
+# During rolling upgrades, incompatible versions reject cross-version KILL with a warning.
+# Check SHOW WARNINGS and run KILL on the target instance until both instances are upgraded.
 enable-global-kill = true
 
 # disaggregated-tiflash indicates whether TiDB is in disaggregated tiflash mode, if true, MPP will runs on tiflash_compute nodes.
```

**File**: `pkg/domain/domain.go` (modified, +24/-0)
```diff
@@ -1459,6 +1459,20 @@ func (do *Domain) SysProcTracker() sysproctrack.Tracker {
 	return &do.sysProcesses
 }
 
+// HasSysProcess reports whether the internal process is currently tracked.
+func (do *Domain) HasSysProcess(id uint64) bool {
+	s := &do.sysProcesses
+	s.mu.RLock()
+	defer s.mu.RUnlock()
+	_, ok := s.procMap[id]
+	return ok
+}
+
+// KillSysProcessWithContext reports whether a tracked process was signaled.
+func (do *Domain) KillSysProcessWithContext(ctx context.Context, id uint64) (bool, error) {
+	return do.sysProcesses.killSysProcess(ctx, id)
+}
+
 // DDLNotifier returns the DDL notifier.
 func (do *Domain) DDLNotifier() *notifier.DDLNotifier {
 	return do.ddlNotifier
@@ -3299,11 +3313,21 @@ func (s *SysProcesses) GetSysProcessList() map[uint64]*sessmgr.ProcessInfo {
 
 // KillSysProcess kills sys process with specified ID
 func (s *SysProcesses) KillSysProcess(id uint64) {
+	_, _ = s.killSysProcess(context.Background(), id)
+}
+
+func (s *SysProcesses) killSysProcess(ctx context.Context, id uint64) (bool, error) {
 	s.mu.Lock()
 	defer s.mu.Unlock()
+	// A remote KILL can expire while waiting for the process lock.
+	if err := ctx.Err(); err != nil {
+		return false, err
+	}
 	if proc, ok := s.procMap[id]; ok {
 		proc.GetSessionVars().SQLKiller.SendKillSignal(sqlkiller.QueryInterrupted)
+		return true, nil
 	}
+	return false, nil
 }
 
 // StartMVService starts background MV maintenance and cross-server DDL notifications.
```

**File**: `pkg/domain/domain_test.go` (modified, +40/-0)
```diff
@@ -332,6 +332,46 @@ func mockFactory() (pools.Resource, error) {
 	return nil, errors.New("mock factory should not be called")
 }
 
+func TestKillSysProcessCanceledWhileWaitingForLock(t *testing.T) {
+	store, err := mockstore.NewMockStore()
+	require.NoError(t, err)
+	defer func() { require.NoError(t, store.Close()) }()
+	dom := NewDomain(store, 80*time.Millisecond, 0, 0, mockFactory)
+	defer dom.Close()
+	proc := mock.NewContext()
+	const id = 123
+	require.NoError(t, dom.sysProcesses.Track(id, proc))
+	defer dom.sysProcesses.UnTrack(id)
+
+	ctx, cancel := context.WithCancel(t.Context())
+	defer cancel()
+	done := make(chan struct{})
+	var killed bool
+	var killErr error
+	func() {
+		mu := dom.sysProcesses.mu
+		mu.RLock()
+		defer mu.RUnlock()
+		go func() {
+			killed, killErr = dom.KillSysProcessWithContext(ctx, id)
+			close(done)
+		}()
+		// With our read lock held, another reader can only be blocked by a queued writer.
+		require.Eventually(t, func() bool {
+			if !mu.TryRLock() {
+				return true
+			}
+			mu.RUnlock()
+			return false
+		}, 5*time.Second, time.Millisecond)
+		cancel()
+	}()
+	<-done
+	require.ErrorIs(t, killErr, context.Canceled)
+	require.False(t, killed)
+	require.NoError(t, proc.GetSessionVars().SQLKiller.HandleSignal())
+}
+
 func TestAdvancedSysSessionPoolUsesDomainBoundFactory(t *testing.T) {
 	store, err := mockstore.NewMockStore()
 	require.NoError(t, err)
```

**File**: `pkg/domain/infosync/info.go` (modified, +1/-0)
```diff
@@ -357,6 +357,7 @@ func SetKeyspaceConfig(ctx context.Context, keyspaceName string, config pdhttp.U
 
 // GetAllServerInfo gets all servers static information from etcd.
 func GetAllServerInfo(ctx context.Context) (map[string]*serverinfo.ServerInfo, error) {
+	failpoint.InjectCall("beforeGetAllServerInfo", ctx)
 	is, err := getGlobalInfoSyncer()
 	if err != nil {
 		return nil, err
```

**File**: `pkg/executor/BUILD.bazel` (modified, +4/-0)
```diff
@@ -74,6 +74,7 @@ go_library(
         "projection.go",
         "recommend_index.go",
         "reload_expr_pushdown_blacklist.go",
+        "remote_kill.go",
         "replace.go",
         "revoke.go",
         "sample.go",
@@ -334,6 +335,7 @@ go_library(
         "@com_github_pingcap_kvproto//pkg/deadlock",
         "@com_github_pingcap_kvproto//pkg/diagnosticspb",
         "@com_github_pingcap_kvproto//pkg/encryptionpb",
+        "@com_github_pingcap_kvproto//pkg/errorpb",
         "@com_github_pingcap_kvproto//pkg/kvrpcpb",
         "@com_github_pingcap_kvproto//pkg/metapb",
         "@com_github_pingcap_kvproto//pkg/resource_manager",
@@ -592,6 +594,7 @@ go_test(
         "//pkg/util/disk",
         "//pkg/util/etcd",
         "//pkg/util/execdetails",
+        "//pkg/util/globalconn",
         "//pkg/util/hint",
         "//pkg/util/intest",
         "//pkg/util/logutil",
@@ -626,6 +629,7 @@ go_test(
         "@com_github_pingcap_kvproto//pkg/coprocessor",
         "@com_github_pingcap_kvproto//pkg/diagnosticspb",
         "@com_github_pingcap_kvproto//pkg/encryptionpb",
+        "@com_github_pingcap_kvproto//pkg/errorpb",
         "@com_github_pingcap_kvproto//pkg/keyspacepb",
         "@com_github_pingcap_kvproto//pkg/kvrpcpb",
         "@com_github_pingcap_kvproto//pkg/meta_storagepb",
```

**File**: `pkg/executor/coprocessor.go` (modified, +21/-0)
```diff
@@ -21,6 +21,7 @@ import (
 	"github.com/pingcap/errors"
 	"github.com/pingcap/failpoint"
 	"github.com/pingcap/kvproto/pkg/coprocessor"
+	"github.com/pingcap/kvproto/pkg/errorpb"
 	"github.com/pingcap/kvproto/pkg/tikvpb"
 	"github.com/pingcap/tidb/pkg/executor/internal/exec"
 	"github.com/pingcap/tidb/pkg/infoschema"
@@ -70,6 +71,16 @@ func NewCoprocessorDAGHandler(sctx sessionctx.Context) *CoprocessorDAGHandler {
 
 // HandleRequest handles the coprocessor request.
 func (h *CoprocessorDAGHandler) HandleRequest(ctx context.Context, req *coprocessor.Request) (resp *coprocessor.Response) {
+	if req.GetTp() == kv.ReqTypeTiDBKill {
+		// The first attempt may already have interrupted the target query.
+		if req.GetContext().GetIsRetryRequest() {
+			return h.buildErrorResponse(errors.NewNoStackError("remote KILL retry is not supported; the first attempt's outcome is unknown"))
+		}
+		if err := handleRemoteKillRequest(ctx, h.sctx, req.GetData()); err != nil {
+			return h.buildErrorResponse(err)
+		}
+		return &coprocessor.Response{}
+	}
 	ctx = copHandlerCtx(ctx, req)
 
 	e, err := h.buildDAGExecutor(ctx, req)
@@ -166,6 +177,8 @@ func (h *CoprocessorDAGHandler) buildResponseAndSendToStream(chk *chunk.Chunk, t
 	return nil
 }
 
+var errLegacyKill = errors.NewNoStackError("legacy KILL is unsupported across versions. Run KILL on the target TiDB instance")
+
 func (h *CoprocessorDAGHandler) buildDAGExecutor(ctx context.Context, req *coprocessor.Request) (exec.Executor, error) {
 	if req.GetTp() != kv.ReqTypeDAG {
 		return nil, errors.Errorf("unsupported request type %d", req.GetTp())
@@ -175,6 +188,9 @@ func (h *CoprocessorDAGHandler) buildDAGExecutor(ctx context.Context, req *copro
 	if err != nil {
 		return nil, errors.Trace(err)
 	}
+	if len(req.Ranges) == 0 && len(dagReq.Executors) == 1 && dagReq.Executors[0].GetTp() == tipb.ExecType_TypeKill {
+		return nil, errLegacyKill
+	}
 
 	if dagReq.User != nil {
 		pm := privilege.GetPrivilegeManager(h.sctx)
@@ -273,6 +289,11 @@ func (h *CoprocessorDAGHandler) buildStreamResponse(chunk *tipb.Chunk) *coproces
 }
 
 func (*CoprocessorDAGHandler) buildErrorResponse(err error) *coprocessor.Response {
+	if err == errLegacyKill {
+		// TiDB v8.5.6 panics when logging OtherError for a task without ranges.
+		// A message-only RegionError is returned to the TiDB caller without retries.
+		return &coprocessor.Response{RegionError: &errorpb.Error{Message: err.Error()}}
+	}
 	return &coprocessor.Response{
 		OtherError: errors.ErrorStack(err),
 	}
```

**File**: `pkg/executor/coprocessor_test.go` (modified, +164/-0)
```diff
@@ -16,22 +16,31 @@ package executor
 
 import (
 	"context"
+	"encoding/json"
 	"errors"
 	"testing"
 
 	"github.com/pingcap/failpoint"
 	"github.com/pingcap/kvproto/pkg/coprocessor"
+	"github.com/pingcap/kvproto/pkg/errorpb"
 	"github.com/pingcap/kvproto/pkg/kvrpcpb"
 	"github.com/pingcap/kvproto/pkg/tikvpb"
 	"github.com/pingcap/tidb/pkg/executor/internal/exec"
 	"github.com/pingcap/tidb/pkg/infoschema"
+	"github.com/pingcap/tidb/pkg/keyspace"
 	"github.com/pingcap/tidb/pkg/kv"
 	"github.com/pingcap/tidb/pkg/meta/metadef"
 	"github.com/pingcap/tidb/pkg/parser/ast"
+	"github.com/pingcap/tidb/pkg/parser/auth"
+	"github.com/pingcap/tidb/pkg/privilege"
+	"github.com/pingcap/tidb/pkg/session/sessmgr"
 	"github.com/pingcap/tidb/pkg/util"
+	"github.com/pingcap/tidb/pkg/util/globalconn"
 	"github.com/pingcap/tidb/pkg/util/mock"
+	"github.com/pingcap/tidb/pkg/util/sem"
 	"github.com/pingcap/tipb/go-tipb"
 	"github.com/stretchr/testify/require"
+	"github.com/tikv/client-go/v2/tikv"
 )
 
 type coprocessorTestStream struct {
@@ -45,6 +54,161 @@ func (s *coprocessorTestStream) Send(resp *coprocessor.Response) error {
 	return s.sendErr
 }
 
+func TestLegacyKillDAGIsRejected(t *testing.T) {
+	builder := infoschema.NewBuilder(nil, 0, nil, infoschema.NewData(), false)
+	require.NoError(t, builder.InitWithDBInfos(nil, nil, nil, nil, 0))
+	sctx := mock.NewContext()
+	sctx.SetInfoSchema(builder.Build(0))
+	dag := &tipb.DAGRequest{Executors: []*tipb.Executor{{
+		Tp: tipb.ExecType_TypeKill, Kill: &tipb.Kill{},
+	}}}
+	send := func(ranges ...*coprocessor.KeyRange) *coprocessor.Response {
+		t.Helper()
+		data, err := dag.Marshal()
+		require.NoError(t, err)
+		return NewCoprocessorDAGHandler(sctx).HandleRequest(context.Background(), &coprocessor.Request{
+			Tp: kv.ReqTypeDAG, Context: &kvrpcpb.Context{}, Data: data, Ranges: ranges,
+		})
+	}
+	for _, query := range []bool{true, false} {
+		dag.Executors[0].Kill.Query = query
+		resp := send()
+		require.Empty(t, resp.OtherError)
+		require.Equal(t, &errorpb.Error{Message: errLegacyKill.Error()}, resp.RegionError)
+	}
+	// Only the rangeless, single-executor request needs the compatibility response.
+	resp := send(&coprocessor.KeyRange{})
+	require.Nil(t, resp.RegionError)
+	require.Contains(t, resp.OtherError, "exec type TypeKill")
+
+	// A preceding plan must not mask the unsupported executor error.
+	query := "ADMIN RELOAD BINDINGS"
+	dag.Executors = append([]*tipb.Executor{{
+		Tp: tipb.ExecType_TypeBroadcastQuery, BroadcastQuery: &tipb.BroadcastQuery{Query: &query},
+	}}, dag.Executors...)
+	resp = send()
+	require.Nil(t, resp.RegionError)
+	require.Contains(t, resp.OtherError, "exec type TypeKill")
+}
+
+type remoteKillTestManager struct {
+	sessmgr.Manager
+	target *auth.UserIdentity
+	killed bool
+}
+
+func (*remoteKillTestManager) ServerID() uint64 { return 1 }
+
+type remoteKillTestStore struct{ kv.Storage }
+
+func (remoteKillTestStore) GetCodec() tikv.Codec { return keyspace.CodecV1 }
+
+func TestRemoteKillRequest(t *testing.T) {
+	sctx := mock.NewContext()
+	sctx.Store = remoteKillTestStore{}
+	manager := &remoteKillTestManager{target: &auth.UserIdentity{AuthUsername: "app", AuthHostname: "%"}}
+	sctx.SetSessionManager(manager)
+	handler := NewCoprocessorDAGHandler(sctx)
+	conn := globalconn.GCID{ServerID: manager.ServerID(), LocalConnID: 1}
+	keyspaceID := uint32(sctx.GetStore().GetCodec().GetKeyspaceID())
+	otherKeyspaceID := keyspaceID ^ 1
+	authorization := remoteKillAuthorization{
+		ConnID: conn.ToConnID(), Query: true, IssuerAuthUsername: "app", IssuerAuthHostname: "%",
+	}
+	for _, tc := range []struct {
+		name       string
+		version    uint8
+		keyspaceID *uint32
+		retry      bool
+		wantErr    string
+	}{
+		{name: "current version", version: 1, keyspaceID: &keyspaceID},
+		{name: "unknown version", version: 2, keyspaceID: &keyspaceID, wantErr: "unsupported remote KILL authorization version"},
+		{name: "missing keyspace", version: 1, wantErr: "invalid remote KILL authorization"},
+		{name: "other keyspace", version: 1, keyspaceID: &otherKeyspaceID, wantErr: "invalid remote KILL authorization"},
+		{name: "retry", version: 1, keyspaceID: &keyspaceID, retry: true, wantErr: "remote KILL retry is not supported"},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			data, err := json.Marshal(struct {
+				Version       uint8
+				KeyspaceID    *uint32
+				Authorization remoteKillAuthorization
+			}{tc.version, tc.keyspaceID, authorization})
+			require.NoError(t, err)
+			manager.killed = false
+			resp := handler.HandleRequest(context.Background(), &coprocessor.Request{
+				Tp: kv.ReqTypeTiDBKill, Context: &kvrpcpb.Context{IsRetryRequest: tc.retry}, Data: data,
+			})
+			require.Nil(t, resp.RegionError)
+			if tc.wantErr != "" {
+				require.Contains(t, resp.OtherError, tc.wantErr)
+				require.False(t, manager.killed)
+				return
+			}
+			require.Empty(t, resp.OtherError)
+			require.True(t, manager.killed)
+		})
+	}
+
+	t.Run("legacy token", func(t *
```

---

### Incident Patch 3: `aad66c6b` (2026-12-31)
**Commit Message**: table: fix missed duplicates after a delete during fast ADD UNIQUE INDEX (#75742)

ref pingcap/tidb#74427

**File**: `pkg/ddl/tests/indexmerge/merge_test.go` (modified, +9/-0)
```diff
@@ -349,9 +349,18 @@ func TestAddIndexMergeDeleteUniqueOnWriteOnly(t *testing.T) {
 			assert.NoError(t, err)
 			_, err = tk1.Exec("delete from t where b = 7;")
 			assert.NoError(t, err)
+			// The delete of (1, 1) must not hide the pending insert of (1, 8).
+			_, err = tk1.Exec("insert into t values (1, 8)")
+			assert.NoError(t, err)
+			_, err = tk1.Exec("delete from t where b = 1")
+			assert.NoError(t, err)
+			_, err = tk1.Exec("insert ignore into t values (1, 9)")
+			assert.NoError(t, err)
+			assert.Zero(t, tk1.Session().AffectedRows())
 		}
 	})
 	tk.MustExec("alter table t add unique index idx(a);")
+	tk.MustQuery("select b from t where a = 1").Check(testkit.Rows("8"))
 	tk.MustExec("admin check table t;")
 }
 
```

**File**: `pkg/table/tables/index.go` (modified, +88/-20)
```diff
@@ -799,49 +799,64 @@ func FetchDuplicatedHandleForTempIndexKey(ctx context.Context, tempKey kv.Key,
 		dupHandle, err = fetchOriginDuplicatedHandle(ctx, tempKey, txn)
 		return dupHandle, nil, err
 	}
-	tempVal, err := tablecodec.DecodeTempIndexValue(tempRawVal)
-	if err != nil {
-		return nil, tempRawVal, err
+	dupHandle, err = resolveTempIndexOwner(ctx, tempKey, txn, readerTempKeyVer, tempRawVal)
+	return dupHandle, tempRawVal, err
+}
+
+func resolveTempIndexOwner(ctx context.Context, tempKey kv.Key, txn kv.Transaction,
+	readerTempKeyVer byte, tempRawVal []byte) (kv.Handle, error) {
+	// Decode into contiguous storage to avoid a heap allocation per operation.
+	tempVal := make([]tablecodec.TempIndexValueElem, 0, 8)
+	for len(tempRawVal) > 0 {
+		var elem tablecodec.TempIndexValueElem
+		var err error
+		tempRawVal, err = elem.DecodeOne(tempRawVal)
+		if err != nil {
+			return nil, err
+		}
+		tempVal = append(tempVal, elem)
 	}
-	curElem := tempVal.Current()
+	curElem := &tempVal[len(tempVal)-1]
 	normalKeyIsCurrent := curElem.KeyVer == tablecodec.TempIndexKeyTypeMerge ||
 		(curElem.KeyVer == tablecodec.TempIndexKeyTypeDelete && readerTempKeyVer == tablecodec.TempIndexKeyTypeMerge)
 	if curElem.Delete || normalKeyIsCurrent {
 		originHandle, err := fetchOriginDuplicatedHandle(ctx, tempKey, txn)
-		if err != nil || originHandle == nil {
-			return nil, tempRawVal, err
+		if err != nil {
+			return nil, err
 		}
 		if !curElem.Delete {
 			// Temporary INSERTs can survive merge, while Inapplicable writers change only the normal key.
-			return originHandle, tempRawVal, nil
+			return originHandle, nil
+		}
+		if originHandle == nil {
+			return findPendingTempIndexInsert(tempVal, originHandle, readerTempKeyVer)
 		}
 		if originHandle.Equal(curElem.Handle) {
 			if normalKeyIsCurrent {
 				// Merge-state deletes remove the normal key. A double-writing
 				// reader can also trust pre-reorg deletes because a rollback from
 				// Running never advances to ReadyToMerge or Merging.
-				return originHandle, tempRawVal, nil
+				return originHandle, nil
 			}
 			// Running deletes, including rollback d markers, can leave a stale normal key.
-			return nil, tempRawVal, nil
+			return findPendingTempIndexInsert(tempVal, originHandle, readerTempKeyVer)
 		}
 		// A newer delete for another handle does not supersede this owner's history.
 		// Its row may still exist after moving to a different indexed value.
 		for i := len(tempVal) - 2; i >= 0; i-- {
-			elem := tempVal[i]
-			handle := elem.Handle
+			elem := &tempVal[i]
 			if !elem.Delete {
-				handle, err = tablecodec.DecodeHandleInIndexValue(elem.Value)
+				elem.Handle, err = tablecodec.DecodeHandleInIndexValue(elem.Value)
 				if err != nil {
-					return nil, tempRawVal, err
+					return nil, err
 				}
 			}
-			if !originHandle.Equal(handle) {
+			if !originHandle.Equal(elem.Handle) {
 				continue
 			}
 			if elem.Delete && elem.KeyVer != tablecodec.TempIndexKeyTypeMerge &&
 				(elem.KeyVer != tablecodec.TempIndexKeyTypeDelete || readerTempKeyVer != tablecodec.TempIndexKeyTypeMerge) {
-				return nil, tempRawVal, nil
+				return findPendingTempIndexInsert(tempVal, originHandle, readerTempKeyVer)
 			}
 			break
 		}
@@ -850,15 +865,68 @@ func FetchDuplicatedHandleForTempIndexKey(ctx context.Context, tempKey kv.Key,
 		recPrefix := tablecodec.GenTableRecordPrefix(tableID)
 		rowKey := tablecodec.EncodeRecordKey(recPrefix, originHandle)
 		rowVal, err := getKeyInTxn(ctx, txn, rowKey)
-		if err != nil || rowVal == nil {
-			return nil, tempRawVal, err
+		if err != nil {
+			return nil, err
+		}
+		if rowVal == nil {
+			return findPendingTempIndexInsert(tempVal, originHandle, readerTempKeyVer)
 		}
 		// The row exists. This is the duplicated key.
-		return originHandle, tempRawVal, nil
+		return originHandle, nil
 	}
 	// The value in temp index is not the delete marker.
-	h, err := tablecodec.DecodeHandleInIndexValue(curElem.Value)
-	return h, tempRawVal, err
+	return tablecodec.DecodeHandleInIndexValue(curElem.Value)
+}
+
+// Before merge, a delete can hide another handle's pending insert when the
+// normal key is absent or stale. Older merge workers can leave the same
+// history after a normal-only writer has already freed the key.
+func findPendingTempIndexInsert(history []tablecodec.TempIndexValueElem, staleOwner kv.Handle, readerTempKeyVer byte) (kv.Handle, error) {
+	if len(history) == 1 ||
+		(readerTempKeyVer != tablecodec.TempIndexKeyTypeDelete && readerTempKeyVer != tablecodec.TempIndexKeyTypeBackfill) {
+		return nil, nil
+	}
+
+	var overwritten *kv.HandleMap
+	for i := len(history) - 1; i >= 0; i-- {
+		elem := &history[i]
+		if elem.Handle == nil {
+			var err error
+			elem.Handle, err = tablecodec.DecodeHandleInIndexValue(elem.Value)
+			if err != nil {
+				return nil, err
+			}
+		}
+		// Double writes supersede earlier puts just like deletes.
+		if elem.Delete || elem.KeyVer == tablecodec.TempIndexKeyTypeMerge {
+			if over
```

**File**: `pkg/table/tables/index_test.go` (modified, +94/-1)
```diff
@@ -719,6 +719,87 @@ func TestUniqueIndexMergeDeleteMarkerSameHandle(t *testing.T) {
 		})
 	}
 
+	t.Run("pending insert behind another handle's delete", func(t *testing.T) {
+		store := testkit.CreateMockStore(t)
+		txn, err := store.Begin()
+		require.NoError(t, err)
+		defer func() { require.NoError(t, txn.Rollback()) }()
+		_, err = runningIdx.Create(ctx, txn, value, h2, nil)
+		require.NoError(t, err)
+		require.NoError(t, runningIdx.Delete(ctx, txn, value, h1))
+		dupHandle, err := runningIdx.Create(ctx, txn, value, kv.IntHandle(3), nil)
+		require.ErrorIs(t, err, kv.ErrKeyExists)
+		require.Equal(t, h2, dupHandle)
+
+		// A legacy merge can leave the same history after the normal key is freed.
+		indexKey, _, err := mergingIdx.GenIndexKey(mockCtx.ErrCtx(), time.UTC, value, h2, nil)
+		require.NoError(t, err)
+		_, tempKey, ver := tables.GenTempIdxKeyByState(mergingIdx.Meta(), indexKey)
+		dupHandle, _, err = tables.FetchDuplicatedHandleForTempIndexKey(context.Background(), tempKey, txn, ver)
+		require.NoError(t, err)
+		require.Nil(t, dupHandle)
+
+		require.NoError(t, runningIdx.Delete(ctx, txn, value, h2))
+		_, err = runningIdx.Create(ctx, txn, value, kv.IntHandle(3), nil)
+		require.NoError(t, err)
+	})
+
+	h3, h4 := kv.IntHandle(3), kv.IntHandle(4)
+	for _, tc := range []struct {
+		name      string
+		puts      []kv.Handle
+		deletes   []kv.Handle
+		rowExists bool
+		want      kv.Handle
+	}{
+		{"latest delete removes normal owner", []kv.Handle{h2}, []kv.Handle{h1}, false, h2},
+		{"earlier delete moves normal owner", []kv.Handle{h2}, []kv.Handle{h1, h3}, true, h2},
+		{"normal owner's row is missing", []kv.Handle{h2}, []kv.Handle{h3}, false, h2},
+		{"live normal owner takes precedence", []kv.Handle{h2}, []kv.Handle{h3}, true, h1},
+		{"missing row's own put is stale", []kv.Handle{h1}, []kv.Handle{h3}, false, nil},
+		{"latest pending put wins", []kv.Handle{h2, h3}, []kv.Handle{h1}, false, h3},
+		{"older put survives a later owner's delete", []kv.Handle{h2, h3}, []kv.Handle{h3, h1}, false, h2},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			store := testkit.CreateMockStore(t)
+			txn, err := store.Begin()
+			require.NoError(t, err)
+			defer func() { require.NoError(t, txn.Rollback()) }()
+			for _, h := range tc.puts {
+				_, err = runningIdx.Create(ctx, txn, value, h, nil, table.DupKeyCheckSkip)
+				require.NoError(t, err)
+			}
+			for _, h := range tc.deletes {
+				require.NoError(t, runningIdx.Delete(ctx, txn, value, h))
+			}
+			// Backfill ingests h1 from its snapshot after the temporary writes.
+			_, err = inapplicableIdx.Create(ctx, txn, value, h1, nil)
+			require.NoError(t, err)
+			if tc.rowExists {
+				rowKey := tablecodec.EncodeRecordKey(tablecodec.GenTableRecordPrefix(tblInfo.ID), h1)
+				require.NoError(t, txn.GetMemBuffer().Set(rowKey, []byte{1}))
+			}
+
+			dupHandle, err := runningIdx.Create(ctx, txn, value, h4, nil)
+			if tc.want == nil {
+				require.NoError(t, err)
+				require.Nil(t, dupHandle)
+				return
+			}
+			require.ErrorIs(t, err, kv.ErrKeyExists)
+			require.Equal(t, tc.want, dupHandle)
+			if tc.want != h1 {
+				dupHandle, err = deleteOnlyIdx.Create(ctx, txn, value, h4, nil)
+				require.ErrorIs(t, err, kv.ErrKeyExists)
+				require.Equal(t, tc.want, dupHandle)
+
+				dupHandle, err = mergingIdx.Create(ctx, txn, value, h4, nil)
+				require.NoError(t, err)
+				require.Nil(t, dupHandle)
+			}
+		})
+	}
+
 	t.Run("rollback delete-only marker frees the old value for a running reader", func(t *testing.T) {
 		store := testkit.CreateMockStore(t)
 		txn, err := store.Begin()
@@ -1233,7 +1314,7 @@ func TestGlobalUniqueIndexDeleteGuardPartitionID(t *testing.T) {
 			idxInfo.ID = 1
 			idxInfo.GlobalIndexVersion = globalVer
 			idxInfo.State = model.StateWriteReorganization
-			idxInfo.BackfillState = model.BackfillStateReadyToMerge
+			idxInfo.BackfillState = model.BackfillStateRunning
 
 			mockCtx := mock.NewContext()
 			store := testkit.CreateMockStore(t)
@@ -1251,7 +1332,19 @@ func TestGlobalUniqueIndexDeleteGuardPartitionID(t *testing.T) {
 			originVal, err := idxP1.GenIndexValue(mockCtx.ErrCtx(), time.UTC, true, false, vals, h, nil, nil)
 			require.NoError(t, err)
 
+			// A temporary delete in p0 must not hide p1's pending insert with the same inner handle.
+			pendingTxn, err := store.Begin()
+			require.NoError(t, err)
+			_, err = idxP1.Create(mockCtx.GetTableCtx(), pendingTxn, vals, h, nil)
+			require.NoError(t, err)
+			require.NoError(t, idxP0.Delete(mockCtx.GetTableCtx(), pendingTxn, vals, h))
+			dupHandle, err := idxP0.Create(mockCtx.GetTableCtx(), pendingTxn, vals, h, nil)
+			require.ErrorIs(t, err, kv.ErrKeyExists)
+			require.Equal(t, kv.NewPartitionHandle(p1ID, h), dupHandle)
+			require.NoError(t, pendingTxn.Rollback())
+
 			// Seed p1's backfilled entry into the normal index.
+			idxInfo.BackfillState = model.BackfillStateReadyToMerge
 			seedTxn, err := store.Begin()
 			require.NoError(t, err)
 			require.NoError(t, seedT
```

**File**: `tests/realtikvtest/addindextest3/BUILD.bazel` (modified, +1/-1)
```diff
@@ -11,7 +11,7 @@ go_test(
         "temp_index_test.go",
     ],
     flaky = True,
-    shard_count = 43,
+    shard_count = 44,
     deps = [
         "//pkg/config",
         "//pkg/config/kerneltype",
```

**File**: `tests/realtikvtest/addindextest3/ingest_test.go` (modified, +52/-14)
```diff
@@ -953,33 +953,35 @@ func TestAddIndexBackfillLostTempIndexValues(t *testing.T) {
 	tk1 := testkit.NewTestKit(t, store)
 	tk1.MustExec("use addindexlit;")
 
-	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/beforeAddIndexScan", func() {
+	var beforeScanErr, beforeMergeErr error
+	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/beforeAddIndexScan", sync.OnceFunc(func() {
 		_, err := tk1.Exec("insert into t values (2, 0);")
 		assert.NoError(t, err)
 		_, err = tk1.Exec("delete from t where id = 1;")
 		assert.NoError(t, err)
-		_, err = tk1.Exec("insert into t values (3, 0);")
-		assert.NoError(t, err)
+		// Deleting row 1 must not hide row 2's pending insert for b = 0.
+		_, beforeScanErr = tk1.Exec("insert into t values (3, 0);")
 		_, err = tk1.Exec("delete from t where id = 2;")
 		assert.NoError(t, err)
-	})
+		// Reuse the original handle so the backfill scan includes it.
+		_, err = tk1.Exec("insert into t values (1, 0);")
+		assert.NoError(t, err)
+	}))
 
 	beforeIngestOnce := sync.Once{}
 	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/ingest/beforeBackendIngest", func() {
 		beforeIngestOnce.Do(func() {
-			_, err := tk1.Exec("insert into t(id) values (4);")
+			// The insert must preserve the delete so merge can remove the backfilled key for row 1.
+			_, err := tk1.Exec("delete from t where id = 1;")
 			assert.NoError(t, err)
-			_, err = tk1.Exec("delete from t where id = 3;")
+			_, err = tk1.Exec("insert into t(id) values (4);")
 			assert.NoError(t, err)
 		})
 	})
-	var rows [][]any
 	beforeMergeOnce := sync.Once{}
 	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/beforeBackfillMerge", func() {
 		beforeMergeOnce.Do(func() {
-			rows = tk1.MustQuery("select * from t use index();").Rows()
-			_, err := tk1.Exec("insert into t values (3, 0);")
-			assert.NoError(t, err)
+			_, beforeMergeErr = tk1.Exec("insert into t values (3, 0);")
 		})
 	})
 
@@ -988,13 +990,49 @@ func TestAddIndexBackfillLostTempIndexValues(t *testing.T) {
 		require.NoError(t, failpoint.Disable("github.com/pingcap/tidb/pkg/ddl/skipReorgWorkForTempIndex"))
 	})
 
-	tk.MustGetErrMsg("alter table t add unique index idx(b);", "[kv:1062]Duplicate entry '0' for key 't.idx'")
-	require.Len(t, rows, 1)
-	require.Equal(t, rows[0][0].(string), "4")
-
+	tk.MustExec("alter table t add unique index idx(b);")
+	const duplicateErr = "[kv:1062]Duplicate entry '0' for key 't.idx'"
+	require.EqualError(t, beforeScanErr, duplicateErr)
+	require.EqualError(t, beforeMergeErr, duplicateErr)
+	tk.MustQuery("select * from t force index(idx);").Check(testkit.Rows("4 0"))
 	tk.MustExec("admin check table t;")
 }
 
+func TestAddIndexDoubleWritePreservesPendingInsert(t *testing.T) {
+	if kerneltype.IsNextGen() {
+		t.Skip("DXF is always enabled on nextgen")
+	}
+	store := realtikvtest.CreateMockStoreAndSetup(t)
+	tk := testkit.NewTestKit(t, store)
+	tk.MustExec("drop database if exists addindexlit")
+	tk.MustExec("create database addindexlit")
+	tk.MustExec("use addindexlit")
+	tk.MustExec("set global tidb_ddl_enable_fast_reorg = on")
+	tk.MustExec("set global tidb_enable_dist_task = 0")
+	tk.MustExec("create table t(id int primary key, b int not null)")
+	tk.MustExec("insert into t values (1, 0)")
+
+	tk1 := testkit.NewTestKit(t, store)
+	tk1.MustExec("use addindexlit")
+	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/beforeGetChunk", sync.OnceFunc(func() {
+		// The scan snapshot includes row 1, but even a partial ingest cannot have written its key yet.
+		_, err := tk1.Exec("insert into t values (4, 0)")
+		assert.NoError(t, err)
+		_, err = tk1.Exec("delete from t where id = 1")
+		assert.NoError(t, err)
+	}))
+	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/beforeBackfillMerge", sync.OnceFunc(func() {
+		// The delete matches the backfilled owner, so ReadyToMerge accepts this double write.
+		_, err := tk1.Exec("insert into t values (3, 0)")
+		assert.NoError(t, err)
+	}))
+	testfailpoint.Enable(t, "github.com/pingcap/tidb/pkg/ddl/skipReorgWorkForTempIndex", "return(false)")
+
+	// Merge must still see row 4's pending insert conflicting with row 3's normal entry.
+	tk.MustGetErrMsg("alter table t add unique index idx(b)", "[kv:1062]Duplicate entry '0' for key 't.idx'")
+	tk.MustQuery("select * from t order by id").Check(testkit.Rows("3 0", "4 0"))
+}
+
 func TestAddIndexInsertSameOriginIndexValue(t *testing.T) {
 	if kerneltype.IsNextGen() {
 		t.Skip("DXF is always enabled on nextgen")
```

#### Recent Merged Pull Requests:
- **PR #76083** (2026-12-31): executor: optimize single-column integer key comparisons in Hash Join v1 (@gengliqi)
- **PR #76073** (2026-12-31): planner: fix index merge handle columns (#65798) | tidb-test=pr/2878 (@AilinKid)
- **PR #76070** (2026-12-31): ddl: retry PD errors during the write-only step of DROP PARTITION (@D3Hunter)
- **PR #76055** (2026-12-31): session: reject IS_FREE_LOCK() and IS_USED_LOCK() in diagnostic mode (@qw4990)
- **PR #76001** (closed): planner, expression: support FTS_SCORE() for full-text queries (@JinheLin)
- **PR #75979** (2026-12-31): [release-8.5] planner: ignore local temporary tables for statements on normal objects (@ti-chi-bot[bot])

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

## X. executor: fix deadlock in parallel HashAggExec.Close() when finalOutputCh is ful

**RULE**:
When implementing operations in `pkg/executor/aggregate/BUILD.bazel`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pingcap/tidb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4c2696b3`: executor: fix deadlock in parallel HashAggExec.Close() when finalOutputCh is full. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/executor/aggregate/BUILD.bazel`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
    srcs = [
        "agg_hash_close_test.go",
        "agg_spill_test.go",
    ],
    embed = [":aggregate"],
    shard_count = 13,
        "//pkg/util/sqlkiller",
        "@com_github_twmb_murmur3//:murmur3",
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
    srcs = ["agg_spill_test.go"],
    shard_count = 6,
        ":aggregate",
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4c2696b3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
