# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: yyjeqhc-webcodex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "yyjeqhc-webcodex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T05:37:00.498Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yyjeqhc-webcodex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yyjeqhc-webcodex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T05:37:00.498Z`  
> **Learning ID**: `LEARN-EVO-yyjeqhc-webcodex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), M (Feedback & Evolution Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from yyjeqhc-webcodex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/yyjeqhc-webcodex-learnings.md`  
> **Source**: github ([https://github.com/yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex))  
> **Source Version**: `e881bd2b`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-28T05:36:42.294Z  
> **Learning ID**: `learn-github-yyjeqhc-webcodex`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): yyjeqhc/webcodex

> **Canonical Artifact**: `07_PROJECT_LEARNING/yyjeqhc-webcodex-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-28T05:36:42.288Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `yyjeqhc/webcodex`
- **Description**: Give cloud AI agents a real development environment on your own machines.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md
- **Stars / Engagement**: 2688 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `apps/desktop/src-tauri/src/desktop_shell/lifecycle.rs`
```
//! Process-local UI intent only. No Runtime ownership or persistent preferences.
use super::{CloseDisposition, NavigationTarget};
use serde::Serialize;

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(super) enum Phase {
    Loaded,
    Destroying { reopen: bool },
    Lightweight,
    Recreating { generation: u32 },
    ExitRequested,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize)]
pub struct NavigationIntent {
    pub sequence: u32,
    pub target: NavigationTarget,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub(super) enum OpenAction {
    Show,
    Recreate(u32),
    None,
}

pub(super) struct Lifecycle {
    pub phase: Phase,
    generation: u32,
    navigation_sequence: u32,
    pending_navigation: Option<NavigationIntent>,
    bootstrap_complete: bool,
}

impl Default for Lifecycle {
    fn default() -> Self {
        Self {
            phase: Phase::Loaded,
            generation: 0,
            navigation_sequence: 0,
            pending_navigation: None,
            bootstrap_complete: false,
        }
    }
}

impl Lifecycle {
    pub fn close_disposition(&self) -> CloseDisposition {
        if self.phase == Phase::ExitRequested {
            CloseDisposition::AllowExit
        } else {
            CloseDisposition::HideWindow
        }
    }

    pub fn request_exit(&mut self) {
        self.phase = Phase::ExitRequested;
        self.pending_navigation = None;
    }

    pub fn prevent_implicit_exit(&self, code: Option<i32>) -> bool {
        code.is_none()
            && matches!(
                self.phase,
                Phase::Destroying { .. } | Phase::Lightweight | Phase::Recreating { .. }
            )
    }

    pub fn can_enter_lightweight(&self) -> bool {
        self.phase == Phase::Loaded && self.bootstrap_complete
    }

    pub fn mark_bootstrap_complete(&mut self) {
        if self.phase != Phase::ExitRequested {
            self.bootstrap_complete = true;
        }
    }

    pub fn begin_lightweight(&mut self) -> bool {
        if !self.can_enter_lightweight() {
            return false;
        }
        self.phase = Phase::Destroying { reopen: false };
        self.pending_navigation = None;
        true
    }

    pub fn destroy_failed(&mut self) {
        if matches!(self.phase, Phase::Destroying { .. }) {
            self.phase = Phase::Loaded;
        }
    }

    pub fn destroyed(&mut self) -> OpenAction {
        let Phase::Destroying { reopen } = self.phase else {
            return OpenAction::None;
        };
        self.phase = Phase::Lightweight;
        if reopen {
            self.open(None)
        } else {
            OpenAction::None
        }
    }

    pub fn open(&mut self, target: Option<NavigationTarget>) -> OpenAction {
        if self.phase == Phase::ExitRequested {
            return OpenAction::None;
        }
        if let Some(target) = target {
            // Fail closed on the finite counter rather than wrapping an ACK onto
            // a newer intent. One bounded slot, latest explicit target wins.
            if let Some(sequence) = self.navigation_sequence.checked_add(1) {
                self.navigation_sequence = sequence;
                self.pending_navigation = Some(NavigationIntent { sequence, target });
            }
        }
        match self.phase {
            Phase::Loaded => OpenAction::Show,
            Phase::Lightweight => {
                let Some(generation) = self.generation.checked_add(1) else {
                    return OpenAction::None;
                };
                self.generation = generation;
                self.phase = Phase::Recreating { generation };
                OpenAction::Recreate(generation)
            }
            Phase::Destroying { .. } => {
                self.phase = Phase::Destroying { reopen: true };
                OpenAction::None
            }
            Phase::Recreating { .. } | Phase::ExitRequested => OpenAction::None,
        }
    }

    pub fn is_recreating(&self, generation: u32) -> bool {
        self.phase == Phase::Recreating { generation }
    }

    pub fn recreated(&mut self, generation: u32) -> bool {
        if !self.is_recreating(generation) {
            return false;
        }
        self.phase = Phase::Loaded;
        true
    }

    pub fn recreate_failed(&mut self, generation: u32) {
        if self.is_recreating(generation) {
            self.phase = Phase::Lightweight;
        }
    }

    pub fn restore_only(&self) -> bool {
        self.bootstrap_complete
            || matches!(self.phase, Phase::Destroying { .. } | Phase::ExitRequested)
    }

    pub fn pending_navigation(&self) -> Option<NavigationIntent> {
        matches!(self.phase, Phase::Loaded | Phase::Recreating { .. })
            .then_some(self.pending_navigation)
            .flatten()
    }

    pub fn acknowledge_navigation(&mut self, sequence: u32) {
        if self
            .pending_navigation
            .is_some_and(|intent| intent.sequence == sequence)
        {
            self.pending_navigation = None;
        }
    }
}

#[cfg(test)]
mod tests;

```

### Core Architecture Module: `apps/desktop/src-tauri/src/lifecycle_log.rs`
```
//! Best-effort, bounded metadata for Desktop exits that erase in-memory output.
//! No activity messages, command lines, child output, or credentials enter here.
use crate::process::ProcessSnapshot;
use serde::Serialize;
use std::fs::{self, File, OpenOptions};
use std::io::{self, Read, Seek, SeekFrom, Write};
use std::path::{Path, PathBuf};
use std::sync::atomic::{AtomicU64, Ordering};
use std::sync::{mpsc, Arc};
use std::time::{SystemTime, UNIX_EPOCH};

pub(crate) const DIRECTORY: &str = "desktop-lifecycle-v1";
pub(crate) const CURRENT: &str = "current.jsonl";
pub(crate) const PREVIOUS: &str = "previous.jsonl";
const FILE_BYTES: u64 = 256 * 1024;
const QUEUE_ENTRIES: usize = 64;

#[derive(Serialize)]
#[serde(tag = "event", rename_all = "snake_case")]
pub(crate) enum LifecycleEvent {
    DesktopStarted,
    ExitRequested { code: Option<i32>, prevented: bool },
    DesktopExiting,
    ShutdownStarted,
    ShutdownWaitFinished,
    ProcessObserved { snapshot: ProcessSnapshot },
    ProcessStopped { snapshot: ProcessSnapshot },
}

#[derive(Serialize)]
struct Record {
    version: u32,
    session_id: String,
    desktop_pid: u32,
    timestamp_ms: u64,
    dropped_before: u64,
    #[serde(flatten)]
    event: LifecycleEvent,
}

enum Message {
    Record(Record),
    #[cfg(test)]
    Barrier(mpsc::SyncSender<()>),
}

#[derive(Clone)]
pub(crate) struct LifecycleLog {
    sender: mpsc::SyncSender<Message>,
    session_id: uuid::Uuid,
    dropped: Arc<AtomicU64>,
}

impl LifecycleLog {
    #[cfg(test)]
    pub(crate) fn test_barrier(&self) {
        let (tx, rx) = mpsc::sync_channel(1);
        self.sender.send(Message::Barrier(tx)).unwrap();
        rx.recv_timeout(std::time::Duration::from_secs(5)).unwrap();
    }

    pub(crate) fn start(data_dir: &Path) -> io::Result<Self> {
        let writer = Writer::open(data_dir)?;
        let (sender, receiver) = mpsc::sync_channel(QUEUE_ENTRIES);
        std::thread::Builder::new()
            .name("webcodex-lifecycle-log".into())
            .spawn(move || {
                let mut writer = writer;
                for message in receiver {
                    match message {
                        Message::Record(record) => {
                            if writer.append(&record).is_err() {
                                // Static text only. Journaling failure never changes
                                // process ownership, cleanup, or restart admission.
                                eprintln!("WebCodex Desktop lifecycle metadata logging stopped");
                                break;
                            }
                        }
                        #[cfg(test)]
                        Message::Barrier(ack) => {
                            let _ = ack.send(());
                        }
                    }
                }
            })?;
        let log = Self {
            sender,
            session_id: uuid::Uuid::new_v4(),
            dropped: Arc::new(AtomicU64::new(0)),
        };
        log.record(LifecycleEvent::DesktopStarted);
        Ok(log)
    }

    pub(crate) fn record(&self, event: LifecycleEvent) {
        let dropped_before = self.dropped.swap(0, Ordering::Relaxed);
        let record = Record {
            version: 1,
            session_id: self.session_id.to_string(),
            desktop_pid: std::process::id(),
            timestamp_ms: SystemTime::now()
                .duration_since(UNIX_EPOCH)
                .unwrap_or_default()
                .as_millis()
                .try_into()
                .unwrap_or(u64::MAX),
            dropped_before,
            event,
        };
        if self.sender.try_send(Message::Record(record)).is_err() {
            self.dropped
                .fetch_add(dropped_before.saturating_add(1), Ordering::Relaxed);
        }
        // No filesystem I/O or queue wait on the native session-shutdown path.
    }
}

struct Writer {
    directory: PathBuf,
    file: Option<File>,
    length: u64,
}

impl Writer {
    fn open(data_dir: &Path) -> io::Result<Self> {
        let directory = data_dir.join(DIRECTORY);
        check_directory(data_dir)?;
        match fs::create_dir(&directory) {
            Ok(()) => {
                #[cfg(unix)]
                {
                    use std::os::unix::fs::PermissionsExt;
                    fs::set_permissions(&directory, fs::Permissions::from_mode(0o700))?;
                }
            }
            Err(error) if error.kind() == io::ErrorKind::AlreadyExists => {}
            Err(error) => return Err(error),
        }
        check_directory(&directory)?;
        let current = directory.join(CURRENT);
        let file = open_file(&current)?;
        let length = file.metadata()?.len();
        if length > FILE_BYTES {
            return Err(unsafe_path());
        }
        check_existing_file(&directory.join(PREVIOUS))?;
        let mut writer = Self {
            directory,
            file: Some(file),
            length,
        };
        // Preserve an interrupted partial write; keep the next record separate.
        if length != 0 {
            let file = writer.file.as_mut().unwrap();
            file.seek(SeekFrom::End(-1))?;
            let mut tail = [0];
            file.read_exact(&mut tail)?;
            if tail[0] != b'\n' {
                if length == FILE_BYTES {
                    writer.rotate()?;
                } else {
                    writer.file.as_mut().unwrap().write_all(b"\n")?;
                    writer.length += 1;
                }
            }
        }
        Ok(writer)
    }

    fn append(&mut self, record: &Record) -> io::Result<()> {
        let mut bytes = serde_json::to_vec(record)?;
        bytes.push(b'\n');
        if bytes.len() as u64 > FILE_BYTES {
            return Err(unsafe_path());
        }
        if self.length + bytes.len() as u64 > FILE_BYTES {
            self.rotate()?;
        }
        let file = self.file.as_mut().unwrap();
        file.write_all(&bytes)?;
        file.sync_data()?;
        self.length += bytes.len() as u64;
        Ok(())
    }

    fn rotate(&mut self) -> io::Result<()> {
        check_directory(&self.directory)?;
        let current = self.directory.join(CURRENT);
        let previous = self.directory.join(PREVIOUS);
        check_existing_file(&current)?;
        check_existing_file(&previous)?;
        drop(self.file.take());
        match fs::remove_file(&previous) {
            Ok(()) => {}
            Err(error) if error.kind() == io::ErrorKind::NotFound => {}
            Err(error) => return Err(error),
        }
        fs::rename(&current, &previous)?;
        self.file = Some(open_file(&current)?);
        self.length = 0;
        Ok(())
    }
}

fn unsafe_path() -> io::Error {
    io::Error::from(io::ErrorKind::InvalidInput)
}

fn redirected(metadata: &fs::Metadata) -> bool {
    #[cfg(windows)]
    {
        use std::os::windows::fs::MetadataExt;
        metadata.file_attributes() & 0x400 != 0
    }
    #[cfg(not(windows))]
    {
        metadata.file_type().is_symlink()
    }
}

fn check_directory(path: &Path) -> io::Result<()> {
    if !path.is_absolute() {
        return Err(unsafe_path());
    }
    for parent in path.ancestors() {
        let metadata = fs::symlink_metadata(parent)?;
        if !metadata.is_dir() || redirected(&metadata) {
            return Err(unsafe_path());
        }
    }
    Ok(())
}

fn check_existing_file(path: &Path) -> io::Result<()> {
    match fs::symlink_metadata(path) {
        Ok(metadata)
            if metadata.is_file() && !redirected(&metadata) && metadata.len() <= FILE_BYTES =>
        {
            Ok(())
        }
        Err(error) if error.kind() == io::ErrorKind::NotFound => Ok(()),
        _ => Err(unsafe_path()),
    }
}

fn open_file(path: &Path) -> io::Result<File> {
    check_existing_file(path)?;
    let mut options = OpenOptions::new();
    options.read(true).append(true).create(true);
    #[cfg(unix)]
    {
        use std::os::unix::fs::OpenOptionsExt;
        options
            .mode(0o600)
            .custom_flags(libc::O_NOFOLLOW | libc::O_CLOEXEC);
    }
    #[cfg(windows)]
    {
        use std::os::windows::fs::OpenOptionsExt;
        options.custom_flags(0x0020_0000); // FILE_FLAG_OPEN_REPARSE_POINT
    }
    let file = options.open(path)?;
    let metadata = file.metadata()?;
    if !metadata.is_file() || redirected(&metadata) {
        return Err(unsafe_path());
    }
    #[cfg(unix)]
    {
        use std::os::unix::fs::MetadataExt;
        if metadata.nlink() != 1 || metadata.mode() & 0o077 != 0 {
            return Err(unsafe_path());
        }
    }
    #[cfg(windows)]
    {
        use std::os::windows::io::AsRawHandle;
        use windows_sys::Win32::Storage::FileSystem::{
            GetFileInformationByHandle, BY_HANDLE_FILE_INFORMATION,
        };
        let mut info: BY_HANDLE_FILE_INFORMATION = unsafe { std::mem::zeroed() };
        // SAFETY: file owns this live handle; info is valid output storage.
        if unsafe { GetFileInformationByHandle(file.as_raw_handle(), &mut info) } == 0 {
            return Err(io::Error::last_os_error());
        }
        if info.nNumberOfLinks != 1 {
            return Err(unsafe_path());
        }
    }
    Ok(file)
}

#[cfg(test)]
#[path = "lifecycle_log/tests.rs"]
mod tests;

```

### Core Architecture Module: `apps/desktop/src-tauri/src/runtime_selection/lifecycle.rs`
```
//! Small transactional state machine shared by the real owned-process adapter
//! and failure-injection tests. It does not admit candidates or grant ownership.
use crate::error::DesktopResult;

pub(crate) trait SwitchDriver: Send {
    fn stop(&mut self) -> impl std::future::Future<Output = DesktopResult<()>> + Send;
    fn activate_candidate(&mut self)
        -> impl std::future::Future<Output = DesktopResult<()>> + Send;
    fn commit_candidate(&mut self) -> impl std::future::Future<Output = DesktopResult<()>> + Send;
    fn restore_previous(&mut self) -> impl std::future::Future<Output = DesktopResult<()>> + Send;
}

#[derive(Debug, PartialEq, Eq)]
pub(crate) enum Outcome {
    Activated,
    RolledBack {
        reason: String,
    },
    RecoveryRequired {
        reason: String,
        rollback_reason: String,
    },
}

pub(crate) async fn execute(driver: &mut impl SwitchDriver) -> Outcome {
    // A failed stop has an uncertain process-side outcome. Do not try another
    // stop, spawn a replacement, or claim that rollback restored anything.
    if let Err(error) = driver.stop().await {
        return Outcome::RecoveryRequired {
            reason: error.code,
            rollback_reason: "owned_process_stop_not_confirmed".into(),
        };
    }
    let failure = match driver.activate_candidate().await {
        Ok(()) => match driver.commit_candidate().await {
            Ok(()) => return Outcome::Activated,
            Err(error) => error,
        },
        Err(error) => error,
    };
    // Exactly one rollback path. Never recursively retry failed recovery.
    if let Err(error) = driver.stop().await {
        return Outcome::RecoveryRequired {
            reason: failure.code,
            rollback_reason: error.code,
        };
    }
    match driver.restore_previous().await {
        Ok(()) => Outcome::RolledBack {
            reason: failure.code,
        },
        Err(error) => Outcome::RecoveryRequired {
            reason: failure.code,
            rollback_reason: error.code,
        },
    }
}

#[cfg(test)]
mod tests {
    use super::*;
    use crate::runtime_selection::error;
    #[derive(Default)]
    struct Driver {
        log: Vec<&'static str>,
        fail: Option<&'static str>,
        committed: bool,
        restored: bool,
        stop_count: usize,
    }
    impl SwitchDriver for Driver {
        async fn stop(&mut self) -> DesktopResult<()> {
            self.log.push("stop_owned");
            self.stop_count += 1;
            if self.fail == Some("stop")
                || self.fail == Some("rollback_stop") && self.stop_count == 2
            {
                Err(error("stop_unconfirmed"))
            } else {
                Ok(())
            }
        }
        async fn activate_candidate(&mut self) -> DesktopResult<()> {
            self.log.push("start_and_verify");
            if matches!(self.fail, Some("start" | "rollback" | "rollback_stop")) {
                Err(error("candidate_not_ready"))
            } else {
                Ok(())
            }
        }
        async fn commit_candidate(&mut self) -> DesktopResult<()> {
            self.log.push("commit");
            if self.fail == Some("commit") {
                Err(error("write_unconfirmed"))
            } else {
                self.committed = true;
                Ok(())
            }
        }
        async fn restore_previous(&mut self) -> DesktopResult<()> {
            self.log.push("restore_and_verify");
            if self.fail == Some("rollback") {
                Err(error("previous_unavailable"))
            } else {
                self.restored = true;
                self.committed = false;
                Ok(())
            }
        }
    }
    #[tokio::test]
    async fn success_commits_only_after_readiness_and_identity() {
        let mut d = Driver::default();
        assert_eq!(execute(&mut d).await, Outcome::Activated);
        assert_eq!(d.log, vec!["stop_owned", "start_and_verify", "commit"]);
        assert!(d.committed);
    }
    #[tokio::test]
    async fn failed_start_restores_known_good_once_without_committing_candidate() {
        let mut d = Driver {
            fail: Some("start"),
            ..Default::default()
        };
        assert!(matches!(execute(&mut d).await, Outcome::RolledBack { .. }));
        assert!(d.restored);
        assert!(!d.committed);
        assert_eq!(
            d.log,
            vec![
                "stop_owned",
                "start_and_verify",
                "stop_owned",
                "restore_and_verify"
            ]
        );
    }
    #[tokio::test]
    async fn unconfirmed_commit_still_restores_previous_selection() {
        let mut d = Driver {
            fail: Some("commit"),
            ..Default::default()
        };
        assert!(matches!(execute(&mut d).await, Outcome::RolledBack { .. }));
        assert!(d.restored);
        assert_eq!(d.stop_count, 2);
    }
    #[tokio::test]
    async fn rollback_failure_is_terminal_and_never_silent_bundled_fallback() {
        let mut d = Driver {
            fail: Some("rollback"),
            ..Default::default()
        };
        assert_eq!(
            execute(&mut d).await,
            Outcome::RecoveryRequired {
                reason: "candidate_not_ready".into(),
                rollback_reason: "previous_unavailable".into()
            }
        );
        assert_eq!(d.stop_count, 2);
        assert!(!d.restored);
    }
    #[tokio::test]
    async fn uncertain_initial_stop_never_spawns_or_retries() {
        let mut d = Driver {
            fail: Some("stop"),
            ..Default::default()
        };
        assert!(matches!(
            execute(&mut d).await,
            Outcome::RecoveryRequired { .. }
        ));
        assert_eq!(d.log, vec!["stop_owned"]);
    }
    #[tokio::test]
    async fn uncertain_candidate_stop_never_restarts_previous_over_it() {
        let mut d = Driver {
            fail: Some("rollback_stop"),
            ..Default::default()
        };
        assert!(matches!(
            execute(&mut d).await,
            Outcome::RecoveryRequired { .. }
        ));
        assert_eq!(d.log, vec!["stop_owned", "start_and_verify", "stop_owned"]);
    }
}

```

### Core Architecture Module: `apps/desktop/src-tauri/src/state.rs`
```
mod cloudflare_connections;
mod coding_agents;
mod connections;
pub use cloudflare_connections::{
    CloudflareConnectionRequest, CloudflareConnectionResponse, GeminiConnectionRequest,
};
mod diagnostics;
mod environment;
mod environment_invitation;
pub use environment_invitation::{InvitationRequest, InvitationResponse};
mod managed_instructions;
mod mcp_providers;
mod operation_completion;
#[cfg(test)]
mod operation_lifecycle_tests;
mod path_inventory;
pub use path_inventory::{ExportInventoryRequest, OpenInventoryRequest};
#[cfg(all(test, windows, desktop_native_smoke))]
pub(crate) mod computer_native_smoke;
#[cfg(test)]
mod projectless_tests;
#[cfg(test)]
mod reconfiguration_tests;
mod runner_capability_grant;
mod runtime_shell;
#[cfg(test)]
mod runtime_status_tests;
#[cfg(test)]
mod shutdown_tests;
mod ssh_resources;
pub(crate) mod updates;
#[cfg(windows)]
pub(crate) mod windows_user_task;
mod workspace;
mod workspace_settings;
use crate::activity::{ActivityEventKind, ActivityLevel, ActivityLog};
use crate::connections::ConnectionRuntimes;
use crate::deadline::Deadline;
use crate::error::{DesktopError, DesktopResult};
use crate::models::{
    aggregate_readiness, ChatGptActivitySnapshot, DesktopOperationKind, DesktopStateSnapshot,
    Enrollment, Experience, Exposure, ExposureReadiness, ProjectInspection, ProjectReadiness,
    ProjectSelection, QuickShareState, ReadinessNextActionKind, ReadinessSummaryKind,
    RegularConnectionPreference, RunnerReadiness, RunnerTopology, RuntimeTopology, ServerReadiness,
    ServerTopology, StoredDesktopConfig, StoredRuntime, TunnelProxyConfig, TunnelProxyMode,
    TunnelProxySnapshot,
};
use crate::operation::{
    cancelled_error, CancellationContext, CancellationSignal, OperationAdmission,
    OperationController,
};
use crate::process::{MachineEventReceiver, ProcessKey, ProcessPhase, ProcessSupervisor};
use crate::tunnel_config::{TunnelConfig, TunnelConfigRequest};
use crate::webcodex::{
    inspect_project_path, ProjectRuntimeIdentity, QuickShareReadyEvent, RunnerRuntimeIdentity,
    WebCodexAdapter,
};
pub use connections::ConnectionAction;
use serde_json::Value;
#[cfg(unix)]
use std::fs::File;
use std::fs::OpenOptions;
use std::io::{self, Write};
use std::net::{SocketAddr, TcpListener};
use std::path::{Path, PathBuf};
use std::sync::atomic::AtomicU64;
use std::sync::atomic::{AtomicBool, Ordering};
use std::sync::{Arc, RwLock};
use std::time::Duration;
use tokio::sync::Mutex;

const OPERATION_SLOT_TIMEOUT: Duration = Duration::from_secs(30);
const SERVER_READY_TIMEOUT: Duration = Duration::from_secs(20);
const STALE_LOOPBACK_PROBE_TIMEOUT: Duration = Duration::from_secs(2);
const RUNNER_READY_TIMEOUT: Duration = Duration::from_secs(30);
const PROJECT_READY_TIMEOUT: Duration = Duration::from_secs(20);
const QUICK_SHARE_READY_TIMEOUT: Duration = Duration::from_secs(90);
const POLL_INTERVAL: Duration = Duration::from_millis(300);
const READINESS_CLEANUP_SLACK: Duration = Duration::from_secs(2);
const SHUTDOWN_OPERATION_WAIT: Duration = Duration::from_secs(5);
#[cfg(windows)]
pub(crate) const SESSION_SHUTDOWN_BUDGET: Duration = Duration::from_secs(4);
const DESKTOP_STATE_FILE: &str = "desktop-state.json";
const DESKTOP_STATE_MAX_BYTES: u64 = 256 * 1024;
const DESKTOP_SERVER_ENV_MAX_BYTES: u64 = 256 * 1024;
const DESKTOP_MCP_HOST_PROFILE: &str = "host_code_mode";
const DESKTOP_MCP_HOST_BUDGET_SECS: &str = "55";
const DESKTOP_MCP_COMPACT_SCHEMAS: &str = "true";
static NEXT_STATE_TEMP_ID: AtomicU64 = AtomicU64::new(1);

type SharedSupervisor = Arc<Mutex<ProcessSupervisor>>;

#[derive(Clone)]
struct ChatGptActivityProbe {
    identity: ProjectRuntimeIdentity,
    adapter: WebCodexAdapter,
    runtime_source: crate::runtime_selection::RuntimeSource,
    runtime_selection_revision: u64,
}

pub struct AppState {
    core: Mutex<Option<DesktopCore>>,
    desktop_data_dir: crate::desktop_data_dir::DesktopDataDir,
    managed_instructions: Arc<crate::managed_instructions::ManagedInstructions>,
    ssh_resources: Mutex<crate::ssh_resources::SshResourcesManager>,
    published: Arc<RwLock<DesktopStateSnapshot>>,
    supervisor: SharedSupervisor,
    activity: ActivityLog,
    operations: OperationController,
    refresh_lock: tokio::sync::Mutex<()>,
    runner_settings_reader: Arc<Mutex<()>>,
    shutdown_signal: CancellationSignal,
    shutdown_started: AtomicBool,
    shutdown_complete: CancellationSignal,
    connections: ConnectionRuntimes,
    update_check: tokio::sync::Mutex<()>,
    updates: Arc<crate::updates::UpdateManager>,
}

include!("state/app_state.rs");
include!("state/desktop_core.rs");
include!("state/readiness.rs");
include!("state/persistence.rs");
include!("state/tunnel.rs");
include!("state/tests.rs");

#[cfg(test)]
#[path = "state/legacy_upgrade_tests.rs"]
mod legacy_upgrade_tests;

```

### Core Architecture Module: `apps/desktop/src-tauri/src/state/app_state.rs`
```
impl AppState {
    #[cfg(test)]
    pub fn new(data_dir: PathBuf, resource_dir: PathBuf) -> DesktopResult<Self> {
        let desktop_data_dir = crate::desktop_data_dir::DesktopDataDir {
            effective: data_dir,
            source: crate::desktop_data_dir::DesktopDataDirSource::Tauri,
            physical_resolution_changed: false,
        };
        Self::new_resolved(desktop_data_dir, resource_dir)
    }

    pub fn new_resolved(
        desktop_data_dir: crate::desktop_data_dir::DesktopDataDir,
        resource_dir: PathBuf,
    ) -> DesktopResult<Self> {
        let data_dir = desktop_data_dir.effective.clone();
        let managed_instructions = Arc::new(crate::managed_instructions::ManagedInstructions::new(
            data_dir.clone(),
        ));
        let updates = crate::updates::UpdateManager::new(data_dir.clone());
        let core = DesktopCore::new(data_dir, resource_dir)?;
        let published = Arc::clone(&core.published);
        let supervisor = Arc::clone(&core.supervisor);
        let activity = core.activity.clone();
        let connections = core.connections.clone();
        Ok(Self {
            core: Mutex::new(Some(core)),
            desktop_data_dir,
            managed_instructions,
            ssh_resources: Mutex::new(crate::ssh_resources::SshResourcesManager::default()),
            published,
            supervisor,
            connections,
            operations: OperationController::new(activity.clone()),
            refresh_lock: tokio::sync::Mutex::new(()),
            runner_settings_reader: Arc::new(Mutex::new(())),
            activity,
            shutdown_signal: CancellationSignal::new(),
            shutdown_started: AtomicBool::new(false),
            shutdown_complete: CancellationSignal::new(),
            update_check: tokio::sync::Mutex::new(()),
            updates,
        })
    }

    pub fn get_state(&self) -> DesktopStateSnapshot {
        let mut snapshot = self.runtime_state();
        snapshot.environment_setup = environment_invitation::setup_snapshot(&snapshot);
        snapshot.powershell_runtime = crate::platform::powershell_runtime_snapshot();
        snapshot
    }

    /// Runtime state for native observers. The full UI refreshes setup and shell details.
    pub(crate) fn runtime_state(&self) -> DesktopStateSnapshot {
        let mut snapshot = self
            .published
            .read()
            .unwrap_or_else(|poisoned| poisoned.into_inner())
            .clone();
        // Native services own persistent runtime observations. Desktop's process
        // registry must not overwrite them with absent or historical processes.
        if snapshot.persistent_environment.is_none() {
            if let Ok(mut supervisor) = self.supervisor.try_lock() {
                let mut server = snapshot.readiness.server.clone();
                let mut runner = snapshot.readiness.runner.clone();
                if supervisor
                    .snapshot(ProcessKey::LocalServer)
                    .is_some_and(|p| matches!(p.phase, ProcessPhase::Exited | ProcessPhase::Failed))
                {
                    server = ServerReadiness::Error;
                }
                if supervisor
                    .snapshot(ProcessKey::LocalRunner)
                    .is_some_and(|p| matches!(p.phase, ProcessPhase::Exited | ProcessPhase::Failed))
                {
                    runner = RunnerReadiness::Error;
                }
                if server != snapshot.readiness.server || runner != snapshot.readiness.runner {
                    snapshot.readiness = aggregate_readiness(
                        server,
                        runner,
                        snapshot.readiness.exposure.clone(),
                        snapshot.readiness.project.clone(),
                    );
                }
            }
            self.connections
                .project(&mut snapshot.connections, snapshot.readiness.runtime_ready);
        }
        match self.operations.observe() {
            Ok(current) => snapshot.current_operation = current,
            Err(error) => {
                snapshot.current_operation = None;
                snapshot
                    .component_errors
                    .insert(error.component(), error.clone());
                snapshot.runtime_error = Some(error);
            }
        }
        snapshot.activity_sequence = self.activity.latest_sequence();
        if snapshot.persistent_environment.is_none()
            && snapshot.openai_tunnel_config.source
                == crate::models::TunnelConfigSource::Environment
        {
            snapshot.openai_tunnel_config = crate::tunnel_config::environment_snapshot();
            snapshot.openai_tunnel_configured = snapshot.openai_tunnel_config.is_configured();
        }
        snapshot.regular_tunnel_available = true;
        snapshot
    }

    pub fn activity(&self) -> Vec<crate::activity::ActivityEntry> {
        self.activity.snapshot()
    }

    pub async fn inspect_project(&self, path: &str) -> DesktopResult<ProjectSelection> {
        inspect_project_path(path).await
    }

    pub async fn inspect_project_access(&self, path: &str) -> DesktopResult<ProjectInspection> {
        let project = inspect_project_path(path).await?;
        let settings = self.runner_settings().await?;
        let project_path = PathBuf::from(&project.path);
        let effective_roots = settings
            .file_access
            .effective_roots
            .iter()
            .map(PathBuf::from)
            .collect::<Vec<_>>();
        let allow_cwd_anywhere = settings.file_access.allow_cwd_anywhere;
        let authorization_required = tokio::task::spawn_blocking(move || {
            let canonical_project = project_path.canonicalize().map_err(|_| {
                DesktopError::new(
                    "project_unavailable",
                    "The selected project directory could not be resolved",
                    "Choose an existing directory that this account can access.",
                )
            })?;
            let canonical_roots = webcodex_runner_config::paths::canonicalize_usable_allowed_roots(
                &effective_roots,
                &canonical_project,
            );
            Ok::<_, DesktopError>(
                webcodex_runner_config::paths::validate_project_path_policy(
                    &canonical_project,
                    &canonical_roots,
                    allow_cwd_anywhere,
                )
                .is_err(),
            )
        })
        .await
        .map_err(|_| {
            desktop_state_unavailable("Project authorization inspection worker stopped")
        })??;
        Ok(ProjectInspection {
            project,
            authorization_required,
        })
    }

    pub async fn refresh_runtime_status(&self) -> DesktopResult<DesktopStateSnapshot> {
        if self.shutdown_signal.is_cancelled() {
            return Err(cancelled_error());
        }
        if let Some(current) = self.operations.observe()? {
            return Err(crate::operation::busy_error(&current));
        }
        if self.get_state().configuration_issue.is_some() {
            return Err(DesktopError::new(
                "configuration_migration_failed",
                "Configuration could not be migrated",
                "Open Diagnostics or explicitly restore the previous known-good configuration.",
            ));
        }

        let before_generation = self.get_state().state_generation;
        let _refresh_guard = self.refresh_lock.lock().await;
        if self.shutdown_signal.is_cancelled() {
            return Err(cancelled_error());
        }
        if let Some(current) = self.operations.observe()? {
            return Err(crate::operation::busy_error(&current));
        }
        // Coalesce overlapping background refreshes: if another refresh already
        // published a fresher snapshot while we waited, return it directly.
        if self.get_state().state_generation != before_generation {
            return Ok(self.get_state());
        }

        let cancellation =
            CancellationContext::new(CancellationSignal::new(), self.shutdown_signal.clone());
        let start_op_generation = self.operations.generation();

        enum RefreshPlan {
            Persistent {
                environment_id: String,
            },
            QuickShare,
            Unconfigured,
            NonPersistent {
                adapter: WebCodexAdapter,
                identity: RunnerRuntimeIdentity,
                server_env_file: Option<PathBuf>,
                project_identity: Option<ProjectRuntimeIdentity>,
                has_project: bool,
                autostart: bool,
            },
        }

        let plan = {
            let slot = self.core.lock().await;
            let Some(core) = slot.as_ref() else {
                return Err(self.operations.missing_core_error());
            };
            if let Some(environment_id) = core.config.persistent_environment.clone() {
                RefreshPlan::Persistent { environment_id }
            } else if core.snapshot.quick_share.is_some() {
                RefreshPlan::QuickShare
            } else if let Some(identity) = runner_identity_from_config(&core.config) {
                RefreshPlan::NonPersistent {
                    adapter: core.adapter.clone(),
                    identity,
                    server_env_file: core
                        .config
                        .runtime
                        .as_ref()
                        .and_then(|runtime| runtime.server_env_file.clone()),
                    project_identity: identity_from_config(&core.config),
                    has_project: core.config.project.is_some(),
                    autostart: runtime_autostart(&core.config),
                }
            } else {
                RefreshPlan::Unconfigured
            }
        };

        match plan {
     
```

### Core Architecture Module: `apps/desktop/src-tauri/src/state/cloudflare_connections.rs`
```
//! Private native control-plane adapter. Runtime credentials stay in Rust; only
//! the explicit OAuth handoff response can carry the newly issued client secret.
use super::*;
use serde::{Deserialize, Serialize, Serializer};
use webcodex_environment::{Secret, TunnelProvider};

mod gemini;
pub use gemini::GeminiConnectionRequest;

#[derive(Deserialize, Serialize)]
#[serde(tag = "action", rename_all = "snake_case", deny_unknown_fields)]
pub enum CloudflareConnectionRequest {
    Status {
        profile_id: String,
    },
    Start {
        profile_id: String,
        server_instance_id: String,
        expected_revision: u64,
        expected_generation: u64,
        expected_configuration_id: String,
    },
    Stop {
        profile_id: String,
        server_instance_id: String,
        process_generation: u64,
    },
    ConfigureOauth {
        profile_id: String,
        server_instance_id: String,
        process_generation: u64,
        redirect_uri: String,
        scopes: Vec<String>,
        #[serde(default)]
        replace: bool,
    },
}
impl CloudflareConnectionRequest {
    fn profile_id(&self) -> &str {
        match self {
            Self::Status { profile_id }
            | Self::Start { profile_id, .. }
            | Self::Stop { profile_id, .. }
            | Self::ConfigureOauth { profile_id, .. } => profile_id,
        }
    }

    fn stage(&self) -> &'static str {
        match self {
            Self::Status { .. } => "cloudflare_status",
            Self::Start { .. } => "cloudflare_start",
            Self::Stop { .. } => "cloudflare_stop",
            Self::ConfigureOauth { .. } => "cloudflare_oauth",
        }
    }
}

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct CloudflareConnectionStatus {
    // Older Servers omit this field. parse_status rejects the missing identity
    // before the observation can be displayed or used to authorize a mutation.
    #[serde(default)]
    pub configuration_id: String,
    pub profile_id: String,
    pub server_instance_id: String,
    pub process_generation: u64,
    pub lifecycle: String,
    pub public_origin: Option<String>,
    pub oauth_configured: bool,
    pub observed_authorization: bool,
    #[serde(default)]
    pub registration_available: bool,
    #[serde(default)]
    pub observed_tool_call: bool,
    pub configured_revision: u64,
    pub applied_revision: Option<u64>,
    pub local_target: String,
    pub reason_code: Option<String>,
}

impl CloudflareConnectionStatus {
    fn parse_status(bytes: &[u8], stage: &str, profile_id: &str) -> DesktopResult<Self> {
        let invalid = || unavailable_for(stage, profile_id, Some("invalid_response"));
        let status: Self = serde_json::from_slice(bytes).map_err(|_| invalid())?;
        if status.profile_id != profile_id
            || !matches!(
                status.lifecycle.as_str(),
                "stopped" | "starting" | "running" | "disconnected" | "error"
            )
        {
            return Err(invalid());
        }
        if status.configuration_id.is_empty() {
            return Err(DesktopError::new(
                "runtime_protocol_incompatible",
                "The local Server cannot identify the selected Cloudflare configuration",
                "Update the local Server to the Runtime bundled with this Desktop and refresh the connection.",
            )
            .with_stage(stage)
            .with_operation_context(None, None, Some(profile_id), None));
        }
        Ok(status)
    }

    fn check_materialized_revision(&mut self, revision: u64) {
        // Windows Server reads protected materializations. Preserve the observed
        // generation for Stop while the user applies the newer catalog revision.
        if cfg!(windows) && self.configured_revision < revision {
            self.reason_code = Some("cloudflare_restart_server_required".into());
            self.registration_available = false;
        }
    }
}

#[derive(Serialize)]
pub struct CloudflareOAuthHandoff {
    pub client_id: String,
    pub already_configured: bool,
    #[serde(serialize_with = "serialize_secret")]
    client_secret: Option<Secret>,
}
fn serialize_secret<S: Serializer>(
    value: &Option<Secret>,
    serializer: S,
) -> Result<S::Ok, S::Error> {
    match value {
        Some(secret) => serializer.serialize_some(secret.expose()),
        None => serializer.serialize_none(),
    }
}
#[derive(Serialize)]
#[serde(untagged)]
pub enum CloudflareConnectionResponse {
    Status(CloudflareConnectionStatus),
    OAuth(CloudflareOAuthHandoff),
}

fn unavailable() -> DesktopError {
    DesktopError::new(
        "cloudflare_control_unavailable",
        "The selected Cloudflare connection could not be controlled",
        "Check the local Server and refresh this connection before retrying.",
    )
    .with_component(crate::error::ErrorComponent::Tunnel)
}
fn unavailable_for(stage: &str, profile_id: &str, reason_code: Option<&str>) -> DesktopError {
    let mut error =
        unavailable()
            .with_stage(stage)
            .with_operation_context(None, None, Some(profile_id), None);
    if let Some(reason) = reason_code {
        error = error.with_reason_code(reason);
    }
    error
}
fn stale_revision(stage: &str, profile_id: &str) -> DesktopError {
    DesktopError::new(
        "cloudflare_revision_stale",
        "This Cloudflare connection changed before the control request completed",
        "Refresh the connection status to review the current configuration before retrying.",
    )
    .with_component(crate::error::ErrorComponent::Tunnel)
    .with_stage(stage)
    .with_reason_code("stale_fence")
    .with_operation_context(None, None, Some(profile_id), None)
}
fn requires_environment() -> DesktopError {
    DesktopError::new(
        "cloudflare_environment_required",
        "Cloudflare needs a persistent local Environment",
        "Use Runtime setup or repair to adopt the existing local Server first.",
    )
    .with_component(crate::error::ErrorComponent::Tunnel)
    .with_stage("cloudflare_preflight")
}

impl AppState {
    pub async fn cloudflare_connection(
        &self,
        request: CloudflareConnectionRequest,
    ) -> DesktopResult<CloudflareConnectionResponse> {
        let state = self.get_state();
        let expected_environment = state
            .persistent_environment
            .as_deref()
            .ok_or_else(requires_environment)?;
        if !state.topology.as_ref().is_some_and(|topology| {
            topology.experience == Experience::Full
                && matches!(topology.server, ServerTopology::Local)
        }) {
            return Err(requires_environment());
        }
        let store = environment::store()?;
        let saved = store
            .load_environment()
            .map_err(environment::desktop_error)?
            .ok_or_else(requires_environment)?;
        if saved.environment_id != expected_environment || !saved.request.local_server() {
            return Err(requires_environment());
        }
        let profile = webcodex_environment::cloudflare_tunnel_profile(&store, request.profile_id())
            .map_err(environment::desktop_error)?;
        if let CloudflareConnectionRequest::Start {
            expected_configuration_id,
            ..
        } = &request
        {
            if *expected_configuration_id != profile.configuration_id {
                return Err(stale_revision(request.stage(), &profile.profile_id));
            }
        }
        if profile.provider == TunnelProvider::Openai {
            return Err(unavailable());
        }
        // Never follow redirects or use a system proxy for private loopback auth.
        validate_control_origin(&profile.local_server_url)?;
        let client = reqwest::Client::builder()
            .no_proxy()
            .retry(reqwest::retry::never())
            .redirect(reqwest::redirect::Policy::none())
            .timeout(Duration::from_secs(5))
            .build()
            .map_err(|_| unavailable())?;
        let endpoint = format!(
            "{}/api/connections/cloudflare",
            profile.local_server_url.trim_end_matches('/')
        );
        let service_action =
            if profile.host_mode == webcodex_environment::TunnelHostMode::Standalone {
                match &request {
                    CloudflareConnectionRequest::Start {
                        server_instance_id,
                        expected_revision,
                        expected_generation,
                        ..
                    } => Some((
                        webcodex_environment::ServiceOperation::Start,
                        server_instance_id.as_str(),
                        Some(*expected_revision),
                        Some(*expected_generation),
                    )),
                    CloudflareConnectionRequest::Stop {
                        server_instance_id,
                        process_generation,
                        ..
                    } => Some((
                        webcodex_environment::ServiceOperation::Stop,
                        server_instance_id.as_str(),
                        None,
                        Some(*process_generation),
                    )),
                    _ => None,
                }
            } else {
                None
            };
        let bytes =
            if let Some((action, expected_instance, expected_revision, expected_generation)) =
                service_action
            {
                let status_request = CloudflareConnectionRequest::Status {
                    profile_id: profile.profile_id.clone(),
                };
                let observed = control_response(
                    &client,
                    &endpoint,
                    &profile.bootstrap_token,
                    &status_request,
                )
                .await?;
                let observed = CloudflareConnectionStatus::parse_status
```

### Core Architecture Module: `apps/desktop/src-tauri/src/state/cloudflare_connections/gemini.rs`
```
//! Interactive Desktop intent. Core owns the catalog and Server owns the process,
//! forwarding and OAuth discovery. Never infer success from saving the profile.
use super::*;
use webcodex_environment::{
    CloudflareProfileTarget, CloudflareTunnelProfileRequest, EnvironmentStore, NativeEnvironment,
    TunnelHostMode, TunnelProfileSnapshot,
};

#[derive(Deserialize)]
#[serde(deny_unknown_fields)]
pub struct GeminiConnectionRequest {
    environment_id: String,
    profile: Option<SelectedProfile>,
}

#[derive(Deserialize)]
#[serde(deny_unknown_fields)]
struct SelectedProfile {
    id: String,
    configuration_id: String,
    revision: u64,
}

impl AppState {
    pub async fn connect_gemini(
        &self,
        request: GeminiConnectionRequest,
    ) -> DesktopResult<DesktopStateSnapshot> {
        let (operation, cancel, mut core, baseline) = self
            .begin_operation(DesktopOperationKind::TunnelConfigUpdate, false)
            .await?;
        let result = async {
            cancel.check()?;
            if core.config.persistent_environment.as_deref() != Some(&request.environment_id)
                || !core.config.topology.as_ref().is_some_and(|t| {
                    t.experience == Experience::Full
                        && matches!(t.server, ServerTopology::Local)
                        && matches!(t.runner, RunnerTopology::Local)
                })
            {
                return Err(requires_environment());
            }
            let store = environment::store()?;
            core.tunnel_config
                .ensure_persistent_catalog_compatible(&store)?;
            if !core.snapshot.readiness.runtime_ready {
                core.resume_environment(&cancel).await?;
            }
            cancel.check()?;
            let profile = prepare_profile(&store, &request).await?;
            core.publish_snapshot();
            let id = &profile.profile_id;
            let observed = self
                .cloudflare_connection(CloudflareConnectionRequest::Status {
                    profile_id: id.clone(),
                })
                .await?;
            let CloudflareConnectionResponse::Status(status) = observed else {
                return Err(unavailable());
            };
            if status.configured_revision != profile.revision
                || profile.configuration_id.as_deref() != Some(status.configuration_id.as_str())
            {
                return Err(stale_revision("cloudflare_start", id));
            }
            if matches!(status.lifecycle.as_str(), "stopped" | "error") {
                cancel.check()?;
                // A user-scoped standalone host has the same per-user cache.
                // Boot and system accounts continue to use installed tools only.
                if profile.host_mode == TunnelHostMode::Standalone && profile.autostart {
                    let record = store
                        .load_environment()
                        .map_err(environment::desktop_error)?
                        .ok_or_else(requires_environment)?;
                    if record.environment_id != request.environment_id {
                        return Err(requires_environment());
                    }
                    if record.request.service_scope
                        == webcodex_environment::service::ServiceScope::User
                    {
                        if webcodex_environment::current_account()
                            .map_err(environment::desktop_error)?
                            .identity
                            != record.request.account.identity
                        {
                            return Err(requires_environment());
                        }
                        prepare_standalone_component(&core.adapter.binaries()?.webcodex, &cancel)
                            .await?;
                    }
                }
                // One mutation from a current observation; response loss never
                // causes a retry. The card subsequently polls only Status.
                self.cloudflare_connection(CloudflareConnectionRequest::Start {
                    profile_id: id.clone(),
                    server_instance_id: status.server_instance_id,
                    expected_revision: profile.revision,
                    expected_generation: status.process_generation,
                    expected_configuration_id: profile
                        .configuration_id
                        .clone()
                        .ok_or_else(requires_environment)?,
                })
                .await?;
            }
            core.get_state().await
        }
        .await;
        self.finish_operation(operation, cancel, core, baseline, result)
            .await
    }
}

async fn prepare_profile(
    store: &EnvironmentStore,
    request: &GeminiConnectionRequest,
) -> DesktopResult<TunnelProfileSnapshot> {
    let record = store
        .load_environment()
        .map_err(environment::desktop_error)?
        .ok_or_else(requires_environment)?;
    if record.environment_id != request.environment_id
        || !record.request.local_server()
        || !record.request.local_runner()
    {
        return Err(requires_environment());
    }
    let catalog = webcodex_environment::tunnel_profile_snapshots(store)
        .map_err(environment::desktop_error)?;
    let existing = match &request.profile {
        Some(target) => Some(
            catalog
                .iter()
                .find(|p| {
                    p.profile_id == target.id
                        && p.provider != TunnelProvider::Openai
                        && p.configuration_id.as_deref() == Some(&target.configuration_id)
                        && p.revision == target.revision
                })
                .ok_or_else(|| stale_revision("cloudflare_start", &target.id))?,
        ),
        None => None,
    };
    if let Some(profile) = existing {
        if profile.oauth_dynamic_registration_enabled {
            return Ok(profile.clone());
        }
    }
    let target = CloudflareProfileTarget {
        environment_id: request.environment_id.clone(),
        configuration_id: existing.and_then(|p| p.configuration_id.clone()),
    };
    // Create-only identity for the wizard default. Two concurrent first-time
    // connects cannot create two Quick profiles or adopt an intervening record.
    let id = existing.map_or("gemini-quick", |p| p.profile_id.as_str());
    let native = NativeEnvironment::new().map_err(environment::desktop_error)?;
    let result = native
        .configure_cloudflare_tunnel_profile(
            store,
            &CloudflareTunnelProfileRequest {
                profile_id: id,
                expected_target: Some(&target),
                expected_revision: existing.map(|p| p.revision),
                name: Some(existing.map_or("Gemini", |p| p.name.as_str())),
                provider: existing.map_or(TunnelProvider::CloudflareQuick, |p| p.provider.clone()),
                host_mode: existing.map_or(TunnelHostMode::Embedded, |p| p.host_mode),
                autostart: existing.map_or_else(
                    || {
                        !catalog
                            .iter()
                            .any(|p| p.provider != TunnelProvider::Openai && p.autostart)
                    },
                    |p| p.autostart,
                ),
                oauth_dynamic_registration_enabled: Some(true),
                token: None,
                ingress_port: None,
            },
        )
        .await
        .map_err(environment::desktop_error)?;
    Ok(result.profile)
}

async fn prepare_standalone_component(
    cli: &std::path::Path,
    cancel: &CancellationContext,
) -> DesktopResult<()> {
    use crate::webcodex::cli::{run_json_until, CliCommandContext};
    let prepared: bool = run_json_until(
        cli,
        &[
            "environment".into(),
            "prepare-cloudflared".into(),
            "--json".into(),
        ],
        None,
        false,
        CliCommandContext::new("cloudflare_start", "prepare-cloudflared"),
        cancel,
        Deadline::after(std::time::Duration::from_secs(170)),
    )
    .await
    .map_err(|error| {
        let reason = error
            .diagnostic_ref()
            .and_then(|d| d.reason_code.as_deref());
        if let Some(
            code @ ("cloudflare_network_unavailable"
            | "cloudflare_download_failed"
            | "cloudflare_proxy_invalid"
            | "cloudflare_storage_unavailable"
            | "cloudflare_version_unsupported"
            | "cloudflare_platform_unsupported"
            | "cloudflare_verification_failed"
            | "cloudflare_extraction_failed"
            | "cloudflare_binary_unavailable"),
        ) = reason
        {
            DesktopError::new(
                code,
                "The Cloudflare component could not be prepared",
                "Review the component diagnostic and reconnect.",
            )
            .with_stage("cloudflare_start")
        } else {
            error
        }
    })?;
    if !prepared {
        return Err(unavailable());
    }
    Ok(())
}

```

### Core Architecture Module: `apps/desktop/src-tauri/src/state/coding_agents.rs`
```
use super::*;
use crate::coding_agents::{CodingAgentRemove, CodingAgentStore, CodingAgentUpdate};

impl AppState {
    pub async fn save_coding_agent(
        &self,
        request: CodingAgentUpdate,
    ) -> DesktopResult<DesktopStateSnapshot> {
        self.mutate_coding_agents(request.target.clone(), move |store| {
            store.stage_update(request)
        })
        .await
    }

    pub async fn remove_coding_agent(
        &self,
        request: CodingAgentRemove,
    ) -> DesktopResult<DesktopStateSnapshot> {
        self.mutate_coding_agents(request.target.clone(), move |store| {
            store.stage_remove(&request.provider_id, request.expected_revision)
        })
        .await
    }

    async fn mutate_coding_agents<F>(
        &self,
        target: crate::webcodex::settings::SettingsTarget,
        change: F,
    ) -> DesktopResult<DesktopStateSnapshot>
    where
        F: FnOnce(&mut CodingAgentStore) -> DesktopResult<()> + Send + 'static,
    {
        let (operation, cancellation, mut core, baseline) = self
            .begin_operation(DesktopOperationKind::RunnerSettingsUpdate, false)
            .await?;
        let result = async {
            let runtime = core.runner_settings_runtime()?;
            crate::webcodex::settings::verify_target(&runtime, &target)?;
            let mut candidate = core.coding_agents.clone();
            let candidate = tokio::task::spawn_blocking(move || {
                change(&mut candidate)?;
                // Save is validation + desired-state commit, never a process restart.
                crate::webcodex::settings::reconcile_acp(&runtime, &candidate, true)?;
                candidate.commit()?;
                Ok::<_, DesktopError>(candidate)
            })
            .await
            .map_err(|_| desktop_state_unavailable("Coding Agent worker stopped"))??;
            core.coding_agents = candidate;
            core.get_state().await
        }
        .await;
        self.finish_operation(operation, cancellation, core, baseline, result)
            .await
    }
}

```

### Core Architecture Module: `apps/desktop/src-tauri/src/state/computer_native_smoke.rs`
```
//! Runs only in the explicitly built native smoke host, with isolated AppData.
use super::*;
use tauri::{AppHandle, Manager};
use webcodex_computer_control::{self as control, LocalControl};

fn wait_until(label: &str, mut check: impl FnMut() -> bool) {
    let deadline = std::time::Instant::now() + Duration::from_secs(20);
    while !check() {
        assert!(
            std::time::Instant::now() < deadline,
            "Computer native smoke: {label}"
        );
        std::thread::sleep(Duration::from_millis(40));
    }
}

fn menu(app: &AppHandle, id: impl Into<String>) {
    let id = id.into();
    let handle = app.clone();
    app.run_on_main_thread(move || crate::tray::handle_menu_event(&handle, &id))
        .unwrap();
}

pub(crate) fn exercise(app: &AppHandle) {
    use crate::computer_control::presentation::Presentation;
    use webcodex_environment::{
        EnvironmentMode, EnvironmentRecord, EnvironmentStore, RuntimeBinaries, SetupRequest,
        ENVIRONMENT_SCHEMA,
    };
    use windows_sys::Win32::UI::Input::KeyboardAndMouse::{
        keybd_event, KEYEVENTF_KEYUP, VK_ESCAPE,
    };
    use windows_sys::Win32::UI::WindowsAndMessaging::{
        CreateWindowExW, DefWindowProcW, DestroyWindow, GetForegroundWindow,
        GetWindowDisplayAffinity, GetWindowLongPtrW, SetForegroundWindow, SetWindowLongPtrW,
        GWLP_WNDPROC, GWL_EXSTYLE, WM_KEYUP, WS_EX_NOACTIVATE, WS_EX_TRANSPARENT,
        WS_OVERLAPPEDWINDOW, WS_VISIBLE,
    };
    static ESCAPE_RECEIVED: std::sync::atomic::AtomicBool =
        std::sync::atomic::AtomicBool::new(false);
    unsafe extern "system" fn keyboard_window_proc(
        window: windows_sys::Win32::Foundation::HWND,
        message: u32,
        wparam: usize,
        lparam: isize,
    ) -> isize {
        if message == WM_KEYUP && wparam == usize::from(VK_ESCAPE) {
            ESCAPE_RECEIVED.store(true, Ordering::Release);
        }
        DefWindowProcW(window, message, wparam, lparam)
    }

    let state = app.state::<AppState>();
    // Keep the unrelated service observer out of this private metadata fixture.
    // No Runtime is installed, adopted or started by this test.
    let _core = tauri::async_runtime::block_on(state.core.lock());
    let store =
        EnvironmentStore::open(webcodex_environment::default_environment_dir().unwrap()).unwrap();
    let exe = std::env::current_exe().unwrap();
    let environment_id = "computer-native-smoke";
    store
        .save_environment(&EnvironmentRecord {
            schema_version: ENVIRONMENT_SCHEMA,
            environment_id: environment_id.into(),
            request: SetupRequest {
                service_scope: webcodex_environment::service::ServiceScope::System,
                mode: EnvironmentMode::Join,
                server_url: "http://127.0.0.1:1".into(),
                project: None,
                runner: Some(true),
                runner_display_name: None,
                account: webcodex_environment::current_account().unwrap(),
                binaries: RuntimeBinaries {
                    cli: exe.clone(),
                    server: exe.clone(),
                    runner: exe,
                },
            },
            username: None,
            runner_client_id: None,
            projects: vec![],
            configured: true,
        })
        .unwrap();
    let dir = store.root().join("cu");
    std::fs::create_dir_all(&dir).unwrap();
    let gate = LocalControl::persistent(&dir).unwrap();
    control::serve(&dir, gate.clone()).unwrap();
    state.published.write().unwrap().persistent_environment = Some(environment_id.into());
    let settings = app.state::<Presentation>();
    assert!(!settings.controlling.load(Ordering::Acquire));
    wait_until("OS Escape listener installed automatically", || {
        settings.shortcut_ready.load(Ordering::Acquire)
    });
    assert!(app.get_webview_window("main").is_none());

    let initial = gate.snapshot().unwrap();
    wait_until("tray pause without a main WebView", || {
        menu(app, format!("tray.pause_computer:{}", initial.epoch));
        gate.snapshot().unwrap().paused
    });
    let paused = gate.snapshot().unwrap();
    assert!(
        LocalControl::persistent(&dir)
            .unwrap()
            .snapshot()
            .unwrap()
            .paused
    );
    assert!(gate.begin(true, None).is_err());
    let observation = gate.begin(false, None).unwrap();
    let observed = crate::computer_control::observe(&state.get_state()).unwrap();
    assert!(observed.state.paused && observed.state.observing);
    assert!(!observed.state.controlling);
    assert_eq!(
        crate::computer_control::status_key(Some(&observed.state)),
        "tray.computerPausedObserving"
    );
    drop(observation);
    wait_until("tray resume without a main WebView", || {
        menu(app, format!("tray.resume_computer:{}", paused.epoch));
        !gate.snapshot().unwrap().paused
    });
    // A queued click from the previous menu cannot resume a later local pause.
    let current = gate.snapshot().unwrap();
    gate.set_paused(&current.epoch, true).unwrap();
    menu(app, format!("tray.resume_computer:{}", paused.epoch));
    let fresh = crate::computer_control::observe(&state.get_state()).unwrap();
    assert!(fresh.state.paused);
    wait_until("fresh tray resume", || {
        menu(app, format!("tray.resume_computer:{}", fresh.state.epoch));
        !gate.snapshot().unwrap().paused
    });
    eprintln!("NATIVE_COMPUTER tray_pause_resume=passed main=absent observation=available stale_resume=rejected");

    crate::desktop_shell::show_main_window(app).unwrap();
    wait_until("own foreground window", || {
        app.get_webview_window("main").is_some_and(|window| {
            window.is_visible().unwrap_or(false)
                && window
                    .hwnd()
                    .is_ok_and(|hwnd| unsafe { GetForegroundWindow() } == hwnd.0)
        })
    });
    app.get_webview_window("main")
        .unwrap()
        .set_title("WebCodex Computer Control smoke")
        .unwrap();
    let foreground = unsafe { GetForegroundWindow() };
    let activity = gate.begin(true, None).unwrap();
    wait_until("native overlay on every attached monitor", || {
        app.available_monitors()
            .unwrap()
            .iter()
            .enumerate()
            .all(|(index, monitor)| {
                app.get_webview_window(&format!("computer-activity-{index}"))
                    .is_some_and(|window| {
                        window.is_visible().unwrap_or(false)
                            && window
                                .outer_position()
                                .is_ok_and(|position| position == *monitor.position())
                    })
            })
    });
    assert_eq!(
        unsafe { GetForegroundWindow() },
        foreground,
        "overlay stole keyboard focus"
    );
    let monitor_count = app.available_monitors().unwrap().len();
    assert!((1..=16).contains(&monitor_count));
    for index in 0..monitor_count {
        let overlay = app
            .get_webview_window(&format!("computer-activity-{index}"))
            .unwrap();
        let hwnd = overlay.hwnd().unwrap().0;
        let style = unsafe { GetWindowLongPtrW(hwnd, GWL_EXSTYLE) } as u32;
        assert_ne!(
            style & WS_EX_TRANSPARENT,
            0,
            "overlay must pass pointer input through"
        );
        assert_ne!(style & WS_EX_NOACTIVATE, 0, "overlay must not activate");
        let mut affinity = 0;
        assert_ne!(unsafe { GetWindowDisplayAffinity(hwnd, &mut affinity) }, 0);
        assert_eq!(affinity, 0x11, "overlay must be excluded from capture");
    }
    menu(app, "tray.lightweight");
    wait_until("activity overlay survives unloaded main", || {
        app.get_webview_window("main").is_none()
            && app
                .get_webview_window("computer-activity-0")
                .unwrap()
                .is_visible()
                .unwrap()
    });
    drop(activity);
    wait_until("activity overlay hides after input finishes", || {
        app.get_webview_window("computer-activity-0")
            .is_some_and(|window| !window.is_visible().unwrap())
    });
    eprintln!("NATIVE_COMPUTER overlay monitors={monitor_count} pointer=transparent focus=preserved capture=excluded main=absent");

    // A plain owned native window receives any unhandled keys. It contains no
    // WebView: the production shortcut must keep working with main unloaded.
    let (tx, rx) = std::sync::mpsc::sync_channel(1);
    app.run_on_main_thread(move || {
        let class: Vec<u16> = "STATIC\0".encode_utf16().collect();
        let title: Vec<u16> = "WebCodex Computer shortcut fixture\0"
            .encode_utf16()
            .collect();
        let window = unsafe {
            CreateWindowExW(
                0,
                class.as_ptr(),
                title.as_ptr(),
                WS_OVERLAPPEDWINDOW | WS_VISIBLE,
                120,
                120,
                360,
                120,
                std::ptr::null_mut(),
                std::ptr::null_mut(),
                std::ptr::null_mut(),
                std::ptr::null(),
            )
        };
        assert!(!window.is_null());
        assert_ne!(
            unsafe {
                SetWindowLongPtrW(
                    window,
                    GWLP_WNDPROC,
                    keyboard_window_proc as *const () as isize,
                )
            },
            0
        );
        unsafe { SetForegroundWindow(window) };
        tx.send(window as usize).unwrap();
    })
    .unwrap();
    let keyboard_target = rx.recv_timeout(Duration::from_secs(3)).unwrap();
    wait_until("own native window before global shortcut", || {
        (unsafe { GetForegroundWindow() }) as usize == keyboard_target
    });
    assert!(app.get_webview_window("main").is_none());
    // Computer's injected Escape must remain usable
```

### Core Architecture Module: `apps/desktop/src-tauri/src/state/connections.rs`
```
use super::*;
use crate::connection_id::TunnelProfileId;
use crate::connections::{
    ConnectionError, ConnectionHealth, ConnectionLifecycle, ConnectionsSnapshot,
    TunnelConnectionSnapshot,
};
use crate::tunnel_config::TunnelProfileRequest;
use serde::Deserialize;

#[cfg(test)]
mod tests;

#[derive(Clone, Copy, Deserialize, PartialEq, Eq)]
#[serde(rename_all = "snake_case")]
pub enum ConnectionAction {
    Start,
    Stop,
    Restart,
    Delete,
}

impl AppState {
    pub async fn resume_saved_connections(&self) -> DesktopResult<DesktopStateSnapshot> {
        let (operation, cancellation, mut core, baseline) = self
            .begin_operation(DesktopOperationKind::RegularTunnelStart, true)
            .await?;
        let result = async {
            if core.configuration_issue.is_some() || super::environment::migration_in_progress() {
                return Err(DesktopError::new(
                    "configuration_unavailable",
                    "Saved configuration is unavailable or being migrated",
                    "Resolve the configuration issue before reconnecting.",
                ));
            }
            core.autostart_connections(&cancellation).await?;
            core.get_state().await
        }
        .await;
        self.finish_operation(operation, cancellation, core, baseline, result)
            .await
    }

    pub async fn save_tunnel_profile(
        &self,
        request: TunnelProfileRequest,
    ) -> DesktopResult<DesktopStateSnapshot> {
        let (operation, cancellation, mut core, baseline) = self
            .begin_operation(DesktopOperationKind::TunnelConfigUpdate, false)
            .await?;
        let result = async {
            cancellation.check()?;
            if core.config.persistent_environment.is_some() {
                core.save_persistent_tunnel_profile(request, &cancellation)
                    .await?;
                return core.get_state().await;
            }

            let previous = core.tunnel_config.clone();
            let id = core
                .mutate_tunnel_config(move |config, path| config.update_profile(path, request))
                .await?;
            core.project_connections();
            core.publish_snapshot();
            let active =
                process_is_active(core.process_snapshot(ProcessKey::RegularTunnel(id)).await);
            if active && !core.tunnel_config.same_launch_as(&previous, id) {
                core.stop_connection_process(id)
                    .await
                    .map_err(tunnel_apply_error)?;
            }
            let enabled = core
                .tunnel_config
                .profiles()
                .iter()
                .any(|profile| profile.id == id.to_string() && profile.enabled);
            if enabled && core.snapshot.readiness.runtime_ready {
                core.start_connection_process(id, &cancellation)
                    .await
                    .map_err(tunnel_apply_error)?;
            }
            core.get_state().await
        }
        .await;
        self.finish_operation(operation, cancellation, core, baseline, result)
            .await
    }

    pub async fn tunnel_profile_action(
        &self,
        id: String,
        action: ConnectionAction,
    ) -> DesktopResult<DesktopStateSnapshot> {
        self.tunnel_profile_action_at_revision(id, action, None, None)
            .await
    }

    pub async fn tunnel_profile_action_at_revision(
        &self,
        id: String,
        action: ConnectionAction,
        expected_revision: Option<u64>,
        expected_configuration_id: Option<String>,
    ) -> DesktopResult<DesktopStateSnapshot> {
        let (operation, cancellation, mut core, baseline) = self
            .begin_operation(DesktopOperationKind::TunnelConfigUpdate, false)
            .await?;
        let result = async {
            cancellation.check()?;
            if core.config.persistent_environment.is_some() {
                core.persistent_tunnel_profile_action(
                    &id,
                    action,
                    expected_revision,
                    expected_configuration_id.as_deref(),
                    &cancellation,
                )
                .await?;
                return core.get_state().await;
            }

            let id = TunnelProfileId::try_from(id).map_err(|_| connection_missing())?;
            if !core
                .tunnel_config
                .profiles()
                .iter()
                .any(|profile| profile.id == id.to_string())
            {
                return Err(connection_missing());
            }
            match action {
                ConnectionAction::Start | ConnectionAction::Restart => {
                    core.mutate_tunnel_config(move |config, path| {
                        config.set_enabled(path, id, true)
                    })
                    .await?;
                    if matches!(action, ConnectionAction::Restart) {
                        core.stop_connection_process(id).await?;
                    }
                    core.start_connection_process(id, &cancellation).await?;
                }
                ConnectionAction::Stop => {
                    // Persist the user's stop intent before touching the owned process.
                    core.mutate_tunnel_config(move |config, path| {
                        config.set_enabled(path, id, false)
                    })
                    .await?;
                    core.stop_connection_process(id).await?;
                }
                ConnectionAction::Delete => {
                    // A failed stop must retain both identity and secret for recovery.
                    core.stop_connection_process(id).await?;
                    core.mutate_tunnel_config(move |config, path| config.remove(path, id))
                        .await?;
                    core.connections.remove(id);
                }
            }
            core.get_state().await
        }
        .await;
        self.finish_operation(operation, cancellation, core, baseline, result)
            .await
    }
}

impl DesktopCore {
    pub(super) async fn mutate_tunnel_config<T: Send + 'static>(
        &mut self,
        change: impl FnOnce(&mut TunnelConfig, &Path) -> DesktopResult<T> + Send + 'static,
    ) -> DesktopResult<T> {
        let mut config = self.tunnel_config.clone();
        let path = self.data_dir.join("secrets/tunnel-config.json");
        let (config, result) = tokio::task::spawn_blocking(move || {
            let result = change(&mut config, &path)?;
            Ok::<_, DesktopError>((config, result))
        })
        .await
        .map_err(|_| {
            DesktopError::new(
                "tunnel_config_unavailable",
                "Connection settings could not be saved",
                "Refresh Desktop before retrying.",
            )
        })??;
        self.tunnel_config = config;
        Ok(result)
    }

    async fn save_persistent_tunnel_profile(
        &mut self,
        request: TunnelProfileRequest,
        cancellation: &CancellationContext,
    ) -> DesktopResult<()> {
        cancellation.check()?;
        let store = super::environment::store()?;
        self.tunnel_config
            .ensure_persistent_catalog_compatible(&store)?;
        let profiles = webcodex_environment::tunnel_profile_snapshots(&store)
            .map_err(super::environment::desktop_error)?;
        let profile_id = request
            .id
            .clone()
            .unwrap_or_else(|| TunnelProfileId::new().to_string());
        let existing = profiles
            .iter()
            .find(|profile| profile.profile_id == profile_id);
        if request.id.is_some() && existing.is_none() {
            return Err(connection_missing());
        }
        if request.provider != webcodex_environment::TunnelProvider::Openai {
            let saved = store
                .load_environment()
                .map_err(super::environment::desktop_error)?;
            if saved.as_ref().map(|record| record.environment_id.as_str())
                != self.config.persistent_environment.as_deref()
            {
                return Err(DesktopError::new(
                    "environment_changed",
                    "The saved Environment changed",
                    "Refresh Runtime setup before saving this connection.",
                ));
            }
            if !self.config.topology.as_ref().is_some_and(|topology| {
                topology.experience == Experience::Full
                    && matches!(topology.server, ServerTopology::Local)
            }) {
                return Err(DesktopError::new(
                    "cloudflare_environment_required",
                    "Cloudflare needs a persistent local Environment",
                    "Use Runtime setup or repair first.",
                ));
            }
            let token = request
                .cloudflare_token
                .map(webcodex_environment::Secret::new);
            let native = webcodex_environment::NativeEnvironment::new()
                .map_err(super::environment::desktop_error)?;
            native
                .configure_cloudflare_tunnel_profile(
                    &store,
                    &webcodex_environment::CloudflareTunnelProfileRequest {
                        expected_target: request.expected_target.as_ref(),
                        oauth_dynamic_registration_enabled: request
                            .oauth_dynamic_registration_enabled,
                        profile_id: &profile_id,
                        name: Some(&request.name),
                        host_mode: request.host_mode,
                        autostart: request.autostart,
                        expected_revision: request.expected_revision,
                        provider: request.provider,
                        token: token.as_ref(),
                        ingress_port: None,
                    },
  
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1122** (2026-10-13): **A Potential OAuth consent form input collision — request for maintainer feedback**
  *Symptoms*: ## Description While reviewing the OAuth authorization flow, I noticed that parameters from the original authorization request appear to be carried into hidden form fields.  I'm wondering whether, under certain conditions, these parameters could interfere with user-controlled form inputs.  For example, this might cause an explicit consent decision to be interpreted differently from what the user selected, or an optional permission to be treated as selected when it was not.  I don't currently have sufficient evidence to assess whether this issue is practically exploitable or how significant its security impact might be.  For that reason, I haven't submitted a private security report. However, considering the potential implications, I've also held off on opening a public PR.  ## Questions  I'd appreciate the maintainers' thoughts on a few points:  1. Is this a genuine bug, or is the behavior already handled by existing validation? 2. If it is a bug, do you think it warrants a fix? 3. Given the potential security implications, would you prefer a regular public PR or private coordination before submitting the fix? Additional context  I've prepared a tentative fix with regression tests in my fork, but I haven't opened a PR yet.  I'd be happy to share the implementation or provide more details if needed.  Thanks for taking a look! 

- **Issue #1043** (2026-10-11): **[Bug][Local MCP] tools/list rejects composite tool descriptions over 4 KiB (invalid_provider_tools)**
  *Symptoms*: ## Summary / 问题概述  WebCodex Desktop v0.4.6 rejects a functioning third-party stdio MCP provider's entire `tools/list` inventory when any single tool's `description` exceeds 4,096 bytes. The result is a generic `invalid_provider_tools` error, even though the provider initializes and its tools can be enumerated by an independent MCP client.  中文简述：WebCodex v0.4.6 的本地 MCP 网关将单个工具描述限制为 4 KiB。一个正常运行的复合工具 MCP Server（DaVinci Resolve MCP）有多项描述超过此上限，导致全部 37 个工具无法通过 WebCodex 被发现。仅缩短 description、保留全部工具和 Schema 后，工具发现成功。  ## Evidence status and AI disclosure  **This issue was drafted and posted by an AI assistant at the user's explicit request.** The assistant inspected the pinned WebCodex source and analyzed diagnostic results supplied by the user. **The real Windows/WebCodex reproduction and proxy A/B tests were performed by the user, not independently run by the assistant.** Source analysis supports the likely root cause described below; there has not been a test against current `main`.  ## Environment  - WebCodex Desktop / Server / Runner: **v0.4.6**, aligned at commit `5072608fe74b2bfa6e8f208515c04242f475582f` (from the user's diagnostics). - OS: Windows (local Desktop and Runner). - Transport: local `stdio` MCP provider, configured through WebCodex Desktop / `runner.toml`. - Third-party provider: [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) **v4.10.4**, default Python `src/server.py` composite-tool mode. - Target application: DaVinci Resolv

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

### Incident Patch 1: `e881bd2b` (2026-12-28)
**Commit Message**: fix(tunnel): recover standalone legacy macOS owner safely (#1520)

**File**: `crates/webcodex-environment/src/tunnel_process.rs` (modified, +23/-0)
```diff
@@ -52,3 +52,26 @@ pub fn unix_owner_absent(pid: u32, started: Option<u64>) -> bool {
         false
     }
 }
+
+/// A boot session is shared by every process on this host until reboot.
+#[cfg(target_os = "macos")]
+pub fn macos_boot_session() -> Option<uuid::Uuid> {
+    let mut bytes = [0u8; 37];
+    let mut len = bytes.len();
+    // SAFETY: read-only query with a bounded output buffer and its exact size.
+    let rc = unsafe {
+        libc::sysctlbyname(
+            c"kern.bootsessionuuid".as_ptr(),
+            bytes.as_mut_ptr().cast(),
+            &mut len,
+            std::ptr::null_mut(),
+            0,
+        )
+    };
+    if rc != 0 || len != bytes.len() || bytes[36] != 0 {
+        return None;
+    }
+    uuid::Uuid::try_parse_ascii(&bytes[..36])
+        .ok()
+        .filter(|id| !id.is_nil())
+}
```

**File**: `crates/webcodex-openai-tunnel/src/run_fence.rs` (modified, +9/-0)
```diff
@@ -274,6 +274,15 @@ fn read(path: &Path) -> Result<Option<RunIdentity>, &'static str> {
     }
     Ok(Some(identity))
 }
+/// Open the current marker for host-specific metadata in the restart
+/// callback. The caller must hold the identity lock for the entire check.
+#[cfg(target_os = "macos")]
+pub fn open_active_marker(root: &Path, origin: &str, tunnel: &str) -> std::io::Result<File> {
+    private_options()
+        .write(false)
+        .open(paths(root, origin, tunnel).0)
+}
+
 impl RunFence {
     pub fn acquire(root: &Path, origin: &str, tunnel: &str) -> Result<Self, &'static str> {
         let (path, mut lock) = lock(root, origin, tunnel)?;
```

**File**: `docs/CLI.md` (modified, +12/-0)
```diff
@@ -505,6 +505,18 @@ PID. Other managers currently fail closed when an exact PID cannot be verified.
 restart fence or replay a write. Readiness schema v1 gains optional `state` and `diagnostic`
 metadata; older files remain readable, with unavailable state omitted.
 
+### Standalone OpenAI Tunnel after a macOS upgrade
+
+Retry `webcodex server tunnel --provider openai --env-file <env> --json` with the original
+Tunnel ID, local endpoint and credentials. For `tunnel_restart_uncertain`, check the optional
+`recovery_detail` and `next_action` fields.
+
+- `tunnel_owner_active` means ownership may still be held. Stop only a confirmed Tunnel through its normal lifecycle.
+- `tunnel_owner_reboot_required` means the v3 marker lacks a process start time. This attempt recorded the current boot session on that marker. Wait for the PID to clear or reboot this Mac **after this observation**, then repeat the command. A different boot proves the old process exited even if the PID was reused. The same binding and valid receipts are still required.
+- `tunnel_owner_unverifiable` means boot evidence is unavailable or invalid. Wait for natural exit and retry. Never kill an unfamiliar process by PID.
+
+Keep the marker, lock and receipt journal intact. Reconcile uncertain effects separately without replaying them. Standalone recovery needs no Environment or Profile.
+
 ### Guarded Tunnel recovery
 
 `webcodex environment recover-tunnel primary --environment-dir /absolute/environment --json`
```

**File**: `docs/CLI.zh-CN.md` (modified, +11/-0)
```diff
@@ -411,6 +411,17 @@ Linux/macOS 托管服务需要匹配服务管理器的当前 PID；暂不能验
 `tunnel_restart_uncertain` 需要先核对历史执行效果；诊断不会重放写操作。
 readiness v1 增加可选的 `state`、`diagnostic` 字段，旧文件仍可读取，缺失状态保持未知。
 
+### macOS 升级后的独立 OpenAI Tunnel 恢复
+
+沿用原 Tunnel ID、本地地址和凭据，运行 `webcodex server tunnel --provider openai --env-file <env> --json`。
+遇到 `tunnel_restart_uncertain` 时，查看可选的 `recovery_detail` 和 `next_action`。
+
+- `tunnel_owner_active` 表示可能仍有进程持有所有权。只通过正常流程停止已确认的 Tunnel。
+- `tunnel_owner_reboot_required` 表示 v3 marker 缺少进程启动时间，本次已在该 marker 上记录系统启动会话。等待该 PID 空出，或在**本次记录之后**重启这台 Mac，再执行原命令。即使 PID 再次被复用，启动会话变化也能证明旧进程已退出。原 binding 和收据仍须通过校验。
+- `tunnel_owner_unverifiable` 表示启动会话证据不可用或无效。等待进程自然退出后重试，不要按 PID 终止陌生进程。
+
+完整保留 marker、锁和收据日志。单独核对不确定操作的结果，切勿重放。独立恢复无需 Environment 或 Profile。
+
 ### 单 Profile 受控恢复
 
 `webcodex environment recover-tunnel primary --environment-dir /absolute/environment --json`
```

**File**: `src/project_entry_openai_tunnel.rs` (modified, +109/-1)
```diff
@@ -14,6 +14,8 @@ use webcodex_openai_tunnel::{
 #[derive(Clone, Copy)]
 pub(crate) enum OpenAiTunnelRecovery {
     Durable,
+    // Unmanaged server tunnel can retain a boot observation for legacy v3 runs.
+    Standalone,
     // Each share owns a fresh local credential. Preserve manual reconciliation
     // after uncertainty rather than permanently binding this Tunnel to one share.
     TemporaryShare,
@@ -120,6 +122,25 @@ impl OpenAiTunnel {
             OpenAiTunnelRecovery::Durable => client
                 .with_restart_recovery(root, current_owner_started(), owner_absent)
                 .map_err(tunnel_recovery_error),
+            OpenAiTunnelRecovery::Standalone => {
+                let mut detail = None;
+                client
+                    .with_restart_recovery(root, current_owner_started(), |identity| {
+                        detail = standalone_owner_blocker(root, &prerequisites.tunnel_id, identity);
+                        detail.is_none()
+                    })
+                    .map_err(|code| {
+                        let code = detail.unwrap_or(code);
+                        match owner_recovery_action(code) {
+                            Some(action) => ProductError::new(
+                                code,
+                                "Previous Tunnel owner exit is unconfirmed",
+                                Some(action),
+                            ),
+                            None => tunnel_recovery_error(code),
+                        }
+                    })
+            }
         }
     }
 
@@ -346,6 +367,84 @@ fn acquire_guard(
         .map_err(|_| tunnel_error(Error::Uncertain))
 }
 
+fn standalone_owner_blocker(
+    _root: &Path,
+    _tunnel: &str,
+    identity: &webcodex_openai_tunnel::run_fence::RunIdentity,
+) -> Option<&'static str> {
+    if owner_absent(identity) {
+        return None;
+    }
+    #[cfg(target_os = "macos")]
+    if identity.owner_started.is_none() {
+        let boot = webcodex_environment::tunnel_process::macos_boot_session();
+        return match boot.and_then(|id| legacy_marker_predates_boot(_root, _tunnel, identity, id)) {
+            Some(true) => None,
+            Some(false) => Some("tunnel_owner_reboot_required"),
+            None => Some("tunnel_owner_unverifiable"),
+        };
+    }
+    Some("tunnel_owner_active")
+}
+
+/// Called under the restart lock after binding validation. A v3 run observed
+/// during another boot cannot still own a process on this host. Never infer
+/// this from a free lock, file dates or the current occupant of the PID.
+/// The create-only attribute follows the marker into its archive. Its digest
+/// binds the boot UUID to the exact run and detects damaged or stale evidence.
+#[cfg(target_os = "macos")]
+fn legacy_marker_predates_boot(
+    root: &Path,
+    tunnel: &str,
+    identity: &webcodex_openai_tunnel::run_fence::RunIdentity,
+    boot: uuid::Uuid,
+) -> Option<bool> {
+    use sha2::{Digest, Sha256};
+    use std::os::fd::AsRawFd;
+    if identity.version != 3
+        || identity.owner_started.is_some()
+        || !(1..=i32::MAX as u32).contains(&identity.owner_pid)
+        || boot.is_nil()
+    {
+        return None;
+    }
+    let file =
+        webcodex_openai_tunnel::run_fence::open_active_marker(root, OPENAI_CONTROL_PLANE, tunnel)
+            .ok()?;
+    let fd = file.as_raw_fd();
+    let key = c"org.webcodex.tunnel.boot.v1".as_ptr();
+    let run = serde_json::to_vec(identity).ok()?;
+    let digest = |id: &[u8]| Sha256::new().chain_update(&run).chain_update(id).finalize();
+    let mut saved = [0u8; 16 + 32];
+    // SAFETY: the descriptor stays open, the name is NUL-terminated and both
+    // xattr calls use exactly the size of the live buffer.
+    let n = unsafe { libc::fgetxattr(fd, key, saved.as_mut_ptr().cast(), saved.len(), 0, 0) };
+    if n == saved.len() as isize {
+        let (old, checksum) = saved.split_at(16);
+        if old == [0; 16] || digest(old).as_slice() != checksum {
+            return None;
+        }
+        return Some(old != boot.as_bytes());
+    }
+    if n != -1 || std::io::Error::last_os_error().raw_os_error() != Some(libc::ENOATTR) {
+        return None;
+    }
+    saved[..16].copy_from_slice(boot.as_bytes());
+    saved[16..].copy_from_slice(&digest(boot.as_bytes()));
+    // SAFETY: same buffer and descriptor as above. Never replace existing evidence.
+    let rc = unsafe {
+        libc::fsetxattr(
+            fd,
+            key,
+            saved.as_ptr().cast(),
+            saved.len(),
+            0,
+            libc::XATTR_CREATE,
+        )
+    };
+    (rc == 0 && file.sync_all().is_ok()).then_some(false)
+}
+
 fn current_owner_started() -> Option<u64> {
     #[cfg(windows)]
     {
@@ -435,6 +534,15 @@ fn missing_configuration() -> ProductError {
         Some("Select a Tunnel and supply its Restricted runtime key with Tunnels Read + Use."),
     )
 }
+pub(super) fn owner_recovery_actio
```

**File**: `src/project_entry_openai_tunnel_tests.rs` (modified, +118/-27)
```diff
@@ -1,12 +1,14 @@
 use super::*;
 
+const FIXTURE_TUNNEL: &str = "tunnel_0123456789abcdef0123456789abcdef";
+
 fn prepared_client(
     root: &Path,
     credential: &str,
     recovery: OpenAiTunnelRecovery,
 ) -> Result<(TunnelClient, webcodex_openai_tunnel::run_fence::RunFence), ProductError> {
     let prerequisites = OpenAiTunnelPrerequisites::bound(
-        "tunnel_0123456789abcdef0123456789abcdef".into(),
+        FIXTURE_TUNNEL.into(),
         "fixture-control".into(),
         ControlPlaneProxy::Direct,
     )?;
@@ -46,7 +48,7 @@ fn durable_binding_change_reports_exact_cause_and_preserves_history() {
             })
             .collect();
         let prerequisites = OpenAiTunnelPrerequisites::bound(
-            "tunnel_0123456789abcdef0123456789abcdef".into(),
+            FIXTURE_TUNNEL.into(),
             "fixture-control".into(),
             ControlPlaneProxy::Direct,
         )
@@ -476,29 +478,118 @@ async fn dropping_owner_retains_restart_marker() {
 #[test]
 fn durable_restart_archives_reused_pid_only_after_lock_release() {
     use webcodex_openai_tunnel::run_fence::RunIdentity;
-    let tmp = tempfile::tempdir().unwrap();
-    let root = tmp.path().canonicalize().unwrap();
-    let start = || prepared_client(&root, "fixture-local", OpenAiTunnelRecovery::Durable);
-    let (client, guard) = start().unwrap();
-    let marker = guard.path().to_owned();
-    let read = || serde_json::from_slice::<RunIdentity>(&std::fs::read(&marker).unwrap()).unwrap();
-    let mut prior = read();
-    let birth = prior.owner_started.unwrap();
-    assert_eq!(Some(birth), current_owner_started());
-    drop(client);
-    drop(guard);
-    assert!(start().is_err(), "same live process still owns the marker");
-    prior.owner_started = Some(birth - 1);
-    let stale = serde_json::to_vec(&prior).unwrap();
-    std::fs::write(&marker, &stale).unwrap();
-    let (client, guard) = start().unwrap();
-    assert_ne!(read().run_id, prior.run_id);
-    assert_eq!(read().owner_started, Some(birth));
-    assert_eq!(
-        std::fs::read(marker.with_extension("active.recovered").join(prior.run_id)).unwrap(),
-        stale
-    );
-    assert!(start().is_err(), "another owner cannot acquire the lock");
-    drop(client);
-    guard.finish().unwrap();
+    for recovery in [
+        OpenAiTunnelRecovery::Durable,
+        OpenAiTunnelRecovery::Standalone,
+    ] {
+        let tmp = tempfile::tempdir().unwrap();
+        let root = tmp.path().canonicalize().unwrap();
+        let start = || prepared_client(&root, "fixture-local", recovery);
+        let (client, guard) = start().unwrap();
+        let marker = guard.path().to_owned();
+        let read =
+            || serde_json::from_slice::<RunIdentity>(&std::fs::read(&marker).unwrap()).unwrap();
+        let mut prior = read();
+        let birth = prior.owner_started.unwrap();
+        assert_eq!(Some(birth), current_owner_started());
+        drop(client);
+        drop(guard);
+        assert!(start().is_err(), "same live process still owns the marker");
+        let standalone =
+            || prepared_client(&root, "fixture-local", OpenAiTunnelRecovery::Standalone);
+        assert_eq!(standalone().err().unwrap().code, "tunnel_owner_active");
+        prior.owner_started = Some(birth - 1);
+        let stale = serde_json::to_vec(&prior).unwrap();
+        std::fs::write(&marker, &stale).unwrap();
+        let (client, guard) = start().unwrap();
+        assert_ne!(read().run_id, prior.run_id);
+        assert_eq!(read().owner_started, Some(birth));
+        assert_eq!(
+            std::fs::read(marker.with_extension("active.recovered").join(prior.run_id)).unwrap(),
+            stale
+        );
+        assert!(start().is_err(), "another owner cannot acquire the lock");
+        drop(client);
+        guard.finish().unwrap();
+    }
+}
+
+#[cfg(target_os = "macos")]
+#[test]
+fn legacy_v3_restart_requires_exit_or_an_exact_previous_boot_observation() {
+    use sha2::{Digest, Sha256};
+    use std::fs;
+    use webcodex_openai_tunnel::run_fence::RunIdentity;
+    let boot = webcodex_environment::tunnel_process::macos_boot_session().unwrap();
+    let standalone = OpenAiTunnelRecovery::Standalone;
+    for previous_boot in [false, true] {
+        let temp = tempfile::tempdir().unwrap();
+        let root = temp.path().canonicalize().unwrap();
+        let start = || prepared_client(&root, "local", standalone);
+        let (client, guard) = start().unwrap();
+        let marker = guard.path().to_owned();
+        let lock = marker.with_extension("lock");
+        let journal = marker.with_extension("receipts");
+        let history = fs::read(&lock).unwrap();
+        assert_eq!(start().err().unwrap().code, "tunnel_owner_active");
+        drop((client, guard));
+        let mut old: RunIdentity = serde_json::from_slice(&fs::read(&marker).unwrap()).unwrap();
+        old.owner_started = None;
+        let legacy = serde_json::to_vec(&old).unwrap();
+ 
```

**File**: `src/project_entry_regular_tunnel.rs` (modified, +47/-5)
```diff
@@ -78,11 +78,16 @@ async fn run_regular_server_tunnel_inner(
     };
     let deadline = Instant::now() + REGULAR_TUNNEL_STARTUP_TIMEOUT;
     let mcp_endpoint = mcp_url(&local_server_url);
+    let managed = std::env::var_os("WEBCODEX_TUNNEL_PROFILE_ID").is_some();
     let Some(mut tunnel) = start_openai_tunnel_with_stop(
         &prerequisites,
         &mcp_endpoint,
         &options.bootstrap_token,
-        OpenAiTunnelRecovery::Durable,
+        if managed {
+            OpenAiTunnelRecovery::Durable
+        } else {
+            OpenAiTunnelRecovery::Standalone
+        },
         deadline,
         &mut stop,
     )
@@ -93,7 +98,6 @@ async fn run_regular_server_tunnel_inner(
 
     // Managed profiles use explicit Copy ID controls; concurrent starts must not
     // race over the user's clipboard. Keep CLI handoff for an unmanaged invocation.
-    let managed = std::env::var("WEBCODEX_TUNNEL_PROFILE_ID").is_ok();
     let clipboard = copy_text_to_clipboard(&prerequisites.tunnel_id, !managed).await;
     let mut ready = machine_regular_tunnel_ready_event(clipboard);
     let health = tunnel.health();
@@ -254,14 +258,26 @@ fn machine_regular_tunnel_ready_event(clipboard: ClipboardCopyOutcome) -> Value
 }
 
 fn machine_regular_tunnel_failure_event(error: &ProductError) -> Value {
-    let (failure_stage, reason_code) = tunnel_failure_evidence(&error.code);
-    json!({
+    // Desktop v1 allowlists the original stage/reason pair. Only project
+    // static recovery guidance, never arbitrary ProductError text.
+    let action = super::openai_tunnel_service::owner_recovery_action(error.code);
+    let (failure_stage, reason_code) = tunnel_failure_evidence(if action.is_some() {
+        "tunnel_restart_uncertain"
+    } else {
+        error.code
+    });
+    let mut event = json!({
         "event": "failure",
         "schema_version": 1,
         "provider": "openai",
         "failure_stage": failure_stage,
         "reason_code": reason_code,
-    })
+    });
+    if let Some(action) = action {
+        event["recovery_detail"] = json!(error.code);
+        event["next_action"] = json!(action);
+    }
+    event
 }
 
 fn tunnel_failure_evidence(code: &str) -> (&'static str, &'static str) {
@@ -501,6 +517,32 @@ mod tests {
         assert!(!encoded.contains("Bearer"));
     }
 
+    #[test]
+    fn owner_failure_keeps_v1_reason_and_only_adds_static_guidance() {
+        for code in [
+            "tunnel_owner_reboot_required",
+            "tunnel_owner_unverifiable",
+            "tunnel_owner_active",
+            "tunnel_restart_uncertain",
+        ] {
+            let event = machine_regular_tunnel_failure_event(&ProductError::new(
+                code,
+                "private",
+                Some("private"),
+            ));
+            assert_eq!(event["failure_stage"], "tunnel_recovery");
+            assert_eq!(event["reason_code"], "tunnel_restart_uncertain");
+            if code == "tunnel_restart_uncertain" {
+                assert!(event.get("recovery_detail").is_none());
+                assert!(event.get("next_action").is_none());
+            } else {
+                assert_eq!(event["recovery_detail"], code);
+                assert!(event["next_action"].is_string());
+            }
+            assert!(!event.to_string().contains("private"));
+        }
+    }
+
     #[test]
     fn machine_failure_preserves_exact_binding_diagnostics_without_private_context() {
         for code in [
```

#### Recent Merged Pull Requests:
- **PR #1520** (2026-12-28): fix(tunnel): recover standalone legacy macOS owner safely (@yyjeqhc)
- **PR #1517** (2026-12-27): feat(mcp): support opt-in Job terminal events (@swjnxyf)
- **PR #1511** (2026-12-18): Stabilize Desktop UI, ACP startup and project port tests after v0.5.2 readiness failures (@yyjeqhc)
- **PR #1510** (2026-12-18): fix(windows): guard Desktop replacement and reconcile Runtime startup (@yyjeqhc)
- **PR #1509** (2026-12-18): fix(mcp): mirror JSON for Claude Custom Connector requests (@yyjeqhc)
- **PR #1506** (2026-12-17): fix(mcp): accept cached ChatGPT diagnostic names before canonical admission (@qbcyt)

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

## X. tunnel): recover standalone legacy macOS owner safely

**RULE**:
When implementing operations in `crates/webcodex-environment/src/tunnel_process.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yyjeqhc/webcodex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e881bd2b`: tunnel): recover standalone legacy macOS owner safely. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/webcodex-environment/src/tunnel_process.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:

/// A boot session is shared by every process on this host until reboot.
#[cfg(target_os = "macos")]
pub fn macos_boot_session() -> Option<uuid::Uuid> {
    let mut bytes = [0u8; 37];
    let mut len = bytes.len();
    // SAFETY: read-only query with a bounded output buffer and its exact size.
    let rc = unsafe {
        libc::sysctlbyname(
            c"kern.bootsessionuuid".as_ptr(),
            bytes.as_mut_ptr().cast(),
            &mut len,
            std::ptr::null_mut(),
            0,
        )
    };
    if rc != 0 || len != bytes.len() || bytes[36] != 0 {
        return None;
    }
    uuid::Uuid::try_parse_ascii(&bytes[..36])
        .ok()
        .filter(|id| !id.is_nil())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e881bd2b` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
