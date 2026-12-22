# Domain G — Architecture Intelligence: Architecture Intelligence: projectdiscovery-nuclei-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T21:12:34.201Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T21:12:34.201Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery-nuclei-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source**: github ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Source Version**: `109286dc`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T21:12:20.234Z  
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
> **Harvest Timestamp**: 2026-12-22T21:12:20.227Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `projectdiscovery/nuclei`
- **Description**: Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 33966 stars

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
func getSelectedCount(templates []*templates.Template, selection protocols.TemplateSelection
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
	// A self-contained template is a template execution like any other, so the
	// template pools bound it too: -c and -headc limit the templates running in
	// parallel, and without a slot every self-contained template of the scan
	// would start at once.
	wp := e.GetWorkPool()
	for _, v := range alltemplates {
		select {
		case <-ctx.Done():
			return
		default:
		}
		wp.RefreshWithConfigContext(ctx, e.GetWorkPoolConfig())
		pool := wp.Default
		if v.Type() == types.HeadlessProtocol {
			pool = wp.Headless
		}
		if err := pool.AddWithContext(ctx); err != nil {
			return
		}
		usesSharedTemplateBudget := v.Type() != types.HeadlessProtocol
		if usesSharedTemplateBudget {
			if err := e.options.AcquireTemplateThread(ctx); err != nil {
				pool.Done()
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
		}(v, usesSharedTemplateBudget, pool)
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

// resumeInfoLocked is resumeInfo for a caller that holds cfg's lock.
func resumeInfoLocked(cfg *generalTypes.ResumeCfg, key string) (*generalTypes.ResumeInfo, *generalTypes.ResumeInfo) {
	current, exists := cfg.Current[key]
	if !exists {
		current = new(generalTypes.ResumeInfo)
		cfg.Current[key] = current
	}

	current.InitInFlight()

	resumeFrom, exists := cfg.ResumeFr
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
	// pending tracks every started step until it returns. swg only limits
	// concurrency and its slots can be released early, so completion is
	// tracked here instead.
	var pending sync.WaitGroup

	for _, template := range w.Workflows {
		if template == nil {
			continue
		}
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
	if template == nil {
		return nil
	}
	var firstMatched bool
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

				if event.OperatorsResult.Extracts != nil {
					setWorkflowExtracts(ctx.Input, event.OperatorsResult.Extracts)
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
			if subtemplate == nil {
				continue
			}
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

### Incident Patch 1: `109286dc` (2026-12-22)
**Commit Message**: fix(generators): read the environment once under a guard (#9095)

**File**: `pkg/protocols/common/generators/env.go` (modified, +13/-4)
```diff
@@ -2,11 +2,15 @@ package generators
 
 import (
 	"os"
+	"sync"
 
 	stringsutil "github.com/projectdiscovery/utils/strings"
 )
 
-var envVars map[string]interface{}
+var (
+	envVars     map[string]interface{}
+	envVarsOnce sync.Once
+)
 
 func parseEnvVars() map[string]interface{} {
 	sliceEnvVars := os.Environ()
@@ -19,11 +23,16 @@ func parseEnvVars() map[string]interface{} {
 	return parsedEnvVars
 }
 
-// EnvVars returns a map with all environment variables into a map
+// EnvVars returns a map with all environment variables into a map.
+//
+// The environment is read once, on first use. The read is guarded because the
+// payload that carries it is built per request, and two requests - or two
+// engines - reach it at the same time; the callers only read the map it
+// returns.
 func EnvVars() map[string]interface{} {
-	if envVars == nil {
+	envVarsOnce.Do(func() {
 		envVars = parseEnvVars()
-	}
+	})
 
 	return envVars
 }
```

**File**: `pkg/protocols/common/generators/env_race_test.go` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+package generators
+
+import (
+	"sync"
+	"testing"
+
+	"github.com/projectdiscovery/nuclei/v3/pkg/types"
+	"github.com/stretchr/testify/require"
+)
+
+// The protocol layer builds this payload per request, so two requests in one
+// scan reach it at the same time, and with -environment-variables the first of
+// them fills the package's environment map. Reading and writing that map from
+// several goroutines at once is a data race, which this test runs under -race.
+func TestBuildPayloadFromOptionsReadsTheEnvironmentConcurrently(t *testing.T) {
+	// Start from an unread environment, so the first call in this test is the
+	// one that fills it. The reset makes the test repeatable under -count.
+	envVars = nil
+	envVarsOnce = sync.Once{}
+	t.Cleanup(func() {
+		envVars = nil
+		envVarsOnce = sync.Once{}
+	})
+	t.Setenv("NUCLEI_ENV_RACE_TEST", "value")
+
+	const requests = 8
+	// One engine's options per request: the payload cache is keyed by the
+	// options pointer, so distinct engines compute it independently, which is
+	// the case the cache's comment says it supports.
+	options := make([]*types.Options, requests)
+	for i := range options {
+		options[i] = &types.Options{EnvironmentVariables: true}
+		t.Cleanup(func() { ClearOptionsPayloadMap(options[i]) })
+	}
+
+	var wg sync.WaitGroup
+	start := make(chan struct{})
+	results := make([]map[string]interface{}, requests)
+	for i := 0; i < requests; i++ {
+		wg.Add(1)
+		go func(i int) {
+			defer wg.Done()
+			<-start
+			results[i] = BuildPayloadFromOptions(options[i])
+		}(i)
+	}
+	close(start)
+	wg.Wait()
+
+	for _, payload := range results {
+		require.Equal(t, "value", payload["NUCLEI_ENV_RACE_TEST"], "every request sees the environment")
+	}
+}
```

**File**: `pkg/protocols/common/generators/env_test.go` (modified, +9/-2)
```diff
@@ -2,6 +2,7 @@ package generators
 
 import (
 	"os"
+	"sync"
 	"testing"
 )
 
@@ -24,8 +25,14 @@ func TestParseEnvVars(t *testing.T) {
 }
 
 func TestEnvVarsMemoization(t *testing.T) {
-	// reset memoized map
-	envVars = nil
+	// reset the memoized map and the guard that fills it: a run that repeats
+	// this test would otherwise find the guard spent and read a nil map.
+	resetEnvVars := func() {
+		envVars = nil
+		envVarsOnce = sync.Once{}
+	}
+	resetEnvVars()
+	t.Cleanup(resetEnvVars)
 	_ = os.Setenv("NUCLEI_TEST_MEMO", "A")
 	t.Cleanup(func() { _ = os.Unsetenv("NUCLEI_TEST_MEMO") })
 	v1 := EnvVars()["NUCLEI_TEST_MEMO"]
```

---

### Incident Patch 2: `35d3473d` (2026-12-22)
**Commit Message**: fix(js): reject a byte input element that is not a byte (#9100)

**File**: `pkg/js/generated/ts/bytes.ts` (modified, +1/-1)
```diff
@@ -28,7 +28,7 @@ export class Buffer {
     * buffer.Write([1, 2, 3]);
     * ```
     */
-    public Write(data: Uint8Array): Buffer {
+    public Write(data: any): Buffer {
         return this;
     }
     
```

**File**: `pkg/js/generated/ts/compress.ts` (modified, +1/-1)
```diff
@@ -48,7 +48,7 @@ export class Decoder {
     * const out = d.Write(chunk);
     * ```
     */
-    public Write(chunk: Uint8Array): Uint8Array | null {
+    public Write(chunk: any): Uint8Array | null {
         return null;
     }
     
```

**File**: `pkg/js/generated/ts/hash.ts` (modified, +1/-1)
```diff
@@ -39,7 +39,7 @@ export class Hash {
     * h.Write([104, 105]);
     * ```
     */
-    public Write(data: Uint8Array): void {
+    public Write(data: any): void {
         return;
     }
     
```

**File**: `pkg/js/generated/ts/ipmi.ts` (modified, +1/-1)
```diff
@@ -159,7 +159,7 @@ export class Client {
     * client.Close();
     * ```
     */
-    public Command(netFn: number, cmd: number, data: Uint8Array): CommandResponse | null {
+    public Command(netFn: number, cmd: number, data: any): CommandResponse | null {
         return null;
     }
     
```

**File**: `pkg/js/generated/ts/kerberos.ts` (modified, +1/-1)
```diff
@@ -12,7 +12,7 @@ export function ASRepToHashcat(asrep: any): string | null {
 /**
  * CheckKrbError checks if the response bytes from the KDC are a KRBError.
  */
-export function CheckKrbError(b: Uint8Array): Uint8Array | null {
+export function CheckKrbError(b: any): Uint8Array | null {
     return null;
 }
 
```

**File**: `pkg/js/generated/ts/smtp.ts` (modified, +1/-1)
```diff
@@ -138,7 +138,7 @@ export class SMTPMessage {
     * message.Body('hello');
     * ```
     */
-    public Body(msg: Uint8Array): SMTPMessage {
+    public Body(msg: any): SMTPMessage {
         return this;
     }
     
```

**File**: `pkg/js/generated/ts/structs.ts` (modified, +1/-1)
```diff
@@ -43,7 +43,7 @@ export function StructsCalcSize(format: string): number | null {
  * const result = structs.Unpack('H', [0]);
  * ```
  */
-export function Unpack(format: string, msg: Uint8Array): any | null {
+export function Unpack(format: string, msg: any): any | null {
     return null;
 }
 
```

**File**: `pkg/js/libs/bytes/buffer.go` (modified, +28/-94)
```diff
@@ -2,12 +2,11 @@ package bytes
 
 import (
 	"encoding/hex"
-	"fmt"
-	"math"
 
 	"github.com/projectdiscovery/goja"
 	"github.com/projectdiscovery/nuclei/v3/pkg/js/libs/structs"
 	"github.com/projectdiscovery/nuclei/v3/pkg/js/utils"
+	"github.com/projectdiscovery/nuclei/v3/pkg/js/utils/byteconv"
 )
 
 type (
@@ -33,108 +32,37 @@ func NewBuffer(call goja.ConstructorCall, runtime *goja.Runtime) *goja.Object {
 	if len(call.Arguments) == 0 || goja.IsUndefined(call.Argument(0)) || goja.IsNull(call.Argument(0)) {
 		return utils.LinkConstructor(call, runtime, &Buffer{})
 	}
-	buf, err := toBytes(call.Argument(0).Export())
+	exported := call.Argument(0).Export()
+	// The constructor takes bytes, not text: a string is rejected here rather
+	// than converted, which is the contract its callers already rely on.
+	if _, isText := exported.(string); isText {
+		utils.NewNucleiJS(runtime).Throw("invalid argument type: expected an array of bytes, Uint8Array or ArrayBuffer, got string")
+	}
+	buf, err := byteconv.ToBytes(call.Argument(0))
 	if err != nil {
 		utils.NewNucleiJS(runtime).Throw("%s", err.Error())
 	}
 	return utils.LinkConstructor(call, runtime, &Buffer{buf: buf})
 }
 
-func toBytes(v any) ([]byte, error) {
-	switch data := v.(type) {
-	case []byte:
-		out := make([]byte, len(data))
-		copy(out, data)
-		return out, nil
-	case goja.ArrayBuffer:
-		src := data.Bytes()
-		out := make([]byte, len(src))
-		copy(out, src)
-		return out, nil
-	case []interface{}:
-		out := make([]byte, len(data))
-		for i, elem := range data {
-			b, ok := toByte(elem)
-			if !ok {
-				return nil, fmt.Errorf("invalid byte value at index %d (%T)", i, elem)
-			}
-			out[i] = b
-		}
-		return out, nil
-	default:
-		return nil, fmt.Errorf("invalid argument type: expected an array of bytes, Uint8Array or ArrayBuffer, got %T", v)
-	}
-}
-
-func toByte(v any) (byte, bool) {
-	switch n := v.(type) {
-	case int64:
-		if n < 0 || n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case int:
-		if n < 0 || n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case int8:
-		if n < 0 {
-			return 0, false
-		}
-		return byte(n), true
-	case int16:
-		if n < 0 || n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case int32:
-		if n < 0 || n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case uint:
-		if n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case uint8:
-		return byte(n), true
-	case uint16:
-		if n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case uint32:
-		if n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case uint64:
-		if n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	case float64:
-		if math.IsNaN(n) || math.IsInf(n, 0) || n != math.Trunc(n) || n < 0 || n > 255 {
-			return 0, false
-		}
-		return byte(n), true
-	default:
-		return 0, false
-	}
-}
-
 // Write appends the given data to the buffer.
+//
+// It accepts what the constructor accepts - a byte array, Uint8Array,
+// ArrayBuffer or string - and validates it the same way, so a value that is not
+// a byte is an error here too instead of being wrapped to one silently.
 // @example
 // ```javascript
 // const bytes = require('nuclei/bytes');
 // const buffer = new bytes.Buffer();
 // buffer.Write([1, 2, 3]);
 // ```
-func (b *Buffer) Write(data []byte) *Buffer {
-	b.buf = append(b.buf, data...)
-	return b
+func (b *Buffer) Write(data goja.Value) (*Buffer, error) {
+	buf, err := byteconv.ToBytes(data)
+	if err != nil {
+		return b, err
+	}
+	b.buf = append(b.buf, buf...)
+	return b, nil
 }
 
 // WriteString appends the given string data to the buffer.
@@ -149,7 +77,8 @@ func (b *Buffer) WriteString(data string) *Buffer {
 	return b
 }
 
-// Bytes returns the byte representation of the buffer.
+// Bytes returns a copy of the buffer's bytes, so a caller that changes them
+// cannot rewrite the buffer behind it.
 // @example
 // ```javascript
 // const bytes = require('nuclei/bytes');
@@ -158,7 +87,12 @@ func (b *Buffer) WriteString(data string) *Buffer {
 // log(buffer.Bytes());
 // ```
 func (b *Buffer) Bytes() []byte {
-	return b.buf
+	if b.buf == nil {
+		return nil
+	}
+	out := make([]byte, len(b.buf))
+	copy(out, b.buf)
+	return out
 }
 
 // String returns the string representation of the buffer.
@@ -222,6 +156,6 @@ func (b *Buffer) Pack(formatStr string, msg any) error {
 	if err != nil {
 		return err
 	}
-	b.Write(bin)
+	b.buf = append(b.buf, bin...)
 	return nil
 }
```

---

### Incident Patch 3: `c860be59` (2026-12-22)
**Commit Message**: fix(matchers): decide a needle call from one table checked against the dsl registry (#9102)

**File**: `pkg/operators/common/dslmarkers/empty_needle.go` (modified, +261/-81)
```diff
@@ -1,14 +1,17 @@
 package dslmarkers
 
-import "strings"
-
-// checksWithEmptyNeedle reports whether the expression does its check with one of
-// the empty literals. Only a call that is the whole expression, under at most one
-// leading "!", checks with its arguments: there an empty needle makes the call
-// true for every response. Everywhere else the empty value is a value like any
-// other, so '{{empty}}' == "" is an intentional empty-value comparison and the
-// other terms of a compound expression still decide the match.
-func checksWithEmptyNeedle(expression string, emptySpans []textSpan) bool {
+import (
+	"regexp"
+	"strings"
+)
+
+// checksWithEmptyNeedleResolved reports whether the expression does its check
+// with one of the empty literals. Only a call that is the whole expression, under
+// at most one leading "!", checks with its arguments: there an empty needle makes
+// the call true for every response. Everywhere else the empty value is a value
+// like any other, so '{{empty}}' == "" is an intentional empty-value comparison
+// and the other terms of a compound expression still decide the match.
+func checksWithEmptyNeedleResolved(expression, resolved string, emptySpans []textSpan) bool {
 	if len(emptySpans) == 0 {
 		return false
 	}
@@ -24,7 +27,7 @@ func checksWithEmptyNeedle(expression string, emptySpans []textSpan) bool {
 		return false
 	}
 
-	for _, index := range emptyLiteralArguments(expression, arguments, emptySpans) {
+	for _, index := range emptyNeedleArgumentIndexes(arguments, resolved, emptySpans) {
 		if index < len(needles) && needles[index] {
 			return true
 		}
@@ -36,83 +39,109 @@ func checksWithEmptyNeedle(expression string, emptySpans []textSpan) bool {
 // dropEmptyNeedles removes the arguments of a variadic needle call that rendered
 // empty, so the needles that are still there decide the call, and reports whether
 // the expression is left with nothing to check. A call that still has one needle
-// left is a real check and is evaluated as written. It also returns source with
-// the same arguments removed, so its literals stay paired with the resolved ones.
-func dropEmptyNeedles(expression, resolved string, emptySpans []textSpan) (string, string, bool) {
+// left is a real check and is evaluated as written.
+func dropEmptyNeedles(expression, resolved string, emptySpans []textSpan, data map[string]interface{}) (string, bool) {
 	if len(emptySpans) == 0 {
-		return resolved, expression, false
+		return resolved, false
+	}
+
+	// The analysis reads both texts with the names that resolve from the data
+	// masked, so only a name nothing resolves counts as missing. The masks keep
+	// every offset, and the returned expression is built from the original text.
+	output := resolved
+	expression = maskResolvableNames(expression, data)
+	resolved = maskResolvableNames(resolved, data)
+
+	// Resolve the call's argument values before deciding whether any of them is
+	// an empty needle.
+	checksWithEmptyNeedle := func(expression string, emptySpans []textSpan) bool {
+		return checksWithEmptyNeedleResolved(expression, resolved, emptySpans)
 	}
 
 	function, open, close, ok := soleCallParens(expression)
 	if !ok || !hasVariadicNeedles(function) {
-		return resolved, expression, checksWithEmptyNeedle(expression, emptySpans)
+		return output, checksWithEmptyNeedle(expression, emptySpans)
 	}
 
 	drop := make(map[int]struct{})
-	for _, index := range emptyLiteralArguments(expression, callArguments(expression, open, close), emptySpans) {
+	for _, index := range emptyNeedleArgumentIndexes(callArguments(expression, open, close), resolved, emptySpans) {
 		if index > 0 {
 			drop[index] = struct{}{}
 		}
 	}
 	if len(drop) == 0 {
-		return resolved, expression, false
+		return output, false
 	}
 
 	_, resolvedOpen, resolvedClose, ok := soleCallParens(resolved)
 	if !ok {
-		return resolved, expression, false
+		return output, false
 	}
 
 	kept := 0
 	var builder strings.Builder
-	builder.WriteString(resolved[:resolvedOpen+1])
+	builder.WriteString(output[:resolvedOpen+1])
 	for index, argument := range callArguments(resolved, resolvedOpen, resolvedClose) {
 		if _, dropped := drop[index]; dropped {
 			continue
 		}
 		if kept > 0 {
 			builder.WriteString(", ")
 		}
-		builder.WriteString(strings.TrimSpace(resolved[argument.start:argument.end]))
+		builder.WriteString(strings.TrimSpace(output[argument.start:argument.end]))
 		kept++
 	}
-	builder.WriteString(resolved[resolvedClose:])
+	builder.WriteString(output[resolvedClose:])
 
 	// Every needle went: the call has nothing to check, and the answer it gives
 	// with the empty value in place is the one it keeps. Rewriting it to a call
 	// without arguments would change that answer, and a negative matcher, which
 	// is not skipped, would invert the wrong one.
 	if kept <= 1 {
-		return resolved, expression, true
+		return output, true
 	}
 
-	kept = 0
-	var source strings.Builder
-	source.WriteString(expression[:open+1])
-	
```

**File**: `pkg/operators/common/dslmarkers/empty_needle_mask.go` (added, +53/-0)
```diff
@@ -0,0 +1,53 @@
+package dslmarkers
+
+// maskResolvableNames replaces every bare name outside a string literal that the
+// data resolves, and that is not a call, with a same-length placeholder the name
+// scan skips and no value reader takes for a literal, so offsets stay the same.
+func maskResolvableNames(expression string, data map[string]interface{}) string {
+	if len(data) == 0 {
+		return expression
+	}
+
+	literals := findStringLiteralSpans(expression)
+	inLiteral := func(index int) bool {
+		for _, literal := range literals {
+			if index >= literal.start-1 && index <= literal.end {
+				return true
+			}
+		}
+		return false
+	}
+
+	masked := []byte(expression)
+	for index := 0; index < len(masked); {
+		if !isIdentifierByte(masked[index]) || inLiteral(index) {
+			index++
+			continue
+		}
+		start := index
+		for index < len(masked) && isIdentifierByte(masked[index]) {
+			index++
+		}
+		next := index
+		for next < len(masked) && isSpaceByte(masked[next]) {
+			next++
+		}
+		if masked[start] >= '0' && masked[start] <= '9' || next < len(masked) && masked[next] == '(' {
+			continue
+		}
+		if _, ok := data[string(masked[start:index])]; !ok {
+			continue
+		}
+		if index-start == 1 {
+			masked[start] = '~'
+			continue
+		}
+		masked[start] = '['
+		for fill := start + 1; fill < index-1; fill++ {
+			masked[fill] = '.'
+		}
+		masked[index-1] = ']'
+	}
+
+	return string(masked)
+}
```

**File**: `pkg/operators/common/dslmarkers/empty_needle_registry_test.go` (added, +67/-0)
```diff
@@ -0,0 +1,67 @@
+package dslmarkers
+
+import (
+	"strings"
+	"testing"
+
+	"github.com/projectdiscovery/dsl"
+)
+
+// TestNeedleTableCoversDSLRegistry walks every function dsl registers and fails
+// when one that takes a needle is missing from needleTable, so a helper added to
+// dsl cannot reopen the hole the icontains spellings left open.
+func TestNeedleTableCoversDSLRegistry(t *testing.T) {
+	registered := make(map[string]struct{}, len(dsl.FunctionNames))
+	for _, name := range dsl.FunctionNames {
+		registered[normalizeFunctionName(name)] = struct{}{}
+	}
+	if len(registered) == 0 {
+		t.Fatal("dsl registers no functions, so this walk checks nothing")
+	}
+
+	for name := range registered {
+		if !takesNeedleByName(name) {
+			continue
+		}
+		_, inTable := needleTable[name]
+		_, lookalike := needleLookalikes[name]
+		if !inTable && !lookalike {
+			t.Errorf("dsl function %q carries a needle family name and is classified as neither a needle nor a lookalike", name)
+		}
+		if inTable && lookalike {
+			t.Errorf("dsl function %q is classified both as a needle and as a lookalike", name)
+		}
+	}
+
+	for name := range needleTable {
+		if _, ok := registered[name]; !ok {
+			t.Errorf("needleTable names %q, which dsl does not register", name)
+		}
+	}
+}
+
+// needleLookalikes are the registered functions whose name carries a needle
+// family stem but whose arguments are not needles: an empty value there changes
+// what the call returns instead of making it true for every response. Each one
+// carries the reason, so classifying it is a decision and not a silence.
+var needleLookalikes = map[string]string{
+	"replaceregex": "replace_regex(input, pattern, replacement) with an empty pattern inserts the replacement between every character; the call returns a changed string, not a match",
+}
+
+// needleFamilyStems are the name stems a needle-taking dsl function carries, so
+// the registry walk can tell which registered names the table has to hold.
+var needleFamilyStems = []string{"contains", "startswith", "endswith", "regex"}
+
+// takesNeedleByName reports whether a dsl function name carries a needle family
+// stem, which is the test's own rule for which registered names the table must
+// hold. It is deliberately broader than the table: a new icontains_* or regex_*
+// spelling lands here and fails the walk until the table names it.
+func takesNeedleByName(name string) bool {
+	for _, stem := range needleFamilyStems {
+		if strings.Contains(name, stem) {
+			return true
+		}
+	}
+
+	return false
+}
```

**File**: `pkg/operators/common/dslmarkers/empty_needle_source.go` (added, +50/-0)
```diff
@@ -0,0 +1,50 @@
+package dslmarkers
+
+import "strings"
+
+// dropEmptySource returns the source expression with the arguments that
+// dropEmptyNeedles removes from the resolved one, so a source literal stays
+// paired with its resolved literal. A call that keeps nothing to drop, or
+// nothing to check, comes back as written.
+func dropEmptySource(expression, resolved string, emptySpans []textSpan, data map[string]interface{}) string {
+	if len(emptySpans) == 0 {
+		return expression
+	}
+
+	source := expression
+	expression = maskResolvableNames(expression, data)
+	resolved = maskResolvableNames(resolved, data)
+
+	function, open, close, ok := soleCallParens(expression)
+	if !ok || !hasVariadicNeedles(function) {
+		return source
+	}
+
+	arguments := callArguments(expression, open, close)
+	drop := make(map[int]struct{})
+	for _, index := range emptyNeedleArgumentIndexes(arguments, resolved, emptySpans) {
+		if index > 0 {
+			drop[index] = struct{}{}
+		}
+	}
+	if len(drop) == 0 || len(arguments)-len(drop) <= 1 {
+		return source
+	}
+
+	kept := 0
+	var builder strings.Builder
+	builder.WriteString(source[:open+1])
+	for index, argument := range arguments {
+		if _, dropped := drop[index]; dropped {
+			continue
+		}
+		if kept > 0 {
+			builder.WriteString(", ")
+		}
+		builder.WriteString(strings.TrimSpace(source[argument.start:argument.end]))
+		kept++
+	}
+	builder.WriteString(source[close:])
+
+	return builder.String()
+}
```

**File**: `pkg/operators/common/dslmarkers/empty_needle_source_test.go` (added, +20/-0)
```diff
@@ -0,0 +1,20 @@
+package dslmarkers
+
+import (
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+// The names that resolve from the data are masked only while the call is read:
+// the expressions that come back keep them as written.
+func TestResolveForMatchWithSourceKeepsDataNames(t *testing.T) {
+	data := map[string]interface{}{"body": "hit", "empty": ""}
+
+	resolved, source, emptyNeedle, err := ResolveForMatchWithSource(
+		`contains_any(body, '{{empty}}', 'a', 'b')`, data, nil)
+	require.NoError(t, err)
+	require.False(t, emptyNeedle)
+	require.Equal(t, `contains_any(body, 'a', 'b')`, resolved)
+	require.Equal(t, `contains_any(body, 'a', 'b')`, source)
+}
```

**File**: `pkg/operators/common/dslmarkers/markers.go` (modified, +2/-1)
```diff
@@ -123,7 +123,8 @@ func ResolveForMatchWithSource(expression string, data map[string]interface{}, c
 		return "", "", false, err
 	}
 
-	rewritten, source, emptyNeedle := dropEmptyNeedles(expression, resolved, emptySpans)
+	rewritten, emptyNeedle := dropEmptyNeedles(expression, resolved, emptySpans, data)
+	source := dropEmptySource(expression, resolved, emptySpans, data)
 
 	return rewritten, source, emptyNeedle, nil
 }
```

**File**: `pkg/operators/matchers/match_dsl_empty_needle_data_names_test.go` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+package matchers
+
+import (
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+// TestMatchDSLEmptyNeedleResolvableNames covers helper arguments that name data
+// the matcher resolves: such a name is a value, not a missing one, so the empty
+// needle is still dropped instead of matching every response.
+func TestMatchDSLEmptyNeedleResolvableNames(t *testing.T) {
+	data := map[string]interface{}{"body": "hit", "empty": ""}
+
+	for _, expression := range []string{
+		`contains(body, replace('{{empty}}', 'a', body))`,
+		`contains(body, trim('{{empty}}', 'x' + body))`,
+		`contains(body, repeat('{{empty}}', 1 + 2))`,
+		`contains(body, repeat('{{empty}}', (1 + 2) * 2))`,
+	} {
+		t.Run(expression, func(t *testing.T) {
+			matcher := compileDSLMatcher(t, "or", false, expression)
+			require.False(t, matcher.MatchDSL(data), "an empty value here is an empty needle")
+		})
+	}
+}
```

**File**: `pkg/operators/matchers/match_dsl_empty_needle_families_test.go` (added, +51/-0)
```diff
@@ -0,0 +1,51 @@
+package matchers
+
+import (
+	"testing"
+
+	"github.com/stretchr/testify/require"
+)
+
+// TestMatchDSLEmptyNeedleEveryFamily covers one expression per family the needle
+// table knows, through the spelling the templates use. A marker that rendered
+// empty must not turn the call into one that is true for every response.
+func TestMatchDSLEmptyNeedleEveryFamily(t *testing.T) {
+	data := map[string]interface{}{"body": "nothing to see here", "empty": ""}
+
+	for _, expression := range []string{
+		`contains(body, '{{empty}}')`,
+		`icontains(body, '{{empty}}')`,
+		`contains_all(body, '{{empty}}')`,
+		`contains_any(body, '{{empty}}')`,
+		`icontains_all(body, '{{empty}}')`,
+		`icontains_any(body, '{{empty}}')`,
+		`starts_with(body, '{{empty}}')`,
+		`ends_with(body, '{{empty}}')`,
+		`line_starts_with(body, '{{empty}}')`,
+		`line_ends_with(body, '{{empty}}')`,
+		`regex('{{empty}}', body)`,
+		`regex_all('{{empty}}', body)`,
+		`regex_any('{{empty}}', body)`,
+	} {
+		t.Run(expression, func(t *testing.T) {
+			matcher := compileDSLMatcher(t, "or", false, expression)
+			require.False(t, matcher.MatchDSL(data), "an empty needle must not match every response")
+		})
+	}
+}
+
+// TestMatchDSLEmptyNeedleVariadicKeepsTheOtherNeedles covers a variadic call with
+// an empty needle next to a real one: the empty argument is dropped and the
+// needle that is left decides the call.
+func TestMatchDSLEmptyNeedleVariadicKeepsTheOtherNeedles(t *testing.T) {
+	data := map[string]interface{}{"body": "nothing to see here", "empty": ""}
+
+	present := compileDSLMatcher(t, "or", false, `icontains_any(body, '{{empty}}', 'see')`)
+	require.True(t, present.MatchDSL(data), "the needle that is left decides the call")
+
+	absent := compileDSLMatcher(t, "or", false, `icontains_any(body, '{{empty}}', 'absent')`)
+	require.False(t, absent.MatchDSL(data), "the needle that is left decides the call")
+
+	all := compileDSLMatcher(t, "or", false, `icontains_all(body, '{{empty}}', 'nothing')`)
+	require.True(t, all.MatchDSL(data), "the needle that is left decides the call")
+}
```

#### Recent Merged Pull Requests:
- **PR #9113** (closed): fix(integration): report what a failed case wrote to stderr (@hakarrr)
- **PR #9104** (closed): perf(automaticscan): load a tag set's templates once per scan, not once per host (@hakarrr)
- **PR #9102** (2026-12-22): fix(matchers): decide a needle call from one table checked against the dsl registry (@hakarrr)
- **PR #9100** (2026-12-22): fix(js): reject a byte input element that is not a byte (@hakarrr)
- **PR #9099** (2026-12-22): perf(http): merge the header values once per request, not once per header (@hakarrr)
- **PR #9098** (2026-12-22): fix(js/ftp): offer the scan's SNI in the explicit TLS handshake (@hakarrr)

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

## X. generators): read the environment once under a guard

**RULE**:
When implementing operations in `pkg/protocols/common/generators/env.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `109286dc`: generators): read the environment once under a guard. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/protocols/common/generators/env.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	"sync"
var (
	envVars     map[string]interface{}
	envVarsOnce sync.Once
)
// EnvVars returns a map with all environment variables into a map.
//
// The environment is read once, on first use. The read is guarded because the
// payload that carries it is built per request, and two requests - or two
// engines - reach it at the same time; the callers only read the map it
// returns.
	envVarsOnce.Do(func() {
	})
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
var envVars map[string]interface{}
// EnvVars returns a map with all environment variables into a map
	if envVars == nil {
	}
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `109286dc` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
