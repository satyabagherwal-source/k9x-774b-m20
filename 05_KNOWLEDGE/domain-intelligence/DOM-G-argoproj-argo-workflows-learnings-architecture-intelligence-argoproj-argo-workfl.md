# Domain G — Architecture Intelligence: Architecture Intelligence: argoproj-argo-workflows-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "argoproj-argo-workflows-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T14:46:44.832Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-argoproj-argo-workflows-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [argoproj-argo-workflows-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T14:46:44.832Z`  
> **Learning ID**: `LEARN-EVO-argoproj-argo-workflows-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), M (Feedback & Evolution Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from argoproj-argo-workflows-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/argoproj-argo-workflows-learnings.md`  
> **Source**: github ([https://github.com/argoproj/argo-workflows](https://github.com/argoproj/argo-workflows))  
> **Source Version**: `bbf80a4d`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T14:46:26.590Z  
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
> **Harvest Timestamp**: 2026-12-09T14:46:26.583Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `argoproj/argo-workflows`
- **Description**: Workflow Engine for Kubernetes
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 17150 stars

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
- **Issue #17907** (2026-12-09): **chore(deps): update dependency webpack-cli to v7 (main)**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Adoption](https://docs.renovatebot.com/merge-confidence/) | [Passing](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---|---|---| | [webpack-cli](https://redirect.github.com/webpack/webpack-cli/tree/main/packages/webpack-cli) ([source](https://redirect.github.com/webpack/webpack-cli)) | [`^5.1.4` → `^7.0.0`](https://renovatebot.com/diffs/npm/webpack-cli/5.1.4/7.3.3) | ![age](https://developer.mend.io/api/mc/badges/age/npm/webpack-cli/7.3.3?slim=true) | ![adoption](https://developer.mend.io/api/mc/badges/adoption/npm/webpack-cli/7.3.3?slim=true) | ![passing](https://developer.mend.io/api/mc/badges/compatibility/npm/webpack-cli/5.1.4/7.3.3?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/webpack-cli/5.1.4/7.3.3?slim=true) |  ---  ### Release Notes  <details> <summary>webpack/webpack-cli (webpack-cli)</summary>  ### [`v7.3.3`](https://redirect.github.com/webpack/webpack-cli/blob/HEAD/CHANGELOG.md#733)  [Compare Source](https://redirect.github.com/webpack/webpack-cli/compare/webpack-cli@7.3.2...webpack-cli@7.3.3)  ##### Patch Changes  - fix: track the config path of every configuration exported as an array from a file passed with `--config`, so `configtest` validates the file, the filesystem cache depends on it and `--merge` keeps it (by [@&#8203;alexan

- **Issue #17906** (2026-12-09): **chore(deps): update dependency uuid to v14 (main)**
  *Symptoms*: This PR contains the following updates:  | Package | Change | [Age](https://docs.renovatebot.com/merge-confidence/) | [Adoption](https://docs.renovatebot.com/merge-confidence/) | [Passing](https://docs.renovatebot.com/merge-confidence/) | [Confidence](https://docs.renovatebot.com/merge-confidence/) | |---|---|---|---|---|---| | [uuid](https://redirect.github.com/uuidjs/uuid) | [`^11.1.1` → `^14.0.0`](https://renovatebot.com/diffs/npm/uuid/11.1.1/14.0.3) | ![age](https://developer.mend.io/api/mc/badges/age/npm/uuid/14.0.3?slim=true) | ![adoption](https://developer.mend.io/api/mc/badges/adoption/npm/uuid/14.0.3?slim=true) | ![passing](https://developer.mend.io/api/mc/badges/compatibility/npm/uuid/11.1.1/14.0.3?slim=true) | ![confidence](https://developer.mend.io/api/mc/badges/confidence/npm/uuid/11.1.1/14.0.3?slim=true) |  ---  ### Release Notes  <details> <summary>uuidjs/uuid (uuid)</summary>  ### [`v14.0.3`](https://redirect.github.com/uuidjs/uuid/blob/HEAD/CHANGELOG.md#1403-2026-10-09)  [Compare Source](https://redirect.github.com/uuidjs/uuid/compare/v14.0.2...v14.0.3)  ##### Bug Fixes  - fix CITGM [#&#8203;1154](https://redirect.github.com/uuidjs/uuid/issues/1154) ([#&#8203;981](https://redirect.github.com/uuidjs/uuid/issues/981)) ([b44f159](https://redirect.github.com/uuidjs/uuid/commit/b44f159d5a4af4eb7a144ab35dcabcfd58ef0aac))  ### [`v14.0.2`](https://redirect.github.com/uuidjs/uuid/blob/HEAD/CHANGELOG.md#1402-2026-08-18)  [Compare Source](https://redirect.github.com/uui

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

### Incident Patch 1: `de9bf710` (2026-12-09)
**Commit Message**: fix(controller): record workflow phase metrics only after the update is persisted (#17581)

Signed-off-by: SHESHU45 <[REDACTED_EMAIL]>

**File**: `workflow/controller/operator.go` (modified, +46/-7)
```diff
@@ -84,6 +84,10 @@ type wfOperationCtx struct {
 	// It is transient, in-memory only, and never persisted; the throttler uses it to
 	// keep the parallelism slot until a later successful reconciliation.
 	reapplyFailed bool
+	// pendingPhaseChanges holds the workflow phase transitions made in memory that no
+	// update has persisted yet. Their metrics are recorded only once the update carrying
+	// them succeeds, so a failed update cannot be counted twice by a later reconcile.
+	pendingPhaseChanges []wfv1.WorkflowPhase
 	// log is a logging interfacg to correlate logs with a workflow
 	log logging.Logger
 	// controller reference to workflow controller
@@ -910,6 +914,11 @@ func (woc *wfOperationCtx) persistUpdates(ctx context.Context) {
 		woc.controller.hydrator.HydrateWithNodes(woc.wf, nodes)
 	}
 
+	// The update carrying these phase transitions is now persisted, so it is safe to
+	// count them. Failure paths above return without counting: the next reconcile
+	// re-derives the transition and counts it exactly once.
+	woc.recordPendingPhaseChanges(ctx)
+
 	woc.controller.recordWorkflowWrite(woc.wf)
 	// The workflow returned from wfClient.Update doesn't have a TypeMeta associated
 	// with it, so copy from the original workflow.
@@ -972,13 +981,19 @@ func (woc *wfOperationCtx) persistWorkflowSizeLimitErr(ctx context.Context, wfCl
 	// TaskSets it enqueued exist, and must be deleted before it completes.
 	woc.unpersistedPooledTaskSets = woc.pooledTaskSetRefs()
 	woc.wf = woc.orig.DeepCopy()
+	// The update carrying the queued transitions failed and woc.wf has been reset to the
+	// persisted original, so those transitions never reached the API server: drop them
+	// rather than count them. Only the Error transition below is persisted, so only that
+	// one is counted.
+	woc.pendingPhaseChanges = nil
 	ctx = woc.markWorkflowError(ctx, err)
 
 	wf, err := wfClient.Update(ctx, woc.wf, metav1.UpdateOptions{})
 	if err != nil {
 		woc.markInMemoryReapplyFailed()
 		woc.log.WithError(err).Warn(ctx, "Error updating workflow with size error")
 	} else {
+		woc.recordPendingPhaseChanges(ctx)
 		woc.controller.recordWorkflowWrite(wf)
 	}
 }
@@ -2712,19 +2727,30 @@ func getTimeoutAsDeadline(startedAt *time.Time, timeoutVal string) (*time.Time,
 	return &tmplDeadline, nil
 }
 
-// recordWorkflowPhaseChange stores the metrics associated with the workflow phase changing
-func (woc *wfOperationCtx) recordWorkflowPhaseChange(ctx context.Context) {
-	phase := metrics.ConvertWorkflowPhase(woc.wf.Status.Phase)
-	woc.controller.metrics.ChangeWorkflowPhase(ctx, phase, woc.wf.Namespace)
+// recordWorkflowPhaseChange stores the metrics associated with the workflow phase changing.
+// It is only called once the update carrying the transition has been persisted, so a failed
+// update is not counted (it will be re-derived and counted by the reconcile that persists it).
+func (woc *wfOperationCtx) recordWorkflowPhaseChange(ctx context.Context, phase wfv1.WorkflowPhase) {
+	metricPhase := metrics.ConvertWorkflowPhase(phase)
+	woc.controller.metrics.ChangeWorkflowPhase(ctx, metricPhase, woc.wf.Namespace)
 	if woc.wf.Spec.WorkflowTemplateRef != nil { //nolint:forbidigo // not-woc-misuse
-		woc.controller.metrics.CountWorkflowTemplate(ctx, phase, woc.wf.Spec.WorkflowTemplateRef.Name, woc.wf.Namespace, woc.wf.Spec.WorkflowTemplateRef.ClusterScope) //nolint:forbidigo // not-woc-misuse
-		if woc.wf.Status.Phase.Completed() {
+		woc.controller.metrics.CountWorkflowTemplate(ctx, metricPhase, woc.wf.Spec.WorkflowTemplateRef.Name, woc.wf.Namespace, woc.wf.Spec.WorkflowTemplateRef.ClusterScope) //nolint:forbidigo // not-woc-misuse
+		if phase.Completed() {
 			duration := time.Since(woc.wf.Status.StartedAt.Time)
 			woc.controller.metrics.RecordWorkflowTemplateTime(ctx, duration, woc.wf.Spec.WorkflowTemplateRef.Name, woc.wf.Namespace, woc.wf.Spec.WorkflowTemplateRef.ClusterScope) //nolint:forbidigo // not-woc-misuse
 		}
 	}
 }
 
+// recordPendingPhaseChanges emits the metrics for every phase transition markWorkflowPhase
+// queued, once the update carrying them has been persisted.
+func (woc *wfOperationCtx) recordPendingPhaseChanges(ctx context.Context) {
+	for _, phase := range woc.pendingPhaseChanges {
+		woc.recordWorkflowPhaseChange(ctx, phase)
+	}
+	woc.pendingPhaseChanges = nil
+}
+
 // traceWorkflowPhaseChange records workflow phase transitions as tracing spans.
 func (woc *wfOperationCtx) traceWorkflowPhaseChange(ctx context.Context) {
 	switch woc.wf.Status.Phase {
@@ -2761,7 +2787,10 @@ func (woc *wfOperationCtx) markWorkflowPhase(ctx context.Context, phase wfv1.Wor
 		woc.updated = true
 		woc.wf.Status.Phase = phase
 		woc.traceWorkflowPhaseChange(ctx)
-		woc.recordWorkflowPhaseChange(ctx)
+		// Queue the metrics rather than emitting them: if this update fails to persist,
+		// the next reconcile re-derives the same transition and would double count it.
+		// persistUpdates emits them once the update has succeeded.
+		woc.pend
```

**File**: `workflow/controller/operator_persist_test.go` (modified, +243/-0)
```diff
@@ -7,9 +7,12 @@ import (
 	"github.com/stretchr/testify/assert"
 	"github.com/stretchr/testify/mock"
 	"github.com/stretchr/testify/require"
+	"go.opentelemetry.io/otel/attribute"
 	apierr "k8s.io/apimachinery/pkg/api/errors"
 	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
 	"k8s.io/apimachinery/pkg/runtime"
+	"k8s.io/apimachinery/pkg/runtime/schema"
+	"k8s.io/client-go/kubernetes/fake"
 	k8stesting "k8s.io/client-go/testing"
 
 	"github.com/argoproj/argo-workflows/v4/errors"
@@ -183,3 +186,243 @@ func TestPersistUpdatesMarksReapplyFailedOnNonConflictError(t *testing.T) {
 
 	assert.True(t, woc.reapplyFailed, "non-conflict persist error should mark reapply-failed to keep the throttler slot")
 }
+
+// TestPhaseCounterNotDoubleCountedOnFailedUpdate verifies that total_count only counts a
+// workflow phase transition once the update carrying it has been persisted: an Update that
+// fails must not count the transition, and the later reconcile that persists the same
+// transition must count it exactly once.
+// https://github.com/argoproj/argo-workflows/issues/17571
+func TestPhaseCounterNotDoubleCountedOnFailedUpdate(t *testing.T) {
+	for _, tt := range []struct {
+		name            string
+		failWith        func() error
+		reapplySucceeds bool
+	}{
+		{
+			name: "non-conflict error",
+			failWith: func() error {
+				return apierr.NewInternalError(fmt.Errorf("connection reset by peer"))
+			},
+		},
+		{
+			name: "conflict",
+			failWith: func() error {
+				return apierr.NewConflict(schema.GroupResource{Group: "argoproj.io", Resource: "workflows"}, "hello-world", fmt.Errorf("the object has been modified"))
+			},
+		},
+		{
+			// Only the first Update fails, so the conflict is resolved by a
+			// re-apply that persists within the same operation: this is the
+			// conflict-then-reapply path, which must count the transition too.
+			name: "conflict resolved by a successful re-apply",
+			failWith: func() error {
+				return apierr.NewConflict(schema.GroupResource{Group: "argoproj.io", Resource: "workflows"}, "hello-world", fmt.Errorf("the object has been modified"))
+			},
+			reapplySucceeds: true,
+		},
+	} {
+		t.Run(tt.name, func(t *testing.T) {
+			cancel, controller := newController(logging.TestContext(t.Context()))
+			defer cancel()
+
+			ctx := logging.TestContext(t.Context())
+			wfcset := controller.wfclientset.ArgoprojV1alpha1().Workflows("")
+			wf := wfv1.MustUnmarshalWorkflow(helloWorldWfPersist)
+			wf, err := wfcset.Create(ctx, wf, metav1.CreateOptions{})
+			require.NoError(t, err)
+
+			controller.offloadNodeStatusRepo, controller.hydrator = getMockDBCtx(nil, false)
+
+			// Fail workflow Updates until the retry below, then let them through.
+			// With reapplySucceeds only the first Update fails, so the conflict is
+			// resolved by the re-apply within the same operation.
+			failing := true
+			updates := 0
+			controller.wfclientset.(*fakewfclientset.Clientset).PrependReactor("update", "workflows", func(k8stesting.Action) (bool, runtime.Object, error) {
+				updates++
+				if failing && (!tt.reapplySucceeds || updates == 1) {
+					return true, nil, tt.failWith()
+				}
+				return false, nil, nil
+			})
+
+			runningCount := func() int64 {
+				t.Helper()
+				attribs := attribute.NewSet(attribute.String("phase", "Running"), attribute.String("namespace", wf.Namespace))
+				val, metricErr := testExporter.GetInt64CounterValue(ctx, "total_count", &attribs)
+				if metricErr != nil {
+					return 0
+				}
+				return val
+			}
+
+			// First reconcile: the workflow enters Running but the update fails, so the
+			// transition never reaches the API server and must not be counted.
+			woc := newWorkflowOperationCtx(ctx, wf, controller)
+			woc.operate(ctx)
+			require.Equal(t, wfv1.WorkflowRunning, woc.wf.Status.Phase)
+			if tt.reapplySucceeds {
+				// The conflict was resolved by a re-apply that persisted in the same
+				// operation: that flush counts the transition, exactly once. This is
+				// the path that breaks if the flush is moved into the plain-success
+				// branch only.
+				assert.Equal(t, int64(1), runningCount(), "a conflict resolved by a re-apply must count the transition exactly once")
+				return
+			}
+			assert.Equal(t, int64(0), runningCount(), "a phase transition whose update failed must not be counted")
+
+			// Second reconcile starts from the stored phase, makes the same transition
+			// again and this time persists it: it must be counted exactly once.
+			failing = false
+			stored, err := wfcset.Get(ctx, wf.Name, metav1.GetOptions{})
+			require.NoError(t, err)
+			require.Equal(t, wfv1.WorkflowUnknown, stored.Status.Phase)
+
+			woc = newWorkflowOperationCtx(ctx, stored, controller)
+			woc.operate(ctx)
+			require.Equal(t, wfv1.WorkflowRunning, woc.wf.Status.Phase)
+			assert.Equal(t, int64(1), runningCount(), "the persisted phase transition must be counted exactly once")
+		})
+	}
+}
+
+// TestPhaseCounterOnSizeLimitErr verifies the oversized-Updat
```

---

### Incident Patch 2: `921f36f1` (2026-12-09)
**Commit Message**: fix(controller): release the throttler slot when a delete arrives as a tombstone (#17242)

Signed-off-by: Abhishek Sharma <[REDACTED_EMAIL]>

**File**: `workflow/controller/controller.go` (modified, +51/-18)
```diff
@@ -1277,6 +1277,20 @@ func (wfc *WorkflowController) getWorkflowByKey(ctx context.Context, key string)
 	return obj, true
 }
 
+// workflowFromInformerObj returns the workflow an informer event carries. A
+// delete delivered after a watch gap arrives as a cache.DeletedFinalStateUnknown
+// holding the last known state, so unwrap that rather than asserting the type.
+func workflowFromInformerObj(obj any) (*unstructured.Unstructured, bool) {
+	switch x := obj.(type) {
+	case *unstructured.Unstructured:
+		return x, true
+	case cache.DeletedFinalStateUnknown:
+		un, ok := x.Obj.(*unstructured.Unstructured)
+		return un, ok
+	}
+	return nil, false
+}
+
 func reconciliationNeeded(wf metav1.Object) bool {
 	return wf.GetLabels()[common.LabelKeyCompleted] != "true" || slices.Contains(wf.GetFinalizers(), common.FinalizerArtifactGC)
 }
@@ -1428,11 +1442,22 @@ func (wfc *WorkflowController) addWorkflowInformerHandlers(ctx context.Context)
 			// the cache. When they are rejected (this returns false)
 			// they will be deleted.
 			FilterFunc: func(obj any) bool {
-				un, ok := obj.(*unstructured.Unstructured)
+				un, ok := workflowFromInformerObj(obj)
 				if !ok {
 					logger.WithField("obj", obj).Warn(ctx, "Workflow FilterFunc: is not an unstructured")
 					return false
 				}
+				// A delete delivered after a watch gap arrives as a
+				// cache.DeletedFinalStateUnknown tombstone holding the last
+				// known state, which workflowFromInformerObj unwraps. That is
+				// the whole fix for #14750: a tombstone for a running workflow
+				// now passes this filter on its own merits, so DeleteFunc runs
+				// and releases the throttler slot.
+				//
+				// A completed workflow is deliberately still rejected here. It
+				// already went through DeleteFunc when it completed, because
+				// FilteringResourceEventHandler.OnUpdate calls OnDelete(old)
+				// as the filter flips true->false, so its slot is long gone.
 				needed := reconciliationNeeded(un)
 				if !needed {
 					wfc.recordWorkflowCompleted(un)
@@ -1472,10 +1497,18 @@ func (wfc *WorkflowController) addWorkflowInformerHandlers(ctx context.Context)
 					// IndexerInformer uses a delta queue, therefore for deletes we have to use this
 					// key function.
 
+					// obj may be a cache.DeletedFinalStateUnknown tombstone, so
+					// unwrap it rather than asserting the type (#14750).
+					un, ok := workflowFromInformerObj(obj)
+					if !ok {
+						logger.WithField("obj", obj).Warn(ctx, "Workflow DeleteFunc: is not an unstructured")
+						return
+					}
+
 					// Remove finalizers from Pods if they exist before deletion
 					pods := wfc.kubeclientset.CoreV1().Pods(wfc.GetManagedNamespace())
 					podList, err := pods.List(ctx, metav1.ListOptions{
-						LabelSelector: fmt.Sprintf("%s=%s", common.LabelKeyWorkflow, obj.(*unstructured.Unstructured).GetName()),
+						LabelSelector: fmt.Sprintf("%s=%s", common.LabelKeyWorkflow, un.GetName()),
 					})
 					if err != nil {
 						logger.WithError(err).Error(ctx, "Failed to list pods")
@@ -1488,13 +1521,13 @@ func (wfc *WorkflowController) addWorkflowInformerHandlers(ctx context.Context)
 
 					key, err := cache.DeletionHandlingMetaNamespaceKeyFunc(obj)
 					if err == nil {
-						wfc.releaseAllWorkflowLocks(ctx, obj)
+						wfc.releaseAllWorkflowLocks(ctx, un)
 						// no need to add to the queue - this workflow is done
 						wfc.throttler.Remove(key)
 					}
-					wfc.recordWorkflowCompleted(obj.(*unstructured.Unstructured))
+					wfc.recordWorkflowCompleted(un)
 					// Called too when the workflow completes, which the filter then rejects.
-					wfc.pooledTaskSetsGone.forget(obj.(*unstructured.Unstructured).GetUID())
+					wfc.pooledTaskSetsGone.forget(un.GetUID())
 				},
 			},
 		},
@@ -1537,14 +1570,7 @@ func (wfc *WorkflowController) addWorkflowInformerHandlers(ctx context.Context)
 	}
 	_, err = wfc.wfInformer.AddEventHandler(cache.ResourceEventHandlerFuncs{
 		DeleteFunc: func(obj any) {
-			var wf *unstructured.Unstructured
-			switch x := obj.(type) {
-			case *unstructured.Unstructured:
-				wf = x
-			case cache.DeletedFinalStateUnknown:
-				wf, _ = x.Obj.(*unstructured.Unstructured)
-			}
-			if wf != nil {
+			if wf, ok := workflowFromInformerObj(obj); ok {
 				wfc.metrics.DeleteRealtimeMetricsForWfUID(string(wf.GetUID()))
 			}
 		},
@@ -1748,16 +1774,23 @@ func (wfc *WorkflowController) getMetricsServerConfig() *telemetry.MetricsConfig
 	return &metricsConfig
 }
 
-func (wfc *WorkflowController) releaseAllWorkflowLocks(ctx context.Context, obj any) {
-	un, ok := obj.(*unstructured.Unstructured)
+// releaseAllWorkflowLocks takes the unwrapped workflow rather than the raw
+// informer object. It used to assert the type itself and warn-and-return on
+// anything else (#3504, for the tombstone case in #3503), which meant that on
+// a tombstone it logged and never called ReleaseAll -- semaphore and mutex
+// holders then waited for CheckWorkflowExistence to clean up instead.
+fun
```

**File**: `workflow/controller/controller_test.go` (modified, +166/-3)
```diff
@@ -1168,16 +1168,27 @@ func TestReleaseAllWorkflowLocks(t *testing.T) {
 
 	cancel, controller := newController(logging.TestContext(t.Context()))
 	defer cancel()
+	// The "otherObject" case this used to carry is gone: the parameter is
+	// typed now, so a non-workflow cannot reach here for the function to
+	// warn about. What is left is what it can still be handed.
 	t.Run("nilObject", func(t *testing.T) {
 		controller.releaseAllWorkflowLocks(ctx, nil)
 	})
 	t.Run("unStructuredObject", func(t *testing.T) {
 		un := &unstructured.Unstructured{}
 		controller.releaseAllWorkflowLocks(ctx, un)
 	})
-	t.Run("otherObject", func(t *testing.T) {
-		un := &wfv1.Workflow{}
-		controller.releaseAllWorkflowLocks(ctx, un)
+	t.Run("releasesAHeldSemaphore", func(t *testing.T) {
+		wf := wfv1.MustUnmarshalWorkflow(wfWithSema)
+		wf.Status.Synchronization = &wfv1.SynchronizationStatus{
+			Semaphore: &wfv1.SemaphoreStatus{
+				Holding: []wfv1.SemaphoreHolding{{
+					Semaphore: "default/configmap/my-config/workflow",
+					Holders:   []string{wf.Name},
+				}},
+			},
+		}
+		controller.releaseAllWorkflowLocks(ctx, unstructuredWorkflow(t, wf))
 	})
 }
 
@@ -1862,6 +1873,158 @@ func TestExpireCompletedVersions(t *testing.T) {
 	assert.True(t, outdated, "in-flight records must not expire")
 }
 
+// A delete delivered after a watch gap arrives as a cache.DeletedFinalStateUnknown
+// holding the last known object. Before #14750 the workflow informer's FilterFunc
+// asserted *unstructured.Unstructured directly and returned false for a tombstone,
+// which made client-go's FilteringResourceEventHandler.OnDelete return early, so
+// DeleteFunc never ran and throttler.Remove was never called. The workflow then
+// counted against total parallelism for as long as the controller lived.
+func TestWorkflowFromInformerObj(t *testing.T) {
+	wf := &unstructured.Unstructured{Object: map[string]any{
+		"apiVersion": "argoproj.io/v1alpha1",
+		"kind":       "Workflow",
+		"metadata":   map[string]any{"name": "my-wf", "namespace": "argo"},
+	}}
+
+	t.Run("unstructured", func(t *testing.T) {
+		got, ok := workflowFromInformerObj(wf)
+		require.True(t, ok)
+		assert.Same(t, wf, got)
+	})
+	t.Run("tombstone carrying the last known workflow", func(t *testing.T) {
+		got, ok := workflowFromInformerObj(cache.DeletedFinalStateUnknown{Key: "argo/my-wf", Obj: wf})
+		require.True(t, ok, "a tombstone delete must not be dropped, or the throttler slot leaks")
+		assert.Same(t, wf, got)
+		assert.Equal(t, "my-wf", got.GetName(), "DeleteFunc needs the name to clear pod finalizers")
+	})
+	t.Run("tombstone carrying something else", func(t *testing.T) {
+		_, ok := workflowFromInformerObj(cache.DeletedFinalStateUnknown{Key: "argo/my-wf", Obj: "not a workflow"})
+		assert.False(t, ok)
+	})
+	t.Run("neither", func(t *testing.T) {
+		_, ok := workflowFromInformerObj("not a workflow")
+		assert.False(t, ok)
+	})
+}
+
+// recordingInformer captures the handlers addWorkflowInformerHandlers registers
+// so a test can deliver an event to the real ones.
+type recordingInformer struct {
+	cache.SharedIndexInformer
+	handlers []cache.ResourceEventHandler
+}
+
+func (r *recordingInformer) AddEventHandler(h cache.ResourceEventHandler) (cache.ResourceEventHandlerRegistration, error) {
+	r.handlers = append(r.handlers, h)
+	return nil, nil
+}
+
+func unstructuredWorkflow(t *testing.T, wf *wfv1.Workflow) *unstructured.Unstructured {
+	t.Helper()
+	obj, err := runtime.DefaultUnstructuredConverter.ToUnstructured(wf)
+	require.NoError(t, err)
+	return &unstructured.Unstructured{Object: obj}
+}
+
+// TestTombstoneDeleteReleasesThrottlerSlot drives the handler the controller
+// actually registers, with a tombstone of the kind a watch gap produces.
+//
+// The earlier version of this test only exercised client-go: it checked that
+// DeletionHandlingMetaNamespaceKeyFunc returns the tombstone's Key, which it
+// does by construction, so the test could not fail even with the bare type
+// assertion back in FilterFunc.
+func TestTombstoneDeleteReleasesThrottlerSlot(t *testing.T) {
+	deliverTombstone := func(t *testing.T, running *wfv1.Workflow) *WorkflowController {
+		t.Helper()
+		ctx := logging.TestContext(t.Context())
+		cancel, controller := newController(ctx, func(c *WorkflowController) {
+			c.Config.Parallelism = 1
+		})
+		defer cancel()
+
+		recorder := &recordingInformer{SharedIndexInformer: controller.wfInformer}
+		controller.wfInformer = recorder
+		_, err := controller.addWorkflowInformerHandlers(ctx)
+		require.NoError(t, err)
+		require.NotEmpty(t, recorder.handlers)
+
+		un := unstructuredWorkflow(t, running)
+		key, err := cache.MetaNamespaceKeyFunc(un)
+		require.NoError(t, err)
+		controller.throttler.Add(key, 0, time.Now())
+		controller.throttler.Add("argo/wf-2", 0, time.Now())
+		require.True(t, controller.throttler.Admit(key), "wf-1 should hold the only slot")
+		require.False(t, controller.throttler.Admit("argo/wf-2"), "wf-2 should be throttled beh
```

#### Recent Merged Pull Requests:
- **PR #17907** (closed): chore(deps): update dependency webpack-cli to v7 (main) (@renovate[bot])
- **PR #17906** (closed): chore(deps): update dependency uuid to v14 (main) (@renovate[bot])
- **PR #17905** (2026-12-09): chore(deps): update dependency ubuntu to v26 (main) (@renovate[bot])
- **PR #17904** (2026-12-09): chore(deps): update dependency sass to v1.109.0 (main) (@renovate[bot])
- **PR #17903** (2026-12-09): chore(deps): update stefanzweifel/git-auto-commit-action action to v7.3.1 (main) (@renovate[bot])
- **PR #17902** (2026-12-09): chore(deps): update module google.golang.org/grpc to v1.85.1 (main) (@renovate[bot])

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

## X. controller): record workflow phase metrics only after the update is persisted

**RULE**:
When implementing operations in `workflow/controller/operator.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in argoproj/argo-workflows. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `de9bf710`: controller): record workflow phase metrics only after the update is persisted. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `workflow/controller/operator.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// pendingPhaseChanges holds the workflow phase transitions made in memory that no
	// update has persisted yet. Their metrics are recorded only once the update carrying
	// them succeeds, so a failed update cannot be counted twice by a later reconcile.
	pendingPhaseChanges []wfv1.WorkflowPhase
	// The update carrying these phase transitions is now persisted, so it is safe to
	// count them. Failure paths above return without counting: the next reconcile
	// re-derives the transition and counts it exactly once.
	woc.recordPendingPhaseChanges(ctx)

	// The update carrying the queued transitions failed and woc.wf has been reset to the
	// persisted original, so those transitions never reached the API server: drop them
	// rather than count them. Only the Error transition below is persisted, so only that
	// one is counted.
	woc.pendingPhaseChanges = nil
		woc.recordPendingPhaseChanges(ctx)
// recordWorkflowPhaseChange stores the metrics associated with the workflow phase changing.
// It is only called once the update carrying the transition has been persisted, so a failed
// update is not counted (it will be re-derived and counted by the reconcile that persists it).
func (woc *wfOpe
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// recordWorkflowPhaseChange stores the metrics associated with the workflow phase changing
func (woc *wfOperationCtx) recordWorkflowPhaseChange(ctx context.Context) {
	phase := metrics.ConvertWorkflowPhase(woc.wf.Status.Phase)
	woc.controller.metrics.ChangeWorkflowPhase(ctx, phase, woc.wf.Namespace)
		woc.controller.metrics.CountWorkflowTemplate(ctx, phase, woc.wf.Spec.WorkflowTemplateRef.Name, woc.wf.Namespace, woc.wf.Spec.WorkflowTemplateRef.ClusterScope) //nolint:forbidigo // not-woc-misuse
		if woc.wf.Status.Phase.Completed() {
		woc.recordWorkflowPhaseChange(ctx)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `de9bf710` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
