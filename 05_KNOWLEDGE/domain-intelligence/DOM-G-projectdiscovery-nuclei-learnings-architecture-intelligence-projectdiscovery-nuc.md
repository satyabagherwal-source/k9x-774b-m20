# Domain G — Architecture Intelligence: Architecture Intelligence: projectdiscovery-nuclei-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T19:54:44.467Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T19:54:44.467Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 86%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery-nuclei-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source**: github ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Source Version**: `344004b8`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T19:54:37.547Z  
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
> **Harvest Timestamp**: 2026-12-18T19:54:37.541Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `projectdiscovery/nuclei`
- **Description**: Nuclei is a fast, customizable vulnerability scanner powered by the global security community and built on a simple YAML-based DSL, enabling collaboration to tackle trending vulnerabilities on the internet. It helps you find vulnerabilities in your applications, APIs, networks, DNS, and cloud configurations.
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 33880 stars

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

### Incident Patch 1: `563f2d59` (2026-12-18)
**Commit Message**: fix(config): drop the templates version when the templates root changes (#8795)

**File**: `pkg/catalog/config/nucleiconfig.go` (modified, +138/-35)
```diff
@@ -55,14 +55,15 @@ type Config struct {
 	Logger                 *gologger.Logger `json:"-"` // logger
 
 	// internal / unexported fields
-	disableUpdates    bool     `json:"-"` // disable updates both version check and template updates
-	configDir         string   `json:"-"` //  Nuclei Global Config Directory
-	stateDir          string   `json:"-"` // Restart-persistent operational state
-	cacheDir          string   `json:"-"` // Regenerable cached data
-	dataHome          string   `json:"-"` // User template data
-	dataDirs          []string `json:"-"` // Template data, in preference order
-	debugArgs         []string `json:"-"` // debug args
-	initializationErr error    `json:"-"`
+	disableUpdates        bool     `json:"-"` // disable updates both version check and template updates
+	templatesDirCanonical string   `json:"-"` // resolved active templates root
+	configDir             string   `json:"-"` //  Nuclei Global Config Directory
+	stateDir              string   `json:"-"` // Restart-persistent operational state
+	cacheDir              string   `json:"-"` // Regenerable cached data
+	dataHome              string   `json:"-"` // User template data
+	dataDirs              []string `json:"-"` // Template data, in preference order
+	debugArgs             []string `json:"-"` // debug args
+	initializationErr     error    `json:"-"`
 
 	m sync.Mutex
 }
@@ -74,24 +75,43 @@ type Config struct {
 // it is also considered custom. This function assumes that template paths are either absolute
 // or relative to the same base as the paths configured in DefaultConfig.
 func (c *Config) IsCustomTemplate(templatePath string) bool {
-	customDirs := []string{
-		c.CustomS3TemplatesDirectory,
-		c.CustomGitHubTemplatesDirectory,
-		c.CustomGitLabTemplatesDirectory,
-		c.CustomAzureTemplatesDirectory,
+	resolvedPath := containmentPath(templatePath)
+
+	if strings.TrimSpace(c.templatesRoot()) == "" {
+		// The provider directories only exist under a root, so there is nothing
+		// to classify a template against.
+		return false
 	}
 
-	for _, dir := range customDirs {
-		if dir != "" && filepathutil.IsPathWithinDirectory(templatePath, dir) {
+	// The provider directories sit under the root the catalog opens. The cached
+	// fields are written when the root is configured, so a symlink retargeted
+	// since then would leave them pointing at the old target: the root is asked
+	// again here, the same way the containment check asks it.
+	root := c.GetTemplateDir()
+	for _, name := range []string{CustomS3TemplatesDirName, CustomGitHubTemplatesDirName, CustomGitLabTemplatesDirName, CustomAzureTemplatesDirName} {
+		if filepathutil.IsPathWithinDirectory(resolvedPath, filepath.Join(root, name)) {
 			return true
 		}
 	}
 
-	if c.TemplatesDirectory == "" {
-		return false
+	// The containment check compares against the root the catalog opens, which
+	// is the resolved one when the spelling holds a .. that a symlink renames. A
+	// public template under that root is not custom, and a custom one has its
+	// body written into the output.
+	return !filepathutil.IsPathWithinDirectory(resolvedPath, root)
+}
+
+// containmentPath resolves a template path the way GetTemplateDir resolves the
+// root. A path holding a .. is resolved component by component, because the
+// symlink in front of it names a different directory once it is followed and
+// filepath.Abs cleans the .. before that happens. A plain path keeps its
+// spelling so both operands stay comparable.
+func containmentPath(path string) string {
+	if !hasParentComponent(path) {
+		return path
 	}
 
-	return !filepathutil.IsPathWithinDirectory(templatePath, c.TemplatesDirectory)
+	return CanonicalTemplatesPath(path)
 }
 
 // WriteVersionCheckData writes version check data to config file.
@@ -130,11 +150,49 @@ func (c *Config) WriteVersionCheckData(ignoreHash, nucleiVersion, templatesVersi
 	return nil
 }
 
+// hasParentComponent reports whether path holds a .. component. A name such as
+// templates..backup holds the characters but is an ordinary directory, and
+// resolving it would change the spelling the callers report their paths against.
+func hasParentComponent(path string) bool {
+	for _, part := range strings.Split(filepath.ToSlash(path), "/") {
+		if part == ".." {
+			return true
+		}
+	}
+
+	return false
+}
+
+// templatesRoot returns the configured root as it is stored. The field is
+// written under the config lock, so it is read under it too.
+func (c *Config) templatesRoot() string {
+	c.m.Lock()
+	defer c.m.Unlock()
+
+	return c.TemplatesDirectory
+}
+
 // GetTemplateDir returns the nuclei templates directory absolute path
 func (c *Config) GetTemplateDir() string {
-	val, _ := filepath.Abs(c.TemplatesDirectory)
+	root := c.templatesRoot()
+	if strings.TrimSpace(root) == "" {
+		val, _ := filepath.Abs(root)
+
+		return val
+	}
+
+	// A .. in the path can name a different directory once the symlink in front
+	// of it is followed, and filepath.Abs cleans 
```

**File**: `pkg/catalog/config/nucleiconfig_test.go` (modified, +208/-0)
```diff
@@ -6,7 +6,9 @@ import (
 	"fmt"
 	"os"
 	"path/filepath"
+	"sync"
 	"testing"
+	"time"
 )
 
 func TestIsCustomTemplateUsesPathBoundaries(t *testing.T) {
@@ -129,3 +131,209 @@ func TestNeedsIgnoreFileUpdateUsesActiveFile(t *testing.T) {
 		t.Fatal("valid active ignore file required an update without a remote hash")
 	}
 }
+
+// TestSetTemplatesDirVersionFollowsRoot pins the templates version recorded in
+// state to the directory it was recorded for. Pointing the config at another
+// root must drop it: for a root that already exists, the installer reads a
+// non-empty version as "this root is up to date" and skips the update, so the
+// new root stays empty.
+func TestSetTemplatesDirVersionFollowsRoot(t *testing.T) {
+	dir := t.TempDir()
+	recordedRoot := filepath.Join(dir, "recorded-templates")
+	otherRoot := filepath.Join(dir, "other-templates")
+	for _, root := range []string{recordedRoot, otherRoot} {
+		if err := os.MkdirAll(root, 0o755); err != nil {
+			t.Fatalf("create templates root: %v", err)
+		}
+	}
+
+	stateDir := filepath.Join(dir, "state")
+	state, err := json.Marshal(map[string]string{
+		"nuclei-templates-directory":      recordedRoot,
+		"nuclei-templates-version":        "v10.1.0",
+		"nuclei-templates-latest-version": "v10.1.0",
+	})
+	if err != nil {
+		t.Fatalf("marshal templates state: %v", err)
+	}
+	writeTestFile(t, filepath.Join(stateDir, TemplatesStateFileName), state, 0o600)
+
+	loadConfig := func(t *testing.T) *Config {
+		t.Helper()
+		cfg := &Config{stateDir: stateDir, configDir: filepath.Join(dir, "config")}
+		if err := cfg.ReadTemplatesConfig(); err != nil {
+			t.Fatalf("read templates state: %v", err)
+		}
+		if cfg.TemplateVersion != "v10.1.0" {
+			t.Fatalf("loaded version = %q, want v10.1.0", cfg.TemplateVersion)
+		}
+		return cfg
+	}
+
+	t.Run("recorded root keeps the version", func(t *testing.T) {
+		cfg := loadConfig(t)
+		cfg.SetTemplatesDir(recordedRoot)
+		if cfg.TemplateVersion != "v10.1.0" {
+			t.Fatalf("version = %q after selecting the recorded root, want v10.1.0", cfg.TemplateVersion)
+		}
+		if cfg.NeedsTemplateUpdate() {
+			t.Fatal("recorded root with an installed version requested an update")
+		}
+	})
+
+	t.Run("another root drops the version", func(t *testing.T) {
+		cfg := loadConfig(t)
+		cfg.SetTemplatesDir(otherRoot)
+		if cfg.TemplateVersion != "" {
+			t.Fatalf("version = %q after selecting another root, want empty", cfg.TemplateVersion)
+		}
+		if !cfg.NeedsTemplateUpdate() {
+			t.Fatal("root without templates inherited the version of another root and requested no update")
+		}
+	})
+
+	t.Run("another name of the recorded root keeps the version", func(t *testing.T) {
+		link := filepath.Join(dir, "templates-link")
+		if err := os.Symlink(recordedRoot, link); err != nil {
+			t.Skipf("symlinks are unavailable: %v", err)
+		}
+		cfg := loadConfig(t)
+		cfg.SetTemplatesDir(link)
+		if cfg.TemplateVersion != "v10.1.0" {
+			t.Fatalf("version = %q after selecting a symlink to the recorded root, want v10.1.0", cfg.TemplateVersion)
+		}
+	})
+}
+
+// TestSetTemplatesDirConcurrentRootSwitch guards the config lock around the
+// templates root switch. Run with -race.
+func TestSetTemplatesDirConcurrentRootSwitch(t *testing.T) {
+	root := t.TempDir()
+	firstAlias := root
+	secondAlias := root + string(os.PathSeparator)
+
+	cfg := &Config{
+		TemplateVersion:              "v10.1.0",
+		LatestNucleiTemplatesVersion: "v10.1.0",
+	}
+	cfg.SetTemplatesDir(firstAlias)
+
+	stop := make(chan struct{})
+	var wg sync.WaitGroup
+	wg.Add(2)
+	go func() {
+		defer wg.Done()
+		for {
+			select {
+			case <-stop:
+				return
+			default:
+				cfg.SetTemplatesDir(secondAlias)
+				cfg.SetTemplatesDir(firstAlias)
+			}
+		}
+	}()
+	go func() {
+		defer wg.Done()
+		for {
+			select {
+			case <-stop:
+				return
+			default:
+				_ = cfg.NeedsTemplateUpdate()
+				_ = cfg.GetTemplateVersion()
+			}
+		}
+	}()
+
+	time.Sleep(100 * time.Millisecond)
+	close(stop)
+	wg.Wait()
+}
+
+// TestSetTemplatesDirDropsVersionAfterSymlinkRetarget pins the recorded root
+// to the directory the symlink pointed at when the version was written. A link
+// repointed to another existing directory loses the version recorded for its
+// previous target.
+func TestSetTemplatesDirDropsVersionAfterSymlinkRetarget(t *testing.T) {
+	setupLink := func(t *testing.T) (string, func()) {
+		t.Helper()
+		dir := t.TempDir()
+		oldRoot := filepath.Join(dir, "templates-v1")
+		newRoot := filepath.Join(dir, "templates-v2")
+		for _, root := range []string{oldRoot, newRoot} {
+			if err := os.MkdirAll(root, 0o755); err != nil {
+				t.Fatalf("create templates root: %v", err)
+			}
+		}
+		link := filepath.Join(dir, "templates-link")
+		if err := os.Symlink(oldRoot, link); err != nil {
+			t.Skipf("symlinks are unavailable: %v", err)
+		}
+		return link, func() {
+			if err := os.Remove(link); err != nil {
+				t.Fatalf("remove templates link: %v", err)
+			}
+			if err := os.Symlink(newRoot, link); err
```

**File**: `pkg/catalog/config/paths_test.go` (modified, +265/-0)
```diff
@@ -6,6 +6,7 @@ import (
 	"testing"
 
 	"github.com/adrg/xdg"
+	"github.com/stretchr/testify/require"
 )
 
 func TestXDGConfigPaths(t *testing.T) {
@@ -82,3 +83,267 @@ func TestSelectXDGTemplateRoot(t *testing.T) {
 		}
 	})
 }
+
+// TestCanonicalTemplatesPathResolvesSymlinkBeforeParent covers a .. that follows
+// a symlink. The kernel follows the symlink before the .., so the path names the
+// target's parent, not the symlink's: cleaning the path first would make two
+// different directories look like one root.
+func TestCanonicalTemplatesPathResolvesSymlinkBeforeParent(t *testing.T) {
+	root := t.TempDir()
+	linkDir := filepath.Join(root, "a")
+	target := filepath.Join(root, "b", "deep")
+	for _, dir := range []string{linkDir, target} {
+		if err := os.MkdirAll(dir, 0o700); err != nil {
+			t.Fatalf("create %s: %v", dir, err)
+		}
+	}
+	if err := os.Symlink(target, filepath.Join(linkDir, "jump")); err != nil {
+		t.Skipf("symlink: %v", err)
+	}
+
+	// Built by hand: filepath.Join cleans the .. before it is seen.
+	got := CanonicalTemplatesPath(linkDir + string(filepath.Separator) + "jump" + string(filepath.Separator) + ".." + string(filepath.Separator) + "x")
+	want := CanonicalTemplatesPath(filepath.Join(root, "b", "x"))
+	if got != want {
+		t.Fatalf("path through the symlink = %q, want %q", got, want)
+	}
+	if other := CanonicalTemplatesPath(filepath.Join(linkDir, "x")); got == other {
+		t.Fatalf("a path through the symlink resolved to the symlink's own directory")
+	}
+}
+
+// TestGetTemplateDirMatchesCanonicalRoot covers the root the catalog searches
+// against the root the recorded version belongs to. A symlink in the path makes
+// filepath.Abs name a different directory from the one the filesystem opens, so
+// the two have to resolve the same way.
+func TestGetTemplateDirMatchesCanonicalRoot(t *testing.T) {
+	root := t.TempDir()
+	linkDir := filepath.Join(root, "a")
+	target := filepath.Join(root, "b", "deep")
+	for _, dir := range []string{linkDir, target} {
+		if err := os.MkdirAll(dir, 0o700); err != nil {
+			t.Fatalf("create %s: %v", dir, err)
+		}
+	}
+	if err := os.Symlink(target, filepath.Join(linkDir, "jump")); err != nil {
+		t.Skipf("symlink: %v", err)
+	}
+
+	// Built by hand: filepath.Join cleans the .. before it is seen.
+	config := &Config{TemplatesDirectory: linkDir + string(filepath.Separator) + "jump" + string(filepath.Separator) + ".." + string(filepath.Separator) + "x"}
+	if got, want := config.GetTemplateDir(), CanonicalTemplatesPath(config.TemplatesDirectory); got != want {
+		t.Fatalf("GetTemplateDir = %q, want the canonical root %q", got, want)
+	}
+}
+
+// TestSetTemplatesDirResolvesRelativeSymlink covers the setter with a relative
+// path. It has to keep the components until the symlink in front of the .. is
+// resolved, or the recorded root is a directory the filesystem never opens.
+func TestSetTemplatesDirResolvesRelativeSymlink(t *testing.T) {
+	root := t.TempDir()
+	linkDir := filepath.Join(root, "a")
+	target := filepath.Join(root, "b", "deep")
+	for _, dir := range []string{linkDir, target} {
+		if err := os.MkdirAll(dir, 0o700); err != nil {
+			t.Fatalf("create %s: %v", dir, err)
+		}
+	}
+	if err := os.Symlink(target, filepath.Join(linkDir, "jump")); err != nil {
+		t.Skipf("symlink: %v", err)
+	}
+
+	t.Chdir(root)
+
+	config := &Config{}
+	config.setTemplatesDir("a" + string(filepath.Separator) + "jump" + string(filepath.Separator) + ".." + string(filepath.Separator) + "x")
+
+	// The recorded value keeps the components as written; what has to agree is
+	// the root it resolves to, which is what the version is compared against.
+	want := CanonicalTemplatesPath(filepath.Join(root, "b", "x"))
+	if got := CanonicalTemplatesPath(config.TemplatesDirectory); got != want {
+		t.Fatalf("recorded root resolves to %q, want %q", got, want)
+	}
+	if got := config.GetTemplateDir(); got != want {
+		t.Fatalf("GetTemplateDir = %q, want %q", got, want)
+	}
+
+	// The files the catalog writes and reads sit in the root it opens, not in
+	// the spelling the path was written with, which names a directory the
+	// symlink does not lead to.
+	for name, path := range map[string]string{
+		"index":            config.GetTemplateIndexFilePath(),
+		"ignore":           config.GetActiveIgnoreFilePath(),
+		"checksum":         config.GetChecksumFilePath(),
+		"github providers": config.CustomGitHubTemplatesDirectory,
+		"azure providers":  config.CustomAzureTemplatesDirectory,
+	} {
+		if got := filepath.Dir(path); got != want {
+			t.Fatalf("%s path %q is under %q, want %q", name, path, got, want)
+		}
+	}
+}
+
+// TestGetTemplateDirKeepsADotDotName covers a directory whose name merely holds
+// two dots. It is an ordinary name, so the root keeps the spelling the callers
+// report their template paths against instead of being resolved as if the path
+// held a parent component.
+func TestGetTemplateDirKeepsADotDotName(t *testing.T) {
+	root := t.TempDir()
+	real := filepath.Joi
```

**File**: `pkg/catalog/config/state.go` (modified, +18/-1)
```diff
@@ -11,6 +11,7 @@ import (
 
 type templatesState struct {
 	TemplatesDirectory           string `json:"nuclei-templates-directory,omitempty"`
+	TemplatesDirectoryCanonical  string `json:"nuclei-templates-directory-canonical,omitempty"`
 	TemplateVersion              string `json:"nuclei-templates-version,omitempty"`
 	LatestNucleiVersion          string `json:"nuclei-latest-version"`
 	LatestNucleiTemplatesVersion string `json:"nuclei-templates-latest-version"`
@@ -44,8 +45,12 @@ func (c *Config) ReadTemplatesConfig() error {
 		return fmt.Errorf("decode templates state %q: templates directory is empty", statePath)
 	}
 
+	currentCanonical := CanonicalTemplatesPath(state.TemplatesDirectory)
 	c.setTemplatesDir(state.TemplatesDirectory)
 	c.TemplateVersion = state.TemplateVersion
+	if state.TemplatesDirectoryCanonical != "" && state.TemplatesDirectoryCanonical != currentCanonical {
+		c.TemplateVersion = ""
+	}
 
 	c.LatestNucleiVersion = state.LatestNucleiVersion
 	c.LatestNucleiTemplatesVersion = state.LatestNucleiTemplatesVersion
@@ -87,8 +92,11 @@ func (c *Config) ReloadTemplateVersion() error {
 
 	// compare the resolved directory, so state written through a symlink is
 	// visible to a process using the real path, and the other way around
-	if CanonicalTemplatesPath(state.TemplatesDirectory) == CanonicalTemplatesPath(c.TemplatesDirectory) {
+	currentCanonical := CanonicalTemplatesPath(c.TemplatesDirectory)
+	if CanonicalTemplatesPath(state.TemplatesDirectory) == currentCanonical &&
+		(state.TemplatesDirectoryCanonical == "" || state.TemplatesDirectoryCanonical == currentCanonical) {
 		c.TemplateVersion = state.TemplateVersion
+		c.templatesDirCanonical = currentCanonical
 	}
 	return nil
 }
@@ -126,8 +134,17 @@ func (c *Config) WriteTemplatesConfig() error {
 // state-file readers, which Windows requires (a rename over a file another
 // goroutine holds open fails with a sharing violation).
 func (c *Config) writeTemplatesConfigLocked(version string) error {
+	// The recorded root is the one the version belongs to, not whatever the
+	// path resolves to now: a symlink retargeted while this process runs would
+	// otherwise pair the old version with the new target, and the next start
+	// would keep it and skip the update.
+	canonicalRoot := c.templatesDirCanonical
+	if canonicalRoot == "" && c.TemplatesDirectory != "" {
+		canonicalRoot = CanonicalTemplatesPath(c.TemplatesDirectory)
+	}
 	state := templatesState{
 		TemplatesDirectory:           c.TemplatesDirectory,
+		TemplatesDirectoryCanonical:  canonicalRoot,
 		TemplateVersion:              version,
 		LatestNucleiVersion:          c.LatestNucleiVersion,
 		LatestNucleiTemplatesVersion: c.LatestNucleiTemplatesVersion,
```

**File**: `pkg/catalog/config/state_test.go` (modified, +154/-0)
```diff
@@ -309,6 +309,160 @@ func TestTemplateVersionConcurrentReloadAndRead(t *testing.T) {
 	wg.Wait()
 }
 
+// TestWriteTemplatesConfigKeepsTheRecordedRoot covers a metadata write after a
+// templates symlink is retargeted: the version in memory was installed for the
+// old target, so the write has to record that root rather than the target the
+// path resolves to now. Otherwise the next start keeps the old version for the
+// new target and the installer skips the update. An install moves the root; a
+// metadata write does not.
+func TestWriteTemplatesConfigKeepsTheRecordedRoot(t *testing.T) {
+	root := t.TempDir()
+	first := filepath.Join(root, "first")
+	second := filepath.Join(root, "second")
+	for _, dir := range []string{first, second} {
+		if err := os.MkdirAll(dir, 0o700); err != nil {
+			t.Fatalf("create %s: %v", dir, err)
+		}
+	}
+
+	link := filepath.Join(root, "templates")
+	if err := os.Symlink(first, link); err != nil {
+		t.Skipf("symlink: %v", err)
+	}
+
+	cfg := &Config{stateDir: root, configDir: root}
+	cfg.setTemplatesDir(link)
+	if err := cfg.SetTemplatesVersion("v1"); err != nil {
+		t.Fatalf("set version: %v", err)
+	}
+
+	// The symlink is retargeted while the process runs, and the version is
+	// written again for the root it was installed for.
+	if err := os.Remove(link); err != nil {
+		t.Fatalf("remove link: %v", err)
+	}
+	if err := os.Symlink(second, link); err != nil {
+		t.Fatalf("relink: %v", err)
+	}
+	if err := cfg.WriteTemplatesConfig(); err != nil {
+		t.Fatalf("write config again: %v", err)
+	}
+
+	data, err := os.ReadFile(cfg.getTemplatesConfigFilePath())
+	if err != nil {
+		t.Fatalf("read state: %v", err)
+	}
+
+	var state templatesState
+	if err := json.Unmarshal(data, &state); err != nil {
+		t.Fatalf("decode state: %v", err)
+	}
+	if got, want := state.TemplatesDirectoryCanonical, CanonicalTemplatesPath(first); got != want {
+		t.Fatalf("recorded root = %q, want the root the version belongs to %q", got, want)
+	}
+}
+
+// TestSetTemplatesVersionRecordsTheInstalledRoot covers the other half of the
+// same rule: an install writes to the templates path as it resolves now, so the
+// version it records belongs to that root, even when the symlink was retargeted
+// since the previous install.
+func TestSetTemplatesVersionRecordsTheInstalledRoot(t *testing.T) {
+	root := t.TempDir()
+	first := filepath.Join(root, "first")
+	second := filepath.Join(root, "second")
+	for _, dir := range []string{first, second} {
+		if err := os.MkdirAll(dir, 0o700); err != nil {
+			t.Fatalf("create %s: %v", dir, err)
+		}
+	}
+
+	link := filepath.Join(root, "templates")
+	if err := os.Symlink(first, link); err != nil {
+		t.Skipf("symlink: %v", err)
+	}
+
+	cfg := &Config{stateDir: root, configDir: root}
+	cfg.setTemplatesDir(link)
+	if err := cfg.SetTemplatesVersion("v1"); err != nil {
+		t.Fatalf("set version: %v", err)
+	}
+
+	if err := os.Remove(link); err != nil {
+		t.Fatalf("remove link: %v", err)
+	}
+	if err := os.Symlink(second, link); err != nil {
+		t.Fatalf("relink: %v", err)
+	}
+	if err := cfg.SetTemplatesVersion("v2"); err != nil {
+		t.Fatalf("set version after retarget: %v", err)
+	}
+
+	data, err := os.ReadFile(cfg.getTemplatesConfigFilePath())
+	if err != nil {
+		t.Fatalf("read state: %v", err)
+	}
+
+	var state templatesState
+	if err := json.Unmarshal(data, &state); err != nil {
+		t.Fatalf("decode state: %v", err)
+	}
+	if got, want := state.TemplatesDirectoryCanonical, CanonicalTemplatesPath(second); got != want {
+		t.Fatalf("recorded root = %q, want the root the install wrote into %q", got, want)
+	}
+}
+
+// TestSetTemplatesVersionRestoresTheRootWhenTheWriteFails covers a failed install
+// commit after a retarget: the version stays the one installed for the previous
+// root, so the recorded root has to go back with it rather than stay on the
+// target the link now points at.
+func TestSetTemplatesVersionRestoresTheRootWhenTheWriteFails(t *testing.T) {
+	root := t.TempDir()
+	first := filepath.Join(root, "first")
+	second := filepath.Join(root, "second")
+	for _, dir := range []string{first, second} {
+		if err := os.MkdirAll(dir, 0o700); err != nil {
+			t.Fatalf("create %s: %v", dir, err)
+		}
+	}
+
+	link := filepath.Join(root, "templates")
+	if err := os.Symlink(first, link); err != nil {
+		t.Skipf("symlink: %v", err)
+	}
+
+	cfg := &Config{stateDir: root, configDir: root}
+	cfg.setTemplatesDir(link)
+	if err := cfg.SetTemplatesVersion("v1"); err != nil {
+		t.Fatalf("set version: %v", err)
+	}
+	recorded := cfg.templatesDirCanonical
+
+	if err := os.Remove(link); err != nil {
+		t.Fatalf("remove link: %v", err)
+	}
+	if err := os.Symlink(second, link); err != nil {
+		t.Fatalf("relink: %v", err)
+	}
+
+	// A directory where the state file belongs makes the replace fail, which is
+	// how a commit that cannot persist looks to the caller.
+	statePath := cfg.getTemplatesConfigFilePath()
+	if err := os.Remove(statePath); err != nil {
+		t.Fatalf("remove s
```

**File**: `pkg/catalog/config/template.go` (modified, +7/-3)
```diff
@@ -217,16 +217,20 @@ func GetNucleiTemplatesIndex() (map[string]string, error) {
 
 	ignoreDirs := DefaultConfig.GetAllCustomTemplateDirs()
 
+	// The walk runs on the root the catalog opens: a symlink retargeted since the
+	// root was configured would otherwise leave the walk reading the old target.
+	root := DefaultConfig.GetTemplateDir()
+
 	// empty index if templates are not installed
-	if !fileutil.FolderExists(DefaultConfig.TemplatesDirectory) {
+	if !fileutil.FolderExists(root) {
 		return index, nil
 	}
-	err := filepath.WalkDir(DefaultConfig.TemplatesDirectory, func(path string, d os.DirEntry, err error) error {
+	err := filepath.WalkDir(root, func(path string, d os.DirEntry, err error) error {
 		if err != nil {
 			DefaultConfig.Logger.Verbose().Msgf("failed to walk path=%v err=%v", path, err)
 			return nil
 		}
-		if d.IsDir() || !IsTemplateWithRoot(path, DefaultConfig.TemplatesDirectory) || filepathutil.IsPathWithinAnyDirectory(path, ignoreDirs...) {
+		if d.IsDir() || !IsTemplateWithRoot(path, root) || filepathutil.IsPathWithinAnyDirectory(path, ignoreDirs...) {
 			return nil
 		}
 		// Normalize path for consistent comparison (handles Windows path issues)
```

**File**: `pkg/catalog/config/templates_path.go` (modified, +61/-2)
```diff
@@ -17,10 +17,11 @@ func CanonicalTemplatesPath(path string) string {
 }
 
 func resolveTemplatesPath(path string, seen map[string]struct{}) string {
-	abs, err := filepath.Abs(path)
+	abs, err := absoluteTemplatesPath(path)
 	if err != nil {
-		abs = filepath.Clean(path)
+		abs = path
 	}
+	abs = resolveComponents(abs)
 	if _, ok := seen[abs]; ok {
 		return abs
 	}
@@ -60,3 +61,61 @@ func resolveTemplatesPath(path string, seen map[string]struct{}) string {
 		dir = parent
 	}
 }
+
+// absoluteTemplatesPath returns path as an absolute path with its . and ..
+// components left in place. filepath.Abs cleans them, and a .. that follows a
+// symlink has to be collapsed after the symlink is resolved.
+func absoluteTemplatesPath(path string) (string, error) {
+	if filepath.IsAbs(path) {
+		return path, nil
+	}
+
+	wd, err := os.Getwd()
+	if err != nil {
+		return "", err
+	}
+
+	return wd + string(filepath.Separator) + path, nil
+}
+
+// resolveComponents resolves the symlinks in an absolute path as it walks it, so
+// a .. collapses the directory it really names. With R/a/jump pointing at
+// R/b/deep, R/a/jump/../x is R/b/x: the kernel follows jump before the .., and a
+// comparison that cleaned the path first would read R/a/x and treat two
+// different directories as the same root.
+func resolveComponents(abs string) string {
+	// A path may be written with forward slashes on Windows; the components are
+	// split on the separator of the running system.
+	abs = filepath.FromSlash(abs)
+	volume := filepath.VolumeName(abs)
+	current := volume + string(filepath.Separator)
+	rest := strings.TrimPrefix(abs[len(volume):], string(filepath.Separator))
+
+	for _, part := range strings.Split(rest, string(filepath.Separator)) {
+		switch part {
+		case "", ".":
+			continue
+		case "..":
+			if parent := filepath.Dir(current); parent != current {
+				current = parent
+			}
+
+			continue
+		}
+
+		next := filepath.Join(current, part)
+		// Only a component that is a symlink has to be resolved: EvalSymlinks
+		// walks the whole path it is given, and doing that for every component
+		// walks the root once per level.
+		if info, err := os.Lstat(next); err == nil && info.Mode()&os.ModeSymlink != 0 {
+			if resolved, err := filepath.EvalSymlinks(next); err == nil {
+				current = resolved
+
+				continue
+			}
+		}
+		current = next
+	}
+
+	return current
+}
```

**File**: `pkg/installer/template.go` (modified, +13/-13)
```diff
@@ -101,13 +101,13 @@ func (t *TemplateManager) latestRelease() (templateRelease, error) {
 // FreshInstallIfNotExists installs templates if they are not already installed
 // if templates directory already exists, it does nothing
 func (t *TemplateManager) FreshInstallIfNotExists() error {
-	if fileutil.FolderExists(config.DefaultConfig.TemplatesDirectory) {
+	if fileutil.FolderExists(config.DefaultConfig.GetTemplateDir()) {
 		return nil
 	}
 
 	gologger.Info().Msgf("nuclei-templates are not installed, installing...")
-	if err := t.installTemplatesAt(config.DefaultConfig.TemplatesDirectory); err != nil {
-		return errkit.Wrapf(err, "failed to install templates at %s", config.DefaultConfig.TemplatesDirectory)
+	if err := t.installTemplatesAt(config.DefaultConfig.GetTemplateDir()); err != nil {
+		return errkit.Wrapf(err, "failed to install templates at %s", config.DefaultConfig.GetTemplateDir())
 	}
 
 	if t.CustomTemplates != nil {
@@ -119,19 +119,19 @@ func (t *TemplateManager) FreshInstallIfNotExists() error {
 
 // UpdateIfOutdated updates templates if they are outdated
 func (t *TemplateManager) UpdateIfOutdated() error {
-	return withTemplatesUpdateLock(config.DefaultConfig.TemplatesDirectory, t.updateIfOutdatedLocked)
+	return withTemplatesUpdateLock(config.DefaultConfig.GetTemplateDir(), t.updateIfOutdatedLocked)
 }
 
 // updateIfOutdatedLocked installs or updates the templates when they are
 // outdated. It must be called while holding the templates update lock.
 func (t *TemplateManager) updateIfOutdatedLocked() error {
 	// if the templates folder does not exist, it's a fresh installation and do not update
-	if !fileutil.FolderExists(config.DefaultConfig.TemplatesDirectory) {
+	if !fileutil.FolderExists(config.DefaultConfig.GetTemplateDir()) {
 		return t.FreshInstallIfNotExists()
 	}
 
-	if err := recoverTemplateOwnership(config.DefaultConfig.TemplatesDirectory); err != nil {
-		return errkit.Wrapf(err, "failed to recover template ownership at %s", config.DefaultConfig.TemplatesDirectory)
+	if err := recoverTemplateOwnership(config.DefaultConfig.GetTemplateDir()); err != nil {
+		return errkit.Wrapf(err, "failed to recover template ownership at %s", config.DefaultConfig.GetTemplateDir())
 	}
 
 	// the version in memory predates the lock; a process that held it before
@@ -146,7 +146,7 @@ func (t *TemplateManager) updateIfOutdatedLocked() error {
 			return err
 		}
 		if needsUpdate {
-			return t.updateTemplatesAt(config.DefaultConfig.TemplatesDirectory)
+			return t.updateTemplatesAt(config.DefaultConfig.GetTemplateDir())
 		}
 		return nil
 	}
@@ -172,7 +172,7 @@ func (t *TemplateManager) updateIfOutdatedLocked() error {
 	}
 
 	if needsUpdate {
-		return t.updateTemplatesAt(config.DefaultConfig.TemplatesDirectory)
+		return t.updateTemplatesAt(config.DefaultConfig.GetTemplateDir())
 	}
 	return nil
 }
@@ -236,7 +236,7 @@ func commitTemplateVersion(cfg *config.Config, version string) error {
 }
 
 func (t *TemplateManager) finalizeTemplateRelease(cfg *config.Config, writtenOutputs map[string]string, version string) (map[string]string, error) {
-	dir := cfg.TemplatesDirectory
+	dir := cfg.GetTemplateDir()
 
 	var finalizationErr error
 
@@ -262,7 +262,7 @@ func (t *TemplateManager) finalizeTemplateRelease(cfg *config.Config, writtenOut
 
 func (t *TemplateManager) finalizeTemplateWrite(cfg *config.Config, writtenOutputs map[string]string, version string, writeErr error) (map[string]string, error) {
 	if writeErr != nil {
-		if ownershipErr := recordPartialTemplateOwnership(cfg.TemplatesDirectory, writtenOutputs); ownershipErr != nil {
+		if ownershipErr := recordPartialTemplateOwnership(cfg.GetTemplateDir(), writtenOutputs); ownershipErr != nil {
 			writeErr = errors.Join(writeErr, fmt.Errorf("record ownership for partially written templates: %w", ownershipErr))
 		}
 
@@ -517,7 +517,7 @@ func (t *TemplateManager) summarizeChanges(old, new map[string]string) *template
 func (t *TemplateManager) getTemplateOutputLocation(templateDir, uri string, f fs.FileInfo) (string, string) {
 	// overwrite .nuclei-ignore every time nuclei-templates are downloaded
 	if f.Name() == config.NucleiIgnoreFileName {
-		return config.DefaultConfig.TemplatesDirectory, config.DefaultConfig.GetActiveIgnoreFilePath()
+		return config.DefaultConfig.GetTemplateDir(), config.DefaultConfig.GetActiveIgnoreFilePath()
 	}
 
 	// skip all meta files
@@ -813,7 +813,7 @@ func (w *templateOutputWriter) write(writePath string, contents []byte, mode fs.
 
 // regenerateTemplateMetadata rebuilds the index and checksums from the finalized on-disk tree.
 func (t *TemplateManager) regenerateTemplateMetadata(cfg *config.Config) (map[string]string, error) {
-	dir := cfg.TemplatesDirectory
+	dir := cfg.GetTemplateDir()
 
 	// Purge empty directories before rebuilding metadata.
 	PurgeEmptyDirectories(dir)
```

---

### Incident Patch 2: `344004b8` (2026-12-18)
**Commit Message**: fix(config): encode the templates index with encoding/csv and rebuild a broken one (#8796)

**File**: `pkg/catalog/config/fifo_unix_test.go` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+//go:build !windows
+
+package config
+
+import "syscall"
+
+func mkFifo(path string) error {
+	return syscall.Mkfifo(path, 0o600)
+}
```

**File**: `pkg/catalog/config/fifo_windows_test.go` (added, +9/-0)
```diff
@@ -0,0 +1,9 @@
+//go:build windows
+
+package config
+
+import "errors"
+
+func mkFifo(path string) error {
+	return errors.New("named pipes are not supported on Windows")
+}
```

**File**: `pkg/catalog/config/nucleiconfig.go` (modified, +54/-5)
```diff
@@ -2,6 +2,7 @@ package config
 
 import (
 	"bytes"
+	"encoding/csv"
 	"errors"
 	"os"
 	"path/filepath"
@@ -169,12 +170,25 @@ func (c *Config) templatesRoot() string {
 	c.m.Lock()
 	defer c.m.Unlock()
 
+	return c.templatesRootLocked()
+}
+
+// templatesRootLocked returns the configured root while c.m is held.
+func (c *Config) templatesRootLocked() string {
 	return c.TemplatesDirectory
 }
 
 // GetTemplateDir returns the nuclei templates directory absolute path
 func (c *Config) GetTemplateDir() string {
-	root := c.templatesRoot()
+	return resolveTemplateDir(c.templatesRoot())
+}
+
+// getTemplateDirLocked resolves the templates directory while c.m is held.
+func (c *Config) getTemplateDirLocked() string {
+	return resolveTemplateDir(c.templatesRootLocked())
+}
+
+func resolveTemplateDir(root string) string {
 	if strings.TrimSpace(root) == "" {
 		val, _ := filepath.Abs(root)
 
@@ -273,6 +287,11 @@ func (c *Config) GetTemplateIndexFilePath() string {
 	return filepath.Join(c.GetTemplateDir(), NucleiTemplatesIndexFileName)
 }
 
+// getTemplateIndexFilePathLocked returns the index path while c.m is held.
+func (c *Config) getTemplateIndexFilePathLocked() string {
+	return filepath.Join(c.getTemplateDirLocked(), NucleiTemplatesIndexFileName)
+}
+
 // GetChecksumFilePath returns checksum file path of nuclei templates
 func (c *Config) GetChecksumFilePath() string {
 	return filepath.Join(c.GetTemplateDir(), NucleiTemplatesCheckSumFileName)
@@ -430,17 +449,47 @@ func (c *Config) SetTemplatesVersion(version string) error {
 	return nil
 }
 
-// WriteTemplatesIndex writes the nuclei templates index file
+// WriteTemplatesIndex writes the nuclei templates index file.
+//
+// The index is CSV: GetNucleiTemplatesIndex reads it back with encoding/csv, so
+// it is written with the same package. A template id or path holding a comma or
+// a quote is then quoted and escaped instead of splitting the record, which a
+// hand-built line does for every templates root whose name contains one.
+//
+// The file is replaced atomically because another nuclei process may read the
+// index while this one rewrites it, and a half-written file sends that process
+// back to walking the whole templates tree.
 func (c *Config) WriteTemplatesIndex(index map[string]string) error {
-	indexFile := c.GetTemplateIndexFilePath()
+	c.m.Lock()
+	defer c.m.Unlock()
+
+	return c.writeTemplatesIndexLocked(index)
+}
+
+// writeTemplatesIndexLocked writes the index while c.m is held.
+func (c *Config) writeTemplatesIndexLocked(index map[string]string) error {
+	indexFile := c.getTemplateIndexFilePathLocked()
 
 	var buff bytes.Buffer
 
+	writer := csv.NewWriter(&buff)
 	for k, v := range index {
-		_, _ = buff.WriteString(k + "," + v + "\n")
+		if err := writer.Write([]string{k, v}); err != nil {
+			return errkit.Newf("encode templates index entry %q: %v", k, err)
+		}
 	}
 
-	return os.WriteFile(indexFile, buff.Bytes(), 0600)
+	writer.Flush()
+
+	if err := writer.Error(); err != nil {
+		return errkit.Newf("encode templates index %q: %v", indexFile, err)
+	}
+
+	if err := atomicWriteFile(indexFile, buff.Bytes(), 0o600); err != nil {
+		return errkit.Newf("write templates index %q: %v", indexFile, err)
+	}
+
+	return nil
 }
 
 // createConfigDirIfNotExists creates the nuclei config directory if not exists
```

**File**: `pkg/catalog/config/nucleiconfig_replace_windows.go` (modified, +31/-2)
```diff
@@ -10,6 +10,24 @@ import (
 
 var replaceFile = windows.NewLazySystemDLL("kernel32.dll").NewProc("ReplaceFileW")
 
+// replaceConfigFileInPlace copies the temporary file over the target for when
+// another process holds the target open without delete sharing. The base wrote
+// the file in place, so this keeps that case working while the atomic replace
+// covers readers that allow it.
+func replaceConfigFileInPlace(temporaryPath, configFilePath string) error {
+	contents, err := os.ReadFile(temporaryPath)
+	if err != nil {
+		return err
+	}
+
+	info, err := os.Stat(temporaryPath)
+	if err != nil {
+		return err
+	}
+
+	return os.WriteFile(configFilePath, contents, info.Mode().Perm())
+}
+
 func replaceTemplatesConfigFile(temporaryPath, configFilePath string) error {
 	temporary, err := windows.UTF16PtrFromString(temporaryPath)
 	if err != nil {
@@ -21,12 +39,20 @@ func replaceTemplatesConfigFile(temporaryPath, configFilePath string) error {
 		return err
 	}
 
+	moveFile := func() error {
+		err := windows.MoveFileEx(temporary, target, windows.MOVEFILE_WRITE_THROUGH)
+		if err != nil && errors.Is(err, windows.ERROR_SHARING_VIOLATION) {
+			return replaceConfigFileInPlace(temporaryPath, configFilePath)
+		}
+		return err
+	}
+
 	if _, err := os.Lstat(configFilePath); err != nil {
 		if !os.IsNotExist(err) {
 			return err
 		}
 
-		return windows.MoveFileEx(temporary, target, windows.MOVEFILE_WRITE_THROUGH)
+		return moveFile()
 	}
 
 	replaced, _, callErr := replaceFile.Call(
@@ -41,7 +67,10 @@ func replaceTemplatesConfigFile(temporaryPath, configFilePath string) error {
 		return nil
 	}
 	if errors.Is(callErr, windows.ERROR_FILE_NOT_FOUND) {
-		return windows.MoveFileEx(temporary, target, windows.MOVEFILE_WRITE_THROUGH)
+		return moveFile()
+	}
+	if errors.Is(callErr, windows.ERROR_SHARING_VIOLATION) {
+		return replaceConfigFileInPlace(temporaryPath, configFilePath)
 	}
 
 	return callErr
```

**File**: `pkg/catalog/config/nucleiconfig_replace_windows_test.go` (modified, +30/-0)
```diff
@@ -6,6 +6,36 @@ import (
 	"testing"
 )
 
+func TestReplaceTemplatesConfigFileWhileTargetIsOpen(t *testing.T) {
+	directory := t.TempDir()
+	target := filepath.Join(directory, "config.json")
+	if err := os.WriteFile(target, []byte("previous"), 0o600); err != nil {
+		t.Fatal(err)
+	}
+
+	reader, err := os.Open(target)
+	if err != nil {
+		t.Fatal(err)
+	}
+	defer func() { _ = reader.Close() }()
+
+	temporary := filepath.Join(directory, "config.tmp")
+	if err := os.WriteFile(temporary, []byte("current"), 0o600); err != nil {
+		t.Fatal(err)
+	}
+
+	if err := replaceTemplatesConfigFile(temporary, target); err != nil {
+		t.Fatal(err)
+	}
+	contents, err := os.ReadFile(target)
+	if err != nil {
+		t.Fatal(err)
+	}
+	if string(contents) != "current" {
+		t.Fatalf("expected replacement contents, got %q", contents)
+	}
+}
+
 func TestReplaceTemplatesConfigFile(t *testing.T) {
 	for _, targetExists := range []bool{false, true} {
 		name := "creates"
```

**File**: `pkg/catalog/config/template.go` (modified, +88/-26)
```diff
@@ -2,6 +2,7 @@ package config
 
 import (
 	"encoding/csv"
+	"fmt"
 	"io"
 	"net/url"
 	"os"
@@ -184,65 +185,126 @@ func getTemplateID(filePath string) (string, error) {
 	return GetTemplateIDFromReader(file, filePath)
 }
 
+// readTemplatesIndexFile parses the index written by WriteTemplatesIndex.
+//
+// A record must hold exactly a template id and a template path. A record with
+// more fields comes from a file this package did not write, and its second
+// field is a truncated path, so the reader rejects the file and the caller
+// rebuilds the index instead of dropping entries in silence.
+func readTemplatesIndexFile(indexFile string) (map[string]string, error) {
+	file, err := os.Open(indexFile)
+	if err != nil {
+		return nil, err
+	}
+	defer func() {
+		_ = file.Close()
+	}()
+
+	reader := csv.NewReader(file)
+	// The reader enforces the shape, so a record that is not exactly an id and
+	// a path fails the parse with its line number instead of being dropped.
+	reader.FieldsPerRecord = 2
+	records, err := reader.ReadAll()
+	if err != nil {
+		return nil, err
+	}
+	if len(records) == 0 {
+		return nil, fmt.Errorf("index file %q is empty", indexFile)
+	}
+
+	index := make(map[string]string, len(records))
+	for _, record := range records {
+		// Normalize path for consistent comparison (handles Windows path issues)
+		normalizedPath := filepath.Clean(record[1])
+		// Validate that the file actually exists (prevents stale entries from deleted files on Windows)
+		if fileutil.FileExists(normalizedPath) {
+			index[record[0]] = normalizedPath
+			continue
+		}
+		// A record that names a path the disk does not have means this cache is
+		// out of date, or that its path did not survive the round trip. Either
+		// way the caller has to rebuild: handing back the rest would answer for
+		// an index this file no longer describes.
+		return nil, fmt.Errorf("index record %q names a path that is not on disk: %q", record[0], normalizedPath)
+	}
+
+	return index, nil
+}
+
 // GetTemplatesIndexFile returns map[template-id]: template-file-path
 func GetNucleiTemplatesIndex() (map[string]string, error) {
-	indexFile := DefaultConfig.GetTemplateIndexFilePath()
-	index := map[string]string{}
+	DefaultConfig.m.Lock()
+	defer DefaultConfig.m.Unlock()
+
+	indexFile := DefaultConfig.getTemplateIndexFilePathLocked()
+	malformed := false
 	if fileutil.FileExists(indexFile) {
-		f, err := os.Open(indexFile)
+		index, err := readTemplatesIndexFile(indexFile)
 		if err == nil {
-			csvReader := csv.NewReader(f)
-			records, err := csvReader.ReadAll()
-			if err == nil {
-				for _, v := range records {
-					if len(v) >= 2 {
-						templateID := v[0]
-						templatePath := v[1]
-						// Normalize path for consistent comparison (handles Windows path issues)
-						normalizedPath := filepath.Clean(templatePath)
-						// Validate that the file actually exists (prevents stale entries from deleted files on Windows)
-						if fileutil.FileExists(normalizedPath) {
-							index[templateID] = normalizedPath
-						}
-					}
-				}
-				// Close file handle before returning
-				_ = f.Close()
-				return index, nil
-			}
-			_ = f.Close()
+			return index, nil
 		}
-		DefaultConfig.Logger.Error().Msgf("failed to read index file creating new one: %v", err)
+
+		// The index is derived data, so a file this reader cannot trust is
+		// rebuilt from the templates on disk rather than used in part.
+		malformed = true
+		DefaultConfig.Logger.Error().Msgf("failed to read index file %q, rebuilding it: %v", indexFile, err)
 	}
 
+	index := map[string]string{}
+
 	ignoreDirs := DefaultConfig.GetAllCustomTemplateDirs()
 
 	// The walk runs on the root the catalog opens: a symlink retargeted since the
 	// root was configured would otherwise leave the walk reading the old target.
-	root := DefaultConfig.GetTemplateDir()
+	root := DefaultConfig.getTemplateDirLocked()
 
 	// empty index if templates are not installed
 	if !fileutil.FolderExists(root) {
 		return index, nil
 	}
+	skipped := false
 	err := filepath.WalkDir(root, func(path string, d os.DirEntry, err error) error {
 		if err != nil {
+			skipped = true
 			DefaultConfig.Logger.Verbose().Msgf("failed to walk path=%v err=%v", path, err)
 			return nil
 		}
 		if d.IsDir() || !IsTemplateWithRoot(path, root) || filepathutil.IsPathWithinAnyDirectory(path, ignoreDirs...) {
 			return nil
 		}
+		// Only a regular file can be a template. Reading a named pipe or a device
+		// blocks until someone opens the other end, and the config lock is held
+		// for this walk, so the walk must not open one. Stat does not open.
+		info, statErr := os.Stat(path)
+		if statErr != nil {
+			skipped = true
+			DefaultConfig.Logger.Verbose().Msgf("failed to stat template path=%v err=%v", path, statErr)
+			return nil
+		}
+		if !info.Mode().IsRegular() {
+			return nil
+		}
 		// Normalize path for consistent comparison (handles Windows path issues)
 		normalizedPath := filepath.Clean(path)
 		// get templa
```

**File**: `pkg/catalog/config/template_test.go` (modified, +373/-0)
```diff
@@ -4,6 +4,7 @@ import (
 	"os"
 	"path/filepath"
 	"testing"
+	"time"
 
 	osutils "github.com/projectdiscovery/utils/os"
 	"github.com/stretchr/testify/require"
@@ -204,3 +205,375 @@ func TestURLClassificationAndFormatAgree(t *testing.T) {
 		})
 	}
 }
+
+// TestWriteTemplatesIndexRoundTripsPaths pins the index writer to the format
+// its reader uses: GetNucleiTemplatesIndex parses .templates-index with
+// encoding/csv. Concatenating id and path by hand writes a record a csv reader
+// cannot read back whenever the path holds a comma or a quote, which are both
+// legal in a directory name.
+func TestWriteTemplatesIndexRoundTripsPaths(t *testing.T) {
+	tests := []struct {
+		name          string
+		dirName       string
+		skipOnWindows bool
+	}{
+		{name: "comma in templates root", dirName: "templates, backup"},
+		// A double quote is not a legal character in a Windows file name, so the
+		// case cannot be constructed there at all. The comma above is legal on
+		// every platform and carries the same escaping requirement.
+		{name: "quote in templates root", dirName: `templates "backup"`, skipOnWindows: true},
+	}
+
+	for _, test := range tests {
+		t.Run(test.name, func(t *testing.T) {
+			if test.skipOnWindows && osutils.IsWindows() {
+				t.Skip("a double quote is not a legal character in a Windows file name")
+			}
+
+			root := filepath.Join(t.TempDir(), test.dirName)
+			if err := os.MkdirAll(filepath.Join(root, "http"), 0o755); err != nil {
+				t.Fatalf("create templates root: %v", err)
+			}
+
+			index := map[string]string{
+				"indexed-template": filepath.Join(root, "http", "indexed.yaml"),
+				"other-template":   filepath.Join(root, "http", "other.yaml"),
+			}
+			// The reader keeps only the entries whose file exists, so the
+			// templates the index names have to be there.
+			for id, path := range index {
+				if err := os.WriteFile(path, []byte("id: "+id+"\n"), 0o600); err != nil {
+					t.Fatalf("write template %s: %v", path, err)
+				}
+			}
+
+			cfg := &Config{}
+			cfg.SetTemplatesDir(root)
+			if err := cfg.WriteTemplatesIndex(index); err != nil {
+				t.Fatalf("write templates index: %v", err)
+			}
+
+			// Read it back through the reader the writer is paired with, so a
+			// change to either side's settings shows up here instead of in the
+			// index a scan builds from.
+			got, err := readTemplatesIndexFile(cfg.GetTemplateIndexFilePath())
+			if err != nil {
+				t.Fatalf("read templates index: %v", err)
+			}
+			require.Equal(t, index, got)
+		})
+	}
+}
+
+// TestGetNucleiTemplatesIndexRebuildsMalformedIndex covers the read side of the
+// same file. A record that carries a third field is not the shape this package
+// writes, and a file whose records are uniformly malformed still parses, so
+// every entry would be dropped in silence: field two is a truncated path that
+// does not exist. The index is derived data, so it is rebuilt from the
+// templates on disk instead.
+func TestGetNucleiTemplatesIndexRebuildsMalformedIndex(t *testing.T) {
+	tmpDir := t.TempDir()
+	cfgDir := t.TempDir()
+
+	oldConfigDir := DefaultConfig.GetConfigDir()
+	oldTemplatesDir := DefaultConfig.TemplatesDirectory
+	DefaultConfig.SetConfigDir(cfgDir)
+	DefaultConfig.SetTemplatesDir(tmpDir)
+	t.Cleanup(func() {
+		DefaultConfig.SetConfigDir(oldConfigDir)
+		DefaultConfig.SetTemplatesDir(oldTemplatesDir)
+	})
+
+	templatePath := filepath.Join(tmpDir, "http", "indexed.yaml")
+	require.NoError(t, os.MkdirAll(filepath.Dir(templatePath), 0o755))
+	require.NoError(t, os.WriteFile(templatePath, []byte(`id: indexed-template
+info:
+  name: Indexed Template
+  author: test
+  severity: info`), 0644))
+
+	// What WriteTemplatesIndex produced for a root named "templates, backup".
+	malformed := "indexed-template," + filepath.Join(tmpDir, "templates") + ", backup/http/indexed.yaml\n"
+	require.NoError(t, os.WriteFile(DefaultConfig.GetTemplateIndexFilePath(), []byte(malformed), 0o600))
+
+	index, err := GetNucleiTemplatesIndex()
+	require.NoError(t, err)
+	require.Equal(t, map[string]string{"indexed-template": templatePath}, index)
+
+	rebuilt, err := readTemplatesIndexFile(DefaultConfig.GetTemplateIndexFilePath())
+	require.NoError(t, err)
+	require.Equal(t, index, rebuilt)
+}
+
+func TestGetNucleiTemplatesIndexRebuildsEmptyIndex(t *testing.T) {
+	tmpDir := t.TempDir()
+	cfgDir := t.TempDir()
+
+	oldConfigDir := DefaultConfig.GetConfigDir()
+	oldTemplatesDir := DefaultConfig.TemplatesDirectory
+	DefaultConfig.SetConfigDir(cfgDir)
+	DefaultConfig.SetTemplatesDir(tmpDir)
+	t.Cleanup(func() {
+		DefaultConfig.SetConfigDir(oldConfigDir)
+		DefaultConfig.SetTemplatesDir(oldTemplatesDir)
+	})
+
+	templatePath := filepath.Join(tmpDir, "http", "indexed.yaml")
+	require.NoError(t, os.MkdirAll(filepath.Dir(templatePath), 0o755))
+	require.NoError(t, os.WriteFile(templatePath, []byte("id: indexed-template\n"), 0o644))
+	require.NoError(t, os.WriteFile(DefaultConfig.GetTemplateIndexFilePath(), nil, 0o600))
+
+	index
```

**File**: `pkg/installer/template.go` (modified, +103/-10)
```diff
@@ -5,6 +5,7 @@ import (
 	"context"
 	"crypto/md5"
 	"crypto/rand"
+	"encoding/csv"
 	"errors"
 	"fmt"
 	"io"
@@ -871,18 +872,78 @@ func (t *TemplateManager) getChecksumFromDir(dir string) (map[string]string, err
 		if err == nil {
 			allChecksums := make(map[string]string)
 			checksumStr := string(checksums)
+			trimmed := strings.TrimSpace(checksumStr)
+			if trimmed == "" {
+				return t.calculateChecksumMap(dir)
+			}
+			// A quote means the writer wrote CSV, and a file cut inside a quoted
+			// path can still end with a ';', so this is decided before the
+			// trailing semicolon says anything. Anything a quoted file cannot
+			// parse is recomputed rather than read as legacy content.
+			if strings.Contains(checksumStr, "\"") {
+				reader := csv.NewReader(strings.NewReader(checksumStr))
+				reader.FieldsPerRecord = 2
+				records, err := reader.ReadAll()
+				if err != nil {
+					return t.calculateChecksumMap(dir)
+				}
+				for _, record := range records {
+					if !isLowerHex(record[1], 32) {
+						return t.calculateChecksumMap(dir)
+					}
+					allChecksums[record[0]] = record[1]
+				}
+				return allChecksums, nil
+			}
+			// Unquoted content may still be CSV, written for a path that holds
+			// only a ';', so it is tried as CSV unless the final ';' marks it as
+			// a legacy file. A file that lost its final ';' may have had its last
+			// record cut short, so only complete records are kept; content with no
+			// separator at all is a single cut record.
+			truncated := !strings.HasSuffix(trimmed, ";")
+			if truncated {
+				reader := csv.NewReader(strings.NewReader(checksumStr))
+				reader.FieldsPerRecord = 2
+				records, err := reader.ReadAll()
+				if err == nil {
+					for _, record := range records {
+						if !isLowerHex(record[1], 32) {
+							return t.calculateChecksumMap(dir)
+						}
+						allChecksums[record[0]] = record[1]
+					}
+					return allChecksums, nil
+				}
+				if !strings.Contains(checksumStr, ";") {
+					return t.calculateChecksumMap(dir)
+				}
+			}
 			for v := range strings.SplitSeq(checksumStr, ";") {
 				v = strings.TrimSpace(v)
-				// Strict two-field parse: paths may contain commas (Cut would parse wrong).
-				tmparr := strings.Split(v, ",")
-				if len(tmparr) != 2 {
+				// Paths may contain commas, so the last comma separates the
+				// path from the md5.
+				if v == "" {
 					continue
 				}
+				idx := strings.LastIndex(v, ",")
+				// A record with no comma, or with a hash that runs into a
+				// newline, is a CSV file cut inside a path rather than legacy
+				// content, so the whole file is recomputed.
+				if idx < 0 || strings.ContainsAny(v[idx+1:], "\r\n") {
+					return t.calculateChecksumMap(dir)
+				}
+				// A record whose hash is cut short is a truncated write, not
+				// legacy content, and the rest of the file cannot be trusted.
+				if truncated && !isLowerHex(v[idx+1:], 32) {
+					return t.calculateChecksumMap(dir)
+				}
 
-				allChecksums[tmparr[0]] = tmparr[1]
+				allChecksums[v[:idx]] = v[idx+1:]
 			}
 
-			return allChecksums, nil
+			if len(allChecksums) > 0 {
+				return allChecksums, nil
+			}
 		}
 	}
 
@@ -903,11 +964,34 @@ func (t *TemplateManager) writeChecksumFileInDir(dir string) error {
 func writeChecksumMap(cfg *config.Config, checksumMap map[string]string) error {
 	var buff bytes.Buffer
 
-	for k, v := range checksumMap {
-		buff.WriteString(k)
-		buff.WriteString(",")
-		buff.WriteString(v)
-		buff.WriteString(";")
+	// The legacy format holds a comma in a path, because the last comma is the
+	// one before the hash, and it holds a CRLF, which a quoted CSV field would
+	// turn into a single newline. Only a semicolon or a quote needs CSV.
+	useCSV := false
+	for k := range checksumMap {
+		if strings.ContainsAny(k, ";\"") {
+			useCSV = true
+			break
+		}
+	}
+	if useCSV {
+		writer := csv.NewWriter(&buff)
+		for k, v := range checksumMap {
+			if err := writer.Write([]string{k, v}); err != nil {
+				return err
+			}
+		}
+		writer.Flush()
+		if err := writer.Error(); err != nil {
+			return err
+		}
+	} else {
+		for k, v := range checksumMap {
+			buff.WriteString(k)
+			buff.WriteString(",")
+			buff.WriteString(v)
+			buff.WriteString(";")
+		}
 	}
 
 	return os.WriteFile(cfg.GetChecksumFilePath(), buff.Bytes(), checkSumFilePerm)
@@ -965,6 +1049,15 @@ func (t *TemplateManager) calculateChecksumMap(dir string) (map[string]string, e
 
 		// current implementations calculates checksums of all files (including .yaml,.txt,.md,.json etc)
 		if !d.IsDir() {
+			// Reading a named pipe or a device blocks until the other end is
+			// opened, and this walk runs while an update is in progress.
+			info, statErr := os.Stat(path)
+			if statErr != nil {
+				return statErr
+			}
+			if !info.Mode().IsRegular() {
+				return nil
+			}
 			checksum, err := getChecksum(path)
 			if err != nil {
 				return err
```

---

### Incident Patch 3: `68efb431` (2026-12-18)
**Commit Message**: fix(flow): take one value from a multi-value extract, not all of them (#8828)

**File**: `pkg/protocols/dns/request.go` (modified, +7/-0)
```diff
@@ -48,13 +48,20 @@ func (request *Request) ExecuteWithResults(input *contextargs.Context, metadata,
 	optionVars := generators.BuildPayloadFromOptions(request.options.Options)
 	scope := request.options.NewVariablesScope(vars, metadata, optionVars)
 	request.options.AddTemplateCtxToVariablesScope(input.MetaInput, scope)
+	if request.options.Flow != "" {
+		scope.AddData(metadata)
+		request.options.AddTemplateVariablesToVariablesScope(input.MetaInput, scope)
+	}
 	scope.AddData(request.options.Constants)
 	variablesMap := request.options.Variables.EvaluateScope(scope).Values
 	if request.options.HasTemplateCtx(input.MetaInput) {
 		vars = generators.MergeMaps(vars, metadata, optionVars, request.options.GetTemplateCtx(input.MetaInput).GetAll())
 	} else {
 		vars = generators.MergeMaps(vars, metadata, optionVars)
 	}
+	if request.options.Flow != "" {
+		vars = generators.MergeMaps(vars, metadata)
+	}
 	vars = generators.MergeMaps(vars, variablesMap, request.options.Constants)
 
 	// if request threads matches global payload concurrency we follow it
```

**File**: `pkg/protocols/dns/request_flow_multi_value_test.go` (added, +123/-0)
```diff
@@ -0,0 +1,123 @@
+package dns
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/internal/tests/testutils"
+	"github.com/projectdiscovery/nuclei/v3/pkg/output"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/protocolstate"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/variables"
+	"github.com/projectdiscovery/nuclei/v3/pkg/utils"
+)
+
+type storeDebugWriter struct {
+	*testutils.MockOutputWriter
+	last string
+}
+
+func (w *storeDebugWriter) WriteStoreDebugData(host, templateID, eventType string, data string) {
+	w.last = data
+}
+
+// A flow request queries the first value of a multi-value extract instead of
+// the whole list kept in the template context.
+//
+//nolint:paralleltest // fixtures keep zero-value defaults; the test options are global
+func TestFlowDNSRequestRendersFirstValueOfMultiValueExtract(t *testing.T) {
+	options := testutils.DefaultOptions.Copy()
+	options.SetExecutionID(t.Name())
+	options.StoreResponse = true
+	options.PerHostRateLimit = true
+	testutils.Init(options)
+	t.Cleanup(func() { testutils.Cleanup(options) })
+
+	executerOpts := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{ID: "dns-flow-multi-value"})
+	executerOpts.Flow = "dns();"
+	store := &storeDebugWriter{MockOutputWriter: testutils.NewMockOutputWriter(options.OmitTemplate)}
+	executerOpts.Output = store
+
+	recursion := false
+	request := &Request{
+		ID:          "dns-flow-multi-value",
+		RequestType: DNSRequestTypeHolder{DNSRequestType: A},
+		Class:       "INET",
+		Retries:     1,
+		Recursion:   &recursion,
+		Name:        "{{token}}",
+	}
+	require.NoError(t, request.Compile(executerOpts))
+
+	target := contextargs.NewWithInput(context.Background(), "example.com")
+	executerOpts.GetTemplateCtx(target.MetaInput).Set("token", []string{"alpha", "beta"})
+
+	// Stopping the dialers after compile keeps the request from sending a
+	// packet. The rate limiter rejects it after the request is rendered.
+	protocolstate.Close(options.ExecutionId)
+	err := request.ExecuteWithResults(target, output.InternalEvent{"token": "alpha"}, nil, func(*output.InternalWrappedEvent) {})
+	require.ErrorContains(t, err, "could not take rate limit")
+	require.Contains(t, store.last, ";alpha.")
+	require.NotContains(t, store.last, "beta")
+}
+
+func TestFlowDNSRequestEvaluatesTemplateVariables(t *testing.T) {
+	tests := []struct {
+		name      string
+		value     string
+		extracted string
+		wantName  string
+	}{
+		{name: "request value", value: "{{FQDN}}", wantName: "example.com"},
+		{name: "extracted value", value: "{{extracted}}", extracted: "alpha", wantName: "alpha"},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			options := testutils.DefaultOptions.Copy()
+			options.SetExecutionID(t.Name())
+			options.StoreResponse = true
+			options.PerHostRateLimit = true
+			testutils.Init(options)
+			t.Cleanup(func() { testutils.Cleanup(options) })
+
+			executerOpts := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{ID: "dns-flow-template-vars"})
+			executerOpts.Flow = "dns();"
+			templateVars := variables.Variable{
+				LazyEval:                  true,
+				InsertionOrderedStringMap: *utils.NewEmptyInsertionOrderedStringMap(1),
+			}
+			templateVars.Set("addr", tt.value)
+			executerOpts.Variables = templateVars
+			store := &storeDebugWriter{MockOutputWriter: testutils.NewMockOutputWriter(options.OmitTemplate)}
+			executerOpts.Output = store
+
+			recursion := false
+			request := &Request{
+				ID:          "dns-flow-template-vars",
+				RequestType: DNSRequestTypeHolder{DNSRequestType: A},
+				Class:       "INET",
+				Retries:     1,
+				Recursion:   &recursion,
+				Name:        "{{addr}}",
+			}
+			require.NoError(t, request.Compile(executerOpts))
+
+			target := contextargs.NewWithInput(context.Background(), "example.com")
+			ctx := executerOpts.GetTemplateCtx(target.MetaInput)
+			if tt.extracted != "" {
+				ctx.Set("extracted", tt.extracted)
+			}
+			stale := map[string]interface{}{"addr": tt.value}
+			ctx.Merge(stale)
+			ctx.MergeTemplateVariables(stale)
+			metadata := output.InternalEvent(ctx.GetAll())
+
+			protocolstate.Close(options.ExecutionId)
+			err := request.ExecuteWithResults(target, metadata, nil, func(*output.InternalWrappedEvent) {})
+			require.ErrorContains(t, err, "could not take rate limit")
+			require.Contains(t, store.last, ";"+tt.wantName+".")
+		})
+	}
+}
```

**File**: `pkg/protocols/http/http.go` (modified, +6/-0)
```diff
@@ -356,6 +356,12 @@ func (request *Request) GetID() string {
 	return request.ID
 }
 
+// IteratesAllValues reports whether the request sends one request per value of
+// a value an extractor produced more than once.
+func (request *Request) IteratesAllValues() bool {
+	return request.IterateAll
+}
+
 func (request *Request) isRaw() bool {
 	return len(request.Raw) > 0
 }
```

**File**: `pkg/protocols/javascript/js.go` (modified, +42/-1)
```diff
@@ -6,6 +6,7 @@ import (
 	"fmt"
 	"maps"
 	"net"
+	"reflect"
 	"strings"
 	"sync"
 	"sync/atomic"
@@ -272,6 +273,17 @@ func (request *Request) Compile(options *protocols.ExecutorOptions) error {
 	return nil
 }
 
+func isFirstValueOfList(existing, reduced interface{}) bool {
+	switch values := existing.(type) {
+	case []string:
+		return len(values) > 0 && reflect.DeepEqual(values[0], reduced)
+	case []interface{}:
+		return len(values) > 0 && reflect.DeepEqual(values[0], reduced)
+	default:
+		return false
+	}
+}
+
 // Options returns executer options for http request
 func (r *Request) Options() *protocols.ExecutorOptions {
 	return r.options
@@ -353,6 +365,21 @@ func (request *Request) executeWithResults(port string, target *contextargs.Cont
 	hostnameVariables := protocolutils.GenerateDNSVariables(hostname)
 	scope := request.options.NewVariablesScope(payloadValues, hostnameVariables, request.options.Constants)
 	request.options.AddTemplateCtxToVariablesScope(input.MetaInput, scope)
+	if request.options.Flow != "" {
+		// A flow request receives one value per key, so a template variable that
+		// aliases a multi-value extract resolves to its first value here rather
+		// than to the whole list. The list stays in the template context, which
+		// is what the flow script reads.
+		firstValues := make(map[string]interface{}, len(dynamicValues))
+		for key, value := range dynamicValues {
+			if existing, ok := templateCtx.Get(key); ok && isFirstValueOfList(existing, value) {
+				firstValues[key] = value
+			}
+		}
+		if len(firstValues) > 0 {
+			scope.AddData(firstValues)
+		}
+	}
 
 	var interactshURLs []string
 
@@ -375,7 +402,21 @@ func (request *Request) executeWithResults(port string, target *contextargs.Cont
 	payloadValues = generators.MergeMaps(variablesMap, payloadValues, request.options.Constants, hostnameVariables)
 
 	// export all variables to template context
-	templateCtx.Merge(payloadValues)
+	valuesForTemplateCtx := payloadValues
+	if request.options.Flow != "" {
+		// A flow request receives flattened scalars in dynamicValues while the
+		// template context keeps a multi-value extract as a list for the flow
+		// script. Keep that list in the shared context while the scalar is
+		// still rendered into the request args.
+		valuesForTemplateCtx = generators.CopyMap(payloadValues)
+		for key, value := range dynamicValues {
+			existing, ok := templateCtx.Get(key)
+			if ok && isFirstValueOfList(existing, value) {
+				valuesForTemplateCtx[key] = existing
+			}
+		}
+	}
+	templateCtx.Merge(valuesForTemplateCtx)
 	templateCtx.MergeTemplateVariables(templateVariables)
 
 	if vardump.EnableVarDump {
```

**File**: `pkg/protocols/javascript/js_test.go` (modified, +97/-0)
```diff
@@ -18,8 +18,10 @@ import (
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
 	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/helpers/writer" //nolint:depguard // No depguard rules are configured, so its default list allows only the standard library.
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/variables"
 	javascript "github.com/projectdiscovery/nuclei/v3/pkg/protocols/javascript"
 	"github.com/projectdiscovery/nuclei/v3/pkg/templates"
+	"github.com/projectdiscovery/nuclei/v3/pkg/utils"
 	"github.com/projectdiscovery/ratelimit"
 	"github.com/stretchr/testify/require"
 )
@@ -338,3 +340,98 @@ func TestMatchedCountsEachPayloadResultOnce(t *testing.T) {
 		})
 	}
 }
+
+// A flow request receives the first match of a multi-value extract for its
+// args, while the template context keeps the whole list for the flow script to
+// read later. The JavaScript request must not overwrite that list with the
+// reduced value it was handed.
+//
+//nolint:paralleltest // fixtures keep zero-value defaults; the test options are global
+func TestFlowJavaScriptKeepsMultiValueExtractInTemplateContext(t *testing.T) {
+	options := testutils.DefaultOptions.Copy()
+	options.SetExecutionID(t.Name())
+	testutils.Init(options)
+	t.Cleanup(func() { testutils.Cleanup(options) })
+
+	executorOptions := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{
+		ID: "javascript-flow-multi-value",
+	})
+	executorOptions.JsCompiler = templates.GetJsCompiler()
+	executorOptions.Verified = true
+	executorOptions.Flow = "javascript();"
+
+	request := &javascript.Request{
+		ID:   "javascript-flow-multi-value",
+		Args: map[string]interface{}{"arg": "{{token}}"},
+		Code: `function run() {
+			const token = template["token"];
+			const list = Array.isArray(token) ? token.join(",") : String(token);
+			return { success: true, response: list + "|" + template["arg"] };
+		}
+		run();`,
+	}
+	require.NoError(t, request.Compile(executorOptions))
+
+	target := contextargs.NewWithInput(context.Background(), "https://example.com:443")
+	executorOptions.GetTemplateCtx(target.MetaInput).Set("token", []string{"alpha", "beta"})
+
+	var response interface{}
+	err := request.ExecuteWithResults(target, map[string]interface{}{"token": "alpha"}, nil, func(event *output.InternalWrappedEvent) {
+		response = event.InternalEvent["response"]
+	})
+	require.NoError(t, err)
+	returned, ok := response.(map[string]interface{})
+	require.True(t, ok)
+	require.Equal(t, "alpha,beta|alpha", fmt.Sprint(returned["response"]),
+		"the arg renders the first value and the template context keeps the list")
+	require.Equal(t, []string{"alpha", "beta"}, executorOptions.GetTemplateCtx(target.MetaInput).GetAll()["token"])
+}
+
+// A template variable that aliases a multi-value extract is an alias like any
+// other: in a flow request it resolves to the value the flow receives, not to
+// the whole list, which stays in the template context for the flow script.
+//
+//nolint:paralleltest // fixtures keep zero-value defaults; the test options are global
+func TestFlowJavaScriptAliasOfMultiValueExtractTakesTheFirstValue(t *testing.T) {
+	options := testutils.DefaultOptions.Copy()
+	options.SetExecutionID(t.Name())
+	testutils.Init(options)
+	t.Cleanup(func() { testutils.Cleanup(options) })
+
+	executorOptions := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{
+		ID: "javascript-flow-multi-value-alias",
+	})
+	executorOptions.JsCompiler = templates.GetJsCompiler()
+	executorOptions.Verified = true
+	executorOptions.Flow = "javascript();"
+	templateVars := variables.Variable{
+		InsertionOrderedStringMap: *utils.NewEmptyInsertionOrderedStringMap(1),
+	}
+	templateVars.Set("addr", "{{token}}")
+	executorOptions.Variables = templateVars
+
+	request := &javascript.Request{
+		ID:   "javascript-flow-multi-value-alias",
+		Args: map[string]interface{}{"arg": "{{addr}}"},
+		Code: `function run() {
+			return { success: true, response: String(template["arg"]) };
+		}
+		run();`,
+	}
+	require.NoError(t, request.Compile(executorOptions))
+
+	target := contextargs.NewWithInput(context.Background(), "https://example.com:443")
+	executorOptions.GetTemplateCtx(target.MetaInput).Set("token", []string{"alpha", "beta"})
+
+	var response interface{}
+	err := request.ExecuteWithResults(target, map[string]interface{}{"token": "alpha"}, nil, func(event *output.InternalWrappedEvent) {
+		response = event.InternalEvent["response"]
+	})
+	require.NoError(t, err)
+	returned, ok := response.(map[string]interface{})
+	require.True(t, ok)
+	require.Equal(t, "alpha", fmt.Sprint(returned["response"]),
+		"an alias of a multi-value extract resolves to the first value in a flow request")
+	require.Equal(t, []string{"alpha", "beta"}, executorOptions.GetTemplateCtx(target.MetaInput).GetAll()["token"],
+		"the template context keeps the list for the flow script")
+}
```

**File**: `pkg/protocols/network/flow_multi_value_test.go` (added, +91/-0)
```diff
@@ -0,0 +1,91 @@
+package network
+
+import (
+	"context"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/projectdiscovery/nuclei/v3/internal/tests/testutils"
+	"github.com/projectdiscovery/nuclei/v3/pkg/output"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/contextargs"
+	"github.com/projectdiscovery/nuclei/v3/pkg/protocols/common/variables"
+	"github.com/projectdiscovery/nuclei/v3/pkg/utils"
+)
+
+// A flow request renders the first value of a multi-value extract instead of
+// the whole list kept in the template context.
+//
+//nolint:paralleltest // fixtures keep zero-value defaults; the test options are global
+func TestFlowNetworkRequestRendersFirstValueOfMultiValueExtract(t *testing.T) {
+	options := testutils.DefaultOptions.Copy()
+	options.SetExecutionID(t.Name())
+	testutils.Init(options)
+	t.Cleanup(func() { testutils.Cleanup(options) })
+
+	executerOpts := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{ID: "network-flow-multi-value"})
+	executerOpts.Flow = "network();"
+
+	request := &Request{
+		ID:      "network-flow-multi-value",
+		Address: []string{"{{token}}"},
+		Inputs:  []*Input{{Data: "ping"}},
+	}
+	require.NoError(t, request.Compile(executerOpts))
+
+	target := contextargs.NewWithInput(context.Background(), "example.com:80")
+	executerOpts.GetTemplateCtx(target.MetaInput).Set("token", []string{"alpha", "beta]:0"})
+
+	err := request.ExecuteWithResults(target, output.InternalEvent{"token": "alpha:0"}, nil, func(*output.InternalWrappedEvent) {})
+	require.ErrorContains(t, err, `address "alpha:0" names port 0`)
+	require.NotContains(t, err.Error(), "beta")
+}
+
+func TestFlowNetworkRequestEvaluatesTemplateVariables(t *testing.T) {
+	tests := []struct {
+		name        string
+		value       string
+		extracted   string
+		wantAddress string
+	}{
+		{name: "request value", value: "{{Host}}", wantAddress: "example.com:0"},
+		{name: "extracted value", value: "{{extracted}}", extracted: "alpha", wantAddress: "alpha:0"},
+	}
+	for _, tt := range tests {
+		t.Run(tt.name, func(t *testing.T) {
+			options := testutils.DefaultOptions.Copy()
+			options.SetExecutionID(t.Name())
+			testutils.Init(options)
+			t.Cleanup(func() { testutils.Cleanup(options) })
+
+			executerOpts := testutils.NewMockExecuterOptions(options, &testutils.TemplateInfo{ID: "network-flow-template-vars"})
+			executerOpts.Flow = "network();"
+			templateVars := variables.Variable{
+				LazyEval:                  true,
+				InsertionOrderedStringMap: *utils.NewEmptyInsertionOrderedStringMap(1),
+			}
+			templateVars.Set("addr", tt.value)
+			executerOpts.Variables = templateVars
+
+			request := &Request{
+				ID:      "network-flow-template-vars",
+				Address: []string{"{{addr}}:0"},
+				Inputs:  []*Input{{Data: "ping"}},
+			}
+			require.NoError(t, request.Compile(executerOpts))
+
+			target := contextargs.NewWithInput(context.Background(), "example.com:80")
+			ctx := executerOpts.GetTemplateCtx(target.MetaInput)
+			if tt.extracted != "" {
+				ctx.Set("extracted", tt.extracted)
+			}
+			stale := map[string]interface{}{"addr": tt.value}
+			ctx.Merge(stale)
+			ctx.MergeTemplateVariables(stale)
+			metadata := output.InternalEvent(ctx.GetAll())
+
+			err := request.ExecuteWithResults(target, metadata, nil, func(*output.InternalWrappedEvent) {})
+			require.ErrorContains(t, err, `address "`+tt.wantAddress+`" names port 0`)
+		})
+	}
+}
```

**File**: `pkg/protocols/network/request.go` (modified, +7/-0)
```diff
@@ -240,6 +240,10 @@ func (request *Request) executeOnTarget(input *contextargs.Context, visited maps
 	scope := request.options.NewVariablesScope(variables)
 
 	request.options.AddTemplateCtxToVariablesScope(input.MetaInput, scope)
+	if request.options.Flow != "" {
+		scope.AddData(metadata)
+		request.options.AddTemplateVariablesToVariablesScope(input.MetaInput, scope)
+	}
 	scope.AddData(request.options.Constants)
 
 	evaluation := request.options.Variables.EvaluateWithInteractshScope(scope, request.options.Interactsh)
@@ -249,6 +253,9 @@ func (request *Request) executeOnTarget(input *contextargs.Context, visited maps
 	if request.options.HasTemplateCtx(input.MetaInput) {
 		variables = generators.MergeMaps(variables, request.options.GetTemplateCtx(input.MetaInput).GetAll())
 	}
+	if request.options.Flow != "" {
+		variables = generators.MergeMaps(variables, metadata, variablesMap)
+	}
 
 	variables = generators.MergeMaps(variablesMap, variables, request.options.Constants)
 
```

**File**: `pkg/protocols/protocols.go` (modified, +10/-0)
```diff
@@ -333,6 +333,16 @@ func (e *ExecutorOptions) AddTemplateCtxToVariablesScope(input *contextargs.Meta
 	scope.AddTemplate(templateCtx.GetTemplateVariables())
 }
 
+// AddTemplateVariablesToVariablesScope marks template variable values in the
+// scope again after request data was added, so they are evaluated with it.
+func (e *ExecutorOptions) AddTemplateVariablesToVariablesScope(input *contextargs.MetaInput, scope *variables.Scope) {
+	if input == nil || scope == nil || !e.HasTemplateCtx(input) {
+		return
+	}
+
+	scope.AddTemplate(e.GetTemplateCtx(input).GetTemplateVariables())
+}
+
 // AddTemplateVars adds vars to template context with given template type as prefix
 // this method is no-op if template is not multi protocol
 func (e *ExecutorOptions) AddTemplateVars(input *contextargs.MetaInput, reqType templateTypes.ProtocolType, reqID string, vars map[string]interface{}) {
```

#### Recent Merged Pull Requests:
- **PR #9023** (closed): fix(javascript): normalize URL and IDN hostnames for event IP lookup (@its-bash33r-here)
- **PR #8995** (2026-12-18): test: cover empty XPath attribute-axis value with attribute filter (@bharatkumarthapa)
- **PR #8922** (2026-12-17): fix(json): fall back to encoding/json on CPUs sonic cannot run on (@dwisiswant0)
- **PR #8917** (2026-12-14): chore(deps): bump the modules group with 13 updates (@dependabot[bot])
- **PR #8906** (closed): fix(fuzz): keep the equals sign of an empty parameter value (@hakarrr)
- **PR #8880** (2026-12-17): fix(authprovider): scope multi-secret dynamic auth strategies to each secret's domains (@DevCop95)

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

## X. config): drop the templates version when the templates root changes

**RULE**:
When implementing operations in `pkg/catalog/config/nucleiconfig.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in projectdiscovery/nuclei. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `563f2d59`: config): drop the templates version when the templates root changes. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `pkg/catalog/config/nucleiconfig.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	disableUpdates        bool     `json:"-"` // disable updates both version check and template updates
	templatesDirCanonical string   `json:"-"` // resolved active templates root
	configDir             string   `json:"-"` //  Nuclei Global Config Directory
	stateDir              string   `json:"-"` // Restart-persistent operational state
	cacheDir              string   `json:"-"` // Regenerable cached data
	dataHome              string   `json:"-"` // User template data
	dataDirs              []string `json:"-"` // Template data, in preference order
	debugArgs             []string `json:"-"` // debug args
	initializationErr     error    `json:"-"`
	resolvedPath := containmentPath(templatePath)

	if strings.TrimSpace(c.templatesRoot()) == "" {
		// The provider directories only exist under a root, so there is nothing
		// to classify a template against.
		return false
	// The provider directories sit under the root the catalog opens. The cached
	// fields are written when the root is configured, so a symlink retargeted
	// since then would leave them pointing at the old target: the root is asked
	// again here, the same way the containment check asks it.
	root := c.GetTemplateDir()

```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	disableUpdates    bool     `json:"-"` // disable updates both version check and template updates
	configDir         string   `json:"-"` //  Nuclei Global Config Directory
	stateDir          string   `json:"-"` // Restart-persistent operational state
	cacheDir          string   `json:"-"` // Regenerable cached data
	dataHome          string   `json:"-"` // User template data
	dataDirs          []string `json:"-"` // Template data, in preference order
	debugArgs         []string `json:"-"` // debug args
	initializationErr error    `json:"-"`
	customDirs := []string{
		c.CustomS3TemplatesDirectory,
		c.CustomGitHubTemplatesDirectory,
		c.CustomGitLabTemplatesDirectory,
		c.CustomAzureTemplatesDirectory,
	for _, dir := range customDirs {
		if dir != "" && filepathutil.IsPathWithinDirectory(templatePath, dir) {
	if c.TemplatesDirectory == "" {
		return false
	return !filepathutil.IsPathWithinDirectory(templatePath, c.TemplatesDirectory)
	val, _ := filepath.Abs(c.TemplatesDirectory)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `563f2d59` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
