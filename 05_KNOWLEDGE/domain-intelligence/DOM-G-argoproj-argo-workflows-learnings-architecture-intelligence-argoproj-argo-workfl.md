# Domain G — Architecture Intelligence: Architecture Intelligence: argoproj-argo-workflows-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "argoproj-argo-workflows-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T17:48:15.214Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-argoproj-argo-workflows-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj-argo-workflows-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T17:48:15.214Z`  
> **Learning ID**: `LEARN-EVO-argoproj-argo-workflows-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), D (Research & Knowledge Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 54%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from argoproj-argo-workflows-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/argoproj-argo-workflows-learnings.md`  
> **Source**: github ([https://github.com/argoproj/argo-workflows](https://github.com/argoproj/argo-workflows))  
> **Source Version**: `f36a86d1`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-31T17:48:06.354Z  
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
> **Harvest Timestamp**: 2026-12-31T17:48:06.349Z  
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
- **Issue #18317** (2026-12-30): **fix(controller): stop counting deleted workflows towards retentionPolicy**
  *Symptoms*: <!-- markdownlint-disable MD041 -- this is rendered within existing HTML, so allow starting without an H1 -->  See the [pull request guide](https://argo-workflows.readthedocs.io/en/latest/pull-requests/) for details on each item.  - [ ] Ran `make pre-commit -B` - [x] Signed-off commits with [Conventional Commit](https://www.conventionalcommits.org/en/v1.0.0/) messages - [x] PR title is a conventional commit message (it becomes the release notes entry) - [x] Unit or e2e tests cover the change - [ ] For features: an associated issue and a feature description file (`make feature-new`) - [x] Opened as draft; will mark "Ready for review" once builds are green  Fixes #14081  ### Motivation  With `retentionPolicy` set, the controller can delete workflows before the limit is reached.  The GC controller keeps the completed workflows of each phase in a heap and deletes the oldest one when the heap is over the limit. It adds workflows on informer add and update events but has no delete handler. A workflow removed by something else (a CronWorkflow history limit, a TTL, `argo delete`) stays in the heap and still counts, so an older workflow that should have been kept is deleted instead.  A failed workflow that is retried has the same problem: it keeps counting as failed after it is running again.  ### Modifications  Added a `DeleteFunc` to the retention event handler, which takes the workflow out of the heap. The filter only passes completed workflows, so client-go also calls it when a wo

- **Issue #18294** (2026-12-28): **Unknown field not rejected**
  *Symptoms*: ### Pre-requisites  - [x] I have double-checked my configuration - [x] I have tested with the `:latest` image tag (i.e. `quay.io/argoproj/workflow-controller:latest`) and can confirm the issue still exists on `:latest`. If not, I have explained why, **in detail**, in my description below. - [x] I have searched existing issues and could not find a match for this bug - [ ] I'd like to contribute the fix myself (see [contributing guide](https://github.com/argoproj/argo-workflows/blob/main/docs/CONTRIBUTING.md))  ### What happened? What did you expect to happen?  Problem: I created a new WorkflowTemplate with this yaml spec:  ```yaml apiVersion: argoproj.io/v1alpha1 kind: WorkflowTemplate metadata:   name: cowsay-template-2   namespace: argo spec:   entrypoint: cowsay   templates:     - name: cowsay       parameters:       - name: message       # parameter declaration       container:         image: rancher/cowsay         command: ["cowsay"]         args: ["{{inputs.parameters.message}}"] ```  I applied this manifest with `kubectl apply`  And the WorkflowTemplate object has been correctly created:  ``` apiVersion: argoproj.io/v1alpha1 kind: WorkflowTemplate metadata:   annotations:     kubectl.kubernetes.io/last-applied-configuration: |       {"apiVersion":"argoproj.io/v1alpha1","kind":"WorkflowTemplate","metadata":{"annotations":{},"name":"cowsay-template-2","namespace":"argo"},"spec":{"entrypoint":"cowsay","templates":[{"container":{"args":["{{inputs.parameters.message}}"],"com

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

### Incident Patch 1: `46dd13da` (2026-12-30)
**Commit Message**: fix(sync): release leaked semaphore slots and fix lock queue races (#17964)

Signed-off-by: ZeroOps <[REDACTED_EMAIL]>

**File**: `pkg/apis/workflow/v1alpha1/workflow_types.go` (modified, +11/-10)
```diff
@@ -602,25 +602,22 @@ func (w *Workflow) GetSemaphoreKeys() []string {
 	if w.Spec.WorkflowTemplateRef == nil {
 		templates = w.Spec.Templates
 		if w.Spec.Synchronization != nil {
-			for _, configMapRef := range w.Spec.Synchronization.getSemaphoreConfigMapRefs() {
-				key := fmt.Sprintf("%s/%s", namespace, configMapRef.Name)
+			for _, key := range w.Spec.Synchronization.getSemaphoreConfigMapKeys(namespace) {
 				keyMap[key] = true
 			}
 		}
 	} else if w.Status.StoredWorkflowSpec != nil {
 		templates = w.Status.StoredWorkflowSpec.Templates
 		if w.Status.StoredWorkflowSpec.Synchronization != nil {
-			for _, configMapRef := range w.Status.StoredWorkflowSpec.Synchronization.getSemaphoreConfigMapRefs() {
-				key := fmt.Sprintf("%s/%s", namespace, configMapRef.Name)
+			for _, key := range w.Status.StoredWorkflowSpec.Synchronization.getSemaphoreConfigMapKeys(namespace) {
 				keyMap[key] = true
 			}
 		}
 	}
 
 	for _, tmpl := range templates {
 		if tmpl.Synchronization != nil {
-			for _, configMapRef := range tmpl.Synchronization.getSemaphoreConfigMapRefs() {
-				key := fmt.Sprintf("%s/%s", namespace, configMapRef.Name)
+			for _, key := range tmpl.Synchronization.getSemaphoreConfigMapKeys(namespace) {
 				keyMap[key] = true
 			}
 		}
@@ -1969,14 +1966,18 @@ type Synchronization struct {
 	Mutexes []*Mutex `json:"mutexes,omitempty" protobuf:"bytes,4,opt,name=mutexes"`
 }
 
-func (s *Synchronization) getSemaphoreConfigMapRefs() []*apiv1.ConfigMapKeySelector {
-	selectors := make([]*apiv1.ConfigMapKeySelector, 0)
+func (s *Synchronization) getSemaphoreConfigMapKeys(defaultNamespace string) []string {
+	keys := make([]string, 0)
 	for _, semaphore := range s.Semaphores {
 		if semaphore.ConfigMapKeyRef != nil {
-			selectors = append(selectors, semaphore.ConfigMapKeyRef)
+			namespace := semaphore.Namespace
+			if namespace == "" {
+				namespace = defaultNamespace
+			}
+			keys = append(keys, fmt.Sprintf("%s/%s", namespace, semaphore.ConfigMapKeyRef.Name))
 		}
 	}
-	return selectors
+	return keys
 }
 
 type SyncDatabaseRef struct {
```

**File**: `pkg/apis/workflow/v1alpha1/workflow_types_test.go` (modified, +9/-0)
```diff
@@ -1179,6 +1179,15 @@ func TestWorkflow_GetSemaphoreKeys(t *testing.T) {
 	assert.Contains(keys, "test/template")
 	assert.Contains(keys, "test/template-b")
 	assert.Contains(keys, "test/template1")
+
+	wf.Status.StoredWorkflowSpec.Synchronization.Semaphores[0].Namespace = "other"
+	wf.Status.StoredWorkflowSpec.Templates[0].Synchronization.Semaphores[1].Namespace = "other"
+	keys = wf.GetSemaphoreKeys()
+	assert.Len(keys, 4)
+	assert.Contains(keys, "other/test")
+	assert.Contains(keys, "test/template")
+	assert.Contains(keys, "other/template-b")
+	assert.Contains(keys, "test/template1")
 }
 
 func TestTemplate_IsMainContainerNamed(t *testing.T) {
```

**File**: `workflow/controller/controller.go` (modified, +15/-1)
```diff
@@ -688,14 +688,28 @@ func (wfc *WorkflowController) initManagers(ctx context.Context) error {
 	// possibly acquired by someone else since). The database is the source of
 	// truth, so these workflows must not keep running on a hold it does not
 	// back: fail them; persistUpdates releases any locks they still hold.
+	failed := make(map[string]bool)
 	for _, stale := range staleHolds {
 		woc := newWorkflowOperationCtx(ctx, stale.WF, wfc)
 		wocCtx := logging.WithLogger(ctx, woc.log)
 		wocCtx = woc.markWorkflowFailed(wocCtx, fmt.Sprintf("Failed to re-establish synchronization lock at controller startup: %s", stale.Reason))
 		woc.persistUpdates(wocCtx)
+		if !woc.reapplyFailed && woc.wf.Status.Fulfilled() && !reconciliationNeeded(woc.wf) {
+			failed[woc.wf.Namespace+"/"+woc.wf.Name] = true
+		}
 	}
 
-	if err := wfc.throttler.Init(wfList.Items); err != nil {
+	// Workflows saved as failed above are completed, so nothing would ever remove
+	// them from the throttler: leave them out rather than count them as running.
+	// One that still needs artifact cleanup keeps its slot so the cleanup is not
+	// held back by admission, and is removed once the cleanup is done.
+	running := make([]wfv1.Workflow, 0, len(wfList.Items))
+	for _, wf := range wfList.Items {
+		if !failed[wf.Namespace+"/"+wf.Name] {
+			running = append(running, wf)
+		}
+	}
+	if err := wfc.throttler.Init(running); err != nil {
 		return err
 	}
 
```

**File**: `workflow/controller/controller_stale_hold_test.go` (added, +113/-0)
```diff
@@ -0,0 +1,113 @@
+//go:build !windows
+
+package controller
+
+import (
+	"errors"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	apiv1 "k8s.io/api/core/v1"
+	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
+	"k8s.io/apimachinery/pkg/runtime"
+	k8stesting "k8s.io/client-go/testing"
+
+	"github.com/argoproj/argo-workflows/v4/config"
+	wfv1 "github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
+	fakewfclientset "github.com/argoproj/argo-workflows/v4/pkg/client/clientset/versioned/fake"
+	sqldbtest "github.com/argoproj/argo-workflows/v4/test/util/sqldb"
+	"github.com/argoproj/argo-workflows/v4/util/logging"
+	"github.com/argoproj/argo-workflows/v4/workflow/common"
+	"github.com/argoproj/argo-workflows/v4/workflow/sync"
+)
+
+// A Running workflow whose database mutex hold is gone at startup is failed by
+// initManagers. Once that is saved it is completed, so nothing ever removes it
+// from the throttler: it must not be counted as running, or it holds a
+// parallelism slot for good. If the save fails it is still running and must
+// keep its slot, as must a failed workflow that still needs artifact cleanup.
+func TestInitManagersStaleHoldParallelism(t *testing.T) {
+	ctx := logging.TestContext(t.Context())
+	dbCfg := sqldbtest.Postgres(ctx, t)
+
+	for name, tt := range map[string]struct {
+		saveFails     bool
+		artifactGC    bool
+		otherAdmitted bool
+	}{
+		"Saved":           {saveFails: false, otherAdmitted: true},
+		"SaveFailed":      {saveFails: true, otherAdmitted: false},
+		"SavedArtifactGC": {saveFails: false, artifactGC: true, otherAdmitted: false},
+	} {
+		t.Run(name, func(t *testing.T) {
+			cancel, controller := newController(ctx, func(c *WorkflowController) {
+				c.Config.Parallelism = 1
+				c.namespace = "default"
+			})
+			defer cancel()
+
+			_, err := controller.kubeclientset.CoreV1().Secrets(controller.namespace).Create(ctx, &apiv1.Secret{
+				ObjectMeta: metav1.ObjectMeta{Name: "sync-db"},
+				Data:       map[string][]byte{"username": []byte(sqldbtest.Username), "password": []byte(sqldbtest.Password)},
+			}, metav1.CreateOptions{})
+			require.NoError(t, err)
+			pgCfg := *dbCfg.PostgreSQL
+			pgCfg.UsernameSecret = apiv1.SecretKeySelector{LocalObjectReference: apiv1.LocalObjectReference{Name: "sync-db"}, Key: "username"}
+			pgCfg.PasswordSecret = apiv1.SecretKeySelector{LocalObjectReference: apiv1.LocalObjectReference{Name: "sync-db"}, Key: "password"}
+			syncCfg := &config.SyncConfig{ControllerName: "test-" + name, DBConfig: config.DBConfig{PostgreSQL: &pgCfg}}
+			controller.syncManager, err = sync.NewLockManager(ctx, controller.kubeclientset, controller.namespace, syncCfg, getSyncLimitFunc(ctx, controller.kubeclientset), func(string) {}, workflowExistenceFunc, true)
+			require.NoError(t, err)
+
+			// The workflow records a hold on a database mutex that the database
+			// does not have, as when the hold expired while no controller ran.
+			wf := wfv1.MustUnmarshalWorkflow(`
+metadata:
+  name: stale-wf
+  namespace: default
+  labels:
+    workflows.argoproj.io/phase: Running
+spec:
+  entrypoint: main
+  templates:
+    - name: main
+      container:
+        image: my-image
+status:
+  phase: Running
+  synchronization:
+    mutex:
+      holding:
+        - mutex: default/Database/my-mutex
+          holder: default/stale-wf
+`)
+			if tt.artifactGC {
+				wf.Finalizers = []string{common.FinalizerArtifactGC}
+			}
+			_, err = controller.wfclientset.ArgoprojV1alpha1().Workflows("default").Create(ctx, wf, metav1.CreateOptions{})
+			require.NoError(t, err)
+			if tt.saveFails {
+				controller.wfclientset.(*fakewfclientset.Clientset).PrependReactor("update", "workflows", func(k8stesting.Action) (bool, runtime.Object, error) {
+					return true, nil, errors.New("connection reset by peer")
+				})
+			}
+
+			controller.throttler = controller.newThrottler()
+			require.NoError(t, controller.initManagers(ctx))
+
+			saved, err := controller.wfclientset.ArgoprojV1alpha1().Workflows("default").Get(ctx, "stale-wf", metav1.GetOptions{})
+			require.NoError(t, err)
+			if tt.saveFails {
+				require.Equal(t, wfv1.WorkflowRunning, saved.Status.Phase)
+			} else {
+				require.Equal(t, wfv1.WorkflowFailed, saved.Status.Phase)
+			}
+
+			// With parallelism 1, another workflow is admitted only if the stale
+			// workflow does not hold the slot.
+			controller.throttler.Add("default/other-wf", 0, time.Now())
+			assert.Equal(t, tt.otherAdmitted, controller.throttler.Admit("default/other-wf"))
+		})
+	}
+}
```

**File**: `workflow/sync/database_semaphore.go` (modified, +4/-0)
```diff
@@ -237,6 +237,10 @@ func (s *databaseSemaphore) addToQueue(ctx context.Context, holderKey string, pr
 		Time:       creationTime,
 	}
 	err = s.queries.AddToQueue(ctx, record)
+	// A retry after a lost reply can hit the row the first attempt already inserted
+	if sqldb.IsDuplicateKey(err) {
+		return nil
+	}
 	return err
 }
 
```

**File**: `workflow/sync/database_semaphore_test.go` (modified, +37/-0)
```diff
@@ -1,6 +1,8 @@
 package sync
 
 import (
+	"context"
+	"fmt"
 	"runtime"
 	"testing"
 	"time"
@@ -183,6 +185,41 @@ func TestDifferentSemaphoreDBSemaphore(t *testing.T) {
 	}
 }
 
+// replayedInsertQueries runs AddToQueue twice, as SessionProxy.With does when
+// the reply to an applied insert is lost and the statement is run again.
+type replayedInsertQueries struct {
+	syncdb.SyncQueries
+}
+
+func (q *replayedInsertQueries) AddToQueue(ctx context.Context, record *syncdb.StateRecord) error {
+	if err := q.SyncQueries.AddToQueue(ctx, record); err != nil {
+		return err
+	}
+	if err := q.SyncQueries.AddToQueue(ctx, record); err != nil {
+		return fmt.Errorf("operation failed after reconnection: %w", err)
+	}
+	return nil
+}
+
+// TestAddToQueueReplayedInsertDBSemaphore tests that a replayed queue insert leaves the workflow waiting in the queue
+func TestAddToQueueReplayedInsertDBSemaphore(t *testing.T) {
+	ctx := logging.TestContext(t.Context())
+	for _, dbType := range testDBTypes {
+		t.Run(string(dbType), func(t *testing.T) {
+			nextWorkflow := func(key string) {}
+			s, _, deferfunc := createTestDatabaseSemaphore(ctx, t, "bar", "foo", 1, 0, nextWorkflow, dbType)
+			defer deferfunc()
+			s.queries = &replayedInsertQueries{SyncQueries: s.queries}
+
+			require.NoError(t, s.addToQueue(ctx, "foo/wf-01", 0, time.Now()))
+
+			pending, err := s.getCurrentPending(ctx)
+			require.NoError(t, err)
+			assert.Equal(t, []string{"foo/wf-01"}, pending)
+		})
+	}
+}
+
 // TestMutexAndSemaphoreWithSameName tests that a mutex and semaphore with the same name don't interfere with each other
 func TestMutexAndSemaphoreWithSameName(t *testing.T) {
 	ctx := logging.TestContext(t.Context())
```

**File**: `workflow/sync/semaphore.go` (modified, +2/-2)
```diff
@@ -209,8 +209,8 @@ func isSameWorkflowNodeKeys(firstKey, secondKey string) bool {
 	if len(firstItems) != len(secondItems) {
 		return false
 	}
-	// compare workflow name
-	return firstItems[1] == secondItems[1]
+	// compare workflow namespace and name
+	return workflowKey(firstKey) == workflowKey(secondKey)
 }
 
 // checkAcquire examines if tryAcquire would succeed
```

**File**: `workflow/sync/semaphore_test.go` (modified, +2/-0)
```diff
@@ -90,6 +90,8 @@ func TestIsSameWorkflowNodeKeys(t *testing.T) {
 	assert.False(t, isSameWorkflowNodeKeys(nodeWf1key1, nodeWf2key1))
 	assert.False(t, isSameWorkflowNodeKeys(wfkey1, wfkey2))
 	assert.True(t, isSameWorkflowNodeKeys(nodeWf2key1, nodeWf2key2))
+	assert.False(t, isSameWorkflowNodeKeys("ns1/wf-1", "ns2/wf-1"))
+	assert.False(t, isSameWorkflowNodeKeys("ns1/wf-1/node-1", "ns2/wf-1/node-2"))
 }
 
 // testTryAcquireSemaphore tests the tryAcquire method for one semaphore implementation
```

---

### Incident Patch 2: `e58750c6` (2026-12-30)
**Commit Message**: fix(controller): reject a synchronization block with no lock name (#16890)

Signed-off-by: youdie006 <[REDACTED_EMAIL]>
Co-authored-by: youdie006 <[REDACTED_EMAIL]>

**File**: `workflow/sync/lock_name.go` (modified, +15/-2)
```diff
@@ -81,14 +81,24 @@ func getMutexLockName(mtx *v1alpha1.Mutex, wfNamespace string) *lockName {
 }
 
 func (i *syncItem) lockName(wfNamespace string) (*lockName, error) {
+	var ln *lockName
 	switch {
 	case i.semaphore != nil:
-		return getSemaphoreLockName(i.semaphore, wfNamespace)
+		var err error
+		ln, err = getSemaphoreLockName(i.semaphore, wfNamespace)
+		if err != nil {
+			return nil, err
+		}
 	case i.mutex != nil:
-		return getMutexLockName(i.mutex, wfNamespace), nil
+		ln = getMutexLockName(i.mutex, wfNamespace)
 	default:
 		return nil, fmt.Errorf("cannot get lockName if not semaphore or mutex")
 	}
+	// String panics for a name that DecodeLockName does not accept
+	if err := ln.validate(); err != nil {
+		return nil, err
+	}
+	return ln, nil
 }
 
 func DecodeLockName(ctx context.Context, name string) (LockName, error) {
@@ -145,6 +155,9 @@ func (ln *lockName) validate() error {
 	if ln.kind == lockKindConfigMap && ln.key == "" {
 		return errors.New(errors.CodeBadRequest, "Invalid lock key: Key is missing for ConfigMap lock")
 	}
+	if strings.Contains(ln.namespace, "/") || ln.kind == lockKindConfigMap && strings.Contains(ln.resourceName+ln.key, "/") {
+		return errors.New(errors.CodeBadRequest, "Invalid lock key: \"/\" is not allowed in a namespace, ConfigMap name or key")
+	}
 	return nil
 }
 
```

**File**: `workflow/sync/lock_name_test.go` (modified, +41/-0)
```diff
@@ -6,6 +6,7 @@ import (
 
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/require"
+	"k8s.io/client-go/kubernetes/fake"
 
 	"github.com/argoproj/argo-workflows/v4/util/logging"
 )
@@ -168,3 +169,43 @@ func TestNeedDBSession(t *testing.T) {
 		})
 	}
 }
+
+func TestTryAcquireInvalidLockName(t *testing.T) {
+	tests := map[string]struct {
+		sync    string
+		wantErr string
+	}{
+		"mutex without a name":              {`    mutexes: [{namespace: default}]`, "ResourceName is missing"},
+		"database mutex without a name":     {`    mutexes: [{database: true}]`, "ResourceName is missing"},
+		"semaphore without a ConfigMap":     {`    semaphores: [{configMapKeyRef: {key: workflow}}]`, "ResourceName is missing"},
+		"semaphore without a key":           {`    semaphores: [{configMapKeyRef: {name: my-config}}]`, "Key is missing"},
+		"database semaphore without a key":  {`    semaphores: [{database: {}}]`, "ResourceName is missing"},
+		"semaphore without a reference":     {`    semaphores: [{}]`, "without a ConfigMapRef or Database"},
+		"slash in the ConfigMap name":       {`    semaphores: [{configMapKeyRef: {name: my/config, key: workflow}}]`, `"/" is not allowed`},
+		"slash in the ConfigMap key":        {`    semaphores: [{configMapKeyRef: {name: my-config, key: a/b}}]`, `"/" is not allowed`},
+		"slash in the namespace":            {`    mutexes: [{name: test, namespace: a/b}]`, `"/" is not allowed`},
+		"slash in the name of a mutex":      {`    mutexes: [{name: a/b}]`, ""},
+		"mutex with a name and a namespace": {`    mutexes: [{name: test, namespace: other}]`, ""},
+	}
+	for name, tt := range tests {
+		t.Run(name, func(t *testing.T) {
+			ctx := logging.TestContext(t.Context())
+			kube := fake.NewClientset()
+			syncManager, err := NewLockManager(ctx, kube, "", nil, GetSyncLimitFunc(kube), func(string) {}, WorkflowExistenceFunc, false)
+			require.NoError(t, err)
+
+			wf := templatedWorkflow("one", tt.sync)
+			var acquired bool
+			require.NotPanics(t, func() {
+				acquired, _, _, _, err = syncManager.TryAcquire(ctx, wf, "", wf.Spec.Synchronization)
+			})
+			if tt.wantErr != "" {
+				require.ErrorContains(t, err, "requested configuration is invalid")
+				require.ErrorContains(t, err, tt.wantErr)
+				return
+			}
+			require.NoError(t, err)
+			assert.True(t, acquired)
+		})
+	}
+}
```

---

### Incident Patch 3: `f36a86d1` (2026-12-30)
**Commit Message**: fix(controller): stop counting deleted workflows towards retentionPolicy (#18317)

Signed-off-by: Harjot Singh <[REDACTED_EMAIL]>

**File**: `workflow/gccontroller/gc_controller.go` (modified, +14/-1)
```diff
@@ -21,6 +21,7 @@ import (
 	wfv1 "github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
 	wfclientset "github.com/argoproj/argo-workflows/v4/pkg/client/clientset/versioned"
 	commonutil "github.com/argoproj/argo-workflows/v4/util"
+	informerutil "github.com/argoproj/argo-workflows/v4/util/informer"
 	"github.com/argoproj/argo-workflows/v4/util/logging"
 	"github.com/argoproj/argo-workflows/v4/workflow/common"
 	"github.com/argoproj/argo-workflows/v4/workflow/metrics"
@@ -89,7 +90,7 @@ func NewController(ctx context.Context, wfClientset wfclientset.Interface, wfInf
 
 	_, err = wfInformer.AddEventHandler(cache.FilteringResourceEventHandler{
 		FilterFunc: func(obj any) bool {
-			un, ok := obj.(*unstructured.Unstructured)
+			un, ok := informerutil.Untombstone(obj).(*unstructured.Unstructured)
 			return ok && common.IsDone(un)
 		},
 		Handler: cache.ResourceEventHandlerFuncs{
@@ -99,6 +100,8 @@ func NewController(ctx context.Context, wfClientset wfclientset.Interface, wfInf
 			AddFunc: func(obj any) {
 				controller.retentionEnqueue(ctx, obj)
 			},
+			// also called when a completed workflow is retried, as it no longer passes the filter
+			DeleteFunc: controller.retentionDequeue,
 		},
 	})
 	if err != nil {
@@ -129,6 +132,16 @@ func (c *Controller) retentionEnqueue(ctx context.Context, obj any) {
 	}
 }
 
+// retentionDequeue stops counting a workflow towards the retention policy.
+func (c *Controller) retentionDequeue(obj any) {
+	key, _ := cache.DeletionHandlingMetaNamespaceKeyFunc(obj)
+	c.orderedQueueLock.Lock()
+	defer c.orderedQueueLock.Unlock()
+	for _, queue := range c.orderedQueue {
+		queue.Remove(key)
+	}
+}
+
 func (c *Controller) Run(ctx context.Context, workflowGCWorkers int) error {
 	defer runtimeutil.HandleCrash()
 	defer c.workqueue.ShutDown()
```

**File**: `workflow/gccontroller/gc_controller_test.go` (modified, +54/-0)
```diff
@@ -15,13 +15,17 @@ import (
 	"k8s.io/apimachinery/pkg/runtime/schema"
 	k8stesting "k8s.io/client-go/testing"
 	"k8s.io/client-go/tools/cache"
+	fcache "k8s.io/client-go/tools/cache/testing"
 	"k8s.io/client-go/util/workqueue"
 	testingclock "k8s.io/utils/clock/testing"
 
+	"github.com/argoproj/argo-workflows/v4/config"
 	wfv1 "github.com/argoproj/argo-workflows/v4/pkg/apis/workflow/v1alpha1"
 	fakewfclientset "github.com/argoproj/argo-workflows/v4/pkg/client/clientset/versioned/fake"
+	testutil "github.com/argoproj/argo-workflows/v4/test/util"
 	"github.com/argoproj/argo-workflows/v4/util/logging"
 	"github.com/argoproj/argo-workflows/v4/util/telemetry"
+	"github.com/argoproj/argo-workflows/v4/workflow/common"
 	"github.com/argoproj/argo-workflows/v4/workflow/metrics"
 	"github.com/argoproj/argo-workflows/v4/workflow/util"
 )
@@ -330,3 +334,53 @@ status:
 	assert.Equal(t, "5", *got.ResourceVersion)
 	assert.Eventually(t, func() bool { return controller.workqueue.Len() == 1 }, 5*time.Second, 10*time.Millisecond, "looked at again")
 }
+
+// A workflow which something else deleted, or which was retried, must not use up the retention limit.
+func TestRetentionCountsOnlyCompletedWorkflows(t *testing.T) {
+	completed := func(name string, age time.Duration) *unstructured.Unstructured {
+		un := testutil.MustUnmarshalUnstructured("@testdata/succeeded-workflow.yaml")
+		un.SetName(name)
+		un.SetCreationTimestamp(metav1.NewTime(time.Now().Add(-age)))
+		return un
+	}
+	tests := map[string]func(source *fcache.FakeControllerSource, un *unstructured.Unstructured){
+		"Deleted": func(source *fcache.FakeControllerSource, un *unstructured.Unstructured) {
+			source.Delete(un)
+		},
+		"DeletedDuringWatchGap": func(source *fcache.FakeControllerSource, un *unstructured.Unstructured) {
+			source.DeleteDropWatch(un)
+			source.ResetWatch()
+		},
+		"Retried": func(source *fcache.FakeControllerSource, un *unstructured.Unstructured) {
+			un.SetLabels(map[string]string{common.LabelKeyCompleted: "false", common.LabelKeyPhase: "Running"})
+			source.Modify(un)
+		},
+	}
+	for name, stopCounting := range tests {
+		t.Run(name, func(t *testing.T) {
+			ctx := logging.TestContext(t.Context())
+			source := fcache.NewFakeControllerSource()
+			informer := cache.NewSharedIndexInformer(source, &unstructured.Unstructured{}, 0, nil)
+			policy := &config.RetentionPolicy{Completed: 2, Failed: 0}
+			controller := NewController(ctx, fakewfclientset.NewClientset(), informer, newTTLController(t).metrics, policy, nil)
+			go informer.Run(ctx.Done())
+
+			source.Add(completed("oldest", 3*time.Hour))
+			source.Add(completed("middle", 2*time.Hour))
+			require.Eventually(t, func() bool { return len(informer.GetStore().ListKeys()) == 2 }, 10*time.Second, 10*time.Millisecond)
+			stopCounting(source, completed("middle", 2*time.Hour))
+			require.Eventually(t, func() bool {
+				obj, exists, _ := informer.GetStore().GetByKey("default/middle")
+				return !exists || !common.IsDone(obj.(*unstructured.Unstructured))
+			}, 10*time.Second, 10*time.Millisecond)
+			source.Add(completed("newest", time.Hour))
+
+			// events are handled in order, so this is queued only once "newest" has been counted
+			failed := completed("failed", time.Hour)
+			failed.SetLabels(map[string]string{common.LabelKeyCompleted: "true", common.LabelKeyPhase: "Failed"})
+			source.Add(failed)
+			key, _ := controller.workqueue.Get()
+			assert.Equal(t, "default/failed", key, "no succeeded workflow is over the limit")
+		})
+	}
+}
```

**File**: `workflow/gccontroller/heap.go` (modified, +14/-0)
```diff
@@ -1,7 +1,10 @@
 package gccontroller
 
 import (
+	"container/heap"
+
 	"k8s.io/apimachinery/pkg/apis/meta/v1/unstructured"
+	"k8s.io/client-go/tools/cache"
 )
 
 // Heap is the interface for a GC heap (implements heap.Interface)
@@ -11,6 +14,8 @@ type Heap interface {
 	Swap(i, j int)
 	Push(x any)
 	Pop() any
+	// Remove removes the workflow with the given namespace/name, if it is in the heap
+	Remove(key string)
 }
 
 type gcHeap struct {
@@ -47,3 +52,12 @@ func (h *gcHeap) Pop() any {
 	delete(h.dedup, x.GetName())
 	return x
 }
+
+func (h *gcHeap) Remove(key string) {
+	for i, un := range h.heap {
+		if cache.MetaObjectToName(un).String() == key {
+			heap.Remove(h, i)
+			return
+		}
+	}
+}
```

#### Recent Merged Pull Requests:
- **PR #18317** (2026-12-30): fix(controller): stop counting deleted workflows towards retentionPolicy (@imharjot)
- **PR #18280** (closed): fix(ui): sync cron workflow list filters to URL query params (@surajjoshie)
- **PR #18273** (closed): chore(deps): update dependency minimatch to v11.0.31 (main) - autoclosed (@renovate[bot])
- **PR #18267** (2026-12-26): docs: remove archived Kaniko from Docker-in-Docker alternatives (@garrett-serviss)
- **PR #18262** (closed): chore(deps): update dependency webpack to v5.114.3 (main) (@renovate[bot])
- **PR #18260** (2026-12-24): chore(deps): update codecov/codecov-action action to v7.2.0 (main) (@renovate[bot])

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

## X. sync): release leaked semaphore slots and fix lock queue races

**RULE**:
When implementing operations in `pkg/apis/workflow/v1alpha1/workflow_types.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in argoproj/argo-workflows. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `46dd13da`: sync): release leaked semaphore slots and fix lock queue races. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/apis/workflow/v1alpha1/workflow_types.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
			for _, key := range w.Spec.Synchronization.getSemaphoreConfigMapKeys(namespace) {
			for _, key := range w.Status.StoredWorkflowSpec.Synchronization.getSemaphoreConfigMapKeys(namespace) {
			for _, key := range tmpl.Synchronization.getSemaphoreConfigMapKeys(namespace) {
func (s *Synchronization) getSemaphoreConfigMapKeys(defaultNamespace string) []string {
	keys := make([]string, 0)
			namespace := semaphore.Namespace
			if namespace == "" {
				namespace = defaultNamespace
			}
			keys = append(keys, fmt.Sprintf("%s/%s", namespace, semaphore.ConfigMapKeyRef.Name))
	return keys
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
			for _, configMapRef := range w.Spec.Synchronization.getSemaphoreConfigMapRefs() {
				key := fmt.Sprintf("%s/%s", namespace, configMapRef.Name)
			for _, configMapRef := range w.Status.StoredWorkflowSpec.Synchronization.getSemaphoreConfigMapRefs() {
				key := fmt.Sprintf("%s/%s", namespace, configMapRef.Name)
			for _, configMapRef := range tmpl.Synchronization.getSemaphoreConfigMapRefs() {
				key := fmt.Sprintf("%s/%s", namespace, configMapRef.Name)
func (s *Synchronization) getSemaphoreConfigMapRefs() []*apiv1.ConfigMapKeySelector {
	selectors := make([]*apiv1.ConfigMapKeySelector, 0)
			selectors = append(selectors, semaphore.ConfigMapKeyRef)
	return selectors
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `46dd13da` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
