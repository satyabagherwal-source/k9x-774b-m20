# Domain G — Architecture Intelligence: Architecture Intelligence: yyjeqhc-webcodex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "yyjeqhc-webcodex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T18:52:38.797Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yyjeqhc-webcodex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yyjeqhc-webcodex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T18:52:38.797Z`  
> **Learning ID**: `LEARN-EVO-yyjeqhc-webcodex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), B (Product Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from yyjeqhc-webcodex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/yyjeqhc-webcodex-learnings.md`  
> **Source**: github ([https://github.com/yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex))  
> **Source Version**: `0474f790`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-12T18:52:19.028Z  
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
> **Harvest Timestamp**: 2026-12-12T18:52:19.020Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `yyjeqhc/webcodex`
- **Description**: Give cloud AI agents a real development environment on your own machines.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 2618 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: Cargo.toml, README.md, Dockerfile.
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

### Incident Patch 1: `11ebfea7` (2026-12-12)
**Commit Message**: fix(process): bound suspended Windows launches and track unconfirmed cleanup (#1493)

**File**: `.github/workflows/ci.yml` (modified, +2/-0)
```diff
@@ -803,6 +803,8 @@ jobs:
           retention-days: 7
       - name: Run Windows library and CLI tests
         run: cargo test --locked -p webcodex-runner-config -p webcodex-process -p webcodex-cli
+      - name: Verify suspended child cleanup before and after Job Object assignment
+        run: cargo test --locked -p webcodex-process --lib windows::tests::failed_start_kills_both_unassigned_and_assigned_children -- --ignored --exact
       - name: Run Windows unified upgrade transactions including native v0.4.3 fixture
         run: |
           cargo test --locked -p webcodex-environment --lib upgrade::
```

**File**: `crates/webcodex-process/src/windows.rs` (modified, +98/-37)
```diff
@@ -12,9 +12,12 @@ use std::mem::size_of;
 use std::os::windows::io::{AsRawHandle, FromRawHandle, OwnedHandle, RawHandle};
 use std::os::windows::process::CommandExt;
 use std::process::{Child, Command, ExitStatus};
+use std::sync::{Mutex, MutexGuard};
 use std::time::{Duration, Instant};
 
-use windows_sys::Win32::Foundation::{HANDLE, INVALID_HANDLE_VALUE};
+use windows_sys::Win32::Foundation::{
+    HANDLE, INVALID_HANDLE_VALUE, WAIT_FAILED, WAIT_OBJECT_0, WAIT_TIMEOUT,
+};
 use windows_sys::Win32::System::Diagnostics::ToolHelp::{
     CreateToolhelp32Snapshot, Thread32First, Thread32Next, TH32CS_SNAPTHREAD, THREADENTRY32,
 };
@@ -26,7 +29,8 @@ use windows_sys::Win32::System::JobObjects::{
     JOB_OBJECT_LIMIT_SILENT_BREAKAWAY_OK,
 };
 use windows_sys::Win32::System::Threading::{
-    GetProcessId, OpenThread, ResumeThread, CREATE_SUSPENDED, THREAD_SUSPEND_RESUME,
+    GetProcessId, OpenThread, ResumeThread, WaitForSingleObject, CREATE_SUSPENDED,
+    THREAD_SUSPEND_RESUME,
 };
 
 use crate::{GracefulTermination, SpawnOptions};
@@ -36,6 +40,50 @@ const ERROR_NO_MORE_FILES: u32 = 18;
 /// Poll interval used by `wait_tree_exit`.
 const TREE_POLL: Duration = Duration::from_millis(20);
 
+// Cover a full Runner inventory burst (JOB_INVENTORY_MAX_ACTIVE_JOBS)
+// even when CreateProcess is slow. Probes and scripts share this process-wide
+// budget. Excess requests fail before creation, without a second Job queue.
+// Running trees no longer occupy a slot.
+const MAX_SUSPENDED_SPAWNS: usize = 64;
+type SpawnSlot = Mutex<Option<OwnedHandle>>;
+static SPAWN_SLOTS: [SpawnSlot; MAX_SUSPENDED_SPAWNS] =
+    [const { Mutex::new(None) }; MAX_SUSPENDED_SPAWNS];
+
+fn reserve_spawn(slots: &[SpawnSlot]) -> io::Result<MutexGuard<'_, Option<OwnedHandle>>> {
+    for slot in slots {
+        // A panic during startup may have left an untracked child. Keep
+        // poisoned slots unavailable just like busy ones.
+        let Ok(mut pending) = slot.try_lock() else {
+            continue;
+        };
+        if let Some(process) = pending.as_ref() {
+            // An earlier cleanup could not confirm exit. Only the original
+            // process handle can release this slot, never a recycled PID.
+            if !matches!(process_exited(process, 0), Ok(true)) {
+                continue;
+            }
+            *pending = None;
+        }
+        return Ok(pending);
+    }
+    Err(io::Error::new(
+        io::ErrorKind::WouldBlock,
+        "Windows managed process startup capacity exhausted",
+    ))
+}
+
+fn process_exited(process: &OwnedHandle, timeout_ms: u32) -> io::Result<bool> {
+    // SAFETY: the owned process handle remains open throughout this wait.
+    match unsafe { WaitForSingleObject(process.as_raw_handle(), timeout_ms) } {
+        WAIT_OBJECT_0 => Ok(true),
+        WAIT_TIMEOUT => Ok(false),
+        WAIT_FAILED => Err(win_error("WaitForSingleObject")),
+        status => Err(io::Error::other(format!(
+            "unexpected process wait status {status}"
+        ))),
+    }
+}
+
 /// A private Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` set.
 struct JobObject(OwnedHandle);
 
@@ -160,7 +208,11 @@ impl ManagedChild {
     }
 
     /// Like [`ManagedChild::spawn`], but with extra [`SpawnOptions`].
+    ///
+    /// Returns [`io::ErrorKind::WouldBlock`] before creating a process if all
+    /// startup slots are busy or awaiting confirmation of failed child exit.
     pub fn spawn_with_options(command: &mut Command, options: SpawnOptions) -> io::Result<Self> {
+        let mut slot = reserve_spawn(&SPAWN_SLOTS)?;
         let job = JobObject::create()?;
         job.set_limits(options.windows_silent_child_breakaway)?;
 
@@ -169,24 +221,13 @@ impl ManagedChild {
         // Do not leave CREATE_SUSPENDED on the reusable Command.
         command.creation_flags(options.windows_creation_flags);
 
-        let mut child = match spawn_result {
-            Ok(child) => child,
-            Err(error) => {
-                // `job` drops here, closing the (empty) job handle.
-                return Err(error);
-            }
-        };
-
-        // From here on a (suspended) child exists. Every failure path must
-        // terminate it, reap it, and return an error rather than leak it.
+        let child = spawn_result?;
         let process_handle = child.as_raw_handle() as HANDLE;
-        if let Err(error) = job.assign(process_handle) {
-            cleanup_failed_spawn(&mut child, &job);
-            return Err(error);
-        }
-        if let Err(error) = resume_process_threads(process_handle) {
-            cleanup_failed_spawn(&mut child, &job);
-            return Err(error);
+        if let Err(error) = job
+            .assign(process_handle)
+            .and_then(|()| resume_process_threads(process_handle))
+        {
+            return Err(cleanup_failed_spawn(child, job, error, &mut slot));
         }
 
         Ok(Self {
@@ -306,28 +347,36 @@ impl Drop for ManagedChild {
 
```

**File**: `crates/webcodex-process/src/windows/tests.rs` (added, +82/-0)
```diff
@@ -0,0 +1,82 @@
+use super::*;
+use std::os::windows::io::AsHandle;
+use std::process::Stdio;
+use windows_sys::Win32::System::Threading::{CreateEventW, SetEvent};
+
+#[test]
+fn saturated_startup_rejects_before_create_process_and_releases_on_error() {
+    // Exercise a full Runner inventory independently of the backend limit.
+    // A smaller cap rejected valid Jobs during concurrent CreateProcess calls.
+    let mut held: Vec<_> = (0..64)
+        .map(|_| reserve_spawn(&SPAWN_SLOTS).unwrap())
+        .collect();
+    let mut command = Command::new("webcodex-nonexistent-startup-test.exe");
+    assert_eq!(
+        ManagedChild::spawn_background(&mut command)
+            .unwrap_err()
+            .kind(),
+        io::ErrorKind::WouldBlock
+    );
+    held.pop();
+    for _ in 0..2 {
+        assert_eq!(
+            ManagedChild::spawn(&mut command).unwrap_err().kind(),
+            io::ErrorKind::NotFound
+        );
+    }
+}
+
+#[test]
+fn unconfirmed_cleanup_holds_capacity_until_exit_is_observed() {
+    // A manual-reset event models the waitable process handle without
+    // depending on OS scheduling or inducing a real termination failure.
+    // SAFETY: default security, unnamed event, initially nonsignaled.
+    let event = unsafe { CreateEventW(std::ptr::null(), 1, 0, std::ptr::null()) };
+    assert!(!event.is_null());
+    // SAFETY: transfer the freshly created event exactly once.
+    let slots = [Mutex::new(Some(unsafe {
+        OwnedHandle::from_raw_handle(event)
+    }))];
+    for _ in 0..512 {
+        assert_eq!(
+            reserve_spawn(&slots).unwrap_err().kind(),
+            io::ErrorKind::WouldBlock
+        );
+    }
+    // SAFETY: the slot still owns the event and no other thread can access it.
+    assert_ne!(unsafe { SetEvent(event) }, 0);
+    assert!(reserve_spawn(&slots).unwrap().is_none());
+}
+
+#[test]
+#[ignore = "real suspended Windows processes"]
+fn failed_start_kills_both_unassigned_and_assigned_children() {
+    for assigned in [false, true] {
+        let job = JobObject::create().unwrap();
+        job.set_limits(false).unwrap();
+        let child = Command::new(std::env::current_exe().unwrap())
+            .arg("--list")
+            .stdin(Stdio::null())
+            .stdout(Stdio::null())
+            .stderr(Stdio::null())
+            .creation_flags(CREATE_SUSPENDED)
+            .spawn()
+            .unwrap();
+        let observer = child.as_handle().try_clone_to_owned();
+        let mut slot = None;
+        let error = if assigned {
+            job.assign(child.as_raw_handle()).err()
+        } else {
+            None
+        };
+        let error = cleanup_failed_spawn(
+            child,
+            job,
+            error.unwrap_or_else(|| io::Error::other("injected failure")),
+            &mut slot,
+        );
+        assert_eq!(error.to_string(), "injected failure");
+        assert!(slot.is_none());
+        assert!(process_exited(&observer.unwrap(), 0).unwrap());
+    }
+}
```

---

### Incident Patch 2: `0474f790` (2026-12-12)
**Commit Message**: fix(oauth): handle full discovery scope requests on Cloudflare MCP connections (#1494)

Co-authored-by: yyjeqhc <[REDACTED_EMAIL]>

**File**: `docs/AUTH_MODEL.md` (modified, +1/-1)
```diff
@@ -114,7 +114,7 @@ Shared-key OAuth delegation for Browser Use requires explicit `--oauth-browser-p
 
 Managed-user OAuth snapshots credential authority when a first-party PAT authorizes the grant. Ordinary requested scopes must be supported globally, allowed by the client, and held by the PAT (`admin` satisfies every ordinary scope). `offline_access` is only an OAuth refresh capability and does not need to be held by the PAT. Browser login retains only user identity, credential scopes and expiry; it never retains the PAT secret or hash.
 
-An admin PAT authorizing its **own manually provisioned** managed-user client also grants internal admin authority. An admin PAT authorizing another user's client delegates only ordinary scopes. `admin` is never a requestable OAuth scope, a client `allowed_scopes` entry, or part of the public token-response `scope`. Shared-key and project-share OAuth never inherit admin authority.
+On the regular Server listener, an admin PAT authorizing its **own manually provisioned** managed-user client also grants internal admin authority. New Cloudflare grants only carry the scopes approved for that client. Existing grants keep their recorded authority until expiry or revocation. An admin PAT authorizing another user's client delegates only ordinary scopes. `admin` is never a requestable OAuth scope, a client `allowed_scopes` entry, or part of the public token-response `scope`. Shared-key and project-share OAuth never inherit admin authority.
 
 The grant is an independent credential after issuance: revoking or expiring the PAT, or changing its scopes, does not change the grant. Code exchange and refresh rotation preserve internal authority. Existing OAuth revocation and disabled-user checks still apply. Pre-upgrade grants default to no admin authority because their authorizing PAT authority was not recorded; no role or current PAT is used to guess it. Existing ChatGPT/NewWebCodex connections need **one reauthorization using an admin PAT for its own managed client** to acquire admin authority. Subsequent refreshes preserve it without another login until normal expiry or revocation.
 
```

**File**: `docs/AUTH_MODEL.zh-CN.md` (modified, +1/-1)
```diff
@@ -110,7 +110,7 @@ Browser Use 的 shared-key OAuth delegation 需要在 `connect --auth oauth` 时
 
 Managed-user OAuth 在 first-party PAT 授权时快照 credential authority。普通 requested scopes 必须同时满足全局 supported scopes、client allowed scopes 和 PAT 自身 authority（`admin` 满足全部普通 scope）。`offline_access` 只是 OAuth refresh capability，不要求 PAT 自身持有。浏览器登录只保存用户身份、credential scopes 与 expiry，不保存 PAT 明文或 hash。
 
-admin PAT 授权**自己拥有且手动配置的** managed-user client 时，grant 还会获得内部 admin authority；授权其他用户的 client 时只委托普通 scopes。`admin` 不可作为 requestable OAuth scope，不可进入 client `allowed_scopes`，也不出现在 token response 的公开 `scope` 中。shared-key 与 project-share OAuth 均不继承 admin authority。
+Cloudflare 入口的新授权只保留该客户端获批的权限。已有授权在到期或撤销前保留原有权限。普通 Server 监听器上，admin PAT 授权**自己拥有且手动配置的** managed-user client 时，grant 还会获得内部 admin authority。授权其他用户的 client 时只委托普通 scopes。`admin` 不可作为 requestable OAuth scope，不可进入 client `allowed_scopes`，也不出现在 token response 的公开 `scope` 中。shared-key 与 project-share OAuth 均不继承 admin authority。
 
 签发后的 grant 是独立 credential：原 PAT 被撤销、过期或修改 scopes，不改变该 grant。Code exchange 和 refresh rotation 保留内部 authority；现有 OAuth 撤销和 disabled-user 检查继续生效。升级前的 grant 未记录当初 PAT authority，因此全部默认无 admin authority，不按 role 或现有 PAT 猜测。旧 ChatGPT/NewWebCodex connection 需要**用 admin PAT 对自己拥有的 managed client 重新授权一次**才能获得 admin authority；之后 refresh 持续保留，无须再次登录，直至正常失效或撤销。
 
```

**File**: `docs/DEPLOYMENT.md` (modified, +3/-1)
```diff
@@ -596,7 +596,9 @@ To let Gemini or another OAuth client register itself, configure the regular man
 
 `POST /oauth/register` accepts RFC 7591 JSON with a nonempty `redirect_uris` array. Each registration gets a fresh client ID and exact callbacks. Confidential clients use `client_secret_basic` (default) or `client_secret_post`. Public clients request `none`. All three require an authorization code and S256 PKCE. Clients that need rotation must include `refresh_token` in `grant_types` alongside `authorization_code`. The registration scope defaults to the regular local-user profile and may request a subset. The designated user signs in to delegate scopes. Dynamic registrations never inherit internal admin authority. Removing the DCR setting or changing the owner or issuer blocks use of the old registration under the new configuration. Revoke a client permanently with `/api/oauth/clients/revoke`.
 
-Some OAuth hosts request all permissions advertised in authorization-server discovery, even when their dynamically registered client has a narrower scope ceiling. For dynamic clients only, WebCodex narrows known requested scopes to the registered allow-list and returns the actually granted scopes in the token response; unknown scopes and requests with no permitted WebCodex permission are rejected. This does not widen the client or user authority. Manually provisioned clients retain strict scope matching.
+Some hosts request every scope in authorization-server discovery. During authorization, WebCodex limits these requests to the client's registered permissions for dynamic clients and for manual clients on the Cloudflare listener. The consent page and token response show the resulting scopes. Unknown scopes and requests with no permitted WebCodex permission fail. The owner's PAT must cover the resulting permissions.
+
+Cloudflare also applies this rule during dynamic registration, using the local-user profile as the ceiling. Its authorization-server metadata omits `account:manage` and retains `offline_access`. On the regular Server listener, dynamic registration and manual client authorization still require all requested permissions to be allowed.
 
 The register request limit is 16 KiB. The Server retains up to 128 dynamic clients. At capacity it can reclaim a registration at least 24 hours old, or a revoked registration, once its grants have been cleaned up. Otherwise it returns HTTP 429. Desktop-managed Cloudflare has a separate, default-off profile switch. Temporary Project Share uses its own provisioning flow. [Desktop Cloudflare setup](MCP.md#desktop-cloudflare-setup) [Gemini setup](MCP.md#gemini-web-app)
 
```

**File**: `docs/DEPLOYMENT.zh-CN.md` (modified, +3/-1)
```diff
@@ -520,7 +520,9 @@ refresh-token scope，不授予额外 WebCodex 权限。
 
 `POST /oauth/register` 接受 RFC 7591 JSON，要求提供非空的 `redirect_uris` 数组。每次注册均分配新的客户端 ID，授权时精确匹配回调地址。机密客户端使用 `client_secret_basic`（默认）或 `client_secret_post`，公共客户端可指定 `none`。三种方式都要求授权码和 S256 PKCE。需要轮换刷新令牌的客户端应在 `grant_types` 中同时申请 `authorization_code` 和 `refresh_token`。注册时默认采用本地用户的标准权限，也可申请其中的子集。指定用户登录后才能授予权限。动态注册的客户端不会继承内部管理员权限。移除 DCR 配置或更改所有者、签发者后，旧注册在新配置下无法使用。可通过 `/api/oauth/clients/revoke` 永久撤销客户端。
 
-部分 OAuth 宿主会请求授权服务器元数据公布的全部权限，即使动态注册时仅获准了更窄的范围。对于动态注册的客户端，WebCodex 只会在已知权限中取请求权限与注册允许权限的交集，并在 Token 响应中返回实际授予的权限；未知权限、没有任何可授予 WebCodex 权限的请求仍会被拒绝。此处理不会扩大客户端或用户权限；手动配置的客户端继续执行严格权限匹配。
+部分宿主会申请授权服务器元数据公布的全部权限。授权时，WebCodex 对动态注册的客户端和 Cloudflare 入口的手动客户端取请求权限与注册权限的交集。授权页和令牌响应均显示收窄后的权限。未知权限或没有任何可授予 WebCodex 权限的请求会被拒绝。所有者的 PAT 必须覆盖收窄后的权限。
+
+Cloudflare 在动态注册时也按此规则处理，以本地用户权限配置为上限。该入口的授权服务器元数据不公布 `account:manage`，保留 `offline_access`。普通 Server 监听器上的动态注册和手动客户端授权仍要求每项请求权限都在允许范围内。
 
 注册请求上限为 16 KiB。Server 最多保留 128 个动态客户端。达到上限时，如果某个注册已满 24 小时或已被撤销，且相关授权记录均已清理，Server 可回收它。否则返回 HTTP 429。Desktop 托管的 Cloudflare 使用独立的 Profile 开关，默认关闭。临时 Project Share 使用自身的客户端配置流程。[Desktop Cloudflare 配置](MCP.zh-CN.md#desktop-cloudflare-配置)[Gemini 接入说明](MCP.zh-CN.md#gemini-网页端)
 
```

**File**: `docs/MCP.md` (modified, +2/-0)
```diff
@@ -94,6 +94,8 @@ Manual Cloudflare OAuth and temporary OAuth Project Share use their provisioned
 
 ## Claude and other MCP clients
 
+For a Desktop Cloudflare connection, check the scopes on the consent page. Reading and exporting Project files requires `project:read` and a host that can retrieve the MCP resource link for an export. Uploading requires `project:write`. Both scopes are in the Desktop default. Project access and Runner capabilities still apply. If only attachment import fails, check whether the host supplies file parameters and whether the [client is trusted for that source](AUTH_MODEL.md#oauth2). A dynamically registered client needs explicit file-import trust even with write access.
+
 Use the same printed `/mcp` URL and authentication values. In Claude, add a
 custom connector and paste the MCP URL. Other MCP clients should be configured
 with the same endpoint and the authentication mechanism reported by the CLI.
```

**File**: `docs/MCP.zh-CN.md` (modified, +2/-0)
```diff
@@ -298,6 +298,8 @@ Quick 每次重建都要重新注册并授权，主机名变化时还需更新 M
 
 ## Claude 与其他 MCP client
 
+通过 Desktop 的 Cloudflare 入口连接时，请在授权页核对权限。读取和导出项目文件需要 `project:read`，导出还要求宿主能读取 MCP 资源链接。上传需要 `project:write`。Desktop 默认包含这两项权限，仍须检查项目访问权和 Runner 能力。如果只有附件导入失败，请检查宿主是否提供文件参数，以及[客户端是否受信任](AUTH_MODEL.zh-CN.md#oauth2)。动态注册的客户端即使有写权限，也需要单独配置信任才能导入宿主附件。
+
 使用同一份输出的 `/mcp` URL 与认证值。Claude 中添加 custom connector 并粘贴 MCP URL；
 其他 MCP client 同样使用 CLI 报告的 endpoint 与认证方式。仅本地 client 可用
 `webcodex share --tunnel none`，不需要 `cloudflared`。
```

**File**: `src/cloudflare_ingress.rs` (modified, +1/-4)
```diff
@@ -1293,10 +1293,7 @@ impl CloudflareControl {
         if scopes.len() > 64
             || scopes
                 .iter()
-                .any(|scope| !crate::oauth_http::oauth_scopes_supported().contains(&scope.as_str()))
-            || scopes
-                .iter()
-                .any(|scope| matches!(scope.as_str(), "admin" | "account:manage"))
+                .any(|scope| !crate::oauth_http::public_ingress_scope_allowed(scope))
         {
             return Err("cloudflare_scope_invalid");
         }
```

**File**: `src/cloudflare_ingress/tests/registration.rs` (modified, +184/-35)
```diff
@@ -48,6 +48,52 @@ fn mcp(access: &str, method: &str, params: Value) -> RequestBuilder {
         .json(&json!({"jsonrpc":"2.0","id":1,"method":method,"params":params}))
 }
 
+async fn approve_in_browser(
+    service: &Service,
+    authorize: &str,
+    params: &str,
+    pat: &str,
+) -> (String, url::Url) {
+    let login_page = TestClient::get(authorize).send(service).await;
+    assert_eq!(login_page.status_code, Some(StatusCode::OK));
+    let login = post_form(
+        &format!("{ORIGIN}/oauth/authorize/login"),
+        form(&[
+            ("token", pat),
+            ("return_to", &format!("/oauth/authorize?{params}")),
+        ]),
+    )
+    .send(service)
+    .await;
+    assert_eq!(login.status_code, Some(StatusCode::FOUND));
+    let cookie = login.headers()["set-cookie"]
+        .to_str()
+        .unwrap()
+        .split(';')
+        .next()
+        .unwrap();
+    let mut page = TestClient::get(authorize)
+        .add_header("cookie", cookie, true)
+        .send(service)
+        .await;
+    assert_eq!(page.status_code, Some(StatusCode::OK));
+    let consent = page.take_string().await.unwrap();
+
+    let approved = post_form(
+        &format!("{ORIGIN}/oauth/authorize/consent"),
+        format!("{params}&decision=allow"),
+    )
+    .add_header("cookie", cookie, true)
+    .add_header("origin", ORIGIN, true)
+    .send(service)
+    .await;
+    assert_eq!(approved.status_code, Some(StatusCode::FOUND));
+    (
+        consent,
+        url::Url::parse(approved.headers()["location"].to_str().unwrap()).unwrap(),
+    )
+}
+
 #[tokio::test]
 async fn discovery_recovers_after_a_failed_read_and_discards_stale_results() {
     let fixture = Fixture::new();
@@ -202,6 +248,8 @@ async fn cloudflare_dcr_metadata_and_registration_require_admission_policy_owner
         json!({"redirect_uris":["http://remote.example/callback"]}),
         json!({"redirect_uris":[CALLBACK],"scope":"account:manage"}),
         json!({"redirect_uris":[CALLBACK],"scope":"admin"}),
+        json!({"redirect_uris":[CALLBACK],"scope":"runtime:read unknown"}),
+        json!({"redirect_uris":[CALLBACK],"scope":"account:manage offline_access"}),
     ] {
         assert_eq!(
             register_body(bad).send(&service).await.status_code,
@@ -307,42 +355,8 @@ async fn gemini_cloudflare_dcr_browser_consent_pkce_mcp_call_refresh_and_revocat
         ("state", "fixture"),
     ]);
     let authorize = format!("{}?{params}", endpoint("authorization_endpoint"));
-    let login_page = TestClient::get(&authorize).send(&service).await;
-    assert_eq!(login_page.status_code, Some(StatusCode::OK));
-    let login = post_form(
-        &format!("{ORIGIN}/oauth/authorize/login"),
-        form(&[
-            ("token", &pat),
-            ("return_to", &format!("/oauth/authorize?{params}")),
-        ]),
-    )
-    .send(&service)
-    .await;
-    assert_eq!(login.status_code, Some(StatusCode::FOUND));
-    let cookie = login.headers()["set-cookie"]
-        .to_str()
-        .unwrap()
-        .split(';')
-        .next()
-        .unwrap();
-    let consent = TestClient::get(&authorize)
-        .add_header("cookie", cookie, true)
-        .send(&service)
-        .await
-        .take_string()
-        .await
-        .unwrap();
+    let (consent, redirect) = approve_in_browser(&service, &authorize, &params, &pat).await;
     assert!(consent.contains("Self-registered client") && consent.contains(CALLBACK));
-    let approved = post_form(
-        &format!("{ORIGIN}/oauth/authorize/consent"),
-        format!("{params}&decision=allow"),
-    )
-    .add_header("cookie", cookie, true)
-    .add_header("origin", ORIGIN, true)
-    .send(&service)
-    .await;
-    assert_eq!(approved.status_code, Some(StatusCode::FOUND));
-    let redirect = url::Url::parse(approved.headers()["location"].to_str().unwrap()).unwrap();
     let query: std::collections::HashMap<_, _> = redirect.query_pairs().collect();
     assert_eq!(query["iss"], ORIGIN);
     assert_eq!(query["state"], "fixture");
@@ -494,3 +508,138 @@ async fn gemini_cloudflare_dcr_browser_consent_pkce_mcp_call_refresh_and_revocat
         Some(StatusCode::UNAUTHORIZED)
     );
 }
+
+#[tokio::test]
+async fn discovery_wide_requests_preserve_desktop_file_scopes_and_manual_read_only_limits() {
+    let _env = crate::auth::AuthEnvGuard::auth_required();
+    let fixture = Fixture::new();
+    enable_dcr(&fixture);
+    let control = &fixture.control;
+    let (prepared, entry) = activate_quick_fixture(control, ORIGIN);
+    let service = public_service(control);
+    let owner = control
+        .db
+        .get_user_by_id(&entry.owner_user_id)
+        .unwrap()
+        .unwrap();
+    let pat = crate::test_support::seed_user_token_with_scopes(&control.db, &owner, "admin");
+    let callback = "https://claude.ai/api/mcp/auth_callback";
+    let metadata = json_response(
+        TestClient::get(&format!("{ORIGIN}/.well-known/oauth-authorization-server")),
+        &s
```

---

### Incident Patch 3: `0576c868` (2026-12-12)
**Commit Message**: Restore managed loopback attachment imports and expose request diagnostics (#1483)

**File**: `apps/desktop/src-tauri/src/state.rs` (modified, +0/-1)
```diff
@@ -86,7 +86,6 @@ const DESKTOP_SERVER_ENV_MAX_BYTES: u64 = 256 * 1024;
 const DESKTOP_MCP_HOST_PROFILE: &str = "host_code_mode";
 const DESKTOP_MCP_HOST_BUDGET_SECS: &str = "55";
 const DESKTOP_MCP_COMPACT_SCHEMAS: &str = "true";
-const DESKTOP_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT: &str = "true";
 static NEXT_STATE_TEMP_ID: AtomicU64 = AtomicU64::new(1);
 
 type SharedSupervisor = Arc<Mutex<ProcessSupervisor>>;
```

**File**: `apps/desktop/src-tauri/src/state/readiness.rs` (modified, +2/-4)
```diff
@@ -67,10 +67,8 @@ fn ensure_desktop_server_defaults(path: &Path) -> DesktopResult<()> {
             "WEBCODEX_MCP_COMPACT_SCHEMAS={DESKTOP_MCP_COMPACT_SCHEMAS}"
         ));
     }
-    if !has_key("WEBCODEX_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT") {
-        additions.push(format!(
-            "WEBCODEX_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT={DESKTOP_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT}"
-        ));
+    if webcodex_core::server_environment::needs_managed_loopback_default(&content) {
+        additions.push(webcodex_core::server_environment::managed_loopback_file_import_setting());
     }
     if additions.is_empty() {
         return Ok(());
```

**File**: `crates/webcodex-core/src/server_environment.rs` (modified, +21/-0)
```diff
@@ -1,6 +1,27 @@
 //! Pure parsing shared by Server startup and read-only configuration projections.
 //! This deliberately preserves the established runtime grammar and does not
 //! load files, expand variables, or modify process environment.
+
+pub const LOOPBACK_FILE_IMPORT: &str = "WEBCODEX_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT";
+/// Older binaries ignore this fallback during installer rollback. Only the
+/// persisted Environment backfill needs it. Fresh files use the ordinary key.
+pub const SERVER_DEFAULTS: &str = "WEBCODEX_SERVER_DEFAULTS";
+pub const MANAGED_LOOPBACK: &str = "managed_loopback";
+
+/// Preserve explicit values (including empty values) and ambiguous files.
+pub fn needs_managed_loopback_default(content: &str) -> bool {
+    content
+        .lines()
+        .filter_map(parse_env_file_line)
+        .all(|parsed| {
+            parsed.is_ok_and(|(key, _)| key != SERVER_DEFAULTS && key != LOOPBACK_FILE_IMPORT)
+        })
+}
+
+pub fn managed_loopback_file_import_setting() -> String {
+    format!("{LOOPBACK_FILE_IMPORT}=true")
+}
+
 pub fn parse_env_file_line(line: &str) -> Option<Result<(String, String), String>> {
     let line = line.trim();
     if line.is_empty() || line.starts_with('#') {
```

**File**: `crates/webcodex-environment/src/native.rs` (modified, +52/-8)
```diff
@@ -1420,18 +1420,16 @@ impl EnvironmentBackend for NativeEnvironment {
                 if !path.exists() {
                     return Ok(Missing);
                 }
-                let content = read_secret(&path)?;
-                let expected = match &record.request.mode {
-                    EnvironmentMode::Create { listen } => listen.as_str(),
-                    _ => return Ok(Unknown),
-                };
-                if env_value(content.expose(), "WEBCODEX_ADDR").as_deref() != Some(expected) {
+                if !record.request.local_server() {
+                    return Ok(Unknown);
+                }
+                bootstrap_token(store)?;
+                if !backfill_server_defaults(store, record)? {
                     return Err(diagnostic(
                         "server_binding_conflict",
                         "The existing Server configuration has another listen address",
                     ));
                 }
-                bootstrap_token(store)?;
                 Ok(Complete)
             }
             UserAuthentication => {
@@ -1683,7 +1681,13 @@ impl EnvironmentBackend for NativeEnvironment {
                         ))
                     }
                 };
-                let content = format!("WEBCODEX_ADDR={listen}\nWEBCODEX_DATA={}\nWEBCODEX_TOKEN={}\nWEBCODEX_SHARED_KEY_ENABLED=true\n", directory.join("data").display(), generate_token("wc_boot_"));
+                let mut content = format!("WEBCODEX_ADDR={listen}\nWEBCODEX_DATA={}\nWEBCODEX_TOKEN={}\nWEBCODEX_SHARED_KEY_ENABLED=true\n", directory.join("data").display(), generate_token("wc_boot_"));
+                if loopback_listen(listen) {
+                    content.push_str(
+                        &webcodex_core::server_environment::managed_loopback_file_import_setting(),
+                    );
+                    content.push('\n');
+                }
                 atomic_private_write(&directory.join("webcodex.env"), content.as_bytes())
             }
             ServerReachability => self.wait_reachable(record).await,
@@ -2559,6 +2563,46 @@ pub(crate) fn bootstrap_token(store: &EnvironmentStore) -> SetupResultValue<Secr
         )
     })
 }
+fn loopback_listen(listen: &str) -> bool {
+    listen
+        .parse::<std::net::SocketAddr>()
+        .is_ok_and(|addr| addr.ip().is_loopback())
+}
+
+/// Backfill only the local Server whose saved binding still matches. Setup
+/// requires a match; package upgrades leave other configurations as found.
+/// Both callers hold the Environment fence.
+pub(crate) fn backfill_server_defaults(
+    store: &EnvironmentStore,
+    record: &EnvironmentRecord,
+) -> SetupResultValue<bool> {
+    use webcodex_core::server_environment::{
+        needs_managed_loopback_default, parse_env_file_line, MANAGED_LOOPBACK, SERVER_DEFAULTS,
+    };
+    let EnvironmentMode::Create { listen } = &record.request.mode else {
+        return Ok(false);
+    };
+    let path = store.root().join("server/webcodex.env");
+    let bytes = read_private(&path)?;
+    let content = std::str::from_utf8(&bytes).map_err(|_| SetupDiagnostic::io())?;
+    let mut bindings = content
+        .lines()
+        .filter_map(parse_env_file_line)
+        .flatten()
+        .filter(|(key, _)| key == "WEBCODEX_ADDR");
+    if bindings.next().is_none_or(|(_, value)| &value != listen) || bindings.next().is_some() {
+        return Ok(false);
+    }
+    if loopback_listen(listen) && needs_managed_loopback_default(content) {
+        crate::storage::append_private_env_line(
+            &path,
+            &bytes,
+            &format!("{SERVER_DEFAULTS}={MANAGED_LOOPBACK}"),
+        )?;
+    }
+    Ok(true)
+}
+
 pub(crate) fn env_value(content: &str, key: &str) -> Option<String> {
     content
         .lines()
```

**File**: `crates/webcodex-environment/src/native/tests.rs` (modified, +32/-0)
```diff
@@ -186,6 +186,38 @@ fn record(
     }
 }
 
+#[tokio::test]
+async fn managed_server_configuration_generates_loopback_file_import_default() {
+    let temp = crate::test_tempdir().unwrap();
+    let store = EnvironmentStore::open(temp.path().join("environment")).unwrap();
+    let mut saved = record(
+        "http://127.0.0.1:18880".into(),
+        None,
+        EnvironmentMode::Create {
+            listen: "127.0.0.1:18880".into(),
+        },
+    );
+    NativeEnvironment::new()
+        .unwrap()
+        .apply(
+            &store,
+            &mut saved,
+            SetupStep::ServerConfiguration,
+            &SetupSecrets::default(),
+        )
+        .await
+        .unwrap();
+    let env = read_secret(&store.root().join("server/webcodex.env")).unwrap();
+    assert_eq!(
+        env_value(
+            env.expose(),
+            "WEBCODEX_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT"
+        )
+        .as_deref(),
+        Some("true")
+    );
+}
+
 #[test]
 fn user_plans_keep_all_components_on_the_same_manager_without_system_entrypoints() {
     let temp = crate::test_tempdir().unwrap();
```

**File**: `crates/webcodex-environment/src/storage.rs` (modified, +50/-0)
```diff
@@ -407,6 +407,56 @@ pub(crate) fn read_legacy_source(path: &Path) -> SetupResultValue<Vec<u8>> {
     Ok(bytes)
 }
 
+/// Append one generated assignment without replacing the operator's file or
+/// its installed service ACL. Until the activation byte is durable even a
+/// partial append is just a comment to both the new and the old Server.
+pub(crate) fn append_private_env_line(
+    path: &Path,
+    expected: &[u8],
+    line: &str,
+) -> SetupResultValue<()> {
+    use std::io::{Seek, SeekFrom};
+    let (first, tail) = line
+        .as_bytes()
+        .split_first()
+        .ok_or_else(SetupDiagnostic::io)?;
+    let separator = usize::from(!expected.ends_with(b"\n"));
+    let activation = expected.len() + separator;
+    if !first.is_ascii_uppercase()
+        || line.contains(['\n', '\r'])
+        || activation + line.len() + 1 > MAX_STATE_BYTES as usize
+    {
+        return Err(SetupDiagnostic::io());
+    }
+    validate_existing_private_directory(path.parent().ok_or_else(SetupDiagnostic::io)?)?;
+    let mut file = open_existing_private(path, true)?;
+    let mut current = Vec::new();
+    Read::by_ref(&mut file)
+        .take(MAX_STATE_BYTES + 1)
+        .read_to_end(&mut current)
+        .map_err(|_| SetupDiagnostic::io())?;
+    if current != expected {
+        return Err(SetupDiagnostic::new(
+            "server_configuration_changed",
+            "The Server configuration changed during setup",
+            "Inspect the current configuration before resuming",
+        ));
+    }
+    let mut append = || -> std::io::Result<()> {
+        if separator != 0 {
+            file.write_all(b"\n")?;
+        }
+        file.write_all(b"#")?;
+        file.write_all(tail)?;
+        file.write_all(b"\n")?;
+        file.sync_all()?;
+        file.seek(SeekFrom::Start(activation as u64))?;
+        file.write_all(std::slice::from_ref(first))?;
+        file.sync_all()
+    };
+    append().map_err(|_| SetupDiagnostic::io())
+}
+
 pub(crate) fn atomic_private_write(path: &Path, bytes: &[u8]) -> SetupResultValue<()> {
     let parent = path.parent().ok_or_else(SetupDiagnostic::io)?;
     ensure_private_directory(parent)?;
```

**File**: `crates/webcodex-environment/src/tunnel.rs` (modified, +1/-0)
```diff
@@ -2647,6 +2647,7 @@ mod tests {
         .unwrap();
         drop(lock);
         let saved = tunnel_profile_binding(&store, "chatgpt").unwrap();
+        assert!(saved.local_token.expose() == bootstrap_token(&store).unwrap().expose());
         assert_eq!(
             saved.proxy.as_ref().map(Secret::expose),
             Some("http://127.0.0.1:7890")
```

**File**: `crates/webcodex-environment/src/upgrade.rs` (modified, +84/-0)
```diff
@@ -2105,6 +2105,9 @@ impl NativeEnvironment {
                 }
             }
         }
+        // The installed candidate reads the managed profile on its first start.
+        // Earlier releases ignore it even if their own CLI performs rollback.
+        crate::native::backfill_server_defaults(store, &journal.record)?;
         for component in [Component::Server, Component::Runner, Component::Tunnel] {
             if component == Component::Server
                 && journal
@@ -3269,6 +3272,87 @@ mod tests {
         }
     }
 
+    #[tokio::test]
+    async fn upgrade_finish_reconciles_saved_loopback_server_configuration() {
+        use crate::storage::{atomic_private_write, read_private};
+        let temp = crate::test_tempdir().unwrap();
+        let store = EnvironmentStore::open(temp.path().join("environment")).unwrap();
+        let path = store.root().join("server/webcodex.env");
+        for (listen, explicit, should_add) in [
+            ("127.0.0.1:18880", "", true),
+            ("[::1]:18880", "", true),
+            ("127.0.0.1:18880", "\n#EBCODEX_SERVER_DE", true),
+            (
+                "127.0.0.1:18880",
+                "\nexport WEBCODEX_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT='false'",
+                false,
+            ),
+            (
+                "127.0.0.1:18880",
+                "\nWEBCODEX_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT=",
+                false,
+            ),
+            ("0.0.0.0:18880", "", false),
+        ] {
+            let mut journal = fixture(store.root(), Phase::SnapshotReady);
+            journal.record.request.mode = EnvironmentMode::Create {
+                listen: listen.into(),
+            };
+            let original = format!("WEBCODEX_ADDR={listen}\r\n# existing configuration\r\nWEBCODEX_TOKEN=fixture{explicit}");
+            atomic_private_write(&path, original.as_bytes()).unwrap();
+            save(&store, &journal).unwrap();
+            let mut backend = NativeEnvironment::new().unwrap();
+            backend.upgrade_finish(&store).await.unwrap();
+            let upgraded = read_private(&path).unwrap();
+            let expected = if should_add {
+                format!("{original}\nWEBCODEX_SERVER_DEFAULTS=managed_loopback\n")
+            } else {
+                original
+            };
+            assert!(
+                upgraded == expected.as_bytes(),
+                "only an absent managed default may be appended"
+            );
+            assert_eq!(
+                backend
+                    .reconcile(&store, &mut journal.record, SetupStep::ServerConfiguration)
+                    .await
+                    .unwrap(),
+                Reconciliation::Complete
+            );
+            assert!(read_private(&path).unwrap() == upgraded);
+        }
+    }
+
+    #[tokio::test]
+    async fn file_import_backfill_skips_changed_or_ambiguous_server_bindings() {
+        use crate::storage::{atomic_private_write, read_private};
+        let temp = crate::test_tempdir().unwrap();
+        let store = EnvironmentStore::open(temp.path().join("environment")).unwrap();
+        let path = store.root().join("server/webcodex.env");
+        for binding in [
+            "WEBCODEX_ADDR=127.0.0.1:18881",
+            "WEBCODEX_ADDR=127.0.0.1:18880\nexport WEBCODEX_ADDR='127.0.0.1:18881'",
+        ] {
+            let mut journal = fixture(store.root(), Phase::SnapshotReady);
+            journal.record.request.mode = EnvironmentMode::Create {
+                listen: "127.0.0.1:18880".into(),
+            };
+            let original = format!("{binding}\nWEBCODEX_TOKEN=fixture");
+            atomic_private_write(&path, original.as_bytes()).unwrap();
+            save(&store, &journal).unwrap();
+            let mut backend = NativeEnvironment::new().unwrap();
+            backend.upgrade_finish(&store).await.unwrap();
+            assert!(read_private(&path).unwrap() == original.as_bytes());
+            let error = backend
+                .reconcile(&store, &mut journal.record, SetupStep::ServerConfiguration)
+                .await
+                .unwrap_err();
+            assert_eq!(error.code, "server_binding_conflict");
+            assert!(read_private(&path).unwrap() == original.as_bytes());
+        }
+    }
+
     #[test]
     fn final_decision_is_durable_before_gate_can_be_released() {
         let directory = crate::test_tempdir().unwrap();
```

#### Recent Merged Pull Requests:
- **PR #1494** (2026-12-12): fix(oauth): handle full discovery scope requests on Cloudflare MCP connections (@swjnxyf)
- **PR #1493** (2026-12-12): fix(process): bound suspended Windows launches and track unconfirmed cleanup (@yyjeqhc)
- **PR #1489** (2026-12-10): fix(environment): keep sign-in and Runner status checks independent of Session history (@ccj-bot)
- **PR #1486** (2026-12-06): fix(session): expose writer acquisition contention diagnostics (@mo-lin-yuan)
- **PR #1483** (2026-12-12): Restore managed loopback attachment imports and expose request diagnostics (@yyjeqhc)
- **PR #1479** (2026-12-02): fix(browser): confirm owned Chromium target closure before success (@mo-lin-yuan)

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

## X. process): bound suspended Windows launches and track unconfirmed cleanup

**RULE**:
When implementing operations in `.github/workflows/ci.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yyjeqhc/webcodex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `11ebfea7`: process): bound suspended Windows launches and track unconfirmed cleanup. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/ci.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
      - name: Verify suspended child cleanup before and after Job Object assignment
        run: cargo test --locked -p webcodex-process --lib windows::tests::failed_start_kills_both_unassigned_and_assigned_children -- --ignored --exact
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `11ebfea7` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
