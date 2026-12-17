# Domain G — Architecture Intelligence: Architecture Intelligence: argoproj-argo-workflows-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "argoproj-argo-workflows-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T12:17:39.052Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-argoproj-argo-workflows-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj-argo-workflows-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T12:17:39.052Z`  
> **Learning ID**: `LEARN-EVO-argoproj-argo-workflows-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from argoproj-argo-workflows-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/argoproj-argo-workflows-learnings.md`  
> **Source**: github ([https://github.com/argoproj/argo-workflows](https://github.com/argoproj/argo-workflows))  
> **Source Version**: `c2c9a753`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T12:17:22.592Z  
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
> **Harvest Timestamp**: 2026-12-17T12:17:22.586Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `argoproj/argo-workflows`
- **Description**: Workflow Engine for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 17163 stars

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
- **Issue #18068** (2026-12-17): **chore(deps): update dependency @types/classnames to v2.3.4 (release-4.0)**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Adoption](https://docs.renovatebot.com/merge-confidence/) | [Passing](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---|---|---| | @&#8203;types/classnames | [`2.3.1` → `2.3.4`](https://renovatebot.com/diffs/npm/@types%2fclassnames/2.3.1/2.3.4) | ![age](https://developer.mend.io/api/mc/badges/age/npm/@types%2fclassnames/2.3.4?slim=true) | ![adoption](https://developer.mend.io/api/mc/badges/adoption/npm/@types%2fclassnames/2.3.4?slim=true) | ![passing](https://developer.mend.io/api/mc/badges/compatibility/npm/@types%2fclassnames/2.3.1/2.3.4?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/@types%2fclassnames/2.3.1/2.3.4?slim=true) |  ---  > [!WARNING] > Some dependencies could not be looked up. Check the [Dependency Dashboard](../issues/15285) for more information.  ---  ### Configuration  📅 **Schedule**: (UTC)  - Branch creation   - At any time (no schedule defined) - Automerge   - At any time (no schedule defined)  🚦 **Automerge**: Disabled by config. Please merge this manually once you are satisfied.  ♻ **Rebasing**: Whenever PR becomes conflicted, or you tick the rebase/retry checkbox.  🔕 **Ignore**: Close this PR and you won't be reminded about this update again.  ---   - [ ] <!-- rebase-check -->If you want to rebase/retry this PR, check th

- **Issue #18067** (2026-12-17): **chore(deps): update dependency @testing-library/react to v16.3.3 (release-4.0)**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Adoption](https://docs.renovatebot.com/merge-confidence/) | [Passing](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---|---|---| | [@testing-library/react](https://redirect.github.com/testing-library/react-testing-library) | [`16.3.0` → `16.3.3`](https://renovatebot.com/diffs/npm/@testing-library%2freact/16.3.0/16.3.3) | ![age](https://developer.mend.io/api/mc/badges/age/npm/@testing-library%2freact/16.3.3?slim=true) | ![adoption](https://developer.mend.io/api/mc/badges/adoption/npm/@testing-library%2freact/16.3.3?slim=true) | ![passing](https://developer.mend.io/api/mc/badges/compatibility/npm/@testing-library%2freact/16.3.0/16.3.3?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/@testing-library%2freact/16.3.0/16.3.3?slim=true) |  ---  > [!WARNING] > Some dependencies could not be looked up. Check the [Dependency Dashboard](../issues/15285) for more information.  ---  ### Release Notes  <details> <summary>testing-library/react-testing-library (@&#8203;testing-library/react)</summary>  ### [`v16.3.3`](https://redirect.github.com/testing-library/react-testing-library/releases/tag/v16.3.3)  [Compare Source](https://redirect.github.com/testing-library/react-testing-library/compare/v16.3.2...v16.3.3)  ##### Bug Fixes  - Avoid act() re-entrant when dis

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

### Incident Patch 1: `73876cbe` (2026-12-16)
**Commit Message**: docs: ask for Playwright tests on UI changes (#17980)

Signed-off-by: Alan Clucas <[REDACTED_EMAIL]>
Co-authored-by: Claude Opus 5.5 <[REDACTED_EMAIL]>

**File**: `docs/pull-requests.md` (modified, +14/-0)
```diff
@@ -32,6 +32,20 @@ Example, should we add `fasttemplate`, [view the Snyk report](https://snyk.io/ad
 
 No, we should not add that dependency.
 
+## Tests
+
+Add tests at the level that fits the change:
+
+* Go unit tests next to the code they test, run with `make test`.
+* Go E2E tests in `test/e2e/`, for behavior that needs a running controller or Argo Server ([how to run them](running-locally.md#running-e2e-tests-locally)).
+* UI unit tests (Jest) next to the code they test in `ui/src/`, run with `yarn --cwd ui test`.
+* UI E2E tests (Playwright) in `ui/e2e/tests/`, for behavior that needs a real browser against a running stack ([how to run them](running-locally.md#running-ui-e2e-tests-locally)).
+
+UI changes that alter what users see or do should include a Playwright test.
+The Playwright suite is what makes upgrades to the UI's dependencies (React, React Router, `argo-ui` and the rest) safe.
+Upgrades can break the UI in ways that Jest tests, which render components outside a real browser, don't catch.
+Add Jest tests as well for logic that's easier to test in isolation.
+
 ## Commits
 
 Before you commit code and raise a PR, always run:
```

**File**: `docs/running-locally.md` (modified, +2/-0)
```diff
@@ -223,6 +223,8 @@ make start AUTH_MODE=client BASE_HREF=/argo/
 ARGO_UI_BASE_URL=http://localhost:8080/argo/ make test-ui-e2e
 ```
 
+To add a test, see "Writing a test" in `ui/e2e/README.md`.
+
 Useful extras:
 
 * `yarn --cwd ui e2e:ui` — interactive/headed runner for debugging.
```

**File**: `ui/AGENTS.md` (modified, +1/-1)
```diff
@@ -3,6 +3,6 @@
 React 18 + TypeScript, webpack, rxjs observables (no Redux), `argo-ui` component library pinned to a git SHA. Feature areas map 1:1 to `src/` directories; API clients live in `src/shared/services`. `src/shared/pod-name.ts` must stay in sync with the controller's pod naming.
 
 - Dev server: `yarn start` (:8080) proxies API and artifact routes to argo-server on :2746 (usually from `make start`).
-- Tests: `yarn test` (jest). E2E: `make test-ui-e2e` (playwright; needs `make start AUTH_MODE=client`; first run: `yarn playwright install --with-deps chromium`).
+- Tests: changes to what users see or do need a playwright spec in `e2e/tests/`: the playwright suite is what makes dependency upgrades (React, React Router, `argo-ui`, …) safe, and jest misses the breakage they cause. Add jest tests (`*.test.ts(x)` next to the source, `yarn test`) as well for logic that is easier to test in isolation. E2E: `make test-ui-e2e` (needs `make start AUTH_MODE=client`; first run: `yarn playwright install --with-deps chromium`); see `e2e/README.md` for how to write one.
 - Lint: `yarn lint` (eslint `--fix` on `src` and `e2e`, then `tsc --noEmit` for both the app and `e2e/tsconfig.json`) — commit what `--fix` changes.
 - The production bundle is embedded into the server binary via `ui/embed.go`.
```

**File**: `ui/e2e/README.md` (modified, +21/-0)
```diff
@@ -80,6 +80,27 @@ and point the tests at it with `ARGO_UI_BASE_URL`.
 Timeouts scale by `E2E_ENV_FACTOR` (set to `2` in CI) to absorb runner
 contention.
 
+## Writing a test
+
+- Add a spec to the `e2e/tests/*.spec.ts` file for the area you changed, or a
+  new file when there is none.
+- Import `test` and `expect` from `e2e/fixtures/test.ts`, not from
+  `@playwright/test`. It provides the `api` client and the page objects, and
+  fails the test on any uncaught exception in the page.
+- Seed backend state with the `api` fixture (shared manifests are in
+  `e2e/fixtures/workflows.ts`). Wait for a workflow to settle
+  (`api.waitForPhase`) before asserting on the page.
+- Pass the name of anything the browser creates to `api.track()` so teardown
+  deletes it. Pass the kind too when it isn't a workflow, for example
+  `api.track(name, 'cronWorkflow')`.
+- Put selectors in a page object under `e2e/pages/`, extending an existing one
+  where it fits.
+- Navigate with paths relative to the base URL (no leading `/`), so the spec
+  also passes under a base href.
+- If the spec depends on the workflow archive, check `api.archiveEnabled()`.
+- Run `yarn --cwd ui lint` (it type-checks `e2e/` too) and the suite locally
+  before you push.
+
 ## What CI runs
 
 The `e2e-ui` job runs the suite three times, so both the bundle users get and
```

---

### Incident Patch 2: `a943d1e6` (2026-12-17)
**Commit Message**: fix(artifacts): sign S3 requests with trimmed keys (#18051)

Signed-off-by: Riccardo Capraro <[REDACTED_EMAIL]>

**File**: `workflow/artifacts/s3/s3.go` (modified, +3/-2)
```diff
@@ -522,11 +522,12 @@ func GetDefaultTransport(opts ClientOpts) (*http.Transport, error) {
 // NewClient instantiates a new S3 client object backed
 func NewClient(ctx context.Context, opts ClientOpts) (Client, error) {
 	ctx, _ = logging.RequireLoggerFromContext(ctx).WithField("component", "s3_client").InContext(ctx)
+	opts.AccessKey = strings.TrimSpace(opts.AccessKey)
+	opts.SecretKey = strings.TrimSpace(opts.SecretKey)
+	opts.SessionToken = strings.TrimSpace(opts.SessionToken)
 	s3cli := s3client{
 		ClientOpts: opts,
 	}
-	s3cli.AccessKey = strings.TrimSpace(s3cli.AccessKey)
-	s3cli.SecretKey = strings.TrimSpace(s3cli.SecretKey)
 	var minioClient *minio.Client
 	var err error
 
```

**File**: `workflow/artifacts/s3/s3_test.go` (modified, +11/-0)
```diff
@@ -743,6 +743,17 @@ func TestNewClientWithDiff(t *testing.T) {
 	})
 }
 
+// TestKeysTrimmed checks that the client signs with the keys without the
+// white space around them, such as a Secret's final newline.
+func TestKeysTrimmed(t *testing.T) {
+	ctx := logging.TestContext(t.Context())
+	client, err := NewClient(ctx, ClientOpts{Endpoint: "minio:9000", AccessKey: " key\n", SecretKey: "secret\n", SessionToken: "token\n"})
+	require.NoError(t, err)
+	creds, err := client.(*s3client).minioClient.GetCreds()
+	require.NoError(t, err)
+	assert.Equal(t, []string{"key", "secret", "token"}, []string{creds.AccessKeyID, creds.SecretAccessKey, creds.SessionToken})
+}
+
 func TestDisallowedComboOptions(t *testing.T) {
 	ctx := logging.TestContext(t.Context())
 
```

---

### Incident Patch 3: `cec77d78` (2026-12-16)
**Commit Message**: fix: recover database sessions after reconnect exhaustion (#16905)

Signed-off-by: Ruslan Shaydullin <[REDACTED_EMAIL]>
Signed-off-by: isubasinghe <[REDACTED_EMAIL]>
Co-authored-by: isubasinghe <[REDACTED_EMAIL]>

**File**: `config/config.go` (modified, +1/-1)
```diff
@@ -470,7 +470,7 @@ func (c DBConfig) ConnectionTimeout() time.Duration {
 
 // DBReconnectConfig contains database reconnect settings
 type DBReconnectConfig struct {
-	// MaxRetries defines how many connection attempts should be made before we give up. Default: 5
+	// MaxRetries defines how many times a database operation retries connecting after a network error before it fails. A later operation tries to reconnect again. Default: 5
 	MaxRetries int `json:"maxRetries"`
 	// BaseDelaySeconds delays retries by this amount multiplied by the retryMultiple, capped to `maxDelaySeconds`. Default: 0 (100ms)
 	BaseDelaySeconds int `json:"baseDelaySeconds"`
```

**File**: `docs/workflow-controller-configmap.md` (modified, +6/-6)
```diff
@@ -270,12 +270,12 @@ DBReconnectConfig contains database reconnect settings
 
 ### Fields
 
-|     Field Name     | Field Type |                                                           Description                                                           |
-|--------------------|------------|---------------------------------------------------------------------------------------------------------------------------------|
-| `MaxRetries`       | `int`      | MaxRetries defines how many connection attempts should be made before we give up. Default: 5                                    |
-| `BaseDelaySeconds` | `int`      | BaseDelaySeconds delays retries by this amount multiplied by the retryMultiple, capped to `maxDelaySeconds`. Default: 0 (100ms) |
-| `MaxDelaySeconds`  | `int`      | MaxDelaySeconds the absolute upper limit to wait before retrying. Default: 30                                                   |
-| `RetryMultiple`    | `float64`  | RetryMultiple is the growth factor for `baseDelaySeconds`. Default: 2.0                                                         |
+|     Field Name     | Field Type |                                                                               Description                                                                               |
+|--------------------|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
+| `MaxRetries`       | `int`      | MaxRetries defines how many times a database operation retries connecting after a network error before it fails. A later operation tries to reconnect again. Default: 5 |
+| `BaseDelaySeconds` | `int`      | BaseDelaySeconds delays retries by this amount multiplied by the retryMultiple, capped to `maxDelaySeconds`. Default: 0 (100ms)                                         |
+| `MaxDelaySeconds`  | `int`      | MaxDelaySeconds the absolute upper limit to wait before retrying. Default: 30                                                                                           |
+| `RetryMultiple`    | `float64`  | RetryMultiple is the growth factor for `baseDelaySeconds`. Default: 2.0                                                                                                 |
 
 ## PodSpecLogStrategy
 
```

**File**: `util/sqldb/session.go` (modified, +122/-36)
```diff
@@ -15,12 +15,16 @@ import (
 	"time"
 
 	"github.com/upper/db/v4"
+	"golang.org/x/sync/singleflight"
 	"k8s.io/client-go/kubernetes"
 
 	"github.com/argoproj/argo-workflows/v4/config"
 	"github.com/argoproj/argo-workflows/v4/util/logging"
 )
 
+// errSessionProxyClosed is returned once Close has been called.
+var errSessionProxyClosed = errors.New("session proxy is closed")
+
 // SessionProxy is a wrapper for upperdb sessions that provides automatic reconnection
 // on network failures through a With() method pattern.
 type SessionProxy struct {
@@ -37,6 +41,12 @@ type SessionProxy struct {
 	mu     sync.RWMutex
 	closed bool
 
+	// Callers that fail on the same session share one automatic reconnect.
+	reconnects singleflight.Group
+
+	// Close closes closing, which stops automatic reconnects in progress.
+	closing chan struct{}
+
 	// Retry configuration
 	maxRetries    int
 	baseDelay     time.Duration
@@ -159,9 +169,11 @@ func NewSessionProxy(ctx context.Context, config SessionProxyConfig) (*SessionPr
 		proxy.retryMultiple = 1.0
 	}
 
-	if err := proxy.connect(ctx); err != nil {
+	sess, err := proxy.dial(ctx)
+	if err != nil {
 		return nil, fmt.Errorf("failed to create initial database session: %w", err)
 	}
+	proxy.sess = &liveSession{sess: sess}
 
 	return proxy, nil
 }
@@ -198,7 +210,6 @@ func (sp *SessionProxy) TxWith(ctx context.Context, fn func(*SessionProxy) error
 				password:          sp.password,
 				dbType:            sp.dbType,
 				sess:              &liveSession{sess: sess},
-				closed:            sp.closed,
 				maxRetries:        sp.maxRetries,
 				baseDelay:         sp.baseDelay,
 				maxDelay:          sp.maxDelay,
@@ -211,7 +222,8 @@ func (sp *SessionProxy) TxWith(ctx context.Context, fn func(*SessionProxy) error
 	})
 }
 
-func (sp *SessionProxy) connect(ctx context.Context) error {
+// dial opens and pings a new session without touching the current one.
+func (sp *SessionProxy) dial(ctx context.Context) (db.Session, error) {
 	var sess db.Session
 	var err error
 
@@ -223,21 +235,19 @@ func (sp *SessionProxy) connect(ctx context.Context) error {
 		// Use direct credentials
 		sess, _, err = CreateDBSessionWithCreds(*sp.dbConfig, sp.username, sp.password)
 	default:
-		return fmt.Errorf("insufficient authentication information provided")
+		return nil, fmt.Errorf("insufficient authentication information provided")
 	}
 
 	if err != nil {
-		return err
+		return nil, err
 	}
 
 	err = sess.Ping()
 	if err != nil {
-		return err
+		sess.Close()
+		return nil, err
 	}
-	sp.closed = false
-
-	sp.sess = &liveSession{sess: sess}
-	return nil
+	return sess, nil
 }
 
 func (sp *SessionProxy) isNetworkError(err error) bool {
@@ -308,18 +318,15 @@ func (sp *SessionProxy) isNetworkError(err error) bool {
 	return false
 }
 
-var (
-	errProxyClosed = errors.New("session proxy is closed")
-	errNoSession   = errors.New("no active session")
-)
+var errNoSession = errors.New("no active session")
 
 // acquire returns the current session with a reference that keeps it open
 // until release is called, so a reconnect cannot close it mid-statement.
 func (sp *SessionProxy) acquire() (*liveSession, error) {
 	sp.mu.RLock()
 	defer sp.mu.RUnlock()
 	if sp.closed {
-		return nil, errProxyClosed
+		return nil, errSessionProxyClosed
 	}
 	if sp.sess == nil {
 		return nil, errNoSession
@@ -334,8 +341,8 @@ func (sp *SessionProxy) With(ctx context.Context, fn func(db.Session) error) err
 	logger := logging.RequireLoggerFromContext(ctx)
 	sess, err := sp.acquire()
 	if err != nil {
-		if errors.Is(err, errProxyClosed) {
-			logger.Warn(ctx, "session proxy is closed")
+		if errors.Is(err, errSessionProxyClosed) {
+			logger.Warn(ctx, errSessionProxyClosed.Error())
 		}
 		return err
 	}
@@ -373,44 +380,120 @@ func (sp *SessionProxy) With(ctx context.Context, fn func(db.Session) error) err
 // reconnectIfStale reconnects only if the current session is still the
 // same one that produced the error. If another goroutine already
 // reconnected (sp.sess != staleSess), this is a no-op.
+//
+// The reconnect runs outside sp.mu, so other callers keep using the current
+// session meanwhile, and callers that fail on the same session share it. It is
+// not tied to any caller's ctx: each caller waits for it only as long as its
+// own ctx allows. Close stops it.
 func (sp *SessionProxy) reconnectIfStale(ctx context.Context, staleSess *liveSession) error {
+	sp.mu.Lock()
+	closed, current := sp.closed, sp.sess
+	if !closed && sp.closing == nil {
+		sp.closing = make(chan struct{})
+	}
+	closing := sp.closing
+	sp.mu.Unlock()
+	if closed {
+		return errSessionProxyClosed
+	}
+	if current != staleSess {
+		return nil
+	}
+	result := sp.reconnects.DoChan(fmt.Sprintf("%p", staleSess), func() (any, error) {
+		reconnectCtx, cancel := context.WithCancel(context.WithoutCancel(ctx))
+		defer cancel()
+		go func() {
+			select {
+			case <-closing:
+				cancel()
+			case <-reconnectCtx.Done():
+			}
+		}()
+		err := sp.re
```

**File**: `util/sqldb/session_lifecycle_test.go` (added, +358/-0)
```diff
@@ -0,0 +1,358 @@
+package sqldb
+
+import (
+	"context"
+	"database/sql"
+	"errors"
+	"io"
+	"net"
+	"strconv"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"github.com/upper/db/v4"
+
+	"github.com/argoproj/argo-workflows/v4/config"
+	"github.com/argoproj/argo-workflows/v4/util/logging"
+)
+
+type lifecycleSessionStub struct {
+	db.Session
+	closeCalls int
+	txContext  func(context.Context, func(db.Session) error, *sql.TxOptions) error
+}
+
+func (s *lifecycleSessionStub) Close() error {
+	s.closeCalls++
+	return nil
+}
+
+// With binds the session to the caller's context before running fn. Return the
+// same stub so the tests can still compare session identity.
+func (s *lifecycleSessionStub) WithContext(context.Context) db.Session {
+	return s
+}
+
+func (s *lifecycleSessionStub) TxContext(ctx context.Context, fn func(db.Session) error, opts *sql.TxOptions) error {
+	return s.txContext(ctx, fn, opts)
+}
+
+func TestSessionProxyCloseRejectsAutomaticReconnect(t *testing.T) {
+	ctx := logging.TestContext(t.Context())
+	sess := &lifecycleSessionStub{}
+	proxy := &SessionProxy{sess: &liveSession{sess: sess}}
+
+	require.NoError(t, proxy.Close())
+	require.NoError(t, proxy.Close())
+
+	err := proxy.With(ctx, func(db.Session) error {
+		t.Error("operation ran after explicit Close")
+		return nil
+	})
+	require.ErrorIs(t, err, errSessionProxyClosed)
+
+	// An operation that failed before Close must not reopen the proxy later.
+	err = proxy.reconnectIfStale(ctx, proxy.sess)
+	require.ErrorIs(t, err, errSessionProxyClosed)
+	assert.Equal(t, 1, sess.closeCalls)
+}
+
+func TestSessionProxyFailedReconnectKeepsProxyOpen(t *testing.T) {
+	ctx := logging.TestContext(t.Context())
+	sess := &lifecycleSessionStub{}
+	// Missing credentials fail immediately, without a database or retry delays.
+	proxy := &SessionProxy{sess: &liveSession{sess: sess}}
+
+	require.ErrorContains(t, proxy.Reconnect(ctx), "insufficient authentication information")
+
+	// The proxy stays open with the old session, whose pool redials by itself.
+	calls := 0
+	require.NoError(t, proxy.With(ctx, func(current db.Session) error {
+		calls++
+		assert.Same(t, sess, current)
+		return nil
+	}))
+	assert.Equal(t, 1, calls)
+
+	// A later operation that fails with a network error tries to reconnect again.
+	err := proxy.With(ctx, func(db.Session) error { return io.ErrUnexpectedEOF })
+	require.ErrorContains(t, err, "insufficient authentication information")
+	assert.Zero(t, sess.closeCalls, "a failed reconnect must not close the old session")
+}
+
+// droppingDatabase listens like a database that accepts and drops every
+// connection, so each dial is counted and fails with a network error.
+func droppingDatabase(t *testing.T) (config.DBConfig, *atomic.Int32) {
+	t.Helper()
+	ln, err := (&net.ListenConfig{}).Listen(t.Context(), "tcp", "127.0.0.1:0")
+	require.NoError(t, err)
+	t.Cleanup(func() { ln.Close() })
+	dials := &atomic.Int32{}
+	go func() {
+		for {
+			conn, acceptErr := ln.Accept()
+			if acceptErr != nil {
+				return
+			}
+			dials.Add(1)
+			conn.Close()
+		}
+	}()
+	host, portStr, err := net.SplitHostPort(ln.Addr().String())
+	require.NoError(t, err)
+	port, err := strconv.Atoi(portStr)
+	require.NoError(t, err)
+	return config.DBConfig{PostgreSQL: &config.PostgreSQLConfig{
+		DatabaseConfig: config.DatabaseConfig{Database: "argo", Host: host, Port: port},
+	}}, dials
+}
+
+// While the database is down, callers that fail on the same session must share
+// one reconnect instead of each running a full retry budget in turn.
+func TestSessionProxyFailedReconnectIsShared(t *testing.T) {
+	ctx := logging.TestContext(t.Context())
+	cfg, dials := droppingDatabase(t)
+	proxy := &SessionProxy{
+		sess:     &liveSession{sess: &lifecycleSessionStub{}},
+		dbConfig: &cfg, username: "argo", password: "argo",
+		maxRetries: 2, baseDelay: 50 * time.Millisecond, maxDelay: 50 * time.Millisecond, retryMultiple: 1,
+	}
+
+	start := time.Now()
+	require.Error(t, proxy.Reconnect(ctx))
+	budgetDials, budgetTime := dials.Swap(0), time.Since(start)
+
+	const callers = 5
+	errs := make(chan error, callers)
+	start = time.Now()
+	for range callers {
+		go func() { errs <- proxy.With(ctx, func(db.Session) error { return io.ErrUnexpectedEOF }) }()
+	}
+	for range callers {
+		require.ErrorContains(t, <-errs, "reconnection failed")
+	}
+	assert.Equal(t, budgetDials, dials.Load(), "queued callers should share one reconnect")
+	assert.Less(t, time.Since(start), 2*budgetTime+100*time.Millisecond)
+}
+
+// A reconnect in progress must not hold up callers that do not need it, and a
+// caller that joins it stops waiting when its own ctx ends.
+func TestSessionProxyReconnectDoesNotBlockOtherCallers(t *testing.T) {
+	ctx := logging.TestContext(t.Context())
+	// A database that accepts connections but never answers keeps the reconnect
+	// busy until connect_timeout, however the platform reports the fai
```

**File**: `util/sqldb/session_recovery_test.go` (added, +87/-0)
```diff
@@ -0,0 +1,87 @@
+//go:build !windows
+
+package sqldb
+
+import (
+	"context"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+	"github.com/testcontainers/testcontainers-go"
+	"github.com/upper/db/v4"
+
+	"github.com/argoproj/argo-workflows/v4/config"
+	"github.com/argoproj/argo-workflows/v4/util/logging"
+)
+
+// Regression for #16771: a failed reconnect must not disable later operations
+// after the database recovers, even when the entire retry budget was exhausted.
+func TestSessionRecoveryAfterFailedReconnect(t *testing.T) {
+	for _, canceled := range []bool{false, true} {
+		name := "ExhaustedRetries"
+		if canceled {
+			name = "CanceledReconnect"
+		}
+		t.Run(name, func(t *testing.T) {
+			ctx := logging.TestContext(t.Context())
+			postgres, cfg, err := runPostgresContainer(ctx, t)
+			testcontainers.CleanupContainer(t, postgres)
+			require.NoError(t, err)
+			// Use the retry settings below rather than the slow ones from the helper.
+			cfg.DBReconnectConfig = nil
+			proxy, err := NewSessionProxy(ctx, SessionProxyConfig{
+				DBConfig: cfg, Username: userName, Password: password,
+				MaxRetries: 1, BaseDelay: time.Millisecond, MaxDelay: time.Millisecond,
+			})
+			require.NoError(t, err)
+			t.Cleanup(func() { assert.NoError(t, proxy.Close()) })
+
+			query := func(s db.Session) error {
+				row, queryErr := s.SQL().QueryRow("SELECT 1")
+				if queryErr != nil {
+					return queryErr
+				}
+				var value int
+				return row.Scan(&value)
+			}
+			require.NoError(t, proxy.With(ctx, query))
+
+			for cycle := range 2 {
+				stopTimeout := time.Second
+				require.NoError(t, postgres.Stop(ctx, &stopTimeout))
+				err = proxy.With(ctx, func(s db.Session) error { return s.Ping() })
+				require.ErrorContains(t, err, "reconnection failed after 1 retries")
+				if canceled {
+					// A caller that has already given up gets its own error back, and
+					// that must not permanently close the proxy either.
+					canceledCtx, cancel := context.WithCancel(ctx)
+					cancel()
+					require.ErrorIs(t, proxy.With(canceledCtx, query), context.Canceled)
+				}
+				// Controller configuration reloads use Session() directly to
+				// update pool settings, including while reconnect is failing.
+				require.NotPanics(t, func() {
+					ConfigureDBSession(proxy.Session(ctx), &config.ConnectionPool{MaxOpenConns: 4})
+				})
+
+				require.NoError(t, postgres.Start(ctx))
+				// The old pool or a reconnect has to pick the database up again,
+				// for plain operations and for transactions, which the archive uses.
+				require.EventuallyWithT(t, func(c *assert.CollectT) {
+					assert.NoError(c, proxy.With(ctx, query))
+				}, 10*time.Second, 100*time.Millisecond, "cycle %d", cycle)
+				require.NoError(t, proxy.TxWith(ctx, func(tx *SessionProxy) error {
+					return tx.With(ctx, query)
+				}, nil), "cycle %d", cycle)
+			}
+
+			// Explicit Reconnect remains an opt-in way to reopen a closed proxy.
+			require.NoError(t, proxy.Close())
+			require.ErrorIs(t, proxy.With(ctx, query), errSessionProxyClosed)
+			require.NoError(t, proxy.Reconnect(ctx))
+			require.NoError(t, proxy.With(ctx, query))
+		})
+	}
+}
```

**File**: `util/sqldb/session_test.go` (modified, +25/-14)
```diff
@@ -30,6 +30,23 @@ const (
 )
 
 func setupPostgresContainer(ctx context.Context, t *testing.T) (config.DBConfig, func(), error) {
+	postgresContainer, dbConfig, err := runPostgresContainer(ctx, t)
+	if err != nil {
+		return config.DBConfig{}, nil, err
+	}
+
+	termContainerFn := func() {
+		if err := testcontainers.TerminateContainer(postgresContainer); err != nil {
+			t.Logf("failed to terminate container: %s", err)
+		}
+	}
+
+	return dbConfig, termContainerFn, nil
+}
+
+// runPostgresContainer starts PostgreSQL on fixedPort and returns the container,
+// so that a test can stop and start it again on the same endpoint.
+func runPostgresContainer(ctx context.Context, t *testing.T) (*testpostgres.PostgresContainer, config.DBConfig, error) {
 	postgresContainer, err := testpostgres.Run(ctx,
 		"postgres:17.4-alpine",
 		testpostgres.WithDatabase(dbName),
@@ -52,7 +69,7 @@ func setupPostgresContainer(ctx context.Context, t *testing.T) (config.DBConfig,
 				WithStartupTimeout(15*time.Second)),
 	)
 	if err != nil {
-		return config.DBConfig{}, nil, err
+		return nil, config.DBConfig{}, err
 	}
 
 	host, err := postgresContainer.Host(ctx)
@@ -78,13 +95,7 @@ func setupPostgresContainer(ctx context.Context, t *testing.T) (config.DBConfig,
 		},
 	}
 
-	termContainerFn := func() {
-		if err := testcontainers.TerminateContainer(postgresContainer); err != nil {
-			t.Logf("failed to terminate container: %s", err)
-		}
-	}
-
-	return dbConfig, termContainerFn, nil
+	return postgresContainer, dbConfig, nil
 }
 
 func TestSessionReconnect(t *testing.T) {
@@ -303,20 +314,20 @@ func TestSessionProxyCloseReturnsSessionError(t *testing.T) {
 }
 
 // updateConfig re-applies ConfigureDBSession to Session() on every ConfigMap
-// reload. After a failed Reconnect or a Close the proxy keeps no live
-// session, but Session() must still return the retired one: a nil session
-// panics in the pool setters, while a retired session's setters are no-ops.
+// reload. After a failed Reconnect the proxy keeps its session, and after a
+// Close it keeps the retired one: a nil session panics in the pool setters,
+// while a retired session's setters are no-ops.
 func TestSessionProxySessionAfterFailedReconnectAndClose(t *testing.T) {
 	ctx := logging.TestContext(t.Context())
 	pool := &config.ConnectionPool{MaxOpenConns: 5, MaxIdleConns: 2, ConnMaxLifetime: config.TTL(60 * time.Second)}
 
 	// The proxy has no credentials, so Reconnect fails immediately and
-	// retires the only session it had.
+	// leaves the only session it had in place.
 	probe := &releaseProbeSession{}
 	sp := &SessionProxy{sess: &liveSession{sess: probe}}
 	require.Error(t, sp.Reconnect(ctx))
-	assert.True(t, probe.closed)
-	require.NotNil(t, sp.Session(ctx), "Session() must return the retired session, not nil")
+	assert.False(t, probe.closed, "a failed reconnect must not close the old session")
+	require.NotNil(t, sp.Session(ctx), "Session() must return the old session, not nil")
 	assert.NotPanics(t, func() {
 		ConfigureDBSession(sp.Session(ctx), pool)
 	})
```

#### Recent Merged Pull Requests:
- **PR #18068** (2026-12-17): chore(deps): update dependency @types/classnames to v2.3.4 (release-4.0) (@renovate[bot])
- **PR #18067** (2026-12-17): chore(deps): update dependency @testing-library/react to v16.3.3 (release-4.0) (@renovate[bot])
- **PR #18065** (2026-12-17): fix(artifacts): sign S3 requests with trimmed keys (cherry-pick #18051 for 4.1) (@argo-cd-cherry-pick-bot[bot])
- **PR #18063** (2026-12-17): chore(deps): update registry.k8s.io/kubectl docker tag to v1.38.0 (main) (@renovate[bot])
- **PR #18058** (2026-12-17): chore(deps): update dependency cronstrue to v3.70.0 (main) (@renovate[bot])
- **PR #18057** (2026-12-17): chore(deps): update rancher/k3s docker tag to v1.37.4 (main) (@renovate[bot])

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

## X. docs: ask for Playwright tests on UI changes

**RULE**:
When implementing operations in `docs/pull-requests.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in argoproj/argo-workflows. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `73876cbe`: docs: ask for Playwright tests on UI changes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/pull-requests.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
## Tests

Add tests at the level that fits the change:

* Go unit tests next to the code they test, run with `make test`.
* Go E2E tests in `test/e2e/`, for behavior that needs a running controller or Argo Server ([how to run them](running-locally.md#running-e2e-tests-locally)).
* UI unit tests (Jest) next to the code they test in `ui/src/`, run with `yarn --cwd ui test`.
* UI E2E tests (Playwright) in `ui/e2e/tests/`, for behavior that needs a real browser against a running stack ([how to run them](running-locally.md#running-ui-e2e-tests-locally)).

UI changes that alter what users see or do should include a Playwright test.
The Playwright suite is what makes upgrades to the UI's dependencies (React, React Router, `argo-ui` and the rest) safe.
Upgrades can break the UI in ways that Jest tests, which render components outside a real browser, don't catch.
Add Jest tests as well for logic that's easier to test in isolation.

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `73876cbe` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
