# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io/milvus Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "77789b22",
  "license": "Apache-2.0",
  "timestamp": "2026-12-23T09:52:45.817Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `77789b22`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-23T09:52:45.817Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io/milvus:

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-23T09:52:43.289Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46934 stars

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
- **Issue #57370** (2026-12-23): **fix: [cp 3.0] authorize REST v2 searches before schema validation**
  *Symptoms*: issue: #57067 pr: #57336  ## What changed  Backport the REST v2 Search authorization fix to 3.0. Check Search permission before looking up the schema for request validation. Keep the original dispatch check so an alias change during preparation triggers a fresh authorization decision.  ## Why 3.0 needs this  3.0 requires a vector field, so the scalar-only example in #57067 does not apply. A request without Search permission can still receive schema-dependent validation errors, including vector field names, before the handler checks Search. This affects vector and ID searches, `hybrid_search` and `advanced_search`.  ## Verification  - Adapted the regression tests to the existing 3.0 REST RBAC fixture. They cover denied requests skipping the handler's schema lookup, authorized callers retaining their validation errors, and a mocked alias change before dispatch. - Verified that the production changes match #57336. `gofmt` and `git diff --check` passed. - The unpatched baseline returned HTTP 200 with vector field names for a caller without Search permission. The patched regression test passed for all four request types. - Two single-run attempts hit the 10-minute test timeout. Running the `httpserver` package in two complementary groups (`^Test[A-H]` and `^Test[^A-H]`) passed all 402 top-level tests on `3464612256`.  The two checks do not pin a collection identity. If the alias changes before schema lookup, a validation error can still return before the dispatch check. Identity b

- **Issue #57362** (2026-12-23): **fix: align milvus-common to 555b0a689a for Knowhere 28844894**
  *Symptoms*: issue: #56378  ## Summary  Align `MILVUS-COMMON-VERSION` so `INDEX_ENGINE=CARDINAL` builds resolve `cachinglayer/LoadAdmissionController.h` and `cachinglayer/LoadOverheadController.h`. 
  **Post-Mortem & Fix Analysis**:
  > [ci-v2-notice] Comment /ci-rerun-default to rerun checks selected by changed files. To rerun individual checks, comment with: - /ci-rerun-build-ut-cov - /ci-rerun-e2e-default - /ci-rerun-e2e-amd - /ci-rerun-e2e-pulsar-wp (GCP Pulsar + Woodpecker) - /ci-rerun-code-check - /ci-rerun-build - /ci-rerun-build-all (multi-arch) - /ci-rerun-buildenv (builder images) - /ci-rerun-ut (all split UT) - /ci-rerun-ut-integration - /ci-rerun-ut-go - /ci-rerun-ut-cpp - /ci-rerun-build-ut-cov-tcus (TC-US only, subject to quota) - /ci-rerun-gosdk - /ci-rerun-gosdk-std - /ci-rerun-gosdk-dist-wp - /ci-rerun-e2e-dist-wp - /ci-rerun-code-check-macos  Questions? Contact @zhikunyao.
  > <!-- ciloop-result-14846 --> ### :white_check_mark: CI Loop Results  `d4e9075`  | Stage | Result | Duration | Tests | |-------|--------|----------|-------| | :white_check_mark: Build | SUCCESS | 13.1min | - | | :white_check_mark: Code-Check | SUCCESS | 11.4min | - | | :white_check_mark: UT-Integration | SUCCESS | 33.8min | - | | :white_check_mark: UT-GO | SUCCESS | 25.6min | - | | :white_check_mark: UT-CPP-Cov | SUCCESS | 55.4min | 24069 total, 24069 passed, 0 failed |  **Total:** 79min | [Pipeline](https://jenkins-milvus-ci.milvus.io/job/MILVUS-CI-V2-PR-PIPELINES/job/milvus-build-ut-ciloop-pipeline-for-tcus/14846/pipeline-overview/) | [Artifacts](https://jenkins-milvus-ci.milvus.io/job/MILVUS-CI-V2-PR-PIPELINES/job/milvus-build-ut-ciloop-pipeline-for-tcus/14846/artifact) **C++ coverage phases:** Compile 28.6min · UT 21.9min · LCOV 4.6min  **Overall Coverage:** 81.8% 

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

### Incident Patch 1: `695720ac` (2026-12-23)
**Commit Message**: fix: retry collection Flush safely during MixCoord failover (#57237)

issue: #57187

## Summary

During MixCoord failover, the old coordinator can close its broadcaster
while it still serves RPCs. A collection Flush can then fail before
registration or while waiting for ACKs. In the latter case, the next
coordinator can already be recovering the original task.

- Report broadcaster shutdown separately from caller cancellation and
deadlines. Return a retryable status when shutdown prevents local
broadcast acquisition, before any task has been submitted.
- Use the collection ID and Proxy task ID to let a retried ManualFlush
join the original broadcast while it is retained. Sample `TimeOfSeal`
before broadcasting on each RPC, including retries.
- Keep requests without a MsgID independent. Only translate shutdown
into a retryable response for those requests when registration was
rejected.

The existing RPC retry budget still applies. FlushAll and resource group
operations gain no new retries after submission. Channel checkpoints and
CreateSnapshot behavior are unchanged. The linked issue describes the
same shutdown window for CreateSnapshot and should remain open.

## Verification

- V

**File**: `internal/datacoord/manual_flush_test.go` (modified, +118/-3)
```diff
@@ -3,9 +3,11 @@ package datacoord
 import (
 	"context"
 	"testing"
+	"testing/synctest"
 	"time"
 
 	"github.com/bytedance/mockey"
+	"github.com/cockroachdb/errors"
 	"github.com/stretchr/testify/require"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
@@ -14,6 +16,7 @@ import (
 	"github.com/milvus-io/milvus/internal/datacoord/ddl"
 	"github.com/milvus-io/milvus/internal/datacoord/meta"
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/broadcaster"
+	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
 	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/message"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/types"
@@ -53,7 +56,6 @@ func TestManualFlushSyncCompletion(t *testing.T) {
 			defer patchCP.UnPatch()
 			reached := make(chan message.BroadcastMutableMessage, 1)
 			ack := make(chan struct{})
-			broadcastErr := merr.WrapErrServiceUnavailable("broadcast failed")
 			patchBroadcast := mockey.Mock((*embeddedBroadcastAPI).Broadcast).To(func(_ *embeddedBroadcastAPI, ctx context.Context, msg message.BroadcastMutableMessage) (*types.BroadcastAppendResult, error) {
 				reached <- msg
 				select {
@@ -62,7 +64,7 @@ func TestManualFlushSyncCompletion(t *testing.T) {
 					return nil, ctx.Err()
 				}
 				if fail {
-					return nil, broadcastErr
+					return nil, status.NewOnShutdownError("broadcaster is closing")
 				}
 				// Broadcast results do not carry RawAppend Extra payloads.
 				return &types.BroadcastAppendResult{AppendResults: map[string]*types.AppendResult{"v1": {TimeTick: 10}, "v2": {TimeTick: 20}}}, nil
@@ -83,7 +85,7 @@ func TestManualFlushSyncCompletion(t *testing.T) {
 			defer patchSegments.UnPatch()
 			done := make(chan *datapb.FlushResponse, 1)
 			go func() {
-				resp, err := server.Flush(ctx, &datapb.FlushRequest{CollectionID: coll.ID})
+				resp, err := server.Flush(ctx, &datapb.FlushRequest{CollectionID: coll.ID, Base: &commonpb.MsgBase{MsgID: 42}})
 				if err != nil {
 					t.Error(err)
 				}
@@ -96,6 +98,7 @@ func TestManualFlushSyncCompletion(t *testing.T) {
 				t.Fatal(ctx.Err())
 			}
 			require.Equal(t, message.MessageTypeManualFlush, msg.MessageType())
+			require.Equal(t, message.NewCollectionScopedIdempotencyKey(coll.ID, "42"), message.IdempotencyKeyOf(msg))
 			require.True(t, msg.IsUnreplicable())
 			require.Equal(t, message.BroadcastAckModeSyncUp, msg.BroadcastHeader().AckMode)
 			require.ElementsMatch(t, coll.VChannelNames, msg.BroadcastHeader().VChannels)
@@ -115,6 +118,7 @@ func TestManualFlushSyncCompletion(t *testing.T) {
 			}
 			if fail {
 				require.ErrorIs(t, merr.Error(resp.GetStatus()), merr.ErrServiceUnavailable)
+				require.True(t, resp.GetStatus().GetRetriable())
 				return
 			}
 			require.NoError(t, merr.Error(resp.GetStatus()))
@@ -129,6 +133,117 @@ func TestManualFlushSyncCompletion(t *testing.T) {
 	}
 }
 
+func TestManualFlushRetryUsesCurrentRPCTime(t *testing.T) {
+	m := meta.NewEmptyTestMeta()
+	m.AddCollection(&meta.CollectionInfo{ID: 100, VChannelNames: []string{"v1"}})
+	m.Segments.SetSegment(1, meta.NewSegmentInfo(&datapb.SegmentInfo{
+		ID: 1, CollectionID: 100, InsertChannel: "v1", State: commonpb.SegmentState_Flushed, Level: datapb.SegmentLevel_L1,
+	}))
+	server := &Server{handler: meta.NewMockHandlerWithMeta(m), meta: m}
+	server.stateCode.Store(commonpb.StateCode_Healthy)
+	bc := meta.NewMockBroadcastAPIImpl()
+	patch := mockey.Mock((*ddl.Callbacks).StartLocalFlushBroadcast).Return(bc, nil).Build()
+	defer patch.UnPatch()
+
+	synctest.Test(t, func(t *testing.T) {
+		req := &datapb.FlushRequest{CollectionID: 100, Base: &commonpb.MsgBase{MsgID: 42}}
+		first, err := server.Flush(t.Context(), req)
+		require.NoError(t, merr.CheckRPCCall(first, err))
+		require.Equal(t, time.Now().Unix(), first.GetTimeOfSeal())
+
+		// The first reply was lost. The retry joins the original broadcast.
+		original := bc.CapturedMsg
+		bc.BroadcastResult.Duplicated = original
+
+		m.Segments.SetSegment(2, meta.NewSegmentInfo(&datapb.SegmentInfo{
+			ID: 2, CollectionID: 100, InsertChannel: "v1", State: commonpb.SegmentState_Growing, NumOfRows: 1000,
+		}))
+		time.Sleep(time.Minute)
+		retried, err := server.Flush(t.Context(), req)
+		require.NoError(t, merr.CheckRPCCall(retried, err))
+		require.Equal(t, message.IdempotencyKeyOf(original), message.IdempotencyKeyOf(bc.CapturedMsg))
+		// TimeOfSeal describes this RPC even though the new writes are still growing.
+		require.Equal(t, time.Now().Unix(), retried.GetTimeOfSeal())
+		require.Equal(t, []int64{1}, retried.GetFlushSegmentIDs())
+
+		// A separate Flush covers the new writes.
+		bc.BroadcastResult.Duplicated = nil
+		m.Segments.SetSegment(2, meta.NewSegmentInfo(&datapb.SegmentInfo{
+			ID: 2, CollectionID: 100, InsertChannel: "v1", State: commonpb.SegmentState_Flushed, Level: datapb.SegmentLevel_L1, NumOfRows: 1000,
+		}))
+		next, err := server.Flush(t.Context(), &datapb.FlushRequest{CollectionI
```

**File**: `internal/datacoord/services.go` (modified, +17/-4)
```diff
@@ -53,6 +53,7 @@ import (
 	"github.com/milvus-io/milvus/internal/util/importutilv2"
 	"github.com/milvus-io/milvus/internal/util/importutilv2/importid"
 	"github.com/milvus-io/milvus/internal/util/segmentutil"
+	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
 	"github.com/milvus-io/milvus/pkg/v3/common"
 	"github.com/milvus-io/milvus/pkg/v3/metrics"
 	"github.com/milvus-io/milvus/pkg/v3/mlog"
@@ -106,7 +107,7 @@ func (s *Server) Flush(ctx context.Context, req *datapb.FlushRequest) (*datapb.F
 	}
 	defer bc.Close()
 
-	flushResult, err := s.flushCollection(ctx, req.GetCollectionID(), bc)
+	flushResult, err := s.flushCollection(ctx, req, bc)
 	if err != nil {
 		return &datapb.FlushResponse{Status: merr.Status(err)}, nil
 	}
@@ -124,18 +125,30 @@ func (s *Server) Flush(ctx context.Context, req *datapb.FlushRequest) (*datapb.F
 }
 
 // broadcastManualFlush waits for L1 and L0 completion on every collection VChannel.
-func (s *Server) broadcastManualFlush(ctx context.Context, bc broadcaster.BroadcastAPI, coll *meta.CollectionInfo) error {
+func (s *Server) broadcastManualFlush(ctx context.Context, bc broadcaster.BroadcastAPI, coll *meta.CollectionInfo, msgID int64) error {
+	// Proxy assigns one ID per Flush task. Direct calls without an ID must
+	// remain independent even when they target the same collection.
+	var key message.IdempotencyKey
+	if msgID != 0 {
+		key = message.NewCollectionScopedIdempotencyKey(coll.ID, strconv.FormatInt(msgID, 10))
+	}
 	msg := message.NewManualFlushMessageBuilderV2().
 		WithUnreplicable().
+		WithIdempotencyKey(key).
 		WithHeader(&message.ManualFlushMessageHeader{CollectionId: coll.ID}).
 		WithBody(&message.ManualFlushMessageBody{}).
 		WithBroadcast(coll.VChannelNames, message.OptBuildBroadcastAckSyncUp()).
 		MustBuildBroadcast()
 	_, err := bc.Broadcast(ctx, msg)
+	// Without a key, retry only if the broadcaster never registered the task.
+	if err != nil && status.AsStreamingError(err).IsOnShutdown() && (key != "" || broadcaster.IsBroadcastTaskNotCreated(err)) {
+		return merr.WrapErrServiceUnavailableErr(err, "manual flush interrupted by broadcaster shutdown")
+	}
 	return err
 }
 
-func (s *Server) flushCollection(ctx context.Context, collectionID UniqueID, bc broadcaster.BroadcastAPI) (*datapb.FlushResult, error) {
+func (s *Server) flushCollection(ctx context.Context, req *datapb.FlushRequest, bc broadcaster.BroadcastAPI) (*datapb.FlushResult, error) {
+	collectionID := req.GetCollectionID()
 	channelCPs := make(map[string]*msgpb.MsgPosition, 0)
 	coll, err := s.handler.GetCollection(ctx, collectionID)
 	if err != nil {
@@ -156,7 +169,7 @@ func (s *Server) flushCollection(ctx context.Context, collectionID UniqueID, bc
 	// AckSyncUp proves completion directly. The response therefore carries no
 	// flush timestamp: zero tells GetFlushState that no independently reported
 	// channel checkpoint needs to be checked.
-	if err := s.broadcastManualFlush(ctx, bc, coll); err != nil {
+	if err := s.broadcastManualFlush(ctx, bc, coll, req.GetBase().GetMsgID()); err != nil {
 		return nil, err
 	}
 
```

**File**: `internal/distributed/mixcoord/client/client_test.go` (modified, +49/-0)
```diff
@@ -19,27 +19,32 @@ package grpcmixcoordclient
 import (
 	"context"
 	"math/rand"
+	"net"
 	"os"
+	"sync/atomic"
 	"testing"
 	"time"
 
 	"github.com/bytedance/mockey"
 	"github.com/cockroachdb/errors"
 	"github.com/stretchr/testify/assert"
 	mock1 "github.com/stretchr/testify/mock"
+	"github.com/stretchr/testify/require"
 	"google.golang.org/grpc"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
 	"github.com/milvus-io/milvus-proto/go-api/v3/milvuspb"
 	"github.com/milvus-io/milvus/internal/mocks"
 	"github.com/milvus-io/milvus/internal/util/grpcclient"
 	"github.com/milvus-io/milvus/internal/util/mock"
+	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
 	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/indexpb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/internalpb"
 	"github.com/milvus-io/milvus/pkg/v3/proto/rootcoordpb"
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
 )
 
 var mockErr = errors.New("mock grpc err")
@@ -645,6 +650,50 @@ func Test_NewClient(t *testing.T) {
 	assert.NoError(t, err)
 }
 
+type flushRetryServer struct {
+	datapb.UnimplementedDataCoordServer
+	t     *testing.T
+	calls atomic.Int32
+}
+
+func (s *flushRetryServer) Flush(_ context.Context, req *datapb.FlushRequest) (*datapb.FlushResponse, error) {
+	assert.EqualValues(s.t, 100, req.GetCollectionID())
+	assert.EqualValues(s.t, 42, req.GetBase().GetMsgID())
+	if s.calls.Add(1) == 1 {
+		shutdown := status.NewOnShutdownError("broadcaster is closing")
+		return &datapb.FlushResponse{Status: merr.Status(merr.WrapErrServiceUnavailableErr(shutdown, "manual flush interrupted by broadcaster shutdown"))}, nil
+	}
+	return &datapb.FlushResponse{Status: merr.Success(), TimeOfSeal: 123}, nil
+}
+
+func TestFlushRetryKeepsRequestIdentity(t *testing.T) {
+	paramtable.Init()
+	listener, err := net.Listen("tcp", "127.0.0.1:0")
+	require.NoError(t, err)
+	server := grpc.NewServer()
+	dc := &flushRetryServer{t: t}
+	datapb.RegisterDataCoordServer(server, dc)
+	go server.Serve(listener)
+	defer server.Stop()
+
+	// Exercise the real ReCall loop with local discovery and no etcd session.
+	base := grpcclient.NewClientBase[MixCoordClient](&Params.RootCoordGrpcClientCfg, "milvus.proto.rootcoord.RootCoord")
+	client := &Client{grpcClient: base, ctx: t.Context()}
+	defer client.Close()
+	base.SetRole(typeutil.MixCoordRole)
+	base.SetGetAddrFunc(func() (string, error) { return listener.Addr().String(), nil })
+	base.SetNewGrpcClientFunc(client.newGrpcClient)
+	base.MaxAttempts = 2
+	base.InitialBackoff = 0.001
+
+	ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
+	defer cancel()
+	resp, err := client.Flush(ctx, &datapb.FlushRequest{CollectionID: 100, Base: &commonpb.MsgBase{MsgID: 42}})
+	require.NoError(t, merr.CheckRPCCall(resp, err))
+	require.EqualValues(t, 2, dc.calls.Load())
+	require.EqualValues(t, 123, resp.GetTimeOfSeal())
+}
+
 func Test_Flush(t *testing.T) {
 	paramtable.Init()
 
```

**File**: `internal/streamingcoord/server/broadcaster/ack_callback_queue_test.go` (modified, +2/-2)
```diff
@@ -66,7 +66,7 @@ func TestAckQueueUnboundedEnqueuePreservesConflictingCallbackOrder(t *testing.T)
 	ctx, cancel := context.WithTimeout(t.Context(), 10*time.Second)
 	defer cancel()
 	for _, task := range tasks {
-		_, err := task.BlockUntilDone(ctx)
+		_, err := task.BlockUntilDone(ctx, nil)
 		require.NoError(t, err)
 	}
 	for i := 1; i <= count; i++ {
@@ -85,7 +85,7 @@ func TestAckQueueUnboundedEnqueuePreservesConflictingCallbackOrder(t *testing.T)
 	case <-ctx.Done():
 		t.Fatal("enqueue wakeup was lost")
 	}
-	_, err := next.BlockUntilDone(ctx)
+	_, err := next.BlockUntilDone(ctx, nil)
 	require.NoError(t, err)
 }
 
```

**File**: `internal/streamingcoord/server/broadcaster/broadcast/singleton.go` (modified, +7/-1)
```diff
@@ -5,6 +5,7 @@ import (
 
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/balancer/balance"
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/broadcaster"
+	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/message"
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/syncutil"
@@ -52,7 +53,12 @@ func StartUnreplicableBroadcastWithResourceKeys(ctx context.Context, resourceKey
 	if err != nil {
 		return nil, err
 	}
-	return broadcaster.WithUnreplicableResourceKeys(ctx, resourceKeys...)
+	api, err := broadcaster.WithUnreplicableResourceKeys(ctx, resourceKeys...)
+	// No task has been submitted yet, so even callers without an idempotency key can retry.
+	if err != nil && status.AsStreamingError(err).IsOnShutdown() {
+		return nil, merr.WrapErrServiceUnavailableErr(err, "failed to start local broadcast")
+	}
+	return api, err
 }
 
 // StartBroadcastWithSecondaryClusterResourceKey starts a broadcast with exclusive cluster resource key
```

**File**: `internal/streamingcoord/server/broadcaster/broadcast/singleton_test.go` (modified, +27/-0)
```diff
@@ -14,8 +14,10 @@ import (
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/balancer"
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/balancer/balance"
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/broadcaster"
+	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/message"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/types"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
 )
 
@@ -42,6 +44,31 @@ func TestBroadcastCanceledBeforeBalancerRegistration(t *testing.T) {
 	assert.Nil(t, api)
 }
 
+func TestStartUnreplicableBroadcastWithResourceKeys(t *testing.T) {
+	paramtable.Init()
+	snmanager.ResetDoNothingStreamingNodeManager(t)
+	ResetBroadcaster()
+	bc := mock_broadcaster.NewMockBroadcaster(t)
+	bc.EXPECT().Close().Return()
+	Register(bc)
+	t.Cleanup(ResetBroadcaster)
+
+	key := message.NewExclusiveClusterResourceKey()
+	shutdown := status.NewOnShutdownError("broadcaster is closing")
+	bc.EXPECT().WithUnreplicableResourceKeys(mock.Anything, key).Return(nil, shutdown).Once()
+	api, err := StartUnreplicableBroadcastWithResourceKeys(t.Context(), key)
+	assert.Nil(t, api)
+	assert.ErrorIs(t, err, merr.ErrServiceUnavailable)
+	assert.ErrorIs(t, err, shutdown)
+	assert.True(t, merr.Status(err).GetRetriable())
+
+	bc.EXPECT().WithUnreplicableResourceKeys(mock.Anything, key).Return(nil, context.Canceled).Once()
+	api, err = StartUnreplicableBroadcastWithResourceKeys(t.Context(), key)
+	assert.Nil(t, api)
+	assert.ErrorIs(t, err, context.Canceled)
+	assert.False(t, merr.Status(err).GetRetriable())
+}
+
 func TestStartBroadcastWithSecondaryClusterResourceKey(t *testing.T) {
 	t.Run("success", func(t *testing.T) {
 		paramtable.Init()
```

**File**: `internal/streamingcoord/server/broadcaster/broadcast_deadlock_test.go` (modified, +5/-1)
```diff
@@ -15,6 +15,7 @@ import (
 	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
 	catalog "github.com/milvus-io/milvus/internal/metastore/kv/streamingcoord"
 	"github.com/milvus-io/milvus/internal/streamingcoord/server/resource"
+	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
 	"github.com/milvus-io/milvus/pkg/v3/mlog"
 	"github.com/milvus-io/milvus/pkg/v3/proto/streamingpb"
 	"github.com/milvus-io/milvus/pkg/v3/streaming/util/message"
@@ -416,5 +417,8 @@ func TestCloseCancelsBroadcastWaitingForDuplicateOwner(t *testing.T) {
 	case <-time.After(5 * time.Second):
 		t.Fatal("Close waited for a broadcast whose wait was not canceled")
 	}
-	require.ErrorIs(t, <-broadcastDone, context.Canceled)
+	err := <-broadcastDone
+	require.Error(t, err)
+	require.True(t, status.AsStreamingError(err).IsOnShutdown())
+	require.False(t, IsBroadcastTaskNotCreated(err))
 }
```

**File**: `internal/streamingcoord/server/broadcaster/broadcast_manager.go` (modified, +15/-4)
```diff
@@ -236,6 +236,11 @@ func (bm *broadcastTaskManager) WithResourceKeys(ctx context.Context, resourceKe
 // WithUnreplicableResourceKeys acquires the resource keys for a broadcast that stays in this cluster.
 // The message never leaves this cluster, so the replicate role is not checked.
 func (bm *broadcastTaskManager) WithUnreplicableResourceKeys(ctx context.Context, resourceKeys ...message.ResourceKey) (BroadcastAPI, error) {
+	// A Flush retry can reach the old coordinator while gRPC is draining.
+	// Its previous task may still hold the collection lock until recovery.
+	if bm.ctx.Err() != nil {
+		return nil, broadcastShutdownError(ctx)
+	}
 	return bm.withResourceKeys(ctx, func(ctx context.Context) error { return ctx.Err() }, true, resourceKeys...)
 }
 
@@ -370,11 +375,9 @@ func (bm *broadcastTaskManager) broadcast(
 ) (*types.BroadcastAppendResult, error) {
 	if !bm.lifetime.Add(typeutil.LifetimeStateWorking) {
 		guards.Unlock()
-		return nil, errors.Mark(status.NewOnShutdownError("broadcaster is closing"), ErrBroadcastTaskNotCreated)
+		return nil, errors.Mark(broadcastShutdownError(ctx), ErrBroadcastTaskNotCreated)
 	}
 	defer bm.lifetime.Done()
-	ctx, cancel := contextutil.MergeContext(ctx, bm.ctx)
-	defer cancel()
 
 	// Validation is now done before calling broadcast (in DataCoord for import operations)
 	// CheckCallback mechanism has been removed as part of the import refactoring
@@ -398,7 +401,7 @@ func (bm *broadcastTaskManager) broadcast(
 		// bounded by the request context, which answers with the caller's own timeout
 		// instead of an ID that nothing backs. An owner already tombstoned returns
 		// immediately.
-		result, err := task.BlockUntilDone(ctx)
+		result, err := task.BlockUntilDone(ctx, bm.ctx.Done())
 		if err != nil {
 			return nil, err
 		}
@@ -410,6 +413,14 @@ func (bm *broadcastTaskManager) broadcast(
 	return bm.broadcastScheduler.AddTask(ctx, newPendingBroadcastTask(task))
 }
 
+// Prefer the caller's cancellation or deadline if it races with shutdown.
+func broadcastShutdownError(ctx context.Context) error {
+	if err := ctx.Err(); err != nil {
+		return err
+	}
+	return status.NewOnShutdownError("broadcaster is closing")
+}
+
 // LegacyAck is the legacy ack function for the broadcast task.
 // It will not be used after upgrading to 2.6.1, only used for compatibility.
 func (bm *broadcastTaskManager) LegacyAck(ctx context.Context, broadcastID uint64, vchannel string) error {
```

---

### Incident Patch 2: `3796851b` (2026-12-23)
**Commit Message**: fix: enforce the segment row cap on import v3 by counted rows (#56532)

issue: #56531

Fixes #56531

### Problem

With `dataCoord.segment.maxRows` set, an Import V3 segment could hold
several times `maxRows` rows:

- Segment planning packs whole fragments and never splits one, and a
fragment is cut at `dataCoord.import.fragmentSizeInMB` (128 MiB by
default). For narrow rows one fragment holds millions of rows. With
`maxRows` 400,000, 2.4 M rows of 12 bytes became one fragment and one
segment of 2,400,000 rows.
- The cap was applied as a byte target, `maxRows ×` the average row size
of the job. A partition whose rows are narrower than the average holds
more rows in those bytes.
- A reshard run cut a fragment on bytes only.

### Change

The cap is enforced on counted rows in both steps of Import V3. No row
size is estimated, and the row cap does not change any byte target.

- **Fragments (DataNode).** `ReshardTaskPlan` gets a new field
`fragment_max_rows`, set to `maxRows / 2` (0 without a cap). The
DataNode indexes every routed row into the current fragment of its
bucket and starts a new fragment once the current one holds that many
rows (`bucket.indexRow`). The byte target of a fra

**File**: `docs/design-docs/design_docs/20261007-collection-without-vector-field.md` (modified, +68/-18)
```diff
@@ -548,7 +548,7 @@ step as follows, with no proto change:
 | Single segment compaction (delete ratio, expiry, storage version upgrade) | does not select segments by size; the writer splits the output | the plan carries `max_segment_rows`; the number of pre-allocated output segment IDs is computed from the size as charged above |
 | Schema version bump compaction | writes one output segment for one input segment | unchanged: it does not split, on bytes or on rows |
 | Clustering compaction | the row budget of a bucket = `expectedSize` ÷ measured bytes per row of the inputs; the writer of a bucket cuts on bytes only | the bucket budget is bounded by `maxRows`, and the writer of each bucket, the null bucket included, also cuts at `maxRows` rows, so one key with more rows than the budget does not become one segment above the cap. The cap reaches the DataNode in the compaction parameters, because `max_segment_rows` of a clustering plan is the bucket budget |
-| Import | allocates segments of `expectedSize` bytes per (channel, partition) | the byte target is `min(expectedSize, maxRows × measured bytes per row of this import)`, where the measured value is the total bytes ÷ total rows of the pre-scan |
+| Import | allocates segments of `expectedSize` bytes per (channel, partition) | the byte target is `min(expectedSize, maxRows × measured bytes per row of this import)`, where the measured value is the total bytes ÷ total rows of the pre-scan. Import V3 does not convert the cap to bytes: it counts rows. A fragment is cut at `maxRows / 2` rows as well as at its byte target, and a segment is closed when the next fragment would take it past `maxRows` rows as well as past `expectedSize` bytes |
 
 Why the seal row limit does not take the seal proportion: the proportion
 (0.12 by default) keeps a growing segment, which is held in memory, well
@@ -586,23 +586,61 @@ The steps differ in precision:
 |---|---|
 | Growing segment seal | the StreamingNode counts the rows of every insert message and seals after `maxRows × jitter` (3.6–4.0 M rows by default). It is a soft limit: the insert message that crosses it is still written to the segment, so a segment can exceed it by the rows of one message |
 | Compaction output | exact. The writer counts rows itself and splits the record batch that crosses the limit, so an output holds at most `maxRows` rows |
-| Import | `maxRows` plus at most one read batch. The **number** of segments is allocated as `total rows / maxRows`. The DataNode writes each read batch (`dataNode.import.readBufferSizeInMB`, 16 MB by default) into one segment without splitting it, and picks the segment that was assigned the least data so far (#55320), so the segments fill evenly and one exceeds `maxRows` by at most the rows of one batch: 16 MB ÷ bytes per row, about 1.4 M rows for the narrowest rows (12 B) and fewer for wider rows |
+| Import, legacy path | `maxRows` plus at most one read batch. The **number** of segments is allocated as `total rows / maxRows`, and the DataNode writes each read batch (`dataNode.import.readBufferSizeInMB`, 16 MB by default) into one segment without splitting it, picking the segment that was assigned the least data so far (#55320), so the segments fill evenly. A segment exceeds `maxRows` by at most the rows of one batch: 16 MB ÷ bytes per row, about 1.4 M rows for the narrowest rows (12 B) and fewer for wider rows |
+| Import V3 (the path a cluster uses once every node supports it, `dataCoord.import.enableImportV3=auto`) | exact. The DataNode counts the rows of every fragment and the DataCoord packs fragments by their recorded row counts, so a segment holds at most `maxRows` rows |
 
 Measured (Appendix B.6, local x86 standalone): 10 M rows inserted in batches
 were sealed directly into three segments of 3.75 M, 3.65 M and 2.60 M rows
 (the last is the remainder at flush), with no merge, and a manual compaction
 left the row counts unchanged.
 
-Import, measured with automatic compaction off (Section 6.3): with the
-default `maxRows`, 12 M and 20 M rows of 12 B gave segments of 4.20 M rows
-and a remainder, 1.05 × `maxRows`. The excess matters only when `maxRows` is
-smaller than one read batch: with `maxRows` 400 k, 6 M rows of 12 B gave
-segments of 1.40 M rows, one batch each, while rows of 268 B gave segments
-of 420 k rows. A segment above `maxRows` is full to the planners and stays
-as it is until a compaction rewrites it for another reason, which cuts it at
-`maxRows`. Splitting a read batch at write time is a follow-up (Section 8).
-
-Import uses the measured bytes per row instead of a count because it has to
+Import on the legacy path, measured with automatic compaction off (Section
+6.3): with the default `maxRows`, 12 M and 20 M rows of 12 B gave segments of
+4.20 M rows and a remainder, 1.05 × `maxRows`. The excess matters only when
+`maxRows` is smaller than one read batch: with `maxRows` 400 k, 6 M rows of
+12 B gave segments of 1.40 M rows, one batch each, while ro
```

**File**: `internal/datacoord/bulkimport/checker_v3_test.go` (modified, +7/-7)
```diff
@@ -480,11 +480,11 @@ func TestBuildImportV3SegmentPlansPacksDefaultFragmentTarget(t *testing.T) {
 		}
 		return fragments
 	}
-	plans := buildImportV3SegmentPlans(newFragments(8), []string{"v0"}, 1024*mib)
+	plans := buildImportV3SegmentPlans(newFragments(8), []string{"v0"}, 1024*mib, 0)
 	require.Len(t, plans, 1)
 	require.Len(t, plans[0].fragments, 8)
 
-	plans = buildImportV3SegmentPlans(newFragments(9), []string{"v0"}, 1024*mib)
+	plans = buildImportV3SegmentPlans(newFragments(9), []string{"v0"}, 1024*mib, 0)
 	require.Len(t, plans, 2)
 	require.Len(t, plans[0].fragments, 8)
 	require.Len(t, plans[1].fragments, 1)
@@ -493,7 +493,7 @@ func TestBuildImportV3SegmentPlansPacksDefaultFragmentTarget(t *testing.T) {
 		{sourceID: 1, channelIndex: 0, partitionID: 10, seq: 0, path: "big", rows: 1, bytes: 2 * 1024 * mib},
 		{sourceID: 1, channelIndex: 0, partitionID: 10, seq: 1, path: "small", rows: 1, bytes: 128 * mib},
 	}
-	plans = buildImportV3SegmentPlans(oversized, []string{"v0"}, 1024*mib)
+	plans = buildImportV3SegmentPlans(oversized, []string{"v0"}, 1024*mib, 0)
 	require.Len(t, plans, 2)
 	require.Equal(t, "big", plans[0].fragments[0].GetPath())
 	require.Equal(t, 2*1024*mib, plans[0].fragments[0].GetLogicalBytes())
@@ -507,7 +507,7 @@ func TestMissingImportTaskV3Specs(t *testing.T) {
 		{sourceID: 1, channelIndex: 0, partitionID: 10, seq: 3, path: "f3", rows: 100, bytes: 4},
 	}
 	existing := []*importv3pb.FragmentRef{{Path: "f1", Rows: 1}}
-	missing, err := missingImportTaskV3Specs(fragments, existing, []string{"v0"}, 10)
+	missing, err := missingImportTaskV3Specs(fragments, existing, []string{"v0"}, 10, 0)
 	require.NoError(t, err)
 	require.Len(t, missing, 1)
 	require.Equal(t, []string{"f2", "f3"}, []string{missing[0].fragments[0].GetPath(), missing[0].fragments[1].GetPath()})
@@ -516,14 +516,14 @@ func TestMissingImportTaskV3Specs(t *testing.T) {
 	// A ready ref counts even if the row count differs: the match is by path,
 	// so the mismatch is reported (as an integrity error naming both counts)
 	// rather than silently covering the fragment.
-	_, err = missingImportTaskV3Specs(fragments, []*importv3pb.FragmentRef{{Path: "f1", Rows: 999}}, []string{"v0"}, 10)
+	_, err = missingImportTaskV3Specs(fragments, []*importv3pb.FragmentRef{{Path: "f1", Rows: 999}}, []string{"v0"}, 10, 0)
 	require.ErrorContains(t, err, "row count 999 does not match the manifest row count 1")
 
 	// A ref whose path is no longer in the planning input, and two refs for one
 	// path, are integrity errors.
-	_, err = missingImportTaskV3Specs(fragments, []*importv3pb.FragmentRef{{Path: "gone", Rows: 1}}, []string{"v0"}, 10)
+	_, err = missingImportTaskV3Specs(fragments, []*importv3pb.FragmentRef{{Path: "gone", Rows: 1}}, []string{"v0"}, 10, 0)
 	require.ErrorContains(t, err, "outside current planning input")
-	_, err = missingImportTaskV3Specs(fragments, []*importv3pb.FragmentRef{{Path: "f1", Rows: 1}, {Path: "f1", Rows: 1}}, []string{"v0"}, 10)
+	_, err = missingImportTaskV3Specs(fragments, []*importv3pb.FragmentRef{{Path: "f1", Rows: 1}, {Path: "f1", Rows: 1}}, []string{"v0"}, 10, 0)
 	require.ErrorContains(t, err, "duplicate fragment")
 }
 
```

**File**: `internal/datacoord/bulkimport/util.go` (modified, +8/-2)
```diff
@@ -231,8 +231,14 @@ func CapSegmentMaxSizeByRows(job ImportJob, segmentMaxSize int64, totalBytes int
 	if maxRows <= 0 || totalBytes <= 0 || totalRows <= 0 {
 		return segmentMaxSize
 	}
-	rowSize := float64(totalBytes) / float64(totalRows)
-	return max(min(segmentMaxSize, int64(float64(maxRows)*rowSize)), 1)
+	// The product is compared as a float64 and converted only when it is below
+	// segmentMaxSize: a float64 outside the int64 range does not convert to a
+	// defined value, and a huge maxRows would otherwise turn the target into 1.
+	capped := float64(maxRows) * (float64(totalBytes) / float64(totalRows))
+	if capped >= float64(segmentMaxSize) {
+		return max(segmentMaxSize, 1)
+	}
+	return max(int64(capped), 1)
 }
 
 func importStorageVersion(isL0Import bool) int64 {
```

**File**: `internal/datacoord/bulkimport/util_test.go` (modified, +13/-0)
```diff
@@ -19,6 +19,7 @@ package bulkimport
 import (
 	"context"
 	"fmt"
+	"math"
 	"math/rand"
 	"os"
 	"path"
@@ -2394,4 +2395,16 @@ func TestImportUtil_CapSegmentMaxSizeByRows(t *testing.T) {
 	// maxRows 0 disables the cap
 	require.NoError(t, params.Save(params.DataCoordCfg.SegmentMaxRows.Key, "0"))
 	require.Equal(t, gb, CapSegmentMaxSizeByRows(newJob(nil, age), gb, 44_000_000*12, 44_000_000))
+	// maxRows x row size past the int64 range keeps the byte target: the
+	// product is not converted to an integer.
+	for _, huge := range []string{"9223372036854775807", "9223372036854775", "4611686018427387904"} {
+		require.NoError(t, params.Save(params.DataCoordCfg.SegmentMaxRows.Key, huge))
+		require.Equal(t, gb, CapSegmentMaxSizeByRows(newJob(nil, age), gb, 44_000_000*12, 44_000_000), "maxRows=%s", huge)
+		require.Equal(t, gb, CapSegmentMaxSizeByRows(newJob(nil, age), gb, 1_000_000*2048, 1_000_000), "maxRows=%s", huge)
+		require.Equal(t, int64(math.MaxInt64), CapSegmentMaxSizeByRows(newJob(nil, age), math.MaxInt64, 1_000_000*2048, 1_000_000), "maxRows=%s", huge)
+	}
+	// a tiny cap and a byte target that is not positive still yield a positive target
+	require.NoError(t, params.Save(params.DataCoordCfg.SegmentMaxRows.Key, "1"))
+	require.Equal(t, int64(1), CapSegmentMaxSizeByRows(newJob(nil, age), gb, 10, 100))
+	require.Equal(t, int64(1), CapSegmentMaxSizeByRows(newJob(nil, age), 0, 44_000_000*12, 44_000_000))
 }
```

**File**: `internal/datacoord/bulkimport/v3_plan.go` (modified, +18/-0)
```diff
@@ -26,6 +26,7 @@ import (
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/commonpb"
 	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
+	"github.com/milvus-io/milvus/internal/datacoord/compaction/policy"
 	"github.com/milvus-io/milvus/internal/storage"
 	"github.com/milvus-io/milvus/internal/storagecommon"
 	"github.com/milvus-io/milvus/internal/storagev2/packed"
@@ -143,6 +144,7 @@ func reshardPlan(job ImportJob, p *datapb.ReshardTask, cfg importV3Config) (*imp
 		Files:            append([]*internalpb.ImportFile(nil), files...),
 		Options:          append([]*commonpb.KeyValuePair(nil), job.GetOptions()...),
 		FragmentSize:     fragmentSize,
+		FragmentMaxRows:  importV3FragmentMaxRows(),
 	}, nil
 }
 
@@ -201,6 +203,22 @@ func importFragmentSizeBytes(cfg importV3Config) (int64, error) {
 	return cfg.fragmentSizeInMB * 1024 * 1024, nil
 }
 
+// importV3FragmentMaxRows is the row limit of one fragment of a reshard run:
+// half the row cap of a segment (dataCoord.segment.maxRows), 0 without a cap.
+//
+// Segment planning packs whole fragments and never splits one, so a fragment
+// has to hold fewer rows than a segment may. The DataNode counts the rows of a
+// bucket and starts a new fragment at this limit; half the cap lets planning
+// pack two fragments into one segment. The limit is independent of the byte
+// target (FragmentSize): a fragment is closed by whichever is reached first.
+func importV3FragmentMaxRows() int64 {
+	maxRows := policy.GetSegmentMaxRows()
+	if maxRows <= 0 {
+		return 0
+	}
+	return max(maxRows/2, 1)
+}
+
 // bm25OutputFieldCount returns the number of BM25 function output columns in
 // the schema. Import V3 reserves one log ID per BM25 output column plus the
 // row's own ID; the DataNode writer derives those columns from the schema it
```

**File**: `internal/datacoord/bulkimport/v3_plan_rowcap_test.go` (added, +138/-0)
```diff
@@ -0,0 +1,138 @@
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
+package bulkimport
+
+import (
+	"fmt"
+	"math"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
+	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
+	"github.com/milvus-io/milvus/pkg/v3/proto/internalpb"
+	"github.com/milvus-io/milvus/pkg/v3/util/paramtable"
+)
+
+func setSegmentMaxRows(t *testing.T, value string) {
+	paramtable.Init()
+	key := paramtable.Get().DataCoordCfg.SegmentMaxRows.Key
+	paramtable.Get().Save(key, value)
+	t.Cleanup(func() { paramtable.Get().Reset(key) })
+}
+
+func rowCapTestJob() *Job {
+	schema := &schemapb.CollectionSchema{Fields: []*schemapb.FieldSchema{
+		{FieldID: 100, DataType: schemapb.DataType_Int64, IsPrimaryKey: true},
+	}}
+	return &Job{ImportJob: &datapb.ImportJob{
+		JobID: 1, CollectionID: 2, Schema: schema, Vchannels: []string{"v0"}, PartitionIDs: []int64{3},
+		Files: []*internalpb.ImportFile{{Id: 1, Paths: []string{"a.parquet"}}},
+	}}
+}
+
+// A fragment is never split by segment planning, so under the row cap a
+// fragment is limited to half the cap in rows. The byte target of a fragment
+// is the configured one with or without a cap.
+func TestImportV3FragmentMaxRows(t *testing.T) {
+	paramtable.Init()
+	job := rowCapTestJob()
+	cfg := getImportV3Config()
+	configured, err := importFragmentSizeBytes(cfg)
+	require.NoError(t, err)
+	task := &datapb.ReshardTask{JobId: 1, TaskId: 10, CollectionId: 2, FileIds: []int64{1}}
+
+	for _, c := range []struct {
+		maxRows string
+		want    int64
+	}{
+		{"0", 0},
+		{"-1", 0},
+		{"1", 1},
+		{"3", 1},
+		{"400000", 200_000},
+		{"9223372036854775807", math.MaxInt64 / 2},
+	} {
+		setSegmentMaxRows(t, c.maxRows)
+		require.Equal(t, c.want, importV3FragmentMaxRows(), "maxRows=%s", c.maxRows)
+		plan, err := reshardPlan(job, task, cfg)
+		require.NoError(t, err)
+		require.Equal(t, c.want, plan.GetFragmentMaxRows(), "maxRows=%s", c.maxRows)
+		require.Equal(t, configured, plan.GetFragmentSize(), "maxRows=%s: the row cap does not change the byte target", c.maxRows)
+	}
+}
+
+// Segment planning closes a plan on the counted rows of its fragments, so a
+// plan stays within maxRows whatever the row sizes are. A byte target derived
+// from the job's average row size does not: a partition of rows narrower than
+// the average packs more than maxRows rows into those bytes.
+func TestImportV3SegmentPlansPackByRows(t *testing.T) {
+	const maxRows = int64(400_000)
+	// Partition 3 holds 2.4 M rows of 20 bytes, partition 4 holds 2.4 M rows
+	// of 180 bytes: the job average is 100 bytes. Fragments hold 200,000 rows.
+	var fragments []importV3PlanningFragment
+	var totalBytes, totalRows int64
+	for _, part := range []struct{ id, rowSize int64 }{{3, 20}, {4, 180}} {
+		for seq := int64(0); seq < 12; seq++ {
+			f := importV3PlanningFragment{
+				sourceID: 1, partitionID: part.id, seq: seq, path: fmt.Sprintf("p%d-f%d", part.id, seq),
+				rows: 200_000, bytes: 200_000 * part.rowSize,
+			}
+			fragments = append(fragments, f)
+			totalBytes += f.bytes
+			totalRows += f.rows
+		}
+	}
+	rowsByPartition := func(plans []importTaskV3Spec) map[int64][]int64 {
+		out := make(map[int64][]int64)
+		for _, p := range plans {
+			out[p.partitionID] = append(out[p.partitionID], p.rows)
+		}
+		return out
+	}
+	const segmentSize = int64(1024 * 1024 * 1024)
+
+	plans := buildImportV3SegmentPlans(fragments, []string{"v0"}, segmentSize, maxRows)
+	got := rowsByPartition(plans)
+	full := []int64{400_000, 400_000, 400_000, 400_000, 400_000, 400_000}
+	require.Equal(t, full, got[3])
+	require.Equal(t, full, got[4])
+
+	// The same fragments packed on bytes alone, with the byte target of
+	// maxRows rows of the average size: the narrow partition exceeds the cap
+	// five times over and the wide one fills segments to half of it.
+	setSegmentMaxRows(t, "400000")
+	estimated := CapSegmentMaxSizeByRows(rowCapTestJob(), segmentSize, totalBytes, totalRows)
+	require.Equal(t, maxRows*100, estimated)
+	got = rowsByPartition(buildImportV3SegmentPlans(fragments, []string{"v0"}, estimated, 0))
+	require.Equal(t, []int64{2_000_000, 400_000}, got[3])
+	require.Equal(t, int64(200_000), got[4][
```

**File**: `internal/datacoord/bulkimport/v3_planning.go` (modified, +20/-9)
```diff
@@ -29,6 +29,7 @@ import (
 
 	"github.com/samber/lo"
 
+	"github.com/milvus-io/milvus/internal/datacoord/compaction/policy"
 	"github.com/milvus-io/milvus/internal/datacoord/meta"
 	"github.com/milvus-io/milvus/internal/util/importutilv2"
 	"github.com/milvus-io/milvus/pkg/v3/mlog"
@@ -117,10 +118,10 @@ func planImportV3(jc *importV3JobContext) error {
 	}
 	totalFragmentBytes := lo.SumBy(fragments, func(f importV3PlanningFragment) int64 { return f.bytes })
 	totalRows := lo.SumBy(fragments, func(f importV3PlanningFragment) int64 { return f.rows })
-	// For a row capped collection the byte target shrinks to about maxRows
-	// rows of this job's measured row size. Both are functions of the same
-	// fragments, so a retry of the planning computes the same target.
-	target = CapSegmentMaxSizeByRows(job, target, totalFragmentBytes, totalRows)
+	// For a row capped collection a segment plan is also closed on the rows of
+	// its fragments, which the reshard manifests record: no row size is
+	// estimated here.
+	maxRows := policy.GetSegmentMaxRows()
 	// Empty input job (zero total rows): shortcut to Uncommitted/Completed
 	// exactly like the legacy import path does for empty preimports. The
 	// Reshard-stage latency was already recorded by the resharding handler; only
@@ -138,7 +139,7 @@ func planImportV3(jc *importV3JobContext) error {
 		}
 		return nil
 	}
-	segmentPlans := buildImportV3SegmentPlans(fragments, job.GetVchannels(), target)
+	segmentPlans := buildImportV3SegmentPlans(fragments, job.GetVchannels(), target, maxRows)
 	ws, err := writerSpec(segmentSchema, cfg)
 	if err != nil {
 		return err
@@ -160,14 +161,15 @@ func planImportV3(jc *importV3JobContext) error {
 		mlog.Int64("rows", totalRows),
 		mlog.Int64("logicalBytes", totalFragmentBytes),
 		mlog.Int64("segmentTargetBytes", target),
+		mlog.Int64("segmentMaxRows", maxRows),
 		mlog.Int64("requestedDiskSize", requestedDiskSize),
 	)
 
 	var missing []importTaskV3Spec
 	if len(existingFragments) == 0 {
 		missing = taskSpecs
 	} else {
-		missing, err = missingImportTaskV3Specs(fragments, existingFragments, job.GetVchannels(), target)
+		missing, err = missingImportTaskV3Specs(fragments, existingFragments, job.GetVchannels(), target, maxRows)
 		if err != nil {
 			return err
 		}
@@ -289,13 +291,21 @@ type importTaskV3Spec struct {
 // task specs. Each fragment carries its absolute partition id, so no job-wide
 // partition array is consulted. Both the target and f.bytes are normalized
 // decoded logical bytes (see importV3PlanningFragment.bytes).
-func buildImportV3SegmentPlans(fragments []importV3PlanningFragment, vchannels []string, target int64) []importTaskV3Spec {
+//
+// maxRows is the row cap of a segment, 0 for none. A plan is closed when the
+// next fragment would take it past target bytes or past maxRows rows. f.rows
+// is the row count the reshard run wrote, so the row check is exact for any
+// mix of row sizes. A fragment is never split: one that alone exceeds either
+// limit becomes a plan of its own.
+func buildImportV3SegmentPlans(fragments []importV3PlanningFragment, vchannels []string, target int64, maxRows int64) []importTaskV3Spec {
 	specs := make([]importTaskV3Spec, 0)
 	var current *importTaskV3Spec
 	var currentBytes int64
 	for _, f := range fragments {
 		vchannel := vchannels[f.channelIndex]
-		if current == nil || current.channel != vchannel || current.partitionID != f.partitionID || (currentBytes > 0 && currentBytes+f.bytes > target) {
+		full := current != nil &&
+			((currentBytes > 0 && currentBytes+f.bytes > target) || (maxRows > 0 && current.rows > 0 && current.rows+f.rows > maxRows))
+		if current == nil || current.channel != vchannel || current.partitionID != f.partitionID || full {
 			specs = append(specs, importTaskV3Spec{segmentTargetBytes: target, channel: vchannel, partitionID: f.partitionID})
 			current = &specs[len(specs)-1]
 			currentBytes = 0
@@ -323,6 +333,7 @@ func missingImportTaskV3Specs(
 	existing []*importv3pb.FragmentRef,
 	vchannels []string,
 	target int64,
+	maxRows int64,
 ) ([]importTaskV3Spec, error) {
 	byPath := make(map[string]importV3PlanningFragment, len(fragments))
 	for _, f := range fragments {
@@ -356,5 +367,5 @@ func missingImportTaskV3Specs(
 	if len(missingFragments) == 0 {
 		return nil, nil
 	}
-	return buildImportV3SegmentPlans(missingFragments, vchannels, target), nil
+	return buildImportV3SegmentPlans(missingFragments, vchannels, target, maxRows), nil
 }
```

**File**: `internal/datanode/importv3/reshard_bucket.go` (modified, +8/-4)
```diff
@@ -36,9 +36,13 @@ type bucket struct {
 	fragments []fragmentSize
 }
 
-func (b *bucket) indexRow(width, target int64) {
+// indexRow adds one row of width bytes to the bucket's last fragment, or to a
+// new one when the row would take the last fragment past target bytes or past
+// maxRows rows. maxRows is 0 for no row limit. The rows are counted, so a
+// fragment holds at most maxRows rows whatever the row sizes are.
+func (b *bucket) indexRow(width, target, maxRows int64) {
 	n := len(b.fragments)
-	if n == 0 || width > target-b.fragments[n-1].bytes {
+	if n == 0 || width > target-b.fragments[n-1].bytes || (maxRows > 0 && b.fragments[n-1].rows >= maxRows) {
 		b.fragments = append(b.fragments, fragmentSize{})
 	}
 	last := &b.fragments[len(b.fragments)-1]
@@ -47,13 +51,13 @@ func (b *bucket) indexRow(width, target int64) {
 }
 
 func (b *bucket) append(w *fragmentWriter, src *importv2.RowBatch, rows []int) error {
-	target := w.spec.plan.GetFragmentSize()
+	target, maxRows := w.spec.plan.GetFragmentSize(), w.spec.plan.GetFragmentMaxRows()
 	for len(rows) > 0 {
 		if err := w.ctx.Err(); err != nil {
 			return err
 		}
 		selected, size := src.SelectWithSizes(rows, w.spill.Share-b.LogicalBytes, func(width int64) {
-			b.indexRow(width, target)
+			b.indexRow(width, target, maxRows)
 		})
 		if err := b.Append(&w.spill, size, func() (storage.Record, error) {
 			return src.Record(selected, false)
```

---

### Incident Patch 3: `3dde3d91` (2026-12-23)
**Commit Message**: fix: split a compaction batch on the segment size (#56800)

issue: #56588

Fixes #56588

### Cause

`MultiSegmentWriter` compared the bytes already written with the segment
size only before each batch and never split a batch on bytes, so an
output segment could exceed the size by one batch.

Since #56357 the batch that `mergeSortMultipleSegments` passes to
`storage.MergeSort` is the writer's buffer share, `2 * basis /
common.storage.writeBufferCoefficient`, where the basis of a mix
compaction is `min(input size, plan.MaxSize)`. With the default
coefficient of 4 a batch is half of that, so an output segment can
exceed the segment size by up to about half of it.

When the issue was reported the batch size was
`dataNode.segment.binlog.maxsize` (64 MiB by default), and the whole 50
MiB input was one batch: the writer had no segment yet, opened one and
wrote the batch into it, and no later write checked the size again.

The check between batches predates the row cap (#54604), which added the
split on rows only.

### Changes

- **Split a batch on the segment size.** `MultiSegmentWriter` now splits
the batch that crosses the segment size, in the loop that already splits
on the row cap. Th

**File**: `internal/datanode/compactor/clustering_compactor_storage_v3_test.go` (modified, +3/-1)
```diff
@@ -575,7 +575,9 @@ func (s *MixCompactionTaskStorageV3Suite) TestMergeSortRoutesReusedTextToActualO
 	plan.Schema, plan.SegmentBinlogs, plan.TotalRows, plan.MaxSize = schema, nil, 2, 1
 	s.task.sortByFieldIDs = []int64{Int64Field}
 	s.task.compactionParams = compaction.GenParams()
-	s.task.compactionParams.UseMergeSort, s.task.compactionParams.BinLogMaxSize = true, 1
+	// Both rows arrive in one merge batch, which the one-byte segment size
+	// splits between two outputs.
+	s.task.compactionParams.UseMergeSort, s.task.compactionParams.BinLogMaxSize = true, 64<<20
 	alloc := allocator.NewLocalAllocator(7777777, math.MaxInt64)
 	expected := make(map[int64]uint64)
 	for _, id := range []int64{1000, 9} {
```

**File**: `internal/datanode/compactor/mix_compactor_storage_v2_test.go` (modified, +37/-13)
```diff
@@ -369,11 +369,10 @@ func (s *MixCompactionTaskStorageV2Suite) testCompactSizesBloomFilterPerOutputSe
 	s.task.compactionParams.EnableDeferredBloomFilter = enabled
 	s.task.compactionParams.StorageVersion = version
 	s.task.compactionParams.UseLoonFFI = version == storage.StorageV3
-	// Each input fits in one record. A one-byte target forces rotation before
-	// the next record, producing differently sized output segments.
+	// The target is two fifths of the input, so the writer cuts the input into
+	// full output segments and a smaller last one.
 	rows := []int64{100, 200, 30}
 	const inputRows = 330
-	s.task.plan.MaxSize = 1
 	s.task.plan.SegmentBinlogs = nil
 	statsBlobs := make(map[string][]byte)
 	var statsMu sync.Mutex
@@ -406,6 +405,24 @@ func (s *MixCompactionTaskStorageV2Suite) testCompactSizesBloomFilterPerOutputSe
 		})
 	}
 
+	var inputSize int64
+	for _, seg := range s.task.plan.SegmentBinlogs {
+		for _, field := range seg.FieldBinlogs {
+			for _, binlog := range field.Binlogs {
+				inputSize += binlog.GetMemorySize()
+			}
+		}
+	}
+	s.Require().Positive(inputSize)
+	s.task.plan.MaxSize = inputSize * 2 / 5
+	// The primary keys in input order. Each output holds a consecutive run.
+	pks := make([]int64, 0, inputRows)
+	for i, n := range rows {
+		for pk := int64(1000 * (i + 1)); pk < int64(1000*(i+1))+n; pk++ {
+			pks = append(pks, pk)
+		}
+	}
+
 	if underestimate {
 		// Simulate stale size metadata predicting one output while actual writes rotate.
 		for _, seg := range s.task.plan.SegmentBinlogs {
@@ -420,9 +437,9 @@ func (s *MixCompactionTaskStorageV2Suite) testCompactSizesBloomFilterPerOutputSe
 
 	result, err := s.task.Compact()
 	s.Require().NoError(err)
-	s.Require().Len(result.GetSegments(), len(rows))
+	s.Require().Greater(len(result.GetSegments()), 1)
 	if version == storage.StorageV2 {
-		s.Require().Len(statsBlobs, len(rows))
+		s.Require().Len(statsBlobs, len(result.GetSegments()))
 	}
 	if underestimate {
 		s.Equal(int64(1), s.task.estimatedOutputSegmentCount)
@@ -431,26 +448,33 @@ func (s *MixCompactionTaskStorageV2Suite) testCompactSizesBloomFilterPerOutputSe
 	}
 	fp := paramtable.Get().CommonCfg.MaxBloomFalsePositive.GetAsFloat()
 	var totalRows int64
-	for i, segment := range result.GetSegments() {
-		s.Require().Equal(rows[i], segment.GetNumOfRows())
-		totalRows += segment.GetNumOfRows()
+	outputRows := make([]int64, 0, len(result.GetSegments()))
+	for _, segment := range result.GetSegments() {
+		n := segment.GetNumOfRows()
+		s.Require().Positive(n)
+		s.Require().LessOrEqual(totalRows+n, int64(inputRows))
+		outputPKs := pks[totalRows : totalRows+n]
+		totalRows += n
+		outputRows = append(outputRows, n)
 		stats := s.readOutputPkStats(segment, statsBlobs, version)
 		s.Equal(bloomfilter.BlockedBF, stats.BFType)
 		expectedRows := uint(inputRows)
 		if enabled {
-			expectedRows = uint(rows[i])
+			expectedRows = uint(n)
 			s.Less(stats.BF.Cap(), bloomfilter.NewBloomFilterWithType(inputRows, fp, bloomfilter.BlockBFName).Cap())
 		}
 		s.Equal(bloomfilter.NewBloomFilterWithType(expectedRows, fp, bloomfilter.BlockBFName).Cap(), stats.BF.Cap())
-		seed := int64(1000 * (i + 1))
-		s.Equal(seed, stats.MinPk.GetValue())
-		s.Equal(seed+rows[i]-1, stats.MaxPk.GetValue())
-		for pk := seed; pk < seed+rows[i]; pk++ {
+		s.Equal(outputPKs[0], stats.MinPk.GetValue())
+		s.Equal(outputPKs[len(outputPKs)-1], stats.MaxPk.GetValue())
+		for _, pk := range outputPKs {
 			var key [8]byte
 			common.Endian.PutUint64(key[:], uint64(pk))
 			s.True(stats.BF.Test(key[:]), "segment %d missing PK %d", segment.GetSegmentID(), pk)
 		}
 	}
+	// The outputs are differently sized, so a filter sized for one output
+	// does not fit the others by accident.
+	s.Greater(len(lo.Uniq(outputRows)), 1, "output rows %v", outputRows)
 	s.EqualValues(inputRows, totalRows)
 }
 
```

**File**: `internal/datanode/compactor/multi_segment_writer_test.go` (modified, +255/-0)
```diff
@@ -18,9 +18,12 @@ package compactor
 
 import (
 	"context"
+	"io"
+	"strings"
 	"testing"
 	"time"
 
+	"github.com/apache/arrow/go/v17/arrow/array"
 	"github.com/cockroachdb/errors"
 	"github.com/samber/lo"
 	"github.com/stretchr/testify/assert"
@@ -481,6 +484,258 @@ func (s *MultiSegmentWriterSuite) TestWriteRotatesOnMaxRows() {
 	})
 }
 
+// MergeSort hands the writer batches of up to BinLogMaxSize bytes, which can
+// be larger than a whole segment. The batch is split on the segment size, so
+// one batch does not become one oversized segment.
+func (s *MultiSegmentWriterSuite) TestWriteSplitsRecordOnSegmentSize() {
+	schema := s.genSimpleSchema()
+	const numRows = 1000
+	values := make([]*storage.Value, 0, numRows)
+	for i := 0; i < numRows; i++ {
+		values = append(values, s.genTestValue(int64(i)))
+	}
+	record, err := storage.ValueSerializer(values, schema)
+	s.Require().NoError(err)
+	defer record.Release()
+
+	newWriter := func(alloc *compactionAlloactor, segmentSize int64) *MultiSegmentWriter {
+		writer, err := NewMultiSegmentWriter(
+			context.Background(),
+			s.mockBinlogIO,
+			alloc,
+			segmentSize,
+			schema,
+			s.params,
+			numRows,
+			s.partitionID,
+			s.collectionID,
+			s.channel,
+			s.batchSize,
+			storage.WithStorageConfig(s.params.StorageConfig),
+		)
+		s.Require().NoError(err)
+		return writer
+	}
+	segmentRows := func(writer *MultiSegmentWriter) []int64 {
+		return lo.Map(writer.GetCompactionSegments(), func(seg *datapb.CompactionSegment, _ int) int64 {
+			return seg.GetNumOfRows()
+		})
+	}
+
+	// The size the writer counts for the whole record.
+	probe := newWriter(NewCompactionAllocator(s.mockAlloc, s.mockAlloc), 1024*1024*1024)
+	s.Require().NoError(probe.Write(record))
+	recordBytes := probe.GetWrittenUncompressed()
+	s.Require().NoError(probe.Close())
+	s.Require().Equal([]int64{numRows}, segmentRows(probe))
+	s.Require().Positive(recordBytes)
+	segmentSize := int64(recordBytes) * 300 / numRows
+
+	s.Run("a record larger than the segment size is split", func() {
+		writer := newWriter(NewCompactionAllocator(s.mockAlloc, s.mockAlloc), segmentSize)
+		ranges := make(map[int64]int64)
+		next := 0
+		s.Require().NoError(writer.write(record, func(segmentID int64, slice storage.Record, offset int) {
+			s.Equal(next, offset)
+			s.Positive(slice.Len())
+			next = offset + slice.Len()
+			ranges[segmentID] += int64(slice.Len())
+		}))
+		s.Equal(numRows, next)
+		s.Require().NoError(writer.Close())
+
+		segments := writer.GetCompactionSegments()
+		s.Require().Len(segments, 4)
+		var total int64
+		for i, seg := range segments {
+			total += seg.GetNumOfRows()
+			// Every reported range is in the segment that took the rows.
+			s.Equal(seg.GetNumOfRows(), ranges[seg.GetSegmentID()])
+			if i < len(segments)-1 {
+				s.InDelta(300, seg.GetNumOfRows(), 3)
+			}
+		}
+		s.EqualValues(numRows, total)
+	})
+	s.Run("several records fill a segment to its size", func() {
+		writer := newWriter(NewCompactionAllocator(s.mockAlloc, s.mockAlloc), segmentSize)
+		for start := 0; start < numRows; start += 250 {
+			part, err := storage.ValueSerializer(values[start:start+250], schema)
+			s.Require().NoError(err)
+			s.Require().NoError(writer.Write(part))
+			part.Release()
+		}
+		s.Require().NoError(writer.Close())
+		rows := segmentRows(writer)
+		s.Require().Len(rows, 4)
+		for _, n := range rows[:3] {
+			s.InDelta(300, n, 3)
+		}
+		s.EqualValues(numRows, lo.Sum(rows))
+	})
+	s.Run("the row cap and the segment size both cut", func() {
+		writer := newWriter(NewCompactionAllocator(s.mockAlloc, s.mockAlloc), segmentSize)
+		writer.SetSegmentMaxRows(200)
+		s.Require().NoError(writer.Write(record))
+		s.Require().NoError(writer.Close())
+		s.Equal([]int64{200, 200, 200, 200, 200}, segmentRows(writer))
+	})
+	s.Run("an exhausted segment ID budget keeps the rest in the last segment", func() {
+		segmentAlloc := &testCompactionAllocator{failAllocOneAt: 3}
+		writer := newWriter(NewCompactionAllocator(segmentAlloc, s.mockAlloc), segmentSize)
+		s.Require().NoError(writer.Write(record))
+		s.Require().NoError(writer.Close())
+		rows := segmentRows(writer)
+		s.Require().Len(rows, 2)
+		s.InDelta(300, rows[0], 3)
+		s.EqualValues(numRows, lo.Sum(rows))
+	})
+	s.Run("a record below the segment size is written whole", func() {
+		writer := newWriter(NewCompactionAllocator(s.mockAlloc, s.mockAlloc), int64(recordBytes)*2)
+		calls := 0
+		s.Require().NoError(writer.write(record, func(_ int64, slice storage.Record, offset int) {
+			calls++
+			s.Equal(0, offset)
+			s.Equal(numRows, slice.Len())
+		}))
+		s.Equal(1, calls)
+		s.Require().NoError(writer.Close())
+		s.Equal([]int64{numRows}, segmentRows(writer))
+	})
+}
+
+// oneRecordReader returns one record and then io.EOF.
+type oneRecordReader struct {
+	record storage.Record
+}
+
+func (r *oneRecordReader) Next() (storage.Record, error) {
+	if r.record == nil {
+		return nil, io.EOF
+	}
+	record := r.record
+	r.record = nil
+	return rec
```

**File**: `internal/datanode/compactor/segment_writer.go` (modified, +32/-4)
```diff
@@ -19,6 +19,7 @@ package compactor
 import (
 	"context"
 	"slices"
+	"sort"
 
 	"github.com/cockroachdb/errors"
 	"github.com/samber/lo"
@@ -361,10 +362,10 @@ func (w *MultiSegmentWriter) Write(r storage.Record) error {
 type onSegmentWrite func(segmentID int64, record storage.Record, offset int)
 
 func (w *MultiSegmentWriter) write(r storage.Record, onWritten onSegmentWrite) error {
-	// A record is a whole batch, which for narrow rows is hundreds of
-	// thousands of rows. Under a row cap the batch that crosses the cap is
-	// split, so that a segment ends at segmentMaxRows rows and not one batch
-	// later.
+	// A record is a whole batch: MergeSort accumulates up to BinLogMaxSize
+	// bytes, which for narrow rows is hundreds of thousands of rows. The batch
+	// that crosses the row cap or the segment size is split, so that a segment
+	// ends at its limit and not one batch later.
 	for start := 0; ; {
 		if w.textIndexes != nil {
 			if err := w.ctx.Err(); err != nil {
@@ -380,6 +381,7 @@ func (w *MultiSegmentWriter) write(r storage.Record, onWritten onSegmentWrite) e
 		if room := w.segmentMaxRows - w.currentRows; w.segmentMaxRows > 0 && room > 0 && int64(end-start) > room {
 			end = start + int(room)
 		}
+		end = w.cutAtSegmentSize(r, start, end)
 		if start == 0 && end == r.Len() {
 			if err := w.writeRecord(r, start, onWritten); err != nil {
 				return err
@@ -395,6 +397,32 @@ func (w *MultiSegmentWriter) write(r storage.Record, onWritten onSegmentWrite) e
 	}
 }
 
+// cutAtSegmentSize returns the end of the longest prefix of rows [start, end)
+// of r that the current segment takes: up to and including the row that
+// reaches segmentSize, or all of them when they stay below it. The row that
+// reaches the size stays in the segment, as it does on the WriteValue path,
+// where the size is checked before each row. So a segment exceeds the size by
+// less than its last row, whatever the distribution of the row sizes.
+func (w *MultiSegmentWriter) cutAtSegmentSize(r storage.Record, start, end int) int {
+	if w.segmentSize <= 0 || end-start <= 1 || w.allocator.isSegmentIDBudgetExhausted() {
+		return end
+	}
+	size, done := uint64(w.segmentSize), w.writer.GetWrittenUncompressed()
+	if done >= size {
+		return end
+	}
+	remaining := size - done
+	if storage.RecordRangeSize(w.schema, r, start, end) < remaining {
+		return end
+	}
+	// The size of a range does not decrease when the range grows. Find the
+	// smallest number of rows that reaches the remaining size.
+	rows := 1 + sort.Search(end-start-1, func(i int) bool {
+		return storage.RecordRangeSize(w.schema, r, start, start+i+1) >= remaining
+	})
+	return start + rows
+}
+
 // writeSlice writes rows [start, end) of r to the current segment.
 func (w *MultiSegmentWriter) writeSlice(r storage.Record, start, end int, onWritten onSegmentWrite) error {
 	rb := storage.NewRecordBuilder(w.schema)
```

**File**: `internal/storage/serde.go` (modified, +25/-0)
```diff
@@ -2132,6 +2132,31 @@ func calculateActualDataSize(a arrow.Array) uint64 {
 	return ActualSizeInBytes(data)
 }
 
+// RecordRangeSize returns the uncompressed size of rows [start, end) of r over
+// the fields of schema, counted the way the record writers count the bytes
+// they have written (GetWrittenUncompressed). Fields absent from r count as 0.
+// The rows are measured on slice views, no data is copied.
+func RecordRangeSize(schema *schemapb.CollectionSchema, r Record, start, end int) uint64 {
+	if start >= end {
+		return 0
+	}
+	var size uint64
+	for _, field := range typeutil.GetAllFieldSchemas(schema) {
+		col, ok := TryRecordColumn(r, field.GetFieldID())
+		if !ok || col == nil {
+			continue
+		}
+		if start == 0 && end == col.Len() {
+			size += calculateActualDataSize(col)
+			continue
+		}
+		slice := array.NewSlice(col, int64(start), int64(end))
+		size += calculateActualDataSize(slice)
+		slice.Release()
+	}
+	return size
+}
+
 // calculate preciese data size of sliced ArrayData
 func ActualSizeInBytes(data arrow.ArrayData) uint64 {
 	var size uint64
```

#### Recent Merged Pull Requests:
- **PR #57370** (2026-12-23): fix: [cp 3.0] authorize REST v2 searches before schema validation (@MrPresent-Han)
- **PR #57362** (closed): fix: align milvus-common to 555b0a689a for Knowhere 28844894 (@CLiqing)
- **PR #57338** (2026-12-23): fix: [cp 3.0] cancel availableCtx immediately after WAL close lifetime wait (@chyezh)
- **PR #57337** (2026-12-23): fix: cancel availableCtx immediately after WAL close lifetime wait (@chyezh)
- **PR #57336** (2026-12-23): fix: authorize REST v2 searches before schema validation (@MrPresent-Han)
- **PR #57324** (2026-12-22): test: stabilize the PKIndex checkpoint assertion after a fenced handover (@xiaofan-luan)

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

## X. retry collection Flush safely during MixCoord failover

**RULE**:
When implementing operations in `internal/datacoord/manual_flush_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `695720ac`: retry collection Flush safely during MixCoord failover. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/datacoord/manual_flush_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"testing/synctest"
	"github.com/cockroachdb/errors"
	"github.com/milvus-io/milvus/internal/util/streamingutil/status"
					return nil, status.NewOnShutdownError("broadcaster is closing")
				resp, err := server.Flush(ctx, &datapb.FlushRequest{CollectionID: coll.ID, Base: &commonpb.MsgBase{MsgID: 42}})
			require.Equal(t, message.NewCollectionScopedIdempotencyKey(coll.ID, "42"), message.IdempotencyKeyOf(msg))
				require.True(t, resp.GetStatus().GetRetriable())
func TestManualFlushRetryUsesCurrentRPCTime(t *testing.T) {
	m := meta.NewEmptyTestMeta()
	m.AddCollection(&meta.CollectionInfo{ID: 100, VChannelNames: []string{"v1"}})
	m.Segments.SetSegment(1, meta.NewSegmentInfo(&datapb.SegmentInfo{
		ID: 1, CollectionID: 100, InsertChannel: "v1", State: commonpb.SegmentState_Flushed, Level: datapb.SegmentLevel_L1,
	}))
	server := &Server{handler: meta.NewMockHandlerWithMeta(m), meta: m}
	server.stateCode.Store(commonpb.StateCode_Healthy)
	bc := meta.NewMockBroadcastAPIImpl()
	patch := mockey.Mock((*ddl.Callbacks).StartLocalFlushBroadcast).Return(bc, nil).Build()
	defer patch.UnPatch()

	synctest.Test(t, func(t *testing.T) {
		req := &datapb.FlushRequest{CollectionID: 100, Base: &commonpb
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			broadcastErr := merr.WrapErrServiceUnavailable("broadcast failed")
					return nil, broadcastErr
				resp, err := server.Flush(ctx, &datapb.FlushRequest{CollectionID: coll.ID})
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `695720ac` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
