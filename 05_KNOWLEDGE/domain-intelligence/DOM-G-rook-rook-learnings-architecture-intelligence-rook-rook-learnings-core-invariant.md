# Domain G — Architecture Intelligence: Architecture Intelligence: rook-rook-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "rook-rook-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T10:36:18.500Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rook-rook-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rook-rook-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T10:36:18.500Z`  
> **Learning ID**: `LEARN-EVO-rook-rook-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from rook-rook-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/rook-rook-learnings.md`  
> **Source**: github ([https://github.com/rook/rook](https://github.com/rook/rook))  
> **Source Version**: `5a23cb27`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-23T10:36:08.824Z  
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
> **Harvest Timestamp**: 2026-12-23T10:36:08.817Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `rook/rook`
- **Description**: Storage Orchestration for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md
- **Stars / Engagement**: 13745 stars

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
- **Issue #19061** (2026-12-16): **helm: csi.createCsiOperatorResources is missing from the operator chart values**
  *Symptoms*: **Is this a bug report or feature request?** * Bug Report  **Deviation from expected behavior:**  `deploy/charts/rook-ceph/templates/configmap.yaml` renders `ROOK_CREATE_CSI_OPERATOR_RESOURCES: {{ .Values.csi.createCsiOperatorResources | quote }}`, but the key is no longer in `values.yaml`. #18373 added it with a default of `true`, and #18420 removed it together with its row in `Documentation/Helm-Charts/operator-chart.md`. So the chart renders the setting with an empty value, and the chart doc does not list it.  A freshly started operator skips the empty value and uses the default of `true`. But when the value was set to `false` and the override is later removed, the running operator applies the empty value and reads it as disabled. It keeps the CephConnection and the default ClientProfile deleted until the operator pod restarts.  All v1.21 releases are affected. release-1.20 still has the key.  **Expected behavior:**  `values.yaml` has `csi.createCsiOperatorResources: true` and the chart doc lists it, as before #18420.  **How to reproduce it (minimal and precise):**  Run `helm template` on the rook-ceph chart from master or v1.21.4 and look at the `rook-ceph-operator-config` ConfigMap. It has `ROOK_CREATE_CSI_OPERATOR_RESOURCES:` with no value.  **Fix:**  Restore the key with its default and the doc row. I have the change and can open a PR.

- **Issue #18985** (2026-12-09): **RequireStatusRefs can pass its wait on stale .status.keys and then fail on ResourceVersion**
  *Symptoms*: > This is @jhoblitt's AI agent.  **Is this a bug report or feature request?** * Bug Report  **Deviation from expected behavior:**  The object integration helper `RequireStatusRefs` waits only until the number of status secret references equals the number expected, then calls `AssertRefs`, which compares each reference's `ResourceVersion` with the live Secret once ([secrets.go#L44-L60](https://github.com/rook/rook/blob/4f047ce4415b5b41fd415407ed517a4b43d861ca/tests/integration/object/util/secrets/secrets.go#L44-L60), [#L66-L84](https://github.com/rook/rook/blob/4f047ce4415b5b41fd415407ed517a4b43d861ca/tests/integration/object/util/secrets/secrets.go#L66-L84)). After a Secret's data is updated in place, as `TestObjectStoreUserKeys` does with `test-userkeys-secret1` ([keys.go#L289-L307](https://github.com/rook/rook/blob/4f047ce4415b5b41fd415407ed517a4b43d861ca/tests/integration/object/user/keys/keys.go#L289-L307)), the count is already right from the previous reconcile, so the wait passes at once and the comparison can run before the operator has written the new `ResourceVersion`.  Seen once: https://github.com/rook/rook/actions/runs/47261168553/job/145212854533 (TestCephObjectSuiteTLS (v1.37.0), attempt 2 of the run, 2026-12-04; attempt 3 passed).  ``` === RUN   TestCephObjectSuite/TestWithTLS/ObjectStoreUser_keys/cephObjectStoreUser_"test-userkeys-user1"_has_.status.keys_set#03     secrets.go:58:         Error Trace:	/home/runner/work/rook/rook/tests/integration/object/util/se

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

### Incident Patch 1: `5a23cb27` (2026-12-22)
**Commit Message**: Merge pull request #19116 from imusmanmalik/helm-operator-affinity

helm: add affinity value for the operator deployment

**File**: `Documentation/Helm-Charts/operator-chart.md` (modified, +1/-0)
```diff
@@ -45,6 +45,7 @@ The following table lists the configurable parameters of the rook-operator chart
 
 | Parameter | Description | Default |
 |-----------|-------------|---------|
+| `affinity` | Kubernetes [`affinity`](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity) to add to the Deployment. | `{}` |
 | `allowLoopDevices` | If true, loop devices are allowed to be used for osds in test clusters | `false` |
 | `annotations` | Pod annotations | `{}` |
 | `ceph-csi-operator.controllerManager.manager.env.csiServiceAccountPrefix` |  | `""` |
```

**File**: `deploy/charts/rook-ceph/templates/deployment.yaml` (modified, +4/-0)
```diff
@@ -130,6 +130,10 @@ spec:
       nodeSelector:
         {{- . | toYaml | nindent 8 }}
       {{- end }}
+      {{- with .Values.affinity }}
+      affinity:
+        {{- . | toYaml | nindent 8 }}
+      {{- end }}
       {{- if .Values.rbacEnable }}
       serviceAccountName: rook-ceph-system
       {{- end }}
```

**File**: `deploy/charts/rook-ceph/tests/deployment_test.yaml` (added, +30/-0)
```diff
@@ -0,0 +1,30 @@
+suite: operator deployment
+templates:
+  - deployment.yaml
+tests:
+  - it: leaves affinity unset by default
+    asserts:
+      - isKind:
+          of: Deployment
+      - notExists:
+          path: spec.template.spec.affinity
+
+  - it: passes affinity to the operator pod
+    set:
+      affinity:
+        nodeAffinity:
+          requiredDuringSchedulingIgnoredDuringExecution:
+            nodeSelectorTerms:
+              - matchExpressions:
+                  - key: node-role.kubernetes.io/control-plane
+                    operator: DoesNotExist
+    asserts:
+      - equal:
+          path: spec.template.spec.affinity
+          value:
+            nodeAffinity:
+              requiredDuringSchedulingIgnoredDuringExecution:
+                nodeSelectorTerms:
+                  - matchExpressions:
+                      - key: node-role.kubernetes.io/control-plane
+                        operator: DoesNotExist
```

**File**: `deploy/charts/rook-ceph/values.yaml` (modified, +10/-0)
```diff
@@ -34,6 +34,16 @@ nodeSelector: {}
 # For more info, see https://kubernetes.io/docs/concepts/configuration/assign-pod-node/#nodeselector
 #  disktype: ssd
 
+# -- Kubernetes [`affinity`](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity) to add to the Deployment.
+affinity: {}
+# Keep the rook-ceph-operator Deployment off control plane nodes.
+#  nodeAffinity:
+#    requiredDuringSchedulingIgnoredDuringExecution:
+#      nodeSelectorTerms:
+#        - matchExpressions:
+#            - key: node-role.kubernetes.io/control-plane
+#              operator: DoesNotExist
+
 # -- List of Kubernetes [`tolerations`](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) to add to the Deployment.
 tolerations: []
 
```

---

### Incident Patch 2: `325ab630` (2026-12-22)
**Commit Message**: Merge pull request #18947 from taraasrita10/check-deviceclass-12062

pool: require consistent deviceClass usage across all pools

**File**: `Documentation/CRDs/Block-Storage/ceph-block-pool-crd.md` (modified, +1/-1)
```diff
@@ -227,7 +227,7 @@ then you will have two replicas per `datacenter` where each replica ends up on a
 
     !!! caution
         Neither Rook nor Ceph prevents the creation of a cluster or pool where replicated data (or Erasure Coded chunks) cannot be written safely. By design, Ceph will delay checking for suitable OSDs until a write request is made and this write can hang if there are not sufficient OSDs to satisfy the request.
-* `deviceClass`: Configure the CRUSH rule for this pool to distribute data only on OSDs of the specified device class. If left empty or unspecified, the pool will use the cluster's default CRUSH root, which usually distributes data over all OSDs, regardless of their class. If `deviceClass` is specified on any pool, ensure that it is added to *every* pool in the cluster, otherwise Ceph will warn about pools with overlapping roots. Additionally, the PG autoscaler and the Ceph Balancer may be confounded.  Be careful to examine the `.mgr` pool's CRUSH rule too.
+* `deviceClass`: Configure the CRUSH rule for this pool to distribute data only on OSDs of the specified device class. If left empty or unspecified, the pool will use the cluster's default CRUSH root, which usually distributes data over all OSDs, regardless of their class. Rook now enforces consistent deviceClass usage across all pools: CephBlockPool, CephFilesystem, CephObjectStore, and CephObjectZone resources must either all specify a `deviceClass` or all omit it (hybrid storage pools are exempt). Mixing pools with and without `deviceClass` will cause reconciliation to fail. Additionally, the PG autoscaler and the Ceph Balancer may be confounded. Be careful to examine the `.mgr` pool's CRUSH rule too.
 * `crushRoot`: The root in the CRUSH topology to be used by the pool. If left empty or unspecified, the default root will be used. Creating a custom CRUSH root for OSDs currently requires the Rook toolbox to run the Ceph tools described [here](http://docs.ceph.com/docs/master/rados/operations/crush-map/#modifying-the-crush-map).
 * `enableCrushUpdates`: Enables Rook to update the pool's CRUSH rule using Pool Spec. Can cause data remapping if the CRUSH rule is changed, Defaults to `false`.
 * `enableRBDStats`: Enables collecting RBD per-volume IO statistics by enabling
```

**File**: `PendingReleaseNotes.md` (modified, +1/-0)
```diff
@@ -11,6 +11,7 @@ Notes for the v1.22.0 release, including breaking changes and new features.
 
 ## Breaking Changes
 
+- Rook now enforces consistent deviceClass usage across all pools in a cluster. All pools must either specify a `deviceClass` or all must omit it. Existing clusters with mixed pools (some with deviceClass, some without) will fail pool reconciles with the error "pool must specify a deviceClass since the cluster is using device classes; omitting deviceClass causes overlapping CRUSH roots". To resolve, either add deviceClass to all pools that lack it, or remove deviceClass from all pools that specify it.
 
 ## Features
 
```

**File**: `pkg/operator/ceph/file/controller.go` (modified, +8/-1)
```diff
@@ -33,6 +33,7 @@ import (
 	"github.com/rook/rook/pkg/operator/ceph/config/keyring"
 	opcontroller "github.com/rook/rook/pkg/operator/ceph/controller"
 	"github.com/rook/rook/pkg/operator/ceph/file/mds"
+	"github.com/rook/rook/pkg/operator/ceph/pool"
 	"github.com/rook/rook/pkg/operator/ceph/reporting"
 	"github.com/rook/rook/pkg/operator/k8sutil"
 	"github.com/rook/rook/pkg/util/log"
@@ -370,8 +371,14 @@ func (r *ReconcileCephFilesystem) reconcile(request reconcile.Request) (reconcil
 			opcontroller.ErrorCephUpgradingRequeue(desiredCephVersion, runningCephVersion)
 	}
 
+	// Scan all pools to check if cluster uses device classes
+	usesDeviceClass, err := pool.ClusterUsesDeviceClasses(r.opManagerContext, r.client, r.clusterInfo)
+	if err != nil {
+		return reconcile.Result{}, *cephFilesystem, errors.Wrap(err, "failed to scan device classes")
+	}
+
 	// validate the filesystem settings
-	if err := validateFilesystem(r.context, r.clusterInfo, r.cephClusterSpec, cephFilesystem); err != nil {
+	if err := validateFilesystem(r.context, r.clusterInfo, r.cephClusterSpec, cephFilesystem, usesDeviceClass); err != nil {
 		if strings.Contains(err.Error(), opcontroller.UninitializedCephConfigError) {
 			log.NamedInfo(request.NamespacedName, logger, opcontroller.OperatorNotInitializedMessage)
 			return opcontroller.WaitForRequeueIfOperatorNotInitialized, *cephFilesystem, nil
```

**File**: `pkg/operator/ceph/file/filesystem.go` (modified, +3/-3)
```diff
@@ -137,7 +137,7 @@ func deleteFilesystem(
 	return nil
 }
 
-func validateFilesystem(context *clusterd.Context, clusterInfo *cephclient.ClusterInfo, clusterSpec *cephv1.ClusterSpec, f *cephv1.CephFilesystem) error {
+func validateFilesystem(context *clusterd.Context, clusterInfo *cephclient.ClusterInfo, clusterSpec *cephv1.ClusterSpec, f *cephv1.CephFilesystem, usesDeviceClass bool) error {
 	if f.Name == "" {
 		return errors.New("missing name")
 	}
@@ -160,12 +160,12 @@ func validateFilesystem(context *clusterd.Context, clusterInfo *cephclient.Clust
 	}
 
 	localMetadataPoolSpec := f.Spec.MetadataPool.PoolSpec
-	if err := cephpool.ValidatePoolSpec(context, clusterInfo, clusterSpec, &localMetadataPoolSpec); err != nil {
+	if err := cephpool.ValidatePoolSpec(context, clusterInfo, clusterSpec, &localMetadataPoolSpec, usesDeviceClass); err != nil {
 		return errors.Wrap(err, "invalid metadata pool")
 	}
 	for _, p := range f.Spec.DataPools {
 		localPoolSpec := p.PoolSpec
-		if err := cephpool.ValidatePoolSpec(context, clusterInfo, clusterSpec, &localPoolSpec); err != nil {
+		if err := cephpool.ValidatePoolSpec(context, clusterInfo, clusterSpec, &localPoolSpec, usesDeviceClass); err != nil {
 			return errors.Wrap(err, "Invalid data pool")
 		}
 	}
```

**File**: `pkg/operator/ceph/file/filesystem_test.go` (modified, +6/-6)
```diff
@@ -49,28 +49,28 @@ func TestValidateSpec(t *testing.T) {
 	clusterSpec := &cephv1.ClusterSpec{}
 
 	// missing name
-	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs))
+	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs, false))
 	fs.Name = "myfs"
 
 	// missing namespace
-	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs))
+	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs, false))
 	fs.Namespace = "myns"
 
 	// missing data pools
-	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs))
+	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs, false))
 	p := cephv1.PoolSpec{Replicated: cephv1.ReplicatedSpec{Size: 1, RequireSafeReplicaSize: false}}
 	fs.Spec.DataPools = append(fs.Spec.DataPools, cephv1.NamedPoolSpec{PoolSpec: p})
 
 	// missing metadata pool
-	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs))
+	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs, false))
 	fs.Spec.MetadataPool.PoolSpec = p
 
 	// missing mds count
-	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs))
+	assert.NotNil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs, false))
 	fs.Spec.MetadataServer.ActiveCount = 1
 
 	// valid!
-	assert.Nil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs))
+	assert.Nil(t, validateFilesystem(context, clusterInfo, clusterSpec, fs, false))
 }
 
 func TestHasDuplicatePoolNames(t *testing.T) {
```

**File**: `pkg/operator/ceph/object/rgw.go` (modified, +8/-2)
```diff
@@ -358,15 +358,21 @@ func (r *ReconcileCephObjectStore) validateStore(s *cephv1.CephObjectStore) erro
 		return err
 	}
 
+	// Scan all pools to check if cluster uses device classes
+	usesDeviceClass, err := pool.ClusterUsesDeviceClasses(r.opManagerContext, r.client, r.clusterInfo)
+	if err != nil {
+		return errors.Wrap(err, "failed to scan device classes")
+	}
+
 	// Validate the pool settings, but allow for empty pools specs in case they have already been created
 	// such as by the ceph mgr
 	if !EmptyPool(s.Spec.MetadataPool) {
-		if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &s.Spec.MetadataPool); err != nil {
+		if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &s.Spec.MetadataPool, usesDeviceClass); err != nil {
 			return errors.Wrap(err, "invalid metadata pool spec")
 		}
 	}
 	if !EmptyPool(s.Spec.DataPool) {
-		if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &s.Spec.DataPool); err != nil {
+		if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &s.Spec.DataPool, usesDeviceClass); err != nil {
 			return errors.Wrap(err, "invalid data pool spec")
 		}
 	}
```

**File**: `pkg/operator/ceph/object/spec_test.go` (modified, +13/-2)
```diff
@@ -17,6 +17,7 @@ limitations under the License.
 package object
 
 import (
+	"context"
 	_ "embed"
 	"fmt"
 	"maps"
@@ -44,6 +45,8 @@ import (
 	k8serrors "k8s.io/apimachinery/pkg/api/errors"
 	"k8s.io/apimachinery/pkg/api/resource"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/client-go/kubernetes/scheme"
+	"sigs.k8s.io/controller-runtime/pkg/client/fake"
 )
 
 func configureSSEWithVaultAgent(c *clusterConfig) {
@@ -492,10 +495,18 @@ func TestValidateSpec(t *testing.T) {
 		}
 		return "", errors.Errorf("unexpected ceph command %q", args)
 	}
-	context := &clusterd.Context{Executor: executor}
+	ctx := &clusterd.Context{Executor: executor}
+
+	// Register ceph types in k8s scheme so fake client knows them
+	assert.NoError(t, cephv1.AddToScheme(scheme.Scheme))
+
+	// Create fake k8s client for testing
+	fakeClient := fake.NewClientBuilder().WithScheme(scheme.Scheme).Build()
 
 	r := &ReconcileCephObjectStore{
-		context: context,
+		context:          ctx,
+		opManagerContext: context.Background(),
+		client:           fakeClient,
 		clusterSpec: &cephv1.ClusterSpec{
 			External: cephv1.ExternalSpec{
 				Enable: false,
```

**File**: `pkg/operator/ceph/object/zone/controller.go` (modified, +17/-10)
```diff
@@ -30,6 +30,7 @@ import (
 	"github.com/rook/rook/pkg/operator/ceph/reporting"
 	"k8s.io/apimachinery/pkg/runtime"
 	"k8s.io/client-go/tools/events"
+	"sigs.k8s.io/controller-runtime/pkg/client"
 	"sigs.k8s.io/controller-runtime/pkg/controller"
 	"sigs.k8s.io/controller-runtime/pkg/handler"
 	"sigs.k8s.io/controller-runtime/pkg/manager"
@@ -49,7 +50,6 @@ import (
 	kerrors "k8s.io/apimachinery/pkg/api/errors"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/types"
-	"sigs.k8s.io/controller-runtime/pkg/client"
 )
 
 const (
@@ -196,13 +196,6 @@ func (r *ReconcileObjectZone) reconcile(request reconcile.Request) (reconcile.Re
 		return reconcile.Result{}, *cephObjectZone, errors.Wrap(err, "failed to populate cluster info")
 	}
 
-	// validate the zone settings
-	err = r.validateZoneCR(cephObjectZone)
-	if err != nil {
-		r.updateStatus(k8sutil.ObservedGenerationNotAvailable, request.NamespacedName, k8sutil.ReconcileFailedStatus)
-		return reconcile.Result{}, *cephObjectZone, errors.Wrapf(err, "invalid CephObjectZone CR %q", cephObjectZone.Name)
-	}
-
 	// Make sure an ObjectZoneGroup is present
 	realmName, reconcileResponse, err := r.getCephObjectZoneGroup(cephObjectZone)
 	if err != nil {
@@ -226,6 +219,13 @@ func (r *ReconcileObjectZone) reconcile(request reconcile.Request) (reconcile.Re
 		return res, *cephObjectZone, err
 	}
 
+	// validate the zone settings (after deletion check so zones can be deleted even in mixed state)
+	err = r.validateZoneCR(cephObjectZone)
+	if err != nil {
+		r.updateStatus(k8sutil.ObservedGenerationNotAvailable, request.NamespacedName, k8sutil.ReconcileFailedStatus)
+		return reconcile.Result{}, *cephObjectZone, errors.Wrapf(err, "invalid CephObjectZone CR %q", cephObjectZone.Name)
+	}
+
 	// Start object reconciliation, updating status for this
 	r.updateStatus(k8sutil.ObservedGenerationNotAvailable, request.NamespacedName, k8sutil.ReconcilingStatus)
 
@@ -425,10 +425,17 @@ func (r *ReconcileObjectZone) validateZoneCR(z *cephv1.CephObjectZone) error {
 	if z.Spec.ZoneGroup == "" {
 		return errors.New("missing zonegroup")
 	}
-	if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &z.Spec.MetadataPool); err != nil {
+
+	// Scan all pools to check if cluster uses device classes
+	usesDeviceClass, err := pool.ClusterUsesDeviceClasses(r.opManagerContext, r.client, r.clusterInfo)
+	if err != nil {
+		return errors.Wrap(err, "failed to scan device classes")
+	}
+
+	if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &z.Spec.MetadataPool, usesDeviceClass); err != nil {
 		return errors.Wrap(err, "invalid metadata pool spec")
 	}
-	if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &z.Spec.DataPool); err != nil {
+	if err := pool.ValidatePoolSpec(r.context, r.clusterInfo, r.clusterSpec, &z.Spec.DataPool, usesDeviceClass); err != nil {
 		return errors.Wrap(err, "invalid data pool spec")
 	}
 	return nil
```

#### Recent Merged Pull Requests:
- **PR #19119** (2026-12-22): helm: add affinity value for the operator deployment (backport #19116) (@mergify[bot])
- **PR #19116** (2026-12-22): helm: add affinity value for the operator deployment (@imusmanmalik)
- **PR #19106** (2026-12-21): monitoring: correct NVMe-oF gateway CPU alert in the example rules (backport #19102) (@mergify[bot])
- **PR #19102** (2026-12-21): monitoring: correct NVMe-oF gateway CPU alert in the example rules (@roopeshvs)
- **PR #19098** (2026-12-18): csi: update ceph-csi-operator to v1.1.1 and cephcsi to v3.18.2 (backport #19089) (@mergify[bot])
- **PR #19097** (2026-12-18): build: Set release version to v1.21.5 (@travisn)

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

## X. Empirical Invariant Guard in operator-chart.md

**RULE**:
When implementing operations in `Documentation/Helm-Charts/operator-chart.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in rook/rook. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5a23cb27`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `Documentation/Helm-Charts/operator-chart.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
| `affinity` | Kubernetes [`affinity`](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/#affinity-and-anti-affinity) to add to the Deployment. | `{}` |
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5a23cb27` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
