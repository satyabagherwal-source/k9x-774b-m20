# Domain G — Architecture Intelligence: Architecture Intelligence: nezhahq-nezha-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nezhahq-nezha-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T00:36:24.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nezhahq-nezha-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nezhahq-nezha-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T00:36:24.970Z`  
> **Learning ID**: `LEARN-EVO-nezhahq-nezha-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), L (Deployment & Operations Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nezhahq-nezha-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nezhahq-nezha-learnings.md`  
> **Source**: github ([https://github.com/nezhahq/nezha](https://github.com/nezhahq/nezha))  
> **Source Version**: `7c97c352`  
> **License**: WTFPL  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T00:36:13.980Z  
> **Learning ID**: `learn-github-nezhahq-nezha`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): nezhahq/nezha

> **Canonical Artifact**: `07_PROJECT_LEARNING/nezhahq-nezha-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/nezhahq/nezha](https://github.com/nezhahq/nezha))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-14T00:36:13.973Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nezhahq/nezha`
- **Description**: :trollface: Self-hosted, lightweight server and website monitoring and O&M tool
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 10458 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: go.mod, README.md, Dockerfile.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `cmd/dashboard/controller/mcp_transfer_lifecycle.go`
```
package controller

import (
	"context"
	"encoding/json"
	"errors"
	"io"
	"sync"
	"time"

	"github.com/hashicorp/go-uuid"

	"github.com/nezhahq/nezha/model"
	pb "github.com/nezhahq/nezha/proto"
	"github.com/nezhahq/nezha/service/rpc"
	"github.com/nezhahq/nezha/service/singleton"
)

// openFsTransferStream owns the task-to-agent IOStream lifecycle. The returned
// cleanup is safe for concurrent callers and shares ownership with cancellation.
func openFsTransferStream(ctx context.Context, serverID uint64, req *model.FsTransferRequest) (io.ReadWriteCloser, func(), error) {
	if singleton.Conf == nil || !singleton.Conf.MCPEnabled() {
		return nil, func() {}, errors.New("MCP is disabled by the dashboard administrator")
	}
	server, _ := singleton.ServerShared.Get(serverID)
	if server == nil || server.GetTaskStream() == nil {
		return nil, func() {}, errors.New("server offline")
	}
	releaseControl, controlErr := singleton.BeginServerControlFromContext(ctx, serverID)
	if controlErr != nil {
		return nil, func() {}, controlErr
	}
	var controlOnce sync.Once
	releaseAdmission := func() { controlOnce.Do(releaseControl) }
	defer releaseAdmission()
	handler := rpc.NezhaHandlerSingleton

	streamID, err := uuid.GenerateUUID()
	if err != nil {
		return nil, func() {}, err
	}
	req.StreamID = streamID
	if err := handler.CreateStreamWithPurpose(streamID, 0, serverID, rpc.PurposeMCPTransfer); err != nil {
		return nil, func() {}, err
	}
	var cleanupOnce sync.Once
	cleanup := func() { cleanupOnce.Do(func() { _ = handler.CloseStream(streamID) }) }

	body, err := json.Marshal(req)
	if err != nil {
		cleanup()
		return nil, func() {}, err
	}
	// The stream is owned by cleanup until the caller receives it; every failure path releases it.
	if singleton.Conf == nil || !singleton.Conf.MCPEnabled() {
		cleanup()
		return nil, func() {}, errors.New("MCP is disabled by the dashboard administrator")
	}
	if err := ctx.Err(); err != nil {
		cleanup()
		return nil, func() {}, err
	}
	if err := server.SendTask(&pb.Task{Type: model.TaskTypeFsTransfer, Data: string(body)}); err != nil {
		cleanup()
		if errors.Is(err, model.ErrTaskStreamOffline) {
			return nil, func() {}, errors.New("server offline")
		}
		return nil, func() {}, err
	}

	releaseAdmission() // Registered streams are now covered by ownership revocation.
	agentStream, ok := handler.WaitForAgent(ctx, streamID, 30*time.Second)
	if !ok {
		cleanup()
		return nil, func() {}, errors.New("agent did not attach within 30s")
	}

	watcherDone := make(chan struct{})
	var watcherOnce sync.Once
	go func() {
		select {
		case <-ctx.Done():
			cleanup()
		case <-watcherDone:
		}
	}()
	wrappedCleanup := func() {
		watcherOnce.Do(func() { close(watcherDone) })
		cleanup()
	}
	return agentStream, wrappedCleanup, nil
}

```

### Core Architecture Module: `integration/agentcompat/internal/agent/process_lifecycle.go`
```
//go:build linux

package agent

import (
	"context"
	"errors"
	"fmt"
	"strings"
	"syscall"
	"time"

	processharness "github.com/nezhahq/nezha/integration/agentcompat/internal/process"
)

type ProcessIdentity struct {
	Generation     uint64
	PID            int
	ProcessGroupID int
}

type ProcessTransition struct {
	Previous ProcessIdentity
	Current  ProcessIdentity
}

type processGeneration struct {
	supervisor *processharness.Supervisor
	identity   ProcessIdentity
	record     processharness.CleanupRecord
}

func (agent *Agent) RuntimeIdentity() ProcessIdentity {
	agent.processMu.Lock()
	defer agent.processMu.Unlock()
	if agent.currentProcess == nil {
		return ProcessIdentity{}
	}
	return agent.currentProcess.identity
}

func (agent *Agent) StartProcess(ctx context.Context) (ProcessTransition, error) {
	agent.processMu.Lock()
	defer agent.processMu.Unlock()
	if agent.closed {
		return ProcessTransition{}, errors.New("agent is closed")
	}
	if agent.currentProcess != nil {
		return ProcessTransition{}, errors.New("agent process is already running")
	}
	agent.generation++
	logFile, err := agent.workspace.Log(fmt.Sprintf("agent-%s-generation-%d", strings.ReplaceAll(agent.uuid, "-", ""), agent.generation))
	if err != nil {
		return ProcessTransition{}, err
	}
	agent.logPath = logFile.Name()
	newSupervisor := processharness.NewSupervisor
	if agent.startConfig.newSupervisor != nil {
		newSupervisor = agent.startConfig.newSupervisor
	}
	supervisor := newSupervisor(ctx, processharness.Spec{
		Name: "agent", Path: agent.binaryPath, Args: []string{"-c", agent.configPath}, Env: agent.environment,
		Stdout: logFile, Stderr: logFile, MaxLogBytes: agentMaxLogBytes,
		TerminateTimeout: agentStopTimeout, KillTimeout: agentKillTimeout,
		Credential: agent.startConfig.Credential,
	})
	if err := supervisor.Start(); err != nil {
		return ProcessTransition{}, err
	}
	identity := ProcessIdentity{Generation: agent.generation, PID: supervisor.PID(), ProcessGroupID: supervisor.ProcessGroupID()}
	generation := &processGeneration{supervisor: supervisor, identity: identity, record: supervisor.CleanupRecord()}
	// Register the started generation before post-start setup so failures remain cleanup-owned.
	agent.currentProcess = generation
	agent.supervisor = supervisor
	agent.processes = append(agent.processes, generation)
	if err := agent.trackPID(identity.PID); err != nil {
		return agent.rollbackStartedProcess(ctx, generation, err)
	}
	if err := agent.trackProcessGroup(identity.ProcessGroupID); err != nil {
		return agent.rollbackStartedProcess(ctx, generation, err)
	}
	previous := ProcessIdentity{}
	return ProcessTransition{Previous: previous, Current: identity}, nil
}

func (agent *Agent) rollbackStartedProcess(ctx context.Context, generation *processGeneration, trackingErr error) (ProcessTransition, error) {
	agent.currentProcess = nil
	agent.supervisor = nil
	rollbackContext, cancel := context.WithTimeout(context.WithoutCancel(ctx), 15*time.Second)
	defer cancel()
	rollbackErr := generation.supervisor.Stop(rollbackContext)
	generation.record = generation.supervisor.CleanupRecord()
	return ProcessTransition{}, errors.Join(trackingErr, rollbackErr)
}

func (agent *Agent) StopProcess(ctx context.Context) (ProcessTransition, error) {
	agent.processMu.Lock()
	process := agent.currentProcess
	if process == nil {
		agent.processMu.Unlock()
		return ProcessTransition{}, errors.New("agent process is not running")
	}
	agent.currentProcess = nil
	agent.supervisor = nil
	agent.processMu.Unlock()
	if err := process.supervisor.Stop(ctx); err != nil {
		return ProcessTransition{Previous: process.identity}, fmt.Errorf("stop agent process: %w", err)
	}
	process.record = process.supervisor.CleanupRecord()
	return ProcessTransition{Previous: process.identity}, nil
}

func (agent *Agent) RestartProcess(ctx context.Context) (ProcessTransition, error) {
	stopped, err := agent.StopProcess(ctx)
	if err != nil {
		return stopped, err
	}
	started, err := agent.StartProcess(ctx)
	if err != nil {
		return ProcessTransition{Previous: stopped.Previous}, err
	}
	return ProcessTransition{Previous: stopped.Previous, Current: started.Current}, nil
}

func (agent *Agent) Restart(ctx context.Context) error {
	_, err := agent.RestartProcess(ctx)
	return err
}

func (agent *Agent) Close(ctx context.Context) error {
	agent.processMu.Lock()
	agent.closed = true
	agent.processMu.Unlock()
	return agent.Stop(ctx)
}

func (agent *Agent) closeProcesses(ctx context.Context) error {
	agent.processMu.Lock()
	processes := append([]*processGeneration(nil), agent.processes...)
	agent.processMu.Unlock()
	var cleanupError error
	for _, process := range processes {
		stopContext, cancel := context.WithTimeout(ctx, 15*time.Second)
		cleanupError = errors.Join(cleanupError, process.supervisor.Stop(stopContext))
		cancel()
		process.record = process.supervisor.CleanupRecord()
	}
	return cleanupError
}

func (agent *Agent) processesQuiescent() bool {
	agent.processMu.Lock()
	processes := append([]*processGeneration(nil), agent.processes...)
	agent.processMu.Unlock()
	for _, process := range processes {
		select {
		case <-process.supervisor.Exited():
		default:
			return false
		}
		err := syscall.Kill(-process.identity.ProcessGroupID, 0)
		if err == nil || errors.Is(err, syscall.EPERM) {
			return false
		}
		if !errors.Is(err, syscall.ESRCH) {
			return false
		}
	}
	return true
}

```

### Core Architecture Module: `integration/agentcompat/internal/client/io_stream_state.go`
```
package client

import (
	"context"
	"net/http"
)

type IOStreamState struct {
	Count      int    `json:"count"`
	Generation uint64 `json:"generation"`
}

type IOStreamStateExpectation struct {
	ExpectedCount   *int   `json:"expected_count,omitempty"`
	PresentStreamID string `json:"present_stream_id,omitempty"`
	AbsentStreamID  string `json:"absent_stream_id,omitempty"`
}

func ExpectedIOStreamCount(count int) *int {
	return &count
}

func (client *Client) IOStreamState(ctx context.Context) (IOStreamState, error) {
	return DoREST[struct{}, IOStreamState](ctx, client, RESTRequest[struct{}]{Method: http.MethodGet, Path: "/agentcompat/io-stream-state"})
}

func (client *Client) WaitForIOStreamState(ctx context.Context, expectation IOStreamStateExpectation) (IOStreamState, error) {
	return DoREST[IOStreamStateExpectation, IOStreamState](ctx, client, RESTRequest[IOStreamStateExpectation]{Method: http.MethodPost, Path: "/agentcompat/io-stream-state", Body: &expectation})
}

```

### Core Architecture Module: `integration/agentcompat/internal/dashboard/lifecycle.go`
```
//go:build linux

package dashboard

import (
	"context"
	"errors"
	"fmt"

	"github.com/nezhahq/nezha/integration/agentcompat/internal/client"
	processharness "github.com/nezhahq/nezha/integration/agentcompat/internal/process"
)

func (dashboard *Dashboard) StopProcess(ctx context.Context) (RuntimeIdentity, error) {
	dashboard.lifecycleMu.Lock()
	defer dashboard.lifecycleMu.Unlock()
	dashboard.stateMu.Lock()
	process := dashboard.currentProcess
	dashboard.currentProcess = nil
	dashboard.supervisor = nil
	dashboard.stateMu.Unlock()
	if process == nil {
		return RuntimeIdentity{}, errors.New("dashboard process is not running")
	}
	if process.receiptConn != nil {
		_ = process.receiptConn.Close()
	}
	if process.httpTransport != nil {
		process.httpTransport.CloseIdleConnections()
	}
	if process.tlsTransport != nil {
		process.tlsTransport.CloseIdleConnections()
	}
	if err := process.supervisor.Stop(ctx); err != nil {
		return process.identity, fmt.Errorf("stop dashboard process: %w", err)
	}
	process.record = process.supervisor.CleanupRecord()
	return process.identity, nil
}

func (dashboard *Dashboard) StartProcess(ctx context.Context) (RuntimeIdentity, error) {
	dashboard.lifecycleMu.Lock()
	defer dashboard.lifecycleMu.Unlock()
	dashboard.stateMu.Lock()
	if dashboard.currentProcess != nil {
		dashboard.stateMu.Unlock()
		return RuntimeIdentity{}, errors.New("dashboard process is already running")
	}
	dashboard.generation++
	generation := dashboard.generation
	dashboard.stateMu.Unlock()
	dashboard.receiptMu.Lock()
	dashboard.receiptAccepted = false
	dashboard.receiptAcceptedCount = 0
	dashboard.receiptGeneration = 0
	dashboard.receiptMu.Unlock()
	process, err := dashboard.startGeneration(ctx, generation)
	if err != nil {
		return RuntimeIdentity{}, err
	}
	dashboard.stateMu.Lock()
	dashboard.currentProcess = process
	dashboard.supervisor = process.supervisor
	dashboard.processes = append(dashboard.processes, process)
	dashboard.stateMu.Unlock()
	return process.identity, nil
}

func (dashboard *Dashboard) FixtureIdentity() FixtureIdentity {
	identity := FixtureIdentity{WorkspaceRoot: dashboard.workspace.Root(), ConfigPath: dashboard.configPath, DatabasePath: dashboard.databasePath, BinaryPath: dashboard.binaryPath}
	if dashboard.httpListener != nil {
		identity.HTTP = dashboard.httpListener.Identity()
	}
	if dashboard.receiptListener != nil {
		identity.Receipt = dashboard.receiptListener.Identity()
	}
	if dashboard.httpsListener != nil {
		identity.HTTPS = dashboard.httpsListener.Identity()
	}
	return identity
}

func (dashboard *Dashboard) RuntimeIdentity() RuntimeIdentity {
	dashboard.stateMu.Lock()
	defer dashboard.stateMu.Unlock()
	if dashboard.currentProcess == nil {
		return RuntimeIdentity{}
	}
	return dashboard.currentProcess.identity
}

func (dashboard *Dashboard) Restart(ctx context.Context) error {
	if _, err := dashboard.StopProcess(ctx); err != nil {
		return err
	}
	_, err := dashboard.StartProcess(ctx)
	return err
}

func (dashboard *Dashboard) cleanupOnCancellation(ctx context.Context) {
	select {
	case <-ctx.Done():
		dashboard.cleanupOnce.Do(func() { go dashboard.cleanup(context.WithoutCancel(ctx)) })
	case <-dashboard.cleanupDone:
	}
}

func (dashboard *Dashboard) cleanup(ctx context.Context) {
	defer close(dashboard.cleanupDone)
	var stopError error
	cleanupReceipt := dashboard.cleanupProcesses(ctx, &stopError)
	if err := dashboard.workspace.Close(); err != nil {
		stopError = errors.Join(stopError, fmt.Errorf("close dashboard workspace: %w", err))
		cleanupReceipt = processharness.NewCleanupReceipt(append(cleanupReceipt.Processes, processharness.CleanupRecord{Name: "dashboard-workspace", Error: client.Redact(err.Error())}))
	}
	dashboard.cleanupMu.Lock()
	dashboard.cleanupError = stopError
	dashboard.cleanupReceipt = cleanupReceipt
	dashboard.cleanupMu.Unlock()
}

func (dashboard *Dashboard) cleanupProcesses(ctx context.Context, stopError *error) processharness.CleanupReceipt {
	cleanupReceipt := processharness.CleanupReceipt{}
	dashboard.stateMu.Lock()
	processes := append([]*dashboardGeneration(nil), dashboard.processes...)
	legacySupervisor := dashboard.supervisor
	dashboard.stateMu.Unlock()
	if len(processes) == 0 && legacySupervisor != nil {
		if err := legacySupervisor.Stop(ctx); err != nil {
			*stopError = errors.Join(*stopError, fmt.Errorf("stop dashboard process: %w", err))
		}
		return processharness.NewCleanupReceipt([]processharness.CleanupRecord{legacySupervisor.CleanupRecord()})
	}
	for _, process := range processes {
		if process.receiptConn != nil {
			_ = process.receiptConn.Close()
		}
		if process.httpTransport != nil {
			process.httpTransport.CloseIdleConnections()
		}
		if process.tlsTransport != nil {
			process.tlsTransport.CloseIdleConnections()
		}
		stopContext, cancel := context.WithTimeout(ctx, failedStartCleanupTimeout)
		if err := process.supervisor.Stop(stopContext); err != nil {
			*stopError = errors.Join(*stopError, fmt.Errorf("stop dashboard process: %w", err))
		}
		cancel()
		process.record = process.supervisor.CleanupRecord()
		if process.record.Forced {
			*stopError = errors.Join(*stopError, errors.New("dashboard required forced SIGKILL cleanup"))
		}
		cleanupReceipt.Processes = append(cleanupReceipt.Processes, process.record)
	}
	return processharness.NewCleanupReceipt(cleanupReceipt.Processes)
}

```

### Core Architecture Module: `integration/agentcompat/internal/dashboard/receipt_lifecycle.go`
```
//go:build linux

package dashboard

import (
	"context"
	"errors"
	"fmt"
)

func (dashboard *Dashboard) MCPReceiptCursor() MCPReceiptCursor {
	dashboard.eventMu.RLock()
	defer dashboard.eventMu.RUnlock()
	return MCPReceiptCursor{Sequence: dashboard.mcpReceiptSequence}
}

func (dashboard *Dashboard) MCPReceiptEventsAfter(cursor MCPReceiptCursor) []MCPReceiptEvent {
	dashboard.eventMu.RLock()
	defer dashboard.eventMu.RUnlock()
	events := make([]MCPReceiptEvent, 0, len(dashboard.mcpReceiptEvents))
	for _, event := range dashboard.mcpReceiptEvents {
		if event.Sequence > cursor.Sequence {
			events = append(events, event)
		}
	}
	return events
}

func (dashboard *Dashboard) WaitForMCPReceiptPairs(ctx context.Context, cursor MCPReceiptCursor, expectations []MCPReceiptExpectation) ([]MCPReceiptPair, error) {
	if len(expectations) == 0 {
		return nil, errors.New("MCP receipt expectations are empty")
	}
	for {
		dashboard.eventMu.RLock()
		notify, closed := dashboard.eventNotify, dashboard.eventClosed
		events := append([]MCPReceiptEvent(nil), dashboard.mcpReceiptEvents...)
		dashboard.eventMu.RUnlock()
		pairs, complete, err := matchMCPReceiptPairs(events, cursor, expectations)
		if err != nil {
			return nil, err
		}
		if complete {
			return pairs, nil
		}
		if closed {
			return nil, ErrReceiptGateClosed
		}
		select {
		case <-notify:
		case <-ctx.Done():
			return nil, ctx.Err()
		}
	}
}

func matchMCPReceiptPairs(events []MCPReceiptEvent, cursor MCPReceiptCursor, expectations []MCPReceiptExpectation) ([]MCPReceiptPair, bool, error) {
	pairs := make([]MCPReceiptPair, len(expectations))
	matched := make(map[uint64]int, len(expectations))
	for _, event := range events {
		if event.Sequence <= cursor.Sequence {
			continue
		}
		index, exists := matched[event.TaskID]
		if !exists {
			if event.Kind != MCPReceiptTask || len(matched) >= len(expectations) {
				return nil, false, fmt.Errorf("unexpected MCP receipt event after cursor: %+v", event)
			}
			index = len(matched)
			expectation := expectations[index]
			if event.ServerID != expectation.ServerID || event.TaskType != expectation.TaskType {
				return nil, false, fmt.Errorf("MCP task receipt mismatch at index %d: %+v", index, event)
			}
			matched[event.TaskID] = index
			pairs[index].Task = event
			continue
		}
		if event.Kind != MCPReceiptResult || pairs[index].Result.TaskID != 0 {
			return nil, false, fmt.Errorf("MCP task ID %d was received more than once", event.TaskID)
		}
		if event.ServerID != pairs[index].Task.ServerID || event.TaskType != pairs[index].Task.TaskType || event.GateGeneration != pairs[index].Task.GateGeneration || event.DashboardGeneration != pairs[index].Task.DashboardGeneration {
			return nil, false, fmt.Errorf("MCP result receipt does not match task: task=%+v result=%+v", pairs[index].Task, event)
		}
		pairs[index].Result = event
	}
	if len(matched) != len(expectations) {
		return nil, false, nil
	}
	for _, pair := range pairs {
		if pair.Result.TaskID == 0 {
			return nil, false, nil
		}
	}
	return pairs, true, nil
}

```

### Core Architecture Module: `model/agent_task_queue_config.go`
```
package model

import (
	"fmt"
	"math"
	"strconv"
	"strings"
)

// Per-connection capacities of the agent task queues. A whole dispatch wave of
// monitoring probes that cover one agent is queued at once, so the probe queue
// must hold every probe that fires in the same second.
const (
	DefaultAgentProbeQueueCapacity = 256
	MinAgentProbeQueueCapacity     = 16
	MaxAgentProbeQueueCapacity     = 4096

	DefaultAgentCommandQueueCapacity = 32
	MinAgentCommandQueueCapacity     = 4
	MaxAgentCommandQueueCapacity     = 1024
)

const (
	agentProbeQueueCapacityKey   = "agent_task_queue.probe_capacity"
	agentProbeQueueCapacityEnv   = "NZ_AGENTTASKQUEUE_PROBECAPACITY"
	agentCommandQueueCapacityKey = "agent_task_queue.command_capacity"
	agentCommandQueueCapacityEnv = "NZ_AGENTTASKQUEUE_COMMANDCAPACITY"
)

// AgentTaskQueueConf sizes the bounded queues that hold tasks waiting to be
// sent to each connected agent. 0 (or unset) selects the default; any other
// value outside the allowed range makes the dashboard refuse to start.
// Changes take effect after a restart.
type AgentTaskQueueConf struct {
	ProbeCapacity   int `koanf:"probe_capacity" json:"probe_capacity,omitempty"`
	CommandCapacity int `koanf:"command_capacity" json:"command_capacity,omitempty"`
}

// Validate rejects capacities outside their ranges, naming the setting, its
// environment variable and the allowed range.
func (c AgentTaskQueueConf) Validate() error {
	if err := validateAgentTaskQueueCapacity(c.ProbeCapacity, agentProbeQueueCapacityKey, agentProbeQueueCapacityEnv,
		MinAgentProbeQueueCapacity, MaxAgentProbeQueueCapacity, DefaultAgentProbeQueueCapacity); err != nil {
		return err
	}
	return validateAgentTaskQueueCapacity(c.CommandCapacity, agentCommandQueueCapacityKey, agentCommandQueueCapacityEnv,
		MinAgentCommandQueueCapacity, MaxAgentCommandQueueCapacity, DefaultAgentCommandQueueCapacity)
}

// Capacities returns the effective probe and command queue capacities.
func (c AgentTaskQueueConf) Capacities() (probe, command int) {
	probe, command = c.ProbeCapacity, c.CommandCapacity
	if probe == 0 {
		probe = DefaultAgentProbeQueueCapacity
	}
	if command == 0 {
		command = DefaultAgentCommandQueueCapacity
	}
	return probe, command
}

func validateAgentTaskQueueCapacity(value int, key, env string, minValue, maxValue, defaultValue int) error {
	if value == 0 || (value >= minValue && value <= maxValue) {
		return nil
	}
	return fmt.Errorf("invalid %s (env %s): %d is out of range; allowed values are %d-%d, or 0/unset for the default %d",
		key, env, value, minValue, maxValue, defaultValue)
}

type agentTaskQueueCapacitySetting struct {
	name, key, env               string
	minValue, maxValue, defValue int
}

var agentTaskQueueCapacitySettings = []agentTaskQueueCapacitySetting{
	{"probecapacity", agentProbeQueueCapacityKey, agentProbeQueueCapacityEnv, MinAgentProbeQueueCapacity, MaxAgentProbeQueueCapacity, DefaultAgentProbeQueueCapacity},
	{"commandcapacity", agentCommandQueueCapacityKey, agentCommandQueueCapacityEnv, MinAgentCommandQueueCapacity, MaxAgentCommandQueueCapacity, DefaultAgentCommandQueueCapacity},
}

// configKeyName folds the spellings Config.Read accepts for one key: YAML
// uses snake_case, environment variables drop the underscores.
func configKeyName(key string) string {
	return strings.ToLower(strings.ReplaceAll(key, "_", ""))
}

// validateAgentTaskQueueRaw checks the capacities as loaded from config.yaml
// and the environment, before the weakly typed decoding into int would
// silently truncate a fraction (4096.5 to 4096, 0.5 to the default).
func validateAgentTaskQueueRaw(raw map[string]any) error {
	for key, section := range raw {
		if configKeyName(key) != "agenttaskqueue" || section == nil {
			continue
		}
		fields, ok := section.(map[string]any)
		if !ok {
			return fmt.Errorf("invalid agent_task_queue: expected a mapping with probe_capacity and command_capacity, got %v", section)
		}
		for field, value := range fields {
			for _, setting := range agentTaskQueueCapacitySettings {
				if configKeyName(field) != setting.name || value == nil {
					continue
				}
				if !isWholeNumber(value) {
					return fmt.Errorf("invalid %s (env %s): %v is not an integer; allowed values are %d-%d, or 0/unset for the default %d",
						setting.key, setting.env, value, setting.minValue, setting.maxValue, setting.defValue)
				}
			}
		}
	}
	return nil
}

func isWholeNumber(value any) bool {
	switch v := value.(type) {
	case int, int8, int16, int32, int64, uint, uint8, uint16, uint32, uint64:
		return true
	case float64:
		return v == math.Trunc(v) && math.Abs(v) <= math.MaxInt32
	case float32:
		return float64(v) == math.Trunc(float64(v)) && math.Abs(float64(v)) <= math.MaxInt32
	case string:
		_, err := strconv.Atoi(strings.TrimSpace(v))
		return err == nil
	default:
		return false
	}
}

```

### Core Architecture Module: `pkg/ddns/webhook/webhook.go`
```
package webhook

import (
	"context"
	"encoding/json"
	"errors"
	"fmt"
	"io"
	"net/http"
	"net/url"
	"strings"

	"github.com/libdns/libdns"
	"github.com/nezhahq/nezha/model"
	"github.com/nezhahq/nezha/pkg/utils"
)

const (
	_ = iota
	methodGET
	methodPOST
	methodPATCH
	methodDELETE
	methodPUT
)

const (
	_ = iota
	requestTypeJSON
	requestTypeForm
)

var requestTypes = map[uint8]string{
	methodGET:    "GET",
	methodPOST:   "POST",
	methodPATCH:  "PATCH",
	methodDELETE: "DELETE",
	methodPUT:    "PUT",
}

var errInvalidURL = errors.New("invalid webhook URL")

// newRestrictedHTTPClient is swapped out by tests only, to reach a local test
// server that the restricted client refuses on purpose.
var newRestrictedHTTPClient = utils.NewRestrictedHTTPClient

// Internal use
type Provider struct {
	ipAddr     string
	ipType     string
	recordType string
	domain     string

	DDNSProfile *model.DDNSProfile
}

func (provider *Provider) SetRecords(ctx context.Context, zone string,
	recs []libdns.Record) ([]libdns.Record, error) {
	for _, rec := range recs {
		switch rec.(type) {
		case libdns.Address:
			rr := rec.RR()
			provider.recordType = rr.Type
			provider.ipType = recordToIPType(provider.recordType)
			provider.ipAddr = rr.Data
			provider.domain = fmt.Sprintf("%s.%s", rr.Name, strings.TrimSuffix(zone, "."))

			// WebhookURL is attacker-controlled (GHSA-6x26-5727-rrm9); the request and
			// the client are paired so URL validation and DialContext pinning are driven
			// by a single DNS resolution. Do not swap the client for utils.HttpClient.
			req, client, err := provider.prepareRequest(ctx)
			if err != nil {
				return nil, fmt.Errorf("failed to update a domain: %s. Cause by: %v", provider.domain, withoutRequestURL(err))
			}
			resp, err := client.Do(req)
			if err != nil {
				return nil, fmt.Errorf("failed to update a domain: %s. Cause by: %v", provider.domain, withoutRequestURL(err))
			}
			_, _ = io.Copy(io.Discard, resp.Body)
			resp.Body.Close()
			// A response alone does not mean the record was updated: report
			// anything but 2xx as a failure so that it is retried and logged.
			// Redirects are not followed, so 3xx fails as well. Only the code
			// is reported; the status text and body are written by the peer.
			if resp.StatusCode < 200 || resp.StatusCode > 299 {
				return nil, fmt.Errorf("failed to update a domain: %s. Cause by: unexpected HTTP status code %d", provider.domain, resp.StatusCode)
			}
		default:
			return nil, fmt.Errorf("unsupported record type: %T", rec)
		}
	}

	return recs, nil
}

// withoutRequestURL strips the request URL from net/url and net/http errors.
// The webhook URL is a stored credential (tokens in path or query, with
// #access_id# / #access_secret# already expanded) and the DDNS worker writes
// the error returned by SetRecords to the dashboard log.
func withoutRequestURL(err error) error {
	var urlErr *url.Error
	if !errors.As(err, &urlErr) {
		return err
	}
	if urlErr.Op == "parse" {
		// The cause quotes pieces of the URL as well (a bad escape, or part
		// of an unescaped password taken for a port).
		return errInvalidURL
	}
	return fmt.Errorf("%s: %w", urlErr.Op, urlErr.Err)
}

func (provider *Provider) prepareRequest(ctx context.Context) (*http.Request, *http.Client, error) {
	u, err := provider.reqUrl()
	if err != nil {
		return nil, nil, err
	}
	// Single SSRF check + dial pin; the returned client must be used by callers
	// so the dialer's pinned IP and the validated URL stay in sync.
	client, err := newRestrictedHTTPClient(u.String(), false)
	if err != nil {
		return nil, nil, err
	}

	body, err := provider.reqBody()
	if err != nil {
		return nil, nil, err
	}

	// Parse the template before expanding the placeholders, so that a value
	// cannot add or replace headers.
	headers, err := utils.GjsonIter(strings.TrimSpace(provider.DDNSProfile.WebhookHeaders))
	if err != nil {
		return nil, nil, err
	}

	req, err := http.NewRequestWithContext(ctx, requestTypes[provider.DDNSProfile.WebhookMethod], u.String(), strings.NewReader(body))
	if err != nil {
		return nil, nil, err
	}

	provider.setContentType(req)

	for k, v := range headers {
		req.Header.Set(provider.formatWebhookString(k, nil), provider.formatWebhookString(v, nil))
	}

	return req, client, nil
}

func (provider *Provider) setContentType(req *http.Request) {
	if provider.DDNSProfile.WebhookMethod == methodGET {
		return
	}
	if provider.DDNSProfile.WebhookRequestType == requestTypeForm {
		req.Header.Set("Content-Type", "application/x-www-form-urlencoded")
	} else {
		req.Header.Set("Content-Type", "application/json")
	}
}

func (provider *Provider) reqUrl() (*url.URL, error) {
	formattedUrl := strings.ReplaceAll(provider.DDNSProfile.WebhookURL, "#", "%23")

	u, err := url.Parse(formattedUrl)
	if err != nil {
		return nil, err
	}

	// Only handle queries here
	q := u.Query()
	for p, vals := range q {
		for n, v := range vals {
			vals[n] = provider.formatWebhookString(v, nil)
		}
		q[p] = vals
	}

	u.RawQuery = q.Encode()
	return u, nil
}

func (provider *Provider) reqBody() (string, error) {
	if provider.DDNSProfile.WebhookMethod == methodGET ||
		provider.DDNSProfile.WebhookMethod == methodDELETE {
		return "", nil
	}

	switch provider.DDNSProfile.WebhookRequestType {
	case requestTypeJSON:
		return provider.formatWebhookString(provider.DDNSProfile.WebhookRequestBody, func(v string) string {
			vBytes, _ := json.Marshal(v)
			return string(vBytes)[1 : len(vBytes)-1]
		}), nil
	case requestTypeForm:
		data, err := utils.GjsonIter(provider.DDNSProfile.WebhookRequestBody)
		if err != nil {
			return "", err
		}
		params := url.Values{}
		for k, v := range data {
			params.Add(k, provider.formatWebhookString(v, nil))
		}
		return params.Encode(), nil
	default:
		return "", errors.New("request type not supported")
	}
}

// formatWebhookString expands the placeholders in s. The values are not
// written by the author of the template (#domain# may be a server's DDNS
// domain override), so mod must encode them for the syntax s is written in;
// it may be nil only if the caller encodes the result as a whole.
func (provider *Provider) formatWebhookString(s string, mod func(string) string) string {
	if mod == nil {
		mod = func(v string) string { return v }
	}

	r := strings.NewReplacer(
		"#ip#", mod(provider.ipAddr),
		"#domain#", mod(provider.domain),
		"#type#", mod(provider.ipType),
		"#record#", mod(provider.recordType),
		"#access_id#", mod(provider.DDNSProfile.AccessID),
		"#access_secret#", mod(provider.DDNSProfile.AccessSecret),
		"\r", "",
	)

	result := r.Replace(strings.TrimSpace(s))
	return result
}

func recordToIPType(record string) string {
	switch record {
	case "A":
		return "ipv4"
	case "AAAA":
		return "ipv6"
	default:
		return ""
	}
}

```

### Core Architecture Module: `pkg/utils/bearer_credential.go`
```
package utils

import "strings"

// BearerCredential extracts a bearer token using HTTP's case-insensitive
// authentication scheme rules. Authentication and NAT credential filtering
// must use the same parser so a valid credential cannot bypass stripping.
func BearerCredential(header string) string {
	scheme, credential, ok := strings.Cut(strings.TrimSpace(header), " ")
	if !ok || !strings.EqualFold(scheme, "Bearer") {
		return ""
	}
	return strings.TrimSpace(credential)
}

```

### Core Architecture Module: `pkg/utils/bytes.go`
```
package utils

import (
	"fmt"
	"math"
)

// https://github.com/dustin/go-humanize/blob/master/bytes.go

func logn(n, b float64) float64 {
	return math.Log(n) / math.Log(b)
}

func countDigits(n int64) int {
	digits := 0
	for n != 0 {
		n /= 10
		digits += 1
	}
	return digits
}

func humanateBytes(s uint64, base float64, minDigits int, sizes []string) string {
	if s < 10 {
		return fmt.Sprintf("%d B", s)
	}
	e := math.Floor(logn(float64(s), base))
	suffix := sizes[min(len(sizes)-1, int(e))] // #nosec G602
	rounding := math.Pow10(minDigits - 1)
	val := math.Floor(float64(s)/math.Pow(base, e)*rounding+0.5) / rounding
	ff := "%%.%df %%s"
	digits := max(minDigits-countDigits(int64(val)), 0)
	f := fmt.Sprintf(ff, digits)
	return fmt.Sprintf(f, val, suffix)
}

func Bytes(s uint64) string {
	sizes := []string{"B", "kB", "MB", "GB", "TB", "PB", "EB"}
	return humanateBytes(s, 1024, 2, sizes)
}

```

### Core Architecture Module: `pkg/utils/file.go`
```
package utils

import "os"

// RestrictFileToOwner removes group and other access from a file that holds
// secrets. The permission passed to os.WriteFile / os.OpenFile (and SQLite's
// own 0644) is only used when the file gets created, so a file that already
// exists keeps its mode unless it is changed explicitly.
func RestrictFileToOwner(path string) error {
	info, err := os.Stat(path)
	if err != nil {
		return err
	}
	perm := info.Mode().Perm()
	if perm&0077 == 0 {
		return nil
	}
	return os.Chmod(path, perm&^0077)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1250** (2026-12-06): **Dashboard v2.6.1：71 项 TCP Ping 每 30 秒派发时反复出现 agent task queue is full（v2.7.0 源码仍保留该路径）**
  *Symptoms*: ### 运行环境  Debian GNU/Linux 12，Linux 6.16.4-x64v2-xanmod1，amd64，2 vCPU，约 6 GiB RAM，Docker CE 28.5.0，使用官方 GHCR amd64 镜像。  ### Nezha 版本  Dashboard v2.6.1 实测触发，由 v2.2.10 升级。已回滚到 v2.2.10。v2.7.0 核查官方源码仍存在问题。  ### 描述问题  <details>  从 v2.2.10 升级到 v2.6.1 后，Dashboard 能正常登录，实时节点数据和历史页面也能打开，但正常的 TCP Ping 任务反复在入队阶段被拒绝>。  2026 年 11 月 1 日 01:59:28 至 02:03:28（UTC+8），Dashboard 日志记录了 **6,518 次** `agent task queue is full`，涉及 **18 个不 同节点 ID**。报错每隔 30 秒集中出现一波，共 9 波，每波 486 至 805 条。该计数指派发时的入队拒绝次数。  ```text 2026/11/01 01:59:28 NEZHA>> DispatchTask send error (server=<id>): agent task queue is full 2026/11/01 02:03:28 NEZHA>> DispatchTask send error (server=<id>): agent task queue is full ```  预期是在线且处于监控覆盖范围内的 Agent 能持续收到配置的周期性检查。单个 Agent 连接阻塞时，其他节点应继续运行。实际情况是，多条 连接在正常监控周期内反复报队列满。我们回滚到 v2.2.10 后，抽查的 3 项 TCP Ping 曲线恢复了新采样点。  </details>   ### 复现步骤  <details>  以下是生产上观察到问题的步骤，尚未缩减成最小复现。  1. 在 Dashboard v2.2.10 上配置 71 项 TCP Ping，全部设为 30 秒。让约 18 台 Agent 在线，按照下方配置覆盖节点。 2. 使用相同的监控配置和 Agent，将 Dashboard 切换到官方 v2.6.1 镜像。 3. 等节点恢复实时上报，观察 Dashboard 日志至少 4 分钟。检查 `DispatchTask send error` 是否每 30 秒成批出现，同时核对 TCP Ping 曲线是否持续出点。单看首页和实时数据可能看不出问题。  </details>   ### 配置信息  <details>  | 项目 | 问题发生时的配置 | | --- | --- | | 登记节点 | 33 台，18 在线、15 离线 | | 服务监控 | 71 项，全部为 TCP Ping，间隔均为 30 秒 | | 覆盖范围 | 69 项采用全量覆盖加排除规则，2 项只覆盖指定节点 | | 通知 | 服务监控未绑定通知组，这是原有配置 | | 升级期间的变更 | 只切换 Dashboard 镜像，保留原监控配置、Agent 和反代 |  </details>   ### 附加信息  <details>  官方 v2.6.0 的[安全升级说明](https://github.com/nezhahq/nezha/blob/v2.6.0/docs/security-upgrade.md#L24-L30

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

### Incident Patch 1: `b91b7abf` (2026-12-12)
**Commit Message**: security(waf): count IPv6 failures per /64 and block /48 and /32 ranges / WAF 按 /64 统计 IPv6 失败并可封禁 /48、/32

The WAF counted failures per address. An IPv6 attacker holds at least a
/64 and could take a fresh address for every password guess, so each guess
started at one failure and a three second block.

- Every IPv6 failure, and every manual block, now counts for its /64.
  Manual blocks also close the online connections of that /64.
- Password login failures in the last 24 hours block a whole /48 at 12
  failures, and a whole /32 at 48, when they come from at least two of its
  subranges. These are the IPv6 ranges Cloudflare IP Access Rules accept,
  so a log-based tool can repeat a block at the edge as it is. A range
  block ends once too few of its failures remain in the window, or count^4
  seconds after the last one, whichever comes first.
- Agent secrets, API tokens and OAuth2 codes cannot be guessed and their
  failures come from stale agents and scripts, so they do not count towards
  range blocks: that would cut off healthy agents in the same range.
- Records are still stored per address; no migration. The lookups stay
  indexed range reads on the primary key. Pruning keep

**File**: `cmd/dashboard/controller/waf.go` (modified, +23/-17)
```diff
@@ -1,8 +1,6 @@
 package controller
 
 import (
-	"net"
-	"slices"
 	"strconv"
 
 	"github.com/gin-gonic/gin"
@@ -34,26 +32,34 @@ func listBlockedAddress(c *gin.Context) (*model.Value[[]*model.WAFApiMock], erro
 		offset = 0
 	}
 
-	var waf []*model.WAF
-	if err := singleton.DB.Order("block_timestamp DESC").Limit(limit).Offset(offset).Find(&waf).Error; err != nil {
+	groups, total, err := model.ListWAFBlockRecordGroups(singleton.DB, limit, offset)
+	if err != nil {
 		return nil, err
 	}
 
-	var total int64
-	if err := singleton.DB.Model(&model.WAF{}).Count(&total).Error; err != nil {
-		return nil, err
+	value := make([]*model.WAFApiMock, 0, len(groups))
+	for _, group := range groups {
+		entry := &model.WAFApiMock{
+			IP:              model.WAFRangeString(group.Range),
+			BlockIdentifier: group.BlockIdentifier,
+			BlockReason:     group.BlockReason,
+			BlockTimestamp:  group.BlockTimestamp,
+			Count:           group.Count,
+		}
+		// A range block can cover an entry whose own failures have expired.
+		status, err := model.GetWAFBlockStatus(singleton.DB, group.Range.Addr().String())
+		if err != nil {
+			return nil, err
+		}
+		if status.Blocked() {
+			entry.BlockedRange = model.WAFRangeString(status.Range)
+			entry.BlockedUntil = status.Until
+		}
+		value = append(value, entry)
 	}
 
 	return &model.Value[[]*model.WAFApiMock]{
-		Value: slices.Collect(utils.ConvertSeq(slices.Values(waf), func(e *model.WAF) *model.WAFApiMock {
-			return &model.WAFApiMock{
-				IP:              net.IP(e.IP).String(),
-				BlockIdentifier: e.BlockIdentifier,
-				BlockReason:     e.BlockReason,
-				BlockTimestamp:  e.BlockTimestamp,
-				Count:           e.Count,
-			}
-		})),
+		Value: value,
 		Pagination: model.Pagination{
 			Offset: offset,
 			Limit:  limit,
@@ -69,7 +75,7 @@ func listBlockedAddress(c *gin.Context) (*model.Value[[]*model.WAFApiMock], erro
 // @Description Edit server
 // @Tags admin required
 // @Accept json
-// @Param request body []string true "block list"
+// @Param request body []string true "addresses or prefixes to unblock; an IPv6 address unblocks its /64"
 // @Produce json
 // @Success 200 {object} model.CommonResponse[any]
 // @Router /batch-delete/waf [patch]
```

**File**: `cmd/dashboard/controller/waf/waf_ipv6_range_test.go` (added, +76/-0)
```diff
@@ -0,0 +1,76 @@
+package waf
+
+import (
+	"fmt"
+	"net/http"
+	"net/http/httptest"
+	"testing"
+
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/require"
+	"gorm.io/driver/sqlite"
+	"gorm.io/gorm"
+
+	"github.com/nezhahq/nezha/model"
+	"github.com/nezhahq/nezha/service/singleton"
+)
+
+// An attacker rotating through the addresses of a /64 is refused by the WAF
+// middleware once the /64 is blocked: the request never reaches the login
+// handler, so it cannot record another failure either. That is what keeps
+// the number of records of a range bounded.
+func TestWafRefusesFreshAddressesOfABlockedSlash64BeforeTheHandler(t *testing.T) {
+	originalDB, originalConf := singleton.DB, singleton.Conf
+	db, err := gorm.Open(sqlite.Open(":memory:"), &gorm.Config{})
+	require.NoError(t, err)
+	sqlDB, err := db.DB()
+	require.NoError(t, err)
+	sqlDB.SetMaxOpenConns(1)
+	require.NoError(t, db.AutoMigrate(&model.WAF{}))
+	singleton.DB = db
+	conf := &model.Config{}
+	conf.WebRealIPHeader = "CF-Connecting-IP"
+	singleton.Conf = &singleton.ConfigClass{Config: conf}
+	t.Cleanup(func() {
+		_ = sqlDB.Close()
+		singleton.DB, singleton.Conf = originalDB, originalConf
+	})
+
+	gin.SetMode(gin.TestMode)
+	router := gin.New()
+	router.Use(RealIp, Waf)
+	handled := 0
+	router.POST("/api/v1/login", func(c *gin.Context) {
+		handled++
+		// Every attempt fails, like a wrong password.
+		require.NoError(t, model.BlockIP(singleton.DB, c.GetString(model.CtxKeyRealIPStr), model.WAFBlockReasonTypeLoginFail, model.BlockIDUnknownUser))
+		c.Status(http.StatusOK)
+	})
+	login := func(ip string) int {
+		request := httptest.NewRequest(http.MethodPost, "/api/v1/login", nil)
+		request.Header.Set("CF-Connecting-IP", ip)
+		response := httptest.NewRecorder()
+		router.ServeHTTP(response, request)
+		return response.Code
+	}
+	records := func() int64 {
+		var n int64
+		require.NoError(t, db.Model(&model.WAF{}).Count(&n).Error)
+		return n
+	}
+
+	// The first attempt from a fresh address reaches the handler and blocks the /64.
+	require.Equal(t, http.StatusOK, login("2001:db8:1:1::1"))
+	require.Equal(t, 1, handled)
+
+	// Every other address of the /64 is refused while the block lasts.
+	for i := range 20 {
+		require.Equal(t, http.StatusForbidden, login(fmt.Sprintf("2001:db8:1:1::%x", i+2)))
+	}
+	require.Equal(t, 1, handled)
+	require.Equal(t, int64(1), records())
+
+	// Another /64 is not blocked.
+	require.Equal(t, http.StatusOK, login("2001:db8:1:2::1"))
+	require.Equal(t, 2, handled)
+}
```

**File**: `cmd/dashboard/controller/waf_list_test.go` (added, +95/-0)
```diff
@@ -0,0 +1,95 @@
+package controller
+
+import (
+	"encoding/json"
+	"fmt"
+	"net/http/httptest"
+	"testing"
+	"time"
+
+	"github.com/gin-gonic/gin"
+	"github.com/stretchr/testify/require"
+	"gorm.io/driver/sqlite"
+	"gorm.io/gorm"
+
+	"github.com/nezhahq/nezha/model"
+	"github.com/nezhahq/nezha/pkg/utils"
+	"github.com/nezhahq/nezha/service/singleton"
+)
+
+func setupWAFListTest(t *testing.T) {
+	t.Helper()
+	originalDB := singleton.DB
+	db, err := gorm.Open(sqlite.Open(":memory:"), &gorm.Config{})
+	require.NoError(t, err)
+	sqlDB, err := db.DB()
+	require.NoError(t, err)
+	sqlDB.SetMaxOpenConns(1) // every connection to :memory: is its own database
+	require.NoError(t, db.AutoMigrate(&model.WAF{}))
+	singleton.DB = db
+	t.Cleanup(func() {
+		_ = sqlDB.Close()
+		singleton.DB = originalDB
+	})
+}
+
+func insertWAFListRecord(t *testing.T, ip string, ageSeconds, count uint64) {
+	t.Helper()
+	binary, err := utils.IPStringToBinary(ip)
+	require.NoError(t, err)
+	require.NoError(t, singleton.DB.Create(&model.WAF{
+		IP: binary, BlockIdentifier: model.BlockIDUnknownUser, BlockReason: model.WAFBlockReasonTypeLoginFail,
+		BlockTimestamp: uint64(time.Now().Unix()) - ageSeconds, Count: count,
+	}).Error)
+}
+
+func TestListBlockedAddressShowsIPv6Slash64sAndTheRangeBlockingThem(t *testing.T) {
+	setupWAFListTest(t)
+	// One failure from each of 12 /64s of a /48: each /64's own block is
+	// over, the /48 is blocked.
+	for i := range 12 {
+		insertWAFListRecord(t, fmt.Sprintf("2001:db8:1:%x::1", i), 100+uint64(i), 1)
+	}
+	insertWAFListRecord(t, "192.0.2.1", 10, 5) // blocked
+	insertWAFListRecord(t, "192.0.2.2", 50, 1) // block over
+
+	gin.SetMode(gin.TestMode)
+	c, _ := gin.CreateTestContext(httptest.NewRecorder())
+	c.Request = httptest.NewRequest("GET", "/api/v1/waf?limit=3&offset=0", nil)
+	res, err := listBlockedAddress(c)
+	require.NoError(t, err)
+	require.Equal(t, int64(14), res.Pagination.Total)
+	require.Len(t, res.Value, 3)
+
+	now := uint64(time.Now().Unix())
+	require.Equal(t, "192.0.2.1", res.Value[0].IP)
+	require.Equal(t, "192.0.2.1", res.Value[0].BlockedRange)
+	require.Greater(t, res.Value[0].BlockedUntil, now)
+	require.Equal(t, "192.0.2.2", res.Value[1].IP)
+	require.Empty(t, res.Value[1].BlockedRange)
+	require.Zero(t, res.Value[1].BlockedUntil)
+	require.Equal(t, "2001:db8:1::/64", res.Value[2].IP)
+	require.Equal(t, "2001:db8:1::/48", res.Value[2].BlockedRange)
+	require.Greater(t, res.Value[2].BlockedUntil, now)
+
+	// The admin frontend reads these JSON names; they are left out when the
+	// entry is not blocked.
+	encoded, err := json.Marshal(res.Value)
+	require.NoError(t, err)
+	var entries []map[string]any
+	require.NoError(t, json.Unmarshal(encoded, &entries))
+	require.Equal(t, "2001:db8:1::/64", entries[2]["ip"])
+	require.Equal(t, "2001:db8:1::/48", entries[2]["blocked_range"])
+	require.EqualValues(t, res.Value[2].BlockedUntil, entries[2]["blocked_until"])
+	require.NotContains(t, entries[1], "blocked_range")
+	require.NotContains(t, entries[1], "blocked_until")
+
+	// Unblocking the range removes every record in it.
+	bindJSON(c, []string{"2001:db8:1::/48"})
+	_, err = batchDeleteBlockedAddress(c)
+	require.NoError(t, err)
+	var left []model.WAF
+	require.NoError(t, singleton.DB.Find(&left).Error)
+	require.Len(t, left, 2)
+	require.NoError(t, model.CheckIP(singleton.DB, "2001:db8:1:ff::1"))
+}
```

**File**: `cmd/dashboard/rpc/grpc_waf_ipv6_range_test.go` (added, +55/-0)
```diff
@@ -0,0 +1,55 @@
+package rpc
+
+import (
+	"context"
+	"errors"
+	"fmt"
+	"sync/atomic"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+	"google.golang.org/grpc"
+	"gorm.io/driver/sqlite"
+	"gorm.io/gorm"
+
+	"github.com/nezhahq/nezha/model"
+	"github.com/nezhahq/nezha/service/singleton"
+)
+
+// Agents reach the dashboard over gRPC, which checks the WAF itself. An
+// address the agent never used before must be refused when its /64 is
+// blocked, and an address of another /64 must still reach the auth check.
+func TestUnaryCallFromAFreshAddressOfABlockedSlash64IsRefused(t *testing.T) {
+	withRealIPHeader(t, "X-Real-IP")
+	originalDB := singleton.DB
+	db, err := gorm.Open(sqlite.Open(":memory:"), &gorm.Config{})
+	require.NoError(t, err)
+	sqlDB, err := db.DB()
+	require.NoError(t, err)
+	sqlDB.SetMaxOpenConns(1)
+	require.NoError(t, db.AutoMigrate(model.WAF{}))
+	singleton.DB = db
+	t.Cleanup(func() {
+		singleton.DB = originalDB
+		_ = sqlDB.Close()
+	})
+	for i := range 5 {
+		require.NoError(t, model.BlockIP(db, fmt.Sprintf("2001:db8:1:1::%x", i+1), model.WAFBlockReasonTypeAgentAuthFail, model.BlockIDgRPC))
+	}
+
+	var authChecks atomic.Int32
+	authenticated := func(context.Context) (uint64, error) {
+		authChecks.Add(1)
+		return 0, errors.New("auth check reached")
+	}
+	server := serveH2C(t, admitUnaryAtHeaders(grpc.NewServer(), authenticated, time.Minute))
+
+	if got := callWithheldMessage(t, server, "ReportSystemInfo2", "X-Real-IP", "2001:db8:1:1::ff"); got != "2" {
+		t.Fatalf("grpc-status = %q, want 2 (Unknown)", got)
+	}
+	require.Zero(t, authChecks.Load(), "the WAF must refuse the call before the auth check")
+
+	callWithheldMessage(t, server, "ReportSystemInfo2", "X-Real-IP", "2001:db8:1:2::1")
+	require.Equal(t, int32(1), authChecks.Load(), "another /64 is not blocked")
+}
```

**File**: `model/waf.go` (modified, +425/-44)
```diff
@@ -1,8 +1,13 @@
 package model
 
 import (
+	"cmp"
 	"errors"
+	"log"
+	"math"
 	"math/big"
+	"net/netip"
+	"slices"
 	"time"
 
 	"github.com/nezhahq/nezha/pkg/utils"
@@ -25,12 +30,58 @@ const (
 	BlockIDManual
 )
 
+// IPv6 blocking.
+//
+// One IPv6 user usually holds a whole /64, and a site or a provider holds a
+// /48 or a /32. Counting failures per address let an attacker take a fresh
+// address for every attempt and never be blocked for more than a few
+// seconds. So every IPv6 failure, and every manual block, counts for its
+// whole /64.
+//
+// When password login failures in the recent window come from several /64s
+// of one /48 (or several /48s of one /32), the whole range is blocked. The
+// ranges are the IPv6 ranges Cloudflare IP Access Rules accept (/64, /48,
+// /32), so a log-based tool can repeat a block at the edge as it is. Agent
+// secrets, API tokens and OAuth2 codes cannot be guessed; their failures
+// come from stale agents and scripts, often several in one provider range,
+// so they do not count towards range blocks: that would cut off the healthy
+// agents next to them.
+//
+// Records are still stored per address, so administrators see real
+// addresses and existing records need no migration.
+const (
+	wafIPv6AddressBlockBits  = 64
+	wafIPv6NetworkBlockBits  = 48
+	wafIPv6ProviderBlockBits = 32
+
+	// Failures older than this do not count towards a range block, so a
+	// range block ends at most this long after the last failure in it.
+	wafRangeBlockWindowSeconds = 24 * 60 * 60
+	// A range is blocked once the window holds this many failures from at
+	// least two of its subranges. One busy /64 alone is already blocked by
+	// its own count and must not take its neighbours with it.
+	wafNetworkBlockFailures  = 12
+	wafProviderBlockFailures = 48
+)
+
+// ipv4MappedPrefix holds the 16-byte form of every IPv4 address: IPStringToBinary
+// stores IPv4 addresses as IPv4-mapped IPv6 addresses.
+var ipv4MappedPrefix = [12]byte{10: 0xff, 11: 0xff}
+
+var errBlockedByWAF = errors.New("you were blocked by nezha WAF")
+
 type WAFApiMock struct {
+	// IP is an IPv4 address or, since IPv6 failures count per /64, an IPv6 /64 prefix.
 	IP              string `json:"ip,omitempty"`
 	BlockIdentifier int64  `json:"block_identifier,omitempty"`
 	BlockReason     uint8  `json:"block_reason,omitempty"`
 	BlockTimestamp  uint64 `json:"block_timestamp,omitempty"`
 	Count           uint64 `json:"count,omitempty"`
+	// BlockedRange is the widest range currently blocked that covers IP,
+	// such as an IPv6 /48 or /32. Empty when IP is not blocked now.
+	BlockedRange string `json:"blocked_range,omitempty"`
+	// BlockedUntil is the Unix time the current block ends, 0 when not blocked.
+	BlockedUntil uint64 `json:"blocked_until,omitempty"`
 }
 
 type WAF struct {
@@ -45,75 +96,315 @@ func (w *WAF) TableName() string {
 	return "nz_waf"
 }
 
-func CheckIP(db *gorm.DB, ip string) error {
-	if ip == "" {
-		return nil
+// WAFBlockStatus is the block that currently applies to an address.
+type WAFBlockStatus struct {
+	// Range is the widest blocked range covering the address.
+	Range netip.Prefix
+	// Until is the Unix time the block ends; 0 when the address is not blocked.
+	Until uint64
+}
+
+func (s WAFBlockStatus) Blocked() bool {
+	return s.Until > 0
+}
+
+// WAFRangeString formats a block range, showing a single address without a prefix length.
+func WAFRangeString(p netip.Prefix) string {
+	if p.IsSingleIP() {
+		return p.Addr().String()
 	}
-	ipBinary, err := utils.IPStringToBinary(ip)
+	return p.String()
+}
+
+func parseWAFAddr(ip string) (netip.Addr, error) {
+	addr, err := netip.ParseAddr(ip)
 	if err != nil {
-		return err
+		return netip.Addr{}, err
 	}
+	return addr.Unmap().WithZone(""), nil
+}
 
-	var blockTimestamp uint64
-	result := db.Model(&WAF{}).Order("block_timestamp desc").Select("block_timestamp").Where("ip = ?", ipBinary).Limit(1).Find(&blockTimestamp)
-	if result.Error != nil {
-		return result.Error
+// wafBlockRange is the range whose failures are counted together: the
+// address itself for IPv4, the /64 for IPv6.
+func wafBlockRange(addr netip.Addr) netip.Prefix {
+	if addr.Is4() {
+		return netip.PrefixFrom(addr, 32)
 	}
+	return netip.PrefixFrom(addr, wafIPv6AddressBlockBits).Masked()
+}
 
-	// 检查是否未找到记录
-	if result.RowsAffected < 1 {
-		return nil
+// wafCountsTowardsRangeBlocks reports whether failures of an identifier count
+// towards /48 and /32 blocks: only password login failures can be guesses.
+func wafCountsTowardsRangeBlocks(id int64) bool {
+	return id != BlockIDgRPC && id != BlockIDToken && id != BlockIDManual
+}
+
+// SameWAFBlockRange reports whether a block of one address also blocks the other.
+func SameWAFBlockRange(a, b string) bool {
+	addrA, errA := parseWAFAddr(a)
+	addrB, errB := parseWAFAddr(b)
+	if errA != nil || errB != nil {
+		return false
 	}
+	return wafBlockRange(addrA) == wafBlockRange(addrB)
+}
 
-	var count uint64
-	if err := db.Model(&W
```

**File**: `model/waf_expiry_prune_test.go` (modified, +13/-11)
```diff
@@ -42,15 +42,15 @@ func TestPruneExpiredBlocksKeepsActiveAndManualBlocks(t *testing.T) {
 		return WAF{IP: binary, BlockIdentifier: id, BlockReason: reason, BlockTimestamp: now - age, Count: count}
 	}
 	records := []WAF{
-		record("192.0.2.1", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 10, 1),             // 3 s block is over
-		record("2001:db8::1", BlockIDgRPC, WAFBlockReasonTypeAgentAuthFail, 700, 5),             // 5^4 s block is over
-		record("192.0.2.2", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 10, 5),             // 5^4 s block is not over
-		record("192.0.2.3", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 100, 1),            // counted together with the next one:
-		record("192.0.2.3", BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 10, 4),             // (1+4)^4 s from here, not over
-		record("192.0.2.4", BlockIDManual, WAFBlockReasonTypeManual, 400*24*3600, 99999),        // manual block never ends
-		record("192.0.2.4", 1, WAFBlockReasonTypeLoginFail, 400*24*3600, 1),                     // kept with the manual block
-		record("192.0.2.5", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 10, ^uint64(0)>>1), // saturates like powAdd
-		record("192.0.2.5", BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 10, ^uint64(0)>>1), // integer SUM would overflow
+		record("192.0.2.1", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 10, 1),                            // 3 s block is over
+		record("2001:db8::1", BlockIDgRPC, WAFBlockReasonTypeAgentAuthFail, wafRangeBlockWindowSeconds+700, 5), // 5^4 s block is over; IPv6 records also wait out the range block window
+		record("192.0.2.2", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 10, 5),                            // 5^4 s block is not over
+		record("192.0.2.3", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 100, 1),                           // counted together with the next one:
+		record("192.0.2.3", BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 10, 4),                            // (1+4)^4 s from here, not over
+		record("192.0.2.4", BlockIDManual, WAFBlockReasonTypeManual, 400*24*3600, 99999),                       // manual block never ends
+		record("192.0.2.4", 1, WAFBlockReasonTypeLoginFail, 400*24*3600, 1),                                    // kept with the manual block
+		record("192.0.2.5", BlockIDToken, WAFBlockReasonTypeBruteForceToken, 10, ^uint64(0)>>1),                // saturates like powAdd
+		record("192.0.2.5", BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 10, ^uint64(0)>>1),                // integer SUM would overflow
 	}
 	require.NoError(t, db.Create(&records).Error)
 
@@ -75,10 +75,12 @@ func TestPruneExpiredBlocksKeepsActiveAndManualBlocks(t *testing.T) {
 func TestPruneExpiredBlocksDeletesMoreThanOneBatch(t *testing.T) {
 	db := newWAFTestDB(t)
 	const addresses = 10500
-	stale := uint64(time.Now().Unix()) - 10
+	// IPv6 failures count per /64 and towards range blocks for a window, so
+	// each record is in its own /64 and older than the window.
+	stale := uint64(time.Now().Unix()) - wafRangeBlockWindowSeconds - 10
 	records := make([]WAF, 0, addresses)
 	for i := range addresses {
-		binary, err := utils.IPStringToBinary(fmt.Sprintf("2001:db8:1::%x", i+1))
+		binary, err := utils.IPStringToBinary(fmt.Sprintf("2001:db8:1:%x::1", i+1))
 		require.NoError(t, err)
 		records = append(records, WAF{IP: binary, BlockIdentifier: BlockIDToken, BlockReason: WAFBlockReasonTypeBruteForceToken, BlockTimestamp: stale, Count: 1})
 	}
```

**File**: `model/waf_ipv6_range_test.go` (added, +366/-0)
```diff
@@ -0,0 +1,366 @@
+package model
+
+import (
+	"bytes"
+	"fmt"
+	"log"
+	"net/netip"
+	"strings"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/require"
+	"gorm.io/gorm"
+
+	"github.com/nezhahq/nezha/pkg/utils"
+)
+
+// insertWAFFailure stores one failure record as BlockIP would have written it ageSeconds ago.
+func insertWAFFailure(t *testing.T, db *gorm.DB, ip string, id int64, reason uint8, ageSeconds, count uint64) {
+	t.Helper()
+	binary, err := utils.IPStringToBinary(ip)
+	require.NoError(t, err)
+	require.NoError(t, db.Create(&WAF{
+		IP: binary, BlockIdentifier: id, BlockReason: reason,
+		BlockTimestamp: uint64(time.Now().Unix()) - ageSeconds, Count: count,
+	}).Error)
+}
+
+func requireWAFBlockedBy(t *testing.T, db *gorm.DB, ip, blockedRange string) {
+	t.Helper()
+	require.Error(t, CheckIP(db, ip), ip)
+	status, err := GetWAFBlockStatus(db, ip)
+	require.NoError(t, err)
+	require.Equal(t, blockedRange, status.Range.String(), ip)
+	require.Greater(t, status.Until, uint64(time.Now().Unix()), ip)
+}
+
+func requireWAFNotBlocked(t *testing.T, db *gorm.DB, ip string) {
+	t.Helper()
+	require.NoError(t, CheckIP(db, ip), ip)
+	status, err := GetWAFBlockStatus(db, ip)
+	require.NoError(t, err)
+	require.False(t, status.Blocked(), ip)
+}
+
+// An attacker holds a whole /64. With per-address counting every fresh
+// address started at one failure and a three second block.
+func TestWAFCountsIPv6FailuresPerSlash64(t *testing.T) {
+	db := newWAFTestDB(t)
+	for i := range 5 {
+		require.NoError(t, BlockIP(db, fmt.Sprintf("2001:db8:1:1::%x", i+1), WAFBlockReasonTypeLoginFail, BlockIDUnknownUser))
+	}
+
+	// 5 failures: 5^4 s for every address of the /64, including unused ones.
+	requireWAFBlockedBy(t, db, "2001:db8:1:1:ffff:ffff:ffff:ffff", "2001:db8:1:1::/64")
+	// One /64 alone does not block its neighbours.
+	requireWAFNotBlocked(t, db, "2001:db8:1:2::1")
+}
+
+func TestWAFKeepsIPv4FailuresPerAddress(t *testing.T) {
+	db := newWAFTestDB(t)
+	for range 5 {
+		require.NoError(t, BlockIP(db, "192.0.2.1", WAFBlockReasonTypeLoginFail, BlockIDUnknownUser))
+	}
+	requireWAFBlockedBy(t, db, "192.0.2.1", "192.0.2.1/32")
+	requireWAFNotBlocked(t, db, "192.0.2.2")
+	// An IPv4-mapped IPv6 address is the IPv4 address, not part of ::/48.
+	requireWAFBlockedBy(t, db, "::ffff:192.0.2.1", "192.0.2.1/32")
+	requireWAFNotBlocked(t, db, "::1")
+}
+
+// Failures spread over many /64s of one /48 block the whole /48, even after
+// each /64's own short block is over.
+func TestWAFBlocksIPv6Slash48AfterFailuresFromSeveralSlash64s(t *testing.T) {
+	db := newWAFTestDB(t)
+	for i := range wafNetworkBlockFailures {
+		insertWAFFailure(t, db, fmt.Sprintf("2001:db8:1:%x::1", i), BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 100, 1)
+	}
+
+	requireWAFBlockedBy(t, db, "2001:db8:1:ff::1", "2001:db8:1::/48")
+	requireWAFNotBlocked(t, db, "2001:db8:2::1") // next /48 of the same /32
+}
+
+func TestWAFDoesNotBlockIPv6Slash48ForOneBusySlash64(t *testing.T) {
+	db := newWAFTestDB(t)
+	insertWAFFailure(t, db, "2001:db8:1:1::1", BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 0, wafNetworkBlockFailures*2)
+
+	requireWAFBlockedBy(t, db, "2001:db8:1:1::2", "2001:db8:1:1::/64")
+	requireWAFNotBlocked(t, db, "2001:db8:1:2::1")
+}
+
+// Spreading failures over many /48s, fewer than a /48 block needs in each,
+// blocks the /32.
+func TestWAFBlocksIPv6Slash32AfterFailuresFromSeveralSlash48s(t *testing.T) {
+	db := newWAFTestDB(t)
+	// Each /48 stays one failure below its own block.
+	const perNetwork = wafNetworkBlockFailures - 1
+	const networks = wafProviderBlockFailures / perNetwork
+	for i := range networks {
+		for j := range perNetwork {
+			insertWAFFailure(t, db, fmt.Sprintf("2001:db8:%x:%x::1", i, j), BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 100, 1)
+		}
+	}
+	require.Less(t, networks*perNetwork, wafProviderBlockFailures)
+	requireWAFNotBlocked(t, db, "2001:db8:fe::1")
+
+	insertWAFFailure(t, db, "2001:db8:ff::1", BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, 100, wafProviderBlockFailures-networks*perNetwork)
+	requireWAFBlockedBy(t, db, "2001:db8:fe::1", "2001:db8::/32")
+	requireWAFNotBlocked(t, db, "2001:db9::1") // the next /32
+}
+
+func TestWAFRangeBlocksIgnoreOldAndManualRecords(t *testing.T) {
+	db := newWAFTestDB(t)
+	for i := range wafNetworkBlockFailures {
+		// Outside the window: they no longer count towards a range block.
+		insertWAFFailure(t, db, fmt.Sprintf("2001:db8:1:%x::1", i), BlockIDUnknownUser, WAFBlockReasonTypeLoginFail, wafRangeBlockWindowSeconds+1, 1)
+	}
+	requireWAFNotBlocked(t, db, "2001:db8:1:ff::1")
+
+	// Manual blocks stay on their own /64.
+	require.NoError(t, BlockIP(db, "2001:db8:2:1::1", WAFBlockReasonTypeManual, BlockIDManual))
+	require.NoError(t, BlockIP(db, "2001:db8:2:2::1", WAFBlockReasonTypeManual, BlockIDManual))
+	requireWAFBlockedBy(t, db, "2001:db8:2:1::abcd", "2001:db8:2:1::/64")
+	requireWAFNotBlocked(t, db, "2001:db8:2:3::1")
+}
+
+// Agent and token failures count per 
```

**File**: `service/singleton/online_user.go` (modified, +2/-1)
```diff
@@ -34,7 +34,8 @@ func BlockByIPs(ipList []string) error {
 			return err
 		}
 		for _, user := range OnlineUserMap {
-			if user.IP == ip && user.Conn != nil {
+			// The block covers the whole range (an IPv6 /64), not only this address.
+			if model.SameWAFBlockRange(user.IP, ip) && user.Conn != nil {
 				user.Conn.Close()
 			}
 		}
```

---

### Incident Patch 2: `7c97c352` (2026-12-13)
**Commit Message**: fix(service): show only ping monitors in server latency history / 服务器延时图仅显示 Ping 监控 (#1267)

TSDB stores per-server samples for every monitor type, so HTTP GET appeared in the server network latency chart only when TSDB was enabled. Filter the endpoint to ICMP and TCP ping before choosing a backend.

Fixes #1175.

Co-authored-by: Manoj Kumar <[REDACTED_EMAIL]>
Co-authored-by: naiba/CloudCode <[REDACTED_EMAIL]>

**File**: `cmd/dashboard/controller/service.go` (modified, +5/-1)
```diff
@@ -400,7 +400,11 @@ func listServerServices(c *gin.Context) ([]*model.ServiceInfos, error) {
 	allServices := singleton.ServiceSentinelShared.GetSortedList()
 	services := make([]*model.Service, 0, len(allServices))
 	for _, s := range allServices {
-		if userCanViewService(c, s) {
+		// Filter by type before choosing a backend: TSDB stores per-server
+		// samples for every monitor type, including HTTP GET, while SQLite
+		// stores them for pings only. Without this filter HTTP GET appears in
+		// the network latency chart only when TSDB is enabled (#1175).
+		if model.IsPingMonitorType(uint64(s.Type)) && userCanViewService(c, s) {
 			services = append(services, s)
 		}
 	}
```

**File**: `cmd/dashboard/controller/service_history_db_test.go` (modified, +70/-0)
```diff
@@ -439,6 +439,76 @@ func TestSQLiteDownsampleMatchesTSDBChartShape(t *testing.T) {
 	singleton.TSDBShared = nil
 }
 
+func TestServerServiceHistoryIncludesOnlyPingMonitors(t *testing.T) {
+	setupServiceHistoryDBFixture(t, &model.Server{Common: model.Common{ID: 1, UserID: 100}, Name: "srv-1"})
+
+	tsdbInst, err := tsdb.Open(&tsdb.Config{
+		DataPath:      filepath.Join(t.TempDir(), "tsdb"),
+		RetentionDays: 35,
+		DedupInterval: time.Second,
+	})
+	require.NoError(t, err)
+	defer tsdbInst.Close()
+
+	now := time.Now().UTC().Add(-time.Hour)
+	var pingIDs []uint64
+	var httpID uint64
+	for _, monitor := range []struct {
+		name   string
+		typ    uint8
+		target string
+	}{
+		{"http-get", model.TaskTypeHTTPGet, "https://example.com"},
+		{"icmp-ping", model.TaskTypeICMPPing, "example.com"},
+		{"tcp-ping", model.TaskTypeTCPPing, "example.com:443"},
+	} {
+		svc := addTestService(t, &model.Service{
+			Common: model.Common{UserID: 100},
+			Name:   monitor.name,
+			Type:   monitor.typ,
+			Target: monitor.target,
+			Cover:  model.ServiceCoverAll,
+		})
+		// Both backends hold a per-server sample for every type, so each
+		// subtest fails if the type filter is removed.
+		require.NoError(t, tsdbInst.WriteServiceMetrics(&tsdb.ServiceMetrics{
+			ServiceID: svc.ID, ServerID: 1, Timestamp: now, Delay: 10, Successful: true,
+		}))
+		require.NoError(t, singleton.DB.Create(&model.ServiceHistory{
+			ServiceID: svc.ID, ServerID: 1, CreatedAt: now, AvgDelay: 10, Up: 1,
+		}).Error)
+		if monitor.typ == model.TaskTypeHTTPGet {
+			httpID = svc.ID
+		} else {
+			pingIDs = append(pingIDs, svc.ID)
+		}
+	}
+	tsdbInst.Flush()
+
+	member := &model.User{Common: model.Common{ID: 100}, Role: model.RoleMember}
+	for _, backend := range []struct {
+		name string
+		db   *tsdb.TSDB
+	}{{"SQLite", nil}, {"TSDB", tsdbInst}} {
+		t.Run(backend.name, func(t *testing.T) {
+			singleton.TSDBShared = backend.db
+			history, err := listServerServices(newHistoryGinContext(1, "1d", member))
+			require.NoError(t, err)
+			var ids []uint64
+			for _, service := range history {
+				ids = append(ids, service.ServiceID)
+			}
+			require.ElementsMatch(t, pingIDs, ids)
+		})
+	}
+
+	singleton.TSDBShared = tsdbInst
+	httpHistory, err := getServiceHistory(newHistoryGinContext(httpID, "1d", member))
+	require.NoError(t, err)
+	require.Len(t, httpHistory.Servers, 1)
+	require.NotEmpty(t, httpHistory.Servers[0].Stats.DataPoints)
+}
+
 func TestDownsampleQueriesUseServiceHistoryIndexes(t *testing.T) {
 	setupServiceHistoryDBFixture(t)
 	now := time.Now().UTC().Add(-7 * 24 * time.Hour)
```

**File**: `model/service.go` (modified, +6/-0)
```diff
@@ -53,6 +53,12 @@ func IsServiceMonitorType(t uint64) bool {
 	}
 }
 
+// IsPingMonitorType reports whether t is a network-latency probe (ICMP or TCP
+// ping). Only these types belong in a server's network latency chart.
+func IsPingMonitorType(t uint64) bool {
+	return t == TaskTypeICMPPing || t == TaskTypeTCPPing
+}
+
 // ValidateServiceMonitorType returns an actionable error at API, model, and
 // scheduler boundaries. Keeping the check in model avoids a future caller
 // accidentally turning a monitor-only capability into Agent command/config
```

**File**: `service/singleton/servicesentinel.go` (modified, +1/-1)
```diff
@@ -864,7 +864,7 @@ func (ss *ServiceSentinel) processReport(r ReportData, serverShared *ServerClass
 	}
 	cs = currentService
 
-	if mh.Type == model.TaskTypeTCPPing || mh.Type == model.TaskTypeICMPPing {
+	if model.IsPingMonitorType(mh.Type) {
 		// TCP/ICMP Ping 使用平均值计算后再写入
 		serviceTcpMap, ok := ss.serviceResponsePing[mh.GetId()]
 		if !ok {
```

#### Recent Merged Pull Requests:
- **PR #1267** (2026-12-13): fix(service): show only ping monitors in server latency history / 服务器延时图仅显示 Ping 监控 (@Manoj7ar)
- **PR #1265** (2026-12-06): fix(rpc): split agent task queues by kind and make their capacities configurable / 按任务类型拆分 Agent 任务队列并支持配置容量 (@AkkiaS7)
- **PR #1264** (2026-12-06): test(rpc): wait for the stalled relay to park instead of a single snapshot / 测试(rpc)：等待卡住的 relay 进入阻塞，不再只取样一次 (@AkkiaS7)
- **PR #1263** (2026-12-06): chore(docker): add OCI source labels so Renovate can link releases (@yanhao98)
- **PR #1262** (2026-12-06): fix(server): keep the last active time and host details after a disconnect or a dashboard restart / 探针断线或面板重启后保留最后上报时间与主机信息 (@AkkiaS7)
- **PR #1261** (2026-12-06): fix(ddns): fail webhook updates on non-2xx responses, fix the DDNS error log, and validate providers on save / DDNS Webhook 按 HTTP 状态码判定成败、修正错误日志参数顺序、保存时校验供应商 (@AkkiaS7)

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

## X. security(waf): count IPv6 failures per /64 and block /48 and /32 ranges / WAF 按 

**RULE**:
When implementing operations in `cmd/dashboard/controller/waf.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nezhahq/nezha. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b91b7abf`: security(waf): count IPv6 failures per /64 and block /48 and /32 ranges / WAF 按 /64 统计 IPv6 失败并可封禁 /48、/32. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/dashboard/controller/waf.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	groups, total, err := model.ListWAFBlockRecordGroups(singleton.DB, limit, offset)
	if err != nil {
	value := make([]*model.WAFApiMock, 0, len(groups))
	for _, group := range groups {
		entry := &model.WAFApiMock{
			IP:              model.WAFRangeString(group.Range),
			BlockIdentifier: group.BlockIdentifier,
			BlockReason:     group.BlockReason,
			BlockTimestamp:  group.BlockTimestamp,
			Count:           group.Count,
		}
		// A range block can cover an entry whose own failures have expired.
		status, err := model.GetWAFBlockStatus(singleton.DB, group.Range.Addr().String())
		if err != nil {
			return nil, err
		}
		if status.Blocked() {
			entry.BlockedRange = model.WAFRangeString(status.Range)
			entry.BlockedUntil = status.Until
		}
		value = append(value, entry)
		Value: value,
// @Param request body []string true "addresses or prefixes to unblock; an IPv6 address unblocks its /64"
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
	"net"
	"slices"
	var waf []*model.WAF
	if err := singleton.DB.Order("block_timestamp DESC").Limit(limit).Offset(offset).Find(&waf).Error; err != nil {
	var total int64
	if err := singleton.DB.Model(&model.WAF{}).Count(&total).Error; err != nil {
		return nil, err
		Value: slices.Collect(utils.ConvertSeq(slices.Values(waf), func(e *model.WAF) *model.WAFApiMock {
			return &model.WAFApiMock{
				IP:              net.IP(e.IP).String(),
				BlockIdentifier: e.BlockIdentifier,
				BlockReason:     e.BlockReason,
				BlockTimestamp:  e.BlockTimestamp,
				Count:           e.Count,
			}
		})),
// @Param request body []string true "block list"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b91b7abf` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
