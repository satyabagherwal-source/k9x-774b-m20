# Domain G — Architecture Intelligence: Architecture Intelligence: codewhale-hq-codewhale-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq-codewhale-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:04:48.528Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-codewhale-hq-codewhale-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq-codewhale-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:04:48.528Z`  
> **Learning ID**: `LEARN-EVO-codewhale-hq-codewhale-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 57%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from codewhale-hq-codewhale-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/codewhale-hq-codewhale-learnings.md`  
> **Source**: github ([https://github.com/codewhale-hq/Codewhale](https://github.com/codewhale-hq/Codewhale))  
> **Source Version**: `dd8238db`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-14T09:03:39.835Z  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): codewhale-hq/Codewhale

---

## 1. Executive Forensic Architecture & System Mechanics

`codewhale-hq/Codewhale` is an open-source, multi-surface coding agent system engineered in Rust (MSRV 1.98, Edition 2024). It operates simultaneously as a high-density terminal user interface (TUI built on Ratatui), a headless execution engine (`codewhale exec`), a multi-agent orchestration runtime (Fleet workers and Python-scripted workflows), and a desktop UI shell backed by an application server protocol (`app-server-protocol`).

```
                              ┌──────────────────────────────────────────┐
                              │  Client Surfaces: TUI / Desktop App /    │
                              │  CLI Subprocess (`codewhale exec`)       │
                              └────────────────────┬─────────────────────┘
                                                   │
                                                   ▼
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Command & App-Server Layer (`crates/commands`, `crates/app-server-protocol`)                           │
│  - Capability injection: CommandContexts (take_clear, take_effort, take_feedback, take_hooks)          │
│  - JSON-RPC / Protocol negotiation: InitializeParams, ClientCapabilities, Notification opt-outs        │
└───────────────────────────────────────────────┬────────────────────────────────────────────────────────┘
                                                │
                                                ▼
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Worker Profile & Child Grant Substrate (`crates/agent-contract/src/worker_profile.rs`)                 │
│  - Non-escalation invariants: ChildGrant = RolePreset ∩ ParentGrant ∩ ExplicitScope                    │
│  - FileGrant: None < Read < Write                                                                      │
│  - ShellGrant: None < Inspect < Verify < Full                                                          │
│  - Multi-Axis Intersection: PermissionSet::intersect() & Ord::min lattice                             │
└───────────────────────────────────────────────┬────────────────────────────────────────────────────────┘
                                                │
                                                ▼
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ Execution & Hook Pipeline (`crates/config/src/hooks.rs`, `crates/commands/src/hooks.rs`)               │
│  - 16 Discrete Lifecycle Events: session_start, turn_end, tool_call_before/after, shell_env, etc.     │
│  - Hook Steering Contract: TransformsSubmittedText | DecidesToolCall | ContributesShellEnv | Observer │
│  - Native Shell Injector: Environment capture without subshell spawning                               │
└───────────────────────────────────────────────┬────────────────────────────────────────────────────────┘
                                                │
                                                ▼
┌────────────────────────────────────────────────────────────────────────────────────────────────────────┐
│ State, Persistence & Migration Engines (`crates/config/src/state_dirs.rs`, `setup_state.rs`)          │
│  - Atomic Sidecar Persistence: Atomic file write via tempfile rename + copy fallback                   │
│  - Safe Subdir Sanitization: Component validation rejecting ParentDir (..) and RootDir                 │
│  - Two-Phase Migration: ~/.deepseek -> ~/.codewhale with read-fallback failure recovery                │
└────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

The system solves four critical distributed AI agent problems:
1. **Sub-Agent Authority Escalation**: Preventing autonomous worker loops from escaping sandbox restrictions, modifying arbitrary system binaries, or exfiltrating data via child processes.
2. **State Graph Drift Across Async Turn Boundaries**: Reconciling out-of-order session message saves with pending Work/to-do projection updates without falsely reporting persistence crashes.
3. **Session Replay Integrity**: Projecting heterogeneous tool-card execution states (reads, writes, patches, inspections, shell calls, MCP executions) across persistent store reloads.
4. **Zero-Overhead Terminal Emulation Asset Serialization**: Converting 24-bit Truecolor terminal PTY session dumps into compact, DOM-safe representations without memory exhaustion or reflow stalls.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Monotonic Non-Escalation Authority Derivation via Bounded Lattices
**RULE**:
When spawning child tasks, sub-agents, or subprocess workers, child authority **MUST** be computed strictly as the mathematical intersection ($\cap$) of the caller's active authority, the role preset, and the explicit scope parameter. A derived child capability envelope **MUST NOT** exceed any single authority axis of its immediate parent under any parameter configuration.

**WHY**:
Allowing workers to instantiate child agents with default "full" or unconstrained profiles enables privilege escalation attacks: a read-only scout agent could delegate to a general builder agent, thereby executing arbitrary mutating commands or reaching out across network channels. By constraining permission types to ordered enums (e.g., `None < Inspect < Verify < Full`) and applying `Ord::min`, escalation becomes mathematically impossible at the type level.

**WHEN TO APPLY**:
Apply in any multi-agent orchestrator, container execution runtime, plugin system, or subprocess manager where delegated execution units run autonomously.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, serde::Serialize, serde::Deserialize)]
pub enum FileGrant {
    None,
    Read,
    Write,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord, serde::Serialize, serde::Deserialize)]
pub enum ShellGrant {
    None,
    Inspect,
    Verify,
    Full,
}

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ChildGrant {
    pub files: FileGrant,
    pub shell: ShellGrant,
    pub network: bool,
    pub spawn: bool,
}

impl ChildGrant {
    #[must_use]
    pub fn intersect_with_parent(&self, parent: &ChildGrant) -> Self {
        Self {
            // Ord::min enforces that the narrower authority strictly dominates
            files: self.files.min(parent.files),
            shell: self.shell.min(parent.shell),
            network: self.network && parent.network,
            // Spawning cannot be escalated: child must have parent permission AND remaining depth
            spawn: self.spawn && parent.spawn,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use opt-out or default-grant construction for delegated sub-agents
impl ChildGrant {
    pub fn create_child_vulnerable(role: &str, requested_shell: Option<ShellGrant>) -> Self {
        Self {
            // ANTI-PATTERN: Child grants override or default to full if not specified,
            // completely ignoring what the parent process is permitted to do!
            shell: requested_shell.unwrap_or(ShellGrant::Full),
            files: FileGrant::Write,
            network: true,
            spawn: true,
        }
    }
}
```

**VERIFICATION METHOD**:
Implement property-based tests (using `proptest` or `quickcheck`) asserting that for all random pairs of `(parent, requested_child)`, `child.intersect_with_parent(&parent) <= parent` holds true across every individual grant axis.

---

### 2. State-Projection Decoupling from Atomic Persistence Actors
**RULE**:
Secondary UI/telemetry projections derived from core entity state (such as to-do trees, work graphs, or badge statuses) **MUST NOT** return fatal errors through the primary entity persistence pipeline. If a derived projection detects that its target state has been superseded by a newer concurrent modification, the rejection **MUST** be classified as a stale projection discard, and **MUST NOT** trigger a persistence rollback or surface as an operational write failure.

**WHY**:
Conflating state storage persistence with projection cache freshness results in false-positive "Save Failed" alarms when the database or disk write succeeded, but an in-flight UI view update was intentionally discarded due to monotonic timestamp or sequence checks. This degrades operator trust and can induce cascading recovery loops.

**WHEN TO APPLY**:
Apply in any event-driven or actor-based persistence layer where serialized documents are written to disk/DB while simultaneously publishing real-time updates to UI components, TUI screens, or notification brokers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub enum SaveOutcome {
    Success { bytes_written: usize, projection_updated: bool },
    SavedWithStaleProjectionPending { reason: &'static str },
}

pub enum PersistenceError {
    DiskIo(std::io::Error),
    Serialization(serde_json::Error),
    LockPoisoned,
}

pub fn persist_session_state(
    disk_writer: &mut SessionStore,
    projection: &mut WorkGraphProjection,
    session: &SessionData,
    latest_work_version: u64,
) -> Result<SaveOutcome, PersistenceError> {
    // 1. Primary write MUST be authoritative and atomic
    let bytes = disk_writer.atomic_write(&session.id, session)?;

    // 2. Projection update is evaluated strictly within its own boundary
    if session.work_version < latest_work_version {
        // Discard stale projection publication without poisoning persistence status
        return Ok(SaveOutcome::SavedWithStaleProjectionPending {
            reason: "Active work projection has advanced beyond session snapshot version",
        });
    }

    projection.apply_update(&session.work_graph);
    Ok(SaveOutcome::Success { bytes_written: bytes, projection_updated: true })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER propagate stale in-memory projection mismatches as persistence failures
pub fn persist_vulnerable(store: &mut SessionStore, proj: &WorkGraphProjection, session: &SessionData) -> Result<(), String> {
    store.atomic_write(&session.id, session).map_err(|e| e.to_string())?;
    
    // ANTI-PATTERN: Raising an error on projection staleness forces callers to assume disk save failed!
    if !proj.matches(session) {
        return Err("Session could not be saved (a newer Work update remains pending)".to_string());
    }
    Ok(())
}
```

**VERIFICATION METHOD**:
Queue a synthetic checkpoint save carrying an older state version while concurrently triggering a newer Work update in an integration test. Assert:
1. The snapshot exists and is valid on disk.
2. The UI does not emit a `SessionSaveFailed` toast/alarm.
3. The latest Work graph state in memory is preserved without rollback.

---

### 3. Euclidean Color Quantization for Serialized Text Emulation Streams
**RULE**:
When serializing ANSI escape sequences or styled text runs into static markup (HTML, SVG, DOM nodes), adjacent character cells **MUST** be coalesced into a single run if their RGB components fall within an absolute Chebyshev/Euclidean distance threshold ($\Delta C \le \epsilon$) and their text decoration attributes match identically. A run's reference color **MUST** be anchored to the initial cell of that run to prevent gradient drift across sequential spans.

**WHY**:
Modern 24-bit Truecolor terminal outputs (such as smooth background gradients in headers or diff tools) generate unique RGB codes for nearly every horizontal cell. Rendering these without run compacting causes a 10x-50x explosion in DOM elements (e.g., 3,600 runs jumping to 30,800+ runs). This inflates payloads from hundreds of kilobytes to multiple megabytes, causing SSR cache upload timeouts and browser layout engine thrashing.

**WHEN TO APPLY**:
Apply in any build tool, terminal recording engine, web-based log viewer, or documentation generator that parses ANSI escape codes or PTY buffers into formatted markup.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export const COLOR_TOLERANCE = 4; // Max delta per RGB channel (out of 255)

interface CellStyle {
  fg: string; // Hex e.g. "#ffffff"
  bg: string;
  bold: boolean;
  dim: boolean;
  italic: boolean;
  underline: boolean;
  strike: boolean;
  wide: boolean;
}

function parseChannels(hex: string): [number, number, number] {
  return [
    parseInt(hex.slice(1, 3), 16),
    parseInt(hex.slice(3, 5), 16),
    parseInt(hex.slice(5, 7), 16),
  ];
}

function isNear(c1: string, c2: string, tolerance: number): boolean {
  if (c1 === c2) return true;
  const rgb1 = parseChannels(c1);
  const rgb2 = parseChannels(c2);
  return (
    Math.abs(rgb1[0] - rgb2[0]) <= tolerance &&
    Math.abs(rgb1[1] - rgb2[1]) <= tolerance &&
    Math.abs(rgb1[2] - rgb2[2]) <= tolerance
  );
}

export function compactRow(cells: Array<{ char: string; style: CellStyle }>): Array<{ text: string; style: CellStyle }> {
  const compacted: Array<{ text: string; style: CellStyle; blank: boolean }> = [];

  for (const { char, style } of cells) {
    const blank = char === " ";
    const lined = style.underline || style.strike;
    const last = compacted[compacted.length - 1];

    // INVARIANT: Neighboring cells coalesce only if decoration matches AND
    // colors are within tolerance of the run's anchor cell (last.style).
    const canJoin =
      last &&
      !style.wide &&
      !last.style.wide &&
      last.style.underline === style.underline &&
      last.style.strike === style.strike &&
      last.style.dim === style.dim &&
      isNear(last.style.bg, style.bg, COLOR_TOLERANCE) &&
      (!lined || isNear(last.style.fg, style.fg, COLOR_TOLERANCE)) &&
      (blank || last.blank || (last.style.bold === style.bold && isNear(last.style.fg, style.fg, COLOR_TOLERANCE)));

    if (canJoin) {
      if (last.blank && !blank) {
        last.style = { ...style, bg: last.style.bg, ...(lined ? { fg: last.style.fg } : {}) };
        last.blank = false;
      }
      last.text += char;
    } else {
      compacted.push({ text: char, style, blank });
    }
  }

  return compacted.map(({ text, style }) => ({ text, style }));
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// NEVER check distance against moving relative neighbor (causes unbounded drift),
// and NEVER emit 1:1 DOM nodes for terminal cell grids.
function compactVulnerable(cells: Array<{ char: string; style: CellStyle }>) {
  return cells.map(cell => {
    // ANTI-PATTERN: Generating a distinct <span> per cell ballooning DOM size to megabytes!
    return `<span style="background:${cell.style.bg};color:${cell.style.fg}">${cell.char}</span>`;
  }).join("");
}
```

**VERIFICATION METHOD**:
Run a regression test verifying that compacting a 100-column gradient bar with increments of 1 RGB unit per cell results in $\approx \lceil 100 / 4 \rceil \le 25$ runs rather than 100 distinct spans, and verify that the color delta between the original ANSI cell and the rendered span never exceeds `COLOR_TOLERANCE`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Resumed Sessions Drop Saved Tool Cards Across Replay Projections (BUG-TUI-REPLAY-01)
- **Context**: TUI session replay engine (`crates/tui/src/tui/history.rs`)
- **What Was Expected**: Reopening a saved session containing heterogeneous tool executions (file reads, edits, diffs, bash commands, MCP tools, sub-agent delegations) must reconstruct every tool invocation card, preserve failed exit statuses, retain relative workspace paths, and show outputs accurately.
- **What Actually Happened**: When restoring sessions from JSON storage, the history projection logic only recognized and rendered `update_plan` and `show_data` tool cards. All shell executions, edits, patch applications, image inspections, and code reviews were dropped from the visual transcript.
- **Evidence in Repo**: Closed Issue #7755, PR #7745, CHANGELOG v0.10.6 ("Codewhale v0.10.6 restores tool cards and answers when you reopen a session").
- **Root Cause**: An incomplete match block in `crates/tui/src/tui/history.rs:955-989` handled two specific tool names and silently ignored all other tool variants during the replay phase. Unpaired (in-flight when interrupted) tool calls lacked a synthesized "interrupted" termination state, causing deserialization parsers to drop unclosed brackets.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/history.rs
- match tool_call.name.as_str() {
-     "update_plan" => self.render_plan_card(&tool_call),
-     "show_data" => self.render_data_card(&tool_call),
-     _ => {} // SILENTLY DROPPED: Read, shell, edit, patch, mcp, etc.
- }
+ match tool_call.family() {
+     ToolFamily::Plan => self.render_plan_card(&tool_call),
+     ToolFamily::Data => self.render_data_card(&tool_call),
+     ToolFamily::Execution(exec) => {
+         let is_paired = self.has_matching_result(&tool_call.id);
+         let status = if is_paired {
+             self.resolve_terminal_status(&tool_call.id)
+         } else {
+             ExecutionStatus::Interrupted
+         };
+         self.render_execution_card(&tool_call, exec, status, self.workspace_root())
+     }
+     ToolFamily::Mcp(mcp) => self.render_mcp_card(&tool_call, mcp),
+ }
```
- **Lesson**: History reconstruction must rely on closed enumeration of tool families rather than string matching against specific tool names, and uncompleted tool invocations must be explicitly projected with an `Interrupted` status.

---

### Incident 2: Pending Work Projections Falsely Reported as Session Persistence Failures (BUG-TUI-WORKPROJ-02)
- **Context**: Session state persistence boundary (`crates/tui/src/tui/ui/session_state.rs` & `crates/tui/src/tui/app.rs`)
- **What Was Expected**: If an asynchronous task queues an older Work projection while a newer Work update is already being processed, the stale projection should be silently discarded, and the session save should complete successfully without triggering user alarms.
- **What Actually Happened**: The active Work graph detected a timestamp/version mismatch and returned `Err("a newer Work update remains pending")`. This rejection was propagated directly through `persist_with_pending_work_boundary`, triggering a UI-wide `SessionSaveFailed` alert ("Session could not be saved... Recent work may not be saved") despite the session snapshot having been saved to disk.
- **Evidence in Repo**: Closed Issue #7752; observed in session `0ab39e59` (436 messages on disk, checkpoint had 440 messages).
- **Root Cause**: Error propagation failure. The persistence orchestrator treated stale in-memory projection synchronization rejections as fatal I/O persistence errors.
- **Remediation Code Diff**:
```rust
// crates/tui/src/tui/app.rs
- let save_result = self.persist_session_snapshot(session_id);
- if let Err(e) = save_result {
-     self.emit_alarm(Alarm::SessionSaveFailed(e.to_string()));
- }

+ match self.persist_session_snapshot(session_id) {
+     Ok(_) => {}
+     Err(SessionPersistError::StaleWorkProjectionIgnored { pending_id }) => {
+         tracing::debug!("Stale work projection {pending_id} discarded; disk snapshot is valid");
+         // Distinct non-fatal classification: do NOT emit SessionSaveFailed
+     }
+     Err(SessionPersistError::IoOrActorFailed(e)) => {
+         self.emit_alarm(Alarm::SessionSaveFailed(e.to_string()));
+     }
+ }
```
- **Lesson**: Never route UI projection cache invalidation failures through the storage engine's error channel. A storage write is either committed or failed; projection divergence is an eventual-consistency artifact.

---

### Incident 3: Terminal Frame Compactor Style Run Explosion OOMing Build CI (BUG-WEB-TERMCOMPACT-03)
- **Context**: Static documentation terminal renderer (`web/scripts/terminal-frame.mjs`, `web/components/terminal-capture.tsx`)
- **What Was Expected**: Captured 24-bit Truecolor terminal frames with background gradients should serialize to lightweight HTML structures suitable for static site generation without blowing up the memory budget.
- **What Actually Happened**: Release 0.10.5 introduced terminal themes with subtle background color gradients. The previous compactor required exact RGB equality (`last.style === current.style`) to merge cells. This caused styled spans to surge from 3,607 to 30,827 runs. The landing page HTML ballooned from 0.6 MB to 2.5 MB, and the documentation page grew to 3.8 MB, crashing the CI deployment cache upload with an Out of Memory (OOM) error.
- **Evidence in Repo**: Commit `c8cbdbe7`, `web/lib/terminal-frame.test.ts`.
- **Root Cause**: Zero-tolerance exact matching on 24-bit RGB tuples across continuous gradient sweeps.
- **Remediation Code Diff**:
```javascript
// web/scripts/terminal-frame.mjs
- const index = indexOf(style);
- if (last && last[1] === index && !style.wide) last[0] += ch;
- else runs.push([ch, index]);

+ export const COLOR_TOLERANCE = 4;
+ function near(a, b, tolerance) {
+   if (a === b) return true;
+   const x = channels(a);
+   const y = channels(b);
+   return x.every((val, at) => Math.abs(val - y[at]) <= tolerance);
+ }
+ // Joins adjacent cells if within tolerance of the run's anchor cell
+ const joins = last && !style.wide && !last.style.wide &&
+   decoration(last.style) === decoration(style) &&
+   near(last.style.bg, style.bg, tolerance) &&
+   (!lined || near(last.style.fg, style.fg, tolerance)) &&
+   (blank || last.blank || (weight(last.style) === weight(style) && near(last.style.fg, style.fg, tolerance)));
```
- **Lesson**: High-fidelity terminal-to-DOM serializers must implement perceptual color quantization with fixed-anchor comparisons to prevent exponential DOM node growth.

---

### Incident 4: Mobile Viewport Render Distortion on High-Resolution Desktop Snapshots (BUG-WEB-RESPONSHOT-04)
- **Context**: Marketing and responsive documentation surface (`web/app/[locale]/page.tsx`, `web/data/desktop-media.json`)
- **What Was Expected**: Users browsing on mobile devices (screens $\le$ 40rem / 640px) should view legible details of agent command execution and approval controls.
- **What Actually Happened**: The desktop layout embedded a 1440px wide screenshot scaled down to 324px. The resulting typography was unreadable, and screen readers read alt text describing controls ("Allow and Deny buttons") that were physically scaled beyond human comprehension or clipped out of frame.
- **Evidence in Repo**: Commit `575b26c3`, `web/components/hero-surface-preview.test.tsx`.
- **Root Cause**: A single global image crop asset was used across all viewport media queries without synchronized, semantic alt text for narrow crops.
- **Remediation Code Diff**:
```tsx
// web/app/[locale]/page.tsx
- <DesktopShot id="approval" alt={d.directionShotAlt} sizes="(max-width: 64rem) 100vw, 60rem" />
+ <DesktopShot id="approval" narrow="approval-steps" alt={d.directionShotAlt} sizes="(max-width: 64rem) 100vw, 60rem" />

// web/gt-catalog/en.json
- "directionShotAlt": "The Codewhale desktop app. On the left is the session list; in the middle a task to fix a failing test waits for permission to run python3 -m unittest, with Allow and Deny.",
+ "directionShotAlt": "The Codewhale desktop app waiting for permission to run python3 -m unittest, with the note that it needs you to approve a command.",
```
- **Lesson**: Responsive image strategies using `<picture>` art-direction must provide dual-fidelity crops and constrain alt text invariants to only what is mutually visible in both wide and narrow viewports.

---

### Incident 5: State Directory Path Injection and Cross-Device Relocation Failure (BUG-CFG-STATEDIR-05)
- **Context**: State root path resolver and legacy migration (`crates/config/src/state_dirs.rs`)
- **What Was Expected**: Resolving or ensuring a state subdirectory (e.g., `sessions`, `models`) must never escape the `$CODEWHALE_HOME` root, and legacy migrations from `~/.deepseek` to `~/.codewhale` must succeed across different filesystems without data loss.
- **What Actually Happened**: Dynamic subdir arguments could traverse directories if unvalidated (e.g., `../../etc`). Furthermore, in containerized or cross-partition environments where `~/.deepseek` and `~/.codewhale` sat on separate mount points, atomic `std::fs::rename` failed with `EXDEV` (Invalid cross-device link), leaving the primary directory half-initialized and hiding legacy data.
- **Evidence in Repo**: Source code `crates/config/src/state_dirs.rs:37-64` and `migrate_legacy_state_dir:212-245`.
- **Root Cause**: Missing lexical path component validation combined with an unhandled `std::fs::rename` failure mode across mount boundaries.
- **Remediation Code Diff**:
```rust
// crates/config/src/state_dirs.rs
+ pub(crate) fn ensure_safe_state_subdir(subdir: &str) -> Result<()> {
+     if subdir.is_empty() { bail!("state subdir must not be empty"); }
+     let path = std::path::Path::new(subdir);
+     if path.is_absolute() || path.components().any(|c| matches!(c, std::path::Component::RootDir | std::path::Component::Prefix(_))) {
+         bail!("state subdir must not contain a root or prefix: {subdir}");
+     }
+     if path.components().any(|c| matches!(c, std::path::Component::ParentDir)) {
+         bail!("state subdir must not contain parent-dir (..) components: {subdir}");
+     }
+     Ok(())
+ }

// In migrate_legacy_state_dir:
  match std::fs::rename(&legacy, primary) {
      Ok(()) => Ok(LegacyStateMigration::Migrated(StateMigration { kind: StateMigrationKind::Relocated, ... })),
+     Err(err) => {
+         // Fallback on cross-device link (EXDEV) or permission boundary:
+         match copy_dir_into_place(&legacy, primary) {
+             Ok(()) => Ok(LegacyStateMigration::Migrated(StateMigration { kind: StateMigrationKind::Copied, ... })),
+             Err(copy_err) => Ok(LegacyStateMigration::Failed { legacy }),
+         }
+     }
  }
```
- **Lesson**: All filesystem directory traversals based on relative string keys must sanitize lexical path components. Migrations must feature a fallback copy strategy when crossing filesystem mount boundaries, preserving the source location if the migration fails.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Attachment Path Disambiguation**: In `crates/core/src/context_reference.rs`, attachment strings take the format `[Attached <kind>: <description> at <path>]`. On macOS, default screenshot filenames contain the string `" at "` (e.g., `Screenshot 2026-09-28 at 9.18.11 AM.png`).
  ```rust
  // DANGEROUS: Splitting on the last " at " cuts the filename in half!
  // let (desc, path) = rest.rsplit_once(" at ")?;
  
  // SAFE INVARIANT: Scan all match indices of " at ", testing the remainder for path absolute-ness:
  fn attachment_path(rest: &str) -> &str {
      if looks_absolute(rest) { return rest; }
      rest.match_indices(" at ")
          .map(|(idx, sep)| &rest[idx + sep.len()..])
          .find(|candidate| looks_absolute(candidate))
          .or_else(|| rest.rsplit_once(" at ").map(|(_, path)| path))
          .unwrap_or(rest)
  }
  ```
- **Hex Color Substring Slicing**: When parsing `#RRGGBB` strings, do not convert to integers via dynamic radix conversions on entire strings. Slice exact byte indices `[1..3]`, `[3..5]`, `[5..7]`.
- **Predicate Monotonicity via `Ord::min`**: Enums with security boundaries (`None < Inspect < Verify < Full`) must derive `PartialOrd, Ord` in ascending order of privilege. Intersecting policies via `a.min(b)` guarantees non-widening of capabilities.

### 2. Infinite Loop & Recursion Guards
- **Sub-Agent Delegation Depth Cap**: In `ChildGrant`, the `spawn` boolean is set to `false` whenever a child's parent execution was itself spawned from a delegated execution context:
  $$\text{child.spawn} = \text{parent.spawn} \land (\text{current\_depth} < \text{MAX\_AGENT\_RECURSION})$$
  This terminates self-replicating recursive agent loops at compile/validation time.
- **Terminal Run Aggregation Termination**: In `compactRow()`, the iteration traverses `for (const [ch, style] of cells)`. The termination proof rests on the finite length of the underlying fixed-size terminal grid row array (`columns` count, strictly verified before processing in `parse()`).

### 3. UI & UX Micro-Mechanics
- **Coarse Pointer Tap-Target Sizing**: In `web/app/styles/primitives.css`, interactive verification blocks use:
  ```css
  @media (pointer: coarse) {
    .dl-verify summary { padding-block: 0.75rem; }
  }
  ```
  This expands touch targets to meet the 48px hit-box threshold on mobile devices without affecting high-density desktop displays.
- **Strict Break Invariants for Asian Typography**:
  ```css
  :lang(zh) .dapp-title {
    max-width: 9.3em;
    line-height: 1.16;
    letter-spacing: -0.01em;
    line-break: strict;
    text-wrap: wrap;
  }
  ```
  Prevents punctuation marks from wrapping to the start of new lines and maintains balanced visual mass across CJK locales.

### 4. Backend Concurrency & Memory Safety
- **Atomic Sidecar Persistence**: In `crates/config/src/setup_state.rs`, `setup_state.json` updates bypass `config.toml` serialization locks by writing to a unique temporary file in the same directory (`tempfile::NamedTempFile::new_in(parent)`) followed by `tempfile.persist(target_path)`. This ensures POSIX-atomic replaces that avoid partial reads by concurrent processes.
- **Read-Fallback Without State Overwrite**: In `ensure_state_dir_with_migration`: If migration from `~/.deepseek` to `~/.codewhale` fails, the system **MUST NOT** create an empty primary directory. Creating an empty primary directory would cause

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
