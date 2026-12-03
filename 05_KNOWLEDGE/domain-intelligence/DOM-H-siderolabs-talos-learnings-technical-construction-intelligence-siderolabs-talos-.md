# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: siderolabs-talos-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "siderolabs-talos-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T03:55:16.539Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-siderolabs-talos-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [siderolabs-talos-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T03:55:16.539Z`  
> **Learning ID**: `LEARN-EVO-siderolabs-talos-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), B (Product Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from siderolabs-talos-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/siderolabs-talos-learnings.md`  
> **Source**: github ([https://github.com/siderolabs/talos](https://github.com/siderolabs/talos))  
> **Source Version**: `dfb98ab8`  
> **License**: MPL-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T03:55:10.092Z  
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
> **Harvest Timestamp**: 2026-12-03T03:55:09.923Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `siderolabs/talos`
- **Description**: Talos Linux is a modern Linux distribution built for Kubernetes.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 11627 stars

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
		constants.KernelParamEnforceModuleSigVerify,
	} {
		if c := procfs.ProcCmdline().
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
	"fmt"
	"path/filepath"
	"sync"

	"go.uber.org/zap"
	"google.golang.org/grpc"
	"google.golang.org/grpc/codes"
	"google.golang.org/grpc/status"

	"github.com/siderolabs/talos/internal/app/machined/pkg/runtime"
	"github.com/siderolabs/talos/internal/app/machined/pkg/system/pid"
	"github.com/siderolabs/talos/internal/pkg/install"
	"github.com/siderolabs/talos/pkg/machinery/api/machine"
	blockres "github.com/siderolabs/talos/pkg/machinery/resources/block"
	crires "github.com/siderolabs/talos/pkg/machinery/resources/cri"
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
)

// CPU manager policy names (see k8s.io/kubernetes/pkg/kubelet/cm/cpumanager).
const (
	CPUManagerPolicyNone   = "none"
	CPUManagerPolicyStatic = "static"

	strictCPUReservationOption = "strict-cpu-reservation"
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
		Policy:       cmp.Or(cfg.CPUManagerPolicy, CPUManagerPolicyNone),
		ReservedCPUs: reservedCPUs,
	}

	if value, ok := cfg.CPUManagerPolicyOptions[strictCPUReservationOption]; ok {
		result.StrictCPUReservation, err = strconv.ParseBool(value)
		if err != nil {
			return CPUManagerConfig{}, fmt.Errorf("failed to parse %s policy option %q: %w", strictCPUReservationOption, value, err)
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

	if cfg.Policy != CPUManagerPolicyStatic {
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
				selinuxLabel: constants.KubernetesAPIServerConfigDirSELinuxLabel,
				uid:          constants.KubernetesAPIServerRunUser,
				gid:          constants.KubernetesAPIServerRunGroup,
				configs:      apiServerConfigFiles,
				kubeconfigs:  apiServerKubeconfigs,
			},
			{
				name:         "kube-scheduler",
				directory:    constants.KubernetesSchedulerConfigDir,
				selinuxLabel: constants.KubernetesSchedulerConfigDirSELinuxLabel,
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

// apiServerWebhookKubeconfigs returns the webhook kubeconfigs to be rendered for kube-apiserver.
func a
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #15170** (2026-12-02): **fix: validate imager profile sector size, extensions and embedded config**
  *Symptoms*: This replicates some of the validation changes made in image-factory earlier: https://github.com/siderolabs/image-factory/pull/646  Validate the profile before the build starts:  * accept only 512 and 4096 as the disk image sector size * reject duplicate system extensions * require the embedded machine configuration to be well-formed YAML 
  **Post-Mortem & Fix Analysis**:
  > Future work should be keeping a strict list of extensions and validating these, both in schematics in the factory and here in the imager.

- **Issue #15169** (2026-12-02): **fix: ignore dashboard footer clicks outside its row**
  *Symptoms*: There's a mouse event handling bug in the talosctl dashboard. If you click somewhere in the middle of the screen, the dashboard will switch to another tab, if the X position matches the X_min;X_max range of a tab's text in the footer, regardless of the Y position.  This PR fixes it.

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

### Incident Patch 1: `7851c3d3` (2026-12-01)
**Commit Message**: fix: bound the filesystem sync in SafeUnmount

The filesystem was synced before the unmount timeout started, so a sync
blocked on an unresponsive filesystem (an unreachable NFS server, a
wedged rbd device) hung the unmount forever, e.g. `unmountPodMounts` on
shutdown, without the timeout or the force unmount ever kicking in.

Sync and unmount under the same timeout, skip the sync on the force
attempt (so that NFS aborts the pending requests), and detach the
mount with MNT_DETACH if it still can't be unmounted.

Fixes #14554
Fixes #14990

Signed-off-by: Andrey Smirnov <[REDACTED_EMAIL]>

**File**: `internal/pkg/mount/v3/unmount.go` (modified, +107/-58)
```diff
@@ -13,6 +13,7 @@ import (
 	"path/filepath"
 	"strconv"
 	"strings"
+	"sync/atomic"
 	"time"
 
 	"golang.org/x/sys/unix"
@@ -41,66 +42,129 @@ func trySyncMount(target string) error {
 	return nil
 }
 
-func unmountLoop(ctx context.Context, printer func(string, ...any), target string, flags int, timeout time.Duration, extraMessage string) (bool, error) {
-	errCh := make(chan error, 1)
+// Unmount timeouts, variables to be overridden in tests.
+var (
+	// unmountTimeout bounds the regular unmount attempt, including the filesystem sync.
+	unmountTimeout = 90 * time.Second
+	// unmountForceTimeout bounds the unmount attempt with the force flag.
+	unmountForceTimeout = 10 * time.Second
+)
 
-	// we need to try to sync fs before
-	if err := trySyncMount(target); err != nil {
-		printer("sync failed: %s", err)
-	}
+// unmountLoop runs a single unmount attempt in the background, waiting for it for up to timeout.
+//
+// If sync is set, the filesystem is synced before unmounting. The sync blocks for as long as the
+// backing storage doesn't respond (e.g. an unreachable NFS server or a wedged block device), so it
+// runs under the same timeout as the unmount.
+//
+// It returns false if the attempt timed out. A syscall stuck in the kernel can't be interrupted, so
+// the attempt is abandoned: if it is still syncing, it skips the unmount once the sync returns, as
+// by then the caller has moved on (and might have detached the target).
+//
+//nolint:gocyclo
+func unmountLoop(ctx context.Context, printer func(string, ...any), target string, flags int, sync bool, timeout time.Duration, extraMessage string) (bool, error) {
+	var abandoned atomic.Bool
+
+	syncCh := make(chan error, 1)
+	errCh := make(chan error, 1)
 
 	go func() {
+		if sync {
+			syncCh <- trySyncMount(target)
+		}
+
+		if abandoned.Load() {
+			return
+		}
+
 		errCh <- unix.Unmount(target, flags)
 	}()
 
+	defer abandoned.Store(true)
+
+	syncing := sync
 	start := time.Now()
 
 	progressTicker := time.NewTicker(timeout / 5)
 	defer progressTicker.Stop()
 
-unmountLoop:
 	for {
 		select {
 		case <-ctx.Done():
 			return true, ctx.Err()
+		case err := <-syncCh:
+			syncing = false
+
+			if err != nil {
+				printer("sync failed: %s", err)
+			}
 		case err := <-errCh:
 			return true, err
 		case <-progressTicker.C:
 			timeLeft := timeout - time.Since(start)
 
 			if timeLeft <= 0 {
-				break unmountLoop
+				return false, nil
 			}
 
-			printer("unmounting %s%s is taking longer than expected, still waiting for %s", target, extraMessage, timeLeft)
+			if syncing {
+				printer("syncing %s before unmounting is taking longer than expected, still waiting for %s", target, timeLeft)
+			} else {
+				printer("unmounting %s%s is taking longer than expected, still waiting for %s", target, extraMessage, timeLeft)
+			}
 		}
 	}
+}
+
+// unmountWithForce unmounts target, retrying with the force flag if the regular unmount doesn't complete in time.
+//
+// hung reports whether the regular unmount timed out, i.e. the filesystem doesn't respond. It is false
+// if the context is canceled during the forced attempt, so that the caller doesn't detach the target.
+func unmountWithForce(ctx context.Context, printer func(string, ...any), target string) (hung bool, err error) {
+	ok, err := unmountLoop(ctx, printer, target, 0, true, unmountTimeout, "")
+	if ok {
+		// the unmount syscall completed within the timeout: a hung unmount is the only case
+		// the force flag can help with, otherwise the result (success or e.g. EBUSY) is final.
+		return false, err
+	}
+
+	// The sync is skipped: it is likely what hangs, and an unmount with the force flag aborts
+	// the pending requests of a network filesystem (e.g. NFS), which unblocks it.
+	printer("unmounting %s with force", target)
+
+	ok, err = unmountLoop(ctx, printer, target, unix.MNT_FORCE, false, unmountForceTimeout, " with force flag")
 
-	return false, nil
+	switch {
+	case !ok:
+		return true, fmt.Errorf("unmounting %s with force flag timed out", target)
+	case err != nil && ctx.Err() != nil:
+		// the caller is aborting the operation: report the cancellation, the mount shouldn't be detached
+		return false, err
+	default:
+		// any error (including EINVAL if the hung unmount has already removed the target from the mount tree)
+		// is left for the caller to handle by detaching the target
+		return true, err
+	}
 }
 
-// SafeUnmount unmounts the target path, first without force, then with force if the first attempt fails.
+// SafeUnmount unmounts the target path, making sure that unmounting has a finite operation timeout.
 //
-// It makes sure that unmounting has a finite operation timeout.
+// The filesystem is synced and unmounted first. If that doesn't complete in time (the filesystem
+// doesn't respond, e.g. an unreachable NFS server or a wedged block device), it is unmounted with
+// the force flag, and if that fails as well, it is detached with MNT_DETACH: it leaves the
+// mount tree immediately (so t
```

**File**: `internal/pkg/mount/v3/unmount_internal_test.go` (added, +161/-0)
```diff
@@ -0,0 +1,161 @@
+// This Source Code Form is subject to the terms of the Mozilla Public
+// License, v. 2.0. If a copy of the MPL was not distributed with this
+// file, You can obtain one at http://mozilla.org/MPL/2.0/.
+
+//go:build linux
+
+package mount
+
+import (
+	"bufio"
+	"context"
+	"fmt"
+	"os"
+	"path/filepath"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"golang.org/x/sys/unix"
+)
+
+// mountHungFUSE mounts a FUSE filesystem without a server on target.
+//
+// The init request is never answered, so any operation on the filesystem (e.g. opening it to
+// sync it before unmounting) blocks until the connection is aborted by an unmount with
+// the force flag.
+func mountHungFUSE(t *testing.T, target string) {
+	t.Helper()
+
+	fuseFD, err := unix.Open("/dev/fuse", unix.O_RDWR|unix.O_CLOEXEC, 0)
+	if err != nil {
+		t.Skipf("FUSE is not available: %v", err)
+	}
+
+	t.Cleanup(func() { unix.Close(fuseFD) }) //nolint:errcheck
+
+	if err = unix.Mount("hung", target, "fuse", 0, fmt.Sprintf("fd=%d,rootmode=40000,user_id=0,group_id=0", fuseFD)); err != nil {
+		if err == unix.ENODEV {
+			t.Skip("FUSE is not available")
+		}
+
+		require.NoError(t, err)
+	}
+
+	t.Cleanup(func() { unix.Unmount(target, unix.MNT_DETACH) }) //nolint:errcheck
+}
+
+func isMountPoint(t *testing.T, target string) bool {
+	t.Helper()
+
+	f, err := os.Open("/proc/self/mounts")
+	require.NoError(t, err)
+
+	defer f.Close() //nolint:errcheck
+
+	scanner := bufio.NewScanner(f)
+	for scanner.Scan() {
+		if fields := strings.Fields(scanner.Text()); len(fields) >= 2 && fields[1] == target {
+			return true
+		}
+	}
+
+	require.NoError(t, scanner.Err())
+
+	return false
+}
+
+// shortenUnmountTimeouts overrides the package-level unmount timeouts for the duration of the test.
+func shortenUnmountTimeouts(t *testing.T) {
+	t.Helper()
+
+	origTimeout, origForceTimeout := unmountTimeout, unmountForceTimeout
+	unmountTimeout, unmountForceTimeout = time.Second, time.Second
+
+	t.Cleanup(func() { unmountTimeout, unmountForceTimeout = origTimeout, origForceTimeout })
+}
+
+//nolint:paralleltest // overrides package-level timeouts
+func TestSafeUnmountHungFilesystem(t *testing.T) {
+	if os.Geteuid() != 0 {
+		t.Skip("requires root for mount operations")
+	}
+
+	shortenUnmountTimeouts(t)
+
+	for _, test := range []struct {
+		name      string
+		recursive bool
+	}{
+		{name: "target"},
+		{name: "submount", recursive: true},
+	} {
+		t.Run(test.name, func(t *testing.T) {
+			target := t.TempDir()
+			hung := target
+
+			if test.recursive {
+				require.NoError(t, unix.Mount("tmpfs", target, "tmpfs", 0, ""))
+				t.Cleanup(func() { unix.Unmount(target, unix.MNT_DETACH) }) //nolint:errcheck
+
+				hung = filepath.Join(target, "sub")
+				require.NoError(t, os.Mkdir(hung, 0o755))
+			}
+
+			mountHungFUSE(t, hung)
+
+			var messages []string
+
+			printer := func(format string, args ...any) {
+				messages = append(messages, fmt.Sprintf(format, args...))
+				t.Logf(format, args...)
+			}
+
+			require.NoError(t, SafeUnmount(t.Context(), printer, target, test.recursive, false))
+
+			assert.False(t, isMountPoint(t, hung))
+			assert.False(t, isMountPoint(t, target))
+
+			assert.Contains(t, messages, fmt.Sprintf("unmounting %s with force", hung))
+			assert.Contains(t, messages, fmt.Sprintf("lazily detaching %s", hung))
+		})
+	}
+}
+
+//nolint:paralleltest // overrides package-level timeouts
+func TestSafeUnmountHungFilesystemCanceled(t *testing.T) {
+	if os.Geteuid() != 0 {
+		t.Skip("requires root for mount operations")
+	}
+
+	shortenUnmountTimeouts(t)
+
+	target := t.TempDir()
+
+	mountHungFUSE(t, target)
+
+	ctx, cancel := context.WithCancel(t.Context())
+	t.Cleanup(cancel)
+
+	var messages []string
+
+	printer := func(format string, args ...any) {
+		msg := fmt.Sprintf(format, args...)
+		messages = append(messages, msg)
+		t.Logf("%s", msg)
+
+		// abort the operation once the regular unmount timed out
+		if msg == fmt.Sprintf("unmounting %s with force", target) {
+			cancel()
+		}
+	}
+
+	// the forced attempt fails (EBUSY: the abandoned sync still holds the mount) or observes
+	// the cancellation, either way the target must not be detached on cancellation
+	require.Error(t, SafeUnmount(ctx, printer, target, false, false))
+
+	assert.True(t, isMountPoint(t, target))
+	assert.NotContains(t, messages, fmt.Sprintf("lazily detaching %s", target))
+}
```

---

### Incident Patch 2: `24f3accf` (2026-12-01)
**Commit Message**: fix: exclude VIPs from etcd listen addresses

VIPs were already excluded from the etcd advertised addresses, but
not from the listen addresses, which default to the advertised
subnets. With the reworked etcd lifecycle, a change of the listen
addresses restarts etcd, so a VIP moving in or out of the node caused
an etcd restart loop on all control plane nodes.

Set etcd advertisedSubnets in the qemu-encrypted-vip integration
test, so that the VIP falls into the etcd listen subnets.

Fixes #15121

Signed-off-by: Andrey Smirnov <[REDACTED_EMAIL]>

**File**: `.github/workflows/ci.yaml` (modified, +2/-1)
```diff
@@ -1,6 +1,6 @@
 # THIS FILE WAS AUTOMATICALLY GENERATED BY KRES, PLEASE DO NOT EDIT.
 #
-# Generated on 2026-11-25T12:09:19Z by kres 68b15ff.
+# Generated on 2026-12-01T16:30:52Z by kres 4fab10f.
 
 concurrency:
   group: ${{ github.head_ref || github.run_id }}
@@ -5090,6 +5090,7 @@ jobs:
           QEMU_EXTRA_DISKS_SIZE: "10240"
           QEMU_EXTRA_DISKS_TAGS: disk0
           WITH_CONFIG_PATCH: '@hack/test/patches/image-verification.yaml'
+          WITH_CONFIG_PATCH_CONTROLPLANE: '@hack/test/patches/etcd-advertised-subnets.yaml'
           WITH_CONFIG_PATCH_WORKER: '@hack/test/patches/ephemeral-nvme.yaml:@hack/test/patches/dm-raid-module.yaml'
           WITH_DISK_ENCRYPTION: "true"
           WITH_KUBESPAN: "true"
```

**File**: `.github/workflows/integration-qemu-triggered.yaml` (modified, +2/-1)
```diff
@@ -1,6 +1,6 @@
 # THIS FILE WAS AUTOMATICALLY GENERATED BY KRES, PLEASE DO NOT EDIT.
 #
-# Generated on 2026-11-12T13:55:43Z by kres 21c7ef2.
+# Generated on 2026-12-01T16:30:52Z by kres 4fab10f.
 
 concurrency:
   group: ${{ github.head_ref || github.run_id }}
@@ -60,6 +60,7 @@ jobs:
             qemuExtraDisksTags: disk0
             variant: encrypted-vip
             withConfigPatch: '@hack/test/patches/image-verification.yaml'
+            withConfigPatchControlPlane: '@hack/test/patches/etcd-advertised-subnets.yaml'
             withConfigPatchWorker: '@hack/test/patches/ephemeral-nvme.yaml:@hack/test/patches/dm-raid-module.yaml'
             withDiskEncryption: "true"
             withKubespan: "true"
```

**File**: `.kres.yaml` (modified, +1/-0)
```diff
@@ -597,6 +597,7 @@ spec:
             withKubespan: "true"
             withConfigPatch: "@hack/test/patches/image-verification.yaml"
             withConfigPatchWorker: "@hack/test/patches/ephemeral-nvme.yaml:@hack/test/patches/dm-raid-module.yaml"
+            withConfigPatchControlPlane: "@hack/test/patches/etcd-advertised-subnets.yaml"
             qemuExtraDisks: "4"
             qemuExtraDisksDrivers: "virtiofs,ide,nvme"
             qemuExtraDisksTags: "disk0"
```

**File**: `hack/test/patches/etcd-advertised-subnets.yaml` (added, +5/-0)
```diff
@@ -0,0 +1,5 @@
+apiVersion: v1alpha1
+kind: EtcdMemberConfig
+# the subnet covers the virtual IP as well, which should be ignored by etcd (both advertised and listen addresses)
+advertisedSubnets:
+  - 172.20.1.0/24
```

**File**: `internal/app/machined/pkg/controllers/etcd/config.go` (modified, +12/-8)
```diff
@@ -6,6 +6,7 @@ package etcd
 
 import (
 	"context"
+	"slices"
 
 	"github.com/cosi-project/runtime/pkg/controller"
 	"github.com/cosi-project/runtime/pkg/controller/generic/transform"
@@ -50,28 +51,31 @@ func NewConfigController() *ConfigController {
 			TransformFunc: func(ctx context.Context, r controller.Reader, logger *zap.Logger, machineConfig *config.MachineConfig, cfg *etcd.Config) error {
 				memberConfig := machineConfig.Config().EtcdMemberConfig()
 
-				cfg.TypedSpec().AdvertiseValidSubnets = memberConfig.AdvertisedSubnets()
-				cfg.TypedSpec().AdvertiseExcludeSubnets = nil
-				cfg.TypedSpec().ListenValidSubnets = memberConfig.ListenSubnets()
-				cfg.TypedSpec().ListenExcludeSubnets = nil
+				// filter out any virtual IPs: they float between the machines, so etcd should neither advertise them,
+				// nor listen on them (the change of the listen addresses restarts etcd)
+				var vips []string
 
-				// filter out any virtual IPs, they can't be node IPs either
 				for _, device := range machineConfig.Config().Machine().Network().Devices() {
 					if device.VIPConfig() != nil {
-						cfg.TypedSpec().AdvertiseExcludeSubnets = append(cfg.TypedSpec().AdvertiseExcludeSubnets, device.VIPConfig().IP())
+						vips = append(vips, device.VIPConfig().IP())
 					}
 
 					for _, vlan := range device.Vlans() {
 						if vlan.VIPConfig() != nil {
-							cfg.TypedSpec().AdvertiseExcludeSubnets = append(cfg.TypedSpec().AdvertiseExcludeSubnets, vlan.VIPConfig().IP())
+							vips = append(vips, vlan.VIPConfig().IP())
 						}
 					}
 				}
 
 				for _, doc := range machineConfig.Config().NetworkVirtualIPConfigs() {
-					cfg.TypedSpec().AdvertiseExcludeSubnets = append(cfg.TypedSpec().AdvertiseExcludeSubnets, doc.VIP().String())
+					vips = append(vips, doc.VIP().String())
 				}
 
+				cfg.TypedSpec().AdvertiseValidSubnets = memberConfig.AdvertisedSubnets()
+				cfg.TypedSpec().AdvertiseExcludeSubnets = vips
+				cfg.TypedSpec().ListenValidSubnets = memberConfig.ListenSubnets()
+				cfg.TypedSpec().ListenExcludeSubnets = slices.Clone(vips)
+
 				cfg.TypedSpec().Image = memberConfig.Image()
 
 				memberExtraArgs := memberConfig.ExtraArgs()
```

**File**: `internal/app/machined/pkg/controllers/etcd/config_test.go` (modified, +4/-0)
```diff
@@ -142,6 +142,7 @@ func (suite *ConfigSuite) TestReconcile() {
 				AdvertiseValidSubnets:   nil,
 				AdvertiseExcludeSubnets: []string{"10.0.0.4"},
 				ListenValidSubnets:      nil,
+				ListenExcludeSubnets:    []string{"10.0.0.4"},
 			},
 		},
 		{
@@ -161,6 +162,7 @@ func (suite *ConfigSuite) TestReconcile() {
 				AdvertiseValidSubnets:   nil,
 				AdvertiseExcludeSubnets: []string{"10.0.0.4"},
 				ListenValidSubnets:      nil,
+				ListenExcludeSubnets:    []string{"10.0.0.4"},
 			},
 		},
 		{
@@ -183,6 +185,7 @@ func (suite *ConfigSuite) TestReconcile() {
 				AdvertiseValidSubnets:   []string{"10.0.0.0/8", "192.168.0.0/24"},
 				AdvertiseExcludeSubnets: []string{"10.0.0.4"},
 				ListenValidSubnets:      []string{"10.0.0.0/8", "192.168.0.0/24"},
+				ListenExcludeSubnets:    []string{"10.0.0.4"},
 			},
 		},
 		{
@@ -203,6 +206,7 @@ func (suite *ConfigSuite) TestReconcile() {
 				AdvertiseValidSubnets:   []string{"10.0.0.0/8", "192.168.0.0/24"},
 				AdvertiseExcludeSubnets: []string{"10.0.0.4"},
 				ListenValidSubnets:      []string{"10.0.0.0/8", "192.168.0.0/24"},
+				ListenExcludeSubnets:    []string{"10.0.0.4"},
 			},
 		},
 	} {
```

**File**: `internal/app/machined/pkg/controllers/etcd/spec.go` (modified, +2/-1)
```diff
@@ -186,7 +186,8 @@ func (ctrl *SpecController) Run(ctx context.Context, r controller.Runtime, _ *za
 			}
 		}
 
-		if len(listenCIDRs) > 0 {
+		// the excluded subnets alone don't change the default of listening on all addresses
+		if len(etcdConfig.TypedSpec().ListenValidSubnets) > 0 {
 			listenPeerIPs, err = net.FilterIPs(routedAddrs, listenCIDRs)
 			if err != nil {
 				return fmt.Errorf("error filtering IPs: %w", err)
```

**File**: `internal/app/machined/pkg/controllers/etcd/spec_test.go` (modified, +57/-0)
```diff
@@ -201,6 +201,63 @@ func (suite *SpecSuite) TestReconcile() {
 				},
 			},
 		},
+		{
+			name: "defaults with vip",
+			cfg: etcd.ConfigSpec{
+				Image: "foo/bar:v1.0.0",
+				AdvertiseExcludeSubnets: []string{
+					"192.168.1.50",
+				},
+				ListenExcludeSubnets: []string{
+					"192.168.1.50",
+				},
+			},
+			expected: etcd.SpecSpec{
+				Name:  "worker1",
+				Image: "foo/bar:v1.0.0",
+				AdvertisedAddresses: []netip.Addr{
+					netip.MustParseAddr("10.0.0.5"),
+				},
+				ListenPeerAddresses: []netip.Addr{
+					netip.IPv4Unspecified(),
+				},
+				ListenClientAddresses: []netip.Addr{
+					netip.IPv4Unspecified(),
+				},
+			},
+		},
+		{
+			name: "advertised with vip",
+			cfg: etcd.ConfigSpec{
+				Image: "foo/bar:v1.0.0",
+				AdvertiseValidSubnets: []string{
+					"192.168.0.0/16",
+				},
+				AdvertiseExcludeSubnets: []string{
+					"192.168.1.50",
+				},
+				ListenValidSubnets: []string{
+					"192.168.0.0/16",
+				},
+				ListenExcludeSubnets: []string{
+					"192.168.1.50",
+				},
+			},
+			expected: etcd.SpecSpec{
+				Name:  "worker1",
+				Image: "foo/bar:v1.0.0",
+				AdvertisedAddresses: []netip.Addr{
+					netip.MustParseAddr("192.168.1.1"),
+				},
+				ListenPeerAddresses: []netip.Addr{
+					netip.MustParseAddr("192.168.1.1"),
+				},
+				ListenClientAddresses: []netip.Addr{
+					netip.MustParseAddr("127.0.0.1"),
+					netip.MustParseAddr("192.168.1.1"),
+				},
+			},
+		},
 	} {
 		suite.Run(tt.name, func() {
 			etcdConfig := etcd.NewConfig(etcd.NamespaceName, etcd.ConfigID)
```

---

### Incident Patch 3: `01106c77` (2026-12-01)
**Commit Message**: fix: validate imager profile sector size, extensions and embedded config

An arbitrary diskSectorSize was passed down to the GPT writer, which
does not handle a sector smaller than the GPT header.

Validate the profile before the build starts:

* accept only 512 and 4096 as the disk image sector size
* reject duplicate system extensions
* require the embedded machine configuration to be well-formed YAML

This matches the schematic validation added to Image Factory in
siderolabs/image-factory@c09ed1ed49c284ac8a6b2410d3edbc8533971242.

Signed-off-by: Kendall Tauser <[REDACTED_EMAIL]>

**File**: `pkg/imager/profile/input.go` (modified, +12/-0)
```diff
@@ -79,6 +79,18 @@ type ContainerAsset struct {
 	OCIPath string `yaml:"ociPath,omitempty"`
 }
 
+// source returns the location the container asset is actually loaded from.
+func (c *ContainerAsset) source() string {
+	switch {
+	case c.TarballPath != "":
+		return c.TarballPath
+	case c.OCIPath != "":
+		return c.OCIPath
+	default:
+		return c.ImageRef
+	}
+}
+
 // SecureBootAssets describes secureboot assets.
 type SecureBootAssets struct {
 	// SecureBoot signing key & cert.
```

**File**: `pkg/imager/profile/profile.go` (modified, +44/-0)
```diff
@@ -8,6 +8,7 @@ package profile
 import (
 	"errors"
 	"io"
+	"strings"
 
 	"github.com/siderolabs/gen/xerrors"
 	"github.com/siderolabs/go-pointer"
@@ -114,6 +115,13 @@ func (p *Profile) Validate() error {
 		if p.Output.ImageOptions.Bootloader == BootLoaderKindNone {
 			return xerrors.NewTagged[InvalidInputTag](errors.New("bootloader cannot be 'none' for disk image output"))
 		}
+
+		// the sector size is passed down to the GPT writer, which doesn't handle arbitrary values
+		switch sectorSize := p.Output.ImageOptions.DiskSectorSize; sectorSize {
+		case 0, 512, 4096: // zero means "use the default" (512)
+		default:
+			return xerrors.NewTaggedf[InvalidInputTag]("invalid disk sector size %d: must be 512 or 4096", sectorSize)
+		}
 	case OutKindInstaller:
 		if len(p.Customization.MetaContents) > 0 {
 			return xerrors.NewTaggedf[UnsupportedTag]("customization of meta partition is not supported for %s output", p.Output.Kind)
@@ -133,6 +141,42 @@ func (p *Profile) Validate() error {
 	case OutKindUKI:
 	}
 
+	// Each extension is extracted and compressed into the image separately, so a
+	// repeated extension only costs build time and image size.
+	seenExtensions := make(map[string]struct{}, len(p.Input.SystemExtensions))
+
+	for _, ext := range p.Input.SystemExtensions {
+		source := ext.source()
+		if source == "" {
+			continue
+		}
+
+		if _, seen := seenExtensions[source]; seen {
+			return xerrors.NewTaggedf[InvalidInputTag]("duplicate system extension %q", source)
+		}
+
+		seenExtensions[source] = struct{}{}
+	}
+
+	// Only check that the embedded machine configuration is well-formed YAML (it might
+	// contain several documents), the contents are not validated.
+	if p.Customization.EmbeddedMachineConfiguration != "" {
+		dec := yaml.NewDecoder(strings.NewReader(p.Customization.EmbeddedMachineConfiguration))
+
+		for {
+			var document any
+
+			err := dec.Decode(&document)
+			if errors.Is(err, io.EOF) {
+				break
+			}
+
+			if err != nil {
+				return xerrors.NewTaggedf[InvalidInputTag]("invalid embedded machine configuration: %w", err)
+			}
+		}
+	}
+
 	return nil
 }
 
```

**File**: `pkg/imager/profile/profile_test.go` (modified, +121/-0)
```diff
@@ -14,6 +14,7 @@ import (
 
 	"github.com/blang/semver/v4"
 	"github.com/siderolabs/gen/maps"
+	"github.com/siderolabs/gen/xerrors"
 	"github.com/stretchr/testify/require"
 
 	"github.com/siderolabs/talos/pkg/imager/profile"
@@ -133,3 +134,123 @@ func TestSDBootEnrollKeysMergePreservesImageOptions(t *testing.T) {
 	require.Equal(t, origDiskSize, base.Output.ImageOptions.DiskSize)
 	require.Equal(t, origDiskFormat, base.Output.ImageOptions.DiskFormat)
 }
+
+func TestValidate(t *testing.T) {
+	t.Parallel()
+
+	for _, test := range []struct {
+		name string
+
+		mutate func(p *profile.Profile)
+
+		expectedError string
+	}{
+		{
+			name:   "default",
+			mutate: func(*profile.Profile) {},
+		},
+		{
+			name: "sector size 512",
+			mutate: func(p *profile.Profile) {
+				p.Output.ImageOptions.DiskSectorSize = 512
+			},
+		},
+		{
+			name: "sector size 4096",
+			mutate: func(p *profile.Profile) {
+				p.Output.ImageOptions.DiskSectorSize = 4096
+			},
+		},
+		{
+			name: "sector size too small",
+			mutate: func(p *profile.Profile) {
+				p.Output.ImageOptions.DiskSectorSize = 1
+			},
+			expectedError: "invalid disk sector size 1: must be 512 or 4096",
+		},
+		{
+			name: "sector size unsupported",
+			mutate: func(p *profile.Profile) {
+				p.Output.ImageOptions.DiskSectorSize = 2048
+			},
+			expectedError: "invalid disk sector size 2048: must be 512 or 4096",
+		},
+		{
+			name: "distinct extensions",
+			mutate: func(p *profile.Profile) {
+				p.Input.SystemExtensions = []profile.ContainerAsset{
+					{ImageRef: "ghcr.io/siderolabs/amd-ucode:20240101"},
+					{ImageRef: "ghcr.io/siderolabs/gvisor:20240101"},
+					{ImageRef: "ghcr.io/siderolabs/gvisor:20240101", OCIPath: "/tmp/one"},
+					{ImageRef: "ghcr.io/siderolabs/gvisor:20240101", TarballPath: "/tmp/two.tar"},
+				}
+			},
+		},
+		{
+			name: "duplicate extension image",
+			mutate: func(p *profile.Profile) {
+				p.Input.SystemExtensions = []profile.ContainerAsset{
+					{ImageRef: "ghcr.io/siderolabs/amd-ucode:20240101"},
+					{ImageRef: "ghcr.io/siderolabs/gvisor:20240101"},
+					{ImageRef: "ghcr.io/siderolabs/amd-ucode:20240101"},
+				}
+			},
+			expectedError: `duplicate system extension "ghcr.io/siderolabs/amd-ucode:20240101"`,
+		},
+		{
+			name: "duplicate extension OCI path",
+			mutate: func(p *profile.Profile) {
+				p.Input.SystemExtensions = []profile.ContainerAsset{
+					{ImageRef: "one", OCIPath: "/tmp/ext"},
+					{ImageRef: "two", OCIPath: "/tmp/ext"},
+				}
+			},
+			expectedError: `duplicate system extension "/tmp/ext"`,
+		},
+		{
+			name: "embedded config",
+			mutate: func(p *profile.Profile) {
+				p.Customization.EmbeddedMachineConfiguration = "version: v1alpha1\nmachine:\n  type: worker\n---\napiVersion: v1alpha1\nkind: HostnameConfig\n"
+			},
+		},
+		{
+			name: "embedded config malformed",
+			mutate: func(p *profile.Profile) {
+				p.Customization.EmbeddedMachineConfiguration = "version: v1alpha1\nmachine: [\n"
+			},
+			expectedError: "invalid embedded machine configuration",
+		},
+		{
+			name: "embedded config malformed second document",
+			mutate: func(p *profile.Profile) {
+				p.Customization.EmbeddedMachineConfiguration = "version: v1alpha1\n---\n\tkind: foo\n"
+			},
+			expectedError: "invalid embedded machine configuration",
+		},
+	} {
+		t.Run(test.name, func(t *testing.T) {
+			t.Parallel()
+
+			p := profile.Default["metal"].DeepCopy()
+
+			p.Arch = constants.ArchAmd64
+			p.Version = "1.15.0"
+
+			p.Input.FillDefaults(p.Arch, p.Version, false)
+			p.Output.FillDefaults(p.Arch, p.Version, false)
+
+			test.mutate(&p)
+
+			err := p.Validate()
+
+			if test.expectedError == "" {
+				require.NoError(t, err)
+
+				return
+			}
+
+			require.ErrorContains(t, err, test.expectedError)
+			require.True(t, xerrors.TagIs[profile.InvalidInputTag](err))
+		})
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #15170** (2026-12-02): fix: validate imager profile sector size, extensions and embedded config (@fire833)
- **PR #15169** (2026-12-02): fix: ignore dashboard footer clicks outside its row (@majabojarska)
- **PR #15168** (2026-12-02): fix: bound the filesystem sync in SafeUnmount (@smira)
- **PR #15167** (2026-12-02): fix: exclude VIPs from etcd listen addresses (@smira)
- **PR #15165** (closed): fix: exclude virtual IPs from etcd listen addresses (@oscrx)
- **PR #15164** (2026-12-02): fix: bind maintenance API to the SideroLink interface (@smira)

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

## X. bound the filesystem sync in SafeUnmount

**RULE**:
When implementing operations in `internal/pkg/mount/v3/unmount.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in siderolabs/talos. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `7851c3d3`: bound the filesystem sync in SafeUnmount. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `internal/pkg/mount/v3/unmount.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"sync/atomic"
// Unmount timeouts, variables to be overridden in tests.
var (
	// unmountTimeout bounds the regular unmount attempt, including the filesystem sync.
	unmountTimeout = 90 * time.Second
	// unmountForceTimeout bounds the unmount attempt with the force flag.
	unmountForceTimeout = 10 * time.Second
)
// unmountLoop runs a single unmount attempt in the background, waiting for it for up to timeout.
//
// If sync is set, the filesystem is synced before unmounting. The sync blocks for as long as the
// backing storage doesn't respond (e.g. an unreachable NFS server or a wedged block device), so it
// runs under the same timeout as the unmount.
//
// It returns false if the attempt timed out. A syscall stuck in the kernel can't be interrupted, so
// the attempt is abandoned: if it is still syncing, it skips the unmount once the sync returns, as
// by then the caller has moved on (and might have detached the target).
//
//nolint:gocyclo
func unmountLoop(ctx context.Context, printer func(string, ...any), target string, flags int, sync bool, timeout time.Duration, extraMessage string) (bool, error) {
	var abandoned atomic.Bool

	syncCh := make(chan error, 1)
	errCh := make(chan
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
func unmountLoop(ctx context.Context, printer func(string, ...any), target string, flags int, timeout time.Duration, extraMessage string) (bool, error) {
	errCh := make(chan error, 1)
	// we need to try to sync fs before
	if err := trySyncMount(target); err != nil {
		printer("sync failed: %s", err)
	}
unmountLoop:
				break unmountLoop
			printer("unmounting %s%s is taking longer than expected, still waiting for %s", target, extraMessage, timeLeft)
	return false, nil
// SafeUnmount unmounts the target path, first without force, then with force if the first attempt fails.
// It makes sure that unmounting has a finite operation timeout.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `7851c3d3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
