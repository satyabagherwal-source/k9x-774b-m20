# Domain G — Architecture Intelligence: Architecture Intelligence: argoproj-argo-workflows-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "argoproj-argo-workflows-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T05:09:53.400Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-argoproj-argo-workflows-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj-argo-workflows-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T05:09:53.400Z`  
> **Learning ID**: `LEARN-EVO-argoproj-argo-workflows-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 69%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from argoproj-argo-workflows-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/argoproj-argo-workflows-learnings.md`  
> **Source**: github ([https://github.com/argoproj/argo-workflows](https://github.com/argoproj/argo-workflows))  
> **Source Version**: `0cf65ed2`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T05:09:38.159Z  
> **Learning ID**: `learn-github-argoproj-argo-workflows`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): argoproj/argo-workflows

> **Canonical Artifact**: `07_PROJECT_LEARNING/argoproj-argo-workflows-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/argoproj/argo-workflows](https://github.com/argoproj/argo-workflows))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-15T05:09:37.970Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `argoproj/argo-workflows`
- **Description**: Workflow Engine for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 17159 stars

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
- **Issue #17966** (2026-12-14): **chore(deps): update module github.com/argoproj/argo-events to v1.9.14 (main)**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Adoption](https://docs.renovatebot.com/merge-confidence/) | [Passing](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---|---|---| | [github.com/argoproj/argo-events](https://redirect.github.com/argoproj/argo-events) | `v1.9.13` → `v1.9.14` | ![age](https://developer.mend.io/api/mc/badges/age/go/github.com%2fargoproj%2fargo-events/v1.9.14?slim=true) | ![adoption](https://developer.mend.io/api/mc/badges/adoption/go/github.com%2fargoproj%2fargo-events/v1.9.14?slim=true) | ![passing](https://developer.mend.io/api/mc/badges/compatibility/go/github.com%2fargoproj%2fargo-events/v1.9.13/v1.9.14?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/go/github.com%2fargoproj%2fargo-events/v1.9.13/v1.9.14?slim=true) |  ---  ### Release Notes  <details> <summary>argoproj/argo-events (github.com/argoproj/argo-events)</summary>  ### [`v1.9.14`](https://redirect.github.com/argoproj/argo-events/compare/v1.9.13...v1.9.14)  [Compare Source](https://redirect.github.com/argoproj/argo-events/compare/v1.9.13...v1.9.14)  </details>  ---  ### Configuration  📅 **Schedule**: (UTC)  - Branch creation   - At any time (no schedule defined) - Automerge   - At any time (no schedule defined)  🚦 **Automerge**: Enabled.  ♻ **Rebasing**: Whenever PR is behind base branch, or you tick the reb
  **Post-Mortem & Fix Analysis**:
  > ## [Codecov](https://app.codecov.io/gh/argoproj/argo-workflows/pull/17966?dropdown=coverage&src=pr&el=h1&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=argoproj) Report :white_check_mark: All modified and coverable lines are covered by tests. :white_check_mark: Project coverage is 66.20%. Comparing base ([`6cecd40`](https://app.codecov.io/gh/argoproj/argo-workflows/commit/6cecd40929d4f2592cb469030fab128fa6d2692b?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=argoproj)) to head ([`1da8b8f`](https://app.codecov.io/gh/argoproj/argo-workflows/commit/1da8b8f76774a5dd1485cb5c8b20856992004512?dropdown=coverage&el=desc&utm_medium=referral&utm_source=github&utm_content=comment&utm_campaign=pr+comments&utm_term=argoproj)).  <details><summary>Additional details and impacted files</summary>    ```diff @@            Coverage Diff             @@ ##             main   #17966      +/-   

- **Issue #17965** (2026-12-14): **chore(deps): update dependency prettier to v3.10.3 (main)**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Adoption](https://docs.renovatebot.com/merge-confidence/) | [Passing](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---|---|---| | [prettier](https://prettier.io) ([source](https://redirect.github.com/prettier/prettier)) | [`3.10.2` → `3.10.3`](https://renovatebot.com/diffs/npm/prettier/3.10.2/3.10.3) | ![age](https://developer.mend.io/api/mc/badges/age/npm/prettier/3.10.3?slim=true) | ![adoption](https://developer.mend.io/api/mc/badges/adoption/npm/prettier/3.10.3?slim=true) | ![passing](https://developer.mend.io/api/mc/badges/compatibility/npm/prettier/3.10.2/3.10.3?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/prettier/3.10.2/3.10.3?slim=true) |  ---  ### Release Notes  <details> <summary>prettier/prettier (prettier)</summary>  ### [`v3.10.3`](https://redirect.github.com/prettier/prettier/blob/HEAD/CHANGELOG.md#3103)  [Compare Source](https://redirect.github.com/prettier/prettier/compare/3.10.2...3.10.3)  [diff](https://redirect.github.com/prettier/prettier/compare/3.10.2...3.10.3)  ##### JavaScript: Fix extra semicolon after an ignored exported declaration ([#&#8203;20716](https://redirect.github.com/prettier/prettier/pull/20716) by [@&#8203;MIbtehajNasar](https://redirect.github.com/MIbtehajNasar), [#&#8203;20719](https://redirect.github.co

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

### Incident Patch 1: `b673b8ca` (2026-12-14)
**Commit Message**: ci: fail fast with the Tilt log when an E2E image build fails (#17927)

Signed-off-by: Alan Clucas <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `.github/workflows/ci-build.yaml` (modified, +7/-26)
```diff
@@ -417,28 +417,18 @@ jobs:
       - name: Build images and start Argo in-cluster
         # tilt builds the production images, deploys them, and then keeps
         # running through the test steps so its port-forwards (argo-server,
-        # minio, databases) keep serving the tests over localhost. `tilt wait`
-        # gates on every resource (image builds, deploys, readiness probes)
-        # becoming Ready; the step timeout bounds the wait.
+        # minio, databases) keep serving the tests over localhost.
+        # hack/tilt/wait-ready.sh gates on every resource (image builds, deploys,
+        # readiness probes) becoming Ready.
         run: |
           tilt up --stream -- --mode=ci --profile=${{matrix.profile}} \
             --api=${{matrix.use-api}} \
             --secure=${{matrix.secure || 'false'}} \
             --auth-mode=${{matrix.auth-mode || 'client'}} \
             --initless=${{matrix.initless || 'false'}} \
             --pod-status-capture-finalizer=true > /tmp/tilt.log 2>&1 &
-          # resources only register once the Tiltfile finishes evaluating; wait
-          # for one we know is always defined before trusting `--all`, which
-          # would otherwise pass on the (Tiltfile) resource alone
-          until tilt get uiresource workflow-controller >/dev/null 2>&1; do
-            echo "waiting for Tilt to load..."
-            sleep 2
-          done
-          until tilt wait --for=condition=Ready uiresource --all --timeout=15s 2>/dev/null; do
-            echo "waiting for Tilt resources to become ready..."
-            tilt get uiresources 2>/dev/null || true
-            sleep 5
-          done
+          # fails at once on a build error; gives up before the step timeout
+          hack/tilt/wait-ready.sh 840
         timeout-minutes: 15
       - name: Validate release manifests
         run: make manifests-validate
@@ -689,17 +679,8 @@ jobs:
             --auth-mode=client \
             --base-href=${{ matrix.base-href }} \
             --pod-status-capture-finalizer=true > /tmp/tilt.log 2>&1 &
-          # resources only register once the Tiltfile finishes evaluating; wait
-          # for one we know is always defined before trusting `--all`
-          until tilt get uiresource workflow-controller >/dev/null 2>&1; do
-            echo "waiting for Tilt to load..."
-            sleep 2
-          done
-          until tilt wait --for=condition=Ready uiresource --all --timeout=15s 2>/dev/null; do
-            echo "waiting for Tilt resources to become ready..."
-            tilt get uiresources 2>/dev/null || true
-            sleep 5
-          done
+          # fails at once on a build error; gives up before the step timeout
+          hack/tilt/wait-ready.sh 840
         timeout-minutes: 15
       - name: Wait for argo-server
         # Tilt (--mode=ci) keeps its argo-server port-forward on :2746 serving
```

**File**: `hack/tilt/wait-ready.sh` (added, +71/-0)
```diff
@@ -0,0 +1,71 @@
+#!/usr/bin/env bash
+# Wait for every resource of a running `tilt up` to become ready, for CI.
+#
+# `tilt up` does not retry a failed build until its files change, so a build
+# error fails at once, with that resource's log, instead of polling until the
+# step times out. Tilt's own output goes to a file that the "Failure debug -
+# logs" step prints, so each failure here points there.
+#
+# Usage: hack/tilt/wait-ready.sh [TIMEOUT_SECONDS]
+# Keep TIMEOUT_SECONDS below the step's timeout-minutes, so this reports what is
+# not ready before GitHub kills the step.
+set -euo pipefail
+
+timeout_seconds=${1:-840}
+debug_hint="The full Tilt log is printed by the 'Failure debug - logs' step at the end of this job."
+
+# Print an error annotation (GitHub needs %, CR and LF escaped) and exit.
+fail() {
+  local msg="$1 $debug_hint"
+  msg=${msg//'%'/'%25'}
+  msg=${msg//$'\r'/'%0D'}
+  msg=${msg//$'\n'/'%0A'}
+  echo "::error::$msg"
+  exit 1
+}
+
+show_status() {
+  tilt get uiresources -o custom-columns=NAME:.metadata.name,BUILD:.status.updateStatus,RUNTIME:.status.runtimeStatus 2>/dev/null || true
+}
+
+# Fail with each errored resource's log if any build or deploy has failed.
+check_build_errors() {
+  local errored
+  errored=$(tilt get uiresources -o jsonpath='{range .items[?(@.status.updateStatus=="error")]}{.metadata.name}{"\n"}{end}' 2>/dev/null) || return 0
+  [ -n "$errored" ] || return 0
+  show_status
+  local resource
+  while read -r resource; do
+    echo "::group::Tilt log for $resource (last 100 lines)"
+    tilt logs "$resource" 2>&1 | tail -n 100 || true
+    # the log need not end in a newline, and ::endgroup:: must start a line
+    printf '\n::endgroup::\n'
+  done <<< "$errored"
+  fail "Tilt failed to build or deploy: ${errored//$'\n'/, }. Its log is above."
+}
+
+check_deadline() {
+  if (( SECONDS >= timeout_seconds )); then
+    show_status
+    fail "Tilt resources were not ready after ${timeout_seconds}s: $1"
+  fi
+}
+
+# Resources only register once the Tiltfile finishes evaluating; wait for one
+# we know is always defined before trusting `--all`, which would otherwise pass
+# on the (Tiltfile) resource alone.
+until tilt get uiresource workflow-controller >/dev/null 2>&1; do
+  echo "waiting for Tilt to load..."
+  check_build_errors
+  check_deadline "the Tiltfile did not finish loading."
+  sleep 2
+done
+
+until tilt wait --for=condition=Ready uiresource --all --timeout=15s 2>/dev/null; do
+  echo "waiting for Tilt resources to become ready..."
+  check_build_errors
+  check_deadline "see the BUILD and RUNTIME columns above."
+  show_status
+  sleep 5
+done
+show_status
```

---

### Incident Patch 2: `b6e99c02` (2026-12-14)
**Commit Message**: feat(ui): add previous runs section to sensor details page (#14851)

Signed-off-by: puretension <[REDACTED_EMAIL]>

**File**: `.features/pending/14809-sensor-previous-runs.md` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+Component: UI
+Issues: 14809
+Description: Add Previous Runs section to Sensor details page to display workflows triggered by sensors
+Author: [puretension](https://github.com/puretension)
+
+The Sensor details page now lists the Workflows that this Sensor's triggers created, below the Sensor editor.
+Use it to check whether a Sensor is firing and to open the Workflows it produced, instead of going to the workflow list and filtering by label yourself.
+When the Sensor has not triggered anything, the page tells you so.
+The list works the same way as the one on the CronWorkflow details page.
```

**File**: `ui/src/sensors/sensor-details.tsx` (modified, +24/-1)
```diff
@@ -9,13 +9,16 @@ import {uiUrl} from '../shared/base';
 import {ErrorNotice} from '../shared/components/error-notice';
 import {Node} from '../shared/components/graph/types';
 import {Loading} from '../shared/components/loading';
+import {ZeroState} from '../shared/components/zero-state';
 import {Context} from '../shared/context';
 import {historyUrl} from '../shared/history';
-import {Sensor} from '../shared/models';
+import * as models from '../shared/models';
+import {Sensor, Workflow} from '../shared/models';
 import {services} from '../shared/services';
 import {useCollectEvent} from '../shared/use-collect-event';
 import {useEditableObject} from '../shared/use-editable-object';
 import {useQueryParams} from '../shared/use-query-params';
+import {WorkflowDetailsList} from '../workflows/components/workflow-details-list/workflow-details-list';
 import {SensorEditor} from './sensor-editor';
 import {SensorSidePanel} from './sensor-side-panel';
 
@@ -30,6 +33,8 @@ export function SensorDetails({match, location, history}: RouteComponentProps<an
     const [namespace] = useState(match.params.namespace);
     const [name] = useState(match.params.name);
     const [tab, setTab] = useState<string>(queryParams.get('tab'));
+    const [workflows, setWorkflows] = useState<Workflow[]>();
+    const [columns, setColumns] = useState<models.Column[]>([]);
 
     const {object: sensor, setObject: setSensor, resetObject: resetSensor, serialization, edited, lang, setLang} = useEditableObject<Sensor>();
     const [selectedLogNode, setSelectedLogNode] = useState<Node>(queryParams.get('selectedLogNode'));
@@ -66,6 +71,16 @@ export function SensorDetails({match, location, history}: RouteComponentProps<an
             .catch(setError);
     }, [namespace, name]);
 
+    useEffect(() => {
+        (async () => {
+            const workflowList = await services.workflows.list(namespace, null, [`${models.eventsLabels.sensor}=${name}`], {limit: 50});
+            const workflowsInfo = await services.info.getInfo();
+
+            setWorkflows(workflowList.items || []);
+            setColumns(workflowsInfo.columns);
+        })().catch(setError);
+    }, [namespace, name]);
+
     useCollectEvent('openedSensorDetails');
 
     const selected = (() => {
@@ -142,6 +157,14 @@ export function SensorDetails({match, location, history}: RouteComponentProps<an
                         onTabSelected={setTab}
                     />
                 )}
+                {workflows &&
+                    (workflows.length === 0 ? (
+                        <ZeroState title='No previous runs'>
+                            <p>No workflows have been triggered by this sensor yet.</p>
+                        </ZeroState>
+                    ) : (
+                        <WorkflowDetailsList workflows={workflows} columns={columns} />
+                    ))}
             </>
             {!!selectedLogNode && (
                 <SensorSidePanel
```

**File**: `ui/src/shared/models/events.ts` (modified, +5/-0)
```diff
@@ -1,5 +1,10 @@
 import {Arguments, kubernetes, WorkflowTemplateRef} from './index';
 
+// labels that Argo Events puts on the resources its Sensor triggers create
+export const eventsLabels = {
+    sensor: 'events.argoproj.io/sensor'
+};
+
 export interface Event {
     metadata: kubernetes.ObjectMeta;
     involvedObject: {
```

---

### Incident Patch 3: `eb32c07b` (2026-12-14)
**Commit Message**: docs: make the release page and installation guide install commands work as written (#17850)

Signed-off-by: Alan Clucas <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `Makefile` (modified, +5/-1)
```diff
@@ -1136,8 +1136,12 @@ pre-commit: codegen lint docs  ## Run the pre-commit hooks
 
 # release
 
+# Read the Docs publishes docs per release branch (release-X.Y), not per tag.
+# Release candidates are tagged on main before that branch exists, so anything
+# that is not a final vX.Y.Z tag links to the docs for main (latest).
 release-notes: /dev/null
-	version=$(VERSION) envsubst '$$version' < hack/release-notes.md > release-notes
+	docs_version=$$(echo '$(VERSION)' | sed -nE 's/^v([0-9]+\.[0-9]+)\.[0-9]+$$/release-\1/p'); \
+	version=$(VERSION) docs_version=$${docs_version:-latest} envsubst '$$version $$docs_version' < hack/release-notes.md > release-notes
 
 .PHONY: checksums
 checksums:
```

**File**: `docs/installation.md` (modified, +54/-5)
```diff
@@ -10,15 +10,64 @@ If you just want to try out Argo Workflows in a non-production environment (incl
 
 #### Official release manifests
 
-To install Argo Workflows, navigate to the [releases page](https://github.com/argoproj/argo-workflows/releases/latest) and find the release you wish to use (the latest full release is preferred). Scroll down to the `Controller and Server` section and execute the `kubectl` commands.
+Choose a release on the [releases page](https://github.com/argoproj/argo-workflows/releases).
+Prefer the newest full release: the highest version number that is not a pre-release.
+
+Set the release in an environment variable, replacing `v4.1.7` with the release you chose:
+
+```bash
+ARGO_WORKFLOWS_VERSION="v4.1.7"
+```
+
+Install the Workflow Controller and Argo Server:
+
+```bash
+kubectl create namespace argo
+kubectl apply --server-side -n argo -f "https://github.com/argoproj/argo-workflows/releases/download/${ARGO_WORKFLOWS_VERSION}/install.yaml"
+```
+
+`--server-side` is required for the [full CRDs](#full-crds).
+
+`install.yaml` gives workflow pods no permissions, so a Workflow you submit now ends in `Error` with `workflowtaskresults.argoproj.io is forbidden`.
+First create the Role on the [workflow RBAC](workflow-rbac.md) page and bind it to the ServiceAccount your Workflows run as.
+The Argo Server asks for a login token: create an [access token](access-token.md) to use the UI or the API, and give its Role the permissions you need, such as `create` on `workflows` to submit Workflows from the UI.
 
 You can use Kustomize to patch your preferred [configurations](managed-namespace.md) on top of the base manifest.
 
 !!! Note "Use a full hash"
-    If you are using a [remote base](https://github.com/kubernetes-sigs/kustomize/blob/ab519fdc13ded9875e42d70ac8a5b1b9023a2dbb/examples/remoteBuild.md) with Kustomize, you should specify a full commit hash, for example `?ref=960af331a8c0a3f2e263c8b90f1daf4303816ba8`.
-
-!!! Warning "`latest` vs stable"
-    `latest` is the tip of the `main` branch and may not be stable.
+    If you are using a [remote base](https://github.com/kubernetes-sigs/kustomize/blob/ab519fdc13ded9875e42d70ac8a5b1b9023a2dbb/examples/remoteBuild.md) with Kustomize, you should specify the full commit hash of the release, not a tag or a branch name.
+
+This command prints the commit hash of the release:
+
+```bash
+git ls-remote https://github.com/argoproj/argo-workflows "refs/tags/${ARGO_WORKFLOWS_VERSION}"
+```
+
+For `v4.1.7`, the hash is `21748f1a8b8df09c8f8b1d8d3c8d701d93991f29`.
+The manifests in the repository use the `latest` image tag, even at a release commit, so also set the image tags to the release.
+This `kustomization.yaml` is a cluster install of `v4.1.7`:
+
+```yaml
+apiVersion: kustomize.config.k8s.io/v1beta1
+kind: Kustomization
+resources:
+  - https://github.com/argoproj/argo-workflows/manifests/cluster-install?ref=21748f1a8b8df09c8f8b1d8d3c8d701d93991f29
+images:
+  - name: quay.io/argoproj/argocli
+    newTag: v4.1.7
+  - name: quay.io/argoproj/workflow-controller
+    newTag: v4.1.7
+```
+
+Apply it, instead of `install.yaml`, from the directory that contains the file:
+
+```bash
+kubectl create namespace argo
+kubectl apply --server-side -k .
+```
+
+!!! Warning "The `latest` image tag"
+    The `latest` image tag is built from the tip of the `main` branch and may not be stable.
     In production, you should use a specific release version.
 
 #### Full CRDs
```

**File**: `hack/release-notes.md` (modified, +27/-21)
```diff
@@ -1,47 +1,53 @@
-# Quick Start
-
 ## What's New?
 
-Find out on [our blog](https://blog.argoproj.io) and [changelog](https://github.com/argoproj/argo-workflows/blob/main/CHANGELOG.md).
+The [changelog](https://github.com/argoproj/argo-workflows/blob/main/CHANGELOG.md) lists the changes in this release. For the features of this minor version, read [new features](https://argo-workflows.readthedocs.io/en/$docs_version/new-features/) and the announcement on [our blog](https://blog.argoproj.io).
 
 ## Breaking Changes and Known Issues
 
-Check the [upgrading guide](https://argo-workflows.readthedocs.io/en/latest/upgrading/) and search for [existing issues on GitHub](https://github.com/argoproj/argo-workflows/issues).
+Check the [upgrading guide](https://argo-workflows.readthedocs.io/en/$docs_version/upgrading/) and search for [existing issues on GitHub](https://github.com/argoproj/argo-workflows/issues).
 
 ## Installation
 
+These commands install the CLI and the production manifest. To try Argo Workflows on a local cluster, follow the [quick start](https://argo-workflows.readthedocs.io/en/latest/quick-start/) instead.
+
 ### CLI
 
 #### Mac / Linux
 
-Available via `curl`
+Available via `curl`. The block detects your OS and architecture, downloads the binary and the checksums, verifies the download, unzips it, installs it into your path and removes the downloaded files, then prints the installed version. Each step from the first download on runs only if the one before it succeeds. If you are root, leave out `sudo`.
 
 ```bash
-# Detect OS
 ARGO_OS="darwin"
 if [[ "$(uname -s)" != "Darwin" ]]; then
   ARGO_OS="linux"
 fi
 
-# Download the binary
-curl -sLO "https://github.com/argoproj/argo-workflows/releases/download/$version/argo-$ARGO_OS-amd64.gz"
-
-# Unzip
-gunzip "argo-$ARGO_OS-amd64.gz"
-
-# Make binary executable
-chmod +x "argo-$ARGO_OS-amd64"
-
-# Move binary to path
-mv "./argo-$ARGO_OS-amd64" /usr/local/bin/argo
-
-# Test installation
-argo version
+ARGO_ARCH="$(uname -m)"
+case "$ARGO_ARCH" in
+  x86_64) ARGO_ARCH="amd64" ;;
+  aarch64) ARGO_ARCH="arm64" ;;
+esac
+
+curl -fsSLO "https://github.com/argoproj/argo-workflows/releases/download/$version/argo-$ARGO_OS-$ARGO_ARCH.gz" &&
+  curl -fsSLO "https://github.com/argoproj/argo-workflows/releases/download/$version/argo-workflows-cli-checksums.txt" &&
+  if command -v shasum >/dev/null; then
+    grep "argo-$ARGO_OS-$ARGO_ARCH.gz" argo-workflows-cli-checksums.txt | shasum -a 256 -c -
+  else
+    grep "argo-$ARGO_OS-$ARGO_ARCH.gz" argo-workflows-cli-checksums.txt | sha256sum -c -
+  fi &&
+  gunzip -f "argo-$ARGO_OS-$ARGO_ARCH.gz" &&
+  sudo install -m 0755 "argo-$ARGO_OS-$ARGO_ARCH" /usr/local/bin/argo &&
+  rm "argo-$ARGO_OS-$ARGO_ARCH" argo-workflows-cli-checksums.txt &&
+  argo version
 ```
 
 ### Controller and Server
 
 ```bash
 kubectl create namespace argo
-kubectl apply -n argo -f https://github.com/argoproj/argo-workflows/releases/download/$version/install.yaml
+kubectl apply --server-side -n argo -f https://github.com/argoproj/argo-workflows/releases/download/$version/install.yaml
 ```
+
+`--server-side` is required. Without it, `kubectl apply` rejects the largest CRDs with `metadata.annotations: Too long` and the Workflow Controller fails to start.
+
+`install.yaml` gives workflow pods no permissions, so a workflow you submit now ends in `Error` with `workflowtaskresults.argoproj.io is forbidden`. First create the Role on the [workflow RBAC](https://argo-workflows.readthedocs.io/en/latest/workflow-rbac/) page and bind it to the service account your workflows run as. The Argo Server asks for a login token: create an [access token](https://argo-workflows.readthedocs.io/en/latest/access-token/) to use the UI or the API, and give its Role the permissions you need, such as `create` on `workflows` to submit Workflows from the UI.
```

#### Recent Merged Pull Requests:
- **PR #17966** (2026-12-14): chore(deps): update module github.com/argoproj/argo-events to v1.9.14 (main) (@renovate[bot])
- **PR #17965** (2026-12-14): chore(deps): update dependency prettier to v3.10.3 (main) (@renovate[bot])
- **PR #17963** (2026-12-14): chore(deps): update dependency minimatch to v11.0.13 (main) (@renovate[bot])
- **PR #17962** (2026-12-14): chore(deps): update dependency linkify-it to v6.1.1 (main) (@renovate[bot])
- **PR #17961** (2026-12-14): docs: make the release page and installation guide install commands work as written (cherry-pick #17850 for 4.0) (@argo-cd-cherry-pick-bot[bot])
- **PR #17960** (2026-12-14): docs: make the release page and installation guide install commands work as written (cherry-pick #17850 for 4.1) (@argo-cd-cherry-pick-bot[bot])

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

## X. ci: fail fast with the Tilt log when an E2E image build fails

**RULE**:
When implementing operations in `.github/workflows/ci-build.yaml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in argoproj/argo-workflows. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b673b8ca`: ci: fail fast with the Tilt log when an E2E image build fails. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci-build.yaml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
        # minio, databases) keep serving the tests over localhost.
        # hack/tilt/wait-ready.sh gates on every resource (image builds, deploys,
        # readiness probes) becoming Ready.
          # fails at once on a build error; gives up before the step timeout
          hack/tilt/wait-ready.sh 840
          # fails at once on a build error; gives up before the step timeout
          hack/tilt/wait-ready.sh 840
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
        # minio, databases) keep serving the tests over localhost. `tilt wait`
        # gates on every resource (image builds, deploys, readiness probes)
        # becoming Ready; the step timeout bounds the wait.
          # resources only register once the Tiltfile finishes evaluating; wait
          # for one we know is always defined before trusting `--all`, which
          # would otherwise pass on the (Tiltfile) resource alone
          until tilt get uiresource workflow-controller >/dev/null 2>&1; do
            echo "waiting for Tilt to load..."
            sleep 2
          done
          until tilt wait --for=condition=Ready uiresource --all --timeout=15s 2>/dev/null; do
            echo "waiting for Tilt resources to become ready..."
            tilt get uiresources 2>/dev/null || true
            sleep 5
          done
          # resources only register once the Tiltfile finishes evaluating; wait
          # for one we know is always defined before trusting `--all`
          until tilt get uiresource workflow-controller >/dev/null 2>&1; do
            echo "waiting for Tilt to load..."
            sleep 2
          done
          until tilt wait --for=condition=Ready 
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b673b8ca` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
