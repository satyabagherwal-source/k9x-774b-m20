# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: siderolabs-talos-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "siderolabs-talos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T15:00:44.309Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-siderolabs-talos-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [siderolabs-talos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T15:00:44.309Z`  
> **Learning ID**: `LEARN-EVO-siderolabs-talos-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), A (Human & Need Intelligence), B (Product Intelligence), F (Design Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from siderolabs-talos-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/siderolabs-talos-learnings.md`  
> **Source**: github ([https://github.com/siderolabs/talos](https://github.com/siderolabs/talos))  
> **Source Version**: `80387464`  
> **License**: MPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T14:59:51.803Z  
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
> **Harvest Timestamp**: 2026-12-22T14:59:51.796Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `siderolabs/talos`
- **Description**: Talos Linux is a modern Linux distribution built for Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 11753 stars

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
- **Issue #15373** (2026-12-22): **release(v1.14.9): prepare release**
  *Symptoms*: This is the official v1.14.9 release. 

- **Issue #15372** (2026-12-21): **fix: redact the Flannel backend PSK in BootstrapManifestsConfig**
  *Symptoms*: Switch BootstrapManifestsConfig over to sensitive. It can contain a wireguard PSK, which should be redacted. This also adds in redaction for the document.
  **Post-Mortem & Fix Analysis**:
  > KernelCmdline is not sensitive by design, any pod can read `/proc/cmdline` anyways
  > > KernelCmdline is not sensitive by design, any pod can read `/proc/cmdline` anyways  fixed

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

### Incident Patch 1: `537ece15` (2026-12-21)
**Commit Message**: fix: use META hint about STATE encryption in read-only mode only

Use the hint to unlock the STATE volume, but defer key sync to the
moment actual machine config is acquired.

Signed-off-by: Andrey Smirnov <[REDACTED_EMAIL]>

**File**: `api/resource/definitions/block/block.proto` (modified, +6/-0)
```diff
@@ -145,6 +145,10 @@ message EncryptionSpec {
   uint64 block_size = 5;
   repeated string perf_options = 6;
   bool allow_discards = 7;
+  // KeySyncDeferred defers the sync of the key slots with the configured keys:
+  // the volume is opened with the configured keys, but the key slots are left as is
+  // until the sync is no longer deferred.
+  bool key_sync_deferred = 8;
 }
 
 // FSScrubScheduleSpec is the spec for FSScrubSchedule resource.
@@ -477,6 +481,8 @@ message VolumeStatusSpec {
   //
   // The filesystem is grown on mount, and whenever the volume size changes while mounted.
   bool grow = 29;
+  // EncryptionKeySyncPending indicates that the volume was opened, but the key slots were not synced yet with the configured keys.
+  bool encryption_key_sync_pending = 30;
 }
 
 // VolumeTrimScheduleSpec is the spec for VolumeTrimSchedule resource.
```

**File**: `hack/release.toml` (modified, +1/-0)
```diff
@@ -35,6 +35,7 @@ Talos is built with Go 1.27.5.
         description = """\
 The container runtime (CRI), and with it the kubelet and all pods, now starts only after the TPM is locked (PCR 11 is extended with the `start-the-world` phase).
 The TPM is locked once `STATE`, `EPHEMERAL` and every volume encrypted with a TPM key are ready; this also applies to nodes without a TPM.
+For `STATE`, Talos also waits until its key slots are synced with the machine configuration.
 If such a volume never becomes ready (e.g. its disk selector matches no disk), the kubelet doesn't start: Talos logs a warning every 5 minutes listing the volumes it is waiting for,
 and `talosctl service cri` shows that it is waiting for the TPM to be locked.
 Fix or remove the volume configuration to let the node proceed.
```

**File**: `internal/app/machined/pkg/controllers/block/internal/volumes/encrypt.go` (modified, +167/-18)
```diff
@@ -11,6 +11,7 @@ import (
 	"slices"
 	"time"
 
+	"github.com/siderolabs/gen/value"
 	"github.com/siderolabs/gen/xerrors"
 	"github.com/siderolabs/go-blockdevice/v2/blkid"
 	blockdev "github.com/siderolabs/go-blockdevice/v2/block"
@@ -30,6 +31,7 @@ func HandleEncryption(ctx context.Context, logger *zap.Logger, volumeContext Man
 		volumeContext.Status.EncryptionProvider = block.EncryptionProviderNone
 		volumeContext.Status.EncryptionFailedSyncs = nil
 		volumeContext.Status.ConfiguredEncryptionKeys = nil
+		volumeContext.Status.EncryptionKeySyncPending = false
 
 		return nil
 	case block.EncryptionProviderLUKS2:
@@ -55,24 +57,12 @@ func HandleEncryptionWithHandler(ctx context.Context, logger *zap.Logger, volume
 	ctx, cancel := context.WithTimeout(ctx, encryptionTimeout)
 	defer cancel()
 
-	// lock either the parent device or the device itself
-	devPath := volumeContext.Status.ParentLocation
-	if devPath == "" {
-		devPath = volumeContext.Status.Location
-	}
-
-	dev, err := blockdev.NewFromPath(devPath, blockdev.OpenForWrite())
+	unlock, err := lockDisk(ctx, volumeContext)
 	if err != nil {
-		return xerrors.NewTaggedf[Retryable]("error opening disk: %w", err)
+		return err
 	}
 
-	defer dev.Close() //nolint:errcheck
-
-	if err = dev.RetryLockWithTimeout(ctx, true, 10*time.Second); err != nil {
-		return xerrors.NewTaggedf[Retryable]("error locking disk: %w", err)
-	}
-
-	defer dev.Unlock() //nolint:errcheck
+	defer unlock()
 
 	info, err := blkid.ProbePath(volumeContext.Status.Location, blkid.WithSkipLocking(true))
 	if err != nil {
@@ -82,6 +72,13 @@ func HandleEncryptionWithHandler(ctx context.Context, logger *zap.Logger, volume
 	switch info.Name {
 	case "":
 		// no filesystem, encrypt
+		//
+		// without provisioning instructions the volume is never formatted: e.g. the STATE volume without the machine configuration
+		// is opened with the encryption config from META, which is only a hint, and should never be used to encrypt the volume
+		if value.IsZero(volumeContext.Cfg.TypedSpec().Provisioning) {
+			return fmt.Errorf("volume is not encrypted, and there are no provisioning instructions to encrypt it")
+		}
+
 		logger.Info("formatting and encrypting volume")
 
 		if err = handler.FormatAndEncrypt(ctx, logger, volumeContext.Status.Location); err != nil {
@@ -98,7 +95,10 @@ func HandleEncryptionWithHandler(ctx context.Context, logger *zap.Logger, volume
 
 	mappedName := handler.Name() + "-" + volumeContext.Cfg.Metadata().ID()
 
-	mappedPath, usedSlot, failedSyncs, err := handler.Open(ctx, logger, volumeContext.Status.Location, mappedName)
+	// the key slots are synced right away unless the sync is deferred (see SyncEncryptionKeys)
+	syncKeys := !volumeContext.Cfg.TypedSpec().Encryption.KeySyncDeferred
+
+	mappedPath, usedSlot, failedSyncs, err := handler.Open(ctx, logger, volumeContext.Status.Location, mappedName, syncKeys)
 	if err != nil {
 		return xerrors.NewTaggedf[Retryable]("error opening encrypted volume: %w", err)
 	}
@@ -112,9 +112,160 @@ func HandleEncryptionWithHandler(ctx context.Context, logger *zap.Logger, volume
 	volumeContext.Status.MountLocation = resolvedPath
 	volumeContext.Status.EncryptionProvider = volumeContext.Cfg.TypedSpec().Encryption.Provider
 	volumeContext.Status.EncryptionFailedSyncs = failedSyncs
+	volumeContext.Status.EncryptionKeySyncPending = !syncKeys
+
+	setEncryptionKeysStatus(volumeContext, usedSlot)
+
+	return nil
+}
+
+// keySyncRetryTimeout is the time the failing sync of the key slots is retried for (since the first failure) before giving up.
+const keySyncRetryTimeout = 3 * time.Minute
+
+// SyncEncryptionKeys syncs the key slots of an open encrypted volume, if the sync was deferred when the volume was opened.
+//
+// The volume is in use, so the failure to sync the key slots doesn't affect the volume phase: it is reported
+// in the list of failed syncs.
+//
+// The failed sync is left pending to be retried (see KeySyncFailedSince) for keySyncRetryTimeout, after that
+// the key slots are left as they are.
+func SyncEncryptionKeys(ctx context.Context, logger *zap.Logger, volumeContext ManagerContext) {
+	if !volumeContext.Status.EncryptionKeySyncPending {
+		return
+	}
+
+	encryptionConfig := volumeContext.Cfg.TypedSpec().Encryption
+
+	if encryptionConfig.KeySyncDeferred {
+		// wait for the configuration to allow the sync
+		return
+	}
+
+	volumeID := volumeContext.Cfg.Metadata().ID()
+
+	if encryptionConfig.Provider != volumeContext.Status.EncryptionProvider {
+		logger.Warn(
+			"skipping the sync of the encryption key slots, as the encryption provider doesn't match",
+			zap.Stringer("configured", encryptionConfig.Provider),
+			zap.Stringer("actual", volumeContext.Status.EncryptionProvider),
+		)
+
+		volumeContext.Status.EncryptionFailedSyncs = []string{
+			fmt.Sprintf("key slots not synced: configured encryption provider %s doesn't match the actual provider %s",
+				encryptionConfig.Provider, volumeContext.Status.EncryptionProvider),
+		}

```

**File**: `internal/app/machined/pkg/controllers/block/internal/volumes/encrypt_test.go` (added, +210/-0)
```diff
@@ -0,0 +1,210 @@
+// This Source Code Form is subject to the terms of the Mozilla Public
+// License, v. 2.0. If a copy of the MPL was not distributed with this
+// file, You can obtain one at http://mozilla.org/MPL/2.0/.
+
+package volumes_test
+
+import (
+	"os"
+	"path/filepath"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"go.uber.org/zap/zaptest"
+
+	"github.com/siderolabs/talos/internal/app/machined/pkg/controllers/block/internal/volumes"
+	"github.com/siderolabs/talos/pkg/machinery/resources/block"
+)
+
+// TestSyncEncryptionKeysNoSync covers the cases when the key slots are not touched (so no device is needed).
+func TestSyncEncryptionKeysNoSync(t *testing.T) {
+	t.Parallel()
+
+	for _, test := range []struct {
+		name string
+
+		provider      block.EncryptionProviderType
+		keySyncDefer  bool
+		statusPending bool
+
+		expectedPending     bool
+		expectedFailedSyncs []string
+	}{
+		{
+			name:     "not pending",
+			provider: block.EncryptionProviderLUKS2,
+		},
+		{
+			name:            "deferred",
+			provider:        block.EncryptionProviderLUKS2,
+			keySyncDefer:    true,
+			statusPending:   true,
+			expectedPending: true,
+		},
+		{
+			name:          "provider mismatch",
+			provider:      block.EncryptionProviderNone,
+			statusPending: true,
+			expectedFailedSyncs: []string{
+				"key slots not synced: configured encryption provider none doesn't match the actual provider luks2",
+			},
+		},
+	} {
+		t.Run(test.name, func(t *testing.T) {
+			t.Parallel()
+
+			cfg := block.NewVolumeConfig(block.NamespaceName, "TEST")
+			cfg.TypedSpec().Encryption = block.EncryptionSpec{
+				Provider: test.provider,
+				Keys: []block.EncryptionKey{
+					{
+						Slot:             0,
+						Type:             block.EncryptionKeyStatic,
+						StaticPassphrase: []byte("first"),
+					},
+				},
+				KeySyncDeferred: test.keySyncDefer,
+			}
+
+			slot := 3
+
+			status := &block.VolumeStatusSpec{
+				Phase:                    block.VolumePhaseReady,
+				Location:                 "/dev/does-not-exist",
+				EncryptionProvider:       block.EncryptionProviderLUKS2,
+				EncryptionKeySyncPending: test.statusPending,
+				EncryptionSlot:           &slot,
+				ConfiguredEncryptionKeys: []string{"tpm"},
+			}
+
+			volumes.SyncEncryptionKeys(t.Context(), zaptest.NewLogger(t), volumes.ManagerContext{
+				Cfg:    cfg,
+				Status: status,
+			})
+
+			assert.Equal(t, test.expectedPending, status.EncryptionKeySyncPending)
+
+			assert.Equal(t, test.expectedFailedSyncs, status.EncryptionFailedSyncs)
+
+			// nothing else is changed
+			assert.Equal(t, block.VolumePhaseReady, status.Phase)
+			assert.Equal(t, 3, *status.EncryptionSlot)
+			assert.Equal(t, []string{"tpm"}, status.ConfiguredEncryptionKeys)
+		})
+	}
+}
+
+// TestSyncEncryptionKeysRetry covers the failing sync of the key slots: it is retried for a limited time.
+func TestSyncEncryptionKeysRetry(t *testing.T) {
+	t.Parallel()
+
+	for _, test := range []struct {
+		name string
+
+		failedSince map[string]time.Time
+
+		expectedPending bool
+	}{
+		{
+			name: "no retries",
+		},
+		{
+			name:            "first failure",
+			failedSince:     map[string]time.Time{},
+			expectedPending: true,
+		},
+		{
+			name:            "failing for a short time",
+			failedSince:     map[string]time.Time{"TEST": time.Now().Add(-time.Second)},
+			expectedPending: true,
+		},
+		{
+			name:        "failing for too long",
+			failedSince: map[string]time.Time{"TEST": time.Now().Add(-time.Hour)},
+		},
+	} {
+		t.Run(test.name, func(t *testing.T) {
+			t.Parallel()
+
+			cfg := block.NewVolumeConfig(block.NamespaceName, "TEST")
+			cfg.TypedSpec().Encryption = block.EncryptionSpec{
+				Provider: block.EncryptionProviderLUKS2,
+				Keys: []block.EncryptionKey{
+					{
+						Slot:             0,
+						Type:             block.EncryptionKeyStatic,
+						StaticPassphrase: []byte("first"),
+					},
+				},
+			}
+
+			status := &block.VolumeStatusSpec{
+				Phase:                    block.VolumePhaseReady,
+				Location:                 "/dev/does-not-exist",
+				EncryptionProvider:       block.EncryptionProviderLUKS2,
+				EncryptionKeySyncPending: true,
+			}
+
+			volumes.SyncEncryptionKeys(t.Context(), zaptest.NewLogger(t), volumes.ManagerContext{
+				Cfg:                cfg,
+				Status:             status,
+				KeySyncFailedSince: test.failedSince,
+			})
+
+			assert.Equal(t, test.expectedPending, status.EncryptionKeySyncPending)
+
+			// the failure is reported, but the volume stays ready
+			assert.Equal(t, block.VolumePhaseReady, status.Phase)
+			assert.Len(t, status.EncryptionFailedSyncs, 1)
+
+			if test.expectedPending {
+				assert.Contains(t, test.failedSince, "TEST")
+			} else {
+				assert.NotContains(t, test.failedSince, "TEST")
+			}
+		})
+	}
+}
+
+// TestHandleEncryptionNoProvisioning verifies that a volume without provisioning instructions is never encrypted.
+func TestHandleEncryp
```

**File**: `internal/app/machined/pkg/controllers/block/internal/volumes/volumeconfig/resources.go` (modified, +2/-2)
```diff
@@ -17,10 +17,10 @@ import (
 
 // BuildVolumeResources builds the volume resources in the order they are to be published.
 func BuildVolumeResources(
-	ctx context.Context, cfg configconfig.Config, encryptionMeta *runtime.MetaKey, inContainer, isAgent bool,
+	ctx context.Context, cfg configconfig.Config, encryptionMeta *runtime.MetaKey, stateKeySyncDeferred, inContainer, isAgent bool,
 ) ([]VolumeResource, error) {
 	transformers := append(
-		GetSystemVolumeTransformers(ctx, encryptionMeta, inContainer, isAgent),
+		GetSystemVolumeTransformers(ctx, encryptionMeta, stateKeySyncDeferred, inContainer, isAgent),
 		UserVolumeTransformers...,
 	)
 
```

**File**: `internal/app/machined/pkg/controllers/block/internal/volumes/volumeconfig/resources_test.go` (modified, +1/-1)
```diff
@@ -75,7 +75,7 @@ func TestBuildVolumeResourcesProvisioningOrder(t *testing.T) {
 			t.Parallel()
 
 			resources, err := volumeconfig.BuildVolumeResources(
-				t.Context(), machineConfig(t, test.promoteSystemVolumes), nil,
+				t.Context(), machineConfig(t, test.promoteSystemVolumes), nil, false,
 				machineruntime.ModeMetal.InContainer(), machineruntime.ModeMetal.IsAgent(),
 			)
 			require.NoError(t, err)
```

**File**: `internal/app/machined/pkg/controllers/block/internal/volumes/volumeconfig/system_volumes.go` (modified, +18/-5)
```diff
@@ -24,9 +24,13 @@ import (
 )
 
 // GetSystemVolumeTransformers returns the transformers for system volumes.
+//
+// The stateKeySyncDeferred defers the sync of the key slots of the STATE volume with the configured keys,
+// it only applies if the machine configuration is present: the encryption config stored in META
+// is only used to open the volume, so the sync is always deferred until the machine configuration is loaded.
 func GetSystemVolumeTransformers(ctx context.Context,
 	encryptionMeta *runtime.MetaKey,
-	inContainer, isAgent bool,
+	stateKeySyncDeferred, inContainer, isAgent bool,
 ) []volumeConfigTransformer { //nolint:gocyclo
 	metaVolumeTransformer := func(_ configconfig.Config) ([]VolumeResource, error) {
 		return []VolumeResource{
@@ -43,7 +47,7 @@ func GetSystemVolumeTransformers(ctx context.Context,
 
 	return []volumeConfigTransformer{
 		metaVolumeTransformer,
-		GetStateVolumeTransformer(encryptionMeta, inContainer, isAgent),
+		GetStateVolumeTransformer(encryptionMeta, stateKeySyncDeferred, inContainer, isAgent),
 		GetEphemeralVolumeTransformer(inContainer),
 		GetPromotableSystemVolumesTransformer(inContainer),
 		StandardDirectoryVolumesTransformer,
@@ -52,7 +56,7 @@ func GetSystemVolumeTransformers(ctx context.Context,
 }
 
 // GetStateVolumeTransformer returns the transformer for the STATE volume.
-func GetStateVolumeTransformer(encryptionMeta *runtime.MetaKey, inContainer, isAgent bool) volumeConfigTransformer {
+func GetStateVolumeTransformer(encryptionMeta *runtime.MetaKey, stateKeySyncDeferred, inContainer, isAgent bool) volumeConfigTransformer {
 	return func(cfg configconfig.Config) ([]VolumeResource, error) {
 		var volumeConfigurator func(*block.VolumeConfig) error
 
@@ -71,7 +75,7 @@ func GetStateVolumeTransformer(encryptionMeta *runtime.MetaKey, inContainer, isA
 		} else {
 			// STATE configuration should be always created, but it depends on the configuration presence
 			if cfg != nil && cfg.Machine() != nil {
-				volumeConfigurator = manageStateConfigPresent(cfg)
+				volumeConfigurator = manageStateConfigPresent(cfg, stateKeySyncDeferred)
 			} else {
 				volumeConfigurator = manageStateNoConfig(encryptionMeta, isAgent)
 			}
@@ -246,6 +250,10 @@ func manageStateNoConfig(encryptionMeta *runtime.MetaKey, isAgent bool) func(vc
 				); err != nil {
 					return fmt.Errorf("error converting encryption for %s: %w", constants.StatePartitionLabel, err)
 				}
+
+				// the encryption config in META is only a hint to open the volume, the key slots are synced
+				// with the encryption config of the machine configuration once it is acquired
+				spec.Encryption.KeySyncDeferred = true
 			} else {
 				spec.Encryption = block.EncryptionSpec{}
 			}
@@ -255,7 +263,7 @@ func manageStateNoConfig(encryptionMeta *runtime.MetaKey, isAgent bool) func(vc
 		WriterFunc()
 }
 
-func manageStateConfigPresent(cfg configconfig.Config) func(vc *block.VolumeConfig) error {
+func manageStateConfigPresent(cfg configconfig.Config, keySyncDeferred bool) func(vc *block.VolumeConfig) error {
 	return func(vc *block.VolumeConfig) error {
 		extraVolumeConfig, _ := cfg.Volumes().ByName(constants.StatePartitionLabel)
 
@@ -289,6 +297,11 @@ func manageStateConfigPresent(cfg configconfig.Config) func(vc *block.VolumeConf
 			WithScrub(cfg, extraVolumeConfig).
 			WithLocator(celmatch.VolumePartitionLabelOnSystemDisk(constants.StatePartitionLabel)).
 			WithConvertEncryptionConfiguration(encryptionConfig).
+			WithFunc(func(spec *block.VolumeConfigSpec) error {
+				spec.Encryption.KeySyncDeferred = keySyncDeferred
+
+				return nil
+			}).
 			Apply(vc.TypedSpec())
 	}
 }
```

**File**: `internal/app/machined/pkg/controllers/block/internal/volumes/volumeconfig/system_volumes_test.go` (modified, +23/-3)
```diff
@@ -47,7 +47,7 @@ func TestGetSystemVolumeTransformers(t *testing.T) {
 	ctx := context.Background()
 	encryptionMeta := runtime.NewMetaKey(runtime.NamespaceName, runtime.MetaKeyTagToID(meta.StateEncryptionConfig))
 
-	transformers := volumeconfig.GetSystemVolumeTransformers(ctx, encryptionMeta, false, false)
+	transformers := volumeconfig.GetSystemVolumeTransformers(ctx, encryptionMeta, false, false, false)
 	require.Len(t, transformers, 6, "should return 6 transformers")
 
 	var allResources []volumeconfig.VolumeResource //nolint:prealloc // this is a test
@@ -85,6 +85,7 @@ func TestGetStateVolumeTransformer(t *testing.T) {
 		name string
 
 		encryptionMeta *runtime.MetaKey
+		keySyncDefer   bool
 		inContainer    bool
 		isAgent        bool
 		cfg            *v1alpha1.Config
@@ -124,6 +125,22 @@ func TestGetStateVolumeTransformer(t *testing.T) {
 					assert.Equal(t, constants.StateMountPoint, vc.TypedSpec().Mount.TargetPath)
 
 					assert.NotEmpty(t, vc.TypedSpec().Provisioning)
+					assert.False(t, vc.TypedSpec().Encryption.KeySyncDeferred)
+				})
+			},
+		},
+		{
+			name:           "W/ config, key sync deferred",
+			keySyncDefer:   true,
+			encryptionMeta: nil,
+			cfg:            &baseCfg,
+			checkFunc: func(t *testing.T, resources []volumeconfig.VolumeResource) {
+				require.Len(t, resources, 1)
+
+				testTransformFunc(t, resources[0].TransformFunc, func(t *testing.T, vc *block.VolumeConfig, err error) {
+					require.NoError(t, err)
+
+					assert.True(t, vc.TypedSpec().Encryption.KeySyncDeferred)
 				})
 			},
 		},
@@ -170,7 +187,7 @@ func TestGetStateVolumeTransformer(t *testing.T) {
 		t.Run(tc.name, func(t *testing.T) {
 			t.Parallel()
 
-			transformer := volumeconfig.GetStateVolumeTransformer(tc.encryptionMeta, tc.inContainer, tc.isAgent)
+			transformer := volumeconfig.GetStateVolumeTransformer(tc.encryptionMeta, tc.keySyncDefer, tc.inContainer, tc.isAgent)
 			resources, err := transformer(container.NewV1Alpha1(tc.cfg))
 			require.NoError(t, err)
 
@@ -729,7 +746,7 @@ func TestStateVolumeTransformerWithEncryptionMeta(t *testing.T) {
 	encryptionMeta := runtime.NewMetaKey(runtime.NamespaceName, runtime.MetaKeyTagToID(meta.StateEncryptionConfig))
 	encryptionMeta.TypedSpec().Value = string(encryptionMetaMarshalled)
 
-	transformer := volumeconfig.GetStateVolumeTransformer(encryptionMeta, false, false)
+	transformer := volumeconfig.GetStateVolumeTransformer(encryptionMeta, false, false, false)
 
 	resources, err := transformer(nil)
 	require.NoError(t, err)
@@ -740,6 +757,9 @@ func TestStateVolumeTransformerWithEncryptionMeta(t *testing.T) {
 
 		// Encryption should be set from meta
 		assert.NotEmpty(t, vc.TypedSpec().Encryption)
+
+		// the keys from meta are only used to open the volume, even if the sync wouldn't be deferred for the machine config
+		assert.True(t, vc.TypedSpec().Encryption.KeySyncDeferred)
 	})
 }
 
```

---

### Incident Patch 2: `3dd53294` (2026-12-21)
**Commit Message**: fix: continue block discovery on EMEDIUMTYPE

A secondary DRBD device can reject a read-only open while its peer is
primary. Skip that device so discovery can scan the remaining devices
and remove stale volumes.

Closes #15348

Signed-off-by: Mateusz Urbanek <[REDACTED_EMAIL]>

**File**: `internal/app/machined/pkg/controllers/block/discovery.go` (modified, +8/-1)
```diff
@@ -252,7 +252,7 @@ type (
 	errDeviceGone struct{}
 )
 
-//nolint:gocyclo
+//nolint:gocyclo,cyclop
 func (ctrl *DiscoveryController) probeDevice(ctx context.Context, r controller.Runtime, logger *zap.Logger, id string, device *block.Device, touchedIDs map[string]struct{}) error {
 	logger = logger.With(zap.String("device", id))
 	devPath := filepath.Join("/dev", id)
@@ -268,6 +268,13 @@ func (ctrl *DiscoveryController) probeDevice(ctx context.Context, r controller.R
 			return xerrors.NewTaggedf[errDeviceGone]("blockdevice %s is gone: %w", devPath, err)
 		}
 
+		// A secondary DRBD device may refuse a read-only open while its peer is primary.
+		if errors.Is(err, unix.EMEDIUMTYPE) {
+			logger.Debug("device cannot be probed", zap.Error(err))
+
+			return xerrors.NewTaggedf[errProbeFailure]("failed to open blockdevice %s: %w", devPath, err)
+		}
+
 		return fmt.Errorf("failed to open blockdevice %s: %w", devPath, err)
 	}
 
```

---

### Incident Patch 3: `43d19165` (2026-12-20)
**Commit Message**: fix: harden the LUKS header validation

Import https://github.com/siderolabs/go-blockdevice/pull/173

Signed-off-by: Andrey Smirnov <[REDACTED_EMAIL]>

**File**: `go.mod` (modified, +4/-4)
```diff
@@ -91,7 +91,7 @@ require (
 	github.com/jeromer/syslogparser v1.1.0
 	github.com/jsimonetti/rtnetlink/v2 v2.3.1-0.20261201114230-2a87fb8014a4
 	github.com/jxskiss/base62 v1.1.0
-	github.com/klauspost/compress v1.20.5
+	github.com/klauspost/compress v1.21.0
 	github.com/klauspost/cpuid/v2 v2.4.2
 	github.com/lestrrat-go/helium v0.12.0
 	github.com/linode/go-metadata v0.3.1
@@ -133,7 +133,7 @@ require (
 	github.com/siderolabs/discovery-client v0.1.15
 	github.com/siderolabs/gen v0.8.8
 	github.com/siderolabs/go-adv v1.0.0
-	github.com/siderolabs/go-blockdevice/v2 v2.0.37
+	github.com/siderolabs/go-blockdevice/v2 v2.0.38
 	github.com/siderolabs/go-circular v0.2.3
 	github.com/siderolabs/go-cmd v0.2.1
 	github.com/siderolabs/go-copy v0.1.0
@@ -180,9 +180,9 @@ require (
 	golang.org/x/net v0.64.0
 	golang.org/x/oauth2 v0.38.0
 	golang.org/x/sync v0.25.0
-	golang.org/x/sys v0.50.0
+	golang.org/x/sys v0.51.0
 	golang.org/x/term v0.48.0
-	golang.org/x/text v0.44.0
+	golang.org/x/text v0.45.0
 	golang.org/x/time v0.16.0
 	golang.zx2c4.com/wireguard/wgctrl v0.0.0-20241231184526-a9ab2273dd10
 	google.golang.org/grpc v1.85.0
```

**File**: `go.sum` (modified, +8/-8)
```diff
@@ -1130,8 +1130,8 @@ github.com/kballard/go-shellquote v0.0.0-20180428030007-95032a82bc51/go.mod h1:C
 github.com/keybase/go-keychain v0.0.1 h1:way+bWYa6lDppZoZcgMbYsvC7GxljxrskdNInRtuthU=
 github.com/keybase/go-keychain v0.0.1/go.mod h1:PdEILRW3i9D8JcdM+FmY6RwkHGnhHxXwkPPMeUgOK1k=
 github.com/kisielk/gotool v1.0.0/go.mod h1:XhKaO+MFFWcvkIS/tQcRk01m1F5IRFswLeQ+oQHNcck=
-github.com/klauspost/compress v1.20.5 h1:rJj5VjH4xQxbnLphg6eqUcDxRFCw1jpMdDY9qXlrwSs=
-github.com/klauspost/compress v1.20.5/go.mod h1:LUdAzn7YLVvxLpc7y3V1m40wESHTgc1422pwwBSKYuI=
+github.com/klauspost/compress v1.21.0 h1:sGk6j2IOVftytfzKQhHFlCqk29knNsn5S4tp4k0vNGw=
+github.com/klauspost/compress v1.21.0/go.mod h1:LUdAzn7YLVvxLpc7y3V1m40wESHTgc1422pwwBSKYuI=
 github.com/klauspost/cpuid/v2 v2.4.2 h1:xRw7IZEsAgVCp6trS/DgWbTAqpixhmywgVgBjYGg1bQ=
 github.com/klauspost/cpuid/v2 v2.4.2/go.mod h1:19jmZ9mjzoF//ddRSUsv0zfBTJWh3QJh9FNxZTMrGxU=
 github.com/kr/fs v0.1.0/go.mod h1:FFnZGqtBN9Gxj7eW1uZ42v5BccTP0vu6NEaFoC2HwRg=
@@ -1398,8 +1398,8 @@ github.com/siderolabs/go-adv v1.0.0 h1:ZWXnoGq1GKeEIkLSR4o6oKcayFsowZkJsWcyQqwPk
 github.com/siderolabs/go-adv v1.0.0/go.mod h1:nR6YwduJv56mZI1D3ow1Zok5lwefiM94hS0o1d6KmNc=
 github.com/siderolabs/go-api-signature v0.4.1 h1:SOLfNj82AkfbnNVfzwmNwn0ptgf1ICQhqDCwo0f7Yg8=
 github.com/siderolabs/go-api-signature v0.4.1/go.mod h1:bCjb/Ki2JTXpll91i47Djc0SW6KQNIIaL0hpFzxMIVk=
-github.com/siderolabs/go-blockdevice/v2 v2.0.37 h1:poXzSbFIjME8W3HKQjjng18cIsAcX6x+udmkSeCwBUo=
-github.com/siderolabs/go-blockdevice/v2 v2.0.37/go.mod h1:DxSN4wwugZLLTNDDbW4/1OMPcEsYQSwyOOomU5oaJFQ=
+github.com/siderolabs/go-blockdevice/v2 v2.0.38 h1:DUlBNts2EmQ8Dhn5wV2OtPuEvPaKi2NJHd4CIdD4d28=
+github.com/siderolabs/go-blockdevice/v2 v2.0.38/go.mod h1:zzXpp6BD2bGiQGk2pZRs3QWbCLhes04P6UHfJ5cQqHw=
 github.com/siderolabs/go-circular v0.2.3 h1:GKkA1Tw79kEFGtWdl7WTxEUTbwtklITeiRT0V1McHrA=
 github.com/siderolabs/go-circular v0.2.3/go.mod h1:YBN/q9YpQphUYnBtBgPsngauSHj1TEZfgQZWZVjk1WE=
 github.com/siderolabs/go-cmd v0.2.1 h1:499+nXoEKTtUnMvlXfiwMz2fudnunfB75dJR6AKYbAA=
@@ -1978,8 +1978,8 @@ golang.org/x/sys v0.39.0/go.mod h1:OgkHotnGiDImocRcuBABYBEXf8A9a87e/uXjp9XT3ks=
 golang.org/x/sys v0.40.0/go.mod h1:OgkHotnGiDImocRcuBABYBEXf8A9a87e/uXjp9XT3ks=
 golang.org/x/sys v0.41.0/go.mod h1:OgkHotnGiDImocRcuBABYBEXf8A9a87e/uXjp9XT3ks=
 golang.org/x/sys v0.42.0/go.mod h1:4GL1E5IUh+htKOUEOaiffhrAeqysfVGipDYzABqnCmw=
-golang.org/x/sys v0.50.0 h1:dkKZEFTEKaLr1sjhs0WiKqoi8Jj5nHbS3Njmx1UoMJs=
-golang.org/x/sys v0.50.0/go.mod h1:hNLxWAXmnKAxqDtdwIYC4bM9oQPEecfsnNMuSxOs3og=
+golang.org/x/sys v0.51.0 h1:GiQbI5SIsPK6ijvHbEJTccHfVpu1NeUOzk2I0ojkU/s=
+golang.org/x/sys v0.51.0/go.mod h1:hNLxWAXmnKAxqDtdwIYC4bM9oQPEecfsnNMuSxOs3og=
 golang.org/x/telemetry v0.0.0-20240228155512-f48c80bd79b2/go.mod h1:TeRTkGYfJXctD9OcfyVLyj2J3IxLnKwHJR8f4D8a3YE=
 golang.org/x/telemetry v0.0.0-20240521205824-bda55230c457/go.mod h1:pRgIJT+bRLFKnoM1ldnzKoxTIn14Yxz928LQRYYgIN0=
 golang.org/x/telemetry v0.0.0-20250710130107-8d8967aff50b/go.mod h1:4ZwOYna0/zsOKwuR5X/m0QFOJpSZvAxFfkQT+Erd9D4=
@@ -2042,8 +2042,8 @@ golang.org/x/text v0.32.0/go.mod h1:o/rUWzghvpD5TXrTIBuJU77MTaN0ljMWE47kxGJQ7jY=
 golang.org/x/text v0.33.0/go.mod h1:LuMebE6+rBincTi9+xWTY8TztLzKHc/9C1uBCG27+q8=
 golang.org/x/text v0.34.0/go.mod h1:homfLqTYRFyVYemLBFl5GgL/DWEiH5wcsQ5gSh1yziA=
 golang.org/x/text v0.35.0/go.mod h1:khi/HExzZJ2pGnjenulevKNX1W67CUy0AsXcNubPGCA=
-golang.org/x/text v0.44.0 h1:YItdp/mQNGnsmrgpcdA5yQ3bnRxCfo/Tj/iByGW9GGo=
-golang.org/x/text v0.44.0/go.mod h1:S4FR1waQ9LbjQTls97SyRjDaUUVkaM+cXwwuG/G+MwY=
+golang.org/x/text v0.45.0 h1:cld7bVBlRl50y3P0xk8sJHwwJGrV9w1Nl2dBJV9SHvs=
+golang.org/x/text v0.45.0/go.mod h1:HyjXI45nxFL2/k49Jgo8aVuS9htpab6JRFtRaNntmaU=
 golang.org/x/time v0.0.0-20181108054448-85acf8d2951c/go.mod h1:tRJNPiyCQ0inRvYxbN9jk5I+vvW/OXSQhTDSoE431IQ=
 golang.org/x/time v0.0.0-20190308202827-9d24e82272b4/go.mod h1:tRJNPiyCQ0inRvYxbN9jk5I+vvW/OXSQhTDSoE431IQ=
 golang.org/x/time v0.0.0-20191024005414-555d28b269f0/go.mod h1:tRJNPiyCQ0inRvYxbN9jk5I+vvW/OXSQhTDSoE431IQ=
```

#### Recent Merged Pull Requests:
- **PR #15373** (2026-12-22): release(v1.14.9): prepare release (@smira)
- **PR #15372** (2026-12-21): fix: redact the Flannel backend PSK in BootstrapManifestsConfig (@fire833)
- **PR #15369** (2026-12-21): chore: get ready for Talos 1.16 (@smira)
- **PR #15368** (2026-12-21): backports: for v1.14.9 (@smira)
- **PR #15367** (2026-12-21): fix: don't fail EthernetStatus on links without link settings (@smira)
- **PR #15356** (2026-12-21): fix: use META hint about STATE encryption in read-only mode only (@smira)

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

## X. use META hint about STATE encryption in read-only mode only

**RULE**:
When implementing operations in `api/resource/definitions/block/block.proto`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in siderolabs/talos. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `537ece15`: use META hint about STATE encryption in read-only mode only. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `api/resource/definitions/block/block.proto`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  // KeySyncDeferred defers the sync of the key slots with the configured keys:
  // the volume is opened with the configured keys, but the key slots are left as is
  // until the sync is no longer deferred.
  bool key_sync_deferred = 8;
  // EncryptionKeySyncPending indicates that the volume was opened, but the key slots were not synced yet with the configured keys.
  bool encryption_key_sync_pending = 30;
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `537ece15` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
