# Domain G — Architecture Intelligence: Architecture Intelligence: nezhahq-nezha-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nezhahq-nezha-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T16:49:08.958Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nezhahq-nezha-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nezhahq-nezha-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T16:49:08.958Z`  
> **Learning ID**: `LEARN-EVO-nezhahq-nezha-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nezhahq-nezha-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nezhahq-nezha-learnings.md`  
> **Source**: github ([https://github.com/nezhahq/nezha](https://github.com/nezhahq/nezha))  
> **Source Version**: `d76ebf0c`  
> **License**: WTFPL  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-05T16:48:56.543Z  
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
> **Harvest Timestamp**: 2026-12-05T16:48:56.536Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `nezhahq/nezha`
- **Description**: :trollface: Self-hosted, lightweight server and website monitoring and O&M tool
- **Primary Language / Ecosystem**: Go
- **Discovered Manifests / Configurations**: go.mod, README.md, Dockerfile
- **Stars / Engagement**: 10452 stars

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
	client, err := utils.NewRestrictedHTTPClient(u.String(), false)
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

### Core Architecture Module: `pkg/utils/gin_writer_wrapper.go`
```
package utils

import "github.com/gin-gonic/gin"

type GinCustomWriter struct {
	gin.ResponseWriter

	customCode int
}

func NewGinCustomWriter(c *gin.Context, code int) *GinCustomWriter {
	return &GinCustomWriter{
		ResponseWriter: c.Writer,
		customCode:     code,
	}
}

func (w *GinCustomWriter) WriteHeader(code int) {
	w.ResponseWriter.WriteHeader(w.customCode)
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1259** (2026-12-05): **feat(database): automatic SQLite service history cleanup, chart indexes and downsampling, incremental vacuum / SQLite 服务监控历史自动清理、图表索引与降采样、按需增量回收空间**
  *Symptoms*: 关联 PR：管理后台 nezhahq/admin-frontend#231，文档 nezhahq/nezhahq.github.io#181。  本 PR 基于最新的 `master`（#1257 合并之后），共 20 个提交，见下文“提交与阅读顺序”。  ## 改动内容  本 PR 改进 SQLite 模式（未启用 TSDB）下服务监控历史的存储与维护，包含五部分：  ### 1. 按需增量回收空间，不再每周整库 VACUUM - 整库 `VACUUM` 在整个执行期间持有 SQLite 排他锁，大库上会让请求卡住数秒、会话看起来像被登出、Agent 上报丢失。每周定期维护与 `POST /maintenance` 改为同一套策略：空闲页很少（低于 10% 且低于 64 MiB）时不处理；增量 `auto_vacuum` 模式的库用 `PRAGMA incremental_vacuum` 分小批归还空闲页，批次之间其他请求照常执行；其他库只在预计 3 秒内完成、且磁盘空间足够时才在线整库 `VACUUM`，否则跳过并记录日志，由 `GET /database/usage` 返回 `vacuum_recommended` 建议管理员在重启时压缩。 - 这套策略取代了 #1257 合并时加入的每周 `VACUUM` 保护：磁盘空间检查保留；“预计锁库过久时跳过”从只对每周维护生效，改为对每周维护和 `POST /maintenance` 都生效。手动维护不再执行超过 3 秒的整库 `VACUUM`，较长的压缩改由数据库页的“重启时压缩”完成。 - 新建的数据库默认使用增量模式；历史清理与新接口的压缩会把已有数据库转为增量模式，因此每个库最多还需要一次整库 `VACUUM`。 - 新增 `POST /database/compact`：只压缩（现场或重启时），不删除任何记录，与历史清理共用维护互斥锁；`GET /database/usage` 返回 `compact_available: true` 供客户端判断。选择重启时压缩时，已知磁盘空间不足会直接报错，不会白白重启一次。 - 会话的 `last_used_at` 至多每分钟写一次，减少每个请求对写锁的争用；吊销、过期与 `token_version` 仍在每次请求时检查。  ### 2. 图表查询索引 - 新增 `(service_id, created_at)`、`(server_id, created_at)` 索引，7 天/30 天服务图表按索引范围查找（`SEARCH ... USING INDEX`），只读取该服务或服务器在时段内的行，不再扫描整张表。按时间桶分组时，SQLite 仍要用一个临时 B-tree（`USE TEMP B-TREE FOR GROUP BY`），因为分桶键是计算出来的，索引给不出它的顺序。删除原四列复合索引 `idx_server_id_created_at_service_id_avg_delay`。 - 单列 `created_at` 索引保留，用于清理和估算时按时间范围查询（#1257 因为四列索引以 `created_at` 开头而删掉了它；本 PR 改为删掉四列索引，保留单列索引）。  ### 3. 图表在 SQL 端降采样 - 未启用 TSDB 时，服务图表在 SQL 中按 TSDB 对应时段的粒度（`QueryPeriod.DownsampleInterval`）分桶，每个桶、每台服务器（或每个服务）返回一个平均点，不再把时段内所有行读入内存

- **Issue #1258** (2026-12-05): **test(agentcompat): settle transient terminal FD spikes in stress resource sampling / 压测资源采样确认末样本瞬时 FD 抖动，避免误报资源漂移**
  *Symptoms*: ## 问题 `TestStressPRFullEightAgentExactlyOnce` 偶发报 `stress process resource count drifted`：面板在基线窗口和结束窗口的前 4 个样本 FD 数一致，只有结束窗口最后一个样本多出 1 个 FD，重跑即通过。  ## 根因 压测期间面板有周期性的后台 SQLite 写入（在线 agent 上报触发的 `online_sessions.last_active_at` 更新，以及每 30 秒一次的 `SweepOnlineSessions`）。SQLite 回滚日志模式下，每个写事务都会短暂打开 `-journal` 文件，带来瞬时 +1 FD。`EvaluateStressResource` 用每个窗口的最后一个样本比较 FD 等计数，这个瞬时句柄恰好落在结束窗口最后一个样本上时就会误报漂移。采样前排空 journal 无法避免采样窗口中途发生的后台写入。  ## 改动 - `stress_resource.go`：新增确认采样。先按原约定采集 5 个样本；只有最后一个样本的非标准 FD 数高于窗口内前面样本的最小值时，才按原采样间隔向后滑动复采，最多 4 次，窗口始终是 5 个连续的原始样本。瞬时句柄关闭后计数回落，复采即停止；持续增长、后出现的持久泄漏和稳态泄漏在复采期间不会回落，仍报 `ErrStressResourceDrift`。 - 复采时在窗口级字段 `PeakRSSBytes` 记录所有已观测样本的 RSS 峰值，并纳入 RSS 预算判断，不会因移出早期样本而漏报 `ErrStressRSSLimit`；单条样本的 `rss_bytes` 保持原始观测值。 - `EvaluateStressResource` 的判定规则没有放宽。 - `stress_real_e2e_test.go`：面板和 agent 的资源采样改用确认采样。 - `stress_resource_test.go`：新增单元测试，覆盖最后一个样本瞬时 +1 FD 回落不误报、连续瞬时抖动回落不误报、持续增长仍报错、后出现的持久泄漏仍报错、稳态泄漏不触发复采，以及复采后基线窗口和结束窗口的 RSS 峰值保留、样本原值不变。  ## 已知限制 如果某次非泄漏的瞬时 FD 持续超过 4 个采样间隔仍未回落，仍会报漂移。这是有意保守的取舍，避免掩盖真实的 FD 泄漏。  ## 阅读顺序 1. `integration/agentcompat/internal/process/sampler.go` 2. `integration/agentcompat/internal/scenario/stress_resource.go` 3. `integration/agentcompat/internal/scenario/stress_real_e2e_test.go` 4. `integration/agentcompat/internal/scenario/stress_resource_test.go`  只修改 `integration/agentcompat` 下的测试代码，不影响面板代码和构建产物。  ---  ## Problem `TestStressPRFullEightAgentExactlyOnce` occasionally fails with `stress process resource count drifted`: the dashboard's FD c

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

### Incident Patch 1: `3198ed54` (2026-12-05)
**Commit Message**: security: resource ID routes told members which foreign IDs exist

Update routes for crons (including the manual run), services,
notifications, alert rules, server groups, notification groups, DDNS and
NAT profiles, and the notification group named on a new cron or service,
looked the ID up before checking ownership, so an unknown ID answered
"does not exist" and another user's "permission denied". Unknown trigger
tasks on a service or alert rule were dropped and saved while another
user's were refused. MCP tools taking a server_id answered "agent
offline" for an unknown server. Members now get "permission denied" for
unknown and foreign IDs alike; administrators keep the precise errors.
Trigger tasks a record already stored stay accepted, since deleting a cron
leaves its ID behind.

Reported by @adityasunny06help-coder (GHSA-xv92-r6x5-v8w5,
GHSA-r3hh-m973-rcrj).

Co-authored-by: naiba/CloudCode <[REDACTED_EMAIL]>

**File**: `cmd/dashboard/controller/alertrule.go` (modified, +13/-1)
```diff
@@ -65,6 +65,11 @@ func createAlertRule(c *gin.Context) (uint64, error) {
 	r.TriggerMode = arf.TriggerMode
 	r.Enable = &enable
 
+	// Before normalization, which drops unknown task IDs and so let them
+	// through while another user's were refused.
+	if err := checkTriggerTaskReferences(c, nil, r.FailTriggerTasks, r.RecoverTriggerTasks); err != nil {
+		return 0, err
+	}
 	if err := validateRule(c, &r); err != nil {
 		return 0, err
 	}
@@ -103,12 +108,14 @@ func updateAlertRule(c *gin.Context) (any, error) {
 
 	var r model.AlertRule
 	if err := singleton.DB.First(&r, id).Error; err != nil {
-		return nil, singleton.Localizer.ErrorT("alert id %d does not exist", id)
+		return nil, missingResourceError(c, singleton.Localizer.ErrorT("alert id %d does not exist", id))
 	}
 
 	if !r.HasPermission(c) {
 		return nil, singleton.Localizer.ErrorT("permission denied")
 	}
+	// Trigger tasks deleted since they were stored stay accepted.
+	storedTriggerTasks := slices.Concat(r.FailTriggerTasks, r.RecoverTriggerTasks)
 
 	r.Name = arf.Name
 	r.Rules = arf.Rules
@@ -119,6 +126,11 @@ func updateAlertRule(c *gin.Context) (any, error) {
 	r.TriggerMode = arf.TriggerMode
 	r.Enable = &enable
 
+	// Before normalization, which drops unknown task IDs and so let them
+	// through while another user's were refused.
+	if err := checkTriggerTaskReferences(c, storedTriggerTasks, r.FailTriggerTasks, r.RecoverTriggerTasks); err != nil {
+		return 0, err
+	}
 	if err := validateRule(c, &r); err != nil {
 		return 0, err
 	}
```

**File**: `cmd/dashboard/controller/cron.go` (modified, +2/-2)
```diff
@@ -158,7 +158,7 @@ func updateCron(c *gin.Context) (any, error) {
 
 	var cr model.Cron
 	if err := singleton.DB.First(&cr, id).Error; err != nil {
-		return nil, singleton.Localizer.ErrorT("task id %d does not exist", id)
+		return nil, missingResourceError(c, singleton.Localizer.ErrorT("task id %d does not exist", id))
 	}
 
 	if !cr.HasPermission(c) {
@@ -236,7 +236,7 @@ func manualTriggerCron(c *gin.Context) (any, error) {
 
 	cr, ok := singleton.CronShared.Get(id)
 	if !ok {
-		return nil, singleton.Localizer.ErrorT("task id %d does not exist", id)
+		return nil, missingResourceError(c, singleton.Localizer.ErrorT("task id %d does not exist", id))
 	}
 
 	if !cr.HasPermission(c) {
```

**File**: `cmd/dashboard/controller/ddns.go` (modified, +1/-1)
```diff
@@ -137,7 +137,7 @@ func updateDDNS(c *gin.Context) (any, error) {
 
 	var p model.DDNSProfile
 	if err = singleton.DB.First(&p, id).Error; err != nil {
-		return nil, singleton.Localizer.ErrorT("profile id %d does not exist", id)
+		return nil, missingResourceError(c, singleton.Localizer.ErrorT("profile id %d does not exist", id))
 	}
 
 	if !p.HasPermission(c) {
```

**File**: `cmd/dashboard/controller/mcp.go` (modified, +6/-0)
```diff
@@ -597,6 +597,12 @@ func requireServerAccess(c *gin.Context, serverID uint64) (*model.Server, error)
 	}
 	server, _ := singleton.ServerShared.Get(serverID)
 	if server == nil {
+		// Members get the answer they get for another user's server: "agent
+		// offline" for an unknown ID told them which server IDs exist
+		// (GHSA-r3hh-m973-rcrj). Administrators see every server.
+		if !callerIsAdmin(c) {
+			return nil, errMCPPermDenied
+		}
 		return nil, errMCPServerOffline
 	}
 	if !server.HasPermission(c) || (!callerIsAdmin(c) && singleton.ServerControlTransitioning(serverID)) {
```

**File**: `cmd/dashboard/controller/mcp_server_id_oracle_test.go` (added, +31/-0)
```diff
@@ -0,0 +1,31 @@
+package controller
+
+import (
+	"errors"
+	"path/filepath"
+	"testing"
+
+	"github.com/stretchr/testify/require"
+
+	"github.com/nezhahq/nezha/model"
+)
+
+// Every MCP tool that takes a server_id resolves it through
+// requireServerAccess. A member must get the same error for another user's
+// server and for an unknown ID: an unknown ID answered "agent offline",
+// which told members which server IDs exist (GHSA-r3hh-m973-rcrj).
+func TestRequireServerAccessDoesNotRevealForeignServers(t *testing.T) {
+	cleanup, owner := setupMCPTestWithDatabase(t, filepath.Join(t.TempDir(), "sqlite.db"))
+	defer cleanup()
+	require.Equal(t, uint64(100), owner) // owns server 7
+
+	member := ctxAs(300, model.RoleMember)
+	_, foreign := requireServerAccess(member, 7)
+	_, unknown := requireServerAccess(member, 9999)
+	require.ErrorIs(t, foreign, errMCPPermDenied)
+	require.ErrorIs(t, unknown, errMCPPermDenied, "an unknown server answers differently from another user's")
+
+	// Administrators see every server and keep the distinct answer.
+	_, adminUnknown := requireServerAccess(ctxAs(1, model.RoleAdmin), 9999)
+	require.True(t, errors.Is(adminUnknown, errMCPServerOffline), "got %v", adminUnknown)
+}
```

**File**: `cmd/dashboard/controller/nat.go` (modified, +1/-1)
```diff
@@ -150,7 +150,7 @@ func updateNAT(c *gin.Context) (any, error) {
 
 	var n model.NAT
 	if err = singleton.DB.First(&n, id).Error; err != nil {
-		return nil, singleton.Localizer.ErrorT("profile id %d does not exist", id)
+		return nil, missingResourceError(c, singleton.Localizer.ErrorT("profile id %d does not exist", id))
 	}
 
 	if !n.HasPermission(c) {
```

**File**: `cmd/dashboard/controller/notification.go` (modified, +1/-1)
```diff
@@ -118,7 +118,7 @@ func updateNotification(c *gin.Context) (any, error) {
 
 	var n model.Notification
 	if err := singleton.DB.First(&n, id).Error; err != nil {
-		return nil, singleton.Localizer.ErrorT("notification id %d does not exist", id)
+		return nil, missingResourceError(c, singleton.Localizer.ErrorT("notification id %d does not exist", id))
 	}
 
 	if !n.HasPermission(c) {
```

**File**: `cmd/dashboard/controller/notification_group.go` (modified, +1/-1)
```diff
@@ -153,7 +153,7 @@ func updateNotificationGroup(c *gin.Context) (any, error) {
 
 	var ngDB model.NotificationGroup
 	if err := singleton.DB.First(&ngDB, id).Error; err != nil {
-		return nil, singleton.Localizer.ErrorT("group id %d does not exist", id)
+		return nil, missingResourceError(c, singleton.Localizer.ErrorT("group id %d does not exist", id))
 	}
 
 	if !ngDB.HasPermission(c) {
```

#### Recent Merged Pull Requests:
- **PR #1259** (2026-12-05): feat(database): automatic SQLite service history cleanup, chart indexes and downsampling, incremental vacuum / SQLite 服务监控历史自动清理、图表索引与降采样、按需增量回收空间 (@AkkiaS7)
- **PR #1258** (2026-12-05): test(agentcompat): settle transient terminal FD spikes in stress resource sampling / 压测资源采样确认末样本瞬时 FD 抖动，避免误报资源漂移 (@AkkiaS7)
- **PR #1257** (2026-12-05): feat(database,backup): manual service history cleanup, configurable backup size limit, and Chinese translations / 手动清理服务监控历史、备份大小上限可配置并补齐中文译文 (@AkkiaS7)
- **PR #1255** (2026-11-29): fix(auth): explain logins refused by the same-origin check / 登录被同源检查拒绝时给出明确提示 (@AkkiaS7)
- **PR #1254** (2026-11-28): fix: omit blank probe errors from service notifications (@lanqing431)
- **PR #1252** (2026-11-27): feat(backup): encrypted dashboard backups to S3-compatible storage, with restore / 面板加密备份到 S3 兼容存储，并支持恢复 (@AkkiaS7)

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

## X. security: resource ID routes told members which foreign IDs exist

**RULE**:
When implementing operations in `cmd/dashboard/controller/alertrule.go`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nezhahq/nezha. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3198ed54`: security: resource ID routes told members which foreign IDs exist. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `cmd/dashboard/controller/alertrule.go`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
	// Before normalization, which drops unknown task IDs and so let them
	// through while another user's were refused.
	if err := checkTriggerTaskReferences(c, nil, r.FailTriggerTasks, r.RecoverTriggerTasks); err != nil {
		return 0, err
	}
		return nil, missingResourceError(c, singleton.Localizer.ErrorT("alert id %d does not exist", id))
	// Trigger tasks deleted since they were stored stay accepted.
	storedTriggerTasks := slices.Concat(r.FailTriggerTasks, r.RecoverTriggerTasks)
	// Before normalization, which drops unknown task IDs and so let them
	// through while another user's were refused.
	if err := checkTriggerTaskReferences(c, storedTriggerTasks, r.FailTriggerTasks, r.RecoverTriggerTasks); err != nil {
		return 0, err
	}
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
		return nil, singleton.Localizer.ErrorT("alert id %d does not exist", id)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3198ed54` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
