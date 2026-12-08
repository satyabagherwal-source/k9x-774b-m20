# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io-milvus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-08T07:39:00.312Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-08T07:39:00.312Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io-milvus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source**: github ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Source Version**: `0432522f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-08T07:38:53.636Z  
> **Learning ID**: `learn-github-milvus-io-milvus`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-08T07:38:53.630Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46831 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `client/entity/load_state.go`
```
// Licensed to the LF AI & Data foundation under one
// or more contributor license agreements. See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership. The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License. You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

package entity

import "github.com/milvus-io/milvus-proto/go-api/v3/commonpb"

type LoadStateCode commonpb.LoadState

const (
	// LoadStateNone      LoadStateCode = LoadStateCode(commonpb.LoadState)
	LoadStateLoading   LoadStateCode = LoadStateCode(commonpb.LoadState_LoadStateLoading)
	LoadStateLoaded    LoadStateCode = LoadStateCode(commonpb.LoadState_LoadStateLoaded)
	LoadStateUnloading LoadStateCode = LoadStateCode(commonpb.LoadState_LoadStateNotExist)
	LoadStateNotLoad   LoadStateCode = LoadStateCode(commonpb.LoadState_LoadStateNotLoad)
)

type LoadState struct {
	State    LoadStateCode
	Progress int64
}

```

### Core Architecture Module: `client/internal/rowutil/fields.go`
```
// Licensed to the LF AI & Data foundation under one
// or more contributor license agreements. See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership. The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License. You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

// Package rowutil owns field mapping shared by SDK row conversion and mutation operands.
package rowutil

import (
	"fmt"
	"reflect"
	"strings"
)

const (
	MilvusTag          = "milvus"
	MilvusSkipTagValue = "-"
	MilvusTagSep       = ";"
	MilvusTagName      = "NAME"
)

type Field struct {
	Value reflect.Value
	// IsPtr applies to struct fields, whose pointers encode nullable columns.
	// Map values keep their original representation for the column converter.
	IsPtr bool
}

// ParseFields maps row values to column names. It preserves writable values for
// primary-key write-back and flattens embedded value structs, as row conversion does.
func ParseFields(value reflect.Value) (map[string]Field, error) {
	for value.Kind() == reflect.Ptr {
		value = value.Elem()
	}
	fields := make(map[string]Field)
	switch value.Kind() {
	case reflect.Map:
		if value.Type().Key().Kind() != reflect.String {
			return nil, fmt.Errorf("unsupported row map key type: %s", value.Type().Key())
		}
		iter := value.MapRange()
		for iter.Next() {
			fields[iter.Key().String()] = Field{Value: iter.Value()}
		}
	case reflect.Struct:
		for i := 0; i < value.NumField(); i++ {
			fieldType := value.Type().Field(i)
			if fieldType.Anonymous && fieldType.Type.Kind() == reflect.Struct {
				embedded, err := ParseFields(value.Field(i))
				if err != nil {
					return nil, err
				}
				for name, field := range embedded {
					if _, exists := fields[name]; exists {
						return nil, fmt.Errorf("column has duplicated name: %s when parsing field: %s", name, fieldType.Name)
					}
					fields[name] = field
				}
				continue
			}
			name := fieldType.Name
			if tag, ok := fieldType.Tag.Lookup(MilvusTag); ok {
				if tag == MilvusSkipTagValue {
					continue
				}
				if taggedName, ok := ParseTagSetting(tag, MilvusTagSep)[MilvusTagName]; ok {
					name = taggedName
				}
			}
			if _, exists := fields[name]; exists {
				return nil, fmt.Errorf("column has duplicated name: %s when parsing field: %s", name, fieldType.Name)
			}
			fieldValue := value.Field(i)
			isPtr := fieldValue.Kind() == reflect.Ptr
			if fieldValue.Kind() == reflect.Array {
				fieldValue = fieldValue.Slice(0, fieldValue.Len())
			}
			fields[name] = Field{Value: fieldValue, IsPtr: isPtr}
		}
	default:
		return nil, fmt.Errorf("unsupported row type: %s", value.Kind())
	}
	return fields, nil
}

// ParseTagSetting parses struct tag attributes, including escaped separators.
func ParseTagSetting(str string, sep string) map[string]string {
	settings := map[string]string{}
	names := strings.Split(str, sep)

	for i := 0; i < len(names); i++ {
		j := i
		if len(names[j]) > 0 {
			for {
				if names[j][len(names[j])-1] == '\\' {
					i++
					names[j] = names[j][0:len(names[j])-1] + sep + names[i]
					names[i] = ""
				} else {
					break
				}
			}
		}

		values := strings.Split(names[j], ":")
		k := strings.TrimSpace(strings.ToUpper(values[0]))

		if len(values) >= 2 {
			settings[k] = strings.Join(values[1:], ":")
		} else if k != "" {
			settings[k] = k
		}
	}

	return settings
}

```

### Core Architecture Module: `client/internal/typeutil/typeutil.go`
```
// Licensed to the LF AI & Data foundation under one
// or more contributor license agreements. See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership. The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License. You may obtain a copy of the License at
//
// http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

// Package typeutil contains the small set of generic and vector helpers used
// by the standalone Go SDK.
package typeutil

import (
	"encoding/binary"
	"math"
	"sync"

	"github.com/x448/float16"

	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
)

type ConcurrentMap[K comparable, V any] struct {
	inner sync.Map
}

func NewConcurrentMap[K comparable, V any]() *ConcurrentMap[K, V] {
	return &ConcurrentMap[K, V]{}
}

func (m *ConcurrentMap[K, V]) Get(key K) (V, bool) {
	var zero V
	value, ok := m.inner.Load(key)
	if !ok {
		return zero, false
	}
	return value.(V), true
}

func (m *ConcurrentMap[K, V]) Insert(key K, value V) {
	m.inner.Store(key, value)
}

func (m *ConcurrentMap[K, V]) Remove(key K) {
	m.inner.Delete(key)
}

type Set[T comparable] map[T]struct{}

func NewSet[T comparable](elements ...T) Set[T] {
	set := make(Set[T], len(elements))
	for _, element := range elements {
		set[element] = struct{}{}
	}
	return set
}

func (set Set[T]) Complement(other Set[T]) Set[T] {
	result := NewSet[T]()
	for element := range set {
		if _, ok := other[element]; !ok {
			result[element] = struct{}{}
		}
	}
	return result
}

func Float32ArrayToBytes(values []float32) []byte {
	result := make([]byte, 4*len(values))
	for i, value := range values {
		binary.LittleEndian.PutUint32(result[i*4:], math.Float32bits(value))
	}
	return result
}

func Float32ArrayToFloat16Bytes(values []float32) []byte {
	result := make([]byte, 2*len(values))
	for i, value := range values {
		binary.LittleEndian.PutUint16(result[i*2:], float16.Fromfloat32(value).Bits())
	}
	return result
}

func Float16BytesToFloat32Vector(values []byte) []float32 {
	result := make([]float32, len(values)/2)
	for i := range result {
		result[i] = float16.Frombits(binary.LittleEndian.Uint16(values[i*2:])).Float32()
	}
	return result
}

func Float32ArrayToBFloat16Bytes(values []float32) []byte {
	result := make([]byte, 2*len(values))
	for i, value := range values {
		binary.LittleEndian.PutUint16(result[i*2:], uint16(math.Float32bits(value)>>16))
	}
	return result
}

func BFloat16BytesToFloat32Vector(values []byte) []float32 {
	result := make([]float32, len(values)/2)
	for i := range result {
		result[i] = math.Float32frombits(uint32(binary.LittleEndian.Uint16(values[i*2:])) << 16)
	}
	return result
}

func Int8ArrayToBytes(values []int8) []byte {
	result := make([]byte, len(values))
	for i, value := range values {
		result[i] = byte(value)
	}
	return result
}

func IsVectorType(dataType schemapb.DataType) bool {
	switch dataType {
	case schemapb.DataType_BinaryVector,
		schemapb.DataType_FloatVector,
		schemapb.DataType_Float16Vector,
		schemapb.DataType_BFloat16Vector,
		schemapb.DataType_SparseFloatVector,
		schemapb.DataType_Int8Vector,
		schemapb.DataType_ArrayOfVector:
		return true
	default:
		return false
	}
}

```

### Core Architecture Module: `cmd/components/util.go`
```
package components

import (
	"context"
	"fmt"
	"os"
	"path/filepath"
	"runtime/pprof"
	"time"

	"github.com/cockroachdb/errors"

	"github.com/milvus-io/milvus/internal/util/sessionutil"
	"github.com/milvus-io/milvus/pkg/v3/mlog"
	"github.com/milvus-io/milvus/pkg/v3/util/conc"
	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
)

var errStopTimeout = errors.New("stop timeout")

// exitWhenStopTimeout stops a component with timeout and exit progress when timeout.
func exitWhenStopTimeout(stop func() error, timeout time.Duration) error {
	err := stopWithTimeout(stop, timeout)
	if errors.Is(err, errStopTimeout) {
		start := time.Now()
		dumpPprof()
		mlog.Info(context.TODO(), "stop progress timeout, force exit",
			mlog.FieldComponent(paramtable.GetRole()),
			mlog.Duration("cost", time.Since(start)),
			mlog.Err(err))
		sessionutil.RevokeLeasesBeforeExit(time.Second)
		mlog.Cleanup()
		os.Exit(1)
	}
	return err
}

// stopWithTimeout stops a component with timeout.
func stopWithTimeout(stop func() error, timeout time.Duration) error {
	ctx, cancel := context.WithTimeout(context.Background(), timeout)
	defer cancel()

	future := conc.Go(func() (struct{}, error) {
		return struct{}{}, stop()
	})
	select {
	case <-future.Inner():
		return errors.Wrap(future.Err(), "failed to stop component")
	case <-ctx.Done():
		return errStopTimeout
	}
}

// profileType defines the structure for each type of profile to be collected
type profileType struct {
	name     string               // Name of the profile type
	filename string               // File path for the profile
	dump     func(*os.File) error // Function to dump the profile data
}

// dumpPprof collects various performance profiles
func dumpPprof() {
	// Get pprof directory from configuration
	pprofDir := paramtable.Get().ProfileCfg.PprofPath.GetValue()

	// Clean existing directory if not empty
	if pprofDir != "" {
		if err := os.RemoveAll(pprofDir); err != nil {
			mlog.Error(context.TODO(), "failed to clean pprof directory",
				mlog.String("path", pprofDir),
				mlog.Err(err))
		}
	}

	// Recreate directory with proper permissions
	if err := os.MkdirAll(pprofDir, 0o755); err != nil {
		mlog.Error(context.TODO(), "failed to create pprof directory",
			mlog.String("path", pprofDir),
			mlog.Err(err))
		return
	}

	// Generate base file path with timestamp
	baseFilePath := filepath.Join(
		pprofDir,
		fmt.Sprintf("%s_pprof_%s",
			paramtable.GetRole(),
			time.Now().Format("20060102_150405"),
		),
	)

	// Define all profile types to be collected
	profiles := []profileType{
		{
			name:     "goroutine",
			filename: baseFilePath + "_goroutine.prof",
			dump: func(f *os.File) error {
				return pprof.Lookup("goroutine").WriteTo(f, 0)
			},
		},
		{
			name:     "heap",
			filename: baseFilePath + "_heap.prof",
			dump: func(f *os.File) error {
				return pprof.WriteHeapProfile(f)
			},
		},
		{
			name:     "block",
			filename: baseFilePath + "_block.prof",
			dump: func(f *os.File) error {
				return pprof.Lookup("block").WriteTo(f, 0)
			},
		},
		{
			name:     "mutex",
			filename: baseFilePath + "_mutex.prof",
			dump: func(f *os.File) error {
				return pprof.Lookup("mutex").WriteTo(f, 0)
			},
		},
	}

	// Create all profile files and store file handles
	files := make(map[string]*os.File)
	for _, p := range profiles {
		f, err := os.Create(p.filename)
		if err != nil {
			mlog.Error(context.TODO(), "could not create profile file",
				mlog.String("profile", p.name),
				mlog.Err(err))
			for filename, f := range files {
				f.Close()
				os.Remove(filename)
			}
			return
		}
		files[p.filename] = f
	}
	// Ensure all files are closed when function returns
	defer func() {
		for _, f := range files {
			f.Close()
		}
	}()

	for _, p := range profiles {
		if err := p.dump(files[p.filename]); err != nil {
			mlog.Error(context.TODO(), "could not write profile",
				mlog.String("profile", p.name),
				mlog.Err(err))
		}
	}
}

```

### Core Architecture Module: `cmd/milvus/util.go`
```
package milvus

import (
	"context"
	"flag"
	"fmt"
	"io"
	"os"
	"path"
	"runtime"
	"time"

	"github.com/gofrs/flock"

	"github.com/milvus-io/milvus/cmd/roles"
	"github.com/milvus-io/milvus/internal/util/sessionutil"
	"github.com/milvus-io/milvus/pkg/v3/mlog"
	"github.com/milvus-io/milvus/pkg/v3/util/etcd"
	"github.com/milvus-io/milvus/pkg/v3/util/hardware"
	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
)

func makeRuntimeDir(dir string) error {
	perm := os.FileMode(0o755)
	// os.MkdirAll equal to `mkdir -p`
	err := os.MkdirAll(dir, perm)
	if err != nil {
		// err will be raised only when dir exists and dir is a file instead of a directory.
		return fmt.Errorf("create runtime dir %s failed, err: %s", dir, err.Error())
	}

	tmpFile, err := os.CreateTemp(dir, "tmp")
	if err != nil {
		return err
	}
	fileName := tmpFile.Name()
	tmpFile.Close()
	os.Remove(fileName)
	return nil
}

// create runtime folder
func createRuntimeDir(sType string) string {
	var writer io.Writer
	if sType == typeutil.EmbeddedRole {
		writer = io.Discard
	} else {
		writer = os.Stderr
	}
	runtimeDir := "/run/milvus"
	if runtime.GOOS == "windows" {
		runtimeDir = "run"
		if err := makeRuntimeDir(runtimeDir); err != nil {
			fmt.Fprintf(writer, "Create runtime directory at %s failed\n", runtimeDir)
			os.Exit(-1)
		}
	} else {
		if err := makeRuntimeDir(runtimeDir); err != nil {
			fmt.Fprintf(writer, "Set runtime dir at %s failed, set it to /tmp/milvus directory\n", runtimeDir)
			runtimeDir = "/tmp/milvus"
			if err = makeRuntimeDir(runtimeDir); err != nil {
				fmt.Fprintf(writer, "Create runtime directory at %s failed\n", runtimeDir)
				os.Exit(-1)
			}
		}
	}
	return runtimeDir
}

func createPidFile(w io.Writer, filename string, runtimeDir string) (*flock.Flock, error) {
	fileFullName := path.Join(runtimeDir, filename)

	fd, err := os.OpenFile(fileFullName, os.O_CREATE|os.O_RDWR, 0o664)
	if err != nil {
		return nil, fmt.Errorf("file %s is locked, error = %w", filename, err)
	}
	fmt.Fprintln(w, "open pid file:", fileFullName)

	defer fd.Close()

	fd.Truncate(0)
	_, err = fmt.Fprintf(fd, "%d", os.Getpid())
	if err != nil {
		return nil, fmt.Errorf("file %s write fail, error = %w", filename, err)
	}

	lock := flock.New(fileFullName)
	_, err = lock.TryLock()
	if err != nil {
		return nil, fmt.Errorf("file %s is locked, error = %w", filename, err)
	}

	fmt.Fprintln(w, "lock pid file:", fileFullName)
	return lock, nil
}

func getPidFileName(serverType string, alias string) string {
	var filename string
	if len(alias) != 0 {
		filename = fmt.Sprintf("%s-%s.pid", serverType, alias)
	} else {
		filename = serverType + ".pid"
	}
	return filename
}

func closePidFile(fd *os.File) {
	fd.Close()
}

func removePidFile(lock *flock.Flock) {
	filename := lock.Path()
	lock.Close()
	os.Remove(filename)
}

func GetMilvusRoles(args []string, flags *flag.FlagSet) *roles.MilvusRoles {
	alias, enableRootCoord, enableQueryCoord, enableDataCoord, enableQueryNode,
		enableDataNode, enableProxy, enableStreamingNode := formatFlags(args, flags)
	serverType := args[2]
	role := roles.NewMilvusRoles()
	role.Alias = alias
	role.ServerType = serverType

	switch serverType {
	case typeutil.ProxyRole:
		role.EnableProxy = true
	case typeutil.QueryNodeRole:
		role.EnableQueryNode = true
	case typeutil.DataNodeRole:
		role.EnableDataNode = true
	case typeutil.StreamingNodeRole:
		role.EnableStreamingNode = true
	case typeutil.StandaloneRole, typeutil.EmbeddedRole:
		role.EnableMixCoord = true
		role.EnableProxy = true
		role.EnableQueryNode = true
		role.EnableDataNode = true
		role.EnableStreamingNode = true
		role.Local = true
		role.Embedded = serverType == typeutil.EmbeddedRole
		sessionutil.EnableStandaloneLabel()
	case typeutil.MixCoordRole:
		role.EnableMixCoord = true
	case typeutil.MixtureRole:
		role.EnableRootCoord = enableRootCoord
		role.EnableQueryCoord = enableQueryCoord
		role.EnableDataCoord = enableDataCoord
		role.EnableQueryNode = enableQueryNode
		role.EnableDataNode = enableDataNode
		role.EnableProxy = enableProxy
		role.EnableStreamingNode = enableStreamingNode

	case typeutil.CDCRole:
		role.EnableCDC = true
	default:
		fmt.Fprintf(os.Stderr, "Unknown server type = %s\n%s", serverType, getHelp())
		os.Exit(-1)
	}

	return role
}

func formatFlags(args []string, flags *flag.FlagSet) (alias string, enableRootCoord, enableQueryCoord,
	enableDataCoord, enableQueryNode, enableDataNode, enableProxy bool, enableStreamingNode bool,
) {
	flags.StringVar(&alias, "alias", "", "set alias")
	var enableIndexCoord bool
	flags.BoolVar(&enableRootCoord, typeutil.RootCoordRole, false, "enable root coordinator")
	flags.BoolVar(&enableQueryCoord, typeutil.QueryCoordRole, false, "enable query coordinator")
	flags.BoolVar(&enableDataCoord, typeutil.DataCoordRole, false, "enable data coordinator")
	flags.BoolVar(&enableIndexCoord, typeutil.IndexCoordRole, false, "enable index coordinator")
	flags.BoolVar(&enableQueryNode, typeutil.QueryNodeRole, false, "enable query node")
	flags.BoolVar(&enableDataNode, typeutil.DataNodeRole, false, "enable data node")
	flags.BoolVar(&enableProxy, typeutil.ProxyRole, false, "enable proxy node")
	flags.BoolVar(&enableStreamingNode, typeutil.StreamingNodeRole, false, "enable streaming node")

	serverType := args[2]
	if serverType == typeutil.EmbeddedRole {
		flags.SetOutput(io.Discard)
	}
	hardware.InitMaxprocs(serverType, flags)
	if err := flags.Parse(args[3:]); err != nil {
		os.Exit(-1)
	}
	return alias, enableRootCoord, enableQueryCoord, enableDataCoord, enableQueryNode, enableDataNode, enableProxy, enableStreamingNode
}

func getHelp() string {
	return runLine + "\n" + serverTypeLine
}

func CleanSession(metaPath string, etcdEndpoints []string, sessionSuffix []string) error {
	if len(sessionSuffix) == 0 {
		mlog.Warn(context.TODO(), "not found session info , skip to clean sessions")
		return nil
	}

	etcdCli, err := etcd.GetRemoteEtcdClient(etcdEndpoints)
	if err != nil {
		return err
	}
	defer etcdCli.Close()

	ctx, cancel := context.WithTimeout(context.TODO(), 5*time.Second)
	defer cancel()

	targets, err := collectSessionCleanupTargets(ctx, etcdCli, path.Join(metaPath, sessionutil.DefaultServiceRoot), sessionSuffix)
	if err != nil {
		return err
	}
	if err := deleteSessionCleanupTargets(ctx, etcdCli, targets); err != nil {
		return err
	}
	keys := make([]string, 0, len(targets))
	for _, target := range targets {
		keys = append(keys, target.key)
	}
	mlog.Info(ctx, "finished session cleanup", mlog.Strings("keys", keys))
	return nil
}

```

### Core Architecture Module: `cmd/tools/migration/legacy/util.go`
```
package legacy

import (
	"fmt"

	"github.com/milvus-io/milvus/cmd/tools/migration/utils"
)

func BuildCollectionIndexKey210(collectionID, indexID utils.UniqueID) string {
	return fmt.Sprintf("%s/%d/%d", IndexMetaBefore220Prefix, collectionID, indexID)
}

func BuildSegmentIndexKey210(segmentID, indexID utils.UniqueID) string {
	return fmt.Sprintf("%s/%d/%d", SegmentIndexPrefixBefore220, segmentID, indexID)
}

func BuildIndexBuildKey210(buildID utils.UniqueID) string {
	return fmt.Sprintf("%s/%d", IndexBuildPrefixBefore220, buildID)
}

```

### Core Architecture Module: `cmd/tools/migration/utils/util.go`
```
package utils

import (
	"fmt"
	"strconv"
	"strings"

	"github.com/milvus-io/milvus/internal/metastore/kv/rootcoord"
	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
)

type (
	UniqueID  = typeutil.UniqueID
	Timestamp = typeutil.Timestamp
)

type errNotOfTsKey struct {
	key string
}

func (e errNotOfTsKey) Error() string {
	return fmt.Sprintf("%s is not of snapshot", e.key)
}

func NewErrNotOfTsKey(key string) *errNotOfTsKey {
	return &errNotOfTsKey{key: key}
}

func IsErrNotOfTsKey(err error) bool {
	_, ok := err.(*errNotOfTsKey)
	return ok
}

func SplitBySeparator(s string) (key string, ts Timestamp, err error) {
	got := strings.Split(s, rootcoord.SnapshotsSep)
	if len(got) != 2 {
		return "", 0, NewErrNotOfTsKey(s)
	}
	convertedTs, err := strconv.Atoi(got[1])
	if err != nil {
		return "", 0, fmt.Errorf("%s is not of snapshot", s)
	}
	return got[0], Timestamp(convertedTs), nil
}

func GetFileName(p string) string {
	got := strings.Split(p, "/")
	l := len(got)
	return got[l-1]
}

```

### Core Architecture Module: `internal/agg/aggregate_util.go`
```
package agg

import (
	"encoding/binary"
	"fmt"
	"hash"
	"hash/fnv"
	"math"
	"unsafe"

	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
	"github.com/milvus-io/milvus/pkg/v3/util/merr"
	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
)

func NewFieldAccessor(fieldType schemapb.DataType) (FieldAccessor, error) {
	switch fieldType {
	case schemapb.DataType_Bool:
		return newBoolFieldAccessor(), nil
	case schemapb.DataType_Int8, schemapb.DataType_Int16, schemapb.DataType_Int32:
		return newInt32FieldAccessor(), nil
	case schemapb.DataType_Int64:
		return newInt64FieldAccessor(), nil
	case schemapb.DataType_Timestamptz:
		return newTimestamptzFieldAccessor(), nil
	case schemapb.DataType_VarChar, schemapb.DataType_String:
		return newStringFieldAccessor(), nil
	case schemapb.DataType_Float:
		return newFloat32FieldAccessor(), nil
	case schemapb.DataType_Double:
		return newFloat64FieldAccessor(), nil
	default:
		return nil, merr.WrapErrParameterInvalidMsg("unsupported data type for hasher")
	}
}

type FieldAccessor interface {
	Hash(idx int) uint64
	ValAt(idx int) interface{}
	IsNullAt(idx int) bool
	SetVals(fieldData *schemapb.FieldData)
	RowCount() int
}

// Special hash value for null - using a prime number unlikely to collide
const nullHashValue uint64 = 0x9E3779B97F4A7C15

type Int32FieldAccessor struct {
	vals      []int32
	validData []bool
	hasher    hash.Hash64
	buffer    []byte
}

func (i32Field *Int32FieldAccessor) Hash(idx int) uint64 {
	if idx < 0 || idx >= len(i32Field.vals) {
		panic(fmt.Sprintf("Int32FieldAccessor.Hash: index %d out of range [0,%d)", idx, len(i32Field.vals)))
	}
	if i32Field.IsNullAt(idx) {
		return nullHashValue
	}
	i32Field.hasher.Reset()
	val := i32Field.vals[idx]
	binary.LittleEndian.PutUint32(i32Field.buffer, uint32(val))
	i32Field.hasher.Write(i32Field.buffer)
	ret := i32Field.hasher.Sum64()
	return ret
}

func (i32Field *Int32FieldAccessor) SetVals(fieldData *schemapb.FieldData) {
	i32Field.vals = fieldData.GetScalars().GetIntData().GetData()
	i32Field.validData = typeutil.GetFieldDataValidData(fieldData)
}

func (i32Field *Int32FieldAccessor) RowCount() int {
	return len(i32Field.vals)
}

func (i32Field *Int32FieldAccessor) ValAt(idx int) interface{} {
	return i32Field.vals[idx]
}

func (i32Field *Int32FieldAccessor) IsNullAt(idx int) bool {
	if len(i32Field.validData) == 0 {
		return false // No validity data means all values are valid
	}
	return !i32Field.validData[idx]
}

func newInt32FieldAccessor() FieldAccessor {
	return &Int32FieldAccessor{hasher: fnv.New64a(), buffer: make([]byte, 4)}
}

type Int64FieldAccessor struct {
	vals      []int64
	validData []bool
	hasher    hash.Hash64
	buffer    []byte
}

func (i64Field *Int64FieldAccessor) Hash(idx int) uint64 {
	if idx < 0 || idx >= len(i64Field.vals) {
		panic(fmt.Sprintf("Int64FieldAccessor.Hash: index %d out of range [0,%d)", idx, len(i64Field.vals)))
	}
	if i64Field.IsNullAt(idx) {
		return nullHashValue
	}
	i64Field.hasher.Reset()
	val := i64Field.vals[idx]
	binary.LittleEndian.PutUint64(i64Field.buffer, uint64(val))
	i64Field.hasher.Write(i64Field.buffer)
	return i64Field.hasher.Sum64()
}

func (i64Field *Int64FieldAccessor) SetVals(fieldData *schemapb.FieldData) {
	i64Field.vals = fieldData.GetScalars().GetLongData().GetData()
	i64Field.validData = typeutil.GetFieldDataValidData(fieldData)
}

func (i64Field *Int64FieldAccessor) RowCount() int {
	return len(i64Field.vals)
}

func (i64Field *Int64FieldAccessor) ValAt(idx int) interface{} {
	return i64Field.vals[idx]
}

func (i64Field *Int64FieldAccessor) IsNullAt(idx int) bool {
	if len(i64Field.validData) == 0 {
		return false
	}
	return !i64Field.validData[idx]
}

func newInt64FieldAccessor() FieldAccessor {
	return &Int64FieldAccessor{hasher: fnv.New64a(), buffer: make([]byte, 8)}
}

type TimestamptzFieldAccessor struct {
	vals      []int64
	validData []bool
	hasher    hash.Hash64
	buffer    []byte
}

func (tzField *TimestamptzFieldAccessor) Hash(idx int) uint64 {
	if idx < 0 || idx >= len(tzField.vals) {
		panic(fmt.Sprintf("TimestamptzFieldAccessor.Hash: index %d out of range [0,%d)", idx, len(tzField.vals)))
	}
	if tzField.IsNullAt(idx) {
		return nullHashValue
	}
	tzField.hasher.Reset()
	val := tzField.vals[idx]
	binary.LittleEndian.PutUint64(tzField.buffer, uint64(val))
	tzField.hasher.Write(tzField.buffer)
	return tzField.hasher.Sum64()
}

func (tzField *TimestamptzFieldAccessor) SetVals(fieldData *schemapb.FieldData) {
	tzField.vals = fieldData.GetScalars().GetTimestamptzData().GetData()
	tzField.validData = typeutil.GetFieldDataValidData(fieldData)
}

func (tzField *TimestamptzFieldAccessor) RowCount() int {
	return len(tzField.vals)
}

func (tzField *TimestamptzFieldAccessor) ValAt(idx int) interface{} {
	return tzField.vals[idx]
}

func (tzField *TimestamptzFieldAccessor) IsNullAt(idx int) bool {
	if len(tzField.validData) == 0 {
		return false
	}
	return !tzField.validData[idx]
}

func newTimestamptzFieldAccessor() FieldAccessor {
	return &TimestamptzFieldAccessor{hasher: fnv.New64a(), buffer: make([]byte, 8)}
}

// BoolFieldAccessor
type BoolFieldAccessor struct {
	vals      []bool
	validData []bool
	hasher    hash.Hash64
	buffer    []byte
}

func (boolField *BoolFieldAccessor) Hash(idx int) uint64 {
	if idx < 0 || idx >= len(boolField.vals) {
		panic(fmt.Sprintf("BoolFieldAccessor.Hash: index %d out of range [0,%d)", idx, len(boolField.vals)))
	}
	if boolField.IsNullAt(idx) {
		return nullHashValue
	}
	boolField.hasher.Reset()
	val := boolField.vals[idx]
	if val {
		boolField.buffer[0] = 1
	} else {
		boolField.buffer[0] = 0
	}
	boolField.hasher.Write(boolField.buffer[:1])
	return boolField.hasher.Sum64()
}

func (boolField *BoolFieldAccessor) SetVals(fieldData *schemapb.FieldData) {
	boolField.vals = fieldData.GetScalars().GetBoolData().GetData()
	boolField.validData = typeutil.GetFieldDataValidData(fieldData)
}

func (boolField *BoolFieldAccessor) RowCount() int {
	return len(boolField.vals)
}

func (boolField *BoolFieldAccessor) ValAt(idx int) interface{} {
	return boolField.vals[idx]
}

func (boolField *BoolFieldAccessor) IsNullAt(idx int) bool {
	if len(boolField.validData) == 0 {
		return false
	}
	return !boolField.validData[idx]
}

func newBoolFieldAccessor() FieldAccessor {
	return &BoolFieldAccessor{hasher: fnv.New64a(), buffer: make([]byte, 1)}
}

// Float32FieldAccessor
type Float32FieldAccessor struct {
	vals      []float32
	validData []bool
	hasher    hash.Hash64
	buffer    []byte
}

func (f32FieldAccessor *Float32FieldAccessor) Hash(idx int) uint64 {
	if idx < 0 || idx >= len(f32FieldAccessor.vals) {
		panic(fmt.Sprintf("Float32FieldAccessor.Hash: index %d out of range [0,%d)", idx, len(f32FieldAccessor.vals)))
	}
	if f32FieldAccessor.IsNullAt(idx) {
		return nullHashValue
	}
	f32FieldAccessor.hasher.Reset()
	val := f32FieldAccessor.vals[idx]
	binary.LittleEndian.PutUint32(f32FieldAccessor.buffer, math.Float32bits(val))
	f32FieldAccessor.hasher.Write(f32FieldAccessor.buffer[:4])
	return f32FieldAccessor.hasher.Sum64()
}

func (f32FieldAccessor *Float32FieldAccessor) SetVals(fieldData *schemapb.FieldData) {
	f32FieldAccessor.vals = fieldData.GetScalars().GetFloatData().GetData()
	f32FieldAccessor.validData = typeutil.GetFieldDataValidData(fieldData)
}

func (f32FieldAccessor *Float32FieldAccessor) RowCount() int {
	return len(f32FieldAccessor.vals)
}

func (f32FieldAccessor *Float32FieldAccessor) ValAt(idx int) interface{} {
	return f32FieldAccessor.vals[idx]
}

func (f32FieldAccessor *Float32FieldAccessor) IsNullAt(idx int) bool {
	if len(f32FieldAccessor.validData) == 0 {
		return false
	}
	return !f32FieldAccessor.validData[idx]
}

func newFloat32FieldAccessor() FieldAccessor {
	return &Float32FieldAccessor{hasher: fnv.New64a(), buffer: make([]byte, 4)}
}

// Float64FieldAccessor
type Float64FieldAccessor struct {
	vals      []float64
	validData []bool
	hasher    hash.Hash64
	buffer    []byte
}

func (f64Field *Float64FieldAccessor) Hash(idx int) uint64 {
	if idx < 0 || idx >= len(f64Field.vals) {
		panic(fmt.Sprintf("Float64FieldAccessor.Hash: index %d out of range [0,%d)", idx, len(f64Field.vals)))
	}
	if f64Field.IsNullAt(idx) {
		return nullHashValue
	}
	f64Field.hasher.Reset()
	val := f64Field.vals[idx]
	binary.LittleEndian.PutUint64(f64Field.buffer, math.Float64bits(val))
	f64Field.hasher.Write(f64Field.buffer)
	return f64Field.hasher.Sum64()
}

func (f64Field *Float64FieldAccessor) SetVals(fieldData *schemapb.FieldData) {
	f64Field.vals = fieldData.GetScalars().GetDoubleData().GetData()
	f64Field.validData = typeutil.GetFieldDataValidData(fieldData)
}

func (f64Field *Float64FieldAccessor) RowCount() int {
	return len(f64Field.vals)
}

func (f64Field *Float64FieldAccessor) ValAt(idx int) interface{} {
	return f64Field.vals[idx]
}

func (f64Field *Float64FieldAccessor) IsNullAt(idx int) bool {
	if len(f64Field.validData) == 0 {
		return false
	}
	return !f64Field.validData[idx]
}

func newFloat64FieldAccessor() FieldAccessor {
	return &Float64FieldAccessor{hasher: fnv.New64a(), buffer: make([]byte, 8)}
}

// StringFieldAccessor
type StringFieldAccessor struct {
	vals      []string
	validData []bool
	hasher    hash.Hash64
}

func (stringField *StringFieldAccessor) Hash(idx int) uint64 {
	if idx < 0 || idx >= len(stringField.vals) {
		panic(fmt.Sprintf("StringFieldAccessor.Hash: index %d out of range [0,%d)", idx, len(stringField.vals)))
	}
	if stringField.IsNullAt(idx) {
		return nullHashValue
	}
	stringField.hasher.Reset()
	val := stringField.vals[idx]
	b := unsafe.Slice(unsafe.StringData(val), len(val))
	stringField.hasher.Write(b)
	return stringField.hasher.Sum64()
}

func (stringField *StringFieldAccessor) SetVals(fieldData *schemapb.FieldData) {
	stringField.vals = fieldData.GetScalars().GetStringData().GetData()
	stringField.validData = typeutil.GetFieldDataValidData(fieldData)
}

func (stringField *StringFieldAccessor) RowCount() int {
	return len(stringField.vals)
}

func (stringField *StringFieldAccessor) ValAt
```

### Core Architecture Module: `internal/cdc/util/util.go`
```
package util

import (
	"github.com/milvus-io/milvus/pkg/v3/proto/streamingpb"
	"github.com/milvus-io/milvus/pkg/v3/streaming/util/message"
	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
	"github.com/milvus-io/milvus/pkg/v3/util/replicateutil"
)

// IsStaleTopologyChange reports whether an AlterReplicateConfig message predates
// the replication task it is being evaluated against.
//
// A replicator does not necessarily start reading at the live position: it
// resumes from the checkpoint reported by the target cluster, which after a
// `restore secondary` is the position the backup was taken at. Replaying from
// there walks over every topology change made since — including ones that
// removed this very edge before it was re-created — and those describe a past
// state, not an instruction for the task replaying them.
//
// The initialized checkpoint carries the time tick of the AlterReplicateConfig
// that created the task, so anything at or before it predates the task itself.
// A zero value means the field is absent (task written by an older version), in
// which case no ordering is enforced and the previous behavior is kept.
func IsStaleTopologyChange(msg message.ImmutableMessage, replicateInfo *streamingpb.ReplicatePChannelMeta) bool {
	initTimeTick := replicateInfo.GetInitializedCheckpoint().GetTimeTick()
	return initTimeTick != 0 && msg.TimeTick() <= initTimeTick
}

// IsReplicationRemovedByAlterReplicateConfigMessage reports whether the given
// AlterReplicateConfig message removes the replication task described by
// replicateInfo, i.e. whether its topology still carries the task's
// `current -> target` edge. A message that predates the task is not an
// instruction for it and never removes it.
func IsReplicationRemovedByAlterReplicateConfigMessage(msg message.ImmutableMessage, replicateInfo *streamingpb.ReplicatePChannelMeta) (replicationRemoved bool) {
	prcMsg := message.MustAsImmutableAlterReplicateConfigMessageV2(msg)
	header := prcMsg.Header()

	// Check ignore field - if true, this message should be ignored
	// This is used for incomplete switchover messages that should be ignored after force promote
	if header.Ignore {
		return false
	}

	if IsStaleTopologyChange(msg, replicateInfo) {
		return false
	}

	replicateConfig := header.ReplicateConfiguration
	currentClusterID := paramtable.Get().CommonCfg.ClusterPrefix.GetValue()
	currentCluster := replicateutil.MustNewConfigHelper(currentClusterID, replicateConfig).GetCurrentCluster()
	_, err := currentCluster.GetTargetChannel(replicateInfo.GetSourceChannelName(),
		replicateInfo.GetTargetCluster().GetClusterId())
	if err != nil {
		// Cannot find the target channel, it means that the `current->target` topology edge is removed,
		// it means that the replication is removed.
		return true
	}
	return false
}

```

### Core Architecture Module: `internal/core/benchmark/BitSlicedIndexBenchmark.cpp`
```
// Licensed to the LF AI & Data foundation under one
// or more contributor license agreements. See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership. The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License. You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

// Standalone component benchmark for the Int32 bit-sliced index kernel
// (issue #53831). Reports build time, index size and query latency, and
// compares each query with the path Milvus uses for an unindexed int32 field,
// ANDed with the validity bitmap:
// - comparisons and ranges: a SIMD scan of the raw column
//   (TargetBitmap::inplace_compare_val / inplace_within_range_val, as in
//   UnaryExpr / BinaryRangeExpr);
// - IN / NOT IN: the dispatch of TermExpr::ExecVisitorImplForData, which runs
//   the SIMD batch filter (exec::simdFilterChunk, as SimdBatchElement) for
//   lists of at most simdLaneCount<int32_t>() * 8 keys and a per-row
//   ankerl::unordered_dense set probe (as SetElement) for longer lists. The
//   limit depends on the CPU, so the CSV says which one ran.
// Every query result is checked against that baseline before it is timed; a
// mismatch aborts the run. Index and scan are timed in interleaved trials,
// median of 7 each.
//
// Usage: bit_sliced_index_benchmark [--rows=N] [--quick]
//   default rows: 1048576 and 8388608; --quick: 65536 only.
// Output: CSV on stdout, one row per (dataset, query).

#include <algorithm>
#include <chrono>
#include <cstddef>
#include <cstdint>
#include <cstdlib>
#include <cstring>
#include <functional>
#include <iostream>
#include <limits>
#include <memory>
#include <random>
#include <span>
#include <string>
#include <utility>
#include <vector>

#include "ankerl/unordered_dense.h"
#include "common/Types.h"
#include "common/ValidityView.h"
#include "exec/expression/SimdFilter.h"
#include "index/contracts/build/ScalarBuildInput.h"
#include "index/scalar/bsi/BitSlicedIndex.h"

namespace {

using milvus::TargetBitmap;
using milvus::index::BitSlicedIndexInt32;
using milvus::index::CompareOp;
using milvus::index::ScalarBuildBatch;
using milvus::index::ScalarBuildInput;
using Clock = std::chrono::steady_clock;

volatile size_t sink = 0;

// Mean time per call over one trial of at least 30 ms.
template <typename F>
double
TrialMicros(F& fn) {
    const auto start = Clock::now();
    size_t calls = 0;
    double elapsed_us = 0;
    do {
        sink = sink + fn().size();
        ++calls;
        elapsed_us =
            std::chrono::duration<double, std::micro>(Clock::now() - start)
                .count();
    } while (elapsed_us < 30000);
    return elapsed_us / static_cast<double>(calls);
}

// Times the index and the scan for one query with interleaved trials
// (index, scan, index, scan, ...), so a transient slowdown of the machine
// lands on both sides rather than on one, and returns the median of 7 trials
// per side. Each side is warmed up with one call first.
template <typename A, typename B>
std::pair<double, double>
InterleavedMedianMicros(A index_fn, B scan_fn) {
    sink = sink + index_fn().size() + scan_fn().size();
    std::vector<double> index_us, scan_us;
    for (int t = 0; t < 7; ++t) {
        index_us.push_back(TrialMicros(index_fn));
        scan_us.push_back(TrialMicros(scan_fn));
    }
    std::sort(index_us.begin(), index_us.end());
    std::sort(scan_us.begin(), scan_us.end());
    return {index_us[index_us.size() / 2], scan_us[scan_us.size() / 2]};
}

struct Dataset {
    std::string name;
    std::vector<int32_t> values;
    std::unique_ptr<bool[]> valid;
    size_t rows = 0;
    double null_rate = 0;
};

Dataset
MakeDataset(const std::string& shape,
            size_t rows,
            double null_rate,
            uint64_t seed) {
    Dataset d;
    d.name = shape;
    d.rows = rows;
    d.null_rate = null_rate;
    d.values.resize(rows);
    d.valid = std::make_unique<bool[]>(rows);
    std::mt19937_64 rng(seed);
    std::bernoulli_distribution is_null(null_rate);
    for (size_t i = 0; i < rows; ++i) {
        if (shape == "narrow") {
            // 1000 distinct values -> 10 slices.
            d.values[i] = static_cast<int32_t>(rng() % 1000);
        } else {
            // Full int32 range -> 32 slices.
            d.values[i] = static_cast<int32_t>(static_cast<uint32_t>(rng()));
        }
        d.valid[i] = !is_null(rng);
    }
    return d;
}

TargetBitmap
ValidBitmap(const Dataset& d) {
    TargetBitmap valid(d.rows, false);
    for (size_t i = 0; i < d.rows; ++i) {
        if (d.valid[i]) {
            valid.set(i);
        }
    }
    return valid;
}

// Baselines: the unindexed raw-column paths.
TargetBitmap
ScanCompare(const Dataset& d,
            const TargetBitmap& valid,
            int32_t c,
            milvus::bitset::CompareOpType op) {
    TargetBitmap res(d.rows, false);
    res.inplace_compare_val(d.values.data(), d.rows, c, op);
    res &= valid;
    return res;
}

TargetBitmap
ScanRange(const Dataset& d, const TargetBitmap& valid, int32_t lo, int32_t hi) {
    TargetBitmap res(d.rows, false);
    res.inplace_within_range_val(
        lo, hi, d.values.data(), d.rows, milvus::bitset::RangeType::IncInc);
    res &= valid;
    return res;
}

// IN baseline. TermExpr::ExecVisitorImplForData evaluates a numeric IN list
// with the SIMD batch filter (SimdBatchElement) when it has at most
// simdLaneCount<T>() * 8 keys, and with a per-row hash set probe (SetElement,
// load factor 0.5) otherwise. Milvus sorts and deduplicates the keys and
// builds the set once per plan, so that preparation happens in the
// constructor, outside the timed call.
class InBaseline {
 public:
    explicit InBaseline(std::vector<int32_t> keys) : keys_(std::move(keys)) {
        std::sort(keys_.begin(), keys_.end());
        keys_.erase(std::unique(keys_.begin(), keys_.end()), keys_.end());
        if (!UsesSimd()) {
            set_.max_load_factor(0.5f);
            set_.insert(keys_.begin(), keys_.end());
        }
    }

    static size_t
    SimdKeyLimit() {
        return static_cast<size_t>(milvus::exec::simdLaneCount<int32_t>()) * 8;
    }

    bool
    UsesSimd() const {
        return keys_.size() <= SimdKeyLimit();
    }

    const char*
    Name() const {
        return UsesSimd() ? "simd" : "hash";
    }

    // Sorted and unique, as the Go rewriter hands them to TermExpr.
    const std::vector<int32_t>&
    Keys() const {
        return keys_;
    }

    // Valid rows whose value is in the key list, or not in it when `negate`.
    TargetBitmap
    Run(const Dataset& d, const TargetBitmap& valid, bool negate) const {
        TargetBitmap res(d.rows, false);
        if (UsesSimd()) {
            // ORs the matching rows into a byte-aligned bitmap; a fresh
            // TargetBitmap starts on a word boundary.
            milvus::exec::simdFilterChunk<int32_t>(
                d.values.data(),
                static_cast<int>(d.rows),
                reinterpret_cast<uint8_t*>(res.data()),
                keys_.data(),
                static_cast<int>(keys_.size()));
        } else {
            for (size_t i = 0; i < d.rows; ++i) {
                res[i] = set_.contains(d.values[i]);
            }
        }
        if (negate) {
            res.flip();
        }
        res &= valid;
        return res;
    }

 private:
    std::vector<int32_t> keys_;
    ankerl::unordered_dense::set<int32_t> set_;
};

void
Verify(const std::string& what, TargetBitmap a, TargetBitmap b) {
    if (a.size() != b.size() || !(a == b)) {
        std::cerr << "MISMATCH between index and scan for " << what << '\n';
        std::exit(1);
    }
}

void
RunDataset(const Dataset& d) {
    const ScalarBuildBatch<int32_t> batch{
        std::span<const int32_t>(d.values),
        d.null_rate > 0 ? milvus::ValidityView::FromExpanded(d.valid.get())
                        : milvus::ValidityView{}};
    const ScalarBuildInput<int32_t> input{
        std::span<const ScalarBuildBatch<int32_t>>(&batch, 1)};

    // Build time: median of 5 builds.
    std::vector<double> build_ms;
    for (int t = 0; t < 5; ++t) {
        const auto start = Clock::now();
        BitSlicedIndexInt32 tmp(input);
        build_ms.push_back(
            std::chrono::duration<double, std::milli>(Clock::now() - start)
                .count());
        sink = sink + tmp.Count();
    }
    std::sort(build_ms.begin(), build_ms.end());
    const BitSlicedIndexInt32 index(input);
    const auto valid = ValidBitmap(d);

    // Query constants from percentiles of the valid values.
    std::vector<int32_t> sorted;
    for (size_t i = 0; i < d.rows; ++i) {
        if (d.valid[i]) {
            sorted.push_back(d.values[i]);
        }
    }
    std::sort(sorted.begin(), sorted.end());
    if (sorted.empty()) {
        std::cerr << "skipping dataset " << d.name << " with " << d.rows
                  << " rows: no valid values\n";
        return;
    }
    const auto pct = [&](double p) {
        return sorted[std::min(sorted.size() - 1,
                               static_cast<size_t>(p * sorted.size()))];
    };
    // n keys spread evenly over the value distribution (scattered runs).
    const auto spread_keys = [&](int n) {
        std::vector<int32_t> keys;
        for (int i = 0; i < n; ++i) {
            keys.push_back(pct((i + 0.5) / n));
        }
        return keys;
    };
    const InBaseline in8(spread_keys(8)), in32(spread_keys(32)),
        in128(spread_keys(128)), in512(spread_keys(512));

    struc
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #56566** (2026-12-08): **[Bug]: Whitespace-padded credential names are created successfully but can never authenticate, and squat the canonical name**
  *Symptoms*: ### Is there an existing issue for this?  - [x] I have searched the existing issues  ### Environment  ```markdown - Milvus `3.0-20261110`, image `milvusdb/milvus:latest`, HEAD `daa653b2bb37` - Standalone (single node, embedded etcd/minio), authorization enabled - OS: Linux x86_64; components: proxy (REST v2 credentials), rootcoord ```  ### Current Behavior  Creation returns `code=0` while authentication for the same credentials fails for both spellings with `MilvusException code=2`. The canonical name reports `code 1100`, yet `users/list` shows a `bob179` that cannot log in. The account is permanently unusable and blocks correct provisioning; root login is unaffected.   ### Expected Behavior   Either the create is rejected because the name is not canonical, or the account is stored and hashed under exactly the normalized name used at lookup, so `bob179` and only `bob179` authenticates. A name must not be consumed by an unusable account.      ### Steps To Reproduce  ```markdown 1. Confirm health: `root:Milvus` -> OK (27 collections). Create a padded account:         POST /v2/vectordb/users/create    {"userName":" bob179 ","password":"Bob179!pass"}    -> {"code":0,"data":{}}      2. Create the canonical name:         {"userName":"bob179","password":"Bob179!pass"}    -> code 1100, "user already exists: bob179"      3. Log in with both spellings (and `alice179`, created as `" alice179 "`):         bob179:Bob179!pass      -> FAIL (MilvusException code=2, auth failure)    " bob179 

- **Issue #56552** (2026-12-08): **fix: [3.0] update MarkOfflineSegments test callers after #56260**
  *Symptoms*: issue: #56255  ## Summary  PR [milvus-io/milvus#56380](https://github.com/milvus-io/milvus/pull/56380) changed `distribution.MarkOfflineSegments` from variadic `(segmentIDs ...int64)` to `(nodeID int64, segmentIDs []int64)`. PR [milvus-io/milvus#56260](https://github.com/milvus-io/milvus/pull/56260) merged afterward with two test call sites still using the old `MarkOfflineSegments(2, 4)` signature, breaking compilation of `internal/querynodev2/delegator` tests on `3.0`:  - `internal/querynodev2/delegator/delegator_test.go` (`TestSearchPartialResultQueryScope`): `sd.distribution.MarkOfflineSegments(2, []int64{2, 4})` (both segments `2` and `4` are owned by `NodeID: 2`). - `internal/querynodev2/delegator/distribution_test.go` (`TestPinReadableSegmentsOfflinePartitions`): `dist.MarkOfflineSegments(2, []int64{2, 4})` (both segments `2` and `4` are owned by `NodeID: 2`).  ## Verification  Verified on ARM64 at `77bbefabd` (based on `3.0` at `ca825cbd5`):  - `./bin/golangci-lint run --build-tags dynamic,test --new-from-rev=ca825cbd5 ./internal/querynodev2/delegator`: `0 issues`. - `go test -race -tags "dynamic,test" -gcflags="all=-N -l" -count=1 -v -run "TestPinReadableSegmentsOfflinePartitions|TestSearchPartialResultQueryScope|TestDistribution_MarkOfflineSegments" ./internal/querynodev2/delegator`: all 15 subtests/cases passed (`1.634s`, `0 FAIL`, `0 SKIP`). 
  **Post-Mortem & Fix Analysis**:
  > [APPROVALNOTIFIER] This PR is **NOT APPROVED**  This pull-request has been approved by: To complete the [pull request process](https://git.k8s.io/community/contributors/guide/owners.md#the-code-review-process), please assign **weiliu1031** after the PR has been reviewed. You can assign the PR to them by writing `/assign @weiliu1031` in a comment when ready.  The full list of commands accepted by this bot can be found [here](https://go.k8s.io/bot-commands?repo=milvus-io%2Fmilvus).  <details open> Needs approval from an approver in each of these files:  - **[internal/querynodev2/delegator/OWNERS](https://github.com/milvus-io/milvus/blob/3.0/internal/querynodev2/delegator/OWNERS)**  Approvers can indicate their approval by writing `/approve` in a comment Approvers can cancel approval by writing `/approve cancel` in a comment </details> <!-- META={"approvers":["weiliu1031"]} -->
  > @jamesgao-jpg Please associate the related pr of master to the body of your Pull Request.  (eg. "pr: #<xyz>") 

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

### Incident Patch 1: `89bcca9e` (2026-12-07)
**Commit Message**: fix: wake cgo future waiters through eventfd instead of a cgo callback (#56425)

issue: #56424

### What

Wake goroutines blocked in `futureImpl.blockUntilReady` through an
eventfd watched by the Go netpoller, instead of a C-to-Go callback from
the C++ thread that completes the future.

### Why

The callback (`//export unlockMutex`) borrows a P for the C++ thread,
readies the waiter into that P's `runnext`, and returns to C with the P
still attached in syscall state. If no P is idle, `wakep()` starts no
spinning M and the waiter sits there until sysmon retakes the P, which
takes 10–20ms on a quiet process. On a GOMAXPROCS=3 QueryNode this makes
search slower at 8 QPS than at 100 QPS. Details and a standalone
reproduction are in #56424.

### How

- `future_notifier.c`: the C++ thread pushes a token into a
mutex-protected C queue and writes an eventfd (a non-blocking pipe on
non-Linux) only when the queue goes from empty to non-empty. It never
enters the Go runtime.
- `future_notifier.go`: one dispatcher goroutine reads the fd via
`os.File` (netpoller; startup checks the fd is pollable and falls back
to the callback otherwise), drains the queue in batches, and closes each
waiter's ch

**File**: `internal/util/cgo/future_notifier.c` (added, +296/-0)
```diff
@@ -0,0 +1,296 @@
+// Licensed to the LF AI & Data foundation under one
+// or more contributor license agreements. See the NOTICE file
+// distributed with this work for additional information
+// regarding copyright ownership. The ASF licenses this file
+// to you under the Apache License, Version 2.0 (the
+// "License"); you may not use this file except in compliance
+// with the License. You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+#include "future_notifier.h"
+
+#include <errno.h>
+#include <fcntl.h>
+#include <limits.h>
+#include <pthread.h>
+#include <stdlib.h>
+#include <string.h>
+#include <time.h>
+#include <unistd.h>
+
+#ifdef __linux__
+#include <sys/eventfd.h>
+#endif
+
+// Exported from future_notifier.go. Wakes one waiter directly from the calling
+// thread; used only when the queue cannot grow.
+extern void
+milvusFutureNotifierWakeDirect(uintptr_t token);
+
+#define NOTIFIER_INITIAL_CAP 1024
+
+typedef struct {
+    uintptr_t token;
+    int64_t enqueue_ns;
+} notifier_entry;
+
+// The queue is a ring buffer with a power-of-two capacity, so draining never
+// moves the remaining entries.
+static pthread_mutex_t notifier_mu = PTHREAD_MUTEX_INITIALIZER;
+static notifier_entry* notifier_queue = NULL;
+static int notifier_head = 0;
+static int notifier_len = 0;
+static int notifier_cap = 0;
+// signaled is set once the fd has been signaled for the current non-empty
+// queue, so producers write the fd at most once until the consumer drains the
+// queue empty again.
+static int notifier_signaled = 0;
+static int notifier_read_fd = -1;
+static int notifier_write_fd = -1;
+static int notifier_fail_alloc_for_test = 0;
+
+#ifndef __linux__
+static int
+set_nonblock_cloexec(int fd) {
+    int flags = fcntl(fd, F_GETFL);
+    if (flags < 0 || fcntl(fd, F_SETFL, flags | O_NONBLOCK) < 0) {
+        return -1;
+    }
+    return fcntl(fd, F_SETFD, FD_CLOEXEC);
+}
+#endif
+
+static int
+open_fds(void) {
+#ifdef __linux__
+    int fd = eventfd(0, EFD_NONBLOCK | EFD_CLOEXEC);
+    if (fd < 0) {
+        return -1;
+    }
+    notifier_read_fd = fd;
+    notifier_write_fd = fd;
+#else
+    int fds[2];
+    if (pipe(fds) < 0) {
+        return -1;
+    }
+    if (set_nonblock_cloexec(fds[0]) < 0 || set_nonblock_cloexec(fds[1]) < 0) {
+        int saved = errno;
+        close(fds[0]);
+        close(fds[1]);
+        errno = saved;
+        return -1;
+    }
+    notifier_read_fd = fds[0];
+    notifier_write_fd = fds[1];
+#endif
+    return 0;
+}
+
+int
+milvus_future_notifier_init(void) {
+    // Allocate up front so steady-state completions never allocate.
+    notifier_entry* q = malloc(sizeof(notifier_entry) * NOTIFIER_INITIAL_CAP);
+    if (q == NULL) {
+        errno = ENOMEM;
+        return -1;
+    }
+    if (open_fds() < 0) {
+        int saved = errno;
+        free(q);
+        errno = saved;
+        return -1;
+    }
+    pthread_mutex_lock(&notifier_mu);
+    notifier_queue = q;
+    notifier_cap = NOTIFIER_INITIAL_CAP;
+    notifier_head = 0;
+    notifier_len = 0;
+    notifier_signaled = 0;
+    pthread_mutex_unlock(&notifier_mu);
+    return notifier_read_fd;
+}
+
+void
+milvus_future_notifier_close_write_end(void) {
+    // The read end is owned and closed by the Go os.File. On Linux both ends
+    // are the same eventfd, so there is nothing more to close.
+    pthread_mutex_lock(&notifier_mu);
+    if (notifier_write_fd >= 0 && notifier_write_fd != notifier_read_fd) {
+        close(notifier_write_fd);
+    }
+    notifier_read_fd = -1;
+    notifier_write_fd = -1;
+    free(notifier_queue);
+    notifier_queue = NULL;
+    notifier_cap = 0;
+    notifier_head = 0;
+    notifier_len = 0;
+    pthread_mutex_unlock(&notifier_mu);
+}
+
+static void
+notifier_signal(void) {
+#ifdef __linux__
+    uint64_t one = 1;
+    while (write(notifier_write_fd, &one, sizeof(one)) < 0 && errno == EINTR) {
+    }
+#else
+    char one = 1;
+    // EAGAIN means the pipe already holds unread bytes, so the reader will
+    // wake up anyway.
+    while (write(notifier_write_fd, &one, 1) < 0 && errno == EINTR) {
+    }
+#endif
+}
+
+static int64_t
+monotonic_ns(void) {
+    struct timespec ts;
+    clock_gettime(CLOCK_MONOTONIC, &ts);
+    return (int64_t)ts.tv_sec * 1000000000LL + ts.tv_nsec;
+}
+
+// grow_locked doubles the ring buffer. It returns 0 if the memory cannot be
+// allocated, leaving the queue unchanged.
+static int
+grow_locked(void) {
+    if (notifier_fail_alloc_for_test || notifier_cap == 0 ||
+        notifier_cap > INT_MAX / 2) {
+        return 0;
+    }
+    int new_cap = notifier_cap * 2;
+    notifier_entry
```

**File**: `internal/util/cgo/future_notifier.go` (added, +137/-0)
```diff
@@ -0,0 +1,137 @@
+package cgo
+
+/*
+#cgo pkg-config: milvus_core
+
+#include "future_notifier.h"
+*/
+import "C"
+
+import (
+	"context"
+	"os"
+	"runtime/cgo"
+	"sync/atomic"
+	"time"
+
+	"github.com/prometheus/client_golang/prometheus"
+
+	"github.com/milvus-io/milvus/pkg/v3/metrics"
+	"github.com/milvus-io/milvus/pkg/v3/mlog"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+)
+
+// The future ready notifier replaces the C-to-Go `unlockMutex` callback that
+// wakes goroutines blocked in blockUntilReady.
+//
+// With the callback, the C++ thread enters Go, borrows a P, readies the waiting
+// goroutine into that P's runnext slot and returns to C. The P then stays
+// attached to the C++ thread in syscall state with the woken goroutine still
+// on it. When no other P is idle, wakep starts no spinning M, so the goroutine
+// waits until sysmon retakes the P. On a quiet node sysmon sleeps 10ms between
+// checks and needs two checks, so the wake-up costs 10-20ms.
+//
+// With the notifier, the C++ thread only pushes a token into a C queue and
+// signals an fd. A dispatcher goroutine waits on the fd through the netpoller,
+// which wakes it like any network read, and wakes the waiters from ordinary Go
+// context.
+
+const notifierDrainBatch = 1024
+
+// notifierReady is set once the dispatcher is running.
+var notifierReady atomic.Bool
+
+// initFutureReadyNotifier starts the dispatcher. On failure the futures keep
+// using the callback path.
+func initFutureReadyNotifier(nodeID string) {
+	f, err := openNotifierFile()
+	if err != nil {
+		mlog.Warn(context.TODO(), "cgo future ready notifier unavailable, fall back to callback", mlog.Err(err))
+		return
+	}
+	go dispatchReadyNotifications(f, metrics.CGOFutureNotifyLatency.WithLabelValues(nodeID))
+	notifierReady.Store(true)
+	mlog.Info(context.TODO(), "cgo future ready notifier started")
+}
+
+func openNotifierFile() (*os.File, error) {
+	fd, err := C.milvus_future_notifier_init()
+	if fd < 0 {
+		if err == nil {
+			return nil, merr.WrapErrServiceInternalMsg("create notifier fd failed")
+		}
+		return nil, merr.Wrap(err, "create notifier fd")
+	}
+	f := os.NewFile(uintptr(fd), "cgo-future-ready-notifier")
+	// The fd must be served by the netpoller. A blocking read would park the
+	// dispatcher in a syscall and bring back the stranded-P problem.
+	if err := f.SetReadDeadline(time.Time{}); err != nil {
+		f.Close()
+		C.milvus_future_notifier_close_write_end()
+		return nil, merr.Wrap(err, "notifier fd is not pollable")
+	}
+	return f, nil
+}
+
+func dispatchReadyNotifications(f *os.File, latency prometheus.Observer) {
+	buf := make([]byte, 64)
+	tokens := make([]C.uintptr_t, notifierDrainBatch)
+	enqueueNs := make([]C.int64_t, notifierDrainBatch)
+	var nowNs C.int64_t
+	for {
+		if _, err := f.Read(buf); err != nil {
+			// Waiters can only be woken from here, so carrying on would hang
+			// every future forever.
+			mlog.Fatal(context.TODO(), "cgo future ready notifier read failed", mlog.Err(err))
+		}
+		for {
+			n := int(C.milvus_future_notifier_drain(&tokens[0], &enqueueNs[0], C.int(len(tokens)), &nowNs))
+			for i := 0; i < n; i++ {
+				wakeReadyWaiter(cgo.Handle(tokens[i]))
+				latency.Observe(float64(nowNs-enqueueNs[i]) / 1e9)
+			}
+			if n < len(tokens) {
+				break
+			}
+		}
+	}
+}
+
+// milvusFutureNotifierWakeDirect wakes one waiter from the C thread that
+// completed its future. The notifier only uses it when the C queue cannot grow
+// for lack of memory, trading the stranded-P latency for not crashing.
+//
+//export milvusFutureNotifierWakeDirect
+func milvusFutureNotifierWakeDirect(token C.uintptr_t) {
+	wakeReadyWaiter(cgo.Handle(token))
+}
+
+func wakeReadyWaiter(h cgo.Handle) {
+	ch := h.Value().(chan struct{})
+	h.Delete()
+	close(ch)
+}
+
+// useFutureReadyNotifier reports whether blockUntilReady should wait through
+// the notifier instead of the callback.
+func useFutureReadyNotifier() bool {
+	return notifierReady.Load() &&
+		paramtable.Get().CommonCfg.CGOFutureReadyNotifierEnabled.GetAsBool()
+}
+
+// registerReadyNotify registers a notifier waiter on the C future and returns
+// a function that blocks until the dispatcher wakes it.
+//
+// It calls C directly instead of through the cgo caller limiter: the call
+// only takes a C++ mutex and appends a callback, and it runs under the future
+// state lock, which must not be held while queuing for the limiter.
+func (f *futureImpl) registerReadyNotify() func() {
+	ch := make(chan struct{})
+	h := cgo.NewHandle(ch)
+	if C.milvus_future_register_ready_notify(f.future, C.uintptr_t(h)) != 0 {
+		h.Delete()
+		return func() {}
+	}
+	return func() { <-ch }
+}
```

**File**: `internal/util/cgo/future_notifier.h` (added, +67/-0)
```diff
@@ -0,0 +1,67 @@
+// Licensed to the LF AI & Data foundation under one
+// or more contributor license agreements. See the NOTICE file
+// distributed with this work for additional information
+// regarding copyright ownership. The ASF licenses this file
+// to you under the Apache License, Version 2.0 (the
+// "License"); you may not use this file except in compliance
+// with the License. You may obtain a copy of the License at
+//
+//     http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+#pragma once
+
+#include <stdint.h>
+
+#include "futures/future_c.h"
+
+// The future ready notifier delivers cgo future completions to Go without
+// calling back into the Go runtime from a C++ thread.
+//
+// A C++ thread that completes a future pushes the waiter's token into a
+// process-wide queue and signals an eventfd (a non-blocking pipe on non-Linux
+// platforms). A single Go goroutine waits on that fd through the Go netpoller,
+// drains the queue and wakes the waiters from ordinary Go context.
+
+// milvus_future_notifier_init allocates the queue, creates the notifier fd and
+// returns its read end, or -1 with errno set on failure. It must be called
+// once.
+int
+milvus_future_notifier_init(void);
+
+// milvus_future_notifier_close_write_end releases the write end and the queue
+// after the caller has closed the read end returned by
+// milvus_future_notifier_init. Only used when the notifier is abandoned at
+// startup.
+void
+milvus_future_notifier_close_write_end(void);
+
+// milvus_future_notifier_drain moves up to cap queued tokens into tokens, with
+// the CLOCK_MONOTONIC time each was queued into enqueue_ns, and returns how
+// many were moved. now_ns receives the CLOCK_MONOTONIC time of the drain.
+int
+milvus_future_notifier_drain(uintptr_t* tokens,
+                             int64_t* enqueue_ns,
+                             int cap,
+                             int64_t* now_ns);
+
+// milvus_future_register_ready_notify registers token to be pushed into the
+// notifier queue once the future is ready. It returns 1 without registering if
+// the future is already ready, 0 otherwise.
+int
+milvus_future_register_ready_notify(CFuture* future, uintptr_t token);
+
+// Test hooks.
+void
+milvus_future_notifier_push_batch_for_test(const uintptr_t* tokens, int n);
+
+void
+milvus_future_notifier_set_fail_alloc_for_test(int fail);
+
+int
+milvus_future_notifier_cap_for_test(void);
```

**File**: `internal/util/cgo/future_notifier_test.go` (added, +251/-0)
```diff
@@ -0,0 +1,251 @@
+package cgo
+
+import (
+	"context"
+	"runtime/cgo"
+	"sync"
+	"testing"
+	"time"
+
+	"github.com/cockroachdb/errors"
+	"github.com/prometheus/client_golang/prometheus"
+	dto "github.com/prometheus/client_model/go"
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+
+	"github.com/milvus-io/milvus/pkg/v3/metrics"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+)
+
+func setFutureReadyNotifier(t *testing.T, enabled bool) {
+	key := paramtable.Get().CommonCfg.CGOFutureReadyNotifierEnabled.Key
+	if enabled {
+		paramtable.Get().Save(key, "true")
+	} else {
+		paramtable.Get().Save(key, "false")
+	}
+	t.Cleanup(func() { paramtable.Get().Reset(key) })
+}
+
+func notifyLatencySamples(t *testing.T) uint64 {
+	h := metrics.CGOFutureNotifyLatency.WithLabelValues(paramtable.GetStringNodeID()).(prometheus.Histogram)
+	m := &dto.Metric{}
+	require.NoError(t, h.Write(m))
+	return m.GetHistogram().GetSampleCount()
+}
+
+func TestFutureReadyNotifierLatencyMetric(t *testing.T) {
+	setFutureReadyNotifier(t, true)
+	before := notifyLatencySamples(t)
+	// Long enough that the waiter registers before the future completes, so
+	// the completion goes through the queue rather than the already-ready
+	// fast path.
+	future := createFutureWithTestCase(context.Background(), testCase{
+		interval: 50 * time.Millisecond,
+		loopCnt:  4,
+		caseNo:   100,
+	})
+	result, err := future.BlockAndLeakyGet()
+	require.NoError(t, err)
+	freeCInt(result)
+	future.Release()
+	// The dispatcher wakes the waiter before it records the sample.
+	require.Eventually(t, func() bool {
+		return notifyLatencySamples(t) > before
+	}, 5*time.Second, 5*time.Millisecond)
+}
+
+func newNotifierWaiters(n int) ([]cgo.Handle, []chan struct{}) {
+	handles := make([]cgo.Handle, n)
+	chs := make([]chan struct{}, n)
+	for i := range handles {
+		chs[i] = make(chan struct{})
+		handles[i] = cgo.NewHandle(chs[i])
+	}
+	return handles, chs
+}
+
+func waitAllClosed(t *testing.T, chs []chan struct{}) {
+	deadline := time.After(30 * time.Second)
+	for i, ch := range chs {
+		select {
+		case <-ch:
+		case <-deadline:
+			t.Fatalf("waiter %d of %d was not woken", i, len(chs))
+		}
+	}
+}
+
+// TestFutureReadyNotifierBacklog queues more than two drain batches at once,
+// several times, which grows the ring buffer and makes later batches wrap
+// around its end.
+func TestFutureReadyNotifierBacklog(t *testing.T) {
+	require.True(t, notifierReady.Load())
+	for round := 0; round < 4; round++ {
+		n := 2*notifierDrainBatch + 500 + round*333
+		handles, chs := newNotifierWaiters(n)
+		pushNotifierHandlesForTest(handles)
+		waitAllClosed(t, chs)
+	}
+	assert.GreaterOrEqual(t, notifierCapForTest(), 4*notifierDrainBatch)
+}
+
+// TestFutureReadyNotifierGrowFailure checks that when the queue cannot grow,
+// the overflow is woken directly instead of being lost or crashing.
+func TestFutureReadyNotifierGrowFailure(t *testing.T) {
+	require.True(t, notifierReady.Load())
+	setNotifierFailAllocForTest(true)
+	t.Cleanup(func() { setNotifierFailAllocForTest(false) })
+
+	capBefore := notifierCapForTest()
+	handles, chs := newNotifierWaiters(capBefore + 100)
+	pushNotifierHandlesForTest(handles)
+	waitAllClosed(t, chs)
+	assert.Equal(t, capBefore, notifierCapForTest())
+
+	// The notifier keeps working through the queue afterwards.
+	setNotifierFailAllocForTest(false)
+	handles, chs = newNotifierWaiters(10)
+	pushNotifierHandlesForTest(handles)
+	waitAllClosed(t, chs)
+}
+
+func TestFutureReadyNotifierStarted(t *testing.T) {
+	require.True(t, notifierReady.Load(), "notifier should start on linux and darwin")
+	assert.True(t, useFutureReadyNotifier())
+
+	setFutureReadyNotifier(t, false)
+	assert.False(t, useFutureReadyNotifier())
+}
+
+// TestFutureReadyNotifierBothPaths runs the same lifecycle cases through the
+// notifier and through the legacy callback.
+func TestFutureReadyNotifierBothPaths(t *testing.T) {
+	for _, enabled := range []bool{true, false} {
+		name := "callback"
+		if enabled {
+			name = "notifier"
+		}
+		t.Run(name, func(t *testing.T) {
+			setFutureReadyNotifier(t, enabled)
+			assert.Equal(t, enabled, useFutureReadyNotifier())
+
+			// success
+			future := createFutureWithTestCase(context.Background(), testCase{
+				interval: 10 * time.Millisecond,
+				loopCnt:  3,
+				caseNo:   100,
+			})
+			result, err := future.BlockAndLeakyGet()
+			require.NoError(t, err)
+			assert.Equal(t, 100, getCInt(result))
+			freeCInt(result)
+			future.Release()
+
+			// error
+			future = createFutureWithTestCase(context.Background(), testCase{
+				interval: 10 * time.Millisecond,
+				loopCnt:  3,
+				caseNo:   caseNoThrowSegcoreException,
+			})
+			result, err = future.BlockAndLeakyGet()
+			assert.Error(t, err)
+			assert.Nil(t, result)
+			future.Release()
+
+			// cancel by timeout
+			ctx, cancel := context.WithTimeout(context.Background(), 30*time.Millisecond)
+		
```

**File**: `internal/util/cgo/future_notifier_test_case.go` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+package cgo
+
+/*
+#cgo pkg-config: milvus_core
+
+#include "future_notifier.h"
+*/
+import "C"
+
+import "runtime/cgo"
+
+// pushNotifierHandlesForTest queues all handles under one lock acquisition, so
+// the dispatcher sees them as a single backlog.
+func pushNotifierHandlesForTest(handles []cgo.Handle) {
+	tokens := make([]C.uintptr_t, len(handles))
+	for i, h := range handles {
+		tokens[i] = C.uintptr_t(h)
+	}
+	C.milvus_future_notifier_push_batch_for_test(&tokens[0], C.int(len(tokens)))
+}
+
+func setNotifierFailAllocForTest(fail bool) {
+	v := 0
+	if fail {
+		v = 1
+	}
+	C.milvus_future_notifier_set_fail_alloc_for_test(C.int(v))
+}
+
+func notifierCapForTest() int {
+	return int(C.milvus_future_notifier_cap_for_test())
+}
```

**File**: `internal/util/cgo/futures.go` (modified, +21/-8)
```diff
@@ -185,20 +185,33 @@ func (f *futureImpl) cancel(err error) {
 
 // blockUntilReady block until the future is ready or canceled.
 func (f *futureImpl) blockUntilReady() {
-	if !f.state.CheckUnready() {
+	var wait func()
+	// Register under the state lock: once another caller sees the future
+	// ready, it may Release it, and registering on a destroyed C future is a
+	// use-after-free. The registration is a short non-blocking C call, so the
+	// lock (also taken by the future manager to cancel) is held only briefly.
+	if !f.state.RunIfUnready(func() { wait = f.registerReadyWaiter() }) {
 		// only unready future should be block until ready.
 		return
 	}
-
-	mu := &sync.Mutex{}
-	mu.Lock()
-	getCGOCaller().call("future_go_register_ready_callback", func() {
-		C.future_go_register_ready_callback(f.future, (*C.CLockedGoMutex)(unsafe.Pointer(mu)))
-	})
-	mu.Lock()
+	wait()
 
 	// mark the future as ready at go side to avoid more cgo calls.
 	f.state.IntoReady()
 	// notify the future manager that the future is ready.
 	f.ctxCancel()
 }
+
+// registerReadyWaiter registers a waiter on the C future and returns a
+// function that blocks until the future is ready.
+func (f *futureImpl) registerReadyWaiter() func() {
+	if useFutureReadyNotifier() {
+		return f.registerReadyNotify()
+	}
+	// Direct call for the same reason as registerReadyNotify: it runs under
+	// the state lock and does not block.
+	mu := &sync.Mutex{}
+	mu.Lock()
+	C.future_go_register_ready_callback(f.future, (*C.CLockedGoMutex)(unsafe.Pointer(mu)))
+	return mu.Lock
+}
```

**File**: `internal/util/cgo/manager_active.go` (modified, +1/-0)
```diff
@@ -31,6 +31,7 @@ func initCGO() {
 		nodeID := paramtable.GetStringNodeID()
 		initCaller(nodeID)
 		initExecutor()
+		initFutureReadyNotifier(nodeID)
 
 		numShards := hardware.GetCPUNum() / coresPerShard
 		if numShards < 1 {
```

**File**: `internal/util/cgo/state.go` (modified, +10/-3)
```diff
@@ -69,12 +69,19 @@ func (s *futureState) LockForRelease() *lockGuard {
 	}
 }
 
-// checkUnready checks if the state is unready.
-func (s *futureState) CheckUnready() bool {
+// RunIfUnready runs fn under the state lock if the future is still unready
+// and reports whether it ran. Holding the lock keeps a concurrent Release from
+// destroying the C future while fn uses it, because Release requires the state
+// to have left unready first.
+func (s *futureState) RunIfUnready(fn func()) bool {
 	s.mu.Lock()
 	defer s.mu.Unlock()
 
-	return s.inner == stateUnready
+	if s.inner != stateUnready {
+		return false
+	}
+	fn()
+	return true
 }
 
 // IntoReady changes the state to ready.
```

---

### Incident Patch 2: `376fa700` (2026-12-07)
**Commit Message**: test: fix nightly SDK expectations, Paimon setup and chaos readiness (#56346)

## Summary

- Cover both duplicate Paimon scan-mode inputs, require the missing
mapping error for the external Struct field, and verify that an STL_SORT
index retains its mmap setting.
- Keep a shared, high-weight coordinate in sparse mmap queries so that
query pruning preserves an indexed term.
- Allow the runner to select its Maven repository when generating Paimon
fixtures. Continue verifying the checksum of each dependency.
- Wait for workload readiness before applying chaos. Stop before fault
injection when readiness times out. During recovery checker cleanup,
close an ORM connection only if initialization opened it.
- Exercise both conflicting multi-analyzer schemas with a BM25 input and
verify mixed sealed/growing PyUDF search with an explicit sealed-only
control.
- Require a successful count and primary-key sample before restoring a
snapshot. Surface capture failures and retain count and primary-key
checks after restore.

## Validation

Ruff 0.15.11 lint and format checks, Python compilation and git diff
checks passed for all 20 changed Python files on the combined branch.
The changes fall outsid

**File**: `tests/python_client/chaos/README.md` (modified, +0/-10)
```diff
@@ -68,16 +68,6 @@ Run multiple test scenario in a category manually(take network partition chaos f
 
    pytest test_chaos.py --host ${Milvus_IP} -v
    ```
-### Automation Scripts
-Run test scenario automatically:
-1. update chaos type and pod in `chaos_test.sh`
-2. run the commands below:
-   ```bash
-   cd /milvus/tests/python_client/chaos
-   # in this step, script will install milvus with replicas_num and run testcase
-   bash chaos_test.sh ${pod} ${chaos_type} ${chaos_task} ${replicas_num}
-   # example: bash chaos_test.sh querynode pod_kill chaos-test 2
-   ```
 ### Nightly 
 still in planning 
 
```

**File**: `tests/python_client/chaos/chaos_test.sh` (removed, +0/-139)
```diff
@@ -1,139 +0,0 @@
-#!/bin/bash
-
-# Set PS4 prompt to display line number, function name and timestamp
-export PS4='+(${BASH_SOURCE}:${LINENO}):${FUNCNAME[0]:+${FUNCNAME[0]}(): }'
-
-set -e  # Exit immediately if a command exits with a non-zero status
-set -x  # Print commands and their arguments as they are executed
-
-# Store the initial directory
-SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
-
-# Function to log important steps
-declare -A colors=(
-    ["INFO"]=$'\033[32m'    # Green
-    ["BOLD"]=$'\033[1m'     # Bold
-    ["TIME"]=$'\033[36m'    # Cyan
-    ["RESET"]=$'\033[0m'    # Reset
-)
-
-log_step() {
-    # Check if stdout is a terminal
-    if [ -t 1 ]; then
-        local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
-        echo -e "${colors[INFO]}${colors[BOLD]}===> STEP [${colors[TIME]}${timestamp}${colors[INFO]}]: $1${colors[RESET]}"
-    else
-        # If not terminal (e.g., redirected to file), don't use colors
-        local timestamp=$(date '+%Y-%m-%d %H:%M:%S')
-        echo "===> STEP [${timestamp}]: $1"
-    fi
-}
-
-# Cleanup function to ensure resources are properly released
-cleanup() {
-    local exit_code=$?
-    log_step "Performing cleanup (exit code: $exit_code)"
-    
-    # Make sure we're in the correct directory for cleanup
-    cd "${SCRIPT_DIR}" || true
-    
-    # Export logs
-    cur_time=$(date +%Y-%m-%d-%H-%M-%S)
-    if [ -f "../../scripts/export_log_k8s.sh" ]; then
-        bash ../../scripts/export_log_k8s.sh ${ns} ${release} k8s_log/${target_component}-${chaos_type}-${cur_time} || true
-    else
-        echo "Warning: export_log_k8s.sh not found in expected location"
-    fi
-    
-    # Uninstall Milvus
-    if [ -f "./scripts/uninstall_milvus.sh" ]; then
-        bash ./scripts/uninstall_milvus.sh ${release} ${ns} || true
-    else
-        echo "Warning: uninstall_milvus.sh not found in expected location"
-    fi
-    
-    exit $exit_code
-}
-
-# Set up trap to catch exits
-trap cleanup EXIT
-
-# Initialize basic variables
-ns="chaos-testing"
-cur_time=$(date +%H-%M-%S)
-target_component=${1:-"standalone"}
-chaos_type=${2:-"pod_kill"}
-node_num=${3:-1}
-
-log_step "Initializing with parameters: target_component=${target_component}, chaos_type=${chaos_type}, node_num=${node_num}"
-
-# Generate release name
-release_name="test"-${target_component}-${chaos_type/_/-}-${cur_time}
-release=${RELEASE_NAME:-"${release_name}"}
-
-# Normalize chaos type format
-chaos_type=${chaos_type/-/_}
-log_step "Configured chaos_type: ${chaos_type}"
-
-# Change to scripts directory
-pushd ./scripts || exit 1
-log_step "Uninstalling existing Milvus instance if any"
-bash uninstall_milvus.sh ${release} ${ns} || true
-
-# Map component names
-declare -A target_component_map=(["querynode"]="queryNode" ["indexnode"]="indexNode" ["datanode"]="dataNode" ["proxy"]="proxy")
-log_step "Installing Milvus"
-
-# Install cluster configuration if not standalone
-if [[ ${target_component} != *"standalone"* ]]; then
-    log_step "Installing cluster configuration"
-    helm repo add milvus https://zilliztech.github.io/milvus-helm/
-    helm repo update milvus
-    helm install --wait --debug --timeout 360s ${release} milvus/milvus \
-         --set ${target_component_map[${target_component}]}.replicas=$node_num \
-         -f ../cluster-values.yaml -n=${ns}
-fi
-
-# Install standalone configuration
-if [[ ${target_component} == *"standalone"* ]]; then
-    log_step "Installing standalone configuration"
-    helm install --wait --debug --timeout 360s ${release} milvus/milvus \
-         -f ../standalone-values.yaml -n=${ns}
-fi
-
-# Wait for all pods to be ready
-log_step "Waiting for pods to be ready"
-kubectl wait --for=condition=Ready pod -l app.kubernetes.io/instance=${release} -n ${ns} --timeout=360s
-kubectl wait --for=condition=Ready pod -l release=${release} -n ${ns} --timeout=360s
-kubectl get pod -o wide -l app.kubernetes.io/instance=${release} -n ${ns}
-popd || exit 1
-
-# Configure service and get LoadBalancer IP
-log_step "Starting chaos testing"
-kubectl patch svc ${release}-milvus -p='{"spec":{"type":"LoadBalancer"}}' -n ${ns}
-loadbalancer_ip=$(kubectl get svc ${release}-milvus -n ${ns} -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
-host=${loadbalancer_ip}
-
-# Run initial e2e tests
-log_step "Running initial e2e tests"
-pytest -s -v ../testcases/test_e2e.py --host "$host" --log-cli-level=INFO --capture=no
-python3 scripts/hello_milvus.py --host "$host"
-
-# Run parallel chaos and request tests
-log_step "Starting parallel chaos and request tests"
-pytest test_chaos_apply.py --milvus_ns ${ns} --chaos_type ${chaos_type} \
-      --target_component ${target_component} --host "$host" \
-      --log-cli-level=INFO --capture=no &
-pytest testcases/test_single_request_operation.py --host "$host" \
-      --request_duration 15m --log-cli-level=INFO --capture=no &
-wait
-
-# Wait for system recovery after chaos tests
-log_step "Waiting for pods to be ready after chaos te
```

**File**: `tests/python_client/chaos/checker.py` (modified, +47/-50)
```diff
@@ -66,14 +66,19 @@ def __call__(cls, *args, **kwargs):
 
 
 class EventRecords(metaclass=Singleton):
-    def __init__(self):
-        self.file_name = f"/tmp/ci_logs/event_records_{uuid.uuid4()}.jsonl"
+    def __init__(self, file_name=None):
+        configured = file_name or os.environ.get("CHAOS_SIGNAL_FILE")
+        self.file_name = configured or f"/tmp/ci_logs/event_records_{uuid.uuid4()}.jsonl"
 
-    def insert(self, event_name, event_status, ts=None):
+    def insert(self, event_name, event_status, ts=None, **extra):
         log.info(f"insert event: {event_name}, {event_status}")
         insert_ts = datetime.fromtimestamp(time.time()).strftime("%Y-%m-%d %H:%M:%S.%f") if ts is None else ts
         data = {"event_name": event_name, "event_status": event_status, "event_ts": insert_ts}
+        data.update(extra)
         with event_lock:
+            parent_dir = os.path.dirname(self.file_name)
+            if parent_dir:
+                os.makedirs(parent_dir, exist_ok=True)
             with open(self.file_name, "a") as f:
                 f.write(json.dumps(data) + "\n")
 
@@ -3904,8 +3909,6 @@ def __init__(self, collection_name=None, schema=None):
         super().__init__(collection_name=collection_name, schema=schema)
         self.snapshot_name = None
         self.restored_collection = None
-        self.snapshot_row_count = 0
-        self.snapshot_sample_pks = []
 
     def _do_insert(self, nb=100):
         """Insert rows into the checker's own collection."""
@@ -3965,36 +3968,33 @@ def _do_dml_operations(self):
         except Exception as e:
             log.warning(f"[SnapshotRestoreChecker] DML operation {op} failed: {e}")
 
-    def _capture_snapshot_state(self):
-        """Capture current collection state after flush."""
-        try:
-            res = self.milvus_client.query(
-                collection_name=self.c_name, filter="", output_fields=["count(*)"], consistency_level="Strong"
-            )
-            self.snapshot_row_count = res[0]["count(*)"] if res else 0
-
-            if self.snapshot_row_count > 0:
-                sample_size = min(50, self.snapshot_row_count)
-                res = self.milvus_client.query(
-                    collection_name=self.c_name,
-                    filter=f"{self.int64_field_name} >= 0",
-                    output_fields=[self.int64_field_name],
-                    limit=sample_size,
-                    consistency_level="Strong",
-                )
-                self.snapshot_sample_pks = [r[self.int64_field_name] for r in res]
-            else:
-                self.snapshot_sample_pks = []
+    def _query_row_count(self, collection_name):
+        res = self.milvus_client.query(
+            collection_name=collection_name, filter="", output_fields=["count(*)"], consistency_level="Strong"
+        )
+        if not res:
+            raise ValueError(f"Count query for {collection_name} returned no result")
+        return res[0]["count(*)"]
 
-            log.info(
-                f"[SnapshotRestoreChecker] Captured snapshot state: row_count={self.snapshot_row_count}, sample_pks={len(self.snapshot_sample_pks)}"
-            )
-        except Exception as e:
-            log.warning(f"Failed to capture snapshot state: {e}")
-            self.snapshot_row_count = 0
-            self.snapshot_sample_pks = []
+    def _capture_snapshot_state(self):
+        """Capture the count and sampled PKs for this restore cycle."""
+        row_count = self._query_row_count(self.c_name)
+        if row_count == 0:
+            return 0, []
+        sample_size = min(50, row_count)
+        res = self.milvus_client.query(
+            collection_name=self.c_name,
+            filter="",
+            output_fields=[self.int64_field_name],
+            limit=sample_size,
+            consistency_level="Strong",
+        )
+        sample_pks = [r[self.int64_field_name] for r in res]
+        if len(sample_pks) != sample_size:
+            raise ValueError(f"Expected {sample_size} sample PKs, got {len(sample_pks)}")
+        return row_count, sample_pks
 
-    def _verify_restored_data(self, restored_name):
+    def _verify_restored_data(self, restored_name, expected_count, sample_pks):
         """Verify data correctness after restore."""
         try:
             self.milvus_client.load_collection(restored_name)
@@ -4003,34 +4003,29 @@ def _verify_restored_data(self, restored_name):
             return False, f"Failed to load restored collection: {e}"
 
         try:
-            res = self.milvus_client.query(
-                collection_name=restored_name, filter="", output_fields=["count(*)"], consistency_level="Strong"
-            )
-            actual_count = res[0]["count(*)"] if res else 0
+            actual_count = self._query_row_count(restored_name)
 
-            log.info(
-                f"[SnapshotRestoreChecker] Verify restored data: expected={self.snapshot_row_count}, actual={actual_count}"
-            )
+        
```

**File**: `tests/python_client/chaos/conftest.py` (modified, +64/-2)
```diff
@@ -1,5 +1,11 @@
+import os
+import sys
+
 import pytest
 
+CHAOS_SIGNAL_FILE_ENV = "CHAOS_SIGNAL_FILE"
+CHAOS_WAIT_SIGNAL_TIMEOUT_ENV = "CHAOS_WAIT_SIGNAL_TIMEOUT"
+
 
 def pytest_addoption(parser):
     parser.addoption("--chaos_type", action="store", default="pod_kill", help="chaos_type")
@@ -10,7 +16,25 @@ def pytest_addoption(parser):
     parser.addoption("--target_number", action="store", default="1", help="target_number")
     parser.addoption("--chaos_duration", action="store", default="7m", help="chaos_duration")
     parser.addoption("--chaos_interval", action="store", default="2m", help="chaos_interval")
-    parser.addoption("--wait_signal", action="store", type=bool, default=True, help="wait_signal")
+    parser.addoption(
+        "--wait_signal",
+        type=str.lower,
+        choices=("true", "false"),
+        default="true",
+        help="Wait for workload readiness before fault injection",
+    )
+    parser.addoption(
+        "--signal_file",
+        action="store",
+        default=None,
+        help="Per-run chaos readiness signal file path (overrides CHAOS_SIGNAL_FILE)",
+    )
+    parser.addoption(
+        "--wait_signal_timeout",
+        action="store",
+        default=None,
+        help="Timeout for workload readiness before fault injection (e.g. '45m', '1h30m', or seconds)",
+    )
     parser.addoption("--enable_import", action="store", type=bool, default=False, help="enable_import")
     parser.addoption(
         "--target_rgs",
@@ -54,6 +78,34 @@ def configure_client_timeouts(request):
         checker.query_timeout = query_timeout
 
 
+@pytest.fixture(scope="session", autouse=True)
+def configure_chaos_signal(request):
+    configured_signal_file = request.config.getoption("--signal_file")
+    if not configured_signal_file:
+        yield
+        return
+
+    previous = os.environ.get(CHAOS_SIGNAL_FILE_ENV)
+    os.environ[CHAOS_SIGNAL_FILE_ENV] = configured_signal_file
+    updated_instances = []
+    for mod_name in ("chaos.checker", "checker"):
+        mod = sys.modules.get(mod_name)
+        if mod is not None and hasattr(mod, "Singleton") and hasattr(mod, "EventRecords"):
+            inst = mod.Singleton.instances.get(mod.EventRecords)
+            if inst is not None:
+                updated_instances.append((inst, inst.file_name))
+                inst.file_name = configured_signal_file
+    try:
+        yield
+    finally:
+        if previous is None:
+            os.environ.pop(CHAOS_SIGNAL_FILE_ENV, None)
+        else:
+            os.environ[CHAOS_SIGNAL_FILE_ENV] = previous
+        for inst, prev_path in updated_instances:
+            inst.file_name = prev_path
+
+
 @pytest.fixture
 def chaos_type(request):
     return request.config.getoption("--chaos_type")
@@ -101,7 +153,17 @@ def chaos_interval(request):
 
 @pytest.fixture
 def wait_signal(request):
-    return request.config.getoption("--wait_signal")
+    return request.config.getoption("--wait_signal") == "true"
+
+
+@pytest.fixture
+def signal_file(request):
+    return request.config.getoption("--signal_file") or os.environ.get(CHAOS_SIGNAL_FILE_ENV)
+
+
+@pytest.fixture
+def wait_signal_timeout(request):
+    return request.config.getoption("--wait_signal_timeout") or os.environ.get(CHAOS_WAIT_SIGNAL_TIMEOUT_ENV)
 
 
 @pytest.fixture
```

**File**: `tests/python_client/chaos/recovery_continuation.py` (modified, +2/-2)
```diff
@@ -142,8 +142,8 @@ def close(self):
         try:
             if hasattr(self, "milvus_client"):
                 self.milvus_client.close()
-            if hasattr(self, "alias"):
-                connections.disconnect(self.alias)
+            if getattr(self, "_legacy_alias", None) is not None:
+                connections.disconnect(self._legacy_alias)
         finally:
             self.journal.close()
 
```

**File**: `tests/python_client/chaos/run.sh` (removed, +0/-18)
```diff
@@ -1,18 +0,0 @@
-
-
-pods=("standalone" "datacoord" "proxy" "pulsar" "querynode" "rootcoord" "etcd")
-for pod in ${pods[*]}
-do
-echo "run pod kill chaos test for pod $pod "
-bash chaos_test.sh $pod pod_kill chaos-test
-done
-
-worker_pods=("datanode" "indexnode" "proxy" "querynode")
-for pod in ${worker_pods[*]}
-do
-echo "run pod kill chaos test for pod $pod with 2 replicas"
-bash chaos_test.sh $worker_pods pod_kill chaos-test 2
-
-echo "run pod failure chaos test for pod $pod with 2 replicas"
-bash chaos_test.sh $worker_pods pod_failure chaos-test 2
-done
\ No newline at end of file
```

**File**: `tests/python_client/chaos/test_chaos_apply.py` (modified, +28/-12)
```diff
@@ -11,7 +11,14 @@
 from common.cus_resource_opts import CustomResourceOperations as CusResource
 from common.milvus_sys import MilvusSys
 from pymilvus import connections
-from utils.util_common import gen_experiment_config, update_key_name, update_key_value, wait_signal_to_apply_chaos
+from utils.util_common import (
+    format_duration_seconds,
+    gen_experiment_config,
+    parse_duration_seconds,
+    update_key_name,
+    update_key_value,
+    wait_signal_to_apply_chaos,
+)
 from utils.util_k8s import (
     get_milvus_deploy_tool,
     get_milvus_instance_name,
@@ -146,17 +153,28 @@ def teardown_method(self):
         sleep(2)
 
     def test_chaos_apply(
-        self, chaos_type, target_component, target_scope, target_number, chaos_duration, chaos_interval, wait_signal
+        self,
+        chaos_type,
+        target_component,
+        target_scope,
+        target_number,
+        chaos_duration,
+        chaos_interval,
+        wait_signal,
+        request_duration,
+        wait_signal_timeout,
+        signal_file,
     ):
         # start the monitor threads to check the milvus ops
         log.info("*********************Chaos Test Start**********************")
+        chaos_duration_seconds = parse_duration_seconds(chaos_duration)
         if wait_signal:
             log.info("need wait signal to start chaos")
-            ready_for_chaos = wait_signal_to_apply_chaos()
-            if not ready_for_chaos:
-                log.info("get the signal to apply chaos timeout")
-            else:
-                log.info("get the signal to apply chaos")
+            wait_signal_to_apply_chaos(
+                timeout=wait_signal_timeout,
+                signal_file=signal_file,
+                request_duration=request_duration,
+            )
         log.info(connections.get_connection_addr("default"))
         release_name = self.release_name
         chaos_config = gen_experiment_config(
@@ -175,10 +193,8 @@ def test_chaos_apply(
         if "m" in chaos_interval:
             schedule = f"00 */{chaos_interval[:-1]} * * * *"
         update_key_value(chaos_config, "schedule", schedule)
-        # update chaos_duration from string to int with unit second
-        chaos_duration = chaos_duration.replace("h", "*3600+").replace("m", "*60+").replace("s", "*1+") + "+0"
-        chaos_duration = eval(chaos_duration)
-        update_key_value(chaos_config, "duration", f"{chaos_duration // 60}m")
+        # preserve seconds precision when setting the Chaos Mesh fault duration
+        update_key_value(chaos_config, "duration", format_duration_seconds(chaos_duration_seconds))
         if self.deploy_by == "milvus-operator":
             update_key_name(chaos_config, "component", "app.kubernetes.io/component")
         chaos_configs = split_container_kill_configs_by_pod_containers(chaos_config, self.milvus_ns)
@@ -210,7 +226,7 @@ def test_chaos_apply(
             assert item["metadata"]["name"] in chaos_list
             res = chaos_res.get(item["metadata"]["name"])
             log.info(f"chaos inject result: {res['kind']}, {res['metadata']['name']}")
-        sleep(chaos_duration)
+        sleep(chaos_duration_seconds)
         # delete chaos
         for item in chaos_configs:
             chaos_res = CusResource(
```

**File**: `tests/python_client/chaos/test_chaos_apply_multi_replicas.py` (modified, +88/-46)
```diff
@@ -1,4 +1,5 @@
 import json
+import math
 import random
 import time
 from datetime import datetime
@@ -10,16 +11,15 @@
 from common.cus_resource_opts import CustomResourceOperations as CusResource
 from common.milvus_sys import MilvusSys
 from pymilvus import connections
-from utils.util_common import wait_signal_to_apply_chaos
+from utils.util_common import format_duration_seconds, parse_duration_seconds, wait_signal_to_apply_chaos
 from utils.util_k8s import get_milvus_deploy_tool, get_milvus_instance_name, wait_pods_ready
 from utils.util_log import test_log as log
 
 
 def parse_duration(duration_str):
     """Parse duration string like '24h', '10m', '30s' to seconds."""
-    s = duration_str.strip()
-    s = s.replace("h", "*3600+").replace("m", "*60+").replace("s", "*1+") + "+0"
-    return eval(s)
+    seconds = parse_duration_seconds(duration_str)
+    return int(seconds) if seconds.is_integer() else seconds
 
 
 # All available chaos actions, keyed by selectable name.
@@ -265,12 +265,9 @@ def teardown_method(self):
                 chaos_res.delete(meta_name, raise_ex=False)
         sleep(2)
 
-    def _apply_single_chaos(self, chaos_config, chaos_duration_seconds):
-        """Apply one chaos CR, wait for duration, delete and wait recovery.
-        Returns event record dict.
-        """
+    def _apply_single_chaos(self, chaos_config, chaos_duration_seconds, deadline=None):
+        """Return the completed injection record, or None if it cannot fit before the deadline."""
         meta_name = chaos_config["metadata"]["name"]
-        self.chaos_configs.append(chaos_config)
 
         log.info(f"applying chaos: {meta_name}")
         log.info(f"chaos spec: {json.dumps(chaos_config['spec'], indent=2)}")
@@ -281,6 +278,10 @@ def _apply_single_chaos(self, chaos_config, chaos_duration_seconds):
             version=constants.CHAOS_VERSION,
             namespace=constants.CHAOS_NAMESPACE,
         )
+        if deadline is not None and time.time() + chaos_duration_seconds > deadline:
+            log.info(f"skipping {meta_name}: insufficient time before the workload deadline")
+            return None
+        self.chaos_configs.append(chaos_config)
         chaos_res.create(chaos_config)
         create_time = datetime.fromtimestamp(time.time()).strftime("%Y-%m-%d %H:%M:%S.%f")
         log.info(f"chaos injected: {meta_name}")
@@ -341,6 +342,8 @@ def _apply_and_wait_chaos(
         components=None,
         template_path=None,
         chaos_pool=None,
+        deadline=None,
+        steps=None,
     ):
         """Apply chaos to one RG with per-component injection, wait and recover.
 
@@ -356,27 +359,29 @@ def _apply_and_wait_chaos(
             components: list of components to inject sequentially (e.g. ['querynode', 'streamingnode'])
             template_path: optional path to external ChaosMesh YAML template
             chaos_pool: list of chaos action dicts to randomly pick from
+            deadline: latest time by which the scheduled fault duration must end
+            steps: optional output list retaining completed injections if a later step raises
 
         Returns:
             Event record dict with per-component details.
         """
         release_name = self.release_name
-        duration_str = (
-            f"{chaos_duration_seconds // 60}m" if chaos_duration_seconds >= 60 else f"{chaos_duration_seconds}s"
-        )
+        duration_str = format_duration_seconds(chaos_duration_seconds)
 
         record = {
             "target_rg": target_rg,
             "chaos_type": chaos_type,
             "mode": mode,
-            "steps": [],
+            "steps": steps if steps is not None else [],
         }
 
         if template_path:
             # Use external template, replace RG with current cycle's target
             log.info(f"using external template: {template_path}, target_rg={target_rg}")
             chaos_config = load_chaos_template(template_path, self.milvus_ns, release_name, target_rg=target_rg)
-            step_record = self._apply_single_chaos(chaos_config, chaos_duration_seconds)
+            step_record = self._apply_single_chaos(chaos_config, chaos_duration_seconds, deadline)
+            if step_record is None:
+                return record
             step_record["source"] = "template"
             step_record["target_rg"] = target_rg
             record["steps"].append(step_record)
@@ -430,7 +435,9 @@ def _apply_and_wait_chaos(
                         duration=duration_str,
                         grace_period=actual_grace_period,
                     )
-                step_record = self._apply_single_chaos(chaos_config, chaos_duration_seconds)
+                step_record = self._apply_single_chaos(chaos_config, chaos_duration_seconds, deadline)
+                if step_record is None:
+                    break
                 step_record["component"] = component or "all"
                 step_record["mode"] = mode
                 step_record["
```

---

### Incident Patch 3: `f9833f58` (2026-12-08)
**Commit Message**: fix: clamp negative durations in querynode segment metrics observer (#56249)

issue: #55849

### Problem
After a backward clock step, a QueryNode or StreamingNode crashes with
`panic: counter cannot decrease in value`, raised from
`promMetricsObserver.ObserveSearchAccess` in
`internal/querynodev2/segments/metricsutil/observer.go`.

### Cause
A segment access record and a cache load/evict record measure two spans
with a `TimeRecorder`: the total duration (`baseRecord.finish`) and the
wait-load cost (`segmentAccessRecord.CacheMissing`). Both are
`time.Now().Sub(earlier)`, so they are negative when the clock steps
backward while the request is in flight. The observer passes them to
`prometheus.Counter.Add`, which panics on a negative value. There are
six such `Add` calls, in `ObserveCacheLoad`, `ObserveCacheEvict`,
`ObserveQueryAccess` and `ObserveSearchAccess`.

### Change
Clamp both spans to zero in `record.go`, where the record stores them.
These are the only two writers of `duration` and `waitLoadCost`, so all
six `Add` calls and the `getDuration` / `getWaitLoadDuration` accessors
now receive a non-negative value. `observer.go` is unchanged.

An access that spans a backward clock 

**File**: `internal/querynodev2/segments/metricsutil/observer_test.go` (modified, +49/-0)
```diff
@@ -62,3 +62,52 @@ func TestSegmentsGather(t *testing.T) {
 	g.Expire(time.Now())
 	assert.Zero(t, g.segments.Len())
 }
+
+// A backward clock step makes the recorded spans negative. Counter.Add panics
+// on a negative value, so the observer must never be handed one.
+func TestSegmentGatherNegativeSpan(t *testing.T) {
+	l := SegmentLabel{
+		DatabaseName:  "db_negative_span",
+		ResourceGroup: "rg_negative_span",
+	}
+	g := newSegmentObserver("1", l)
+	defer g.Clear()
+
+	t.Run("cache_load", func(t *testing.T) {
+		r := NewCacheLoadRecord(l).WithBytes(1)
+		rewindClock(&r.baseRecord)
+		r.finish(nil)
+		assert.NotPanics(t, func() { g.Observe(r) })
+	})
+
+	t.Run("cache_evict", func(t *testing.T) {
+		r := NewCacheEvictRecord(l).WithBytes(1)
+		rewindClock(&r.baseRecord)
+		r.finish(nil)
+		assert.NotPanics(t, func() { g.Observe(r) })
+	})
+
+	t.Run("query_access", func(t *testing.T) {
+		r := NewQuerySegmentAccessRecord(l, "query")
+		rewindClock(&r.baseRecord)
+		r.CacheMissing()
+		r.finish(nil)
+		assert.NotPanics(t, func() { g.Observe(r) })
+	})
+
+	t.Run("search_access", func(t *testing.T) {
+		r := NewSearchSegmentAccessRecord(l)
+		rewindClock(&r.baseRecord)
+		r.CacheMissing()
+		r.finish(nil)
+		assert.NotPanics(t, func() { g.Observe(r) })
+	})
+
+	// The whole path of a real access, through the global observer.
+	t.Run("finish", func(t *testing.T) {
+		r := NewSearchSegmentAccessRecord(l)
+		rewindClock(&r.baseRecord)
+		r.CacheMissing()
+		assert.NotPanics(t, func() { r.Finish(nil) })
+	})
+}
```

**File**: `internal/querynodev2/segments/metricsutil/record.go` (modified, +12/-2)
```diff
@@ -131,7 +131,7 @@ func newSegmentAccessRecord(label SegmentLabel) *segmentAccessRecord {
 // CacheMissing records the cache missing.
 func (r *segmentAccessRecord) CacheMissing() {
 	r.isCacheMiss = true
-	r.waitLoadCost = r.timeRecorder.RecordSpan()
+	r.waitLoadCost = nonNegative(r.timeRecorder.RecordSpan())
 }
 
 // getWaitLoadMilliseconds returns the wait load seconds of the recorder.
@@ -183,5 +183,15 @@ func (r *baseRecord) getMilliseconds() float64 {
 // finish finishes the record.
 func (r *baseRecord) finish(err error) {
 	r.err = err
-	r.duration = r.timeRecorder.ElapseSpan()
+	r.duration = nonNegative(r.timeRecorder.ElapseSpan())
+}
+
+// nonNegative clamps a negative span to zero.
+// A span measured across a backward clock step is negative, and the observer
+// adds the spans to prometheus counters, which panic on a negative value.
+func nonNegative(d time.Duration) time.Duration {
+	if d < 0 {
+		return 0
+	}
+	return d
 }
```

**File**: `internal/querynodev2/segments/metricsutil/record_test.go` (modified, +31/-0)
```diff
@@ -3,11 +3,13 @@ package metricsutil
 import (
 	"os"
 	"testing"
+	"time"
 
 	"github.com/cockroachdb/errors"
 	"github.com/stretchr/testify/assert"
 
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+	"github.com/milvus-io/milvus/pkg/v3/util/timerecord"
 )
 
 var testLabel = SegmentLabel{
@@ -98,3 +100,32 @@ func TestCacheRecord(t *testing.T) {
 	r2 := NewCacheEvictRecord(testLabel)
 	r2.Finish(nil)
 }
+
+// rewindClock makes the record's time recorder start in the future, so that
+// every span it reports is negative, as it is after a backward clock step.
+func rewindClock(r *baseRecord) {
+	r.timeRecorder = timerecord.NewTimeRecorderWithStart("", time.Now().Add(time.Hour))
+}
+
+func TestBaseRecordNegativeSpan(t *testing.T) {
+	r := newBaseRecord(testLabel)
+	rewindClock(&r)
+	r.finish(nil)
+	assert.Zero(t, r.getDuration())
+	assert.Zero(t, r.getMilliseconds())
+}
+
+func TestSegmentAccessRecordNegativeSpan(t *testing.T) {
+	r := newSegmentAccessRecord(testLabel)
+	rewindClock(&r.baseRecord)
+	r.CacheMissing()
+	assert.True(t, r.isCacheMiss)
+	assert.Zero(t, r.getWaitLoadDuration())
+	assert.Zero(t, r.getWaitLoadMilliseconds())
+
+	// CacheMissing moves the recorder's last record time to now, the span
+	// from the start is what has to be clamped here.
+	r.finish(nil)
+	assert.Zero(t, r.getDuration())
+	assert.Zero(t, r.getMilliseconds())
+}
```

#### Recent Merged Pull Requests:
- **PR #56552** (closed): fix: [3.0] update MarkOfflineSegments test callers after #56260 (@jamesgao-jpg)
- **PR #56546** (closed): doc: clarify percentile output quota scope (@sijie-ni-0214)
- **PR #56544** (2026-12-08): test: [2.6] avoid overlapping scalar and array values in the JSON flat index case (@yanliang567)
- **PR #56542** (2026-12-08): fix: [3.0] use pulsar-client-go that closes producers registered after close (@xiaofan-luan)
- **PR #56541** (2026-12-08): fix: bump pulsar-client-go to close producers registered after close (@xiaofan-luan)
- **PR #56524** (closed): fix: [hotfix-3.0.6] use snapshot and index raw data for scalar projection (@MrPresent-Han)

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

## X. wake cgo future waiters through eventfd instead of a cgo callback

**RULE**:
When implementing operations in `internal/util/cgo/future_notifier.c`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `89bcca9e`: wake cgo future waiters through eventfd instead of a cgo callback. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/util/cgo/future_notifier.c`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
// Licensed to the LF AI & Data foundation under one
// or more contributor license agreements. See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership. The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License. You may obtain a copy of the License at
//
//     http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing, software
// distributed under the License is distributed on an "AS IS" BASIS,
// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
// See the License for the specific language governing permissions and
// limitations under the License.

#include "future_notifier.h"

#include <errno.h>
#include <fcntl.h>
#include <limits.h>
#include <pthread.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>
#include <unistd.h>

#ifdef __linux__
#include <sys/eventfd.h>
#endif

// Exported from future_notifier.go. Wakes one waiter directly from the calling
// thread; used only when the queue cannot grow.
extern void
milvusFutureNotifierWakeDirect(ui
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `89bcca9e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
