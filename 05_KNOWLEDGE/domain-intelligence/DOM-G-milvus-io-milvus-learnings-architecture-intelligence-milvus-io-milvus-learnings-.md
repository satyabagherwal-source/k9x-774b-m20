# Domain G — Architecture Intelligence: Architecture Intelligence: milvus-io-milvus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T06:44:59.294Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T06:44:59.294Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io-milvus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source**: github ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Source Version**: `fa4b3a57`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-02T06:44:52.642Z  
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
> **Harvest Timestamp**: 2026-12-02T06:44:52.636Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46784 stars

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
- **Issue #56275** (2026-12-01): **fix: [3.0] reload segment version before retrying CAS in IncreaseVersion (#55253)**
  *Symptoms*: Cherry-pick from master pr: #55253  issue: #54145  Every loaded segment on a QueryNode has a version number that only ever goes up. `IncreaseVersion` raises it with a compare-and-swap: it reads the current version, then asks the segment to replace that exact value with the new one. If the stored value is no longer the one it read, the swap is refused and the loop tries again.  The loop never re-reads the version, though. It keeps offering the same old value, so once another updater has pushed the version past the target, every attempt is refused and the loop runs forever. The caller waiting on that segment load never returns.  This change re-reads the version after each refused swap. If it is still below the target, the swap is retried as before. If it has already moved past the target, the loop stops and the action returns false, which is what it already does when the version was too high to begin with.  Added a case to `TestIncreaseVersion` where the version moves ahead between the first read and the swap. It fails on master and passes with the fix. The existing cases are unchanged.

- **Issue #56261** (2026-12-02): **enhance: remove duplicate validateLoadFieldsList**
  *Symptoms*: When #54050 extracted Proxy DDL tasks into internal/proxy/ddl, the validateLoadFieldsList helper left in internal/proxy/util.go became dead code: the DDL path calls only the copy in internal/proxy/ddl/util_ddl.go, and nothing references the old one outside its own unit test.  Remove the duplicate helper and move its test cases to internal/proxy/ddl/util_ddl_test.go, where they now run against the live implementation. The "part_key_not_loaded" case is fixed to skip loading the partition key field so the partition-key rejection branch is actually exercised (it previously duplicated "pk_not_loaded"). The "no_vector_field_schema" case keeps scalar-only collections valid and "vector_not_loaded" keeps rejecting schemas where every vector field is configured to skip loading.  issue: #56240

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

### Incident Patch 1: `8193ba35` (2026-12-02)
**Commit Message**: fix: retry etcd availability failures during component startup (#55988)

issue: #55757

### What changed

A component restarted during an etcd outage can hit its first dial
timeout and exit again. Kubelet then controls when it gets another
chance to start. This patch keeps the process waiting for etcd during
bootstrap, before it can advertise readiness.

- Wait for a successful linearizable read of the remote configuration
before MixCoord selects the WAL or persists immutable settings. On
master, an unauthenticated client can be constructed while etcd is
offline. If the earlier best-effort configuration load failed, index the
recovered snapshot and invalidate cached local defaults.
- Initialize the shared KV client before its first consumer. Apply the
same retry policy to component-owned clients. Each attempt retains its
own timeout. Availability errors back off with jitter up to three
seconds between attempts. A bootstrap read can wake a gRPC connection in
transient failure so its independent reconnect timer does not delay the
next attempt. Permanent errors such as rejected credentials propagate
immediately.
- Cancel bootstrap reads, dials and backoff on shutdown. Once components


**File**: `cmd/roles/roles.go` (modified, +73/-51)
```diff
@@ -150,7 +150,7 @@ func cleanLocalDir(path string) {
 	}
 }
 
-func runComponent[T component](ctx context.Context,
+func runComponent[T component](ctx context.Context, shutdown <-chan struct{},
 	localMsg bool,
 	creator func(context.Context, dependency.Factory) (T, error),
 	metricRegister func(*prometheus.Registry),
@@ -186,7 +186,12 @@ func runComponent[T component](ctx context.Context,
 		return role, nil
 	})
 
-	<-sign
+	// A creator may still be waiting for etcd. Let the readiness wait cancel
+	// incomplete startup even if the synchronous preparation has not returned.
+	select {
+	case <-sign:
+	case <-shutdown:
+	}
 	return future
 }
 
@@ -229,11 +234,11 @@ func (mr *MilvusRoles) printLDPreLoad() {
 }
 
 func (mr *MilvusRoles) runProxy(ctx context.Context, localMsg bool) *conc.Future[component] {
-	return runComponent(ctx, localMsg, components.NewProxy, metrics.RegisterProxy)
+	return runComponent(ctx, mr.closed, localMsg, components.NewProxy, metrics.RegisterProxy)
 }
 
 func (mr *MilvusRoles) runMixCoord(ctx context.Context, localMsg bool) *conc.Future[component] {
-	return runComponent(ctx, localMsg, components.NewMixCoord, metrics.RegisterMixCoord)
+	return runComponent(ctx, mr.closed, localMsg, components.NewMixCoord, metrics.RegisterMixCoord)
 }
 
 func (mr *MilvusRoles) runQueryNode(ctx context.Context, localMsg bool) *conc.Future[component] {
@@ -244,19 +249,19 @@ func (mr *MilvusRoles) runQueryNode(ctx context.Context, localMsg bool) *conc.Fu
 		// under posix mode, this clean task will be done by mixcoord
 		cleanLocalDir(queryDataLocalPath)
 	}
-	return runComponent(ctx, localMsg, components.NewQueryNode, metrics.RegisterQueryNode)
+	return runComponent(ctx, mr.closed, localMsg, components.NewQueryNode, metrics.RegisterQueryNode)
 }
 
 func (mr *MilvusRoles) runStreamingNode(ctx context.Context, localMsg bool) *conc.Future[component] {
-	return runComponent(ctx, localMsg, components.NewStreamingNode, metrics.RegisterStreamingNode)
+	return runComponent(ctx, mr.closed, localMsg, components.NewStreamingNode, metrics.RegisterStreamingNode)
 }
 
 func (mr *MilvusRoles) runDataNode(ctx context.Context, localMsg bool) *conc.Future[component] {
-	return runComponent(ctx, localMsg, components.NewDataNode, metrics.RegisterDataNode)
+	return runComponent(ctx, mr.closed, localMsg, components.NewDataNode, metrics.RegisterDataNode)
 }
 
 func (mr *MilvusRoles) runCDC(ctx context.Context, localMsg bool) *conc.Future[component] {
-	return runComponent(ctx, localMsg, components.NewCDC, metrics.RegisterCDC)
+	return runComponent(ctx, mr.closed, localMsg, components.NewCDC, metrics.RegisterCDC)
 }
 
 func (mr *MilvusRoles) resolveFileResourceMode() fileresource.Mode {
@@ -297,36 +302,34 @@ func (mr *MilvusRoles) waitForAllComponentsReady(cancel context.CancelFunc, comp
 	}
 	componentMap := make(map[string]component, len(componentFutureMap))
 	mr.startupCanceledBySignal.Store(false)
-	readyCount := 0
 	for {
 		index, _, _ := reflect.Select(selectCases)
 		if index == 0 {
+			if len(futures) > 0 && lo.EveryBy(futures, (*conc.Future[component]).Done) {
+				// All roles finished before we observed shutdown. Collect their
+				// results with the component context intact for ordered Stop.
+				selectCases[0].Chan = reflect.Value{}
+				continue
+			}
 			mr.startupCanceledBySignal.Store(true)
 			mlog.Warn(context.TODO(), "components are not ready before closing, wait for the start of components to be canceled...")
 			cancel()
 			return nil, context.Canceled
-		} else {
-			role := roles[index-1]
-			component, err := futures[index-1].Await()
-			readyCount++
-			if err != nil {
-				mlog.Warn(context.TODO(), "component is not ready before closing", mlog.String("role", role), mlog.Err(err))
-				cancel()
-				return nil, err
-			} else {
-				componentMap[role] = &stopOnceComponent{component: component}
-				mlog.Info(context.TODO(), "component is ready", mlog.String("role", role))
-			}
 		}
-		selectCases[index] = reflect.SelectCase{
-			Dir:  reflect.SelectRecv,
-			Chan: reflect.ValueOf(nil),
+		role := roles[index-1]
+		component, err := futures[index-1].Await()
+		if err != nil {
+			mlog.Warn(context.TODO(), "component is not ready before closing", mlog.String("role", role), mlog.Err(err))
+			cancel()
+			return nil, err
 		}
-		if readyCount == len(componentFutureMap) {
-			break
+		componentMap[role] = &stopOnceComponent{component: component}
+		mlog.Info(context.TODO(), "component is ready", mlog.String("role", role))
+		if len(componentMap) == len(futures) {
+			return componentMap, nil
 		}
+		selectCases[index].Chan = reflect.Value{}
 	}
-	return componentMap, nil
 }
 
 func (mr *MilvusRoles) setupLogger() {
@@ -393,7 +396,7 @@ func setupPrometheusHTTPServer(r *internalmetrics.MilvusRegistry) {
 	})
 }
 
-func (mr *MilvusRoles) handleSignals() func() {
+func (mr *MilvusRoles) handleSignals(cancelStartup context.CancelFunc) func() {
 	sign := make(chan struct{})
 	done := make(chan struct{})
```

**File**: `cmd/roles/stop_once_test.go` (modified, +34/-0)
```diff
@@ -91,3 +91,37 @@ func TestWaitForAllComponentsReadyStopsOnce(t *testing.T) {
 	require.NoError(t, mixCoord.Stop()) // shutdown after SIGTERM
 	assert.EqualValues(t, 1, inner.stops.Load())
 }
+
+func TestShutdownAtComponentReadiness(t *testing.T) {
+	t.Run("all ready", func(t *testing.T) {
+		ctx, cancel := context.WithCancel(t.Context())
+		defer cancel()
+		mr := NewMilvusRoles()
+		node := newCountingComponent(nil)
+		f := conc.Go(func() (component, error) { return node, nil })
+		<-f.Inner()
+		close(mr.closed)
+		for i := 0; i < 32; i++ {
+			roles, err := mr.waitForAllComponentsReady(cancel, map[string]*conc.Future[component]{"node": f})
+			require.NoError(t, err)
+			require.NoError(t, ctx.Err())
+			if i == 0 {
+				require.NoError(t, roles["node"].Stop())
+			}
+		}
+		require.EqualValues(t, 1, node.stops.Load())
+	})
+	t.Run("still starting", func(t *testing.T) {
+		ctx, cancel := context.WithCancel(t.Context())
+		defer cancel()
+		mr := NewMilvusRoles()
+		pending := conc.Go(func() (component, error) {
+			<-ctx.Done()
+			return nil, ctx.Err()
+		})
+		close(mr.closed)
+		_, err := mr.waitForAllComponentsReady(cancel, map[string]*conc.Future[component]{"node": pending})
+		require.ErrorIs(t, err, context.Canceled)
+		require.ErrorIs(t, pending.Err(), context.Canceled)
+	})
+}
```

**File**: `internal/distributed/datanode/service.go` (modified, +1/-13)
```diff
@@ -40,7 +40,6 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/proto/internalpb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/workerpb"
 	"github.com/milvus-io/milvus/pkg/v3/tracer"
-	"github.com/milvus-io/milvus/pkg/v3/util/etcd"
 	"github.com/milvus-io/milvus/pkg/v3/util/funcutil"
 	"github.com/milvus-io/milvus/pkg/v3/util/interceptor"
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
@@ -216,18 +215,7 @@ func (s *Server) Stop() (err error) {
 func (s *Server) init() error {
 	etcdConfig := &paramtable.Get().EtcdCfg
 
-	etcdCli, err := etcd.CreateEtcdClient(
-		etcdConfig.UseEmbedEtcd.GetAsBool(),
-		etcdConfig.EtcdEnableAuth.GetAsBool(),
-		etcdConfig.EtcdAuthUserName.GetValue(),
-		etcdConfig.EtcdAuthPassword.GetValue(),
-		etcdConfig.EtcdUseSSL.GetAsBool(),
-		etcdConfig.Endpoints.GetAsStrings(),
-		etcdConfig.EtcdTLSCert.GetValue(),
-		etcdConfig.EtcdTLSKey.GetValue(),
-		etcdConfig.EtcdTLSCACert.GetValue(),
-		etcdConfig.EtcdTLSMinVersion.GetValue(),
-		etcdConfig.ClientOptions()...)
+	etcdCli, err := etcdConfig.NewClientAtStartup(s.ctx)
 	if err != nil {
 		mlog.Error(s.ctx, "failed to connect to etcd", mlog.Err(err))
 		return err
```

**File**: `internal/distributed/mixcoord/service.go` (modified, +1/-13)
```diff
@@ -47,7 +47,6 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/proto/rootcoordpb"
 	"github.com/milvus-io/milvus/pkg/v3/tracer"
 	"github.com/milvus-io/milvus/pkg/v3/util"
-	"github.com/milvus-io/milvus/pkg/v3/util/etcd"
 	"github.com/milvus-io/milvus/pkg/v3/util/funcutil"
 	"github.com/milvus-io/milvus/pkg/v3/util/interceptor"
 	"github.com/milvus-io/milvus/pkg/v3/util/netutil"
@@ -152,18 +151,7 @@ func (s *Server) init() error {
 
 	mlog.Info(s.ctx, "init params done..")
 
-	etcdCli, err := etcd.CreateEtcdClient(
-		etcdConfig.UseEmbedEtcd.GetAsBool(),
-		etcdConfig.EtcdEnableAuth.GetAsBool(),
-		etcdConfig.EtcdAuthUserName.GetValue(),
-		etcdConfig.EtcdAuthPassword.GetValue(),
-		etcdConfig.EtcdUseSSL.GetAsBool(),
-		etcdConfig.Endpoints.GetAsStrings(),
-		etcdConfig.EtcdTLSCert.GetValue(),
-		etcdConfig.EtcdTLSKey.GetValue(),
-		etcdConfig.EtcdTLSCACert.GetValue(),
-		etcdConfig.EtcdTLSMinVersion.GetValue(),
-		etcdConfig.ClientOptions()...)
+	etcdCli, err := etcdConfig.NewClientAtStartup(s.ctx)
 	if err != nil {
 		mlog.Warn(s.ctx, "MixCoord connect to etcd failed", mlog.Err(err))
 		return err
```

**File**: `internal/distributed/proxy/service.go` (modified, +1/-13)
```diff
@@ -70,7 +70,6 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/proto/proxypb"
 	"github.com/milvus-io/milvus/pkg/v3/tracer"
 	"github.com/milvus-io/milvus/pkg/v3/util"
-	"github.com/milvus-io/milvus/pkg/v3/util/etcd"
 	"github.com/milvus-io/milvus/pkg/v3/util/interceptor"
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/metricsinfo"
@@ -587,18 +586,7 @@ func (s *Server) init() error {
 	serviceName := fmt.Sprintf("Proxy ip: %s, port: %d", Params.IP, Params.Port.GetAsInt())
 	mlog.Info(context.TODO(), "init Proxy's tracer done", mlog.String("service name", serviceName))
 
-	etcdCli, err := etcd.CreateEtcdClient(
-		etcdConfig.UseEmbedEtcd.GetAsBool(),
-		etcdConfig.EtcdEnableAuth.GetAsBool(),
-		etcdConfig.EtcdAuthUserName.GetValue(),
-		etcdConfig.EtcdAuthPassword.GetValue(),
-		etcdConfig.EtcdUseSSL.GetAsBool(),
-		etcdConfig.Endpoints.GetAsStrings(),
-		etcdConfig.EtcdTLSCert.GetValue(),
-		etcdConfig.EtcdTLSKey.GetValue(),
-		etcdConfig.EtcdTLSCACert.GetValue(),
-		etcdConfig.EtcdTLSMinVersion.GetValue(),
-		etcdConfig.ClientOptions()...)
+	etcdCli, err := etcdConfig.NewClientAtStartup(s.ctx)
 	if err != nil {
 		mlog.Debug(context.TODO(), "Proxy connect to etcd failed", mlog.Err(err))
 		return err
```

**File**: `internal/distributed/querynode/service.go` (modified, +1/-13)
```diff
@@ -46,7 +46,6 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/proto/internalpb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/querypb"
 	"github.com/milvus-io/milvus/pkg/v3/tracer"
-	"github.com/milvus-io/milvus/pkg/v3/util/etcd"
 	"github.com/milvus-io/milvus/pkg/v3/util/funcutil"
 	"github.com/milvus-io/milvus/pkg/v3/util/interceptor"
 	"github.com/milvus-io/milvus/pkg/v3/util/netutil"
@@ -144,18 +143,7 @@ func (s *Server) init() error {
 
 	mlog.Debug(s.ctx, "QueryNode", mlog.Int("port", s.listener.Port()))
 
-	etcdCli, err := etcd.CreateEtcdClient(
-		etcdConfig.UseEmbedEtcd.GetAsBool(),
-		etcdConfig.EtcdEnableAuth.GetAsBool(),
-		etcdConfig.EtcdAuthUserName.GetValue(),
-		etcdConfig.EtcdAuthPassword.GetValue(),
-		etcdConfig.EtcdUseSSL.GetAsBool(),
-		etcdConfig.Endpoints.GetAsStrings(),
-		etcdConfig.EtcdTLSCert.GetValue(),
-		etcdConfig.EtcdTLSKey.GetValue(),
-		etcdConfig.EtcdTLSCACert.GetValue(),
-		etcdConfig.EtcdTLSMinVersion.GetValue(),
-		etcdConfig.ClientOptions()...)
+	etcdCli, err := etcdConfig.NewClientAtStartup(s.ctx)
 	if err != nil {
 		mlog.Debug(s.ctx, "QueryNode connect to etcd failed", mlog.Err(err))
 		return err
```

**File**: `internal/util/dependency/kv/kv_client_handler.go` (modified, +29/-28)
```diff
@@ -1,12 +1,13 @@
 package kvfactory
 
 import (
-	"fmt"
+	"context"
 	"sync"
 
+	"github.com/cockroachdb/errors"
 	clientv3 "go.etcd.io/etcd/client/v3"
 
-	"github.com/milvus-io/milvus/pkg/v3/util/etcd"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 )
 
@@ -17,7 +18,7 @@ var getEtcdAndPathFunction = getEtcdAndPath
 type etcdClientCreator struct {
 	mu       sync.Mutex
 	client   *clientv3.Client
-	rootpath *string
+	rootpath string
 }
 
 // Returns an Etcd client and the metaRootPath, if an error is hit, will panic.
@@ -34,45 +35,45 @@ func CloseEtcdClient() {
 	defer clientCreator.mu.Unlock()
 	if clientCreator.client != nil {
 		err := clientCreator.client.Close()
-		if err != nil {
+		if err != nil && !errors.Is(err, context.Canceled) {
 			panic(err)
 		}
 	}
 	clientCreator.client = nil
-	clientCreator.rootpath = nil
+	clientCreator.rootpath = ""
 }
 
 // Returns an Etcd client and the metaRootPath, if an error is hit, will panic
 func getEtcdAndPath() (*clientv3.Client, string) {
 	clientCreator.mu.Lock()
 	defer clientCreator.mu.Unlock()
-	// If client/path doesn’t exist, create a new one
 	if clientCreator.client == nil {
-		var err error
-		clientCreator.client, err = createEtcdClient()
+		client, err := paramtable.Get().EtcdCfg.NewClient(context.Background())
 		if err != nil {
-			panic(fmt.Errorf("failed to create etcd client: %w", err))
+			panic(merr.Wrap(err, "failed to create etcd client"))
 		}
-		path := paramtable.Get().EtcdCfg.MetaRootPath.GetValue()
-		clientCreator.rootpath = &path
+		clientCreator.setClient(client)
+	}
+	return clientCreator.client, clientCreator.rootpath
+}
+
+// InitEtcdClient initializes the shared client before starting any component.
+// Subsequent GetEtcdAndPath calls reuse it throughout the process lifetime.
+func InitEtcdClient(ctx context.Context) error {
+	clientCreator.mu.Lock()
+	defer clientCreator.mu.Unlock()
+	if clientCreator.client != nil {
+		return nil
+	}
+	client, err := paramtable.Get().EtcdCfg.NewClientAtStartup(ctx)
+	if err != nil {
+		return err
 	}
-	return clientCreator.client, *clientCreator.rootpath
+	clientCreator.setClient(client)
+	return nil
 }
 
-// Function that calls the Etcd constructor
-func createEtcdClient() (*clientv3.Client, error) {
-	cfg := &paramtable.Get().ServiceParam
-	options := cfg.EtcdCfg.ClientOptions()
-	return etcd.CreateEtcdClient(
-		cfg.EtcdCfg.UseEmbedEtcd.GetAsBool(),
-		cfg.EtcdCfg.EtcdEnableAuth.GetAsBool(),
-		cfg.EtcdCfg.EtcdAuthUserName.GetValue(),
-		cfg.EtcdCfg.EtcdAuthPassword.GetValue(),
-		cfg.EtcdCfg.EtcdUseSSL.GetAsBool(),
-		cfg.EtcdCfg.Endpoints.GetAsStrings(),
-		cfg.EtcdCfg.EtcdTLSCert.GetValue(),
-		cfg.EtcdCfg.EtcdTLSKey.GetValue(),
-		cfg.EtcdCfg.EtcdTLSCACert.GetValue(),
-		cfg.EtcdCfg.EtcdTLSMinVersion.GetValue(),
-		options...)
+func (creator *etcdClientCreator) setClient(client *clientv3.Client) {
+	creator.rootpath = paramtable.Get().EtcdCfg.MetaRootPath.GetValue()
+	creator.client = client
 }
```

**File**: `internal/util/dependency/kv/kv_client_handler_test.go` (added, +38/-0)
```diff
@@ -0,0 +1,38 @@
+// Licensed to the LF AI & Data foundation under one
+// or more contributor license agreements. See the NOTICE file
+// distributed with this work for additional information
+// regarding copyright ownership. The ASF licenses this file
+// to you under the Apache License, Version 2.0 (the
+// "License"); you may not use this file except in compliance
+// with the License. You may obtain a copy of the License at
+//
+//	http://www.apache.org/licenses/LICENSE-2.0
+//
+// Unless required by applicable law or agreed to in writing, software
+// distributed under the License is distributed on an "AS IS" BASIS,
+// WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
+// See the License for the specific language governing permissions and
+// limitations under the License.
+
+package kvfactory
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+	clientv3 "go.etcd.io/etcd/client/v3"
+)
+
+func TestCloseEtcdClientDuringStartupShutdown(t *testing.T) {
+	ctx, cancel := context.WithCancel(t.Context())
+	client := clientv3.NewCtxClient(ctx)
+	original := clientCreator
+	clientCreator = &etcdClientCreator{client: client, rootpath: "test/meta"}
+	t.Cleanup(func() { clientCreator = original })
+
+	cancel()
+	CloseEtcdClient()
+	require.Nil(t, clientCreator.client)
+	require.Empty(t, clientCreator.rootpath)
+}
```

---

### Incident Patch 2: `29c7cd73` (2026-12-01)
**Commit Message**: fix: propagate subprocess exit status from supervisor after cleanup (#55656)

issue: #55604

### What problem does this PR solve?

With `--run-with-subprocess`, the supervisor currently propagates
positive exit codes only for `run` children. A signal-terminated child
or a failing child of another command can still leave the supervisor
reporting success.

### What is changed and how does it work?

- Extract subprocess supervision into `superviseSubprocess`, preserving
every nonzero child exit status and mapping signal termination to `128 +
signal`.
- Complete session cleanup, deferred server-info file removal, signal
unregistration, and deferred leak checks before `Main` exits. Keep
normal return on exit status `0`.
- Return `1` on child start failure and preserve the child's status when
session cleanup fails.
- Skip parameter initialization when no child session information is
available.
- Retain master's startup-error propagation and regression tests,
including the embedded entry point's normal-return behavior. Update the
argument-preservation test to assert the status returned by `runMain`.
- Use `mlog` for supervisor logs.

### Validation

Rebased onto master `bf5f21976d9` to re

**File**: `cmd/milvus/main_entry.go` (modified, +90/-57)
```diff
@@ -17,17 +17,19 @@
 package milvus
 
 import (
+	"context"
 	"fmt"
-	"log"
 	"os"
 	"os/exec"
 	"os/signal"
 	"strings"
+	"syscall"
 
 	"golang.org/x/exp/slices"
 
 	"github.com/milvus-io/milvus/cmd/asan"
 	"github.com/milvus-io/milvus/internal/util/sessionutil"
+	"github.com/milvus-io/milvus/pkg/v3/mlog"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 )
 
@@ -41,6 +43,12 @@ import (
 // which on os.Args was invisible and on an exported API would hand the caller
 // back a shortened vector with a cleared tail, so it deletes from a copy.
 //
+// On a zero exit status, Main returns normally after session cleanup and
+// deferred checks complete. On a nonzero status (including a failed or
+// signal-terminated subprocess under --run-with-subprocess, a subprocess start
+// failure, or invalid --native-profile arguments), Main finishes cleanup and
+// deferred checks first and then calls os.Exit with the resulting status code.
+//
 // A distribution installs its compiled-in hook and coordinator engine
 // (pkg/extension) before calling Main; nothing runs earlier than the first
 // line here except package initialization.
@@ -60,73 +68,98 @@ func runMain(args []string) int {
 
 	// execute command as a subprocess if the command contains "--run-with-subprocess"
 	if subArgs, runSubprocess := subprocessArgs(args); runSubprocess {
-		log.Println("run subprocess with cmd:", subArgs) //nolint:gosec // args are from os.Args, not user input
+		return superviseSubprocess(subArgs, profileEnv, defaultCleanChildSession)
+	}
+
+	if err := runMilvus(args); err != nil {
+		return 1
+	}
+	return 0
+}
 
-		/* #nosec G204 */
-		cmd := exec.Command(subArgs[0], subArgs[1:]...) //nolint:gosec // args are from os.Args, not user input
-		cmd.Env = profileEnv
+func superviseSubprocess(subArgs, profileEnv []string, cleanChild func(pid int) error) int {
+	mlog.Info(context.TODO(), "run subprocess", mlog.Strings("args", subArgs))
 
-		cmd.Stdout = os.Stdout
-		cmd.Stderr = os.Stderr
+	sc := make(chan os.Signal, 8)
+	signal.Notify(sc)
+	defer signal.Stop(sc)
 
-		if err := cmd.Start(); err != nil {
-			// Command not found on PATH, not executable, &c.
-			log.Fatal(err)
-		}
+	/* #nosec G204 */
+	cmd := exec.Command(subArgs[0], subArgs[1:]...) //nolint:gosec // args are from os.Args, not user input
+	cmd.Env = profileEnv
 
-		// wait for the command to finish
-		waitCh := make(chan error, 1)
-		go func() {
-			waitCh <- cmd.Wait()
-			close(waitCh)
-		}()
-
-		sc := make(chan os.Signal, 1)
-		signal.Notify(sc)
-
-		// Need a for loop to handle multiple signals
-		for {
-			select {
-			case sig := <-sc:
-				if err := cmd.Process.Signal(sig); err != nil {
-					log.Println("error sending signal", sig, err)
-				}
-			case err := <-waitCh:
-				// clean session
-				paramtable.Init()
-				params := paramtable.Get()
-				if len(subArgs) >= 3 {
-					metaPath := params.EtcdCfg.MetaRootPath.GetValue()
-					endpoints := params.EtcdCfg.Endpoints.GetValue()
-					etcdEndpoints := strings.Split(endpoints, ",")
-
-					sessionSuffix := sessionutil.GetSessions(cmd.Process.Pid)
-					defer sessionutil.RemoveServerInfoFile(cmd.Process.Pid)
-
-					if err := CleanSession(metaPath, etcdEndpoints, sessionSuffix); err != nil {
-						log.Println("clean session failed", err.Error())
-					}
-				}
+	cmd.Stdout = os.Stdout
+	cmd.Stderr = os.Stderr
+
+	if err := cmd.Start(); err != nil {
+		// Command not found on PATH, not executable, &c.
+		mlog.Error(context.TODO(), "start subprocess failed", mlog.Err(err))
+		return 1
+	}
 
-				if err != nil {
-					log.Println("subprocess exit, ", err.Error())
-					// A run child can reject startup before creating any sessions,
-					// including when its FIPS checks fail. Report its status to the caller.
-					if code := cmd.ProcessState.ExitCode(); code > 0 && len(subArgs) > 1 && subArgs[1] == RunCmd {
-						return code
-					}
-				} else {
-					log.Println("exit code:", cmd.ProcessState.ExitCode())
+	// wait for the command to finish
+	waitCh := make(chan error, 1)
+	go func() {
+		waitCh <- cmd.Wait()
+		close(waitCh)
+	}()
+
+	// Need a for loop to handle multiple signals
+	for {
+		select {
+		case sig := <-sc:
+			if err := cmd.Process.Signal(sig); err != nil {
+				mlog.Warn(context.TODO(), "error sending signal", mlog.Stringer("signal", sig), mlog.Err(err))
+			}
+		case waitErr := <-waitCh:
+			// clean session
+			if len(subArgs) >= 3 && cleanChild != nil {
+				if cleanErr := cleanChild(cmd.Process.Pid); cleanErr != nil {
+					mlog.Warn(context.TODO(), "clean session failed", mlog.Err(cleanErr))
 				}
-				return 0
 			}
+
+			if waitErr != nil {
+				mlog.Warn(context.TODO(), "subprocess exit", mlog.Err(waitErr))
+			} else {
+				mlog.Info(context.TODO(), "subprocess exit", mlog.Int("exitCode", cmd.ProcessState.ExitCode()))
+			}
+			return subprocessExitCode(waitErr, cmd.ProcessState)
 		}
 	}
+}
 
-	if err := runMilvus(args); err != nil {
-		return 1
+func defaultCleanChildSession(pid in
```

**File**: `cmd/milvus/main_entry_test.go` (modified, +404/-2)
```diff
@@ -17,19 +17,40 @@
 package milvus
 
 import (
+	"bytes"
 	"context"
+	"fmt"
 	"os"
+	"os/exec"
+	"os/signal"
+	"path"
 	"path/filepath"
 	"strconv"
+	"strings"
+	"syscall"
 	"testing"
+	"time"
 
 	"github.com/bytedance/mockey"
 	"github.com/cockroachdb/errors"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
 
+	"github.com/milvus-io/milvus/cmd/components"
 	"github.com/milvus-io/milvus/cmd/roles"
+	grpcproxy "github.com/milvus-io/milvus/internal/distributed/proxy"
 	"github.com/milvus-io/milvus/internal/util/sessionutil"
+	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
+)
+
+const (
+	supervisorHelperRoleEnv   = "MILVUS_TEST_SUPERVISOR_ROLE"
+	supervisorHelperActionEnv = "MILVUS_TEST_SUPERVISOR_ACTION"
+	supervisorHelperCodeEnv   = "MILVUS_TEST_SUPERVISOR_CODE"
+	supervisorHelperSignalEnv = "MILVUS_TEST_SUPERVISOR_SIGNAL"
+	supervisorHelperDirEnv    = "MILVUS_TEST_SUPERVISOR_DIR"
+	supervisorHelperTargetEnv = "MILVUS_TEST_SUPERVISOR_TARGET_BIN"
+	supervisorHelperServerEnv = "MILVUS_TEST_SUPERVISOR_SERVER_ID"
 )
 
 // Main must return normally on too few arguments, taking the usage branch
@@ -69,6 +90,387 @@ func TestSubprocessArgsWithoutTheMarker(t *testing.T) {
 	assert.Equal(t, args, subArgs, "no marker means no strip")
 }
 
+func TestRunMainInvalidNativeProfileReturnsNonZero(t *testing.T) {
+	code := runMain([]string{"milvus", "run", "standalone", "--native-profile=not-a-bool"})
+	assert.Equal(t, 1, code)
+}
+
+func TestSubprocessExitCodeFallbackOnNilState(t *testing.T) {
+	assert.Equal(t, 0, subprocessExitCode(nil, nil))
+	assert.Equal(t, 1, subprocessExitCode(errors.New("wait failed"), nil))
+}
+
+func TestSuperviseSubprocessWithStubbedCleanup(t *testing.T) {
+	t.Run("start failure returns 1 without calling session cleanup", func(t *testing.T) {
+		cleanupCalled := false
+		missingBin := filepath.Join(t.TempDir(), "does-not-exist")
+		code := superviseSubprocess([]string{missingBin, "run", "standalone"}, os.Environ(), func(pid int) error {
+			cleanupCalled = true
+			return nil
+		})
+		assert.Equal(t, 1, code)
+		assert.False(t, cleanupCalled)
+	})
+
+	t.Run("cleanup failure preserves child nonzero exit status", func(t *testing.T) {
+		var cleanedPid int
+		env := append(os.Environ(),
+			supervisorHelperRoleEnv+"=child",
+			supervisorHelperActionEnv+"=exit",
+			supervisorHelperCodeEnv+"=7",
+			supervisorHelperDirEnv+"="+t.TempDir(),
+		)
+		code := superviseSubprocess(
+			[]string{os.Args[0], "-test.run=^TestSupervisorHelperProcess$", "standalone"},
+			env,
+			func(pid int) error {
+				cleanedPid = pid
+				return errors.New("simulated etcd failure")
+			},
+		)
+		assert.Equal(t, 7, code)
+		assert.Greater(t, cleanedPid, 0)
+	})
+
+	t.Run("cleanup failure keeps successful child exit zero", func(t *testing.T) {
+		var cleanedPid int
+		env := append(os.Environ(),
+			supervisorHelperRoleEnv+"=child",
+			supervisorHelperActionEnv+"=exit",
+			supervisorHelperCodeEnv+"=0",
+			supervisorHelperDirEnv+"="+t.TempDir(),
+		)
+		code := superviseSubprocess(
+			[]string{os.Args[0], "-test.run=^TestSupervisorHelperProcess$", "standalone"},
+			env,
+			func(pid int) error {
+				cleanedPid = pid
+				return errors.New("simulated etcd failure")
+			},
+		)
+		assert.Equal(t, 0, code)
+		assert.Greater(t, cleanedPid, 0)
+	})
+}
+
+func writeSupervisorHelperMarker(dir, name, content string) {
+	if dir == "" {
+		return
+	}
+	_ = os.WriteFile(filepath.Join(dir, name), []byte(content), 0o600) //nolint:gosec // test-only marker under t.TempDir()
+}
+
+// TestSupervisorHelperProcess serves as both the outer supervisor helper and
+// the inner child process when invoked by TestMainSubprocessExitPropagation.
+func TestSupervisorHelperProcess(t *testing.T) {
+	role := os.Getenv(supervisorHelperRoleEnv)
+	if role == "" {
+		return
+	}
+
+	dir := os.Getenv(supervisorHelperDirEnv)
+	switch role {
+	case "supervisor":
+		require.NoError(t, os.Setenv(supervisorHelperRoleEnv, "child"))
+		bin := os.Args[0]
+		if targetBin := os.Getenv(supervisorHelperTargetEnv); targetBin != "" {
+			bin = targetBin
+		}
+		Main([]string{bin, "-test.run=^TestSupervisorHelperProcess$", "standalone", "--run-with-subprocess"})
+		writeSupervisorHelperMarker(dir, "main_returned", "ok")
+		os.Exit(0)
+
+	case "child":
+		writeSupervisorHelperMarker(dir, "child_pid", strconv.Itoa(os.Getpid()))
+		if rawID := os.Getenv(supervisorHelperServerEnv); rawID != "" {
+			serverID, err := strconv.ParseInt(rawID, 10, 64)
+			if err == nil {
+				sessionutil.SaveServerInfo(typeutil.MixCoordRole, serverID)
+			}
+		}
+
+		switch os.Getenv(supervisorHelperActionEnv) {
+		case "exit":
+			code, _ := strconv.Atoi(os.Getenv(supervisorHelperCodeEnv))
+			os.Exit(code)
+		case "signal":
+			sigNum, _ := strconv.Atoi(os.Getenv(supervisorHelperSignalEnv))
+			sig := syscall.Signal(sigNum)
+			signal.Reset(sig)
+			_ = syscall.Kill(os.Getpid(), sig)
+			time.Sleep(5 * time.Second)
+			os.Exit(0)
+		case "wait-signal":
+		
```

**File**: `cmd/milvus/session_cleanup_test.go` (modified, +7/-1)
```diff
@@ -34,6 +34,12 @@ import (
 )
 
 func newSessionCleanupEtcd(t *testing.T) *clientv3.Client {
+	t.Helper()
+	client, _ := newSessionCleanupEtcdWithEndpoint(t)
+	return client
+}
+
+func newSessionCleanupEtcdWithEndpoint(t *testing.T) (*clientv3.Client, string) {
 	t.Helper()
 	endpoint := func() url.URL {
 		listener, err := net.Listen("tcp", "127.0.0.1:0")
@@ -60,7 +66,7 @@ func newSessionCleanupEtcd(t *testing.T) *clientv3.Client {
 	}
 	client := v3client.New(server.Server)
 	t.Cleanup(func() { _ = client.Close() })
-	return client
+	return client, cfg.ListenClientUrls[0].Host
 }
 
 func sessionCleanupJSON(serverID int64) string {
```

**File**: `internal/util/function/manager_resource_test.go` (modified, +4/-3)
```diff
@@ -119,6 +119,10 @@ func TestRunnerJoinsNativeBuildWithoutPreparingAgain(t *testing.T) {
 			if cancelBeforeJoin {
 				firstCancel()
 				require.ErrorIs(t, receiveRunnerResult(t, firstDone), context.Canceled)
+				// The caller can return before its canceled worker leaves waitInit.
+				// Drain that call before reusing mockey's Origin wrapper, whose
+				// argument adapter is shared. The native build stays blocked.
+				receiveRunnerResult(t, waitExited)
 			}
 			secondCtx := &runnerWaitContext{Context: t.Context(), waiting: make(chan struct{})}
 			go func() { secondDone <- entry.ensureRunner(secondCtx) }()
@@ -135,9 +139,6 @@ func TestRunnerJoinsNativeBuildWithoutPreparingAgain(t *testing.T) {
 			unblock()
 			require.NoError(t, receiveRunnerResult(t, secondDone))
 			receiveRunnerResult(t, waitExited)
-			if cancelBeforeJoin {
-				receiveRunnerResult(t, waitExited)
-			}
 			require.NoError(t, entry.ensureRunner(t.Context()))
 			require.Equal(t, 1, prepare.Times())
 			require.Equal(t, 1, build.Times())
```

---

### Incident Patch 3: `b60787f9` (2026-12-01)
**Commit Message**: fix: Isolate backup read keys from import writer keys (#55726)

issue: #55664

### Problem

When a live encryption zone and one or more historical backups share an
`ez_id` on the same worker, registering a backup keyset into the
worker's writable cipher cache can overwrite or collide with the
destination collection's active key generation. Subsequent flushes or
compactions can then wrap new data with a historical backup key instead
of the destination primary key.

In addition:
- Resolving encryption context after allocating timestamps, log IDs, or
segments during import/compaction dispatch wastes allocations on
key-lookup errors.
- Retrying all import-assembly errors indiscriminately leaves jobs stuck
in `PreImporting`/`Importing` (and repeatedly calling KMS decrypt) on
permanent failures such as malformed EZKs, invalid target `ez_id`,
missing resolver hooks, or revoked source keys.
- Transient key-lookup errors during bulk-pack writing previously
bypassed retry handling.

### Design Premises & Compatibility Contract

To keep review aligned with the deployment model, this PR relies on the
following explicit constraints:

1. **Matched host + cipher plugin build & release (no mixed-v

**File**: `internal/core/src/segcore/PackedReaderWriterTest.cpp` (modified, +320/-5)
```diff
@@ -24,19 +24,29 @@
 #include <arrow/status.h>
 #include <arrow/type.h>
 #include <arrow/util/key_value_metadata.h>
+#include <folly/ScopeGuard.h>
+#include <gmock/gmock.h>
 #include <cstdint>
 #include <memory>
 #include <numeric>
+#include <stdexcept>
 #include <string>
+#include <utility>
 #include <vector>
 
+#include "common/EasyAssert.h"
 #include "common/common_type_c.h"
 #include "gtest/gtest.h"
 #include "milvus-storage/common/constants.h"
+#include "milvus-storage/reader.h"
 #include "segcore/column_groups_c.h"
 #include "segcore/packed_reader_c.h"
 #include "segcore/packed_writer_c.h"
+#include "storage/KeyRetriever.h"
+#include "storage/PluginLoader.h"
+#include "storage/loon_ffi/ffi_reader_c.h"
 #include "test_utils/Constants.h"
+#include "test_utils/PlannerCipherPlugin.h"
 
 TEST(CPackedTest, PackedWriterAndReader) {
     std::vector<int64_t> test_data(5);
@@ -141,7 +151,8 @@ namespace {
 void
 WriteInt64File(const std::string& file_path,
                int64_t num_rows,
-               std::shared_ptr<arrow::Schema>* out_schema) {
+               std::shared_ptr<arrow::Schema>* out_schema,
+               CPluginContext* target = nullptr) {
     std::vector<int64_t> values(num_rows);
     std::iota(values.begin(), values.end(), 0);
     arrow::Int64Builder builder;
@@ -155,7 +166,6 @@ WriteInt64File(const std::string& file_path,
                       arrow::key_value_metadata(
                           {milvus_storage::ARROW_FIELD_ID_KEY}, {"100"}))});
     *out_schema = schema;
-    auto batch = arrow::RecordBatch::Make(schema, array->length(), {array});
 
     struct ArrowSchema c_write_schema;
     ASSERT_TRUE(arrow::ExportSchema(*schema, &c_write_schema).ok());
@@ -169,12 +179,12 @@ WriteInt64File(const std::string& file_path,
 
     CPackedWriter writer = nullptr;
     auto status = NewPackedWriter(
-        &c_write_schema, 10 * 1024 * 1024, paths, 1, 0, cgs, &writer, nullptr);
-    ASSERT_EQ(status.error_code, 0);
+        &c_write_schema, 10 * 1024 * 1024, paths, 1, 0, cgs, &writer, target);
+    ASSERT_EQ(status.error_code, 0) << status.error_msg;
 
     struct ArrowArray carray;
     struct ArrowSchema cschema;
-    ASSERT_TRUE(arrow::ExportRecordBatch(*batch, &carray, &cschema).ok());
+    ASSERT_TRUE(arrow::ExportArray(*array, &carray, &cschema).ok());
     struct ArrowArray arrays[] = {carray};
     struct ArrowSchema array_schemas[] = {cschema};
     status = WriteRecordBatch(writer, arrays, array_schemas, &c_origin_schema);
@@ -184,8 +194,224 @@ WriteInt64File(const std::string& file_path,
     FreeCColumnSplits(cgs);
 }
 
+class ParquetFileKey : public milvus::test::PlannerIdentityEncryptor,
+                       public milvus::test::PlannerIdentityDecryptor {
+ public:
+    explicit ParquetFileKey(std::string key = std::string(32, '\0'))
+        : key_(std::move(key)) {
+    }
+    std::string
+    GetKey() const override {
+        return key_;
+    }
+
+ private:
+    std::string key_;
+};
+
+class ImportCipher : public milvus::test::PlannerCipherPlugin {
+ public:
+    using EncryptorResult =
+        std::pair<std::shared_ptr<milvus::storage::plugin::IEncryptor>,
+                  std::string>;
+    MOCK_METHOD(EncryptorResult,
+                GetEncryptorForKeyset,
+                (int64_t, int64_t, const std::string&),
+                (override));
+    MOCK_METHOD(std::shared_ptr<milvus::storage::plugin::IDecryptor>,
+                GetDecryptor,
+                (int64_t, int64_t, const std::string&),
+                (const, override));
+    MOCK_METHOD(std::shared_ptr<milvus::storage::plugin::IDecryptor>,
+                GetDecryptorForKeyset,
+                (int64_t, int64_t, const std::string&, const std::string&),
+                (const, override));
+};
+
+::testing::AssertionResult
+CheckStatus(CStatus status) {
+    if (status.error_code == 0) {
+        return ::testing::AssertionSuccess();
+    }
+    auto failure = ::testing::AssertionFailure() << status.error_msg;
+    free(const_cast<char*>(status.error_msg));
+    return failure;
+}
+
+arrow::Result<int64_t>
+ReadImportFFIFile(const std::string& path,
+                  const std::shared_ptr<arrow::Schema>& schema,
+                  CPluginContext* source) {
+    const char* cols[] = {"int64"};
+    char fmt[] = "parquet", col[] = "int64";
+    char *paths[] = {const_cast<char*>(path.c_str())}, *needed[] = {col};
+    int64_t start = 0, end = 3;
+    LoonColumnGroups* groups = nullptr;
+    auto res = loon_column_groups_create(
+        cols, 1, fmt, paths, &start, &end, nullptr, 1, &groups);
+    auto free_res = folly::makeGuard([&] { loon_ffi_free_result(&res); });
+    if (!loon_ffi_is_success(&res)) {
+        return arrow::Status::Invalid("could not create column group");
+    }
+    auto free_groups =
+        folly::makeGuard([&] { loon_column_groups_destroy(groups); });
+    CStorageConfig config{};
+    config.storage_type = "local";
+    config.root_path = "/";
+    ArrowSchema ex
```

**File**: `internal/core/src/segcore/packed_reader_c.cpp` (modified, +13/-20)
```diff
@@ -59,17 +59,6 @@ ConvertLoonProperties(const LoonProperties* properties) {
     return converted;
 }
 
-void
-UpdateCipherPluginIfNeeded(CPluginContext* c_plugin_context) {
-    auto plugin_ptr =
-        milvus::storage::PluginLoader::GetInstance().getCipherPlugin();
-    if (plugin_ptr != nullptr && c_plugin_context != nullptr) {
-        plugin_ptr->Update(c_plugin_context->ez_id,
-                           c_plugin_context->collection_id,
-                           std::string(c_plugin_context->key));
-    }
-}
-
 milvus_storage::ArrowFileSystemPtr
 GetFsFromStorageConfig(const CStorageConfig& c_storage_config) {
     return milvus::storage::InitArrowFileSystem(
@@ -108,14 +97,15 @@ NewPackedReaderWithStorageConfig(char** paths,
                 schema_result.status().ToString());
         }
         auto trueSchema = schema_result.ValueUnsafe();
-        UpdateCipherPluginIfNeeded(c_plugin_context);
+        auto reader_properties =
+            milvus::storage::GetReaderProperties(c_plugin_context);
 
         auto reader = std::make_unique<milvus_storage::PackedRecordBatchReader>(
             trueFs,
             truePaths,
             trueSchema,
             buffer_size,
-            milvus::storage::GetReaderProperties(),
+            reader_properties,
             milvus::storage::GetArrowReaderProperties(eager_prebuffer));
         *c_packed_reader = reader.release();
         return milvus::SuccessCStatus();
@@ -161,14 +151,15 @@ NewPackedReaderWithProperties(char** paths,
                 schema_result.status().ToString());
         }
         auto trueSchema = schema_result.ValueUnsafe();
-        UpdateCipherPluginIfNeeded(c_plugin_context);
+        auto reader_properties =
+            milvus::storage::GetReaderProperties(c_plugin_context);
 
         auto reader = std::make_unique<milvus_storage::PackedRecordBatchReader>(
             trueFs,
             truePaths,
             trueSchema,
             buffer_size,
-            milvus::storage::GetReaderProperties(),
+            reader_properties,
             milvus::storage::GetArrowReaderProperties(eager_prebuffer));
         *c_packed_reader = reader.release();
         return milvus::SuccessCStatus();
@@ -205,14 +196,15 @@ NewPackedReader(char** paths,
         }
         auto trueSchema = schema_result.ValueUnsafe();
 
-        UpdateCipherPluginIfNeeded(c_plugin_context);
+        auto reader_properties =
+            milvus::storage::GetReaderProperties(c_plugin_context);
 
         auto reader = std::make_unique<milvus_storage::PackedRecordBatchReader>(
             trueFs,
             truePaths,
             trueSchema,
             buffer_size,
-            milvus::storage::GetReaderProperties(),
+            reader_properties,
             milvus::storage::GetArrowReaderProperties(eager_prebuffer));
         *c_packed_reader = reader.release();
         return milvus::SuccessCStatus();
@@ -289,14 +281,15 @@ GetPackedFileFieldIDs(char** paths,
                 milvus::ErrorCode::FileReadFailed,
                 "[StorageV2] Failed to get filesystem");
         }
-        UpdateCipherPluginIfNeeded(c_plugin_context);
+        auto reader_properties =
+            milvus::storage::GetReaderProperties(c_plugin_context);
 
         std::vector<int64_t> ids;
         std::vector<int64_t> counts;
         counts.reserve(num_paths);
         for (int64_t i = 0; i < num_paths; ++i) {
-            auto file_ids =
-                milvus::storage::GetPackedFileColumnFieldIDs(fs, paths[i]);
+            auto file_ids = milvus::storage::GetPackedFileColumnFieldIDs(
+                fs, paths[i], reader_properties);
             ids.insert(ids.end(), file_ids.begin(), file_ids.end());
             counts.push_back(static_cast<int64_t>(file_ids.size()));
         }
```

**File**: `internal/core/src/segcore/packed_writer_c.cpp` (modified, +6/-27)
```diff
@@ -90,21 +90,11 @@ NewPackedWriterWithStorageConfig(struct ArrowSchema* schema,
             *static_cast<std::vector<std::vector<int>>*>(column_splits);
 
         parquet::WriterProperties::Builder builder;
-        auto plugin_ptr =
-            milvus::storage::PluginLoader::GetInstance().getCipherPlugin();
         if (c_plugin_context != nullptr) {
-            AssertInfo(plugin_ptr != nullptr, "failed to get cipher plugin");
-            plugin_ptr->Update(c_plugin_context->ez_id,
-                               c_plugin_context->collection_id,
-                               std::string(c_plugin_context->key));
-            auto got = plugin_ptr->GetEncryptor(
-                c_plugin_context->ez_id, c_plugin_context->collection_id);
+            auto [key, metadata] =
+                milvus::storage::GetWriterEncryptionParams(c_plugin_context);
             parquet::FileEncryptionProperties::Builder file_encryption_builder(
-                got.first->GetKey());
-            auto metadata = milvus::storage::EncodeKeyMetadata(
-                c_plugin_context->ez_id,
-                c_plugin_context->collection_id,
-                got.second);
+                key);
 
             builder.encryption(
                 file_encryption_builder.footer_key_metadata(metadata)
@@ -173,22 +163,11 @@ NewPackedWriter(struct ArrowSchema* schema,
             *static_cast<std::vector<std::vector<int>>*>(column_splits);
 
         parquet::WriterProperties::Builder builder;
-        auto plugin_ptr =
-            milvus::storage::PluginLoader::GetInstance().getCipherPlugin();
         if (c_plugin_context != nullptr) {
-            AssertInfo(plugin_ptr != nullptr, "failed to get cipher plugin");
-            plugin_ptr->Update(c_plugin_context->ez_id,
-                               c_plugin_context->collection_id,
-                               std::string(c_plugin_context->key));
-
-            auto got = plugin_ptr->GetEncryptor(
-                c_plugin_context->ez_id, c_plugin_context->collection_id);
+            auto [key, metadata] =
+                milvus::storage::GetWriterEncryptionParams(c_plugin_context);
             parquet::FileEncryptionProperties::Builder file_encryption_builder(
-                got.first->GetKey());
-            auto metadata = milvus::storage::EncodeKeyMetadata(
-                c_plugin_context->ez_id,
-                c_plugin_context->collection_id,
-                got.second);
+                key);
             builder.encryption(
                 file_encryption_builder.footer_key_metadata(metadata)
                     ->algorithm(parquet::ParquetCipher::AES_GCM_V1)
```

**File**: `internal/core/src/storage/AsyncIndexEntryReaderTest.cpp` (modified, +15/-0)
```diff
@@ -234,6 +234,21 @@ class MockCipherPlugin : public plugin::ICipherPlugin {
     GetDecryptor(int64_t, int64_t, const std::string&) const override {
         return std::make_shared<MockDecryptor>();
     }
+
+    std::pair<std::shared_ptr<plugin::IEncryptor>, std::string>
+    GetEncryptorForKeyset(int64_t ez_id,
+                          int64_t coll_id,
+                          const std::string&) override {
+        return GetEncryptor(ez_id, coll_id);
+    }
+
+    std::shared_ptr<plugin::IDecryptor>
+    GetDecryptorForKeyset(int64_t ez_id,
+                          int64_t coll_id,
+                          const std::string&,
+                          const std::string& safe_key) const override {
+        return GetDecryptor(ez_id, coll_id, safe_key);
+    }
 };
 
 class RecordingInputStream : public milvus::InputStream {
```

**File**: `internal/core/src/storage/IndexEntryWriterTest.cpp` (modified, +30/-0)
```diff
@@ -201,6 +201,21 @@ class MockCipherPlugin : public plugin::ICipherPlugin {
         return std::make_shared<MockDecryptor>(static_cast<uint8_t>(edek[0]));
     }
 
+    std::pair<std::shared_ptr<plugin::IEncryptor>, std::string>
+    GetEncryptorForKeyset(int64_t ez_id,
+                          int64_t coll_id,
+                          const std::string&) override {
+        return GetEncryptor(ez_id, coll_id);
+    }
+
+    std::shared_ptr<plugin::IDecryptor>
+    GetDecryptorForKeyset(int64_t ez_id,
+                          int64_t coll_id,
+                          const std::string&,
+                          const std::string& edek) const override {
+        return GetDecryptor(ez_id, coll_id, edek);
+    }
+
  private:
     mutable std::atomic<uint32_t> next_key_{0};
 };
@@ -248,6 +263,21 @@ class ExpandingMockCipherPlugin : public plugin::ICipherPlugin {
     GetDecryptor(int64_t, int64_t, const std::string&) const override {
         return nullptr;
     }
+
+    std::pair<std::shared_ptr<plugin::IEncryptor>, std::string>
+    GetEncryptorForKeyset(int64_t ez_id,
+                          int64_t coll_id,
+                          const std::string&) override {
+        return GetEncryptor(ez_id, coll_id);
+    }
+
+    std::shared_ptr<plugin::IDecryptor>
+    GetDecryptorForKeyset(int64_t ez_id,
+                          int64_t coll_id,
+                          const std::string&,
+                          const std::string& safe_key) const override {
+        return GetDecryptor(ez_id, coll_id, safe_key);
+    }
 };
 
 class DelayedFailingInputStream : public milvus::InputStream {
```

**File**: `internal/core/src/storage/KeyRetriever.cpp` (modified, +80/-22)
```diff
@@ -5,46 +5,106 @@
 #include <exception>
 #include <mutex>
 
-#include "PluginInterface.h"
 #include "arrow/io/caching.h"
 #include "common/EasyAssert.h"
 #include "fmt/format.h"
 #include "glog/logging.h"
 #include "log/Log.h"
 #include "parquet/properties.h"
 #include "storage/PluginLoader.h"
+#include "storage/plugin/PluginInterface.h"
 
 namespace milvus::storage {
 namespace {
 std::mutex arrow_reader_properties_mutex;
 parquet::ArrowReaderProperties arrow_reader_properties =
     parquet::default_arrow_reader_properties();
+
 }  // namespace
 
+std::pair<std::string, std::string>
+GetWriterEncryptionParams(const CPluginContext* context) {
+    if (context == nullptr) {
+        ThrowInfo(ErrorCode::InvalidParameter, "c_plugin_context is nullptr");
+    }
+    if (!context->key || !*context->key) {
+        ThrowInfo(ErrorCode::InvalidParameter, "missing writer keyset");
+    }
+    auto plugin = PluginLoader::GetInstance().getCipherPlugin();
+    if (!plugin) {
+        ThrowInfo(ErrorCode::Unsupported, "missing cipher plugin");
+    }
+    auto result = plugin->GetEncryptorForKeyset(
+        context->ez_id, context->collection_id, context->key);
+    if (!result.first) {
+        ThrowInfo(ErrorCode::InvalidParameter,
+                  "cipher plugin returned no encryptor");
+    }
+    auto key = result.first->GetKey();
+    if ((key.size() != 16 && key.size() != 24 && key.size() != 32) ||
+        result.second.empty() ||
+        result.second.find('\0') != std::string::npos) {
+        ThrowInfo(ErrorCode::InvalidParameter,
+                  "cipher plugin returned unusable encryption parameters");
+    }
+    return {
+        std::move(key),
+        EncodeKeyMetadata(
+            context->ez_id, context->collection_id, std::move(result.second))};
+}
+
+KeyRetriever::KeyRetriever(const CPluginContext* context) {
+    if (context == nullptr) {
+        return;
+    }
+    if (!context->key || !*context->key) {
+        ThrowInfo(ErrorCode::InvalidParameter, "missing reader keyset");
+    }
+    auto cipher = PluginLoader::GetInstance().getCipherPlugin();
+    if (!cipher) {
+        ThrowInfo(ErrorCode::Unsupported, "missing cipher plugin");
+    }
+    has_keyset_ = true;
+    bound_ez_id_ = context->ez_id;
+    bound_keyset_ = context->key;
+}
+
 std::string
 KeyRetriever::GetKey(const std::string& key_metadata) {
+    auto context = DecodeKeyMetadata(key_metadata);
+    if (!context) {
+        ThrowInfo(ErrorCode::DataFormatBroken, "invalid encryption metadata");
+    }
     auto plugin = PluginLoader::GetInstance().getCipherPlugin();
     AssertInfo(plugin != nullptr, "cipher plugin not found");
-    auto context = DecodeKeyMetadata(key_metadata);
-    if (!(context != nullptr)) {
-        ThrowInfo(ErrorCode::DataFormatBroken,
-                  "invalid key metadata: {}",
-                  key_metadata);
+    if (has_keyset_ && context->ez_id != bound_ez_id_) {
+        ThrowInfo(ErrorCode::InvalidParameter,
+                  "file encryption zone {} does not match bound keyset zone {}",
+                  context->ez_id,
+                  bound_ez_id_);
+    }
+    auto decryptor =
+        has_keyset_ ? plugin->GetDecryptorForKeyset(context->ez_id,
+                                                    context->collection_id,
+                                                    bound_keyset_,
+                                                    std::string(context->key))
+                    : plugin->GetDecryptor(context->ez_id,
+                                           context->collection_id,
+                                           std::string(context->key));
+    if (!decryptor) {
+        ThrowInfo(ErrorCode::Unsupported,
+                  "cipher plugin returned no decryptor");
     }
-    auto decryptor = plugin->GetDecryptor(
-        context->ez_id, context->collection_id, std::string(context->key));
     return decryptor->GetKey();
 }
 
 parquet::ReaderProperties
-GetReaderProperties() {
+GetReaderProperties(const CPluginContext* context) {
     parquet::ReaderProperties reader_properties =
         parquet::default_reader_properties();
-    std::shared_ptr<milvus::storage::KeyRetriever> key_retriever =
-        std::make_shared<milvus::storage::KeyRetriever>();
     parquet::FileDecryptionProperties::Builder builder;
     reader_properties.file_decryption_properties(
-        builder.key_retriever(key_retriever)
+        builder.key_retriever(std::make_shared<KeyRetriever>(context))
             ->plaintext_files_allowed()
             ->build());
     return reader_properties;
@@ -101,6 +161,11 @@ EncodeKeyMetadata(int64_t ez_id, int64_t collection_id, std::string key) {
 
 std::shared_ptr<CPluginContext>
 DecodeKeyMetadata(const std::string& key_metadata) {
+    // Keep the wrapped key alive for as long as its C context is used.
+    struct OwnedContext : CPluginContext {
+        std::string wrapped_key;
+    };
+    auto context = std::make_shared<OwnedContext>
```

**File**: `internal/core/src/storage/KeyRetriever.h` (modified, +17/-1)
```diff
@@ -11,6 +11,10 @@
 
 #pragma once
 
+#include <cstdint>
+#include <string>
+#include <utility>
+
 #include "common/type_c.h"
 #include "parquet/encryption/encryption.h"
 #include "parquet/properties.h"
@@ -19,12 +23,24 @@ namespace milvus::storage {
 
 class KeyRetriever : public parquet::DecryptionKeyRetriever {
  public:
+    explicit KeyRetriever(const CPluginContext* context = nullptr);
+
     std::string
     GetKey(const std::string& key_metadata) override;
+
+ private:
+    bool has_keyset_{false};
+    int64_t bound_ez_id_{0};
+    std::string bound_keyset_;
 };
 
+// Raw Parquet DEK and footer metadata. Import writers request a fresh DEK
+// from the supplied target keyset without changing the ordinary primary.
+std::pair<std::string, std::string>
+GetWriterEncryptionParams(const CPluginContext* context);
+
 parquet::ReaderProperties
-GetReaderProperties();
+GetReaderProperties(const CPluginContext* context = nullptr);
 
 parquet::ArrowReaderProperties
 GetArrowReaderProperties();
```

**File**: `internal/core/src/storage/Util.cpp` (modified, +9/-1)
```diff
@@ -3163,9 +3163,17 @@ GetFieldIDList(FieldId column_group_id,
 std::vector<int64_t>
 GetPackedFileColumnFieldIDs(const milvus_storage::ArrowFileSystemPtr& fs,
                             const std::string& filepath) {
+    return GetPackedFileColumnFieldIDs(fs, filepath, GetReaderProperties());
+}
+
+std::vector<int64_t>
+GetPackedFileColumnFieldIDs(
+    const milvus_storage::ArrowFileSystemPtr& fs,
+    const std::string& filepath,
+    const parquet::ReaderProperties& reader_properties) {
     // Opening the reader reads the footer only; no column data is fetched.
     auto reader_result = milvus_storage::MakeArrowFileReader(
-        *fs, filepath, GetReaderProperties(), GetArrowReaderProperties());
+        *fs, filepath, reader_properties, GetArrowReaderProperties());
     if (!reader_result.ok()) {
         // Keep the classification the filesystem attached (a transient
         // storage failure stays retriable, a missing object stays permanent).
```

#### Recent Merged Pull Requests:
- **PR #56275** (2026-12-01): fix: [3.0] reload segment version before retrying CAS in IncreaseVersion (#55253) (@congqixia)
- **PR #56261** (2026-12-02): enhance: remove duplicate validateLoadFieldsList (@congqixia)
- **PR #56259** (2026-12-02): enhance: [3.0] include milvus-common via FetchContent (@yhmo)
- **PR #56258** (2026-12-01): fix: avoid copying sparse rows when writing disk index raw data (@chasingegg)
- **PR #56244** (2026-12-01): fix: resume recovery for a dropped legacy vchannel (@congqixia)
- **PR #56243** (2026-12-01): test: Set the local time tick in the WAL switchover replay test (@sijie-ni-0214)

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

## X. retry etcd availability failures during component startup

**RULE**:
When implementing operations in `cmd/roles/roles.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8193ba35`: retry etcd availability failures during component startup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/roles/roles.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
func runComponent[T component](ctx context.Context, shutdown <-chan struct{},
	// A creator may still be waiting for etcd. Let the readiness wait cancel
	// incomplete startup even if the synchronous preparation has not returned.
	select {
	case <-sign:
	case <-shutdown:
	}
	return runComponent(ctx, mr.closed, localMsg, components.NewProxy, metrics.RegisterProxy)
	return runComponent(ctx, mr.closed, localMsg, components.NewMixCoord, metrics.RegisterMixCoord)
	return runComponent(ctx, mr.closed, localMsg, components.NewQueryNode, metrics.RegisterQueryNode)
	return runComponent(ctx, mr.closed, localMsg, components.NewStreamingNode, metrics.RegisterStreamingNode)
	return runComponent(ctx, mr.closed, localMsg, components.NewDataNode, metrics.RegisterDataNode)
	return runComponent(ctx, mr.closed, localMsg, components.NewCDC, metrics.RegisterCDC)
			if len(futures) > 0 && lo.EveryBy(futures, (*conc.Future[component]).Done) {
				// All roles finished before we observed shutdown. Collect their
				// results with the component context intact for ordered Stop.
				selectCases[0].Chan = reflect.Value{}
				continue
			}
		role := roles[index-1]
		component, err := futures[index-1].Await()
	
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
func runComponent[T component](ctx context.Context,
	<-sign
	return runComponent(ctx, localMsg, components.NewProxy, metrics.RegisterProxy)
	return runComponent(ctx, localMsg, components.NewMixCoord, metrics.RegisterMixCoord)
	return runComponent(ctx, localMsg, components.NewQueryNode, metrics.RegisterQueryNode)
	return runComponent(ctx, localMsg, components.NewStreamingNode, metrics.RegisterStreamingNode)
	return runComponent(ctx, localMsg, components.NewDataNode, metrics.RegisterDataNode)
	return runComponent(ctx, localMsg, components.NewCDC, metrics.RegisterCDC)
	readyCount := 0
		} else {
			role := roles[index-1]
			component, err := futures[index-1].Await()
			readyCount++
			if err != nil {
				mlog.Warn(context.TODO(), "component is not ready before closing", mlog.String("role", role), mlog.Err(err))
				cancel()
				return nil, err
			} else {
				componentMap[role] = &stopOnceComponent{component: component}
				mlog.Info(context.TODO(), "component is ready", mlog.String("role", role))
			}
		selectCases[index] = reflect.SelectCase{
			Dir:  reflect.SelectRecv,
			Chan: reflect.ValueOf(nil),
		if readyCount == len(componentFutureMap) {
			break
	return componentMap, nil
fu
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8193ba35` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
