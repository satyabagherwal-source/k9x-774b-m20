# Domain I — Content & Information Intelligence: Content & Information Intelligence: xingkongliang-skills-manager-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang-skills-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T13:52:14.712Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xingkongliang-skills-manager-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang-skills-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T13:52:14.712Z`  
> **Learning ID**: `LEARN-EVO-xingkongliang-skills-manager-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xingkongliang-skills-manager-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xingkongliang-skills-manager-learnings.md`  
> **Source**: github ([https://github.com/xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager))  
> **Source Version**: `15bd5d4a`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-25T13:51:36.969Z  
> **Learning ID**: `learn-github-xingkongliang-skills-manager`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): xingkongliang/skills-manager

> **Canonical Artifact**: `07_PROJECT_LEARNING/xingkongliang-skills-manager-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-25T13:51:36.753Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xingkongliang/skills-manager`
- **Description**: A lightweight desktop app to manage, sync, and organize AI agent skills across 50+ coding tools — Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 8253 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: package.json, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `src-tauri/src/core/app_state.rs`
```
use std::path::{Path, PathBuf};
use std::sync::Arc;
use std::time::Instant;

use anyhow::{Context, Result};

use super::{
    central_repo, scenario_service, skill_metadata, skill_store::SkillStore, sync_engine,
    sync_metadata, tool_adapters, tool_service,
};

/// Per-stage timings collected during `initialize_store`. The struct is
/// returned to the caller so the log lines can be emitted once
/// `tauri_plugin_log` is registered — anything logged from inside this
/// function would otherwise be dropped because the logger isn't installed
/// until later in `tauri::Builder::setup`. See issue #153.
#[derive(Debug, Clone)]
pub struct StartupTimings {
    pub ensure_central_repo_ms: u128,
    pub open_store_ms: u128,
    pub migrate_legacy_tool_keys_ms: u128,
    pub skill_count: usize,
    pub reindex_from_metadata_ms: Option<u128>,
    pub restore_sync_included_ms: u128,
    pub restore_sync_included_changed: bool,
    pub write_all_from_db_ms: Option<u128>,
    pub apply_scenario_ms: u128,
    /// "default_startup" (Tauri app) or "cli" (CLI bin). Defaults to
    /// `"unknown"` so a struct that escapes `initialize_store_inner`
    /// without being fully populated still produces an obvious value in
    /// the log instead of an empty string.
    pub apply_scenario_kind: &'static str,
    pub total_ms: u128,
}

impl Default for StartupTimings {
    fn default() -> Self {
        Self {
            ensure_central_repo_ms: 0,
            open_store_ms: 0,
            migrate_legacy_tool_keys_ms: 0,
            skill_count: 0,
            reindex_from_metadata_ms: None,
            restore_sync_included_ms: 0,
            restore_sync_included_changed: false,
            write_all_from_db_ms: None,
            apply_scenario_ms: 0,
            apply_scenario_kind: "unknown",
            total_ms: 0,
        }
    }
}

pub fn initialize_store() -> Result<(Arc<SkillStore>, StartupTimings)> {
    initialize_store_inner(true, true)
}

pub fn initialize_cli_store() -> Result<Arc<SkillStore>> {
    initialize_store_inner(false, false).map(|(store, _)| store)
}

fn reindex_or_rebuild_metadata(store: &SkillStore) -> Result<()> {
    let Err(err) = sync_metadata::reindex_from_metadata(store) else {
        return Ok(());
    };
    // #421: empty skill metadata used to abort every launch. When the
    // database still holds a library whose directories all exist, it is the
    // better record: rebuild the metadata from it. Otherwise keep refusing —
    // starting with an empty library would let the auto backup commit that
    // emptiness.
    if err.is::<sync_metadata::EmptySkillMetadata>() && db_library_is_intact(store) {
        central_repo::record_startup_error(format!(
            "sync metadata: {err}; rebuilt it from the database"
        ));
        return sync_metadata::write_all_from_db(store)
            .context("Failed to rebuild sync metadata from the database");
    }
    Err(err.context("Failed to reindex from sync metadata"))
}

/// The database can stand in for empty metadata only if it covers the whole
/// library: non-empty, every record's directory exists, and every skill
/// directory in the central repo has a record.
fn db_library_is_intact(store: &SkillStore) -> bool {
    let Ok(skills) = store.get_all_skills() else {
        return false;
    };
    let canon = |p: &Path| p.canonicalize().unwrap_or_else(|_| p.to_path_buf());
    let mut recorded = std::collections::HashSet::new();
    for skill in &skills {
        let path = Path::new(&skill.central_path);
        if !path.is_dir() {
            return false;
        }
        recorded.insert(canon(path));
    }
    if recorded.is_empty() {
        return false;
    }
    let mut walk = walkdir::WalkDir::new(central_repo::skills_dir())
        .min_depth(1)
        .max_depth(6)
        .into_iter()
        .filter_entry(|e| {
            let name = e.file_name().to_string_lossy();
            name != ".git" && name != ".skills-manager"
        });
    while let Some(entry) = walk.next() {
        let Ok(entry) = entry else {
            return false;
        };
        if entry.file_type().is_dir() && skill_metadata::is_valid_skill_dir(entry.path()) {
            if !recorded.contains(&canon(entry.path())) {
                return false;
            }
            // A skill's own subfolders are its content, not more skills.
            walk.skip_current_dir();
        }
    }
    true
}

/// For CLI `repo set-path` / `reset-path`: also carry out the move now, unless
/// the app is running (it then moves at its next launch).
pub fn initialize_cli_store_moving_repo() -> Result<Arc<SkillStore>> {
    initialize_store_inner(false, true).map(|(store, _)| store)
}

fn initialize_store_inner(
    apply_startup_default: bool,
    allow_migration: bool,
) -> Result<(Arc<SkillStore>, StartupTimings)> {
    let total_start = Instant::now();
    let mut timings = StartupTimings::default();

    let step = Instant::now();
    central_repo::ensure_central_repo(allow_migration).context("Failed to create central repo")?;
    timings.ensure_central_repo_ms = step.elapsed().as_millis();

    let db_path = central_repo::db_path();
    let step = Instant::now();
    let store = Arc::new(SkillStore::new(&db_path).context("Failed to initialize database")?);
    timings.open_store_ms = step.elapsed().as_millis();

    prepare_store(&store, apply_startup_default, allow_migration, &mut timings)?;

    timings.total_ms = total_start.elapsed().as_millis();
    Ok((store, timings))
}

/// Everything a launch does once the database is open. The tests' restarts
/// run this too, so what a launch writes is what they check: from presets,
/// nothing is deployed (`ensure_default_scenario`).
pub(crate) fn prepare_store(
    store: &SkillStore,
    apply_startup_default: bool,
    allow_migration: bool,
    timings: &mut StartupTimings,
) -> Result<()> {
    let step = Instant::now();
    tool_service::migrate_legacy_tool_keys(store)
        .map_err(|e| anyhow::anyhow!(e.to_string()))
        .context("Failed to migrate legacy tool keys")?;
    timings.migrate_legacy_tool_keys_ms = step.elapsed().as_millis();

    if allow_migration {
        if let Some((from, to)) = central_repo::take_repoint_from() {
            // Never fatal: the library itself is intact at `to`. Keep the
            // marker while anything failed, so the next launch retries.
            let done = match repoint_after_move(store, &from, &to) {
                Ok(failures) => failures == 0,
                Err(err) => {
                    central_repo::record_startup_error(format!(
                        "central repo: repointing paths after the move failed ({err:#})"
                    ));
                    false
                }
            };
            if done {
                if let Err(err) = central_repo::clear_repoint_from() {
                    central_repo::record_startup_error(format!(
                        "central repo: cannot clear the repoint marker ({err:#}); it will rerun"
                    ));
                }
            }
        }
    }

    timings.skill_count = store.get_all_skills().map(|s| s.len()).unwrap_or(0);

    if sync_metadata::metadata_exists() {
        let step = Instant::now();
        reindex_or_rebuild_metadata(store)?;
        timings.reindex_from_metadata_ms = Some(step.elapsed().as_millis());
    }

    let step = Instant::now();
    let changed = scenario_service::restore_all_skills_sync_included(store)
        .map_err(|e| anyhow::anyhow!(e.to_string()))
        .context("Failed to restore skill sync inclusion")?;
    timings.restore_sync_included_ms = step.elapsed().as_millis();
    timings.restore_sync_included_changed = changed;
    if changed {
        let step = Instant::now();
        sync_metadata::write_all_from_db(store)
            .context("Failed to persist restored skill sync inclusion")?;
        timings.write_all_from_db_ms = Some(step.elapsed().as_millis());
    }

    let step = Instant::now();
    // A launch deploys nothing from presets (`ensure_default_scenario`).
    scenario_service::ensure_default_scenario(store)
        .map_err(|e| anyhow::anyhow!(e.to_string()))
        .context("Failed to initialize the default preset")?;
    if apply_startup_default {
        timings.apply_scenario_kind = "default_startup";
        // Deployments recorded in a mode an agent no longer gets, such as
        // Antigravity's Windows links from before #653, are converted here;
        // a no-op when every record matches. Never fatal, and whatever failed
        // is still off-mode at the next launch, so it is retried.
        match scenario_service::resync_targets_to_sync_mode(store) {
            Ok(0) => {}
            Ok(converted) => log::info!("startup: converted {converted} deployment(s) to their sync mode"),
            Err(err) => central_repo::record_startup_error(format!(
                "sync mode: some deployments could not be converted ({err})"
            )),
        }
    } else {
        timings.apply_scenario_kind = "cli";
    }
    timings.apply_scenario_ms = step.elapsed().as_millis();

    Ok(())
}

impl StartupTimings {
    /// Emit a single human-readable log block from the captured timings.
    /// Called from `tauri::Builder::setup` once `tauri_plugin_log` is
    /// installed; calling it before that point would lose the output to
    /// the no-op default logger.
    pub fn log(&self) {
        log::info!(
            "startup: initialize_store total {} ms (skills={})",
            self.total_ms,
            self.skill_count
        );
        log::info!(
            "startup: ensure_central_repo {} ms, open_store {} ms, migrate_legacy_tool_keys {} ms",
            self.ensure_central_repo_ms,
            self.open_store_ms,
            self.migrate_legacy_tool_keys_ms
        );
        if let Some(ms) = self.reindex_from_metadata_ms {
            log::info!(
                "startup: reindex_from_metadata {} 
```

### Core Architecture Module: `src-tauri/src/core/audit_log.rs`
```
//! Append-only audit log of user/system actions.
//!
//! Stored in the existing SQLite database (table `audit_log`). Writes are
//! best-effort: failures are swallowed so they never block the user action
//! they accompany. Reads return newest-first.
//!
//! The log is auto-pruned to `MAX_ENTRIES` rows on each write so the table
//! cannot grow unbounded.

use serde::Serialize;

/// Hard cap on log size. Older rows are dropped on insert.
pub const MAX_ENTRIES: i64 = 10_000;

/// One audit log entry as exposed to the frontend / exports.
#[derive(Debug, Clone, Serialize)]
pub struct AuditEntry {
    pub id: i64,
    /// Unix timestamp in seconds.
    pub ts: i64,
    /// Short action verb, e.g. "install", "remove", "enable", "sync".
    pub action: String,
    pub skill_id: Option<String>,
    pub skill_name: Option<String>,
    /// Affected tool/agent key when the action targets one, e.g. "claude_code".
    pub tool: Option<String>,
    pub success: bool,
    /// Free-form detail. Error message on failure, optional context otherwise.
    pub detail: Option<String>,
}

/// Payload used when recording a new entry.
#[derive(Debug, Default, Clone)]
pub struct AuditDraft {
    pub action: String,
    pub skill_id: Option<String>,
    pub skill_name: Option<String>,
    pub tool: Option<String>,
    pub success: bool,
    pub detail: Option<String>,
}

impl AuditDraft {
    pub fn new(action: impl Into<String>) -> Self {
        Self {
            action: action.into(),
            ..Default::default()
        }
    }

    pub fn ok(mut self) -> Self {
        self.success = true;
        self
    }

    pub fn fail(mut self, error: impl Into<String>) -> Self {
        self.success = false;
        self.detail = Some(error.into());
        self
    }

    pub fn skill(mut self, id: impl Into<String>, name: impl Into<String>) -> Self {
        self.skill_id = Some(id.into());
        self.skill_name = Some(name.into());
        self
    }

    pub fn tool(mut self, tool: impl Into<String>) -> Self {
        self.tool = Some(tool.into());
        self
    }

    pub fn detail(mut self, detail: impl Into<String>) -> Self {
        self.detail = Some(detail.into());
        self
    }
}

```

### Core Architecture Module: `src-tauri/src/core/auto_backup.rs`
```
//! Automatic backup (§3.4): after central-repo changes settle for a couple of
//! minutes, commit and push in the background — no snapshot tag (tags are
//! reserved for user-visible backup points).
//!
//! With the object merge engine (merge-engine design §9 3d-γ) a round that
//! finds the remote ahead also merges it and pushes, so two devices converge
//! hands-free. The one deliberate exception (§4 收窄阻尼): while a remote
//! change touches a skill that is pending a local conflict decision, the
//! round backs off and waits for a manual sync — unrelated updates keep
//! flowing. With the `merge_engine=system` escape hatch the old behavior
//! (wait for manual sync whenever the remote is ahead) is kept.

use std::sync::atomic::{AtomicBool, AtomicI64, AtomicU32, Ordering};
use std::sync::Arc;
use std::time::Duration;

use serde::Serialize;
use tauri::{AppHandle, Emitter, Runtime};

use super::central_repo;
use super::git_backup;
use super::merge;
use super::repo_lock::RepoLock;
use super::skill_store::SkillStore;
use super::sync_metadata;

/// Off-switch setting. Anything except an explicit "off"-ish value means on.
const SETTING_ENABLED: &str = "backup_auto_enabled";
/// Last auto-backup failure, kept until a successful push (auto or manual)
/// clears it, so the Backup page failure card survives navigation/restart.
pub const SETTING_LAST_ERROR: &str = "backup_last_auto_error";
const EVENT_COMPLETED: &str = "backup-auto-completed";
const AUTO_COMMIT_MESSAGE: &str = "auto backup";

/// Trailing debounce after the last central-repo change (§3.4 分钟级防抖).
const DEBOUNCE: Duration = Duration::from_secs(120);
/// Scheduler wake cadence; also the retry latency after a busy repo lock.
const POLL_INTERVAL: Duration = Duration::from_secs(15);
/// Delay before the first round, which uploads anything committed at the
/// previous exit. Matches the auto-updater's startup courtesy delay.
const INITIAL_DELAY: Duration = Duration::from_secs(90);
/// Cap for the exponential retry backoff after failed rounds: 2^5 × 2min ≈ 1h.
const MAX_BACKOFF_SHIFT: u32 = 5;

static DIRTY: AtomicBool = AtomicBool::new(false);
static LAST_CHANGE_MS: AtomicI64 = AtomicI64::new(0);
static CONSECUTIVE_FAILURES: AtomicU32 = AtomicU32::new(0);

/// Called by the file watcher whenever something outside `.git` changes in the
/// central repository. Re-arms the debounce window.
pub fn notify_central_change() {
    LAST_CHANGE_MS.store(chrono::Utc::now().timestamp_millis(), Ordering::Release);
    DIRTY.store(true, Ordering::Release);
}

/// Pure debounce/backoff decision, kept free of the statics for testability.
/// A round is due when a change is pending and the quiet period — stretched
/// exponentially by consecutive failures — has elapsed since the last change.
fn is_due(dirty: bool, last_change_ms: i64, now_ms: i64, failures: u32) -> bool {
    if !dirty {
        return false;
    }
    let quiet = DEBOUNCE.as_millis() as i64;
    let backoff = quiet << failures.min(MAX_BACKOFF_SHIFT);
    now_ms - last_change_ms >= backoff
}

pub fn is_enabled(store: &SkillStore) -> bool {
    let value = store
        .get_setting(SETTING_ENABLED)
        .ok()
        .flatten()
        .map(|v| v.trim().to_ascii_lowercase());
    !matches!(value.as_deref(), Some("off" | "false" | "0" | "no"))
}

#[derive(Debug, PartialEq)]
pub(crate) enum Outcome {
    /// Nothing attempted: disabled, no repo/remote, busy lock, needs repair.
    Skipped(&'static str),
    /// Tree clean and remote current — nothing to do.
    UpToDate,
    /// Committed and/or pushed successfully.
    BackedUp,
    /// The remote moved ahead (another device pushed). With the system
    /// engine this waits for a manual sync; with the object engine it is a
    /// transient state — the re-armed next round merges and pushes.
    RemoteAhead,
    /// §4 收窄阻尼: the remote touches a skill with an unresolved local
    /// conflict — deliberate backpressure until a manual decision.
    PausedOnConflict,
    Failed(String),
}

pub fn start<R: Runtime>(app: AppHandle<R>, store: Arc<SkillStore>) {
    tauri::async_runtime::spawn(async move {
        tokio::time::sleep(INITIAL_DELAY).await;
        // Startup round: push whatever the exit-time commit captured. Backdate
        // the change stamp so the round is due on the first tick.
        LAST_CHANGE_MS.store(
            chrono::Utc::now().timestamp_millis() - DEBOUNCE.as_millis() as i64,
            Ordering::Release,
        );
        DIRTY.store(true, Ordering::Release);

        loop {
            let now_ms = chrono::Utc::now().timestamp_millis();
            if is_due(
                DIRTY.load(Ordering::Acquire),
                LAST_CHANGE_MS.load(Ordering::Acquire),
                now_ms,
                CONSECUTIVE_FAILURES.load(Ordering::Acquire),
            ) {
                DIRTY.store(false, Ordering::Release);
                let store_for_round = store.clone();
                let outcome = tauri::async_runtime::spawn_blocking(move || {
                    run_round_blocking(&store_for_round)
                })
                .await
                .unwrap_or_else(|e| Outcome::Failed(format!("join error: {e}")));
                handle_outcome(&app, &store, outcome);
            }
            tokio::time::sleep(POLL_INTERVAL).await;
        }
    });
}

#[derive(Serialize, Clone)]
struct AutoBackupPayload {
    ok: bool,
    /// True when the remote moved ahead and a manual sync is needed.
    pending: bool,
    error: Option<String>,
}

fn handle_outcome<R: Runtime>(app: &AppHandle<R>, store: &SkillStore, outcome: Outcome) {
    let emit = |payload: AutoBackupPayload| {
        if let Err(e) = app.emit(EVENT_COMPLETED, payload) {
            log::debug!("auto backup: emit failed: {e}");
        }
    };
    let clear_error = |store: &SkillStore| {
        let had_error = matches!(
            store.get_setting(SETTING_LAST_ERROR).ok().flatten().as_deref(),
            Some(v) if !v.trim().is_empty()
        );
        if had_error {
            let _ = store.set_setting(SETTING_LAST_ERROR, "");
        }
        had_error
    };

    match outcome {
        Outcome::Skipped(reason) => {
            if reason == "repo busy" {
                // A foreground operation held the lock; retry on the next tick
                // (the change stamp is untouched, so the round is due again).
                DIRTY.store(true, Ordering::Release);
            }
            log::debug!("auto backup: skipped ({reason})");
        }
        Outcome::UpToDate => {
            CONSECUTIVE_FAILURES.store(0, Ordering::Release);
            // Only worth telling the UI if a stale failure card should clear.
            if clear_error(store) {
                emit(AutoBackupPayload { ok: true, pending: false, error: None });
            }
        }
        Outcome::BackedUp => {
            CONSECUTIVE_FAILURES.store(0, Ordering::Release);
            clear_error(store);
            log::info!("auto backup: committed/pushed");
            emit(AutoBackupPayload { ok: true, pending: false, error: None });
        }
        Outcome::RemoteAhead => {
            CONSECUTIVE_FAILURES.store(0, Ordering::Release);
            log::info!("auto backup: remote is ahead, waiting for the next round or manual sync");
            emit(AutoBackupPayload { ok: false, pending: true, error: None });
        }
        Outcome::PausedOnConflict => {
            CONSECUTIVE_FAILURES.store(0, Ordering::Release);
            log::info!(
                "auto backup: remote touches a pending conflict — paused until it is resolved (§4)"
            );
            emit(AutoBackupPayload { ok: false, pending: true, error: None });
        }
        Outcome::Failed(msg) => {
            CONSECUTIVE_FAILURES.fetch_add(1, Ordering::AcqRel);
            log::warn!("auto backup: failed: {msg}");
            if let Err(e) = store.set_setting(SETTING_LAST_ERROR, &msg) {
                log::warn!("auto backup: failed to persist error: {e:#}");
            }
            // Re-arm so the round retries after the (backed-off) quiet period.
            notify_central_change();
            emit(AutoBackupPayload { ok: false, pending: false, error: Some(msg) });
        }
    }
}

pub(crate) fn run_round_blocking(store: &SkillStore) -> Outcome {
    if !is_enabled(store) {
        return Outcome::Skipped("disabled");
    }
    let skills_dir = central_repo::skills_dir();
    if !skills_dir.join(".git").exists() {
        return Outcome::Skipped("no repo");
    }
    if git_backup::raw_remote_url(&skills_dir).is_none() {
        return Outcome::Skipped("no remote");
    }
    crate::commands::git_backup::sync_engine_pref(store);

    // Fail fast instead of queueing behind a user-initiated operation.
    let Ok(_lock) = RepoLock::acquire("auto backup") else {
        return Outcome::Skipped("repo busy");
    };
    // Before the check below, which reports any error as a quiet skip: an
    // unreadable repo format must reach the backup card, not stall silently.
    if let Err(e) = git_backup::ensure_files_ref_format(&skills_dir) {
        return Outcome::Failed(format!("{e:#}"));
    }
    if git_backup::ensure_no_interrupted_git_operation(&skills_dir).is_err() {
        return Outcome::Skipped("interrupted git operation");
    }
    // Fetch under the lock: a lockless fetch into this directory races
    // clone/reclone, which replace the directory outright. The killable
    // runner (300s deadline) bounds the hang, and the off-lock
    // `ls-remote` batch checks in `commands/skills.rs` Phase A already keep
    // "check all" off the shared lock, so the status read below sees the
    // true remote state.
    if let Err(e) = git_backup::fetch_remote(&skills_dir) {
        log::debug!("auto backup: fetch failed (continuing offline): {e:#}");
    }
    let status = match git_backup::get_status(&skills_dir) {
        Ok(status) => status,
        Err(e) => return Outcome::Failed(format
```

### Core Architecture Module: `src-tauri/src/core/central_repo.rs`
```
use anyhow::{Context, Result, anyhow};
use serde::{Deserialize, Serialize};
use sha2::{Digest, Sha256};
use std::fs;
use std::path::{Component, Path, PathBuf};
use std::sync::{Mutex, OnceLock};
use walkdir::WalkDir;

const CONFIG_FILE_NAME: &str = "repo-config.json";

static BASE_DIR_OVERRIDE: OnceLock<Mutex<Option<PathBuf>>> = OnceLock::new();
/// Test-only redirection of the home directory, so a test can exercise paths
/// that are deliberately *not* relocatable by the user (see `cli_bridge`).
static HOME_DIR_OVERRIDE: OnceLock<Mutex<Option<PathBuf>>> = OnceLock::new();
static SKILLS_DIR_OVERRIDE: OnceLock<Mutex<Option<PathBuf>>> = OnceLock::new();
static STARTUP_WARNINGS: OnceLock<Mutex<Vec<String>>> = OnceLock::new();
static STARTUP_ERROR_LOG: OnceLock<Mutex<Vec<String>>> = OnceLock::new();
/// Test-only redirection of `repo-config.json`, so a test can save a path
/// without touching the real user config.
#[cfg(test)]
static CONFIG_PATH_OVERRIDE: OnceLock<Mutex<Option<PathBuf>>> = OnceLock::new();

fn push_startup_warning(code: &str) {
    let mut warnings = STARTUP_WARNINGS
        .get_or_init(|| Mutex::new(Vec::new()))
        .lock()
        .unwrap_or_else(|e| e.into_inner());
    if !warnings.iter().any(|w| w == code) {
        warnings.push(code.to_string());
    }
}

/// Warning codes recorded while resolving the central repository at startup.
/// The frontend maps them to localized banner text (`settings.repoWarning_*`).
pub fn startup_warnings() -> Vec<String> {
    STARTUP_WARNINGS
        .get_or_init(|| Mutex::new(Vec::new()))
        .lock()
        .unwrap_or_else(|e| e.into_inner())
        .clone()
}

/// Record a detailed startup error for later logging. `ensure_central_repo`
/// runs before `tauri_plugin_log` is installed (see `run()` in lib.rs), so a
/// `log::error!` here is swallowed by the default no-op logger. Stash the
/// detail and let `setup` flush it once the real logger exists.
pub(crate) fn record_startup_error(message: String) {
    STARTUP_ERROR_LOG
        .get_or_init(|| Mutex::new(Vec::new()))
        .lock()
        .unwrap_or_else(|e| e.into_inner())
        .push(message);
}

/// Drain the startup errors stashed by [`record_startup_error`]. Called from
/// `tauri::Builder::setup` once the logger is up so the detail lands in the log
/// file that a support bundle collects.
pub fn take_startup_errors() -> Vec<String> {
    let mut guard = STARTUP_ERROR_LOG
        .get_or_init(|| Mutex::new(Vec::new()))
        .lock()
        .unwrap_or_else(|e| e.into_inner());
    std::mem::take(&mut guard)
}

/// Global mutex shared by every test that mutates the base-dir override via
/// [`set_test_base_dir_override`]. The override is process-wide static state,
/// so any two tests holding their own per-module locks can still race. Tests
/// must take this guard before calling `set_test_base_dir_override` and keep
/// it alive until they restore the previous value.
#[cfg(test)]
static TEST_BASE_DIR_GUARD: OnceLock<Mutex<()>> = OnceLock::new();

#[cfg(test)]
pub(crate) fn test_base_dir_lock() -> std::sync::MutexGuard<'static, ()> {
    TEST_BASE_DIR_GUARD
        .get_or_init(|| Mutex::new(()))
        .lock()
        .unwrap_or_else(|e| e.into_inner())
}

#[derive(Debug, Clone, Default, Serialize, Deserialize)]
struct RepoPathConfig {
    repo_path: Option<String>,
    pending_migration_from: Option<String>,
    /// Where the library lived before a move that has completed. Links and DB
    /// paths still pointing there are rewritten once the store is open, then
    /// this is cleared (see [`take_repoint_from`]).
    #[serde(default, skip_serializing_if = "Option::is_none")]
    repoint_from: Option<String>,
}

fn default_base_dir() -> PathBuf {
    home_base_dir()
}

/// `~/.skills-manager`, ignoring any configured relocation.
///
/// The library can be moved anywhere the user likes, but a few things must
/// stay where another program can find them without being told — the CLI
/// bridge an agent runs, above all. Those use this rather than [`base_dir`].
pub fn home_base_dir() -> PathBuf {
    if let Some(path) = HOME_DIR_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap()
        .clone()
    {
        return path.join(".skills-manager");
    }
    dirs::home_dir()
        .expect("Cannot determine home directory")
        .join(".skills-manager")
}

#[cfg(test)]
pub(crate) fn set_test_home_dir_override(path: Option<PathBuf>) {
    *HOME_DIR_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap() = path;
}

#[cfg(test)]
pub(crate) fn set_test_config_path_override(path: Option<PathBuf>) {
    *CONFIG_PATH_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap() = path;
}

fn config_file_path() -> PathBuf {
    #[cfg(test)]
    if let Some(path) = CONFIG_PATH_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap()
        .clone()
    {
        return path;
    }
    dirs::config_dir()
        .unwrap_or_else(default_base_dir)
        .join("skills-manager")
        .join(CONFIG_FILE_NAME)
}

/// Distinguishes "no config file" (normal fresh install) from "config file
/// exists but cannot be used" (must never be silently treated as a fresh
/// install — that is how a configured library turns into an empty default
/// one and users report "all my skills are gone", issue #228 review).
#[derive(Debug)]
enum ConfigState {
    Missing,
    Valid(RepoPathConfig),
    Invalid(String),
}

fn load_config_state_from(path: &Path) -> ConfigState {
    let raw = match fs::read_to_string(path) {
        Ok(raw) => raw,
        Err(err) if err.kind() == std::io::ErrorKind::NotFound => return ConfigState::Missing,
        Err(err) => {
            return ConfigState::Invalid(format!("cannot read {}: {err}", path.display()));
        }
    };
    match serde_json::from_str(&raw) {
        Ok(config) => ConfigState::Valid(config),
        Err(err) => ConfigState::Invalid(format!("corrupt JSON in {}: {err}", path.display())),
    }
}

fn load_config_state() -> ConfigState {
    load_config_state_from(&config_file_path())
}

fn load_config() -> RepoPathConfig {
    match load_config_state() {
        ConfigState::Valid(config) => config,
        ConfigState::Missing | ConfigState::Invalid(_) => RepoPathConfig::default(),
    }
}

fn save_config(config: &RepoPathConfig) -> Result<()> {
    let path = config_file_path();
    if let Some(parent) = path.parent() {
        fs::create_dir_all(parent)?;
    }
    fs::write(path, serde_json::to_vec_pretty(config)?)?;
    Ok(())
}

fn normalize_path(raw: &str) -> Result<PathBuf> {
    let trimmed = raw.trim();
    if trimmed.is_empty() {
        return Err(anyhow!("Path cannot be empty"));
    }

    let expanded = if trimmed == "~" {
        dirs::home_dir().ok_or_else(|| anyhow!("Cannot determine home directory"))?
    } else if trimmed.starts_with("~/") || trimmed.starts_with("~\\") {
        dirs::home_dir()
            .ok_or_else(|| anyhow!("Cannot determine home directory"))?
            .join(&trimmed[2..])
    } else {
        PathBuf::from(trimmed)
    };

    if !expanded.is_absolute() {
        return Err(anyhow!("Central repository path must be absolute"));
    }

    let mut normalized = PathBuf::new();
    for component in expanded.components() {
        match component {
            Component::CurDir => {}
            Component::ParentDir => {
                normalized.pop();
            }
            other => normalized.push(other.as_os_str()),
        }
    }
    Ok(normalized)
}

pub fn configured_base_dir() -> Option<PathBuf> {
    load_config()
        .repo_path
        .and_then(|path| normalize_path(&path).ok())
}

/// Where the user asked the library to live (takes effect at the next launch).
fn requested_base_from(config: &RepoPathConfig) -> PathBuf {
    config
        .repo_path
        .as_deref()
        .and_then(|path| normalize_path(path).ok())
        .unwrap_or_else(default_base_dir)
}

/// Where the library actually is: the source of a move that hasn't happened
/// yet, otherwise the requested location. Saving a new path therefore never
/// switches a running session — the move happens at the next launch.
fn live_base_from(config: &RepoPathConfig) -> PathBuf {
    if let Some(source) = config
        .pending_migration_from
        .as_deref()
        .and_then(|path| normalize_path(path).ok())
    {
        if source.is_dir() {
            return source;
        }
    }
    requested_base_from(config)
}

pub fn base_dir() -> PathBuf {
    if let Some(path) = BASE_DIR_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap()
        .clone()
    {
        return path;
    }

    live_base_from(&load_config())
}

/// The location a pending move will go to at the next launch, if any.
pub fn pending_base_dir() -> Option<PathBuf> {
    if base_dir_override_active() {
        return None;
    }
    let config = load_config();
    let requested = requested_base_from(&config);
    (live_base_from(&config) != requested).then_some(requested)
}

/// Whether an explicit runtime base-dir override is active (CLI `--skills-root`
/// / `--path`). Startup migration is skipped when it is — the caller chose a
/// specific library and the app's shared pending-migration marker doesn't apply.
fn base_dir_override_active() -> bool {
    BASE_DIR_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap_or_else(|e| e.into_inner())
        .is_some()
}

pub fn set_runtime_base_dir_override(path: Option<PathBuf>) {
    *BASE_DIR_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap() = path;
}

pub fn set_runtime_skills_dir_override(path: Option<PathBuf>) {
    *SKILLS_DIR_OVERRIDE
        .get_or_init(|| Mutex::new(None))
        .lock()
        .unwrap() = path;
}

#[cfg(test)]
pub(crate) fn set_test_base_dir_override(path: Option<PathBuf>) {
    
```

### Core Architecture Module: `src-tauri/src/core/cli_bridge.rs`
```
//! The copy of `skills-manager-cli` that agents are told to run.
//!
//! The CLI already ships inside the desktop bundle — Tauri packages every
//! `[[bin]]` of the crate — but nothing puts it anywhere an agent can find it.
//! On Linux the `.deb`/`.rpm` land it in `/usr/bin`, which is already on PATH;
//! on macOS it sits inside the `.app`, and on Windows inside the install
//! directory. Neither is on PATH, and putting it there is not ours to do:
//! `/usr/local/bin` needs an admin prompt, `~/.local/bin` is not on the default
//! macOS PATH at all, and Windows reserves symlink creation for administrators.
//!
//! So the app maintains its own copy at a fixed, predictable path instead, and
//! the `manage-skills` skill looks there first. A copy, not a symlink: an
//! AppImage is mounted at a temporary path, and a `.app` the user drags
//! elsewhere would leave a dangling link.
//!
//! ## Why the stamp file
//!
//! The copy can fail — on Windows the old binary may be running (an agent
//! mid-command) or held by a virus scanner, and then the rename cannot replace
//! it. A stale bridge is not merely out of date: before #363 the deploy path
//! deleted a user's unmanaged directory outright, so an old binary can be one
//! that destroys data a new one refuses to touch. The database's own
//! `user_version` gate does not catch this, because such a fix carries no
//! schema change.
//!
//! The stamp is therefore written last and removed first. Its presence means
//! "a copy of exactly this version completed and ran"; its absence means the
//! bridge must not be used, whether or not a binary is sitting there. It is a
//! small text file, so it can still be removed when the locked binary cannot.

use anyhow::{bail, Context, Result};
use std::path::{Path, PathBuf};
use std::process::Command;

use super::central_repo;

const BRIDGE_BIN_NAME: &str = if cfg!(windows) {
    "skills-manager-cli.exe"
} else {
    "skills-manager-cli"
};

/// Where the bridge lives. Deliberately the home directory rather than
/// `central_repo::base_dir()`: the library can be relocated to anywhere the
/// user likes, and the skill has to be able to name this path without asking.
pub fn bridge_dir() -> PathBuf {
    central_repo::home_base_dir().join("bin")
}

/// Whether `name` is one of the files the bridge keeps in [`bridge_dir`].
pub(crate) fn is_bridge_file(name: &str) -> bool {
    name == BRIDGE_BIN_NAME || name == ".version" || name == format!(".{BRIDGE_BIN_NAME}.staged")
}

pub fn bridge_path() -> PathBuf {
    bridge_dir().join(BRIDGE_BIN_NAME)
}

fn stamp_path() -> PathBuf {
    bridge_dir().join(".version")
}

/// The CLI that shipped alongside the running app binary.
fn bundled_cli() -> Result<PathBuf> {
    let exe = std::env::current_exe().context("cannot locate the running executable")?;
    let dir = exe
        .parent()
        .context("the running executable has no parent directory")?;
    let candidate = dir.join(BRIDGE_BIN_NAME);
    if !candidate.is_file() {
        bail!(
            "this build does not ship {BRIDGE_BIN_NAME} next to the app binary ({})",
            dir.display()
        );
    }
    Ok(candidate)
}

/// An empty stamp counts as no stamp — that is how `invalidate_bridge` disables
/// a file it cannot delete. The skill's own check uses `-s` for the same reason.
fn read_stamp() -> Option<String> {
    std::fs::read_to_string(stamp_path())
        .ok()
        .map(|s| s.trim().to_string())
        .filter(|s| !s.is_empty())
}

/// Make the current bridge untrusted before touching the binary.
///
/// A stamp that survives a failed republish is the one way the whole scheme
/// breaks: the old binary and its old stamp agree with each other, so nothing
/// downstream can tell they are stale. Three fallbacks, cheapest first, each
/// enough on its own to satisfy "an unstamped or absent binary is never run":
///
/// 1. unlink the stamp — the normal path;
/// 2. truncate it — a file that cannot be removed but can still be written
///    (the reader treats an empty stamp as no stamp);
/// 3. remove the binary itself — on Windows a locked or read-only `.version`
///    can defeat both of the above while the executable beside it is still
///    removable, and no binary is as good as no stamp.
///
/// If none of them works, the publish is abandoned rather than run with a
/// stamp that lies.
fn invalidate_bridge() -> Result<()> {
    let stamp = stamp_path();
    match std::fs::remove_file(&stamp) {
        Ok(()) => return Ok(()),
        Err(e) if e.kind() == std::io::ErrorKind::NotFound => return Ok(()),
        Err(e) => log::warn!("cli bridge: could not remove {}: {e}", stamp.display()),
    }
    if std::fs::write(&stamp, b"").is_ok() {
        return Ok(());
    }
    log::warn!("cli bridge: could not truncate {}", stamp.display());
    let binary = bridge_path();
    match std::fs::remove_file(&binary) {
        Ok(()) => Ok(()),
        Err(e) if e.kind() == std::io::ErrorKind::NotFound => Ok(()),
        Err(e) => Err(anyhow::Error::new(e).context(format!(
            "cannot invalidate the published CLI: neither {} nor {} could be removed",
            stamp.display(),
            binary.display()
        ))),
    }
}

/// Build the command that runs the published CLI, without a console window.
///
/// The CLI is a console-subsystem binary and the app is not, so spawning it
/// plainly makes Windows open a console window for it — a black flash on the
/// first launch after every install (#413). Every other spawn in this crate
/// hides it the same way; a new one here has to as well.
fn cli_command(path: &Path) -> Command {
    #[allow(unused_mut)]
    let mut cmd = Command::new(path);
    #[cfg(target_os = "windows")]
    {
        use std::os::windows::process::CommandExt;
        cmd.creation_flags(0x08000000); // CREATE_NO_WINDOW
    }
    cmd
}

/// Run the freshly copied binary. A copy that cannot report its own version is
/// truncated, blocked, or built for another architecture — publishing it would
/// hand agents a binary that fails on first use.
fn verify(path: &Path, expected_version: &str) -> Result<()> {
    let output = cli_command(path)
        .arg("--version")
        .output()
        .with_context(|| format!("could not run {}", path.display()))?;
    if !output.status.success() {
        bail!("{} --version exited with {}", path.display(), output.status);
    }
    // Whole-token equality, not `contains`: 1.35.1 would otherwise accept a
    // binary reporting 1.35.10, and catching exactly that mismatch is the
    // reason this check exists.
    let reported = String::from_utf8_lossy(&output.stdout);
    let version = reported.split_whitespace().last().unwrap_or_default();
    if version != expected_version {
        bail!(
            "{} reports {:?}, expected version {expected_version}",
            path.display(),
            reported.trim()
        );
    }
    Ok(())
}

/// Publish the bundled CLI to the bridge path, replacing whatever is there.
///
/// Best-effort by contract: every failure leaves the stamp absent and is
/// logged, and the caller carries on. The app must start whether or not an
/// agent can drive it.
pub fn ensure_bridge(app_version: &str) {
    match ensure_bridge_inner(app_version) {
        Ok(path) => log::info!("cli bridge: ready at {}", path.display()),
        Err(e) => log::warn!("cli bridge: not available: {e:#}"),
    }
}

fn ensure_bridge_inner(app_version: &str) -> Result<PathBuf> {
    // Fast path: this version already published and still present. Checked
    // before anything is removed so an ordinary launch does not spend 15 MB of
    // copying, and so a running agent's binary is not disturbed for no reason.
    if read_stamp().as_deref() == Some(app_version) && bridge_path().is_file() {
        return Ok(bridge_path());
    }
    publish_from(&bundled_cli()?, app_version)
}

fn publish_from(source: &Path, app_version: &str) -> Result<PathBuf> {
    let target = bridge_path();

    // From here the bridge is not to be trusted until the new copy lands.
    invalidate_bridge()?;

    let dir = bridge_dir();
    std::fs::create_dir_all(&dir)
        .with_context(|| format!("could not create {}", dir.display()))?;

    // Copy beside the target so the rename stays on one filesystem.
    let staged = dir.join(format!(".{BRIDGE_BIN_NAME}.staged"));
    let _ = std::fs::remove_file(&staged);
    std::fs::copy(source, &staged)
        .with_context(|| format!("could not copy {} to {}", source.display(), staged.display()))?;

    #[cfg(unix)]
    {
        use std::os::unix::fs::PermissionsExt;
        std::fs::set_permissions(&staged, std::fs::Permissions::from_mode(0o755))
            .context("could not make the staged CLI executable")?;
    }

    if let Err(e) = verify(&staged, app_version) {
        let _ = std::fs::remove_file(&staged);
        return Err(e);
    }

    // On Windows this fails while the old binary is running or held open by a
    // scanner. That is the case the stamp exists for: the stale binary stays,
    // unusable, rather than being silently presented as current.
    rename_retrying_sharing_violation(&staged, &target)
        .with_context(|| format!("could not replace {} (it may be in use)", target.display()))?;

    std::fs::write(stamp_path(), app_version)
        .with_context(|| format!("could not write {}", stamp_path().display()))?;

    log::info!(
        "cli bridge: published {app_version} to {}",
        target.display()
    );
    Ok(target)
}

/// #487: right after `verify` ran the staged exe, Windows can still hold it
/// for a moment (scanners inspect a freshly executed binary), so the rename
/// fails with a sharing violation. Wait that out, ~2 s at most; any other
/// error, or a lock that outlasts it, is reported as before.
fn rename_retrying_sharing_violation(from: &Path, to: &Path) -> std::io::Result<()> {
    const ERROR_SHARING_VIOLATION: i32 = 32;
    let mut attempts = 0;
    loop {
      
```

### Core Architecture Module: `src-tauri/src/core/content_hash.rs`
```
use anyhow::{Context, Result};
use sha2::{Digest, Sha256};
use std::borrow::Cow;
use std::path::{Path, PathBuf};
use walkdir::WalkDir;

const IGNORED: &[&str] = &[".git", ".DS_Store", "Thumbs.db", ".gitignore", "__pycache__"];

/// True for names excluded from a skill's content scope: the exact-match
/// [`IGNORED`] entries plus compiled-Python artifacts (`*.pyc`). These are
/// regenerated whenever a skill's Python scripts run, so without excluding
/// them a copy-mode deployment would read as permanently "changed" against
/// the library the first time the skill is used.
fn is_ignored(name: &str) -> bool {
    IGNORED.contains(&name) || name.ends_with(".pyc")
}

/// Dependency installs (`npm install`, a Python venv) inside a skill. They stay
/// in the content hash — a directory that holds them is not interchangeable
/// with one that doesn't, and repairs that replace a directory on hash
/// equality must keep seeing the difference. Only the update-check tiebreaker
/// ([`hash_directory_eol_insensitive`]) looks past them (#502). The cost is
/// that an edit to a file a skill keeps under a directory with one of these
/// names goes unnoticed by that tiebreaker — nobody authors skill files there.
const DEPENDENCY_DIRS: &[&str] = &["node_modules", ".venv", "venv"];

/// One file in a skill's canonical "content scope" — the set of files that
/// both [`hash_directory`] and the source-diff command operate on. Sharing
/// this enumeration keeps the update badge and the diff from ever
/// disagreeing about which files count.
pub struct ContentEntry {
    /// Path relative to the scanned directory, in the same lossy form the
    /// hash consumes (keeps the hashed byte stream stable).
    pub relative_path: String,
    pub path: PathBuf,
    /// `mode & 0o111` on unix when metadata is readable, else `None`.
    /// Always `None` on non-unix. `None` means "not folded into the hash".
    pub exec_bits: Option<u32>,
    /// Modification time in ms since the Unix epoch, captured during the walk
    /// so callers don't need a second `metadata()` syscall (or a separate
    /// recursive walk) just to learn when the content last changed.
    pub modified_ms: Option<i64>,
    /// Size and change times from the same metadata, for [`stamp_entries`].
    /// `None` when the walk could not read them.
    stat: Option<FileStat>,
}

/// What a stamp records about one file instead of reading it.
#[derive(Clone, Copy)]
struct FileStat {
    len: u64,
    modified_ns: u128,
    /// The inode change time on unix, which no tool can set back the way it
    /// can the modification time. Zero elsewhere.
    changed_ns: i128,
}

fn file_stat(meta: &std::fs::Metadata) -> Option<FileStat> {
    let modified_ns = meta
        .modified()
        .ok()?
        .duration_since(std::time::UNIX_EPOCH)
        .ok()?
        .as_nanos();
    #[cfg(unix)]
    let changed_ns = {
        use std::os::unix::fs::MetadataExt;
        i128::from(meta.ctime()) * 1_000_000_000 + i128::from(meta.ctime_nsec())
    };
    #[cfg(not(unix))]
    let changed_ns = 0;
    Some(FileStat {
        len: meta.len(),
        modified_ns,
        changed_ns,
    })
}

impl ContentEntry {
    pub fn is_executable(&self) -> bool {
        self.exec_bits.map_or(false, |bits| bits != 0)
    }
}

#[cfg(unix)]
fn exec_bits_of(path: &Path) -> Option<u32> {
    use std::os::unix::fs::PermissionsExt;
    path.metadata().ok().map(|m| m.permissions().mode() & 0o111)
}

#[cfg(not(unix))]
fn exec_bits_of(_path: &Path) -> Option<u32> {
    None
}

/// Enumerate the files that make up a skill's content, sorted by path and
/// filtered by the shared ignore-list. Single source of truth for "what is
/// skill content"; hashing and diffing both build on it.
///
/// Traversal errors are dropped, so an unreadable subdirectory reads as absent.
/// Callers that must not mistake "could not look" for "not there" want
/// [`list_content_files_strict`] instead.
pub fn list_content_files(dir: &Path) -> Vec<ContentEntry> {
    // The lossy walk cannot fail: every error is skipped below.
    walk_content_files(dir, false, false).unwrap_or_default()
}

/// [`list_content_files`] over the same content scope, but a directory that
/// cannot be traversed is an error rather than an empty one.
pub fn list_content_files_strict(dir: &Path) -> Result<Vec<ContentEntry>> {
    walk_content_files(dir, true, false)
}

fn walk_content_files(dir: &Path, strict: bool, skip_deps: bool) -> Result<Vec<ContentEntry>> {
    let mut entries = Vec::new();
    for result in WalkDir::new(dir).into_iter().filter_entry(|e| {
        let name = e.file_name().to_string_lossy();
        !is_ignored(&name)
            && !(skip_deps
                && e.depth() > 0
                && e.file_type().is_dir()
                && DEPENDENCY_DIRS.contains(&name.as_ref()))
    }) {
        match result {
            Ok(entry) if entry.file_type().is_file() => entries.push(entry),
            Ok(_) => {}
            Err(err) if strict => {
                return Err(
                    anyhow::Error::new(err).context(format!("failed to walk {}", dir.display()))
                );
            }
            Err(_) => {}
        }
    }

    entries.sort_by(|a, b| a.path().cmp(b.path()));

    let mapped = entries
        .into_iter()
        .map(|entry| {
            let relative_path = entry
                .path()
                .strip_prefix(dir)
                .unwrap_or(entry.path())
                .to_string_lossy()
                .into_owned();
            // Normalize Windows separators to `/` so the hashed byte
            // stream is identical across platforms — otherwise Windows
            // feeds `sub\c.md` into the hash and disagrees with every
            // other OS about the same content. Windows-only because `\`
            // is a legal filename character on unix.
            #[cfg(windows)]
            let relative_path = relative_path.replace('\\', "/");
            let exec_bits = exec_bits_of(entry.path());
            // Reuse WalkDir's already-fetched metadata for the mtime: no extra
            // stat, and no separate recursive walk to answer "last modified?".
            let metadata = entry.metadata().ok();
            let modified_ms = metadata
                .as_ref()
                .and_then(|m| m.modified().ok())
                .and_then(|t| t.duration_since(std::time::UNIX_EPOCH).ok())
                .map(|d| d.as_millis() as i64);
            let stat = metadata.as_ref().and_then(file_stat);
            ContentEntry {
                relative_path,
                path: entry.into_path(),
                exec_bits,
                modified_ms,
                stat,
            }
        })
        .collect();
    Ok(mapped)
}

/// Hash a prepared content-file list. Split out from [`hash_directory`] so a
/// caller that already walked the tree (via [`list_content_files`]) can hash
/// and inspect the same entries without walking again (#248).
pub fn hash_entries(entries: &[ContentEntry]) -> String {
    hash_entries_reading(entries, false).expect("a lossy hash skips unreadable files")
}

#[cfg(test)]
thread_local! {
    /// Files [`hash_entries_reading`] opened on this thread, so a test can tell
    /// a reused hash from one that was read again and then discarded.
    pub(crate) static FILES_READ: std::cell::Cell<usize> = const { std::cell::Cell::new(0) };
}

/// The byte stream of [`hash_entries`]. With `strict`, a file that cannot be
/// read is an error instead of hashing as if it were empty.
fn hash_entries_reading(entries: &[ContentEntry], strict: bool) -> Result<String> {
    let mut hasher = Sha256::new();
    for entry in entries {
        hasher.update(entry.relative_path.as_bytes());
        #[cfg(test)]
        FILES_READ.with(|count| count.set(count.get() + 1));
        match std::fs::read(&entry.path) {
            Ok(content) => hasher.update(&content),
            Err(err) if strict => {
                return Err(anyhow::Error::new(err)
                    .context(format!("failed to read {}", entry.path.display())));
            }
            Err(_) => {}
        }
        // Include executable bit so permission-only changes are detected.
        #[cfg(unix)]
        if let Some(bits) = entry.exec_bits {
            hasher.update(&bits.to_le_bytes());
        }
    }
    Ok(hex::encode(hasher.finalize()))
}

/// A cheap fingerprint of the files [`hash_entries`] would read: their paths,
/// sizes, modification times and exec bits, plus the change time on unix — no
/// content. `None` when any file's metadata was unreadable.
///
/// It stands in for the content only as far as timestamps do, the same bet
/// git's index and rsync make: a rewrite that keeps both the size and the
/// modification time (a tool that restores mtimes) reads as unchanged. On
/// unix the change time still moves then; on Windows it is not available.
/// Timestamps are only as fine as the filesystem keeps them: on FAT or HFS+
/// (seconds) a same-size write within that tick of the scan can also slip by.
fn stamp_entries(entries: &[ContentEntry]) -> Option<String> {
    let mut hasher = Sha256::new();
    for entry in entries {
        let stat = entry.stat?;
        let path = entry.relative_path.as_bytes();
        hasher.update((path.len() as u64).to_le_bytes());
        hasher.update(path);
        hasher.update(stat.len.to_le_bytes());
        hasher.update(stat.modified_ns.to_le_bytes());
        hasher.update(stat.changed_ns.to_le_bytes());
        hasher.update(entry.exec_bits.unwrap_or(0).to_le_bytes());
    }
    Some(hex::encode(hasher.finalize()))
}

/// [`hash_directory`]'s result, and the stamp it may be cached under.
pub struct StampedHash {
    pub hash: String,
    /// Set only for a fresh hash whose every file was read, under a stamp that
    /// did not move while it was read: a cache must never pair one state's
    /// stamp with another state's hash, or every later lookup repeats 
```

### Core Architecture Module: `src-tauri/src/core/crypto.rs`
```
use aes_gcm::{
    aead::{Aead, KeyInit},
    Aes256Gcm, Key, Nonce,
};
use anyhow::{Context, Result};
use std::path::Path;

pub const ENC_PREFIX: &str = "enc:v1:";

/// Load an existing 32-byte key from `path`, or generate and persist a new one.
///
/// If the file exists but has an unexpected size, returns an error instead of
/// silently regenerating — regenerating would make all previously encrypted
/// values permanently undecryptable.
pub fn load_or_create_key(path: &Path) -> Result<[u8; 32]> {
    if path.exists() {
        let bytes = std::fs::read(path).context("Failed to read secret key file")?;
        anyhow::ensure!(
            bytes.len() == 32,
            "Secret key file '{}' is corrupted ({} bytes, expected 32). \
             Delete it manually to regenerate, but note that existing encrypted values will be lost.",
            path.display(),
            bytes.len()
        );
        let mut key = [0u8; 32];
        key.copy_from_slice(&bytes);
        return Ok(key);
    }

    let mut key = [0u8; 32];
    use rand::RngCore;
    rand::thread_rng().fill_bytes(&mut key);
    std::fs::write(path, key).context("Failed to write secret key file")?;
    set_owner_readonly(path);
    Ok(key)
}

/// On Unix, restrict the key file to owner-only access (0600).
#[cfg(unix)]
fn set_owner_readonly(path: &Path) {
    use std::os::unix::fs::PermissionsExt;
    let _ = std::fs::set_permissions(path, std::fs::Permissions::from_mode(0o600));
}

#[cfg(not(unix))]
fn set_owner_readonly(_path: &Path) {}

/// Encrypt `plaintext` with AES-256-GCM and return an `enc:v1:<hex>` string.
pub fn encrypt(key: &[u8; 32], plaintext: &str) -> Result<String> {
    let cipher = Aes256Gcm::new(Key::<Aes256Gcm>::from_slice(key));

    let mut nonce_bytes = [0u8; 12];
    use rand::RngCore;
    rand::thread_rng().fill_bytes(&mut nonce_bytes);
    let nonce = Nonce::from_slice(&nonce_bytes);

    let ciphertext = cipher
        .encrypt(nonce, plaintext.as_bytes())
        .map_err(|_| anyhow::anyhow!("Encryption failed"))?;

    // Store as hex(nonce || ciphertext) so the result is printable ASCII.
    let mut combined = nonce_bytes.to_vec();
    combined.extend_from_slice(&ciphertext);
    Ok(format!("{}{}", ENC_PREFIX, hex::encode(&combined)))
}

/// Decrypt an `enc:v1:<hex>` string.  Returns an error if the value is not
/// a recognised encrypted blob (callers can detect plaintext via `is_encrypted`).
pub fn decrypt(key: &[u8; 32], value: &str) -> Result<String> {
    let hex_str = value
        .strip_prefix(ENC_PREFIX)
        .ok_or_else(|| anyhow::anyhow!("Value is not an encrypted blob"))?;

    let combined = hex::decode(hex_str).context("Invalid hex in encrypted value")?;
    if combined.len() < 12 {
        anyhow::bail!("Encrypted value is too short to contain a nonce");
    }

    let (nonce_bytes, ciphertext) = combined.split_at(12);
    let cipher = Aes256Gcm::new(Key::<Aes256Gcm>::from_slice(key));
    let nonce = Nonce::from_slice(nonce_bytes);

    let plaintext = cipher
        .decrypt(nonce, ciphertext)
        .map_err(|_| anyhow::anyhow!("Decryption failed — key mismatch or data corrupted"))?;

    String::from_utf8(plaintext).context("Decrypted bytes are not valid UTF-8")
}

/// Returns true if `value` looks like it was produced by `encrypt()`.
pub fn is_encrypted(value: &str) -> bool {
    value.starts_with(ENC_PREFIX)
}

#[cfg(test)]
mod tests {
    use super::*;

    fn test_key() -> [u8; 32] {
        [0x42u8; 32]
    }

    #[test]
    fn round_trip() {
        let key = test_key();
        let plaintext = "https://ghp_secret@github.com/user/repo.git";
        let encrypted = encrypt(&key, plaintext).unwrap();
        assert!(is_encrypted(&encrypted));
        assert_ne!(encrypted, plaintext);
        let decrypted = decrypt(&key, &encrypted).unwrap();
        assert_eq!(decrypted, plaintext);
    }

    #[test]
    fn different_nonces_each_time() {
        let key = test_key();
        let a = encrypt(&key, "same").unwrap();
        let b = encrypt(&key, "same").unwrap();
        // Nonces are random, so ciphertexts must differ even for the same plaintext.
        assert_ne!(a, b);
    }

    #[test]
    fn wrong_key_fails() {
        let key_a = test_key();
        let key_b = [0x99u8; 32];
        let encrypted = encrypt(&key_a, "secret").unwrap();
        assert!(decrypt(&key_b, &encrypted).is_err());
    }

    #[test]
    fn is_encrypted_detects_prefix() {
        assert!(is_encrypted("enc:v1:deadbeef"));
        assert!(!is_encrypted("https://user:pass@host"));
        assert!(!is_encrypted(""));
    }

    #[test]
    fn load_or_create_key_creates_and_reloads() {
        let tmp = tempfile::tempdir().unwrap();
        let path = tmp.path().join(".secret.key");

        let key1 = load_or_create_key(&path).unwrap();
        assert!(path.exists());

        let key2 = load_or_create_key(&path).unwrap();
        assert_eq!(key1, key2);
    }

    #[test]
    fn corrupted_key_file_returns_error() {
        let tmp = tempfile::tempdir().unwrap();
        let path = tmp.path().join(".secret.key");
        // Write a file with wrong length.
        std::fs::write(&path, b"too-short").unwrap();
        let err = load_or_create_key(&path).unwrap_err();
        assert!(err.to_string().contains("corrupted"));
    }

    #[cfg(unix)]
    #[test]
    fn key_file_has_owner_only_permissions() {
        use std::os::unix::fs::PermissionsExt;
        let tmp = tempfile::tempdir().unwrap();
        let path = tmp.path().join(".secret.key");
        load_or_create_key(&path).unwrap();
        let mode = std::fs::metadata(&path).unwrap().permissions().mode();
        assert_eq!(mode & 0o777, 0o600);
    }
}

```

### Core Architecture Module: `src-tauri/src/core/error.rs`
```
use serde::Serialize;
use std::fmt;

/// Structured error type for Tauri commands.
///
/// Serialized as `{"kind": "Database", "message": "..."}` so the frontend
/// can branch on `kind` while still showing a human-readable `message`.
///
/// `details` carries machine-readable specifics for the few kinds where the
/// caller has to do more than print the message. It is omitted from the wire
/// format when absent, so every existing consumer is unaffected.
#[derive(Debug, Serialize)]
pub struct AppError {
    pub kind: ErrorKind,
    pub message: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub details: Option<ErrorDetails>,
}

/// The paths a deployment refused to write, because they belong to someone
/// else (#363). Nothing at them was touched. Carried only by
/// `ErrorKind::TargetConflict`, which is what says how to read them. The ways
/// out are in the message, and per command in the CLI's `--help`.
#[derive(Debug, Serialize)]
pub struct ErrorDetails {
    pub conflicts: Vec<TargetConflictDetail>,
}

#[derive(Debug, Serialize)]
pub struct TargetConflictDetail {
    pub path: String,
    pub reason: String,
}

#[derive(Debug, PartialEq, Serialize)]
#[serde(rename_all = "snake_case")]
pub enum ErrorKind {
    Database,
    Io,
    Network,
    Git,
    NotFound,
    InvalidInput,
    Cancelled,
    Internal,
    /// A write was refused because the target is not ours to replace. Always
    /// carries `ErrorDetails::TargetConflict`.
    TargetConflict,
}

impl fmt::Display for AppError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        write!(f, "{}", self.message)
    }
}

impl AppError {
    pub fn not_found(msg: impl Into<String>) -> Self {
        Self {
            kind: ErrorKind::NotFound,
            message: msg.into(),
            details: None,
        }
    }

    pub fn invalid_input(msg: impl Into<String>) -> Self {
        Self {
            kind: ErrorKind::InvalidInput,
            message: msg.into(),
            details: None,
        }
    }

    #[allow(dead_code)]
    pub fn cancelled(msg: impl Into<String>) -> Self {
        Self {
            kind: ErrorKind::Cancelled,
            message: msg.into(),
            details: None,
        }
    }

    /// Convert an `anyhow::Error` originating from database operations.
    pub fn db(e: impl fmt::Display) -> Self {
        Self {
            kind: ErrorKind::Database,
            message: e.to_string(),
            details: None,
        }
    }

    /// Convert an `anyhow::Error` originating from git operations.
    pub fn git(e: impl fmt::Display) -> Self {
        Self {
            kind: ErrorKind::Git,
            message: e.to_string(),
            details: None,
        }
    }

    /// Classify a git operation error into cancellation, network, or generic git error.
    pub fn classify_git_error(e: impl fmt::Display) -> Self {
        let message = e.to_string();
        let lower = message.to_ascii_lowercase();
        if lower.contains("cancelled") || lower.contains("canceled") {
            Self {
                kind: ErrorKind::Cancelled,
                message,
                details: None,
            }
        } else if lower.contains("connection refused")
            || lower.contains("could not resolve host")
            || lower.contains("failed to connect")
            || lower.contains("connection timed out")
            || lower.contains("network is unreachable")
        {
            Self {
                kind: ErrorKind::Network,
                message,
                details: None,
            }
        } else {
            Self {
                kind: ErrorKind::Git,
                message,
                details: None,
            }
        }
    }

    /// Convert an `anyhow::Error` originating from network operations.
    pub fn network(e: impl fmt::Display) -> Self {
        Self {
            kind: ErrorKind::Network,
            message: e.to_string(),
            details: None,
        }
    }

    /// Convert an `anyhow::Error` originating from IO operations.
    pub fn io(e: impl fmt::Display) -> Self {
        Self {
            kind: ErrorKind::Io,
            message: e.to_string(),
            details: None,
        }
    }

    /// A deployment refusal, with the paths that stopped it. Callers that
    /// drive this programmatically (the CLI, and the frontend toast) need the
    /// paths, not a sentence containing them.
    pub fn target_conflict(
        message: impl Into<String>,
        conflicts: Vec<TargetConflictDetail>,
    ) -> Self {
        Self {
            kind: ErrorKind::TargetConflict,
            message: message.into(),
            details: Some(ErrorDetails { conflicts }),
        }
    }

    pub fn internal(e: impl fmt::Display) -> Self {
        Self {
            kind: ErrorKind::Internal,
            message: e.to_string(),
            details: None,
        }
    }
}

impl std::error::Error for AppError {}

impl From<std::io::Error> for AppError {
    fn from(e: std::io::Error) -> Self {
        Self {
            kind: ErrorKind::Io,
            message: e.to_string(),
            details: None,
        }
    }
}

impl From<tokio::task::JoinError> for AppError {
    fn from(e: tokio::task::JoinError) -> Self {
        Self {
            kind: ErrorKind::Internal,
            message: e.to_string(),
            details: None,
        }
    }
}

impl From<tauri::Error> for AppError {
    fn from(e: tauri::Error) -> Self {
        Self {
            kind: ErrorKind::Internal,
            message: e.to_string(),
            details: None,
        }
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn classify_git_error_detects_cancelled() {
        let err = AppError::classify_git_error("Installation cancelled by user");
        assert!(matches!(err.kind, ErrorKind::Cancelled));
    }

    #[test]
    fn classify_git_error_detects_canceled_american_spelling() {
        let err = AppError::classify_git_error("Operation was canceled");
        assert!(matches!(err.kind, ErrorKind::Cancelled));
    }

    #[test]
    fn classify_git_error_regular_git_error() {
        let err = AppError::classify_git_error("Failed to push to remote");
        assert!(matches!(err.kind, ErrorKind::Git));
    }

    #[test]
    fn classify_git_error_case_insensitive() {
        let err = AppError::classify_git_error("CANCELLED by system");
        assert!(matches!(err.kind, ErrorKind::Cancelled));
    }

    #[test]
    fn classify_git_error_detects_connection_refused() {
        let err = AppError::classify_git_error("fatal: unable to access 'https://gitea.example.com/user/repo.git/': Failed to connect to gitea.example.com port 443: Connection refused");
        assert!(matches!(err.kind, ErrorKind::Network));
    }

    #[test]
    fn classify_git_error_detects_could_not_resolve_host() {
        let err = AppError::classify_git_error(
            "fatal: unable to access: Could not resolve host: example.com",
        );
        assert!(matches!(err.kind, ErrorKind::Network));
    }

    #[test]
    fn constructors_set_correct_kinds() {
        assert!(matches!(AppError::not_found("x").kind, ErrorKind::NotFound));
        assert!(matches!(
            AppError::invalid_input("x").kind,
            ErrorKind::InvalidInput
        ));
        assert!(matches!(
            AppError::cancelled("x").kind,
            ErrorKind::Cancelled
        ));
        assert!(matches!(AppError::db("x").kind, ErrorKind::Database));
        assert!(matches!(AppError::git("x").kind, ErrorKind::Git));
        assert!(matches!(AppError::network("x").kind, ErrorKind::Network));
        assert!(matches!(AppError::io("x").kind, ErrorKind::Io));
        assert!(matches!(AppError::internal("x").kind, ErrorKind::Internal));
    }

    #[test]
    fn display_shows_message() {
        let err = AppError::not_found("Skill not found");
        assert_eq!(format!("{}", err), "Skill not found");
    }

    #[test]
    fn serializes_to_json_with_kind_and_message() {
        let err = AppError::not_found("missing");
        let json = serde_json::to_value(&err).unwrap();
        assert_eq!(json["kind"], "not_found");
        assert_eq!(json["message"], "missing");
    }

    #[test]
    fn error_kind_serializes_snake_case() {
        let err = AppError::invalid_input("bad");
        let json = serde_json::to_value(&err).unwrap();
        assert_eq!(json["kind"], "invalid_input");
    }

    #[test]
    fn from_io_error() {
        let io_err = std::io::Error::new(std::io::ErrorKind::NotFound, "file gone");
        let app_err: AppError = io_err.into();
        assert!(matches!(app_err.kind, ErrorKind::Io));
        assert!(app_err.message.contains("file gone"));
    }
}

```

### Core Architecture Module: `src-tauri/src/core/file_manager.rs`
```
//! Showing a path in the operating system's file manager.
//!
//! The three-way platform split lives here once. It already existed in three
//! places (the tray, the Settings button, and the log-export reveal), and a
//! fourth copy — for a project's folder — is how they drift apart.
//!
//! Command construction is pure so the branches can be asserted in tests
//! without launching a file manager on the machine running them.

use std::ffi::OsString;
use std::path::Path;
use std::process::{Command, ExitStatus};

/// What to do with the path.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum FileManagerAction {
    /// Show the directory's contents.
    OpenDir,
    /// Show the directory that contains this entry, with the entry selected.
    ///
    /// Not the same as `OpenDir` on a directory: it answers "where does this
    /// live?" rather than "what is in it?".
    RevealItem,
}

/// The program and arguments for an action, without running anything.
///
/// Arguments are returned unquoted. `Command` escapes them for the platform,
/// and pre-quoting would leave the quotes inside the path. They stay `OsString`
/// so a path that is not valid UTF-8 reaches the file manager byte for byte.
pub fn file_manager_command(path: &Path, action: FileManagerAction) -> (String, Vec<OsString>) {
    let shown = path.as_os_str().to_owned();

    if cfg!(target_os = "macos") {
        match action {
            FileManagerAction::OpenDir => ("open".into(), vec![shown]),
            FileManagerAction::RevealItem => ("open".into(), vec!["-R".into(), shown]),
        }
    } else if cfg!(target_os = "windows") {
        match action {
            FileManagerAction::OpenDir => ("explorer".into(), vec![shown]),
            // explorer takes the selection as one argument, path included.
            FileManagerAction::RevealItem => {
                let mut select = OsString::from("/select,");
                select.push(shown);
                ("explorer".into(), vec![select])
            }
        }
    } else {
        match action {
            FileManagerAction::OpenDir => ("xdg-open".into(), vec![shown]),
            // xdg-open cannot select an entry, so the containing directory is
            // the closest thing to revealing one. A path with no parent is its
            // own location.
            FileManagerAction::RevealItem => {
                let target = path.parent().unwrap_or(path).as_os_str().to_owned();
                ("xdg-open".into(), vec![target])
            }
        }
    }
}

/// Run the action.
///
/// Returns the exit status rather than judging it, because callers disagree on
/// what a failure means: a button reports it to the user, a tray item logs it,
/// and the reveal after an export ignores it. Windows `explorer.exe` exits
/// non-zero even on success, so callers on that platform must not test it.
///
/// Deliberately not covered by tests: running it would launch a file manager on
/// the machine running them.
pub fn run(path: &Path, action: FileManagerAction) -> std::io::Result<ExitStatus> {
    let (program, args) = file_manager_command(path, action);
    let mut command = Command::new(program);
    // xdg-open and the file manager it starts are host programs: in the
    // AppImage they must not load the bundled libraries (#708).
    super::host_process::use_host_libraries(&mut command);

    #[cfg(target_os = "windows")]
    {
        use std::os::windows::process::CommandExt;
        // CREATE_NO_WINDOW: explorer would otherwise flash a console window.
        command.creation_flags(0x08000000);
    }

    command.args(args).status()
}

/// Whether a file manager's exit status means the open failed.
///
/// Windows `explorer.exe` exits non-zero even on success, so its status is
/// never a failure; every other platform reports one with a non-zero status.
/// Uses `cfg!` the way the command builder does, so the branch compiles (and is
/// testable) on every platform.
pub fn exit_is_failure(success: bool) -> bool {
    if cfg!(target_os = "windows") {
        let _ = success;
        false
    } else {
        !success
    }
}

/// Show a directory's contents in the file manager.
pub fn open_dir(path: &Path) -> std::io::Result<ExitStatus> {
    run(path, FileManagerAction::OpenDir)
}

/// Show an entry in its containing directory, selected where the platform can.
pub fn reveal_item(path: &Path) -> std::io::Result<ExitStatus> {
    run(path, FileManagerAction::RevealItem)
}

#[cfg(test)]
mod tests {
    use super::*;

    /// A path with spaces and non-ASCII characters must leave here as one
    /// unquoted argument: quoting is `Command`'s job, and doing it here would
    /// put the quotes in the path.
    #[test]
    fn opening_a_directory_passes_the_path_as_one_unquoted_argument() {
        let (program, args) = file_manager_command(
            Path::new("/tmp/My Projects/技能库"),
            FileManagerAction::OpenDir,
        );

        assert_eq!(args, vec![OsString::from("/tmp/My Projects/技能库")]);
        assert_eq!(
            program,
            if cfg!(target_os = "macos") {
                "open"
            } else if cfg!(target_os = "windows") {
                "explorer"
            } else {
                "xdg-open"
            }
        );
    }

    #[test]
    fn revealing_targets_the_entry_not_its_contents() {
        let path = Path::new("/tmp/My Projects/技能库");
        let (program, args) = file_manager_command(path, FileManagerAction::RevealItem);

        if cfg!(target_os = "macos") {
            assert_eq!(program, "open");
            // -R must precede the path, or `open` reads it as a file to launch.
            assert_eq!(
                args,
                vec![OsString::from("-R"), OsString::from("/tmp/My Projects/技能库")]
            );
        } else if cfg!(target_os = "windows") {
            assert_eq!(program, "explorer");
            // explorer wants the path inside the single /select argument.
            assert_eq!(args, vec![OsString::from("/select,/tmp/My Projects/技能库")]);
        } else {
            assert_eq!(program, "xdg-open");
            // No selection concept, so the containing directory is opened.
            assert_eq!(args, vec![OsString::from("/tmp/My Projects")]);
        }
    }

    #[test]
    fn no_platform_produces_an_empty_argument() {
        // A path with no parent must still yield something runnable.
        let (_, args) = file_manager_command(Path::new("/"), FileManagerAction::RevealItem);

        assert!(!args.is_empty());
        assert!(args.iter().all(|arg| !arg.is_empty()), "{args:?}");
    }

    /// Linux paths are bytes, not text. Rendering one through `display()` would
    /// swap an invalid byte for U+FFFD and open a different (missing) path.
    #[cfg(unix)]
    #[test]
    fn a_non_utf8_path_reaches_the_file_manager_unchanged() {
        use std::os::unix::ffi::OsStrExt;

        let raw = std::ffi::OsStr::from_bytes(b"/tmp/caf\xe9");
        let (_, args) = file_manager_command(Path::new(raw), FileManagerAction::OpenDir);

        assert_eq!(args.last().map(|arg| arg.as_bytes()), Some(raw.as_bytes()));
    }

    /// A clean exit is never a failure; a non-zero one is, except on Windows
    /// where `explorer.exe` reports success with a non-zero code.
    #[test]
    fn a_nonzero_exit_is_a_failure_except_on_windows() {
        assert!(!exit_is_failure(true));
        assert_eq!(exit_is_failure(false), !cfg!(target_os = "windows"));
    }
}

```

### Core Architecture Module: `src-tauri/src/core/file_watcher.rs`
```
use std::collections::HashSet;
use std::path::{Path, PathBuf};
use std::sync::{Arc, Mutex, OnceLock};
use std::time::{Duration, Instant};

use notify::{Config, Event, RecommendedWatcher, RecursiveMode, Watcher};
use tauri::Emitter;

use super::{central_repo, skill_store::SkillStore, tool_adapters};

const APP_FS_CHANGED_EVENT: &str = "app-files-changed";
const WATCH_RESCAN_INTERVAL: Duration = Duration::from_secs(3);
const WATCH_EMIT_DEBOUNCE: Duration = Duration::from_millis(500);

/// How long a single app-initiated write suppresses watcher emits. Covers a
/// batch of back-to-back `sync_skill`/`remove_target` calls plus the latency
/// before the OS delivers their events. Kept short so a genuine external edit
/// made moments after a sync is still surfaced by the next event or rescan.
const SELF_WRITE_MUTE: Duration = Duration::from_millis(1200);

/// Paths the app is currently writing to, plus the monotonic-ms deadline
/// (relative to [`EPOCH`]) until which their watcher echoes are suppressed
/// (#248: the app's own sync writes echoed back as `app-files-changed`,
/// forcing a redundant full `refreshAppData` - and historically refresh
/// storms). Path-scoped so a genuine external edit landing inside the window
/// is still surfaced (deferred) instead of silently dropped. A monotonic base
/// avoids wall-clock jumps breaking the window.
static MUTE_STATE: OnceLock<Mutex<MuteState>> = OnceLock::new();
static EPOCH: OnceLock<Instant> = OnceLock::new();

#[derive(Default)]
struct MuteState {
    deadline_ms: u64,
    roots: Vec<PathBuf>,
}

fn mute_state() -> &'static Mutex<MuteState> {
    MUTE_STATE.get_or_init(|| Mutex::new(MuteState::default()))
}

fn now_ms() -> u64 {
    EPOCH.get_or_init(Instant::now).elapsed().as_millis() as u64
}

/// Pure predicate split out so the mute window is unit-testable without touching
/// the process-global clock or state.
fn muted_at(now_ms: u64, suppress_until_ms: u64) -> bool {
    now_ms < suppress_until_ms
}

#[derive(Debug, PartialEq, Eq, Clone, Copy)]
enum MuteVerdict {
    /// Outside any mute window.
    Live,
    /// Inside the window and every event path is under a dir the app itself
    /// just wrote: the echo the mute exists to swallow.
    SelfWrite,
    /// Inside the window but touching paths the app did NOT write (or a
    /// path-less rescan): someone else changed something while we were noisy.
    Foreign,
}

/// Pure classification split out for unit tests. `event_paths` empty means
/// "no path information" (watch-set rescan) — treated as Foreign so it defers
/// rather than vanishes.
fn classify_mute(
    now_ms: u64,
    deadline_ms: u64,
    roots: &[PathBuf],
    event_paths: &[PathBuf],
) -> MuteVerdict {
    if !muted_at(now_ms, deadline_ms) {
        return MuteVerdict::Live;
    }
    if !event_paths.is_empty()
        && event_paths
            .iter()
            .all(|path| roots.iter().any(|root| path.starts_with(root)))
    {
        MuteVerdict::SelfWrite
    } else {
        MuteVerdict::Foreign
    }
}

fn classify_event_paths(event_paths: &[PathBuf]) -> MuteVerdict {
    let state = mute_state().lock().unwrap();
    classify_mute(now_ms(), state.deadline_ms, &state.roots, event_paths)
}

#[derive(Debug, PartialEq, Eq, Clone, Copy)]
enum EmitAction {
    /// Forward the change to the frontend now.
    Emit,
    /// A real change arrived during the self-write mute: remember it and emit
    /// once the window closes. Dropping it outright would leave the UI stale
    /// when a user/external edit lands within the mute window (the whole point
    /// of the mute is to hide OUR writes, not theirs).
    Defer,
    /// Too soon after the last emit for another one. The tray still refreshes:
    /// it has its own debounce, which ends after the last change of a burst.
    Coalesce,
    /// Nothing to forward (irrelevant event, or our own write echo).
    Skip,
}

/// Pure routing for one observed change, split out for unit tests. `relevant`
/// = the event/rescan actually warrants a refresh; `debounced` = an emit fired
/// less than the debounce ago.
fn decide_emit(relevant: bool, mute: MuteVerdict, debounced: bool) -> EmitAction {
    if !relevant {
        return EmitAction::Skip;
    }
    match mute {
        // The frontend already refreshed after the user action that caused
        // our write; its echo is pure redundant work (#248).
        MuteVerdict::SelfWrite => EmitAction::Skip,
        MuteVerdict::Foreign => EmitAction::Defer,
        MuteVerdict::Live => {
            if debounced {
                EmitAction::Coalesce
            } else {
                EmitAction::Emit
            }
        }
    }
}

/// Suppress the watcher echo of an app write under `target` for
/// [`SELF_WRITE_MUTE`]. The frontend already refreshes after the user action
/// that triggered the write, so echoing it back is pure redundant work.
/// Extends (never shrinks) an in-flight window and accumulates the batch's
/// roots, so a burst of writes keeps its own echoes quiet until it settles;
/// once the window expires the root list resets. Only paths under a recorded
/// root are treated as self-writes — anything else observed during the window
/// is deferred, not dropped. A no-op when no watcher is running (e.g. the
/// CLI), since nothing reads the state.
pub fn mute_self_writes(target: &Path) {
    let now = now_ms();
    let mut state = mute_state().lock().unwrap();
    if !muted_at(now, state.deadline_ms) {
        state.roots.clear();
    }
    state.deadline_ms = state
        .deadline_ms
        .max(now.saturating_add(SELF_WRITE_MUTE.as_millis() as u64));
    if !state.roots.iter().any(|root| target.starts_with(root)) {
        state.roots.push(target.to_path_buf());
    }
}

fn self_write_muted() -> bool {
    muted_at(now_ms(), mute_state().lock().unwrap().deadline_ms)
}

fn collect_watch_paths(store: &SkillStore) -> Vec<PathBuf> {
    let mut paths = vec![central_repo::skills_dir(), central_repo::scenarios_dir()];

    for adapter in tool_adapters::all_tool_adapters(store) {
        paths.push(adapter.skills_dir());
        paths.extend(adapter.all_scan_dirs());
    }

    if let Ok(projects) = store.get_all_projects() {
        let adapters = tool_adapters::all_tool_adapters(store);
        let mut seen_dirs = std::collections::HashSet::new();
        for project in projects {
            if project.workspace_type == "linked" {
                let skills_dir = PathBuf::from(&project.path);
                paths.push(skills_dir);
                if let Some(disabled_path) = project.disabled_path {
                    let disabled_dir = PathBuf::from(disabled_path);
                    paths.push(disabled_dir);
                }
                continue;
            }

            let project_path = PathBuf::from(&project.path);
            seen_dirs.clear();
            for adapter in &adapters {
                let project_dir = adapter.project_relative_skills_dir();
                if project_dir.is_empty() {
                    continue;
                }
                if !seen_dirs.insert(project_dir.to_string()) {
                    continue;
                }
                let skills_dir = project_path.join(project_dir);
                let disabled_dir = project_path.join(format!("{}-disabled", project_dir));
                // Only watch dirs that actually have skills inside. Watching the parent
                // or empty leaf dirs would hold OS handles (Windows ReadDirectoryChangesW)
                // and prevent users from deleting the agent-config folder (e.g. .codex)
                // after they remove all skills from it. Newly-populated dirs are picked
                // up by the polling rescan within WATCH_RESCAN_INTERVAL.
                if dir_has_entries(&skills_dir) {
                    paths.push(skills_dir);
                }
                if dir_has_entries(&disabled_dir) {
                    paths.push(disabled_dir);
                }
            }
        }
    }

    paths.sort();
    paths.dedup();
    paths
}

fn watch_target(path: &Path) -> Option<PathBuf> {
    if path.exists() {
        Some(path.to_path_buf())
    } else {
        None
    }
}

fn dir_has_entries(path: &Path) -> bool {
    std::fs::read_dir(path)
        .map(|mut iter| iter.next().is_some())
        .unwrap_or(false)
}

fn sync_watch_set(
    watcher: &mut RecommendedWatcher,
    watched: &mut HashSet<PathBuf>,
    store: &SkillStore,
) -> bool {
    let desired: HashSet<PathBuf> = collect_watch_paths(store)
        .into_iter()
        .filter_map(|path| watch_target(&path))
        .collect();
    let mut changed = false;

    for stale in watched.difference(&desired).cloned().collect::<Vec<_>>() {
        if let Err(err) = watcher.unwatch(&stale) {
            log::debug!("Failed to unwatch {}: {err}", stale.display());
        }
        watched.remove(&stale);
        changed = true;
    }

    for path in desired {
        if watched.contains(&path) {
            continue;
        }
        match watcher.watch(&path, RecursiveMode::Recursive) {
            Ok(()) => {
                watched.insert(path);
                changed = true;
            }
            Err(err) => {
                log::debug!("Failed to watch {}: {err}", path.display());
            }
        }
    }

    changed
}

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

fn is_in_git_dir(path: &Path) -> bool {
    path.components()
        .any(|c| c.as_os_str() == std::ffi::OsStr::new(".git"))
}

/// Whether the event touches the central repository's working tree (th
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #757** (2026-12-22): **[Bug] auto backup 不创建 sm-v-* 快照标签，导致「备份历史」不显示新记录且「再次备份」无效果**
  *Symptoms*: ## What happened? / 发生了什么？  当 `auto backup` 自动提交并推送改动（例如更新 Preset、新增/更新 Skill）时，**不会创建 `sm-v-YYYYMMDD-HHMMSS-<sha>` 快照标签**。  这会导致以下界面与交互割裂： 1. 备份页底部的 **「备份历史」** 只筛选带 `sm-v-*` 标签的提交，因此不会显示 `auto backup` 提交，列表仍停留在更早的手动备份记录上。 2. 顶部状态卡片显示 **「已备份」**，但副文案同时显示 **「最近可见快照：暂无快照。」**，容易误以为备份没有成功。 3. 此时点击 **「再次备份」**，由于自动备份已经把改动提交推送走了、工作区是干净的（`audit_log` 中为 `committed=false merged=false pushed=false`），也不会给当前 `HEAD` 补打 `sm-v-*` 快照标签。  ### 复现步骤 1. 开启自动备份并连接 Git 远端（SSH `main` 分支）。 2. 更新 Preset 或新增/更新一个 Skill，等待 `auto backup` 自动执行 `commit + push`。 3. 打开「备份」页面查看「备份历史」，并点击「再次备份」。 4. 远端 `main` 已有新的 `auto backup` 提交（无 `sm-v-*` 标签），但「备份历史」无新记录且「再次备份」不会生成新快照标签。  ### 期望行为 / 改进建议 以下任一方案均可消除该困惑： 1. 点击 **「再次备份」** 时，如果当前 `HEAD` 尚无 `sm-v-*` 标签，补打快照标签并推送。 2. 或让 **`auto backup`** 也按策略/配置生成 `sm-v-*` 快照标签。 3. 或在 **「备份历史」** 中同时展示未打标签的 `auto backup` 提交，并优化「最近可见快照：暂无快照。」提示文案。  ## Diagnostics / 诊断信息  - App version: `1.46.0` - OS: Windows - Central repo path: `~/.skills-manager/skills` - Backup remote: SSH (`main` branch) - 关键现象：`git tag -l` 仅包含手动备份创建的 `sm-v-*` 标签；`audit_log` 中手动点击「再次备份」记录为 `committed=false merged=false pushed=false`。  ## Full logs (optional) / 完整日志（可选）  以下是摘录与本问题相关的 `git_backup` / `auto_backup` 日志对比：  **手动备份（会创建并推送 `sm-v-*` 快照标签）：** ```text 2026-12-12T18:24:00.749+08:00 INFO  [app_lib::core::git_backup] git commit: committed staged changes 2026-12-12T18:24:07.892+08:00 INFO  [app_lib::core::git_backup] git snapshot: created tag sm-v-20261212-102407-843c057 2026-12-12T18:24:07.984+08:00 INFO  [app
  **Post-Mortem & Fix Analysis**:
  > Fixed in #758 by @SanzarRehman, and part of the next release. When everything is already pushed, **Back Up Again** now adds an entry to the backup history instead of doing nothing.  Thanks for the report!  ---  已由 #758 修复，随下个版本发布：内容都已推送时，点「再次备份」也会在备份历史里留下一条记录。感谢反馈！ 

- **Issue #730** (2026-12-09): **运行崩溃**
  *Symptoms*: ## What happened? / 发生了什么？  <!-- A short description and steps to reproduce, if possible. Screenshots are welcome. 简单描述问题，如能给出复现步骤更好。可以附截图。 -->   ## Diagnostics / 诊断信息  <!-- In Skills Manager → Settings → About, click "Report Issue". It copies app version, OS, central repo path, AND a recent log excerpt to the clipboard. Paste it here (Ctrl+V / Cmd+V).  打开 Skills Manager → 设置 → 关于，点「报告问题」按钮， 应用会自动复制版本号、系统信息、中央仓库路径和最近日志摘要到剪贴板，直接粘贴到这里即可。 -->   ## Full logs (optional) / 完整日志（可选）  <!-- For complex issues, click "Export Logs" in Settings → About. A zip will be saved to your Downloads folder — drag it into this issue's attachment area.  对于复杂问题，请点「导出日志」按钮，应用会在下载文件夹生成 zip 文件， 直接把 zip 拖到本 issue 的附件区即可。 -->   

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

### Incident Patch 1: `ae9670b3` (2026-12-22)
**Commit Message**: fix(backup): manual backup tags a HEAD that auto backup already pushed (#758)

* fix(backup): manual backup tags a HEAD that auto backup already pushed

Automatic backup commits and pushes without a snapshot tag (§3.4). After
such a round the working tree is clean and HEAD is level with the remote,
so a manual "Back up again" found nothing to push and stopped before
tagging: the backup history showed no new entry.

When the sync has nothing to push but HEAD carries no snapshot tag, tag
it and push the tag.

Fixes #757

* fix(sync): refuse to undeploy an agent's edited copy unless told to delete it (#759)

Undeploys the user asks for refuse a copy that holds content not in the library and change nothing; the app offers "Delete anyway", the CLI exits with TARGET_CONFLICT and gains --force (Agent interface change). Automatic removals keep an edited copy and drop its record. Also fixes undeploy deleting the skill from the library when the agent folder had been linked into it.

* fix(backup): untag HEAD again when the snapshot tag push fails

Otherwise the next no-change sync sees a tagged HEAD, skips it and never
pushes the tag.

* feat: stop replaying the active preset (#761)

* feat:

**File**: `src-tauri/src/commands/git_backup.rs` (modified, +184/-2)
```diff
@@ -607,17 +607,29 @@ fn run_sync_blocking(
         let status = git_backup::get_status(skills_dir)?;
         let needs_push =
             committed || status.ahead > 0 || status.upstream_health == "no_upstream";
-        if !needs_push {
+        // Automatic backup (§3.4) commits and pushes without a snapshot tag, so
+        // HEAD can already be on the remote with no entry in the backup
+        // history. A manual backup marks it as one (#757).
+        let only_tag = !needs_push
+            && status.upstream_health == "healthy"
+            && status.current_snapshot_tag.is_none();
+        if !needs_push && !only_tag {
             break;
         }
         // Reuses an existing tag on HEAD, so retries don't mint duplicates.
-        snapshot_tag = Some(git_backup::create_snapshot_tag_unlocked(skills_dir)?);
+        let tag = git_backup::create_snapshot_tag_unlocked(skills_dir)?;
         match git_backup::push_unlocked(skills_dir) {
             Ok(()) => {
+                snapshot_tag = Some(tag);
                 pushed = true;
                 break;
             }
             Err(e) => {
+                // With nothing else to push, a tag left on HEAD would make the
+                // next sync skip it as already backed up.
+                if only_tag {
+                    git_backup::delete_snapshot_tag_unlocked(skills_dir, &tag)?;
+                }
                 let msg = format!("{e:#}");
                 let rejected = msg.contains("non-fast-forward")
                     || msg.contains("fetch first")
@@ -1125,6 +1137,176 @@ mod tests {
         assert!(quiet.snapshot_tag.is_none());
     }
 
+    #[test]
+    fn sync_tags_a_head_that_auto_backup_already_pushed() {
+        let env = test_env();
+        let remote = env._tmp.path().join("remote.git");
+        git(
+            env._tmp.path(),
+            &[
+                "init",
+                "--bare",
+                "--initial-branch=main",
+                remote.to_str().unwrap(),
+            ],
+        );
+        crate::core::git_backup::init_repo_unlocked(&env.skills_dir, "Device A").unwrap();
+        crate::core::git_backup::set_remote_unlocked(&env.skills_dir, remote.to_str().unwrap())
+            .unwrap();
+        crate::core::git_backup::push_unlocked(&env.skills_dir).unwrap();
+        run_sync_blocking(&env.store, &env.skills_dir, "backup").unwrap();
+
+        // What an automatic backup round does: commit and push, no tag.
+        std::fs::write(env.skills_dir.join("auto.md"), "a").unwrap();
+        crate::core::git_backup::commit_all_unlocked(&env.skills_dir, "auto backup").unwrap();
+        crate::core::git_backup::push_unlocked(&env.skills_dir).unwrap();
+        let status = crate::core::git_backup::get_status(&env.skills_dir).unwrap();
+        assert_eq!(status.ahead, 0);
+        assert!(status.current_snapshot_tag.is_none());
+
+        // "Back up again" now marks that HEAD as a backup point and pushes it.
+        let outcome = run_sync_blocking(&env.store, &env.skills_dir, "backup").unwrap();
+        assert!(!outcome.committed);
+        assert!(outcome.pushed);
+        let tag = outcome.snapshot_tag.expect("HEAD must get a snapshot tag");
+        let status = crate::core::git_backup::get_status(&env.skills_dir).unwrap();
+        assert_eq!(status.current_snapshot_tag.as_deref(), Some(tag.as_str()));
+        let remote_tags = std::process::Command::new("git")
+            .arg("-C")
+            .arg(&remote)
+            .args(["tag", "--list", "sm-v-*"])
+            .output()
+            .unwrap();
+        assert!(String::from_utf8_lossy(&remote_tags.stdout).contains(&tag));
+
+        // Once HEAD carries a tag, a further sync stays a no-op.
+        let quiet = run_sync_blocking(&env.store, &env.skills_dir, "backup").unwrap();
+        assert!(!quiet.pushed);
+        assert!(quiet.snapshot_tag.is_none());
+    }
+
+    #[test]
+    fn sync_retries_a_snapshot_tag_whose_push_failed() {
+        let env = test_env();
+        let remote = env._tmp.path().join("remote.git");
+        git(
+            env._tmp.path(),
+            &[
+                "init",
+                "--bare",
+                "--initial-branch=main",
+                remote.to_str().unwrap(),
+            ],
+        );
+        crate::core::git_backup::init_repo_unlocked(&env.skills_dir, "Device A").unwrap();
+        crate::core::git_backup::set_remote_unlocked(&env.skills_dir, remote.to_str().unwrap())
+            .unwrap();
+        crate::core::git_backup::push_unlocked(&env.skills_dir).unwrap();
+        run_sync_blocking(&env.store, &env.skills_dir, "backup").unwrap();
+
+        // An automatic backup round leaves an untagged HEAD on the remote.
+        std::fs::write(env.skills_dir.join("auto.md"), "a").unwrap();
+        crate::core::git_backup::commit_all_unlocked(&env.skills_dir, "auto backup").unwrap();
+        crate::core::git_backup::push_unlocked(&env.skills_dir).unwrap();

```

**File**: `src-tauri/src/core/git_backup.rs` (modified, +5/-0)
```diff
@@ -802,6 +802,11 @@ pub(crate) fn create_snapshot_tag_unlocked(skills_dir: &Path) -> Result<String>
     Ok(tag)
 }
 
+/// Delete a local snapshot tag, such as one whose push failed.
+pub(crate) fn delete_snapshot_tag_unlocked(skills_dir: &Path, tag: &str) -> Result<()> {
+    run_git_checked(skills_dir, &["tag", "-d", tag])
+}
+
 /// List snapshot versions, newest first.
 pub fn list_snapshot_versions(
     skills_dir: &Path,
```

---

### Incident Patch 2: `66cec922` (2026-12-24)
**Commit Message**: fix(update): report edits the new version would overwrite (#256) (#506)

* fix(update): report edits the new version would overwrite (#256)

Compare the library copy with the installed revision and the new version, so
an update warns about files the user changed that it would write over.

- The installed revision is fetched by commit id before the repo lock, narrowed
  to the skill's subpath, and prepared like a library copy. When nothing moved
  upstream the update's own checkout is that revision. No revision, an
  unfetchable one, or a local source means removals only, as before.
- `removals::overwritten_paths` reports a file when the new version writes
  different content over it and it no longer matches the baseline. CRLF-only
  differences are not edits. A folder the new version replaces with a file is
  left to `removed_paths`.
- `PendingRemoval.kind` (`removed` | `overwritten`) is part of the approval
  token. The dialog and the CLI's `held_back_changes` carry it;
  `held_back_removals` keeps its format.
- The installed revision is stored in the synchronized metadata
  (`source.revision`), so it survives re-indexing after an edit and follows the
  files across devices. Metad

**File**: `src-tauri/src/bin/skills-manager-cli.rs` (modified, +73/-10)
```diff
@@ -233,18 +233,22 @@ enum SkillsCommand {
     /// what --all passes over. A skill that failed carries `error`, the exit
     /// code is 1, and the others stay updated.
     ///
-    /// An update replaces the skill's library directory. Files there that the
-    /// new version does not have would be lost, so such an update is held
-    /// back: `refreshed: false` with `held_back_removals` listing them.
-    /// Nothing changed and retrying does not help. Show the user the paths;
-    /// only the desktop app can go ahead. A library file the user edited and
-    /// the new version also has is overwritten without a word.
+    /// An update replaces the skill's library directory. When that would lose
+    /// files there, it is held back: `refreshed: false`, the paths in
+    /// `held_back_removals`, and in `held_back_changes` the `kind` of each:
+    /// `removed` (the new version does not have it) or `overwritten` (the user
+    /// edited it and the new version also has it). Nothing changed and retrying
+    /// does not help. Show the user the paths; only the desktop app can go
+    /// ahead. Edits are found by fetching the installed version. When that is
+    /// not possible, or the skill came from a local folder, they are
+    /// overwritten without a word.
     ///
     /// Agents' copies are refreshed too, except edited ones: `kept_copies`
     /// lists those, still on the old version. To replace one, let the user
     /// save their edits first, then `skills undeploy --force` and deploy again.
     ///
-    /// `held_back_removals` and `kept_copies` are omitted when empty.
+    /// `held_back_removals`, `held_back_changes` and `kept_copies` are omitted
+    /// when empty.
     Update {
         /// Skill ids, names, directory names or library paths. All of them
         /// are looked up before any is updated
@@ -915,6 +919,11 @@ struct InstallReport {
     not_deployed_to: Vec<String>,
 }
 
+/// The legacy `held_back_removals` string for one held-back change.
+fn describe_pending_removal(p: &cmd::PendingRemoval) -> String {
+    format!("library: {}", p.path)
+}
+
 #[derive(Debug, Serialize)]
 struct UpdateReport {
     update_status: String,
@@ -927,12 +936,16 @@ struct UpdateReport {
     /// website snapshot) instead of failing on it, as `skills check` does.
     skipped: bool,
     /// Present when the update was held back because it would have removed
-    /// these paths (#256). Nothing changed, and the CLI offers no way to
+    /// these paths, or overwritten the user's edits to them (#256). Nothing changed, and the CLI offers no way to
     /// accept: approving means seeing the list, which needs a person, so it
     /// only exists in the app. A bare `refreshed: false` would read as
     /// "already up to date".
     #[serde(skip_serializing_if = "Vec::is_empty", default)]
     held_back_removals: Vec<String>,
+    /// Structured companion to `held_back_removals`: the same paths, each with
+    /// whether it would be removed or overwritten.
+    #[serde(skip_serializing_if = "Vec::is_empty", default)]
+    held_back_changes: Vec<cmd::PendingRemoval>,
     /// Present when the library was updated but these agent copies were not:
     /// they were edited, and an update never overwrites that.
     #[serde(skip_serializing_if = "Vec::is_empty", default)]
@@ -2581,6 +2594,7 @@ fn run_update(
                 error: None,
                 skipped: true,
                 held_back_removals: Vec::new(),
+                held_back_changes: Vec::new(),
                 kept_copies: Vec::new(),
             });
             continue;
@@ -2599,8 +2613,9 @@ fn run_update(
                         held_back_removals: r
                             .pending_removals
                             .iter()
-                            .map(|p| format!("library: {}", p.path))
+                            .map(describe_pending_removal)
                             .collect(),
+                        held_back_changes: r.pending_removals,
                         kept_copies: r.kept_copies,
                     },
                     Err(e) => UpdateReport {
@@ -2612,6 +2627,7 @@ fn run_update(
                         error: Some(e.message.clone()),
                         skipped: false,
                         held_back_removals: Vec::new(),
+                        held_back_changes: Vec::new(),
                         kept_copies: Vec::new(),
                     },
                 }
@@ -2628,8 +2644,9 @@ fn run_update(
                     held_back_removals: r
                         .pending_removals
                         .iter()
-                        .map(|p| format!("library: {}", p.path))
+                        .map(describe_pending_removal)
                         .collect(),
+                    held_back_changes: r.pending_removals,
                     kept_copies: r.kept_copies,
                 },
                 Err(e) => UpdateReport {
@@ -2641,6 +2658,7 @@ fn run
```

**File**: `src-tauri/src/commands/skills.rs` (modified, +403/-16)
```diff
@@ -63,10 +63,31 @@ pub struct ReimportSkillResult {
     pub kept_copies: Vec<String>,
 }
 
-/// A path in the library directory about to be removed.
+/// A path in the library directory the replacement would take away.
 #[derive(Debug, Clone, Serialize)]
 pub struct PendingRemoval {
     pub path: String,
+    pub kind: PendingRemovalKind,
+}
+
+/// How a replacement takes a path away.
+#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize)]
+#[serde(rename_all = "snake_case")]
+pub enum PendingRemovalKind {
+    /// The new version does not have it. See [`crate::core::removals::removed_paths`].
+    Removed,
+    /// The user changed it and the new version writes over it. See
+    /// [`crate::core::removals::overwritten_paths`].
+    Overwritten,
+}
+
+impl PendingRemovalKind {
+    fn as_str(self) -> &'static str {
+        match self {
+            Self::Removed => "removed",
+            Self::Overwritten => "overwritten",
+        }
+    }
 }
 
 enum UpdateOutcome {
@@ -89,16 +110,38 @@ enum UpdateOutcome {
 /// Compared against the *staged* tree rather than the source it came from: the
 /// installer drops `.git` and every symlink, so anything else would report a
 /// path as surviving that the swap goes on to remove.
+///
+/// `baseline` is the installed revision's files, prepared as the installer
+/// prepares a library copy (see [`InstalledBaseline`]). With it, files the user
+/// changed that the new version writes over are reported too; without one —
+/// a local source has no upstream revision, and a revision may not be
+/// fetchable — only removals are.
 pub(crate) fn pending_removals_for(
     skill: &SkillRecord,
     staged: &Path,
+    baseline: Option<&Path>,
 ) -> Result<Vec<PendingRemoval>, AppError> {
-    let paths = crate::core::removals::removed_paths(Path::new(&skill.central_path), staged)
-        .map_err(AppError::io)?;
-    Ok(paths
+    let library = Path::new(&skill.central_path);
+    let mut pending: Vec<PendingRemoval> = crate::core::removals::removed_paths(library, staged)
+        .map_err(AppError::io)?
         .into_iter()
-        .map(|path| PendingRemoval { path })
-        .collect())
+        .map(|path| PendingRemoval {
+            path,
+            kind: PendingRemovalKind::Removed,
+        })
+        .collect();
+    if let Some(baseline) = baseline {
+        pending.extend(
+            crate::core::removals::overwritten_paths(library, baseline, staged)
+                .map_err(AppError::io)?
+                .into_iter()
+                .map(|path| PendingRemoval {
+                    path,
+                    kind: PendingRemovalKind::Overwritten,
+                }),
+        );
+    }
+    Ok(pending)
 }
 
 /// The agents whose copy of `skill` nobody has edited, so an update may rewrite
@@ -161,15 +204,135 @@ fn copies_on_disk(targets: &[SkillTargetRecord]) -> Vec<String> {
     paths.into_iter().cloned().collect()
 }
 
+/// The installed revision of a git-sourced skill, as a fixed reference for
+/// telling the user's edits from upstream's changes (#256).
+///
+/// It cannot be the library itself, nor its recorded `content_hash`: both follow
+/// whatever is on disk, and the hash is rewritten from disk on every re-index.
+/// The upstream files at `source_revision` do not drift.
+///
+/// Prepared by the installer, so it has exactly the shape a library copy of
+/// that revision had. Both directories are removed on drop.
+struct InstalledBaseline {
+    checkout: Option<PathBuf>,
+    prepared: PathBuf,
+}
+
+impl InstalledBaseline {
+    fn path(&self) -> &Path {
+        &self.prepared
+    }
+}
+
+impl Drop for InstalledBaseline {
+    fn drop(&mut self) {
+        let _ = remove_path_if_exists(&self.prepared);
+        if let Some(checkout) = &self.checkout {
+            git_fetcher::cleanup_temp(checkout);
+        }
+    }
+}
+
+/// Build the [`InstalledBaseline`] for an update, or `None` when there is none
+/// to be had: the skill predates recorded revisions, or the revision cannot be
+/// fetched (rewritten history, a server that will not serve a commit by id).
+/// The update then checks for removals alone, as it did before baselines
+/// existed — it is never blocked on one.
+///
+/// `checkout` and `checkout_skill_dir` are the update's own checkout at
+/// `remote_revision`. When nothing has moved upstream they already are the
+/// installed revision, and no fetch is needed.
+///
+/// Errs only on cancellation, which belongs to the whole update.
+fn installed_baseline(
+    skill: &SkillRecord,
+    git_source: &GitSkillSource,
+    checkout_skill_dir: &Path,
+    remote_revision: &str,
+    proxy_url: Option<&str>,
+    cancel: Option<&Arc<AtomicBool>>,
+) -> Result<Option<InstalledBaseline>, AppError> {
+    let Some(installed_revision) = skill.source_revision.as_deref() else {
+        return Ok(None);
+    };
+
+    let fetched = if installed_revision == remote_revision {
+        None
+    } else {
+        match git_fetcher
```

**File**: `src-tauri/src/core/auto_backup.rs` (modified, +1/-0)
```diff
@@ -627,6 +627,7 @@ mod tests {
                     ref_: None,
                     subpath: None,
                     branch: None,
+                    revision: None,
                 },
             };
             std::fs::write(
```

**File**: `src-tauri/src/core/content_hash.rs` (modified, +6/-0)
```diff
@@ -352,6 +352,12 @@ pub(crate) fn fold_crlf(content: &[u8]) -> Cow<'_, [u8]> {
     Cow::Owned(folded)
 }
 
+/// Whether two files hold the same content once CRLF is folded to LF in text —
+/// the per-file comparison [`hash_entries_eol_insensitive`] makes over a tree.
+pub fn same_content_eol_insensitive(a: &[u8], b: &[u8]) -> bool {
+    a == b || fold_crlf(a) == fold_crlf(b)
+}
+
 /// Hash the same content scope as [`hash_entries`], with CRLF folded to LF in
 /// text files.
 ///
```

**File**: `src-tauri/src/core/git_fetcher.rs` (modified, +280/-2)
```diff
@@ -1309,8 +1309,6 @@ pub fn compare_subtrees(
     installed: &HashSet<(String, String)>,
     proxy_url: Option<&str>,
 ) -> Result<SubtreeComparison> {
-    // Revisions reach the command line, so only full object ids get there.
-    let is_object_id = |rev: &str| rev.len() == 40 && rev.bytes().all(|b| b.is_ascii_hexdigit());
     let pairs: Vec<&(String, String)> = installed
         .iter()
         .filter(|(rev, subpath)| rev != head && is_object_id(rev) && !subpath.is_empty())
@@ -1414,6 +1412,121 @@ pub fn checkout_revision(repo_dir: &Path, revision: &str) -> Result<()> {
     Ok(())
 }
 
+/// Revisions reach the git command line, where anything but a full object id
+/// could be read as an option.
+fn is_object_id(rev: &str) -> bool {
+    rev.len() == 40 && rev.bytes().all(|b| b.is_ascii_hexdigit())
+}
+
+/// Check out one exact commit of `url` into a fresh temporary directory.
+///
+/// For reading a revision other than the one an install or update checkout is
+/// at: every clone here is `--depth 1` at a branch tip, so an earlier commit is
+/// never already present. This fetches the commit by id — which a server must be
+/// willing to serve (GitHub is; a server may refuse an id no ref points at) —
+/// narrowed to `subpath` the way [`clone_repo_ref_scoped`] narrows, and falling
+/// back to the whole tree when the narrow fetch is unavailable.
+///
+/// The result is detached from its promisor like every other checkout handed
+/// out of this module. Callers clean it up with [`cleanup_temp`].
+pub fn checkout_commit_scoped(
+    url: &str,
+    revision: &str,
+    subpath: Option<&str>,
+    cancel: Option<&Arc<AtomicBool>>,
+    proxy_url: Option<&str>,
+) -> Result<PathBuf> {
+    // It may come from synchronized metadata.
+    if !is_object_id(revision) {
+        bail!("not a commit id: {revision:?}");
+    }
+    narrow_then_whole(sparse_pattern(subpath), |sparse| {
+        fetch_commit_into_temp(url, revision, sparse, cancel, proxy_url)
+    })
+}
+
+/// Tries `fetch` narrowed to `sparse`, and on any failure but a cancellation
+/// once more for the whole tree. A cancelled fetch must not be followed by a
+/// second one: the user asked for the whole operation to stop.
+fn narrow_then_whole(
+    sparse: Option<String>,
+    mut fetch: impl FnMut(Option<&str>) -> Result<PathBuf>,
+) -> Result<PathBuf> {
+    if let Some(sparse) = sparse {
+        match fetch(Some(&sparse)) {
+            Ok(dir) => return Ok(dir),
+            Err(e) if is_cancellation(&e) => return Err(e),
+            Err(e) => {
+                log::info!("narrow fetch of '{sparse}' unavailable, using the whole tree: {e}");
+            }
+        }
+    }
+    fetch(None)
+}
+
+fn fetch_commit_into_temp(
+    url: &str,
+    revision: &str,
+    sparse: Option<&str>,
+    cancel: Option<&Arc<AtomicBool>>,
+    proxy_url: Option<&str>,
+) -> Result<PathBuf> {
+    let dir = std::env::temp_dir().join(format!("{CLONE_TEMP_PREFIX}{}", uuid::Uuid::new_v4()));
+    let result = (|| -> Result<()> {
+        std::fs::create_dir_all(&dir)?;
+        let quiet = None;
+        run_git_watched_at(&dir, &["init", "--quiet"], None, cancel, &quiet)?;
+        run_git_watched_at(&dir, &["remote", "add", "origin", url], None, cancel, &quiet)?;
+        if let Some(sparse) = sparse {
+            // Registered before the fetch, so the checkout below may fetch the
+            // blobs it writes — and only those.
+            run_git_watched_at(&dir, &["config", "remote.origin.promisor", "true"], None, cancel, &quiet)?;
+            run_git_watched_at(
+                &dir,
+                &["config", "remote.origin.partialclonefilter", "blob:none"],
+                None,
+                cancel,
+                &quiet,
+            )?;
+            run_git_watched_at(
+                &dir,
+                &["fetch", "--depth", "1", "--filter=blob:none", "origin", revision],
+                proxy_url,
+                cancel,
+                &quiet,
+            )?;
+            run_git_watched_at(
+                &dir,
+                &["sparse-checkout", "set", "--cone", sparse],
+                proxy_url,
+                cancel,
+                &quiet,
+            )?;
+        } else {
+            run_git_watched_at(
+                &dir,
+                &["fetch", "--depth", "1", "origin", revision],
+                proxy_url,
+                cancel,
+                &quiet,
+            )?;
+        }
+        run_git_watched_at(&dir, &["checkout", "--detach", "FETCH_HEAD"], proxy_url, cancel, &quiet)?;
+        if let Some(sparse) = sparse {
+            if !sparse_checkout_holds_a_skill(&dir, sparse) {
+                bail!("'{sparse}' is not a skill directory at {revision} of {url}");
+            }
+        }
+        Ok(())
+    })();
+    if let Err(e) = result {
+        let _ = std::fs::remove_dir_all(&dir);
+        return Err(e);
+    }
+    detach_from_promisor(&dir);
+    Ok(dir)
+}
+
 /// The s
```

**File**: `src-tauri/src/core/merge/decision.rs` (modified, +57/-7)
```diff
@@ -8,10 +8,11 @@
 //! same plan (§10 convergence).
 
 use anyhow::{Result, bail};
+use git2::Oid;
 use std::collections::{BTreeMap, BTreeSet};
 
 use super::snapshot::{FileEntry, SkillObj, Snapshot, attrs_eq, skill_identical};
-use crate::core::sync_metadata::{SkillMetaFile, path_key};
+use crate::core::sync_metadata::{SkillMetaFile, SourceMeta, path_key};
 
 #[derive(Debug, Clone, Copy, PartialEq, Eq)]
 pub enum Side {
@@ -82,10 +83,15 @@ pub fn decide(input: &DecisionInput) -> Result<MergePlan> {
         };
         match snap.skills.get(id) {
             Some(obj) => {
+                let mut meta = obj.meta.clone();
+                // Either device may have pinned its own side of the same skill.
+                if let (Some(o), Some(t)) = (input.ours.skills.get(id), input.theirs.skills.get(id)) {
+                    meta.source.revision = merged_revision(obj.content, &obj.meta.source, [o, t]);
+                }
                 plan.skills.insert(
                     id.clone(),
                     PlannedSkill {
-                        meta: obj.meta.clone(),
+                        meta,
                         content: obj.content,
                         renamed_for_collision: false,
                         changed_from_theirs: *side == Side::Theirs,
@@ -129,7 +135,9 @@ pub fn decide(input: &DecisionInput) -> Result<MergePlan> {
             }
             (None, Some(o), Some(t)) => {
                 if skill_identical(o, t) {
-                    plan.skills.insert(id.clone(), planned(o, false));
+                    let mut skill = planned(o, false);
+                    skill.meta.source.revision = merged_revision(o.content, &o.meta.source, [o, t]);
+                    plan.skills.insert(id.clone(), skill);
                 } else {
                     // 双新增分叉 → true conflict, keep ours.
                     plan.skills.insert(id.clone(), planned(o, false));
@@ -260,6 +268,22 @@ fn only_separators_normalized(b: &SkillMetaFile, x: &SkillMetaFile) -> bool {
     attrs_eq(&normalized, x)
 }
 
+/// The installed revision of a merged skill: that of a side holding both the
+/// merged content and the merged source, since it is only true of those. With
+/// two such sides either will do, as the skill is the same at both revisions;
+/// the larger is taken so that every device picks the same one.
+fn merged_revision(
+    content: Option<Oid>,
+    source: &SourceMeta,
+    sides: [&SkillObj; 2],
+) -> Option<String> {
+    sides
+        .into_iter()
+        .filter(|s| s.content == content && s.meta.source.same_origin(source))
+        .filter_map(|s| s.meta.source.revision.clone())
+        .max()
+}
+
 /// Component-level merge (§3): content / path / attrs each decide
 /// independently; any per-component two-sided divergence conflicts the whole
 /// skill.
@@ -293,11 +317,11 @@ fn merge_components(b: &SkillObj, o: &SkillObj, t: &SkillObj) -> ComponentOutcom
             if attrs_eq(&o.meta, &t.meta) {
                 Some((o.meta.clone(), false))
             } else if only_separators_normalized(&b.meta, &o.meta)
-                && t.meta.source == b.meta.source
+                && t.meta.source.same_origin(&b.meta.source)
             {
                 Some((SkillMetaFile { source: o.meta.source.clone(), ..t.meta.clone() }, true))
             } else if only_separators_normalized(&b.meta, &t.meta)
-                && o.meta.source == b.meta.source
+                && o.meta.source.same_origin(&b.meta.source)
             {
                 Some((SkillMetaFile { source: t.meta.source.clone(), ..o.meta.clone() }, true))
             } else {
@@ -318,7 +342,10 @@ fn merge_components(b: &SkillObj, o: &SkillObj, t: &SkillObj) -> ComponentOutcom
                 path_key: path_key(path),
                 enabled: attrs_src.enabled,
                 tags: attrs_src.tags.clone(),
-                source: attrs_src.source.clone(),
+                source: SourceMeta {
+                    revision: merged_revision(*content, &attrs_src.source, [o, t]),
+                    ..attrs_src.source.clone()
+                },
             };
             let from_theirs = c_t || p_t || a_t;
             ComponentOutcome::Merged {
@@ -511,7 +538,6 @@ fn suffixed_path(path: &str, n: u32) -> String {
 #[cfg(test)]
 mod tests {
     use super::*;
-    use crate::core::sync_metadata::SourceMeta;
 
     fn oid(n: u8) -> git2::Oid {
         git2::Oid::from_str(&format!("{:040x}", n)).unwrap()
@@ -533,6 +559,7 @@ mod tests {
                     ref_: None,
                     subpath: None,
                     branch: None,
+                    revision: None,
                 },
             },
             content: Some(oid(content)),
@@ -583,6 +610,7 @@ mod tests {
             ref_: Some("https://example.com/r.git".to_string()),
             subpath: Some(subpath.to_string()),
             branch: None,
+            revision: None,
         };
         obj
     }
@@ -747,6 +775,28 @@ mod tes
```

**File**: `src-tauri/src/core/merge/integration_tests.rs` (modified, +116/-0)
```diff
@@ -114,6 +114,22 @@ impl Device {
         ).unwrap();
     }
 
+    /// Record a git source and the revision the library copy came from.
+    fn set_git_source(&self, id: &str, url: &str, revision: Option<&str>) {
+        let mut meta = self.meta_of(id).unwrap();
+        meta.source.source_type = "git".to_string();
+        meta.source.ref_ = Some(url.to_string());
+        meta.source.revision = revision.map(str::to_string);
+        std::fs::write(
+            self.skills.join(format!(".skills-manager/skills/{id}.json")),
+            sync_metadata::canonical_json_bytes(&meta).unwrap(),
+        ).unwrap();
+    }
+
+    fn revision_of(&self, id: &str) -> Option<String> {
+        self.meta_of(id).unwrap().source.revision
+    }
+
     fn activate(&self) {
         central_repo::set_test_base_dir_override(Some(self.base.clone()));
     }
@@ -139,6 +155,7 @@ impl Device {
                 ref_: None,
                 subpath: None,
                 branch: None,
+                revision: None,
             },
         };
         let meta_dir = self.skills.join(".skills-manager/skills");
@@ -1112,3 +1129,102 @@ fn ignored_file_in_the_way_blocks_with_guidance() {
         "precious local data"
     );
 }
+
+// ── installed revision (#256) ──
+
+const UPSTREAM: &str = "https://example.com/skills.git";
+
+/// A seeds one git skill installed at revision `r0`, pushes, B clones.
+fn seeded_git_pair(env: &Env) -> (Device, Device) {
+    let a = env.device_a();
+    a.write_skill("skill-1", "alpha", "base content");
+    a.set_git_source("skill-1", UPSTREAM, Some("r0"));
+    a.commit("seed");
+    a.push();
+    let b = env.device_b();
+    (a, b)
+}
+
+/// An update check moves the recorded revision forward whenever the repository
+/// has new commits, even if this skill did not change. Two devices checking at
+/// different times is not a conflict.
+#[test]
+fn devices_that_checked_at_different_times_do_not_conflict() {
+    let env = setup();
+    let (a, b) = seeded_git_pair(&env);
+    a.activate();
+    a.set_git_source("skill-1", UPSTREAM, Some("r1"));
+    a.commit("checked on A");
+    b.activate();
+    b.set_git_source("skill-1", UPSTREAM, Some("r2"));
+    b.commit("checked on B");
+    b.push();
+
+    let summary = a.pull();
+    assert!(summary.new_conflicts.is_empty(), "{summary:?}");
+    assert_eq!(a.revision_of("skill-1").as_deref(), Some("r2"));
+    a.push();
+    b.pull();
+    assert_eq!(a.tree_oid(), b.tree_oid());
+}
+
+/// Same for a skill one device deleted: the other device's check is not an edit
+/// that should hold the deletion back.
+#[test]
+fn a_check_on_one_device_does_not_block_a_deletion_on_the_other() {
+    let env = setup();
+    let (a, b) = seeded_git_pair(&env);
+    b.activate();
+    b.set_git_source("skill-1", UPSTREAM, Some("r2"));
+    b.commit("checked on B");
+    b.push();
+    a.activate();
+    a.remove_skill("skill-1", "alpha");
+    a.commit("delete");
+
+    let summary = a.pull();
+    assert!(summary.new_conflicts.is_empty(), "{summary:?}");
+    assert!(a.meta_of("skill-1").is_none());
+}
+
+/// The revision describes the files, so it comes from the side the files came
+/// from. Taking the other one would report upstream's changes as the user's.
+#[test]
+fn the_installed_revision_follows_the_content() {
+    let env = setup();
+    let (a, b) = seeded_git_pair(&env);
+    a.activate();
+    a.write_skill("skill-1", "alpha", "updated content");
+    a.set_git_source("skill-1", UPSTREAM, Some("r1"));
+    a.commit("update on A");
+    b.activate();
+    b.set_git_source("skill-1", UPSTREAM, Some("r2"));
+    b.commit("checked on B");
+    b.push();
+
+    let summary = a.pull();
+    assert!(summary.new_conflicts.is_empty(), "{summary:?}");
+    assert_eq!(a.skill_md("alpha"), "updated content");
+    assert_eq!(a.revision_of("skill-1").as_deref(), Some("r1"));
+}
+
+/// A device that switched the skill to another source must not get the old
+/// source's revision back from a device that only checked for updates.
+#[test]
+fn a_changed_source_does_not_inherit_the_old_source_revision() {
+    let env = setup();
+    let (a, b) = seeded_git_pair(&env);
+    a.activate();
+    a.set_git_source("skill-1", "https://example.com/fork.git", None);
+    a.commit("new source on A");
+    b.activate();
+    b.set_git_source("skill-1", UPSTREAM, Some("r2"));
+    b.commit("checked on B");
+    b.push();
+
+    let summary = a.pull();
+    assert!(summary.new_conflicts.is_empty(), "{summary:?}");
+    let source = a.meta_of("skill-1").unwrap().source;
+    assert_eq!(source.ref_.as_deref(), Some("https://example.com/fork.git"));
+    assert_eq!(source.revision, None);
+}
```

**File**: `src-tauri/src/core/merge/snapshot.rs` (modified, +9/-1)
```diff
@@ -36,8 +36,16 @@ pub struct SkillObj {
 
 /// Component-level equality (§2): `content` / `path` / `attrs` are compared
 /// independently.
+///
+/// The installed revision is left out: it describes the content, and an update
+/// check moves it whenever the repository has new commits, even if the skill
+/// did not change. Counting that as an edit would make two devices that checked
+/// at different times conflict.
 pub fn attrs_eq(a: &SkillMetaFile, b: &SkillMetaFile) -> bool {
-    a.name == b.name && a.enabled == b.enabled && a.tags == b.tags && a.source == b.source
+    a.name == b.name
+        && a.enabled == b.enabled
+        && a.tags == b.tags
+        && a.source.same_origin(&b.source)
 }
 
 pub fn skill_identical(a: &SkillObj, b: &SkillObj) -> bool {
```

---

### Incident Patch 3: `50a134b5` (2026-12-24)
**Commit Message**: fix(linux): open links and folders without the AppImage's LD_LIBRARY_PATH (#750)

* fix(linux): open links and folders without the AppImage's LD_LIBRARY_PATH

AppRun puts the bundled libraries first on LD_LIBRARY_PATH and every
process the app starts inherits it. The host launchers that open links
and folders (xdg-open, gio, kde-open) then load the bundled copies: gio
fails with an undefined symbol, and kde-open failed the same way through
libcurl -> libnghttp2, so links silently did not open (#708).

git_command already drops the variable for git when APPDIR is set. Do the
same for links (a new open_external_url command, http/https/mailto only,
which runs the opener plugin's launchers in the same order) and for the
file manager. macOS, Windows and non-AppImage Linux keep their current
code paths.

Fixes #708

* fix(links): open preview links through the app's command, and hand launchers the parsed URL

---------

Co-authored-by: MagnanGG <[REDACTED_EMAIL]>
Co-authored-by: xingkongliang <[REDACTED_EMAIL]>

**File**: `src-tauri/Cargo.lock` (modified, +1/-0)
```diff
@@ -4961,6 +4961,7 @@ dependencies = [
  "keyring",
  "log",
  "notify",
+ "open",
  "rand 0.8.5",
  "regex",
  "reqwest 0.12.28",
```

**File**: `src-tauri/Cargo.toml` (modified, +5/-0)
```diff
@@ -60,3 +60,8 @@ clap = { version = "4.5", features = ["derive"] }
 
 [target.'cfg(windows)'.dependencies]
 junction = "2"
+
+# Already in the tree through tauri-plugin-opener. Used directly for its launcher
+# list, so links can be opened without the AppImage's LD_LIBRARY_PATH (#708).
+[target.'cfg(target_os = "linux")'.dependencies]
+open = "5"
```

**File**: `src-tauri/src/commands/settings.rs` (modified, +15/-1)
```diff
@@ -4,7 +4,7 @@ use std::sync::Arc;
 use tauri::{Manager, State};
 
 use crate::core::{
-    central_repo, error::AppError, file_manager, log_sanitize, scenario_service,
+    central_repo, error::AppError, file_manager, host_process, log_sanitize, scenario_service,
     skill_store::SkillStore, skillssh_api,
 };
 
@@ -182,6 +182,20 @@ pub async fn open_central_repo_folder() -> Result<(), AppError> {
     .await?
 }
 
+/// Open a web or mail link with the desktop's default handler.
+///
+/// The frontend uses this instead of the opener plugin's `openUrl`: in the
+/// Linux AppImage the plugin's launcher inherits the bundled
+/// `LD_LIBRARY_PATH`, which breaks the host's `gio` and `kde-open` (#708).
+#[tauri::command]
+pub async fn open_external_url(url: String) -> Result<(), AppError> {
+    let url = host_process::parse_external_url(&url).map_err(AppError::invalid_input)?;
+    tauri::async_runtime::spawn_blocking(move || {
+        host_process::open_url(&url).map_err(|e| AppError::io(format!("Failed to open link: {e}")))
+    })
+    .await?
+}
+
 /// Reads `version` (`latest.json`) or `tag_name` (Releases API).
 fn parse_latest_release(body: &serde_json::Value) -> Result<(String, String), AppError> {
     let raw_version = body["version"]
```

**File**: `src-tauri/src/core/file_manager.rs` (modified, +3/-0)
```diff
@@ -72,6 +72,9 @@ pub fn file_manager_command(path: &Path, action: FileManagerAction) -> (String,
 pub fn run(path: &Path, action: FileManagerAction) -> std::io::Result<ExitStatus> {
     let (program, args) = file_manager_command(path, action);
     let mut command = Command::new(program);
+    // xdg-open and the file manager it starts are host programs: in the
+    // AppImage they must not load the bundled libraries (#708).
+    super::host_process::use_host_libraries(&mut command);
 
     #[cfg(target_os = "windows")]
     {
```

**File**: `src-tauri/src/core/host_process.rs` (added, +201/-0)
```diff
@@ -0,0 +1,201 @@
+//! Starting host programs (link handlers, file managers) from the app.
+//!
+//! Inside the Linux AppImage, `AppRun` puts the bundled libraries first on
+//! `LD_LIBRARY_PATH`, and every process the app starts inherits it. Host
+//! programs built against the newer system libraries then load the bundled
+//! copies instead: `gio` fails with `undefined symbol:
+//! g_unix_mount_entry_get_options`, and `kde-open` has failed the same way
+//! through `libcurl` → `libnghttp2`, so links and folders silently do not
+//! open (#708). `git_command` already drops the variable for git; this does
+//! the same for the launchers that open URLs and folders.
+
+use std::io;
+use std::process::{Command, Stdio};
+
+/// Whether the app runs from an AppImage. `AppRun` sets `APPDIR`, the same
+/// signal `git_command` relies on.
+pub fn in_appimage() -> bool {
+    cfg!(target_os = "linux") && std::env::var_os("APPDIR").is_some()
+}
+
+/// Drop the AppImage's library path from a command that runs a host program.
+///
+/// Outside an AppImage, `LD_LIBRARY_PATH` is the user's own and is kept.
+pub fn use_host_libraries(cmd: &mut Command) {
+    use_host_libraries_if(cmd, in_appimage());
+}
+
+fn use_host_libraries_if(cmd: &mut Command, in_appimage: bool) {
+    if in_appimage {
+        cmd.env_remove("LD_LIBRARY_PATH");
+    }
+}
+
+/// Schemes the app hands to the desktop. The links it opens are web pages,
+/// and the opener plugin's default scope allows the same plus `tel:`.
+const EXTERNAL_SCHEMES: [&str; 3] = ["http", "https", "mailto"];
+
+/// Check that `url` is an absolute URL the desktop should open.
+///
+/// Launchers get the parsed form, not the text that came in: the parser skips
+/// leading spaces and drops line breaks, while a launcher that sees them no
+/// longer recognizes a URL and takes the text for a file path.
+pub fn parse_external_url(url: &str) -> Result<tauri::Url, String> {
+    let parsed = tauri::Url::parse(url).map_err(|e| format!("Invalid URL {url:?}: {e}"))?;
+    if EXTERNAL_SCHEMES.contains(&parsed.scheme()) {
+        Ok(parsed)
+    } else {
+        Err(format!(
+            "Refusing to open {url:?}: scheme {:?} is not allowed",
+            parsed.scheme()
+        ))
+    }
+}
+
+/// Open a URL with the desktop's default handler.
+///
+/// In an AppImage, runs the launchers the opener plugin uses (`xdg-open`,
+/// then `gio open`, …, in the `open` crate's order) without the bundled
+/// library path. Everywhere else it is the opener plugin's own `open_url`,
+/// unchanged.
+pub fn open_url(url: &tauri::Url) -> io::Result<()> {
+    #[cfg(target_os = "linux")]
+    if in_appimage() {
+        return spawn_first(open::commands(url.as_str()), true);
+    }
+    tauri_plugin_opener::open_url(url.as_str(), None::<&str>).map_err(io::Error::other)
+}
+
+/// Start the first launcher that can be spawned, as `open::that_detached`
+/// does, without waiting for it: `xdg-open` can block until the browser it
+/// started exits. A thread reaps the child so it does not linger as a zombie.
+#[cfg_attr(not(target_os = "linux"), allow(dead_code))]
+fn spawn_first(commands: Vec<Command>, in_appimage: bool) -> io::Result<()> {
+    let mut last_err = None;
+    for mut cmd in commands {
+        use_host_libraries_if(&mut cmd, in_appimage);
+        cmd.stdin(Stdio::null())
+            .stdout(Stdio::null())
+            .stderr(Stdio::null());
+        match cmd.spawn() {
+            Ok(mut child) => {
+                std::thread::spawn(move || {
+                    let _ = child.wait();
+                });
+                return Ok(());
+            }
+            Err(err) => last_err = Some(err),
+        }
+    }
+    Err(last_err
+        .unwrap_or_else(|| io::Error::new(io::ErrorKind::NotFound, "no launcher to open the URL")))
+}
+
+#[cfg(test)]
+mod tests {
+    use super::*;
+    use std::ffi::OsStr;
+
+    fn library_path_entry(cmd: &Command) -> Option<Option<&OsStr>> {
+        cmd.get_envs()
+            .find(|(key, _)| *key == "LD_LIBRARY_PATH")
+            .map(|(_, value)| value)
+    }
+
+    #[test]
+    fn inside_an_appimage_the_library_path_is_removed() {
+        let mut cmd = Command::new("xdg-open");
+        use_host_libraries_if(&mut cmd, true);
+        // `Some(None)`: explicitly removed, so the child does not inherit it.
+        assert_eq!(library_path_entry(&cmd), Some(None));
+    }
+
+    #[test]
+    fn outside_an_appimage_the_environment_is_left_alone() {
+        let mut cmd = Command::new("xdg-open");
+        use_host_libraries_if(&mut cmd, false);
+        assert_eq!(library_path_entry(&cmd), None);
+    }
+
+    #[test]
+    fn web_and_mail_links_are_accepted() {
+        for url in [
+            "https://github.com/xingkongliang/skills-manager",
+            "http://example.com/a?b=c#d",
+            "mailto:someone@example.com",
+        ] {
+            assert_eq!(parse_external_url(url).unwrap().as_str(), url);
+        }
+    }
+
+    
```

**File**: `src-tauri/src/core/mod.rs` (modified, +1/-0)
```diff
@@ -14,6 +14,7 @@ mod git_command;
 pub mod git_credentials;
 pub mod git_fetcher;
 pub mod github_api;
+pub mod host_process;
 pub mod install_cancel;
 pub mod installer;
 pub mod log_sanitize;
```

**File**: `src-tauri/src/lib.rs` (modified, +1/-0)
```diff
@@ -1067,6 +1067,7 @@ pub fn run() {
             commands::settings::get_central_repo_warnings,
             commands::settings::set_central_repo_path,
             commands::settings::open_central_repo_folder,
+            commands::settings::open_external_url,
             commands::settings::check_app_update,
             commands::settings::update_install_blocker,
             commands::settings::get_diagnostic_info,
```

**File**: `src/components/SkillDetailPanel.test.tsx` (modified, +1/-1)
```diff
@@ -25,7 +25,7 @@ vi.mock("../lib/tauri", () => ({
 // AgentIcon reads custom-agent icons from the app context; loading the real
 // module would also start i18n, which reads settings through the tauri mock.
 vi.mock("../context/AppContext", () => ({ useOptionalApp: () => null }));
-vi.mock("@tauri-apps/plugin-opener", () => ({ openUrl: vi.fn() }));
+vi.mock("../lib/openUrl", () => ({ openUrl: vi.fn() }));
 vi.mock("@tauri-apps/plugin-clipboard-manager", () => ({ writeText: vi.fn() }));
 vi.mock("./SkillSourceDiffViewer", () => ({
   SkillSourceDiffViewer: ({ entries }: { entries: { relative_path: string }[] }) => (
```

#### Recent Merged Pull Requests:
- **PR #805** (2026-12-25): feat(sidebar): show presets above projects, with everything reachable (@xingkongliang)
- **PR #804** (2026-12-25): fix(ui): keep the update pill in place while selecting, and drop outdated text (@xingkongliang)
- **PR #802** (2026-12-24): feat(library): list every skill a batch update left alone, and filter by update (@xingkongliang)
- **PR #801** (2026-12-24): docs(readme): say which features belong in Skills Manager (@xingkongliang)
- **PR #800** (2026-12-24): fix(ui): restore macOS title bar interactions (@xingkongliang)
- **PR #799** (closed): feat(ai): background AI organization tasks, cancel/resume, and Bailian CLI fix (@Eason0315)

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

## X. backup): manual backup tags a HEAD that auto backup already pushed

**RULE**:
When implementing operations in `src-tauri/src/commands/git_backup.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xingkongliang/skills-manager. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ae9670b3`: backup): manual backup tags a HEAD that auto backup already pushed. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src-tauri/src/commands/git_backup.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        // Automatic backup (§3.4) commits and pushes without a snapshot tag, so
        // HEAD can already be on the remote with no entry in the backup
        // history. A manual backup marks it as one (#757).
        let only_tag = !needs_push
            && status.upstream_health == "healthy"
            && status.current_snapshot_tag.is_none();
        if !needs_push && !only_tag {
        let tag = git_backup::create_snapshot_tag_unlocked(skills_dir)?;
                snapshot_tag = Some(tag);
                // With nothing else to push, a tag left on HEAD would make the
                // next sync skip it as already backed up.
                if only_tag {
                    git_backup::delete_snapshot_tag_unlocked(skills_dir, &tag)?;
                }
    #[test]
    fn sync_tags_a_head_that_auto_backup_already_pushed() {
        let env = test_env();
        let remote = env._tmp.path().join("remote.git");
        git(
            env._tmp.path(),
            &[
                "init",
                "--bare",
                "--initial-branch=main",
                remote.to_str().unwrap(),
            ],
        );
        crate::core::git_backup::init_repo_unlocke
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        if !needs_push {
        snapshot_tag = Some(git_backup::create_snapshot_tag_unlocked(skills_dir)?);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ae9670b3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
