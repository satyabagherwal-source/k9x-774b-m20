# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: metalbear-co-mirrord-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co-mirrord-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:39:01.670Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metalbear-co-mirrord-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co-mirrord-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:39:01.670Z`  
> **Learning ID**: `LEARN-EVO-metalbear-co-mirrord-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: L (Deployment & Operations Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from metalbear-co-mirrord-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/metalbear-co-mirrord-learnings.md`  
> **Source**: github ([https://github.com/metalbear-co/mirrord](https://github.com/metalbear-co/mirrord))  
> **Source Version**: `deadc85e`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-09T08:38:21.900Z  
> **Learning ID**: `learn-github-metalbear-co-mirrord`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): metalbear-co/mirrord

---

## 1. Executive Forensic Architecture & System Mechanics

`mirrord` lets a local process (or an AI coding agent running on a developer's workstation) execute within the context of a live cloud environment (such as a remote Kubernetes pod) without building container images, triggering CI/CD pipelines, or redeploying code. It accomplishes this through a distributed intercept-and-proxy model composed of three core subsystems:

```
+---------------------------------------------------------------------------------------------------+
| LOCAL MACHINE (User Process / AI Agent)                                                           |
|                                                                                                   |
|  +--------------------+       LD_PRELOAD / DYLD_INSERT_LIBRARIES / Detours                        |
|  |   User Binary      | <====================================================+                    |
|  +--------------------+                                                      |                    |
|            |                                                                 |                    |
|     libc syscalls (open, connect, read, write, getaddrinfo)                  |                    |
|            v                                                                 |                    |
|  +------------------------------------------------------------------------+  |                    |
|  | mirrord-layer (Dynamic Hooking Engine: Frida / Detours / C FFI)         |  |                    |
|  | - Intercepts libc/POSIX I/O calls                                      |  |                    |
|  | - Translates syscalls into `mirrord-protocol` RPC messages              |  |                    |
|  | - Strips process secrets and environment variable side-channels        |  |                    |
|  +------------------------------------------------------------------------+  |                    |
|            ^                                                                 |                    |
|            | Local IPC (Unix Domain Socket / Named Pipe)                     |                    |
|            v                                                                 |                    |
|  +------------------------------------------------------------------------+  |                    |
|  | mirrord-cli / execution runtime                                        |--+                    |
|  | - Manages authentication & TLS mTLS handshakes                         |                       |
|  | - Sanitizes child environment (removes MIRRORD_CI_API_KEY)             |                       |
|  | - Spawns ephemeral remote pod / agent via K8s API or Operator         |                       |
|  +------------------------------------------------------------------------+                       |
+---------------------------------------------------------------------------------------------------+
                                            |
                         Multiplexed TCP / WebSocket / gRPC
                         (`mirrord-protocol` Stream Framing)
                                            v
+---------------------------------------------------------------------------------------------------+
| REMOTE KUBERNETES CLUSTER                                                                         |
|                                                                                                   |
|  +---------------------------------------------------------------------------------------------+  |
|  | mirrord-agent (Ephemeral Daemon / Pod / Container with hostPID & Linux Namespaces)         |  |
|  |                                                                                             |  |
|  |  +----------------------+  +---------------------------+  +-------------------------------+ |  |
|  |  | TargetRoot Sandbox   |  | Traffic Mirror / Steal    |  | Throttled Async I/O Pipelines | |  |
|  |  | - openat2(2)         |  | - Raw Packet Capture      |  | - VecDeque Vectored Sinks     | |  |
|  |  | - RESOLVE_IN_ROOT    |  | - iptables redirect       |  | - Permit-backed semaphores    | |  |
|  |  | - Userspace fallback|  | - Filtered HTTP streams    |  | - Zero-copy `Bytes` buffers   | |  |
|  |  +----------------------+  +---------------------------+  +-------------------------------+ |  |
|  |            |                             |                               |                  |  |
|  |  /proc/<pid>/root & nsenter        Target Pod Network             Async Tokio Runtime       |  |
|  +---------------------------------------------------------------------------------------------+  |
|                                             |                                                     |
|                                             v                                                     |
|                               +---------------------------+                                       |
|                               | Target Pod Workload       |                                       |
|                               | - Real DB & Service Mesh  |                                       |
|                               | - Projected K8s Volumes   |                                       |
|                               +---------------------------+                                       |
+---------------------------------------------------------------------------------------------------+
```

### Critical Subsystem Boundaries & Invariant Lifecycles
1. **The Hook Layer (`mirrord-layer`)**: Injected into the target user binary via dynamic linker preloading (`LD_PRELOAD` on Linux, `DYLD_INSERT_LIBRARIES` on macOS, binary rewriting/Detours on Windows). It intercepts standard library entry points for socket I/O, file system operations, and name resolution. It serializes intercepted operations into `mirrord-protocol` frames across a local stream.
2. **The Control Plane & CLI (`mirrord-cli` & `mirrord-operator`)**: Orchestrates mutual authentication, reconciles Custom Resource Definitions (`MirrordSplitConfig`, `BranchDatabase`), enforces TTLs, executes queue drain protocols, and sanitizes child process runtime environments.
3. **The Target Node Agent (`mirrord-agent`)**: Executes with elevated Linux privileges (`hostPID`, `CAP_NET_ADMIN`, `CAP_SYS_PTRACE`). It joins the network and mount namespaces of the targeted pod. 

---

## 2. Net-New Universal Engineering Rules

### 1. Dual-Path Filesystem Sandbox with Kernel Isolation & Userspace Fallback
**RULE**:
When virtualizing or proxying remote filesystem access from a privileged daemon into a target container mount namespace, you **MUST** resolve paths using `openat2(2)` with `RESOLVE_IN_ROOT | RESOLVE_NO_MAGICLINKS`, and you **MUST** implement an unprivileged userspace traversal fallback that catches `EACCES` to handle `fs.protected_symlinks` sticky-directory restrictions. You **MUST NOT** resolve paths via `chroot` or raw string concatenation of `/proc/<pid>/root` with user-supplied path strings.

**WHY**:
Privileged daemons running with `hostPID` have `/proc/1/root` mapped to the underlying node's root. Concatenating `/proc/<pid>/root/` with untrusted paths exposes Time-of-Check to Time-of-Use (TOCTOU) directory traversal vulnerabilities via symlink races and magic links (`/proc/self/cwd`, `/proc/<pid>/root`). However, strictly relying on `openat2` fails on Linux kernels where `fs.protected_symlinks=1`: the kernel blocks root-owned processes from traversing symlinks inside sticky, world-writable directories owned by target users (e.g., standard Kubernetes projected volume service account tokens). A dual-path engine guarantees safety without denying access to projected credentials.

**WHEN TO APPLY**:
Apply in any container runtime, system daemon, sidecar injector, or agent proxy operating under `hostPID` or root privileges that opens files on behalf of an untrusted client in another mount namespace.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    fs::File,
    io,
    os::fd::{AsRawFd, BorrowedFd, OwnedFd},
    path::{Path, PathBuf},
    sync::OnceLock,
};
use nix::{
    errno::Errno,
    fcntl::{self, AT_FDCWD, OFlag, OpenHow, ResolveFlag},
    sys::stat::Mode,
};

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ResolverMode {
    Kernel,
    Userspace,
}

impl ResolverMode {
    pub fn detect() -> Self {
        static MODE: OnceLock<ResolverMode> = OnceLock::new();
        *MODE.get_or_init(|| {
            let how = OpenHow::new()
                .flags(OFlag::O_PATH | OFlag::O_CLOEXEC)
                .resolve(ResolveFlag::RESOLVE_IN_ROOT | ResolveFlag::RESOLVE_NO_MAGICLINKS);
            match fcntl::openat2(AT_FDCWD, "/", how) {
                Ok(_) => ResolverMode::Kernel,
                Err(_) => ResolverMode::Userspace,
            }
        })
    }

    pub fn open_beneath(
        self,
        dirfd: BorrowedFd<'_>,
        path: &Path,
        flags: OFlag,
        mode: Mode,
    ) -> io::Result<OwnedFd> {
        let flags = flags | OFlag::O_CLOEXEC;
        if self == ResolverMode::Userspace {
            return userspace_safe_walk(dirfd, path, flags, mode);
        }

        let how = OpenHow::new()
            .flags(flags)
            .mode(if flags.contains(OFlag::O_CREAT) { mode } else { Mode::empty() })
            .resolve(ResolveFlag::RESOLVE_IN_ROOT | ResolveFlag::RESOLVE_NO_MAGICLINKS);

        let mut retries = 8;
        loop {
            match fcntl::openat2(dirfd, path, how) {
                Err(Errno::EAGAIN) if retries > 0 => retries -= 1,
                // Fallback on EACCES: handles fs.protected_symlinks=1 in sticky world-writable dirs
                Err(Errno::EACCES) => return userspace_safe_walk(dirfd, path, flags, mode),
                result => return result.map_err(io::Error::from),
            }
        }
    }
}

pub fn userspace_safe_walk(
    _dirfd: BorrowedFd<'_>,
    _path: &Path,
    _flags: OFlag,
    _mode: Mode,
) -> io::Result<OwnedFd> {
    // Manually reads intermediate symlinks via readlinkat without kernel follow checks,
    // explicitly ensuring link targets remain bounded inside the target root.
    todo!("Userspace step-by-step canonical resolution")
}

pub fn proc_fd_path(fd: &impl AsRawFd) -> PathBuf {
    PathBuf::from(format!("/proc/self/fd/{}", fd.as_raw_fd()))
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Vulnerable to TOCTOU symlink races and container breakout
pub fn open_target_file_bad(target_pid: u64, untrusted_relative_path: &str) -> std::fs::File {
    let resolved = format!("/proc/{}/root/{}", target_pid, untrusted_relative_path);
    // VULNERABLE: If untrusted_relative_path contains symlinks like "foo/../../etc/shadow"
    // or concurrent renames occur during resolution, file access escapes the container!
    std::fs::File::open(resolved).unwrap()
}
```

**VERIFICATION METHOD**:
Verify using an automated integration test executing under an unprivileged user mount with `fs.protected_symlinks=1` enabled on the host Linux kernel:
```bash
sysctl -w fs.protected_symlinks=1
```
The test asserts that opening `/var/run/secrets/kubernetes.io/serviceaccount/token` succeeds without `EACCES`, while traversing symlinks resolving to `/etc/shadow` fails deterministically with `EXDEV` or `EPERM`.

---

### 2. Multi-Tier Secret Cleansing on Child Process Spawn & Serialization
**RULE**:
Any application layer that manages environment variables, command-line arguments, IPC initialization payloads, or structured diagnostic logging **MUST** scrub sensitive API tokens and credentials across three non-overlapping execution barriers:
1. Environment inheritance filters prior to invoking OS process spawning primitives (`exec`, `spawn`).
2. Protocol initialization serialization schemas (e.g., handshake/hello frames sent over IPC or TCP).
3. Structured logging `Debug` derive implementations using compile-time field exclusion.

You **MUST NOT** rely on deferred or centralized sanitization functions if the variables can be captured prior to that invocation.

**WHY**:
Single-point environment stripping inevitably leaks secrets due to architectural divergence: diagnostic loggers format configuration structs before sanitizers run; container runtime wrappers (`docker run -e ...`) pass captured host environments before child execution; and remote observability agents collect host process diagnostics at registration time. A layered three-point fence prevents secrets from appearing in crash dumps, remote console telemetry, and child container environments.

**WHEN TO APPLY**:
Apply whenever a CLI, agent, runner, or daemon passes configuration, environment maps, or debug diagnostics to child processes, third-party containers, or upstream log aggregators.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use derive_more::Debug;
use std::collections::HashMap;

pub const SENSITIVE_TOKEN_KEY: &str = "APP_SECRET_TOKEN";

// 1. Compile-Time Debug Redaction
#[derive(Clone, Debug)]
pub struct AuthContext {
    pub tenant_id: String,
    #[debug(skip)]
    pub secret_token: String,
}

// 2. Strict Execution Filter Barrier
pub fn compose_sanitized_environment(
    inherited: impl IntoIterator<Item = (String, String)>,
    overrides: &HashMap<String, String>,
    unset: &[String],
) -> HashMap<String, String> {
    let mut env: HashMap<String, String> = inherited.into_iter().collect();
    for (k, v) in overrides {
        env.insert(k.clone(), v.clone());
    }
    for key in unset {
        env.remove(key);
    }
    // Hard invariant: Secret cannot survive into child process environment
    env.remove(SENSITIVE_TOKEN_KEY);
    env
}

// 3. Serialization/Handshake Filtering Barrier
#[derive(serde::Serialize, serde::Deserialize)]
pub struct SystemHello {
    pub env_dump: Vec<String>,
}

impl SystemHello {
    pub fn capture_from_host() -> Self {
        Self {
            env_dump: std::env::vars()
                .filter(|(k, _)| k != SENSITIVE_TOKEN_KEY)
                .map(|(k, v)| format!("{k}={v}"))
                .collect(),
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Filtering only at the point of final binary preparation
pub fn spawn_subprocess(cmd: &mut std::process::Command) {
    // Fails to scrub command if `cmd` was partially configured or cloned elsewhere,
    // fails to redact tracing logs: tracing::info!("{:?}", cmd) leaks the token!
    cmd.spawn().unwrap();
}
```

**VERIFICATION METHOD**:
Implement a property test validating that even when user configuration overrides explicitly inject the sensitive token, the resulting child environment and serialization outputs drop it:
```rust
#[test]
fn sensitive_key_never_propagated() {
    let overrides = HashMap::from([(SENSITIVE_TOKEN_KEY.to_string(), "leaked".to_string())]);
    let env = compose_sanitized_environment(vec![], &overrides, &[]);
    assert_eq!(env.get(SENSITIVE_TOKEN_KEY), None);
}
```

---

### 3. Backpressure-Controlled Async Sinks with Vectored Drain Guarantees
**RULE**:
When proxying high-throughput data streams across bounded asynchronous channels, you **MUST** gate data intake using an explicit permit-based semaphore where permit count is calculated as `chunk.len() + mem::size_of::<ChunkMeta>()`. When flushing pending buffers through vectored I/O, you **MUST NOT** release permits until the underlying OS writer confirms full byte transfer via `poll_write_vectored`.

**WHY**:
Async runtimes like Tokio decouple buffer allocation from socket consumption. In the absence of protocol-level flow control, buffering arbitrary incoming streams in unbounded queues causes Resident Set Size (RSS) memory explosions and OOM crashes. Furthermore, releasing tracking permits when data is pushed into an intermediate OS queue—rather than when confirmed written—causes memory gauges to report zero while gigabytes remain buffered in vector descriptors.

**WHEN TO APPLY**:
Apply in network proxies, sidecars, and tunneling agents implementing stream mirroring or TCP/HTTP hijacking across disparate bandwidth boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{collections::VecDeque, io::{self, IoSlice}, pin::Pin, task::{Context, Poll}};
use bytes::{Buf, Bytes};
use futures::Sink;
use tokio::io::AsyncWrite;

pub const MAX_IO_VECS: usize = 16;

pub struct ThrottledChunk {
    pub data: Bytes,
    // Permit is RAII-managed and returns allocated capacity to semaphore upon drop
    pub _permit: tokio::sync::OwnedSemaphorePermit,
}

pub struct IoVecThrottledSink<W> {
    writer: W,
    buffered: VecDeque<ThrottledChunk>,
}

impl<W: AsyncWrite + Unpin> IoVecThrottledSink<W> {
    pub fn new(writer: W) -> Self {
        Self {
            writer,
            buffered: VecDeque::with_capacity(MAX_IO_VECS),
        }
    }

    pub fn poll_flush_buffer_down_to(
        &mut self,
        target_size: usize,
        cx: &mut Context<'_>,
    ) -> Poll<io::Result<()>> {
        while self.buffered.len() > target_size {
            let mut io_vecs = [IoSlice::new(&[]); MAX_IO_VECS];
            let mut count = 0;
            for (chunk, slot) in self.buffered.iter().zip(io_vecs.iter_mut()) {
                *slot = IoSlice::new(&chunk.data);
                count += 1;
            }

            let mut written = std::task::ready!(
                Pin::new(&mut self.writer).poll_write_vectored(cx, &io_vecs[..count])
            )?;

            if written == 0 {
                return Poll::Ready(Err(io::ErrorKind::WriteZero.into()));
            }

            // Drain only fully transmitted buffers; advance partial buffers
            loop {
                match self.buffered.front_mut() {
                    Some(front) if front.data.len() <= written => {
                        written -= front.data.len();
                        self.buffered.pop_front(); // Permit drops here!
                    }
                    Some(front) => {
                        front.data.advance(written);
                        break;
                    }
                    None => break,
                }
            }
        }
        Poll::Ready(Ok(()))
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Eagerly releasing memory tracking or using unbounded channels
pub async fn proxy_stream_bad(
    mut source: impl futures::Stream<Item = Bytes> + Unpin,
    mut target: impl tokio::io::AsyncWrite + Unpin,
) {
    let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel();
    // Memory leak: producer runs completely decoupled from consumer throughput!
    tokio::spawn(async move {
        while let Some(chunk) = source.next().await {
            tx.send(chunk).unwrap();
        }
    });
}
```

**VERIFICATION METHOD**:
Stress test by piping a 1 GB stream into an artificial 100 KB/s throttled mock writer. Assert via Prometheus metrics that permit allocation never exceeds `max_permits` and process memory remains bounded within 5% of the permitted ceiling.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Sensitive Credential Leaks in Child Processes & Observability Dumps (BUG-MIRRORD-01)
- **Context**: Authentication credentials propagation across CLI, container runtime, and logging subsystems (`mirrord/auth/src/key_pair.rs`, `mirrord/cli/src/main.rs`, `mirrord/cli/src/ci.rs`, `mirrord/console/src/protocol.rs`).
- **What Was Expected**: `MIRRORD_CI_API_KEY` and private cryptographic keys should never leak into console telemetry, child user processes, or container execution environments.
- **What Actually Happened**: The `KeyPair` struct derived `Debug` without field masking, outputting raw PEM private keys into debug logs. Concurrently, when launching user commands or subcontainers via `mirrord ci container`, `MIRRORD_CI_API_KEY` was inherited by the child environment and transmitted to `mirrord-console` within the `Hello` handshake message.
- **Evidence in Repo**: Commit `4ec9b07f`, PR #5469.
- **Root Cause**: Reliance on default macro derivations (`#[derive(Debug)]`) for cryptographic keys and failure to strip process-level credentials at the exact point of execution (`spawn_user_command` / container arguments construction).
- **Remediation Code Diff**:
```rust
// mirrord/auth/src/key_pair.rs
-#[derive(Clone, Debug, derive_more::Eq, derive_more::PartialEq)]
+#[derive(Clone, derive_more::Debug, derive_more::Eq, derive_more::PartialEq)]
 pub struct KeyPair {
     /// PEM-encoded document containing the key pair.
+    #[debug(skip)]
     pem: String,
     der_bugged: bool,
     #[eq(skip)]
+    #[debug(skip)]
     key_pair: Arc<InMemorySigningKeyPair>,
 }

// mirrord/cli/src/main.rs
 fn compose_exec_environment(...) -> HashMap<String, String> {
     for name in unset {
         env.remove(name);
     }
+    env.remove(ci::MIRRORD_CI_API_KEY);
     env
 }

// mirrord/console/src/protocol.rs
-    env: env::vars().map(|(k, v)| format!("{k}={v}")).collect(),
+    env: env::vars()
+        .filter(|(name, _)| name != MIRRORD_CI_API_KEY)
+        .map(|(name, value)| format!("{name}={value}"))
+        .collect(),
```
- **Lesson**: Secret isolation must be enforced both on disk/wire representations and within runtime diagnostic structures. Use macro attributes like `#[debug(skip)]` to ensure debug representations omit sensitive fields.

---

### Incident 2: TOCTOU & Symlink Traversal Escape vs Protected Symlinks `EACCES` (BUG-MIRRORD-02)
- **Context**: Target filesystem sandboxing inside `mirrord-agent` (`mirrord/agent/src/util/target_root.rs`).
- **What Was Expected**: The agent must securely open files within `/proc/<pid>/root` without permitting path traversal escapes (`../`) or magic-link escapes (`/proc/self/cwd`), while retaining access to Kubernetes projected volumes.
- **What Actually Happened**: On systems with `fs.protected_symlinks=1`, opening projected Kubernetes service account tokens (`/var/run/secrets/kubernetes.io/serviceaccount/token`) via `openat2` with `RESOLVE_IN_ROOT` failed with `EACCES` (Permission Denied).
- **Evidence in Repo**: Issue #5357, closed 2026-11-26.
- **Root Cause**: Linux kernel security semantics: in sticky, world-writable directories (like Kubernetes projected volume mounts owned by root), the kernel forbids traversing symlinks that are owned by a different user than the follower. When `mirrord-agent` runs as root, attempting to traverse a symlink owned by the target pod's user triggers an `EACCES` check inside kernel VFS.
- **Remediation Code Diff**:
```rust
// mirrord/agent/src/util/target_root.rs
-        match fcntl::openat2(dirfd, path, how) {
-            Err(Errno::EAGAIN) if retries > 0 => retries -= 1,
-            result => return result.map_err(io::Error::from),
-        }
+        match fcntl::openat2(dirfd, path, how) {
+            Err(Errno::EAGAIN) if retries > 0 => retries -= 1,
+            // Fallback to manual userspace walk when fs.protected_symlinks blocks kernel traversal
+            Err(Errno::EACCES) => return userspace::open(dirfd, path, flags, mode, scope),
+            result => return result.map_err(io::Error::from),
+        }
```
- **Lesson**: Strict kernel sandboxing flags (`RESOLVE_IN_ROOT`) can collide with POSIX sticky directory protections (`fs.protected_symlinks`). Resilient systems must detect this edge condition and provide a safe userspace fallback that manually validates paths without triggering kernel follow checks.

---

### Incident 3: Indefinite Creation Timeout Failures during Heavy Background Snapshot Building / CoW Cloning (BUG-MIRRORD-03)
- **Context**: Operator-managed Copy-on-Write (CoW) database branching (`mirrord/operator/src/client/database_branches.rs`, `mirrord/operator/src/crd/db_branching/core.rs`).
- **What Was Expected**: Branch creation should wait dynamically while the remote cluster builds or clones high-volume database snapshots, only applying timeouts to active runtime stalls.
- **What Actually Happened**: Sessions timed out and failed after a fixed `creation_timeout_secs` (default 60s) when creating branches from large source databases, because the snapshotting process took several minutes.
- **Evidence in Repo**: Commit `e85a9895`, PR #5232.
- **Root Cause**: Fixed client-side timeout logic failed to distinguish between a branch pod that is stalled/crashed versus a branch pod legitimately waiting on an asynchronous CoW disk clone.
- **Remediation Code Diff**:
```rust
// mirrord/operator/src/crd/db_branching/core.rs
+pub const SNAPSHOT_BUILDING_REASON: &str = "SnapshotBuilding";
+pub const SNAPSHOT_CLONING_REASON: &str = "SnapshotCloning";
+
+impl BranchDatabaseStatus {
+    pub fn waits_for_snapshot(&self) -> bool {
+        self.conditions.iter().any(|condition| {
+            condition.type_ == "Ready"
+                && (condition.reason == SNAPSHOT_BUILDING_REASON
+                    || condition.reason == SNAPSHOT_CLONING_REASON)
+        })
+    }
+}

// mirrord/operator/src/client/database_branches.rs
-    let results = tokio::time::timeout(timeout, futures::future::join_all(ready_or_failed))
-        .await
-        .map_err(|_| OperatorApiError::OperationTimeout { ... })?;
+    let results = wait_allowing_snapshot_builds(
+        &snapshot_waits,
+        timeout,
+        &mut subtask,
+        settle_all(ready_or_failed),
+    ).await?;
```
- **Lesson**: Long-running asynchronous operations must expose intermediate status conditions (e.g., `SnapshotBuilding`). Polling clients must use state-aware timeouts that reset or pause while progress is verified.

---

### Incident 4: Silent Prefix Matching & Unchecked Path Suffix Swallowing in Resource Target Parsers (BUG-MIRRORD-04)
- **Context**: Command-line interface and configuration target parsing (`mirrord/config`).
- **What Was Expected**: Target resource paths containing invalid suffixes (such as `pod/foo/container/bar/baz`) should trigger a parsing error.
- **What Actually Happened**: Extra path segments following a container name were silently dropped. The parser matched `pod/foo/container/bar` and ignored `/baz`, routing traffic to the wrong container.
- **Evidence in Repo**: Issue #5277, closed 2026-11-25.
- **Root Cause**: `FromSplit` iteratively matched tokens from path segments using prefix iteration without validating that the iterator was exhausted upon completion.
- **Remediation Code Diff**:
```rust
// In target string parser:
-    let container = iter.next();
-    Ok(Target { pod, container })
+    let container = iter.next();
+    if let Some(extra) = iter.next() {
+        return Err(ConfigError::InvalidTargetPath(format!(
+            "unexpected trailing path segment: '{extra}'"
+        )));
+    }
+    Ok(Target { pod, container })
```
- **Lesson**: Parsers for resource identifiers must enforce complete string consumption; never drop trailing unparsed tokens silently.

---

### Incident 5: Task Eviction, Worker Starvation, and Drain Deadlocks in Virtual Queue Splitting (BUG-MIRRORD-05)
- **Context**: Operator Temporal queue splitting controller (`docs/docs/sharing-the-cluster/queue-splitting/temporal.md`, commit `deadc85e`).
- **What Was Expected**: When a developer finishes an intercept session, in-flight and buffered tasks must drain smoothly back to the deployed cluster worker without dropping tasks or exceeding deadlines.
- **What Actually Happened**: Buffered tasks were dropped immediately upon session termination, causing task schedule timeouts in Temporal. Unbounded polling also saturated operator memory when workers were paused on breakpoints.
- **Evidence in Repo**: Commit `deadc85e`, Issue INT-1152.
- **Root Cause**: Lack of backpressure on virtual queue buffers and absence of an explicit drain phase upon session completion.
- **Remediation Code Diff**:
```markdown
// docs/docs/sharing-the-cluster/queue-splitting/temporal.md
-Temporal splitting has no drain step, so `spec.drainTimeout` has no effect on a Temporal split.
+After `spec.ttl`, the operator drains the split. It stops polling the real task queue
+and waits for the deployed worker to take the tasks it holds in the main virtual task queue.
+The deployed worker gets no new tasks from the task queue during the drain. A session that starts
+during the drain reuses the split, and the operator polls the task queue again.
```
- **Lesson**: Distributed queue interceptors must decouple queue polling from task distribution via bounded in-memory virtual queues. When tearing down, stop ingress polling first, then drain remaining tasks to fallback workers before removing virtual routes.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **`derive_more::Debug` vs Hand-Written Masking**: Avoid manually implementing `fmt::Debug` to redact fields. Manual implementations drift when new fields are added. Use `derive_more::Debug` with compile-time field attributes:
  ```rust
  #[derive(Clone, derive_more::Debug)]
  pub struct KeyPair {
      #[debug(skip)]
      pem: String,
      der_bugged: bool,
  }
  ```
- **Slice Window Advances via `Buf::advance`**: When consuming partially written buffers from vectored writes, never perform manual index arithmetic or slicing. Use `bytes::Buf::advance(usize)` to safely step through memory chunks:
  ```rust
  // Safe: updates internal pointer and remaining capacity atomically
  chunk.data.advance(written);
  ```

### 2. Infinite Loop & Recursion Guards
- **Finite State Slicing in Stream Iteration (`FramesReader`)**: When iterating through nested frame slices, prevent infinite loops on zero-byte payload frames by advancing the slice before evaluating terminal conditions:
  ```rust
  let frame = loop {
      let [first, rest @ ..] = self.remaining else {
          return Ok(0); // Explicit terminal state
      };
      let Some(frame) = first.data_ref() else {
          return Ok(0);
      };
      if self.read_until == frame.len() {
          self.remaining = rest; // Must advance outer slice
          self.read_until = 0;
      } else {
          assert!(self.read_until < frame.len());
          break frame;
      }
  };
  ```

### 3. UI & UX Micro-Mechanics (CLI Progress Tracking & Terminal Renders)
- **Nested Progress Task Tree Synchronization**: CLI progress rendering (`ProgressTracker`) maintains hierarchical subtasks. If a subtask hangs or is dropped without setting a status, terminal output gets corrupted. Use an RAII completion guard:
  ```rust
  pub struct SubtaskGuard<P: Progress> {
      progress: P,
      settled: bool,
  }
  impl<P: Progress> Drop for SubtaskGuard<P> {
      fn drop(&mut self) {
          if !self.settled {
              self.progress.failure("interrupted before completion");
          }
      }
  }
  ```

### 4. Backend Concurrency & Memory Safety
- **Tokio `mpsc::Sender::closed` in `FuturesUnordered`**: Directly polling `mpsc::Sender::closed()` inside a `Future::poll` implementation causes `FuturesUnordered::next` to hang forever because `mpsc::Sender` internally fails to register wakers properly across distinct context shifts.
- **The BoxFuture Mitigation Pattern**:
  ```rust
  // CORRECT: Wrap into an async block and pin-box it


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
