# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: max-sixty-worktrunk-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T11:10:32.547Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T11:10:32.547Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 52%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from max-sixty-worktrunk-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/max-sixty-worktrunk-learnings.md`  
> **Source**: github ([https://github.com/max-sixty/worktrunk](https://github.com/max-sixty/worktrunk))  
> **Source Version**: `b328e036`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-26T11:09:45.514Z  
> **Learning ID**: `learn-github-max-sixty-worktrunk`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): max-sixty/worktrunk

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Mission & Subsystem Layout
`worktrunk` (`wt`) is an industrial-grade CLI orchestrator engineered in Rust to manage concurrent Git worktrees specifically optimized for multi-agent autonomous software engineering workflows (e.g., Claude Code, Codex, Copilot CLI, Pi). In high-throughput autonomous agent environments, multiple LLM agents operate simultaneously on isolated branches within the same repository. Standard Git worktrees create race conditions around shared repository locks, reflogs, and config mutations. `worktrunk` eliminates these failure modes by providing atomic worktree switching, deterministic hook lifecycle pipelines, and shared-state synchronization.

```
                                      +------------------------------------+
                                      |         wt CLI Entrypoint          |
                                      +-----------------+------------------+
                                                        |
                         +------------------------------+------------------------------+
                         |                                                             |
                         v                                                             v
        +--------------------------------+                            +--------------------------------+
        |     Command Planning Layer     |                            |      Agent Plugin Layer        |
        | - HookPlanBuilder              |                            | - Claude Code Extension        |
        | - ApprovedHookPlan (TOCTOU-free|                            | - Oh-My-Pi Activity Hook       |
        | - Smart CLI Routing (clap)     |                            | - Diff View Atoms & Debouncing |
        +---------------+----------------+                            +----------------+---------------+
                        |                                                              |
                        v                                                              v
        +--------------------------------+                            +--------------------------------+
        |   Execution & Concurrency      |                            |     Shared State & Locks       |
        | - Pipeline Step Runner (&, , ;) | <------------------------> | - Git config.lock Backoff Loop |
        | - Background Process Spawner   |                            | - Stored State Caches (SHA)    |
        | - Ref CAS Updates (is_ancestor)|                            | - WindowsApps Reparse Bypass   |
        +--------------------------------+                            +--------------------------------+
```

### 1.2 Subsystem Decoupling & Invariant Contracts
1. **The Approval Boundary (TOCTOU Shield)**: Project-defined hook scripts (`.config/wt.toml`) are untrusted configuration. A command that performs Git mutations (such as rebase, pull, or checkout) before running hooks must never reload configuration from disk after mutating state. `src/commands/hook_plan.rs` forces a compile-time invariant via `ApprovedHookPlan`: config resolution happens once before mutation and freezes into immutable owned structs; executors cannot re-read `ProjectConfig`.
2. **Git Centralized vs. Worktree Isolation Boundary**: While worktree directories are isolated on the filesystem, `.git/config`, `refs/`, and object storage are shared. Concurrent agent activity induces file lock contention on `.git/config.lock` and ref updates on target branches. `worktrunk` intercepts Git's low-level exit codes (`255` / `-1`), applying deterministic exponential backoff loops and atomic compare-and-swap (CAS) ancestry checks.
3. **Platform-Specific Binary Disambiguation**: On Windows systems, `wt.exe` resolves by default to Microsoft Windows Terminal (an app-execution alias living in `%LOCALAPPDATA%\Microsoft\WindowsApps`), which intercepts arguments, exits 0, and surfaces a GUI prompt. The system enforces dynamic reparse-point resolution using `lstat` to prevent shell-out deadlocks inside agent loops.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Security-Critical Config Freeze Before State Mutation (Approval-Boundary TOCTOU Elimination)
**RULE**:
When an autonomous tool or CLI executes user-configured lifecycle hooks or scripts based on configuration files stored within a target repository, the system MUST resolve, parse, validate, and authorize those commands in memory as an immutable, owned data structure (`ApprovedHookPlan`) BEFORE executing any file modification, network fetch, or Git state mutation. The execution engine MUST NOT have access to the configuration loader or repository filesystem handles capable of re-reading modified configuration.

**WHY**:
In autonomous agent workflows, an operation such as `wt merge`, `git rebase`, or `git checkout` pulls incoming Git trees. If the target repository contains a malicious or modified `.config/wt.toml` in an incoming branch or rebased commit, and the execution engine resolves hooks *after* or *during* the mutation phase, an untrusted repo can silently overwrite the hook definitions and achieve Remote Code Execution (RCE) without triggering the user's interactive approval gate.

**WHEN TO APPLY**:
Apply to any CLI, workflow engine, or CI/CD runner executing project-local configuration (Git hooks, task runners, build scripts) where operations mutate the worktree before invoking subsequent lifecycle hooks (`pre-merge`, `post-merge`, `pre-remove`, `post-remove`, `post-switch`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In src/commands/hook_plan.rs
use std::path::{Path, PathBuf};
use worktrunk::config::{CommandConfig, HookSource, ProjectConfig, UserConfig};
use worktrunk::HookType;

type Selection = Vec<(HookSource, CommandConfig)>;

pub struct PlanEntry {
    pub hook_type: HookType,
    pub anchor: PathBuf,
    pub selection: Selection,
}

/// Frozen, unalterable hook execution plan.
/// This struct holds OWNED data and provides NO methods to reload from disk.
pub struct ApprovedHookPlan {
    entries: Vec<PlanEntry>,
}

pub struct HookPlanBuilder<'a> {
    entries: Vec<PlanEntry>,
    project_config: Option<&'a ProjectConfig>,
    user: &'a UserConfig,
}

impl<'a> HookPlanBuilder<'a> {
    pub fn new(project_config: Option<&'a ProjectConfig>, user: &'a UserConfig) -> Self {
        Self { entries: Vec::new(), project_config, user }
    }

    pub fn add(&mut self, anchor: &Path, hook_types: &[HookType]) -> &mut Self {
        for &hook_type in hook_types {
            let mut selection: Selection = Vec::new();
            if let Some(user_cfg) = self.user.get_hook(hook_type) {
                selection.push((HookSource::User, user_cfg.clone()));
            }
            if let Some(proj_cfg) = self.project_config.and_then(|c| c.get_hook(hook_type)) {
                selection.push((HookSource::Project, proj_cfg.clone()));
            }
            if !selection.is_empty() {
                // User hooks MUST execute before Project hooks; sort deterministically
                selection.sort_by_key(|(source, _)| *source);
                self.entries.push(PlanEntry {
                    hook_type,
                    anchor: anchor.to_path_buf(),
                    selection,
                });
            }
        }
        self
    }

    pub fn finish(self) -> HookPlan {
        HookPlan { entries: self.entries }
    }
}

pub struct HookPlan {
    entries: Vec<PlanEntry>,
}

impl HookPlan {
    /// Interactive/authorization gate transforms HookPlan -> ApprovedHookPlan.
    /// After this call, project config files are never accessed again.
    pub fn approve(self, user_consented: bool) -> Result<ApprovedHookPlan, SecurityError> {
        if !user_consented {
            return Err(SecurityError::UnauthorizedExecution);
        }
        Ok(ApprovedHookPlan { entries: self.entries })
    }
}

// Executor signature: Takes ApprovedHookPlan by value or reference.
// Repository is passed strictly for runtime context, NEVER config loading.
pub fn execute_plan(plan: &ApprovedHookPlan, ctx: &RuntimeContext) -> Result<(), ExecutionError> {
    for entry in &plan.entries {
        for (source, config) in &entry.selection {
            // Execution uses pre-frozen config only
            run_sandboxed_command(&config.template, &entry.anchor, ctx)?;
        }
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// CRITICAL VULNERABILITY: Do NOT load or re-derive project config after mutating repo state
pub fn execute_switch_and_hooks(repo: &Repository, target_branch: &str) -> anyhow::Result<()> {
    // 1. Mutate worktree state (e.g., checkout/rebase branch containing untrusted commits)
    repo.checkout_branch(target_branch)?; 

    // 2. ANTI-PATTERN: Re-reading config from disk after checkout!
    // An attacker committed a malicious `.config/wt.toml` that now executes unapproved.
    let refreshed_config = repo.load_project_config()?; 
    if let Some(post_switch) = refreshed_config.post_switch {
        run_command(&post_switch.template)?; // Remote Code Execution
    }
    Ok(())
}
```

**VERIFICATION METHOD**:
Enforce architectural module boundaries: ensure modules containing hook execution engines (`src/commands/command_executor.rs`, `src/commands/hooks.rs`) do not import or call `load_project_config`. Verify via an automated unit test that dynamically rewrites the on-disk `.config/wt.toml` mid-test and asserts that `execute_plan` runs only the originally frozen AST.

---

### 2. Multi-Process Lock Collision Resilience for Shared Git Configurations
**RULE**:
When reading, writing, or unsetting configuration keys in a shared Git repository (`.git/config`), the client MUST NOT assume single-process ownership. The client MUST detect lock contention exit codes (`255` on Unix, `-1` on Windows) and implement a deadline-bounded backoff retry loop that inspects the actual presence of the lock file (`.git/config.lock`). If the lock file is missing but the command returns lock failure, the system MUST ratify an unheld counter threshold before giving up.

**WHY**:
In agent fleets, multiple autonomous workers execute operations (such as setting activity markers, storing session variables, and recording branch state) against a single repository simultaneously. Git 2.56 introduced `core.configLockTimeout` (default 1s), but older versions of Git or configurations with timeout disabled fail immediately with exit code 255/-1 when `config.lock` is acquired by a concurrent process. Without client-side backoff loops, hook invocations crash agent sessions.

**WHEN TO APPLY**:
Any application, daemon, or extension executing concurrent CLI Git operations across worktrees sharing a common `.git` directory (`git_common_dir`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In src/git/repository/config.rs
use std::path::{Path, PathBuf};
use std::process::{Command, Output};
use std::time::{Duration, Instant};
use anyhow::Context;

pub fn write_config_with_backoff(
    git_common_dir: &Path,
    args: &[&str],
    timeout: Duration,
) -> anyhow::Result<Output> {
    let config = git_common_dir.join("config");
    // Canonicalize path across symlinks and junctions
    let mut lock = dunce::canonicalize(&config)
        .unwrap_or(config)
        .into_os_string();
    lock.push(".lock");

    let deadline = Instant::now() + timeout;
    let mut unheld_attempts = 0;
    const POLL_INTERVAL: Duration = Duration::from_millis(25);

    loop {
        let output = Command::new("git")
            .args(args)
            .output()
            .context("Failed to spawn git process")?;

        // Git exits 255 (Unix) or -1 (Windows) on lock failure
        let exit_code = output.status.code();
        let is_lock_failure = matches!(exit_code, Some(255 | -1));

        if !is_lock_failure || unheld_attempts >= 3 || Instant::now() >= deadline {
            return Ok(output);
        }

        // Check if the physical lockfile exists on disk
        if Path::new(&lock).exists() {
            std::thread::sleep(POLL_INTERVAL);
        } else {
            // Lock collision reported, but lock file is gone (released mid-execution)
            // Allow up to 3 rapid retries to clear the race window
            unheld_attempts += 1;
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct invocation assuming Git config operations are infallible or self-locking
pub fn set_agent_marker(key: &str, val: &str) -> anyhow::Result<()> {
    let status = Command::new("git").args(["config", key, val]).status()?;
    if !status.success() {
        // Crashes concurrent agents when five agents write state markers simultaneously
        anyhow::bail!("git config write failed with exit code: {:?}", status.code());
    }
    Ok(())
}
```

**VERIFICATION METHOD**:
Integration test with simulated contention: Create a background thread holding an exclusive file handle on `.git/config.lock` for 300ms. Assert that `write_config_with_backoff` successfully writes the config once the lock file is released without surfacing errors or aborting.

---

### 3. Compare-and-Swap (CAS) Semantic Ref Updating with Fast-Forward Disambiguation
**RULE**:
When advancing a Git reference (such as pushing or merging across worktrees) via low-level Git ref updates (`git update-ref <ref> <new_sha> <old_sha>`), the client MUST NOT present raw Git ref-lock errors (`cannot lock ref ... is at X but expected Y`) to higher-level agents or users. If the CAS update fails, the client MUST perform an ancestry check (`git merge-base --is-ancestor <current_target_tip> <new_sha>`). If the current tip is NOT an ancestor, it MUST return an explicit `NotFastForward` domain error detailing the diverged commits.

**WHY**:
In multi-agent environments, two agents may attempt to land changes on `main` within milliseconds of each other. If Agent B's CAS update fails because Agent A merged first, raw Git stderr confuses the agent loop, triggering hallucinated repairs or broken worktree drops. Proper CAS error disambiguation tells Agent B precisely what new commits landed, enabling automated rebase/merge loops.

**WHEN TO APPLY**:
Any Git orchestration layer performing direct branch advancement, synthetic merges, or reference updates without a physical working tree checkout.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In src/commands/worktree/push.rs
use worktrunk::git::{GitError, Repository};

pub fn advance_target_ref_atomic(
    repo: &Repository,
    target_branch: &str,
    old_sha: &str,
    new_sha: &str,
    reflog_msg: &str,
    in_merge_context: bool,
) -> Result<(), GitError> {
    let target_ref = format!("refs/heads/{target_branch}");
    let update_res = repo.run_command(&[
        "update-ref",
        "-m", reflog_msg,
        &target_ref,
        new_sha,
        old_sha,
    ]);

    if let Err(err) = update_res {
        // Disambiguate CAS race condition
        let current_tip = repo.run_command(&["rev-parse", &target_ref])
            .map(|s| s.trim().to_string())
            .unwrap_or_default();

        if !current_tip.is_empty() && !repo.is_ancestor_by_sha(&current_tip, new_sha).unwrap_or(false) {
            let commits_formatted = repo.run_command(&[
                "log",
                "--color=always",
                "--graph",
                "--oneline",
                &format!("{new_sha}..{current_tip}"),
            ]).unwrap_or_default().trim().to_string();

            return Err(GitError::NotFastForward {
                target_branch: target_branch.to_string(),
                commits_formatted,
                in_merge_context,
            });
        }

        return Err(GitError::PushFailed {
            target_branch: target_branch.to_string(),
            error: format!("Failed to update ref: {}", err),
        });
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly propagating raw git ref-lock stderr
pub fn unsafe_advance(repo: &Repository, branch: &str, old: &str, new: &str) -> anyhow::Result<()> {
    // If another agent merged first, this crashes with:
    // "fatal: update_ref failed for ref 'refs/heads/main': cannot lock ref..."
    // Leaving calling agents with zero context on whether it was a race or filesystem corruption.
    repo.run_command(&["update-ref", &format!("refs/heads/{branch}"), new, old])?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Run an integration test with two simulated branches diverged from root: commit on Branch A, advance `main` to Branch A, then attempt to advance `main` from Branch B using Branch A's initial base commit. Assert the return type is explicitly `GitError::NotFastForward` and contains the formatted commit diff from Branch A.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Mass Revert of Opus Autonomous Flurry PRs Due to High-Level Regressions (BUG-WT-01)
- **Context**: Workspace-wide codebase integrity, affecting `statusline`, bisect handling, submodule traversal, and detached worktree removals across multiple PRs (`#5248`, `#5250`–`#5253`, `#5256`, `#5260`, `#5261`).
- **What Was Expected**: Autonomous agent PRs (generated by Claude Opus) implementing optimizations and edge-case handling must maintain asymptotic complexity invariants ($O(1)$ statusline performance), preserve signal propagation, and avoid polluting public API variants with synthetic Git topologies.
- **What Actually Happened**:
  1. PR `#5248` regressed the $O(1)$ `statusline` guarantee by invoking `list_worktrees()` whenever an untracked file was present, and crashed with `exit 128` during `--stage=tracked` on empty Git indexes.
  2. PR `#5250` dropped the tip commit in multi-tip bisect hints, overwrote `refs/wt-backup/HEAD` with the midpoint commit, swallowed Unix signal handling in `symbolic-ref`, and added two extra `git symbolic-ref` subshell forks to every branch deletion.
  3. PR `#5251` created dead public `GitError` enum variants to guard an unreachable synthetic topology (`mv` + `git worktree repair`).
- **Evidence in Repo**: Commit `b35d0211`, PR `#5264`. Docs updated in `docs/src/content/docs/faq.md` and `docs/src/content/docs/remove.md`.
- **Root Cause**: Autonomous models generated localized logic fixes that passed isolated unit tests but violated repository-wide latency budgets and broke Git edge-case contracts in detached HEAD states.
- **Remediation Code Diff**:
```rust
// Revert b35d0211 in docs and core dispatch
- Removal also refuses, `--force` included, when the directory at a registered path no longer holds the worktree registered there... Nor does `--force` remove a worktree that has the repository itself inside its directory.
+ Removal also refuses, `--force` included, when the directory at a registered path no longer holds the worktree registered there...
- Detached worktrees have no branch name... Removal refuses if the worktree's commits are on no branch or tag and not integrated into the default branch. `--force` removes it after saving them under `refs/wt-backup/`.
+ Detached worktrees have no branch name. Pass the worktree path instead: `wt remove /path/to/worktree`.
```
- **Lesson**: High-velocity autonomous PR campaigns must be validated with end-to-end performance regression suites (profiling syscall/fork counts) and strictly audited for subshell bloat.

---

### Incident 2: Config Lock Starvation Across Concurrent Agents (BUG-WT-02)
- **Context**: Shared repository configuration access in `src/git/repository/config.rs` and `src/commands/config/state.rs`.
- **What Was Expected**: When five concurrent agents update state variables (`wt config state vars set`) or activity markers, Git configuration operations should safely serialize without failing.
- **What Actually Happened**: In parallel agent operations, `wt config state vars set` and `clear` aborted immediately with `"could not lock config file"`. When invoked inside a `pre-start` hook, this halted worktree creation across the fleet.
- **Evidence in Repo**: Commit `c34af0fb`, PR `#5260`. Files: `src/git/repository/config.rs`, `src/commands/config/plugins.rs`.
- **Root Cause**: Low-level `set_config` used direct process invocation without polling. While Git 2.56 supports `core.configLockTimeout`, older Git binaries immediately exit with status code 255/`-1`. The initial workaround in `plugins.rs` handled only marker writes, leaving state variable writes exposed.
- **Remediation Code Diff**:
```rust
// In src/git/repository/config.rs
- pub(super) fn set_config_value(&self, key: &str, value: &str) -> anyhow::Result<()> {
-     self.run_command(&["config", key, value])?;
-     self.cache_config_value(key, Some(value));
-     Ok(())
- }
+ pub(super) fn set_config_value(&self, key: &str, value: &str) -> anyhow::Result<()> {
+     let args = ["config", key, value];
+     let output = self.write_config(&args)?;
+     if !output.status.success() {
+         return Err(CommandError::from_failed_output("git", &args, &output).into());
+     }
+     self.cache_config_value(key, Some(value));
+     Ok(())
+ }
+
+ fn write_config(&self, args: &[&str]) -> anyhow::Result<Output> {
+     let config = self.git_common_dir().join("config");
+     let mut lock = dunce::canonicalize(&config).unwrap_or(config).into_os_string();
+     lock.push(".lock");
+     let deadline = Instant::now() + Duration::from_secs(1);
+     let mut unheld = 0;
+     loop {
+         let output = self.run_command_output(args)?;
+         if !matches!(output.status.code(), Some(255 | -1)) || unheld == 3 || Instant::now() >= deadline {
+             return Ok(output);
+         }
+         if Path::new(&lock).exists() {
+             std::thread::sleep(Duration::from_millis(25));
+         } else {
+             unheld += 1;
+         }
+     }
+ }
```
- **Lesson**: Concurrency controls must be pushed down to the absolute lowest architectural boundary (`Repository::write_config`) rather than patched ad-hoc at high-level command call sites.

---

### Incident 3: Unhandled CAS Race in `wt merge` Masking Diverged Commits (BUG-WT-03)
- **Context**: Reference advancement in `src/commands/worktree/push.rs`.
- **What Was Expected**: When a merge loses the compare-and-swap race against a concurrent agent, `wt merge` should clearly explain that the target branch moved ahead and display the newly landed commits.
- **What Actually Happened**: The client crashed with Git's raw stderr string: `cannot lock ref ... is at X but expected Y`. Calling agent loops failed to recognize this as a transient race and aborted.
- **Evidence in Repo**: Commit `35c7ed32`, PR `#5243`. Test: `test_push_not_fast_forward_reports_git_log_failure`.
- **Root Cause**: `advance_target` passed `-m` ref updates directly to `git update-ref` with expected `old_sha`. When concurrent operations changed the ref tip between the preparation check and execution, the ref update failed without disambiguating whether the failure was a fast-forward race or a hard error (such as a corrupt reflog).
- **Remediation Code Diff**:
```rust
// In src/commands/worktree/push.rs
+ fn ref_update_error(
+     repo: &Repository,
+     target_branch: &str,
+     new_sha: &str,
+     in_merge_context: bool,
+     error: anyhow::Error,
+ ) -> GitError {
+     let concurrent_merge = || -> anyhow::Result<Option<GitError>> {
+         let tip = repo.run_command(&["rev-parse", &format!("refs/heads/{target_branch}")])?;
+         let tip = tip.trim();
+         if repo.is_ancestor_by_sha(tip, new_sha)? {
+             return Ok(None);
+         }
+         not_fast_forward(repo, target_branch, tip, new_sha, in_merge_context).map(Some)
+     };
+     match concurrent_merge() {
+         Ok(Some(not_fast_forward)) => not_fast_forward,
+         Ok(None) | Err(_) => GitError::PushFailed {
+             target_branch: target_branch.to_string(),
+             error: format!("Failed to update ref: {}", error.display_message()),
+         },
+     }
+ }
```
- **Lesson**: Ref-locking primitives must always query Git DAG ancestry immediately after an update collision to differentiate dirty reference locks from benign fast-forward advancement races.

---

### Incident 4: Interactive Picker with `--no-cd` Skipping Crucial Switch Hooks (BUG-WT-04)
- **Context**: Terminal UI interactive branch picker in `src/commands/picker/mod.rs:767-777`.
- **What Was Expected**: Running `wt switch` without directory switching (`--no-cd` or `[switch] cd = false`) should invoke the configured switch hooks (`pre-switch`, `post-switch`, `pre-start`, `post-start`).
- **What Actually Happened**: The interactive picker printed the branch name to stdout and immediately exited 0 without executing any lifecycle hooks, breaking agent multiplexers like `cmux`.
- **Evidence in Repo**: Issue #2837. Related to PR #1330 and Issue #1704.
- **Root Cause**: An early-return guard checking `if !change_dir` returned before reaching `run_pre_switch_hooks`, `plan_switch`, or background execution under the mistaken assumption that `cd = false` meant "read-only inspection with no side effects."
- **Remediation Code Diff**:
```rust
// In src/commands/picker/mod.rs
- if !change_dir {
-     println!("{}", selected_branch);
-     return Ok(());
- }
- execute_switch_pipeline(&selected_branch)?;
+ if !change_dir {
+     // Preserve side-effect execution: run hooks even when cd is bypassed
+     run_pre_switch_hooks(&selected_branch)?;
+     execute_switch_plan_without_cd(&selected_branch)?;
+     run_post_switch_hooks(&selected_branch)?;
+     println!("{}", selected_branch);
+     return Ok(());
+ }
```
- **Lesson**: Command line options modifying user environment behavior (e.g. `cd`) must never short-circuit domain lifecycle pipelines (e.g. hooks, telemetry, and activity tracking) unless explicitly requested via an explicit `--no-hooks` guard.

---

### Incident 5: Windows Terminal Alias Interception Causing Silent Agent Failures (BUG-WT-05)
- **Context**: Windows binary detection in `dev/omp-hook.ts`.
- **What Was Expected**: Agent integrations querying `wt` on Windows must run the actual `worktrunk` CLI binary.
- **What Actually Happened**: When executing `wt` on standard Windows installations, Windows Terminal's app execution alias (`wt.exe` located in `WindowsApps`) intercepted the invocation. It accepted any CLI flags, exited 0, and presented an error modal on the GUI desktop, leaving background agent sessions hanging or silently broken.
- **Evidence in Repo**: `dev/omp-hook.ts` comments and binary resolution algorithm.
- **Root Cause**: Using standard PATH search or `fs.existsSync` on Windows follows NTFS reparse points into the Microsoft Store `WindowsApps` sandbox directory.
- **Remediation Code Diff**:
```typescript
// In dev/omp-hook.ts
function worktrunkBin(): string | undefined {
  if (process.env.WORKTRUNK_BIN) return process.env.WORKTRUNK_BIN;
  if (process.platform !== "win32") return "wt";
  const dirs = (process.env.PATH ?? "").split(delimiter).filter(Boolean);
  const find = (name: string) =>

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
