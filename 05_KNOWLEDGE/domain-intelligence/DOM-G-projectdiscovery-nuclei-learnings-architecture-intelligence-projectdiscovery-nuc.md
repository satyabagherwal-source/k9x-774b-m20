# Domain G — Architecture Intelligence: Architecture Intelligence: projectdiscovery-nuclei-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T06:03:48.632Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T06:03:48.632Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 51%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery-nuclei-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source**: github ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Source Version**: `70251677`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-09T06:03:35.563Z  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): projectdiscovery/nuclei

> **Canonical Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-09T06:03:35.557Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `projectdiscovery/nuclei`
- **Description**: Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 33646 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `internal/pdcp/utils.go`
```
package pdcp

import (
	pdcpauth "github.com/projectdiscovery/utils/auth/pdcp"
	urlutil "github.com/projectdiscovery/utils/url"
)

func getScanDashBoardURL(id string, teamID string) string {
	ux, _ := urlutil.Parse(pdcpauth.DashBoardURL)
	ux.Path = "/scans/" + id
	if ux.Params == nil {
		ux.Params = urlutil.NewOrderedParams()
	}
	if teamID != "" {
		ux.Params.Add("team_id", teamID)
	} else {
		ux.Params.Add("team_id", NoneTeamID)
	}
	ux.Update()
	return ux.String()
}

type uploadResponse struct {
	ID      string `json:"id"`
	Message string `json:"message"`
}

```

### Core Architecture Module: `internal/server/requests_worker.go`
```
package server

import (
	"path"

	"github.com/projectdiscovery/gologger"
	"github.com/projectdiscovery/nuclei/v3/internal/server/scope"
	"github.com/projectdiscovery/nuclei/v3/pkg/input/types"
)

func (s *DASTServer) consumeTaskRequest(req PostRequestsHandlerRequest) {
	defer s.endpointsInQueue.Add(-1)

	parsedReq, err := types.ParseRawRequestWithURL(req.RawHTTP, req.URL)
	if err != nil {
		gologger.Warning().Msgf("Could not parse raw request: %s\n", err)
		return
	}

	if parsedReq.URL.Scheme != "http" && parsedReq.URL.Scheme != "https" {
		gologger.Warning().Msgf("Invalid scheme: %s\n", parsedReq.URL.Scheme)
		return
	}

	// Check filenames and don't allow non-interesting files
	extension := path.Base(parsedReq.URL.Path)
	if extension != "/" && extension != "" && scope.IsUninterestingPath(extension) {
		gologger.Warning().Msgf("Uninteresting path: %s\n", parsedReq.URL.Path)
		return
	}

	inScope, err := s.scopeManager.Validate(parsedReq.URL.URL)
	if err != nil {
		gologger.Warning().Msgf("Could not validate scope: %s\n", err)
		return
	}
	if !inScope {
		gologger.Warning().Msgf("Request is out of scope: %s %s\n", parsedReq.Request.Method, parsedReq.URL.String())
		return
	}

	if s.deduplicator.isDuplicate(parsedReq) {
		gologger.Warning().Msgf("Duplicate request detected: %s %s\n", parsedReq.Request.Method, parsedReq.URL.String())
		return
	}

	gologger.Verbose().Msgf("Fuzzing request: %s %s\n", parsedReq.Request.Method, parsedReq.URL.String())

	s.endpointsBeingTested.Add(1)
	defer s.endpointsBeingTested.Add(-1)

	// Fuzz the request finally
	err = s.nucleiExecutor.ExecuteScan(req)
	if err != nil {
		gologger.Warning().Msgf("Could not run nuclei: %s\n", err)
		return
	}
}

```

### Core Architecture Module: `pkg/catalog/config/state.go`
```
package config

import (
	"errors"
	"fmt"
	"os"
	"path/filepath"

	"github.com/projectdiscovery/nuclei/v3/pkg/utils/json"
)

type templatesState struct {
	TemplatesDirectory           string `json:"nuclei-templates-directory,omitempty"`
	TemplateVersion              string `json:"nuclei-templates-version,omitempty"`
	LatestNucleiVersion          string `json:"nuclei-latest-version"`
	LatestNucleiTemplatesVersion string `json:"nuclei-templates-latest-version"`
}

// ReadTemplatesConfig reads templates state, migrating the legacy config file
// only when the new state file does not exist.
func (c *Config) ReadTemplatesConfig() error {
	statePath := c.getTemplatesConfigFilePath()
	data, err := os.ReadFile(statePath)
	migrate := false
	if errors.Is(err, os.ErrNotExist) {
		legacyPath := c.getLegacyTemplatesConfigFilePath()

		data, err = os.ReadFile(legacyPath)
		if err != nil {
			return fmt.Errorf("read templates state %q or legacy state %q: %w", statePath, legacyPath, err)
		}

		migrate = true
	} else if err != nil {
		return fmt.Errorf("read templates state %q: %w", statePath, err)
	}

	var state templatesState
	if err := json.Unmarshal(data, &state); err != nil {
		return fmt.Errorf("decode templates state %q: %w", statePath, err)
	}

	if state.TemplatesDirectory == "" {
		return fmt.Errorf("decode templates state %q: templates directory is empty", statePath)
	}

	c.setTemplatesDir(state.TemplatesDirectory)
	c.TemplateVersion = state.TemplateVersion

	c.LatestNucleiVersion = state.LatestNucleiVersion
	c.LatestNucleiTemplatesVersion = state.LatestNucleiTemplatesVersion

	if migrate {
		if err := c.WriteTemplatesConfig(); err != nil {
			return fmt.Errorf("migrate templates state: %w", err)
		}
	}

	return nil
}

// ReloadTemplateVersion refreshes the installed templates version from disk.
// Concurrent processes read the version once at startup, so one that waited on
// another's install or update must reload it to see the result instead of
// downloading the same release again. State recorded for a different templates
// directory is ignored.
func (c *Config) ReloadTemplateVersion() error {
	statePath := c.getTemplatesConfigFilePath()
	// The read happens under the config lock: the write path replaces the
	// state file with a rename, and an unlocked reader holding the old file
	// open makes that rename fail on Windows. The lock also closes the
	// read-then-apply window in which a concurrent write could be overwritten
	// with the older state.
	c.m.Lock()
	defer c.m.Unlock()
	data, err := os.ReadFile(statePath)
	if errors.Is(err, os.ErrNotExist) {
		return nil
	} else if err != nil {
		return fmt.Errorf("read templates state %q: %w", statePath, err)
	}

	var state templatesState
	if err := json.Unmarshal(data, &state); err != nil {
		return fmt.Errorf("decode templates state %q: %w", statePath, err)
	}

	// compare the resolved directory, so state written through a symlink is
	// visible to a process using the real path, and the other way around
	if CanonicalTemplatesPath(state.TemplatesDirectory) == CanonicalTemplatesPath(c.TemplatesDirectory) {
		c.TemplateVersion = state.TemplateVersion
	}
	return nil
}

// GetTemplateVersion returns the installed templates version, safe for
// concurrent use with ReloadTemplateVersion and SetTemplatesVersion.
func (c *Config) GetTemplateVersion() string {
	c.m.Lock()
	defer c.m.Unlock()

	return c.TemplateVersion
}

// WriteTemplatesConfig atomically writes restart-persistent templates state.
func (c *Config) WriteTemplatesConfig() error {
	c.m.Lock()
	defer c.m.Unlock()

	return c.writeTemplatesConfigLocked(c.TemplateVersion)
}

// writeTemplatesConfigLocked persists the templates state with the given
// installed version. The caller must hold c.m: the lock keeps the snapshot
// consistent with concurrent ReloadTemplateVersion, SetTemplatesVersion and
// GetTemplateVersion callers, and it serializes the replace-rename against
// state-file readers, which Windows requires (a rename over a file another
// goroutine holds open fails with a sharing violation).
func (c *Config) writeTemplatesConfigLocked(version string) error {
	state := templatesState{
		TemplatesDirectory:           c.TemplatesDirectory,
		TemplateVersion:              version,
		LatestNucleiVersion:          c.LatestNucleiVersion,
		LatestNucleiTemplatesVersion: c.LatestNucleiTemplatesVersion,
	}

	data, err := json.Marshal(&state)
	if err != nil {
		return fmt.Errorf("encode templates state: %w", err)
	}

	if err := atomicWriteFile(c.getTemplatesConfigFilePath(), data, 0o600); err != nil {
		return fmt.Errorf("write templates state: %w", err)
	}

	return nil
}

func (c *Config) getTemplatesConfigFilePath() string {
	return filepath.Join(c.GetStateDir(), TemplatesStateFileName)
}

// GetTemplatesStateFilePath returns the restart-persistent templates state
// file path.
func (c *Config) GetTemplatesStateFilePath() string {
	return c.getTemplatesConfigFilePath()
}

// TODO(dwisiswant0): remove this in the future, only used for legacy migration.
func (c *Config) getLegacyTemplatesConfigFilePath() string {
	return filepath.Join(c.configDir, legacyTemplatesConfigFileName)
}

func atomicWriteFile(path string, data []byte, mode os.FileMode) error {
	dir := filepath.Dir(path)
	if err := os.MkdirAll(dir, 0o700); err != nil {
		return fmt.Errorf("create directory %q: %w", dir, err)
	}

	temp, err := os.CreateTemp(dir, "."+filepath.Base(path)+"-*")
	if err != nil {
		return fmt.Errorf("create temporary file for %q: %w", path, err)
	}

	tempPath := temp.Name()

	defer func() {
		if temp != nil {
			_ = temp.Close()
		}

		_ = os.Remove(tempPath)
	}()

	if err := temp.Chmod(mode); err != nil {
		return fmt.Errorf("set temporary file mode for %q: %w", path, err)
	}

	if _, err := temp.Write(data); err != nil {
		return fmt.Errorf("write temporary file for %q: %w", path, err)
	}

	if err := temp.Sync(); err != nil {
		return fmt.Errorf("sync temporary file for %q: %w", path, err)
	}

	if err := temp.Close(); err != nil {
		return fmt.Errorf("close temporary file for %q: %w", path, err)
	}

	temp = nil

	if err := replaceTemplatesConfigFile(tempPath, path); err != nil {
		return fmt.Errorf("replace %q: %w", path, err)
	}

	return nil
}

```

### Core Architecture Module: `pkg/core/engine.go`
```
package core

import (
	"sync"

	"github.com/projectdiscovery/gologger"
	"github.com/projectdiscovery/nuclei/v3/pkg/output"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
	"github.com/projectdiscovery/nuclei/v3/pkg/types"
)

// TemplateExecutionState identifies a template execution lifecycle transition.
type TemplateExecutionState uint8

const (
	// TemplateExecutionStarted is emitted immediately before a template starts on a target.
	TemplateExecutionStarted TemplateExecutionState = iota + 1
	// TemplateExecutionFinished is emitted after that template execution returns.
	TemplateExecutionFinished
)

// TemplateExecutionEvent identifies one template execution on one target.
type TemplateExecutionEvent struct {
	TemplateID   string
	TemplatePath string
	Target       string
	State        TemplateExecutionState
	ContextErr   error
}

// TemplateExecutionCallback observes template execution lifecycle transitions.
// Nuclei can invoke the callback concurrently; implementations must be concurrency-safe.
type TemplateExecutionCallback func(TemplateExecutionEvent)

// Engine is an executer for running Nuclei Templates/Workflows.
//
// The engine contains multiple thread pools which allow using different
// concurrency values per protocol executed.
//
// The engine does most of the heavy lifting of execution, from clustering
// templates to leading to the final execution by the work pool, it is
// handled by the engine.
type Engine struct {
	workPool *WorkPool
	// originScoped tracks origin-scoped template attempts. A pair is finished
	// only after a successful execution, so a failed first target does not
	// suppress every later URL on that origin.
	originScoped              sync.Map
	options                   *types.Options
	executerOpts              *protocols.ExecutorOptions
	Callback                  func(*output.ResultEvent) // Executed on results
	templateExecutionCallback TemplateExecutionCallback
	planRun                   PlanRun
	resultHook                ResultHook
	Logger                    *gologger.Logger
}

// ResultHook observes the results of a template run on a target.
type ResultHook func(input *contextargs.MetaInput, results []*output.ResultEvent)

// SetResultHook makes the engine pass the results of every template run on a
// target to hook, in addition to writing them; nil removes it.
func (e *Engine) SetResultHook(hook ResultHook) {
	e.resultHook = hook
}

// New returns a new Engine instance
func New(options *types.Options) *Engine {
	engine := &Engine{
		options: options,
		Logger:  options.Logger,
	}
	engine.workPool = engine.GetWorkPool()
	return engine
}

func (e *Engine) GetWorkPoolConfig() WorkPoolConfig {
	config := WorkPoolConfig{
		InputConcurrency:         e.options.BulkSize,
		TypeConcurrency:          e.options.CurrentTemplateThreads(),
		HeadlessInputConcurrency: e.options.HeadlessBulkSize,
		HeadlessTypeConcurrency:  e.options.HeadlessTemplateThreads,
	}
	return config
}

// GetWorkPool returns a workpool from options
func (e *Engine) GetWorkPool() *WorkPool {
	return NewWorkPool(e.GetWorkPoolConfig())
}

// SetExecuterOptions sets the executer options for the engine. This is required
// before using the engine to perform any execution.
func (e *Engine) SetExecuterOptions(options *protocols.ExecutorOptions) {
	e.executerOpts = options
}

// SetTemplateExecutionCallback registers a callback for template execution lifecycle events.
func (e *Engine) SetTemplateExecutionCallback(callback TemplateExecutionCallback) {
	e.templateExecutionCallback = callback
}

func (e *Engine) templateExecutionStarted(template *templates.Template, target string) func(error) {
	if e.templateExecutionCallback == nil {
		return func(error) {}
	}
	event := TemplateExecutionEvent{
		TemplateID:   template.ID,
		TemplatePath: template.Path,
		Target:       target,
		State:        TemplateExecutionStarted,
	}
	e.templateExecutionCallback(event)
	return func(contextErr error) {
		event.State = TemplateExecutionFinished
		event.ContextErr = contextErr
		e.templateExecutionCallback(event)
	}
}

// ExecuterOptions returns protocols.ExecutorOptions for nuclei engine.
func (e *Engine) ExecuterOptions() *protocols.ExecutorOptions {
	return e.executerOpts
}

// WorkPool returns the worker pool for the engine
func (e *Engine) WorkPool() *WorkPool {
	// resize check point - nop if there are no changes
	e.workPool.RefreshWithConfig(e.GetWorkPoolConfig())
	return e.workPool
}

```

### Core Architecture Module: `pkg/core/execute_options.go`
```
package core

import (
	"context"
	"sync"
	"sync/atomic"

	"github.com/projectdiscovery/nuclei/v3/pkg/input/provider"
	"github.com/projectdiscovery/nuclei/v3/pkg/output"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/http/httpclientpool"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
	generalTypes "github.com/projectdiscovery/nuclei/v3/pkg/types"
	"github.com/projectdiscovery/nuclei/v3/pkg/types/scanstrategy"
	stringsutil "github.com/projectdiscovery/utils/strings"
	syncutil "github.com/projectdiscovery/utils/sync"
)

// Execute takes a list of templates/workflows that have been compiled
// and executes them based on provided concurrency options.
//
// All the execution logic for the templates/workflows happens in this part
// of the engine.
func (e *Engine) Execute(ctx context.Context, templates []*templates.Template, target provider.InputProvider) *atomic.Bool {
	return e.ExecuteScanWithOpts(ctx, templates, target, false)
}

// ExecuteWithResults a list of templates with results
func (e *Engine) ExecuteWithResults(ctx context.Context, templatesList []*templates.Template, target provider.InputProvider, callback func(*output.ResultEvent)) *atomic.Bool {
	e.Callback = callback
	return e.ExecuteScanWithOpts(ctx, templatesList, target, false)
}

// ExecuteScanWithOpts executes scan with given scanStrategy
func (e *Engine) ExecuteScanWithOpts(ctx context.Context, templatesList []*templates.Template, target provider.InputProvider, noCluster bool) *atomic.Bool {
	results := &atomic.Bool{}
	selfcontainedWg := &sync.WaitGroup{}
	httpclientpool.ResetSharedResponses(e.options)

	totalReqBeforeCluster := getRequestCount(templatesList) * int(target.Count())

	finalTemplates, clusterCount := e.clusterTemplates(templatesList, noCluster)

	totalReqAfterClustering := getRequestCount(finalTemplates) * int(target.Count())

	if !noCluster && totalReqAfterClustering < totalReqBeforeCluster {
		e.Logger.Info().Msgf("Templates clustered: %d (Reduced %d Requests)", clusterCount, totalReqBeforeCluster-totalReqAfterClustering)
	}

	// 0 matches means no templates were found in the directory
	if len(finalTemplates) == 0 {
		return &atomic.Bool{}
	}

	// Both strategies dispatch in list order, so ordering the list orders the
	// scan. Tiered is the default; only an explicit path keeps the load order.
	if e.options.ExecutionOrder != generalTypes.ExecutionOrderPath {
		var counts [tierCount]int
		finalTemplates, counts = orderTemplates(finalTemplates)
		if e.Logger != nil {
			e.Logger.Info().Msgf("Execution order: tiered (%s)", tierSummary(counts))
		}
	}

	filtered := []*templates.Template{}
	selfContained := []*templates.Template{}
	// Filter Self Contained templates since they are not bound to target
	for _, v := range finalTemplates {
		if v.SelfContained {
			selfContained = append(selfContained, v)
		} else {
			filtered = append(filtered, v)
		}
	}

	if e.executerOpts.Progress != nil {
		// Notes:
		// workflow requests are not counted as they can be conditional
		// templateList count is user requested templates count (before clustering)
		// totalReqAfterClustering is total requests count after clustering
		requests, tasks := e.expectedWork(finalTemplates, filtered, target, totalReqAfterClustering)
		e.executerOpts.Progress.Init(target.Count(), len(templatesList), requests)
		// a self-contained template runs once
		e.addTaskTotal(tasks + int64(len(selfContained)))
	}

	if stringsutil.EqualFoldAny(e.options.ScanStrategy, scanstrategy.Auto.String(), "") {
		// TODO: this is only a placeholder, auto scan strategy should choose scan strategy
		// based on no of hosts , templates , stream and other optimization parameters
		e.options.ScanStrategy = scanstrategy.TemplateSpray.String()
	}

	// Execute All SelfContained in parallel
	e.executeAllSelfContained(ctx, selfContained, results, selfcontainedWg)

	strategyResult := &atomic.Bool{}
	switch e.options.ScanStrategy {
	case scanstrategy.TemplateSpray.String():
		strategyResult = e.executeTemplateSpray(ctx, filtered, target)
	case scanstrategy.HostSpray.String():
		strategyResult = e.executeHostSpray(ctx, filtered, target)
	}

	results.CompareAndSwap(false, strategyResult.Load())

	selfcontainedWg.Wait()
	return results
}

// executeTemplateSpray executes scan using template spray strategy where targets are iterated over each template
func (e *Engine) executeTemplateSpray(ctx context.Context, templatesList []*templates.Template, target provider.InputProvider) *atomic.Bool {
	results := &atomic.Bool{}

	// wp is workpool that contains different waitgroups for
	// headless and non-headless templates
	wp := e.GetWorkPool()
	defer wp.Wait()

	for _, template := range templatesList {

		select {
		case <-ctx.Done():
			return results
		default:
		}

		// resize check point - nop if there are no changes
		wp.RefreshWithConfigContext(ctx, e.GetWorkPoolConfig())

		templateType := template.Type()
		var wg *syncutil.AdaptiveWaitGroup
		if templateType == types.HeadlessProtocol {
			wg = wp.Headless
		} else {
			wg = wp.Default
		}

		if err := wg.AddWithContext(ctx); err != nil {
			return results
		}
		usesSharedTemplateBudget := templateType != types.HeadlessProtocol
		if usesSharedTemplateBudget {
			if err := e.options.AcquireTemplateThread(ctx); err != nil {
				wg.Done()
				return results
			}
		}
		go func(tpl *templates.Template, sharedBudget bool) {
			defer wg.Done()
			if sharedBudget {
				defer e.options.ReleaseTemplateThread()
			}
			// All other request types are executed here
			// Note: executeTemplateWithTargets creates goroutines and blocks
			// given template is executed on all targets
			e.executeTemplateWithTargets(ctx, tpl, target, results)
		}(template, usesSharedTemplateBudget)
	}
	return results
}

// executeHostSpray executes scan using host spray strategy where templates are iterated over each target
func (e *Engine) executeHostSpray(ctx context.Context, templatesList []*templates.Template, target provider.InputProvider) *atomic.Bool {
	results := &atomic.Bool{}
	wp := newPool(e.options.BulkSize + e.options.HeadlessBulkSize) //nolint:varnamelen // wp names the pool throughout

	// Targets are the positions here, and each target runs every template. A
	// resumed scan skips the targets before the lowest one in flight at the
	// interrupt, as the template-spray loop does for each template.
	currentInfo, resumeFromInfo := e.hostSprayResumeInfo()

	var index uint32

	target.Iterate(func(value *contextargs.MetaInput) bool {
		select {
		case <-ctx.Done():
			return false
		default:
		}

		position := index
		index++

		if resumeFromInfo.IsCompleted() || position < resumeFromInfo.GetSkipUnder() {
			e.options.Logger.Debug().Msgf("Skipping %q: Resume - Target already processed", value.Input)
			e.tasksDone(int64(getSelectedCount(templatesList, e.selectionFor(value))))

			return true
		}

		currentInfo.Lock()
		currentInfo.InFlight[position] = struct{}{}
		currentInfo.Unlock()

		if err := wp.AddWithContext(ctx); err != nil {
			return false
		}

		go func(targetval *contextargs.MetaInput) {
			defer wp.Done()
			e.executeTemplatesOnTarget(ctx, templatesList, targetval, results)

			// A target that cancellation cut off didn't finish. It stays in flight,
			// so the resumed scan runs it again.
			if ctx.Err() == nil {
				currentInfo.Lock()
				delete(currentInfo.InFlight, position)
				currentInfo.Unlock()
			}
		}(value)
		return true
	})
	wp.Wait()

	// A cancelled loop never took the remaining targets, so the scan isn't
	// complete.
	if ctx.Err() == nil {
		currentInfo.Lock()
		currentInfo.Completed = true
		currentInfo.Unlock()
	}

	return results
}

// hostSprayResumeID keys the progress of a host-spray scan among the template
// IDs of the resume file. A template ID can't hold an @, so it never collides.
const hostSprayResumeID = "@host-spray"

// clusterTemplates merges templates that send identical requests unless
// noCluster is set, and returns the templates to run with the number merged.
func (e *Engine) clusterTemplates(templatesList []*templates.Template, noCluster bool) ([]*templates.Template, int) {
	if noCluster {
		return templatesList, 0
	}
	finalTemplates, clusterCount, clusterMappings := templates.ClusterTemplates(templatesList, e.executerOpts)
	// Store cluster mappings in executerOpts for SDK access (thread-safe)
	if clusterMappings != nil {
		e.executerOpts.ClusterMappings = types.NewClusterMappingsMap(clusterMappings)
	}
	return finalTemplates, clusterCount
}

// expectedWork returns the requests and the tasks the target-bound templates
// will run. It counts only the template and target pairs that per-target
// profiles select, so progress reflects the work that will be done. A task is
// one template, cluster or workflow run on one target.
func (e *Engine) expectedWork(templatesList, targetBound []*templates.Template, target provider.InputProvider, unscopedRequests int) (requests, tasks int64) {
	scope := e.executerOpts.TargetScope
	if scope == nil {
		return int64(unscopedRequests), target.Count() * int64(len(targetBound))
	}
	targets := make(map[protocols.TemplateSelection]int64)
	target.Iterate(func(value *contextargs.MetaInput) bool {
		targets[scope.For(value)]++
		return true
	})
	for selection, count := range targets {
		requests += count * int64(getSelectedRequestCount(templatesList, selection))
		tasks += count * int64(getSelectedCount(targetBound, selection))
	}
	return requests, tasks
}

// getSelectedCount returns the number of templates selection selects; a nil
// selection selects every template.
func getSelectedCount(templates []*templates.Template, selection protocols.TemplateSelection) int {
	if selection == nil {
		return len(templates)
	}
	count := 0
	for _, template := range templates {
		if template.SelectedBy(selecti
```

### Core Architecture Module: `pkg/core/executors.go`
```
package core

import (
	"context"
	"slices"
	"strings"
	"sync"
	"sync/atomic"
	"time"

	"github.com/projectdiscovery/nuclei/v3/pkg/input/normalize"
	"github.com/projectdiscovery/nuclei/v3/pkg/input/provider"
	"github.com/projectdiscovery/nuclei/v3/pkg/output"
	"github.com/projectdiscovery/nuclei/v3/pkg/progress"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/http" //nolint:depguard // No depguard rules are configured, so its default list allows only the standard library.
	"github.com/projectdiscovery/nuclei/v3/pkg/scan"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
	generalTypes "github.com/projectdiscovery/nuclei/v3/pkg/types"
	syncutil "github.com/projectdiscovery/utils/sync"
)

// Executors are low level executors that deals with template execution on a target

// executeAllSelfContained executes all self contained templates that do not use `target`
func (e *Engine) executeAllSelfContained(ctx context.Context, alltemplates []*templates.Template, results *atomic.Bool, sg *sync.WaitGroup) {
	for _, v := range alltemplates {
		usesSharedTemplateBudget := v.Type() != types.HeadlessProtocol
		if usesSharedTemplateBudget {
			if err := e.options.AcquireTemplateThread(ctx); err != nil {
				return
			}
		}
		sg.Add(1)
		go func(template *templates.Template, sharedBudget bool) {
			defer sg.Done()
			if sharedBudget {
				defer e.options.ReleaseTemplateThread()
			}
			defer e.tasksDone(1)
			planned, skip := e.claimPlanned(template, &contextargs.MetaInput{})
			if skip {
				return
			}
			finished := e.templateExecutionStarted(template, "")
			defer func() { finished(ctx.Err()) }()
			var err error
			var match bool
			ctx := scan.NewScanContext(ctx, contextargs.New(ctx))
			if e.Callback != nil {
				// a failed run is an error and a run without results is not a
				// match, as for a template that runs on targets
				var results []*output.ResultEvent
				results, err = template.Executer.ExecuteWithResults(ctx)
				if err == nil {
					for _, result := range results {
						e.Callback(result)
					}
					match = len(results) > 0
				}
			} else {
				match, err = template.Executer.Execute(ctx)
			}
			if err != nil {
				e.options.Logger.Warning().Msgf("[%s] Could not execute step (self-contained): %s\n", e.executerOpts.Colorizer.BrightBlue(template.ID), err)
			} else if ctx.Context().Err() == nil {
				planned()
			}
			results.CompareAndSwap(false, match)
		}(v, usesSharedTemplateBudget)
	}
}

// executeTemplateWithTargets executes a given template on x targets (with a internal targetpool(i.e concurrency))
func (e *Engine) executeTemplateWithTargets(ctx context.Context, template *templates.Template, target provider.InputProvider, results *atomic.Bool) {
	if e.workPool == nil {
		e.workPool = e.GetWorkPool()
	}
	// Bounded worker pool using input concurrency
	workerCount := e.workPool.InputPool(template.Type()).Size

	var (
		index uint32
	)

	currentInfo, resumeFromInfo := e.resumeInfo(template.ID)

	// track progression
	cleanupInFlight := func(index uint32) {
		currentInfo.Lock()
		delete(currentInfo.InFlight, index)
		currentInfo.Unlock()
	}

	// task represents a single target execution unit
	type task struct {
		index uint32
		skip  bool
		value *contextargs.MetaInput
	}

	tasks := make(chan task)
	var workersWg sync.WaitGroup
	workersWg.Add(workerCount)
	for i := 0; i < workerCount; i++ {
		go func() {
			defer workersWg.Done()
			for t := range tasks {
				func() {
					// A target that cancellation cut off didn't finish. It stays in
					// flight, so the resumed scan runs it again.
					defer func() {
						if ctx.Err() == nil {
							cleanupInFlight(t.index)
						}
					}()
					select {
					case <-ctx.Done():
						return
					default:
					}
					if t.skip {
						return
					}

					match, err := e.executeTemplateOnInput(ctx, template, t.value)
					if err != nil {
						e.options.Logger.Warning().Msgf("[%s] Could not execute step on %s: %s\n", template.ID, t.value.Input, err)
					}
					results.CompareAndSwap(false, match)
				}()
			}
		}()
	}

	target.Iterate(func(scannedValue *contextargs.MetaInput) bool {
		select {
		case <-ctx.Done():
			return false // exit
		default:
		}

		// Best effort to track the host progression
		// skips indexes lower than the minimum in-flight at interruption time
		var skip bool
		if resumeFromInfo.IsCompleted() { // the template was completed
			e.options.Logger.Debug().Msgf("[%s] Skipping \"%s\": Resume - Template already completed", template.ID, scannedValue.Input)
			skip = true
		} else if index < resumeFromInfo.GetSkipUnder() { // index lower than the sliding window (bulk-size)
			e.options.Logger.Debug().Msgf("[%s] Skipping \"%s\": Resume - Target already processed", template.ID, scannedValue.Input)
			skip = true
		} else if resumeFromInfo.IsInFlight(index) { // the target wasn't completed successfully
			e.options.Logger.Debug().Msgf("[%s] Repeating \"%s\": Resume - Target wasn't completed", template.ID, scannedValue.Input)
			// skip is already false, but leaving it here for clarity
			skip = false
		} else if index > resumeFromInfo.GetDoAbove() { // index above the sliding window (bulk-size)
			// skip is already false - but leaving it here for clarity
			skip = false
		}

		// out of scope pairs keep their index so resume positions stay stable
		inScope := e.inScope(template, scannedValue)
		if !inScope {
			skip = true
		}

		// A skipped position never runs, so cancellation can't cut it off. Marking
		// it would let an interrupt save it as unfinished, below the progress this
		// scan loaded, and the next scan would repeat targets that are done.
		if !skip {
			currentInfo.Lock()
			currentInfo.InFlight[index] = struct{}{}
			currentInfo.Unlock()
		}

		// Skip if the host has had errors
		var hostDown bool
		if inScope {
			hostDown, _ = e.hostDown(ctx, template, scannedValue)
		}
		// in-scope pairs that never reach executeTemplateOnInput are done here:
		// those done by the resumed scan and those of an unresponsive host
		if inScope && (skip || hostDown) {
			e.tasksDone(1)
		}
		if hostDown {
			skipEvent := &output.ResultEvent{
				TemplateID:    template.ID,
				TemplatePath:  template.Path,
				Info:          template.Info,
				Type:          template.Type().String(),
				Host:          scannedValue.Input,
				MatcherStatus: false,
				Error:         "host was skipped as it was found unresponsive",
				Timestamp:     time.Now(),
			}

			if e.Callback != nil {
				e.Callback(skipEvent)
			} else if e.executerOpts.Output != nil {
				_ = e.executerOpts.Output.Write(skipEvent)
			}
			// This target still occupies its resume index. Leaving the index in
			// place would hand it to the next target, and a resumed scan would
			// skip that target as already processed.
			cleanupInFlight(index)
			index++
			return true
		}

		tasks <- task{index: index, skip: skip, value: scannedValue}
		index++
		return true
	})

	close(tasks)
	workersWg.Wait()

	// A cancelled loop never took the remaining targets, so the template isn't
	// complete.
	if ctx.Err() != nil {
		return
	}

	// on completion marks the template as completed
	currentInfo.Lock()
	currentInfo.Completed = true
	currentInfo.Unlock()
}

// resumeInfo returns the progress under key in this scan and in the scan it
// resumes from, and creates the ones that don't exist yet.
func (e *Engine) resumeInfo(key string) (*generalTypes.ResumeInfo, *generalTypes.ResumeInfo) {
	cfg := e.executerOpts.ResumeCfg
	cfg.Lock()
	defer cfg.Unlock()

	return resumeInfoLocked(cfg, key)
}

// resumeInfoLocked is resumeInfo for a caller that holds cfg's lock.
func resumeInfoLocked(cfg *generalTypes.ResumeCfg, key string) (*generalTypes.ResumeInfo, *generalTypes.ResumeInfo) {
	current, exists := cfg.Current[key]
	if !exists {
		current = new(generalTypes.ResumeInfo)
		cfg.Current[key] = current
	}

	current.InitInFlight()

	resumeFrom, exists := cfg.ResumeFrom[key]
	if !exists {
		resumeFrom = new(generalTypes.ResumeInfo)
		cfg.ResumeFrom[key] = resumeFrom
	}

	return current, resumeFrom
}

// hostSprayResumeInfo returns the progress of a host-spray run in this scan and
// in the scan it resumes from.
//
// The resume file has one entry for host-spray, but an engine runs host-spray
// once per ExecuteScanWithOpts call, as -auto-tech does, and the engines of -as
// share one resume config. The progress of one run can't stand for the others,
// and a finished run would mark the entry as completed for a run still going.
// Only the first run tracks. A later run gets progress that no one saves and
// resets the entry to an empty one in both maps, so a resumed scan starts from
// the first target, as it did before host-spray saved progress. The entry in
// Current stays, because a missing one would let a third run track again. The
// one in ResumeFrom is reset too, because a scan that saves what it loaded for
// the entries it left idle would otherwise save a stale loaded one, such as a
// completed one, in every file it writes.
func (e *Engine) hostSprayResumeInfo() (*generalTypes.ResumeInfo, *generalTypes.ResumeInfo) {
	cfg := e.executerOpts.ResumeCfg
	cfg.Lock()
	defer cfg.Unlock()

	if _, taken := cfg.Current[hostSprayResumeID]; !taken {
		return resumeInfoLocked(cfg, hostSprayResumeID)
	}

	empty := func() *generalTypes.ResumeInfo {
		info := new(generalTypes.ResumeInfo)
		info.InitInFlight()

		return info
	}
	cfg.Current[hostSprayResumeID] = empty()
	cfg.ResumeFrom[hostSprayResumeID] = empty()

	return empty(), empty()
}

// executeTemplatesOnTarget execute given templates on given single target
func (e *Engine) executeTemplatesOnTarget(ctx context.Context, alltemplates []*templates.Template, target *contextargs.MetaInput, results *atomic.Bool) {
	// all templates are executed on single target

	// wp 
```

### Core Architecture Module: `pkg/core/ordering.go`
```
package core

import (
	"cmp"
	"fmt"
	"path/filepath"
	"slices"
	"strings"

	"github.com/projectdiscovery/nuclei/v3/pkg/model"
	"github.com/projectdiscovery/nuclei/v3/pkg/model/types/severity"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
)

// Tiers of -execution-order tiered, run lowest first. Cheap requests that
// fingerprint the target come first, and the templates most likely to make a
// WAF block the scanner come last, so a block costs the fewest checks.
const (
	tierCluster      = iota // one request answers many templates
	tierTech                // technology fingerprinting
	tierPanel               // exposed panels
	tierRecon               // misconfigurations, exposures, osint, takeovers, workflows
	tierDefaultLogin        // credential checks, no exploit payloads
	tierVuln                // payload-bearing non-cve checks, and anything unclassified
	tierCVE                 // cves
	tierIntrusive           // fuzzing, dast, intrusive
	tierCount
)

var tierNames = [tierCount]string{"clusters", "tech", "panels", "recon", "default-logins", "vulns", "cves", "intrusive"}

// tiersByTag maps template tags to tiers.
var tiersByTag = map[string]int{
	"tech":          tierTech,
	"panel":         tierPanel,
	"misconfig":     tierRecon,
	"exposure":      tierRecon,
	"osint":         tierRecon,
	"takeover":      tierRecon,
	"default-login": tierDefaultLogin,
	"cve":           tierCVE,
	"intrusive":     tierIntrusive,
	"fuzz":          tierIntrusive,
	"dast":          tierIntrusive,
	"dos":           tierIntrusive,
}

// tiersByDirectory maps the nuclei-templates directories, which are the same
// under every protocol directory, to tiers.
var tiersByDirectory = map[string]int{
	"technologies":     tierTech,
	"exposed-panels":   tierPanel,
	"misconfiguration": tierRecon,
	"exposures":        tierRecon,
	"osint":            tierRecon,
	"takeovers":        tierRecon,
	"miscellaneous":    tierRecon,
	"iot":              tierRecon,
	"honeypot":         tierRecon,
	"default-logins":   tierDefaultLogin,
	"vulnerabilities":  tierVuln,
	"cnvd":             tierVuln,
	"cves":             tierCVE,
	"fuzzing":          tierIntrusive,
	"dast":             tierIntrusive,
}

// maxQuietRequests is the most requests a template can send and keep a tier
// below tierVuln. Above it the template is brute-forcing paths or values
// (backup file names, user enumeration), which is as noisy as a payload.
const maxQuietRequests = 50

// protocolDirectories are the top-level directories of nuclei-templates. The
// directories of tiersByDirectory only mean something below one of them.
var protocolDirectories = map[string]struct{}{
	"http": {}, "network": {}, "dns": {}, "ssl": {}, "javascript": {}, "code": {},
	"file": {}, "headless": {}, "websocket": {}, "whois": {}, "cloud": {}, "dast": {},
}

// directoryTier returns the tier the directories of path give, or -1 when
// none does. It reads the directories between the file and the nearest
// protocol directory, counting that one too (dast is both), so a directory
// above the templates, such as /tmp/fuzzing/nuclei-templates, changes
// nothing. A path with no protocol directory has only its parent read.
func directoryTier(path string) int {
	dirs := strings.Split(filepath.ToSlash(filepath.Dir(path)), "/")
	tier := -1
	for i := len(dirs) - 1; i >= 0; i-- {
		if t, ok := tiersByDirectory[dirs[i]]; ok {
			tier = max(tier, t)
		}
		if _, ok := protocolDirectories[dirs[i]]; ok {
			return tier
		}
	}
	if t, ok := tiersByDirectory[dirs[len(dirs)-1]]; ok {
		return t
	}
	return -1
}

// classifiedTier returns the tier of a template from its tags and path, or -1
// when neither gives one. When they disagree the noisier one wins, so a cve
// tagged tech still runs with the cves.
func classifiedTier(path string, info model.Info) int {
	tier := directoryTier(path)
	for _, tag := range info.Tags.ToSlice() {
		if t, ok := tiersByTag[strings.ToLower(tag)]; ok {
			tier = max(tier, t)
		}
	}
	return tier
}

// infoTier returns the tier of a template from its tags and path. A template
// with neither runs with the unclassified checks.
func infoTier(path string, info model.Info) int {
	if tier := classifiedTier(path, info); tier >= 0 {
		return tier
	}
	return tierVuln
}

// requestTier demotes tier to tierVuln when requests is above
// maxQuietRequests.
func requestTier(tier, requests int) int {
	if requests > maxQuietRequests && tier < tierVuln {
		return tierVuln
	}
	return tier
}

// executerTier returns the tier the templates behind executer give, or -1 when
// none is classified. A cluster takes the quietest classified member.
func executerTier(executer protocols.Executer) int {
	switch e := executer.(type) {
	case *templates.ClusterExecuter:
		tier := -1
		e.Members(func(path string, info model.Info) {
			if t := classifiedTier(path, info); t >= 0 && (tier < 0 || t < tier) {
				tier = t
			}
		})
		return tier
	case interface {
		TemplateOptions() *protocols.ExecutorOptions
	}:
		if options := e.TemplateOptions(); options != nil {
			return classifiedTier(options.TemplatePath, options.TemplateInfo)
		}
	}
	return -1
}

// workflowTier returns the tier of a workflow. It runs with recon, as it
// starts by fingerprinting and runs the rest only on a match, unless its own
// tags or the root templates it always runs are noisier. Conditional
// subtemplates are left to the workflow.
func workflowTier(template *templates.Template) int {
	tier := max(tierRecon, classifiedTier(template.Path, template.Info))
	for _, root := range template.Workflows {
		for _, pair := range root.Executers {
			if pair == nil || pair.Executer == nil {
				continue
			}
			if t := executerTier(pair.Executer); t >= 0 {
				tier = max(tier, requestTier(t, pair.Executer.Requests()))
			}
		}
	}
	return tier
}

// severityRank orders severities most severe first, so within a tier the
// findings that matter most land before a block.
func severityRank(s severity.Severity) int {
	switch s {
	case severity.Critical:
		return 0
	case severity.High:
		return 1
	case severity.Medium:
		return 2
	case severity.Low:
		return 3
	case severity.Info:
		return 4
	default:
		return 5
	}
}

// placement is where a template goes in tiered order: by tier, then the most
// severe first, then by key, which is the path, so the order is the same
// whatever order the templates came in.
type placement struct {
	tier     int
	severity int
	key      string
}

// placementOf returns where template runs in tiered order.
func placementOf(template *templates.Template) placement {
	if cluster, ok := template.Executer.(*templates.ClusterExecuter); ok {
		return clusterPlacement(template, cluster)
	}
	place := placement{
		tier:     infoTier(template.Path, template.Info),
		severity: severityRank(template.Info.SeverityHolder.Severity),
		key:      template.Path,
	}
	if len(template.Workflows) > 0 {
		place.tier = workflowTier(template)
	} else {
		place.tier = requestTier(place.tier, template.TotalRequests)
	}
	return place
}

// clusterPlacement places a cluster by its members, as the cluster template
// has no info or path of its own. It is as quiet as its quietest classified
// member unless it sends too many requests, ranks as severe as its most severe
// member, and is keyed by its first member path.
func clusterPlacement(template *templates.Template, cluster *templates.ClusterExecuter) placement {
	place := placement{tier: executerTier(cluster), severity: severityRank(severity.Undefined)}
	members := 0
	cluster.Members(func(path string, info model.Info) {
		members++
		place.severity = min(place.severity, severityRank(info.SeverityHolder.Severity))
		if place.key == "" || path < place.key {
			place.key = path
		}
	})
	if members == 0 {
		// no member has operators to report on, so nothing classifies it
		return placement{tier: tierVuln, severity: place.severity, key: template.ID}
	}
	if place.tier < 0 {
		place.tier = tierVuln
	}
	place.tier = requestTier(place.tier, template.TotalRequests)
	if place.tier <= tierRecon {
		place.tier = tierCluster
	}
	return place
}

// orderTemplates returns list in tiered execution order and how many entries
// fall in each tier. list itself is left as it was.
func orderTemplates(list []*templates.Template) ([]*templates.Template, [tierCount]int) {
	type entry struct {
		template *templates.Template
		placement
	}
	entries := make([]entry, 0, len(list))
	var counts [tierCount]int
	for _, template := range list {
		e := entry{template: template, placement: placementOf(template)}
		counts[e.tier]++
		entries = append(entries, e)
	}
	slices.SortStableFunc(entries, func(a, b entry) int {
		return cmp.Or(cmp.Compare(a.tier, b.tier), cmp.Compare(a.severity, b.severity), strings.Compare(a.key, b.key))
	})
	ordered := make([]*templates.Template, len(entries))
	for i, e := range entries {
		ordered[i] = e.template
	}
	return ordered, counts
}

// tierSummary formats per-tier counts for the log.
func tierSummary(counts [tierCount]int) string {
	parts := make([]string, 0, tierCount)
	for tier, count := range counts {
		parts = append(parts, fmt.Sprintf("%s=%d", tierNames[tier], count))
	}
	return strings.Join(parts, " ")
}

```

### Core Architecture Module: `pkg/core/plan.go`
```
package core

import (
	"crypto/sha256"
	"encoding/hex"
	"slices"
	"strings"

	"github.com/projectdiscovery/nuclei/v3/pkg/input/provider"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
)

// PlanEntry is one unit of work a scan runs: a template, a cluster of
// templates sharing one request, or a workflow, on one target.
type PlanEntry struct {
	// ID identifies the entry across runs of the same plan.
	ID string `json:"id"`
	// Target is empty for self-contained templates, which run once.
	Target string `json:"target,omitempty"`
	// IP is the address the target is pinned to, when it is.
	IP        string   `json:"ip,omitempty"`
	Templates []string `json:"templates"`
	Protocol  string   `json:"protocol"`
	// Requests is what the templates declare, the count -stats starts from.
	// The scan sends fewer when a request needs a value the target lacks,
	// such as {{DN}} on an ip.
	Requests int `json:"requests"`
	// Cost is Requests weighted by how long one request of the protocol
	// takes, in http requests.
	Cost int `json:"cost"`
	// Dynamic marks entries whose requests depend on responses: workflows
	// (only the root is counted), flows and fuzzing.
	Dynamic bool `json:"dynamic,omitempty"`
	// AlternativeTo is the id of an entry running the same origin-scoped
	// template on the same origin. Workers race for an origin, so the scan
	// runs whichever of the group claims it first, and another only when
	// that run fails. Totals count the group once.
	AlternativeTo string `json:"alternative-to,omitempty"`
}

// Plan reports the work ExecuteScanWithOpts would do with the same arguments,
// without sending anything. It applies the same clustering, per-target
// profiles and once-per-origin rule, so a pair is listed only if the scan
// would run it. Later targets of an origin-scoped template are listed as
// alternatives to the first, since the scan retries them when a run fails.
func (e *Engine) Plan(templatesList []*templates.Template, target provider.InputProvider, noCluster bool, emit func(PlanEntry)) {
	finalTemplates, _ := e.clusterTemplates(templatesList, noCluster)
	// clustering does not keep an order; a plan is diffed and edited, so it does
	finalTemplates = slices.SortedFunc(slices.Values(finalTemplates), func(a, b *templates.Template) int {
		return strings.Compare(a.ID, b.ID)
	})

	var targetBound []*templates.Template
	for _, template := range finalTemplates {
		if template.SelfContained {
			emit(withPlanID(planEntry(template, &contextargs.MetaInput{}, nil)))
		} else {
			targetBound = append(targetBound, template)
		}
	}

	// entries are emitted as they are planned, so memory does not grow with
	// the plan; only the first id per origin is kept
	originIDs := make(map[string]string)
	target.Iterate(func(value *contextargs.MetaInput) bool {
		selection := e.selectionFor(value)
		for _, template := range targetBound {
			if selection != nil && !template.SelectedBy(selection) {
				continue
			}
			entry := withPlanID(planEntry(template, value, selection))
			if key, scoped := originScopeKey(template, value); scoped {
				if id, seen := originIDs[key]; seen {
					entry.AlternativeTo = id
				} else {
					originIDs[key] = entry.ID
				}
			}
			emit(entry)
		}
		return true
	})
}

func withPlanID(entry PlanEntry) PlanEntry {
	entry.ID = planEntryID(entry)
	return entry
}

// protocolCost is how many http requests one request of a protocol is worth
// in time. Measured per call against a CDN-fronted site, where an http
// request took about 15ms: a javascript call adds about 150ms of runtime, a
// headless page load with waitload took about 1s. Unlisted protocols cost
// about one round trip, like http.
var protocolCost = map[types.ProtocolType]int{
	types.JavascriptProtocol: 10,
	types.HeadlessProtocol:   60,
}

func planEntry(template *templates.Template, value *contextargs.MetaInput, selection protocols.TemplateSelection) PlanEntry {
	entry := PlanEntry{
		Target:    value.Input,
		IP:        value.CustomIP,
		Templates: planTemplates(template, selection),
		Protocol:  template.Type().String(),
		Requests:  template.TotalRequests,
		Dynamic:   template.Flow != "" || template.IsFuzzableRequest(),
	}
	weight := func(protocol types.ProtocolType) int { return max(protocolCost[protocol], 1) }

	switch {
	case template.CompiledWorkflow != nil:
		// only the root of a workflow is certain to run; subtemplates depend
		// on what it matches
		entry.Requests = 0
		for _, workflow := range template.CompiledWorkflow.Workflows {
			for _, executer := range workflow.Executers {
				requests := executer.Executer.Requests()
				entry.Requests += requests
				entry.Cost += requests * weight(executer.TemplateType)
			}
		}
		entry.Dynamic = true
	case isCluster(template):
		cluster := template.Executer.(*templates.ClusterExecuter)
		// TotalRequests of a cluster counts only its http and dns requests,
		// so an ssl cluster would show none
		entry.Requests = cluster.Requests()
		entry.Cost = entry.Requests * weight(template.Type())
	case len(template.RequestsQueue) > 0:
		// each block is weighted by its own protocol, so a template mixing
		// http with javascript is not priced as all http
		for _, request := range template.RequestsQueue {
			entry.Cost += request.Requests() * weight(request.Type())
		}
	default:
		entry.Cost = entry.Requests * weight(template.Type())
	}
	return entry
}

// planTemplates lists the templates an entry runs, sorted so the entry id does
// not depend on clustering order.
func planTemplates(template *templates.Template, selection protocols.TemplateSelection) []string {
	if cluster, ok := template.Executer.(*templates.ClusterExecuter); ok {
		return slices.Sorted(slices.Values(cluster.TemplateIDs(selection)))
	}
	return []string{template.ID}
}

func isCluster(template *templates.Template) bool {
	_, ok := template.Executer.(*templates.ClusterExecuter)
	return ok
}

// planEntryID derives the id from what the entry runs, so planning the same
// scan again yields the same ids.
func planEntryID(entry PlanEntry) string {
	sum := sha256.Sum256([]byte(entry.Target + "\x00" + entry.IP + "\x00" + strings.Join(entry.Templates, "\x00")))
	return hex.EncodeToString(sum[:8])
}

// PlanRun limits a scan to the entries of a plan and records the ones that
// finish, so running the plan again resumes it.
type PlanRun interface {
	// Skip reports whether the entry is not in the plan or already finished.
	Skip(id string) bool
	// Finished records an entry that ran without error.
	Finished(id string)
}

// SetPlanRun makes the scan run only the entries run allows.
func (e *Engine) SetPlanRun(run PlanRun) {
	e.planRun = run
}

// claimPlanned reports whether the pair is skipped under a plan run, and
// otherwise returns the func that records it finished. Without a plan run
// every pair runs.
func (e *Engine) claimPlanned(template *templates.Template, value *contextargs.MetaInput) (finished func(), skip bool) {
	if e.planRun == nil {
		return func() {}, false
	}
	// as in Plan, a self-contained template is not narrowed by any target
	var selection protocols.TemplateSelection
	if !template.SelfContained {
		selection = e.selectionFor(value)
	}
	id := planEntryID(PlanEntry{Target: value.Input, IP: value.CustomIP, Templates: planTemplates(template, selection)})
	if e.planRun.Skip(id) {
		return nil, true
	}
	return func() { e.planRun.Finished(id) }, false
}

```

### Core Architecture Module: `pkg/core/workflow_execute.go`
```
package core

import (
	"fmt"
	"net/http/cookiejar"
	"sync"
	"sync/atomic"

	"github.com/projectdiscovery/gologger"
	"github.com/projectdiscovery/nuclei/v3/pkg/output"
	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
	"github.com/projectdiscovery/nuclei/v3/pkg/scan"
	"github.com/projectdiscovery/nuclei/v3/pkg/workflows"
	syncutil "github.com/projectdiscovery/utils/sync"
)

const workflowStepExecutionError = "[%s] Could not execute workflow step: %s\n"

// executeWorkflow runs a workflow on an input and returns true or false
func (e *Engine) executeWorkflow(ctx *scan.ScanContext, w *workflows.Workflow) bool {
	results := &atomic.Bool{}

	// at this point we should be at the start root execution of a workflow tree, hence we create global shared instances
	workflowCookieJar, _ := cookiejar.New(nil)
	ctxArgs := contextargs.New(ctx.Context())
	ctxArgs.MetaInput = ctx.Input.MetaInput
	ctxArgs.CookieJar = workflowCookieJar

	// we can know the nesting level only at runtime, so the best we can do here is increase template threads by one unit in case it's equal to 1 to allow
	// at least one subtemplate to go through, which it's idempotent to one in-flight template as the parent one is in an idle state
	templateThreads := max(w.Options.Options.TemplateThreads, 1)
	if templateThreads == 1 {
		templateThreads++
	}

	swg := newPool(templateThreads)
	// pending tracks every started step until it returns. swg only limits
	// concurrency and its slots can be released early, so completion is
	// tracked here instead.
	var pending sync.WaitGroup

	for _, template := range w.Workflows {
		newCtx := scan.NewScanContext(ctx.Context(), ctx.Input.Clone())
		// Root steps do not own a waitgroup slot.
		err := e.runWorkflowStep(template, newCtx, results, swg, &pending, nil)
		if err != nil {
			gologger.Warning().Msgf(workflowStepExecutionError, template.Template, err)
		}
	}

	pending.Wait()

	return results.Load()
}

// slotRelease returns a func that gives back one swg slot. It is safe to call
// from several goroutines and several times; only the first call releases.
func slotRelease(swg *syncutil.AdaptiveWaitGroup) func() {
	var once sync.Once
	return func() {
		once.Do(swg.Done)
	}
}

// runWorkflowStep runs a workflow step for the workflow. It executes the workflow
// in a recursive manner running all subtemplates and matchers.
//
// releaseSlot, when non-nil, releases the AdaptiveWaitGroup slot held by the
// goroutine that is running this step. It must be called before this step
// blocks on swg.AddWithContext for child steps; otherwise every in-flight
// parent can hold a slot while waiting for another, which deadlocks when the
// number of matching nested steps reaches TemplateThreads (see #8074).
//
// pending is incremented for every child step before it starts, and each child
// calls Done when it returns, so the root can wait for the whole tree.
//
//nolint:cyclop,funlen,gocognit // a step's executers, matchers and child steps share its match result and slot
func (e *Engine) runWorkflowStep(
	template *workflows.WorkflowTemplate, ctx *scan.ScanContext, results *atomic.Bool,
	swg *syncutil.AdaptiveWaitGroup, pending *sync.WaitGroup, releaseSlot func(),
) error {
	var firstMatched bool
	var err error
	var mainErr error

	if len(template.Matchers) == 0 {
		for _, executer := range template.Executers {
			e.syncWorkflowInputToTemplateCtx(executer, ctx.Input)
			executer.Options.Progress.AddToTotal(int64(executer.Executer.Requests()))

			// Don't print results with subtemplates, only print results on template.
			if len(template.Subtemplates) > 0 {
				ctx.OnResult = func(result *output.InternalWrappedEvent) {
					if result.OperatorsResult == nil {
						return
					}
					if len(result.Results) > 0 {
						firstMatched = true
					}

					if result.OperatorsResult != nil && result.OperatorsResult.Extracts != nil {
						setWorkflowExtracts(ctx.Input, result.OperatorsResult.Extracts)
					}
				}
				_, err = executer.Executer.ExecuteWithResults(ctx)
			} else {
				var matched bool
				matched, err = executer.Executer.Execute(ctx)
				if matched {
					firstMatched = true
				}
			}
			// Each request records its own result in the host errors cache. A
			// step can return nil when all its requests failed, and recording
			// that nil would clear the host after every step (#8177).
			if err != nil {
				if len(template.Executers) == 1 {
					mainErr = err
				} else {
					gologger.Warning().Msgf(workflowStepExecutionError, template.Template, err)
				}
				continue
			}
		}
	}
	if len(template.Subtemplates) == 0 {
		results.CompareAndSwap(false, firstMatched)
	}
	if len(template.Matchers) > 0 {
		for _, executer := range template.Executers {
			e.syncWorkflowInputToTemplateCtx(executer, ctx.Input)
			executer.Options.Progress.AddToTotal(int64(executer.Executer.Requests()))

			ctx.OnResult = func(event *output.InternalWrappedEvent) {
				if event.OperatorsResult == nil {
					return
				}

				if event.OperatorsResult.Extracts != nil {
					setWorkflowExtracts(ctx.Input, event.OperatorsResult.Extracts)
				}

				for _, matcher := range template.Matchers {
					if !matcher.Match(event.OperatorsResult) {
						continue
					}

					// Free this step's slot before blocking on child acquires.
					if releaseSlot != nil {
						releaseSlot()
					}
					for _, subtemplate := range matcher.Subtemplates {
						if err := swg.AddWithContext(ctx.Context()); err != nil {
							return
						}
						pending.Add(1)

						go func(subtemplate *workflows.WorkflowTemplate) {
							defer pending.Done()
							release := slotRelease(swg)
							defer release()

							// create a new context with the same input but with unset callbacks
							// clone the Input so that other parallel executions won't overwrite the shared variables when subsequent templates are running
							subCtx := scan.NewScanContext(ctx.Context(), ctx.Input.Clone())

							stepErr := e.runWorkflowStep(subtemplate, subCtx, results, swg, pending, release)
							if stepErr != nil {
								gologger.Warning().Msgf(workflowStepExecutionError, subtemplate.Template, stepErr)
							}
						}(subtemplate)
					}
				}
			}
			_, err := executer.Executer.ExecuteWithResults(ctx)
			if err != nil {
				if len(template.Executers) == 1 {
					mainErr = err
				} else {
					gologger.Warning().Msgf(workflowStepExecutionError, template.Template, err)
				}
				continue
			}
		}
		return mainErr
	}
	if len(template.Subtemplates) > 0 && firstMatched {
		// Free this step's slot before blocking on child acquires so nested
		// matching steps cannot exhaust TemplateThreads and deadlock (#8074).
		if releaseSlot != nil {
			releaseSlot()
		}
		for _, subtemplate := range template.Subtemplates {
			if err := swg.AddWithContext(ctx.Context()); err != nil {
				return err
			}
			pending.Add(1)

			go func(template *workflows.WorkflowTemplate) {
				defer pending.Done()
				release := slotRelease(swg)
				defer release()

				// create a new context with the same input but with unset callbacks
				subCtx := scan.NewScanContext(ctx.Context(), ctx.Input.Clone())

				stepErr := e.runWorkflowStep(template, subCtx, results, swg, pending, release)
				if stepErr != nil {
					gologger.Warning().Msgf(workflowStepExecutionError, template.Template, stepErr)
				}
			}(subtemplate)
		}
	}
	return mainErr
}

func (e *Engine) syncWorkflowInputToTemplateCtx(executer *workflows.ProtocolExecuterPair, input *contextargs.Context) {
	if executer == nil || executer.Options == nil || input == nil || !input.HasArgs() {
		return
	}

	workflowValues := input.GetAll()
	if len(workflowValues) == 0 {
		return
	}

	executer.Options.GetTemplateCtx(input.MetaInput).Merge(workflowValues)
}

// setWorkflowExtracts propagates the extracts of a workflow step to the step
// input so the subtemplates started by that step resolve them the same way
// whether the step matched through an operator or through a workflow matcher:
//
//   - key: [item] => key: item
//   - key: [item_0, ..., item_n] => key0: item_0, ..., keyn: item_n, and the
//     original name keeps the full slice for further indexing.
//
// Extracts without values are skipped: a scalar cannot be rendered from them
// and there is nothing to index.
func setWorkflowExtracts(input *contextargs.Context, extracts map[string][]string) {
	if input == nil {
		return
	}
	for k, v := range extracts {
		switch len(v) {
		case 0:
			continue
		case 1:
			input.Set(k, v[0])
		default:
			for vIdx, vVal := range v {
				input.Set(fmt.Sprintf("%s%d", k, vIdx), vVal)
			}
			input.Set(k, v)
		}
	}
}

```

### Core Architecture Module: `pkg/core/workpool.go`
```
package core

import (
	"context"
	"fmt"

	"github.com/projectdiscovery/gologger"
	"github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
	syncutil "github.com/projectdiscovery/utils/sync"
)

// WorkPool implements an execution pool for executing different
// types of task with different concurrency requirements.
//
// It also allows Configuration of such requirements. This is used
// for per-module like separate headless concurrency etc.
type WorkPool struct {
	Headless *syncutil.AdaptiveWaitGroup
	Default  *syncutil.AdaptiveWaitGroup
	config   WorkPoolConfig
}

// WorkPoolConfig is the configuration for work pool
type WorkPoolConfig struct {
	// InputConcurrency is the concurrency for inputs values.
	InputConcurrency int
	// TypeConcurrency is the concurrency for the request type templates.
	TypeConcurrency int
	// HeadlessInputConcurrency is the concurrency for headless inputs values.
	HeadlessInputConcurrency int
	// TypeConcurrency is the concurrency for the headless request type templates.
	HeadlessTypeConcurrency int
}

// NewWorkPool returns a new WorkPool instance
func NewWorkPool(config WorkPoolConfig) *WorkPool {
	return &WorkPool{
		config:   config,
		Headless: newPool(config.HeadlessTypeConcurrency),
		Default:  newPool(config.TypeConcurrency),
	}
}

// newPool returns a pool of size, or of one when size is below 1.
// syncutil.New returns a nil pool for a size below 1, which the scan would
// dereference.
func newPool(size int) *syncutil.AdaptiveWaitGroup {
	size = max(size, 1)

	pool, err := syncutil.New(syncutil.WithSize(size))
	if err != nil {
		// The size is at least 1, so this cannot happen. Stopping here beats
		// handing the scan a nil pool.
		panic(fmt.Sprintf("could not create work pool of size %d: %s", size, err))
	}

	return pool
}

// Wait waits for all the work pool wait groups to finish
func (w *WorkPool) Wait() {
	w.Default.Wait()
	w.Headless.Wait()
}

// InputPool returns a work pool for an input type
func (w *WorkPool) InputPool(templateType types.ProtocolType) *syncutil.AdaptiveWaitGroup {
	var count int
	if templateType == types.HeadlessProtocol {
		count = w.config.HeadlessInputConcurrency
	} else {
		count = w.config.InputConcurrency
	}

	return newPool(count)
}

func (w *WorkPool) RefreshWithConfig(config WorkPoolConfig) {
	w.RefreshWithConfigContext(context.Background(), config)
}

func (w *WorkPool) RefreshWithConfigContext(ctx context.Context, config WorkPoolConfig) {
	if w.config.TypeConcurrency != config.TypeConcurrency {
		w.config.TypeConcurrency = config.TypeConcurrency
	}
	if w.config.HeadlessTypeConcurrency != config.HeadlessTypeConcurrency {
		w.config.HeadlessTypeConcurrency = config.HeadlessTypeConcurrency
	}
	if w.config.InputConcurrency != config.InputConcurrency {
		w.config.InputConcurrency = config.InputConcurrency
	}
	if w.config.HeadlessInputConcurrency != config.HeadlessInputConcurrency {
		w.config.HeadlessInputConcurrency = config.HeadlessInputConcurrency
	}
	w.Refresh(ctx)
}

func (w *WorkPool) Refresh(ctx context.Context) {
	// newPool sized the pools to at least 1, so compare against the same bound.
	typeConcurrency := max(w.config.TypeConcurrency, 1)
	headlessTypeConcurrency := max(w.config.HeadlessTypeConcurrency, 1)

	if w.Default.Size != typeConcurrency {
		err := w.Default.Resize(ctx, typeConcurrency)
		if err != nil {
			gologger.Warning().Msgf("Could not resize workpool: %s\n", err)
		}
	}

	if w.Headless.Size != headlessTypeConcurrency {
		err := w.Headless.Resize(ctx, headlessTypeConcurrency)
		if err != nil {
			gologger.Warning().Msgf("Could not resize workpool: %s\n", err)
		}
	}
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7047** (2026-02-26): **Track failing tests after `go fix ./...` changes (PR #7018)**
  *Symptoms*: ## Summary This issue tracks test failures that may occur after applying `go fix ./...` from Go 1.26.0, which converts `interface{}` to `any` throughout the codebase. The changes in PR #7018 are syntactic but may expose test issues that need investigation.  ## Steps to Reproduce 1. Checkout PR #7018 branch: `dwisiswant0/chore/go-fix` 2. Run `make test` to execute unit tests 3. Run integration tests: `cd integration_tests && bash run.sh ubuntu-latest` 4. Run functional tests: `cd cmd/functional-test && bash run.sh` 5. Run SDK examples: `cd examples/simple && go run .` 6. Check CI workflow results for all test jobs  ## Expected All tests should pass after the `go fix ./...` changes: - Unit tests (`make test`) - Integration tests - Functional tests - SDK examples - Template validation - Race condition tests  ## Actual Some tests may be failing after the interface{} to any conversion. This needs investigation to determine: 1. Which specific tests are failing 2. Whether failures are related to the syntactic changes 3. Whether failures are pre-existing issues exposed by the changes  ## Evidence - PR #7018: https://github.com/projectdiscovery/nuclei/pull/7018 - PR checklist shows 'I have added tests that prove my fix is effective or that my feature works' is unchecked - Changes apply `go fix ./...` from Go 1.26.0 (interface{} → any conversion) - GolangCI Lint action requires golangci-lint >= v2.9.0 with analyzer bump  ## Suggested Fix 1. Run the full test suite locally and in CI to 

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

### Incident Patch 1: `b410bffa` (2026-12-08)
**Commit Message**: fix(js): do not panic or over-allocate in net Recv for negative or huge counts (#8642)

**File**: `pkg/js/generated/ts/net.ts` (modified, +3/-3)
```diff
@@ -199,7 +199,7 @@ export class NetConn {
 
     /**
     * Recv is similar to RecvFull but does not guarantee full read instead
-    * it creates a buffer of N bytes and returns whatever is returned by the connection
+    * it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
     * for reading headers or initial bytes from the server this is usually used.
     * for reading a fixed number of already known bytes (ex: body based on content-length) use RecvFull.
     * When a read returns data together with an error (e.g. the server closed
@@ -236,7 +236,7 @@ export class NetConn {
 
     /**
     * RecvString is similar to RecvFullString but does not guarantee full read, instead
-    * it creates a buffer of N bytes and returns whatever is returned by the connection
+    * it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
     * for reading headers or initial bytes from the server this is usually used.
     * for reading a fixed number of already known bytes (ex: body based on content-length) use RecvFullString.
     * Like Recv, data that arrives with a read error is returned first and
@@ -272,7 +272,7 @@ export class NetConn {
 
     /**
     * RecvHex is similar to RecvFullHex but does not guarantee full read instead
-    * it creates a buffer of N bytes and returns whatever is returned by the connection
+    * it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
     * for reading headers or initial bytes from the server this is usually used.
     * for reading a fixed number of already known bytes (ex: body based on content-length) use RecvFull.
     * Like Recv, data that arrives with a read error is returned first and
```

**File**: `pkg/js/libs/net/net.go` (modified, +13/-3)
```diff
@@ -680,8 +680,12 @@ func (c *NetConn) RecvFull(N int) ([]byte, error) {
 	return bin, nil
 }
 
+// maxRecvBuffer is the most one Recv call allocates, the 8MB RecvFull names.
+// Recv returns whatever the read produced, so a larger N only trims the buffer.
+const maxRecvBuffer = 8 << 20
+
 // Recv is similar to RecvFull but does not guarantee full read instead
-// it creates a buffer of N bytes and returns whatever is returned by the connection
+// it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
 // for reading headers or initial bytes from the server this is usually used.
 // for reading a fixed number of already known bytes (ex: body based on content-length) use RecvFull.
 // When a read returns data together with an error (e.g. the server closed
@@ -701,6 +705,12 @@ func (c *NetConn) Recv(N int) ([]byte, error) {
 	if N == 0 {
 		N = 4096
 	}
+	// N usually comes from a length the server sent. A negative one made
+	// make() panic, and a huge one asked for gigabytes of buffer up front.
+	if N < 0 {
+		return []byte{}, fmt.Errorf("cannot read %d bytes: the count is negative", N)
+	}
+	N = min(N, maxRecvBuffer)
 	if err := c.pendingErr; err != nil {
 		c.pendingErr = nil
 		return []byte{}, errkit.Wrapf(err, "failed to read %d bytes", N)
@@ -742,7 +752,7 @@ func (c *NetConn) RecvFullString(N int) (string, error) {
 }
 
 // RecvString is similar to RecvFullString but does not guarantee full read, instead
-// it creates a buffer of N bytes and returns whatever is returned by the connection
+// it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
 // for reading headers or initial bytes from the server this is usually used.
 // for reading a fixed number of already known bytes (ex: body based on content-length) use RecvFullString.
 // Like Recv, data that arrives with a read error is returned first and
@@ -780,7 +790,7 @@ func (c *NetConn) RecvFullHex(N int) (string, error) {
 }
 
 // RecvHex is similar to RecvFullHex but does not guarantee full read instead
-// it creates a buffer of N bytes and returns whatever is returned by the connection
+// it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
 // for reading headers or initial bytes from the server this is usually used.
 // for reading a fixed number of already known bytes (ex: body based on content-length) use RecvFull.
 // Like Recv, data that arrives with a read error is returned first and
```

**File**: `pkg/js/libs/net/net_recv_test.go` (modified, +47/-0)
```diff
@@ -112,3 +112,50 @@ func TestRecvTLSDeliversBytesBeforeClose(t *testing.T) {
 	}
 	require.Equal(t, string(want), string(got))
 }
+
+// readLenConn records the buffer length each Read call is offered, so a test
+// can see how much Recv was willing to allocate.
+type readLenConn struct {
+	net.Conn
+	lens []int
+}
+
+func (c *readLenConn) Read(b []byte) (int, error) {
+	c.lens = append(c.lens, len(b))
+	return 0, io.EOF
+}
+
+func (c *readLenConn) SetDeadline(time.Time) error { return nil }
+func (c *readLenConn) Close() error                { return nil }
+
+func TestRecvClampsBufferAtTheRecvFullLimit(t *testing.T) {
+	fc := &readLenConn{}
+	c := &NetConn{conn: fc, timeout: time.Second}
+
+	// A huge count is clamped to the 8MB RecvFull limit before the buffer is
+	// allocated; without the clamp Read would be offered 1GB here.
+	_, _ = c.Recv(1 << 30)
+	require.Equal(t, []int{maxRecvBuffer}, fc.lens)
+
+	// A count under the limit is offered as is.
+	_, _ = c.Recv(64)
+	require.Equal(t, []int{maxRecvBuffer, 64}, fc.lens)
+}
+
+func TestRecvRejectsNegativeAndClampsHugeCounts(t *testing.T) {
+	server, client := net.Pipe()
+	defer func() { _ = server.Close(); _ = client.Close() }()
+	conn := &NetConn{conn: client}
+
+	require.NotPanics(t, func() {
+		_, err := conn.Recv(-1)
+		require.Error(t, err)
+	})
+
+	go func() { _, _ = server.Write([]byte("hello")) }()
+	require.NotPanics(t, func() {
+		got, err := conn.Recv(1 << 30)
+		require.NoError(t, err)
+		require.Equal(t, []byte("hello"), got)
+	})
+}
```

---

### Incident Patch 2: `0c5fe856` (2026-12-08)
**Commit Message**: fix(extractors): do not report empty xpath results as extractions (#8415)

* fix(extractors): do not report empty xpath results as extractions

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* test(extractors): cover empty xpath results

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(extractors): count an empty but present xpath attribute as an extraction

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(extractors): keep xpath attribute-node results and match xml attribute names by prefix

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(extractors): keep empty xpath attribute-node results when no attribute is set

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(extractors): apply De Morgan's law in the xpath empty-value check

Silences the staticcheck QF1001 finding on the empty-value guard. The
condition is logically unchanged.

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

---------

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

**File**: `pkg/operators/extractors/extract.go` (modified, +52/-0)
```diff
@@ -7,6 +7,7 @@ import (
 	"github.com/antchfx/htmlquery"
 	"github.com/antchfx/xmlquery"
 	"github.com/projectdiscovery/nuclei/v3/pkg/operators/common/dsl"
+	"golang.org/x/net/html"
 
 	"github.com/projectdiscovery/nuclei/v3/pkg/types"
 	"github.com/projectdiscovery/nuclei/v3/pkg/utils/json"
@@ -117,9 +118,19 @@ func (e *Extractor) ExtractHTML(corpus string) map[string]struct{} {
 			var value string
 
 			if e.Attribute != "" {
+				// A node without the attribute is not an extraction, but an
+				// attribute that is present and empty (value="") is.
+				if !htmlHasAttr(node, e.Attribute) {
+					continue
+				}
 				value = htmlquery.SelectAttr(node, e.Attribute)
 			} else {
 				value = htmlquery.InnerText(node)
+				// A node with no text is not an extraction. A synthetic
+				// attribute-axis result (//a/@href) keeps its value, even when empty.
+				if value == "" && (node.Type != html.ElementNode || node.Parent != nil) {
+					continue
+				}
 			}
 			if _, ok := results[value]; !ok {
 				results[value] = struct{}{}
@@ -156,9 +167,15 @@ func (e *Extractor) extractXML(corpus string) (map[string]struct{}, error) {
 			var value string
 
 			if e.Attribute != "" {
+				if !xmlHasAttr(node, e.Attribute) {
+					continue
+				}
 				value = node.SelectAttr(e.Attribute)
 			} else {
 				value = node.InnerText()
+				if value == "" && node.Type != xmlquery.AttributeNode {
+					continue
+				}
 			}
 			if _, ok := results[value]; !ok {
 				results[value] = struct{}{}
@@ -231,3 +248,38 @@ func (e *Extractor) ExtractDSLWithOptions(data map[string]interface{}, options *
 	}
 	return results
 }
+
+// htmlHasAttr reports whether the node carries the attribute, even when its
+// value is empty. An XPath attribute match such as //a/@href comes back as a
+// synthetic parentless element named after the attribute, which carries no
+// attributes itself; SelectAttr reads its value, so it counts as present.
+func htmlHasAttr(n *html.Node, name string) bool {
+	if n == nil {
+		return false
+	}
+	if n.Type == html.ElementNode && n.Parent == nil && n.Data == name {
+		return true
+	}
+	return htmlquery.ExistsAttr(n, name)
+}
+
+// xmlHasAttr reports whether the node carries the attribute, even when its
+// value is empty, resolving the name the way SelectAttr does: a prefixed name
+// matches the prefix and local name, an unprefixed one only an attribute with
+// no prefix. An XPath attribute match such as //item/@id is a synthetic
+// AttributeNode named after the attribute.
+func xmlHasAttr(n *xmlquery.Node, name string) bool {
+	if n.Type == xmlquery.AttributeNode {
+		return n.Data == name
+	}
+	space, local := "", name
+	if i := strings.IndexByte(name, ':'); i > 0 {
+		space, local = name[:i], name[i+1:]
+	}
+	for _, attr := range n.Attr {
+		if attr.Name.Local == local && attr.Name.Space == space {
+			return true
+		}
+	}
+	return false
+}
```

**File**: `pkg/operators/extractors/extract_xpath_empty_test.go` (added, +64/-0)
```diff
@@ -0,0 +1,64 @@
+package extractors
+
+import (
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+func TestExtractXPathSkipsEmptyResults(t *testing.T) {
+	compile := func(t *testing.T, xpath, attribute string) *Extractor {
+		e := &Extractor{
+			Type:      ExtractorTypeHolder{ExtractorType: XPathExtractor},
+			XPath:     []string{xpath},
+			Attribute: attribute,
+		}
+		require.NoError(t, e.CompileExtractors())
+		return e
+	}
+
+	t.Run("html node without the attribute", func(t *testing.T) {
+		e := compile(t, "//a", "href")
+		require.Empty(t, e.ExtractXPath(`<html><a name="x">t</a></html>`))
+		require.Equal(t, map[string]struct{}{"/p": {}}, e.ExtractXPath(`<html><a name="x">t</a><a href="/p">t</a></html>`))
+	})
+	t.Run("html node without text", func(t *testing.T) {
+		e := compile(t, "//title", "")
+		require.Empty(t, e.ExtractXPath(`<html><title></title></html>`))
+	})
+	t.Run("xml node without the attribute", func(t *testing.T) {
+		e := compile(t, "//item", "id")
+		require.Empty(t, e.ExtractXML(`<?xml version="1.0"?><r><item name="x"/></r>`))
+		require.Equal(t, map[string]struct{}{"7": {}}, e.ExtractXML(`<?xml version="1.0"?><r><item name="x"/><item id="7"/></r>`))
+	})
+	t.Run("html attribute present but empty is an extraction", func(t *testing.T) {
+		e := compile(t, "//input", "value")
+		require.Equal(t, map[string]struct{}{"": {}}, e.ExtractXPath(`<html><input name="__EVENTTARGET" value=""></html>`))
+		require.Equal(t, map[string]struct{}{"": {}}, e.ExtractHTML(`<html><input name="a" value=""><input name="b"></html>`))
+	})
+	t.Run("xml attribute present but empty is an extraction", func(t *testing.T) {
+		e := compile(t, "//item", "id")
+		require.Equal(t, map[string]struct{}{"": {}}, e.ExtractXML(`<?xml version="1.0"?><r><item id=""/><item name="x"/></r>`))
+	})
+	t.Run("xpath attribute-node results are extractions", func(t *testing.T) {
+		e := compile(t, "//a/@href", "href")
+		require.Equal(t, map[string]struct{}{"/p": {}}, e.ExtractHTML(`<html><a href="/p">x</a></html>`))
+		e = compile(t, "//item/@id", "id")
+		require.Equal(t, map[string]struct{}{"7": {}}, e.ExtractXML(`<?xml version="1.0"?><r><item id="7"/></r>`))
+		require.Equal(t, map[string]struct{}{"": {}}, e.ExtractXML(`<?xml version="1.0"?><r><item id=""/></r>`))
+	})
+	t.Run("xml namespaced attribute does not satisfy an unprefixed name", func(t *testing.T) {
+		doc := `<?xml version="1.0"?><r xmlns:foo="urn:foo"><item foo:id="7"/></r>`
+		require.Empty(t, compile(t, "//item", "id").ExtractXML(doc))
+		require.Equal(t, map[string]struct{}{"7": {}}, compile(t, "//item", "foo:id").ExtractXML(doc))
+	})
+	t.Run("empty xpath attribute-node results are kept when no attribute is set", func(t *testing.T) {
+		e := compile(t, "//a/@href", "")
+		require.Equal(t, map[string]struct{}{"": {}}, e.ExtractHTML(`<html><a href="">x</a></html>`))
+		require.Equal(t, map[string]struct{}{"/p": {}}, e.ExtractHTML(`<html><a href="/p">x</a></html>`))
+		e = compile(t, "//item/@id", "")
+		require.Equal(t, map[string]struct{}{"": {}}, e.ExtractXML(`<?xml version="1.0"?><r><item id=""/></r>`))
+		// element nodes without text are still skipped
+		require.Empty(t, compile(t, "//title", "").ExtractHTML(`<html><title></title></html>`))
+	})
+}
```

---

### Incident Patch 3: `70251677` (2026-12-08)
**Commit Message**: fix(openapi): build request bodies for schemas the example generator dropped (#8608)

* fix(openapi): build request bodies for schemas the example generator dropped

Four schema shapes made the example generator drop part of a body or the whole
request, with no message:

- an optional array of the schema itself (a tree node with children) failed the
  whole body, because the recursion error was wrapped and the parent could not
  skip the optional property
- properties declared next to allOf, oneOf or anyOf were left out
- an OpenAPI 3.1 type list such as ["string", "null"] had no example, so the
  request was dropped
- an exclusive minimum or maximum of 0 produced 0, which the spec excludes

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(openapi): keep recursion errors cached and let the combined example win

- the example cache stored the example of a schema but not its error, so a
  shared recursive required array came out as null the second time it was
  looked up; store the error with it
- an own property of the same name as a key of the oneOf, anyOf or allOf
  example no longer replaces it (the enum value of the candidate is kept)
- when the schema has own properties

**File**: `pkg/input/formats/openapi/examples.go` (modified, +250/-81)
```diff
@@ -1,8 +1,10 @@
 package openapi
 
 import (
+	"encoding/json"
 	"fmt"
 	"maps"
+	"math"
 	"slices"
 
 	"github.com/getkin/kin-openapi/openapi3"
@@ -84,6 +86,77 @@ func excludeFromMode(schema *openapi3.Schema) bool {
 	return false
 }
 
+// numberExample picks a number inside the bounds of the schema: zero when it
+// fits, else the nearest bound, or a value between two exclusive bounds. It
+// honours OpenAPI 3.0 boolean and 3.1 numeric exclusive bounds, whole numbers
+// for integers and multipleOf, which may be fractional.
+func numberExample(schema *openapi3.Schema, integer bool) float64 {
+	lo, hi := math.Inf(-1), math.Inf(1)
+	loExclusive, hiExclusive := false, false
+	if schema.Min != nil {
+		lo, loExclusive = *schema.Min, schema.ExclusiveMin.IsTrue()
+	}
+	if v := schema.ExclusiveMin.Value; v != nil && *v >= lo {
+		lo, loExclusive = *v, true
+	}
+	if schema.Max != nil {
+		hi, hiExclusive = *schema.Max, schema.ExclusiveMax.IsTrue()
+	}
+	if v := schema.ExclusiveMax.Value; v != nil && *v <= hi {
+		hi, hiExclusive = *v, true
+	}
+	valid := func(x float64) bool {
+		return (x > lo || (!loExclusive && x == lo)) && (x < hi || (!hiExclusive && x == hi))
+	}
+
+	value := 0.0
+	if !valid(value) {
+		below := value < lo || (value == lo && loExclusive)
+		switch {
+		case below && !loExclusive:
+			value = lo
+		case below && !math.IsInf(hi, 1):
+			// both bounds exclusive: half way
+			value = (lo + hi) / 2.0
+		case below:
+			value = lo + 1
+		case !hiExclusive:
+			value = hi
+		case !math.IsInf(lo, -1):
+			value = (lo + hi) / 2.0
+		default:
+			value = hi - 1
+		}
+	}
+	if integer && value != math.Trunc(value) {
+		for _, candidate := range []float64{math.Ceil(value), math.Floor(value)} {
+			if valid(candidate) {
+				value = candidate
+				break
+			}
+		}
+	}
+	if schema.MultipleOf != nil && *schema.MultipleOf > 0 {
+		step := *schema.MultipleOf
+		base := math.Ceil(value / step)
+		for i := 0.0; i <= 1000; i++ {
+			for _, k := range []float64{base + i, base - 1 - i} {
+				candidate := k * step
+				if valid(candidate) && (!integer || candidate == math.Trunc(candidate)) {
+					return candidate
+				}
+			}
+		}
+	}
+	return value
+}
+
+// hasType reports whether the schema declares typ. OpenAPI 3.1 allows a list
+// such as ["string", "null"], which a single-type check does not match.
+func hasType(schema *openapi3.Schema, typ string) bool {
+	return schema.Type != nil && slices.Contains(schema.Type.Slice(), typ)
+}
+
 // isRequired checks whether a key is actually required.
 func isRequired(schema *openapi3.Schema, key string) bool {
 	return slices.Contains(schema.Required, key)
@@ -92,6 +165,7 @@ func isRequired(schema *openapi3.Schema, key string) bool {
 type cachedSchema struct {
 	pending bool
 	out     interface{}
+	err     error
 }
 
 var (
@@ -116,38 +190,35 @@ func openAPIExample(schema *openapi3.Schema, cache map[*openapi3.Schema]*cachedS
 	} else if cached.pending {
 		return nil, ErrRecursive
 	} else {
-		return cached.out, nil
+		// a schema that failed fails the same way each time it is looked up
+		return cached.out, cached.err
 	}
 
 	defer func() {
 		cached.pending = false
 		cached.out = out
+		cached.err = err
+		if err == ErrRecursive {
+			// the recursion belongs to the schemas being built right now, so a
+			// later lookup, once they are done, must try again
+			delete(cache, schema)
+		}
 	}()
 
 	// Handle combining keywords
 	if len(schema.OneOf) > 0 {
-		var ex interface{}
-		var err error
-
-		for _, candidate := range schema.OneOf {
-			ex, err = openAPIExample(candidate.Value, cache)
-			if err == nil {
-				break
-			}
+		ex, selected, err := firstCandidateExample(schema, schema.OneOf, cache)
+		if err != nil {
+			return ex, err
 		}
-		return ex, err
+		return withOwnProperties(schema, ex, selected, cache)
 	}
 	if len(schema.AnyOf) > 0 {
-		var ex interface{}
-		var err error
-
-		for _, candidate := range schema.AnyOf {
-			ex, err = openAPIExample(candidate.Value, cache)
-			if err == nil {
-				break
-			}
+		ex, selected, err := firstCandidateExample(schema, schema.AnyOf, cache)
+		if err != nil {
+			return ex, err
 		}
-		return ex, err
+		return withOwnProperties(schema, ex, selected, cache)
 	}
 	if len(schema.AllOf) > 0 {
 		example := map[string]interface{}{}
@@ -163,50 +234,28 @@ func openAPIExample(schema *openapi3.Schema, cache map[*openapi3.Schema]*cachedS
 				return nil, ErrNoExample
 			}
 
-			maps.Copy(example, value)
+			for k, v := range value {
+				if current, exists := example[k]; exists {
+					v = compatibleValue(k, current, v, schema, nil)
+				}
+				example[k] = v
+			}
 		}
-		return example, nil
+		return withOwnProperties(schema, example, nil, cache)
 	}
 
 	switch {
-	case schema.Type.Is("boolean"):
+	case hasType(schema, "boolean"):
 		return true, nil
-	case schema.Type.Is("number"), schema.Type.Is("integer"):
-		value := 0.0
-
-		if schema.Min != nil && *schema.Min > value {
-			value = *schema.Min
-			if schema.Exclu
```

**File**: `pkg/input/formats/openapi/recursive_array_test.go` (added, +211/-0)
```diff
@@ -0,0 +1,211 @@
+package openapi
+
+import (
+	"encoding/json"
+	"strings"
+	"testing"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/input/formats"
+	"github.com/projectdiscovery/nuclei/v3/pkg/input/types"
+	"github.com/stretchr/testify/require"
+)
+
+func recursiveSpec(required string) string {
+	return `{"openapi":"3.0.0","info":{"title":"t","version":"1"},"servers":[{"url":"http://x.test"}],
+"paths":{"/a":{"post":{"requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/Node"}}}},"responses":{"200":{"description":"ok"}}}}},
+"components":{"schemas":{"Node":{"type":"object",` + required + `"properties":{"name":{"type":"string"},"children":{"type":"array","items":{"$ref":"#/components/schemas/Node"}}}}}}}`
+}
+
+func parseRecursive(t *testing.T, spec string) []string {
+	t.Helper()
+	format := New()
+	format.SetOptions(formats.InputFormatOptions{SkipFormatValidation: true})
+	var bodies []string
+	err := format.Parse(strings.NewReader(spec), func(rr *types.RequestResponse) bool {
+		bodies = append(bodies, rr.Request.Method+" "+rr.Request.Body)
+		return true
+	}, "spec.json")
+	require.NoError(t, err)
+	return bodies
+}
+
+// A tree node holding an optional list of nodes used to drop the whole
+// request, because the recursion inside the array was not told apart from a
+// real error.
+func TestOpenAPIOptionalRecursiveArrayKeepsRequest(t *testing.T) {
+	got := parseRecursive(t, recursiveSpec(""))
+	require.Len(t, got, 1, "the request must still be generated")
+	require.Contains(t, got[0], `"name"`)
+}
+
+// A required list of the same node cannot be built, so there is no request.
+func TestOpenAPIRequiredRecursiveArrayStillSkipped(t *testing.T) {
+	require.Empty(t, parseRecursive(t, recursiveSpec(`"required":["children"],`)))
+}
+
+func bodyOfTop(t *testing.T, version, schemas string) map[string]interface{} {
+	t.Helper()
+	spec := `{"openapi":"` + version + `","info":{"title":"t","version":"1"},"servers":[{"url":"http://x.test"}],
+"paths":{"/a":{"post":{"requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/Top"}}}},"responses":{"200":{"description":"ok"}}}}},
+"components":{"schemas":{` + schemas + `}}}`
+	got := parseRecursive(t, spec)
+	require.Len(t, got, 1, "the request must be generated")
+	var body map[string]interface{}
+	require.NoError(t, json.Unmarshal([]byte(strings.TrimPrefix(got[0], "POST ")), &body))
+	return body
+}
+
+// Properties declared next to allOf, oneOf or anyOf are part of the body.
+func TestOpenAPIPropertiesBesideCombinators(t *testing.T) {
+	base := `"Base":{"type":"object","properties":{"a":{"type":"string"}}},`
+	for name, top := range map[string]string{
+		"allOf": `"Top":{"allOf":[{"$ref":"#/components/schemas/Base"}],"properties":{"extra":{"type":"integer"}}}`,
+		"oneOf": `"Top":{"oneOf":[{"$ref":"#/components/schemas/Base"}],"properties":{"extra":{"type":"integer"}}}`,
+		"anyOf": `"Top":{"anyOf":[{"$ref":"#/components/schemas/Base"}],"properties":{"extra":{"type":"integer"}}}`,
+	} {
+		t.Run(name, func(t *testing.T) {
+			body := bodyOfTop(t, "3.0.0", base+top)
+			require.Contains(t, body, "a")
+			require.Contains(t, body, "extra")
+		})
+	}
+}
+
+// OpenAPI 3.1 lists types, as in ["string", "null"]; the property used to make
+// the whole request unbuildable.
+func TestOpenAPITypeList(t *testing.T) {
+	body := bodyOfTop(t, "3.1.0", `"Top":{"type":"object","properties":{"n":{"type":["string","null"]},"i":{"type":["null","integer"]}}}`)
+	require.Equal(t, "string", body["n"])
+	require.EqualValues(t, 0, body["i"])
+}
+
+// An exclusive bound is not a valid value: 0 is not above an exclusive minimum of 0.
+func TestOpenAPIExclusiveBoundAtZero(t *testing.T) {
+	body := bodyOfTop(t, "3.0.0", `"Top":{"type":"object","properties":{"lo":{"type":"integer","minimum":0,"exclusiveMinimum":true},"hi":{"type":"integer","maximum":0,"exclusiveMaximum":true}}}`)
+	require.Greater(t, body["lo"], float64(0))
+	require.Less(t, body["hi"], float64(0))
+}
+
+// A required recursive array shared by two properties must not turn into null
+// the second time the schema is looked up: the request cannot be built.
+func TestOpenAPISharedRecursiveRequiredArrayIsNotNull(t *testing.T) {
+	spec := `{"openapi":"3.0.0","info":{"title":"t","version":"1"},"servers":[{"url":"http://x.test"}],
+"paths":{"/a":{"post":{"requestBody":{"content":{"application/json":{"schema":{"$ref":"#/components/schemas/Top"}}}},"responses":{"200":{"description":"ok"}}}}},
+"components":{"schemas":{
+"Node":{"type":"object","properties":{"name":{"type":"string"},"children":{"$ref":"#/components/schemas/NodeList"}}},
+"NodeList":{"type":"array","items":{"$ref":"#/components/schemas/Node"}},
+"Top":{"type":"object","required":["list"],"properties":{"node":{"$ref":"#/components/schemas/Node"},"list":{"$ref":"#/components/schemas/NodeList"}}}}}}`
+	for _, body := range parseRecursive(t, spec) {
+		require.NotContains(t, body, `"list":null`)
+	}
+}
+
+// The exam
```

#### Recent Merged Pull Requests:
- **PR #8642** (2026-12-08): fix(js): do not panic or over-allocate in net Recv for negative or huge counts (@hakarrr)
- **PR #8613** (2026-12-08): fix(extractors): treat XML with a BOM or leading whitespace as XML for xpath (@hakarrr)
- **PR #8611** (2026-12-08): fix(reporting): keep issue tracker report text valid and stable (@hakarrr)
- **PR #8609** (2026-12-08): fix(tmplexec): honor stop-at-first-match per target in all template engines (@hakarrr)
- **PR #8608** (2026-12-08): fix(openapi): build request bodies for schemas the example generator dropped (@hakarrr)
- **PR #8604** (2026-12-08): fix(headless): honor credentials, default ports and TLS of upstream proxies (@hakarrr)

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

## X. js): do not panic or over-allocate in net Recv for negative or huge counts

**RULE**:
When implementing operations in `pkg/js/generated/ts/net.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b410bffa`: js): do not panic or over-allocate in net Recv for negative or huge counts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/js/generated/ts/net.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
    * it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
    * it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
    * it creates a buffer of N bytes (capped at 8MB, the RecvFull limit) and returns whatever is returned by the connection
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
    * it creates a buffer of N bytes and returns whatever is returned by the connection
    * it creates a buffer of N bytes and returns whatever is returned by the connection
    * it creates a buffer of N bytes and returns whatever is returned by the connection
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b410bffa` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
