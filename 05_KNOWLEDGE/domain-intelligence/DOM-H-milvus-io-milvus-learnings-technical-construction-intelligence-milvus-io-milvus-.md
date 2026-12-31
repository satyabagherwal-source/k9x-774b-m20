# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io-milvus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T01:19:44.742Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T01:19:44.742Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io-milvus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source**: github ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Source Version**: `2e1c7b7b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T01:19:34.897Z  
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
> **Harvest Timestamp**: 2026-12-31T01:19:34.891Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46971 stars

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
- **Issue #57846** (2026-12-30): **fix: export snapshots whose segments share a text index build ID**
  *Symptoms*: issue: #57824  Follow-up to #57830, which gives new compaction outputs their own text index build IDs. This PR covers the segments that already share one, including those written by 3.0. The two PRs are independent and can merge in either order.  Compactions used the plan ID as the text index build ID of every output segment. Snapshot export expected each build ID once, so it rejected the second segment with `duplicate build <id> in pinned snapshot manifests`. Retrying did not help.  Export now accepts a build ID that several segments or ranges report. It still fails if a segment reports a build ID that the snapshot does not list, or if a listed build ID is not found in any segment.  ### Behavior change to review  Export no longer rejects a vector or scalar index build ID that appears in two segments. The issue suggested keeping that check, but a range reports only a list of IDs, so keeping it would need a new field in the export response. I left it out because a repeated ID cannot mix up files: each index path is still checked against its own segment, and restore assigns new build IDs per segment.  ### Testing  - New `TestExportSegmentsSharingTextBuildID` exports two segments with one text build ID, as one range and as two. Both cases fail without the fix. It also checks that unknown and missing build IDs are still rejected. - `TestSummarySnapshotResolvesPinnedIndexesForRestoreAndExport` expected a repeated ID across shards to fail. It now expects success, and a failure for 

- **Issue #57836** (2026-12-30): **[Bug]: Repeated column-group IDs overwrite earlier binlogs during load-info conversion. Confirmed...**
  *Symptoms*: Discovered as a pre-existing defect during AI Code Review of PR #57720 (https://github.com/milvus-io/milvus/pull/57720), merge-base `f1f6e8e50d24`.  ### Location `internal/core/src/segcore/SegmentGrowingImpl.cpp:4592`  ### Summary Repeated column-group IDs overwrite earlier binlogs during load-info conversion. Confirmed unchanged from base and tracked in #57729 and #57735.  ### Context - Source PR: https://github.com/milvus-io/milvus/pull/57720 - Base commit checked: `f1f6e8e50d2461a79e8dd7edaa5ffd7786fe12ea` - Note: Auto-created from `Pre-existing issues` during AI Code Review; please verify and triage.  <!-- milvus-ai-preexisting:4c10ab00352b -->
  **Post-Mortem & Fix Analysis**:
  > Duplicate of #57729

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

### Incident Patch 1: `d7f3e1dc` (2026-12-30)
**Commit Message**: fix: run vector engine loads on the waiting caller (#57175)

issue: #51245

Follow-up to #57126.

## Why

A cold vector pin on SEARCH waited for a MIDDLE worker to run Knowhere.
A pin on MIDDLE could also queue behind other MIDDLE workers waiting for
their own pins. Only the initial synchronous warmup reused its waiting
caller.

## Change

Capture the executor driven by each pin or warmup before `RunLegacyLoad`
switches to ASYNC_LOAD. `SemiInlineGet` and `blockingWait` let the
waiting thread run the engine callback after suspension. This keeps
direct SEARCH pins on SEARCH, MIDDLE pins on their own worker and
prefetch work on the waiting prefetch worker. Both memory and disk
loaders use this path.

Blocking local file staging stays on the local file I/O pool. Knowhere
may still block its caller on synchronous remote reads. Concurrent pins
for the same cell still share the load initiated by the first caller.

## Verification

- Reproduced the thread mismatch on master for lazy SEARCH and MIDDLE
pins. The regression test compares thread IDs and also covers
synchronous warmup and prefetch.
- Compiled the affected loaders and tests against existing native build
artifacts. All 71 tests f

**File**: `internal/core/src/index/LegacyIndexLoadTest.cpp` (modified, +14/-12)
```diff
@@ -18,7 +18,9 @@
 #include "index/test_utils/IndexCacheTestUtils.h"
 #include "index/test_utils/TestArtifactIO.h"
 #include "index/vector/VectorLoadExecution.h"
-#include "folly/system/ThreadName.h"
+#include "futures/Executor.h"
+#include "storage/PrefetchThreadPool.h"
+#include "storage/ThreadPools.h"
 
 #include <gtest/gtest.h>
 #include <array>
@@ -1734,26 +1736,25 @@ TEST(VectorLoadExecutionTest, SkipOperationCancelledWhileQueued) {
     EXPECT_FALSE(called);
 }
 
-TEST(VectorLoadExecutionTest, SyncWarmupReusesCallerAndLazyPinUsesMiddle) {
+TEST(VectorLoadExecutionTest, WarmupAndLazyPinReuseWaitingCaller) {
     TestArtifactData data;
-    for (bool warmup : {true, false}) {
+    auto check = [&](bool warmup) {
         auto cache = TestIndexCacheConfig();
         if (!warmup) {
             cache.meta.cache_warmup_policy =
                 CacheWarmupPolicy::CacheWarmupPolicy_Disable;
         }
         const auto caller = std::this_thread::get_id();
         std::thread::id worker;
-        std::string name;
         auto load = [&](storage::FileSource&,
                         const storage::LoadOptions&,
                         bool async,
                         folly::Executor* executor)
             -> folly::coro::Task<std::unique_ptr<KnowhereEngine>> {
             EXPECT_TRUE(async);
+            EXPECT_NE(std::this_thread::get_id(), caller);
             auto deserialize = [&] {
                 worker = std::this_thread::get_id();
-                name = folly::getCurrentThreadName().value_or("");
                 throw std::runtime_error("deserialize failed");
             };
             co_await RunVectorEngineTask(executor, deserialize);
@@ -1766,15 +1767,16 @@ TEST(VectorLoadExecutionTest, SyncWarmupReusesCallerAndLazyPinUsesMiddle) {
                 cache,
                 nullptr,
                 load);
-            slot->PinAllCells(nullptr).get();
+            cachinglayer::SemiInlineGet(slot->PinCells(nullptr, {0}));
         };
         EXPECT_THROW(attempt(), std::runtime_error);
-        if (warmup) {
-            EXPECT_EQ(worker, caller);
-        } else {
-            EXPECT_TRUE(name.starts_with("MIDD_SEGC_POOL")) << name;
-        }
-    }
+        EXPECT_EQ(worker, caller);
+    };
+    auto* middle = &ThreadPools::GetExecutor(MIDDLE);
+    folly::via(middle, [&] { check(true); }).get();
+    folly::via(futures::getSearchCPUExecutor(), [&] { check(false); }).get();
+    folly::via(middle, [&] { check(false); }).get();
+    folly::via(GetPrefetchThreadPool().get(), [&] { check(false); }).get();
 }
 
 TEST_F(LegacyIndexLoadTest, VectorHeapAndMmapPreserveNullableAndAllNullRows) {
```

**File**: `internal/core/src/index/vector/README.md` (modified, +6/-6)
```diff
@@ -41,12 +41,12 @@ operator schedules prefetch concurrently with filtering; merely creating a Reade
 the engine. The temporary prefetch Reader releases its pin at destruction, after which residency
 follows the cache policy.
 
-With async reads, `RunLegacyLoad` schedules the load on ASYNC_LOAD. The vector loaders
-send blocking file staging to LocalFileIOPool. Knowhere deserialization can synchronously
-read remote streams, so background warmup and on-demand loads run engine calls on MIDDLE.
-Foreground warmup uses the executor driven by the waiting caller, which can itself be
-a MIDDLE worker. Later reloads use MIDDLE. A native call occupies its worker until it
-returns, including time spent waiting for remote data.
+With async reads, `RunLegacyLoad` schedules load orchestration on ASYNC_LOAD. The vector
+loaders send blocking file staging to LocalFileIOPool. Before switching to ASYNC_LOAD,
+each load captures the executor driven by the thread waiting for the pin or warmup.
+That thread runs the Knowhere calls, including synchronous remote reads. A direct search
+pin stays on SEARCH, a MIDDLE worker reuses its own thread, and prefetch or background
+warmup uses its waiting prefetch worker. Reloads use the caller of the new pin.
 
 A native lazy-loading backend manages its own data cache. Persisted loads with cache configuration
 use a non-evictable engine slot for loading admission and resident resource accounting; the slot
```

**File**: `internal/core/src/index/vector/VectorLoadExecution.h` (modified, +4/-13)
```diff
@@ -27,7 +27,6 @@
 #include "index/SingleCellIndexStorageTranslator.h"
 #include "index/vector/KnowhereEngine.h"
 #include "storage/EntryStreamUtils.h"
-#include "storage/ThreadPools.h"
 
 namespace milvus::index {
 
@@ -57,23 +56,16 @@ CreateVectorSlot(LegacyIndexSource source,
                  Load load_engine) {
     // Keep Knowhere reads on the source's pinned mode across warmup and reloads.
     options.params[ENABLE_ASYNC_LOAD] = source.use_async;
-    bool sync_warmup = cache.meta.cache_warmup_policy ==
-                       CacheWarmupPolicy::CacheWarmupPolicy_Sync;
     auto load = [source = std::move(source),
                  options = std::move(options),
-                 sync_warmup,
                  load_engine](OpContext* ctx) mutable
         -> folly::coro::Task<std::unique_ptr<KnowhereEngine>> {
         folly::Executor::KeepAlive<> executor;
         if (source.use_async) {
-            // CreateCacheSlot drives synchronous warmup on its caller, which may
-            // already occupy MIDDLE. Never queue back to that pool in this case.
-            if (std::exchange(sync_warmup, false)) {
-                executor = folly::getKeepAliveToken(
-                    co_await folly::coro::co_current_executor);
-            } else {
-                executor = ThreadPools::GetMiddleLoadExecutor(ctx);
-            }
+            // The waiting pin or warmup caller drives this executor even after
+            // RunLegacyLoad switches to ASYNC_LOAD. Don't requeue to its pool.
+            executor = folly::getKeepAliveToken(
+                co_await folly::coro::co_current_executor);
         }
         auto open = [&](storage::FileSource& files,
                         const storage::LoadOptions& opts,
@@ -83,7 +75,6 @@ CreateVectorSlot(LegacyIndexSource source,
         co_return co_await RunLegacyLoad<std::unique_ptr<KnowhereEngine>>(
             source, options, open, ctx);
     };
-    // RunLegacyLoad binds ASYNC_LOAD after we capture the warmup executor.
     return cachinglayer::Manager::GetInstance().CreateCacheSlot<KnowhereEngine>(
         std::make_unique<SingleCellIndexStorageTranslator<KnowhereEngine>>(
             std::move(cache), /*use_async=*/false, std::move(load)),
```

---

### Incident Patch 2: `9591b151` (2026-12-30)
**Commit Message**: fix: return a range error for invalid rows in compact nullable Go SDK columns (#57793)

issue: #57792

### What changed

`NewNullableColumnInt64("n", []int64{42}, []bool{false, true})` has two
rows. Calling `Get(2)` panics because the getter indexes the compact row
mapping before checking the range.

Leave out-of-bounds indices for the existing range check. In-range rows
still go through the mapping, including the null sentinel. `MustValue`
still panics on invalid input and now checks the upper bound explicitly.

### Tests

- Added the public constructor case from #57792. On master at 1013a99,
Get(2) panics. The index tests passed 100 times with this change,
including the exact errors for Get(2) and Get(3).
- The SDK query decoder returned range errors for all six invalid scalar
reads across both validity encodings, up from zero. The three vector
controls still returned errors. No live server was used.
- On Linux from `client/`, `go test -tags dynamic,test -gcflags="all=-N
-l" -count=1 ./...` passed in all 13 packages with tests. 2,023 tests
and subtests passed, three skipped.
- gofmt, go vet and lint on the review diff passed. The column package
had the same four unrelated lint fi

**File**: `client/column/generic_base.go` (modified, +3/-2)
```diff
@@ -292,7 +292,8 @@ func (c *genericColumnBase[T]) Value(idx int) (T, error) {
 }
 
 func (c *genericColumnBase[T]) valueIndex(idx int) int {
-	if !c.nullable || c.sparseMode {
+	// Leave invalid row indices unchanged for the caller's range check.
+	if !c.nullable || c.sparseMode || idx < 0 || idx >= c.Len() {
 		return idx
 	}
 	return c.indexMapping[idx]
@@ -304,7 +305,7 @@ func (c *genericColumnBase[T]) Data() []T {
 
 func (c *genericColumnBase[T]) MustValue(idx int) T {
 	idx = c.valueIndex(idx)
-	if idx < 0 || idx > c.Len() {
+	if idx < 0 || idx >= len(c.values) {
 		panic("index out of range")
 	}
 	return c.values[idx]
```

**File**: `client/column/generic_base_test.go` (modified, +23/-0)
```diff
@@ -89,6 +89,19 @@ func (s *GenericBaseSuite) TestIndexAccess() {
 	})
 }
 
+func (s *GenericBaseSuite) TestCompactNullableRowBounds() {
+	col, err := NewNullableColumnInt64("n", []int64{42}, []bool{false, true})
+	s.Require().NoError(err)
+
+	value, err := col.Get(1)
+	s.Require().NoError(err)
+	s.Equal(int64(42), value)
+	for _, idx := range []int{2, 3} {
+		_, err := col.Get(idx)
+		s.EqualError(err, fmt.Sprintf("index %d out of range[0, 2)", idx))
+	}
+}
+
 func (s *GenericBaseSuite) TestIndexAccess_Nullable() {
 	name := fmt.Sprintf("test_%d", rand.Intn(10))
 
@@ -107,6 +120,16 @@ func (s *GenericBaseSuite) TestIndexAccess_Nullable() {
 		err := gb.ValidateNullable()
 		s.NoError(err)
 
+		for _, idx := range []int{-1, gb.Len()} {
+			_, err := gb.Get(idx)
+			s.Error(err)
+			_, err = gb.GetAsInt64(idx)
+			s.Error(err)
+			_, err = gb.Value(idx)
+			s.Error(err)
+			s.Panics(func() { gb.MustValue(idx) })
+		}
+
 		for idx, valid := range validData {
 			if valid {
 				v, err := gb.Value(idx)
```

---

### Incident Patch 3: `a2c4a088` (2026-12-30)
**Commit Message**: fix: validate mh_lsh_band when creating MINHASH_LSH indexes (#57747)

issue: #47748

## What changed

Validate an explicitly supplied `mh_lsh_band` in the shared field-aware
index validation path. Reject non-integers and non-positive values. For
MinHash function output, reject more bands than hashes using the schema
dimension checked by `ValidateMinHashFunction` (32 bits per hash). This
also covers an inferred `num_hashes`.

Keep the existing index default when the band is omitted. Raw binary
signatures can have a different element width, so the function-specific
upper bound applies only to function output. Non-divisor band counts
within the valid range remain supported.

Preserve the original numeric token inside nested JSON index parameters
so a fractional band cannot round to a valid integer.

## Regression coverage

- Exercise boundary values, invalid values, nested JSON, omitted bands
and raw binary signatures in `indexparamcheck`.
- Re-enable the Python client cases for 0, -1 and 26 bands with 16
hashes, and check the error code and message. Keep the positive test
within the configured hash count.

## Local verification

The full `internal/util/indexparamcheck` package passed

**File**: `internal/distributed/proxy/httpserver/request_v2.go` (modified, +7/-0)
```diff
@@ -933,6 +933,13 @@ type IndexParam struct {
 	Params     map[string]interface{} `json:"params"`
 }
 
+// UnmarshalJSON preserves numeric literals in Params so a fractional value
+// cannot round to an integer before index validation.
+func (p *IndexParam) UnmarshalJSON(data []byte) error {
+	type plainIndexParam IndexParam
+	return json.UnmarshalUseNumber(data, (*plainIndexParam)(p))
+}
+
 type IndexParamReq struct {
 	DbName         string       `json:"dbName"`
 	CollectionName string       `json:"collectionName" binding:"required"`
```

**File**: `internal/distributed/proxy/httpserver/utils_test.go` (modified, +43/-0)
```diff
@@ -32,6 +32,7 @@ import (
 	"github.com/bytedance/mockey"
 	"github.com/cockroachdb/errors"
 	"github.com/gin-gonic/gin"
+	"github.com/gin-gonic/gin/binding"
 	"github.com/prometheus/client_golang/prometheus/testutil"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
@@ -45,6 +46,7 @@ import (
 	"github.com/milvus-io/milvus/internal/proxy"
 	"github.com/milvus-io/milvus/internal/proxy/fieldvalidator"
 	"github.com/milvus-io/milvus/internal/proxy/metacache"
+	"github.com/milvus-io/milvus/internal/util/indexparamcheck"
 	"github.com/milvus-io/milvus/pkg/v3/common"
 	"github.com/milvus-io/milvus/pkg/v3/metrics"
 	"github.com/milvus-io/milvus/pkg/v3/proto/internalpb"
@@ -4672,6 +4674,47 @@ func TestConvertToExtraParams(t *testing.T) {
 	}
 }
 
+func TestMinHashBandRESTBinding(t *testing.T) {
+	paramtable.Init()
+	field := &schemapb.FieldSchema{
+		DataType:         schemapb.DataType_BinaryVector,
+		IsFunctionOutput: true,
+		TypeParams:       []*commonpb.KeyValuePair{{Key: common.DimKey, Value: "512"}},
+	}
+	for _, band := range []string{"1.0000000000000001", "1"} {
+		body := []byte(fmt.Sprintf(`{"collectionName":"docs","indexParams":[{
+			"fieldName":"signature","indexType":"MINHASH_LSH","metricType":"MHJACCARD",
+			"params":{"mh_lsh_band":%s}
+		}]}`, band))
+		var indexReq IndexParamReq
+		var collectionReq CollectionReq
+		require.NoError(t, binding.JSON.BindBody(body, &indexReq))
+		require.NoError(t, binding.JSON.BindBody(body, &collectionReq))
+
+		for name, indexes := range map[string][]IndexParam{
+			"CreateIndex":      indexReq.IndexParams,
+			"CreateCollection": collectionReq.IndexParams,
+		} {
+			t.Run(name+"/band="+band, func(t *testing.T) {
+				require.Len(t, indexes, 1)
+				extra, err := convertToExtraParams(indexes[0])
+				require.NoError(t, err)
+				params, err := indexparamcheck.ExpandIndexParams(extra)
+				require.NoError(t, err)
+				assert.Equal(t, band, params["mh_lsh_band"])
+
+				err = indexparamcheck.ValidateFieldIndexParams(field, params)
+				if band == "1" {
+					assert.NoError(t, err)
+					return
+				}
+				assert.ErrorIs(t, err, merr.ErrParameterInvalid)
+				assert.ErrorContains(t, err, "mh_lsh_band must be a positive integer")
+			})
+		}
+	}
+}
+
 func TestGenerateExpressionTemplate(t *testing.T) {
 	var mixedAns [][]byte
 
```

**File**: `internal/util/indexparamcheck/index_params_validation.go` (modified, +33/-2)
```diff
@@ -19,6 +19,7 @@ package indexparamcheck
 import (
 	"encoding/json"
 	"fmt"
+	"strconv"
 	"strings"
 
 	"google.golang.org/protobuf/proto"
@@ -325,7 +326,7 @@ func PrepareFunctionOutputIndexParams(functionType schemapb.FunctionType, field
 	return indexParamsMap, true, nil
 }
 
-// Keep the original decimal tokens for the block limits. Converting through
+// Keep the original decimal tokens for integer limits. Converting through
 // float64 would turn e.g. 2097152 into 2.097152e+06 before integer validation.
 // Other parameters retain the conversions used by funcutil.JSONToMap.
 func expandJSONIndexParams(input string) (map[string]string, error) {
@@ -335,7 +336,7 @@ func expandJSONIndexParams(input string) (map[string]string, error) {
 	}
 	params := make(map[string]string, len(fields))
 	for key, raw := range fields {
-		if (key == SortBlockRowsKey || key == SortBlockBytesKey) && raw[0] != '"' {
+		if (key == SortBlockRowsKey || key == SortBlockBytesKey || key == minHashLSHBandKey) && raw[0] != '"' {
 			params[key] = string(raw)
 			continue
 		}
@@ -446,6 +447,31 @@ func ValidateArrayIndexField(field *schemapb.FieldSchema) error {
 	return nil
 }
 
+const minHashLSHBandKey = "mh_lsh_band"
+
+func validateMinHashLSHBand(field *schemapb.FieldSchema, params map[string]string) error {
+	raw, ok := params[minHashLSHBandKey]
+	if !ok {
+		return nil
+	}
+	band, err := strconv.ParseInt(raw, 10, 32)
+	if err != nil || band <= 0 {
+		return merr.WrapErrParameterInvalidMsg("mh_lsh_band must be a positive integer, got %q", raw)
+	}
+	// ValidateMinHashFunction enforces 32 bits per hash, even when num_hashes
+	// is inferred. User-supplied binary signatures can use other element widths.
+	if field.GetIsFunctionOutput() && field.GetDataType() == schemapb.DataType_BinaryVector {
+		dim, err := strconv.ParseInt(params[common.DimKey], 10, 64)
+		if err != nil || dim <= 0 || dim%32 != 0 {
+			return merr.WrapErrParameterInvalidMsg("invalid MinHash output dimension %q", params[common.DimKey])
+		}
+		if numHashes := dim / 32; band > numHashes {
+			return merr.WrapErrParameterInvalidMsg("mh_lsh_band (%d) must not exceed num_hashes (%d)", band, numHashes)
+		}
+	}
+	return nil
+}
+
 // ValidateFieldIndexParams runs the field-aware index validation that the
 // create_index path applies (params size, checker existence, dimension
 // fill+match, data-type compatibility, train-params validation), so the
@@ -496,6 +522,11 @@ func ValidateFieldIndexParams(field *schemapb.FieldSchema, indexParamsMap map[st
 			return err
 		}
 	}
+	if indexType == "MINHASH_LSH" {
+		if err := validateMinHashLSHBand(field, indexParamsMap); err != nil {
+			return err
+		}
+	}
 
 	effectiveField := field
 	if effectiveDataType != field.GetDataType() {
```

**File**: `internal/util/indexparamcheck/index_params_validation_test.go` (modified, +66/-0)
```diff
@@ -344,6 +344,72 @@ func TestValidateVisibleIndexParamsCanonicalization(t *testing.T) {
 	assert.Error(t, ValidateVisibleIndexParams(false, map[string]string{common.IndexVisibleKey: "not_a_bool"}))
 }
 
+func TestValidateFieldIndexParamsMinHashBand(t *testing.T) {
+	paramtable.Init()
+	field := &schemapb.FieldSchema{
+		DataType:         schemapb.DataType_BinaryVector,
+		IsFunctionOutput: true,
+		TypeParams:       []*commonpb.KeyValuePair{{Key: common.DimKey, Value: "512"}},
+	}
+	for _, tc := range []struct {
+		band    string
+		wantErr string
+	}{
+		{"1", ""},
+		{"6", ""},
+		{"16", ""},
+		{"0", "positive integer"},
+		{"-1", "positive integer"},
+		{"", "positive integer"},
+		{"1.5", "positive integer"},
+		{"bad", "positive integer"},
+		{"2147483648", "positive integer"},
+		{"17", "num_hashes (16)"},
+		{"26", "num_hashes (16)"},
+	} {
+		t.Run("band="+tc.band, func(t *testing.T) {
+			params := map[string]string{
+				common.IndexTypeKey:  "MINHASH_LSH",
+				common.MetricTypeKey: metric.MHJACCARD,
+				"mh_lsh_band":        tc.band,
+			}
+			err := ValidateFieldIndexParams(field, params)
+			if tc.wantErr == "" {
+				assert.NoError(t, err)
+				return
+			}
+			assert.ErrorIs(t, err, merr.ErrParameterInvalid)
+			assert.ErrorContains(t, err, "mh_lsh_band")
+			assert.ErrorContains(t, err, tc.wantErr)
+		})
+	}
+
+	t.Run("omitted band keeps the index default", func(t *testing.T) {
+		params := map[string]string{common.IndexTypeKey: "MINHASH_LSH", common.MetricTypeKey: metric.MHJACCARD}
+		assert.NoError(t, ValidateFieldIndexParams(field, params))
+		assert.NotContains(t, params, "mh_lsh_band")
+	})
+
+	t.Run("nested JSON band is not rounded to an integer", func(t *testing.T) {
+		params, err := ExpandIndexParams([]*commonpb.KeyValuePair{
+			{Key: common.IndexTypeKey, Value: "MINHASH_LSH"},
+			{Key: common.MetricTypeKey, Value: metric.MHJACCARD},
+			{Key: common.ParamsKey, Value: `{"mh_lsh_band":1.0000000000000001}`},
+		})
+		assert.NoError(t, err)
+		assert.ErrorContains(t, ValidateFieldIndexParams(field, params), "mh_lsh_band must be a positive integer")
+	})
+
+	t.Run("raw binary signatures may use narrower hashes", func(t *testing.T) {
+		raw := &schemapb.FieldSchema{DataType: schemapb.DataType_BinaryVector, TypeParams: field.TypeParams}
+		params := map[string]string{
+			common.IndexTypeKey: "MINHASH_LSH", common.MetricTypeKey: metric.MHJACCARD,
+			"mh_lsh_band": "32", "mh_element_bit_width": "8",
+		}
+		assert.NoError(t, ValidateFieldIndexParams(raw, params))
+	})
+}
+
 func TestValidateFieldIndexParams(t *testing.T) {
 	paramtable.Init()
 
```

**File**: `tests/python_client/milvus_client/test_milvus_client_minhash.py` (modified, +12/-10)
```diff
@@ -486,7 +486,7 @@ def test_minhash_token_level_variations(self, token_level):
         assert len(results[0]) <= 5
 
     @pytest.mark.tags(CaseLabel.L1)
-    @pytest.mark.parametrize("mh_lsh_band", [4, 8, 16, 32])
+    @pytest.mark.parametrize("mh_lsh_band", [1, 4, 8, default_num_hashes])
     def test_minhash_index_band_variations(self, mh_lsh_band):
         """
         target: test MinHashLSH index with different band values
@@ -5502,7 +5502,6 @@ def test_minhash_nonexistent_output_field(self):
 
     @pytest.mark.tags(CaseLabel.L1)
     @pytest.mark.parametrize("band_value", [0, -1])
-    @pytest.mark.xfail(reason="Bug #47748: server does not validate mh_lsh_band values (0, -1, >num_hashes)")
     def test_minhash_invalid_lsh_band(self, band_value):
         """
         target: test MINHASH_LSH index with invalid mh_lsh_band values
@@ -5527,21 +5526,23 @@ def test_minhash_invalid_lsh_band(self, band_value):
             )
         )
 
+        self.create_collection(client, collection_name, schema=schema)
+
         index_params = self.prepare_index_params(client)[0]
         index_params.add_index(
             field_name=default_minhash_field_name,
             index_type="MINHASH_LSH",
             metric_type="MHJACCARD",
             params={"mh_lsh_band": band_value},
         )
-        self.create_collection(
+        err, _ = self.create_index(
             client,
             collection_name,
-            schema=schema,
             index_params=index_params,
             check_task=CheckTasks.err_res,
-            check_items={ct.err_code: 65535},
+            check_items={ct.err_code: 1100, ct.err_msg: "mh_lsh_band must be a positive integer"},
         )
+        assert err.code == 1100
 
     @pytest.mark.tags(CaseLabel.L2)
     def test_minhash_search_wrong_metric_type(self):
@@ -5597,12 +5598,11 @@ def test_minhash_search_wrong_metric_type(self):
         )
 
     @pytest.mark.tags(CaseLabel.L2)
-    @pytest.mark.xfail(reason="Bug #47748: server does not validate mh_lsh_band values (0, -1, >num_hashes)")
     def test_minhash_lsh_band_exceeds_num_hashes(self):
         """
         target: test mh_lsh_band value exceeding num_hashes
         method: create index with mh_lsh_band > num_hashes
-        expected: error raised - band must divide evenly or be valid
+        expected: index creation rejects more bands than hashes
         """
         client = self._client()
         collection_name = cf.gen_collection_name_by_testcase_name()
@@ -5622,21 +5622,23 @@ def test_minhash_lsh_band_exceeds_num_hashes(self):
             )
         )
 
+        self.create_collection(client, collection_name, schema=schema)
+
         index_params = self.prepare_index_params(client)[0]
         index_params.add_index(
             field_name=default_minhash_field_name,
             index_type="MINHASH_LSH",
             metric_type="MHJACCARD",
             params={"mh_lsh_band": default_num_hashes + 10},  # Exceeds num_hashes
         )
-        self.create_collection(
+        err, _ = self.create_index(
             client,
             collection_name,
-            schema=schema,
             index_params=index_params,
             check_task=CheckTasks.err_res,
-            check_items={ct.err_code: 65535},
+            check_items={ct.err_code: 1100, ct.err_msg: "must not exceed num_hashes"},
         )
+        assert err.code == 1100
 
 
 class TestMilvusClientMinHashEdgeCases(TestMilvusClientV2Base):
```

#### Recent Merged Pull Requests:
- **PR #57846** (closed): fix: export snapshots whose segments share a text index build ID (@xiaofan-luan)
- **PR #57822** (2026-12-30): enhance: Enable configurable ZSTD compression by default for the Pulsar WAL (@tinswzy)
- **PR #57809** (2026-12-30): build(deps): [hotfix-2.6.28] bump milvus-storage to e8466134 for EKS Pod Identity (@jiaqizho)
- **PR #57808** (2026-12-30): build(deps): [2.6] bump milvus-storage to e8466134 for EKS Pod Identity (@jiaqizho)
- **PR #57807** (2026-12-30): feat: support grep output shaping options -o and -M (@junjiejiangjjj)
- **PR #57805** (2026-12-30): fix: use request timestamp for entity-level TTL physical time (@bigsheeper)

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

## X. run vector engine loads on the waiting caller

**RULE**:
When implementing operations in `internal/core/src/index/LegacyIndexLoadTest.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d7f3e1dc`: run vector engine loads on the waiting caller. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/core/src/index/LegacyIndexLoadTest.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
#include "futures/Executor.h"
#include "storage/PrefetchThreadPool.h"
#include "storage/ThreadPools.h"
TEST(VectorLoadExecutionTest, WarmupAndLazyPinReuseWaitingCaller) {
    auto check = [&](bool warmup) {
            EXPECT_NE(std::this_thread::get_id(), caller);
            cachinglayer::SemiInlineGet(slot->PinCells(nullptr, {0}));
        EXPECT_EQ(worker, caller);
    };
    auto* middle = &ThreadPools::GetExecutor(MIDDLE);
    folly::via(middle, [&] { check(true); }).get();
    folly::via(futures::getSearchCPUExecutor(), [&] { check(false); }).get();
    folly::via(middle, [&] { check(false); }).get();
    folly::via(GetPrefetchThreadPool().get(), [&] { check(false); }).get();
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
#include "folly/system/ThreadName.h"
TEST(VectorLoadExecutionTest, SyncWarmupReusesCallerAndLazyPinUsesMiddle) {
    for (bool warmup : {true, false}) {
        std::string name;
                name = folly::getCurrentThreadName().value_or("");
            slot->PinAllCells(nullptr).get();
        if (warmup) {
            EXPECT_EQ(worker, caller);
        } else {
            EXPECT_TRUE(name.starts_with("MIDD_SEGC_POOL")) << name;
        }
    }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d7f3e1dc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
