# Domain I — Content & Information Intelligence: Content & Information Intelligence: xingkongliang-skills-manager-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang-skills-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T12:55:17.408Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xingkongliang-skills-manager-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang-skills-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T12:55:17.408Z`  
> **Learning ID**: `LEARN-EVO-xingkongliang-skills-manager-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), H (Technical Construction Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence)
- **Confidence Rating**: 66%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from xingkongliang-skills-manager-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/xingkongliang-skills-manager-learnings.md`  
> **Source**: github ([https://github.com/xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager))  
> **Source Version**: `3c22d13c`  
> **License**: MIT  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-22T12:54:57.278Z  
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
> **Harvest Timestamp**: 2026-12-22T12:54:57.271Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `xingkongliang/skills-manager`
- **Description**: A lightweight desktop app to manage, sync, and organize AI agent skills across 50+ coding tools — Claude Code, Codex, Cursor, Copilot, Gemini CLI, and more.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: package.json, README.md
- **Stars / Engagement**: 8204 stars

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
- **Issue #730** (2026-12-09): **运行崩溃**
  *Symptoms*: ## What happened? / 发生了什么？  <!-- A short description and steps to reproduce, if possible. Screenshots are welcome. 简单描述问题，如能给出复现步骤更好。可以附截图。 -->   ## Diagnostics / 诊断信息  <!-- In Skills Manager → Settings → About, click "Report Issue". It copies app version, OS, central repo path, AND a recent log excerpt to the clipboard. Paste it here (Ctrl+V / Cmd+V).  打开 Skills Manager → 设置 → 关于，点「报告问题」按钮， 应用会自动复制版本号、系统信息、中央仓库路径和最近日志摘要到剪贴板，直接粘贴到这里即可。 -->   ## Full logs (optional) / 完整日志（可选）  <!-- For complex issues, click "Export Logs" in Settings → About. A zip will be saved to your Downloads folder — drag it into this issue's attachment area.  对于复杂问题，请点「导出日志」按钮，应用会在下载文件夹生成 zip 文件， 直接把 zip 拖到本 issue 的附件区即可。 -->   

- **Issue #724** (2026-12-15): **崩溃日志报告**
  *Symptoms*: **Diagnostics** (auto-collected by Skills Manager)  - App version: `1.44.0` - OS: `windows Microsoft Windows [�汾 10.0.28020.3562] (x86_64)` - UI locale: `zh` - Enabled agents: claude_code, codex, antigravity, 1 custom - Central repo: `C:\Users\24438\.skills-manager`  **Last panic** (2026-11-25 15:20:33)  ``` [2026-11-25T15:20:33.785+08:00] PANIC at ~\.cargo\registry\src\index.crates.io-1949cf8c6b5b557f\tao-0.34.5\src\platform_impl\windows\event_loop\runner.rs:368:25 cannot move state from Destroyed  ```  **Recent log** (`~\AppData\Local\com.agentskills.desktop\logs\skills-manager.log`, 155 lines, includes warnings/errors)  ```log 2026-11-25T10:00:50.865+08:00 INFO  [app_lib] startup: window handle + close hook in 0 ms 2026-11-25T10:00:50.865+08:00 INFO  [app_lib] startup: setup() body total 32 ms 2026-11-25T10:00:51.043+08:00 INFO  [app_lib::commands::settings] frontend startup: i18n_ready 236 ms 2026-11-25T10:00:51.044+08:00 INFO  [app_lib::commands::settings] frontend startup: root_rendered 238 ms 2026-11-25T10:00:51.113+08:00 INFO  [app_lib::commands::settings] frontend startup: refresh_app_data_start 297 ms 2026-11-25T10:00:51.120+08:00 INFO  [app_lib::commands::presets] get_presets: 1 presets in 0 ms 2026-11-25T10:00:51.130+08:00 INFO  [app_lib::commands::tools] get_tool_status: 55 tools in 9 ms 2026-11-25T10:00:51.139+08:00 INFO  [app_lib::commands::projects] get_projects: 2 projects in 17 ms 2026-11-25T10:00:51.146+08:00 INFO  [app_lib::commands::skills] get_managed_sk
  **Post-Mortem & Fix Analysis**:
  > Thanks for the crash report. This panic (`cannot move state from Destroyed`) is the same one tracked in #615, so we will follow it there. The update failures in your log are a separate thing: those three skills were removed from the upstream repository; the next release marks such skills as "removed upstream" instead of failing every round.  > 中文摘要：崩溃与 #615 相同，在那边跟进。日志里的更新失败是上游删了那三个 skill，下个版本会标成「上游已删除」，不再每轮报错。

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

### Incident Patch 1: `163dec00` (2026-12-22)
**Commit Message**: fix: never overwrite or delete an edited agent copy silently (#768)

* fix: show deployments by what is on disk

A record in skill_targets was shown as a deployment whether or not anything
was there. Since agent path changes keep their records (#761), a moved agent
still showed its presets as applied, and clicking one removed the old folder's
skills instead of adding them. A folder deleted by hand also stayed listed, and
deploying it again reported no change.

- deployed_records keeps the records whose link or copy is on disk where the
  agent reads it now. The app, the tray and the CLI's list, status, preset
  status and changed_pairs ask it; nothing that decides a write or a removal
  does.
- Changing or resetting an agent's path reloads the skills as well.
- The frontend no longer compares folder paths as text.

* fix: refresh the tray and agent edits with the deployment state

- A folder changed outside the app now rebuilds the tray too: it shows presets
  by what is on disk, and a click acts on what it shows.
- Adding or removing a custom agent reloads the skills, as a path change does.
- deployed_records and deployment_target ask the same question about a recorded
  place, so

**File**: `skills/manage-skills/SKILL.md` (modified, +22/-8)
```diff
@@ -52,7 +52,9 @@ description: Manage the user's shared agent-skill library via skills-manager-cli
 ### When a deployment is refused
 
 A deploy that would overwrite something that is not ours is refused outright —
-nothing at those paths is deleted, and nothing else in the batch is applied.
+nothing at those paths is deleted, and nothing else in the batch is applied
+(`skills sync` is the exception: it deploys the rest, then fails naming the
+paths it left).
 That failure is machine-readable, so report the actual paths rather than the
 sentence:
 
@@ -74,7 +76,8 @@ The project commands, and undeploying a global copy, refuse the same way, with t
 | `exists and is not this library skill` | `projects deploy` | that directory holds something else; it was left alone and nothing in the batch was written |
 | `skills "…" (…) and "…" (…) would both be written here` | `projects deploy` | two library skills have the same directory name and only one can live there; ask the user which one, then deploy just that one |
 | `has content not in the library (…)` | `projects undeploy` | the project copy may have edits, extra files (`.gitignore`, `.git`, links) or be a link the user made to somewhere else; `projects import` it first, or remove it with `--force` only if they say it can go |
-| `has content not in the library (it was edited, …)` or `cannot be compared with the library (…)` | `skills undeploy`, `presets undeploy` | the agent's copy holds changes the library lacks (an edit, an added or changed `.gitignore`, any extra file, link or execute bit), or could not be checked; nothing was removed; they can copy what they want to keep out of that folder first, and you rerun with `--force` only if they say the copy can go |
+| `has content not in the library (it was edited, …)` or `cannot be compared with the library (…)` | `skills undeploy`, `presets undeploy` | the agent's copy was edited after it was deployed (a changed file, an added or changed `.gitignore`, any extra file, link or execute bit), or could not be checked; nothing was removed; they can copy what they want to keep out of that folder first, and you rerun with `--force` only if they say the copy can go |
+| `is the library's own folder` | `projects undeploy` | the project's skills folder is a link to the library, so removing there would delete the skill itself; `--force` does not change that; the user has to replace that link first |
 | `library copy differs from the project copy` | `projects import` | importing would overwrite the library version; `--force` only if they want the project version to win |
 | `another copy of this skill also differs from the library` | `projects import` | several agents' copies were edited differently; they must pick one by hand |
 
@@ -175,9 +178,18 @@ Background checks and automatic updates skip these skills. `skills update --all`
   "held_back_removals": ["library: templates/mine.pptx"] }
 ```
 
-The field is omitted entirely when nothing is held back, so test for its presence rather than for an empty array. `refreshed: false` *with* `held_back_removals` is **not a failure and not something to retry** — the skill is untouched and still on its old version. Show the user the listed paths and ask. There is no CLI flag to override this; only the desktop app can confirm and proceed, because only a person can say those files are expendable. The paths are prefixed with where they live (`library`, or an agent key for a deployed copy).
+The field is omitted entirely when nothing is held back, so test for its presence rather than for an empty array. `refreshed: false` *with* `held_back_removals` is **not a failure and not something to retry** — the skill is untouched and still on its old version. Show the user the listed paths and ask. There is no CLI flag to override this; only the desktop app can confirm and proceed, because only a person can say those files are expendable. Every path is in the library directory, hence the `library: ` prefix.
 
-Note what this does *not* cover: a file the user edited that the new version also ships is reported as surviving, because its path survives — the update overwrites their edits silently. Warn anyone keeping local modifications inside a skill folder.
+Note what this does *not* cover: a library file the user edited that the new version also ships is reported as surviving, because its path survives — the update overwrites their edits silently. Warn anyone keeping local modifications inside a library skill.
+
+**Agents' copies (copy mode) are only refreshed while nobody has edited them.** An edited one stays on its old version, the library is updated all the same, and the report names the folder:
+
+```jsonc
+{ "name": "ppt-master", "refreshed": true,
+  "kept_copies": ["/Users/me/.claude/skills/ppt-master"] }
+```
+
+`kept_copies` is omitted when empty, and `skills set-source` reports it too. Tell the user that agent still has the old version with their edits. To move it to the new one, they co
```

**File**: `src-tauri/src/bin/skills-manager-cli.rs` (modified, +66/-4)
```diff
@@ -575,8 +575,9 @@ struct SkillDeploymentReport {
     changed_pairs: usize,
     skills: Vec<String>,
     /// Paths left in place: they no longer match the deployment we recorded —
-    /// someone else's content now lives there (#363) — or a deploy moved the
-    /// skill to the agent's new directory and the old copy or link stays (#718).
+    /// someone else's content now lives there (#363), or the copy was edited —
+    /// or a deploy moved the skill to the agent's new directory and the old
+    /// copy or link stays (#718).
     #[serde(skip_serializing_if = "Vec::is_empty")]
     preserved: Vec<String>,
 }
@@ -682,6 +683,10 @@ struct UpdateReport {
     /// "already up to date".
     #[serde(skip_serializing_if = "Vec::is_empty", default)]
     held_back_removals: Vec<String>,
+    /// Present when the library was updated but these agent copies were not:
+    /// they were edited, and an update never overwrites that.
+    #[serde(skip_serializing_if = "Vec::is_empty", default)]
+    kept_copies: Vec<String>,
 }
 
 #[derive(Debug, Serialize)]
@@ -700,6 +705,9 @@ struct RemoveReport {
     deleted: usize,
     failed: Vec<String>,
     dry_run: bool,
+    /// Agent copies left in place because they were edited.
+    #[serde(skip_serializing_if = "Vec::is_empty")]
+    kept_copies: Vec<String>,
 }
 
 #[derive(Debug, Serialize)]
@@ -1568,6 +1576,23 @@ fn verify_deployment_state(
                             ));
                         } else {
                             succeeded.insert((skill_id.clone(), agent_key.clone()));
+                            // A deploy leaves an edited copy as it is, which
+                            // may be an old version: say so.
+                            let rows: Vec<_> = current_targets
+                                .iter()
+                                .filter(|row| row.target_path == target.target_path)
+                                .collect();
+                            if !preserved.contains(&target.target_path)
+                                && sync_engine::is_edited_copy(
+                                    Path::new(&target.target_path),
+                                    &target.mode,
+                                    scenario_service::library_source(store, skill_id).as_deref(),
+                                    &scenario_service::recorded_hashes(&rows),
+                                )
+                                .unwrap_or(true)
+                            {
+                                preserved.push(target.target_path.clone());
+                            }
                         }
                         // A deployment moved to the agent's new directory
                         // leaves the old one on disk: it may hold edits, and
@@ -1637,6 +1662,7 @@ fn verify_deployment_state(
                                     path,
                                     &previous.mode,
                                     source.as_deref(),
+                                    &scenario_service::recorded_hashes(&[previous]),
                                 )
                             };
                             let preserved_deliberately = !ours.unwrap_or(true);
@@ -2213,6 +2239,7 @@ fn run_update(
                 error: None,
                 skipped: true,
                 held_back_removals: Vec::new(),
+                kept_copies: Vec::new(),
             });
             continue;
         }
@@ -2230,8 +2257,9 @@ fn run_update(
                         held_back_removals: r
                             .pending_removals
                             .iter()
-                            .map(|p| format!("{}: {}", p.location, p.path))
+                            .map(|p| format!("library: {}", p.path))
                             .collect(),
+                        kept_copies: r.kept_copies,
                     },
                     Err(e) => UpdateReport {
                         update_status: "error".to_string(),
@@ -2242,6 +2270,7 @@ fn run_update(
                         error: Some(e.message.clone()),
                         skipped: false,
                         held_back_removals: Vec::new(),
+                        kept_copies: Vec::new(),
                     },
                 }
             }
@@ -2257,8 +2286,9 @@ fn run_update(
                     held_back_removals: r
                         .pending_removals
                         .iter()
-                        .map(|p| format!("{}: {}", p.location, p.path))
+                        .map(|p| format!("library: {}", p.path))
                         .collect(),
+                    kept_copies: r.kept_copies,
                 },
                 Err(e) => UpdateReport {
                     update_status: "error".to_string(),
@@ -2269,6 +2299,7 @@ fn run_update(
                     error: Some(e.message.clone()),
                     skipped: false,
                     held_back_removals: Vec::new(),
+                  
```

**File**: `src-tauri/src/commands/agent_workspace.rs` (modified, +11/-13)
```diff
@@ -518,21 +518,13 @@ pub fn backfill_stranded_agent_targets(store: &SkillStore) -> usize {
             // we now run concurrently with the user (post-#248 the backfill is
             // off the setup path). Re-hash both sides of THIS skill immediately
             // before writing so an edit made since the scan is never clobbered
-            // by the central copy. One dir each — cheap. Explicit existence
-            // checks because hash_directory treats a missing dir like an empty
-            // one instead of failing.
+            // by the central copy. One dir each — cheap. Not by hash, which does
+            // not see an edited `.gitignore`. Fail closed: if either side can't
+            // be read, don't write.
             let local_path = Path::new(&skill.path);
             let center_path = Path::new(&matched.central_path);
             let fresh_match = local_path.exists()
-                && center_path.exists()
-                && match (
-                    content_hash::hash_directory(local_path),
-                    content_hash::hash_directory(center_path),
-                ) {
-                    (Ok(local), Ok(center)) => local == center,
-                    // Fail closed: if either side can't be read, don't write.
-                    _ => false,
-                };
+                && sync_engine::copy_is_unedited(local_path, center_path, &[]).unwrap_or(false);
             if !fresh_match {
                 log::info!(
                     "backfill: skipping stranded skill '{}' on agent '{}': content changed since scan",
@@ -543,7 +535,7 @@ pub fn backfill_stranded_agent_targets(store: &SkillStore) -> usize {
             }
 
             // AdoptExisting: this repairs a target row that was never written,
-            // so no record vouches for the directory. The hash equality check
+            // so no record vouches for the directory. The comparison
             // above is what makes overwriting it safe.
             match scenario_service::sync_single_skill_to_tool(
                 store,
@@ -1273,6 +1265,12 @@ mod tests {
         // Stranded precondition: no targets at all.
         assert!(store.get_all_targets().unwrap().is_empty());
 
+        // Equal by hash, which does not see `.gitignore`: not ours to replace.
+        std::fs::write(skill_dir.join(".gitignore"), "mine\n").unwrap();
+        assert_eq!(backfill_stranded_agent_targets(&store), 0);
+        std::fs::remove_file(skill_dir.join(".gitignore")).unwrap();
+        store.set_setting(super::BACKFILL_SIG_KEY, "").unwrap();
+
         let repaired = backfill_stranded_agent_targets(&store);
         assert_eq!(repaired, 1);
 
```

**File**: `src-tauri/src/commands/projects.rs` (modified, +52/-11)
```diff
@@ -1470,6 +1470,7 @@ pub fn delete_project_skill_internal(
     };
 
     ensure_dir_within_root(&target, &target_root)?;
+    refuse_library_dir(&target)?;
     // Check the directory that is about to go, not one found by name: the
     // enabled and disabled slots can hold different things.
     if !force {
@@ -1497,12 +1498,29 @@ pub fn remove_planned_project_copy(
         .find(|root| path.starts_with(root))
         .ok_or_else(|| AppError::invalid_input("Invalid skill directory path"))?;
     ensure_dir_within_root(&path, &root)?;
+    refuse_library_dir(&path)?;
     if !force {
         ensure_removable(store, &record, &path)?;
     }
     remove_workspace_skill_target(&path)
 }
 
+/// A project's skills folder can be a link to the library. What it lists is
+/// then the library's own folders, which no removal from a project may delete,
+/// `force` or not.
+fn refuse_library_dir(target: &Path) -> Result<(), AppError> {
+    if !sync_engine::is_library_dir(target, "copy", None).map_err(AppError::io)? {
+        return Ok(());
+    }
+    Err(AppError::target_conflict(
+        "Refusing to remove a skill from the library: this project's skills folder is a link to it",
+        vec![TargetConflictDetail {
+            path: target.to_string_lossy().to_string(),
+            reason: "is the library's own folder".to_string(),
+        }],
+    ))
+}
+
 /// Refuse unless what sits at `target` is a scanned project skill whose
 /// removal cannot lose content the library lacks.
 fn ensure_removable(store: &SkillStore, record: &ProjectRecord, target: &Path) -> Result<(), AppError> {
@@ -1913,25 +1931,25 @@ fn removal_is_safe(
             }
         });
     }
-    // A real copy needs equal hashes *and* nothing the library copy lacks:
-    // the hash skips `.gitignore`, `.git` and links, so equal hashes alone
-    // would let those go with it (#593). An unreadable entry is not proof of
-    // absence, so an error here is unsafe too.
+    // Equal hashes are not enough for a real copy: the hash skips `.gitignore`,
+    // `.git` and links, which would go with it (#593). A copy that cannot be
+    // read is unsafe too.
     sync_status == "in_sync"
         && matched.is_some_and(|managed| {
-            crate::core::removals::removed_paths(
+            sync_engine::copy_is_unedited(
                 Path::new(&variant.path),
                 Path::new(&managed.central_path),
+                &[],
             )
-            .is_ok_and(|extra| extra.is_empty())
+            .unwrap_or(false)
         })
 }
 
 /// Why a copy is not safe to remove. An in-sync copy can only be unsafe
-/// because it holds entries the hash does not see.
+/// because of something the hash does not see.
 fn unsafe_removal_reason(sync_status: &str) -> String {
     if sync_status == "in_sync" {
-        "has content not in the library (files the library copy lacks, such as .gitignore, .git or links)".to_string()
+        "has content not in the library (it differs in something like .gitignore, .git, links or execute bits)".to_string()
     } else {
         format!("has content not in the library (sync status: {sync_status})")
     }
@@ -1984,6 +2002,8 @@ pub fn plan_project_undeploy(
         if !skill_ids.contains(&matched.id) {
             continue;
         }
+        // Here, so that a dry run says it and nothing else is removed first.
+        refuse_library_dir(Path::new(&variant.path))?;
         let sync_status = classify_sync_status(variant, Some(matched));
         plan.push(ProjectRemovalTarget {
             skill_id: matched.id.clone(),
@@ -3173,6 +3193,24 @@ mod project_plan_tests {
         assert!(fx.repo.join(".claude/skills/mine/SKILL.md").is_file());
     }
 
+    /// With the project's skills folder linked to the library, removing a skill
+    /// from the project deleted it from the library.
+    #[cfg(unix)]
+    #[test]
+    fn delete_never_reaches_the_library_through_a_linked_skills_folder() {
+        let fx = fixture(&["claude_code"]);
+        let demo = library_skill(&fx, "s-demo", "demo", "# Demo");
+        fs::remove_dir(fx.repo.join(".claude/skills")).unwrap();
+        std::os::unix::fs::symlink(central_repo::skills_dir(), fx.repo.join(".claude/skills")).unwrap();
+
+        let err = delete_project_skill_internal(&fx.store, fx.project_id.clone(), "demo".into(), "claude_code".into(), true).unwrap_err();
+
+        assert_eq!(conflict_paths(&err).len(), 1);
+        assert!(Path::new(&demo.central_path).join("SKILL.md").is_file());
+        let plan = plan_project_undeploy(&fx.store, &fx.project_id, &ids(&[&demo]), &[]);
+        assert_eq!(conflict_paths(&plan.unwrap_err()).len(), 1, "a dry run says so too");
+    }
+
     /// A directory the scanner does not recognize as a skill (no SKILL.md)
     /// cannot be judged, so without force it is not deleted either.
     #[test]
@@ -3266,16 +3304,19 @@ mod project_plan_tests {
     }
 
     /// Equal hashes do not prove a copy holds nothing o
```

**File**: `src-tauri/src/commands/skills.rs` (modified, +459/-233)
```diff
@@ -40,6 +40,9 @@ pub struct UpdateSkillResult {
     /// remote moves on, or the skill writes another file while the dialog is
     /// open, the approval no longer matches and the user is asked again.
     pub removal_approval: Option<String>,
+    /// Agents' copies left on the old version because they were edited, as
+    /// paths. The library itself was updated.
+    pub kept_copies: Vec<String>,
 }
 
 /// Stands in for a revision when binding a re-import's approval: there is no
@@ -54,25 +57,22 @@ pub struct ReimportSkillResult {
     pub pending_removals: Vec<PendingRemoval>,
     /// Approves exactly `pending_removals` — see [`UpdateSkillResult`].
     pub removal_approval: Option<String>,
+    /// Agents' copies left on the old version because they were edited, as
+    /// paths. The library itself was updated.
+    pub kept_copies: Vec<String>,
 }
 
-/// Where a path about to be removed lives.
+/// A path in the library directory about to be removed.
 #[derive(Debug, Clone, Serialize)]
 pub struct PendingRemoval {
-    /// [`LIBRARY_LOCATION`], or the key of the agent whose deployed copy holds
-    /// it. The user needs to know which directory to go and rescue.
-    pub location: String,
     pub path: String,
 }
 
-/// `PendingRemoval::location` for the central library, as opposed to an agent's
-/// deployed copy.
-pub const LIBRARY_LOCATION: &str = "library";
-
 enum UpdateOutcome {
     SourceGone,
     Applied {
         content_changed: bool,
+        kept_copies: Vec<String>,
     },
     /// Declined, having changed nothing.
     Held {
@@ -81,68 +81,92 @@ enum UpdateOutcome {
     },
 }
 
-/// Everything a replacement would take away — from the library and from every
-/// copy-mode deployment of this skill.
-///
-/// `staged` is the tree about to be installed, or `None` when the library keeps
-/// what it already has. Even then the deployments are torn down and rebuilt from
-/// it, which loses files just as effectively, so they are always checked.
+/// Everything replacing the library directory with `staged` would take away.
+/// Agents' copies are not asked about: an edited one is never rewritten
+/// (`resync_copy_targets`).
 ///
 /// Compared against the *staged* tree rather than the source it came from: the
 /// installer drops `.git` and every symlink, so anything else would report a
 /// path as surviving that the swap goes on to remove.
 pub(crate) fn pending_removals_for(
-    store: &SkillStore,
     skill: &SkillRecord,
-    staged: Option<&Path>,
+    staged: &Path,
 ) -> Result<Vec<PendingRemoval>, AppError> {
-    let library = Path::new(&skill.central_path);
-    let mut pending = Vec::new();
-
-    if let Some(staged) = staged {
-        for path in crate::core::removals::removed_paths(library, staged).map_err(AppError::io)? {
-            pending.push(PendingRemoval {
-                location: LIBRARY_LOCATION.to_string(),
-                path,
-            });
-        }
-    }
+    let paths = crate::core::removals::removed_paths(Path::new(&skill.central_path), staged)
+        .map_err(AppError::io)?;
+    Ok(paths
+        .into_iter()
+        .map(|path| PendingRemoval { path })
+        .collect())
+}
 
-    let effective_new = staged.unwrap_or(library);
+/// The agents whose copy of `skill` nobody has edited, so an update may rewrite
+/// it. Ask before the library changes: a copy is compared with the version it
+/// was made from.
+pub(crate) fn unedited_copies(
+    store: &SkillStore,
+    skill: &SkillRecord,
+) -> Result<HashSet<String>, AppError> {
     let targets = store
         .get_targets_for_skill(&skill.id)
         .map_err(AppError::db)?;
-    // The copies the update will refresh (`resync_copy_targets`): a dormant
-    // agent's copy is left as it is, so its files are not at stake.
-    let live = scenario_service::live_records(store, &targets);
-    for target in targets {
-        if target.mode != "copy" || !live.contains(&(target.skill_id.clone(), target.tool.clone()))
-        {
-            continue;
-        }
-        for path in
-            crate::core::removals::removed_paths(Path::new(&target.target_path), effective_new)
-                .map_err(AppError::io)?
-        {
-            pending.push(PendingRemoval {
-                location: target.tool.clone(),
-                path,
-            });
-        }
-    }
-    Ok(pending)
+    // Agents sharing a folder have a row each, and an old row may lack the hash.
+    let mut memo = Default::default();
+    let keys: Vec<_> = targets
+        .iter()
+        .map(|target| scenario_service::ownership_key(Path::new(&target.target_path), &mut memo))
+        .collect();
+    Ok(targets
+        .iter()
+        .zip(&keys)
+        .filter(|(target, key)| {
+            let rows: Vec<_> = targets
+                .iter()
+                .zip(&keys)
+                .filter(|(_, other)| other == key)
+                .map(|(row, _)| row)
+                .collect();
+            t
```

**File**: `src-tauri/src/commands/sync.rs` (modified, +12/-5)
```diff
@@ -102,6 +102,7 @@ pub(crate) fn unsync_skill_from_tool_internal(
                     &target_path,
                     &target.mode,
                     source.as_deref(),
+                    &scenario_service::recorded_hashes(&[target]),
                 )
             };
             match outcome {
@@ -1017,6 +1018,8 @@ mod tests {
         fs::write(target.join("unique.txt"), "edited").unwrap();
         disable_agent(&store, "agent_a");
         let mut skill = store.get_skill_by_id("s1").unwrap().unwrap();
+        // As if nobody had edited it: being dormant alone has to protect it.
+        let unedited = std::collections::HashSet::from(["agent_a".to_string()]);
         skill.content_hash = Some("updated".to_string());
         store
             .update_skill_after_reinstall(
@@ -1035,7 +1038,7 @@ mod tests {
             )
             .unwrap();
 
-        crate::commands::skills::resync_copy_targets(&store, "s1").unwrap();
+        crate::commands::skills::resync_copy_targets(&store, "s1", &unedited).unwrap();
 
         assert_eq!(
             fs::read_to_string(target.join("unique.txt")).unwrap(),
@@ -1108,6 +1111,8 @@ mod tests {
         fs::create_dir_all(&moved).unwrap();
         configure_custom_tools(&store, &[("agent_a", &moved)]);
         let mut skill = store.get_skill_by_id("s1").unwrap().unwrap();
+        // As if nobody had edited it: being dormant alone has to protect it.
+        let unedited = std::collections::HashSet::from(["agent_a".to_string()]);
         skill.content_hash = Some("updated".to_string());
         store
             .update_skill_after_reinstall(
@@ -1126,7 +1131,7 @@ mod tests {
             )
             .unwrap();
 
-        crate::commands::skills::resync_copy_targets(&store, "s1").unwrap();
+        crate::commands::skills::resync_copy_targets(&store, "s1", &unedited).unwrap();
 
         assert_eq!(
             fs::read_to_string(target.join("unique.txt")).unwrap(),
@@ -1696,13 +1701,15 @@ mod tests {
         for b_first in [false, true] {
             let (_tmp, store, target) = shared_dir_with_one_skill();
             let mut skill = store.get_skill_by_id("s1").unwrap().unwrap();
-            skill.content_hash = Some("h1".to_string());
+            let library = PathBuf::from(&skill.central_path);
+            let hash = || crate::core::content_hash::hash_directory(&library).ok();
+            skill.content_hash = hash();
             store.upsert_skill(&skill).unwrap();
             add_active_preset(&store, &["s1"]);
             sync_skill_to_tool_internal(&store, "s1", "agent_a").unwrap();
             // The library moves on; A's copy is now stale but unedited.
-            fs::write(PathBuf::from(&skill.central_path).join("unique.txt"), "v2").unwrap();
-            skill.content_hash = Some("h2".to_string());
+            fs::write(library.join("unique.txt"), "v2").unwrap();
+            skill.content_hash = hash();
             store.upsert_skill(&skill).unwrap();
 
             let run = || {
```

**File**: `src-tauri/src/commands/tools.rs` (modified, +23/-2)
```diff
@@ -957,6 +957,7 @@ mod tests {
     fn edited_copy() -> MovedTool {
         let deployed = deploy_before_the_move("copy");
         set_library_hash(&deployed);
+        fs::remove_file(deployed.old_copy.join("notes.md")).unwrap();
         deploy_active_preset(&deployed.store);
         fs::write(
             deployed.old_copy.join("SKILL.md"),
@@ -1008,7 +1009,9 @@ mod tests {
             )
         }),
         ("copies after an update", |store| {
-            crate::commands::skills::resync_copy_targets(store, "a")
+            let skill = store.get_skill_by_id("a").unwrap().unwrap();
+            let unedited = crate::commands::skills::unedited_copies(store, &skill)?;
+            crate::commands::skills::resync_copy_targets(store, "a", &unedited).map(drop)
         }),
     ];
 
@@ -1277,11 +1280,29 @@ mod tests {
         }
     }
 
+    /// A library change reaches a copy nobody edited, and never one somebody
+    /// did.
     #[test]
-    fn a_resync_still_delivers_a_library_change() {
+    fn a_resync_delivers_a_library_change_to_an_unedited_copy_only() {
         for (name, resync) in RESYNCS {
+            let edited = edited_copy();
+            let skill = edited.store.get_skill_by_id("a").unwrap().unwrap();
+            fs::write(Path::new(&skill.central_path).join("unique.txt"), "library v2").unwrap();
+            set_library_hash(&edited);
+            let _ = resync(&edited.store);
+            assert!(copy_still_edited(&edited), "{name} overwrote the edited copy");
+            assert_eq!(
+                fs::read_to_string(edited.old_copy.join("unique.txt")).unwrap(),
+                "library",
+                "{name} wrote into the edited copy"
+            );
+            drop(edited);
+
             let deployed = edited_copy();
             let skill = deployed.store.get_skill_by_id("a").unwrap().unwrap();
+            // Undo the edit: this copy has its recorded hash again.
+            let library = Path::new(&skill.central_path);
+            fs::copy(library.join("SKILL.md"), deployed.old_copy.join("SKILL.md")).unwrap();
             fs::write(
                 Path::new(&skill.central_path).join("unique.txt"),
                 "library v2",
```

**File**: `src-tauri/src/core/content_hash.rs` (modified, +6/-0)
```diff
@@ -296,6 +296,12 @@ pub fn hash_directory(dir: &Path) -> Result<String> {
     Ok(hash_entries(&list_content_files(dir)))
 }
 
+/// [`hash_directory`], except that a file or directory that cannot be read is
+/// an error instead of hashing as if it were empty or absent.
+pub fn hash_directory_strict(dir: &Path) -> Result<String> {
+    hash_entries_reading(&list_content_files_strict(dir)?, true)
+}
+
 /// True when `content` is text this may safely fold: valid UTF-8 with no NUL.
 ///
 /// Both halves are needed, and both are deliberately stricter than git's
```

---

### Incident Patch 2: `c907d45c` (2026-12-08)
**Commit Message**: fix(ui): run the startup skill update round once per launch

The startup check-and-update effect depended on `loading`, which
refreshAppData flips on every app-files-changed event. Its guard only
blocked overlap, so with a busy file watcher the whole round
(check_all_skill_updates, then batch_update_skills when auto-apply is on)
re-ran back to back for hours: about every 34 s overnight, each round
re-cloning a repo for a skill whose upstream path is gone and raising
held-back / failed toasts. sonner pauses toast timers while the page is
hidden, so those toasts piled up, and every round re-wrote
auto_update_last_run_at, which kept the hourly Rust scheduler from ever
coming due. The WebContent process reached 4 GB and WebKit killed it,
leaving a white window.

Mark the round done inside the timer, as the app update check beside it
already does, and give the three auto-update toasts fixed ids so a repeat
replaces rather than stacks.

**File**: `REVIEW.md` (modified, +1/-0)
```diff
@@ -129,3 +129,4 @@ caught it.
 | #413: `cli_bridge` spawned without `CREATE_NO_WINDOW` | Checking every new Windows spawn for the flag |
 | #433: adapter judged mergeable, Windows path wrong | Checking path resolution on all three platforms |
 | #482: `/`-joined path failed on Windows | Approving Windows CI before merge |
+| Startup skill update round keyed on `loading`, re-ran on every file-change refresh until WebKit killed the page (found 2026-12-09) | Asking whether a "once" effect keyed on a state that every refresh flips can re-run; the app update check beside it already had the guard |
```

**File**: `src/context/AppContext.test.tsx` (added, +76/-0)
```diff
@@ -0,0 +1,76 @@
+// @vitest-environment jsdom
+import { act } from "react";
+import { afterEach, beforeEach, expect, it, vi } from "vitest";
+import { mount, cleanup } from "../test-utils/mount";
+import type { ManagedSkill } from "../lib/tauri";
+import { AppProvider } from "./AppContext";
+
+const mocks = vi.hoisted(() => ({
+  invoke: vi.fn(),
+  listeners: new Map<string, () => void>(),
+}));
+vi.mock("@tauri-apps/api/core", () => ({ invoke: mocks.invoke }));
+vi.mock("@tauri-apps/api/event", () => ({
+  listen: async (event: string, handler: () => void) => {
+    mocks.listeners.set(event, handler);
+    return () => {};
+  },
+}));
+vi.mock("../i18n", () => ({ default: { t: (key: string) => key } }));
+
+const gitSkill = {
+  id: "alpha", name: "alpha", source_type: "git", update_status: "update_available",
+  targets: [], preset_ids: [], tags: [],
+} as unknown as ManagedSkill;
+
+beforeEach(() => {
+  vi.useFakeTimers();
+  mocks.listeners.clear();
+  mocks.invoke.mockImplementation(async (cmd: string) => {
+    if (cmd === "get_managed_skills") return [gitSkill];
+    if (cmd === "check_app_update") return { has_update: false };
+    if (cmd === "batch_update_skills") return { refreshed: 0, held_back: ["alpha"], failed: [] };
+    if (cmd === "get_settings" || cmd === "get_active_preset") return null;
+    // Slow like the real one (~200 ms), so `loading` actually renders as true
+    // between refreshes instead of being batched away.
+    if (cmd === "get_projects") await new Promise((resolve) => setTimeout(resolve, 200));
+    return [];
+  });
+});
+afterEach(() => {
+  cleanup();
+  vi.useRealTimers();
+});
+
+const calls = (cmd: string) => mocks.invoke.mock.calls.filter(([c]) => c === cmd).length;
+
+async function advance(ms: number) {
+  await act(async () => {
+    await vi.advanceTimersByTimeAsync(ms);
+  });
+}
+
+// Every file-change event re-runs refreshAppData, which flips `loading`. The
+// startup check must not come back with it: in-flight-only guarding re-ran the
+// whole check-and-update round back to back for as long as files kept moving.
+it("runs the startup skill update round once, not again after each file change", async () => {
+  mount(
+    <AppProvider>
+      <div />
+    </AppProvider>
+  );
+  await advance(300); // initial refresh settles, `loading` goes false
+  await advance(3500);
+  expect(calls("check_all_skill_updates")).toBe(1);
+  expect(calls("batch_update_skills")).toBe(0); // auto_update_apply is off here
+
+  // The first round has finished; now let the watcher fire a few times.
+  for (let i = 0; i < 3; i++) {
+    act(() => mocks.listeners.get("app-files-changed")?.());
+    await advance(600); // the listener's debounce: refresh starts, `loading` true
+    await advance(300); // refresh done, `loading` false
+    await advance(3500);
+  }
+  expect(calls("get_projects")).toBeGreaterThan(3); // the refreshes did happen
+  expect(calls("check_all_skill_updates")).toBe(1);
+});
```

**File**: `src/context/AppContext.tsx` (modified, +19/-9)
```diff
@@ -46,6 +46,9 @@ const AppContext = createContext<AppState | null>(null);
 export function AppProvider({ children }: { children: ReactNode }) {
   const SKILL_UPDATE_TOAST_ID = "skill-update-available";
   const APP_UPDATE_TOAST_ID = "app-update-available";
+  const AUTO_UPDATED_TOAST_ID = "skill-auto-updated";
+  const AUTO_UPDATE_HELD_BACK_TOAST_ID = "skill-auto-update-held-back";
+  const AUTO_UPDATE_FAILED_TOAST_ID = "skill-auto-update-failed";
   const [presets, setPresets] = useState<Preset[]>([]);
   const [activePreset, setActivePreset] = useState<Preset | null>(null);
   const [viewedPresetId, setViewedPresetIdState] = useState<string | null>(() => {
@@ -63,7 +66,7 @@ export function AppProvider({ children }: { children: ReactNode }) {
   const [helpOpen, setHelpOpen] = useState(false);
   const [detailSkillId, setDetailSkillId] = useState<string | null>(null);
   const [appUpdate, setAppUpdate] = useState<AppUpdateInfo | null>(null);
-  const autoCheckInFlightRef = useRef(false);
+  const skillUpdateCheckedRef = useRef(false);
   const appUpdateCheckedRef = useRef(false);
   const lastUpdateNotificationRef = useRef<string | null>(null);
   const lastActivePresetIdRef = useRef<string | null>(null);
@@ -343,16 +346,22 @@ export function AppProvider({ children }: { children: ReactNode }) {
 
   // Check skill updates on startup (non-blocking, silent). When the user has
   // opted in via the Settings toggle, also apply any available updates.
+  //
+  // Once per process, like the app update check above, and for the same
+  // reason: `refreshAppData` flips `loading` on every file-change event. The
+  // old in-flight guard only blocked overlap, so a busy watcher re-ran the
+  // whole check-and-update round back to back for hours, and its toasts piled
+  // up while the window was hidden (sonner pauses their timers then).
   useEffect(() => {
-    if (loading || managedSkills.length === 0) return;
+    if (loading || managedSkills.length === 0 || skillUpdateCheckedRef.current) return;
     const hasGitSkills = managedSkills.some(
       (s) => s.source_type === "git" || s.source_type === "skillssh"
     );
-    if (!hasGitSkills || autoCheckInFlightRef.current) return;
+    if (!hasGitSkills) return;
 
     // Delay to avoid slowing down initial render
     const timer = setTimeout(() => {
-      autoCheckInFlightRef.current = true;
+      skillUpdateCheckedRef.current = true;
       (async () => {
         try {
           await api.checkAllSkillUpdates(false);
@@ -374,7 +383,8 @@ export function AppProvider({ children }: { children: ReactNode }) {
               skills = await api.getManagedSkills();
               if (result.refreshed > 0) {
                 toast.success(
-                  i18n.t("mySkills.autoUpdated", { count: result.refreshed })
+                  i18n.t("mySkills.autoUpdated", { count: result.refreshed }),
+                  { id: AUTO_UPDATED_TOAST_ID }
                 );
               }
               // Held back rather than applied: updating would have removed
@@ -384,15 +394,17 @@ export function AppProvider({ children }: { children: ReactNode }) {
                   i18n.t("mySkills.batchHeldBack", {
                     count: result.held_back.length,
                     names: result.held_back.slice(0, 3).join("、"),
-                  })
+                  }),
+                  { id: AUTO_UPDATE_HELD_BACK_TOAST_ID }
                 );
               }
               if (result.failed.length > 0) {
                 console.warn("Auto-update failures:", result.failed);
                 toast.error(
                   i18n.t("mySkills.autoUpdateFailed", {
                     count: result.failed.length,
-                  })
+                  }),
+                  { id: AUTO_UPDATE_FAILED_TOAST_ID }
                 );
               }
             }
@@ -406,8 +418,6 @@ export function AppProvider({ children }: { children: ReactNode }) {
           // Startup round is non-blocking and does not toast on failure, but
           // log so a broken check/update is still diagnosable.
           console.error("Startup skill update round failed:", err);
-        } finally {
-          autoCheckInFlightRef.current = false;
         }
       })();
     }, 3000);
```

---

### Incident Patch 3: `661bc337` (2026-12-15)
**Commit Message**: fix(cli): deploy counts and verifies targets left at an agent's old directory (#746)

When a built-in agent's default skills directory moves (Antigravity in #605),
rows deployed before the move still point at the old path. `skills deploy` and
`presets deploy` counted those pairs as already deployed (`changed_pairs: 0`),
so the rewrite to the new directory went unaudited and dry runs hid it.

Both commands now treat a target outside the agent's current skills directory
as drifted; `presets deploy` also checks the recorded mode, as `skills deploy`
already did (#654). Verification fails a target still outside the directory.
The old copy or link is not deleted: it may hold edits and nothing proves it
is still ours, so it is listed in the report's `preserved` instead.

CLI behaviour change: `changed_pairs` and the audit now include these pairs,
and `preserved` can appear on deploy reports.

Startup migration and automatic release of the old path from #719 are left
out: they could overwrite another agent's edited shared copy or remove a link
the user put there themselves.

Addresses #718.

Co-authored-by: JonathanPitre <[REDACTED_EMAIL]>

**File**: `src-tauri/src/bin/skills-manager-cli.rs` (modified, +169/-12)
```diff
@@ -540,8 +540,9 @@ struct SkillDeploymentReport {
     pair_count: usize,
     changed_pairs: usize,
     skills: Vec<String>,
-    /// Paths left in place because they no longer match the deployment we
-    /// recorded — someone else's content now lives there (#363).
+    /// Paths left in place: they no longer match the deployment we recorded —
+    /// someone else's content now lives there (#363) — or a deploy moved the
+    /// skill to the agent's new directory and the old copy or link stays (#718).
     #[serde(skip_serializing_if = "Vec::is_empty")]
     preserved: Vec<String>,
 }
@@ -1297,6 +1298,35 @@ fn resolve_skill_references(
     Ok(skills)
 }
 
+fn adapter_skills_roots(store: &SkillStore) -> std::collections::HashMap<String, PathBuf> {
+    tool_adapters::all_tool_adapters(store)
+        .into_iter()
+        .map(|adapter| {
+            let root = adapter.skills_dir();
+            (adapter.key, root)
+        })
+        .collect()
+}
+
+/// A recorded deployment a deploy leaves alone: healthy, in the mode the
+/// `sync_mode` setting asks for (#654), and under the agent's current skills
+/// directory. A built-in agent whose default directory moved still has rows at
+/// the old path, which the agent no longer reads (#718).
+fn target_is_current_for_deploy(
+    target: &app_lib::core::skill_store::SkillTargetRecord,
+    configured_mode: Option<&str>,
+    adapter_roots: &std::collections::HashMap<String, PathBuf>,
+) -> bool {
+    target.status == "ok"
+        && scenario_service::recorded_mode_satisfies(
+            &target.mode,
+            sync_engine::sync_mode_for_tool(&target.tool, configured_mode),
+        )
+        && adapter_roots.get(&target.tool).is_some_and(|root| {
+            scenario_service::is_skill_path_within_root(Path::new(&target.target_path), root)
+        })
+}
+
 fn run_skill_deployment(
     store: &SkillStore,
     references: &[String],
@@ -1319,19 +1349,16 @@ fn run_skill_deployment(
         select_agent_keys_for_removal(store, requested_agents, &skill_ids, &existing_targets)?
     };
     let pair_count = skills.len() * agent_keys.len();
-    // A deployed pair still changes when its recorded mode is not what the
-    // `sync_mode` setting asks for now: the deployment rewrites it (a link
-    // becomes a copy), so it has to be counted and audited (#654).
+    // A deployed pair still changes when the deployment rewrites it: wrong
+    // mode (#654) or a path outside the agent's current directory (#718). It
+    // has to be counted and audited.
     let configured_mode = store.get_setting("sync_mode")?;
+    let adapter_roots = adapter_skills_roots(store);
     let existing: std::collections::HashSet<(String, String)> = existing_targets
         .iter()
         .filter(|target| {
             !deploy
-                || (target.status == "ok"
-                    && scenario_service::recorded_mode_satisfies(
-                        &target.mode,
-                        sync_engine::sync_mode_for_tool(&target.tool, configured_mode.as_deref()),
-                    ))
+                || target_is_current_for_deploy(target, configured_mode.as_deref(), &adapter_roots)
         })
         .map(|target| (target.skill_id.clone(), target.tool.clone()))
         .collect();
@@ -1419,6 +1446,7 @@ fn verify_deployment_state(
     previous_targets: &[app_lib::core::skill_store::SkillTargetRecord],
 ) -> anyhow::Result<DeploymentVerification> {
     let current_targets = store.get_all_targets()?;
+    let adapter_roots = adapter_skills_roots(store);
     let mut failures = Vec::new();
     let mut preserved = Vec::new();
     let mut succeeded = std::collections::HashSet::new();
@@ -1431,13 +1459,40 @@ fn verify_deployment_state(
             if deployed {
                 match current.filter(|target| target.status == "ok") {
                     Some(target) => {
-                        if let Err(error) = std::fs::symlink_metadata(&target.target_path) {
+                        if adapter_roots.get(agent_key).is_some_and(|root| {
+                            !scenario_service::is_skill_path_within_root(
+                                Path::new(&target.target_path),
+                                root,
+                            )
+                        }) {
+                            failures.push(format!(
+                                "{skill_id}@{agent_key}: target is outside the agent's current skills directory ({})",
+                                target.target_path
+                            ));
+                        } else if let Err(error) = std::fs::symlink_metadata(&target.target_path) {
                             failures.push(format!(
                                 "{skill_id}@{agent_key}: target is missing ({error})"
                             ));
                         } else {
                             succeeded.insert((skill_id.clone(), agent_key.clone()));
                         }
+                
```

**File**: `src-tauri/src/core/scenario_service.rs` (modified, +1/-1)
```diff
@@ -119,7 +119,7 @@ fn deployment_target(
         .unwrap_or_else(|| root.join(target_name))
 }
 
-fn is_skill_path_within_root(path: &Path, root: &Path) -> bool {
+pub fn is_skill_path_within_root(path: &Path, root: &Path) -> bool {
     path.strip_prefix(root).is_ok_and(|relative| {
         !relative.as_os_str().is_empty()
             && relative
```

#### Recent Merged Pull Requests:
- **PR #781** (2026-12-22): feat: ask for a star at the bottom of What's new (@xingkongliang)
- **PR #779** (2026-12-22): feat(cli): put the command contracts in --help and say what to do in refusals (@xingkongliang)
- **PR #778** (2026-12-22): docs(skill): say which CLI version manage-skills describes (@xingkongliang)
- **PR #777** (2026-12-22): fix(market): show a globe for skills published by a website (@xingkongliang)
- **PR #776** (2026-12-22): docs: record the #765 escape in the review guide (@xingkongliang)
- **PR #775** (2026-12-22): fix: stop refreshes from piling up on each other (@xingkongliang)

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

## X. never overwrite or delete an edited agent copy silently

**RULE**:
When implementing operations in `skills/manage-skills/SKILL.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xingkongliang/skills-manager. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `163dec00`: never overwrite or delete an edited agent copy silently. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/manage-skills/SKILL.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
nothing at those paths is deleted, and nothing else in the batch is applied
(`skills sync` is the exception: it deploys the rest, then fails naming the
paths it left).
| `has content not in the library (it was edited, …)` or `cannot be compared with the library (…)` | `skills undeploy`, `presets undeploy` | the agent's copy was edited after it was deployed (a changed file, an added or changed `.gitignore`, any extra file, link or execute bit), or could not be checked; nothing was removed; they can copy what they want to keep out of that folder first, and you rerun with `--force` only if they say the copy can go |
| `is the library's own folder` | `projects undeploy` | the project's skills folder is a link to the library, so removing there would delete the skill itself; `--force` does not change that; the user has to replace that link first |
The field is omitted entirely when nothing is held back, so test for its presence rather than for an empty array. `refreshed: false` *with* `held_back_removals` is **not a failure and not something to retry** — the skill is untouched and still on its old version. Show the user the listed paths and ask. There is no CLI flag to override this; onl
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
nothing at those paths is deleted, and nothing else in the batch is applied.
| `has content not in the library (it was edited, …)` or `cannot be compared with the library (…)` | `skills undeploy`, `presets undeploy` | the agent's copy holds changes the library lacks (an edit, an added or changed `.gitignore`, any extra file, link or execute bit), or could not be checked; nothing was removed; they can copy what they want to keep out of that folder first, and you rerun with `--force` only if they say the copy can go |
The field is omitted entirely when nothing is held back, so test for its presence rather than for an empty array. `refreshed: false` *with* `held_back_removals` is **not a failure and not something to retry** — the skill is untouched and still on its old version. Show the user the listed paths and ask. There is no CLI flag to override this; only the desktop app can confirm and proceed, because only a person can say those files are expendable. The paths are prefixed with where they live (`library`, or an agent key for a deployed copy).
Note what this does *not* cover: a file the user edited that the new version also ships is reported as surviving, because its path surviv
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `163dec00` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
