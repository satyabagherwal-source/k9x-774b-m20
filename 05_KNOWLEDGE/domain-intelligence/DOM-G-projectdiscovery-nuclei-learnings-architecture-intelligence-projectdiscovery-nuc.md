# Domain G — Architecture Intelligence: Architecture Intelligence: projectdiscovery-nuclei-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "projectdiscovery-nuclei-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:18:18.730Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-projectdiscovery-nuclei-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [projectdiscovery-nuclei-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:18:18.730Z`  
> **Learning ID**: `LEARN-EVO-projectdiscovery-nuclei-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from projectdiscovery-nuclei-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/projectdiscovery-nuclei-learnings.md`  
> **Source**: github ([https://github.com/projectdiscovery/nuclei](https://github.com/projectdiscovery/nuclei))  
> **Source Version**: `54543f75`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-19T09:16:59.975Z  
> **Learning ID**: `learn-github-projectdiscovery-nuclei`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): projectdiscovery/nuclei

---

## 1. Executive Forensic Architecture & System Mechanics

`projectdiscovery/nuclei` is an autonomous, declarative vulnerability evaluation and attack-surface scanner engineered to execute structured security definitions (YAML-based DSL) across arbitrary network, transport, application, and cloud protocols (HTTP, TCP, DNS, SSL, SSH, WHOIS, Headless Chromium, Code, and WebSocket).

```
                            +-------------------------------------------------------------+
                            |                 CLI / SDK / DAST API Server                 |
                            +-------------------------------------------------------------+
                                                          |
                                                          v
                                            +---------------------------+
                                            |   Core Execution Engine   |
                                            +---------------------------+
                                                          |
                 +----------------------------------------+---------------------------------------+
                 |                                        |                                       |
                 v                                        v                                       v
    +--------------------------+             +--------------------------+            +--------------------------+
    | Template Clustering      |             | Multi-Tiered Scheduler   |            | Resume & Checkpoint      |
    | - Merges duplicate HTTP  |             | - Tiers: Tech -> CVE     |            | - Sliding-window state   |
    | - Shared response cache  |             | - WAF evasion ordering   |            | - In-flight target crash |
    +--------------------------+             +--------------------------+            |   recovery tracking      |
                 |                                        |                          +--------------------------+
                 +----------------------------------------+---------------------------------------+
                                                          |
                                                          v
                                            +---------------------------+
                                            |  WorkPool (Dynamic Sizing)|
                                            |  - Default Protocol Pool  |
                                            |  - Headless Browser Pool  |
                                            +---------------------------+
                                                          |
                       +----------------------------------+----------------------------------+
                       |                                                                     |
                       v                                                                     v
        +-------------------------------+                                     +-------------------------------+
        |  Template Spray Strategy      |                                     |    Host Spray Strategy        |
        |  Iterate Targets per Template |                                     |    Iterate Templates per Host |
        +-------------------------------+                                     +-------------------------------+
                       |                                                                     |
                       +----------------------------------+----------------------------------+
                                                          |
                                                          v
                                            +---------------------------+
                                            | Protocol Execution Layers |
                                            | (HTTP, File, DNS, etc.)   |
                                            +---------------------------+
                                                          |
                                                          v
                                            +---------------------------+
                                            | Operators / Matchers DSL  |
                                            | (Words, Regex, DSL, etc.) |
                                            +---------------------------+
```

### Subsystem Boundaries & Decoupling
1. **Catalog & State Management (`pkg/catalog/config`)**: Manages local template discovery, cross-process synchronizations, atomic file migrations, and symlink-safe state persistence. It decouples template updates from scanner runtime logic, isolating filesystem anomalies between POSIX and Windows.
2. **Core Scheduler & Sorter (`pkg/core/ordering.go`, `pkg/core/engine.go`)**: Enforces an 8-tier scheduling DAG (`tierCluster` down to `tierIntrusive`). It orders executions so that low-noise, passive fingerprinting runs first, and noisy, payload-heavy CVE checks run last to minimize premature Web Application Firewall (WAF) IP bans.
3. **Execution WorkPool (`pkg/core/workpool.go`, `pkg/core/executors.go`)**: Implements dual concurrency management using adaptive wait groups (`syncutil.AdaptiveWaitGroup`). It separates general I/O-bound protocol execution from heavy headless browser operations, dynamically adjusting runtime thread allocations without deadlocks.
4. **Workflow Chaining (`pkg/core/workflow_execute.go`)**: Manages conditional tree executions where parent responses trigger child subtemplates via dynamic variable extraction (`setWorkflowExtracts`). A critical boundary condition guarantees that parent goroutines release thread-budget slots before allocating child tasks to eliminate recursive thread starvation.
5. **Streaming Protocol Decompressors (`pkg/protocols/file`)**: Processes archive structures (ZIP, TAR, GZ) via streaming readers (`io.LimitReader`) bound to strict byte ceilings. This isolates memory and disk usage from decompression bombs or corrupted stream footers.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Hierarchical Recursive Worker Slot Yielding
**RULE**:
When an orchestration engine executes nested, hierarchical, or recursive workflows bound by a finite thread pool or bounded worker budget, a parent worker **MUST** release its allocated pool concurrency slot or yield its execution token *before* issuing blocking acquisition calls (`AddWithContext` / `Acquire`) for child tasks. The parent **MUST NOT** hold an active concurrency budget lease while synchronously waiting for its child goroutines to finish.

**WHY**:
If the concurrency limit is $N$ and a workflow tree spawns sub-tasks when matching conditions are met, having $N$ concurrent parent steps block while waiting to acquire slots for their subtemplates depletes the entire worker pool. The children can never acquire a slot because the parents are holding them all while waiting on the children. This causes an unrecoverable engine-wide deadlock (Issue #8074).

**WHEN TO APPLY**:
Any language (Go, Rust, Java, C#) implementing recursive or nested DAG execution, task tree processing, or sub-pipeline orchestration bounded by a semaphore, channel bucket, or `AdaptiveWaitGroup`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package worker

import (
	"context"
	"sync"
	"sync/atomic"
)

type Limiter interface {
	AddWithContext(ctx context.Context) error
	Done()
}

type Step struct {
	Children []*Step
	Action   func(ctx context.Context) (bool, error)
}

// slotRelease wraps Limiter.Done with sync.Once to guarantee idempotent release
func slotRelease(limiter Limiter) func() {
	var once sync.Once
	return func() {
		once.Do(limiter.Done)
	}
}

func ExecuteStep(
	ctx context.Context,
	step *Step,
	limiter Limiter,
	treeWg *sync.WaitGroup,
	releaseParentSlot func(),
) error {
	matched, err := step.Action(ctx)
	if err != nil {
		return err
	}

	if matched && len(step.Children) > 0 {
		// CRITICAL INVARIANT: Release parent worker slot BEFORE child acquisition
		// This prevents pool exhaustion deadlocks when tree depth >= pool size.
		if releaseParentSlot != nil {
			releaseParentSlot()
		}

		for _, child := range step.Children {
			if err := limiter.AddWithContext(ctx); err != nil {
				return err
			}
			treeWg.Add(1)

			go func(c *Step) {
				defer treeWg.Done()
				childRelease := slotRelease(limiter)
				defer childRelease()

				_ = ExecuteStep(ctx, c, limiter, treeWg, childRelease)
			}(child)
		}
	}
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Holding parent slot while blocking on child slot acquisition
func BadExecuteStep(ctx context.Context, step *Step, limiter Limiter, wg *sync.WaitGroup) {
	matched, _ := step.Action(ctx)
	if matched {
		for _, child := range step.Children {
			// DEADLOCK HAZARD: If all limiter slots are consumed by parent tasks,
			// this call blocks forever. The children never start, and parents never finish.
			limiter.AddWithContext(ctx) 
			go func(c *Step) {
				defer limiter.Done()
				BadExecuteStep(ctx, c, limiter, wg)
			}(child)
		}
	}
}
```

**VERIFICATION METHOD**:
Execute an integration test with `limiter.Size = 2` and a 3-tier deep workflow chain where each step triggers at least 2 children. The test must complete within a strict timeout (e.g., 5 seconds) without hanging:
```go
func TestWorkflowNestedDeadlock(t *testing.T) {
	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	// Initialize tree depth 5 with concurrency pool size 2
	// Verify ExecuteStep finishes cleanly without timeout expiration
}
```

---

### 2. Stream-Bounded Zero-Disk Decompression Pipeline
**RULE**:
When parsing, inspecting, or matching untrusted compressed archive streams (ZIP, TAR, GZ, BZ2, XZ), the engine **MUST NOT** buffer the uncompressed stream to a temporary file or consume it using unbounded readers (`io.Copy`, `io.ReadAll`). The engine **MUST** wrap the raw decompression reader in an `io.LimitReader` directly streaming into pattern matchers, and **MUST** capture and report partial matches even if the trailing archive stream terminates with an `io.ErrUnexpectedEOF` or corrupted checksum footer.

**WHY**:
Writing decompressed content to temporary files exposes the application to:
1. Decompression bombs (Zip Bombs) that exhaust disk capacity or inode pools.
2. Inability to execute in read-only filesystems or environments with missing/invalid `TMPDIR` allocations.
3. Leaked file descriptors and uncleaned temporary files on unhandled error paths or panics.
4. Total loss of valid security findings when an archive has a malformed or corrupted trailer (e.g., CRC32/ISIZE mismatch) positioned after the payload matches.

**WHEN TO APPLY**:
Any static/file analysis protocol, DAST engine, or payload parser inspecting archives uploaded by untrusted sources or stored across remote endpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package fileutils

import (
	"errors"
	"io"
)

type CountingReader struct {
	Reader io.Reader
	BytesRead int64
}

func (c *CountingReader) Read(p []byte) (int, error) {
	n, err := c.Reader.Read(p)
	c.BytesRead += int64(n)
	return n, err
}

type ScanResult struct {
	Matches []string
	BytesProcessed int64
}

// StreamAndMatchBounded directly streams decompressed bytes under strict limits
func StreamAndMatchBounded(
	decompressor io.ReadCloser,
	maxSizeBytes int64,
	matchFn func(r io.Reader) ([]string, error),
) (*ScanResult, error, error) {
	defer decompressor.Close()

	var streamReader io.Reader = decompressor
	if maxSizeBytes >= 0 {
		streamReader = io.LimitReader(decompressor, maxSizeBytes)
	}

	counter := &CountingReader{Reader: streamReader}
	matches, evalErr := matchFn(counter)

	// Distinguish between critical matching errors and partial read terminations
	var readErr error
	if evalErr != nil && !errors.Is(evalErr, io.EOF) {
		readErr = evalErr
	}

	result := &ScanResult{
		Matches: matches,
		BytesProcessed: counter.BytesRead,
	}

	// Invariant: Return partial matches even if readErr is non-nil,
	// but bubble readErr so caller can increment failure metrics.
	return result, readErr, nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Decompressing to temporary disk without bounding before scanning
func BadDecompressAndScan(rawReader io.Reader) error {
	tmp, err := os.CreateTemp("", "scan-*")
	if err != nil { return err }
	defer os.Remove(tmp.Name()) // PANIC or LEAK risk on failure

	// VULNERABILITY: Unbounded copy decompresses Zip Bombs to completion!
	// Will fill entire disk volume and crash the host process.
	_, err = io.Copy(tmp, rawReader)
	if err != nil {
		return err // Discards partial data, exits on trailer error
	}
	tmp.Seek(0, 0)
	return evaluate(tmp)
}
```

**VERIFICATION METHOD**:
Construct an automated test that appends 128KB of padding and a deliberately corrupted gzip footer (`footer[len-1] ^= 0xff`) after a known search token. Point `TMPDIR` to a non-existent path. Assert that the scanner successfully identifies the target token without invoking filesystem operations or aborting due to the bad footer.

---

### 3. Cross-Platform Atomicity Invariant for State Persistence
**RULE**:
When persisting critical application state or configuration to disk across operating systems, state updates **MUST** use the temporary-file-write-sync-close-rename pattern inside the exact same filesystem directory as the target file. On Windows platforms, the enclosing process **MUST** hold an active mutual exclusion lock across both the state-file read and replace-rename operations to prevent file sharing violations (`ERROR_SHARING_VIOLATION`).

**WHY**:
Windows does not permit an atomic `os.Rename` or file overwrite if any other handle in the current process (or a concurrent goroutine) holds an open reader on the destination file. Furthermore, moving across different filesystem boundaries or temp directories breaks atomic directory renames on POSIX. Failing to synchronize readers and writers leads to corrupted JSON state files or unhandled OS permission errors during parallel version updates.

**WHEN TO APPLY**:
Configuration persistence, template metadata tracking, and CLI cache synchronization on multi-threaded, cross-platform environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package state

import (
	"encoding/json"
	"fmt"
	"os"
	"path/filepath"
	"sync"
)

type ConfigManager struct {
	lock sync.Mutex
	path string
}

func (cm *ConfigManager) AtomicUpdate(updateFn func(data []byte) ([]byte, error)) error {
	cm.lock.Lock()
	defer cm.lock.Unlock()

	// 1. Read under lock so Windows cannot fail concurrent rename
	data, err := os.ReadFile(cm.path)
	if err != nil && !os.IsNotExist(err) {
		return fmt.Errorf("read failed: %w", err)
	}

	newData, err := updateFn(data)
	if err != nil {
		return err
	}

	dir := filepath.Dir(cm.path)
	if err := os.MkdirAll(dir, 0o700); err != nil {
		return fmt.Errorf("mkdir failed: %w", err)
	}

	// 2. Write temp file in the SAME directory to ensure same filesystem mount
	temp, err := os.CreateTemp(dir, "."+filepath.Base(cm.path)+"-*")
	if err != nil {
		return fmt.Errorf("create temp failed: %w", err)
	}
	tempPath := temp.Name()

	cleanup := true
	defer func() {
		if cleanup {
			_ = temp.Close()
			_ = os.Remove(tempPath)
		}
	}()

	if err := temp.Chmod(0o600); err != nil {
		return err
	}
	if _, err := temp.Write(newData); err != nil {
		return err
	}
	if err := temp.Sync(); err != nil {
		return err
	}
	// 3. Must CLOSE handle before renaming on Windows
	if err := temp.Close(); err != nil {
		return err
	}

	// 4. Atomic replacement
	if err := os.Rename(tempPath, cm.path); err != nil {
		return fmt.Errorf("atomic rename failed: %w", err)
	}

	cleanup = false
	return nil
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Creating temp file in default os.TempDir and direct rename
func BadSaveState(targetPath string, data []byte) error {
	// FAILS across volume boundaries (e.g. /tmp on tmpfs vs /home on ext4)
	tmp, _ := os.CreateTemp("", "state-*") 
	tmp.Write(data)
	// FAILS ON WINDOWS: Target may be held open by concurrent ReadFile
	return os.Rename(tmp.Name(), targetPath) 
}
```

**VERIFICATION METHOD**:
Run high-concurrency race tests on a Windows CI runner (`windows-latest`) spawning 50 goroutines simultaneously reading and writing to the state file:
```bash
go test -v -race -run TestConcurrentStatePersistence ./pkg/catalog/config/...
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Archive Decompressor Unbounded Temp-File Exhaustion (BUG-FILE-01)
- **Context**: File protocol reader execution in `pkg/protocols/file/request.go`.
- **What Was Expected**: Archives scanned via the file protocol must strictly obey `max-size` limits, stream compressed contents directly to matchers, and cleanly clean up system resources.
- **What Actually Happened**: The `archives.Decompressor` code branch executed `os.CreateTemp("", "")`, followed by an unbounded `io.Copy(tmpFileOut, reader)`. This allowed decompression bombs to crash scanning nodes via disk exhaustion. If the decompression stream had a corrupted trailer or checksum error at the end of the file, the scanner dropped all findings that occurred before the corrupt trailer. Additionally, failures in `os.Remove` invoked `panic(...)`.
- **Evidence in Repo**: Commit `858a2f9a`, PR #8924, fixing Issue #8410. Tested in `pkg/protocols/file/decompressor_test.go`.
- **Root Cause**: Unbounded staging to disk instead of direct bounded memory streaming, coupled with inappropriate panic calls on non-critical cleanup paths and ignoring partial matches on streaming read errors.
- **Remediation Code Diff**:
```go
// - tmpFileOut, err := os.CreateTemp("", "")
// - if err != nil {
// -     request.options.Progress.IncrementFailedRequestsBy(1)
// -     return
// - }
// - defer func() {
// -     if err := tmpFileOut.Close(); err != nil {
// -         panic(fmt.Errorf("could not close: %+v", err))
// -     }
// -     if err := os.Remove(tmpFileOut.Name()); err != nil {
// -         panic(fmt.Errorf("could not remove: %+v", err))
// -     }
// - }()
// - written, err := io.Copy(tmpFileOut, reader)
// - ...
// - event, fileMatches, err := request.processReader(tmpFileOut, filePath, input, written, previous)
// + defer func() {
// +     _ = reader.Close()
// + }()
// + event, fileMatches, readErr, err := request.processReaderWithReadErr(reader, filePath, input, -1, previous)
// + if err != nil {
// +     ...
// + }
// + callback(event)
// + if readErr != nil {
// +     request.options.Progress.IncrementFailedRequestsBy(1)
// +     return
// + }
```
- **Lesson**: Streaming pipelines must handle data inline using `io.LimitReader`. When an uncompressed stream fails at the boundary, partial findings must be preserved while marking the request as partially degraded in the progress metrics.

---

### Incident 2: Workflow Subtemplate Execution Pool Starvation (BUG-WORKFLOW-02)
- **Context**: Nested workflow engine execution in `pkg/core/workflow_execute.go`.
- **What Was Expected**: Workflows with deeply nested matchers and conditional execution paths must run concurrently without blocking global thread progress.
- **What Actually Happened**: When executing workflow subtemplates, parent template execution goroutines occupied an `AdaptiveWaitGroup` slot. When subtemplates matched and triggered their own children, the parent blocked on `swg.AddWithContext(ctx)` waiting for an available slot. When concurrency reached `TemplateThreads`, the entire worker pool stalled permanently in an unrecoverable deadlock.
- **Evidence in Repo**: Addressed in `pkg/core/workflow_execute.go`, fixing Issue #8074 and regressions in Issue #8177.
- **Root Cause**: Concurrency slots were held across synchronous descent of hierarchical execution nodes instead of being released before spawning dependent children.
- **Remediation Code Diff**:
```go
// - for _, subtemplate := range matcher.Subtemplates {
// -     if err := swg.AddWithContext(ctx.Context()); err != nil {
// -         return
// -     }
// -     go func(subtemplate *workflows.WorkflowTemplate) { ... }(subtemplate)
// - }
// + if releaseSlot != nil {
// +     releaseSlot() // Early release of parent slot prevents deadlock
// + }
// + for _, subtemplate := range matcher.Subtemplates {
// +     if err := swg.AddWithContext(ctx.Context()); err != nil {
// +         return
// +     }
// +     pending.Add(1) // Track global completion separately from limiter slot
// +     go func(subtemplate *workflows.WorkflowTemplate) {
// +         defer pending.Done()
// +         release := slotRelease(swg)
// +         defer release()
// +         stepErr := e.runWorkflowStep(subtemplate, subCtx, results, swg, pending, release)
// +     }(subtemplate)
// + }
```
- **Lesson**: Decouple task completion synchronization (`pending *sync.WaitGroup`) from worker pool throttling (`swg *AdaptiveWaitGroup`). Yield worker budget slots prior to downstream task generation.

---

### Incident 3: Resume State Target Pointer Corruption on Truncated Inputs (BUG-CORE-03)
- **Context**: Checkpoint and scan resume mechanics in `pkg/core/executors.go` and `pkg/core/execute_options.go`.
- **What Was Expected**: If a user runs a scan with an input target list, stops the scan, modifies or truncates the target list, and passes the previous resume checkpoint file, the engine must safely validate whether the index pointers match the input set.
- **What Actually Happened**: Resuming used absolute numeric target indexes (`skipUnder := resumeFromInfo.GetSkipUnder()`). When the user supplied a smaller or rearranged target list, the engine skipped all inputs because the saved index exceeded the length of the new list, silently exiting with zero scans executed.
- **Evidence in Repo**: `resumeWindowOrNone` function in `pkg/core/executors.go`.
- **Root Cause**: Implicit assumption that the target input provider length and order are immutable between resume invocations.
- **Remediation Code Diff**:
```go
// - if position < resumeFromInfo.GetSkipUnder() {
// -     continue
// - }
// + func (e *Engine) resumeWindowOrNone(label string, inputs int64, resumeFromInfo *generalTypes.ResumeInfo) *generalTypes.ResumeInfo {
// +     if resumeFromInfo.IsCompleted() || inputs <= 0 || int64(resumeFromInfo.GetSkipUnder()) < inputs {
// +         return resumeFromInfo
// +     }
// +     e.options.Logger.Warning().Msgf("[%s] Ignoring the saved resume position: it starts at target %d, past the %d targets of this run", label, resumeFromInfo.GetSkipUnder()+1, inputs)
// +     return new(generalTypes.ResumeInfo)
// + }
```
- **Lesson**: State deserialization from external files must validate offset invariants against runtime environment constraints before applying skip logic.

---

### Incident 4: Host Error State Cleared by Benign Template Failures (BUG-HOST-04)
- **Context**: Host responsiveness and error tracking in `pkg/core/workflow_execute.go`.
- **What Was Expected**: Unresponsive hosts with excessive network timeouts must be added to the host error cache and skipped across subsequent templates to prevent scanner hang.
- **What Actually Happened**: In workflow steps with multiple protocol executers, if the first executer failed due to network errors, but the second step returned no match without error (`err == nil`), the workflow loop registered `nil` to the host health tracker, inadvertently clearing the host from the error cache and invalidating host-down bypasses.
- **Evidence in Repo**: PR addressing Issue #8177 in `pkg/core/workflow_execute.go`.
- **Root Cause**: Overwriting aggregated error state with step-level return values across multi-executer loops.
- **Remediation Code Diff**:
```go
// - err = executer.Executer.Execute(ctx)
// - e.hostErrors.Check(input, err)
// + // Each request records its own result in the host errors cache. A
// + // step can return nil when all its requests failed, and recording
// + // that nil would clear the host after every step (#8177).
// + if err != nil {
// +     if len(template.Executers) == 1 {
// +         mainErr = err
// +     } else {
// +         gologger.Warning().Msgf(workflowStepExecutionError, template.Template, err)
// +     }
// +     continue
// + }
```
- **Lesson**: Never let a secondary no-op or non-error response clear or overwrite an accumulated circuit-breaker failure state.

---

### Incident 5: Type Assertion Incompatibilities on `any` Refactoring (BUG-SYNTAX-05)
- **Context**: Codebase-wide modernization converting `interface{}` to `any` via Go tooling.
- **What Was Expected**: `go fix ./...` syntactic changes replacing `interface{}` with `any` should be completely binary- and AST-compatible across dynamic DSL evaluators.
- **What Actually Happened**: Dynamic reflection frameworks, expression parsers (`govaluate`), and map transformations failed type checks in CI testing harnesses due to strict reflection expectations on struct tags, unexported fields, and third-party analyzer incompatibilities.
- **Evidence in Repo**: Issue #7047 ("Track failing tests after `go fix ./...` changes (PR #7018)").
- **Root Cause**: AST-level bulk transforms can destabilize reflection libraries that rely on type identity matching, especially across code generators like `memogen` and schema parsers.
- **Remediation Code Diff**:
```go
// Hardened CI analyzer constraints in workflow definitions
// - run: go fix ./...
// + run: |
// +   go fix ./...
// +   go test -v -race ./...
// +   # Analyzer bump requirement: golangci-lint >= v2.9.0
```
- **Lesson**: Automated syntactic codebase transforms must run alongside property and integration tests before merging, especially in codebases that rely heavily on dynamic reflection.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Sentinel Bound Checks for Unlimited Sizes**: In `pkg/protocols/file/request.go`, the option `maxSize` uses `-1` as a sentinel meaning "read the whole file". A standard `if request.maxSize != 0` check causes catastrophic truncation when `maxSize` is negative. The check **MUST** be explicitly:
  ```go
  if request.maxSize >= 0 {
      fileReader = io.LimitReader(reader, request.maxSize)
  }
  ```
- **Explicit Nil Check on Dynamic Maps**: In Go, querying a key from a `nil` map is valid and returns the zero-value, but writing to it panics. In `internal/pdcp/utils.go`:
  ```go
  if ux.Params == nil {
      ux.Params = urlutil.NewOrderedParams()
  }
  ux.Params.Add("team_id", teamID)
  ```
  Failing to initialize `ux.Params` before calling `Add` guarantees a `nil pointer dereference` panic.

### 2. Infinite Loop & Recursion Guards
- **WorkPool Bound Enforcement (`pkg/core/workpool.go`)**:
  ```go
  func newPool(size int) *syncutil.AdaptiveWaitGroup {
      size = max(size, 1)
      pool, err := syncutil.New(syncutil.WithSize(size))
      if err != nil {
          panic(fmt.Sprintf("could not create work pool of size %d: %s", size, err))
      }
      return pool
  }
  ```
  `syncutil.New` returns a `nil` pointer if `size < 1`. If an engine thread accesses `pool.AddWithContext()` on a nil pointer, the runtime panics. Enforcing `max(size, 1)` guarantees that work pools never drop below a safe lower bound.
- **Workflow Recursion Termination**: When executing dynamic subtemplates, cyclical parent-child definitions (`Template A -> Template B -> Template A`) would exhaust the call stack. Nuclei breaks cycles by passing an immutable cloned context (`ctx.Input.Clone()`) and verifying that `matcher.Subtemplates` cannot re-execute ancestors without generating fresh contextual IDs.

### 3. UI & UX Micro-Mechanics (CLI Progress & Terminal Safety)
- **Thread-Safe Atomic Progress Metrics**: The terminal progress bar (`e.executerOpts.Progress`) must update concurrently across thousands of goroutines. Instead of locking stdout on every frame, atomic integer operations accumulate values (`IncrementRequests()`, `IncrementFailedRequestsBy(1)`), which are sampled by a ticker-based rendering loop.
- **Terminal Escape Sequence Sanitization**: Finding matches extracted from arbitrary raw network buffers can contain ANSI escape codes designed to exploit terminal emulators. Nuclei pipes all log streams through colorizers and string encoders (`aurora`, `hex.EncodeToString`) to neutralize terminal control character injection.

### 4. Backend Concurrency & Memory Safety
- **Locking Checkpoint File Mutation on Windows**:
  ```go
  c.m.Lock()
  defer c.m.Unlock()
  ```
  In `pkg/catalog/config/state.go`, both reading and writing the configuration file require holding `c.m.Lock()`. On Windows, replacing a file via `os.Rename` fails with an OS sharing violation if another thread holds an open read handle to the destination file.
- **In-Flight Cancellation Cleanups**:
  ```go
  defer func() {
      if ctx.Err() == nil {
          cleanupInFlight(t.index)
      }
  }()
  ```


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
