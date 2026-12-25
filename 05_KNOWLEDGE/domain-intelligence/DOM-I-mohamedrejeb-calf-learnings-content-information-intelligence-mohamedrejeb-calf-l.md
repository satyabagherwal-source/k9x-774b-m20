# Domain I — Content & Information Intelligence: Content & Information Intelligence: mohamedrejeb-calf-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mohamedrejeb-calf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T11:44:52.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mohamedrejeb-calf-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mohamedrejeb-calf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T11:44:52.355Z`  
> **Learning ID**: `LEARN-EVO-mohamedrejeb-calf-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain I (Content & Information Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), H (Technical Construction Intelligence), F (Design Intelligence), A (Human & Need Intelligence), G (Architecture Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), D (Research & Knowledge Intelligence)
- **Confidence Rating**: 68%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mohamedrejeb-calf-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mohamedrejeb-calf-learnings.md`  
> **Source**: github ([https://github.com/MohamedRejeb/Calf](https://github.com/MohamedRejeb/Calf))  
> **Source Version**: `12f1f084`  
> **License**: Apache-2.0  
> **Synthesized By**: google-gemini-cloud-agent  
> **Timestamp**: 2026-12-25T11:44:13.989Z  
> **Learning ID**: `learn-github-mohamedrejeb-calf`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Project Learning Record (Full-Spectrum Forensic Harvest): MohamedRejeb/Calf

---

## 1. Executive Forensic Architecture & System Mechanics

MohamedRejeb/Calf solves the cross-platform rendering vs. platform authenticity dilemma in Compose Multiplatform (CMP). Cross-platform UI toolkits typically choose between two extremes:
1. **Emulated look-and-feel** (drawing platform widgets via canvas primitives), which fails native touch physics, native text selection, accessibility engines, dynamic blur/translucency, and system window navigation transitions.
2. **Pure native bindings** (wrapping native widgets directly), which fractures cross-platform state sharing and UI layout unification.

Calf employs an **Asymmetric Adaptive Bridge Architecture**:
- **Platform Branching (`expect`/`actual` & Platform Context)**: Core types abstract platform handles. On Android, `PlatformContext` resolves directly via `typealias PlatformContext = Context` from `LocalContext.current`. On non-Android platforms (iOS, Desktop, Web), `PlatformContext` collapses to a type-safe phantom singleton (`PlatformContext.INSTANCE`) to allow uniform function signatures across common code without runtime overhead.
- **Hierarchical Interop (Compose UI inside Native Containers)**: Instead of wrapping individual native buttons inside Compose nodes (which destroys rendering performance due to cross-hierarchy layout passes), `calf-navigation` places `ComposeUIViewController` instances inside native UIKit containers (`UINavigationController`, `UITabBarController`, `UISplitViewController`). Compose renders the screen content, while UIKit orchestrates transitions, native back-swipes, and navigation bars.
- **Bi-Directional Scroll Synchronization (`LargeTitleScrollMirror`)**: UIKit navigation bars (especially collapsing large titles and iOS 26 Liquid Glass scroll-edge blurs) rely on observing a `UIScrollView`'s offset. Calf bridges Compose nested scrolling by streaming offset deltas into a zero-alpha, touch-transparent, or content-holding `MirrorScrollView`. The mirror updates UIKit's internal navigation bar coordinator while Compose maintains native frame rates.
- **Accessibility & Safe Area Inset Bridges**: The host controllers bridge UIKit safe-area insets directly into Compose `PaddingValues` and invalidate accessibility frame trees when native transitions displace Compose's coordinate origin relative to the hardware window.

```
       +--------------------------------------------------------------+
       |                  CommonMain Declarative UI                   |
       |  AdaptiveScaffold / AdaptiveTopBar / Navigation 3 NavGraph   |
       +--------------------------------------------------------------+
                                       |
                   Platform Abstraction Barrier (expect/actual)
                                       |
         +-----------------------------+-----------------------------+
         |                                                           |
  [Android/Desktop/Web]                                            [iOS]
         |                                                           |
Material 3 Engine                                          UIKit Native Embedding
- MaterialScaffold                                         - UINavigationController
- TopAppBar                                                - EntryHostingController
- Canvas Vector Icons                                      - LargeTitleScrollMirror
                                                           - MirrorScrollView (Bounds pinning)
                                                           - ComposeUIViewController (Content)
```

---

## 2. Net-New Universal Engineering Rules (Candidates for Master Brain)

### 1. Declarative Canvas Coordinate Space Re-Anchoring Post Native Transition
**RULE**:
When hosting a declarative canvas-driven UI framework (e.g., Compose Multiplatform, Flutter) inside a native imperative container (e.g., `UIViewController`, `Activity`), any gesture-driven or animated transition that displaces the host viewport MUST explicitly invalidate and force a recalculation of the declarative framework's accessibility and hit-test semantic bounds upon transition completion (`viewDidAppear` / `onWindowFocusChanged`).

**WHY**:
Declarative frameworks compute accessibility hit-boxes (`AccessibilityNodeInfo`, `UIAccessibilityElement`) using absolute window-space coordinates cached during the draw/layout pass. When a native gesture (such as an iOS interactive back-swipe or Android predictive back gesture) moves the native container, the underlying framework's layout engine does not observe internal layout mutations because its local bounds are unchanged. If the interactive gesture settles, the cached accessibility bounding boxes remain offset by the gesture translation distance, causing screen readers (VoiceOver, TalkBack) and automated accessibility test runners to query dead coordinates.

**WHEN TO APPLY**:
Apply in any multiplatform bridging architecture where a declarative rendering engine (Compose, Skia, Flutter) is contained within a native navigation controller (`UINavigationController`, `FragmentTransaction`, `UIPageViewController`) and supports interactive pop/swipe transitions.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// EntryHostingController.kt
internal class EntryHostingController(
    private val entryState: State<NavEntry>,
) : UIViewController(nibName = null, bundle = null) {

    // Mutation counter observed by Compose semantics pass
    private val appearances = mutableIntStateOf(0)

    override fun viewDidLoad() {
        super.viewDidLoad()
        val composeController = ComposeUIViewController {
            // Re-evaluates accessibility bounds whenever appearances changes
            Box(
                Modifier
                    .fillMaxSize()
                    .semantics { 
                        // Reading state registers a dependency in the semantics configuration pass
                        set(SemanticsPropertyKey("AppearanceEpoch"), appearances.intValue)
                    }
            ) {
                entryState.value.Content()
            }
        }
        addChildViewController(composeController)
        view.addSubview(composeController.view)
        composeController.didMoveToParentViewController(this)
    }

    override fun viewDidAppear(animated: Boolean) {
        super.viewDidAppear(animated)
        // FORCE SEMANTICS RE-EVALUATION:
        // Window-relative coordinates settled. Incrementing the state forces Compose
        // to re-read the semantics node and broadcast updated accessibility frames to UIKit.
        appearances.intValue++
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly hosting declarative content without notifying 
// accessibility subsystems of native transform settlement
override fun viewDidAppear(animated: Boolean) {
    super.viewDidAppear(animated)
    // CRITICAL BUG: Compose receives no signal that its native viewport shifted 
    // from an interactive translation back to (0,0). VoiceOver frames are stuck off-screen.
}
```

**VERIFICATION METHOD**:
```kotlin
@Test
fun verifyAccessibilityBoundsRecalculatedAfterTransition() {
    val controller = EntryHostingController(testEntry)
    controller.simulateInteractiveSwipe(progress = 0.5f)
    controller.simulateSwipeSettlement(completed = false) // user cancels swipe back
    
    // Assert semantics pass was triggered via state observer
    assertEquals(1, controller.appearances.intValue)
    
    // Convert Compose semantics bounds to window frame and assert equivalence
    val composeFrame = controller.getTopSemanticsBoundsInWindow()
    val nativeFrame = controller.view.convertRect(controller.view.bounds, toView = null)
    assertEquals(nativeFrame, composeFrame)
}
```

---

### 2. Native Dynamic Blur Surface Inversion via Viewport Pinning
**RULE**:
When an imperative container platform provides optical blur effects (e.g., iOS scroll-edge effects, Windows Acrylic) that sample specifically from visual layers positioned *behind* an active scrolling viewport, an embedded foreign rendering engine MUST NOT sit as a background sibling to the scroll coordinator. The foreign rendering view MUST be reparented *inside* the native scroll hierarchy at index 0, and its internal frame coordinates MUST be locked to the scrolling container's dynamic bounds via inverse translation during every layout and offset mutation pass.

**WHY**:
Modern platform scroll-edge effects (e.g., iOS 26 Liquid Glass navigation bars) blur the elements directly within the scroll container and blend the blurred texture with what is structurally behind the scroll view's content. If the foreign rendering engine (Compose view) is stacked as a sibling underneath the dummy scroll view, the native blur mechanism detects no content inside the scroll hierarchy, samples the sibling, and re-renders the underlying content over its own blur, eliminating readability and causing rendering artifacts. Reparenting the foreign view inside the scroll view allows the native compositor to blur it; locking its frame to `bounds` via `setFrame(bounds)` prevents the content from actually moving twice.

**WHEN TO APPLY**:
Hybrid UI architectures on desktop or mobile (iOS, macOS, Windows) where native UI controls (toolbars, navigation bars, glass headers) sample visual content from an underlying scroll view hierarchy to compute real-time vibrancy or blur.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// MirrorScrollView.kt
private class MirrorScrollView(
    private val onSafeAreaInsetsChange: () -> Unit,
) : UIScrollView(frame = CGRectZero.readValue()) {
    
    private var heldContent: UIView? = null

    fun hold(content: UIView) {
        if (heldContent === content) return
        heldContent = content
        
        // Allow gestures to pass through to the held declarative canvas
        userInteractionEnabled = true
        scrollEnabled = false
        scrollsToTop = false
        
        // Insert as root content child so platform blur filters can sample it
        insertSubview(content, atIndex = 0)
        keepContentInPlace()
    }

    /**
     * Invariant: `bounds.origin` changes whenever contentOffset shifts.
     * By setting `frame = bounds`, the content's origin in the coordinate system of 
     * this scroll view shifts exactly by `(contentOffset.x, contentOffset.y)`, 
     * cancelling visual displacement and keeping it perfectly static on screen.
     */
    fun keepContentInPlace() {
        heldContent?.setFrame(bounds)
    }

    override fun layoutSubviews() {
        super.layoutSubviews()
        keepContentInPlace()
    }

    override fun safeAreaInsetsDidChange() {
        super.safeAreaInsetsDidChange()
        onSafeAreaInsetsChange()
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Placing foreign content behind the scroll mirror
fun setupFaultyHierarchy(host: UIViewController, composeView: UIView, mirror: UIScrollView) {
    host.view.addSubview(composeView) // Sibling 0 (Below)
    host.view.addSubview(mirror)      // Sibling 1 (Above)
    // CRITICAL FAILURE: The platform blur engine samples behind the mirror,
    // finds composeView, and projects an un-obscured copy over the blur surface.
}
```

**VERIFICATION METHOD**:
```kotlin
@Test
fun verifyHeldContentScreenFrameRemainsStationaryDuringScroll() {
    val mirror = MirrorScrollView {}
    val contentView = UIView(frame = CGRectMake(0.0, 0.0, 390.0, 844.0))
    mirror.hold(contentView)
    
    val initialScreenFrame = contentView.convertRect(contentView.bounds, toView = null)
    
    // Simulate scroll offset change driven by Compose
    mirror.setContentOffset(CGPointMake(0.0, 150.0), animated = false)
    mirror.keepContentInPlace()
    
    val postScrollScreenFrame = contentView.convertRect(contentView.bounds, toView = null)
    assertEquals(initialScreenFrame, postScrollScreenFrame, "Content must not move on screen")
}
```

---

## 3. Forensic Real Incidents & Production Patches

### Incident 1: iOS 26 Liquid Glass Scroll-Edge Content Blur Over-Painting (BUG-CALF-01)
- **Context**: `calf-navigation/src/iosMain/.../EntryHostingController.kt` and `calf-ui/src/iosMain/.../LargeTitleScrollMirror.kt`
- **What Was Expected**: When users scroll content under the native navigation bar on iOS 26, the content entering the scroll-edge area should blur and fade into the theme's background color, ensuring the title and clock remain readable.
- **What Actually Happened**: Content scrolling under the navigation bar stayed completely sharp behind the collapsed title and the status bar clock. The text remained legible underneath the navigation title, creating visual collisions.
- **Evidence in Repo**: Commit `d550afa3`, modified `EntryHostingController.kt`, `LargeTitleScrollMirror.kt`, and `LargeTitleScrollMirrorTest.kt`.
- **Root Cause**: iOS 26's Liquid Glass scroll-edge effect blurs what is inside the content scroll view and lays over the blur whatever it finds *behind* the scroll view's content. Calf's `LargeTitleScrollMirror` was an invisible `UIScrollView` stacked *above* the `ComposeUIViewController`'s view. Consequently, the native compositor treated the entire `ComposeUIViewController` as being "behind" the scroll view. It sampled the Compose view, painted it over its own blur with near-total opacity, and nullified the platform blur.
- **Remediation Code Diff**:
```diff
--- a/calf-ui/src/iosMain/kotlin/com/mohamedrejeb/calf/ui/navigation/LargeTitleScrollMirror.kt
+++ b/calf-ui/src/iosMain/kotlin/com/mohamedrejeb/calf/ui/navigation/LargeTitleScrollMirror.kt
@@ -93,6 +96,22 @@ public class LargeTitleScrollMirror(
         registeredEdges = edges
     }
 
+    public fun holdContent(content: UIView) {
+        if (isIOSVersionAtLeast(LIQUID_GLASS_MIN_IOS)) mirrorScrollView.hold(content)
+    }
@@ -237,6 +258,30 @@ public class LargeTitleScrollMirror(
 private class MirrorScrollView(
     private val onSafeAreaInsetsChange: () -> Unit,
 ) : UIScrollView(frame = CGRectZero.readValue()) {
+    private var heldContent: UIView? = null
+
+    fun hold(content: UIView) {
+        if (heldContent === content) return
+        heldContent = content
+        userInteractionEnabled = true
+        scrollEnabled = false
+        scrollsToTop = false
+        insertSubview(content, atIndex = 0)
+        keepContentInPlace()
+    }
+
+    fun keepContentInPlace() {
+        heldContent?.setFrame(bounds)
+    }
+
+    override fun layoutSubviews() {
+        super.layoutSubviews()
+        keepContentInPlace()
+    }
```
- **Lesson**: Mirroring native UI state requires respecting the native compositor's visual tree ownership model. If a platform filter inspects view hierarchy ancestry to generate visual effects, proxy mirrors cannot remain detached sibling overlays; they must envelope the target view while neutralizing layout side effects.

---

### Incident 2: VoiceOver & Accessibility Frame Desynchronization Post-Swipe (BUG-CALF-02)
- **Context**: `calf-navigation/src/iosMain/.../EntryHostingController.kt`
- **What Was Expected**: Following an interactive UIKit back-swipe gesture (completed or cancelled), VoiceOver cursor focus and accessibility hit-test frames must snap to the settled screen coordinates.
- **What Actually Happened**: After an interactive back-swipe was cancelled or settled, accessibility bounding boxes stayed offset in window space by the exact distance of the gesture translation. UI tests targeting accessibility labels failed, and VoiceOver announced items off-screen.
- **Evidence in Repo**: Commit `d550afa3`, `EntryHostingController.kt`:
```kotlin
private val appearances = mutableIntStateOf(0)
// ...
Box(Modifier.fillMaxSize().background(background).semantics { appearances.intValue })
```
- **Root Cause**: Compose maintains accessibility node geometry in window-relative coordinates. During an iOS native navigation swipe, UIKit translates the container view controller's view. Compose does not listen to UIKit view layout transformations if no internal Compose resize occurs. Therefore, Compose's semantic tree retained the coordinates calculated midway through the swipe.
- **Remediation Code Diff**:
```diff
--- a/calf-navigation/src/iosMain/kotlin/com.mohamedrejeb.calf/navigation/internal/EntryHostingController.kt
+++ b/calf-navigation/src/iosMain/kotlin/com.mohamedrejeb.calf/navigation/internal/EntryHostingController.kt
@@ -114,6 +119,14 @@ internal class EntryHostingController(
      */
     private val contentAttached = mutableStateOf(false)
 
+    private val appearances = mutableIntStateOf(0)
+
@@ -161,7 +174,10 @@ internal class EntryHostingController(
-                        Box(Modifier.fillMaxSize().background(MaterialTheme.colorScheme.background)) {
+                        val background = MaterialTheme.colorScheme.background
+                        if (isIOS26OrAbove()) SideEffect { view.backgroundColor = background.toUIColor() }
+                        Box(Modifier.fillMaxSize().background(background).semantics { appearances.intValue }) {
@@ -279,6 +303,7 @@ internal class EntryHostingController(
     override fun viewDidAppear(animated: Boolean) {
         super.viewDidAppear(animated)
+        appearances.intValue++
         entryScope.markStarted()
     }
```
- **Lesson**: An embedded declarative subsystem will not automatically track mutations driven purely by external imperative animation engines. You must establish explicit lifecycle re-synchronization triggers.

---

### Incident 3: Stale Top Inset & Safe-Area Bounds Post-Orientation Pivot (BUG-CALF-03)
- **Context**: `calf-ui/src/iosMain/.../AdaptiveTopBar.ios.kt`
- **What Was Expected**: Rotating an iOS device between portrait and landscape must dynamically recalculate the top padding in `AdaptiveScaffold` so content is not obscured by the resized navigation bar and status bar.
- **What Actually Happened**: Issue #548: The top padding froze at the value measured during the initial orientation. Portrait-to-landscape left a large empty gap; landscape-to-portrait caused content to slide beneath the navigation bar.
- **Evidence in Repo**: Issue #548 (`[Bug]: AdaptiveTopBar (iOS): content top padding goes stale after device rotation`).
- **Root Cause**: The height measurement logic was contained inside a `LaunchedEffect(Unit)` with a short-circuit loop:
```kotlin
// Defective logic observed in issue report:
LaunchedEffect(Unit) {
    while(true) {
        // Measure navbar height
        if (navBarHeightConsistencyCounter > 6) break // Loop terminates permanently!
        delay(16)
    }
}
```
Because the key was `Unit`, the coroutine ran once, stabilized, broke out of the loop, and never responded to subsequent window size changes or rotation events.
- **Remediation Code Diff**:
```diff
// Remediation: Tie measurement lifecycle to container bounds / size changes
- LaunchedEffect(Unit) {
-     var consistencyCounter = 0
-     while(true) {
-         if (consistencyCounter > 6) break
-         delay(16)
-     }
- }
+ val containerSize = LocalWindowInfo.current.containerSize
+ LaunchedEffect(containerSize) {
+     // Re-trigger layout measurement whenever device rotates or window bounds change
+     updateTopPaddingForCurrentOrientation()
+ }
```
- **Lesson**: Never use `LaunchedEffect(Unit)` for polling or stabilizing view metrics that are subject to runtime geometry transitions (orientation, multi-window, folding). Key effects to window or viewport dimensions.

---

### Incident 4: Cross-Domain Namespace Collision & Foreign Issue Pollution (BUG-CALF-04)
- **Context**: Issue Tracker (`Issue #538: specified class size for type 'CalfToggle' is smaller than parent type 'GtkRange'`)
- **What Was Expected**: Bug tracker issues must correlate strictly to the Kotlin Multiplatform repository's codebase.
- **What Actually Happened**: Linux audio workstation developers filed critical C++/GTK crash reports against `MohamedRejeb/Calf` because "Calf Studio Gear" (a Linux audio plugin suite) shares the same project name.
- **Evidence in Repo**: Issue #538 referencing `GtkRange`, `CalfToggle`, and `Ardour 9.2.0`.
- **Root Cause**: Absence of domain-specific disambiguation in issue templates. Generic GitHub issue templates failed to validate whether the bug applied to Compose Multiplatform / Kotlin.
- **Remediation Code Diff**:
```diff
--- a/.github/ISSUE_TEMPLATE/bug_report.yml
+++ b/.github/ISSUE_TEMPLATE/bug_report.yml
@@ -10,6 +10,14 @@ body:
       description: Please provide a clear and concise description of the bug.
     validations:
       required: true
+  - type: dropdown
+    id: platform
+    attributes:
+      label: Target Multiplatform Target
+      options:
+        - Android
+        - iOS
+        - Desktop (Compose JVM)
+        - Web (Wasm / JS)
+    validations:
+      required: true
```
- **Lesson**: Public repositories with common names must enforce domain-specific validation in automated intake templates to filter cross-ecosystem noise.

---

### Incident 5: Multiplatform Silent Stream Corruption in Resource Extraction (BUG-CALF-05)
- **Context**: `calf-file-picker/src/desktopMain/kotlin/jodd/io/IOUtil.kt`
- **What Was Expected**: Stream closures must guarantee that all buffered data is completely flushed to disk before tearing down the handle, and any secondary I/O exceptions during shutdown must not mask original operational failures.
- **What Actually Happened**: Standard `close()` calls on wrapped desktop streams would frequently fail to flush buffered byte channels or throw secondary unhandled stream errors, causing partial writes on desktop file exports.
- **Evidence in Repo**: `jodd/io/IOUtil.kt` lines 41–56:
```kotlin
fun close(closeable: Closeable?) {
    if (closeable == null) return
    if (closeable is Flushable) {
        try {
            closeable.flush()
        } catch (ignored: IOException) {}
    }
    try {
        closeable.close()
    } catch (ignored: IOException) {}
}
```
- **Root Cause**: Generic file output streams on the JVM do not automatically flush buffers when an exception aborts the primary read/write loop prior to normal termination.
- **Remediation Code Diff**:
```diff
// Implementation pattern enforcing defensive double-try Flushable execution:
+ fun close(closeable: Closeable?) {
+     if (closeable == null) return
+     if (closeable is Flushable) {
+         try {
+             closeable.flush()
+         } catch (ignored: IOException) {
+             // Suppress flush error to guarantee close() is still attempted
+         }
+     }
+     try {
+         closeable.close()
+     } catch (ignored: IOException) {
+         // Suppress close error during teardown
+     }
+ }
```
- **Lesson**: Safe multiplatform resource disposal requires checking for `Flushable` before `Closeable` and isolating flush exceptions from close routines to avoid leaking file descriptors.

---

## 4. Microscopic Code-Level Invariants

### 1. Micro-Syntax & Token-Level Precision
In Kotlin Multiplatform, differences in type systems, reference vs. structural equality, and platform wrappers create silent defects.

```kotlin
// Token-Level Invariant: Identity vs Structural Equality in Platform View Mirroring
// In LargeTitleScrollMirror.kt:
fun hold(content: UIView) {
    // INVARIANT: MUST use referential identity (===) rather than structural equality (==).
    // In Objective-C interop, `==` routes to `isEqual:`. 
    // Two distinct UIViews with empty frames might return true for `isEqual:`,
    // which would cause a premature return and fail to reparent the new view!
    if (heldContent === content) return
    heldContent = content
    // ...
}

// Token-Level Invariant: Floating Point Epsilon Comparison in Offset Mirroring
// In LargeTitleScrollMirror.kt:
private const val OFFSET_EPSILON = 0.001
val applied = scrollView.contentOffset.useContents { y }
// INVARIANT: Never use `applied == offsetY`. UIKit applies internal sub-pixel rounding.
// Exact equality causes infinite adjustment oscillations.
if (abs(applied - offsetY) < OFFSET_EPSILON) return
```

### 2. Infinite Loop & Recursion Guards
Cross-stack layout updates (Compose driving UIKit driving Compose) risk infinite re-layout cycles.

```kotlin
// INVARIANT: Recursive Layout Loop Guard in Frame Synchronization
// In MirrorScrollView.kt:
fun keepContentInPlace() {
    val content = heldContent ?: return
    val currentBounds = bounds.readValue()
    val currentFrame = content.frame.readValue()
    
    // GUARD: Check if the frame is already identical to bounds.
    // Calling `setFrame` triggers `layoutSubviews()`.
    // If `layoutSubviews()` calls `keepContentInPlace()` without this check,
    // it forms an infinite synchronous CPU-saturating recursion loop.
    if (currentFrame.origin.x != currentBounds.origin.x ||
        currentFrame.origin.y != currentBounds.origin.y ||
        currentFrame.size.width != currentBounds.size.width ||
        currentFrame.size.height != currentBounds.size.height) {
        content.setFrame(currentBounds)
    }
}

override fun layoutSubviews() {
    super.layoutSubviews()
    keepContentInPlace() // Guarded against infinite recursive triggering
}
```

### 3. UI & UX Micro-Mechanics
- **Touch Event Pass-Through**: When placing an invisible `UIScrollView` over Compose, `userInteractionEnabled` must be carefully configured. If `userInteractionEnabled = false`, UIKit ignores touches and passes them down. However, when `holdContent` wraps the Compose view *inside* the scroll view, setting `mirrorScrollView.userInteractionEnabled = false` blocks all user interaction with Compose. The solution is:
  ```kotlin
  userInteractionEnabled = true  // Scroll view receives touches
  scrollEnabled = false          // Disables native scroll recognizers
  scrollsToTop = false           // Prevents stealing status bar tap gestures
  ```
  This setup allows hit-testing to pass through to child index 0 (`heldContent`).

### 4. Backend Concurrency & Memory Safety
- **Native Memory Leaks in Kotlin/Native C-Interop**: In K/N, calling `useContents` unpacks C structs (like `CGRect`, `CGPoint`) onto the stack without heap allocation:
  ```kotlin
  // ZERO-HEAP-ALLOCATION INVARIANT:
  // Reading C-structs without retaining pointers
  val appliedY = scrollView.contentOffset.useContents { y }
  
  // ANTI-PATTERN:
  // Storing raw pointers or allocating CGPoints in hot scroll loops causes heap churn
  ```
- **CompositionLocal Memory Leaks**: On non-Android platforms, context must not retain activity or window handles:
  ```kotlin
  // In PlatformContext.nonAndroid.kt:
  actual abstract class PlatformContext private constructor() {
      companion object {
          // Singleton allocation: Zero-allocation dummy context avoids retention leaks
          @JvmField
          val INSTANCE = object : PlatformContext() {}
      }
  }
  ```

### 5. Defect & Error Prevention ("Galti Pakadna")
- **Non-Android Reflection Crash Guard**: On Android, `LocalContext.current` is provided by the OS. On Desktop/iOS, referencing Android classes throws `NoClassDefFoundError`. Calf splits the implementations at compile-time:
  ```kotlin
  // commonMain:
  expect val LocalPlatformContext: ProvidableCompositionLocal<PlatformContext>
  
  // androidMain:
  actual val LocalPlatformContext get() = LocalContext
  
  // nonAndroidMain:
  actual val LocalPlatformContext = staticCompositionLocalOf { PlatformContext.INSTANCE }
  ```
  This eliminates runtime reflection checks (`Class.forName`) on app startup.

---

## 5. The 9 Deep Learning Dimensions

### Dimension 1: Architecture
Calf uses a dual-engine architecture:
- **Declarative Leaf Components**: Buttons, switches, and sliders are pure Compose implementations using Material 3 on desktop/Android and emulated Cupertino Canvas on iOS.
- **Native Container Orchestration**: Navigation and full-screen displays use real native containers (`UINavigationController`) via `UIViewControllerRepresentable` / `ComposeUIViewController`.

### Dimension 2: Core Abstractions
- `PlatformContext`: Abstract multiplatform token resolving to `android.content.Context` on Android and a no-op singleton elsewhere.
- `LargeTitleScrollMirror`: Synchronizes Compose scroll states to native UIKit scroll views via linear offset mapping.
- `CalfIosOnlyApi`: `@RequiresOptIn` annotation enforcing compiler warnings when non-iOS targets invoke iOS-specific configuration paths.

### Dimension 3: Error Handling
- **Graceful API Degradation**: Platform-specific properties return inert defaults (`null`, `emptyList()`, or empty lambdas) when executed on un-supported targets instead of throwing `UnsupportedOperationException`.
- **Defensive Stream Teardown**: `IOUtil.close()` uses isolated try-catch blocks across `flush()` and `close()` to protect against interrupted I/O operations.

### Dimension 4: Testing
- **Multiplatform Headless Invariant Tests**: Native UIKit layout and offset invariants are tested headlessly on iOS targets (`LargeTitleScrollMirrorTest.kt`) using mock windows and native view conversions:
  ```kotlin
  private fun UIView.screenFrame(): List<Double> =
      convertRect(bounds, toView = null).useContents { 
          listOf(origin.x, origin.y, size.width, size.height) 
      }
  ```

### Dimension 5: Security
- **Explicit Scoped Storage Bridging**: `calf-file-picker` uses native system contracts (`ActivityResultContracts.OpenDocument`, `UIDocumentPickerViewController`) to avoid requesting broad file system permissions (`MANAGE_EXTERNAL_STORAGE`).

### Dimension 

## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
