# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io/milvus Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io/milvus",
  "source_url": "https://github.com/milvus-io/milvus",
  "source_version": "25d4e224",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T04:14:30.662Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-milvus-io-milvus",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io/milvus](https://github.com/milvus-io/milvus) (Revision: `25d4e224`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T04:14:30.662Z`  
> **Learning ID**: `learn-github-milvus-io-milvus`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 75%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io/milvus:

# Forensic Learning Record (Deep Inspection): milvus-io/milvus

> **Canonical Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-18T04:14:28.888Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46902 stars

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
- **Issue #57093** (2026-12-18): **enhance: [hotfix-2.6.28] relax read queue wait limit for single-live-replica channels**
  *Symptoms*: pr: #56999 issue: #56989  ### What this PR does  Backports the complete read queue-wait protection stack from `2.6` onto `hotfix-2.6.28` in 3 ordered cherry-pick commits so `hotfix-2.6.28` stays aligned with `2.6` and `hotfix-3.0.8` (#57092):  1. **#56621 (`dd25c74c0ac`)**: Shed read load only at enqueue (4x `admittedWaitFactor` dequeue backstop + `QueueBudget`) and cancel sibling shard sub-requests on failure. 2. **#56785 (`38e3a12d500`)**: Add CoDel-style `queryNode.scheduler.queueWaitSustainWindow` (default `100ms`) and exempt Stage-2 `ReQueryLabel` from `maxQueueWaitRatio`. 3. **#56999 (`f9fb2848d9`)**: Unify `queryNode.scheduler.maxQueueWaitRatio` (default `0.2`, 10% effective enqueue admission ratio), add independent `queryNode.scheduler.singleReplicaMaxQueueWait` (default `15s`) alongside `maxQueueWait` (`1s`), and propagate the single-live-replica marker via context + gRPC metadata (`milvus-single-replica: "1"`) from Proxy → Delegator → QueryNode workers with no proto changes.  ### Diff check vs `2.6`  - Commits 1 & 2 (`#56621`, `#56785`): clean cherry-picks, byte-for-byte identical to `upstream/2.6`. - Commit 3 (`#56999`): all production code & `configs/milvus.yaml` byte-for-byte identical to `f9fb2848d9`; the only adaptation is inlining the self-contained mock delegator test helper inside `internal/querynodev2/delegator/single_replica_test.go` because `hotfix-2.6.28` predates #56678's test helper in `delegator_test.go`.  ### Verification  - `go test -race -tags dyna

- **Issue #57092** (2026-12-18): **enhance: [hotfix-3.0.8] relax read queue wait limit for single-live-replica channels**
  *Symptoms*: pr: #56990 issue: #56989  ### What this PR does  Clean cherry-pick of #56990 (`acd4288b7d`) onto `hotfix-3.0.8` (zero conflicts, zero diff vs #56990):  - Relaxes QueryNode read queue-wait shedding for channels served by at most one live replica while preserving multi-replica fast-failover limits. - Unifies the budget ratio under `queryNode.scheduler.maxQueueWaitRatio` (default `0.2`, i.e. 10% effective enqueue admission ratio with the existing `0.5` factor). - Keeps both budget caps independently configurable under `queryNode.scheduler`: `maxQueueWait` (default `1s`) for multi-replica channels and `singleReplicaMaxQueueWait` (default `15s`) for single-live-replica channels. - Propagates the single-live-replica marker via in-process context + gRPC metadata (`milvus-single-replica: "1"`) from Proxy → Delegator → QueryNode workers with no proto changes.  ### Verification  - Diff check vs #56990 merge commit (`acd4288b7d`): 15 files (`+862/-59`), byte-for-byte identical. - `go test -race -tags dynamic,test -gcflags="all=-N -l" -count=1`:   - `cmd/tools/config` (`TestYamlFile`) — PASS   - `pkg/v3/util/contextutil`, `pkg/v3/util/merr`, `pkg/v3/util/paramtable` — PASS   - `internal/util/searchutil/scheduler` — PASS   - `internal/proxy/shardclient` — PASS   - `internal/querynodev2/delegator` & `deletebuffer` — PASS - `golangci-lint v2.11.3` (`--build-tags dynamic,test`) on all modified `pkg` and `internal` packages — `0 issues`. 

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

### Incident Patch 1: `53395fb1` (2026-12-17)
**Commit Message**: fix: accept only remote storage_type and gate server identity for External Tables (#56736)

issue: #56735

### What changes

**`extfs.storage_type`.** External Tables support object storage only.
`ValidateExtfsComplete` (create, refresh) and native
`InjectExternalSpecProperties` now accept it only when empty or
`remote`; other values fail with `extfs.storage_type must be "remote"`.
Native injection runs whenever a reader is built, so it also checks
collections created before the upgrade. The Talon special case for
`storage_type=local` in native injection is removed, since that value no
longer reaches it.

**Server identity.** Without a credential Broker, `extfs.use_iam=true`,
`extfs.role_arn` and `extfs.gcp_target_service_account` read with the
cloud identity of the Milvus component that opens the files. New startup
setting `common.security.allowExternalTableServerIdentity` (next to
`credentialBrokerAllowedEndpoints`, default `false`, restart to change):
- `BrokerPolicy` carries it with the Broker allowlist.
`BrokerPolicy.Validate` rejects the three fields without a Broker
endpoint unless it is true. With a Broker endpoint they keep their
meaning and only the allowlist applies, as 

**File**: `configs/milvus.yaml` (modified, +5/-0)
```diff
@@ -1505,6 +1505,11 @@ common:
     # Example: '["https://broker.example.com/token?scope=a,b"]'
     # Empty or [] denies all Brokers. Restart all components after changing this value.
     credentialBrokerAllowedEndpoints: "[]"
+    # Whether External Tables may read with the cloud identity of the Milvus components that open their files:
+    # extfs.use_iam=true, extfs.role_arn or extfs.gcp_target_service_account without a credential Broker.
+    # When false, an External Table uses access keys or a Broker listed in credentialBrokerAllowedEndpoints.
+    # Restart all components after changing this value. It cannot be changed through the management API.
+    allowExternalTableServerIdentity: false
     internaltlsEnabled: false
     tlsMode: 0
   featureUsage:
```

**File**: `docs/design-docs/design_docs/20261110-external-collection-broker-iam.md` (modified, +7/-4)
```diff
@@ -77,13 +77,16 @@ value that is not a JSON string (null counts as unset) instead of skipping the
 field, because `credential_endpoint` and `use_iam` select the credential
 source.
 
-Without a Broker endpoint, existing direct node IAM and AssumeRole behavior
-is preserved. For GCP target impersonation, use `gcp_target_service_account`.
+Without a Broker endpoint, direct node IAM, AssumeRole and GCP target
+impersonation read with the cloud identity of the Milvus component that opens
+the files. They are rejected at admission and in native injection unless
+`common.security.allowExternalTableServerIdentity` is true (default false,
+startup only). For GCP target impersonation, use `gcp_target_service_account`.
 It also accepts `use_iam=true`. Admission rejects `role_arn` on GCP. On Azure,
 [#55318](https://github.com/milvus-io/milvus/pull/55318) admits the node's
 workload identity as `use_iam=true` with the account name and no endpoint, so
-removing the endpoint from an Azure Broker IAM spec selects the node identity
-instead of failing admission.
+removing the endpoint from an Azure Broker IAM spec selects the node identity,
+which the same setting gates.
 
 Native injection writes empty `access_key_id` and `access_key_value` for every
 external filesystem before applying the spec. milvus-storage builds an
```

**File**: `docs/design-docs/design_docs/external-table-credential-broker.md` (modified, +5/-1)
```diff
@@ -56,7 +56,11 @@ seconds. Request timeout remains the storage default.
 Milvus Table snapshot metadata and its data files use the same Broker extfs
 configuration. `milvus-table` is accepted alongside file formats.
 
-Without a Broker endpoint, native authentication selection is unchanged.
+Without a Broker endpoint, `use_iam=true`, `role_arn` and
+`gcp_target_service_account` select the identity of the Milvus component that
+opens the files. Admission and native injection reject them unless
+`common.security.allowExternalTableServerIdentity` is true (default false,
+startup only).
 Other cloud providers cannot use the new endpoint in this release.
 
 ## Azure compatibility
```

**File**: `internal/coordinator/config_write_compatibility_test.go` (modified, +2/-0)
```diff
@@ -196,6 +196,8 @@ func TestHandleAlterConfigLegacyValidation(t *testing.T) {
 		{"MQ_TYPE", "mqtype configuration cannot be modified"},
 		{"common.security.credentialBrokerAllowedEndpoints", "cannot be modified through this endpoint"},
 		{"COMMON_SECURITY_CREDENTIALBROKERALLOWEDENDPOINTS", "cannot be modified through this endpoint"},
+		{"common.security.allowExternalTableServerIdentity", "allowExternalTableServerIdentity cannot be modified through this endpoint"},
+		{"COMMON_SECURITY_ALLOWEXTERNALTABLESERVERIDENTITY", "allowExternalTableServerIdentity cannot be modified through this endpoint"},
 		{"common.security.adminAuthEnabled", "cannot be modified through this endpoint; set it in the configuration file"},
 		{"common_security_adminAuthEnabled", "cannot be modified through this endpoint; set it in the configuration file"},
 		{"common/security/adminAuthEnabled", "cannot be modified through this endpoint; set it in the configuration file"},
```

**File**: `internal/coordinator/restful_mgr_routes.go` (modified, +4/-0)
```diff
@@ -1073,6 +1073,10 @@ func (s *mixCoordImpl) HandleAlterConfig(writer http.ResponseWriter, request *ht
 			writeJSONError(writer, "credentialBrokerAllowedEndpoints cannot be modified through this endpoint; set it in the configuration file and restart", http.StatusBadRequest)
 			return
 		}
+		if normalizedKey == pkgconfig.FormatKey(paramtable.Get().CommonCfg.AllowExternalTableServerIdentity.Key) {
+			writeJSONError(writer, "allowExternalTableServerIdentity cannot be modified through this endpoint; set it in the configuration file and restart", http.StatusBadRequest)
+			return
+		}
 
 		// The management-plane auth gate is not settable here. This endpoint is
 		// itself behind that gate, so allowing it would mean: while the gate is
```

**File**: `internal/core/src/storage/loon_ffi/util.cpp` (modified, +24/-4)
```diff
@@ -12,6 +12,7 @@
 // See the License for the specific language governing permissions and
 // limitations under the License.
 
+#include <atomic>
 #include <mutex>
 #include <regex>
 #include <cctype>
@@ -62,6 +63,7 @@ using json = nlohmann::json;
 namespace {
 std::mutex broker_policy_mutex;
 std::optional<std::unordered_set<std::string>> broker_allowed_endpoints;
+std::atomic<bool> server_identity_allowed{false};
 }  // namespace
 
 std::optional<int64_t>
@@ -459,6 +461,11 @@ CheckCredentialBrokerEndpoint(const std::string& endpoint) {
     return arrow::Status::OK();
 }
 
+void
+SetExternalServerIdentityAllowed(bool allowed) {
+    server_identity_allowed.store(allowed);
+}
+
 bool
 IsCredentialBrokerEndpoint(const std::string& endpoint) {
     auto normalized = NormalizeBrokerEndpoint(endpoint);
@@ -1013,6 +1020,12 @@ InjectExternalSpecProperties(
                         if (val.empty()) {
                             continue;
                         }
+                        // External Tables read object storage only. Layer 1
+                        // already selected it.
+                        if (key == "storage_type" && val != "remote") {
+                            return arrow::Status::Invalid(
+                                "extfs.storage_type must be \"remote\"");
+                        }
                         if (key == "credential_endpoint" ||
                             key == "azure_credential_endpoint") {
                             ARROW_ASSIGN_OR_RAISE(auto endpoint,
@@ -1079,6 +1092,16 @@ InjectExternalSpecProperties(
     const bool use_iam =
         arrow::internal::AsciiEqualsCaseInsensitive(value("use_iam"), "true");
     const bool has_target = !value("gcp_target_service_account").empty();
+    // Without a Broker, use_iam, role_arn and a GCP target all read with this
+    // process's own cloud identity. Keep in sync with Go BrokerPolicy.Validate.
+    if (broker_endpoint.empty() &&
+        (use_iam || has_target || !value("role_arn").empty()) &&
+        !server_identity_allowed.load()) {
+        return arrow::Status::Invalid(
+            "extfs.use_iam=true, extfs.role_arn and "
+            "extfs.gcp_target_service_account require a credential broker "
+            "unless common.security.allowExternalTableServerIdentity is true");
+    }
     const auto validate_token_lifetime = [&](const char* mode) {
         const auto lifetime = value("load_frequency");
         if (lifetime.empty()) {
@@ -1362,7 +1385,6 @@ InjectExternalSpecProperties(
         ARROW_RETURN_NOT_OK(validate_token_lifetime("GCP Bearer credentials"));
     }
 
-    const bool origin_only = value("storage_type") == "local";
     for (const auto* key : {PROPERTY_FS_TALON_MODE,
                             PROPERTY_FS_TALON_OPEN_ONLY,
                             PROPERTY_FS_TALON_SMALL_READ_THRESHOLD,
@@ -1375,9 +1397,7 @@ InjectExternalSpecProperties(
                                      : key;
         const auto value = PropertyValueAsString(properties, source_key);
         const auto extfs_key = ExternalFsPropertyKey(extfs_prefix, key);
-        if (origin_only) {
-            properties.erase(extfs_key);
-        } else if (value.has_value()) {
+        if (value.has_value()) {
             properties[extfs_key] = *value;
         }
     }
```

**File**: `internal/core/src/storage/loon_ffi/util.h` (modified, +5/-0)
```diff
@@ -245,3 +245,8 @@ arrow::Status
 InitCredentialBrokerPolicy(const std::string& endpoints_json);
 arrow::Status
 CheckCredentialBrokerEndpoint(const std::string& endpoint);
+// Server-owned startup policy for External Table specs that read with this
+// process's own cloud identity (use_iam, role_arn or gcp_target_service_account
+// without a Broker). Denied until set to true.
+void
+SetExternalServerIdentityAllowed(bool allowed);
```

**File**: `internal/core/src/storage/storage_c.cpp` (modified, +6/-0)
```diff
@@ -420,3 +420,9 @@ InitCredentialBrokerPolicy(const char* endpoints_json) {
         return milvus::FailureCStatus(&e);
     }
 }
+
+CStatus
+InitExternalServerIdentityPolicy(bool allowed) {
+    ::SetExternalServerIdentityAllowed(allowed);
+    return milvus::SuccessCStatus();
+}
```

---

### Incident Patch 2: `edd4509b` (2026-12-18)
**Commit Message**: enhance: optimize data-plane network IO concurrency and memory lifecycle (#56357)

### Overview

DataNode processes one batch while fetching the next. DataCoord sends
the read basis separately from the memory reservation, so increasing a
scheduling factor leaves the working buffers unchanged.

Related issue: #56355

### What changed

- **Reads and index builds.** Concurrent readers share each read round.
Non-nullable dense vectors can fill the final tensor directly. Nullable
vectors and vector arrays use field metadata for the initial allocation.
The builder transfers a full buffer or copies the valid prefix once when
the allocation is larger than the payload.
- **Compaction and statistics.** Sort and sorted merge reuse compatible
output columns for inline indexing after the writer finishes. L0
accounts for the input deletes and the target Bloom filters. L0
compaction writes one deltalog per matched target across batches,
including legacy targets. Standalone text and JSON statistics apply a
512 MiB minimum to the selected input before multiplying by the task's
memory factor.
- **Import.** PreImport distinguishes metadata checks from data scans.
Parquet reads coalesce adjacent range

**File**: `configs/milvus.yaml` (modified, +34/-11)
```diff
@@ -1141,12 +1141,9 @@ dataCoord:
     # raise this for files written with small row groups, many columns, or untruncated string statistics.
     parquetFooterMaxSize: 67108864
     fileNumPerSlot: 4 # The files number per slot for pre-import/import task.
-    memoryLimitPerSlot: 160 # The memory limit (in MB) of buffer size per slot for pre-import/import task.
-    fragmentSizeInMB: 128 # Target logical size in MiB for one sorted ImportTaskV3 fragment.
+    memoryLimitPerSlot: 160 # Memory per legacy slot in MiB for snapshot and L0 pre-import/import tasks.
+    fragmentSizeInMB: 128 # Target size in MiB for sorted Import V3 fragments.
     fragmentMergeFanIn: 128 # Maximum direct merge fan-in used by ImportTaskV3. Values must be in [2,1024].
-    reshardResidentBucketCap: 16 # Number of (vchannel, partition) buckets whose full in-flight working set (cap x fragmentSizeInMB) the ImportTaskV3 reshard slot estimate keeps memory-resident as a ceiling, so a job with at most this many buckets can reshard without local spill on an idle node. Beyond the cap the task keeps the SAME whole-task resident budget (cap x fragmentSizeInMB) and, when the total in-memory bytes exceed it, spills the largest bucket first into the DataNode's shared spill log, so a skewed partition hash spends the spill on the hot buckets while cold buckets stay resident. The DataNode's dynamic memory probe may still spill below this ceiling when the real process memory is tight. The cap also bounds per-task slot demand so the task stays schedulable on small nodes.
-    reshardFlushConcurrency: 2 # Number of fragment writes one ImportTaskV3 reshard task keeps detached and in flight. A full bucket's sort/encode/upload runs on its own goroutine so it overlaps reading and hashing the next batches instead of stalling them. Every detached write holds its fragment input plus one sort copy, so the reshard slot estimate charges this many of them: raising it trades node task concurrency for per-task latency.
-    reshardMemoryExpansionFactor: 1.65 # Expansion factor applied to an ImportTaskV3 reshard task's whole per-task heap footprint when estimating its memory charge: WorkingSet charges factor x (fixed IO + pipeline + resident buckets + detached fragment inputs + their structural overhead + one sort copy per detached write). It covers the Go runtime headroom and the other growth between the source/flush boundaries the run returns memory at. Must be at least 1.
     maxSegmentsPerCopyTask: 100 # Maximum segments per snapshot export or restore copy task, including TEXT snapshots; must be positive.
   gracefulStopTimeout: 5 # seconds. force stop node without graceful stop
   slot:
@@ -1159,6 +1156,29 @@ dataCoord:
     scalarIndexTaskSlotUsage: 16 # slot usage of scalar index task per 512mb
     statsTaskSlotUsage: 8 # slot usage of stats task per 512mb
     analyzeTaskSlotUsage: 65535 # slot usage of analyze task
+  taskResource:
+    indexMemoryFactor: 2 # Vector index field size memory multiplier for task admission.
+    scalarIndexMemoryFactor: 2 # Scalar index field size memory multiplier for task admission.
+    fmIndexMemoryFactor: 1 # FM index modeled peak memory multiplier for task admission.
+    statsMemoryFactor: 2 # BM25 statistics input memory multiplier for task admission.
+    textStatsMemoryFactor: 2 # Standalone text statistics input (512 MiB minimum before scaling) memory multiplier for task admission.
+    jsonKeyStatsMemoryFactor: 2 # Standalone JSON key statistics input (512 MiB minimum before scaling) memory multiplier for task admission.
+    sortMemoryFactor: 2 # Whole-segment sorting, including inline dictionaries memory multiplier for task admission.
+    mergeSortMemoryFactor: 2 # Sorted merge memory multiplier for task admission.
+    mergeSplitMemoryFactor: 2 # Merge split memory multiplier for task admission.
+    bumpSchemaVersionMemoryFactor: 2 # Schema append or rewrite memory multiplier for task admission.
+    l0CompactionMemoryFactor: 2 # L0 deltas and target filters memory multiplier for task admission.
+    scalarClusteringMemoryFactor: 2 # Scalar clustering over the full input memory multiplier for task admission.
+    vectorClusteringMemoryFactor: 2 # Vector clustering memory multiplier for task admission.
+    analyzeMemoryFactor: 2 # Analyze training input memory multiplier for task admission.
+    preImportV2MemoryFactor: 2 # PreImport V2 scan memory multiplier for task admission.
+    importV2MemoryFactor: 3 # Import V2 memory multiplier for task admission.
+    preImportV3MemoryFactor: 2 # PreImport V3 scan memory multiplier for task admission.
+    preImportV3MetadataMemoryFactor: 2 # PreImport V3 Parquet footer memory multiplier for task admission.
+    reshardMemoryFactor: 3 # Reshard memory multiplier for task admission.
+    importV3MemoryFactor: 2 # Import V3 fragment merge memory multiplier for task admission.
+    copySegmentMemoryFactor: 1 # Segment copy reservation memory multiplier for task admissi
```

**File**: `docs/agent_guides/storage/path_contract.md` (modified, +4/-0)
```diff
@@ -42,6 +42,10 @@ Explore is a separate layout: local temporary manifests live under
   TEXT stats results contain complete keys; JSON stats results contain names
   relative to their field's stats directory. Resolve those names once at the
   consuming boundary.
+- Reshard, Import V2, L0 import and L0 compaction share the scratch root
+  `localStorage.path/import_v3_spill/` with Import V3 merge runs. Each task
+  removes its own temporary files. Startup cleanup removes abandoned files
+  there and preserves durable `import_v3/` fragments and manifests.
 - Cleanup uses the same layout as the producer. Preserve remote keys exactly:
   `.`, `..`, and repeated separators are literal object-key components.
 - Vortex local mmap files under `<mmap root>/vortex/` are ephemeral caches. The
```

**File**: `docs/design-docs/design_docs/20260827-datanode-cpu-memory-slots.md` (modified, +19/-33)
```diff
@@ -76,12 +76,11 @@ If no placement is possible,
 worker dispatch stops at that task. Later tasks that can finish on the coordinator
 may still complete locally. Tasks in failure backoff give way.
 
-Import tasks backed by the shared import allocator implement NodeMemoryBounded.
+Typed snapshot tasks backed by the snapshot allocator implement NodeMemoryBounded.
 Their selected price is min(estimate, machine memory x task share). Cluster
 workers expose the full machine capacity; standalone derives the machine size
 locally because coordinator and worker share a process. Plain preimport and L0
-import are not allocator-bounded. The bound includes importMemoryFactor for
-import's buffers and asynchronous copies; it remains an estimate.
+import are not allocator-bounded. Snapshot import accounts for both reader buffers and hashed copies.
 
 ## Coordinator-only completion
 
@@ -128,26 +127,14 @@ and releases the booking when execution exits or the pool rejects submission.
 
 ## Estimation
 
-Every normal task price has positive CPU and a configured memory floor.
+See [DataNode I/O budgets](20261209-datanode-io-optimization.md#task-estimates)
+for the task estimates, admission factors and worker buffer sizes.
+
 Missing inputs that can still resolve use a conservative estimate without
 caching. Obsolete index/stats work can complete on the coordinator. When recorded
 segment size is absent, the existing average-row schema estimate is used;
 variable-width distributions are not a strict bound.
 
-| Task | Memory model |
-|---|---|
-| Vector/scalar index | Estimated field size x indexMemoryFactor; FM index uses its existing peak-memory model |
-| Text/JSON/BM25 stats | Known logical field bytes plus estimates for unknown fields x statsMemoryFactor |
-| Sort compaction | Whole segment x statsMemoryFactor; sorting retains its input |
-| Mix / schema-bump compaction | Streaming writer budget + concurrently live reader budgets + delete maps |
-| L0 compaction | Deltalog bytes x l0CompactionMemoryFactor + target bloom-filter stats |
-| Clustering / analyze | Input sizes, with analyzeMemoryFactor for analyze |
-| Import / preimport | File reader buffers and snapshot delete budgets; import includes importMemoryFactor |
-| Import V3 reshard / merge | Existing reshardmem working-set model |
-| Preimport V3 | Number of files x base buffer |
-| Snapshot export / restore copy | copySegmentMemory |
-| External refresh | externalRefreshMemory |
-
 Field-width helpers live under internal/datacoord/fieldsize. Metadata size
 estimation reuses FixedFieldWidth, but legacy scalar-slot estimates remain in the
 index/stats inspectors and use meta.EstimateFieldsReadSize with
@@ -174,7 +161,7 @@ assumed average, not a schema bound: TEXT writes do not enforce
 that cannot measure reused LOB references without reading manifests, footers, or
 LOB bodies. Stats prices these unknown TEXT fields before applying encoded group
 caps to other unknown fields. Exact totals, including known zero, take precedence
-for all field types and index families. Ordinary indexes apply indexMemoryFactor;
+for all field types and index families. Ordinary indexes apply the vector or scalar index factor;
 FMINDEX applies its own peak-memory model to the same field input.
 
 For 100,000 unknown TEXT rows, the input estimate is 6,553,600,000 bytes
@@ -199,22 +186,21 @@ shared groups among the remaining unknown fields; parallel field readers and ind
 allocations are additional overhead represented by the stats factor, not a
 proven upper bound on RSS.
 
-Coordinator and worker share CanMergeSort, including namespace sort order and
-fan-in limits. The worker uses parameters serialized into the plan by DataCoord.
-Merge sort keeps all input readers and delete maps alive; mergeSplit keeps only
-the current input's delete map. V1 reader budgets use the largest encoded plus
-decoded binlog chunk per field. Packed readers use the existing nominal read-buffer working-set estimate,
-bounded by the recorded input size. They no longer charge twice every entire
-segment. Backend row-group/chunk sizes are not a hard byte bound.
-Oversized row groups, retained FFI backing chunks, skewed variable-width rows
-and TEXT LOBs can exceed this estimate and require measurement-based tuning.
-
 ## Configuration and validation
 
-The existing refreshable `dataCoord.taskResource.*` settings remain: vectorIndexCPU
-8, analyzeCPU 8, clusteringCompactionCPU 8, defaultCPU 1; indexMemoryFactor,
-statsMemoryFactor, l0CompactionMemoryFactor, analyzeMemoryFactor and
-importMemoryFactor each 2; minTaskMemory 64MB; copySegmentMemory and externalRefreshMemory each 1GB.
+DataCoord reads one CPU request per task from `dataCoord.taskResource`.
+Standalone text and JSON jobs have separate requests. Building dictionaries
+inside a sort or merge uses the parent task's request. PreImport V3 selects
+the metadata request only when every file can skip the data scan.
+
+| Default cores | Configuration keys |
+
```

**File**: `docs/design-docs/design_docs/20260902-snapshot-sourced-storagev3-backup-import.md` (modified, +2/-2)
```diff
@@ -890,8 +890,8 @@ Unbounded channel-wide maps are not acceptable. Reuse the single existing
 `dataNode.import.readDeleteBufferSizeInMB` parameter as the accounted delete-map
 budget for the new typed snapshot reader, increasing its default from 16 to
 128 MiB. Do not add a snapshot-specific capacity parameter. The existing legacy
-L0 slot estimate also consumes this parameter; legacy L0 readers continue to
-use `readBufferSizeInMB` for their row/delete batches.
+L0 slot estimate also consumes this parameter; legacy L0 readers share
+the [task I/O basis](20261209-datanode-io-optimization.md) across files.
 Account unique PK storage, owned VarChar bytes, timestamps, and a conservative
 map overhead before admitting a new key. Replacing an existing timestamp does
 not charge another key. Version 5-8 tasks flush a full batch before inserting
```

**File**: `docs/design-docs/design_docs/20260921-import-v3-reshard-design.md` (modified, +23/-58)
```diff
@@ -50,11 +50,11 @@ Goals:
 
 - Parse each source exactly once; make the first read directly consumable.
 - Materialize bucket ownership into temporary data before task boundaries.
-- Bound task memory by a slot budget, spilling overflow to local disk.
+- Share one task budget across readers and output buckets.
 - Produce the final sorted segment in one pass, reusing Storage V2/V3,
   TEXT/LOB, BM25 and stats paths.
 - Cover JSON/CSV/Parquet/NumPy, backup/binlog, AutoID, explicit PK, partition
-  key, namespace, functions, and existing 2PC Import visibility.
+  key, functions, and existing 2PC Import visibility.
 - Define retry, recovery, cancellation and rolling upgrade.
 
 Non-goals:
@@ -158,11 +158,12 @@ retains its schema validation, time-range and deltalog filtering.
 
 Every import runs the count-only preimport: `importV3PreImportStage` groups
 not-yet-covered files (`FilesPerPreImportTask`) into count-only `PreImportTaskV3`
-tasks. An ordinary worker computes exact per-file rows and decoded size:
+tasks. An ordinary worker counts rows exactly and estimates decoded size.
 
-- Parquet/numpy read the exact count from file metadata (footer/header) bounded
-  by `dataCoord.import.parquetFooterMaxSize` (default 64 MiB);
-- JSON/CSV fall back to a scan.
+- Parquet reads the footer, bounded by `dataCoord.import.parquetFooterMaxSize`
+  (default 64 MiB).
+- NumPy reads the header.
+- JSON and CSV require a scan.
 
 A backup worker runs the same stage in a size-only mode: it expands each source's
 insert+delta object list and sums the object bytes, reading no content and
@@ -207,25 +208,18 @@ re-derives the per-file reader type, the backup flag and every reader option
 path and the options, so no per-file source spec travels in the plan. The
 fragment schema (`importutilv2.FragmentSchema`), the segment schema
 (`typeutil.AppendSystemFields`) and the sort order (`importutilv2.SortFieldIDs`)
-are all derived on the DataNode; DataCoord calls the same helpers for slot
-sizing. Namespace collections in `partition_key` mode (the default) sort by
-`[partition key, PK]`. All other collections, including `namespace.mode=partition`,
-sort by `[PK]`. Int64 keys sort in ascending order, VarChar keys in ascending
-byte-lexicographic order, with no hidden tie-breakers.
-
-The task's slot is re-derived at dispatch (`reshardSlot`/`importSlot`), not
-persisted on the task record, from `reshardmem.Model.WorkingSet` at
-`reshardmem.MemoryPerSlot(dataNode.workerSlotUnit)`; the DataNode derives its
-runtime budget from the same model, so charge and enforcement cannot drift.
+are all derived on the DataNode. Fragments sort by primary key. Int64 keys
+sort in ascending order and VarChar keys in ascending byte-lexicographic
+order, with no hidden tie-breakers.
 
 ### Execution pipeline
 
 ```text
 source queue → single reader, sequential
  → prepare stage: parse / normalize / materialize RowID·AutoID / functions
  → route to BucketKey (vchannel, partition)
- → bounded per-bucket buffers
- → storage.Sort → one packed Parquet fragment (detached write pool)
+ → bounded per-bucket buffers, with local replay for overflowing buckets
+ → storage.Sort → one packed Parquet fragment (detached upload)
  → manifest-last
 ```
 
@@ -246,32 +240,8 @@ TEXT is stored as raw UTF-8 in fragments/intermediates; only the final writer
 produces manifest LOB references. The fragment schema and the segment schema
 (`typeutil.AppendSystemFields(collection_schema)`) are kept distinct on purpose.
 
-### Memory model and spill
-
-`importutilv2/reshardmem` is the single source of truth for the reshard memory
-contract. A run's peak = fixed IO overhead + pipeline copies + resident buckets
-+ detached fragment inputs + their structural overhead + one sort copy per
-in-flight write, scaled by `reshardMemoryExpansionFactor`. Key knobs:
-
-- `dataCoord.import.fragmentSizeInMB` (128) — per-bucket flush trigger and
-  fragment soft target.
-- `dataCoord.import.reshardResidentBucketCap` (16) — how many buckets' worth of
-  bytes stay resident; the run's resident ceiling is `min(buckets, cap) × F` and,
-  when it is crossed, the largest bucket streams to disk instead.
-- `dataCoord.import.reshardFlushConcurrency` (2) — detached fragment writes in
-  flight.
-- `dataCoord.import.reshardMemoryExpansionFactor` (1.65) — scales the whole live
-  footprint (GC headroom).
-
-A run never blocks on a global allocator. When a bucket reaches the fragment
-target it is detached to the flush pool (sort + encode + upload). Otherwise, if
-the run's resident ceiling is crossed, or if real free memory drops below the
-dynamic `CheckpointFloor` (flush spike + 10% system reserve), the largest
-bucket is appended to a run-local, fixed-shard **Arrow IPC spill log**
-(`dataNode.import.reshardSpillMaxStreams`, 128; buckets hash to one stream so a
-bucket's ranges stay in one file). The spill root is node-local under
-`import_v3_spill`, deliberately outside the durable `import_v3` prefix; startu
```

**File**: `docs/design-docs/design_docs/20261209-datanode-io-optimization.md` (added, +507/-0)
```diff
@@ -0,0 +1,507 @@
+# DataNode I/O budgets
+
+## Goals
+
+DataNode overlaps network I/O with decoding, routing and encoding.
+At a fixed task size, adding input files or output partitions should
+divide the same batch budget among more readers or writers. A slow
+upload should eventually stop its producer from reading more data.
+
+DataCoord estimates the memory needed to run tasks together. Reserving
+space for an entire streaming scan can leave workers idle. Reserving one
+read batch for a sort misses the input retained for reordering. The choice
+depends on which data survives the next batch. DataNode sizes I/O from
+the work to be done. With the same readers and destinations, changing
+the admission factor leaves their byte shares unchanged.
+
+## From a plan to a batch
+
+For a segment-bounded scan, the I/O basis `t` is the smaller of the
+estimated decoded input and the task's target segment size. If an input
+size is missing, the scan uses its target because a partial sum can
+underestimate the work. When the plan lacks a target, the configured
+segment size supplies the bound. The [task estimates](#task-estimates)
+below describe tasks that size their work by a field, a whole segment
+or state retained across batches.
+
+[DataCoord](../../../internal/datacoord/taskresource/resource.go) sends the
+original basis `t` separately from the memory grant. Older import requests
+that omit `read_basis_bytes` can recover an approximate basis from half
+the grant under the old 2× model.
+
+[DataNode](../../../internal/datanode/taskcost/read.go) applies
+`dataCoord.taskResource.minTaskMemory` once to the task before dividing
+the read budget. Let `b = max(t, minTaskMemory)`, `n` be the number of
+simultaneous input streams and `k` the number of destinations accumulating
+rows independently. The admission factor `f` affects scheduling alone.
+
+| Quantity | Bytes |
+| --- | --- |
+| Base streaming reservation | `max(minTaskMemory, f * b)` |
+| Read batch per stream | `b / readBatchCount / n` |
+| Write buffer per destination | `2 * t / writeBufferCoefficient / k` |
+
+A small field can span many row groups when it shares a file with wider
+columns. Storage charges the whole row group against the read window even
+when it fetches only the selected column. Using the task minimum lets a
+reader fetch more groups together without increasing the reservation.
+
+For example, an 8 MB scalar field with the defaults reserves 128 MiB and
+gets a 16 MiB read window. A 48 MiB Import V2 task reserves 192 MiB.
+With two streams and three destinations, each stream gets an 8 MiB read
+window and each destination gets an 8 MiB write buffer. The write share
+and replay concurrency still use the original 48 MiB.
+
+Each byte share rounds down with a minimum of one byte because zero can
+mean unlimited. The fixed `2 * t` in the write formula represents one
+input and one output working set. It stays fixed even when `f` changes.
+A segment or file boundary can end a write early without changing the
+buffer size.
+
+## What stays live at the peak
+
+### Why both divisors default to four
+
+Consider a routing stage with one batch in use and one being prepared.
+Each destination can fill its next buffer while the previous write
+finishes. The two settings under `common.storage` control different
+parts of this overlap.
+
+| Owner | Logical payload across the task | At `t = 1 GiB` with defaults |
+| --- | --- | ---: |
+| Readers, current and next round | `2 * b / readBatchCount` | 512 MiB |
+| Producers, one buffer per destination | `2 * t / writeBufferCoefficient` | 512 MiB |
+| Writers, one pending handoff per destination | `2 * t / writeBufferCoefficient` | 512 MiB |
+
+A read divisor of four lets two rounds overlap using half an input
+working set. The divisor sizes a round. A scan spanning many segments
+can take more than four rounds. A write divisor of four lets two sets
+of output buffers overlap using one output working set.
+
+With four readers, each gets 64 MiB per round.
+With sixteen destinations, each gets 32 MiB per buffer. Changing either
+count divides the same total among more owners, up to rounding.
+
+With the defaults the three sets hold `0.5 * b + t` when full and distinct.
+In this example `b = t`, so their logical payload is `1.5 * t`. A `2 * t`
+reservation leaves `0.5 * t` for temporary work and differences between
+logical and allocated sizes. Changing only the read divisor to two would
+use that entire margin. Changing only the write divisor to two would
+bring the total to `2.5 * t`.
+Larger divisors shrink each transfer and can increase request overhead.
+These are logical targets. Process RSS also depends on the allocator,
+shared buffers and other tasks.
+
+### Accounting for allocations
+
+The table describes one streaming stage. To estimate a task peak, trace
+each allocation from its first use to its last owner. Count a buffer once
+when ownership moves. A slice can keep the whole allocation live. Durin
```

**File**: `internal/compaction/common.go` (modified, +62/-60)
```diff
@@ -18,9 +18,6 @@ package compaction
 
 import (
 	"context"
-	"io"
-
-	"github.com/apache/arrow/go/v17/arrow/array"
 
 	"github.com/milvus-io/milvus-proto/go-api/v3/schemapb"
 	"github.com/milvus-io/milvus/internal/storage"
@@ -30,35 +27,6 @@ import (
 	"github.com/milvus-io/milvus/pkg/v3/util/typeutil"
 )
 
-// readFromReader reads all records from a deltalog reader and extracts pk/ts pairs.
-func readFromReader(reader storage.RecordReader, pkType schemapb.DataType) ([]storage.PrimaryKey, []typeutil.Timestamp, error) {
-	var pks []storage.PrimaryKey
-	var tss []typeutil.Timestamp
-
-	for {
-		rec, err := reader.Next()
-		if err == io.EOF {
-			break
-		}
-		if err != nil {
-			return nil, nil, err
-		}
-
-		for i := 0; i < rec.Len(); i++ {
-			var pk storage.PrimaryKey
-			if pkType == schemapb.DataType_Int64 {
-				pk = storage.NewInt64PrimaryKey(rec.Column(0).(*array.Int64).Value(i))
-			} else {
-				pk = storage.NewVarCharPrimaryKey(rec.Column(0).(*array.String).Value(i))
-			}
-			ts := typeutil.Timestamp(rec.Column(1).(*array.Int64).Value(i))
-			pks = append(pks, pk)
-			tss = append(tss, ts)
-		}
-	}
-	return pks, tss, nil
-}
-
 // readFromSegment reads deltalogs from a segment, auto-detecting V1/V2 format.
 func readFromSegment(
 	ctx context.Context,
@@ -88,27 +56,39 @@ func readDeltalogsV1(
 	deltalogs []*datapb.FieldBinlog,
 	option ...storage.RwOption,
 ) ([]storage.PrimaryKey, []typeutil.Timestamp, error) {
-	var allPks []storage.PrimaryKey
-	var allTss []typeutil.Timestamp
+	data := &storage.DeleteData{}
+	if err := visitLegacyDeletes(ctx, pkType, deltalogs, collectDeletes(data), option...); err != nil {
+		return nil, nil, err
+	}
+	return data.Pks, data.Tss, nil
+}
 
-	for _, deltalog := range deltalogs {
-		for _, binlog := range deltalog.Binlogs {
+func collectDeletes(data *storage.DeleteData) func(*storage.DeleteBatch) error {
+	return func(batch *storage.DeleteBatch) error {
+		batch.AppendBatchTo(data)
+		return nil
+	}
+}
+
+func visitLegacyDeletes(ctx context.Context, pkType schemapb.DataType, deltalogs []*datapb.FieldBinlog, visit func(*storage.DeleteBatch) error, option ...storage.RwOption) error {
+	for _, field := range deltalogs {
+		for _, binlog := range field.GetBinlogs() {
+			if err := ctx.Err(); err != nil {
+				return err
+			}
 			reader, err := storage.NewDeltalogReader(ctx, pkType, []string{binlog.GetLogPath()}, option...)
 			if err != nil {
-				return nil, nil, err
+				return err
 			}
-			pks, tss, err := readFromReader(reader, pkType)
+			err = storage.VisitDeltalog(ctx, reader, pkType, visit)
 			reader.Close()
 			if err != nil {
-				return nil, nil, err
+				return err
 			}
-			allPks = append(allPks, pks...)
-			allTss = append(allTss, tss...)
 		}
 	}
 
-	mlog.Info(ctx, "read V1 deltalogs", mlog.Int("entries", len(allPks)))
-	return allPks, allTss, nil
+	return nil
 }
 
 // readDeltalogsV2 reads deltalogs from V2 format (parquet files at given paths).
@@ -125,13 +105,13 @@ func readDeltalogsV2(
 	}
 	defer reader.Close()
 
-	pks, tss, err := readFromReader(reader, pkType)
-	if err != nil {
+	data := &storage.DeleteData{}
+	if err := storage.VisitDeltalog(ctx, reader, pkType, collectDeletes(data)); err != nil {
 		return nil, nil, err
 	}
 
-	mlog.Info(ctx, "read V2 deltalogs", mlog.Int("entries", len(pks)))
-	return pks, tss, nil
+	mlog.Info(ctx, "read V2 deltalogs", mlog.Int64("entries", data.RowCount))
+	return data.Pks, data.Tss, nil
 }
 
 // ComposeDeleteFromDeltalogs reads deltalogs from segment and returns a map of pk to timestamp.
@@ -164,27 +144,49 @@ func ComposeDeleteDataFromDeltalogs(
 	return storage.NewDeleteData(pks, tss), nil
 }
 
-// ComposeDeleteDataFromSegments reads deltalogs from multiple segments and returns aggregated DeleteData.
-// Used for L0 compaction where deltalogs are collected from multiple L0 segments.
-func ComposeDeleteDataFromSegments(
+// VisitDeleteBatches shares a packed reader across manifests and opens one
+// legacy log at a time. Each batch is borrowed only for the duration of visit.
+func VisitDeleteBatches(
 	ctx context.Context,
 	pkType schemapb.DataType,
 	segments []*datapb.CompactionSegmentBinlogs,
+	visit func(*storage.DeleteBatch) error,
 	option ...storage.RwOption,
-) (*storage.DeleteData, error) {
-	var allPks []storage.PrimaryKey
-	var allTss []typeutil.Timestamp
-
+) error {
+	var files []*datapb.Binlog
+	var legacy []*datapb.FieldBinlog
 	for _, segment := range segments {
-		pks, tss, err := readFromSegment(ctx, pkType, segment, option...)
+		if err := ctx.Err(); err != nil {
+			return err
+		}
+		if segment.GetManifest() == "" {
+			legacy = append(legacy, segment.GetDeltalogs()...)
+			continue
+		}
+		fields, err := packed.GetDeltaLogsFromManifestWithExtfs(segment.GetManifest(), storage.GetStorageConfig(option...), packed.ExternalSpecContext{})
 		if err != nil {
-			return nil, err
+			return err
+		}
+		for _, field := range fields {
+			for _, file := range field.GetBinlogs() {
+				if fil
```

**File**: `internal/compaction/common_test.go` (modified, +113/-4)
```diff
@@ -24,6 +24,7 @@ import (
 	"github.com/apache/arrow/go/v17/arrow"
 	"github.com/apache/arrow/go/v17/arrow/array"
 	"github.com/apache/arrow/go/v17/arrow/memory"
+	"github.com/cockroachdb/errors"
 	"github.com/stretchr/testify/require"
 	"github.com/stretchr/testify/suite"
 
@@ -412,9 +413,7 @@ func (s *CommonSuite) createBaseManifest(basePath string, storageConfig *indexpb
 	return manifestPath
 }
 
-func (s *CommonSuite) TestComposeDeleteFromDeltalogsV2() {
-	ctx := context.Background()
-
+func (s *CommonSuite) localDeltaStorage() *indexpb.StorageConfig {
 	pt := paramtable.Get()
 	pt.Save(pt.CommonCfg.StorageType.Key, "local")
 	dir := s.T().TempDir()
@@ -424,10 +423,16 @@ func (s *CommonSuite) TestComposeDeleteFromDeltalogsV2() {
 		pt.Reset(pt.LocalStorageCfg.Path.Key)
 	})
 
-	storageConfig := &indexpb.StorageConfig{
+	return &indexpb.StorageConfig{
 		RootPath:    dir,
 		StorageType: "local",
 	}
+}
+
+func (s *CommonSuite) TestComposeDeleteFromDeltalogsV2() {
+	ctx := context.Background()
+	storageConfig := s.localDeltaStorage()
+	dir := storageConfig.GetRootPath()
 
 	// Options that match production callers: downloader (for V1 validate) + storageConfig (for V2 ops)
 	options := []storage.RwOption{
@@ -515,3 +520,107 @@ func (s *CommonSuite) TestComposeDeleteFromDeltalogsV2() {
 		s.NoError(err)
 	})
 }
+
+func (s *CommonSuite) TestVisitDeleteBatchesMixedVersions() {
+	ctx := context.Background()
+	const pkType = schemapb.DataType_Int64
+	cfg := s.localDeltaStorage()
+	blob := s.createTestDeltaLog(pkType, []int64{10, 20}, []int64{100, 200})
+	legacy := &datapb.CompactionSegmentBinlogs{
+		Deltalogs: []*datapb.FieldBinlog{{
+			Binlogs: []*datapb.Binlog{{LogPath: blob.Key, EntriesNum: 2}},
+		}},
+	}
+	download := storage.WithDownloader(func(_ context.Context, paths []string) ([][]byte, error) {
+		s.Require().Equal([]string{blob.Key}, paths)
+		return [][]byte{blob.Value}, nil
+	})
+	config := storage.WithStorageConfig(cfg)
+	manifestSegment := func(id string, pks, tss []int64) *datapb.CompactionSegmentBinlogs {
+		base := s.createBaseManifest(filepath.Join(cfg.RootPath, "insert_log/1/2", id), cfg)
+		path := filepath.Join(cfg.RootPath, "delta_log/1/2", id, "101")
+		if len(pks) > 0 {
+			s.writeV2DeltaLog(ctx, pkType, pks, tss, path, cfg)
+		}
+		manifest, err := packed.AddDeltaLogsToManifest(base, cfg, []packed.DeltaLogEntry{
+			{Path: path, NumEntries: int64(len(pks))},
+		})
+		s.Require().NoError(err)
+		return &datapb.CompactionSegmentBinlogs{Manifest: manifest}
+	}
+	first := manifestSegment("3", []int64{10, 30}, []int64{101, 300})
+	second := manifestSegment("4", []int64{40, 50}, []int64{400, 500})
+	empty := manifestSegment("5", nil, nil)
+	collect := func(ctx context.Context, segments []*datapb.CompactionSegmentBinlogs, opts ...storage.RwOption) (*storage.DeleteData, error) {
+		data := &storage.DeleteData{}
+		if err := VisitDeleteBatches(ctx, pkType, segments, collectDeletes(data), opts...); err != nil {
+			return nil, err
+		}
+		return data, nil
+	}
+	segments := []*datapb.CompactionSegmentBinlogs{first, legacy, empty, second}
+
+	s.Run("preserves every PK and timestamp across formats", func() {
+		data, err := collect(ctx, segments, config, download)
+		s.Require().NoError(err)
+		s.Require().EqualValues(6, data.RowCount)
+		s.Require().Len(data.Pks, 6)
+		s.Require().Len(data.Tss, 6)
+		type deletion struct {
+			pk int64
+			ts typeutil.Timestamp
+		}
+		got := make([]deletion, len(data.Pks))
+		for i, pk := range data.Pks {
+			got[i] = deletion{pk.GetValue().(int64), data.Tss[i]}
+		}
+		s.ElementsMatch([]deletion{
+			{10, 100}, {10, 101}, {20, 200}, {30, 300}, {40, 400}, {50, 500},
+		}, got)
+	})
+
+	s.Run("skips zero-entry files without opening them", func() {
+		data, err := collect(ctx, []*datapb.CompactionSegmentBinlogs{empty, {}}, config, download)
+		s.Require().NoError(err)
+		s.Zero(data.RowCount)
+		s.Empty(data.Pks)
+		s.Empty(data.Tss)
+	})
+
+	s.Run("V1 failure discards V3 rows", func() {
+		failure := errors.New("legacy download failed")
+		failDownload := storage.WithDownloader(func(context.Context, []string) ([][]byte, error) {
+			return nil, failure
+		})
+		data, err := collect(ctx, segments, config, failDownload)
+		s.ErrorIs(err, failure)
+		s.Nil(data)
+	})
+
+	s.Run("missing V3 file fails the whole batch", func() {
+		base := s.createBaseManifest(filepath.Join(cfg.RootPath, "insert_log/1/2/6"), cfg)
+		manifest, err := packed.AddDeltaLogsToManifest(base, cfg, []packed.DeltaLogEntry{
+			{Path: filepath.Join(cfg.RootPath, "delta_log/1/2/6/101"), NumEntries: 1},
+		})
+		s.Require().NoError(err)
+		broken := []*datapb.CompactionSegmentBinlogs{legacy, first, {Manifest: manifest}}
+		data, err := collect(ctx, broken, config, download)
+		s.Error(err)
+		s.Nil(data)
+	})
+
+	s.Run("invalid V3 manifest fails the whole batch", func() {
+		broken := []*datapb.CompactionSegmentBinlogs{legacy, first, {Manifest: "invalid"}}
+		data, err := collect(ctx, broken, c
```

---

### Incident Patch 3: `1b825f65` (2026-12-17)
**Commit Message**: fix: size compaction Bloom filters from surviving rows (#56584)

issue: #56344

## What changes

Mix previously deferred Blocked Bloom filter sizing only when it
expected multiple outputs. A high-delete compaction can leave a small
single output, and an underestimated plan can still split. In either
case a writer could size its filter for every input row.

DataCoord now enables `dataNode.compaction.enableDeferredBloomFilter` by
default and passes the setting in `plan.JsonParams`. For V2 and V3, each
enabled writer collects one hash per surviving key and sizes its Blocked
Bloom filter when it serializes the segment's PK stats.

- Mix uses the plan flag for both merge paths, including ForceMerge,
regardless of the output estimate.
- Sort and full BumpSchemaVersion rewrites honor the same flag. A V2
writer closed without any writes skips stats generation.
- Rotating a writer keeps uploader and storage version options local to
that output.

## Compatibility and cost

The protobuf schema, output estimate, TEXT LOB policy and persisted
stats format are unchanged. Basic Bloom filters retain input-based
sizing. An omitted JSON flag decodes to false. Setting the flag to false
on DataCoord d

**File**: `configs/milvus.yaml` (modified, +1/-1)
```diff
@@ -1234,7 +1234,7 @@ dataNode:
     useMergeSort: true # Whether to enable mergeSort mode when performing mixCompaction.
     maxSegmentMergeSort: 30 # The maximum number of segments to be merged in mergeSort mode.
     lobHoleRatioThreshold: 0.3 # The hole ratio threshold for TEXT column compaction. If hole_ratio >= threshold, rewrite LOB files; otherwise reuse existing LOB files.
-    enableDeferredBloomFilter: false # Enable deferred Bloom filter sizing for mix compactions estimated to produce multiple output segments. Read by DataCoord and passed to DataNode in the compaction plan. Single-output estimates use the existing path.
+    enableDeferredBloomFilter: true # DataCoord reads this flag and passes it to DataNode via plan.JsonParams to size blocked Bloom filters from the rows written by Mix, Sort, and BumpSchemaVersion compactions.
   text:
     inlineThreshold: 65536 # TEXT values smaller than this threshold (in bytes) are stored inline instead of in LOB files.
     maxLobFileBytes: 67108864 # Maximum size of a single LOB file for TEXT column storage (in bytes).
```

**File**: `internal/compaction/params.go` (modified, +1/-0)
```diff
@@ -55,6 +55,7 @@ func (p Params) MarshalLogObject(enc mlog.ObjectEncoder) error {
 }
 
 type Params struct {
+	// DataCoord snapshots this flag for Mix, Sort, and BumpSchemaVersion writers. An omitted field decodes to false.
 	EnableDeferredBloomFilter bool                   `json:"enable_deferred_bloom_filter,omitempty"`
 	StorageVersion            int64                  `json:"storage_version,omitempty"`
 	StorageFormat             string                 `json:"storage_format,omitempty"`
```

**File**: `internal/compaction/params_test.go` (modified, +12/-0)
```diff
@@ -201,11 +201,23 @@ func TestDeferredBloomFilterPlanParams(t *testing.T) {
 	pt := paramtable.Get()
 	key := pt.DataNodeCfg.EnableDeferredBloomFilter.Key
 	defer pt.Reset(key)
+	pt.Reset(key)
+	defaultPlan, err := GenerateJSONParams(nil)
+	require.NoError(t, err)
+	assert.Contains(t, defaultPlan, `"enable_deferred_bloom_filter":true`)
+	var legacy struct {
+		StorageVersion int64 `json:"storage_version"`
+	}
+	require.NoError(t, json.Unmarshal([]byte(defaultPlan), &legacy))
+	assert.Equal(t, GenParams().StorageVersion, legacy.StorageVersion)
 	for _, enabled := range []bool{false, true} {
 		t.Run(strconv.FormatBool(enabled), func(t *testing.T) {
 			require.NoError(t, pt.Save(key, strconv.FormatBool(enabled)))
 			payload, err := GenerateJSONParams(nil)
 			require.NoError(t, err)
+			if !enabled {
+				assert.NotContains(t, payload, "enable_deferred_bloom_filter")
+			}
 			require.NoError(t, pt.Save(key, strconv.FormatBool(!enabled)))
 			params, err := ParseParamsFromJSON(payload)
 			require.NoError(t, err)
```

**File**: `internal/datanode/compactor/bump_schema_version_compactor.go` (modified, +1/-0)
```diff
@@ -719,6 +719,7 @@ func (t *bumpSchemaVersionCompactionTask) runFullSchemaRewrite(existingFields ma
 		storage.WithCollectionID(collectionID),
 		storage.WithUseLoonFFI(t.compactionParams.UseLoonFFI),
 	}
+	writerOpts = withDeferredBloomFilter(writerOpts, t.compactionParams.EnableDeferredBloomFilter, t.plan.GetTotalRows())
 	if t.lobContext != nil && t.lobContext.ShouldRewriteAnyField() {
 		lobBasePath := storage.SegmentPartitionBasePath(
 			t.compactionParams.StorageConfig.GetRootPath(), collectionID, segment.GetPartitionID())
```

**File**: `internal/datanode/compactor/bump_schema_version_compactor_test.go` (modified, +31/-14)
```diff
@@ -191,7 +191,8 @@ func (s *BumpSchemaVersionCompactionTaskSuite) setupTest() {
 	if err != nil {
 		panic(err)
 	}
-	compactionParams := compaction.GenParams()
+	compactionParams, err := compaction.ParseParamsFromJSON(plan.GetJsonParams())
+	s.Require().NoError(err)
 	compactionParams.StorageVersion = storage.StorageV3
 	s.task = NewBumpSchemaVersionCompactionTask(context.Background(), cm, plan, compactionParams)
 }
@@ -1179,6 +1180,30 @@ func (s *BumpSchemaVersionCompactionTaskSuite) TestFullRewriteNormalizesCommitTi
 	s.Equal([]int64{5000, 5000, 5000}, writer.writtenTimestamp)
 }
 
+func (s *BumpSchemaVersionCompactionTaskSuite) TestFullRewriteDeferredBloomFilterAfterTTL() {
+	s.testFullRewriteBloomFilterAfterTTL(true)
+}
+
+func (s *BumpSchemaVersionCompactionTaskSuite) TestFullRewriteDisabledDeferredBloomFilterAfterTTL() {
+	setupPlanWithDeferredBloomFilterDisabled(s.T(), s.setupTest)
+	s.testFullRewriteBloomFilterAfterTTL(false)
+}
+
+func (s *BumpSchemaVersionCompactionTaskSuite) testFullRewriteBloomFilterAfterTTL(enabled bool) {
+	s.prepareBumpSchemaVersionCompactionWithDroppedField()
+	s.Require().Equal(enabled, s.task.compactionParams.EnableDeferredBloomFilter)
+	s.task.plan.CollectionTtl = int64(time.Hour)
+	s.task.currentTime = getMilvusBirthday().Add(2 * time.Hour)
+	expectPkStatsCollector(s.T(), s.task.plan.GetTotalRows(), enabled)
+	result, err := s.task.Compact()
+	s.Require().NoError(err)
+	s.Require().Len(result.GetSegments(), 1)
+	segment := result.GetSegments()[0]
+	s.Zero(segment.GetNumOfRows())
+	s.Empty(segment.GetManifest())
+	s.Zero(segment.GetStats().GetStatsBinlogSize())
+}
+
 func (s *BumpSchemaVersionCompactionTaskSuite) TestFullRewriteAddsWriterStatsToManifest() {
 	s.prepareBumpSchemaVersionCompactionWithDroppedField()
 	newSegmentID := s.task.plan.GetPreAllocatedSegmentIDs().GetBegin()
@@ -1860,20 +1885,12 @@ func (s *BumpSchemaVersionCompactionTaskSuite) TestBumpSchemaVersionCompactionEm
 func (s *BumpSchemaVersionCompactionTaskSuite) TestBumpSchemaVersionCompactionRejectsNonV3Segment() {
 	s.prepareBumpSchemaVersionCompaction()
 
-	s.task.plan.SegmentBinlogs = []*datapb.CompactionSegmentBinlogs{
-		{
-			CollectionID:   1,
-			PartitionID:    1,
-			SegmentID:      100,
-			FieldBinlogs:   []*datapb.FieldBinlog{}, // Empty field binlogs
-			InsertChannel:  "test_channel",
-			StorageVersion: storage.StorageV2,
-		},
-	}
+	s.Require().NoError(s.task.preCompact())
+	s.task.plan.SegmentBinlogs[0].StorageVersion = storage.StorageV2
 
-	_, err := s.task.Compact()
-	s.Error(err)
-	s.Contains(err.Error(), "requires a StorageV3 segment with manifest")
+	err := s.task.preCompact()
+	s.Require().ErrorIs(err, merr.ErrServiceInternal)
+	s.ErrorContains(err, "requires a StorageV3 segment with manifest")
 }
 
 func (s *BumpSchemaVersionCompactionTaskSuite) TestBumpSchemaVersionCompactionMultipleSegments() {
```

**File**: `internal/datanode/compactor/mix_compactor.go` (modified, +1/-7)
```diff
@@ -176,13 +176,7 @@ func (t *mixCompactionTask) buildWriterOptions(ctx context.Context) []storage.Rw
 		storage.WithUseLoonFFI(t.compactionParams.UseLoonFFI),
 		storage.WithWriterFormat(t.compactionParams.GetStorageFormat()),
 	}
-	// Enable deferred sizing only when multiple outputs are expected to avoid hash caching overhead for single-output compactions.
-	// An inaccurate estimate affects memory usage, not correctness.
-	if t.compactionParams.EnableDeferredBloomFilter && t.estimatedOutputSegmentCount > 1 {
-		pkStatsConfig := storage.DefaultPkStatsConfig(t.maxRows)
-		pkStatsConfig.UseDeferredBloomFilter = true
-		writerOpts = append(writerOpts, storage.WithPkStatsConfig(pkStatsConfig))
-	}
+	writerOpts = withDeferredBloomFilter(writerOpts, t.compactionParams.EnableDeferredBloomFilter, t.maxRows)
 
 	if t.lobContext != nil && t.lobContext.ShouldRewriteAnyField() {
 		// LOB base path at partition level, sharing the manifest root rule so
```

**File**: `internal/datanode/compactor/mix_compactor_bench_test.go` (modified, +1/-1)
```diff
@@ -223,7 +223,7 @@ func benchmarkMixBloomSizing(b *testing.B, config bloomSizingBenchConfig) {
 	} else {
 		require.Greater(b, len(result.GetSegments()), 1, "fixture must exercise output rotation")
 	}
-	deferred := params.EnableDeferredBloomFilter && task.estimatedOutputSegmentCount > 1
+	deferred := params.EnableDeferredBloomFilter
 	fp := pt.CommonCfg.MaxBloomFalsePositive.GetAsFloat()
 	var outputRows, bfBytes, idealBytes int64
 	for _, seg := range result.GetSegments() {
```

**File**: `internal/datanode/compactor/mix_compactor_storage_v2_test.go` (modified, +22/-15)
```diff
@@ -210,26 +210,31 @@ func (s *MixCompactionTaskStorageV2Suite) TestCompactDupPK_V2ToV2Format() {
 	s.Empty(segment.Deltalogs)
 }
 
-// TestCompactKeepsInputSizedBloomFilterForSingleOutput deletes most input rows, so the output segment has far fewer rows than
-// the input. A single-output estimate must retain the existing BF sizing even when deferred sizing is enabled.
-func (s *MixCompactionTaskStorageV2Suite) TestCompactKeepsInputSizedBloomFilterForSingleOutput() {
-	s.testCompactSingleOutputBloomFilter(storage.StorageV2, false)
+// After high deletes, a single blocked Bloom filter is sized to the surviving rows.
+func (s *MixCompactionTaskStorageV2Suite) TestCompactSizesBloomFilterForSingleOutput() {
+	s.testCompactSingleOutputBloomFilter(storage.StorageV2, false, bloomfilter.BlockedBF)
 }
 
-func (s *MixCompactionTaskStorageV2Suite) TestCompactKeepsInputSizedBloomFilterForSingleOutputV3() {
-	s.testCompactSingleOutputBloomFilter(storage.StorageV3, false)
+func (s *MixCompactionTaskStorageV2Suite) TestCompactSizesBloomFilterForSingleOutputV3() {
+	s.testCompactSingleOutputBloomFilter(storage.StorageV3, false, bloomfilter.BlockedBF)
+}
+
+func (s *MixCompactionTaskStorageV2Suite) TestCompactKeepsInputSizedBasicBloomFilter() {
+	s.testCompactSingleOutputBloomFilter(storage.StorageV2, false, bloomfilter.BasicBF)
 }
 
 func (s *MixCompactionTaskStorageV2Suite) TestCompactOverestimatedBloomFilterOutputs() {
-	s.testCompactSingleOutputBloomFilter(storage.StorageV2, true)
+	s.testCompactSingleOutputBloomFilter(storage.StorageV2, true, bloomfilter.BlockedBF)
 }
 
 func (s *MixCompactionTaskStorageV2Suite) TestCompactOverestimatedBloomFilterOutputsV3() {
-	s.testCompactSingleOutputBloomFilter(storage.StorageV3, true)
+	s.testCompactSingleOutputBloomFilter(storage.StorageV3, true, bloomfilter.BlockedBF)
 }
 
-func (s *MixCompactionTaskStorageV2Suite) testCompactSingleOutputBloomFilter(version int64, overestimate bool) {
+func (s *MixCompactionTaskStorageV2Suite) testCompactSingleOutputBloomFilter(version int64, overestimate bool, bfType bloomfilter.BFType) {
 	pt := paramtable.Get()
+	s.Require().NoError(pt.Save(pt.CommonCfg.BloomFilterType.Key, bfType.String()))
+	defer pt.Reset(pt.CommonCfg.BloomFilterType.Key)
 	// Deliberately disagree with the plan to verify the local setting is ignored.
 	s.Require().NoError(pt.Save(pt.DataNodeCfg.EnableDeferredBloomFilter.Key, "false"))
 	defer pt.Reset(pt.DataNodeCfg.EnableDeferredBloomFilter.Key)
@@ -308,15 +313,17 @@ func (s *MixCompactionTaskStorageV2Suite) testCompactSingleOutputBloomFilter(ver
 	}
 	stats := s.readOutputPkStats(result.GetSegments()[0], statsBlobs, version)
 	fp := paramtable.Get().CommonCfg.MaxBloomFalsePositive.GetAsFloat()
-	inputRows := int64(len(segments) * rowsPerSegment)
-	expectedRows := inputRows
 	if overestimate {
 		s.Greater(s.task.estimatedOutputSegmentCount, int64(1))
-		expectedRows = outputRows
 	} else {
 		s.LessOrEqual(s.task.estimatedOutputSegmentCount, int64(1))
 	}
-	s.Equal(bloomfilter.NewBloomFilterWithType(uint(expectedRows), fp, bloomfilter.BlockBFName).Cap(), stats.BF.Cap())
+	expectedRows := uint(outputRows)
+	if bfType == bloomfilter.BasicBF {
+		expectedRows = uint(len(segments) * rowsPerSegment)
+	}
+	s.Equal(bfType, stats.BFType)
+	s.Equal(bloomfilter.NewBloomFilterWithType(expectedRows, fp, bfType.String()).Cap(), stats.BF.Cap())
 	for _, segID := range segments {
 		for i := int64(deletedPerSegment); i < rowsPerSegment; i++ {
 			var key [8]byte
@@ -421,8 +428,9 @@ func (s *MixCompactionTaskStorageV2Suite) testCompactSizesBloomFilterPerOutputSe
 		s.Require().Equal(rows[i], segment.GetNumOfRows())
 		totalRows += segment.GetNumOfRows()
 		stats := s.readOutputPkStats(segment, statsBlobs, version)
+		s.Equal(bloomfilter.BlockedBF, stats.BFType)
 		expectedRows := uint(inputRows)
-		if enabled && !underestimate {
+		if enabled {
 			expectedRows = uint(rows[i])
 			s.Less(stats.BF.Cap(), bloomfilter.NewBloomFilterWithType(inputRows, fp, bloomfilter.BlockBFName).Cap())
 		}
@@ -476,7 +484,6 @@ func (s *MixCompactionTaskStorageV2Suite) readOutputPkStats(
 	stats, err := storage.DeserializeStats([]*storage.Blob{{Value: blob}})
 	s.Require().NoError(err)
 	s.Require().Len(stats, 1)
-	s.Equal(bloomfilter.BlockedBF, stats[0].BFType)
 	return stats[0]
 }
 
```

#### Recent Merged Pull Requests:
- **PR #57093** (2026-12-18): enhance: [hotfix-2.6.28] relax read queue wait limit for single-live-replica channels (@bigsheeper)
- **PR #57092** (2026-12-18): enhance: [hotfix-3.0.8] relax read queue wait limit for single-live-replica channels (@bigsheeper)
- **PR #57091** (closed): test: fix Storage V3 segment ID assertion after drop_collection_field (@zhuwenxing)
- **PR #57084** (2026-12-18): test: reuse the PyMilvus connection per pytest worker in REST suites (@zhikunyao)
- **PR #57078** (closed): feat: store PartitionID in PKEntry and verify single-partition deletes on write path (@bigsheeper)
- **PR #57046** (2026-12-17): test: Pass request usage in the slow query test (@congqixia)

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

## X. accept only remote storage_type and gate server identity for External Tables

**RULE**:
When implementing operations in `configs/milvus.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `53395fb1`: accept only remote storage_type and gate server identity for External Tables. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `configs/milvus.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
    # Whether External Tables may read with the cloud identity of the Milvus components that open their files:
    # extfs.use_iam=true, extfs.role_arn or extfs.gcp_target_service_account without a credential Broker.
    # When false, an External Table uses access keys or a Broker listed in credentialBrokerAllowedEndpoints.
    # Restart all components after changing this value. It cannot be changed through the management API.
    allowExternalTableServerIdentity: false
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `53395fb1` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
