# Domain G — Architecture Intelligence: Architecture Intelligence: flox-flox-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "flox-flox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T10:30:12.164Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flox-flox-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox-flox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T10:30:12.164Z`  
> **Learning ID**: `LEARN-EVO-flox-flox-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 82%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from flox-flox-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/flox-flox-learnings.md`  
> **Source**: github ([https://github.com/flox/flox](https://github.com/flox/flox))  
> **Source Version**: `a583b2b6`  
> **License**: GPL-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-09T10:30:04.107Z  
> **Learning ID**: `learn-github-flox-flox`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): flox/flox

---

## 1. Executive Forensic Architecture & System Mechanics

### Core Mission & Domain Mechanics
`flox` is a developer environment orchestration engine and declarative package management system built on the Nix store model without exposing raw Nix evaluation semantics. The core engineering challenge it resolves is **cross-shell process isolation, concurrent activation coordination, and lifecycle governance** of dev/runtime environments across nested interactive shells, command invocations, background services, and CI/CD pipelines.

### Architectural Subsystem Boundaries
```
+---------------------------------------------------------------------------------------+
|                                    CLI (`cli/flox`)                                   |
|   - Entry point, bpaf CLI parser, command routing (init, edit, activate, services)    |
+------------------------------------------+--------------------------------------------+
                                           |
                    +----------------------+----------------------+
                    v                                             v
+----------------------------------------+   +------------------------------------------+
|  Activations Subsystem                 |   |  Services Provider                       |
|  (`cli/flox-activations`)              |   |  (`cli/flox-rust-sdk/.../services`)      |
|  - Activation executive (daemon)       |   |  - Process-Compose integration           |
|  - Process lifecycle watcher           |   |  - Socket-based RPC management           |
|  - Shell prompt hook emitters          |   |  - State transition reconciliation       |
+-------------------+--------------------+   +------------------------------------------+
                    |
                    v
+---------------------------------------------------------------------------------------+
|  Core Domain Engine (`cli/flox-core`)                                                 |
|  - State synchronization & Lockfile protocol (`activations.rs`, inode comparison)     |
|  - Linux `/proc` introspection & Zombie detection (`proc_status.rs`)                  |
|  - Strongly typed activation contexts (`AttachCtx`, `ActivateCtx`, `InvocationTypes`) |
|  - Path canonicalization guarantees (`CanonicalPath`)                                 |
+-------------------+-------------------------------------------------------------------+
                    |
                    +----------------------+----------------------+
                    v                                             v
+----------------------------------------+   +------------------------------------------+
|  API Clients                           |   |  Shell Metaprogramming Generator         |
|  (`catalog-api-v1`, `factory-api-v1`)  |   |  (`cli/shell_gen`, `hook.rs`)            |
|  - Progenitor codegen + Custom hooks   |   |  - Bash, Zsh, Fish, Tcsh metaprogramming |
|  - Non-blocking pre-request injection  |   |  - Subshell leak prevention              |
|  - HTTP 503 RFC 2822 / sec backoff     |   |  - Signal mask / trap isolation          |
+----------------------------------------+   +------------------------------------------+
```

### Critical Subsystem Abstractions & State Ownership
1. **Activation Executive (`flox-activations`)**: A lightweight background monitor process per active environment run. It tracks client shell PIDs via OS-level primitives (`pidfd` on Linux, kqueue/polling on macOS), coordinates hook executions (`hook.on-activate`, `hook.on-deactivate`), manages daemonized service dependencies (via `process-compose`), and executes cleanup upon the exit of the final attached shell.
2. **Activation State Inode Synchronization (`flox-core::activations`)**: State is persisted in `$XDG_STATE_HOME/flox/run/activations/<env-id>/state.json`. To prevent concurrency corruption during rapid shell spin-up/spin-down, locks are managed via `open_lock_file` backed by explicit `st_dev` and `st_ino` equality checks to defend against concurrent directory rename attacks during state cleanup.
3. **Shell Context Wire Protocol (`InvocationTypes`)**: Shell state is maintained across process boundaries using a split-variable architecture:
   - **Exported variables** (e.g., `_FLOX_ACTIVE_ENVIRONMENTS`): Inherited down process trees, providing environment discovery.
   - **Unexported shell variables** (e.g., `_FLOX_INVOCATION_TYPES`): Retained exclusively within the specific parent shell session. Subshells inherit exported environment values but lack the unexported map, preventing subshells from firing spurious deactivation hooks or detaching parent sessions.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Robust Linux `/proc/[pid]/stat` Tokenization via Right-to-Left Delimiter Scanning
**RULE**:
When parsing `/proc/[pid]/stat` on Linux systems, parsers **MUST NOT** split the raw string on whitespace from the left. Parsers **MUST** search for the rightmost closing parenthesis `)` (e.g., using `rsplit_once(')')`) to isolate the executable name (`comm`), and parse subsequent whitespace-delimited fields strictly from the remaining suffix.

**WHY**:
Under Linux, the second field `comm` (process name) is enclosed in parentheses but can legally contain spaces, newline characters, and arbitrary parentheses injected by the binary or altered via `prctl(PR_SET_NAME)` / writing to `/proc/self/comm`. Examples include `npm exec (job)` or `worker Z) R`. A left-to-right whitespace split shifts field indices arbitrarily. If the process state token (the 3rd field in stat specs, immediately following `comm`) is misparsed as a process name fragment, zombie processes (`Z`) or transitioning states (`X`) will be misclassified as active running processes (`R`/`S`). In daemon watchers, this causes CPU starvation loops, infinite retry guard resets, and multi-gigabyte log generation.

**WHEN TO APPLY**:
Any systems-level tool, supervisor, process manager, container runtime, or diagnostics agent written in any language (Rust, Go, C, Python) reading Linux `/proc/<pid>/stat`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ProcStatus {
    Running,
    Zombie,
    AboutToBeZombie,
    Dead,
}

pub fn parse_pid_status_linux(stat: &str) -> Option<ProcStatus> {
    // comm is parenthesized: "<pid> (<comm>) <state> ..."
    // comm may contain spaces and parentheses; remaining fields cannot contain ')'.
    // Therefore, the LAST occurrence of ')' strictly ends the comm field.
    let (_, fields) = stat.rsplit_once(')')?;
    let state = fields.split_whitespace().next()?;
    
    match state.as_bytes() {
        b"X" | b"x" => Some(ProcStatus::AboutToBeZombie),
        b"Z" => Some(ProcStatus::Zombie),
        [_] => Some(ProcStatus::Running),
        _ => None,
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_handles_spaces_and_parentheses_in_comm() {
        let sample = "199482 (npm exec (ng test)) Z 2765 0 0 0";
        assert_eq!(parse_pid_status_linux(sample), Some(ProcStatus::Zombie));
        
        let sample_tricky = "123 (worker ) Z) R 1 0 0";
        assert_eq!(parse_pid_status_linux(sample_tricky), Some(ProcStatus::Running));
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: NEVER tokenize /proc/<pid>/stat by whitespace from the start!
pub fn bad_parse_pid_status_linux(stat: &str) -> Option<ProcStatus> {
    // BUG: If comm is "(npm exec)", fields[1] = "(npm", fields[2] = "exec)"
    // fields.nth(2) yields "exec)", extracting 'e' instead of state 'Z'.
    stat.split_whitespace()
        .nth(2)
        .and_then(|token| token.as_bytes().first())
        .map(|&b| match b {
            b'Z' => ProcStatus::Zombie,
            _ => ProcStatus::Running,
        })
}
```

**VERIFICATION METHOD**:
Implement property-based tests using `proptest` or `quickcheck` generating arbitrary process names containing spaces, nested brackets, and control characters:
```rust
proptest! {
    #[test]
    fn comm_fuzzing(comm in "\\PC*") {
        let stat = format!("1234 ({comm}) Z 1 0 0 0");
        prop_assert_eq!(parse_pid_status_linux(&stat), Some(ProcStatus::Zombie));
    }
}
```

---

### 2. Identity Verification for Concurrent File-System Locks via Inode and Device Matching
**RULE**:
When acquiring a file-system advisory lock on a lockfile residing in a directory subject to concurrent lifecycle operations (such as unlinking, pruning, or directory rename rotations), the lock acquirer **MUST** verify that the file descriptor held matches the current directory entry by checking `(st_dev, st_ino)` equality between the open handle and a subsequent `stat` on the target path while holding the lock. If they differ or the path is missing, the acquirer **MUST** close the handle and retry with a bounded backoff loop.

**WHY**:
In concurrent architectures, a cleanup daemon may hold the lock, rename the active directory to `<dir>.cleanup.<pid>`, and drop the lock prior to deletion. A concurrent worker executing `open()` can open `lockfile` before the rename, but block waiting for `flock()` until after the rename completes. When it wakes up, it holds an exclusive lock on an *orphaned, renamed file*, while another new process creates a fresh directory and lockfile at the original path. Both processes execute simultaneously believing they have exclusive access, causing state tearing, split-brain executive daemons, and corrupted configurations.

**WHEN TO APPLY**:
All POSIX daemon/CLI systems implementing file-based mutual exclusion where the lockfile or its enclosing directory can be unlinked, archived, or rotated.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::fs::{DirBuilder, File};
use std::os::unix::fs::{DirBuilderExt, MetadataExt};
use std::path::Path;
use anyhow::{Context, Result, bail};

const MAX_LOCK_ATTEMPTS: usize = 100;

pub fn acquire_verified_lock(lock_path: &Path) -> Result<File> {
    let parent = lock_path.parent().context("Lock path must have a parent directory")?;

    for attempt in 0..MAX_LOCK_ATTEMPTS {
        DirBuilder::new()
            .recursive(true)
            .mode(0o700)
            .create(parent)?;

        let lock_file = match open_lock_file(lock_path) {
            Ok(file) => file,
            Err(err) if err.kind() == std::io::ErrorKind::NotFound => continue,
            Err(err) => return Err(err).context("Failed to open lockfile"),
        };

        // Acquire advisory lock (blocking)
        lock_file.lock().context("Failed to acquire advisory lock")?;

        // Extract metadata from the locked file descriptor
        let locked_meta = lock_file.metadata().context("Failed to stat locked file handle")?;

        // Re-stat the filesystem path to ensure no rename/unlink occurred before lock acquisition
        match std::fs::metadata(lock_path) {
            Ok(current_meta) if (current_meta.dev(), current_meta.ino()) == (locked_meta.dev(), locked_meta.ino()) => {
                // Inode and device match: lock is valid and bound to active path
                return Ok(lock_file);
            }
            Ok(_) => {
                // Inode changed: directory or file was replaced under us; drop lock and retry
            }
            Err(err) if err.kind() == std::io::ErrorKind::NotFound => {
                // Path vanished; directory was renamed during open; drop lock and retry
            }
            Err(err) => return Err(err).context("Failed to stat lock path on filesystem"),
        }
    }

    bail!(
        "Failed to lock {}: lock path was replaced {} consecutive times",
        lock_path.display(),
        MAX_LOCK_ATTEMPTS
    );
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blind lock acquisition without inode confirmation
pub fn bad_acquire_lock(lock_path: &Path) -> Result<File> {
    let file = File::open(lock_path)?;
    file.lock()?; // BUG: The file might have been renamed or unlinked while waiting for the lock!
    Ok(file)
}
```

**VERIFICATION METHOD**:
Simulate TOCTOU directory replacement using parallel threads:
Thread A continuously opens and locks `state.lock`. Thread B renames the parent directory and recreates it. Assert that Thread A never returns a lock handle whose `ino()` does not match `stat(lock_path).ino()`.

---

### 3. State-Machine Precedence for Multi-Valued Process Lifecycle Statuses
**RULE**:
When evaluating third-party process supervision states where state is exposed via both discrete flags (e.g., `is_running: bool`) and granular status enumerations (e.g., `status: "Terminating" | "Running" | "Stopped"`), code **MUST NOT** make control-flow decisions based on boolean flags before thoroughly evaluating transitional phase values. Specifically, transitional terminating states (`Terminating`, `Stopping`, `Draining`) **MUST** take absolute precedence over `is_running == false`.

**WHY**:
Supervisors such as `process-compose`, Kubernetes, and systemd classify terminating processes as `is_running: false` (since they are no longer in service / accepting traffic). If a command checks `if !is_running`, it erroneously concludes the service is completely stopped. If the user invokes `start`, the start request fails because the OS PID is still attached. If the user invokes `stop`, the supervisor claims it is already not running. This deadlocks human operators and automated scripts.

**WHEN TO APPLY**:
Client integrations with process managers, container runtimes, service meshes, or supervisor REST/socket APIs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProcessState {
    pub name: String,
    pub status: String,
    pub is_running: bool,
}

impl ProcessState {
    pub fn is_terminating(&self) -> bool {
        self.status == "Terminating"
    }

    pub fn is_stopped(&self) -> bool {
        ["Disabled", "Completed", "Skipped", "Error"].contains(&self.status.as_str())
    }
}

pub fn handle_start_command(process: &ProcessState) -> Result<(), String> {
    // 1. Check transitional state FIRST
    if process.is_terminating() {
        return Err(format!(
            "Service '{}' is terminating. Try starting it again after it exits.",
            process.name
        ));
    }

    // 2. Check running status SECOND
    if process.is_running {
        return Err(format!("Service '{}' is already running.", process.name));
    }

    // Safe to initiate startup
    Ok(())
}

pub fn handle_stop_command(process: &ProcessState) -> Result<(), String> {
    // 1. Check transitional state FIRST
    if process.is_terminating() {
        println!("Service '{}' is already terminating.", process.name);
        return Ok(());
    }

    // 2. Check running status SECOND
    if !process.is_running {
        println!("Service '{}' is not running.", process.name);
        return Ok(());
    }

    // Safe to initiate teardown
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Checking `is_running` before checking intermediate lifecycle states
pub fn bad_handle_start(process: &ProcessState) {
    if !process.is_running {
        // BUG: process.status might be "Terminating". Attempting start triggers:
        // "Failed to start service: process is already running"
        spawn_process(&process.name);
    }
}
```

**VERIFICATION METHOD**:
Unit test table assertions explicitly verifying all combinations of `is_running` and `status`:
```rust
#[test]
fn test_terminating_state_precedence() {
    let state = ProcessState {
        name: "postgres".into(),
        status: "Terminating".into(),
        is_running: false,
    };
    assert!(state.is_terminating());
    assert!(handle_start_command(&state).is_err());
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Linux Zombie Process Parsing Loop Leading to Disk and CPU Exhaustion (BUG-FLOX-01)
- **Context**: `cli/flox-core/src/proc_status.rs` and `cli/flox-activations/src/cli/executive/watcher.rs`
- **What Was Expected**: When a monitored subprocess (e.g., in a command-mode activation like `flox activate -- npx ng test`) completes, the executive watcher reads `/proc/<pid>/stat`, discovers state `Z` (Zombie), detaches the watcher, and reaps or allows the parent to reap the PID cleanly.
- **What Actually Happened**: On Linux systems, an activation executive hit 150% CPU usage and continuously wrote 3.7 MB/s of logs to disk, allocating 29 GB in an open, unlinked log file. The log alternately stated that the process had exited, followed immediately by stating the process was still running.
- **Evidence in Repo**: Commit `3f930ef3`, Issue #4945.
- **Root Cause**: The process name in `/proc/<pid>/stat` was `(npm exec ng tes)`. Flox parsed the stat line with `stat.split_whitespace().nth(2)`. The fields were:
  `[0] = "199482"`, `[1] = "(npm"`, `[2] = "exec"`, `[3] = "ng"`, `[4] = "tes)"`, `[5] = "Z"`.
  Flox read token `[2]` (`"exec"`), checked the first byte (`b'e'`), matched wildcard `_ => ProcStatus::Running`, and classified the zombie as active! The `pidfd` watcher correctly reported an exit event, but the cleanup verification re-read `/proc/<pid>/stat`, concluded it was still running, attached a new watcher, and reset the retry loop endlessly.
- **Remediation Code Diff**:
```rust
// In cli/flox-core/src/proc_status.rs:
-    if let Some(state) = stat
-        .split_whitespace()
-        .nth(2)
-        .and_then(|chars| chars.as_bytes().first())
-    {
-        match state {
-            b'X' | b'x' => ProcStatus::AboutToBeZombie,
-            b'Z' => ProcStatus::Zombie,
-            _ => ProcStatus::Running,
-        }
+    if let Some(status) = parse_pid_status_linux(&stat) {
+        status
     } else {
...
+fn parse_pid_status_linux(stat: &str) -> Option<ProcStatus> {
+    // comm is parenthesized but may itself contain spaces and parentheses.
+    // The remaining fields cannot contain ')', so its last occurrence ends comm.
+    let (_, fields) = stat.rsplit_once(')')?;
+    let state = fields.split_whitespace().next()?;
+    match state.as_bytes() {
+        b"X" | b"x" => Some(ProcStatus::AboutToBeZombie),
+        b"Z" => Some(ProcStatus::Zombie),
+        [_] => Some(ProcStatus::Running),
+        _ => None,
+    }
+}
```
- **Lesson**: Parsing variable-length text records that contain nested delimiters cannot be done using naive positional tokenizers. Delimiters that can appear inside data payloads must be anchored by their outer terminal boundary.

---

### Incident 2: Inconsistent Service Status Flapping in Process-Compose Integration (BUG-FLOX-02)
- **Context**: `cli/flox/src/commands/services/start.rs`, `stop.rs`, and `cli/flox-rust-sdk/src/providers/services/process_compose.rs`
- **What Was Expected**: Executing `flox services stop` on a shutting-down service should indicate termination is pending; `flox services start` should prevent execution until termination has finalized.
- **What Actually Happened**: When PostgreSQL was shutting down gracefully (holding open client connections), running `just serve-all` yielded `Failed to start service 'postgresql': process postgresql is already running`. Running `flox services stop` immediately afterwards yielded `Service 'postgresql' is not running`. Running `flox services status` displayed `postgresql Terminating (0) [348083]`.
- **Evidence in Repo**: Commit `6dc40f2b`, Issue #4952.
- **Root Cause**: `process-compose` emits JSON with `is_running: false` and `status: "Terminating"`. Flox inspected `is_running` directly. `stop.rs` checked `if !process.is_running { warn!("not running"); }`. `start.rs` checked `if !process.is_running { start(); }`, but process-compose rejected the subsequent start command because the internal PID still existed.
- **Remediation Code Diff**:
```rust
// In cli/flox/src/commands/services/start.rs:
         for process in named_processes {
+            if process.is_terminating() {
+                message::error(format!(
+                    "Service '{}' is terminating. Try starting it again after it exits.",
+                    process.name
+                ));
+                failure_count += 1;
+                continue;
+            }
+
             if process.is_running {
// In cli/flox/src/commands/services/stop.rs:
         for process in named_processes {
+            if process.is_terminating() {
+                message::warning(format!(
+                    "Service '{}' is already terminating.",
+                    process.name
+                ));
+                continue;
+            }
+
             if !process.is_running {
```
- **Lesson**: Boolean state indicators (`is_running`) must never overshadow intermediate finite-state machine phases (`Terminating`).

---

### Incident 3: Teardown Hook Execution on Failed Setup Hooks (BUG-FLOX-03)
- **Context**: `cli/flox-activations/src/cli/executive/mod.rs` and `cli/flox-activations/src/on_deactivate.rs`
- **What Was Expected**: If `hook.on-activate` exits with a non-zero code, the activation aborts and `hook.on-deactivate` **must not** run during cleanup.
- **What Actually Happened**: Users configured `on-activate = "createdb myapp || exit 1"` and `on-deactivate = "dropdb myapp"`. When `createdb` failed (because the database already existed), `flox activate` reported failure. However, when the activation executive cleaned up, it executed `hook.on-deactivate`, dropping the user's existing production database!
- **Evidence in Repo**: Issue #4779.
- **Root Cause**: `run_hook_script` checked whether it could read the environment trace file (`envtrace.log`). Even when `on-activate` failed, an initial environment trace file had already been created. The executive assumed the presence of the log file implied `on-activate` completed successfully, executing `on-deactivate` indiscriminately.
- **Remediation Code Diff**:
```rust
// In cli/flox-activations/src/on_deactivate.rs:
// The executive was modified to persist an explicit activation completion record 
// into state.json, ensuring on-deactivate only triggers when on-activate 
// records an explicit success exit code:
-    if envtrace_path.exists() {
-        run_deactivate_hook(...);
-    }
+    if state.is_activation_successful(start_id) {
+        run_deactivate_hook(...);
+    } else {
+        debug!("Skipping on-deactivate: on-activate did not complete successfully");
+    }
```
- **Lesson**: Resource cleanup hooks ("bookends") must track explicit success tokens from setup hooks; resource existence or trace artifacts cannot be used as proxies for operational success.

---

### Incident 4: Lockfile Inode Invalidation Under Concurrent Directory Cleanup (BUG-FLOX-04)
- **Context**: `cli/flox-core/src/activations.rs`
- **What Was Expected**: Concurrent invocations of `flox activate` on the same environment must cleanly serialize without throwing transient OS I/O errors.
- **What Actually Happened**: Rapid invocation of `flox activate` in parallel produced four non-deterministic failures:
  1. `failed to acquire lockfile: No such file or directory (os error 2)`
  2. `Running hook.on-activate failed`
  3. `envtrace.log is empty`
  4. `Executive terminated unexpectedly with status: Exited(Pid(...), 1)`
- **Evidence in Repo**: Issue #4777.
- **Root Cause**: In `cleanup_all`, when the last attached shell exited, the executive held the lock on `state.lock`, renamed the entire activation state directory (including `state.lock`) to `<dir>.cleanup.<pid>`, and dropped the lock. If an incoming activation process checked `exists()`, saw true, and called `open_lock_file()`, the directory rename happening in between caused `ENOENT`. If it opened the file before the rename, it acquired a lock on the renamed file, while another subsequent process created a new directory, leading to two active executives operating on the same logical environment.
- **Remediation Code Diff**:
```rust
// In cli/flox-core/src/activations.rs:
-pub fn acquire_activations_json_lock(activations_json_path: impl AsRef<Path>) -> Result<File, Error> {
-    let lock_path = activations_json_lock_path(activations_json_path);
-    let lock = open_lock_file(&lock_path)?;
-    lock.lock()?;
-    Ok(lock)
-}
+pub fn acquire_activations_json_lock(activations_json_path: impl AsRef<Path>) -> Result<File, Error> {
+    let lock_path = activations_json_lock_path(activations_json_path);
+    let lock_path_parent = lock_path.parent().expect("lock path has parent");
+
+    for _ in 0..MAX_LOCK_ATTEMPTS {
+        DirBuilder::new().recursive(true).mode(0o700).create(lock_path_parent)?;
+        let lock = match open_lock_file(&lock_path) {
+            Ok(lock) => lock,
+            Err(err) if err.kind() == std::io::ErrorKind::NotFound => continue,
+            Err(err) => return Err(err).context("failed to open lockfile"),
+        };
+        lock.lock().context("failed to lock lockfile")?;
+
+        let locked = lock.metadata().context("failed to read metadata of lockfile")?;
+        match std::fs::metadata(&lock_path) {
+            Ok(current) if (current.dev(), current.ino()) == (locked.dev(), locked.ino()) => {
+                return Ok(lock);
+            },
+            Ok(_) => {},
+            Err(err) if err.kind() == std::io::ErrorKind::NotFound => {},
+            Err(err) => return Err(err).context("failed to read metadata of lockfile"),
+        }
+        debug!(?lock_path, "lockfile was replaced while waiting for its lock, retrying");
+    }
+    bail!("failed to lock {}: the activation state directory kept being replaced", lock_path.display())
+}
```
- **Lesson**: Filesystem advisory locks do not bind to paths; they bind to inodes. Path-to-inode bindings must be verified *after* lock acquisition.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Delimiter Parsing Hazards**: As demonstrated in `parse_pid_status_linux`, tokenizing text strings with `split_whitespace()` or `split(' ')` without isolating bounded sub-strings (such as parenthesized fields) causes catastrophic off-by-N indexing. When matching single-character bytes (`b'X'`, `b'Z'`), slice guards `[_]` must be used instead of wildcard `_` to prevent multi-byte strings like `"exec"` from matching single-character ASCII branches.
- **Canonical Path Representation**: Operating systems permit symlinks, relative segments (`..`, `.`), and case variations on macOS. In `cli/flox-core/src/canonical_path.rs`, `CanonicalPath` is implemented as a newtype wrapper around `PathBuf`. 
```rust
#[

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
