# Domain I — Content & Information Intelligence: Content & Information Intelligence: rook-rook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rook-rook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T16:18:39.656Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rook-rook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rook-rook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T16:18:39.656Z`  
> **Learning ID**: `LEARN-EVO-rook-rook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), J (Search & Distribution Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rook-rook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rook-rook-learnings.md`  
> **Source**: github ([https://github.com/rook/rook](https://github.com/rook/rook))  
> **Source Version**: `e6263817`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-04T16:17:53.631Z  
> **Learning ID**: `learn-github-rook-rook`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): rook/rook

> **Canonical Artifact**: `07_PROJECT_LEARNING/rook-rook-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/rook/rook](https://github.com/rook/rook))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-04T16:17:53.625Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rook/rook`
- **Description**: Storage Orchestration for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 13729 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/rook/util/cmdreporter.go`
```
/*
Copyright 2019 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package util

import (
	"context"
	"fmt"
	"os/signal"

	"github.com/rook/rook/pkg/daemon/util"
	operator "github.com/rook/rook/pkg/operator/ceph"

	"github.com/rook/rook/cmd/rook/rook"
	"github.com/spf13/cobra"
)

// CmdReporterCmd defines a top-level utility command which runs a given command and stores the
// results in a ConfigMap. Operators are advised to use operator/k8sutil.CmdReporter, which wraps
// this functionality neatly rather than calling this with a custom setup.
var CmdReporterCmd = &cobra.Command{
	Use:   "cmd-reporter",
	Short: "Run a given command to completion, and store the result in a ConfigMap.",
	Long: `Run a given command to completion, and store the Stdout, Stderr, and return code
results of the command in a ConfigMap. If the ConfigMap already exists, the
Stdout, Stderr, and return code data which may be present in the ConfigMap
will be overwritten.

If cmd-reporter succeeds in running the command to completion, no error is
reported, even if the command's return code is nonzero (failure). Run will
terminate if the command could not be run for any reason or if there was an
error storing the command results into the ConfigMap. An application label
is applied to the ConfigMap. Run will also terminate if the label already
exists and has a different application's name; this may indicate that
it is not safe for cmd-reporter to edit the ConfigMap.`,
	Args:   cobra.NoArgs,
	Run:    runCmdReporter,
	Hidden: true, // do not advertise to end users
}

var (
	// run sub-command
	commandString string
	configMapName string
	namespace     string
)

func init() {
	// cmd-reporter
	CmdReporterCmd.Flags().StringVar(&commandString, "command", "",
		"The command to run in JSON list syntax. e.g., '[\"command\", \"--flag\", \"value\", \"arg\"]'")
	if err := CmdReporterCmd.MarkFlagRequired("command"); err != nil {
		panic(err)
	}

	CmdReporterCmd.Flags().StringVar(&configMapName, "config-map-name", "",
		"The name of the ConfigMap into which the result of the command will be stored.")
	if err := CmdReporterCmd.MarkFlagRequired("config-map-name"); err != nil {
		panic(err)
	}

	CmdReporterCmd.Flags().StringVar(&namespace, "namespace", "", "The namespace in which to create the ConfigMap.")
	if err := CmdReporterCmd.MarkFlagRequired("namespace"); err != nil {
		panic(err)
	}
}

func runCmdReporter(cCmd *cobra.Command, cArgs []string) {
	// Initialize the context
	ctx, cancel := signal.NotifyContext(context.Background(), operator.ShutdownSignals...)
	defer cancel()

	cmd, args, err := util.CmdReporterFlagArgumentToCommand(commandString)
	if err != nil {
		rook.TerminateFatal(fmt.Errorf("failed to parse '--command' argument [%s]. %+v", commandString, err))
	}

	context := rook.NewContext()
	reporter, err := util.NewCmdReporter(ctx, context.Clientset, cmd, args, configMapName, namespace)
	if err != nil {
		rook.TerminateFatal(fmt.Errorf("cannot start command-reporter. %+v", err))
	}
	err = reporter.Run()
	if err != nil {
		rook.TerminateFatal(err)
	}
}

```

### Core Architecture Module: `cmd/rook/util/doc.go`
```
/*
Copyright 2019 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

// Package util contains top-level utility commands which are neither storage backends nor
// associated with a particular storage backend.
package util

```

### Core Architecture Module: `pkg/daemon/ceph/util/util.go`
```
/*
Copyright 2017 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package util

import (
	"net"
	"strconv"

	"github.com/coreos/pkg/capnslog"
)

var logger = capnslog.NewPackageLogger("github.com/rook/rook", "op-ceph-util")

// GetIPFromEndpoint returns the IP from an endpoint string (192.168.0.1:6789)
func GetIPFromEndpoint(endpoint string) string {
	host, _, err := net.SplitHostPort(endpoint)
	if err != nil {
		logger.Errorf("failed to split ip and port for endpoint %q. %v", endpoint, err)
	}
	return host
}

// GetPortFromEndpoint returns the port from an endpoint string (192.168.0.1:6789)
func GetPortFromEndpoint(endpoint string) int32 {
	var port int64
	_, portString, err := net.SplitHostPort(endpoint)
	if err != nil {
		logger.Errorf("failed to split host and port for endpoint %q, assuming default Ceph port %q. %v", endpoint, portString, err)
	} else {
		//nolint:gosec // using Atoi to convert type into int is not a real risk
		port, err = strconv.ParseInt(portString, 10, 32)
		if err != nil {
			logger.Errorf("failed to convert %q to integer. %v", portString, err)
		}
	}
	//nolint:gosec // G109 No overflow:  we parsed to 32 bits above
	portInt32 := int32(port)
	return portInt32
}

```

### Core Architecture Module: `pkg/daemon/multus/statemachine.go`
```
/*
Copyright 2023 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package multus

import (
	"context"
	"fmt"
	"time"

	meta "k8s.io/apimachinery/pkg/apis/meta/v1"
)

type validationState interface {
	Run(ctx context.Context, vsm *validationStateMachine) (suggestions []string, err error)
}

type validationStateMachine struct {
	vt                *ValidationTest
	state             validationState
	timer             *time.Timer
	stateWasChanged   bool
	resourceOwnerRefs []meta.OwnerReference
	testResults       *ValidationTestResults
	lastSuggestions   []string
	lastErr           error
	done              bool
}

func (vsm *validationStateMachine) SetNextState(nextState validationState) {
	vsm.stateWasChanged = true
	vsm.state = nextState
}

func (vsm *validationStateMachine) Exit() {
	vsm.done = true
}

func (vsm *validationStateMachine) Run(ctx context.Context) (*ValidationTestResults, error) {
	vsm.timer = time.NewTimer(vsm.vt.ResourceTimeout)
	defer func() { vsm.timer.Stop() }()

	for {
		select {
		case <-ctx.Done():
			return vsm.exitContextCanceled(ctx)

		case <-vsm.timer.C:
			vsm.testResults.addSuggestions(vsm.lastSuggestions...)
			return vsm.testResults, fmt.Errorf("multus validation test timed out: %w", vsm.lastErr)

		default:
			// give each state the full resource timeout to run successfully
			if vsm.stateWasChanged {
				vsm.resetTimer()
				vsm.stateWasChanged = false
			}

			// run the state
			suggestions, err := vsm.state.Run(ctx, vsm)

			// if the context was canceled, the error message won't be as useful as one gathered from
			// the last context, so exit before updating the latest suggestions and error
			if ctx.Err() != nil {
				return vsm.exitContextCanceled(ctx)
			}

			// record the latest suggestions and error
			vsm.lastErr = err
			vsm.lastSuggestions = suggestions

			// exit the state machine, error or not
			if vsm.done {
				vsm.testResults.addSuggestions(vsm.lastSuggestions...)
				if vsm.lastErr != nil {
					return vsm.testResults, fmt.Errorf("multus validation test failed: %w", vsm.lastErr)
				}
				return vsm.testResults, nil
			}
			if err != nil {
				vsm.vt.Logger.Infof("continuing: %s", err)
			}

			time.Sleep(2 * time.Second)
		}
	}
}

func (vsm *validationStateMachine) resetTimer() {
	if !vsm.timer.Stop() {
		<-vsm.timer.C
	}
	vsm.timer.Reset(vsm.vt.ResourceTimeout)
}

func (vsm *validationStateMachine) exitContextCanceled(ctx context.Context) (*ValidationTestResults, error) {
	vsm.testResults.addSuggestions(vsm.lastSuggestions...)
	return vsm.testResults, fmt.Errorf("context canceled before multus validation test could complete: %s: %w", ctx.Err().Error(), vsm.lastErr)
}

```

### Core Architecture Module: `pkg/daemon/multus/util.go`
```
/*
Copyright 2023 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package multus

import (
	"fmt"
	"os"

	nadutils "github.com/k8snetworkplumbingwg/network-attachment-definition-client/pkg/utils"
	core "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/types"
)

// Logger defines the log types that this library will use for outputting status information to the
// user. Because this library may be called interactively by a user or programmatically by another
// application, we allow the calling application to make a very simple Logger type that will be
// compatible with this library.
type Logger interface {
	Infof(format string, args ...any)
	Debugf(format string, args ...any)
	Warningf(format string, args ...any)
}

type SimpleStderrLogger struct{}

func (*SimpleStderrLogger) Infof(format string, args ...any) {
	fmt.Fprintf(os.Stderr, " INFO: "+format+"\n", args...)
}

func (*SimpleStderrLogger) Debugf(format string, args ...any) {
	fmt.Fprintf(os.Stderr, "DEBUG: "+format+"\n", args...)
}

func (*SimpleStderrLogger) Warningf(format string, args ...any) {
	fmt.Fprintf(os.Stderr, " WARN: "+format+"\n", args...)
}

func getNetworksFromPod(
	pod *core.Pod,
	desiredPublicNet, desiredClusterNet *types.NamespacedName,
) (
	publicAddr, clusterAddr string, suggestions []string, err error,
) {
	nets, err := nadutils.GetNetworkStatus(pod)
	if err != nil {
		return "", "", unableToProvideAddressSuggestions,
			fmt.Errorf("pod has no network status yet: %w", err)
	}
	if len(nets) == 0 {
		return "", "", unableToProvideAddressSuggestions,
			fmt.Errorf("pod has no attached networks yet")
	}

	// if the pod has networks attached, parse all of them, and report any debugging suggestions
	// associated for each one
	publicAddr, clusterAddr = "", ""
	suggestions = []string{}
	for _, net := range nets {
		nsName, err := networkNamespacedName(net.Name, pod.Namespace)
		if err != nil {
			suggestions = append(suggestions,
				fmt.Sprintf("pod has an attached network with an un-parse-able network name [%s]; "+
					"not sure what to do; this is unlikely to resolve", net.Name),
			)
		}
		if len(net.IPs) == 0 {
			suggestions = append(suggestions,
				fmt.Sprintf("pod has an attached network [%s] with no IP; "+
					"could this be an IPAM issue?", net.Name))
		}

		ip := net.IPs[0] // any IP should work
		if desiredPublicNet != nil && nsName == *desiredPublicNet {
			// FOUND DESIRED PUBLIC ADDR
			publicAddr = ip
		}
		if desiredClusterNet != nil && nsName == *desiredClusterNet {
			// FOUND DESIRED CLUSTER ADDR
			clusterAddr = ip
		}
	}

	if desiredPublicNet != nil && publicAddr == "" {
		suggestions = append(suggestions, "pod does not have a public network attachment")
	}
	if desiredClusterNet != nil && clusterAddr == "" {
		suggestions = append(suggestions, "pod does not have a cluster network attachment")
	}

	// if there are any suggestions, something isn't right
	if len(suggestions) > 0 {
		suggestions = append(suggestions, unableToProvideAddressSuggestions...)
		return publicAddr, clusterAddr, suggestions, fmt.Errorf("did not find all desired networks")
	}

	// found what we were looking for
	return publicAddr, clusterAddr, []string{}, nil
}

func podIsRunning(pod core.Pod) bool {
	return pod.Status.Phase == core.PodRunning
}

func podIsReady(pod core.Pod) bool {
	for _, c := range pod.Status.Conditions {
		if c.Type == core.PodReady {
			return c.Status == core.ConditionTrue
		}
	}
	return false
}

func networkNamespacedName(netName, podNamespace string) (types.NamespacedName, error) {
	nsName := types.NamespacedName{}
	// what we really want is the result of parsePodNetworkObjectText(), a private method.
	// because the network name is in the same format as network annotations, we can
	// at least use ParseNetworkAnnotation() to parse the network name
	netSelections, err := nadutils.ParseNetworkAnnotation(netName, podNamespace)
	if err != nil {
		return nsName, fmt.Errorf("failed to parse network name %q into namespaced name: %w", netName, err)
	}

	if len(netSelections) != 1 {
		return nsName, fmt.Errorf("failed to parse network name %q into a single namespaced network name, instead: %v", netName, netSelections)
	}

	net := netSelections[0]
	nsName.Namespace = net.Namespace
	nsName.Name = net.Name
	return nsName, nil
}

```

### Core Architecture Module: `pkg/daemon/util/cmdreporter.go`
```
/*
Copyright 2019 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package util

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"io"
	"os"
	"os/exec"
	"syscall"

	"github.com/coreos/pkg/capnslog"
	"github.com/rook/rook/pkg/operator/k8sutil"
	rookexec "github.com/rook/rook/pkg/util/exec"
	v1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/client-go/kubernetes"
)

const (
	// CmdReporterAppName is the app name reported by cmd-reporter, notably on the ConfigMap's application label.
	CmdReporterAppName = "rook-cmd-reporter"

	// CmdReporterConfigMapStdoutKey defines the key in the ConfigMap where stdout is reported.
	CmdReporterConfigMapStdoutKey = "stdout"

	// CmdReporterConfigMapStderrKey defines the key in the ConfigMap where stderr is reported.
	CmdReporterConfigMapStderrKey = "stderr"

	// CmdReporterConfigMapRetcodeKey defines the key in the ConfigMap where the return code is reported.
	CmdReporterConfigMapRetcodeKey = "retcode"
)

var logger = capnslog.NewPackageLogger("github.com/rook/rook", "job-reporter-cmd")

// CmdReporter is a process intended to be run in simple Kubernetes jobs. The CmdReporter runs a
// command in a job and stores the results in a ConfigMap which can be read by the operator.
type CmdReporter struct {
	clientset     kubernetes.Interface
	cmd           []string
	args          []string
	configMapName string
	namespace     string
	context       context.Context
}

// NewCmdReporter creates a new CmdReporter and returns an error if cmd, configMapName, or Namespace aren't specified.
func NewCmdReporter(context context.Context, clientset kubernetes.Interface, cmd, args []string, configMapName, namespace string) (*CmdReporter, error) {
	if clientset == nil {
		return nil, fmt.Errorf("kubernetes client interface was not specified")
	}
	if len(cmd) == 0 || cmd[0] == "" {
		return nil, fmt.Errorf("cmd was not specified")
	}
	if configMapName == "" {
		return nil, fmt.Errorf("the config map name was not specified")
	}
	if namespace == "" {
		return nil, fmt.Errorf("the namespace must be specified")
	}
	return &CmdReporter{
		clientset:     clientset,
		cmd:           cmd,
		args:          args,
		configMapName: configMapName,
		namespace:     namespace,
		context:       context,
	}, nil
}

// Create a simple representation struct for a command and its args so that Go's native JSON
// (un)marshalling can be used to convert a Kubernetes representation of command+args into a string
// representation automatically without the user having to fiddle with specifying their command+args
// in string form manually.
type commandRepresentation struct {
	Cmd  []string `json:"cmd"`
	Args []string `json:"args"`
}

// CommandToCmdReporterFlagArgument converts a command and arguments in typical Kubernetes container format
// into a string representation of the command+args that is compatible with the job reporter's
// command line flag "--command".
// This only returns the argument to "--command" and not the "--command" text itself.
func CommandToCmdReporterFlagArgument(cmd []string, args []string) (string, error) {
	r := &commandRepresentation{Cmd: cmd, Args: args}
	b, err := json.Marshal(r)
	if err != nil {
		return "", fmt.Errorf("failed to marshal command+args into an argument string. %+v", err)
	}
	return string(b), nil
}

// CmdReporterFlagArgumentToCommand converts a string representation of a command compatible with the job
// reporter's command line flag "--command" into a command and arguments in typical Kubernetes
// container format, i.e., a list of command strings and a list of arguments.
// This function processes the argument to "--command" but not the "--command" text itself.
func CmdReporterFlagArgumentToCommand(flagArg string) (cmd []string, args []string, err error) {
	b := []byte(flagArg)
	r := &commandRepresentation{}
	if err := json.Unmarshal(b, r); err != nil {
		return []string{}, []string{}, fmt.Errorf("failed to unmarshal command from argument. %+v", err)
	}
	return r.Cmd, r.Args, nil
}

// Run a given command to completion, and store the Stdout, Stderr, and return code
// results of the command in a ConfigMap. If the ConfigMap already exists, the
// Stdout, Stderr, and return code data which may be present in the ConfigMap
// will be overwritten.
//
// If cmd-reporter succeeds in running the command to completion, no error is
// reported, even if the command's return code is nonzero (failure). Run will
// return an error if the command could not be run for any reason or if there was
// an error storing the command results into the ConfigMap. An application label
// is applied to the ConfigMap, and if the label already exists and has a
// different application's name, this returns an error, as this may indicate
// that it is not safe for cmd-reporter to edit the ConfigMap.
func (r *CmdReporter) Run() error {
	stdout, stderr, retcode, err := r.runCommand()
	if err != nil {
		return fmt.Errorf("system failed to run command. %+v", err)
	}

	if err := r.saveToConfigMap(stdout, stderr, retcode); err != nil {
		return fmt.Errorf("failed to save command output to ConfigMap. %+v", err)
	}

	return nil
}

var execCommand = exec.Command

func (r *CmdReporter) runCommand() (stdout, stderr string, retcode int, err error) {
	retcode = -1 // default retcode to -1

	baseCmd := r.cmd[0]
	fullArgs := append(r.cmd[1:], r.args...)

	var capturedStdout bytes.Buffer
	var capturedStderr bytes.Buffer

	// Capture stdout and stderr, and also send both to the container stdout/stderr, similar to the
	// 'tee' command
	stdoutTee := io.MultiWriter(&capturedStdout, os.Stdout)
	stderrTee := io.MultiWriter(&capturedStderr, os.Stdout)

	c := execCommand(baseCmd, fullArgs...)
	c.Stdout = stdoutTee
	c.Stderr = stderrTee

	cmdStr := rookexec.FormatCommand(c.Path, c.Args[1:]...)
	logger.Infof("running command: %s", cmdStr)

	if err := c.Run(); err != nil {
		if exitError, ok := err.(*exec.ExitError); ok {
			// c.ProcessState.ExitCode is available with Go 1.12 and could replace if block below
			if stat, ok := exitError.Sys().(syscall.WaitStatus); ok {
				retcode = stat.ExitStatus()
			}
			// it's possible the above failed to parse the return code, so report the whole error
			logger.Warningf("command finished unsuccessfully but return code could not be parsed. %+v", err)
		} else {
			return "", "", -1, fmt.Errorf("failed to run command [%s]. %+v", cmdStr, err)
		}
	} else {
		retcode = 0
	}

	return capturedStdout.String(), capturedStderr.String(), retcode, nil
}

func (r *CmdReporter) saveToConfigMap(stdout, stderr string, retcode int) error {
	retcodeStr := fmt.Sprintf("%d", retcode)

	k8s := r.clientset
	cm, err := k8s.CoreV1().ConfigMaps(r.namespace).Get(r.context, r.configMapName, metav1.GetOptions{})
	if err != nil {
		if !errors.IsNotFound(err) {
			return fmt.Errorf("failed to determine if ConfigMap %s is preexisting. %+v", r.configMapName, err)
		}

		// the given config map doesn't exist yet, create it now
		cm = &v1.ConfigMap{
			ObjectMeta: metav1.ObjectMeta{
				Name:      r.configMapName,
				Namespace: r.namespace,
				Labels: map[string]string{
					k8sutil.AppAttr: CmdReporterAppName,
				},
			},
			Data: map[string]string{
				CmdReporterConfigMapStdoutKey:  stdout,
				CmdReporterConfigMapStderrKey:  stderr,
				CmdReporterConfigMapRetcodeKey: retcodeStr,
			},
		}

		if _, err := k8s.CoreV1().ConfigMaps(r.namespace).Create(r.context, cm, metav1.CreateOptions{}); err != nil {
			return fmt.Errorf("failed to create ConfigMap %s. %+v", r.configMapName, err)
		}
		return nil
	}

	// if the operator has created the configmap with a different app name, we assume that we aren't
	// allowed to modify the ConfigMap
	if app, ok := cm.Labels[k8sutil.AppAttr]; !ok || (ok && app == "") {
		// label is unset or set to empty string
		cm.Labels[k8sutil.AppAttr] = CmdReporterAppName
	} else if ok && app != "" && app != CmdReporterAppName {
		// label is set and not equal to the cmd-reporter app name
		return fmt.Errorf("configMap [%s] already has label [%s] that differs from cmd-reporter's "+
			"label [%s]; this may indicate that it is not safe for cmd-reporter to modify the ConfigMap",
			r.configMapName, fmt.Sprintf("%s=%s", k8sutil.AppAttr, app), fmt.Sprintf("%s=%s", k8sutil.AppAttr, CmdReporterAppName))
	}

	for _, k := range []string{CmdReporterConfigMapStdoutKey, CmdReporterConfigMapStderrKey, CmdReporterConfigMapRetcodeKey} {
		if v, ok := cm.Data[k]; ok {
			logger.Warningf("ConfigMap [%s] data key [%s] is already set to [%s] and will be overwritten.", r.configMapName, k, v)
		}
	}

	// given configmap already exists, update it
	cm.Data[CmdReporterConfigMapStdoutKey] = stdout
	cm.Data[CmdReporterConfigMapStderrKey] = stderr
	cm.Data[CmdReporterConfigMapRetcodeKey] = retcodeStr

	if _, err := k8s.CoreV1().ConfigMaps(r.namespace).Update(r.context, cm, metav1.UpdateOptions{}); err != nil {
		return fmt.Errorf("failed to update ConfigMap %s. %+v", r.configMapName, err)
	}

	return nil
}

```

### Core Architecture Module: `pkg/operator/ceph/cluster/mon/util.go`
```
/*
Copyright 2017 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package mon

import (
	"slices"
	"strings"

	"github.com/rook/rook/pkg/daemon/ceph/client"
	"github.com/rook/rook/pkg/operator/k8sutil"
	v1 "k8s.io/api/core/v1"
	"k8s.io/apimachinery/pkg/util/intstr"
)

func monInQuorum(monitor client.MonMapEntry, quorum []int) bool {
	return slices.Contains(quorum, monitor.Rank)
}

func getMonByID(monID string, monMap client.MonStatusResponse) (info client.MonMapEntry, inQuorum bool) {
	for _, mon := range monMap.MonMap.Mons {
		if mon.Name != monID {
			continue
		}
		monRank := mon.Rank
		return mon, slices.Contains(monMap.Quorum, monRank)
	}
	return client.MonMapEntry{}, false
}

// convert the mon name to the numeric mon ID
func fullNameToIndex(name string) (int, error) {
	// remove the "rook-ceph-mon" prefix
	name = strings.TrimPrefix(name, AppName)
	// remove the "-" prefix
	name = strings.TrimPrefix(name, "-")
	return k8sutil.NameToIndex(name)
}

// addServicePort adds a port to a service
func addServicePort(service *v1.Service, name string, port int32) {
	if port == 0 {
		return
	}
	service.Spec.Ports = append(service.Spec.Ports, v1.ServicePort{
		Name:       name,
		Port:       port,
		TargetPort: intstr.FromInt(int(port)),
		Protocol:   v1.ProtocolTCP,
	})
}

```

### Core Architecture Module: `pkg/operator/ceph/cluster/utils.go`
```
/*
Copyright 2020 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

// Package cluster to manage a Ceph cluster.
package cluster

import (
	"context"
	"strings"

	"github.com/pkg/errors"
	"github.com/rook/rook/pkg/clusterd"
	"github.com/rook/rook/pkg/operator/k8sutil"
	"github.com/rook/rook/pkg/util/log"
	v1 "k8s.io/api/core/v1"
	kerrors "k8s.io/apimachinery/pkg/api/errors"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
)

// populateConfigOverrideConfigMap creates the "rook-config-override" config map
// Its content allows modifying Ceph configuration flags
func populateConfigOverrideConfigMap(clusterdContext *clusterd.Context, namespace string, ownerInfo *k8sutil.OwnerInfo, clusterMetadata metav1.ObjectMeta) error {
	ctx := context.TODO()

	existingCM, err := clusterdContext.Clientset.CoreV1().ConfigMaps(namespace).Get(ctx, k8sutil.ConfigOverrideName, metav1.GetOptions{})
	if err != nil {
		if !kerrors.IsNotFound(err) {
			log.NamespacedWarning(namespace, logger, "failed to get cm %q to check labels and annotations", k8sutil.ConfigOverrideName)
			return nil
		}

		labels := map[string]string{}
		annotations := map[string]string{}
		initRequiredMetadata(clusterMetadata, labels, annotations)

		// Create the configmap since it doesn't exist yet
		placeholderConfig := map[string]string{
			k8sutil.ConfigOverrideVal: "",
		}
		cm := &v1.ConfigMap{
			ObjectMeta: metav1.ObjectMeta{
				Name:        k8sutil.ConfigOverrideName,
				Namespace:   namespace,
				Labels:      labels,
				Annotations: annotations,
			},
			Data: placeholderConfig,
		}

		err := ownerInfo.SetControllerReference(cm)
		if err != nil {
			return errors.Wrapf(err, "failed to set owner reference to override configmap %q", cm.Name)
		}
		_, err = clusterdContext.Clientset.CoreV1().ConfigMaps(namespace).Create(ctx, cm, metav1.CreateOptions{})
		if err != nil {
			return errors.Wrapf(err, "failed to create override configmap %s", namespace)
		}
		log.NamespacedInfo(namespace, logger, "created placeholder configmap for ceph overrides %q", cm.Name)
		return nil
	}

	// Ensure the annotations and labels are initialized
	if existingCM.Annotations == nil {
		existingCM.Annotations = map[string]string{}
	}
	if existingCM.Labels == nil {
		existingCM.Labels = map[string]string{}
	}

	// Add recommended labels and annotations to the existing configmap if it doesn't have any yet
	updateRequired := initRequiredMetadata(clusterMetadata, existingCM.Labels, existingCM.Annotations)
	if updateRequired {
		_, err = clusterdContext.Clientset.CoreV1().ConfigMaps(namespace).Update(ctx, existingCM, metav1.UpdateOptions{})
		if err != nil {
			log.NamespacedWarning(namespace, logger, "failed to add recommended labels and annotations to configmap %q. %v", existingCM.Name, err)
		} else {
			log.NamespacedInfo(namespace, logger, "added expected labels and annotations to configmap %q", existingCM.Name)
		}
	}
	// Ensure the config string has a trailing newline.
	if existingCM.Data != nil {
		if configVal, ok := existingCM.Data[k8sutil.ConfigOverrideVal]; ok && configVal != "" {
			if !strings.HasSuffix(configVal, "\n") {
				return errors.Errorf("invalid configmap %q: config data must end with a trailing newline", k8sutil.ConfigOverrideName)
			}
		}
	}
	return nil
}

func initRequiredMetadata(metadata metav1.ObjectMeta, labels, annotations map[string]string) bool {
	// Add the helm labels and annotations in case the user wants to install the cluster helm chart to start managing it
	releaseNameAttr := "meta.helm.sh/release-name"
	chartName, ok := metadata.Annotations[releaseNameAttr]
	if !ok {
		log.NamespacedDebug(metadata.Namespace, logger, "cluster helm chart is not configured, not adding helm annotations to configmap")
		return false
	}
	if _, ok := annotations[releaseNameAttr]; ok {
		log.NamespacedDebug(metadata.Namespace, logger, "cluster helm chart helm annotations already added to configmap")
		return false
	}

	log.NamespacedInfo(metadata.Namespace, logger, "adding helm chart name %q annotation to configmap", chartName)
	labels["app.kubernetes.io/managed-by"] = "Helm"
	annotations[releaseNameAttr] = chartName
	annotations["meta.helm.sh/release-namespace"] = metadata.Namespace
	return true
}

```

### Core Architecture Module: `pkg/operator/ceph/controller/controller_utils.go`
```
/*
Copyright 2020 The Rook Authors. All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

	http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package controller

import (
	"context"
	"fmt"
	"reflect"
	"runtime/debug"
	"slices"
	"strconv"
	"strings"
	"time"

	cephv1 "github.com/rook/rook/pkg/apis/ceph.rook.io/v1"
	"github.com/rook/rook/pkg/operator/k8sutil"
	"github.com/rook/rook/pkg/util/exec"
	"github.com/rook/rook/pkg/util/log"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/types"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/reconcile"
)

// OperatorConfig represents the configuration of the operator
type OperatorConfig struct {
	OperatorNamespace string
	Image             string
	ServiceAccount    string
	NamespaceToWatch  string
}

// ClusterHealth is passed to the various monitoring go routines to stop them when the context is cancelled
type ClusterHealth struct {
	InternalCtx    context.Context
	InternalCancel context.CancelFunc
}

const (
	// OperatorSettingConfigMapName refers to ConfigMap that configures rook ceph operator
	OperatorSettingConfigMapName   string = "rook-ceph-operator-config"
	enforceHostNetworkSettingName  string = "ROOK_ENFORCE_HOST_NETWORK"
	enforceHostNetworkDefaultValue string = "false"

	obcAllowAdditionalConfigFieldsSettingName  string = "ROOK_OBC_ALLOW_ADDITIONAL_CONFIG_FIELDS"
	obcAllowAdditionalConfigFieldsDefaultValue string = "maxObjects,maxSize"

	revisionHistoryLimitSettingName string = "ROOK_REVISION_HISTORY_LIMIT"

	// csiOperatorResourcesSettingName controls whether Rook creates the CephConnection and
	// ClientProfile CRs consumed by the ceph-csi-operator. Clusters that use no CSI driver,
	// such as object store only clusters, can disable this and skip installing the
	// ceph-csi-operator and its CRDs entirely.
	csiOperatorResourcesSettingName  string = "ROOK_CREATE_CSI_OPERATOR_RESOURCES"
	csiOperatorResourcesDefaultValue string = "true"

	// UninitializedCephConfigError refers to the error message printed by the Ceph CLI when there is no ceph configuration file
	// This typically is raised when the operator has not finished initializing
	UninitializedCephConfigError = "error calling conf_read_file"

	// OperatorNotInitializedMessage is the message we print when the Operator is not ready to reconcile, typically the ceph.conf has not been generated yet
	OperatorNotInitializedMessage = "skipping reconcile since operator is still initializing"

	// RaiseNofileLimitAnnotationKey is annotation key to raise the nofile soft limit to the hard limit on startup.
	// This is an experimental feature. This API may be changed or removed without notice.
	RaiseNofileLimitAnnotationKey = "ceph.rook.io/raise-nofile-limit"

	// RaiseNofileLimitScript is the bash script that raises the nofile soft limit to the hard limit.
	// Uses && to fail fast if ulimit commands fail.
	// The trailing space is required to separate it from the daemon command that follows.
	RaiseNofileLimitScript = `pod_hard_limit="$(ulimit -Hn)" && ulimit -n "$pod_hard_limit" && `
)

var (
	// ImmediateRetryResult is returned for an immediate retry of the reconciliation loop with the same request object.
	ImmediateRetryResult = reconcile.Result{Requeue: true}

	// WaitForRequeueIfCephClusterNotReady waits for the CephCluster to be ready
	WaitForRequeueIfCephClusterNotReady = reconcile.Result{Requeue: true, RequeueAfter: 10 * time.Second}

	// WaitForRequeueIfCephClusterIsUpgrading waits until the upgrade is complete
	WaitForRequeueIfCephClusterIsUpgrading = reconcile.Result{Requeue: true, RequeueAfter: time.Minute}

	// WaitForRequeueIfFinalizerBlocked waits for resources to be cleaned up before the finalizer can be removed
	WaitForRequeueIfFinalizerBlocked = reconcile.Result{Requeue: true, RequeueAfter: 10 * time.Second}

	// WaitForRequeueIfOperatorNotInitialized waits for the operator to finish initializing
	WaitForRequeueIfOperatorNotInitialized = reconcile.Result{Requeue: true, RequeueAfter: 10 * time.Second}

	// OperatorCephBaseImageVersion is the ceph version in the operator image
	OperatorCephBaseImageVersion string

	// loopDevicesAllowed indicates whether loop devices are allowed to be used
	loopDevicesAllowed          = false
	revisionHistoryLimit *int32 = nil

	// allowed OBC additional config fields
	obcAllowAdditionalConfigFields = strings.Split(obcAllowAdditionalConfigFieldsDefaultValue, ",")
)

func DiscoveryDaemonEnabled() bool {
	return k8sutil.GetOperatorSetting("ROOK_ENABLE_DISCOVERY_DAEMON", "false") == "true"
}

// CSIOperatorResourcesEnabled returns true if Rook should create and update the CephConnection
// and ClientProfile CRs consumed by the ceph-csi-operator. Clusters that use no CSI driver can
// disable this so the ceph-csi-operator and its CRDs are not required.
func CSIOperatorResourcesEnabled() bool {
	return k8sutil.GetOperatorSetting(csiOperatorResourcesSettingName, csiOperatorResourcesDefaultValue) == "true"
}

// SetCephCommandsTimeout sets the timeout value of Ceph commands which are executed from Rook
func SetCephCommandsTimeout() {
	strTimeoutSeconds := k8sutil.GetOperatorSetting("ROOK_CEPH_COMMANDS_TIMEOUT_SECONDS", "15")
	timeoutSeconds, err := strconv.Atoi(strTimeoutSeconds)
	if err != nil || timeoutSeconds < 1 {
		logger.Warningf("ROOK_CEPH_COMMANDS_TIMEOUT is %q but it should be >= 1, set the default value 15", strTimeoutSeconds)
		timeoutSeconds = 15
	}
	exec.CephCommandsTimeout = time.Duration(timeoutSeconds) * time.Second
}

func SetAllowLoopDevices() {
	strLoopDevicesAllowed := k8sutil.GetOperatorSetting("ROOK_CEPH_ALLOW_LOOP_DEVICES", "false")
	var err error
	loopDevicesAllowed, err = strconv.ParseBool(strLoopDevicesAllowed)
	if err != nil {
		logger.Warningf("ROOK_CEPH_ALLOW_LOOP_DEVICES is set to an invalid value %v, set the default value false", strLoopDevicesAllowed)
		loopDevicesAllowed = false
	}
}

func LoopDevicesAllowed() bool {
	return loopDevicesAllowed
}

func SetEnforceHostNetwork() {
	strval := k8sutil.GetOperatorSetting(enforceHostNetworkSettingName, enforceHostNetworkDefaultValue)
	val, err := strconv.ParseBool(strval)
	if err != nil {
		logger.Warningf("failed to parse value %q for %q. assuming false value", strval, enforceHostNetworkSettingName)
		cephv1.SetEnforceHostNetwork(false)
		return
	}
	cephv1.SetEnforceHostNetwork(val)
}

func EnforceHostNetwork() bool {
	return cephv1.EnforceHostNetwork()
}

func SetRevisionHistoryLimit() {
	strval := k8sutil.GetOperatorSetting(revisionHistoryLimitSettingName, "")
	var limit int32
	if strval == "" {
		logger.Debugf("not parsing empty string to int for %q. assuming default value.", revisionHistoryLimitSettingName)
		revisionHistoryLimit = nil
		return
	}
	numval, err := strconv.ParseInt(strval, 10, 32)
	if err != nil {
		logger.Warningf("failed to parse value %q for %q. assuming default value. %v", strval, revisionHistoryLimitSettingName, err)
		revisionHistoryLimit = nil
		return
	}
	limit = int32(numval)
	revisionHistoryLimit = &limit
}

func RevisionHistoryLimit() *int32 {
	return revisionHistoryLimit
}

func SetObcAllowAdditionalConfigFields() {
	strval := k8sutil.GetOperatorSetting(obcAllowAdditionalConfigFieldsSettingName, obcAllowAdditionalConfigFieldsDefaultValue)
	obcAllowAdditionalConfigFields = strings.Split(strval, ",")
}

func ObcAdditionalConfigKeyIsAllowed(configField string) bool {
	return slices.Contains(obcAllowAdditionalConfigFields, configField)
}

// CanIgnoreHealthErrStatusInReconcile determines whether a status of HEALTH_ERR in the CephCluster can be ignored safely.
func CanIgnoreHealthErrStatusInReconcile(cephCluster cephv1.CephCluster, controllerName string) bool {
	// Get a list of all the keys causing the HEALTH_ERR status.
	healthErrKeys := make([]string, 0)
	for key, health := range cephCluster.Status.CephStatus.Details {
		if health.Severity == "HEALTH_ERR" {
			healthErrKeys = append(healthErrKeys, key)
		}
	}

	// If there are no errors, the caller actually expects false to be returned so the absence
	// of an error doesn't cause the health status to be ignored. In production, if there are no
	// errors, we would anyway expect the health status to be ok or warning. False in this case
	// will cover if the health status is blank.
	if len(healthErrKeys) == 0 {
		return false
	}

	allowedErrStatus := map[string]struct{}{
		"MDS_ALL_DOWN":                            {},
		"MGR_MODULE_ERROR":                        {},
		"AUTH_INSECURE_SERVICE_KEY_TYPE":          {}, // rook can reconcile cephx keys to clear this
		"AUTH_INSECURE_ROTATING_SERVICE_KEY_TYPE": {}, // rook can reconcile cephx keys to clear this
		"AUTH_INSECURE_SERVICE_TICKETS":           {}, // rook can reconcile cephx keys to clear this
	}
	allCanBeIgnored := true
	for _, healthErrKey := range healthErrKeys {
		if _, ok := allowedErrStatus[healthErrKey]; !ok {
			allCanBeIgnored = false
			break
		}
	}
	if allCanBeIgnored {
		logger.Debugf("%q: ignoring ceph error status (full status is %+v)", controllerName, cephCluster.Status.CephStatus)
		return true
	}
	return false
}

// IsReadyToReconcile determines if a controller is ready to reconcile or not
func IsReadyToReconcile(ctx context.Context, c client.Client, namespacedName types.NamespacedName, controllerName string) (cephv1.CephCluster, bool, bool, reconcile.Result) {
	cephClusterExists := false

	// Running ceph commands won't work and the controller will keep re-queuing so I believe it's fine not to check
	// Make sure a CephCluster exists before doing anything
	var
```

### Core Architecture Module: `pkg/operator/ceph/object/bucket/util.go`
```
/*
Copyright 2018 The Kubernetes Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
*/

package bucket

import (
	"fmt"

	"github.com/coreos/pkg/capnslog"
	bktv1alpha1 "github.com/kube-object-storage/lib-bucket-provisioner/pkg/apis/objectbucket.io/v1alpha1"
	"github.com/kube-object-storage/lib-bucket-provisioner/pkg/provisioner"
	"github.com/pkg/errors"
	cephv1 "github.com/rook/rook/pkg/apis/ceph.rook.io/v1"
	opcontroller "github.com/rook/rook/pkg/operator/ceph/controller"
	cephObject "github.com/rook/rook/pkg/operator/ceph/object"
	"github.com/rook/rook/pkg/util/log"
	storagev1 "k8s.io/api/storage/v1"
	kerrors "k8s.io/apimachinery/pkg/api/errors"
	"k8s.io/apimachinery/pkg/api/resource"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/types"
	"k8s.io/client-go/rest"
)

var logger = capnslog.NewPackageLogger("github.com/rook/rook", "op-bucket-prov")

const (
	CephUser             = "cephUser"
	ObjectStoreName      = "objectStoreName"
	ObjectStoreNamespace = "objectStoreNamespace"
	objectStoreEndpoint  = "endpoint"
)

func NewBucketController(cfg *rest.Config, p *Provisioner) (*provisioner.Provisioner, error) {
	const allNamespaces = ""
	provName, err := cephObject.GetObjectBucketProvisioner(p.clusterInfo.Namespace)
	if err != nil {
		return nil, errors.Wrap(err, "failed to get provisioner name")
	}

	logger.Infof("ceph bucket provisioner launched watching for provisioner %q", provName)
	return provisioner.NewProvisioner(cfg, provName, p, allNamespaces)
}

func getObjectStoreName(sc *storagev1.StorageClass) string {
	return sc.Parameters[ObjectStoreName]
}

func getObjectStoreEndpoint(sc *storagev1.StorageClass) string {
	return sc.Parameters[objectStoreEndpoint]
}

func getBucketName(ob *bktv1alpha1.ObjectBucket) string {
	return ob.Spec.Endpoint.BucketName
}

func isStaticBucket(sc *storagev1.StorageClass) (string, bool) {
	const key = "bucketName"
	val, ok := sc.Parameters[key]
	return val, ok
}

func getCephUser(ob *bktv1alpha1.ObjectBucket) string {
	return ob.Spec.AdditionalState[CephUser]
}

func (p *Provisioner) getObjectStore() (*cephv1.CephObjectStore, error) {
	ctx := p.clusterInfo.Context
	// Verify the object store API object actually exists
	store, err := p.context.RookClientset.CephV1().CephObjectStores(p.clusterInfo.Namespace).Get(ctx, p.objectStoreName, metav1.GetOptions{})
	if err != nil {
		if kerrors.IsNotFound(err) {
			return nil, errors.Wrap(err, "cephObjectStore not found")
		}
		return nil, errors.Wrapf(err, "failed to get ceph object store %q", p.objectStoreName)
	}
	return store, err
}

func additionalConfigSpecFromMap(config map[string]string) (*additionalConfigSpec, error) {
	var err error
	spec := additionalConfigSpec{}

	if _, ok := config["maxObjects"]; ok {
		if !opcontroller.ObcAdditionalConfigKeyIsAllowed("maxObjects") {
			return nil, errors.Errorf("OBC config %q is not allowed", "maxObjects")
		}
		spec.maxObjects, err = quanityToInt64(config["maxObjects"])
		if err != nil {
			return nil, errors.Wrapf(err, "failed to parse maxObjects quota")
		}
	}

	if _, ok := config["maxSize"]; ok {
		if !opcontroller.ObcAdditionalConfigKeyIsAllowed("maxSize") {
			return nil, errors.Errorf("OBC config %q is not allowed", "maxSize")
		}
		spec.maxSize, err = quanityToInt64(config["maxSize"])
		if err != nil {
			return nil, errors.Wrapf(err, "failed to parse maxSize quota")
		}
	}

	if _, ok := config["bucketMaxObjects"]; ok {
		if !opcontroller.ObcAdditionalConfigKeyIsAllowed("bucketMaxObjects") {
			return nil, errors.Errorf("OBC config %q is not allowed", "bucketMaxObjects")
		}
		spec.bucketMaxObjects, err = quanityToInt64(config["bucketMaxObjects"])
		if err != nil {
			return nil, errors.Wrapf(err, "failed to parse bucketMaxObjects quota")
		}
	}

	if _, ok := config["bucketMaxSize"]; ok {
		if !opcontroller.ObcAdditionalConfigKeyIsAllowed("bucketMaxSize") {
			return nil, errors.Errorf("OBC config %q is not allowed", "bucketMaxSize")
		}
		spec.bucketMaxSize, err = quanityToInt64(config["bucketMaxSize"])
		if err != nil {
			return nil, errors.Wrapf(err, "failed to parse bucketMaxSize quota")
		}
	}

	if _, ok := config["bucketPolicy"]; ok {
		if !opcontroller.ObcAdditionalConfigKeyIsAllowed("bucketPolicy") {
			return nil, errors.Errorf("OBC config %q is not allowed", "bucketPolicy")
		}
		policy := config["bucketPolicy"]
		spec.bucketPolicy = &policy
	}

	if _, ok := config["bucketLifecycle"]; ok {
		if !opcontroller.ObcAdditionalConfigKeyIsAllowed("bucketLifecycle") {
			return nil, errors.Errorf("OBC config %q is not allowed", "bucketLifecycle")
		}
		lifecycle := config["bucketLifecycle"]
		spec.bucketLifecycle = &lifecycle
	}

	if _, ok := config["bucketOwner"]; ok {
		if !opcontroller.ObcAdditionalConfigKeyIsAllowed("bucketOwner") {
			return nil, errors.Errorf("OBC config %q is not allowed", "bucketOwner")
		}
		bucketOwner := config["bucketOwner"]
		spec.bucketOwner = &bucketOwner
	}

	return &spec, nil
}

func GetObjectStoreNameFromBucket(ob *bktv1alpha1.ObjectBucket) (types.NamespacedName, error) {
	// Rook v1.11 OBCs have additional state labels that tell the object store namespace and name.
	// This is critical for CephObjectStores in external mode that connect to RGW endpoints directly
	// which don't have a deterministic domain structure.
	nsName, err := getNSNameFromAdditionalState(ob.Spec.AdditionalState)
	if err == nil {
		return nsName, nil
	}

	// TODO: remove after Rook v1.12
	// Older OBCs don't have the additional state labels, but they will always be configured to use
	// the legacy CephObjectStore Service which has a deterministic domain structure.
	log.NamedDebug(nsName, logger, "falling back to legacy method for determining OBC \"%s/%s\"'s CephObjectStore from endpoint %q",
		ob.Namespace, ob.Name, ob.Spec.Connection.Endpoint.BucketHost)
	nsName, err = cephObject.ParseDomainName(ob.Spec.Connection.Endpoint.BucketHost)
	if err != nil {
		return types.NamespacedName{}, errors.Wrapf(err, "malformed BucketHost %q", ob.Spec.Endpoint.BucketHost)
	}

	return nsName, nil
}

func getNSNameFromAdditionalState(state map[string]string) (types.NamespacedName, error) {
	name, ok := state[ObjectStoreName]
	if !ok {
		return types.NamespacedName{}, fmt.Errorf("failed to get %q from OB additional state: %v", ObjectStoreName, state)
	}
	namespace, ok := state[ObjectStoreNamespace]
	if !ok {
		return types.NamespacedName{}, fmt.Errorf("failed to get %q from OB additional state: %v", ObjectStoreNamespace, state)
	}
	return types.NamespacedName{Name: name, Namespace: namespace}, nil
}

func quanityToInt64(qty string) (*int64, error) {
	n, err := resource.ParseQuantity(qty)
	if err != nil {
		return nil, errors.Wrapf(err, "failed to parse %q as a quantity", qty)
	}

	value := n.Value()

	return &value, nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #18805** (2026-11-24): **NixOS documentation references missing CSI Helm values in Rook v1.20.7**
  *Symptoms*: **Is this a bug report or feature request?**  - Bug Report  **Deviation from expected behavior:**  The [[NixOS prerequisites documentation](https://rook.io/docs/rook/v1.20/Getting-Started/Prerequisites/prerequisites/#nixos)](https://rook.io/docs/rook/v1.20/Getting-Started/Prerequisites/prerequisites/#nixos) instructs users to uncomment and configure the following values in the Rook Helm chart's `values.yaml`:  - `csiRBDPluginVolume` - `csiRBDPluginVolumeMount` - `csiCephFSPluginVolume` - `csiCephFSPluginVolumeMount`  However, none of these values exist in the v1.20.7 Helm chart's [`[values.yaml](https://github.com/rook/rook/blob/v1.20.7/deploy/charts/rook-ceph/values.yaml)`](https://github.com/rook/rook/blob/v1.20.7/deploy/charts/rook-ceph/values.yaml).  **Expected behavior:**  The documentation should reference values that are actually available in the Helm chart or explain the correct configuration for Rook v1.20.7.  **How to reproduce it:**  Compare the NixOS documentation with the `values.yaml` of the v1.20.7 Helm chart.  **Environment:**  - OS: NixOS - Kernel: 6.18.55 - Rook version: v1.20.7 - Ceph version: v20.2.4 (Tentacle) - Kubernetes: K3s

- **Issue #18743** (2026-11-09): **Race can lead to blocked update/upgrade when a Ceph version introduces new health error**
  *Symptoms*: <!-- **Are you in the right place?** 1. For issues or feature requests, please create an issue in this repository. 2. For general technical and non-technical questions, we are happy to help you on our [Rook.io Slack](https://slack.rook.io/). 3. Did you already search the existing open issues for anything similar? -->  **Is this a bug report or feature request?** * Bug Report  **Deviation from expected behavior:**  When Rook restarts after (some) mons are updated but before mon `postMonStartupActions()` complete, Rook can get stuck unable to reconcile the Ceph cluster due to health errors that Rook is otherwise intended to ignore.  **Expected behavior:**  Rook should always ignore the health errors defined [here](https://github.com/rook/rook/blob/a53a960adc15ec4c167c6ef9714e0b4ca009aff1/pkg/operator/ceph/controller/controller_utils.go#L214-L222) for any check that gates reconciliation.  Today, this is not the case for the pre-reconciliation Ceph version check [here](https://github.com/rook/rook/blob/8e7650583263e735b75cbbfd4b52b91bc9b74113/pkg/operator/ceph/cluster/version.go#L194-L210).  The pre-reconciliation check uses a simplified check that prohibits reconciliation from beginning on any HEALTH_ERR, even those intended to be ignored by code above.  **How to reproduce it (minimal and precise):**  Repro is as follows: - Install a Rook cluster with 3 mons using Ceph v19.2.0.   - Required: `skipUpgradeChecks: false` - Update the cluster to Ceph v19.2.6. - Force delete the rook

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

### Incident Patch 1: `e6263817` (2026-12-04)
**Commit Message**: Merge pull request #18131 from jhoblitt/document-inert-fields

docs: mark inert CR fields as not implemented

**File**: `Documentation/CRDs/Object-Storage/ceph-object-store-crd.md` (modified, +0/-2)
```diff
@@ -123,7 +123,6 @@ spec:
         - member
         - service
       implicitTenants: "swift"
-      revocationInterval: 1200
       serviceUserSecretName: usersecret
       tokenCacheSize: 1000
       url: https://keystone.example-namespace.svc/
@@ -140,7 +139,6 @@ The following options can be configured in the `keystone`-section:
 
 * `acceptedRoles`: The OpenStack Keystone [roles](https://docs.openstack.org/keystone/latest/admin/cli-manage-projects-users-and-roles.html#roles-and-role-assignments) accepted by RGW when authenticating against Keystone.
 * `implicitTenants`: Indicates whether to use implicit tenants. This can be `true`, `false`, `swift` and `s3`. For more details see the Ceph RadosGW documentation on [multitenancy](https://docs.ceph.com/en/latest/radosgw/multitenancy/).
-* `revocationInterval`: The number of seconds between token revocation checks.
 * `serviceUserSecretName`: the name of the user secret containing the credentials for the admin user to use by rgw when communicating with Keystone. See [Object Store with Keystone and Swift](../../Storage-Configuration/Object-Storage-RGW/ceph-object-swift.md) for more details on what the secret must contain.
 * `tokenCacheSize`: specifies the maximum number of entries in each Keystone token cache.
 * `url`: The url of the Keystone API endpoint to use.
```

**File**: `Documentation/CRDs/specification.md` (modified, +9/-9)
```diff
@@ -7394,7 +7394,7 @@ time.Duration
 </td>
 <td>
 <em>(Optional)</em>
-<p>DEPRECATED: PGHealthCheckTimeout is no longer implemented</p>
+<p>NOT IMPLEMENTED: This setting has no effect.</p>
 </td>
 </tr>
 <tr>
@@ -7419,7 +7419,7 @@ bool
 </td>
 <td>
 <em>(Optional)</em>
-<p>Deprecated. This enables management of machinedisruptionbudgets.</p>
+<p>NOT IMPLEMENTED: This setting has no effect.</p>
 </td>
 </tr>
 <tr>
@@ -7431,7 +7431,7 @@ string
 </td>
 <td>
 <em>(Optional)</em>
-<p>Deprecated. Namespace to look for MDBs by the machineDisruptionBudgetController</p>
+<p>NOT IMPLEMENTED: This setting has no effect.</p>
 </td>
 </tr>
 </tbody>
@@ -9723,7 +9723,7 @@ int
 </td>
 <td>
 <em>(Optional)</em>
-<p>The number of seconds between token revocation checks.</p>
+<p>NOT IMPLEMENTED: This setting has no effect.</p>
 </td>
 </tr>
 </tbody>
@@ -12126,7 +12126,7 @@ string
 </td>
 <td>
 <em>(Optional)</em>
-<p>Filters based on the object&rsquo;s metadata</p>
+<p>NOT IMPLEMENTED: This setting has no effect. See <a href="https://github.com/rook/rook/issues/18360">https://github.com/rook/rook/issues/18360</a>.</p>
 </td>
 </tr>
 <tr>
@@ -12140,7 +12140,7 @@ string
 </td>
 <td>
 <em>(Optional)</em>
-<p>Filters based on the object&rsquo;s tags</p>
+<p>NOT IMPLEMENTED: This setting has no effect. See <a href="https://github.com/rook/rook/issues/18360">https://github.com/rook/rook/issues/18360</a>.</p>
 </td>
 </tr>
 </tbody>
@@ -12497,7 +12497,7 @@ bool
 </td>
 <td>
 <em>(Optional)</em>
-<p>Whether the RADOS namespaces should be preserved on deletion of the object store</p>
+<p>NOT IMPLEMENTED: This setting has no effect. See <a href="https://github.com/rook/rook/issues/13921">https://github.com/rook/rook/issues/13921</a>.</p>
 </td>
 </tr>
 <tr>
@@ -15774,7 +15774,7 @@ string
 </td>
 <td>
 <em>(Optional)</em>
-<p>PersistentVolumeClaims to use as storage</p>
+<p>NOT IMPLEMENTED: This setting has no effect. Use storageClassDeviceSets[].volumeClaimTemplates to back OSDs with PVCs.</p>
 </td>
 </tr>
 </tbody>
@@ -16409,7 +16409,7 @@ map[string]string
 </td>
 <td>
 <em>(Optional)</em>
-<p>Provider-specific device configuration</p>
+<p>NOT IMPLEMENTED: This setting has no effect.</p>
 </td>
 </tr>
 <tr>
```

**File**: `Documentation/Storage-Configuration/Object-Storage-RGW/ceph-object-bucket-notifications.md` (modified, +2/-12)
```diff
@@ -150,16 +150,8 @@ spec:
       # match objects with keys with only lowercase characters
       - name: regex
         value: "[a-z]*\\.*"
-    metadataFilters: [6]
-      - name: x-amz-meta-color
-        value: blue
-      - name: x-amz-meta-user-type
-        value: free
-    tagFilters: [7]
-      - name: project
-        value: brown
   # notification apply for any of the events
-  events: [8]
+  events: [6]
     - s3:ObjectCreated:Put
     - s3:ObjectCreated:Copy
 ```
@@ -169,9 +161,7 @@ spec:
 3. `topic` to which the notifications should be sent
 4. `filter` (optional) holds a list of filtering rules of different types. Only objects that match all the filters will trigger notification sending
 5. `keyFilter` (optional) are filters based on the object key. There could be up to 3 key filters defined: `prefix`, `suffix` and `regex`
-6. `metadataFilters` (optional) are filters based on the object metadata. All metadata fields defined as filters must exists in the object, with the values defined in the filter. Other metadata fields may exist in the object
-7. `tagFilters` (optional) are filters based on object tags. All tags defined as filters must exists in the object, with the values defined in the filter. Other tags may exist in the object
-8. `events` (optional) is a list of events that should trigger the notifications. The S3 API requires a non-empty list, so when this field is unset or empty Rook sends `s3:ObjectCreated:*` and `s3:ObjectRemoved:*` itself rather than deferring to RGW. Those are the same two families [RGW uses as its own default](https://docs.ceph.com/en/latest/radosgw/notifications/). The lifecycle, replication and sync events are not included in that fallback and must be listed explicitly. RGW accepts the following, which is what its parser recognizes on the Ceph releases Rook supports (`NonCurrent` and `Noncurrent` are both accepted where they appear):
+6. `events` (optional) is a list of events that should trigger the notifications. The S3 API requires a non-empty list, so when this field is unset or empty Rook sends `s3:ObjectCreated:*` and `s3:ObjectRemoved:*` itself rather than deferring to RGW. Those are the same two families [RGW uses as its own default](https://docs.ceph.com/en/latest/radosgw/notifications/). The lifecycle, replication and sync events are not included in that fallback and must be listed explicitly. RGW accepts the following, which is what its parser recognizes on the Ceph releases Rook supports (`NonCurrent` and `Noncurrent` are both accepted where they appear):
     * s3:ObjectCreated:*
     * s3:ObjectCreated:Put
     * s3:ObjectCreated:Post
```

**File**: `Documentation/Storage-Configuration/Object-Storage-RGW/ceph-object-swift.md` (modified, +0/-1)
```diff
@@ -69,7 +69,6 @@ spec:
         - member
         - service
       implicitTenants: "swift"
-      revocationInterval: 1200
       serviceUserSecretName: usersecret
       tokenCacheSize: 1000
       url: https://keystone.rook-ceph.svc/
```

**File**: `Documentation/Storage-Configuration/Object-Storage-RGW/object-storage.md` (modified, +0/-1)
```diff
@@ -168,7 +168,6 @@ spec:
   sharedPools:
     metadataPoolName: rgw-meta-pool
     dataPoolName: rgw-data-pool
-    preserveRadosNamespaceDataOnDelete: true
   gateway:
     # sslCertificateRef:
     port: 80
```

**File**: `deploy/charts/rook-ceph/templates/resources.yaml` (modified, +11/-11)
```diff
@@ -1019,7 +1019,7 @@ spec:
                         type: object
                       type: array
                     metadataFilters:
-                      description: Filters based on the object's metadata
+                      description: 'NOT IMPLEMENTED: This setting has no effect. See https://github.com/rook/rook/issues/18360.'
                       items:
                         description: NotificationFilterRule represents a single rule in the Notification Filter spec
                         properties:
@@ -1036,7 +1036,7 @@ spec:
                         type: object
                       type: array
                     tagFilters:
-                      description: Filters based on the object's tags
+                      description: 'NOT IMPLEMENTED: This setting has no effect. See https://github.com/rook/rook/issues/18360.'
                       items:
                         description: NotificationFilterRule represents a single rule in the Notification Filter spec
                         properties:
@@ -1793,10 +1793,10 @@ spec:
                   nullable: true
                   properties:
                     machineDisruptionBudgetNamespace:
-                      description: Deprecated. Namespace to look for MDBs by the machineDisruptionBudgetController
+                      description: 'NOT IMPLEMENTED: This setting has no effect.'
                       type: string
                     manageMachineDisruptionBudgets:
-                      description: Deprecated. This enables management of machinedisruptionbudgets.
+                      description: 'NOT IMPLEMENTED: This setting has no effect.'
                       type: boolean
                     managePodBudgets:
                       description: This enables management of poddisruptionbudgets
@@ -1809,7 +1809,7 @@ spec:
                       format: int64
                       type: integer
                     pgHealthCheckTimeout:
-                      description: 'DEPRECATED: PGHealthCheckTimeout is no longer implemented'
+                      description: 'NOT IMPLEMENTED: This setting has no effect.'
                       format: int64
                       type: integer
                     pgHealthyRegex:
@@ -4577,7 +4577,7 @@ spec:
                             description: Whether to consume all the storage devices found on a machine
                             type: boolean
                           volumeClaimTemplates:
-                            description: PersistentVolumeClaims to use as storage
+                            description: 'NOT IMPLEMENTED: This setting has no effect. Use storageClassDeviceSets[].volumeClaimTemplates to back OSDs with PVCs.'
                             items:
                               description: VolumeClaimTemplate is a simplified version of K8s corev1's PVC. It has no type meta or status.
                               properties:
@@ -4831,7 +4831,7 @@ spec:
                           config:
                             additionalProperties:
                               type: string
-                            description: Provider-specific device configuration
+                            description: 'NOT IMPLEMENTED: This setting has no effect.'
                             nullable: true
                             type: object
                             x-kubernetes-preserve-unknown-fields: true
@@ -6191,7 +6191,7 @@ spec:
                     useAllNodes:
                       type: boolean
                     volumeClaimTemplates:
-                      description: PersistentVolumeClaims to use as storage
+                      description: 'NOT IMPLEMENTED: This setting has no effect. Use storageClassDeviceSets[].volumeClaimTemplates to back OSDs with PVCs.'
                       items:
                         description: VolumeClaimTemplate is a simplified version of K8s corev1's PVC. It has no type meta or status.
                         properties:
@@ -13796,7 +13796,7 @@ spec:
                           description: Create new users in their own tenants of the same name. Possible values are true, false, swift and s3. The latter have the effect of splitting the identity space such that only the indicated protocol will use implicit tenants.
                           type: string
                         revocationInterval:
-                          description: The number of seconds between token revocation checks.
+                          description: 'NOT IMPLEMENTED: This setting has no effect.'
                           nullable: true
                           type: integer
                         serviceUserSecretName:
@@ -16051,7 +16051,7 @@ spec:
                         type: object
                       type: array
                     preserveRadosNamespaceDataOnDelete:
-                      description: Whether the RADOS namespaces should be preserved on deletion of the object store
+         
```

**File**: `deploy/examples/bucket-notification.yaml` (modified, +0/-12)
```diff
@@ -17,18 +17,6 @@ spec:
       # match objects with keys with only lowercase characters
       - name: regex
         value: "[a-z]*\\.*"
-    metadataFilters:
-      # match objects that have the below metadata fields and values
-      # (other metadata fields may exist for the object)
-      - name: x-amz-meta-color
-        value: blue
-      - name: x-amz-meta-user-type
-        value: free
-    tagFilters:
-      # match objects that have the below tags
-      # (other tags may exist for the object)
-      - name: project
-        value: brown
   # notification apply for any of the events
   # full list of supported events, including which are not usable on the Ceph
   # releases Rook supports:
```

**File**: `deploy/examples/crds.yaml` (modified, +11/-11)
```diff
@@ -1020,7 +1020,7 @@ spec:
                         type: object
                       type: array
                     metadataFilters:
-                      description: Filters based on the object's metadata
+                      description: 'NOT IMPLEMENTED: This setting has no effect. See https://github.com/rook/rook/issues/18360.'
                       items:
                         description: NotificationFilterRule represents a single rule in the Notification Filter spec
                         properties:
@@ -1037,7 +1037,7 @@ spec:
                         type: object
                       type: array
                     tagFilters:
-                      description: Filters based on the object's tags
+                      description: 'NOT IMPLEMENTED: This setting has no effect. See https://github.com/rook/rook/issues/18360.'
                       items:
                         description: NotificationFilterRule represents a single rule in the Notification Filter spec
                         properties:
@@ -1791,10 +1791,10 @@ spec:
                   nullable: true
                   properties:
                     machineDisruptionBudgetNamespace:
-                      description: Deprecated. Namespace to look for MDBs by the machineDisruptionBudgetController
+                      description: 'NOT IMPLEMENTED: This setting has no effect.'
                       type: string
                     manageMachineDisruptionBudgets:
-                      description: Deprecated. This enables management of machinedisruptionbudgets.
+                      description: 'NOT IMPLEMENTED: This setting has no effect.'
                       type: boolean
                     managePodBudgets:
                       description: This enables management of poddisruptionbudgets
@@ -1807,7 +1807,7 @@ spec:
                       format: int64
                       type: integer
                     pgHealthCheckTimeout:
-                      description: 'DEPRECATED: PGHealthCheckTimeout is no longer implemented'
+                      description: 'NOT IMPLEMENTED: This setting has no effect.'
                       format: int64
                       type: integer
                     pgHealthyRegex:
@@ -4575,7 +4575,7 @@ spec:
                             description: Whether to consume all the storage devices found on a machine
                             type: boolean
                           volumeClaimTemplates:
-                            description: PersistentVolumeClaims to use as storage
+                            description: 'NOT IMPLEMENTED: This setting has no effect. Use storageClassDeviceSets[].volumeClaimTemplates to back OSDs with PVCs.'
                             items:
                               description: VolumeClaimTemplate is a simplified version of K8s corev1's PVC. It has no type meta or status.
                               properties:
@@ -4829,7 +4829,7 @@ spec:
                           config:
                             additionalProperties:
                               type: string
-                            description: Provider-specific device configuration
+                            description: 'NOT IMPLEMENTED: This setting has no effect.'
                             nullable: true
                             type: object
                             x-kubernetes-preserve-unknown-fields: true
@@ -6189,7 +6189,7 @@ spec:
                     useAllNodes:
                       type: boolean
                     volumeClaimTemplates:
-                      description: PersistentVolumeClaims to use as storage
+                      description: 'NOT IMPLEMENTED: This setting has no effect. Use storageClassDeviceSets[].volumeClaimTemplates to back OSDs with PVCs.'
                       items:
                         description: VolumeClaimTemplate is a simplified version of K8s corev1's PVC. It has no type meta or status.
                         properties:
@@ -13785,7 +13785,7 @@ spec:
                           description: Create new users in their own tenants of the same name. Possible values are true, false, swift and s3. The latter have the effect of splitting the identity space such that only the indicated protocol will use implicit tenants.
                           type: string
                         revocationInterval:
-                          description: The number of seconds between token revocation checks.
+                          description: 'NOT IMPLEMENTED: This setting has no effect.'
                           nullable: true
                           type: integer
                         serviceUserSecretName:
@@ -16040,7 +16040,7 @@ spec:
                         type: object
                       type: array
                     preserveRadosNamespaceDataOnDelete:
-                      description: Whether the RADOS namespaces should be preserved on deletion of the object store
+         
```

---

### Incident Patch 2: `07b1f1b4` (2026-12-03)
**Commit Message**: Merge pull request #18785 from jhoblitt/osd-redact-cv-log-dumps

osd: redact secrets from the ceph-volume log and output rook prints

**File**: `pkg/daemon/ceph/osd/remove.go` (modified, +2/-2)
```diff
@@ -467,10 +467,10 @@ func DestroyOSD(context *clusterd.Context, clusterInfo *client.ClusterInfo, id i
 	logger.Infof("zap OSD.%d path %q", osdInfo.ID, osdInfo.BlockPath)
 	output, err := context.Executor.ExecuteCommandWithCombinedOutput("stdbuf", "-oL", "ceph-volume", "lvm", "zap", osdInfo.BlockPath, "--destroy")
 	if err != nil {
-		return nil, errors.Wrapf(err, "failed to zap osd.%d path %q. %s.", osdInfo.ID, osdInfo.BlockPath, output)
+		return nil, errors.Wrapf(err, "failed to zap osd.%d path %q. %s.", osdInfo.ID, osdInfo.BlockPath, redactCephVolumeOutput(output))
 	}
 
-	logger.Infof("%s\n", output)
+	logger.Infof("%s\n", redactCephVolumeOutput(output))
 	logger.Infof("successfully zapped osd.%d path %q", osdInfo.ID, osdInfo.BlockPath)
 
 	return osdInfo, nil
```

**File**: `pkg/daemon/ceph/osd/replace.go` (modified, +2/-2)
```diff
@@ -387,12 +387,12 @@ func (a *OsdAgent) provisionReplacedOSD(context *clusterd.Context, osdID int, en
 		if cvLog != "" {
 			logger.Errorf("%s", cvLog)
 		}
-		return errors.Wrapf(err, "failed to run ceph-volume prepare for replacement osd.%d. %s", osdID, op)
+		return errors.Wrapf(err, "failed to run ceph-volume prepare for replacement osd.%d. %s", osdID, redactCephVolumeOutput(op))
 	}
 	if cvLog != "" {
 		logger.Infof("%s", cvLog)
 	}
-	logger.Infof("%v", op)
+	logger.Infof("%v", redactCephVolumeOutput(op))
 
 	return nil
 }
```

**File**: `pkg/daemon/ceph/osd/replace_test.go` (modified, +62/-0)
```diff
@@ -18,8 +18,12 @@ package osd
 
 import (
 	"encoding/json"
+	"os"
+	"path/filepath"
+	"slices"
 	"testing"
 
+	"github.com/coreos/pkg/capnslog"
 	"github.com/pkg/errors"
 	"github.com/rook/rook/pkg/clusterd"
 	cephclient "github.com/rook/rook/pkg/daemon/ceph/client"
@@ -733,3 +737,61 @@ func TestCephVolumeLVMListParseFailureDoesNotLeakLockboxSecret(t *testing.T) {
 	assert.Equal(t, "number", typeErr.Value)
 	assert.Equal(t, "string", typeErr.Type.String())
 }
+
+func TestProvisionReplacedOSDDoesNotLogSecrets(t *testing.T) {
+	// the replacement prints the ceph-volume log on success as well as on failure, so a
+	// routine replacement of an encrypted OSD logged its new lockbox secret and cephx key
+	lockboxSecret := fakeCephxKey(2, 32, 0x33)
+	osdKey := fakeCephxKey(2, 32, 0x44)
+
+	tests := []struct {
+		name       string
+		prepareErr error
+	}{
+		{name: "success"},
+		{name: "failure", prepareErr: errors.New("exit status 1")},
+	}
+	for _, tc := range tests {
+		t.Run(tc.name, func(t *testing.T) {
+			origLogDir := cephVolumeTmpLogDir
+			cephVolumeTmpLogDir = t.TempDir()
+			t.Cleanup(func() { cephVolumeTmpLogDir = origLogDir })
+
+			executor := &exectest.MockExecutor{}
+			executor.MockExecuteCommandWithOutput = func(command string, args ...string) (string, error) {
+				if command == "stdbuf" && slices.Contains(args, "list") {
+					return "{}", nil
+				}
+				return "", errors.Errorf("unknown command %s %v", command, args)
+			}
+			executor.MockExecuteCommandWithCombinedOutput = func(command string, args ...string) (string, error) {
+				if command == "stdbuf" && slices.Contains(args, "prepare") {
+					logDir := args[slices.Index(args, "--log-path")+1]
+					require.NoError(t, os.WriteFile(filepath.Join(logDir, "ceph-volume.log"), []byte(cephVolumeLogWithSecrets(lockboxSecret, osdKey)), 0o600))
+					return cephVolumeOutputWithSecret(osdKey), tc.prepareErr
+				}
+				return "", errors.Errorf("unknown command %s %v", command, args)
+			}
+			agent := &OsdAgent{}
+			entry := &DeviceOsdIDEntry{DeviceInfo: &sys.LocalDisk{Name: "sdf"}}
+			logBuf := captureLogsAtLevel(t, capnslog.INFO)
+
+			err := agent.provisionReplacedOSD(&clusterd.Context{Executor: executor}, 1, entry)
+
+			if tc.prepareErr != nil {
+				require.Error(t, err)
+				assert.NotContains(t, err.Error(), lockboxSecret)
+				assert.NotContains(t, err.Error(), osdKey)
+				assert.Contains(t, err.Error(), "can't decode key '*****'")
+			} else {
+				require.NoError(t, err)
+				assert.Contains(t, logBuf.String(), "can't decode key '*****'")
+			}
+			logOutput := logBuf.String()
+			assert.NotContains(t, logOutput, lockboxSecret)
+			assert.NotContains(t, logOutput, osdKey)
+			// the log is still printed, masked rather than withheld
+			assert.Contains(t, logOutput, "--name osd.1 --add-key *****")
+		})
+	}
+}
```

**File**: `pkg/daemon/ceph/osd/volume.go` (modified, +19/-12)
```diff
@@ -408,9 +408,9 @@ func (a *OsdAgent) initializeBlockPVC(context *clusterd.Context, devices *Device
 				}
 
 				// Return failure
-				return "", "", "", errors.Wrapf(err, "failed to run ceph-volume. %s. debug logs below:\n%s", op, cvLog)
+				return "", "", "", errors.Wrapf(err, "failed to run ceph-volume. %s. debug logs below:\n%s", redactCephVolumeOutput(op), cvLog)
 			}
-			logger.Infof("%v", op)
+			logger.Infof("%v", redactCephVolumeOutput(op))
 			if !isEncrypted {
 				blockPath = deviceArg
 			} else {
@@ -674,9 +674,9 @@ func (a *OsdAgent) initializeDevicesRawMode(context *clusterd.Context, devices *
 				}
 
 				// Return failure
-				return nil, errors.Wrapf(err, "failed to run ceph-volume raw command. %s", op) // fail return here as validation provided by ceph-volume
+				return nil, errors.Wrapf(err, "failed to run ceph-volume raw command. %s", redactCephVolumeOutput(op)) // fail return here as validation provided by ceph-volume
 			}
-			logger.Infof("%v", op)
+			logger.Infof("%v", redactCephVolumeOutput(op))
 			preparedDevices = append(preparedDevices, deviceArg)
 		} else {
 			logger.Infof("skipping device %q with osd %d already configured", deviceArg, device.Data)
@@ -1362,7 +1362,8 @@ func readCVLogContent(cvLogFilePath string) string {
 		return ""
 	}
 
-	return string(b)
+	// every caller prints the log, and it holds whatever secrets ceph-volume put on a command line
+	return redactCephVolumeOutput(string(b))
 }
 
 // GetCephVolumeRawOSDs lists OSDs prepared with raw mode.
@@ -1625,19 +1626,25 @@ func GetCephVolumeRawOSDs(context *clusterd.Context, clusterInfo *client.Cluster
 }
 
 // the ceph-volume list and zap output reports the cephx lockbox secret of every encrypted OSD, both
-// as a json tag map and as the raw lv_tags string, and none of it belongs in a pod log
+// as a json tag map and as the raw lv_tags string, and ceph-volume before v22 logs every command it
+// runs at INFO, among them the lvchange that sets that tag and the ceph-authtool that writes an OSD
+// keyring. None of it belongs in a pod log.
 var (
 	lockboxSecretTagRegex = regexp.MustCompile(`("ceph\.cephx_lockbox_secret"\s*:\s*")[^"]*(")`)
-	// a negated class matches a newline, so the end of the line has to terminate the secret
-	// explicitly: in line-oriented output such as "lvm zap" a secret that ends a line would
-	// otherwise consume everything up to the next comma or quote, taking the diagnostics with it
-	lockboxSecretLVTagRegex = regexp.MustCompile(`(ceph\.cephx_lockbox_secret=)[^,"\n]*`)
+	// a negated class matches whitespace, so whitespace has to terminate the secret explicitly: a
+	// secret that ends a line of "lvm zap" output, or that a logged lvchange follows with its next
+	// --addtag, would otherwise consume everything up to the next comma or quote
+	lockboxSecretLVTagRegex = regexp.MustCompile(`(ceph\.cephx_lockbox_secret=)[^,"\s]*`)
+	// a cephx key wherever it appears: base64 of a key type, a creation time, a length and the
+	// secret, 40 characters for an AES key (type 1) and 60 for an AES-256 key (type 2)
+	cephxKeyRegex = regexp.MustCompile(`\bAQ[A-Za-z0-9+/]{36}==|\bAg[A-Za-z0-9+/]{57}=`)
 )
 
 func redactCephVolumeOutput(output string) string {
 	output = lockboxSecretTagRegex.ReplaceAllString(output, "${1}*****${2}")
+	output = lockboxSecretLVTagRegex.ReplaceAllString(output, "${1}*****")
 
-	return lockboxSecretLVTagRegex.ReplaceAllString(output, "${1}*****")
+	return cephxKeyRegex.ReplaceAllString(output, "*****")
 }
 
 func callCephVolume(context *clusterd.Context, args ...string) (string, error) {
@@ -1663,7 +1670,7 @@ func callCephVolume(context *clusterd.Context, args ...string) (string, error) {
 		cvLog := readCVLogContent(filepath.Join(cephVolumeTmpLogDir, "ceph-volume.log"))
 		logger.Errorf("%s", redactCephVolumeOutput(co))
 		if cvLog != "" {
-			logger.Errorf("%s", redactCephVolumeOutput(cvLog))
+			logger.Errorf("%s", cvLog)
 		}
 
 		return "", errors.Wrapf(err, "failed ceph-volume call (see ceph-volume log above for more details)")
```

**File**: `pkg/daemon/ceph/osd/volume_test.go` (modified, +141/-0)
```diff
@@ -19,10 +19,13 @@ package osd
 import (
 	"bytes"
 	"context"
+	"encoding/base64"
+	"encoding/binary"
 	"encoding/json"
 	"fmt"
 	"os"
 	"path"
+	"path/filepath"
 	"slices"
 	"strings"
 	"testing"
@@ -2159,6 +2162,65 @@ func TestRedactCephVolumeOutputKeepsFollowingLines(t *testing.T) {
 	assert.Equal(t, "ceph.cephx_lockbox_secret=*****\n--> Zapping successful for: <Raw Device: /dev/vdb>\n", redacted)
 }
 
+// fakeCephxKey renders a key the way ceph-authtool --gen-print-key does: base64 of a little-endian
+// key type, an 8-byte creation time, a little-endian secret length, and the secret
+func fakeCephxKey(keyType, secretLen uint16, fill byte) string {
+	raw := binary.LittleEndian.AppendUint16(nil, keyType)
+	raw = append(raw, bytes.Repeat([]byte{fill}, 8)...)
+	raw = binary.LittleEndian.AppendUint16(raw, secretLen)
+	raw = append(raw, bytes.Repeat([]byte{fill}, int(secretLen))...)
+	return base64.StdEncoding.EncodeToString(raw)
+}
+
+// cephVolumeLogWithSecrets is what ceph-volume v20 writes to its log while preparing an encrypted
+// OSD: it logs every command it runs at INFO, so the lvchange that tags the block LV carries the
+// lockbox secret and the ceph-authtool that writes the OSD keyring carries the OSD's cephx key
+func cephVolumeLogWithSecrets(lockboxSecret, osdKey string) string {
+	return "[2026-11-12 17:48:14,050][ceph_volume.process][INFO  ] Running command: /sbin/lvchange --addtag ceph.osd_id=1 --addtag ceph.cephx_lockbox_secret=" + lockboxSecret + " --addtag ceph.encrypted=1 /dev/ceph-2bd5a361/osd-block-04a967e3\n" +
+		"[2026-11-12 17:48:25,431][ceph_volume.process][INFO  ] Running command: /usr/bin/ceph-authtool /var/lib/ceph/osd/ceph-1/keyring --create-keyring --name osd.1 --add-key " + osdKey + "\n"
+}
+
+func TestRedactCephVolumeOutputMasksCephxKeys(t *testing.T) {
+	tests := []struct {
+		name       string
+		key        string
+		wantPrefix string
+		wantLen    int
+	}{
+		{name: "aes", key: fakeCephxKey(1, 16, 0x5a), wantPrefix: "AQ", wantLen: 40},
+		{name: "aes-256", key: fakeCephxKey(2, 32, 0x5a), wantPrefix: "Ag", wantLen: 60},
+	}
+	for _, tc := range tests {
+		t.Run(tc.name, func(t *testing.T) {
+			require.True(t, strings.HasPrefix(tc.key, tc.wantPrefix))
+			require.Len(t, tc.key, tc.wantLen)
+			output := "Running command: /usr/bin/ceph-authtool /var/lib/ceph/osd/ceph-1/keyring --create-keyring --name osd.1 --add-key " + tc.key + "\n" +
+				"[osd.1]\n\tkey = " + tc.key + "\n"
+
+			redacted := redactCephVolumeOutput(output)
+
+			assert.Equal(t, "Running command: /usr/bin/ceph-authtool /var/lib/ceph/osd/ceph-1/keyring --create-keyring --name osd.1 --add-key *****\n"+
+				"[osd.1]\n\tkey = *****\n", redacted)
+		})
+	}
+}
+
+func TestReadCVLogContentRedactsSecrets(t *testing.T) {
+	// every caller prints the log it reads
+	lockboxSecret := fakeCephxKey(2, 32, 0x11)
+	osdKey := fakeCephxKey(2, 32, 0x22)
+	logPath := filepath.Join(t.TempDir(), "ceph-volume.log")
+	require.NoError(t, os.WriteFile(logPath, []byte(cephVolumeLogWithSecrets(lockboxSecret, osdKey)), 0o600))
+
+	cvLog := readCVLogContent(logPath)
+
+	assert.NotContains(t, cvLog, lockboxSecret)
+	assert.NotContains(t, cvLog, osdKey)
+	// only the secrets are masked: the tags after the lockbox secret survive
+	assert.Contains(t, cvLog, "--addtag ceph.cephx_lockbox_secret=***** --addtag ceph.encrypted=1 /dev/ceph-2bd5a361/osd-block-04a967e3\n")
+	assert.Contains(t, cvLog, "--name osd.1 --add-key *****\n")
+}
+
 func TestZapDeviceDoesNotLogLockboxSecret(t *testing.T) {
 	// "ceph-volume lvm zap" reports the logical volume's lv_tags, which for an encrypted OSD carry
 	// the dm-crypt lockbox secret. Both zap log lines are at WARNING and INFO, so they leak with no
@@ -3137,3 +3199,82 @@ func TestInitializeDevicesLVMModeRedactsPrepareOutput(t *testing.T) {
 		}
 	}
 }
+
+// cephVolumeOutputWithSecret stands for any secret reaching ceph-volume's terminal output, which it
+// echoes from a command that fails: ceph-authtool quotes the key it could not decode
+func cephVolumeOutputWithSecret(osdKey string) string {
+	return "--> Creating keyring file for osd.1\n stderr: can't decode key '" + osdKey + "'\n"
+}
+
+func TestPrepareOutputIsRedacted(t *testing.T) {
+	// the output of a prepare is logged, and wrapped into the error a failed prepare returns, which
+	// is recorded in the OSD status ConfigMap
+	osdKey := fakeCephxKey(2, 32, 0x55)
+	newAgent := func() *OsdAgent {
+		return &OsdAgent{
+			clusterInfo: &cephclient.ClusterInfo{CephVersion: cephver.CephVersion{Major: 20, Minor: 2, Extra: 0}},
+			nodeName:    "node1",
+			storeConfig: config.StoreConfig{StoreType: "bluestore"},
+		}
+	}
+	prepares := []struct {
+		name string
+		run  func(context *clusterd.Context) error
+	}{
+		{
+			name: "pvc",
+			run: func(context *clusterd.Context) error {
+				devices := &DeviceOsdMapping{Entries: map[string]*DeviceOsdIDEntry{
+					"data": {Data: -1, Config: DesiredDevice{Name: "/mnt/set1-data-0-rpf2k"}},
+				}}
+				_, _, _, e
```

#### Recent Merged Pull Requests:
- **PR #18921** (2026-12-04): docs: mark inert CR fields as not implemented (backport #18131) (@mergify[bot])
- **PR #18919** (2026-12-04): osd: redact secrets from the ceph-volume log and output rook prints (backport #18785) (@mergify[bot])
- **PR #18918** (2026-12-04): osd: redact secrets from the ceph-volume log and output rook prints (backport #18785) (@mergify[bot])
- **PR #18917** (2026-12-03): monitoring: allow custom relabeling and a scrape class on ServiceMonitors (backport #18913) (@mergify[bot])
- **PR #18915** (2026-12-03): helm: remove the dead csi.serviceMonitor setting (backport #18906) (@mergify[bot])
- **PR #18913** (2026-12-03): monitoring: allow custom relabeling and a scrape class on ServiceMonitors (@jhoblitt)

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
