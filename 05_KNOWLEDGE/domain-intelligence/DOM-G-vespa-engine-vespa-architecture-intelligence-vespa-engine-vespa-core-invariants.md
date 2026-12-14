# Domain G — Architecture Intelligence: Architecture Intelligence: vespa-engine/vespa Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine/vespa",
  "source_url": "https://github.com/vespa-engine/vespa",
  "source_version": "46ca6b69",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T04:00:48.822Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vespa-engine-vespa",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine/vespa](https://github.com/vespa-engine/vespa) (Revision: `46ca6b69`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T04:00:48.822Z`  
> **Learning ID**: `learn-github-vespa-engine-vespa`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), F (Design Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from vespa-engine/vespa:

# Forensic Learning Record (Deep Inspection): vespa-engine/vespa

> **Canonical Artifact**: `07_PROJECT_LEARNING/vespa-engine-vespa-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/vespa-engine/vespa](https://github.com/vespa-engine/vespa))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T04:00:47.368Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `vespa-engine/vespa`
- **Description**: The AI search platform
- **Primary Language / Ecosystem**: Java
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 7216 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `client/go/internal/admin/clusterstate/cluster_state.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"bytes"
	"encoding/json"
	"fmt"
	"strings"

	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
	"github.com/vespa-engine/vespa/client/go/internal/osutil"
)

// common struct used various places in the clustercontroller REST api:
type StateAndReason struct {
	State  string `json:"state"`
	Reason string `json:"reason"`
}

func (s *StateAndReason) writeTo(buf *strings.Builder) {
	buf.WriteString(s.State)
	if s.Reason != "" {
		buf.WriteString(" [reason: ")
		buf.WriteString(s.Reason)
		buf.WriteString("]")
	}
}

// cluster state as returned by the clustercontroller REST api:
type ClusterState struct {
	State struct {
		Generated StateAndReason `json:"generated"`
	} `json:"state"`
	Service map[string]struct {
		Node map[string]struct {
			Attributes struct {
				HierarchicalGroup string `json:"hierarchical-group"`
			} `json:"attributes"`
			State struct {
				Generated StateAndReason `json:"generated"`
				Unit      StateAndReason `json:"unit"`
				User      StateAndReason `json:"user"`
			} `json:"state"`
			Metrics struct {
				BucketCount             int `json:"bucket-count"`
				UniqueDocumentCount     int `json:"unique-document-count"`
				UniqueDocumentTotalSize int `json:"unique-document-total-size"`
			} `json:"metrics"`
		} `json:"node"`
	} `json:"service"`
	DistributionStates struct {
		Published struct {
			Baseline     string `json:"baseline"`
			BucketSpaces []struct {
				Name  string `json:"name"`
				State string `json:"state"`
			} `json:"bucket-spaces"`
		} `json:"published"`
	} `json:"distribution-states"`
}

func (cs *ClusterState) String() string {
	if cs == nil {
		return "nil"
	}
	var buf strings.Builder
	buf.WriteString("cluster state: ")
	cs.State.Generated.writeTo(&buf)
	for n, s := range cs.Service {
		buf.WriteString("\n  ")
		buf.WriteString(n)
		buf.WriteString(": [")
		for nn, node := range s.Node {
			buf.WriteString("\n    ")
			buf.WriteString(nn)
			buf.WriteString(" -> {generated: ")
			node.State.Generated.writeTo(&buf)
			buf.WriteString("} {unit: ")
			node.State.Unit.writeTo(&buf)
			buf.WriteString("} {user: ")
			node.State.User.writeTo(&buf)
			buf.WriteString("}")
		}
	}
	buf.WriteString("\n")
	return buf.String()
}

func (model *VespaModelConfig) getClusterState(cluster string) (*ClusterState, *ClusterControllerSpec) {
	errs := make([]string, 0)
	ccs := model.findClusterControllers()
	if len(ccs) == 0 {
		trace.Trace("No cluster controllers found in vespa model:", model)
		errs = append(errs, "No cluster controllers found in vespa model config")
	}
	for _, cc := range ccs {
		url := fmt.Sprintf("http://%s:%d/cluster/v2/%s/?recursive=true",
			cc.host, cc.port, cluster)
		var buf bytes.Buffer
		err := curlGet(url, &buf)
		if err != nil {
			errs = append(errs, "could not get: "+url)
			continue
		}
		codec := json.NewDecoder(&buf)
		var parsedJson ClusterState
		err = codec.Decode(&parsedJson)
		if err != nil {
			trace.Trace("Could not parse JSON >>>", buf.String(), "<<< from", url)
			errs = append(errs, "Bad JSON from "+url+" was: "+buf.String())
			continue
		}
		// success:
		return &parsedJson, &cc
	}
	// no success:
	osutil.ExitMsg(fmt.Sprint(errs))
	panic("unreachable")
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/detect_model.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"strconv"
	"strings"

	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
	"github.com/vespa-engine/vespa/client/go/internal/osutil"
	"github.com/vespa-engine/vespa/client/go/internal/vespa"
)

func getConfigServerHosts(s string) []string {
	if s != "" {
		return []string{s}
	}
	backticks := osutil.BackTicksForwardStderr
	got, err := backticks.Run(vespa.FindHome()+"/bin/vespa-print-default", "configservers")
	res := strings.Fields(got)
	if err != nil || len(res) < 1 {
		osutil.ExitMsg("bad configservers: " + got)
	}
	trace.Debug("found", len(res), "configservers:", res)
	return res
}

func getConfigServerPort(i int) int {
	if i > 0 {
		return i
	}
	backticks := osutil.BackTicksForwardStderr
	got, err := backticks.Run(vespa.FindHome()+"/bin/vespa-print-default", "configserver_rpc_port")
	if err == nil {
		i, err = strconv.Atoi(strings.TrimSpace(got))
	}
	if err != nil || i < 1 {
		osutil.ExitMsg("bad configserver_rpc_port: " + got)
	}
	trace.Debug("found configservers rpc port:", i)
	return i
}

func detectModel(opts *Options) *VespaModelConfig {
	vespa.LoadDefaultEnv()
	cfgHosts := getConfigServerHosts(opts.ConfigServerHost)
	cfgPort := getConfigServerPort(opts.ConfigServerPort)
	for _, cfgHost := range cfgHosts {
		args := []string{
			"-j",
			"-n", "cloud.config.model",
			"-i", "admin/model",
			"-p", strconv.Itoa(cfgPort),
			"-s", cfgHost,
		}
		backticks := osutil.BackTicksForwardStderr
		data, err := backticks.Run(vespa.FindHome()+"/bin/vespa-get-config", args...)
		parsed := parseModelConfig(data)
		if err == nil && parsed != nil {
			return parsed
		}
	}
	osutil.ExitMsg("could not get model config")
	panic("unreachable")
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/get_cluster_state.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// code for the "vespa-get-cluster-state" command
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"fmt"
	"os"

	"github.com/fatih/color"
	"github.com/spf13/cobra"
	"github.com/vespa-engine/vespa/client/go/internal/admin/envvars"
	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
	"github.com/vespa-engine/vespa/client/go/internal/build"
)

func NewGetClusterStateCmd() *cobra.Command {
	var curOptions Options
	cmd := &cobra.Command{
		Use:               "vespa-get-cluster-state [-h] [-v] [-f] [-c cluster]",
		Short:             "Get the cluster state of a given cluster.",
		Long:              `Usage: get-cluster-state [Options]`,
		Version:           build.Version,
		Args:              cobra.MaximumNArgs(0),
		CompletionOptions: cobra.CompletionOptions{DisableDefaultCmd: true},
		Run: func(cmd *cobra.Command, args []string) {
			curOptions.NodeIndex = AllNodes
			runGetClusterState(&curOptions)
		},
	}
	addCommonOptions(cmd, &curOptions)
	return cmd
}

func runGetClusterState(opts *Options) {
	if opts.Silent {
		trace.Silent()
	}
	if opts.NoColors || os.Getenv(envvars.TERM) == "" {
		color.NoColor = true
	}
	trace.Debug("run getClusterState with: ", opts)
	m := detectModel(opts)
	trace.Debug("model:", m)
	sss := m.findSelectedServices(opts)
	clusters := make(map[string]*ClusterState)
	for _, s := range sss {
		trace.Debug("found service: ", s)
		if clusters[s.cluster] == nil {
			state, _ := m.getClusterState(s.cluster)
			trace.Debug("cluster ", s.cluster, state)
			clusters[s.cluster] = state
		}
	}
	for k, v := range clusters {
		globalState := v.State.Generated.State
		if globalState == "up" {
			fmt.Printf("Cluster %s:\n", k)
		} else {
			fmt.Printf("Cluster %s is %s. Too few nodes available.\n", k, color.HiRedString("%s", globalState))
		}
		for serviceType, serviceList := range v.Service {
			for dn, dv := range serviceList.Node {
				nodeState := dv.State.Generated.State
				if nodeState == "up" {
					fmt.Printf("%s/%s/%s: %v\n", k, serviceType, dn, nodeState)
				} else {
					fmt.Printf("%s/%s/%s: %v\n", k, serviceType, dn, color.HiRedString(nodeState))
				}
			}
		}
	}
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/get_node_state.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// code for the "vespa-get-node-state" command
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"fmt"
	"os"
	"strconv"

	"github.com/fatih/color"
	"github.com/spf13/cobra"
	"github.com/vespa-engine/vespa/client/go/internal/admin/envvars"
	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
	"github.com/vespa-engine/vespa/client/go/internal/build"
)

const (
	longdesc = `Retrieve the state of one or more storage services from the fleet controller. Will list the state of the locally running services, possibly restricted to less by options.`
	header   = `Shows the various states of one or more nodes in a Vespa Storage cluster. There exist three different type of node states. They are:

  Unit state      - The state of the node seen from the cluster controller.
  User state      - The state we want the node to be in. By default up. Can be
                    set by administrators or by cluster controller when it
                    detects nodes that are behaving badly.
  Generated state - The state of a given node in the current cluster state.
                    This is the state all the other nodes know about. This
                    state is a product of the other two states and cluster
                    controller logic to keep the cluster stable.`
)

func NewGetNodeStateCmd() *cobra.Command {
	var curOptions Options
	cmd := &cobra.Command{
		Use:               "vespa-get-node-state [-h] [-v] [-c cluster] [-t type] [-i index]",
		Short:             "Get the state of a node.",
		Long:              longdesc + "\n\n" + header,
		Version:           build.Version,
		Args:              cobra.MaximumNArgs(0),
		CompletionOptions: cobra.CompletionOptions{DisableDefaultCmd: true},
		Run: func(cmd *cobra.Command, args []string) {
			runGetNodeState(&curOptions)
		},
	}
	addCommonOptions(cmd, &curOptions)
	cmd.Flags().StringVarP(&curOptions.NodeType, "type", "t", "",
		"Node type - can either be 'storage' or 'distributor'. If not specified, the operation will use state for both types.")
	cmd.Flags().IntVarP(&curOptions.NodeIndex, "index", "i", OnlyLocalNode,
		"Node index. If not specified, all nodes found running on this host will be used.")
	return cmd
}

func runGetNodeState(opts *Options) {
	if opts.Silent {
		trace.Silent()
	}
	if opts.NoColors || os.Getenv(envvars.TERM) == "" {
		color.NoColor = true
	}
	trace.Info(header)
	m := detectModel(opts)
	sss := m.findSelectedServices(opts)
	clusters := make(map[string]*ClusterState)
	for _, s := range sss {
		state := clusters[s.cluster]
		if state == nil {
			state, _ = m.getClusterState(s.cluster)
			clusters[s.cluster] = state
		}
		if state == nil {
			trace.Warning("no state for cluster: ", s.cluster)
			continue
		}
		if nodes, ok := state.Service[s.serviceType]; ok {
			for name, node := range nodes.Node {
				if name == strconv.Itoa(s.index) {
					fmt.Printf("\n%s/%s.%s:\n", s.cluster, s.serviceType, name)
					dumpState(node.State.Unit, "Unit")
					dumpState(node.State.Generated, "Generated")
					dumpState(node.State.User, "User")
				}
			}
		} else {
			trace.Warning("no nodes for service type: ", s.serviceType)
			continue
		}

	}
}

func dumpState(s StateAndReason, tag string) {
	if s.State != "up" {
		s.State = color.HiRedString(s.State)
	}
	fmt.Printf("%s: %s: %s\n", tag, s.State, s.Reason)
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/known_state.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"fmt"
)

type KnownState string

// these are all the valid node states:
const (
	StateUp          KnownState = "up"
	StateDown        KnownState = "down"
	StateMaintenance KnownState = "maintenance"
	StateRetired     KnownState = "retired"
)

// verify that a string is one of the known states:
func knownState(s string) (KnownState, error) {
	alternatives := []KnownState{
		StateUp,
		StateDown,
		StateMaintenance,
		StateRetired,
	}
	for _, v := range alternatives {
		if s == string(v) {
			return v, nil
		}
	}
	return KnownState("unknown"), fmt.Errorf("<Wanted State> must be one of %v, was %s\n", alternatives, s)
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/model_config.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"encoding/json"
	"sort"
	"strings"

	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
)

type VespaModelConfig struct {
	VespaVersion string `json:"vespaVersion"`
	Hosts        []struct {
		Name     string `json:"name"`
		Services []struct {
			Name        string `json:"name"`
			Type        string `json:"type"`
			Configid    string `json:"configid"`
			Clustertype string `json:"clustertype"`
			Clustername string `json:"clustername"`
			Index       int    `json:"index"`
			Ports       []struct {
				Number int    `json:"number"`
				Tags   string `json:"tags"`
			} `json:"ports"`
		} `json:"services"`
	} `json:"hosts"`
}

func (m *VespaModelConfig) String() string {
	if m == nil {
		return "nil"
	}
	var buf strings.Builder
	buf.WriteString("vespa version: ")
	buf.WriteString(m.VespaVersion)
	for _, h := range m.Hosts {
		buf.WriteString("\n  host: ")
		buf.WriteString(h.Name)
		for _, s := range h.Services {
			buf.WriteString("\n    service: ")
			buf.WriteString(s.Name)
			buf.WriteString(" type: ")
			buf.WriteString(s.Type)
			buf.WriteString(" cluster: ")
			buf.WriteString(s.Clustername)
		}
		buf.WriteString("\n")
	}
	buf.WriteString("\n")
	return buf.String()
}

type ClusterControllerSpec struct {
	host string
	port int
}

func parseModelConfig(input string) *VespaModelConfig {
	codec := json.NewDecoder(strings.NewReader(input))
	var parsedJson VespaModelConfig
	err := codec.Decode(&parsedJson)
	if err != nil {
		trace.Trace("could not decode JSON >>>", input, "<<< error:", err)
		return nil
	}
	return &parsedJson
}

func (m *VespaModelConfig) findClusterControllers() []ClusterControllerSpec {
	res := make([]ClusterControllerSpec, 0, 1)
	for _, h := range m.Hosts {
		for _, s := range h.Services {
			if s.Type == "container-clustercontroller" {
				for _, p := range s.Ports {
					if strings.Contains(p.Tags, "state") {
						res = append(res, ClusterControllerSpec{
							host: h.Name, port: p.Number,
						})
					}
				}
			}
		}
	}
	return res
}

func (m *VespaModelConfig) findSelectedServices(opts *Options) []serviceSpec {
	res := make([]serviceSpec, 0, 5)
	for _, h := range m.Hosts {
		for _, s := range h.Services {
			spec := serviceSpec{
				cluster:     s.Clustername,
				serviceType: s.Type,
				index:       s.Index,
				host:        h.Name,
			}
			if s.Type == "storagenode" {
				// simplify:
				spec.serviceType = "storage"
			}
			if opts.wantService(spec) {
				res = append(res, spec)
			}
		}
	}
	sort.Slice(res, func(i, j int) bool {
		a := res[i]
		b := res[j]
		if a.cluster != b.cluster {
			return a.cluster < b.cluster
		}
		if a.serviceType != b.serviceType {
			return a.serviceType < b.serviceType
		}
		if a.index != b.index {
			return a.index < b.index
		}
		return a.host < b.host
	})
	return res
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/options.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"strconv"
	"strings"

	"github.com/fatih/color"
	"github.com/spf13/cobra"
	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
	"github.com/vespa-engine/vespa/client/go/internal/vespa"
)

const (
	OnlyLocalNode int = -2
	AllNodes      int = -1
)

type Options struct {
	Verbose              int
	Silent               bool
	ShowHidden           showHiddenFlag
	Force                bool
	NoColors             bool
	SafeMode             bool
	NoWait               bool
	Cluster              string
	ConfigServerHost     string
	ConfigServerPort     int
	ConfigRequestTimeout int
	NodeType             string
	NodeIndex            int
	WantedState          string
}

func (v *Options) String() string {
	var buf strings.Builder
	buf.WriteString("command-line options [")
	if v.Verbose > 0 {
		buf.WriteString(" verbosity=")
		buf.WriteString(strconv.Itoa(v.Verbose))
	}
	if v.Silent {
		buf.WriteString(" silent")
	}
	if v.ShowHidden.showHidden {
		buf.WriteString(" show-hidden")
	}
	if v.Force {
		buf.WriteString(color.HiYellowString(" force=true"))
	}
	if v.NoColors {
		buf.WriteString(" no-colors")
	}
	if v.SafeMode {
		buf.WriteString(" safe-mode")
	}
	if v.NoWait {
		buf.WriteString(color.HiYellowString(" no-wait=true"))
	}
	if v.Cluster != "" {
		buf.WriteString(" cluster=")
		buf.WriteString(v.Cluster)
	}
	if v.ConfigServerHost != "" {
		buf.WriteString(" config-server=")
		buf.WriteString(v.ConfigServerHost)
	}
	if v.ConfigServerPort != 0 {
		buf.WriteString(" config-server-port=")
		buf.WriteString(strconv.Itoa(v.ConfigServerPort))
	}
	if v.ConfigRequestTimeout != 90 {
		buf.WriteString(" config-request-timeout=")
		buf.WriteString(strconv.Itoa(v.ConfigRequestTimeout))
	}
	if v.NodeType != "" {
		buf.WriteString(" node-type=")
		buf.WriteString(v.NodeType)
	}
	if v.NodeIndex >= 0 {
		buf.WriteString(" node-index=")
		buf.WriteString(strconv.Itoa(int(v.NodeIndex)))
	}
	if v.WantedState != "" {
		buf.WriteString(" WantedState=")
		buf.WriteString(v.WantedState)
	}
	buf.WriteString(" ]")
	return buf.String()
}

type serviceSpec struct {
	cluster     string
	serviceType string
	index       int
	host        string
}

func (o *Options) wantService(s serviceSpec) bool {
	if o.Cluster != "" && o.Cluster != s.cluster {
		return false
	}
	if o.NodeType == "" {
		if s.serviceType != "storage" && s.serviceType != "distributor" {
			return false
		}
	} else if o.NodeType != s.serviceType {
		return false
	}
	switch o.NodeIndex {
	case OnlyLocalNode:
		myName, _ := vespa.FindOurHostname()
		return s.host == "localhost" || s.host == myName
	case AllNodes:
		return true
	case s.index:
		return true
	default:
		return false
	}
}

func addCommonOptions(cmd *cobra.Command, curOptions *Options) {
	cmd.Flags().BoolVar(&curOptions.NoColors, "nocolors", false, "Do not use ansi colors in print.")
	cmd.Flags().BoolVarP(&curOptions.Silent, "silent", "s", false, "Create less verbose output.")
	cmd.Flags().CountVarP(&curOptions.Verbose, "verbose", "v", "Create more verbose output.")
	cmd.Flags().IntVar(&curOptions.ConfigRequestTimeout, "config-request-timeout", 90, "Timeout of config request")
	cmd.Flags().IntVar(&curOptions.ConfigServerPort, "config-server-port", 0, "Port to connect to config server on")
	cmd.Flags().StringVar(&curOptions.ConfigServerHost, "config-server", "", "Host name of config server to query")
	cmd.Flags().StringVarP(&curOptions.Cluster, "cluster", "c", "",
		"Cluster name. If unspecified, and vespa is installed on current node, information will be attempted auto-extracted")
	cmd.Flags().MarkHidden("config-request-timeout")
	cmd.Flags().MarkHidden("config-server-port")
	cmd.Flags().MarkHidden("nocolors")
	curOptions.ShowHidden.cmd = cmd
	flag := cmd.Flags().VarPF(&curOptions.ShowHidden, "show-hidden", "", "Also show hidden undocumented debug options.")
	flag.NoOptDefVal = "true"
	cobra.OnInitialize(func() {
		if curOptions.Silent {
			trace.Silent()
		} else {
			trace.AdjustVerbosity(curOptions.Verbose)
		}
	})
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/run_curl.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"bytes"
	"fmt"
	"io"
	"os"
	"os/exec"
	"strings"

	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
	"github.com/vespa-engine/vespa/client/go/internal/curl"
	"github.com/vespa-engine/vespa/client/go/internal/vespa"
)

func curlCommand(url string, args []string) (*curl.Command, error) {
	tls, err := vespa.LoadTlsConfig()
	if err != nil {
		return nil, err
	}
	if tls != nil && strings.HasPrefix(url, "http:") {
		url = "https:" + url[5:]
	}
	cmd, err := curl.RawArgs(url, args...)
	if err != nil {
		return nil, err
	}
	if tls != nil {
		if tls.DisableHostnameValidation {
			cmd, err = curl.RawArgs(url, append(args, "--insecure")...)
			if err != nil {
				return nil, err
			}
		}
		cmd.PrivateKey = tls.Files.PrivateKey
		cmd.Certificate = tls.Files.Certificates
		cmd.CaCertificate = tls.Files.CaCertificates
	}
	return cmd, err
}

func curlGet(url string, output io.Writer) error {
	cmd, err := curlCommand(url, commonCurlArgs())
	if err != nil {
		return err
	}
	trace.Trace("running curl:", cmd.String())
	err = cmd.Run(output, os.Stderr)
	return err
}

func curlPost(url string, input []byte) (string, error) {
	cmd, err := curlCommand(url, commonCurlArgs())
	if err != nil {
		return "", err
	}
	cmd.Method = "POST"
	cmd.Header("Content-Type", "application/json")
	cmd.WithBodyInput(bytes.NewReader(input))
	var out bytes.Buffer
	trace.Debug("POST input: " + string(input))
	trace.Trace("running curl:", cmd.String())
	err = cmd.Run(&out, os.Stderr)
	if err != nil {
		if ee, ok := err.(*exec.ExitError); ok {
			if ee.ProcessState.ExitCode() == 7 {
				return "", fmt.Errorf("HTTP request to %s failed, could not connect", url)
			}
		}
		return "", fmt.Errorf("HTTP request failed with curl %s", err.Error())
	}
	return out.String(), err
}

func commonCurlArgs() []string {
	return []string{
		"-A", "vespa-cluster-state",
		"--silent",
		"--show-error",
		"--connect-timeout", "30",
		"--max-time", "1200",
		"--write-out", "\n%{http_code}",
	}
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/set_node_state.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// code for the "vespa-set-node-state" command
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"encoding/json"
	"fmt"
	"os"
	"strconv"

	"github.com/fatih/color"
	"github.com/spf13/cobra"
	"github.com/vespa-engine/vespa/client/go/internal/admin/envvars"
	"github.com/vespa-engine/vespa/client/go/internal/admin/trace"
	"github.com/vespa-engine/vespa/client/go/internal/build"
	"github.com/vespa-engine/vespa/client/go/internal/osutil"
)

const (
	usageSetNodeState = `vespa-set-node-state  [Options] <Wanted State> [Description]

Arguments:
 Wanted State : User state to set. This must be one of up, down, maintenance or retired.
 Description  : Give a reason for why you are altering the user state, which will show up in various admin tools. (Use double quotes to give a reason
                with whitespace in it)`

	longSetNodeState = `Set the user state of a node. This will set the generated state to the user state if the user state is "better" than the generated state that would
have been created if the user state was up. For instance, a node that is currently in initializing state can be forced into down state, while a node
that is currently down cannot be forced into retired state, but can be forced into maintenance state.`
)

func NewSetNodeStateCmd() *cobra.Command {
	var curOptions Options
	cmd := &cobra.Command{
		Use:     usageSetNodeState,
		Short:   "vespa-set-node-state [Options] <Wanted State> [Description]",
		Long:    longSetNodeState,
		Version: build.Version,
		Args: func(cmd *cobra.Command, args []string) error {
			switch {
			case len(args) < 1:
				return fmt.Errorf("Missing <Wanted State>")
			case len(args) > 2:
				return fmt.Errorf("Too many arguments, maximum is 2")
			}
			_, err := knownState(args[0])
			return err
		},
		CompletionOptions: cobra.CompletionOptions{DisableDefaultCmd: true},
		Run: func(cmd *cobra.Command, args []string) {
			runSetNodeState(&curOptions, args)
		},
	}
	addCommonOptions(cmd, &curOptions)
	cmd.Flags().BoolVarP(&curOptions.Force, "force", "f", false,
		"Force execution")
	cmd.Flags().BoolVarP(&curOptions.NoWait, "no-wait", "n", false,
		"Do not wait for node state changes to be visible in the cluster before returning.")
	cmd.Flags().BoolVarP(&curOptions.SafeMode, "safe", "a", false,
		"Only carries out state changes if deemed safe by the cluster controller.")
	cmd.Flags().StringVarP(&curOptions.NodeType, "type", "t", "",
		"Node type - can either be 'storage' or 'distributor'. If not specified, the operation will set state for both types.")
	cmd.Flags().IntVarP(&curOptions.NodeIndex, "index", "i", OnlyLocalNode,
		"Node index. If not specified, all nodes found running on this host will be used.")
	cmd.Flags().MarkHidden("no-wait")
	return cmd
}

func runSetNodeState(opts *Options, args []string) {
	if opts.Silent {
		trace.Silent()
	}
	if opts.NoColors || os.Getenv(envvars.TERM) == "" {
		color.NoColor = true
	}
	wanted, err := knownState(args[0])
	if err != nil {
		osutil.ExitErr(err)
	}
	reason := ""
	if len(args) > 1 {
		reason = args[1]
	}
	if !opts.Force && wanted == StateMaintenance && opts.NodeType != "storage" {
		fmt.Println(color.HiYellowString(
			`Setting the distributor to maintenance mode may have severe consequences for feeding!
Please specify -t storage to only set the storage node to maintenance mode, or -f to override this error.`))
		return
	}
	m := detectModel(opts)
	sss := m.findSelectedServices(opts)
	if len(sss) == 0 {
		fmt.Println(color.HiYellowString("Attempted setting of user state for no nodes"))
		return
	}
	for _, s := range sss {
		_, cc := m.getClusterState(s.cluster)
		cc.setNodeUserState(s, wanted, reason, opts)
	}
}

type SetNodeStateJson struct {
	State struct {
		User StateAndReason `json:"user"`
	} `json:"state"`
	ResponseWait string `json:"response-wait,omitempty"`
	Condition    string `json:"condition,omitempty"`
}

func splitResultCode(s string) (int, string) {
	for idx := len(s); idx > 0; {
		idx--
		if s[idx] == '\n' {
			resCode, err := strconv.Atoi(s[idx+1:])
			if err != nil {
				return -1, s
			}
			return resCode, s[:idx]
		}
	}
	return -1, s
}

func (cc *ClusterControllerSpec) setNodeUserState(s serviceSpec, wanted KnownState, reason string, opts *Options) error {
	var request SetNodeStateJson
	request.State.User.State = string(wanted)
	request.State.User.Reason = reason
	if opts.NoWait {
		request.ResponseWait = "no-wait"
	}
	if opts.SafeMode {
		request.Condition = "safe"
	}
	jsonBytes, err := json.Marshal(request)
	if err != nil {
		osutil.ExitErr(err)
	}
	url := fmt.Sprintf("http://%s:%d/cluster/v2/%s/%s/%d",
		cc.host, cc.port,
		s.cluster, s.serviceType, s.index)
	result, err := curlPost(url, jsonBytes)
	resCode, output := splitResultCode(result)
	if resCode < 200 || resCode >= 300 {
		fmt.Println(color.HiYellowString("failed with HTTP code %d", resCode))
		fmt.Println(output)
	} else {
		fmt.Print(output, "OK\n")
	}
	return err
}

```

### Core Architecture Module: `client/go/internal/admin/clusterstate/show_hidden.go`
```
// Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
// Author: arnej

// utilities to get and manipulate node states in a storage cluster
package clusterstate

import (
	"strconv"

	"github.com/spf13/cobra"
	"github.com/spf13/pflag"
)

// handle CLI flag --show-hidden

type showHiddenFlag struct {
	showHidden bool
	cmd        *cobra.Command
}

func (v *showHiddenFlag) Type() string {
	return ""
}

func (v *showHiddenFlag) String() string {
	return strconv.FormatBool(v.showHidden)
}

func (v *showHiddenFlag) Set(val string) error {
	b, err := strconv.ParseBool(val)
	v.showHidden = b
	v.cmd.Flags().VisitAll(func(f *pflag.Flag) { f.Hidden = false })
	return err
}

func (v *showHiddenFlag) IsBoolFlag() bool { return true }

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #38252** (2026-10-16): **Make vespalib nice test independent of starting nice value [MERGEOK]**
  *Symptoms*: ## What  - Make the vespalib nice tests use the starting nice value and the remaining range up to 19. - Preserve the per-thread, init-function, nested, and maximum-value checks; skip cases only when there is too little headroom for distinct values.  ## Why  Buildkite agent v4 runs job commands at nice 5 (buildkite/agent#4100), so the test's nice-0 assumption fails even though the production mapping is correct.  ## How to test  - Built `vespalib_nice_test_app` with CMake in the official Vespa development image. - Ran the executable at starting nice values 0, 5, and 15; all five tests passed each time. 
  **Post-Mortem & Fix Analysis**:
  > Would be nice if someone else review this as well, but merging now to try to fix factory

- **Issue #35165** (2025-11-19): **Segfault in BitVector::getNextFalseBit**
  *Symptoms*: **Describe the bug**  BitVector::GetNextBit heavily relies on guard bit as stop condition of [this cycle](https://github.com/vespa-engine/vespa/blob/c37f89a8c712d734f0f86fb98cfeb83cf346be16/searchlib/src/vespa/searchlib/common/bitvector.h#L383).  As guard bit is one, getNextFalseBit won't stop on the guard bit and continue iteration.  **To Reproduce**  Unit test below fails with `cmake3 . -DVESPA_USE_SANITIZER=address` build.  ```cc TEST(BitVector, guardbit_with_next_false) {     constexpr size_t kBitsPerByte = 8;     // I made BitVector::getAlignment() public for the purpose of this test.     constexpr size_t kBitSize = BitVector::getAlignment() * kBitsPerByte - 1;      // For the vector of aligned size contains only ones,     // bv->getNextFalseBit(0) could read beyond the allocated memory bound.     auto bv = BitVector::create(kBitSize);     for (uint32_t i = 0; i < kBitSize; ++i) {         bv->setBit(i);     }     EXPECT_EQ(bv->getNextFalseBit(0), kBitSize); } ```  **Vespa version** I checked on 8.558.9, but the issue should be reproducible on master.  **Additional context** I haven't tried to reproduce it on the application layer, but it should be doable.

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

### Incident Patch 1: `d6cda4c7` (2026-12-12)
**Commit Message**: Set service.version for container traces from the running binary

The container config model wrote the wanted Vespa version into
TelemetryConfig as the resource attribute service.version. The wanted
version changes at the start of every Vespa upgrade, so TelemetryConfig
changed on all containers at the same time. TelemetryProvider takes
that config and JettyHttpServer takes Telemetry, so every container
built a new HTTP server, and the old server is closed before the new
one is started.

Remove the attribute from the config. OtelTelemetry now sets
service.version from Vtag.currentVersion, after it has copied the
attributes from the config, so the version of the running binary also
wins over the value that config models of older Vespa versions still
send.

container-opentelemetry gets the component module in provided scope
and imports com.yahoo.component from the container-disc bundle as a
mandatory import. vespajlib is added in test scope, because the static
initializer of Vtag needs com.yahoo.text.

Co-Authored-By: Claude Fable 5.2 <[REDACTED_EMAIL]>

**File**: `config-model/src/main/java/com/yahoo/vespa/model/container/ContainerCluster.java` (modified, +0/-1)
```diff
@@ -586,7 +586,6 @@ private Map<String, String> telemetryResourceAttributes(DeployState deployState,
 
         Map<String, String> attributes = new LinkedHashMap<>();
         attributes.put("service.name", serviceName);
-        attributes.put("service.version", deployState.getWantedNodeVespaVersion().toFullString());
         attributes.put("application", applicationId.application().value());
         attributes.put("tenant", applicationId.tenant().value());
         attributes.put("zone", this.zone.systemLocalValue());
```

**File**: `config-model/src/test/java/com/yahoo/vespa/model/container/ContainerClusterTest.java` (modified, +23/-1)
```diff
@@ -7,6 +7,7 @@
 import com.yahoo.cloud.config.CuratorConfig;
 import com.yahoo.cloud.config.ZookeeperServerConfig;
 import com.yahoo.component.ComponentId;
+import com.yahoo.component.Version;
 import com.yahoo.config.model.api.ApplicationClusterEndpoint;
 import com.yahoo.config.model.api.ContainerEndpoint;
 import com.yahoo.config.model.builder.xml.test.DomBuilderTest;
@@ -388,7 +389,28 @@ void telemetryResourceAttributesIncludeServiceIdentity() {
         TelemetryConfig config = builder.build();
 
         assertEquals("a1.i1.search-cluster", config.resourceAttribute("service.name"));
-        assertEquals(state.getWantedNodeVespaVersion().toFullString(), config.resourceAttribute("service.version"));
+        // The container sets service.version itself, from the version of the running binary.
+        assertFalse(config.resourceAttribute().containsKey("service.version"));
+    }
+
+    @Test
+    void telemetryConfigDoesNotDependOnWantedVespaVersion() {
+        // A config value that changes on every Vespa upgrade makes all containers rebuild the HTTP server
+        // at the start of the upgrade, because the HTTP server depends on the telemetry component.
+        assertEquals(telemetryConfig(new Version(8, 600, 1)), telemetryConfig(new Version(8, 601, 2)));
+    }
+
+    private static TelemetryConfig telemetryConfig(Version wantedNodeVespaVersion) {
+        DeployState state = new DeployState.Builder()
+                .properties(new TestProperties().setApplicationId(ApplicationId.from("t1", "a1", "i1")))
+                .wantedNodeVespaVersion(wantedNodeVespaVersion)
+                .build();
+        MockRoot root = new MockRoot("foo", state);
+        ApplicationContainerCluster cluster = new ApplicationContainerCluster(root, "container", "search-cluster", state);
+
+        TelemetryConfig.Builder builder = new TelemetryConfig.Builder();
+        cluster.getConfig(builder);
+        return builder.build();
     }
 
     private void assertNames(SystemName systemName, ApplicationId appId, Set<ContainerEndpoint> globalEndpoints, List<String> expectedSharedL4Names) {
```

**File**: `container-opentelemetry/pom.xml` (modified, +22/-1)
```diff
@@ -49,6 +49,15 @@
             <version>${project.version}</version>
             <scope>provided</scope>
         </dependency>
+        <dependency>
+            <!-- Vtag: the Vespa version of the running binary, for the service.version resource attribute.
+                 Must stay provided: with compile scope component.jar is embedded, and this bundle gets its
+                 own copy of com.yahoo.component. -->
+            <groupId>com.yahoo.vespa</groupId>
+            <artifactId>component</artifactId>
+            <version>${project.version}</version>
+            <scope>provided</scope>
+        </dependency>
 
         <!-- compile => embedded into the bundle; versions managed by container-dependency-versions (opentelemetry-bom).
              Every module is declared directly (not via transitive resolution): the maven-bundle-plugin does not
@@ -135,6 +144,15 @@
             <artifactId>junit-jupiter</artifactId>
             <scope>test</scope>
         </dependency>
+        <dependency>
+            <!-- Vtag's static initializer builds a com.yahoo.component.Version, which uses com.yahoo.text.
+                 component has vespajlib in provided scope, so it does not come with component. At runtime
+                 Vtag is loaded by the container-disc bundle, which gets com.yahoo.text from jdisc_core. -->
+            <groupId>com.yahoo.vespa</groupId>
+            <artifactId>vespajlib</artifactId>
+            <version>${project.version}</version>
+            <scope>test</scope>
+        </dependency>
         <dependency>
             <!-- InMemorySpanExporter for asserting on emitted spans -->
             <groupId>io.opentelemetry</groupId>
@@ -215,10 +233,13 @@
                              ai.vespa.telemetry <- configdefinitions bundle (TelemetryConfig; preinstalled)
                              com.yahoo.security, com.yahoo.security.tls <- security-utils bundle (preinstalled);
                                  these are two SEPARATE OSGi packages, listing the first does not cover the second
-                             com.yahoo.vespa.defaults <- jdisc_core system packages (Defaults) -->
+                             com.yahoo.vespa.defaults <- jdisc_core system packages (Defaults)
+                             com.yahoo.component <- container-disc bundle (Vtag; container-disc embeds component.jar
+                                 and pre-installs this bundle, so the two bundles import from each other) -->
                         <Import-Package>
                             ai.vespa.telemetry,
                             com.fasterxml.jackson.core,
+                            com.yahoo.component,
                             com.yahoo.security,
                             com.yahoo.security.tls,
                             com.yahoo.vespa.defaults,
```

**File**: `container-opentelemetry/src/main/java/ai/vespa/telemetry/otel/OtelTelemetry.java` (modified, +18/-3)
```diff
@@ -5,6 +5,7 @@
 import ai.vespa.telemetry.api.NoopTelemetry;
 import ai.vespa.telemetry.api.Telemetry;
 import ai.vespa.telemetry.api.trace.ScopedTracer;
+import com.yahoo.component.Vtag;
 import com.yahoo.security.X509SslContext;
 import com.yahoo.security.tls.TlsContext;
 import com.yahoo.security.tls.TransportSecurityUtils;
@@ -86,9 +87,7 @@ public static Telemetry create(TelemetryConfig config) {
         }
         X509SslContext ssl = tlsContext.sslContext();
 
-        AttributesBuilder attributes = Attributes.builder();
-        config.resourceAttribute().forEach(attributes::put);
-        Resource resource = Resource.getDefault().merge(Resource.create(attributes.build()));
+        Resource resource = resource(config);
 
         return new OtelTelemetry(OpenTelemetrySdk.builder()
                 .setTracerProvider(SdkTracerProvider.builder()
@@ -104,6 +103,22 @@ public static Telemetry create(TelemetryConfig config) {
                 .build());
     }
 
+    /**
+     * Builds the OTel resource from the resource attributes in the config, and adds the Vespa version of the
+     * running binary as {@code service.version}.
+     *
+     * <p>The version is not part of the config, because a config value that changes on every Vespa upgrade
+     * makes the container rebuild this component and everything that depends on it, including the HTTP server.
+     * It is set after the attributes from the config are copied, so that it wins over a {@code service.version}
+     * sent by the config model of an older Vespa version.</p>
+     */
+    static Resource resource(TelemetryConfig config) {
+        AttributesBuilder attributes = Attributes.builder();
+        config.resourceAttribute().forEach(attributes::put);
+        attributes.put("service.version", Vtag.currentVersion.toFullString());
+        return Resource.getDefault().merge(Resource.create(attributes.build()));
+    }
+
     /**
      * Builds the local host's Alloy OTLP endpoint from the hostname host-admin wrote into the container,
      * or {@code null} if the file is missing, unreadable or empty.
```

**File**: `container-opentelemetry/src/test/java/ai/vespa/telemetry/otel/OtelTelemetryTest.java` (modified, +32/-0)
```diff
@@ -1,6 +1,10 @@
 // Copyright Vespa.ai. Licensed under the terms of the Apache 2.0 license. See LICENSE in the project root.
 package ai.vespa.telemetry.otel;
 
+import ai.vespa.telemetry.TelemetryConfig;
+import com.yahoo.component.Vtag;
+import io.opentelemetry.api.common.AttributeKey;
+import io.opentelemetry.sdk.resources.Resource;
 import org.junit.jupiter.api.Test;
 import org.junit.jupiter.api.io.TempDir;
 
@@ -35,4 +39,32 @@ void returns_null_when_file_blank(@TempDir Path dir) throws IOException {
         assertNull(OtelTelemetry.resolveEndpoint(file));
     }
 
+    @Test
+    void resource_has_config_attributes_and_version_of_running_binary() {
+        TelemetryConfig config = config()
+                .resourceAttribute("service.name", "a1.i1.search-cluster")
+                .build();
+        Resource resource = OtelTelemetry.resource(config);
+        assertEquals("a1.i1.search-cluster", resource.getAttribute(AttributeKey.stringKey("service.name")));
+        assertEquals(Vtag.currentVersion.toFullString(), resource.getAttribute(AttributeKey.stringKey("service.version")));
+    }
+
+    @Test
+    void version_of_running_binary_wins_over_service_version_from_config() {
+        // Config models of older Vespa versions send the wanted Vespa version as service.version.
+        TelemetryConfig config = config()
+                .resourceAttribute("service.version", "1.2.3")
+                .build();
+        Resource resource = OtelTelemetry.resource(config);
+        assertEquals(Vtag.currentVersion.toFullString(), resource.getAttribute(AttributeKey.stringKey("service.version")));
+    }
+
+    /** The config definition has no default values, so a test config must set every value. */
+    private static TelemetryConfig.Builder config() {
+        return new TelemetryConfig.Builder()
+                .enabled(true)
+                .samplingRatio(1.0)
+                .endpointHostnameFile("var/vespa/host-hostname");
+    }
+
 }
```

---

### Incident Patch 2: `4ce25fd6` (2026-12-13)
**Commit Message**: Remove 'expression:' prefix most places

**File**: `client/go/internal/cli/cmd/testdata/applications/withSource/src/main/application/schemas/msmarco.sd` (modified, +24/-24)
```diff
@@ -72,10 +72,10 @@ schema msmarco {
 
     rank-profile word2vec_title_body_all inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor)*attribute(title_word2vec))
+            sum(query(tensor)*attribute(title_word2vec))
         }
         function dot_product_body() {
-            expression: sum(query(tensor)*attribute(body_word2vec))
+            sum(query(tensor)*attribute(body_word2vec))
         }
         first-phase {
             expression: dot_product_title() + dot_product_body()
@@ -89,10 +89,10 @@ schema msmarco {
 
     rank-profile gse_title_body_all inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor_gse)*attribute(title_gse))
+            sum(query(tensor_gse)*attribute(title_gse))
         }
         function dot_product_body() {
-            expression: sum(query(tensor_gse)*attribute(body_gse))
+            sum(query(tensor_gse)*attribute(body_gse))
         }
         first-phase {
             expression: dot_product_title() + dot_product_body()
@@ -106,10 +106,10 @@ schema msmarco {
 
     rank-profile bert_title_body_all inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor_bert)*attribute(title_bert))
+            sum(query(tensor_bert)*attribute(title_bert))
         }
         function dot_product_body() {
-            expression: sum(query(tensor_bert)*attribute(body_bert))
+            sum(query(tensor_bert)*attribute(body_bert))
         }
         first-phase {
             expression: dot_product_title() + dot_product_body()
@@ -123,10 +123,10 @@ schema msmarco {
 
     rank-profile bm25_word2vec_title_body_all inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor)*attribute(title_word2vec))
+            sum(query(tensor)*attribute(title_word2vec))
         }
         function dot_product_body() {
-            expression: sum(query(tensor)*attribute(body_word2vec))
+            sum(query(tensor)*attribute(body_word2vec))
         }
         first-phase {
             expression: bm25(title) + bm25(body) + dot_product_title() + dot_product_body()
@@ -142,10 +142,10 @@ schema msmarco {
 
     rank-profile bm25_gse_title_body_all inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor_gse)*attribute(title_gse))
+            sum(query(tensor_gse)*attribute(title_gse))
         }
         function dot_product_body() {
-            expression: sum(query(tensor_gse)*attribute(body_gse))
+            sum(query(tensor_gse)*attribute(body_gse))
         }
         first-phase {
             expression: bm25(title) + bm25(body) + dot_product_title() + dot_product_body()
@@ -161,10 +161,10 @@ schema msmarco {
 
     rank-profile bm25_bert_title_body_all inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor_bert)*attribute(title_bert))
+            sum(query(tensor_bert)*attribute(title_bert))
         }
         function dot_product_body() {
-            expression: sum(query(tensor_bert)*attribute(body_bert))
+            sum(query(tensor_bert)*attribute(body_bert))
         }
         first-phase {
             expression: bm25(title) + bm25(body) + dot_product_title() + dot_product_body()
@@ -180,10 +180,10 @@ schema msmarco {
 
     rank-profile listwise_bm25_bert_title_body_all inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor_bert)*attribute(title_bert))
+            sum(query(tensor_bert)*attribute(title_bert))
         }
         function dot_product_body() {
-            expression: sum(query(tensor_bert)*attribute(body_bert))
+            sum(query(tensor_bert)*attribute(body_bert))
         }
         first-phase {
             expression: 0.9005951 * bm25(title) + 2.2043643 * bm25(body) + 0.13506432 * dot_product_title() + 0.5840874 * dot_product_body()
@@ -199,10 +199,10 @@ schema msmarco {
 
     rank-profile listwise_linear_bm25_gse_title_body_and inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor_gse)*attribute(title_gse))
+            sum(query(tensor_gse)*attribute(title_gse))
         }
         function dot_product_body() {
-            expression: sum(query(tensor_gse)*attribute(body_gse))
+            sum(query(tensor_gse)*attribute(body_gse))
         }
         first-phase {
             expression: 0.12408562 * bm25(title) + 0.36673144 * bm25(body) + 6.2273498 * dot_product_title() + 5.671119 * dot_product_body()
@@ -218,10 +218,10 @@ schema msmarco {
 
     rank-profile listwise_linear_bm25_gse_title_body_or inherits default {
         function dot_product_title() {
-            expression: sum(query(tensor_gse)*attribute(title_gse))
+            sum(query(tensor_gse)*attribute(title_gse))
         }
         function dot_product_body() {
-            expression: sum(query(tensor_gse)*
```

**File**: `config-model/src/test/cfg/application/ml_models/schemas/test.sd` (modified, +5/-5)
```diff
@@ -10,23 +10,23 @@ search test {
     rank-profile test {
 
         function input() {
-            expression: attribute(argument)
+            attribute(argument)
         }
 
         function Placeholder() {
-            expression: attribute(argument)
+            attribute(argument)
         }
 
         function mnist_softmax_onnx() {
-            expression: onnx_vespa("mnist_softmax")
+            onnx_vespa("mnist_softmax")
         }
 
         function my_xgboost() {
-            expression: xgboost("xgboost_2_2")
+            xgboost("xgboost_2_2")
         }
 
         function my_lightgbm() {
-            expression: lightgbm("lightgbm_regression")
+            lightgbm("lightgbm_regression")
         }
 
         first-phase {
```

**File**: `config-model/src/test/cfg/application/onnx/schemas/test.sd` (modified, +1/-1)
```diff
@@ -17,7 +17,7 @@ search test {
 
     rank-profile test {
         function my_function() {
-            expression: tensor<float>(d0[1])(1)
+            tensor<float>(d0[1])(1)
         }
         first-phase {
             expression: onnx(my_add).out{d0:1}
```

**File**: `config-model/src/test/derived/function_arguments/test.sd` (modified, +8/-8)
```diff
@@ -16,35 +16,35 @@ schema args {
     rank-profile test {
 
         function sin(x) {  # shadows internal function "sin"
-            expression: sqrt(x)
+            sqrt(x)
         }
 
         function my_func(x) {
-            expression: x * x
+            x * x
         }
 
         function test_numeric_constants() {
-            expression: my_func(10) + my_func(10.1) + my_func(-10) + my_func(-10.1)
+            my_func(10) + my_func(10.1) + my_func(-10) + my_func(-10.1)
         }
 
         function test_string_constants() {
-            expression: my_func("string")  # + my_func(-"string") -> -"string" parses but not a valid Value
+            my_func("string")  # + my_func(-"string") -> -"string" parses but not a valid Value
         }
 
         function test_features() {
-            expression: my_func(attribute(f1)) + my_func(term(0).significance) + my_func(cos(-1.1)) + my_func(cos(attribute(f1)))
+            my_func(attribute(f1)) + my_func(term(0).significance) + my_func(cos(-1.1)) + my_func(cos(attribute(f1)))
         }
 
         function test_feature_shadowing() {
-            expression: my_func(sin(3.14)) + my_func(cos(3.14))
+            my_func(sin(3.14)) + my_func(cos(3.14))
         }
 
         function test_identifiers() {
-            expression: my_func(if) + my_func(unknown) + my_func(cos)
+            my_func(if) + my_func(unknown) + my_func(cos)
         }
 
         function test_parses_but_invalid() {
-            expression: my_func(attribute(query(q1)))
+            my_func(attribute(query(q1)))
         }
 
     }
```

**File**: `config-model/src/test/derived/function_arguments_with_expressions/test.sd` (modified, +14/-14)
```diff
@@ -16,59 +16,59 @@ schema test {
     rank-profile test {
 
         function my_square(x) {
-            expression: x * x
+            x * x
         }
 
         function test_constant() {
-            expression: my_square(2) + my_square(-3.14)
+            my_square(2) + my_square(-3.14)
         }
 
         function test_arithmetic() {
-            expression: my_square(attribute(i1) * 2) + my_square(attribute(i1) < 1)
+            my_square(attribute(i1) * 2) + my_square(attribute(i1) < 1)
         }
 
         function test_not_neg() {
-            expression: my_square( ! attribute(i1) ) + my_square( -attribute(i1) )
+            my_square( ! attribute(i1) ) + my_square( -attribute(i1) )
         }
 
         function test_if_in() {
-            expression: my_square( if(attribute(i1) in [0,1,2], 0, 1) ) + my_square( attribute(i1) in [0,1,2] )
+            my_square( if(attribute(i1) in [0,1,2], 0, 1) ) + my_square( attribute(i1) in [0,1,2] )
         }
 
         function test_function() {
-            expression: my_square( cos(attribute(i1)) )
+            my_square( cos(attribute(i1)) )
         }
 
         function test_embraced() {
-            expression: my_square( ( attribute(i1) * 2 ) )
+            my_square( ( attribute(i1) * 2 ) )
         }
 
         function my_func(t) {
-            expression: sum(t, x) + 1
+            sum(t, x) + 1
         }
 
         function test_func() {
-            expression: my_func( attribute(t1) )
+            my_func( attribute(t1) )
         }
 
         function test_tensor_func_with_expr() {
-            expression: my_func( attribute(t1) * attribute(t2) )
+            my_func( attribute(t1) * attribute(t2) )
         }
 
         function test_func_with_tensor_func() {
-            expression: my_func( map(attribute(t1), f(x)(x * x)) )
+            my_func( map(attribute(t1), f(x)(x * x)) )
         }
 
         function test_func_with_slice() {
-            expression: my_square( attribute(t1){x:0} )
+            my_square( attribute(t1){x:0} )
         }
 
         function test_func_via_func_with_expr() {
-            expression: call_func_with_expr( attribute(t1), attribute(t2) )
+            call_func_with_expr( attribute(t1), attribute(t2) )
         }
 
         function call_func_with_expr(a, b) {
-            expression: my_func( a * b )
+            my_func( a * b )
         }
 
     }
```

**File**: `config-model/src/test/derived/gemini2/gemini.sd` (modified, +4/-4)
```diff
@@ -13,19 +13,19 @@ schema gemini {
     rank-profile test {
 
         function wrapper2(x) {
-            expression: x
+            x
         }
 
 		function wrapper1(x) {
-			expression: wrapper2(x)
+			wrapper2(x)
 		}
 
         function toplevel() {
-            expression: wrapper1(attribute(right))
+            wrapper1(attribute(right))
         }
 
         function interfering() {
-            expression: wrapper1(attribute(wrong))
+            wrapper1(attribute(wrong))
         }
 
     }
```

**File**: `config-model/src/test/derived/globalphase_onnx_inside/test.sd` (modified, +10/-10)
```diff
@@ -59,20 +59,20 @@ schema test {
             expression: sum(attribute(aa))
         }
         function handicap() {
-            expression: query(yy)
+            query(yy)
         }
         global-phase {
             rerank-count: 13
             expression: sum(constant(ww) * (onnx(inside).foobar - handicap))
         }
         function indirect_a() {
-            expression: attribute(aa)
+            attribute(aa)
         }
         function indirect_x() {
-            expression: constant(xx)
+            constant(xx)
         }
         function indirect_b() {
-            expression: query(bb)
+            query(bb)
         }
     }
 
@@ -92,13 +92,13 @@ schema test {
             expression: sum(constant(ww) * onnx(twoside).foobar)
         }
         function indirect_a() {
-            expression: tensor(d1[3])(d1+attribute(extra))
+            tensor(d1[3])(d1+attribute(extra))
         }
         function indirect_x() {
-            expression: constant(xx)
+            constant(xx)
         }
         function indirect_b() {
-            expression: query(bb)
+            query(bb)
         }
     }
 
@@ -118,13 +118,13 @@ schema test {
             expression: sum(constant(ww) * onnx(another).foobar)
         }
         function indirect_a() {
-            expression: tensor(d1[3]):[0.25, attribute(extra), 0.75]
+            tensor(d1[3]):[0.25, attribute(extra), 0.75]
         }
         function indirect_x() {
-            expression: constant(xx)
+            constant(xx)
         }
         function indirect_b() {
-            expression: query(bb)
+            query(bb)
         }
     }
 
```

**File**: `config-model/src/test/derived/globalphase_token_functions/test.sd` (modified, +4/-4)
```diff
@@ -28,13 +28,13 @@ schema test {
             query(input) tensor(d0[32])
         }
         function input_ids() {
-            expression: tokenInputIds(128, query(input), attribute(tokens))
+            tokenInputIds(128, query(input), attribute(tokens))
         }
         function token_type_ids() {
-            expression: tokenTypeIds(128, query(input), attribute(tokens))
+            tokenTypeIds(128, query(input), attribute(tokens))
         }
         function attention_mask() {
-            expression: tokenAttentionMask(128, query(input), attribute(tokens))
+            tokenAttentionMask(128, query(input), attribute(tokens))
         }
         global-phase {
             rerank-count: 1000
@@ -44,7 +44,7 @@ schema test {
 
     rank-profile with-fun {
         function use_model() {
-            expression: attribute(outputidx) + 1.0
+            attribute(outputidx) + 1.0
         }
         global-phase {
             expression: use_model
```

---

### Incident Patch 3: `5f8490b0` (2026-12-13)
**Commit Message**: Merge pull request #38918 from vespa-engine/revert-38797-renovate/apache.httpcore5.vespa.version

Revert "fix(deps): update apache.httpcore5.vespa.version to v5.5"

**File**: `dependency-versions/pom.xml` (modified, +1/-1)
```diff
@@ -64,7 +64,7 @@
         <apache.httpclient.vespa.version>4.5.14</apache.httpclient.vespa.version>
         <apache.httpcore.vespa.version>4.4.16</apache.httpcore.vespa.version>
         <apache.httpclient5.vespa.version>5.6.5</apache.httpclient5.vespa.version>
-        <apache.httpcore5.vespa.version>5.5</apache.httpcore5.vespa.version>
+        <apache.httpcore5.vespa.version>5.4.4</apache.httpcore5.vespa.version>
         <apiguardian.vespa.version>1.1.2</apiguardian.vespa.version>
         <asm.vespa.version>9.11.1</asm.vespa.version>
         <assertj.vespa.version>3.27.7</assertj.vespa.version>
```

#### Recent Merged Pull Requests:
- **PR #38922** (2026-12-13): Remove 'expression:' prefix most places (@bratseth)
- **PR #38921** (2026-12-13): Use 'select ... from *' in most tests (@bratseth)
- **PR #38920** (2026-12-13): geoBoundingBox query item improvements (@bratseth)
- **PR #38918** (2026-12-13): Revert "fix(deps): update apache.httpcore5.vespa.version to v5.5" (@hmusum)
- **PR #38916** (2026-12-13): Accept 'select ... from * where ...' in the language server YQL grammar (@arnej27959)
- **PR #38914** (2026-12-12): Remove test of TelemetryConfig for two wanted Vespa versions (@onurkaracali)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
