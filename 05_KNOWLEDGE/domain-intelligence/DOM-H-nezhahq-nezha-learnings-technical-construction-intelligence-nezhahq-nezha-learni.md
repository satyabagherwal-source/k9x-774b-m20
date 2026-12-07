# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: nezhahq-nezha-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nezhahq-nezha-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T01:01:18.515Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nezhahq-nezha-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nezhahq-nezha-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T01:01:18.515Z`  
> **Learning ID**: `LEARN-EVO-nezhahq-nezha-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nezhahq-nezha-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nezhahq-nezha-learnings.md`  
> **Source**: github ([https://github.com/nezhahq/nezha](https://github.com/nezhahq/nezha))  
> **Source Version**: `7f68973a`  
> **License**: WTFPL  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T01:01:09.132Z  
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
> **Harvest Timestamp**: 2026-12-07T01:01:08.954Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nezhahq/nezha`
- **Description**: :trollface: Self-hosted, lightweight server and website monitoring and O&M tool
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 10453 stars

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

### Incident Patch 1: `166a1701` (2026-12-06)
**Commit Message**: security: server-limited tokens' cover-all tasks reached servers added later

A server-limited API token could store a cover-all cron, service monitor
or alert rule whose deny-list excluded every out-of-whitelist server that
existed at write time. The scheduler has no token context, so a server
enrolled later also ran the command. Such writes are now stored as an
explicit list of the servers the token reaches at write time. Dashboard
sessions and unscoped tokens keep dynamic cover-all.

Reported by @draarivpatel-ui (GHSA-53gj-x4j5-53vc).

Co-authored-by: naiba/CloudCode <[REDACTED_EMAIL]>

**File**: `cmd/dashboard/controller/alertrule.go` (modified, +2/-0)
```diff
@@ -244,6 +244,8 @@ func validateRule(c *gin.Context, r *model.AlertRule) error {
 	} else {
 		return singleton.Localizer.ErrorT("need to configure at least a single rule")
 	}
+	// 受限 PAT 的 CoverAll 必须固化为写入时可达的服务器（GHSA-53gj-x4j5-53vc）。
+	pinAlertRuleCoverAllForLimitedPAT(c, r)
 
 	if !singleton.CronShared.CheckPermission(c, slices.Values(r.FailTriggerTasks)) {
 		return singleton.Localizer.ErrorT("permission denied")
```

**File**: `cmd/dashboard/controller/cover_all_limited_pat_pinning_test.go` (added, +193/-0)
```diff
@@ -0,0 +1,193 @@
+package controller
+
+import (
+	"bytes"
+	"context"
+	"encoding/json"
+	"fmt"
+	"net/http"
+	"net/http/httptest"
+	"testing"
+	"time"
+
+	"github.com/stretchr/testify/assert"
+	"github.com/stretchr/testify/require"
+
+	"github.com/nezhahq/nezha/model"
+	pb "github.com/nezhahq/nezha/proto"
+	"github.com/nezhahq/nezha/service/singleton"
+)
+
+// GHSA-53gj-x4j5-53vc: a server-limited PAT could store a *CoverAll resource
+// whose deny-list covered every out-of-whitelist server that existed at write
+// time. The runtime has no PAT context, so servers added later were covered
+// too. These tests pin that such writes are frozen to the servers the PAT can
+// reach at write time.
+
+type cronTaskCaptureStream struct {
+	pb.NezhaService_RequestTaskServer
+	sent chan *pb.Task
+}
+
+func (s *cronTaskCaptureStream) Context() context.Context { return context.Background() }
+func (s *cronTaskCaptureStream) Send(task *pb.Task) error {
+	select {
+	case s.sent <- task:
+	default:
+	}
+	return nil
+}
+
+func newLimitedCronPAT(id uint64) *model.APIToken {
+	tok := &model.APIToken{ID: id, UserID: 100}
+	tok.SetScopes([]string{model.ScopeCronWrite, model.ScopeCronExec})
+	tok.SetServerIDs([]uint64{1})
+	return tok
+}
+
+func postJSONExpectSuccess(t *testing.T, r http.Handler, method, path string, form any) {
+	t.Helper()
+	body, err := json.Marshal(form)
+	require.NoError(t, err)
+	w := httptest.NewRecorder()
+	req := httptest.NewRequest(method, path, bytes.NewReader(body))
+	req.Header.Set("Content-Type", "application/json")
+	r.ServeHTTP(w, req)
+	success, errMsg := decodeCommonResponseError(t, w.Body.Bytes())
+	require.True(t, success, "request must be accepted: %s", errMsg)
+}
+
+func attachCaptureStream(t *testing.T, id uint64) *cronTaskCaptureStream {
+	t.Helper()
+	s, ok := singleton.ServerShared.Get(id)
+	require.True(t, ok)
+	stream := &cronTaskCaptureStream{sent: make(chan *pb.Task, 1)}
+	s.SetTaskStream(stream)
+	return stream
+}
+
+func enrolOwnerServerAfterWrite(id uint64) *cronTaskCaptureStream {
+	later := &model.Server{}
+	later.ID = id
+	later.SetUserID(100)
+	stream := &cronTaskCaptureStream{sent: make(chan *pb.Task, 1)}
+	later.SetTaskStream(stream)
+	singleton.ServerShared.InsertForTest(later)
+	return stream
+}
+
+func assertCronFanout(t *testing.T, stored *model.Cron, wantOnWhitelisted bool, outside *cronTaskCaptureStream, inside *cronTaskCaptureStream) {
+	t.Helper()
+	singleton.CronTrigger(stored)()
+	select {
+	case task := <-inside.sent:
+		assert.Equal(t, stored.Command, task.GetData())
+	case <-time.After(time.Second):
+		if wantOnWhitelisted {
+			t.Fatal("whitelisted server 1 must still receive the task")
+		}
+	}
+	select {
+	case task := <-outside.sent:
+		t.Fatalf("server 3 enrolled after the write, outside the PAT whitelist, received type=%d data=%q", task.GetType(), task.GetData())
+	case <-time.After(300 * time.Millisecond):
+	}
+}
+
+func TestCreateCron_LimitedPATCoverAllDoesNotReachPostWriteServers(t *testing.T) {
+	setupCoverPATFixture(t)
+	r := coverPATRouter(t, newLimitedCronPAT(410), commonHandler(createCron))
+
+	postJSONExpectSuccess(t, r, http.MethodPost, "/api/v1/cron", model.CronForm{
+		TaskType: model.CronTypeCronTask, Name: "limited", Scheduler: "@every 1m",
+		Command: "echo must-stay-on-server-1", Servers: []uint64{2}, Cover: model.CronCoverAll,
+	})
+
+	var stored model.Cron
+	require.NoError(t, singleton.DB.First(&stored).Error)
+	assert.Equal(t, uint8(model.CronCoverIgnoreAll), stored.Cover)
+	assert.Equal(t, []uint64{1}, stored.Servers)
+
+	inside := attachCaptureStream(t, 1)
+	outside := enrolOwnerServerAfterWrite(3)
+	assertCronFanout(t, &stored, true, outside, inside)
+}
+
+func TestUpdateCron_LimitedPATCoverAllDoesNotReachPostWriteServers(t *testing.T) {
+	setupCoverPATFixture(t)
+	existing := model.Cron{
+		Common: model.Common{UserID: 100}, TaskType: model.CronTypeCronTask, Name: "existing",
+		Scheduler: "@every 1m", Command: "echo old", Cover: model.CronCoverIgnoreAll, Servers: []uint64{1},
+	}
+	require.NoError(t, singleton.DB.Create(&existing).Error)
+
+	r := coverPATRouter(t, newLimitedCronPAT(411), commonHandler(updateCron))
+	r.PATCH("/api/v1/cron/:id", commonHandler(updateCron))
+	postJSONExpectSuccess(t, r, http.MethodPatch, fmt.Sprintf("/api/v1/cron/%d", existing.ID), model.CronForm{
+		TaskType: model.CronTypeCronTask, Name: "existing", Scheduler: "@every 1m",
+		Command: "echo must-stay-on-server-1", Servers: []uint64{2}, Cover: model.CronCoverAll,
+	})
+
+	var stored model.Cron
+	require.NoError(t, singleton.DB.First(&stored, existing.ID).Error)
+	assert.Equal(t, uint8(model.CronCoverIgnoreAll), stored.Cover)
+	assert.Equal(t, []uint64{1}, stored.Servers)
+
+	inside := attachCaptureStream(t, 1)
+	outside := enrolOwnerServerAfterWrite(3)
+	assertCronFanout(t, &stored, true, outside, inside)
+}
+
+// Dashboard sessions keep the dynamic CoverAll semantics: only PAT writes
+// are pinned.
+func TestCreateCron_SessionCoverAllStaysDynam
```

**File**: `cmd/dashboard/controller/cron.go` (modified, +4/-0)
```diff
@@ -73,6 +73,8 @@ func createCron(c *gin.Context) (uint64, error) {
 	if err := rejectImplicitCoverForLimitedPAT(c, cf.Cover, cf.Servers); err != nil {
 		return 0, err
 	}
+	// 受限 PAT 的 CoverAll 必须固化为写入时可达的服务器（GHSA-53gj-x4j5-53vc）。
+	cf.Cover, cf.Servers = pinCronCoverAllForLimitedPAT(c, cf.Cover, cf.Servers, getUid(c))
 
 	if err := assertOwnsNotificationGroup(c, cf.NotificationGroupID); err != nil {
 		return 0, err
@@ -172,6 +174,8 @@ func updateCron(c *gin.Context) (any, error) {
 	if err := rejectImplicitCoverForLimitedPATWithOwner(c, cf.Cover, cf.Servers, cr.GetUserID()); err != nil {
 		return nil, err
 	}
+	// 受限 PAT 的 CoverAll 必须固化为写入时可达的服务器（GHSA-53gj-x4j5-53vc）。
+	cf.Cover, cf.Servers = pinCronCoverAllForLimitedPAT(c, cf.Cover, cf.Servers, cr.GetUserID())
 
 	if err := assertOwnsNotificationGroup(c, cf.NotificationGroupID); err != nil {
 		return nil, err
```

**File**: `cmd/dashboard/controller/permissions.go` (modified, +63/-0)
```diff
@@ -201,6 +201,69 @@ func denyListCoversAllOwnerServersOutsidePATWhitelist(c *gin.Context, ownerUID u
 	return model.DenyListSafeForLimitedPAT(tok, ownerUID, denyIDs)
 }
 
+// limitedPATCoverAllTargets freezes a *CoverAll write by a server-limited PAT
+// into the explicit list of servers it reaches at write time. Call it only
+// after the deny-list passed assertPATCoverFanoutWithinWhitelist. ok is false
+// for dashboard sessions and unscoped PATs, which keep dynamic CoverAll.
+//
+// GHSA-53gj-x4j5-53vc: the write-time deny-list check cannot see servers added
+// later, and the runtime has no PAT context. Storing CoverAll for a limited PAT
+// let a later server outside its whitelist run the cron command.
+func limitedPATCoverAllTargets(c *gin.Context, ownerUID uint64, denyServers []uint64) (targets []uint64, ok bool) {
+	if !patHasServerWhitelist(c) {
+		return nil, false
+	}
+	return model.CoverAllTargetsForLimitedPAT(patAccessorFromContext(c), ownerUID, denyServers)
+}
+
+// pinCronCoverAllForLimitedPAT stores a limited PAT's CronCoverAll as
+// CronCoverIgnoreAll with an explicit allow-list (GHSA-53gj-x4j5-53vc).
+func pinCronCoverAllForLimitedPAT(c *gin.Context, cover uint8, servers []uint64, ownerUID uint64) (uint8, []uint64) {
+	if cover != model.CronCoverAll {
+		return cover, servers
+	}
+	targets, ok := limitedPATCoverAllTargets(c, ownerUID, servers)
+	if !ok {
+		return cover, servers
+	}
+	return model.CronCoverIgnoreAll, targets
+}
+
+// pinServiceCoverAllForLimitedPAT is the service-monitor analogue.
+func pinServiceCoverAllForLimitedPAT(c *gin.Context, ss *model.Service) {
+	if ss.Cover != model.ServiceCoverAll {
+		return
+	}
+	targets, ok := limitedPATCoverAllTargets(c, ss.GetUserID(), skipServersToDenyList(ss.SkipServers))
+	if !ok {
+		return
+	}
+	ss.Cover = model.ServiceCoverIgnoreAll
+	ss.SkipServers = make(map[uint64]bool, len(targets))
+	for _, id := range targets {
+		ss.SkipServers[id] = true
+	}
+}
+
+// pinAlertRuleCoverAllForLimitedPAT is the alert-rule analogue. A pinned
+// rule matters because alert-trigger crons run on the server that fired it.
+func pinAlertRuleCoverAllForLimitedPAT(c *gin.Context, r *model.AlertRule) {
+	for _, rule := range r.Rules {
+		if rule == nil || rule.Cover != model.RuleCoverAll {
+			continue
+		}
+		targets, ok := limitedPATCoverAllTargets(c, r.GetUserID(), skipServersToDenyList(rule.Ignore))
+		if !ok {
+			return
+		}
+		rule.Cover = model.RuleCoverIgnoreAll
+		rule.Ignore = make(map[uint64]bool, len(targets))
+		for _, id := range targets {
+			rule.Ignore[id] = true
+		}
+	}
+}
+
 // coverMode 抽象「cover 字段在 dispatch 时如何解读 servers 字段」。
 //
 // 写侧 rejectImplicit* 与运行时 manual/batch-delete 入口共用同一条 PAT 收口
```

**File**: `cmd/dashboard/controller/service.go` (modified, +2/-0)
```diff
@@ -809,6 +809,8 @@ func validateServers(c *gin.Context, ss *model.Service) error {
 	if err := rejectImplicitServiceCoverForLimitedPAT(c, ss.Cover, ss.SkipServers, ss.GetUserID()); err != nil {
 		return err
 	}
+	// 受限 PAT 的 CoverAll 必须固化为写入时可达的服务器（GHSA-53gj-x4j5-53vc）。
+	pinServiceCoverAllForLimitedPAT(c, ss)
 
 	if !singleton.CronShared.CheckPermission(c, slices.Values(ss.FailTriggerTasks)) {
 		return singleton.Localizer.ErrorT("permission denied")
```

**File**: `model/server.go` (modified, +33/-0)
```diff
@@ -904,6 +904,39 @@ func DenyListSafeForLimitedPAT(tok APITokenAccessor, ownerUID uint64, denyServer
 	return true
 }
 
+// CoverAllTargetsForLimitedPAT returns the servers a *CoverAll resource
+// written by a server-limited PAT reaches now: the owner's fan-out set minus
+// denyServers, kept only where the PAT can access the server. ok is false
+// when the caller is not a server-limited PAT, so the resource keeps its
+// dynamic CoverAll semantics.
+//
+// GHSA-53gj-x4j5-53vc: DenyListSafeForLimitedPAT only proves containment for
+// the servers that exist at write time. The runtime (CronTrigger,
+// DispatchTask, alert evaluation) has no PAT context and covers every server
+// added later. A limited PAT write must therefore be stored as this explicit
+// allow-list, never as CoverAll.
+func CoverAllTargetsForLimitedPAT(tok APITokenAccessor, ownerUID uint64, denyServers []uint64) (targets []uint64, ok bool) {
+	if tok == nil {
+		return nil, false
+	}
+	if wl, isView := tok.(APITokenWhitelistView); isView && len(wl.ServerIDs()) == 0 {
+		return nil, false
+	}
+	denySet := make(map[uint64]struct{}, len(denyServers))
+	for _, id := range denyServers {
+		denySet[id] = struct{}{}
+	}
+	targets = make([]uint64, 0)
+	for _, id := range ownerEffectiveFanoutServerIDs(ownerUID) {
+		if _, denied := denySet[id]; denied || !tok.CanAccessServer(id) {
+			continue
+		}
+		targets = append(targets, id)
+	}
+	slices.Sort(targets)
+	return slices.Compact(targets), true
+}
+
 // ownerEffectiveFanoutServerIDs returns the server set the runtime dispatch
 // will actually fan out to for a resource owned by ownerUID. Admin owners
 // short-circuit cronCanSendToServer / canSendServiceTask via userIsAdmin,
```

---

### Incident Patch 2: `e9e09ec1` (2026-12-06)
**Commit Message**: fix(ddns): fail webhook updates on non-2xx responses, fix the DDNS error log, and validate providers on save / DDNS Webhook 按 HTTP 状态码判定成败、修正错误日志参数顺序、保存时校验供应商 (#1261)

Co-authored-by: AkkiaS7 <[REDACTED_EMAIL]>
Co-authored-by: naiba/CloudCode <[REDACTED_EMAIL]>

**File**: `cmd/dashboard/controller/ddns.go` (modified, +19/-0)
```diff
@@ -71,6 +71,10 @@ func createDDNS(c *gin.Context) (uint64, error) {
 		return 0, singleton.Localizer.ErrorT("the retry count must be an integer between 1 and 10")
 	}
 
+	if err := validateDDNSProvider(df.Provider); err != nil {
+		return 0, err
+	}
+
 	p.UserID = getUid(c)
 	p.Name = df.Name
 	enableIPv4 := df.EnableIPv4
@@ -132,6 +136,10 @@ func updateDDNS(c *gin.Context) (any, error) {
 		return nil, singleton.Localizer.ErrorT("the retry count must be an integer between 1 and 10")
 	}
 
+	if err := validateDDNSProvider(df.Provider); err != nil {
+		return nil, err
+	}
+
 	ddnsWriteMu.Lock()
 	defer ddnsWriteMu.Unlock()
 
@@ -225,6 +233,17 @@ func batchDeleteDDNS(c *gin.Context) (any, error) {
 	return nil, nil
 }
 
+// validateDDNSProvider rejects a provider the dashboard cannot run, which
+// would otherwise only surface as a failed DDNS update later on. Profiles
+// stored before this check keep loading as they are; they only have to name a
+// supported provider when they are saved again.
+func validateDDNSProvider(provider string) error {
+	if !slices.Contains(model.ProviderList[:], provider) {
+		return singleton.Localizer.ErrorT("unsupported DDNS provider")
+	}
+	return nil
+}
+
 // List DDNS Providers
 // @Summary List DDNS providers
 // @Schemes
```

**File**: `cmd/dashboard/controller/ddns_provider_validation_test.go` (added, +124/-0)
```diff
@@ -0,0 +1,124 @@
+package controller
+
+import (
+	"io/fs"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/nezhahq/nezha/model"
+	"github.com/nezhahq/nezha/pkg/i18n"
+	"github.com/nezhahq/nezha/service/singleton"
+)
+
+func ddnsFormWithProvider(provider string) model.DDNSForm {
+	return model.DDNSForm{Name: "home", Provider: provider, MaxRetries: 1, Domains: []string{"home.example.com"}}
+}
+
+// setupDDNSProviderTest is setupTenancyTest on a single connection: every
+// further connection would be another empty :memory: database.
+func setupDDNSProviderTest(t *testing.T) {
+	t.Helper()
+	t.Cleanup(setupTenancyTest(t))
+	sqlDB, err := singleton.DB.DB()
+	require.NoError(t, err)
+	sqlDB.SetMaxOpenConns(1)
+}
+
+func countDDNSProfiles(t *testing.T) int64 {
+	t.Helper()
+	var rows int64
+	require.NoError(t, singleton.DB.Model(&model.DDNSProfile{}).Count(&rows).Error)
+	return rows
+}
+
+func TestCreateDDNSRejectsUnsupportedProvider(t *testing.T) {
+	setupDDNSProviderTest(t)
+
+	for _, provider := range []string{"", "bogus", "Webhook", " webhook", "cloudflare "} {
+		_, err := createDDNS(ctxAsMemberWithBody(10, ddnsFormWithProvider(provider)))
+		require.ErrorContains(t, err, "unsupported DDNS provider", "provider %q", provider)
+	}
+	require.Zero(t, countDDNSProfiles(t), "a rejected profile must not be stored")
+	require.Empty(t, singleton.DDNSShared.GetSortedList(), "a rejected profile must not be registered")
+}
+
+func TestCreateDDNSAcceptsEverySupportedProvider(t *testing.T) {
+	setupDDNSProviderTest(t)
+
+	for _, provider := range model.ProviderList {
+		id, err := createDDNS(ctxAsMemberWithBody(10, ddnsFormWithProvider(provider)))
+		require.NoError(t, err, "provider %q", provider)
+		stored, ok := singleton.DDNSShared.Get(id)
+		require.True(t, ok)
+		require.Equal(t, provider, stored.Provider)
+	}
+	require.EqualValues(t, len(model.ProviderList), countDDNSProfiles(t))
+}
+
+func TestUpdateDDNSRejectsUnsupportedProvider(t *testing.T) {
+	profile := setupDDNSUpdateDeleteTest(t)
+
+	_, err := updateDDNS(updateDDNSContext(profile.ID, ddnsFormWithProvider("bogus")))
+	require.ErrorContains(t, err, "unsupported DDNS provider")
+
+	var stored model.DDNSProfile
+	require.NoError(t, singleton.DB.First(&stored, profile.ID).Error)
+	require.Equal(t, model.ProviderWebHook, stored.Provider, "a rejected update must not be stored")
+	registered, ok := singleton.DDNSShared.Get(profile.ID)
+	require.True(t, ok)
+	require.Equal(t, model.ProviderWebHook, registered.Provider, "a rejected update must not be registered")
+
+	_, err = updateDDNS(updateDDNSContext(profile.ID, ddnsFormWithProvider(model.ProviderCloudflare)))
+	require.NoError(t, err)
+	require.NoError(t, singleton.DB.First(&stored, profile.ID).Error)
+	require.Equal(t, model.ProviderCloudflare, stored.Provider)
+}
+
+// A profile stored before the check, with a provider the dashboard does not
+// know, is still listed as it is and can be fixed by saving a supported one.
+func TestStoredProfileWithUnsupportedProviderStaysUsable(t *testing.T) {
+	setupDDNSProviderTest(t)
+
+	legacy := &model.DDNSProfile{Common: model.Common{UserID: 10}, Name: "legacy", Provider: "bogus",
+		MaxRetries: 1, Domains: []string{"home.example.com"}}
+	require.NoError(t, singleton.DB.Create(legacy).Error)
+	singleton.DDNSShared.Update(legacy)
+
+	listed, err := listDDNS(ctxAs(10, model.RoleMember))
+	require.NoError(t, err)
+	require.Len(t, listed, 1)
+	require.Equal(t, "bogus", listed[0].Provider)
+
+	_, err = updateDDNS(updateDDNSContext(legacy.ID, ddnsFormWithProvider(model.ProviderDummy)))
+	require.NoError(t, err)
+	var stored model.DDNSProfile
+	require.NoError(t, singleton.DB.First(&stored, legacy.ID).Error)
+	require.Equal(t, model.ProviderDummy, stored.Provider)
+}
+
+func TestUnsupportedDDNSProviderErrorIsTranslated(t *testing.T) {
+	old := singleton.Localizer
+	t.Cleanup(func() { singleton.Localizer = old })
+
+	for lang, want := range map[string]string{
+		"en_US": "unsupported DDNS provider",
+		"zh_CN": "不支持的 DDNS 供应商",
+		"zh_TW": "不支援的 DDNS 供應商",
+	} {
+		singleton.Localizer = i18n.NewLocalizer(lang, "nezha", "translations", i18n.Translations)
+		require.EqualError(t, validateDDNSProvider("bogus"), want, lang)
+	}
+
+	// Every catalogue shipped with the dashboard translates the message.
+	entries, err := fs.ReadDir(i18n.Translations, "translations")
+	require.NoError(t, err)
+	require.NotEmpty(t, entries)
+	for _, entry := range entries {
+		if !entry.IsDir() || entry.Name() == "en_US" {
+			continue
+		}
+		singleton.Localizer = i18n.NewLocalizer(entry.Name(), "nezha", "translations", i18n.Translations)
+		require.NotEqual(t, "unsupported DDNS provider", validateDDNSProvider("bogus").Error(), entry.Name())
+	}
+}
```

**File**: `pkg/ddns/webhook/webhook.go` (modified, +12/-1)
```diff
@@ -40,6 +40,10 @@ var requestTypes = map[uint8]string{
 
 var errInvalidURL = errors.New("invalid webhook URL")
 
+// newRestrictedHTTPClient is swapped out by tests only, to reach a local test
+// server that the restricted client refuses on purpose.
+var newRestrictedHTTPClient = utils.NewRestrictedHTTPClient
+
 // Internal use
 type Provider struct {
 	ipAddr     string
@@ -74,6 +78,13 @@ func (provider *Provider) SetRecords(ctx context.Context, zone string,
 			}
 			_, _ = io.Copy(io.Discard, resp.Body)
 			resp.Body.Close()
+			// A response alone does not mean the record was updated: report
+			// anything but 2xx as a failure so that it is retried and logged.
+			// Redirects are not followed, so 3xx fails as well. Only the code
+			// is reported; the status text and body are written by the peer.
+			if resp.StatusCode < 200 || resp.StatusCode > 299 {
+				return nil, fmt.Errorf("failed to update a domain: %s. Cause by: unexpected HTTP status code %d", provider.domain, resp.StatusCode)
+			}
 		default:
 			return nil, fmt.Errorf("unsupported record type: %T", rec)
 		}
@@ -106,7 +117,7 @@ func (provider *Provider) prepareRequest(ctx context.Context) (*http.Request, *h
 	}
 	// Single SSRF check + dial pin; the returned client must be used by callers
 	// so the dialer's pinned IP and the validated URL stay in sync.
-	client, err := utils.NewRestrictedHTTPClient(u.String(), false)
+	client, err := newRestrictedHTTPClient(u.String(), false)
 	if err != nil {
 		return nil, nil, err
 	}
```

**File**: `pkg/ddns/webhook/webhook_status_test.go` (added, +221/-0)
```diff
@@ -0,0 +1,221 @@
+package webhook
+
+import (
+	"bytes"
+	"context"
+	"log"
+	"net"
+	"net/http"
+	"net/http/httptest"
+	"net/netip"
+	"strconv"
+	"strings"
+	"sync"
+	"testing"
+
+	"github.com/libdns/libdns"
+	"github.com/miekg/dns"
+
+	"github.com/nezhahq/nezha/model"
+	"github.com/nezhahq/nezha/pkg/ddns"
+)
+
+// webhookStub answers each webhook request with the next status code of
+// codes, repeating the last one once they run out.
+type webhookStub struct {
+	mu       sync.Mutex
+	codes    []int
+	requests int
+}
+
+func (s *webhookStub) ServeHTTP(w http.ResponseWriter, r *http.Request) {
+	s.mu.Lock()
+	code := s.codes[min(s.requests, len(s.codes)-1)]
+	s.requests++
+	s.mu.Unlock()
+	w.WriteHeader(code)
+	_, _ = w.Write([]byte("stub response"))
+}
+
+func (s *webhookStub) count() int {
+	s.mu.Lock()
+	defer s.mu.Unlock()
+	return s.requests
+}
+
+// useWebhookStub sends every webhook request to a local stub. The restricted
+// client refuses loopback targets on purpose, so the test swaps it for one
+// that dials the stub whatever the URL says.
+func useWebhookStub(t *testing.T, codes ...int) *webhookStub {
+	t.Helper()
+	stub := &webhookStub{codes: codes}
+	server := httptest.NewServer(stub)
+	t.Cleanup(server.Close)
+
+	original := newRestrictedHTTPClient
+	t.Cleanup(func() { newRestrictedHTTPClient = original })
+	newRestrictedHTTPClient = func(string, bool) (*http.Client, error) {
+		dialer := &net.Dialer{}
+		return &http.Client{
+			Transport: &http.Transport{
+				DialContext: func(ctx context.Context, network, _ string) (net.Conn, error) {
+					return dialer.DialContext(ctx, network, server.Listener.Addr().String())
+				},
+			},
+			CheckRedirect: func(*http.Request, []*http.Request) error { return http.ErrUseLastResponse },
+		}, nil
+	}
+	return stub
+}
+
+func stubProfile() *model.DDNSProfile {
+	return &model.DDNSProfile{
+		AccessID:      "stored-id",
+		AccessSecret:  "stored-secret",
+		WebhookURL:    "http://198.51.100.7/stub-path?token=#access_secret#&ip=#ip#",
+		WebhookMethod: methodGET,
+	}
+}
+
+func TestSetRecordsFailsOnNon2xxStatus(t *testing.T) {
+	recs := []libdns.Record{libdns.Address{Name: "home", IP: netip.MustParseAddr("192.0.2.1")}}
+
+	cases := []struct {
+		code    int
+		success bool
+	}{
+		{http.StatusOK, true},
+		{http.StatusCreated, true},
+		{http.StatusNoContent, true},
+		{http.StatusFound, false}, // redirects are not followed, so nothing was updated
+		{http.StatusBadRequest, false},
+		{http.StatusUnauthorized, false},
+		{http.StatusNotFound, false},
+		{http.StatusTooManyRequests, false},
+		{http.StatusInternalServerError, false},
+		{http.StatusBadGateway, false},
+	}
+
+	for _, c := range cases {
+		t.Run(http.StatusText(c.code), func(t *testing.T) {
+			stub := useWebhookStub(t, c.code)
+			provider := &Provider{DDNSProfile: stubProfile()}
+
+			_, err := provider.SetRecords(context.Background(), "example.com.", recs)
+			if stub.count() != 1 {
+				t.Fatalf("expected one request, got %d", stub.count())
+			}
+			if c.success {
+				if err != nil {
+					t.Fatalf("expected %d to succeed, got %v", c.code, err)
+				}
+				return
+			}
+			if err == nil {
+				t.Fatalf("expected %d to fail", c.code)
+			}
+			expect := "failed to update a domain: home.example.com. Cause by: unexpected HTTP status code " + strconv.Itoa(c.code)
+			if err.Error() != expect {
+				t.Fatalf("expected %q, got %q", expect, err)
+			}
+			// Neither the stored secret, the URL nor the peer's response text
+			// may reach the log.
+			for _, leak := range []string{"stored-secret", "198.51.100.7", "stub-path", "stub response", http.StatusText(c.code)} {
+				if strings.Contains(err.Error(), leak) {
+					t.Fatalf("error discloses %q: %v", leak, err)
+				}
+			}
+		})
+	}
+}
+
+// startSOAServer answers every SOA query with the queried name, so that
+// UpdateDomain splits the domain without real DNS.
+func startSOAServer(t *testing.T) string {
+	t.Helper()
+	handler := dns.NewServeMux()
+	handler.HandleFunc(".", func(w dns.ResponseWriter, r *dns.Msg) {
+		m := new(dns.Msg)
+		m.SetReply(r)
+		m.Authoritative = true
+		if len(r.Question) > 0 {
+			m.Answer = append(m.Answer, &dns.SOA{
+				Hdr:    dns.RR_Header{Name: r.Question[0].Name, Rrtype: dns.TypeSOA, Class: dns.ClassINET, Ttl: 300},
+				Ns:     "ns.example.com.",
+				Mbox:   "admin.example.com.",
+				Serial: 1,
+			})
+		}
+		_ = w.WriteMsg(m)
+	})
+
+	pc, err := net.ListenPacket("udp", "127.0.0.1:0")
+	if err != nil {
+		t.Fatalf("failed to listen: %v", err)
+	}
+	server := &dns.Server{PacketConn: pc, Net: "udp", Handler: handler}
+	go func() { _ = server.ActivateAndServe() }()
+	t.Cleanup(func() {
+		_ = server.Shutdown()
+		pc.Close()
+	})
+	return pc.LocalAddr().String()
+}
+
+// A non-2xx answer goes through the retries and the failure log of UpdateDomain
+// like any other failed request; a 2xx answer ends the retries.
+func TestUpdateDomainRetriesOnNon2xxStatus(t *testing.T) {
+	dnsServer := startSOAServer(t
```

**File**: `pkg/i18n/template.pot` (modified, +4/-0)
```diff
@@ -696,3 +696,7 @@ msgid ""
 "not enough free disk space to compact the database while restarting; nothing"
 " was deleted"
 msgstr ""
+
+#: cmd/dashboard/controller/ddns.go:242
+msgid "unsupported DDNS provider"
+msgstr ""
```

**File**: `pkg/i18n/translations/de_DE/LC_MESSAGES/nezha.po` (modified, +4/-0)
```diff
@@ -338,3 +338,7 @@ msgstr "Aufbewahrungstage für die automatische Bereinigung müssen 0 oder zwisc
 #: cmd/dashboard/controller/database.go:129
 msgid "not enough free disk space to compact the database while restarting; nothing was deleted"
 msgstr "nicht genügend freier Speicherplatz, um die Datenbank beim Neustart zu komprimieren; es wurde nichts gelöscht"
+
+#: cmd/dashboard/controller/ddns.go:242
+msgid "unsupported DDNS provider"
+msgstr "nicht unterstützter DDNS-Anbieter"
```

**File**: `pkg/i18n/translations/en_US/LC_MESSAGES/nezha.po` (modified, +4/-0)
```diff
@@ -343,3 +343,7 @@ msgstr "auto cleanup retention days must be 0 or between %d and %d"
 #: cmd/dashboard/controller/database.go:129
 msgid "not enough free disk space to compact the database while restarting; nothing was deleted"
 msgstr "not enough free disk space to compact the database while restarting; nothing was deleted"
+
+#: cmd/dashboard/controller/ddns.go:242
+msgid "unsupported DDNS provider"
+msgstr "unsupported DDNS provider"
```

**File**: `pkg/i18n/translations/es_ES/LC_MESSAGES/nezha.po` (modified, +4/-0)
```diff
@@ -341,3 +341,7 @@ msgstr "los días de retención de la limpieza automática deben ser 0 o entre %
 #: cmd/dashboard/controller/database.go:129
 msgid "not enough free disk space to compact the database while restarting; nothing was deleted"
 msgstr "no hay suficiente espacio libre en disco para compactar la base de datos al reiniciar; no se ha eliminado nada"
+
+#: cmd/dashboard/controller/ddns.go:242
+msgid "unsupported DDNS provider"
+msgstr "proveedor de DDNS no compatible"
```

---

### Incident Patch 3: `7246fa13` (2026-12-06)
**Commit Message**: test: fix flaky backup snapshot test and two tests that fail under -count>1 / 测试：修复备份快照测试偶发失败及两个测试在 -count>1 下的失败 (#1260)

Co-authored-by: AkkiaS7 <[REDACTED_EMAIL]>
Co-authored-by: naiba/CloudCode <[REDACTED_EMAIL]>

**File**: `cmd/dashboard/dashboard_credential_wiring_test.go` (modified, +5/-1)
```diff
@@ -13,8 +13,12 @@ import (
 // That the wired functions really classify per channel is pinned end to end
 // by the controller package's real-classifier NAT flow test.
 func TestWireNATDashboardCredentialGate(t *testing.T) {
+	// The gate is process-wide and this test leaves it wired, so start from
+	// the unwired state explicitly; otherwise a repeated run (-count>1) would
+	// find the previous run's wiring.
+	rpc.SetNATDashboardCredentialGate(nil)
 	if rpc.NATDashboardCredentialGateWired() {
-		t.Fatal("NAT dashboard credential gate already wired before the test")
+		t.Fatal("NAT dashboard credential gate still wired after reset")
 	}
 
 	wireNATDashboardCredentialGate()
```

**File**: `model/alert_evaluation_test.go` (modified, +8/-0)
```diff
@@ -38,6 +38,14 @@ func newCycleTestDB(t *testing.T, migrate bool) *gorm.DB {
 	if err != nil {
 		t.Fatal(err)
 	}
+	// A shared-cache in-memory database lives until its last connection
+	// closes; close it so a repeated run (-count>1) starts empty instead of
+	// inheriting this run's rows under the same name.
+	sqlDB, err := db.DB()
+	if err != nil {
+		t.Fatal(err)
+	}
+	t.Cleanup(func() { _ = sqlDB.Close() })
 	if migrate {
 		if err := db.AutoMigrate(&Transfer{}); err != nil {
 			t.Fatal(err)
```

**File**: `pkg/backup/backup_test.go` (modified, +30/-17)
```diff
@@ -14,7 +14,6 @@ import (
 	"reflect"
 	"regexp"
 	"strings"
-	"sync"
 	"testing"
 	"time"
 
@@ -264,28 +263,42 @@ func TestListIgnoresForeignObjectsAndDeleteValidatesNames(t *testing.T) {
 	require.ErrorIs(t, err, ErrInvalidName)
 }
 
-// Writes go on while VACUUM INTO runs; the snapshot is still consistent.
+// A write transaction left open while VACUUM INTO runs neither blocks the
+// snapshot nor leaks into it, and the writer commits once the snapshot is
+// done. The steps are ordered explicitly instead of racing a free-running
+// writer loop: in SQLite's default rollback-journal mode every commit holds
+// the lock through its fsyncs (tens of milliseconds on a real disk), so a
+// writer committing back to back keeps the snapshot from ever taking its
+// read lock and the backup fails with "database is locked" after
+// busy_timeout, depending on disk speed and machine load.
 func TestSnapshotUnderConcurrentWrites(t *testing.T) {
 	e := newTestEnv(t)
 	e.configure()
-	ctx, cancel := context.WithCancel(context.Background())
-	var wg sync.WaitGroup
-	wg.Add(1)
-	go func() {
-		defer wg.Done()
-		// Steady writes, like a dashboard under load; a writer that never
-		// pauses would starve any reader past the busy timeout.
-		for i := 0; ctx.Err() == nil; i++ {
-			_, _ = e.db.Exec("INSERT INTO servers (name) VALUES (?)", strings.Repeat("x", i%100))
-			time.Sleep(time.Millisecond)
-		}
-	}()
-	for range 3 {
+	ctx := context.Background()
+	for i := range 3 {
+		conn, err := e.db.Conn(ctx)
+		require.NoError(t, err)
+		// Registered before any assertion so a failing require still frees
+		// the writer: cleanups run last-in first-out, so the transaction is
+		// rolled back before its connection closes and before the database
+		// and its temp directory are removed. After the success path has
+		// committed and closed, both calls are harmless no-ops.
+		t.Cleanup(func() { _ = conn.Close() })
+		tx, err := conn.BeginTx(ctx, nil)
+		require.NoError(t, err)
+		t.Cleanup(func() { _ = tx.Rollback() })
+		_, err = tx.ExecContext(ctx, "INSERT INTO servers (name) VALUES (?)", strings.Repeat("x", i+1))
+		require.NoError(t, err)
+
 		b := e.backup(TriggerManual)
 		require.Equal(t, StatusSuccess, b.Status, b.Error)
+		require.NoError(t, tx.Commit(), "the writer proceeds once the snapshot is done")
+		require.NoError(t, conn.Close())
+
+		res, err := e.prepare(b, testPassword)
+		require.NoError(t, err)
+		assert.Equal(t, int64(2+i), res.Manifest.Tables["servers"], "the snapshot holds the rows committed before it, not the open transaction")
 	}
-	cancel()
-	wg.Wait()
 }
 
 // ---- restore ----
```

#### Recent Merged Pull Requests:
- **PR #1265** (2026-12-06): fix(rpc): split agent task queues by kind and make their capacities configurable / 按任务类型拆分 Agent 任务队列并支持配置容量 (@AkkiaS7)
- **PR #1264** (2026-12-06): test(rpc): wait for the stalled relay to park instead of a single snapshot / 测试(rpc)：等待卡住的 relay 进入阻塞，不再只取样一次 (@AkkiaS7)
- **PR #1263** (2026-12-06): chore(docker): add OCI source labels so Renovate can link releases (@yanhao98)
- **PR #1262** (2026-12-06): fix(server): keep the last active time and host details after a disconnect or a dashboard restart / 探针断线或面板重启后保留最后上报时间与主机信息 (@AkkiaS7)
- **PR #1261** (2026-12-06): fix(ddns): fail webhook updates on non-2xx responses, fix the DDNS error log, and validate providers on save / DDNS Webhook 按 HTTP 状态码判定成败、修正错误日志参数顺序、保存时校验供应商 (@AkkiaS7)
- **PR #1260** (2026-12-06): test: fix flaky backup snapshot test and two tests that fail under -count>1 / 测试：修复备份快照测试偶发失败及两个测试在 -count>1 下的失败 (@AkkiaS7)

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

## X. security: server-limited tokens' cover-all tasks reached servers added later

**RULE**:
When implementing operations in `cmd/dashboard/controller/alertrule.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nezhahq/nezha. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `166a1701`: security: server-limited tokens' cover-all tasks reached servers added later. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/dashboard/controller/alertrule.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// 受限 PAT 的 CoverAll 必须固化为写入时可达的服务器（GHSA-53gj-x4j5-53vc）。
	pinAlertRuleCoverAllForLimitedPAT(c, r)
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `166a1701` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
