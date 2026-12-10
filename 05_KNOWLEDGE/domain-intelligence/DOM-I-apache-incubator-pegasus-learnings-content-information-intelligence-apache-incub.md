# Domain I — Content & Information Intelligence: Content & Information Intelligence: apache-incubator-pegasus-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-incubator-pegasus-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T04:41:04.219Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-incubator-pegasus-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-incubator-pegasus-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T04:41:04.219Z`  
> **Learning ID**: `LEARN-EVO-apache-incubator-pegasus-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-incubator-pegasus-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-incubator-pegasus-learnings.md`  
> **Source**: github ([https://github.com/apache/incubator-pegasus](https://github.com/apache/incubator-pegasus))  
> **Source Version**: `44b3dafe`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-10T04:40:56.881Z  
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
> **Harvest Timestamp**: 2026-12-10T04:40:56.875Z  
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
- **Issue #2432** (2026-12-09): **fix: check if db exists in update_app_envs_before_open_db when starting a replica**
  *Symptoms*: Handle the `manual_compact.once.trigger_time` parameter in app_envs provided by duplication. When a backup cluster creates an app via duplication, incomplete replicas may trigger manual compaction if the source app has this parameter configured. However, these replicas have not yet opened RocksDB successfully, which can lead to coredumps.  ---  > Resubmission of #2374, which was closed by mistake on 2026-11-18 while re-triggering CI (same batch as #2368); the original head branch was deleted, so it could not be reopened. Resubmitted unchanged from the original head commit `5ff48c9`. 
  **Post-Mortem & Fix Analysis**:
  > check if db exists in update_app_envs_before_open_db when starting a replica

- **Issue #2431** (2026-11-25): **ci(github): re-pin actions to ASF allow-list to fix broken CI**
  *Symptoms*: ### What problem does this PR solve?  CI on `master` has been broken for **every** pull request since 2026-11-13: Apache tightened the GitHub Actions allow-list and dropped the SHAs pinned on `master`. Once CI ran again, twelve more hidden problems surfaced. This PR fixes all thirteen:  **1. Actions allow-list re-pinned (`3144c45d`).** The dropped SHAs killed Cpp CI at `dorny/paths-filter` ("not allowed") and made Standardization Lint `startup_failure`. All `uses:` under `.github/` are re-pinned to the newest versions `approved_patterns.yml` allows — the same SHAs `v2.5` has run since #2420. 0 violations remain.  **2. `master` does not compile (`2b0590a6`).** `local_replica_recover.cpp` used an unqualified `replica_stub` (merged during the CI blackout, never compiled). Qualified as `dsn::replication::replica_stub`.  **3. scala client installs an sbt that cannot run on JDK 8 (`6b2adc6e`).** Unversioned `sdk install sbt` now yields sbt 2.x, which requires JDK 17. Pinned to 1.10.11.  **4. ASAN tests abort at startup and hang for six hours (`57bbaae5`, `9066e61a`).** The image's gcc `libasan.so.6` cannot cope with 16TB mmap randomization (`vm.mmap_rnd_bits=32`). The ASAN test job now runs the test process under `setarch $(uname -m) -R` with `--security-opt seccomp=unconfined` (the default seccomp profile denies `personality(2)`), and both test jobs get `timeout-minutes: 90` instead of hanging to the 6h job limit.  **5. scala client cannot resolve dependencies (`9066e61a`).** Buil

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

### Incident Patch 1: `fdb97288` (2026-12-09)
**Commit Message**: fix(duplication): prevent potential crash when removing or pausing duplication (#2430)

### What problem does this PR solve?

Closes #2211.

This PR re-submits #2368, originally authored by @lengyuexuexuan. The original PR was accidentally closed while re-triggering CI and could not be reopened by the author's account, so it is being carried forward from a maintainer branch against current `master`. The code is unchanged from the original (commits `f0acd672`, `e2349bb1`, `871b37db`, `15f1dfa1`, `da7b1886`, squashed); `src/runtime/task/task.h` and `src/replica/duplication/replica_duplicator_manager.cpp` are the only files touched.

### What is changed and how does it work?

**Background.** During duplication of a table, running `dup remove` / `dup pause`, or a balance operation, concurrently with write traffic can core-dump the node with signal 11. The crash locations vary, but all happen during memory allocation or deallocation.

**Analysis.** ASAN shows memory corruption while shipping mutations:

- The mutations replayed from plog are moved into `_load_mutations` and captured by the lambda handed to `ship_mutation`, so their lifetime is tied to the `std::function` stored in the t

**File**: `src/replica/duplication/replica_duplicator_manager.cpp` (modified, +4/-4)
```diff
@@ -102,15 +102,14 @@ replica_duplicator_manager::get_duplication_confirms_to_update() const
 
 void replica_duplicator_manager::sync_duplication(const duplication_entry &ent)
 {
+    zauto_lock l(_lock);
     auto it = ent.progress.find(get_gpid().get_partition_index());
     if (it == ent.progress.end()) {
         // Inconsistent with the meta server.
         _duplications.erase(ent.dupid);
         return;
     }
 
-    zauto_lock l(_lock);
-
     dupid_t dupid = ent.dupid;
     duplication_status::type next_status = ent.status;
 
@@ -183,7 +182,6 @@ void replica_duplicator_manager::update_confirmed_decree_if_secondary(decree con
         return;
     }
 
-    zauto_lock l(_lock);
     remove_all_duplications();
     if (confirmed >= 0) { // duplication ongoing
         // confirmed decree never decreases
@@ -197,7 +195,8 @@ void replica_duplicator_manager::update_confirmed_decree_if_secondary(decree con
 
 void replica_duplicator_manager::METRIC_FUNC_NAME_SET(dup_pending_mutations)()
 {
-    int64_t total = 0;
+    zauto_lock l(_lock);
+    uint64_t total = 0;
     for (const auto &dup : _duplications) {
         total += dup.second->get_pending_mutations_count();
     }
@@ -227,6 +226,7 @@ replica_duplicator_manager::get_dup_states() const
 
 void replica_duplicator_manager::remove_all_duplications()
 {
+    zauto_lock l(_lock);
     // fast path
     if (_duplications.empty()) {
         return;
```

**File**: `src/task/task.h` (modified, +12/-3)
```diff
@@ -48,6 +48,7 @@
 #include "utils/fmt_logging.h"
 #include "utils/join_point.h"
 #include "utils/ports.h"
+#include "utils/synchronize.h"
 #include "utils/utils.h"
 
 namespace dsn {
@@ -329,6 +330,11 @@ class raw_task : public task
         : task(code, hash, node), _cb(std::move(cb))
     {
     }
+    ~raw_task() override
+    {
+        ::dsn::utils::auto_lock<::dsn::utils::ex_lock_nr> l(_lock);
+        _cb = nullptr;
+    }
 
     void exec() override
     {
@@ -338,10 +344,13 @@ class raw_task : public task
     }
 
 protected:
-    void clear_non_trivial_on_task_end() override { _cb = nullptr; }
-
-protected:
+    void clear_non_trivial_on_task_end() override
+    {
+        ::dsn::utils::auto_lock<::dsn::utils::ex_lock_nr> l(_lock);
+        _cb = nullptr;
+    }
     task_handler _cb;
+    ::dsn::utils::ex_lock_nr _lock;
 };
 
 //----------------- timer task -------------------------------------------------------
```

---

### Incident Patch 2: `b17a1f98` (2026-12-09)
**Commit Message**: feat(block_service): add JuiceFS support as block storage backend (#2384)

https://github.com/apache/incubator-pegasus/issues/2383

This commit adds support for JuiceFS as a block service backend in Pegasus. JuiceFS provider is recognized by the jfs:// prefix pattern and reuses the existing hdfs_service implementation for file operations.

**File**: `.gitignore` (modified, +1/-0)
```diff
@@ -89,6 +89,7 @@ java/target
 java/test-libs
 java/*.log
 java/include/org_rocksdb_*.h
+juicefs-hadoop-1.3.1.jar
 
 .idea/
 *.iml
```

**File**: `build_tools/pack_server.sh` (modified, +5/-0)
```diff
@@ -168,6 +168,11 @@ if [ -n "$HADOOP_HOME" ]; then
     fi
     # Pack the jars.
     mkdir -p ${pack}/hadoop
+
+    # output/hadoop/juicefs-hadoop-1.3.1.jar (match thirdparty)
+    juicefs_jar="${THIRDPARTY_ROOT}/output/hadoop/juicefs-hadoop-1.3.1.jar"
+    [ -f "$juicefs_jar" ] || { echo "ERROR: $juicefs_jar not found"; exit 1; }
+    copy_file "$juicefs_jar" ${pack}/hadoop
     for f in ${HADOOP_HOME}/share/hadoop/common/lib/*.jar; do
         copy_file $f ${pack}/hadoop
     done
```

**File**: `src/block_service/block_service_manager.cpp` (modified, +32/-9)
```diff
@@ -37,12 +37,19 @@ namespace dsn {
 namespace dist {
 namespace block_service {
 
+const char *BLOCK_SERVICE_JUICEFS = "juicefs_service";
+
 block_service_registry::block_service_registry()
 {
     CHECK(utils::factory_store<block_filesystem>::register_factory(
               "hdfs_service", block_filesystem::create<hdfs_service>, PROVIDER_TYPE_MAIN),
           "register hdfs_service failed");
 
+    // juicefs_service uses hdfs_service as the default provider
+    CHECK(utils::factory_store<block_filesystem>::register_factory(
+              BLOCK_SERVICE_JUICEFS, block_filesystem::create<hdfs_service>, PROVIDER_TYPE_MAIN),
+          "register juicefs_service failed");
+
     CHECK(utils::factory_store<block_filesystem>::register_factory(
               "local_service", block_filesystem::create<local_service>, PROVIDER_TYPE_MAIN),
           "register local_service failed");
@@ -70,27 +77,43 @@ block_filesystem *block_service_manager::get_or_create_block_filesystem(const st
         return iter->second.get();
     }
 
-    const char *provider_type = dsn_config_get_value_string(
-        (std::string("block_service.") + provider).c_str(), "type", "", "block service type");
+    block_filesystem *fs = nullptr;
+    const char *provider_type = nullptr;
+    bool isJuicefs = is_juicefs_provider(provider);
 
-    block_filesystem *fs =
-        utils::factory_store<block_filesystem>::create(provider_type, PROVIDER_TYPE_MAIN);
+    if (isJuicefs) {
+        provider_type = BLOCK_SERVICE_JUICEFS;
+    } else {
+        provider_type = dsn_config_get_value_string(
+            (std::string("block_service.") + provider).c_str(), "type", "", "block service type");
+    }
+    fs = utils::factory_store<block_filesystem>::create(provider_type, PROVIDER_TYPE_MAIN);
     if (fs == nullptr) {
         LOG_ERROR("acquire block filesystem failed, provider = {}, provider_type = {}",
                   provider,
                   provider_type);
         return nullptr;
     }
 
-    const char *arguments = dsn_config_get_value_string(
-        (std::string("block_service.") + provider).c_str(), "args", "", "args for block_service");
-
     std::vector<std::string> args;
-    utils::split_args(arguments, args);
+    std::string args_for_log;
+    if (isJuicefs) {
+        // juicefs provider example: jfs://pegasus@ak-bigdata
+        args = {provider, "/"};
+        args_for_log = provider + " /";
+    } else {
+        const char *arguments =
+            dsn_config_get_value_string((std::string("block_service.") + provider).c_str(),
+                                        "args",
+                                        "",
+                                        "args for block_service");
+        utils::split_args(arguments, args);
+        args_for_log = arguments;
+    }
     dsn::error_code err = fs->initialize(args);
 
     const auto provider_desc = fmt::format(
-        "provider = {}, provider_type = {}, args = {}", provider, provider_type, arguments);
+        "provider = {}, provider_type = {}, args = {}", provider, provider_type, args_for_log);
     if (dsn::ERR_OK == err) {
         LOG_INFO("create block filesystem ok for {}", provider_desc);
         _fs_map.emplace(provider, std::unique_ptr<block_filesystem>(fs));
```

**File**: `src/block_service/block_service_manager.h` (modified, +24/-8)
```diff
@@ -17,18 +17,22 @@
 
 #pragma once
 
-#include <stdint.h>
+#include <absl/strings/match.h>
+#include <cstddef>
+#include <cstdint>
 #include <map>
 #include <memory>
 #include <string>
-
+#include <string_view>
 #include "utils/error_code.h"
 #include "utils/singleton.h"
 #include "utils/zlocks.h"
 
-namespace dsn {
-namespace dist {
-namespace block_service {
+namespace dsn::dist::block_service {
+
+// JuiceFS provider URL prefix (e.g., jfs://volume@cluster_name)
+constexpr std::string_view JUICEFS_PROVIDER_PREFIX = "jfs://";
+
 class block_filesystem;
 
 // a singleton for rDSN service_engine to register all blocks, this should be called only once
@@ -51,6 +55,20 @@ class block_service_manager
     ~block_service_manager();
     block_filesystem *get_or_create_block_filesystem(const std::string &provider);
 
+    static bool is_juicefs_provider(const std::string &provider)
+    {
+        if (!absl::StartsWith(provider, JUICEFS_PROVIDER_PREFIX)) {
+            return false;
+        }
+        std::string remaining = provider.substr(JUICEFS_PROVIDER_PREFIX.size());
+        size_t at_pos = remaining.find('@');
+        if (at_pos == std::string::npos || at_pos == 0) {
+            return false;
+        }
+        std::string host = remaining.substr(at_pos + 1);
+        return !host.empty();
+    }
+
     // download files from remote file system
     // \return  ERR_FILE_OPERATION_FAILED: local file system error
     // \return  ERR_FS_INTERNAL: remote file system error
@@ -84,6 +102,4 @@ class block_service_manager
     friend class block_service_manager_mock;
 };
 
-} // namespace block_service
-} // namespace dist
-} // namespace dsn
+} // namespace dsn::dist::block_service
```

**File**: `src/block_service/test/block_service_manager_test.cpp` (modified, +32/-0)
```diff
@@ -72,6 +72,38 @@ class block_service_manager_test : public pegasus::encrypt_data_test_base
 
 INSTANTIATE_TEST_SUITE_P(, block_service_manager_test, ::testing::Values(false, true));
 
+TEST(is_juicefs_provider_test, valid_provider)
+{
+    EXPECT_TRUE(block_service_manager::is_juicefs_provider("jfs://volume@cluster_name"));
+    EXPECT_TRUE(block_service_manager::is_juicefs_provider("jfs://pegasus@ak-bigdata"));
+    EXPECT_TRUE(block_service_manager::is_juicefs_provider("jfs://admin@192.168.1.1"));
+}
+
+TEST(is_juicefs_provider_test, no_volume)
+{
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("jfs://@cluster_name"));
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("jfs://@"));
+}
+
+TEST(is_juicefs_provider_test, no_cluster_name)
+{
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("jfs://volume@"));
+}
+
+TEST(is_juicefs_provider_test, no_at_symbol)
+{
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("jfs://volumecluster"));
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("jfs://"));
+}
+
+TEST(is_juicefs_provider_test, wrong_prefix)
+{
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("dfs://volume@cluster_name"));
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("hdfs://volume@cluster_name"));
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider(""));
+    EXPECT_FALSE(block_service_manager::is_juicefs_provider("jfs:/volume@cluster_name"));
+}
+
 TEST_P(block_service_manager_test, remote_file_not_exist)
 {
     utils::filesystem::remove_path(LOCAL_DIR);
```

**File**: `src/block_service/test/run.sh` (modified, +25/-0)
```diff
@@ -23,6 +23,31 @@ if [ -z "${REPORT_DIR}" ]; then
     REPORT_DIR="."
 fi
 
+# By default, unit tests use local_service.
+# To connect to HDFS/JuiceFS or other storage systems in unit tests, set PACKAGE_DIR:
+#   export PACKAGE_DIR=/path/to/pegasus-server-x.x.x-glibc2.17-release
+if [ -n "${PACKAGE_DIR}" ]; then
+    package_dir="${PACKAGE_DIR}"
+    echo "Using package_dir: $package_dir"
+
+    # Set the ld library path
+    ld_library_path=$package_dir/DSN_ROOT/lib:$package_dir/bin:$LD_LIBRARY_PATH
+    export LD_LIBRARY_PATH=$ld_library_path
+
+    export CLASSPATH=$package_dir/hadoop/
+    for f in $package_dir/hadoop/*.jar; do
+        export CLASSPATH=$CLASSPATH:$f
+    done
+    JAVA_JVM_LIBRARY_DIR=$(dirname $(find "${JAVA_HOME}/" -name libjvm.so  | head -1))
+    export LD_LIBRARY_PATH=${JAVA_JVM_LIBRARY_DIR}:$LD_LIBRARY_PATH
+
+    echo CLASSPATH=$CLASSPATH
+    echo LD_LIBRARY_PATH=$LD_LIBRARY_PATH
+    echo JAVA_JVM_LIBRARY_DIR=$JAVA_JVM_LIBRARY_DIR
+else
+    echo "PACKAGE_DIR is not set, running tests with local_service only."
+fi
+
 ./clear.sh
 output_xml="${REPORT_DIR}/dsn_block_service_test.xml"
 GTEST_OUTPUT="xml:${output_xml}" ./dsn_block_service_test
```

**File**: `thirdparty/CMakeLists.txt` (modified, +11/-0)
```diff
@@ -56,6 +56,7 @@ message(STATUS "Setting up third-parties...")
 
 file(MAKE_DIRECTORY ${TP_OUTPUT}/include)
 file(MAKE_DIRECTORY ${TP_OUTPUT}/lib)
+file(MAKE_DIRECTORY ${TP_OUTPUT}/hadoop)
 
 option(ENABLE_ASAN "enable ASan" OFF)
 message(STATUS "ENABLE_ASAN = ${ENABLE_ASAN}")
@@ -78,6 +79,16 @@ ExternalProject_Add(boost
         DOWNLOAD_NO_PROGRESS true
 )
 
+# JuiceFS Hadoop JAR -> output/hadoop/juicefs-hadoop-1.3.1.jar (match pack_server.sh)
+set(JUICEFS_JAR "output/hadoop/juicefs-hadoop-1.3.1.jar")
+set(JUICEFS_DL "${TP_DIR}/build/Download/juicefs-hadoop/juicefs-hadoop-1.3.1.jar")
+ExternalProject_Add(juicefs-hadoop
+    DOWNLOAD_COMMAND ${CMAKE_COMMAND} -E make_directory ${TP_DIR}/build/Download/juicefs-hadoop
+        COMMAND curl -L -o "${JUICEFS_DL}" "https://github.com/juicedata/juicefs/releases/download/v1.3.1/juicefs-hadoop-1.3.1.jar"
+    CONFIGURE_COMMAND "" BUILD_COMMAND ""
+    INSTALL_COMMAND ${CMAKE_COMMAND} -E copy "${JUICEFS_DL}" "${TP_DIR}/${JUICEFS_JAR}"
+    DOWNLOAD_NO_PROGRESS true)
+
 # header-only
 file(MAKE_DIRECTORY ${TP_OUTPUT}/include/concurrentqueue)
 ExternalProject_Add(concurrentqueue
```

---

### Incident Patch 3: `934c1e3e` (2026-12-09)
**Commit Message**: fix: check if db exists in update_app_envs_before_open_db when starting a replica (#2432)

Handle the `manual_compact.once.trigger_time` parameter in app_envs provided by duplication. When a backup cluster creates an app via duplication, incomplete replicas may trigger manual compaction if the source app has this parameter configured. However, these replicas have not yet opened RocksDB successfully, which can lead to coredumps.

**File**: `src/server/pegasus_server_impl.cpp` (modified, +8/-1)
```diff
@@ -2750,7 +2750,14 @@ void pegasus_server_impl::update_app_envs_before_open_db(
     update_rocksdb_iteration_threshold(envs);
     update_validate_partition_hash(envs);
     update_user_specified_compaction(envs);
-    _manual_compact_svc.start_manual_compact_if_needed(envs);
+
+    // When backup cluster creates an app via duplication, if source app has parameters about manual
+    // compact, incomplete replicas may start a manual compact. However, these replicas haven't
+    // opened rocksdb successfully yet, so we need to check if _db exists before starting manual
+    // compact to avoid segmentation fault.
+    if (_db != nullptr) {
+        _manual_compact_svc.start_manual_compact_if_needed(envs);
+    }
     set_rocksdb_options_before_creating(envs);
 }
 
```

#### Recent Merged Pull Requests:
- **PR #2432** (2026-12-09): fix: check if db exists in update_app_envs_before_open_db when starting a replica (@ruojieranyishen)
- **PR #2431** (2026-11-25): ci(github): re-pin actions to ASF allow-list to fix broken CI (@ruojieranyishen)
- **PR #2430** (2026-12-09): fix(duplication): prevent potential crash when removing or pausing duplication (@ruojieranyishen)
- **PR #2429** (2026-11-17): feat(duplication): make the task code for incremental loading from private logs configurable (cherry-pick #2184) (@ruojieranyishen)
- **PR #2428** (2026-11-17): fix(bulkload): Sometime ingest will hang when encountering write throttling (cherry-pick #2157) (@ruojieranyishen)
- **PR #2427** (2026-11-17): fix(duplication): reduce the delay before last mutation is duplicated to the remote cluster (cherry-pick #2048) (@ruojieranyishen)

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

## X. duplication): prevent potential crash when removing or pausing duplication

**RULE**:
When implementing operations in `src/replica/duplication/replica_duplicator_manager.cpp`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/incubator-pegasus. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fdb97288`: duplication): prevent potential crash when removing or pausing duplication. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing C++ data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/replica/duplication/replica_duplicator_manager.cpp`.

**VERIFIED IMPLEMENTATION PATTERN**:
```c++
// Verified production-grade fix pattern:
    zauto_lock l(_lock);
    zauto_lock l(_lock);
    uint64_t total = 0;
    zauto_lock l(_lock);
```

**NEGATIVE CONSTRAINT**:
```c++
// Induced defect failure mode:
    zauto_lock l(_lock);

    zauto_lock l(_lock);
    int64_t total = 0;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fdb97288` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
