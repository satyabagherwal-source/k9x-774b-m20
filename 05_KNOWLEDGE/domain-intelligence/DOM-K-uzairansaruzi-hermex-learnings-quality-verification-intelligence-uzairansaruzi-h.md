# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: uzairansaruzi-hermex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi-hermex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:13:55.513Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-uzairansaruzi-hermex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi-hermex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:13:55.513Z`  
> **Learning ID**: `LEARN-EVO-uzairansaruzi-hermex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence), L (Deployment & Operations Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from uzairansaruzi-hermex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/uzairansaruzi-hermex-learnings.md`  
> **Source**: github ([https://github.com/uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex))  
> **Source Version**: `c6ffcabd`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-05T08:13:15.326Z  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): uzairansaruzi/hermex

---

## 1. Executive Forensic Architecture & System Mechanics

`uzairansaruzi/hermex` is an operator-grade, zero-third-party-UI native iOS/iPadOS client (Swift 6 / SwiftUI) engineered to control and steer self-hosted autonomous AI agents (`hermes-agent`). The system interfaces over secure WebSockets (`HermesGateway`, JSON-RPC frames, replay epochs) and REST endpoints to manage non-deterministic LLM execution turns, tool invocations (terminal commands, file diffs, browser operations, MCP tools), Git workspaces, and background cron tasks.

```
                      ┌────────────────────────────────────────────────────────┐
                      │              Apple OS Platform Services                │
                      │  ActivityKit (Live Activities) │ PushKit / APNs Relays │
                      └──────────────────────────┬─────────────────────────────┘
                                                 │
                                                 ▼
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│                                   Hermex Mobile Client                                    │
│                                                                                           │
│  ┌───────────────────────┐   ┌───────────────────────────┐   ┌─────────────────────────┐  │
│  │   UI & Interaction    │   │      Session Engine       │   │    Autonomous Kanban    │  │
│  │ ───────────────────── │   │ ───────────────────────── │   │ ─────────────────────── │  │
│  │ • MarkdownRenderer    │   │ • HermesConversation      │   │ • Board State Reconcil. │  │
│  │   (Segmented Math)    │◄──┤ • SessionNavigationState  │◄──┤ • Three-Phase Mutation  │  │
│  │ • ComposerChipRenderer│   │ • RatingPromptPolicy      │   │   (Submitting, Check,   │  │
│  │   (CoreGraphics/Text) │   │ • Turn Reducer            │   │    Reconcile)           │  │
│  └───────────────────────┘   └─────────────┬─────────────┘   └────────────┬────────────┘  │
│                                            │                              │               │
│                                            ▼                              ▼               │
│                              ┌───────────────────────────┐                │               │
│                              │   HermesGateway Router    │                │               │
│                              │ ───────────────────────── │                │               │
│                              │ • CheckedContinuation Map │◄───────────────┘               │
│                              │ • Granular Deadline Matrix│                                │
│                              │ • Heartbeat / Epoch Guard │                                │
│                              └─────────────┬─────────────┘                                │
└────────────────────────────────────────────┼──────────────────────────────────────────────┘
                                             │ JSON-RPC over TLS / WSS
                                             ▼
┌───────────────────────────────────────────────────────────────────────────────────────────┐
│                           Self-Hosted Hermes Agent Server Host                            │
│  ┌─────────────────────────┐  ┌───────────────────────────┐  ┌─────────────────────────┐  │
│  │     Tool Execution      │  │     Session Replay        │  │     Agent Dispatcher    │  │
│  │ ─────────────────────── │  │ ───────────────────────── │  │ ─────────────────────── │  │
│  │ • Docker / Worktrees    │  │ • Assistant Tool Buffer   │  │ • Multi-worker Cron     │  │
│  │ • Bash Terminal Backend │  │ • Incremental JSON Frames │  │ • Token Budget Controls │  │
│  └─────────────────────────┘  └───────────────────────────┘  └─────────────────────────┘  │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

### Critical Subsystem Boundaries & Invariants
1. **Network Layer (`HermesGateway`)**: Governed by `@MainActor`. Manages persistent WebSockets (`BotSocket`), generational socket lifetimes (`owner == generation`), and Local RPC dispatch. Every RPC call is bound to a generational ticket and monitored by localized cancellation handlers.
2. **State Management & Projection (`HermesTranscriptProjection`, `KanbanCardDetailState`)**: Uses Swift Observation (`@Observable`). Avoids optimistic UI mutation when failure outcomes cannot be proven or rolled back; mutations pass through a tripartite state lifecycle: `saving` $\rightarrow$ `checkingResult` $\rightarrow$ `outcomeUncertain` / `succeeded`.
3. **Sub-Pixel Text Rendering (`ComposerChipRenderer`)**: Rejects standard dynamic SwiftUI view hierarchies for inline tokens; utilizes programmatic `NSTextAttachment` instances backed by an `NSCache<CacheKey, UIImage>` and offscreen `UIGraphicsImageRenderer` passes to avoid layout thrashing within text editors.
4. **Agent Push Lifecycle (`AgentLiveActivityManager`)**: Synchronizes APNs push tokens and ActivityKit tokens with ephemeral server turns. Preserves live activity state across process suspension while enforcing deterministic memory eviction of push identities when turns complete without active OS display handles.

---

## 2. Net-New Universal Engineering Rules

### 1. Three-Phase Optimistic Mutation with Ambiguity Quarantine
**RULE**:
When dispatching network mutations to an agent backend that supports multi-master or autonomous side-effects, the client MUST NOT assume network failure implies operation failure. The client MUST transition into an intermediate validation phase (`checkingResult`) and, if unresolved, quarantine the entity state as `outcomeUncertain` until confirmed by authoritative server entity ID reconciliation. The client MUST NEVER clear input drafts or mark state as failed while the operation is ambiguous.

**WHY**:
Network interruptions, socket dropped frames, or HTTP 408/504 timeouts frequently occur *after* the agent host has committed the database transaction or initiated an autonomous agent run. If the mobile client treats dropped sockets as fatal `.failed` errors and allows retry, duplicate agent workers spawn, exhausting token budgets and polluting Git history.

**WHEN TO APPLY**:
Apply to any client-server system communicating with asynchronous workers, background queue dispatchers, financial transactions, or LLM agent tool triggers over unstable network transports (e.g., mobile cellular connections).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified implementation from KanbanCardDetailState.swift
enum SubmissionState: Equatable {
    case idle
    case submitting
    case checkingResult
    case succeeded
    case failed
    case outcomeUncertain

    var isInFlight: Bool { self == .submitting || self == .checkingResult }
}

@MainActor
func submitComment(draftBody: String, client: any KanbanDataClient) async {
    guard !draftBody.isEmpty, !submissionState.isInFlight else { return }
    
    let mutationID = UUID()
    self.activeMutationID = mutationID
    self.submissionState = .submitting
    let attempt = PendingCommentAttempt(body: draftBody, baseline: self.comments)
    
    do {
        let response = try await client.addComment(draftBody)
        guard activeMutationID == mutationID, !Task.isCancelled else { return }
        
        if response.ok {
            self.draft = ""
            self.submissionState = .succeeded
            self.activeMutationID = nil
            await self.fetchAuthoritativeDetail()
        } else {
            self.submissionState = .checkingResult
            await self.reconcileAmbiguousAttempt(attempt, mutationID: mutationID)
        }
    } catch {
        guard activeMutationID == mutationID, !Task.isCancelled else { return }
        if isDefinitiveRefusal(error) { // e.g. 401 Unauthorized, 403 Forbidden, 400 Bad Request
            self.submissionState = .failed
            self.activeMutationID = nil
        } else {
            // Network loss, socket tear, timeout: MUST NOT mark failed or clear draft
            self.submissionState = .checkingResult
            await self.reconcileAmbiguousAttempt(attempt, mutationID: mutationID)
        }
    }
}

private func reconcileAmbiguousAttempt(_ attempt: PendingCommentAttempt, mutationID: UUID) async {
    do {
        let latest = try await client.fetchCardDetail()
        guard activeMutationID == mutationID else { return }
        if attempt.appears(in: latest.comments) {
            self.draft = ""
            self.submissionState = .succeeded
        } else {
            self.submissionState = .outcomeUncertain // Forces manual review; prevents auto-retry duplicate
        }
    } catch {
        guard activeMutationID == mutationID else { return }
        self.submissionState = .outcomeUncertain
    }
    self.activeMutationID = nil
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Blindly marking error as failed and letting user retry
do {
    try await client.addComment(draft)
    self.draft = ""
} catch {
    // VIOLATION: If the packet reached the server, retry causes double submission.
    // Swallowing or failing without server reconciliation produces phantom mutations.
    self.errorMessage = "Failed to post comment"
    self.isSubmitting = false
}
```

**VERIFICATION METHOD**:
Inject artificial packet drops (HTTP 504 / TCP RST) immediately after receipt of the upstream request in integration test harness. Assert that `submissionState == .outcomeUncertain`, the draft text remains intact in the UI input, and no second POST request is fired automatically.

---

### 2. Guarded Actor Continuation with Hard Timeout Boundaries
**RULE**:
In asynchronous testing harnesses and production async bridge primitives, every continuation (`CheckedContinuation` / `UnsafeContinuation`) MUST be bounded by an absolute hardware/clock starvation deadline and MUST NOT rely on implicit callback arrival. Fixture synchronizers MUST wrap continuations in an expectation or multi-path race that resumes exactly once with a concrete timeout error upon deadline expiration.

**WHY**:
Unbounded continuations inside test suites or production event loops freeze the executing actor thread indefinitely if the expected signal is dropped due to race conditions or silent actor cancellation. In CI environments, this results in jobs hanging until the runner times out (e.g., 6 hours), yielding zero diagnostic traces as to which test held the lock.

**WHEN TO APPLY**:
Every test fixture synchronization primitive (mock WebSocket sockets, draft storage sweeps, multi-actor coordinator handoffs) and any Swift Concurrency production bridge that converts delegate patterns into `async/await`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Derived from HermesMobileTests/TestWaits.swift and ChatDraftStoreTests.swift
import XCTest

actor BoundedContinuationSignal {
    private let expectation: XCTestExpectation
    private var isResumed = false
    
    init(description: String) {
        self.expectation = XCTestExpectation(description: description)
        self.expectation.assertForOverFulfill = true
    }
    
    func signal() {
        guard !isResumed else { return }
        isResumed = true
        expectation.fulfill()
    }
    
    func wait(timeout: TimeInterval = 30.0, file: StaticString = #filePath, line: UInt = #line) async {
        let result = await XCTWaiter.fulfillment(of: [expectation], timeout: timeout)
        if result != .completed {
            XCTFail("Continuation deadline exceeded (\(timeout)s) waiting for: \(expectation.description)", file: file, line: line)
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Unbounded manual checked continuation in test fixture
final class FixtureSpy {
    var waiter: CheckedContinuation<Void, Never>?
    
    func waitForSignal() async {
        // VIOLATION: If trigger() never executes due to upstream exception,
        // this continuation hangs the entire test runner process without a timeout error.
        await withCheckedContinuation { continuation in
            self.waiter = continuation
        }
    }
    
    func trigger() {
        waiter?.resume()
        waiter = nil
    }
}
```

**VERIFICATION METHOD**:
Execute test suites under synthetic deadlocks where `signal()` is intentionally never fired. Verify that the test runner asserts with `XCTFail` at precisely the timeout threshold (e.g., 30s) and identifies the failed expectation by name.

---

### 3. Identity-Coupled ActivityKit Push Registration Eviction
**RULE**:
When an iOS application tracks ephemeral background tasks via ActivityKit and APNs push channels, the client MUST register push identities with a unique session-turn tuple and MUST explicitly release (`forget`) the push identity when the turn completes without an active OS-managed `Activity<Attributes>` instance. 

**WHY**:
If a user runs an agent turn with Live Activities disabled at the OS level or if the system rejects activity creation, the internal dictionary mapping push session IDs to attributes remains populated. On subsequent turns, the client sends outdated or mismatched push keys to the agent push relay, causing remote wakeups to route to dead session contexts or leak notifications across distinct chat lineages.

**WHEN TO APPLY**:
Any iOS client integrating ActivityKit push tokens (`Activity<Attributes>.pushTokenUpdates`) and background push notification keys mapped across sequential tasks.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Derived from HermesMobile/LiveActivities/AgentLiveActivityManager.swift
final class LiveActivityPushOrchestrator {
    private var activity: Activity<AgentRunActivityAttributes>?
    private var drivenPushIdentity: LiveActivityPushKeys.Identity?
    private let pushKeys: LiveActivityPushKeys
    
    func endSession(status: TurnStatus) {
        let endingActivity = activity
        self.activity = nil
        
        // Invariant: If no OS activity was active, release the push key immediately.
        // If an OS activity was active, release occurs post dismissal acknowledgment.
        if endingActivity == nil {
            releasePushKey(drivenPushIdentity)
        }
        
        Task { [weak self, endingActivity] in
            await self?.terminateOSActivity(endingActivity)
        }
    }
    
    private func releasePushKey(_ identity: LiveActivityPushKeys.Identity?) {
        guard let identity else { return }
        // Verify identity is not owned by another concurrent live OS activity
        let isClaimedByActiveOSActivity = Activity<AgentRunActivityAttributes>.activities.contains {
            $0.activityState != .ended && $0.activityState != .dismissed &&
            LiveActivityPushKeys.Identity(of: $0.attributes) == identity
        }
        guard !isClaimedByActiveOSActivity else { return }
        pushKeys.forget(identity)
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Forgetting push keys only inside OS Activity completion handlers
func endSession() {
    if let activity = self.activity {
        Task {
            await activity.end(nil, dismissalPolicy: .immediate)
            pushKeys.forget(identity)
        }
    }
    self.activity = nil
    // VIOLATION: If self.activity was nil (user disabled Live Activities), 
    // the push key is NEVER evicted from UserDefaults/Keychain, corrupting future turns.
}
```

**VERIFICATION METHOD**:
Simulate an agent turn with ActivityKit permissions denied. Execute `startSession()`, mutate push session keys via `movePushSession()`, call `endSession()`, and assert via `UserDefaults` inspection that `pushKeys.pushTarget(for:)` returns `nil`.

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Unbounded Fixture Continuations and Flaky Deadlines in CI (BUG-HERMEX-01)
- **Context**: Subsystem: Networking / Test Infrastructure (`HermesGateway.swift`, `ChatDraftStoreTests.swift`, `.github/workflows/pr-ci.yml`).
- **What Was Expected**: CI test suites run deterministically in parallel on macOS GitHub runners, failing fast with descriptive assert failures if an async operation drops a frame.
- **What Actually Happened**: CI test runs hung silently or flaked under high CPU contention. Tests in `ChatDraftStoreTests`, `ManualAsyncDelay`, and `BotAvatarLibraryTests` used unbounded `withCheckedContinuation` instances. A dropped socket frame or slow actor dispatch caused the worker to freeze until CI runner timeout. Furthermore, `HermesChatTurnTests.testAnUnansweredCompletionFailsOnlyItself` failed because an aggressive global 50ms RPC deadline caused unrelated background handshakes to time out prematurely.
- **Evidence in Repo**: Commit `b3335474`. Modified `HermesGateway.swift`, `BotTestFixtures.swift`, `ChatDraftStoreTests.swift`, and `.github/workflows/pr-ci.yml`.
- **Root Cause**:
  1. Test fixture mocks stored bare `CheckedContinuation<Void, Never>` references without cancellation or starvation boundaries.
  2. The network mock layer applied a single uniform deadline across all RPC calls; setting a 50ms deadline to test completion path failure inadvertently failed the preceding `session.info` setup calls.
  3. CI workflow lacked per-test execution time caps, masking individual hangs behind general job timeouts.
- **Remediation Code Diff**:
```swift
// HermesMobile/Networking/Hermes/HermesGateway.swift
@@ -4,6 +4,7 @@
 @MainActor final class HermesGateway {
     struct Options {
         var rpcDeadline: Duration = .seconds(30)
+        var callDeadline: ((HermesCall) -> Duration?)?
         var heartbeatInterval: Duration = .seconds(15)
@@ -157,7 +158,7 @@
         let timesOutLocally = call.timesOutLocally, cancellationSafe = call.isCancellationSafe
-        let rejection = call.rejection, rpcDeadline = call.deadline(options.rpcDeadline), method = call.method
+        let rejection = call.rejection, rpcDeadline = options.callDeadline?(call) ?? call.deadline(options.rpcDeadline), method = call.method
```
```yaml
# .github/workflows/pr-ci.yml
+      TEST_ALLOWANCE_SECONDS: 180
...
+            -test-timeouts-enabled YES \
+            -default-test-execution-time-allowance "${TEST_ALLOWANCE_SECONDS}" \
```
- **Lesson**: Test mock continuations must be treated as production synchronization primitives; always wrap waits in timeout-bounded expectations. Never set global RPC deadlines in test fixtures when asserting the failure of a specific downstream call.

---

### Incident 2: Leaked Push Identity on Turn Termination Without ActivityKit Instance (BUG-HERMEX-02)
- **Context**: Subsystem: Push Notification / Live Activity Engine (`AgentLiveActivityManager.swift`, `LiveActivityTests.swift`).
- **What Was Expected**: Ending an agent turn clears all associated push notification registration keys from persistent storage so subsequent turns do not cross-talk.
- **What Actually Happened**: When Live Activities were disabled in iOS Settings or when the OS declined activity allocation, ending or superseding an agent turn failed to evict the push identity from `LiveActivityPushKeys`. The key persisted indefinitely in `UserDefaults`.
- **Evidence in Repo**: Commit `0fe0a600`. Issue #1191.
- **Root Cause**: The cleanup routine for push keys was coupled to the lifecycle teardown of `Activity<AgentRunActivityAttributes>`. If `self.activity` was `nil` during the turn, the termination handler never executed the eviction logic.
- **Remediation Code Diff**:
```swift
// HermesMobile/LiveActivities/AgentLiveActivityManager.swift
+    private func releasePushKey(_ identity: LiveActivityPushKeys.Identity?) {
+        guard let identity, currentState?.isFinal != false || drivenPushIdentity != identity,
+              !Activity<AgentRunActivityAttributes>.activities.contains(where: {
+                  $0.activityState != .ended && $0.activityState != .dismissed
+                      && LiveActivityPushKeys.Identity(of: $0.attributes) == identity
+              }) else { return }
+        pushKeys.forget(identity)
+    }
@@ -246,6 +255,7 @@
+        let replacedPushIdentity = activity == nil ? drivenPushIdentity : nil
         activity = nil
         pushTokenTask?.cancel()
@@ -259,6 +269,7 @@
         drivenPushSessionID = pushSessionID ?? bot?.pushSessionID
+        releasePushKey(replacedPushIdentity)
         rememberPushKey()
@@ -444,6 +455,7 @@
         activity = nil
+        if endingActivity == nil { releasePushKey(drivenPushIdentity) }
```
- **Lesson**: State persistence must decouple the lifecycle of internal domain identities from the presence of external platform UI handles (e.g., ActivityKit, WindowGroup).

---

### Incident 3: Stale Offer Inversion Post-Plugin Update (BUG-HERMEX-03)
- **Context**: Subsystem: Host Extension / Screen Feature (`HermesMobile/Features/Screen`, Issue #1852, ADR 0128).
- **What Was Expected**: After completing an in-app update of the `hermex-screen` server plugin, the UI prompts "Restart Hermes to finish" and suppresses subsequent update prompts until a restart occurs.
- **What Actually Happened**: Tapping "Check Again" or navigating away and back to the Screen view re-queried the server. Because the server daemon had not restarted, its in-memory route still reported the old `plugin_version`. The client misinterpreted this as a need to update again, offering the exact same commit and reinstalling in a redundant loop.
- **Evidence in Repo**: Closed Bug Issue #1852.
- **Root Cause**: The client checked version eligibility solely against the running server process's reported memory state (`loaded_version`) rather than comparing the file-system installed commit hash (`plugins.list`) against the active memory version.
- **Remediation Pattern**:
Introduce a dual-state comparison guard:
```swift
// Architectural remediation invariant
let isRestartPending = installedVersion > loadedVersion
if isRestartPending {
    displayState = .restartRequired(version: installedVersion)
    suppressUpdatePrompts = true
} else if availableRemoteVersion > installedVersion {
    displayState = .updateAvailable(version: availableRemoteVersion)
}
```
- **Lesson**: Client-side deployment flows targeting long-running daemon servers must account for the dual-state gap: disk-installed state vs. in-memory loaded state.

---

### Incident 4: Reopening Mid-Turn Chat Masks In-Flight Tool Execution (BUG-HERMEX-04)
- **Context**: Subsystem: Streaming Projection Engine (`HermesTranscriptProjection.swift`, Issue #1834, #1827).
- **What Was Expected**: Reopening an active chat while an agent tool (e.g., `bash -c "sleep 30"`) is running displays the tool card in an active/spinner state until completion.
- **What Actually Happened**: The tool card disappeared completely upon chat reopen. The transcript appeared idle for 30 seconds, then popped the tool card directly into a completed state.
- **Evidence in Repo**: Closed Bug Issue #1834.
- **Root Cause**: The agent host writes the assistant row containing `tool_calls` to storage *before* tool dispatch, but only creates the `tool` response row *after* execution terminates. When the client rebuilt the transcript (`replayWasReset` / `needsRebuild`), it projected cards strictly from `tool` rows. The active `liveToolCalls` cache was cleared on rebuild, and the original `tool.start` WebSocket frame was lost outside the replay window.
- **Remediation Pattern**:
During transcript reconstruction from storage rows:
```swift
// Inspect assistant row for unanswered tool calls
for toolCall in assistantRow.toolCalls {
    if !transcriptRows.contains(where: { $0.toolCallID == toolCall.id }) {
        // Unanswered saved tool call: project as running live card
        liveToolCards[toolCall.id] = ToolCardState(
            id: toolCall.id, 
            status: .running, 
            name: toolCall.functionName
        )
    }
}
// When tool.complete arrives via wire, match tool_id and resolve the existing card
```
- **Lesson**: Transcript projection engines must never derive live tool activity solely from ephemeral wire events. Unanswered intent records in persistent storage must be projected as active state upon session attach.

---

### Incident 5: Redundant Helper Copy & Explanatory UI Bloat (BUG-HERMEX-05)
- **Context**: Subsystem: Agent Persona & Design System (`AGENTS.md`, `.coderabbit.yaml`, Commit `ce745434`).
- **What Was Expected**: The mobile UI maintains an "operator-grade, dense, calm" aesthetic with minimal noise.
- **What Actually Happened**: Coding agents and automated PR reviews repeatedly added redundant explanatory copy (e.g., section footers explaining standard toggle behavior, "Nothing has changed" reassurance text, scope caveats like "on this iPhone").
- **Evidence in Repo**: Commit `ce745434`, PR #1851.
- **Root Cause**: AI coding agents default to verbose patronizing helper text unless bounded by explicit negative architectural rules and linter traps.
- **Remediation Code Diff**:
```markdown
# AGENTS.md
+- Default to no helper copy. Do not add section footers (`appFooter`), `SettingsLabel(note:)`, inline `.caption`/`.footnote` explanations, or `ContentUnavailableView` descriptions that restate a label, explain obvious controls, state scope caveats ("on this iPhone", "for every paired iPhone", "reported by the server"), or add reassurance ("Nothing is changed", "Hermex reconnects when it's back"). Add explanatory copy only for non-obvious consequences a user could get burned by (data loss, privacy limits, billing, or a broken/blocked state).
```
```yaml
# .coderabbit.yaml
+  path_instructions:
+    - path: "HermesMobile/**/*.swift"
+      instructions: >-
+        Flag newly added UI helper copy (section footers, SettingsLabel notes,
+        inline captions/footnotes, empty-state descriptions, or reassurance
+        sentences) that restates an adjacent control, explains obvious behavior...
```
- **Lesson**: User experience invariants must be codified as programmatic constraints and lint rules for AI agents directly in repository instruction trees.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
- **Deep Immutability in Cache Keys**: In `ComposerChipRenderer.swift`, `CacheKey` overrides `hash` and `isEqual` using a composite array of boxed `NSObject` primitives (`NSString`, `NSNumber`). 
  ```swift
  // PRECISE KEY HASHING INVARIANT
  override var hash: Int {
      var hasher = Hasher()
      for value in values { hasher.combine(value.hash) }
      return hasher.finalize()
  }
  ```
  Every parameter influencing drawing (scale, RTL/LTR layout direction, trait contrast, font point size, icon enum case) is included. Failing to include `isRightToLeft` or `displayScale` in the cache key produces pixelated rendering or mirrored truncation when the device alternates between LTR and RTL or shifts across Retina density displays.
- **Explicit String Normalization over Implicit Falsy Conversion**: Swift lacks JavaScript's `0 == false` or Python's empty string falsiness. However, optional strings introduce subtle traps:
  ```swift
  // INVARIANT: Do not test `string?.isEmpty == false`
  // An optional string with only spaces passes `.isEmpty == false` but fails semantic validation.
  private static func normalized(_ sessionID: String?) -> String? {
      guard let sessionID else { return nil }
      let trimmed = sessionID.trimmingCharacters(in: .whitespacesAndNewlines)
      return trimmed.isEmpty ? nil : trimmed
  }
  ```
  Every entity ID (`cardID`, `boardSlug`, `sessionID`) passes through `normalized(_:)` before inclusion in hashes or navigation route transitions.

### 2. Infinite Loop & Recursion Guards
- **Finite Phase State Machine in Facial Animation Loop**: In `SessionListCardState.swift`, `SessionListCardGreeting.play` drives an infinite eye-blink animation for an mascot character.
  ```swift
  // TERMINATION & COOPERATIVE CANCELLATION PROOF
  var pause = Duration.milliseconds(3500)
  while !Task.isCancelled {
      for gesture in gestures {
          try await wait(pause)
          try Task.checkCancellation() // Hard check prevents microtask starvation
          display(gesture.phase)
          try await wait(gesture.hold)
          try Task.checkCancellation()
          display(.neutral)
          pause = .milliseconds(3500) - gesture.hold // Exact delta prevents phase drift
      }
  }
  ```
  Notice the invariant: `try Task.checkCancellation()` is evaluated before and after *every* display phase mutation. If the owning SwiftUI view dismisses, the loop unrolls instantly and does not hold an async frame.
- **Model Picker Search Unrolling**: In `ComposerModelPickerSectionExpansionState.swift`, search query transitions mutate expansion sets safely without recursive hierarchy crawling:
  ```swift
  mutating func updateSearchText(_ searchText: String) {
      let query = searchText.trimmingCharacters(in: .whitespacesAndNewlines)
      guard query != searchQuery else { return } // Guard avoids set reallocation
      searchQuery = query
      collapsedSearchGroupIDs.removeAll() // State reset invariant on filter change
  }
  ```

### 3. UI & UX Micro-Mechanics
- **TextKit 2 / NSTextAttachment Baseline Alignment**: Inline chips in text editors (`ComposerChipAttachment`) cause layout reflow and jitter if baseline offsets are unanchored.
  ```swift
  // ComposerChipRendering.swift
  bounds = CGRect(origin: CGPoint(x: 0, y: baselineOffset), size: image.size)
  ```
  The chip height is calculated strictly from font line heights:
  ```swift
  let labelFont = UIFont.app(size: max(12, editorFont.pointSize - 2), weight: .medium)
  let height = ceil(labelFont.lineHeight + 6)
  let scale = height / 24
  ```
  By deriving `cornerRadius` (`7 * scale`), `iconSize` (`round(14 * scale)`), and `horizontalPadding` (`9 * scale`) from the font line height ratio, Hermex renders inline tokens into `UITextView` without causing line-height clipping or cursor stutter.
- **Streaming Markdown Equatable Boundary**: In `MarkdownRenderer.swift`, streaming LLM tokens trigger re-renders on every character. To prevent the entire conversation view hierarchy from recalculating, the view splits chunks:
  ```swift
  // MarkdownRenderer.swift: Decoupled Streaming Chunk Barrier
  private struct StreamingMarkdownDisplayedContentView: View, Equatable {
      let content: String
      static func == (lhs: Self, rhs: Self) -> Bool {
          lhs.content == rhs.content
      }
  }
  ```
  The streaming renderer yields to the cooperative thread pool via `await Task.yield()` before propagating text updates into SwiftUI's rendering pipeline.

### 4. Backend Concurrency & Memory Safety
- **Generational Socket Eviction & ABA Guarding**: In `HermesGateway.swift`:
  ```swift
  guard owner == generation, !Task.isCancelled, maySend(consumer) else { 
      throw BotFailure.stale 
  }
  ```
  If a network blip causes a reconnect, `generation` increments. In-flight tasks from the prior socket generation throw `BotFailure.stale` upon awaiting continuation, preventing stale replies from corrupting the new session.
- **Weak Coordinator Registry with Purge Invariants**: In `RatingPromptState.swift`, `streamOwners` holds weak references to active coordinators to verify if an agent stream is running:
  ```swift
  private struct StreamOwner {
      weak var coordinator: (any ChatTurnCoordinating)?
      let server: URL
  }
  func register(_ coordinator: any ChatTurnCoordinating, server: URL) {
      streamOwners.removeAll { $0.coordinator == nil } // Invariant: Purge dead references on mutation
      streamOwners.append(StreamOwner(coordinator: coordinator, server: server))
  }
  ```
  This eliminates unbounded memory leaks without requiring manual de-registration calls in coordinator `deinit`.

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Off-by-One Array Boundary Guard in Keyboard Shortcuts**:
  ```swift
  // SessionNavigationState.swift
  static func chat<Row>(atPosition position: Int, in chats: [Row]) -> Row? {
      chats.indices.contains(position - 1) ? chats[position - 1] : nil
  }
  ```
  Explicitly uses `chats.indices.contains(position - 1)` rather than `position - 1 < chats.count`, protecting against negative position values (e.g., `position = 0` yielding `-1`).
- **Circular Modulo Wrap-Around Guard**:
  ```swift
  // SessionNavigationState.swift: Safe bidirectional navigation
  return chats[((selectedIndex + offset) % count + count) % count]
  ```
  Adding `+ count` prior to the outer modulo ensures that negative offsets (navigating backward via keyboard shortcut) never produce a negative array index crash in Swift.

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
- **Boundary Layout**: Strict isolation between Transport (`HermesGateway`), State Coordination (`Hermes

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
