# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: sheprd-labs-sheprd-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "sheprd-labs-sheprd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T11:16:22.955Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sheprd-labs-sheprd-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sheprd-labs-sheprd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T11:16:22.955Z`  
> **Learning ID**: `LEARN-EVO-sheprd-labs-sheprd-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 61%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from sheprd-labs-sheprd-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/sheprd-labs-sheprd-learnings.md`  
> **Source**: github ([https://github.com/sheprd-labs/sheprd](https://github.com/sheprd-labs/sheprd))  
> **Source Version**: `d9e6f1d9`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-28T11:16:12.417Z  
> **Learning ID**: `learn-github-sheprd-labs-sheprd`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): sheprd-labs/sheprd

---

## 1. Executive Forensic Architecture & System Mechanics

### Core System Mission & Problem Space
`sheprd` is a cross-platform desktop application (macOS, Linux, Windows via GPUI) accompanied by mobile remote companion clients (iOS via Swift/UIKit/SwiftUI and Android via Kotlin/Jetpack Compose) designed for **orchestrating multiple autonomous coding agents (e.g., Claude Code, Codex, T3 Code)** in isolated Git worktrees. It enables real-time steering, terminal emulation, diff review, and distributed fleet synchronization across local and remote SSH/relay-connected machines.

```
                      +------------------------------------------+
                      |               Mobile Node                |
                      |   (iOS: Swift / Android: Kotlin Compose)  |
                      +--------------------+---------------------+
                                           |
                   WebSocket / mTLS Relay  |  Binary Fleet Log Sync (P-256 / SHA-256)
                   JSON / Protobuf Stream  |  RFC 8628 Device Flow Token Leases
                                           v
+-----------------------------------------------------------------------------------+
| Desktop Host Engine (Rust / GPUI / Zed-Fork alacritty_terminal)                  |
|                                                                                   |
|  +-------------------------+  +--------------------------+  +------------------+  |
|  |   sheprd-gpui Subsystem |  | sheprd-remote-control    |  | sheprd-client    |  |
|  | - GPUI Element Tree     |  | - Relay Server / Broker  |  | - SSH Mux Pool   |  |
|  | - Composition & IME     |  | - FFI Reducer Bridge     |  | - Control Socket |  |
|  | - Chat Turn Folding     |  | - Host Key Fingerprinting|  | - Bound Retries  |  |
|  +------------+------------+  +------------+-------------+  +--------+---------+  |
|               |                            |                         |            |
|               v                            v                         v            |
|  +-----------------------------------------------------------------------------+  |
|  | Core Subsystems: Agent Client Protocol (ACP), Luau Automations,             |  |
|  | Process-Wrap Job Objects, Git Worktree VFS, Bounded Update Digest Reducer   |  |
|  +-----------------------------------------------------------------------------+  |
+-----------------------------------------------------------------------------------+
```

### Critical Architectural Boundaries & Subsystems
1. **Desktop Host (Rust / GPUI Workspace)**:
   - Built on GPUI (the GPU-accelerated UI toolkit from Zed) and a modified `alacritty_terminal` (Ghostty VT / Arbor revision). It denies all `unsafe_code`, `unwrap_used`, and `expect_used` across the entire workspace via Cargo lints.
   - Manages subprocess lifecycle with OS-specific isolation primitives: Windows Job Objects and POSIX process groups via `process-wrap`.
2. **Agent Client Protocol (ACP) & Chat Pipeline (`crates/sheprd-acp`, `crates/sheprd-chat-protocol`)**:
   - Implements structured turn management (`ChatTurn`, `EntryKind`, `ToolContent`, `AutomaticUpdate`).
   - Maintains strict folding semantics for high-frequency automatic background checks (e.g., continuous CI runs), preventing UI flood while ensuring rich artifacts (diffs, images, HTML cards) never fold into opaque single lines.
3. **Fleet Synchronization Engine (`crates/sheprd-fleet-ffi`, `core-fleet-log`)**:
   - Implements a tamper-evident distributed append-only ledger of fleet nodes and vouched SSH keys.
   - Cross-compiled as a shared native C library (`libsheprd_fleet_ffi.so`) called through JNI on Android and linked directly on iOS to ensure byte-for-byte deterministic log verification using P-256 (secp256r1) ECDSA signatures and canonical binary encoding.
4. **Transport & Relay Multiplexer (`crates/sheprd-ssh`, `crates/sheprd-client`)**:
   - Manages OpenSSH `ControlMaster`/`ControlPath` multiplexed Unix domain sockets inside private per-process directories (`0o700`).
   - Detects and recovers from stale PID collisions and OS-level privacy blocks (such as macOS Local Network permission refusals).

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Bounded Nonce Probing for Crash-Resilient Unix Domain Socket Directories
**RULE**:
When generating filesystem paths for IPC control sockets, named pipes, or transient lock directories keyed to Process IDs (PID), code **MUST NOT** assume that a matching PID implies an active, healthy master process, and **MUST NOT** reuse an existing directory unverified. Instead, the runtime **MUST** implement an atomic directory creation call (`DirBuilder::new().mode(0o700).create(...)` / `O_CREAT | O_EXCL`) within a bounded retry loop incrementing a monotonic counter (`MAX_TAKEN = 256`), skipping orphaned paths left by abnormal terminations.

**WHY**:
Modern operating systems, container runtimes, and CI runners aggressively recycle PIDs. If a previous process is killed (`SIGKILL`, kernel OOM, or power fault), it leaves its control socket directory intact on `/tmp`. When a newly spawned process inherits that exact PID, an unchecked path creation fails with `EEXIST`. If the software attempts to reuse the existing directory, it risks socket hijacking or protocol desynchronization. If it immediately fails, all downstream commands fall back to unmultiplexed connections, triggering connection pool exhaustion and rate limits.

**WHEN TO APPLY**:
Any daemon, CLI tool, or desktop application managing Unix Domain Socket control paths, SSH multiplexing (`ControlMaster`), local IPC fifos, or IPC lock files.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    fs::DirBuilder,
    io,
    os::unix::fs::DirBuilderExt,
    path::{Path, PathBuf},
    sync::atomic::{AtomicU64, Ordering},
};

const MAX_TAKEN: usize = 256;

pub struct ControlDir(PathBuf);

impl ControlDir {
    pub fn create_in(temp: &Path, prefix: &str) -> io::Result<Self> {
        static NEXT: AtomicU64 = AtomicU64::new(1);
        let mut tries = 0;
        loop {
            let name = format!(
                "{prefix}-{}-{}",
                std::process::id(),
                NEXT.fetch_add(1, Ordering::Relaxed)
            );
            let path = temp.join(name);
            
            // Atomic creation with owner-only (0700) permissions:
            // Fails with AlreadyExists if another process or a previous crashed
            // instance with the same PID left this directory behind.
            match DirBuilder::new().mode(0o700).create(&path) {
                Ok(()) => return Ok(Self(path)),
                Err(err) if err.kind() == io::ErrorKind::AlreadyExists && tries < MAX_TAKEN => {
                    tries += 1;
                }
                Err(err) => return Err(err),
            }
        }
    }

    pub fn path(&self) -> &Path {
        &self.0
    }
}

impl Drop for ControlDir {
    fn drop(&mut self) {
        let _ = std::fs::remove_dir_all(&self.0);
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: NEVER blindly create or reuse a PID-based socket directory.
pub fn create_unsafe(prefix: &str) -> PathBuf {
    let path = std::env::temp_dir().join(format!("{prefix}-{}", std::process::id()));
    if path.exists() {
        // HAZARD: Reusing stale directory left by dead process or foreign user
        return path; 
    }
    std::fs::create_dir(&path).unwrap(); // PANIC or crashes on PID reuse!
    path
}
```

**VERIFICATION METHOD**:
Automated integration test using a virtual temporary directory that pre-populates dummy directories matching the current process ID and consecutive counter numbers (`stem-number`), verifying that the factory skips existing directories without deleting them, finds the first unused slot within `MAX_TAKEN`, and cleans up only its own directory on `drop`.

---

### 2. Multi-Tenant Fully Qualified Grouping Keys for Automated Update Digests
**RULE**:
When folding, collapsing, or deduplicating continuous automated stream items (e.g., CI test runners, pull request status checks, health monitors) across projects or repositories, the collapsing discriminator key **MUST NOT** rely on naked entities or local identifiers (such as `#7` or `build-123`). The aggregation key **MUST** be fully qualified by tenant and repository namespace (e.g., `acme/app#7`), falling back to the raw subject only when namespace data is provably absent.

**WHY**:
In multi-repository and multi-agent systems, agents simultaneously monitor different repositories (e.g., frontend and backend microservices) that share overlapping monotonic pull request numbers (`#7`). Folding digests purely on subject strings leads to cross-repository state collision, where checks passing on `other/lib#7` overwrite and hide failing checks or active tasks on `acme/app#7`.

**WHEN TO APPLY**:
Event feed aggregators, chat timeline reducers, notification engines, and mobile push aggregators aggregating events across multiple workspaces or VCS repositories.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Clone, Debug, serde::Deserialize, serde::Serialize, PartialEq, Eq)]
pub struct Passing {
    /// Human-readable subject for UI display (e.g., "#7")
    pub subject: String,
    /// Fully qualified repository identifier (e.g., "acme/app#7")
    #[serde(default)]
    pub about: String,
    pub count: usize,
}

impl Passing {
    /// Canonical deduplication key ensuring cross-repo isolation
    pub fn aggregation_key(&self) -> &str {
        if self.about.is_empty() {
            &self.subject
        } else {
            &self.about
        }
    }
}

pub fn fold_passing_runs(mut runs: Vec<Passing>) -> Vec<Passing> {
    let mut grouped: std::collections::BTreeMap<String, Passing> = std::collections::BTreeMap::new();
    for item in runs {
        let key = item.aggregation_key().to_string();
        grouped.entry(key)
            .and_modify(|existing| existing.count += item.count)
            .or_insert(item);
    }
    grouped.into_values().collect()
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Grouping runs by naked UI label
if (run.subject == nextPassing.subject) {
    // BUG: Both acme/app#7 and other/lib#7 match and fold together,
    // corrupting independent repository build telemetry!
    run.count += nextPassing.count
}
```

**VERIFICATION METHOD**:
Property-based or unit test providing two identical PR numbers across two different repo namespaces (`acme/app#7` and `other/lib#7`) asserting that the aggregation engine produces two distinct summary lines instead of one collapsed line.

---

### 3. Non-Destructive Folding Invariant for Rich Agent Artifacts
**RULE**:
Any automated conversation turn-folding or message-collapsing engine **MUST NOT** fold or conceal turns containing interactive cards, file mutations (`Edit`, `Delete`, `Move`), visual diffs (`ToolContent::Diff`), or inline media (`ToolContent::Image`, fenced code blocks ` ``` `, `~~~`, or standalone links `[...]`). Automatic folding **MUST** be restricted strictly to pure informational notices that produce zero UI mutations or side-effects.

**WHY**:
Collapsing turns into an aggregated summary row ("3 checks passed") removes the child turns from the active DOM/render tree. If an agent executes a tool that deletes a file, produces a diff, outputs an image screenshot, or generates an interactive action button within what otherwise looks like an automated run, folding renders critical security-sensitive code changes and reviewable media invisible to the engineer.

**WHEN TO APPLY**:
AI agent chat interfaces, conversational IDE panes, audit logs, and workflow run trees.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, PartialEq, Eq)]
pub enum ToolKind {
    Read,
    Edit,
    Delete,
    Move,
    Execute,
}

pub enum ToolContent {
    Text(String),
    Diff { path: String, patch: String },
    Image { mime_type: String, data: Vec<u8> },
}

pub struct ToolInvocation {
    pub kind: ToolKind,
    pub content: Vec<ToolContent>,
}

pub fn is_foldable_plain_turn(entries: &[Entry]) -> bool {
    entries.iter().all(|entry| match &entry.kind {
        EntryKind::User | EntryKind::Thought => true,
        EntryKind::Notice | EntryKind::Image | EntryKind::Handoff => false,
        EntryKind::Agent { text } => !draws_more(text),
        EntryKind::Turn(summary) => summary.end == TurnEnd::Done && summary.patch.is_none(),
        EntryKind::Tool(tool) => {
            // Invariant: Modifying filesystem or displaying artifacts is never plain
            !matches!(tool.kind, ToolKind::Edit | ToolKind::Delete | ToolKind::Move)
                && !tool.content.iter().any(|c| matches!(c, ToolContent::Diff { .. } | ToolContent::Image { .. }))
        }
    })
}

fn draws_more(text: &str) -> bool {
    ["```", "~~~", "!["].iter().any(|needle| text.contains(needle))
        || text.lines().map(str::trim).any(|line| {
            (line.starts_with("::") && !line.starts_with("::next "))
                || (line.starts_with('[') && line.ends_with(')'))
        })
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Classifying turns as plain based solely on tool execution exit code
fn is_plain_bad(tool: &ToolInvocation) -> bool {
    // HAZARD: ToolKind::Delete or Image generation returns status 0 (Success),
    // causing destructive file operations or visual proofs to be hidden from user!
    tool.status == 0 
}
```

**VERIFICATION METHOD**:
Automated regression test feeding a sequence of automated updates containing embedded `ToolKind::Delete`, `ToolKind::Move`, and `ToolContent::Image` payloads, asserting that `updates.hides(entry_id)` evaluates to `false`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: SSH Multiplexing Failure After Process Termination Left Stale Directory
- **Context**: `crates/sheprd-client/src/control_dir.rs`
- **What Was Expected**: When `sheprd` starts an SSH master connection, it creates an owner-only directory in `/tmp` for the control socket. If a previous run was killed or crashed, subsequent instances should seamlessly acquire control directories.
- **What Actually Happened**: On a macOS CI runner that accumulated 35 aborted process directories, a new process was assigned a recycled PID. `DirBuilder::create` encountered `io::ErrorKind::AlreadyExists` and aborted. Every subsequent SSH invocation failed multiplexing, generating standalone SSH sign-in handshakes that exhausted network connections and failed CI.
- **Evidence in Repo**: Commit `2f4ef377`, tests in `crates/sheprd-client/src/control_dir.rs`.
- **Root Cause**: Directory naming used `{prefix}-{pid}-{atomic_counter}` with atomic starting at 1. If PID was recycled, counter 1 hit the leftover directory. There was no collision retry mechanism.
- **Remediation Code Diff**:
```rust
// - crates/sheprd-client/src/control_dir.rs (Pre-2f4ef377)
-        let name = format!("{prefix}-{}-{}", std::process::id(), NEXT.fetch_add(1, Ordering::Relaxed));
-        let path = Self::place(&std::env::temp_dir(), &name);
-        DirBuilder::new().mode(0o700).create(&path)?;
-        Ok(Self(path))

// + crates/sheprd-client/src/control_dir.rs (Post-2f4ef377)
+        const MAX_TAKEN: usize = 256;
+        let mut tries = 0;
+        loop {
+            let name = format!("{prefix}-{}-{}", std::process::id(), NEXT.fetch_add(1, Ordering::Relaxed));
+            let path = Self::place(temp, &name);
+            match DirBuilder::new().mode(0o700).create(&path) {
+                Ok(()) => return Ok(Self(path)),
+                Err(error) if error.kind() == io::ErrorKind::AlreadyExists && tries < MAX_TAKEN => {
+                    tries += 1;
+                }
+                Err(error) => return Err(error),
+            }
+        }
```
- **Lesson**: Never tie filesystem resource names strictly to PID without bounded collision recovery (`loop` + `MAX_TAKEN`). Never assume `/tmp` is wiped between runs.

---

### Incident 2: Cross-Repository PR Collapse in Chat Timeline
- **Context**: `crates/sheprd-chat-protocol/src/automatic/digest.rs`, `crates/sheprd-gpui/src/chat/updates.rs`, `android/core-model/src/main/kotlin/org/sheprd/model/UpdateTurns.kt`
- **What Was Expected**: Automated status check updates for pull requests from different repositories should remain distinct entries in the chat stream.
- **What Actually Happened**: If a user monitored multiple repositories where PRs had the same number (e.g., `acme/app#7` and `other/lib#7`), the digest summarizer folded both into a single line (`#7 · 2 checks passed`), giving false status indications.
- **Evidence in Repo**: Commit `a8da8941`, test `pull_requests_of_two_repositories_with_one_number_stay_apart`.
- **Root Cause**: The data class `Passing` used only `subject: String` (which was simply `"#7"`) for grouping and folding runs.
- **Remediation Code Diff**:
```rust
// - crates/sheprd-chat-protocol/src/automatic/digest.rs
- pub struct Passing {
-     pub subject: String,
-     pub count: usize,
- }
// ...
- if !subjects.contains(&subject) { subjects.push(subject); }

// + crates/sheprd-chat-protocol/src/automatic/digest.rs
+ pub struct Passing {
+     pub subject: String,
+     #[serde(default)]
+     pub about: String,
+     pub count: usize,
+ }
// ...
+ if !about.contains(&&*news.subject) { about.push(&news.subject); }
```
- **Lesson**: Aggregation boundaries must track fully-qualified namespaces, not visual labels designed for human display.

---

### Incident 3: Destructive Agent Tooling Concealed Behind Folded Check Lines
- **Context**: `crates/sheprd-gpui/src/chat/updates.rs`, `android/core-model/.../UpdateTurns.kt`, `ios/.../UpdateTurns.swift`
- **What Was Expected**: Turns where an autonomous agent modifies code or generates media should always remain visible for review.
- **What Actually Happened**: Only `ToolKind::Edit` and `ToolContent::Diff` were checked in the `is_plain` predicate. When an agent used `ToolKind::Delete`, `ToolKind::Move`, or returned an image screenshot via a tool, the turn was categorized as "plain" and folded into the background update line, obscuring deleted files and screenshots from the user.
- **Evidence in Repo**: Commit `a28088e4`, test `a_tool_that_changed_files_or_returned_a_picture_never_folds`.
- **Root Cause**: Incomplete pattern matching on tool mutations in `is_plain`.
- **Remediation Code Diff**:
```rust
// - crates/sheprd-gpui/src/chat/updates.rs
- EntryKind::Tool(tool) => {
-     tool.kind != ToolKind::Edit
-         && !tool.content.iter().any(|content| matches!(content, ToolContent::Diff { .. }))
- }

// + crates/sheprd-gpui/src/chat/updates.rs
+ EntryKind::Tool(tool) => {
+     !matches!(tool.kind, ToolKind::Edit | ToolKind::Delete | ToolKind::Move)
+         && !tool.content.iter().any(|content| {
+             matches!(content, ToolContent::Diff { .. } | ToolContent::Image { .. })
+         })
+ }
```
- **Lesson**: Whitelist read-only, non-visual operations for folding; never blacklist only a subset of mutating actions.

---

### Incident 4: Silent Fallback to Slow Cloud Relay on macOS Local Network Permission Block
- **Context**: `crates/sheprd-ssh`, `desktop/direct.rs`, GitHub Issue #2719
- **What Was Expected**: When connecting to a local LAN machine, `sheprd` should either connect directly with sub-millisecond latency or present an actionable diagnostic if OS privacy settings block it.
- **What Actually Happened**: macOS Local Network privacy permission silently blocked direct socket dials with `EHOSTUNREACH` ("no route to host"). The host key check failed, and the connection manager silently fell back to cloud relay without notifying the user, causing high latency and wasted bandwidth.
- **Evidence in Repo**: GitHub Issue #2719, commit message: *"fix: say when macOS blocks Sheprd from the local network"*.
- **Root Cause**: The dialing subsystem treated `HostUnreachable` as a general network failure rather than checking whether the OS process was denied Local Network authorization.
- **Remediation Pattern**:
```rust
// In desktop/direct.rs:
// If direct dial fails with HostUnreachable on macOS:
if all_lan_addresses_failed_with_unreachable() {
    if check_macos_local_network_authorization() == Permission::Denied {
        eprintln!("{}", sheprd_client::relay_host::LOCAL_NETWORK_REFUSED);
        return RouteProbeOutcome::LocalNetworkDenied;
    }
}
```
- **Lesson**: Treat OS-level sandbox and privacy permission denials as explicit first-class error states instead of collapsing them into generic transport timeouts or network unreachability.

---

### Incident 5: Windows CJK IME Composition Black Hole in Terminal Backends
- **Context**: GPUI terminal input pipeline, GitHub Issue #2572
- **What Was Expected**: Typing Traditional Chinese Zhuyin (Bopomofo) or Japanese Hiragana in terminal panes must show the inline composition string and candidate selection list at the cursor.
- **What Actually Happened**: Backends (Herdr 2, Sheprd, T3 Code) failed to handle Windows IME composition messages (`WM_IME_COMPOSITION`, `WM_IME_STARTCOMPOSITION`). Keystrokes were held in buffer limbo; nothing appeared on screen until the user pressed `Enter`, committing the raw or uncomposed buffer.
- **Evidence in Repo**: GitHub Issue #2572: *"[Bug]: Windows: Chinese Zhuyin (Bopomofo) IME composition is not shown"*.
- **Root Cause**: Terminal backend bypasses the platform's Text Input Method context, assuming standard raw key events (`WM_KEYDOWN`) instead of rendering intermediate pre-edit composition text.
- **Remediation Pattern**: Terminal pane input delegates must implement the platform's input method listener (`GPUI::TextInputHandler`), tracking pre-edit state and positioning the IME candidate window at the calculated cursor position.
- **Lesson**: Terminals are text editors; bypassing IME handling breaks internationalization for billions of CJK users.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision
- **Deep Immutability vs Shallow Mutation in State Trees**:
  In Kotlin Compose state holders (`FleetUiState.kt`), shallow `copy()` on data classes holding nested collections causes missed recompositions or unintended mutations. Notice `ConfirmedMerges.kt`:
  ```kotlin
  class ConfirmedMerges private constructor(private val keys: Set<String>) {
      // Invariant: Bounded LRU retention and defensive immutable set copy
      fun recording(pr: GitHubPullSummary) = 
          ConfirmedMerges((keys + pr.id.lowercase()).toList().takeLast(128).toSet())
  }
  ```
  Calling `keys + pr.id.lowercase()` instantiates a brand new set. `takeLast(128)` prevents memory leaks in continuous sessions.
- **Explicit Variable Passing in GraphQL/JSON Payloads**:
  In `GitHubClient.kt`, query interpolation into raw string templates is strictly prohibited:
  ```kotlin
  // Invariant: GraphQL variables MUST travel out-of-band in variables JSON map
  val variables = buildJsonObject {
      put("owner", owner)
      put("repo", repo)
      batch.forEachIndexed { index, number -> put("p$index", number) }
  }
  ```
  Injecting `number` or strings directly into query templates exposes the client to syntax errors or injection attacks when handling branch names with quotes or unicode.

### 2. Infinite Loop & Recursion Guards
- **Monotonic Directory Probing Upper Bound**:
  In `crates/sheprd-client/src/control_dir.rs`:
  ```rust
  const MAX_TAKEN: usize = 256;
  let mut tries = 0;
  loop {
      // Termination Invariant: Loop MUST terminate when tries >= MAX_TAKEN
      match DirBuilder::new().mode(0o700).create(&path) {
          Ok(()) => return Ok(Self(path)),
          Err(error) if error.kind() == io::ErrorKind::AlreadyExists && tries < MAX_TAKEN => {
              tries += 1;
          }
          Err(error) => return Err(error),
      }
  }
  ```
  Without `tries < MAX_TAKEN`, if `/tmp` contains 65,536 orphaned directories or the user filesystem hits quota, the function enters an infinite loop pegging CPU core at 100%.
- **Lazy Initialization Thread Safety Flags**:
  In `FleetUiState.kt`:
  ```kotlin
  val chatItems: List<ChatItem> by lazy(LazyThreadSafetyMode.NONE) { ... }
  ```
  Because `FleetUiState` is an `@Immutable` model consumed entirely within the main thread Compose snapshot engine, `LazyThreadSafetyMode.NONE` avoids synchronizing overhead. However, it must never be exposed across worker threads.

### 3. UI & UX Micro-Mechanics
- **Custom Hardware-Accelerated Dashed Borders**:
  In `QueuedPromptRow.kt`, standard borders cause pixel antialiasing blur. The app uses direct draw scope primitives:
  ```kotlin
  private fun Modifier.dashedBorder(color: Color): Modifier = drawWithContent {
      drawContent()
      val stroke = 1.5.dp.toPx()
      val radius = 16.dp.toPx()
      drawRoundRect(
          color = color,
          topLeft = Offset(stroke / 2, stroke / 2),
          size = Size(size.width - stroke, size.height - stroke),
          cornerRadius = CornerRadius(radius),
          style = Stroke(width = stroke, pathEffect = PathEffect.dashPathEffect(floatArrayOf(5.dp.toPx(), 4.dp.toPx()))),
      )
  }
  ```
  The inset calculation `topLeft = Offset(stroke / 2, stroke / 2)` and `size = Size(width - stroke, height - stroke)` guarantees the stroke path stays completely within the layout boundary, preventing parent clipping and subpixel reflow.
- **Target Row Fallback Chaining on Table Resets**:
  In `ios/SheprdRemote/Views/ChatTable/ChatTableController.swift`:
  ```swift
  // Invariant: Updates folded into an agent line lose their individual rows
  let targets = [id, standingEnds[id]].compactMap(\.self).flatMap { id -> [ChatTurnRow.ID] in
      [.entry(id), .prompt(id), .markdownBlock(id, 0)]
  }
  guard let index = targets.lazy.compactMap({ dataSource.indexPath(for: Self.idString($0)) }).first
  else { return false }
  table.scrollToRow(at: index, at: .middle, animated: !UIAccessibility.isReduceMotionEnabled)
  ```
  When navigating to an entry that has been folded, searching only for `.entry(id)` returns `nil`, breaking deep links. The resolution maps through `standingEnds[id]` to target the parent container row.

### 4. Backend Concurrency & Memory Safety
- **Strict Lint Ban on Panics**:
  From `Cargo.toml`:
  ```toml
  [workspace.lints.rust]
  unsafe_code = "deny"
  unused_qualifications = "deny"

  [workspace.lints.clippy]
  expect_used = "deny"
  unwrap_used = "deny"
  ```
  Denying `unwrap_used` and `expect_used` at the compiler level prevents background threads from crashing the native desktop application. All errors must propagate via `Result<T, E>`.
- **Bound Native Stderr Capture**:
  In SSH route probing (Issue #2719 post-mortem):
  Reading subprocess stderr without an upper bound allows a misbehaving remote process to flood the pipe, exhausting host RAM. The capture buffer is strictly clamped:
  ```rust
  // Stderr stream probe bounded to 4 KiB
  let mut buffer = [0u8; 4096];
  let n = stderr_reader.take(4096).read(&mut buffer)?;
  ```

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Input Sanitization for SSH Host Targets**:
  In `SshInstallerBridge.kt`, potential command injection characters are intercepted before shell formation:
  ```kotlin
  private val forbiddenHostChars = setOf('/', '\\', '\'', '"', '`', '$', '&', ';', '|', '<', '>')
  if (userPart.any { it.isISOControl() || it.isWhitespace() || it == '@' || it in forbiddenHostChars } ||
      host.any { it.isISOControl() || it.isWhitespace() || it in forbiddenHostChars }) {
      throw SshInstallerException("invalid_target", "Target contains unsupported characters.")
  }
  ```
  This defends against malicious host string payloads designed to break through terminal argument boundaries.

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Boundary Decoupling**: The system maintains a complete separation between the UI rendering surface (GPUI on desktop, Compose on Android, SwiftUI/UIKit on iOS) and the core protocol state engine. 
- **The Reducer Model**: All state updates (chat turns, fleet membership, workspace list) are processed through functional state reducers. State mutation happens by appending signed operations to a deterministic log.

### 2. Core Abstractions
- `ChatTurn`: Represents an atomic conversational interaction containing prompts, tool invocations, agent thoughts, diffs, and execution results.
- `UpdateDigest`: Encapsulates background check runs (`passing`, `mark`, `subject`, `about`).
- `FleetApiStatus` & `SignedFleetOp`: Primitive cryptographic structures for distributed consensus across trusted development machines without a central coordinator.

### 3. Error Handling
- **Categorical Error Classification**: Network failures are never exposed as raw socket strings.

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
