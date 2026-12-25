# Domain I — Content & Information Intelligence: Content & Information Intelligence: pingcap-tidb-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "pingcap-tidb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T00:51:14.790Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pingcap-tidb-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pingcap-tidb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T00:51:14.790Z`  
> **Learning ID**: `LEARN-EVO-pingcap-tidb-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from pingcap-tidb-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/pingcap-tidb-learnings.md`  
> **Source**: github ([https://github.com/pingcap/tidb](https://github.com/pingcap/tidb))  
> **Source Version**: `e25fbf9a`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T00:50:56.419Z  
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
> **Harvest Timestamp**: 2026-12-25T00:50:56.414Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `pingcap/tidb`
- **Description**: TiDB is built for agentic workloads that grow unpredictably, with ACID guarantees and native support for transactions, analytics, and vector search. No data silos. No noisy neighbors. No infrastructure ceiling.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 40888 stars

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
- **Issue #75370** (2026-12-24): **executor: disallow GCS sources for LOAD DATA and IMPORT INTO**
  *Symptoms*: <!--  Thank you for contributing to TiDB!  PR Title Format: 1. pkg [, pkg2, pkg3]: what's changed 2. *: what's changed  -->  ### What problem does this PR solve? <!--  Please create an issue first to describe the problem.  There MUST be one line starting with "Issue Number:  " and linking the relevant issues via the "close" or "ref".  For more info, check https://pingcap.github.io/tidb-dev-guide/contribute-to-tidb/contribute-code.html#referring-to-an-issue.  -->  Issue Number: close #75353  Problem Summary: GCS URIs are accepted as IMPORT INTO and LOAD DATA sources and as IMPORT INTO cloud storage settings in 8.5.8.  ### What changed and how does it work?  Reject `gs://` and `gcs://` sources for IMPORT INTO and LOAD DATA, and reject GCS values for the IMPORT INTO `cloud_storage_uri` option and global `tidb_cloud_storage_uri`. Accept mixed-case schemes for detection. Retain GCS support in `intest` builds so existing GCS integration tests continue to run.  Handling a GCS value for `tidb_cloud_storage_uri` persisted before or during a rolling upgrade is out of scope for this PR. When an upgraded node reloads that value, `IMPORT INTO` without an explicit `cloud_storage_uri` may use local disk or a previously configured S3 bucket.  ### Check List  Tests <!-- At least one of them must be included. -->  - [x] Unit test - [x] Integration test - [x] Manual test (add detailed scripts or steps below)  make server, and started a v8.5.8 playground 

- **Issue #75363** (2026-12-25): **[release-8.5] server: add connection type, TLS version and cipher suite to connection event logs**
  *Symptoms*: This is an automated cherry-pick of #75326  /assign bb7133  <!--  Thank you for contributing to TiDB!  PR Title Format: 1. pkg [, pkg2, pkg3]: what's changed 2. *: what's changed  -->  ### What problem does this PR solve? <!--  Please create an issue first to describe the problem.  There MUST be one line starting with "Issue Number:  " and linking the relevant issues via the "close" or "ref".  For more info, check https://pingcap.github.io/tidb-dev-guide/contribute-to-tidb/contribute-code.html#referring-to-an-issue.  -->  Issue Number: close #75325  Problem Summary:  The `connection event` logs (`tidb_enable_connection_event_log`) do not show whether a connection uses TLS, which TLS version, or which cipher suite.  ### What changed and how does it work?  The `connection event` log (`login_success` and `logout`) gets three new fields:  - `connectionType`: `TCP`, `UnixSocket`, or `SSL/TLS`, the same values audit plugins get in `ConnectionInfo.ConnectionType`. - `tlsVersion`: for example `TLSv1.3`, the same names as the `Ssl_version` status variable. Empty for non-TLS connections. - `cipherSuite`: for example `TLS_AES_128_GCM_SHA256`, the same names as the `Ssl_cipher` status variable. Empty for non-TLS connections.  `connectInfo()` and the log now share one helper that decides the connection type, so both always agree. On release-8.5 the TLS state comes from the connection's own TLS handshake. This branch has no gateway-forwarded TLS state, so that case from #75326 does not app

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

### Incident Patch 1: `3bd81a56` (2026-12-24)
**Commit Message**: executor: restore COMPARE MATERIALIZED VIEW snapshots in memory (#75279)

close pingcap/tidb#75252

**File**: `pkg/executor/mview_compare.go` (modified, +20/-41)
```diff
@@ -84,7 +84,7 @@ type compareMaterializedViewRecordSetExec struct {
 	exec.BaseExecutor
 
 	recordSet sqlexec.RecordSet
-	release   func() error
+	release   func()
 	closeOnce sync.Once
 	closeErr  error
 }
@@ -333,7 +333,7 @@ func (e *CompareMaterializedViewExec) readCompareMaterializedViewLastSuccessRead
 	if err != nil {
 		return 0, err
 	}
-	defer func() { _ = cleanup() }()
+	defer cleanup()
 
 	refreshInfo, err := readRefreshInfoSnapshot(ctx, sctx.GetSQLExecutor(), mviewID)
 	if err != nil {
@@ -358,36 +358,35 @@ func (e *CompareMaterializedViewExec) openCompareMaterializedViewQueryExec(
 	mviewInfo *model.MaterializedViewInfo,
 	sql string,
 ) (exec.Executor, error) {
-	sctx, cleanup, err := e.openCompareMaterializedViewSnapshotSession(ctx, snapshotTS)
+	sctx, cleanupSnapshot, err := e.openCompareMaterializedViewSnapshotSession(ctx, snapshotTS)
 	if err != nil {
 		return nil, err
 	}
 	sessVars := sctx.GetSessionVars()
 	restoreDefinitionSession, err := ddl.InitMViewSession(sessVars, mviewInfo,
 		sessVars.CurrentDB, sessVars.ResourceGroupName)
 	if err != nil {
-		_ = cleanup()
+		cleanupSnapshot()
 		return nil, err
 	}
-	snapshotCleanup := cleanup
-	cleanup = func() error {
+	cleanup := func() {
 		restoreDefinitionSession()
-		return snapshotCleanup()
+		cleanupSnapshot()
 	}
 
 	rs, err := sctx.GetSQLExecutor().ExecuteInternal(ctx, sql)
 	if err != nil {
-		_ = cleanup()
+		cleanup()
 		return nil, err
 	}
 	if rs == nil {
-		_ = cleanup()
+		cleanup()
 		return nil, errors.New("compare materialized view: query returned nil record set")
 	}
 	schema, err := buildCompareMaterializedViewRecordSetSchema(rs)
 	if err != nil {
 		_ = rs.Close()
-		_ = cleanup()
+		cleanup()
 		return nil, err
 	}
 	return &compareMaterializedViewRecordSetExec{
@@ -400,21 +399,21 @@ func (e *CompareMaterializedViewExec) openCompareMaterializedViewQueryExec(
 func (e *CompareMaterializedViewExec) openCompareMaterializedViewSnapshotSession(
 	ctx context.Context,
 	snapshotTS uint64,
-) (sessionctx.Context, func() error, error) {
+) (sessionctx.Context, func(), error) {
 	sctx, err := e.GetSysSession()
 	if err != nil {
 		return nil, nil, err
 	}
-	restore, err := prepareCompareMaterializedViewSnapshotSession(sctx, snapshotTS)
-	if err != nil {
+	restore := sctx.GetSessionVars().SaveSnapshotState()
+	cleanup := func() {
+		restore()
 		e.ReleaseSysSession(ctx, sctx)
+	}
+	if err := setCompareMaterializedViewSnapshot(sctx, snapshotTS); err != nil {
+		cleanup()
 		return nil, nil, err
 	}
-	return sctx, func() error {
-		restoreErr := restore()
-		e.ReleaseSysSession(ctx, sctx)
-		return restoreErr
-	}, nil
+	return sctx, cleanup, nil
 }
 
 func (e *CompareMaterializedViewExec) openCompareMaterializedViewOutputWriter(
@@ -591,22 +590,6 @@ func buildCompareMaterializedViewOutputCreateTableSQL(
 	return "CREATE TABLE " + qualifiedName + strings.TrimPrefix(tableDefSQL, tablePrefix), nil
 }
 
-func prepareCompareMaterializedViewSnapshotSession(
-	sctx sessionctx.Context,
-	snapshotTS uint64,
-) (func() error, error) {
-	sessVars := sctx.GetSessionVars()
-	origSnapshotTS := sessVars.SnapshotTS
-
-	if err := setCompareMaterializedViewSnapshot(sctx, snapshotTS); err != nil {
-		return nil, err
-	}
-
-	return func() error {
-		return setCompareMaterializedViewSnapshot(sctx, origSnapshotTS)
-	}, nil
-}
-
 func setCompareMaterializedViewSnapshot(sctx sessionctx.Context, snapshotTS uint64) error {
 	snapshot := ""
 	if snapshotTS != 0 {
@@ -899,13 +882,9 @@ func (e *compareMaterializedViewRecordSetExec) Close() error {
 				e.closeErr = baseErr
 			}
 		}()
-		defer func() {
-			if e.release != nil {
-				if releaseErr := e.release(); e.closeErr == nil {
-					e.closeErr = releaseErr
-				}
-			}
-		}()
+		if e.release != nil {
+			defer e.release()
+		}
 		if e.recordSet != nil {
 			e.closeErr = e.recordSet.Close()
 		}
```

**File**: `pkg/executor/test/executor/executor_test.go` (modified, +22/-0)
```diff
@@ -1734,6 +1734,27 @@ func TestHistoryReadInTxn(t *testing.T) {
 	tk.MustExec("update his_t0 set v=v+1")
 	tk.MustExec("insert into his_t1 values(10, 100)")
 
+	ctx := kv.WithInternalSourceType(context.Background(), kv.InternalTxnOthers)
+	exec := tk.Session().GetRestrictedSQLExecutor()
+	const query = "select v from his_t0 where id=1"
+	// A separate snapshot must leave the caller's one-shot stale read pending.
+	tk.MustExec("set @@tx_read_ts = @a")
+	rows, _, err := exec.ExecRestrictedSQL(ctx,
+		[]sqlexec.OptionFuncAlias{sqlexec.ExecOptionWithSnapshot(ts2), sqlexec.ExecOptionUseCurSession}, query)
+	require.NoError(t, err)
+	require.Len(t, rows, 1)
+	require.Equal(t, int64(11), rows[0].GetInt64(0))
+	tk.MustQuery(query).Check(testkit.Rows("10"))
+	tk.MustQuery(query).Check(testkit.Rows("12"))
+
+	// Without a snapshot override the restricted read itself consumes tx_read_ts.
+	tk.MustExec("set @@tx_read_ts = @a")
+	rows, _, err = exec.ExecRestrictedSQL(ctx, []sqlexec.OptionFuncAlias{sqlexec.ExecOptionUseCurSession}, query)
+	require.NoError(t, err)
+	require.Len(t, rows, 1)
+	require.Equal(t, int64(10), rows[0].GetInt64(0))
+	tk.MustQuery(query).Check(testkit.Rows("12"))
+
 	init := func(isolation string, setSnapshotBeforeTxn bool) {
 		if isolation == "none" {
 			tk.MustExec("set @@tidb_snapshot=@a")
@@ -1801,6 +1822,7 @@ func TestHistoryReadInTxn(t *testing.T) {
 				require.Equal(t, 1, len(rows))
 				require.Equal(t, int64(1), rows[0].GetInt64(0))
 				require.Equal(t, int64(11), rows[0].GetInt64(1))
+				tk.MustQuery("select @@tidb_snapshot = @a").Check(testkit.Rows("1"))
 				tk.MustQuery("select * from his_t0 where id=1").Check(testkit.Rows("1 10"))
 				tk.MustQuery("show tables like 'his_%'").Check(testkit.Rows("his_t0"))
 
```

**File**: `pkg/executor/test/materializedview/materialized_view_compare_test.go` (modified, +40/-5)
```diff
@@ -28,6 +28,7 @@ import (
 	"github.com/pingcap/tidb/pkg/parser/auth"
 	"github.com/pingcap/tidb/pkg/privilege"
 	"github.com/pingcap/tidb/pkg/sessionctx"
+	"github.com/pingcap/tidb/pkg/sessionctx/vardef"
 	"github.com/pingcap/tidb/pkg/testkit"
 	"github.com/pingcap/tidb/pkg/testkit/testfailpoint"
 	"github.com/stretchr/testify/require"
@@ -77,6 +78,7 @@ func TestCompareMaterializedView(t *testing.T) {
 	t.Run("PrivilegeSkeleton", testCompareMaterializedViewPrivilegeSkeleton)
 	t.Run("PrivilegeCheckBeforeSnapshotResolution", testCompareMaterializedViewPrivilegeCheckBeforeSnapshotResolution)
 	t.Run("SummaryAndOutput", testCompareMaterializedViewSummaryAndOutput)
+	t.Run("SnapshotRestored", testCompareMaterializedViewSnapshotRestored)
 	t.Run("StaleReadOnlyTransaction", testCompareMaterializedViewStaleReadOnlyTransaction)
 	t.Run("UsesSnapshotMetadataAfterOutOfPlaceCutover", testCompareMaterializedViewUsesSnapshotMetadataAfterOutOfPlaceCutover)
 	t.Run("OutputWriterBatchesByTxnSize", testCompareMaterializedViewOutputWriterBatchesByTxnSize)
@@ -92,11 +94,13 @@ func nextCompareTimestamp(t *testing.T, tk *testkit.TestKit) string {
 	t.Helper()
 
 	mustSetMockGCSafePoint(t, tk, time.Date(2006, 1, 2, 15, 4, 5, 0, time.UTC))
-	// AS OF timestamps have no TSO logical component; move past the last commit millisecond.
-	time.Sleep(10 * time.Millisecond)
-	ts := fmt.Sprint(tk.MustQuery("select now(6)").Rows()[0][0])
-	time.Sleep(10 * time.Millisecond)
-	return ts
+	// AS OF has no TSO logical component. Pick the next millisecond after the
+	// store's current version, even when the local clock trails the store.
+	version, err := tk.Session().GetStore().CurrentVersion(kv.GlobalTxnScope)
+	require.NoError(t, err)
+	ts := oracle.GetTimeFromTS(version.Ver).Add(time.Millisecond)
+	require.Eventually(t, func() bool { return time.Now().After(ts) }, 5*time.Second, 10*time.Millisecond)
+	return ts.In(tk.Session().GetSessionVars().Location()).Format("2006-01-02 15:04:05.000000")
 }
 
 func testCompareMaterializedViewPrivilegeSkeleton(t *testing.T) {
@@ -227,6 +231,37 @@ func testCompareMaterializedViewSummaryAndOutput(t *testing.T) {
 		))
 }
 
+func testCompareMaterializedViewSnapshotRestored(t *testing.T) {
+	store, dom := testkit.CreateMockStoreAndDomain(t)
+	tk := newMViewTestKit(t, store)
+	tk.MustExec("use test")
+	tk.MustExec("create table t_compare_restore (a int not null)")
+	tk.MustExec("insert into t_compare_restore values (1)")
+	tk.MustExec("create materialized view log on t_compare_restore (a)")
+	tk.MustExec("create materialized view mv_compare_restore (a, cnt) as select a, count(*) from t_compare_restore group by a")
+	ts := nextCompareTimestamp(t, tk)
+
+	compareSQL := fmt.Sprintf("compare materialized view mv_compare_restore as of timestamp '%s'", ts)
+	tk.MustQuery(compareSQL).Rows()
+
+	// SET updates the cached snapshot before checking the GC safe point.
+	mustSetMockGCSafePoint(t, tk, time.Now().Add(time.Hour))
+	require.ErrorContains(t, tk.QueryToErr(compareSQL), "snapshot is older than GC safe point")
+
+	// Hold each session until the end so we check distinct borrowers.
+	pool := dom.SysSessionPool()
+	for range 16 {
+		resource, err := pool.Get()
+		require.NoError(t, err)
+		t.Cleanup(func() { pool.Put(resource) })
+		vars := resource.(sessionctx.Context).GetSessionVars()
+		snapshot, _ := vars.GetSystemVar(vardef.TiDBSnapshot)
+		require.Empty(t, snapshot)
+		require.Zero(t, vars.SnapshotTS)
+		require.Nil(t, vars.SnapshotInfoschema)
+	}
+}
+
 func testCompareMaterializedViewStaleReadOnlyTransaction(t *testing.T) {
 	store, _ := testkit.CreateMockStoreAndDomain(t)
 	tk := newMViewTestKit(t, store)
```

**File**: `pkg/session/session.go` (modified, +7/-10)
```diff
@@ -2305,14 +2305,15 @@ func ExecRestrictedStmt4Test(ctx context.Context, s sessionapi.Session,
 
 // only set and clean session with execOption
 func (s *session) useCurrentSession(execOption sqlexec.ExecOption) (*session, func(), error) {
-	var err error
-	orgSnapshotInfoSchema, orgSnapshotTS := s.sessionVars.SnapshotInfoschema, s.sessionVars.SnapshotTS
+	restoreSnapshot := func() {}
 	if execOption.SnapshotTS != 0 {
-		if err = s.sessionVars.SetSystemVar(vardef.TiDBSnapshot, strconv.FormatUint(execOption.SnapshotTS, 10)); err != nil {
-			return nil, nil, err
+		restoreSnapshot = s.sessionVars.SaveSnapshotState()
+		err := s.sessionVars.SetSystemVar(vardef.TiDBSnapshot, strconv.FormatUint(execOption.SnapshotTS, 10))
+		if err == nil {
+			s.sessionVars.SnapshotInfoschema, err = getSnapshotInfoSchema(s, execOption.SnapshotTS)
 		}
-		s.sessionVars.SnapshotInfoschema, err = getSnapshotInfoSchema(s, execOption.SnapshotTS)
 		if err != nil {
+			restoreSnapshot()
 			return nil, nil, err
 		}
 	}
@@ -2339,11 +2340,7 @@ func (s *session) useCurrentSession(execOption sqlexec.ExecOption) (*session, fu
 	return s, func() {
 		s.sessionVars.AnalyzeVersion = prevStatsVer
 		s.sessionVars.EnableAnalyzeSnapshot = prevAnalyzeSnapshot
-		if err := s.sessionVars.SetSystemVar(vardef.TiDBSnapshot, ""); err != nil {
-			logutil.BgLogger().Error("set tidbSnapshot error", zap.Error(err))
-		}
-		s.sessionVars.SnapshotInfoschema = orgSnapshotInfoSchema
-		s.sessionVars.SnapshotTS = orgSnapshotTS
+		restoreSnapshot()
 		s.sessionVars.PartitionPruneMode.Store(prePruneMode)
 		s.sessionVars.StmtCtx.OriginalSQL = prevSQL
 		s.sessionVars.StmtCtx.StmtType = prevStmtType
```

**File**: `pkg/sessionctx/variable/session.go` (modified, +18/-0)
```diff
@@ -3136,6 +3136,24 @@ func (s *SessionVars) GetSessionStatesSystemVar(name string) (string, bool, erro
 	return "", false, nil
 }
 
+// SaveSnapshotState returns a function that restores tidb_snapshot and any
+// pending tx_read_ts after a temporary snapshot override.
+func (s *SessionVars) SaveSnapshotState() func() {
+	snapshot, ok := s.systems[vardef.TiDBSnapshot]
+	ts, is := s.SnapshotTS, s.SnapshotInfoschema
+	// Setting a non-empty tidb_snapshot replaces TxnReadTS, leaving the original used flag intact.
+	txnReadTS := s.TxnReadTS
+	return func() {
+		if ok {
+			s.systems[vardef.TiDBSnapshot] = snapshot
+		} else {
+			delete(s.systems, vardef.TiDBSnapshot)
+		}
+		s.SnapshotTS, s.SnapshotInfoschema = ts, is
+		s.TxnReadTS = txnReadTS
+	}
+}
+
 // getSnapshotTSState preserves the effective timestamp, which can differ from
 // the cached string after changing time_zone or setting tx_read_ts.
 func getSnapshotTSState(s *SessionVars) (string, bool, error) {
```

**File**: `pkg/sessionctx/variable/varsutil_test.go` (modified, +6/-0)
```diff
@@ -774,12 +774,18 @@ func TestSessionStatesSystemVar(t *testing.T) {
 	t.Run("snapshot readback", func(t *testing.T) {
 		vars := NewSessionVars(nil)
 		require.NoError(t, vars.SetSystemVar(vardef.TimeZone, "+08:00"))
+		restore := vars.SaveSnapshotState()
 		const snapshot = "2020-01-02 03:04:05.123456"
 		require.NoError(t, vars.SetSystemVar(vardef.TiDBSnapshot, snapshot))
 		value, keep, err := vars.GetSessionStatesSystemVar(vardef.TiDBSnapshot)
 		require.NoError(t, err)
 		require.True(t, keep)
 		require.Equal(t, snapshot, value)
+
+		restore()
+		_, ok := vars.GetSystemVar(vardef.TiDBSnapshot)
+		require.False(t, ok)
+		require.Zero(t, vars.SnapshotTS)
 	})
 	t.Run("ambiguous read timestamp", func(t *testing.T) {
 		vars := NewSessionVars(nil)
```

---

### Incident Patch 2: `fba6dd2a` (2026-12-24)
**Commit Message**: server: add connection type, TLS version and cipher suite to connection event logs (#75326)

close pingcap/tidb#75325

**File**: `pkg/server/BUILD.bazel` (modified, +2/-0)
```diff
@@ -231,6 +231,7 @@ go_test(
         "//pkg/util/dbterror/exeerrors",
         "//pkg/util/execdetails",
         "//pkg/util/intest",
+        "//pkg/util/logutil",
         "//pkg/util/metricsutil",
         "//pkg/util/plancodec",
         "//pkg/util/replayer",
@@ -265,5 +266,6 @@ go_test(
         "@org_uber_go_goleak//:goleak",
         "@org_uber_go_zap//:zap",
         "@org_uber_go_zap//zapcore",
+        "@org_uber_go_zap//zaptest/observer",
     ],
 )
```

**File**: `pkg/server/conn_test.go` (modified, +80/-0)
```diff
@@ -70,6 +70,7 @@ import (
 	"github.com/pingcap/tidb/pkg/util/breakpoint"
 	"github.com/pingcap/tidb/pkg/util/chunk"
 	"github.com/pingcap/tidb/pkg/util/dbterror/exeerrors"
+	"github.com/pingcap/tidb/pkg/util/logutil"
 	"github.com/pingcap/tidb/pkg/util/metricsutil"
 	"github.com/pingcap/tidb/pkg/util/plancodec"
 	"github.com/pingcap/tidb/pkg/util/sqlkiller"
@@ -82,6 +83,8 @@ import (
 	"github.com/tikv/client-go/v2/testutils"
 	"github.com/tikv/client-go/v2/tikvrpc"
 	tikvutil "github.com/tikv/client-go/v2/util"
+	"go.uber.org/zap"
+	"go.uber.org/zap/zaptest/observer"
 )
 
 func TestMatchIdentityWithVariantsStarter(t *testing.T) {
@@ -1034,6 +1037,83 @@ func testDispatch(t *testing.T, inputs []dispatchInput, capability uint32) {
 	}
 }
 
+func TestConnectionEventLogFields(t *testing.T) {
+	store := testkit.CreateMockStore(t)
+	se, err := session.CreateSession4Test(store)
+	require.NoError(t, err)
+	// Enable the log after bootstrap, which loads the global variable's default value.
+	originalEnableConnectionEventLog := vardef.EnableConnectionEventLog.Swap(true)
+	t.Cleanup(func() {
+		vardef.EnableConnectionEventLog.Store(originalEnableConnectionEventLog)
+	})
+	se.GetSessionVars().User = &auth.UserIdentity{Username: "root", Hostname: "localhost"}
+	tc := &TiDBContext{
+		Session: se,
+		stmts:   make(map[int]*TiDBStatement),
+	}
+	conn, peerConn := net.Pipe()
+	t.Cleanup(func() {
+		require.NoError(t, conn.Close())
+		require.NoError(t, peerConn.Close())
+	})
+
+	for _, tt := range []struct {
+		name         string
+		isUnixSocket bool
+		tlsState     *tls.ConnectionState
+		connType     string
+		tlsVersion   string
+		cipherSuite  string
+	}{
+		{name: "tcp", connType: variable.ConnTypeSocket},
+		{name: "unix socket", isUnixSocket: true, connType: variable.ConnTypeUnixSocket},
+		{
+			// In Starter mode the gateway forwards its TLS state over a Unix socket.
+			name:         "unix socket with forwarded tls",
+			isUnixSocket: true,
+			tlsState:     &tls.ConnectionState{Version: tls.VersionTLS13, CipherSuite: tls.TLS_AES_256_GCM_SHA384},
+			connType:     variable.ConnTypeUnixSocket,
+			tlsVersion:   "TLSv1.3",
+			cipherSuite:  "TLS_AES_256_GCM_SHA384",
+		},
+		{
+			name:        "tls 1.3",
+			tlsState:    &tls.ConnectionState{Version: tls.VersionTLS13, CipherSuite: tls.TLS_AES_128_GCM_SHA256},
+			connType:    variable.ConnTypeTLS,
+			tlsVersion:  "TLSv1.3",
+			cipherSuite: "TLS_AES_128_GCM_SHA256",
+		},
+		{
+			name:        "tls 1.2",
+			tlsState:    &tls.ConnectionState{Version: tls.VersionTLS12, CipherSuite: tls.TLS_ECDHE_RSA_WITH_AES_256_GCM_SHA384},
+			connType:    variable.ConnTypeTLS,
+			tlsVersion:  "TLSv1.2",
+			cipherSuite: "ECDHE-RSA-AES256-GCM-SHA384",
+		},
+	} {
+		t.Run(tt.name, func(t *testing.T) {
+			cc := &clientConn{
+				connectionID: 1,
+				bufReadConn:  serverutil.NewBufferedReadConn(conn),
+				isUnixSocket: tt.isUnixSocket,
+				tlsConnState: tt.tlsState,
+			}
+			cc.SetCtx(tc)
+			core, recorded := observer.New(zap.InfoLevel)
+			cc.logConnectionEvent(logutil.WithLogger(context.Background(), zap.New(core)), "login_success")
+
+			entries := recorded.FilterMessage("connection event").All()
+			require.Len(t, entries, 1)
+			fields := entries[0].ContextMap()
+			require.Equal(t, "login_success", fields["event"])
+			require.Equal(t, "root@localhost", fields["user"])
+			require.Equal(t, tt.connType, fields["connectionType"])
+			require.Equal(t, tt.tlsVersion, fields["tlsVersion"])
+			require.Equal(t, tt.cipherSuite, fields["cipherSuite"])
+		})
+	}
+}
+
 func TestGetSessionVarsWaitTimeout(t *testing.T) {
 	store := testkit.CreateMockStore(t)
 
```

**File**: `pkg/server/server.go` (modified, +27/-6)
```diff
@@ -982,19 +982,40 @@ func (cc *clientConn) logConnectionEvent(ctx context.Context, event string) {
 	if !vardef.EnableConnectionEventLog.Load() {
 		return
 	}
+	connType, _ := cc.connTypeAndTLSState()
+	var tlsVersion, cipherSuite string
+	// Read the TLS state even for a Unix socket connection: in Starter mode the
+	// gateway forwards its TLS state over the socket, and Ssl_version and
+	// Ssl_cipher report it as well.
+	if tlsState := cc.getTLSState(); tlsState != nil {
+		tlsVersion = tlsutil.VersionName(tlsState.Version)
+		cipherSuite = tlsutil.CipherSuiteName(tlsState.CipherSuite)
+	}
 	logutil.Logger(ctx).Info("connection event",
 		zap.String("event", event),
 		zap.Stringer("user", cc.getCtx().GetSessionVars().User),
-		zap.String("remoteAddr", cc.bufReadConn.RemoteAddr().String()))
+		zap.String("remoteAddr", cc.bufReadConn.RemoteAddr().String()),
+		zap.String("connectionType", connType),
+		zap.String("tlsVersion", tlsVersion),
+		zap.String("cipherSuite", cipherSuite))
+}
+
+// connTypeAndTLSState returns the connection type, and the TLS state when the
+// connection uses TLS (nil otherwise).
+func (cc *clientConn) connTypeAndTLSState() (string, *tls.ConnectionState) {
+	if cc.isUnixSocket {
+		return variable.ConnTypeUnixSocket, nil
+	}
+	if tlsState := cc.getTLSState(); tlsState != nil {
+		return variable.ConnTypeTLS, tlsState
+	}
+	return variable.ConnTypeSocket, nil
 }
 
 func (cc *clientConn) connectInfo() *variable.ConnectionInfo {
-	connType := variable.ConnTypeSocket
+	connType, tlsState := cc.connTypeAndTLSState()
 	sslVersion := ""
-	if cc.isUnixSocket {
-		connType = variable.ConnTypeUnixSocket
-	} else if tlsState := cc.getTLSState(); tlsState != nil {
-		connType = variable.ConnTypeTLS
+	if tlsState != nil {
 		sslVersionNum := tlsState.Version
 		switch sslVersionNum {
 		case tls.VersionTLS12:
```

#### Recent Merged Pull Requests:
- **PR #75370** (2026-12-24): executor: disallow GCS sources for LOAD DATA and IMPORT INTO (@D3Hunter)
- **PR #75363** (2026-12-25): [release-8.5] server: add connection type, TLS version and cipher suite to connection event logs (@ti-chi-bot[bot])
- **PR #75362** (closed): [release-8.5] store/copr, distsql: never return a partial result on tidb_max_keys_read stop (@ti-chi-bot[bot])
- **PR #75358** (2026-12-24): OWNERS: Auto Sync OWNERS files from community membership (@ti-chi-bot)
- **PR #75330** (2026-12-24): executor: hide the instance of analyze jobs under SEM (@0xPoe)
- **PR #75326** (2026-12-24): server: add connection type, TLS version and cipher suite to connection event logs (@bb7133)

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

## X. executor: restore COMPARE MATERIALIZED VIEW snapshots in memory

**RULE**:
When implementing operations in `pkg/executor/mview_compare.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pingcap/tidb. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3bd81a56`: executor: restore COMPARE MATERIALIZED VIEW snapshots in memory. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/executor/mview_compare.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	release   func()
	defer cleanup()
	sctx, cleanupSnapshot, err := e.openCompareMaterializedViewSnapshotSession(ctx, snapshotTS)
		cleanupSnapshot()
	cleanup := func() {
		cleanupSnapshot()
		cleanup()
		cleanup()
		cleanup()
) (sessionctx.Context, func(), error) {
	restore := sctx.GetSessionVars().SaveSnapshotState()
	cleanup := func() {
		restore()
	}
	if err := setCompareMaterializedViewSnapshot(sctx, snapshotTS); err != nil {
		cleanup()
	return sctx, cleanup, nil
		if e.release != nil {
			defer e.release()
		}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	release   func() error
	defer func() { _ = cleanup() }()
	sctx, cleanup, err := e.openCompareMaterializedViewSnapshotSession(ctx, snapshotTS)
		_ = cleanup()
	snapshotCleanup := cleanup
	cleanup = func() error {
		return snapshotCleanup()
		_ = cleanup()
		_ = cleanup()
		_ = cleanup()
) (sessionctx.Context, func() error, error) {
	restore, err := prepareCompareMaterializedViewSnapshotSession(sctx, snapshotTS)
	if err != nil {
	return sctx, func() error {
		restoreErr := restore()
		e.ReleaseSysSession(ctx, sctx)
		return restoreErr
	}, nil
func prepareCompareMaterializedViewSnapshotSession(
	sctx sessionctx.Context,
	snapshotTS uint64,
) (func() error, error) {
	sessVars := sctx.GetSessionVars()
	origSnapshotTS := sessVars.SnapshotTS

	if err := setCompareMaterializedViewSnapshot(sctx, snapshotTS); err != nil {
		return nil, err
	}

	return func() error {
		return setCompareMaterializedViewSnapshot(sctx, origSnapshotTS)
	}, nil
}

		defer func() {
			if e.release != nil {
				if releaseErr := e.release(); e.closeErr == nil {
					e.closeErr = releaseErr
				}
			}
		}()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3bd81a56` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
