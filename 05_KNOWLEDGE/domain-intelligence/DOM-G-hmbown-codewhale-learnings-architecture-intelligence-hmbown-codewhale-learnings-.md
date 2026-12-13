# Domain G — Architecture Intelligence: Architecture Intelligence: hmbown-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "hmbown-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:47:51.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hmbown-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hmbown-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:47:51.970Z`  
> **Learning ID**: `LEARN-EVO-hmbown-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 76%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from hmbown-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/hmbown-codewhale-learnings.md`  
> **Source**: github ([https://github.com/Hmbown/Codewhale](https://github.com/Hmbown/Codewhale))  
> **Source Version**: `5ebe5dbf`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-13T09:47:05.741Z  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): codewhale-hq/Codewhale

---

## 1. Executive Forensic Architecture & System Mechanics

Codewhale is an enterprise-grade, multi-agent autonomous software engineering harness and terminal user interface (TUI) written in Rust (Edition 2024, Rust 1.98+ MSRV). It solves the problem of orchestrating non-deterministic Large Language Model (LLM) agents against local OS filesystems, process runtimes, and distributed tool networks (MCP, ACP, and Python/Node workflows) without succumbing to state desynchronization, privilege escalation, runaway loops, or unrecoverable context corruption.

```
+──────────────────────────────────────────────────────────────────────────────────+
|                                    USER / TUI LAYER                              |
|   Ratatui Alternate Screen | Composer | Modal Views (Fleet Board, Hooks, Config)  |
+─────────────────────────────────────────┬────────────────────────────────────────+
                                          │ Input / Action Stream
                                          ▼
+──────────────────────────────────────────────────────────────────────────────────+
|                                 APP & DISPATCH CORE                              |
|   Queue Settlement | Inline Triggers (/fleet) | Steering Fallbacks | Hooks Engine|
+─────────────────────────────────────────┬────────────────────────────────────────+
                                          │ Channel (mpsc / tokio::sync)
                                          ▼
+──────────────────────────────────────────────────────────────────────────────────+
|                                   ENGINE CORE                                    |
|  Turn Controls (Mutex<TurnControls>) | Cancellation Tokens | Internal Handoffs   |
|  Session State (Atomic Persistence)   | Tool Activation Cache | Context Compactor |
+───────────────┬─────────────────────────┴────────────────────────┬───────────────+
                │ SubAgent RPC / In-Memory Channel                 │ Model Stream
                ▼                                                  ▼
+────────────────────────────────────────+        +────────────────────────────────+
|          SUBAGENT MANAGER              |        |       LLM / PROVIDER CLIENT    |
|  Fleet Board Post Registry (BTreeMap)  |        |  Streaming SSE / Durations     |
|  Stall Detector & Monitor Cron         |        |  Context Pruning Engine        |
|  Worker Lifecycle (Mailboxes / Settled)|        +────────────────────────────────+
+───────────────┬────────────────────────+
                │ Fork / Sandbox Execution Boundary
                ▼
+──────────────────────────────────────────────────────────────────────────────────+
|                     CAPABILITY ENVELOPE & RUNTIME SANDBOX                        |
|  ChildGrant Non-Escalation Engine | ShellPolicy (Inspect, Verify, Full)          |
|  FileGrant (Read, Write) | Path Traversal Defensive Guard                        |
+──────────────────────────────────────────────────────────────────────────────────+
```

### Architectural Subsystem Boundaries
1. **Decoupled Engine vs. Presentation**: The engine (`crates/engine`) maintains core execution logic, event loops, tool activations, and context compaction. It communicates with the user interface (`crates/tui`) exclusively via asynchronous bounded message queues (`tokio::sync::mpsc`) and serialized event streams (`Event::SubAgentMailbox`, `Event::TurnComplete`). The engine can execute headless in CI/CD, as an App Server daemon (`crates/app-server`), or via stdin/stdout CLI dispatch (`crates/cli`).
2. **Authority & Capability Lattice (`crates/agent-contract`)**: Privilege escalation is mathematically barred via monotonic lattice intersection. Every worker profile (`ChildGrant`, `PermissionSet`, `ShellPolicy`) enforces that a delegated subagent can never exceed the permissions of its parent (`child_grant = parent_grant.intersect(child_request)`).
3. **The Fleet Coordination & Monitor Subsystem**: Multi-agent swarms communicate through an append-only shared state board (`FleetBoardPost`). The monitor runs asynchronously to detect idle stalls. Because the coordinator agent lacks an incoming worker mailbox, waking the coordinator is multiplexed through an internal runtime handoff sequence (`UserInputProvenance::SubAgentHandoff`), preventing recursive event loops while preserving thread-safe turn synchronization.
4. **Resilient State Persistence (`crates/config`, `crates/state`)**: Persisted sidecars (such as `setup_state.json` and session checkpoints) employ atomic write-then-rename primitives and explicit path validation routines, completely decoupling active in-memory projections from persistent storage actors.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Lattice-Bounded Non-Escalating Child Grant Invariant
**RULE**:
When an autonomous process, subagent, or delegated subsystem requests execution permissions, process authority, or filesystem scopes, the runtime MUST compute the granted authority exclusively through a monotonic algebraic intersection (`parent_profile.intersect(requested_child_profile)`) and ordered enum minimum (`min_with`). A child authority component MUST NEVER evaluate to a state more permissive than its immediate parent's active grant.

**WHY**:
Without monotonic intersection, dynamically spawned subagents, MCP tool invocations, or recursive worker processes can inadvertently regain escalated privileges (such as raw shell execution, arbitrary network fetch, or mutating filesystem writes) if the prompt, an external tool configuration, or an untrusted agent profile requests default or elevated settings.

**WHEN TO APPLY**:
Apply in any multi-agent harness, container spawner, RPC sandbox, plugin runner, or hierarchical execution model where sub-tasks inherit or negotiate runtime capabilities.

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
    Inspect = 1, // Read-only commands verified by AST classifier
    Verify = 2,  // Hardcoded workspace test/check tooling
    Full = 3,    // Arbitrary shell grammar
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct PermissionSet {
    pub write: bool,
    pub network: bool,
}

impl PermissionSet {
    #[must_use]
    pub fn intersect(self, other: Self) -> Self {
        Self {
            write: self.write && other.write,
            network: self.network && other.network,
        }
    }
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ChildGrant {
    pub files: FileGrant,
    pub shell: ShellGrant,
    pub permissions: PermissionSet,
    pub spawn_depth_remaining: usize,
}

impl ChildGrant {
    /// Pure, non-escalating grant resolution:
    /// Guaranteed: result <= parent on every discrete capability axis.
    #[must_use]
    pub fn derive_child(&self, requested: &ChildGrant) -> Result<Self, &'static str> {
        if self.spawn_depth_remaining == 0 {
            return Err("Delegation depth ceiling reached; spawn rejected");
        }

        Ok(Self {
            files: self.files.min(requested.files),
            shell: self.shell.min(requested.shell),
            permissions: self.permissions.intersect(requested.permissions),
            spawn_depth_remaining: self.spawn_depth_remaining.saturating_sub(1),
        })
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Default fallback or union assignment allows child escalation
impl ChildGrant {
    pub fn derive_unsafe(&self, requested: &ChildGrant) -> Self {
        Self {
            // BUG: If child requests Full, it overrides parent's Inspect/None
            shell: requested.shell,
            // BUG: Defaulting to true when requested or unconfigured
            permissions: PermissionSet {
                write: requested.permissions.write || self.permissions.write,
                network: requested.permissions.network,
            },
            spawn_depth_remaining: self.spawn_depth_remaining + 1, // BUG: Infinite spawn loop
        }
    }
}
```

**VERIFICATION METHOD**:
Enforce via property-based testing (`proptest` or `quickcheck`) proving that for all arbitrary inputs `(p, c)`, `derive_child(p, c).shell <= p.shell` and `derive_child(p, c).files <= p.files`.

---

### 2. Guarded Asynchronous Wake-Up Invariant for Mailboxless Sinks
**RULE**:
When an asynchronous monitor or background actor needs to wake an idle coordinator that lacks an incoming mailbox, the wake trigger MUST pass an exhaustive, multi-variable gate checking: (1) host thread ownership, (2) turn cancellation status, (3) pending user/external work queues, and (4) active turn acquisition locks BEFORE synthesizing a resumption turn. If admitted, the handoff payload MUST contain solely the monitor sequence/metadata, and MUST NOT inline raw worker evidence bodies into the prompt context.

**WHY**:
Allowing an asynchronous background monitor to resume a root session blindly leads to: (a) waking a coordinator while a user is actively steering or submitting a message, creating lock contention or race conditions; (b) waking a coordinator on an unmonitored or cancelled session; (c) duplicating conversational context by injecting large worker logs directly into the coordinator prompt instead of indexing them through a persistent blackboard (`FleetBoardPost`), exhausting context windows and token budgets.

**WHEN TO APPLY**:
Apply in multi-agent orchestrators, reactive control loops, long-polling background monitors, and supervisory watchdog threads.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct CoordinatorTurnAdviser {
    active_thread_id: Option<String>,
    turn_active: bool,
    pending_queue_len: usize,
    cancelled: bool,
    fleet_coordination_enabled: bool,
}

impl CoordinatorTurnAdviser {
    #[must_use]
    pub fn can_admit_monitor_nudge(&self, target_session: &str, current_session: &str) -> bool {
        // 1. Session alignment guard
        if target_session != current_session {
            return false;
        }
        // 2. Cancellation and external thread management guards
        if self.cancelled || self.active_thread_id.is_some() {
            return false;
        }
        // 3. Busy and contention guards
        if self.turn_active || self.pending_queue_len > 0 {
            return false;
        }
        // 4. Autonomous mode validation
        self.fleet_coordination_enabled
    }
}

// In the engine turn dispatch:
pub async fn deliver_fleet_stall(&mut self, post: FleetBoardPost) {
    if !self.coordinator_busy() && self.adviser.can_admit_monitor_nudge(&post.session_id, &self.session.id) {
        // Synthesize minimal metadata token; worker evidence stays on the shared board
        let marker = format!("Fleet monitor #{}", post.seq);
        self.resume_idle_coordinator_with_handoff(marker, UserInputProvenance::SubAgentHandoff).await;
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Bare nudge dispatch blindly waking the engine
pub async fn deliver_fleet_stall_broken(&mut self, post: FleetBoardPost) {
    // BUG: Inlines entire raw worker payload into model prompt, blowing up context budget
    let prompt = format!("Worker stalled! Evidence: {}", post.raw_worker_trace);
    // BUG: Does not check if user already cancelled or if a human message is queued in pending
    self.start_turn(prompt).await; 
}
```

**VERIFICATION METHOD**:
Integration test injecting a stall post across 6 distinct states: (1) active thread present, (2) session mismatch, (3) pending queue populated, (4) cancellation token tripped, (5) coordination disabled, and (6) legitimate idle. Assert `model.call_count() == 0` for states 1–5, and exactly `1` for state 6.

---

### 3. Atomic Path-Traversal-Free State Migration Invariant
**RULE**:
Filesystem state directory resolvers and migration routines MUST reject any path segment containing directory traversal components (`..`), prefixes, or absolute paths BEFORE calling filesystem APIs. When migrating legacy state directories across storage volumes, the operation MUST attempt atomic filesystem rename (`rename`) first, fall back to recursive directory copy with strict metadata preservation upon `EXDEV` (cross-device link), and NEVER delete or hide the legacy source until the destination has been completely synchronized.

**WHY**:
Unsanitized state directory parameters can escape application sandboxes via `../../` directory traversal. Furthermore, naive state migration that defaults to deletion or overwrites without validating cross-filesystem link boundaries (`EXDEV`) causes catastrophic data loss if the migration fails mid-stream or if multiple processes run concurrently.

**WHEN TO APPLY**:
Apply in configuration loaders, CLI home-directory migrators, state cache managers, and file-based session stores.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Component, Path, PathBuf};
use anyhow::{bail, Result, Context};

pub fn ensure_safe_state_subdir(subdir: &str) -> Result<()> {
    if subdir.is_empty() {
        bail!("state subdir must not be empty");
    }
    let path = Path::new(subdir);
    if path.is_absolute() {
        bail!("state subdir must not be an absolute path: {subdir}");
    }
    for component in path.components() {
        match component {
            Component::RootDir | Component::Prefix(_) => {
                bail!("state subdir must not contain a root or prefix: {subdir}");
            }
            Component::ParentDir => {
                bail!("state subdir must not contain parent-dir (..) components: {subdir}");
            }
            Component::Normal(_) | Component::CurDir => {}
        }
    }
    Ok(())
}

pub fn migrate_legacy_dir(legacy: &Path, primary: &Path) -> Result<()> {
    if primary.exists() || !legacy.exists() {
        return Ok(());
    }
    if let Some(parent) = primary.parent() {
        std::fs::create_dir_all(parent)
            .with_context(|| format!("failed creating parent {}", parent.display()))?;
    }
    
    // Attempt atomic move first (same filesystem)
    if std::fs::rename(legacy, primary).is_ok() {
        return Ok(());
    }

    // Fall back to safe deep copy without deleting legacy tree on failure
    copy_dir_recursive(legacy, primary)
        .with_context(|| format!("cross-device copy failed: {} -> {}", legacy.display(), primary.display()))?;
    
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blind path join and destructive remove_dir_all
pub fn unsafe_resolve_and_move(base: &Path, untrusted_sub: &str, legacy_base: &Path) {
    // BUG: Path traversal vulnerability: "../../etc/shadow" escapes base
    let target = base.join(untrusted_sub);
    let legacy = legacy_base.join(untrusted_sub);
    
    // BUG: If rename fails (e.g. across mount points), data is deleted or leaves corrupted target
    if std::fs::rename(&legacy, &target).is_err() {
        std::fs::remove_dir_all(&target).unwrap(); // Destructive race
    }
}
```

**VERIFICATION METHOD**:
Fuzz test passing path strings with variations of `../`, `..\\`, `C:\`, `/etc`, and null bytes through `ensure_safe_state_subdir` asserting that every malicious input yields an `Err`. Run migration tests against mock mount points (tmpfs) asserting legacy data persistence upon injected copy errors.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Mailboxless Fleet Coordinator Starvation on Worker Updates (BUG-ENGINE-01)
- **Context**: `crates/engine/src/core/engine.rs`, `crates/engine/src/tools/subagent/mod.rs`
- **What Was Expected**: When multi-agent Fleet workers write progress or completion status to the shared blackboard, an idle terminal coordinator must be nudged back to active processing to review outputs and dispatch next steps.
- **What Actually Happened**: The coordinator agent has no worker mailbox (`Event::SubAgentMailbox`). The stall monitor generated an event, but because it treated the coordinator as a worker, the event fell into a black hole or dropped silently when channel buffers filled. The coordinator remained indefinitely idle, stalling the entire workflow.
- **Evidence in Repo**: Commit `f2c686a9`, PR changelog update, and regression test `fleet_stall_wakes_the_idle_coordinator_once_with_internal_provenance` in `test_cases_16.rs`.
- **Root Cause**: The stall detection logic attempted to route mentions to coordinator mailboxes using `fleet_board_route_mentions`. The coordinator entity only exists as the active engine turn host, not a mailbox client. Furthermore, direct engine resumption lacked admission checks for queued follow-ups and active cancellation tokens.
- **Remediation Code Diff**:
```rust
// crates/engine/src/tools/subagent/mod.rs
- let _ = self.fleet_board_route_mentions(session, &post);
+ if !post.is_coordinator_stall() {
+     let _ = self.fleet_board_route_mentions(session, &post);
+ }
  Some(post)

// crates/engine/src/core/engine.rs
- if let Some(post) = stall_post {
-     let seq = post.seq;
-     let _ = self.send_event(Event::SubAgentMailbox { ... }).await;
- }
+ stall = stall_post;
  ...
+ if let Some(post) = stall {
+     self.deliver_fleet_stall(post).await;
+ }
```
- **Lesson**: Orchestrator entities and worker entities have fundamentally different scheduling topologies. A supervisor cannot be addressed via worker-to-worker mailbox queues; it requires an explicit internal runtime handoff triggered against the root engine turn controller.

---

### Incident 2: Outdated Fleet Mode Flag Inheritance in Queued Follow-Up Messages (BUG-TUI-02)
- **Context**: `crates/tui/src/tui/ui/dispatch.rs`, `crates/tui/src/tui/ui/tests.rs`
- **What Was Expected**: If a user submits an inline `/fleet` trigger while a turn is already running, the queued follow-up message must dynamically activate Fleet coordination mode upon dispatch, but only if authored by the human owner.
- **What Actually Happened**: Messages queued during an active turn retained stale composer metadata (`fleet_coordination = false`). When the active turn settled and the queue drained, the follow-up message was dispatched as an ordinary single-agent message, dropping the user's intent to switch to swarm orchestration.
- **Evidence in Repo**: Commit `e722df7b`, integration tests `queued_inline_fleet_activates_only_for_owner_input_after_turn_completion` and `queued_inline_fleet_activates_before_steering_a_running_turn`.
- **Root Cause**: Fleet activation was only evaluated at initial text entry time in the interactive composer. When messages were buffered in the queued steering pipeline, the dispatch loop failed to re-evaluate the inline triggers at the moment of dequeuing.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/ui/dispatch.rs
+ fn prepare_queued_fleet(
+     app: &mut App,
+     mut message: QueuedMessage,
+     recovery: DispatchRecovery,
+ ) -> Option<QueuedMessage> {
+     if let DispatchRecovery::Queued { restore_index, was_held } = recovery
+         && message.owner_input
+         && message.extension_command.is_none()
+         && (!message.fleet_coordination || app.external_agent.is_some())
+     {
+         match apply_inline_fleet_trigger(app, &message.display) {
+             InlineFleetTrigger::NotPresent => {}
+             InlineFleetTrigger::Activated => message.fleet_coordination = true,
+             InlineFleetTrigger::BlockedExternal => {
+                 restore_queued_message(app, Some(restore_index.unwrap_or(0)), was_held, message);
+                 return None;
+             }
+         }
+     }
+     Some(message)
+ }
```
- **Lesson**: Queued messages represent deferred intents. Command flags and operational modes must be re-validated at the execution boundary when transitioning from a queue buffer to active dispatch.

---

### Incident 3: Destructive Accidental Fleet Worker Cancellation via Single Keypress (BUG-TUI-03)
- **Context**: `crates/tui/src/tui/views/fleet_missions.rs`
- **What Was Expected**: In the `/fleet board` interactive TUI, pressing `c` on an active worker should prompt for confirmation or require an explicit arming step before terminating a running background subagent.
- **What Actually Happened**: The `c` key was directly wired to `ViewEvent::SidebarAgentCancel { agent_id }`. A user typing or accidentally grazing the `c` key during list scrolling immediately killed active long-running workers without recovery.
- **Evidence in Repo**: Commit `010b73c2`, modal view test suite, and changelog entry.
- **Root Cause**: The view state machine lacked a confirmation arming state (`armed_stop: Option<String>`). Key release and repeat events were also not filtered, causing immediate signal emission on initial press.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/views/fleet_missions.rs
+ if key.kind == KeyEventKind::Release
+     || (key.kind == KeyEventKind::Repeat && matches!(key.code, KeyCode::Char('c') | KeyCode::Enter))
+ {
+     return ViewAction::None;
+ }
+ if let Some(agent_id) = self.armed_stop.take() {
+     if key.code == KeyCode::Esc {
+         return ViewAction::Redraw;
+     }
+     if key.modifiers.is_empty()
+         && matches!(key.code, KeyCode::Char('c') | KeyCode::Enter)
+         && self.stop_target() == Some(agent_id.as_str())
+     {
+         return ViewAction::Emit(ViewEvent::SidebarAgentCancel { agent_id });
+     }
+ }
...
- KeyCode::Char('c') => {
-     let agent_id = self.overview_members().get(self.overview_selected)...;
-     agent_id.map_or(ViewAction::None, |agent_id| ViewAction::Emit(ViewEvent::SidebarAgentCancel { agent_id }))
- }
+ KeyCode::Char('c') if key.modifiers.is_empty() => {
+     self.armed_stop = self.stop_target().map(str::to_owned);
+     ViewAction::Redraw
+ }
```
- **Lesson**: Destructive terminal UI commands MUST use two-phase confirmation (arm then fire) keyed strictly to the specific entity ID, auto-disarming on cursor navigation or escape.

---

### Incident 4: Resumed Session Tool Card Projection Amnesia (BUG-TUI-04)
- **Context**: `crates/tui/src/tui/history.rs:955-989`
- **What Was Expected**: When resuming a saved interactive session (`/resume`), all tool invocations (shell execution, file reads, file patches, MCP integrations, image inspections) must render faithfully as completed or stopped cards in the terminal scrollback.
- **What Actually Happened**: Only `update_plan` and `show_data` tool records were re-projected. Resumed sessions completely wiped all shell commands, code diffs, and MCP outputs from the visual transcript, leaving the user with an incomplete, confusing history.
- **Evidence in Repo**: Issue #7755, PR #7745, `139 focused history tests`.
- **Root Cause**: The replay projection function in `history.rs` contained an incomplete match statement that explicitly matched only two tool enum variants and discarded the remaining families via a wild-card fallback `_ => None`.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/history.rs
  match tool_call.name.as_str() {
      "update_plan" => project_plan_card(tool_call),
      "show_data" => project_data_card(tool_call),
-     _ => None,
+     "exec_shell" | "bash" => project_shell_card(tool_call, ExecutionStatus::Stopped),
+     "write_file" | "edit_file" | "apply_patch" => project_patch_card(tool_call),
+     "read_file" | "list_dir" => project_filesystem_card(tool_call),
+     mcp_tool if mcp_tool.starts_with("mcp__") => project_mcp_card(tool_call),
+     other => project_generic_fallback_card(other, tool_call),
  }
```
- **Lesson**: When persisting and projecting state for visual replay, never use silent wildcard discards (`_ => None`) for heterogeneous domain entities. Every entity variant must be accounted for or logged via a typed fallback representation.

---

### Incident 5: False-Positive Session Persistence Alarm on Stale Work Projections (BUG-STATE-05)
- **Context**: `crates/tui/src/tui/ui/session_state.rs:108-127`, `crates/tui/src/tui/app.rs:7900-7913`
- **What Was Expected**: If an asynchronous task graph (Work/To-Do projection) update is superseded by a newer in-memory state during disk serialization, the system should quietly reject the stale projection while successfully committing the main session transcript.
- **What Actually Happened**: The rejection error `a newer Work update remains pending` was bubbled up through the top-level session persistence error boundary, triggering a high-severity user alert: `Session <id> could not be saved`. In reality, the 440-message session transcript had safely written to disk.
- **Evidence in Repo**: Issue #7752, Session `0ab39e59` post-mortem.
- **Root Cause**: Failure to separate data plane errors from view-projection synchronization errors. The persistence actor returned an aggregate `Result<()>`, conflating the critical disk commit with the non-critical Work graph UI projection.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/ui/session_state.rs
  match persist_session_document(&session_doc).await {
      Ok(()) => {
          // Non-blocking projection sync: stale projections do not fail session persistence
          if let Err(ProjectionError::StaleUpdatePending) = publish_saved_work_projection(&work_graph) {
              tracing::debug!("Stale Work projection skipped; newer update active");
          }
          Ok(())
      }
-     Err(err) => Err(err),
+     Err(err) => {
+         emit_alarm(AlarmKind::SessionSaveFailed, err.to_string());
+         Err(err)
+     }
  }
```
- **Lesson**: Differentiate between primary persistence invariants (data loss risks) and secondary projection consistency. A failure to update an auxiliary view projection must never masquerade as a catastrophic persistence failure.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Attachment Path Splitting**: In `crates/core/src/context_reference.rs`, attachment strings formatted as `[Attached <kind>: <desc> at <path>]` cannot be parsed with a simple `split_once(" at ")` or `rsplit_once(" at ")`. On macOS, screenshot filenames contain spaces and dates (e.g., `Screenshot 2026-09-28 at 9.18.11 AM.png`). The parser MUST iterate across all `match_indices(" at ")` and select the first occurrence whose trailing substring satisfies `looks_absolute()`, falling back to `rsplit_once` only if no valid absolute path component exists.
- **Exit Code Precision**: In `crates/config/src/hooks.rs`, exit code conditions MUST be typed as `i64`, NOT `i32` or `u8`. On Windows, crash exit codes (such as `0xC0000005`, Access Violation) evaluate to unsigned `3221225477`. Narrowing the exit code type to signed 32-bit integers causes silent mismatch bugs where hook conditions never trigger.
- **JSON Null vs Missing vs False**: In MCP and ACP protocol handlers (`crates/app-server-protocol`), tool schemas must differentiate between an explicitly null schema and an omitted schema. Deserializing an omitted field as `Value::Null` and forwarding it to OpenAI/DeepSeek API endpoints causes an immediate 400 Bad Request error. Child agents must omit the input schema field entirely (`skip_serializing_if = "Option::is_none"`) when absent.

### 2. Infinite Loop & Recursion Guards
- **Spawn Depth Ceilings**: In `crates/agent-contract/src/worker_profile.rs`, recursive delegation is bounded by an immutable decrement counter (`spawn_depth_remaining`). When `spawn_depth_remaining == 0`, any tool call attempting to spawn another subagent receives a hard error.
- **Monitor Nudge Suppression**: The Fleet monitor checks idle workers periodically. In `crates/engine/src/core/engine/tests/test_cases_16.rs`, when a stall is detected and an idle coordinator is nudged, subsequent evaluations against an unchanged board state MUST evaluate `check_and_nudge_fleet_stall` to `None`. The monitor sequence number (`seq`) acts as a monotonic watermark:
$$\text{Watermark}_{t+1} > \text{Watermark}_t$$
If no new posts exist since the watermark, the wake loop terminates immediately, preventing an infinite wake-up storm between the coordinator and the monitor.

### 3. UI & UX Micro-Mechanics
- **Crossterm Event Repeat Traps**: Terminal user interfaces receiving keyboard events via `crossterm` receive three event kinds: `KeyEventKind::Press`, `KeyEventKind::Repeat`, and `KeyEventKind::Release`. In `crates/tui/src/tui/views/fleet_missions.rs`, all actions MUST guard against `KeyEventKind::Release`. Furthermore, destructive arming keys (`c`, `Enter`) MUST explicitly ignore `KeyEventKind::Repeat`. If key-repeat events are processed, holding down `c` will arm AND fire

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
