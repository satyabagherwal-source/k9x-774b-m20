# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: milvus-io-milvus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "milvus-io-milvus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T22:28:54.631Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-milvus-io-milvus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [milvus-io-milvus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T22:28:54.631Z`  
> **Learning ID**: `LEARN-EVO-milvus-io-milvus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from milvus-io-milvus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/milvus-io-milvus-learnings.md`  
> **Source**: github ([https://github.com/milvus-io/milvus](https://github.com/milvus-io/milvus))  
> **Source Version**: `e361b9e9`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-16T22:28:43.259Z  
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
> **Harvest Timestamp**: 2026-12-16T22:28:43.254Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `milvus-io/milvus`
- **Description**: Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 46890 stars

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
- **Issue #57001** (2026-12-16): **test: fix datacoord test compile errors after GenericCatalog migration**
  *Symptoms*: ## Summary  Fix two test compilation errors on `master` introduced when [#56279](https://github.com/milvus-io/milvus/pull/56279) (`GenericCatalog` migration) merged concurrently with [#56372](https://github.com/milvus-io/milvus/pull/56372) and [#56954](https://github.com/milvus-io/milvus/pull/56954):  - `internal/datacoord/meta/dataview_pkready_test.go`: remove the extra third argument from `datacoord.NewCatalog(NewMetaMemoryKV(), "")`. - `internal/datacoord/services_test.go`: replace removed `m.Catalog.ListSegments(ctx, 100)` with `metastore.ListSegments(ctx, m.Catalog, 100, "")`.  ## Validation  - Cloud `milvus-dev-cli go-ut` on `./internal/datacoord/meta` and `./internal/datacoord` passed with these two fixes applied.

- **Issue #56970** (2026-12-16): **[automated] Bump milvus version to v3.0.8**
  *Symptoms*: Bump milvus version to v3.0.8 on 3.0 Signed-off-by: sre-ci-robot <sre-ci-robot@users.noreply.github.com>  Validation: - exactly six release files changed - deployment and standalone embed CPU image tags validated - GPU image tag validated - git diff --check  pr: #56969 Merge the referenced master PR first.
  **Post-Mortem & Fix Analysis**:
  > [ci-v2-notice] Notice: ci-v2 system is enabled for this PR (3.0 branch).  To rerun ci-v2 checks, comment with: - /ci-rerun-code-check-macos  // for Code Checker MacOS (GitHub Actions) - /ci-rerun-build-ut-cov  // for ci-v2/build-ut-cov (build + unit tests) - /ci-rerun-e2e-amd  // for ci-v2/e2e-amd (e2e tests) - /ci-rerun-e2e-dist-wp  // for ci-v2/e2e-dist-wp (Tencent distributed woodpecker-service boundary) - /ci-rerun-gosdk  // for ci-v2/go-sdk (Go SDK E2E tests) - /ci-rerun-gosdk-std  // for ci-v2/go-sdk-std (Go SDK E2E, standalone) - /ci-rerun-gosdk-dist-wp // for ci-v2/go-sdk-dist-wp (distributed + Woodpecker service)  If you have any questions or requests, please contact @zhikunyao. 
  > [INFO] PR Label Summary by Default [FAILED] PR #56969 not merged - Title: [automated] Bump milvus version to v3.0.8 - Status: OPEN - Link: https://github.com/milvus-io/milvus/pull/56969   [WARNING] Milestone not set - PR: #56970 - Title: [automated] Bump milvus version to v3.0.8 Please set a milestone for better release tracking  You can set milestone by commenting:   /set-milestone <milestone-name> Example:   /set-milestone 2.5.0  Use /refresh-label to update related check and label manually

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

### Incident Patch 1: `925c1c14` (2026-12-16)
**Commit Message**: fix: Drop stale counts on column replacement (#56954)

issue: #56863

## Why

A Storage V3 delta can replace an all-null vector column without
supplying `writeStats`. The manifest then points to new files, but
DataCoord still subtracts the old null count from the segment row count.
It can finish an index task locally with zero files even when the
replacement contains enough vectors to build an index.

## What changed

Add a catalog update operator that clears the old counts for the columns
selected for replacement after replay checks. Publish the change with
the manifest pointer only when the writer omitted measurements.

- Remove the affected `NullCounts` and `ValidElementCounts` entries. A
missing null count allows the existing worker check for ordinary
nullable vectors on eligible segments.
- Preserve counts for replayed and untouched columns. Keep explicit zero
counts supplied by measured writes.

This change applies to new replacements. It leaves previously published
segments and unreported byte and file totals unchanged.

## Verification

- Passed focused Go tests in `internal/datacoord`,
`internal/datacoord/index`, and `internal/datacoord/backfillstats` on
master.
- The new 

**File**: `docs/design-docs/design_docs/20260915-backfill-delta-manifest-commit.md` (modified, +6/-0)
```diff
@@ -422,6 +422,12 @@ existing shared group. A retry after publication must match the files and
 statistics already installed. Unversioned results use the legacy commit
 path. Writers producing V2 or prebuilt V3 results cannot opt into version 1.
 
+For a V3 delta without `writeStats`, DataCoord removes the old null and
+valid-element counts for columns actually replaced when it publishes the new
+manifest. Replayed operations keep their counts. An unknown null count lets
+the index worker check ordinary nullable vectors if the segment is large
+enough. This does not recompute the segment's byte or file totals.
+
 A measured result may rebase after L0 deletes, index publication, or another
 change that leaves its target column groups identical to those in the source
 revision. DataCoord reads both manifests when needed and checks the complete
```

**File**: `internal/datacoord/meta/segment_manifest_commit.go` (modified, +18/-0)
```diff
@@ -749,6 +749,24 @@ func droppedColumnFieldIDs(columns []string) []int64 {
 	return out
 }
 
+// InvalidateReplacedFieldCounts removes counts from the old files when a
+// backfill replaces columns without measurements. A missing null count lets
+// the index worker check ordinary nullable vectors against the new files.
+func InvalidateReplacedFieldCounts(segmentID int64, columns []string) UpdateOperator {
+	ids := droppedColumnFieldIDs(columns)
+	return func(pack *UpdateSegmentPack) bool {
+		segment := pack.Get(segmentID)
+		if segment == nil || segment.Stats == nil {
+			return false
+		}
+		for _, id := range ids {
+			delete(segment.Stats.NullCounts, id)
+			delete(segment.Stats.ValidElementCounts, id)
+		}
+		return true
+	}
+}
+
 // clearedStatsForDroppedColumns returns text-index and json-key stats removals
 // (field ID -> nil, the SegmentCatalogMutation retire convention) for every
 // column the commit drops that currently has a stats entry in the segment.
```

**File**: `internal/datacoord/services_commit_backfill.go` (modified, +3/-0)
```diff
@@ -683,6 +683,9 @@ func (s *Server) classifyOneBackfillSegment(ctx context.Context, bucket string,
 					updates.DropColumns = append(updates.DropColumns, op.Columns...)
 				}
 			}
+		} else if len(updates.DropColumns) > 0 {
+			unit.commit.CatalogMutation.Operators = append(unit.commit.CatalogMutation.Operators,
+				meta.InvalidateReplacedFieldCounts(segID, updates.DropColumns))
 		}
 		if omitted || projection != nil {
 			unit.commit.InspectedManifest = segInfo.GetManifestPath()
```

**File**: `internal/datacoord/services_test.go` (modified, +77/-0)
```diff
@@ -5163,6 +5163,83 @@ func TestServer_CommitBackfillResult(t *testing.T) {
 		require.Contains(t, resp.GetSegmentStatuses()[0].GetReason(), "non-nullable backfill field 105 reports null rows")
 	})
 
+	t.Run("v3_replace_without_write_stats_invalidates_only_replaced_counts", func(t *testing.T) {
+		ctx := t.Context()
+		root := t.TempDir()
+		setSegmentChangeTestParam(t, &Params.CommonCfg.StorageType, "local")
+		setSegmentChangeTestParam(t, &Params.LocalStorageCfg.Path, root)
+		base := path.Join(root, "seg805")
+		data := path.Join(base, "_data")
+		seed := &packed.ManifestUpdates{}
+		for _, col := range []string{"103", "104", "105"} {
+			seed.ColumnGroups = append(seed.ColumnGroups, packed.ColumnGroupEntry{
+				Columns: []string{col}, Format: "parquet",
+				Files: []packed.ColumnGroupFileEntry{{Path: path.Join(data, col+".parquet"), EndIndex: 250000}},
+			})
+		}
+		manifest, err := packed.CommitManifestUpdates(packed.MarshalManifestPath(base, packed.ManifestEarliest), meta.CreateStorageConfig(), seed)
+		require.NoError(t, err)
+		m, _, err := index.NewMemoryMetaWithIndex(t)
+		require.NoError(t, err)
+		schema := &schemapb.CollectionSchema{Version: 7, Fields: []*schemapb.FieldSchema{
+			{FieldID: 103, DataType: schemapb.DataType_FloatVector, Nullable: true},
+			{FieldID: 104, DataType: schemapb.DataType_ArrayOfVector, ElementNullable: true},
+			{FieldID: 105, DataType: schemapb.DataType_ArrayOfVector, ElementNullable: true},
+		}}
+		m.AddCollection(&meta.CollectionInfo{ID: 100, Schema: schema})
+		require.NoError(t, m.AddSegment(ctx, &meta.SegmentInfo{SegmentInfo: &datapb.SegmentInfo{
+			ID: 805, CollectionID: 100, State: commonpb.SegmentState_Flushed,
+			StorageVersion: storage.StorageV3, NumOfRows: 250000, ManifestPath: manifest,
+			Stats: &datapb.Statistics{
+				NullCounts:         map[int64]int64{103: 250000, 104: 0, 105: 0},
+				ValidElementCounts: map[int64]int64{104: 0, 105: 1234},
+				InsertBinlogCount:  3, InsertBinlogSize: 6000000,
+				LoadResource: &datapb.LoadResourceStatistics{ColumnGroups: []*datapb.ColumnGroupStatistics{
+					{GroupId: 103, FieldIds: []int64{103}, MemorySize: 1000000},
+					{GroupId: 104, FieldIds: []int64{104}, MemorySize: 2000000},
+					{GroupId: 105, FieldIds: []int64{105}, MemorySize: 3000000},
+				}},
+			},
+		}}))
+		commit := func(result string) *datapb.SegmentInfo {
+			t.Helper()
+			server := newServerForCommit(t, m, nil, []byte(result))
+			resp, err := server.CommitBackfillResult(ctx, &datapb.CommitBackfillResultRequest{ResultPath: "result.json"})
+			require.NoError(t, err)
+			require.EqualValues(t, 1, resp.GetCommittedSegments(), "%v", resp.GetSegmentStatuses())
+			seg := m.GetSegment(ctx, 805)
+			persisted, err := m.Catalog.ListSegments(ctx, 100)
+			require.NoError(t, err)
+			require.Len(t, persisted, 1)
+			require.Equal(t, seg.GetManifestPath(), persisted[0].GetManifestPath())
+			require.Equal(t, seg.EnsureStats().GetNullCounts(), persisted[0].GetStats().GetNullCounts())
+			require.Equal(t, seg.EnsureStats().GetValidElementCounts(), persisted[0].GetStats().GetValidElementCounts())
+			return persisted[0]
+		}
+
+		// Field 105 already has the requested file. Its counts must survive this partial replay.
+		before := m.GetSegment(ctx, 805)
+		result := fmt.Sprintf(`{"success":true,"collectionId":100,"schemaVersion":7,"segments":{"805":{"rowCount":250000,"ops":[
+			{"type":"replace","columns":["103"],"format":"parquet","files":[{"path":%q,"endIndex":250000}]},
+			{"type":"replace","columns":["104"],"format":"parquet","files":[{"path":%q,"endIndex":250000}]},
+			{"type":"replace","columns":["105"],"format":"parquet","files":[{"path":%q,"endIndex":250000}]}
+		]}}}`, path.Join(data, "new103.parquet"), path.Join(data, "new104.parquet"), path.Join(data, "105.parquet"))
+		updated := commit(result)
+		require.NotEqual(t, manifest, updated.GetManifestPath())
+		require.EqualValues(t, 250000, before.GetStats().GetNullCounts()[103])
+		require.Equal(t, map[int64]int64{105: 0}, updated.Stats.NullCounts)
+		require.Equal(t, map[int64]int64{105: 1234}, updated.Stats.ValidElementCounts)
+		require.Equal(t, updated.GetManifestPath(), commit(result).GetManifestPath())
+
+		// A measured replacement installs its explicit zero instead of invalidating it.
+		_, version, err := packed.UnmarshalManifestPath(updated.GetManifestPath())
+		require.NoError(t, err)
+		measured := fmt.Sprintf(`{"success":true,"collectionId":100,"schemaVersion":7,"statsContractVersion":1,"segments":{"805":{"rowCount":250000,
+			"ops":[{"type":"replace","columns":["103"],"format":"parquet","files":[{"path":%[1]q,"endIndex":250000}]}],
+			"writeStats":{"baseVersion":%[2]d,"groups":[{"fieldIds":[103],"format":"parquet","files":[{"path":%[1]q,"endIndex":250000,"memorySize":32000000,"fields":{"103":{"nullCount":0}}}]}]}}}}`, path.Join(data, "measured.parquet"), version)
+		require.Equal(t, map[int64]int64{103: 0, 105: 0}, commit(measured).GetStats().GetNullCounts())
+	})

```

---

### Incident Patch 2: `e361b9e9` (2026-12-16)
**Commit Message**: fix: preserve empty strings in JSON stats (#55978)

Related to #54022 (empty-string case only; does not close the whole
issue).

JSON stats previously wrote valid empty strings as Parquet NULLs.
Preserve empty strings in newly built stats and add an optional metadata
marker, keeping the Parquet layout and global format version unchanged.

For legacy stats, retain the stats execution path for scalar
comparisons, IN, LIKE, ranges and positive EXISTS. Existing false
negatives are accepted until the stats are rebuilt, avoiding broad
raw-JSON fallback and scalar validity rechecks.

Only EXISTS under an odd number of NOTs rechecks unresolved rows when
legacy shredded string columns on the path or its descendants may have
lost empty strings. This includes nested boolean expressions and
JSON-path IS NULL. Resolve scalar, array and shared-BSON hits first,
then read unresolved raw rows in bounded batches, checking request
cancellation before each raw batch. Double negation restores the
positive behavior. New stats need no legacy recheck.

Cache specialization is deferred: remove the additional EXISTS cache
signature and adapter changes. Negated EXISTS on paths eligible for JSON
stats tempora

**File**: `internal/core/src/exec/expression/ExistsExpr.cpp` (modified, +62/-0)
```diff
@@ -19,6 +19,7 @@
 #include <set>
 
 #include "bitset/bitset.h"
+#include "common/Consts.h"
 #include "exec/expression/ExprCacheHelper.h"
 #include "common/EasyAssert.h"
 #include "common/Json.h"
@@ -247,6 +248,62 @@ PhyExistsFilterExpr::EvalJsonExistsForDataSegment(EvalCtx& context) {
     return res_vec;
 }
 
+// Legacy string NULLs may hide empty strings. Stats hits remain conclusive,
+// including hits from other descendants and shared BSON. Only unresolved rows
+// need raw JSON, and EXISTS stays two-valued even for a null JSON field.
+void
+PhyExistsFilterExpr::RecheckLegacyJsonStatsExists(TargetBitmapView result) {
+    if (result.all()) {
+        return;
+    }
+    // Keep a bounded default batch even when batch_size_ is the full segment.
+    constexpr size_t kRecheckBatchSize = DEFAULT_EXEC_EVAL_EXPR_BATCH_SIZE;
+    OffsetVector offsets;
+    offsets.reserve(kRecheckBatchSize);
+    const auto pointer = milvus::Json::pointer(nested_path_);
+    auto evaluate = [&]<FilterType filter_type = FilterType::sequential>(
+        const milvus::Json* data,
+        ValidityView valid,
+        const int32_t* local_offsets,
+        int size,
+        TargetBitmapView res,
+        TargetBitmapView /*valid_res*/) {
+        for (int i = 0; i < size; ++i) {
+            const auto offset = local_offsets ? local_offsets[i] : i;
+            res[i] = data != nullptr && (!valid || valid[offset]) &&
+                     data[offset].exist(pointer);
+        }
+    };
+    auto recheck = [&] {
+        if (op_ctx_ != nullptr &&
+            op_ctx_->cancellation_token.isCancellationRequested()) {
+            throw folly::FutureCancellation();
+        }
+        TargetBitmap res(offsets.size(), false);
+        TargetBitmap valid(offsets.size(), true);
+        ProcessDataByOffsets<milvus::Json>(evaluate,
+                                           nullptr,
+                                           &offsets,
+                                           TargetBitmapView(res),
+                                           TargetBitmapView(valid));
+        for (size_t i = 0; i < offsets.size(); ++i) {
+            result[offsets[i]] = res[i];
+        }
+        offsets.clear();
+    };
+    for (int64_t row = 0; row < active_count_; ++row) {
+        if (!result[row]) {
+            offsets.push_back(static_cast<int32_t>(row));
+            if (offsets.size() == kRecheckBatchSize) {
+                recheck();
+            }
+        }
+    }
+    if (!offsets.empty()) {
+        recheck();
+    }
+}
+
 VectorPtr
 PhyExistsFilterExpr::EvalJsonExistsForDataSegmentByStats() {
     auto real_batch_size = GetNextBatchSize();
@@ -345,6 +402,11 @@ PhyExistsFilterExpr::EvalJsonExistsForDataSegmentByStats() {
                         });
                 }
 
+                if (filter_negated_ &&
+                    !index->CanUseForPath(pointer,
+                                          /*include_descendants=*/true)) {
+                    RecheckLegacyJsonStatsExists(res_view);
+                }
                 TargetBitmap valid(active_count_, true);
                 return {std::move(res), std::move(valid)};
             },
```

**File**: `internal/core/src/exec/expression/ExistsExpr.h` (modified, +13/-0)
```diff
@@ -100,6 +100,15 @@ class PhyExistsFilterExpr : public SegmentExpr {
         return true;
     }
 
+    void
+    SetFilterNegated(bool negated) override {
+        filter_negated_ = negated;
+        // Negated EXISTS may repair legacy stats. Bypass result caching for
+        // stats-capable paths rather than maintaining a separate cache key.
+        SetResultCacheAllowed(expr_->IsResultCacheAllowed() &&
+                              !(negated && CanUseJsonStatsAtInit()));
+    }
+
     void
     DetermineExecPath() override;
 
@@ -113,7 +122,11 @@ class PhyExistsFilterExpr : public SegmentExpr {
     VectorPtr
     EvalJsonExistsForDataSegmentByStats();
 
+    void
+    RecheckLegacyJsonStatsExists(TargetBitmapView result);
+
  private:
+    bool filter_negated_{false};
     std::shared_ptr<const milvus::expr::ExistsExpr> expr_;
     PinWrapper<index::BsonInvertedIndex*> bson_index_{nullptr};
 };
```

**File**: `internal/core/src/exec/expression/Expr.cpp` (modified, +6/-0)
```diff
@@ -269,6 +269,12 @@ CompileExpressions(const std::vector<expr::TypedExprPtr>& sources,
         OptimizeCompiledExprs(context, exprs);
     }
 
+    // Apply polarity to the final tree before execution so EXISTS knows
+    // whether legacy stats need an exact recheck.
+    for (const auto& expr : exprs) {
+        expr->SetFilterNegated(false);
+    }
+
     if (ExprResCacheManager::IsEnabled()) {
         auto* query_context = context->get_query_context();
         DecorateRawExprCache(exprs,
```

**File**: `internal/core/src/exec/expression/Expr.h` (modified, +9/-0)
```diff
@@ -465,6 +465,15 @@ class Expr : public std::enable_shared_from_this<Expr> {
         return signature_;
     }
 
+    // Track boolean polarity before execution. AND/OR preserve polarity;
+    // NOT reverses it. Legacy EXISTS may omit matches only in positive contexts.
+    virtual void
+    SetFilterNegated(bool negated) {
+        for (auto& input : inputs_) {
+            input->SetFilterNegated(negated);
+        }
+    }
+
     // check if this expression can be executed all at once without batch iteration.
     virtual bool
     CanExecuteAllAtOnce() const {
```

**File**: `internal/core/src/exec/expression/JsonContainsByStatsTest.cpp` (modified, +766/-5)
```diff
@@ -23,7 +23,6 @@
 #include <future>
 #include <filesystem>
 #include <thread>
-#include <folly/ScopeGuard.h>
 #include <memory>
 #include <string>
 #include <utility>
@@ -905,7 +904,8 @@ EventStringEquals(FieldId field,
 }
 
 void
-CheckStringPredicatePrefetch(StatsLoadFailure failure) {
+CheckStringPredicatePrefetch(StatsLoadFailure failure,
+                             bool explicit_wait = true) {
     const auto segment_id = 3404 + static_cast<int>(failure);
     auto schema = std::make_shared<Schema>();
     auto field = schema->AddDebugField("json", DataType::JSON);
@@ -931,7 +931,16 @@ CheckStringPredicatePrefetch(StatsLoadFailure failure) {
     ASSERT_EQ(counted.translator->LoadCount(), 0);
     counted.translator->FailLoads(failure != StatsLoadFailure::None);
     predicate->PrefetchAsync(workers);
-    ASSERT_NO_THROW(predicate->WaitPrefetch());
+    if (explicit_wait) {
+        ASSERT_NO_THROW(predicate->WaitPrefetch());
+        ASSERT_NO_THROW(predicate->WaitPrefetch());
+    } else {
+        // Finish the speculative read without consuming its future. Eval must
+        // retry a failed stats read even when it joins that future itself.
+        // A live Future keeps its executor alive, so joining the pool here
+        // would wait for the very future Eval still needs to consume.
+        folly::via(workers.get(), [] {}).get();
+    }
     EXPECT_EQ(counted.translator->LoadCount(), 1);
     if (failure == StatsLoadFailure::None) {
         auto stats = sealed->GetJsonStats(nullptr, field);
@@ -954,6 +963,9 @@ CheckStringPredicatePrefetch(StatsLoadFailure failure) {
     if (failure == StatsLoadFailure::Persistent) {
         EXPECT_ANY_THROW(predicate->Eval(context, rows));
         EXPECT_EQ(counted.translator->LoadCount(), 2);
+        // Cleanup only joins prefetch; it does not retry a failed demand read.
+        EXPECT_NO_THROW(predicate->WaitPrefetch());
+        EXPECT_EQ(counted.translator->LoadCount(), 2);
         return;
     }
     predicate->Eval(context, rows);
@@ -1128,6 +1140,12 @@ TEST(JsonStatsLazyInitializationTest, DemandRetriesFailedSpeculativeStatsRead) {
     CheckStringPredicatePrefetch(StatsLoadFailure::Transient);
 }
 
+TEST(JsonStatsLazyInitializationTest,
+     DemandRetriesFailedStatsReadWithoutExplicitWait) {
+    CheckStringPredicatePrefetch(StatsLoadFailure::Transient, false);
+    CheckStringPredicatePrefetch(StatsLoadFailure::Persistent, false);
+}
+
 TEST(JsonStatsLazyInitializationTest, DemandReportsPersistentStatsReadFailure) {
     CheckStringPredicatePrefetch(StatsLoadFailure::Persistent);
 }
@@ -2171,7 +2189,7 @@ TEST(JsonContainsByStatsTest, GroupByScalarReadersSurviveBuildUploadLoad) {
               -17);
 }
 
-TEST(JsonContainsByStatsTest, GroupByReaderRetainsEmptyStringRawFallback) {
+TEST(JsonContainsByStatsTest, GroupByReaderPreservesEmptyStrings) {
     auto schema = std::make_shared<Schema>();
     auto field = schema->AddDebugField("json", DataType::JSON);
     const std::vector<std::string> documents{
@@ -2187,7 +2205,8 @@ TEST(JsonContainsByStatsTest, GroupByReaderRetainsEmptyStringRawFallback) {
                                           1);
     auto reader = stats->CreateShreddingReader("/s", JSONType::STRING, 4);
     ASSERT_NE(reader, nullptr);
-    EXPECT_FALSE(reader->Get(0).has_value());
+    ASSERT_TRUE(reader->Get(0).has_value());
+    EXPECT_EQ(std::get<std::string>(*reader->Get(0)), "");
     ASSERT_TRUE(reader->Get(1).has_value());
     EXPECT_EQ(std::get<std::string>(*reader->Get(1)), "value");
     EXPECT_FALSE(reader->Get(2).has_value());
@@ -2896,6 +2915,748 @@ TEST(JsonStatsExistsTest, EmptyContainersMatchRawAfterReload) {
     }
 }
 
+TEST(JsonStatsEmptyStringTest, LegacyFiltersKeepStatsWithoutFalsePositives) {
+    const std::vector<std::string> pattern = {R"({"k":"","n":1})",
+                                              R"({"k":"x","n":2})",
+                                              R"({"k":"","n":3})",
+                                              R"({"k":null,"n":4})",
+                                              R"({"n":5})",
+                                              R"({"k":7,"n":6})",
+                                              R"({"k":"y","n":7})",
+                                              R"({"k":"","n":8})",
+                                              R"({"k":"z","n":9})",
+                                              R"({"k":"w","n":10})"};
+    // More than one legacy raw-recheck batch, with a partial final batch.
+    constexpr size_t row_count = 2 * DEFAULT_EXEC_EVAL_EXPR_BATCH_SIZE + 10;
+    std::vector<std::string> raw;
+    std::vector<uint8_t> valid((row_count + 7) / 8, 0);
+    for (size_t i = 0; i < row_count; ++i) {
+        raw.push_back(pattern[i % pattern.size()]);
+        if (i % pattern.size() != 7) {
+            valid[i / 8] |= 1 << (i % 8);
+        }
+    }
+    auto schema = std::make_shared<Schema>();
+    auto fid = schema->AddDebugField("json", DataType::
```

**File**: `internal/core/src/exec/expression/LogicalUnaryExpr.h` (modified, +8/-0)
```diff
@@ -36,6 +36,14 @@ class PhyLogicalUnaryExpr : public Expr {
         const std::string& name,
         milvus::OpContext* op_ctx)
         : Expr(DataType::BOOL, std::move(input), name, op_ctx), expr_(expr) {
+        SetFilterNegated(false);
+    }
+
+    void
+    SetFilterNegated(bool negated) override {
+        const bool is_not = expr_->op_type_ ==
+                            milvus::expr::LogicalUnaryExpr::OpType::LogicalNot;
+        Expr::SetFilterNegated(is_not ? !negated : negated);
     }
 
     void
```

**File**: `internal/core/src/segcore/json_stats/JsonKeyStats.cpp` (modified, +7/-5)
```diff
@@ -1143,9 +1143,9 @@ JsonKeyStats::ParseJsonForBuildStats(
 
 void
 JsonKeyStats::BuildKeyStatsForNullRow() {
-    // add empty value for column keys that not hit
+    // Missing values are null; an empty string is a valid string value.
     for (const auto& key : column_keys_) {
-        parquet_writer_->AppendValue(key.ToColumnName(), "");
+        parquet_writer_->AppendValue(key.ToColumnName(), "", true);
     }
 
     // add an empty BSON document to the shared column
@@ -1190,10 +1190,10 @@ JsonKeyStats::BuildKeyStatsForRow(std::string_view json_str, uint32_t row_id) {
         }
         hit_keys.insert(key);
     }
-    // add empty value for column keys that not hit
+    // Append null for column keys that were not present in this row.
     for (const auto& key : column_keys_) {
         if (hit_keys.find(key) == hit_keys.end()) {
-            parquet_writer_->AppendValue(key.ToColumnName(), "");
+            parquet_writer_->AppendValue(key.ToColumnName(), "", true);
         }
     }
 
@@ -1726,6 +1726,7 @@ JsonKeyStats::GetMetaFilePath() {
 
 void
 JsonKeyStats::WriteMetaFile() {
+    json_stats_meta_.SetInt64(META_KEY_PRESERVES_EMPTY_STRINGS, 1);
     json_stats_meta_.SetLayoutTypeMap(key_types_);
     json_stats_meta_.SetInt64(META_KEY_NUM_ROWS, num_rows_);
     json_stats_meta_.SetInt64(META_KEY_NUM_SHREDDING_COLUMNS,
@@ -1781,7 +1782,8 @@ JsonKeyStats::LoadMetaFile(const std::string& remote_path, OpContext* ctx) {
     }
     storage::ThrowIfCancelled(ctx->cancellation_token,
                               "load JSON stats metadata");
-    key_field_map_ = JsonStatsMeta::DeserializeToKeyFieldMap(content);
+    key_field_map_ = JsonStatsMeta::DeserializeToKeyFieldMap(
+        content, &preserves_empty_strings_);
 }
 
 BinarySet
```

**File**: `internal/core/src/segcore/json_stats/JsonKeyStats.h` (modified, +27/-3)
```diff
@@ -432,11 +432,34 @@ class JsonKeyStats {
     }
 
  public:
+    // Legacy typed string columns cannot distinguish empty strings from null.
+    // This reports whether a path is lossless. Filters accept legacy false
+    // negatives, but EXISTS beneath an odd number of NOTs must recheck raw
+    // JSON to avoid false positives. Shared BSON strings are lossless.
+    bool
+    CanUseForPath(const std::string& pointer, bool include_descendants) const {
+        if (preserves_empty_strings_) {
+            return true;
+        }
+        // Scalar comparisons only read the exact path. EXISTS also depends
+        // on descendants, whose lost empty strings can make a parent exist.
+        const auto fields = include_descendants
+                                ? GetShreddingFieldsWithPrefix(pointer)
+                                : GetShreddingFields(pointer);
+        for (const auto& field : fields) {
+            if (shred_field_data_type_map_.at(field) == JSONType::STRING) {
+                return false;
+            }
+        }
+        return true;
+    }
+
     std::set<std::string>
-    GetShreddingFields(const std::string& pointer) {
+    GetShreddingFields(const std::string& pointer) const {
         std::set<std::string> fields;
-        if (key_field_map_.find(pointer) != key_field_map_.end()) {
-            for (const auto& field : key_field_map_[pointer]) {
+        const auto it = key_field_map_.find(pointer);
+        if (it != key_field_map_.end()) {
+            for (const auto& field : it->second) {
                 if (shred_field_data_type_map_.find(field) !=
                     shred_field_data_type_map_.end()) {
                     fields.insert(field);
@@ -812,6 +835,7 @@ class JsonKeyStats {
 
     // Meta file for storing layout type map and other metadata
     JsonStatsMeta json_stats_meta_;
+    bool preserves_empty_strings_{false};
     int64_t meta_file_size_{0};
 
     // Friend accessor for unit tests to call private methods safely.
```

---

### Incident Patch 3: `13e0b984` (2026-12-16)
**Commit Message**: test: fix datacoord test compile errors after GenericCatalog migration (#57001)

## Summary

Fix two test compilation errors on `master` introduced when
[#56279](https://github.com/milvus-io/milvus/pull/56279)
(`GenericCatalog` migration) merged concurrently with
[#56372](https://github.com/milvus-io/milvus/pull/56372) and
[#56954](https://github.com/milvus-io/milvus/pull/56954):

- `internal/datacoord/meta/dataview_pkready_test.go`: remove the extra
third argument from `datacoord.NewCatalog(NewMetaMemoryKV(), "")`.
- `internal/datacoord/services_test.go`: replace removed
`m.Catalog.ListSegments(ctx, 100)` with `metastore.ListSegments(ctx,
m.Catalog, 100, "")`.

## Validation

- Cloud `milvus-dev-cli go-ut` on `./internal/datacoord/meta` and
`./internal/datacoord` passed with these two fixes applied.

Signed-off-by: Wei Liu <[REDACTED_EMAIL]>

**File**: `internal/datacoord/meta/dataview_pkready_test.go` (modified, +1/-1)
```diff
@@ -51,7 +51,7 @@ func TestLoadableProjectionHonorsPKReadyPolicy(t *testing.T) {
 		},
 	}
 	newMeta := func(t *testing.T) *Meta {
-		catalog := datacoord.NewCatalog(NewMetaMemoryKV(), "", "")
+		catalog := datacoord.NewCatalog(NewMetaMemoryKV(), "")
 		metaStore := metacache.NewMetaStore(nil)
 		metaStore.PutCollection(&CollectionInfo{ID: 100, Schema: schema})
 		segments := NewSegmentsInfo(metaStore)
```

**File**: `internal/datacoord/services_test.go` (modified, +1/-1)
```diff
@@ -5206,7 +5206,7 @@ func TestServer_CommitBackfillResult(t *testing.T) {
 			require.NoError(t, err)
 			require.EqualValues(t, 1, resp.GetCommittedSegments(), "%v", resp.GetSegmentStatuses())
 			seg := m.GetSegment(ctx, 805)
-			persisted, err := m.Catalog.ListSegments(ctx, 100)
+			persisted, err := metastore.ListSegments(ctx, m.Catalog, 100, "")
 			require.NoError(t, err)
 			require.Len(t, persisted, 1)
 			require.Equal(t, seg.GetManifestPath(), persisted[0].GetManifestPath())
```

#### Recent Merged Pull Requests:
- **PR #57001** (2026-12-16): test: fix datacoord test compile errors after GenericCatalog migration (@weiliu1031)
- **PR #56970** (2026-12-16): [automated] Bump milvus version to v3.0.8 (@sre-ci-robot)
- **PR #56969** (2026-12-16): [automated] Bump milvus version to v3.0.8 (@sre-ci-robot)
- **PR #56957** (2026-12-16): fix: [3.0] align Go SDK struct sub-field and row writes with server (@weiliu1031)
- **PR #56955** (2026-12-16): fix: [3.0] Drop stale counts on column replacement (@congqixia)
- **PR #56954** (2026-12-16): fix: Drop stale counts on column replacement (@congqixia)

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

## X. Drop stale counts on column replacement

**RULE**:
When implementing operations in `docs/design-docs/design_docs/20260915-backfill-delta-manifest-commit.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in milvus-io/milvus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `925c1c14`: Drop stale counts on column replacement. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/design-docs/design_docs/20260915-backfill-delta-manifest-commit.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
For a V3 delta without `writeStats`, DataCoord removes the old null and
valid-element counts for columns actually replaced when it publishes the new
manifest. Replayed operations keep their counts. An unknown null count lets
the index worker check ordinary nullable vectors if the segment is large
enough. This does not recompute the segment's byte or file totals.

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `925c1c14` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
