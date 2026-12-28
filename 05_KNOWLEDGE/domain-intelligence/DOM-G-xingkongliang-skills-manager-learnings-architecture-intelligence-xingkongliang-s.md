# Domain G — Architecture Intelligence: Architecture Intelligence: xingkongliang-skills-manager-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang-skills-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T10:44:56.970Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xingkongliang-skills-manager-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang-skills-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T10:44:56.970Z`  
> **Learning ID**: `LEARN-EVO-xingkongliang-skills-manager-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xingkongliang-skills-manager-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xingkongliang-skills-manager-learnings.md`  
> **Source**: github ([https://github.com/xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager))  
> **Source Version**: `28c9f62e`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-28T10:43:13.085Z  
> **Learning ID**: `learn-github-xingkongliang-skills-manager`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): xingkongliang/skills-manager

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Problem Statement & Domain Boundary
`skills-manager` addresses the developer tooling fragmentation problem in agentic coding workflows: modern AI agents (Claude Code, OpenAI Codex CLI, Cursor, Amp, Kiro, Cline, etc.) each maintain distinct, non-standardized directory layouts, configuration files, and invocation interfaces for third-party tools ("skills"). 

Without centralized orchestration, users encounter:
1. **Divergent Skill Synchronization**: Installing a skill in one agent does not propagate it to others.
2. **File Destructive Overwrites**: Agents running concurrently or installers blindly creating symlinks can truncate unmanaged user folders (`#363`).
3. **Execution Environment Divergence**: Agents running in non-interactive subshells lack the GUI environment PATH, causing CLI invocations to fail silently.
4. **Symlink Portability Breakdown**: Symlinks behave inconsistently across POSIX, macOS sandboxes, and Windows NTFS privilege models (where unprivileged symlink creation requires Developer Mode or fails outright with `ERROR_PRIVILEGE_NOT_HELD`).

`skills-manager` solves this by introducing a dual-layer architecture:
- **Rust Backend (Tauri v2 + SQLite + Custom Git Engine)**: Owns a canonical central repository (`~/.skills-manager/skills`), manages atomic hard-copy/symlink deployments into per-agent workspaces, manages AES-256-GCM encrypted backup syncs to remote Git hosts, and enforces lock-file concurrency constraints.
- **React Frontend**: Single-page application providing synchronized search (⌘K command palette), preset batching, diff views, and live file-system status tracking via IPC events (`app-files-changed`).

```
┌────────────────────────────────────────────────────────────────────────┐
│                        React 19 Frontend (UI)                          │
│  - CommandPalette (Modal/Esc trap)   - Library & Agent Workspaces      │
│  - Zustand / Context Stores          - Sonner Toasts & Status Banners  │
└──────────────────────────────────┬─────────────────────────────────────┘
                                   │ Tauri IPC (Commands + Events)
┌──────────────────────────────────▼─────────────────────────────────────┐
│                       Tauri Core (Rust Engine)                         │
│ ┌──────────────────────┐ ┌─────────────────────┐ ┌───────────────────┐ │
│ │   Central Repo &     │ │   RepoLock (FS)     │ │   Auto-Backup     │ │
│ │   Config Resolver    │ │   & Deadlock Guard  │ │   Debounced Engine│ │
│ └──────────┬───────────┘ └──────────┬──────────┘ └─────────┬─────────┘ │
│            │                        │                      │           │
│ ┌──────────▼────────────────────────▼──────────────────────▼─────────┐ │
│ │  SkillStore (SQLite) + Synchronized Git Merge Engine (ContentHash)  │ │
│ └───────────────────────────────────┬────────────────────────────────┘ │
└─────────────────────────────────────┼──────────────────────────────────┘
                                      │
            ┌─────────────────────────┴────────────────────────┐
            ▼                                                  ▼
┌──────────────────────────────┐            ┌────────────────────────────────────┐
│ Canonical Central Repository │            │ Per-Agent Workspaces (File System) │
│ ~/.skills-manager/skills/    │            │ - ~/.claude/skills/                │
│ - Skills Source Trees        │◀───────────┤ - ~/.codex/skills/                 │
│ - Sync Metadata (JSON)       │ Hard-copy/ │ - ./.cursor/skills/ (Project)      │
│ - SQLite DB (`skills.db`)    │ Symlinks   │ - ./.claude-disabled/ (Toggled off)│
└──────────────────────────────┘            └────────────────────────────────────┘
```

### 1.2 Critical Subsystem Abstractions
1. **Central Repository & Path Normalization (`central_repo.rs`)**:
   - Manages canonical paths (`home_base_dir()`, `base_dir()`, `skills_dir()`).
   - Implements two-phase repository relocation: when a user alters the central path in Settings, the path is staged as `pending_migration_from` in `repo-config.json`. The running instance does not switch mid-session; relocation and path repointing occur on the subsequent process launch.
2. **Atomic Verification CLI Bridge (`cli_bridge.rs`)**:
   - The GUI app bundles the CLI binary (`skills-manager-cli`). To allow external agents to discover and run it, the app copies the binary to `~/.skills-manager/bin`.
   - Protects against partial writes and antivirus lockups by writing to an ephemeral dot-prefixed file (`.skills-manager-cli.staged`), setting executable permissions (`0o755`), verifying binary functionality (`--version`), and executing an atomic replacement guarded by an unforgeable stamp file (`.version`).
3. **Muted File Watcher Loop Guard (`file_watcher.rs`)**:
   - Uses `notify::RecommendedWatcher` across all agent workspace directories.
   - Prevents UI re-render storms and infinite event loops: whenever the backend executes local deployment writes, it registers a `mute_self_writes(target_dir)` lease (default: 1200ms). Watches on events originating from `.git/` trees are rejected at the edge to prevent `git fetch` operations from triggering app-level sync cascades.
4. **Deterministic Content Fingerprinting (`content_hash.rs`)**:
   - Computes deterministic SHA-256 hashes of skill directories by walking entries in sorted order while stripping transient artifacts (`.git`, `__pycache__`, `node_modules`, `.venv`, `*.pyc`).
   - Normalizes Windows backslashes (`\`) to forward slashes (`/`) so cross-platform sync avoids hash divergence. Incorporates Unix executable bits (`mode & 0o111`) to detect permission transitions without altering payload text.

---

## 2. Net-New Universal Engineering Rules

### 1. Atomic Bridge Deployment with Pre-Flight Self-Verification and Stamp Invalidation
**RULE**:
When publishing, updating, or bootstrapping external helper binaries or CLI shims from a parent GUI application, the system MUST NOT copy or overwrite the target binary in-place, and MUST NOT rely on filesystem timestamps or exit codes alone. 

The system MUST:
1. Invalidate an external marker/stamp file prior to touching the filesystem.
2. Write the executable payload to a staging sibling file on the same filesystem mount point.
3. Apply executable permissions (`0o755` on Unix).
4. Spawn the staged binary with platform-appropriate GUI flags (e.g., `CREATE_NO_WINDOW` on Windows) and assert complete version string equality via stdout.
5. Execute an atomic rename across the destination target, retrying exclusively on OS sharing violations (Windows error 32).
6. Commit the stamp file only after the rename succeeds.

**WHY**:
In-place binary replacement fails catastrophically on Windows if an agent or background scanner has the binary mapped into memory (`ERROR_ACCESS_DENIED` or `ERROR_SHARING_VIOLATION`). If an installer or parent process crashes mid-write, a zero-byte or partially written binary remains on PATH. 

Subordinate agents executing this corrupt binary will either crash, hang, or invoke incompatible APIs. The stamp file acts as a cryptographic/semantic fence: downstream consumers verify the presence and contents of `.version` before executing the binary.

**WHEN TO APPLY**:
- Desktop frameworks (Tauri, Electron) bundling command-line utilities.
- Self-updating agent runtimes and daemon bridge installers.
- Any process exposing a dynamic binary interface across OS user boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Production Pattern: Rust (Tauri Subprocess Manager)
use anyhow::{bail, Context, Result};
use std::path::{Path, PathBuf};
use std::process::Command;

pub fn publish_bridge_binary(
    source_exe: &Path,
    dest_dir: &Path,
    bin_name: &str,
    expected_version: &str,
) -> Result<PathBuf> {
    let target = dest_dir.join(bin_name);
    let stamp_file = dest_dir.join(".version");
    let staged = dest_dir.join(format!(".{bin_name}.staged"));

    // 1. Fast-Path: Valid stamp and existing binary matches expected version
    if let Ok(stamp) = std::fs::read_to_string(&stamp_file) {
        if stamp.trim() == expected_version && target.is_file() {
            return Ok(target);
        }
    }

    // 2. Invalidate: Remove stamp first to signal distrust to external callers
    let _ = std::fs::remove_file(&stamp_file);

    std::fs::create_dir_all(dest_dir)
        .with_context(|| format!("Failed to create bridge directory {}", dest_dir.display()))?;

    // 3. Staged copy beside target (guarantees same filesystem for atomic rename)
    let _ = std::fs::remove_file(&staged);
    std::fs::copy(source_exe, &staged)
        .with_context(|| format!("Failed copying to staging path {}", staged.display()))?;

    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        std::fs::set_permissions(&staged, std::fs::Permissions::from_mode(0o755))
            .context("Failed setting executable permissions (0755)")?;
    }

    // 4. Pre-flight verification: Execute staged binary without GUI flash
    let mut cmd = Command::new(&staged);
    #[cfg(target_os = "windows")]
    {
        use std::os::windows::process::CommandExt;
        cmd.creation_flags(0x08000000); // CREATE_NO_WINDOW
    }
    let output = cmd
        .arg("--version")
        .output()
        .with_context(|| format!("Pre-flight verification failed for {}", staged.display()))?;

    if !output.status.success() {
        let _ = std::fs::remove_file(&staged);
        bail!("Staged CLI --version exited with status: {}", output.status);
    }

    let stdout_clean = String::from_utf8_lossy(&output.stdout);
    let reported_version = stdout_clean.split_whitespace().last().unwrap_or_default();
    if reported_version != expected_version {
        let _ = std::fs::remove_file(&staged);
        bail!("Version mismatch: expected '{expected_version}', got '{reported_version}'");
    }

    // 5. Atomic rename loop handling transient Windows sharing violations (AV scanners)
    const ERROR_SHARING_VIOLATION: i32 = 32;
    let mut attempts = 0;
    loop {
        match std::fs::rename(&staged, &target) {
            Ok(()) => break,
            Err(e) if cfg!(windows) && e.raw_os_error() == Some(ERROR_SHARING_VIOLATION) => {
                attempts += 1;
                if attempts > 20 {
                    let _ = std::fs::remove_file(&staged);
                    return Err(e).context("Sharing violation timeout replacing target binary");
                }
                std::thread::sleep(std::time::Duration::from_millis(100));
            }
            Err(e) => {
                let _ = std::fs::remove_file(&staged);
                return Err(e).context("Atomic rename from staged to target failed");
            }
        }
    }

    // 6. Write stamp file marking the binary trusted
    std::fs::write(&stamp_file, expected_version)
        .with_context(|| format!("Failed to commit stamp file {}", stamp_file.display()))?;

    Ok(target)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct in-place copy without verification or stamp fencing
pub fn bad_publish(source: &Path, target: &Path) {
    // BUG 1: If target is executing, Windows throws ERROR_ACCESS_DENIED.
    // BUG 2: If power loss occurs mid-copy, target contains corrupt/partial bytes.
    // BUG 3: External agent reading target immediately cannot verify if write completed.
    std::fs::copy(source, target).unwrap();
}
```

**VERIFICATION METHOD**:
Automated integration test executing concurrently during active child process invocation:
1. Spawn a lingering subprocess from `target`.
2. Invoke `publish_bridge_binary` with a simulated new version.
3. Assert that intermediate failures do not delete the old executable, that staged files are cleaned up upon failure, and that the `.version` stamp strictly reflects verified binaries.

---

### 2. Bidirectional Echo-Suppression Fence for File-Watcher IPC Loops
**RULE**:
When an application monitors directories using asynchronous file watchers while concurrently mutating those same directories via internal operational workflows (sync, copy, prune, migration), the system MUST NOT allow internal disk writes to emit generic refresh notifications back into the UI IPC pipeline. 

The watcher subsystem MUST implement a monotonic, path-scoped echo-suppression fence that:
1. Records write leases containing specific absolute root prefixes and a monotonically increasing deadline (`now + DELAY`).
2. Evaluates incoming watcher events against the fence.
3. Drops pure internal write echoes (`SelfWrite`).
4. Defers (buffers) events that touch foreign paths outside the suppressed root, emitting them once the mute window elapses.
5. Drops all file events where any component belongs to internal metadata engines (such as `.git/`).

**WHY**:
Failing to fence internal writes creates infinite cyclic storms:
`User Action` $\to$ `Backend Sync Write` $\to$ `OS FS Event` $\to$ `File Watcher Fire` $\to$ `IPC emit("refresh")` $\to$ `Frontend Query` $\to$ `Auto-repair / Git fetch` $\to$ `Disk Write` $\to$ `Infinite Loop`.

Furthermore, naive boolean mutes (`is_writing = true/false`) drop genuine user edits that happen concurrently on unmanaged files during a sync operation.

**WHEN TO APPLY**:
- Real-time synchronized desktop applications (Tauri, Electron, Flutter).
- Agent runtimes continuously indexing local workspace directories.
- Bidirectional Git or cloud sync clients.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified Production Pattern: Rust Monotonic Path-Scoped Mute Fence
use std::path::{Path, PathBuf};
use std::sync::{Mutex, OnceLock};
use std::time::Instant;

static EPOCH: OnceLock<Instant> = OnceLock::new();
static MUTE_STATE: OnceLock<Mutex<MuteState>> = OnceLock::new();

#[derive(Default)]
struct MuteState {
    deadline_ms: u64,
    roots: Vec<PathBuf>,
}

fn now_ms() -> u64 {
    EPOCH.get_or_init(Instant::now).elapsed().as_millis() as u64
}

fn mute_guard() -> &'static Mutex<MuteState> {
    MUTE_STATE.get_or_init(|| Mutex::new(MuteState::default()))
}

pub fn mute_self_writes(target: &Path, duration_ms: u64) {
    let now = now_ms();
    let mut state = mute_guard().lock().unwrap();
    
    // Reset roots if existing window has completely expired
    if now >= state.deadline_ms {
        state.roots.clear();
    }
    
    // Extend monotonic deadline
    state.deadline_ms = state.deadline_ms.max(now.saturating_add(duration_ms));
    
    let target_buf = target.to_path_buf();
    if !state.roots.iter().any(|r| target_buf.starts_with(r)) {
        state.roots.push(target_buf);
    }
}

#[derive(Debug, PartialEq, Eq)]
pub enum MuteVerdict {
    Live,       // Outside window: emit immediately
    SelfWrite,  // Inside window, matches internal write paths: suppress
    Foreign,    // Inside window, but touches distinct path: defer
}

pub fn evaluate_event_paths(paths: &[PathBuf]) -> MuteVerdict {
    let now = now_ms();
    let state = mute_guard().lock().unwrap();

    if now >= state.deadline_ms {
        return MuteVerdict::Live;
    }

    if !paths.is_empty() && paths.iter().all(|p| state.roots.iter().any(|r| p.starts_with(r))) {
        MuteVerdict::SelfWrite
    } else {
        MuteVerdict::Foreign
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Global boolean mute flag
static mut IS_MUTED: bool = false;

pub fn bad_sync(path: &Path) {
    unsafe { IS_MUTED = true; }
    std::fs::write(path.join("data.txt"), b"payload").unwrap();
    // BUG 1: Race conditions under concurrent threads.
    // BUG 2: Any genuine user edit on a different directory during this block is permanently discarded.
    // BUG 3: OS delivers FS notifications asynchronously with 10-500ms latency AFTER IS_MUTED becomes false.
    unsafe { IS_MUTED = false; }
}
```

**VERIFICATION METHOD**:
Property-based simulation:
1. Spawn background thread writing to `/path/internal/`.
2. Concurrently write to `/path/external/`.
3. Assert that `evaluate_event_paths` returns `MuteVerdict::SelfWrite` for internal paths, returns `MuteVerdict::Foreign` for external paths, and transitions to `MuteVerdict::Live` when `Instant` exceeds `deadline_ms`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Silent Backup Truncation Due to Missing Tag Anchors (BUG-SM-01)
- **Context**: Central Git backup engine and snapshot logging (`src-tauri/src/core/auto_backup.rs` & `src-tauri/src/core/git_backup.rs`).
- **What Was Expected**: When users configure auto-backup, background commits pushing to a remote Git repository should update the user-visible "Backup History" panel in the GUI and reflect current snapshot status. Clicking "Back Up Again" should create an explicit restorable snapshot even if the local working tree has no uncommitted file modifications.
- **What Actually Happened**: The frontend "Backup History" view strictly queried Git commits tagged with the glob `sm-v-*`. Auto-backup rounds committed and pushed code under the message `"auto backup"` without creating lightweight tags (to avoid tag pollution). Consequently:
  1. Auto-backup commits were completely invisible in the UI.
  2. The status card displayed "Backed up", but the sublabel warned: "Latest snapshot: None".
  3. Clicking "Back Up Again" saw a clean Git tree (`audit_log` showed `committed=false, pushed=false`), aborted early, and refused to create or push a tag on `HEAD`, leaving the user trapped in a perceived broken state.
- **Evidence in Repo**: Issue #757, PR #758, and commit `28c9f62e`.
- **Root Cause**: The backup history extraction logic was tightly coupled to Git reference tags (`refs/tags/sm-v-*`), while the backup execution pipeline treated tree modification (`git status --porcelain`) as a mandatory precondition for snapshot generation.
- **Remediation Code Diff**:
```rust
// src-tauri/src/core/git_backup.rs
- pub fn manual_backup(repo: &Path) -> Result<BackupResult> {
-     let status = get_status(repo)?;
-     if status.is_clean() {
-         return Ok(BackupResult::Noop);
-     }
-     commit_and_tag(repo)?;
-     push_to_remote(repo)
- }
+ pub fn manual_backup(repo: &Path) -> Result<BackupResult> {
+     let status = get_status(repo)?;
+     if !status.is_clean() {
+         stage_and_commit(repo, "manual backup")?;
+     }
+     // Invariant: Always tag HEAD if current commit lacks a snapshot tag,
+     // even if the working tree had no file changes.
+     let tag = ensure_snapshot_tag(repo)?;
+     push_commit_and_tag(repo, &tag)
+ }
```
- **Lesson**: High-level audit logs and history views must never filter exclusively on ephemeral metadata (tags) if the background automated pipeline deliberately omits that metadata. When manual actions are triggered on clean trees, reconcile state (tagging the current commit) rather than returning a no-op.

---

### Incident 2: Event Listener Leak & Modal Trapping on Keyboard Palette Escape (BUG-SM-02)
- **Context**: Command Palette search modal and overlay hierarchy (`src/components/CommandPalette.tsx`).
- **What Was Expected**: Pressing `Escape` while searching inside the command palette should close the palette search modal and stop event propagation, leaving whatever underlying modal, drawer, or sheet was previously open completely undisturbed.
- **What Actually Happened**: `CommandPalette` bound its `keydown` handler to `window`. When `Escape` was pressed, it executed `e.preventDefault()`, but failed to call `e.stopPropagation()`. Other components (such as underlying Radix dialogs or drawer sheets) also listened to `window` keydown events. The escape event fell through and closed the background workflow sheet along with the search bar, dropping unsaved user edits.
- **Evidence in Repo**: Commit `a59b4c64`, PR #815, `src/components/CommandPalette.test.tsx`.
- **Root Cause**: Incorrect DOM event capture target and propagation boundary. Using `window.addEventListener` bypasses React's synthetic event bubbling containment and triggers sibling listeners on `window` in registration order.
- **Remediation Code Diff**:
```tsx
// src/components/CommandPalette.tsx
  useEffect(() => {
    const onKey = (e: KeyboardEvent) => {
      if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === "k") {
        if (typing && !open) return;
        e.preventDefault();
-       setOpen((prev) => !prev);
+       if (open) close();
+       else onOpenChange(true);
      } else if (e.key === "Escape" && open) {
-       e.preventDefault();
+       // Dialogs and drawers listen on `window`: one that is open behind the
+       // search stays.
+       e.stopPropagation();
        close();
      }
    };
-   window.addEventListener("keydown", onKey);
-   return () => window.removeEventListener("keydown", onKey);
+   document.addEventListener("keydown", onKey);
+   return () => document.removeEventListener("keydown", onKey);
- }, [open, close]);
+ }, [open, close, onOpenChange]);
```
- **Lesson**: Modal escape hatches that overlay nested view hierarchies must attach to `document` and invoke `e.stopPropagation()` immediately to prevent parent containers listening on `window` from reacting to the event.

---

### Incident 3: Spurious Windows Console Window Flashing on Background Spawn (BUG-SM-03)
- **Context**: Binary execution wrappers (`src-tauri/src/core/cli_bridge.rs` & `src-tauri/src/core/file_manager.rs`).
- **What Was Expected**: Executing file manager reveals (`reveal_item`) or running the verification step of the CLI bridge (`skills-manager-cli --version`) should occur entirely in the background without UI disruption.
- **What Actually Happened**: On Windows, GUI subsystem applications (compiled without a console attached) that spawn CLI subsystem binaries via `std::process::Command` cause the Win32 subsystem to allocate and flash a black console window (`cmd.exe`/conhost) for 100-300ms before dismissing it. Users reported intermittent black flashes during startup and whenever skills were verified.
- **Evidence in Repo**: Issue #413, comments in `cli_bridge.rs` and `file_manager.rs`.
- **Root Cause**: Windows process creation flags default to inheriting or allocating standard console handles if the child image is marked as a console application in its PE header.
- **Remediation Code Diff**:
```rust
// src-tauri/src/core/cli_bridge.rs
  fn cli_command(path: &Path) -> Command {
      let mut cmd = Command::new(path);
+     #[cfg(target_os = "windows")]
+     {
+         use std::os::windows::process::CommandExt;
+         // 0x08000000 = CREATE_NO_WINDOW
+         cmd.creation_flags(0x08000000);
+     }
      cmd
  }
```
- **Lesson**: Every invocation of `std::process::Command` within a desktop application on Windows MUST specify `CREATE_NO_WINDOW` (`0x08000000`) unless explicitly designed to attach an interactive terminal.

---

### Incident 4: AppImage Host Library Pollution Crashing System File Managers (BUG-SM-04)
- **Context**: External binary dispatch (`src-tauri/src/core/file_manager.rs`).
- **What Was Expected**: Clicking "Show in Folder" or "Reveal in File Manager" on Linux distributions running inside an AppImage should cleanly launch `xdg-open` or the desktop environment's native file manager (Nautilus, Dolphin, Thunar).
- **What Actually Happened**: The AppImage runtime overrides `LD_LIBRARY_PATH` to ensure the bundled GUI app finds its bundled GLIBC/GTK dependencies. When `Command::new("xdg-open")` was executed without sanitizing the environment, child processes inherited the AppImage's bundled shared libraries. The system file manager failed to start or crashed with dynamic linker symbol errors (e.g., `libglib-2.0.so.0: symbol lookup error: undefined symbol`).
- **Evidence in Repo**: Issue #708, `super::host_process::use_host_libraries(&mut command)` call in `file_manager.rs`.
- **Root Cause**: Linux AppImage container leak: child host processes inherit containerized dynamic linker paths.
- **Remediation Code Diff**:
```rust
// src-tauri/src/core/file_manager.rs
  pub fn run(path: &Path, action: FileManagerAction) -> std::io::Result<ExitStatus> {
      let (program, args) = file_manager_command(path, action);
      let mut command = Command::new(program);
+     // xdg-open and the file manager it starts are host programs: in the
+     // AppImage they must not load the bundled libraries (#708).
+     super::host_process::use_host_libraries(&mut command);
      command.args(args).status()
  }
```
- **Lesson**: Sandboxed or self-contained Linux packaging formats (AppImage, Flatpak, Snap) that spawn arbitrary host system utilities MUST explicitly scrub runtime loader variables (`LD_LIBRARY_PATH`, `LD_PRELOAD`) back to host defaults.

---

### Incident 5: Antivirus Sharing Violations on Immediate Post-Verification Rename (BUG-SM-05)
- **Context**: Binary staging and replacement (`src-tauri/src/core/cli_bridge.rs`).
- **What Was Expected**: Once `skills-manager-cli --version` exits successfully during bridge deployment, the staging file `.skills-manager-cli.staged` should be immediately renamed to `skills-manager-cli.exe`.
- **What Actually Happened**: On Windows, antivirus engines (Windows Defender, CrowdStrike) attach read hooks to newly created and executed executables to perform immediate background heuristic scanning. Attempting to execute `std::fs::rename` immediately after child process termination returned OS Error 32 (`ERROR_SHARING_VIOLATION`), crashing the setup pipeline.
- **Evidence in Repo**: Issue #487, `rename_retrying_sharing_violation` in `cli_bridge.rs`.
- **Root Cause**: Windows handles to an executable are retained asynchronously by filesystem filter drivers for a brief window (50–500ms) after process termination.
- **Remediation Code Diff**:
```rust
// src-tauri/src/core/cli_bridge.rs
- std::fs::rename(&staged, &target)?;
+ fn rename_retrying_sharing_violation(from: &Path, to: &Path) -> std::io::Result<()> {
+     const ERROR_SHARING_VIOLATION: i32 = 32;
+     let mut attempts = 0;
+     loop {
+         match std::fs::rename(from, to) {
+             Ok(()) => return Ok(()),
+             Err(e) if cfg!(windows) && e.raw_os_error() == Some(ERROR_SHARING_VIOLATION) => {
+                 attempts += 1;
+                 if attempts > 20 {
+                     return Err(e);
+                 }
+                 std::thread::sleep(std::time::Duration::from_millis(100));
+             }
+             Err(e) => return Err(e),
+         }
+     }
+ }
```
- **Lesson**: Any file pipeline on Windows that executes an `.exe` and immediately performs write, rename, or delete operations on that same binary MUST implement exponential or fixed backoff retries explicitly catching Win32 error code 32 (`ERROR_SHARING_VIOLATION`).

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
1. **Search Relevance Sorting vs Numerical Truthy Cast**:
   In `src/components/CommandPalette.tsx`, skills must be ranked so that an exact name match always outranks a description match. 
   ```typescript
   // TOKEN-LEVEL INVARIANT: Explicit boolean-to-number arithmetic conversion
   const nameMatches = (s: ManagedSkill) => skillSearchMatches(skillQuery, [s.name]);
   
   // SAFE PATTERN:
   .sort((a, b) => Number(nameMatches(b)) - Number(nameMatches(a)))
   ```
   *Hazard Avoided*: Do not use `.sort((a, b) => a ? -1 : 1)` or loose subtraction. In JavaScript, `true - false === 1`, but TypeScript type-checkers disallow subtracting booleans unless explicitly cast via `Number()`. If `nameMatches` returns `0` (falsy) instead of `false`, bitwise or logical operators fail subtly.

2. **Windows Path Cross-Platform Byte Stream Canonicalization**:
   In `src-tauri/src/core/content_hash.rs`, hashing a directory across different operating systems must generate identical SHA-256 digests.
   ```rust
   // SAFE PATTERN:
   #[cfg(windows)]
   let relative_path = relative_path.replace('\\', "/");
   ```
   *Hazard Avoided*: In Windows, `Path::strip_prefix` produces path components delimited by `\`. In POSIX systems, `\` is a valid filename character and paths use `/`. Without forced normalization to forward slashes before digesting, a Git repository checked out with identical contents across Windows and macOS computes completely distinct hashes, triggering infinite false-positive conflict loops.

3. **Strict Zero vs Null/Undefined Disambiguation in Disk Sync Health**:
   ```typescript
   // src/components/Sidebar.tsx
   function getSyncHealthIndicator(health: SyncHealth, skillCount: number, t: TFunction) {
     // CRITICAL: 0 skills is NOT unhealthy; it is empty.
     if (skillCount === 0) return null;
     if (!health.healthy) return { color: "red", title: t("sync.error") };
     return null;
   }
   ```
   *Hazard Avoided*: Using `if (!skillCount)` causes `skillCount = 0` to evaluate to true, which would accidentally return early and swallow real health warnings if the signature defaulted or if checking for an uninitialized collection (`undefined`).

---

### 4.2 Infinite Loop & Recursion Guards
1. **Watch-Triggered Fetch Cascade Prevention**:
   ```rust
   // src-tauri/src/core/file_watcher.rs
   fn should_emit(event: &Event) -> bool {
       if event.paths.is_empty() {
           return false;
       }
       // Drop events that come exclusively from `.git/` subtrees. `git fetch`
       // writes FETCH_HEAD/refs/packed-refs every time refreshGitStatus runs;
       // forwarding those to the UI causes refreshAppData → setManagedSkills →
       // refreshGitStatus to loop back into another fetch.
       event.paths.iter().any(|p| !is_in_git_dir(p))
   }
   ```
   *Termination Proof*: `is_in_git_dir` decomposes the `Path` into components:
   ```rust
   fn is_in_git_dir(path: &Path) -> bool {
       path.components().any(|c| c.as_os_str() == std::ffi::OsStr::new(".git"))
   }
   ```
   Since all Git metadata operations modify only paths inside `.git/`, filtering them out at the ingress of the watcher bounds the recursion depth to zero.

2. **File Tree Directory Skipping**:
   In `src-tauri/src/core/app_state.rs` (`db_library_is_intact`):
   ```rust
   while let Some(entry) = walk.next() {
       let Ok(entry) = entry else { return false; };
       if entry.file_type().is_dir() && skill_metadata::is_valid_skill_dir(entry.path()) {
           if !recorded.contains(&canon(entry.path())) {
               return false;
           }
           // CRITICAL INVARIANT: A skill's own subfolders are its content, not more skills.
           walk.skip_current_dir();
       }
   }
   ```
   *Hazard Avoided*: Without `walk.skip_current_dir()`, a skill containing nested directories structured like sub-skills would cause the validator to scan unbounded child directories, leading to $O(N \cdot D)$ iterations and possible circular symlink traps.

---

### 4.3 UI & UX Micro-Mechanics
1. **Event Stacking & Window Blur Isolation**:
   In `src/components/CommandPalette.tsx`:
   ```typescript
   useEffect(() => {
     const onKey = (e: KeyboardEvent) => {
       const typing = ["INPUT", "TEXTAREA"].includes((e.target as HTMLElement)?.tagName);
       if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === "k") {
         if (typing && !open) return; // Prevent hijacking input if typing in an editor
         e.preventDefault();
         if (open) close();
         else onOpenChange(true);
       }
     };
     document.addEventListener("keydown", onKey);
     return () => document.removeEventListener("keydown", onKey);
   }, [open, close, onOpenChange]);
   ```
   *Micro-Mechanic*: Checking `(e.metaKey || e.ctrlKey)` handles macOS (`metaKey`) and Windows/Linux (`ctrlKey`) cross-platform consistency. `e.key.toLowerCase() === "k"` guards against Caps-Lock being toggled on. Checking `typing && !open

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
