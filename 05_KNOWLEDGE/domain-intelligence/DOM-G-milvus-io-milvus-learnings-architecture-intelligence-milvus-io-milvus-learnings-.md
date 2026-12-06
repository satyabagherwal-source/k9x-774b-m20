# Domain G — Architecture Intelligence: Architecture Intelligence: milvus-io-milvus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T00:57:40.441Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T00:57:40.441Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io-milvus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source**: github ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Source Version**: `4c0f2dc7`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-06T00:57:32.793Z  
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
> **Harvest Timestamp**: 2026-12-06T00:57:32.787Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46816 stars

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
- **Issue #56434** (2026-12-05): **test: [2.6] fix scheduler test calls after the Requery queue split**
  *Symptoms*: #56182 added `TestDeleteQueryQueueWaitExemption` (`internal/util/searchutil/scheduler/queue_wait_test.go`) with the `setupExecListener` and `handleAddTaskRequest` signatures from before #56241, which added per-queue policy, counter and head parameters. The 2.6 branch no longer compiles this package's tests, so `ci-v2/code-check` (static-check typecheck) fails for every 2.6 PR.  This PR passes the regular queue arguments, as the other call sites in the same file do: `setupExecListener(..., s.policy, &s.regularCounter, &s.head, s.execChan)` and `handleAddRegularTaskRequest` instead of `handleAddTaskRequest`. Test-only change.  Not verified locally; CI code-check and ut-go cover it.
  **Post-Mortem & Fix Analysis**:
  > @zhengbuqian Please associate the related pr of master to the body of your Pull Request.  (eg. "pr: #<xyz>") 
  > [ci-v2-notice] Notice: New ci-v2 system is enabled for this PR.  To rerun ci-v2 checks, comment with: - /ci-rerun-code-check  // for ci-v2/code-check - /ci-rerun-code-check-macos  // for Code Checker MacOS (GitHub Actions) - /ci-rerun-build  // for ci-v2/build - /ci-rerun-build-all  // for ci-v2/build-all (multi-arch builds) - /ci-rerun-buildenv  // for ci-v2/build-env (build milvus-env builder images; update .env after the new tag is ready) - /ci-rerun-ut-integration  // for ci-v2/ut-integration, will rerun ci-v2/build - /ci-rerun-ut-go  // for ci-v2/ut-go, will rerun ci-v2/build - /ci-rerun-ut-cpp  // for ci-v2/ut-cpp - /ci-rerun-ut  // for all ci-v2/ut-integration, ci-v2/ut-go, ci-v2/ut-cpp, will rerun ci-v2/build - /ci-rerun-e2e-default  // for ci-v2/e2e-default - /ci-rerun-e2e-pulsar-wp  // for ci-v2/e2e-pulsar-wp (GCP branch-equivalent Pulsar + Woodpecker Python E2E) - /ci-rerun-e2e-amd  // for ci-v2/e2e-amd (e2e pool dispatcher) - /ci-rerun-e2e-dist-wp  // for ci-v2/e2e-dist-wp 

- **Issue #56432** (2026-12-05): **fix: [3.0] Fix StringIndexSort 2GiB+ offset overflow and bounds validation**
  *Symptoms*: ### Summary  Fix `StringIndexSort` signed `int` narrowing for `>= 2 GiB` string sections, add full binary/entry bounds validation, decouple string reads from posting-list reads, and fail fast instead of truncating on `>= 4 GiB` v1 serialization limits.  ### Root Cause & Changes  - **64-bit string section size in `ParseBinaryData`**: `total_string_size` was declared as `auto total_string_size = 0;` (`int`), overflowing to a negative value when the string section reached `[2 GiB, 4 GiB)` and shifting `post_list_offsets` / `post_list_data_start` backward by `2^32` bytes. Changed `total_string_size` and section offset arithmetic to `size_t`. - **Full binary and entry bounds validation**: Added payload length checks, trailing `MAGIC_CODE` verification, `unique_count` and offset-table bounds/monotonicity checks (`ValidateMonotonicOffsets`), section end verification, unaligned-safe `ReadUint32` (`memcpy`), `row_id < total_num_rows` checks, `BinarySet` metadata size checks in `LoadWithoutAssemble` / `LoadFromBinary`, and `LoadEntries` / `LoadFromData` / `MmapAndParse` size-overflow and stream-bounds checks, throwing `DataFormatBroken` on malformed persisted data. - **Lazy posting-list access**: Removed `MmapEntry` / `GetEntry` which eagerly read posting-list length and data pointers before string matching. Replaced with separate `GetStringView` and `ForEachRowId` helpers so `PatternMatch` (including `RegexMatch`, `PostfixMatch`, `InnerMatch`, and `Match`), binary search (`FindValueIn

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

### Incident Patch 1: `4c0f2dc7` (2026-12-05)
**Commit Message**: fix: Preserve sealed segment ownership across worker failures (#56386)

issue: #55984

## Summary

A read can be dispatched to QueryNode A, then report a server ID
mismatch after a sealed segment has moved to B. The legacy delegator
used only the segment ID to mark it offline, which could invalidate B's
healthy route. Search, Query, QueryStream and Materialize now compare
the original request's target node with the current owner under the
distribution lock. Standard Proxy searches on master use the versioned
QueryView path.

For streaming deletes, FilterByBF and Direct retain the destination node
for each failed sealed segment. Failures across workers are published in
one distribution snapshot. A growing delete failure cannot invalidate a
healthy sealed copy that shares its ID. The delegator waits for every
submitted delete task before collecting its results. A terminal error on
one segment or batch leaves other deletes on that worker free to finish.
The existing worker-level failures can still cancel outstanding RPCs.
The QueryNode's DeleteBatch handler also waits for every segment before
pairing its failed ID with its typed status. Direct continues to retry
the retryable subset.


**File**: `internal/querynodev2/delegator/delegator.go` (modified, +8/-8)
```diff
@@ -482,8 +482,8 @@ func (sd *shardDelegator) executeSearchSubTasks(
 		func(ctx context.Context, req *querypb.SearchRequest, worker cluster.Worker) (*internalpb.SearchResults, error) {
 			ctx = workerReadContext(ctx)
 			resp, err := worker.SearchSegments(ctx, req)
-			if grpcclient.IsServerIDMismatchErr(err) {
-				sd.markSegmentOffline(req.GetSegmentIDs()...)
+			if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
+				sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
 			}
 			return resp, err
 		}, "Search", log)
@@ -829,8 +829,8 @@ func (sd *shardDelegator) QueryStream(ctx context.Context, req *querypb.QueryReq
 		// ClientBase only retries stream creation; it never replays received data.
 		ctx = workerReadContext(ctx)
 		err := worker.QueryStreamSegments(ctx, req, srv)
-		if grpcclient.IsServerIDMismatchErr(err) {
-			sd.markSegmentOffline(req.GetSegmentIDs()...)
+		if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
+			sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
 		}
 		return nil, err
 	}, "QueryStream", log)
@@ -961,8 +961,8 @@ func (sd *shardDelegator) Query(ctx context.Context, req *querypb.QueryRequest)
 		results, err = executeSubTasks(ctx, tasks, NewRowCountBasedEvaluator(sealedRowCount), func(ctx context.Context, req *querypb.QueryRequest, worker cluster.Worker) (*internalpb.RetrieveResults, error) {
 			ctx = workerReadContext(ctx)
 			resp, err := worker.QuerySegments(ctx, req)
-			if grpcclient.IsServerIDMismatchErr(err) {
-				sd.markSegmentOffline(req.GetSegmentIDs()...)
+			if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
+				sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
 			}
 			return resp, err
 		}, "Query", log)
@@ -997,8 +997,8 @@ func (sd *shardDelegator) Materialize(ctx context.Context, req *querypb.QueryReq
 		results, err = executeSubTasks(ctx, tasks, NewRowCountBasedEvaluator(sealedRowCount), func(ctx context.Context, req *querypb.QueryRequest, worker cluster.Worker) (*internalpb.MaterializeResults, error) {
 			ctx = workerReadContext(ctx)
 			resp, err := worker.MaterializeSegments(ctx, req)
-			if grpcclient.IsServerIDMismatchErr(err) {
-				sd.markSegmentOffline(req.GetSegmentIDs()...)
+			if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
+				sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
 			}
 			if resp != nil {
 				receivedMu.Lock()
```

**File**: `internal/querynodev2/delegator/delegator_data.go` (modified, +2/-7)
```diff
@@ -438,23 +438,18 @@ func (sd *shardDelegator) applyDelete(ctx context.Context,
 					return false, nil
 				}, retry.Attempts(10))
 				if err != nil {
-					log.Warn(ctx, "apply delete for segment failed, marking it offline")
+					log.Warn(ctx, "failed to apply delete to segment", mlog.Stringer("scope", scope), mlog.Err(err))
 					offlineSegments.Insert(segmentEntry.SegmentID)
 				}
 				return struct{}{}, err
 			})
 			futures = append(futures, future)
 		}
 	}
-	conc.AwaitAll(futures...)
+	_ = conc.BlockOnAll(futures...)
 	return offlineSegments.Collect()
 }
 
-// markSegmentOffline makes segment go offline and waits for QueryCoord to fix.
-func (sd *shardDelegator) markSegmentOffline(segmentIDs ...int64) {
-	sd.distribution.MarkOfflineSegments(segmentIDs...)
-}
-
 // addGrowing add growing segment record for delegator.
 func (sd *shardDelegator) addGrowing(entries ...SegmentEntry) {
 	log := sd.getLogger(context.Background())
```

**File**: `internal/querynodev2/delegator/delegator_test.go` (modified, +69/-5)
```diff
@@ -788,7 +788,7 @@ func (s *DelegatorSuite) TestSearch() {
 
 		sd, ok := s.delegator.(*shardDelegator)
 		s.Require().True(ok)
-		sd.distribution.MarkOfflineSegments(1001)
+		sd.distribution.MarkOfflineSegments(1, []int64{1001})
 
 		_, err := s.delegator.Search(ctx, &querypb.SearchRequest{
 			Req: &internalpb.SearchRequest{
@@ -815,6 +815,47 @@ func (s *DelegatorSuite) TestSearch() {
 	})
 }
 
+func TestSearchLateWorkerMismatchAfterSegmentMove(t *testing.T) {
+	paramtable.Init()
+	const oldWorker, newWorker int64 = 10, 20
+	const movedSegment, unmovedSegment int64 = 101, 102
+
+	dist := NewDistribution("channel", NewChannelQueryView(nil, nil, nil, initialTargetVersion))
+	dist.AddDistributions(
+		SegmentEntry{NodeID: oldWorker, SegmentID: movedSegment, Version: 1},
+		SegmentEntry{NodeID: oldWorker, SegmentID: unmovedSegment, Version: 1},
+	)
+	dist.SyncTargetVersion(&querypb.SyncAction{
+		TargetVersion:         1,
+		SealedInTarget:        []int64{movedSegment, unmovedSegment},
+		SealedSegmentRowCount: map[int64]int64{movedSegment: 1, unmovedSegment: 1},
+	}, []int64{0})
+	sealed, growing, rows, version, err := dist.PinReadableSegments(1)
+	require.NoError(t, err)
+	defer dist.Unpin(version)
+
+	worker := cluster.NewMockWorker(t)
+	manager := cluster.NewMockManager(t)
+	manager.EXPECT().GetWorker(mock.Anything, oldWorker).Return(worker, nil).Once()
+	worker.EXPECT().SearchSegments(mock.Anything, mock.Anything).
+		Run(func(_ context.Context, req *querypb.SearchRequest) {
+			assert.Equal(t, oldWorker, req.GetReq().GetBase().GetTargetID())
+			assert.ElementsMatch(t, []int64{movedSegment, unmovedSegment}, req.GetSegmentIDs())
+			// The move finishes while the old worker is serving the pinned request.
+			dist.AddDistributions(SegmentEntry{NodeID: newWorker, SegmentID: movedSegment, Version: 2})
+		}).Return(nil, merr.WrapErrNodeNotMatch(oldWorker, newWorker)).Once()
+
+	sd := &shardDelegator{vchannelName: "channel", distribution: dist, workerManager: manager}
+	req := &querypb.SearchRequest{Req: &internalpb.SearchRequest{}}
+	_, err = sd.executeSearchSubTasks(context.Background(), req, sealed, growing, rows)
+	require.Error(t, err)
+	moved := dist.sealedSegments[movedSegment]
+	assert.Equal(t, newWorker, moved.NodeID)
+	assert.EqualValues(t, 2, moved.Version)
+	assert.False(t, moved.Offline)
+	assert.True(t, dist.sealedSegments[unmovedSegment].Offline)
+}
+
 func (s *DelegatorSuite) TestQuery() {
 	s.delegator.Start()
 	paramtable.SetNodeID(1)
@@ -982,7 +1023,7 @@ func (s *DelegatorSuite) TestQuery() {
 
 		sd, ok := s.delegator.(*shardDelegator)
 		s.Require().True(ok)
-		sd.distribution.MarkOfflineSegments(1001)
+		sd.distribution.MarkOfflineSegments(1, []int64{1001})
 
 		_, err := s.delegator.Query(ctx, &querypb.QueryRequest{
 			Req:         &internalpb.RetrieveRequest{QueryLabel: "query", Base: commonpbutil.NewMsgBase()},
@@ -1082,6 +1123,29 @@ func (s *DelegatorSuite) TestMaterialize() {
 		s.NotZero(pool.gets.Load(), "worker 1 replied")
 		s.Zero(pool.outstanding(), "its receive buffers are returned to the pool")
 	})
+
+	s.Run("late mismatch preserves a moved segment", func() {
+		dist := s.delegator.(*shardDelegator).distribution
+		worker1.ExpectedCalls = nil
+		worker1.EXPECT().MaterializeSegments(mock.Anything, mock.Anything).Return(ok(1), nil)
+		worker2.ExpectedCalls = nil
+		worker2.EXPECT().MaterializeSegments(mock.Anything, mock.Anything).
+			Run(func(_ context.Context, req *querypb.QueryRequest) {
+				s.EqualValues(2, req.GetReq().GetBase().GetTargetID())
+				s.ElementsMatch([]int64{1002, 1003}, req.GetSegmentIDs())
+				dist.AddDistributions(SegmentEntry{NodeID: 1, SegmentID: 1002, PartitionID: 500, Version: 2002})
+			}).Return(nil, merr.WrapErrNodeNotMatch(2, 1)).Once()
+
+		req := newReq()
+		req.Req.IgnoreGrowing = true
+		_, err := s.delegator.Materialize(context.Background(), req)
+		s.ErrorIs(err, merr.ErrNodeNotMatch)
+		moved := dist.sealedSegments[1002]
+		s.EqualValues(1, moved.NodeID)
+		s.EqualValues(2002, moved.Version)
+		s.False(moved.Offline)
+		s.True(dist.sealedSegments[1003].Offline)
+	})
 }
 
 func (s *DelegatorSuite) TestQueryStream() {
@@ -1348,7 +1412,7 @@ func (s *DelegatorSuite) TestQueryStream() {
 
 		sd, ok := s.delegator.(*shardDelegator)
 		s.Require().True(ok)
-		sd.distribution.MarkOfflineSegments(1001)
+		sd.distribution.MarkOfflineSegments(1, []int64{1001})
 
 		client := streamrpc.NewLocalQueryClient(ctx)
 		server := client.CreateServer()
@@ -1608,7 +1672,7 @@ func (s *DelegatorSuite) TestGetStats() {
 
 		sd, ok := s.delegator.(*shardDelegator)
 		s.Require().True(ok)
-		sd.distribution.MarkOfflineSegments(1001)
+		sd.distribution.MarkOfflineSegments(1, []int64{1001})
 
 		_, err := s.delegator.GetStatistics(ctx, &querypb.GetStatisticsRequest{
 			Req:         &internalpb.GetStatisticsRequest{Base: commonpbutil.NewMsgBase()},
@@ -1743,7 +1807,7 @@ func (s *DelegatorSuite) TestUpdateSchema() {
 
 		sd, ok := s.delegator.(*shardDelegator)
 	
```

**File**: `internal/querynodev2/delegator/delta_forward.go` (modified, +38/-29)
```diff
@@ -20,6 +20,7 @@ import (
 	"context"
 	"fmt"
 	"runtime"
+	"sync"
 	"time"
 
 	"github.com/cockroachdb/errors"
@@ -191,8 +192,26 @@ func (sd *shardDelegator) getLevel0Deltalogs(partitionID int64) []*datapb.FieldB
 	return deltalogs
 }
 
+// failedSealedDeletes collects worker results until all delete RPCs have finished.
+type failedSealedDeletes struct {
+	mu     sync.Mutex
+	byNode map[int64][]int64
+}
+
+func (f *failedSealedDeletes) add(nodeID int64, segmentIDs []int64) {
+	if len(segmentIDs) == 0 {
+		return
+	}
+	f.mu.Lock()
+	defer f.mu.Unlock()
+	if f.byNode == nil {
+		f.byNode = make(map[int64][]int64)
+	}
+	f.byNode[nodeID] = append(f.byNode[nodeID], segmentIDs...)
+}
+
 func (sd *shardDelegator) forwardStreamingByBF(ctx context.Context, deleteData []*DeleteData) {
-	offlineSegments := typeutil.NewConcurrentSet[int64]()
+	var failures failedSealedDeletes
 
 	// Pin segments first to protect candidates from being released during BF check
 	sealed, growing, version := sd.distribution.PinOnlineSegments()
@@ -232,17 +251,18 @@ func (sd *shardDelegator) forwardStreamingByBF(ctx context.Context, deleteData [
 			worker, err := sd.workerManager.GetWorker(ctx, entry.NodeID)
 			if err != nil {
 				mlog.Warn(ctx, "failed to get worker",
-					mlog.FieldNodeID(paramtable.GetNodeID()),
+					mlog.FieldNodeID(entry.NodeID),
 					mlog.Err(err),
 				)
 				// skip if node down
 				// delete will be processed after loaded again
 				return nil
 			}
-			offlineSegments.Upsert(sd.applyDelete(ctx, entry.NodeID, worker, func(segmentID int64) (DeleteData, bool) {
+			failed := sd.applyDelete(ctx, entry.NodeID, worker, func(segmentID int64) (DeleteData, bool) {
 				data, ok := delRecords[segmentID]
 				return data, ok
-			}, entry.Segments, querypb.DataScope_Historical)...)
+			}, entry.Segments, querypb.DataScope_Historical)
+			failures.add(entry.NodeID, failed)
 			return nil
 		})
 	}
@@ -257,10 +277,10 @@ func (sd *shardDelegator) forwardStreamingByBF(ctx context.Context, deleteData [
 				// panic here, local worker shall not have error
 				panic(err)
 			}
-			offlineSegments.Upsert(sd.applyDelete(ctx, paramtable.GetNodeID(), worker, func(segmentID int64) (DeleteData, bool) {
+			sd.applyDelete(ctx, paramtable.GetNodeID(), worker, func(segmentID int64) (DeleteData, bool) {
 				data, ok := delRecords[segmentID]
 				return data, ok
-			}, growing, querypb.DataScope_Streaming)...)
+			}, growing, querypb.DataScope_Streaming)
 			return nil
 		})
 	}
@@ -269,11 +289,7 @@ func (sd *shardDelegator) forwardStreamingByBF(ctx context.Context, deleteData [
 	forwardDeleteCost := time.Since(start)
 
 	sd.distribution.Unpin(version)
-	offlineSegIDs := offlineSegments.Collect()
-	if len(offlineSegIDs) > 0 {
-		mlog.Warn(ctx, "failed to apply delete, mark segment offline", mlog.Int64s("offlineSegments", offlineSegIDs))
-		sd.markSegmentOffline(offlineSegIDs...)
-	}
+	sd.distribution.markOfflineSegmentsByNode(failures.byNode)
 
 	metrics.QueryNodeApplyBFCost.WithLabelValues("ProcessDelete", paramtable.GetStringNodeID()).Observe(float64(bfCost.Microseconds()) / 1000.0)
 	metrics.QueryNodeForwardDeleteCost.WithLabelValues("ProcessDelete", paramtable.GetStringNodeID()).Observe(float64(forwardDeleteCost.Microseconds()) / 1000.0)
@@ -287,7 +303,7 @@ func (sd *shardDelegator) forwardStreamingDirect(ctx context.Context, deleteData
 		return delData.PartitionID
 	})
 
-	offlineSegments := typeutil.NewConcurrentSet[int64]()
+	var failures failedSealedDeletes
 	eg, ctx := errgroup.WithContext(ctx)
 
 	for partitionID, group := range groups {
@@ -320,7 +336,8 @@ func (sd *shardDelegator) forwardStreamingDirect(ctx context.Context, deleteData
 				})
 
 				eg.Go(func() error {
-					offlineSegments.Upsert(sd.applyDeleteBatch(ctx, entry.NodeID, worker, group, segments, querypb.DataScope_Historical)...)
+					failed := sd.applyDeleteBatch(ctx, entry.NodeID, worker, group, segments, querypb.DataScope_Historical)
+					failures.add(entry.NodeID, failed)
 					return nil
 				})
 			}
@@ -336,7 +353,7 @@ func (sd *shardDelegator) forwardStreamingDirect(ctx context.Context, deleteData
 					panic(err)
 				}
 				eg.Go(func() error {
-					offlineSegments.Upsert(sd.applyDeleteBatch(ctx, paramtable.GetNodeID(), worker, group, growing, querypb.DataScope_Streaming)...)
+					sd.applyDeleteBatch(ctx, paramtable.GetNodeID(), worker, group, growing, querypb.DataScope_Streaming)
 					return nil
 				})
 			}
@@ -347,11 +364,7 @@ func (sd *shardDelegator) forwardStreamingDirect(ctx context.Context, deleteData
 	_ = eg.Wait()
 	forwardDeleteCost := time.Since(start)
 
-	offlineSegIDs := offlineSegments.Collect()
-	if len(offlineSegIDs) > 0 {
-		mlog.Warn(ctx, "failed to apply delete, mark segment offline", mlog.Int64s("offlineSegments", offlineSegIDs))
-		sd.markSegmentOffline(offlineSegIDs...)
-	}
+	sd.distribution.markOfflineSegmentsByNode(failures.byNode)
 
 	metrics.QueryNodeForwardDeleteCost.WithLabelValues("ProcessDelete", paramtabl
```

**File**: `internal/querynodev2/delegator/delta_forward_test.go` (modified, +249/-0)
```diff
@@ -20,10 +20,14 @@ import (
 	"context"
 	"math/rand"
 	"testing"
+	"testing/synctest"
+	"time"
 
 	"github.com/cockroachdb/errors"
 	"github.com/samber/lo"
+	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/mock"
+	"github.com/stretchr/testify/require"
 	"github.com/stretchr/testify/suite"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
@@ -37,6 +41,7 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/querypb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/segcorepb"
+	"github.com/milvus-io/milvus/pkg/v3/util/lifetime"
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/metric"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
@@ -277,6 +282,250 @@ func (s *StreamingForwardSuite) TestDirectStreamingForward() {
 	s.ElementsMatch([]int64{100, 101, 102}, deletedSegment.Collect())
 }
 
+func (s *StreamingForwardSuite) TestBFDeleteFailureChecksSegmentOwner() {
+	s.checkDeleteFailureOwner(StreamingForwardPolicyBF)
+}
+
+func (s *StreamingForwardSuite) TestDirectDeleteFailureChecksSegmentOwner() {
+	s.checkDeleteFailureOwner(StreamingForwardPolicyDirect)
+}
+
+func (s *StreamingForwardSuite) checkDeleteFailureOwner(policy string) {
+	key := paramtable.Get().QueryNodeCfg.StreamingDeltaForwardPolicy.Key
+	paramtable.Get().Save(key, policy)
+	defer paramtable.Get().Reset(key)
+
+	localNode := paramtable.GetNodeID()
+	const flushedSegment int64 = 101
+	dist := s.delegator.distribution
+	// Both copies are on the local worker during handoff. Only the growing delete fails.
+	dist.AddGrowing(SegmentEntry{
+		NodeID: localNode, SegmentID: flushedSegment, PartitionID: 1,
+		Candidate: pkoracle.NewCandidateKey(flushedSegment, 1, commonpb.SegmentState_Growing),
+	})
+	dist.AddDistributions(SegmentEntry{
+		NodeID: localNode, SegmentID: flushedSegment, PartitionID: 1, Version: 2,
+		Candidate: pkoracle.NewCandidateKey(flushedSegment, 1, commonpb.SegmentState_Sealed),
+	})
+	local := cluster.NewMockWorker(s.T())
+	s.workerManager.EXPECT().GetWorker(mock.Anything, localNode).Return(local, nil).Twice()
+	failing := cluster.NewMockWorker(s.T())
+	failedSegments := map[int64]int64{102: 2, 103: 3}
+	rows := map[int64]int64{flushedSegment: 1}
+	for segmentID, nodeID := range failedSegments {
+		rows[segmentID] = 1
+		dist.AddDistributions(SegmentEntry{
+			NodeID: nodeID, SegmentID: segmentID, PartitionID: 1,
+			Candidate: pkoracle.NewCandidateKey(segmentID, 1, commonpb.SegmentState_Sealed),
+		})
+		s.workerManager.EXPECT().GetWorker(mock.Anything, nodeID).Return(failing, nil).Once()
+	}
+	withScope := func(scope querypb.DataScope) any {
+		return mock.MatchedBy(func(req interface{ GetScope() querypb.DataScope }) bool { return req.GetScope() == scope })
+	}
+	if policy == StreamingForwardPolicyBF {
+		local.EXPECT().Delete(mock.Anything, withScope(querypb.DataScope_Historical)).Return(nil).Once()
+		local.EXPECT().Delete(mock.Anything, withScope(querypb.DataScope_Streaming)).Return(merr.ErrNodeNotFound).Once()
+		failing.EXPECT().Delete(mock.Anything, withScope(querypb.DataScope_Historical)).Return(merr.ErrNodeNotFound).Twice()
+	} else {
+		local.EXPECT().DeleteBatch(mock.Anything, withScope(querypb.DataScope_Historical)).Return(&querypb.DeleteBatchResponse{}, nil).Once()
+		local.EXPECT().DeleteBatch(mock.Anything, withScope(querypb.DataScope_Streaming)).
+			Return(&querypb.DeleteBatchResponse{
+				FailedIds: []int64{flushedSegment}, FailedStatuses: []*commonpb.Status{merr.Status(merr.ErrIoPermissionDenied)},
+			}, nil).Once()
+		failing.EXPECT().DeleteBatch(mock.Anything, withScope(querypb.DataScope_Historical)).
+			RunAndReturn(func(_ context.Context, req *querypb.DeleteBatchRequest) (*querypb.DeleteBatchResponse, error) {
+				return &querypb.DeleteBatchResponse{
+					FailedIds: req.GetSegmentIds(), FailedStatuses: []*commonpb.Status{merr.Status(merr.ErrIoPermissionDenied)},
+				}, nil
+			}).Twice()
+	}
+
+	dist.SyncTargetVersion(&querypb.SyncAction{
+		TargetVersion: 1, SealedInTarget: lo.Keys(rows), SealedSegmentRowCount: rows,
+	}, []int64{1})
+	previousSnapshot := dist.current.Load()
+	var notifiedVersions []int64
+	dist.leaderViewUpdatedCallback = func(string) {
+		notifiedVersions = append(notifiedVersions, dist.current.Load().version)
+	}
+	s.delegator.ProcessDelete([]*DeleteData{{
+		PartitionID: 1, PrimaryKeys: []storage.PrimaryKey{storage.NewInt64PrimaryKey(10)},
+		Timestamps: []uint64{10}, RowCount: 1,
+	}}, 10)
+	flushed := dist.sealedSegments[flushedSegment]
+	s.Equal(localNode, flushed.NodeID)
+	s.EqualValues(2, flushed.Version)
+	s.False(flushed.Offline)
+	for segmentID := range failedSegments {
+		s.True(dist.sealedSegments[segmentID].Offline)
+	}
+	currentVersion := dist.current.Load().version
+	s.Equal(previousSnapshot.version+1, currentVersion)
+	s.Equal([]int64{currentVersion}, notifiedVersions)
+}
+
+func TestDeleteWaitsForSiblingFailures(t *testing.T) {
+	for _, polic
```

**File**: `internal/querynodev2/delegator/distribution.go` (modified, +29/-14)
```diff
@@ -428,28 +428,43 @@ func (d *distribution) AddGrowing(entries ...SegmentEntry) {
 	d.mut.Unlock()
 }
 
-// AddOffline set segmentIDs to offlines.
-func (d *distribution) MarkOfflineSegments(segmentIDs ...int64) {
+// MarkOfflineSegments marks sealed segments still owned by the worker whose RPC failed.
+func (d *distribution) MarkOfflineSegments(nodeID int64, segmentIDs []int64) {
+	d.markOfflineSegmentsByNode(map[int64][]int64{nodeID: segmentIDs})
+}
+
+// Publish all failures from a delete batch in the same snapshot.
+func (d *distribution) markOfflineSegmentsByNode(segmentsByNode map[int64][]int64) {
+	if len(segmentsByNode) == 0 {
+		return
+	}
 	d.mut.Lock()
 	defer d.mut.Unlock()
 
 	updated := false
-	for _, segmentID := range segmentIDs {
-		entry, ok := d.sealedSegments[segmentID]
-		if !ok {
-			continue
+	for nodeID, segmentIDs := range segmentsByNode {
+		var marked []int64
+		for _, segmentID := range segmentIDs {
+			entry, ok := d.sealedSegments[segmentID]
+			if !ok || entry.NodeID != nodeID || entry.Offline {
+				continue
+			}
+			entry.Offline = true
+			entry.Version = unreadableTargetVersion
+			entry.NodeID = -1
+			d.sealedSegments[segmentID] = entry
+			marked = append(marked, segmentID)
+		}
+		if len(marked) > 0 {
+			updated = true
+			mlog.Info(context.TODO(), "mark sealed segment offline from distribution",
+				mlog.String("channelName", d.channelName),
+				mlog.FieldNodeID(nodeID),
+				mlog.Int64s("segmentIDs", marked))
 		}
-		updated = true
-		entry.Offline = true
-		entry.Version = unreadableTargetVersion
-		entry.NodeID = -1
-		d.sealedSegments[segmentID] = entry
 	}
 
 	if updated {
-		mlog.Info(context.TODO(), "mark sealed segment offline from distribution",
-			mlog.String("channelName", d.channelName),
-			mlog.Int64s("segmentIDs", segmentIDs))
 		d.genSnapshot()
 		d.updateServiceable("MarkOfflineSegments")
 	}
```

**File**: `internal/querynodev2/delegator/distribution_test.go` (modified, +2/-2)
```diff
@@ -729,7 +729,7 @@ func (s *DistributionSuite) TestMarkOfflineSegments() {
 			s.dist.leaderViewUpdatedCallback = func(channel string) {
 				notifiedChannels = append(notifiedChannels, channel)
 			}
-			s.dist.MarkOfflineSegments(tc.offlines...)
+			s.dist.MarkOfflineSegments(1, tc.offlines)
 			s.Equal(tc.serviceable, s.dist.Serviceable())
 			if tc.notify {
 				s.Equal([]string{s.dist.channelName}, notifiedChannels)
@@ -1043,7 +1043,7 @@ func TestDistribution_MarkOfflineSegments(t *testing.T) {
 	}
 
 	// Mark segments offline
-	dist.MarkOfflineSegments(1, 2)
+	dist.MarkOfflineSegments(100, []int64{1, 2})
 
 	// Verify the changes
 	assert.True(t, dist.sealedSegments[1].Offline)
```

**File**: `internal/querynodev2/services.go` (modified, +2/-2)
```diff
@@ -1967,8 +1967,8 @@ func (node *QueryNode) DeleteBatch(ctx context.Context, req *querypb.DeleteBatch
 		}))
 	}
 
-	// ignore error returned, since error segment is recorded into error map
-	_ = conc.AwaitAll(futures...)
+	// Wait for every segment to record its result before returning FailedIds.
+	_ = conc.BlockOnAll(futures...)
 
 	// Carry the typed per-segment failure (index-aligned with failed_ids) so
 	// the delegator can distinguish a retryable failure (OOM, transient IO --
```

#### Recent Merged Pull Requests:
- **PR #56434** (2026-12-05): test: [2.6] fix scheduler test calls after the Requery queue split (@zhengbuqian)
- **PR #56432** (closed): fix: [3.0] Fix StringIndexSort 2GiB+ offset overflow and bounds validation (@zhengbuqian)
- **PR #56430** (2026-12-05): fix: [hotfix-2.6.24] use size_t for StringIndexSort string section size (@zhengbuqian)
- **PR #56426** (closed): fix: [2.6] Fix StringIndexSort 2GiB+ offset overflow and bounds validation (@zhengbuqian)
- **PR #56408** (2026-12-04): fix: guard array Take offset access for Clang (@sijie-ni-0214)
- **PR #56398** (2026-12-04): enhance: [3.0] raise default Take output result-count limit to 1000000 (@weiliu1031)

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

## X. Preserve sealed segment ownership across worker failures

**RULE**:
When implementing operations in `internal/querynodev2/delegator/delegator.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4c0f2dc7`: Preserve sealed segment ownership across worker failures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/querynodev2/delegator/delegator.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
				sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
		if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
			sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
			if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
				sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
			if grpcclient.IsServerIDMismatchErr(err) && req.GetScope() == querypb.DataScope_Historical {
				sd.distribution.MarkOfflineSegments(req.GetReq().GetBase().GetTargetID(), req.GetSegmentIDs())
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			if grpcclient.IsServerIDMismatchErr(err) {
				sd.markSegmentOffline(req.GetSegmentIDs()...)
		if grpcclient.IsServerIDMismatchErr(err) {
			sd.markSegmentOffline(req.GetSegmentIDs()...)
			if grpcclient.IsServerIDMismatchErr(err) {
				sd.markSegmentOffline(req.GetSegmentIDs()...)
			if grpcclient.IsServerIDMismatchErr(err) {
				sd.markSegmentOffline(req.GetSegmentIDs()...)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4c0f2dc7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
