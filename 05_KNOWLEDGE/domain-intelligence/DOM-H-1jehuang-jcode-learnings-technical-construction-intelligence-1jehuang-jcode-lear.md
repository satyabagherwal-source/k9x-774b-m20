# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: 1jehuang-jcode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T08:17:11.112Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T08:17:11.112Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), F (Design Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 62%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 1jehuang-jcode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source**: github ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Source Version**: `a3071040`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-23T08:16:31.925Z  
> **Learning ID**: `learn-github-1jehuang-jcode`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): 1jehuang/jcode

---

## 1. Executive Forensic Architecture & System Mechanics

`1jehuang/jcode` is a terminal-native, highly concurrent, multi-model AI coding agent and orchestration engine written in Rust. It delivers low-latency local terminal UI (TUI) execution, swarm multi-agent coordination, and sandboxed remote worker execution while maintaining strict local and remote resource boundaries.

```
                           +-------------------------------------------------------+
                           |                     User Terminal                     |
                           |     Crossterm / Ratatui TUI + Incremental Markdown    |
                           +---------------------------+---------------------------+
                                                       |
                                            Event Stream / Soft Interrupts
                                                       |
                                                       v
+------------------------------------------------------------------------------------------------------------------+
|                                              Agent Core Runtime Loop                                             |
|                                                                                                                  |
|  +--------------------+   +-----------------------+   +-----------------------+   +---------------------------+  |
|  |  Turn Ownership    |   |  Prompt KV Cache      |   |  Compaction Core      |   |  Tool Execution Manager   |  |
|  |  & State Leases    |   |  Deterministic Hasher |   |  (Sync Local & Relay) |   |  (Local & Remote Proxies) |  |
|  +---------+----------+   +-----------+-----------+   +-----------+-----------+   +-------------+-------------+  |
+------------|--------------------------|---------------------------|-------------------------|--------------------+
             |                          |                           |                         |
             | IPC / Sockets            | Wire Hash Invariants      | Context Window Caps     | Multiplexed Frames
             v                          v                           v                         v
+-------------------------+ +-----------------------+   +-----------------------+   +---------------------------+
| Swarm Coordinator /     | | Upstream LLM Provider |   | Stored Messages &     | | Remote Execution Worker   |
| Worker Process Pool     | | (Claude / OpenAI API  |   | Session Reducer       | | (Sandboxed Bash, Read,    |
| (RPC & Status Tracking) | |  OAuth & Direct)      |   | (Zero-Copy Projections| |  Write, Edit, Patch)      |
+-------------------------+ +-----------------------+   +-----------------------+   +---------------------------+
```

### Architectural Subsystems and Decoupling Invariants

1. **Agent Runtime Loop & Turn State Ownership (`crates/jcode-app-core/src/agent.rs`)**:
   The runtime treats a conversation turn as an explicit lease (`TurnLease`, `RuntimeMutationLease`). The orchestrator locks tool schemas upon dispatch. MCP (Model Context Protocol) servers connect asynchronously in the background; to prevent thrashing the upstream LLM prompt KV cache, the agent locks tool snapshots on turn 1 and allows exactly one controlled rebuild (`mcp_late_register_resolved`), avoiding cache misses caused by dynamic tool schema injection.

2. **KV Cache Determinism Engine (`agent/cache_request.rs`, `agent/cache_monitor.rs`)**:
   Upstream LLM inference costs and latency depend strictly on prefix prompt-cache hit rates. Jcode calculates cryptographic signatures across static system instructions, eager tool definitions, and message arrays without serializing raw runtime metadata. Internal telemetry (such as local duration, timestamps, and reasoning traces) is filtered out before computing hash projections to prevent false cache miss classifications (`harness:_prefix_changed`).

3. **Remote Worker Execution Protocol (`crates/jcode-app-core/src/tool/remote_exec.rs`)**:
   Workstation code mutation is decoupled from inference via an asynchronous frame protocol (`Frame::Call`, `Frame::Result`, `Frame::Cancel`). The gateway coordinates background task adoption, distinguishes between local worker timeouts and background process promotions, and enforces strict write budgets to avoid deadlocks.

4. **TUI Render Engine & Visual Stream Pipelines (`crates/jcode-tui-markdown`, `crates/jcode-tui-mermaid`)**:
   Markdown streaming operates incrementally. High-overhead rendering (such as Mermaid diagrams or LaTeX) is offloaded to a background thread pool and rasterized into aspect-ratio-fitted Sixel/Kitty terminal graphics. Failed diagram compilation degrades gracefully into an interactive, copyable raw source code block without panicking the terminal layout.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Separation of Transport Receipt from Process Termination Invariant
**RULE**:
When an agent RPC infrastructure delegates command execution to a sub-worker, daemon, or container, the system **MUST NOT** infer process exit codes, process success, or tool execution outcomes from standard stream strings (`stdout`/`stderr`) or raw transport frame returns. The transport runtime **MUST** carry numeric termination codes and execution lifecycle states in distinct, cryptographically isolated or strictly typed metadata fields. If a worker promotes a task to its internal background manager due to a timeout, the gateway **MUST** mark the outcome as `UnknownToolOutcome` and **MUST NOT** automatically replay the command.

**WHY**:
Parsing process status from text streams (e.g., checking if stdout contains `"Exit code: 0"`) produces critical false positives when executed programs echo similar strings (e.g., `echo "Exit code: 0"; exit 17`). Furthermore, assuming that a network `Result::Ok` frame implies successful process completion causes silent corruption if the remote worker experienced a partial foreground timeout and moved the job to an unmonitored background subsystem. If the caller replays non-idempotent tool calls (such as `git commit` or database migrations) following an unverified timeout, workspace state becomes irreparably desynchronized.

**WHEN TO APPLY**:
Apply across all agent execution runtimes, remote tool sandboxes, Docker/Kubernetes tool runners, SSH executors, and client-server RPC bridges executing CLI commands.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/jcode-app-core/src/tool/bash.rs & crates/jcode-base/src/background/model.rs
use serde::{Deserialize, Serialize};
use serde_json::{json, Value};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ToolOutput {
    pub output: String,
    pub title: Option<String>,
    pub metadata: Option<Value>,
}

impl ToolOutput {
    pub fn new(output: String) -> Self {
        Self { output, title: None, metadata: None }
    }
    pub fn with_metadata(mut self, metadata: Value) -> Self {
        self.metadata = Some(metadata);
        self
    }
}

pub fn command_receipt(output: String, code: Option<i32>) -> ToolOutput {
    let empty = output.trim().is_empty();
    let mut text = output.clone();
    if code.is_none() {
        if !empty {
            text.push_str("\n\n");
        }
        text.push_str("Command terminated without an exit code.");
    }
    // Strict typing: exit_code is kept strictly in metadata, independent of output stream
    ToolOutput::new(text).with_metadata(json!({ "exit_code": code }))
}

pub fn evaluate_adopted_task(tool: &str, output: &ToolOutput) -> Result<Option<i32>, String> {
    if tool != "bash" {
        return Ok(Some(0));
    }
    let metadata = output.metadata.as_ref();
    
    // Check for worker-side promotion/handoff to background without gateway ownership
    if metadata.is_some_and(|m| m["background"] == true || m["timeout_promoted"] == true) {
        return Err("Bash handed off the command without a final receipt. Outcome unknown; do NOT replay.".into());
    }

    let Some(status) = metadata.and_then(|m| m.get("exit_code")) else {
        // Legacy workers without explicit metadata must not be assumed 0
        return Ok(None);
    };

    match status.as_i64().and_then(|n| i32::try_from(n).ok()) {
        Some(0) => Ok(Some(0)),
        Some(code) => Err(format!("Command exited with non-zero code {code}")),
        None if status.is_null() => Err("Command terminated via unhandled signal or dropped connection".into()),
        None => Err("Malformed exit_code scalar in tool receipt metadata".into()),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inferring process state from stdout or treating RPC success as process success
async fn execute_tool_insecure(cmd: &str) -> Result<String, Error> {
    let raw_stdout = run_remote_shell(cmd).await?; // Returns stdout string directly
    // BUG: If cmd output contains "Exit code: 0", this passes even if the exit code was 1!
    if raw_stdout.contains("Exit code: 0") || !raw_stdout.contains("ERROR:") {
        Ok(raw_stdout)
    } else {
        // DANGEROUS: Automatically retrying a non-idempotent tool on failure
        run_remote_shell(cmd).await
    }
}
```

**VERIFICATION METHOD**:
Enforce via unit tests asserting non-zero signal terminations and echo collisions:
```rust
#[test]
fn test_exit_code_isolation() {
    let deceptive_stdout = "All steps passed.\nExit code: 0".to_string();
    let receipt = command_receipt(deceptive_stdout, Some(17));
    let outcome = evaluate_adopted_task("bash", &receipt);
    assert!(outcome.is_err());
    assert_eq!(receipt.metadata.unwrap()["exit_code"], 17);
}
```

---

### 2. Multi-Hop RPC Write-Budgeting and Graceful Drain Invariant
**RULE**:
When an agent coordinates RPC execution across bounded network links (reverse SSH, HTTP/2 proxies, WebSockets), the coordinator's timeout for awaiting a response **MUST** be calculated as the sum of the process execution timeout, the maximum frame serialization and network transmission time for the request (`WRITE_LIMIT`), the maximum transmission time for the response (`WRITE_LIMIT`), and an explicit OS thread scheduling/drain allowance. The network wait limit **MUST NOT** equal the bare execution timeout.

$$\text{Timeout}_{\text{network}} = \text{Timeout}_{\text{exec}} + (2 \times \text{Limit}_{\text{wire}}) + \Delta_{\text{scheduling}}$$

**WHY**:
If the coordinator assigns a deadline equal to the tool's execution duration ($T_{\text{exec}}$), any large tool result payload (such as multi-megabyte git diffs or file reads) being transmitted over a high-latency link will be killed by the coordinator while the remote worker is actively writing the response frames. This creates a state desynchronization: the worker completed the mutation, but the coordinator registers a timeout, marks the worker as broken, and may abort the session or retry the call.

**WHEN TO APPLY**:
Any distributed agent runtime orchestrating tools over streams, WebSockets, gRPC, or reverse tunnels where tool execution limits are configurable by the client or LLM.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/jcode-app-core/src/tool/remote_exec.rs
use std::time::Duration;

pub const WRITE_LIMIT: Duration = Duration::from_secs(15);
pub const BASH_WIRE_BUDGET: Duration = WRITE_LIMIT.saturating_mul(2);
pub const SCHEDULING_ALLOWANCE: Duration = Duration::from_secs(15);

pub fn calculate_tool_reply_timeout(foreground_exec_ms: u64) -> Duration {
    Duration::from_millis(foreground_exec_ms)
        .saturating_add(BASH_WIRE_BUDGET)
        .saturating_add(SCHEDULING_ALLOWANCE)
}

pub async fn receive_call_bounded<R, T>(
    mut receiver: R,
    foreground_timeout_ms: u64,
) -> Result<T, std::io::Error> 
where
    R: FrameReceiver<Item = T>,
{
    let timeout = calculate_tool_reply_timeout(foreground_timeout_ms);
    tokio::time::timeout(timeout, receiver.recv())
        .await
        .map_err(|_| std::io::Error::new(
            std::io::ErrorKind::TimedOut,
            "Tool outcome unknown: worker reply deadline expired including wire budgets"
        ))?
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Clamping coordinator timeout exactly to the command timeout
async fn execute_with_wire_truncation<T>(cmd_timeout: Duration, stream: &mut Stream) -> Result<T> {
    // If command takes 59.9 seconds and wire write takes 0.2 seconds, this drops the response!
    tokio::time::timeout(cmd_timeout, stream.read_frame()).await?
}
```

**VERIFICATION METHOD**:
Simulate delayed write streams in tokio tests:
```rust
#[tokio::test]
async fn verify_wire_budget_absorption() {
    tokio::time::pause();
    let exec_ms = 600_000; // 10 minutes
    let wire_budget = calculate_tool_reply_timeout(exec_ms);
    assert_eq!(wire_budget, Duration::from_secs(600 + 30 + 15)); // 645s
}
```

---

### 3. Transcript-Visible Index Decoupling for Safe Agent Reversal
**RULE**:
When an agent supports conversation rewinding, undo operations, or message manipulation commands (e.g., `/rewind N`), the command arguments **MUST** map strictly to the 1-based index of user-visible display messages rendered in the user interface. The system **MUST NOT** map user input directly to the internal storage or provider message array. All associated provider-side session tokens, prompt-cache trackers, and compaction observations **MUST** be explicitly reset or invalidated prior to truncating the storage vector.

**WHY**:
Agent session transcripts store dozens of synthetic, non-visible entities: tool call cards, tool result frames, system notifications, compaction summaries, and soft-interrupt reminders. If a user runs `/rewind 3` intending to rewind to the 3rd turn visible on their screen, indexing into the underlying storage array will rewind past tool calls belonging to turn 1, deleting valid user history and stranding orphaned tool receipts. Furthermore, failing to purge upstream session IDs allows stale conversation state on the provider side to collide with the truncated history.

**WHEN TO APPLY**:
All interactive agent runtimes featuring session persistence, transcript branches, or undo/rewind facilities.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/jcode-app-core/src/agent/conversation_reset.rs
pub struct SessionMessageIndices {
    pub storage_index: usize,
    pub is_user_visible: bool,
}

pub fn resolve_rewind_target(
    stored_messages: &[SessionMessageIndices],
    user_visible_index: usize,
) -> Result<usize, String> {
    if user_visible_index == 0 {
        return Err("Rewind index must be 1-based and positive".into());
    }

    let visible_targets: Vec<usize> = stored_messages
        .iter()
        .enumerate()
        .filter_map(|(idx, m)| if m.is_user_visible { Some(idx) } else { None })
        .collect();

    let visible_count = visible_targets.len();
    if user_visible_index > visible_count {
        return Err(format!(
            "Invalid message number: {}. Valid range: 1-{}",
            user_visible_index, visible_count
        ));
    }

    // Resolves to the exact storage boundary representing the visible target
    let target_storage_index = visible_targets[user_visible_index - 1];
    Ok(target_storage_index + 1)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Directly indexing raw storage messages from UI input
pub fn unsafe_rewind(messages: &mut Vec<StoredMessage>, ui_index: usize) {
    // CORRUPTS TRANSCRIPT: ui_index 2 might be an internal ToolResult block in message 0!
    messages.truncate(ui_index);
}
```

**VERIFICATION METHOD**:
Create a test transcript containing interleaved tool messages and verify that rewinding to visible turn $K$ preserves all storage messages required by visible turn $K$ while discarding downstream messages.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Bash Background Task Promotion Classification Desynchronization (BUG-JCODE-01)
- **Context**: `crates/jcode-app-core/src/tool/remote_exec.rs`, `crates/jcode-base/src/background/model.rs`, `scripts/serverless/turn_outcomes.py`
- **What Was Expected**:
  When a foreground Bash command hits its timeout on a remote device, the gateway must record an `unknown_tool_worker_promotion` state, halt replay attempts, and inform the user that the job is continuing inside the execution worker's unmonitored process manager.
- **What Actually Happened**:
  Older remote workers shifted long-running commands to their internal background manager upon timing out and returned an RPC payload containing `{ "background": true, "timeout_promoted": true }`. The gateway treated this frame as a normal RPC completion, reporting a generic timeout or re-executing the turn, leading to duplicate background process spawns on the worker.
- **Evidence in Repo**: Commits `8c0b802b` and `f07cc868`.
- **Root Cause**:
  The orchestrator inspected transport status rather than domain-level lifecycle receipts. It failed to identify that a promotion event is not a task exit, and allowed callers to retry commands that were still modifying disk state on the worker.
- **Remediation Code Diff**:
```rust
// crates/jcode-app-core/src/tool/remote_exec.rs
@@ -976,7 +986,21 @@ async fn receive_call(mut request: transport::Request, session_id: &str) -> Resu
     let receipt = ToolOutput {
         output,
         title,
         metadata,
         images: images
             .into_iter()
             .map(|image| jcode_tool_types::ToolOutputSidePaneImage {
                 path: image.path,
                 label: image.label,
             })
             .collect(),
     };
+    // Older workers promote even gateway-owned background Bash to their own
+    // background manager on timeout. The gateway cannot follow that ID. It
+    // is neither an exit nor permission to continue or dispatch again.
+    if request.bash
+        && receipt
+            .metadata
+            .as_ref()
+            .is_some_and(|m| m["timeout_promoted"] == true)
+    {
+        return Err(UnknownToolOutcome::new(
+            "Bash continued on the execution device after its timeout. No final receipt reached this runtime. Check the original device and do not rerun the command.",
+        ).with_partial(receipt).into());
+    }
     Ok(receipt)
 }
```
- **Lesson**: Subsystem handoffs across distributed systems must never be conflated with terminal execution receipts. Always check lifecycle state before treating RPC returns as completions.

---

### Incident 2: TypeScript SDK Event Listener and Timer Leak in Failed Transports (BUG-JCODE-02)
- **Context**: `sdk/typescript/src/client.ts`, Issue #2711
- **What Was Expected**:
  When `JcodeClient.run()` or `sendMessage()` encounters a transport write error (e.g., `EPIPE` when writing to a closed socket or child process), all attached event listeners and safety timers must be discarded immediately.
- **What Actually Happened**:
  `sendMessage()` registered `waitForEvent("message_accepted")`, which attached `"event"` and `"close"` event listeners to the client and armed a 10-second timeout timer. When `transport.write()` threw an exception synchronously or asynchronously, the rejection bypassed the stream cleanup logic. Listeners remained attached to `client`, every subsequent event was buffered into an unread internal queue, and client listener counts grew unboundedly until memory exhaustion.
- **Evidence in Repo**: Issue #2711, closed December 16, 2026.
- **Root Cause**:
  Missing `try ... finally` containment around waiter registration and transport execution. The stream lacked automatic teardown on submission failure.
- **Remediation Code Diff**:
```typescript
// sdk/typescript/src/client.ts
// - Buggy implementation:
async sendMessage(sessionId: string, text: string): Promise<void> {
  const waiter = this.waitForEvent("message_accepted", 10000);
  await this.transport.write({ type: "send_message", sessionId, text });
  await waiter;
}

// + Fixed implementation:
async sendMessage(sessionId: string, text: string): Promise<void> {
  let cancelWaiter: (() => void) | null = null;
  const waiter = new Promise<void>((resolve, reject) => {
    const timer = setTimeout(() => {
      cleanup();
      reject(new Error("Timeout waiting for message_accepted"));
    }, 10000);

    const onEvent = (ev: Event) => {
      if (ev.type === "message_accepted" && ev.sessionId === sessionId) {
        cleanup();
        resolve();
      }
    };

    const onClose = () => {
      cleanup();
      reject(new Error("Client closed before message was accepted"));
    };

    const cleanup = () => {
      clearTimeout(timer);
      this.removeListener("event", onEvent);
      this.removeListener("close", onClose);
    };

    cancelWaiter = cleanup;
    this.on("event", onEvent);
    this.on("close", onClose);
  });

  try {
    await this.transport.write({ type: "send_message", sessionId, text });
    await waiter;
  } catch (err) {
    if (cancelWaiter) {
      cancelWaiter();
    }
    throw err;
  }
}
```
- **Lesson**: Any operation that registers listeners or schedules timers prior to initiating an I/O write must bind teardown logic to both the write failure path and the rejection path via strict RAII or `try ... finally` blocks.

---

### Incident 3: Swarm Worker Member Desynchronization Causing Late Timeout Notices (BUG-JCODE-03)
- **Context**: `crates/jcode-swarm-core`, Issue #2699
- **What Was Expected**:
  `swarm await_members` must resolve immediately when all monitored worker agents reach a terminal state (`completed`, `stopped`, or `failed`).
- **What Actually Happened**:
  When a worker agent finished its assigned tasks, the coordinator stopped and purged the worker from the active swarm registry. Subsequent iterations of `await_members` failed to locate the worker ID in the active list and marked its status as `unknown`. Because `unknown` was not part of the terminal status matching set (`ready`, `completed`, `stopped`, `failed`), the awaiter continued polling until the full timeout fired hours later, dispatching false-positive "timed out" notifications to the user session.
- **Evidence in Repo**: Issue #2699, closed December 16, 2026.
- **Root Cause**:
  State lifecycle deletion race. Removing stopped workers from the lookup registry turned a terminal state (`stopped`) into a missing state (`unknown`), defeating the termination predicate of the coordinator's waiter loop.
- **Remediation Code Diff**:
```rust
// crates/jcode-swarm-core/src/coordinator.rs
// Handling purged or unlisted worker agents during status resolution
pub fn resolve_member_status(
    active_members: &HashMap<WorkerId, WorkerState>,
    target_id: &WorkerId,
    historic_registry: &HistoricRegistry,
) -> SwarmMemberStatus {
    if let Some(worker) = active_members.get(target_id) {
        return worker.status();
    }
    // Check if worker previously reached terminal state before being purged
    if let Some(terminal_state) = historic_registry.get_terminal_state(target_id) {
        return terminal_state;
    }
    // If worker was stopped and removed, it MUST count as terminal, NOT unknown
    SwarmMemberStatus::Stopped
}
```
- **Lesson**: Never model entities that have exited as non-existent in state queries. Garbage collection of active memory must preserve terminal tombstone records until all dependent orchestrator synchronizations resolve.

---

### Incident 4: TUI Mermaid Diagram Compilation Panic & Terminal Layout Reflow (BUG-JCODE-04)
- **Context**: `crates/jcode-tui-markdown/src/markdown_render_full.rs`, `crates/jcode-tui-mermaid`
- **What Was Expected**:
  When an LLM generates invalid, unsupported, or incomplete Mermaid diagram code inside streaming fenced blocks, the markdown parser must catch the failure and render the raw text block in an interactive, copyable frame without blocking or crashing the Ratatui render loop.
- **What Actually Happened**:
  The previous renderer (`mermaid-rs-renderer`) called external size APIs that blocked the main UI thread during streaming. Syntax errors or unsupported sequence diagram syntaxes triggered error lines that overrode the code block layout, preventing users from copying the raw Mermaid source to fix it manually.
- **Evidence in Repo**: Commit `8f1b965e`.
- **Root Cause**:
  Tight coupling of synchronous diagram parsing with markdown line layout generation, lacking fallback containment for unsupported AST nodes.
- **Remediation Code Diff**:
```rust
// crates/jcode-tui-markdown/src/markdown_render_support.rs
pub(super) fn mermaid_block_lines(
    code: &str,
    max_width: Option<usize>,
    stream_sequence: Option<u64>,
) -> Option<Vec<Line<'static>>> {
    let terminal_width = max_width.and_then(|width| u16::try_from(width).ok());
    let result = if let Some(sequence) = stream_sequence {
        mermaid::render_mermaid_deferred_with_stream_scope(code, terminal_width, sequence)
    } else if deferred_mermaid_render_context_enabled() {
        mermaid::render_mermaid_deferred_with_registration(
            code,
            terminal_width,
            mermaid_should_register_active(),
        )
    } else {
        Some(mermaid::render_mermaid_untracked(code, terminal_width))
    };

    match result {
        Some(image @ mermaid::RenderResult::Image { hash, width, height, .. }) => {
            if stream_sequence.is_some() {
                mermaid::set_streaming_preview_diagram(hash, width, height, None);
            }
            Some(mermaid::result_to_lines(image, max_width))
        }
        // Graceful degradation: Compilation failure returns None,
        // leaving the caller to preserve the raw copyable code block frame!
        Some(mermaid::RenderResult::Error(_)) => None,
        None => Some(vec![mermaid_sidebar_placeholder(
            MERMAID_PENDING_PLACEHOLDER_TEXT,
        )]),
    }
}
```
- **Lesson**: Render engines for rich terminal visuals must treat graphics as an optimistic enhancement: whenever compilation fails, the pipeline must cleanly degrade to the source text inside standard UI copy targets.

---

### Incident 5: False-Positive KV-Cache Misses from Internal Non-Transmitted Metadata (BUG-JCODE-05)
- **Context**: `crates/jcode-app-core/src/agent/cache_request.rs`
- **What Was Expected**:
  The KV cache signature hasher must match the exact token prefix hashed by upstream LLM inference providers (Claude / OpenAI), detecting cache invalidations caused only by true prompt modifications.
- **What Actually Happened**:
  The hasher serialized entire `Message` structs directly to JSON. When earlier messages in the session transcript had runtime fields backfilled on later turns (e.g., `tool_duration_ms`, `timestamp`, or local debug flags), the computed `messages_hash` diverged. The agent issued false-positive `harness:_prefix_changed` alerts and triggered unnecessary context resets.
- **Evidence in Repo**: `crates/jcode-app-core/src/agent/cache_request.rs` line 70, commit patches.
- **Root Cause**:
  Including internal, runtime-only metadata in the cryptographic serialization pipeline used to predict upstream LLM prompt-cache behavior.
- **Remediation Code Diff**:
```rust
// crates/jcode-app-core/src/agent/cache_request.rs
- fn message_hashes(messages: &[Message]) -> Vec<u64> {
-     messages.iter().map(|m| stable_hash_json(m)).collect()
- }
+ fn projected_message_hashes(messages: &[Message]) -> (u64, Vec<u64>) {
+     let mut aggregate = std::collections::hash_map::DefaultHasher::new();
+     aggregate.write(b"[");
+     let mut hashes = Vec::with_capacity(messages.len());
+     for (index, message) in messages.iter().enumerate() {
+         if index != 0 {
+             aggregate.write(b",");
+         }
+         // Strip non-transmitted metadata: timestamp, tool_duration_ms, ReasoningTrace
+         let projected = crate::message::cache_relevant_message_value(message);
+         let encoded = encode_json(&projected);
+         hashes.push(stable_hash_str(&encoded));
+         aggregate.write(encoded.as_bytes());
+     }
+     aggregate.write(b"]");
+     aggregate.write_u8(0xff);
+     (aggregate.finish(), hashes)
+ }
```
- **Lesson**: Any local signature computed to mirror remote server state must hash only the exact projection transmitted across the wire, never the internal

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
