# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: 1jehuang-jcode-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T23:36:52.406Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T23:36:52.406Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from 1jehuang-jcode-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/1jehuang-jcode-learnings.md`  
> **Source**: github ([https://github.com/1jehuang/jcode](https://github.com/1jehuang/jcode))  
> **Source Version**: `4d44b6df`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-25T23:36:41.968Z  
> **Learning ID**: `learn-github-1jehuang-jcode`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): 1jehuang/jcode

---

## 1. Executive Forensic Architecture & System Mechanics

`1jehuang/jcode` is a multi-tenant, high-concurrency coding agent platform written in Rust (Rust 2024 edition). It is architectured around a persistent daemon engine driving an asynchronous Terminal User Interface (TUI based on custom Ratatui forks), headless swarm execution clusters, and a serverless reverse-proxy gateway.

### Subsystem Boundaries & Decoupling

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                              CLIENT INTERFACES                               │
│  TUI (ratatui-jcode)   │  CLI Subcommands  │  TypeScript SDK  │  Mobile Pin  │
└─────────────────────────────────┬────────────────────────────────────────────┘
                                  │ IPC / Pinned TLS Stream
┌─────────────────────────────────▼────────────────────────────────────────────┐
│                             DAEMON RUNTIME CORE                              │
│                                                                              │
│  ┌────────────────────────┐  ┌───────────────────────┐  ┌─────────────────┐  │
│  │     Agent Harness      │  │   Turn Ownership      │  │ Event Bus (MPSC)│  │
│  │ (KV Cache / Streaming) │  │ (Leases & Pins)       │  │ (Keepalive Pong)│  │
│  └───────────┬────────────┘  └───────────┬───────────┘  └────────┬────────┘  │
│              │                           │                       │           │
│  ┌───────────▼───────────────────────────▼───────────────────────▼────────┐  │
│  │                      Provider Catalog & Routing Policy                 │  │
│  │       (Version Anchoring, Quality Tiering, Account Scoping)            │  │
│  └───────────────────────────────────────┬────────────────────────────────┘  │
└──────────────────────────────────────────┼───────────────────────────────────┘
                                           │
┌──────────────────────────────────────────▼───────────────────────────────────┐
│                      EXECUTION & TOOL RUNTIME ENGINE                         │
│                                                                              │
│  ┌────────────────────────┐  ┌───────────────────────┐  ┌─────────────────┐  │
│  │     Native Tools       │  │ MCP Registry Engine   │  │ Swarm Dispatch  │  │
│  │ (Process, Memory, Git) │  │ (Deferred vs Eager)   │  │ (Worker Monitor)│  │
│  └────────────────────────┘  └───────────────────────┘  └─────────────────┘  │
│  ┌────────────────────────────────────────────────────────────────────────┐  │
│  │              Session Store, Telemetry & Compaction Manager             │  │
│  │           (Local Hard Compaction, Zero-Copy Text Projections)          │  │
│  └────────────────────────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────────────┘
```

1. **Client & Transport Boundaries**: The client layer (TUI, TypeScript SDK, or remote phone over pinned TLS) communicates over structured framed protocols (`jcode-protocol`, Unix domain sockets, and Serverless Gateway HTTP/TCP). State is decoupled: UI frontends never maintain authoritative execution state; they observe event streams emitted by the core agent turn loops.
2. **Turn Ownership & Concurrency Lease Engine**: The core agent (`crates/jcode-app-core/src/agent.rs`) manages interactive loops via strict ownership tokens (`TurnLease`, `RuntimeMutationLease`, `TurnPublicationPin`). Mutations to the active session transcript are serialized through an atomic lease guard, preventing race conditions between user interrupts, background tool callbacks, and daemon reload events.
3. **KV Cache Preservation & Request Hashing Engine**: System instructions, tools, and message histories are mathematically hashed using a specialized deterministic projection (`cache_relevant_message_value`) that deliberately discards non-wire execution metadata (e.g., UI timestamps, execution durations, reasoning trace markers). This guarantees that provider-side prompt caching (Anthropic prompt cache, OpenAI prefix cache) achieves deterministic cache hits across turn iterations.
4. **Deferred Tool Registry & MCP Boundary**: Model Context Protocol (MCP) servers initialize asynchronously in background tasks. To prevent tool definition thrashing from invalidating provider KV caches, the agent freezes active tool definitions into a `ToolSnapshot` upon the first turn and allows only a controlled one-shot rebuild once deferred MCP tools are discovered.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Throughput-Scaled Network Deadline Invariant
**RULE**:
Network I/O read/write deadlines on variable-length payloads MUST NOT be bounded by a single fixed static timeout. Systems processing variable bodies MUST scale deadlines as a function of the declared `Content-Length`, bounded by:
$$\text{Timeout} = T_{\text{base}} + \left\lfloor\frac{\text{Bytes}}{\text{MinSustainedRate}}\right\rfloor$$
where $T_{\text{base}}$ accounts for network round-trip handshake time, and $\text{MinSustainedRate}$ guarantees immunity against slowloris starvation while preventing drops on high-latency mobile or congested links.

**WHY**:
Applying a static deadline (e.g., 15 seconds) across arbitrary body sizes causes catastrophic teardown of valid sessions when multi-megabyte payloads (such as LLM conversation histories with embedded images or rich diffs) are uploaded over slow mobile cellular networks. Conversely, setting an unbounded or excessively large static timeout exposes the gateway connection pool to slowloris denial-of-service exhaustion.

**WHEN TO APPLY**:
Every HTTP/TCP reverse proxy, gateway listener, agent IPC socket, or streaming endpoint that reads structured payloads whose size varies dynamically up to a maximum allocation boundary.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::time::Duration;

pub const MAX_BODY_BYTES: usize = 32 * 1024 * 1024; // 32 MiB
const REQUEST_BASE_TIMEOUT: Duration = Duration::from_secs(15);
const MIN_BODY_BYTES_PER_SEC: u64 = 64 * 1024; // 64 KiB/s sustained floor

/// Computes an adaptive read deadline strictly proportional to payload size.
#[inline]
pub fn calculate_body_read_timeout(content_length: usize) -> Duration {
    REQUEST_BASE_TIMEOUT + Duration::from_secs(content_length as u64 / MIN_BODY_BYTES_PER_SEC)
}

pub async fn read_bounded_body<R>(
    reader: &mut R,
    content_length: usize,
) -> Result<Vec<u8>, std::io::Error>
where
    R: tokio::io::AsyncReadExt + Unpin,
{
    if content_length > MAX_BODY_BYTES {
        return Err(std::io::Error::new(
            std::io::ErrorKind::InvalidData,
            "Declared Content-Length exceeds security envelope limit",
        ));
    }
    let mut buffer = vec![0u8; content_length];
    if content_length > 0 {
        let deadline = calculate_body_read_timeout(content_length);
        tokio::time::timeout(deadline, reader.read_exact(&mut buffer))
            .await
            .map_err(|_| std::io::Error::new(
                std::io::ErrorKind::TimedOut,
                format!("Body read breached scaled rate limit of {MIN_BODY_BYTES_PER_SEC} B/s"),
            ))??;
    }
    Ok(buffer)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Fixed deadline regardless of body size.
// Multi-megabyte transcripts on mobile drops with ETIMEDOUT; small bodies hold slots for 60s.
const STATIC_TIMEOUT: Duration = Duration::from_secs(15);

let mut body = vec![0u8; content_length];
tokio::time::timeout(STATIC_TIMEOUT, reader.read_exact(&mut body)).await??;
```

**VERIFICATION METHOD**:
Enforce via unit tests validating edge cases ($0$ bytes, $4\text{ MiB}$, and $\text{MAX\_BODY\_BYTES}$) and property-based boundary testing:
```rust
#[test]
fn verify_body_read_timeout_invariants() {
    assert_eq!(calculate_body_read_timeout(0), Duration::from_secs(15));
    assert!(calculate_body_read_timeout(4 * 1024 * 1024) >= Duration::from_secs(75));
    assert!(calculate_body_read_timeout(MAX_BODY_BYTES) <= Duration::from_secs(600));
}
```

---

### 2. Upstream Availability Filtering Before Catalog Ranking Invariant
**RULE**:
When ranking heterogeneous capability items (e.g., LLM model releases, routing gateways, fallback endpoints), dynamic availability, credential eligibility, and geographic boundaries MUST be filtered *before* executing ordering heuristics or quality ranking. Sibling ranking algorithms MUST NOT operate on the raw catalog if unavailable entities can shadow lower-ranked eligible items.

**WHY**:
If catalog ranking runs across an unfiltered set, a higher-version model that is offline, decommissioned, or geographically restricted (e.g., Bedrock cross-region inference profiles) will win the ranking evaluation. Subsequent validation will reject this top candidate, causing failovers to abort or fall back to an arbitrary default (often the oldest legacy entry), skipping newer valid available releases.

**WHEN TO APPLY**:
Model routing engines, multi-cloud API dispatchers, connection-pool failover electors, and dynamic feature flag resolutions.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::HashSet;

#[derive(Clone, Debug)]
pub struct ModelCatalogEntry {
    pub id: String,
    pub created_at: Option<u64>,
    pub quality_tier: u32,
}

pub fn select_preferred_available_model<'a>(
    catalog: &'a [ModelCatalogEntry],
    available_candidate_ids: Option<&HashSet<&str>>,
    anchor_prefix: &str,
) -> Option<&'a ModelCatalogEntry> {
    // INVARIANT: Intersect and retain ONLY eligible routes before ranking
    let eligible = catalog.iter().filter(|entry| {
        let id = entry.id.trim();
        if id.is_empty() {
            return false;
        }
        match available_candidate_ids {
            Some(candidates) => candidates.contains(id),
            None => true,
        }
    });

    // Rank strictly over the eligible set: highest tier, newest release, stable tie-break
    eligible.max_by(|a, b| {
        a.quality_tier
            .cmp(&b.quality_tier)
            .then_with(|| a.created_at.cmp(&b.created_at))
            .then_with(|| {
                // Version-aware numeric sibling fallback if dates are tied/missing
                extract_numeric_version(&a.id, anchor_prefix)
                    .cmp(&extract_numeric_version(&b.id, anchor_prefix))
            })
    })
}

fn extract_numeric_version(id: &str, prefix: &str) -> Option<u64> {
    id.strip_prefix(prefix)?.split('.').next()?.parse::<u64>().ok()
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Ranking before filtering.
// If the newest model is unavailable on the user's endpoint, candidate selection fails
// and the caller falls back to catalog[0] (which is typically legacy/deprecated).
pub fn broken_selection<'a>(catalog: &'a [ModelCatalogEntry], candidates: &[&str]) -> Option<&'a ModelCatalogEntry> {
    let top_ranked = catalog.iter().max_by_key(|m| (m.quality_tier, m.created_at))?;
    if candidates.contains(&top_ranked.id.as_str()) {
        Some(top_ranked)
    } else {
        None // Leads to invalid fallback cascades!
    }
}
```

**VERIFICATION METHOD**:
Compile-time unit test asserting that an offline cutting-edge release does not eclipse an online active release:
```rust
#[test]
fn test_unavailable_model_does_not_shadow_valid_sibling() {
    let catalog = vec![
        ModelCatalogEntry { id: "gpt-5-6".into(), created_at: Some(200), quality_tier: 1 },
        ModelCatalogEntry { id: "gpt-5-5".into(), created_at: Some(100), quality_tier: 1 },
    ];
    let mut available = HashSet::new();
    available.insert("gpt-5-5"); // 5-6 is offline

    let chosen = select_preferred_available_model(&catalog, Some(&available), "gpt-").unwrap();
    assert_eq!(chosen.id, "gpt-5-5");
}
```

---

### 3. Asynchronous Resource Cleanup on Transport Failure Invariant
**RULE**:
Any asynchronous workflow that registers event listeners, timers, or stream subscriptions pending an optimistic acknowledgement MUST encapsulate the pending handle in an automatic cancellation guard (RAII or `finally` block). If the initiating network action fails synchronously or asynchronously, all listeners and timers MUST be detached immediately.

**WHY**:
Failing to unregister listeners upon a failed dispatch leaks both the callback closures and any associated timeout timers. In long-lived clients (e.g., IDE plugins, daemon background runners), failed send attempts silently accumulate listeners on the client bus, creating unbound memory leaks and triggering stray timeout handlers that post false error events hours after the operation aborted.

**WHEN TO APPLY**:
TypeScript, JavaScript, Go, and Rust SDKs implementing RPC patterns where an event listener is registered *before* an outbound write to capture the server's reply.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export class ScopedTransportClient {
  public async sendMessageWithTimeout(sessionId: string, payload: unknown, timeoutMs: number = 10000): Promise<void> {
    let timer: ReturnType<typeof setTimeout> | undefined;
    let eventHandler: ((ev: any) => void) | undefined;
    let closeHandler: (() => void) | undefined;

    const cleanup = () => {
      if (timer !== undefined) {
        clearTimeout(timer);
        timer = undefined;
      }
      if (eventHandler !== undefined) {
        this.removeListener("event", eventHandler);
        eventHandler = undefined;
      }
      if (closeHandler !== undefined) {
        this.removeListener("close", closeHandler);
        closeHandler = undefined;
      }
    };

    const waitPromise = new Promise<void>((resolve, reject) => {
      timer = setTimeout(() => {
        cleanup();
        reject(new Error(`Timeout waiting for message acceptance after ${timeoutMs}ms`));
      }, timeoutMs);

      eventHandler = (event: any) => {
        if (event.type === "message_accepted" && event.sessionId === sessionId) {
          cleanup();
          resolve();
        }
      };

      closeHandler = () => {
        cleanup();
        reject(new Error("Transport closed before message was accepted"));
      };

      this.on("event", eventHandler);
      this.on("close", closeHandler);
    });

    try {
      // Invariant: If notify/write throws synchronously or asynchronously, cleanup MUST trigger.
      await this.transport.write({ sessionId, payload });
      await waitPromise;
    } catch (error) {
      cleanup();
      throw error;
    }
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Listening before send, but catching errors only after the send finishes.
// If transport.write() rejects (EPIPE/connection drop), the timer and listeners stay attached!
async sendMessageBuggy(sessionId: string, payload: unknown) {
  const waiter = this.waitForEvent("message_accepted"); // Adds event listener & 10s timer
  await this.transport.write(payload); // Throws! Waiter is abandoned and leaks memory/timer.
  await waiter;
}
```

**VERIFICATION METHOD**:
Automated stress test verifying emitter listener counts before and after simulated transport write failures:
```typescript
test("sendMessage does not leak event listeners or timers on transport failure", async () => {
  const client = new ScopedTransportClient();
  client.transport.write = jest.fn().mockRejectedValue(new Error("EPIPE"));

  const initialCount = client.listenerCount("event");
  for (let i = 0; i < 50; i++) {
    await expect(client.sendMessageWithTimeout("session-1", {}, 5000)).rejects.toThrow("EPIPE");
  }
  expect(client.listenerCount("event")).toBe(initialCount);
});
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: OpenAI Persistent Clock Tool Update Rejection & Gateway Upload Timeout (BUG-JCODE-01)
- **Context**: Upstream provider integration (`crates/jcode-provider-openai-runtime/src/persistent_reasoning.rs`) and serverless edge listener (`crates/jcode-serverless/src/gateway.rs`).
- **What Was Expected**: Multi-megabyte session continuations sent from mobile clients over slow uplinks should execute reliably, and persistent reasoning updates involving clock configurations should degrade gracefully if the upstream model rejects the tool parameter schema.
- **What Actually Happened**:
  1. OpenAI API rejected runtime switch updates with the specific error: `Tool updates require the full tool history.`, causing fatal session aborts during reasoning rounds.
  2. The serverless gateway dropped large conversation state uploads (multi-MiB) from mobile devices because a fixed 15-second deadline expired before the client completed transmission over cellular links.
- **Evidence in Repo**: Commit `02ed85c3`. Tests in `crates/jcode-serverless/src/gateway/tests.rs` and `crates/jcode-provider-openai-runtime/src/tenant_tests.rs`.
- **Root Cause**:
  1. The fallback handler matched only `"Unsupported tool type: clock"`, failing to handle the variant `"Tool updates require the full tool history."` emitted when native tool histories were truncated.
  2. The gateway read timeout was set to a fixed static constant `REQUEST_READ_TIMEOUT = Duration::from_secs(15)`, regardless of whether the incoming request was 100 bytes or 30 megabytes.
- **Remediation Code Diff**:
```rust
--- a/crates/jcode-provider-openai-runtime/src/persistent_reasoning.rs
+++ b/crates/jcode-provider-openai-runtime/src/persistent_reasoning.rs
@@ -317,6 +317,14 @@ impl Fallback {
         };
         match message {
             SWITCH => Some("OpenAI rejected the Persistent reasoning switch"),
+            // The clock configuration_update needs unabridged tool history.
+            // Replay at Max with the function clock and client budgets.
+            "Tool updates require the full tool history."
+            | "Tool updates require the full tool history"
+                if matches!(self, Self::Native { .. }) =>
+            {
+                Some("OpenAI rejected the clock tool update")
+            }
             "Unsupported tool type: clock" if matches!(self, Self::Native { .. }) => {
                 Some("OpenAI rejected clock")
             }

--- a/crates/jcode-serverless/src/gateway.rs
+++ b/crates/jcode-serverless/src/gateway.rs
@@ -95,6 +95,15 @@ pub const MAX_BODY_BYTES: usize = 32 * 1024 * 1024;
 const MAX_HEADER_LINES: usize = 64;
 const REQUEST_READ_TIMEOUT: Duration = Duration::from_secs(15);
+/// Minimum sustained upload rate a body must keep. A fixed 15 s deadline
+/// rejected multi-MiB conversation bodies from phones on slow uplinks.
+const MIN_BODY_BYTES_PER_SEC: u64 = 64 * 1024;
+
+/// Body deadline scaled to its declared size: 15 s plus time at 64 KiB/s.
+/// Bounded by MAX_BODY_BYTES (about 8.5 minutes at the 32 MiB limit).
+fn body_read_timeout(content_length: usize) -> Duration {
+    REQUEST_BASE_TIMEOUT + Duration::from_secs(content_length as u64 / MIN_BODY_BYTES_PER_SEC)
+}
@@ -778,8 +787,11 @@ async fn handle_request(
     let mut body = vec![0u8; content_length];
     if content_length > 0 {
-        let Ok(Ok(_)) =
-            tokio::time::timeout(REQUEST_READ_TIMEOUT, reader.read_exact(&mut body)).await
+        let Ok(Ok(_)) = tokio::time::timeout(
+            body_read_timeout(content_length),
+            reader.read_exact(&mut body),
+        )
+        .await
```
- **Lesson**: Error pattern matchers on third-party AI APIs must match the error string semantics across API revisions, and protocol gateways must size I/O deadlines dynamically using bandwidth-floor bounds.

---

### Incident 2: Model Ranking Shadowing and Cross-Provider Profile Leaks (BUG-JCODE-02)
- **Context**: Provider catalog resolution and lifecycle activation (`crates/jcode-base/src/auth/lifecycle.rs`, `crates/jcode-base/src/provider_catalog.rs`).
- **What Was Expected**: Account switching or login must resolve the newest available flagship model matching the specific authenticated endpoint and credential, without leaking cross-provider models or silent geographic expansions.
- **What Actually Happened**:
  1. When Bedrock was activated, model selection allowed models outside the user's configured AWS region.
  2. Ranking ranked models *prior* to checking route availability. If the newest model in the catalog was unlisted on the target endpoint, the ranking algorithm retained the unavailable top model, rejected it, and then fell back to the first catalog entry (often an obsolete legacy release).
  3. Switching accounts between different vendors failed to clear vendor-specific default model overrides.
- **Evidence in Repo**: Commit `4530454a`. Test suite `crates/jcode-base/src/auth/lifecycle_tests/ranking.rs`.
- **Root Cause**:
  Ranking algorithms assumed that the newest release in the catalog snapshot was always usable. Model eligibility filtering was deferred until post-selection.
- **Remediation Code Diff**:
```rust
--- a/crates/jcode-base/src/auth/lifecycle.rs
+++ b/crates/jcode-base/src/auth/lifecycle.rs
@@ -169,6 +168,33 @@ pub fn provider_model_to_select_after_auth(
         return None;
     }

+    // Pins above may explicitly opt into e.g. a global inference profile.
+    // A login, in contrast, must not silently expand the user's geography.
+    if activation.provider_id.as_deref() == Some("bedrock") {
+        let region = crate::provider::bedrock::BedrockProvider::configured_region();
+        matching_routes.retain(|route| {
+            crate::provider::bedrock::BedrockProvider::is_default_model_eligible(
+                &route.model,
+                region.as_deref(),
+            )
+        });
+    }
+
+    // Intersect endpoint snapshot with usable routes BEFORE ranking
+    if let Some(provider_id) = activation.provider_id.as_deref()
+        && crate::provider_catalog::profile_uses_catalog_default(provider_id)
+        && let Some(newest) = preferred_model_for_provider(
+            provider_id,
+            &matching_routes.iter().map(|r| r.model.as_str()).collect::<Vec<_>>(),
+        )
+    {
+        return Some(newest);
+    }
```
- **Lesson**: Selection algorithms must treat availability as a prerequisite predicate, not a post-selection validation filter.

---

### Incident 3: TypeScript SDK Event Listener and Timer Leak on Transport Failure (BUG-JCODE-03)
- **Context**: Client SDK connection manager (`sdk/typescript/src/client.ts`).
- **What Was Expected**: When `client.run()` or `client.sendMessage()` encounters a transport socket failure (e.g., broken pipe `EPIPE`), the operation should cleanly reject, leaving the internal event listener registry and timer queue clean.
- **What Actually Happened**: Calling `sendMessage()` attached an `"event"` listener, a `"close"` listener, and a 10-second rejection timer. When `notify()` or transport write failed, the listener functions and the timer remained active. In long-running clients retrying in a loop, memory escalated monotonically and stray timeouts fired minutes later.
- **Evidence in Repo**: Issue #2711, resolved 2026-12-16.
- **Root Cause**: The error handling logic lacked a `try...finally` block around the transport write to unhook the optimistic listeners created by `waitForEvent()`.
- **Remediation Pattern**:
```typescript
// Fixed cleanup pattern in sdk/typescript/src/client.ts
async sendMessage(sessionId: string, message: unknown): Promise<void> {
  const waiter = this.createEventWaiter("message_accepted", 10000);
  try {
    await this.transport.write({ sessionId, message });
    await waiter.promise;
  } finally {
    // Guaranteed removal of listeners and timer cancellation
    waiter.dispose();
  }
}
```
- **Lesson**: Ephemeral promises awaiting out-of-band acknowledgements must maintain deterministic disposal lifecycles independent of outbound transport success.

---

### Incident 4: Swarm `await_members` Terminal Status Desynchronization (BUG-JCODE-04)
- **Context**: Swarm orchestration engine (`crates/jcode-swarm-core`).
- **What Was Expected**: When coordinator agents invoke `swarm await_members`, the await should resolve as soon as all child workers complete their assigned tasks or are explicitly stopped.
- **What Actually Happened**: When a background swarm worker stopped, the daemon immediately purged it from the active swarm registry. Subsequent poll checks in `await_members` could not locate the worker by ID, classifying it as status `unknown`. Because `unknown` was not part of the terminal status set (`ready`, `completed`, `stopped`, `failed`), the await stalled until the maximum timeout, subsequently posting false "timed out" warnings to the user.
- **Evidence in Repo**: Issue #2699, resolved 2026-12-16.
- **Root Cause**: State machine mismatch: the daemon treated worker deletion as a resource free, whereas the coordinator state machine required deleted workers to be recognized as terminal (`stopped`).
- **Remediation Invariant**:
```rust
// Fixed resolution logic in swarm await_members
fn classify_worker_status(worker_id: &WorkerId, registry: &SwarmRegistry) -> WorkerStatus {
    match registry.get(worker_id) {
        Some(worker) => worker.status(),
        // INVARIANT: A worker that was stopped and pruned from active state
        // MUST be classified as Terminal (Stopped), NEVER as Unknown.
        None => WorkerStatus::Stopped,
    }
}
```
- **Lesson**: Absence of an entity from an active registry must map to a valid terminal state when an await lifecycle outlives the entity's storage retention.

---

### Incident 5: Context Limit Recovery Infinite Loop via Inline Base64 Images (BUG-JCODE-05)
- **Context**: Agent compaction supervisor (`crates/jcode-app-core/src/agent/compaction.rs`).
- **What Was Expected**: If an LLM provider returns an HTTP 413 or payload context rejection, `try_auto_compact_after_context_limit` should summarize the transcript, reduce the message size, and re-issue the turn.
- **What Actually Happened**: The provider rejected the turn with HTTP 413 (Payload Too Large). The compaction manager estimated tokens using a text tokenizer. Because inline base64 image data had low token counts relative to raw byte size (e.g., 10 MiB of base64 data counted as a few hundred tokens), text compaction dropped only text messages. The 10 MiB image remained in history. The retry immediately triggered another HTTP 413, entering an infinite compaction-retry thrashing loop.
- **Evidence in Repo**: `crates/jcode-app-core/src/agent/compaction.rs` (`try_recover_after_payload_too_large`).
- **Root Cause**: Treating token window overflow and HTTP byte payload limits as the same failure mode.
- **Remediation Code Diff**:
```rust
// crates/jcode-app-core/src/agent/compaction.rs
// A provider HTTP 413 ("request too large") is a *byte-size* failure
// driven by inline base64 images, not a token-context overflow. Token
// accounting deliberately undercounts images, so ordinary compaction
// would not shrink the payload and the retry would 413 again. Strip
// oversized images first.
if self.try_recover_after_payload_too_large(error) {
    return true;
}
if self.try_recover_after_image_rejection(error) {
    return true;
}
if !Self::is_context_limit_error(error) {
    return false;
}
```
- **Lesson**: Payload dimension limits are multi-faceted; systems must isolate byte-size constraints from token-capacity constraints.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Cache-Relevant Value Projection**: Metadata such as execution timestamps, latency markers (`tool_duration_ms`), and internal reasoning traces must never participate in the prompt hash calculation. As seen in `crates/jcode-app-core/src/agent/cache_request.rs`:
```rust
// CRITICAL: Non-transmitted metadata causes spurious KV-cache invalidation.
// Use specialized projection rather than deriving raw Serialize on the struct.
let projected = crate::message::cache_relevant_message_value(message);
let encoded = encode_json(&projected);
hashes.push(stable_hash_str(&encoded));
```
- **Zero-Allocation String Size Estimator**: When checking payload boundaries, never use `serde_json::to_string(&val).unwrap().len()`. `crates/jcode-app-core/examples/browser_size_probe.rs` documents that allocating intermediate JSON strings for size checks degrades CPU throughput by up to $18\times$. Instead, use a custom non-allocating byte counter (`estimate_json_bytes`) that traverses `serde_json::Value` variants directly.

### 2. Infinite Loop & Recursion Guards
- **Numeric Sibling Resolution Cap**: Parsing version increments from unknown strings must have strict digit bounds to avoid catastrophic parsing backtracking or infinite string loops:
```rust
// crates/jcode-base/src/provider_catalog/model_ranking.rs
let mut version = id[prefix.len()..]
    .split('.')
    .map(|part| (part.len() <= 3).then(|| part.parse::<u32>().ok()).flatten())
    .collect::<Option<Vec<_>>>()?;
while version.last() == Some(&0) {
    version.pop(); // Strip trailing zeros to canonicalize 1.0.0 -> 1
}
```
- **Compaction Lock Re-Entrancy Prevention**: In `Agent::checkpoint_idle_runtime_upgrade` and `Agent::request_manual_compaction`, the agent uses `try_read()` / `try_write()` instead of `.await` or blocking `.lock()`. If a compaction task is already active, it rejects the new operation with a descriptive warning rather than deadlocking the async runtime.

### 3. UI & UX Micro-Mechanics
- **Transcript Rewind Stored vs. Visible Index Invariant**:
  When users run `/rewind N`, mapping $N$ directly to the raw session message index causes devastating off-by-one and off-by-many deletions, because raw history includes hidden system notices, tool calls, and tool outputs. In `crates/jcode-app-core/src/agent/conversation_reset.rs`:
```rust
// Map user visible index to raw storage index via explicit projection
let targets = self.session.rewind_target_stored_indices();
let message_count = targets.len();
if message_index == 0 || message_index > message_count {
    return Err(format!("Invalid message number: {message_index}. Valid range: 1-{message_count}"));
}
let stored_len = targets[message_index - 1] + 1;
self.session.truncate_messages(stored_len);
```
- **Stream Keepalive Tickers**: To prevent terminal rendering starvation during long reasoning model outputs (e.g., Claude thinking blocks), the TUI thread consumes keepalive pings via `STREAM_KEEPALIVE_PONG_ID = 0`, keeping terminal spin loops alive without emitting visible characters.

### 4. Backend Concurrency & Memory Safety
- **Bounded In-Memory Memoization**: In `provider_catalog.rs`, memoized model rankings use an explicit capacity bound to prevent cache poisoning:
```rust
let mut memo = MEMO.lock().unwrap_or_else(|poisoned| poisoned.into_inner());
if memo.len() > 64 {
    memo.clear(); // O(1) eviction preventing unbounded process RSS creep
}
```
-

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
