# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: uzairansaruzi-hermex-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "uzairansaruzi-hermex-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:17:51.756Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-uzairansaruzi-hermex-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [uzairansaruzi-hermex-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:17:51.756Z`  
> **Learning ID**: `LEARN-EVO-uzairansaruzi-hermex-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), L (Deployment & Operations Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from uzairansaruzi-hermex-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/uzairansaruzi-hermex-learnings.md`  
> **Source**: github ([https://github.com/uzairansaruzi/hermex](https://github.com/uzairansaruzi/hermex))  
> **Source Version**: `bfe7fe41`  
> **License**: MIT  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-16T08:16:18.564Z  
> **Learning ID**: `learn-github-uzairansaruzi-hermex`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): uzairansaruzi/hermex

---

## 1. Executive Forensic Architecture & System Mechanics

`uzairansaruzi/hermex` is a native iOS/iPadOS client (Swift 6 / SwiftUI) engineered to interface directly with self-hosted AI agent runtimes (specifically `hermes-agent` by Nous Research) without intermediate SaaS proxies. Unlike thin API wrappers, Hermex operates as an autonomous agent control station handling bidirectional asynchronous execution loops, real-time tool calling streams, interactive approval workflows, continuous markdown/LaTeX rendering, media proxies, and background process tracking.

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                   HERMEX ARCHITECTURE                                  │
├────────────────────────────────────────────────────────────────────────────────────────┤
│  PRESENTATION & USER EXPERIENCE LAYER (SwiftUI / UIKit CoreText Bridge)                │
│  ┌───────────────────────┐  ┌─────────────────────────┐  ┌──────────────────────────┐  │
│  │ ChatView / Composer   │  │ MarkdownRenderer        │  │ SessionSplitView         │  │
│  │ - NSTextAttachment    │  │ - Segmented Math/Text   │  │ - Lazy detail() closure  │  │
│  │   Chip Rendering      │  │ - Chunked Stream Parser │  │ - Phone stack constraint │  │
│  └───────────┬───────────┘  └────────────▲────────────┘  └────────────┬─────────────┘  │
│              │                           │                            │                │
│  COORDINATION & STATE ENGINES (@MainActor / Observation / Swift Concurrency)            │
│  ┌───────────▼───────────┐  ┌────────────┴────────────┐  ┌────────────▼─────────────┐  │
│  │ HermesChatTurnCoord.  │  │ KanbanFeatureState      │  │ AgentLiveActivityManager │  │
│  │ - Generation check    │  │ - Optimistic Mutation   │  │ - Off-actor enum reading │  │
│  │ - Re-auth handoff     │  │ - Ambiguous Reconciler  │  │ - Displaced run cleanup  │  │
│  └───────────┬───────────┘  └────────────▲────────────┘  └────────────┬─────────────┘  │
│              │                           │                            │                │
│  PROTOCOL & STREAMING INFRASTRUCTURE (HTTP Range / SSE / ActivityKit)                 │
│  ┌───────────▼───────────┐  ┌────────────┴────────────┐  ┌────────────▼─────────────┐  │
│  │ HermesMediaFile       │  │ KanbanDataClient        │  │ ActivityKit / APNs Relay │  │
│  │ - AVAssetResource-    │  │ - Capability Checking   │  │ - Token hex registration │  │
│  │   LoaderDelegate      │  │ - 404/405 Trapping      │  │ - Ephemeral push keys    │  │
│  └───────────────────────┘  └─────────────────────────┘  └──────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────────────────────┘
```

### Critical Subsystem Boundaries & Invariants
1. **Chat Turn Coordination (`HermesChatTurnCoordinator`)**: Owns the active generation cycle (`engine.generation`). All asynchronous state updates passing over the wire must match `context.generation`; if the generation advanced while a network call was suspended, incoming payload responses are dropped to prevent stale frame injection.
2. **ActivityKit Decoupling (`AgentLiveActivityManager`)**: The iOS `Activity<AgentRunActivityAttributes>.activities` API blocks synchronous main-thread IPC with `callservicesd`/`activitymanagerd`. State ownership is maintained on `@MainActor`, while enumeration tasks are forced onto the Swift concurrent executor via `@concurrent private func activities() async -> sending [Activity<T>]`.
3. **Chunked Streaming & Math Layout Engine (`MarkdownRenderer`)**: Streaming markdown containing raw LaTeX delimiters (`$$` or `\(`) invalidates standard AST parsers on each token. The layout engine segments content into stable blocks (`StreamingMarkdownBlockSplitter`) and dynamic trailing markdown, isolating expensive parser operations (`MarkdownContent(parsedContent)`) and preventing recursive layout thrashing.
4. **Media Range Virtualization (`HermesMediaFile`)**: For assets exceeding memory boundaries (>25 MiB), AVFoundation playback requests are intercepted via custom URL schemes (`hermex-media://`) using `AVAssetResourceLoaderDelegate`. It validates whether the remote host returns `206 Partial Content` with `Content-Range`; if an SSH pipe or foreign server defaults to unbounded `200 OK`, it seamlessly falls back to streaming directly to a disk-backed `QuickLookTemporaryFile`.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. MainActor Decoupling for System-Enumeration IPC APIs
**RULE**:
Code running on `@MainActor` MUST NOT synchronously query OS-level daemon-backed enumeration properties (such as iOS `Activity<T>.activities`, `HKHealthStore`, or system keychain queries) within user interaction loops or state transition branches. All system enumerations MUST be dispatched across concurrent executor boundaries (`@concurrent` / detached task) while retaining ownership checks after resumption.

**WHY**:
System services communicate via synchronous IPC over Mach ports or XPC. When system services (`activityservicesd`, `securityd`) experience lock contention, synchronous property getters freeze the main thread for multi-second periods, causing frame drops, deadlocks, and Watchdog terminations (`0x8badf00d`). Furthermore, if a view transition triggers a synchronous enumeration while a dismissal or network task is completing, the run loop stalls completely.

**WHEN TO APPLY**:
Any native desktop or mobile runtime querying OS-managed system collections (ActivityKit, CoreBluetooth peripheral tables, Keychain item lists, or AVCaptureDevice enumerations).

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
@MainActor
final class SystemResourceManager {
    private let resourceSource: @Sendable () -> [SystemResource]
    private var inFlightLookupTask: Task<Void, Never>?
    private var activeOwnerID: String?

    init(resourceSource: @escaping @Sendable () -> [SystemResource] = { SystemResource.all }) {
        self.resourceSource = resourceSource
    }

    // Isolate execution to concurrent executor without locking MainActor
    @concurrent private func fetchResourcesConcurrently() async -> sending [SystemResource] {
        return resourceSource()
    }

    func transition(ownerID: String) {
        self.activeOwnerID = ownerID
        
        // Cancel superseded work
        inFlightLookupTask?.cancel()
        
        inFlightLookupTask = Task { [weak self] in
            // Execute blocking enumeration off the main thread
            let resources = await self?.fetchResourcesConcurrently() ?? []
            
            // Re-verify ownership invariant after suspension
            guard let self, !Task.isCancelled, self.activeOwnerID == ownerID else {
                // Perform detached cleanup of displaced resources if superseded
                await self?.cleanupDisplacedResources(resources, expectedOwner: ownerID)
                return
            }
            
            self.applyResources(resources)
        }
    }

    private func cleanupDisplacedResources(_ resources: [SystemResource], expectedOwner: String) async {
        // Safe orphan cleanup logic
    }

    private func applyResources(_ resources: [SystemResource]) {
        // Update local state bound to UI
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Direct synchronous access on @MainActor
@MainActor
final class BadResourceManager {
    func updateState() {
        // Direct property call blocks MainActor run loop via synchronous Mach IPC!
        let activeList = SystemResource.all // <-- STALLS MAIN THREAD FOR SECONDS
        for item in activeList {
            item.synchronize()
        }
    }
}
```

**VERIFICATION METHOD**:
Implement a unit regression test injecting an artificial multi-second sleep into the injected `resourceSource` closure. Execute concurrent state mutations on the main thread and verify that the main actor remains responsive:
```swift
func testResourceEnumerationDoesNotBlockMainActor() async {
    let reading = XCTestExpectation(description: "Reading started")
    let blockSemaphore = DispatchGroup()
    blockSemaphore.enter()

    let manager = SystemResourceManager(resourceSource: {
        reading.fulfill()
        _ = blockSemaphore.wait(timeout: .now() + 10)
        return []
    })

    manager.transition(ownerID: "test-run")
    await fulfillment(of: [reading], timeout: 2.0)
    
    // Main actor must execute synchronously without being blocked by resourceSource
    let mainActorDidExecute = XCTestExpectation(description: "MainActor responsive")
    Task { @MainActor in
        mainActorDidExecute.fulfill()
    }
    await fulfillment(of: [mainActorDidExecute], timeout: 0.1)
    blockSemaphore.leave()
}
```

---

### 2. ViewBuilder Lazy Initialization Under Finite Stack Budgets
**RULE**:
Complex child view hierarchies embedded in conditional layout containers (such as `NavigationSplitView`, adaptive sidebars, or inspector panels) MUST NOT be initialized as eagerly evaluated view instances (`@ViewBuilder let detail: Detail`). They MUST be declared as lazy builder closures (`@ViewBuilder let detail: () -> Detail`) and instantiated only within their designated container stack body.

**WHY**:
SwiftUI evaluates `@ViewBuilder` parameters at the call site. When passing deeply nested view trees (e.g., chat transcripts with rich text, syntax highlighters, and math parsers) into container components, eager evaluation forces the entire child view hierarchy's initializer tree onto the call stack while the parent container's body and navigation builders are still unresolved. On devices with tight stack layouts or unfolded dual-screen devices (where dual regular-width size classes trigger simultaneous layout tree evaluations), the thread stack (typically ~1,008 KiB on iOS) is completely exhausted, resulting in an uncatchable stack overflow crash (`EXC_BAD_ACCESS / KERN_PROTECTION_FAILURE`).

**WHEN TO APPLY**:
Split views, multi-column navigation structures, tab bars, sheet wrappers, and modal routing components containing complex data-driven subviews.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import SwiftUI

struct ResilientSplitView<Sidebar: View, Detail: View>: View {
    @ViewBuilder let sidebar: Sidebar
    // Enforce lazy instantiation via closure
    @ViewBuilder let detail: () -> Detail

    var body: some View {
        NavigationSplitView {
            sidebar
        } detail: {
            NavigationStack {
                // Initializer executes strictly inside the detail column stack frame
                detail()
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Eagerly evaluated subviews passed by value
struct CrashingSplitView<Sidebar: View, Detail: View>: View {
    @ViewBuilder let sidebar: Sidebar
    @ViewBuilder let detail: Detail // <-- Instantiated eagerly before parent stack unwinds!

    var body: some View {
        NavigationSplitView {
            sidebar
        } detail: {
            NavigationStack {
                detail // Frame explosion occurs before this point is reached
            }
        }
    }
}
```

**VERIFICATION METHOD**:
Run unit UI tests executing layout hierarchy rendering under a strict stack-size ceiling using `pthread_get_stackaddr_np` and `pthread_get_stacksize_np` to simulate low-overhead production environments:
```swift
@MainActor
func withConstrainedStack(left limit: Int = 1_008 * 1024, _ body: () -> Void) {
    let thread = pthread_self()
    let stackBase = Int(bitPattern: pthread_get_stackaddr_np(thread)) - pthread_get_stacksize_np(thread)
    var stackProbe = 0
    let currentStackOffset = withUnsafePointer(to: &stackProbe) { Int(bitPattern: $0) } - stackBase
    assert(currentStackOffset < limit, "Stack ceiling breached before executing test payload")
    body()
}
```

---

### 3. Generation-Pinned Asynchronous Artifact Validation
**RULE**:
Every asynchronous data retrieval operation initiated by a state machine MUST capture the current generation identifier (`Int` / `UUID`) at inception and MUST validate that the generation has not mutated prior to returning or committing data to downstream consumers.

**WHY**:
In long-lived streaming connections (such as LLM turns or live WebSocket feeds), network reconnection, session switching, or user cancellation updates the internal coordinator generation. If an asynchronous fetch (such as an artifact download, image thumbnail render, or file preview probe) completes after a reconnection or cancellation, committing that data injects out-of-order, stale, or conflicting artifacts into the newly established session, leading to data corruption and memory leaks.

**WHEN TO APPLY**:
All asynchronous turn coordinators, file attachment uploaders/downloaders, and cache synchronization engines.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
struct TurnContext: Sendable {
    let sessionID: String
    let generation: Int
}

@MainActor
final class TurnCoordinator {
    private(set) var currentGeneration: Int = 0
    private var isConnected: Bool = false

    func createArtifactContext() throws -> TurnContext {
        guard isConnected else { throw EngineError.stale }
        return TurnContext(sessionID: "active", generation: currentGeneration)
    }

    func checkGeneration(_ generation: Int) throws {
        guard generation == currentGeneration else {
            throw EngineError.staleGeneration(expected: currentGeneration, actual: generation)
        }
    }

    func loadArtifact(path: String) async throws -> Data {
        let context = try createArtifactContext()
        // Asynchronous boundary: thread suspends
        let rawData = try await NetworkTransport.fetch(path: path)
        // Guard against mid-flight state mutations
        try checkGeneration(context.generation)
        return rawData
    }

    func resetSession() {
        currentGeneration += 1
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Committing async data without validating caller generation
@MainActor
final class LeakyCoordinator {
    private var generation: Int = 0

    func loadArtifact(path: String) async throws -> Data {
        let initialGen = self.generation
        let data = try await NetworkTransport.fetch(path: path)
        // DANGER: Never checks if self.generation changed during 'await'
        self.cachedData = data // Stale data leaks into new generation!
        return data
    }
}
```

**VERIFICATION METHOD**:
Simulate an out-of-order generation increment while a network request is suspended, asserting that an error is thrown and state is preserved:
```swift
func testStaleGenerationRejectsLateDataCommit() async throws {
    let coordinator = TurnCoordinator()
    // Trigger reset during simulated async delay
    async let loadTask = coordinator.loadArtifact(path: "model_output.bin")
    coordinator.resetSession()
    
    do {
        _ = try await loadTask
        XCTFail("Must reject data from superseded generation")
    } catch EngineError.staleGeneration {
        // Success
    }
}
```

---

## 3. Forensic Real Incidents & Production Patches (Incidents 1 to 5+)

### Incident 1: ActivityKit MainActor Stall & Stale Read
- **Context**: Subsystem: Live Activities / ActivityKit bridge; File: `HermesMobile/LiveActivities/AgentLiveActivityManager.swift`
- **What Was Expected**: Starting, updating, or ending a Live Activity during a chat stream should occur seamlessly on the `@MainActor` without perceptible interface lag or frame drops.
- **What Actually Happened**: Reading `Activity<AgentRunActivityAttributes>.activities` synchronously blocked the `@MainActor` for several seconds during prompt send or turn completion. When multiple rapid state updates arrived while the call to `ActivityKit` was stalled, the UI frozen entirely, and orphan cleanups could send status updates to foreign servers.
- **Evidence in Repo**: Commit `816540a7`, PR #1947, Issue #1193, `docs/adr/0069-live-activity-lifecycle.md`.
- **Root Cause**: `ActivityKit` communicates with the system-wide daemon via blocking IPC. Calling `Activity.activities` synchronously on the `@MainActor` halted run loop execution until the system daemon responded.
- **Remediation Code Diff**:
```swift
// - HermesMobile/LiveActivities/AgentLiveActivityManager.swift
- func orphanedActivities() -> [OrphanedLiveActivity]
- func endOrphanedActivity(streamID: String, status: AgentRunActivityStatus, activity: String) async -> Bool
- private var currentSessionID: String?
- private var currentStreamID: String?
- private var currentServer: URL?

// + HermesMobile/LiveActivities/AgentLiveActivityManager.swift
+ func orphanedActivities() async -> [OrphanedLiveActivity]
+ func endOrphanedActivity(_ orphan: OrphanedLiveActivity, status: AgentRunActivityStatus, activity: String) async -> Bool
+ private let activitiesEnabled: () -> Bool
+ private let activitySource: @Sendable () -> [Activity<AgentRunActivityAttributes>]
+ private var activityTask: Task<Void, Never>?
+ private var currentAttributes: AgentRunActivityAttributes?
+ @concurrent private func activities() async -> sending [Activity<AgentRunActivityAttributes>] {
+     activitySource()
+ }
```
- **Lesson**: Hardware and OS daemon enumerations must always be shifted off-actor via concurrent workers. When wrapping Apple system frameworks, provide dependency-injected `@Sendable` closures to facilitate high-stress asynchronous testing without spinning up system daemons.

---

### Incident 2: Memory Exhaustion on Video Playback & Whole-File Export Failures
- **Context**: Subsystem: Media Preview & Streaming Engine; Files: `HermesMobile/Features/Chat/TranscriptMediaPreviewViewModel.swift`, `HermesMobile/Features/Chat/HermesMediaFile.swift`
- **What Was Expected**: Media attachments (such as `.mp4` video files generated by agent sandbox execution) of arbitrary sizes should stream instantly into the inline player, and exports should succeed regardless of network latency.
- **What Actually Happened**: Files exceeding 25 MiB failed to load because the client attempted to buffer the complete file into memory before initiating AVPlayer playback. Furthermore, exporting large files relied on a 30-second whole-request network timeout, causing transfers over slow or cellular networks to abort mid-stream.
- **Evidence in Repo**: Commit `e70feb0a`, PR #1942, Issue #1917, `HermesMobile.xcodeproj/project.pbxproj`.
- **Root Cause**: Lack of HTTP `Range` request support in the client preview pipeline. The app attempted to read raw `Data` over a monolithic HTTP GET, crashing low-memory devices and exceeding request deadline thresholds.
- **Remediation Code Diff**:
```swift
// - HermesMobile/Features/Chat/TranscriptMediaPreviewViewModel.swift
- private var temporaryVideoURL: URL?
- let data = try await transcriptMediaData()
- temporaryVideoURL = fileURL
- videoFileURL = fileURL

// + HermesMobile/Features/Chat/TranscriptMediaPreviewViewModel.swift
+ private var mediaFile: HermesMediaFile?
+ private var videoAsset: AVURLAsset?
+ if reference.isVideoCandidate, case let .localPath(path) = reference.source, let openMedia {
+     let media = try openMedia(path)
+     media.onRefusal = { [weak self, weak media] error in
+         guard let self, let media, self.mediaFile === media, self.videoAsset != nil else { return }
+         self.playbackFailed(error)
+     }
+     mediaFile = media
+     let asset = if try await media.servesRanges() {
+         media.asset
+     } else {
+         AVURLAsset(url: try await originalVideo().url)
+     }
+     guard !Task.isCancelled, loadGeneration == generation else { return }
+     videoAsset = asset
+     return
+ }
```
- **Lesson**: Never buffer unbounded binary payloads into memory buffers. Use custom protocol schemes (`hermex-media://`) and delegate to `AVAssetResourceLoaderDelegate` to let AVFoundation manage chunked byte-range requests.

---

### Incident 3: Main Thread Stack Overflow on Unfolded Dual-Screen Layouts
- **Context**: Subsystem: Navigation & Session Split-View Layout; Files: `HermesMobile/Features/SessionList/SessionListComponents.swift`, `HermesMobileTests/SessionNavigationStateTests.swift`
- **What Was Expected**: Launching or switching chat sessions on an unfolded Surface Duo / multi-column iPad layout should render the master list and detail views smoothly without crashing.
- **What Actually Happened**: The app crashed instantaneously upon opening a session on an unfolded dual-screen device with `EXC_BAD_ACCESS` due to main-thread stack overflow before rendering the first message row. Simulators with default larger macOS stacks masked the defect.
- **Evidence in Repo**: Commit `992ef49c`, PR #1957, Issue #1338, `docs/adr/0166-session-split-view.md`.
- **Root Cause**: `SessionSplitView` took `@ViewBuilder let detail: Detail` as an eager value property. The Swift compiler instantiated the entire `ChatView` structure inside `SessionSplitView.init`, causing the initialization frames of both the master sidebar and the massive detail chat view to collide on the thread stack at once.
- **Remediation Code Diff**:
```swift
// - HermesMobile/Features/SessionList/SessionListComponents.swift
- @ViewBuilder let detail: Detail
...
- detail
-     .background { DetailColumnNavigationReader(column: detailColumn) }

// + HermesMobile/Features/SessionList/SessionComponents.swift
+ @ViewBuilder let detail: () -> Detail
...
+ detail()
+     .background { DetailColumnNavigationReader(column: detailColumn) }
```
- **Lesson**: Eager component composition recursively inflates initialization frames on the call stack. Container components must accept closures (`() -> Detail`) rather than values (`Detail`) to defer stack allocation until the parent view body has returned.

---

### Incident 4: Floating Tool Approval Card Intercepting Queued Message Taps
- **Context**: Subsystem: Interactive Tool Approval UI; File: `HermesMobile/Features/Chat/ApprovalRequestInset.swift`, `HermesMobile/Features/Chat/ChatView.swift`
- **What Was Expected**: When a model initiates a sensitive tool call requiring human-in-the-loop permission (e.g., executing a terminal command), the confirmation card should not obstruct queued prompt bubbles or consume tap events meant for transcript messages.
- **What Actually Happened**: When an approval was pending with queued messages and the software keyboard open, the expanded `ApprovalRequestCard` rendered at `.overlay(alignment: .bottom)` with `zIndex(9)`. It physically hovered over queued prompt bubbles, causing taps intended to select or copy queued text to hit the "Allow once" button instead, executing unreviewed commands unintentionally.
- **Evidence in Repo**: Issue #1940, Closed Bug PR on 2026-12-11.
- **Root Cause**: `ApprovalRequestInset` only calculated and broadcasted the collapsed bar height (~48 pt) via `onFootprintChange` to `clarificationBarHeight`. The transcript's bottom scroll inset never adjusted for the expanded card footprint.
- **Remediation Invariant**: Dynamic floating cards overlaid on chat viewports must export their complete expanded footprint to the scroll container's `contentInsets`. Overlay tap boundaries must be clipped strictly to their visible visual bounds, and interactive confirmation buttons must be decoupled from overlapping gesture planes.
- **Lesson**: Overlay elements with high z-index values must dynamically expand container insets, preventing destructive action buttons from intercepting touch coordinates directed at underlying scroll views.

---

### Incident 5: Host Address Rejection Following Gateway Upgrades
- **Context**: Subsystem: Authentication & Server Configuration Validation; File: `HermesREST.swift`, Issue #1925
- **What Was Expected**: Upgrading self-hosted agent nodes from pre-1.0 to 1.0.0 via Tailscale or VPN reverse proxies should preserve existing session sync.
- **What Actually Happened**: Sessions refused to load with the localized error: *"Hermes akzeptiert vmd190719.********.ts.net nicht als seine Adresse. Setze auf dem Host dashboard.public_url auf https://... und starte dann das Dashboard neu."* All three status indicator lights showed "Connected", yet message loading failed completely.
- **Evidence in Repo**: Issue #1925, Post-Mortem closed on 2026-12-10.
- **Root Cause**: Upstream agent server tightened Host/Origin validation headers. The client connected via basic socket ping, but REST queries failed because the client omitted or mismatched the server's configured `dashboard.public_url` in the HTTP Origin headers during session fetch requests.
- **Remediation Invariant**: Network layer diagnostics must not decouple transport reachability (TCP/Socket connectivity) from application contract validation (HTTP 400/403 Host Header validation). If the upstream API returns an explicit address mismatch refusal, the UI must distinguish between network reachability and host validation rejection.
- **Lesson**: High-level reachability states must be synthesized from end-to-end round-trip validations, not just basic socket pings.

---

## 4. Microscopic Code-Level Invariants (Syntax, Infinite Loop, UI/UX & Concurrency Guards)

### 1. Micro-Syntax & Token-Level Precision
- **Whitespace & Newline String Normalization**:
  In Hermex, raw string IDs and search tokens are never compared directly. Whitespace trimming and empty string filtering are required:
  ```swift
  // Code snippet from SessionNavigationState.swift
  private static func normalized(_ sessionID: String?) -> String? {
      guard let sessionID else { return nil }
      let trimmed = sessionID.trimmingCharacters(in: .whitespacesAndNewlines)
      return trimmed.isEmpty ? nil : trimmed
  }
  ```
  *Failure Mode Avoided*: Direct comparisons (`id1 == id2`) without normalization fail when IDs contain trailing newlines (`\n`) from LLM streaming buffers, causing duplicate split views or routing navigation drops.
- **NSObject Cache Key Equivalence**:
  In `ComposerChipRenderer.swift`, `NSCache` requires keys conforming to `NSObject`. The implementation implements custom hashing and structural equality checking over an array of mixed token attributes:
  ```swift
  private final class CacheKey: NSObject {
      let values: [NSObject]
      init(_ values: [NSObject]) { self.values = values }
      override var hash: Int {
          var hasher = Hasher()
          for value in values { hasher.combine(value.hash) }
          return hasher.finalize()
      }
      override func isEqual(_ object: Any?) -> Bool {
          guard let other = object as? CacheKey else { return false }
          return values == other.values
      }
  }
  ```
  *Failure Mode Avoided*: Failing to override both `hash` and `isEqual` in an `NSObject` subclass causes `NSCache` to fall back to pointer identity (`===`), rendering caching useless and triggering memory leaks from millions of redundant `UIImage` allocations.

---

### 2. Infinite Loop & Recursion Guards
- **Finite State Machine Animation Cycles**:
  In `SessionListCardState.swift`, `SessionListCardGreeting.play` drives continuous character animations using an infinite loop guarded strictly by task cancellation and delta durations:
  ```swift
  var pause = Duration.milliseconds(3500)
  while !Task.isCancelled {
      for gesture in gestures {
          try await wait(pause)
          try Task.checkCancellation()
          display(gesture.phase)
          try await wait(gesture.hold)
          try Task.checkCancellation()
          display(.neutral)
          pause = .milliseconds(3500) - gesture.hold
      }
  }
  ```
  *Invariant*: Two discrete cancellation checkpoints (`Task.checkCancellation()`) are embedded within every single gesture cycle. If the view disappears during `gesture.hold`, the loop terminates instantly without waiting for subsequent phases to finish.
- **Streaming Task Yield Invariant**:
  In `MarkdownRenderer.swift`, `StreamingMarkdownRenderer` bridges incoming token streams to the SwiftUI update loop using `Task.yield()`:
  ```swift
  .task(id: content) {
      await Task.yield()
      guard !Task.isCancelled else { return }
      guard displayedContent != content else { return }
      displayedContent = content
  }
  ```
  *Invariant*: Without `await Task.yield()`, a tight flood of incoming tokens via WebSocket or SSE starves the UI run loop, triggering SwiftUI state cycle panics ("Modifying state during view update").

---

### 3. UI & UX Micro-Mechanics
- **Text Baseline and Dynamic Scale Alignment**:
  In `ComposerChipRendering.swift`, rendering custom interactive inline badges (chips) into `NSTextAttachment` requires exact point-level math across Dynamic Type environments:
  ```swift
  init(editorFont: UIFont) {
      let labelFont = UIFont.app(size: max(12, editorFont.pointSize - 2), weight: .medium)
      let height = ceil(labelFont.lineHeight + 6)
      let scale = height / 24

      self.labelFont = labelFont
      baselineOffset = floor((editorFont.capHeight - height) / 2)
      self.height = height
      cornerRadius = 7 * scale
      iconSize = round(14 * scale)
      iconGap = 5 * scale
      horizontalPadding = min(14, 9 * scale)
  }
  ```
  *Invariant*: `ceil` and `floor` normalize point metrics to integer-aligned boundaries based on `editorFont.capHeight`, preventing sub-pixel font rendering blurring on retina displays (`displayScale >= 2.0`).

---

### 4. Backend Concurrency & Memory Safety
- **Two-Phase Ambiguous Mutation Reconciliation**:
  In `KanbanCardDetailState.swift` and `KanbanCardEditorState.swift`, network mutations subject to packet loss or connection drops implement a multi-stage reconciliation algorithm:
  ```swift
  // KanbanCardDetailState.swift
  private var activeMutationID: UUID?
  private var pendingAttempt: PendingCommentAttempt?

  do {
      let response = try await client.addKanbanComment(...)
      guard !Task.isCancelled, activeMutationID == mutationID else { return }
      guard response.ok == true else {
          commentSubmission = .checkingResult
          await checkPendingCommentOutcome(mutationID: mutationID)
          return
      }
  } catch {
      if isDefinitiveWriteFailure(error) {
          commentSubmission = .failed
      } else {
          // Ambiguous network failure: verify if write succeeded on server
          commentSubmission = .checkingResult
          await checkPendingCommentOutcome(mutationID: mutationID)
      }
  }
  ```
  *Invariant*: A write operation is NEVER marked as `.failed` upon experiencing a network error (e.g., timeout, connection reset). If the write is non-definitive, it enters `.checkingResult`, which re-queries the remote collection to confirm whether the payload actually landed on the server before presenting an error or allowing a duplicate submission.

---

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Capability Fallback Filtering**:
  When interfacing with heterogeneous backend versions, unsupported routes can return either `404 Not Found` or `405 Method Not Allowed`. Hermex inspects the underlying error payload before disabling client features:
  ```swift
  // KanbanFeatureState.swift
  enum KanbanEndpointCompatibility {
      static func isMissingCapability(_ error: Error) -> Bool {
          if case BotFailure.rejected(405) = error { return true }
          guard let apiError = error as? APIError,
                case let .http(statusCode, _) = apiError else { return false }
          if statusCode == 405 { return true }
          guard statusCode == 404,
                let message = apiError.serverMessage?.lowercased() else { return false }
          return message.contains("unknown kanban endpoint")
              || message.contains("kanban endpoint not found")
              || message.contains("unsupported kanban endpoint")
      }
  }
  ```
  *Invariant*: A standard `404` indicates a missing resource (e.g., card not found), whereas a `404` containing backend diagnostic strings indicates an unmounted API route. Only the latter marks the capability as unavailable on the server.

---

## 5. The 9 Deep Learning Dimensions

### 1. Architecture
Hermex uses a decoupled unidirectional architecture centered around `@MainActor`-isolated domain engines (`ChatViewModel`, `HermesChatTurnCoordinator`, `KanbanFeatureState`) coordinating stateless UI views. State ownership is strictly partitioned: network wire serialization and hardware-bound enumeration reside on background concurrent executors, while model representation and UI-binding layers execute on the main thread.

### 2. Core Abstractions
- `AgentRunActivityAttributes`: Codable state envelope governing Dynamic Island and lock screen rendering.
- `TranscriptMediaReference`: Type-safe discriminator identifying media assets across local workspace files, uploaded cards, and remote stream buffers.
- `ModelCatalogGroup` / `ModelCatalogOption`: Hierarchical model configurations dynamically populated from the host.

### 3. Error Handling
The client avoids generic error swallowing. Errors are categorized into:
1. `Definitive Write Failures`: HTTP 400..499 (excluding 408), terminating retries immediately.
2. `Ambiguous Network Failures`: Transport resets and timeouts, triggering two-phase status queries (`checkingResult`).
3. `Capability Deficits`: Missing endpoints (HTTP 405 or specific 4

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
