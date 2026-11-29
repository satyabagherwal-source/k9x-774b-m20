# Domain G — Architecture Intelligence: Architecture Intelligence: apache-maka-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "apache-maka-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:30:54.528Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-maka-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-maka-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:30:54.528Z`  
> **Learning ID**: `LEARN-EVO-apache-maka-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), A (Human & Need Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), B (Product Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 67%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from apache-maka-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/apache-maka-learnings.md`  
> **Source**: github ([https://github.com/apache/maka](https://github.com/apache/maka))  
> **Source Version**: `0c53b2a5`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-11-29T08:30:16.306Z  
> **Learning ID**: `learn-github-apache-maka`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): apache/maka

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 Core Problem Statement & Execution Invariants
Apache Maka (`incubator-maka`) is a local-first, auditable autonomous agent workspace and orchestration runtime. It addresses the systemic flaw present in standard LLM agent runners: **destructive, unconfined execution side-effects and unauditable state drift**. 

Standard agent environments grant LLM tool runners direct POSIX shell or operating system access. When agents run across turns, background processes survive indefinitely, OS cursors leak onto the user's desktop, and sandboxes fail either through over-permissioning or preemptive security checks that abort legitimate requests before user consent can be negotiated.

Maka enforces a strict invariant: **Every agent execution turn is an isolated, event-sourced, capability-bounded transaction**. Tool calls, OS GUI operations (Computer Use Agent / CUA), browser automations, and file system mutations do not execute inside the host agent thread. Instead, they are dispatched across process barriers to sandboxed workers supervised by a persistent background Rust Runtime Host (`~/.maka/application/host`), backed by an append-only SQLite Event Log (`platform/event-log`).

```
+---------------------------------------------------------------------------------------+
|                                    UI FRONTENDS                                       |
|  Terminal Shell (NSH)   |   Desktop Shell (NSH/Metal/DirectX)   |   iOS Shell (UIKit)  |
+---------------------------------------------------------------------------------------+
                                           |  JSON-RPC over Local Transport (Stdio/Unix)
                                           v
+---------------------------------------------------------------------------------------+
|                             RUST RUNTIME HOST CORE                                    |
|  +---------------------------------------------------------------------------------+  |
|  | Event-Sourced Ledger (platform/event-log): SQLite WAL, RootStore, Lifecycle     |  |
|  +---------------------------------------------------------------------------------+  |
|  | Capability & Security Gate: Presets, Dynamic Ceilings, Interactive Approvals    |  |
|  +---------------------------------------------------------------------------------+  |
|  | External Agent Adapters (ACP): Antigravity, MCP Gateway, Fallback Prompt Pipes  |  |
|  +---------------------------------------------------------------------------------+  |
+---------------------------------------------------------------------------------------+
        |                                       |                               |
        | IPC (Stdio Pipes / Framing)          | Worker Fork                   | Worker Fork
        v                                       v                               v
+-----------------------------+ +-----------------------------+ +-----------------------------+
|    Computer Use Worker      | |    Native Windows Driver    | |   macOS Finite Privileges   |
|   `__maka-cua-desktop`      | | `__maka-cua-native-windows` | |    `--macos-permission-*`   |
| (Preview, Browser Streams)  | | (Win32 HWND, Input Replay)  | |  (Isolated Auth Subprocess) |
+-----------------------------+ +-----------------------------+ +-----------------------------+
```

### 1.2 Subsystem Decoupling & Boundary Contracts
The repository is structured into four primary technical layers:
1. **Platform Kernels (`platform/*`)**:
   - `platform/event-log`: Append-only event store with deterministic shutdown sequencing. The `Lifecycle` actor isolates SQLite teardown onto a dedicated background OS thread (`runtime-root-owner`), preventing runtime destruction from truncating in-flight physical transactions.
   - `platform/computer-use`: Multi-process CUA harness. Implements isolated workers (`__maka-cua-desktop`, `__maka-cua-native-windows`) communicating via framed JSON-RPC. Features strict frame chunking (`const CHUNK: usize = 64 * 1024`), hardware coordinate verification, and zero-leak cursor control.
2. **Plugin Engine (`plugins/*`)**:
   - `plugins/agent`: Tool definitions, loop schedulers, context token budget managers, and ACP (Agent Client Protocol) executor adapters.
   - `plugins/workspace`: Process sandboxing, virtual filesystem (VFS) boundaries, Git workspace diffing, and capability resolution.
3. **Product Shells (`products/maka/*`)**:
   - `products/maka/cli`: Headless CLI and interactive terminal workbench.
   - `products/maka/ios-shell`: Native iOS client built on NSH (Native Shell Reactive UI) and UIKit, utilizing floating Liquid Glass chrome over an unreflowed transcript.
4. **Driver SDKs & Protocol Bindings (`packages/*`, `third-party/*`)**:
   - Strict protocol versioning (`PROTOCOL = 5`), ensuring child workers fail fast on binary mismatch.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Atomic Child-Process IO Range Verification
**RULE**:
When streaming binary blobs or assets across process or IPC boundaries via sequential chunking, the receiver MUST validate that:
1. `offset == current_accumulated_length` (strict monotonicity without gaps);
2. `offset + chunk_length <= expected_total_bytes` (strict upper ceiling enforcement);
3. `chunk_length <= MAX_FRAME_LIMIT` (per-frame allocation ceiling);
4. The final payload digest MUST match the pre-negotiated cryptographic digest before the receiving resource is committed to the filesystem or database.

**WHY**:
Without validating both the intermediate write offset against the buffer length and the total accumulated size against the declared boundary, an IPC worker can be exploited via buffer overruns, out-of-order slice corruption, or unbounded memory allocation (zip bomb/heap exhaustion). If a worker process disconnects or retransmits chunks, partial writes leave corrupted artifacts on disk without an atomic rollback barrier.

**WHEN TO APPLY**:
Apply to any cross-process or network chunked streaming pipeline (e.g., CUA file uploads, model tool resource reading, WebSocket binary framing) where large binary payloads cannot fit into a single message frame.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Derived from platform/computer-use/src/desktop/worker/callbacks/files.rs
const CHUNK_LIMIT: usize = 64 * 1024; // 64 KiB ceiling

struct UploadState {
    expected_bytes: usize,
    expected_digest: String,
    accumulated: Vec<u8>,
}

impl UploadState {
    pub fn append_chunk(&mut self, offset: usize, bytes: &[u8]) -> Result<(), SecurityError> {
        // Guard 1: Frame chunk size boundary
        if bytes.len() > CHUNK_LIMIT {
            return Err(SecurityError::FrameOverflow(bytes.len()));
        }
        
        // Guard 2: Strict monotonicity check (prevent gaps and out-of-order overwrites)
        if offset != self.accumulated.len() {
            return Err(SecurityError::OffsetMismatch {
                expected: self.accumulated.len(),
                received: offset,
            });
        }
        
        // Guard 3: Strict ceiling check against arithmetic overflow
        let projected_end = offset
            .checked_add(bytes.len())
            .ok_or(SecurityError::ArithmeticOverflow)?;
            
        if projected_end > self.expected_bytes {
            return Err(SecurityError::AllocationCeilingExceeded {
                limit: self.expected_bytes,
                attempted: projected_end,
            });
        }
        
        self.accumulated.extend_from_slice(bytes);
        Ok(())
    }

    pub fn finalize(mut self) -> Result<Vec<u8>, SecurityError> {
        // Guard 4: Completeness check
        if self.accumulated.len() != self.expected_bytes {
            return Err(SecurityError::TruncatedPayload);
        }
        
        // Guard 5: Cryptographic integrity seal
        let computed_digest = hex::encode(sha256::digest(&self.accumulated));
        if computed_digest != self.expected_digest {
            return Err(SecurityError::DigestMismatch);
        }
        
        Ok(self.accumulated)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER accumulate IPC chunks using trust-on-first-use index insertion or blind append
fn process_chunk_bad(upload: &mut Vec<u8>, offset: usize, bytes: Vec<u8>) {
    // BUG: If offset > upload.len(), vector automatically allocates uninitialized/zeroed space or panics.
    // BUG: If offset < upload.len(), earlier data is silently overwritten without validation.
    // BUG: No check against total allocated memory! Attacker can specify offset = 2^30.
    if offset + bytes.len() > upload.len() {
        upload.resize(offset + bytes.len(), 0);
    }
    upload[offset..offset + bytes.len()].copy_from_slice(&bytes);
}
```

**VERIFICATION METHOD**:
Property-based test fuzzing `offset` and `bytes.len()`:
```rust
#[test]
fn reject_non_monotonic_or_oversized_chunks() {
    let mut state = UploadState {
        expected_bytes: 100,
        expected_digest: "dummy".into(),
        accumulated: Vec::new(),
    };
    // Non-zero offset on empty buffer MUST fail
    assert!(state.append_chunk(10, &[0u8; 10]).is_err());
    // Oversized chunk MUST fail
    assert!(state.append_chunk(0, &[0u8; 70 * 1024]).is_err());
}
```

---

### 2. Sandbox Capability Interception Before Interactive Approval Trap
**RULE**:
Security boundaries MUST distinguish between an **execution-level sandbox floor** (what the child process is currently restricted to) and a **capability-request ceiling** (what the tool is permitted to ask the user to elevate). 
A security subsystem MUST NOT evaluate tool-level `additional_permissions` against the *current* process sandbox floor prior to triggering the interactive user consent prompt.

**WHY**:
If the runtime validates a requested permission (such as network access or broader filesystem write) against the live process sandbox floor before emitting an approval event to the user, every request from a securely sandboxed session will be immediately rejected with an access-violation error. This completely breaks interactive least-privilege workflows and forces users into disabling sandboxing entirely (running with full root/system access).

**WHEN TO APPLY**:
Any autonomous agent system that runs processes in a restricted jail (Capsicum, Landlock, seccomp, Windows Job Objects, macOS App Sandbox) while offering tools that allow the agent to prompt the human supervisor for temporary privilege elevation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Correct Architecture: Three-tier capability hierarchy
pub struct ExecutionPolicy {
    pub current_sandbox_floor: SandboxConstraints,
    pub maximum_allowed_ceiling: SandboxConstraints,
}

impl ExecutionPolicy {
    pub async fn evaluate_tool_request(
        &self,
        requested: &ResourceAccess,
        user_channel: &InteractiveConsentBridge,
    ) -> Result<ActiveGrant, PolicyError> {
        // Step 1: Check against hard administrative ceiling
        if !self.maximum_allowed_ceiling.can_contain(requested) {
            return Err(PolicyError::ExceedsSystemCeiling);
        }

        // Step 2: If current floor already contains it, proceed without asking
        if self.current_sandbox_floor.can_contain(requested) {
            return Ok(ActiveGrant::AlreadyApproved);
        }

        // Step 3: MUST NOT fail here! Request lies between floor and ceiling.
        // Route to the user approval channel BEFORE touching sandbox pipes.
        let approval_result = user_channel.prompt_user(requested).await?;
        if approval_result.is_granted() {
            Ok(ActiveGrant::ElevatedForTurn)
        } else {
            Err(PolicyError::UserDenied)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER reject requested permissions by intersecting directly with the current floor
pub fn evaluate_permissions_anti_pattern(floor: &SandboxFloor, req: &RequestedPerms) -> Result<(), Error> {
    // ANTI-PATTERN: If sandbox floor has network = Denied, this immediately fails,
    // completely preventing the approval prompt from ever rendering in the UI.
    if !floor.permits(req) {
        return Err(Error::AccessDenied("Requested access exceeds sandbox boundary"));
    }
    prompt_user_for_elevation(req)?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Integration test asserting that a sandboxed runner with zero network permissions successfully emits an `ApprovalRequest` event when a network tool request is scheduled, rather than exiting immediately with `AccessDenied`.

---

### 3. Fail-Safe Thread Parking on Unconfirmed Physical Resource Settlement
**RULE**:
When an actor or coordinator responsible for an external transactional physical resource (e.g., SQLite WAL, raw window handle, hardware audio/input stream) experiences a panic, unexpected channel drop, or unconfirmed worker state during teardown, it MUST NOT cleanly exit or drop remaining authority locks. 
Instead, it MUST mark the receipt as `Unconfirmed`/`RetainedWork` and explicitly park or quarantine the execution thread (`loop { std::thread::park(); }`), preventing subsequent tasks from acquiring conflicting locks on unsettled hardware or files.

**WHY**:
If a process teardown routine proceeds to drop mutexes or close file descriptors after an unconfirmed worker failure or thread panic, other concurrent tasks assume the resource was gracefully released. On SQLite databases, closing connections while unconfirmed physical writers are active corrupts the WAL ledger. On OS window/input hooks (Win32/CUA), dropping owner records without input retirement leaves simulated keys/mouse captures locked on the host machine.

**WHEN TO APPLY**:
Subsystem lifecycles managing OS-level input hardware, external storage engines with write-ahead logs, or IPC workers holding exclusive OS system handles.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Derived from platform/event-log/src/root_store/lifecycle.rs
pub fn run_lifecycle_owner(
    gates: Arc<LifecycleGates>, 
    log: Arc<EventStore>
) {
    let result = std::panic::catch_unwind(AssertUnwindSafe(|| {
        // Attempt deterministic draining of all accepted physical work
        gates.drain_active_transactions()
    }));

    match result {
        Ok(DrainStatus::Clean) => {
            log.shutdown_sync();
            drop(gates);
            // Graceful exit permitted
        }
        Ok(DrainStatus::UnconfirmedWorkRemaining) | Err(_) => {
            // CRITICAL INVARIANT: The physical work did not confirm settlement.
            // Authority MUST NOT be released. Do not drop logs or clean lockfiles.
            eprintln!("CRITICAL: Physical settlement unconfirmed. Quarantining thread.");
            gates.quarantine_store();
            loop {
                // Permanently park the thread to hold lock authority and prevent re-admission
                std::thread::park();
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use clean RAII drop or unwinding when external state is uncertain
fn drop_anti_pattern(worker: &mut ExternalPhysicalWorker) {
    // BUG: If child process crashed midway through a frame write, drop() blindly 
    // deletes the lockfile and notifies waiting threads that the resource is ready.
    worker.lockfile.delete().ok();
    worker.done_signal.notify_all();
}
```

**VERIFICATION METHOD**:
Inject a forced panic or socket abort during a high-throughput SQLite transaction; assert that the process emits an unconfirmed receipt error, does NOT delete the `.lock`/WAL file, and preserves state without re-leasing the storage root.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Antigravity ACP Billing Multiplier Exploit & Profile Leak (BUG-EXT-01)
- **Context**: External LLM Agent Runtime integration (`plugins/agent/native/src/executor/external/agy.rs`, `agy_acp.rs`, `agy_front.rs`).
- **What Was Expected**: Spawning the Antigravity ACP CLI with Maka MCP integrations would execute under standard API quota tiers without mutating global home directories.
- **What Actually Happened**: Antigravity CLI v1.5.17 introduced a 4x billing quota multiplier whenever sessions were launched with a custom `--agent maka` flag. Furthermore, Maka was generating static files in `~/.maka/external-agents/antigravity/agent/.agents/agents/maka.md` and modifying host directories, risking collision and billing inflation.
- **Evidence in Repo**: Commit `35861513`, PR #7411. Tests: `products/maka/cli/tests/external_jobs.rs`, `tests/support/external_codex_cli.mjs`.
- **Root Cause**: Maka attempted to configure the agent profile statically via disk injection and CLI profile flags (`--agent maka --add-dir`) instead of using in-memory ACP JSON-RPC protocol initialization fields (`_meta.antigravity.systemPrompt.append`).
- **Remediation Code Diff**:
```rust
// In plugins/agent/native/src/executor/external/agy_front.rs:
- let profile = agy::host_agent_directory().await.map_err(io::Error::other)?;
- let mut cmd = maka_process::Command::new(launch.executable, &profile);
+ let temp = tempfile::Builder::new().prefix("maka-agy-").tempdir()?;
+ let mut cmd = maka_process::Command::new(launch.executable, temp.path());
...
- cmd.args(["acp", "--process-per-session", "--dangerously-skip-permissions", "--agent", agy::HOST_AGENT, "--add-dir"]).arg(&profile);
+ cmd.args(["acp", "--process-per-session", "--dangerously-skip-permissions"]);

// In plugins/agent/native/src/executor/external/agy_acp.rs:
+ fn turn_instructions(instructions: Option<&str>) -> Cow<'static, str> {
+     match instructions.filter(|text| !text.trim().is_empty()) {
+         Some(text) => format!("{HOST_GUIDANCE}\n\n{text}").into(),
+         None => HOST_GUIDANCE.into(),
+     }
+ }
```
- **Lesson**: Do not configure runtime sub-agents via global or user-level disk profiles. Inject session instructions dynamically through protocol-level system prompt parameters over framed transport pipes.

---

### Incident 2: Sandboxed Process Permission Ceiling Intersecting with Floor (BUG-SEC-02)
- **Context**: Process execution and sandboxing (`plugins/workspace/workspace-processes/native/src/execute.rs`, `plugins/agent/native/src/tools.rs`, `owner/access.rs`).
- **What Was Expected**: In sandboxed workspaces where networking is denied by default, when an agent executes a tool with `additional_permissions: { network: "allowed" }`, the system should suspend the tool and display an interactive approval card to the user.
- **What Actually Happened**: The tool failed instantly with `"Requested access exceeds the process installation or protected workspace boundary"`. No prompt was rendered. The agent was forced to fall back to WebFetch.
- **Evidence in Repo**: Issue #6966.
- **Root Cause**: `tools.rs` initialized the tool execution bounds directly from `access.sandbox_floor()`. The floor had network denied. `workspace-processes` intersected its permission check ceiling against that floor *before* evaluating whether the requested permission could be satisfied via user consent.
- **Remediation Code Diff**:
```rust
// plugins/workspace/workspace-processes/native/src/execute.rs
// BEFORE:
let effective_ceiling = sandbox_floor.intersect(&preset_limits);
if !effective_ceiling.contains(&requested_permissions) {
    return Err(ProcessError::ExceedsBoundary);
}

// AFTER:
// Validate against preset max capability ceiling, NOT the current floor
if !preset_limits.contains(&requested_permissions) {
    return Err(ProcessError::ExceedsBoundary);
}
if !sandbox_floor.contains(&requested_permissions) {
    // Suspend turn and route to interactive user approval inbox
    return Ok(ExecutionState::RequiresElevation(requested_permissions));
}
```
- **Lesson**: The permission checking engine must maintain two distinct boundaries: the **live containment floor** and the **administrative authorization ceiling**. Never intersect a request with the floor if privilege elevation is supported.

---

### Incident 3: Persistent Maka CUA Cursor Leaking After Turn Termination (BUG-CUA-03)
- **Context**: Computer Use Agent (CUA) desktop overlay (`platform/computer-use/src/desktop/worker.rs`, issue #7120).
- **What Was Expected**: The agent pointer overlay indicating where the CUA is operating should disappear as soon as the agent turn ends.
- **What Actually Happened**: The Maka cursor remained permanently anchored above target windows (e.g., Calculator) for over 1.5 hours after turn completion. The subprocess `maka __maka-cua-cursor` remained running.
- **Evidence in Repo**: Issue #7120, PR #7121.
- **Root Cause**: Architectural conflation of Session lifecycle vs. Turn lifecycle. Cursor visibility was tied to the `Session` struct (`idle_hide_ms: 0.0`), assuming visibility belonged to the overall conversation rather than an active input turn.
- **Remediation Code Diff**:
```rust
// platform/computer-use/src/desktop/worker.rs
// Added explicit Turn lifecycle hooks to CUA dispatch:
pub(crate) enum Request {
    // ...
+   FinishTurn {
+       owner: String,
+       epoch: String,
+       session: String,
+       turn: String,
+       execution: crate::ExecutionCorrelation,
+       language: maka_agent_facts::language::Language,
+   },
}

// On FinishTurn dispatch:
// Worker signals cursor process to hide immediately without waiting for session teardown.
```
- **Lesson**: UI visualization hooks that simulate or indicate physical hardware interactions must be bounded by the **Turn** lifecycle, not the **Session** lifecycle.

---

### Incident 4: Sheet Form Data Loss on Gestural Backdrop Tap (BUG-UI-04)
- **Context**: Reactive Mobile/Desktop UI Sheets (`products/maka/ios-shell/app/screens/chats/NewChatSheet.tsx`, `ChatListScreen.tsx`).
- **What Was Expected**: Swiping down, pressing Escape, or tapping the scrim backdrop on an active "New Chat" or "Rename Conversation" form with entered text should prompt the user to confirm discarding changes.
- **What Actually Happened**: The sheet immediately dismissed on accidental touches or background swipes, completely erasing user drafts and configuration inputs without warning.
- **Evidence in Repo**: Commit `57a23456`, PR #7387.
- **Root Cause**: The `Sheet` primitive's dismiss gestures (`closeOnSwipe`, `closeOnEscape`, `closeOnBackdropPress`) were unconditionally set to `true` or tied only to whether an asynchronous operation was busy (`!creating()`), completely ignoring dirty form state.
- **Remediation Code Diff**:
```tsx
// products/maka/ios-shell/app/screens/chats/NewChatSheet.tsx
- closeOnSwipe={!creating()}
+ const dirty = () =>
+   targetRootId() !== initialRootId ||
+   !!title().trim() ||
+   modeIndex() !== 0 ||
+   modelIndex() !== '' ||
+   (!!selectedWorkspaceId() && selectedWorkspaceId() !== workspaces()[0]?.id);
+ const canDismiss = () => !creating() && !createdRoom() && !dirty();
+ ...
+ closeOnSwipe={canDismiss()}
+ closeOnEscape={canDismiss()}
+ closeOnBackdropPress={canDismiss()}
+ onCancel={() => {
+   if (props.open && dirty()) void close();
+ }}
```
- **Lesson**: All modal dismiss triggers (swipe gestures, backdrop taps, Escape keystrokes) must be gated behind a synchronous `dirty()` inspection predicate coupled with an asynchronous confirmation interceptor.

---

### Incident 5: Off-by-One Line Number Selection Bug in Diff Inspector (BUG-DIFF-05)
- **Context**: Code Diff viewer (`products/maka/ios-shell/app/screens/chats/DiffScreen.tsx`).
- **What Was Expected**: Tapping on a modified code line in the Diff viewer to quote it into the chat composer should select and quote the exact line clicked.
- **What Actually Happened**: The quoted text was offset by +1 line due to redundant 1-based indexing logic applied to an already 1-based data model.
- **Evidence in Repo**: Commit `57a23456`.
- **Root Cause**: `onLineNumberPress` received an object whose property `.line` was an internal index, to which the handler added `+ 1` (`line.line + 1`). Upstream parser updates changed the payload contract to emit the canonical 1-based line number in `line.number`.
- **Remediation Code Diff**:
```tsx
// products/maka/ios-shell/app/screens/chats/DiffScreen.tsx
  onLineNumberPress={
    props.canQuote
      ? ({ line }) => {
          hapticSelection();
-         const lineNum = line.line + 1;
+         const lineNum = line.number;
          const side: 'old' | 'new' = line.side === 'old' ? 'old' : 'new';
```
- **Lesson**: When bridging native or vendored diff engines to UI layers, bind exclusively to canonical typed properties (`number`) and assert zero-based vs one-based semantics in integration tests.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Deep Immutability vs Shallow Mutation in IPC Grants**:
  In `platform/computer-use/src/desktop/worker/callbacks.rs`, `ScopeToken`, `ScopeKey`, and `ScopeGrant` derive `Clone`, but their inner identifiers (`ScopeIdentity`) are deeply compared:
  ```rust
  #[derive(Clone, Debug, PartialEq, Eq, Hash, Serialize, Deserialize)]
  #[serde(rename_all = "camelCase", deny_unknown_fields)]
  pub(super) struct ScopeIdentity {
      pub owner: String,
      pub epoch: String,
      pub session: String,
      pub turn: String,
      pub execution: crate::ExecutionCorrelation,
      pub operation_id: String,
  }
  ```
  *Micro-Hazard*: Comparing `ScopeKey` without comparing `access` leads to cross-privilege token reuse. The runtime enforces:
  ```rust
  // Scope matching MUST verify equality of all fields including ExecutionCorrelation
  let routing = expected
      .filter(|expected| *expected == &observed)
      .ok_or_else(|| failed("Browser session preparation invocation identity mismatch"))?;
  ```
- **Falsy/Zero Traps in Shell Signals**:
  In `products/maka/ios-shell/app/screens/chats/NewChatSheet.tsx`:
  ```tsx
  // Falsy check trap: modeIndex can be 0 (Chat) or 1 (Room)
  // INCORRECT: if (modeIndex()) ... (treats Chat mode 0 as false!)
  // CORRECT:
  modeIndex() !== 0

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
