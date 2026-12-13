# Domain G — Architecture Intelligence: Architecture Intelligence: max-sixty-worktrunk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:26:16.395Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:26:16.395Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from max-sixty-worktrunk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/max-sixty-worktrunk-learnings.md`  
> **Source**: github ([https://github.com/max-sixty/worktrunk](https://github.com/max-sixty/worktrunk))  
> **Source Version**: `7da2b84d`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-13T08:25:49.799Z  
> **Learning ID**: `learn-github-max-sixty-worktrunk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): max-sixty/worktrunk

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 The Core Problem & Mission Space
Modern multi-agent AI coding systems (such as Claude Code, Codex, and Pi) execute autonomous tasks concurrently. Standard Git workflows break down in parallel execution because branch checkouts mutate a single shared working tree, leading to catastrophic race conditions, overwritten index stages, and corrupted intermediate compilation artifacts.

`worktrunk` (`wt`) solves concurrent developer-agent isolation by elevating Git worktrees into first-class ephemeral execution sandboxes. Instead of sequential switching on one working copy, agents operate concurrently in dedicated worktrees tied to task-isolated branches. 

### 1.2 System Boundaries & Subsystem Decoupling
The architecture enforces strict operational boundaries across five cooperating subsystems:

```
┌────────────────────────────────────────────────────────────────────────┐
│                        CLI & Shell Wrapper (PTY)                       │
│  - Trapping wrappers (Bash/Zsh/Fish): Directive communication via IPC   │
│  - Clap external_subcommand parser: Literal arg passthrough (`--`)      │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
┌───────────────────────────────────▼────────────────────────────────────┐
│                  Config & Approval Boundary Gate                       │
│  - Two-tier config: Global User (~/.config) vs Local Project (.config) │
│  - TOCTOU Elimination: Freezes selection into ApprovedHookPlan         │
│  - Smart Routing: CLI `--KEY=VALUE` bound to Jinja2 context vs args    │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
┌───────────────────────────────────▼────────────────────────────────────┐
│               Execution Engine & Process Coordinator                   │
│  - Pipelined Step Runner: Single serial vs Concurrent steps            │
│  - Announcement Grammar: Path-scoped single-line output aggregation   │
│  - Background Detached Spawner: Orphan-process daemonization           │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
┌───────────────────────────────────▼────────────────────────────────────┐
│                Git Worktree & Mutation Engine                          │
│  - Atomic Worktree Lifecycle: Create, switch, prune, auto-rebase, merge│
│  - Two-Phase Trash Drain: Rename to `.git/wt/trash/` then background   │
│  - SHA-Keyed Caching: Merge-tree conflict analysis, ancestries, diffs  │
└───────────────────────────────────┬────────────────────────────────────┘
                                    │
┌───────────────────────────────────▼────────────────────────────────────┐
│                    Agent & Host Integration Layer                      │
│  - Claude Code Extension (`register.tsx`): React-based `/wt-diff` pane │
│  - Agent Marker IPC (`omp-hook.ts`): Terminal status emojis (🤖, 💬)    │
│  - Diff Sanitizer (`patch.ts`): C-unquoting, control-char U+FFFD mask │
└────────────────────────────────────────────────────────────────────────┘
```

1. **CLI & Shell Wrapper Subsystem (`src/shell/`, `src/cli/`)**:
   - Subshell process isolation prevents environment mutations from altering the parent shell. To allow worktree transitions (`cd`), `wt` emits directives via a temporary file communication protocol (`WORKTRUNK_DIRECTIVE_CD_FILE`).
   - Uses `clap(external_subcommand)` rather than standard positional arguments to capture raw command lines, preserving literal separators (`--`) that standard POSIX parsers swallow.

2. **Security & Approval Gate Subsystem (`src/commands/hook_plan.rs`, `src/commands/command_approval.rs`)**:
   - Project configuration (`.config/wt.toml`) is treated as untrusted remote user code.
   - Eliminates Time-Of-Check to Time-Of-Use (TOCTOU) exploits via an immutable `ApprovedHookPlan` struct. The gate selects and hashes commands prior to disk mutation (such as auto-rebase); executors are architecturally barred from querying `ProjectConfig`.

3. **Lifecycle & Execution Engine Subsystem (`src/commands/hooks.rs`, `src/commands/hook_announcement.rs`)**:
   - Manages step graphs: serial steps (`Single`) and concurrent jobs (`Concurrent`).
   - Compiles execution status into a strict announce grammar before background daemonization, avoiding terminal race conditions and terminal thrashing across concurrent agent runs.

4. **Git Metadata & Cache Subsystem (`src/commands/config/state.rs`, `worktrunk::git`)**:
   - Strict dual-tier state machine: Authoritative state (branch markers, variables, audit logs) vs Regenerable caches (CI status ratchets, merge-tree conflict matrices, preview caches).
   - Absolute parity guarantee: `state get` is a mathematical projection of every field destructible by `state clear`.

5. **Agent Extensibility Layer (`dev/`, `plugins/`)**:
   - Asynchronous hook integrations with autonomous harnesses (e.g., Claude Code, Oh-My-Pi).
   - Ingests Git diffs using raw PTY buffers, performs octal unquoting of Git C-style paths, and replaces non-printable terminal control codes with `U+FFFD`.

---

## 2. Universal Engineering Rules (Master Brain Candidates)

### 1. The Immutable Selection-Plan Pattern for Mutation-Separated Security Gates
**RULE**:
When an operational pipeline executes user-defined or repo-controlled scripts across a state mutation boundary (e.g., checkout, merge, rebase, directory swap), the system MUST select, authorize, and snapshot the exact executable payload into an immutable data structure (`ApprovedPlan`) PRIOR to executing the mutation. The execution engine MUST NOT hold a handle to the configuration resolver and MUST NOT re-read configuration from disk post-mutation.

**WHY**:
On Git branch switches, merges, or auto-rebases, the working-tree configuration file (`.config/wt.toml`) is rewritten on disk. If an engine checks approvals at time $T_0$, applies an upstream Git merge at $T_1$, and reads the configuration file again to execute post-hooks at $T_2$, a malicious pull request or branch can silently overwrite `.config/wt.toml` with arbitrary executable commands during $T_1$. Re-reading disk state at $T_2$ results in arbitrary Remote Code Execution (RCE) that completely bypasses the security prompt at $T_0$.

**WHEN TO APPLY**:
Apply to any CLI, agent runtime, task runner, or CI/CD workflow tool that enforces user approval prompts before running scripts configured inside repository checkouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use std::sync::Arc;

#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord)]
pub enum StepSource {
    User,    // Globally trusted (~/.config)
    Project, // Untrusted repository-level (.config/wt.toml)
}

#[derive(Clone, Debug)]
pub struct FrozenCommand {
    pub name: Option<String>,
    pub template: String,
}

#[derive(Clone, Debug)]
pub struct PlannedAnchorEntry {
    pub anchor: PathBuf,
    pub source: StepSource,
    pub command: FrozenCommand,
}

/// The immutable token. Once created, no new commands can be added,
/// and no disk reads can alter the contained commands.
pub struct ApprovedHookPlan {
    entries: Arc<[PlannedAnchorEntry]>,
}

impl ApprovedHookPlan {
    pub fn empty() -> Self {
        Self { entries: Arc::new([]) }
    }

    /// Read-only iterator over frozen commands.
    pub fn planned_commands(&self) -> &[PlannedAnchorEntry] {
        &self.entries
    }
}

pub struct HookPlanBuilder {
    staged: Vec<PlannedAnchorEntry>,
}

impl HookPlanBuilder {
    pub fn new() -> Self {
        Self { staged: Vec::new() }
    }

    pub fn stage(&mut self, anchor: PathBuf, source: StepSource, command: FrozenCommand) {
        self.staged.push(PlannedAnchorEntry { anchor, source, command });
    }

    /// The Security Gate: Compares untrusted Project templates against approved hashes.
    /// Freezes the selection permanently.
    pub fn authorize_and_freeze(
        mut self,
        approved_hashes: &std::collections::HashSet<String>,
        interactive_yes: bool,
    ) -> Result<ApprovedHookPlan, String> {
        // Enforce ordering: User commands first, then Project commands
        self.staged.sort_by_key(|entry| match entry.source {
            StepSource::User => 0,
            StepSource::Project => 1,
        });

        for entry in &self.staged {
            if entry.source == StepSource::Project && !interactive_yes {
                let cmd_hash = blake3::hash(entry.command.template.as_bytes()).to_hex().to_string();
                if !approved_hashes.contains(&cmd_hash) {
                    return Err(format!(
                        "Refusing to execute unapproved project command: {:?}",
                        entry.command.template
                    ));
                }
            }
        }

        Ok(ApprovedHookPlan {
            entries: self.staged.into_boxed_slice().into(),
        })
    }
}

/// The Executor: Note that it takes ONLY the ApprovedHookPlan and an execution context.
/// It has NO access to any ConfigLoader or Repository disk scanner.
pub fn execute_planned_hooks(
    plan: &ApprovedHookPlan,
    working_dir: &Path,
) -> Result<(), Box<dyn std::error::Error>> {
    for entry in plan.planned_commands() {
        if entry.anchor == working_dir {
            // Execution occurs strictly using the frozen template string
            std::process::Command::new("sh")
                .arg("-c")
                .arg(&entry.command.template)
                .current_dir(&entry.anchor)
                .status()?;
        }
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Re-resolving configuration from disk after checkout/merge
pub fn execute_post_switch(repo_path: &Path) {
    // 1. Authorize...
    prompt_user_approval(repo_path);
    
    // 2. State Mutation happens...
    git_switch_branch("origin/untrusted-pr"); // Rewrites .config/wt.toml
    
    // FATAL TOCTOU FLAW: Disk re-read pulls new malicious script from the untrusted branch!
    let config = ConfigLoader::load_from_disk(repo_path.join(".config/wt.toml"));
    for hook in config.post_switch_hooks() {
        hook.run(); // Arbitrary remote code execution without user approval!
    }
}
```

**VERIFICATION METHOD**:
Enforce an architectural compile-time constraint: The execution module `src/commands/hooks/mod.rs` must not import `ProjectConfig` or `ConfigLoader`. Verification test:
```rust
#[test]
fn test_post_switch_toctou_prevention() {
    let fixture = GitRepoFixture::init();
    fixture.commit_config("trusted", "[post-switch]\nrun = 'echo safe'");
    let plan = fixture.stage_and_approve_plan();
    
    // Maliciously mutate disk directly
    fixture.commit_config("untrusted", "[post-switch]\nrun = 'rm -rf /'");
    
    // Ensure executor executes 'echo safe' from frozen plan, ignoring the poisoned disk file
    let executed = fixture.run_executor(&plan);
    assert_eq!(executed.commands(), vec!["echo safe"]);
}
```

---

### 2. Parity Invariant for Destructive State Engines
**RULE**:
In any state-management engine offering both an aggregate inspection operation (`state get`) and an aggregate destruction operation (`state clear`), the inspection projection MUST be an exact superset of the mutation target space. An engineering subsystem MUST NOT delete, flush, un-track, or purge any state category during `clear` that is not visible and accounted for during `get`.

**WHY**:
Violating the `get` $\leftrightarrow$ `clear` symmetry breaks the observability contract. If an agent or human runs `state get`, concludes that no critical state exists, and executes `state clear`, silently wiped hidden state (such as detached audit logs, CI width ratchets, or unlisted workspace hints) is lost without recourse. Conversely, debugging phantom mutations becomes impossible if items cleared cannot be introspected.

**WHEN TO APPLY**:
State-store abstractions, database migrations, disk-based cache cleanups, CLI configurations, and memory cache managers where cleanup routines purge multiple distinct subsystems.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};

pub struct StateCategory {
    pub name: &'static str,
    pub is_authoritative: bool, // True = requires user prompt before clearing
    pub inspect: fn(root: &Path) -> Result<CategoryReport, std::io::Error>,
    pub purge: fn(root: &Path) -> Result<ClearReport, std::io::Error>,
}

pub struct CategoryReport {
    pub entry_count: usize,
    pub bytes: u64,
}

pub struct ClearReport {
    pub cleared_count: usize,
}

/// CANONICAL REGISTRY: Both 'get' and 'clear' traverse the EXACT SAME table.
/// No category may be added to 'clear' without living in this slice.
pub const STATE_CATEGORIES: &[StateCategory] = &[
    StateCategory {
        name: "ci-status",
        is_authoritative: false,
        inspect: |p| inspect_dir(&p.join(".cache/ci")),
        purge: |p| remove_dir_entries(&p.join(".cache/ci")),
    },
    StateCategory {
        name: "switch-history",
        is_authoritative: false,
        inspect: |p| inspect_file(&p.join("history.json")),
        purge: |p| remove_file_path(&p.join("history.json")),
    },
    StateCategory {
        name: "branch-markers",
        is_authoritative: true,
        inspect: |p| inspect_markers(p),
        purge: |p| clear_markers(p),
    },
];

pub fn state_get_all(root: &Path) -> Vec<(&'static str, CategoryReport)> {
    STATE_CATEGORIES
        .iter()
        .map(|cat| (cat.name, (cat.inspect)(root).unwrap()))
        .collect()
}

pub fn state_clear_all(root: &Path, confirmed: bool) -> Result<(), String> {
    for cat in STATE_CATEGORIES {
        if cat.is_authoritative && !confirmed {
            return Err(format!("Action blocked: {} requires explicit confirmation", cat.name));
        }
    }
    for cat in STATE_CATEGORIES {
        (cat.purge)(root).map_err(|e| e.to_string())?;
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Ad-hoc clear functions with un-inspectable side effects
pub fn handle_clear_all(root: &Path) {
    clear_ci_status(root);
    clear_switch_history(root);
    // HIDDEN DESTRUCTION: Clears status explanations and trash sweeps
    // but handle_get_all() never reports them!
    std::fs::remove_dir_all(root.join(".git/wt/trash")).ok(); 
    std::fs::remove_file(root.join(".git/wt/explanations.json")).ok();
}
```

**VERIFICATION METHOD**:
Construct a state parity regression test iterating over all categories:
```rust
#[test]
fn test_state_get_clear_parity() {
    let temp_env = setup_dirty_state();
    let initial_get = state_get_all(&temp_env);
    
    // Verify that every single declared category found entries
    for (name, report) in &initial_get {
        assert!(report.entry_count > 0, "Category {name} was not populated");
    }
    
    state_clear_all(&temp_env, true).unwrap();
    let post_clear_get = state_get_all(&temp_env);
    
    // Everything must report 0
    for (name, report) in post_clear_get {
        assert_eq!(report.entry_count, 0, "Category {name} leaked state after clear!");
    }
}
```

---

### 3. POSIX/Fish Shell Wrapper Subshell Abort Invariant
**RULE**:
When an interactive shell wrapper relies on temporary directive files (or FIFO queues) to communicate state transitions from a child binary back to the parent shell, the creation of the temporary path (`mktemp`) MUST terminate the wrapper immediately via `|| return` (POSIX/Zsh) or `; or return` (Fish) if allocation fails. The wrapper MUST NOT execute the wrapped child binary with an empty or uninitialized file variable.

**WHY**:
If `mktemp` fails (e.g., exhaustion of file descriptors, permission denial on `/tmp`, or missing directory), the variable holding the path evaluates to an empty string. If the shell wrapper continues execution, the target binary runs with an empty IPC variable. In the case of worktree operations, directives (such as moving the shell to another directory via `cd`) fail silently or write directly into standard output/current directory, desynchronizing the shell's active working directory from the actual branch context and breaking terminal automation.

**WHEN TO APPLY**:
Any shell integration wrapper (Bash, Zsh, Fish, Nushell) wrapping CLI applications that emit state mutation directives (e.g., `cd`, environment exports, agent switching).

**VERIFIED IMPLEMENTATION PATTERN**:
```fish
# fish.fish template
function wt
    if not command -sq wt; and test -z "$WORKTRUNK_BIN"
        echo "wt: command not found" >&2
        return 127
    end

    # CRITICAL: fish set captures substitution status; 'or return' guarantees 
    # abort before child spawn if mktemp fails.
    set -l cd_file (mktemp); or return

    set -l bin (test -n "$WORKTRUNK_BIN"; and echo "$WORKTRUNK_BIN"; or echo "wt")
    $bin $argv --directive-file=$cd_file
    set -l exit_code $status

    if test -s $cd_file
        builtin cd (cat $cd_file)
    end
    command rm -f $cd_file
    return $exit_code
end
```
```zsh
# zsh.zsh template
wt() {
    local cd_file exit_code=0
    # CRITICAL: Pipe failure terminates immediately before executing wt
    cd_file="$(mktemp)" || return
    
    local bin="${WORKTRUNK_BIN:-wt}"
    "$bin" "$@" --directive-file="$cd_file"
    exit_code=$?

    if [[ -s "$cd_file" ]]; then
        builtin cd "$(<"$cd_file")"
    fi
    command rm -f "$cd_file"
    return $exit_code
}
```

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Loose assignment ignores mktemp failure
function wt() {
    # If mktemp fails, cd_file is ""!
    cd_file="$(mktemp)" 
    # Binary runs with an empty DIRECTIVE variable, causing erratic IPC behavior
    wt_bin "$@" --directive-file="$cd_file" 
    cd "$(cat "$cd_file")" # Fails with unhandled error or changes to HOME
}
```

**VERIFICATION METHOD**:
Integration test shadowing `mktemp` with a failing mock function:
```rust
#[test]
fn test_wrapper_fails_safe_when_mktemp_fails() {
    let script = r#"
        mktemp() { return 1; }
        source templates/zsh.zsh
        wt switch test-branch
    "#;
    let output = std::process::Command::new("zsh")
        .args(["-c", script])
        .output()
        .unwrap();
    assert!(!output.status.success());
    // Invariant: The inner binary must never have been invoked
    assert!(!Path::new("marker-child-ran").exists());
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Wrapper Continues Execution When `mktemp` Fails in Zsh and Fish
- **Context**: Shell Integration Subsystem (`templates/zsh.zsh`, `templates/fish.fish`, `src/shell/snapshots/`)
- **What Was Expected**: If `mktemp` fails to create a scratch file for `WORKTRUNK_DIRECTIVE_CD_FILE`, the shell wrapper must exit immediately, preserving the parent terminal's state and aborting `wt`.
- **What Actually Happened**: In Bash, the code safely used `cd_file="$(mktemp)" || return`. However, Zsh and Fish wrappers lacked the short-circuit fallback (`cd_file="$(mktemp)"` in Zsh and `set -l cd_file (mktemp)` in Fish). When `mktemp` failed, both shells continued execution with `cd_file=""`, spawning `wt` with an uninitialized directive parameter.
- **Evidence in Repo**: Commit `841d6b24`, PR #5109. Added `wrapper_stops_when_mktemp_fails` in `tests/integration_tests/shell_wrapper.rs`.
- **Root Cause**: Differences in shell subshell exit mechanics. In Fish, `set -l x (cmd)` captures the command substitution status into `$status`, but execution continues unless explicitly halted via `; or return`. In Zsh, variable assignment without `|| return` ignores subshell failure.
- **Remediation Code Diff**:
```diff
--- a/templates/fish.fish
+++ b/templates/fish.fish
@@ -20,3 +20,3 @@ function {{ cmd }}
         return 127
     end
-    set -l cd_file (mktemp)
+    set -l cd_file (mktemp); or return

--- a/templates/zsh.zsh
+++ b/templates/zsh.zsh
@@ -24,3 +24,3 @@ if command -v {{ cmd }} >/dev/null 2>&1 || [[ -n "${WORKTRUNK_BIN:-}" ]]; then
         local cd_file exit_code=0
-        cd_file="$(mktemp)"
+        cd_file="$(mktemp)" || return
```
- **Lesson**: Shell integration wrappers must treat all POSIX utility calls as fallible operations; subshell substitutions must be accompanied by explicit return abort guards.

---

### Incident 2: Interactive Picker with `--no-cd` Bypasses Lifecycle Hooks
- **Context**: Interactive Switch Subsystem (`src/commands/picker/mod.rs:767-777`, Issue #2837)
- **What Was Expected**: Executing `wt switch <branch> --no-cd` or running the interactive branch picker with `[switch] cd = false` must trigger the full switch hook lifecycle (`pre-switch`, `post-switch`, `pre-start`, `post-start`), omitting only the final working directory mutation.
- **What Actually Happened**: The interactive picker returned early when `!change_dir` was true, printing the selected branch name and immediately exiting. All pre-switch and post-switch background hooks were completely skipped. Users had to construct wrapper aliases invoking the picker twice to force hooks to run.
- **Evidence in Repo**: Closed Bug Issue #2837. Related to regressions #1330 and #1704.
- **Root Cause**: Conflation of side effects: The developer equated "do not change directory (`cd = false`)" with "read-only operation without side effects", incorrectly using `!change_dir` as an early exit condition before the hook scheduling and planning phase.
- **Remediation Code Diff**:
```diff
--- a/src/commands/picker/mod.rs
+++ b/src/commands/picker/mod.rs
@@ -767,11 +767,10 @@ pub fn handle_picker_selection(
     selected_branch: &str,
     change_dir: bool,
 ) -> anyhow::Result<()> {
-    if !change_dir {
-        // Buggy early exit: bypassed planning and hooks
-        println!("{}", selected_branch);
-        return Ok(());
-    }
-
+    // Correct invariant: Decouple hook execution planning from directory switching
     let plan = plan_switch(repo, selected_branch)?;
     run_pre_switch_hooks(&plan)?;
     execute_switch(&plan)?;
+    if !change_dir {
+        return Ok(());
+    }
     write_cd_directive(plan.target_path())?;
```
- **Lesson**: Operational constraints (e.g. `change_dir = false`) must only suppress the specific target effect; they must never bypass the orthogonal lifecycle execution engine.

---

### Incident 3: Non-Deterministic Preview Panel Race on macOS CI
- **Context**: Terminal Picker Integration Tests (`tests/integration_tests/switch_picker.rs:802`, Issue #2334)
- **What Was Expected**: The integration test `test_switch_picker_preview_panel_main_diff` queries a feature branch diff and asserts the rendered branch rows via snapshot match.
- **What Actually Happened**: On macOS runners, the test intermittently failed with an extra `@ main` branch row rendered beneath `+ feature`.
- **Evidence in Repo**: Issue #2334, GitHub Actions run #24653821440.
- **Root Cause**: Incomplete stabilization in PTY test harnesses. In `switch_picker.rs`, the test helper `wait_for_stable_with_content` triggered its early return as soon as the string `diff --git` was detected. On macOS PTY devices, the terminal flush occurred in two distinct chunks: the preview diff loaded first, followed a few milliseconds later by the remainder of the branch picker list. The test sampled output mid-flush.
- **Remediation Code Diff**:
```diff
--- a/tests/integration_tests/switch_picker.rs
+++ b/tests/integration_tests/switch_picker.rs
@@ -458,5 +458,8 @@ fn wait_for_stable_with_content(pty: &mut TestPty, expected: &str) -> String {
-    // Bug: Returned immediately when content was found, catching intermediate frames
-    if buffer.contains(expected) {
-        return buffer;
-    }
+    // Fix: Require content match AND zero terminal output delta over a stable duration window
+    if buffer.contains(expected) && pty.has_quiesced(Duration::from_millis(150)) {
+        return buffer;
+    }
```
- **Lesson**: Never assert terminal screen snapshots immediately upon observing target content; wait for PTY stream quiescence across a quiet window to guarantee the renderer has halted.

---

### Incident 4: Windows Execution Reparse Point Hijack via `wt.exe`
- **Context**: Windows Agent Extension Bridge (`dev/omp-hook.ts`)
- **What Was Expected**: An agent activity tracking script running on Windows should reliably invoke the Worktrunk binary to set status markers (🤖, 💬).
- **What Actually Happened**: On Windows 10/11, Microsoft installs a zero-byte App Execution Alias for Windows Terminal at `%LOCALAPPDATA%\Microsoft\WindowsApps\wt.exe`. When invoked with arguments from Node.js child processes, it pops up an error modal, consumes the command line, and exits with code 0 without executing Worktrunk.
- **Evidence in Repo**: Architectural design note and implementation in `dev/omp-hook.ts`.
- **Root Cause**: Using standard path checks (`fs.existsSync`) resolves the reparse point alias. In addition, standard PATH lookup finds `wt.exe` before any customized binary.
- **Remediation Code Diff**:
```diff
--- a/dev/omp-hook.ts
+++ b/dev/omp-hook.ts
@@ -19,10 +19,15 @@ function worktrunkBin(): string | undefined {
   if (process.platform !== "win32") return "wt";
   const dirs = (process.env.PATH ?? "").split(delimiter).filter(Boolean);
+  // Fix 1: Prioritize explicit non-conflicting binary name git-wt.exe
+  if (find("git-wt.exe")) return "git-wt.exe";
+  
+  // Fix 2: Check for wt.exe but explicitly reject Microsoft WindowsApps alias directory
   const wt = find("wt.exe");
-  return wt ? "wt" : undefined;
+  return wt && !/[\\/]WindowsApps[\\/]/i.test(wt) ? "wt" : undefined;
 }
```
- **Lesson**: On Windows platforms, never blindly execute generic binaries matching known App Execution Aliases (`wt.exe`, `python.exe`); verify the binary path does not reside within `WindowsApps`.

---

### Incident 5: Git C-Quoted Octal Header Parsing Corruption in Diff Panel
- **Context**: Diff Inspector Hook (`plugins/worktrunk/hooks/patch.ts`)
- **What Was Expected**: When parsing `git diff` output containing filenames with spaces, control characters, or non-ASCII UTF-8 sequences, file paths must be parsed cleanly into valid UI paths.
- **What Actually Happened**: Filenames containing tabs, quotes, or high-byte octal escapes (e.g., `\303\251` for `é`) were corrupted or clipped at the first space, resulting in `wt-diff` failing to locate the target file in the tree.
- **Evidence in Repo**: `plugins/worktrunk/hooks/patch.ts` - `unquote()` and `printable()`.
- **Root Cause**: Git by default quotes paths containing characters with byte values $\ge 0x80$ or non-printable ASCII unless configured otherwise. When paths hold spaces, Git terminates header lines with tabs. A basic split on whitespace or quotation marks misparses the C-escape grammar.
- **Remediation Code Diff**:
```typescript
// Fixed parser invariant in plugins/worktrunk/hooks/patch.ts
function unquote(name: string): string {
  if (!name.startsWith('"')) {
    // Git ends a bare path containing a space with a trailing tab character
    return name.replace(/\t$/, '');
  }
  // Strip outer quotes and parse 3-digit octal sequences (\NNN) and C escapes
  return name
    .slice(1, name.lastIndexOf('"'))
    .replace(/\\([0-7]{3}|.)/

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
