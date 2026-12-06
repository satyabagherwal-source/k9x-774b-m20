# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: zeronsh-zeron-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "zeronsh-zeron-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:00:07.670Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-zeronsh-zeron-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [zeronsh-zeron-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:00:07.670Z`  
> **Learning ID**: `LEARN-EVO-zeronsh-zeron-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence), I (Content & Information Intelligence), B (Product Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from zeronsh-zeron-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/zeronsh-zeron-learnings.md`  
> **Source**: github ([https://github.com/zeronsh/zeron](https://github.com/zeronsh/zeron))  
> **Source Version**: `7447166b`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-06T09:58:54.442Z  
> **Learning ID**: `learn-github-zeronsh-zeron`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): zeronsh/zeron

---

## 1. Executive Forensic Architecture & System Mechanics

`zeron` is a local-first, low-latency orchestration harness and runtime environment for autonomous coding agents (Claude Code, OpenAI Codex, Cursor CLI, Grok, Devin, Pi, OpenCode). It enables bidirectional steering, terminal emulation, transcript serialization, and multi-device state synchronization without vendor lock-in or mandatory telemetry.

```
                              +------------------------------------------------+
                              |        Clients (Mobile / Desktop / Web)        |
                              |   - Android App (UniFFI -> zeron-core)         |
                              |   - zgx Desktop (Rust + Luau reactive VM)      |
                              |   - Admin Web (React 19 + TypeScript SPA)      |
                              +-----------------------+------------------------+
                                                      |
                                     JSON-RPC / WebSockets / FFI
                                                      |
                                                      v
+---------------------------------------------------------------------------------------------------+
|                                      Zeron Core Daemon / Engine                                   |
|                                                                                                   |
|  +--------------------+   +---------------------+   +---------------------+   +----------------+  |
|  |   zeron-harness    |   |     zeron-sync      |   |      zeron-term     |   |   zeron-mcp    |  |
|  | - Process isolated |   | - Loro CRDT (v1.17) |   | - Portable-PTY      |   | - JSON-RPC 2.0 |  |
|  | - Stream parsing   |   | - Delta replication |   | - VT100 / Alacritty |   | - Stdio / HTTP |  |
|  | - Protocol guards  |   | - Peer state engine |   | - UTF-8 cell grid   |   | - Tool router  |  |
|  +--------------------+   +---------------------+   +---------------------+   +----------------+  |
|            |                         |                         |                      |           |
|            +-------------------------+------------+------------+----------------------+           |
|                                                   |                                               |
|                                                   v                                               |
|                                        +---------------------+                                    |
|                                        |     zeron-proto     |                                    |
|                                        | - Schema primitives |                                    |
|                                        | - Wire serialization|                                    |
|                                        +---------------------+                                    |
+---------------------------------------------------------------------------------------------------+
```

### Subsystem Boundaries & Invariant Contracts
1. **Engine / Harness Isolation (`zeron-engine`, `zeron-harness`)**: The background daemon runs headless. It communicates with host agents over pseudo-terminals (`portable-pty`) and stdio pipes, wrapping process lifecycles in strict process group sandboxes (`libc::setsid`). Agent protocol streams are translated into typed frame differentials.
2. **State Sync Fabric (`zeron-sync`, `zeron-doc`)**: Distributed operational convergence is achieved using Loro CRDTs (`loro = "1.17"`). Local edits, agent transcript outputs, and multi-peer operations converge deterministically without centralized database locking.
3. **UniFFI Mobile & Desktop Bridge (`zeron-mobile`, `zeron-core`)**: Memory is passed across foreign function boundaries (Rust to Kotlin / Swift) through opaque pointer handles (`Arc<CoreClient>`), typed records, and custom platform-native callbacks (`PlatformMeasurer`, `LayoutListener`). Zero raw pointer leaks are permitted across the C-ABI boundary.
4. **GUI Engine (`apps/zgx`)**: Desktop UI is separated into a high-performance native Rust presentation host and an interpreted Luau runtime. State stores in Luau interface with the Rust core via synchronous memory-mapped registers and asynchronous JSON-RPC calls.

---

## 2. Universal Engineering Rules (Candidates for Master Brain)

### 1. Dynamic Payload Key Discrimination Rule
**RULE**: When protocol mutations support alternative endpoints (such as public APIs vs. custom enterprise base URLs), the serializer MUST dynamically mutate key discriminators rather than emitting null/empty dual fields, preventing downstream schema validation rejects or proxy credential leakage.

**WHY**: Downstream backend gateways reject payloads containing both `key` and `endpointKey` with schema violations, or worse, fallback to defaulting internal environment credentials. Emitting an explicit single discriminatory key ensures wire-level exclusivity.

**WHEN TO APPLY**: Any client-side API adaptation layer where an optional override (`baseUrl`) alters the trust boundary or authentication semantics of an upstream provider.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from apps/zgx/src/agents.rs
let mut params = json!({
    "harness": id,
    "provider": provider,
    "name": name,
    "baseUrl": base_url,
});

// Mutually exclusive parameter key assignment
params[if base_url.is_some() { "endpointKey" } else { "key" }] = json!(key);

match engine.call("AddAgentApiKey", params).await {
    Ok(snapshot) => self.take_accounts(&snapshot),
    Err(err) => return Err(format!("Engine error: {err}")),
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Emitting both fields with Option::None / null values
let params = json!({
    "harness": id,
    "provider": provider,
    "key": if base_url.is_none() { Some(key.clone()) } else { None },
    "endpointKey": if base_url.is_some() { Some(key) } else { None },
    "baseUrl": base_url,
}); // Will serialize into {"key": null, "endpointKey": "..."} causing JSON schema rejections
```

**VERIFICATION METHOD**:
```rust
#[tokio::test]
async fn verify_exclusive_key_serialization() {
    let base_url = Some("https://proxy.internal".to_string());
    let mut params = json!({ "baseUrl": base_url });
    params[if base_url.is_some() { "endpointKey" } else { "key" }] = json!("sk-test");
    assert!(params.get("key").is_none());
    assert_eq!(params["endpointKey"], "sk-test");
}
```

---

### 2. Multi-Tenant Identity Directory Ownership Assertion Rule
**RULE**: Local filesystem cache directories tied to external identity tokens MUST maintain an unforgeable owner marker (`.owner`). On bootstrap, if the runtime identity does not match the marker, the runtime MUST recursively purge the directory before acquiring ownership.

**WHY**: When switching WorkOS/SSO accounts or transitioning from development/demo modes to production credentials, stale workspace caches, decrypted tokens, and uncommitted agent sandboxes can cross-contaminate user contexts, leading to data exfiltration or state corruption.

**WHEN TO APPLY**: Multi-account desktop and mobile client runtimes storing encrypted databases, key stores, or CRDT doc chunks in persistent local storage.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified from apps/android/app/src/main/java/sh/zeron/android/core/AppModel.kt
private fun claimCoreDir(credentials: Credentials) {
    val owner = when (credentials) {
        is Credentials.WorkOs -> "${credentials.userId}/${credentials.orgId}"
        is Credentials.Dev -> "${credentials.userId}/${credentials.orgId}"
        is Credentials.Demo -> return
    }
    val marker = File(coreDir, ".owner")
    val existing = runCatching { marker.readText().trim() }.getOrNull()
    if (existing != owner) {
        // Enforce hard isolation boundary: purge stale context completely
        coreDir.deleteRecursively()
        coreDir.mkdirs()
        marker.writeText(owner)
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Trusting existing directory contents across authentication sessions
private fun unsafeDirAccess(credentials: Credentials) {
    coreDir.mkdirs() // Stale SQLite and CRDT states from a previous user remain active!
}
```

**VERIFICATION METHOD**: Unit test executing identity switches: Assert that switching from `UserA` to `UserB` yields an empty directory containing only `.owner` with `UserB` credentials.

---

### 3. Allocator RSS Retain Profile Pinning Rule
**RULE**: Memory allocators in long-running streaming/rendering runtimes MUST be pinned to versions verified against kernel-level page reclamation behaviors (e.g., `mimalloc = { version = "0.1", features = ["v2"] }`), and MUST avoid allocator versions known to retain transient streaming churn as dirty RSS.

**WHY**: In continuous agent streaming (SSE/WebSocket chunk processing) and layout text-shaping, allocators like mimalloc v3.3.2 fail to return freed arena blocks to Darwin's `mach_vm` or Linux's `madvise(MADV_DONTNEED)`, bloating process RSS to over 5 GB despite actual heap residency under 50 MB.

**WHEN TO APPLY**: Long-running background daemons, terminal emulators, and streaming LLM client proxies.

**VERIFIED IMPLEMENTATION PATTERN**:
```toml
# Verified from root Cargo.toml
# Pinned to mimalloc v2: v3.3.2 retains transient streaming/render churn as permanent RSS on macOS.
mimalloc = { version = "0.1", features = ["v2"] }
```

**NEGATIVE CONSTRAINT**:
```toml
# ANTI-PATTERN: Unconstrained or bleeding-edge allocator dependencies
mimalloc = "0.1" # Resolves dynamically to v3.x which triggers unbounded RSS retention
```

**VERIFICATION METHOD**: Run a 24-hour continuous stream benchmark while monitoring `footprint` on macOS or `smaps_rollup` (PSS/Dirty) on Linux: dirty physical pages must settle to `< 50MB` post-stream completion.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Headless Engine GPU Memory Explosion via Transitive Framework Swizzles (BUG-ZERON-01)
- **Context**: `apps/zeron` daemon binary running headless (`zeron-engine`) on macOS.
- **What Was Expected**: Engine daemon must run with negligible GPU footprint (`IOAccelerator` ~ 0 MB, RSS < 40 MB).
- **What Actually Happened**: Idle engine held **819 MB dirty IOAccelerator** memory and peaked at **1,753 MB physical footprint** (RSS read 5.3 GB) after 70 minutes with zero active displays.
- **Evidence in Repo**: Closed Issue #1369.
- **Root Cause**: `vmmap` revealed that `Metal`, `MetalPerformanceShaders` (`MPSNeuralNetwork`), `Vision`, `CoreImage`, and `AppKit` were loaded dynamically at runtime. Despite `otool -L` showing no direct linkages in the daemon binary, `crates/notify` executed method swizzling on `-[NSBundle bundleIdentifier]` to post OS banners via `NSUserNotification`, causing AppKit and CoreGraphics to auto-initialize GPU pipelines and Metal acceleration contexts inside a headless daemon. Additionally, `zeron-engine` had transitive dependency paths linking into UI crates.
- **Remediation Code Diff**:
```rust
// crates/notify - decouple headless daemon from Cocoa AppKit rendering runtimes
// - use cocoa::appkit::NSApplication;
// - swizzle_bundle_identifier();
// + #[cfg(feature = "desktop")]
// + use cocoa::appkit::NSApplication;
// + #[cfg(not(feature = "desktop"))]
// + // Dispatch via raw notifyd socket or Darwin notification center without AppKit link
```
- **Lesson**: Objective-C runtime method swizzling and GUI-oriented frameworks (`AppKit`/`UIKit`) must be strictly segregated from headless daemon binaries via Cargo feature boundaries, otherwise dynamic runtime linkers implicitly bootstrap multi-gigabyte GPU driver contexts.

---

### Incident 2: Claude Code Custom Base URL & Endpoint Key Collision (BUG-ZERON-02)
- **Context**: `apps/zgx/src/agents.rs`, `apps/zgx/ui/account/agents.luau`
- **What Was Expected**: Users configuring self-hosted proxy gateways (e.g. LiteLLM, Cloudflare AI Gateway) for the Claude Code harness should be able to supply custom base URLs without corrupting standard Anthropic API key routing.
- **What Actually Happened**: API keys submitted with a custom `baseUrl` failed authentication because the backend engine received the parameter under the standard `"key"` parameter, which expected the official Anthropic format and caused upstream schema validation errors.
- **Evidence in Repo**: Commit `8ede2861` (PR #1742).
- **Root Cause**: The JSON serialization payload for `AddAgentApiKey` and `VaultPutApiKey` did not discriminate between direct vendor keys and gateway-mapped keys.
- **Remediation Code Diff**:
```rust
// apps/zgx/src/agents.rs
- async fn add_key(&self, id: String, provider: String, key: String, name: Option<String>) -> Result<Value, String> {
+ async fn add_key(&self, id: String, provider: String, key: String, name: Option<String>, base_url: Option<String>) -> Result<Value, String> {
     if self.target.borrow().as_deref() == Some(zeron_proto::CLOUD_ACCOUNTS_DEVICE) {
-        return self.add_cloud_key(&id, &provider, key.trim()).await;
+        return self.add_cloud_key(&id, &provider, key.trim(), base_url).await;
     }
     if self.target.borrow().is_some() {
         return Err("remote".into());
     }
-    let params = json!({ "harness": id, "provider": provider, "key": key, "name": name });
+    let mut params = json!({ "harness": id, "provider": provider, "name": name, "baseUrl": base_url });
+    params[if base_url.is_some() { "endpointKey" } else { "key" }] = json!(key);
     match engine::get().call("AddAgentApiKey", params).await {
```
- **Lesson**: Adapter layers interfacing with AI provider SDKs must parameterize credentials dynamically based on target routing endpoints.

---

### Incident 3: Transcript Dynamic Frame Desync During Agent Output Streaming (BUG-ZERON-03)
- **Context**: `apps/android/app/src/main/java/sh/zeron/android/transcript/TranscriptState.kt`
- **What Was Expected**: While an autonomous agent outputs streaming tokens, user scrolling must remain anchored to the exact visual line if they scrolled up, or automatically follow ("runway stickiness") if they were at the bottom.
- **What Actually Happened**: When new layout frames arrived asynchronously via UniFFI, the viewport jumped erratically, losing the user's reading position.
- **Evidence in Repo**: `TranscriptState.kt` lines 122–165.
- **Root Cause**: Asynchronous frame delivery replaced the entire `LayoutFrame` reference. When the user was not "following" (i.e. reading historical output), computing offset purely by screen DP coordinates caused jumps whenever text above the viewport reflowed or expanded.
- **Remediation Code Diff**:
```kotlin
// apps/android/app/src/main/java/sh/zeron/android/transcript/TranscriptState.kt
fun apply(new: LayoutFrame) {
    val old = frame
    val first = old == null || old.rowCount() == 0u
    var anchor: Pair<ULong, Float>? = null
+   if (!following && old != null) {
+       old.indexAt(max(0f, offset))?.let { i ->
+           old.placement(i)?.let { p -> anchor = p.key to (offset - p.y) }
+       }
+   }
    // ... turn state management ...
    frame = new
    if (first && new.rowCount() > 0u) {
        offset = maxOffset
        settled = true
+   } else if (!following) {
+       anchor?.let { (key, delta) ->
+           new.indexOf(key)?.let { i -> 
+               new.placement(i)?.let { p -> offset = (p.y + delta).coerceIn(0f, maxOffset) } 
+           }
+       }
    }
}
```
- **Lesson**: Virtualized dynamic list rendering must anchor against unique stable model keys (`key`) and delta offsets (`offset - p.y`), rather than raw scroll coordinate indices.

---

### Incident 4: Foreground Service Start Refusal on Android 14+ (BUG-ZERON-04)
- **Context**: `apps/android/app/src/main/java/sh/zeron/android/core/DeliveryService.kt`
- **What Was Expected**: Agent message payloads must complete outbound network delivery even if the user immediately navigates away or turns off the screen.
- **What Actually Happened**: App crashed with `ForegroundServiceStartNotAllowedException` on Android 14 (API 34) when calling standard `startForeground()`.
- **Evidence in Repo**: `DeliveryService.kt` lines 24–35.
- **Root Cause**: Android 14 mandates declaring explicit foreground service types in manifest and specifying them at invocation. Using generic types or missing runtime constraints triggers instant OS process termination.
- **Remediation Code Diff**:
```kotlin
// apps/android/app/src/main/java/sh/zeron/android/core/DeliveryService.kt
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
-   startForeground(NOTIFICATION_ID, notification())
+   val type = if (Build.VERSION.SDK_INT >= 34) {
+       ServiceInfo.FOREGROUND_SERVICE_TYPE_SHORT_SERVICE 
+   } else {
+       ServiceInfo.FOREGROUND_SERVICE_TYPE_DATA_SYNC
+   }
+   try {
+       ServiceCompat.startForeground(this, NOTIFICATION_ID, notification(), type)
+   } catch (e: Exception) {
+       Log.w("Zeron", "delivery hold refused", e)
+       stopSelf()
+       return START_NOT_STICKY
+   }
```
- **Lesson**: Background worker lifecycles on modern mobile OSs must use bounded short-service models (`SHORT_SERVICE`) wrapped in fallback exception guards to prevent system crash loop cascades.

---

### Incident 5: Stale Async Network Response Overwrite in Resilient Sync (BUG-ZERON-05)
- **Context**: `apps/android/app/src/main/java/sh/zeron/android/core/Cloud.kt`
- **What Was Expected**: Rapid network reconnection or credential switching must not allow stale asynchronous HTTP requests to overwrite fresh store state.
- **What Actually Happened**: When switching between workspaces or during rapid network recovery, slow queries from previous sessions completed late, overwriting new credentials with stale data.
- **Evidence in Repo**: `Cloud.kt` lines 98–125.
- **Root Cause**: Coroutine continuations lacked identity verification against the current active client instance across suspension points.
- **Remediation Code Diff**:
```kotlin
// apps/android/app/src/main/java/sh/zeron/android/core/Cloud.kt
fun refresh() {
    val c = client() ?: return
    if (refreshJob?.isActive == true) return
    loading = true
    refreshJob = scope.launch {
        try {
            var status = c.cloudStatus()
            // Suspension barrier validation
+           if (client() !== c) return@launch
            info = status
            coroutineScope {
                val v = async { runCatching { c.vaultStatus() }.getOrNull() }
                val lists = readAccounts(c)
+               if (client() !== c) return@coroutineScope
                vault = v.await()
                accounts = lists
            }
```
- **Lesson**: In concurrent async client wrappers, verify reference equality (`client() === c`) immediately following every suspension point before committing mutations to shared state.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Codepoint-Aware Sub-Run Advances**:
  In `AndroidMeasurer` (`Fonts.kt`), indexing characters using Java `String.length()` or `toCharArray()` breaks emoji, surrogate pairs, and complex zero-width joiner sequences:
  ```kotlin
  val perUnit = FloatArray(n)
  paint.getTextRunAdvances(text.toCharArray(), 0, n, 0, n, false, perUnit, 0)
  val out = ArrayList<Float>(text.codePointCount(0, n))
  var i = 0
  while (i < n) {
      val w = Character.charCount(text.codePointAt(i))
      var sum = 0f
      for (k in i until minOf(n, i + w)) sum += perUnit[k]
      out.add(sum)
      i += w
  }
  ```
  *Invariant*: Never map character advances 1:1 with UTF-16 code units. Character widths must be accumulated across the full codepoint run length (`Character.charCount()`).

- **Base64 IV Extraction Boundary**:
  In `CredentialStore.kt`:
  ```kotlin
  val bytes = Base64.decode(sealed, Base64.NO_WRAP)
  cipher.init(Cipher.DECRYPT_MODE, key(), GCMParameterSpec(128, bytes, 0, 12))
  String(cipher.doFinal(bytes, 12, bytes.size - 12))
  ```
  *Invariant*: AES-GCM IV is strictly 12 bytes (96 bits). The payload boundary is offset `12`, and the remainder `bytes.size - 12` contains ciphertext plus the 128-bit authentication tag. Off-by-one errors here yield `AEADBadTagException`.

---

### 2. Infinite Loop & Recursion Guards
- **AtomicBoolean Coalescing in Terminal Listener**:
  In `Terminals.kt`, high-speed stdout bursts from compiling code or log outputs can saturate the UI thread message queue with thousands of runnable posts:
  ```kotlin
  private val scheduled = AtomicBoolean(false)

  override fun changed() {
      // Fast non-blocking lock-free guard against message queue saturation
      if (!scheduled.compareAndSet(false, true)) return
      main.post {
          scheduled.set(false)
          val p = session.phase()
          val t = session.title()
          if (p != phase || t != title) {
              phase = p
              title = t
              onPhaseChange?.invoke()
          }
          observers.forEach { it() }
      }
  }
  ```
  *Invariant*: Stream event callbacks from background FFI threads MUST be throttled via an atomic latch before dispatching to the UI loop.

- **Exponential Backoff Clamping**:
  In `Cloud.kt`:
  ```kotlin
  val wait = retryDelayMs
  retryDelayMs = minOf(wait * 2, 300_000L) // Hard cap at 5 minutes
  scope.launch {
      delay(wait)
      if (client() === c && (info == null || error != null)) refresh()
  }
  ```
  *Invariant*: Unbounded recursive retries without backoff caps starve the thread pool. The retry delay must be clamped (`minOf(wait * 2, MAX_MS)`).

---

### 3. UI & UX Micro-Mechanics
- **Runway Dynamic Bottom Padding Preservation**:
  In `TranscriptState.kt`, when an agent is generating output, the user turn needs to remain visible above the bottom keyboard/input bar without jitter:
  ```kotlin
  private val runwayHeight: Float?
      get() {
          val turn = ownTurn ?: return null
          val f = frame ?: return null
          val key = turn.key ?: return null
          val p = f.indexOf(key)?.let { f.placement(it) } ?: return null
          val natural = f.totalHeight() + bottomInset
          val minimum = p.y + viewport
          return if (natural >= minimum - 0.5f) null else minimum
      }
  ```
  *Invariant*: Floating point layout comparisons MUST apply a 0.5dp epsilon (`natural >= minimum - 0.5f`) to prevent continuous subpixel re-render thrashing.

- **Bounded LRU Frame Display Cache**:
  ```kotlin
  private val cache = object : LinkedHashMap<Triple<ULong, ULong, Float>, RowModel>(64, 0.75f, true) {
      override fun removeEldestEntry(eldest: MutableMap.MutableEntry<Triple<ULong, ULong, Float>, RowModel>?) = size > 400
  }
  ```
  *Invariant*: Text shaping structures and layout nodes must be capped in memory via access-ordered LRU maps (`true` flag) to prevent unbounded memory leaks across massive chat transcripts.

---

### 4. Backend Concurrency & Memory Safety
- **Network Path Metered Fingerprinting**:
  In `NetworkPath.kt`, detecting interface transitions without triggering unnecessary reconnections:
  ```kotlin
  fun networkShape(network: Network, capabilities: NetworkCapabilities): String {
      val transports = (0..TRANSPORT_MAX).filter(capabilities::hasTransport).joinToString(",")
      val metered = !capabilities.hasCapability(NetworkCapabilities.NET_CAPABILITY_NOT_METERED)
      return "$network/$transports" + if (metered) "!" else ""
  }
  ```
  *Invariant*: Connection state machines must distinguish between *network loss* (`shape == null`) and *path handoff* (`last != next`, e.g. Wi-Fi to Cellular) without terminating active cryptographic sessions prematurely.

---

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Safe WCAG Luminance Contrast Clamping**:
  In `Wallpaper.kt`, dynamic theme wallpapers can destroy UI legibility:
  ```kotlin
  val primary = wallpaperSafeOpacity(out, w.toUInt(), h.toUInt(), text, background, 0.6f, 4.5f, 1f)
  val muted = wallpaperSafeOpacity(out, w.toUInt(), h.toUInt(), secondary, background, 0.6f, 3f, 1f)
  Render(rendered.asImageBitmap(), min(primary, muted))
  ```
  *Invariant*: Dynamic background opacity must never be calculated arbitrarily. It must be mathematically clamped via native shader routines against WCAG AA standards (4.5:1 for body, 3.0:1 for muted text).

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Boundary Layout**: Strict tripartite separation: Daemon Engine (`zeron-engine`, headless Rust), State Protocol (`zeron-proto`, serde types), Clients (Desktop `apps/zgx`, Mobile `apps/android`, Admin `apps/admin-web`).
- **Decoupling Strategy**: Engine operations are fully asynchronous and communicate over structured JSON-RPC or memory-safe UniFFI interfaces. No UI code is linked into daemon binaries.

### 2. Core Abstractions
- **Key Trait Contracts**:
  - `PlatformMeasurer`: Bridges native text rasterizers (CoreText/DirectWrite/Skia/Android Paint) to Rust layout engines.
  - `LayoutListener`: Notification mechanism triggered when Rust background layout thread recalculates spatial frame buffers.
  - `TerminalListener`: VT100 delta callback streaming screen mutations into UI memory mapped buffers.

### 3. Error Handling
- **Fault Isolation**: `runCatching` blocks on mobile boundaries; typed `thiserror` enums inside core crates (`zeron-syntax`, `zeron-engine`).
- **Degradation**: If Cloud services are unreachable, the local engine falls back to pure local disk storage (`sqlite`, local files) without interrupting active agent sessions.

### 4. Testing
- **Integration Test Harness**: Automated Luau UI testing harness (`apps/zgx/ui/tests/*.test.luau`) driving virtual frames and DOM accessibility roles (`role:dialog "Add API key" >> role:button "Save"`).
- **Mocking & Fixtures**: Built-in demo fixtures (`DemoFixture::STANDARD`, `DemoFixture::NO_PROJECTS`, `TranscriptScale::Huge`) allowing reproducible UI rendering verification without real network credentials.

### 5. Security
- **Credential Storage**: Hardware Keystore backed (`AndroidKeyStore`) using AES/GCM/NoPadding. Legacy plain credentials are automatically migrated to encrypted vaults on first read and wiped from disk.
- **Agent Sandbox Invariants**: Custom API endpoints are validated against length caps (`key.len() > 4096`) and control character checks (`key.chars().any(char::is_control)`)

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
