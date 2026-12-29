# Domain G — Architecture Intelligence: Architecture Intelligence: milvus-io-milvus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T13:39:53.763Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T13:39:53.763Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io-milvus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source**: github ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Source Version**: `9b82122c`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T13:39:38.682Z  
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
> **Harvest Timestamp**: 2026-12-29T13:39:38.674Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46969 stars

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
	"sync/atomic"
	"time"

	"github.com/cockroachdb/errors"

	"github.com/milvus-io/milvus/internal/util/sessionutil"
	"github.com/milvus-io/milvus/pkg/v3/mlog"
	"github.com/milvus-io/milvus/pkg/v3/util/conc"
	"github.com/milvus-io/milvus/pkg/v3/util/merr"
	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
)

const dumpPprofTimeout = 3 * time.Second

var (
	errStopTimeout   = errors.New("stop timeout")
	dumpPprofRunning atomic.Bool
	forceExit        = os.Exit
)

func exitWhenStopTimeout(stop func() error, timeout time.Duration) error {
	future := conc.Go(func() (struct{}, error) {
		return struct{}{}, stop()
	})
	if stopped, _ := waitForStop(future, timeout, nil); stopped {
		return merr.Wrap(future.Err(), "failed to stop component")
	}

	start := time.Now()
	dumpDone := startDumpPprofAsync()
	stopped, dumpCompleted := waitForStop(future, dumpPprofTimeout, dumpDone)
	if stopped {
		stopErr := future.Err()
		mlog.Info(context.TODO(), "stop finished during timeout diagnostics",
			mlog.FieldComponent(paramtable.GetRole()),
			mlog.Duration("cost", time.Since(start)),
			mlog.Bool("dumpStarted", dumpDone != nil),
			mlog.Err(stopErr))
		return merr.Wrap(stopErr, "failed to stop component")
	}

	mlog.Info(context.TODO(), "stop progress timeout, force exit",
		mlog.FieldComponent(paramtable.GetRole()),
		mlog.Duration("cost", time.Since(start)),
		mlog.Bool("dumpStarted", dumpDone != nil),
		mlog.Bool("dumpCompleted", dumpCompleted),
		mlog.Err(errStopTimeout))
	sessionutil.RevokeLeasesBeforeExit(time.Second)
	mlog.Cleanup()
	forceExit(1)
	return errStopTimeout
}

func waitForStop(future *conc.Future[struct{}], timeout time.Duration, dumpDone <-chan struct{}) (stopped, dumpCompleted bool) {
	timer := time.NewTimer(timeout)
	defer timer.Stop()
	select {
	case <-future.Inner():
	case <-dumpDone:
		dumpCompleted = true
	case <-timer.C:
	}
	// Recheck without blocking: select may have picked another ready case.
	return future.Done(), dumpCompleted
}

func startDumpPprofAsync() <-chan struct{} {
	// All components clean and write the same directory. If a dump is already
	// running, wait only for this component's stop or its diagnostic deadline.
	if !dumpPprofRunning.CompareAndSwap(false, true) {
		return nil
	}
	done := make(chan struct{})
	go func() {
		defer close(done)
		defer dumpPprofRunning.Store(false)
		dumpPprof()
	}()
	return done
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

### Core Architecture Module: `cmd/tools/index-advisor/engine.go`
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

package main

// rule is one step of the recommendation chain. Each rule handles one concern
// (the primary key, the AUTOINDEX baseline, BITMAP, ...): it reads the field
// context, may add candidates or notes to the advice, and returns stop to end
// the chain for the column.
type rule interface {
	apply(fc *fieldContext, adv *advice) verdict
}

// verdict tells the engine whether to pass the column to the next rule.
type verdict int

const (
	proceed verdict = iota
	stop
)

// ruleEngine runs its rules on each column in order, highest priority first,
// until one returns stop, then decides the column's action.
type ruleEngine struct {
	rules []rule
}

// defaultRuleEngine returns the rules this tool applies, in priority order:
// the rules that exclude a column or note a retired index, then the AUTOINDEX
// baseline, then the evidence-gated alternatives, then the check against
// existing indexes and the JSON shredding note.
func defaultRuleEngine() *ruleEngine {
	return &ruleEngine{rules: []rule{
		primaryKeyRule{},
		jsonFlatIndexRule{},
		unfilteredColumnRule{},
		jsonCastTypeRule{},
		indexableOperatorRule{},
		baselineAutoIndexRule{},
		bitmapRule{},
		ngramRule{},
		jsonArrayRule{},
		existingIndexRule{},
		jsonShreddingRule{},
	}}
}

// evaluate runs the chain on fc. A column with an existing index is always
// reviewed, whatever the chain found, because its presence says nothing about
// whether requests use it.
func (e *ruleEngine) evaluate(fc *fieldContext) advice {
	var adv advice
	for _, r := range e.rules {
		if r.apply(fc, &adv) == stop {
			break
		}
	}
	switch {
	case len(fc.existing) > 0:
		adv.action = actionReviewExisting
	case len(adv.candidates) == 0:
		adv.action = actionNoAction
	default:
		adv.action = actionValidate
	}
	return adv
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
	"strings"
	"unsafe"

	"google.golang.org/protobuf/proto"

	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
	"github.com/milvus-io/milvus/pkg/v3/proto/planpb"
	"github.com/milvus-io/milvus/pkg/v3/util/merr"
	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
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
	stringField.validData = typeutil.GetFieldDataValidD
```

### Core Architecture Module: `internal/agg/core.go`
```
package agg

import (
	"slices"

	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
	"github.com/milvus-io/milvus/pkg/v3/util/merr"
	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
)

// Core is immutable. All mutable state belongs to an individual reduction
// buffer or Search level invocation.
type Core struct {
	plans       []aggregateStatePlan
	width       int
	merges      []compiledMerge
	outputs     []aggregateOutputBinding
	inputs      []int64
	needsValues []bool
	dependent   bool
}

type executor struct {
	core   *Core
	states []columnState
	seen   []int
	epoch  int
}

// A state owns all groups of one physical operator. Its internal encoding
// need not match its partial column.
type columnState interface {
	// Grow to n groups. A capacity hint never changes the number of live groups.
	grow(n, capacity int)
	update(BatchView) error
	partial() (*schemapb.FieldData, error)
}

func NewCore(operators []LogicalAggregate) (*Core, error) {
	p, err := CompileAggregationPlan(operators)
	if err != nil {
		return nil, err
	}
	c := p.executor
	// Only Search consumes raw columns. Combine validity-only and value
	// requirements for all operators reading the same input field.
	positions := make(map[int64]uint32, len(p.Physical))
	refs := make([]uint32, len(p.Physical))
	for i, spec := range p.Physical {
		index, ok := positions[spec.FieldId]
		if !ok {
			index = uint32(len(c.inputs))
			positions[spec.FieldId] = index
			c.inputs = append(c.inputs, spec.FieldId)
			c.needsValues = append(c.needsValues, false)
		}
		refs[i] = index
		c.plans[i].input = refs[i : i+1 : i+1]
		if !c.plans[i].operator.validityOnly {
			c.needsValues[index] = true
		}
	}
	return c, nil
}

func (c *Core) executor(types []schemapb.DataType, raw bool) (*executor, error) {
	if len(types) != c.width {
		return nil, merr.WrapErrServiceInternalMsg("aggregate state width mismatch")
	}
	e := &executor{core: c, states: make([]columnState, c.width)}
	for i, p := range c.plans {
		s, err := p.operator.newState(types[i], raw)
		if err != nil {
			return nil, err
		}
		e.states[i] = s
	}
	return e, nil
}

func (e *executor) grow(n, capacity int) {
	for _, s := range e.states {
		s.grow(n, capacity)
	}
}

// Aggregate evaluates one selection of raw rows. Repeated group IDs are
// expected on this path. The caller owns grouping and output ordering.
func (c *Core) Aggregate(input BatchView, rows, groups []int, n int) ([]*schemapb.FieldData, error) {
	if len(c.plans) == 0 {
		return nil, nil
	}
	if (input.owner != nil && input.owner != c) || n < 0 || len(rows) != len(groups) || len(input.columns) != len(c.inputs) {
		return nil, merr.WrapErrServiceInternalMsg("invalid aggregate input")
	}
	maxRow := -1
	for i, g := range groups {
		if uint(g) >= uint(n) || rows[i] < 0 {
			return nil, merr.WrapErrServiceInternalMsg("invalid aggregate selection")
		}
		maxRow = max(maxRow, rows[i])
	}
	for _, col := range input.columns {
		if valid := typeutil.GetFieldDataValidData(col); len(valid) > 0 && maxRow >= len(valid) {
			return nil, merr.WrapErrDataIntegrityMsg("aggregate row exceeds validity mask")
		}
	}
	types := make([]schemapb.DataType, c.width)
	for i, p := range c.plans {
		t, err := p.operator.resultType(input.columns[p.input[0]].GetType())
		if err != nil {
			return nil, err
		}
		types[i] = t
	}
	e, err := c.executor(types, true)
	if err != nil {
		return nil, err
	}
	e.grow(n, n)
	input.rows, input.groups = rows, groups
	if err = e.update(input); err != nil {
		return nil, err
	}
	cols, err := e.writePartial(nil)
	if err != nil {
		return nil, err
	}
	return c.finalize(cols)
}

func (e *executor) update(input BatchView) error {
	for i, p := range e.core.plans {
		if err := e.states[i].update(input.project(p.input)); err != nil {
			return merr.Wrapf(err, "update aggregate %d", i)
		}
	}
	return nil
}

func (e *executor) merge(input BatchView, n, capacity int) error {
	if len(input.columns) != e.core.width || input.refs != nil || len(input.rows) != len(input.groups) {
		return merr.WrapErrServiceInternalMsg("invalid aggregate merge input")
	}
	e.grow(n, capacity)
	if !e.core.dependent {
		return e.apply(input)
	}
	// A later contribution to a group must see all earlier writes, including
	// those scheduled after a joint reader. Split only at repeated IDs.
	e.seen = growSlice(e.seen, n, capacity)
	e.epoch++
	start := 0
	for i, g := range input.groups {
		if e.seen[g] == e.epoch {
			part := input
			part.rows, part.groups = input.rows[start:i], input.groups[start:i]
			if err := e.apply(part); err != nil {
				return err
			}
			start = i
			e.epoch++
		}
		e.seen[g] = e.epoch
	}
	input.rows, input.groups = input.rows[start:], input.groups[start:]
	return e.apply(input)
}

func (e *executor) apply(input BatchView) error {
	for i := range e.core.merges {
		rule := &e.core.merges[i]
		if err := rule.apply(stateWriter{e.states, rule}, input.project(rule.read)); err != nil {
			return merr.Wrapf(err, "merge aggregate rule %d", i)
		}
	}
	return nil
}

func (e *executor) writePartial(retain map[int]retainedColumn) ([]*schemapb.FieldData, error) {
	cols := make([]*schemapb.FieldData, 0, len(e.states))
	for i, s := range e.states {
		if f := e.core.plans[i].operator.retain; retain != nil && f != nil {
			retain[i] = f(s)
			continue
		}
		col, err := s.partial()
		if err != nil {
			return nil, merr.Wrapf(err, "encode aggregate %d", i)
		}
		cols = append(cols, col)
	}
	return cols, nil
}

func (c *Core) finalize(cols []*schemapb.FieldData) ([]*schemapb.FieldData, error) {
	if len(cols) != c.width {
		return nil, merr.WrapErrServiceInternalMsg("invalid aggregate finalization width")
	}
	v := BatchView{columns: cols}
	out := make([]*schemapb.FieldData, len(c.outputs))
	for i, b := range c.outputs {
		col, err := b.operator.Finalize(v.project(b.columns))
		if err != nil {
			return nil, merr.Wrapf(err, "finalize aggregate %d", i)
		}
		out[i] = col
	}
	return out, nil
}

func growSlice[T any](s []T, n, capacity int) []T {
	if n <= len(s) {
		return s
	}
	// Grow reserves additional slots. Only the observed groups become live.
	s = slices.Grow(s, max(n, capacity)-len(s))
	clear(s[len(s):n])
	return s[:n]
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #57757** (2026-12-29): **test: check REST cancel error offsets for requestIds**
  *Symptoms*: issue: #56498 Related to #57551  ### What changed  After #57551, Sonic decodes `requestIds` separately to detect null elements. For `{"requestIds":[123]}`, the invalid number starts at byte 1 in `[123]` and byte 15 in the full request. The previous assertion required a full-request offset, causing [cancel-id-type to fail in CI](https://jenkins-milvus-ci.milvus.io/job/MILVUS-CI-V2-PR-PIPELINES/job/milvus-e2e-tcus-pipeline/7219/artifact/detail/r7219-dist-0/pytest/restful-v2.xml). A non-array value also reports a destination type of `[]*string` with the new decoder.  - Accept either offset origin for `requestIds` and check that the position falls within the malformed element in a mixed list. - Accept `[]string` and `[]*string` for non-array IDs. Keep the existing error code, named field and other field checks.  Only the REST v2 test assertions change.  ### Validation  - Ran eight existing pytest cases against a local HTTP harness with the previous and current Go request decoders using Sonic. All eight passed with each decoder. The harness wrapped decoder errors in the REST 1801 response. - Replayed the numeric ID and non-array cases 1,000 times each per decoder. Checked mixed IDs in both orders, escaped strings and negative cases for unrelated offsets and types. - Ruff lint and format checks and `git diff --check` passed.  Full cluster E2E is left to CI.
  **Post-Mortem & Fix Analysis**:
  > [APPROVALNOTIFIER] This PR is **NOT APPROVED**  This pull-request has been approved by: To complete the [pull request process](https://git.k8s.io/community/contributors/guide/owners.md#the-code-review-process), please ask for approval from **xiaofan-luan** after the PR has been reviewed.  The full list of commands accepted by this bot can be found [here](https://go.k8s.io/bot-commands?repo=milvus-io%2Fmilvus).  <details open> Needs approval from an approver in each of these files:  - **[tests/OWNERS](https://github.com/milvus-io/milvus/blob/master/tests/OWNERS)**  Approvers can indicate their approval by writing `/approve` in a comment Approvers can cancel approval by writing `/approve cancel` in a comment </details> <!-- META={"approvers":["xiaofan-luan"]} -->
  > <!-- codex-pull-request-review-summary --> <!-- codex-review-state:v1 {"code_review":{"commit_sha":"73e286f180d9064ece261889dac9a918f14652f3","has_any_findings":false,"has_unresolved_findings":false,"status":"completed"},"security_review":{"commit_sha":null,"has_any_findings":null,"has_unresolved_findings":null,"status":null}} -->  <details> <summary><strong>Codex Review Summary</strong>: ✅ Completed</summary>  This comment shows the latest Codex review activity on this pull request.  | Review | Status | Commit | Review trigger | | --- | --- | --- | --- | | 📝 **Code Review** | ✅ **Completed** <relative-time datetime="2026-12-29T08:50:15.039307Z">2026-12-29T08:50:15.039307Z</relative-time> | `73e286f` | PR opened |    <details> <summary>ℹ️ About Codex in GitHub</summary> <br/>  [Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you - Open a pull request for review - Mark a draft as ready - Comm

- **Issue #57756** (2026-12-29): **enhance: [3.0] support CMEK for Vortex columns and TEXT LOB storage**
  *Symptoms*: issue: #57542 pr: #57543  ## Summary  Backport #57543 to 3.0 using the existing manifest reader, synchronous TEXT LOB cache and segment interfaces. The direct VortexColumn implementation remains specific to master.  - Pass the key retriever through sealed and growing segment TEXT reads and text index builds. Separate cached readers for plaintext and encrypted data. - Pass the cipher plugin context through the segment FFI, Go writers, compaction, manifest statistics and StorageV3 imports. Use the source keyset for snapshot reads, including explicit plaintext sources. - Exercise key rotation, missing or mismatched key contexts and transient KMS failures at open and during reads.  ## Storage dependency  Pinned to [milvus-storage#953](https://github.com/milvus-io/milvus-storage/pull/953), merged into `3.0` as `7f72d3904ff83fe3c87032a1ce8cc390ff417aab`. The merge has the same source tree as the previously tested PR head. CMake now uses the standard branch fetch configuration.  ## Verification  - Verified CMake FetchContent with both a fresh clone and an existing `2b00448b` checkout that lacked the new commit. Both resolved `7f72d390` from the official repository. Reconfigured Milvus core and reran 16 focused C++ tests with the existing binary, all passing. - Built milvus_core and all_tests locally. The existing SealedLazyIndexSlotTest.cpp needed GCC 12 for C++20 array make_shared on this GCC 11 host. - Passed the Go package suites for storagev2/packed, storage, util/importutilv2/b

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

### Incident Patch 1: `29bbd82c` (2026-12-29)
**Commit Message**: fix: preserve local file I/O worker priority when growing the pool (#57505)

issue: #51245
issue: #57526

### Why this matters

After an idle pool grows from one to two workers, Folly can defer
creation of the second thread until a submission needs it. On Linux, a
thread submitting at nice 19 can then pass that value to the new shared
worker. Later requests can run on the same worker at nice 19.

### Changes

Grow the fixed-size pool on the configuration thread under Folly's
thread-list lock. Keep the existing executor and scheduling queue. The
new workers start before the new limits are published. Raising the
minimum with the maximum also prevents idle workers from retiring and
being recreated by submitters. Shrinking uses Folly's existing resize
path.

This relies on the pinned Folly implementation of addThreads, which
rolls back a partial batch on thread creation failure. Recheck this
behavior when upgrading Folly.

### Verification

- Added a Linux regression test that submits from a nice-19 thread
before and after idle growth, with one worker occupied after growth.
- A local fault injection probe forced thread creation to fail at
startup and on the second additional worker dur

**File**: `internal/core/src/storage/FileWriterTest.cpp` (modified, +44/-0)
```diff
@@ -9,6 +9,9 @@
 // is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express
 // or implied. See the License for the specific language governing permissions and limitations under the License
 
+#ifdef __linux__
+#include <sys/resource.h>
+#endif
 #include <gtest/gtest.h>
 #include <stdint.h>
 #include <algorithm>
@@ -129,6 +132,47 @@ ReadFile(const std::string& filename) {
 
 }  // namespace
 
+#ifdef __linux__
+TEST_F(FileWriterTest, SharedWorkersDoNotInheritSubmitterNice) {
+    using namespace std::chrono_literals;
+    const int expected = getpriority(PRIO_PROCESS, 0);
+    if (expected >= 19 || std::thread::hardware_concurrency() < 2) {
+        GTEST_SKIP();
+    }
+    auto& pool = LocalFileIOPool::GetInstance();
+    pool.Configure(1);
+    auto submit_low = [&] {
+        auto result = std::make_shared<std::promise<int>>();
+        auto future = result->get_future();
+        std::thread submitter([&] {
+            ASSERT_EQ(setpriority(PRIO_PROCESS, 0, 19), 0);
+            pool.GetExecutor()->add(
+                [result] { result->set_value(getpriority(PRIO_PROCESS, 0)); });
+        });
+        submitter.join();
+        ASSERT_EQ(future.wait_for(5s), std::future_status::ready);
+        EXPECT_EQ(future.get(), expected);
+    };
+    submit_low();
+
+    // Grow while idle, then occupy one worker so the next submission
+    // must run on the other one.
+    pool.Configure(2);
+    auto started = std::make_shared<std::promise<void>>();
+    std::promise<void> release;
+    auto gate = release.get_future().share();
+    pool.GetExecutor()->add([started, gate] {
+        started->set_value();
+        gate.wait();
+    });
+    EXPECT_EQ(started->get_future().wait_for(5s), std::future_status::ready);
+    submit_low();
+    release.set_value();
+    pool.Configure(1);
+    pool.Configure(0);
+}
+#endif
+
 TEST_F(FileWriterTest, BothWriteModesApplyConfiguredBufferSize) {
     const CDiskWriteRateLimiterConfig limits{100000, 81920, 327680, -1, -1, -1};
     ASSERT_EQ(InitDiskFileWriterConfig({"direct", 1024, 0, limits}).error_code,
```

**File**: `internal/core/src/storage/LoadScheduling.cpp` (modified, +21/-0)
```diff
@@ -483,6 +483,22 @@ class PriorityThreadPoolExecutor final : public folly::CPUThreadPoolExecutor {
           use_sequence_queue_(use_sequence_queue) {
     }
 
+    void
+    ResizeFixed(size_t count) {
+        if (count <= numThreads()) {
+            setNumThreads(count);
+            return;
+        }
+        // Folly setNumThreads only raises the maximum. A later submitter
+        // could then spawn a worker with its own nice value. Grow under
+        // Folly's lock and publish the new limit only after startup succeeds.
+        std::unique_lock lock(threadListLock_);
+        addThreads(count - numThreads());
+        activeThreads_.store(count);
+        minThreads_.store(count);
+        maxThreads_.store(count);
+    }
+
     void
     SetWeights(std::array<size_t, 3> weights) {
         if (use_sequence_queue_) {
@@ -594,6 +610,11 @@ MakeLoadPriorityExecutor(std::pair<size_t, size_t> threads,
         default_num_priorities);
 }
 
+void
+ResizeFixedLoadExecutor(folly::CPUThreadPoolExecutor& executor, size_t count) {
+    dynamic_cast<PriorityThreadPoolExecutor&>(executor).ResizeFixed(count);
+}
+
 void
 SetLoadPriorityExecutorWeights(folly::CPUThreadPoolExecutor& executor,
                                std::array<size_t, 3> weights) {
```

**File**: `internal/core/src/storage/LoadScheduling.h` (modified, +5/-0)
```diff
@@ -43,6 +43,11 @@ MakeLoadPriorityExecutor(std::pair<size_t, size_t> threads,
                          std::shared_ptr<folly::ThreadFactory> thread_factory,
                          uint8_t default_num_priorities = 2);
 
+// For fixed-size pools from MakeLoadPriorityExecutor({n, n}, ...).
+// Callers serialize resizes and handle disabling the pool separately.
+void
+ResizeFixedLoadExecutor(folly::CPUThreadPoolExecutor& executor, size_t count);
+
 // Requires an executor returned by MakeLoadPriorityExecutor; default queues ignore weights.
 void
 SetLoadPriorityExecutorWeights(folly::CPUThreadPoolExecutor& executor,
```

**File**: `internal/core/src/storage/LocalFileIOPool.cpp` (modified, +1/-15)
```diff
@@ -83,21 +83,7 @@ LocalFileIOPool::Configure(const int worker_count) {
     if (executor_to_resize != nullptr &&
         executor_to_resize->numThreads() !=
             static_cast<size_t>(effective_worker_count)) {
-        const auto old_worker_count = executor_to_resize->numThreads();
-        try {
-            executor_to_resize->setNumThreads(effective_worker_count);
-        } catch (...) {
-            const auto resize_error = std::current_exception();
-            try {
-                executor_to_resize->setNumThreads(old_worker_count);
-            } catch (const std::exception& rollback_error) {
-                LOG_ERROR(
-                    "Failed to restore local file I/O worker count to {}: {}",
-                    old_worker_count,
-                    rollback_error.what());
-            }
-            std::rethrow_exception(resize_error);
-        }
+        ResizeFixedLoadExecutor(*executor_to_resize, effective_worker_count);
     }
     if (retired_executor != nullptr) {
         retired_executor->join();
```

---

### Incident Patch 2: `0abcf271` (2026-12-29)
**Commit Message**: fix: bound stop-timeout pprof dump and recheck stop before force exit (#57105)

issue: #57121

## Why

When a component stop exceeds `GracefulStopTimeout`,
`exitWhenStopTimeout` discarded the in-flight stop future, blocked
synchronously in an unbounded `dumpPprof()`, and unconditionally called
`os.Exit(1)`. If stop finished during the dump, Standalone still
force-killed live roles; on a genuine hang, unbounded pprof delayed
lease revocation and failover. `MixCoord` also never marked itself
`Abnormal` on shutdown, so readiness checks kept reporting `Healthy`
while stopping.

## What changed

- `cmd/components/util.go`: keep the in-flight stop `conc.Future` in
`exitWhenStopTimeout`, bound timeout diagnostic waiting to `3s` with an
async `dumpPprof()` guarded by `dumpPprofRunning`, recheck stop
completion before force-exiting, log `dumpStarted` and `dumpCompleted`,
wrap stop errors with `merr.Wrap`, and keep
`sessionutil.RevokeLeasesBeforeExit(time.Second)` right before
`os.Exit(1)`.
- `internal/coordinator/mix_coord.go`: set `StateCode_Abnormal` at entry
to `GracefulStop()` and `Stop()`, and guard the `StandBy -> Healthy`
transition in `startAndUpdateHealthy()` with atomic CAS on `st

**File**: `cmd/components/util.go` (modified, +59/-23)
```diff
@@ -6,49 +6,85 @@ import (
 	"os"
 	"path/filepath"
 	"runtime/pprof"
+	"sync/atomic"
 	"time"
 
 	"github.com/cockroachdb/errors"
 
 	"github.com/milvus-io/milvus/internal/util/sessionutil"
 	"github.com/milvus-io/milvus/pkg/v3/mlog"
 	"github.com/milvus-io/milvus/pkg/v3/util/conc"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 )
 
-var errStopTimeout = errors.New("stop timeout")
+const dumpPprofTimeout = 3 * time.Second
+
+var (
+	errStopTimeout   = errors.New("stop timeout")
+	dumpPprofRunning atomic.Bool
+	forceExit        = os.Exit
+)
 
-// exitWhenStopTimeout stops a component with timeout and exit progress when timeout.
 func exitWhenStopTimeout(stop func() error, timeout time.Duration) error {
-	err := stopWithTimeout(stop, timeout)
-	if errors.Is(err, errStopTimeout) {
-		start := time.Now()
-		dumpPprof()
-		mlog.Info(context.TODO(), "stop progress timeout, force exit",
+	future := conc.Go(func() (struct{}, error) {
+		return struct{}{}, stop()
+	})
+	if stopped, _ := waitForStop(future, timeout, nil); stopped {
+		return merr.Wrap(future.Err(), "failed to stop component")
+	}
+
+	start := time.Now()
+	dumpDone := startDumpPprofAsync()
+	stopped, dumpCompleted := waitForStop(future, dumpPprofTimeout, dumpDone)
+	if stopped {
+		stopErr := future.Err()
+		mlog.Info(context.TODO(), "stop finished during timeout diagnostics",
 			mlog.FieldComponent(paramtable.GetRole()),
 			mlog.Duration("cost", time.Since(start)),
-			mlog.Err(err))
-		sessionutil.RevokeLeasesBeforeExit(time.Second)
-		mlog.Cleanup()
-		os.Exit(1)
+			mlog.Bool("dumpStarted", dumpDone != nil),
+			mlog.Err(stopErr))
+		return merr.Wrap(stopErr, "failed to stop component")
 	}
-	return err
-}
 
-// stopWithTimeout stops a component with timeout.
-func stopWithTimeout(stop func() error, timeout time.Duration) error {
-	ctx, cancel := context.WithTimeout(context.Background(), timeout)
-	defer cancel()
+	mlog.Info(context.TODO(), "stop progress timeout, force exit",
+		mlog.FieldComponent(paramtable.GetRole()),
+		mlog.Duration("cost", time.Since(start)),
+		mlog.Bool("dumpStarted", dumpDone != nil),
+		mlog.Bool("dumpCompleted", dumpCompleted),
+		mlog.Err(errStopTimeout))
+	sessionutil.RevokeLeasesBeforeExit(time.Second)
+	mlog.Cleanup()
+	forceExit(1)
+	return errStopTimeout
+}
 
-	future := conc.Go(func() (struct{}, error) {
-		return struct{}{}, stop()
-	})
+func waitForStop(future *conc.Future[struct{}], timeout time.Duration, dumpDone <-chan struct{}) (stopped, dumpCompleted bool) {
+	timer := time.NewTimer(timeout)
+	defer timer.Stop()
 	select {
 	case <-future.Inner():
-		return errors.Wrap(future.Err(), "failed to stop component")
-	case <-ctx.Done():
-		return errStopTimeout
+	case <-dumpDone:
+		dumpCompleted = true
+	case <-timer.C:
 	}
+	// Recheck without blocking: select may have picked another ready case.
+	return future.Done(), dumpCompleted
+}
+
+func startDumpPprofAsync() <-chan struct{} {
+	// All components clean and write the same directory. If a dump is already
+	// running, wait only for this component's stop or its diagnostic deadline.
+	if !dumpPprofRunning.CompareAndSwap(false, true) {
+		return nil
+	}
+	done := make(chan struct{})
+	go func() {
+		defer close(done)
+		defer dumpPprofRunning.Store(false)
+		dumpPprof()
+	}()
+	return done
 }
 
 // profileType defines the structure for each type of profile to be collected
```

**File**: `cmd/components/util_test.go` (modified, +176/-21)
```diff
@@ -1,38 +1,193 @@
 package components
 
 import (
+	"sync"
+	"sync/atomic"
 	"testing"
+	"testing/synctest"
 	"time"
 
+	"github.com/bytedance/mockey"
 	"github.com/cockroachdb/errors"
 	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+
+	"github.com/milvus-io/milvus/internal/util/sessionutil"
+	"github.com/milvus-io/milvus/pkg/v3/mlog"
+	"github.com/milvus-io/milvus/pkg/v3/util/conc"
 )
 
 func TestExitWithTimeout(t *testing.T) {
-	// only normal path can be tested.
-	targetErr := errors.New("stop error")
-	err := exitWhenStopTimeout(func() error {
-		time.Sleep(1 * time.Second)
-		return targetErr
-	}, 5*time.Second)
-	assert.ErrorIs(t, err, targetErr)
-}
+	stopErr := errors.New("stop error")
+	for _, tc := range []struct {
+		name        string
+		stopDelay   time.Duration
+		stopErr     error
+		blockStop   bool
+		blockDump   bool
+		wantErr     error
+		wantElapsed time.Duration
+		wantCalls   []string
+	}{
+		{name: "stop succeeds"},
+		{name: "stop fails", stopErr: stopErr, wantErr: stopErr},
+		{
+			name: "stop succeeds during dump", stopDelay: 2 * time.Second, blockDump: true,
+			wantElapsed: 2 * time.Second, wantCalls: []string{"dump"},
+		},
+		{
+			name: "stop fails during dump", stopDelay: 2 * time.Second, stopErr: stopErr, blockDump: true,
+			wantErr: stopErr, wantElapsed: 2 * time.Second, wantCalls: []string{"dump"},
+		},
+		{
+			name: "dump finishes before stop", blockStop: true,
+			wantErr: errStopTimeout, wantElapsed: time.Second,
+			wantCalls: []string{"dump", "revoke", "cleanup", "exit"},
+		},
+		{
+			name: "dump and stop both block", blockStop: true, blockDump: true,
+			wantErr: errStopTimeout, wantElapsed: 4 * time.Second,
+			wantCalls: []string{"dump", "revoke", "cleanup", "exit"},
+		},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			synctest.Test(t, func(t *testing.T) {
+				release := make(chan struct{})
+				calls := make(chan string, 8)
+				dump := mockey.Mock(dumpPprof).To(func() {
+					calls <- "dump"
+					if tc.blockDump {
+						<-release
+					}
+				}).Build()
+				defer dump.UnPatch()
+				revoke := mockey.Mock(sessionutil.RevokeLeasesBeforeExit).To(func(timeout time.Duration) {
+					assert.Equal(t, time.Second, timeout)
+					calls <- "revoke"
+				}).Build()
+				defer revoke.UnPatch()
+				cleanup := mockey.Mock(mlog.Cleanup).To(func() { calls <- "cleanup" }).Build()
+				defer cleanup.UnPatch()
+				originalExit := forceExit
+				forceExit = func(code int) {
+					assert.Equal(t, 1, code)
+					calls <- "exit"
+				}
+				defer func() { forceExit = originalExit }()
+				defer func() {
+					close(release)
+					synctest.Wait()
+				}()
+
+				start := time.Now()
+				err := exitWhenStopTimeout(func() error {
+					if tc.blockStop {
+						<-release
+					}
+					time.Sleep(tc.stopDelay)
+					return tc.stopErr
+				}, time.Second)
 
-func TestStopWithTimeout(t *testing.T) {
-	ch := make(chan struct{})
-	stop := func() error {
-		<-ch
-		return nil
+				assert.ErrorIs(t, err, tc.wantErr)
+				assert.Equal(t, tc.wantElapsed, time.Since(start))
+				synctest.Wait()
+				var got []string
+				for len(calls) > 0 {
+					got = append(got, <-calls)
+				}
+				assert.Equal(t, tc.wantCalls, got)
+			})
+		})
 	}
+}
 
-	err := stopWithTimeout(stop, 1*time.Second)
-	assert.ErrorIs(t, err, errStopTimeout)
+func TestExitWithTimeout_ConcurrentTimeoutsDeduplicateDump(t *testing.T) {
+	synctest.Test(t, func(t *testing.T) {
+		releaseDump1 := make(chan struct{})
+		releaseDump2 := make(chan struct{})
+		releaseBlockedStop := make(chan struct{})
+		var closePhase1 sync.Once
+		unblockPhase1 := func() {
+			closePhase1.Do(func() {
+				close(releaseDump1)
+				close(releaseBlockedStop)
+			})
+		}
+		var dumpCalls atomic.Int32
+		var exitCalls atomic.Int32
+		var revokeCalls atomic.Int32
 
-	targetErr := errors.New("stop error")
-	stop = func() error {
-		return targetErr
-	}
+		dump := mockey.Mock(dumpPprof).To(func() {
+			if dumpCalls.Add(1) == 1 {
+				<-releaseDump1
+				return
+			}
+			<-releaseDump2
+		}).Build()
+		defer dump.UnPatch()
+		revoke := mockey.Mock(sessionutil.RevokeLeasesBeforeExit).To(func(timeout time.Duration) {
+			assert.Equal(t, time.Second, timeout)
+			revokeCalls.Add(1)
+		}).Build()
+		defer revoke.UnPatch()
+		cleanup := mockey.Mock(mlog.Cleanup).Return().Build()
+		defer cleanup.UnPatch()
+		originalExit := forceExit
+		forceExit = func(code int) {
+			assert.Equal(t, 1, code)
+			exitCalls.Add(1)
+		}
+		defer func() { forceExit = originalExit }()
+		defer func() {
+			unblockPhase1()
+			close(releaseDump2)
+			synctest.Wait()
+		}()
+
+		errCh1 := make(chan error, 1)
+		errCh2 := make(chan error, 1)
+		go func() {
+			errCh1 <- exitWhenStopTimeout(func() error {
+				time.Sleep(2 * time.Second)
+				return nil
+			}, time.Second)
+		}()
+		go func() {
+			errCh2 <- exitWhenStopTimeout(func() error {
+				<-releaseBlockedStop
+				return nil
+			}, time.Second)
+		}()
 
-	err = stopWithTimeout(stop, 1*ti
```

**File**: `internal/coordinator/mix_coord.go` (modified, +15/-7)
```diff
@@ -276,7 +276,9 @@ func (s *mixCoordImpl) enableExternalAccess() {
 	RegisterWALCallbacks(s)
 
 	// Only allocation RPCs can run until every callback is registered.
-	s.startAndUpdateHealthy()
+	if !s.startAndUpdateHealthy() {
+		return
+	}
 	s.recoveryBarrier.Ready()
 }
 
@@ -313,12 +315,15 @@ func (s *mixCoordImpl) Start() error {
 	return nil
 }
 
-// startAndUpdateHealthy is the internal impl actually start mixcoord
-// it could be invoked by:
-// - `Start()` when enableActiveStandBy is false
-// - `activateFunc` when enableActiveStandBy is true
-func (s *mixCoordImpl) startAndUpdateHealthy() {
-	s.UpdateStateCode(commonpb.StateCode_Healthy)
+// startAndUpdateHealthy transitions mixcoord from StandBy to Healthy and
+// starts active-only background work. It returns false when shutdown has
+// already moved the state out of StandBy.
+func (s *mixCoordImpl) startAndUpdateHealthy() bool {
+	if !s.stateCode.CompareAndSwap(int32(commonpb.StateCode_StandBy), int32(commonpb.StateCode_Healthy)) {
+		mlog.Info(s.ctx, "skip mixCoord activation because state is no longer standby",
+			mlog.String("state", s.GetStateCode().String()))
+		return false
+	}
 	// task-creation feature counters (see internal/featureusage)
 	featureusage.SetEnabled(Params.CommonCfg.FeatureUsageCountersEnabled.GetAsBool())
 	s.startPosixCleanupTask()
@@ -333,6 +338,7 @@ func (s *mixCoordImpl) startAndUpdateHealthy() {
 	for _, fn := range fns {
 		fn()
 	}
+	return true
 }
 
 // OnActive runs fn once this replica is ACTIVE: sub-coordinators initialized,
@@ -491,6 +497,7 @@ func (s *mixCoordImpl) posixCleanupLoop(ctx context.Context) {
 }
 
 func (s *mixCoordImpl) Stop() error {
+	s.UpdateStateCode(commonpb.StateCode_Abnormal)
 	mlog.Info(s.ctx, "graceful stop")
 	// Deferred, not done first: /management/* is how an operator drives a
 	// drain, and unregistering up front would make this coordinator answer 503
@@ -604,6 +611,7 @@ func (s *mixCoordImpl) GetStateCode() commonpb.StateCode {
 }
 
 func (s *mixCoordImpl) GracefulStop() {
+	s.UpdateStateCode(commonpb.StateCode_Abnormal)
 	if s.streamingCoord != nil {
 		s.streamingCoord.Stop()
 		s.streamingCoord = nil
```

**File**: `internal/coordinator/mix_coord_test.go` (modified, +159/-0)
```diff
@@ -34,9 +34,11 @@ import (
 	"github.com/milvus-io/milvus-proto/go-api/v3/milvuspb"
 	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
 	"github.com/milvus-io/milvus/internal/datacoord"
+	internalhttp "github.com/milvus-io/milvus/internal/http"
 	"github.com/milvus-io/milvus/internal/metacache"
 	"github.com/milvus-io/milvus/internal/querycoordv2"
 	"github.com/milvus-io/milvus/internal/rootcoord"
+	streamingcoord "github.com/milvus-io/milvus/internal/streamingcoord/server"
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/broadcaster"
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/broadcaster/broadcast"
 	"github.com/milvus-io/milvus/internal/util/dependency"
@@ -165,6 +167,163 @@ func TestMixcoord_EnableActiveStandby(t *testing.T) {
 	assert.NoError(t, err)
 }
 
+func TestMixCoord_StopMarksAbnormalBeforeCleanup(t *testing.T) {
+	ctx, cancel := context.WithCancel(t.Context())
+	defer cancel()
+	core := &mixCoordImpl{
+		ctx:              ctx,
+		cancel:           cancel,
+		streamingCoord:   &streamingcoord.Server{},
+		queryCoordServer: &querycoordv2.Server{},
+		rootcoordServer:  &rootcoord.Core{},
+		session:          &sessionutil.Session{},
+	}
+	checks := 0
+	checkAbnormal := func() {
+		checks++
+		states, err := core.GetComponentStates(t.Context(), &milvuspb.GetComponentStatesRequest{})
+		require.NoError(t, err)
+		assert.Equal(t, commonpb.StateCode_Abnormal, states.GetState().GetStateCode())
+	}
+	streamStop := mockey.Mock((*streamingcoord.Server).Stop).To(func(*streamingcoord.Server) {
+		checkAbnormal()
+	}).Build()
+	defer streamStop.UnPatch()
+	queryStop := mockey.Mock((*querycoordv2.Server).Stop).Return(nil).Build()
+	defer queryStop.UnPatch()
+	rootStop := mockey.Mock((*rootcoord.Core).Stop).Return(nil).Build()
+	defer rootStop.UnPatch()
+	verifier := mockey.Mock(internalhttp.RegisterManagementVerifier).Return().Build()
+	defer verifier.UnPatch()
+
+	core.UpdateStateCode(commonpb.StateCode_Healthy)
+	core.GracefulStop()
+	require.Equal(t, 1, checks)
+	assert.Equal(t, commonpb.StateCode_Abnormal, core.GetStateCode())
+
+	core.UpdateStateCode(commonpb.StateCode_Healthy)
+	// Stop must mark the component unhealthy before it reaches GracefulStop.
+	core.posixCleanupCancel = checkAbnormal
+	require.NoError(t, core.Stop())
+	require.Equal(t, 2, checks)
+	assert.Equal(t, commonpb.StateCode_Abnormal, core.GetStateCode())
+}
+
+func TestMixCoord_ActivationRespectsGracefulStop(t *testing.T) {
+	paramtable.Init()
+
+	t.Run("skips activation when GracefulStop wins", func(t *testing.T) {
+		ctx, cancel := context.WithCancel(t.Context())
+		defer cancel()
+		core := &mixCoordImpl{
+			ctx:              ctx,
+			cancel:           cancel,
+			streamingCoord:   &streamingcoord.Server{},
+			queryCoordServer: &querycoordv2.Server{},
+			datacoordServer:  &datacoord.Server{},
+			rootcoordServer:  &rootcoord.Core{},
+			recoveryBarrier:  newRecoveryBarrier(),
+		}
+		core.UpdateStateCode(commonpb.StateCode_StandBy)
+
+		onActiveCalled := false
+		core.OnActive(func() {
+			onActiveCalled = true
+		})
+
+		paused := make(chan struct{})
+		resume := make(chan struct{})
+		mgrRouteCalled := false
+
+		dcDDL := mockey.Mock(datacoord.RegisterDDLCallbacks).Return().Build()
+		defer dcDDL.UnPatch()
+		qcDDL := mockey.Mock(querycoordv2.RegisterDDLCallbacks).Return().Build()
+		defer qcDDL.UnPatch()
+		rcDDL := mockey.Mock(rootcoord.RegisterDDLCallbacks).Return().Build()
+		defer rcDDL.UnPatch()
+		walCB := mockey.Mock(RegisterWALCallbacks).To(func(*mixCoordImpl) {
+			close(paused)
+			<-resume
+		}).Build()
+		defer walCB.UnPatch()
+		mgrRoute := mockey.Mock(RegisterMgrRoute).To(func(*mixCoordImpl) {
+			mgrRouteCalled = true
+		}).Build()
+		defer mgrRoute.UnPatch()
+		streamStop := mockey.Mock((*streamingcoord.Server).Stop).Return().Build()
+		defer streamStop.UnPatch()
+
+		done := make(chan struct{})
+		go func() {
+			defer close(done)
+			core.enableExternalAccess()
+		}()
+
+		<-paused
+		core.GracefulStop()
+		require.Equal(t, commonpb.StateCode_Abnormal, core.GetStateCode())
+
+		close(resume)
+		<-done
+
+		assert.Equal(t, commonpb.StateCode_Abnormal, core.GetStateCode())
+		assert.False(t, onActiveCalled)
+		assert.False(t, mgrRouteCalled)
+		assert.Nil(t, core.posixCleanupCancel)
+		core.OnActive(func() {
+			onActiveCalled = true
+		})
+		assert.False(t, onActiveCalled)
+
+		select {
+		case <-core.recoveryBarrier.ready:
+			t.Fatal("recovery barrier should remain closed after shutdown")
+		default:
+		}
+	})
+
+	t.Run("activates from StandBy when not stopped", func(t *testing.T) {
+		ctx, cancel := context.WithCancel(t.Context())
+		defer cancel()
+		core := &mixCoordImpl{
+			ctx:              ctx,
+			cancel:           cancel,
+			queryCoordServer: &querycoordv2.Server{},
+			datacoordServer:  &datacoord.Server{},
+			rootcoordServer:  &rootcoord.Core{},
+			recoveryBarrier:  newRecoveryBarrier(),
+		}
+		defer core.stopPosixCleanupTask()
+		core.UpdateStateCode(commo
```

---

### Incident Patch 3: `0a9c9859` (2026-12-29)
**Commit Message**: fix: cache DataNode ChunkManager by full StorageConfig with single-flight creation (#57604)

issue: #57601

### Summary

Enables and hardens `chunkMgrFactory` caching in
`internal/datanode/chunk_mgr_factory.go` so DataNode RPCs reuse
`storage.ChunkManager` instances instead of creating a fresh
object-storage client on every task.

### Root Cause

`chunkMgrFactory.cached` and `cacheKey(...)` were declared and
initialized in `internal/datanode/chunk_mgr_factory.go`, but
`NewChunkManager` never read or wrote `cached`. Every DataNode RPC
(`CompactionV2`, `PreImport`/`ImportV2`/`ImportV3`/`ReshardV3`,
`CreateJobV2`, `CopySegment`, `PKIndex`, etc.) created a brand-new
`ChunkManager`, causing repeated `BucketExists` calls, connection churn,
and redundant cloud STS/IAM calls. Additionally, the unused
`cacheKey(storageType, bucket, address)` omitted 13 other
`StorageConfig` fields (including `RootPath` and credentials).

### Key Changes

- **Full, secret-safe cache key**: Computes a length-prefixed SHA-256
hex digest covering all 16 `*indexpb.StorageConfig` fields forwarded to
`storage.NewChunkManagerFactory` (`StorageType`, `RootPath`, `Address`,
`AccessKeyID`, `SecretAccessKey`, `UseSSL`,

**File**: `internal/datanode/chunk_mgr_factory.go` (modified, +208/-7)
```diff
@@ -18,29 +18,66 @@ package datanode
 
 import (
 	"context"
-	"fmt"
+	"crypto/sha256"
+	"encoding/binary"
+	"encoding/hex"
+	"sync"
+
+	"github.com/hashicorp/golang-lru/v2/simplelru"
+	"google.golang.org/protobuf/proto"
 
 	"github.com/milvus-io/milvus/internal/storage"
 	"github.com/milvus-io/milvus/pkg/v3/objectstorage"
 	"github.com/milvus-io/milvus/pkg/v3/proto/indexpb"
-	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 )
 
 type StorageFactory interface {
 	NewChunkManager(ctx context.Context, config *indexpb.StorageConfig) (storage.ChunkManager, error)
 }
 
+type chunkMgrCreateFunc func(ctx context.Context, config *indexpb.StorageConfig) (storage.ChunkManager, error)
+
+type chunkMgrFlight struct {
+	done     chan struct{}
+	cm       storage.ChunkManager
+	err      error
+	panicVal any
+	waiters  int
+	finished bool
+	canceled bool
+	cancel   context.CancelFunc
+}
+
 type chunkMgrFactory struct {
-	cached *typeutil.ConcurrentMap[string, storage.ChunkManager]
+	mu       sync.Mutex
+	cached   *simplelru.LRU[string, storage.ChunkManager]
+	inflight map[string]*chunkMgrFlight
+	createFn chunkMgrCreateFunc
 }
 
+const defaultMaxCachedChunkManagers = 128
+
 func NewChunkMgrFactory() *chunkMgrFactory {
+	return newChunkMgrFactory(defaultMaxCachedChunkManagers, defaultCreateChunkManager)
+}
+
+func newChunkMgrFactory(maxSize int, createFn chunkMgrCreateFunc) *chunkMgrFactory {
+	if maxSize <= 0 {
+		maxSize = defaultMaxCachedChunkManagers
+	}
+	if createFn == nil {
+		createFn = defaultCreateChunkManager
+	}
+	cached, _ := simplelru.NewLRU[string, storage.ChunkManager](maxSize, nil)
 	return &chunkMgrFactory{
-		cached: typeutil.NewConcurrentMap[string, storage.ChunkManager](),
+		cached:   cached,
+		inflight: make(map[string]*chunkMgrFlight),
+		createFn: createFn,
 	}
 }
 
-func (m *chunkMgrFactory) NewChunkManager(ctx context.Context, config *indexpb.StorageConfig) (storage.ChunkManager, error) {
+func defaultCreateChunkManager(ctx context.Context, config *indexpb.StorageConfig) (storage.ChunkManager, error) {
 	chunkManagerFactory := storage.NewChunkManagerFactory(config.GetStorageType(),
 		objectstorage.RootPath(config.GetRootPath()),
 		objectstorage.Address(config.GetAddress()),
@@ -62,6 +99,170 @@ func (m *chunkMgrFactory) NewChunkManager(ctx context.Context, config *indexpb.S
 	return chunkManagerFactory.NewPersistentStorageChunkManager(ctx)
 }
 
-func (m *chunkMgrFactory) cacheKey(storageType, bucket, address string) string {
-	return fmt.Sprintf("%s/%s/%s", storageType, bucket, address)
+func (m *chunkMgrFactory) NewChunkManager(ctx context.Context, config *indexpb.StorageConfig) (storage.ChunkManager, error) {
+	if err := ctx.Err(); err != nil {
+		return nil, err
+	}
+
+	key := cacheKey(config)
+
+	m.mu.Lock()
+	if cm, ok := m.cached.Get(key); ok {
+		m.mu.Unlock()
+		return cm, nil
+	}
+
+	f, joining := m.inflight[key]
+	if joining {
+		f.waiters++
+		m.mu.Unlock()
+	} else {
+		// Detach caller cancellation so one waiter timing out or finishing
+		// cannot abort other waiters or poison a cached client whose
+		// credential provider (e.g. GCP OAuth2 TokenSource) retains ctx.
+		// Cancel only if creation fails or every waiter leaves before completion.
+		createCtx, cancel := context.WithCancel(context.WithoutCancel(ctx))
+		f = &chunkMgrFlight{
+			done:    make(chan struct{}),
+			waiters: 1,
+			cancel:  cancel,
+		}
+		m.inflight[key] = f
+		m.mu.Unlock()
+
+		var configCopy *indexpb.StorageConfig
+		if config != nil {
+			configCopy = proto.Clone(config).(*indexpb.StorageConfig)
+		}
+
+		go func() {
+			var cm storage.ChunkManager
+			var err error
+			var recovered any
+			func() {
+				defer func() {
+					if r := recover(); r != nil {
+						recovered = r
+					}
+				}()
+				cm, err = m.createFn(createCtx, configCopy)
+			}()
+
+			m.mu.Lock()
+			f.finished = true
+			if recovered != nil {
+				f.panicVal = recovered
+				f.canceled = true
+			} else if err != nil {
+				f.err = err
+				f.canceled = true
+			} else if f.canceled {
+				f.err = context.Canceled
+			} else {
+				m.cached.Add(key, cm)
+				f.cm = cm
+			}
+			if m.inflight[key] == f {
+				delete(m.inflight, key)
+			}
+			shouldCancel := f.canceled
+			close(f.done)
+			m.mu.Unlock()
+
+			if shouldCancel {
+				cancel()
+			}
+		}()
+	}
+
+	select {
+	case <-f.done:
+		if f.panicVal != nil {
+			panic(f.panicVal)
+		}
+		if f.err != nil {
+			return nil, f.err
+		}
+		return f.cm, nil
+	case <-ctx.Done():
+		m.mu.Lock()
+		f.waiters--
+		shouldCancel := !f.finished && f.waiters == 0
+		if shouldCancel {
+			f.canceled = true
+			if m.inflight[key] == f {
+				delete(m.inflight, key)
+			}
+		}
+		m.mu.Unlock()
+		if shouldCancel {
+			f.cancel()
+		}
+		return nil, ctx.Err()
+	}
+}
+
+func cacheKey(config *indexpb.StorageConfig) string {
+	h := sha256.New()
+	var buf [8]byte
+	writeString := func(s string) {
+		binary.LittleEndian.PutUint64(buf[:], uint64
```

**File**: `internal/datanode/chunk_mgr_factory_test.go` (added, +572/-0)
```diff
@@ -0,0 +1,572 @@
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
+package datanode
+
+import (
+	"context"
+	"fmt"
+	"os"
+	"path/filepath"
+	"sync"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/cockroachdb/errors"
+	"github.com/stretchr/testify/require"
+	"google.golang.org/protobuf/proto"
+
+	"github.com/milvus-io/milvus/internal/storage"
+	"github.com/milvus-io/milvus/pkg/v3/objectstorage"
+	"github.com/milvus-io/milvus/pkg/v3/proto/indexpb"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+)
+
+func testBaseStorageConfig() *indexpb.StorageConfig {
+	return &indexpb.StorageConfig{
+		StorageType:       "remote",
+		RootPath:          "files",
+		Address:           "s3.example.com:443",
+		AccessKeyID:       "AKIA_SECRET_KEY_ID_12345",
+		SecretAccessKey:   "SUPER_SECRET_ACCESS_KEY_98765",
+		UseSSL:            true,
+		SslCACert:         "/etc/ssl/certs/custom-ca.pem",
+		BucketName:        "milvus-bucket",
+		UseIAM:            false,
+		CloudProvider:     "aws",
+		IAMEndpoint:       "https://sts.example.com",
+		UseVirtualHost:    true,
+		RequestTimeoutMs:  30000,
+		Region:            "us-west-2",
+		GcpCredentialJSON: `{"type":"service_account","project_id":"demo-proj","private_key":"SECRET_PEM"}`,
+		SslTlsMinVersion:  "1.2",
+	}
+}
+
+func newStubChunkManager(root string) storage.ChunkManager {
+	return storage.NewLocalChunkManager(objectstorage.RootPath(root))
+}
+
+func TestChunkMgrFactoryCacheHit(t *testing.T) {
+	var calls atomic.Int32
+	factory := newChunkMgrFactory(16, func(_ context.Context, cfg *indexpb.StorageConfig) (storage.ChunkManager, error) {
+		n := calls.Add(1)
+		return newStubChunkManager(fmt.Sprintf("%s-%d", cfg.GetRootPath(), n)), nil
+	})
+
+	cfg1 := testBaseStorageConfig()
+	cfg2 := proto.Clone(cfg1).(*indexpb.StorageConfig)
+
+	cm1, err := factory.NewChunkManager(context.Background(), cfg1)
+	require.NoError(t, err)
+	cm2, err := factory.NewChunkManager(context.Background(), cfg2)
+	require.NoError(t, err)
+
+	require.Same(t, cm1, cm2)
+	require.Equal(t, int32(1), calls.Load())
+
+	// Nil config should not panic and should behave consistently with zero values.
+	cmNil1, err := factory.NewChunkManager(context.Background(), nil)
+	require.NoError(t, err)
+	cmNil2, err := factory.NewChunkManager(context.Background(), &indexpb.StorageConfig{})
+	require.NoError(t, err)
+	require.Same(t, cmNil1, cmNil2)
+	require.Equal(t, int32(2), calls.Load())
+}
+
+func TestChunkMgrFactoryCacheKeyAllFieldsDistinct(t *testing.T) {
+	base := testBaseStorageConfig()
+	baseKey := cacheKey(base)
+
+	// Key must be a 64-character hex SHA-256 digest and never leak raw secrets.
+	require.Len(t, baseKey, 64)
+	require.NotContains(t, baseKey, base.GetAccessKeyID())
+	require.NotContains(t, baseKey, base.GetSecretAccessKey())
+	require.NotContains(t, baseKey, base.GetGcpCredentialJSON())
+	require.NotContains(t, baseKey, "SECRET")
+
+	mutations := []struct {
+		name   string
+		mutate func(c *indexpb.StorageConfig)
+	}{
+		{"StorageType", func(c *indexpb.StorageConfig) { c.StorageType = "local" }},
+		{"RootPath", func(c *indexpb.StorageConfig) { c.RootPath = "files-v2" }},
+		{"Address", func(c *indexpb.StorageConfig) { c.Address = "s3.other.com:443" }},
+		{"AccessKeyID", func(c *indexpb.StorageConfig) { c.AccessKeyID = "AKIA_ROTATED_KEY_ID" }},
+		{"SecretAccessKey", func(c *indexpb.StorageConfig) { c.SecretAccessKey = "ROTATED_SECRET_KEY" }},
+		{"UseSSL", func(c *indexpb.StorageConfig) { c.UseSSL = !c.UseSSL }},
+		{"SslCACert", func(c *indexpb.StorageConfig) { c.SslCACert = "/etc/ssl/certs/other-ca.pem" }},
+		{"BucketName", func(c *indexpb.StorageConfig) { c.BucketName = "milvus-bucket-2" }},
+		{"UseIAM", func(c *indexpb.StorageConfig) { c.UseIAM = !c.UseIAM }},
+		{"CloudProvider", func(c *indexpb.StorageConfig) { c.CloudProvider = "gcp" }},
+		{"IAMEndpoint", func(c *indexpb.StorageConfig) { c.IAMEndpoint = "https://sts.other.com" }},
+		{"UseVirtualHost", func(c *indexpb.StorageConfig) { c.UseVirtualHost = !c.UseVirtualHost }},
+		{"RequestTimeoutMs", func(c *indexpb.StorageConfig) { c.RequestTimeoutMs = 60000 }},
+		{"Region", func(c *indexpb.StorageConfig) { c.Region = "ap-southeast-1" }},
+		{"GcpCredentialJSON", func(c *indexpb.Stor
```

#### Recent Merged Pull Requests:
- **PR #57757** (2026-12-29): test: check REST cancel error offsets for requestIds (@xiaofan-luan)
- **PR #57756** (2026-12-29): enhance: [3.0] support CMEK for Vortex columns and TEXT LOB storage (@ffacs)
- **PR #57732** (2026-12-29): fix: restore C++ unit test compilation after the test utility header split (@congqixia)
- **PR #57717** (closed): enhance: use committed manifests for Storage V3 segment file metadata (@xiaofan-luan)
- **PR #57710** (2026-12-29): fix: [3.0] decode field stats centroids explicitly instead of relying on decoder merge (@liliu-z)
- **PR #57701** (2026-12-29): fix: Use shared load admission in footer tests (@congqixia)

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

## X. preserve local file I/O worker priority when growing the pool

**RULE**:
When implementing operations in `internal/core/src/storage/FileWriterTest.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `29bbd82c`: preserve local file I/O worker priority when growing the pool. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/core/src/storage/FileWriterTest.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
#ifdef __linux__
#include <sys/resource.h>
#endif
#ifdef __linux__
TEST_F(FileWriterTest, SharedWorkersDoNotInheritSubmitterNice) {
    using namespace std::chrono_literals;
    const int expected = getpriority(PRIO_PROCESS, 0);
    if (expected >= 19 || std::thread::hardware_concurrency() < 2) {
        GTEST_SKIP();
    }
    auto& pool = LocalFileIOPool::GetInstance();
    pool.Configure(1);
    auto submit_low = [&] {
        auto result = std::make_shared<std::promise<int>>();
        auto future = result->get_future();
        std::thread submitter([&] {
            ASSERT_EQ(setpriority(PRIO_PROCESS, 0, 19), 0);
            pool.GetExecutor()->add(
                [result] { result->set_value(getpriority(PRIO_PROCESS, 0)); });
        });
        submitter.join();
        ASSERT_EQ(future.wait_for(5s), std::future_status::ready);
        EXPECT_EQ(future.get(), expected);
    };
    submit_low();

    // Grow while idle, then occupy one worker so the next submission
    // must run on the other one.
    pool.Configure(2);
    auto started = std::make_shared<std::promise<void>>();
    std::promise<void> release;
    auto gate = release.get_future().share();
    pool.GetExecut
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `29bbd82c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
