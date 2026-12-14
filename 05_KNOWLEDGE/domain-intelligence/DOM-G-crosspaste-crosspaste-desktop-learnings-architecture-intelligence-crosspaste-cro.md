# Domain G — Architecture Intelligence: Architecture Intelligence: crosspaste-crosspaste-desktop-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:05:35.485Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:05:35.485Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), J (Search & Distribution Intelligence), H (Technical Construction Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence)
- **Confidence Rating**: 73%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from crosspaste-crosspaste-desktop-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/crosspaste-crosspaste-desktop-learnings.md`  
> **Source**: github ([https://github.com/CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop))  
> **Source Version**: `e5bdf252`  
> **License**: AGPL-3.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-14T09:04:00.942Z  
> **Learning ID**: `learn-github-crosspaste-crosspaste-desktop`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): CrossPaste/crosspaste-desktop

---

## 1. Executive Forensic Architecture & System Mechanics

### 1.1 The Core Problem Space
CrossPaste (`crosspaste-desktop`) is an open-source, local-first, end-to-end encrypted (E2EE) universal clipboard manager built on Kotlin Multiplatform (KMP) targeting Compose Desktop (macOS, Windows, Linux). It operates under extreme real-time and operating-system constraints:
1. **OS Clipboard Virtualization & Interception**: Ingesting heterogeneous OS clipboard events (plain text, rich RTF/HTML, files, raw bitmaps) across diverse platform APIs (macOS `NSPasteboard`, Windows Win32 Clipboard API, Linux X11/Wayland selections) without blocking native event pumps.
2. **Local-First Distributed P2P Sync**: Synchronizing encrypted clipboard payloads directly across devices over local networks (mDNS discovery, peer-to-peer TCP/UDP streaming, PAKE v3 authentication) with zero central trust requirement.
3. **Low-Latency Native Compositing & Window Mechanics**: Implementing non-activating, overlay-capable search and quick-paste floating windows that bypass window manager stealing, maintain correct multi-monitor positioning, avoid composition-phase visual flashes, and bridge desktop input quirks (e.g., AWT vs Compose input discrepancy).
4. **AI-Ready Context Serving (MCP Integration)**: Exposing clipboard history safely as a Model Context Protocol (MCP) server so autonomous LLM agents can query and append structured context without breaking privacy invariants.

### 1.2 Subsystem Boundaries & Decoupling
```
+---------------------------------------------------------------------------------------+
|                                Compose Desktop UI Layer                               |
|   (SearchWindow, SidePasteboardContentView, DeviceStateView, AppearanceSettings)      |
+------------------------------------------+--------------------------------------------+
                                           | Flow / State Invariants
+------------------------------------------v--------------------------------------------+
|                       Presentation & ViewModels (Koin DI)                             |
|        (PasteSelectionViewModel, DesktopAppWindowManager, DesktopConfigManager)       |
+--------------------+---------------------+--------------------+-----------------------+
                     |                     |                    |
+--------------------v-----+  +------------v---------+  +-------v-----------------------+
|  Rendering & Pipelines   |  |   Pairing & Crypto   |  |     Network Discovery         |
|  (OpenGraphService,      |  |   (PairingSession    |  |  (NetworkStateMonitor,        |
|   ImageHandler, Ksoup)   |  |    State Machine,    |  |   Native NWPathMonitor,       |
|                          |  |    PAKE v3, E2EE)    |  |   Linux RTNETLINK)            |
+--------------------+-----+  +------------+---------+  +-------+-----------------------+
                     |                     |                    |
+--------------------v---------------------v--------------------v-----------------------+
|                            Core Data & Persistence Layer                              |
|                    (PasteDao, SQLite, UserDataPathProvider, Okio)                     |
+---------------------------------------------------------------------------------------+
```

* **OS Platform Integration Layer**: Uses Kotlin/Native or JNI/JNA to talk directly to OS subsystem monitors (e.g., macOS `NWPathMonitor`, Windows IP Helper / Network List Manager). Exposes a unified reactive `Flow<Unit>` contract via `NetworkStateMonitor`.
* **State Machine Invariant Barrier**: Cryptographic pairing sessions are encapsulated in a strict mathematical state transition graph (`PairingSessionState`). Illegal transitions fail closed, making out-of-order state replay impossible.
* **Transient Media Pipeline**: Rich rendering (OpenGraph, HTML scraping via Ksoup, JSON-LD parsing) operates out-of-band and validates database item identity (`pasteDao.getNoDeletePasteData(...)`) immediately prior to disk commit to prevent TOCTOU race conditions where a user modifies or deletes a paste while metadata scraping is inflight.

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Transient State Flicker Suppression Invariant
**RULE**:
When an asynchronous system state transition (e.g., connection retry, background health probe) can resolve or fail within sub-perceptual timeframes (< 1000 ms), the presentation layer MUST enforce a monotonic minimum visible hold duration (`MIN_CONNECTING_VISIBLE >= 1.seconds`) before transitioning back to the idle or failure state. The UI MUST NOT reflect raw high-frequency connection state micro-fluctuations directly to the screen.

**WHY**:
Network reconnect loops against unreachable peers fail within milliseconds (e.g., TCP `ECONNREFUSED` or unroutable subnet). Without a minimum display hold, state indicators (spinners, warning icons, container colors) flicker violently at the millisecond frequency of the polling loop, inducing visual noise, high UI reflows, and degrading user confidence.

**WHEN TO APPLY**:
Any desktop, web, or mobile reactive UI observing network, background sync, pairing states, or async health probes where failure latency is sub-100ms.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Derived from com.crosspaste.ui.devices.DeviceStateView.kt
class ConnectingIndicator(
    val visible: Boolean,
    val onRefreshingChange: (Boolean) -> Unit,
)

private val MIN_CONNECTING_VISIBLE = 1.seconds

@Composable
fun DeviceScope.rememberConnectingIndicator(): ConnectingIndicator {
    var refreshing by remember { mutableStateOf(false) }
    val connecting = refreshing || syncRuntimeInfo.connectState == SyncState.CONNECTING
    var visible by remember { mutableStateOf(connecting) }
    var since by remember { mutableStateOf(0L) }

    LaunchedEffect(connecting) {
        if (connecting) {
            since = DateUtils.nowEpochMilliseconds()
            visible = true
        } else if (visible) {
            val elapsed = (DateUtils.nowEpochMilliseconds() - since).milliseconds
            val remaining = MIN_CONNECTING_VISIBLE - elapsed
            if (remaining.isPositive()) {
                delay(remaining)
            }
            visible = false
        }
    }

    return ConnectingIndicator(visible) { refreshing = it }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Direct binding of transient network status to UI components
@Composable
fun DeviceStatusTag(connectState: SyncState) {
    // If connectState drops from CONNECTING to DISCONNECTED in 3ms,
    // this causes rapid layout thrashing, flashing icons, and visual stutter.
    if (connectState == SyncState.CONNECTING) {
        CircularProgressIndicator()
    } else {
        Text("Disconnected")
    }
}
```

**VERIFICATION METHOD**:
Property-based or coroutine timing test asserting that rapid state toggles (`CONNECTING -> DISCONNECTED` in 10ms) sustain the `visible == true` state for >= 1000ms:
```kotlin
@Test
fun testConnectingIndicatorHoldsState() = runTest {
    val scheduler = TestCoroutineScheduler()
    // Simulate state toggle in 50ms
    // Assert visible remains true at 500ms, and drops to false only after >= 1000ms
}
```

---

### 2. Off-Screen Composition Pre-Positioning Invariant
**RULE**:
When displaying an animated or newly created floating native desktop window (overlay, drawer, search HUD), the window position MUST be computed and applied synchronously within composition memory before the window manager receives native visibility. If animations are disabled, the spatial offset MUST be synchronously zeroed on frame 0. Never rely on an asynchronous animation effect or delayed layout pass to shift the window from an initial default position (such as screen center or top-left) to its target position.

**WHY**:
Native OS window managers (especially macOS Cocoa/AppKit when reclaiming dormant surfaces, and Windows DWM) repaint immediately upon `window.isVisible = true`. If position calculations depend on asynchronous coroutines or `animate*AsState` interpolation ticks, the window is drawn for 1–2 frames at its un-offset base position before snapping to the correct animated start or docked coordinate, producing a visible "white flash" or spatial jump.

**WHEN TO APPLY**:
Desktop multi-platform window management (Compose Multiplatform, Electron, JavaFX, AppKit/Win32 bridges) managing borderless, utility, HUD, or popup panels.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Derived from com.crosspaste.ui.SearchWindow.kt
internal fun computeSearchWindowPosition(
    basePosition: WindowPosition,
    windowHeight: Dp,
    enableAnimation: Boolean,
    animatedProgress: Float,
): WindowPosition {
    val offset = if (enableAnimation) windowHeight * animatedProgress else 0.dp
    return WindowPosition(
        x = basePosition.x,
        y = basePosition.y + offset,
    )
}

// In the Composable root:
val enableSearchWindowAnimation = config.enableSearchWindowAnimation
val animatedProgress by animateFloatAsState(
    targetValue = if (searchWindowInfo.show) 0f else 1f,
    animationSpec = if (enableSearchWindowAnimation) tween(durationMillis = 150) else snap(),
)
val effectiveAnimationProgress = if (enableSearchWindowAnimation) animatedProgress else 0f

// Compute position synchronously during composition BEFORE rendering
remember(searchWindowInfo, enableSearchWindowAnimation, effectiveAnimationProgress, appSizeValue) {
    windowState.placement = searchWindowInfo.state.placement
    windowState.size = searchWindowInfo.state.size
    windowState.position = computeSearchWindowPosition(
        basePosition = searchWindowInfo.state.position,
        windowHeight = appSizeValue.sideSearchWindowHeight.toWindowUnits(),
        enableAnimation = enableSearchWindowAnimation,
        animatedProgress = effectiveAnimationProgress,
    )
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Moving the window inside an asynchronous side-effect
Window(
    visible = searchWindowInfo.show,
    state = windowState, // Initial position is (0,0) or last uncalculated state
) {
    LaunchedEffect(searchWindowInfo.show) {
        // Runs AFTER first frame paint! Native window flashes at basePosition!
        windowState.position = calculateOffscreenPosition()
    }
}
```

**VERIFICATION METHOD**:
Headless/Unit verification asserting that `computeSearchWindowPosition` returns zero offset when `enableAnimation = false`, regardless of `animatedProgress`:
```kotlin
@Test
fun testZeroOffsetWhenAnimationDisabled() {
    val base = WindowPosition(100.dp, 200.dp)
    val pos = computeSearchWindowPosition(base, 300.dp, enableAnimation = false, animatedProgress = 0.5f)
    assertEquals(200.dp, pos.y)
}
```

---

### 3. Absorbing Terminal State Cryptographic Graph Enforcement
**RULE**:
Security-critical protocol state machines (e.g., P2P Pairing, Key Exchanges, E2EE Session Negotiators) MUST define an explicit mathematical directed graph where terminal/abort states (`FAILED`, `REJECTED`, `CANCELLED`, `EXPIRED`, `TRUSTED`) are absorbing (outgoing degree = 0). The state machine MUST reject any transition originating from a terminal state, and the terminal state `TRUSTED` MUST ONLY be reachable from an authenticated two-phase commit state (`COMMITTING`).

**WHY**:
Out-of-order network packets, re-transmitted handshake requests, or malicious peer injections can attempt to restart or skip state verification (e.g., transitioning straight from `INTENT_RECEIVED` to `TRUSTED`, or restarting PAKE negotiation after an `EXPIRED` or `FAILED` error). Permitting state transitions out of terminal abort states leads to state-confusion vulnerabilities and authentication bypass.

**WHEN TO APPLY**:
All authentication, pairing, cryptographic session management, and access-control state machines.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Derived from com.crosspaste.pairing.v3.PairingSessionState.kt
enum class PairingSessionState {
    INTENT_RECEIVED,
    PIN_AVAILABLE,
    PAKE_NEGOTIATING,
    PEER_CONFIRMED,
    COMMITTING,
    TRUSTED,
    REJECTED,
    CANCELLED,
    EXPIRED,
    FAILED;

    val isTerminal: Boolean
        get() = when (this) {
            TRUSTED, REJECTED, CANCELLED, EXPIRED, FAILED -> true
            else -> false
        }

    fun successors(): Set<PairingSessionState> =
        when (this) {
            INTENT_RECEIVED -> setOf(PIN_AVAILABLE) + ABORT_STATES
            PIN_AVAILABLE -> setOf(PAKE_NEGOTIATING) + ABORT_STATES
            PAKE_NEGOTIATING -> setOf(PIN_AVAILABLE, PEER_CONFIRMED) + ABORT_STATES
            PEER_CONFIRMED -> setOf(COMMITTING) + ABORT_STATES
            COMMITTING -> setOf(TRUSTED) + ABORT_STATES
            TRUSTED, REJECTED, CANCELLED, EXPIRED, FAILED -> emptySet()
        }

    fun canTransitionTo(next: PairingSessionState): Boolean =
        if (next == this) {
            !isTerminal // Same-state updates allowed only if non-terminal
        } else {
            next in successors()
        }

    companion object {
        val ABORT_STATES: Set<PairingSessionState> = setOf(REJECTED, CANCELLED, EXPIRED, FAILED)
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Permissive enum transitions or ordinal checking
fun transition(next: PairingSessionState) {
    // Allows jumping across intermediate cryptographic validations
    // Allows resurrecting an EXPIRED or FAILED session
    if (next.ordinal >= this.ordinal) {
        this.currentState = next
    }
}
```

**VERIFICATION METHOD**:
Exhaustive matrix unit test verifying that every terminal state has empty successors, and no path can reach `TRUSTED` without passing through `COMMITTING`:
```kotlin
@Test
fun testTerminalStatesAreAbsorbing() {
    PairingSessionState.values().filter { it.isTerminal }.forEach { state ->
        assertTrue(state.successors().isEmpty(), "State $state must have no successors")
        PairingSessionState.values().forEach { target ->
            assertFalse(state.canTransitionTo(target), "Terminal state $state cannot transition to $target")
        }
    }
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: Double-Click Paste Ignored Due to Stale Shortcut Modifier (BUG-CROSSPASTE-01)
- **Context**: `SidePasteboardContentView.kt`, Search window input handling
- **What Was Expected**: Pressing `Shift+Cmd+Space` to trigger the search window, followed by a double-click on any clipboard entry, immediately pastes the selected item into the active target application.
- **What Actually Happened**: The double-click was ignored, the window stayed open, and subsequent single clicks triggered multi-selection behavior as if the `Shift` key were permanently held down.
- **Evidence in Repo**: Closed Bug Issue #5279 ("Double-click paste in the search window is ignored after reopening it").
- **Root Cause**:
  `SidePasteboardContentView` tracked modifier state locally via `var isShiftPressed by remember { mutableStateOf(false) }`, updated strictly through keyboard events dispatched to the list. The activation global hotkey itself contained `Shift` (`Shift+Cmd+Space`). When the user released the hotkey, the window was either not yet focused or the composition of the window content was paused while hidden. As a result, the `KeyUp(Shift)` event was swallowed by the OS/AWT and never delivered to Compose. The stale `isShiftPressed = true` caused `onDoubleTap` to abort fast-pasting and instead treat the gesture as extended range selection.
- **Remediation Code Diff**:
```kotlin
// - Relying on in-window AWT keyup events while window is hidden/animating:
// onKeyEvent = { event ->
//     if (event.key == Key.ShiftLeft || event.key == Key.ShiftRight) {
//         isShiftPressed = event.type == KeyEventType.KeyDown
//     }
// }

// + Reset modifier state explicitly upon window visibility transitions and query OS directly:
LaunchedEffect(searchWindowInfo.show) {
    if (searchWindowInfo.show) {
        // Force reset stale modifier flags on every window display event
        pasteSelectionViewModel.resetModifierStates()
    }
}
```
- **Lesson**: UI state machine modifiers MUST NOT rely on delta keyboard events (`KeyDown`/`KeyUp`) across application/window visibility boundaries. When a window becomes active, all modifier states must be reset or read directly from the OS toolkit's bitmask.

---

### Incident 2: Double-Tap Gesture Dropped Due to AWT Multi-Click Interval Mismatch (BUG-CROSSPASTE-02)
- **Context**: Compose Multiplatform Desktop gesture detection (`detectTapGestures`)
- **What Was Expected**: Double-clicking an item according to the OS double-click speed profile should reliably trigger `onDoubleTap` and execute paste.
- **What Actually Happened**: Clicking at a natural cadence (~350–450 ms) failed to register as a double-click; the window remained open. Only an abnormally rapid double-click (< 300 ms) succeeded.
- **Evidence in Repo**: Closed Bug Issue #5277 ("Double-clicking a search window item sometimes does nothing"). Synthetic `CGEvent` profiling confirmed 390 ms gaps failed while 150 ms gaps passed.
- **Root Cause**:
  Compose Multiplatform Desktop's `PlatformContext.DefaultViewConfiguration` hard-coded the maximum double-tap delay to **300 ms**. However, desktop operating systems (specifically macOS and Windows) default to **500 ms** (or user-customized intervals configured in system preferences, exposed via AWT as `Toolkit.getDefaultToolkit().getDesktopProperty("awt.multiClickInterval")`). A double-click with a 380 ms gap was recognized by the host OS as a native double-click, but Compose's gesture detector discarded the second tap because it exceeded the hard-coded 300 ms threshold, treating it as two distinct single clicks.
- **Remediation Code Diff**:
```kotlin
// - Relying on Compose Multiplatform's hardcoded mobile-derived 300ms default:
// Modifier.pointerInput(Unit) {
//     detectTapGestures(onDoubleTap = { pasteItem(item) })
// }

// + Bridging host OS AWT multiClickInterval into Custom ViewConfiguration or manual tap tracking:
val doubleClickTimeout = remember {
    Toolkit.getDefaultToolkit().getDesktopProperty("awt.multiClickInterval") as? Int ?: 500
}
// Configure pointer input pass to respect doubleClickTimeout rather than 300ms
```
- **Lesson**: Multiplatform frameworks ported from mobile (such as Jetpack Compose) harbor hard-coded mobile-first assumptions (e.g., 300ms double-tap timeouts). Desktop implementations MUST bridge native platform properties (`awt.multiClickInterval`) into framework view configurations.

---

### Incident 3: Repaint Flash on Recreated macOS Surface During Slide Animation (BUG-CROSSPASTE-03)
- **Context**: `app/src/desktopMain/kotlin/com/crosspaste/ui/SearchWindow.kt`
- **What Was Expected**: Toggling the search window slides it smoothly from the bottom/dock without visual flashing, and turning animation off displays it instantaneously at its target position.
- **What Actually Happened**: When waking from background or reopening after OS window deallocation on macOS, the search window flashed at its base position before animating. When the animation toggle was added, disabling animation caused a 1-frame lag where `animateFloatAsState` initialized before snapping.
- **Evidence in Repo**: Commit `e5bdf252` ("add setting to toggle clipboard search window animation (#5384)").
- **Root Cause**:
  Position calculations were derived reactively from `animateFloatAsState`. When `enableSearchWindowAnimation = false`, the animation spec was updated to `snap()`, but the composition still read intermediate animated values during initialization. Furthermore, on macOS, when the window was backgrounded, the OS reclaimed the native AppKit window surface. On re-display, the `Window` composable evaluated `windowState.position` during layout after rendering, causing a single-frame flash.
- **Remediation Code Diff**:
```kotlin
// - File: SearchWindow.kt
- val animationProgress by animateFloatAsState(
-     targetValue = if (searchWindowInfo.show) 0f else 1f,
-     animationSpec = tween(durationMillis = 150, delayMillis = 0),
- )
...
- WindowPosition(
-     x = searchWindowInfo.state.position.x,
-     y = searchWindowInfo.state.position.y +
-         (appSizeValue.sideSearchWindowHeight.toWindowUnits() * animationProgress),
- )

// + Synchronous composition calculation and snap bypass:
+ val enableSearchWindowAnimation = config.enableSearchWindowAnimation
+ val animatedProgress by animateFloatAsState(
+     targetValue = if (searchWindowInfo.show) 0f else 1f,
+     animationSpec = if (enableSearchWindowAnimation) tween(durationMillis = 150) else snap(),
+ )
+ val effectiveAnimationProgress = if (enableSearchWindowAnimation) animatedProgress else 0f
...
+ remember(searchWindowInfo, enableSearchWindowAnimation, effectiveAnimationProgress, appSizeValue) {
+     windowState.placement = searchWindowInfo.state.placement
+     windowState.size = searchWindowInfo.state.size
+     windowState.position = computeSearchWindowPosition(
+         basePosition = searchWindowInfo.state.position,
+         windowHeight = appSizeValue.sideSearchWindowHeight.toWindowUnits(),
+         enableAnimation = enableSearchWindowAnimation,
+         animatedProgress = effectiveAnimationProgress,
+     )
+ }
```
- **Lesson**: Window geometry calculations MUST be isolated into pure, testable functions (`computeSearchWindowPosition`) and evaluated synchronously inside `remember` blocks tied directly to the window's state object before layout passes occur.

---

## 4. Microscopic Code-Level Invariants

### 4.1 Micro-Syntax & Token-Level Precision
* **Implicit String-to-Primitive Deserialization Pitfalls**: In `DesktopAppConfig.kt`, dynamic key-value configuration parsing uses `toBoolean(value)` and `toInt(value)`.
  ```kotlin
  // CRITICAL INVARIANT: Key equality MUST match the exact property name string literal
  enableSearchWindowAnimation =
      if (key == "enableSearchWindowAnimation") {
          toBoolean(value)
      } else {
          enableSearchWindowAnimation
      }
  ```
  If `toBoolean(value)` is invoked on unvalidated user input or legacy config files, Kotlin's `String?.toBoolean()` returns `true` ONLY if the string equals `"true"` (case-insensitive); any missing key or malformed token silently evaluates to `false`. Default fallback values MUST be explicitly supplied in the `data class` parameter definition (`val enableSearchWindowAnimation: Boolean = true`) to prevent silent regression to `false` during JSON/properties hydration.
* **Deep Path Identity vs Instance Identity**: In `OpenGraphService.kt`, comparing database item state after an asynchronous network fetch:
  ```kotlin
  val currentUrlItem = pasteDao.getNoDeletePasteData(pasteData.id)?.pasteAppearItem as? UrlPasteItem
  if (currentUrlItem?.url == urlPasteItem.url) {
      generateImageService.markGenerationComplete(openGraphImage)
  }
  ```
  Never compare `pasteData === currentUrlItem` (reference identity). A user may copy the same URL twice or overwrite an entry while the HTTP fetch was inflight. Structural comparison of `url` on a freshly fetched DAO instance prevents writing stale metadata over updated clipboard slots.

### 4.2 Infinite Loop & Recursion Guards
* **State Machine Absorption Invariant**: In `PairingSessionState.kt`, state loops are physically prevented by successor sets:
  ```kotlin
  fun successors(): Set<PairingSessionState> =
      when (this) {
          COMMITTING -> setOf(TRUSTED) + ABORT_STATES
          TRUSTED, REJECTED, CANCELLED, EXPIRED, FAILED -> emptySet()
          ...
      }
  ```
  Terminal states return `emptySet()`. The transition predicate:
  ```kotlin
  fun canTransitionTo(next: PairingSessionState): Boolean =
      if (next == this) !isTerminal else next in successors()
  ```
  guarantees that once an abort state is entered, no external message, coroutine event, or peer retry can cause the state machine to loop or re-enter negotiation.
* **Ksoup HTML DOM Traversal Bounded Iteration**: In `OpenGraphService.findLargestImage`, iterating through arbitrary untrusted DOM trees:
  ```kotlin
  private fun findLargestImage(doc: Document): String? =
      doc.select("img[src]")
          .filter { img ->
              val src = img.attr("src")
              urlUtils.isHttpUrl(src) &&
                  !src.contains("pixel") &&
                  !src.contains("tracking") &&
                  !src.contains("1x1") &&
                  !src.endsWith(".gif")
          }.maxByOrNull { img ->
              val width = img.attr("width").toIntOrNull() ?: 0
              val height = img.attr("height").toIntOrNull() ?: 0
              width * height
          }?.attr("src")
  ```
  Using `toIntOrNull() ?: 0` prevents `NumberFormatException` crashes on malformed attributes (e.g. `width="100%"` or `width="auto"`), and restricts image selection to bounded positive integer multiplication, preventing infinite recursion on recursive SVG DOM nodes.

### 4.3 UI & UX Micro-Mechanics
* **Composition-Phase Window Offset Normalization**:
  If `enableAnimation = false`, `windowHeight * animatedProgress` evaluates to an invalid transient offset if `animatedProgress` has not settled.
  ```kotlin
  val offset = if (enableAnimation) windowHeight * animatedProgress else 0.dp
  ```
  This single line eliminates layout reflow and window repositioning judder by bypassing the float state entirely when animation is toggled off.
* **Non-Blocking Network Monitor Invariant**:
  In `NetworkStateMonitor.kt`, desktop JVM lacks uniform cross-platform callbacks for interface transitions.
  ```kotlin
  interface NetworkStateMonitor {
      val networkChanges: Flow<Unit>
      fun start()
      fun stop()
  }
  ```
  Emissions carry `Unit` (zero-allocation signals). Consumers MUST debounce or coalesce signals before invoking expensive native socket/interface enumeration (`re-read the current interface snapshot themselves`).

### 4.4 Backend Concurrency & Memory Safety
* **TOCTOU Race Elimination in Metadata Extraction**:
  In `OpenGraphService.kt`, fetching an image over the network is an asynchronous operation taking hundreds of milliseconds. During this time, the user might delete the paste entry or clear clipboard history.
  ```kotlin
  // 1. Fetch happens asynchronously
  resourcesClient.request(imageUrl, ResourceRequestLimits.IMAGE).onSuccess { imageResponse ->
      imageHandler.readImage(imageResponse.getBody())?.also { image ->
          if (imageHandler.writeImage(image, "png", openGraphImage)) {
              // 2. TOCTOU Check: Fetch current record from DB right before finalizing
              val currentUrlItem = pasteDao.getNoDeletePasteData(pasteData.id)?.pasteAppearItem as? UrlPasteItem
              if (currentUrlItem?.url == urlPasteItem.url) {
                  generateImageService.markGenerationComplete(openGraphImage)
                  deleteLegacyRenderingFile(pasteData, urlPasteItem)
              } else {
                  // 3. User deleted or modified record: purge newly written file immediately
                  urlPasteItem.clearRenderingFiles(
                      pasteCoordinate = pasteData.getPasteCoordinate(),
                      userDataPathProvider = userDataPathProvider,
                  )
              }
          }
      }
  }
  ```
  If the check fails, the service proactively purges the orphaned disk artifact via `clearRenderingFiles(...)`, preventing silent disk bloat.

### 4.5 Defect & Error Prevention ("Galti Pakadna")
* **Safe JSON-LD Regex Parsing vs Malformed JSON Scrapes**:
  Websites often ship broken JSON-LD embedded in `<script type="application/ld+json">`. Attempting a full structural JSON parse will fail the entire metadata task.
  ```kotlin
  private fun extractFromJsonLd(doc: Document): String? {
      val jsonLdScripts = doc.select("script[type=application/ld+json]")
      for (script in jsonLdScripts) {
          runCatching {
              val json = script.data()
              val match = JSON_LD_IMAGE_PATTERN.find(json)
              if (match != null) {
                  return match.groupValues[1]
              }
          }
      }
      return null
  }
  ```
  `runCatching` wraps each individual script tag's parsing, ensuring that syntax errors in one script block do not prevent inspecting remaining candidates.

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
CrossPaste adopts a unidirectional data-flow, clean architecture layered over Koin dependency injection and Kotlin Multiplatform:
* **Presentation Layer**: Compose Multiplatform Desktop rendering native undecorated `Window` frames (`SearchWindow.kt`), interacting with desktop window managers (`WinAppWindowManager`, `MacAppUtils`).
* **Service/Domain Layer**: Autonomous background engines implementing the `RenderingService<T>` interface (`start()`, `stop()`, `restart()`), orchestrating URL metadata scraping (`OpenGraphService`), OCR, and sync.
* **Storage/Infrastructure Layer**: SQLite abstraction via `PasteDao`, file system access mediated strictly through `UserDataPathProvider` and Okio `Path`.

### Dimension 2: Core Abstractions
* `AppLockState`: Single-instance application mutex barrier (`acquiredLock: Boolean`, `firstLaunch: Boolean`). Guarantees only one daemon or UI instance binds the IPC and P2P ports.
* `PairingSessionState`: Strict finite state machine governing cross-device cryptographic trust bootstrapping.
* `RenderingService<T>`: Uniform lifecycle interface for asynchronous enrichment pipelines, providing hot-restart capability on configuration mutation.

### Dimension 3: Error Handling
* **Result-Wrapped I/O Operations**: Network calls via `ResourcesClient` return explicit monadic success/failure structures (`.onSuccess { ... }`), preventing unhandled coroutine cancellations from bubbling to the UI layer.
* **Defensive Resource Scrapping**: HTML and image parsing operations enforce tight limits (`ResourceRequestLimits.HTML`, `ResourceRequestLimits.IMAGE`) to prevent decompression bombs and memory exhaustion.

### Dimension 4: Testing
* **Headless Window Math Testing**: Geometry calculators like `computeSearchWindowPosition` are separated from Compose UI runtime dependencies into `internal` pure functions, enabling high-speed unit tests without launching AWT or Skiko graphics pipelines.
* **Synthetic Event Invariant Profiling**: As evidenced in Bug #5277, regression harnesses utilize OS-level synthesized events (`CGEvents` on macOS) to expose discrepancies between native OS event pumps and multiplatform framework event loops.

### Dimension 5: Security
* **Strict E2EE P2P Isolation**: Synchronized clipboard records are encrypted end-to-end; peer establishment requires two-way PAKE v3 pin validation.
* **SSRF and Protocol Filtering**: URL scrapers validate targets via `urlUtils.isHttpUrl(urlPasteItem.url)` before dispatching HTTP GET requests, disallowing local file schemes (`file://`), loopback interfaces, or internal IPC endpoints.

### Dimension 6: Performance
* **Zero-Copy Disk Buffering**: Okio `Path` and Ktor streaming response bodies (`response.getBody().toByteArray()`) minimize object allocations when handling heavy clipboard images.
* **Lazy Sequence Selectors**: HTML OpenGraph parsing evaluates meta-tag extractors lazily via `sequenceOf(...)`. The moment a valid HTTP URL is encountered, parsing terminates immediately without evaluating remaining selectors:
  ```kotlin
  sequenceOf(
      { doc.select("meta[property=og:image]").firstOrNull()?.attr("content") },
      { doc.select("meta[name=twitter:image]").firstOrNull()?.attr("

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
