# Domain G — Architecture Intelligence: Architecture Intelligence: beautifulrem-tdl-next-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:16:54.023Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:16:54.023Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from beautifulrem-tdl-next-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/beautifulrem-tdl-next-learnings.md`  
> **Source**: github ([https://github.com/beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next))  
> **Source Version**: `f1845e4e`  
> **License**: AGPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-28T09:14:23.121Z  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): beautifulrem/tdl-next

---

## 1. Executive Forensic Architecture & System Mechanics

`beautifulrem/tdl-next` (`tdln`) is a high-throughput, memory-safe, resumable Telegram media transfer engine, CLI, and terminal user interface (TUI) written in pure Rust (Edition 2024, `unsafe_code = "forbid"`), replacing legacy Go-based implementations (`iyear/tdl`). It interfaces directly with Telegram’s distributed MTProto protocol via `grammers-mtsender`, `grammers-mtproto`, and `grammers-tl-types` across multiple geographically disparate Telegram Data Centers (DCs 1 through 5).

### Subsystem Boundaries & Decoupling

```
+--------------------------------------------------------------------------------------------------+
|                                    Presentation Layer                                            |
|   crates/tdl-cli (CLI Dispatch, Argument Parsing, JSON/JSONL Pipe Output, Headless Automation)    |
|   crates/tdl-tui (Ratatui Fullscreen Event Loop, Keyboard State Machine, Auth/Export Views)      |
|   crates/tdl-serve (Local HTTP Streaming Proxy for media playback via mpv/ffmpeg/vlc)             |
+--------------------------------------------------------------------------------------------------+
                                                 |
                                       [EngineEventBus / RPC]
                                                 v
+--------------------------------------------------------------------------------------------------+
|                                     Execution Engine                                             |
|   crates/tdl-engine                                                                              |
|   - EngineHandle: Single-flight coordinator, task lifecycle state transitions, worker pool       |
|   - DcPool: Multi-lane per-DC connection multiplexing, adaptive rate-limit backoff (FLOOD_WAIT)  |
|   - ActiveTaskGuard: RAII claim settlement, drop safety, and cancel coordination                 |
+--------------------------------------------------------------------------------------------------+
                        |                                                |
          [Exclusive File Lock / Transactions]                 [MTProto Frame Protocol]
                        v                                                v
+---------------------------------------------------+  +-------------------------------------------+
|               Storage & Secrets                   |  |            Transport & Protocol           |
|   crates/tdl-storage                              |  |   crates/tdl-protocol                     |
|   - Sqlite: Resumable chunk bitmap, task history  |  |   - MTProto TL serializers & auth handshake|
|   - SecretStore: OS keyring (D-Bus/Keychain)      |  |   - ChunkSpec validation (4 KiB / 1 KiB)  |
|     with encrypted file fallback + Zeroize-on-drop|  |   - Telegram RPC error classification     |
+---------------------------------------------------+  +-------------------------------------------+
                                                 |
                                                 v
+--------------------------------------------------------------------------------------------------+
|                                    Core Invariants & Primitives                                  |
|   crates/tdl-core                                                                                |
|   - ChunkBitmap: Disjoint non-adjacent interval coalescing [start, end)                          |
|   - Namespace: Strict sanitization against path traversal (no '..', '/', '\')                    |
|   - AppProfile: Redacted Debug credential container (Builtin, Desktop, Custom)                   |
|   - ExportStreamParser: O(1) memory single-pass streaming parser for gigabyte-scale chat exports |
|   - Brand: Sub-pixel terminal font renderer and truecolor/ANSI HSV gradients                     |
+--------------------------------------------------------------------------------------------------+
```

### Critical Subsystem Abstractions

1. **Deterministic Interval Coalescing (`ChunkBitmap`)**:
   Tracks downloaded file segments as half-open byte intervals $[start, end)$ strictly satisfying:
   $$\forall i < j, \quad \text{ranges}[i].end < \text{ranges}[j].start$$
   It maintains disjoint, sorted, non-adjacent ranges. Serialization encodes packed little-endian 16-byte pairs `(u64, u64)`, eliminating the high storage and memory overhead of per-chunk boolean arrays.
2. **Transfer Task State Machine (`TransferTask` & `TransferState`)**:
   Enforces a strict monotonic transition graph:
   $$\text{Queued} \rightarrow \text{Resolving} \rightarrow \text{Running} \rightarrow \{\text{Paused}, \text{WaitingRateLimit}\} \rightarrow \{\text{Completed}, \text{Canceled}, \text{Failed}\}$$
   Transitions from terminal states (`Completed`, `Canceled`) to any other state are strictly prohibited at the domain level.
3. **RAII Active Task Claim Settlement (`ActiveTaskGuard`)**:
   Tasks executed by engine workers are wrapped in an `ActiveTaskGuard`. On termination or abort, the guard's `Drop` implementation drives the claim to a settled state (`Unannounced`, `Active`, or `Settled(TransferState)`), guaranteeing that ungraceful shutdowns do not leave tasks orphaned in inconsistent `Running` states inside SQLite.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Monotonic Temporal State Barrier for Concurrent Event Streams
**RULE**:
When aggregating state transitions and telemetry samples across asynchronous, multi-threaded pipelines or distributed event buses, the receiver MUST enforce a strict causal ordering barrier. Late-arriving intermediate samples (such as progress ticks or metrics) MUST NOT overwrite or degrade a known terminal state (`Completed`, `Canceled`, `Terminated`). When reusing deterministic entity IDs across attempts, a successor attempt MUST strictly enforce an incremented temporal floor:
$$\text{incoming\_timestamp} \ge \text{prior\_timestamp} + \mathbb{I}(\text{prior is terminal})$$

**WHY**:
In asynchronous event-driven architectures, progress telemetry generated concurrently on worker threads often races against state transitions emitted on control channels. A worker emitting a 95% progress update at $t_1$ can have its message delivered over a channel after a control task commits $100\%$ `Completed` at $t_0$ ($t_1 > t_0$ in wall-clock time due to channel delays or preemption). Without a monotonic state-priority barrier, the late progress event revives the completed task into an active/incomplete state, corrupting user-facing status indicators, downstream database records, and pipeline automation.

**WHEN TO APPLY**:
Apply to any async CLI progress renderer, distributed job queue worker, streaming WebSocket UI reconciliation loop, or file transfer engine tracking concurrent chunk downloads.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum TransferUpdateKind {
    Progress,
    StateChange,
    Snapshot,
    Claim,
}

impl TransferUpdateKind {
    pub fn transition(from: Option<TransferState>, to: TransferState) -> Self {
        use TransferState::{Canceled, Failed, Paused, Queued, Running};
        match (from, to) {
            (Some(Queued | Paused | Failed), Running) => Self::Claim,
            (None, Paused | Canceled) => Self::Snapshot,
            _ => Self::StateChange,
        }
    }
}

pub fn is_stale_transfer_update(
    existing_ms: i64,
    existing_state: TransferState,
    incoming_ms: i64,
    incoming_state: TransferState,
    kind: TransferUpdateKind,
) -> bool {
    // 1. Clock regression check: older timestamps are unconditionally stale
    if existing_ms > incoming_ms {
        return true;
    }

    // 2. Terminal state immutability barrier
    if existing_state.is_terminal() && incoming_state != existing_state {
        return match kind {
            // A committed claim on a restart can legally revive a terminal ID to Running
            TransferUpdateKind::Claim => incoming_state != TransferState::Running,
            // A snapshot recovery must have a strictly newer timestamp to override
            TransferUpdateKind::Snapshot => existing_ms == incoming_ms,
            // Progress samples or plain StateChanges cannot revive a terminal state
            TransferUpdateKind::StateChange | TransferUpdateKind::Progress => true,
        };
    }

    // 3. Reject active progress samples when the entity is known to be idle/paused
    existing_ms == incoming_ms
        && kind == TransferUpdateKind::Progress
        && is_idle_task_state(existing_state)
        && incoming_state.is_active()
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Overwriting state purely based on timestamp comparison or naive assignment
pub fn record_progress_unsafe(task: &mut Task, incoming: ProgressUpdate) {
    // BUG: If incoming was delayed in an mpsc channel, incoming.timestamp can be >= task.updated_at
    // even though task was already marked 'Completed' by the main coordinator thread.
    // This turns a Completed task back into Running!
    if incoming.timestamp >= task.updated_at {
        task.state = incoming.state;
        task.bytes_done = incoming.bytes_done;
        task.updated_at = incoming.timestamp;
    }
}
```

**VERIFICATION METHOD**:
Property-based concurrency test sending an out-of-order sequence of interleaved `[Progress(50%), Completed(100%), Progress(50%)]` events to verify the terminal status is invariant:
```rust
#[test]
fn test_terminal_state_resists_late_progress_inversion() {
    let mut state = InlineProgressState::default();
    let id = TransferId::new();
    state.apply_event(EngineEvent::TaskAdded { task_id: id, total_bytes: 1000, .. }, false);
    state.apply_event(EngineEvent::TransferProgress(TaskProgressSnapshot { task_id: id, state: TransferState::Running, bytes_done: 500, updated_at_ms: 100, .. }), false);
    state.apply_event(EngineEvent::TaskStateChanged { task_id: id, from: Some(TransferState::Running), to: TransferState::Completed, at_ms: 200, .. }, false);
    // Simulate late progress update delivered at at_ms: 201
    state.apply_event(EngineEvent::TransferProgress(TaskProgressSnapshot { task_id: id, state: TransferState::Running, bytes_done: 500, updated_at_ms: 201, .. }), false);
    assert_eq!(state.tasks[&id].state, TransferState::Completed);
    assert_eq!(state.tasks[&id].bytes_done, 1000);
}
```

---

### 2. Disallow Dry-Run Exit Masking for Policy-Forbidden Invocations
**RULE**:
A command-line interface or automation tool MUST NOT return exit status `0` (`SUCCESS`) on a `--dry-run` or preview execution if the requested operation is deprecated, disabled, or rejected by architectural security policies. `--dry-run` MUST only return `0` when the proposed mutation would succeed if executed without `--dry-run`. If an operation is unconditionally blocked, previewing it MUST output the structured preview or warning and return a non-zero exit status (`1` or specific error code).

**WHY**:
In automated CI/CD deployments and operator orchestration scripts, `--dry-run` is universally used as a pre-flight validation gate:
```bash
if tdln ext install --dry-run dangerous-plugin; then
    tdln ext install dangerous-plugin
fi
```
If the dry-run command returns exit code `0` when the feature is deprecated or blocked, the caller assumes the configuration is valid and safe to proceed. Returning exit code `1` while simultaneously emitting the preview to stdout/stderr preserves auditability and stops automation pipelines from progressing down invalid or dangerous code paths.

**WHEN TO APPLY**:
All CLI utilities supporting preview flags (`--dry-run`, `--check`, `--validate`, `--plan`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum CliExit {
    Ok = 0,
    General = 1,
    Usage = 2,
    Auth = 3,
}

fn report_blocked_action(
    action: &str,
    err_msg: &str,
    dry_run: bool,
    json: bool,
) -> Result<CliExit, CliError> {
    if json {
        write_json_stdout(&json!({
            "action": action,
            "deprecated": true,
            "dry_run": dry_run,
            "blocked": true,
            "execution_blocked": true
        }))?;
    } else if dry_run {
        write_stdout_line(&format!("[dry-run] Extension {action} is blocked/deprecated: {err_msg}"))?;
    } else {
        write_stderr_line(err_msg)?;
    }
    // Universal Invariant: Blocked or illegal operations MUST fail the dry-run preflight.
    Ok(CliExit::General)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Returning Ok(0) on dry run for unsupported or forbidden operations
fn report_blocked_action_unsafe(action: &str, dry_run: bool) -> Result<CliExit, CliError> {
    if dry_run {
        // BUG: Preflight script thinks the operation is valid and executable!
        println!("[dry-run] Action {} is disabled", action);
        Ok(CliExit::Ok)
    } else {
        eprintln!("Action {} is disabled", action);
        Ok(CliExit::General)
    }
}
```

**VERIFICATION METHOD**:
CLI integration test verifying non-zero exit code on dry-run of blocked capabilities:
```rust
#[test]
fn test_blocked_extension_dry_run_exits_with_code_one() {
    let out = tdln_cmd().args(&["ext", "install", "--dry-run", "owner/repo"]).output().unwrap();
    assert_eq!(out.status.code(), Some(1));
    assert!(String::from_utf8_lossy(&out.stdout).contains("[dry-run]"));
}
```

---

### 3. Verification Preconditions on Local-Purge vs Remote-Revocation State Operations
**RULE**:
When an operation clears or purges local metadata, cache entries, or profile records, the implementation MUST verify that the entity lacks valid persistent credentials before treating it as an "empty profile." If valid credentials exist or cannot be verified (e.g., storage contention or locked keyring), the system MUST NOT purge the local record under the assumption that it is an empty shell. Furthermore, local-only cleanup procedures MUST NEVER invoke remote revocation APIs (e.g., Telegram's `auth.logOut`).

**WHY**:
In multi-device, multi-datacenter protocols, triggering an upstream logout RPC (`auth.logOut`) invalidates the auth key globally on Telegram servers across all active DC sessions. If a user has a temporary OS keychain unlock failure or an interrupted local state write, their local profile might appear to lack credentials. If the application naively treats this as a broken session and invokes remote logout, it wipes out active downloads, revokes server-side session keys, and forces re-authentication on other devices. Local cache resets must be strictly decoupled from upstream session revocation.

**WHEN TO APPLY**:
Account managers, credential stores, cloud authentication caches, and resumable session pools.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub enum Removal<'a> {
    Logout(Option<&'a SessionRevision>),
    EmptyProfile(&'a SessionRevision),
}

pub async fn purge_namespace(
    storage: &StorageHandle,
    secrets: &SecretStore,
    namespace: Namespace,
    expected: Option<SessionRevision>,
    require_empty: bool,
) -> Result<(), StorageError> {
    let sec = secrets.lock().await;

    if require_empty {
        // Recheck under exclusive lock: Ensure no credentials actually exist in the secret store.
        match sec.load_account(&namespace) {
            Err(StorageError::SecretNotFound(_)) => {
                // Verified safe: No credentials exist. Delete local SQLite profile only.
                return storage.delete_namespace_unlocked(&namespace).await;
            }
            Err(err) => return Err(err),
            Ok(_) => {
                // Invariant violation: Credentials actually exist! Halt destructive cleanup.
                return Err(StorageError::InvalidConfig(format!(
                    "credentials exist for namespace '{namespace}'. Refresh account list before continuing"
                )));
            }
        }
    }

    // Full logout path: Purge credentials and delete storage with secret rollback on failure
    let prev = sec.purge_namespace_returning_previous(&namespace)?;
    storage.delete_namespace_unlocked(&namespace).await
        .map_err(|err| err.with_secret_rollback(sec.restore_namespace_secrets(&namespace, prev)))
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Conflating local profile cleanup with full account logout
pub async fn clear_profile_unsafe(engine: &Engine, ns: &str) -> Result<(), Error> {
    // BUG: If credentials were not loaded due to a transient D-Bus error,
    // calling logout() reaches out to Telegram servers and revokes the entire authorization!
    engine.backend.log_out().await?; // DESTRUCTIVE: Revokes valid session on Telegram DCs!
    engine.storage.delete_namespace(ns).await?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Mock test verifying that when local profile cleanup is invoked, no remote RPC is dispatched, and if credentials exist, the operation aborts:
```rust
#[tokio::test]
async fn test_empty_profile_purge_never_calls_remote_logout() {
    struct MockHooks;
    #[async_trait]
    impl InMemHooks for MockHooks {
        async fn on_log_out(&self) -> Option<Result<(), ProtocolError>> {
            panic!("clearing a local profile must NEVER revoke a Telegram session remotely");
        }
    }
    let engine = setup_mock_engine(Arc::new(MockHooks)).await;
    let revision = engine.storage().session_revision(&Namespace::default()).await.unwrap();
    // Must execute locally without hitting MockHooks::on_log_out
    let result = engine.try_clear_empty_profile_if_current(&revision).await;
    assert!(result.is_ok());
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Late Progress Events Reviving Finished Transfers & Clock Inversion (BUG-TDLN-01)
- **Context**: `crates/tdl-cli/src/progress/state.rs`, `crates/tdl-engine/src/events.rs`, `crates/tdl-engine/src/engine/transfers.rs`
- **What Was Expected**: When a transfer finishes (`Completed` or `Canceled`), subsequent event arrivals must not downgrade the progress bar or revive the transfer into `Running`. Subsequent restarts of the same transfer ID via `--restart` must correctly start fresh and show zero progress.
- **What Actually Happened**: Transfer progress events generated concurrently on worker threads arrived after the control channel emitted `TaskStateChanged { to: TransferState::Completed }`. When a worker thread posted its final progress sample at $t = \text{now} + 1\text{ms}$, `InlineProgressState::record_progress` accepted the event because its timestamp was newer than the completion timestamp, reverting the task back to `TransferState::Running` with incomplete byte counts. Additionally, when a user immediately restarted the transfer, clock drift or shared timestamps caused successor attempts to be dropped as stale.
- **Evidence in Repo**: Commit `a27c2526` ("fix(progress): keep late events from reviving finished transfers (#76)").
- **Root Cause**: `is_stale_transfer_update` relied on a naive boolean flag (`progress_only`) and timestamp ordering without differentiating update origins (`TransferUpdateKind`: `Progress`, `StateChange`, `Snapshot`, `Claim`). Terminal states were not immune to incoming `Progress` events if the progress event possessed a timestamp $\ge$ the terminal transition timestamp.
- **Remediation Code Diff**:
```rust
// - Old check allowed late progress to override terminal state if timestamp was newer
// pub fn is_stale_transfer_update(
//     existing_ms: i64,
//     existing_state: TransferState,
//     incoming_ms: i64,
//     incoming_state: TransferState,
//     progress_only: bool,
// ) -> bool {
//     if existing_ms != incoming_ms {
//         return existing_ms > incoming_ms;
//     }
//     (existing_state.is_terminal() && !incoming_state.is_terminal())
//         || (progress_only && is_idle_task_state(existing_state) && incoming_state.is_active())
// }

// + New invariant: Terminal states can only be superseded by a verified restart Claim
pub fn is_stale_transfer_update(
    existing_ms: i64,
    existing_state: TransferState,
    incoming_ms: i64,
    incoming_state: TransferState,
    kind: TransferUpdateKind,
) -> bool {
    if existing_ms > incoming_ms {
        return true;
    }
    if existing_state.is_terminal() && incoming_state != existing_state {
        return match kind {
            TransferUpdateKind::Claim => incoming_state != TransferState::Running,
            TransferUpdateKind::Snapshot => existing_ms == incoming_ms,
            TransferUpdateKind::StateChange | TransferUpdateKind::Progress => true,
        };
    }
    existing_ms == incoming_ms
        && kind == TransferUpdateKind::Progress
        && is_idle_task_state(existing_state)
        && incoming_state.is_active()
}
```
- **Lesson**: Concurrency control models must treat state machine transitions and telemetry samples as separate classification categories; timestamps alone cannot arbitrate precedence across distinct event semantics.

---

### Incident 2: Dry-Run Mode Masking Policy/Security Rejections with Exit 0 (BUG-TDLN-02)
- **Context**: `crates/tdl-cli/src/commands/extension.rs`, `crates/tdl-cli/tests/integration/cli_binary_tests.rs`
- **What Was Expected**: Invoking deprecated or security-prohibited subcommands (`tdln ext install`, `tdln ext upgrade`) with `--dry-run` must produce an error exit code `1` while showing the reason for deprecation.
- **What Actually Happened**: The CLI returned `CliExit::Ok` (`0`) whenever `--dry-run` was supplied, misleading automation scripts into concluding that extension installation was valid and supported.
- **Evidence in Repo**: Commit `70543e3a` ("fix(cli): return failure for blocked extension previews (#74)").
- **Root Cause**: `report_blocked_action` unconditionally inspected the `dry_run` flag and mapped it to `CliExit::Ok`.
- **Remediation Code Diff**:
```rust
// - Buggy code allowed dry-run to exit 0 on blocked/deprecated operations
// Ok(if dry_run {
//     CliExit::Ok
// } else {
//     CliExit::General
// })

// + Fixed pattern: Always fail blocked commands with exit code 1 regardless of dry-run
Ok(CliExit::General)
```
- **Lesson**: Dry-run preview execution is a projection of actual execution outcome; if an operation is forbidden at runtime, its dry-run simulation must also return a failure exit code.

---

### Incident 3: Accidental Remote Session Revocation During Local Empty Profile Cleanup (BUG-TDLN-03)
- **Context**: `crates/tdl-engine/src/services/account.rs`, `crates/tdl-storage/src/secrets/snapshot.rs`
- **What Was Expected**: Clearing an empty local profile (e.g. SQLite database leftover when no credentials are in the OS keyring) must remove local tables without touching Telegram’s remote auth servers.
- **What Actually Happened**: The account deletion routine lacked a distinction between local empty-profile recovery and full user-requested `logout`. Running profile recovery on an unauthenticated profile could trigger remote `log_out` RPCs or fail catastrophically if an account lock was active, potentially invalidating active keys.
- **Evidence in Repo**: Commit `f1845e4e` ("feat(tui): guide account onboarding and local profile recovery (#72)").
- **Root Cause**: `logout` and profile cleanup were conflated into a single execution path that lacked double-checked validation of secret existence under an exclusive file lock.
- **Remediation Code Diff**:
```rust
// + Added discrete Removal enum and purge_empty_profile with credential absence verification
pub(crate) enum Removal<'a> {
    Logout(Option<&'a tdl_storage::SessionRevision>),
    EmptyProfile(&'a tdl_storage::SessionRevision),
}

if matches!(removal, Removal::EmptyProfile(_)) {
    let engine = engine.clone();
    tokio::spawn(async move {
        let _guard = guard; // Retain exclusive account lock
        engine
            .storage()
            .purge_empty_profile(engine.secrets(), revision)
            .await
    })
    .await
    .map_err(|err| EngineError::Io(format!("profile cleanup task failed: {err}")))??;
    return Ok(Some(LogoutSummary {
        namespace: target_ns,
        remote_logged_out: false,
        local_purged: true,
    }));
}
```
- **Lesson**: Disentangle remote state mutation from local state pruning, and re-validate invariants under an exclusive resource lock immediately prior to mutation.

---

### Incident 4: Headless D-Bus Secret Service API Failure Crashing CLI Login on Headless VPS (BUG-TDLN-04)
- **Context**: `crates/tdl-storage/src/secrets/mod.rs`, Issue #6 ("tdl login failed")
- **What Was Expected**: Logging in via QR code or phone code on a headless Linux server (Ubuntu Server without X11 or a running desktop D-Bus session) must fall back gracefully to encrypted local storage or clearly prompt the user.
- **What Actually Happened**: The `keyring-rs` Secret Service API failed with: `error: storage error: secret store unavailable: Couldn't access platform storage: SS error: result not returned from SS API`. The command aborted immediately, making login impossible on VPS instances.
- **Evidence in Repo**: Issue #6 resolution and `Dockerfile`: `ENV TDLN_DISABLE_KEYRING=1`.
- **Root Cause**: Hard dependency on the platform D-Bus Secret Service provider without automated environment detection or transparent fallback to encrypted on-disk storage.
- **Remediation Code Diff**:
```rust
// Environment flag bypass for headless environments
pub fn open_platform_keyring() -> Result<Box<dyn KeyringBackend>, StorageError> {
    if std::env::var("TDLN_DISABLE_KEYRING").map_or(false,

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
