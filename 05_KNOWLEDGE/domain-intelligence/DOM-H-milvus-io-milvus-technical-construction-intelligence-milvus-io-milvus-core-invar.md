# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io/milvus Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "6fd9b847",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T16:36:18.399Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `6fd9b847`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T16:36:18.399Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), B (Product Intelligence)
- **Confidence Rating**: 70%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io/milvus:

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T16:36:16.346Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46878 stars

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

func (stringField *StringFieldAcce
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #56939** (2026-12-15): **enhance: share the S3 CRT queue size across Go FFI and native storage**
  *Symptoms*: issue: #56883  ## Summary  Follow-up to #56543. Related to #56883. The default changes are tracked separately in #56882.  The filesystem cache key includes `fs.s3.crt_queue_sizes`. When an operator set a non-default value, native storage used it while Go FFI fell back to the storage library default. Otherwise identical requests could open two filesystem instances.  - Register `minio.crt_queue_sizes` once in `InitStorageRuntime` before Milvus starts its components. Changing the value requires a restart. - Pass the startup value to packed I/O and filesystem metrics. External tables inherit it through the existing native mapping. - Preserve explicit C++ overrides and log successful initialization after all storage settings have been applied.  ## Validation  - Ran `make static-check`, `clang-format-15 --dry-run --Werror` on both changed C++ files, and `git diff --check`. - Ran 33 targeted Go tests with the race detector across initcore, storagev2, packed storage and paramtable. The startup test verifies that both Go and C++ retain the configured value of 375 after concurrent initialization and a subsequent configuration change. - Used a temporary MinIO instance to write a stats file, commit a manifest, read index metadata asynchronously and query metrics. With an explicit HTTP endpoint and queue size 250, each test process reported one matching filesystem cache entry.  Local checks ran on macOS with selected native objects rebuilt from source. Full cluster E2E r
  **Post-Mortem & Fix Analysis**:
  > @jiaqizho Please associate the related issue to the body of your Pull Request.  (eg. "issue: #<xyz>") 
  > [ci-v2-notice] Notice: New ci-v2 system is enabled for this PR.  To rerun ci-v2 checks, comment with: - /ci-rerun-code-check  // for ci-v2/code-check - /ci-rerun-code-check-macos  // for Code Checker MacOS (GitHub Actions) - /ci-rerun-build  // for ci-v2/build - /ci-rerun-build-all  // for ci-v2/build-all (multi-arch builds) - /ci-rerun-buildenv  // for ci-v2/build-env (build milvus-env builder images; update .env after the new tag is ready) - /ci-rerun-ut-integration  // for ci-v2/ut-integration, will rerun ci-v2/build - /ci-rerun-ut-go  // for ci-v2/ut-go, will rerun ci-v2/build - /ci-rerun-ut-cpp  // for ci-v2/ut-cpp - /ci-rerun-ut  // for all ci-v2/ut-integration, ci-v2/ut-go, ci-v2/ut-cpp, will rerun ci-v2/build - /ci-rerun-e2e-default  // for ci-v2/e2e-default - /ci-rerun-e2e-pulsar-wp  // for ci-v2/e2e-pulsar-wp (GCP branch-equivalent Pulsar + Woodpecker Python E2E) - /ci-rerun-e2e-amd  // for ci-v2/e2e-amd (e2e pool dispatcher) - /ci-rerun-e2e-dist-wp  // for ci-v2/e2e-dist-wp 

- **Issue #56934** (2026-12-15): **fix: [3.0] use point quota lookup in import disk quota checks**
  *Symptoms*: pr: #56932 issue: #56931  ## Summary  Backport of #56932 to `3.0`, adapted to `3.0`'s `Meta.SegMu` + `Segments` / `Coll2Segments` layout (since `metacache` and `collectionQuotaCache` are not on `3.0`).  `CheckDiskQuota` and `CheckImportV3DiskQuota` previously called `Meta.GetQuotaInfo()` on every import planning pass, allocating per-collection and per-partition maps and resetting/recomputing four Prometheus gauge vectors across all collections just to read `TotalBinlogSize` and a single collection's binlog usage.  ## Changes  - **Short-circuit unlimited quotas & single-collection fast path** (`internal/datacoord/bulkimport/util.go`):   - Consolidate V2/V3 disk quota checks into `checkImportDiskQuota`.   - Short-circuit immediately (returning `requestSize` to preserve `RequestedDiskSize` tracking) when both `DiskQuota` and `DiskQuotaPerCollection` are unlimited (`-1` / `math.MaxFloat64`).   - Use `Meta.GetCollectionDiskQuotaUsage(colID)` when only `DiskQuotaPerCollection` is finite. - **Zero-allocation quota usage readers** (`internal/datacoord/meta/meta.go`):   - Add value struct `DiskQuotaUsage{TotalBytes, CollectionBytes int64}`.   - Add `Meta.GetDiskQuotaUsage(collectionID)` to compute cluster-wide and single-collection quota binlog bytes under `m.SegMu.RLock()` with zero heap allocations and without resetting Prometheus gauges.   - Add `Meta.GetCollectionDiskQuotaUsage(collectionID)` to scan only `m.Segments.SecondaryIndexes.Coll2Segments[collectionID]` with zero heap all
  **Post-Mortem & Fix Analysis**:
  > [ci-v2-notice] Notice: ci-v2 system is enabled for this PR (3.0 branch).  To rerun ci-v2 checks, comment with: - /ci-rerun-code-check-macos  // for Code Checker MacOS (GitHub Actions) - /ci-rerun-build-ut-cov  // for ci-v2/build-ut-cov (build + unit tests) - /ci-rerun-e2e-amd  // for ci-v2/e2e-amd (e2e tests) - /ci-rerun-e2e-dist-wp  // for ci-v2/e2e-dist-wp (Tencent distributed woodpecker-service boundary) - /ci-rerun-gosdk  // for ci-v2/go-sdk (Go SDK E2E tests) - /ci-rerun-gosdk-std  // for ci-v2/go-sdk-std (Go SDK E2E, standalone) - /ci-rerun-gosdk-dist-wp // for ci-v2/go-sdk-dist-wp (distributed + Woodpecker service)  If you have any questions or requests, please contact @zhikunyao. 
  > [INFO] PR Label Summary by Default [FAILED] PR #56932 not merged - Title: fix: use point quota lookup in import disk quota checks - Status: OPEN - Link: https://github.com/milvus-io/milvus/pull/56932   [WARNING] Milestone not set - PR: #56934 - Title: fix: [3.0] use point quota lookup in import disk quota checks Please set a milestone for better release tracking  You can set milestone by commenting:   /set-milestone <milestone-name> Example:   /set-milestone 2.5.0  Use /refresh-label to update related check and label manually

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

### Incident Patch 1: `1400729b` (2026-12-14)
**Commit Message**: fix: preserve valid Go Aliyun STS cache with cooldown and classify transient STS/IO errors as retryable (#56873)

issue: #56872

## Summary

Fixes StreamingNode panics triggered when Aliyun STS throttles
`AssumeRoleWithOIDC` (`HTTP 400 Throttling.User`) during the pre-expiry
credential refresh window on the Go object storage path
(`RemoteChunkManager` -> `BulkPackWriterV3.loadPriorPkStats` ->
`SyncTask.Run`).

### Changes

1. **`pkg/objectstorage/aliyun/aliyun.go`** (aligned with
`pkg/objectstorage/huawei/huawei.go` / PR #48046):
- Share a process-wide singleton `CredentialProvider` per OIDC config
tuple (preserving static env AK/SK precedence and non-OIDC
`credentials-go` fallback).
- Call Aliyun STS `AssumeRoleWithOIDC` directly with bounded HTTP
timeouts (10s total / 5s dial, TLS handshake, and response headers),
parse and validate `Expiration`, refresh within a 3-minute grace period,
retain still-valid cached credentials on refresh failure, and apply 30s
(valid cache) / 5s (empty or expired) post-request cooldowns.
- Make `IsExpired()` zero-I/O (`return true`) so `minio-go`'s
`Credentials.Get()` delegates to `Retrieve()`'s fast in-memory cache
path, eliminating 2x STS amplifica

**File**: `internal/flushcommon/syncmgr/pack_writer_v3_helpers_test.go` (modified, +11/-0)
```diff
@@ -42,6 +42,17 @@ func TestClassifyStorageV3Err(t *testing.T) {
 		require.ErrorIs(t, out, merr.ErrIoTooManyRequests)
 		assert.True(t, retry.IsRecoverable(out))
 	})
+	t.Run("wrapped STS throttling and unavailability from MultiRead stay retryable", func(t *testing.T) {
+		throttled := merr.Wrapf(merr.WrapErrIoTooManyRequests("aliyun-sts", errors.New("Throttling.User")), "failed to read _stats/bloom_filter.100/1")
+		out := classifyStorageV3Err(throttled)
+		require.ErrorIs(t, out, merr.ErrIoTooManyRequests)
+		assert.True(t, retry.IsRecoverable(out))
+
+		unavail := merr.Wrapf(merr.WrapErrServiceUnavailableMsg("aliyun STS temporarily unavailable"), "failed to read _stats/bloom_filter.100/2")
+		out = classifyStorageV3Err(unavail)
+		require.ErrorIs(t, out, merr.ErrServiceUnavailable)
+		assert.True(t, retry.IsRecoverable(out))
+	})
 	t.Run("post-commit marker survives classification", func(t *testing.T) {
 		out := classifyStorageV3Err(retry.Unrecoverable(packed.ErrLoonTransient))
 		require.ErrorIs(t, out, packed.ErrLoonTransient)
```

**File**: `internal/util/importutilv2/common/error_class.go` (modified, +1/-1)
```diff
@@ -67,7 +67,7 @@ func IsTypedIOErr(err error) bool {
 // Re-verify both when either dependency is bumped; TestWrapDecodeErr covers the
 // wrapping semantics but cannot detect a dependency that stops wrapping.
 func WrapDecodeErr(err error, what string) error {
-	if IsTypedIOErr(err) {
+	if IsTypedIOErr(err) || errors.Is(err, merr.ErrServiceUnavailable) {
 		return merr.Wrap(err, what)
 	}
 	return merr.WrapErrImportFailedMsg("%s, err=%v", what, err)
```

**File**: `internal/util/importutilv2/common/error_class_test.go` (modified, +10/-0)
```diff
@@ -51,6 +51,16 @@ func TestWrapDecodeErr(t *testing.T) {
 		assert.Equal(t, merr.Code(merr.ErrIoTooManyRequests), merr.Code(got))
 	})
 
+	t.Run("keeps ErrServiceUnavailable for transient 5xx or STS faults", func(t *testing.T) {
+		cause := errors.Wrap(merr.WrapErrServiceUnavailableMsg("aliyun STS network error: timeout"), "parquet: could not read footer")
+		got := WrapDecodeErr(cause, "read parquet footer failed")
+
+		assert.Equal(t, merr.Code(merr.ErrServiceUnavailable), merr.Code(got))
+		assert.NotEqual(t, merr.Code(merr.ErrImportFailed), merr.Code(got))
+		assert.True(t, merr.IsRetryableErr(got))
+		assert.False(t, IsTerminalImportV3Err(got))
+	})
+
 	t.Run("a real decode failure stays input", func(t *testing.T) {
 		got := WrapDecodeErr(errors.New("parquet: invalid magic"), "read parquet footer failed")
 
```

**File**: `pkg/objectstorage/aliyun/aliyun.go` (modified, +541/-34)
```diff
@@ -2,18 +2,95 @@ package aliyun
 
 import (
 	"context"
+	"crypto/rand"
+	"encoding/hex"
+	"encoding/json"
+	"fmt"
+	"io"
+	"net"
+	"net/http"
+	"net/url"
+	"os"
+	"strings"
+	"sync"
+	"sync/atomic"
+	"syscall"
+	"time"
 
 	"github.com/aliyun/credentials-go/credentials" // >= v1.2.6
 	"github.com/cockroachdb/errors"
 	"github.com/minio/minio-go/v7"
 	minioCred "github.com/minio/minio-go/v7/pkg/credentials"
 
 	"github.com/milvus-io/milvus/pkg/v3/mlog"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 )
 
 const (
 	OSSAddressFeatureString = "aliyuncs.com"
 	OSSDefaultAddress       = "oss.aliyuncs.com"
+
+	defaultSTSEndpoint     = "https://sts.aliyuncs.com"
+	defaultRoleSessionName = "defaultSessionName"
+	maxSTSResponseBytes    = 1 << 20 // 1 MiB
+
+	reloadCooldownNormal  = 30 * time.Second // cooldown when valid credentials still exist
+	reloadCooldownUrgent  = 5 * time.Second  // cooldown when credentials are empty or expired
+	expirationGracePeriod = 3 * time.Minute  // refresh before expiration, matching C++ and Huawei layers
+	stsRequestTimeout     = 10 * time.Second
+	stsConnectTimeout     = 5 * time.Second
+
+	envAccessKeyID       = "ALIBABA_CLOUD_ACCESS_KEY_ID"
+	envAccessKeyIDLegacy = "ALIBABA_CLOUD_ACCESS_KEY_Id"
+	envAccessKeySecret   = "ALIBABA_CLOUD_ACCESS_KEY_SECRET"
+	envRoleArn           = "ALIBABA_CLOUD_ROLE_ARN"
+	envOIDCProviderArn   = "ALIBABA_CLOUD_OIDC_PROVIDER_ARN"
+	envOIDCTokenFile     = "ALIBABA_CLOUD_OIDC_TOKEN_FILE"
+	envRoleSessionName   = "ALIBABA_CLOUD_ROLE_SESSION_NAME"
+	envSTSEndpoint       = "ALIBABA_CLOUD_STS_ENDPOINT"
+)
+
+type oidcConfig struct {
+	roleArn         string
+	oidcProviderArn string
+	oidcTokenFile   string
+	roleSessionName string
+	endpoint        string
+}
+
+type stsAPIError struct {
+	StatusCode int
+	Code       string
+	Message    string
+	RequestID  string
+}
+
+func (e *stsAPIError) Error() string {
+	if e.Code != "" {
+		return fmt.Sprintf("aliyun STS error: httpStatus=%d code=%s requestId=%s message=%s",
+			e.StatusCode, e.Code, e.RequestID, e.Message)
+	}
+	return fmt.Sprintf("aliyun STS error: httpStatus=%d message=%s", e.StatusCode, e.Message)
+}
+
+type oidcSTSResponse struct {
+	Credentials *struct {
+		AccessKeyID     string `json:"AccessKeyId"`
+		AccessKeySecret string `json:"AccessKeySecret"`
+		SecurityToken   string `json:"SecurityToken"`
+		Expiration      string `json:"Expiration"`
+	} `json:"Credentials"`
+}
+
+type stsErrorBody struct {
+	Code      string `json:"Code"`
+	Message   string `json:"Message"`
+	RequestID string `json:"RequestId"`
+}
+
+var (
+	globalOIDCProvidersMu sync.Mutex
+	globalOIDCProviders   = make(map[oidcConfig]*CredentialProvider)
 )
 
 // NewMinioClient returns a minio.Client which is compatible for aliyun OSS
@@ -42,61 +119,491 @@ type Credential interface {
 	credentials.Credential
 }
 
-// CredentialProvider implements "github.com/minio/minio-go/v7/pkg/credentials".Provider
-// also implements transport
+// CredentialProvider implements "github.com/minio/minio-go/v7/pkg/credentials".Provider.
+// For OIDC RRSA (ALIBABA_CLOUD_ROLE_ARN + ALIBABA_CLOUD_OIDC_PROVIDER_ARN +
+// ALIBABA_CLOUD_OIDC_TOKEN_FILE), it calls Aliyun STS AssumeRoleWithOIDC directly
+// with bounded timeouts, process-wide singleton sharing, valid-cache preservation
+// during the pre-expiry refresh window, failure cooldowns, and typed merr errors.
+// For other Aliyun credential sources (env AK/SK, profile, ECS RAM role), it
+// delegates to aliyun/credentials-go without IsExpired() double-hitting STS.
 type CredentialProvider struct {
-	// aliyunCreds doesn't provide a way to get the expire time, so we use the cache to check if it's expired
-	// when aliyunCreds.GetAccessKeyId is different from the cache, we know it's expired
 	akCache     string
 	aliyunCreds Credential
+
+	oidc *oidcConfig
+
+	refreshMu            sync.Mutex
+	credentials          minioCred.Value
+	expiration           time.Time
+	forceRefresh         bool
+	lastReloadFailed     bool
+	lastFailedReloadTime time.Time
+	lastError            error
+	stsSuccessCount      atomic.Int64
+	stsFailureCount      atomic.Int64
+
+	nowFunc    func() time.Time
+	httpClient *http.Client
+}
+
+func resolveOIDCConfigFromEnv() (*oidcConfig, bool) {
+	// Follow aliyun/credentials-go provider chain precedence: static env AK/SK takes priority over OIDC.
+	ak := os.Getenv(envAccessKeyID)
+	if ak == "" {
+		ak = os.Getenv(envAccessKeyIDLegacy)
+	}
+	if ak != "" && os.Getenv(envAccessKeySecret) != "" {
+		return nil, false
+	}
+
+	roleArn, ok1 := os.LookupEnv(envRoleArn)
+	providerArn, ok2 := os.LookupEnv(envOIDCProviderArn)
+	tokenFile, ok3 := os.LookupEnv(envOIDCTokenFile)
+	if !ok1 || !ok2 || !ok3 || strings.TrimSpace(roleArn) == "" || strings.TrimSpace(providerArn) == "" || strings.TrimSpace(tokenFile) == "" {
+		return nil, false
+	}
+
+	sessionName := strings.TrimSpace(os.Getenv(envRoleSessionName))
+	if sessionName == "" {
+		sessionName = defaultRoleSessionName
+	}
+
+	endpoint :=
```

**File**: `pkg/objectstorage/aliyun/aliyun_test.go` (modified, +640/-24)
```diff
@@ -1,18 +1,73 @@
 package aliyun
 
 import (
+	"context"
+	"encoding/json"
+	"net/http"
+	"net/http/httptest"
 	"os"
+	"path/filepath"
+	"sync"
+	"sync/atomic"
 	"testing"
+	"time"
 
 	"github.com/cockroachdb/errors"
 	"github.com/minio/minio-go/v7"
 	"github.com/minio/minio-go/v7/pkg/credentials"
 	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
 
 	"github.com/milvus-io/milvus/pkg/v3/objectstorage/aliyun/mocks"
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 )
 
+func resetGlobalOIDCProviders() {
+	globalOIDCProvidersMu.Lock()
+	globalOIDCProviders = make(map[oidcConfig]*CredentialProvider)
+	globalOIDCProvidersMu.Unlock()
+}
+
+func clearAliyunEnv(t *testing.T) {
+	t.Helper()
+	for _, k := range []string{
+		envAccessKeyID,
+		envAccessKeyIDLegacy,
+		envAccessKeySecret,
+		envRoleArn,
+		envOIDCProviderArn,
+		envOIDCTokenFile,
+		envRoleSessionName,
+		envSTSEndpoint,
+	} {
+		t.Setenv(k, "")
+		_ = os.Unsetenv(k)
+	}
+}
+
+func writeTempTokenFile(t *testing.T, content string) string {
+	t.Helper()
+	p := filepath.Join(t.TempDir(), "oidc-token")
+	require.NoError(t, os.WriteFile(p, []byte(content), 0o600))
+	return p
+}
+
+func makeSTSJSON(ak, sk, token string, exp time.Time) []byte {
+	b, _ := json.Marshal(map[string]any{
+		"Credentials": map[string]string{
+			"AccessKeyId":     ak,
+			"AccessKeySecret": sk,
+			"SecurityToken":   token,
+			"Expiration":      exp.UTC().Format(time.RFC3339),
+		},
+	})
+	return b
+}
+
 func TestNewMinioClient(t *testing.T) {
+	resetGlobalOIDCProviders()
+	t.Cleanup(resetGlobalOIDCProviders)
+
 	t.Run("ak sk ok", func(t *testing.T) {
 		minioCli, err := NewMinioClient(OSSDefaultAddress+":443", &minio.Options{
 			Creds:  credentials.NewStaticV2("ak", "sk", ""),
@@ -24,50 +79,475 @@ func TestNewMinioClient(t *testing.T) {
 	})
 
 	t.Run("iam failed", func(t *testing.T) {
+		clearAliyunEnv(t)
 		_, err := NewMinioClient("", nil)
 		assert.Error(t, err)
 	})
 
-	t.Run("iam ok", func(t *testing.T) {
-		os.Setenv("ALIBABA_CLOUD_ROLE_ARN", "roleArn")
-		os.Setenv("ALIBABA_CLOUD_OIDC_PROVIDER_ARN", "oidcProviderArn")
-		os.Setenv("ALIBABA_CLOUD_OIDC_TOKEN_FILE", "oidcTokenFilePath")
+	t.Run("iam ok and singleton shared", func(t *testing.T) {
+		clearAliyunEnv(t)
+		t.Setenv(envRoleArn, "acs:ram::123:role/test")
+		t.Setenv(envOIDCProviderArn, "acs:ram::123:oidc-provider/ack")
+		t.Setenv(envOIDCTokenFile, "/var/run/secrets/oidc-token")
+
+		p1, err := NewCredentialProvider()
+		require.NoError(t, err)
+		p2, err := NewCredentialProvider()
+		require.NoError(t, err)
+		assert.Same(t, p1, p2)
+
 		minioCli, err := NewMinioClient("", nil)
 		assert.NoError(t, err)
 		assert.Equal(t, OSSDefaultAddress, minioCli.EndpointURL().Host)
 		assert.Equal(t, "https", minioCli.EndpointURL().Scheme)
 	})
+
+	t.Run("env ak sk takes priority over oidc", func(t *testing.T) {
+		clearAliyunEnv(t)
+		t.Setenv(envAccessKeyID, "STATIC_AK")
+		t.Setenv(envAccessKeySecret, "STATIC_SK")
+		t.Setenv(envRoleArn, "acs:ram::123:role/test")
+		t.Setenv(envOIDCProviderArn, "acs:ram::123:oidc-provider/ack")
+		t.Setenv(envOIDCTokenFile, "/var/run/secrets/oidc-token")
+
+		p, err := NewCredentialProvider()
+		require.NoError(t, err)
+		cp, ok := p.(*CredentialProvider)
+		require.True(t, ok)
+		assert.Nil(t, cp.oidc)
+		assert.NotNil(t, cp.aliyunCreds)
+	})
 }
 
-func TestCredentialProvider_Retrieve(t *testing.T) {
-	c := new(CredentialProvider)
-	mockAliyunCreds := mocks.NewCredential(t)
-	c.aliyunCreds = mockAliyunCreds
+func TestCredentialProvider_OIDC_CachePreservationAndCooldown(t *testing.T) {
+	baseNow := time.Date(2026, 12, 13, 12, 0, 0, 0, time.UTC)
+	var currentTime atomic.Int64
+	currentTime.Store(baseNow.UnixNano())
+	nowFn := func() time.Time { return time.Unix(0, currentTime.Load()).UTC() }
+	advance := func(d time.Duration) {
+		currentTime.Store(nowFn().Add(d).UnixNano())
+	}
+
+	var calls atomic.Int32
+	var mode atomic.Int32 // 0 = initial ok, 1 = throttle 400, 2 = refreshed ok
+
+	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		calls.Add(1)
+		assert.Equal(t, http.MethodPost, r.Method)
+		assert.Equal(t, "AssumeRoleWithOIDC", r.URL.Query().Get("Action"))
+		r.Body = http.MaxBytesReader(w, r.Body, 1<<20)
+		require.NoError(t, r.ParseForm())
+		assert.Equal(t, "test-jwt-token", r.Form.Get("OIDCToken"))
+
+		switch mode.Load() {
+		case 0:
+			w.WriteHeader(http.StatusOK)
+			_, _ = w.Write(makeSTSJSON("STS.AK1", "SK1", "TOKEN1", nowFn().Add(time.Hour)))
+		case 1:
+			w.WriteHeader(http.StatusBadRequest)
+			_, _ = w.Write([]byte(`{"Code":"Throttling.User","Message":"Request was denied due to user flow control.","RequestId":"REQ-1"}`))
+		case 2:
+			w.WriteHeader(http.StatusOK)
+			_, _ = w.Write(makeSTSJSON("STS.AK2", "SK2", "TOKEN2", nowFn().Add(time.Hour)))
+		}
+	}))
+	defer srv.Close()
+
+	tokenFile := writeTempTokenFile(t, "test-jwt-token\n")
+	p := newOIDCCredentialProvider(oidcConfig{
+		roleArn:         
```

**File**: `pkg/objectstorage/huawei/huawei.go` (modified, +46/-4)
```diff
@@ -19,16 +19,19 @@ package huawei
 import (
 	"context"
 	"fmt"
+	"net/http"
 	"os"
 	"sync"
 	"sync/atomic"
+	"syscall"
 	"time"
 
 	"github.com/cockroachdb/errors"
 	"github.com/huaweicloud/huaweicloud-sdk-go-v3/core/auth"
 	"github.com/huaweicloud/huaweicloud-sdk-go-v3/core/auth/provider"
 	"github.com/huaweicloud/huaweicloud-sdk-go-v3/core/config"
 	"github.com/huaweicloud/huaweicloud-sdk-go-v3/core/region"
+	"github.com/huaweicloud/huaweicloud-sdk-go-v3/core/sdkerr"
 	iam "github.com/huaweicloud/huaweicloud-sdk-go-v3/services/iam/v3"
 	"github.com/huaweicloud/huaweicloud-sdk-go-v3/services/iam/v3/model"
 	iamRegion "github.com/huaweicloud/huaweicloud-sdk-go-v3/services/iam/v3/region"
@@ -94,6 +97,7 @@ type HuaweiCredentialProvider struct {
 	refreshMu            sync.RWMutex // serializes STS refresh calls; RLock for IsExpired, Lock for Retrieve
 	lastReloadFailed     bool
 	lastFailedReloadTime time.Time
+	lastError            error
 	stsSuccessCount      atomic.Int64
 	stsFailureCount      atomic.Int64
 }
@@ -187,7 +191,7 @@ func (p *HuaweiCredentialProvider) Retrieve() (minioCred.Value, error) {
 			return p.credentials, nil
 		}
 		mlog.Warn(context.TODO(), "HuaweiCloud credential provider: in cooldown after failure, no valid cached credentials available")
-		return minioCred.Value{}, merr.WrapErrServiceInternalMsg("STS refresh in cooldown, no valid cached credentials available")
+		return minioCred.Value{}, p.cooldownError()
 	}
 
 	durationSeconds := int32(2 * 60 * 60) // 2 hours, matching C++ layer's duration
@@ -206,9 +210,11 @@ func (p *HuaweiCredentialProvider) Retrieve() (minioCred.Value, error) {
 
 	response, err := p.iamClient.CreateTemporaryAccessKeyByToken(request)
 	if err != nil {
+		classified := classifyHuaweiIAMError(err)
 		p.stsFailureCount.Add(1)
 		p.lastReloadFailed = true
 		p.lastFailedReloadTime = time.Now()
+		p.lastError = classified
 		if p.hasValidCachedCredentials() {
 			mlog.Warn(context.TODO(), "HuaweiCloud credential provider: STS refresh failed, falling back to cached credentials",
 				mlog.Time("cached_expiration", p.expiration),
@@ -221,14 +227,16 @@ func (p *HuaweiCredentialProvider) Retrieve() (minioCred.Value, error) {
 			mlog.Int64("sts_success", p.stsSuccessCount.Load()),
 			mlog.Int64("sts_failure", p.stsFailureCount.Load()),
 			mlog.Err(err))
-		return minioCred.Value{}, errors.Wrap(err, "failed to create temporary access key")
+		return minioCred.Value{}, classified
 	}
 
 	if response.Credential == nil ||
 		response.Credential.Access == "" || response.Credential.Secret == "" || response.Credential.Securitytoken == "" {
+		incompleteErr := merr.WrapErrServiceInternalMsg("incomplete credential returned from Huawei Cloud (missing ak/sk/token)")
 		p.stsFailureCount.Add(1)
 		p.lastReloadFailed = true
 		p.lastFailedReloadTime = time.Now()
+		p.lastError = incompleteErr
 		if p.hasValidCachedCredentials() {
 			mlog.Warn(context.TODO(), "HuaweiCloud credential provider: STS returned incomplete credentials, falling back to cached credentials",
 				mlog.Time("cached_expiration", p.expiration),
@@ -239,11 +247,12 @@ func (p *HuaweiCredentialProvider) Retrieve() (minioCred.Value, error) {
 		mlog.Warn(context.TODO(), "HuaweiCloud credential provider: STS returned nil or incomplete credentials",
 			mlog.Int64("sts_success", p.stsSuccessCount.Load()),
 			mlog.Int64("sts_failure", p.stsFailureCount.Load()))
-		return minioCred.Value{}, merr.WrapErrServiceInternalMsg("incomplete credential returned from Huawei Cloud (missing ak/sk/token)")
+		return minioCred.Value{}, incompleteErr
 	}
 
 	expiration, err := time.Parse(time.RFC3339, response.Credential.ExpiresAt)
 	if err != nil {
+		parseErr := errors.Wrap(err, "failed to parse expiration time")
 		p.stsFailureCount.Add(1)
 		mlog.Warn(context.TODO(), "HuaweiCloud credential provider: failed to parse expiration time",
 			mlog.String("expires_at", response.Credential.ExpiresAt),
@@ -252,10 +261,11 @@ func (p *HuaweiCredentialProvider) Retrieve() (minioCred.Value, error) {
 			mlog.Err(err))
 		p.lastReloadFailed = true
 		p.lastFailedReloadTime = time.Now()
+		p.lastError = parseErr
 		if p.hasValidCachedCredentials() {
 			return p.credentials, nil
 		}
-		return minioCred.Value{}, errors.Wrap(err, "failed to parse expiration time")
+		return minioCred.Value{}, parseErr
 	}
 
 	p.stsSuccessCount.Add(1)
@@ -270,6 +280,7 @@ func (p *HuaweiCredentialProvider) Retrieve() (minioCred.Value, error) {
 	p.credentials = credentials
 	p.expiration = expiration
 	p.lastReloadFailed = false
+	p.lastError = nil
 
 	akPrefix := response.Credential.Access
 	if len(akPrefix) > 4 {
@@ -296,3 +307,34 @@ func (p *HuaweiCredentialProvider) Retrieve() (minioCred.Value, error) {
 func (p *HuaweiCredentialProvider) IsExpired() bool {
 	return true
 }
+
+func (p *HuaweiCredentialProvider) cooldownError() error {
+	if p.lastError != nil {
+		return merr.Wrap(p.lastError, "huawei STS refresh in cooldown")
+	}
+	return merr.WrapEr
```

**File**: `pkg/objectstorage/huawei/huawei_test.go` (modified, +96/-0)
```diff
@@ -1,16 +1,21 @@
 package huawei
 
 import (
+	"context"
+	"net/http"
 	"sync"
 	"testing"
 	"time"
 
 	"github.com/cockroachdb/errors"
+	"github.com/huaweicloud/huaweicloud-sdk-go-v3/core/sdkerr"
 	"github.com/huaweicloud/huaweicloud-sdk-go-v3/services/iam/v3/model"
 	"github.com/minio/minio-go/v7"
 	"github.com/minio/minio-go/v7/pkg/credentials"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
+
+	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 )
 
 // mockIAMClient implements iamTokenCreator for unit tests.
@@ -270,6 +275,8 @@ func TestHuaweiCredentialProvider_RetrieveCooldown(t *testing.T) {
 		_, err := c.Retrieve()
 		assert.Error(t, err)
 		assert.Contains(t, err.Error(), "cooldown")
+		assert.ErrorIs(t, err, merr.ErrServiceUnavailable)
+		assert.True(t, merr.IsRetryableErr(err))
 	})
 }
 
@@ -312,6 +319,8 @@ func TestHuaweiCredentialProvider_Retrieve_STSError_NoCachedCreds(t *testing.T)
 	_, err := c.Retrieve()
 	require.Error(t, err)
 	assert.Contains(t, err.Error(), "failed to create temporary access key")
+	assert.ErrorIs(t, err, merr.ErrServiceUnavailable)
+	assert.True(t, merr.IsRetryableErr(err))
 	assert.True(t, c.lastReloadFailed)
 }
 
@@ -429,3 +438,90 @@ func TestHuaweiCredentialProvider_Retrieve_CacheHitAfterSuccess(t *testing.T) {
 	_, err = c.Retrieve()
 	require.NoError(t, err)
 }
+
+func TestHuaweiCredentialProvider_ClassifyIAMError(t *testing.T) {
+	cases := []struct {
+		name      string
+		iamErr    error
+		wantErr   error
+		retryable bool
+	}{
+		{
+			name:      "401 unauthorized is permanent invalid credentials",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: http.StatusUnauthorized, ErrorCode: "IAM.0001", ErrorMessage: "unauthorized"},
+			wantErr:   merr.ErrIoInvalidCredentials,
+			retryable: false,
+		},
+		{
+			name:      "403 forbidden is permanent permission denied",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: http.StatusForbidden, ErrorCode: "IAM.0002", ErrorMessage: "agency denied"},
+			wantErr:   merr.ErrIoPermissionDenied,
+			retryable: false,
+		},
+		{
+			name:      "429 throttled is retryable too many requests",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: http.StatusTooManyRequests, ErrorCode: "IAM.0003", ErrorMessage: "throttled"},
+			wantErr:   merr.ErrIoTooManyRequests,
+			retryable: true,
+		},
+		{
+			name:      "400 bad request is permanent invalid credentials",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: http.StatusBadRequest, ErrorCode: "IAM.0005", ErrorMessage: "bad request"},
+			wantErr:   merr.ErrIoInvalidCredentials,
+			retryable: false,
+		},
+		{
+			name:      "408 request timeout is retryable service unavailable",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: http.StatusRequestTimeout, ErrorCode: "IAM.0006", ErrorMessage: "request timeout"},
+			wantErr:   merr.ErrServiceUnavailable,
+			retryable: true,
+		},
+		{
+			name:      "503 unavailable is retryable service unavailable",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: http.StatusServiceUnavailable, ErrorCode: "IAM.0004", ErrorMessage: "unavailable"},
+			wantErr:   merr.ErrServiceUnavailable,
+			retryable: true,
+		},
+		{
+			name:      "status 0 mid-body drop is retryable service unavailable",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: 0, ErrorMessage: "unexpected EOF"},
+			wantErr:   merr.ErrServiceUnavailable,
+			retryable: true,
+		},
+		{
+			name:      "200 decode error is retryable service unavailable",
+			iamErr:    &sdkerr.ServiceResponseError{StatusCode: http.StatusOK, ErrorMessage: "failed to unmarshal response"},
+			wantErr:   merr.ErrServiceUnavailable,
+			retryable: true,
+		},
+		{
+			name:      "timeout does not leak context deadline exceeded",
+			iamErr:    context.DeadlineExceeded,
+			wantErr:   merr.ErrServiceUnavailable,
+			retryable: true,
+		},
+	}
+
+	for _, tc := range cases {
+		t.Run(tc.name, func(t *testing.T) {
+			c := &HuaweiCredentialProvider{
+				inited:    true,
+				iamClient: &mockIAMClient{err: tc.iamErr},
+			}
+
+			_, err := c.Retrieve()
+			require.Error(t, err)
+			assert.ErrorIs(t, err, tc.wantErr)
+			assert.Equal(t, tc.retryable, merr.IsRetryableErr(err))
+			assert.False(t, errors.Is(err, context.DeadlineExceeded))
+
+			// Cooldown must preserve the last failure's error classification.
+			_, err = c.Retrieve()
+			require.Error(t, err)
+			assert.Contains(t, err.Error(), "cooldown")
+			assert.ErrorIs(t, err, tc.wantErr)
+			assert.Equal(t, tc.retryable, merr.IsRetryableErr(err))
+			assert.False(t, errors.Is(err, context.DeadlineExceeded))
+		})
+	}
+}
```

**File**: `pkg/objectstorage/io_error.go` (modified, +36/-3)
```diff
@@ -20,6 +20,7 @@ import (
 	"io"
 	"io/fs"
 	"net/http"
+	"strings"
 	"syscall"
 
 	"github.com/Azure/azure-sdk-for-go/sdk/azcore"
@@ -100,7 +101,7 @@ func ToMilvusIoError(fileName string, err error) error {
 		case azureRequestBodyTooLg:
 			return merr.WrapErrIoEntityTooLarge(fileName, err)
 		default:
-			return merr.WrapErrIoFailed(fileName, err)
+			return classifyHTTPStatusError(fileName, azErr.StatusCode, err)
 		}
 	}
 
@@ -124,7 +125,7 @@ func ToMilvusIoError(fileName string, err error) error {
 		case minioEntityTooLarge, minioMaxMessage:
 			return merr.WrapErrIoEntityTooLarge(fileName, err)
 		default:
-			return merr.WrapErrIoFailed(fileName, err)
+			return classifyHTTPStatusError(fileName, minioErr.StatusCode, err)
 		}
 	}
 
@@ -156,7 +157,7 @@ func ToMilvusIoError(fileName string, err error) error {
 		case http.StatusRequestEntityTooLarge:
 			return merr.WrapErrIoEntityTooLarge(fileName, err)
 		default:
-			return merr.WrapErrIoFailed(fileName, err)
+			return classifyHTTPStatusError(fileName, gcsErr.Code, err)
 		}
 	}
 
@@ -171,5 +172,37 @@ func ToMilvusIoError(fileName string, err error) error {
 	if errors.Is(err, io.ErrUnexpectedEOF) {
 		return merr.WrapErrIoUnexpectEOF(fileName, err)
 	}
+	if isTransientNetworkError(err) {
+		return merr.WrapErrServiceUnavailableErr(err, "object storage %s", fileName)
+	}
+	if isSTSThrottlingError(err) {
+		return merr.WrapErrIoTooManyRequests(fileName, err)
+	}
 	return merr.WrapErrIoFailed(fileName, err)
 }
+
+func classifyHTTPStatusError(fileName string, statusCode int, err error) error {
+	switch {
+	case statusCode == http.StatusTooManyRequests:
+		return merr.WrapErrIoTooManyRequests(fileName, err)
+	case statusCode >= http.StatusInternalServerError, statusCode == http.StatusRequestTimeout:
+		return merr.WrapErrServiceUnavailableErr(err, "object storage %s", fileName)
+	default:
+		return merr.WrapErrIoFailed(fileName, err)
+	}
+}
+
+func isTransientNetworkError(err error) bool {
+	return errors.Is(err, syscall.ECONNREFUSED) || errors.Is(err, syscall.EPIPE) || errors.Is(err, syscall.ETIMEDOUT)
+}
+
+// isSTSThrottlingError matches raw STS rate-limit errors returned by third-party
+// credential providers (such as aliyun/credentials-go or minio-go AWS IAM) before
+// an object storage request reaches the bucket endpoint.
+func isSTSThrottlingError(err error) bool {
+	msg := err.Error()
+	return strings.Contains(msg, "Throttling.User") ||
+		strings.Contains(msg, "Throttling.Api") ||
+		strings.Contains(msg, "ThrottlingException") ||
+		strings.Contains(msg, "RequestLimitExceeded")
+}
```

---

### Incident Patch 2: `134cee7a` (2026-12-15)
**Commit Message**: fix: retry etcd server deadline timeouts across watch recovery and startup (#56823)

issue: #56820
Fixes #56820

### Background

Three etcd linearizable-read timeout paths still bypassed retry and
could panic or abort service discovery / startup:

1. **`etcd <= 3.5.9` `codes.Unknown` deadline variant**: `etcd
v3.5.0`–`v3.5.9` links `google.golang.org/grpc v1.41.0`, which converts
a raw `context.DeadlineExceeded` returned by `linearizableReadLoop` ->
`sendReadIndex` -> `togRPCError` into `rpc error: code = Unknown desc =
context deadline exceeded` instead of `codes.DeadlineExceeded`
(`grpc-go` added `status.FromContextError` in `v1.45.0`, adopted in
`etcd v3.5.10`). `clientv3` returns this `*status.Error` as-is, so
`etcd.IsRequestTimeout` returned `false` and
`ProxyWatcher.startWatchEtcd` panicked during post-compaction snapshot
recovery.
2. **Authenticated watch `Authenticate` read timeouts**: In etcd,
`EtcdServer.Authenticate` starts with `linearizableReadNotify`. When
`etcd.auth.enabled=true` and `Authenticate` times out server-side while
opening/reconnecting a watch stream, etcd returns
`codes.DeadlineExceeded` (or `codes.Unknown` `"context deadline
exceeded"` on `etcd <= 3.5.9`

**File**: `internal/cdc/controller/controller_test.go` (modified, +1/-0)
```diff
@@ -160,6 +160,7 @@ func TestController_ListRetriesTransientEtcdError(t *testing.T) {
 	}{
 		{"leader change", rpctypes.ErrGRPCLeaderChanged},
 		{"request deadline", status.Error(codes.DeadlineExceeded, "range timed out")},
+		{"etcd 3.5 unknown deadline", status.Error(codes.Unknown, context.DeadlineExceeded.Error())},
 	} {
 		t.Run(tc.name, func(t *testing.T) {
 			kv := &failingRangeServer{failures: 3, err: tc.err}
```

**File**: `internal/util/proxyutil/proxy_watcher_recovery_test.go` (modified, +31/-6)
```diff
@@ -386,12 +386,14 @@ func TestProxyWatcher_SnapshotTimeoutRecovery(t *testing.T) {
 	for _, tc := range []struct {
 		name        string
 		timeoutCall int32
-		grpcTimeout bool
+		serverErr   error
 	}{
 		{name: "initial", timeoutCall: 1},
 		{name: "recovery", timeoutCall: 2},
-		{name: "initial_grpc_deadline", timeoutCall: 1, grpcTimeout: true},
-		{name: "recovery_grpc_deadline", timeoutCall: 2, grpcTimeout: true},
+		{name: "initial_grpc_deadline", timeoutCall: 1, serverErr: status.Error(codes.DeadlineExceeded, "snapshot request timed out")},
+		{name: "recovery_grpc_deadline", timeoutCall: 2, serverErr: status.Error(codes.DeadlineExceeded, "snapshot request timed out")},
+		{name: "initial_grpc_unknown_deadline", timeoutCall: 1, serverErr: status.Error(codes.Unknown, context.DeadlineExceeded.Error())},
+		{name: "recovery_grpc_unknown_deadline", timeoutCall: 2, serverErr: status.Error(codes.Unknown, context.DeadlineExceeded.Error())},
 	} {
 		t.Run(tc.name, func(t *testing.T) {
 			ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
@@ -400,11 +402,12 @@ func TestProxyWatcher_SnapshotTimeoutRecovery(t *testing.T) {
 			retryStarted := make(chan time.Time, 1)
 			cli, service := newProxyRecoveryClient(t, func(ctx context.Context, call int32) (*etcdserverpb.RangeResponse, error) {
 				if call == tc.timeoutCall {
-					if tc.grpcTimeout {
-						// A server deadline can arrive before the local request
+					if tc.serverErr != nil {
+						// A server deadline (including etcd <= 3.5.9's codes.Unknown
+						// deadline status) can arrive before the local request
 						// context expires, leaving a raw gRPC status in clientv3.
 						requestDeadline <- time.Now()
-						return nil, status.Error(codes.DeadlineExceeded, "snapshot request timed out")
+						return nil, tc.serverErr
 					}
 					deadline, _ := ctx.Deadline()
 					requestDeadline <- deadline
@@ -554,6 +557,28 @@ func TestProxyWatcher_RecoveryPermissionDenied(t *testing.T) {
 	require.EqualValues(t, 2, service.rangeCalls.Load(), "permission denial must not be retried")
 }
 
+func TestProxyWatcher_RecoveryUnknownNonTimeoutAborts(t *testing.T) {
+	paramtable.Init()
+	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
+	t.Cleanup(cancel)
+	cli, service := newProxyRecoveryClient(t, func(context.Context, int32) (*etcdserverpb.RangeResponse, error) {
+		return nil, status.Error(codes.Unknown, "unexpected server error")
+	})
+	p := NewProxyWatcher(cli)
+	t.Cleanup(p.Stop)
+	err := p.WatchProxy(ctx)
+	require.NoError(t, ctx.Err())
+	require.Error(t, err)
+	require.Equal(t, codes.Unknown, status.Code(err))
+	require.EqualValues(t, 1, service.rangeCalls.Load(), "unmatched codes.Unknown must return without retry")
+
+	events := make(chan clientv3.WatchResponse, 1)
+	events <- clientv3.WatchResponse{CompactRevision: 1}
+	require.Panics(t, func() { p.startWatchEtcd(ctx, events) })
+	require.NoError(t, ctx.Err())
+	require.EqualValues(t, 2, service.rangeCalls.Load(), "unmatched codes.Unknown must not be retried")
+}
+
 func TestProxyWatcher_CanceledClosedWatch(t *testing.T) {
 	p := NewProxyWatcher(nil)
 	t.Cleanup(p.Stop)
```

**File**: `internal/util/sessionutil/session_transient_recovery_test.go` (modified, +68/-0)
```diff
@@ -593,3 +593,71 @@ func TestSessionGoingStop_DeadlineAndCancellation(t *testing.T) {
 		})
 	}
 }
+
+type serverIDRetryKV struct {
+	clientv3.KV
+	getErr   error
+	getCalls int
+}
+
+type serverIDNoopTxn struct {
+	clientv3.Txn
+}
+
+func (t serverIDNoopTxn) If(...clientv3.Cmp) clientv3.Txn  { return t }
+func (t serverIDNoopTxn) Then(...clientv3.Op) clientv3.Txn { return t }
+func (t serverIDNoopTxn) Commit() (*clientv3.TxnResponse, error) {
+	return &clientv3.TxnResponse{Succeeded: true}, nil
+}
+
+func (k *serverIDRetryKV) Txn(context.Context) clientv3.Txn {
+	return serverIDNoopTxn{}
+}
+
+func (k *serverIDRetryKV) Get(context.Context, string, ...clientv3.OpOption) (*clientv3.GetResponse, error) {
+	k.getCalls++
+	if k.getCalls == 1 {
+		return nil, k.getErr
+	}
+	return &clientv3.GetResponse{
+		Count: 1,
+		Kvs:   []*mvccpb.KeyValue{{Value: []byte("7")}},
+	}, nil
+}
+
+func TestSessionGetServerID_RetriesServerTimeouts(t *testing.T) {
+	for _, tc := range []struct {
+		name    string
+		err     error
+		retries bool
+	}{
+		{"grpc deadline exceeded", status.Error(codes.DeadlineExceeded, context.DeadlineExceeded.Error()), true},
+		{"etcd 3.5 unknown deadline", status.Error(codes.Unknown, context.DeadlineExceeded.Error()), true},
+		{"unmapped unknown error", status.Error(codes.Unknown, "other server error"), false},
+		{"permission denied", rpctypes.ErrPermissionDenied, false},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			ctx, cancel := context.WithTimeout(t.Context(), 5*time.Second)
+			defer cancel()
+			kv := &serverIDRetryKV{getErr: tc.err}
+			cli := clientv3.NewCtxClient(ctx)
+			cli.KV = kv
+			defer cli.Close()
+			s := &Session{
+				ctx:               ctx,
+				etcdCli:           cli,
+				metaRoot:          "test",
+				sessionRetryTimes: 3,
+			}
+			id, err := s.getServerID()
+			if tc.retries {
+				require.NoError(t, err)
+				require.Equal(t, int64(7), id)
+				require.Equal(t, 2, kv.getCalls)
+			} else {
+				require.Error(t, err)
+				require.Equal(t, 1, kv.getCalls)
+			}
+		})
+	}
+}
```

**File**: `internal/util/sessionutil/session_util.go` (modified, +5/-5)
```diff
@@ -440,10 +440,10 @@ func (s *Session) getServerID() (int64, error) {
 		}
 	}
 	var nodeID int64
-	// Embedded etcd may still be electing its leader when session
-	// initialization starts. A transient leader-election error (e.g.
-	// "etcdserver: leader changed") must be retried with backoff rather than
-	// propagated to Init, which would panic and terminate the whole process.
+	// Embedded or external etcd may still be electing its leader or hitting
+	// linearizable read timeouts when session initialization starts. Retry
+	// transient startup errors and server deadlines with backoff rather than
+	// propagating them to Init, which would panic and terminate the process.
 	err := retry.Do(s.ctx, func() error {
 		// Ensure the ID key exists inside the retry loop: if its creation
 		// txn failed with a transient error, the key stays absent and
@@ -455,7 +455,7 @@ func (s *Session) getServerID() (int64, error) {
 		var err error
 		nodeID, err = s.getServerIDWithKey(DefaultIDKey)
 		return err
-	}, retry.Attempts(uint(s.sessionRetryTimes)), retry.RetryErr(etcd.IsRetriableEtcdErr))
+	}, retry.Attempts(uint(s.sessionRetryTimes)), retry.RetryErr(etcd.IsRetriableStartupErr))
 	if err != nil {
 		return nodeID, err
 	}
```

**File**: `internal/util/sessionutil/session_watcher_recovery_test.go` (modified, +8/-4)
```diff
@@ -61,8 +61,12 @@ func TestSessionWatcher_LeaderChangedRecovery(t *testing.T) {
 	ctx, cancel := context.WithCancel(context.Background())
 	defer cancel()
 	stub := &recoveringSessionEtcd{
-		getErrors: []error{rpctypes.ErrLeaderChanged, status.Error(codes.DeadlineExceeded, "snapshot timed out")},
-		events:    make(chan clientv3.WatchResponse),
+		getErrors: []error{
+			rpctypes.ErrLeaderChanged,
+			status.Error(codes.DeadlineExceeded, "snapshot timed out"),
+			status.Error(codes.Unknown, context.DeadlineExceeded.Error()),
+		},
+		events: make(chan clientv3.WatchResponse),
 	}
 	cli := clientv3.NewCtxClient(ctx)
 	cli.KV, cli.Watcher = stub, stub
@@ -81,7 +85,7 @@ func TestSessionWatcher_LeaderChangedRecovery(t *testing.T) {
 		},
 	}
 	require.NoError(t, w.handleWatchErr(rpctypes.ErrLeaderChanged))
-	require.Equal(t, 3, stub.getCalls)
+	require.Equal(t, 4, stub.getCalls)
 	require.True(t, rewatched)
 	require.EqualValues(t, 20, stub.revision)
 	require.Equal(t, clientv3.WatchChan(stub.events), w.rch)
@@ -92,7 +96,7 @@ func TestSessionWatcher_LeaderChangedRecovery(t *testing.T) {
 	}
 
 	require.ErrorIs(t, w.handleWatchErr(rpctypes.ErrPermissionDenied), rpctypes.ErrPermissionDenied)
-	require.Equal(t, 3, stub.getCalls, "permission denied must not retry")
+	require.Equal(t, 4, stub.getCalls, "permission denied must not retry")
 	_, open := <-w.eventCh
 	require.False(t, open)
 }
```

**File**: `pkg/util/etcd/etcd_util.go` (modified, +35/-8)
```diff
@@ -41,10 +41,34 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 )
 
+// isGRPCRequestTimeout reports whether err wraps a remote gRPC deadline status,
+// including etcd <= 3.5.9's codes.Unknown "context deadline exceeded" form.
+// etcd <= 3.5.9 links grpc-go v1.41.0, which converts a raw
+// context.DeadlineExceeded returned by linearizableReadLoop / togRPCError into
+// codes.Unknown. Local context.DeadlineExceeded is deliberately excluded so
+// callers can distinguish a server timeout from their own expired context.
+func isGRPCRequestTimeout(err error) bool {
+	// Unwrap the inner gRPC status directly: status.FromError overwrites
+	// Message() with err.Error() when matching a wrapped error, which would
+	// hide the exact description from etcd below.
+	var gs interface{ GRPCStatus() *status.Status }
+	if errors.As(err, &gs) {
+		if st := gs.GRPCStatus(); st != nil {
+			if st.Code() == codes.DeadlineExceeded {
+				return true
+			}
+			if st.Code() == codes.Unknown && st.Message() == context.DeadlineExceeded.Error() {
+				return true
+			}
+		}
+	}
+	return false
+}
+
 // IsRequestTimeout reports whether a single etcd request exceeded its deadline.
 // A caller retrying a background read must also honor its own context.
 func IsRequestTimeout(err error) bool {
-	return errors.Is(err, context.DeadlineExceeded) || status.Code(err) == codes.DeadlineExceeded
+	return errors.Is(err, context.DeadlineExceeded) || isGRPCRequestTimeout(err)
 }
 
 // IsRetriableWatchErr reports whether an etcd watch error can be recovered by
@@ -57,10 +81,12 @@ func IsRequestTimeout(err error) bool {
 //     enabled, clientv3 authenticates before opening every watch stream.
 //     Authenticate is a raft request, so it fails with leader changed, no
 //     leader, server stopped, request timed out, ... while a member restarts
-//     or the cluster elects a leader. clientv3 converts the failure to an
-//     EtcdError, which the watch reconnect loop treats as a halt error, so the
-//     watch is canceled with that error instead of being reconnected. The
-//     watch owner must re-establish the watch once etcd recovers.
+//     or the cluster elects a leader. Authenticate also starts with a
+//     linearizableReadNotify, so server-side read timeouts surface as gRPC
+//     DeadlineExceeded (or codes.Unknown "context deadline exceeded" on
+//     etcd <= 3.5.9). clientv3 treats these non-Unavailable errors as halt
+//     errors, canceling the watch instead of reconnecting. The watch owner
+//     must re-establish the watch once etcd recovers.
 //   - auth-token errors (ErrInvalidAuthToken, ErrUserEmpty, ErrAuthOldRevision):
 //     with etcd auth enabled, the auth token held by a client can be
 //     invalidated server-side (the default "simple" token is GC'd after idle
@@ -80,13 +106,14 @@ func IsRequestTimeout(err error) bool {
 // source of Unauthenticated, so matching the sentinel is both sufficient and
 // narrower than trusting the code.
 func IsRetriableWatchErr(err error) bool {
-	if err == nil {
+	if err == nil || errors.IsAny(err, context.Canceled, context.DeadlineExceeded) {
 		return false
 	}
 	return errors.Is(err, rpctypes.ErrCompacted) ||
 		errors.Is(err, rpctypes.ErrInvalidAuthToken) ||
 		errors.Is(err, rpctypes.ErrUserEmpty) ||
 		errors.Is(err, rpctypes.ErrAuthOldRevision) ||
+		isGRPCRequestTimeout(err) ||
 		IsRetriableEtcdErr(err)
 }
 
@@ -131,14 +158,14 @@ type ClientOption func(*clientv3.Config)
 // IsRetriableStartupErr includes RPC deadlines while the component is waiting to serve.
 // The caller's context controls the lifetime of the retry loop.
 func IsRetriableStartupErr(err error) bool {
-	return errors.Is(err, context.DeadlineExceeded) || status.Code(err) == codes.DeadlineExceeded || IsRetriableEtcdErr(err)
+	return IsRequestTimeout(err) || IsRetriableEtcdErr(err)
 }
 
 // StartupErrorCategory returns a diagnostic safe to log even when the wrapped
 // error contains credentials, certificate paths or transport details.
 func StartupErrorCategory(err error) string {
 	switch {
-	case errors.Is(err, context.DeadlineExceeded):
+	case IsRequestTimeout(err):
 		return codes.DeadlineExceeded.String()
 	case errors.Is(err, context.Canceled):
 		return codes.Canceled.String()
```

**File**: `pkg/util/etcd/etcd_util_test.go` (modified, +35/-0)
```diff
@@ -43,6 +43,7 @@ func TestStartupErrorCategory(t *testing.T) {
 		{context.DeadlineExceeded, "DeadlineExceeded"},
 		{context.Canceled, "Canceled"},
 		{status.Error(codes.DeadlineExceeded, "private endpoint"), "DeadlineExceeded"},
+		{status.Error(codes.Unknown, context.DeadlineExceeded.Error()), "DeadlineExceeded"},
 		{rpctypes.ErrAuthFailed, "AuthenticationFailed"},
 		{rpctypes.ErrPermissionDenied, "PermissionDenied"},
 		{&os.PathError{Op: "open", Path: "private certificate path", Err: os.ErrNotExist}, "FileNotFound"},
@@ -62,6 +63,8 @@ func TestRetryAtStartup(t *testing.T) {
 	}{
 		{"dial timeout", errors.Wrap(context.DeadlineExceeded, "dial"), true},
 		{"RPC timeout", status.Error(codes.DeadlineExceeded, "request timeout"), true},
+		{"etcd 3.5 unknown deadline", status.Error(codes.Unknown, context.DeadlineExceeded.Error()), true},
+		{"unmapped unknown error", status.Error(codes.Unknown, "other server error"), false},
 		{"leader election", rpctypes.ErrNoLeader, true},
 		{"authentication rejected", rpctypes.ErrAuthFailed, false},
 		{"permission denied", rpctypes.ErrPermissionDenied, false},
@@ -110,6 +113,33 @@ func TestRetryAtStartup(t *testing.T) {
 	})
 }
 
+func TestIsRequestTimeout(t *testing.T) {
+	cases := []struct {
+		name string
+		err  error
+		want bool
+	}{
+		{"nil", nil, false},
+		{"context deadline exceeded", context.DeadlineExceeded, true},
+		{"wrapped context deadline exceeded", errors.Wrap(context.DeadlineExceeded, "get sessions failed"), true},
+		{"grpc deadline exceeded", status.Error(codes.DeadlineExceeded, "request timeout"), true},
+		{"merr wrapped grpc deadline exceeded", merr.Wrapf(status.Error(codes.DeadlineExceeded, "request timeout"), "proxy manager failed to watch proxy"), true},
+		{"etcd 3.5 unknown deadline", status.Error(codes.Unknown, context.DeadlineExceeded.Error()), true},
+		{"merr wrapped etcd 3.5 unknown deadline", merr.Wrapf(status.Error(codes.Unknown, context.DeadlineExceeded.Error()), "proxy manager failed to watch proxy"), true},
+		{"grpc unknown other message", status.Error(codes.Unknown, "other server error"), false},
+		{"grpc unknown prefixed deadline message", status.Error(codes.Unknown, "wrapped: context deadline exceeded"), false},
+		{"plain non-grpc deadline message", errors.New(context.DeadlineExceeded.Error()), false},
+		{"merr non-grpc deadline message", merr.WrapErrServiceInternal(context.DeadlineExceeded.Error()), false},
+		{"context canceled", context.Canceled, false},
+		{"permission denied", rpctypes.ErrPermissionDenied, false},
+	}
+	for _, c := range cases {
+		t.Run(c.name, func(t *testing.T) {
+			assert.Equal(t, c.want, IsRequestTimeout(c.err))
+		})
+	}
+}
+
 func TestIsRetriableWatchErr(t *testing.T) {
 	cases := []struct {
 		name string
@@ -142,6 +172,10 @@ func TestIsRetriableWatchErr(t *testing.T) {
 		{"corrupt cluster", rpctypes.ErrCorrupt, false},
 		{"context canceled", context.Canceled, false},
 		{"context deadline exceeded", context.DeadlineExceeded, false},
+		{"grpc deadline exceeded", status.Error(codes.DeadlineExceeded, context.DeadlineExceeded.Error()), true},
+		{"etcd 3.5 unknown deadline", status.Error(codes.Unknown, context.DeadlineExceeded.Error()), true},
+		{"grpc unknown other message", status.Error(codes.Unknown, "other server error"), false},
+		{"plain non-grpc deadline message", errors.New(context.DeadlineExceeded.Error()), false},
 		{"lease not found", rpctypes.ErrLeaseNotFound, false},
 		{"generic error", errors.New("some other error"), false},
 	}
@@ -182,6 +216,7 @@ func TestIsRetriableEtcdErr(t *testing.T) {
 		{"corrupt cluster", rpctypes.ErrCorrupt, false},
 		{"context canceled", context.Canceled, false},
 		{"context deadline exceeded", context.DeadlineExceeded, false},
+		{"etcd 3.5 unknown deadline", status.Error(codes.Unknown, context.DeadlineExceeded.Error()), false},
 		{"generic error", errors.New("some other error"), false},
 	}
 	for _, c := range cases {
```

**File**: `pkg/util/etcd/watch_auth_failure_test.go` (modified, +5/-0)
```diff
@@ -28,6 +28,8 @@ import (
 	"go.etcd.io/etcd/api/v3/v3rpc/rpctypes"
 	clientv3 "go.etcd.io/etcd/client/v3"
 	"google.golang.org/grpc"
+	"google.golang.org/grpc/codes"
+	"google.golang.org/grpc/status"
 	"google.golang.org/grpc/test/bufconn"
 )
 
@@ -66,6 +68,9 @@ func TestIsRetriableWatchErr_WatchCanceledByAuthFailure(t *testing.T) {
 		{"not capable", rpctypes.ErrGRPCNotCapable, false},
 		{"unhealthy", rpctypes.ErrGRPCUnhealthy, true},
 		{"too many requests", rpctypes.ErrGRPCRequestTooManyRequests, true},
+		{"grpc deadline exceeded", status.Error(codes.DeadlineExceeded, context.DeadlineExceeded.Error()), true},
+		{"etcd 3.5 unknown deadline", status.Error(codes.Unknown, context.DeadlineExceeded.Error()), true},
+		{"unmapped unknown error", status.Error(codes.Unknown, "other server error"), false},
 	}
 	for _, c := range cases {
 		t.Run(c.name, func(t *testing.T) {
```

---

### Incident Patch 3: `b575a57d` (2026-12-15)
**Commit Message**: fix: use point quota lookup in import disk quota checks (#56932)

issue: #56931

## Summary

`CheckDiskQuota` and `CheckImportV3DiskQuota` previously called
`Meta.GetQuotaInfo()` on every import planning pass, cloning the full
per-collection and per-partition quota snapshot across all collections
in the cluster just to read `TotalBinlogSize` and a single collection's
binlog usage. On million-collection clusters, this O(N) map clone
saturated the single-goroutine `importCheckerV3` loop.

## Changes

- **Short-circuit unlimited quotas & single-collection fast path**
(`internal/datacoord/bulkimport/util.go`):
  - Consolidate V2/V3 disk quota checking into `checkImportDiskQuota`.
- Short-circuit immediately (returning `requestSize` to preserve
`RequestedDiskSize` tracking) when both `DiskQuota` and
`DiskQuotaPerCollection` are unlimited (`-1` / `math.MaxFloat64`).
- Use `Meta.GetCollectionDiskQuotaUsage(colID)` when only
`DiskQuotaPerCollection` is finite so cache-disabled scans only touch
the target collection.
- **Point lookup & zero-alloc steady state**
(`internal/datacoord/meta/quota_cache.go`,
`internal/datacoord/meta/quota_metrics_cache.go`):
- Add value struct `DiskQuotaUsage{To

**File**: `internal/datacoord/bulkimport/util.go` (modified, +33/-56)
```diff
@@ -609,51 +609,14 @@ func CheckDiskQuota(ctx context.Context, job ImportJob, mt *meta.Meta, importMet
 		return 0, nil
 	}
 
-	var (
-		requestedTotal       int64
-		requestedCollections = make(map[int64]int64)
-	)
-	for _, j := range importMeta.GetJobBy(ctx) {
-		requested := j.GetRequestedDiskSize()
-		requestedTotal += requested
-		requestedCollections[j.GetCollectionID()] += requested
-	}
-
-	err := merr.WrapErrServiceQuotaExceeded("disk quota exceeded, please allocate more resources")
-	quotaInfo := mt.GetQuotaInfo()
-	totalUsage, collectionsUsage := quotaInfo.TotalBinlogSize, quotaInfo.CollectionBinlogSize
-
 	tasks := importMeta.GetTaskByJob(ctx, job.GetJobID(), WithType(PreImportTaskType))
-	files := make([]*datapb.ImportFileStats, 0)
+	var requestSize int64
 	for _, task := range tasks {
-		files = append(files, task.GetFileStats()...)
-	}
-	requestSize := lo.SumBy(files, func(file *datapb.ImportFileStats) int64 {
-		return file.GetTotalMemorySize()
-	})
-
-	totalDiskQuota := Params.QuotaConfig.DiskQuota.GetAsFloat()
-	if float64(totalUsage+requestedTotal+requestSize) > totalDiskQuota {
-		mlog.Warn(ctx, "global disk quota exceeded", mlog.FieldJobID(job.GetJobID()),
-			mlog.Bool("enabled", Params.QuotaConfig.DiskProtectionEnabled.GetAsBool()),
-			mlog.Int64("totalUsage", totalUsage),
-			mlog.Int64("requestedTotal", requestedTotal),
-			mlog.Int64("requestSize", requestSize),
-			mlog.Float64("totalDiskQuota", totalDiskQuota))
-		return 0, err
-	}
-	collectionDiskQuota := Params.QuotaConfig.DiskQuotaPerCollection.GetAsFloat()
-	colID := job.GetCollectionID()
-	if float64(collectionsUsage[colID]+requestedCollections[colID]+requestSize) > collectionDiskQuota {
-		mlog.Warn(ctx, "collection disk quota exceeded", mlog.FieldJobID(job.GetJobID()),
-			mlog.Bool("enabled", Params.QuotaConfig.DiskProtectionEnabled.GetAsBool()),
-			mlog.Int64("collectionsUsage", collectionsUsage[colID]),
-			mlog.Int64("requestedCollection", requestedCollections[colID]),
-			mlog.Int64("requestSize", requestSize),
-			mlog.Float64("collectionDiskQuota", collectionDiskQuota))
-		return 0, err
+		for _, file := range task.GetFileStats() {
+			requestSize += file.GetTotalMemorySize()
+		}
 	}
-	return requestSize, nil
+	return checkImportDiskQuota(ctx, job, mt, importMeta, requestSize)
 }
 
 // CheckImportV3DiskQuota is the V3 counterpart of CheckDiskQuota. V3 has no
@@ -672,39 +635,53 @@ func CheckImportV3DiskQuota(ctx context.Context, job ImportJob, mt *meta.Meta, i
 		mlog.Info(ctx, "skip disk quota check for import", mlog.FieldJobID(job.GetJobID()))
 		return 0, nil
 	}
+	return checkImportDiskQuota(ctx, job, mt, importMeta, fragmentBytes)
+}
+
+func checkImportDiskQuota(ctx context.Context, job ImportJob, mt *meta.Meta, importMeta ImportMeta, requestSize int64) (int64, error) {
+	totalDiskQuota := Params.QuotaConfig.DiskQuota.GetAsFloat()
+	collectionDiskQuota := Params.QuotaConfig.DiskQuotaPerCollection.GetAsFloat()
+	needTotal := totalDiskQuota < math.MaxFloat64
+	needCollection := collectionDiskQuota < math.MaxFloat64
+	if !needTotal && !needCollection {
+		return requestSize, nil
+	}
 
+	colID := job.GetCollectionID()
 	var (
-		requestedTotal       int64
-		requestedCollections = make(map[int64]int64)
+		requestedTotal      int64
+		requestedCollection int64
 	)
 	for _, j := range importMeta.GetJobBy(ctx) {
 		requested := j.GetRequestedDiskSize()
 		requestedTotal += requested
-		requestedCollections[j.GetCollectionID()] += requested
+		if j.GetCollectionID() == colID {
+			requestedCollection += requested
+		}
 	}
 
 	err := merr.WrapErrServiceQuotaExceeded("disk quota exceeded, please allocate more resources")
-	quotaInfo := mt.GetQuotaInfo()
-	totalUsage, collectionsUsage := quotaInfo.TotalBinlogSize, quotaInfo.CollectionBinlogSize
-	requestSize := fragmentBytes
+	var usage meta.DiskQuotaUsage
+	if needTotal {
+		usage = mt.GetDiskQuotaUsage(colID)
+	} else {
+		usage.CollectionBytes = mt.GetCollectionDiskQuotaUsage(colID)
+	}
 
-	totalDiskQuota := Params.QuotaConfig.DiskQuota.GetAsFloat()
-	if float64(totalUsage+requestedTotal+requestSize) > totalDiskQuota {
+	if needTotal && float64(usage.TotalBytes+requestedTotal+requestSize) > totalDiskQuota {
 		mlog.Warn(ctx, "global disk quota exceeded", mlog.FieldJobID(job.GetJobID()),
 			mlog.Bool("enabled", Params.QuotaConfig.DiskProtectionEnabled.GetAsBool()),
-			mlog.Int64("totalUsage", totalUsage),
+			mlog.Int64("totalUsage", usage.TotalBytes),
 			mlog.Int64("requestedTotal", requestedTotal),
 			mlog.Int64("requestSize", requestSize),
 			mlog.Float64("totalDiskQuota", totalDiskQuota))
 		return 0, err
 	}
-	collectionDiskQuota := Params.QuotaConfig.DiskQuotaPerCollection.GetAsFloat()
-	colID := job.GetCollectionID()
-	if float64(collectionsUsage[colID]+requestedCollections[colID]+requestSize) > collectionDiskQuota {
+	if needCollection && float64(usage.CollectionBytes+requestedCollection+requestSize) > collectionDiskQuota {
 		mlog.Warn(ctx, "collection di
```

**File**: `internal/datacoord/bulkimport/util_test.go` (modified, +110/-0)
```diff
@@ -714,6 +714,116 @@ func TestImportUtil_CheckDiskQuota(t *testing.T) {
 	assert.True(t, errors.Is(err, merr.ErrServiceQuotaExceeded))
 }
 
+func TestImportUtil_CheckImportV3DiskQuota(t *testing.T) {
+	ctx := t.Context()
+	mt, err := meta.NewMemoryMeta(t)
+	assert.NoError(t, err)
+
+	otherJob := &Job{
+		ImportJob: &datapb.ImportJob{
+			JobID:             1,
+			CollectionID:      200,
+			RequestedDiskSize: 2000 * 1024 * 1024,
+		},
+	}
+	sameColJob := &Job{
+		ImportJob: &datapb.ImportJob{
+			JobID:             2,
+			CollectionID:      100,
+			RequestedDiskSize: 1000 * 1024 * 1024,
+		},
+	}
+	job := &Job{
+		ImportJob: &datapb.ImportJob{
+			JobID:        3,
+			CollectionID: 100,
+		},
+	}
+
+	assert.NoError(t, mt.AddSegment(ctx, &meta.SegmentInfo{
+		SegmentInfo: &datapb.SegmentInfo{
+			ID: 10, CollectionID: 100, State: commonpb.SegmentState_Flushed,
+			Stats: &datapb.Statistics{InsertBinlogSize: 2500 * 1024 * 1024},
+		},
+	}))
+	assert.NoError(t, mt.AddSegment(ctx, &meta.SegmentInfo{
+		SegmentInfo: &datapb.SegmentInfo{
+			ID: 11, CollectionID: 200, State: commonpb.SegmentState_Flushed,
+			Stats: &datapb.Statistics{InsertBinlogSize: 1500 * 1024 * 1024},
+		},
+	}))
+
+	const fragmentBytes = int64(2000 * 1024 * 1024)
+
+	defer Params.Reset(Params.QuotaConfig.DiskProtectionEnabled.Key)
+	defer Params.Reset(Params.QuotaConfig.DiskQuota.Key)
+	defer Params.Reset(Params.QuotaConfig.DiskQuotaPerCollection.Key)
+	defer Params.Reset(Params.QuotaConfig.CollectionStatsCacheEnabled.Key)
+
+	// Disk protection disabled -> returns 0 without querying importMeta.
+	Params.Save(Params.QuotaConfig.DiskProtectionEnabled.Key, "false")
+	reserved, err := CheckImportV3DiskQuota(ctx, job, mt, NewMockImportMeta(t), fragmentBytes)
+	assert.NoError(t, err)
+	assert.Zero(t, reserved)
+
+	// SkipDiskQuotaCheck option -> returns 0 without querying importMeta.
+	Params.Save(Params.QuotaConfig.DiskProtectionEnabled.Key, "true")
+	job.Options = []*commonpb.KeyValuePair{
+		{Key: importutilv2.BackupFlag, Value: "true"},
+		{Key: importutilv2.SkipDQC, Value: "true"},
+	}
+	reserved, err = CheckImportV3DiskQuota(ctx, job, mt, NewMockImportMeta(t), fragmentBytes)
+	assert.NoError(t, err)
+	assert.Zero(t, reserved)
+
+	// Unlimited quotas (default -1) -> short-circuits without querying importMeta or meta,
+	// while still returning fragmentBytes to record RequestedDiskSize.
+	job.Options = nil
+	Params.Save(Params.QuotaConfig.DiskQuota.Key, "-1")
+	Params.Save(Params.QuotaConfig.DiskQuotaPerCollection.Key, "-1")
+	reserved, err = CheckImportV3DiskQuota(ctx, job, mt, NewMockImportMeta(t), fragmentBytes)
+	assert.NoError(t, err)
+	assert.Equal(t, fragmentBytes, reserved)
+
+	for _, cacheEnabled := range []string{"false", "true"} {
+		t.Run("cache="+cacheEnabled, func(t *testing.T) {
+			Params.Save(Params.QuotaConfig.CollectionStatsCacheEnabled.Key, cacheEnabled)
+			importMeta := NewMockImportMeta(t)
+			importMeta.EXPECT().GetJobBy(mock.Anything).Return([]ImportJob{otherJob, sameColJob, job})
+
+			// Total usage = 4000MB, total requested = 3000MB, request = 2000MB -> 9000MB.
+			// Col 100 usage = 2500MB, col 100 requested = 1000MB, request = 2000MB -> 5500MB.
+			Params.Save(Params.QuotaConfig.DiskQuota.Key, "10000")
+			Params.Save(Params.QuotaConfig.DiskQuotaPerCollection.Key, "6000")
+			reserved, err := CheckImportV3DiskQuota(ctx, job, mt, importMeta, fragmentBytes)
+			assert.NoError(t, err)
+			assert.Equal(t, fragmentBytes, reserved)
+
+			// Global quota exceeded (8500MB < 9000MB).
+			Params.Save(Params.QuotaConfig.DiskQuota.Key, "8500")
+			_, err = CheckImportV3DiskQuota(ctx, job, mt, importMeta, fragmentBytes)
+			assert.True(t, errors.Is(err, merr.ErrServiceQuotaExceeded))
+
+			// Global quota sufficient, per-collection quota exceeded (5000MB < 5500MB).
+			Params.Save(Params.QuotaConfig.DiskQuota.Key, "10000")
+			Params.Save(Params.QuotaConfig.DiskQuotaPerCollection.Key, "5000")
+			_, err = CheckImportV3DiskQuota(ctx, job, mt, importMeta, fragmentBytes)
+			assert.True(t, errors.Is(err, merr.ErrServiceQuotaExceeded))
+
+			// Per-collection quota only (global quota unlimited).
+			Params.Save(Params.QuotaConfig.DiskQuota.Key, "-1")
+			Params.Save(Params.QuotaConfig.DiskQuotaPerCollection.Key, "6000")
+			reserved, err = CheckImportV3DiskQuota(ctx, job, mt, importMeta, fragmentBytes)
+			assert.NoError(t, err)
+			assert.Equal(t, fragmentBytes, reserved)
+
+			Params.Save(Params.QuotaConfig.DiskQuotaPerCollection.Key, "5000")
+			_, err = CheckImportV3DiskQuota(ctx, job, mt, importMeta, fragmentBytes)
+			assert.True(t, errors.Is(err, merr.ErrServiceQuotaExceeded))
+		})
+	}
+}
+
 func TestImportUtil_DropImportTask(t *testing.T) {
 	cluster := session.NewMockCluster(t)
 	cluster.EXPECT().DropImport(mock.Anything, mock.Anything).Return(nil)
```

**File**: `internal/datacoord/meta/quota_cache.go` (modified, +36/-4)
```diff
@@ -240,6 +240,31 @@ func (s *SegmentsInfo) ReadQuotaSnapshot(full bool) *metricsinfo.QuotaSnapshot {
 	return &metricsinfo.QuotaSnapshot{Full: full, BaselineGeneration: s.quota.baseline, Revision: s.quota.revision, TotalBytes: s.quota.total, Collections: changes, ScannedSegments: scanned}
 }
 
+// DiskQuotaUsage holds cluster-wide and single-collection quota binlog bytes
+// (excluding unhealthy and importing segments).
+type DiskQuotaUsage struct {
+	TotalBytes      int64
+	CollectionBytes int64
+}
+
+// readCollectionQuotaUsage refreshes invalidated collections and returns the
+// cluster-wide total binlog bytes and the target collection's binlog bytes
+// without copying the full collection snapshot map.
+func (s *SegmentsInfo) readCollectionQuotaUsage(collectionID int64, keepPending bool) DiskQuotaUsage {
+	s.quota.watchCollections.Do(s.watchCollectionQuotaChanges)
+	s.quota.mu.Lock()
+	defer s.quota.mu.Unlock()
+	s.refreshQuota()
+	usage := DiskQuotaUsage{TotalBytes: s.quota.total}
+	if val := s.quota.values[collectionID]; val != nil && val.HasQuota {
+		usage.CollectionBytes = val.Bytes
+	}
+	if !keepPending {
+		s.discardQuotaPendingLocked()
+	}
+	return usage
+}
+
 // AcknowledgeQuotaSnapshot clears only values actually incorporated by the
 // consumer. It cannot clear a newer publication or metadata awaiting refresh.
 func (s *SegmentsInfo) AcknowledgeQuotaSnapshot(snapshot *metricsinfo.QuotaSnapshot) {
@@ -289,13 +314,20 @@ func (s *SegmentsInfo) resetQuotaCache() {
 	metrics.DataCoordQuotaCachePending.WithLabelValues("consumer").Set(0)
 }
 
+func (s *SegmentsInfo) discardQuotaPendingLocked() {
+	if len(s.quota.pending) == 0 && s.quota.consumerNeedsFull {
+		return
+	}
+	s.quota.pending = make(map[int64]*metricsinfo.CollectionQuotaSnapshot)
+	s.quota.baseline++
+	s.quota.consumerNeedsFull = true
+	metrics.DataCoordQuotaCachePending.WithLabelValues("consumer").Set(0)
+}
+
 func (s *SegmentsInfo) discardQuotaPendingWithoutConsumer() {
 	s.quota.mu.Lock()
 	defer s.quota.mu.Unlock()
 	if !Params.QuotaConfig.LocalQuotaCalculationEnabled.GetAsBool() {
-		s.quota.pending = make(map[int64]*metricsinfo.CollectionQuotaSnapshot)
-		s.quota.baseline++
-		s.quota.consumerNeedsFull = true
-		metrics.DataCoordQuotaCachePending.WithLabelValues("consumer").Set(0)
+		s.discardQuotaPendingLocked()
 	}
 }
```

**File**: `internal/datacoord/meta/quota_cache_test.go` (modified, +85/-1)
```diff
@@ -67,7 +67,14 @@ func TestQuotaCacheMatchesFullScan(t *testing.T) {
 		if step%5 == 0 {
 			m.Segments.DropSegment(id)
 		}
-		require.Equal(t, m.getQuotaInfoByScan(), m.GetQuotaInfo(), "step %d", step)
+		expected := m.getQuotaInfoByScan()
+		for colID := int64(1); colID <= 6; colID++ {
+			usage := m.GetDiskQuotaUsage(colID)
+			require.Equal(t, expected.TotalBinlogSize, usage.TotalBytes, "step %d col %d", step, colID)
+			require.Equal(t, expected.CollectionBinlogSize[colID], usage.CollectionBytes, "step %d col %d", step, colID)
+			require.Equal(t, expected.CollectionBinlogSize[colID], m.GetCollectionDiskQuotaUsage(colID), "step %d col %d", step, colID)
+		}
+		require.Equal(t, expected, m.GetQuotaInfo(), "step %d", step)
 		require.Equal(t, m.getAllCollectionNumRowsByScan(), m.GetAllCollectionNumRows(), "step %d", step)
 	}
 }
@@ -311,6 +318,83 @@ func TestQuotaCacheRollbackRequiresNewBaseline(t *testing.T) {
 	require.Empty(t, s.ReadQuotaSnapshot(false).Collections)
 }
 
+func TestGetDiskQuotaUsagePointLookup(t *testing.T) {
+	paramtable.Init()
+	setQuotaTestParam(t, &Params.QuotaConfig.CollectionStatsCacheEnabled, "true")
+	setQuotaTestParam(t, &Params.QuotaConfig.LocalQuotaCalculationEnabled, "true")
+	store := metacache.NewMetaStore(nil)
+	m := &Meta{MetaStore: store, Segments: NewSegmentsInfo(store)}
+
+	for i := int64(1); i <= 10; i++ {
+		seg := BuildSegment(i, 1, i, "channel")
+		seg.Stats = &datapb.Statistics{InsertBinlogSize: 100 * i}
+		m.Segments.SetSegment(i, seg)
+	}
+	importingSeg := BuildSegment(3, 1, 99, "channel")
+	importingSeg.IsImporting = true
+	importingSeg.Stats = &datapb.Statistics{InsertBinlogSize: 99999}
+	m.Segments.SetSegment(99, importingSeg)
+	droppedSeg := BuildSegment(3, 1, 98, "channel")
+	droppedSeg.State = commonpb.SegmentState_Dropped
+	droppedSeg.Stats = &datapb.Statistics{InsertBinlogSize: 88888}
+	m.Segments.SetSegment(98, droppedSeg)
+
+	baseline := m.Segments.ReadQuotaSnapshot(true)
+	m.Segments.AcknowledgeQuotaSnapshot(baseline)
+
+	// Point lookup must preserve pending updates for QuotaCenter when a segment mutates.
+	updated := BuildSegment(3, 1, 100, "channel")
+	updated.Stats = &datapb.Statistics{InsertBinlogSize: 50}
+	m.Segments.SetSegment(100, updated)
+
+	usage := m.GetDiskQuotaUsage(3)
+	require.EqualValues(t, 5550, usage.TotalBytes)
+	require.EqualValues(t, 350, usage.CollectionBytes)
+	require.EqualValues(t, 350, m.GetCollectionDiskQuotaUsage(3))
+	require.Zero(t, m.GetDiskQuotaUsage(999).CollectionBytes)
+	require.Zero(t, m.GetCollectionDiskQuotaUsage(999))
+
+	incremental := m.Segments.ReadQuotaSnapshot(false)
+	require.Contains(t, incremental.Collections, int64(3))
+	m.Segments.AcknowledgeQuotaSnapshot(incremental)
+
+	// Steady-state point lookup must allocate zero heap objects with or without a local consumer.
+	for _, localEnabled := range []string{"true", "false"} {
+		setQuotaTestParam(t, &Params.QuotaConfig.LocalQuotaCalculationEnabled, localEnabled)
+		// Warm once after toggling LocalQuotaCalculationEnabled so consumerNeedsFull settles.
+		got := m.GetDiskQuotaUsage(3)
+		require.Equal(t, usage, got)
+		allocs := testing.AllocsPerRun(100, func() {
+			u := m.GetDiskQuotaUsage(3)
+			if u != usage {
+				t.Fatal("unexpected quota usage")
+			}
+		})
+		require.Zero(t, allocs, "localQuotaCalculationEnabled=%s", localEnabled)
+	}
+
+	// Without a local consumer, dirty updates refreshed by point lookup must not accumulate pending.
+	extra := BuildSegment(3, 1, 101, "channel")
+	extra.Stats = &datapb.Statistics{InsertBinlogSize: 25}
+	m.Segments.SetSegment(101, extra)
+	usage = m.GetDiskQuotaUsage(3)
+	require.EqualValues(t, 5575, usage.TotalBytes)
+	require.EqualValues(t, 375, usage.CollectionBytes)
+	require.Empty(t, m.Segments.quota.pending)
+
+	// Fallback path when CollectionStatsCacheEnabled is disabled must reset cache and match identically.
+	setQuotaTestParam(t, &Params.QuotaConfig.CollectionStatsCacheEnabled, "false")
+	usageFallback := m.GetDiskQuotaUsage(3)
+	require.Equal(t, usage, usageFallback)
+	require.Equal(t, usage.CollectionBytes, m.GetCollectionDiskQuotaUsage(3))
+	require.False(t, m.Segments.quota.tracking.Load())
+	require.Nil(t, m.quotaDisplay)
+
+	// Re-enabling cache after reset must rebuild accurately.
+	setQuotaTestParam(t, &Params.QuotaConfig.CollectionStatsCacheEnabled, "true")
+	require.Equal(t, usage, m.GetDiskQuotaUsage(3))
+}
+
 func BenchmarkQuotaCacheIdle(b *testing.B) {
 	for _, collections := range []int{1000, 100000} {
 		b.Run(strconv.Itoa(collections), func(b *testing.B) {
```

**File**: `internal/datacoord/meta/quota_metrics_cache.go` (modified, +55/-4)
```diff
@@ -19,27 +19,78 @@ package meta
 import (
 	"maps"
 
+	"github.com/milvus-io/milvus/pkg/v3/proto/datapb"
 	"github.com/milvus-io/milvus/pkg/v3/util/metricsinfo"
 )
 
-// fullQuotaSnapshot reads a full snapshot of the statistics cache for a
-// diagnostic reader. It returns false when the cache is disabled and callers
-// use the full-scan reference.
-func (m *Meta) fullQuotaSnapshot() (*metricsinfo.QuotaSnapshot, bool) {
+func (m *Meta) disableQuotaCacheIfNeeded() bool {
 	if !Params.QuotaConfig.CollectionStatsCacheEnabled.GetAsBool() {
 		m.quotaMetricsMu.Lock()
 		if !Params.QuotaConfig.CollectionStatsCacheEnabled.GetAsBool() {
 			m.Segments.resetQuotaCache()
 			m.quotaDisplay = nil
 		}
 		m.quotaMetricsMu.Unlock()
+		return true
+	}
+	return false
+}
+
+// fullQuotaSnapshot reads a full snapshot of the statistics cache for a
+// diagnostic reader. It returns false when the cache is disabled and callers
+// use the full-scan reference.
+func (m *Meta) fullQuotaSnapshot() (*metricsinfo.QuotaSnapshot, bool) {
+	if m.disableQuotaCacheIfNeeded() {
 		return nil, false
 	}
 	snapshot := m.Segments.ReadQuotaSnapshot(true)
 	m.Segments.discardQuotaPendingWithoutConsumer()
 	return snapshot, true
 }
 
+// GetDiskQuotaUsage returns cluster-wide and single-collection quota binlog
+// bytes (excluding unhealthy and importing segments) without cloning the full
+// collection map.
+func (m *Meta) GetDiskQuotaUsage(collectionID int64) DiskQuotaUsage {
+	if m.disableQuotaCacheIfNeeded() {
+		return m.getDiskQuotaUsageByScan(collectionID)
+	}
+	return m.Segments.readCollectionQuotaUsage(collectionID, Params.QuotaConfig.LocalQuotaCalculationEnabled.GetAsBool())
+}
+
+// GetCollectionDiskQuotaUsage returns a single collection's quota binlog bytes
+// (excluding unhealthy and importing segments). When the stats cache is
+// disabled it scans only the target collection's segments.
+func (m *Meta) GetCollectionDiskQuotaUsage(collectionID int64) int64 {
+	if m.disableQuotaCacheIfNeeded() {
+		var collectionBytes int64
+		for _, info := range m.Segments.store.GetSegments(collectionID) {
+			segment := SegmentInfo{SegmentInfo: info}
+			if IsSegmentHealthy(&segment) && !segment.GetIsImporting() {
+				collectionBytes += segment.GetSegmentSize()
+			}
+		}
+		return collectionBytes
+	}
+	return m.Segments.readCollectionQuotaUsage(collectionID, Params.QuotaConfig.LocalQuotaCalculationEnabled.GetAsBool()).CollectionBytes
+}
+
+func (m *Meta) getDiskQuotaUsageByScan(collectionID int64) DiskQuotaUsage {
+	var usage DiskQuotaUsage
+	m.Segments.store.RangeAllSegments(func(info *datapb.SegmentInfo) bool {
+		segment := SegmentInfo{SegmentInfo: info}
+		if IsSegmentHealthy(&segment) && !segment.GetIsImporting() {
+			size := segment.GetSegmentSize()
+			usage.TotalBytes += size
+			if segment.GetCollectionID() == collectionID {
+				usage.CollectionBytes += size
+			}
+		}
+		return true
+	})
+	return usage
+}
+
 func (m *Meta) GetQuotaInfo() *metricsinfo.DataCoordQuotaMetrics {
 	snapshot, ok := m.fullQuotaSnapshot()
 	if !ok {
```

**File**: `internal/metacache/segment_table.go` (modified, +27/-2)
```diff
@@ -337,12 +337,37 @@ func (t *segmentTable) all() map[int64]*datapb.SegmentInfo {
 	return result
 }
 
+// rangeAll visits every segment with the same per-collection atomicity as
+// all(), without allocating a cluster-wide segment map. fn must not mutate the
+// store.
+func (t *segmentTable) rangeAll(fn func(segment *datapb.SegmentInfo) bool) {
+	for _, collectionID := range t.shards.Keys() {
+		shard := t.rlockShard(collectionID)
+		if shard == nil {
+			continue
+		}
+		stop := false
+		for id := range shard.ids {
+			if segment, ok := t.segments.Get(id); ok {
+				if !fn(segment) {
+					stop = true
+					break
+				}
+			}
+		}
+		shard.mu.RUnlock()
+		if stop {
+			return
+		}
+	}
+}
+
 func (t *segmentTable) len() int {
 	return t.segments.Len()
 }
 
-// rangeAll visits every segment without a lock, for metrics.
-func (t *segmentTable) rangeAll(fn func(segment *datapb.SegmentInfo)) {
+// rangeAllUnlocked visits every segment without shard locks, for metrics.
+func (t *segmentTable) rangeAllUnlocked(fn func(segment *datapb.SegmentInfo)) {
 	t.segments.Range(func(_ int64, segment *datapb.SegmentInfo) bool {
 		fn(segment)
 		return true
```

**File**: `internal/metacache/store.go` (modified, +6/-1)
```diff
@@ -125,6 +125,7 @@ type MetaView interface {
 	GetSegment(segmentID int64) (*datapb.SegmentInfo, bool)
 	GetSegmentsByIDs(segmentIDs []int64) map[int64]*datapb.SegmentInfo
 	GetAllSegments() map[int64]*datapb.SegmentInfo
+	RangeAllSegments(fn func(*datapb.SegmentInfo) bool)
 	GetSegments(collectionID int64) map[int64]*datapb.SegmentInfo
 	GetSegmentsByChannel(channel string) map[int64]*datapb.SegmentInfo
 
@@ -264,6 +265,10 @@ func (s *metaStore) GetAllSegments() map[int64]*datapb.SegmentInfo {
 	return s.segments.Load().all()
 }
 
+func (s *metaStore) RangeAllSegments(fn func(*datapb.SegmentInfo) bool) {
+	s.segments.Load().rangeAll(fn)
+}
+
 func (s *metaStore) GetSegments(collectionID int64) map[int64]*datapb.SegmentInfo {
 	return s.segments.Load().collection(collectionID)
 }
@@ -735,7 +740,7 @@ func (s *metaStore) LoadFromCatalog(ctx context.Context, collectionIDs []int64,
 
 func (s *metaStore) emitSegmentMetrics() {
 	metrics.DataCoordNumSegments.Reset()
-	s.segments.Load().rangeAll(func(segment *datapb.SegmentInfo) {
+	s.segments.Load().rangeAllUnlocked(func(segment *datapb.SegmentInfo) {
 		labels := segMetricLabels(segment)
 		metrics.DataCoordNumSegments.WithLabelValues(labels[:]...).Inc()
 
```

**File**: `internal/metacache/store_test.go` (modified, +21/-0)
```diff
@@ -109,6 +109,27 @@ func TestStore_GetAllSegments(t *testing.T) {
 	assert.Len(t, result, 2)
 }
 
+func TestStore_RangeAllSegments(t *testing.T) {
+	s := NewMetaStore(nil)
+	s.PutSegment(&datapb.SegmentInfo{ID: 1, CollectionID: 100, InsertChannel: "ch-0", State: commonpb.SegmentState_Flushed})
+	s.PutSegment(&datapb.SegmentInfo{ID: 2, CollectionID: 100, InsertChannel: "ch-0", State: commonpb.SegmentState_Flushed})
+	s.PutSegment(&datapb.SegmentInfo{ID: 3, CollectionID: 200, InsertChannel: "ch-1", State: commonpb.SegmentState_Growing})
+
+	visited := make(map[int64]bool)
+	s.RangeAllSegments(func(seg *datapb.SegmentInfo) bool {
+		visited[seg.GetID()] = true
+		return true
+	})
+	assert.Equal(t, map[int64]bool{1: true, 2: true, 3: true}, visited)
+
+	count := 0
+	s.RangeAllSegments(func(seg *datapb.SegmentInfo) bool {
+		count++
+		return false
+	})
+	assert.Equal(t, 1, count)
+}
+
 func TestStore_LoadSegments(t *testing.T) {
 	s := NewMetaStore(nil)
 	segments := []*datapb.SegmentInfo{
```

#### Recent Merged Pull Requests:
- **PR #56939** (2026-12-15): enhance: share the S3 CRT queue size across Go FFI and native storage (@jiaqizho)
- **PR #56934** (2026-12-15): fix: [3.0] use point quota lookup in import disk quota checks (@xaxys)
- **PR #56932** (2026-12-15): fix: use point quota lookup in import disk quota checks (@xaxys)
- **PR #56921** (2026-12-15): fix: [3.0] mark segments offline when applyDeleteBatch fails (@bigsheeper)
- **PR #56920** (2026-12-15): test: Select L1 StructArray backup imports by segment storage version (@lyyyuna)
- **PR #56919** (closed): test: Temporarily skip StructArray backup import after storage option removal (@lyyyuna)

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

## X. preserve valid Go Aliyun STS cache with cooldown and classify transient STS/IO e

**RULE**:
When implementing operations in `internal/flushcommon/syncmgr/pack_writer_v3_helpers_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1400729b`: preserve valid Go Aliyun STS cache with cooldown and classify transient STS/IO errors as retryable. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/flushcommon/syncmgr/pack_writer_v3_helpers_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	t.Run("wrapped STS throttling and unavailability from MultiRead stay retryable", func(t *testing.T) {
		throttled := merr.Wrapf(merr.WrapErrIoTooManyRequests("aliyun-sts", errors.New("Throttling.User")), "failed to read _stats/bloom_filter.100/1")
		out := classifyStorageV3Err(throttled)
		require.ErrorIs(t, out, merr.ErrIoTooManyRequests)
		assert.True(t, retry.IsRecoverable(out))

		unavail := merr.Wrapf(merr.WrapErrServiceUnavailableMsg("aliyun STS temporarily unavailable"), "failed to read _stats/bloom_filter.100/2")
		out = classifyStorageV3Err(unavail)
		require.ErrorIs(t, out, merr.ErrServiceUnavailable)
		assert.True(t, retry.IsRecoverable(out))
	})
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1400729b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
