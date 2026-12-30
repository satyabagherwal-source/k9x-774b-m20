# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: apache-incubator-pegasus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-incubator-pegasus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T17:38:47.733Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-incubator-pegasus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-incubator-pegasus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T17:38:47.733Z`  
> **Learning ID**: `LEARN-EVO-apache-incubator-pegasus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-incubator-pegasus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-incubator-pegasus-learnings.md`  
> **Source**: github ([https://github.com/apache/incubator-pegasus](https://github.com/apache/incubator-pegasus))  
> **Source Version**: `54cf831f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T17:37:49.883Z  
> **Learning ID**: `learn-github-apache-incubator-pegasus`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): apache/incubator-pegasus

> **Canonical Artifact**: `07_PROJECT_LEARNING/apache-incubator-pegasus-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/apache/incubator-pegasus](https://github.com/apache/incubator-pegasus))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T17:37:49.876Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `apache/incubator-pegasus`
- **Description**: Apache Pegasus - A horizontally scalable, strongly consistent and high-performance key-value store
- **Primary Language / Ecosystem**: C++
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2071 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `admin-cli/cmd/utils.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package cmd

import "strings"

// filterStringWithPrefix returns strings with the same prefix.
// This function is commonly used for the auto-completion of commands.
func filterStringWithPrefix(strs []string, prefix string) []string {
	var result []string
	for _, s := range strs {
		if strings.HasPrefix(s, prefix) {
			result = append(result, s)
		}
	}
	return result
}

```

### Core Architecture Module: `admin-cli/util/common_utils.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package util

import (
	"fmt"
	"reflect"
	"sort"
	"strconv"
	"strings"
	"time"

	"github.com/apache/incubator-pegasus/go-client/idl/base"
)

func Str2Gpid(gpid string) (*base.Gpid, error) {
	splitResult := strings.Split(gpid, ".")
	if len(splitResult) < 2 {
		return &base.Gpid{}, fmt.Errorf("Invalid gpid format [%s]", gpid)
	}

	appID, err := strconv.ParseInt(splitResult[0], 10, 32)

	if err != nil {
		return &base.Gpid{}, fmt.Errorf("Invalid gpid format [%s]", gpid)
	}

	partitionID, err := strconv.ParseInt(splitResult[1], 10, 32)
	if err != nil {
		return &base.Gpid{}, fmt.Errorf("Invalid gpid format [%s]", gpid)
	}

	return &base.Gpid{Appid: int32(appID), PartitionIndex: int32(partitionID)}, nil
}

func SortStructsByField(structs []interface{}, key string) {
	sort.Slice(structs, func(i, j int) bool {
		v1 := reflect.ValueOf(structs[i]).FieldByName(key)
		v2 := reflect.ValueOf(structs[j]).FieldByName(key)

		if v1.Type().Name() == "string" {
			return strings.Compare(v1.String(), v2.String()) < 0
		}

		if v1.Type().Name() == "int" || v1.Type().Name() == "int64" {
			return v1.Int() < v2.Int()
		}

		if v1.Type().Name() == "float64" {
			return v1.Float() < v2.Float()
		}

		panic(fmt.Sprintf("Not support sort %s", v1.Type().Name()))

	})
}

func FormatDate(date int64) string {
	if date != 0 {
		return time.Unix(date, 0).Format("2006-01-02")
	}
	return "unknown"
}

```

### Core Architecture Module: `admin-cli/util/http_client.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package util

import (
	"context"
	"fmt"
	"sync"
	"time"

	"github.com/go-resty/resty/v2"
)

type Arguments struct {
	Name  string
	Value string
}

type Result struct {
	Resp string
	Err  error
}

type HTTPRequestFunc func(addr string, args Arguments) (string, error)

func BatchCallHTTP(nodes []*PegasusNode, request HTTPRequestFunc, args Arguments) map[string]*Result {
	results := make(map[string]*Result)

	var mu sync.Mutex
	var wg sync.WaitGroup
	wg.Add(len(nodes))
	for _, n := range nodes {
		go func(node *PegasusNode) {
			_, cancel := context.WithTimeout(context.Background(), time.Second*10)
			defer cancel()
			result, err := request(node.TCPAddr(), args)
			mu.Lock()
			if err != nil {
				results[node.CombinedAddr()] = &Result{Err: err}
			} else {
				results[node.CombinedAddr()] = &Result{Resp: result}
			}
			mu.Unlock()
			wg.Done()
		}(n)
	}
	wg.Wait()

	return results
}

func CallHTTPGet(url string) (string, error) {
	resp, err := resty.New().SetTimeout(time.Second * 10).R().Get(url)
	if err != nil {
		return "", fmt.Errorf("failed to call \"%s\": %s", url, err)
	}
	if resp.StatusCode() != 200 {
		return "", fmt.Errorf("failed to call \"%s\": code=%d", url, resp.StatusCode())
	}
	return string(resp.Body()), nil
}

```

### Core Architecture Module: `admin-cli/util/pegasus_node.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package util

import (
	"fmt"
	"net"
	"strings"
	"sync"

	"github.com/apache/incubator-pegasus/collector/aggregate"
	"github.com/apache/incubator-pegasus/go-client/idl/base"
	"github.com/apache/incubator-pegasus/go-client/session"
)

// PegasusNode is a representation of MetaServer and ReplicaServer.
// Compared to session.NodeSession, it extends with more detailed information.
type PegasusNode struct {
	// the session is nil by default, it will be initialized only when needed.
	session session.NodeSession

	IP net.IP

	Port int

	Hostname string

	Type session.NodeType
}

// TCPAddr returns the tcp address of the node
func (n *PegasusNode) TCPAddr() string {
	return fmt.Sprintf("%s:%d", n.IP.String(), n.Port)
}

// CombinedAddr returns a string combining with tcp address and hostname.
func (n *PegasusNode) CombinedAddr() string {
	return fmt.Sprintf("%s(%s)", n.Hostname, n.TCPAddr())
}

func (n *PegasusNode) String() string {
	return fmt.Sprintf("[%s]%s", n.Type, n.CombinedAddr())
}

// Replica returns a ReplicaSession if this node is a ReplicaServer.
// Will initialize the TCP connection.
func (n *PegasusNode) Replica() *session.ReplicaSession {
	if n.Type != session.NodeTypeReplica {
		panic(fmt.Sprintf("%s is not replica", n))
	}
	if n.session == nil {
		n.session = session.NewNodeSession(n.TCPAddr(), session.NodeTypeReplica)
	}
	return &session.ReplicaSession{NodeSession: n.session}
}

// Session returns a tcp session to the node.
// Will initialize the TCP connection.
func (n *PegasusNode) Session() session.NodeSession {
	if n.session == nil {
		n.session = session.NewNodeSession(n.TCPAddr(), session.NodeTypeReplica)
	}
	return n.session
}

func (n *PegasusNode) RPCAddress() *base.RPCAddress {
	return base.NewRPCAddress(n.IP, n.Port)
}

func (n *PegasusNode) Close() error {
	if n.session != nil {
		return n.session.Close()
	}
	return nil
}

// NewNodeFromTCPAddr creates a node from tcp address.
// NOTE:
//   - Will not initialize TCP connection unless needed.
//   - Should not be called too frequently because it costs 1 DNS resolution.
func NewNodeFromTCPAddr(addr string, ntype session.NodeType) *PegasusNode {
	tcpAddr, err := net.ResolveTCPAddr("tcp", addr)
	if err != nil {
		// the addr given is always trusted
		panic(err)
	}

	n := &PegasusNode{
		IP:   tcpAddr.IP,
		Port: tcpAddr.Port,
		Type: ntype,
	}
	n.resolveIP()
	return n
}

func (n *PegasusNode) resolveIP() {
	hostnames, err := net.LookupAddr(n.IP.String())
	if err != nil {
		n.Hostname = "unknown"
	} else {
		n.Hostname = strings.TrimSuffix(hostnames[0], ".")
	}
}

// PegasusNodeManager manages the sessions of all types of Pegasus node.
type PegasusNodeManager struct {
	// filled on initialization, won't be updated after that.
	MetaAddresses []string

	// a cache for nodes, to prevent unnecessary hostname resolving
	// in each PegasusNode creation.
	mu               sync.RWMutex
	replicaAddresses []string
	nodes            map[string]*PegasusNode
}

// NewPegasusNodeManager creates a PegasusNodeManager.
func NewPegasusNodeManager(metaAddrs []string, replicaAddrs []string) *PegasusNodeManager {
	m := &PegasusNodeManager{
		MetaAddresses:    metaAddrs,
		replicaAddresses: replicaAddrs,
		nodes:            make(map[string]*PegasusNode),
	}
	for _, addr := range metaAddrs {
		n := NewNodeFromTCPAddr(addr, session.NodeTypeMeta)
		m.nodes[n.TCPAddr()] = n
	}
	for _, addr := range replicaAddrs {
		n := NewNodeFromTCPAddr(addr, session.NodeTypeReplica)
		m.nodes[n.TCPAddr()] = n
	}
	return m
}

// MustGetReplica returns a replica node even if it doens't exist before.
// User should assure the validity of the given info.
func (m *PegasusNodeManager) MustGetReplica(addr string) *PegasusNode {
	n, err := m.GetNode(addr, session.NodeTypeReplica)
	if err != nil {
		n = NewNodeFromTCPAddr(addr, session.NodeTypeReplica)
		m.mu.Lock()
		m.nodes[addr] = n
		m.replicaAddresses = append(m.replicaAddresses, addr)
		m.mu.Unlock()
	}
	return n
}

// GetNode returns the specified node if it exists.
func (m *PegasusNodeManager) GetNode(addr string, ntype session.NodeType) (*PegasusNode, error) {
	m.mu.RLock()
	defer m.mu.RUnlock()

	if n, ok := m.nodes[addr]; ok { // node exists
		if n.Type != ntype {
			return nil, fmt.Errorf("node(%s) is not %s", n, ntype)
		}
		return n, nil
	}
	node, err := m.getNodeFromHost(addr, ntype)
	if err == nil {
		return node, nil
	}
	return nil, err
}

func (m *PegasusNodeManager) getNodeFromHost(hostPort string, ntype session.NodeType) (*PegasusNode, error) {
	for _, node := range m.nodes {
		if fmt.Sprintf("%s:%d", node.Hostname, node.Port) == hostPort {
			if node.Type != ntype {
				return nil, fmt.Errorf("node(%s) is not %s", node, ntype)
			}
			return node, nil
		}
	}

	return nil, fmt.Errorf("Invalid node %s", hostPort)
}

// GetAllNodes returns all nodes that matches the type. The result could be inconsistent
// with the latest cluster state. Please use MetaManager.ListNodes whenever possible.
func (m *PegasusNodeManager) GetAllNodes(ntype session.NodeType) []*PegasusNode {
	m.mu.RLock()
	defer m.mu.RUnlock()

	var result []*PegasusNode
	for _, n := range m.nodes {
		if n.Type == ntype {
			result = append(result, n)
		}
	}
	return result
}

func (m *PegasusNodeManager) GetPerfSession(addr string, ntype session.NodeType) *aggregate.PerfSession {
	node, err := m.GetNode(addr, ntype)
	if err != nil {
		panic(fmt.Sprintf("Get PerfSession %s error %s", addr, err))
	}

	return aggregate.WrapPerf(addr, node.session)
}

func (m *PegasusNodeManager) CloseAllNodes() error {
	var errorStrings []string
	for _, n := range m.nodes {
		err := n.Close()
		if err != nil {
			errorStrings = append(errorStrings, err.Error())
		}
	}
	if len(errorStrings) != 0 {
		return fmt.Errorf("%s", strings.Join(errorStrings, "\n"))
	}
	return nil
}

```

### Core Architecture Module: `admin-cli/util/perf_counter.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package util

import (
	"strings"

	"github.com/apache/incubator-pegasus/collector/aggregate"
)

func GetPartitionStat(perfSession *aggregate.PerfSession, counter string) map[string]float64 {
	// gpid->value
	partitionStats := make(map[string]float64)
	stats, err := perfSession.GetPerfCounters(counter)
	if err != nil {
		panic(err)
	}

	for _, stat := range stats {
		ret := strings.Split(stat.Name, "@")
		partitionStats[ret[1]] = stat.Value
	}
	return partitionStats
}

// GetNodeStats returns a mapping of [node address => node stats]
func GetNodeStats(perfClient *aggregate.PerfClient) (map[string]*aggregate.NodeStat, error) {
	var nodesStats = make(map[string]*aggregate.NodeStat)

	nodes, err := perfClient.GetNodeStats("replica")
	if err != nil {
		return nil, err
	}
	for _, node := range nodes {
		nodesStats[node.Addr] = &aggregate.NodeStat{
			Addr:  node.Addr,
			Stats: make(map[string]float64),
		}
	}
	for _, node := range nodes {
		for name, value := range node.Stats {
			name = getCounterName(name)
			nodesStats[node.Addr].Stats[name] += value
		}
	}
	return nodesStats, nil
}

func getCounterName(name string) string {
	ret := strings.Split(name, "@")
	if len(ret) != 0 {
		return ret[0]
	}
	return name
}

```

### Core Architecture Module: `collector/aggregate/hook.go`
```
// Licensed to the Apache Software Foundation (ASF) under one
// or more contributor license agreements.  See the NOTICE file
// distributed with this work for additional information
// regarding copyright ownership.  The ASF licenses this file
// to you under the Apache License, Version 2.0 (the
// "License"); you may not use this file except in compliance
// with the License.  You may obtain a copy of the License at
//
//   http://www.apache.org/licenses/LICENSE-2.0
//
// Unless required by applicable law or agreed to in writing,
// software distributed under the License is distributed on an
// "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
// KIND, either express or implied.  See the License for the
// specific language governing permissions and limitations
// under the License.

package aggregate

import "sync"

// HookAfterTableStatEmitted is a hook of event that new TableStats are generated.
// Each call of the hook handles a batch of tables.
type HookAfterTableStatEmitted func(stats []TableStats, allStats ClusterStats)

// AddHookAfterTableStatEmitted adds a hook of event that a new TableStats is generated.
func AddHookAfterTableStatEmitted(hk HookAfterTableStatEmitted) {
	m := &hooksManager
	m.lock.Lock()
	defer m.lock.Unlock()
	m.emittedHooks = append(m.emittedHooks, hk)
}

// HookAfterTableDropped is a hook of event that a table is dropped.
type HookAfterTableDropped func(appID int)

// AddHookAfterTableDropped adds a hook of event that a table is dropped.
func AddHookAfterTableDropped(hk HookAfterTableDropped) {
	m := &hooksManager
	m.lock.Lock()
	defer m.lock.Unlock()
	m.droppedHooks = append(m.droppedHooks, hk)
}

type tableStatsHooksManager struct {
	lock         sync.RWMutex
	emittedHooks []HookAfterTableStatEmitted
	droppedHooks []HookAfterTableDropped
}

func (m *tableStatsHooksManager) afterTableStatsEmitted(stats []TableStats, allStat ClusterStats) {
	m.lock.RLock()
	defer m.lock.RUnlock()

	for _, hook := range m.emittedHooks {
		hook(stats, allStat)
	}
}

func (m *tableStatsHooksManager) afterTableDropped(appID int32) {
	m.lock.RLock()
	defer m.lock.RUnlock()

	for _, hook := range m.droppedHooks {
		hook(int(appID))
	}
}

var hooksManager tableStatsHooksManager

```

### Core Architecture Module: `go-client/idl/utils/GoUnusedProtection__.go`
```
// Autogenerated by Thrift Compiler (0.13.0)
// DO NOT EDIT UNLESS YOU ARE SURE THAT YOU KNOW WHAT YOU ARE DOING

package utils

var GoUnusedProtection__ int

```

### Core Architecture Module: `go-client/idl/utils/utils-consts.go`
```
// Autogenerated by Thrift Compiler (0.13.0)
// DO NOT EDIT UNLESS YOU ARE SURE THAT YOU KNOW WHAT YOU ARE DOING

package utils

import (
	"bytes"
	"context"
	"fmt"
	"github.com/apache/thrift/lib/go/thrift"
	"reflect"
)

// (needed to ensure safety because of naive import list construction.)
var _ = thrift.ZERO
var _ = fmt.Printf
var _ = context.Background
var _ = reflect.DeepEqual
var _ = bytes.Equal

func init() {
}

```

### Core Architecture Module: `go-client/idl/utils/utils.go`
```
// Autogenerated by Thrift Compiler (0.13.0)
// DO NOT EDIT UNLESS YOU ARE SURE THAT YOU KNOW WHAT YOU ARE DOING

package utils

import (
	"bytes"
	"context"
	"database/sql/driver"
	"errors"
	"fmt"
	"github.com/apache/thrift/lib/go/thrift"
	"reflect"
)

// (needed to ensure safety because of naive import list construction.)
var _ = thrift.ZERO
var _ = fmt.Printf
var _ = context.Background
var _ = reflect.DeepEqual
var _ = bytes.Equal

type PatternMatchType int64

const (
	PatternMatchType_PMT_INVALID        PatternMatchType = 0
	PatternMatchType_PMT_MATCH_ALL      PatternMatchType = 1
	PatternMatchType_PMT_MATCH_EXACT    PatternMatchType = 2
	PatternMatchType_PMT_MATCH_ANYWHERE PatternMatchType = 3
	PatternMatchType_PMT_MATCH_PREFIX   PatternMatchType = 4
	PatternMatchType_PMT_MATCH_POSTFIX  PatternMatchType = 5
	PatternMatchType_PMT_MATCH_REGEX    PatternMatchType = 6
)

func (p PatternMatchType) String() string {
	switch p {
	case PatternMatchType_PMT_INVALID:
		return "PMT_INVALID"
	case PatternMatchType_PMT_MATCH_ALL:
		return "PMT_MATCH_ALL"
	case PatternMatchType_PMT_MATCH_EXACT:
		return "PMT_MATCH_EXACT"
	case PatternMatchType_PMT_MATCH_ANYWHERE:
		return "PMT_MATCH_ANYWHERE"
	case PatternMatchType_PMT_MATCH_PREFIX:
		return "PMT_MATCH_PREFIX"
	case PatternMatchType_PMT_MATCH_POSTFIX:
		return "PMT_MATCH_POSTFIX"
	case PatternMatchType_PMT_MATCH_REGEX:
		return "PMT_MATCH_REGEX"
	}
	return "<UNSET>"
}

func PatternMatchTypeFromString(s string) (PatternMatchType, error) {
	switch s {
	case "PMT_INVALID":
		return PatternMatchType_PMT_INVALID, nil
	case "PMT_MATCH_ALL":
		return PatternMatchType_PMT_MATCH_ALL, nil
	case "PMT_MATCH_EXACT":
		return PatternMatchType_PMT_MATCH_EXACT, nil
	case "PMT_MATCH_ANYWHERE":
		return PatternMatchType_PMT_MATCH_ANYWHERE, nil
	case "PMT_MATCH_PREFIX":
		return PatternMatchType_PMT_MATCH_PREFIX, nil
	case "PMT_MATCH_POSTFIX":
		return PatternMatchType_PMT_MATCH_POSTFIX, nil
	case "PMT_MATCH_REGEX":
		return PatternMatchType_PMT_MATCH_REGEX, nil
	}
	return PatternMatchType(0), fmt.Errorf("not a valid PatternMatchType string")
}

func PatternMatchTypePtr(v PatternMatchType) *PatternMatchType { return &v }

func (p PatternMatchType) MarshalText() ([]byte, error) {
	return []byte(p.String()), nil
}

func (p *PatternMatchType) UnmarshalText(text []byte) error {
	q, err := PatternMatchTypeFromString(string(text))
	if err != nil {
		return err
	}
	*p = q
	return nil
}

func (p *PatternMatchType) Scan(value interface{}) error {
	v, ok := value.(int64)
	if !ok {
		return errors.New("Scan value is not int64")
	}
	*p = PatternMatchType(v)
	return nil
}

func (p *PatternMatchType) Value() (driver.Value, error) {
	if p == nil {
		return nil, nil
	}
	return int64(*p), nil
}

type ChecksumType int64

const (
	ChecksumType_CST_INVALID ChecksumType = 0
	ChecksumType_CST_NONE    ChecksumType = 1
	ChecksumType_CST_MD5     ChecksumType = 2
)

func (p ChecksumType) String() string {
	switch p {
	case ChecksumType_CST_INVALID:
		return "CST_INVALID"
	case ChecksumType_CST_NONE:
		return "CST_NONE"
	case ChecksumType_CST_MD5:
		return "CST_MD5"
	}
	return "<UNSET>"
}

func ChecksumTypeFromString(s string) (ChecksumType, error) {
	switch s {
	case "CST_INVALID":
		return ChecksumType_CST_INVALID, nil
	case "CST_NONE":
		return ChecksumType_CST_NONE, nil
	case "CST_MD5":
		return ChecksumType_CST_MD5, nil
	}
	return ChecksumType(0), fmt.Errorf("not a valid ChecksumType string")
}

func ChecksumTypePtr(v ChecksumType) *ChecksumType { return &v }

func (p ChecksumType) MarshalText() ([]byte, error) {
	return []byte(p.String()), nil
}

func (p *ChecksumType) UnmarshalText(text []byte) error {
	q, err := ChecksumTypeFromString(string(text))
	if err != nil {
		return err
	}
	*p = q
	return nil
}

func (p *ChecksumType) Scan(value interface{}) error {
	v, ok := value.(int64)
	if !ok {
		return errors.New("Scan value is not int64")
	}
	*p = ChecksumType(v)
	return nil
}

func (p *ChecksumType) Value() (driver.Value, error) {
	if p == nil {
		return nil, nil
	}
	return int64(*p), nil
}

```

### Core Architecture Module: `go-client/pegasus/op/utils.go`
```
/*
 * Licensed to the Apache Software Foundation (ASF) under one
 * or more contributor license agreements.  See the NOTICE file
 * distributed with this work for additional information
 * regarding copyright ownership.  The ASF licenses this file
 * to you under the Apache License, Version 2.0 (the
 * "License"); you may not use this file except in compliance
 * with the License.  You may obtain a copy of the License at
 *
 *   http://www.apache.org/licenses/LICENSE-2.0
 *
 * Unless required by applicable law or agreed to in writing,
 * software distributed under the License is distributed on an
 * "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
 * KIND, either express or implied.  See the License for the
 * specific language governing permissions and limitations
 * under the License.
 */

package op

import (
	"encoding/binary"
	"fmt"
	"math"
	"time"

	"github.com/apache/incubator-pegasus/go-client/idl/base"
)

func validateHashKey(hashKey []byte) error {
	if hashKey == nil {
		return fmt.Errorf("InvalidParameter: hashkey must not be nil")
	}
	if len(hashKey) == 0 {
		return fmt.Errorf("InvalidParameter: hashkey must not be empty")
	}
	if len(hashKey) > math.MaxUint16 {
		return fmt.Errorf("InvalidParameter: length of hashkey (%d) must be less than %d", len(hashKey), math.MaxUint16)
	}
	return nil
}

func validateValue(value []byte) error {
	if value == nil {
		return fmt.Errorf("InvalidParameter: value must not be nil")
	}
	return nil
}

func validateValues(values [][]byte) error {
	if values == nil {
		return fmt.Errorf("InvalidParameter: values must not be nil")
	}
	if len(values) == 0 {
		return fmt.Errorf("InvalidParameter: values must not be empty")
	}
	for i, value := range values {
		if value == nil {
			return fmt.Errorf("InvalidParameter: values[%d] must not be nil", i)
		}
	}
	return nil
}

func validateSortKey(sortKey []byte) error {
	if sortKey == nil {
		return fmt.Errorf("InvalidParameter: sortkey must not be nil")
	}
	return nil
}

func validateSortKeys(sortKeys [][]byte) error {
	if sortKeys == nil {
		return fmt.Errorf("InvalidParameter: sortkeys must not be nil")
	}
	if len(sortKeys) == 0 {
		return fmt.Errorf("InvalidParameter: sortkeys must not be empty")
	}
	for i, sortKey := range sortKeys {
		if sortKey == nil {
			return fmt.Errorf("InvalidParameter: sortkeys[%d] must not be nil", i)
		}
	}
	return nil
}

func validateTTL(TTL time.Duration) error {
	if TTL < 0 {
		return fmt.Errorf("InvalidParameter: TTL[%d] must be greater than 0", TTL)
	}
	return nil
}

func encodeHashKeySortKey(hashKey []byte, sortKey []byte) *base.Blob {
	hashKeyLen := len(hashKey)
	sortKeyLen := len(sortKey)

	blob := &base.Blob{
		Data: make([]byte, 2+hashKeyLen+sortKeyLen),
	}

	binary.BigEndian.PutUint16(blob.Data, uint16(hashKeyLen))

	if hashKeyLen > 0 {
		copy(blob.Data[2:], hashKey)
	}

	if sortKeyLen > 0 {
		copy(blob.Data[2+hashKeyLen:], sortKey)
	}

	return blob
}

func expireTsSeconds(ttl time.Duration) int32 {
	if ttl == 0 {
		return 0
	}
	// 1451606400 means seconds since 2016.01.01-00:00:00 GMT
	return int32(ttl.Seconds()) + int32(time.Now().Unix()-1451606400)
}

type rpcResponse interface {
	GetError() int32
}

func wrapRPCFailure(resp rpcResponse, err error) error {
	if err != nil {
		return err
	}
	err = base.NewRocksDBErrFromInt(resp.GetError())
	if err != nil {
		return err
	}
	return nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2455** (2026-12-30): **fix(test): tolerate dropped apps and bound throttle test keys**
  *Symptoms*: ## What problem does this PR solve?  Two dropped-app races remain on master, and the throttle test still grows its data without bound:  - `meta_split_service` handlers `register_child_on_meta`, `on_add_child_on_remote_storage_reply`, `notify_stop_split` and `query_child_state` run on the meta state thread after being queued. The app can be dropped before they execute, and `CHECK(app)` then aborts the meta server. The v2.5 PR #2451 hit this as a `cancel_split` followed by `drop_app` abort in `notify_stop_split`. - `server_state::update_compaction_envs_on_remote_storage` runs its `get_app(app_name)` result through an asynchronous storage callback and dereferences it without a null check. The set/del/clear env callbacks already have this guard on master (#2148 / #2170 / #2181); this callback does not. - `throttle_test` writes tens of GB per run: every load iteration uses fresh random keys, and read-throttle cases write a value before each read without any write throttle. In the v2.5 reproduction onebox reached ~72GB after retries, the collector reported `disk insufficient`, and later writes returned `PERR_TIMEOUT(-2)` (#2282, #1529).  ## What is changed and how does it work?  1. `fix(meta): tolerate dropped apps in split RPCs and manual compaction`    - `meta_split_service.cpp`: replace the four `CHECK(app)` with a warning and `ERR_APP_NOT_EXIST` when `app == nullptr`.    - `server_state.cpp`: in the `update_compaction_envs_on_remote_storage` async callback, return `ERR_APP_DROP

- **Issue #2454** (2026-12-30): **test(throttle): limit key space to bound disk usage**
  *Symptoms*: ## What problem does this PR solve?  `throttle_test` writes tens of GB of data on every run: every load iteration uses fresh random keys, and the read-throttle cases also write a value before each read without any write throttle. In the v2.5 clean-run reproduction this reached ~72GB after retries, the collector started reporting `disk insufficient`, and later writes returned `PERR_TIMEOUT(-2)`. That is the failure reported in #2282 (the pasted "first plan, last_error=-2" log matches the later retries after disk exhaustion in our reproduction).  Observed failure chain before the fix: - attempt 1: failed the `multi_set ... random value size` throughput assertion with `total_size_per_sec=989577` (expected 5,000,000 ± 30%) after 22 plans, without timeouts; - attempt 2: `PERR_TIMEOUT(-2)` at plan 23 while the collector reported `disk insufficient` (free space below `disk_min_available_space_ratio=5`); - attempts 3-6: `PERR_TIMEOUT(-2)` at the first plan, with 60s app-readiness waits.  ## What is changed and how does it work?  `src/test/function_test/throttle_test/test_throttle.cpp`: - Bound the key space to 256 hash keys × 50 sort keys = 12800 `(hash_key, sort_key)` pairs (<= 50000). Hotkey cases keep the existing 75% fixed hot key + 25% bounded random keys. `multi_get` reads all sort keys under a hash key, so the sort keys are fixed to 50 (aligned with `multi_count`) to keep the read-size assertions stable. - Log the measured `qps` and `size_per_sec` of each plan from `finalize()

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

### Incident Patch 1: `54cf831f` (2026-12-30)
**Commit Message**: fix(test): tolerate dropped apps and bound throttle test keys (#2455)

## What problem does this PR solve?

Two dropped-app races remain on master, and the throttle test still grows its data without bound:

- `meta_split_service` handlers `register_child_on_meta`, `on_add_child_on_remote_storage_reply`, `notify_stop_split` and `query_child_state` run on the meta state thread after being queued. The app can be dropped before they execute, and `CHECK(app)` then aborts the meta server. The v2.5 PR #2451 hit this as a `cancel_split` followed by `drop_app` abort in `notify_stop_split`.
- `server_state::update_compaction_envs_on_remote_storage` runs its `get_app(app_name)` result through an asynchronous storage callback and dereferences it without a null check. The set/del/clear env callbacks already have this guard on master (#2148 / #2170 / #2181); this callback does not.
- `throttle_test` writes tens of GB per run: every load iteration uses fresh random keys, and read-throttle cases write a value before each read without any write throttle. In the v2.5 reproduction onebox reached ~72GB after retries, the collector reported `disk insufficient`, and later writes returned `PERR_TIMEOUT(-

**File**: `src/meta/meta_split_service.cpp` (modified, +20/-4)
```diff
@@ -157,7 +157,11 @@ void meta_split_service::register_child_on_meta(register_child_rpc rpc)
 
     zauto_write_lock l(app_lock());
     std::shared_ptr<app_state> app = _state->get_app(app_name);
-    CHECK(app, "app({}) is not existed", app_name);
+    if (app == nullptr) {
+        LOG_WARNING("app({}) is not existed, ignore register child request", app_name);
+        response.err = ERR_APP_NOT_EXIST;
+        return;
+    }
     CHECK(app->is_stateful, "app({}) is stateless currently", app_name);
 
     const gpid &parent_gpid = request.parent_config.pid;
@@ -274,7 +278,11 @@ void meta_split_service::on_add_child_on_remote_storage_reply(error_code ec,
 
     zauto_write_lock l(app_lock());
     std::shared_ptr<app_state> app = _state->get_app(app_name);
-    CHECK(app, "app({}) is not existed", app_name);
+    if (app == nullptr) {
+        LOG_WARNING("app({}) is not existed, ignore add child reply", app_name);
+        response.err = ERR_APP_NOT_EXIST;
+        return;
+    }
     CHECK(app->is_stateful, "app({}) is stateless currently", app_name);
 
     const gpid &parent_gpid = request.parent_config.pid;
@@ -498,7 +506,11 @@ void meta_split_service::notify_stop_split(notify_stop_split_rpc rpc)
     auto &response = rpc.response();
     zauto_write_lock l(app_lock());
     std::shared_ptr<app_state> app = _state->get_app(request.app_name);
-    CHECK(app, "app({}) is not existed", request.app_name);
+    if (app == nullptr) {
+        LOG_WARNING("app({}) is not existed, ignore notify stop split request", request.app_name);
+        response.err = ERR_APP_NOT_EXIST;
+        return;
+    }
     CHECK(app->is_stateful, "app({}) is stateless currently", request.app_name);
     CHECK(request.meta_split_status == split_status::PAUSING ||
               request.meta_split_status == split_status::CANCELING,
@@ -584,7 +596,11 @@ void meta_split_service::query_child_state(query_child_state_rpc rpc)
 
     zauto_read_lock l(app_lock());
     std::shared_ptr<app_state> app = _state->get_app(app_name);
-    CHECK(app, "app({}) is not existed", app_name);
+    if (app == nullptr) {
+        LOG_WARNING("app({}) is not existed, ignore query child state request", app_name);
+        response.err = ERR_APP_NOT_EXIST;
+        return;
+    }
     CHECK(app->is_stateful, "app({}) is stateless currently", app_name);
 
     if (app->partition_count == request.partition_count) {
```

**File**: `src/meta/server_state.cpp` (modified, +7/-0)
```diff
@@ -3673,6 +3673,13 @@ void server_state::update_compaction_envs_on_remote_storage(start_manual_compact
 
         zauto_write_lock l(_lock);
         auto app = get_app(app_name);
+        if (app == nullptr) {
+            LOG_ERROR("update manual compaction envs failed since app({}) has just been dropped",
+                      app_name);
+            rpc.response().err = ERR_APP_DROPPED;
+            rpc.response().hint_msg = "app has just been dropped";
+            return;
+        }
         std::string old_envs = dsn::utils::kv_map_to_string(app->envs, ',', '=');
         for (int idx = 0; idx < keys.size(); idx++) {
             app->envs[keys[idx]] = values[idx];
```

**File**: `src/test/function_test/throttle/test_throttle.cpp` (modified, +38/-3)
```diff
@@ -121,9 +121,44 @@ struct throttle_test_recorder
     {
         total_qps = total_successful_times / (kLimitDurationMs / 1000);
         total_size_per_sec = total_successful_size / (kLimitDurationMs / 1000);
+        fmt::print(
+            "RESULT {}: qps={}, size_per_sec={}\n", test_name, total_qps, total_size_per_sec);
     }
 };
 
+// Bound the key space so the load loop cannot grow the table without limit. Every
+// iteration writes data, and function_test/run.sh retries the whole binary on failure,
+// so reusing a bounded set of keys keeps onebox disk usage bounded as well.
+static constexpr uint32_t kHashKeyCount = 256;
+static constexpr uint32_t kSortKeyCount = 50;
+
+std::string generate_bounded_key(uint32_t str_len, uint32_t value)
+{
+    std::string key = std::to_string(value);
+    if (key.size() < str_len) {
+        key.insert(0, str_len - key.size(), '0');
+    }
+    return key.substr(0, str_len);
+}
+
+std::string generate_bounded_hotkey(bool is_hotkey, int probability, uint32_t str_len)
+{
+    if (is_hotkey && (dsn::rand::next_u32(100) < probability)) {
+        return "ThisisahotkeyThisisahotkey";
+    }
+    return generate_bounded_key(str_len, dsn::rand::next_u32(kHashKeyCount));
+}
+
+std::vector<std::string> generate_bounded_sortkeys(int count, uint32_t str_len)
+{
+    std::vector<std::string> sortkeys;
+    sortkeys.reserve(count);
+    for (int i = 0; i < count; ++i) {
+        sortkeys.emplace_back(generate_bounded_key(str_len, i));
+    }
+    return sortkeys;
+}
+
 // read/write throttle function test
 // the details of records are saved in
 // `./src/builder/test/function_test/throttle/throttle_test_result.txt`
@@ -179,13 +214,13 @@ class throttle_test : public test_util
         std::atomic<int> last_error(PERR_OK);
 
         while (!result.is_time_up() && (last_error == PERR_OK || last_error == PERR_APP_BUSY)) {
-            auto h_key = generate_hotkey(test_plan.is_hotkey, 75, test_hashkey_len);
-            auto s_key = generate_random_string(test_sortkey_len);
+            auto h_key = generate_bounded_hotkey(test_plan.is_hotkey, 75, test_hashkey_len);
+            auto s_key = generate_bounded_key(test_sortkey_len, dsn::rand::next_u32(kSortKeyCount));
             auto value = generate_random_string(test_plan.random_value_size
                                                     ? dsn::rand::next_u32(test_plan.single_value_sz)
                                                     : test_plan.single_value_sz);
             auto sortkey_value_pairs = generate_sortkey_value_map(
-                generate_str_vector_by_random(test_sortkey_len, test_plan.multi_count),
+                generate_bounded_sortkeys(test_plan.multi_count, test_sortkey_len),
                 generate_str_vector_by_random(
                     test_plan.single_value_sz, test_plan.multi_count, test_plan.random_value_size));
 
```

#### Recent Merged Pull Requests:
- **PR #2455** (2026-12-30): fix(test): tolerate dropped apps and bound throttle test keys (@ruojieranyishen)
- **PR #2454** (closed): test(throttle): limit key space to bound disk usage (@ruojieranyishen)
- **PR #2451** (closed): fix: stabilize flaky meta and partition split unit tests (@ruojieranyishen)
- **PR #2450** (2026-12-24): chore(version): set server and client versions to 2.5.1 (@empiredan)
- **PR #2449** (2026-12-23): build(deps): bump org.json:json to 20231013 (cherry-pick #1781) (@empiredan)
- **PR #2448** (2026-12-21): fix(docker): fix centos7 build-env image rebuild on v2.5 (@ruojieranyishen)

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

## X. test): tolerate dropped apps and bound throttle test keys

**RULE**:
When implementing operations in `src/meta/meta_split_service.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/incubator-pegasus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `54cf831f`: test): tolerate dropped apps and bound throttle test keys. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/meta/meta_split_service.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore register child request", app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore add child reply", app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore notify stop split request", request.app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
    if (app == nullptr) {
        LOG_WARNING("app({}) is not existed, ignore query child state request", app_name);
        response.err = ERR_APP_NOT_EXIST;
        return;
    }
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    CHECK(app, "app({}) is not existed", app_name);
    CHECK(app, "app({}) is not existed", app_name);
    CHECK(app, "app({}) is not existed", request.app_name);
    CHECK(app, "app({}) is not existed", app_name);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `54cf831f` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
