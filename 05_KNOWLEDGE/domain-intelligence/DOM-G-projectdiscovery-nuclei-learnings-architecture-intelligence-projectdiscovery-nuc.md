# Domain G — Architecture Intelligence: Architecture Intelligence: projectdiscovery-nuclei-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T11:20:52.280Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T11:20:52.280Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: A (Human & Need Intelligence), K (Quality & Verification Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 83%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery-nuclei-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source**: github ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Source Version**: `43c76ae0`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-11T11:20:45.857Z  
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
> **Harvest Timestamp**: 2026-12-11T11:20:45.852Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `projectdiscovery/nuclei`
- **Description**: Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 33704 stars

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

### Incident Patch 1: `93f30d63` (2026-12-11)
**Commit Message**: fix(scan): call the scan context callbacks outside its lock (#8736)

* fix(scan): call the scan context callbacks outside its lock

ScanContext.LogEvent, LogError and LogWarning called the caller's hooks while
holding the context mutex. A hook that logs a warning or an error on the same
context took that mutex again on the same goroutine, which never returns, so a
scan that logged from a callback hung. The hooks also wrote the event's
InternalEvent map without taking the event's own lock, and GenerateResult
handed out the context's own result pointers, which LogError keeps writing the
scan error into.

The state is now recorded under the context lock, and the hooks run after it is
released. Event fields are written under the event lock. GenerateResult returns
copies, so a result a caller holds is never written afterwards.

The lock also serialized the callers' own callback state, so each caller now
guards what it keeps between events: the last matcher event in the template
executer, and the callback body of the generic and multiprotocol engines.

Closes #8735

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(scan): keep the recorded error and warning current under concurren

**File**: `pkg/core/workflow_execute_test.go` (modified, +51/-0)
```diff
@@ -3,6 +3,8 @@ package core
 import (
 	"context"
 	"errors"
+	"strconv"
+	"sync"
 	"sync/atomic"
 	"testing"
 	"time"
@@ -535,3 +537,52 @@ func (m *mockExecuter) ExecuteWithResults(ctx *scan.ScanContext) ([]*output.Resu
 	}
 	return ctx.GenerateResult(), nil
 }
+
+// A workflow step whose template runs its requests in parallel logs each result
+// on the step's context from a different goroutine, so the step's OnResult
+// callback runs on all of them at once. That callback writes the step's
+// firstMatched flag and the extracts on the shared input, which is only safe
+// while the context calls its hooks one at a time.
+func TestWorkflowStepCallbacksAreSerialized(t *testing.T) {
+	progressBar, _ := progress.NewStatsTicker(0, false, false, false, 0)
+
+	stepExecuter := &mockExecuter{result: true}
+	stepExecuter.executeScanHook = func(ctx *scan.ScanContext) {
+		var wg sync.WaitGroup
+		for i := 0; i < 20; i++ {
+			wg.Add(1)
+			go func(i int) {
+				defer wg.Done()
+				ctx.LogEvent(&output.InternalWrappedEvent{
+					OperatorsResult: &operators.Result{
+						Matches:  map[string][]string{"tomcat": {}},
+						Extracts: map[string][]string{"whoami": {strconv.Itoa(i)}},
+					},
+					Results: []*output.ResultEvent{{}},
+				})
+			}(i)
+		}
+		wg.Wait()
+	}
+
+	workflow := &workflows.Workflow{
+		Options: &protocols.ExecutorOptions{Options: &types.Options{TemplateThreads: 10}},
+		Workflows: []*workflows.WorkflowTemplate{{
+			Executers: []*workflows.ProtocolExecuterPair{{
+				Executer: stepExecuter,
+				Options:  &protocols.ExecutorOptions{TemplateID: "step-template", Progress: progressBar},
+			}},
+			Subtemplates: []*workflows.WorkflowTemplate{{
+				Executers: []*workflows.ProtocolExecuterPair{{
+					Executer: &mockExecuter{result: true},
+					Options:  &protocols.ExecutorOptions{TemplateID: "sub-template", Progress: progressBar},
+				}},
+			}},
+		}},
+	}
+
+	engine := &Engine{}
+	input := contextargs.NewWithInput(context.Background(), "https://test.com")
+	ctx := scan.NewScanContext(context.Background(), input)
+	require.True(t, engine.executeWorkflow(ctx, workflow))
+}
```

**File**: `pkg/scan/scan_context.go` (modified, +109/-34)
```diff
@@ -42,6 +42,25 @@ type ScanContext struct {
 
 	// might not be required but better to sync
 	m sync.Mutex
+
+	// eventWrites serializes the writes of the cumulative error and warning
+	// messages into the recorded events. The message is computed under m and
+	// written after m is released, so without this a call that computed an
+	// older message could write it after a newer one and leave the event
+	// reporting less than the context knows.
+	eventWrites sync.Mutex
+
+	// The hooks are called outside m, so a hook that logs on this context cannot
+	// wait for a lock its own goroutine holds. m used to serialize the hooks
+	// themselves, though, and the callbacks in the tree rely on it: two requests
+	// of one template can log at the same time, and the workflow callback writes
+	// its firstMatched flag and lazy.go its extracts map without a lock of their
+	// own. One mutex per kind keeps each kind serialized the way m did, while
+	// leaving a hook free to log on its own context: that takes a different
+	// mutex from the one its goroutine is holding.
+	resultCallbacks  sync.Mutex
+	errorCallbacks   sync.Mutex
+	warningCallbacks sync.Mutex
 }
 
 // NewScanContext creates a new scan context using input
@@ -61,81 +80,137 @@ func (s *ScanContext) GenerateErrorMessage() error {
 	return s.error
 }
 
-// GenerateResult returns final results slice from all events
+// GenerateResult returns final results slice from all events. The results are
+// copies: the context keeps writing the scan error into the results it holds,
+// so a caller that has been handed the slice never sees it change underneath.
 func (s *ScanContext) GenerateResult() []*output.ResultEvent {
 	s.m.Lock()
 	defer s.m.Unlock()
 
-	return slices.Clone(s.results)
+	results := make([]*output.ResultEvent, 0, len(s.results))
+	for _, result := range s.results {
+		if result == nil {
+			results = append(results, nil)
+			continue
+		}
+		clone := *result
+		results = append(results, &clone)
+	}
+	return results
 }
 
 // LogEvent logs events to all events and triggers any callbacks
 func (s *ScanContext) LogEvent(e *output.InternalWrappedEvent) {
-	s.m.Lock()
-	defer s.m.Unlock()
 	if e == nil {
 		// do not log nil events
 		return
 	}
 
-	if s.OnResult != nil {
-		s.OnResult(e)
-	}
+	e.RLock()
+	results := e.Results
+	e.RUnlock()
 
+	s.m.Lock()
 	if s.withEvents {
 		s.events = append(s.events, e)
 	}
-
-	e.RLock()
-	defer e.RUnlock()
-
-	s.results = append(s.results, e.Results...)
+	s.results = append(s.results, results...)
+	onResult := s.OnResult
+	s.m.Unlock()
+
+	// The callback runs after the lock is released, so a callback that logs a
+	// warning or an error on this context cannot wait for a lock its own
+	// goroutine is holding. Callbacks of one kind still run one at a time, as
+	// they did under m: the ones in the tree share state between calls.
+	if onResult != nil {
+		// the unlock is deferred so a hook that panics cannot leave the mutex
+		// held: the caller may recover the panic and log again
+		s.resultCallbacks.Lock()
+		defer s.resultCallbacks.Unlock()
+		onResult(e)
+	}
 }
 
 // LogError logs error to all events and triggers any callbacks
 func (s *ScanContext) LogError(err error) {
-	s.m.Lock()
-	defer s.m.Unlock()
 	if err == nil {
 		return
 	}
-	if s.OnError != nil {
-		s.OnError(err)
-	}
+
+	s.eventWrites.Lock()
+	s.m.Lock()
 	if s.error == nil {
 		s.error = err
 	} else {
 		s.error = errkit.Append(s.error, err)
 	}
-
 	errorMessage := s.error.Error()
-
-	for _, result := range s.results {
-		result.Error = errorMessage
+	// The results recorded so far carry the error of the scan. Each one is
+	// replaced by a copy rather than written in place: LogEvent hands the same
+	// pointers to the hook, so a hook that reads a result while an error is
+	// logged would be reading it while it is written. Copying here costs one
+	// shallow copy per recorded result per error, not one per logged event.
+	for i, result := range s.results {
+		if result != nil {
+			updated := *result
+			updated.Error = errorMessage
+			s.results[i] = &updated
+		}
 	}
+	events := slices.Clone(s.events)
+	onError := s.OnError
+	s.m.Unlock()
 
-	for _, e := range s.events {
-		if e.InternalEvent != nil {
-			e.InternalEvent["error"] = errorMessage
+	for _, e := range events {
+		if e.InternalEvent == nil {
+			continue
 		}
+		// the event belongs to the protocol that produced it, so it is written
+		// under the event's own lock
+		e.Lock()
+		e.InternalEvent["error"] = errorMessage
+		e.Unlock()
+	}
+	s.eventWrites.Unlock()
+
+	// the callback runs outside eventWrites as well as outside s.m, so a hook
+	// that logs on this context cannot wait for a lock its own goroutine holds
+	if onError != nil {
+		// deferred for the same reason as the result hook: a panic in the hook
+		// must not keep every later callback of this kind waiting
+		s.errorCallbacks.Lock()
+		defer s.errorCallbacks.Unlock()
+		onError(err)
 	}
 }
 
 // LogWarning logs wa
```

**File**: `pkg/scan/scan_context_test.go` (modified, +252/-0)
```diff
@@ -2,10 +2,15 @@ package scan
 
 import (
 	"context"
+	"encoding/json"
 	"errors"
+	"strconv"
+	"strings"
 	"sync"
 	"testing"
+	"time"
 
+	"github.com/projectdiscovery/nuclei/v3/pkg/operators"
 	"github.com/projectdiscovery/nuclei/v3/pkg/output"
 	"github.com/stretchr/testify/require"
 )
@@ -64,3 +69,250 @@ func TestGenerateErrorMessageConcurrentWithLogError(t *testing.T) {
 	wg.Wait()
 	require.Error(t, sc.GenerateErrorMessage())
 }
+
+// A callback is part of the context's public surface. A callback that logs to
+// the context it belongs to must not deadlock, so the context must not hold
+// its lock while it calls out.
+func TestCallbackMayLogToItsOwnContext(t *testing.T) {
+	sc := NewScanContext(context.Background(), nil)
+	sc.OnResult = func(*output.InternalWrappedEvent) {
+		sc.LogWarning("callback ran")
+	}
+	sc.OnError = func(error) {
+		sc.LogWarning("callback ran")
+	}
+
+	done := make(chan struct{})
+	go func() {
+		defer close(done)
+		sc.LogEvent(&output.InternalWrappedEvent{Results: []*output.ResultEvent{{TemplateID: "a"}}})
+		sc.LogError(errors.New("boom"))
+	}()
+
+	select {
+	case <-done:
+	case <-time.After(5 * time.Second):
+		t.Fatal("a callback that logs to its own context deadlocked")
+	}
+}
+
+// GenerateResult hands results to the caller. The context keeps logging errors
+// after that, and it must not write into the results the caller now holds.
+func TestGenerateResultIsNotMutatedAfterReturn(t *testing.T) {
+	sc := NewScanContext(context.Background(), nil)
+	sc.LogEvent(&output.InternalWrappedEvent{Results: []*output.ResultEvent{{TemplateID: "a"}}})
+	results := sc.GenerateResult()
+
+	var wg sync.WaitGroup
+	wg.Add(2)
+	go func() {
+		defer wg.Done()
+		for i := 0; i < 500; i++ {
+			_ = results[0].Error
+		}
+	}()
+	go func() {
+		defer wg.Done()
+		for i := 0; i < 500; i++ {
+			sc.LogError(errors.New("boom"))
+		}
+	}()
+	wg.Wait()
+}
+
+func TestEventMessageIsNotStaleUnderConcurrentLogError(t *testing.T) {
+	sc := NewScanContext(context.Background(), nil)
+	sc.withEvents = true
+	event := &output.InternalWrappedEvent{InternalEvent: output.InternalEvent{}}
+	sc.LogEvent(event)
+
+	// The message written into the event is computed under the context lock and
+	// written after it is released. With several callers, one that computed an
+	// older message must not write it after a newer one, or the event reports
+	// less than the context knows.
+	for i := 0; i < 200; i++ {
+		var wg sync.WaitGroup
+		start := make(chan struct{})
+		for j := 0; j < 12; j++ {
+			wg.Add(1)
+			go func() {
+				defer wg.Done()
+				<-start
+				sc.LogError(errors.New("boom"))
+			}()
+		}
+		close(start)
+		wg.Wait()
+
+		want := sc.GenerateErrorMessage()
+		require.NotNil(t, want)
+		event.RLock()
+		got := event.InternalEvent["error"]
+		event.RUnlock()
+		require.Equal(t, want.Error(), got, "iteration %d", i)
+	}
+}
+
+func TestEventWarningIsNotStaleUnderConcurrentLogWarning(t *testing.T) {
+	sc := NewScanContext(context.Background(), nil)
+	sc.withEvents = true
+	event := &output.InternalWrappedEvent{InternalEvent: output.InternalEvent{}}
+	sc.LogEvent(event)
+
+	for i := 0; i < 200; i++ {
+		var wg sync.WaitGroup
+		start := make(chan struct{})
+		for j := 0; j < 12; j++ {
+			wg.Add(1)
+			go func() {
+				defer wg.Done()
+				<-start
+				sc.LogWarning("careful %d", 1)
+			}()
+		}
+		close(start)
+		wg.Wait()
+
+		sc.m.Lock()
+		want := strings.Join(sc.warnings, "; ")
+		sc.m.Unlock()
+		event.RLock()
+		got := event.InternalEvent["warning"]
+		event.RUnlock()
+		require.Equal(t, want, got, "iteration %d", i)
+	}
+}
+
+// Concurrent requests of one template log on the same context, and the context
+// mutex used to be held around the hooks, so a callback never ran twice at
+// once. The callbacks in the tree rely on that and write shared state without a
+// lock of their own: the workflow's firstMatched and lazy's extracts map. A
+// second callback running at the same time is a data race there and a
+// concurrent map write, so the hooks have to stay serialized per kind.
+func TestOnResultCallbacksRunOneAtATime(t *testing.T) {
+	sc := NewScanContext(context.Background(), nil)
+
+	var firstMatched bool
+	extracts := map[string]string{}
+
+	sc.OnResult = func(e *output.InternalWrappedEvent) {
+		if len(e.Results) > 0 {
+			firstMatched = true
+		}
+		if e.OperatorsResult != nil {
+			for k, values := range e.OperatorsResult.Extracts {
+				if len(values) > 0 {
+					extracts[k] = values[0]
+				}
+			}
+		}
+		// keep the callback in flight long enough for a second one to overlap it
+		time.Sleep(2 * time.Millisecond)
+	}
+
+	var wg sync.WaitGroup
+	for i := 0; i < 16; i++ {
+		wg.Add(1)
+		go func(i int) {
+			defer wg.Done()
+			sc.LogEvent(&output.InternalWrappedEvent{
+				Results: []*output.ResultEvent{{TemplateID: "a"}},
+				OperatorsResult: &operators.Result{
+					Extracts: map[string][]string{"extract": {strconv.Itoa(i)}},
+				},
+			})
+		}(i)
+	}
+	wg.Wait()
+
+	require.True(
```

**File**: `pkg/tmplexec/exec.go` (modified, +19/-3)
```diff
@@ -5,6 +5,7 @@ import (
 	"fmt"
 	"strconv"
 	"strings"
+	"sync"
 	"sync/atomic"
 	"time"
 
@@ -152,7 +153,22 @@ func (e *TemplateExecuter) Execute(ctx *scan.ScanContext) (bool, error) {
 		e.options.RemoveTemplateCtx(ctx.Input.MetaInput)
 	}()
 
+	// The result callback is no longer called under the scan context's lock, so
+	// a template that runs its requests in parallel can reach this from more
+	// than one goroutine. The last matcher event is the one a failed scan is
+	// reported from, so it is kept behind its own lock.
+	var lastMatcherEventMu sync.Mutex
 	var lastMatcherEvent *output.InternalWrappedEvent
+	setLastMatcherEvent := func(event *output.InternalWrappedEvent) {
+		lastMatcherEventMu.Lock()
+		lastMatcherEvent = event
+		lastMatcherEventMu.Unlock()
+	}
+	getLastMatcherEvent := func() *output.InternalWrappedEvent {
+		lastMatcherEventMu.Lock()
+		defer lastMatcherEventMu.Unlock()
+		return lastMatcherEvent
+	}
 	writeFailureCallback := func(event *output.InternalWrappedEvent, matcherStatus bool) {
 		if !matched.Load() && matcherStatus {
 			if err := e.options.Output.WriteFailure(event); err != nil {
@@ -188,7 +204,7 @@ func (e *TemplateExecuter) Execute(ctx *scan.ScanContext) (bool, error) {
 		// in that case we can skip it, otherwise we've to show failure in
 		// case of matcher-status flag.
 		if !event.HasOperatorResult() && event.InternalEvent != nil {
-			lastMatcherEvent = event
+			setLastMatcherEvent(event)
 		} else {
 			var isGlobalMatchers bool
 			isGlobalMatchers, _ = event.InternalEvent["global-matchers"].(bool)
@@ -201,7 +217,7 @@ func (e *TemplateExecuter) Execute(ctx *scan.ScanContext) (bool, error) {
 			if wr && !isGlobalMatchers {
 				matched.Store(true)
 			} else {
-				lastMatcherEvent = event
+				setLastMatcherEvent(event)
 			}
 		}
 	}
@@ -229,7 +245,7 @@ func (e *TemplateExecuter) Execute(ctx *scan.ScanContext) (bool, error) {
 	}
 	ctx.LogError(errx)
 
-	if lastMatcherEvent != nil {
+	if lastMatcherEvent := getLastMatcherEvent(); lastMatcherEvent != nil {
 		lastMatcherEvent.Lock()
 		defer lastMatcherEvent.Unlock()
 
```

**File**: `pkg/tmplexec/generic/exec.go` (modified, +6/-1)
```diff
@@ -2,6 +2,7 @@ package generic
 
 //nolint:depguard // No depguard rules are configured, so its default list allows only the standard library.
 import (
+	"sync"
 	"sync/atomic"
 
 	"github.com/projectdiscovery/nuclei/v3/pkg/output"
@@ -63,8 +64,12 @@ func (g *Generic) ExecuteWithResults(ctx *scan.ScanContext) error {
 			}
 		}
 
+		// the callback is not concurrent safe, and the scan context no longer
+		// serializes it for us, so it carries its own lock
+		var callbackMu sync.Mutex
 		err := req.ExecuteWithResults(inputItem, dynamicValues, output.InternalEvent(previous.GetAll()), func(event *output.InternalWrappedEvent) {
-			// this callback is not concurrent safe so mutex should be used to synchronize
+			callbackMu.Lock()
+			defer callbackMu.Unlock()
 			if event == nil {
 				// ideally this should never happen since protocol exits on error and callback is not called
 				return
```

**File**: `pkg/tmplexec/multiproto/multi.go` (modified, +6/-0)
```diff
@@ -2,6 +2,7 @@ package multiproto
 
 import (
 	"strconv"
+	"sync"
 	"sync/atomic"
 
 	"github.com/projectdiscovery/nuclei/v3/pkg/output"
@@ -105,7 +106,12 @@ func (m *MultiProtocol) ExecuteWithResults(ctx *scan.ScanContext) error {
 		}
 		// FIXME: this hack of using hash to get templateCtx has known issues scan context based approach should be adopted ASAP
 		values := m.options.GetTemplateCtx(inputItem.MetaInput).GetAll()
+		// the callback is not concurrent safe, and the scan context no longer
+		// serializes it for us, so it carries its own lock
+		var callbackMu sync.Mutex
 		err := req.ExecuteWithResults(inputItem, output.InternalEvent(values), output.InternalEvent(previous.GetAll()), func(event *output.InternalWrappedEvent) {
+			callbackMu.Lock()
+			defer callbackMu.Unlock()
 			if event == nil {
 				return
 			}
```

---

### Incident Patch 2: `bbea176e` (2026-12-11)
**Commit Message**: fix(network): refuse to dial an address whose port is empty or zero (#8740)

* fix(network): refuse to dial an address whose port is empty or zero

A template that builds its address as {{Host}}:{{Port}} reaches a portless
address whenever the target names no port, and Go reads the empty port as
port 0, so the scan sends a SYN to port 0 and waits for an answer the target
never sends. The tcp protocol only refused an address with no colon, and the
javascript protocol's net.Open and net.OpenTLS dialed the same address.

ValidateDialAddress refuses an address whose port is empty or zero, and both
dial paths call it before any traffic leaves. Address resolution is
unchanged: {{Port}} keeps whatever value it has today.

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(network): guard the TLS and open-port dial paths too

Two paths reach the dialer without passing through the checks this branch
added, and both send traffic to port 0:

- openTLS dials through Fastdialer directly when there is no proxy and no
  explicit ServerName, so net.OpenTLS and net.OpenTLSWithOptions reached
  port 0 with the address unchanged. The address is now validated at the
  entry to openTLS, which cov

**File**: `pkg/js/libs/net/net.go` (modified, +12/-0)
```diff
@@ -178,6 +178,12 @@ func dialTargetHost(address string) string {
 // When an HTTP(S) proxy is present in context, TCP dials use HTTP CONNECT.
 // Misconfigured proxies return an error instead of silently dialing direct.
 func Dial(ctx context.Context, protocol, address string) (net.Conn, error) {
+	// A portless address is refused before any traffic leaves: Go dials an
+	// empty port as port 0, which the target never answers.
+	if err := protocolstate.ValidateDialAddress(address); err != nil {
+		return nil, err
+	}
+
 	executionId, err := executionIDFromContext(ctx)
 	if err != nil {
 		return nil, err
@@ -339,6 +345,12 @@ func tlsConfigFromOptions(address string, opts TLSOptions) (*tls.Config, error)
 }
 
 func openTLS(ctx context.Context, protocol, address string, opts TLSOptions) (*NetConn, error) {
+	// The direct path below dials through Fastdialer without going through
+	// Dial, so the address is validated here for every branch.
+	if err := protocolstate.ValidateDialAddress(address); err != nil {
+		return nil, err
+	}
+
 	timeout := getTimeoutFromContext(ctx)
 	config, err := tlsConfigFromOptions(address, opts)
 	if err != nil {
```

**File**: `pkg/js/libs/net/net_empty_port_test.go` (added, +49/-0)
```diff
@@ -0,0 +1,49 @@
+package net
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
+	"github.com/projectdiscovery/nuclei/v3/pkg/types"
+)
+
+// TestDialRejectsAddressWithoutPort covers an address whose port is empty or
+// zero. Go reads the empty port as port 0, so a dial sends a SYN to port 0 and
+// the template waits for a target that was never asked.
+func TestDialRejectsAddressWithoutPort(t *testing.T) {
+	opts := &types.Options{ExecutionId: "net-dial-empty-port-" + t.Name()}
+	require.NoError(t, protocolstate.Init(opts))
+	t.Cleanup(func() { protocolstate.Close(opts.ExecutionId) })
+
+	ctx := context.WithValue(context.Background(), "executionId", opts.ExecutionId) // nolint: staticcheck
+
+	for _, address := range []string{"127.0.0.1:", "[::1]:", "127.0.0.1:0"} {
+		t.Run(address, func(t *testing.T) {
+			_, err := Dial(ctx, "tcp", address)
+			require.Error(t, err)
+			require.Contains(t, err.Error(), "refusing to dial")
+		})
+	}
+}
+
+// TestOpenTLSRejectsAddressWithoutPort covers the TLS entry point, which dials
+// through Fastdialer directly when no proxy and no explicit ServerName are set,
+// so it does not reach Dial.
+func TestOpenTLSRejectsAddressWithoutPort(t *testing.T) {
+	opts := &types.Options{ExecutionId: "net-tls-empty-port-" + t.Name()}
+	require.NoError(t, protocolstate.Init(opts))
+	t.Cleanup(func() { protocolstate.Close(opts.ExecutionId) })
+
+	ctx := context.WithValue(context.Background(), "executionId", opts.ExecutionId) // nolint: staticcheck
+
+	for _, address := range []string{"127.0.0.1:", "127.0.0.1:0"} {
+		t.Run(address, func(t *testing.T) {
+			_, err := OpenTLS(ctx, "tcp", address)
+			require.Error(t, err)
+			require.Contains(t, err.Error(), "refusing to dial")
+		})
+	}
+}
```

**File**: `pkg/protocols/common/protocolstate/dial_address.go` (added, +32/-0)
```diff
@@ -0,0 +1,32 @@
+package protocolstate
+
+import (
+	"fmt"
+	"net"
+	"strconv"
+)
+
+// ValidateDialAddress rejects a host:port address whose port is empty or zero.
+//
+// Go reads an empty port as port 0, so a dial to "example.com:" sends a SYN to
+// port 0 and the caller waits for an answer the target never sends. A template
+// that builds its address as {{Host}}:{{Port}} reaches that address whenever the
+// target names no port. The address is refused here, before any traffic leaves.
+//
+// An address that is not in host:port form is left to the caller, which reports
+// it in its own words.
+func ValidateDialAddress(address string) error {
+	_, port, err := net.SplitHostPort(address)
+	if err != nil {
+		return nil
+	}
+
+	if port == "" {
+		return fmt.Errorf("address %q has an empty port: refusing to dial port 0", address)
+	}
+	if number, convErr := strconv.Atoi(port); convErr == nil && number == 0 {
+		return fmt.Errorf("address %q names port 0: refusing to dial", address)
+	}
+
+	return nil
+}
```

**File**: `pkg/protocols/network/request.go` (modified, +14/-0)
```diff
@@ -28,6 +28,7 @@ import (
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/helpers/responsehighlighter"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/hosterrorscache" //nolint:depguard // No depguard rules are configured, so its default list allows only the standard library.
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/interactsh"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/render"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/replacer"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/utils/vardump"
@@ -68,6 +69,12 @@ func (request *Request) getOpenPorts(target *contextargs.Context) ([]string, err
 			errs = append(errs, err)
 			continue
 		}
+		// The preflight dials every candidate port before executeAddress runs,
+		// so an address without a port is refused here as well.
+		if err := protocolstate.ValidateDialAddress(addr); err != nil {
+			errs = append(errs, err)
+			continue
+		}
 		if request.dialer == nil {
 			request.dialer, _ = networkclientpool.Get(request.options.Options, &networkclientpool.Configuration{})
 		}
@@ -331,6 +338,13 @@ func (request *Request) executeAddress(variables map[string]interface{}, actualA
 		request.options.Progress.IncrementErrorsBy(1)
 		return err
 	}
+	// An address that ends in a colon names no port, and Go reads the empty
+	// port as port 0, so it is refused here rather than dialed.
+	if err := protocolstate.ValidateDialAddress(actualAddress); err != nil {
+		request.options.Output.Request(request.options.TemplatePath, address, request.Type().String(), err)
+		request.options.Progress.IncrementErrorsBy(1)
+		return err
+	}
 	updatedTarget := input.Clone()
 	updatedTarget.MetaInput.Input = actualAddress
 
```

**File**: `pkg/protocols/network/request_empty_port_test.go` (added, +93/-0)
```diff
@@ -0,0 +1,93 @@
+package network //nolint:testpackage // it uses the unexported request helpers of this package
+
+//nolint:depguard // No depguard rules are configured, so its default list allows only the standard library.
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/internal/tests/testutils"
+	"github.com/projectdiscovery/nuclei/v3/pkg/input"
+	"github.com/projectdiscovery/nuclei/v3/pkg/output"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
+	templateTypes "github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
+)
+
+// runAddressRequest runs a network request whose template address is address
+// against target, and returns the error of the execution.
+//
+//nolint:exhaustruct,exhaustruct_v5 // fixtures keep zero-value defaults
+func runAddressRequest(t *testing.T, target, address string) error {
+	t.Helper()
+
+	return runAddressRequestWithPorts(t, target, address, "")
+}
+
+// runAddressRequestWithPorts is runAddressRequest with a template port list.
+func runAddressRequestWithPorts(t *testing.T, target, address, ports string) error {
+	t.Helper()
+
+	options := testutils.DefaultOptions.Copy()
+	options.SetExecutionID(t.Name())
+	testutils.Init(options)
+	t.Cleanup(func() { testutils.Cleanup(options) })
+
+	executerOpts := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{ID: "network-empty-port"})
+
+	request := &Request{
+		ID:       "network-empty-port",
+		Address:  []string{address},
+		Port:     ports,
+		ReadSize: 2,
+	}
+	require.NoError(t, request.Compile(executerOpts))
+
+	transformed := input.NewHelper().Transform(target, templateTypes.NetworkProtocol)
+
+	ctx := contextargs.NewWithInput(context.Background(), transformed)
+
+	return request.ExecuteWithResults(ctx, output.InternalEvent{}, output.InternalEvent{},
+		func(*output.InternalWrappedEvent) {})
+}
+
+// TestEmptyPortAddressIsNotDialed covers a template that builds its address
+// from {{Host}} and {{Port}} against a target that names no port. The rendered
+// address ends in a colon, which Go reads as port 0, so the kernel sends a SYN
+// to port 0 and the request never reaches the target.
+func TestEmptyPortAddressIsNotDialed(t *testing.T) {
+	tests := []struct {
+		name    string
+		target  string
+		address string
+	}{
+		{name: "host and port variables with a bare host target", target: "127.0.0.1", address: "{{Host}}:{{Port}}"},
+		{name: "address with a trailing colon", target: "127.0.0.1", address: "{{Hostname}}:"},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			err := runAddressRequest(t, tt.target, tt.address)
+			require.Error(t, err)
+			require.Contains(t, err.Error(), "refusing to dial")
+		})
+	}
+}
+
+// TestAddressWithPortIsDialed keeps the guard narrow: an address that names a
+// port still reaches the server.
+func TestAddressWithPortIsDialed(t *testing.T) {
+	port := serveReply(t, okReply)
+
+	require.NoError(t, runAddressRequest(t, "127.0.0.1:"+port, "{{Host}}:{{Port}}"))
+}
+
+// TestOpenPortPreflightDoesNotDialPortZero covers the preflight that runs when a
+// template lists more than one port: it dials each candidate before
+// executeAddress validates anything, so a target that pins port 0 must be
+// refused there too.
+func TestOpenPortPreflightDoesNotDialPortZero(t *testing.T) {
+	err := runAddressRequestWithPorts(t, "127.0.0.1:0", "{{Hostname}}", "80,443")
+	require.Error(t, err)
+	require.Contains(t, err.Error(), "refusing to dial")
+}
```

---

### Incident Patch 3: `43c76ae0` (2026-12-11)
**Commit Message**: fix(reporting): honour omit-raw in the elasticsearch, splunk and sarif exporters (#8707)

* fix(reporting): honour omit-raw in the elasticsearch and splunk exporters

Both exporters POST the event they are handed, and neither Options struct
declared omit-raw, so the key was accepted by the config parser and dropped:
the raw request, with its headers, cookies and body, went to the SIEM.

Add the option to both configurations and marshal a copy of the event with
Request and Response cleared, so the raw traffic is still available to the
other exporters configured for the same run.

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(sarif): honour omit-raw so the exported report drops the raw request

The sarif exporter never read omit-raw, so a report people share carried
the raw request, its headers and cookies, and the curl command built from
them. Clear Request and Response on a copy of the event, the same way the
other exporters do, and keep the copy so the json exporter in the same run
still has them.

Co-authored-by: GeneralTony007 <[REDACTED_EMAIL]>

* fix(reporting): carry -or from the command line into every exporter

-or sets OmitRaw on the reporting options, and repor

**File**: `internal/runner/options.go` (modified, +4/-1)
```diff
@@ -360,7 +360,10 @@ func createReportingOptions(options *types.Options) (*reporting.Options, error)
 		}
 	}
 	if options.SarifExport != "" {
-		reportingOptions.SarifExporter = &sarif.Options{File: options.SarifExport}
+		reportingOptions.SarifExporter = &sarif.Options{
+			File:    options.SarifExport,
+			OmitRaw: options.OmitRawRequests,
+		}
 	}
 	if options.JSONExport != "" {
 		reportingOptions.JSONExporter = &jsonexporter.Options{
```

**File**: `pkg/reporting/exporters/es/elasticsearch.go` (modified, +14/-1)
```diff
@@ -39,6 +39,8 @@ type Options struct {
 	Password string `yaml:"password"  validate:"required"`
 	// IndexName is the name of the elasticsearch index
 	IndexName string `yaml:"index-name"  validate:"required"`
+	// OmitRaw excludes the Request and Response from the results (helps with filesize)
+	OmitRaw bool `yaml:"omit-raw"`
 
 	HttpClient  *retryablehttp.Client `yaml:"-"`
 	ExecutionId string                `yaml:"-"`
@@ -54,6 +56,7 @@ type Exporter struct {
 	url            string
 	authentication string
 	elasticsearch  *http.Client
+	omitRaw        bool
 }
 
 // New creates and returns a new exporter for elasticsearch
@@ -120,13 +123,23 @@ func New(option *Options) (*Exporter, error) {
 		authentication: authentication,
 		elasticsearch:  client,
 	}
+	ei.omitRaw = option.OmitRaw
+
 	return ei, nil
 }
 
 // Export exports a passed result event to elasticsearch
 func (exporter *Exporter) Export(event *output.ResultEvent) error {
+	// Work on a copy: every exporter is handed the same event.
+	sent := *event
+	if exporter.omitRaw {
+		sent.Request = ""
+		sent.Response = ""
+		sent.CURLCommand = ""
+	}
+
 	d := data{
-		Event:     event,
+		Event:     &sent,
 		Timestamp: time.Now().Format(time.RFC3339),
 	}
 	b, err := json.Marshal(&d)
```

**File**: `pkg/reporting/exporters/es/omit_raw_test.go` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+package es
+
+import (
+	"io"
+	"net"
+	"net/http"
+	"net/http/httptest"
+	"strconv"
+	"testing"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/output"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
+	"github.com/projectdiscovery/nuclei/v3/pkg/types"
+	"github.com/stretchr/testify/require"
+	"gopkg.in/yaml.v3"
+)
+
+// omit-raw is the switch that keeps the raw request and response out of the
+// destination. Every exporter that sends the event to a remote system has to
+// honour it, or the switch is silently ignored and the raw traffic is shipped.
+func TestExportOmitRawDropsRequestAndResponse(t *testing.T) {
+	var body []byte
+	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		body, _ = io.ReadAll(r.Body)
+		w.WriteHeader(http.StatusOK)
+	}))
+	defer srv.Close()
+	host, portString, err := net.SplitHostPort(srv.Listener.Addr().String())
+	require.NoError(t, err)
+	port, err := strconv.Atoi(portString)
+	require.NoError(t, err)
+
+	opts := types.DefaultOptions()
+	opts.SetExecutionID("es-omit-raw")
+	require.NoError(t, protocolstate.Init(opts))
+	defer protocolstate.Close(opts.ExecutionId)
+
+	newExporter := func(t *testing.T, config string) *Exporter {
+		t.Helper()
+		var options Options
+		require.NoError(t, yaml.Unmarshal([]byte(config), &options))
+		options.Host, options.Port = host, port
+		options.Username, options.Password, options.IndexName = "user", "pass", "main"
+		options.ExecutionId = opts.ExecutionId
+		exporter, err := New(&options)
+		require.NoError(t, err)
+		return exporter
+	}
+
+	event := &output.ResultEvent{
+		TemplateID:  "t",
+		Request:     "GET /admin HTTP/1.1",
+		Response:    "HTTP/1.1 200 OK",
+		CURLCommand: "curl -H 'Cookie: session=secret' https://example.com/admin",
+	}
+
+	body = nil
+	require.NoError(t, newExporter(t, "omit-raw: true\n").Export(event))
+	require.NotContains(t, string(body), "GET /admin HTTP/1.1", "the raw request is sent although omit-raw is set")
+	require.NotContains(t, string(body), "HTTP/1.1 200 OK", "the raw response is sent although omit-raw is set")
+	require.NotContains(t, string(body), "session=secret", "the curl command is sent although omit-raw is set")
+
+	// the same event is still sent in full when the switch is off, and the
+	// exporter is handed the same event as every other exporter, so the copy
+	// must not clear it
+	body = nil
+	require.NoError(t, newExporter(t, "omit-raw: false\n").Export(event))
+	require.Contains(t, string(body), "GET /admin HTTP/1.1")
+	require.Equal(t, "GET /admin HTTP/1.1", event.Request, "the caller's event is left untouched")
+}
```

**File**: `pkg/reporting/exporters/sarif/omit_raw_test.go` (added, +60/-0)
```diff
@@ -0,0 +1,60 @@
+package sarif
+
+import (
+	"os"
+	"path/filepath"
+	"strings"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+	"gopkg.in/yaml.v3"
+)
+
+// A report with omit-raw set must not carry the curl command: it is a
+// rendering of the raw request, headers and cookies included. The option is
+// read from the same yaml key the other exporters use, so a config file or
+// -or on the command line reaches it.
+func TestExportOmitRawDropsCurlCommand(t *testing.T) {
+	for _, tc := range []struct {
+		name     string
+		omitRaw  string
+		wantCurl bool
+	}{
+		{"omit-raw set", "omit-raw: true\n", false},
+		{"omit-raw unset", "omit-raw: false\n", true},
+	} {
+		t.Run(tc.name, func(t *testing.T) {
+			path := filepath.Join(t.TempDir(), "report.sarif")
+			var options Options
+			require.NoError(t, yaml.Unmarshal([]byte("file: "+path+"\n"+tc.omitRaw), &options))
+
+			exporter, err := New(&options)
+			require.NoError(t, err)
+			require.NoError(t, exporter.Export(makeEvent()))
+			require.NoError(t, exporter.Close())
+
+			data, err := os.ReadFile(path)
+			require.NoError(t, err)
+			report := string(data)
+			require.Contains(t, report, "https://example.com/admin", "the finding itself must stay in the report")
+			require.Equal(t, tc.wantCurl, strings.Contains(report, "curl -X GET"),
+				"curl command present in the report with %q", strings.TrimSpace(tc.omitRaw))
+		})
+	}
+}
+
+// The exporter is handed the same event as every other exporter, so omitting
+// the curl command from the report must not strip it from the caller's event.
+func TestExportOmitRawDoesNotMutateEvent(t *testing.T) {
+	path := filepath.Join(t.TempDir(), "report.sarif")
+	var options Options
+	require.NoError(t, yaml.Unmarshal([]byte("file: "+path+"\nomit-raw: true\n"), &options))
+	exporter, err := New(&options)
+	require.NoError(t, err)
+
+	event := makeEvent()
+	require.NoError(t, exporter.Export(event))
+	require.NoError(t, exporter.Close())
+
+	require.Equal(t, "curl -X GET https://example.com/admin", event.CURLCommand)
+}
```

**File**: `pkg/reporting/exporters/sarif/sarif.go` (modified, +16/-1)
```diff
@@ -43,6 +43,9 @@ type Exporter struct {
 type Options struct {
 	// File is the file to export found sarif result to
 	File string `yaml:"file"`
+	// OmitRaw excludes the curl command, which is a rendering of the raw
+	// request, from the report
+	OmitRaw bool `yaml:"omit-raw"`
 }
 
 // defaultFile is used when no file is configured.
@@ -241,13 +244,25 @@ func (exporter *Exporter) Export(event *output.ResultEvent) error {
 
 	location := buildLocation(event, resultTarget)
 
+	// Work on a copy: every exporter is handed the same event. The curl
+	// command is a rendering of the raw request, headers and cookies
+	// included, so a report with omit-raw set must not carry it.
+	messageEvent := event
+	if exporter.options.OmitRaw {
+		trimmed := *event
+		trimmed.CURLCommand = ""
+		trimmed.Request = ""
+		trimmed.Response = ""
+		messageEvent = &trimmed
+	}
+
 	// vulnerability report/result
 	result := &sarif.Result{
 		RuleId:    ruleID,
 		RuleIndex: ruleIndex,
 		Level:     resultLevel,
 		Kind:      sarif.Open,
-		Message:   buildResultMessage(event, resultHeader, ruleID),
+		Message:   buildResultMessage(messageEvent, resultHeader, ruleID),
 		Locations: []sarif.Location{location},
 		Rule: sarif.ReportingDescriptorReference{
 			Id: ruleID,
```

**File**: `pkg/reporting/exporters/splunk/omit_raw_test.go` (added, +70/-0)
```diff
@@ -0,0 +1,70 @@
+package splunk
+
+import (
+	"io"
+	"net"
+	"net/http"
+	"net/http/httptest"
+	"strconv"
+	"testing"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/output"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
+	"github.com/projectdiscovery/nuclei/v3/pkg/types"
+	"github.com/stretchr/testify/require"
+	"gopkg.in/yaml.v3"
+)
+
+// omit-raw is the switch that keeps the raw request and response out of the
+// destination. Every exporter that sends the event to a remote system has to
+// honour it, or the switch is silently ignored and the raw traffic is shipped.
+func TestExportOmitRawDropsRequestAndResponse(t *testing.T) {
+	var body []byte
+	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		body, _ = io.ReadAll(r.Body)
+		w.WriteHeader(http.StatusOK)
+	}))
+	defer srv.Close()
+	host, portString, err := net.SplitHostPort(srv.Listener.Addr().String())
+	require.NoError(t, err)
+	port, err := strconv.Atoi(portString)
+	require.NoError(t, err)
+
+	opts := types.DefaultOptions()
+	opts.SetExecutionID("splunk-omit-raw")
+	require.NoError(t, protocolstate.Init(opts))
+	defer protocolstate.Close(opts.ExecutionId)
+
+	newExporter := func(t *testing.T, config string) *Exporter {
+		t.Helper()
+		var options Options
+		require.NoError(t, yaml.Unmarshal([]byte(config), &options))
+		options.Host, options.Port = host, port
+		options.Token, options.IndexName = "token", "main"
+		options.ExecutionId = opts.ExecutionId
+		exporter, err := New(&options)
+		require.NoError(t, err)
+		return exporter
+	}
+
+	event := &output.ResultEvent{
+		TemplateID:  "t",
+		Request:     "GET /admin HTTP/1.1",
+		Response:    "HTTP/1.1 200 OK",
+		CURLCommand: "curl -H 'Cookie: session=secret' https://example.com/admin",
+	}
+
+	body = nil
+	require.NoError(t, newExporter(t, "omit-raw: true\n").Export(event))
+	require.NotContains(t, string(body), "GET /admin HTTP/1.1", "the raw request is sent although omit-raw is set")
+	require.NotContains(t, string(body), "HTTP/1.1 200 OK", "the raw response is sent although omit-raw is set")
+	require.NotContains(t, string(body), "session=secret", "the curl command is sent although omit-raw is set")
+
+	// the same event is still sent in full when the switch is off, and the
+	// exporter is handed the same event as every other exporter, so the copy
+	// must not clear it
+	body = nil
+	require.NoError(t, newExporter(t, "omit-raw: false\n").Export(event))
+	require.Contains(t, string(body), "GET /admin HTTP/1.1")
+	require.Equal(t, "GET /admin HTTP/1.1", event.Request, "the caller's event is left untouched")
+}
```

**File**: `pkg/reporting/exporters/splunk/splunkhec.go` (modified, +14/-1)
```diff
@@ -31,6 +31,8 @@ type Options struct {
 	// Token for HEC instance
 	Token     string `yaml:"token"  validate:"required"`
 	IndexName string `yaml:"index-name"  validate:"required"`
+	// OmitRaw excludes the Request and Response from the results (helps with filesize)
+	OmitRaw bool `yaml:"omit-raw"`
 
 	HttpClient  *retryablehttp.Client `yaml:"-"`
 	ExecutionId string                `yaml:"-"`
@@ -45,6 +47,7 @@ type Exporter struct {
 	url            string
 	authentication string
 	splunk         *http.Client
+	omitRaw        bool
 }
 
 // New creates and returns a new exporter for splunk
@@ -109,13 +112,23 @@ func New(option *Options) (*Exporter, error) {
 		authentication: authentication,
 		splunk:         client,
 	}
+	ei.omitRaw = option.OmitRaw
+
 	return ei, nil
 }
 
 // Export exports a passed result event to Splunk
 func (exporter *Exporter) Export(event *output.ResultEvent) error {
+	// Work on a copy: every exporter is handed the same event.
+	sent := *event
+	if exporter.omitRaw {
+		sent.Request = ""
+		sent.Response = ""
+		sent.CURLCommand = ""
+	}
+
 	// creating a request
-	d := data{Event: event}
+	d := data{Event: &sent}
 	b, err := json.Marshal(&d)
 	if err != nil {
 		return err
```

**File**: `pkg/reporting/omit_raw_cli_test.go` (added, +110/-0)
```diff
@@ -0,0 +1,110 @@
+package reporting
+
+import (
+	"io"
+	"net"
+	"net/http"
+	"net/http/httptest"
+	"strconv"
+	"strings"
+	"testing"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/output"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
+	"github.com/projectdiscovery/nuclei/v3/pkg/reporting/exporters/es"
+	"github.com/projectdiscovery/nuclei/v3/pkg/reporting/exporters/splunk"
+	"github.com/projectdiscovery/nuclei/v3/pkg/types"
+	"github.com/stretchr/testify/require"
+)
+
+// -or is a command line flag, and the splunk and elasticsearch exporters are
+// configured in the report config file, so the flag has to reach them through
+// the reporting options or the command line route keeps sending raw traffic.
+func TestCommandLineOmitRawReachesSplunkExporter(t *testing.T) {
+	var posted []byte
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		posted, _ = io.ReadAll(r.Body)
+		w.WriteHeader(http.StatusOK)
+	}))
+	defer server.Close()
+	host, port := hostPort(t, server.URL)
+
+	client, err := New(&Options{
+		OmitRaw:     true,
+		ExecutionId: executionID(t),
+		SplunkExporter: &splunk.Options{
+			Host:      host,
+			Port:      port,
+			Token:     "token",
+			IndexName: "nuclei",
+		},
+	}, "", true)
+	require.NoError(t, err)
+	require.NoError(t, client.CreateIssue(rawEvent()))
+	client.Close()
+
+	require.NotEmpty(t, posted, "the exporter must have sent the event")
+	require.NotContains(t, string(posted), "GET / HTTP/1.1", "the raw request must not reach the endpoint with -or")
+	require.NotContains(t, string(posted), "HTTP/1.1 200 OK", "the raw response must not reach the endpoint with -or")
+}
+
+func TestCommandLineOmitRawReachesElasticsearchExporter(t *testing.T) {
+	var posted []byte
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		posted, _ = io.ReadAll(r.Body)
+		w.WriteHeader(http.StatusOK)
+	}))
+	defer server.Close()
+	host, port := hostPort(t, server.URL)
+
+	client, err := New(&Options{
+		OmitRaw:     true,
+		ExecutionId: executionID(t),
+		ElasticsearchExporter: &es.Options{
+			Host:      host,
+			Port:      port,
+			Username:  "user",
+			Password:  "pass",
+			IndexName: "nuclei",
+		},
+	}, "", true)
+	require.NoError(t, err)
+	require.NoError(t, client.CreateIssue(rawEvent()))
+	client.Close()
+
+	require.NotEmpty(t, posted, "the exporter must have sent the event")
+	require.NotContains(t, string(posted), "GET / HTTP/1.1", "the raw request must not reach the endpoint with -or")
+	require.NotContains(t, string(posted), "HTTP/1.1 200 OK", "the raw response must not reach the endpoint with -or")
+}
+
+// executionID initialises the dialers the exporters dial through, the way the
+// runner does before it builds the reporting client.
+func executionID(t *testing.T) string {
+	t.Helper()
+	options := types.DefaultOptions()
+	options.SetExecutionID(t.Name())
+	require.NoError(t, protocolstate.Init(options))
+	t.Cleanup(func() { protocolstate.Close(options.ExecutionId) })
+	return options.ExecutionId
+}
+
+func rawEvent() *output.ResultEvent {
+	return &output.ResultEvent{
+		TemplateID:  "test-template",
+		Matched:     "https://example.com/admin",
+		Host:        "example.com",
+		Type:        "http",
+		Request:     "GET / HTTP/1.1\r\nHost: example.com\r\nCookie: session=secret\r\n\r\n",
+		Response:    "HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\nhello",
+		CURLCommand: "curl -H 'Cookie: session=secret' https://example.com/",
+	}
+}
+
+func hostPort(t *testing.T, rawURL string) (string, int) {
+	t.Helper()
+	host, portString, err := net.SplitHostPort(strings.TrimPrefix(rawURL, "http://"))
+	require.NoError(t, err)
+	port, err := strconv.Atoi(portString)
+	require.NoError(t, err)
+	return host, port
+}
```

#### Recent Merged Pull Requests:
- **PR #8740** (2026-12-11): fix(network): refuse to dial an address whose port is empty or zero (@hakarrr)
- **PR #8739** (closed): feat(input): add -strict-probe to skip targets the http probe found no web service for (@hakarrr)
- **PR #8736** (2026-12-11): fix(scan): call the scan context callbacks outside its lock (@hakarrr)
- **PR #8734** (2026-12-11): fix(output): keep stored responses of different hosts in different files (@hakarrr)
- **PR #8730** (2026-12-11): fix(projectfile): drop the whole interactsh host before hashing a request (@hakarrr)
- **PR #8726** (2026-12-10): fix(file): scan a folder with no-recursive and expand a wildcard to its directories (@hakarrr)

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

## X. scan): call the scan context callbacks outside its lock

**RULE**:
When implementing operations in `pkg/core/workflow_execute_test.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `93f30d63`: scan): call the scan context callbacks outside its lock. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/core/workflow_execute_test.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"strconv"
	"sync"

// A workflow step whose template runs its requests in parallel logs each result
// on the step's context from a different goroutine, so the step's OnResult
// callback runs on all of them at once. That callback writes the step's
// firstMatched flag and the extracts on the shared input, which is only safe
// while the context calls its hooks one at a time.
func TestWorkflowStepCallbacksAreSerialized(t *testing.T) {
	progressBar, _ := progress.NewStatsTicker(0, false, false, false, 0)

	stepExecuter := &mockExecuter{result: true}
	stepExecuter.executeScanHook = func(ctx *scan.ScanContext) {
		var wg sync.WaitGroup
		for i := 0; i < 20; i++ {
			wg.Add(1)
			go func(i int) {
				defer wg.Done()
				ctx.LogEvent(&output.InternalWrappedEvent{
					OperatorsResult: &operators.Result{
						Matches:  map[string][]string{"tomcat": {}},
						Extracts: map[string][]string{"whoami": {strconv.Itoa(i)}},
					},
					Results: []*output.ResultEvent{{}},
				})
			}(i)
		}
		wg.Wait()
	}

	workflow := &workflows.Workflow{
		Options: &protocols.ExecutorOptions{Options: &types.Options{TemplateThreads: 10}},
		Workflows: []*workflows.WorkflowTemplate{{
			Executers: []*workflo
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `93f30d63` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
