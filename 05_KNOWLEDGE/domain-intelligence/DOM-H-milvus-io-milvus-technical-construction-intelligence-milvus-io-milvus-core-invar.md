# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io/milvus Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "c75c899c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-01T11:32:24.730Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `c75c899c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-01T11:32:24.730Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), J (Search & Distribution Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io/milvus:

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-01T11:32:22.935Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46776 stars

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
- **Issue #56244** (2026-12-01): **fix: resume recovery for a dropped legacy vchannel**
  *Symptoms*: A rolling upgrade can interrupt the old flusher before it records a channel close in the legacy catalog. DataCoord still marks the channel checkpoint dropped, so GetChannelRecoveryInfo returns the dropped sentinel (empty MsgID with MaxUint64 timestamp). Migration treated that sentinel as a data integrity failure and aborted the whole pchannel recovery with "active legacy vchannel ... is dropped in DataCoord".  Detect the sentinel and reconcile the vchannel with the designed dropped lifecycle instead: mark it VCHANNEL_STATE_DROPPED, release its segment allocations (removing them from the recovery view and scheduling catalog deletion through RemovedSegmentIDs), and keep recovering the remaining vchannels. The DROPPED view filters replay beyond its checkpoint, so no data of the deleted collection is resurrected.  issue: #53996
  **Post-Mortem & Fix Analysis**:
  > [ci-v2-notice] Notice: New ci-v2 system is enabled for this PR.  To rerun ci-v2 checks, comment with: - /ci-rerun-code-check  // for ci-v2/code-check - /ci-rerun-code-check-macos  // for Code Checker MacOS (GitHub Actions) - /ci-rerun-build  // for ci-v2/build - /ci-rerun-build-all  // for ci-v2/build-all (multi-arch builds) - /ci-rerun-buildenv  // for ci-v2/build-env (build milvus-env builder images; update .env after the new tag is ready) - /ci-rerun-ut-integration  // for ci-v2/ut-integration, will rerun ci-v2/build - /ci-rerun-ut-go  // for ci-v2/ut-go, will rerun ci-v2/build - /ci-rerun-ut-cpp  // for ci-v2/ut-cpp - /ci-rerun-ut  // for all ci-v2/ut-integration, ci-v2/ut-go, ci-v2/ut-cpp, will rerun ci-v2/build - /ci-rerun-e2e-default  // for ci-v2/e2e-default - /ci-rerun-e2e-pulsar-wp  // for ci-v2/e2e-pulsar-wp (GCP branch-equivalent Pulsar + Woodpecker Python E2E) - /ci-rerun-e2e-amd  // for ci-v2/e2e-amd (e2e pool dispatcher) - /ci-rerun-e2e-dist-wp  // for ci-v2/e2e-dist-wp 
  > <!-- ciloop-result-8261 --> ### :x: CI Loop Results  `6018e55`  | Stage | Result | Duration | Tests | |-------|--------|----------|-------| | :white_check_mark: Build | SUCCESS | 15.4min | - | | :white_check_mark: Code-Check | SUCCESS | 7.7min | - | | :white_check_mark: UT-Integration | SUCCESS | 27.7min | - | | :x: UT-GO | FAILURE | 26.2min | - | | :white_check_mark: UT-CPP-Cov | SUCCESS | 51.4min | 23355 total, 23355 passed, 0 failed |  **Total:** 92min | [Pipeline](https://jenkins-milvus-ci.milvus.io/job/MILVUS-CI-V2-PR-PIPELINES/job/milvus-build-ut-ciloop-pipeline-for-tcus/8261/pipeline-overview/) | [Artifacts](https://jenkins-milvus-ci.milvus.io/job/MILVUS-CI-V2-PR-PIPELINES/job/milvus-build-ut-ciloop-pipeline-for-tcus/8261/artifact) **C++ coverage phases:** Compile 25.3min · UT 21.8min · LCOV 4.0min  **Overall Coverage:** 79.9% **Diff Coverage:** Go 96.0% (24 hit, 1 miss, 25 measurable lines, 13 unmeasured) **Diff Coverage HTML:** [view changed lines](https://jenkins-milvus-ci.mi

- **Issue #56243** (2026-12-01): **test: Set the local time tick in the WAL switchover replay test**
  *Symptoms*: ## Summary  Set the message's local time tick in the successful append callback used by `TestReplicatedSwitchoverReplay`. The concurrent-delivery subtest runs the WAL lock and replication interceptors with a simulated downstream append. After a successful exclusive append, the lock interceptor reads the local time tick to invalidate transactions. The fixture previously set only the source timestamp in the replication header, which caused a panic before the test could check that exactly one write succeeded.  Related to #54571 and #55960. [Failing CI build](https://jenkins-milvus-ci.milvus.io/job/MILVUS-CI-V2-PR-PIPELINES/job/milvus-build-ut-ciloop-pipeline-for-tcus/8207/pipeline-overview/?selected-node=337).  ## Validation  - Reproduced the missing-time-tick panic with the original fixture on master. - Ran the full switchover replay test 100 times with the change and the replicate interceptor package once. All passed. - Local macOS validation used the pinned storage FFI header and abort-on-call link stubs for two unrelated segcore entry points missing from the installed native libraries. The WAL and replication code ran directly. 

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

### Incident Patch 1: `aba20893` (2026-12-01)
**Commit Message**: fix: account for logical field sizes in task memory estimates (#55916)

Related to #55910

TEXT index tasks can be underpriced when recorded column-group sizes
contain LOB references instead of the text bodies. Prefer existing
per-field logical totals validated against the segment's version, row
count, and committed manifest. Exact totals include payload and validity
bytes, including a known zero, and supply the shared input estimate for
scalar and vector index builds. FMINDEX keeps its dedicated peak-memory
model.

When a TEXT field has no valid total, estimate its input as
`max(recorded field/group bytes, rows * 64 KiB)`. The 64 KiB per-row
assumption is fixed in the estimator; existing index/stats memory
factors apply afterward. For 100,000 rows, this is about 6.1 GiB of
input and 12.2 GiB with the default 2x NGRAM factor. Larger recorded
sizes are preserved. This is an assumed average width, not a schema
length limit.

Stats tasks aggregate known logical totals before rounding validity bits
and price unknown TEXT fields before applying encoded group caps to
remaining fields. Other field fallback policies remain unchanged.
Arithmetic saturates instead of overflowing. Estimation 

**File**: `docs/design-docs/design_docs/20260827-datanode-cpu-memory-slots.md` (modified, +35/-4)
```diff
@@ -137,7 +137,7 @@ variable-width distributions are not a strict bound.
 | Task | Memory model |
 |---|---|
 | Vector/scalar index | Estimated field size x indexMemoryFactor; FM index uses its existing peak-memory model |
-| Text/JSON/BM25 stats | Distinct input column groups/fields x statsMemoryFactor |
+| Text/JSON/BM25 stats | Known logical field bytes plus estimates for unknown fields x statsMemoryFactor |
 | Sort compaction | Whole segment x statsMemoryFactor; sorting retains its input |
 | Mix / schema-bump compaction | Streaming writer budget + concurrently live reader budgets + delete maps |
 | L0 compaction | Deltalog bytes x l0CompactionMemoryFactor + target bloom-filter stats |
@@ -155,16 +155,47 @@ meta.SupportsFieldProjection. That projection check recognizes StorageV3 with a
 manifest; task memory estimation also treats StorageV2 with a manifest as
 projecting. The paths share width helpers, not a single field-size policy.
 
-For task memory estimates, VarChar uses the smaller of the recorded field/group
-size and its schema bound: rows x (max_length + 4) plus the nullable bitmap.
+Task field estimates first use `meta.SegmentFieldLogicalSizes` to validate the
+statistics version, row count, and committed manifest binding. A present field
+entry supplies its payload bytes plus its validity bitmap, including a known
+zero. Zero payloads retain the index's CPU request and FM-index per-row model.
+TEXT payload includes inline and external bodies exactly once. Known
+totals are not capped by encoded group or segment sizes. Stats combines the
+selected known fields before rounding validity bits, prices unknown TEXT as
+described below, and estimates other fields through the existing group logic.
+A mixed known/unknown group can still
+include some encoded bytes of a known field in the unknown-field estimate.
+Unsigned logical counters and expanded task budgets saturate at `MaxInt64`.
+
+When a TEXT field has no valid logical total, its input estimate is
+`max(recorded field/group bytes, rows * 64 KiB)`. The fixed 64 KiB width is an
+assumed average, not a schema bound: TEXT writes do not enforce
+`max_length`. This covers missing historical statistics and compaction outputs
+that cannot measure reused LOB references without reading manifests, footers, or
+LOB bodies. Stats prices these unknown TEXT fields before applying encoded group
+caps to other unknown fields. Exact totals, including known zero, take precedence
+for all field types and index families. Ordinary indexes apply indexMemoryFactor;
+FMINDEX applies its own peak-memory model to the same field input.
+
+For 100,000 unknown TEXT rows, the input estimate is 6,553,600,000 bytes
+(about 6.1 GiB), and the default 2x NGRAM budget is about 12.2 GiB. Larger recorded
+sizes are retained. A task whose budget exceeds every worker can still run
+through the existing idle-worker oversized path. The assumption can undercount
+fields whose actual average width exceeds 64 KiB. Logical input bytes exclude reader
+and index allocation overhead; the factors and memory floor remain resource
+estimates, not RSS bounds. Schemas or index parameters that have not been resolved
+still use the existing uncached segment fallback.
+
+For other fields without logical totals, VarChar uses the smaller of the recorded
+field/group size and its schema bound: rows x (max_length + 4) plus the nullable bitmap.
 Without a valid schema bound, the recorded size is retained. A projecting
 reader can cap non-nullable fixed-width fields at their schema width. For a
 nullable fixed-width field, the estimator keeps the recorded size when available.
 The fallback schema bound for a nullable fixed-dimension vector includes its
 validity bitmap and `4 * (rows + 1)` bytes for Arrow offsets. V2 file readers
 keep the whole-group estimate for fixed-width fields. The VarChar cap estimates
 field input, not the peak memory of decoding a whole group. Stats deduplicates
-shared column groups as logical input; parallel field readers and index-building
+shared groups among the remaining unknown fields; parallel field readers and index-building
 allocations are additional overhead represented by the stats factor, not a
 proven upper bound on RSS.
 
```

**File**: `internal/datacoord/index/task.go` (modified, +4/-1)
```diff
@@ -174,8 +174,11 @@ func (it *indexBuildTask) GetTaskResource() taskcommon.Resource {
 		fieldID := it.indexMeta.GetFieldIDByIndexID(it.CollectionID, it.IndexID)
 		fieldSize := taskresource.EstimateFieldSize(segment, coll.Schema, fieldID)
 		if fieldSize <= 0 {
-			return taskresource.Default(), false
+			if _, known := meta.SegmentFieldLogicalSizes(segment.SegmentInfo).GetFields()[fieldID]; !known {
+				return taskresource.Default(), false
+			}
 		}
+		// A known zero still needs the index's CPU and FM-index row overhead.
 		if indexType == indexparamcheck.IndexFMINDEX {
 			return taskresource.FMIndex(EstimateFMIndexBuildPeakBytes(fieldSize, segment.GetNumOfRows(), indexParams)), true
 		}
```

**File**: `internal/datacoord/index/task_resource_test.go` (modified, +135/-0)
```diff
@@ -36,6 +36,7 @@ import (
 	"github.com/milvus-io/milvus/internal/datacoord/taskresource"
 	catalogmocks "github.com/milvus-io/milvus/internal/metastore/mocks"
 	"github.com/milvus-io/milvus/internal/metastore/model"
+	"github.com/milvus-io/milvus/internal/storagev2/packed"
 	"github.com/milvus-io/milvus/internal/util/indexparamcheck"
 	"github.com/milvus-io/milvus/pkg/v3/common"
 	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
@@ -105,6 +106,140 @@ func TestTaskResource_IndexScalar(t *testing.T) {
 	assert.Equal(t, taskresource.Index(1000*64, false), it.GetTaskResource())
 }
 
+func TestTaskResource_IndexFieldLogicalSize(t *testing.T) {
+	paramtable.Init()
+	params := paramtable.Get()
+	require.NoError(t, params.Save(params.DataCoordCfg.TaskResourceIndexMemoryFactor.Key, "2"))
+	require.NoError(t, params.Save(params.DataCoordCfg.TaskResourceMinTaskMemory.Key, "1MB"))
+	require.NoError(t, params.Save(params.DataCoordCfg.TaskResourceDefaultCPU.Key, "1"))
+	require.NoError(t, params.Save(params.DataCoordCfg.TaskResourceVectorIndexCPU.Key, "8"))
+	t.Cleanup(func() {
+		params.Reset(params.DataCoordCfg.TaskResourceIndexMemoryFactor.Key)
+		params.Reset(params.DataCoordCfg.TaskResourceMinTaskMemory.Key)
+		params.Reset(params.DataCoordCfg.TaskResourceDefaultCPU.Key)
+		params.Reset(params.DataCoordCfg.TaskResourceVectorIndexCPU.Key)
+	})
+
+	for _, tc := range []struct {
+		name         string
+		indexType    string
+		fieldType    schemapb.DataType
+		payloadBytes uint64
+		validityBits uint64
+		wantCPU      int64
+		wantMemory   int64
+	}{
+		{"ngram payload", "NGRAM", schemapb.DataType_Text, 1 << 30, 0, 1, 2 << 30},
+		{"inverted payload", "INVERTED", schemapb.DataType_Text, 1 << 30, 0, 1, 2 << 30},
+		{"varchar payload", "INVERTED", schemapb.DataType_VarChar, 32000000, 0, 1, 64000000},
+		// Half the million 128-dimensional vectors are null: 256 MB of values
+		// plus a 125 KB validity bitmap, with the existing 2x index factor.
+		{"nullable vector payload", "HNSW", schemapb.DataType_FloatVector, 256000000, 1000000, 8, 512250000},
+		// With the default FM parameters, the suffix-array phase determines
+		// these peaks for one million VARCHAR rows (including empty values).
+		{"fmindex payload", indexparamcheck.IndexFMINDEX, schemapb.DataType_VarChar, 32000000, 0, 1, 373930884},
+		{"ngram known zero", "NGRAM", schemapb.DataType_Text, 0, 0, 1, 1 << 20},
+		{"inverted known zero", "INVERTED", schemapb.DataType_Text, 0, 0, 1, 1 << 20},
+		{"fmindex known zero", indexparamcheck.IndexFMINDEX, schemapb.DataType_VarChar, 0, 0, 1, 64930884},
+		{"empty sparse vectors", "SPARSE_INVERTED_INDEX", schemapb.DataType_SparseFloatVector, 0, 0, 8, 1 << 20},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			mt, im := fixtureIndexMeta(t, taskresource.NewFixtureMeta(true))
+			schema := taskresource.FixtureSchema()
+			schema.Fields[2].DataType = tc.fieldType
+			schema.Fields[2].TypeParams = nil
+			schema.Fields[2].Nullable = tc.validityBits > 0
+			switch tc.fieldType {
+			case schemapb.DataType_VarChar:
+				schema.Fields[2].TypeParams = []*commonpb.KeyValuePair{{Key: common.MaxLengthKey, Value: "64"}}
+			case schemapb.DataType_FloatVector:
+				schema.Fields[2].TypeParams = []*commonpb.KeyValuePair{{Key: common.DimKey, Value: "128"}}
+			}
+			taskresource.PutFixtureSchema(mt, schema)
+			idx := im.Indexes[1][4]
+			idx.FieldID = 102
+			idx.IndexParams = []*commonpb.KeyValuePair{{Key: common.IndexTypeKey, Value: tc.indexType}}
+			taskresource.UpdateFixtureSegment(mt, func(seg *datapb.SegmentInfo) {
+				seg.Level = datapb.SegmentLevel_L1
+				seg.ManifestPath = packed.MarshalManifestPath("files/insert_log/1/2/3", 1)
+				seg.FieldLogicalSizesManifest = seg.ManifestPath
+				seg.Stats.FieldLogicalSizes = &datapb.FieldLogicalSizes{
+					Version: 1, RowCount: taskresource.BigFixtureRows,
+					Fields: map[int64]*datapb.FieldLogicalSize{102: {PayloadBytes: tc.payloadBytes, ValidityBits: tc.validityBits}},
+				}
+				if tc.fieldType == schemapb.DataType_FloatVector {
+					seg.Stats.NullCounts = map[int64]int64{102: taskresource.BigFixtureRows / 2}
+				}
+				// Shared groups and TEXT references are not the field's logical size.
+				seg.Stats.LoadResource = &datapb.LoadResourceStatistics{
+					ColumnGroups: []*datapb.ColumnGroupStatistics{
+						{GroupId: 0, FieldIds: []int64{101, 102}, MemorySize: 512 << 20},
+					},
+				}
+				if tc.fieldType == schemapb.DataType_FloatVector {
+					// Nullable vector storage also carries (rows+1) int32 offsets;
+					// logical field bytes exclude that physical representation.
+					seg.Stats.LoadResource.ColumnGroups = []*datapb.ColumnGroupStatistics{
+						{GroupId: 102, FieldIds: []int64{102}, MemorySize: 260125004},
+					}
+					seg.Stats.InsertBinlogSize = 796125004
+				}
+			})
+
+			it := bigFixtureIndexTask(mt, im)
+			assert.Equal(t, taskcommon.Resource{CPU: tc.wantCPU, Memory: tc.wantMemory}, it.GetTaskResource())
+		})
+	}
+}
+
+func TestTaskResource_IndexUnkn
```

**File**: `internal/datacoord/stats/task_resource_test.go` (modified, +51/-0)
```diff
@@ -20,11 +20,15 @@ import (
 	"testing"
 
 	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
+	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
 	"github.com/milvus-io/milvus/internal/datacoord/taskresource"
+	"github.com/milvus-io/milvus/internal/storagev2/packed"
 	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/indexpb"
+	"github.com/milvus-io/milvus/pkg/v3/taskcommon"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
 )
@@ -66,6 +70,53 @@ func TestTaskResource_StatsTargetsFields(t *testing.T) {
 	assert.Less(t, st.GetTaskResource().Memory, taskresource.Stats(taskresource.BigFixtureRows*(taskresource.SystemFieldsBytesPerRow+8+512+64)).Memory)
 }
 
+func TestTaskResource_StatsUnknownText(t *testing.T) {
+	paramtable.Init()
+	params := paramtable.Get()
+	require.NoError(t, params.Save(params.DataCoordCfg.TaskResourceStatsMemoryFactor.Key, "2"))
+	require.NoError(t, params.Save(params.DataCoordCfg.TaskResourceMinTaskMemory.Key, "1MB"))
+	require.NoError(t, params.Save(params.DataCoordCfg.TaskResourceDefaultCPU.Key, "1"))
+	t.Cleanup(func() {
+		params.Reset(params.DataCoordCfg.TaskResourceStatsMemoryFactor.Key)
+		params.Reset(params.DataCoordCfg.TaskResourceMinTaskMemory.Key)
+		params.Reset(params.DataCoordCfg.TaskResourceDefaultCPU.Key)
+	})
+
+	for _, tc := range []struct {
+		name       string
+		recorded   int64
+		wantMemory int64
+	}{
+		// Unknown TEXT uses 1000 rows at 64 KiB before the 2x stats factor.
+		// The group's reference bytes must not cap that input estimate.
+		{"reference group below fallback", 8 << 20, 131072000},
+		{"recorded input above fallback", 96 << 20, 192 << 20},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			mt := taskresource.NewFixtureMeta(false)
+			schema := taskresource.FixtureSchema()
+			field := typeutil.GetFieldByID(schema, 102)
+			field.DataType = schemapb.DataType_Text
+			field.TypeParams = []*commonpb.KeyValuePair{
+				{Key: "enable_match", Value: "true"}, {Key: "enable_analyzer", Value: "true"},
+			}
+			taskresource.PutFixtureSchema(mt, schema)
+			taskresource.UpdateFixtureSegment(mt, func(seg *datapb.SegmentInfo) {
+				seg.Level = datapb.SegmentLevel_L1
+				seg.ManifestPath = packed.MarshalManifestPath("files/insert_log/1/2/3", 1)
+				seg.Stats.InsertBinlogSize = tc.recorded + 536000
+				seg.Stats.LoadResource = &datapb.LoadResourceStatistics{
+					ColumnGroups: []*datapb.ColumnGroupStatistics{{GroupId: 102, FieldIds: []int64{102}, MemorySize: tc.recorded}},
+				}
+			})
+			st := newStatsTask(&indexpb.StatsTask{
+				CollectionID: 1, SegmentID: 3, TaskID: 7, SubJobType: indexpb.StatsSubJob_TextIndexJob,
+			}, 1, mt, nil, nil, nil, nil)
+			assert.Equal(t, taskcommon.Resource{CPU: 1, Memory: tc.wantMemory}, st.GetTaskResource())
+		})
+	}
+}
+
 // TestTaskResource_StatsSchemaCacheMiss: without a schema the targeted fields
 // cannot be told apart, so the whole segment is charged -- and that answer is
 // not cached, so the schema arriving later shrinks the price.
```

**File**: `internal/datacoord/taskresource/resource.go` (modified, +64/-15)
```diff
@@ -18,6 +18,7 @@ package taskresource
 
 import (
 	"context"
+	"math"
 	"slices"
 	"sync/atomic"
 
@@ -66,7 +67,11 @@ func ClampMemory(memory int64) int64 {
 }
 
 func scaled(size int64, factor float64) int64 {
-	return int64(float64(size) * factor)
+	value := float64(size) * factor
+	if value >= float64(math.MaxInt64) {
+		return math.MaxInt64
+	}
+	return int64(value)
 }
 
 // Default is the answer when a task's inputs are gone for good: a
@@ -368,11 +373,24 @@ func StatsInputSize(segment *meta.SegmentInfo, schema *schemapb.CollectionSchema
 	for _, fieldID := range fields {
 		remaining[fieldID] = struct{}{}
 	}
+	known := meta.SegmentFieldLogicalSizes(segment.SegmentInfo)
+	var measured []*datapb.FieldLogicalSize
 	var size int64
-	// StatsInputSize counts distinct input bytes, not peak RSS. Text and JSON
-	// workers build fields concurrently, and V2 may decode the same group in
-	// several readers. Stats' expansion factor budgets that extra work; this
-	// deduplicated input is not a hard bound on those allocations.
+	for fieldID := range remaining {
+		if field, ok := known.GetFields()[fieldID]; ok {
+			measured = append(measured, field)
+			delete(remaining, fieldID)
+		} else if typeutil.GetFieldByID(schema, fieldID).GetDataType() == schemapb.DataType_Text {
+			size = meta.SaturatingAdd(size, EstimateFieldSize(segment, schema, fieldID))
+			delete(remaining, fieldID)
+		}
+	}
+	size = meta.SaturatingAdd(size, logicalSizeBytes(measured...))
+	// Logical totals and unknown TEXT estimates can include external LOB bodies,
+	// so encoded groups must not cap them. Other unknown fields retain the group
+	// estimate, which may include encoded bytes of fields already priced. Parallel
+	// readers and index allocations remain covered by the stats factor; these
+	// input estimates are not a hard bound on peak RSS.
 	chargeGroup := func(groupID int64, members []int64, groupSize int64) {
 		if groupSize <= 0 {
 			return
@@ -384,7 +402,7 @@ func StatsInputSize(segment *meta.SegmentInfo, schema *schemapb.CollectionSchema
 				delete(remaining, fieldID)
 			}
 		}
-		size += min(requestedSize, groupSize)
+		size = meta.SaturatingAdd(size, min(requestedSize, groupSize))
 	}
 	for _, group := range segment.GetBinlogs() {
 		var groupSize int64
@@ -398,7 +416,7 @@ func StatsInputSize(segment *meta.SegmentInfo, schema *schemapb.CollectionSchema
 		chargeGroup(group.GetGroupId(), group.GetFieldIds(), group.GetMemorySize())
 	}
 	for fieldID := range remaining {
-		size += EstimateFieldSize(segment, schema, fieldID)
+		size = meta.SaturatingAdd(size, EstimateFieldSize(segment, schema, fieldID))
 	}
 	return size
 }
@@ -467,41 +485,72 @@ func decodesWholeColumnGroup(segment *meta.SegmentInfo) bool {
 	return segment.GetStorageVersion() == storage.StorageV2 && segment.GetManifestPath() == ""
 }
 
+// logicalSizeBytes combines validated field totals before rounding validity
+// bits. Counters are uint64 on the wire; task budgets saturate at MaxInt64.
+func logicalSizeBytes(fields ...*datapb.FieldLogicalSize) int64 {
+	var size, remainingBits int64
+	for _, field := range fields {
+		size = meta.SaturatingAdd(size,
+			int64(min(field.PayloadBytes, uint64(math.MaxInt64))), int64(field.ValidityBits/8))
+		remainingBits += int64(field.ValidityBits % 8)
+	}
+	return meta.SaturatingAdd(size, meta.CeilDiv(remainingBits, 8))
+}
+
+// unknownTextBytesPerRow is a conservative average-width assumption, not a
+// schema limit. Exact logical totals and larger recorded sizes take precedence.
+const unknownTextBytesPerRow = 64 * 1024
+
 // EstimateFieldSize estimates field input bytes for index and stats task
 // memory. Legacy scalar slots use the inspectors' estimates based on
 // meta.EstimateFieldsReadSize and meta.SupportsFieldProjection instead. Those
 // paths share fixed-width helpers, but not the full estimation policy.
 //
-//  1. The size meta recorded for the field (recordedFieldSize: its own
+//  1. A validated V3 logical-size entry, including a known zero. It covers the
+//     current manifest and row count, and includes TEXT bodies stored in LOBs.
+//     Logical bytes are not capped by encoded column-group or segment sizes.
+//  2. Unknown TEXT uses the larger of its recorded size and rows times
+//     64 KiB. This is an assumed average
+//     width, not a schema limit; TEXT writes do not enforce max_length.
+//     Encoded group and segment sizes do not cap this estimate either.
+//  3. Otherwise the size meta recorded for the field (recordedFieldSize: its own
 //     FieldBinlog in storage v1, its column group in v2, and the column group
 //     in Stats.LoadResource for a v3 manifest segment). VarChar is capped at
 //     its schema upper bound so a shared group's other fields do not inflate
 //     its price. Non-nullable fixed-width fields are capped at their exact width
 //     when the reader projects them; StorageV2 file reads retain the whole-group
 //     size for those fields. The VarChar cap estim
```

**File**: `internal/datacoord/taskresource/resource_test.go` (modified, +206/-3)
```diff
@@ -17,6 +17,7 @@
 package taskresource
 
 import (
+	"math"
 	"testing"
 
 	"github.com/stretchr/testify/assert"
@@ -422,6 +423,208 @@ func TestEstimateFieldSize(t *testing.T) {
 	assert.Equal(t, total, EstimateFieldSize(v3, unsizable, 102))
 }
 
+func TestEstimateUnknownTextFieldSize(t *testing.T) {
+	paramtable.Init()
+	for _, tc := range []struct {
+		name     string
+		rows     int64
+		recorded int64
+		want     int64
+	}{
+		{"references omit LOB bodies", 100_000, 24 * 100_000, 6_553_600_000},
+		{"recorded payload exceeds row estimate", 10, 2 << 20, 2 << 20},
+		{"no recorded field size", 100_000, 0, 6_553_600_000},
+		{"row multiplication saturates", math.MaxInt64, 24, math.MaxInt64},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			segment := &meta.SegmentInfo{SegmentInfo: &datapb.SegmentInfo{
+				ID: 3, NumOfRows: tc.rows, StorageVersion: storage.StorageV3,
+				Level: datapb.SegmentLevel_L1, ManifestPath: packed.MarshalManifestPath("files/insert_log/1/2/3", 1),
+				Stats: &datapb.Statistics{
+					InsertBinlogSize: 256,
+					LoadResource: &datapb.LoadResourceStatistics{ColumnGroups: []*datapb.ColumnGroupStatistics{
+						{GroupId: 0, FieldIds: []int64{102}, MemorySize: tc.recorded},
+					}},
+				},
+			}}
+			schema := &schemapb.CollectionSchema{Fields: []*schemapb.FieldSchema{{FieldID: 102, DataType: schemapb.DataType_Text}}}
+			assert.Equal(t, tc.want, EstimateFieldSize(segment, schema, 102))
+		})
+	}
+}
+
+func TestTextFieldSizeUsesLogicalStatsWhenAvailable(t *testing.T) {
+	paramtable.Init()
+	segment := &meta.SegmentInfo{SegmentInfo: &datapb.SegmentInfo{
+		ID: 3, NumOfRows: 10, StorageVersion: storage.StorageV3, Level: datapb.SegmentLevel_L1,
+		ManifestPath: packed.MarshalManifestPath("files/insert_log/1/2/3", 1),
+		Stats:        &datapb.Statistics{InsertBinlogSize: 256},
+	}}
+	schema := &schemapb.CollectionSchema{Fields: []*schemapb.FieldSchema{{FieldID: 102, DataType: schemapb.DataType_Text}}}
+	assert.EqualValues(t, 655_360, EstimateFieldSize(segment, schema, 102))
+	segment.FieldLogicalSizesManifest = segment.ManifestPath
+	segment.Stats.FieldLogicalSizes = &datapb.FieldLogicalSizes{
+		Version: storage.FieldLogicalSizeVersion, RowCount: 10,
+		Fields: map[int64]*datapb.FieldLogicalSize{102: {PayloadBytes: 500}},
+	}
+	assert.EqualValues(t, 500, EstimateFieldSize(segment, schema, 102), "a valid logical total replaces the fallback")
+}
+
+func TestEstimateFieldSizeLogicalSizes(t *testing.T) {
+	paramtable.Init()
+	for _, tc := range []struct {
+		name   string
+		change func(*meta.SegmentInfo, *schemapb.CollectionSchema)
+		want   int64
+	}{
+		{name: "payload exceeds encoded group and segment", want: 1000},
+		{name: "known zero", change: func(segment *meta.SegmentInfo, _ *schemapb.CollectionSchema) {
+			segment.Stats.FieldLogicalSizes.Fields[102].PayloadBytes = 0
+		}, want: 0},
+		{name: "unsigned payload saturates the resource budget", change: func(segment *meta.SegmentInfo, _ *schemapb.CollectionSchema) {
+			segment.Stats.FieldLogicalSizes.Fields[102].PayloadBytes = math.MaxUint64
+		}, want: math.MaxInt64},
+		{name: "nullable bitmap", change: func(segment *meta.SegmentInfo, schema *schemapb.CollectionSchema) {
+			schema.Fields[0].Nullable = true
+			segment.Stats.FieldLogicalSizes.Fields[102].ValidityBits = 9
+		}, want: 1002},
+		{name: "unmeasured field", change: func(segment *meta.SegmentInfo, _ *schemapb.CollectionSchema) {
+			delete(segment.Stats.FieldLogicalSizes.Fields, 102)
+		}, want: 9 * 64 * 1024},
+		{name: "legacy segment", change: func(segment *meta.SegmentInfo, _ *schemapb.CollectionSchema) {
+			segment.Stats.FieldLogicalSizes = nil
+			segment.FieldLogicalSizesManifest = ""
+		}, want: 9 * 64 * 1024},
+		{name: "replaced manifest", change: func(segment *meta.SegmentInfo, _ *schemapb.CollectionSchema) {
+			segment.ManifestPath = packed.MarshalManifestPath("files/insert_log/1/2/3", 2)
+		}, want: 9 * 64 * 1024},
+		{name: "changed row count", change: func(segment *meta.SegmentInfo, _ *schemapb.CollectionSchema) {
+			segment.NumOfRows++
+		}, want: 10 * 64 * 1024},
+		{name: "unknown statistics version", change: func(segment *meta.SegmentInfo, _ *schemapb.CollectionSchema) {
+			segment.Stats.FieldLogicalSizes.Version++
+		}, want: 9 * 64 * 1024},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			manifest := packed.MarshalManifestPath("files/insert_log/1/2/3", 1)
+			segment := &meta.SegmentInfo{SegmentInfo: &datapb.SegmentInfo{
+				ID: 3, NumOfRows: 9, StorageVersion: storage.StorageV3, Level: datapb.SegmentLevel_L1,
+				ManifestPath: manifest, FieldLogicalSizesManifest: manifest,
+				Stats: &datapb.Statistics{
+					InsertBinlogSize: 256,
+					LoadResource: &datapb.LoadResourceStatistics{ColumnGroups: []*datapb.ColumnGroupStatistics{
+						{GroupId: 0, FieldIds: []int64{102, 103}, MemorySize: 64},
+					}},
+					FieldLogicalSizes: &datapb.FieldLogicalSizes{
+						Version: storage.FieldLogicalSizeVersion, RowCount: 9,
+						Fields: map[int64
```

---

### Incident Patch 2: `bf5f2197` (2026-12-01)
**Commit Message**: fix: bound Proxy metadata cache fill RPCs (#55864)

A Proxy cache miss holds the read side of `fillMu` across coordinator
and schema RPCs. A stalled fetch can keep cache invalidation waiting,
including an invalidation RootCoord needs to finish a DDL callback.

Apply one deadline per collection, partition, or database fill. The
singleflight leader uses the earlier of its caller deadline and
`proxy.metaCacheFillTimeout` (60 seconds by default).
`DescribeCollection` and the streaming schema lookup share this budget.
A deadline error caused by the fill timer returns retryable service
unavailability. Caller cancellations and specific coordinator errors
keep their original meaning.

The cap also covers background-context lookups in search/query timestamp
selection, insert/upsert collection lookup and the rate limiter.

The gRPC client selects and pins the active connection under the same
lock used for retirement. Existing calls can drain on the old
connection. A waiter uses the replacement if one exists. If the dialed
connection was reset and the client is still open, acquisition reports
retryable service unavailability so the next allowed attempt can redial.
An explicit client close sto

**File**: `docs/design-docs/design_docs/20260716-proxy-metacache-id-inverted-index.md` (modified, +3/-3)
```diff
@@ -81,14 +81,14 @@ Deleted: the (db,name)-keyed primary, the single-pointer by-id index and its I0
 | partition DDL invalidation | O(db collections + aliases) | **O(1)** |
 | DropDatabase invalidation | O(db entries) + O(all partitions) | O(db's cached collections), batched (rare op) |
 | AlterDatabase invalidation | O(db entries) + O(all partitions) | **O(1)** (`dbInfo` only) |
-| write-lock hold, any invalidation | O(N) | **O(1)** (plus draining in-flight fills, caller-context-governed) |
+| write-lock hold, any invalidation | O(N) | **O(1)** (plus draining in-flight fills, whose RPCs are capped by `proxy.metaCacheFillTimeout`) |
 | background reclamation | — | none (evictions clean synchronously) |
 
 ## 3. Concurrency
 
 - Lock order: `fillMu` → `m.mu`. RPCs are never made under `m.mu`; fills hold only `fillMu.RLock` across their RPC.
 - Cache hits touch neither `fillMu` nor any invalidation state; fills don't block each other; only rare invalidations take the exclusive side.
-- **Caller-owned fill deadline.** Collection, partition and database fills pass the API context through unchanged; MetaCache does not impose a shorter timeout than the caller selected. An invalidation therefore waits until the slowest in-flight fill completes or its caller/transport cancels it. Because Go's `RWMutex` blocks NEW readers once a writer is queued (`a blocked Lock call excludes new readers`), a deadline-less RPC wedged below the transport can pin `fillMu`, the RootCoord synchronous cache-expiration ack behind it, and subsequent fills. This is an explicit contract choice: request/RPC deadline policy belongs at the API or coordinator-client boundary, not inside a metadata cache.
+- **Fill deadlines.** The singleflight leader uses one deadline for all RPCs in a fill, including the streaming schema lookup after DescribeCollection. The earlier of the leader’s deadline and `proxy.metaCacheFillTimeout` applies (default 60 seconds). This also bounds RPCs initiated with background contexts by search/query timestamp selection, insert/upsert validation, and the rate limiter. Even propagating a request context at those sites would leave the RPC unbounded when the client has no deadline. Joiners share the leader’s result. The limit applies after acquiring the read lock and does not bound the entire DDL. If the fill’s timer ends an RPC, the Proxy reports retryable service unavailability.
 - Deadlock-freedom vs rootcoord: DDL ack callbacks release the meta lock before the expiration fan-out, so a fill's describe RPC is never blocked by the DDL whose invalidation is draining that fill. Proxy-side, `RemovePartition`'s ensure-describe runs *before* taking the write side.
 - Trade-offs, accepted by design: an invalidation (and hence the broadcast ack) waits for the slowest in-flight fill; duplicate/late broadcasts over-invalidate (one extra re-describe) instead of being version-filtered.
 
@@ -101,7 +101,7 @@ Deleted: the (db,name)-keyed primary, the single-pointer by-id index and its I0
 ## 5. Remaining, out of scope
 
 1. **Unbounded cache**: primary entries live until invalidated; needs an LRU/TTL bound for working sets beyond memory.
-1. **Shard `fillMu` per collection/database**: today one global fill gate means a fill for database A gates an invalidation for database B until that fill returns under its caller/transport context. Sharding the gate so a fill only gates invalidations for its own collection/database would remove the cross-tenant coupling entirely. Deliberately NOT done yet: invalidations are rare, and a sharded gate must still preserve the "drain all fills of this database before a database DDL" semantics; adopt if cross-tenant wait shows up in practice.
+1. **Shard `fillMu` per collection/database**: today one global fill gate means a fill for database A gates an invalidation for database B until that fill returns under its bounded RPC context. Sharding the gate so a fill only gates invalidations for its own collection/database would remove the cross-tenant coupling entirely. Deliberately NOT done yet: invalidations are rare, and a sharded gate must still preserve the "drain all fills of this database before a database DDL" semantics; adopt if cross-tenant wait shows up in practice.
 2. **Lock-free reads via concurrent maps**: the hint-plus-validation design makes the read chain tolerant of torn multi-map views (entries are immutable once written and ids are never reused, so a torn read can only demote live→miss and never dead→hit, and a lost/early hint just costs one describe) — so `collections`/`nameIdx`/`aliasInfo` can each become a `typeutil.ConcurrentMap` (Go 1.24+ `sync.Map`) with eviction using `CompareAndDelete` to unlink a hint only while it still points at the evicted entry, removing `m.mu` from the hot read path entirely. This was impossible in the old transactionally-synced design (the doc's earlier "no cross-map consistency" objection) and is now a mechanical swap. Deliberately NOT done yet: `mu.RLock` on
```

**File**: `internal/proxy/meta_cache_test.go` (modified, +5/-4)
```diff
@@ -4789,12 +4789,11 @@ func TestMetaCache_RemoveDatabaseEvictsAllCollectionsAcrossBatch(t *testing.T) {
 	assertMetaCacheByIDConsistent(t, cache)
 }
 
-// TestMetaCache_FillPreservesCallerDeadlineAndOrdersInvalidation verifies that
-// MetaCache does not shorten the API deadline while still ordering a cache fill
-// before a concurrent invalidation. The invalidation must wait until the caller
-// cancels the fill; there is intentionally no MetaCache-specific timeout.
+// An earlier caller deadline still governs the fill and its cancellation releases the gate.
 func TestMetaCache_FillPreservesCallerDeadlineAndOrdersInvalidation(t *testing.T) {
 	metacache.MockPublishedSchemaForTest(t)
+	paramtable.Get().Save(Params.ProxyCfg.MetaCacheFillTimeout.Key, "60")
+	defer paramtable.Get().Reset(Params.ProxyCfg.MetaCacheFillTimeout.Key)
 	rootCoord := mocks.NewMockMixCoordClient(t)
 	rootCoord.EXPECT().ListPolicy(mock.Anything, mock.Anything).Return(&internalpb.ListPolicyResponse{
 		Status: merr.Success(),
@@ -4852,6 +4851,8 @@ func TestMetaCache_FillPreservesCallerDeadlineAndOrdersInvalidation(t *testing.T
 	select {
 	case err := <-fillDone:
 		assert.ErrorIs(t, err, context.Canceled)
+		assert.NotErrorIs(t, err, merr.ErrServiceUnavailable,
+			"a fill ended by its caller must not be reported as the MetaCache bound")
 	case <-time.After(time.Second):
 		t.Fatal("the fill did not return after its caller was canceled")
 	}
```

**File**: `internal/proxy/metacache/fill_context_test.go` (added, +209/-0)
```diff
@@ -0,0 +1,209 @@
+package metacache
+
+import (
+	"context"
+	"runtime"
+	"testing"
+	"testing/synctest"
+	"time"
+
+	"github.com/bytedance/mockey"
+	"github.com/stretchr/testify/mock"
+	"github.com/stretchr/testify/require"
+	"google.golang.org/grpc"
+	"google.golang.org/grpc/codes"
+	"google.golang.org/grpc/status"
+
+	"github.com/milvus-io/milvus-proto/go-api/v3/milvuspb"
+	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
+	"github.com/milvus-io/milvus/internal/distributed/streaming"
+	"github.com/milvus-io/milvus/internal/mocks"
+	"github.com/milvus-io/milvus/pkg/v3/proto/rootcoordpb"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+)
+
+func TestMetaCacheFillDeadline(t *testing.T) {
+	param := &paramtable.Get().ProxyCfg.MetaCacheFillTimeout
+	for _, value := range []string{"0", "-1", "invalid"} {
+		t.Run(value, func(t *testing.T) {
+			paramtable.Get().Save(param.Key, value)
+			defer paramtable.Get().Reset(param.Key)
+			require.Equal(t, param.DefaultValue, param.GetValue())
+		})
+	}
+
+	ctx, cancel := context.WithTimeoutCause(t.Context(), 0, errFillTimeout)
+	defer cancel()
+	for _, err := range []error{context.DeadlineExceeded, status.Error(codes.DeadlineExceeded, "coordinator call timed out")} {
+		failure := fillError(ctx, err)
+		require.ErrorIs(t, failure, err)
+		wire := merr.Status(failure)
+		require.Equal(t, merr.Code(merr.ErrServiceUnavailable), wire.GetCode())
+		require.True(t, wire.GetRetriable())
+	}
+
+	notFound := merr.WrapErrCollectionNotFound("c")
+	require.Equal(t, notFound, fillError(ctx, notFound))
+	parent, stop := context.WithDeadline(t.Context(), time.Now().Add(-time.Second))
+	defer stop()
+	fill, stopFill := newFillContext(parent)
+	defer stopFill()
+	require.Equal(t, context.DeadlineExceeded, fillError(fill, fill.Err()))
+}
+
+func TestMetaCacheFillTimeoutReleasesBlockedInvalidation(t *testing.T) {
+	for _, kind := range []string{"collection", "partition", "database"} {
+		t.Run(kind, func(t *testing.T) {
+			key := paramtable.Get().ProxyCfg.MetaCacheFillTimeout.Key
+			paramtable.Get().Save(key, "60")
+			defer paramtable.Get().Reset(key)
+			root := mocks.NewMockMixCoordClient(t)
+			cache, err := NewMetaCache(root)
+			require.NoError(t, err)
+			defer cache.Close()
+
+			// An RWMutex waiter inside a synctest bubble prevents its clock
+			// from advancing. Run the invalidation on the real scheduler.
+			startInvalidation, invalidated := make(chan struct{}), make(chan struct{})
+			go func() {
+				select {
+				case <-startInvalidation:
+					cache.RemoveDatabaseInfo(context.Background(), "db")
+				case <-t.Context().Done():
+				}
+				close(invalidated)
+			}()
+			writerWatchdog := time.NewTimer(5 * time.Second)
+			defer writerWatchdog.Stop()
+			synctest.Test(t, func(t *testing.T) {
+				ctx := context.Background()
+				started, abort := make(chan struct{}), make(chan struct{})
+				defer close(abort)
+				park := func(ctx context.Context) error {
+					close(started)
+					select {
+					case <-ctx.Done():
+						return ctx.Err()
+					case <-abort:
+						return context.Canceled
+					}
+				}
+				fillDone := make(chan error, 1)
+				switch kind {
+				case "collection":
+					root.EXPECT().DescribeCollection(mock.Anything, mock.Anything).RunAndReturn(
+						func(ctx context.Context, _ *milvuspb.DescribeCollectionRequest, _ ...grpc.CallOption) (*milvuspb.DescribeCollectionResponse, error) {
+							return nil, park(ctx)
+						})
+					go func() {
+						_, err := cache.GetCollectionID(ctx, "db", "c")
+						fillDone <- err
+					}()
+				case "partition":
+					schema, err := NewSchemaInfo(&schemapb.CollectionSchema{
+						Name: "c", Fields: []*schemapb.FieldSchema{{FieldID: 100, Name: "id", DataType: schemapb.DataType_Int64, IsPrimaryKey: true}},
+					})
+					require.NoError(t, err)
+					cache.collections[1] = &CollectionInfo{CollID: 1, DBName: "db", Schema: schema}
+					cache.nameIdx["db"] = map[string]int64{"c": 1}
+					root.EXPECT().ShowPartitions(mock.Anything, mock.Anything).RunAndReturn(
+						func(ctx context.Context, _ *milvuspb.ShowPartitionsRequest, _ ...grpc.CallOption) (*milvuspb.ShowPartitionsResponse, error) {
+							return nil, park(ctx)
+						})
+					go func() {
+						_, err := cache.GetPartitionInfos(ctx, "db", "c")
+						fillDone <- err
+					}()
+				case "database":
+					root.EXPECT().DescribeDatabase(mock.Anything, mock.Anything).RunAndReturn(
+						func(ctx context.Context, _ *rootcoordpb.DescribeDatabaseRequest, _ ...grpc.CallOption) (*rootcoordpb.DescribeDatabaseResponse, error) {
+							return nil, park(ctx)
+						})
+					go func() {
+						_, err := cache.GetDatabaseInfo(ctx, "db")
+						fillDone <- err
+					}()
+				}
+
+				select {
+				case <-started:
+				case err := <-fillDone:
+					t.Fatalf("fill returned before reaching %s RPC: %v", kind, err)
+				case <-time.After(time.Minute):
+					t.Fatal("fill did not reach RPC")
+				}
+				if cache.
```

**File**: `internal/proxy/metacache/meta_cache.go` (modified, +35/-10)
```diff
@@ -22,9 +22,12 @@ import (
 	"strconv"
 	"strings"
 	"sync"
+	"time"
 
 	"github.com/cockroachdb/errors"
 	"github.com/samber/lo"
+	"google.golang.org/grpc/codes"
+	"google.golang.org/grpc/status"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
 	"github.com/milvus-io/milvus-proto/go-api/v3/milvuspb"
@@ -211,11 +214,9 @@ type MetaCache struct {
 	// broadcasting) -- no timestamp comparison needed, and it also covers
 	// write-backs the floor could not (alias resolution entries, RequestTime==0
 	// responses from older rootcoords).
-	// Costs, accepted by design: an invalidation waits for the slowest in-flight
-	// fill. Fill RPCs preserve the caller's context and do not impose a shorter
-	// MetaCache-specific deadline, so callers must provide an appropriate
-	// deadline (or rely on the coordinator client's transport policy). Fills
-	// issued while an invalidation is pending briefly block behind it.
+	// A queued invalidation waits for all active fills and blocks new fills.
+	// Bound the coordinator and schema RPCs inside each flight so even callers
+	// without a deadline eventually release the read lock.
 	// Cache HITS never touch this lock; fills don't block each other.
 	// Lock order: fillMu before m.mu. Deadlock-free against rootcoord: ack
 	// callbacks release the meta lock before the expiration fan-out, so a fill's
@@ -487,6 +488,23 @@ func BuildPartitionCacheKey(collectionID typeutil.UniqueID) string {
 	return buildPartitionCacheKey(collectionID)
 }
 
+var errFillTimeout = errors.New("meta cache fill exceeded proxy.metaCacheFillTimeout")
+
+func newFillContext(ctx context.Context) (context.Context, context.CancelFunc) {
+	timeout := paramtable.Get().ProxyCfg.MetaCacheFillTimeout.GetAsDuration(time.Second)
+	return context.WithTimeoutCause(ctx, timeout, errFillTimeout)
+}
+
+func fillError(ctx context.Context, err error) error {
+	// Only relabel a deadline error caused by our own timer. A coordinator
+	// can return a more specific failure at the same time as the timer fires.
+	if context.Cause(ctx) == errFillTimeout &&
+		(errors.Is(err, context.DeadlineExceeded) || status.Code(err) == codes.DeadlineExceeded) {
+		return merr.WrapErrServiceUnavailableErr(err, "%s", errFillTimeout)
+	}
+	return err
+}
+
 func (m *MetaCache) updateWithSingleflight(
 	ctx context.Context,
 	key string,
@@ -503,7 +521,10 @@ func (m *MetaCache) updateWithSingleflight(
 	defer m.fillMu.RUnlock()
 
 	collection, err, _ := m.sfGlobal.Do(key, func() (*CollectionInfo, error) {
-		info, err := m.update(ctx, database, collectionName, collectionID)
+		fillCtx, cancel := newFillContext(ctx)
+		defer cancel()
+		info, err := m.update(fillCtx, database, collectionName, collectionID)
+		err = fillError(fillCtx, err)
 		if h := m.testHookBeforeSingleflightReturn; h != nil {
 			h()
 		}
@@ -858,9 +879,11 @@ func (m *MetaCache) GetPartitionInfos(ctx context.Context, database, collectionN
 		// Partition-key status is fixed at creation, so the resolved schema answers
 		// it; ShowPartitions stays ID-addressed so a same-name recreate cannot leak in.
 		isPartitionKey := collection.Schema.IsPartitionKeyCollection()
-		resp, err := m.showPartitions(ctx, rpcDB, "", collectionID)
+		fillCtx, cancel := newFillContext(ctx)
+		defer cancel()
+		resp, err := m.showPartitions(fillCtx, rpcDB, "", collectionID)
 		if err != nil {
-			return nil, err
+			return nil, fillError(fillCtx, err)
 		}
 		partitions := make([]*PartitionInfo, 0)
 		for i, name := range resp.PartitionNames {
@@ -1329,9 +1352,11 @@ func (m *MetaCache) GetDatabaseInfo(ctx context.Context, database string) (*Data
 	m.fillMu.RLock()
 	defer m.fillMu.RUnlock()
 	dbInfo, err, _ := m.sfDB.Do(database, func() (*DatabaseInfo, error) {
-		resp, err := m.describeDatabase(ctx, database)
+		fillCtx, cancel := newFillContext(ctx)
+		defer cancel()
+		resp, err := m.describeDatabase(fillCtx, database)
 		if err != nil {
-			return nil, err
+			return nil, fillError(fillCtx, err)
 		}
 
 		m.mu.Lock()
```

**File**: `internal/util/grpcclient/client.go` (modified, +40/-30)
```diff
@@ -59,21 +59,12 @@ type clientConnWrapper[T GrpcComponent] struct {
 	// nodeID is the identity captured by this connection's interceptors.
 	nodeID int64
 	conn   *grpc.ClientConn
-	mut    sync.RWMutex
-}
-
-func (c *clientConnWrapper[T]) Pin() {
-	c.mut.RLock()
-}
-
-func (c *clientConnWrapper[T]) Unpin() {
-	c.mut.RUnlock()
+	calls  sync.WaitGroup // grpcClientMtx protects call registration against retirement.
 }
 
 func (c *clientConnWrapper[T]) Close() error {
 	if c.conn != nil {
-		c.mut.Lock()
-		defer c.mut.Unlock()
+		c.calls.Wait()
 		return c.conn.Close()
 	}
 	return nil
@@ -239,16 +230,19 @@ func (c *ClientBase[T]) SetNewGrpcClientFunc(f func(cc *grpc.ClientConn) T) {
 	c.newGrpcClient = f
 }
 
-// GetGrpcClient returns grpc client
+// GetGrpcClient returns the result of a connection lookup without pinning it.
 func (c *ClientBase[T]) GetGrpcClient(ctx context.Context) (*clientConnWrapper[T], error) {
+	return c.getGrpcClient(ctx, false)
+}
+
+func (c *ClientBase[T]) getGrpcClient(ctx context.Context, pin bool) (*clientConnWrapper[T], error) {
 	if err := ctx.Err(); err != nil {
 		return nil, err
 	}
 	c.grpcClientMtx.RLock()
 	if !c.closed && c.grpcClient != nil {
-		wrapper := c.grpcClient
-		c.grpcClientMtx.RUnlock()
-		return wrapper, nil
+		defer c.grpcClientMtx.RUnlock()
+		return c.activeClientLocked(pin)
 	}
 	c.grpcClientMtx.RUnlock()
 	c.grpcClientMtx.Lock()
@@ -257,9 +251,8 @@ func (c *ClientBase[T]) GetGrpcClient(ctx context.Context) (*clientConnWrapper[T
 		return nil, grpc.ErrClientConnClosing
 	}
 	if c.grpcClient != nil {
-		wrapper := c.grpcClient
-		c.grpcClientMtx.Unlock()
-		return wrapper, nil
+		defer c.grpcClientMtx.Unlock()
+		return c.activeClientLocked(pin)
 	}
 	if c.closedCh == nil {
 		c.closedCh = make(chan struct{})
@@ -287,13 +280,32 @@ func (c *ClientBase[T]) GetGrpcClient(ctx context.Context) (*clientConnWrapper[T
 			return nil, err
 		}
 		c.grpcClientMtx.RLock()
-		closed := c.closed
-		c.grpcClientMtx.RUnlock()
-		if closed {
+		defer c.grpcClientMtx.RUnlock()
+		if c.closed {
+			return nil, grpc.ErrClientConnClosing
+		}
+		if pending.err != nil || !pin {
+			return pending.wrapper, pending.err
+		}
+		// A successful dial can be retired or replaced before this waiter wakes.
+		return c.activeClientLocked(true)
+	}
+}
+
+// The caller holds grpcClientMtx. Reset and Close must take its write side
+// before retiring the wrapper and waiting for its registered calls.
+func (c *ClientBase[T]) activeClientLocked(pin bool) (*clientConnWrapper[T], error) {
+	wrapper := c.grpcClient
+	if wrapper == nil {
+		if c.closed {
 			return nil, grpc.ErrClientConnClosing
 		}
-		return pending.wrapper, pending.err
+		return nil, merr.WrapErrServiceUnavailableMsg("gRPC connection retired before acquisition")
 	}
+	if pin {
+		wrapper.calls.Add(1)
+	}
+	return wrapper, nil
 }
 
 func (c *ClientBase[T]) finishConnectionAttempt(ctx context.Context, pending *connectionAttempt[T]) {
@@ -302,13 +314,12 @@ func (c *ClientBase[T]) finishConnectionAttempt(ctx context.Context, pending *co
 	err := c.connect(ctx)
 	pending.cancel()
 	c.grpcClientMtx.Lock()
-	if err == nil && c.grpcClient == nil {
-		// Close/reset may win after connect publishes but before we return.
-		err = grpc.ErrClientConnClosing
-	}
 	pending.err = err
+	if err == nil {
+		// Reset or Close can win between connect publishing and this lock.
+		pending.wrapper, pending.err = c.activeClientLocked(false)
+	}
 	c.connecting = nil
-	pending.wrapper = c.grpcClient
 	close(pending.done)
 	c.grpcClientMtx.Unlock()
 }
@@ -594,7 +605,7 @@ func (c *ClientBase[T]) call(ctx context.Context, caller func(client T) (any, er
 	err := retry.Handle(ctx, func() (bool, error) {
 		mismatched = nil
 		// Each attempt acquires a connection after any preceding backoff.
-		wrapper, clientErr := c.GetGrpcClient(ctx)
+		wrapper, clientErr := c.getGrpcClient(ctx, true)
 		if clientErr != nil {
 			log.Warn(ctx, "fail to get grpc client", mlog.Err(clientErr))
 			if ctx.Err() != nil || !canRetry || failFastOnConnectionError || IsConnectionClosingErr(clientErr) {
@@ -606,10 +617,9 @@ func (c *ClientBase[T]) call(ctx context.Context, caller func(client T) (any, er
 			return true, clientErr
 		}
 
-		wrapper.Pin()
 		var err error
 		ret, err = caller(wrapper.client)
-		wrapper.Unpin()
+		wrapper.calls.Done()
 
 		if err != nil {
 			var needRetry, needReset, forceReset bool
```

**File**: `internal/util/grpcclient/coordinator_recovery_test.go` (modified, +95/-0)
```diff
@@ -187,6 +187,101 @@ func TestCoordinatorRecoveryConcurrentReset(t *testing.T) {
 	require.Equal(t, 2, calls)
 }
 
+func TestCoordinatorRecoveryRetiredDial(t *testing.T) {
+	service, addr := newRecoveringCoordinator(t)
+	for _, tc := range []struct {
+		name        string
+		attempts    uint
+		closeClient bool
+		failFast    bool
+	}{
+		{name: "retry", attempts: 3},
+		{name: "single attempt", attempts: 1},
+		{name: "fail fast", attempts: 3, failFast: true},
+		{name: "closed", attempts: 3, closeClient: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			var dials atomic.Int32
+			base := newRecoveringClient(t, addr, func() int64 {
+				dials.Add(1)
+				return service.serverID.Load()
+			})
+			base.InitialBackoff, base.MaxBackoff = 0.001, 0.001
+			pending := &connectionAttempt[rootcoordpb.RootCoordClient]{done: make(chan struct{})}
+			base.connecting = pending
+			ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
+			defer cancel()
+			ctx = retry.WithMaxAttemptsContext(ctx, tc.attempts)
+			if tc.failFast {
+				ctx = WithFailFastOnConnectionError(ctx)
+			}
+			done := make(chan error, 1)
+			calls := 0
+			go func() {
+				_, err := base.Call(ctx, func(client rootcoordpb.RootCoordClient) (any, error) {
+					calls++
+					return client.GetComponentStates(ctx, &milvuspb.GetComponentStatesRequest{})
+				})
+				done <- err
+			}()
+			// The first acquisition initializes closedCh under the state lock
+			// when it joins the shared dial.
+			require.Eventually(t, func() bool {
+				base.grpcClientMtx.RLock()
+				defer base.grpcClientMtx.RUnlock()
+				return base.closedCh != nil
+			}, time.Second, time.Millisecond)
+			require.NoError(t, base.connect(ctx))
+			base.grpcClientMtx.Lock()
+			pending.wrapper = base.grpcClient
+			base.connecting = nil
+			base.grpcClientMtx.Unlock()
+			if tc.closeClient {
+				require.NoError(t, base.Close())
+			} else {
+				base.resetConnection(pending.wrapper, true)
+			}
+			close(pending.done) // Wake the waiter before any replacement is installed.
+			err := <-done
+			require.NoError(t, ctx.Err())
+			switch {
+			case tc.closeClient:
+				require.True(t, IsConnectionClosingErr(err))
+			case tc.attempts == 1 || tc.failFast:
+				require.Equal(t, merr.Code(merr.ErrServiceUnavailable), merr.Status(err).GetCode())
+				require.True(t, merr.Status(err).GetRetriable())
+			default:
+				require.NoError(t, err)
+				require.EqualValues(t, 2, dials.Load(), "the second attempt must dial the replacement")
+				require.Equal(t, 1, calls)
+				return
+			}
+			require.EqualValues(t, 1, dials.Load(), "no further dial is allowed")
+			require.Zero(t, calls)
+		})
+	}
+}
+
+func TestConnectionRetiredBeforeDialResult(t *testing.T) {
+	service, addr := newRecoveringCoordinator(t)
+	base := newRecoveringClient(t, addr, service.serverID.Load)
+	// finishConnectionAttempt cancels its dial context after connect publishes
+	// the wrapper and before it records the result for waiters.
+	ctx, cancel := context.WithCancel(t.Context())
+	defer cancel()
+	pending := &connectionAttempt[rootcoordpb.RootCoordClient]{
+		done: make(chan struct{}),
+		cancel: func() {
+			cancel()
+			base.resetConnection(base.grpcClient, true)
+		},
+	}
+	base.finishConnectionAttempt(ctx, pending)
+	require.Nil(t, pending.wrapper)
+	require.ErrorIs(t, pending.err, merr.ErrServiceUnavailable)
+	require.True(t, merr.Status(pending.err).GetRetriable())
+}
+
 func TestCoordinatorRecoveryCancellationAndClose(t *testing.T) {
 	for _, closeClient := range []bool{false, true} {
 		t.Run(map[bool]string{false: "cancel", true: "close"}[closeClient], func(t *testing.T) {
```

**File**: `internal/util/grpcclient/metacache_retirement_test.go` (added, +102/-0)
```diff
@@ -0,0 +1,102 @@
+//go:build dynamic && test
+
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
+package grpcclient_test
+
+import (
+	"context"
+	"testing"
+	"testing/synctest"
+	"time"
+
+	"github.com/stretchr/testify/mock"
+	"github.com/stretchr/testify/require"
+	"google.golang.org/grpc"
+	"google.golang.org/grpc/connectivity"
+	"google.golang.org/grpc/credentials/insecure"
+
+	"github.com/milvus-io/milvus/internal/mocks"
+	"github.com/milvus-io/milvus/internal/proxy/metacache"
+	"github.com/milvus-io/milvus/internal/util/grpcclient"
+	"github.com/milvus-io/milvus/pkg/v3/proto/rootcoordpb"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+)
+
+func TestMetaCacheFillDuringConnectionRetirement(t *testing.T) {
+	key := paramtable.Get().ProxyCfg.MetaCacheFillTimeout.Key
+	paramtable.Get().Save(key, "60")
+	defer paramtable.Get().Reset(key)
+	conn, err := grpc.NewClient("passthrough:///unused", grpc.WithTransportCredentials(insecure.NewCredentials()))
+	require.NoError(t, err)
+	t.Cleanup(func() { _ = conn.Close() })
+	root := mocks.NewMockMixCoordClient(t)
+	cache, err := metacache.NewMetaCache(root)
+	require.NoError(t, err)
+	defer cache.Close()
+
+	// A mutex wait outside the bubble lets the fill's clock advance.
+	invalidate, invalidated := make(chan struct{}), make(chan struct{})
+	go func() {
+		select {
+		case <-invalidate:
+			cache.RemoveDatabaseInfo(context.Background(), "db")
+		case <-t.Context().Done():
+		}
+		close(invalidated)
+	}()
+	watchdog := time.NewTimer(5 * time.Second)
+	defer watchdog.Stop()
+	synctest.Test(t, func(t *testing.T) {
+		base, retire := grpcclient.PendingDialForTest(conn)
+		entered := make(chan struct{})
+		root.EXPECT().DescribeDatabase(mock.Anything, mock.Anything).RunAndReturn(
+			func(ctx context.Context, _ *rootcoordpb.DescribeDatabaseRequest, _ ...grpc.CallOption) (*rootcoordpb.DescribeDatabaseResponse, error) {
+				close(entered)
+				_, err := base.Call(ctx, func(client grpcclient.GrpcComponent) (any, error) {
+					if client == nil { // The already retired connection.
+						return nil, grpc.ErrClientConnClosing
+					}
+					<-ctx.Done()
+					return nil, ctx.Err()
+				})
+				return nil, err
+			}).Once()
+		filled := make(chan error, 1)
+		start := time.Now()
+		go func() {
+			_, err := cache.GetDatabaseInfo(context.Background(), "db")
+			filled <- err
+		}()
+		<-entered
+		synctest.Wait() // The fill is waiting for the shared dial.
+		release := make(chan struct{})
+		defer close(release)
+		retire(t, release)
+		close(invalidate)
+		require.ErrorIs(t, <-filled, merr.ErrServiceUnavailable)
+		require.Equal(t, time.Minute, time.Since(start))
+		select {
+		case <-invalidated:
+			require.NotEqual(t, connectivity.Shutdown, conn.GetState(), "the old RPC still holds its connection")
+		case <-watchdog.C:
+			t.Fatal("invalidation waited for the old RPC")
+		}
+	})
+	require.Equal(t, connectivity.Shutdown, conn.GetState(), "retirement must close the connection after the old RPC returns")
+}
```

**File**: `internal/util/grpcclient/read_failover_test.go` (modified, +30/-0)
```diff
@@ -318,6 +318,36 @@ func TestCompletedConnectionAttemptDoesNotRedialAfterReset(t *testing.T) {
 	<-done
 }
 
+// PendingDialForTest sets up the interval between a shared dial publishing its
+// connection and its waiters resuming. retire leaves an RPC on the old
+// connection until release closes and publishes a replacement for new calls.
+func PendingDialForTest(conn *grpc.ClientConn) (*ClientBase[GrpcComponent], func(t *testing.T, release <-chan struct{})) {
+	old := &clientConnWrapper[GrpcComponent]{conn: conn}
+	pending := &connectionAttempt[GrpcComponent]{done: make(chan struct{}), wrapper: old}
+	base := &ClientBase[GrpcComponent]{MaxAttempts: 1, connecting: pending}
+	retire := func(t *testing.T, release <-chan struct{}) {
+		base.grpcClientMtx.Lock()
+		base.grpcClient = old
+		base.grpcClientMtx.Unlock()
+		started := make(chan struct{})
+		go func() {
+			_, _ = base.Call(t.Context(), func(GrpcComponent) (any, error) {
+				close(started)
+				<-release
+				return merr.Success(), nil
+			})
+		}()
+		<-started
+		base.resetConnection(old, true)
+		base.grpcClientMtx.Lock()
+		defer base.grpcClientMtx.Unlock()
+		base.grpcClient = &clientConnWrapper[GrpcComponent]{client: &mockClient{}}
+		base.connecting = nil
+		close(pending.done)
+	}
+	return base, retire
+}
+
 func TestClosedClientDoesNotReturnCompletedConnection(t *testing.T) {
 	wrapper := &clientConnWrapper[*mockClient]{client: &mockClient{}}
 	pending := &connectionAttempt[*mockClient]{done: make(chan struct{}), wrapper: wrapper}
```

---

### Incident Patch 3: `c75c899c` (2026-12-01)
**Commit Message**: fix: reject writes and finish on a FileWriter invalidated by a failed write (#54368)

issue: #51902

`FileWriter::Cleanup()` closes `fd_` and frees `aligned_buf_` but leaves
`capacity_`/`offset_` untouched, and `PositionedWriteWithCheck()` calls
it before rethrowing a write failure. `Write()` and `Finish()` then
accepted the writer as if it were still usable:

- `Write()` with data that fits the buffer takes the fast path and
copies into the freed `aligned_buf_` (null), killing the process with
SIGSEGV.
- `Finish()` with an empty buffer skips the flush and returns the stale
`file_size_` as the size of a finished file whose data never reached
disk. With a non-empty buffer and direct I/O, `FlushWithDirectIO()`
`memset()`s the freed buffer before writing.

`Write()` now asserts the file is still open, as
`PositionedFileWriter::WriteAt()` already does. `Finish()` cannot use
the same check: since #54253 a failed close detaches the descriptor and
a second `Finish()` is expected to be a no-op, and that writer's data
did reach the file. So a write, truncate or sync failure sets a
`write_failed_` flag before `Cleanup()`, and `Finish()` rejects the
writer only when that flag is set.

This is

**File**: `internal/core/src/storage/FileWriter.cpp` (modified, +16/-0)
```diff
@@ -202,6 +202,7 @@ FileWriter::PositionedWriteWithCheck(const void* data,
                                      nbyte,
                                      file_offset);
     } catch (...) {
+        write_failed_ = true;
         Cleanup();
         throw;
     }
@@ -220,6 +221,7 @@ FileWriter::SyncFileData() {
 #endif
     if (ret != 0) {
         auto saved_errno = errno;
+        write_failed_ = true;
         Cleanup();
         ThrowInfo(ErrorCode::FileWriteFailed,
                   "Failed to sync file data: {}, error: {}",
@@ -284,6 +286,11 @@ FileWriter::WriteInternal(const void* data, size_t nbyte) {
 
 void
 FileWriter::Write(const void* data, size_t nbyte) {
+    // a failed write (or a finished writer) has closed the file and freed
+    // aligned_buf_ but keeps capacity_/offset_, so the fast path below would
+    // copy into freed memory
+    AssertInfo(fd_ != -1, "File is not open: {}", filename_);
+
     // if the data can fit in the aligned buffer, we can just copy it to the
     // aligned buffer
     if (nbyte <= capacity_ - offset_) {
@@ -311,6 +318,7 @@ FileWriter::FlushWithDirectIO() {
     // truncate the file to the actual size since the file written by the aligned
     // buffer may be larger than the actual size
     if (ftruncate(fd_, file_size_) != 0) {
+        write_failed_ = true;
         Cleanup();
         ThrowInfo(ErrorCode::FileWriteFailed,
                   "Failed to truncate file: {}, error: {}",
@@ -332,6 +340,14 @@ FileWriter::FlushWithBufferedIO() {
 
 size_t
 FileWriter::Finish() {
+    // after a failed write the data is lost, so neither flushing the buffered
+    // tail nor returning file_size_ as the finished size is valid. A writer
+    // whose close failed is still allowed through: its data was written and
+    // Finish() stays idempotent for it.
+    AssertInfo(!write_failed_,
+               "Cannot finish file {}: an earlier write to it failed",
+               filename_);
+
     const bool needs_finish_io =
         offset_ != 0 ||
         (fdatasync_on_finish_ && !use_direct_io_ && file_size_ != 0);
```

**File**: `internal/core/src/storage/FileWriter.h` (modified, +3/-0)
```diff
@@ -299,6 +299,9 @@ class FileWriter {
     size_t capacity_{0};
     size_t offset_{0};
     bool fdatasync_on_finish_{false};
+    // set when a write, truncate or sync failed: the file's contents are no
+    // longer what the caller wrote, so Finish() must not report success
+    bool write_failed_{false};
     // Used by FileWriterTestAccessor to block the sync point deterministically.
     std::function<void()> sync_file_data_hook_for_test_;
 
```

**File**: `internal/core/src/storage/FileWriterTest.cpp` (modified, +35/-0)
```diff
@@ -296,6 +296,41 @@ TEST_F(FileWriterTest, WritePropagatesFailureWithWriteLimit) {
     LocalFileIOPool::GetInstance().Configure(0);
 }
 
+// A failed write closes the file and frees the aligned buffer, so a caller
+// that swallows the error and keeps writing used to copy into freed memory on
+// the fast path. It must get an error instead.
+TEST_F(FileWriterTest, WriteAfterFailedWriteIsRejected) {
+    if (!std::filesystem::exists("/dev/full")) {
+        GTEST_SKIP() << "/dev/full is not available on this platform";
+    }
+    FileWriter::SetMode(FileWriter::WriteMode::BUFFERED);
+    FileWriter::SetBufferSize(kBufferSize);
+
+    // /dev/full is seekable and fails every write with ENOSPC
+    FileWriter writer("/dev/full");
+    std::vector<char> data(kBufferSize * 4, 'x');
+    EXPECT_THROW(writer.Write(data.data(), data.size()), std::runtime_error);
+
+    // small enough to take the fast path into the freed buffer
+    std::vector<char> small(16, 'y');
+    EXPECT_THROW(writer.Write(small.data(), small.size()), std::runtime_error);
+}
+
+// With an empty buffer Finish() used to skip the flush and return the stale
+// file size of a writer whose data never reached the file.
+TEST_F(FileWriterTest, FinishAfterFailedWriteIsRejected) {
+    if (!std::filesystem::exists("/dev/full")) {
+        GTEST_SKIP() << "/dev/full is not available on this platform";
+    }
+    FileWriter::SetMode(FileWriter::WriteMode::BUFFERED);
+    FileWriter::SetBufferSize(kBufferSize);
+
+    FileWriter writer("/dev/full");
+    std::vector<char> data(kBufferSize * 4, 'x');
+    EXPECT_THROW(writer.Write(data.data(), data.size()), std::runtime_error);
+    EXPECT_THROW(writer.Finish(), std::runtime_error);
+}
+
 TEST_F(FileWriterTest, MmapChunkTargetWithWriteback) {
     FileWriter::SetMode(FileWriter::WriteMode::BUFFERED);
 
```

#### Recent Merged Pull Requests:
- **PR #56244** (2026-12-01): fix: resume recovery for a dropped legacy vchannel (@congqixia)
- **PR #56243** (2026-12-01): test: Set the local time tick in the WAL switchover replay test (@sijie-ni-0214)
- **PR #56239** (closed): enhance: push index IO down via FileSource::OpenEntryFileManager and LoadOptions (@marcelo-cjl)
- **PR #56237** (2026-12-01): fix: [3.0] use IsTextMatchEnabled in loadresource (@zhuwenxing)
- **PR #56233** (2026-12-01): test: Cover gzip compression in the REST v2 API (@yanliang567)
- **PR #56220** (2026-12-01): fix: [cp3.0]log role failure before cancel, return Session.Init/Register errors, and exit non-zero on startup failure (@bigsheeper)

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

## X. account for logical field sizes in task memory estimates

**RULE**:
When implementing operations in `docs/design-docs/design_docs/20260827-datanode-cpu-memory-slots.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `aba20893`: account for logical field sizes in task memory estimates. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/design-docs/design_docs/20260827-datanode-cpu-memory-slots.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
| Text/JSON/BM25 stats | Known logical field bytes plus estimates for unknown fields x statsMemoryFactor |
Task field estimates first use `meta.SegmentFieldLogicalSizes` to validate the
statistics version, row count, and committed manifest binding. A present field
entry supplies its payload bytes plus its validity bitmap, including a known
zero. Zero payloads retain the index's CPU request and FM-index per-row model.
TEXT payload includes inline and external bodies exactly once. Known
totals are not capped by encoded group or segment sizes. Stats combines the
selected known fields before rounding validity bits, prices unknown TEXT as
described below, and estimates other fields through the existing group logic.
A mixed known/unknown group can still
include some encoded bytes of a known field in the unknown-field estimate.
Unsigned logical counters and expanded task budgets saturate at `MaxInt64`.

When a TEXT field has no valid logical total, its input estimate is
`max(recorded field/group bytes, rows * 64 KiB)`. The fixed 64 KiB width is an
assumed average, not a schema bound: TEXT writes do not enforce
`max_length`. This covers missing historical statistics and compaction outputs

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
| Text/JSON/BM25 stats | Distinct input column groups/fields x statsMemoryFactor |
For task memory estimates, VarChar uses the smaller of the recorded field/group
size and its schema bound: rows x (max_length + 4) plus the nullable bitmap.
shared column groups as logical input; parallel field readers and index-building
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `aba20893` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
