# Domain G — Architecture Intelligence: Architecture Intelligence: yyjeqhc-webcodex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "yyjeqhc-webcodex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-01T01:32:43.384Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-yyjeqhc-webcodex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [yyjeqhc-webcodex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-01T01:32:43.384Z`  
> **Learning ID**: `LEARN-EVO-yyjeqhc-webcodex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from yyjeqhc-webcodex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/yyjeqhc-webcodex-learnings.md`  
> **Source**: github ([https://github.com/yyjeqhc/webcodex](https://github.com/yyjeqhc/webcodex))  
> **Source Version**: `5fe966e3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-01T01:32:23.633Z  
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
> **Harvest Timestamp**: 2026-12-01T01:32:23.627Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `yyjeqhc/webcodex`
- **Description**: Give cloud AI agents a real development environment on your own machines.
- **Primary Language / Ecosystem**: Rust
- **Discovered Manifests / Configurations**: Cargo.toml, README.md, Dockerfile
- **Stars / Engagement**: 2543 stars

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
mod shutdown_tests;
mod ssh_resources;
pub(crate) mod updates;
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
const DESKTOP_STATE_MAX_BYTES: u64 = 256 * 1024;
const DESKTOP_SERVER_ENV_MAX_BYTES: u64 = 256 * 1024;
const DESKTOP_MCP_HOST_PROFILE: &str = "host_code_mode";
const DESKTOP_MCP_HOST_BUDGET_SECS: &str = "55";
const DESKTOP_MCP_COMPACT_SCHEMAS: &str = "true";
const DESKTOP_MCP_TRUST_LOOPBACK_API_TOKEN_FILE_IMPORT: &str = "true";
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

### Incident Patch 1: `5fe966e3` (2026-11-30)
**Commit Message**: Fix trusted Skill execution beyond preview pagination limits (#1463)

**File**: `crates/webcodex-core/src/runner_protocol.rs` (modified, +7/-0)
```diff
@@ -901,6 +901,12 @@ runner_capabilities! {
         #[serde(default, skip_serializing_if = "is_false")]
         pub skill_runtime: bool = false;
     }
+    /// Source-pinned digest and byte size of a complete executable Skill resource.
+    SkillResourceMetadata => RUNNER_CAPABILITY_SKILL_RESOURCE_METADATA("skill_resource_metadata"),
+    v2_baseline = false {
+        #[serde(default, skip_serializing_if = "is_false")]
+        pub skill_resource_metadata: bool = false;
+    }
     /// Runner-owned package-context execution for trusted Skill resources.
     /// Missing on older Runners is false; never infer it from generic process support.
     SkillResourceExecution => RUNNER_CAPABILITY_SKILL_RESOURCE_EXECUTION("skill_resource_execution"),
@@ -3056,6 +3062,7 @@ mod envelope_tests {
                 project_path_registration: false,
                 managed_worktree: false,
                 skill_runtime: false,
+                skill_resource_metadata: false,
                 skill_resource_execution: false,
                 skill_management: false,
                 browser_observe: false,
```

**File**: `crates/webcodex-core/src/runner_skill.rs` (modified, +163/-35)
```diff
@@ -5,7 +5,7 @@
 //! family, source identity, and bounded read/list/resolve responses.
 
 use crate::runner_protocol::{
-    PROCESS_ARGV_MAX_BYTES, PROCESS_ARG_MAX_BYTES, PROCESS_ARG_MAX_COUNT,
+    RunnerCapabilityId, PROCESS_ARGV_MAX_BYTES, PROCESS_ARG_MAX_BYTES, PROCESS_ARG_MAX_COUNT,
 };
 use crate::runtime_contract::{MAX_SKILL_READ_LINES, MAX_SKILL_RESOURCE_PATH_CHARS};
 use crate::skill_metadata::{MAX_SKILL_DESCRIPTION_CHARS, MAX_SKILL_NAME_CHARS};
@@ -23,6 +23,7 @@ pub const RUNNER_SKILL_EXECUTION_REQUEST_KIND: &str = "skill_resource_execution"
 pub const RUNNER_SKILL_EXECUTION_REQUEST_MAX_BYTES: usize = 128 * 1024;
 pub const MAX_RUNNER_SKILLS: usize = 512;
 pub const MAX_RUNNER_SKILL_DIAGNOSTICS: usize = 8;
+pub const MAX_RUNNER_SKILL_RESOURCE_BYTES: usize = 512 * 1024;
 pub const MAX_RUNNER_SKILL_READ_TEXT_BYTES: usize = 48 * 1024;
 
 #[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
@@ -145,35 +146,16 @@ pub struct RunnerSkillExecutionRequest {
 
 impl RunnerSkillExecutionRequest {
     pub fn validate(&self) -> Result<(), &'static str> {
-        if !valid_runner_skill_id(&self.skill_id)
-            || !valid_lower_sha256(&self.expected_definition_revision)
-            || !valid_lower_sha256(&self.expected_resource_sha256)
-        {
+        validate_execution_target(
+            &self.skill_id,
+            self.expected_source,
+            &self.path,
+            &self.expected_definition_revision,
+            self.expected_package_revision.as_deref(),
+        )?;
+        if !valid_lower_sha256(&self.expected_resource_sha256) {
             return Err("invalid Runner Skill execution request");
         }
-        let path = normalize_runner_skill_resource_path(&self.path)?;
-        let extension = Path::new(&path)
-            .extension()
-            .and_then(|value| value.to_str())
-            .unwrap_or_default()
-            .to_ascii_lowercase();
-        if !path.starts_with("scripts/") || !matches!(extension.as_str(), "py" | "sh") {
-            return Err("invalid Runner Skill executable resource");
-        }
-        match self.expected_source {
-            RunnerSkillSource::Configured if self.expected_package_revision.is_some() => {
-                return Err("configured Runner Skill cannot pin package revision");
-            }
-            RunnerSkillSource::Managed => {
-                let Some(revision) = self.expected_package_revision.as_deref() else {
-                    return Err("managed Runner Skill execution requires package revision");
-                };
-                if !valid_package_revision(revision) {
-                    return Err("invalid Runner Skill package revision");
-                }
-            }
-            RunnerSkillSource::Configured => {}
-        }
         if self.args.len() > PROCESS_ARG_MAX_COUNT {
             return Err("too many Runner Skill execution arguments");
         }
@@ -191,6 +173,42 @@ impl RunnerSkillExecutionRequest {
     }
 }
 
+fn validate_execution_target(
+    skill_id: &str,
+    expected_source: RunnerSkillSource,
+    path: &str,
+    expected_definition_revision: &str,
+    expected_package_revision: Option<&str>,
+) -> Result<(), &'static str> {
+    if !valid_runner_skill_id(skill_id) || !valid_lower_sha256(expected_definition_revision) {
+        return Err("invalid Runner Skill execution request");
+    }
+    let path = normalize_runner_skill_resource_path(path)?;
+    let extension = Path::new(&path)
+        .extension()
+        .and_then(|value| value.to_str())
+        .unwrap_or_default()
+        .to_ascii_lowercase();
+    if !path.starts_with("scripts/") || !matches!(extension.as_str(), "py" | "sh") {
+        return Err("invalid Runner Skill executable resource");
+    }
+    match expected_source {
+        RunnerSkillSource::Configured if expected_package_revision.is_some() => {
+            return Err("configured Runner Skill cannot pin package revision");
+        }
+        RunnerSkillSource::Managed => {
+            let Some(revision) = expected_package_revision else {
+                return Err("managed Runner Skill execution requires package revision");
+            };
+            if !valid_package_revision(revision) {
+                return Err("invalid Runner Skill package revision");
+            }
+        }
+        RunnerSkillSource::Configured => {}
+    }
+    Ok(())
+}
+
 #[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
 #[serde(tag = "op", rename_all = "snake_case", deny_unknown_fields)]
 pub enum RunnerSkillRequest {
@@ -209,6 +227,14 @@ pub enum RunnerSkillRequest {
         #[serde(default, skip_serializing_if = "Option::is_none")]
         expected_definition_revision: Option<String>,
     },
+    ResourceMetadata {
+        skill_id: String,
+        expected_source: RunnerSkillSource,
+        path: String,
+        #[serde(default, skip_serializing_if = "Option::is_none")]
+        expected_package_revision: Option<String>,
```

**File**: `crates/webcodex-core/src/skill_store.rs` (modified, +0/-2)
```diff
@@ -28,8 +28,6 @@ pub const MAX_SKILL_STORE_FILE_BYTES: usize = 8 * 1024 * 1024;
 pub const MAX_SKILL_STORE_FILE_COUNT: usize = 512;
 pub const MAX_SKILL_STORE_PATH_CHARS: usize = 512;
 pub const MAX_SKILL_STORE_PATH_DEPTH: usize = 16;
-pub const MAX_SKILL_STORE_READ_LINES: usize = 400;
-pub const MAX_SKILL_STORE_READ_TEXT_BYTES: usize = 48 * 1024;
 pub const MAX_SKILL_STORE_VERSIONS_LIMIT: usize = 64;
 
 #[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
```

**File**: `crates/webcodex-runner-config/src/lib.rs` (modified, +1/-0)
```diff
@@ -348,6 +348,7 @@ pub fn generated_runner_config_toml(opts: &RunnerInitOptions) -> Result<String,
             skill_runtime: false,
             // Trusted Skill resource execution is implemented by the running binary
             // and must not be inferred from static generated config.
+            skill_resource_metadata: false,
             skill_resource_execution: false,
             skill_management: false,
             // Browser availability is a process-local executable/runtime fact.
```

**File**: `crates/webcodex-runner-registry/src/dispatch_fence.rs` (modified, +1/-5)
```diff
@@ -345,11 +345,7 @@ impl PendingDispatchFence {
                     );
                 }
                 let required = match operation {
-                    RunnerOperation::Skill(operation)
-                        if operation.requires_management_capability() =>
-                    {
-                        RunnerFeature::SkillManagement
-                    }
+                    RunnerOperation::Skill(operation) => operation.required_capability(),
                     _ => RunnerFeature::SkillRuntime,
                 };
                 (!runner.runner_features.supports(required)).then(|| format!(
```

**File**: `crates/webcodex-runner-registry/src/requests.rs` (modified, +1/-6)
```diff
@@ -1915,7 +1915,7 @@ impl RunnerRegistry {
             .map_err(|_| EnqueueRunnerSkillError::InvalidRequest {
                 message: "invalid Runner Skill request".to_string(),
             })?;
-        let management = operation.requires_management_capability();
+        let required = operation.required_capability();
         let request_id = next_request_id();
         let (tx, rx) = oneshot::channel();
         let request = encode_runner_operation(
@@ -1943,11 +1943,6 @@ impl RunnerRegistry {
                 client_id: client_id.to_string(),
             });
         }
-        let required = if management {
-            RunnerFeature::SkillManagement
-        } else {
-            RunnerFeature::SkillRuntime
-        };
         if !runner.runner_features.supports(required) {
             return Err(EnqueueRunnerSkillError::UnsupportedCapability {
                 client_id: client_id.to_string(),
```

**File**: `crates/webcodex-runner-registry/src/tests/skills.rs` (modified, +24/-0)
```diff
@@ -70,6 +70,30 @@ async fn skill_enqueue_requires_exact_instance_and_independent_runtime_managemen
         EnqueueRunnerSkillError::RunnerChanged { .. }
     ));
 
+    let metadata_error = registry
+        .enqueue_runner_skill_typed(
+            "skill-runner",
+            "instance-a",
+            RunnerSkillRequest::ResourceMetadata {
+                skill_id: "wc_skill_qqqqqqqqqqqqqqqqqqqqqg".to_string(),
+                expected_source: webcodex_core::runner_skill::RunnerSkillSource::Configured,
+                path: "scripts/check.py".to_string(),
+                expected_package_revision: None,
+                expected_definition_revision: "a".repeat(64),
+            },
+            Some(&auth),
+            "test".to_string(),
+        )
+        .await
+        .unwrap_err();
+    assert!(matches!(
+        metadata_error,
+        EnqueueRunnerSkillError::UnsupportedCapability {
+            capability: "skill_resource_metadata",
+            ..
+        }
+    ));
+
     let management_error = registry
         .enqueue_runner_skill_typed(
             "skill-runner",
```

**File**: `crates/webcodex-runner/src/webcodex_runner/configured_skills.rs` (modified, +23/-93)
```diff
@@ -1,4 +1,5 @@
 use super::config::{configured_skill_root_identity, SkillsConfig};
+use super::runner_skills::{executable_resource_text, SkillResource};
 use sha2::{Digest, Sha256};
 use std::collections::BTreeSet;
 use std::fs::{self, File};
@@ -7,17 +8,14 @@ use std::path::{Path, PathBuf};
 use std::time::Instant;
 use webcodex_core::runner_skill::{
     normalize_runner_skill_resource_path, RunnerSkillDescriptor, RunnerSkillExecutionRequest,
-    RunnerSkillReadResponse, RunnerSkillSource, MAX_RUNNER_SKILL_READ_TEXT_BYTES,
-    RUNNER_SKILL_RESPONSE_FORMAT,
+    RunnerSkillSource, MAX_RUNNER_SKILL_RESOURCE_BYTES,
 };
 use webcodex_core::skill_metadata::{parse_skill_metadata, MAX_SKILL_DEFINITION_BYTES};
-use webcodex_workspace::file_read_range;
 
 const SKILL_DEFINITION_FILE: &str = "SKILL.md";
 const MAX_SKILL_PACKAGE_NAME_BYTES: usize = 160;
 const MAX_CONFIGURED_SKILL_DIAGNOSTICS: usize = 8;
 const MAX_CONFIGURED_SKILL_PACKAGES: usize = 256;
-const MAX_CONFIGURED_SKILL_RESOURCE_FILE_BYTES: usize = 512 * 1024;
 const MAX_CONFIGURED_SKILL_ROOT_SCAN_ENTRIES: usize = 1024;
 
 #[derive(Debug)]
@@ -392,69 +390,28 @@ pub(super) fn prepare_execution_target(
     if request.expected_source != RunnerSkillSource::Configured {
         return Err("skill_source_changed".to_string());
     }
-    let path = normalize_runner_skill_resource_path(&request.path)
-        .map_err(|_| "skill_resource_path_invalid".to_string())?;
-    if webcodex_core::sensitive_paths::is_secret_path(&path) {
-        return Err("skill_sensitive_path".to_string());
-    }
-    let (skill, _scan_stats) = resolve_live_skill_by_id(config, &request.skill_id)?;
-    let skill = skill.ok_or_else(|| "skill_not_found".to_string())?;
-    if skill.descriptor.definition_revision() != request.expected_definition_revision {
-        return Err("skill_definition_changed".to_string());
-    }
-    let canonical_root = skill
-        .package_root
-        .parent()
-        .ok_or_else(|| "skill_resource_path_invalid".to_string())?;
-    let target = resolve_regular_package_file(
-        &skill.package_root,
-        canonical_root,
-        &path,
-        "skill_resource_not_found",
-        "skill_resource_path_invalid",
-    )
-    .map_err(str::to_string)?;
-    let bytes =
-        read_bounded(&target, MAX_RUNNER_SKILL_READ_TEXT_BYTES).map_err(|code| match code {
-            "too_large" => "skill_resource_too_large".to_string(),
-            "invalid_utf8" => "skill_resource_unsupported_encoding".to_string(),
-            _ => "skill_resource_unavailable".to_string(),
-        })?;
-    if sha256_hex(&bytes) != request.expected_resource_sha256 {
+    let (target, resource) = load_resource(
+        config,
+        &request.skill_id,
+        &request.path,
+        Some(&request.expected_definition_revision),
+    )?;
+    if sha256_hex(&resource.bytes) != request.expected_resource_sha256 {
         return Err("skill_resource_changed".to_string());
     }
-    let script =
-        String::from_utf8(bytes).map_err(|_| "skill_resource_unsupported_encoding".to_string())?;
-    if script.contains('\0') {
-        return Err("skill_resource_unsupported_encoding".to_string());
-    }
-    let definition_after = resolve_regular_package_file(
-        &skill.package_root,
-        canonical_root,
-        SKILL_DEFINITION_FILE,
-        "skill_definition_changed",
-        "skill_definition_changed",
-    )
-    .map_err(str::to_string)?;
-    let definition_after = read_bounded(&definition_after, MAX_SKILL_DEFINITION_BYTES)
-        .map_err(|_| "skill_definition_changed".to_string())?;
-    if sha256_hex(&definition_after) != request.expected_definition_revision {
-        return Err("skill_definition_changed".to_string());
-    }
+    let script = executable_resource_text(&resource.bytes)?.to_string();
     Ok(PreparedConfiguredSkillExecution {
         target_path: target,
         script,
     })
 }
 
-pub(super) fn read_resource(
+pub(super) fn load_resource(
     config: &SkillsConfig,
     skill_id: &str,
     requested_path: &str,
-    start_line: usize,
-    limit: usize,
     expected_definition_revision: Option<&str>,
-) -> Result<RunnerSkillReadResponse, String> {
+) -> Result<(PathBuf, SkillResource), String> {
     let path = normalize_runner_skill_resource_path(requested_path)
         .map_err(|_| "skill_resource_path_invalid".to_string())?;
     if webcodex_core::sensitive_paths::is_secret_path(&path) {
@@ -489,7 +446,7 @@ pub(super) fn read_resource(
     let max_file_bytes = if path == SKILL_DEFINITION_FILE {
         MAX_SKILL_DEFINITION_BYTES
     } else {
-        MAX_CONFIGURED_SKILL_RESOURCE_FILE_BYTES
+        MAX_RUNNER_SKILL_RESOURCE_BYTES
     };
     // Enforce the file bound on the bytes actually read, not a metadata
     // snapshot: configured resources can grow or be replaced between reads.
@@ -498,20 +455,6 @@ pub(super) fn read_resource(
         "invalid_utf8" => "skill_resource_unsupported_encoding".to_string(
```

---

### Incident Patch 2: `2c5529a5` (2026-11-30)
**Commit Message**: fix(desktop): skip setup probes in native tray observation (#1461)

**File**: `apps/desktop/src-tauri/src/state/app_state.rs` (modified, +8/-2)
```diff
@@ -44,6 +44,14 @@ impl AppState {
     }
 
     pub fn get_state(&self) -> DesktopStateSnapshot {
+        let mut snapshot = self.runtime_state();
+        snapshot.environment_setup = environment_invitation::setup_snapshot(&snapshot);
+        snapshot.powershell_runtime = crate::platform::powershell_runtime_snapshot();
+        snapshot
+    }
+
+    /// Runtime state for native observers. The full UI refreshes setup and shell details.
+    pub(crate) fn runtime_state(&self) -> DesktopStateSnapshot {
         let mut snapshot = self
             .published
             .read()
@@ -89,7 +97,6 @@ impl AppState {
                 snapshot.runtime_error = Some(error);
             }
         }
-        snapshot.environment_setup = environment_invitation::setup_snapshot(&snapshot);
         snapshot.activity_sequence = self.activity.latest_sequence();
         if snapshot.persistent_environment.is_none()
             && snapshot.openai_tunnel_config.source
@@ -99,7 +106,6 @@ impl AppState {
             snapshot.openai_tunnel_configured = snapshot.openai_tunnel_config.is_configured();
         }
         snapshot.regular_tunnel_available = true;
-        snapshot.powershell_runtime = crate::platform::powershell_runtime_snapshot();
         snapshot
     }
 
```

**File**: `apps/desktop/src-tauri/src/state/tests.rs` (modified, +60/-0)
```diff
@@ -1632,6 +1632,66 @@ WEBCODEX_WINDOWS
         );
     }
 
+    #[tokio::test]
+    async fn native_runtime_view_tracks_live_changes_without_refreshing_ui_only_fields() {
+        let data_dir = tempfile::tempdir().unwrap();
+        let state = AppState::new(
+            data_dir.path().to_path_buf(),
+            data_dir.path().join("test-resources"),
+        )
+        .unwrap();
+        let live_shell = crate::platform::powershell_runtime_snapshot();
+        let previous_shell = live_shell
+            .is_none()
+            .then_some(crate::models::PowerShellRuntimeSnapshot {
+                pwsh_available: true,
+                windows_powershell_available: false,
+            });
+        let previous_setup = crate::models::EnvironmentSetupSnapshot {
+            environment_id: "previous-fixture".into(),
+            mode: "create".into(),
+            server_url: "http://127.0.0.1:18880".into(),
+            runner: true,
+            runner_display_name: None,
+            project_path: None,
+            service_scope: webcodex_environment::service::ServiceScope::User,
+            configured: true,
+        };
+        {
+            let mut published = state.published.write().unwrap();
+            published.persistent_environment = Some("first-tray-fixture".into());
+            published.environment_setup = Some(previous_setup.clone());
+            published.powershell_runtime = previous_shell.clone();
+        }
+        let before = state.runtime_state();
+        assert_eq!(
+            before.persistent_environment.as_deref(),
+            Some("first-tray-fixture")
+        );
+        assert_eq!(before.environment_setup, Some(previous_setup));
+        assert_eq!(before.powershell_runtime, previous_shell);
+        assert!(before.current_operation.is_none());
+
+        let operation = state
+            .operations
+            .admit(DesktopOperationKind::RuntimeResume, true)
+            .unwrap();
+        state.published.write().unwrap().persistent_environment =
+            Some("changed-tray-fixture".into());
+        let after = state.runtime_state();
+        assert_eq!(
+            after.persistent_environment.as_deref(),
+            Some("changed-tray-fixture")
+        );
+        assert_eq!(after.current_operation.unwrap().id, operation.id);
+        operation.finish(&Ok::<_, DesktopError>(()));
+        assert!(state.runtime_state().current_operation.is_none());
+
+        let full = state.get_state();
+        assert!(full.environment_setup.is_none());
+        assert_eq!(full.powershell_runtime, live_shell);
+    }
+
     #[tokio::test]
     async fn readonly_refresh_does_not_claim_exclusive_operation_slot_or_block_diagnostics() {
         let data_dir = tempfile::tempdir().unwrap();
```

**File**: `apps/desktop/src-tauri/src/tray.rs` (modified, +3/-3)
```diff
@@ -252,7 +252,7 @@ pub fn start_background_observer(app: &AppHandle) {
                 continue;
             }
             let state = app.state::<AppState>();
-            let mut snapshot = state.get_state();
+            let mut snapshot = state.runtime_state();
             if should_refresh_persistent_status(&snapshot) {
                 if let Ok(fresh) = state.refresh_runtime_status().await {
                     snapshot = fresh;
@@ -278,15 +278,15 @@ pub fn start_computer_observer(app: &AppHandle) {
             {
                 break;
             }
-            let snapshot = app.state::<AppState>().get_state();
+            let snapshot = app.state::<AppState>().runtime_state();
             let cache = app.state::<TrayPresentationCache>();
             let _io = cache.computer_io.lock().await;
             let observed =
                 tokio::task::spawn_blocking(move || crate::computer_control::observe(&snapshot))
                     .await
                     .ok()
                     .flatten();
-            let snapshot = app.state::<AppState>().get_state();
+            let snapshot = app.state::<AppState>().runtime_state();
             let observed = observed.filter(|observation| observation.matches(&snapshot));
             let edge_activity = observed.as_ref().is_some_and(|observation| {
                 observation.state.controlling
```

---

### Incident Patch 3: `0e5969e5` (2026-11-30)
**Commit Message**: fix(windows): keep one browser native-host parent handle (#1450)

**File**: `crates/webcodex-browser/src/bridge/native.rs` (modified, +99/-5)
```diff
@@ -1,5 +1,7 @@
 //! Native Messaging host. Authentication stays in this process, never in the
 //! extension, stdout diagnostics, browser pages or model-visible output.
+#[cfg(all(test, windows))]
+mod tests;
 use super::{profiles, protocol, Hello, Rendezvous};
 use protocol::{EXTENSION_ID, MAX_COMMAND, MAX_RESPONSE, VERSION};
 use serde_json::json;
@@ -53,6 +55,100 @@ fn parent_pid() -> io::Result<u32> {
     }
 }
 
+struct ParentProcess {
+    pid: u32,
+    #[cfg(windows)]
+    process: std::os::windows::io::OwnedHandle,
+}
+
+impl ParentProcess {
+    fn capture() -> io::Result<Self> {
+        let pid = parent_pid()?;
+        let parent = Self {
+            pid,
+            #[cfg(windows)]
+            process: open_parent_process(pid)?,
+        };
+        parent.ensure_alive()?;
+        Ok(parent)
+    }
+
+    fn ensure_alive(&self) -> io::Result<()> {
+        #[cfg(windows)]
+        {
+            use std::os::windows::io::AsRawHandle;
+            use windows_sys::Win32::{
+                Foundation::{WAIT_FAILED, WAIT_OBJECT_0, WAIT_TIMEOUT},
+                System::Threading::WaitForSingleObject,
+            };
+            // The handle keeps the original process identity even after exit.
+            // A repeated Toolhelp snapshot is expensive and only returns the
+            // immutable creation-time parent PID; it cannot detect parent exit.
+            match unsafe { WaitForSingleObject(self.process.as_raw_handle(), 0) } {
+                WAIT_TIMEOUT => Ok(()),
+                WAIT_OBJECT_0 => Err(protocol::invalid()),
+                WAIT_FAILED => Err(io::Error::last_os_error()),
+                _ => Err(protocol::invalid()),
+            }
+        }
+        #[cfg(not(windows))]
+        {
+            if parent_pid()? == self.pid {
+                Ok(())
+            } else {
+                Err(protocol::invalid())
+            }
+        }
+    }
+}
+
+#[cfg(windows)]
+fn open_parent_process(pid: u32) -> io::Result<std::os::windows::io::OwnedHandle> {
+    use std::os::windows::io::{AsRawHandle, FromRawHandle, OwnedHandle, RawHandle};
+    use windows_sys::Win32::{
+        Foundation::{FILETIME, HANDLE},
+        System::Threading::{
+            GetCurrentProcess, GetProcessTimes, OpenProcess, PROCESS_QUERY_LIMITED_INFORMATION,
+            PROCESS_SYNCHRONIZE,
+        },
+    };
+
+    fn created_at(process: HANDLE) -> io::Result<u64> {
+        let mut created = FILETIME {
+            dwLowDateTime: 0,
+            dwHighDateTime: 0,
+        };
+        let mut exited = created;
+        let mut kernel = created;
+        let mut user = created;
+        if unsafe { GetProcessTimes(process, &mut created, &mut exited, &mut kernel, &mut user) }
+            == 0
+        {
+            return Err(io::Error::last_os_error());
+        }
+        Ok((u64::from(created.dwHighDateTime) << 32) | u64::from(created.dwLowDateTime))
+    }
+
+    let handle = unsafe {
+        OpenProcess(
+            PROCESS_SYNCHRONIZE | PROCESS_QUERY_LIMITED_INFORMATION,
+            0,
+            pid,
+        )
+    };
+    if handle.is_null() {
+        return Err(io::Error::last_os_error());
+    }
+    // Own immediately so errors during identity validation also close it.
+    let handle = unsafe { OwnedHandle::from_raw_handle(handle as RawHandle) };
+    // If the original parent exited before OpenProcess, its PID may now name a
+    // later process. That object cannot be our parent; fail closed.
+    if created_at(handle.as_raw_handle())? > created_at(unsafe { GetCurrentProcess() })? {
+        return Err(protocol::invalid());
+    }
+    Ok(handle)
+}
+
 /// Called only by the dedicated Native Messaging binary, not by a tool gateway.
 /// The manifest supplies the allowed caller origin; no endpoint/token argument is
 /// accepted. Stdio framing and caller identity are validated before connecting.
@@ -86,7 +182,7 @@ fn run_inner() -> io::Result<()> {
     {
         return Err(protocol::invalid());
     }
-    let parent = parent_pid()?;
+    let parent = ParentProcess::capture()?;
     let mut socket = TcpStream::connect_timeout(&config.address, Duration::from_secs(2))?;
     socket.set_read_timeout(Some(Duration::from_millis(100)))?;
     socket.set_write_timeout(Some(Duration::from_secs(1)))?;
@@ -96,7 +192,7 @@ fn run_inner() -> io::Result<()> {
         instance: config.instance,
         token: config.token,
         extension_id: EXTENSION_ID.into(),
-        parent_pid: parent,
+        parent_pid: parent.pid,
     };
     protocol::write_frame(
         &mut socket,
@@ -141,9 +237,7 @@ fn run_inner() -> io::Result<()> {
     )?;
     loop {
         // Exact parent lifetime, not an untrusted PID reported by JavaScript.
-        if parent_pid()? != parent {
-            return Err(protocol::invalid());
-        }
+        parent.ensure_alive()?;
         if let Some(value) = frames.poll(&mut socket)? {
             protocol::write_frame(&mut stdout, &value, MAX_
```

**File**: `crates/webcodex-browser/src/bridge/native/tests.rs` (added, +271/-0)
```diff
@@ -0,0 +1,271 @@
+//! Real Windows host lifecycle regression. Only fixture processes are terminated.
+use super::{open_parent_process, profiles, protocol, run, ParentProcess, Rendezvous};
+use std::{
+    io::{BufRead, BufReader, Write},
+    net::{TcpListener, TcpStream},
+    os::windows::io::{AsHandle, AsRawHandle, FromRawHandle, OwnedHandle, RawHandle},
+    process::{Child, Command, Stdio},
+    sync::mpsc,
+    thread,
+    time::{Duration, Instant},
+};
+use windows_sys::Win32::{
+    Foundation::{WAIT_OBJECT_0, WAIT_TIMEOUT},
+    System::Threading::{
+        OpenProcess, TerminateProcess, WaitForSingleObject, PROCESS_QUERY_LIMITED_INFORMATION,
+        PROCESS_SYNCHRONIZE, PROCESS_TERMINATE,
+    },
+};
+
+const CASE: &str =
+    "bridge::native::tests::native_host_exits_when_parent_exits_with_input_still_open";
+const ROLE: &str = "WEBCODEX_NATIVE_HOST_LIFETIME_FIXTURE";
+
+struct ChildCleanup(Child);
+impl ChildCleanup {
+    fn stop(&mut self) -> std::io::Result<()> {
+        if self.0.try_wait()?.is_some() {
+            return Ok(());
+        }
+        let _ = self.0.kill();
+        let state = unsafe { WaitForSingleObject(self.0.as_raw_handle(), 5_000) };
+        if state != WAIT_OBJECT_0 {
+            return Err(std::io::Error::new(
+                std::io::ErrorKind::TimedOut,
+                format!("fixture cleanup did not complete: wait result {state}"),
+            ));
+        }
+        self.0.try_wait()?;
+        Ok(())
+    }
+}
+impl Drop for ChildCleanup {
+    fn drop(&mut self) {
+        if let Err(error) = self.stop() {
+            cleanup_failure(&error.to_string());
+        }
+    }
+}
+
+fn cleanup_failure(message: &str) {
+    if thread::panicking() {
+        eprintln!("fixture cleanup failed during unwinding: {message}");
+    } else {
+        panic!("fixture cleanup failed: {message}");
+    }
+}
+
+// This handle is opened for a PID reported by our still-live fixture parent,
+// before that parent exits. Cleanup never looks up a PID again.
+struct HostCleanup(OwnedHandle);
+impl Drop for HostCleanup {
+    fn drop(&mut self) {
+        let handle = self.0.as_raw_handle();
+        unsafe {
+            if WaitForSingleObject(handle, 0) != WAIT_OBJECT_0 {
+                TerminateProcess(handle, 99);
+                let state = WaitForSingleObject(handle, 5_000);
+                if state != WAIT_OBJECT_0 {
+                    cleanup_failure(&format!("native host wait result {state}"));
+                }
+            }
+        }
+    }
+}
+
+fn fixture_command(role: &str) -> Command {
+    let mut command = Command::new(std::env::current_exe().unwrap());
+    command
+        .args(["--exact", CASE, "--ignored", "--nocapture"])
+        .env(ROLE, role)
+        .stdout(Stdio::null())
+        .stderr(Stdio::null());
+    command
+}
+
+fn accept(listener: &TcpListener) -> TcpStream {
+    listener.set_nonblocking(true).unwrap();
+    let deadline = Instant::now() + Duration::from_secs(10);
+    loop {
+        match listener.accept() {
+            Ok((stream, _)) => {
+                // Windows accepted sockets inherit the listener's mode.
+                stream.set_nonblocking(false).unwrap();
+                stream
+                    .set_read_timeout(Some(Duration::from_secs(5)))
+                    .unwrap();
+                stream
+                    .set_write_timeout(Some(Duration::from_secs(5)))
+                    .unwrap();
+                return stream;
+            }
+            Err(error) if error.kind() == std::io::ErrorKind::WouldBlock => {
+                assert!(Instant::now() < deadline, "fixture host did not connect");
+                thread::sleep(Duration::from_millis(10));
+            }
+            Err(error) => panic!("fixture accept failed: {error}"),
+        }
+    }
+}
+
+#[test]
+fn invalid_parent_process_fails_closed() {
+    assert!(open_parent_process(0).is_err());
+}
+
+#[test]
+#[ignore = "spawns an owned Windows process; run explicitly"]
+fn fixed_parent_handle_detects_exit() {
+    let mut child = ChildCleanup(
+        fixture_command("holder")
+            .stdin(Stdio::null())
+            .spawn()
+            .unwrap(),
+    );
+    let parent = ParentProcess {
+        pid: child.0.id(),
+        process: child.0.as_handle().try_clone_to_owned().unwrap(),
+    };
+    assert!(parent.ensure_alive().is_ok());
+    child.stop().unwrap();
+    assert!(
+        parent.ensure_alive().is_err(),
+        "an exited parent's retained handle must not authorize more work"
+    );
+}
+
+#[test]
+#[ignore = "spawns an owned Windows process; run explicitly"]
+fn newer_process_cannot_substitute_for_parent() {
+    let child = ChildCleanup(
+        fixture_command("holder")
+            .stdin(Stdio::null())
+            .spawn()
+            .unwrap(),
+    );
+    assert!(
+        open_parent_process(child.0.id()).is_err(),
+        "a process created after this host cannot be its original parent"
+    )
```

#### Recent Merged Pull Requests:
- **PR #1463** (2026-11-30): Fix trusted Skill execution beyond preview pagination limits (@yyjeqhc)
- **PR #1462** (2026-11-30): perf(console): skip session history in local fleet observations (@lucha0404)
- **PR #1461** (2026-11-30): fix(desktop): skip setup probes in native tray observation (@lucha0404)
- **PR #1455** (2026-11-28): fix(desktop): 修复设置误报操作占用并显示实际运行的操作 (@yyjeqhc)
- **PR #1453** (2026-11-28): fix(windows): avoid idle WSL wakeups and preserve project identity (@yyjeqhc)
- **PR #1452** (2026-11-28): fix(session): reserve the WAL writer before reading revisions (@yyjeqhc)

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

## X. trusted Skill execution beyond preview pagination limits

**RULE**:
When implementing operations in `crates/webcodex-core/src/runner_protocol.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in yyjeqhc/webcodex. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5fe966e3`: trusted Skill execution beyond preview pagination limits. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `crates/webcodex-core/src/runner_protocol.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    /// Source-pinned digest and byte size of a complete executable Skill resource.
    SkillResourceMetadata => RUNNER_CAPABILITY_SKILL_RESOURCE_METADATA("skill_resource_metadata"),
    v2_baseline = false {
        #[serde(default, skip_serializing_if = "is_false")]
        pub skill_resource_metadata: bool = false;
    }
                skill_resource_metadata: false,
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5fe966e3` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
