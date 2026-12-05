# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io/milvus Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "f0b07f1f",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T02:14:58.854Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `f0b07f1f`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T02:14:58.854Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io/milvus:

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-05T02:14:56.593Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46809 stars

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
- **Issue #56416** (2026-12-05): **[Bug]: Strong Query and Query Iterator succeed with stale results after a bulk import reports Completed**
  *Symptoms*: ### Existing issues  - [x] Searched open and closed issues. #56411 concerns reads **before** completion. #55454 concerns rows still missing after repeated refreshes under concurrent imports. Here one job suffices and a subsequent refresh after loading catches up returns the full data.  ### Expected and actual behavior  On an already loaded collection, a client observes a manual import job reach `Completed`, then opens a new session and requests a Strong read. Under the [Strong consistency guarantee](https://milvus.io/docs/consistency.md#Strong), a successful read should include the committed rows. Waiting for the new segments is acceptable. The [bulk import guide](https://milvus.io/docs/import-data.md#Constraints) describes refresh-load for an already loaded collection, but does not explicitly exempt a fresh Strong read from this guarantee.  Tested on standalone at `b830b0cddf` with a two-shard scalar-only collection. With new segment reads delayed, both Query and an iterator exhausted to its last page successfully returned only the pre-existing control row. Neither waited for the imported rows. After allowing loading to proceed and calling `refresh_load`, both returned the full expected set. Impact on vector collections and frequency without an induced delay are unverified.  ### First-read visibility and comparison with #55454  We compared the rows from each read against the source by primary key and checked each `score`. The expected set was the sentinel plus 2,000 imported
  **Post-Mortem & Fix Analysis**:
  > ### Follow-up: visibility while refresh_load is outstanding, after timeout, and after success  Tested on `b830b0cddfd7` with an already loaded scalar-only collection (2 shards). The collection contained one sentinel row (`id=-1, score=4242`). The import added 2,000 rows (`id=0..1999, score=3*id`). In both runs the import job reported `Completed` before refresh started. We deliberately held object reads needed to load the imported segments.  | Read timing | Strong Query | Strong Query Iterator | | --- | --- | --- | | While segment loading was held and refresh was outstanding | Only the sentinel | Only the sentinel, even after exhausting the iterator | | After refresh returned gRPC `DEADLINE_EXCEEDED` (8 s timeout), with loading still held through both reads | Only the sentinel | Only the sentinel | | After releasing the hold and waiting for refresh to return successfully | All 2,001 rows | All 2,001 rows |  In the overlap run, independent readers completed about 1.02 s and 1.09 s after 
  > Closing as expected behavior under the bulk import visibility contract.  Before an import job reaches `Completed`, its new rows must remain invisible. Once the job reaches `Completed`, visibility in an already loaded collection can lag, including for a new Strong Query or Query Iterator. Applications that require the imported rows to be visible should call `refresh_load` after observing `Completed`, wait for it to return successfully, and then issue a new read.  In this case, the first Strong Query and new Query Iterator after a successful refresh both returned all 2,001 expected rows, with every primary key and field value verified. The separate report of rows becoming visible *before* `Completed` remains tracked in #56411.  [Milvus import visibility constraints](https://milvus.io/docs/import-data.md#Constraints) 

- **Issue #56408** (2026-12-04): **fix: guard array Take offset access for Clang**
  *Symptoms*: issue: #56404  ## Summary  Use the same compile-time condition for accessing the array Take offset buffer and selecting its storage type. Clang can then instantiate the masked current-cell cursor, whose offset member is `std::monostate`. The enclosing fast path already requires an unmasked request, so the same rows still reach the bulk array read under both pin policies.  Fixes #56404.  ## Verification  - Reproduced the original three diagnostics when compiling `ChunkedColumnTakeCursors.cpp` on master at `8d9e70b843` with Clang 21. Compiled the patched translation unit into an object with both Clang 19.1.7 and Clang 21 on macOS arm64. - Built and linked `libmilvus_core.dylib`. Linked the repository's unmodified `ColumnInterfaceTest.cpp` and GoogleTest entry point against that library. All 139 tests across five suites passed, including bulk ARRAY reads, mask handling, row order, duplicate offsets, nullable rows and both pin policies. - The first full unit-test build stopped in `FieldMetaTest.cpp` because its `std::barrier` requires a newer macOS deployment target than the local CMake default of 10.15. With a macOS 11 deployment target, that test compiled. The full test build then stopped at the existing optional FieldId comparison in `ChunkedSegmentSealedTest.cpp:655`, also reported in #55883. The focused suites above ran against the linked production library. 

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

### Incident Patch 1: `be22eb1e` (2026-12-05)
**Commit Message**: fix: compute fragment compaction row budgets exactly (#56213)

Fixes #56206

issue: #56206

A 256 MiB fragment with a 1 GiB expected segment size and a cap of
9,007,199,254,740,995 rows was planned for 2,251,799,813,685,249 rows,
one above the correct budget. Converting the cap to float64 rounded it
up before scaling.

Use a wide integer product and integer division to compute the floor
without rounding or overflow. The default-cap result, disabled-cap
behavior, full-size cap, and one-row minimum for positive targets are
preserved. No configuration or protobuf changes are required.

### Verification

Tests: `/bin/sh -c 'python3 /tmp/opencode/osscout-row-budget.py
'"'"'^(TestFragmentRowBudgetPrecision|TestRowCapSizing)$'"'"'
TestFragmentRowBudgetPrecision TestRowCapSizing'`.
Result: go test -tags dynamic,test -gcflags='all=-N -l' -count=1 -v
./internal/datacoord/compaction/policy -run
'^(TestGetSegmentMaxRows|TestRowCapSizing|TestCalculateClusteringCompactionConfigRowCap)$'
on base: timed out at 120 seconds after reporting missing native
pkg-config dependencies.
Result: python3 /tmp/opencode/osscout-row-budget.py '^TestRowCapSizing$'
TestRowCapSizing on base: passed all existing siz

**File**: `internal/datacoord/compaction/policy/helpers.go` (modified, +5/-1)
```diff
@@ -18,6 +18,7 @@ package policy
 
 import (
 	"context"
+	"math/bits"
 	"strconv"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
@@ -154,7 +155,10 @@ func PlanMaxSegmentRows(planMaxSize, expectedSize, maxRows int64) int64 {
 	if planMaxSize >= expectedSize {
 		return maxRows
 	}
-	return max(int64(float64(maxRows)*float64(planMaxSize)/float64(expectedSize)), 1)
+	// The product can exceed 64 bits, but the quotient is less than maxRows.
+	hi, lo := bits.Mul64(uint64(maxRows), uint64(planMaxSize))
+	rows, _ := bits.Div64(hi, lo, uint64(expectedSize))
+	return max(int64(rows), 1)
 }
 
 func IsNormalManualCompactionCandidate(mt *meta.Meta, segment *meta.SegmentInfo) bool {
```

**File**: `internal/datacoord/compaction/policy/segment_max_rows_test.go` (modified, +27/-0)
```diff
@@ -17,6 +17,7 @@
 package policy
 
 import (
+	"math"
 	"testing"
 
 	"github.com/stretchr/testify/require"
@@ -72,6 +73,32 @@ func TestRowCapSizing(t *testing.T) {
 	})
 }
 
+func TestFragmentRowBudgetPrecision(t *testing.T) {
+	const (
+		gb      int64 = 1 << 30
+		maxRows int64 = (1 << 53) + 3
+	)
+	tests := []struct {
+		name         string
+		planMaxSize  int64
+		expectedSize int64
+		maxRows      int64
+		want         int64
+	}{
+		{"large cap below a quarter boundary", gb / 4, gb, maxRows, 2251799813685248},
+		{"one row below the reported cap", gb / 4, gb, maxRows - 1, 2251799813685248},
+		{"at a quarter boundary", gb / 4, gb, maxRows + 1, 2251799813685249},
+		{"default cap", gb / 4, gb, 4_000_000, 1_000_000},
+		{"minimum positive budget", gb / 4, gb, 1, 1},
+		{"near full size with a wide product", math.MaxInt64 - 1, math.MaxInt64, math.MaxInt64, math.MaxInt64 - 1},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			require.Equal(t, tt.want, PlanMaxSegmentRows(tt.planMaxSize, tt.expectedSize, tt.maxRows))
+		})
+	}
+}
+
 // Clustering derives its row limits from the expected size and the measured
 // row size of the inputs; the row cap bounds them.
 func TestCalculateClusteringCompactionConfigRowCap(t *testing.T) {
```

---

### Incident Patch 2: `f0b07f1f` (2026-12-05)
**Commit Message**: fix: event dispatcher deadlock on re-entrant handlers and Get slice race (#56162)

I hit this while wiring a config-change handler that re-registers itself
under a new key. The dispatcher locked up and every config update in the
process stopped with it.

`EventDispatcher.Dispatch` holds `ed.mut.RLock()` while it calls
`h.OnEvent(event)`, and `sync.RWMutex` isn't re-entrant: a handler that
calls back into `Register`, `RegisterForKeyPrefix`, `Unregister` or
`Clean` (all of which take `Lock`) wedges it for good. The RLock waits
on OnEvent, OnEvent waits on Lock, and Lock waits on the first RLock.
Since the config manager fans every config change through this one
dispatcher, one self-registering handler is enough to stall config
updates process-wide.

There's a second, quieter bug in `Get`. It returns `ed.registry[key]`
without copying, and `Register`'s `ed.registry[key] = append(v,
handler)` writes into that same backing array whenever the group still
has spare capacity. A caller appending to (or even just reslicing) a
slice it got from `Get` races with concurrent registrations — `go test
-race` flags it.

The fix itself is small: `Dispatch` snapshots the matching handlers
under the r

**File**: `internal/querycoordv2/collection_usage.go` (modified, +6/-0)
```diff
@@ -62,6 +62,7 @@ type collectionUsageManager struct {
 	s  *Server
 	mu sync.Mutex
 
+	closed              bool
 	enabled             bool
 	lastActiveUnixNanos map[int64]int64
 	configWatcher       config.EventHandler
@@ -105,6 +106,10 @@ func newCollectionUsageManager(s *Server) *collectionUsageManager {
 func (m *collectionUsageManager) refreshConfig() {
 	params := paramtable.Get()
 	m.mu.Lock()
+	if m.closed {
+		m.mu.Unlock()
+		return
+	}
 	autoReleaseEnabled := params.QueryCoordCfg.AutoReleaseEnabled.GetAsBool()
 	autoLoadEnabled := params.ProxyCfg.EnableAutoLoad.GetAsBool()
 	misconfigured := autoReleaseEnabled && !autoLoadEnabled
@@ -188,6 +193,7 @@ func (m *collectionUsageManager) close() {
 	params.Unwatch(params.QueryCoordCfg.AutoReleaseEnabled.Key, m.configWatcher)
 	params.Unwatch(params.ProxyCfg.EnableAutoLoad.Key, m.configWatcher)
 	m.mu.Lock()
+	m.closed = true
 	m.enabled = false
 	m.resetUsageLocked()
 	m.mu.Unlock()
```

**File**: `internal/querycoordv2/collection_usage_test.go` (modified, +7/-0)
```diff
@@ -301,6 +301,13 @@ func TestCollectionUsageHotEnableAndScanInterval(t *testing.T) {
 	require.Len(t, dispatcher.Get(enabledKey), enabledWatchers)
 	require.Len(t, dispatcher.Get(autoLoadKey), autoLoadWatchers)
 	require.Len(t, dispatcher.Get(intervalKey), intervalWatchers)
+
+	// A dispatch may have copied the watcher before close unregistered it.
+	manager.configWatcher.OnEvent(nil)
+	manager.mu.Lock()
+	enabled := manager.enabled
+	manager.mu.Unlock()
+	require.False(t, enabled, "a delayed callback must not re-enable a closed manager")
 }
 
 func TestCollectionUsageFeatureGatesClearActivityAndRestartTTI(t *testing.T) {
```

**File**: `internal/views/coord/balancer/config_source.go` (modified, +9/-0)
```diff
@@ -97,9 +97,13 @@ func (b *DefaultBalancer) watchBalanceConfig(ctx context.Context, params *paramt
 	}
 
 	var mu sync.Mutex
+	stopped := false
 	refresh := func() {
 		mu.Lock()
 		defer mu.Unlock()
+		if stopped {
+			return
+		}
 		value, valid := readBalanceConfig(params)
 		if !valid {
 			mlog.Warn(ctx, "invalid QueryView balance configuration; retaining last valid configuration")
@@ -115,6 +119,11 @@ func (b *DefaultBalancer) watchBalanceConfig(ctx context.Context, params *paramt
 	}
 	refresh()
 	return func() {
+		// Wait for an active refresh and disable callbacks still queued in
+		// a dispatcher snapshot.
+		mu.Lock()
+		stopped = true
+		mu.Unlock()
 		for _, key := range keys {
 			params.Unwatch(key, handler)
 		}
```

**File**: `internal/views/coord/balancer/config_source_test.go` (modified, +45/-0)
```diff
@@ -13,6 +13,7 @@ import (
 	balancercache "github.com/milvus-io/milvus/internal/views/coord/balancer/cache"
 	"github.com/milvus-io/milvus/internal/views/coord/coordview"
 	"github.com/milvus-io/milvus/internal/views/qviews"
+	"github.com/milvus-io/milvus/pkg/v3/config"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 )
 
@@ -189,6 +190,50 @@ func TestBalanceConfigConcurrentUpdates(t *testing.T) {
 	require.Equal(t, int64(6000), got.TargetLogicalSizePerNode)
 }
 
+func TestBalanceConfigStopSkipsPendingRefresh(t *testing.T) {
+	base := paramtable.NewBaseTable(paramtable.SkipRemote(true), paramtable.SkipEnv(true), paramtable.Files([]string{}))
+	require.NoError(t, base.Save("localStorage.path", t.TempDir()))
+	p := &paramtable.ComponentParam{}
+	p.Init(base)
+	c := balancercache.New(nil)
+	b := NewDefaultBalancer(c, nil, nil, nil)
+	key := p.QueryViewCfg.BalancerShardBatchSize.Key
+
+	entered := make(chan struct{})
+	resume := make(chan struct{})
+	release := sync.OnceFunc(func() { close(resume) })
+	defer release()
+	// Block after Dispatch takes its snapshot, before the balance watcher runs.
+	p.Watch(key, config.NewHandler("block-balance-refresh", func(*config.Event) {
+		close(entered)
+		<-resume
+	}))
+	stop := b.watchBalanceConfig(t.Context(), p)
+	previous := c.GetBalanceConfig()
+
+	saved := make(chan error, 1)
+	go func() { saved <- p.Save(key, "8") }()
+	select {
+	case <-entered:
+	case err := <-saved:
+		t.Fatalf("config change did not reach the blocking handler: %v", err)
+	}
+
+	stopped := make(chan struct{})
+	go func() {
+		stop()
+		close(stopped)
+	}()
+	select {
+	case <-stopped:
+	case <-time.After(5 * time.Second):
+		t.Fatal("stop did not return while the earlier handler was blocked")
+	}
+	release()
+	require.NoError(t, <-saved)
+	require.Same(t, previous, c.GetBalanceConfig(), "a pending refresh must not publish after stop")
+}
+
 func TestBalanceConfigRejectsZeroAndOverflowWeightSum(t *testing.T) {
 	p := newBalanceParams()
 	c := balancercache.New(nil)
```

**File**: `pkg/config/event_dispatcher.go` (modified, +8/-3)
```diff
@@ -16,6 +16,7 @@
 package config
 
 import (
+	"slices"
 	"strings"
 	"sync"
 )
@@ -36,13 +37,12 @@ func NewEventDispatcher() *EventDispatcher {
 func (ed *EventDispatcher) Get(key string) []EventHandler {
 	ed.mut.RLock()
 	defer ed.mut.RUnlock()
-	return ed.registry[formatKey(key)]
+	return slices.Clone(ed.registry[formatKey(key)])
 }
 
 func (ed *EventDispatcher) Dispatch(event *Event) {
-	ed.mut.RLock()
-	defer ed.mut.RUnlock()
 	realKey := formatKey(event.Key)
+	ed.mut.RLock()
 	hs := append([]EventHandler(nil), ed.registry[realKey]...)
 	// Dispatch prefix handlers in addition to exact-key handlers.
 	for _, v := range ed.keyPrefix {
@@ -52,6 +52,9 @@ func (ed *EventDispatcher) Dispatch(event *Event) {
 			}
 		}
 	}
+	// OnEvent may call back into Register/Unregister, which need ed.mut.Lock,
+	// so it has to run after the read lock is released.
+	ed.mut.RUnlock()
 	for _, h := range hs {
 		h.OnEvent(event)
 	}
@@ -84,6 +87,8 @@ func (ed *EventDispatcher) RegisterForKeyPrefix(keyPrefix string, handler EventH
 	ed.keyPrefix = append(ed.keyPrefix, keyPrefix)
 }
 
+// Unregister removes the handler from future dispatch snapshots. A dispatch
+// that already copied the handler may still invoke it.
 func (ed *EventDispatcher) Unregister(key string, handler EventHandler) {
 	ed.mut.Lock()
 	defer ed.mut.Unlock()
```

**File**: `pkg/config/event_dispatcher_test.go` (modified, +79/-0)
```diff
@@ -17,7 +17,9 @@
 package config
 
 import (
+	"sync"
 	"testing"
+	"time"
 
 	"github.com/samber/lo"
 	"github.com/stretchr/testify/suite"
@@ -149,6 +151,83 @@ func (s *EventDispatcherSuite) TestDispatch() {
 	})
 }
 
+func (s *EventDispatcherSuite) TestDispatchReentrantHandler() {
+	s.Run("handler_registering_from_onevent_does_not_deadlock", func() {
+		dispatcher := NewEventDispatcher()
+		dispatcher.Register("reentrant", NewHandler("handler_1", func(*Event) {
+			dispatcher.Register("reentrant.next", NewHandler("handler_2", func(*Event) {}))
+		}))
+
+		done := make(chan struct{})
+		go func() {
+			defer close(done)
+			dispatcher.Dispatch(newEvent("test", UpdateType, "reentrant", "b"))
+		}()
+
+		select {
+		case <-done:
+		case <-time.After(10 * time.Second):
+			s.T().Fatal("Dispatch deadlocked on a handler that calls Register")
+		}
+
+		s.ElementsMatch([]string{"handler_2"}, lo.Map(dispatcher.Get("reentrant.next"), func(h EventHandler, _ int) string { return h.GetIdentifier() }))
+	})
+
+	s.Run("handler_unregistering_from_onevent_does_not_deadlock", func() {
+		dispatcher := NewEventDispatcher()
+		dispatcher.Register("reentrant_unsub", NewHandler("handler_1", func(*Event) {
+			dispatcher.Unregister("reentrant_unsub", NewHandler("handler_1", func(*Event) {}))
+		}))
+
+		done := make(chan struct{})
+		go func() {
+			defer close(done)
+			dispatcher.Dispatch(newEvent("test", UpdateType, "reentrant_unsub", "b"))
+		}()
+
+		select {
+		case <-done:
+		case <-time.After(10 * time.Second):
+			s.T().Fatal("Dispatch deadlocked on a handler that calls Unregister")
+		}
+
+		s.Empty(dispatcher.Get("reentrant_unsub"))
+	})
+}
+
+func (s *EventDispatcherSuite) TestGetReturnedSliceIsolated() {
+	s.Run("replacing_an_element_does_not_change_registry", func() {
+		dispatcher := NewEventDispatcher()
+		dispatcher.Register("iso", NewHandler("handler_1", func(*Event) {}))
+		handlers := dispatcher.Get("iso")
+		s.Require().Len(handlers, 1)
+		handlers[0] = NewHandler("handler_caller", func(*Event) {})
+
+		s.ElementsMatch([]string{"handler_1"}, lo.Map(dispatcher.Get("iso"), func(h EventHandler, _ int) string { return h.GetIdentifier() }))
+	})
+
+	s.Run("concurrent_register_and_caller_append_do_not_race", func() {
+		dispatcher := NewEventDispatcher()
+		// Register can append in place, regardless of the capacity of the Get copy.
+		group := make([]EventHandler, 1, 2)
+		group[0] = NewHandler("handler_init", func(*Event) {})
+		dispatcher.registry["race"] = group
+		handlers := dispatcher.Get("race")
+
+		var wg sync.WaitGroup
+		wg.Add(2)
+		go func() {
+			defer wg.Done()
+			dispatcher.Register("race", NewHandler("handler_concurrent", func(*Event) {}))
+		}()
+		go func() {
+			defer wg.Done()
+			_ = append(handlers, NewHandler("handler_caller", func(*Event) {}))
+		}()
+		wg.Wait()
+	})
+}
+
 func TestEventDispatcher(t *testing.T) {
 	suite.Run(t, new(EventDispatcherSuite))
 }
```

---

### Incident Patch 3: `8d9e70b8` (2026-12-04)
**Commit Message**: fix: honor boost function_score on hybrid search sub-requests (#55379)

issue: #52956

Carries forward #53055 (closed by the stale bot), rebased onto the
current `internal/proxy/dql` layout. Co-authored with @elyar1124.

## Problem

In `HybridSearch`, each sub-request (`AnnSearchRequest`) can carry its
own `function_score`, such as a `boost`. The proxy dropped it when
converting to `SubSearchRequest`, which has no `function_score` field,
so the boost was silently ignored.

## Solution

- **Keep the score next to its sub-search.** `NewHybridSearchTask`
converts the request and stores each sub-request's `function_score`
paired with its `SubSearchRequest`. No parallel slices. The pairing is
checked by pointer and count before use, and a mismatch returns an
internal error.
- **Use it when planning.** `tryGeneratePlan` now takes the
`function_score` to plan with. A sub-request's own score is used if set;
otherwise the top-level one is used, as before. No proto change is
needed.
- **Boost only.** Other reranker types (decay, model, weighted, rrf,
...) on a sub-request return `ParameterInvalid` instead of being
ignored. Fusion still belongs to the top-level ranker.
- **Empty is unset.** A

**File**: `internal/proxy/dql/README.md` (modified, +4/-0)
```diff
@@ -94,6 +94,10 @@ func NewQueryTask(node taskmodel.TaskNode, ctx context.Context,
 func NewGetStatisticsTask(node taskmodel.TaskNode, ctx context.Context,
     request *milvuspb.GetStatisticsRequest, tr *timerecord.TimeRecorder) *GetStatisticsTask
 
+func NewHybridSearchTask(ctx context.Context, node taskmodel.TaskNode,
+    sched *scheduler.TaskScheduler, request *milvuspb.HybridSearchRequest,
+    optimizedSearch bool, tr *timerecord.TimeRecorder) (*SearchTask, *milvuspb.SearchRequest)
+
 func ConvertHybridSearchToSearch(req *milvuspb.HybridSearchRequest) *milvuspb.SearchRequest
 func PickFieldData(ids *schemapb.IDs, pkOffset map[any]int,
     fields []*schemapb.FieldData, schema *schemapb.CollectionSchema,
```

**File**: `internal/proxy/dql/search_util.go` (modified, +23/-1)
```diff
@@ -1345,7 +1345,24 @@ func getGroupScorerStr(params []*commonpb.KeyValuePair) string {
 	return groupScorerStr
 }
 
+// hybridSubSearch pairs a converted sub-search with the function_score of the
+// HybridSearch sub-request it was built from. milvuspb.SubSearchRequest has no
+// function_score field, so the score travels next to the sub-search it belongs
+// to instead of in a second index-aligned slice.
+type hybridSubSearch struct {
+	request       *milvuspb.SubSearchRequest
+	functionScore *schemapb.FunctionScore
+}
+
+// ConvertHybridSearchToSearch folds a HybridSearchRequest into the advanced
+// SearchRequest shape. It drops each sub-request's function_score, which
+// SubSearchRequest cannot carry; NewHybridSearchTask keeps it.
 func ConvertHybridSearchToSearch(req *milvuspb.HybridSearchRequest) *milvuspb.SearchRequest {
+	ret, _ := convertHybridSearch(req)
+	return ret
+}
+
+func convertHybridSearch(req *milvuspb.HybridSearchRequest) (*milvuspb.SearchRequest, []hybridSubSearch) {
 	ret := &milvuspb.SearchRequest{
 		Base:                  req.GetBase(),
 		DbName:                req.GetDbName(),
@@ -1366,6 +1383,7 @@ func ConvertHybridSearchToSearch(req *milvuspb.HybridSearchRequest) *milvuspb.Se
 		FunctionChains:        req.GetFunctionChains(),
 	}
 
+	subSearches := make([]hybridSubSearch, 0, len(req.GetRequests()))
 	for _, sub := range req.GetRequests() {
 		subReq := &milvuspb.SubSearchRequest{
 			Dsl:                sub.GetDsl(),
@@ -1377,8 +1395,12 @@ func ConvertHybridSearchToSearch(req *milvuspb.HybridSearchRequest) *milvuspb.Se
 			FunctionChains:     sub.GetFunctionChains(),
 		}
 		ret.SubReqs = append(ret.SubReqs, subReq)
+		subSearches = append(subSearches, hybridSubSearch{
+			request:       subReq,
+			functionScore: sub.GetFunctionScore(),
+		})
 	}
-	return ret
+	return ret, subSearches
 }
 
 func getMetricType(toReduceResults []*internalpb.SearchResults) string {
```

**File**: `internal/proxy/dql/task_search.go` (modified, +90/-2)
```diff
@@ -37,6 +37,7 @@ import (
 	"github.com/milvus-io/milvus/internal/util/function/chain"
 	"github.com/milvus-io/milvus/internal/util/function/embedding"
 	"github.com/milvus-io/milvus/internal/util/function/models"
+	"github.com/milvus-io/milvus/internal/util/function/rerank"
 	"github.com/milvus-io/milvus/internal/util/grpcclient"
 	"github.com/milvus-io/milvus/internal/util/reduce"
 	searchreducestream "github.com/milvus-io/milvus/internal/util/searchutil/reduce_stream"
@@ -169,6 +170,10 @@ type SearchTask struct {
 
 	hybridSubSearchInfos []hybridSubSearchInfo
 	hybridElementLevel   bool
+	// hybridSubSearches carries each HybridSearch sub-request's function_score
+	// next to the converted sub-search. Nil for tasks not built from a
+	// HybridSearchRequest.
+	hybridSubSearches []hybridSubSearch
 
 	chMgr channelmgr.ChannelsMgr
 }
@@ -232,6 +237,72 @@ func NewSearchTask(ctx context.Context, node taskmodel.TaskNode, sched *schedule
 	}
 }
 
+// NewHybridSearchTask constructs a search task for a HybridSearchRequest. Unlike
+// ConvertHybridSearchToSearch followed by NewSearchTask, it keeps each
+// sub-request's function_score so the sub-search plan can apply it. It also
+// returns the converted SearchRequest the task runs.
+func NewHybridSearchTask(ctx context.Context, node taskmodel.TaskNode, sched *scheduler.TaskScheduler, request *milvuspb.HybridSearchRequest, optimizedSearch bool, tr *timerecord.TimeRecorder) (*SearchTask, *milvuspb.SearchRequest) {
+	searchRequest, subSearches := convertHybridSearch(request)
+	task := NewSearchTask(ctx, node, sched, searchRequest, optimizedSearch, false, tr)
+	task.hybridSubSearches = subSearches
+	return task, searchRequest
+}
+
+// hybridSubFunctionScore returns the function_score of the HybridSearch
+// sub-request that sub-search[index] was converted from.
+func (t *SearchTask) hybridSubFunctionScore(index int, subReq *milvuspb.SubSearchRequest) (*schemapb.FunctionScore, error) {
+	if t.hybridSubSearches == nil {
+		return nil, nil
+	}
+	if len(t.hybridSubSearches) != len(t.request.GetSubReqs()) || t.hybridSubSearches[index].request != subReq {
+		// Both come from one pass over HybridSearchRequest.requests; a mismatch
+		// means something rebuilt SubReqs after conversion.
+		return nil, merr.WrapErrServiceInternalMsg(
+			"sub-search[%d] is not paired with its hybrid search sub-request", index)
+	}
+	functionScore := t.hybridSubSearches[index].functionScore
+	if len(functionScore.GetFunctions()) == 0 {
+		// An empty function_score was a no-op before sub-request boost was
+		// supported. Keep it a no-op so clients that send an empty message
+		// instead of omitting the field keep working.
+		return nil, nil
+	}
+	return functionScore, nil
+}
+
+// validateHybridSubFunctionScore checks the function_score set on one
+// HybridSearch sub-request. Only boost is supported there: it is applied to the
+// sub-search hits on the QueryNode before fusion. Other rerankers would be
+// dropped, because the proxy reranks with the top-level ranker only.
+func validateHybridSubFunctionScore(index int, functionScore *schemapb.FunctionScore, subReq *milvuspb.SubSearchRequest, topLevel *schemapb.FunctionScore) error {
+	for i, function := range functionScore.GetFunctions() {
+		if function == nil {
+			return merr.WrapErrParameterInvalidMsg(
+				"sub-search[%d] function_score function[%d] is nil", index, i)
+		}
+		if name := rerank.GetRerankName(function); name != rerank.BoostName {
+			return merr.WrapErrParameterInvalidMsg(
+				"sub-search[%d] function_score only supports the boost reranker, got %q; set fusion and other rerankers in the top-level function_score", index, name)
+		}
+	}
+	// QueryNode requires boost scorers and querynode_function_chains to be
+	// mutually exclusive within one plan.
+	if len(subReq.GetFunctionChains()) > 0 {
+		return merr.WrapErrParameterInvalidMsg(
+			"sub-search[%d] function_score cannot be used with function_chains", index)
+	}
+	// A boost in the top-level function_score is applied to every sub-search.
+	// There is no defined order for applying it together with a sub-request's
+	// own boost, so reject the combination.
+	for _, function := range topLevel.GetFunctions() {
+		if function != nil && rerank.GetRerankName(function) == rerank.BoostName {
+			return merr.WrapErrParameterInvalidMsg(
+				"sub-search[%d] function_score cannot be used when the top-level function_score contains a boost function", index)
+		}
+	}
+	return nil
+}
+
 // Result returns the search result after execution.
 func (t *SearchTask) Result() *milvuspb.SearchResults {
 	return t.result
@@ -742,13 +813,28 @@ func (t *SearchTask) initAdvancedSearchRequest(ctx context.Context) error {
 			return merr.WrapErrParameterInvalidMsg(
 				"sub-search[%d] function chains only support L0 and L1 stages", index)
 		}
+		// The sub-search plan takes its boost scorers from the sub-request's
+		// own function_score when set, otherwise from the top-level one.
+		planFuncti
```

**File**: `internal/proxy/dql/task_search_hybrid_sub_function_score_test.go` (added, +444/-0)
```diff
@@ -0,0 +1,444 @@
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
+package dql
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"go.opentelemetry.io/otel/trace"
+	"google.golang.org/protobuf/proto"
+
+	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
+	"github.com/milvus-io/milvus-proto/go-api/v3/milvuspb"
+	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
+	"github.com/milvus-io/milvus/pkg/v3/common"
+	"github.com/milvus-io/milvus/pkg/v3/proto/internalpb"
+	"github.com/milvus-io/milvus/pkg/v3/proto/planpb"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
+	"github.com/milvus-io/milvus/pkg/v3/util/metric"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+	"github.com/milvus-io/milvus/pkg/v3/util/timerecord"
+)
+
+const subBoostTestCollection = "hybrid_sub_boost"
+
+func subBoostTestSchema() *schemapb.CollectionSchema {
+	return &schemapb.CollectionSchema{
+		Name: subBoostTestCollection,
+		Fields: []*schemapb.FieldSchema{
+			{FieldID: 100, Name: "pk", DataType: schemapb.DataType_Int64, IsPrimaryKey: true},
+			{FieldID: 101, Name: "tag", DataType: schemapb.DataType_VarChar, TypeParams: []*commonpb.KeyValuePair{{Key: common.MaxLengthKey, Value: "8"}}},
+			{FieldID: 102, Name: "vec", DataType: schemapb.DataType_FloatVector, TypeParams: []*commonpb.KeyValuePair{{Key: common.DimKey, Value: "4"}}},
+		},
+	}
+}
+
+// boostFunctionScore is the per-sub-request ranker from the #52956 repro:
+// rows with tag == "vip" get their sub-search score multiplied by 100.
+func boostFunctionScore() *schemapb.FunctionScore {
+	return &schemapb.FunctionScore{Functions: []*schemapb.FunctionSchema{
+		rerankFunction("boost", map[string]string{"filter": `tag == "vip"`, "weight": "100"}),
+	}}
+}
+
+func weightedFunctionScore() *schemapb.FunctionScore {
+	return &schemapb.FunctionScore{Functions: []*schemapb.FunctionSchema{
+		rerankFunction("weighted", map[string]string{"weights": "[0.5, 0.5]", "norm_score": "true"}),
+	}}
+}
+
+func rerankFunction(name string, params map[string]string) *schemapb.FunctionSchema {
+	function := &schemapb.FunctionSchema{
+		Type:   schemapb.FunctionType_Rerank,
+		Params: []*commonpb.KeyValuePair{{Key: "reranker", Value: name}},
+	}
+	for key, value := range params {
+		function.Params = append(function.Params, &commonpb.KeyValuePair{Key: key, Value: value})
+	}
+	return function
+}
+
+// newSubBoostHybridRequest returns a two-leg hybrid search fused by a top-level
+// weighted ranker. Callers attach sub-request function scores.
+func newSubBoostHybridRequest(t *testing.T) *milvuspb.HybridSearchRequest {
+	t.Helper()
+	placeholder, err := proto.Marshal(&commonpb.PlaceholderGroup{Placeholders: []*commonpb.PlaceholderValue{{
+		Tag: "$0", Type: commonpb.PlaceholderType_FloatVector, Values: [][]byte{make([]byte, 16)},
+	}}})
+	require.NoError(t, err)
+	request := &milvuspb.HybridSearchRequest{
+		CollectionName: subBoostTestCollection,
+		RankParams:     []*commonpb.KeyValuePair{{Key: LimitKey, Value: "5"}},
+		FunctionScore:  weightedFunctionScore(),
+	}
+	for range 2 {
+		request.Requests = append(request.Requests, &milvuspb.SearchRequest{
+			Nq:          1,
+			SearchInput: &milvuspb.SearchRequest_PlaceholderGroup{PlaceholderGroup: placeholder},
+			SearchParams: []*commonpb.KeyValuePair{
+				{Key: AnnsFieldKey, Value: "vec"},
+				{Key: TopKKey, Value: "5"},
+				{Key: common.MetricTypeKey, Value: metric.IP},
+				{Key: ParamsKey, Value: `{}`},
+			},
+		})
+	}
+	return request
+}
+
+// newSubBoostSearchTask builds the task the way NewHybridSearchTask does,
+// without a proxy node, and runs initAdvancedSearchRequest.
+func newSubBoostSearchTask(t *testing.T, request *milvuspb.HybridSearchRequest) (*SearchTask, error) {
+	t.Helper()
+	searchRequest, subSearches := convertHybridSearch(request)
+	task := &SearchTask{
+		ctx:               context.Background(),
+		collectionName:    subBoostTestCollection,
+		SearchRequest:     &internalpb.SearchRequest{Base: &commonpb.MsgBase{Timestamp: 1}, CollectionID: 1, PartitionIDs: []int64{1}, IsAdvanced: true, Nq: 1},
+		request:           searchRequest,
+		hybridSubSearches: subSearches,
+		schema:            mustNewSchemaInf
```

**File**: `internal/proxy/dql/task_search_namespace_test.go` (modified, +2/-2)
```diff
@@ -46,7 +46,7 @@ func TestSearchTask_PlanNamespace_AfterPreExecute(t *testing.T) {
 
 		// Capture plan to verify namespace by mocking tryGeneratePlan
 		var capturedPlan *planpb.PlanNode
-		mockTestTo(t, (*SearchTask).tryGeneratePlan, func(_ *SearchTask, _ []*commonpb.KeyValuePair, _ string, _ map[string]*schemapb.TemplateValue, _ *planparserv2.MembershipPreflightBudget, _ bool) (*planpb.PlanNode, *planpb.QueryInfo, int64, bool, []OrderByField, internalpb.SearchType, error) {
+		mockTestTo(t, (*SearchTask).tryGeneratePlan, func(_ *SearchTask, _ []*commonpb.KeyValuePair, _ string, _ map[string]*schemapb.TemplateValue, _ *planparserv2.MembershipPreflightBudget, _ *schemapb.FunctionScore, _ bool) (*planpb.PlanNode, *planpb.QueryInfo, int64, bool, []OrderByField, internalpb.SearchType, error) {
 			capturedPlan = &planpb.PlanNode{}
 			qi := &planpb.QueryInfo{Topk: 10, MetricType: "L2", QueryFieldId: 101, GroupByFieldId: -1}
 			return capturedPlan, qi, 0, false, nil, internalpb.SearchType_DEFAULT, nil
@@ -93,7 +93,7 @@ func TestSearchTask_NamespaceSetsPartitionIDs(t *testing.T) {
 		mockTest(t, (*metacache.MetaCache).GetPartitions, partitionIDs, nil)
 		mockTest(t, isIgnoreGrowing, false, nil)
 		mockTest(t, (*SearchTask).checkNq, int64(1), nil)
-		mockTestTo(t, (*SearchTask).tryGeneratePlan, func(_ *SearchTask, _ []*commonpb.KeyValuePair, _ string, _ map[string]*schemapb.TemplateValue, _ *planparserv2.MembershipPreflightBudget, _ bool) (*planpb.PlanNode, *planpb.QueryInfo, int64, bool, []OrderByField, internalpb.SearchType, error) {
+		mockTestTo(t, (*SearchTask).tryGeneratePlan, func(_ *SearchTask, _ []*commonpb.KeyValuePair, _ string, _ map[string]*schemapb.TemplateValue, _ *planparserv2.MembershipPreflightBudget, _ *schemapb.FunctionScore, _ bool) (*planpb.PlanNode, *planpb.QueryInfo, int64, bool, []OrderByField, internalpb.SearchType, error) {
 			plan := &planpb.PlanNode{
 				Node: &planpb.PlanNode_VectorAnns{
 					VectorAnns: &planpb.VectorANNS{
```

**File**: `internal/proxy/impl.go` (modified, +1/-2)
```diff
@@ -3010,8 +3010,7 @@ func (node *Proxy) hybridSearch(ctx context.Context, request *milvuspb.HybridSea
 
 	ctx, sp := otel.Tracer(typeutil.ProxyRole).Start(ctx, "Proxy-HybridSearch")
 	defer sp.End()
-	newSearchReq := ConvertHybridSearchToSearch(request)
-	qt := NewSearchTask(ctx, node, node.sched, newSearchReq, optimizedSearch, false, tr)
+	qt, newSearchReq := NewHybridSearchTask(ctx, node, node.sched, request, optimizedSearch, tr)
 	qt.SetCountFeatures(countFeatures)
 
 	succeeded := false
```

**File**: `internal/proxy/tasks_alias.go` (modified, +1/-0)
```diff
@@ -141,6 +141,7 @@ const (
 
 var (
 	NewSearchTask                            = dql.NewSearchTask
+	NewHybridSearchTask                      = dql.NewHybridSearchTask
 	NewQueryTask                             = dql.NewQueryTask
 	NewGetStatisticsTask                     = dql.NewGetStatisticsTask
 	NewGetCollectionStatisticsTask           = dql.NewGetCollectionStatisticsTask
```

#### Recent Merged Pull Requests:
- **PR #56408** (2026-12-04): fix: guard array Take offset access for Clang (@sijie-ni-0214)
- **PR #56398** (2026-12-04): enhance: [3.0] raise default Take output result-count limit to 1000000 (@weiliu1031)
- **PR #56393** (2026-12-04): test: [hotfix-3.0.7] fix binlog.NewReader call in struct evolution test (@huanghaoyuanhhy)
- **PR #56368** (2026-12-04): fix: [2.6] enforce array max_capacity check in upsert (@weiliu1031)
- **PR #56364** (2026-12-04): enhance: discover WAL writers through StreamingNode sessions and resolve the control channel from the catalog (@chyezh)
- **PR #56363** (2026-12-04): enhance: raise default Take output result-count limit to 1000000 (@weiliu1031)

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

## X. compute fragment compaction row budgets exactly

**RULE**:
When implementing operations in `internal/datacoord/compaction/policy/helpers.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `be22eb1e`: compute fragment compaction row budgets exactly. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/datacoord/compaction/policy/helpers.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"math/bits"
	// The product can exceed 64 bits, but the quotient is less than maxRows.
	hi, lo := bits.Mul64(uint64(maxRows), uint64(planMaxSize))
	rows, _ := bits.Div64(hi, lo, uint64(expectedSize))
	return max(int64(rows), 1)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	return max(int64(float64(maxRows)*float64(planMaxSize)/float64(expectedSize)), 1)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `be22eb1e` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
