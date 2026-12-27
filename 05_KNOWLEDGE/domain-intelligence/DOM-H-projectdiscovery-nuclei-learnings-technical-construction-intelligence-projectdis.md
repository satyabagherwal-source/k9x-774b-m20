# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: projectdiscovery-nuclei-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T21:40:50.383Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T21:40:50.383Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 58%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery-nuclei-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source**: github ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Source Version**: `f55d458b`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T21:39:53.090Z  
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
> **Harvest Timestamp**: 2026-12-27T21:39:53.083Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `projectdiscovery/nuclei`
- **Description**: Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 34059 stars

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

### Incident Patch 1: `8b0a09bc` (2026-12-27)
**Commit Message**: fix(javascript): bound a script's call depth and recover its panic (#9248)

**File**: `pkg/js/compiler/compiler.go` (modified, +13/-8)
```diff
@@ -57,6 +57,14 @@ type ExecuteOptions struct {
 
 	// Manually exported objects
 	exports map[string]interface{}
+
+	// exportedResult is the value the script returned, as a Go value, and
+	// resultSuccess its boolean form. The session fills both in the goroutine
+	// that ran the script: exporting the result runs the script's getters, so
+	// it has to stay under the recover and the execution timeout that only
+	// cover that goroutine.
+	exportedResult any
+	resultSuccess  bool
 }
 
 // ExecuteArgs is the arguments to pass to the script.
@@ -125,13 +133,10 @@ func (c *Compiler) ExecuteWithOptions(ctx context.Context, program *goja.Program
 	args.TemplateCtx = generators.MergeMaps(args.TemplateCtx, args.Args)
 
 	// execute the script
-	results, err := ExecuteProgram(ctx, program, args, opts)
+	_, err := ExecuteProgram(ctx, program, args, opts)
 	if err != nil {
-		if val, ok := err.(*goja.Exception); ok {
-			if x := val.Unwrap(); x != nil {
-				err = x
-			}
-		}
+		// the error's text was taken in the goroutine that ran the script, so
+		// nothing here runs the script's own code again
 		e := NewExecuteResult()
 		e["error"] = err.Error()
 		return e, err
@@ -143,8 +148,8 @@ func (c *Compiler) ExecuteWithOptions(ctx context.Context, program *goja.Program
 	} else {
 		res = NewExecuteResult()
 	}
-	res["response"] = results.Export()
-	res["success"] = results.ToBoolean()
+	res["response"] = opts.exportedResult
+	res["success"] = opts.resultSuccess
 	return res, nil
 }
 
```

**File**: `pkg/js/compiler/result_export_test.go` (added, +113/-0)
```diff
@@ -0,0 +1,113 @@
+package compiler
+
+import (
+	"context"
+	"testing"
+	"time"
+
+	"github.com/projectdiscovery/goja"
+	"github.com/stretchr/testify/require"
+)
+
+// The value a script returns is exported in the goroutine that ran it. A
+// getter on that value is script code: it can throw, and before this it threw
+// from the caller's goroutine, outside both the recover and the execution
+// timeout, and took the nuclei process down.
+func TestResultGetterCannotTakeTheProcessDown(t *testing.T) {
+	src := `({ get x() { throw new Error('boom') } })`
+	program, err := SourceAutoMode(src, false)
+	require.NoError(t, err)
+
+	result, err := New().ExecuteWithOptions(t.Context(), program, NewExecuteArgs(), &ExecuteOptions{Source: &src})
+	require.Error(t, err)
+	require.Contains(t, err.Error(), "boom")
+	require.Contains(t, result["error"], "boom")
+}
+
+// A pooled script's returned value is exported as well, and the export runs
+// under the same recover.
+func TestPooledResultGetterCannotTakeTheProcessDown(t *testing.T) {
+	src := `Export(1); return ({ get x() { throw new Error('boom') } });`
+	program, err := SourceAutoMode(src, false)
+	require.NoError(t, err)
+
+	result, err := New().ExecuteWithOptions(t.Context(), program, NewExecuteArgs(), &ExecuteOptions{Source: &src})
+	require.Error(t, err)
+	require.Contains(t, err.Error(), "boom")
+	require.Contains(t, result["error"], "boom")
+}
+
+// A getter that never returns is stopped by the execution deadline, because
+// the export is still inside the goroutine the interrupt reaches.
+func TestResultGetterIsStoppedByTheExecutionTimeout(t *testing.T) {
+	timeout := 300 * time.Millisecond
+	src := `({ get x() { while (true) {} } })`
+	program, err := SourceAutoMode(src, false)
+	require.NoError(t, err)
+
+	ctx, cancel := context.WithTimeout(t.Context(), timeout)
+	defer cancel()
+
+	done := make(chan error, 1)
+	go func() {
+		_, err := New().ExecuteWithOptions(ctx, program, NewExecuteArgs(), &ExecuteOptions{Source: &src})
+		done <- err
+	}()
+
+	select {
+	case err := <-done:
+		require.Error(t, err)
+		require.ErrorIs(t, err, context.DeadlineExceeded)
+	case <-time.After(timeout * 10):
+		t.Fatal("the execution did not stop a getter on the script's result")
+	}
+}
+
+// A getter that recurses past the call stack bound is reported as the bound it
+// hit, not only as a position in the script.
+func TestRecursiveResultGetterNamesTheCallDepthBound(t *testing.T) {
+	src := `({ get x() { return this.x } })`
+	program, err := SourceAutoMode(src, false)
+	require.NoError(t, err)
+
+	_, err = New().ExecuteWithOptions(t.Context(), program, NewExecuteArgs(), &ExecuteOptions{Source: &src})
+	require.Error(t, err)
+	require.Contains(t, err.Error(), "javascript call depth exceeded 4096 frames")
+}
+
+// a script that throws a value whose own text cannot be read is an error, not a
+// crash: the exception's text is taken in the goroutine that ran the script
+func TestThrownValueWithoutTextIsAnError(t *testing.T) {
+	for name, src := range map[string]string{
+		"no toString":        `throw Object.create(null)`,
+		"toString throws":    `({ get x() { throw { toString() { throw this } } } })`,
+		"thrown object self": `throw { toString() { throw this } }`,
+	} {
+		t.Run(name, func(t *testing.T) {
+			program, err := SourceAutoMode(src, false)
+			require.NoError(t, err)
+			result, err := New().ExecuteWithOptions(t.Context(), program, NewExecuteArgs(), &ExecuteOptions{Source: &src})
+			require.Error(t, err)
+			require.NotEmpty(t, result["error"])
+		})
+	}
+}
+
+// a Go failure inside a function the script calls is reported as the error it
+// is, and does not take the process down either
+func TestGoFailureInAScriptIsAnError(t *testing.T) {
+	src := `boom()`
+	program, err := SourceAutoMode(src, false)
+	require.NoError(t, err)
+	_, err = New().ExecuteWithOptions(t.Context(), program, NewExecuteArgs(), &ExecuteOptions{
+		Source: &src,
+		Callback: func(runtime *goja.Runtime) error {
+			return runtime.Set("boom", func() {
+				var p *struct{ A int }
+				_ = p.A
+			})
+		},
+	})
+	require.Error(t, err)
+	require.Contains(t, err.Error(), "nil pointer dereference")
+}
```

**File**: `pkg/js/compiler/session.go` (modified, +40/-17)
```diff
@@ -3,9 +3,13 @@ package compiler
 import (
 	"context"
 	"fmt"
+	"runtime"
+	"runtime/debug"
 	"time"
 
 	"github.com/projectdiscovery/goja"
+	"github.com/projectdiscovery/gologger"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
 )
 
 // sessionState represents the various states a session can be in during its lifecycle.
@@ -19,8 +23,10 @@ const (
 )
 
 type gojaRunResult struct {
-	result goja.Value
-	err    error
+	result   goja.Value
+	exported any
+	success  bool
+	err      error
 }
 
 // sessionConfig defines the configuration for a session, including the runtime,
@@ -135,16 +141,12 @@ func (s *session) run() (goja.Value, error) {
 	}
 
 	s.cleanupCommon()
-	if s.config.finalizeResult != nil {
-		value, err := s.config.finalizeResult(s.config.runtime, result.result)
-		if err != nil {
-			s.state = sessionFailed
-			return nil, err
-		}
-		s.state = sessionCompleted
-		return value, nil
+	// the result was exported in the goroutine that ran the script, which is
+	// the only place both the recover and the execution timeout cover it
+	if s.config.opts != nil {
+		s.config.opts.exportedResult = result.exported
+		s.config.opts.resultSuccess = result.success
 	}
-
 	s.state = sessionCompleted
 	return result.result, nil
 }
@@ -248,15 +250,16 @@ func (s *session) start() {
 	go func() {
 		defer func() {
 			if r := recover(); r != nil {
-				if interrupted, ok := r.(*goja.InterruptedError); ok {
-					s.resultChan <- gojaRunResult{err: interrupted}
-					return
+				if _, isRuntimeFailure := r.(runtime.Error); isRuntimeFailure {
+					// a Go failure in nuclei or in a library the script called:
+					// its stack is the only thing that names the place
+					gologger.Debug().Msgf("javascript runtime panic: %v\n%s", r, debug.Stack())
 				}
-				s.resultChan <- gojaRunResult{err: fmt.Errorf("panic: %s", r)}
+				s.resultChan <- gojaRunResult{err: protocolstate.ScriptError(r)}
 			}
 		}()
 
-		result, err := s.config.runtime.RunProgram(s.config.program)
+		result, err := protocolstate.RunProgram(s.config.runtime, s.config.program)
 		if err == nil {
 			// A script may end on a promise, or leave a rejected one behind
 			// when its value is discarded (the IIFE mode used by pooled
@@ -265,7 +268,27 @@ func (s *session) start() {
 			// rejection no handler observed.
 			result, err = s.settleResult(result)
 		}
-		s.resultChan <- gojaRunResult{result: result, err: err}
+		if err == nil && s.config.finalizeResult != nil {
+			result, err = s.config.finalizeResult(s.config.runtime, result)
+		}
+		if err != nil {
+			// the text of a script's own error is read here, in the goroutine
+			// that ran the script: rendering it runs the script's toString, and
+			// only this goroutine's recover covers that
+			s.resultChan <- gojaRunResult{result: result, err: protocolstate.ScriptError(err)}
+			return
+		}
+		// The value the script returned is read here, before the run is
+		// reported as finished: exporting it runs the script's getters, which
+		// is script code that can throw, recurse without end or loop forever,
+		// and this goroutine is the only place the recover above and the
+		// interrupt wait raises both cover.
+		var exported any
+		var success bool
+		if result != nil {
+			exported, success = result.Export(), result.ToBoolean()
+		}
+		s.resultChan <- gojaRunResult{result: result, exported: exported, success: success}
 	}()
 }
 
```

**File**: `pkg/protocols/common/protocolstate/js.go` (modified, +169/-0)
```diff
@@ -1,20 +1,189 @@
 package protocolstate
 
 import (
+	"fmt"
+	"runtime"
+	"runtime/debug"
+
 	"github.com/projectdiscovery/goja"
 	"github.com/projectdiscovery/goja/parser"
 	"github.com/projectdiscovery/gologger"
 )
 
+// maxJSCallDepth bounds how deep a template's script may recurse. goja's own
+// default is math.MaxInt32, so a script that calls itself until the process
+// runs out of memory takes nuclei down with it.
+const maxJSCallDepth = 4096
+
 // NewJSRuntime returns a new javascript runtime
 // with defaults set
 // i.e sourcemap parsing is disabled by default
 func NewJSRuntime() *goja.Runtime {
 	vm := goja.New()
 	vm.SetParserOptions(parser.WithDisableSourceMaps)
+	// a script that recurses without end is stopped with a stack overflow error
+	// instead of growing the process until it is killed
+	vm.SetMaxCallStackSize(maxJSCallDepth)
 	// disable eval by default
 	if err := vm.Set("eval", "undefined"); err != nil {
 		gologger.Error().Msgf("could not set eval to undefined: %s", err)
 	}
 	return vm
 }
+
+// RunProgram runs a compiled program in the runtime and returns the error the
+// runtime reports. A panic raised inside the runtime is turned into an error as
+// well: a template's script must not be able to take the process down. An error
+// the runtime already returned is passed through unchanged, so nothing that was
+// a real error is hidden by the recover. A Go runtime failure is the one panic
+// that is not the script's: it keeps its stack and its way out, so a CI run
+// still crashes on it with the trace it always had.
+func RunProgram(vm *goja.Runtime, program *goja.Program) (value goja.Value, err error) {
+	defer func() {
+		recovered := recover()
+		if recovered == nil {
+			return
+		}
+		if _, isRuntimeFailure := recovered.(runtime.Error); isRuntimeFailure {
+			panic(recovered)
+		}
+		if !isScriptError(recovered) {
+			// nothing names the place a panic that is neither the script's own
+			// error nor a Go runtime failure came from, so keep its stack
+			gologger.Debug().Msgf("javascript runtime panic: %v\n%s", recovered, debug.Stack())
+		}
+		value, err = nil, ScriptError(recovered)
+	}()
+	value, err = vm.RunProgram(program)
+	if err != nil {
+		// The runtime reports a script's exception as an error, and reading that
+		// error's text runs the script: it is turned into the text it stands for
+		// here, where the recover above still covers it. A call stack that ran
+		// out is named as such, because the position alone does not tell a
+		// template author what stopped them.
+		err = ScriptError(err)
+	}
+	return value, err
+}
+
+// ScriptError turns a panic raised while running a script, or while reading the
+// value it returned, into the error it stands for. The runtime's own errors
+// keep their type, so a caller can still match them with errors.Is or errors.As,
+// and a call stack that ran out is named as such.
+//
+// The text of a script's own exception is taken here, once, under a recover:
+// rendering it runs the script's toString, which can throw again, and the error
+// handed on carries the text it rendered instead of the exception.
+func ScriptError(recovered any) error {
+	switch r := recovered.(type) {
+	case *goja.InterruptedError:
+		// the caller interrupted the run, and matches its own context error
+		return r
+	case *goja.StackOverflowError:
+		return &scriptError{text: callDepthExceeded(), overflow: r}
+	case *goja.Exception:
+		raised, unwrapped := unwrapException(r)
+		if interrupted, ok := raised.(*goja.InterruptedError); ok {
+			return interrupted
+		}
+		if unwrapped != nil {
+			text, raised := renderText(unwrapped.Error, unreadableErrorText)
+			if interrupted, ok := raised.(*goja.InterruptedError); ok {
+				return interrupted
+			}
+			return &scriptError{text: text, exception: r, cause: unwrapped}
+		}
+		text, raised := renderText(r.Error, unreadableErrorText)
+		if interrupted, ok := raised.(*goja.InterruptedError); ok {
+			return interrupted
+		}
+		return &scriptError{text: text, exception: r}
+	case error:
+		// an error the runtime already returned: its text is the runtime's own,
+		// and no script code runs to read it
+		return r
+	}
+	text, _ := renderText(func() string { return fmt.Sprintf("javascript runtime panic: %v", recovered) }, "javascript runtime panic")
+	return &scriptError{text: text}
+}
+
+// callDepthExceeded is the message a script that recursed past the bound gets.
+func callDepthExceeded() string {
+	return fmt.Sprintf("javascript call depth exceeded %d frames", maxJSCallDepth)
+}
+
+// unreadableErrorText stands in for an exception whose own text throws.
+const unreadableErrorText = "javascript error whose text cannot be read"
+
+// scriptError carries text that was rendered where a script could not run
+// again: formatting it a second time would run the script's own code.
+//
+// It wraps nothing on purpose. errkit renders the innermost error it can reach,
+// and the exception is a script value whos
```

**File**: `pkg/protocols/common/protocolstate/js_bound_test.go` (added, +132/-0)
```diff
@@ -0,0 +1,132 @@
+package protocolstate
+
+import (
+	"errors"
+	"testing"
+
+	"github.com/projectdiscovery/goja"
+	"github.com/projectdiscovery/utils/errkit"
+	"github.com/stretchr/testify/require"
+)
+
+// a script that recurses without end is stopped with an error instead of
+// growing the process until it is killed
+func TestRunProgramStopsADeepRecursion(t *testing.T) {
+	vm := NewJSRuntime()
+	program, err := goja.Compile("deep.js", `
+		function down(n) { return down(n + 1) + 1; }
+		Export(down(0));
+	`, false)
+	require.NoError(t, err)
+
+	_, err = RunProgram(vm, program)
+	require.Error(t, err)
+	var overflow *goja.StackOverflowError
+	require.ErrorAs(t, err, &overflow, "the recursion was not stopped as a stack overflow: %v", err)
+}
+
+// a panic raised inside the runtime is returned as an error, and an error the
+// runtime already returned keeps its own message
+func TestRunProgramReturnsAPanicAsAnError(t *testing.T) {
+	vm := NewJSRuntime()
+	require.NoError(t, vm.Set("boom", func() { panic("native failure") }))
+	program, err := goja.Compile("boom.js", `Export(boom());`, false)
+	require.NoError(t, err)
+
+	_, err = RunProgram(vm, program)
+	require.Error(t, err)
+
+	broken, err := goja.Compile("broken.js", `Export(undefinedFunction());`, false)
+	require.NoError(t, err)
+	_, err = RunProgram(NewJSRuntime(), broken)
+	require.Error(t, err)
+	require.Contains(t, err.Error(), "undefinedFunction")
+}
+
+// a thrown value whose own reading throws is reported as text: the runtime reads
+// the value to describe the exception, and a Proxy trap or a getter in it runs at
+// that moment, so a script could otherwise crash the process from the handler
+// that is meant to stop it
+func TestScriptErrorSurvivesAThrowWhoseValueCannotBeRead(t *testing.T) {
+	vm := NewJSRuntime()
+	program, err := goja.Compile("proxy.js", `
+		var p = new Proxy({}, { getPrototypeOf() { throw p } });
+		throw p;
+	`, false)
+	require.NoError(t, err)
+
+	var runErr error
+	require.NotPanics(t, func() { _, runErr = RunProgram(vm, program) })
+	require.Error(t, runErr)
+
+	require.NotPanics(t, func() { _ = runErr.Error() })
+	require.NotEmpty(t, runErr.Error())
+}
+
+// the exception stays matchable, and rendering the error that stands for it never
+// runs the script again, whichever goroutine does the rendering
+func TestScriptErrorKeepsAThrownObjectFromRunningAgain(t *testing.T) {
+	vm := NewJSRuntime()
+	program, err := goja.Compile("throw.js", `throw { toString() { throw this } };`, false)
+	require.NoError(t, err)
+
+	_, err = RunProgram(vm, program)
+	require.Error(t, err)
+
+	var exception *goja.Exception
+	require.ErrorAs(t, err, &exception, "the exception is still matchable: %v", err)
+
+	var wrapped error
+	require.NotPanics(t, func() {
+		wrapped = errkit.Append(errkit.Wrapf(err, "pre-condition failed"))
+		_ = wrapped.Error()
+	})
+	require.Contains(t, wrapped.Error(), "pre-condition failed")
+}
+
+// the bound a recursion hit is named in the error after it is wrapped, because
+// errkit renders the innermost error it can reach
+func TestScriptErrorKeepsTheCallDepthTextThroughErrkit(t *testing.T) {
+	vm := NewJSRuntime()
+	program, err := goja.Compile("deep.js", `
+		function down(n) { return down(n + 1) + 1; }
+		Export(down(0));
+	`, false)
+	require.NoError(t, err)
+
+	_, err = RunProgram(vm, program)
+	require.Error(t, err)
+
+	var wrapped error
+	require.NotPanics(t, func() { wrapped = errkit.Wrapf(err, "failed to execute flow") })
+	require.Contains(t, wrapped.Error(), "javascript call depth exceeded 4096 frames")
+}
+
+// a Go error a script throws stays matchable through the error the runtime
+// reports: it is a Go value, and reading it runs no script code
+func TestScriptErrorKeepsAThrownGoErrorMatchable(t *testing.T) {
+	sentinel := errors.New("sentinel")
+	vm := NewJSRuntime()
+	require.NoError(t, vm.Set("boom", func(goja.FunctionCall) goja.Value {
+		return vm.NewGoError(sentinel)
+	}))
+	program, err := goja.Compile("boom.js", `throw boom()`, false)
+	require.NoError(t, err)
+
+	_, err = RunProgram(vm, program)
+	require.Error(t, err)
+	require.ErrorIs(t, err, sentinel, "the Go error the script threw is no longer matchable")
+}
+
+// an interruption raised while an error's text is rendered is the reason the run
+// stopped, not text: it is handed back as itself so a caller can still match it
+func TestRenderTextReportsAnInterruption(t *testing.T) {
+	interrupted := &goja.InterruptedError{}
+	text, raised := renderText(func() string { panic(interrupted) }, "fallback")
+	require.Equal(t, "fallback", text)
+	require.Same(t, interrupted, raised)
+
+	text, raised = renderText(func() string { return "text" }, "fallback")
+	require.Equal(t, "text", text)
+	require.Nil(t, raised)
+}
```

**File**: `pkg/tmplexec/flow/flow_executor.go` (modified, +7/-1)
```diff
@@ -14,6 +14,7 @@ import (
 	"github.com/projectdiscovery/nuclei/v3/pkg/output"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/generators"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
 	"github.com/projectdiscovery/nuclei/v3/pkg/scan"
 	templateTypes "github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
 	"github.com/projectdiscovery/nuclei/v3/pkg/tmplexec/utils"
@@ -309,9 +310,14 @@ func (f *FlowExecutor) ExecuteWithResults(ctx *scan.ScanContext) error {
 	runtime.SetContextValue("executionId", f.options.Options.ExecutionId)
 
 	// pass flow and execute the js vm and handle errors
-	_, err = runtime.RunProgram(f.program)
+	_, err = protocolstate.RunProgram(runtime, f.program)
 	f.reconcileProgress()
 	if err != nil {
+		// The runtime hands back its own exception, whose text runs the script:
+		// rendering it here, in LogError and in the wrapped error, would run script
+		// code on this goroutine, outside the recover that stopped the run. It is
+		// turned into the text it stands for first, once, where that is safe.
+		err = protocolstate.ScriptError(err)
 		ctx.LogError(err)
 		return errkit.Wrapf(err, "failed to execute flow\n%v\n", f.options.Flow)
 	}
```

**File**: `pkg/tmplexec/flow/flow_script_error_test.go` (added, +109/-0)
```diff
@@ -0,0 +1,109 @@
+package flow_test
+
+import (
+	"bytes"
+	"context"
+	"fmt"
+	"os"
+	"path/filepath"
+	"testing"
+	"time"
+
+	"github.com/projectdiscovery/gologger"
+	"github.com/projectdiscovery/gologger/levels"
+	"github.com/projectdiscovery/gologger/writer"
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
+	"github.com/projectdiscovery/nuclei/v3/pkg/scan"
+	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
+	"github.com/projectdiscovery/nuclei/v3/pkg/utils"
+)
+
+// flowThrowsTemplate is a flow that throws before it runs a request. The request
+// is never sent, so the target it names does not have to be reachable.
+const flowThrowsTemplate = `id: flow-throws
+
+info:
+  name: flow throws
+  author: test
+  severity: info
+
+flow: |
+  %s
+
+http:
+  - method: GET
+    path:
+      - "http://127.0.0.1:1/a"
+    matchers:
+      - type: status
+        status:
+          - 200
+`
+
+// executeThrowingFlow runs a flow whose body is flowBody and returns what it
+// logged and the error it reported. A flow that does not return is a failure:
+// the error of a script is rendered by the executor, and a value whose text
+// throws would otherwise leave the scan context locked and its worker waiting
+// forever.
+func executeThrowingFlow(t *testing.T, flowBody string) (string, error) {
+	t.Helper()
+	setup()
+
+	var logged bytes.Buffer
+	gologger.DefaultLogger.SetWriter(&utils.CaptureWriter{Buffer: &logged})
+	gologger.DefaultLogger.SetMaxLevel(levels.LevelWarning)
+	t.Cleanup(func() {
+		// gologger's own defaults: it has no getter to save the previous ones
+		gologger.DefaultLogger.SetWriter(writer.NewCLI())
+		gologger.DefaultLogger.SetMaxLevel(levels.LevelInfo)
+	})
+
+	path := filepath.Join(t.TempDir(), "flow-throws.yaml")
+	require.NoError(t, os.WriteFile(path, fmt.Appendf(nil, flowThrowsTemplate, flowBody), 0o600))
+
+	template, err := templates.Parse(path, nil, executerOpts)
+	require.NoError(t, err)
+	require.NoError(t, template.Executer.Compile())
+
+	input := contextargs.NewWithInput(context.Background(), "http://127.0.0.1:1")
+	ctx := scan.NewScanContext(context.Background(), input)
+
+	done := make(chan error, 1)
+	go func() {
+		_, execErr := template.Executer.Execute(ctx)
+		done <- execErr
+	}()
+
+	select {
+	case execErr := <-done:
+		return logged.String(), execErr
+	case <-time.After(10 * time.Second):
+		t.Fatal("the flow did not return: its error was rendered while the scan context was locked")
+		return "", nil
+	}
+}
+
+// a flow that throws a value with no readable text ends with an error instead of
+// hanging its worker: the value is turned into text before anything logs it,
+// because logging renders it while holding the scan context's locks
+//
+//nolint:paralleltest // setup() fills a package-level executerOpts and the logger is process global
+func TestFlowReportsAThrownValueWithNoText(t *testing.T) {
+	logged, execErr := executeThrowingFlow(t, "throw Object.create(null);")
+
+	require.Error(t, execErr)
+	require.Contains(t, logged+execErr.Error(), "failed to execute flow")
+}
+
+// the bound a flow hit is named in what the flow reports: the runtime's own
+// position text alone does not tell a template author what stopped the run
+//
+//nolint:paralleltest // setup() fills a package-level executerOpts and the logger is process global
+func TestFlowReportsTheCallDepthOfARecursion(t *testing.T) {
+	logged, execErr := executeThrowingFlow(t, "function f(){ return f() + 1 } f();")
+
+	require.Error(t, execErr)
+	require.Contains(t, logged+execErr.Error(), "javascript call depth exceeded 4096 frames")
+}
```

---

### Incident Patch 2: `09d2c1c3` (2026-12-27)
**Commit Message**: fix(extractors): keep a JSON integer exact instead of rounding it through a float (#8878)

**File**: `pkg/operators/extractors/extract.go` (modified, +88/-1)
```diff
@@ -1,7 +1,9 @@
 package extractors
 
 import (
+	stdjson "encoding/json"
 	"fmt"
+	"math"
 	"strings"
 
 	"github.com/antchfx/htmlquery"
@@ -198,7 +200,26 @@ func (e *Extractor) ExtractJSON(corpus string) map[string]struct{} {
 
 	var jsonObj interface{}
 
-	if err := json.Unmarshal([]byte(corpus), &jsonObj); err != nil {
+	// Decode numbers as json.Number, not float64: a float64 holds integers
+	// exactly only up to 2^53, so an id like 741234567890123456 would read back
+	// as 741234567890123500. gojq turns a json.Number into an int or a
+	// *big.Int, which keeps every digit.
+	// The whole corpus has to be one JSON value. The JSON implementation used
+	// here accepts a document followed by other content, so `{"id":1} garbage`
+	// and a second document both decoded and extracted from a corpus the
+	// extractor used to reject.
+	if !stdjson.Valid([]byte(corpus)) {
+		return results
+	}
+	if err := json.UnmarshalUseNumber([]byte(corpus), &jsonObj); err != nil {
+		return results
+	}
+	// gojq parses a number that does not fit an int or a float64 with big.Int,
+	// in time quadratic in its length, so a response carrying one number of
+	// millions of digits would hold the CPU for seconds. No such number fits a
+	// float64, so the document extracted nothing before and still extracts
+	// nothing.
+	if hasSlowNumber(jsonObj) {
 		return results
 	}
 
@@ -218,6 +239,12 @@ func (e *Extractor) ExtractJSON(corpus string) map[string]struct{} {
 			if _, ok := v.(error); ok {
 				break
 			}
+			// gojq turns a decimal or exponent literal too large for a float64,
+			// such as 1e400, into an infinity. Skip any result that carries one
+			// instead of reporting "+Inf"; the other results still extract.
+			if hasNonFinite(v) {
+				continue
+			}
 			// A nil is the absence of a value: jq yields it both for an explicit
 			// null and for a key that is not there. Recording it as an empty
 			// extraction is indistinguishable from extracting an empty string the
@@ -383,3 +410,63 @@ func xmlHasAttr(n *xmlquery.Node, name string) bool {
 	}
 	return false
 }
+
+// maxJSONNumberLength bounds the length of a number literal handed to gojq.
+// It is well above the 309 digits of the largest float64.
+const maxJSONNumberLength = 1024
+
+// hasSlowNumber reports whether a decoded document holds a number literal that
+// gojq would parse in quadratic time, directly or inside a map or a slice. gojq
+// parses a literal with big.Int unless it has a ".", "e" or "E" and fits a
+// float64, so a literal longer than maxJSONNumberLength that does not is slow.
+// A long fraction, with or without a small exponent, parses as a float and is
+// not slow.
+func hasSlowNumber(value interface{}) bool {
+	switch typed := value.(type) {
+	case json.Number:
+		if len(typed) <= maxJSONNumberLength {
+			return false
+		}
+		if !strings.ContainsAny(string(typed), ".eE") {
+			return true
+		}
+		_, err := typed.Float64()
+		return err != nil
+	case map[string]interface{}:
+		for _, item := range typed {
+			if hasSlowNumber(item) {
+				return true
+			}
+		}
+	case []interface{}:
+		for _, item := range typed {
+			if hasSlowNumber(item) {
+				return true
+			}
+		}
+	}
+	return false
+}
+
+// hasNonFinite reports whether a result carries an infinity or a NaN, directly or
+// inside a map or a slice. A composite result reaches the same place a scalar
+// does, and a value that cannot be marshaled would be printed by fmt instead.
+func hasNonFinite(value interface{}) bool {
+	switch typed := value.(type) {
+	case float64:
+		return math.IsInf(typed, 0) || math.IsNaN(typed)
+	case map[string]interface{}:
+		for _, item := range typed {
+			if hasNonFinite(item) {
+				return true
+			}
+		}
+	case []interface{}:
+		for _, item := range typed {
+			if hasNonFinite(item) {
+				return true
+			}
+		}
+	}
+	return false
+}
```

**File**: `pkg/operators/extractors/extract_json_precision_test.go` (added, +73/-0)
```diff
@@ -0,0 +1,73 @@
+package extractors
+
+import (
+	"strings"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+// A JSON integer wider than 2^53 does not survive a float64 round trip. The
+// extractor used to decode with float64, so an id such as a Discord or
+// Twitter snowflake came back with its last digits changed.
+func TestExtractJSONKeepsIntegersExact(t *testing.T) {
+	tests := []struct {
+		name   string
+		corpus string
+		query  string
+		want   []string
+	}{
+		{"small integer", `{"v":42}`, ".v", []string{"42"}},
+		{"two to the fifty third plus one", `{"n":9007199254740993}`, ".n", []string{"9007199254740993"}},
+		{"eighteen digit id", `{"id":741234567890123456}`, ".id", []string{"741234567890123456"}},
+		{"twenty digit id", `{"id":12345678901234567890}`, ".id", []string{"12345678901234567890"}},
+		{"negative twenty digit id", `{"id":-12345678901234567890}`, ".id", []string{"-12345678901234567890"}},
+		{"nested id", `{"user":{"id":741234567890123456}}`, ".user.id", []string{"741234567890123456"}},
+		{"id in an array", `{"ids":[1,741234567890123456]}`, ".ids[]", []string{"1", "741234567890123456"}},
+		{"float keeps its value", `{"v":1.5}`, ".v", []string{"1.5"}},
+		{"exponent keeps its value", `{"v":1e20}`, ".v", []string{"100000000000000000000"}},
+		{"integer written as a float", `{"v":1.0}`, ".v", []string{"1"}},
+		{"id sent as a string", `{"id":"741234567890123456"}`, ".id", []string{"741234567890123456"}},
+		{"exponent too large for a float", `{"v":1e400}`, ".v", nil},
+		{"negative exponent too large for a float", `{"v":-1e400}`, ".v", nil},
+		{"id next to an overflowing exponent", `{"v":1e400,"id":741234567890123456}`, ".id", []string{"741234567890123456"}},
+		{"composite result carrying an overflowing exponent", `{"v":1e400}`, ".", nil},
+		{"array result carrying an overflowing exponent", `{"v":[1e400]}`, ".v", nil},
+		{"integer at the length bound", `{"v":1` + strings.Repeat("0", 1023) + `}`, ".v", []string{"1" + strings.Repeat("0", 1023)}},
+		{"integer past the length bound", `{"v":1` + strings.Repeat("0", 1024) + `,"id":"x"}`, ".id", nil},
+		{"nested negative integer past the length bound", `{"a":[{"v":-1` + strings.Repeat("0", 1024) + `}],"id":"x"}`, ".id", nil},
+		{"long mantissa with an exponent past the length bound", `{"v":1` + strings.Repeat("7", 1100) + `e5,"id":"x"}`, ".id", nil},
+		{"long mantissa with a fraction and an overflowing exponent", `{"v":1` + strings.Repeat("7", 1100) + `.5e999,"id":"x"}`, ".id", nil},
+		{"long mantissa with a negative exponent past the length bound", `{"v":1` + strings.Repeat("7", 1100) + `e-5,"id":"x"}`, ".id", nil},
+		{"long integer part followed by a fraction", `{"v":1` + strings.Repeat("7", 1100) + `.5,"id":"x"}`, ".id", nil},
+		{"long fraction with a small exponent", `{"v":1.` + strings.Repeat("0", 2000) + `e2,"id":"x"}`, ".id", []string{"x"}},
+		{"long decimal is not an integer", `{"v":1.` + strings.Repeat("0", 2000) + `,"id":"x"}`, ".id", []string{"x"}},
+		{"trailing text after the document", `{"id":1} garbage`, ".id", nil},
+		{"second document after the first", `{"id":1}{"id":2}`, ".id", nil},
+		{"trailing whitespace is not content", "{\"id\":1}  \n\t", ".id", []string{"1"}},
+	}
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			extractor := &Extractor{
+				Type: ExtractorTypeHolder{ExtractorType: JSONExtractor},
+				JSON: []string{test.query},
+			}
+			require.NoError(t, extractor.CompileExtractors())
+
+			got := extractor.ExtractJSON(test.corpus)
+			require.Len(t, got, len(test.want))
+			for _, want := range test.want {
+				_, ok := got[want]
+				require.Truef(t, ok, "extracted %v, want it to contain %q", keys(got), want)
+			}
+		})
+	}
+}
+
+func keys(m map[string]struct{}) []string {
+	out := make([]string, 0, len(m))
+	for k := range m {
+		out = append(out, k)
+	}
+	return out
+}
```

---

### Incident Patch 3: `eecbea62` (2026-12-27)
**Commit Message**: fix(code): decide a run's outcome where the worker returns it (#9280)

**File**: `pkg/protocols/code/code.go` (modified, +7/-8)
```diff
@@ -35,7 +35,6 @@ import (
 	protocolutils "github.com/projectdiscovery/nuclei/v3/pkg/protocols/utils"
 	templateTypes "github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
 	"github.com/projectdiscovery/nuclei/v3/pkg/types"
-	contextutil "github.com/projectdiscovery/utils/context"
 	"github.com/projectdiscovery/utils/errkit"
 )
 
@@ -312,8 +311,8 @@ func (request *Request) ExecuteWithResults(input *contextargs.Context, dynamicVa
 	runMetaSrc := metaSrc
 	ctx, cancel := context.WithTimeoutCause(input.Context(), request.options.Options.GetTimeouts().CodeExecutionTimeout, ErrCodeExecutionDeadline)
 	defer cancel()
-	// Note: we use contextutil despite the fact that gozero accepts context as argument
-	gOutput, err := contextutil.ExecFuncWithTwoReturns(ctx, func() (*gozerotypes.Result, error) {
+	// the run is given its own context with the code execution deadline
+	gOutput, err, completed := execFuncWithOutcome(ctx, func() (*gozerotypes.Result, error) {
 		// Cleanup runs in the worker so a timed-out run still owns its source
 		// until the engine returns. gozero closes this descriptor before it runs
 		// the source (EarlyCloseFileDescriptor), and its Cleanup stops at that
@@ -342,10 +341,10 @@ func (request *Request) ExecuteWithResults(input *contextargs.Context, dynamicVa
 		}
 		return request.gozero.Eval(ctx, src, metaSrc)
 	})
-	// the outcome is read here, at the execution boundary: a run that finished
-	// before its deadline is a finished run, even if the deadline passes while
-	// its output is logged
-	unfinished := ctx.Err() != nil
+	// the outcome is the one the helper reported: a run that finished before its
+	// deadline is a finished run, even if the deadline passes while its output is
+	// logged, and reading ctx.Err() here could not tell the two apart
+	unfinished := !completed
 	if gOutput == nil {
 		// write error to stderr buff
 		var buff bytes.Buffer
@@ -450,7 +449,7 @@ func (request *Request) ExecuteWithResults(input *contextargs.Context, dynamicVa
 			request.registerInteractshWithoutResponse(input, data, interactshURLs)
 		}
 		request.options.Progress.IncrementFailedRequestsBy(1)
-		return errkit.Wrap(ctx.Err(), "code execution stopped before the script finished")
+		return stoppedRunError(ctx, err)
 	}
 
 	// todo #1: interactsh async callback should be eliminated as it lead to ton of code duplication
```

**File**: `pkg/protocols/code/exec_outcome.go` (added, +97/-0)
```diff
@@ -0,0 +1,97 @@
+package code
+
+import (
+	"context"
+	"errors"
+	"os/exec"
+
+	"github.com/projectdiscovery/utils/errkit"
+)
+
+// execResult is what a worker produced, sent once it returns.
+type execResult[T any] struct {
+	value T
+	err   error
+}
+
+// execFuncWithOutcome runs fn and reports whether fn's result is the run's
+// answer, rather than the run being stopped before it produced one.
+//
+// The outcome cannot be read from the context afterwards: a worker that returns
+// its result as the deadline expires leaves ctx.Err() non-nil, and the caller
+// then cannot tell a finished run from one the deadline stopped. A result that
+// is already there when the context is done is the run's result, and a result
+// that carries the interruption itself, which is what an engine returns when its
+// command is killed, is a stopped run: the output it carries is partial.
+//
+// fn must not cancel the context it is given: a cancellation from inside the
+// worker is the run stopping itself, and the helper reports it as a stop unless
+// the result arrived first.
+func execFuncWithOutcome[T any](ctx context.Context, fn func() (T, error)) (T, error, bool) {
+	results := make(chan execResult[T], 1)
+	go func() {
+		value, err := fn()
+		results <- execResult[T]{value: value, err: err}
+	}()
+
+	result, produced := awaitOutcome(ctx, results)
+	if !produced {
+		var zero T
+		return zero, ctx.Err(), false
+	}
+	if interrupted(result.err) || killedByDeadline(ctx, result.err) {
+		var zero T
+		return zero, result.err, false
+	}
+	return result.value, result.err, true
+}
+
+// awaitOutcome waits for the worker's result or for the context to be done, and
+// reports whether a result was produced. A result that has already arrived when
+// the context is done is the run's result.
+func awaitOutcome[T any](ctx context.Context, results <-chan execResult[T]) (execResult[T], bool) {
+	select {
+	case result := <-results:
+		return result, true
+	case <-ctx.Done():
+		select {
+		case result := <-results:
+			return result, true
+		default:
+			return execResult[T]{}, false
+		}
+	}
+}
+
+// interrupted reports whether err is the run being stopped rather than the
+// script failing on its own: an engine whose command is killed returns the
+// context's error, and the output it carries is partial.
+func interrupted(err error) bool {
+	return errors.Is(err, context.DeadlineExceeded) || errors.Is(err, context.Canceled)
+}
+
+// killedByDeadline reports whether err is a local command the deadline killed:
+// gozero returns the command's own error ("signal: killed"), not the context's.
+// Only a command ended by a signal once the context is done counts: a script
+// that exited with its own failing code is a finished run, and its output is
+// its answer.
+func killedByDeadline(ctx context.Context, err error) bool {
+	if ctx.Err() == nil {
+		return false
+	}
+	var exitErr *exec.ExitError
+	return errors.As(err, &exitErr) && exitErr.ExitCode() == -1
+}
+
+// stoppedRunError is the error of a run that never finished: the context's when
+// it is done, and the run's own otherwise. An engine with a timeout of its own
+// (the docker sandbox) can end first with an error that wraps the deadline while
+// the context is still live, and wrapping the nil context error would report
+// the failed run as a success.
+func stoppedRunError(ctx context.Context, runErr error) error {
+	cause := ctx.Err()
+	if cause == nil {
+		cause = runErr
+	}
+	return errkit.Wrap(cause, "code execution stopped before the script finished")
+}
```

**File**: `pkg/protocols/code/exec_outcome_test.go` (added, +211/-0)
```diff
@@ -0,0 +1,211 @@
+package code
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"os/exec"
+	"runtime"
+	"testing"
+	"time"
+
+	"github.com/projectdiscovery/gozero/cmdexec"
+	"github.com/stretchr/testify/require"
+)
+
+// a run that finished before its deadline is a finished run, even when the
+// deadline passes before its output is logged
+func TestExecFuncWithOutcomeKeepsARunThatFinished(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	defer cancel()
+
+	value, err, completed := execFuncWithOutcome(ctx, func() (string, error) {
+		return "patched", nil
+	})
+	require.True(t, completed, "a run that returned its result was reported as unfinished")
+	require.Equal(t, "patched", value)
+	require.NoError(t, err)
+
+	// the deadline passes while the result is being logged: the outcome the
+	// helper reported does not change
+	cancel()
+	require.True(t, completed)
+	require.ErrorIs(t, ctx.Err(), context.Canceled)
+}
+
+// a worker that has not produced a result when the context is done was stopped
+// by it, and the worker is released only for the test to end
+func TestExecFuncWithOutcomeReportsAWorkerThatIsStillRunning(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	release := make(chan struct{})
+	t.Cleanup(func() {
+		cancel()
+		close(release)
+	})
+
+	blocked := make(chan struct{})
+	done := make(chan bool, 1)
+	go func() {
+		_, _, completed := execFuncWithOutcome(ctx, func() (string, error) {
+			close(blocked)
+			<-release
+			return "patched", nil
+		})
+		done <- completed
+	}()
+
+	<-blocked
+	cancel()
+	require.False(t, <-done)
+}
+
+// an engine that is killed returns the interruption with its partial output: the
+// run is a stopped run, and the partial output is not its answer
+func TestExecFuncWithOutcomeTreatsAnInterruptedResultAsUnfinished(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	defer cancel()
+
+	value, err, completed := execFuncWithOutcome(ctx, func() (string, error) {
+		return "partial", context.DeadlineExceeded
+	})
+	require.False(t, completed, "a killed run's partial output was reported as a finished run")
+	require.ErrorIs(t, err, context.DeadlineExceeded)
+	require.Equal(t, "", value)
+}
+
+// an ordinary failure is a finished run: the script ran and failed, and its
+// output is the run's answer
+func TestExecFuncWithOutcomeKeepsAFailedScriptFinished(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	defer cancel()
+
+	value, err, completed := execFuncWithOutcome(ctx, func() (string, error) {
+		return "boom", errors.New("exit status 1")
+	})
+	require.True(t, completed)
+	require.Equal(t, "boom", value)
+	require.EqualError(t, err, "exit status 1")
+}
+
+// a result that has already arrived when the context is done is the run's
+// result, whichever branch the select reads first
+func TestAwaitOutcomeKeepsAResultThatIsAlreadyThere(t *testing.T) {
+	for i := 0; i < 100; i++ {
+		ctx, cancel := context.WithCancel(context.Background())
+		cancel()
+
+		results := make(chan execResult[string], 1)
+		results <- execResult[string]{value: "patched"}
+
+		result, produced := awaitOutcome(ctx, results)
+		require.True(t, produced, "a result that had already arrived was dropped for the deadline")
+		require.Equal(t, "patched", result.value)
+	}
+}
+
+// nothing published when the context is done is a stopped run
+func TestAwaitOutcomeReportsAWorkerThatDidNotPublish(t *testing.T) {
+	ctx, cancel := context.WithCancel(context.Background())
+	cancel()
+
+	result, produced := awaitOutcome(ctx, make(chan execResult[string], 1))
+	require.False(t, produced)
+	require.Equal(t, "", result.value)
+}
+
+// lateWaiter is the run's context as seen by a caller scheduled only after the
+// worker returned: its Done is never read first, and Err is the deadline's.
+type lateWaiter struct{ context.Context }
+
+func (lateWaiter) Done() <-chan struct{} { return nil }
+
+// a script the deadline killed comes back from gozero with "signal: killed",
+// not the context's error: when that result reaches a late caller first, the
+// run is still a stopped run and its partial output is not its answer
+func TestExecFuncWithOutcomeTreatsAKilledScriptAsUnfinished(t *testing.T) {
+	if runtime.GOOS == "windows" {
+		t.Skip("a killed process exits with code 1 on windows, not by a signal")
+	}
+	if _, err := exec.LookPath("sh"); err != nil {
+		t.Skip("sh is not available")
+	}
+	ctx, cancel := context.WithTimeout(context.Background(), 100*time.Millisecond)
+	defer cancel()
+
+	value, err, completed := execFuncWithOutcome(lateWaiter{ctx}, func() (string, error) {
+		cmd, err := cmdexec.NewCommand("sh", "-c", "echo partial; exec sleep 5")
+		if err != nil {
+			return "", err
+		}
+		res, err := cmd.Execute(ctx)
+		return res.Stdout.String(), err
+	})
+	require.Error(t, err)
+	require.False(t, completed, "a killed script's partial output was reported as a finished run: %v", err)
+	require.Equal(t, "", value)
+}
+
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

## X. javascript): bound a script's call depth and recover its panic

**RULE**:
When implementing operations in `pkg/js/compiler/compiler.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8b0a09bc`: javascript): bound a script's call depth and recover its panic. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/js/compiler/compiler.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:

	// exportedResult is the value the script returned, as a Go value, and
	// resultSuccess its boolean form. The session fills both in the goroutine
	// that ran the script: exporting the result runs the script's getters, so
	// it has to stay under the recover and the execution timeout that only
	// cover that goroutine.
	exportedResult any
	resultSuccess  bool
	_, err := ExecuteProgram(ctx, program, args, opts)
		// the error's text was taken in the goroutine that ran the script, so
		// nothing here runs the script's own code again
	res["response"] = opts.exportedResult
	res["success"] = opts.resultSuccess
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	results, err := ExecuteProgram(ctx, program, args, opts)
		if val, ok := err.(*goja.Exception); ok {
			if x := val.Unwrap(); x != nil {
				err = x
			}
		}
	res["response"] = results.Export()
	res["success"] = results.ToBoolean()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8b0a09bc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
