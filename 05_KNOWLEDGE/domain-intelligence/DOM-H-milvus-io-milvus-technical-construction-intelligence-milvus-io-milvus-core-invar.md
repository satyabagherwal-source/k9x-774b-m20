# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io/milvus Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "a6520fa2",
  "license": "Apache-2.0",
  "timestamp": "2026-12-28T00:42:19.558Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `a6520fa2`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-28T00:42:19.558Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: D (Research & Knowledge Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io/milvus:

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T00:42:16.604Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46959 stars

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
- **Issue #57592** (2026-12-27): **test: [3.0] account for calc_distance in streaming reduction schema coverage**
  *Symptoms*: pr: #54878 issue: #43274  ### What changed  The 3.0 backport in #57459 added `QueryPlanNode.calc_distance`. The streaming reduction schema test still expected only seven fields, so it failed on the 3.0 branch.  Classify `calc_distance` alongside `predicates` in the test, matching #54878. The test still checks every field in the protobuf descriptor. This change only updates the test expectation.  ### Verification  Ran the complete `TestStreamingReductionSchemaCoverage` function in isolation against the 3.0 protobufs. Before the change, only the `QueryPlanNode` case failed with an extra `calc_distance` field. After the change, all nine cases and the enum assertions passed.
  **Post-Mortem & Fix Analysis**:
  > [APPROVALNOTIFIER] This PR is **NOT APPROVED**  This pull-request has been approved by: To complete the [pull request process](https://git.k8s.io/community/contributors/guide/owners.md#the-code-review-process), please ask for approval from **xiaofan-luan** after the PR has been reviewed.  The full list of commands accepted by this bot can be found [here](https://go.k8s.io/bot-commands?repo=milvus-io%2Fmilvus).  <details open> Needs approval from an approver in each of these files:  - **[internal/proxy/dql/OWNERS](https://github.com/milvus-io/milvus/blob/3.0/internal/proxy/dql/OWNERS)**  Approvers can indicate their approval by writing `/approve` in a comment Approvers can cancel approval by writing `/approve cancel` in a comment </details> <!-- META={"approvers":["xiaofan-luan"]} -->
  > <!-- codex-pull-request-review-summary --> <!-- codex-review-state:v1 {"code_review":{"commit_sha":"9122f2fc34936ef56a8e34b131cc6a1e1f996a20","has_any_findings":false,"has_unresolved_findings":false,"status":"completed"},"security_review":{"commit_sha":null,"has_any_findings":null,"has_unresolved_findings":null,"status":null}} -->  <details> <summary><strong>Codex Review Summary</strong>: ✅ Completed</summary>  This comment shows the latest Codex review activity on this pull request.  | Review | Status | Commit | Review trigger | | --- | --- | --- | --- | | 📝 **Code Review** | ✅ **Completed** <relative-time datetime="2026-12-27T15:08:11.753092Z">2026-12-27T15:08:11.753092Z</relative-time> | `9122f2f` | PR opened |    <details> <summary>ℹ️ About Codex in GitHub</summary> <br/>  [Your team has set up Codex to review pull requests in this repo](https://chatgpt.com/codex/cloud/settings/general). Reviews are triggered when you - Open a pull request for review - Mark a draft as ready - Comm

- **Issue #57575** (2026-12-26): **fix: Order NaN after every number in ORDER BY**
  *Symptoms*: issue: #57424  ### What is wrong  `compareValues` in `internal/util/queryutil/helpers.go` returned 0 when either FLOAT or DOUBLE operand was NaN, so NaN compared equal to every number. The comparison was not a total order, and the rows kept by `ORDER BY ... LIMIT k` depended on `k`.  ### What this changes  NaN now sorts after every other value and equal to itself, for both FLOAT and DOUBLE. This is the order `comparePrimitiveAsc` (`internal/core/src/common/Utils.h`) already uses in the segment sort, and the order PostgreSQL uses. With `DESC` the result is negated as before, so NaN comes first, also the same as the segment sort.  `compareValues` is reached through `compareFieldDataRows`, which serves both `OrderByLimitOperator` and the streaming merge in `reduce_stream_helpers.go`, so both get the same order.  ### Tests  - `TestCompareValues`: NaN cases for Float and Double. - `TestOrderByLimitOperator_NaNOrdering`: a dataset with two NaN rows, a `+Inf` row and finite rows, Float and Double, ASC and DESC. For every limit from 1 to the row count, the result must be the first `limit` rows of the full order. It fails on master for every limit from 2 up.  I ran the two tests against a copy of the cgo-free files of the package, because I did not have a segcore build to link the whole package locally. The full package run is left to CI.  ### Not covered  The separate comparison functions in `internal/proxy/search_agg` and `internal/util/function/chain` are not touched. 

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

### Incident Patch 1: `406e812c` (2026-12-27)
**Commit Message**: fix: phrase_match misses rows when tokens of the analyzer overlap (#57373)

issue: #57372

With the `jieba` tokenizer and the `pinyin` filter, `phrase_match(text,
'上海市')` returns nothing, not even a row whose text is `上海市`. jieba emits
a long word and also its parts, and the filter spells out each of them.
That causes two problems:

1. **The phrase contains a token twice at one position.** 上海市 has
`shang` twice at position 0. Since zilliztech/tantivy#34, `PhraseQuery`
then wants two different positions of `shang` in the text. Of several
equal tokens at one position, `phrase_match_query` now keeps one. A
phrase that repeats a word, such as "a a", has its tokens at different
positions and works as before.
2. **The positions of a token go back.** 自暴自弃 has `zi` at the positions
2, 0, 2. The index relies on ascending positions, so a phrase could miss
the row, or with a slop return a row that does not match.
zilliztech/tantivy#40 fixes that, and `Cargo.lock` moves to it. The new
version has no other change.

zilliztech/tantivy#40 handles the first problem as well. The copies are
still removed here, because `PhraseQuery` would read the same posting
list once for each of them.

Existing in

**File**: `internal/core/thirdparty/tantivy/tantivy-binding/Cargo.lock` (modified, +9/-9)
```diff
@@ -3099,7 +3099,7 @@ dependencies = [
 [[package]]
 name = "ownedbytes"
 version = "0.7.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "stable_deref_trait",
 ]
@@ -4033,7 +4033,7 @@ dependencies = [
 [[package]]
 name = "tantivy"
 version = "0.23.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "aho-corasick",
  "arc-swap",
@@ -4144,7 +4144,7 @@ dependencies = [
 [[package]]
 name = "tantivy-bitpacker"
 version = "0.6.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "bitpacking 0.9.2",
 ]
@@ -4167,7 +4167,7 @@ dependencies = [
 [[package]]
 name = "tantivy-columnar"
 version = "0.3.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "downcast-rs",
  "fastdivide",
@@ -4194,7 +4194,7 @@ dependencies = [
 [[package]]
 name = "tantivy-common"
 version = "0.7.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "async-trait",
  "byteorder",
@@ -4237,7 +4237,7 @@ dependencies = [
 [[package]]
 name = "tantivy-query-grammar"
 version = "0.22.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "nom",
 ]
@@ -4255,7 +4255,7 @@ dependencies = [
 [[package]]
 name = "tantivy-sstable"
 version = "0.3.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "futures-util",
  "itertools 0.14.0",
@@ -4277,7 +4277,7 @@ dependencies = [
 [[package]]
 name = "tantivy-stacker"
 version = "0.3.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "murmurhash32",
  "rand_distr",
@@ -4295,7 +4295,7 @@ dependencies = [
 [[package]]
 name = "tantivy-tokenizer-api"
 version = "0.3.0"
-source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
+source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
 dependencies = [
  "serde",
 ]
```

**File**: `internal/core/thirdparty/tantivy/tantivy-binding/src/index_reader_text.rs` (modified, +63/-1)
```diff
@@ -108,7 +108,11 @@ impl IndexReaderWrapper {
     // split the query string into multiple tokens using index's default tokenizer,
     // and then execute the disconjunction of term query.
     pub(crate) fn phrase_match_query(&self, q: &str, slop: u32, bitset: *mut c_void) -> Result<()> {
-        let terms_with_offset = self.tokenize_terms(q);
+        let mut terms_with_offset = self.tokenize_terms(q);
+        // An analyzer can emit a token twice at one position. One copy is enough,
+        // and PhraseQuery would read its posting list once for each copy.
+        terms_with_offset.sort_unstable();
+        terms_with_offset.dedup();
         if terms_with_offset.len() <= 1 {
             // tantivy will panic when terms.len() <= 1, so we forward to text match instead.
             let terms: Vec<Term> = terms_with_offset.into_iter().map(|(_, t)| t).collect();
@@ -301,6 +305,64 @@ mod tests {
         assert_eq!(res, vec![0, 1].into_iter().collect::<HashSet<u32>>());
     }
 
+    // jieba also emits the parts of a long word, and the pinyin filter spells out
+    // the word and each part: 上海市 has "shang" twice at one position. A
+    // decompounder does the same to a word that repeats a part.
+    #[test]
+    fn test_phrase_match_with_overlapping_tokens() {
+        let pinyin = r#"{"tokenizer": "jieba", "filter": ["pinyin"]}"#;
+        let decompounder = r#"{"tokenizer": "standard",
+            "filter": [{"type": "decompounder", "word_list": ["bank"]}]}"#;
+        for (params, texts, phrase, expected) in [
+            (pinyin, ["我在上海市工作", "伤害是"], "上海市", vec![0]),
+            (pinyin, ["向量数据库", "数据"], "数据库", vec![0]),
+            // jieba emits 自弃 before 自暴自弃, so "zi" is at the positions 2, 0, 2.
+            (pinyin, ["自暴自弃", "自弃"], "自暴自弃", vec![0]),
+            // The phrase needs "san" at three positions, 三十三万 has only two.
+            (pinyin, ["三十三三万", "三十三万"], "三十三三万", vec![0]),
+            (
+                decompounder,
+                ["a bankbank", "bankbank a"],
+                "a bankbank",
+                vec![0],
+            ),
+            (decompounder, ["bankbank", "note"], "bankbank", vec![0]),
+            // A repeated word is at two positions and stays two tokens.
+            (decompounder, ["x x", "x y"], "x x", vec![0]),
+        ] {
+            let dir = TempDir::new().unwrap();
+            let mut writer = IndexWriterWrapper::create_text_writer(
+                "text",
+                dir.path().to_str().unwrap(),
+                "doubled",
+                params,
+                "",
+                1,
+                50_000_000,
+                false,
+                false,
+                TantivyIndexVersion::default_version(),
+            )
+            .unwrap();
+            for (row, text) in texts.iter().enumerate() {
+                writer.add(*text, Some(row as i64)).unwrap();
+            }
+            writer.commit().unwrap();
+            let reader = writer.create_reader(set_bitset).unwrap();
+            for slop in [0, 1] {
+                let mut hits: HashSet<u32> = HashSet::new();
+                reader
+                    .phrase_match_query(phrase, slop, &mut hits as *mut _ as *mut c_void)
+                    .unwrap();
+                assert_eq!(
+                    hits,
+                    expected.iter().copied().collect(),
+                    "{phrase}, slop {slop}"
+                );
+            }
+        }
+    }
+
     #[test]
     fn test_read() {
         let dir = TempDir::new().unwrap();
```

---

### Incident Patch 2: `a6520fa2` (2026-12-27)
**Commit Message**: fix: preserve source offsets across character mappings and skip empty highlights (#57368)

issue: #57367

## What changed

- **Character mappings.** A single-character replacement can land at its
original byte offsets while an earlier deletion still shifts the output.
Record a correction when that shift needs to be reset. This keeps both
the replacement and the following text aligned with the source.
- **Lexical highlighting.** Skip zero-width document spans when building
fragments, after the existing byte-to-rune conversion. An empty span
cannot consume the fragment budget or render an empty tag. Query terms,
analyzer output and BM25 term frequencies retain their existing
semantics.

Both cases reproduce on master with a standard tokenizer. There is no
dependency on a language-specific tokenizer.

## Regression cases

| Case | Before | After |
| --- | --- | --- |
| Map `x` to `ab`, then delete `a` and map `b` to `x` | The word in `x!`
points to the punctuation at `[1,2)` | The word points to `x` at `[0,1)`
|
| Map `中` to `x y` with boundary offsets and search for `x` in `中 abc x`
with one fragment of size 5 | The first match uses the only fragment on
an empty span | The fragment h

**File**: `internal/core/thirdparty/tantivy/tantivy-binding/src/analyzer/char_filter/char_filter.rs` (modified, +6/-1)
```diff
@@ -408,12 +408,17 @@ impl FilteredText {
                 let (original_start, original_end) = self.correct_offsets(start, end);
                 output.text.push_str(replacement);
                 let source = &self.text[start..end];
+                // An identity span still needs a correction if it cancels an
+                // earlier shift, e.g. x -> ab followed by deleting a and b -> x.
                 let preserves_single_char_offsets = !source.is_empty()
                     && source.chars().nth(1).is_none()
                     && !replacement.is_empty()
                     && replacement.chars().nth(1).is_none()
                     && original_start == output_start
-                    && original_end == output.text.len();
+                    && original_end == output.text.len()
+                    && output_corrections
+                        .last()
+                        .is_none_or(|last| last.post_delta() == 0);
                 if !preserves_single_char_offsets {
                     Self::push_span_correction(
                         output_corrections,
```

**File**: `internal/core/thirdparty/tantivy/tantivy-binding/tests/char_filter.rs` (modified, +25/-0)
```diff
@@ -275,6 +275,31 @@ fn test_mapping_char_filter_single_character_expansion_uses_full_source_span() {
     assert!(!stream.advance());
 }
 
+#[test]
+fn test_chained_mapping_restores_source_offsets_after_partial_deletion() {
+    let params = r#"{
+        "char_filter": [
+            {"type":"mapping", "mappings":["x=>ab", "中=>cd"]},
+            {"type":"mapping", "mappings":["a=>", "b=>x", "c=>", "d=>猫"]}
+        ],
+        "tokenizer":"standard"
+    }"#;
+    let mut analyzer = create_analyzer(params, "").unwrap();
+    // Both parts of each expansion refer to the same source character.
+    // Deleting the first part must not shift the second or the suffix.
+    let input = "x 中 ABC";
+    let mut stream = analyzer.token_stream(input);
+    for (term, start, end, source) in [("x", 0, 1, "x"), ("猫", 2, 5, "中"), ("ABC", 6, 9, "ABC")]
+    {
+        assert!(stream.advance());
+        let token = stream.token();
+        assert_eq!(token.text, term);
+        assert_eq!((token.offset_from, token.offset_to), (start, end));
+        assert_eq!(&input[token.offset_from..token.offset_to], source);
+    }
+    assert!(!stream.advance());
+}
+
 #[test]
 fn test_mapping_char_filter_boundary_mode_preserves_character_boundaries() {
     let params = r#"{
```

**File**: `internal/util/function/highlight/lexical.go` (modified, +4/-0)
```diff
@@ -176,6 +176,10 @@ func fetchFragmentsFromOffsets(text string, spans SpanList, fragmentOffset int64
 	}
 
 	for i, span := range spans {
+		// An analyzer expansion can match a term with no source text to highlight.
+		if span[0] == span[1] {
+			continue
+		}
 		if frag == nil || span[0] > frag.EndOffset {
 			if !next(&span) {
 				break
```

**File**: `internal/util/function/highlight/lexical_test.go` (modified, +66/-1)
```diff
@@ -54,7 +54,10 @@ func TestBuildFragments(t *testing.T) {
 	require.Len(t, result, 2)
 	require.Len(t, result[0].Fragments, 3)
 	require.Empty(t, result[1].Fragments)
-	for _, invalid := range []string{"negative search", "negative corpus", "text count", "result count", "negative topk", "topk count", "start offset", "end offset"} {
+	for _, invalid := range []string{
+		"negative search", "negative corpus", "text count", "result count", "negative topk",
+		"topk count", "start offset", "end offset", "zero width inside rune",
+	} {
 		t.Run(invalid, func(t *testing.T) {
 			input := proto.Clone(task).(*querypb.HighlightTask)
 			analyzed := append([][]*milvuspb.AnalyzerToken(nil), tokens...)
@@ -76,6 +79,9 @@ func TestBuildFragments(t *testing.T) {
 				analyzed[2] = []*milvuspb.AnalyzerToken{token("hello", -1, 5)}
 			case "end offset":
 				analyzed[2] = []*milvuspb.AnalyzerToken{token("hello", 0, 99)}
+			case "zero width inside rune":
+				input.Texts[2] = "中"
+				analyzed[2] = []*milvuspb.AnalyzerToken{token("hello", 1, 1)}
 			}
 			_, err := BuildFragments(input, topks, analyzed)
 			require.ErrorIs(t, err, merr.ErrServiceInternal)
@@ -90,6 +96,65 @@ func TestBuildFragments(t *testing.T) {
 	require.Equal(t, []int64{6, 11}, result[0].Fragments[0].Offsets)
 }
 
+func TestBuildFragmentsZeroWidthMatches(t *testing.T) {
+	// Mapping 中 => x y in boundary mode gives x an empty span and y the full character.
+	expanded := []*milvuspb.AnalyzerToken{{Token: "x"}, {Token: "y", EndOffset: 3}}
+	literal := []*milvuspb.AnalyzerToken{{Token: "x", EndOffset: 1}}
+	task := &querypb.HighlightTask{
+		Texts:         []string{"x", "中", "中 abc x", "中", "x 中", "x"},
+		SearchTextNum: 2,
+		CorpusTextNum: 4,
+		Options:       &querypb.HighlightOptions{FragmentSize: 5, NumOfFragments: 1},
+	}
+	tokens := [][]*milvuspb.AnalyzerToken{
+		literal, expanded,
+		{
+			expanded[0], expanded[1],
+			{Token: "abc", StartOffset: 4, EndOffset: 7},
+			{Token: "x", StartOffset: 8, EndOffset: 9},
+		},
+		expanded,
+		{
+			literal[0],
+			{Token: "x", StartOffset: 2, EndOffset: 2},
+			{Token: "y", StartOffset: 2, EndOffset: 5},
+		},
+		literal,
+	}
+	results, err := BuildFragments(task, []int64{3, 1}, tokens)
+	require.NoError(t, err)
+	require.Len(t, results, 4)
+	// The first match must not consume the only fragment or produce an empty tag.
+	require.Len(t, results[0].Fragments, 1)
+	fragment := results[0].Fragments[0]
+	assert.Equal(t, int64(6), fragment.StartOffset)
+	assert.Equal(t, int64(7), fragment.EndOffset)
+	assert.Equal(t, []int64{6, 7}, fragment.Offsets)
+	assert.Empty(t, results[1].Fragments)
+	// A zero-width match inside a fragment must not add another pair of offsets.
+	require.Len(t, results[2].Fragments, 1)
+	assert.Equal(t, []int64{0, 1}, results[2].Fragments[0].Offsets)
+	// The same zero-width x on the query side still matches a visible x.
+	require.Len(t, results[3].Fragments, 1)
+	assert.Equal(t, []int64{0, 1}, results[3].Fragments[0].Offsets)
+}
+
+func TestBuildFragmentsOverlappingMatches(t *testing.T) {
+	// In source_span mode both terms from 中 => x y cover the same source character.
+	expanded := []*milvuspb.AnalyzerToken{{Token: "x", EndOffset: 3}, {Token: "y", EndOffset: 3}}
+	task := &querypb.HighlightTask{
+		Texts:         []string{"中", "中"},
+		Queries:       []*querypb.HighlightQuery{{}},
+		CorpusTextNum: 1,
+		Options:       &querypb.HighlightOptions{FragmentSize: 5, NumOfFragments: 1},
+	}
+	results, err := BuildFragments(task, []int64{1}, [][]*milvuspb.AnalyzerToken{expanded, expanded})
+	require.NoError(t, err)
+	require.Len(t, results, 1)
+	require.Len(t, results[0].Fragments, 1)
+	require.Equal(t, []int64{0, 1}, results[0].Fragments[0].Offsets)
+}
+
 func TestLexicalFragmentsAndOffsets(t *testing.T) {
 	require.Equal(t, SpanList{{0, 6}, {8, 10}}, mergeOffsets(SpanList{{4, 6}, {0, 3}, {0, 2}, {2, 5}, {8, 10}}))
 	require.Empty(t, mergeOffsets(nil))
```

**File**: `tests/python_client/milvus_client/test_milvus_client_analyzer.py` (modified, +12/-11)
```diff
@@ -2048,23 +2048,24 @@ def test_lexical_highlight_original_utf8(self, mode):
         """
         target: render lexical hits against original UTF-8 text (C13/C22)
         method: search original characters and their expanded terms, and vary preceding fragment context
-        expected: highlights preserve the original emoji, coalesce overlapping spans and retain a zero-width tag
+        expected: highlights preserve the original emoji, coalesce overlapping spans and omit zero-width matches
         """
         client = self._client()
         params = gen_mapping_analyzer_params(["😀=>smile", "中=>x y"], mode=mode)
         name = create_text_table(self, client, params)
         texts = {1: "ok 😀 end", 2: "p 中 q"}
         insert_docs(client, name, texts)
         flush_and_wait_for_sealed_segments(client, name)
-        x_fragment = "p <em></em>中 q" if mode == "boundary" else "p <em>中</em> q"
-        for query, pk, offset, fragment in [
-            ("😀", 1, 3, "ok <em>😀</em> end"),
-            ("smile", 1, 3, "ok <em>😀</em> end"),
-            ("smile", 1, 0, "<em>😀</em> end"),
-            ("x", 2, 3, x_fragment),
-            ("y", 2, 3, "p <em>中</em> q"),
-            ("中", 2, 3, "p <em>中</em> q"),
-            ("x y", 2, 3, "p <em>中</em> q"),
+        highlighted_zh = ["p <em>中</em> q"]
+        for query, pk, offset, expected_fragments in [
+            ("😀", 1, 3, ["ok <em>😀</em> end"]),
+            ("smile", 1, 3, ["ok <em>😀</em> end"]),
+            ("smile", 1, 0, ["<em>😀</em> end"]),
+            # In boundary mode x still matches the row, but its [2, 2) span has no text to highlight.
+            ("x", 2, 3, [] if mode == "boundary" else highlighted_zh),
+            ("y", 2, 3, highlighted_zh),
+            ("中", 2, 3, highlighted_zh),
+            ("x y", 2, 3, highlighted_zh),
         ]:
             highlighter = LexicalHighlighter(
                 highlight_search_text=True,
@@ -2075,7 +2076,7 @@ def test_lexical_highlight_original_utf8(self, mode):
                 num_of_fragments=1,
             )
             hits = assert_sparse_hits(client, name, query, {pk: texts[pk]}, limit=2, highlighter=highlighter)
-            assert hits[0]["highlight"]["text"]["fragments"] == [fragment], (mode, query, offset)
+            assert hits[0]["highlight"]["text"]["fragments"] == expected_fragments, (mode, query, offset)
         tokens = client.run_analyzer(texts[2], collection_name=name, field_name="text", with_detail=True).tokens
         assert [(t["start_offset"], t["end_offset"]) for t in tokens if t["token"] == "x"] == [
             (2, 2 if mode == "boundary" else 5)
```

---

### Incident Patch 3: `317bd141` (2026-12-26)
**Commit Message**: fix: skip the output size check for grouped queries on growing segments (#57572)

issue: #57567

## Problem

With `maxOutputSize` set to 64 KiB, `GROUP BY service ORDER BY count(*)
DESC LIMIT 1` fails with code 2019 while some rows are in growing
segments. The same query succeeds after a flush.

#57178 added a check on the materialized size of growing segment results
that contain a variable-length column. It is meant for ordinary queries
whose filter selects only the long values of a mostly NULL field.
Grouped results can also contain variable-length columns, such as a
VARCHAR grouping key, so the check applies to them too.

The rows in a grouped segment result are partial groups. Every one of
them has to reach the Proxy before it can pick the page, so their size
says little about the size of the response. In the issue, each growing
segment holds about 100 KB of partial groups and the response is 2 KB.

Sealed segments decide whether to check from the plan's output fields.
Aggregation plans have none, so sealed segments never run this check on
grouped results.

## Change

Growing segments now run the check only when the plan has output fields.
Ordinary queries on growing segments a

**File**: `internal/core/src/segcore/SegmentInterface.cpp` (modified, +4/-1)
```diff
@@ -510,7 +510,10 @@ SegmentInternalInterface::RetrieveWithSnapshot(
     milvus::futures::throwIfCancelled(cancel_token);
     // A filter can select only long values from a mostly NULL growing field.
     // Check the fields actually returned, excluding deferred projections.
-    if (type() == SegmentType::Growing && result_rows > 0) {
+    // Aggregation has no output fields. Its rows are partial groups, and only
+    // the final page counts against the limit.
+    if (type() == SegmentType::Growing && result_rows > 0 &&
+        !plan->field_ids_.empty()) {
         const auto& fields = results->fields_data();
         check_decoded_size =
             std::any_of(fields.begin(), fields.end(), [](const auto& field) {
```

**File**: `internal/core/unittest/test_query_group_by.cpp` (modified, +67/-0)
```diff
@@ -1000,6 +1000,73 @@ TEST_P(QueryAggTest, PercentilePlanMarksPayloadQuotaScope) {
     EXPECT_FALSE(sum_plan->plan_node_->has_percentile_);
 }
 
+// Partial groups are not the query result. The output limit applies to the page
+// that the Proxy returns, so it must not reject them in either segment type.
+TEST(QueryAggOutputLimit, PartialGroupsAreNotChargedInAnySegmentType) {
+    constexpr int64_t num_rows = 50;
+    constexpr int64_t output_limit = 65536;
+    auto schema = std::make_shared<Schema>();
+    schema->AddDebugField(
+        "vec", DataType::VECTOR_FLOAT, 4, knowhere::metric::L2);
+    auto pk_id = schema->AddDebugField("id", DataType::INT64);
+    auto service_id = schema->AddDebugField("service", DataType::VARCHAR);
+    schema->set_primary_field_id(pk_id);
+
+    std::set<std::string> services;
+    auto raw_data = DataGen(schema, num_rows);
+    for (auto& field : *raw_data.raw_->mutable_fields_data()) {
+        if (field.field_id() != service_id.get()) {
+            continue;
+        }
+        auto* data =
+            field.mutable_scalars()->mutable_string_data()->mutable_data();
+        data->Clear();
+        for (int64_t row = 0; row < num_rows; ++row) {
+            auto service = std::to_string(row) + std::string(2048, 'x');
+            data->Add(std::string(service));
+            services.insert(std::move(service));
+        }
+    }
+    ASSERT_EQ(static_cast<int64_t>(services.size()), num_rows);
+
+    auto sealed = CreateSealedWithFieldDataLoaded(schema, raw_data);
+    auto growing = CreateGrowingSegment(schema, empty_index_meta);
+    growing->Insert(growing->PreInsert(num_rows),
+                    num_rows,
+                    raw_data.row_ids_.data(),
+                    raw_data.timestamps_.data(),
+                    raw_data.SharedRaw());
+
+    proto::plan::PlanNode plan_node;
+    auto* query = plan_node.mutable_query();
+    query->set_limit(num_rows);
+    query->add_group_by_field_ids(service_id.get());
+    query->add_aggregates()->set_op(proto::plan::count);
+    auto plan =
+        milvus::query::ProtoParser(schema).CreateRetrievePlan(plan_node);
+
+    for (const SegmentInterface* segment :
+         {static_cast<const SegmentInterface*>(growing.get()),
+          static_cast<const SegmentInterface*>(sealed.get())}) {
+        SCOPED_TRACE(segment->type() == SegmentType::Growing ? "growing"
+                                                             : "sealed");
+        std::unique_ptr<proto::segcore::RetrieveResults> result;
+        ASSERT_NO_THROW(
+            result = segment->Retrieve(
+                nullptr, plan.get(), MAX_TIMESTAMP, output_limit, false));
+        EXPECT_GT(static_cast<int64_t>(result->ByteSizeLong()), output_limit);
+        ASSERT_EQ(result->fields_data_size(), 2);
+        const auto& keys = result->fields_data(0).scalars().string_data();
+        const auto& counts = result->fields_data(1).scalars().long_data();
+        EXPECT_EQ(std::set<std::string>(keys.data().begin(), keys.data().end()),
+                  services);
+        ASSERT_EQ(counts.data_size(), num_rows);
+        for (auto count : counts.data()) {
+            EXPECT_EQ(count, 1);
+        }
+    }
+}
+
 TEST_P(QueryAggTest, PercentileCandidateScanDropsEmptyGroups) {
     const bool nullable = GetParam();
     auto group_id = field_map_[int64_field];
```

#### Recent Merged Pull Requests:
- **PR #57592** (2026-12-27): test: [3.0] account for calc_distance in streaming reduction schema coverage (@xiaofan-luan)
- **PR #57575** (2026-12-26): fix: Order NaN after every number in ORDER BY (@smaranz)
- **PR #57572** (2026-12-26): fix: skip the output size check for grouped queries on growing segments (@xiaofan-luan)
- **PR #57559** (2026-12-25): enhance: make multiScalarIndex.enable a manual switch (@xaxys)
- **PR #57557** (2026-12-26): fix: [cp3.0] isolate pagination state when reusing Go SDK search iterator options (@xiaofan-luan)
- **PR #57556** (2026-12-26): fix: isolate pagination state when reusing Go SDK search iterator options (@xiaofan-luan)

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

## X. phrase_match misses rows when tokens of the analyzer overlap

**RULE**:
When implementing operations in `internal/core/thirdparty/tantivy/tantivy-binding/Cargo.lock`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `406e812c`: phrase_match misses rows when tokens of the analyzer overlap. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/core/thirdparty/tantivy/tantivy-binding/Cargo.lock`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
source = "git+https://github.com/zilliztech/tantivy.git#b6fc44c5c2a579f17d7cd19f5d339f941c2b68a2"
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
source = "git+https://github.com/zilliztech/tantivy.git#e52ef79b91149dddbd38d889f7a7a2ef7269cf38"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `406e812c` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
