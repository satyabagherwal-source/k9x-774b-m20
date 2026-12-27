# Domain G — Architecture Intelligence: Architecture Intelligence: projectdiscovery-nuclei-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T01:21:02.669Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T01:21:02.669Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery-nuclei-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source**: github ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Source Version**: `e14e6e2a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-27T01:20:53.442Z  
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
> **Harvest Timestamp**: 2026-12-27T01:20:53.436Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `projectdiscovery/nuclei`
- **Description**: Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 34043 stars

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
func (e *Engine) expectedWork(templatesList, targetBound []*templates.Template, target provider.InputProvider, unscopedRequests int) (requests, tasks int64) {
	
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

	// Root steps run one after another, and each waits for its own branch
	// before it returns, so the tree is finished when the loop is.
	for _, template := range w.Workflows {
		if template == nil {
			continue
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
						children.Go(func() {
							release := slotRelease(swg)
							defer release()

							// Clone the input: sibling subtemplates run in
							// parallel and write their extracts into it.
							subCtx := scan.NewScanContext(ctx.Context(), ctx.Input.Clone())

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
				return err
			}
			children.Go(func() {
				release := slotRelease(swg)
				defer release()

				// Clone the input: sibling subtemplates run in parallel and
				// write their extracts into it.
				subCtx := scan.NewScanContext(ctx.Context(), ctx.Input.Clone())

				// The child keeps its extracts in its cloned input, as above.
				stepErr := e.runWorkflowStep(subtemplate, subCtx, results, swg, release, nil)
				if stepErr != nil {
					gologger.Warning().Msgf(workflowStepExecutionError, subtemplate.Template, stepErr)
				}
			})
		}
	}
	return mainErr
}

func (e *Engine) syncWorkflowInputToTemplateCtx(executer *workflows.ProtocolExecuterPair, input *contextargs.Context) {
	if executer == nil || executer.Options == nil || input == ni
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

### Incident Patch 1: `afb4414d` (2026-12-26)
**Commit Message**: fix(markdown): keep the content of code blocks as it is (#9135)

**File**: `pkg/reporting/exporters/markdown/util/markdown_formatter.go` (modified, +50/-13)
```diff
@@ -12,8 +12,8 @@ func (markdownFormatter MarkdownFormatter) MakeBold(text string) string {
 }
 
 func (markdownFormatter MarkdownFormatter) CreateCodeBlock(title string, content string, language string) string {
-	escapedContent := escapeCodeBlockMarkdown(content)
-	return fmt.Sprintf("\n%s\n```%s\n%s\n```\n", markdownFormatter.MakeBold(title), language, escapedContent)
+	content, fence := fenceContent(content)
+	return fmt.Sprintf("\n%s\n%s%s\n%s\n%s\n", markdownFormatter.MakeBold(title), fence, language, content, fence)
 }
 
 func (markdownFormatter MarkdownFormatter) CreateTable(headers []string, rows [][]string) (string, error) {
@@ -28,19 +28,56 @@ func (markdownFormatter MarkdownFormatter) CreateHorizontalLine() string {
 	return CreateHorizontalLine()
 }
 
-// escapeCodeBlockMarkdown only escapes the bare minimum characters needed
-// for code blocks and other sections where readability is important
+// maxBacktickRun is the longest run of backticks that a code block keeps.
+// cmark-gfm stores the length of a fence in one byte, so a fence of more than
+// 255 backticks is closed by a line of 255.
+const maxBacktickRun = 254
+
+// fenceContent returns the content of a code block and a fence that the content
+// cannot close: one backtick longer than the longest run of backticks in it, and
+// at least three.
 //
-// For content inside code blocks, we only need to escape backticks
-// and backslashes to prevent breaking out
-func escapeCodeBlockMarkdown(text string) string {
-	minimalChars := []string{
-		"\\", "`",
+// Backslash escapes do not work inside a code block, they would be shown as part
+// of the content, so the content is kept as it is. Only a run of backticks that
+// is too long for any fence is split with spaces.
+func fenceContent(content string) (string, string) {
+	longest := longestBacktickRun(content)
+	if longest > maxBacktickRun {
+		content = splitBacktickRuns(content)
+		longest = maxBacktickRun
 	}
+	return content, strings.Repeat("`", max(3, longest+1))
+}
+
+// splitBacktickRuns puts a space after every maxBacktickRun backticks of a run
+// that goes on. Shorter runs and the rest of the text stay as they are.
+func splitBacktickRuns(text string) string {
+	var builder strings.Builder
+	run := 0
+	for i := 0; i < len(text); i++ {
+		switch {
+		case text[i] != '`':
+			run = 0
+		case run == maxBacktickRun:
+			builder.WriteByte(' ')
+			run = 1
+		default:
+			run++
+		}
+		builder.WriteByte(text[i])
+	}
+	return builder.String()
+}
 
-	result := text
-	for _, char := range minimalChars {
-		result = strings.ReplaceAll(result, char, "\\"+char)
+func longestBacktickRun(text string) int {
+	longest, run := 0, 0
+	for i := 0; i < len(text); i++ {
+		if text[i] != '`' {
+			run = 0
+			continue
+		}
+		run++
+		longest = max(longest, run)
 	}
-	return result
+	return longest
 }
```

**File**: `pkg/reporting/exporters/markdown/util/markdown_utils_test.go` (modified, +37/-37)
```diff
@@ -90,53 +90,53 @@ func TestCreateTemplateInfoTable3Columns(t *testing.T) {
 	require.Equal(t, expected, table)
 }
 
-func TestEscapeCodeBlockMarkdown(t *testing.T) {
+func TestCreateCodeBlockKeepsContent(t *testing.T) {
+	testCases := []struct {
+		name    string
+		content string
+		fence   string
+	}{
+		{"plain text", "GET / HTTP/1.1", "```"},
+		{"empty", "", "```"},
+		{"backslashes", `curl -d '{"a":"line\nnext"}' 'C:\dir'`, "```"},
+		{"backticks", "echo `id`", "```"},
+		{"code block", "before\n```\n# heading\n```\nafter", "````"},
+		{"longer run", "```\n`````\n````", "``````"},
+		{"run at the end", "text ```", "````"},
+		{"longest run that is kept", strings.Repeat("`", 254) + "\n# heading", strings.Repeat("`", 255)},
+	}
+
+	for _, tc := range testCases {
+		t.Run(tc.name, func(t *testing.T) {
+			block := MarkdownFormatter{}.CreateCodeBlock("Response", tc.content, "http")
+			require.Equal(t, "\n**Response**\n"+tc.fence+"http\n"+tc.content+"\n"+tc.fence+"\n", block)
+		})
+	}
+}
+
+// A fence of more than 255 backticks is closed by a line of 255 in cmark-gfm, so
+// no run in the content may be that long.
+func TestCreateCodeBlockSplitsLongBacktickRuns(t *testing.T) {
+	run := func(length int) string { return strings.Repeat("`", length) }
 	testCases := []struct {
 		name     string
-		input    string
+		content  string
 		expected string
 	}{
+		{"one too many", run(255) + "\n# heading", run(254) + " `\n# heading"},
+		{"two full runs", run(508) + "\n# heading", run(254) + " " + run(254) + "\n# heading"},
+		{"three runs", run(509), run(254) + " " + run(254) + " `"},
 		{
-			name:     "no special characters",
-			input:    "normal text without special chars",
-			expected: "normal text without special chars",
-		},
-		{
-			name:     "with backticks",
-			input:    "text with `backticks` inside",
-			expected: "text with \\`backticks\\` inside",
-		},
-		{
-			name:     "with backslashes",
-			input:    "text with \\ backslash",
-			expected: "text with \\\\ backslash",
-		},
-		{
-			name:     "with both backticks and backslashes",
-			input:    "text with `backticks` and \\ backslash",
-			expected: "text with \\`backticks\\` and \\\\ backslash",
-		},
-		{
-			name:     "with code block",
-			input:    "```code block```",
-			expected: "\\`\\`\\`code block\\`\\`\\`",
-		},
-		{
-			name:     "with escaped backtick",
-			input:    "escaped \\` backtick",
-			expected: "escaped \\\\\\` backtick",
-		},
-		{
-			name:     "with multiple consecutive backticks",
-			input:    "``double backticks``",
-			expected: "\\`\\`double backticks\\`\\`",
+			"only the run that is too long",
+			"a  b\n" + run(254) + "\n" + run(255) + "\n" + run(3) + " c",
+			"a  b\n" + run(254) + "\n" + run(254) + " `\n" + run(3) + " c",
 		},
 	}
 
 	for _, tc := range testCases {
 		t.Run(tc.name, func(t *testing.T) {
-			result := escapeCodeBlockMarkdown(tc.input)
-			require.Equal(t, tc.expected, result, "Failed to properly escape markdown for code blocks")
+			block := MarkdownFormatter{}.CreateCodeBlock("Response", tc.content, "http")
+			require.Equal(t, "\n**Response**\n"+run(255)+"http\n"+tc.expected+"\n"+run(255)+"\n", block)
 		})
 	}
 }
```

**File**: `pkg/reporting/format/format_utils_test.go` (modified, +5/-2)
```diff
@@ -70,6 +70,9 @@ func TestCreateReportDescription_MarkdownInjection(t *testing.T) {
 	result := CreateReportDescription(event, &util.MarkdownFormatter{}, false)
 	fmt.Println(result)
 
-	require.NotContains(t, result, "```\r\n\r\nReferences:\r\n- https://rce.ee/pwned")
-	require.NotContains(t, result, "```sh\r\nbash -i >& /dev/tcp")
+	// The response is kept as it is, in a block that the backticks in it cannot
+	// close: only a line of at least as many backticks as the fence would.
+	const fence = "````"
+	require.Contains(t, result, "**Response**\n"+fence+"http\n"+event.Response+"\n"+fence+"\n")
+	require.NotContains(t, event.Response, fence)
 }
```

---

### Incident Patch 2: `e14e6e2a` (2026-12-27)
**Commit Message**: fix(http): keep a User-Agent the template sets out of the shared-response key (#8911)

**File**: `pkg/protocols/http/build_request.go` (modified, +9/-2)
```diff
@@ -19,6 +19,7 @@ import (
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/render"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/utils/vardump"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/http/httpclientpool"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/http/race"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/http/raw"
 	protocolutils "github.com/projectdiscovery/nuclei/v3/pkg/protocols/utils"
@@ -827,8 +828,14 @@ func (r *requestGenerator) fillRequest(req *retryablehttp.Request, values map[st
 	}
 
 	if !r.request.Unsafe {
-		userAgent := useragent.PickRandom()
-		httputil.SetHeader(req, "User-Agent", userAgent.Raw)
+		if _, set := req.Header["User-Agent"]; !set {
+			userAgent := useragent.PickRandom()
+			httputil.SetHeader(req, "User-Agent", userAgent.Raw)
+			// nuclei picked this one, so it is not part of what the template
+			// asks for: another template sending the same request with a
+			// different pick is the same request on the wire.
+			req.WithContext(httpclientpool.WithPickedUserAgent(req.Context(), userAgent.Raw))
+		}
 	}
 
 	// Only set these headers on non-raw requests
```

**File**: `pkg/protocols/http/build_request_test.go` (modified, +46/-0)
```diff
@@ -9,6 +9,7 @@ import (
 	"testing"
 	"time"
 
+	"github.com/projectdiscovery/retryablehttp-go"
 	"github.com/stretchr/testify/require"
 
 	"github.com/projectdiscovery/nuclei/v3/internal/tests/testutils"
@@ -21,6 +22,7 @@ import (
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/generators"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/interactsh"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/variables"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/http/httpclientpool"
 	"github.com/projectdiscovery/nuclei/v3/pkg/utils"
 	"github.com/projectdiscovery/nuclei/v3/pkg/utils/httpbody"
 	yaml "github.com/projectdiscovery/nuclei/v3/pkg/utils/yaml"
@@ -850,3 +852,47 @@ func TestMakeRequestHostHeaderCaseVariantsAreDeterministic(t *testing.T) {
 		}), "a single case variant is used as-is")
 	}
 }
+
+// fillRequest picks a User-Agent for a template that sets none, and marks the
+// request with the value it picked, which is what keeps the pick out of the
+// shared request key. A template that sets its own keeps it, and no pick is
+// marked.
+func TestFillRequestMarksTheUserAgentItPicked(t *testing.T) {
+	options := testutils.DefaultOptions
+	testutils.Init(options)
+
+	makeRequest := func(t *testing.T, templateID string, headers map[string]string) *retryablehttp.Request {
+		t.Helper()
+		request := &Request{
+			ID:      templateID,
+			Name:    templateID,
+			Path:    []string{"{{BaseURL}}/"},
+			Method:  HTTPMethodTypeHolder{MethodType: HTTPGet},
+			Headers: headers,
+		}
+		executerOpts := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{
+			ID:   templateID,
+			Info: model.Info{SeverityHolder: severity.Holder{Severity: severity.Low}, Name: templateID},
+		})
+		require.NoError(t, request.Compile(executerOpts))
+
+		generator := request.newGenerator(false)
+		inputData, payloads, _ := generator.nextValue()
+		generated, err := generator.Make(context.Background(), contextargs.NewWithInput(context.Background(), "https://example.com"), inputData, payloads, map[string]interface{}{})
+		require.NoError(t, err)
+		return generated.request
+	}
+
+	t.Run("picked", func(t *testing.T) {
+		req := makeRequest(t, "testing-http-picked-user-agent", nil)
+		sent := req.Header.Get("User-Agent")
+		require.NotEmpty(t, sent, "a template that sets no User-Agent gets one from nuclei")
+		require.Equal(t, sent, httpclientpool.PickedUserAgent(req.Context()), "the pick is marked on the request")
+	})
+
+	t.Run("set by the template", func(t *testing.T) {
+		req := makeRequest(t, "testing-http-own-user-agent", map[string]string{"User-Agent": "myprop/1.0"})
+		require.Equal(t, "myprop/1.0", req.Header.Get("User-Agent"))
+		require.Empty(t, httpclientpool.PickedUserAgent(req.Context()), "a User-Agent the template set is not a pick")
+	})
+}
```

**File**: `pkg/protocols/http/httpclientpool/shared_responses.go` (modified, +22/-13)
```diff
@@ -18,7 +18,6 @@ import (
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
 	"github.com/projectdiscovery/nuclei/v3/pkg/types"
-	"github.com/projectdiscovery/useragent"
 )
 
 // Templates send many requests another template already sent to the same
@@ -262,17 +261,26 @@ func (s *storedResponse) copyFor(req *http.Request) *http.Response {
 	return &resp
 }
 
-// randomUserAgents are the values nuclei picks a User-Agent from for every
-// request a template does not set one for. Two templates sending the same
-// request almost never pick the same one, and either could have picked the
-// other's, so a picked User-Agent is left out of the key.
-var randomUserAgents = sync.OnceValue(func() map[string]struct{} {
-	values := make(map[string]struct{}, len(useragent.UserAgents))
-	for _, userAgent := range useragent.UserAgents {
-		values[userAgent.Raw] = struct{}{}
-	}
-	return values
-})
+// pickedUserAgentKey carries the User-Agent nuclei picked for a request.
+type pickedUserAgentKey struct{}
+
+// WithPickedUserAgent marks the request of a template that does not set a
+// User-Agent, so the one nuclei picked for it is left out of the key: two
+// templates sending the same request almost never pick the same value, and
+// either could have picked the other's. Only that exact value is left out, so
+// a User-Agent the template sets, or a custom header or a payload that
+// replaces the pick, is part of the request as usual.
+func WithPickedUserAgent(ctx context.Context, value string) context.Context {
+	return context.WithValue(ctx, pickedUserAgentKey{}, value)
+}
+
+// PickedUserAgent returns the User-Agent nuclei picked for this request, or ""
+// when the template set its own. Only a picked value is left out of the shared
+// request key.
+func PickedUserAgent(ctx context.Context) string {
+	picked, _ := ctx.Value(pickedUserAgentKey{}).(string)
+	return picked
+}
 
 // dialIPOverride returns the canonical dial IP override for req, matching
 // fastdialer.pinnedIP precedence (fastdialer.IP over per-host ResolveOverride).
@@ -313,9 +321,10 @@ func sharedRequestKey(req *http.Request) string {
 		key.WriteByte(':')
 		key.WriteString(sni)
 	}
+	pickedUserAgent := PickedUserAgent(req.Context())
 	for _, name := range slices.Sorted(maps.Keys(req.Header)) {
 		values := req.Header[name]
-		if _, picked := randomUserAgents()[req.Header.Get("User-Agent")]; name == "User-Agent" && len(values) == 1 && picked {
+		if name == "User-Agent" && pickedUserAgent != "" && len(values) == 1 && values[0] == pickedUserAgent {
 			continue
 		}
 		for _, value := range values {
```

**File**: `pkg/protocols/http/httpclientpool/shared_responses_test.go` (modified, +67/-3)
```diff
@@ -48,6 +48,22 @@ func sharedGet(t *testing.T, transport http.RoundTripper, method, url, templateI
 	return string(body)
 }
 
+// sharedGetPickedUserAgent sends a GET whose User-Agent nuclei picked, the way
+// build_request marks it, so the key leaves that value out.
+func sharedGetPickedUserAgent(t *testing.T, transport http.RoundTripper, url, templateID, picked, sent string) string {
+	t.Helper()
+	ctx := WithPickedUserAgent(WithSharedResponse(context.Background(), templateID), picked)
+	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
+	require.NoError(t, err)
+	req.Header["User-Agent"] = []string{sent}
+	resp, err := transport.RoundTrip(req)
+	require.NoError(t, err)
+	defer func() { _ = resp.Body.Close() }()
+	body, err := io.ReadAll(resp.Body)
+	require.NoError(t, err)
+	return string(body)
+}
+
 func TestSharedResponsesSendEachRequestOncePerScan(t *testing.T) {
 	var hits atomic.Int32
 	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
@@ -78,9 +94,8 @@ func TestSharedResponsesSendEachRequestOncePerScan(t *testing.T) {
 	sharedGet(t, transport, http.MethodGet, server.URL+"/a", "three", http.Header{"Cookie": {"session=1"}})
 	require.EqualValues(t, 4, hits.Load(), "other cookies make another request")
 
-	picked := func(i int) http.Header { return http.Header{"User-Agent": {useragent.UserAgents[i].Raw}} }
-	sharedGet(t, transport, http.MethodGet, server.URL+"/b", "one", picked(0))
-	sharedGet(t, transport, http.MethodGet, server.URL+"/b", "two", picked(1))
+	sharedGetPickedUserAgent(t, transport, server.URL+"/b", "one", useragent.UserAgents[0].Raw, useragent.UserAgents[0].Raw)
+	sharedGetPickedUserAgent(t, transport, server.URL+"/b", "two", useragent.UserAgents[1].Raw, useragent.UserAgents[1].Raw)
 	require.EqualValues(t, 5, hits.Load(), "a User-Agent nuclei picked at random is not part of the request")
 	sharedGet(t, transport, http.MethodGet, server.URL+"/b", "three", http.Header{"User-Agent": {"custom-scanner"}})
 	require.EqualValues(t, 6, hits.Load(), "one a template sets is")
@@ -429,3 +444,52 @@ func TestSharedResponsesIsolateDialIPAndSNI(t *testing.T) {
 	require.Equal(t, bSNIA, do(context.WithValue(context.Background(), fastdialer.SniName, "vhost-a.test"), "https://sni.test/", "tpl-sni-6"))
 	require.EqualValues(t, 10, hits.Load())
 }
+
+// TestSharedResponsesKeepDistinctExplicitUserAgents pins a reuse decision that
+// costs a result: two templates that set different User-Agent values taken
+// from nuclei's own list send different bytes, so the second one must not be
+// handed the first one's response.
+func TestSharedResponsesKeepDistinctExplicitUserAgents(t *testing.T) {
+	require.GreaterOrEqual(t, len(useragent.UserAgents), 2)
+	var hits atomic.Int32
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		hits.Add(1)
+		_, _ = io.WriteString(w, "ua:"+r.UserAgent())
+	}))
+	defer server.Close()
+	transport := newSharingTransport(http.DefaultTransport)
+
+	first := sharedGet(t, transport, http.MethodGet, server.URL+"/a", "one", http.Header{"User-Agent": {useragent.UserAgents[0].Raw}})
+	second := sharedGet(t, transport, http.MethodGet, server.URL+"/a", "two", http.Header{"User-Agent": {useragent.UserAgents[1].Raw}})
+
+	require.Equal(t, "ua:"+useragent.UserAgents[0].Raw, first)
+	require.Equal(t, "ua:"+useragent.UserAgents[1].Raw, second)
+	require.Equal(t, int32(2), hits.Load(), "each distinct User-Agent has to reach the server")
+
+	third := sharedGet(t, transport, http.MethodGet, server.URL+"/a", "three", http.Header{"User-Agent": {useragent.UserAgents[1].Raw}})
+	require.Equal(t, second, third)
+	require.Equal(t, int32(2), hits.Load(), "the same explicit User-Agent still shares a response")
+}
+
+// TestSharedResponsesKeepAReplacedPickedUserAgent covers the marker being
+// stale: a custom header or a payload can replace the User-Agent nuclei
+// picked, and the value that goes on the wire is the template's, so two
+// different replacements must not share a response.
+func TestSharedResponsesKeepAReplacedPickedUserAgent(t *testing.T) {
+	var hits atomic.Int32
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		hits.Add(1)
+		_, _ = io.WriteString(w, "ua:"+r.UserAgent())
+	}))
+	defer server.Close()
+	transport := newSharingTransport(http.DefaultTransport)
+
+	picked := useragent.UserAgents[0].Raw
+	send := func(templateID, value string) string {
+		return sharedGetPickedUserAgent(t, transport, server.URL+"/a", templateID, picked, value)
+	}
+
+	require.Equal(t, "ua:"+picked+" myprop/one", send("one", picked+" myprop/one"))
+	require.Equal(t, "ua:"+picked+" myprop/two", send("two", picked+" myprop/two"))
+	require.Equal(t, int32(2), hits.Load(), "a replaced pick is the template's User-Agent")
+}
```

**File**: `pkg/protocols/http/request_fuzz.go` (modified, +9/-0)
```diff
@@ -25,6 +25,7 @@ import (
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/hosterrorscache"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/interactsh"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/utils/vardump"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/http/httpclientpool"
 	protocolutils "github.com/projectdiscovery/nuclei/v3/pkg/protocols/utils"
 	"github.com/projectdiscovery/nuclei/v3/pkg/types"
 	"github.com/projectdiscovery/retryablehttp-go"
@@ -98,6 +99,10 @@ func (request *Request) executeFuzzingRule(input *contextargs.Context, previous
 	}
 	userAgent := useragent.PickRandom()
 	baseRequest.Header.Set("User-Agent", userAgent.Raw)
+	// marked like build_request does: the key leaves the pick out only while
+	// it is still the value sent, so a template header or a fuzzed User-Agent
+	// that replaces it stays in the key
+	baseRequest.WithContext(httpclientpool.WithPickedUserAgent(baseRequest.Context(), userAgent.Raw))
 	request.addHeadersToRequest(baseRequest)
 
 	// execute with one value first to checks its applicability
@@ -146,6 +151,10 @@ func (request *Request) executeAllFuzzingRules(input *contextargs.Context, value
 				default:
 				}
 
+				// the fuzz components clone the request without its context
+				if picked := httpclientpool.PickedUserAgent(baseRequest.Context()); picked != "" && gr.Request != nil {
+					gr.Request.WithContext(httpclientpool.WithPickedUserAgent(gr.Request.Context(), picked))
+				}
 				// TODO: replace this after scanContext Refactor
 				keepGoing, err := request.executeGeneratedFuzzingRequest(gr, input, callback)
 				if err != nil {
```

**File**: `pkg/protocols/http/request_fuzz_test.go` (modified, +40/-0)
```diff
@@ -76,3 +76,43 @@ func TestFuzzingRequestWithRawAndPayloadsCountsNothingUpFront(t *testing.T) {
 	require.NoError(t, request.Compile(executorOptions))
 	require.Zero(t, request.Requests())
 }
+
+// A URL input carries no User-Agent, so the fuzzing path picks one per
+// template. Two templates that send the same mutated request share one
+// response, the way templates that set no User-Agent do outside fuzzing.
+func TestFuzzingRequestsFromAURLShareAResponseAcrossTemplates(t *testing.T) {
+	var received atomic.Int64
+	server := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
+		received.Add(1)
+	}))
+	defer server.Close()
+
+	options := testutils.DefaultOptions.Copy()
+	options.SetExecutionID(t.Name())
+	options.DAST = true
+	// other tests in the package leave a custom User-Agent in the defaults
+	options.CustomHeaders = nil
+	testutils.Init(options)
+	t.Cleanup(func() { testutils.Cleanup(options) })
+
+	send := func(templateID string, headers map[string]string) {
+		executorOptions := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{ID: templateID})
+		t.Cleanup(executorOptions.RateLimiter.Stop)
+		request := &Request{Headers: headers, Fuzzing: []*fuzz.Rule{
+			{Part: "query", Type: "postfix", Mode: "single", Fuzz: fuzz.SliceOrMapSlice{Value: []string{"x1"}}},
+		}}
+		require.NoError(t, request.Compile(executorOptions))
+		require.True(t, request.sharesResponse)
+
+		input := contextargs.NewWithInput(context.Background(), server.URL+"/?a=1")
+		require.NoError(t, request.executeFuzzingRule(input, nil, func(*output.InternalWrappedEvent) {}))
+	}
+
+	send("fuzz-one", nil)
+	send("fuzz-two", nil)
+	require.EqualValues(t, 1, received.Load(), "the User-Agent nuclei picked is not part of the request")
+
+	send("fuzz-three", map[string]string{"User-Agent": "myprop/one"})
+	send("fuzz-four", map[string]string{"User-Agent": "myprop/two"})
+	require.EqualValues(t, 3, received.Load(), "one a template sets replaces the pick and is")
+}
```

**File**: `pkg/protocols/http/retry_after_wiring_test.go` (modified, +4/-1)
```diff
@@ -270,8 +270,11 @@ func TestMakeReservedBuildsRequestWithInputContext(t *testing.T) {
 	require.NotNil(t, generated.request)
 	require.Nil(t, generated.request.Context().Value(contextKey("stage")),
 		"the built request keeps the input context, not the one its waits ran on")
-	require.Equal(t, context.Background(), generated.request.Context(),
+	// fillRequest marks the User-Agent it picked on the request's context, so
+	// compare what the context governs, not its identity
+	require.Nil(t, generated.request.Context().Done(),
 		"the request is built on the input's context")
+	require.NoError(t, generated.request.Context().Err())
 	// The wait context still governs the wait itself; see
 	// TestReserveBodyQueuesBuildsOnLearnedSize for the timeout that proves it.
 }
```

---

### Incident Patch 3: `558a6362` (2026-12-27)
**Commit Message**: fix(templates): give a cluster its own options and record its matches safely (#8839)

**File**: `pkg/protocols/common/helpers/responsehighlighter/response_highlighter_test.go` (modified, +1/-1)
```diff
@@ -291,7 +291,7 @@ func TestHighlightSearchesARepeatedMatchOnce(t *testing.T) {
 	case got := <-done:
 		require.Equal(t, addColor(body), got.plain)
 		require.Equal(t, dump, stripEscapeSequences(got.hexDump))
-	case <-time.After(5 * time.Second):
+	case <-time.After(60 * time.Second):
 		t.Fatal("Highlight is quadratic in the copies of a repeated match")
 	}
 }
```

**File**: `pkg/templates/cluster.go` (modified, +20/-6)
```diff
@@ -169,7 +169,10 @@ func ClusterTemplates(templatesList []*Template, options *protocols.ExecutorOpti
 	clusters := Cluster(templatesList)
 	for _, cluster := range clusters {
 		if len(cluster) > 1 {
-			executerOpts := options
+			// The options are the engine's, shared with every other cluster and
+			// with the templates that are not clustered. A cluster names itself
+			// on the request it runs, which carries its own options, so the
+			// shared ones are passed through untouched.
 			clusterID := fmt.Sprintf("cluster-%s", ClusterID(cluster))
 
 			// Collect all template IDs in this cluster
@@ -188,8 +191,7 @@ func ClusterTemplates(templatesList []*Template, options *protocols.ExecutorOpti
 			for _, req := range cluster[0].RequestsSSL {
 				req.Options().TemplateID = clusterID
 			}
-			executerOpts.TemplateID = clusterID
-			executer := NewClusterExecuter(cluster, executerOpts)
+			executer := NewClusterExecuter(cluster, options)
 			finalTemplatesList = append(finalTemplatesList, &Template{
 				ID:            clusterID,
 				RequestsDNS:   cluster[0].RequestsDNS,
@@ -390,7 +392,11 @@ func onCatchAllPage(event *output.InternalWrappedEvent, operator *clusteredOpera
 
 // Execute executes the protocol group and returns true or false if results were found.
 func (e *ClusterExecuter) Execute(ctx *scan.ScanContext) (bool, error) {
-	var results bool
+	// A request reports its responses on the goroutines that read them, and an
+	// out-of-band response is reported by the interactsh poller, so the
+	// callback can run on more than one goroutine and after the request
+	// returned. The match is recorded behind an atomic for that reason.
+	var results atomic.Bool
 
 	clusterOperators := e.operatorsFor(ctx.Input.MetaInput)
 	if len(clusterOperators) == 0 {
@@ -437,7 +443,7 @@ func (e *ClusterExecuter) Execute(ctx *scan.ScanContext) (bool, error) {
 					res.TemplateVerifier = operator.templateVerifier
 					res.TemplateEncoded = operator.templateEncoded
 				}
-				results = true
+				results.Store(true)
 
 				// A caller can install a callback on the context: a workflow
 				// step collects the extracts a later step may reference that
@@ -497,7 +503,7 @@ func (e *ClusterExecuter) Execute(ctx *scan.ScanContext) (bool, error) {
 	if errors.Is(err, hosterrorscache.ErrUnresponsiveHost) {
 		err = nil
 	}
-	return results, err
+	return results.Load(), err
 }
 
 // ExecuteWithResults executes the protocol requests and returns results instead of writing them.
@@ -519,6 +525,14 @@ func (e *ClusterExecuter) ExecuteWithResults(ctx *scan.ScanContext) ([]*output.R
 	// subtemplates through that callback, so logging to a private context would
 	// silently drop every subtemplate of a clustered step.
 	err := e.requests.ExecuteWithResults(inputItem, dynamicValues, nil, func(event *output.InternalWrappedEvent) {
+		if event == nil {
+			// A protocol can report nothing for a response it could not read;
+			// Execute ignores such an event too.
+			return
+		}
+		if event.InternalEvent == nil {
+			event.InternalEvent = make(map[string]interface{})
+		}
 		for _, operator := range clusterOperators {
 			clonedEvent := event.CloneShallow()
 
```

**File**: `pkg/templates/cluster_identity_test.go` (added, +205/-0)
```diff
@@ -0,0 +1,205 @@
+package templates
+
+import (
+	"context"
+	"sync"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/internal/tests/testutils"
+	"github.com/projectdiscovery/nuclei/v3/pkg/model"
+	"github.com/projectdiscovery/nuclei/v3/pkg/model/types/severity"
+	"github.com/projectdiscovery/nuclei/v3/pkg/operators"
+	"github.com/projectdiscovery/nuclei/v3/pkg/operators/extractors"
+	"github.com/projectdiscovery/nuclei/v3/pkg/operators/matchers"
+	"github.com/projectdiscovery/nuclei/v3/pkg/output"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
+	httpprotocol "github.com/projectdiscovery/nuclei/v3/pkg/protocols/http"
+	"github.com/projectdiscovery/nuclei/v3/pkg/scan"
+	templateTypes "github.com/projectdiscovery/nuclei/v3/pkg/templates/types"
+)
+
+// A cluster names itself on the request it runs, not on the engine's options.
+// Those options are shared with the other clusters and with the templates that
+// are not clustered, so an id written there would leave the id of the last
+// cluster clustered for all of them, and the caller's options would come back
+// renamed.
+//
+//nolint:paralleltest // testutils.Init state is shared
+func TestClusterTemplatesKeepsEachClusterOwnID(t *testing.T) {
+	options := testutils.DefaultOptions.Copy()
+	testutils.Init(options)
+
+	engineOptions := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{
+		ID:   "engine-template",
+		Info: model.Info{SeverityHolder: severity.Holder{Severity: severity.Low}, Name: "engine"},
+	})
+	t.Cleanup(engineOptions.RateLimiter.Stop)
+
+	// every template of a scan is compiled with its own options, as the loader
+	// hands each parsed template its own copy
+	member := func(id, path string) *Template {
+		options := engineOptions.Copy()
+		request := &httpprotocol.Request{Path: []string{path}}
+		request.Method = httpprotocol.HTTPMethodTypeHolder{MethodType: httpprotocol.HTTPGet}
+		require.NoError(t, request.Compile(options))
+
+		template := &Template{ID: id, Path: id + ".yaml", RequestsHTTP: []*httpprotocol.Request{request}}
+		template.Options = options
+		return template
+	}
+
+	// two clusters: one per path
+	members := []*Template{
+		member("first-a", "{{BaseURL}}/first"),
+		member("first-b", "{{BaseURL}}/first"),
+		member("second-a", "{{BaseURL}}/second"),
+		member("second-b", "{{BaseURL}}/second"),
+	}
+
+	final, clustered, _ := ClusterTemplates(members, engineOptions)
+	require.Equal(t, 4, clustered, "every member is clustered")
+	require.Len(t, final, 2, "one template per cluster")
+
+	ids := make(map[string]struct{}, len(final))
+	for _, template := range final {
+		cluster, ok := template.Executer.(*ClusterExecuter)
+		require.True(t, ok, "the template of a cluster runs the cluster executer")
+		request, ok := cluster.requests.(*httpprotocol.Request)
+		require.True(t, ok, "a cluster of http templates runs an http request")
+		require.Equal(t, template.ID, request.Options().TemplateID,
+			"a cluster names itself on the request it runs")
+		ids[request.Options().TemplateID] = struct{}{}
+	}
+	require.Len(t, ids, 2, "each cluster carries its own id")
+
+	require.Equal(t, "engine-template", engineOptions.TemplateID,
+		"clustering leaves the caller's options as they were")
+}
+
+// scriptedRequest is a request whose execution is written by the test: it
+// reports the events it is given, on the goroutines it chooses, and matches
+// whatever it is asked about.
+type scriptedRequest struct {
+	events []*output.InternalWrappedEvent
+	// concurrent reports every event from its own goroutine at once.
+	concurrent bool
+}
+
+func (r *scriptedRequest) Compile(*protocols.ExecutorOptions) error { return nil }
+func (r *scriptedRequest) Requests() int                            { return len(r.events) }
+func (r *scriptedRequest) GetID() string                            { return "" }
+func (r *scriptedRequest) Type() templateTypes.ProtocolType         { return templateTypes.HTTPProtocol }
+func (r *scriptedRequest) GetCompiledOperators() []*operators.Operators {
+	return nil
+}
+func (r *scriptedRequest) Match(map[string]interface{}, *matchers.Matcher) (bool, []string) {
+	return true, nil
+}
+func (r *scriptedRequest) Extract(map[string]interface{}, *extractors.Extractor) map[string]struct{} {
+	return nil
+}
+func (r *scriptedRequest) MakeResultEventItem(*output.InternalWrappedEvent) *output.ResultEvent {
+	return nil
+}
+func (r *scriptedRequest) MakeResultEvent(*output.InternalWrappedEvent) []*output.ResultEvent {
+	return nil
+}
+func (r *scriptedRequest) ExecuteWithResults(_ *contextargs.Context, _, _ output.InternalEvent, callback protocols.OutputEventCallback) error {
+	if !r.concurrent {
+		for _, event := range r.events {
+			callback(event)
+		}
+		return nil
+	}
+
+	var wg sync.WaitGroup
+	for _, event := range r.events {
+		wg.Go(func() { callback(event) })
+	}
+	wg.Wait()
+	
```

#### Recent Merged Pull Requests:
- **PR #9200** (closed): fix(yaml): read include directives as directives and report a typed key collision (@hakarrr)
- **PR #9189** (2026-12-26): core: pass a work pool to executeTemplateWithTargets in the origin-scoped tests (@hakarrr)
- **PR #9152** (2026-12-26): fix(protocolstate): deny a target when the execution has no dialers to judge it by (@hakarrr)
- **PR #9150** (2026-12-26): fix(raw input): read the request line and the body the way the capture wrote them (@hakarrr)
- **PR #9148** (2026-12-26): fix(headless): release the profile dir and chrome process when startup fails (@hakarrr)
- **PR #9146** (2026-12-26): utils: read a target's scheme in any case (@hakarrr)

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

## X. markdown): keep the content of code blocks as it is

**RULE**:
When implementing operations in `pkg/reporting/exporters/markdown/util/markdown_formatter.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `afb4414d`: markdown): keep the content of code blocks as it is. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/reporting/exporters/markdown/util/markdown_formatter.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	content, fence := fenceContent(content)
	return fmt.Sprintf("\n%s\n%s%s\n%s\n%s\n", markdownFormatter.MakeBold(title), fence, language, content, fence)
// maxBacktickRun is the longest run of backticks that a code block keeps.
// cmark-gfm stores the length of a fence in one byte, so a fence of more than
// 255 backticks is closed by a line of 255.
const maxBacktickRun = 254

// fenceContent returns the content of a code block and a fence that the content
// cannot close: one backtick longer than the longest run of backticks in it, and
// at least three.
// Backslash escapes do not work inside a code block, they would be shown as part
// of the content, so the content is kept as it is. Only a run of backticks that
// is too long for any fence is split with spaces.
func fenceContent(content string) (string, string) {
	longest := longestBacktickRun(content)
	if longest > maxBacktickRun {
		content = splitBacktickRuns(content)
		longest = maxBacktickRun
	return content, strings.Repeat("`", max(3, longest+1))
}

// splitBacktickRuns puts a space after every maxBacktickRun backticks of a run
// that goes on. Shorter runs and the rest of the text stay as they are.
func splitBacktickRuns
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	escapedContent := escapeCodeBlockMarkdown(content)
	return fmt.Sprintf("\n%s\n```%s\n%s\n```\n", markdownFormatter.MakeBold(title), language, escapedContent)
// escapeCodeBlockMarkdown only escapes the bare minimum characters needed
// for code blocks and other sections where readability is important
// For content inside code blocks, we only need to escape backticks
// and backslashes to prevent breaking out
func escapeCodeBlockMarkdown(text string) string {
	minimalChars := []string{
		"\\", "`",
	result := text
	for _, char := range minimalChars {
		result = strings.ReplaceAll(result, char, "\\"+char)
	return result
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `afb4414d` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
