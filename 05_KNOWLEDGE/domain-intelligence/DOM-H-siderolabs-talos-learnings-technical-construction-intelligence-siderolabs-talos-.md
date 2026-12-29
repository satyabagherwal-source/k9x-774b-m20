# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: siderolabs-talos-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "siderolabs-talos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T11:29:27.888Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-siderolabs-talos-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [siderolabs-talos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T11:29:27.888Z`  
> **Learning ID**: `LEARN-EVO-siderolabs-talos-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from siderolabs-talos-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/siderolabs-talos-learnings.md`  
> **Source**: github ([https://github.com/siderolabs/talos](https://github.com/siderolabs/talos))  
> **Source Version**: `38411def`  
> **License**: MPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T11:29:13.579Z  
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
> **Harvest Timestamp**: 2026-12-29T11:29:13.400Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `siderolabs/talos`
- **Description**: Talos Linux is a secure, immutable, minimal OS for Kubernetes, virtual machines, and containers.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 11799 stars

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

### Core Architecture Module: `internal/app/machined/pkg/controllers/containers/probe/loop.go`
```
// This Source Code Form is subject to the terms of the Mozilla Public
// License, v. 2.0. If a copy of the MPL was not distributed with this
// file, You can obtain one at http://mozilla.org/MPL/2.0/.

package probe

import (
	"context"
	"time"

	"github.com/siderolabs/talos/pkg/machinery/resources/containers"
)

// RunLoop runs probe on the health check's schedule until ctx is canceled.
//
// report gets healthy=true after every passing check, and healthy=false once FailureThreshold
// consecutive checks have failed. Interval runs from the end of one check to the start of the next.
func RunLoop(
	ctx context.Context, healthCheck containers.ContainerHealthCheckSpec, waitInitialDelay bool, probe Probe, report func(healthy bool, message string),
) {
	if waitInitialDelay {
		select {
		case <-ctx.Done():
			return
		case <-time.After(healthCheck.InitialDelay):
		}
	}

	// Rearmed after every check.
	timer := time.NewTimer(healthCheck.Interval)
	defer timer.Stop()

	var failures uint32

	for {
		checkCtx, checkCancel := context.WithTimeout(ctx, healthCheck.Timeout)
		err := probe(checkCtx)

		checkCancel()

		if ctx.Err() != nil {
			return
		}

		failures = applyThreshold(err, failures, healthCheck.FailureThreshold, report)

		timer.Reset(healthCheck.Interval)

		select {
		case <-ctx.Done():
			return
		case <-timer.C:
		}
	}
}

// applyThreshold reports the outcome of one check and returns the consecutive failures after it.
func applyThreshold(err error, failures, threshold uint32, report func(healthy bool, message string)) uint32 {
	if err == nil {
		report(true, "")

		return 0
	}

	failures++

	if failures >= threshold {
		report(false, err.Error())
	}

	return failures
}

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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #15430** (2026-12-28): **fix: limit registry auth token response size**
  *Symptoms*: Registries can point us towards an arbitrary token server. This adds a separate client for registry authorization to limit incoming body sizes. Capped at 256kb, which at the time of writing, should be more than sufficient. 

- **Issue #15424** (2026-12-28): **fix: be more defensive about container probe responses**
  *Symptoms*: The health check probes read responses from the probed container, which is untrusted. Limit how much of the response body/headers they now accept for both HTTP and gRPC. 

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

### Incident Patch 1: `78e4f8cc` (2026-12-28)
**Commit Message**: fix: be more defensive about container probe responses

The health check probes read responses from the probed container, which
is untrusted. Limit how much of the response body/headers they now
accept for both HTTP and gRPC.

Signed-off-by: Kendall Tauser <[REDACTED_EMAIL]>

**File**: `internal/app/machined/pkg/controllers/containers/probe/probe.go` (modified, +10/-3)
```diff
@@ -21,6 +21,7 @@ import (
 	healthpb "google.golang.org/grpc/health/grpc_health_v1"
 
 	"github.com/siderolabs/talos/internal/pkg/cgroup"
+	"github.com/siderolabs/talos/pkg/httpdefaults"
 	"github.com/siderolabs/talos/pkg/machinery/config/config"
 	"github.com/siderolabs/talos/pkg/machinery/constants"
 	"github.com/siderolabs/talos/pkg/machinery/resources/containers"
@@ -32,6 +33,9 @@ import (
 // so loopback is the one address that is reachable in every mode.
 const probeHost = "127.0.0.1"
 
+// maxResponseBytes caps how much of a response is read: an HTTP body, or a gRPC message.
+const maxResponseBytes = 4096
+
 // Target identifies the container execution to probe, and how.
 //
 // It is comparable: a change to any field means the running probe no longer matches.
@@ -207,7 +211,8 @@ func newHTTPProbe(dial ContextDialer, url string) Probe {
 			DialContext: func(ctx context.Context, _, address string) (net.Conn, error) {
 				return dial(ctx, address)
 			},
-			DisableKeepAlives: true,
+			DisableKeepAlives:      true,
+			MaxResponseHeaderBytes: httpdefaults.MaxResponseHeaderBytes,
 		},
 		// A redirect already counts as a pass, and following it could leave the container.
 		CheckRedirect: func(*http.Request, []*http.Request) error {
@@ -228,10 +233,10 @@ func newHTTPProbe(dial ContextDialer, url string) Probe {
 
 		defer resp.Body.Close() //nolint:errcheck
 
-		io.Copy(io.Discard, io.LimitReader(resp.Body, 4096)) //nolint:errcheck
+		io.Copy(io.Discard, io.LimitReader(resp.Body, maxResponseBytes)) //nolint:errcheck
 
 		if resp.StatusCode < http.StatusOK || resp.StatusCode >= http.StatusBadRequest {
-			return fmt.Errorf("unexpected HTTP status %s", resp.Status)
+			return fmt.Errorf("unexpected HTTP status %d %s", resp.StatusCode, http.StatusText(resp.StatusCode))
 		}
 
 		return nil
@@ -244,6 +249,8 @@ func probeGRPC(ctx context.Context, dial ContextDialer, address, service string)
 	conn, err := grpc.NewClient("passthrough:///"+address,
 		grpc.WithTransportCredentials(insecure.NewCredentials()),
 		grpc.WithContextDialer(dial),
+		grpc.WithMaxHeaderListSize(httpdefaults.MaxResponseHeaderBytes),
+		grpc.WithDefaultCallOptions(grpc.MaxCallRecvMsgSize(maxResponseBytes)),
 	)
 	if err != nil {
 		return err
```

**File**: `internal/app/machined/pkg/controllers/containers/probe/probe_test.go` (modified, +97/-0)
```diff
@@ -6,6 +6,7 @@ package probe_test
 
 import (
 	"context"
+	"encoding/binary"
 	"fmt"
 	"math"
 	"net"
@@ -29,9 +30,12 @@ import (
 	"google.golang.org/grpc"
 	"google.golang.org/grpc/health"
 	healthpb "google.golang.org/grpc/health/grpc_health_v1"
+	"google.golang.org/protobuf/encoding/protowire"
+	"google.golang.org/protobuf/proto"
 
 	"github.com/siderolabs/talos/internal/app/machined/pkg/controllers/containers/probe"
 	"github.com/siderolabs/talos/internal/pkg/testport"
+	"github.com/siderolabs/talos/pkg/httpdefaults"
 	"github.com/siderolabs/talos/pkg/machinery/config/config"
 	"github.com/siderolabs/talos/pkg/machinery/resources/containers"
 )
@@ -131,6 +135,25 @@ func TestProbeHTTP(t *testing.T) {
 	}), syscall.ECONNREFUSED)
 }
 
+// TestProbeHTTPHeaderLimit covers a container answering with huge headers: the check fails, rather
+// than machined buffering them.
+func TestProbeHTTPHeaderLimit(t *testing.T) {
+	t.Parallel()
+
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
+		w.Header().Set("X-Huge", strings.Repeat("a", 2*httpdefaults.MaxResponseHeaderBytes))
+		w.WriteHeader(http.StatusOK)
+	}))
+
+	t.Cleanup(server.Close)
+
+	assert.ErrorContains(t, runProbe(t, containers.ContainerHealthCheckSpec{
+		Kind: string(config.ContainerHealthCheckKindHTTP),
+		Port: listenerPort(t, server.Listener.Addr().String()),
+		Path: "/",
+	}), "server response headers exceeded")
+}
+
 func TestProbeGRPC(t *testing.T) {
 	t.Parallel()
 
@@ -168,6 +191,80 @@ func TestProbeGRPC(t *testing.T) {
 	}))
 }
 
+// TestProbeGRPCResponseLimits covers a container answering with a huge header or message: the check
+// fails even though the status is SERVING.
+//
+// The responses are written by a plain HTTP/2 server: a grpc-go one would honor the header limit the
+// client advertises, rather than leave it to the client to enforce.
+func TestProbeGRPCResponseLimits(t *testing.T) {
+	t.Parallel()
+
+	for _, test := range []struct {
+		name          string
+		headerBytes   int
+		messageBytes  int
+		expectedError string
+	}{
+		{
+			name:         "within limits",
+			headerBytes:  1024,
+			messageBytes: 1024,
+		},
+		{
+			// The client refuses to decode a single header above the limit.
+			name:          "huge header",
+			headerBytes:   2 * httpdefaults.MaxResponseHeaderBytes,
+			expectedError: "COMPRESSION_ERROR",
+		},
+		{
+			name:          "huge message",
+			messageBytes:  64 * 1024,
+			expectedError: "received message larger than max",
+		},
+	} {
+		t.Run(test.name, func(t *testing.T) {
+			t.Parallel()
+
+			resp := &healthpb.HealthCheckResponse{Status: healthpb.HealthCheckResponse_SERVING}
+
+			// A field the client does not know, which it would carry along.
+			padding := protowire.AppendTag(nil, 100, protowire.BytesType)
+			resp.ProtoReflect().SetUnknown(protowire.AppendBytes(padding, make([]byte, test.messageBytes)))
+
+			message, err := proto.Marshal(resp)
+			require.NoError(t, err)
+
+			// Uncompressed, then the length of the message.
+			body := binary.BigEndian.AppendUint32([]byte{0}, uint32(len(message))) //nolint:gosec // Small.
+			body = append(body, message...)
+
+			server := httptest.NewUnstartedServer(http.HandlerFunc(func(w http.ResponseWriter, _ *http.Request) {
+				w.Header().Set("Content-Type", "application/grpc")
+				w.Header().Set("X-Padding", strings.Repeat("a", test.headerBytes))
+				w.Header().Set(http.TrailerPrefix+"Grpc-Status", "0")
+				w.Write(body) //nolint:errcheck
+			}))
+
+			server.Config.Protocols = new(http.Protocols)
+			server.Config.Protocols.SetUnencryptedHTTP2(true)
+			server.Start()
+
+			t.Cleanup(server.Close)
+
+			err = runProbe(t, containers.ContainerHealthCheckSpec{
+				Kind: string(config.ContainerHealthCheckKindGRPC),
+				Port: listenerPort(t, server.Listener.Addr().String()),
+			})
+
+			if test.expectedError == "" {
+				assert.NoError(t, err)
+			} else {
+				assert.ErrorContains(t, err, test.expectedError)
+			}
+		})
+	}
+}
+
 // TestProbeLoopThreshold covers the failure threshold: a failure below it reports nothing, so a
 // container that never passed stays undecided and one that passed stays healthy.
 func TestProbeLoopThreshold(t *testing.T) {
```

---

### Incident Patch 2: `d057df69` (2026-12-24)
**Commit Message**: fix: isolate block device probes in discovery

A probe of a device which doesn't respond might block forever, and it
can't be interrupted. As the devices were probed one by one in the
controller loop, a single such device blocked the discovery of all other
devices, and the boot.

Probe each device in its own goroutine, and stop waiting for a probe
after a minute. A device is never probed again while its previous probe
is still running.

Also don't block on the device lock: a locked device is retried later,
and the discovery refresh is reported only once no device is locked.

Signed-off-by: Andrey Smirnov <[REDACTED_EMAIL]>

**File**: `internal/app/machined/pkg/controllers/block/discovery.go` (modified, +375/-271)
```diff
@@ -6,29 +6,44 @@ package block
 
 import (
 	"context"
-	"errors"
 	"fmt"
-	"os"
 	"path/filepath"
 	"time"
 
 	"github.com/cosi-project/runtime/pkg/controller"
 	"github.com/cosi-project/runtime/pkg/safe"
 	"github.com/cosi-project/runtime/pkg/state"
-	"github.com/siderolabs/gen/maps"
 	"github.com/siderolabs/gen/xerrors"
-	"github.com/siderolabs/gen/xslices"
 	"github.com/siderolabs/go-blockdevice/v2/blkid"
-	blockdev "github.com/siderolabs/go-blockdevice/v2/block"
-	"github.com/siderolabs/go-blockdevice/v2/partitioning"
 	"go.uber.org/zap"
-	"golang.org/x/sys/unix"
 
+	"github.com/siderolabs/talos/internal/app/machined/pkg/controllers/block/internal/deviceprobe"
 	"github.com/siderolabs/talos/pkg/machinery/resources/block"
 )
 
+const (
+	// defaultProbeTimeout is long enough for a slow device (e.g. a disk spinning up, or a command retried by the
+	// kernel) to respond, as a device which exceeds it is considered to have no volumes.
+	defaultProbeTimeout = time.Minute
+
+	// maxActiveProbes limits the probes running in parallel, the probes which timed out are not counted.
+	maxActiveProbes = 32
+
+	// failedProbeRetryInterval is the interval to probe a device again after an unexpected failure.
+	failedProbeRetryInterval = 10 * time.Second
+)
+
 // DiscoveryController provides a filesystem/partition discovery for blockdevices.
-type DiscoveryController struct{}
+//
+// Every device is probed in a goroutine of its own, as a probe of a device which doesn't respond might block
+// forever: such a device should affect neither the discovery of other devices nor the boot.
+type DiscoveryController struct {
+	// Probe probes a device, defaults to deviceprobe.Probe.
+	Probe func(logger *zap.Logger, id string) (*deviceprobe.Result, error)
+
+	// ProbeTimeout is the time after which the discovery refresh doesn't wait for a probe, defaults to a minute.
+	ProbeTimeout time.Duration
+}
 
 // Name implements controller.Controller interface.
 func (ctrl *DiscoveryController) Name() string {
@@ -66,246 +81,430 @@ func (ctrl *DiscoveryController) Outputs() []controller.Output {
 }
 
 // Run implements controller.Controller interface.
-//
-//nolint:gocyclo,cyclop
 func (ctrl *DiscoveryController) Run(ctx context.Context, r controller.Runtime, logger *zap.Logger) error {
-	// lastObservedGenerations holds the last observed generation of each device.
-	//
-	// when the generation of a device changes, the device might have changed and might need to be re-probed.
-	lastObservedGenerations := map[string]int{}
-
-	// whenever new DiscoveryRefresh requests are received, the devices are re-probed.
-	var lastObservedDiscoveryRefreshRequest int
-
-	// nextRescan holds the pool of devices to be rescanned in the next batch.
-	nextRescan := map[string]int{}
+	// release the probes which finish after the controller is done
+	ctx, cancel := context.WithCancel(ctx)
+	defer cancel()
+
+	d := &discovery{
+		ctrl:     ctrl,
+		observed: map[string]int{},
+		pending:  map[string]time.Time{},
+		running:  map[string]*runningProbe{},
+		refresh:  map[string]struct{}{},
+		outcomes: make(chan probeOutcome),
+	}
 
 	rescanTicker := time.NewTicker(100 * time.Millisecond)
 	defer rescanTicker.Stop()
 
 	for {
+		var err error
+
 		select {
 		case <-ctx.Done():
 			return nil
 		case <-rescanTicker.C:
-			if len(nextRescan) == 0 {
-				continue
-			}
+			err = d.startProbes(ctx, r, logger)
+		case outcome := <-d.outcomes:
+			err = d.finishProbe(ctx, r, logger, outcome)
+		case <-r.EventCh():
+			err = d.observeDevices(ctx, r)
+		}
 
-			logger.Debug("rescanning devices", zap.Strings("devices", maps.Keys(nextRescan)))
+		if err != nil {
+			return err
+		}
 
-			if nextRescanBatch, err := ctrl.rescan(ctx, r, logger, maps.Keys(nextRescan)); err != nil {
-				return fmt.Errorf("failed to rescan devices: %w", err)
-			} else {
-				nextRescan = map[string]int{}
+		if err = d.publishRefreshStatus(ctx, r); err != nil {
+			return err
+		}
+	}
+}
 
-				for id := range nextRescanBatch {
-					nextRescan[id] = lastObservedGenerations[id]
-				}
-			}
+// discovery is the state of a controller run, it is only accessed from the controller loop.
+type discovery struct {
+	ctrl *DiscoveryController
 
-			if err := safe.WriterModify(ctx, r, block.NewDiscoveryRefreshStatus(block.NamespaceName, block.RefreshID), func(status *block.DiscoveryRefreshStatus) error {
-				status.TypedSpec().Request = lastObservedDiscoveryRefreshRequest
+	// observed holds the last observed generation of each device.
+	//
+	// when the generation of a device changes, the device might have changed and might need to be re-probed.
+	observed map[string]int
 
-				return nil
-			}); err != nil {
-				return fmt.Errorf("failed to write discovery refresh status: %w", err)
-			}
-		case <-r.EventCh():
-			refreshRequest, err := safe.ReaderGetByID[*block.DiscoveryRefreshRequest](ctx, r, block.RefreshID)
-			if err != nil && !state.IsNotFoundError(err) {
-				return fmt.Errorf("failed to get 
```

**File**: `internal/app/machined/pkg/controllers/block/discovery_test.go` (modified, +295/-0)
```diff
@@ -5,25 +5,30 @@
 package block_test
 
 import (
+	"errors"
 	"fmt"
 	"os"
 	"os/exec"
 	"path/filepath"
 	"strconv"
 	"strings"
+	"sync"
 	"testing"
 	"time"
 
 	"github.com/cosi-project/runtime/pkg/resource/rtestutils"
 	"github.com/cosi-project/runtime/pkg/state"
 	"github.com/google/uuid"
+	"github.com/siderolabs/go-blockdevice/v2/blkid"
 	blkdev "github.com/siderolabs/go-blockdevice/v2/block"
 	"github.com/siderolabs/go-blockdevice/v2/partitioning/gpt"
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
 	"github.com/stretchr/testify/suite"
+	"go.uber.org/zap"
 
 	blockctrls "github.com/siderolabs/talos/internal/app/machined/pkg/controllers/block"
+	"github.com/siderolabs/talos/internal/app/machined/pkg/controllers/block/internal/deviceprobe"
 	"github.com/siderolabs/talos/internal/app/machined/pkg/controllers/ctest"
 	"github.com/siderolabs/talos/pkg/machinery/resources/block"
 )
@@ -127,6 +132,296 @@ func (suite *DiscoverySuite) TestDeviceGone() {
 	rtestutils.AssertNoResource[*block.DiscoveredVolume](suite.Ctx(), suite.T(), suite.State(), goneID)
 }
 
+// TestLockedDevice checks that a locked device neither blocks the discovery of other devices, nor is
+// reported as refreshed until it is unlocked and probed.
+func (suite *DiscoverySuite) TestLockedDevice() {
+	// use images instead of the block devices, so that the test doesn't need root: locking and probing
+	// work the same way, and the IDs are relative to /dev
+	lockedPath := createRawImage(suite.T(), 16*1024*1024)
+
+	lockedID, err := filepath.Rel("/dev", lockedPath)
+	suite.Require().NoError(err)
+
+	unlockedID, err := filepath.Rel("/dev", createRawImage(suite.T(), 16*1024*1024))
+	suite.Require().NoError(err)
+
+	dev, err := blkdev.NewFromPath(lockedPath)
+	suite.Require().NoError(err)
+
+	defer dev.Close() //nolint:errcheck
+
+	suite.Require().NoError(dev.TryLock(true))
+
+	suite.requestRefresh()
+	suite.Create(newDiskDevice(lockedID, 1))
+	suite.Create(newDiskDevice(unlockedID, 1))
+
+	suite.Require().NoError(suite.Runtime().RegisterController(&blockctrls.DiscoveryController{}))
+
+	rtestutils.AssertResource(suite.Ctx(), suite.T(), suite.State(), unlockedID, func(*block.DiscoveredVolume, *assert.Assertions) {})
+
+	// give the controller time to retry the locked device a few times
+	suite.assertNotRefreshed()
+
+	rtestutils.AssertNoResource[*block.DiscoveredVolume](suite.Ctx(), suite.T(), suite.State(), lockedID)
+
+	suite.Require().NoError(dev.Unlock())
+
+	rtestutils.AssertResource(suite.Ctx(), suite.T(), suite.State(), lockedID, func(*block.DiscoveredVolume, *assert.Assertions) {})
+	suite.assertRefreshed()
+}
+
+// fakeDeviceProber reports the probed devices, and blocks the probes of the devices which don't respond.
+type fakeDeviceProber struct {
+	mu      sync.Mutex
+	blocked map[string]chan struct{}
+	errs    map[string]error
+	probes  map[string]int
+}
+
+func newFakeDeviceProber(t *testing.T, blockedIDs ...string) *fakeDeviceProber {
+	p := &fakeDeviceProber{
+		blocked: map[string]chan struct{}{},
+		errs:    map[string]error{},
+		probes:  map[string]int{},
+	}
+
+	for _, id := range blockedIDs {
+		p.block(t, id)
+	}
+
+	return p
+}
+
+// block new probes of the device, the probes which are already blocked have to be released separately.
+func (p *fakeDeviceProber) block(t *testing.T, id string) {
+	p.mu.Lock()
+	defer p.mu.Unlock()
+
+	ch := make(chan struct{})
+	p.blocked[id] = ch
+
+	t.Cleanup(func() { p.release(id, ch) })
+}
+
+// release the probes blocked on the channel, new probes of the device are not blocked anymore.
+func (p *fakeDeviceProber) release(id string, ch chan struct{}) {
+	p.mu.Lock()
+	defer p.mu.Unlock()
+
+	if p.blocked[id] == ch {
+		delete(p.blocked, id)
+		close(ch)
+	}
+}
+
+func (p *fakeDeviceProber) unblock(id string) {
+	p.mu.Lock()
+	ch := p.blocked[id]
+	p.mu.Unlock()
+
+	p.release(id, ch)
+}
+
+func (p *fakeDeviceProber) setError(id string, err error) {
+	p.mu.Lock()
+	defer p.mu.Unlock()
+
+	p.errs[id] = err
+}
+
+func (p *fakeDeviceProber) count(id string) int {
+	p.mu.Lock()
+	defer p.mu.Unlock()
+
+	return p.probes[id]
+}
+
+func (p *fakeDeviceProber) Probe(_ *zap.Logger, id string) (*deviceprobe.Result, error) {
+	p.mu.Lock()
+	p.probes[id]++
+	probe, ch, err := p.probes[id], p.blocked[id], p.errs[id]
+	p.mu.Unlock()
+
+	if ch != nil {
+		<-ch
+	}
+
+	if err != nil {
+		return nil, err
+	}
+
+	// the size tells which probe the volume comes from
+	return &deviceprobe.Result{Info: &blkid.Info{Size: uint64(probe)}}, nil
+}
+
+func (suite *DiscoverySuite) assertProbe(id string, probe int) {
+	rtestutils.AssertResource(suite.Ctx(), suite.T(), suite.State(), id, func(dv *block.DiscoveredVolume, asrt *assert.Assertions) {
+		asrt.EqualValues(probe, dv.TypedSpec().Size)
+	})
+}
+
+func (suite *DiscoverySuite) requestRefresh() {
+	refreshRequest := block.NewDiscoveryRefreshRequest(block.NamespaceName, block.RefreshID)
+	refreshRequest.TypedSpec().Request = 1
+
+	suite.C
```

**File**: `internal/app/machined/pkg/controllers/block/internal/deviceprobe/deviceprobe.go` (added, +223/-0)
```diff
@@ -0,0 +1,223 @@
+// This Source Code Form is subject to the terms of the Mozilla Public
+// License, v. 2.0. If a copy of the MPL was not distributed with this
+// file, You can obtain one at http://mozilla.org/MPL/2.0/.
+
+// Package deviceprobe probes a block device for the filesystems and partitions on it.
+package deviceprobe
+
+import (
+	"errors"
+	"fmt"
+	"os"
+	"path/filepath"
+
+	"github.com/siderolabs/gen/xerrors"
+	"github.com/siderolabs/gen/xslices"
+	"github.com/siderolabs/go-blockdevice/v2/blkid"
+	blockdev "github.com/siderolabs/go-blockdevice/v2/block"
+	"github.com/siderolabs/go-blockdevice/v2/partitioning"
+	"go.uber.org/zap"
+	"golang.org/x/sys/unix"
+)
+
+// Tags used to classify errors.
+type (
+	// LockedTag is a device which is locked by someone else right now.
+	LockedTag struct{}
+	// FailureTag is a device which could not be probed.
+	FailureTag struct{}
+	// PartitionPendingTag is a device whose partition table names a partition the kernel has not
+	// published a device for yet.
+	PartitionPendingTag struct{}
+	// GoneTag is a device which disappeared before it could be probed.
+	GoneTag struct{}
+)
+
+// Result is the result of probing a device.
+type Result struct {
+	// Info describes the device itself.
+	Info *blkid.Info
+
+	// Partitions are the partitions of the device which can be published.
+	Partitions []Partition
+}
+
+// Partition is a partition of the probed device.
+type Partition struct {
+	// ID is the name of the partition device.
+	ID string
+
+	// DevPath and DevicePath are the /dev and the sysfs paths of the partition device.
+	//
+	// They are empty for a partition which never gets a device of its own.
+	DevPath    string
+	DevicePath string
+
+	blkid.NestedProbeResult
+}
+
+// Probe the device with the given ID (name under /dev).
+//
+// The call might block forever if the device doesn't respond, and there is no way to interrupt it: the
+// thread might be in the uninterruptible sleep.
+//
+// If the device itself was probed, but its partitions were not (all) resolved, both the result and the error
+// are returned.
+//
+//nolint:gocyclo,cyclop
+func Probe(logger *zap.Logger, id string) (*Result, error) {
+	devPath := filepath.Join("/dev", id)
+
+	bd, err := blockdev.NewFromPath(devPath)
+	if err != nil {
+		// the device might be gone between the event and the probe, e.g. a partition which is removed and
+		// re-created by a partition table update: the probe is skipped, as there is nothing to probe, and the
+		// device comes back with an event of its own (or as a partition of its disk, which is probed again)
+		if isDeviceGone(err) {
+			logger.Debug("device is gone, skipping probe", zap.Error(err))
+
+			return nil, xerrors.NewTaggedf[GoneTag]("blockdevice %s is gone: %w", devPath, err)
+		}
+
+		// A secondary DRBD device may refuse a read-only open while its peer is primary.
+		if errors.Is(err, unix.EMEDIUMTYPE) {
+			logger.Debug("device cannot be probed", zap.Error(err))
+
+			return nil, xerrors.NewTaggedf[FailureTag]("failed to open blockdevice %s: %w", devPath, err)
+		}
+
+		return nil, fmt.Errorf("failed to open blockdevice %s: %w", devPath, err)
+	}
+
+	defer bd.Close() //nolint:errcheck
+
+	// don't wait for the lock, the caller tries again later
+	if err = bd.TryLock(false); err != nil {
+		if errors.Is(err, unix.EWOULDBLOCK) {
+			logger.Debug("failed to lock device, retrying later")
+
+			return nil, xerrors.NewTaggedf[LockedTag]("failed to lock blockdevice %s: %w", devPath, err)
+		}
+
+		return nil, fmt.Errorf("failed to lock blockdevice %s: %w", devPath, err)
+	}
+
+	defer bd.Unlock() //nolint:errcheck
+
+	info, err := blkid.Probe(
+		bd.File(),
+		blkid.WithProbeLogger(logger),
+		blkid.WithSkipLocking(true),
+	)
+	if err != nil {
+		logger.Debug("failed to probe device", zap.Error(err))
+
+		return nil, xerrors.NewTaggedf[FailureTag]("failed to probe blockdevice %s: %w", devPath, err)
+	}
+
+	logger.Debug("probed device", zap.Any("info", info))
+
+	result := &Result{Info: info}
+
+	var (
+		devicePartitions    map[uint]string
+		pendingPartitions   []uint
+		hasPartitionDevices bool
+	)
+
+	if len(info.Parts) > 0 {
+		// the kernel never scans a device-mapper disk for a partition table and never creates
+		// partition devices for one, so the partitions of such a disk exist only as device-mapper
+		// maps which userspace lays over it: the work kpartx does for a multipath disk, and which
+		// nothing else does here, so the partitions of a device-mapper disk would otherwise be
+		// unreachable after every reboot
+		//
+		// this does nothing at all for every other device, whose partitions the kernel owns
+		if err = bd.SyncPartitionMaps(partitionMaps(info.Parts)); err != nil {
+			logger.Error("failed to sync partition maps", zap.Error(err))
+
+			return result, xerrors.NewTaggedf[FailureTag]("failed to sync the partition maps of blockdevice %s: %w", devPath, err)
+		}
+
+		// some devices never get partition devices: the kernel nev
```

---

### Incident Patch 3: `b627b166` (2026-12-23)
**Commit Message**: fix: limit registry auth token response size

Registries can point us towards an arbitrary token server. This adds a
separate client for registry authorization to limit incoming body sizes.
Capped at 256kb, which at the time of writing, should be more than
sufficient.

Signed-off-by: Kendall Tauser <[REDACTED_EMAIL]>

**File**: `internal/pkg/containers/image/policy.go` (modified, +36/-0)
```diff
@@ -68,6 +68,42 @@ func newScreenedClient(transport *http.Transport, target string, reportOnly bool
 	}, nil
 }
 
+// maxTokenResponseSize caps the body of one auth token response.
+//
+// A registry names any token server in its WWW-Authenticate header, and containerd
+// decodes that server's JSON reply without a limit. Real token responses are a few KiB.
+const maxTokenResponseSize = 256 * 1024
+
+// newAuthClient derives a client for the auth token requests, which caps the response bodies.
+//
+// It wraps the transport of the registry client, so the token requests are still subject to
+// the destination policy (with the address class recorded for the endpoint) and the stall guard.
+func newAuthClient(client *http.Client) *http.Client {
+	authClient := *client
+	authClient.Transport = maxBytesRoundTripper{next: client.Transport, limit: maxTokenResponseSize}
+
+	return &authClient
+}
+
+// maxBytesRoundTripper fails reading a response body past the limit with [http.MaxBytesError].
+type maxBytesRoundTripper struct {
+	next  http.RoundTripper
+	limit int64
+}
+
+// RoundTrip implements http.RoundTripper.
+func (rt maxBytesRoundTripper) RoundTrip(req *http.Request) (*http.Response, error) {
+	resp, err := rt.next.RoundTrip(req)
+	if err != nil {
+		return nil, err
+	}
+
+	// the ResponseWriter is only used on the server side
+	resp.Body = http.MaxBytesReader(nil, resp.Body, rt.limit)
+
+	return resp, nil
+}
+
 // failingRoundTripper fails every request with a fixed error.
 type failingRoundTripper struct {
 	err error
```

**File**: `internal/pkg/containers/image/resolver.go` (modified, +1/-1)
```diff
@@ -130,7 +130,7 @@ func RegistryHosts(reg cri.Registries) docker.RegistryHosts {
 			registries = append(registries, docker.RegistryHost{
 				Client: client,
 				Authorizer: docker.NewDockerAuthorizer(
-					docker.WithAuthClient(client),
+					docker.WithAuthClient(newAuthClient(client)),
 					docker.WithAuthCreds(func(host string) (string, string, error) {
 						if registryAuthConfig == nil {
 							return "", "", nil
```

**File**: `internal/pkg/containers/image/resolver_test.go` (modified, +85/-0)
```diff
@@ -6,9 +6,11 @@ package image_test
 
 import (
 	"context"
+	"encoding/json"
 	"net/http"
 	"net/http/httptest"
 	"strconv"
+	"strings"
 	"testing"
 
 	"github.com/opencontainers/go-digest"
@@ -612,3 +614,86 @@ func TestRegistryHostsResponseHeaderLimit(t *testing.T) {
 		})
 	}
 }
+
+// TestRegistryHostsTokenResponseLimit verifies that the registry authorizer refuses
+// an oversized token response, and still accepts ordinary ones.
+//
+// The registry names the token server in its WWW-Authenticate header, and containerd
+// decodes the token server's JSON reply without a limit of its own.
+func TestRegistryHostsTokenResponseLimit(t *testing.T) {
+	t.Parallel()
+
+	for _, test := range []struct {
+		name      string
+		tokenSize int
+
+		expectedError string
+	}{
+		{
+			name:      "sane token",
+			tokenSize: 4 * 1024,
+		},
+		{
+			name:      "huge token",
+			tokenSize: 2 * 1024 * 1024,
+
+			// the text of http.MaxBytesError, which says "request" for the response bodies as well
+			expectedError: "http: request body too large",
+		},
+	} {
+		t.Run(test.name, func(t *testing.T) {
+			t.Parallel()
+
+			token := strings.Repeat("a", test.tokenSize)
+
+			var server *httptest.Server
+
+			server = httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+				if r.URL.Path == "/token" {
+					assert.NoError(t, json.NewEncoder(w).Encode(map[string]string{"token": token}))
+
+					return
+				}
+
+				w.Header().Set("WWW-Authenticate", `Bearer realm="`+server.URL+`/token",service="test"`)
+				w.WriteHeader(http.StatusUnauthorized)
+			}))
+			t.Cleanup(server.Close)
+
+			hosts, err := image.RegistryHosts(&mockConfig{
+				mirrors: map[string]*cri.RegistryMirrorConfig{
+					"docker.io": {
+						MirrorEndpoints:    []cri.RegistryEndpointConfig{{EndpointEndpoint: server.URL}},
+						MirrorSkipFallback: true,
+					},
+				},
+			})("docker.io")
+			require.NoError(t, err)
+			require.Len(t, hosts, 1)
+
+			req, err := http.NewRequestWithContext(t.Context(), http.MethodGet, server.URL+"/v2/", nil)
+			require.NoError(t, err)
+
+			resp, err := hosts[0].Client.Do(req)
+			require.NoError(t, err)
+			require.NoError(t, resp.Body.Close())
+			require.Equal(t, http.StatusUnauthorized, resp.StatusCode)
+
+			require.NoError(t, hosts[0].Authorizer.AddResponses(t.Context(), []*http.Response{resp}))
+
+			req, err = http.NewRequestWithContext(t.Context(), http.MethodGet, server.URL+"/v2/", nil)
+			require.NoError(t, err)
+
+			err = hosts[0].Authorizer.Authorize(t.Context(), req)
+
+			if test.expectedError != "" {
+				require.ErrorContains(t, err, test.expectedError)
+
+				return
+			}
+
+			require.NoError(t, err)
+			assert.Equal(t, "Bearer "+token, req.Header.Get("Authorization"))
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #15430** (2026-12-28): fix: limit registry auth token response size (@fire833)
- **PR #15424** (2026-12-28): fix: be more defensive about container probe responses (@fire833)
- **PR #15418** (2026-12-28): feat: clean up the default links list (@smira)
- **PR #15417** (2026-12-25): fix: update go-blockdevice to 2.0.39 (@smira)
- **PR #15416** (2026-12-28): fix: lift the limit for fs-file-max (@smira)
- **PR #15415** (2026-12-25): fix: correct the validation for split system volumes (@smira)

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

## X. be more defensive about container probe responses

**RULE**:
When implementing operations in `internal/app/machined/pkg/controllers/containers/probe/probe.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in siderolabs/talos. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `78e4f8cc`: be more defensive about container probe responses. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/app/machined/pkg/controllers/containers/probe/probe.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"github.com/siderolabs/talos/pkg/httpdefaults"
// maxResponseBytes caps how much of a response is read: an HTTP body, or a gRPC message.
const maxResponseBytes = 4096

			DisableKeepAlives:      true,
			MaxResponseHeaderBytes: httpdefaults.MaxResponseHeaderBytes,
		io.Copy(io.Discard, io.LimitReader(resp.Body, maxResponseBytes)) //nolint:errcheck
			return fmt.Errorf("unexpected HTTP status %d %s", resp.StatusCode, http.StatusText(resp.StatusCode))
		grpc.WithMaxHeaderListSize(httpdefaults.MaxResponseHeaderBytes),
		grpc.WithDefaultCallOptions(grpc.MaxCallRecvMsgSize(maxResponseBytes)),
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			DisableKeepAlives: true,
		io.Copy(io.Discard, io.LimitReader(resp.Body, 4096)) //nolint:errcheck
			return fmt.Errorf("unexpected HTTP status %s", resp.Status)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `78e4f8cc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
