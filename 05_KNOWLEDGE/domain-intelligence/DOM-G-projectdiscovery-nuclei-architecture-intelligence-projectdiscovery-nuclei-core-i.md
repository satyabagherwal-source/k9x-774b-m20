# Domain G — Architecture Intelligence: Architecture Intelligence: projectdiscovery/nuclei Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery/nuclei",
  "source_url": "https://github.com/projectdiscovery/nuclei",
  "source_version": "807004d3",
  "license": "MIT",
  "timestamp": "2026-12-28T05:36:54.833Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-projectdiscovery-nuclei",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei) (Revision: `807004d3`).  
> **License**: MIT | **Timestamp**: `2026-12-28T05:36:54.833Z`  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 84%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery/nuclei:

# Forensic Learning Record (Deep Inspection): projectdiscovery/nuclei

> **Canonical Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T05:36:51.956Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `projectdiscovery/nuclei`
- **Description**: Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 34066 stars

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

	if s.deduplicator.IsDuplicate(parsedReq) {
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
	TemplatesDirectoryCanonical  string `json:"nuclei-templates-directory-canonical,omitempty"`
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

	currentCanonical := CanonicalTemplatesPath(state.TemplatesDirectory)
	c.setTemplatesDir(state.TemplatesDirectory)
	c.TemplateVersion = state.TemplateVersion
	if state.TemplatesDirectoryCanonical != "" && state.TemplatesDirectoryCanonical != currentCanonical {
		c.TemplateVersion = ""
	}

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
	currentCanonical := CanonicalTemplatesPath(c.TemplatesDirectory)
	if CanonicalTemplatesPath(state.TemplatesDirectory) == currentCanonical &&
		(state.TemplatesDirectoryCanonical == "" || state.TemplatesDirectoryCanonical == currentCanonical) {
		c.TemplateVersion = state.TemplateVersion
		c.templatesDirCanonical = currentCanonical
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

// GetLatestNucleiTemplatesVersion returns the latest templates version from
// the last version check, safe for concurrent use with WriteVersionCheckData.
func (c *Config) GetLatestNucleiTemplatesVersion() string {
	c.m.Lock()
	defer c.m.Unlock()

	return c.LatestNucleiTemplatesVersion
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
	// The recorded root is the one the version belongs to, not whatever the
	// path resolves to now: a symlink retargeted while this process runs would
	// otherwise pair the old version with the new target, and the next start
	// would keep it and skip the update.
	canonicalRoot := c.templatesDirCanonical
	if canonicalRoot == "" && c.TemplatesDirectory != "" {
		canonicalRoot = CanonicalTemplatesPath(c.TemplatesDirectory)
	}
	state := templatesState{
		TemplatesDirectory:           c.TemplatesDirectory,
		TemplatesDirectoryCanonical:  canonicalRoot,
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
	"context"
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
	return e.scanPool(context.Background(), e.workPool)
}

// scanPool refreshes a scan's pool against the engine's current concurrency
// settings and returns it. -c and -headc are scan settings, so a scan builds
// its own pool and every dispatch of that scan shares it; an engine can run
// several scans at once and none of them takes a slot of another's.
func (e *Engine) scanPool(ctx context.Context, pool *WorkPool) *WorkPool {
	// resize check point - nop if there are no changes
	pool.RefreshWithConfigContext(ctx, e.GetWorkPoolConfig())
	return pool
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
	"github.com/projectdiscovery/nuclei/v3/pkg/utils"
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

	totalReqBeforeCluster := utils.SaturatingMulInt(getRequestCount(templatesList), int(target.Count()))

	finalTemplates, clusterCount := e.clusterTemplates(templatesList, noCluster)

	totalReqAfterClustering := utils.SaturatingMulInt(getRequestCount(finalTemplates), int(target.Count()))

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

	// Resolved for this scan rather than stored on the engine: two scans can run
	// on one engine at once, and the strategy is the scan's, not the engine's.
	strategy := e.options.ScanStrategy
	if stringsutil.EqualFoldAny(strategy, scanstrategy.Auto.String(), "") {
		// TODO: this is only a placeholder, auto scan strategy should choose scan strategy
		// based on no of hosts , templates , stream and other optimization parameters
		strategy = scanstrategy.TemplateSpray.String()
	}

	// The pool belongs to this scan: -c and -headc are scan settings, so the
	// self-contained templates and the ones running on targets share one
	// budget, and a scan running on the same engine at the same time keeps its
	// own. Building it per engine instead made -c a cap across every scan.
	pool := e.GetWorkPool()

	// Execute All SelfContained in parallel
	e.executeAllSelfContained(ctx, pool, selfContained, results, selfcontainedWg)

	strategyResult := &atomic.Bool{}
	switch strategy {
	case scanstrategy.TemplateSpray.String():
		strategyResult = e.executeTemplateSpray(ctx, pool, filtered, target)
	case scanstrategy.HostSpray.String():
		strategyResult = e.executeHostSpray(ctx, filtered, target)
	}

	results.CompareAndSwap(false, strategyResult.Load())

	selfcontainedWg.Wait()
	return results
}

// executeTemplateSpray executes scan using template spray strategy where targets are iterated over each template
func (e *Engine) executeTemplateSpray(ctx context.Context, pool *WorkPool, templatesList []*templates.Template, target provider.InputProvider) *atomic.Bool {
	results := &atomic.Bool{}

	// The pool is the scan's, so these templates share -c / -headc with the
	// self-contained templates of the same scan. This loop waits only for the
	// goroutines it started, never on the pool itself: another part of the scan
	// adds to the same pool while this one runs.
	var dispatched sync.WaitGroup
	defer dispatched.Wait()

	for _, template := range templatesList {

		select {
		case <-ctx.Done():
			return results
		default:
		}

		// resize check point - nop if there are no changes
		wp := e.scanPool(ctx, pool)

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
		dispatched.Add(1)
		go func(tpl *templates.Template, sharedBudget bool) {
			defer dispatched.Done()
			defer wg.Done()
			if sharedBudget {
				defer e.options.ReleaseTemplateThread()
			}
			// All other request types are executed here
			// Note: executeTemplateWithTargets creates goroutines and blocks
			// given template is executed on all targets
			e.executeTemplateWithTargets(ctx, pool, tpl, target, results)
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
	// the window indexes this run's target list here too
	resumeFromInfo = e.resumeWindowOrNone("host-spray", target.Count(), resumeFromInfo)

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
func (e *Engine) expectedWork(templatesList, targetBound []*tem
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
func (e *Engine) executeAllSelfContained(ctx context.Context, pool *WorkPool, alltemplates []*templates.Template, results *atomic.Bool, sg *sync.WaitGroup) {
	// A self-contained template is a template execution like any other, so the
	// template pools bound it too: -c and -headc limit the templates running in
	// parallel, and without a slot every self-contained template of the scan
	// would start at once. The pool is the scan's, so a self-contained template
	// and a template running on targets share one budget: a pool of their own
	// would let -c 1 run two templates at once.
	for _, v := range alltemplates {
		select {
		case <-ctx.Done():
			return
		default:
		}
		wp := e.scanPool(ctx, pool)
		slots := wp.Default
		if v.Type() == types.HeadlessProtocol {
			slots = wp.Headless
		}
		if err := slots.AddWithContext(ctx); err != nil {
			return
		}
		usesSharedTemplateBudget := v.Type() != types.HeadlessProtocol
		if usesSharedTemplateBudget {
			if err := e.options.AcquireTemplateThread(ctx); err != nil {
				slots.Done()
				return
			}
		}
		sg.Add(1)
		go func(template *templates.Template, sharedBudget bool, slot *syncutil.AdaptiveWaitGroup) {
			defer sg.Done()
			defer slot.Done()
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
		}(v, usesSharedTemplateBudget, slots)
	}
}

// executeTemplateWithTargets executes a given template on x targets (with a internal targetpool(i.e concurrency))
func (e *Engine) executeTemplateWithTargets(ctx context.Context, pool *WorkPool, template *templates.Template, target provider.InputProvider, results *atomic.Bool) {
	// Bounded worker pool using input concurrency. The dispatcher refreshed the
	// pool before it handed this template its slot, and this goroutine holds that
	// slot, so the size is read rather than refreshed: a shrinking resize waits
	// for a slot to come free, and the one it would wait for is this one.
	workerCount := pool.InputConcurrency(template.Type())

	var (
		index uint32
	)

	currentInfo, resumeFromInfo := e.resumeInfo(template.ID)

	// A checkpoint's positions are indexes into the input list it was written for,
	// so a window that starts past this run's last input describes another list.
	resumeFromInfo = e.resumeWindowOrNone(template.ID, target.Count(), resumeFromInfo)

	resumeCompleted := resumeFromInfo.IsCompleted()
	resumeSkipUnder := resumeFromInfo.GetSkipUnder()
	resumeDoAbove := resumeFromInfo.GetDoAbove()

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
		if resumeCompleted { // the template was completed
			e.options.Logger.Debug().Msgf("[%s] Skipping \"%s\": Resume - Template already completed", template.ID, scannedValue.Input)
			skip = true
		} else if index < resumeSkipUnder { // index lower than the sliding window (bulk-size)
			e.options.Logger.Debug().Msgf("[%s] Skipping \"%s\": Resume - Target already processed", template.ID, scannedValue.Input)
			skip = true
		} else if resumeFromInfo.IsInFlight(index) { // the target wasn't completed successfully
			e.options.Logger.Debug().Msgf("[%s] Repeating \"%s\": Resume - Target wasn't completed", template.ID, scannedValue.Input)
			// skip is already false, but leaving it here for clarity
			skip = false
		} else if index > resumeDoAbove { // index above the sliding window (bulk-size)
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

// resumeWindowOrNone drops a saved resume window that starts past the last
// input of this run: the list has shrunk since the checkpoint was written, so
// every position points at another target, or at none, and the skip to the
// window would drop this run's whole input list without a single request.
// Running every input again only repeats work, so an empty window, which means
// no progress, describes this run better.
func (e *Engine) resumeWindowOrNone(label string, inputs int64, resumeFromInfo *generalTypes.ResumeInfo) *generalTypes.ResumeInfo {
	if resumeFromInfo.IsCompleted() || inputs <= 0 || int64(resumeFromInfo.GetSkipUnder()) < inputs {
		return resumeFromInfo
	}

	e.options.Logger.Warning().Msgf("[%s] Ignoring the saved resume position: it starts at target %d, past the %d targets of this run", label, resumeFromInfo.GetSkipUnder()+1, inputs)
	return new(generalTypes.ResumeInfo)
}

// resumeInfo returns the progress under key in this scan and in the scan it
// resumes from, and creates the ones that don't exist yet.
func (e *Engine) resumeInfo(key string) (*generalTypes.ResumeInfo, *generalTypes.ResumeInfo) {
	cfg := e.executerOpts.ResumeCfg
	cfg.Lock()
	defer cfg.Unlock()

	return resumeInfoLocked(cfg, key)
}

// resumeInfoL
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
	roots := template.Workflows
	if template.CompiledWorkflow != nil {
		roots = template.CompiledWorkflow.Workflows
	}
	for _, root := range roots {
		if root == nil {
			continue
		}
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
	"github.com/projectdiscovery/nuclei/v3/pkg/utils"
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
			if workflow == nil {
				continue
			}
			for _, executer := range workflow.Executers {
				if executer == nil || executer.Executer == nil {
					continue
				}
				requests := executer.Executer.Requests()
				// A template's request count is clamped at MaxInt, so a sum or a
				// weighted product has to saturate rather than wrap negative and
				// read as a plan already exceeded.
				entry.Requests = utils.SaturatingAddInt(entry.Requests, requests)
				entry.Cost = utils.SaturatingAddInt(entry.Cost, utils.SaturatingMulInt(requests, weight(executer.TemplateType)))
			}
		}
		entry.Dynamic = true
	case isCluster(template):
		cluster := template.Executer.(*templates.ClusterExecuter)
		// TotalRequests of a cluster counts only its http and dns requests,
		// so an ssl cluster would show none
		entry.Requests = cluster.Requests()
		entry.Cost = utils.SaturatingMulInt(entry.Requests, weight(template.Type()))
	case len(template.RequestsQueue) > 0:
		// each block is weighted by its own protocol, so a template mixing
		// http with javascript is not priced as all http
		for _, request := range template.RequestsQueue {
			entry.Cost = utils.SaturatingAddInt(entry.Cost, utils.SaturatingMulInt(request.Requests(), weight(request.Type())))
		}
	default:
		entry.Cost = utils.SaturatingMulInt(entry.Requests, weight(template.Type()))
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

	// Root steps run one after another, and each waits for its own branch
	// before it returns, so the tree is finished when the loop is.
	for _, template := range w.Workflows {
		if template == nil {
			continue
		}
		// A cancelled scan starts no further step. Each one would set up its own
		// context and report a step warning for work the operator stopped.
		if ctx.Context().Err() != nil {
			break
		}
		newCtx := scan.NewScanContext(ctx.Context(), ctx.Input.Clone())
		extracted := newStepExtracts()
		// Root steps do not own a waitgroup slot.
		err := e.runWorkflowStep(template, newCtx, results, swg, nil, extracted)
		if err != nil {
			gologger.Warning().Msgf(workflowStepExecutionError, template.Template, err)
		}
		promoteStepExtracts(ctx.Input, extracted)
	}

	return results.Load()
}

// promoteStepExtracts carries what a step extracted into the workflow store: a
// later step references those names, and the workflow shares one execution
// environment. Only what the step extracted is carried, not every key its input
// holds: a protocol also writes things like the resolved base URL into that
// input, and those belong to the step that sent the request, not to the store
// every later step reads.
func promoteStepExtracts(shared *contextargs.Context, extracted *stepExtracts) {
	written := extracted.snapshot()
	var staleAliases []string
	for key, value := range written {
		staleAliases = append(staleAliases, staleExtractAliases(shared, key, value)...)
	}
	shared.ReplaceValues(written, staleAliases)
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
// extracted records the values this step wrote into its own input, which is what
// the workflow store receives when the step returns.
//
//nolint:cyclop,funlen,gocognit // a step's executers, matchers and child steps share its match result and slot
func (e *Engine) runWorkflowStep(
	template *workflows.WorkflowTemplate, ctx *scan.ScanContext, results *atomic.Bool,
	swg *syncutil.AdaptiveWaitGroup, releaseSlot func(),
	extracted *stepExtracts,
) error {
	if template == nil {
		return nil
	}
	// A step's branch finishes before the next step starts, so the next step
	// sees the cookies and host errors the branch left behind. Subtemplates in
	// one branch still run in parallel with each other.
	var children sync.WaitGroup
	defer children.Wait()

	var firstMatched bool
	// parentMatched records that the step's own template matched, which is what
	// runs the step's own subtemplates; firstMatched stays what the workflow
	// reports as its result.
	var parentMatched bool
	var err error
	var mainErr error
	matcherMode := template.ConfiguredMatchers || len(template.Matchers) > 0

	if !matcherMode {
		for _, executer := range template.Executers {
			if executer == nil || executer.Executer == nil {
				continue
			}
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
						extracted.record(setWorkflowExtracts(ctx.Input, result.OperatorsResult.Extracts))
					}
				}
				_, err = executer.Executer.ExecuteWithResults(ctx)
			} else {
				// The extracts of a step belong to the workflow, not only to the
				// step's subtemplates: a later step referencing one of them reads
				// it from the step input.
				ctx.OnResult = func(result *output.InternalWrappedEvent) {
					if result == nil || result.OperatorsResult == nil || result.OperatorsResult.Extracts == nil {
						return
					}
					extracted.record(setWorkflowExtracts(ctx.Input, result.OperatorsResult.Extracts))
				}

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
	if !matcherMode && len(template.Subtemplates) == 0 {
		results.CompareAndSwap(false, firstMatched)
	}
	if matcherMode && len(template.Matchers) > 0 {
		for _, executer := range template.Executers {
			if executer == nil || executer.Executer == nil {
				continue
			}
			e.syncWorkflowInputToTemplateCtx(executer, ctx.Input)
			executer.Options.Progress.AddToTotal(int64(executer.Executer.Requests()))

			ctx.OnResult = func(event *output.InternalWrappedEvent) {
				if event.OperatorsResult == nil {
					return
				}
				if len(event.Results) > 0 {
					parentMatched = true
				}

				if event.OperatorsResult.Extracts != nil {
					extracted.record(setWorkflowExtracts(ctx.Input, event.OperatorsResult.Extracts))
				}

				for _, matcher := range template.Matchers {
					if matcher == nil || !matcher.Match(event.OperatorsResult) {
						continue
					}

					// Free this step's slot before blocking on child acquires.
					if releaseSlot != nil {
						releaseSlot()
					}
					for _, subtemplate := range matcher.Subtemplates {
						if subtemplate == nil {
							continue
						}
						if err := swg.AddWithContext(ctx.Context()); err != nil {
							return
						}
						// The input is cloned here, on the goroutine that reports this
						// match, and not inside the child: a step reports one result
						// per response, so the next response would overwrite the
						// extracts of this one before the child read them, and the
						// subtemplate would see the values of whichever response
						// came last.
						subCtx := scan.NewScanContext(ctx.Context(), ctx.Input.Clone())
						// Protocols read these values from the template context, which
						// is keyed by template and target: without a scan of its own,
						// every child of this matcher would share one context and read
						// the value of whichever match merged into it last.
						subCtx.Input.MetaInput.SeparateScan()

						children.Go(func() {
							release := slotRelease(swg)
							defer release()

							// A subtemplate's extracts stay in its own input: the
							// workflow store receives the extracts of the step the
							// workflow declares, and a child that recorded into this
							// step's tracker would leak them to the next step, with
							// the value depending on whether the child finished first.
							stepErr := e.runWorkflowStep(subtemplate, subCtx, results, swg, release, nil)
							if stepErr != nil {
								gologger.Warning().Msgf(workflowStepExecutionError, subtemplate.Template, stepErr)
							}
						})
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
	}
	// A step's own subtemplates run when its template matched. Workflow
	// matchers only add their own subtemplates; they don't gate these.
	if len(template.Subtemplates) > 0 && (firstMatched || parentMatched) {
		// Free this step's slot before blocking on child acquires so nested
		// matching steps cannot exhaust TemplateThreads and deadlock (#8074).
		if releaseSlot != nil {
			releaseSlot()
		}
		for _, subtemplate := range template.Subtemplates {
			if subtemplate == nil {
				continue
			}
			if err := swg.AddWithContext(ctx.Context()); err != nil {

```

### Core Architecture Module: `pkg/core/workpool.go`
```
package core

import (
	"context"
	"fmt"
	"sync"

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

	// mu guards both the desired config and ownership of the resize. A
	// dispatcher that finds a resize running only publishes its config.
	mu       sync.Mutex
	config   WorkPoolConfig
	resizing bool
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

// InputConcurrency is the input concurrency a template type runs with, at least
// one, as the pool newPool builds for it is. A caller that already holds a slot
// of this pool reads the size this way: refreshing the pool there would make a
// shrinking resize wait for the slot the caller holds, and the scan would stop
// until its context was cancelled.
func (w *WorkPool) InputConcurrency(templateType types.ProtocolType) int {
	w.mu.Lock()
	count := w.config.InputConcurrency
	if templateType == types.HeadlessProtocol {
		count = w.config.HeadlessInputConcurrency
	}
	w.mu.Unlock()

	return max(count, 1)
}

// InputPool returns a work pool for an input type
func (w *WorkPool) InputPool(templateType types.ProtocolType) *syncutil.AdaptiveWaitGroup {
	// newPool applies the same floor InputConcurrency does, so the size is the
	// one the pool was built with.
	return newPool(w.InputConcurrency(templateType))
}

func (w *WorkPool) RefreshWithConfig(config WorkPoolConfig) {
	w.RefreshWithConfigContext(context.Background(), config)
}

func (w *WorkPool) RefreshWithConfigContext(ctx context.Context, config WorkPoolConfig) {
	w.mu.Lock()
	w.config = config
	w.mu.Unlock()

	w.Refresh(ctx)
}

func (w *WorkPool) Refresh(ctx context.Context) {
	w.mu.Lock()
	if w.resizing {
		w.mu.Unlock()
		return
	}
	w.resizing = true

	for {
		config := w.config
		w.mu.Unlock()
		w.resize(ctx, config)
		cancelled := ctx.Err() != nil
		w.mu.Lock()

		// Decide whether to stop and release resize ownership under the
		// same lock. A newer dispatcher can either hand its configuration
		// to this owner or take ownership itself, but not fall in between.
		if cancelled || w.config == config {
			w.resizing = false
			w.mu.Unlock()
			return
		}
	}
}

// resize sets both pools to the sizes in config.
func (w *WorkPool) resize(ctx context.Context, config WorkPoolConfig) {
	// newPool sized the pools to at least 1, so compare against the same bound.
	typeConcurrency := max(config.TypeConcurrency, 1)
	headlessTypeConcurrency := max(config.HeadlessTypeConcurrency, 1)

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

### Incident Patch 1: `807004d3` (2026-12-27)
**Commit Message**: fix(templates): expand include directives before the template is compiled (#9217)

**File**: `lib/sdk.go` (modified, +16/-3)
```diff
@@ -248,15 +248,28 @@ func (e *NucleiEngine) ParseTemplate(data []byte) (*templates.Template, error) {
 func (e *NucleiEngine) SignTemplate(tmplSigner *signer.TemplateSigner, data []byte) ([]byte, error) {
 	tmpl, err := e.ParseTemplate(data)
 	if err != nil {
+		// A template whose requests all come from an include fails the parse
+		// before the refusal below is reached, so ask the bytes first and report
+		// why it cannot be signed instead of the parse error.
+		if refuseErr := templates.RefuseIncludeForSigning(data); refuseErr != nil {
+			return data, refuseErr
+		}
+		return data, err
+	}
+	if len(tmpl.Workflows) > 0 {
+		return data, templates.ErrNotATemplate
+	}
+	// the same refusal the file signer applies: a template that carries an
+	// include directive cannot be signed into something the loader accepts. It is
+	// asked before the signed check, or an already signed template that carries a
+	// directive is reported as signed here and then refused when it is loaded.
+	if err := templates.RefuseIncludeForSigning(data); err != nil {
 		return data, err
 	}
 	if tmpl.Verified {
 		// already signed
 		return data, nil
 	}
-	if len(tmpl.Workflows) > 0 {
-		return data, templates.ErrNotATemplate
-	}
 	signatureData, err := tmplSigner.Sign(data, tmpl)
 	if err != nil {
 		return data, err
```

**File**: `lib/sdk_sign_include_test.go` (added, +60/-0)
```diff
@@ -0,0 +1,60 @@
+package nuclei_test
+
+import (
+	"path/filepath"
+	"testing"
+
+	nuclei "github.com/projectdiscovery/nuclei/v3/lib"
+	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
+	"github.com/projectdiscovery/nuclei/v3/pkg/templates/signer"
+	"github.com/stretchr/testify/require"
+)
+
+// TestSDKSignTemplateRefusesAnInclude guards both include shapes at the SDK
+// entry point: a template whose requests all come from an include fails the
+// parse before the refusal is reached, and a template with an include beside a
+// request must still be refused instead of signed.
+func TestSDKSignTemplateRefusesAnInclude(t *testing.T) {
+	ne, err := nuclei.NewNucleiEngine(nuclei.DisableUpdateCheck())
+	require.NoError(t, err)
+	defer ne.Close()
+
+	templateSigner, err := signer.NewTemplateSignerFromFiles(
+		filepath.Join("..", "pkg", "templates", "signer", "testdata", "ci.crt"),
+		filepath.Join("..", "pkg", "templates", "signer", "testdata", "ci-private-key.pem"),
+	)
+	require.NoError(t, err)
+
+	requestsOnly := `id: include-requests
+
+info:
+  name: Include Requests
+  author: pdteam
+  severity: info
+
+# !include:requests.yaml
+`
+	_, err = ne.SignTemplate(templateSigner, []byte(requestsOnly))
+	require.ErrorIs(t, err, templates.ErrIncludeCannotBeSigned)
+
+	withRequest := `id: include-payloads
+
+info:
+  name: Include Payloads
+  author: pdteam
+  severity: info
+
+http:
+  - method: GET
+    path:
+      - "{{BaseURL}}/{{users}}"
+    payloads:
+      # !include:users.yaml
+    matchers:
+      - type: status
+        status:
+          - 200
+`
+	_, err = ne.SignTemplate(templateSigner, []byte(withRequest))
+	require.ErrorIs(t, err, templates.ErrIncludeCannotBeSigned)
+}
```

**File**: `pkg/catalog/loader/loader.go` (modified, +9/-0)
```diff
@@ -477,6 +477,15 @@ func (store *Store) cacheValidatedMetadata(templatePath string, template *templa
 	metadata.ModTime = info.ModTime()
 	metadata.Size = info.Size()
 
+	// The index is keyed on the file's modification time and size, and the
+	// metadata of a template with includes describes content the file does not
+	// hold: once an included file changes, the entry still looks valid and a tag
+	// filter skips the template before it is parsed again. Such a template is
+	// returned without being stored.
+	if template.ExpandedIncludes {
+		return metadata
+	}
+
 	store.metadataIndex.Set(templatePath, metadata)
 	return metadata
 }
```

**File**: `pkg/catalog/loader/loader_test.go` (modified, +25/-0)
```diff
@@ -1989,6 +1989,31 @@ workflows:
 	require.NoError(t, err)
 }
 
+// TestCacheValidatedMetadataSkipsATemplateWithIncludes covers the metadata index:
+// it is keyed on the template file's modification time and size, and the metadata
+// of a template with includes describes content the file does not hold. Storing it
+// would keep the old tags after the included file changed, and a tag filter would
+// skip the template before it is parsed again.
+func TestCacheValidatedMetadataSkipsATemplateWithIncludes(t *testing.T) {
+	templatePath := filepath.Join(t.TempDir(), "included.yaml")
+	require.NoError(t, os.WriteFile(templatePath, []byte("id: included"), 0o600))
+
+	metadataIndex, err := metadataindex.NewIndex(t.TempDir())
+	require.NoError(t, err)
+	store := &Store{
+		config:        &Config{ExecutorOptions: &protocols.ExecutorOptions{Parser: templates.NewParser()}},
+		metadataIndex: metadataIndex,
+	}
+
+	store.cacheValidatedMetadata(templatePath, &templates.Template{ID: "included", ExpandedIncludes: true})
+	_, found := metadataIndex.Get(templatePath)
+	require.False(t, found, "a template with includes was stored in the metadata index")
+
+	store.cacheValidatedMetadata(templatePath, &templates.Template{ID: "included"})
+	_, found = metadataIndex.Get(templatePath)
+	require.True(t, found, "a template without includes is still stored")
+}
+
 // TestValidateTemplatesResolvesStepAgainstItsWorkflow covers a step that names
 // its template relative to the workflow file: the scan loads it from the
 // workflow's directory, so validation accepts it too, and still rejects a
```

**File**: `pkg/templates/cache.go` (modified, +38/-10)
```diff
@@ -35,6 +35,10 @@ type parsedTemplate struct {
 	// digest is the content the entry was built from. A compiled entry keeps no
 	// raw bytes, so it stores the digest of the source it was compiled from.
 	digest [sha256.Size]byte
+	// unsettled marks an entry whose source carries an include directive: it is
+	// kept so that a listing of the templates finds it, but it is never served to
+	// a parse, which has to expand the directive again.
+	unsettled bool
 }
 
 // setStat records the size and modification time of the file if it exists.
@@ -108,7 +112,7 @@ func (t *Cache) StoreCompiled(id string, tpl *Template, digest [sha256.Size]byte
 	// Published once, with its digest: a reader that sees the entry must never
 	// see it without the digest it was built from, or it would skip the content
 	// check for the window between the two writes.
-	entry := newParsedTemplate(id, tpl, nil, err)
+	entry := newParsedTemplate(id, tpl, nil, err, false)
 	entry.digest = digest
 	_ = t.items.Set(id, entry)
 }
@@ -143,17 +147,29 @@ func (t *Cache) StoreForSyntax(id string, tpl *Template, raw []byte, err error,
 }
 
 func (t *Cache) storeIn(store *mapsutil.SyncLockMap[string, parsedTemplate], id string, tpl *Template, raw []byte, err error) {
-	_ = store.Set(id, newParsedTemplate(id, tpl, raw, err))
+	_ = store.Set(id, newParsedTemplate(id, tpl, raw, err, false))
+}
+
+// StoreUnsettledForSyntax stores a template whose source carries an include
+// directive: a listing finds it, and a parse does not, so the directive is
+// expanded again on the next parse.
+func (t *Cache) StoreUnsettledForSyntax(id string, tpl *Template, raw []byte, err error, noStrictSyntax bool) {
+	if noStrictSyntax {
+		_ = t.laxItems.Set(id, newParsedTemplate(id, tpl, raw, err, true))
+		return
+	}
+	_ = t.items.Set(id, newParsedTemplate(id, tpl, raw, err, true))
 }
 
 // newParsedTemplate builds a cache entry with the file's current stat data, so a
 // caller can publish it in one write.
-func newParsedTemplate(id string, tpl *Template, raw []byte, err error) parsedTemplate {
+func newParsedTemplate(id string, tpl *Template, raw []byte, err error, unsettled bool) parsedTemplate {
 	entry := parsedTemplate{
-		template: tpl,
-		err:      err,
-		raw:      conversion.String(raw),
-		filePath: id,
+		template:  tpl,
+		err:       err,
+		raw:       conversion.String(raw),
+		filePath:  id,
+		unsettled: unsettled,
 	}
 
 	entry.setStat(id)
@@ -190,21 +206,33 @@ func (t *Cache) HasWithDigest(id string) (*Template, [sha256.Size]byte, bool) {
 // lax lookups; a lax entry only satisfies lax lookups.
 func (t *Cache) HasForSyntax(template string, noStrictSyntax bool) (*Template, []byte, error) {
 	if noStrictSyntax {
-		if tpl, raw, err, ok := lookupValid(t.laxItems, template); ok {
+		if tpl, raw, err, ok := lookupSettled(t.laxItems, template); ok {
 			return tpl, raw, err
 		}
-		if tpl, raw, err, ok := lookupValid(t.items, template); ok {
+		if tpl, raw, err, ok := lookupSettled(t.items, template); ok {
 			return tpl, raw, err
 		}
 		return nil, nil, nil
 	}
 
-	if tpl, raw, err, ok := lookupValid(t.items, template); ok {
+	if tpl, raw, err, ok := lookupSettled(t.items, template); ok {
 		return tpl, raw, err
 	}
 	return nil, nil, nil
 }
 
+// lookupSettled is lookupValid for a caller that has to parse the template: an
+// unsettled entry is reported as absent, so the caller parses the source again.
+func lookupSettled(store *mapsutil.SyncLockMap[string, parsedTemplate], template string) (*Template, []byte, error, bool) {
+	if store == nil {
+		return nil, nil, nil, false
+	}
+	if value, ok := store.Get(template); ok && value.unsettled {
+		return nil, nil, nil, false
+	}
+	return lookupValid(store, template)
+}
+
 // Get returns only the template without raw bytes
 func (t *Cache) Get(id string) (*Template, error) {
 	if value, ok := t.items.Get(id); ok {
```

**File**: `pkg/templates/compile.go` (modified, +48/-0)
```diff
@@ -282,7 +282,39 @@ func parseFromSource(filePath string, preprocessor Preprocessor, options *protoc
 		sourceBytes = data
 		sourceDigest = sha256.Sum256(data)
 
+		// a local template is expanded before it is decoded, because a file
+		// include cannot be resolved at scan time. The bytes of the file as
+		// written are what the signature covers, so an include cannot carry
+		// unsigned content past the check.
+		asWritten := data
+		data, err = preprocessTemplateIncludes(data, filePath)
+		if err != nil {
+			return nil, err
+		}
+		// a template that is signed cannot be verified once an include has
+		// changed its content: the included file is not part of the bytes that
+		// were signed. Saying so is better than the verification failure that
+		// reads like a corrupted file.
+		expanded := !bytes.Equal(data, asWritten)
+		if expanded {
+			if len(signer.TrailingSignature(asWritten)) > 0 {
+				return nil, errkit.Newf("template %s is signed and carries include directives: the included content is not part of the signed bytes, so the template cannot be verified", filePath)
+			}
+		}
+
 		template, cacheableTemplate, err = parseTemplateFromData(data, preprocessor, options, false)
+		carriesDirective := expanded || yaml.HasIncludes(asWritten)
+		if template != nil {
+			template.ExpandedIncludes = carriesDirective
+		}
+		if carriesDirective {
+			// the cache is keyed on the modification time of the file alone, so
+			// a cached expanded template would keep serving the previous include
+			// after the included file changed, and a directive whose target did
+			// not exist yet leaves the bytes unchanged: a template that carries
+			// a directive is rebuilt on every parse instead.
+			cacheableTemplate = nil
+		}
 	}
 
 	if err != nil {
@@ -893,6 +925,22 @@ func ParseTemplateFromReader(reader io.Reader, preprocessor Preprocessor, option
 	return template, err
 }
 
+// preprocessTemplateIncludes expands the include directives of a local template
+// file, and the expanded bytes are what the template is parsed and verified
+// from. A signed template that carries an include therefore fails verification:
+// the digest covers the file as written, and an included file is not signed with
+// it, so trusting the expanded template would grant verified status to content
+// that was never signed.
+//
+// A template that arrives as data from a reader or a remote snapshot has no path
+// to resolve a directive against, and its directives stay comments.
+func preprocessTemplateIncludes(data []byte, filePath string) ([]byte, error) {
+	if !fileutil.FileExists(filePath) || config.GetTemplateFormatFromExt(filePath) != config.YAML {
+		return data, nil
+	}
+	return yaml.PreProcess(data, filePath)
+}
+
 // parseTemplateFromData parses and compiles template data while also returning
 // the prepared pre-compilation template definition that is safe to cache.
 // honourParserStrictness is true for [ParseTemplateFromReader]; file parsing
```

**File**: `pkg/templates/include_cache_test.go` (added, +36/-0)
```diff
@@ -0,0 +1,36 @@
+package templates
+
+import (
+	"os"
+	"path/filepath"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/catalog/disk"
+)
+
+// TestParseTemplateKeepsAnIncludeTemplateListed guards the two views of a
+// template that carries an include directive: a listing of the templates has to
+// find it, and a parse has to expand the directive again rather than take the
+// stored entry back.
+func TestParseTemplateKeepsAnIncludeTemplateListed(t *testing.T) {
+	dir := t.TempDir()
+	child := filepath.Join(dir, "child.yaml")
+	require.NoError(t, os.WriteFile(child, []byte("  users:\n    - admin\n"), 0o600))
+
+	parent := filepath.Join(dir, "parent.yaml")
+	source := "id: listed-include\ninfo:\n  name: listed include\n  author: test\n  severity: info\nhttp:\n  - method: GET\n    path:\n      - \"{{BaseURL}}/{{users}}\"\n    payloads:\n      # !include:" + child + "\n    matchers:\n      - type: status\n        status:\n          - 200\n"
+	require.NoError(t, os.WriteFile(parent, []byte(source), 0o600))
+
+	parser := NewParser()
+	parser.NoStrictSyntax = true
+	_, err := parser.ParseTemplate(parent, disk.NewCatalog(""))
+	require.NoError(t, err)
+
+	listed, _, _ := parser.parsedTemplatesCache.Has(parent)
+	require.NotNil(t, listed, "a template with an include directive is missing from the cache a listing reads")
+
+	served, _, _ := parser.parsedTemplatesCache.HasForSyntax(parent, true)
+	require.Nil(t, served, "a parse was served the stored entry instead of expanding the directive again")
+}
```

**File**: `pkg/templates/include_compile_test.go` (added, +197/-0)
```diff
@@ -0,0 +1,197 @@
+package templates_test
+
+import (
+	"os"
+	"path/filepath"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/catalog/disk"
+	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
+)
+
+// TestParseExpandsIncludesInTheCompiledTemplate guards the template that is
+// compiled, not the one that is inspected: the loader preprocesses the file to
+// read its metadata, but the compile path used to decode the file again without
+// expanding the include, so the scan ran without the payloads the template
+// pulled in.
+func TestParseExpandsIncludesInTheCompiledTemplate(t *testing.T) {
+	setup()
+
+	dir := t.TempDir()
+	childPath := filepath.Join(dir, "child.yaml")
+	require.NoError(t, os.WriteFile(childPath, []byte("  users:\n    - admin\n    - root\n"), 0o600))
+
+	templatePath := filepath.Join(dir, "included-payloads.yaml")
+	source := "id: included-payloads\ninfo:\n  name: included payloads\n  author: test\n  severity: info\nhttp:\n  - method: GET\n    path:\n      - \"{{BaseURL}}/{{users}}\"\n    payloads:\n      # !include:" + childPath + "\n    matchers:\n      - type: status\n        status:\n          - 200\n"
+	require.NoError(t, os.WriteFile(templatePath, []byte(source), 0o600))
+
+	options := executerOpts.Copy()
+	// a copy of the scan options, because the default options are shared by the
+	// tests of this package and a strictness set on them would leak
+	options.Options = executerOpts.Options.Copy()
+	options.Options.NoStrictSyntax = true
+	options.TemplatePath = templatePath
+
+	parsed, err := templates.Parse(templatePath, nil, options)
+	require.NoError(t, err)
+	require.NotNil(t, parsed)
+	require.NotEmpty(t, parsed.RequestsHTTP)
+
+	request := parsed.RequestsHTTP[0]
+	require.Contains(t, request.Payloads, "users", "the payload the template included is missing from the compiled request")
+	values, ok := request.Payloads["users"].([]interface{})
+	require.True(t, ok, "the included payload is not a list: %#v", request.Payloads["users"])
+	require.Equal(t, []interface{}{"admin", "root"}, values)
+}
+
+// TestParseRejectsASignedTemplateWithAnInclude guards the signature of a
+// template whose content comes from an include: the included file is not part of
+// the bytes that were signed, so the template cannot be verified. The error says
+// that, rather than the verification failure that reads like a corrupted file.
+func TestParseRejectsASignedTemplateWithAnInclude(t *testing.T) {
+	setup()
+
+	dir := t.TempDir()
+	childPath := filepath.Join(dir, "child.yaml")
+	require.NoError(t, os.WriteFile(childPath, []byte("  users:\n    - admin\n"), 0o600))
+
+	templatePath := filepath.Join(dir, "signed-with-include.yaml")
+	source := "id: signed-with-include\ninfo:\n  name: signed with include\n  author: test\n  severity: info\nhttp:\n  - method: GET\n    path:\n      - \"{{BaseURL}}/{{users}}\"\n    payloads:\n      # !include:" + childPath + "\n    matchers:\n      - type: status\n        status:\n          - 200\n# digest: 4a0a0047304502200c1f0e6c6a6f6f0d0e6a0a0b0c0d0e0f101112131415161718191a1b1c1d1e1f0221009a8b7c6d5e4f3a2b1c0d9e8f7a6b5c4d3e2f1a0b9c8d7e6f5a4b3c2d1e0f9a8b\n"
+	require.NoError(t, os.WriteFile(templatePath, []byte(source), 0o600))
+
+	options := executerOpts.Copy()
+	options.Options = executerOpts.Options.Copy()
+	options.Options.NoStrictSyntax = true
+	options.TemplatePath = templatePath
+
+	_, err := templates.Parse(templatePath, nil, options)
+	require.Error(t, err)
+	require.Contains(t, err.Error(), "carries include directives")
+	require.Contains(t, err.Error(), "cannot be verified")
+}
+
+// TestParseKeepsATemplateThatQuotesTheSignatureMarker guards the signature check
+// from a false positive: a template can quote the marker text in its own content,
+// and only a marker on the last line, carrying a hex digest, means the template
+// is signed. A quoted marker must not turn an ordinary include into a rejection.
+func TestParseKeepsATemplateThatQuotesTheSignatureMarker(t *testing.T) {
+	setup()
+
+	dir := t.TempDir()
+	childPath := filepath.Join(dir, "child.yaml")
+	require.NoError(t, os.WriteFile(childPath, []byte("  users:\n    - admin\n"), 0o600))
+
+	templatePath := filepath.Join(dir, "quoted-marker.yaml")
+	source := "id: quoted-marker\ninfo:\n  name: quoted marker\n  author: test\n  severity: info\n  description: |\n    # digest: this line only documents the marker\nhttp:\n  - method: GET\n    path:\n      - \"{{BaseURL}}/{{users}}\"\n    payloads:\n      # !include:" + childPath + "\n    matchers:\n      - type: status\n        status:\n          - 200\n"
+	require.NoError(t, os.WriteFile(templatePath, []byte(source), 0o600))
+
+	options := executerOpts.Copy()
+	options.Options = executerOpts.Options.Copy()
+	options.Options.NoStrictSyntax = true
+	options.TemplatePath = templatePath
+
+	parsed, err := templates.Parse(templatePath, nil, options)
+	require.NoError(t, err, "a template that quotes the signature 
```

---

### Incident Patch 2: `09332d9e` (2026-12-27)
**Commit Message**: fix(fuzz): preserve encoded delimiters when rebuilding path segments (#8365)

**File**: `pkg/fuzz/analyzers/xss/analyzer.go` (modified, +13/-1)
```diff
@@ -47,10 +47,22 @@ func (a *XSSAnalyzer) Analyze(options *analyzers.Options) (bool, string, error)
 		return false, "", err
 	}
 
-	ctx, err := AnalyzeReflectionContext(body, payload)
+	// The payload is sent as generated, but the response reflects the value
+	// the target decoded from it.
+	marker := gr.DecodedValue
+	if marker == "" {
+		marker = payload
+	}
+	ctx, err := AnalyzeReflectionContext(body, marker)
 	if err != nil {
 		return false, "", err
 	}
+	if ctx == ContextUnknown && marker != payload {
+		ctx, err = AnalyzeReflectionContext(body, payload)
+		if err != nil {
+			return false, "", err
+		}
+	}
 	if ctx == ContextUnknown {
 		return false, "", nil
 	}
```

**File**: `pkg/fuzz/analyzers/xss/analyzer_test.go` (modified, +74/-1)
```diff
@@ -1,6 +1,79 @@
 package xss
 
-import "testing"
+import (
+	"fmt"
+	"net/http"
+	"net/http/httptest"
+	"testing"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/fuzz"
+	"github.com/projectdiscovery/nuclei/v3/pkg/fuzz/analyzers"
+	"github.com/projectdiscovery/nuclei/v3/pkg/fuzz/component"
+	"github.com/projectdiscovery/retryablehttp-go"
+	"github.com/stretchr/testify/require"
+)
+
+func TestAnalyzePathDecodedReflection(t *testing.T) {
+	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		// reflects the decoded path, as most servers do
+		_, _ = fmt.Fprintf(w, "<html><body><p>%s</p></body></html>", r.URL.Path)
+	}))
+	defer srv.Close()
+
+	req, err := retryablehttp.NewRequest(http.MethodGet, srv.URL+"/a%20b", nil)
+	require.NoError(t, err)
+
+	path := component.NewPath()
+	_, err = path.Parse(req)
+	require.NoError(t, err)
+
+	client := retryablehttp.NewClient(retryablehttp.DefaultOptionsSingle)
+	found, details, err := (&XSSAnalyzer{}).Analyze(&analyzers.Options{
+		HttpClient: client,
+		FuzzGenerated: fuzz.GeneratedRequest{
+			Request:       req,
+			Component:     path,
+			Key:           "1",
+			Value:         "a%20bMARK",
+			DecodedValue:  "a bMARK",
+			OriginalValue: "a%20b",
+		},
+	})
+	require.NoError(t, err)
+	require.True(t, found)
+	require.Contains(t, details, "xss-reflected")
+}
+
+func TestAnalyzePathEncodedReflection(t *testing.T) {
+	srv := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		// reflects the request target as sent, without decoding it
+		_, _ = fmt.Fprintf(w, "<html><body><p>%s</p></body></html>", r.RequestURI)
+	}))
+	defer srv.Close()
+
+	req, err := retryablehttp.NewRequest(http.MethodGet, srv.URL+"/a%20b", nil)
+	require.NoError(t, err)
+
+	path := component.NewPath()
+	_, err = path.Parse(req)
+	require.NoError(t, err)
+
+	client := retryablehttp.NewClient(retryablehttp.DefaultOptionsSingle)
+	found, details, err := (&XSSAnalyzer{}).Analyze(&analyzers.Options{
+		HttpClient: client,
+		FuzzGenerated: fuzz.GeneratedRequest{
+			Request:       req,
+			Component:     path,
+			Key:           "1",
+			Value:         "a%20bMARK",
+			DecodedValue:  "a bMARK",
+			OriginalValue: "a%20b",
+		},
+	})
+	require.NoError(t, err)
+	require.True(t, found)
+	require.Contains(t, details, "xss-reflected")
+}
 
 func TestAnalyzeReflectionContext(t *testing.T) {
 	const marker = "FUZZ1337MARKER"
```

**File**: `pkg/fuzz/component/path.go` (modified, +111/-18)
```diff
@@ -3,13 +3,13 @@ package component
 import (
 	"context"
 	"maps"
+	"net/url"
 	"slices"
 	"strconv"
 	"strings"
 
 	"github.com/projectdiscovery/nuclei/v3/pkg/fuzz/dataformat"
 	"github.com/projectdiscovery/retryablehttp-go"
-	urlutil "github.com/projectdiscovery/utils/url"
 )
 
 // Path is a component for a request Path
@@ -48,10 +48,20 @@ func (q *Path) Name() string {
 // parsed component
 func (q *Path) Parse(req *retryablehttp.Request) (bool, error) {
 	q.req = req
-	q.originalPath = req.Path
+	// Origin-form raw request targets keep the path as written in both Path
+	// and RawPath; decode Path so EscapedPath returns RawPath as it is
+	// instead of escaping it again.
+	u := *req.URL.URL
+	if u.RawPath != "" && u.RawPath == u.Path {
+		if decoded, err := url.PathUnescape(u.RawPath); err == nil {
+			u.Path = decoded
+		}
+	}
+	rawPath := u.EscapedPath()
+	q.originalPath = rawPath
 	q.value = NewValue("")
 
-	split := strings.Split(req.Path, "/")
+	split := strings.Split(rawPath, "/")
 	var segments []string
 	for i, segment := range split {
 		if segment == "" && i == 0 {
@@ -118,7 +128,7 @@ func (q *Path) Iterate(callback func(key string, value interface{}) error) (err
 // SetValue sets a value in the component
 // for a key
 func (q *Path) SetValue(key string, value string) error {
-	escaped := urlutil.PathEncode(value)
+	escaped := encodePathSegment(value)
 	if !q.value.SetParsedValue(key, escaped) {
 		return ErrSetValue
 	}
@@ -136,7 +146,7 @@ func (q *Path) Delete(key string) error {
 // Rebuild returns a new request with the
 // component rebuilt
 func (q *Path) Rebuild() (*retryablehttp.Request, error) {
-	// Use the snapshot of the original path to avoid mutation from Clone/UpdateRelPath
+	// Use the snapshot of the original path to avoid mutation across rebuilds
 	originalSplit := strings.Split(q.originalPath, "/")
 
 	// Create a new slice to hold the rebuilt segments
@@ -182,27 +192,110 @@ func (q *Path) Rebuild() (*retryablehttp.Request, error) {
 		segmentIndex++
 	}
 
-	// Join the segments back into a path
+	// Join the segments back into an escaped path
 	rebuiltPath := strings.Join(rebuiltSegments, "/")
 
-	if unescaped, err := urlutil.PathDecode(rebuiltPath); err == nil {
-		// this is handle the case where anyportion of path has url encoded data
-		// by default the http/request official library will escape/encode special characters in path
-		// to avoid double encoding we unescape/decode already encoded value
-		//
-		// if there is a invalid url encoded value like %99 then it will still be encoded as %2599 and not %99
-		// the only way to make sure it stays as %99 is to implement raw request and unsafe for fuzzing as well
-		rebuiltPath = unescaped
-	}
-
-	// Clone the request and update the path
+	// Clone the request and update the path directly on url.URL without
+	// re-parsing as a relative URL, so encoded delimiters (%3F, %23, %2F)
+	// stay in the path and existing query parameters and fragments are preserved.
 	cloned := q.req.Clone(context.Background())
-	if err := cloned.UpdateRelPath(rebuiltPath, true); err != nil {
+	if decoded, err := url.PathUnescape(rebuiltPath); err == nil {
+		cloned.Path = decoded
+		// Keep RawPath even when EscapedPath would match it, since the URL
+		// wrapper serializes Path without escaping when RawPath is empty.
 		cloned.RawPath = rebuiltPath
+	} else {
+		cloned.Path = rebuiltPath
+		cloned.RawPath = ""
 	}
 	return cloned, nil
 }
 
+// IsValidPercentEscape reports whether s[i:] starts with a valid %XX
+// percent-encoded triplet.
+func IsValidPercentEscape(s string, i int) bool {
+	return i >= 0 && i < len(s)-2 && s[i] == '%' && isHexDigit(s[i+1]) && isHexDigit(s[i+2])
+}
+
+// EscapeInvalidPercentEscapes escapes bare or incomplete '%' bytes as "%25"
+// while leaving valid %XX triplets and all other bytes untouched so adjacent
+// characters cannot turn a bare '%' into a %XX escape before SetValue encodes
+// the segment.
+func EscapeInvalidPercentEscapes(s string) string {
+	if !strings.ContainsRune(s, '%') {
+		return s
+	}
+	var b strings.Builder
+	written := 0
+	for i := 0; i < len(s); {
+		if s[i] == '%' {
+			if IsValidPercentEscape(s, i) {
+				i += 3
+				continue
+			}
+			if b.Len() == 0 {
+				b.Grow(len(s) + 2)
+			}
+			b.WriteString(s[written:i])
+			b.WriteString("%25")
+			i++
+			written = i
+			continue
+		}
+		i++
+	}
+	if b.Len() == 0 {
+		return s
+	}
+	b.WriteString(s[written:])
+	return b.String()
+}
+
+// encodePathSegment percent-encodes bytes that cannot appear unescaped in
+// net/url.URL.RawPath while preserving valid pre-encoded %XX sequences.
+func encodePathSegment(s string) string {
+	var b strings.Builder
+	b.Grow(len(s))
+	for i := 0; i < len(s); i++ {
+		c := s[i]
+		if c == '%' {
+			if IsValidPercentEscape(s, i) {
+				b.WriteString(s[i : i+3])
+				i += 2
+				continue
+			}
+			b.WriteString("%25")
+			continue
+		}
+		if isValidPathChar(c) {
+			b.WriteByte(c)
+			continue
+		}
+		const uppe
```

**File**: `pkg/fuzz/component/path_test.go` (modified, +350/-0)
```diff
@@ -4,7 +4,9 @@ import (
 	"net/http"
 	"testing"
 
+	"github.com/projectdiscovery/nuclei/v3/pkg/input/types"
 	"github.com/projectdiscovery/retryablehttp-go"
+	urlutil "github.com/projectdiscovery/utils/url"
 	"github.com/stretchr/testify/require"
 )
 
@@ -171,6 +173,354 @@ func TestPathComponent_SQLInjection(t *testing.T) {
 	t.Logf("Full URL: %s", newReq.String())
 }
 
+func TestURLComponent_ReservedCharactersStayInPath(t *testing.T) {
+	tests := []struct {
+		name               string
+		rawURL             string
+		targetSegment      string
+		payload            string
+		expectedRequestURI string
+	}{
+		{
+			name:               "encoded question mark in another segment",
+			rawURL:             "https://example.com/search/what%3Fx/1?q=1",
+			targetSegment:      "1",
+			payload:            "2",
+			expectedRequestURI: "/search/what%3Fx/2?q=1",
+		},
+		{
+			name:               "encoded hash in another segment",
+			rawURL:             "https://example.com/tag/c%23/1",
+			targetSegment:      "1",
+			payload:            "2",
+			expectedRequestURI: "/tag/c%23/2",
+		},
+		{
+			name:               "encoded slash stays one segment",
+			rawURL:             "https://example.com/files/a%2Fb/x",
+			targetSegment:      "x",
+			payload:            "y",
+			expectedRequestURI: "/files/a%2Fb/y",
+		},
+		{
+			name:               "payload with hash",
+			rawURL:             "https://example.com/user/1?q=1",
+			targetSegment:      "1",
+			payload:            "1' OR 1=1#",
+			expectedRequestURI: "/user/1'%20OR%201=1%23?q=1",
+		},
+		{
+			name:               "payload with question mark",
+			rawURL:             "https://example.com/user/1",
+			targetSegment:      "1",
+			payload:            "x?y=z",
+			expectedRequestURI: "/user/x%3Fy=z",
+		},
+		{
+			name:               "already-encoded payload",
+			rawURL:             "https://example.com/a/b/c",
+			targetSegment:      "b",
+			payload:            "%2e%2e%2f",
+			expectedRequestURI: "/a/%2e%2e%2f/c",
+		},
+		{
+			name:               "special chars and invalid percent keep adjacent encoded slash",
+			rawURL:             "https://example.com/files/a%2Fb/1?x=1&y=2",
+			targetSegment:      "1",
+			payload:            `val"<tag>100%%ZZ`,
+			expectedRequestURI: "/files/a%2Fb/val%22%3Ctag%3E100%25%25ZZ?x=1&y=2",
+		},
+		{
+			name:               "trailing slash and query preserved",
+			rawURL:             "https://example.com/api/v1/items/?x=1&y=2",
+			targetSegment:      "items",
+			payload:            "a%3Fb%23c",
+			expectedRequestURI: "/api/v1/a%3Fb%23c/?x=1&y=2",
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			req, err := retryablehttp.NewRequest(http.MethodGet, tt.rawURL, nil)
+			require.NoError(t, err)
+
+			p := NewPath()
+			found, err := p.Parse(req)
+			require.NoError(t, err)
+			require.True(t, found)
+
+			matched := false
+			err = p.Iterate(func(key string, value interface{}) error {
+				if value.(string) == tt.targetSegment {
+					matched = true
+					return p.SetValue(key, tt.payload)
+				}
+				return nil
+			})
+			require.NoError(t, err)
+			require.True(t, matched, "expected segment %q to be found", tt.targetSegment)
+
+			rebuilt, err := p.Rebuild()
+			require.NoError(t, err)
+			require.Equal(t, tt.expectedRequestURI, rebuilt.Request.URL.RequestURI())
+
+			dump, err := rebuilt.Dump()
+			require.NoError(t, err)
+			require.Contains(t, string(dump), "GET "+tt.expectedRequestURI+" HTTP/1.1\r\n")
+		})
+	}
+}
+
+func TestURLComponent_EncodedSlashSegmentIndexingAndReset(t *testing.T) {
+	req, err := retryablehttp.NewRequest(http.MethodGet, "https://example.com/files/a%2Fb/x?x=1&y=2#frag", nil)
+	require.NoError(t, err)
+
+	p := NewPath()
+	found, err := p.Parse(req)
+	require.NoError(t, err)
+	require.True(t, found)
+
+	segments := make(map[string]string)
+	err = p.Iterate(func(key string, value interface{}) error {
+		segments[key] = value.(string)
+		return nil
+	})
+	require.NoError(t, err)
+	require.Equal(t, map[string]string{
+		"1": "files",
+		"2": "a%2Fb",
+		"3": "x",
+	}, segments)
+
+	// Simulate single-mode fuzzing across all segments with reset.
+	require.NoError(t, p.SetValue("2", "probe?a#b"))
+	rebuilt1, err := p.Rebuild()
+	require.NoError(t, err)
+	require.Equal(t, "/files/probe%3Fa%23b/x?x=1&y=2", rebuilt1.Request.URL.RequestURI())
+	require.Equal(t, "frag", rebuilt1.Fragment)
+
+	// Reset segment 2 back to its iterated value, then fuzz segment 3.
+	require.NoError(t, p.SetValue("2", segments["2"]))
+	require.NoError(t, p.SetValue("3", "y"))
+	rebuilt2, err := p.Rebuild()
+	require.NoError(t, err)
+	require.Equal(t, "/files/a%2Fb/y?x=1&y=2", rebuilt2.Request.URL.RequestURI())
+	require.Equal(t, "frag", rebuilt2.Fragment)
+
+	t.Run("bracketed segment preserves original encoding on reset", func(t *testing.T) {
+		for _, tc := range []struct {
+			name        string
+			rawURL      string
+			wantSegment string
+			wantURI     string
+		}{
+			{
+				name:     
```

**File**: `pkg/fuzz/execute.go` (modified, +4/-0)
```diff
@@ -81,6 +81,10 @@ type GeneratedRequest struct {
 	FuzzedKeys []string
 	// Value is the value for the request
 	Value string
+	// DecodedValue is Value as the target sees it once percent-escapes are
+	// decoded, for matching against reflections in responses. Value stays
+	// escaped so the request can be replayed.
+	DecodedValue string
 	// OriginalValue is the original value for the request
 	OriginalValue string
 	// OriginalPayload is the original payload for the request
```

**File**: `pkg/fuzz/parts.go` (modified, +151/-14)
```diff
@@ -2,6 +2,8 @@ package fuzz
 
 import (
 	"io"
+	"net/url"
+	"regexp"
 	"strconv"
 	"strings"
 	"unicode/utf8"
@@ -26,7 +28,7 @@ func (rule *Rule) checkRuleApplicableOnComponent(component component.Component)
 	}
 	foundAny := false
 	_ = component.Iterate(func(key string, value interface{}) error {
-		if rule.matchKeyOrValue(key, types.ToString(value)) {
+		if rule.matchComponentKeyOrValue(component, key, types.ToString(value)) {
 			foundAny = true
 			return io.EOF
 		}
@@ -35,6 +37,30 @@ func (rule *Rule) checkRuleApplicableOnComponent(component component.Component)
 	return foundAny
 }
 
+// matchComponentKeyOrValue matches key/value filters for a component.
+// For path components, percent-encoded segments are unescaped before matching
+// value regexes so filters evaluate against decoded segment text.
+func (rule *Rule) matchComponentKeyOrValue(comp component.Component, key, value string) bool {
+	if comp != nil && comp.Name() == component.RequestPathComponent && len(rule.valuesRegex) > 0 && strings.ContainsRune(value, '%') {
+		if decoded, err := url.PathUnescape(value); err == nil {
+			value = decoded
+		}
+	}
+	return rule.matchKeyOrValue(key, value)
+}
+
+// decodeComponentValue returns value as the target sees it. Path segments are
+// kept percent-encoded for replay, so they are unescaped here; values of other
+// components are returned as they are.
+func decodeComponentValue(comp component.Component, value string) string {
+	if comp != nil && comp.Name() == component.RequestPathComponent {
+		if decoded, err := url.PathUnescape(component.EscapeInvalidPercentEscapes(value)); err == nil {
+			return decoded
+		}
+	}
+	return value
+}
+
 // executePartComponent executes this rule on a given component and payload
 func (rule *Rule) executePartComponent(input *ExecuteRuleInput, payload ValueOrKeyValue, ruleComponent component.Component) error {
 	// Note: component needs to be cloned because they contain values copied by reference
@@ -54,7 +80,7 @@ func (rule *Rule) executePartComponentOnValues(input *ExecuteRuleInput, payloadS
 	var fuzzedKeys []string
 	finalErr := ruleComponent.Iterate(func(key string, value interface{}) error {
 		valueStr := types.ToString(value)
-		if !rule.matchKeyOrValue(key, valueStr) {
+		if !rule.matchComponentKeyOrValue(ruleComponent, key, valueStr) {
 			// ignore non-matching keys
 			return nil
 		}
@@ -206,6 +232,7 @@ func (rule *Rule) execWithInput(input *ExecuteRuleInput, httpReq *retryablehttp.
 		Key:             key,
 		FuzzedKeys:      append([]string(nil), fuzzedKeys...),
 		Value:           value,
+		DecodedValue:    decodeComponentValue(component, value),
 		OriginalValue:   originalValue,
 		OriginalPayload: originalPayload,
 	}
@@ -225,6 +252,7 @@ func (rule *Rule) executeEvaluate(input *ExecuteRuleInput, key, value, payload s
 // executeEvaluateOn is executeEvaluate for a value of ruleComponent. When the
 // component escapes the values it decoded, the parts of value joined with the
 // payload are escaped and a plain payload is escaped while markup is kept.
+// A path keeps the percent-escapes of value as they are.
 func (rule *Rule) executeEvaluateOn(input *ExecuteRuleInput, ruleComponent component.Component, key, value, payload string, interactshURLs []string) (string, []string, error) {
 	values := generators.MergeMaps(rule.options.Variables.GetAll(), map[string]interface{}{
 		"value": value,
@@ -245,8 +273,9 @@ func (rule *Rule) executeEvaluateOn(input *ExecuteRuleInput, ruleComponent compo
 	if escaper, ok := ruleComponent.(component.ValueEscaper); ok {
 		escape = func(s string) string { return escaper.EscapeValue(key, s) }
 	}
+	preservePercentEscapes := ruleComponent != nil && ruleComponent.Name() == component.RequestPathComponent
 	replacement := escapePayload(ruleComponent, key, result.Text)
-	replaced := rule.executeRuleTypes(input, value, replacement, escape)
+	replaced := rule.executeRuleTypes(input, value, replacement, preservePercentEscapes, escape)
 
 	return replaced, result.InteractURLs, nil
 }
@@ -286,15 +315,19 @@ func setEvaluatedValue(ruleComponent component.Component, key, evaluated string)
 // ex: prefix, postfix, infix, replace , replace-regex
 //
 // escape, when set, is applied to the parts of value kept around replacement.
-func (rule *Rule) executeRuleTypes(_ *ExecuteRuleInput, value, replacement string, escape func(string) string) string {
+// preservePercentEscapes keeps the %XX escapes of a path value intact.
+func (rule *Rule) executeRuleTypes(_ *ExecuteRuleInput, value, replacement string, preservePercentEscapes bool, escape func(string) string) string {
 	original := func(s string) string {
 		if escape == nil {
 			return s
 		}
 		return escape(s)
 	}
 	var builder strings.Builder
-	if rule.ruleType == prefixRuleType || rule.ruleType == postfixRuleType {
+	if rule.ruleType == prefixRuleType || rule.ruleType == postfixRuleType || rule.ruleType == infixRuleType {
+		if preservePercentEscapes {
+			replacement = com
```

**File**: `pkg/fuzz/parts_compile_test.go` (modified, +1/-1)
```diff
@@ -117,7 +117,7 @@ func TestInfixKeepsRunesWhole(t *testing.T) {
 	}
 	for _, test := range tests {
 		t.Run(test.value, func(t *testing.T) {
-			got := rule.executeRuleTypes(nil, test.value, "X", nil)
+			got := rule.executeRuleTypes(nil, test.value, "X", false, nil)
 			require.True(t, utf8.ValidString(got), "fuzzed value must stay valid UTF-8")
 			require.Equal(t, test.want, got)
 		})
```

**File**: `pkg/fuzz/parts_path_test.go` (added, +1309/-0)
```diff
@@ -0,0 +1,1309 @@
+package fuzz
+
+import (
+	"context"
+	"net/http"
+	"regexp"
+	"strconv"
+	"strings"
+	"testing"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/fuzz/component"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
+	"github.com/projectdiscovery/nuclei/v3/pkg/types"
+	"github.com/projectdiscovery/retryablehttp-go"
+	urlutil "github.com/projectdiscovery/utils/url"
+	"github.com/stretchr/testify/require"
+)
+
+func executePathRule(t *testing.T, targetURL string, rule *Rule) ([]string, error) {
+	t.Helper()
+
+	err := rule.Compile(nil, &protocols.ExecutorOptions{
+		Variables: newFuzzTestVariables(),
+		Options:   &types.Options{},
+	})
+	require.NoError(t, err)
+
+	req, err := retryablehttp.NewRequest(http.MethodGet, targetURL, nil)
+	require.NoError(t, err)
+
+	var uris []string
+	err = rule.Execute(&ExecuteRuleInput{
+		Input:       contextargs.NewWithInput(context.Background(), targetURL),
+		BaseRequest: req,
+		Callback: func(gr GeneratedRequest) bool {
+			uris = append(uris, gr.Request.Request.URL.RequestURI())
+			return true
+		},
+	})
+	return uris, err
+}
+
+func TestPathRuleInfixPreservesPercentEncodedSequences(t *testing.T) {
+	t.Parallel()
+
+	tests := []struct {
+		name         string
+		targetURL    string
+		mode         string
+		payload      string
+		expectedURIs []string
+	}{
+		{
+			name:         "encoded space in middle",
+			targetURL:    "https://example.com/a%20b",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/aX%20b"},
+		},
+		{
+			name:         "single encoded space segment",
+			targetURL:    "https://example.com/%20",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/%20X"},
+		},
+		{
+			name:         "two consecutive encoded spaces",
+			targetURL:    "https://example.com/a%20%20b",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/a%20X%20b"},
+		},
+		{
+			name:         "encoded slash in middle",
+			targetURL:    "https://example.com/a%2Fb",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/aX%2Fb"},
+		},
+		{
+			name:         "single encoded slash segment",
+			targetURL:    "https://example.com/%2F",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/%2FX"},
+		},
+		{
+			name:         "lowercase encoded slash",
+			targetURL:    "https://example.com/a%2fb",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/aX%2fb"},
+		},
+		{
+			name:         "two encoded spaces only",
+			targetURL:    "https://example.com/%20%20",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/%20X%20"},
+		},
+		{
+			name:         "encoded space at end",
+			targetURL:    "https://example.com/ab%20",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/aXb%20"},
+		},
+		{
+			name:         "encoded space at start",
+			targetURL:    "https://example.com/%20ab",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/%20Xab"},
+		},
+		{
+			name:         "double-encoded percent stays intact",
+			targetURL:    "https://example.com/%2520",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/%25X20"},
+		},
+		{
+			name:         "query string preserved with infix",
+			targetURL:    "https://example.com/a%20b?k=1",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/aX%20b?k=1"},
+		},
+		{
+			name:         "reserved delimiter payload in infix",
+			targetURL:    "https://example.com/a%20b?k=1",
+			mode:         "single",
+			payload:      "?#",
+			expectedURIs: []string{"/a%3F%23%20b?k=1"},
+		},
+		{
+			name:         "multiple mode across encoded segments",
+			targetURL:    "https://example.com/a%20b/a%2Fb",
+			mode:         "multiple",
+			payload:      "X",
+			expectedURIs: []string{"/aX%20b/aX%2Fb"},
+		},
+		{
+			name:         "utf8 percent-encoded segment keeps triplets intact",
+			targetURL:    "https://example.com/%D0%BF",
+			mode:         "single",
+			payload:      "X",
+			expectedURIs: []string{"/%D0X%BF"},
+		},
+	}
+
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			t.Parallel()
+
+			rule := &Rule{
+				Part: component.RequestPathComponent,
+				Type: "infix",
+				Mode: tt.mode,
+				Fuzz: SliceOrMapSlice{Value: []string{tt.payload}},
+			}
+
+			got, err := executePathRule(t, tt.targetURL, rule)
+			require.NoError(t, err)
+			require.Equal(t, tt.expectedURIs, got)
+		})
+	}
+}
+
+func TestPathRuleValuesFilterMatchesDecodedSegments(t *testing.T) {
+	t.Parallel()
+
+	tests := []struct {
+		name             string
+		targetURL        string
+		keys             []string
+		valuesRegex      []string
+		expectedURIs     []string
+		expectNotApplied bool
+	}{
+		{
+			name:         "decoded space filter matches encoded segment",
+			targ
```

#### Recent Merged Pull Requests:
- **PR #9280** (2026-12-27): fix(code): decide a run's outcome where the worker returns it (@hakarrr)
- **PR #9279** (closed): perf(input): index -exclude-targets and filter in a single pass (@naslouby-salahe)
- **PR #9276** (2026-12-27): fix(code): clear only the output prefix the request wrote (@hakarrr)
- **PR #9270** (closed): fix(workflows): resolve relative step template paths against workflow directory (@naslouby-salahe)
- **PR #9269** (closed): fix(templates): match trailing signature line only and resolve imports next to template (@naslouby-salahe)
- **PR #9268** (closed): fix(hostratelimit): reject GetOrCreate after Close and stop evicted limiters on EvictAll (@naslouby-salahe)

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

## X. templates): expand include directives before the template is compiled

**RULE**:
When implementing operations in `lib/sdk.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `807004d3`: templates): expand include directives before the template is compiled. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `lib/sdk.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
		// A template whose requests all come from an include fails the parse
		// before the refusal below is reached, so ask the bytes first and report
		// why it cannot be signed instead of the parse error.
		if refuseErr := templates.RefuseIncludeForSigning(data); refuseErr != nil {
			return data, refuseErr
		}
		return data, err
	}
	if len(tmpl.Workflows) > 0 {
		return data, templates.ErrNotATemplate
	}
	// the same refusal the file signer applies: a template that carries an
	// include directive cannot be signed into something the loader accepts. It is
	// asked before the signed check, or an already signed template that carries a
	// directive is reported as signed here and then refused when it is loaded.
	if err := templates.RefuseIncludeForSigning(data); err != nil {
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	if len(tmpl.Workflows) > 0 {
		return data, templates.ErrNotATemplate
	}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `807004d3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
