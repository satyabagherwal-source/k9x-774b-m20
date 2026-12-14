# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: siderolabs-talos-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "siderolabs-talos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T11:48:36.041Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-siderolabs-talos-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [siderolabs-talos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T11:48:36.041Z`  
> **Learning ID**: `LEARN-EVO-siderolabs-talos-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from siderolabs-talos-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/siderolabs-talos-learnings.md`  
> **Source**: github ([https://github.com/siderolabs/talos](https://github.com/siderolabs/talos))  
> **Source Version**: `43c3fa20`  
> **License**: MPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T11:48:23.329Z  
> **Learning ID**: `learn-github-siderolabs-talos`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): siderolabs/talos

> **Canonical Artifact**: `07_PROJECT_LEARNING/siderolabs-talos-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/siderolabs/talos](https://github.com/siderolabs/talos))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T11:48:23.323Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `siderolabs/talos`
- **Description**: Talos Linux is a modern Linux distribution built for Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 11687 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/talosctl/cmd/talos/lifecycle/lifecycle.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

// Package lifecycle implements image install progress reporting.
package lifecycle

import (
	"fmt"
	"maps"
	"slices"
	"sort"
	"strings"
	"unicode/utf8"

	"github.com/siderolabs/talos/pkg/machinery/api/machine"
	"github.com/siderolabs/talos/pkg/machinery/constants"
	"github.com/siderolabs/talos/pkg/reporter"
)

// ProgressWriter writes install progress updates to a reporter.
type ProgressWriter struct {
	// ongoingInstalls keeps track of ongoing install jobs per node.
	ongoingInstalls map[string]installJob
	captureOutput   bool
	output          map[string]*outputBuffer
}

const maxCapturedOutputSize = 64 * 1024

// NewProgressWriter initializes a progress writer, optionally retaining a bounded tail of installer output.
func NewProgressWriter(captureOutput bool) *ProgressWriter {
	return &ProgressWriter{captureOutput: captureOutput}
}

// UpdateJob updates the progress of a pull job for a given node and layer ID.
//
// It is supposed to be called whenever there is a progress update for a layer pull.
func (w *ProgressWriter) UpdateJob(node string, status *machine.LifecycleServiceInstallProgress) {
	if w.ongoingInstalls == nil {
		w.ongoingInstalls = make(map[string]installJob)
	}

	if message, ok := status.GetResponse().(*machine.LifecycleServiceInstallProgress_Message); ok && w.captureOutput {
		if w.output == nil {
			w.output = make(map[string]*outputBuffer)
		}

		if w.output[node] == nil {
			w.output[node] = &outputBuffer{}
		}

		w.output[node].Append(message.Message)
	}

	w.ongoingInstalls[node] = installJob{Status: status}
}

func (w *ProgressWriter) outputForNode(node string) string {
	if w.output[node] == nil {
		return ""
	}

	return w.output[node].String()
}

// Failure formats the classified exit code for a failed operation and includes captured installer output when enabled.
func (w *ProgressWriter) Failure(node, operation string, exitCode int32) string {
	var result strings.Builder

	if output := strings.TrimSpace(w.outputForNode(node)); output != "" {
		fmt.Fprintf(&result, "%s: installer output:\n%s\n", node, output)
	}

	fmt.Fprintf(&result, "%s: %s failed with exit code %d", node, operation, exitCode)

	if description := exitCodeDescription(exitCode); description != "" {
		fmt.Fprintf(&result, " (%s)", description)
	}

	return result.String()
}

func exitCodeDescription(exitCode int32) string {
	switch int(exitCode) {
	case constants.ExitInvalidInput:
		return "invalid input"
	case constants.ExitUnsupported:
		return "unsupported operation"
	case constants.ExitEnvironment:
		return "environment error"
	case constants.ExitDependency:
		return "dependency error"
	case constants.ExitIO:
		return "I/O error"
	case constants.ExitInstall:
		return "installation error"
	default:
		return ""
	}
}

type outputBuffer struct {
	messages  []string
	size      int
	truncated bool
}

func (buffer *outputBuffer) Append(message string) {
	if message == "" {
		return
	}

	if len(message) > maxCapturedOutputSize {
		message = message[len(message)-maxCapturedOutputSize:]
		for len(message) > 0 && !utf8.RuneStart(message[0]) {
			message = message[1:]
		}

		message = strings.Clone(message)

		buffer.messages = nil
		buffer.size = 0
		buffer.truncated = true
	}

	for buffer.size+len(message) > maxCapturedOutputSize {
		buffer.size -= len(buffer.messages[0])
		buffer.messages[0] = ""
		buffer.messages = buffer.messages[1:]
		buffer.truncated = true
	}

	buffer.messages = append(buffer.messages, message)
	buffer.size += len(message)
}

func (buffer *outputBuffer) String() string {
	var result strings.Builder

	if buffer.truncated {
		result.WriteString("[earlier installer output truncated]\n")
	}

	for _, message := range buffer.messages {
		result.WriteString(message)
	}

	return result.String()
}

// PrintLayerProgress prints the current layer pull progress to the reporter.
func (w *ProgressWriter) PrintLayerProgress(rep *reporter.Reporter) {
	nodes := slices.Collect(maps.Keys(w.ongoingInstalls))
	sort.Strings(nodes)

	sb := strings.Builder{}

	for _, node := range nodes {
		sb.WriteString(node + ": ")

		fmt.Fprintf(&sb, "%s\n", w.ongoingInstalls[node].Status.Fmt())
	}

	rep.Report(reporter.Update{
		Message: sb.String(),
		Status:  reporter.StatusRunning,
	})
}

type installJob struct {
	Status *machine.LifecycleServiceInstallProgress
}

```

### Core Architecture Module: `internal/app/lifecycle/container.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

package lifecycle

import (
	"bytes"
	"context"
	"crypto/rand"
	"encoding/hex"
	"errors"
	"fmt"
	"io"
	"log"
	"os"
	"strconv"

	"github.com/containerd/containerd/v2/client"
	"github.com/containerd/containerd/v2/core/leases"
	"github.com/containerd/containerd/v2/pkg/cio"
	"github.com/containerd/containerd/v2/pkg/oci"
	"github.com/containerd/errdefs"
	"github.com/opencontainers/runtime-spec/specs-go"
	"github.com/siderolabs/go-procfs/procfs"

	"github.com/siderolabs/talos/internal/app/internal/ctrhelper"
	"github.com/siderolabs/talos/internal/app/lifecycle/internal/output"
	"github.com/siderolabs/talos/internal/app/machined/pkg/system/pid"
	containerdrunner "github.com/siderolabs/talos/internal/app/machined/pkg/system/runner/containerd"
	"github.com/siderolabs/talos/internal/pkg/capability"
	"github.com/siderolabs/talos/internal/pkg/cgroup"
	"github.com/siderolabs/talos/internal/pkg/containerpid"
	"github.com/siderolabs/talos/internal/pkg/environment"
	"github.com/siderolabs/talos/internal/pkg/install"
	"github.com/siderolabs/talos/internal/pkg/selinux"
	"github.com/siderolabs/talos/internal/pkg/selinux/selabel"
	"github.com/siderolabs/talos/pkg/machinery/api/common"
	configcore "github.com/siderolabs/talos/pkg/machinery/config"
	"github.com/siderolabs/talos/pkg/machinery/constants"
)

func generateContainerID() (string, error) {
	b := make([]byte, 8)
	if _, err := rand.Read(b); err != nil {
		return "", fmt.Errorf("failed to generate random ID: %w", err)
	}

	return fmt.Sprintf("installer-%s", hex.EncodeToString(b)), nil
}

// sendFunc is a callback to stream a message line back to the client.
type sendFunc func(msg string) error

// sendExitCodeFunc is a callback to stream the exit code back to the client.
type sendExitCodeFunc func(exitCode int32) error

// containerRunConfig holds all parameters needed to create and run the installer container.
type containerRunConfig struct {
	containerdInst *common.ContainerdInstance
	imageRef       string
	disk           string
	platform       string
	cfgContainer   configcore.Container
	opts           []install.Option

	send         sendFunc
	sendExitCode sendExitCodeFunc
}

// runInstallerContainer creates and runs the installer container synchronously,
// streaming output lines back to the client via the send callback.
//
//nolint:gocyclo,cyclop
func runInstallerContainer(ctx context.Context, pidRecorder pid.Recorder, rc *containerRunConfig) error {
	options := install.Options{Pull: true} //nolint:staticcheck
	if err := options.Apply(rc.opts...); err != nil {
		return fmt.Errorf("failed to apply install options: %w", err)
	}

	// connect to containerd
	ctx, detachedCtx, c8dClient, err := ctrhelper.ContainerdInstanceHelper(ctx, rc.containerdInst)
	if err != nil {
		return err
	}
	defer c8dClient.Close() //nolint:errcheck

	l, err := c8dClient.LeasesService().Create(ctx, leases.WithRandomID())
	if err != nil {
		return fmt.Errorf("failed to create lease: %w", err)
	}

	defer func() {
		if err := c8dClient.LeasesService().Delete(detachedCtx, l, leases.SynchronousDelete); err != nil {
			log.Printf("failed to delete lease %s: %v", l.ID, err)
		}
	}()

	ctx = leases.WithLease(ctx, l.ID)

	img, err := c8dClient.GetImage(ctx, rc.imageRef)
	if err != nil {
		return fmt.Errorf("installer image %q not found in containerd store: %w", rc.imageRef, err)
	}

	containerID, err := generateContainerID()
	if err != nil {
		return fmt.Errorf("failed to generate container ID: %v", err)
	}

	// Pin the installer to a fixed cgroup instead of the containerd default (which is derived
	// from the containerd namespace and the container ID): it is a critical system component,
	// so it gets a named cgroup like the other ones under 'system', and the path is known here
	// without asking containerd for the container spec back.
	cgroupPath := cgroup.Path(constants.CgroupInstaller)

	// Created ahead of the container so it carries the installer's CPU weight; runc joins it.
	if _, err = cgroup.CreateCgroup(constants.CgroupInstaller); err != nil {
		return fmt.Errorf("failed to create installer cgroup: %w", err)
	}

	// build container spec
	mounts := buildMounts()
	args := buildInstallerArgs(rc.disk, rc.platform, &options)
	specOpts := buildSpecOpts(img, args, mounts, options.Environment(environment.Get(nil)), cgroupPath)

	// create container
	ctr, err := c8dClient.NewContainer(
		ctx, containerID,
		client.WithImage(img),
		client.WithNewSnapshot(containerID, img),
		client.WithNewSpec(specOpts...),
	)
	if err != nil {
		return fmt.Errorf("failed to create container: %w", err)
	}

	defer func() {
		if cleanupErr := ctr.Delete(detachedCtx, client.WithSnapshotCleanup); cleanupErr != nil {
			log.Printf("failed to delete container %s: %v", ctr.ID(), cleanupErr)
		}
	}()

	// set up I/O: stdout/stderr -> pipe -> stream to client; stdin <- config bytes
	stdoutR, stdoutW := io.Pipe()

	var stdinReader interface {
		io.Reader
		WaitAndClose(context.Context, client.Task)
	}

	if rc.cfgContainer != nil {
		configBytes, cfgErr := rc.cfgContainer.Bytes()
		if cfgErr != nil {
			return fmt.Errorf("failed to serialize config: %w", cfgErr)
		}

		stdinReader = &containerdrunner.StdinCloser{
			Stdin:  bytes.NewReader(configBytes),
			Closer: make(chan struct{}),
		}
	}

	creator := cio.NewCreator(cio.WithStreams(stdinReader, stdoutW, stdoutW))

	task, err := ctr.NewTask(ctx, creator)
	if err != nil {
		stdoutW.Close() //nolint:errcheck

		return fmt.Errorf("failed to create task: %w", err)
	}

	defer func() {
		if _, delErr := task.Delete(detachedCtx, client.WithProcessKill); delErr != nil && !errdefs.IsNotFound(delErr) {
			log.Printf("failed to delete task: %v", delErr)
		}
	}()

	if stdinReader != nil {
		go stdinReader.WaitAndClose(ctx, task)
	}

	if err := task.Start(ctx); err != nil {
		stdoutW.Close() //nolint:errcheck

		return fmt.Errorf("failed to start task: %w", err)
	}

	localPID, err := containerpid.ResolveTask(ctx, c8dClient, cgroupPath, task)

	switch {
	case errors.Is(err, containerpid.ErrGone):
		// nothing left to record; the task exit status handled below carries the real failure
		log.Printf("not recording installer PID: %v", err)
	case err != nil:
		// Unlike a service, the installer is not worth running without a recorded PID: its calls to
		// machined would be denied, failing the install later with an error which points away from
		// the cause. The deferred task delete kills it.
		stdoutW.Close() //nolint:errcheck

		return fmt.Errorf("failed to resolve installer PID: %w", err)
	default:
		if err := pidRecorder("installer", localPID, false); err != nil {
			stdoutW.Close() //nolint:errcheck

			return fmt.Errorf("failed to record installer PID: %w", err)
		}

		defer func() {
			if err := pidRecorder("installer", 0, true); err != nil {
				log.Printf("failed to clear installer PID record: %v", err)
			}
		}()
	}

	statusC, err := task.Wait(detachedCtx)
	if err != nil {
		stdoutW.Close() //nolint:errcheck

		return fmt.Errorf("failed to wait for task: %w", err)
	}

	// stream output in a goroutine
	sendDone := make(chan error, 1)

	go func() {
		sendDone <- output.Stream(stdoutR, rc.send)
	}()

	// wait for task to exit
	exitStatus := <-statusC

	// close the write end so the reader gets EOF
	stdoutW.Close() //nolint:errcheck

	// wait for send loop to finish
	if sendErr := <-sendDone; sendErr != nil {
		log.Printf("error streaming output: %v", sendErr)
	}

	if exitStatus.Error() != nil {
		return fmt.Errorf("task exited with error: %w", exitStatus.Error())
	}

	exitCode := int32(exitStatus.ExitCode())

	// send exit code to client
	if err := rc.sendExitCode(exitCode); err != nil {
		return fmt.Errorf("failed to send exit code: %w", err)
	}

	return nil
}

// buildMounts constructs the OCI mounts for the installer container.
func buildMounts() []specs.Mount {
	mounts := []specs.Mount{
		{Type: "bind", Destination: "/dev", Source: "/dev", Options: []string{"rbind", "rshared", "rw"}},
	}

	if _, err := os.Stat(constants.MachineSocketPath); err == nil {
		mounts = append(mounts, specs.Mount{
			Type: "bind", Destination: constants.MachineSocketPath,
			Source: constants.MachineSocketPath, Options: []string{"rbind", "rshared", "ro"},
		})
	}

	if _, err := os.Stat(constants.EFIVarsMountPoint); err == nil {
		mounts = append(mounts, specs.Mount{
			Type: "efivarfs", Source: "efivarfs",
			Destination: constants.EFIVarsMountPoint,
			Options:     []string{"rw", "nosuid", "nodev", "noexec", "relatime"},
		})
	}

	if _, err := os.Stat(constants.SDStubDynamicInitrdPath); err == nil {
		mounts = append(mounts, specs.Mount{
			Type: "bind", Destination: constants.SDStubDynamicInitrdPath,
			Source: constants.SDStubDynamicInitrdPath, Options: []string{"rbind", "rshared", "ro"},
		})
	}

	return mounts
}

// buildInstallerArgs constructs the command-line arguments for the installer binary.
func buildInstallerArgs(disk, platform string, options *install.Options) []string {
	config := constants.ConfigNone
	if c := procfs.ProcCmdline().Get(constants.KernelParamConfig).First(); c != nil {
		config = *c
	}

	args := []string{
		"/bin/installer",
		"install",
		"--disk=" + disk,
		"--platform=" + platform,
		"--config=" + config,
		"--upgrade=" + strconv.FormatBool(options.Upgrade),
		"--force=" + strconv.FormatBool(options.Force),
		"--zero=" + strconv.FormatBool(options.Zero),
	}

	for _, arg := range options.ExtraKernelArgs {
		args = append(args, "--extra-kernel-arg", arg)
	}

	for _, preservedArg := range []string{
		constants.KernelParamSideroLink,
		constants.KernelParamEventsSink,
		constants.KernelParamLoggingKernel,
		constants.KernelParamEquinixMetalEvents,
		constants.KernelParamAuditdDisabled,
		constants.KernelParamDashboardDisabled,
		constants.KernelParamNetIfnames,
		constants.KernelParam
```

### Core Architecture Module: `internal/app/lifecycle/internal/output/stream.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

// Package output streams lifecycle container output.
package output

import (
	"bufio"
	"errors"
	"fmt"
	"io"
)

const maxLineSize = 1024 * 1024

// Stream reads complete lines from r and sends each line via send.
// Lines exceeding maxLineSize are emitted as bounded fragments so the producer
// is always drained and cannot block lifecycle execution on a full pipe.
func Stream(r io.Reader, send func(string) error) error {
	reader := bufio.NewReaderSize(r, maxLineSize)

	var sendErr error

	for {
		message, err := reader.ReadSlice('\n')

		if len(message) > 0 && sendErr == nil {
			if err := send(string(message)); err != nil {
				sendErr = fmt.Errorf("failed to send message: %w", err)
			}
		}

		switch {
		case err == nil:
			continue
		case errors.Is(err, bufio.ErrBufferFull):
			continue
		case errors.Is(err, io.EOF):
			return sendErr
		default:
			return fmt.Errorf("failed to read output: %w", err)
		}
	}
}

```

### Core Architecture Module: `internal/app/lifecycle/lifecycle.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

// Package lifecycle implements machine.LifecycleService.
package lifecycle

import (
	"context"
	"fmt"
	"path/filepath"
	"sync"

	"github.com/cosi-project/runtime/pkg/safe"
	"github.com/cosi-project/runtime/pkg/state"
	"go.uber.org/zap"
	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"

	"github.com/siderolabs/talos/internal/app/internal/ctrhelper"
	"github.com/siderolabs/talos/internal/app/machined/pkg/runtime"
	"github.com/siderolabs/talos/internal/app/machined/pkg/system/pid"
	"github.com/siderolabs/talos/internal/pkg/install"
	"github.com/siderolabs/talos/pkg/machinery/api/common"
	"github.com/siderolabs/talos/pkg/machinery/api/machine"
	"github.com/siderolabs/talos/pkg/machinery/constants"
	blockres "github.com/siderolabs/talos/pkg/machinery/resources/block"
	crires "github.com/siderolabs/talos/pkg/machinery/resources/cri"
	runtimeres "github.com/siderolabs/talos/pkg/machinery/resources/runtime"
)

// Service implements machine.LifecycleService.
type Service struct {
	machine.UnimplementedLifecycleServiceServer

	lock          sync.Mutex
	runtime       runtime.Runtime
	logger        *zap.Logger
	consoleLogger *zap.Logger
}

// NewService creates a new instance of the lifecycle service.
//
// The consoleLogger is used only to log the start and the result of the install/upgrade,
// as these are visible on the console; the progress goes to the logger.
func NewService(runtime runtime.Runtime, logger, consoleLogger *zap.Logger) *Service {
	return &Service{
		lock:          sync.Mutex{},
		runtime:       runtime,
		logger:        logger.With(zap.String("service", "lifecycle")),
		consoleLogger: consoleLogger.With(zap.String("service", "lifecycle")),
	}
}

// Install handles the installation of the machine.
// It ensures that only one installation or upgrade can occur at a time by using a mutex lock.
//
//nolint:gocyclo
func (s *Service) Install(req *machine.LifecycleServiceInstallRequest, ss grpc.ServerStreamingServer[machine.LifecycleServiceInstallResponse]) (retErr error) {
	if s.runtime.State().Platform().Mode().IsAgent() {
		return status.Error(codes.Unimplemented, "API is not implemented in agent mode")
	}

	if err := s.checkSupported(runtime.Upgrade); err != nil {
		return err
	}

	ctx := ss.Context()

	if !s.lock.TryLock() {
		return status.Error(codes.FailedPrecondition, "another installation/upgrade is already in progress")
	}
	defer s.lock.Unlock()

	if s.runtime.State().Platform().Mode().InContainer() {
		return status.Error(codes.FailedPrecondition, "installation is not supported in container mode")
	}

	if s.runtime.State().Machine().Installed() {
		return status.Error(codes.AlreadyExists, "machine is already installed")
	}

	if err := crires.WaitForImageCache(ctx, s.runtime.State().V1Alpha2().Resources()); err != nil {
		return status.Error(codes.Internal, fmt.Sprintf("failed to wait for the image cache: %v", err))
	}

	installerImage := req.GetSource().GetImageName()
	if installerImage == "" {
		return status.Error(codes.InvalidArgument, "installer image name is required")
	}

	disk := req.GetDestination().GetDisk()
	if disk == "" {
		return status.Error(codes.InvalidArgument, "destination disk is required")
	}

	targetDisk, err := filepath.EvalSymlinks(disk)
	if err != nil {
		return status.Error(codes.InvalidArgument, fmt.Sprintf("invalid disk path: %v", err))
	}

	s.consoleLogger.Info(
		"install via LifecycleService started",
		zap.String("installer_image", installerImage),
		zap.String("disk", targetDisk),
		zap.Stringer("containerd_driver", req.GetContainerd().GetDriver()),
		zap.Stringer("containerd_namespace", req.GetContainerd().GetNamespace()),
	)

	var installerExitCode int32

	defer func() { s.logResult("install", installerExitCode, retErr) }()

	//nolint:dupl
	err = runInstallerContainer(ctx,
		pid.NewStateRecorder(s.runtime.State().V1Alpha2().Resources()).Record,
		&containerRunConfig{
			containerdInst: req.GetContainerd(),
			imageRef:       installerImage,
			disk:           targetDisk,
			platform:       s.runtime.State().Platform().Name(),
			cfgContainer:   s.runtime.ConfigContainer(),
			opts: []install.Option{
				install.WithForce(true),
				install.WithZero(false),
				install.WithGrubUseUKICmdline(true),
			},
			send: func(msg string) error {
				s.logger.Info("installation progress", zap.String("message", msg))

				return ss.Send(&machine.LifecycleServiceInstallResponse{
					Progress: &machine.LifecycleServiceInstallProgress{
						Response: &machine.LifecycleServiceInstallProgress_Message{
							Message: msg,
						},
					},
				})
			},
			sendExitCode: func(exitCode int32) error {
				installerExitCode = exitCode

				return ss.Send(&machine.LifecycleServiceInstallResponse{
					Progress: &machine.LifecycleServiceInstallProgress{
						Response: &machine.LifecycleServiceInstallProgress_ExitCode{
							ExitCode: exitCode,
						},
					},
				})
			},
		})
	if err != nil {
		return status.Error(codes.Internal, fmt.Sprintf("installation failed: %v", err))
	}

	// the installer created the META partition from scratch: merge the in-memory META with what the
	// installer wrote and persist it, as there is no install sequence around this call to do it
	// (and the reboot comes as a separate API call)
	resources := s.runtime.State().V1Alpha2().Resources()
	meta := s.runtime.State().Machine().Meta()

	if err = install.ReloadMeta(ctx, resources, meta); err != nil {
		return status.Error(codes.Internal, fmt.Sprintf("failed to reload META: %v", err))
	}

	if err = install.SyncMeta(ctx, resources, meta); err != nil {
		return status.Error(codes.Internal, fmt.Sprintf("failed to sync META: %v", err))
	}

	return nil
}

// Upgrade handles the upgrade of the machine.
// It ensures that only one installation or upgrade can occur at a time by using a mutex lock.
//
//nolint:gocyclo
func (s *Service) Upgrade(req *machine.LifecycleServiceUpgradeRequest, ss grpc.ServerStreamingServer[machine.LifecycleServiceUpgradeResponse]) (retErr error) {
	if s.runtime.State().Platform().Mode().IsAgent() {
		return status.Error(codes.Unimplemented, "API is not implemented in agent mode")
	}

	if err := s.checkSupported(runtime.Upgrade); err != nil {
		return err
	}

	ctx := ss.Context()

	if !s.lock.TryLock() {
		return status.Error(codes.FailedPrecondition, "another installation/upgrade is already in progress")
	}
	defer s.lock.Unlock()

	if s.runtime.State().Platform().Mode().InContainer() {
		return status.Error(codes.FailedPrecondition, "upgrade is not supported in container mode")
	}

	if !s.runtime.State().Machine().Installed() {
		return status.Error(codes.FailedPrecondition, "machine is not installed")
	}

	installerImage := req.GetSource().GetImageName()
	if installerImage == "" {
		return status.Error(codes.InvalidArgument, "installer image name is required")
	}

	if err := s.checkUpgradeContainerd(ctx, req.GetContainerd()); err != nil {
		return err
	}

	systemDisk, err := blockres.GetSystemDisk(ctx, s.runtime.State().V1Alpha2().Resources())
	if err != nil {
		return status.Error(codes.Internal, fmt.Sprintf("failed to get system disk: %v", err))
	}

	if systemDisk == nil {
		return status.Error(codes.Internal, "system disk not found")
	}

	devname := systemDisk.DevPath

	s.consoleLogger.Info(
		"upgrade via LifecycleService started",
		zap.String("installer_image", installerImage),
		zap.String("disk", devname),
		zap.Stringer("containerd_driver", req.GetContainerd().GetDriver()),
		zap.Stringer("containerd_namespace", req.GetContainerd().GetNamespace()),
	)

	var installerExitCode int32

	defer func() { s.logResult("upgrade", installerExitCode, retErr) }()

	//nolint:dupl
	err = runInstallerContainer(ctx,
		pid.NewStateRecorder(s.runtime.State().V1Alpha2().Resources()).Record,
		&containerRunConfig{
			containerdInst: req.GetContainerd(),
			imageRef:       installerImage,
			disk:           devname,
			platform:       s.runtime.State().Platform().Name(),
			cfgContainer:   s.runtime.ConfigContainer(),
			opts: []install.Option{
				install.WithUpgrade(true),
				install.WithForce(false),
			},
			send: func(msg string) error {
				s.logger.Info("upgrade progress", zap.String("message", msg))

				return ss.Send(&machine.LifecycleServiceUpgradeResponse{
					Progress: &machine.LifecycleServiceInstallProgress{
						Response: &machine.LifecycleServiceInstallProgress_Message{
							Message: msg,
						},
					},
				})
			},
			sendExitCode: func(exitCode int32) error {
				installerExitCode = exitCode

				return ss.Send(&machine.LifecycleServiceUpgradeResponse{
					Progress: &machine.LifecycleServiceInstallProgress{
						Response: &machine.LifecycleServiceInstallProgress_ExitCode{
							ExitCode: exitCode,
						},
					},
				})
			},
		})
	if err != nil {
		return status.Error(codes.Internal, fmt.Sprintf("upgrade failed: %v", err))
	}

	return nil
}

// logResult logs the outcome of the install/upgrade to the console.
func (s *Service) logResult(op string, exitCode int32, err error) {
	switch {
	case err != nil:
		s.consoleLogger.Error(op+" via LifecycleService failed", zap.String("error", status.Convert(err).Message()))
	case exitCode != 0:
		s.consoleLogger.Error(op+" via LifecycleService failed", zap.Int32("exit_code", exitCode))
	default:
		s.consoleLogger.Info(op + " via LifecycleService succeeded")
	}
}

func (s *Service) checkSupported(feature runtime.ModeCapability) error {
	mode := s.runtime.State().Platform().Mode()

	if !mode.Supports(feature) {
		return status.Errorf(codes.FailedPrecondition, "method is not supported in %s mode", mode.String())
	}

	return nil
}

// checkUpgradeContainerd rejects running the installer via the CRI containerd instance when SELinux is enforcing.
func (s *Service) checkUpgradeContainerd(ctx conte
```

### Core Architecture Module: `internal/app/machined/pkg/controllers/internal/lifecycle/lifecycle.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

// Package lifecycle holds a finalizer on a shutdown barrier, the resource workloads are wound down
// behind before services stop.
//
// Each workload kind has its own barrier resource: a startup task creates it, and a sequencer task
// records a shutdown deadline on it, tears it down and waits for its finalizers to empty. Every
// controller which owns a workload that has to be wound down while services still run holds a
// finalizer on its barrier.
package lifecycle

import (
	"context"
	"fmt"

	"github.com/cosi-project/runtime/pkg/controller"
	"github.com/cosi-project/runtime/pkg/resource"
	"github.com/cosi-project/runtime/pkg/resource/meta"
	"github.com/cosi-project/runtime/pkg/safe"
	"github.com/cosi-project/runtime/pkg/state"
	"go.uber.org/zap"
)

// Barrier is a pointer to a barrier resource type. The pointer constraint lets a nil barrier stand
// for one which is gone: a nil pointer wrapped in an interface would not compare equal to nil.
type Barrier[T any] interface {
	*T
	meta.ResourceWithRD
}

// Read returns the barrier with the given ID, or nil if it does not exist.
//
// The startup task creates it before the controller runtime starts, so it is missing only once the
// shutdown has released and destroyed it.
func Read[T any, PT Barrier[T]](ctx context.Context, reader controller.Reader, id resource.ID) (PT, error) {
	barrier, err := safe.ReaderGetByID[PT](ctx, reader, id)
	if err != nil {
		if state.IsNotFoundError(err) {
			return nil, nil
		}

		return nil, fmt.Errorf("failed to get the shutdown barrier: %w", err)
	}

	return barrier, nil
}

// ShuttingDown reports whether the node is on its way down: the barrier is tearing down, or gone.
//
// A controller seeing this winds down what it owns and starts nothing again. Treating a missing
// barrier as normal operation would start the workloads straight back up while their runtime is
// still there.
func ShuttingDown[T any, PT Barrier[T]](barrier PT) bool {
	return barrier == nil || barrier.Metadata().Phase() == resource.PhaseTearingDown
}

// Finalizers is the part of a controller writer the barrier is held with.
type Finalizers interface {
	AddFinalizer(context.Context, resource.Pointer, ...resource.Finalizer) error
	RemoveFinalizer(context.Context, resource.Pointer, ...resource.Finalizer) error
}

// Reconcile holds a finalizer on the barrier on behalf of owner.
//
// The finalizer set is the payload, and the shutdown sequence blocks until it is empty. A holder
// releases its finalizer only once releasable reports that it has nothing left to wind down.
//
// Holding it is only half of the contract: a holder must also react to the barrier tearing down by
// winding down what it owns, or the shutdown sequence waits on a finalizer that is never released.
func Reconcile[T any, PT Barrier[T]](
	ctx context.Context,
	r Finalizers,
	logger *zap.Logger,
	barrier PT,
	owner string,
	releasable bool,
) error {
	if barrier == nil {
		return nil
	}

	hasFinalizer := barrier.Metadata().Finalizers().Has(owner)

	switch barrier.Metadata().Phase() {
	case resource.PhaseRunning:
		if !hasFinalizer {
			if err := r.AddFinalizer(ctx, barrier.Metadata(), owner); err != nil {
				return fmt.Errorf("failed to add shutdown barrier finalizer: %w", err)
			}

			logger.Debug("holding the shutdown barrier", zap.String("barrier", barrier.Metadata().Type()))
		}
	case resource.PhaseTearingDown:
		// Not logging the still-waiting case: it would repeat on every reconcile for the length of
		// the shutdown, and the holders already log each thing they are winding down.
		if hasFinalizer && releasable {
			if err := r.RemoveFinalizer(ctx, barrier.Metadata(), owner); err != nil {
				return fmt.Errorf("failed to remove shutdown barrier finalizer: %w", err)
			}

			logger.Info("released the shutdown barrier", zap.String("barrier", barrier.Metadata().Type()))
		}
	}

	return nil
}

```

### Core Architecture Module: `internal/app/machined/pkg/controllers/k8s/internal/k8stemplates/coredns.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

package k8stemplates

import (
	"cmp"
	"fmt"

	appsv1 "k8s.io/api/apps/v1"
	corev1 "k8s.io/api/core/v1"
	rbacv1 "k8s.io/api/rbac/v1"
	"k8s.io/apimachinery/pkg/api/resource"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/util/intstr"

	"github.com/siderolabs/talos/pkg/machinery/resources/k8s"
)

// CoreDNSService returns the CoreDNS service object.
func CoreDNSService(spec *k8s.BootstrapManifestsConfigSpec) runtime.Object {
	obj := &corev1.Service{
		Kind:       "Service",
		APIVersion: corev1.SchemeGroupVersion.Version,
		Name:       "kube-dns",
		Namespace:  "kube-system",
		Annotations: map[string]string{
			"prometheus.io/scrape": "true",
			"prometheus.io/port":   "9153",
		},
		Labels: map[string]string{
			"k8s-app":                       "kube-dns",
			"kubernetes.io/cluster-service": "true",
			"kubernetes.io/name":            "CoreDNS",
		},
		Spec: corev1.ServiceSpec{
			Selector: map[string]string{
				"k8s-app": "kube-dns",
			},
			ClusterIP: cmp.Or(spec.DNSServiceIP, spec.DNSServiceIPv6),
			Ports: []corev1.ServicePort{
				{
					Name:       "dns",
					Port:       53,
					Protocol:   corev1.ProtocolUDP,
					TargetPort: intstr.FromInt32(53),
				},
				{
					Name:       "dns-tcp",
					Port:       53,
					Protocol:   corev1.ProtocolTCP,
					TargetPort: intstr.FromInt32(53),
				},
				{
					Name:       "metrics",
					Port:       9153,
					Protocol:   corev1.ProtocolTCP,
					TargetPort: intstr.FromInt32(9153),
				},
			},
		},
	}

	if spec.DNSServiceIP != "" {
		obj.Spec.ClusterIPs = append(obj.Spec.ClusterIPs, spec.DNSServiceIP)
		obj.Spec.IPFamilies = append(obj.Spec.IPFamilies, corev1.IPv4Protocol)
	}

	if spec.DNSServiceIPv6 != "" {
		obj.Spec.ClusterIPs = append(obj.Spec.ClusterIPs, spec.DNSServiceIPv6)
		obj.Spec.IPFamilies = append(obj.Spec.IPFamilies, corev1.IPv6Protocol)
	}

	if spec.DNSServiceIP != "" && spec.DNSServiceIPv6 != "" {
		obj.Spec.IPFamilyPolicy = new(corev1.IPFamilyPolicyRequireDualStack)
	} else {
		obj.Spec.IPFamilyPolicy = new(corev1.IPFamilyPolicySingleStack)
	}

	return obj
}

// CoreDNSServiceAccount returns the CoreDNS service account object.
func CoreDNSServiceAccount() runtime.Object {
	return &corev1.ServiceAccount{
		Kind:       "ServiceAccount",
		APIVersion: corev1.SchemeGroupVersion.Version,
		Name:       "coredns",
		Namespace:  "kube-system",
	}
}

// CoreDNSClusterRoleBinding returns the CoreDNS ClusterRoleBinding object.
func CoreDNSClusterRoleBinding() runtime.Object {
	return &rbacv1.ClusterRoleBinding{
		Kind:       "ClusterRoleBinding",
		APIVersion: rbacv1.SchemeGroupVersion.String(),
		Name:       "system:coredns",
		Labels: map[string]string{
			"kubernetes.io/bootstrapping": "rbac-defaults",
		},
		Annotations: map[string]string{
			"rbac.authorization.kubernetes.io/autoupdate": "true",
		},
		RoleRef: rbacv1.RoleRef{
			APIGroup: rbacv1.GroupName,
			Kind:     "ClusterRole",
			Name:     "system:coredns",
		},
		Subjects: []rbacv1.Subject{
			{
				Kind:      "ServiceAccount",
				Name:      "coredns",
				Namespace: "kube-system",
			},
		},
	}
}

// CoreDNSClusterRole returns the CoreDNS ClusterRole object.
func CoreDNSClusterRole() runtime.Object {
	return &rbacv1.ClusterRole{
		Kind:       "ClusterRole",
		APIVersion: rbacv1.SchemeGroupVersion.String(),
		Name:       "system:coredns",
		Labels: map[string]string{
			"kubernetes.io/bootstrapping": "rbac-defaults",
		},
		Rules: []rbacv1.PolicyRule{
			{
				APIGroups: []string{""},
				Resources: []string{"endpoints", "services", "pods", "namespaces"},
				Verbs:     []string{"list", "watch"},
			},
			{
				APIGroups: []string{"discovery.k8s.io"},
				Resources: []string{"endpointslices"},
				Verbs:     []string{"list", "watch"},
			},
		},
	}
}

// CoreDNSConfigMap returns the CoreDNS ConfigMap object.
func CoreDNSConfigMap(spec *k8s.BootstrapManifestsConfigSpec) runtime.Object {
	coreDNSConfig := fmt.Sprintf(`.:53 {
    errors
    health {
        lameduck 5s
    }
    ready
    log . {
        class error
    }
    prometheus :9153

    kubernetes %s in-addr.arpa ip6.arpa {
        pods insecure
        fallthrough in-addr.arpa ip6.arpa
        ttl 30
    }
    forward . /etc/resolv.conf {
       max_concurrent 1000
    }
    cache 30`, spec.ClusterDomain)

	if spec.ClusterDomain != "" {
		coreDNSConfig += fmt.Sprintf(` {
       disable success %s
       disable denial %s
    }
`, spec.ClusterDomain, spec.ClusterDomain)
	} else {
		coreDNSConfig += "\n"
	}

	coreDNSConfig += `    loop
    reload
    loadbalance
}
`

	return &corev1.ConfigMap{
		Kind:       "ConfigMap",
		APIVersion: corev1.SchemeGroupVersion.Version,
		Name:       "coredns",
		Namespace:  "kube-system",
		Data: map[string]string{
			"Corefile": coreDNSConfig,
		},
	}
}

// CoreDNSDeployment returns the CoreDNS Deployment object.
func CoreDNSDeployment(spec *k8s.BootstrapManifestsConfigSpec) runtime.Object {
	return &appsv1.Deployment{
		Kind:       "Deployment",
		APIVersion: appsv1.SchemeGroupVersion.String(),
		Name:       "coredns",
		Namespace:  "kube-system",
		Labels: map[string]string{
			"k8s-app":            "kube-dns",
			"kubernetes.io/name": "CoreDNS",
		},
		Spec: appsv1.DeploymentSpec{
			Replicas: new(int32(2)),
			Strategy: appsv1.DeploymentStrategy{
				Type: appsv1.RollingUpdateDeploymentStrategyType,
				RollingUpdate: &appsv1.RollingUpdateDeployment{
					MaxUnavailable: new(intstr.FromInt32(1)),
				},
			},
			Selector: &metav1.LabelSelector{
				MatchLabels: map[string]string{
					"k8s-app": "kube-dns",
				},
			},
			Template: corev1.PodTemplateSpec{
				ObjectMeta: metav1.ObjectMeta{
					Labels: map[string]string{
						"k8s-app": "kube-dns",
					},
				},
				Spec: corev1.PodSpec{
					NodeSelector: map[string]string{
						"kubernetes.io/os": "linux",
					},
					Affinity: &corev1.Affinity{
						NodeAffinity: nodeAffinity,
						PodAntiAffinity: &corev1.PodAntiAffinity{
							PreferredDuringSchedulingIgnoredDuringExecution: []corev1.WeightedPodAffinityTerm{
								{
									Weight: 100,
									PodAffinityTerm: corev1.PodAffinityTerm{
										LabelSelector: &metav1.LabelSelector{
											MatchExpressions: []metav1.LabelSelectorRequirement{
												{
													Key:      "k8s-app",
													Operator: metav1.LabelSelectorOpIn,
													Values:   []string{"kube-dns"},
												},
											},
										},
										TopologyKey: "kubernetes.io/hostname",
									},
								},
							},
						},
					},
					ServiceAccountName: "coredns",
					PriorityClassName:  SystemClusterCriticalPriorityClassName,
					Tolerations: []corev1.Toleration{
						{
							Key:      "node-role.kubernetes.io/control-plane",
							Operator: corev1.TolerationOpExists,
							Effect:   corev1.TaintEffectNoSchedule,
						},
						{
							Key:      "node.cloudprovider.kubernetes.io/uninitialized",
							Operator: corev1.TolerationOpExists,
							Effect:   corev1.TaintEffectNoSchedule,
						},
					},
					Containers: []corev1.Container{
						{
							Name:            "coredns",
							Image:           spec.CoreDNSImage,
							ImagePullPolicy: corev1.PullIfNotPresent,
							Resources: corev1.ResourceRequirements{
								Limits: corev1.ResourceList{
									corev1.ResourceMemory: resource.MustParse("170Mi"),
								},
								Requests: corev1.ResourceList{
									corev1.ResourceCPU:    resource.MustParse("100m"),
									corev1.ResourceMemory: resource.MustParse("70Mi"),
								},
							},
							Env: []corev1.EnvVar{
								{
									Name:  "GOMEMLIMIT",
									Value: "161MiB",
								},
							},
							Args: []string{"-conf", "/etc/coredns/Corefile"},
							VolumeMounts: []corev1.VolumeMount{
								{
									Name:      "config-volume",
									MountPath: "/etc/coredns",
									ReadOnly:  true,
								},
							},
							Ports: []corev1.ContainerPort{
								{
									Name:          "dns",
									Protocol:      corev1.ProtocolUDP,
									ContainerPort: 53,
								},
								{
									Name:          "dns-tcp",
									Protocol:      corev1.ProtocolTCP,
									ContainerPort: 53,
								},
								{
									Name:          "metrics",
									Protocol:      corev1.ProtocolTCP,
									ContainerPort: 9153,
								},
							},
							LivenessProbe: &corev1.Probe{
								HTTPGet: &corev1.HTTPGetAction{
									Path:   "/health",
									Port:   intstr.FromInt32(8080),
									Scheme: corev1.URISchemeHTTP,
								},
								InitialDelaySeconds: 60,
								TimeoutSeconds:      5,
								SuccessThreshold:    1,
								FailureThreshold:    5,
							},
							ReadinessProbe: &corev1.Probe{
								HTTPGet: &corev1.HTTPGetAction{
									Path:   "/ready",
									Port:   intstr.FromInt32(8181),
									Scheme: corev1.URISchemeHTTP,
								},
							},
							SecurityContext: &corev1.SecurityContext{
								AllowPrivilegeEscalation: new(false),
								Capabilities: &corev1.Capabilities{
									Add:  []corev1.Capability{"NET_BIND_SERVICE"},
									Drop: []corev1.Capability{"ALL"},
								},
								ReadOnlyRootFilesystem: new(true),
							},
						},
					},
					DNSPolicy: corev1.DNSDefault,
					Volumes: []corev1.Volume{
						{
							Name: "config-volume",
							ConfigMap: &corev1.ConfigMapVolumeSource{
								Name: "coredns",
								Items: []corev1.KeyToPath{
									{
										Key:  "Corefile",
										Path: "Corefile",
									},
								},
							},
						},
					},
				},
			},
		},
	}
}

```

### Core Architecture Module: `internal/app/machined/pkg/controllers/k8s/internal/kubeletstate/cpu_manager.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

package kubeletstate

import (
	"cmp"
	"encoding/json"
	"errors"
	"fmt"
	"math"
	"strconv"

	"k8s.io/apimachinery/pkg/api/resource"
	kubeletconfig "k8s.io/kubelet/config/v1beta1"
	"k8s.io/utils/cpuset"

	"github.com/siderolabs/talos/pkg/machinery/kubelet"
)

// CPUManagerConfig is the subset of the kubelet configuration which affects the CPU manager state.
type CPUManagerConfig struct {
	// Policy is the CPU manager policy (normalized, "none" if not set).
	Policy string
	// StrictCPUReservation is the value of the "strict-cpu-reservation" policy option.
	StrictCPUReservation bool
	// ReservedCPUs is the explicit set of reserved CPUs (reservedSystemCPUs), might be empty.
	ReservedCPUs cpuset.CPUSet
	// NumReservedCPUs is the number of reserved CPUs.
	//
	// If ReservedCPUs is empty, kubelet reserves this many CPUs picked by the topology.
	NumReservedCPUs int
}

// CPUManagerConfigFromKubelet extracts the CPU manager configuration from the kubelet configuration.
func CPUManagerConfigFromKubelet(cfg *kubeletconfig.KubeletConfiguration) (CPUManagerConfig, error) {
	reservedCPUs, err := cpuset.Parse(cfg.ReservedSystemCPUs)
	if err != nil {
		return CPUManagerConfig{}, fmt.Errorf("failed to parse reservedSystemCPUs %q: %w", cfg.ReservedSystemCPUs, err)
	}

	result := CPUManagerConfig{
		Policy:       cmp.Or(cfg.CPUManagerPolicy, kubelet.CPUManagerPolicyNone),
		ReservedCPUs: reservedCPUs,
	}

	if value, ok := cfg.CPUManagerPolicyOptions[kubelet.CPUManagerPolicyOptionStrictCPUReservation]; ok {
		result.StrictCPUReservation, err = strconv.ParseBool(value)
		if err != nil {
			return CPUManagerConfig{}, fmt.Errorf("failed to parse %s policy option %q: %w", kubelet.CPUManagerPolicyOptionStrictCPUReservation, value, err)
		}
	}

	if !reservedCPUs.IsEmpty() {
		// kubelet overrides the CPU reservation with the explicit set
		result.NumReservedCPUs = reservedCPUs.Size()

		return result, nil
	}

	// kubelet takes the ceiling of the sum of kube and system reserved CPU quantities
	var reservedQuantity resource.Quantity

	for _, reserved := range []map[string]string{cfg.KubeReserved, cfg.SystemReserved} {
		value, ok := reserved["cpu"]
		if !ok {
			continue
		}

		quantity, err := resource.ParseQuantity(value)
		if err != nil {
			return CPUManagerConfig{}, fmt.Errorf("failed to parse reserved CPU quantity %q: %w", value, err)
		}

		reservedQuantity.Add(quantity)
	}

	result.NumReservedCPUs = int(math.Ceil(float64(reservedQuantity.MilliValue()) / 1000))

	return result, nil
}

// cpuManagerCheckpoint is the CPU manager state file format (v2).
type cpuManagerCheckpoint struct {
	PolicyName    string                       `json:"policyName"`
	DefaultCPUSet string                       `json:"defaultCpuSet"`
	Entries       map[string]map[string]string `json:"entries,omitempty"`
}

func validateCPUManagerState(raw []byte, cfg *kubeletconfig.KubeletConfiguration, machine Machine) error {
	config, err := CPUManagerConfigFromKubelet(cfg)
	if err != nil {
		return err
	}

	return ValidateCPUManagerState(raw, config, machine)
}

// ValidateCPUManagerState checks whether the kubelet would load the CPU manager state with the given configuration.
//
// It mirrors the checks done by the kubelet on startup (see k8s.io/kubernetes/pkg/kubelet/cm/cpumanager/policy_static.go).
//
//nolint:gocyclo,cyclop
func ValidateCPUManagerState(raw []byte, cfg CPUManagerConfig, machine Machine) error {
	var checkpoint cpuManagerCheckpoint

	if err := json.Unmarshal(raw, &checkpoint); err != nil {
		return fmt.Errorf("failed to parse the state: %w", err)
	}

	if checkpoint.PolicyName != cfg.Policy {
		return fmt.Errorf("policy changed from %q to %q", checkpoint.PolicyName, cfg.Policy)
	}

	if cfg.Policy != kubelet.CPUManagerPolicyStatic {
		return nil // only the static policy validates the state
	}

	defaultCPUs, err := cpuset.Parse(checkpoint.DefaultCPUSet)
	if err != nil {
		return fmt.Errorf("failed to parse default cpuset %q: %w", checkpoint.DefaultCPUSet, err)
	}

	assignedCPUs := cpuset.New()

	for pod, containers := range checkpoint.Entries {
		for container, value := range containers {
			containerCPUs, err := cpuset.Parse(value)
			if err != nil {
				return fmt.Errorf("failed to parse cpuset %q for container %q in pod %q: %w", value, container, pod, err)
			}

			if !containerCPUs.Intersection(defaultCPUs).IsEmpty() {
				return fmt.Errorf("cpuset %q of container %q in pod %q overlaps with the default cpuset %q", value, container, pod, checkpoint.DefaultCPUSet)
			}

			assignedCPUs = assignedCPUs.Union(containerCPUs)
		}
	}

	if defaultCPUs.IsEmpty() {
		if len(checkpoint.Entries) > 0 {
			return errors.New("default cpuset is empty, but there are container assignments")
		}

		return nil // empty state, kubelet initializes it
	}

	knownCPUs := defaultCPUs.Union(assignedCPUs)
	availableCPUs := machine.OnlineCPUs

	switch {
	case !cfg.ReservedCPUs.IsEmpty():
		// explicit set of reserved CPUs
		if cfg.StrictCPUReservation {
			availableCPUs = availableCPUs.Difference(cfg.ReservedCPUs)

			if !cfg.ReservedCPUs.Intersection(defaultCPUs).IsEmpty() {
				return fmt.Errorf("strictly reserved CPUs %q are present in the default cpuset %q", cfg.ReservedCPUs, defaultCPUs)
			}
		} else if !cfg.ReservedCPUs.IsSubsetOf(defaultCPUs) {
			return fmt.Errorf("not all reserved CPUs %q are present in the default cpuset %q", cfg.ReservedCPUs, defaultCPUs)
		}
	case cfg.StrictCPUReservation:
		// the reserved CPUs are picked by the kubelet based on the topology, but they are excluded
		// from the state with strict reservation, so the previously reserved set can be recovered from the state
		previouslyReservedCPUs := availableCPUs.Difference(knownCPUs)

		if previouslyReservedCPUs.Size() != cfg.NumReservedCPUs {
			return fmt.Errorf("number of strictly reserved CPUs changed from %d to %d", previouslyReservedCPUs.Size(), cfg.NumReservedCPUs)
		}

		availableCPUs = availableCPUs.Difference(previouslyReservedCPUs)
	default:
		// the reserved CPUs are picked by the kubelet based on the topology, and they are part of the default cpuset,
		// so there is no way to tell which CPUs were reserved when the state was created
	}

	if !knownCPUs.Equals(availableCPUs) {
		return fmt.Errorf("set of available CPUs %q doesn't match the CPUs in the state %q", availableCPUs, knownCPUs)
	}

	return nil
}

```

### Core Architecture Module: `internal/app/machined/pkg/controllers/k8s/internal/kubeletstate/kubeletstate.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

// Package kubeletstate validates the state files persisted by the kubelet resource managers (CPU manager, memory manager).
//
// The kubelet validates the persisted state against the current configuration and the machine topology on startup,
// and refuses to start if they don't match (e.g. the policy changed, or the set of reserved CPUs changed).
// The state files carry everything the kubelet checks them against, so this package re-implements the
// kubelet checks to remove the state files the kubelet would reject before it is started.
package kubeletstate

import (
	"errors"
	"fmt"
	"os"
	"path/filepath"
	"strings"

	"go.uber.org/zap"
	kubeletconfig "k8s.io/kubelet/config/v1beta1"
	"k8s.io/utils/cpuset"
)

// Machine describes the machine topology the kubelet validates the resource manager state against.
type Machine struct {
	// OnlineCPUs is the set of online CPUs.
	OnlineCPUs cpuset.CPUSet
	// NUMANodes is the set of NUMA nodes.
	NUMANodes cpuset.CPUSet
}

// DiscoverMachine reads the machine topology from sysfs the same way kubelet (cadvisor) does.
func DiscoverMachine() (Machine, error) {
	onlineCPUs, err := readSysfsList("/sys/devices/system/cpu/online")
	if err != nil {
		return Machine{}, fmt.Errorf("failed to read online CPUs: %w", err)
	}

	numaNodes, err := readSysfsList("/sys/devices/system/node/online")
	if err != nil {
		if !errors.Is(err, os.ErrNotExist) {
			return Machine{}, fmt.Errorf("failed to read NUMA nodes: %w", err)
		}

		// no NUMA information available, cadvisor falls back to a single NUMA node
		numaNodes = cpuset.New(0)
	}

	return Machine{
		OnlineCPUs: onlineCPUs,
		NUMANodes:  numaNodes,
	}, nil
}

func readSysfsList(path string) (cpuset.CPUSet, error) {
	raw, err := os.ReadFile(path)
	if err != nil {
		return cpuset.CPUSet{}, err
	}

	set, err := cpuset.Parse(strings.TrimSpace(string(raw)))
	if err != nil {
		return cpuset.CPUSet{}, fmt.Errorf("failed to parse %q: %w", path, err)
	}

	return set, nil
}

// stateFile describes a state file persisted by one of the kubelet resource managers.
type stateFile struct {
	// name is the file name (in the kubelet state directory).
	name string
	// validate returns an error if the kubelet would refuse to load the state.
	validate func(raw []byte, cfg *kubeletconfig.KubeletConfiguration, machine Machine) error
}

var stateFiles = []stateFile{
	{
		name:     "cpu_manager_state",
		validate: validateCPUManagerState,
	},
	{
		name:     "memory_manager_state",
		validate: validateMemoryManagerState,
	},
}

// Cleanup removes the resource manager state files in the kubelet state directory which the kubelet
// would refuse to load with the given configuration on this machine.
//
// The kubelet re-creates the removed state files on startup.
func Cleanup(stateDir string, cfg *kubeletconfig.KubeletConfiguration, machine Machine, logger *zap.Logger) error {
	for _, file := range stateFiles {
		path := filepath.Join(stateDir, file.name)

		raw, err := os.ReadFile(path)
		if err != nil {
			if errors.Is(err, os.ErrNotExist) {
				continue // nothing to validate, kubelet will create the state
			}

			return fmt.Errorf("failed to read %s: %w", file.name, err)
		}

		validationErr := file.validate(raw, cfg, machine)
		if validationErr == nil {
			continue
		}

		logger.Info(
			"removing kubelet state file, as kubelet would refuse to load it",
			zap.String("file", file.name),
			zap.NamedError("reason", validationErr),
		)

		if err = os.Remove(path); err != nil {
			return fmt.Errorf("failed to remove %s: %w", file.name, err)
		}
	}

	return nil
}

```

### Core Architecture Module: `internal/app/machined/pkg/controllers/k8s/internal/kubeletstate/memory_manager.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

package kubeletstate

import (
	"cmp"
	"encoding/json"
	"errors"
	"fmt"
	"maps"
	"slices"

	kubeletconfig "k8s.io/kubelet/config/v1beta1"
	"k8s.io/utils/cpuset"
)

// MemoryManagerConfig is the subset of the kubelet configuration which affects the memory manager state.
type MemoryManagerConfig struct {
	// Policy is the memory manager policy (normalized, "None" if not set).
	Policy string
	// ReservedMemory is the reserved memory per NUMA node per resource (in bytes).
	ReservedMemory map[int]map[string]uint64
}

// MemoryManagerConfigFromKubelet extracts the memory manager configuration from the kubelet configuration.
func MemoryManagerConfigFromKubelet(cfg *kubeletconfig.KubeletConfiguration) (MemoryManagerConfig, error) {
	result := MemoryManagerConfig{
		Policy:         cmp.Or(cfg.MemoryManagerPolicy, kubeletconfig.NoneMemoryManagerPolicy),
		ReservedMemory: map[int]map[string]uint64{},
	}

	for _, reservation := range cfg.ReservedMemory {
		node := int(reservation.NumaNode)

		if result.ReservedMemory[node] == nil {
			result.ReservedMemory[node] = map[string]uint64{}
		}

		for resourceName, quantity := range reservation.Limits {
			value, ok := quantity.AsInt64()
			if !ok || value < 0 {
				return MemoryManagerConfig{}, fmt.Errorf("invalid reserved memory quantity %q for resource %q on NUMA node %d", quantity.String(), resourceName, node)
			}

			result.ReservedMemory[node][string(resourceName)] = uint64(value)
		}
	}

	return result, nil
}

// memoryManagerCheckpoint is the memory manager state file format.
type memoryManagerCheckpoint struct {
	PolicyName   string                        `json:"policyName"`
	MachineState map[int]memoryManagerNUMANode `json:"machineState"`
	Entries      map[string]json.RawMessage    `json:"entries,omitempty"`
}

type memoryManagerNUMANode struct {
	MemoryMap map[string]memoryManagerMemoryTable `json:"memoryMap"`
}

type memoryManagerMemoryTable struct {
	SystemReserved uint64 `json:"systemReserved"`
}

func validateMemoryManagerState(raw []byte, cfg *kubeletconfig.KubeletConfiguration, machine Machine) error {
	config, err := MemoryManagerConfigFromKubelet(cfg)
	if err != nil {
		return err
	}

	return ValidateMemoryManagerState(raw, config, machine)
}

// ValidateMemoryManagerState checks whether the kubelet would load the memory manager state with the given configuration.
//
// It mirrors the checks done by the kubelet on startup (see k8s.io/kubernetes/pkg/kubelet/cm/memorymanager/policy_static.go).
func ValidateMemoryManagerState(raw []byte, cfg MemoryManagerConfig, machine Machine) error {
	var checkpoint memoryManagerCheckpoint

	if err := json.Unmarshal(raw, &checkpoint); err != nil {
		return fmt.Errorf("failed to parse the state: %w", err)
	}

	if checkpoint.PolicyName != cfg.Policy {
		return fmt.Errorf("policy changed from %q to %q", checkpoint.PolicyName, cfg.Policy)
	}

	if cfg.Policy != kubeletconfig.StaticMemoryManagerPolicy {
		return nil // only the static policy validates the state
	}

	if len(checkpoint.MachineState) == 0 {
		if len(checkpoint.Entries) > 0 {
			return errors.New("machine state is empty, but there are container assignments")
		}

		return nil // empty state, kubelet initializes it
	}

	stateNodes := cpuset.New(slices.Collect(maps.Keys(checkpoint.MachineState))...)

	if !stateNodes.Equals(machine.NUMANodes) {
		return fmt.Errorf("set of NUMA nodes %q doesn't match the NUMA nodes in the state %q", machine.NUMANodes, stateNodes)
	}

	for _, node := range stateNodes.List() {
		for _, resourceName := range slices.Sorted(maps.Keys(checkpoint.MachineState[node].MemoryMap)) {
			expected := cfg.ReservedMemory[node][resourceName]
			actual := checkpoint.MachineState[node].MemoryMap[resourceName].SystemReserved

			if expected != actual {
				return fmt.Errorf("reserved %s on NUMA node %d changed from %d to %d", resourceName, node, actual, expected)
			}
		}
	}

	return nil
}

```

### Core Architecture Module: `internal/app/machined/pkg/controllers/k8s/render_config_static_pods.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

package k8s

import (
	"bytes"
	"context"
	"encoding/json"
	"fmt"
	"maps"
	"os"
	"path/filepath"
	"slices"
	"strings"

	"github.com/cosi-project/runtime/pkg/controller"
	"github.com/cosi-project/runtime/pkg/safe"
	"github.com/cosi-project/runtime/pkg/state"
	"github.com/siderolabs/gen/optional"
	"github.com/siderolabs/go-kubernetes/kubernetes/compatibility"
	"go.uber.org/zap"
	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
	"k8s.io/apimachinery/pkg/runtime"
	k8sjson "k8s.io/apimachinery/pkg/runtime/serializer/json"
	apiserverv1 "k8s.io/apiserver/pkg/apis/apiserver/v1"
	auditv1 "k8s.io/apiserver/pkg/apis/audit/v1"
	"k8s.io/client-go/tools/clientcmd"

	"github.com/siderolabs/talos/internal/pkg/selinux"
	"github.com/siderolabs/talos/internal/pkg/selinux/selabel"
	"github.com/siderolabs/talos/pkg/machinery/constants"
	"github.com/siderolabs/talos/pkg/machinery/resources/k8s"
)

// kubeconfigExtension is the extension of the webhook kubeconfig files rendered for kube-apiserver.
const kubeconfigExtension = ".kubeconfig"

// authenticationTokenWebhookKubeconfigFilename is the name of the authentication token webhook kubeconfig file.
const authenticationTokenWebhookKubeconfigFilename = "authentication-token-webhook" + kubeconfigExtension

// authorizationWebhookKubeconfigFilename returns the name of the kubeconfig file for the authorization webhook.
func authorizationWebhookKubeconfigFilename(authorizerName string) string {
	return "authorization-webhook-" + authorizerName + kubeconfigExtension
}

// RenderConfigsStaticPodController manages k8s.ConfigsReady and renders configs for the control plane.
type RenderConfigsStaticPodController struct{}

// Name implements controller.Controller interface.
func (ctrl *RenderConfigsStaticPodController) Name() string {
	return "k8s.RenderConfigsStaticPodController"
}

// Inputs implements controller.Controller interface.
func (ctrl *RenderConfigsStaticPodController) Inputs() []controller.Input {
	return []controller.Input{
		{
			Namespace: k8s.ControlPlaneNamespaceName,
			Type:      k8s.AdmissionControlConfigType,
			Kind:      controller.InputWeak,
		},
		{
			Namespace: k8s.ControlPlaneNamespaceName,
			Type:      k8s.AuditPolicyConfigType,
			Kind:      controller.InputWeak,
		},
		{
			Namespace: k8s.ControlPlaneNamespaceName,
			Type:      k8s.AuthorizationConfigType,
			Kind:      controller.InputWeak,
		},
		{
			Namespace: k8s.ControlPlaneNamespaceName,
			Type:      k8s.AuthenticationConfigType,
			Kind:      controller.InputWeak,
		},
		{
			Namespace: k8s.ControlPlaneNamespaceName,
			Type:      k8s.SchedulerConfigType,
			ID:        optional.Some(k8s.FinalSchedulerConfigID),
			Kind:      controller.InputWeak,
		},
	}
}

// Outputs implements controller.Controller interface.
func (ctrl *RenderConfigsStaticPodController) Outputs() []controller.Output {
	return []controller.Output{
		{
			Type: k8s.ConfigStatusType,
			Kind: controller.OutputExclusive,
		},
	}
}

// Run implements controller.Controller interface.
//
//nolint:gocyclo,cyclop
func (ctrl *RenderConfigsStaticPodController) Run(ctx context.Context, r controller.Runtime, _ *zap.Logger) error {
	for {
		select {
		case <-ctx.Done():
			return nil
		case <-r.EventCh():
		}

		admissionRes, err := safe.ReaderGetByID[*k8s.AdmissionControlConfig](ctx, r, k8s.AdmissionControlConfigID)
		if err != nil {
			if state.IsNotFoundError(err) {
				continue
			}

			return fmt.Errorf("error getting admission config resource: %w", err)
		}

		admissionConfig := admissionRes.TypedSpec()

		auditRes, err := safe.ReaderGetByID[*k8s.AuditPolicyConfig](ctx, r, k8s.AuditPolicyConfigID)
		if err != nil {
			if state.IsNotFoundError(err) {
				continue
			}

			return fmt.Errorf("error getting audit config resource: %w", err)
		}

		auditConfig := auditRes.TypedSpec()

		authorizerConfigRes, err := safe.ReaderGetByID[*k8s.AuthorizationConfig](ctx, r, k8s.AuthorizationConfigID)
		if err != nil {
			if state.IsNotFoundError(err) {
				continue
			}

			return fmt.Errorf("error getting authorization config resource: %w", err)
		}

		authorizerConfig := authorizerConfigRes.TypedSpec()

		kubeAPIServerVersion := compatibility.VersionFromImageRef(authorizerConfig.Image)

		// authentication config is optional, so we don't return an error if it is not found
		authenticationConfigRes, err := safe.ReaderGetByID[*k8s.AuthenticationConfig](ctx, r, k8s.AuthenticationConfigID)
		if err != nil && !state.IsNotFoundError(err) {
			return fmt.Errorf("error getting authentication config resource: %w", err)
		}

		kubeSchedulerRes, err := safe.ReaderGetByID[*k8s.SchedulerConfig](ctx, r, k8s.FinalSchedulerConfigID)
		if err != nil {
			if state.IsNotFoundError(err) {
				continue
			}

			return fmt.Errorf("error getting scheduler config resource: %w", err)
		}

		kubeSchedulerConfig := kubeSchedulerRes.TypedSpec()

		type configFile struct {
			filename string
			f        func() (runtime.Object, error)
		}

		apiServerKubeconfigs, err := apiServerWebhookKubeconfigs(authorizerConfig, authenticationConfigRes)
		if err != nil {
			return err
		}

		apiServerConfigFiles := []configFile{
			{
				filename: "admission-control-config.yaml",
				f:        admissionControlConfig(admissionConfig),
			},
			{
				filename: "auditpolicy.yaml",
				f:        auditPolicyConfig(auditConfig),
			},
			{
				filename: "authorization-config.yaml",
				f:        authorizationConfig(authorizerConfig, kubeAPIServerVersion),
			},
			{
				filename: "authentication-config.yaml",
				f:        authenticationConfig(authenticationConfigRes),
			},
		}

		serializer := k8sjson.NewSerializerWithOptions(
			k8sjson.DefaultMetaFactory, nil, nil,
			k8sjson.SerializerOptions{
				Yaml:   true,
				Pretty: true,
				Strict: true,
			},
		)

		for _, pod := range []struct {
			name         string
			directory    string
			selinuxLabel string
			uid          int
			gid          int
			configs      []configFile
			// kubeconfigs are webhook kubeconfigs (filename -> contents) to be rendered, if not nil,
			// stale kubeconfigs not in the map are removed.
			kubeconfigs map[string]string
		}{
			{
				name:         "kube-apiserver",
				directory:    constants.KubernetesAPIServerConfigDir,
				selinuxLabel: selabel.KubeAPIServerConfig(),
				uid:          constants.KubernetesAPIServerRunUser,
				gid:          constants.KubernetesAPIServerRunGroup,
				configs:      apiServerConfigFiles,
				kubeconfigs:  apiServerKubeconfigs,
			},
			{
				name:         "kube-scheduler",
				directory:    constants.KubernetesSchedulerConfigDir,
				selinuxLabel: selabel.KubeSchedulerConfig(),
				uid:          constants.KubernetesSchedulerRunUser,
				gid:          constants.KubernetesSchedulerRunGroup,
				configs: []configFile{
					{
						filename: "scheduler-config.yaml",
						f:        schedulerConfig(kubeSchedulerConfig),
					},
				},
			},
		} {
			if err = os.MkdirAll(pod.directory, 0o755); err != nil {
				return fmt.Errorf("error creating config directory for %q: %w", pod.name, err)
			}

			if err = selinux.SetLabel(pod.directory, pod.selinuxLabel); err != nil {
				return err
			}

			// kubeconfigs are written first, as kube-apiserver checks that files referenced in the configuration exist
			for _, filename := range slices.Sorted(maps.Keys(pod.kubeconfigs)) {
				if err = writeStaticPodConfigFile(filepath.Join(pod.directory, filename), []byte(pod.kubeconfigs[filename]), pod.uid, pod.gid); err != nil {
					return fmt.Errorf("error writing kubeconfig %q for %q: %w", filename, pod.name, err)
				}
			}

			for _, configFile := range pod.configs {
				var obj runtime.Object

				obj, err = configFile.f()
				if err != nil {
					return fmt.Errorf("error generating configuration %q for %q: %w", configFile.filename, pod.name, err)
				}

				var buf bytes.Buffer

				if err = serializer.Encode(obj, &buf); err != nil {
					return fmt.Errorf("error marshaling configuration %q for %q: %w", configFile.filename, pod.name, err)
				}

				if err = writeStaticPodConfigFile(filepath.Join(pod.directory, configFile.filename), buf.Bytes(), pod.uid, pod.gid); err != nil {
					return fmt.Errorf("error writing configuration %q for %q: %w", configFile.filename, pod.name, err)
				}
			}

			if pod.kubeconfigs != nil {
				if err = removeStaleKubeconfigs(pod.directory, pod.kubeconfigs); err != nil {
					return fmt.Errorf("error removing stale kubeconfigs for %q: %w", pod.name, err)
				}
			}
		}

		if err = safe.WriterModify(ctx, r, k8s.NewConfigStatus(k8s.ControlPlaneNamespaceName, k8s.ConfigStatusStaticPodID), func(r *k8s.ConfigStatus) error {
			r.TypedSpec().Ready = true
			r.TypedSpec().Version = admissionRes.Metadata().Version().String() +
				auditRes.Metadata().Version().String() +
				authorizerConfigRes.Metadata().Version().String()

			if authenticationConfigRes != nil {
				r.TypedSpec().Version += authenticationConfigRes.Metadata().Version().String()
			}

			return nil
		}); err != nil {
			return err
		}

		r.ResetRestartBackoff()
	}
}

func writeStaticPodConfigFile(path string, contents []byte, uid, gid int) error {
	if err := os.WriteFile(path, contents, 0o400); err != nil {
		return err
	}

	return os.Chown(path, uid, gid)
}

func removeStaleKubeconfigs(directory string, kubeconfigs map[string]string) error {
	entries, err := os.ReadDir(directory)
	if err != nil {
		return err
	}

	for _, entry := range entries {
		if !entry.Type().IsRegular() || !strings.HasSuffix(entry.Name(), kubeconfigExtension) {
			continue
		}

		if _, ok := kubeconfigs[entry.Name()]; ok {
			continue
		}

		if err = os.Remove(filepath.Join(directory, entry.Name())); err != nil {
			return err
		}
	}

	return nil
}

// apiServerWebhookKubeconfigs returns the webhook kubeconfigs to be rendered for kube
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #15284** (2026-12-14): **docs: expand the release documentation**
  *Symptoms*: Expand on the schedule, support and patch releases. 

- **Issue #15272** (2026-12-14): **fix: redact cloud-init seed digests in CloudInitStatus**
  *Symptoms*: CloudInitSpec and VirtualMachineSpec redact the seed contents, while CloudInitStatus, which is not sensitive, served inputDigest and the ISO digest in full. Both digests derive from those same contents.  Mark CloudInitStatus sensitive and redactable, redacting inputDigest and digest; its other fields stay readable in the redacted form.  Signed-off-by: Mateusz Urbanek <mateusz.urbanek@siderolabs.com>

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

### Incident Patch 1: `1962b974` (2026-12-11)
**Commit Message**: fix: activate LVM on multipath maps, not path devices

LVMActivationController ran pvscan on every lvm2-pv volume, including
dm-multipath path devices. A path scanned before multipathd built the
map left its devno in /run/lvm/pvs_online/<PVID>, so every later scan
of the map failed as a duplicate PV and the controller restarted each
minute until reboot.

Signed-off-by: Mateusz Urbanek <[REDACTED_EMAIL]>

**File**: `internal/app/machined/pkg/controllers/storage/lvm_activation.go` (modified, +108/-1)
```diff
@@ -5,6 +5,7 @@
 package storage
 
 import (
+	"cmp"
 	"context"
 	"fmt"
 
@@ -22,10 +23,17 @@ import (
 	"github.com/siderolabs/talos/pkg/machinery/resources/v1alpha1"
 )
 
+// LVMActivator is the activation controller's LVM subset.
+type LVMActivator interface {
+	PVScanAutoActivation(ctx context.Context, devicePath string) (map[string]string, error)
+	ForgetOnlinePV(devicePath string) error
+	VGChangeActivate(ctx context.Context, vgName string) error
+}
+
 // LVMActivationController activates discovered LVM volume groups.
 type LVMActivationController struct {
 	V1Alpha1Mode machineruntime.Mode
-	LVM          *lvm.LVM
+	LVM          LVMActivator
 
 	seenVolumes  map[string]struct{}
 	activatedVGs map[string]struct{}
@@ -44,6 +52,11 @@ func (ctrl *LVMActivationController) Inputs() []controller.Input {
 			Type:      block.DiscoveredVolumeType,
 			Kind:      controller.InputWeak,
 		},
+		{
+			Namespace: block.NamespaceName,
+			Type:      block.DiskType,
+			Kind:      controller.InputWeak,
+		},
 		{
 			Namespace: block.NamespaceName,
 			Type:      block.VolumeStatusType,
@@ -141,6 +154,26 @@ func (ctrl *LVMActivationController) Run(ctx context.Context, r controller.Runti
 			return fmt.Errorf("failed to list discovered volumes: %w", err)
 		}
 
+		disks, err := safe.ReaderListAll[*block.Disk](ctx, r)
+		if err != nil {
+			return fmt.Errorf("failed to list disks: %w", err)
+		}
+
+		mpathOf, pendingPaths := multipathPaths(disks)
+
+		// pathPVs lists, per multipath map disk, the PVs seen through its path devices.
+		pathPVs := map[string][]string{}
+
+		for dv := range discoveredVolumes.All() {
+			if dv.TypedSpec().Name != "lvm2-pv" {
+				continue
+			}
+
+			if mapID, ok := mpathOf[diskOf(dv)]; ok {
+				pathPVs[mapID] = append(pathPVs[mapID], dv.TypedSpec().DevPath)
+			}
+		}
+
 		var multiErr error
 
 		for dv := range discoveredVolumes.All() {
@@ -155,9 +188,34 @@ func (ctrl *LVMActivationController) Run(ctx context.Context, r controller.Runti
 				continue
 			}
 
+			// LVM must see the PV only through the multipath map, never through a path device.
+			if _, ok := mpathOf[diskOf(dv)]; ok {
+				continue
+			}
+
+			// Activating now would build the LVs on one path and keep multipathd from assembling the map.
+			if _, ok := pendingPaths[diskOf(dv)]; ok {
+				logger.Debug("waiting for multipath map before LVM volume activation", zap.String("device", dv.TypedSpec().DevPath))
+
+				continue
+			}
+
 			logger.Debug("checking device for LVM volume activation", zap.String("device", dv.TypedSpec().DevPath))
 
 			vgName, err := ctrl.checkVGNeedsActivation(ctx, dv.TypedSpec().DevPath)
+			if paths := pathPVs[diskOf(dv)]; err != nil && len(paths) > 0 {
+				// A path device scanned before multipathd assembled the map left its
+				// online record behind, so LVM refuses the map as a duplicate PV.
+				// pvscan never drops the record of a device that still exists, so drop it here.
+				for _, path := range paths {
+					if forgetErr := ctrl.LVM.ForgetOnlinePV(path); forgetErr != nil {
+						logger.Warn("failed to drop LVM online record of multipath path device", zap.String("device", path), zap.Error(forgetErr))
+					}
+				}
+
+				vgName, err = ctrl.checkVGNeedsActivation(ctx, dv.TypedSpec().DevPath)
+			}
+
 			if err != nil {
 				multiErr = multierror.Append(multiErr, err)
 
@@ -187,6 +245,55 @@ func (ctrl *LVMActivationController) Run(ctx context.Context, r controller.Runti
 	}
 }
 
+// multipathPaths returns the path disks of assembled multipath maps (path disk -> map disk), and
+// the disks that look like paths of a map multipathd has not assembled yet: SAN disks sharing a WWID.
+//
+//nolint:gocyclo
+func multipathPaths(disks safe.List[*block.Disk]) (mpathOf map[string]string, pending map[string]struct{}) {
+	mpathOf = map[string]string{}
+	byWWID := map[string][]string{}
+
+	for disk := range disks.All() {
+		spec := disk.TypedSpec()
+
+		if spec.DeviceMapperKind == "mpath" {
+			for _, path := range spec.SecondaryDisks {
+				mpathOf[path] = disk.Metadata().ID()
+			}
+		}
+
+		// Only SAN transports: disks without a VPD identifier (e.g. QEMU SCSI disks
+		// without a serial) get the same synthesized WWID without being multipath.
+		switch spec.Transport {
+		case "fc", "iscsi", "sas":
+			if spec.WWID != "" && spec.DeviceMapperName == "" {
+				byWWID[spec.WWID] = append(byWWID[spec.WWID], disk.Metadata().ID())
+			}
+		}
+	}
+
+	pending = map[string]struct{}{}
+
+	for _, ids := range byWWID {
+		if len(ids) < 2 {
+			continue
+		}
+
+		for _, id := range ids {
+			if _, assembled := mpathOf[id]; !assembled {
+				pending[id] = struct{}{}
+			}
+		}
+	}
+
+	return mpathOf, pending
+}
+
+// diskOf returns the disk a discovered volume belongs to: its parent for a partition, itself otherwise.
+func diskOf(dv *block.DiscoveredVolume) string {
+	return cmp.Or(dv.TypedSpec().Parent, dv.Metadata().ID())
+}
+
 // checkVGNeedsActivation returns VG name if auto-activation is needed.
 func (
```

**File**: `internal/app/machined/pkg/controllers/storage/lvm_activation_test.go` (added, +198/-0)
```diff
@@ -0,0 +1,198 @@
+// This Source Code Form is subject to the terms of the Mozilla Public
+// License, v. 2.0. If a copy of the MPL was not distributed with this
+// file, You can obtain one at http://mozilla.org/MPL/2.0/.
+
+package storage_test
+
+import (
+	"context"
+	"errors"
+	"slices"
+	"sync"
+	"testing"
+	"time"
+
+	"github.com/siderolabs/go-retry/retry"
+	"github.com/stretchr/testify/suite"
+
+	"github.com/siderolabs/talos/internal/app/machined/pkg/controllers/ctest"
+	storagectrl "github.com/siderolabs/talos/internal/app/machined/pkg/controllers/storage"
+	machineruntime "github.com/siderolabs/talos/internal/app/machined/pkg/runtime"
+	"github.com/siderolabs/talos/internal/pkg/lvm"
+	"github.com/siderolabs/talos/pkg/machinery/constants"
+	"github.com/siderolabs/talos/pkg/machinery/resources/block"
+	"github.com/siderolabs/talos/pkg/machinery/resources/v1alpha1"
+)
+
+// fakeActivator models a PV on multipath map dm-0 whose path device sdi was
+// scanned before the map existed: scanning dm-0 fails until sdi's online
+// record is dropped.
+type fakeActivator struct {
+	mu sync.Mutex
+
+	staleRecord bool
+	autoScans   []string
+	forgotten   []string
+	activated   []string
+}
+
+func (f *fakeActivator) PVScanAutoActivation(_ context.Context, devicePath string) (map[string]string, error) {
+	f.mu.Lock()
+	defer f.mu.Unlock()
+
+	f.autoScans = append(f.autoScans, devicePath)
+
+	if devicePath != "/dev/dm-0" {
+		return nil, nil
+	}
+
+	if f.staleRecord {
+		return nil, errors.New("duplicate PVID")
+	}
+
+	return map[string]string{lvm.UdevKeyVGNameComplete: "vg0"}, nil
+}
+
+func (f *fakeActivator) ForgetOnlinePV(devicePath string) error {
+	f.mu.Lock()
+	defer f.mu.Unlock()
+
+	f.forgotten = append(f.forgotten, devicePath)
+
+	if devicePath == "/dev/sdi" {
+		f.staleRecord = false
+	}
+
+	return nil
+}
+
+func (f *fakeActivator) VGChangeActivate(_ context.Context, vgName string) error {
+	f.mu.Lock()
+	defer f.mu.Unlock()
+
+	f.activated = append(f.activated, vgName)
+
+	return nil
+}
+
+type LVMActivationSuite struct {
+	ctest.DefaultSuite
+
+	lvm *fakeActivator
+}
+
+func (suite *LVMActivationSuite) SetupTest() {
+	suite.lvm.mu.Lock()
+	suite.lvm.staleRecord = true
+	suite.lvm.autoScans, suite.lvm.forgotten, suite.lvm.activated = nil, nil, nil
+	suite.lvm.mu.Unlock()
+
+	suite.DefaultSuite.SetupTest()
+}
+
+func (suite *LVMActivationSuite) createPV(id string) {
+	dv := block.NewDiscoveredVolume(block.NamespaceName, id)
+	dv.TypedSpec().Name = "lvm2-pv"
+	dv.TypedSpec().DevPath = "/dev/" + id
+
+	suite.Create(dv)
+}
+
+func (suite *LVMActivationSuite) createPathDisk(id string) {
+	disk := block.NewDisk(block.NamespaceName, id)
+	disk.TypedSpec().Transport = "fc"
+	disk.TypedSpec().WWID = "naa.600a098038314b"
+
+	suite.Create(disk)
+}
+
+func (suite *LVMActivationSuite) createMap() {
+	mpath := block.NewDisk(block.NamespaceName, "dm-0")
+	mpath.TypedSpec().DeviceMapperKind = "mpath"
+	mpath.TypedSpec().DeviceMapperName = "mpatha"
+	mpath.TypedSpec().SecondaryDisks = []string{"sdi", "sdj"}
+
+	suite.Create(mpath)
+	suite.createPV("dm-0")
+}
+
+func (suite *LVMActivationSuite) startController() {
+	meta := block.NewVolumeStatus(block.NamespaceName, constants.MetaPartitionLabel)
+	meta.TypedSpec().Phase = block.VolumePhaseReady
+	suite.Create(meta)
+
+	udevd := v1alpha1.NewService("udevd")
+	udevd.TypedSpec().Running = true
+	udevd.TypedSpec().Healthy = true
+	suite.Create(udevd)
+}
+
+func (suite *LVMActivationSuite) assertActivatedThroughMap() {
+	suite.AssertWithin(2*time.Second, 50*time.Millisecond, func() error {
+		suite.lvm.mu.Lock()
+		defer suite.lvm.mu.Unlock()
+
+		if !slices.Equal(suite.lvm.activated, []string{"vg0"}) {
+			return retry.ExpectedErrorf("vg0 not activated yet: %v", suite.lvm.activated)
+		}
+
+		return nil
+	})
+
+	suite.lvm.mu.Lock()
+	defer suite.lvm.mu.Unlock()
+
+	suite.Assert().NotContains(suite.lvm.autoScans, "/dev/sdi")
+	suite.Assert().NotContains(suite.lvm.autoScans, "/dev/sdj")
+	suite.Assert().ElementsMatch([]string{"/dev/sdi", "/dev/sdj"}, suite.lvm.forgotten)
+}
+
+func (suite *LVMActivationSuite) TestMultipathActivatesThroughMap() {
+	suite.createPathDisk("sdi")
+	suite.createPathDisk("sdj")
+	suite.createPV("sdi")
+	suite.createPV("sdj")
+	suite.createMap()
+	suite.startController()
+
+	suite.assertActivatedThroughMap()
+}
+
+func (suite *LVMActivationSuite) TestMultipathWaitsForMap() {
+	suite.createPathDisk("sdi")
+	suite.createPathDisk("sdj")
+	suite.createPV("sdi")
+	suite.createPV("sdj")
+	suite.startController()
+
+	// Let the controller see the paths, then check it left them alone.
+	time.Sleep(200 * time.Millisecond)
+
+	suite.lvm.mu.Lock()
+	suite.Assert().Empty(suite.lvm.autoScans)
+	suite.lvm.mu.Unlock()
+
+	suite.createMap()
+
+	suite.assertActivatedThroughMap()
+}
+
+func TestLVMActivationSuite(t *testing.T) {
+	t.Parallel()
+
+	activator := &fakeActivator{staleRecord: true}
+
+	s := &LVMActivationSuite{lvm: activator}
+
+	s.DefaultSuite = ctest.Def
```

**File**: `internal/pkg/lvm/activate.go` (modified, +25/-0)
```diff
@@ -8,6 +8,10 @@ import (
 	"context"
 	"fmt"
 	"strings"
+
+	"golang.org/x/sys/unix"
+
+	"github.com/siderolabs/talos/internal/pkg/lvm/internal/pvsonline"
 )
 
 // UdevKeyVGNameComplete is the udev key emitted by `pvscan ... --udevoutput`
@@ -48,12 +52,33 @@ func (lvm *LVM) PVScanAutoActivation(ctx context.Context, devicePath string) (ma
 		devicePath,
 	)
 	if err != nil {
+		// --udevoutput suppresses LVM's log messages, so the failure carries no
+		// reason. A plain `pvscan --cache` repeats the same online-file update
+		// with logging on, so its error says why (e.g. a duplicate PVID).
+		if _, diagErr := lvm.run(ctx, "pvscan", "--cache", devicePath); diagErr != nil {
+			err = diagErr
+		}
+
 		return nil, fmt.Errorf("pvscan %q: %w", devicePath, err)
 	}
 
 	return parseUdevOutput(out), nil
 }
 
+// ForgetOnlinePV removes the pvscan online record naming the device, the way
+// LVM does itself once a device is gone. pvscan keeps the record of a device
+// it has since started to filter out, such as a multipath path device under an
+// assembled map, and then rejects the map as a duplicate of that PV.
+func (lvm *LVM) ForgetOnlinePV(devicePath string) error {
+	var st unix.Stat_t
+
+	if err := unix.Stat(devicePath, &st); err != nil {
+		return fmt.Errorf("stat %q: %w", devicePath, err)
+	}
+
+	return pvsonline.Forget(pvsonline.Dir, unix.Major(st.Rdev), unix.Minor(st.Rdev))
+}
+
 // parseUdevOutput parses `KEY=VALUE` udev-style output into a map. Values may
 // be quoted with single or double quotes; quotes are stripped. Lines without
 // `=` are ignored.
```

**File**: `internal/pkg/lvm/activate_test.go` (added, +36/-0)
```diff
@@ -0,0 +1,36 @@
+// This Source Code Form is subject to the terms of the Mozilla Public
+// License, v. 2.0. If a copy of the MPL was not distributed with this
+// file, You can obtain one at http://mozilla.org/MPL/2.0/.
+
+package lvm_test
+
+import (
+	"os"
+	"path/filepath"
+	"testing"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+
+	"github.com/siderolabs/talos/internal/pkg/lvm"
+)
+
+func TestPVScanAutoActivationReportsSuppressedReason(t *testing.T) {
+	t.Parallel()
+
+	// Like LVM, the fake says nothing on stderr when --udevoutput is set.
+	script := filepath.Join(t.TempDir(), "lvm")
+	require.NoError(t, os.WriteFile(script, []byte(`#!/bin/sh
+case "$*" in
+*--udevoutput*) exit 5 ;;
+*) echo "PV /dev/dm-0 252:0 is duplicate for PVID abc on 8:128 /dev/sdi." >&2; exit 5 ;;
+esac
+`), 0o700))
+
+	l, err := lvm.New(lvm.WithLVMPath(script), lvm.WithSELinuxLabel(""))
+	require.NoError(t, err)
+
+	_, err = l.PVScanAutoActivation(t.Context(), "/dev/dm-0")
+	require.ErrorIs(t, err, lvm.ErrCommand)
+	assert.ErrorContains(t, err, "is duplicate for PVID abc on 8:128")
+}
```

**File**: `internal/pkg/lvm/errors.go` (modified, +14/-109)
```diff
@@ -7,9 +7,10 @@ package lvm
 import (
 	"errors"
 	"fmt"
-	"regexp"
 
 	"github.com/siderolabs/go-cmd/pkg/cmd"
+
+	"github.com/siderolabs/talos/internal/pkg/lvm/internal/lvmerrors"
 )
 
 // LVM exit codes, mirroring tools/errors.h in the upstream source.
@@ -24,93 +25,18 @@ const (
 	_                  = 5 // ECMD_FAILED        - every operational failure; handled in sentinelFor default branch
 )
 
-// Sentinel errors returned by the package. Callers should use errors.Is to
-// dispatch on these rather than parsing the underlying lvm output, which is
-// human-oriented and may change between LVM releases.
-//
-// The split between exit-code-derived sentinels (ErrInvalidCommand,
-// ErrInitFailed) and stderr-derived ones (ErrNotFound, ErrInUse, ...) is
-// driven by LVM2 itself: it collapses every operational failure into
-// ECMD_FAILED=5, so exit codes can only distinguish "programmer/environment
-// failure" from "the LVM rejected the operation". The actual reason has to
-// be recovered from the human-oriented stderr.
-var (
-	// ErrNotFound is returned when the target VG/LV/PV does not exist.
-	ErrNotFound = errors.New("lvm: resource not found")
-	// ErrInUse is returned when a PV is still claimed by a VG, or an LV
-	// has active holders / a mounted filesystem.
-	ErrInUse = errors.New("lvm: resource in use")
-	// ErrDevicePartitioned is returned when pvcreate is asked to initialize a
-	// whole disk that carries a partition table. The disk's partitions should
-	// be used as PVs instead.
-	ErrDevicePartitioned = errors.New("lvm: device is partitioned")
-	// ErrExists is returned when a create operation targets an object that
-	// already exists (VG/LV already present, device already a PV). Callers
-	// reconciling towards desired state can treat this as success.
-	ErrExists = errors.New("lvm: resource already exists")
-	// ErrNotEmpty is returned when a VG still contains logical volumes.
-	ErrNotEmpty = errors.New("lvm: resource not empty")
-	// ErrOpen is returned when the LV is open (mounted, snapshot origin,
-	// pool data/metadata, RAID sub-LV, etc).
-	ErrOpen = errors.New("lvm: logical volume is open")
-	// ErrInvalidCommand is returned when LVM rejected the command itself
-	// (unknown subcommand or invalid arguments). This indicates a Talos
-	// bug rather than an end-user condition.
-	ErrInvalidCommand = errors.New("lvm: invalid command")
-	// ErrInitFailed is returned when LVM could not initialize its
-	// environment (lock directory, config, ...). Operator action on the
-	// host may be required.
-	ErrInitFailed = errors.New("lvm: initialization failed")
-	// ErrCommand is returned for any non-zero exit that does not match a
-	// more specific sentinel.
-	ErrCommand = errors.New("lvm: command failed")
-)
-
-// stderr matchers below are derived from the upstream LVM2 source tree.
-// Each is annotated with the source file:line that emits the string
-// so future maintainers can re-validate against a new release. The patterns
-// are deliberately narrow - a false positive that misclassifies, say, a
-// transient I/O error as ErrNotFound would be worse than collapsing to
-// ErrCommand.
+// Sentinel errors returned by the package, defined in lvmerrors (see there
+// for what each means). Callers should use errors.Is to dispatch on these.
 var (
-	// vgremove: "Volume group \"%s\" still contains %u logical volume(s)"
-	//   lib/metadata/metadata.c:641
-	vgNotEmptyRE = regexp.MustCompile(`still contains \d+ logical volume`)
-
-	// pvremove: "PV %s is used by VG %s so please use vgreduce first."
-	//   tools/toollib.c:5218
-	// vgreduce: "Physical volume \"%s\" still in use"
-	//   lib/metadata/vg.c:724
-	pvInUseRE = regexp.MustCompile(`(is used by VG|still in use)`)
-
-	// pvcreate against a whole disk with a partition table:
-	//   "Cannot use %s: device is partitioned"
-	//   reason string: lib/cache/lvmcache.c (DEV_FILTERED_PARTITIONED branch)
-	//   flag set by:   lib/filters/filter-partitioned.c
-	devicePartitionedRE = regexp.MustCompile(`device is partitioned`)
-
-	// create-against-existing family (idempotent from a reconciler's view).
-	// Verified against the lvm2 source tree:
-	//   "A volume group called %s already exists."                       tools/vgcreate.c:93
-	//   "Logical volume %s already exists in Volume group %s."           tools/lvcreate.c:1585
-	//   "Physical volume '%s' is already in volume group '%s'"           tools/toollib.c:5177, lib/metadata/metadata.c:334
-	//   "Can't initialize PV '%s' without -ff."                          tools/toollib.c:5173
-	//   "Can't initialize physical volume \"%s\" of volume group ...     tools/toollib.c:5175
-	alreadyExistsRE = regexp.MustCompile(`(already exists|is already in volume group|Can't initialize (physical volume|PV) )`)
-
-	// lvremove path (lib/activate/activate.c:982,1006):
-	//   "Logical volume %s contains a filesystem in use."
-	//   "Logical volume %s in use."
-	// lvm_manip.c "Can't remove logical volume %s used by .
```

**File**: `internal/pkg/lvm/internal/lvmerrors/lvmerrors.go` (added, +121/-0)
```diff
@@ -0,0 +1,121 @@
+// This Source Code Form is subject to the terms of the Mozilla Public
+// License, v. 2.0. If a copy of the MPL was not distributed with this
+// file, You can obtain one at http://mozilla.org/MPL/2.0/.
+
+// Package lvmerrors classifies failed lvm commands into sentinel errors.
+package lvmerrors
+
+import (
+	"errors"
+	"regexp"
+)
+
+// Sentinel errors returned by the lvm package. Callers should use errors.Is to
+// dispatch on these rather than parsing the underlying lvm output, which is
+// human-oriented and may change between LVM releases.
+//
+// The split between exit-code-derived sentinels (ErrInvalidCommand,
+// ErrInitFailed) and stderr-derived ones (ErrNotFound, ErrInUse, ...) is
+// driven by LVM2 itself: it collapses every operational failure into
+// ECMD_FAILED=5, so exit codes can only distinguish "programmer/environment
+// failure" from "the LVM rejected the operation". The actual reason has to
+// be recovered from the human-oriented stderr.
+var (
+	// ErrNotFound is returned when the target VG/LV/PV does not exist.
+	ErrNotFound = errors.New("lvm: resource not found")
+	// ErrInUse is returned when a PV is still claimed by a VG, or an LV
+	// has active holders / a mounted filesystem.
+	ErrInUse = errors.New("lvm: resource in use")
+	// ErrDevicePartitioned is returned when pvcreate is asked to initialize a
+	// whole disk that carries a partition table. The disk's partitions should
+	// be used as PVs instead.
+	ErrDevicePartitioned = errors.New("lvm: device is partitioned")
+	// ErrExists is returned when a create operation targets an object that
+	// already exists (VG/LV already present, device already a PV). Callers
+	// reconciling towards desired state can treat this as success.
+	ErrExists = errors.New("lvm: resource already exists")
+	// ErrNotEmpty is returned when a VG still contains logical volumes.
+	ErrNotEmpty = errors.New("lvm: resource not empty")
+	// ErrOpen is returned when the LV is open (mounted, snapshot origin,
+	// pool data/metadata, RAID sub-LV, etc).
+	ErrOpen = errors.New("lvm: logical volume is open")
+	// ErrInvalidCommand is returned when LVM rejected the command itself
+	// (unknown subcommand or invalid arguments). This indicates a Talos
+	// bug rather than an end-user condition.
+	ErrInvalidCommand = errors.New("lvm: invalid command")
+	// ErrInitFailed is returned when LVM could not initialize its
+	// environment (lock directory, config, ...). Operator action on the
+	// host may be required.
+	ErrInitFailed = errors.New("lvm: initialization failed")
+	// ErrCommand is returned for any non-zero exit that does not match a
+	// more specific sentinel.
+	ErrCommand = errors.New("lvm: command failed")
+)
+
+// stderr matchers below are derived from the upstream LVM2 source tree.
+// Each is annotated with the source file:line that emits the string
+// so future maintainers can re-validate against a new release. The patterns
+// are deliberately narrow - a false positive that misclassifies, say, a
+// transient I/O error as ErrNotFound would be worse than collapsing to
+// ErrCommand.
+var (
+	// vgremove: "Volume group \"%s\" still contains %u logical volume(s)"
+	//   lib/metadata/metadata.c:641
+	vgNotEmptyRE = regexp.MustCompile(`still contains \d+ logical volume`)
+
+	// pvremove: "PV %s is used by VG %s so please use vgreduce first."
+	//   tools/toollib.c:5218
+	// vgreduce: "Physical volume \"%s\" still in use"
+	//   lib/metadata/vg.c:724
+	pvInUseRE = regexp.MustCompile(`(is used by VG|still in use)`)
+
+	// pvcreate against a whole disk with a partition table:
+	//   "Cannot use %s: device is partitioned"
+	//   reason string: lib/cache/lvmcache.c (DEV_FILTERED_PARTITIONED branch)
+	//   flag set by:   lib/filters/filter-partitioned.c
+	devicePartitionedRE = regexp.MustCompile(`device is partitioned`)
+
+	// create-against-existing family (idempotent from a reconciler's view).
+	// Verified against the lvm2 source tree:
+	//   "A volume group called %s already exists."                       tools/vgcreate.c:93
+	//   "Logical volume %s already exists in Volume group %s."           tools/lvcreate.c:1585
+	//   "Physical volume '%s' is already in volume group '%s'"           tools/toollib.c:5177, lib/metadata/metadata.c:334
+	//   "Can't initialize PV '%s' without -ff."                          tools/toollib.c:5173
+	//   "Can't initialize physical volume \"%s\" of volume group ...     tools/toollib.c:5175
+	alreadyExistsRE = regexp.MustCompile(`(already exists|is already in volume group|Can't initialize (physical volume|PV) )`)
+
+	// lvremove path (lib/activate/activate.c:982,1006):
+	//   "Logical volume %s contains a filesystem in use."
+	//   "Logical volume %s in use."
+	// lvm_manip.c "Can't remove logical volume %s used by ..." family
+	//   (snapshot/external origin/mirror/RAID/pool/locked) - these are LV
+	//   open in the sense that another LVM object is holding it.
+	lvOpenRE = regexp.MustCompile(`(contains a fi
```

**File**: `internal/pkg/lvm/internal/lvmerrors/lvmerrors_test.go` (renamed, +14/-12)
```diff
@@ -2,14 +2,16 @@
 // License, v. 2.0. If a copy of the MPL was not distributed with this
 // file, You can obtain one at http://mozilla.org/MPL/2.0/.
 
-package lvm
+package lvmerrors_test
 
 import (
 	"errors"
 	"testing"
+
+	"github.com/siderolabs/talos/internal/pkg/lvm/internal/lvmerrors"
 )
 
-func TestMatchStderr(t *testing.T) {
+func TestMatch(t *testing.T) {
 	for _, test := range []struct {
 		name string
 		out  string
@@ -18,42 +20,42 @@ func TestMatchStderr(t *testing.T) {
 		{
 			name: "device partitioned",
 			out:  "  Cannot use /dev/vda: device is partitioned",
-			want: ErrDevicePartitioned,
+			want: lvmerrors.ErrDevicePartitioned,
 		},
 		{
 			name: "vg already exists",
 			out:  "  A volume group called vg-pool already exists.",
-			want: ErrExists,
+			want: lvmerrors.ErrExists,
 		},
 		{
 			name: "lv already exists",
 			out:  "  Logical volume lv-data already exists in Volume group vg-pool.",
-			want: ErrExists,
+			want: lvmerrors.ErrExists,
 		},
 		{
 			name: "pv already in vg",
 			out:  "  Physical volume '/dev/sda1' is already in volume group 'vg-pool'",
-			want: ErrExists,
+			want: lvmerrors.ErrExists,
 		},
 		{
 			name: "pv already initialized",
 			out:  "  Can't initialize PV '/dev/sda1' without -ff.",
-			want: ErrExists,
+			want: lvmerrors.ErrExists,
 		},
 		{
 			name: "vg not empty",
 			out:  `Volume group "vg0" still contains 2 logical volume(s)`,
-			want: ErrNotEmpty,
+			want: lvmerrors.ErrNotEmpty,
 		},
 		{
 			name: "pv in use",
 			out:  "PV /dev/sda1 is used by VG vg0 so please use vgreduce first.",
-			want: ErrInUse,
+			want: lvmerrors.ErrInUse,
 		},
 		{
 			name: "not found",
 			out:  `Volume group "vg0" not found`,
-			want: ErrNotFound,
+			want: lvmerrors.ErrNotFound,
 		},
 		{
 			name: "unmatched",
@@ -62,9 +64,9 @@ func TestMatchStderr(t *testing.T) {
 		},
 	} {
 		t.Run(test.name, func(t *testing.T) {
-			got := matchStderr([]byte(test.out))
+			got := lvmerrors.Match([]byte(test.out))
 			if !errors.Is(got, test.want) {
-				t.Fatalf("matchStderr(%q) = %v, want %v", test.out, got, test.want)
+				t.Fatalf("Match(%q) = %v, want %v", test.out, got, test.want)
 			}
 		})
 	}
```

**File**: `internal/pkg/lvm/internal/pvsonline/pvsonline.go` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+// This Source Code Form is subject to the terms of the Mozilla Public
+// License, v. 2.0. If a copy of the MPL was not distributed with this
+// file, You can obtain one at http://mozilla.org/MPL/2.0/.
+
+// Package pvsonline manages the PV online records `pvscan --cache` keeps.
+package pvsonline
+
+import (
+	"errors"
+	"fmt"
+	"io/fs"
+	"os"
+	"path/filepath"
+	"strings"
+)
+
+// Dir is where `pvscan --cache` records each PV it has seen, one file per
+// PVID whose first line is the device's major:minor. See lvmautoactivation(7).
+const Dir = "/run/lvm/pvs_online"
+
+// Forget removes every record in dir naming the device major:minor, as LVM
+// itself does once a device is gone.
+func Forget(dir string, major, minor uint32) error {
+	entries, err := os.ReadDir(dir)
+	if errors.Is(err, fs.ErrNotExist) {
+		return nil
+	}
+
+	if err != nil {
+		return err
+	}
+
+	devno := fmt.Sprintf("%d:%d", major, minor)
+
+	for _, entry := range entries {
+		path := filepath.Join(dir, entry.Name())
+
+		data, err := os.ReadFile(path)
+		if err != nil {
+			continue
+		}
+
+		if first, _, _ := strings.Cut(string(data), "\n"); first != devno {
+			continue
+		}
+
+		if err = os.Remove(path); err != nil && !errors.Is(err, fs.ErrNotExist) {
+			return err
+		}
+	}
+
+	return nil
+}
```

---

### Incident Patch 2: `f952c9da` (2026-12-13)
**Commit Message**: fix: redact cloud-init seed digests in CloudInitStatus

CloudInitSpec and VirtualMachineSpec redact the seed contents, while
CloudInitStatus, which is not sensitive, served inputDigest and the
ISO digest in full. Both digests derive from those same contents.

Mark CloudInitStatus sensitive and redactable, redacting inputDigest
and digest; its other fields stay readable in the redacted form.

Signed-off-by: Mateusz Urbanek <[REDACTED_EMAIL]>

**File**: `pkg/machinery/resources/hypervisor/cloud_init.go` (modified, +7/-4)
```diff
@@ -101,6 +101,7 @@ type CloudInitStatus = typed.Resource[CloudInitStatusSpec, CloudInitStatusExtens
 // CloudInitStatusSpec never contains the raw guest seed.
 //
 //gotagsrewrite:gen
+//redactgen:gen
 type CloudInitStatusSpec struct {
 	VirtualMachine string `yaml:"virtualMachine" protobuf:"1"`
 	Pool           string `yaml:"pool" protobuf:"2"`
@@ -109,9 +110,9 @@ type CloudInitStatusSpec struct {
 	// Path and VolumeID pin the backing identity and prevent stale readiness across remounts.
 	Path               string         `yaml:"path,omitempty" protobuf:"4"`
 	VolumeID           string         `yaml:"volumeID,omitempty" protobuf:"5"`
-	Digest             string         `yaml:"digest,omitempty" protobuf:"6"`
+	Digest             string         `yaml:"digest,omitempty" protobuf:"6" redact:"replace"`
 	SizeBytes          uint64         `yaml:"sizeBytes" protobuf:"7"`
-	InputDigest        string         `yaml:"inputDigest" protobuf:"8"`
+	InputDigest        string         `yaml:"inputDigest" protobuf:"8" redact:"replace"`
 	ObservedGeneration string         `yaml:"observedGeneration,omitempty" protobuf:"9"`
 	Phase              CloudInitPhase `yaml:"phase" protobuf:"10"`
 	Error              string         `yaml:"error,omitempty" protobuf:"11"`
@@ -125,14 +126,15 @@ func NewCloudInitStatus(namespace resource.Namespace, id resource.ID) *CloudInit
 	)
 }
 
-// CloudInitStatusExtension defines a status containing no raw guest secrets.
+// CloudInitStatusExtension defines the sensitive seed status, readable in the redacted form.
 type CloudInitStatusExtension struct{}
 
 // ResourceDefinition implements meta.ResourceDefinitionProvider.
 func (CloudInitStatusExtension) ResourceDefinition() meta.ResourceDefinitionSpec {
 	return meta.ResourceDefinitionSpec{
 		Type:             CloudInitStatusType,
 		DefaultNamespace: NamespaceName,
+		Sensitivity:      meta.Sensitive,
 		PrintColumns: []meta.PrintColumn{
 			{
 				Name:     "Phase",
@@ -153,6 +155,7 @@ func init() {
 		panic(err)
 	}
 
-	// the spec is sensitive, but it is safe to be read in the redacted form
+	// the specs are sensitive, but they are safe to be read in the redacted form
 	redactable.Register[CloudInitSpecSpec, CloudInitSpecExtension]()
+	redactable.Register[CloudInitStatusSpec, CloudInitStatusExtension]()
 }
```

**File**: `pkg/machinery/resources/hypervisor/cloud_init_test.go` (modified, +21/-0)
```diff
@@ -52,3 +52,24 @@ func TestCloudInitSecretRedactionAndIdentity(t *testing.T) {
 	require.Equal(t, "secret", seed.TypedSpec().UserData)
 	require.NotEmpty(t, hypervisor.CloudInitStatusID("guest", *seed.TypedSpec()))
 }
+
+func TestCloudInitStatusDigestsRedacted(t *testing.T) {
+	status := hypervisor.NewCloudInitStatus(hypervisor.NamespaceName, "guest@id")
+	*status.TypedSpec() = hypervisor.CloudInitStatusSpec{
+		VirtualMachine: "guest",
+		Pool:           "images",
+		Name:           "cloud-init-id.iso",
+		Digest:         "sha256:iso",
+		InputDigest:    "sha256:input",
+		Phase:          hypervisor.CloudInitPhaseReady,
+	}
+
+	require.True(t, status.TypedSpec().HasSecrets(*status.Metadata()))
+
+	redacted := redactable.Redact(*status.TypedSpec(), *status.Metadata())
+	require.Equal(t, constants.Redacted, redacted.Digest)
+	require.Equal(t, constants.Redacted, redacted.InputDigest)
+	require.Equal(t, "cloud-init-id.iso", redacted.Name)
+	require.Equal(t, hypervisor.CloudInitPhaseReady, redacted.Phase)
+	require.Equal(t, "sha256:input", status.TypedSpec().InputDigest)
+}
```

**File**: `pkg/machinery/resources/hypervisor/redact.generated.go` (modified, +35/-0)
```diff
@@ -15,6 +15,7 @@ import (
 
 var (
 	_ redactable.Spec = &CloudInitSpecSpec{}
+	_ redactable.Spec = &CloudInitStatusSpec{}
 	_ redactable.Spec = &VirtualMachineSpecSpec{}
 )
 
@@ -28,6 +29,16 @@ func (spec *CloudInitSpecSpec) RedactSecrets(resource.Metadata) {
 	redactCloudInitSpecSpec(spec)
 }
 
+// HasSecrets implements redactable.Spec interface.
+func (spec *CloudInitStatusSpec) HasSecrets(resource.Metadata) bool {
+	return hasSecretsCloudInitStatusSpec(spec)
+}
+
+// RedactSecrets implements redactable.Spec interface.
+func (spec *CloudInitStatusSpec) RedactSecrets(resource.Metadata) {
+	redactCloudInitStatusSpec(spec)
+}
+
 // HasSecrets implements redactable.Spec interface.
 func (spec *VirtualMachineSpecSpec) HasSecrets(resource.Metadata) bool {
 	return hasSecretsVirtualMachineSpecSpec(spec)
@@ -70,6 +81,30 @@ func redactCloudInitSpecSpec(spec *CloudInitSpecSpec) {
 	}
 }
 
+// hasSecretsCloudInitStatusSpec checks if CloudInitStatusSpec carries any sensitive value.
+func hasSecretsCloudInitStatusSpec(spec *CloudInitStatusSpec) bool {
+	if spec.Digest != "" {
+		return true
+	}
+
+	if spec.InputDigest != "" {
+		return true
+	}
+
+	return false
+}
+
+// redactCloudInitStatusSpec redacts sensitive values in CloudInitStatusSpec in place.
+func redactCloudInitStatusSpec(spec *CloudInitStatusSpec) {
+	if spec.Digest != "" {
+		spec.Digest = constants.Redacted
+	}
+
+	if spec.InputDigest != "" {
+		spec.InputDigest = constants.Redacted
+	}
+}
+
 // hasSecretsVirtualMachineSpecSpec checks if VirtualMachineSpecSpec carries any sensitive value.
 func hasSecretsVirtualMachineSpecSpec(spec *VirtualMachineSpecSpec) bool {
 	if spec.CloudInit != nil && hasSecretsVirtualMachineCloudInitSpec(spec.CloudInit) {
```

**File**: `pkg/machinery/resources/testdata/redaction_readable.txt` (modified, +7/-0)
```diff
@@ -21,6 +21,13 @@ BGPInstanceConfigs.net.talos.dev BGPInstanceConfigSpec.ImportRoutes[].BGPInstanc
 BGPInstanceConfigs.net.talos.dev BGPInstanceConfigSpec.Neighbors[].Link
 BGPInstanceConfigs.net.talos.dev BGPInstanceConfigSpec.VRF
 CloudInitSpecs.hypervisor.talos.dev CloudInitSpecSpec.Pool
+CloudInitStatuses.hypervisor.talos.dev CloudInitStatusSpec.Error
+CloudInitStatuses.hypervisor.talos.dev CloudInitStatusSpec.Name
+CloudInitStatuses.hypervisor.talos.dev CloudInitStatusSpec.ObservedGeneration
+CloudInitStatuses.hypervisor.talos.dev CloudInitStatusSpec.Path
+CloudInitStatuses.hypervisor.talos.dev CloudInitStatusSpec.Pool
+CloudInitStatuses.hypervisor.talos.dev CloudInitStatusSpec.VirtualMachine
+CloudInitStatuses.hypervisor.talos.dev CloudInitStatusSpec.VolumeID
 ContainerInstanceSpecs.containers.talos.dev ContainerInstanceSpecSpec.ContainerID
 ContainerInstanceSpecs.containers.talos.dev ContainerInstanceSpecSpec.Devices[].Destination
 ContainerInstanceSpecs.containers.talos.dev ContainerInstanceSpecSpec.Devices[].Kind
```

---

### Incident Patch 3: `e07623f6` (2026-12-11)
**Commit Message**: fix: publish all accepted Kubernetes CAs in kube-root-ca.crt

kube-controller-manager's --root-ca-file pointed at the issuing CA only,
so the pods never trusted both the old and the new CA while the Kubernetes
CA was being rotated.

Render a separate bundle of all accepted CAs and use it as the root CA file,
while still signing with the single issuing CA.

Signed-off-by: Andrey Smirnov <[REDACTED_EMAIL]>

**File**: `hack/release.toml` (modified, +7/-0)
```diff
@@ -32,6 +32,13 @@ Talos is built with Go 1.27.5.
         description = """\
 `trustd` now listens on the node addresses and `127.0.0.1` instead of all addresses. It reacts to node address changes.
 The SideroLink address and the Kubernetes pod and service addresses are excluded.
+"""
+
+    [notes.20_kube_root_ca_bundle]
+        title = "Kubernetes Root CA Bundle"
+        description = """\
+The `kube-root-ca.crt` ConfigMap (mounted into every pod as `ca.crt`) now contains all accepted Kubernetes CAs instead of just the issuing CA.
+This allows the pods to trust both the old and the new CA while the Kubernetes CA is being rotated.
 """
 
 [make_deps]
```

**File**: `internal/app/machined/pkg/controllers/k8s/control_plane_final.go` (modified, +1/-1)
```diff
@@ -321,7 +321,7 @@ func NewControlPlaneControllerManagerFinalController() *ControlPlaneControllerMa
 					"authentication-kubeconfig":        {filepath.Join(constants.KubernetesControllerManagerSecretsDir, "kubeconfig")},
 					"authorization-kubeconfig":         {filepath.Join(constants.KubernetesControllerManagerSecretsDir, "kubeconfig")},
 					"leader-elect":                     {"true"},
-					"root-ca-file":                     {filepath.Join(constants.KubernetesControllerManagerSecretsDir, "ca.crt")},
+					"root-ca-file":                     {filepath.Join(constants.KubernetesControllerManagerSecretsDir, "ca-bundle.crt")},
 					"service-account-private-key-file": {filepath.Join(constants.KubernetesControllerManagerSecretsDir, "service-account.key")},
 					"profiling":                        {"false"},
 					"terminated-pod-gc-threshold":      {"100"},
```

**File**: `internal/app/machined/pkg/controllers/k8s/control_plane_final_test.go` (modified, +8/-7)
```diff
@@ -276,6 +276,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 	secretsDir := constants.KubernetesControllerManagerSecretsDir
 	kubeconfigPath := filepath.Join(secretsDir, "kubeconfig")
 	caCrtPath := filepath.Join(secretsDir, "ca.crt")
+	caBundlePath := filepath.Join(secretsDir, "ca-bundle.crt")
 	caKeyPath := filepath.Join(secretsDir, "ca.key")
 	saKeyPath := filepath.Join(secretsDir, "service-account.key")
 
@@ -328,7 +329,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 					"--leader-elect=true",
 					"--node-cidr-mask-size-ipv4=24",
 					"--profiling=false",
-					"--root-ca-file=" + caCrtPath,
+					"--root-ca-file=" + caBundlePath,
 					"--service-account-private-key-file=" + saKeyPath,
 					"--service-cluster-ip-range=10.96.0.0/12",
 					"--terminated-pod-gc-threshold=100",
@@ -365,7 +366,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 					"--leader-elect=true",
 					"--node-cidr-mask-size-ipv4=25",
 					"--profiling=false",
-					"--root-ca-file=" + caCrtPath,
+					"--root-ca-file=" + caBundlePath,
 					"--service-account-private-key-file=" + saKeyPath,
 					"--service-cluster-ip-range=10.96.0.0/12",
 					"--terminated-pod-gc-threshold=100",
@@ -402,7 +403,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 					"--leader-elect=true",
 					"--node-cidr-mask-size-ipv6=64",
 					"--profiling=false",
-					"--root-ca-file=" + caCrtPath,
+					"--root-ca-file=" + caBundlePath,
 					"--service-account-private-key-file=" + saKeyPath,
 					"--service-cluster-ip-range=fd00:1::/108",
 					"--terminated-pod-gc-threshold=100",
@@ -441,7 +442,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 					"--leader-elect=true",
 					"--node-cidr-mask-size-ipv4=24",
 					"--profiling=false",
-					"--root-ca-file=" + caCrtPath,
+					"--root-ca-file=" + caBundlePath,
 					"--service-account-private-key-file=" + saKeyPath,
 					"--service-cluster-ip-range=10.96.0.0/12",
 					"--terminated-pod-gc-threshold=100",
@@ -479,7 +480,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 					"--leader-elect=true",
 					"--node-cidr-mask-size-ipv4=24",
 					"--profiling=false",
-					"--root-ca-file=" + caCrtPath,
+					"--root-ca-file=" + caBundlePath,
 					"--service-account-private-key-file=" + saKeyPath,
 					"--service-cluster-ip-range=10.96.0.0/12",
 					"--terminated-pod-gc-threshold=100",
@@ -522,7 +523,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 					"--node-cidr-mask-size-ipv4=24",
 					"--node-cidr-mask-size-ipv6=64",
 					"--profiling=false",
-					"--root-ca-file=" + caCrtPath,
+					"--root-ca-file=" + caBundlePath,
 					"--service-account-private-key-file=" + saKeyPath,
 					"--service-cluster-ip-range=10.96.0.0/12,fd00:1::/108",
 					"--terminated-pod-gc-threshold=100",
@@ -584,7 +585,7 @@ func (suite *ControlPlaneControllerManagerFinalSuite) TestTransform() {
 					"--leader-elect=true",
 					"--node-cidr-mask-size-ipv4=24",
 					"--profiling=false",
-					"--root-ca-file=" + caCrtPath,
+					"--root-ca-file=" + caBundlePath,
 					"--service-account-private-key-file=" + saKeyPath,
 					"--service-cluster-ip-range=10.96.0.0/12",
 					"--terminated-pod-gc-threshold=50",
```

**File**: `internal/app/machined/pkg/controllers/k8s/render_secrets_static_pod.go` (modified, +10/-0)
```diff
@@ -277,6 +277,16 @@ func (ctrl *RenderSecretsStaticPodController) Run(ctx context.Context, r control
 						certFilename: "ca.crt",
 						keyFilename:  "ca.key",
 					},
+					{
+						// the bundle of all accepted CAs is published to the workloads (as kube-root-ca.crt ConfigMap),
+						// so that the pods trust both old and new CAs while the CA is being rotated
+						getter: func() *x509.PEMEncodedCertificateAndKey {
+							return &x509.PEMEncodedCertificateAndKey{
+								Crt: pemutils.JoinCertificates(rootK8sSecrets.AcceptedCAs),
+							}
+						},
+						certFilename: "ca-bundle.crt",
+					},
 					{
 						getter: func() *x509.PEMEncodedCertificateAndKey {
 							return &x509.PEMEncodedCertificateAndKey{
```

#### Recent Merged Pull Requests:
- **PR #15284** (2026-12-14): docs: expand the release documentation (@smira)
- **PR #15272** (2026-12-14): fix: redact cloud-init seed digests in CloudInitStatus (@shanduur)
- **PR #15268** (closed): fix: take the system disk from the META volume (@BearsBeetsBSG)
- **PR #15264** (2026-12-11): fix: pass hydrophone config to the log client to fix progress output (@smira)
- **PR #15263** (2026-12-14): test: split off k8s/etcd CA rotation to a separate pipeline (@smira)
- **PR #15262** (2026-12-14): fix: publish all accepted Kubernetes CAs in kube-root-ca.crt (@smira)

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

## X. activate LVM on multipath maps, not path devices

**RULE**:
When implementing operations in `internal/app/machined/pkg/controllers/storage/lvm_activation.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in siderolabs/talos. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1962b974`: activate LVM on multipath maps, not path devices. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/app/machined/pkg/controllers/storage/lvm_activation.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"cmp"
// LVMActivator is the activation controller's LVM subset.
type LVMActivator interface {
	PVScanAutoActivation(ctx context.Context, devicePath string) (map[string]string, error)
	ForgetOnlinePV(devicePath string) error
	VGChangeActivate(ctx context.Context, vgName string) error
}

	LVM          LVMActivator
		{
			Namespace: block.NamespaceName,
			Type:      block.DiskType,
			Kind:      controller.InputWeak,
		},
		disks, err := safe.ReaderListAll[*block.Disk](ctx, r)
		if err != nil {
			return fmt.Errorf("failed to list disks: %w", err)
		}

		mpathOf, pendingPaths := multipathPaths(disks)

		// pathPVs lists, per multipath map disk, the PVs seen through its path devices.
		pathPVs := map[string][]string{}

		for dv := range discoveredVolumes.All() {
			if dv.TypedSpec().Name != "lvm2-pv" {
				continue
			}

			if mapID, ok := mpathOf[diskOf(dv)]; ok {
				pathPVs[mapID] = append(pathPVs[mapID], dv.TypedSpec().DevPath)
			}
		}

			// LVM must see the PV only through the multipath map, never through a path device.
			if _, ok := mpathOf[diskOf(dv)]; ok {
				continue
			}

			// Activating now would build the LVs on one path and keep multipathd from assembling the map.

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	LVM          *lvm.LVM
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1962b974` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
