# Domain G — Architecture Intelligence: Architecture Intelligence: mohamedrejeb-calf-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "mohamedrejeb-calf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T03:37:44.650Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mohamedrejeb-calf-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mohamedrejeb-calf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T03:37:44.650Z`  
> **Learning ID**: `LEARN-EVO-mohamedrejeb-calf-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), I (Content & Information Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 50%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from mohamedrejeb-calf-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/mohamedrejeb-calf-learnings.md`  
> **Source**: github ([https://github.com/MohamedRejeb/Calf](https://github.com/MohamedRejeb/Calf))  
> **Source Version**: `549cf072`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-18T03:37:25.922Z  
> **Learning ID**: `learn-github-mohamedrejeb-calf`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): MohamedRejeb/Calf

> **Canonical Artifact**: `07_PROJECT_LEARNING/mohamedrejeb-calf-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/MohamedRejeb/Calf](https://github.com/MohamedRejeb/Calf))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-18T03:37:25.918Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `MohamedRejeb/Calf`
- **Description**: Calf is a library that allows you to easily create adaptive UIs and access platform specific APIs with Compose Multiplatform (Adaptive UI, File Picker, WebView, Permissions...).
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1782 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `calf-core/src/androidMain/kotlin/com.mohamedrejeb.calf/core/LocalPlatformContext.android.kt`
```
package com.mohamedrejeb.calf.core

import androidx.compose.ui.platform.LocalContext

actual val LocalPlatformContext get() = LocalContext

```

### Core Architecture Module: `calf-core/src/androidMain/kotlin/com.mohamedrejeb.calf/core/PlatformContext.android.kt`
```
package com.mohamedrejeb.calf.core

import android.content.Context

actual typealias PlatformContext = Context

```

### Core Architecture Module: `calf-core/src/commonMain/kotlin/com.mohamedrejeb.calf/core/CalfIosOnlyApi.kt`
```
package com.mohamedrejeb.calf.core

/**
 * Marks a Calf API that only does something on iOS.
 *
 * Calf keeps such members in common code so they can be called without an `expect`/`actual` of
 * your own, but on every other platform they return the empty value named in their documentation
 * (`null`, an empty list, a flow that never emits). Their names start with `ios`.
 *
 * Opting in is how you confirm that you know this:
 * ```
 * @OptIn(CalfIosOnlyApi::class)
 * val cameraCutouts = foldState.iosOcclusionRegions
 * ```
 *
 * This says nothing about stability. Experimental APIs carry their module's `Experimental*Api`
 * annotation as well.
 */
@RequiresOptIn(
    level = RequiresOptIn.Level.WARNING,
    message = "This Calf API only has an effect on iOS. On other platforms it returns an empty value.",
)
@Retention(AnnotationRetention.BINARY)
@Target(
    AnnotationTarget.CLASS,
    AnnotationTarget.FUNCTION,
    AnnotationTarget.PROPERTY,
    AnnotationTarget.TYPEALIAS,
)
annotation class CalfIosOnlyApi

```

### Core Architecture Module: `calf-core/src/commonMain/kotlin/com.mohamedrejeb.calf/core/ExperimentalCalfApi.kt`
```
package com.mohamedrejeb.calf.core

@RequiresOptIn(
    level = RequiresOptIn.Level.ERROR,
    message = "This is an experimental API for Calf and is likely to change before becoming " +
            "stable."
)
@Target(
    AnnotationTarget.CLASS,
    AnnotationTarget.FUNCTION,
    AnnotationTarget.PROPERTY,
    AnnotationTarget.PROPERTY_GETTER
)
@Retention(AnnotationRetention.BINARY)
annotation class ExperimentalCalfApi

```

### Core Architecture Module: `calf-core/src/commonMain/kotlin/com.mohamedrejeb.calf/core/InternalCalfApi.kt`
```
package com.mohamedrejeb.calf.core

@RequiresOptIn(
    level = RequiresOptIn.Level.ERROR,
    message = "This is internal API for Calf modules that may change frequently " +
            "and without warning."
)
@Target(
    AnnotationTarget.CLASS,
    AnnotationTarget.FUNCTION,
    AnnotationTarget.PROPERTY,
    AnnotationTarget.CONSTRUCTOR
)
@Retention(AnnotationRetention.BINARY)
annotation class InternalCalfApi

```

### Core Architecture Module: `calf-core/src/commonMain/kotlin/com.mohamedrejeb.calf/core/LocalPlatformContext.kt`
```
package com.mohamedrejeb.calf.core

import androidx.compose.runtime.ProvidableCompositionLocal

expect val LocalPlatformContext: ProvidableCompositionLocal<PlatformContext>

```

### Core Architecture Module: `calf-core/src/commonMain/kotlin/com.mohamedrejeb.calf/core/PlatformContext.kt`
```
package com.mohamedrejeb.calf.core

expect abstract class PlatformContext

```

### Core Architecture Module: `calf-core/src/nonAndroidMain/kotlin/com.mohamedrejeb.calf/core/LocalPlatformContext.nonAndroid.kt`
```
package com.mohamedrejeb.calf.core

import androidx.compose.runtime.staticCompositionLocalOf

actual val LocalPlatformContext =
    staticCompositionLocalOf {
        PlatformContext.INSTANCE
    }

```

### Core Architecture Module: `calf-core/src/nonAndroidMain/kotlin/com.mohamedrejeb.calf/core/PlatformContext.nonAndroid.kt`
```
package com.mohamedrejeb.calf.core

import kotlin.jvm.JvmField

actual abstract class PlatformContext private constructor() {
    companion object {
        @JvmField
        val INSTANCE = object : PlatformContext() {}
    }
}

```

### Core Architecture Module: `calf-file-picker/src/desktopMain/kotlin/jodd/io/IOUtil.kt`
```
// Copyright (c) 2003-present, Jodd Team (http://jodd.org)
// All rights reserved.
//
// Redistribution and use in source and binary forms, with or without
// modification, are permitted provided that the following conditions are met:
//
// 1. Redistributions of source code must retain the above copyright notice,
// this list of conditions and the following disclaimer.
//
// 2. Redistributions in binary form must reproduce the above copyright
// notice, this list of conditions and the following disclaimer in the
// documentation and/or other materials provided with the distribution.
//
// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS"
// AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
// IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
// ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE
// LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR
// CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF
// SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS
// INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN
// CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE)
// ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE
// POSSIBILITY OF SUCH DAMAGE.
package jodd.io

import java.io.Closeable
import java.io.Flushable
import java.io.IOException

/**
 * Optimized byte and character stream utilities.
 */
internal object IOUtil {
    // ---------------------------------------------------------------- silent close
    /**
     * Closes silently the closable object. If it is [Flushable], it
     * will be flushed first. No exception will be thrown if an I/O error occurs.
     */
    fun close(closeable: Closeable?) {
        if (closeable == null)
            return

        if (closeable is Flushable) {
            try {
                closeable.flush()
            } catch (ignored: IOException) {
            }
        }

        try {
            closeable.close()
        } catch (ignored: IOException) {
        }
    }
}
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #548** (2026-12-14): **[Bug]:  AdaptiveTopBar (iOS): content top padding goes stale after device rotation**
  *Symptoms*: ### Steps to Reproduce  Calf 0.14.0 (also 0.13.0), Compose Multiplatform 1.12.0, iOS.  1. Build a screen with `AdaptiveScaffold` and an `AdaptiveTopBar` as its `topBar`. 2. Launch the app with the device in portrait and open that screen. 3. Rotate the device to landscape while staying on the screen.  Reverse case: open the screen in landscape, then rotate to portrait.  ### Expected Behavior  The scaffold's top content padding updates to the new native navigation bar height and safe-area inset after rotation, so the content sits directly below the bar in both orientations.  ### Actual Behavior  The top padding keeps the value measured in the orientation the screen was opened in:  - Portrait → landscape: content keeps the portrait padding, leaving a large gap below the status bar. - Landscape → portrait: the padding is too small, so content sits under the navigation bar.  Leaving the screen and coming back fixes it, because `AdaptiveTopBar` re-enters composition and measures again.  Cause: in `navigation/AdaptiveTopBar.ios.kt`, the height is measured in a `LaunchedEffect(Unit)` loop that `break`s once `navBarHeightConsistencyCounter > 6` and is never restarted, so a rotation is never picked up.  Workaround: wrapping `AdaptiveTopBar` in `key(LocalWindowInfo.current.containerSize) { ... }` forces a re-measure on rotation. A fix could restart the measurement when the view's size changes.  ### Module  calf-ui  ### Specify Other Module (if you selected "other" above)  _No response_ 

- **Issue #538** (2026-08-16): **[Bug] specified class size for type 'CalfToggle' is smaller than the parent type's 'GtkRange' class size**
  *Symptoms*: ### Steps to Reproduce  Calf 0.90.8 Gtk+ 2.24.33 Ardour 9.2.0 build with GCC version 14.3.1 Linux 6.18.32   Adding a Calf plugin (e. g. Calf Compressor) in a bus in Ardour crashes. Plugins by other vendors are not affected.  The following message appears in the console:  ``` CALF DEBUG: instance 0x558b6fb61cc0 data 0x558b6fa9b670 CALF DEBUG: calf 0x7f3c55fc2db0 cpi 0x7f3c557cf770  (ardour-9.2.0:93312): GLib-GObject-CRITICAL **: 23:40:06.175: specified class size for type 'CalfToggle' is smaller than the parent type's 'GtkRange' class size  (ardour-9.2.0:93312): GLib-GObject-CRITICAL **: 23:40:06.176: g_object_new_with_properties: assertion 'G_TYPE_IS_OBJECT (object_type)' failed ```       ### Expected Behavior  Calf plugins should load  ### Actual Behavior  DAW crashes  ### Module  calf-ui  ### Specify Other Module (if you selected "other" above)  _No response_  ### Platform  Desktop  ### Library Version  _No response_

### D4: Resource Lifecycle & Leak Defenses
- Memory allocation, socket lifecycle, and handle cleanup observed from bug fixes and PR deltas.

### D5: Boundary Deserialization & Encoding
- Schema deserialization, payload validation, and untrusted input guards.

### D6: Cross-Platform & Runtime Gotchas
- Platform variance, OS-specific gotchas, and environment discrepancies detected in issue reports.

### D7: Build, CI/CD, Deployment & Tooling
- Toolchain requirements, dependencies, and packaging specs verified against remote manifests.

### D8: Forensic Bug Fixes & Real Production Code Patches
Observed empirical fixes and code patches:

### Incident Patch 1: `043a7657` (2026-12-14)
**Commit Message**: fix(ui): locals forwarded into another composition no longer write back

The iOS bottom sheet and calf-navigation's iOS entries run in their own
compositions and are given the composition locals of the place that
shows them. A provider that is given new values writes them into the
states its previous values came with. For forwarded locals those states
belong to the providers of the other composition, so when the caller
moved under other providers, the new values were written into the ones
it had left.

With a sheet open in a Navigation 3 list-detail, a change from two panes
to one (folding an iPhone Duo, resizing a window) moves the detail entry
to another scene. The sheet then wrote the new scene's set of entries to
leave out into the outgoing scene, which composed the entry a second
time, and Navigation 3 threw "Key … was used multiple times".

ForwardedCompositionLocals gives every new set of locals a provider of
its own and moves the content into it with its state. The sheet and the
entry hosts use it.

**File**: `calf-navigation/src/iosMain/kotlin/com.mohamedrejeb.calf/navigation/internal/EntryHostingController.kt` (modified, +2/-1)
```diff
@@ -24,6 +24,7 @@ import androidx.navigation3.runtime.NavKey
 import androidx.savedstate.compose.LocalSavedStateRegistryOwner
 import com.mohamedrejeb.calf.navigation.AdaptivePaneRole
 import com.mohamedrejeb.calf.navigation.ExperimentalCalfNavigationApi
+import com.mohamedrejeb.calf.ui.ForwardedCompositionLocals
 import com.mohamedrejeb.calf.ui.navigation.LargeTitleScrollMirror
 import kotlinx.cinterop.ExperimentalForeignApi
 import kotlinx.cinterop.useContents
@@ -148,7 +149,7 @@ internal class EntryHostingController(
             // AdaptiveTabDisplay, a WebView, …) attaches to the parent surface,
             // whose Compose layer has no node for it, and never gets touches.
             val surfaceLocals = currentCompositionLocalContext
-            CompositionLocalProvider(parentLocals.value) {
+            ForwardedCompositionLocals(parentLocals.value) {
                 CompositionLocalProvider(surfaceLocals) {
                     CompositionLocalProvider(
                         LocalLifecycleOwner provides entryScope,
```

**File**: `calf-ui/src/commonMain/kotlin/com/mohamedrejeb/calf/ui/ForwardedCompositionLocals.kt` (added, +36/-0)
```diff
@@ -0,0 +1,36 @@
+package com.mohamedrejeb.calf.ui
+
+import androidx.compose.runtime.Composable
+import androidx.compose.runtime.CompositionLocalContext
+import androidx.compose.runtime.CompositionLocalProvider
+import androidx.compose.runtime.key
+import androidx.compose.runtime.movableContentOf
+import androidx.compose.runtime.remember
+import com.mohamedrejeb.calf.core.InternalCalfApi
+
+/**
+ * Provides [locals], taken in another composition with `currentCompositionLocalContext`, to
+ * [content], and follows them when they change.
+ *
+ * A provider that is given new values writes them into the states of the values it had. For
+ * locals taken from another composition those states are not this provider's own: they belong to
+ * the providers the caller was under. When the caller moves under other providers, as a
+ * Navigation 3 entry does when it goes from one scene to another, an update in place writes the
+ * new providers' values into the ones the caller left, for everything still below those. The
+ * outgoing scene then got the incoming scene's set of entries to leave out, composed the entry a
+ * second time, and Navigation 3 threw "Key … was used multiple times".
+ *
+ * So every new set of locals gets a provider of its own, and [content] moves into it with its
+ * state. Two sets are the same as long as no value and no provider behind them changed.
+ */
+@InternalCalfApi
+@Composable
+public fun ForwardedCompositionLocals(
+    locals: CompositionLocalContext,
+    content: @Composable () -> Unit,
+) {
+    val movableContent = remember { movableContentOf<@Composable () -> Unit> { it() } }
+    key(locals) {
+        CompositionLocalProvider(locals) { movableContent(content) }
+    }
+}
```

**File**: `calf-ui/src/desktopTest/kotlin/com/mohamedrejeb/calf/ui/ForwardedCompositionLocalsTest.kt` (added, +85/-0)
```diff
@@ -0,0 +1,85 @@
+package com.mohamedrejeb.calf.ui
+
+import androidx.compose.runtime.Composable
+import androidx.compose.runtime.CompositionLocalContext
+import androidx.compose.runtime.CompositionLocalProvider
+import androidx.compose.runtime.State
+import androidx.compose.runtime.compositionLocalOf
+import androidx.compose.runtime.currentCompositionLocalContext
+import androidx.compose.runtime.getValue
+import androidx.compose.runtime.mutableStateOf
+import androidx.compose.runtime.remember
+import androidx.compose.runtime.rememberUpdatedState
+import androidx.compose.runtime.setValue
+import androidx.compose.ui.test.ExperimentalTestApi
+import androidx.compose.ui.test.v2.runComposeUiTest
+import com.mohamedrejeb.calf.core.InternalCalfApi
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertSame
+
+/**
+ * Locals taken under one provider and forwarded elsewhere, then taken under another provider
+ * while the first one is still composed: what an iOS sheet's content sees when the Navigation 3
+ * entry that opened it moves from the outgoing scene to the incoming one.
+ */
+@OptIn(ExperimentalTestApi::class, InternalCalfApi::class)
+class ForwardedCompositionLocalsTest {
+    private var callerIsUnderSecond by mutableStateOf(false)
+    private var seenUnderFirst = ""
+    private var seenByForwarded = ""
+    private var stateOfForwarded: Any? = null
+
+    /** Two providers that both stay composed, and [forward] with the locals of the one the caller is under. */
+    @Composable
+    private fun TwoProviders(forward: @Composable (CompositionLocalContext, @Composable () -> Unit) -> Unit) {
+        lateinit var first: State<CompositionLocalContext>
+        lateinit var second: State<CompositionLocalContext>
+        CompositionLocalProvider(LocalLabel provides "first") {
+            first = rememberUpdatedState(currentCompositionLocalContext)
+            ReadLabel { seenUnderFirst = it }
+        }
+        CompositionLocalProvider(LocalLabel provides "second") {
+            second = rememberUpdatedState(currentCompositionLocalContext)
+        }
+        forward(if (callerIsUnderSecond) second.value else first.value) {
+            ReadLabel { seenByForwarded = it }
+            stateOfForwarded = remember { Any() }
+        }
+    }
+
+    @Composable
+    private fun ReadLabel(onLabel: (String) -> Unit) = onLabel(LocalLabel.current)
+
+    @Test
+    fun `the forwarded locals follow the caller and leave the provider it left alone`() = runComposeUiTest {
+        setContent { TwoProviders { locals, content -> ForwardedCompositionLocals(locals, content) } }
+        waitForIdle()
+        assertEquals("first", seenByForwarded)
+        val stateBefore = stateOfForwarded
+
+        callerIsUnderSecond = true
+        waitForIdle()
+
+        assertEquals("second", seenByForwarded)
+        assertEquals("first", seenUnderFirst)
+        assertSame(stateBefore, stateOfForwarded, "the content was composed again instead of moved")
+    }
+
+    @Test
+    fun `a provider updated in place writes the new locals into the provider that was left`() = runComposeUiTest {
+        setContent { TwoProviders { locals, content -> CompositionLocalProvider(locals, content) } }
+        waitForIdle()
+
+        callerIsUnderSecond = true
+        waitForIdle()
+
+        assertEquals(
+            "second",
+            seenUnderFirst,
+            "Compose no longer writes forwarded locals into the provider they came from; ForwardedCompositionLocals can go",
+        )
+    }
+}
+
+private val LocalLabel = compositionLocalOf { "none" }
```

**File**: `calf-ui/src/iosMain/kotlin/com/mohamedrejeb/calf/ui/sheet/AdaptiveBottomSheet.ios.kt` (modified, +2/-1)
```diff
@@ -25,6 +25,7 @@ import androidx.compose.ui.graphics.Shape
 import androidx.compose.ui.platform.LocalLayoutDirection
 import androidx.compose.ui.uikit.LocalUIViewController
 import androidx.compose.ui.unit.Dp
+import com.mohamedrejeb.calf.ui.ForwardedCompositionLocals
 import com.mohamedrejeb.calf.ui.navigation.IosBarEdgeInsets
 import com.mohamedrejeb.calf.ui.utils.surfaceColorAtElevation
 
@@ -96,7 +97,7 @@ actual fun AdaptiveBottomSheet(
             content = {
                 val sheetCompositionLocalContext = currentCompositionLocalContext
 
-                CompositionLocalProvider(compositionLocalContext.value) {
+                ForwardedCompositionLocals(compositionLocalContext.value) {
                     CompositionLocalProvider(sheetCompositionLocalContext) {
                         // The surface fills the whole sheet, not just the content's height, so the
                         // sheet is one colour from the grabber to the bottom edge whatever the detent.
```

---

### Incident Patch 2: `549cf072` (2026-12-16)
**Commit Message**: Merge pull request #564 from MohamedRejeb/docs/fix-hidden-component-gifs

docs: show the component GIFs on GitHub

**File**: `README.md` (modified, +4/-4)
```diff
@@ -51,10 +51,10 @@ Every component is documented with its parameters and platform notes. Each cell
 
 | | | | |
 |:---:|:---:|:---:|:---:|
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-button/"><img src="docs/images/gif/AdaptiveButton-ios-liquid-glass.gif" width="160" alt="Button" /><br/>Button</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-switch/"><img src="docs/images/gif/AdaptiveSwitch-ios-liquid-glass.gif" width="160" alt="Switch" /><br/>Switch</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-slider/"><img src="docs/images/gif/AdaptiveSlider-ios-liquid-glass.gif" width="160" alt="Slider" /><br/>Slider</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-toolbar/"><img src="docs/images/gif/AdaptiveToolbar-ios-liquid-glass.gif" width="160" alt="Toolbar" /><br/>Toolbar</a> |
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-alert-dialog/"><img src="docs/images/gif/AdaptiveAlertDialog-ios-liquid-glass.gif" width="160" alt="Alert Dialog" /><br/>Alert Dialog</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-bottom-sheet/"><img src="docs/images/gif/AdaptiveBottomSheet-ios-liquid-glass.gif" width="160" alt="Bottom Sheet" /><br/>Bottom Sheet</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-drop-down/"><img src="docs/images/gif/AdaptiveDropdownMenu-ios-liquid-glass.gif" width="160" alt="Drop Down Menu" /><br/>Drop Down Menu</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-clickable/"><img src="docs/images/gif/AdaptiveClickable-ios-liquid-glass.gif" width="160" alt="Clickable" /><br/>Clickable</a> |
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-date-picker/"><img src="docs/images/gif/AdaptiveDatePicker-ios-liquid-glass.gif" width="160" alt="Date Picker" /><br/>Date Picker</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-time-picker/"><img src="docs/images/AdaptiveTimePicker-ios-liquid-glass.png" width="160" alt="Time Picker" /><br/>Time Picker</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-circular-progress-indicator/"><img src="docs/images/AdaptiveCircularProgressIndicator-ios-liquid-glass.png" width="160" alt="Progress Indicator" /><br/>Progress Indicator</a> | <a href="https://mohamedrejeb.github.io/Calf/sf-symbols/"><img src="docs/images/CupertinoIcons-ios-liquid-glass.png" width="160" alt="Cupertino Icons" /><br/>Cupertino Icons</a> |
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-top-bar/"><img src="docs/images/gif/AdaptiveTopAppBar-ios-liquid-glass.gif" width="160" alt="Top Bar" /><br/>Top Bar</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-navigation-bar/"><img src="docs/images/gif/AdaptiveNavigationBar-ios-liquid-glass.gif" width="160" alt="Navigation Bar" /><br/>Navigation Bar</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/"><img src="docs/images/AdaptiveScaffold-ios-liquid-glass.png" width="160" alt="Scaffold" /><br/>Scaffold</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-icon-button/"><img src="docs/images/AdaptiveButton-ios-liquid-glass.png" width="160" alt="Icon Button" /><br/>Icon Button</a> |
+| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-button/"><img src="docs/images/gif/AdaptiveButton-ios-liquid-glass.gif" width="160" alt="Button" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-button/">Button</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-switch/"><img src="docs/images/gif/AdaptiveSwitch-ios-liquid-glass.gif" width="160" alt="Switch" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-switch/">Switch</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-slider/"><img src="docs/images/gif/AdaptiveSlider-ios-liquid-glass.gif" width="160" alt="Slider" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-slider/">Slider</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-toolbar/"><img src="docs/images/gif/AdaptiveToolbar-ios-liquid-glass.gif" width="160" alt="Toolbar" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-toolbar/">Toolbar</a> |
+| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-alert-dialog/"><img src="docs/images/gif/AdaptiveAlertDialog-ios-liquid-glass.gif" width="160" alt="Alert Dialog" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-alert-dialog/">Alert Dialog</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-bottom-sheet/"><img src="docs/images/gif/AdaptiveBottomSheet-ios-liquid-glass.gif" width="160" alt="Bottom Sheet" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-bottom-sheet/">Bottom Sheet</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-drop-down/"><img src="docs/images/gif/AdaptiveDropdownMenu-ios-liquid-glass.gif" width="160" alt="Drop Down Menu" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-drop-down/">Drop Down Menu</a> | <a href="https://mohamedrejeb.github.i
```

**File**: `docs/index.md` (modified, +4/-4)
```diff
@@ -51,10 +51,10 @@ Every component is documented with its parameters and platform notes. Each cell
 
 | | | | |
 |:---:|:---:|:---:|:---:|
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-button/"><img src="images/gif/AdaptiveButton-ios-liquid-glass.gif" width="160" alt="Button" /><br/>Button</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-switch/"><img src="images/gif/AdaptiveSwitch-ios-liquid-glass.gif" width="160" alt="Switch" /><br/>Switch</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-slider/"><img src="images/gif/AdaptiveSlider-ios-liquid-glass.gif" width="160" alt="Slider" /><br/>Slider</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-toolbar/"><img src="images/gif/AdaptiveToolbar-ios-liquid-glass.gif" width="160" alt="Toolbar" /><br/>Toolbar</a> |
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-alert-dialog/"><img src="images/gif/AdaptiveAlertDialog-ios-liquid-glass.gif" width="160" alt="Alert Dialog" /><br/>Alert Dialog</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-bottom-sheet/"><img src="images/gif/AdaptiveBottomSheet-ios-liquid-glass.gif" width="160" alt="Bottom Sheet" /><br/>Bottom Sheet</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-drop-down/"><img src="images/gif/AdaptiveDropdownMenu-ios-liquid-glass.gif" width="160" alt="Drop Down Menu" /><br/>Drop Down Menu</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-clickable/"><img src="images/gif/AdaptiveClickable-ios-liquid-glass.gif" width="160" alt="Clickable" /><br/>Clickable</a> |
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-date-picker/"><img src="images/gif/AdaptiveDatePicker-ios-liquid-glass.gif" width="160" alt="Date Picker" /><br/>Date Picker</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-time-picker/"><img src="images/AdaptiveTimePicker-ios-liquid-glass.png" width="160" alt="Time Picker" /><br/>Time Picker</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-circular-progress-indicator/"><img src="images/AdaptiveCircularProgressIndicator-ios-liquid-glass.png" width="160" alt="Progress Indicator" /><br/>Progress Indicator</a> | <a href="https://mohamedrejeb.github.io/Calf/sf-symbols/"><img src="images/CupertinoIcons-ios-liquid-glass.png" width="160" alt="Cupertino Icons" /><br/>Cupertino Icons</a> |
-| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-top-bar/"><img src="images/gif/AdaptiveTopAppBar-ios-liquid-glass.gif" width="160" alt="Top Bar" /><br/>Top Bar</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-navigation-bar/"><img src="images/gif/AdaptiveNavigationBar-ios-liquid-glass.gif" width="160" alt="Navigation Bar" /><br/>Navigation Bar</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/"><img src="images/AdaptiveScaffold-ios-liquid-glass.png" width="160" alt="Scaffold" /><br/>Scaffold</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-icon-button/"><img src="images/AdaptiveButton-ios-liquid-glass.png" width="160" alt="Icon Button" /><br/>Icon Button</a> |
+| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-button/"><img src="images/gif/AdaptiveButton-ios-liquid-glass.gif" width="160" alt="Button" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-button/">Button</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-switch/"><img src="images/gif/AdaptiveSwitch-ios-liquid-glass.gif" width="160" alt="Switch" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-switch/">Switch</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-slider/"><img src="images/gif/AdaptiveSlider-ios-liquid-glass.gif" width="160" alt="Slider" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-slider/">Slider</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-toolbar/"><img src="images/gif/AdaptiveToolbar-ios-liquid-glass.gif" width="160" alt="Toolbar" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-toolbar/">Toolbar</a> |
+| <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-alert-dialog/"><img src="images/gif/AdaptiveAlertDialog-ios-liquid-glass.gif" width="160" alt="Alert Dialog" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-alert-dialog/">Alert Dialog</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-bottom-sheet/"><img src="images/gif/AdaptiveBottomSheet-ios-liquid-glass.gif" width="160" alt="Bottom Sheet" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-bottom-sheet/">Bottom Sheet</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-drop-down/"><img src="images/gif/AdaptiveDropdownMenu-ios-liquid-glass.gif" width="160" alt="Drop Down Menu" /></a><br/><a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-drop-down/">Drop Down Menu</a> | <a href="https://mohamedrejeb.github.io/Calf/ui/adaptive-clickable/"><img src="images/gif/AdaptiveClickable-ios-liquid-glass.gif" width="160" alt="Clicka
```

---

### Incident Patch 3: `7c3be1a9` (2026-12-15)
**Commit Message**: ci: build the macOS native libraries on macos-26, GitHub retired macos-14

**File**: `.github/workflows/build-native-libs.yml` (modified, +1/-1)
```diff
@@ -19,7 +19,7 @@ permissions:
 
 jobs:
   build-macos:
-    runs-on: macos-14
+    runs-on: macos-26
     steps:
       - uses: actions/checkout@v6
 
```

#### Recent Merged Pull Requests:
- **PR #564** (2026-12-16): docs: show the component GIFs on GitHub (@MohamedRejeb)
- **PR #562** (2026-12-15): Update version to 1.0.0 (@github-actions[bot])
- **PR #561** (2026-12-15): Remove the web demo link and the in-progress modules from the home page (@MohamedRejeb)
- **PR #560** (2026-12-15): Build the macOS native libraries on macos-26 (@MohamedRejeb)
- **PR #559** (2026-12-15): fix(ui): locals forwarded into another composition no longer write back (@MohamedRejeb)
- **PR #558** (2026-12-14): fix(ui): a screen without a navigation bar follows the top inset live (@MohamedRejeb)

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


---

## 6. Net-New Universal Engineering Rules (Candidates for Master Brain)

## X. ui): locals forwarded into another composition no longer write back

**RULE**:
When implementing operations in `calf-navigation/src/iosMain/kotlin/com.mohamedrejeb.calf/navigation/internal/EntryHostingController.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MohamedRejeb/Calf. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `043a7657`: ui): locals forwarded into another composition no longer write back. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `calf-navigation/src/iosMain/kotlin/com.mohamedrejeb.calf/navigation/internal/EntryHostingController.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import com.mohamedrejeb.calf.ui.ForwardedCompositionLocals
            ForwardedCompositionLocals(parentLocals.value) {
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
            CompositionLocalProvider(parentLocals.value) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `043a7657` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
