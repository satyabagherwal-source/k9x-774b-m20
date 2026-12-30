# Domain G — Architecture Intelligence: Architecture Intelligence: argoproj/argo-workflows Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "argoproj/argo-workflows",
  "source_url": "https://github.com/argoproj/argo-workflows",
  "source_version": "a0b204ec",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T07:28:01.702Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-argoproj-argo-workflows",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj/argo-workflows](https://github.com/argoproj/argo-workflows) (Revision: `a0b204ec`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T07:28:01.702Z`  
> **Learning ID**: `learn-github-argoproj-argo-workflows`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), L (Deployment & Operations Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 72%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from argoproj/argo-workflows:

# Forensic Learning Record (Deep Inspection): argoproj/argo-workflows

> **Canonical Artifact**: `07_PROJECT_LEARNING/argoproj-argo-workflows-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/argoproj/argo-workflows](https://github.com/argoproj/argo-workflows))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T07:27:57.808Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `argoproj/argo-workflows`
- **Description**: Workflow Engine for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 17186 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/argo/commands/archive/util.go`
```
package archive

import (
	"context"
	"errors"
	"fmt"
	"regexp"
	"strings"

	"github.com/argoproj/argo-workflows/v4/pkg/apiclient/k8sproto"
	workflowarchivepkg "github.com/argoproj/argo-workflows/v4/pkg/apiclient/workflowarchive"
	"github.com/argoproj/argo-workflows/v4/util/humanize"
)

// uuidRegex matches Kubernetes UID format (RFC 4122 UUID)
// Example: a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11
var uuidRegex = regexp.MustCompile(`^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$`)

// isUID returns true if the input string matches the UUID format used by Kubernetes UIDs
func isUID(s string, forceUID bool, forceName bool) bool {
	if forceUID {
		return true
	}
	if forceName {
		return false
	}
	return uuidRegex.MatchString(s)
}

func resolveUID(ctx context.Context, serviceClient workflowarchivepkg.ArchivedWorkflowServiceClient, identifier string, namespace string, forceUID bool, forceName bool) (string, error) {
	if isUID(identifier, forceUID, forceName) {
		return identifier, nil
	}

	req := &workflowarchivepkg.ListArchivedWorkflowsRequest{
		Namespace:  namespace,
		NamePrefix: identifier,
		NameFilter: "Exact",
	}

	resp, err := serviceClient.ListArchivedWorkflows(ctx, req)
	if err != nil {
		return "", fmt.Errorf("list archived workflows: %w", err)
	}

	matches := resp.Items
	for len(matches) < 2 && resp.Continue != "" {
		req.ListOptions = &k8sproto.ListOptions{Continue: resp.Continue}
		resp, err = serviceClient.ListArchivedWorkflows(ctx, req)
		if err != nil {
			return "", fmt.Errorf("list archived workflows: %w", err)
		}
		matches = append(matches, resp.Items...)
	}

	if len(matches) == 0 {
		return "", fmt.Errorf("archived workflow '%s' not found", identifier)
	}

	if len(matches) > 1 {
		var msg strings.Builder
		fmt.Fprintf(&msg, "Multiple archived workflows found with name '%s':\n", identifier)
		for _, wf := range matches {
			fmt.Fprintf(&msg, "  %s (Created: %s, Finished: %s)\n", wf.UID, humanize.Timestamp(wf.CreationTimestamp.Time), humanize.Timestamp(wf.Status.FinishedAt.Time))
		}
		msg.WriteString("Please specify the UID.")
		return "", errors.New(msg.String())
	}

	return string(matches[0].UID), nil
}

```

### Core Architecture Module: `cmd/argo/commands/clustertemplate/util.go`
```
package clustertemplate

import (
	"context"
	"encoding/json"
	"fmt"
	"log"

	"sigs.k8s.io/yaml"

	wfv1 "github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
	"github.com/argoproj/argo-workflows/v4/util/humanize"
	argoJson "github.com/argoproj/argo-workflows/v4/util/json"
	"github.com/argoproj/argo-workflows/v4/workflow/common"
	"github.com/argoproj/argo-workflows/v4/workflow/util"
)

func generateClusterWorkflowTemplates(ctx context.Context, filePaths []string, strict bool) []wfv1.ClusterWorkflowTemplate {
	fileContents, err := util.ReadManifest(ctx, filePaths...)
	if err != nil {
		log.Fatal(err)
	}

	var clusterWorkflowTemplates []wfv1.ClusterWorkflowTemplate
	for _, body := range fileContents {
		cwftmpls, err := unmarshalClusterWorkflowTemplates(ctx, body, strict)
		if err != nil {
			log.Fatalf("Failed to parse cluster workflow template: %v", err)
		}
		clusterWorkflowTemplates = append(clusterWorkflowTemplates, cwftmpls...)
	}

	if len(clusterWorkflowTemplates) == 0 {
		log.Fatalln("No cluster workflow template found in given files")
	}

	return clusterWorkflowTemplates
}

// unmarshalClusterWorkflowTemplates unmarshals the input bytes as either json or yaml
func unmarshalClusterWorkflowTemplates(ctx context.Context, wfBytes []byte, strict bool) ([]wfv1.ClusterWorkflowTemplate, error) {
	var cwft wfv1.ClusterWorkflowTemplate
	var jsonOpts []argoJson.Opt
	if strict {
		jsonOpts = append(jsonOpts, argoJson.DisallowUnknownFields)
	}
	err := argoJson.Unmarshal(wfBytes, &cwft, jsonOpts...)
	if err == nil {
		return []wfv1.ClusterWorkflowTemplate{cwft}, nil
	}
	yamlWfs, err := common.SplitClusterWorkflowTemplateYAMLFile(ctx, wfBytes, strict)
	if err == nil {
		return yamlWfs, nil
	}
	return nil, err
}

func printClusterWorkflowTemplate(wf *wfv1.ClusterWorkflowTemplate, outFmt string) {
	switch outFmt {
	case "name":
		fmt.Println(wf.Name)
	case "json":
		outBytes, _ := json.MarshalIndent(wf, "", "    ")
		fmt.Println(string(outBytes))
	case "yaml":
		outBytes, _ := yaml.Marshal(wf)
		fmt.Print(string(outBytes))
	case "wide", "":
		printClusterWorkflowTemplateHelper(wf)
	default:
		log.Fatalf("Unknown output format: %s", outFmt)
	}
}

func printClusterWorkflowTemplateHelper(wf *wfv1.ClusterWorkflowTemplate) {
	const fmtStr = "%-20s %v\n"
	fmt.Printf(fmtStr, "Name:", wf.Name)
	fmt.Printf(fmtStr, "Created:", humanize.Timestamp(wf.CreationTimestamp.Time))
}

```

### Core Architecture Module: `cmd/argo/commands/cron/util.go`
```
package cron

import (
	"context"
	"encoding/json"
	"fmt"
	"log"
	"strings"
	"time"

	"github.com/robfig/cron/v3"
	"sigs.k8s.io/yaml"

	"github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
	"github.com/argoproj/argo-workflows/v4/util/humanize"
	argoJson "github.com/argoproj/argo-workflows/v4/util/json"
	"github.com/argoproj/argo-workflows/v4/workflow/common"
	"github.com/argoproj/argo-workflows/v4/workflow/util"
)

// GetNextRuntime returns the next time the workflow should run in local time. It assumes the workflow-controller is in
// UTC, but nevertheless returns the time in the local timezone.
func GetNextRuntime(ctx context.Context, cwf *v1alpha1.CronWorkflow) (time.Time, error) {
	var nextRunTime time.Time
	now := time.Now().UTC()
	for _, schedule := range cwf.Spec.GetSchedulesWithTimezone() {
		cronSchedule, err := cron.ParseStandard(schedule)
		if err != nil {
			return time.Time{}, err
		}
		next := cronSchedule.Next(now).Local()
		if nextRunTime.IsZero() || next.Before(nextRunTime) {
			nextRunTime = next
		}
	}

	return nextRunTime, nil
}

func generateCronWorkflows(ctx context.Context, filePaths []string, strict bool) []v1alpha1.CronWorkflow {
	fileContents, err := util.ReadManifest(ctx, filePaths...)
	if err != nil {
		log.Fatal(err)
	}

	var cronWorkflows []v1alpha1.CronWorkflow
	for _, body := range fileContents {
		cronWfs := unmarshalCronWorkflows(ctx, body, strict)
		cronWorkflows = append(cronWorkflows, cronWfs...)
	}

	if len(cronWorkflows) == 0 {
		log.Fatalln("No CronWorkflows found in given files")
	}

	return cronWorkflows
}

// unmarshalCronWorkflows unmarshals the input bytes as either json or yaml
func unmarshalCronWorkflows(ctx context.Context, wfBytes []byte, strict bool) []v1alpha1.CronWorkflow {
	var cronWf v1alpha1.CronWorkflow
	var jsonOpts []argoJson.Opt
	if strict {
		jsonOpts = append(jsonOpts, argoJson.DisallowUnknownFields)
	}
	err := argoJson.Unmarshal(wfBytes, &cronWf, jsonOpts...)
	if err == nil {
		return []v1alpha1.CronWorkflow{cronWf}
	}
	yamlWfs, err := common.SplitCronWorkflowYAMLFile(ctx, wfBytes, strict)
	if err == nil {
		return yamlWfs
	}
	log.Fatalf("Failed to parse cron workflow: %v", err)
	return nil
}

func printCronWorkflow(ctx context.Context, wf *v1alpha1.CronWorkflow, outFmt string) {
	switch outFmt {
	case "name":
		fmt.Println(wf.Name)
	case "json":
		outBytes, _ := json.MarshalIndent(wf, "", "    ")
		fmt.Println(string(outBytes))
	case "yaml":
		outBytes, _ := yaml.Marshal(wf)
		fmt.Print(string(outBytes))
	case "wide", "":
		fmt.Print(getCronWorkflowGet(ctx, wf))
	default:
		log.Fatalf("Unknown output format: %s", outFmt)
	}
}

func getCronWorkflowGet(ctx context.Context, cwf *v1alpha1.CronWorkflow) string {
	const fmtStr = "%-30s %v\n"

	var out strings.Builder
	fmt.Fprintf(&out, fmtStr, "Name:", cwf.Name)
	fmt.Fprintf(&out, fmtStr, "Namespace:", cwf.Namespace)
	fmt.Fprintf(&out, fmtStr, "Created:", humanize.Timestamp(cwf.CreationTimestamp.Time))
	fmt.Fprintf(&out, fmtStr, "Schedules:", cwf.Spec.GetScheduleString())
	fmt.Fprintf(&out, fmtStr, "Suspended:", cwf.Spec.Suspend)
	if cwf.Spec.Timezone != "" {
		fmt.Fprintf(&out, fmtStr, "Timezone:", cwf.Spec.Timezone)
	}
	if cwf.Spec.StartingDeadlineSeconds != nil {
		fmt.Fprintf(&out, fmtStr, "StartingDeadlineSeconds:", *cwf.Spec.StartingDeadlineSeconds)
	}
	if cwf.Spec.ConcurrencyPolicy != "" {
		fmt.Fprintf(&out, fmtStr, "ConcurrencyPolicy:", cwf.Spec.ConcurrencyPolicy)
	}
	if cwf.Status.LastScheduledTime != nil {
		fmt.Fprintf(&out, fmtStr, "LastScheduledTime:", humanize.Timestamp(cwf.Status.LastScheduledTime.Time))
	}

	next, err := GetNextRuntime(ctx, cwf)
	if err == nil {
		fmt.Fprintf(&out, fmtStr, "NextScheduledTime:", humanize.Timestamp(next)+" (assumes workflow-controller is in UTC)")
	}

	if len(cwf.Status.Active) > 0 {
		var activeWfNames []string
		for _, activeWf := range cwf.Status.Active {
			activeWfNames = append(activeWfNames, activeWf.Name)
		}
		fmt.Fprintf(&out, fmtStr, "Active Workflows:", strings.Join(activeWfNames, ", "))
	}
	if len(cwf.Status.Conditions) > 0 {
		out.WriteString(cwf.Status.Conditions.DisplayString(fmtStr, map[v1alpha1.ConditionType]string{v1alpha1.ConditionTypeSubmissionError: "✖"}))
	}
	if len(cwf.Spec.WorkflowSpec.Arguments.Parameters) > 0 {
		fmt.Fprintf(&out, fmtStr, "Workflow Parameters:", "")
		for _, param := range cwf.Spec.WorkflowSpec.Arguments.Parameters {
			if !param.HasValue() {
				continue
			}
			fmt.Fprintf(&out, fmtStr, "  "+param.Name+":", param.GetValue())
		}
	}
	return out.String()
}

```

### Core Architecture Module: `cmd/argo/commands/sync/util.go`
```
package sync

import (
	"fmt"
	"strings"

	syncpkg "github.com/argoproj/argo-workflows/v4/pkg/apiclient/sync"
)

func validateFlags(syncType, cmName string) error {
	if _, ok := syncpkg.SyncConfigType_value[syncType]; !ok {
		return fmt.Errorf("--type must be either 'database' or 'configmap'")
	}

	if syncType == syncpkg.SyncConfigType_CONFIGMAP.String() && cmName == "" {
		return fmt.Errorf("--cm-name is required when type is configmap")
	}

	return nil
}

func printSyncLimit(key, cmName, namespace string, limit int32, syncType syncpkg.SyncConfigType) {
	fmt.Printf("Key: %s\n", key)
	fmt.Printf("Type: %s\n", strings.ToLower(syncType.String()))
	if syncType == syncpkg.SyncConfigType_CONFIGMAP {
		fmt.Printf("ConfigMap Name: %s\n", cmName)
	}
	fmt.Printf("Namespace: %s\n", namespace)
	fmt.Printf("Limit: %d\n", limit)
}

```

### Core Architecture Module: `cmd/argo/commands/template/util.go`
```
package template

import (
	"context"
	"encoding/json"
	"fmt"
	"log"

	"sigs.k8s.io/yaml"

	wfv1 "github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
	"github.com/argoproj/argo-workflows/v4/util/humanize"
	argoJson "github.com/argoproj/argo-workflows/v4/util/json"
	"github.com/argoproj/argo-workflows/v4/workflow/common"
	"github.com/argoproj/argo-workflows/v4/workflow/util"
)

func generateWorkflowTemplates(ctx context.Context, filePaths []string, strict bool) []wfv1.WorkflowTemplate {
	fileContents, err := util.ReadManifest(ctx, filePaths...)
	if err != nil {
		log.Fatal(err)
	}

	var workflowTemplates []wfv1.WorkflowTemplate
	for _, body := range fileContents {
		wftmpls := unmarshalWorkflowTemplates(ctx, body, strict)
		workflowTemplates = append(workflowTemplates, wftmpls...)
	}

	if len(workflowTemplates) == 0 {
		log.Fatalln("No workflow template found in given files")
	}

	return workflowTemplates
}

// unmarshalWorkflowTemplates unmarshals the input bytes as either json or yaml
func unmarshalWorkflowTemplates(ctx context.Context, wfBytes []byte, strict bool) []wfv1.WorkflowTemplate {
	var wf wfv1.WorkflowTemplate
	var jsonOpts []argoJson.Opt
	if strict {
		jsonOpts = append(jsonOpts, argoJson.DisallowUnknownFields)
	}
	err := argoJson.Unmarshal(wfBytes, &wf, jsonOpts...)
	if err == nil {
		return []wfv1.WorkflowTemplate{wf}
	}
	yamlWfs, err := common.SplitWorkflowTemplateYAMLFile(ctx, wfBytes, strict)
	if err == nil {
		return yamlWfs
	}
	log.Fatalf("Failed to parse workflow template: %v", err)
	return nil
}

func printWorkflowTemplate(wf *wfv1.WorkflowTemplate, outFmt string) {
	switch outFmt {
	case "name":
		fmt.Println(wf.Name)
	case "json":
		outBytes, _ := json.MarshalIndent(wf, "", "    ")
		fmt.Println(string(outBytes))
	case "yaml":
		outBytes, _ := yaml.Marshal(wf)
		fmt.Print(string(outBytes))
	case "wide", "":
		printWorkflowTemplateHelper(wf)
	default:
		log.Fatalf("Unknown output format: %s", outFmt)
	}
}

func printWorkflowTemplateHelper(wf *wfv1.WorkflowTemplate) {
	const fmtStr = "%-20s %v\n"
	fmt.Printf(fmtStr, "Name:", wf.Name)
	fmt.Printf(fmtStr, "Namespace:", wf.Namespace)
	fmt.Printf(fmtStr, "Created:", humanize.Timestamp(wf.CreationTimestamp.Time))
}

```

### Core Architecture Module: `cmd/argoexec/commands/emissary_loop.go`
```
package commands

import (
	"context"
	"errors"
	"fmt"
	"os"
	"path/filepath"
	"runtime"
	"slices"
	"strings"
	"time"

	"go.opentelemetry.io/otel/propagation"
	"k8s.io/apimachinery/pkg/util/wait"

	argoexecexecutor "github.com/argoproj/argo-workflows/v4/cmd/argoexec/executor"
	wfv1 "github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
	argoerrors "github.com/argoproj/argo-workflows/v4/util/errors"
	"github.com/argoproj/argo-workflows/v4/util/logging"
	"github.com/argoproj/argo-workflows/v4/workflow/common"
	wfexecutor "github.com/argoproj/argo-workflows/v4/workflow/executor"
	"github.com/argoproj/argo-workflows/v4/workflow/executor/maindriver"
	"github.com/argoproj/argo-workflows/v4/workflow/executor/osspecific"
	"github.com/argoproj/argo-workflows/v4/workflow/executor/poolpod"
	"github.com/argoproj/argo-workflows/v4/workflow/executor/tracing"
)

// This file is `argoexec emissary --loop`, the main container of a hot
// worker pool pod. Where the one-task emissary runs the command it is given
// once and exits, the loop runs one task after another in the same
// container, each handed over by the pod's worker container through the
// poolpod file protocol, and makes sure no task sees another's files or
// processes: each task's input links and declared outputs exist only while
// it runs, and every process it started is killed before the next begins.

const (
	// loopExitCodeMainFailed is the exit code of a task main failed itself,
	// with a message saying why, as the emissary's exit code when the
	// command produced none.
	loopExitCodeMainFailed = 64
	// loopExitCodeStopped is the exit code of a task stopped before its
	// command started: what a command killed by SIGTERM exits with.
	loopExitCodeStopped = 128 + 15
	// loopReapInterval is how often main reaps between tasks.
	loopReapInterval = time.Second
	// loopExitSweepTimeout is how long main keeps killing what a finished
	// task left before it gives up: a process SIGKILL can't end, such as
	// one in uninterruptible sleep on a hung volume, makes main exit and
	// its container restart rather than hang on the task.
	loopExitSweepTimeout = 30 * time.Second
)

// loopConfig is everything `emissary --loop` reads from its environment,
// passed in so the loop is testable without env or package-level state.
type loopConfig struct {
	// Base is the pool pod's shared directories: PodPaths in a pool pod.
	// The pool directory and each task's paths are beneath them
	// (TaskPaths.PoolTask), and their contents are never a task's own.
	Base wfexecutor.TaskPaths
	// ReleaseReserve is the time the worker keeps back at the end of the
	// pod's grace period to release its task. A stopped task's processes
	// get half of it between SIGTERM and SIGKILL, until its command exits:
	// those it left are then killed at once.
	ReleaseReserve time.Duration
	// Environ is main's own environment. Every task's command inherits it,
	// under the task's own env, and the task's $(VAR) references resolve
	// against it.
	Environ []string
	// Driver runs each task's command.
	Driver maindriver.MainDriver
	// Sweep kills every process a task started: poolpod.Sweep.
	Sweep func(ctx context.Context, grace time.Duration) error
	// Tracer starts each task's main container span.
	Tracer *tracing.Tracing
	// Namespace is the pool pod's namespace, an attribute of each task's
	// span. Empty if unknown.
	Namespace string
	// WorkingDir is main's own working directory, its container's
	// workingDir, which every task's command runs in, as a pod's main
	// container runs there. Empty to inherit main's.
	WorkingDir string
}

// runLoopCommand is `emissary --loop`: runLoop, configured from the
// environment of a pool pod's main container.
func runLoopCommand(ctx context.Context) error {
	reserve, err := argoexecexecutor.ReleaseReserve()
	if err != nil {
		return err
	}
	tracer, err := tracing.New(ctx, `argoexec`)
	if err != nil {
		return fmt.Errorf("initialize tracing: %w", err)
	}
	defer func() {
		if err := tracer.Shutdown(context.WithoutCancel(ctx)); err != nil {
			logging.RequireLoggerFromContext(ctx).WithError(err).Error(ctx, "Failed to shutdown tracing")
		}
	}()
	namespace, _ := os.ReadFile("/var/run/secrets/kubernetes.io/serviceaccount/namespace")
	workingDir, wdErr := os.Getwd()
	if wdErr != nil {
		return fmt.Errorf("get the working directory: %w", wdErr)
	}
	return runLoop(ctx, loopConfig{
		Base:           wfexecutor.PodPaths(),
		ReleaseReserve: reserve,
		Environ:        os.Environ(),
		Driver:         maindriver.Container{},
		Sweep:          poolpod.Sweep,
		Tracer:         tracer,
		Namespace:      string(namespace),
		WorkingDir:     workingDir,
	})
}

// runLoop runs the pool's tasks one after another until ctx ends, which is
// SIGTERM. With no task taken it returns at once; a task already taken
// runs to its end, unless the worker stops it, and runLoop returns after
// it. It returns an error only when it can't go on, and then main exits
// and its container restarts, which also kills any process a task left
// that main couldn't.
func runLoop(ctx context.Context, cfg loopConfig) error {
	logger := logging.RequireLoggerFromContext(ctx)
	terminated := func() error {
		logger.Info(ctx, "terminated with no task taken, exiting")
		return nil
	}
	if runtime.GOOS != "linux" {
		return fmt.Errorf("emissary --loop runs only on Linux: %w", errors.ErrUnsupported)
	}
	// A process a task daemonises must stay main's descendant, so that
	// main can find and kill it once the task is over.
	if err := poolpod.BecomeSubreaper(); err != nil {
		return err
	}
	// The worker may run as another user: it reads what main stages and
	// main's message and exit code.
	osspecific.AllowGrantingAccessToEveryone()
	pool := poolpod.NewPool(cfg.Base.PoolDir())
	if err := pool.Init(); err != nil {
		return fmt.Errorf("create the pool directory: %w", err)
	}
	// Held until main exits: the worker claims tasks only while it is.
	mainLock, err := pool.HoldMain(ctx)
	if ctx.Err() != nil {
		return terminated()
	}
	if err != nil {
		return fmt.Errorf("take main's liveness lock: %w", err)
	}
	defer func() { _ = mainLock.Close() }()
	reaper := startReaper(ctx)
	defer func() { reaper.stop(ctx) }()

	var prev poolpod.Task
	for {
		task, err := pool.WaitNext(ctx, prev)
		if ctx.Err() != nil {
			return terminated()
		}
		if err != nil {
			return fmt.Errorf("wait for the next task: %w", err)
		}
		prev = task
		taskLogger := logger.WithField("task", task.Dir())
		run, err := take(logging.WithLogger(ctx, taskLogger), task)
		if err != nil && ctx.Err() != nil {
			return terminated()
		}
		if err != nil {
			return err
		}
		if run == nil {
			continue
		}
		// The task's command is waited for by reaping, which must be the
		// only reaping going on.
		reaper.stop(ctx)
		// SIGTERM doesn't stop a task: only the worker does, through stop.
		taskCtx := logging.WithLogger(context.WithoutCancel(ctx), taskLogger)
		code, message, sweepErr := cfg.runTask(taskCtx, run)
		if message != "" {
			taskLogger.WithField("message", message).Error(ctx, "main failed the task")
		}
		if err := run.Finish(code, message); err != nil {
			// The lock is released anyway, so the worker sees main as
			// having died in the task.
			taskLogger.WithError(err).Error(ctx, "failed to write the task's exit code")
		}
		taskLogger.WithField("exitCode", code).Info(ctx, "task done")
		if sweepErr != nil {
			return fmt.Errorf("a process task %s started is still running: %w", task.Dir(), sweepErr)
		}
		reaper = startReaper(ctx)
		if ctx.Err() != nil {
			logger.Info(ctx, "terminated during the task, exiting now it is done")
			return nil
		}
	}
}

// take takes the task for main, and returns nil with a nil error when main
// must skip it. A task main took is run even if ctx ended as main took it:
// SIGTERM doesn't stop a task, only the worker does.
func take(ctx context.Context, task poolpod.Task) (*poolpod.Run, error) {
	run, err := task.Take(ctx)
	switch {
	case err == nil:
		return run, nil
	case errors.Is(err, poolpod.ErrNotOffered), errors.Is(err, poolpod.ErrWithdrawn), errors.Is(err, poolpod.ErrTaken):
		// A restarted main finds the task its predecessor took as taken,
		// and so never runs it again.
		logging.RequireLoggerFromContext(ctx).WithError(err).Info(ctx, "skipping task")
		return nil, nil
	}
	return nil, fmt.Errorf("take task %s: %w", task.Dir(), err)
}

// runTask runs one task that main has taken, and returns its exit code and
// main's message, which is empty unless main failed the task itself. A
// non-nil error means a process the task started couldn't be killed, or
// was still alive loopExitSweepTimeout after the command exited, so main
// must not run another task; the task's files are then left, and its
// outputs not staged, as that process may still be writing them.
func (cfg loopConfig) runTask(ctx context.Context, run *poolpod.Run) (code int, message string, sweepErr error) {
	logger := logging.RequireLoggerFromContext(ctx)
	failed := func(err error) (int, string, error) {
		return loopExitCodeMainFailed, err.Error(), nil
	}
	// The worker may have stopped the task before main took it.
	if reason, stopped, err := run.StopRequested(); err != nil {
		return failed(err)
	} else if stopped {
		logger.WithField("reason", reason).Info(ctx, "task stopped before it started")
		return loopExitCodeStopped, "", nil
	}
	task := run.Task()
	paths, err := cfg.Base.PoolTask(filepath.Base(task.Dir()))
	if err != nil {
		return failed(err)
	}
	if filepath.Clean(task.Dir()) != paths.VarRunArgo {
		return failed(fmt.Errorf("task directory %s is not in the pool directory %s", task.Dir(), filepath.Dir(paths.VarRunArgo)))
	}
	spec, err := task.Spec()
	if err != nil {
		return failed(err)
	}
	// The task's span, as a pod's main container's: a child of the task's
	// own trace context, and the parent the command sees.
	ctx, span := cfg.Tracer.StartRunMainContainer(withTaskTraceContext(ctx, spec.Env), taskEnv(spec.Env, common
```

### Core Architecture Module: `cmd/argoexec/commands/worker.go`
```
package commands

import (
	"github.com/spf13/cobra"

	argoexecexecutor "github.com/argoproj/argo-workflows/v4/cmd/argoexec/executor"
)

// NewWorkerCommand returns `argoexec worker`, the worker container of a hot
// worker pool pod. It claims the pool's tasks one at a time, stages each
// for the pod's looping main container (`argoexec emissary --loop`) and
// reports its result, and on SIGTERM stops taking tasks.
func NewWorkerCommand() *cobra.Command {
	return &cobra.Command{
		Use:   "worker",
		Short: "Run a hot worker pool's tasks through the pool pod's main container",
		Args:  cobra.NoArgs,
		RunE: func(cmd *cobra.Command, args []string) error {
			return argoexecexecutor.RunWorker(cmd.Context(), clientConfig)
		},
	}
}

```

### Core Architecture Module: `cmd/argoexec/executor/worker.go`
```
package executor

import (
	"context"
	"errors"
	"fmt"
	"math/rand/v2"
	"os"
	"sync"

	"k8s.io/apimachinery/pkg/types"
	"k8s.io/client-go/metadata"
	"k8s.io/client-go/tools/clientcmd"

	"github.com/argoproj/argo-workflows/v4/util/logging"
	"github.com/argoproj/argo-workflows/v4/workflow/common"
	"github.com/argoproj/argo-workflows/v4/workflow/dispatch"
	"github.com/argoproj/argo-workflows/v4/workflow/executor"
	"github.com/argoproj/argo-workflows/v4/workflow/executor/osspecific"
	"github.com/argoproj/argo-workflows/v4/workflow/executor/pooled"
	"github.com/argoproj/argo-workflows/v4/workflow/executor/poolpod"
)

// Worker is `argoexec worker`, the worker container of a hot worker pool
// pod: it claims the pool's tasks one at a time and runs each through
// executor.PoolRole, which hands it to the pool pod's looping main
// container, until SIGTERM. Then it stops taking work, terminates its
// process, which releases the task in hand unless main finishes it before
// the release is due, and exits once the task is over.
type Worker struct {
	// Process is the worker's executor process. It must be built with
	// Stop as its ProcessConfig.StopWorker.
	Process *executor.Process
	// Consumer claims the pool's tasks.
	Consumer dispatch.Consumer
	// CheckAccess, if set, fails if the worker isn't allowed to find and
	// claim its pool's tasks (dispatch.CheckAccess).
	CheckAccess func(ctx context.Context) error
	// RunWatches, if set, starts the watches Consumer finds its tasks
	// through, until ctx ends.
	RunWatches func(ctx context.Context)
	// Base is the pool pod's shared directories: executor.PodPaths() in a
	// pool pod. The pool directory and each task's directories are beneath
	// them.
	Base executor.TaskPaths
	// PodName is the worker's pod.
	PodName string

	mu sync.Mutex
	// stopped is why a task stopped the worker, if one did.
	stopped error
	src     *pooled.Source
}

// RunWorker is `argoexec worker`'s composition root: the worker's process,
// its pool's watches and consumer, all from the worker container's
// environment, then Worker.Run.
func RunWorker(ctx context.Context, clientConfig clientcmd.ClientConfig) error {
	podUID := types.UID(os.Getenv(common.EnvVarPodUID))
	poolHash := os.Getenv(common.EnvVarPoolHash)
	if podUID == "" || poolHash == "" {
		return fmt.Errorf("a worker needs its pod's UID and pool hash, from %s and %s", common.EnvVarPodUID, common.EnvVarPoolHash)
	}
	reserve, err := ReleaseReserve()
	if err != nil {
		return err
	}
	w := &Worker{Base: executor.PodPaths()}
	process, config, client, namespace := initProcess(ctx, clientConfig, func(cfg *executor.ProcessConfig) {
		cfg.StopWorker = w.Stop
		cfg.ReleaseReserve = reserve
	})
	stopProcess := startProcess(ctx, process)
	defer stopProcess()
	metadataClient, err := metadata.NewForConfig(config)
	if err != nil {
		return err
	}
	worker := dispatch.Worker{Namespace: namespace, PoolHash: poolHash, PodName: process.PodName, PodUID: podUID}
	watches := dispatch.NewWatches(client, metadataClient, worker)
	w.Process = process
	w.Consumer = dispatch.NewConsumer(client, worker, watches.Sources())
	w.CheckAccess = func(ctx context.Context) error { return dispatch.CheckAccess(ctx, process.ClientSet, worker) }
	w.RunWatches = watches.Run
	w.PodName = process.PodName
	return w.Run(ctx)
}

// Run runs the worker until ctx ends, which is SIGTERM, and the task in
// hand, if any, is over. First it ends what an earlier run of the worker
// container left (executor.Process.RecoverPool), so the task that run had
// is never run again. It returns an error if the worker can't go on,
// including when a task stopped it, such as when its result couldn't be
// reported: the worker container then restarts, and its next run fails the
// task's claim. Failed tasks aren't the worker's failure: each is reported
// through its claim. A worker that isn't allowed to find and claim its
// pool's tasks returns an error saying so, and crash loops until it is.
func (w *Worker) Run(ctx context.Context) error {
	logger := logging.RequireLoggerFromContext(ctx).WithField("workerPod", w.PodName)
	ctx = logging.WithLogger(ctx, logger)
	// Tasks run on a context SIGTERM doesn't cancel: SIGTERM stops the
	// source and terminates the process, whose task in hand decides itself
	// whether to finish or be released.
	runCtx, cancel := context.WithCancel(context.WithoutCancel(ctx))
	defer cancel()
	// main may run as another user, and reads and writes what the worker
	// stages for it, as in an init-less pod.
	osspecific.AllowGrantingAccessToEveryone()
	pool := poolpod.NewPool(w.Base.PoolDir())
	if err := pool.Init(); err != nil {
		return fmt.Errorf("failed to create the pool directory: %w", err)
	}
	recoverErr := w.Process.RecoverPool(runCtx, pool, w.Consumer, common.WorkerRestartedMessage(w.PodName))
	// Checked after recovery, which settles main's task without the API, and
	// even if recovery failed, which a worker without its rights does too,
	// with a less helpful error.
	if w.CheckAccess != nil {
		if err := w.CheckAccess(runCtx); err != nil {
			return err
		}
	}
	if recoverErr != nil {
		return recoverErr
	}
	// What an earlier run failed to remove after its task. If it still
	// can't be removed, the worker exits again, rather than run tasks that
	// could see it: the pod crash loops, and the pool shows as degraded.
	if err := executor.ClearPool(w.Base); err != nil {
		return fmt.Errorf("failed to clear the pool: %w", err)
	}
	if w.RunWatches != nil {
		w.RunWatches(runCtx)
	}
	// A main that can't start, such as when its image can't be pulled,
	// leaves the pool's tasks queued, where their nodes say why, rather
	// than claimed by a worker that can never run them.
	ready := func(ctx context.Context) error {
		if up, err := pool.MainUp(); err != nil || up {
			return err
		}
		logger.Info(ctx, "Waiting for main to start before taking a task")
		return pool.WaitMainUp(ctx)
	}
	src := pooled.NewSource(w.Consumer, pooled.Options{Process: w.Process, Paths: poolTaskPaths(w.Base), Ready: ready})
	w.mu.Lock()
	w.src = src
	if w.stopped != nil {
		src.Stop()
	}
	w.mu.Unlock()
	stopOnTerm := context.AfterFunc(ctx, func() {
		logger.Info(ctx, "Terminated: taking no more tasks, and releasing the task in hand unless it ends first")
		w.Process.Terminate()
		src.Stop()
	})
	defer stopOnTerm()
	logger.Info(ctx, "Taking the pool's tasks")
	source := &recordingSource{TaskSource: src}
	h := &executor.Harness{Process: w.Process, Source: source, Sink: src.Sink(), Role: executor.PoolRole}
	err := h.Run(runCtx)
	w.mu.Lock()
	stopped := w.stopped
	w.mu.Unlock()
	switch {
	case stopped != nil:
		return stopped
	case source.err != nil:
		return source.err
	case errors.Is(err, executor.ErrNoTask):
		logger.Info(ctx, "Terminated before taking a task")
	}
	return nil
}

// Stop is how a task stops the worker: no more tasks are taken, and Run
// returns cause once the task in hand is over. The first cause stands.
func (w *Worker) Stop(cause error) {
	w.mu.Lock()
	defer w.mu.Unlock()
	if w.stopped == nil {
		w.stopped = fmt.Errorf("the worker stopped: %w", cause)
	}
	if w.src != nil {
		w.src.Stop()
	}
}

// recordingSource records the error its source's Next failed with, which
// the harness returns alongside its tasks' own.
type recordingSource struct {
	executor.TaskSource
	err error
}

func (s *recordingSource) Next(ctx context.Context) (executor.Task, bool, error) {
	task, ok, err := s.TaskSource.Next(ctx)
	if err != nil {
		s.err = err
	}
	return task, ok, err
}

// poolTaskPaths gives each task the worker claims directories of its own
// beneath base's, named after its node and made unique by a random suffix:
// main runs the task `current` names once `current` changes, so every task
// needs a new name, even a node's task claimed again after it was released.
func poolTaskPaths(base executor.TaskPaths) func(executor.TaskConfig) (executor.TaskPaths, error) {
	return func(cfg executor.TaskConfig) (executor.TaskPaths, error) {
		return base.PoolTask(fmt.Sprintf("%s-%08x", cfg.NodeID, rand.Uint32()))
	}
}

```

### Core Architecture Module: `pkg/apis/workflow/v1alpha1/utils.go`
```
package v1alpha1

import (
	"fmt"
	"strconv"
	"time"
)

func ParseStringToDuration(durationString string) (time.Duration, error) {
	var duration time.Duration
	// If no units are attached, treat as seconds
	if val, err := strconv.Atoi(durationString); err == nil {
		duration = time.Duration(val) * time.Second
	} else if parsed, err := time.ParseDuration(durationString); err == nil {
		duration = parsed
	} else {
		return 0, fmt.Errorf("unable to parse %s as a duration: %w", durationString, err)
	}
	return duration, nil
}

```

### Core Architecture Module: `pkg/apis/workflow/v1alpha1/validation_utils.go`
```
package v1alpha1

import (
	"fmt"
	"regexp"
	"sort"
	"strings"

	apivalidation "k8s.io/apimachinery/pkg/util/validation"
)

const (
	workflowFieldNameFmt    string = "[a-zA-Z0-9][-a-zA-Z0-9]*"
	workflowFieldNameErrMsg string = "name must consist of alpha-numeric characters or '-', and must start with an alpha-numeric character"
	workflowFieldMaxLength  int    = 128
)

var (
	paramOrArtifactNameRegex = regexp.MustCompile(`^[-a-zA-Z0-9_]+[-a-zA-Z0-9_]*$`)
	workflowFieldNameRegex   = regexp.MustCompile("^" + workflowFieldNameFmt + "$")
)

func isValidParamOrArtifactName(p string) []string {
	var errs []string
	if !paramOrArtifactNameRegex.MatchString(p) {
		return append(errs, "Parameter/Artifact name must consist of alpha-numeric characters, '_' or '-' e.g. my_param_1, MY-PARAM-1")
	}
	return errs
}

// isValidWorkflowFieldName : workflow field name must consist of alpha-numeric characters or '-', and must start with an alpha-numeric character
func isValidWorkflowFieldName(name string) []string {
	var errs []string
	if len(name) > workflowFieldMaxLength {
		errs = append(errs, apivalidation.MaxLenError(workflowFieldMaxLength))
	}
	if !workflowFieldNameRegex.MatchString(name) {
		msg := workflowFieldNameErrMsg + " (e.g. My-name1-2, 123-NAME)"
		errs = append(errs, msg)
	}
	return errs
}

// validateWorkflowFieldNames accepts a slice of strings and
// verifies that the Name field of the structs are:
// * unique
// * non-empty
// * matches matches our regex requirements
func validateWorkflowFieldNames(names []string, isParamOrArtifact bool) error {
	nameSet := make(map[string]bool)

	for i, name := range names {
		if name == "" {
			return fmt.Errorf("[%d].name is required", i)
		}
		var errs []string
		if isParamOrArtifact {
			errs = isValidParamOrArtifactName(name)
		} else {
			errs = isValidWorkflowFieldName(name)
		}
		if len(errs) != 0 {
			return fmt.Errorf("[%d].name: '%s' is invalid: %s", i, name, strings.Join(errs, ";"))
		}
		_, ok := nameSet[name]
		if ok {
			return fmt.Errorf("[%d].name '%s' is not unique", i, name)
		}
		nameSet[name] = true
	}
	return nil
}

// validateNoCycles validates that a dependency graph has no cycles by doing a Depth-First Search
// depGraph is an adjacency list, where key is a node name and value is a list of its dependencies' names
func validateNoCycles(depGraph map[string][]string) error {
	visited := make(map[string]bool)
	var noCyclesHelper func(currentName string, cycyle []string) error
	noCyclesHelper = func(currentName string, cycle []string) error {
		if _, ok := visited[currentName]; ok {
			return nil
		}
		depNames, ok := depGraph[currentName]
		if !ok {
			return nil
		}
		for _, depName := range depNames {
			for _, name := range cycle {
				if depName == name {
					return fmt.Errorf("dependency cycle detected: %s->%s", strings.Join(cycle, "->"), name)
				}
			}
			cycle = append(cycle, depName)
			err := noCyclesHelper(depName, cycle)
			if err != nil {
				return err
			}
			cycle = cycle[0 : len(cycle)-1]
		}
		visited[currentName] = true
		return nil
	}
	names := make([]string, 0)
	for name := range depGraph {
		names = append(names, name)
	}
	// sort names here to make sure the error message has consistent ordering
	// so that we can verify the error message in unit tests
	sort.Strings(names)

	for _, name := range names {
		err := noCyclesHelper(name, []string{})
		if err != nil {
			return err
		}
	}
	return nil
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #18294** (2026-12-28): **Unknown field not rejected**
  *Symptoms*: ### Pre-requisites  - [x] I have double-checked my configuration - [x] I have tested with the `:latest` image tag (i.e. `quay.io/argoproj/workflow-controller:latest`) and can confirm the issue still exists on `:latest`. If not, I have explained why, **in detail**, in my description below. - [x] I have searched existing issues and could not find a match for this bug - [ ] I'd like to contribute the fix myself (see [contributing guide](https://github.com/argoproj/argo-workflows/blob/main/docs/CONTRIBUTING.md))  ### What happened? What did you expect to happen?  Problem: I created a new WorkflowTemplate with this yaml spec:  ```yaml apiVersion: argoproj.io/v1alpha1 kind: WorkflowTemplate metadata:   name: cowsay-template-2   namespace: argo spec:   entrypoint: cowsay   templates:     - name: cowsay       parameters:       - name: message       # parameter declaration       container:         image: rancher/cowsay         command: ["cowsay"]         args: ["{{inputs.parameters.message}}"] ```  I applied this manifest with `kubectl apply`  And the WorkflowTemplate object has been correctly created:  ``` apiVersion: argoproj.io/v1alpha1 kind: WorkflowTemplate metadata:   annotations:     kubectl.kubernetes.io/last-applied-configuration: |       {"apiVersion":"argoproj.io/v1alpha1","kind":"WorkflowTemplate","metadata":{"annotations":{},"name":"cowsay-template-2","namespace":"argo"},"spec":{"entrypoint":"cowsay","templates":[{"container":{"args":["{{inputs.parameters.message}}"],"com

- **Issue #18280** (2026-12-26): **fix(ui): sync cron workflow list filters to URL query params**
  *Symptoms*: See the [pull request guide](https://argo-workflows.readthedocs.io/en/latest/pull-requests/) for details on each item.  - [ ] Ran `make pre-commit -B` - [x] Signed-off commits with [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) messages - [x] PR title is a conventional commit message (it becomes the release notes entry) - [x] Unit or e2e tests cover the change - [ ] For features: an associated issue and a feature description file (`make feature-new`) - [x] Opened as draft; will mark "Ready for review" once builds are green  Fixes #13168  ### Motivation  CronWorkflow list label and state filters were not reflected in the URL, so filtered views could not be shared or restored after refresh. WorkflowTemplate and Workflow lists already sync their filters; the CronWorkflow list was the remaining slice.  ### Modifications  - Initialise CronWorkflow list labels from repeated `label` query params and state from `state` query params (defaulting to Running + Suspended). - Sync label/state/sidePanel filters back to the URL, mirroring the workflow-template list. - Preserve repeated `extraSearchParams` in `historyUrl` by appending instead of setting, so multiple labels are not collapsed. - Add a Jest unit test covering repeated extra search parameters.  ### Verification  Added a Jest unit test in `ui/src/shared/history.test.ts` for repeated extra search parameters. Local test/lint run pending; CI will be the first full check. No Playwright spec added yet.  ### Docum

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

### Incident Patch 1: `a0b204ec` (2026-12-29)
**Commit Message**: fix(controller): do not recreate terminal pods awaiting task results (#17506)

Signed-off-by: Kanishk Singh <[REDACTED_EMAIL]>

**File**: `workflow/controller/container_set_template.go` (modified, +2/-0)
```diff
@@ -11,6 +11,8 @@ func (woc *wfOperationCtx) executeContainerSet(ctx context.Context, nodeName str
 	node, err := woc.wf.GetNodeByName(nodeName)
 	if err != nil {
 		_, node = woc.initializeExecutableNode(ctx, nodeName, wfv1.NodeTypePod, templateScope, tmpl, orgTmpl, opts.boundaryID, wfv1.NodePending, opts.nodeFlag, tmpl.IsDaemon())
+	} else if !node.Pending() {
+		return node, nil
 	}
 	includeScriptOutput, err := woc.includeScriptOutput(ctx, nodeName, opts.boundaryID)
 	if err != nil {
```

**File**: `workflow/controller/deleted_pod_regression_test.go` (added, +132/-0)
```diff
@@ -0,0 +1,132 @@
+package controller
+
+import (
+	"testing"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	apiv1 "k8s.io/api/core/v1"
+
+	wfv1 "github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
+	"github.com/argoproj/argo-workflows/v4/util/logging"
+)
+
+// TestDeletedRunningPodDoesNotRestart verifies that incomplete task results do
+// not turn a deleted pod into an implicit retry, with or without a retry policy.
+func TestDeletedRunningPodDoesNotRestart(t *testing.T) {
+	for _, tc := range []struct {
+		name         string
+		retry        bool
+		dag          bool
+		containerSet bool
+	}{
+		{name: "steps-without-retry"},
+		{name: "steps-with-retry", retry: true},
+		{name: "dag-without-retry", dag: true},
+		{name: "dag-with-retry", retry: true, dag: true},
+		{name: "container-set", containerSet: true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			t.Setenv("RECENTLY_STARTED_POD_DURATION", "") // Use the default informer grace period.
+			ctx := logging.TestContext(t.Context())
+			wf := wfv1.MustUnmarshalWorkflow(`
+apiVersion: argoproj.io/v1alpha1
+kind: Workflow
+metadata:
+  name: deleted-running-pod
+  namespace: default
+spec:
+  entrypoint: main
+  onExit: exit
+  templates:
+  - name: main
+    steps:
+    - - name: run
+        template: work
+  - name: work
+    container:
+      image: argoproj/argosay:v2
+      command: [echo]
+  - name: exit
+    container:
+      image: argoproj/argosay:v2
+      command: [echo]
+`)
+			if tc.dag {
+				wf.Spec.Templates[0].Steps = nil
+				wf.Spec.Templates[0].DAG = &wfv1.DAGTemplate{Tasks: []wfv1.DAGTask{{Name: "run", Template: "work"}}}
+			}
+			if tc.containerSet {
+				work := &wf.Spec.Templates[1]
+				work.Container.Name = "main"
+				work.ContainerSet = &wfv1.ContainerSetTemplate{
+					Containers: []wfv1.ContainerNode{{Container: *work.Container}},
+				}
+				work.Container = nil
+			}
+			if tc.retry {
+				wf.Spec.Templates[1].RetryStrategy = &wfv1.RetryStrategy{RetryPolicy: wfv1.RetryPolicyOnError}
+			}
+			cancel, controller := newController(ctx, wf)
+			defer cancel()
+			woc := r4Operate(t, ctx, controller, wf)
+			pods, err := listPods(ctx, woc)
+			require.NoError(t, err)
+			require.Len(t, pods.Items, 1)
+			nodeID := woc.nodeID(&pods.Items[0])
+			makePodsPhase(ctx, woc, apiv1.PodRunning, r4IncompleteTaskResult(ctx, t))
+			woc = r4Operate(t, ctx, controller, woc.wf)
+			require.Equal(t, wfv1.NodeRunning, woc.wf.Status.Nodes[nodeID].Phase)
+			deletePods(ctx, woc)
+
+			woc = r4Operate(t, ctx, controller, woc.wf)
+			pods, err = listPods(ctx, woc)
+			require.NoError(t, err)
+			require.Empty(t, pods.Items, "must not recreate a running attempt during the grace period")
+			require.Equal(t, wfv1.NodeRunning, woc.wf.Status.Nodes[nodeID].Phase)
+
+			// Expire the grace period without sleeping.
+			t.Setenv("RECENTLY_STARTED_POD_DURATION", "0s")
+			woc = r4Operate(t, ctx, controller, woc.wf)
+			pods, err = listPods(ctx, woc)
+			require.NoError(t, err)
+			require.Empty(t, pods.Items, "must wait for task results instead of recreating the attempt")
+			node := woc.wf.Status.Nodes[nodeID]
+			assert.Equal(t, wfv1.NodeError, node.Phase)
+			assert.Equal(t, "pod deleted", node.Message)
+			assert.False(t, node.Fulfilled())
+			if tc.containerSet {
+				child, childErr := woc.wf.GetNodeByName(node.Name + ".main")
+				require.NoError(t, childErr)
+				assert.Equal(t, wfv1.NodeError, child.Phase)
+			}
+
+			// Allow the existing missing-pod reconciliation to finish the attempt.
+			woc = r4Operate(t, ctx, controller, woc.wf)
+			pods, err = listPods(ctx, woc)
+			require.NoError(t, err)
+			require.Len(t, pods.Items, 1)
+			if tc.retry {
+				assert.NotEqual(t, nodeID, woc.nodeID(&pods.Items[0]), "a configured retry must use a new attempt")
+				makePodsPhase(ctx, woc, apiv1.PodSucceeded)
+				woc = r4Operate(t, ctx, controller, woc.wf)
+			}
+			exitNode, err := woc.wf.GetNodeByName(woc.wf.Name + ".onExit")
+			require.NoError(t, err, "exit handler must run")
+			assert.Equal(t, wfv1.NodePending, exitNode.Phase)
+			makePodsPhase(ctx, woc, apiv1.PodSucceeded)
+			woc = r4Operate(t, ctx, controller, woc.wf)
+			assert.True(t, woc.wf.Status.Phase.Completed())
+			if tc.retry {
+				assert.Equal(t, wfv1.WorkflowSucceeded, woc.wf.Status.Phase)
+			} else {
+				assert.Equal(t, wfv1.NodeError, woc.wf.Status.Nodes[nodeID].Phase)
+				expected := wfv1.WorkflowFailed
+				if tc.dag {
+					expected = wfv1.WorkflowError
+				}
+				assert.Equal(t, expected, woc.wf.Status.Phase)
+			}
+		})
+	}
+}
```

**File**: `workflow/controller/engine_regression_r4_test.go` (modified, +41/-80)
```diff
@@ -1263,11 +1263,9 @@ func r4CompleteTaskResult(ctx context.Context, t *testing.T, woc *wfOperationCtx
 	})
 }
 
-// TestRegressionR4_C11_ItemPodDeleted: the running pod of item A(0:p) is
-// deleted. Only Pending items and running nested DAG/Steps items were
-// dispatched again, so the item's pod was never recreated: A(0:p) ended Error
-// "pod deleted", B was Omitted and the workflow ended Error. Base re-enters
-// every unfinished item on each reconcile, recreates the pod and Succeeds.
+// TestRegressionR4_C11_ItemPodDeleted verifies that
+// a deleted DAG item does not restart without a retry policy;
+// its dependent is omitted after the other item completes.
 func TestRegressionR4_C11_ItemPodDeleted(t *testing.T) {
 	t.Setenv("RECENTLY_STARTED_POD_DURATION", "0")
 	ctx := logging.TestContext(t.Context())
@@ -1288,29 +1286,18 @@ func TestRegressionR4_C11_ItemPodDeleted(t *testing.T) {
 	for range 3 {
 		op()
 	}
-	require.Contains(t, r4PodNodeNames(ctx, t, woc), lost, "the deleted item's pod was not recreated")
-
-	r4SetPodsPhase(t, ctx, woc, apiv1.PodRunning, r4PodForNode(lost))
-	op()
-	for _, name := range []string{lost, other} {
-		r4CompleteTaskResult(ctx, t, woc, name)
-		r4SetPodsPhase(t, ctx, woc, apiv1.PodSucceeded, r4PodForNode(name), withExitCode(0))
-	}
-	for range 2 {
-		op()
-	}
-	r4SetPodsPhase(t, ctx, woc, apiv1.PodSucceeded, r4PodForNode(b))
-	for range 2 {
+	require.NotContains(t, r4PodNodeNames(ctx, t, woc), lost, "a deleted attempt must not restart without a retry policy")
+	r4CompleteTaskResult(ctx, t, woc, other)
+	r4SetPodsPhase(t, ctx, woc, apiv1.PodSucceeded, r4PodForNode(other), withExitCode(0))
+	for range 3 {
 		op()
 	}
-
-	for _, name := range []string{lost, b} {
-		n, err := woc.wf.GetNodeByName(name)
-		if assert.NoError(t, err, name) {
-			assert.Equal(t, wfv1.NodeSucceeded, n.Phase, name)
-		}
-	}
-	assert.Equal(t, wfv1.WorkflowSucceeded, woc.wf.Status.Phase, "nodes left unfulfilled: %v", r4Unfulfilled(woc))
+	n, err := woc.wf.GetNodeByName(lost)
+	require.NoError(t, err)
+	assert.Equal(t, wfv1.NodeError, n.Phase)
+	assert.Equal(t, "pod deleted", n.Message)
+	assert.Equal(t, wfv1.NodeOmitted, r4NodePhase(woc, b))
+	assert.Equal(t, wfv1.WorkflowError, woc.wf.Status.Phase)
 }
 
 const r4C26ItemsSuspendSteps = `
@@ -4962,11 +4949,9 @@ spec:
 	assert.Equal(t, wfv1.WorkflowFailed, woc.wf.Status.Phase)
 }
 
-// TestRegressionR4_C10_LeafAfterDependencyPodLost: the running pod of leaf a
-// is deleted: its node goes Error "pod deleted" with its task result
-// unsynced, so it has not finished, and the pod is recreated. The DAG waits
-// for it, as main's did. HEAD read the transient Error as final and ended the
-// workflow Error while a's new pod ran and Succeeded.
+// TestRegressionR4_C10_LeafAfterDependencyPodLost verifies that
+// a deleted leaf ends the DAG in Error
+// after its dependency succeeds.
 func TestRegressionR4_C10_LeafAfterDependencyPodLost(t *testing.T) {
 	t.Setenv("RECENTLY_STARTED_POD_DURATION", "0")
 	ctx := logging.TestContext(t.Context())
@@ -5005,25 +4990,13 @@ spec:
 	r4SetPodsPhase(t, ctx, woc, apiv1.PodRunning, r4PodForNode(a), r4IncompleteTaskResult(ctx, t))
 	op()
 	r4DeletePod(ctx, t, woc, a)
-	for range 3 {
-		op()
-		dagNode, err := woc.wf.GetNodeByName("r4-c10-chain")
-		require.NoError(t, err)
-		assert.Equal(t, wfv1.NodeRunning, dagNode.Phase, "the DAG while a's pod is recreated")
-	}
-	require.Contains(t, r4PodNodeNames(ctx, t, woc), a, "the deleted pod was not recreated")
-
-	r4SetPodsPhase(t, ctx, woc, apiv1.PodRunning, r4PodForNode(a))
-	op()
-	r4CompleteTaskResult(ctx, t, woc, a)
-	r4SetPodsPhase(t, ctx, woc, apiv1.PodSucceeded, r4PodForNode(a), withExitCode(0))
 	for range 3 {
 		op()
 	}
-	n, err := woc.wf.GetNodeByName(a)
-	require.NoError(t, err)
-	assert.Equal(t, wfv1.NodeSucceeded, n.Phase)
-	assert.Equal(t, wfv1.WorkflowSucceeded, woc.wf.Status.Phase, "message %q", woc.wf.Status.Message)
+	require.NotContains(t, r4PodNodeNames(ctx, t, woc), a)
+	assert.Equal(t, wfv1.NodeSucceeded, r4NodePhase(woc, gen))
+	assert.Equal(t, wfv1.NodeError, r4NodePhase(woc, a))
+	assert.Equal(t, wfv1.WorkflowError, woc.wf.Status.Phase)
 }
 
 // TestRegressionR4_C71_ContinueOnMissingOutputWithFailedSibling: B references
@@ -5224,12 +5197,10 @@ func r4NodePhase(woc *wfOperationCtx, name string) wfv1.NodePhase {
 	return ""
 }
 
-// TestRegressionR4_C9_SingleStepForceDeletedRerunSucceeds: a's running pod
-// vanishes before its task result is complete: a is Error "pod deleted" but
-// has not finished, and its pod is recreated. Its StepGroup waits for the
-// re-run, as main's did; HEAD recorded the group Failed on the transient
-// Error and the workflow ended Failed although the re-run Succeeded.
-func TestRegressionR4_C9_SingleStepForceDeletedRerunSucceeds(t *testing.T) {
+// TestRegressionR4_C9_SingleStepForceDeletedFails verifies that
+// a deleted step without a retry policy fails
+// its group and does not start the next group.
+func TestRegre
```

**File**: `workflow/controller/operator.go` (modified, +8/-0)
```diff
@@ -3477,6 +3477,14 @@ func (woc *wfOperationCtx) executeContainer(ctx context.Context, nodeName string
 	if pool.Pooled(tmpl) {
 		return woc.executePooled(ctx, node, templateScope, *tmpl.Container, tmpl, orgTmpl, opts)
 	}
+	// A missing pod can leave its node Running during the informer grace
+	// period or terminal with an incomplete task result. Never recreate it.
+	// A later reconcile finishes the attempt when its task result completes
+	// or, if its pod is gone, in the missing-pod check. Only then does the
+	// retry policy apply.
+	if !node.Pending() {
+		return node, nil
+	}
 
 	// Check if the output of this container is referenced elsewhere in the Workflow. If so, make sure to include it during
 	// execution.
```

#### Recent Merged Pull Requests:
- **PR #18280** (closed): fix(ui): sync cron workflow list filters to URL query params (@surajjoshie)
- **PR #18273** (closed): chore(deps): update dependency minimatch to v11.0.31 (main) - autoclosed (@renovate[bot])
- **PR #18267** (2026-12-26): docs: remove archived Kaniko from Docker-in-Docker alternatives (@garrett-serviss)
- **PR #18262** (closed): chore(deps): update dependency webpack to v5.114.3 (main) (@renovate[bot])
- **PR #18260** (2026-12-24): chore(deps): update codecov/codecov-action action to v7.2.0 (main) (@renovate[bot])
- **PR #18259** (2026-12-23): test(sync): add the fixtures TestUnusedLocksAreDroppedFromMap needs on 4.1 (@Joibel)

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

## X. controller): do not recreate terminal pods awaiting task results

**RULE**:
When implementing operations in `workflow/controller/container_set_template.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in argoproj/argo-workflows. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a0b204ec`: controller): do not recreate terminal pods awaiting task results. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `workflow/controller/container_set_template.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	} else if !node.Pending() {
		return node, nil
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a0b204ec` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
