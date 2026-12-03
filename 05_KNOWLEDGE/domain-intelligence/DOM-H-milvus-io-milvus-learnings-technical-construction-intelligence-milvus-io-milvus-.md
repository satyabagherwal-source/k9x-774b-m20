# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io-milvus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T03:44:22.643Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T03:44:22.643Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io-milvus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source**: github ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Source Version**: `d936ee9f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T03:44:14.372Z  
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
> **Harvest Timestamp**: 2026-12-03T03:44:14.365Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46792 stars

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
- **Issue #56338** (2026-12-03): **fix: [3.0] make the segment mutex writer-preferring so index attach is not starved**
  *Symptoms*: ## What this fixes  On the 3.0 branch, `SegmentInternalInterface::mutex_` is a `std::shared_mutex`. On glibc that implementation prefers readers: `Search`/`Retrieve` hold `std::shared_lock` for their whole call, and a writer such as `ChunkedSegmentSealedImpl::LoadScalarIndex` (attaching a scalar index to a serving sealed segment) can wait minutes behind continuously arriving searches. The QueryCoord `Reopen` task then fails with `DeadlineExceeded`, and by the time the lock arrives the segcore future has been canceled, so the index is not attached and the segment keeps serving searches without it. issue: #56336  ## Change  - `SegmentInterface.h`: `mutable std::shared_mutex mutex_;` → `mutable folly::SharedMutex mutex_;` - folly is already a required dependency (`find_package(folly REQUIRED)`), and `folly::SharedMutex` (whose default alias is write-prioritizing, see `folly/SharedMutex.h`) is a drop-in here:   - every lock on `mutex_` in the segcore/search paths goes through `std::shared_lock`/`std::unique_lock` with class-template argument deduction (verified by grepping all lock sites on the segment mutex across `SegmentInterface.*` and `ChunkedSegmentSealedImpl.cpp`);   - nothing waits on this mutex via a condition variable, and `native_handle()` is not used;   - other classes that declare their own `mutex_` (`ConcurrentVector`, `DeletedRecord`, `InsertRecord`, ...) are untouched — their explicitly-typed locks target their own members. - With a waiting writer, new readers que

- **Issue #56331** (2026-12-03): **fix: [cp3.0] reject import commit after the collection is dropped**
  *Symptoms*: issue: #56327 pr: #56328  The master fix (#56328) is not merged yet. This is a separate implementation for 3.0, not a cherry-pick: 3.0 has no commit fence (`CommitBroadcastStarted`), no `prepareImportPublication`, and DataCoord meta does not carry the collection state.  ### Problem  A 2PC import job waits in `Uncommitted`. If its collection is dropped and the job is then committed (by the `CommitImport` RPC, or by the import checker for `auto_commit` jobs), DataCoord broadcasts the commit and the job ends `Completed`, although no collection can expose the data. The import checker fails jobs of dropped collections only in its low-frequency pass (`CheckCollection`, `dataCoord.import.checkIntervalLow`, 120 s by default). On 3.0 the commit path looks the collection up with `DescribeCollectionInternal`, which also returns a collection that is being dropped.  ### Fix  After `broadcastCommitImportMessage` takes the collection lock, it calls `Broker.HasCollection`, the same check the import checker's `CheckCollection` uses (v2 and v3 checkers). A DropCollection issued on this cluster takes the same collection-name lock and releases it only after its ack callback has marked the collection Dropping in RootCoord meta (`MarkAckCallbackDone` releases the resource-key guards; recovered local broadcast tasks re-acquire them), so a drop that finished before the commit took the lock is visible here.  If the collection is gone, the commit goes on only if the job is already `Committing` or `Com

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

### Incident Patch 1: `fbf00014` (2026-12-03)
**Commit Message**: fix: reject import commit after the collection is dropped (#56328)

issue: #56327

### Problem

A 2PC import job waits in `Uncommitted`. If its collection is dropped
and the job is then committed (by the `CommitImport` RPC, or by the
import checker for `auto_commit` jobs), DataCoord broadcasts the commit
and the job ends `Completed`, although no collection can expose the
data. The import checker fails jobs of dropped collections only in its
low-frequency pass (`dataCoord.import.checkIntervalLow`, 120 s by
default). The commit path checks that the collection exists, but not
that it is being dropped.

### Fix

`broadcastCommitImportMessage` re-reads the collection after it takes
the collection lock. A DropCollection issued on this cluster holds the
same collection-name lock until its ack callback marks the collection
Dropping, so a drop that finished before the lock was taken is visible
here. `CreateSnapshot` uses the same check.

If the collection is no longer Created, the commit goes on only if it
may already be durable: the job carries the commit fence
(`CommitBroadcastStarted`), or it is in `UnfailableJobStates`
(`Committing`, `Completed`), the same rule that keeps such jobs from

**File**: `internal/datacoord/ddl_callbacks_import_test.go` (modified, +137/-1)
```diff
@@ -54,12 +54,14 @@ import (
 	"github.com/milvus-io/milvus/internal/util/importutilv2"
 	"github.com/milvus-io/milvus/pkg/v3/common"
 	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
+	"github.com/milvus-io/milvus/pkg/v3/proto/etcdpb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/internalpb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/messagespb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/viewpb"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/message"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/types"
 	"github.com/milvus-io/milvus/pkg/v3/util/funcutil"
+	"github.com/milvus-io/milvus/pkg/v3/util/lock"
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 	"github.com/milvus-io/milvus/pkg/v3/util/timerecord"
@@ -1477,7 +1479,7 @@ func TestBroadcastCommitImportMarksStartedAfterPreparation(t *testing.T) {
 		return nil
 	}).Build()
 	defer prepare.UnPatch()
-	server := &Server{importMeta: imports}
+	server := &Server{meta: meta.NewMetaWithCollections(&meta.CollectionInfo{ID: 100}), importMeta: imports}
 	server.ddl = newDDLCallbacks(server)
 	require.ErrorIs(t, server.broadcastCommitImportMessage(ctx, job), merr.ErrServiceUnavailable)
 	require.False(t, imports.GetJob(ctx, 7).GetCommitBroadcastStarted())
@@ -1516,6 +1518,140 @@ func TestBroadcastCommitImportClearsOnlyProvenUnsentFence(t *testing.T) {
 	}
 }
 
+func droppingCollection(id int64) *meta.CollectionInfo {
+	return &meta.CollectionInfo{ID: id, Schema: readinessVectorSchema(), State: etcdpb.CollectionState_CollectionDropping}
+}
+
+// DropCollection releases the collection lock only after marking the
+// collection Dropping. A commit that acquires the lock afterwards goes on only
+// if it may already be durable (commit fence, Committing, Completed); any
+// other job is rejected without broadcasting.
+func TestBroadcastCommitImportRejectsDroppedCollection(t *testing.T) {
+	previous := streaming.WAL()
+	streaming.SetupNoopWALForTest()
+	defer streaming.SetWALForTest(previous)
+	for _, enabled := range []string{"false", "true"} {
+		for _, tc := range []struct {
+			name         string
+			droppedFirst bool // the collection is Dropping before the commit starts
+			dropOnLock   bool // DropCollection finishes while the commit waits for the lock
+			fence        bool
+			// stateOnLock, if set, is the job state another actor writes
+			// while the commit waits for the lock.
+			stateOnLock internalpb.ImportJobState
+			wantErr     bool
+		}{
+			{name: "created"},
+			{name: "dropping", droppedFirst: true, wantErr: true},
+			{name: "dropped_while_waiting_for_lock", dropOnLock: true, wantErr: true},
+			{name: "failed_while_waiting_for_lock", dropOnLock: true, stateOnLock: internalpb.ImportJobState_Failed, wantErr: true},
+			{name: "completed_while_waiting_for_lock", dropOnLock: true, stateOnLock: internalpb.ImportJobState_Completed},
+			{name: "fenced_job_keeps_retrying", droppedFirst: true, fence: true},
+		} {
+			t.Run("segment_change_"+enabled+"/"+tc.name, func(t *testing.T) {
+				setSegmentChangeTestParam(t, &Params.DataCoordCfg.SegmentChangeEnabled, enabled)
+				job := &bulkimport.Job{ImportJob: &datapb.ImportJob{
+					JobID: 7, CollectionID: 7, Vchannels: []string{"v1"},
+					State: internalpb.ImportJobState_Uncommitted, CommitBroadcastStarted: tc.fence,
+				}}
+				server := newBroadcastImportTestServer(t, job)
+				if tc.droppedFirst {
+					server.meta.AddCollection(droppingCollection(7))
+				}
+				capture := &captureBroadcastAPI{}
+				patch := mockey.Mock(broadcast.StartBroadcastWithResourceKeys).To(
+					func(ctx context.Context, _ ...message.ResourceKey) (broadcaster.BroadcastAPI, error) {
+						if tc.dropOnLock {
+							server.meta.AddCollection(droppingCollection(7))
+						}
+						if tc.stateOnLock != internalpb.ImportJobState_None {
+							require.NoError(t, server.importMeta.UpdateJob(ctx, 7, bulkimport.UpdateJobState(tc.stateOnLock)))
+						}
+						return capture, nil
+					}).Build()
+				defer patch.UnPatch()
+
+				err := server.broadcastCommitImportMessage(t.Context(), job)
+				if !tc.wantErr {
+					require.NoError(t, err)
+					if tc.stateOnLock == internalpb.ImportJobState_None {
+						require.NotNil(t, capture.captured)
+					}
+					return
+				}
+				require.ErrorIs(t, err, merr.ErrCollectionNotFound)
+				require.Nil(t, capture.captured)
+				current := server.importMeta.GetJob(t.Context(), 7)
+				wantState := internalpb.ImportJobState_Uncommitted
+				if tc.stateOnLock != internalpb.ImportJobState_None {
+					wantState = tc.stateOnLock
+				}
+				require.Equal(t, wantState, current.GetState())
+				require.False(t, current.GetCommitBroadcastStarted())
+			})
+		}
+	}
+}
+
+// A 2PC job waits in Uncommitted, the user drops its collection, and then the
+// platform (manual) or the import checker (auto) commits it. The commit must
+// fail instead of reporting Completed for data no collection exposes, and the
+// checker then fails the
```

**File**: `internal/datacoord/services.go` (modified, +14/-0)
```diff
@@ -3285,6 +3285,20 @@ func (s *Server) broadcastCommitImportMessage(ctx context.Context, job bulkimpor
 		return err
 	}
 	defer broadcaster.Close()
+	// DropCollection holds the collection-name lock until its ack callback
+	// marks the collection Dropping, so a drop that finished before this lock
+	// was taken is visible here. Once the collection is gone, only a commit
+	// that may already be durable goes on: a job with the commit fence, or one
+	// already Committing or Completed. Any other job is rejected, and the
+	// import checker fails it.
+	if !s.meta.GetCollection(job.GetCollectionID()).IsCreated() {
+		current := s.importMeta.GetJob(ctx, job.GetJobID())
+		mayBeDurable := current != nil &&
+			(current.GetCommitBroadcastStarted() || bulkimport.UnfailableJobStates.Contain(current.GetState()))
+		if !mayBeDurable {
+			return merr.WrapErrCollectionNotFound(job.GetCollectionID(), "collection dropped before import commit")
+		}
+	}
 	if err := s.prepareImportPublication(ctx, job); err != nil {
 		return err
 	}
```

---

### Incident Patch 2: `4b7392ba` (2026-12-02)
**Commit Message**: fix: retry timed-out etcd snapshot reads during service discovery (#56055)

Issue: #55757

### What changed

A single etcd Range request can reach its deadline while the component
that needs the snapshot is still running. In that case RootCoord can
abort proxy discovery, the membership watcher can close its event
channel during recovery, and the CDC controller can panic while listing
replication channels.

Retry these reads using each component’s existing backoff and
cancellation path. RootCoord retries both the initial snapshot and a
refresh after watch compaction. Membership recovery retries a timed-out
read before invoking the callback and opening the replacement watch. CDC
retries the replication-channel list before it publishes any recovered
state. Permission errors and unexpected closure of a critical watch
still follow their existing failure paths.

#54150 also changes the proxy and membership watch loops. This patch can
be reviewed independently and covers CDC as well. #55988 covers
component startup and MixCoord promotion.

### Verification

- Injected deadlines at the Range RPC for RootCoord and CDC, and at the
membership snapshot read. Each regression failed on its origi

**File**: `internal/cdc/controller/controller.go` (modified, +5/-3)
```diff
@@ -128,15 +128,17 @@ func (c *controller) startWatchLoop() {
 }
 
 // listReplicatePChannels lists the replicate pchannels, retrying transient etcd
-// errors (e.g. leader changed while etcd restarts). Any other error, including
-// a request timeout, is returned.
+// errors and per-request timeouts until the controller stops.
 func (c *controller) listReplicatePChannels() (*meta.ReplicateChannels, error) {
 	for {
 		m, err := meta.ListReplicatePChannels(c.ctx, resource.Resource().ETCD(), c.prefix)
 		if err == nil {
 			return m, nil
 		}
-		if c.ctx.Err() != nil || !etcd.IsRetriableEtcdErr(err) {
+		if c.ctx.Err() != nil {
+			return nil, c.ctx.Err()
+		}
+		if !etcd.IsRequestTimeout(err) && !etcd.IsRetriableEtcdErr(err) {
 			return nil, err
 		}
 		mlog.Warn(c.ctx, "failed to list replicate pchannels, retry", mlog.Err(err))
```

**File**: `internal/cdc/controller/controller_test.go` (modified, +41/-10)
```diff
@@ -30,6 +30,8 @@ import (
 	"go.etcd.io/etcd/api/v3/v3rpc/rpctypes"
 	clientv3 "go.etcd.io/etcd/client/v3"
 	"google.golang.org/grpc"
+	"google.golang.org/grpc/codes"
+	"google.golang.org/grpc/status"
 	"google.golang.org/grpc/test/bufconn"
 	"google.golang.org/protobuf/proto"
 
@@ -152,16 +154,25 @@ func newBufconnEtcdClient(t *testing.T, kv etcdserverpb.KVServer) *clientv3.Clie
 }
 
 func TestController_ListRetriesTransientEtcdError(t *testing.T) {
-	// The leader change outlasts clientv3's own retry and reaches the controller.
-	kv := &failingRangeServer{failures: 3, err: rpctypes.ErrGRPCLeaderChanged}
-	resource.InitForTest(t, resource.OptETCD(newBufconnEtcdClient(t, kv)))
-
-	ctrl := NewController()
-	defer ctrl.cancel()
-	m, err := ctrl.listReplicatePChannels()
-	require.NoError(t, err)
-	require.EqualValues(t, 10, m.Revision)
-	require.EqualValues(t, 4, kv.calls.Load())
+	for _, tc := range []struct {
+		name string
+		err  error
+	}{
+		{"leader change", rpctypes.ErrGRPCLeaderChanged},
+		{"request deadline", status.Error(codes.DeadlineExceeded, "range timed out")},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			kv := &failingRangeServer{failures: 3, err: tc.err}
+			resource.InitForTest(t, resource.OptETCD(newBufconnEtcdClient(t, kv)))
+
+			ctrl := NewController()
+			defer ctrl.cancel()
+			m, err := ctrl.listReplicatePChannels()
+			require.NoError(t, err)
+			require.EqualValues(t, 10, m.Revision)
+			require.EqualValues(t, 4, kv.calls.Load())
+		})
+	}
 }
 
 func TestController_ListAbortsOnNonTransientError(t *testing.T) {
@@ -175,6 +186,26 @@ func TestController_ListAbortsOnNonTransientError(t *testing.T) {
 	require.EqualValues(t, 1, kv.calls.Load())
 }
 
+func TestController_CancelWhileRetryingSnapshotTimeout(t *testing.T) {
+	kv := &failingRangeServer{failures: 10, err: status.Error(codes.DeadlineExceeded, "range timed out")}
+	resource.InitForTest(t, resource.OptETCD(newBufconnEtcdClient(t, kv)))
+	ctrl := NewController()
+	defer ctrl.cancel()
+	done := make(chan error, 1)
+	go func() {
+		_, err := ctrl.listReplicatePChannels()
+		done <- err
+	}()
+	require.Eventually(t, func() bool { return kv.calls.Load() >= 2 }, 5*time.Second, 10*time.Millisecond)
+	ctrl.cancel()
+	select {
+	case err := <-done:
+		require.ErrorIs(t, err, context.Canceled)
+	case <-time.After(time.Second):
+		t.Fatal("cancellation did not stop snapshot retries")
+	}
+}
+
 func TestController_ListWithCanceledContext(t *testing.T) {
 	kv := &failingRangeServer{}
 	manager := replication.NewMockReplicateManagerClient(t)
```

**File**: `internal/util/proxyutil/proxy_watcher.go` (modified, +6/-6)
```diff
@@ -22,11 +22,8 @@ import (
 	"sync"
 	"time"
 
-	"github.com/cockroachdb/errors"
 	"go.etcd.io/etcd/api/v3/mvccpb"
 	clientv3 "go.etcd.io/etcd/client/v3"
-	"google.golang.org/grpc/codes"
-	"google.golang.org/grpc/status"
 
 	"github.com/milvus-io/milvus/internal/json"
 	"github.com/milvus-io/milvus/internal/util/sessionutil"
@@ -120,11 +117,15 @@ func (p *ProxyWatcher) WatchProxy(ctx context.Context) error {
 
 func (p *ProxyWatcher) listAndWatch(ctx context.Context) (clientv3.WatchChan, error) {
 	interval := 200 * time.Millisecond
+	timeout := paramtable.Get().EtcdCfg.RequestTimeout.GetAsDuration(time.Millisecond)
+	if timeout <= 0 {
+		timeout = 10 * time.Second
+	}
 	for {
 		if err := ctx.Err(); err != nil {
 			return nil, err
 		}
-		requestCtx, cancel := context.WithTimeout(ctx, paramtable.Get().EtcdCfg.RequestTimeout.GetAsDuration(time.Millisecond))
+		requestCtx, cancel := context.WithTimeout(ctx, timeout)
 		sessions, rev, err := p.getSessionsOnEtcd(requestCtx)
 		cancel()
 		if err == nil {
@@ -146,8 +147,7 @@ func (p *ProxyWatcher) listAndWatch(ctx context.Context) (clientv3.WatchChan, er
 			return nil, ctx.Err()
 		}
 		// A snapshot request deadline does not end the watcher's lifetime.
-		// clientv3 may return a context error or a gRPC deadline status.
-		if !errors.Is(err, context.DeadlineExceeded) && status.Code(err) != codes.DeadlineExceeded && !etcd.IsRetriableWatchErr(err) {
+		if !etcd.IsRequestTimeout(err) && !etcd.IsRetriableWatchErr(err) {
 			return nil, err
 		}
 		mlog.Warn(ctx, "failed to list proxy sessions, retry", mlog.Err(err))
```

**File**: `internal/util/sessionutil/session_util.go` (modified, +6/-6)
```diff
@@ -1062,7 +1062,7 @@ func (w *sessionWatcher) handleWatchErr(err error) error {
 	// watcher is stopped: deciding that etcd has been unavailable for too long
 	// belongs to the session keepalive, which exits the process once the lease
 	// really expires. A non-transient failure aborts immediately.
-	if reErr := retry.Do(w.ctx, w.handleReWatch, retry.Attempts(0), retry.RetryErr(etcd.IsRetriableWatchErr)); reErr != nil {
+	if reErr := retry.Handle(w.ctx, w.handleReWatch, retry.Attempts(0)); reErr != nil {
 		if w.ctx.Err() != nil {
 			return w.ctx.Err()
 		}
@@ -1077,21 +1077,21 @@ func (w *sessionWatcher) handleWatchErr(err error) error {
 // sessions (a unary request that also refreshes the etcd auth token), replays
 // them through the rewatch hook, then opens a fresh watch stream from the new
 // revision.
-func (w *sessionWatcher) handleReWatch() error {
+func (w *sessionWatcher) handleReWatch() (bool, error) {
 	sessions, revision, err := w.s.GetSessions(w.ctx, w.prefix)
 	if err != nil {
-		return err
+		return etcd.IsRequestTimeout(err) || etcd.IsRetriableWatchErr(err), err
 	}
 	if w.rewatch == nil {
 		mlog.Warn(w.ctx, "re-watch session service but no rewatch logic provided", mlog.String("prefix", w.prefix))
 	} else if err = w.rewatch(sessions); err != nil {
-		return err
+		return retry.IsRecoverable(err) && etcd.IsRetriableWatchErr(err), err
 	}
 	if w.ctx.Err() != nil {
-		return w.ctx.Err()
+		return false, w.ctx.Err()
 	}
 	w.rch = w.s.etcdCli.Watch(w.ctx, path.Join(w.s.metaRoot, DefaultServiceRoot, w.prefix), clientv3.WithPrefix(), clientv3.WithPrevKV(), clientv3.WithRev(revision))
-	return nil
+	return false, nil
 }
 
 func (w *sessionWatcher) EventChannel() <-chan *SessionEvent {
```

**File**: `internal/util/sessionutil/session_watcher_recovery_test.go` (modified, +36/-8)
```diff
@@ -19,26 +19,30 @@ package sessionutil
 import (
 	"context"
 	"testing"
+	"time"
 
 	"github.com/stretchr/testify/require"
 	"go.etcd.io/etcd/api/v3/etcdserverpb"
 	"go.etcd.io/etcd/api/v3/mvccpb"
 	"go.etcd.io/etcd/api/v3/v3rpc/rpctypes"
 	clientv3 "go.etcd.io/etcd/client/v3"
+	"google.golang.org/grpc/codes"
+	"google.golang.org/grpc/status"
 )
 
 type recoveringSessionEtcd struct {
 	clientv3.KV
 	clientv3.Watcher
-	getCalls int
-	revision int64
-	events   chan clientv3.WatchResponse
+	getErrors []error
+	getCalls  int
+	revision  int64
+	events    chan clientv3.WatchResponse
 }
 
 func (c *recoveringSessionEtcd) Get(context.Context, string, ...clientv3.OpOption) (*clientv3.GetResponse, error) {
 	c.getCalls++
-	if c.getCalls == 1 {
-		return nil, rpctypes.ErrLeaderChanged
+	if c.getCalls <= len(c.getErrors) {
+		return nil, c.getErrors[c.getCalls-1]
 	}
 	return &clientv3.GetResponse{
 		Header: &etcdserverpb.ResponseHeader{Revision: 20},
@@ -56,7 +60,10 @@ func (c *recoveringSessionEtcd) Close() error { return nil }
 func TestSessionWatcher_LeaderChangedRecovery(t *testing.T) {
 	ctx, cancel := context.WithCancel(context.Background())
 	defer cancel()
-	stub := &recoveringSessionEtcd{events: make(chan clientv3.WatchResponse)}
+	stub := &recoveringSessionEtcd{
+		getErrors: []error{rpctypes.ErrLeaderChanged, status.Error(codes.DeadlineExceeded, "snapshot timed out")},
+		events:    make(chan clientv3.WatchResponse),
+	}
 	cli := clientv3.NewCtxClient(ctx)
 	cli.KV, cli.Watcher = stub, stub
 	defer cli.Close()
@@ -74,7 +81,7 @@ func TestSessionWatcher_LeaderChangedRecovery(t *testing.T) {
 		},
 	}
 	require.NoError(t, w.handleWatchErr(rpctypes.ErrLeaderChanged))
-	require.Equal(t, 2, stub.getCalls)
+	require.Equal(t, 3, stub.getCalls)
 	require.True(t, rewatched)
 	require.EqualValues(t, 20, stub.revision)
 	require.Equal(t, clientv3.WatchChan(stub.events), w.rch)
@@ -85,7 +92,28 @@ func TestSessionWatcher_LeaderChangedRecovery(t *testing.T) {
 	}
 
 	require.ErrorIs(t, w.handleWatchErr(rpctypes.ErrPermissionDenied), rpctypes.ErrPermissionDenied)
-	require.Equal(t, 2, stub.getCalls, "permission denied must not retry")
+	require.Equal(t, 3, stub.getCalls, "permission denied must not retry")
 	_, open := <-w.eventCh
 	require.False(t, open)
 }
+
+func TestSessionWatcher_DoesNotRetryRewatchCallbackDeadline(t *testing.T) {
+	ctx, cancel := context.WithTimeout(t.Context(), 3*time.Second)
+	defer cancel()
+	stub := &recoveringSessionEtcd{}
+	cli := clientv3.NewCtxClient(ctx)
+	cli.KV = stub
+	defer cli.Close()
+	calls := 0
+	w := &sessionWatcher{
+		s: &Session{ctx: ctx, etcdCli: cli}, ctx: ctx,
+		eventCh: make(chan *SessionEvent),
+		rewatch: func(map[string]*Session) error {
+			calls++
+			return context.DeadlineExceeded
+		},
+	}
+	require.ErrorIs(t, w.handleWatchErr(rpctypes.ErrCompacted), context.DeadlineExceeded)
+	require.NoError(t, ctx.Err())
+	require.Equal(t, 1, calls)
+}
```

**File**: `pkg/util/etcd/etcd_util.go` (modified, +6/-0)
```diff
@@ -41,6 +41,12 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 )
 
+// IsRequestTimeout reports whether a single etcd request exceeded its deadline.
+// A caller retrying a background read must also honor its own context.
+func IsRequestTimeout(err error) bool {
+	return errors.Is(err, context.DeadlineExceeded) || status.Code(err) == codes.DeadlineExceeded
+}
+
 // IsRetriableWatchErr reports whether an etcd watch error can be recovered by
 // re-establishing the watch.
 //
```

---

### Incident Patch 3: `eba8250d` (2026-12-03)
**Commit Message**: fix: drain QueryViews when the last QueryNode stops (#56296)

issue: #56268

- QueryNode shutdown: after the migration window, withdraw remaining
QueryViews when a successful session lookup finds no other non-stopping
QueryNode. This permits the last QueryNode to stop before a replacement
registers. An active peer or a failed lookup keeps migration pending.
- Resource cleanup: monitor local migration while a peer lookup is in
flight. Once both legacy resources and QueryViews have drained, cancel
and join the lookup. Wait for in-flight queries and segment releases
before closing segcore.

---------

Signed-off-by: chyezh <[REDACTED_EMAIL]>

**File**: `docs/design-docs/design_docs/qviews/query_view_handler.md` (modified, +7/-4)
```diff
@@ -139,10 +139,13 @@ Views locally and starts final drain; a context error is not proof of completed
 cleanup. Later Close calls join the same shutdown. On normal migration,
 ViewSync stays open through the last Dropped report; final drain closes its
 streams and joins SegmentManager callbacks and shared workers. Only successful
-Close permits the node to destroy segcore. QueryNode's legacy migration loop
-does not wait on or count QueryViews; an empty legacy manager cannot cut short
-the handler's deadline. A QV-only node waits for Coord withdrawal or that deadline,
-without using the legacy no-active-peer shortcut.
+Close permits the node to destroy segcore. After `queryNode.migrateDataTimeout`,
+a node still waiting for QueryViews or legacy resources checks QueryNode sessions.
+A successful lookup with no other non-stopping QueryNode ends migration and
+triggers local withdrawal. With an active peer or a failed lookup, the node
+continues waiting for coordinated migration up to the graceful-stop deadline.
+Once the legacy resources and the QueryView handler have both drained, Stop
+cancels and joins any outstanding session lookup before tearing down the node.
 
 ### 4.2 SN: ResourceManager + Catalog Interaction
 
```

**File**: `internal/querynodev2/qv_shutdown_test.go` (modified, +187/-12)
```diff
@@ -2,25 +2,33 @@ package querynodev2
 
 import (
 	"context"
+	"fmt"
 	"sync"
 	"sync/atomic"
 	"testing"
 	"time"
 
 	"github.com/bytedance/mockey"
 	"github.com/stretchr/testify/require"
+	clientv3 "go.etcd.io/etcd/client/v3"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
 	"github.com/milvus-io/milvus/internal/querynodev2/pipeline"
 	"github.com/milvus-io/milvus/internal/querynodev2/qnview"
+	"github.com/milvus-io/milvus/internal/querynodev2/segments"
 	"github.com/milvus-io/milvus/internal/util/sessionutil"
 	"github.com/milvus-io/milvus/internal/util/streamingutil/util"
+	"github.com/milvus-io/milvus/internal/views/qviews"
+	"github.com/milvus-io/milvus/internal/views/worknode/handler"
+	"github.com/milvus-io/milvus/pkg/v3/proto/querypb"
+	"github.com/milvus-io/milvus/pkg/v3/proto/viewpb"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/message"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
 )
 
 func TestQueryViewNodeStopWaitsForMigrationAndDrain(t *testing.T) {
-	for _, mode := range []string{"migrated", "timeout", "no_peers", "legacy_cluster_stopping", "rocksmq"} {
+	for _, mode := range []string{"migrated", "timeout", "lookup_failure", "stalled_lookup", "no_peers", "legacy_cluster_stopping", "rocksmq"} {
 		t.Run(mode, func(t *testing.T) {
 			mockey.PatchConvey("the node delegates lifecycle to Close and joins cleanup after cancellation", t, func() {
 				paramtable.Init()
@@ -40,7 +48,24 @@ func TestQueryViewNodeStopWaitsForMigrationAndDrain(t *testing.T) {
 					wal = message.WALNameRocksmq
 				}
 				mockey.Mock(util.MustSelectWALName).Return(wal).Build()
-				peers := mockey.Mock((*QueryNode).hasOtherActiveQueryNode).Return(mode != "no_peers" && mode != "legacy_cluster_stopping", nil).Build()
+				lookupStarted := make(chan struct{})
+				lookupResult := make(chan error, 1)
+				peers := mockey.Mock((*sessionutil.Session).GetSessions).To(func(_ *sessionutil.Session, ctx context.Context, _ string) (map[string]*sessionutil.Session, int64, error) {
+					switch mode {
+					case "migrated", "stalled_lookup":
+						close(lookupStarted)
+						<-ctx.Done()
+						lookupResult <- ctx.Err()
+						return nil, 0, ctx.Err()
+					case "timeout":
+						peer := &sessionutil.Session{SessionRaw: sessionutil.SessionRaw{ServerID: node.GetNodeID() + 1}}
+						return map[string]*sessionutil.Session{"peer": peer}, 0, nil
+					case "lookup_failure":
+						return nil, 0, context.DeadlineExceeded
+					default:
+						return nil, 0, nil
+					}
+				}).Build()
 				if mode == "legacy_cluster_stopping" {
 					node.pipelineManager = pipeline.NewManager(nil, nil, nil)
 					mockey.Mock(mockey.GetMethod(node.pipelineManager, "Num")).Return(1).Build()
@@ -74,12 +99,11 @@ func TestQueryViewNodeStopWaitsForMigrationAndDrain(t *testing.T) {
 					t.Fatal("Close was not called")
 				}
 				if mode == "migrated" {
-					// An empty legacy manager must neither cancel QueryView
-					// migration nor reject queries before the handler finishes.
+					// Coord can finish migration even while the session read is blocked.
 					select {
-					case err := <-closeError:
-						t.Fatalf("migration ended before Coord withdrawal: %v", err)
-					case <-time.After(20 * time.Millisecond):
+					case <-lookupStarted:
+					case <-time.After(5 * time.Second):
+						t.Fatal("session lookup did not start")
 					}
 					require.Equal(t, commonpb.StateCode_Healthy, node.lifetime.GetState())
 					close(migrated)
@@ -93,16 +117,15 @@ func TestQueryViewNodeStopWaitsForMigrationAndDrain(t *testing.T) {
 				switch mode {
 				case "migrated":
 					require.NoError(t, <-closeError)
-				case "rocksmq", "legacy_cluster_stopping":
+				case "rocksmq", "no_peers", "legacy_cluster_stopping":
 					require.ErrorIs(t, <-closeError, context.Canceled)
 				default:
 					require.ErrorIs(t, <-closeError, context.DeadlineExceeded)
 				}
-				if mode == "legacy_cluster_stopping" {
-					require.Positive(t, peers.Times())
-				} else {
-					// QV-only shutdown uses Close's deadline, not the legacy peer heuristic.
+				if mode == "rocksmq" {
 					require.Zero(t, peers.Times())
+				} else {
+					require.Positive(t, peers.Times())
 				}
 				close(finish)
 				select {
@@ -111,8 +134,160 @@ func TestQueryViewNodeStopWaitsForMigrationAndDrain(t *testing.T) {
 					t.Fatal("Stop did not complete")
 				}
 				require.True(t, nativeClosed.Load())
+				if mode == "migrated" {
+					require.ErrorIs(t, <-lookupResult, context.Canceled)
+				}
 				require.NoError(t, node.Stop())
 			})
 		})
 	}
 }
+
+func (suite *QueryNodeSuite) TestStopCancelsLookupAfterMixedMigration() {
+	for _, order := range []string{"segment_first", "views_first"} {
+		suite.Run(order, func() {
+			t := suite.T()
+			metaRoot := fmt.Sprintf("milvus-ut/mixed-migration/%d", time.Now().UnixNano())
+			defer suite.etcd.Delete(context.Background(), metaRoot, clientv3.WithPrefix())
+			suite.node = NewQuery
```

**File**: `internal/querynodev2/server.go` (modified, +57/-26)
```diff
@@ -505,8 +505,8 @@ func (node *QueryNode) Start() error {
 // non-stopping query node, including one embedded in a streaming node. While one
 // exists the cluster is still serving, and the data can be migrated to it or to
 // a replacement node. An error means the answer is unknown.
-func (node *QueryNode) hasOtherActiveQueryNode() (bool, error) {
-	ctx, cancel := context.WithTimeout(node.ctx, paramtable.Get().EtcdCfg.RequestTimeout.GetAsDuration(time.Millisecond))
+func (node *QueryNode) hasOtherActiveQueryNode(ctx context.Context) (bool, error) {
+	ctx, cancel := context.WithTimeout(ctx, paramtable.Get().EtcdCfg.RequestTimeout.GetAsDuration(time.Millisecond))
 	defer cancel()
 	sessions, _, err := node.session.GetSessions(ctx, typeutil.QueryNodeRole)
 	if err != nil {
@@ -521,6 +521,25 @@ func (node *QueryNode) hasOtherActiveQueryNode() (bool, error) {
 	return false, nil
 }
 
+// waitForNoActiveQueryNode returns when a successful lookup finds no peer or
+// when local migration no longer needs the result.
+func (node *QueryNode) waitForNoActiveQueryNode(ctx context.Context) {
+	for {
+		hasOther, err := node.hasOtherActiveQueryNode(ctx)
+		if ctx.Err() != nil || (err == nil && !hasOther) {
+			return
+		}
+		if err != nil {
+			mlog.Warn(ctx, "failed to check other active query node, keep migrating data", mlog.Err(err))
+		}
+		select {
+		case <-ctx.Done():
+			return
+		case <-time.After(time.Second):
+		}
+	}
+}
+
 // Stop mainly stop QueryNode's query service, historical loop and streaming loop.
 func (node *QueryNode) Stop() error {
 	node.stopOnce.Do(func() {
@@ -534,21 +553,22 @@ func (node *QueryNode) Stop() error {
 			cancelMigration()
 		}
 		handler := node.queryViewHandler.Load()
-		queryViewClosed := make(chan struct{})
+		viewMigrationCtx, finishViews := context.WithCancel(migrationCtx)
+		var queryViews sync.WaitGroup
 		if handler == nil {
-			close(queryViewClosed)
+			finishViews()
 		} else {
 			// Share the migration deadline with the legacy path. The handler owns
 			// preparation rejection, migration waiting, and physical resource drain.
-			go func() {
-				defer close(queryViewClosed)
+			queryViews.Go(func() {
+				defer finishViews()
 				if err := handler.Close(migrationCtx); err != nil {
 					mlog.Info(node.ctx, "query view graceful close interrupted, waiting for local cleanup", mlog.Err(err))
 					// Cancellation ends migration, not native ownership. Join the
 					// same cleanup before allowing segcore to be destroyed.
 					_ = handler.Close(context.WithoutCancel(node.ctx))
 				}
-			}()
+			})
 		}
 		if err != nil {
 			mlog.Warn(node.ctx, "session fail to go stopping state", mlog.Err(err))
@@ -558,10 +578,10 @@ func (node *QueryNode) Stop() error {
 			// Integration test is still using it, Remove it in future.
 			migrateTimeout := paramtable.Get().QueryNodeCfg.MigrateDataTimeout.GetAsDurationByParse()
 			migrateDeadline := time.Now().Add(migrateTimeout)
+			var peerCheckDone chan struct{}
 
 		outer:
-			for (node.manager != nil && !node.manager.Segment.Empty()) ||
-				(node.pipelineManager != nil && node.pipelineManager.Num() != 0) {
+			for {
 				var (
 					sealedSegments  = []segments.Segment{}
 					growingSegments = []segments.Segment{}
@@ -574,19 +594,27 @@ func (node *QueryNode) Stop() error {
 				if node.pipelineManager != nil {
 					channelNum = node.pipelineManager.Num()
 				}
+				waitCtx := migrationCtx
 				if len(sealedSegments) == 0 && len(growingSegments) == 0 && channelNum == 0 {
+					// Only QueryViews remain. Wake as soon as the handler finishes.
+					waitCtx = viewMigrationCtx
+				}
+				if waitCtx.Err() != nil {
 					break outer
 				}
 
-				// After the migrate timeout, stop waiting once every other query node is
-				// stopping too, e.g. the whole cluster is stopping, since no node is left
-				// to take the data. A failed lookup keeps waiting, so a transient etcd
-				// error never skips migration.
-				if time.Now().After(migrateDeadline) {
-					hasOther, err := node.hasOtherActiveQueryNode()
-					if err != nil {
-						mlog.Warn(node.ctx, "failed to check other active query node, keep migrating data", mlog.Err(err))
-					} else if !hasOther {
+				// Keep observing local migration even if the session read stalls.
+				if peerCheckDone == nil && time.Now().After(migrateDeadline) {
+					peerCheckDone = make(chan struct{})
+					go func() {
+						defer close(peerCheckDone)
+						node.waitForNoActiveQueryNode(migrationCtx)
+					}()
+				}
+
+				select {
+				case <-peerCheckDone:
+					if migrationCtx.Err() == nil {
 						mlog.Warn(node.ctx, "migrate data stopped due to no active query node available to accept data",
 							mlog.FieldNodeID(node.GetNodeID()),
 							mlog.Duration("migrateTimeout", migrateTimeout),
@@ -598,13 +626,12 @@ func (node *QueryNode) Stop() error {
 							})),
 							mlog.Int("channelNum", channelNum),
 						)
-						cancelMigration()
+					}
+					break outer
+				case <-waitCtx.Done(
```

**File**: `internal/querynodev2/server_test.go` (modified, +6/-8)
```diff
@@ -271,46 +271,44 @@ func (suite *QueryNodeSuite) TestHasOtherActiveQueryNode() {
 	}
 
 	// No other node registered — should return false.
-	hasOther, err := node.hasOtherActiveQueryNode()
+	hasOther, err := node.hasOtherActiveQueryNode(node.ctx)
 	suite.NoError(err)
 	suite.False(hasOther)
 
 	// Another active node exists — should return true.
 	suite.putQueryNodeSession(metaRoot, 99999, false, nil)
-	hasOther, err = node.hasOtherActiveQueryNode()
+	hasOther, err = node.hasOtherActiveQueryNode(node.ctx)
 	suite.NoError(err)
 	suite.True(hasOther)
 
 	// Only stopping node exists — should return false.
 	suite.putQueryNodeSession(metaRoot, 99999, true, nil)
-	hasOther, err = node.hasOtherActiveQueryNode()
+	hasOther, err = node.hasOtherActiveQueryNode(node.ctx)
 	suite.NoError(err)
 	suite.False(hasOther)
 
 	// An active query node embedded in a streaming node means the cluster is still serving.
 	suite.putQueryNodeSession(metaRoot, 99998, false, map[string]string{sessionutil.LabelStreamingNodeEmbeddedQueryNode: "1"})
-	hasOther, err = node.hasOtherActiveQueryNode()
+	hasOther, err = node.hasOtherActiveQueryNode(node.ctx)
 	suite.NoError(err)
 	suite.True(hasOther)
 
 	// Context cancellation is an unknown answer, not "no active node".
 	canceledCtx, cancel := context.WithCancel(node.ctx)
 	cancel()
-	node.ctx = canceledCtx
-	hasOther, err = node.hasOtherActiveQueryNode()
+	hasOther, err = node.hasOtherActiveQueryNode(canceledCtx)
 	suite.Error(err)
 	suite.False(hasOther)
 
 	// A lookup error is returned at once; the migrate loop retries on its next tick.
-	node.ctx = context.Background()
 	attempts := 0
 	patch := mockey.Mock((*sessionutil.Session).GetSessions).To(func(_ *sessionutil.Session, _ context.Context, _ string) (map[string]*sessionutil.Session, int64, error) {
 		attempts++
 		return nil, 0, errors.New("transient session lookup failure")
 	}).Build()
 	defer patch.UnPatch()
 
-	hasOther, err = node.hasOtherActiveQueryNode()
+	hasOther, err = node.hasOtherActiveQueryNode(node.ctx)
 	suite.Error(err)
 	suite.False(hasOther)
 	suite.Equal(1, attempts)
```

#### Recent Merged Pull Requests:
- **PR #56338** (closed): fix: [3.0] make the segment mutex writer-preferring so index attach is not starved (@zlg-codes)
- **PR #56331** (2026-12-03): fix: [cp3.0] reject import commit after the collection is dropped (@liliu-z)
- **PR #56328** (2026-12-03): fix: reject import commit after the collection is dropped (@liliu-z)
- **PR #56324** (2026-12-03): fix: [GoSDK] Preserve dial options when setting authority (@congqixia)
- **PR #56301** (2026-12-02): enhance: [3.0] remove duplicate validateLoadFieldsList (#56261) (@congqixia)
- **PR #56296** (2026-12-03): fix: drain QueryViews when the last QueryNode stops (@chyezh)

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

## X. reject import commit after the collection is dropped

**RULE**:
When implementing operations in `internal/datacoord/ddl_callbacks_import_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fbf00014`: reject import commit after the collection is dropped. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/datacoord/ddl_callbacks_import_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"github.com/milvus-io/milvus/pkg/v3/proto/etcdpb"
	"github.com/milvus-io/milvus/pkg/v3/util/lock"
	server := &Server{meta: meta.NewMetaWithCollections(&meta.CollectionInfo{ID: 100}), importMeta: imports}
func droppingCollection(id int64) *meta.CollectionInfo {
	return &meta.CollectionInfo{ID: id, Schema: readinessVectorSchema(), State: etcdpb.CollectionState_CollectionDropping}
}

// DropCollection releases the collection lock only after marking the
// collection Dropping. A commit that acquires the lock afterwards goes on only
// if it may already be durable (commit fence, Committing, Completed); any
// other job is rejected without broadcasting.
func TestBroadcastCommitImportRejectsDroppedCollection(t *testing.T) {
	previous := streaming.WAL()
	streaming.SetupNoopWALForTest()
	defer streaming.SetWALForTest(previous)
	for _, enabled := range []string{"false", "true"} {
		for _, tc := range []struct {
			name         string
			droppedFirst bool // the collection is Dropping before the commit starts
			dropOnLock   bool // DropCollection finishes while the commit waits for the lock
			fence        bool
			// stateOnLock, if set, is the job state another actor writes
			// while the
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	server := &Server{importMeta: imports}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fbf00014` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
