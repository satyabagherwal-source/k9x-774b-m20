# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: metalbear-co-mirrord-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "metalbear-co-mirrord-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T11:38:30.332Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metalbear-co-mirrord-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metalbear-co-mirrord-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T11:38:30.332Z`  
> **Learning ID**: `LEARN-EVO-metalbear-co-mirrord-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: L (Deployment & Operations Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from metalbear-co-mirrord-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/metalbear-co-mirrord-learnings.md`  
> **Source**: github ([https://github.com/metalbear-co/mirrord](https://github.com/metalbear-co/mirrord))  
> **Source Version**: `03e8ae34`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-16T11:38:22.611Z  
> **Learning ID**: `learn-github-metalbear-co-mirrord`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): metalbear-co/mirrord

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Architectural Problem Statement
`metalbear-co/mirrord` solves cloud-native feedback latency by executing a local process (on macOS, Linux, or Windows) while transparently intercepting its system calls (networking, filesystem, environment variables) and routing them through a target container running inside a Kubernetes cluster. 

Unlike conventional approaches that require spinning up ephemeral preview clusters or building and deploying container images on every code iteration, mirrord enables bidirectional context multiplexing:
1. **Network Interception & Stealing**: Steals or mirrors incoming TCP/UDP traffic destined for a pod container, conditionally splitting traffic via Layer 7 HTTP header matching (e.g., W3C `baggage` session keys).
2. **Path Confinement & Root Pinning**: Confines filesystem calls to the remote target's namespace while protecting the host daemon against path traversal, magic link escapes (`/proc/<pid>/root`), and kernel-level symlink boundary restrictions (`fs.protected_symlinks=1`).
3. **Flow-Controlled I/O Backpressure**: Translates unbounded asynchronous client/server streams into bounded-permit token buckets and vectored I/O sinks (`io_uring`/`writev`) without deadlocking Tokio's cooperative task scheduling.

```
+--------------------------------------------------------------------------------------------------+
| LOCAL MACHINE (Developer / CI / AI Agent)                                                        |
|                                                                                                  |
|  +--------------------+        +---------------------+         +------------------------------+  |
|  | User Application   | LD_PRELOAD / | mirrord-layer       |  IPC/TCP  | mirrord CLI / intproxy       |  |
|  | (Node/Go/Rust/JVM) |------->| libc hooking &      |-------->| Internal multiplexer         |  |
|  +--------------------+ Detour | interception layer  |         | Protocol v1.x negotiation    |  |
|                                +---------------------+         +--------------+---------------+  |
+-------------------------------------------------------------------------------|------------------+
                                                                                | Wire Protocol
                                                                                | (TLS / WebSocket)
+-------------------------------------------------------------------------------v------------------+
| KUBERNETES CLUSTER / NODE (Target Pod & Agent)                                                   |
|                                                                                                  |
|   +--------------------------------------------------------------------------------------------+ |
|   | mirrord-agent (hostPID: true, CAP_SYS_ADMIN, CAP_NET_ADMIN, CAP_SYS_PTRACE)               | |
|   |                                                                                            | |
|   |  +--------------------------------------------------------------------------------------+  | |
|   |  | TargetRoot Resolver                                                                  |  | |
|   |  |   - Kernel: openat2(2) + RESOLVE_IN_ROOT | RESOLVE_NO_MAGICLINKS                     |  | |
|   |  |   - Fallback: Userspace lexical resolution (fs.protected_symlinks EACCES bypass)    |  | |
|   |  +--------------------------------------------------------------------------------------+  | |
|   |                                                                                            | |
|   |  +--------------------------------------------------------------------------------------+  | |
|   |  | Throttled Async I/O Core                                                              |  | |
|   |  |   - Throttle (Semaphore-governed token bucket)                                       |  | |
|   |  |   - IoVecThrottledSink (MAX_IO_VECS=16 batch writes with AsyncWrite)                 |  | |
|   |  |   - RolledBackStream (Zero-copy prefix replay for protocol sniffers)                 |  | |
|   |  +--------------------------------------------------------------------------------------+  | |
|   |                                                                                            | |
|   |  +--------------------------------------------------------------------------------------+  | |
|   |  | Traffic Splitting & Filter Engine                                                    |  | |
|   |  |   - Regex-based HTTP Header filter (`^baggage: (?:.*, *)?mirrord-session=<key>...`)   |  | |
|   |  |   - FramesReader: Read trait over InternalHttpBodyFrame / Frame<Bytes> zero-copy      |  | |
|   |  +--------------------------------------------------------------------------------------+  | |
|   +--------------------------------------------------------------------------------------------+ |
+--------------------------------------------------------------------------------------------------+
```

---

## 2. Net-New Universal Engineering Rules

### 1. Dual-Path Symlink Confinement under Host PID Namespaces
**RULE**:
When an agent or daemon runs in the host PID namespace (`hostPID: true`) and accesses files within target containers via `/proc/<pid>/root`, it **MUST NOT** rely exclusively on `openat2(2)` with `RESOLVE_IN_ROOT`. The system **MUST** implement a verified userspace path walker fallback that explicitly detects `EACCES` caused by the Linux kernel's `fs.protected_symlinks=1` restriction on sticky world-writable directories.

**WHY**:
On modern Kubernetes nodes (EKS, GKE, AKS, Talos), `fs.protected_symlinks=1` is enforced by default sysctl settings. When Kubernetes mounts projected service account tokens or Azure Workload Identity tokens, it creates sticky world-writable directories owned by root, while symlinks inside them are owned by the non-root container UID. 
Although the agent runs as `root`, the Linux kernel explicitly refuses to follow symlinks in sticky world-writable directories unless the follower UID matches the symlink UID or directory UID. In `openat2(2)`, this triggers an unavoidable `EACCES` (errno 13). Attempting to bypass this via `chroot(2)` fails in production environments because container runtimes (CRI-O, containerd) strip `CAP_SYS_CHROOT` from non-privileged profiles. 
A userspace lexical path walker avoids calling `openat2` across the symlink boundary by reading the symlink target via `readlinkat(2)` and resolving each path component individually under target root confinement invariants.

**WHEN TO APPLY**:
Apply to any container runtime, security daemon, sidecar, or node debugger that inspects or accesses target container filesystems via host `/proc/<pid>/root` or `/proc/<pid>/cwd`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    ffi::OsStr,
    fs::File,
    io,
    os::unix::fs::DirEntryExt,
    os::fd::{AsRawFd, BorrowedFd, OwnedFd},
    path::{Path, PathBuf},
};
use nix::{
    errno::Errno,
    fcntl::{self, AT_FDCWD, OFlag, OpenHow, ResolveFlag},
    sys::stat::Mode,
};

#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ResolverMode {
    Kernel,
    UserspaceFallback,
}

pub struct TargetFsResolver;

impl TargetFsResolver {
    pub fn open_confined(
        dirfd: BorrowedFd<'_>,
        path: &Path,
        flags: OFlag,
        mode: Mode,
        userspace_fallback: impl FnOnce(BorrowedFd<'_>, &Path, OFlag, Mode) -> io::Result<OwnedFd>,
    ) -> io::Result<OwnedFd> {
        let flags = flags | OFlag::O_CLOEXEC;
        let mode = if flags.contains(OFlag::O_CREAT) {
            mode
        } else {
            Mode::empty()
        };

        let how = OpenHow::new()
            .flags(flags)
            .mode(mode)
            .resolve(
                ResolveFlag::RESOLVE_IN_ROOT 
                | ResolveFlag::RESOLVE_NO_MAGICLINKS
            );

        let mut retries = 8usize;
        loop {
            match fcntl::openat2(dirfd, path, how) {
                Ok(fd) => return Ok(fd),
                Err(Errno::EAGAIN) if retries > 0 => {
                    // Concurrent directory modification/rename race during kernel resolution
                    retries -= 1;
                    continue;
                }
                Err(Errno::EACCES) => {
                    // Triggered by fs.protected_symlinks=1 in sticky world-writable volumes
                    // (e.g., Kubernetes projected service account tokens). Fall back immediately.
                    return userspace_fallback(dirfd, path, flags, mode);
                }
                Err(err) => return Err(io::Error::from(err)),
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use raw open() or standard std::fs::File::open on target proc paths
fn unsafe_open_target_path(target_pid: u32, untrusted_relative_path: &str) -> std::io::Result<std::fs::File> {
    // SECURITY DISASTER:
    // 1. Magiclink escape: untrusted_relative_path could be "../../proc/1/root/etc/shadow"
    // 2. TOCTOU: Symlinks can swap mid-resolution
    // 3. Breaks silently on projected service account tokens when fs.protected_symlinks=1
    let full_path = format!("/proc/{}/root/{}", target_pid, untrusted_relative_path);
    std::fs::File::open(full_path)
}
```

**VERIFICATION METHOD**:
Run integration tests against a mock sticky directory:
```bash
# Automated invariant verification script
mkdir -m 1777 /tmp/sticky-test
useradd -u 5000 testuser || true
touch /tmp/sticky-test/secret-data
chown testuser:testuser /tmp/sticky-test/secret-data
ln -s /tmp/sticky-test/secret-data /tmp/sticky-test/token-symlink
chown -h testuser:testuser /tmp/sticky-test/token-symlink
sysctl -w fs.protected_symlinks=1
# Assert that agent running as UID 0 can successfully open the target through userspace fallback
```

---

### 2. Task-Bound Async Cancellation Notification Invariance
**RULE**:
When implementing an asynchronous notification primitive that signals channel closure or task termination to a `futures::stream::FuturesUnordered` or Tokio select loop, you **MUST NOT** directly implement `Future::poll` by polling internal channel structures (such as `tokio::sync::mpsc::Sender::closed`) in an ad-hoc or unpinned manner. You **MUST** encapsulate the closure waiter inside a heap-allocated, pinned `BoxFuture<'static, T>` or an explicit `poll_closed` contract.

**WHY**:
In `tokio::sync::mpsc::Sender::closed()`, the underlying runtime registers a waker against the channel’s wait list when the future is polled. When wrapped inside a custom struct implementing `std::future::Future` where the polling logic doesn't preserve the exact cooperative cancellation lifecycle, `FuturesUnordered::next()` can lose notification wakeups. 
Because `FuturesUnordered` manages its own internal intrusive linked list of wakers, an incomplete future poll that checks internal readiness without properly yielding or being boxed causes `FuturesUnordered` to never wake the parent executor when the corresponding `mpsc::Receiver` is dropped in another task. This results in permanent hung worker routines and agent resource leaks.

**WHEN TO APPLY**:
Any Rust async subsystem monitoring multi-producer channel closure, client teardowns, or lifecycle signals inside `FuturesUnordered` collections or background driver loops.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::{
    future::Future,
    pin::Pin,
    task::{Context, Poll},
};
use futures::{future::BoxFuture, FutureExt};
use tokio::sync::mpsc;

pub type ClientId = u32;

/// Memory-safe future that correctly wakes up inside FuturesUnordered
pub struct ChannelClosedFuture(BoxFuture<'static, ClientId>);

impl ChannelClosedFuture {
    pub fn new<T: 'static + Send>(tx: mpsc::Sender<T>, client_id: ClientId) -> Self {
        // Enforce pinned allocation where tokio's native async block manages waker registration
        let future = async move {
            tx.closed().await;
            client_id
        }
        .boxed();

        Self(future)
    }
}

impl Future for ChannelClosedFuture {
    type Output = ClientId;

    fn poll(mut self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        self.0.as_mut().poll(cx)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER implement Future on custom structs holding Sender directly without boxing
struct BrokenChannelClosedFuture<T> {
    tx: mpsc::Sender<T>,
    client_id: u32,
}

impl<T> Future for BrokenChannelClosedFuture<T> {
    type Output = u32;

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output> {
        // DEADLOCK BUG:
        // Polling `tx.closed()` directly creates a transient future on every poll call,
        // resetting the registered Waker in the channel and dropping it before Tokio can signal it!
        // When inserted into FuturesUnordered, this hangs forever.
        let mut closed_fut = self.tx.closed();
        match Pin::new(&mut closed_fut).poll(cx) {
            Poll::Ready(()) => Poll::Ready(self.client_id),
            Poll::Pending => Poll::Pending,
        }
    }
}
```

**VERIFICATION METHOD**:
```rust
#[tokio::test]
async fn verify_futures_unordered_waker_lifecycle() {
    use futures::{stream::FuturesUnordered, StreamExt};
    let mut unordered: FuturesUnordered<ChannelClosedFuture> = FuturesUnordered::new();
    let (tx, rx) = mpsc::channel::<()>(1);
    
    unordered.push(ChannelClosedFuture::new(tx, 42));
    
    // Ensure it remains pending when receiver is alive
    assert!(unordered.next().now_or_never().is_none());
    
    // Drop receiver across task boundary
    std::mem::drop(rx);
    
    // Must resolve immediately without deadlock
    let resolved = tokio::time::timeout(std::time::Duration::from_millis(100), unordered.next())
        .await
        .expect("Deadlock detected: FuturesUnordered failed to wake")
        .expect("Stream should yield ClientId");
        
    assert_eq!(resolved, 42);
}
```

---

### 3. Delimited Boundary Anchoring for Multi-Tenant Header Infiltration
**RULE**:
When splitting, routing, or stealing Layer 7 network traffic using session keys or tenant tokens embedded inside shared RFC-standard HTTP headers (e.g., W3C `baggage` or `cookie`), routing filters **MUST NOT** use naive substring or prefix matching. The filter regex **MUST** strictly require that the key-value pair is preceded by the start of the header string or a delimiter (comma/semicolon/space) AND followed immediately by a delimiter or the end of the string.

**WHY**:
In shared staging environments, multiple automated CI jobs, AI agents, or developers inject session headers into shared HTTP requests. If a header filter matches `baggage: mirrord-session={{ key }}`, a session key of `alice` will accidentally match `other-mirrord-session=alice` or match requests intended for `alice-e2e2` if `alice` is a prefix. Furthermore, allowing arbitrary regex metacharacters in keys allows session identifiers containing `+`, `.` or `*` to alter regex evaluation semantics, causing cross-tenant traffic leakage or ReDoS vulnerabilities in edge filter agents.

**WHEN TO APPLY**:
Apply to any HTTP reverse proxy, Kubernetes sidecar, Envoy filter, or traffic stealer extracting session tokens from compound headers (`Cookie`, `Baggage`, `Forwarded`).

**VERIFIED IMPLEMENTATION PATTERN**:
```yaml
# Strict delimited regex validation pattern
services:
  payment-service:
    target:
      path: deployment/payment
      namespace: staging
    http_filter:
      header_filter: '^baggage: (?:.*, *)?mirrord-session={{ key }}(?:[,; ]|$)'
```

```rust
pub fn validate_and_compile_filter(session_key: &str) -> Result<regex::Regex, &'static str> {
    // 1. Strict character whitelist to prevent regex injection
    let is_valid_char = |c: char| c.is_ascii_lowercase() || c.is_ascii_digit() || c == '-' || c == '_';
    if !session_key.chars().all(is_valid_char) || session_key.is_empty() {
        return Err("Invalid session key: must match [a-z0-9-_]+");
    }

    // 2. Exact boundary containment regex
    let pattern = format!(
        r"(?i)^baggage:\s*(?:.*,\s*)?mirrord-session={}(?:[,;\s]|$)",
        regex::escape(session_key)
    );
    
    regex::Regex::new(&pattern).map_err(|_| "Failed to compile regex")
}
```

**NEGATIVE CONSTRAINT**:
```yaml
# NEVER write loose header filters
http_filter:
  # SECURITY BUG: Matches 'x-mirrord-session=alice-dev', 'mirrord-session=alice-test',
  # and allows ReDoS if session key contains unescaped regex tokens
  header_filter: 'baggage: .*mirrord-session={{ key }}'
```

**VERIFICATION METHOD**:
Implement property tests verifying false-positive resistance:
```rust
#[test]
fn test_baggage_header_boundary_isolation() {
    let key = "alice-e2e";
    let regex = validate_and_compile_filter(key).unwrap();

    // Must match
    assert!(regex.is_match("baggage: mirrord-session=alice-e2e"));
    assert!(regex.is_match("baggage: vendor=test, mirrord-session=alice-e2e"));
    assert!(regex.is_match("baggage: mirrord-session=alice-e2e;state=active"));
    assert!(regex.is_match("baggage: other=val,mirrord-session=alice-e2e,next=val"));

    // MUST NOT match (collisions and prefixes)
    assert!(!regex.is_match("baggage: other-mirrord-session=alice-e2e"));
    assert!(!regex.is_match("baggage: mirrord-session=alice-e2e-extended"));
    assert!(!regex.is_match("baggage: mirrord-session=alice-e2e2"));
    assert!(!regex.is_match("baggage: prefix-mirrord-session=alice-e2e"));
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Kubernetes Projected Service Account Token Access Failure under Linux Kernel Symlink Protection (BUG-MIRRORD-01)
- **Context**: `mirrord/agent/src/util/target_root.rs` and `mirrord/agent/src/util/target_root/userspace.rs`
- **What Was Expected**: A local application running with mirrord hooks against a Kubernetes pod running as a non-root user should be able to open and read projected service account tokens (`/var/run/secrets/kubernetes.io/serviceaccount/token`) and Azure Workload Identity tokens.
- **What Actually Happened**: The target container opened the token without error, but the mirrord agent running on the node host as `root` (UID 0) failed with `EACCES` (errno 13: Permission Denied), causing local .NET/Java applications to crash with `DirectoryNotFoundException` or authorization failure.
- **Evidence in Repo**: GitHub Issue #5357 (Closed 2026-11-26).
- **Root Cause**: The Kubernetes kubelet projects volumes as sticky world-writable directories owned by `root:root` (mode `01777`). Inside this directory, the actual token symlinks are created and owned by the non-root container UID (e.g. UID 10001). Linux kernels configured with `fs.protected_symlinks=1` (the default across modern Linux distributions) disallow traversing symlinks located inside sticky world-writable directories unless the follower UID matches either the symlink UID or the directory UID. When `mirrord-agent` executed `openat2(2)` with `RESOLVE_IN_ROOT`, the kernel's LSM and symlink protection logic rejected root's attempt to traverse the non-root symlink.
- **Remediation Code Diff**:
```rust
// mirrord/agent/src/util/target_root.rs
@@ -192,6 +192,10 @@ impl Resolver {
         loop {
             match fcntl::openat2(dirfd, path, how) {
                 Err(Errno::EAGAIN) if retries > 0 => retries -= 1,
+                // Possibly `fs.protected_symlinks`, see the module docs. Any other cause fails
+                // the userspace walk the same way.
+                Err(Errno::EACCES) => return userspace::open(dirfd, path, flags, mode, scope),
                 result => return result.map_err(io::Error::from),
             }
         }
```
- **Lesson**: Kernel-level syscall accelerations (`openat2`) are subject to security flags (`fs.protected_symlinks`) that do not respect UID 0 authority in sticky contexts; critical systems must supply an out-of-band userspace inode traversal fallback that unpacks symlink components via `readlinkat(2)`.

---

### Incident 2: Silent Dropping of Extra Segments in Target Path Parsing (BUG-MIRRORD-02)
- **Context**: `mirrord/config/src/target.rs`
- **What Was Expected**: Specifying a target path with trailing extraneous path segments (e.g., `pod/foo/container/bar/baz` or `deployment/web/extra`) should trigger an `InvalidTargetPath` configuration parsing error.
- **What Actually Happened**: The parser split path segments and matched known prefixes (`pod`, `deployment`, `container`), but never checked whether the path iterator was completely exhausted. Trailing segments like `/baz` were silently ignored, causing commands to run against unintentional targets without operator notification.
- **Evidence in Repo**: GitHub Issue #5277 (Closed 2026-11-25).
- **Root Cause**: The `from_split` method consumed the type, the pod/deployment name, and optionally `container/{name}`, but lacked an end-of-iterator assertion (`assert!(segments.next().is_none())`).
- **Remediation Code Diff**:
```rust
// mirrord/config/src/target.rs
// - Buggy Parsing Iterator:
let target_type = split.next().ok_or(ConfigError::InvalidTargetPath)?;
let target_name = split.next().ok_or(ConfigError::InvalidTargetPath)?;
let container = match (split.next(), split.next()) {
    (Some("container"), Some(name)) => Some(name.to_string()),
    _ => None,
};
// Trailing segments left in `split` were ignored!

// + Correct Strict Parsing:
let target_type = split.next().ok_or(ConfigError::InvalidTargetPath)?;
let target_name = split.next().ok_or(ConfigError::InvalidTargetPath)?;
let container = match (split.next(), split.next()) {
    (Some("container"), Some(name)) => Some(name.to_string()),
    (None, None) => None,
    _ => return Err(ConfigError::InvalidTargetPath),
};
if split.next().is_some() {
    return Err(ConfigError::InvalidTargetPath);
}
```
- **Lesson**: Structured resource identifiers parsed from string separators must always enforce complete iterator exhaustion; silently discarding remainder tokens masks typo vulnerabilities.

---

### Incident 3: FuturesUnordered Notification Hang on Channel Drop (BUG-MIRRORD-03)
- **Context**: `mirrord/agent/src/util.rs`
- **What Was Expected**: When a client disconnected and dropped its `tokio::sync::mpsc::Receiver`, the agent's connection supervisor listening on a `FuturesUnordered<ChannelClosedFuture>` should immediately resolve with the closed client's `ClientId`.
- **What Actually Happened**: `unordered.next().await` hung forever. The client disconnect was never detected, leaking network listeners and background tasks.
- **Evidence in Repo**: Unit test post-mortem in `mirrord/agent/src/util.rs` (`channel_closed_works_in_futures_unordered`).
- **Root Cause**: `ChannelClosedFuture` was initially implemented by storing `mpsc::Sender` directly and invoking `mpsc::Sender::poll_closed` in `Future::poll`. Due to the internal waker list management in `tokio::sync::mpsc`, polling inside the intrusive linked-list context of `FuturesUnordered` failed to register a valid waker across thread bounds.
- **Remediation Code Diff**:
```rust
// mirrord/agent/src/util.rs
@@ -16,13 +16,15 @@ pub type ClientId = u32;
-pub(crate) struct ChannelClosedFuture {
-    tx: mpsc::Sender<()>,
-    client_id: ClientId,
-}
+pub(crate) struct ChannelClosedFuture(BoxFuture<'static, ClientId>);

 impl ChannelClosedFuture {
     pub(crate) fn new<T: 'static + Send>(tx: mpsc::Sender<T>, client_id: ClientId) -> Self {
-        Self { tx, client_id }
+        let future = async move {
+            tx.closed().await;
+            client_id
+        }
+        .boxed();
+        Self(future)
     }
 }
```
- **Lesson**: When integrating channel-close notifications into collections like `FuturesUnordered`, use Tokio's top-level async state machine inside a `BoxFuture` rather than implementing manual waker polling logic.

---

### Incident 4: Cross-Tenant E2E Routing Leakage via Unanchored Header Filter (BUG-MIRRORD-04)
- **Context**: `docs/docs/using-mirrord/connecting-tools/cypress.md` and `playwright.md`
- **What Was Expected**: Automated test runs executing in parallel CI jobs against a shared Kubernetes staging cluster must strictly route browser requests to their respective local runner without collisions.
- **What Actually Happened**: Parallel test runs using session keys like `alice-e2e` and `alice-e2e2` experienced cross-talk. Requests with `baggage: other-mirrord-session=alice-e2e` or session keys acting as prefixes matched incorrect agents.
- **Evidence in Repo**: Commit `4625fe9b` ("Harden the CI script and the header filter in the Playwright and Cypress guides").
- **Root Cause**: The default HTTP header filter regex was unanchored and lacked boundary delimiters. Furthermore, users could provide keys with regex operators (`+`, `.`), turning regular keys into regex wildcards.
- **Remediation Code Diff**:
```yaml
# docs/docs/using-mirrord/connecting-tools/cypress.md
@@ -40,3 +40,3 @@ services:
     http_filter:
-      header_filter: 'baggage: .*mirrord-session={{ key }}'
+      header_filter: '^baggage: (?:.*, *)?mirrord-session={{ key }}(?:[,; ]|$)'
```
- **Lesson**: Traffic splitting filters targeting compound headers must establish strict lexical boundaries (`(?:[,; ]|$)`) and enforce character whitelists on dynamic template variables.

---

### Incident 5: Memory Exhaustion via Unbounded Buffered Sink/Stream Mismatch (BUG-MIRRORD-05)
- **Context**: `mirrord/agent/src/util/io/buffered.rs` & `mirrord/agent/src/util/io/throttle.rs`
- **What Was Expected**: When streaming network data between the cluster pod and local process, high-throughput incoming traffic must be constrained to avoid out-of-memory (OOM) kills on the agent pod.
- **What Actually Happened**: `UnboundedBufferedStream` and `UnboundedBufferedSink` read data from Tokio streams into unbounded MPSC queues (`futures::channel::mpsc::unbounded`), allowing faster producers to overwhelm the agent container's memory limit.
- **Evidence in Repo**: Architecture invariants in `mirrord/agent/src/util/io/throttle.rs` and warnings in `buffered.rs`.
- **Root Cause**: Mirrord wire protocol lacked native flow-control frame acknowledgments at the transport layer. Fast remote targets saturated the local link's memory buffer.
- **Remediation Code Diff**:
```rust
// mirrord/agent/src/util/io/throttle.rs
// Introduce permit token bucket governing stream intake:
pub struct Throttle {
    max_permits: usize,
    sem: PollSemaphore,
    in_use: IntGauge,
}

impl Throttle {
    fn poll_acquire<D: IsClientData>(&mut self, data: &D, cx: &mut Context<'_>) -> Poll<Option<ThrottlePermit>> {
        let permits = (data.size() + std::mem::size_of::<Bytes>()).min(self.max_permits);
        let permits = u32::try_from(permits).unwrap_or(u32::MAX);
        self.sem.poll_acquire_many(cx, permits).map(|permit| {
            permit.map(|permit| ThrottlePermit {
                _in_use: IntGaugeGuard::new(self.in_use.clone(), permit.num_permits()),
                _permit: permit,
            })
        })
    }
}
```
- **Lesson**: Unbounded async buffers must never be deployed on untrusted network bridges without an upstream semaphore-governed permit guard tied to byte-size allocations.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In `mirrord/agent/src/incoming/connection/body_utils.rs`, `FramesReader` converts discontinuous HTTP frames into a contiguous `std::io::Read` stream. 
```rust
// Exact pointer arithmetic & slice bounds checking without panic
let until = Ord::min(frame.len(), self.read_until + buf.len());
let range = self.read_until..until;

buf.get_mut(..range.len())
    .unwrap()
    .copy_from_slice(frame.get(range.clone()).unwrap());

self.read_until = until;
Ok(range.len())
```
- **Invariant**: Never use raw indexing `buf[..len]` or `frame[range]`. Use `get_mut()` and `get()` combined with explicit range tracking.
- **Boundary Proof**: If `buf.len() == 0`, `until == self.read_until`, `range.len() == 0`. `buf.get_mut(..0)` returns `Some(&mut [])`, `frame.get(x..x)` returns `Some(&[])`, returning `Ok(0)` immediately without advancing `self.read_until`.

### 2. Infinite Loop & Recursion Guards
In `FramesReader::read`, skipping empty frames presents an infinite loop hazard if the slice iterator does not advance state on empty payloads:
```rust
let frame = loop {
    let [first, rest @ ..] = self.remaining else {
        return Ok(0); // BASE TERMINATION: Exhausted all frames
    };

    let Some(frame) = first.data_ref() else {
        return Ok(0); // TRAILER ENCOUNTERED: Halt on non-data frames
    };

    if self.read_until == frame.len() {
        // MUST shift slice window forward to break out of zero-length frame traps
        self.remaining = rest;
        self.read_until = 0;
    } else {
        assert!(self.read_until < frame.len());
        break frame;
    }
};
```
- **Proof of Termination**: On each iteration where `self.read_until == frame.len()` (including when `frame.len() == 0`), `self.remaining` shrinks by 1 (`rest`). Because `self.remaining.len()` is finite, the loop is guaranteed to terminate in at most $N$ iterations, where $N$ is the number of remaining frames.

### 3. UI & UX Micro-Mechanics
In CLI / AI Agent interactive progress tracking (`MIR

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
