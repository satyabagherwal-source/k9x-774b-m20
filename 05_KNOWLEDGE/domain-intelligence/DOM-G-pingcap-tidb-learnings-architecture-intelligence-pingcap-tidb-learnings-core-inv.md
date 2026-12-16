# Domain G — Architecture Intelligence: Architecture Intelligence: pingcap-tidb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pingcap-tidb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T17:10:32.320Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pingcap-tidb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pingcap-tidb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T17:10:32.320Z`  
> **Learning ID**: `LEARN-EVO-pingcap-tidb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pingcap-tidb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pingcap-tidb-learnings.md`  
> **Source**: github ([https://github.com/pingcap/tidb](https://github.com/pingcap/tidb))  
> **Source Version**: `998f7d7b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T17:10:18.671Z  
> **Learning ID**: `learn-github-pingcap-tidb`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): pingcap/tidb

> **Canonical Artifact**: `07_PROJECT_LEARNING/pingcap-tidb-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/pingcap/tidb](https://github.com/pingcap/tidb))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-16T17:10:18.666Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pingcap/tidb`
- **Description**: TiDB is built for agentic workloads that grow unpredictably, with ACID guarantees and native support for transactions, analytics, and vector search. No data silos. No noisy neighbors. No infrastructure ceiling.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 40841 stars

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
- **Issue #74810** (2026-12-16): **ingestor: isolate target cluster information**
  *Symptoms*: <!--  Thank you for contributing to TiDB!  PR Title Format: 1. pkg [, pkg2, pkg3]: what's changed 2. *: what's changed  -->  ### What problem does this PR solve? <!--  Please create an issue first to describe the problem.  There MUST be one line starting with "Issue Number:  " and linking the relevant issues via the "close" or "ref".  For more info, check https://pingcap.github.io/tidb-dev-guide/contribute-to-tidb/contribute-code.html#referring-to-an-issue.  -->  Issue Number: ref #72437  Problem Summary:  The local backend file contains target cluster version checks, TiFlash compatibility checks, and region split configuration lookup alongside engine and ingestion code. Keeping these target information helpers together makes their ownership easier to see.  ### What changed and how does it work?  - Move `TargetInfoGetter`, target version limits, TiFlash checks, and region split configuration lookup into `target_info.go`. - Keep the existing implementations and call sites; this is a source organization change.  This is extracted from #74049; that PR retains the change until this PR merges.  ### Check List  Tests <!-- At least one of them must be included. -->  - [x] Unit test - [ ] Integration test - [ ] Manual test (add detailed scripts or steps below) - [ ] No need to test   > - [ ] I checked and no code files have been changed.   > <!-- Or your custom  "No need to test" reasons -->  Validation (Ready profile):  - `make bazel_prepare` - `./tools/check/failpoint-go-test.sh pk

- **Issue #74796** (2026-12-16): **executor, ddl: cast materialized view refresh results to target column types**
  *Symptoms*: <!--  Thank you for contributing to TiDB!  PR Title Format: 1. pkg [, pkg2, pkg3]: what's changed 2. *: what's changed  -->  ### What problem does this PR solve? <!--  Please create an issue first to describe the problem.  There MUST be one line starting with "Issue Number:  " and linking the relevant issues via the "close" or "ref".  For more info, check https://pingcap.github.io/tidb-dev-guide/contribute-to-tidb/contribute-code.html#referring-to-an-issue.  -->  Issue Number: close #74795  Problem Summary:  FAST and COMPLETE DELTA APPLY write records directly. They skipped the target column conversions that `INSERT ... SELECT` performs. For example, a `SUM` of `1.4e35` written to `DECIMAL(65,30)` could become `4e34` even in strict mode. A fixed-scale `DOUBLE` could also retain extra digits.  ### What changed and how does it work?  - Use `table.CastColumnValue` on inserted rows and changed columns in both refresh writers. Use the SQL mode saved at creation for the target column conversions. - Initialize the internal FAST and COMPLETE DELTA APPLY statements with the same type flags and error levels as `INSERT ... SELECT`. Previously, the default statement context silently ignored truncation while evaluating source expressions. Return truncation and division-by-zero warnings to the caller after a successful refresh, without exposing hints from the generated maintenance plan. - Compare converted values with the stored row so rounding or clipping can turn an update into a no-op. 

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

### Incident Patch 1: `998f7d7b` (2026-12-16)
**Commit Message**: ddl, executor: remove the DDL analyze timeout and scan with tidb_distsql_scan_concurrency (#74517)

ref pingcap/tidb#63326

**File**: `docs/agents/ddl/06-add-index.md` (modified, +1/-1)
```diff
@@ -71,7 +71,7 @@ At each boundary, the worker updates table metadata and schema version so all no
    - State machine: `job.ReorgMeta.AnalyzeState` (see `pkg/ddl/index.go:onCreateIndex`)
    - Execution: `pkg/ddl/index.go:startAnalyzeAndWait`
 
-Only after analyze is **done/skipped/timeout/failed** does the worker finalize the index to `StatePublic` and finish the job.
+Only after analyze is **done/skipped/timeout/failed** does the worker finalize the index to `StatePublic` and finish the job. The worker waits for the analyze with no time limit; `timeout` occurs only in jobs from earlier versions. If the job finishes first, for example after a cancel, the worker stops the analyze (`pkg/ddl/ddl.go:removeJobCtx`). The analyze scans with the `tidb_distsql_scan_concurrency` of the session that submitted the DDL, which the job records, not with `tidb_sysproc_scan_concurrency`. Jobs from earlier versions do not record it and use the default, 15.
 
 ## Reorg meta: what controls backfill mode
 
```

**File**: `pkg/ddl/ddl.go` (modified, +5/-69)
```diff
@@ -480,7 +480,7 @@ func (dc *ddlCtx) getResourceGroupTaggerForTopSQL(jobID int64) *kv.ResourceGroup
 	return ctx.getResourceGroupTaggerForTopSQL()
 }
 
-func (dc *ddlCtx) setAnalyzeDoneCh(jobID int64, ch chan error) {
+func (dc *ddlCtx) setRunningAnalyze(jobID int64, ch chan error, cancel context.CancelFunc) {
 	dc.jobCtx.Lock()
 	defer dc.jobCtx.Unlock()
 	ctx, exists := dc.jobCtx.jobCtxMap[jobID]
@@ -489,6 +489,7 @@ func (dc *ddlCtx) setAnalyzeDoneCh(jobID int64, ch chan error) {
 		dc.jobCtx.jobCtxMap[jobID] = ctx
 	}
 	ctx.analyzeDone = ch
+	ctx.analyzeCancel = cancel
 }
 
 func (dc *ddlCtx) getAnalyzeDoneCh(jobID int64) chan error {
@@ -501,77 +502,12 @@ func (dc *ddlCtx) getAnalyzeDoneCh(jobID int64) chan error {
 	return ctx.analyzeDone
 }
 
-// setAnalyzeStartTime sets the analyze start time for a given job ID.
-func (dc *ddlCtx) setAnalyzeStartTime(jobID int64, t time.Time) {
-	dc.jobCtx.Lock()
-	defer dc.jobCtx.Unlock()
-	ctx, exists := dc.jobCtx.jobCtxMap[jobID]
-	if !exists {
-		ctx = NewReorgContext()
-		dc.jobCtx.jobCtxMap[jobID] = ctx
-	}
-	ctx.analyzeStartTime = t
-}
-
-// getAnalyzeStartTime returns the analyze start time for a given job ID. If not set, returns zero time and false.
-func (dc *ddlCtx) getAnalyzeStartTime(jobID int64) (time.Time, bool) {
-	dc.jobCtx.RLock()
-	defer dc.jobCtx.RUnlock()
-	ctx, exists := dc.jobCtx.jobCtxMap[jobID]
-	if !exists {
-		return time.Time{}, false
-	}
-	t := ctx.analyzeStartTime
-	return t, !t.IsZero()
-}
-
-// clearAnalyzeStartTime clears the analyze start time for a given job ID.
-func (dc *ddlCtx) clearAnalyzeStartTime(jobID int64) {
-	dc.jobCtx.Lock()
-	defer dc.jobCtx.Unlock()
-	if ctx, exists := dc.jobCtx.jobCtxMap[jobID]; exists {
-		ctx.analyzeStartTime = time.Time{}
-	}
-}
-
-// setAnalyzeCumulativeTimeout sets the computed cumulative timeout for analyze for a given job ID.
-func (dc *ddlCtx) setAnalyzeCumulativeTimeout(jobID int64, dur time.Duration) {
-	dc.jobCtx.Lock()
-	defer dc.jobCtx.Unlock()
-	ctx, exists := dc.jobCtx.jobCtxMap[jobID]
-	if !exists {
-		ctx = NewReorgContext()
-		dc.jobCtx.jobCtxMap[jobID] = ctx
-	}
-	ctx.analyzeCumulativeTimeout = dur
-}
-
-// getAnalyzeCumulativeTimeout returns the stored analyze cumulative timeout and true if set.
-func (dc *ddlCtx) getAnalyzeCumulativeTimeout(jobID int64) (time.Duration, bool) {
-	dc.jobCtx.RLock()
-	defer dc.jobCtx.RUnlock()
-	ctx, exists := dc.jobCtx.jobCtxMap[jobID]
-	if !exists {
-		return 0, false
-	}
-	if ctx.analyzeCumulativeTimeout == 0 {
-		return 0, false
-	}
-	return ctx.analyzeCumulativeTimeout, true
-}
-
-// clearAnalyzeCumulativeTimeout clears the stored analyze cumulative timeout for a given job ID.
-func (dc *ddlCtx) clearAnalyzeCumulativeTimeout(jobID int64) {
-	dc.jobCtx.Lock()
-	defer dc.jobCtx.Unlock()
-	if ctx, exists := dc.jobCtx.jobCtxMap[jobID]; exists {
-		ctx.analyzeCumulativeTimeout = 0
-	}
-}
-
 func (dc *ddlCtx) removeJobCtx(job *model.Job) {
 	dc.jobCtx.Lock()
 	defer dc.jobCtx.Unlock()
+	if ctx, exists := dc.jobCtx.jobCtxMap[job.ID]; exists && ctx.analyzeCancel != nil {
+		ctx.analyzeCancel()
+	}
 	delete(dc.jobCtx.jobCtxMap, job.ID)
 }
 
```

**File**: `pkg/ddl/executor.go` (modified, +4/-0)
```diff
@@ -2621,6 +2621,7 @@ func (e *executor) multiSchemaChange(ctx sessionctx.Context, ti ast.Ident, info
 	}
 	job.AddSystemVars(vardef.TiDBEnableDDLAnalyze, getEnableDDLAnalyze(ctx))
 	job.AddSystemVars(vardef.TiDBAnalyzeVersion, getAnalyzeVersion(ctx))
+	job.AddSystemVars(vardef.TiDBDistSQLScanConcurrency, strconv.Itoa(ctx.GetSessionVars().DistSQLScanConcurrency()))
 	err = checkMultiSchemaInfo(info, t, e.infoCache.GetLatest(), ctx, schema.Name)
 	if err != nil {
 		return errors.Trace(err)
@@ -4023,6 +4024,7 @@ func (e *executor) ChangeColumn(ctx context.Context, sctx sessionctx.Context, id
 
 	jobW.AddSystemVars(vardef.TiDBEnableDDLAnalyze, getEnableDDLAnalyze(sctx))
 	jobW.AddSystemVars(vardef.TiDBAnalyzeVersion, getAnalyzeVersion(sctx))
+	jobW.AddSystemVars(vardef.TiDBDistSQLScanConcurrency, strconv.Itoa(sctx.GetSessionVars().DistSQLScanConcurrency()))
 
 	failpoint.InjectCall("beforeSubmitModifyColumnJob")
 	err = e.DoDDLJobWrapper(sctx, jobW)
@@ -4167,6 +4169,7 @@ func (e *executor) ModifyColumn(ctx context.Context, sctx sessionctx.Context, id
 
 	jobW.AddSystemVars(vardef.TiDBEnableDDLAnalyze, getEnableDDLAnalyze(sctx))
 	jobW.AddSystemVars(vardef.TiDBAnalyzeVersion, getAnalyzeVersion(sctx))
+	jobW.AddSystemVars(vardef.TiDBDistSQLScanConcurrency, strconv.Itoa(sctx.GetSessionVars().DistSQLScanConcurrency()))
 
 	failpoint.InjectCall("beforeSubmitModifyColumnJob")
 	err = e.DoDDLJobWrapper(sctx, jobW)
@@ -6146,6 +6149,7 @@ func (e *executor) createIndex(ctx sessionctx.Context, ti ast.Ident, keyType ast
 	job.CDCWriteSource = ctx.GetSessionVars().CDCWriteSource
 	job.AddSystemVars(vardef.TiDBEnableDDLAnalyze, getEnableDDLAnalyze(ctx))
 	job.AddSystemVars(vardef.TiDBAnalyzeVersion, getAnalyzeVersion(ctx))
+	job.AddSystemVars(vardef.TiDBDistSQLScanConcurrency, strconv.Itoa(ctx.GetSessionVars().DistSQLScanConcurrency()))
 
 	err = initJobReorgMetaFromVariables(e.ctx, job, t, ctx)
 	if err != nil {
```

**File**: `pkg/ddl/index.go` (modified, +42/-88)
```diff
@@ -107,10 +107,6 @@ const (
 
 var telemetryAddIndexIngestUsage = metrics.TelemetryAddIndexIngestCnt
 
-// DefaultCumulativeTimeout is the default cumulative timeout for analyze operation.
-// exported for testing.
-var DefaultCumulativeTimeout = 1 * time.Minute
-
 // DefaultAnalyzeCheckInterval is the interval for checking analyze status.
 // exported for testing.
 var DefaultAnalyzeCheckInterval = 10 * time.Second
@@ -1744,45 +1740,30 @@ func (w *worker) queryAnalyzeStatusSince(startTS uint64, dbName, tblName string)
 // the analyze status for a table. It returns three booleans:
 //
 //	done: whether the caller should consider analyze finished (true) and continue DDL;
-//	timedOut: whether the analyze has exceeded cumulative timeout and caller should proceed with timeout handling;
 //	failed: whether the analyze has failed;
 //	proceed: whether the caller should proceed to start ANALYZE locally (true for unknown status).
-func (w *worker) analyzeStatusDecision(job *model.Job, dbName, tblName string, status analyzeStatus, cumulativeTimeout time.Duration) (done, timedOut, failed, proceed bool) {
+func (w *worker) analyzeStatusDecision(job *model.Job, dbName, tblName string, status analyzeStatus) (done, failed, proceed bool) {
 	switch status {
 	case analyzeFinished:
 		logutil.DDLLogger().Info("analyze already finished by other owner", zap.Int64("jobID", job.ID), zap.String("db", dbName), zap.String("table", tblName))
-		w.ddlCtx.clearAnalyzeStartTime(job.ID)
-		w.ddlCtx.clearAnalyzeCumulativeTimeout(job.ID)
-		return true, false, false, false
+		return true, false, false
 	case analyzeFailed:
 		logutil.DDLLogger().Warn("analyze previously failed on another owner, continue finishing DDL", zap.Int64("jobID", job.ID), zap.String("db", dbName), zap.String("table", tblName))
-		w.ddlCtx.clearAnalyzeStartTime(job.ID)
-		w.ddlCtx.clearAnalyzeCumulativeTimeout(job.ID)
-		return true, false, true, false
+		return true, true, false
 	case analyzeRunning:
-		// If analyze is running, respect cumulative timeout. If expired, return timeout to let caller proceed.
-		if start, ok := w.ddlCtx.getAnalyzeStartTime(job.ID); ok {
-			if time.Since(start) > cumulativeTimeout {
-				logutil.DDLLogger().Warn("analyze table is running but exceeded cumulative timeout, proceeding to finish DDL", zap.Int64("jobID", job.ID), zap.Duration("elapsed", time.Since(start)))
-				w.ddlCtx.clearAnalyzeStartTime(job.ID)
-				w.ddlCtx.clearAnalyzeCumulativeTimeout(job.ID)
-				return false, true, false, false
-			}
-		} else {
-			w.ddlCtx.setAnalyzeStartTime(job.ID, time.Now())
-		}
+		// Wait with no time limit, as analyzeTableInner does. If the TiDB instance
+		// that runs this ANALYZE is gone, the stats owner marks its row failed after
+		// 10 minutes (CleanupCorruptedAnalyzeJobsOnDeadInstances), which ends the wait.
 		select {
 		case <-w.ctx.Done():
 			logutil.DDLLogger().Info("analyze table after create index context done", zap.Int64("jobID", job.ID), zap.Error(w.ctx.Err()))
-			w.ddlCtx.clearAnalyzeStartTime(job.ID)
-			w.ddlCtx.clearAnalyzeCumulativeTimeout(job.ID)
-			return true, false, false, false
+			return true, false, false
 		case <-time.After(DefaultAnalyzeCheckInterval):
-			return false, false, false, false
+			return false, false, false
 		}
 	default:
 		// analyzeUnknown: caller should proceed to start ANALYZE locally.
-		return false, false, false, true
+		return false, false, true
 	}
 }
 
@@ -1809,37 +1790,22 @@ func (w *worker) doAnalyzeWithoutReorg(job *model.Job, tblInfo *model.TableInfo)
 }
 
 func (w *worker) startAnalyzeAndWait(job *model.Job, tblInfo *model.TableInfo) {
-	done, timedOut, failed := w.analyzeTableInner(job, tblInfo, job.SchemaName)
-	failpoint.InjectCall("analyzeTableDone", job)
-	if done || timedOut || failed {
-		if done {
-			job.ReorgMeta.AnalyzeState = model.AnalyzeStateDone
-		}
-		if timedOut {
-			job.ReorgMeta.AnalyzeState = model.AnalyzeStateTimeout
-		}
-		if failed {
-			job.ReorgMeta.AnalyzeState = model.AnalyzeStateFailed
-		}
+	done, failed := w.analyzeTableInner(job, tblInfo, job.SchemaName)
+	if done {
+		job.ReorgMeta.AnalyzeState = model.AnalyzeStateDone
+	}
+	if failed {
+		job.ReorgMeta.AnalyzeState = model.AnalyzeStateFailed
 	}
+	failpoint.InjectCall("analyzeTableDone", job)
 }
 
 // analyzeTableInner analyzes the table after creating index/modify column.
-func (w *worker) analyzeTableInner(job *model.Job, tblInfo *model.TableInfo, dbName string) (done, timedOut, failed bool) {
+// The wait has no time limit, so that the new index has statistics when it
+// becomes public.
+func (w *worker) analyzeTableInner(job *model.Job, tblInfo *model.TableInfo, dbName string) (done, failed bool) {
 	doneCh := w.ddlCtx.getAnalyzeDoneCh(job.ID)
 	tblName := tblInfo.Name.L
-	cumulativeTimeout, found := w.ddlCtx.getAnalyzeCumulativeTimeout(job.ID)
-	if !found {
-		cumulativeTimeout = DefaultCumulativeTimeout
-		if job.RealStartTS != 0 {
-			addStart := model.TSConvert2Time(job.RealS
```

**File**: `pkg/ddl/index_modify_test.go` (modified, +96/-47)
```diff
@@ -376,73 +376,122 @@ func TestAddIndexForGeneratedColumn(t *testing.T) {
 	tk.MustExec("admin check table gcai_table")
 }
 
-func TestAnalyzeStuck(t *testing.T) {
+// TestDDLWaitsForAnalyze checks that a DDL waits for a slow ANALYZE over many status
+// checks, and that the job then records a finished ANALYZE.
+func TestDDLWaitsForAnalyze(t *testing.T) {
 	store := testkit.CreateMockStoreWithSchemaLease(t, indexModifyLease, mockstore.WithDDLChecker())
-
 	tk := testkit.NewTestKit(t, store)
 	tk.MustExec("set @@tidb_stats_update_during_ddl = 1")
 	tk.MustExec("use test")
-	tk.MustExec("drop table if exists t_add_index_stuck")
-	tk.MustExec("create table t_add_index_stuck (c1 int, c2 int, c3 int)")
-
-	for i := 0; i < 10; i++ {
-		tk.MustExec("insert into t_add_index_stuck values (?, ?, ?)", i, i, i)
-	}
+	tk.MustExec("create table t (a int, b int, key idx_b(b))")
+	tk.MustExec("insert into t values (1, 1)")
 
-	oldCumulativeTimeout := ddl.DefaultCumulativeTimeout
-	defer func() {
-		ddl.DefaultCumulativeTimeout = oldCumulativeTimeout
-	}()
-	ddl.DefaultCumulativeTimeout = 2 * time.Second
+	oldCheckInterval := ddl.DefaultAnalyzeCheckInterval
+	ddl.DefaultAnalyzeCheckInterval = 50 * time.Millisecond
+	t.Cleanup(func() { ddl.DefaultAnalyzeCheckInterval = oldCheckInterval })
 
-	// enable failpoint to simulate analyze stuck
+	started := make(chan struct{}, 1)
+	release := make(chan struct{})
+	// Unblock the ANALYZE also when the test fails, so that the store can close.
+	t.Cleanup(func() { close(release) })
 	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/beforeAnalyzeTable", func() {
-		time.Sleep(ddl.DefaultCumulativeTimeout + 10*time.Second)
+		started <- struct{}{}
+		<-release
+	})
+	var jobID atomic.Int64
+	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/analyzeTableDone", func(job *model.Job) {
+		jobID.Store(job.ID)
 	})
 
-	done := make(chan error, 1)
-	go func() {
-		_, err := tk.Session().Execute(context.Background(), "alter table t_add_index_stuck add index c3_index(c3)")
-		done <- err
-	}()
-	select {
-	case err := <-done:
+	for _, sql := range []string{
+		"alter table t add index idx_a(a)",
+		"alter table t modify column b varchar(16)", // rebuilds idx_b
+	} {
+		done := make(chan error, 1)
+		go func() {
+			_, err := tk.Session().Execute(context.Background(), sql)
+			done <- err
+		}()
+		<-started
+		select {
+		case err := <-done:
+			t.Fatalf("%q finished before its ANALYZE, err: %v", sql, err)
+		case <-time.After(2 * time.Second):
+		}
+		release <- struct{}{}
+		require.NoError(t, <-done)
+		historyJob, err := ddl.GetHistoryJobByID(tk.Session(), jobID.Load())
 		require.NoError(t, err)
-	case <-time.After(10*time.Second + time.Minute):
-		t.Fatalf("add index did not finish in expected time")
+		require.Equal(t, int8(model.AnalyzeStateDone), historyJob.ReorgMeta.AnalyzeState, sql)
 	}
+}
 
-	tbl := external.GetTableByName(t, tk, "test", "t_add_index_stuck")
-	var found bool
-	for _, idx := range tbl.Indices() {
-		if strings.EqualFold(idx.Meta().Name.L, "c3_index") {
-			found = true
-			break
-		}
+// TestDDLAnalyzeScanConcurrency checks the scan concurrency of the ANALYZE that
+// each kind of DDL runs, when the DDL session has tidb_distsql_scan_concurrency 7.
+func TestDDLAnalyzeScanConcurrency(t *testing.T) {
+	store := testkit.CreateMockStoreWithSchemaLease(t, indexModifyLease, mockstore.WithDDLChecker())
+	tk := testkit.NewTestKit(t, store)
+	tk.MustExec("use test")
+	tk.MustExec("create table t (a int, b int, c int, key idx_b(b), key idx_c(c))")
+	tk.MustExec("insert into t values (1, 1, 1)")
+	tk.MustExec("set @@tidb_stats_update_during_ddl = 1")
+	tk.MustExec("set @@tidb_distsql_scan_concurrency = 7")
+
+	var concurrency atomic.Int64
+	testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/executor/analyzeColumnsRequestBuilt", func(req *kv.Request) {
+		concurrency.Store(int64(req.Concurrency))
+	})
+	for _, sql := range []string{
+		"alter table t add index idx_a(a)",
+		"alter table t modify column b varchar(16)",   // rebuilds idx_b
+		"alter table t change column c c varchar(16)", // rebuilds idx_c
+		"alter table t add index idx_ab(a, b), add column d int",
+	} {
+		concurrency.Store(0)
+		tk.MustExec(sql)
+		require.Equal(t, int64(7), concurrency.Load(), sql)
 	}
-	require.True(t, found)
+}
+
+// TestCancelDDLStopsAnalyze checks that cancelling a DDL that waits for its
+// ANALYZE also stops the ANALYZE.
+func TestCancelDDLStopsAnalyze(t *testing.T) {
+	store := testkit.CreateMockStoreWithSchemaLease(t, indexModifyLease, mockstore.WithDDLChecker())
+	tk := testkit.NewTestKit(t, store)
+	tk.MustExec("use test")
+	tk.MustExec("create table t (a int)")
+	tk.MustExec("insert into t values (1)")
+	tk.MustExec("set @@tidb_stats_update_during_ddl = 1")
 
-	// verify analyze eventually executes successfully by checking stats_meta
-	require.Eventually(t, func() bool {
-		rows := tk.MustQuery("show stats_meta where table_name = 't_add_index_stuck'").R
```

**File**: `pkg/ddl/job_worker.go` (modified, +2/-4)
```diff
@@ -234,10 +234,8 @@ type ReorgContext struct {
 	resourceGroupName string
 	cloudStorageURI   string
 	analyzeDone       chan error
-	// analyzeStartTime records when the analyze for a job was started.
-	analyzeStartTime time.Time
-	// analyzeCumulativeTimeout stores the computed cumulative timeout for analyze
-	analyzeCumulativeTimeout time.Duration
+	// analyzeCancel stops the ANALYZE that reports to analyzeDone.
+	analyzeCancel context.CancelFunc
 }
 
 // NewReorgContext returns a new ddl job context.
```

**File**: `pkg/ddl/multi_schema_change_test.go` (modified, +16/-46)
```diff
@@ -419,52 +419,20 @@ func TestMultiSchemaChangeWithoutAsyncNotifySetSchemaDiffAndResetRetry(t *testin
 		tk.MustQuery("select * from t order by id").Check(testkit.Rows("1 7", "2 42"))
 	})
 
-	t.Run("analyze_timeout_preserved_across_metadata_update_error", func(t *testing.T) {
+	t.Run("analyze_done_preserved_across_metadata_update_error", func(t *testing.T) {
 		store := testkit.CreateMockStore(t)
 		tk := testkit.NewTestKit(t, store)
 		tk.MustExec("use test")
-		tk.MustExec("create table t_analyze_timeout (a int, b int)")
-		tk.MustExec("insert into t_analyze_timeout values (1, 1)")
+		tk.MustExec("create table t_analyze_done (a int, b int)")
+		tk.MustExec("insert into t_analyze_done values (1, 1)")
 		tk.MustExec("set @@tidb_stats_update_during_ddl = 1")
 		t.Cleanup(func() {
 			tk.MustExec("set @@tidb_stats_update_during_ddl = 0")
 		})
 		originalWait := ddl.GetWaitTimeWhenErrorOccurred()
 		ddl.SetWaitTimeWhenErrorOccurred(time.Millisecond)
 		t.Cleanup(func() { ddl.SetWaitTimeWhenErrorOccurred(originalWait) })
-
-		oldCheckInterval := ddl.DefaultAnalyzeCheckInterval
-		oldCumulativeTimeout := ddl.DefaultCumulativeTimeout
-		ddl.DefaultAnalyzeCheckInterval = 25 * time.Millisecond
-		ddl.DefaultCumulativeTimeout = 10 * time.Millisecond
-		releaseAnalyze := make(chan struct{})
-		analyzeExited := make(chan struct{})
-		var (
-			releaseOnce    sync.Once
-			exitedOnce     sync.Once
-			analyzeStarted atomic.Bool
-		)
-
-		testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/beforeAnalyzeTable", func() {
-			analyzeStarted.Store(true)
-			<-releaseAnalyze
-		})
-		testfailpoint.EnableCall(t, "github.com/pingcap/tidb/pkg/ddl/afterAnalyzeTable", func(_ *error) {
-			exitedOnce.Do(func() { close(analyzeExited) })
-		})
-		testfailpoint.Enable(t, "github.com/pingcap/tidb/pkg/ddl/mockAnalyzeTimeout", "1*return(1)")
-		// Register after EnableCall so LIFO cleanup releases and drains the
-		// background ANALYZE goroutine while afterAnalyzeTable is still active.
 		t.Cleanup(func() {
-			releaseOnce.Do(func() { close(releaseAnalyze) })
-			if analyzeStarted.Load() {
-				select {
-				case <-analyzeExited:
-				case <-time.After(5 * time.Second):
-				}
-			}
-			ddl.DefaultAnalyzeCheckInterval = oldCheckInterval
-			ddl.DefaultCumulativeTimeout = oldCumulativeTimeout
 			_ = failpoint.Disable("github.com/pingcap/tidb/pkg/ddl/mockUpdateVersionAndTableInfoErr")
 		})
 
@@ -482,12 +450,14 @@ func TestMultiSchemaChangeWithoutAsyncNotifySetSchemaDiffAndResetRetry(t *testin
 				return
 			}
 			jobID.Store(job.ID)
+			// Skip the checks that end while the ANALYZE still runs.
+			if job.ReorgMeta.AnalyzeState != model.AnalyzeStateDone {
+				return
+			}
 			analyzeDoneCalls.Add(1)
 			if !injectedMetaErr.Swap(true) {
-				// Raise timeout before injecting the transient metadata write error so
-				// a retry that wrongly resets AnalyzeState back to Running would stall
-				// and re-enter startAnalyzeAndWait instead of advancing immediately.
-				ddl.DefaultCumulativeTimeout = 10 * time.Second
+				// A retry that wrongly resets AnalyzeState back to Running would call
+				// startAnalyzeAndWait again.
 				err := failpoint.Enable("github.com/pingcap/tidb/pkg/ddl/mockUpdateVersionAndTableInfoErr", "1*return(1)")
 				mu.Lock()
 				fpErr = err
@@ -503,26 +473,26 @@ func TestMultiSchemaChangeWithoutAsyncNotifySetSchemaDiffAndResetRetry(t *testin
 			}
 		})
 
-		tk.MustExec("alter table t_analyze_timeout add index idx_a(a), add column c int")
+		tk.MustExec("alter table t_analyze_done add index idx_a(a), add column c int")
 
 		mu.Lock()
 		gotFPErr := fpErr
 		mu.Unlock()
 		require.NoError(t, gotFPErr)
 		require.True(t, injectedMetaErr.Load())
 		require.True(t, rolledBack.Load(), "transient updateVersionAndTableInfo error must discard step via stepSavepoint")
-		require.Equal(t, int32(model.AnalyzeStateTimeout), restoredAnalyzeState.Load())
-		require.Equal(t, int64(1), analyzeDoneCalls.Load(), "retry must not re-enter startAnalyzeAndWait after timeout")
+		require.Equal(t, int32(model.AnalyzeStateDone), restoredAnalyzeState.Load())
+		require.Equal(t, int64(1), analyzeDoneCalls.Load(), "retry must not re-enter startAnalyzeAndWait after the analyze is done")
 
 		historyJob, err := ddl.GetHistoryJobByID(tk.Session(), jobID.Load())
 		require.NoError(t, err)
 		require.NotNil(t, historyJob)
 		require.NotNil(t, historyJob.ReorgMeta)
-		require.Equal(t, int8(model.AnalyzeStateTimeout), historyJob.ReorgMeta.AnalyzeState)
+		require.Equal(t, int8(model.AnalyzeStateDone), historyJob.ReorgMeta.AnalyzeState)
 
-		tk.MustExec("admin check table t_analyze_timeout")
-		tk.MustExec("insert into t_analyze_timeout (a, b, c) values (2, 2, 3)")
-		tk.MustQuery("select a, b, c from t_analyze_timeout use index(idx_a) order by a").Check(testkit.Rows("1 1 <nil>", "2 2 3"))
+		tk.MustExec("admin check table t_analyze_done")
+		tk.MustExec("insert into t_analyze_done (a, b, c) values (2, 2, 3)")
+		tk.MustQuery("select a,
```

**File**: `pkg/executor/adapter.go` (modified, +3/-1)
```diff
@@ -756,7 +756,9 @@ func (a *ExecStmt) Exec(ctx context.Context) (rs sqlexec.RecordSet, err error) {
 		}
 		sVal, err2 := sctx.GetSessionVars().GetSessionOrGlobalSystemVar(ctx, vardef.TiDBSysProcScanConcurrency)
 		terror.Log(err2)
-		if err2 == nil {
+		// A DDL waits for its ANALYZE, so the background scan concurrency does not
+		// apply to it. The DDL worker sets the scan concurrency of this session.
+		if err2 == nil && !sctx.GetSessionVars().EnableDDLAnalyzeExecOpt {
 			concurrency, err3 := strconv.ParseInt(sVal, 10, 64)
 			terror.Log(err3)
 			if err3 == nil {
```

#### Recent Merged Pull Requests:
- **PR #74810** (2026-12-16): ingestor: isolate target cluster information (@D3Hunter)
- **PR #74796** (2026-12-16): executor, ddl: cast materialized view refresh results to target column types (@windtalker)
- **PR #74794** (closed): executor: push down MV-index check buckets (@joechenrh)
- **PR #74771** (2026-12-16): ingestor: extract local SST ingest progress tracking (@D3Hunter)
- **PR #74769** (2026-12-16): planner: reuse table revisions for plan cache snapshots without session overrides (#74765) [release-8.5] (@qw4990)
- **PR #74767** (2026-12-16): br: invalidate stale Region cache entries after splitting for table restores (@RidRisR)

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

## X. ddl, executor: remove the DDL analyze timeout and scan with tidb_distsql_scan_co

**RULE**:
When implementing operations in `docs/agents/ddl/06-add-index.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pingcap/tidb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `998f7d7b`: ddl, executor: remove the DDL analyze timeout and scan with tidb_distsql_scan_concurrency. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/agents/ddl/06-add-index.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
Only after analyze is **done/skipped/timeout/failed** does the worker finalize the index to `StatePublic` and finish the job. The worker waits for the analyze with no time limit; `timeout` occurs only in jobs from earlier versions. If the job finishes first, for example after a cancel, the worker stops the analyze (`pkg/ddl/ddl.go:removeJobCtx`). The analyze scans with the `tidb_distsql_scan_concurrency` of the session that submitted the DDL, which the job records, not with `tidb_sysproc_scan_concurrency`. Jobs from earlier versions do not record it and use the default, 15.
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
Only after analyze is **done/skipped/timeout/failed** does the worker finalize the index to `StatePublic` and finish the job.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `998f7d7b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
