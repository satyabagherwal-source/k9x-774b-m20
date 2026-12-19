# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: milvus-io/milvus Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "db05521d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T11:08:18.080Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `db05521d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T11:08:18.080Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), A (Human & Need Intelligence), F (Design Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io/milvus:

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-19T11:08:16.058Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46909 stars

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
	if n > cap(s) && capacity > n {
		out := make([]T, n, capacity)
		copy(out, s)
		return out
	}
	return append(s, make([]T, n-len(s))...)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #57120** (2026-12-18): **fix: list clients again when they resume after the info TTL**
  *Symptoms*: issue: #57117  ## Why  A client that resumes requests on its original connection after being idle longer than `proxy.connectionClientInfoTTLSeconds` never reappears in `GET /api/v1/_cluster/clients`, even though its requests succeed.  `removeLongInactiveClients` deleted the entry from the proxy connection manager. `ClientInfo` is only sent in `Connect`, and `KeepActive` only refreshes entries that still exist, so nothing could restore it until the client reconnected.  ## What changed  - `connectionManager.List()` now skips clients that have been inactive longer than the TTL, and `removeLongInactiveClients` is removed. The entry is kept, so the next request from that client refreshes `lastActiveTime` and the client is listed again with its original identifier and info. - The descriptions of `proxy.connectionCheckIntervalSeconds` and `proxy.connectionClientInfoTTLSeconds` in paramtable and `configs/milvus.yaml` match the new behavior. Keys and defaults are unchanged. - Added `TestConnectionManager_ResumeAfterTTL`.  ## Behavior changes and tradeoffs  - Inactive entries now stay in memory past the TTL. They are bounded by `proxy.maxConnectionNum` (10000 by default), checked every `proxy.connectionCheckIntervalSeconds`. That purge already removes the least recently active clients first. - The TTL is applied when the list is read, so an inactive client disappears at the TTL instead of at the next check after it. - The `client deregister` log on TTL expiry is gone. - The access log 
  **Post-Mortem & Fix Analysis**:
  > [APPROVALNOTIFIER] This PR is **NOT APPROVED**  This pull-request has been approved by: To complete the [pull request process](https://git.k8s.io/community/contributors/guide/owners.md#the-code-review-process), please assign **foxspy** after the PR has been reviewed. You can assign the PR to them by writing `/assign @foxspy` in a comment when ready.  The full list of commands accepted by this bot can be found [here](https://go.k8s.io/bot-commands?repo=milvus-io%2Fmilvus).  <details open> Needs approval from an approver in each of these files:  - **[configs/OWNERS](https://github.com/milvus-io/milvus/blob/master/configs/OWNERS)** - **[internal/proxy/OWNERS](https://github.com/milvus-io/milvus/blob/master/internal/proxy/OWNERS)** - **[pkg/util/OWNERS](https://github.com/milvus-io/milvus/blob/master/pkg/util/OWNERS)**  Approvers can indicate their approval by writing `/approve` in a comment Approvers can cancel approval by writing `/approve cancel` in a comment </details> <!-- META={"appr
  > <!-- ci-author-gate-notice-v1 --> ### CI is waiting for authorization No merged PR by this author was found in milvus-io/milvus within the last 365 days.  No child CI was started by this run. A maintainer with repository **write / maintain / admin** access, other than the PR author, can review the changes and post one standalone command:  - `/ci-rerun-approve-pr-ci`: run CI now and authorize **all subsequent commits in this PR**. - `/ci-rerun-approve-commit-ci`: run CI for **the current head when the command is processed**, without authorizing future commits.  The bot records the exact SHA and approver. Ordinary `/approve`, `/lgtm`, copied comments or manually added labels do not grant this exemption. If GitHub verification is temporarily unavailable, retry after recovery; do not interpret an API failure as a trust judgment.

- **Issue #57111** (2026-12-18): **fix: read zilliz model client config case-insensitively and make its timeouts configurable**
  *Symptoms*: issue: #57110  Depends on #57107. This branch includes its two commits; review only the last commit, e1bea8c323. I will rebase once #57107 merges.  ### Problem  `loadConfig` reads the `function.models.zilliz.*` group, but the config manager stores keys in lower case for both the file source and the etcd source. The map therefore holds `enabletls`, `certfile` and `servernameoverride`, and the camelCase lookups never match. Setting `function.models.zilliz.enableTLS: true` had no effect, and `certFile` and `serverNameOverride` were ignored. `endpoint` worked only because it is already lower case. The existing tests missed this because they call `loadConfig` with a hand-written camelCase map.  ### Changes  1. `loadConfig` lowercases the keys before reading them. 2. Three optional duration keys in the same group, in Go duration syntax such as `3s` or `500ms`:  | Key | Default | |---|---| | `function.models.zilliz.connectTimeout` | 3s | | `function.models.zilliz.keepAliveTime` | 30s | | `function.models.zilliz.keepAliveTimeout` | 10s |     A missing key keeps the default. An invalid or non-positive value also keeps the default and logs a rate-limited warning. The warning does not include the value, because the group is marked sensitive. Falling back instead of failing means a typo in operator config does not break every embedding, rerank and highlight call.  3. `GetConn` rebuilds the shared connection when any setting changes, not only the endpoint, so TLS and timeout changes take 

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

### Incident Patch 1: `d0bff87a` (2026-12-18)
**Commit Message**: fix: zilliz model client connect timeout, TLS config keys and configurable timeouts (#57107)

issue: #57085
issue: #57110

Supersedes #57086. The first commit is @LawrenceTL92's fix and test from
that PR, unchanged.

### Problems

1. **Cold-start connect failure (#57085).** `GetConn` set
`MinConnectTimeout` to `10ms` with a `100ms` backoff base delay. grpc-go
gives each connection attempt `max(MinConnectTimeout,
Backoff(attempt))`, and the first attempt's backoff is exactly
`BaseDelay`, so a cold connection had 100ms for DNS, TCP, TLS and the
HTTP/2 preface. When that took longer, grpc closed the connection and
the subchannel went to TRANSIENT_FAILURE. Embedding, Rerank and
Highlight calls do not set `WaitForReady`, so the first call failed at
once with `Unavailable: error reading server preface: ... use of closed
network connection`, even though the request had a 30s deadline.
2. **TLS settings never read (#57110).** The config manager stores keys
in lower case for both the file and the etcd source, so the
`function.models.zilliz.*` group reaches `loadConfig` as `enabletls`,
`certfile` and `servernameoverride`. `loadConfig` looked them up in
camelCase, so `enableTLS: true` had no 

**File**: `internal/util/function/models/zilliz/zilliz_client.go` (modified, +67/-21)
```diff
@@ -21,9 +21,11 @@ import (
 	"context"
 	"encoding/binary"
 	"strconv"
+	"strings"
 	"sync"
 	"time"
 
+	"golang.org/x/time/rate"
 	"google.golang.org/grpc"
 	"google.golang.org/grpc/backoff"
 	"google.golang.org/grpc/connectivity"
@@ -37,15 +39,32 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 )
 
+const (
+	// defaultConnectTimeout bounds one connection attempt: DNS, TCP, TLS and the
+	// HTTP/2 preface exchange. The model service sits across the network behind
+	// TLS, so this is far above the 200ms the internal gRPC clients use, and
+	// matches the Go SDK.
+	defaultConnectTimeout = 3 * time.Second
+	// defaultKeepAliveTime is the idle interval between keepalive pings. It stays
+	// well below cloud load balancer idle timeouts, which are minutes long.
+	defaultKeepAliveTime = 30 * time.Second
+	// defaultKeepAliveTimeout is how long to wait for a ping ack before the
+	// connection is considered dead. It matches the Go SDK and the Milvus servers.
+	defaultKeepAliveTimeout = 10 * time.Second
+)
+
 type clientConfig struct {
 	endpoint           string
 	enableTLS          bool
 	caPemPath          string
 	serverNameOverride string
 	MaxRecvMsgSize     int
 	MaxSendMsgSize     int
-	Timeout            time.Duration
-	KeepAliveTime      time.Duration
+	// ConnectTimeout bounds each connection attempt of the shared connection. It
+	// does not bound requests: each request keeps its own deadline.
+	ConnectTimeout   time.Duration
+	KeepAliveTime    time.Duration
+	KeepAliveTimeout time.Duration
 }
 
 func defaultClientConfig(endpoint string, enableTLS bool, caPemPath string, serverNameOverride string) *clientConfig {
@@ -56,8 +75,9 @@ func defaultClientConfig(endpoint string, enableTLS bool, caPemPath string, serv
 		serverNameOverride: serverNameOverride,
 		MaxRecvMsgSize:     1024 * 1024 * 100, // 100MB
 		MaxSendMsgSize:     1024 * 1024 * 100, // 100MB
-		Timeout:            10 * time.Second,
-		KeepAliveTime:      30 * time.Second,
+		ConnectTimeout:     defaultConnectTimeout,
+		KeepAliveTime:      defaultKeepAliveTime,
+		KeepAliveTimeout:   defaultKeepAliveTimeout,
 	}
 }
 
@@ -67,33 +87,63 @@ type clientManager struct {
 	config *clientConfig
 }
 
-func loadConfig(config map[string]string) (*clientConfig, error) {
+// loadConfig builds the client config from the function.models.zilliz.* group.
+// The config manager lowercases keys, so keys are matched case-insensitively.
+func loadConfig(rawConfig map[string]string) (*clientConfig, error) {
+	config := make(map[string]string, len(rawConfig))
+	for k, v := range rawConfig {
+		config[strings.ToLower(k)] = v
+	}
 	endpoint := config["endpoint"]
 	if endpoint == "" {
 		return nil, merr.WrapErrParameterInvalidMsg("zilliz client config error, lost endpoint config")
 	}
-	enableTLSStr := config["enableTLS"]
+	enableTLSStr := config["enabletls"]
 	enableTLS := false
 	if enableTLSStr != "" {
 		var err error
 		if enableTLS, err = strconv.ParseBool(enableTLSStr); err != nil {
 			return nil, merr.Wrapf(err, "zilliz client config err: enableTLS:%s is not bool", enableTLSStr)
 		}
 	}
+	var conf *clientConfig
 	if enableTLS {
-		caPemPath := config["certFile"]
-		serverNameOverride := config["serverNameOverride"]
-		return defaultClientConfig(endpoint, enableTLS, caPemPath, serverNameOverride), nil
+		conf = defaultClientConfig(endpoint, enableTLS, config["certfile"], config["servernameoverride"])
+	} else {
+		conf = defaultClientConfig(endpoint, enableTLS, "", "")
 	}
-	return defaultClientConfig(endpoint, enableTLS, "", ""), nil
+	conf.ConnectTimeout = parseDurationConfig(config, "connecttimeout", conf.ConnectTimeout)
+	conf.KeepAliveTime = parseDurationConfig(config, "keepalivetime", conf.KeepAliveTime)
+	conf.KeepAliveTimeout = parseDurationConfig(config, "keepalivetimeout", conf.KeepAliveTimeout)
+	return conf, nil
+}
+
+// parseDurationConfig reads an optional duration such as "3s" or "500ms". A
+// missing key keeps the default. An invalid or non-positive value also keeps
+// the default and logs a warning, so a typo in the operator config does not
+// fail every model call. The value is not logged: the whole group is sensitive.
+func parseDurationConfig(config map[string]string, key string, defaultValue time.Duration) time.Duration {
+	value := config[key]
+	if value == "" {
+		return defaultValue
+	}
+	d, err := time.ParseDuration(value)
+	if err != nil || d <= 0 {
+		mlog.RatedWarn(context.TODO(), rate.Every(time.Minute), "invalid zilliz model client duration config, using default",
+			mlog.String("key", key), mlog.Duration("default", defaultValue))
+		return defaultValue
+	}
+	return d
 }
 
 func (m *clientManager) GetConn(clientConf *clientConfig) (*grpc.ClientConn, error) {
 	m.mu.Lock()
 	defer m.mu.Unlock()
 
 	if m.conn != nil {
-		if clientConf.endpoint != m.config.endpoint {
+		// Rebuild on any config change, not only the endpoint, so that TLS and
+		// timeout changes take effect. Requests still on the old connection 
```

**File**: `internal/util/function/models/zilliz/zilliz_client_test.go` (modified, +223/-4)
```diff
@@ -21,16 +21,23 @@ import (
 	"encoding/binary"
 	"fmt"
 	"net"
+	"os"
+	"path/filepath"
+	"sync"
+	"sync/atomic"
 	"testing"
 	"time"
 
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
 	"google.golang.org/grpc"
+	"google.golang.org/grpc/connectivity"
 	"google.golang.org/grpc/credentials/insecure"
+	_ "google.golang.org/grpc/encoding/gzip"
 	"google.golang.org/grpc/metadata"
 	"google.golang.org/grpc/test/bufconn"
 
+	"github.com/milvus-io/milvus/pkg/v3/config"
 	"github.com/milvus-io/milvus/pkg/v3/proto/modelservicepb"
 	"github.com/milvus-io/milvus/pkg/v3/util/merr"
 )
@@ -97,8 +104,9 @@ func TestLoadConfig(t *testing.T) {
 				serverNameOverride: "",
 				MaxRecvMsgSize:     1024 * 1024 * 100,
 				MaxSendMsgSize:     1024 * 1024 * 100,
-				Timeout:            10 * time.Second,
+				ConnectTimeout:     3 * time.Second,
 				KeepAliveTime:      30 * time.Second,
+				KeepAliveTimeout:   10 * time.Second,
 			},
 		},
 		{
@@ -117,8 +125,9 @@ func TestLoadConfig(t *testing.T) {
 				serverNameOverride: "example.com",
 				MaxRecvMsgSize:     1024 * 1024 * 100,
 				MaxSendMsgSize:     1024 * 1024 * 100,
-				Timeout:            10 * time.Second,
+				ConnectTimeout:     3 * time.Second,
 				KeepAliveTime:      30 * time.Second,
+				KeepAliveTimeout:   10 * time.Second,
 			},
 		},
 		{
@@ -150,8 +159,67 @@ func TestLoadConfig(t *testing.T) {
 				serverNameOverride: "",
 				MaxRecvMsgSize:     1024 * 1024 * 100,
 				MaxSendMsgSize:     1024 * 1024 * 100,
-				Timeout:            10 * time.Second,
+				ConnectTimeout:     3 * time.Second,
 				KeepAliveTime:      30 * time.Second,
+				KeepAliveTimeout:   10 * time.Second,
+			},
+		},
+		{
+			// The config manager delivers keys in lower case.
+			name: "lowercase keys",
+			config: map[string]string{
+				"endpoint":           "localhost:8080",
+				"enabletls":          "true",
+				"certfile":           "/path/to/cert.pem",
+				"servernameoverride": "example.com",
+			},
+			expectError: false,
+			expected: &clientConfig{
+				endpoint:           "localhost:8080",
+				enableTLS:          true,
+				caPemPath:          "/path/to/cert.pem",
+				serverNameOverride: "example.com",
+				MaxRecvMsgSize:     1024 * 1024 * 100,
+				MaxSendMsgSize:     1024 * 1024 * 100,
+				ConnectTimeout:     3 * time.Second,
+				KeepAliveTime:      30 * time.Second,
+				KeepAliveTimeout:   10 * time.Second,
+			},
+		},
+		{
+			name: "custom timeouts",
+			config: map[string]string{
+				"endpoint":         "localhost:8080",
+				"connectTimeout":   "500ms",
+				"keepAliveTime":    "1m",
+				"keepAliveTimeout": "5s",
+			},
+			expectError: false,
+			expected: &clientConfig{
+				endpoint:         "localhost:8080",
+				MaxRecvMsgSize:   1024 * 1024 * 100,
+				MaxSendMsgSize:   1024 * 1024 * 100,
+				ConnectTimeout:   500 * time.Millisecond,
+				KeepAliveTime:    time.Minute,
+				KeepAliveTimeout: 5 * time.Second,
+			},
+		},
+		{
+			name: "invalid timeouts keep defaults",
+			config: map[string]string{
+				"endpoint":         "localhost:8080",
+				"connectTimeout":   "abc",
+				"keepAliveTime":    "-1s",
+				"keepAliveTimeout": "0s",
+			},
+			expectError: false,
+			expected: &clientConfig{
+				endpoint:         "localhost:8080",
+				MaxRecvMsgSize:   1024 * 1024 * 100,
+				MaxSendMsgSize:   1024 * 1024 * 100,
+				ConnectTimeout:   3 * time.Second,
+				KeepAliveTime:    30 * time.Second,
+				KeepAliveTimeout: 10 * time.Second,
 			},
 		},
 	}
@@ -169,6 +237,65 @@ func TestLoadConfig(t *testing.T) {
 	}
 }
 
+// TestLoadConfig_FromConfigFile reads a milvus.yaml the way the
+// function.models.zilliz.* ParamGroup does. The config manager returns the
+// keys lowercased, so camelCase lookups would miss them.
+func TestLoadConfig_FromConfigFile(t *testing.T) {
+	yamlPath := filepath.Join(t.TempDir(), "milvus.yaml")
+	yaml := `function:
+  models:
+    zilliz:
+      endpoint: localhost:8080
+      enableTLS: true
+      certFile: /path/to/cert.pem
+      serverNameOverride: example.com
+      connectTimeout: 5s
+`
+	require.NoError(t, os.WriteFile(yamlPath, []byte(yaml), 0o600))
+	mgr := config.NewManager()
+	require.NoError(t, mgr.AddSource(config.NewFileSource(&config.FileInfo{Files: []string{yamlPath}})))
+
+	prefix := "function.models.zilliz."
+	conf, err := loadConfig(mgr.GetEffectiveBy(config.WithPrefix(prefix), config.RemovePrefix(prefix)))
+	require.NoError(t, err)
+	assert.True(t, conf.enableTLS)
+	assert.Equal(t, "/path/to/cert.pem", conf.caPemPath)
+	assert.Equal(t, "example.com", conf.serverNameOverride)
+	assert.Equal(t, 5*time.Second, conf.ConnectTimeout)
+	assert.Equal(t, defaultKeepAliveTime, conf.KeepAliveTime)
+	assert.Equal(t, defaultKeepAliveTimeout, conf.KeepAliveTimeout)
+}
+
+func TestClientManager_GetConn_RebuildOnConfigChange(t *testing.T) {
+	lis, err := net.Listen("tcp", "127.0.0.1:0")
+	require.NoError(t, err)
+	s := grpc.NewServer()
+	defer s.Stop()
+	go func() {
+		_ = s.Serve(lis
```

---

### Incident Patch 2: `a5d4b282` (2026-12-18)
**Commit Message**: enhance: Use system OpenSSL libraries and FIPS provider in Linux builds (#56805)

Related to #55082 and the [image builder request on
#56110](https://github.com/milvus-io/milvus/pull/56110#issuecomment-7207476759).

Linux image builders can select their distribution's OpenSSL 3 libraries
with `WITH_SSL=system`. With `MILVUS_FIPS_ENABLED=ON`, they also supply
the OpenSSL provider and integrity configuration. This builds on #57065
and keeps its separate s2n backend for S3 CRT.

| Build options | Native OpenSSL | FIPS provider | S3 CRT |
| --- | --- | --- | --- |
| Defaults | Conan 3.3.2 | Off | Standard s2n |
| `MILVUS_FIPS_ENABLED=ON` | Conan 3.3.2 | Bundled 3.1.2 | s2n with
private AWS-LC FIPS 4.0.0 |
| `WITH_SSL=system` | System 3.x | Off | Standard s2n |
| Both | System 3.x | System provider | Prebuilt s2n with private AWS-LC
FIPS |

## Building a system FIPS image

Start with a clean Linux build tree, `pkg-config` and the OpenSSL 3
development package. Install a compatible FIPS s2n library and headers
under `/usr` or specify a prefix as shown below.

```sh
make install WITH_SSL=system MILVUS_FIPS_ENABLED=ON \
    CONAN_EXTRA="-c:h user.s2n:prebuilt=/opt/s2n-fips"
```

The [publi

**File**: `DEVELOPMENT.md` (modified, +6/-0)
```diff
@@ -44,6 +44,12 @@ make
 
 The compiled binary will be at `bin/milvus`.
 
+On Linux, use `make install WITH_SSL=system` in a fresh build tree to use
+the distribution's OpenSSL 3 development package and shared libraries.
+If you also set `MILVUS_FIPS_ENABLED=ON`, supply a prebuilt s2n with private
+AWS-LC FIPS and its headers on the build host, plus the OpenSSL FIPS provider
+in the runtime image. See [System OpenSSL on Linux](docs/design-docs/design_docs/20261126-openssl-fips-provider.md#system-openssl-on-linux).
+
 ## Building Milvus with Docker
 
 Our official Milvus versions are releases as Docker images. To build Milvus Docker on your own, please follow [these instructions](https://github.com/milvus-io/milvus/blob/master/build/README.md).
```

**File**: `Makefile` (modified, +35/-9)
```diff
@@ -179,24 +179,38 @@ ifneq ($(filter ON on TRUE True true 1,$(WITH_GPU)),)
     endif
 endif
 
+ifneq ($(WITH_SSL),)
+ifneq ($(WITH_SSL)/$(OS),system/Linux)
+$(error WITH_SSL accepts system on Linux or can be left unset)
+endif
+# cgo uses the same OpenSSL prefix as the native dependency graph.
+system_openssl_dir := $(PWD)/cmake_build/conan/system-openssl
+override CGO_CPPFLAGS := -DMILVUS_SYSTEM_OPENSSL -I$(system_openssl_dir)/include $(CGO_CPPFLAGS)
+override CGO_LDFLAGS := -L$(system_openssl_dir)/lib $(CGO_LDFLAGS)
+export CGO_CPPFLAGS CGO_LDFLAGS
+endif
+
 # All Go artifacts loaded into the same process must use the same snapshot.
 # Go 1.26.10 resolves v1.0.0 to the certified v1.0.0-c2097c7c (CMVP #5247).
 override GO_FIPS_SNAPSHOT := v1.0.0
+override fips_build_tag := $(if $(filter ON,$(MILVUS_FIPS_ENABLED)),milvus_fips)
 ifeq ($(MILVUS_FIPS_ENABLED),ON)
 ifneq ($(filter rpm,$(MAKECMDGOALS)),)
 $(error MILVUS_FIPS_ENABLED=ON requires the Milvus container layout and is not supported by make rpm)
-endif
-ifneq ($(findstring ',$(MILVUS_GO_BUILD_TAGS))$(findstring ",$(MILVUS_GO_BUILD_TAGS)),)
-$(error FIPS build tags must not contain literal quote characters)
 endif
 	override GOFIPS140 := $(GO_FIPS_SNAPSHOT)
 	export GOFIPS140
-	# Normalize custom tags and use Conan's librdkafka in FIPS builds.
+endif
+ifneq ($(strip $(fips_build_tag) $(WITH_SSL)),)
+ifneq ($(findstring ',$(MILVUS_GO_BUILD_TAGS))$(findstring ",$(MILVUS_GO_BUILD_TAGS)),)
+$(error Go build tags must not contain literal quote characters)
+endif
+	# The static Kafka client embeds its own OpenSSL. Use the shared librdkafka.
 	empty :=
 	space := $(empty) $(empty)
 	comma := ,
-	fips_go_tags := $(subst $(comma), ,$(MILVUS_GO_BUILD_TAGS)$(asan_go_tag)$(cuda_go_tag))
-	override MILVUS_GO_BUILD_TAGS := $(subst $(space),$(comma),$(strip dynamic $(filter-out dynamic milvus_fips,$(fips_go_tags)) milvus_fips))
+	native_go_tags := $(subst $(comma), ,$(MILVUS_GO_BUILD_TAGS)$(asan_go_tag)$(cuda_go_tag))
+	override MILVUS_GO_BUILD_TAGS := $(subst $(space),$(comma),$(strip dynamic $(filter-out dynamic $(fips_build_tag),$(native_go_tags)) $(fips_build_tag)))
 else
 	MILVUS_GO_BUILD_TAGS := $(MILVUS_GO_BUILD_TAGS)$(asan_go_tag)$(cuda_go_tag)
 endif
@@ -227,7 +241,10 @@ ifeq (${ENABLE_AZURE}, false)
 endif
 
 milvus: build-cpp print-build-info build-go build-pyudf-runtime-wheel
-ifeq ($(MILVUS_FIPS_ENABLED),ON)
+ifneq ($(MAKECMDGOALS),build-go)
+build-go: | $(if $(WITH_SSL),build-cpp)
+endif
+ifeq ($(MILVUS_FIPS_ENABLED)/$(WITH_SSL),ON/)
 milvus: build-fips-provider
 
 .PHONY: build-fips-provider
@@ -241,8 +258,12 @@ print-fips-go-module:
 	@printf '%s\n' "$$GOFIPS140"
 
 build-go:
+ifeq ($(WITH_SSL),system)
+	@test -f "$(system_openssl_dir)/lib/libssl.so" && test -f "$(system_openssl_dir)/lib/libcrypto.so" || \
+		{ echo "Run make build-cpp WITH_SSL=system with the OpenSSL 3 development package installed" >&2; exit 1; }
+endif
 	@echo "Building Milvus ..."
-	@source $(PWD)/scripts/setenv.sh && \
+	@source $(PWD)/scripts/setenv.sh --build && \
 		mkdir -p $(INSTALL_PATH) && go env -w CGO_ENABLED="1" && \
 		CGO_LDFLAGS="$(CGO_LDFLAGS)" CGO_CFLAGS="$(CGO_CFLAGS)" CGO_CXXFLAGS="$(CGO_CXXFLAGS)" GO111MODULE=on $(GO) build $(SERVER_COVERAGE_GO_FLAGS) -pgo=$(PGO_PATH)/default.pgo -ldflags="$(TSAN_GO_LDFLAGS) $(SONIC_PLUGIN_SYNC_LDFLAG) -r $${RPATH} -X '$(OBJPREFIX).BuildTags=$(BUILD_TAGS)' -X '$(OBJPREFIX).BuildTime=$(BUILD_TIME)' -X '$(OBJPREFIX).GitCommit=$(GIT_COMMIT)' -X '$(OBJPREFIX).GoVersion=$(GO_VERSION)' -X '$(OBJPREFIX).MilvusVersion=$(MILVUS_VERSION)'" \
 		-tags "$(MILVUS_GO_BUILD_TAGS)" -o $(INSTALL_PATH)/milvus $(PWD)/cmd/main.go 1>/dev/null
@@ -363,6 +384,11 @@ verifiers: build-cpp getdeps cppcheck rustcheck fmt static-check
 ifeq ($(OS),Linux)
 	@echo "Compiling and linking the FIPS package tests"
 	@cd pkg && CGO_ENABLED=1 GOFIPS140=$(GO_FIPS_SNAPSHOT) $(GO) test -tags=milvus_fips -c -o /dev/null ./util/fips
+	@if pkg-config --exists 'libssl >= 3' 'libssl < 4'; then \
+		bash "$(PWD)/scripts/test_system_openssl_build.sh" && \
+		cd pkg && CGO_ENABLED=1 CGO_CPPFLAGS="-DMILVUS_SYSTEM_OPENSSL $(CGO_CPPFLAGS)" GOFIPS140=$(GO_FIPS_SNAPSHOT) \
+			$(GO) test -tags=milvus_fips -count=1 ./util/fips; \
+	else echo "Skipping system OpenSSL test: Linux OpenSSL 3 development package unavailable"; fi
 endif
 
 # Build various components locally.
@@ -707,7 +733,7 @@ rpm: install
 	@cp -r lib ~/rpmbuild/BUILD/
 	@cp -r configs ~/rpmbuild/BUILD/
 	@cp -r build/rpm/services ~/rpmbuild/BUILD/
-	@QA_RPATHS="$$[ 0x001|0x0002|0x0020 ]" rpmbuild $(if $(wildcard $(LIBRARY_PATH)/libsvs_runtime.so),--with,--without) svs -ba ./build/rpm/milvus.spec
+	@QA_RPATHS="$$[ 0x001|0x0002|0x0020 ]" rpmbuild $(if $(filter system,$(WITH_SSL)),--with system_openssl) $(if $(wildcard $(LIBRARY_PATH)/libsvs_runtime.so),--with,--without) svs -ba ./build/rpm/milvus.spec
 
 generate-mockery-types: getdeps
 	# MixCoord
```

**File**: `build/deb/build_deb.sh` (modified, +1/-1)
```diff
@@ -1,6 +1,6 @@
 #!/bin/bash
 
-if [[ -e /milvus/configs/ssl/fipsmodule-validated.cnf ]]; then
+if [[ -e /milvus/configs/ssl/fipsmodule-validated.cnf || -e /milvus/lib/milvus-system-fips ]]; then
     echo "FIPS requires the Milvus container layout and is unavailable for Debian packages" >&2
     exit 1
 fi
```

**File**: `build/docker/builder/cpu/amazonlinux2023/Dockerfile` (modified, +1/-1)
```diff
@@ -17,7 +17,7 @@ ARG TARGETARCH
 
 RUN dnf install -y wget g++ gcc gcc-gfortran gdb libatomic libstdc++-static ninja-build git make zip unzip tar which \
     autoconf automake perl-FindBin texinfo \
-    pkg-config libuuid-devel libaio perl-IPC-Cmd perl-Digest-SHA libasan tzdata && \
+    pkg-config openssl-devel libuuid-devel libaio perl-IPC-Cmd perl-Digest-SHA libasan tzdata && \
     rm -rf /var/cache/yum/*
 
 COPY --from=uv /uv /usr/local/bin/uv
```

**File**: `build/docker/builder/cpu/rockylinux9/Dockerfile` (modified, +1/-1)
```diff
@@ -22,7 +22,7 @@ RUN dnf install -y dnf-plugins-core epel-release && \
     dnf install -y \
         wget g++ gcc gcc-gfortran gdb libatomic libstdc++-static ninja-build git make zip unzip tar which \
         autoconf automake perl-FindBin texinfo ccache \
-        pkg-config libuuid-devel libaio libaio-devel perl-IPC-Cmd perl-Digest-SHA \
+        pkg-config openssl-devel libuuid-devel libaio libaio-devel perl-IPC-Cmd perl-Digest-SHA \
         libasan tzdata libtool && \
     rm -rf /var/cache/dnf/*
 
```

**File**: `build/docker/milvus/amazonlinux2023/Dockerfile` (modified, +16/-8)
```diff
@@ -25,8 +25,8 @@ ENV UV_PYTHON_INSTALL_DIR=/opt/uv/python
 ENV UV_PYTHON_BIN_DIR=/usr/local/bin
 ENV PYTHON=python3.12
 
-RUN yum install -y wget libgomp libaio libatomic tzdata && \
-    yum upgrade -y openssl openssl-libs curl tar zlib glibc && \
+RUN yum install -y wget libgomp libaio libatomic tzdata openssl shadow-utils && \
+    yum upgrade -y openssl-libs curl tar zlib glibc && \
     rm -rf /var/cache/yum/*
 
 RUN uv --no-cache python install 3.12.13 && \
@@ -61,14 +61,22 @@ ENV MALLOC_CONF=background_thread:true
 ENV OPENBLAS_NUM_THREADS=1
 ENV OPENSSL_MODULES=/milvus/lib/ossl-modules
 
-# FIPS builds ship a configuration generated by the matching OpenSSL tool.
-# Generate fipsmodule.cnf here for ordinary builds.
-# FIPS activation is handled programmatically at startup — no OPENSSL_CONF needed.
+# Use the distribution's module directory with system OpenSSL. Only bundled
+# builds ship providers, with a precomputed integrity file for FIPS builds.
 USER milvus:milvus
-RUN if [ -e /milvus/configs/ssl/fipsmodule-validated.cnf ]; then \
-        test -s /milvus/configs/ssl/fipsmodule-validated.cnf && test -s /milvus/lib/ossl-modules/fips.so; \
+RUN if [ -e /milvus/lib/libcrypto.so.3 ]; then \
+        test -e /milvus/lib/libssl.so.3 && test ! -e /milvus/lib/milvus-system-fips && \
+        if [ -e /milvus/configs/ssl/fipsmodule-validated.cnf ]; then \
+            test -s /milvus/configs/ssl/fipsmodule-validated.cnf && test -s /milvus/lib/ossl-modules/fips.so; \
+        else \
+            openssl fipsinstall -out /milvus/configs/ssl/fipsmodule.cnf -module /milvus/lib/ossl-modules/fips.so; \
+        fi; \
     else \
-        openssl fipsinstall -out /milvus/configs/ssl/fipsmodule.cnf -module /milvus/lib/ossl-modules/fips.so; \
+        test ! -e /milvus/lib/libssl.so.3 && test ! -e /milvus/lib/ossl-modules && \
+        deps=$(LC_ALL=C ldd /milvus/bin/milvus 2>&1) && \
+        echo "$deps" | awk '/lib(ssl|crypto)\.so\.3 => \// {n++} /OPENSSL_.*not found/ {print; bad=1} END {exit n != 2 || bad}' && \
+        { test ! -e /milvus/lib/milvus-system-fips || echo "$deps" | grep -F 'libs2n.so.1 => /milvus/lib/libs2n.so.1 '; } && \
+        ln -s "$(openssl info -modulesdir)" /milvus/lib/ossl-modules; \
     fi
 
 # protobuf 5.x RepeatedField adds container annotations that trigger ASAN
```

**File**: `build/docker/milvus/gpu/ubuntu22.04/Dockerfile` (modified, +14/-6)
```diff
@@ -53,14 +53,22 @@ ENV MALLOC_CONF=background_thread:true
 ENV OPENBLAS_NUM_THREADS=1
 ENV OPENSSL_MODULES=/milvus/lib/ossl-modules
 
-# FIPS builds ship a configuration generated by the matching OpenSSL tool.
-# Generate fipsmodule.cnf here for ordinary builds.
-# FIPS activation is handled programmatically at startup — no OPENSSL_CONF needed.
+# Use the distribution's module directory with system OpenSSL. Only bundled
+# builds ship providers, with a precomputed integrity file for FIPS builds.
 USER milvus:milvus
-RUN if [ -e /milvus/configs/ssl/fipsmodule-validated.cnf ]; then \
-        test -s /milvus/configs/ssl/fipsmodule-validated.cnf && test -s /milvus/lib/ossl-modules/fips.so; \
+RUN if [ -e /milvus/lib/libcrypto.so.3 ]; then \
+        test -e /milvus/lib/libssl.so.3 && test ! -e /milvus/lib/milvus-system-fips && \
+        if [ -e /milvus/configs/ssl/fipsmodule-validated.cnf ]; then \
+            test -s /milvus/configs/ssl/fipsmodule-validated.cnf && test -s /milvus/lib/ossl-modules/fips.so; \
+        else \
+            openssl fipsinstall -out /milvus/configs/ssl/fipsmodule.cnf -module /milvus/lib/ossl-modules/fips.so; \
+        fi; \
     else \
-        openssl fipsinstall -out /milvus/configs/ssl/fipsmodule.cnf -module /milvus/lib/ossl-modules/fips.so; \
+        test ! -e /milvus/lib/libssl.so.3 && test ! -e /milvus/lib/ossl-modules && \
+        deps=$(LC_ALL=C ldd /milvus/bin/milvus 2>&1) && \
+        echo "$deps" | awk '/lib(ssl|crypto)\.so\.3 => \// {n++} /OPENSSL_.*not found/ {print; bad=1} END {exit n != 2 || bad}' && \
+        { test ! -e /milvus/lib/milvus-system-fips || echo "$deps" | grep -F 'libs2n.so.1 => /milvus/lib/libs2n.so.1 '; } && \
+        ln -s "$(openssl info -modulesdir)" /milvus/lib/ossl-modules; \
     fi
 
 # Run as milvus by default; downstream images may select another user at build time.
```

**File**: `build/docker/milvus/rockylinux9/Dockerfile` (modified, +14/-6)
```diff
@@ -63,14 +63,22 @@ ENV MALLOC_CONF=background_thread:true
 ENV OPENBLAS_NUM_THREADS=1
 ENV OPENSSL_MODULES=/milvus/lib/ossl-modules
 
-# FIPS builds ship a configuration generated by the matching OpenSSL tool.
-# Generate fipsmodule.cnf here for ordinary builds.
-# FIPS activation is handled programmatically at startup — no OPENSSL_CONF needed.
+# Use the distribution's module directory with system OpenSSL. Only bundled
+# builds ship providers, with a precomputed integrity file for FIPS builds.
 USER milvus:milvus
-RUN if [ -e /milvus/configs/ssl/fipsmodule-validated.cnf ]; then \
-        test -s /milvus/configs/ssl/fipsmodule-validated.cnf && test -s /milvus/lib/ossl-modules/fips.so; \
+RUN if [ -e /milvus/lib/libcrypto.so.3 ]; then \
+        test -e /milvus/lib/libssl.so.3 && test ! -e /milvus/lib/milvus-system-fips && \
+        if [ -e /milvus/configs/ssl/fipsmodule-validated.cnf ]; then \
+            test -s /milvus/configs/ssl/fipsmodule-validated.cnf && test -s /milvus/lib/ossl-modules/fips.so; \
+        else \
+            openssl fipsinstall -out /milvus/configs/ssl/fipsmodule.cnf -module /milvus/lib/ossl-modules/fips.so; \
+        fi; \
     else \
-        openssl fipsinstall -out /milvus/configs/ssl/fipsmodule.cnf -module /milvus/lib/ossl-modules/fips.so; \
+        test ! -e /milvus/lib/libssl.so.3 && test ! -e /milvus/lib/ossl-modules && \
+        deps=$(LC_ALL=C ldd /milvus/bin/milvus 2>&1) && \
+        echo "$deps" | awk '/lib(ssl|crypto)\.so\.3 => \// {n++} /OPENSSL_.*not found/ {print; bad=1} END {exit n != 2 || bad}' && \
+        { test ! -e /milvus/lib/milvus-system-fips || echo "$deps" | grep -F 'libs2n.so.1 => /milvus/lib/libs2n.so.1 '; } && \
+        ln -s "$(openssl info -modulesdir)" /milvus/lib/ossl-modules; \
     fi
 
 # protobuf 5.x RepeatedField adds container annotations that trigger ASAN
```

---

### Incident Patch 3: `28516b6a` (2026-12-18)
**Commit Message**: fix: fail fast when Flush response misses the collection map entries (#56731)

issue: #56730

## Summary

`Client.Flush` builds the `FlushTask` with plain Go map lookups over the
response maps:

```go
segmentIDs:   resp.GetCollSegIDs()[collectionName].GetData(),
flusheSegIDs: resp.GetFlushCollSegIDs()[collectionName].GetData(),
flushTs:      resp.GetCollFlushTs()[collectionName],
```

If a successful Flush response misses the requested collection in
`CollSegIDs` / `FlushCollSegIDs` / `CollFlushTs`, the zero-value
fallbacks silently produce empty segment IDs and `flushTs == 0`. `Await`
then polls `GetFlushState` with nothing to watch; the server reports
`flushed=true` immediately for empty segment IDs plus `flushTs 0`
(`internal/datacoord/services.go` `GetFlushState`), so the caller
receives a successful flush for data that was never flushed.

## Change

Before constructing the `FlushTask`, verify each map contains an entry
for the requested collection; otherwise return an error naming the
missing entry (fail fast instead of a fabricated flush guarantee).

## Test

New suite case `TestFlush/response missing collection map entries`:
- feeds a healthy `FlushResponse` with empty respon

**File**: `client/internal/merr/merr.go` (modified, +12/-0)
```diff
@@ -312,6 +312,18 @@ func WrapErrServiceInternal(reason string, messages ...string) error {
 	return cloneWithMessage(ErrServiceInternal, message)
 }
 
+// WrapErrServiceInternalMsg formats the reason with fmt.Sprintf, unlike
+// WrapErrServiceInternal which appends the reason verbatim. With no args the
+// format is used verbatim, so a '%' in dynamic content is not misinterpreted
+// as a printf verb.
+func WrapErrServiceInternalMsg(format string, args ...any) error {
+	message := ErrServiceInternal.message + ": " + format
+	if len(args) > 0 {
+		message = fmt.Sprintf(message, args...)
+	}
+	return cloneWithMessage(ErrServiceInternal, message)
+}
+
 func WrapErrServiceUnimplemented(reason string, messages ...string) error {
 	return withDetails(ErrServiceUnimplemented, "reason", reason, messages...)
 }
```

**File**: `client/milvusclient/maintenance.go` (modified, +16/-0)
```diff
@@ -376,6 +376,22 @@ func (c *Client) Flush(ctx context.Context, option FlushOption, callOptions ...g
 			return err
 		}
 
+		// A successful Flush response must carry an entry per requested
+		// collection. If the collection is missing, the zero-value fallbacks
+		// (empty segment IDs, flushTs == 0) would make Await poll GetFlushState
+		// with nothing to watch; the server then reports flushed immediately,
+		// fabricating a flush guarantee for data that was never flushed. Fail
+		// fast instead of silently degrading the wait.
+		if _, ok := resp.GetCollSegIDs()[collectionName]; !ok {
+			return merr.WrapErrServiceInternalMsg("flush response missing segment IDs entry for collection %s", collectionName)
+		}
+		if _, ok := resp.GetFlushCollSegIDs()[collectionName]; !ok {
+			return merr.WrapErrServiceInternalMsg("flush response missing flushed segment IDs entry for collection %s", collectionName)
+		}
+		if _, ok := resp.GetCollFlushTs()[collectionName]; !ok {
+			return merr.WrapErrServiceInternalMsg("flush response missing flush timestamp entry for collection %s", collectionName)
+		}
+
 		task = &FlushTask{
 			client:             c,
 			collectionName:     collectionName,
```

**File**: `client/milvusclient/maintenance_test.go` (modified, +42/-0)
```diff
@@ -265,6 +265,9 @@ func (s *MaintenanceSuite) TestFlush() {
 				CollSegIDs: map[string]*schemapb.LongArray{
 					collectionName: {Data: []int64{1, 2, 3}},
 				},
+				FlushCollSegIDs: map[string]*schemapb.LongArray{
+					collectionName: {Data: []int64{1}},
+				},
 				CollFlushTs: map[string]uint64{collectionName: 321},
 			}, nil
 		}).Once()
@@ -304,6 +307,45 @@ func (s *MaintenanceSuite) TestFlush() {
 		}
 	})
 
+	// A healthy Flush response that is missing the collection keys in
+	// CollSegIDs/FlushCollSegIDs/CollFlushTs must not silently degrade to an
+	// empty watch list (no segment IDs, flushTs == 0): that would make Await
+	// poll GetFlushState with nothing to watch and the server would report
+	// flushed immediately, fabricating a flush guarantee for data that was
+	// never flushed. Flush must fail fast instead.
+	s.Run("response missing collection map entries", func() {
+		collectionName := fmt.Sprintf("coll_%s", s.randString(6))
+
+		s.mock.EXPECT().Flush(mock.Anything, mock.Anything).RunAndReturn(func(ctx context.Context, fr *milvuspb.FlushRequest) (*milvuspb.FlushResponse, error) {
+			return &milvuspb.FlushResponse{
+				Status: merr.Success(),
+				// healthy status, but maps do not contain the collection
+				CollSegIDs:      map[string]*schemapb.LongArray{},
+				FlushCollSegIDs: map[string]*schemapb.LongArray{},
+				CollFlushTs:     map[string]uint64{},
+			}, nil
+		}).Once()
+
+		// GetFlushState must never be reached: register an expectation that
+		// fails the test if Await polls it. The deferred Unset scopes the
+		// expectation to this subtest — s.mock is shared across the suite, so
+		// a lingering fail-if-invoked expectation would break later tests.
+		// Save the call and defer Unset on the saved instance: a deferred
+		// s.mock.EXPECT() chain would register a fresh bare expectation at
+		// defer-statement evaluation time, relying on Unset's remove-all
+		// matching semantics to clean it up.
+		getFlushStateCall := s.mock.EXPECT().GetFlushState(mock.Anything, mock.Anything).
+			RunAndReturn(func(ctx context.Context, gfsr *milvuspb.GetFlushStateRequest) (*milvuspb.GetFlushStateResponse, error) {
+				s.FailNow("GetFlushState should not be called when Flush response misses the collection map entries")
+				return nil, nil
+			}).Maybe()
+		defer getFlushStateCall.Unset()
+
+		_, err := s.client.Flush(ctx, NewFlushOption(collectionName))
+		s.Error(err)
+		s.ErrorContains(err, collectionName)
+	})
+
 	s.Run("failure", func() {
 		collectionName := fmt.Sprintf("coll_%s", s.randString(6))
 
```

#### Recent Merged Pull Requests:
- **PR #57120** (closed): fix: list clients again when they resume after the info TTL (@AyusK4)
- **PR #57111** (closed): fix: read zilliz model client config case-insensitively and make its timeouts configurable (@xiaofan-luan)
- **PR #57107** (2026-12-18): fix: zilliz model client connect timeout, TLS config keys and configurable timeouts (@xiaofan-luan)
- **PR #57104** (2026-12-18): enhance: [cp3.0] replace shared CGO Future cancellation monitoring with context callbacks (@sijie-ni-0214)
- **PR #57101** (2026-12-18): enhance: use merr.Combine in import v3 failedHandler and gate CMEK import test stages (@xaxys)
- **PR #57097** (2026-12-18): enhance: [3.0] parallelize import v3 checker and add event-driven dispatch (@xaxys)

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

## X. zilliz model client connect timeout, TLS config keys and configurable timeouts

**RULE**:
When implementing operations in `internal/util/function/models/zilliz/zilliz_client.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `d0bff87a`: zilliz model client connect timeout, TLS config keys and configurable timeouts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/util/function/models/zilliz/zilliz_client.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"strings"
	"golang.org/x/time/rate"
const (
	// defaultConnectTimeout bounds one connection attempt: DNS, TCP, TLS and the
	// HTTP/2 preface exchange. The model service sits across the network behind
	// TLS, so this is far above the 200ms the internal gRPC clients use, and
	// matches the Go SDK.
	defaultConnectTimeout = 3 * time.Second
	// defaultKeepAliveTime is the idle interval between keepalive pings. It stays
	// well below cloud load balancer idle timeouts, which are minutes long.
	defaultKeepAliveTime = 30 * time.Second
	// defaultKeepAliveTimeout is how long to wait for a ping ack before the
	// connection is considered dead. It matches the Go SDK and the Milvus servers.
	defaultKeepAliveTimeout = 10 * time.Second
)

	// ConnectTimeout bounds each connection attempt of the shared connection. It
	// does not bound requests: each request keeps its own deadline.
	ConnectTimeout   time.Duration
	KeepAliveTime    time.Duration
	KeepAliveTimeout time.Duration
		ConnectTimeout:     defaultConnectTimeout,
		KeepAliveTime:      defaultKeepAliveTime,
		KeepAliveTimeout:   defaultKeepAliveTimeout,
// loadConfig builds the client config from the function.models.zilliz.* group.
// T
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	Timeout            time.Duration
	KeepAliveTime      time.Duration
		Timeout:            10 * time.Second,
		KeepAliveTime:      30 * time.Second,
func loadConfig(config map[string]string) (*clientConfig, error) {
	enableTLSStr := config["enableTLS"]
		caPemPath := config["certFile"]
		serverNameOverride := config["serverNameOverride"]
		return defaultClientConfig(endpoint, enableTLS, caPemPath, serverNameOverride), nil
	return defaultClientConfig(endpoint, enableTLS, "", ""), nil
		if clientConf.endpoint != m.config.endpoint {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `d0bff87a` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
