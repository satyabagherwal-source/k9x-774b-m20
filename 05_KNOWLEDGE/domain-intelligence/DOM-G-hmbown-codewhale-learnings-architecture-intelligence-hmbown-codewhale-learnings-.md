# Domain G — Architecture Intelligence: Architecture Intelligence: hmbown-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:51:55.862Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:51:55.862Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hmbown-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hmbown-codewhale-learnings.md`  
> **Source**: github ([https://github.com/Hmbown/Codewhale](https://github.com/Hmbown/Codewhale))  
> **Source Version**: `0ce734e6`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-16T08:51:07.284Z  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): codewhale-hq/Codewhale

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Mission & Subsystem Topology
`codewhale-hq/Codewhale` is an enterprise-grade, local-first, multi-agent AI coding orchestration engine and terminal user interface (TUI) implemented in Rust (edition 2024, Rust MSRV 1.98 / toolchain 1.100.0). The codebase resolves three primary failure modes common to LLM-driven development environments:
1. **Unbounded Privilege Escalation Across Delegated Sub-Agents**: Sub-agent delegation commonly inherits or widens permissions implicitly. Codewhale enforces a strict mathematical lattice: child worker authority is computed via an intersection operator ($\text{Child} \subseteq \text{Parent} \cap \text{RolePreset} \cap \text{ExplicitScope}$), preventing permission inflation.
2. **State Desynchronization in Distributed Multi-Worker Execution**: In parallel task coordination, worker revival attempts and mid-flight aborts often result in corrupted execution graphs or premature lease increments. Codewhale implements an append-only, transactional task ledger (`FleetLedger`) with two-phase lease acquisition and atomic rollback.
3. **Session Persistence Corrupted by Speculative UI Projections**: In interactive terminals, long-running agent workflows generate optimistic projections (such as dynamic task graphs) that race against asynchronous disk persistence. Codewhale isolates optimistic UI state projections from underlying session serialization invariants.

```
                              ┌────────────────────────────────────────┐
                              │     User Interface & Entrypoints       │
                              │  (crates/tui, crates/cli, crates/repl) │
                              └──────────────────┬─────────────────────┘
                                                 │
                                                 ▼
                              ┌────────────────────────────────────────┐
                              │  Command Dispatcher & Hooks Pipeline   │
                              │       (crates/command-contract,        │
                              │    crates/commands, crates/hooks)      │
                              └──────────────────┬─────────────────────┘
                                                 │
                                                 ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│                             Orchestration Engine (crates/engine)                                 │
│                                                                                                  │
│   ┌───────────────────────────┐   Two-Phase Lease   ┌─────────────────────────────────────────┐  │
│   │       FleetManager        ├────────────────────►│               FleetLedger               │  │
│   │ (Worker Lifecycle & Runs) │◄────────────────────┤  (Append-Only Event Store & Compaction) │  │
│   └─────────────┬─────────────┘                     └─────────────────────────────────────────┘  │
│                 │                                                                                │
│                 ▼                                                                                │
│   ┌───────────────────────────┐                     ┌─────────────────────────────────────────┐  │
│   │    RuntimeThreadManager   │◄─── IPC / JSON-RPC ─┤             Extension Host              │  │
│   │ (Turn Control & Context)  │                     │       (Node/V8 Isolated Sandbox)        │  │
│   └─────────────┬─────────────┘                     └─────────────────────────────────────────┘  │
└─────────────────┼────────────────────────────────────────────────────────────────────────────────┘
                  │
                  ▼
┌──────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              Security & Substrate Boundaries                                     │
│                                                                                                  │
│   ┌───────────────────────────┐   Authority Clamp   ┌─────────────────────────────────────────┐  │
│   │   WorkerRuntimeProfile    ├────────────────────►│           Execution Sandbox             │  │
│   │ (ChildGrant Intersection) │                     │ (crates/sandbox, execpolicy, sanitize)  │  │
│   └───────────────────────────┘                     └─────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### 1.2 Boundary Isolation & Modular Layout
The workspace strictly segregates contracts, protocol definitions, business logic, and UI bindings into decoupled crates:
- `crates/agent-contract`: Defines capability classes, role presets (`FleetRole`), execution policies (`ShellPolicy`, `FileGrant`, `ShellGrant`), and non-escalation mathematical primitives (`ChildGrant::resolve`).
- `crates/app-server-protocol` & `crates/command-contract`: Zero-dependency, serializable data transfer objects (DTOs) and protocol interfaces, decouples RPC serialization from backend runtime engines.
- `crates/engine`: Core agent execution substrate containing the state machine, task execution graphs, LLM client connections, and the `FleetLedger` state engine.
- `crates/config`: Persisted configuration (`config.toml`), migration bridges for legacy file locations (`~/.deepseek` $\to$ `~/.codewhale`), and transactional JSON sidecars (`setup_state.json`).
- `crates/tui` & `vendor/codewhale-ratatui`: Event-driven terminal workspace rendering utilizing dual-buffer diffing, terminal mouse/keyboard tracking, and isolated context projection models.

---

## 2. Net-New Universal Engineering Rules

### 1. Two-Phase Leases with Invariant Restorations Must Guard Asynchronous Execution Starts
**RULE**:
When an entity claims an exclusive lease or increments an attempt counter over a persisted resource before executing an asynchronous operation, the lease reservation MUST remain tentative. If the asynchronous operation fails to start, the system MUST verify that no intervening state transitions occurred and transactionally withdraw the lease, restoring previous status, exact attempt counters, and execution timestamps. Systems MUST NOT allow unconfirmed attempt increments to persist across initiation failures.

**WHY**:
Incrementing attempt counters or mutating ledger states prior to confirming thread execution breaks downstream idempotent task tracking. Build artifacts, cached diffs, and verification receipts keyed by attempt ID become orphaned. Subsequent builds fail or miss recent workspace edits because the attempt sequence was incremented despite zero compute having occurred.

**WHEN TO APPLY**:
Apply to any distributed or local actor orchestration engine, distributed lock manager, task queue consumer, or state machine where lease acquisition precedes long-running process spawning.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone)]
pub struct LeaseReservation<T> {
    pub resource_id: String,
    pub attempt: u32,
    pub expected_sequence: u64,
    pub rollback_state: Option<T>,
}

pub struct TransactionalTaskManager<L: TaskLedger> {
    ledger: Arc<Mutex<L>>,
}

impl<L: TaskLedger> TransactionalTaskManager<L> {
    pub async fn execute_task_turn(
        &self,
        resource_id: &str,
        spawner: impl std::future::Future<Output = Result<ProcessHandle, SpawnError>>,
    ) -> Result<ExecutionReceipt, TaskError> {
        // Phase 1: Begin lease reservation under ledger lock
        let reservation = {
            let mut ledger = self.ledger.lock().await;
            ledger.reserve_lease(resource_id)?
        };

        // Asynchronous Initiation Window (Outside Ledger Lock)
        let process_result = spawner.await;

        match process_result {
            Ok(handle) => {
                // Phase 2: Confirm lease into Running status
                let mut ledger = self.ledger.lock().await;
                ledger.confirm_lease(&reservation)?;
                Ok(ExecutionReceipt::from(handle))
            }
            Err(spawn_err) => {
                // Rollback Phase: Restore previous state iff no race intervened
                let mut ledger = self.ledger.lock().await;
                let active = ledger.has_active_process(resource_id, reservation.attempt);
                if !active {
                    if let Err(rollback_err) = ledger.rollback_lease(&reservation) {
                        tracing::error!(
                            %resource_id,
                            %rollback_err,
                            "Failed to restore task state following spawn failure"
                        );
                    }
                }
                Err(TaskError::SpawnFailed(spawn_err))
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Committing state changes before proving process launch
pub async fn execute_task_leaky(ledger: &mut Ledger, task_id: &str) -> Result<()> {
    // Attempt counter permanently incremented in persistence
    ledger.record_task_running(task_id)?; // Mutates attempt: N -> N + 1
    
    // If this fails, N+1 is now locked or corrupt; prior result lost
    let process = launch_process(task_id).await?; 
    Ok(())
}
```

**VERIFICATION METHOD**:
Implement a failure injection harness where the process launcher returns `Err(SpawnError)` on turn start. Assert that:
1. `ledger.rebuild_state()?.tasks[id].status` matches its pre-invocation state (`Completed` or `Failed`, never `Leased`).
2. `task.attempts` is identical to pre-call attempt count.
3. Subsequent retry succeeds with identical attempt metadata.

---

### 2. Privilege Clamping by Non-Escalating Mathematical Set Intersection
**RULE**:
When spawning child agents, sub-processes, or sandboxed tasks, runtime capabilities MUST be evaluated through a monotonic narrowing operator ($\text{Child} = \text{Parent} \cap \text{Preset} \cap \text{Scope}$). The granted permission profile MUST NOT exceed the parent authority along any capability axis, regardless of caller requests or role declarations.

**WHY**:
Sub-agent configuration parameters provided by LLMs or external inputs can declare arbitrary roles (such as `Builder` or `FullAccess`). If authority is derived solely from the requested role or explicit allowlist without computing the intersection against the active parent frame, an unprivileged parent (such as a read-only `Reviewer`) can escalate permissions by spawning a privileged child.

**WHEN TO APPLY**:
Apply to all hierarchical authorization models, sub-agent spawning loops, worker profiles, and container or plugin sandboxes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum FileGrant {
    None = 0,
    Read = 1,
    Write = 2,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub enum ShellGrant {
    None = 0,
    Inspect = 1,
    Verify = 2,
    Full = 3,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ChildGrant {
    pub files: FileGrant,
    pub shell: ShellGrant,
    pub network: bool,
    pub tools: Vec<String>,
}

impl ChildGrant {
    #[must_use]
    pub fn derive_clamped(
        parent: &ChildGrant,
        role_preset: &ChildGrant,
        explicit_tools: Option<&[String]>,
    ) -> Self {
        // Enforce monotonic non-escalation across ordered capability lattices
        let files = std::cmp::min(parent.files, role_preset.files);
        let shell = std::cmp::min(parent.shell, role_preset.shell);
        let network = parent.network && role_preset.network;

        // Tool allowlist: intersection between parent tools and role/explicit tools
        let mut tools: Vec<String> = role_preset
            .tools
            .iter()
            .filter(|t| parent.tools.contains(t))
            .cloned()
            .collect();

        if let Some(explicit) = explicit_tools {
            tools.retain(|t| explicit.contains(t));
        }

        Self {
            files,
            shell,
            network,
            tools,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Resolving permissions purely from requested role
pub fn derive_dangerous(role_preset: &ChildGrant, user_scope: Option<Vec<String>>) -> ChildGrant {
    // CRITICAL SECURITY FLAW: Ignores parent constraints entirely.
    // A read-only parent spawning a "Builder" role gets full Write/Shell access!
    ChildGrant {
        files: role_preset.files,
        shell: role_preset.shell,
        network: role_preset.network,
        tools: user_scope.unwrap_or_else(|| role_preset.tools.clone()),
    }
}
```

**VERIFICATION METHOD**:
Property-based fuzzing with `proptest`: For any arbitrary `ParentGrant` and `ChildRequest`, assert that:
$$\forall c \in \text{DerivedCapabilities}: c_{\text{child}} \le c_{\text{parent}}$$

---

### 3. Path Splitting Over Formatted User Text Must Pin Delimiters via Structural Precedence
**RULE**:
When parsing structured targets from formatted text containing ambient delimiters (such as spaces or separator keywords like `" at "`), the parser MUST NOT use simple terminal splits (`rsplit_once` or `split_once`) without first validating whether candidate substrings satisfy absolute structural path predicates. Parsing MUST attempt prefix and candidate extraction matching absolute platform path signatures before falling back to legacy delimiters.

**WHY**:
Real-world filenames on modern OSes frequently contain spaces and target-like phrases (e.g., macOS default screen captures: `Screenshot 2026-09-28 at 9.18.11 AM.png`). Using `rsplit_once(" at ")` truncates the true filename to `9.18.11 AM.png`, dropping the directory prefix and base name. This breaks downstream context loading, image attachments, and tool calls.

**WHEN TO APPLY**:
Apply to any parser, tokenizer, or context resolver extracting filesystem paths, URIs, or compound references from natural language user input or semi-structured markup.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[must_use]
pub fn extract_path_from_descriptor<'a>(input: &'a str) -> &'a str {
    let trimmed = input.trim();
    if is_absolute_path_signature(trimmed) {
        return trimmed;
    }

    // Identify candidate splits based on structural absolute path signatures
    trimmed
        .match_indices(" at ")
        .map(|(idx, sep)| &trimmed[idx + sep.len()..])
        .find(|candidate| is_absolute_path_signature(candidate))
        // Fallback gracefully to rightmost split only if no valid absolute path candidate matched
        .or_else(|| trimmed.rsplit_once(" at ").map(|(_, path)| path))
        .unwrap_or(trimmed)
}

#[inline]
fn is_absolute_path_signature(path: &str) -> bool {
    let bytes = path.as_bytes();
    if bytes.is_empty() {
        return false;
    }
    // Unix root, home expansion, or Windows drive letter / UNC prefix
    bytes[0] == b'/' 
        || bytes[0] == b'\\' 
        || bytes[0] == b'~'
        || (bytes.len() >= 3 
            && bytes[0].is_ascii_alphabetic() 
            && bytes[1] == b':' 
            && (bytes[2] == b'\\' || bytes[2] == b'/'))
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naive splitting that truncates filenames containing delimiter keywords
pub fn extract_path_naive(input: &str) -> &str {
    // FAILS on "Screenshot 2026-09-28 at 9.18.11 AM.png" -> yields "9.18.11 AM.png"
    input.rsplit_once(" at ").map(|(_, path)| path).unwrap_or(input)
}
```

**VERIFICATION METHOD**:
Unit testing with realistic fixtures across Unix and Windows path conventions containing `" at "` tokens, verifying exact round-trip identity without path truncation.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Unstarted Fleet Revive Mutates Attempt and Masks Completed Results (BUG-FLEET-01)
- **Context**: `crates/app-server/src/runtime_api.rs`, `crates/engine/src/fleet/ledger.rs`, and `crates/engine/src/fleet/manager.rs`
- **What Was Expected**: Reviving a stopped or failed worker creates an active turn. If the turn initialization fails (e.g., coordinator thread unavailable or model rate-limited), the worker should retain its prior completed state, receipts, and attempt sequence.
- **What Actually Happened**: The worker lease was immediately acquired and committed in the ledger, incrementing the attempt count ($N \to N+1$). When `continue_thread_from_checkpoint` subsequently failed, the lease remained active. The original completion receipt was keyed to attempt $N$, causing the workspace to treat the task as unfulfilled and blocking downstream builds indefinitely.
- **Evidence in Repo**: Commit `78246163`.
- **Root Cause**: Premature single-phase execution. The mutation of the persisted attempt counter was conflated with the runtime lease reservation. The revocation logic was missing entirely from the error path of the asynchronous turn start.
- **Remediation Code Diff**:
```rust
// crates/app-server/src/runtime_api.rs
-    let (inspection, ledger_state) = codewhale_runtime::runtime_control::owner_work(move || {
-        let manager = open_fleet_manager(&revive_state)?;
-        let inspection = manager.revive_native_worker(&revive_worker_id)?;
-        let ledger_state = manager.rebuild_state().ok();
-        Ok((inspection, ledger_state))
-    }).await?;
-    let turn = state.runtime_threads.continue_thread_from_checkpoint(&thread_id, req).await?;
+    let (manager, lease) = codewhale_runtime::runtime_control::owner_work(move || {
+        let manager = open_fleet_manager(&revive_state)?;
+        let lease = manager.begin_native_revive(&revive_worker_id)?;
+        Ok((manager, lease))
+    }).await?;
+    let started = state.runtime_threads.continue_thread_from_checkpoint(&thread_id, req).await;
+    let turn = match started {
+        Ok(turn) => turn,
+        Err(err) => {
+            if !state.runtime_threads.fleet_attempt_has_active_turn(&thread_id, &lease.task_id, lease.attempt).await {
+                let _ = codewhale_runtime::runtime_control::owner_work(move || {
+                    manager.withdraw_native_revive(&lease)
+                }).await;
+            }
+            return Err(map_fleet_revive_err(err));
+        }
+    };
+    let (inspection, ledger_state) = codewhale_runtime::runtime_control::owner_work(move || {
+        let inspection = manager.confirm_native_revive(&lease)?;
+        let ledger_state = manager.rebuild_state().ok();
+        Ok((inspection, ledger_state))
+    }).await?;
```
- **Lesson**: Separate lease reservation (`begin`) from commit (`confirm`). Guard asynchronous dispatch failures with atomic compensations (`withdraw`) validated against the current sequence counter.

---

### Incident 2: Regular Expression Denial of Service (ReDoS) in Extension Host Semantic Version Parsing (BUG-SEC-02)
- **Context**: `crates/engine/extension-host/package.json` and bundled runtime distribution `dsh-composition-review.mjs`
- **What Was Expected**: Semantic version comparison in plugin manifests should parse ranges in linear time relative to input length.
- **What Actually Happened**: The extension-host bundled a version of `semver` vulnerable to CVE-2026-137201 / GHSA-rfgr-cjwv-66j6. Adversarially crafted version range strings containing unbounded whitespace and repetition patterns caused exponential regex backtracking, freezing the extension host process.
- **Evidence in Repo**: Commits `31748140` and `51277b05`.
- **Root Cause**: Use of non-linear backtracking regular expressions to strip whitespace and extract comparator tokens from version ranges.
- **Remediation Code Diff**:
```javascript
// crates/engine/extension-host/dist/dsh-composition-review.mjs
- // Vulnerable regex-based comparator parser
+ // node_modules/semver/internal/trim-comparator-whitespace.js
+ var whitespace = new Uint8Array(65536);
+ for (const char of WHITESPACE_CHARACTERS) {
+   whitespace[char.charCodeAt(0)] = 1;
+ }
+ var isWhitespace2 = (char) => char !== void 0 && whitespace[char.charCodeAt(0)] === 1;
+ var findDigitsEndIndex = (range, start, limit, digitRuns) => {
+   if (!isDigit(range[start])) return start;
+   let end = start + 1;
+   while (isDigit(range[end])) { end++; }
+   return Math.min(start + limit, end);
+ };
```
- **Lesson**: Do not use dynamic backtracking regular expressions on untrusted protocol tokens. Replace regex-based range tokenizers with discrete lookup tables (`Uint8Array`) and linear, single-pass pointer scanners.

---

### Incident 3: Committed Bundle Desynchronization Causes CI Drift (BUG-BUILD-03)
- **Context**: `crates/engine/extension-host/dist/`
- **What Was Expected**: Security patches targeting dependency manifests (`package-lock.json`) must synchronize committed build artifacts (`dist/`) in the same revision.
- **What Actually Happened**: Commit `31748140` patched `semver` to `7.8.6` across root and nested manifests but failed to regenerate `dist/dsh-composition-review.mjs`. Downstream CI pipelines running `git diff --exit-code -- dist` failed immediately on main.
- **Evidence in Repo**: Commit `51277b05`.
- **Root Cause**: Decoupled developer workflow. Manifest bumps occurred without running the bundle compiler or enforcing a pre-commit verification hook for committed distribution targets.
- **Remediation Code Diff**:
```json
// package.json
  "scripts": {
+   "ensure:extension-host": "node -e \"const fs=require('node:fs'),cp=require('node:child_process'),d='crates/engine/extension-host',l=d+'/package-lock.json',p=d+'/node_modules/.package-lock.json';if(!fs.existsSync(p)||fs.statSync(l).mtimeMs>fs.statSync(p).mtimeMs){const a=['--prefix',d,'ci','--ignore-scripts']...}\"",
+   "test": "npm test --workspaces --if-present && npm run ensure:extension-host && npm --prefix crates/engine/extension-host test && npm --prefix web test",
  }
```
- **Lesson**: Whenever compiled JavaScript/WASM artifacts are committed to source control, the test entrypoint must mechanically evaluate the mtime of dependencies and enforce artifact synchronization prior to executing test suites.

---

### Incident 4: Resumed Sessions Drop Interactive Tool History Cards (BUG-TUI-04)
- **Context**: `crates/tui/src/tui/history.rs:955-989`
- **What Was Expected**: Resuming a persisted session transcript must restore visual cards and metadata for all tool invocations (reads, writes, patches, shell executions, MCP calls).
- **What Actually Happened**: The session replay projection contained a hardcoded filter that re-instantiated only `update_plan` and `show_data` tool calls. Any session utilizing `read_file`, `exec_shell`, or MCP operations lost its historical cards upon `/resume`, displaying an empty or truncated transcript.
- **Evidence in Repo**: Issue #7755, PR #7745.
- **Root Cause**: Incomplete domain projection mapping during history deserialization. The projection layer treated unregistered tool families as ephemeral rather than defaulting to generic interactive tool cards.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/history.rs
- match tool_name {
-     "update_plan" => project_plan(card),
-     "show_data" => project_data(card),
-     _ => None, // CRITICAL: Silently swallowed all other tool families!
- }
+ match tool_name {
+     "update_plan" => project_plan(card),
+     "show_data" => project_data(card),
+     other => project_generic_tool_card(other, card), // Preserves shell, file, and MCP history
+ }
```
- **Lesson**: Replay projections must adhere to open-world assumptions. If an unmodeled record variant is encountered, project it into a safe, generic fallback rather than silently dropping state.

---

### Incident 5: Stale Work Graph Projections Propagated as False Persistence Alarms (BUG-TUI-05)
- **Context**: `crates/tui/src/tui/ui/session_state.rs` and `crates/tui/src/tui/app.rs`
- **What Was Expected**: If an optimistic in-memory Work graph is ahead of an asynchronous persistence snapshot, the system should reject the stale projection update while completing the actual session serialization without raising user alarms.
- **What Actually Happened**: `publish_saved_work_projection` returned an error (`"a newer Work update remains pending"`) when active state diverted from the snapshot. The orchestrator routed this error directly into `persist_with_pending_work_boundary`, displaying a persistent red error toast to the user (`"Session could not be saved"`), even though the session data had successfully flushed to disk.
- **Evidence in Repo**: Issue #7752.
- **Root Cause**: Error taxonomy conflation. An optimistic concurrency guard rejection (expected during rapid UI interactions) was classified as an I/O persistence failure.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/ui/session_state.rs
  match persist_result {
      Ok(()) => {
          if let Err(WorkProjectionError::StaleUpdatePending) = update_work_projection() {
              // Expected transient state: do not alarm user; pending work state dominates
+             tracing::debug!("Work projection update skipped: active graph is newer");
+             return Ok(SaveOutcome::SavedWithPendingWork);
          }
      }
-     Err(err) => emit_save_failure_alarm(err),
+     Err(err) => emit_save_failure_alarm(err), // Real disk I/O failure
  }
```
- **Lesson**: Decouple domain concurrency rejections from substrate I/O errors. An optimistic UI projection conflict must not trigger storage corruption alarms.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Operator Precedence in Flag Masking**: Bitwise capability operations must use explicit grouping parentheses.
```rust
// HAZARD: Let caps = Caps::CLEAR.union(Caps::PRESENTATION);
// Caps::CLEAR | Caps::PRESENTATION & Caps::MASK evaluates as CLEAR | (PRESENTATION & MASK)
let effective = (caps_a.bits() | caps_b.bits()) & CAPABILITY_MASK;
```
- **Signed vs. Unsigned Exit Code Boundaries**: Process exit codes in cross-platform tooling must be represented as `i64`, not `i32` or `u8`.
```rust
// On Windows, NTSTATUS error codes such as STATUS_ACCESS_VIOLATION are 0xC0000005 (3221225477).
// Storing as i32 causes an arithmetic overflow panic in debug mode, or sign-flips to -1073741819.
#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ProcessExit {
    pub exit_code: i64, // Must hold full 64-bit space to bridge Unix and NTSTATUS cleanly
}
```
- **String Slicing on UTF-8 Boundaries**: Never index slices using raw byte indices without checking `.is_char_boundary(idx)`.
```rust
// CRITICAL: Slicing on invalid boundary panics the entire runtime
pub fn safe_truncate_str(s: &str, max_bytes: usize) -> &str {
    if max_bytes >= s.len() {
        return s;
    }
    let mut boundary = max_bytes;
    while boundary > 0 && !s.is_char_boundary(boundary) {
        boundary -= 1;
    }
    &s[..boundary]
}
```

---

### 2. Infinite Loop & Recursion Guards
- **Lexical Recursion Limit on Sub-Agent Delegation**:
```rust
pub struct DelegationFrame {
    pub current_depth: u32,
    pub max_depth: u32,
}

impl DelegationFrame {
    pub const HARD_LIMIT: u32 = 8;

    pub fn enter_child(&self) -> Result<Self, EscalationError> {
        if self.current_depth >= self.max_depth || self.current_depth >= Self::HARD_LIMIT {
            return Err(EscalationError::RecursionDepthExceeded {
                depth: self.current_depth,
                limit: self.max_depth,
            });
        }
        Ok(Self {
            current_depth: self.current_depth + 1,
            max_depth: self.max_depth,
        })
    }
}
```
- **Cooperative Tokio Yielding in Replay Loops**: Unbounded event processing in Tokio worker threads causes microtask starvation:
```rust
// Process batch with deterministic cooperative yielding
let mut counter = 0u32;
while let Some(event) = stream.next().await {
    process_event(event)?;
    counter += 1;
    if counter % 64 == 0 {
        tokio::task::yield_now().await; // Invariant: Yield control every 64 iterations
    }
}
```

---

### 3. UI & UX Micro-Mechanics
- **Terminal Render Boundary Protection**: Terminal diff rendering fails or triggers visual artifacts if escape characters pollute strings. All raw text inserted into Ratatui spans must strip terminal escape sequences:
```rust
pub fn sanitize_terminal_text(raw: &str) -> String {
    // Strip control characters while preserving valid newlines and tabs
    raw.chars()
        .filter(|&c| c == '\n' || c == '\t' || !c.is_control())
        .collect()
}
```
- **Path Label Formatting Invariant**: Context display badges must format relative to the active workspace path while preserving the original canonical root internally:
```rust
pub fn format_context_label(canonical_target: &Path, workspace_root: &Path) -> String {
    canonical_target
        .strip_prefix(workspace_root)
        .map(|rel| rel.to_string_lossy().into_owned())
        .unwrap_or_else(|_| canonical_target.to_string_lossy().into_owned())
}
```

---

### 4. Backend Concurrency & Memory Safety
- **Directory Traversal Defense on State Resolution**:
```rust
pub fn ensure_safe_state_subdir(subdir: &str) -> Result<()> {
    if subdir.is_empty() {
        bail!("state subdir must not be empty");
    }
    let path = std::path::Path::new(subdir);
    if path.is_absolute() {
        bail!("state subdir must not be an absolute path: {subdir}");
    }
    if path.components().any(|c| matches!(c, std::path::Component::RootDir | std::path::Component::Prefix(_))) {
        bail!("state subdir must not contain a root or prefix: {subdir}");
    }
    if path.components().any(|c| matches!(c, std::path::Component::ParentDir)) {
        bail!("state subdir must not contain parent-dir (..) components: {subdir}");
    }
    Ok(())
}
```
- **Atomic Two-Phase Directory Relocation**:
```rust
// Move legacy directory atomically; fall back to recursive copy on cross-device boundary
match std::fs::rename(&legacy, primary) {
    Ok(()) => Ok(StateMigrationKind::Relocated),
    Err(err) => {
        copy_dir_into_place(&legacy, primary)?;
        // Invariant: Do NOT delete legacy until copy is entirely confirmed!
        Ok(StateMigrationKind::Copied)
    }
}
```

---

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Sentinel Collision Avoidance in JSON Protocol Deserialization**:
```rust
// Optional boolean flags must use skip_serializing_if to avoid schema pollution
#[derive(Debug, Clone, PartialEq, Eq, Default, Serialize, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct InitializeCapabilities {
    #[serde(default, skip_serializing_if = "std::ops::Not::not")]
    pub explicit_gateway_oauth: bool,
    #[serde(default)]
    pub experimental_api: bool,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub extensions: Option<HashMap<String, serde_json::Value>>,
}
```

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Boundary Decoupling**: Separation of engine contracts (`crates/agent-contract`), commands (`crates/commands`), and terminal interface (`crates/tui`).
- **Owner Work Dispatch Model**: Heavy synchronous disk or ledger operations run via dedicated background worker threads (`codewhale_runtime::runtime_control::owner_work`), preventing Tokio reactor starvation.
- **State Ownership**: Single-writer ownership model for the task ledger (`FleetLedger`).

### 2. Core Abstractions
- `ChildGrant`: Encapsulates file-system, process execution, and network authority as an immutable parameter object.
- `FleetLedgerRecord`: Discriminant-based enum implementing an append-only event-sourcing journal.
- `HookEvent`: Typed event bus defining execution boundaries (`SessionStart`, `ToolCallBefore`, `ShellEnv`).

### 3. Error Handling
- **Non-Swallowing Fallback**: Unreadable constitutions fallback to `ConstitutionValidity::Unreadable` without panicking.
- **Atomic Rollbacks**: Asynchronous tasks withdraw reservations if initiation fails.
- **Error Propagation**: Differentiates internal I/O errors from domain-level optimistic concurrency conflicts.

### 4. Testing
- **In-Memory Mocking Harnesses**: `MockLlmClient` allows scripted prompt/reply cycles.
- **Compaction Parity Invariant**: Tests run across both raw and compacted ledger states.
- **Fuzzing & String Verification**: Validates path parsers against edge-case filenames across Unix and Windows platforms.

### 5. Security
- **No Path Escapes**: Defensive verification ensures state paths cannot traverse above `$CODEWHALE_HOME`.
- **Credential Quarantine**: Setup state files (`setup_state.json`) store metadata summaries only, explicitly barring secret tokens.
- **Least-Privilege Execution**: Sub-agents derive permissions exclusively via mathematical set intersections.

### 6. Performance
- **Optimized Memory Allocation**: Dual allocation modes leveraging `mimalloc` or a pure-Rust allocator (`rusty-alloc`).
- **Zero-Copy Parser Scanners**:

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
