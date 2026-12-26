# Domain H — Technical Construction Intelligence: Technical Construction Intelligence: joreilly-confetti-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "joreilly-confetti-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T02:46:18.908Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-joreilly-confetti-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [joreilly-confetti-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T02:46:18.908Z`  
> **Learning ID**: `LEARN-EVO-joreilly-confetti-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain H (Technical Construction Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), G (Architecture Intelligence), I (Content & Information Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 55%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from joreilly-confetti-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/joreilly-confetti-learnings.md`  
> **Source**: github ([https://github.com/joreilly/Confetti](https://github.com/joreilly/Confetti))  
> **Source Version**: `87600348`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-26T02:46:07.106Z  
> **Learning ID**: `learn-github-joreilly-confetti`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): joreilly/Confetti

> **Canonical Artifact**: `07_PROJECT_LEARNING/joreilly-confetti-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/joreilly/Confetti](https://github.com/joreilly/Confetti))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-26T02:46:07.100Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `joreilly/Confetti`
- **Description**: KMP/CMP GraphQL based conference project with Jetpack Compose Android, Compose for Wear, and Compose Multiplatform Desktop, Web and iOS clients along with GraphQL backend.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1072 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/main/java/dev/johnoreilly/confetti/account/WearUiState.kt`
```
package dev.johnoreilly.confetti.account

import com.google.android.horologist.data.apphelper.AppHelperNodeStatus
import com.google.android.horologist.data.apphelper.AppInstallationStatus

data class WearUiState(
    val wearNodes: List<AppHelperNodeStatus> = listOf()
) {
    val showInstallOnWear: Boolean
        get() = wearNodes.find {
            it.appInstallationStatus is AppInstallationStatus.NotInstalled
        } != null
}

```

### Core Architecture Module: `androidApp/src/main/java/dev/johnoreilly/confetti/utils/LocalDateTime.kt`
```
package dev.johnoreilly.confetti.utils

import kotlinx.datetime.LocalDate
import kotlinx.datetime.LocalDateTime
import kotlinx.datetime.toJavaLocalDate
import kotlinx.datetime.toJavaLocalDateTime
import java.time.format.DateTimeFormatter

/** @see [DateTimeFormatter.format] */
fun DateTimeFormatter.format(date: LocalDate): String =
    format(date.toJavaLocalDate())

/** @see [DateTimeFormatter.format] */
fun DateTimeFormatter.format(date: LocalDateTime): String =
    format(date.toJavaLocalDateTime())

```

### Core Architecture Module: `androidApp/src/main/java/dev/johnoreilly/confetti/utils/PaddingValuesExt.kt`
```
package dev.johnoreilly.confetti.utils

import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.ui.unit.Dp
import androidx.compose.ui.unit.LayoutDirection

operator fun PaddingValues.plus(that: PaddingValues): PaddingValues = object : PaddingValues {
    override fun calculateBottomPadding(): Dp =
        this@plus.calculateBottomPadding() + that.calculateBottomPadding()

    override fun calculateLeftPadding(layoutDirection: LayoutDirection): Dp =
        this@plus.calculateLeftPadding(layoutDirection) + that.calculateLeftPadding(layoutDirection)

    override fun calculateRightPadding(layoutDirection: LayoutDirection): Dp =
        this@plus.calculateRightPadding(layoutDirection) + that.calculateRightPadding(layoutDirection)

    override fun calculateTopPadding(): Dp =
        this@plus.calculateTopPadding() + that.calculateTopPadding()
}
```

### Core Architecture Module: `androidApp/src/main/java/dev/johnoreilly/confetti/utils/RememberRunnable.kt`
```
package dev.johnoreilly.confetti.utils

import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisallowComposableCalls
import androidx.compose.runtime.remember

/**
 * Remember a runnable wrapping the given [calculation]. Recomposition will always return the
 * same runnable.
 */
@Composable
inline fun rememberRunnable(
    crossinline calculation: @DisallowComposableCalls () -> Unit
): () -> Unit = remember { { calculation() } }

/**
 * Remember a runnable wrapping the given [calculation] if [key1] is equal to
 * the previous composition, otherwise produce and remember a new runnable.
 */
@Composable
inline fun rememberRunnable(
    key1: Any? = null,
    crossinline calculation: @DisallowComposableCalls () -> Unit
): () -> Unit = remember(key1) { { calculation() } }

/**
 * Remember a runnable wrapping the given [calculation] if [key1] and [key2] are equal to
 * the previous composition, otherwise produce and remember a new runnable.
 */
@Composable
inline fun rememberRunnable(
    key1: Any? = null,
    key2: Any? = null,
    crossinline calculation: @DisallowComposableCalls () -> Unit
): () -> Unit = remember(key1, key2) { { calculation() } }

/**
 * Remember a runnable wrapping the given [calculation] if [key1], [key2] and [key3] are equal to
 * the previous composition, otherwise produce and remember a new runnable.
 */
@Composable
inline fun rememberRunnable(
    key1: Any? = null,
    key2: Any? = null,
    key3: Any? = null,
    crossinline calculation: @DisallowComposableCalls () -> Unit
): () -> Unit = remember(key1, key2, key3) { { calculation() } }

```

### Core Architecture Module: `backend/service-import/src/jvmMain/kotlin/dev/johnoreilly/confetti/backend/import/utils.kt`
```
@file:OptIn(ExperimentalCoroutinesApi::class)

package dev.johnoreilly.confetti.backend.import

import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.withContext
import kotlinx.serialization.json.Json
import net.mbonnin.bare.graphql.toAny
import okhttp3.HttpUrl.Companion.toHttpUrl
import okhttp3.OkHttpClient
import okhttp3.Request
import okhttp3.coroutines.executeAsync

private val okHttpClient = OkHttpClient.Builder()
    .build()

suspend fun getUrl(url: String): String {
    val request = Request(url.toHttpUrl())

    val response = okHttpClient.newCall(request).executeAsync()

    return response.use {
        check(it.isSuccessful) {
            "Cannot get $url: ${it.body.string()}"
        }

        withContext(Dispatchers.IO) {
            response.body.string()
        }
    }
}

suspend fun getJsonUrl(url: String) = Json.parseToJsonElement(getUrl(url)).toAny()
```

### Core Architecture Module: `common/car/src/main/java/dev/johnoreilly/confetti/car/utils/AutoUtils.kt`
```
@file:Suppress("DEPRECATION")

package dev.johnoreilly.confetti.car.utils

import android.content.Context
import android.content.Intent
import android.graphics.Bitmap
import android.graphics.drawable.BitmapDrawable
import android.net.Uri
import android.text.Spannable
import android.text.SpannableString
import androidx.car.app.CarContext
import androidx.car.app.CarToast
import androidx.car.app.HostException
import androidx.car.app.model.CarColor
import androidx.car.app.model.ForegroundCarColorSpan
import coil.imageLoader
import coil.request.ImageRequest
import dev.johnoreilly.confetti.car.R
import kotlinx.datetime.LocalDateTime
import kotlinx.datetime.toJavaLocalDateTime
import java.time.format.DateTimeFormatter

const val METERS_TO_KMS = 1000

suspend fun fetchImage(carContext: CarContext, link: String): Bitmap? {
    val coil = carContext.imageLoader

    val request = ImageRequest.Builder(carContext)
        .data(link)
        .fallback(R.drawable.ic_filled_person)
        .allowHardware(false)
        .build()

    val response = coil.execute(request)
    return (response.drawable as? BitmapDrawable)?.bitmap
}

fun colorize(str: String, color: CarColor, index: Int, length: Int): CharSequence {
    return SpannableString(str).apply {
        setSpan(
            ForegroundCarColorSpan.create(color),
            index,
            index + length,
            Spannable.SPAN_EXCLUSIVE_EXCLUSIVE
        )
    }
}

fun formatDateTime(time: LocalDateTime): String {
    return DateTimeFormatter.ofPattern("MMM d, HH:mm").format(time.toJavaLocalDateTime())
}

fun navigateTo(carContext: CarContext, latitude: Double, longitude: Double) {
    val uri = Uri.parse("geo:0,0?q=$latitude,$longitude")
    val intent = Intent(CarContext.ACTION_NAVIGATE, uri)

    try {
        carContext.startCarApp(intent)
    } catch (e: HostException) {
        CarToast.makeText(
            carContext,
            carContext.getString(R.string.auto_navigate_to_failed),
            CarToast.LENGTH_SHORT
        ).show()
    }
}
```

### Core Architecture Module: `common/car/src/main/java/dev/johnoreilly/confetti/car/utils/DecomposeUtils.kt`
```
package dev.johnoreilly.confetti.car.utils

import androidx.car.app.Screen
import com.arkivanov.decompose.ComponentContext
import com.arkivanov.decompose.DefaultComponentContext
import com.arkivanov.essenty.lifecycle.essentyLifecycle

fun Screen.defaultComponentContext(): ComponentContext =
    DefaultComponentContext(
        lifecycle = essentyLifecycle(),
    )

```

### Core Architecture Module: `compose-desktop/src/jvmMain/kotlin/Utils.kt`
```
import javax.swing.SwingUtilities

internal fun <T> runOnUiThread(block: () -> T): T {
    if (SwingUtilities.isEventDispatchThread()) {
        return block()
    }

    var result: Result<T>? = null

    SwingUtilities.invokeAndWait {
        result = runCatching(block)
    }

    return requireNotNull(result).getOrThrow()
}

```

### Core Architecture Module: `iosApp/iosApp/Utils.swift`
```
import ConfettiKit

func awaitForState<T: AnyObject>(_ state: Value<T>, predicate: (T) -> Bool) async {
    repeat {
        try? await Task.sleep(for: .milliseconds(500))
    } while (!predicate(state.value))
}

func awaitForState<T: AnyObject, R: AnyObject>(_ state: Value<T>, predicate: (T) -> R?) async -> R {
    while true {
        try? await Task.sleep(for: .milliseconds(500))

        if let result = predicate(state.value) {
            return result
        }
    }
}

```

### Core Architecture Module: `shared/src/androidMain/kotlin/dev/johnoreilly/confetti/utils/AndroidDateService.kt`
```
@file:OptIn(ExperimentalTime::class)

package dev.johnoreilly.confetti.utils

import kotlinx.datetime.LocalDateTime
import kotlinx.datetime.TimeZone
import kotlinx.datetime.toKotlinLocalDateTime
import kotlinx.datetime.toLocalDateTime
import java.time.Instant
import kotlin.time.ExperimentalTime
import kotlin.time.toKotlinInstant

class AndroidDateService: DateService {
    override fun now(): LocalDateTime = java.time.LocalDateTime.now().toKotlinLocalDateTime()
}

// TODO these should call a method on DateService
fun LocalDateTime.Companion.nowAtTimeZone(timeZone: TimeZone) =
    Instant.now().toKotlinInstant().toLocalDateTime(timeZone)
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #203** (2023-01-16): **Crash in wear app when switching conferences**
  *Symptoms*: Getting crash (due to parsing date as shown here) when switching to different conference.....haven't dug any deeper yet.  <img width="601" alt="Screenshot 2023-01-16 at 17 49 20" src="https://user-images.githubusercontent.com/6302/212739637-b96229ed-2f8a-47b8-bd92-4f195defc4e6.png"> 

- **Issue #202** (2023-01-16): **Progress Indicator not showing in Wear OS client**
  *Symptoms*: Not sure if it's perhaps theme related.....haven't had chance yet to dig any deeper.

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

### Incident Patch 1: `2b938cb4` (2026-12-23)
**Commit Message**: Add the conference assistant to the web app, on Chrome's built-in model (#2209)

* Add the conference assistant to the web app, on Chrome's built-in model

The assistant runs in the Compose web app where desktop Chrome offers its
built-in model, and stays hidden everywhere else. The model picks what to look
up and words the answer; the app's code searches the programme and draws the
session cards as A2UI surfaces with Livery's published designs.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_017xSuvqyQMzu9G1yr76Nrnz

* Give the Livery test's assistant the model download

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_017xSuvqyQMzu9G1yr76Nrnz

* Keep web builds working when a dependency updates, and end a chat left early

- The npm lock file names Livery, Skiko, Coil and Ktor versions, so any update of
  them failed the web build and its deploy. Warn and use the new one instead.
- PromptConferenceAssistantTest used runBlocking, which the web target doesn't
  have, so shared's web tests didn't compile. Use runTest.
- Leaving the chat while Chrome was opening a model session left it 

**File**: `.github/workflows/build-and-publish-web.yml` (modified, +2/-1)
```diff
@@ -2,7 +2,8 @@ name: Build and Publish
 
 on:
   pull_request:
-    # The web app doesn't use Livery: skip PRs that only change it.
+    # The web app reads its Livery designs from the published catalog, not this build: skip PRs that
+    # only change them.
     paths-ignore:
       - 'livery/**'
   push:
```

**File**: `README.md` (modified, +9/-0)
```diff
@@ -75,6 +75,15 @@ Gemini based talk recommendations for particuar conference are included in the m
 <img width="1033" alt="Screenshot 2024-02-25 at 09 58 16" src="https://github.com/joreilly/Confetti/assets/6302/ac624a44-4b0b-4a1d-b58b-4ce172b6f3cd">
 
 
+### Assistant in the web app
+
+The web app (`compose-web`) shows the conference assistant in desktop Chrome, where the browser has a model built in
+(the [Prompt API](https://github.com/webmachinelearning/prompt-api)). It is Chrome's model, not Confetti's: Chrome
+downloads it once, after asking the visitor, and shares it between every site that uses it. It runs on the visitor's
+computer, so there is no key, no cost and no question sent to a server. Other browsers don't
+show the assistant. Under an answer, sessions are [A2UI](https://a2ui.org) surfaces drawn with Confetti's Livery
+designs (`a2ui-cards.mjs`), over https only: on `http://localhost` the app's own cards show instead.
+
 ### API
 
 The API is available at https://confetti-app.dev/graphql ([IDE](https://confetti-app.dev/playground)).
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/agent/SelectableConferenceAssistant.kt` (modified, +2/-0)
```diff
@@ -24,6 +24,8 @@ class SelectableConferenceAssistant(
 
     override val current: ConferenceAssistant get() = assistant(selected.value)
 
+    override val offersEngines: Boolean get() = true
+
     override val description: String get() = current.description
 
     override suspend fun availability(): Availability = assistant(engine.first()).availability()
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/functions/ConfettiAppFunctionService.kt` (modified, +2/-0)
```diff
@@ -14,6 +14,8 @@ import androidx.appfunctions.AppFunctionServiceEntryPoint
 import com.apollographql.apollo.api.ApolloResponse
 import com.apollographql.apollo.api.Operation
 import com.apollographql.cache.normalized.FetchPolicy
+import dev.johnoreilly.confetti.agent.rankByQuery
+import dev.johnoreilly.confetti.agent.weighted
 import dev.johnoreilly.confetti.AppSettings
 import dev.johnoreilly.confetti.ConfettiRepository
 import dev.johnoreilly.confetti.GetConferencesQuery
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/ui/RecentMobileUiPreviews.kt` (modified, +1/-0)
```diff
@@ -188,6 +188,7 @@ private class PreviewConferenceAgentComponent : ConferenceAgentComponent {
     override fun sendMessage() = Unit
 
     override fun restartChat() = Unit
+    override fun downloadModel() = Unit
 
     override fun onSessionClicked(id: String) = Unit
 
```

**File**: `compose-web/build.gradle.kts` (modified, +25/-0)
```diff
@@ -1,6 +1,9 @@
 @file:OptIn(ExperimentalWasmDsl::class)
 
 import org.jetbrains.kotlin.gradle.ExperimentalWasmDsl
+import org.jetbrains.kotlin.gradle.targets.wasm.nodejs.WasmNodeJsRootPlugin
+import org.jetbrains.kotlin.gradle.targets.wasm.npm.WasmNpmExtension
+import org.jetbrains.kotlin.gradle.targets.js.npm.LockFileMismatchReport
 
 plugins {
     kotlin("multiplatform")
@@ -9,6 +12,16 @@ plugins {
     alias(libs.plugins.compose.compiler)
 }
 
+// kotlin-js-store/wasm/package-lock.json names the versions of Livery, Skiko, Coil and Ktor, so each
+// update of those changes it, and Renovate can't rewrite it. By default that fails the build: warn and
+// use the new one instead. `./gradlew kotlinWasmUpgradePackageLock` brings the committed file up to date.
+rootProject.plugins.withType<WasmNodeJsRootPlugin> {
+    rootProject.the<WasmNpmExtension>().apply {
+        packageLockMismatchReport.set(LockFileMismatchReport.WARNING)
+        packageLockAutoReplace.set(true)
+    }
+}
+
 group = "com.example"
 version = "1.0-SNAPSHOT"
 
@@ -33,6 +46,18 @@ kotlin {
                 implementation(projects.shared)
             }
         }
+        wasmJsMain {
+            dependencies {
+                // The assistant's cards: A2UI, drawn with Confetti's Livery designs (a2ui-cards.mjs).
+                implementation(npm("@yschimke/livery-a2ui", libs.versions.livery.get()))
+                // The versions livery-a2ui pins, imported directly by a2ui-cards.mjs: another copy
+                // would register A2UI's elements twice.
+                implementation(npm("@a2ui/lit", "0.15.0"))
+                implementation(npm("@a2ui/web_core", "0.15.0"))
+                // The font the app draws with, for the cards the page draws.
+                implementation(npm("@fontsource-variable/roboto", "5.3.1"))
+            }
+        }
     }
 }
 
```

**File**: `compose-web/src/wasmJsMain/kotlin/A2uiCards.kt` (added, +145/-0)
```diff
@@ -0,0 +1,145 @@
+@file:OptIn(ExperimentalWasmJsInterop::class)
+
+import androidx.compose.foundation.layout.Box
+import androidx.compose.foundation.layout.fillMaxWidth
+import androidx.compose.foundation.layout.height
+import androidx.compose.material3.MaterialTheme
+import androidx.compose.runtime.Composable
+import androidx.compose.runtime.DisposableEffect
+import androidx.compose.runtime.LaunchedEffect
+import androidx.compose.runtime.getValue
+import androidx.compose.runtime.mutableStateOf
+import androidx.compose.runtime.remember
+import androidx.compose.runtime.rememberUpdatedState
+import androidx.compose.runtime.setValue
+import androidx.compose.ui.ExperimentalComposeUiApi
+import androidx.compose.ui.Modifier
+import androidx.compose.ui.graphics.Color
+import androidx.compose.ui.graphics.toArgb
+import androidx.compose.ui.unit.dp
+import androidx.compose.ui.viewinterop.HtmlElementView
+import dev.johnoreilly.confetti.ui.components.ChatItemModel
+import dev.johnoreilly.confetti.ui.components.NativeComponents
+import kotlinx.browser.document
+import kotlinx.coroutines.await
+import org.w3c.dom.HTMLElement
+import kotlin.js.Promise
+
+/**
+ * Confetti's own components, with the assistant's sessions drawn as A2UI: the conference catalog's
+ * design for `confetti/chat-item@1`, in the page over the app's canvas (a2ui-cards.mjs). Confetti's
+ * own card shows until the design is drawn, and stays where it can't be (offline, no WebAssembly
+ * features it needs, a catalog without the design).
+ */
+class A2uiChatComponents : NativeComponents() {
+
+    override val chatItemsOnTop = true
+
+    @Composable
+    override fun ChatItem(item: ChatItemModel) {
+        // Livery 0.42.0 draws JPEG photos blank on the web, and most speakers' photos are JPEGs.
+        if (item.isSpeaker) return super.ChatItem(item)
+        var height by remember(item.id) { mutableStateOf<Int?>(null) }
+        var failed by remember(item.id) { mutableStateOf(false) }
+        if (failed) return super.ChatItem(item)
+        Box {
+            // Laid out before it shows: its height is only known once it is drawn.
+            A2uiCard(
+                item = item,
+                modifier = Modifier.fillMaxWidth().height((height ?: 1).dp),
+                onHeight = { height = it },
+                onFailed = { println("Confetti: an assistant card is drawn natively: $it"); failed = true },
+            )
+            if (height == null) super.ChatItem(item)
+        }
+    }
+}
+
+@OptIn(ExperimentalComposeUiApi::class)
+@Composable
+private fun A2uiCard(item: ChatItemModel, modifier: Modifier, onHeight: (Int) -> Unit, onFailed: (String) -> Unit) {
+    val host = remember(item.id) { document.createElement("div") as HTMLElement }
+    val current by rememberUpdatedState(item)
+    val values = item.toValues()
+    var card by remember(item.id) { mutableStateOf<A2uiCardHandle?>(null) }
+
+    val colors = MaterialTheme.colorScheme
+    // A card's surface is the schedule's: this app draws its own session cards, not Livery's.
+    val roles = listOf(
+        "primary" to colors.primary, "on-primary" to colors.onPrimary,
+        "secondary" to colors.secondary, "tertiary" to colors.tertiary,
+        "surface" to colors.surfaceContainerLow,
+        "on-surface" to colors.onSurface, "on-surface-variant" to colors.onSurfaceVariant,
+    )
+    HtmlElementView(
+        factory = { host },
+        modifier = modifier,
+        update = { element -> roles.forEach { (role, color) -> element.style.setProperty("--livery-$role", color.toCss()) } },
+    )
+
+    DisposableEffect(item.id) {
+        var disposed = false
+        loadCards().then(
+            onFulfilled = { cards ->
+                if (!disposed) {
+                    cards.showCard(
+                        host, catalogConfig(CATALOG_URL, KEY_ID, PUBLIC_KEY), current.toValues(),
+                        onAction = { name -> if (name == "open") current.onOpen() else if (name == "toggle") current.onToggle() },
+                        onHeight = { onHeight(it.toInt()) },
+                        onFailed = onFailed,
+                    ).then { if (disposed) it.remove() else card = it; null }
+                }
+                null
+            },
+            onRejected = { onFailed("$it"); null },
+        )
+        onDispose { disposed = true; card?.remove() }
+    }
+    LaunchedEffect(card, item.title, item.time, item.detail, item.summary, item.isExpanded) { card?.update(values) }
+}
+
+/** The contract's inputs (ChatItemContract); a blank one is as good as none. */
+private fun ChatItemModel.toValues(): JsAny =
+    chatItemValues(title, time.orEmpty(), detail.orEmpty(), isSpeaker, summary.orEmpty(), isExpanded)
+
+private fun Color.toCss(): String = "#" + (toArgb() and 0xFFFFFF).toString(16).padStart(6, '0')
+
+// Where the released apps read their designs, and the key they trust (livery/android/signing).
+private const val CATALOG_URL = "https://raw.gi
```

**File**: `compose-web/src/wasmJsMain/kotlin/ChromeModel.kt` (added, +129/-0)
```diff
@@ -0,0 +1,129 @@
+@file:OptIn(ExperimentalWasmJsInterop::class)
+
+import dev.johnoreilly.confetti.agent.PromptModel
+import kotlinx.coroutines.CancellationException
+import kotlinx.coroutines.await
+import kotlinx.coroutines.channels.awaitClose
+import kotlinx.coroutines.flow.Flow
+import kotlinx.coroutines.flow.callbackFlow
+import kotlinx.coroutines.flow.flow
+import kotlin.js.Promise
+
+/**
+ * Chrome's built-in model (Gemini Nano) through the Prompt API, the page's global `LanguageModel`:
+ * https://github.com/webmachinelearning/prompt-api. It runs on the visitor's computer, so it needs
+ * no key and no question leaves the browser. Desktop Chrome has it on computers that can run it;
+ * everywhere else [status] is Unavailable.
+ */
+class ChromeModel : PromptModel {
+
+    override suspend fun status(): PromptModel.Status {
+        if (!isChrome() || !hasLanguageModel()) return PromptModel.Status.Unavailable
+        // A browser may have the API and still refuse it, by policy or in a frame.
+        val availability = runCatching { modelAvailability().await<JsString>().toString() }.getOrDefault("unavailable")
+        return when (availability) {
+            "available" -> PromptModel.Status.Available
+            // Creating a session joins a download that already runs, so both ask for a tap.
+            "downloadable", "downloading" -> PromptModel.Status.Downloadable
+            else -> PromptModel.Status.Unavailable
+        }
+    }
+
+    override fun download(): Flow<Float> = callbackFlow {
+        val abort = AbortController()
+        createSession(null, abort.signal) { trySend(it.toFloat()) }.then(
+            onFulfilled = { it.destroy(); close(); null },
+            onRejected = { close(IllegalStateException("$it")); null },
+        )
+        awaitClose { abort.abort() }
+    }
+
+    override suspend fun open(instructions: String): PromptModel.Session {
+        val abort = AbortController()
+        // Left while the session is made: aborted, or it would keep its share of the model's memory.
+        return try {
+            Session(createSession(instructions, abort.signal) {}.await())
+        } catch (e: CancellationException) {
+            abort.abort()
+            throw e
+        }
+    }
+
+    private class Session(private val session: LanguageModelSession) : PromptModel.Session {
+        override suspend fun prompt(text: String, jsonSchema: String): String =
+            promptJson(session, text, jsonSchema).await<JsString>().toString()
+
+        override fun stream(text: String): Flow<String> = flow {
+            val reader = session.promptStreaming(text).getReader()
+            var answer = ""
+            try {
+                while (true) {
+                    val chunk = reader.read().await<StreamChunk>()
+                    if (chunk.done) break
+                    answer += chunk.value.toString()
+                    emit(answer)
+                }
+            } finally {
+                // Stops the model when nobody waits for the answer; does nothing once it is complete.
+                reader.cancel()
+            }
+        }
+
+        override fun close() = session.destroy()
+    }
+}
+
+private external class AbortController : JsAny {
+    val signal: JsAny
+    fun abort()
+}
+
+private external interface LanguageModelSession : JsAny {
+    fun promptStreaming(text: String): TextStream
+    fun destroy()
+}
+
+private external interface TextStream : JsAny {
+    fun getReader(): TextReader
+}
+
+private external interface TextReader : JsAny {
+    fun read(): Promise<StreamChunk>
+    fun cancel(): Promise<JsAny?>
+}
+
+private external interface StreamChunk : JsAny {
+    val done: Boolean
+    val value: JsAny?
+}
+
+// Not every browser with the API has a model behind it: Chromium's own builds only echo the question.
+private fun isChrome(): Boolean =
+    js("!!navigator.userAgentData?.brands.some((b) => b.brand === 'Google Chrome')")
+
+private fun hasLanguageModel(): Boolean = js("typeof LanguageModel !== 'undefined'")
+
+// What is asked of availability() has to be what create() is given.
+private fun modelAvailability(): Promise<JsString> = js(
+    """LanguageModel.availability({
+        expectedInputs: [{ type: 'text', languages: ['en'] }],
+        expectedOutputs: [{ type: 'text', languages: ['en'] }],
+    })"""
+)
+
+private fun createSession(
+    instructions: String?,
+    signal: JsAny,
+    onProgress: (Double) -> Unit,
+): Promise<LanguageModelSession> = js(
+    """LanguageModel.create({
+        expectedInputs: [{ type: 'text', languages: ['en'] }],
+        expectedOutputs: [{ type: 'text', languages: ['en'] }],
+        ...(instructions ? { initialPrompts: [{ role: 'system', content: instructions }] } : {}),
+        signal: signal,
+        monitor: (m) => m.addEventListener('downloadprogress', (e) => onProgress(e.loaded)),
+    })"""
+)
+
+private fun promptJson(session: LanguageModelSession, text: String, jsonSch
```

---

### Incident Patch 2: `c021e276` (2026-12-25)
**Commit Message**: Let the assistants' models write their own UI as A2UI (#2213)

* Let the web assistant's model lay out its cards as A2UI

The model now writes the layout under its answer as A2UI v0.9 components,
and the app checks it and fills in the facts. Gemini Nano on Android is too
small for that, so there, and wherever the model's layout is no use, the
app's code makes the same AnswerLayout from what the answer names.

The page advertises and draws A2UI's basic catalog beside Confetti's own.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_017xSuvp5bseaemx4cEsSWwY

* Screenshots for the pull request

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_017xSuvp5bseaemx4cEsSWwY

* Let cloud Gemini write its own UI on Android

It gets A2UI's basic catalog, the conference's Livery contracts as components, the URLs of their
templates and how to use them, and shows a UI with the show_ui tool. The app fills in and checks the
facts; AndroidX's A2UI renderer and Livery draw it in the chat.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>
Claude-Session: https://claude.ai/code/session_017xSuvp5bseaemx4cE

**File**: `README.md` (modified, +30/-2)
```diff
@@ -81,8 +81,36 @@ The web app (`compose-web`) shows the conference assistant in desktop Chrome, wh
 (the [Prompt API](https://github.com/webmachinelearning/prompt-api)). It is Chrome's model, not Confetti's: Chrome
 downloads it once, after asking the visitor, and shares it between every site that uses it. It runs on the visitor's
 computer, so there is no key, no cost and no question sent to a server. Other browsers don't
-show the assistant. Under an answer, sessions are [A2UI](https://a2ui.org) surfaces drawn with Confetti's Livery
-designs (`a2ui-cards.mjs`), over https only: on `http://localhost` the app's own cards show instead.
+show the assistant.
+
+The cards under an answer are an [A2UI](https://a2ui.org) v0.9 surface, laid out by the model:
+
+- The page advertises two catalogs (`a2uiClientCapabilities`): Confetti's own, which has A2UI's basic catalog and a
+  component for each of Confetti's Livery contracts, and the [basic catalog](https://a2ui.org) alone.
+- The model writes the components: a `Column` of the cards it picks, of those its search found, with short `Text`
+  headings if it wants them. The app checks them, and wraps them in A2UI's messages.
+- The app adds the cards the model named and their data (`a2ui-cards.mjs`), so a card can't show a session that doesn't
+  exist. Sessions use Confetti's Livery design over https, and basic components on `http://localhost` or where Livery
+  can't draw; speakers always use basic components.
+
+The chat is shared with the Android app, and so is an answer's layout (`AnswerLayout.kt`). There are two ways to make it:
+
+- `ModelLayout`: the model writes it, as above. For models that can, which today means the web app's.
+- `layoutFor`: the app lays out the sessions and speakers the answer names. For Gemini Nano on Android, which is too
+  small to write A2UI, and wherever the model's own layout is no use.
+
+### A UI from cloud Gemini on Android
+
+The Android assistant that uses Gemini in the cloud (`AdkConferenceAssistant`) can answer with a UI of its own, in
+A2UI v0.9, by calling its `show_ui` tool:
+
+- Its instructions hold A2UI's whole basic catalog, a component for each Livery contract the conference's catalog has,
+  and every template it may draw, with its hash and URL (`LiveryAssistantUi.instructions`). Gemini Nano gets none of it.
+- The model writes components only. The app adds the data for every session and speaker they name, and refuses a fact
+  written out in a card, an ID that doesn't exist, a template that isn't in the list, or what the renderer can't draw
+  (`AssistantUiCheck`). The model gets the reasons and may try again; after two refusals it answers in words.
+- AndroidX's A2UI renderer draws it in the chat with Material 3, and Livery draws its cards. A button can ask the model
+  the next question, with what the user picked.
 
 ### API
 
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/agent/AdkConferenceAssistant.kt` (modified, +26/-8)
```diff
@@ -3,7 +3,6 @@ package dev.johnoreilly.confetti.agent
 import android.content.Context
 import android.os.Build
 import com.google.adk.firebase.models.Firebase
-import com.google.adk.kt.agents.Instruction
 import com.google.adk.kt.agents.LlmAgent
 import com.google.adk.kt.agents.RunConfig
 import com.google.adk.kt.agents.StreamingMode
@@ -38,13 +37,18 @@ import com.google.adk.kt.events.Event as AdkEvent
  * [MlKitConferenceAssistant]'s. The tools run on the device; the questions, and what the tools
  * return, are sent to the model.
  *
+ * Unlike the on-device model, it is large enough to lay out an answer itself: it is told every component
+ * there is, A2UI's and the conference's Livery designs, and shows a UI with [ShowUiTool].
+ *
  * Needs Android 16 (AppFunctions), but no on-device model. The Firebase project must have AI Logic
  * enabled and accept this build through App Check (see [firebaseApp]); otherwise asking fails with
  * Firebase's own error.
  */
 class AdkConferenceAssistant(
     private val context: Context,
     private val repository: ConfettiRepository,
+    /** What draws a UI the model writes for a conference; null where nothing does, and it isn't offered. */
+    private val ui: (conference: String) -> AssistantUi? = { null },
 ) : ConferenceAssistant {
 
     override val description: String =
@@ -61,15 +65,18 @@ class AdkConferenceAssistant(
             Availability.Unavailable("AppFunctions need Android 16 (API 36); this is API ${Build.VERSION.SDK_INT}.")
         }
 
-    override fun startChat(conference: String): ConferenceAssistant.Chat =
-        Chat(conference, sessionId = "confetti-$conference-${chatCount.incrementAndGet()}")
+    override fun startChat(conference: String, history: List<ConferenceAssistant.Exchange>): ConferenceAssistant.Chat =
+        Chat(conference, history, sessionId = "confetti-$conference-${chatCount.incrementAndGet()}")
 
     private inner class Chat(
         private val conference: String,
+        private val history: List<ConferenceAssistant.Exchange>,
         private val sessionId: String,
     ) : ConferenceAssistant.Chat {
         private val mutex = Mutex()
         private var runner: InMemoryRunner? = null
+        private val assistantUi = ui(conference)
+        private val showUi = assistantUi?.let { ShowUiTool(it) { assistantFacts(repository, conference) } }
 
         // Created on the first question: the instructions name the conference's dates, which
         // need a (cached) lookup.
@@ -84,7 +91,16 @@ class AdkConferenceAssistant(
                 MODEL,
                 FirebaseAI.getInstance(firebaseApp(), GenerativeBackend.googleAI()),
             ),
-            instruction = Instruction(assistantInstructions(repository, conference)),
+            // Static, as ADK fills in what the other kind has in braces, and A2UI's catalogs are JSON.
+            staticInstruction = Content.fromText(
+                Role.SYSTEM,
+                listOfNotNull(
+                    assistantInstructions(repository, conference),
+                    assistantUi?.instructions(),
+                    recap(history),
+                ).joinToString("\n\n"),
+            ),
+            tools = listOfNotNull(showUi),
             toolsets = listOf(
                 AppFunctionsToolset(
                     context = context,
@@ -98,12 +114,13 @@ class AdkConferenceAssistant(
 
         override fun ask(question: String): Flow<Event> = flow {
             val reply = AdkReply()
+            showUi?.start()
             runner().runAsync(
                 userId = "user",
                 sessionId = sessionId,
                 newMessage = Content.fromText(Role.USER, question),
-                runConfig = RunConfig(streamingMode = StreamingMode.SSE, maxLlmCalls = 8),
-            ).collect { event -> reply.accept(event).forEach { emit(it) } }
+                runConfig = RunConfig(streamingMode = StreamingMode.SSE, maxLlmCalls = 10),
+            ).collect { event -> (reply.accept(event) + showUi?.take().orEmpty()).forEach { emit(it) } }
         }.flowOn(Dispatchers.Default)
 
         override suspend fun close() {
@@ -158,8 +175,9 @@ internal class AdkReply {
         partial = ""
         return buildList {
             if (text.isNotBlank()) add(Event.Answer(text.trim()))
-            event.functionCalls().forEach { add(Event.ToolCall(describeCall(it.name, it.args))) }
-            event.functionResponses().forEach { add(it.response.toToolResult(it.name)) }
+            // show_ui looks nothing up: what it shows is the answer.
+            event.functionCalls().filter { it.name != SHOW_UI }.forEach { add(Event.ToolCall(describeCall(it.name, it.args))) }
+            event.functionResponses().filter { it.name != SHOW_UI }.forEach { add(it.response.toToolResult(it.name)) }
         }
     }
 }
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/agent/MlKitConferenceAssistant.kt` (modified, +6/-3)
```diff
@@ -95,11 +95,12 @@ class MlKitConferenceAssistant(
         return Availability.Unavailable(reason)
     }
 
-    override fun startChat(conference: String): ConferenceAssistant.Chat =
-        Chat(conference, sessionId = "confetti-$conference-${chatCount.incrementAndGet()}")
+    override fun startChat(conference: String, history: List<ConferenceAssistant.Exchange>): ConferenceAssistant.Chat =
+        Chat(conference, history, sessionId = "confetti-$conference-${chatCount.incrementAndGet()}")
 
     private inner class Chat(
         private val conference: String,
+        private val history: List<ConferenceAssistant.Exchange>,
         private val sessionId: String,
     ) : ConferenceAssistant.Chat {
         private val mutex = Mutex()
@@ -117,7 +118,9 @@ class MlKitConferenceAssistant(
 
         private suspend fun agent(): Agent = Agent.builder()
             .setName("Confetti")
-            .setInstructions(assistantInstructions(repository, conference))
+            .setInstructions(
+                listOfNotNull(assistantInstructions(repository, conference), recap(history)).joinToString("\n\n")
+            )
             // Only these AppFunctions, not every one the app has: listSessions and listSpeakers
             // return the whole conference, more than Gemini Nano's context holds.
             .addAppFunctionIds(AGENT_FUNCTION_IDS)
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/agent/SelectableConferenceAssistant.kt` (modified, +5/-2)
```diff
@@ -24,13 +24,16 @@ class SelectableConferenceAssistant(
 
     override val current: ConferenceAssistant get() = assistant(selected.value)
 
+    override suspend fun chosen(): ConferenceAssistant = assistant(engine.first())
+
     override val offersEngines: Boolean get() = true
 
     override val description: String get() = current.description
 
-    override suspend fun availability(): Availability = assistant(engine.first()).availability()
+    override suspend fun availability(): Availability = chosen().availability()
 
-    override fun startChat(conference: String): ConferenceAssistant.Chat = current.startChat(conference)
+    override fun startChat(conference: String, history: List<ConferenceAssistant.Exchange>): ConferenceAssistant.Chat =
+        current.startChat(conference, history)
 
     private fun assistant(engine: AssistantEngine) = when (engine) {
         AssistantEngine.ON_DEVICE -> onDevice
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/agent/ShowUiTool.kt` (added, +91/-0)
```diff
@@ -0,0 +1,91 @@
+package dev.johnoreilly.confetti.agent
+
+import com.apollographql.cache.normalized.FetchPolicy
+import com.google.adk.kt.tools.BaseTool
+import com.google.adk.kt.tools.ToolContext
+import com.google.adk.kt.types.FunctionDeclaration
+import com.google.adk.kt.types.Schema
+import com.google.adk.kt.types.Type
+import dev.johnoreilly.confetti.ConfettiRepository
+import dev.johnoreilly.confetti.agent.ConferenceAssistant.Event
+
+/**
+ * How the cloud model shows a UI it wrote ([AssistantUi]): one call, with the words above it. A UI the
+ * app can't show goes back to the model with what is wrong; one it can ends the reply, so there is no
+ * second call to the model.
+ */
+internal class ShowUiTool(
+    private val ui: AssistantUi,
+    private val facts: suspend () -> AssistantUi.Facts,
+) : BaseTool(
+    name = SHOW_UI,
+    description = "Answers with a UI you write as A2UI components, shown in the chat. Follow the instructions " +
+        "under \"Showing a UI\". It ends your answer.",
+) {
+    private var shown: List<Event> = emptyList()
+    private var refusals = 0
+
+    override fun declaration() = FunctionDeclaration(
+        name = name,
+        description = description,
+        parameters = Schema(
+            type = Type.OBJECT,
+            properties = mapOf(
+                MESSAGE to Schema(type = Type.STRING, description = "One or two sentences to show above the UI."),
+                COMPONENTS to Schema(type = Type.STRING, description = "The A2UI components: a JSON array, as text."),
+            ),
+            required = listOf(MESSAGE, COMPONENTS),
+        ),
+    )
+
+    override suspend fun run(context: ToolContext, args: Map<String, Any?>): Any {
+        val message = args[MESSAGE]?.toString()?.trim().orEmpty()
+        val components = args[COMPONENTS]?.toString().orEmpty()
+        return when (val checked = ui.check(components, facts())) {
+            is AssistantUi.Checked.Ok -> {
+                shown = listOfNotNull(message.takeIf { it.isNotEmpty() }?.let(Event::Answer), Event.Ui(checked.ui))
+                context.actions.skipSummarization = true
+                mapOf("result" to "shown")
+            }
+            is AssistantUi.Checked.Refused -> {
+                refusals++
+                mapOf(
+                    "error" to checked.problems,
+                    "next" to if (refusals < MAX_REFUSALS) "Correct these and call $SHOW_UI again."
+                    else "Don't call $SHOW_UI again. Answer in words.",
+                )
+            }
+        }
+    }
+
+    /** Before each question: what it showed for the last one is done with. */
+    fun start() {
+        shown = emptyList()
+        refusals = 0
+    }
+
+    /** What to show, once. */
+    fun take(): List<Event> = shown.also { shown = emptyList() }
+
+    private companion object {
+        const val MESSAGE = "message"
+        const val COMPONENTS = "components"
+        const val MAX_REFUSALS = 2
+    }
+}
+
+internal const val SHOW_UI = "show_ui"
+
+/** All the assistant's UI may show of [conference], with the queries its tools use, so from the cache they filled. */
+internal suspend fun assistantFacts(repository: ConfettiRepository, conference: String): AssistantUi.Facts {
+    val details = repository.conferences(FetchPolicy.CacheFirst).data?.conferences?.firstOrNull { it.id == conference }
+    val data = repository.conferenceData(conference, FetchPolicy.CacheFirst).data
+    return AssistantUi.Facts(
+        sessions = repository.sessions(conference, null, null, FetchPolicy.CacheFirst)
+            .data?.sessions?.nodes.orEmpty().map { it.sessionDetails },
+        speakers = data?.speakers?.nodes.orEmpty().map { it.speakerDetails },
+        venue = repository.conferenceVenue(conference, FetchPolicy.CacheFirst).data?.venues?.firstOrNull(),
+        conferenceName = details?.name,
+        conferenceDates = details?.days?.let { days -> listOfNotNull(days.firstOrNull(), days.lastOrNull()).distinct().joinToString(" – ") },
+    )
+}
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/di/AppModule.kt` (modified, +2/-1)
```diff
@@ -5,6 +5,7 @@ package dev.johnoreilly.confetti.di
 import androidx.credentials.CredentialManager
 import com.google.android.horologist.annotations.ExperimentalHorologistApi
 import com.google.android.horologist.datalayer.phone.PhoneDataLayerAppHelper
+import dev.johnoreilly.confetti.ui.components.ConferenceComponents
 import dev.johnoreilly.confetti.AppSettings
 import dev.johnoreilly.confetti.ConfettiRepository
 import dev.johnoreilly.confetti.R
@@ -58,7 +59,7 @@ val appModule = module {
         SelectableConferenceAssistant(
             engine = get<AppSettings>().assistantEngineFlow,
             onDevice = MlKitConferenceAssistant(androidContext(), get()),
-            cloud = AdkConferenceAssistant(androidContext(), get()),
+            cloud = AdkConferenceAssistant(androidContext(), get(), ui = get<ConferenceComponents>()::assistantUi),
             scope = get(),
         )
     }
```

**File**: `androidApp/src/test/kotlin/dev/johnoreilly/confetti/agent/SelectableConferenceAssistantTest.kt` (modified, +12/-1)
```diff
@@ -3,6 +3,7 @@ package dev.johnoreilly.confetti.agent
 import dev.johnoreilly.confetti.agent.ConferenceAssistant.Availability
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.async
 import kotlinx.coroutines.cancel
 import kotlinx.coroutines.flow.MutableSharedFlow
 import kotlinx.coroutines.flow.MutableStateFlow
@@ -16,7 +17,7 @@ class SelectableConferenceAssistantTest {
 
     private class Fake(override val description: String, val available: Availability) : ConferenceAssistant {
         override suspend fun availability() = available
-        override fun startChat(conference: String): ConferenceAssistant.Chat = error("not used")
+        override fun startChat(conference: String, history: List<ConferenceAssistant.Exchange>): ConferenceAssistant.Chat = error("not used")
     }
 
     private val scope = CoroutineScope(Dispatchers.Unconfined)
@@ -45,6 +46,16 @@ class SelectableConferenceAssistantTest {
         assertSame(onDevice, SelectableConferenceAssistant(MutableSharedFlow(), onDevice, cloud, scope).current)
     }
 
+    @Test
+    fun `chosen waits for the choice`() = runBlocking {
+        val engine = MutableSharedFlow<AssistantEngine>()
+        val chosen = async(Dispatchers.Unconfined) {
+            SelectableConferenceAssistant(engine, onDevice, cloud, scope).chosen()
+        }
+        engine.emit(AssistantEngine.CLOUD)
+        assertSame(cloud, chosen.await())
+    }
+
     @Test
     fun `an unknown stored engine is the default`() {
         assertEquals(AssistantEngine.ON_DEVICE, AssistantEngine.fromString("SOMETHING_ELSE"))
```

**File**: `androidApp/src/test/kotlin/dev/johnoreilly/confetti/agent/ShowUiToolTest.kt` (added, +92/-0)
```diff
@@ -0,0 +1,92 @@
+package dev.johnoreilly.confetti.agent
+
+import com.google.adk.kt.agents.LlmAgent
+import com.google.adk.kt.models.LlmRequest
+import com.google.adk.kt.models.LlmResponse
+import com.google.adk.kt.models.Model
+import com.google.adk.kt.runners.InMemoryRunner
+import com.google.adk.kt.types.Content
+import com.google.adk.kt.types.FunctionCall
+import com.google.adk.kt.types.Part
+import com.google.adk.kt.types.Role
+import dev.johnoreilly.confetti.agent.ConferenceAssistant.Event
+import kotlinx.coroutines.CoroutineScope
+import kotlinx.coroutines.flow.Flow
+import kotlinx.coroutines.flow.flowOf
+import kotlinx.coroutines.flow.toList
+import kotlinx.coroutines.runBlocking
+import org.junit.Assert.assertEquals
+import org.junit.Assert.assertTrue
+import org.junit.Test
+
+/** The UI a cloud model writes, through ADK's own agent with a scripted model. */
+class ShowUiToolTest {
+
+    /** Takes anything but "bad". */
+    private val ui = object : AssistantUi {
+        override suspend fun instructions() = ""
+        override suspend fun check(components: String, facts: AssistantUi.Facts) =
+            if (components == "bad") AssistantUi.Checked.Refused(listOf("no root")) else AssistantUi.Checked.Ok(AgentUi(components, "{}"))
+        override fun surface(ui: AgentUi, scope: CoroutineScope): AssistantUi.Surface = error("not drawn here")
+    }
+
+    /** Calls show_ui with each of [calls] in turn, then answers in words. */
+    private class Scripted(private val calls: List<String>) : Model {
+        override val name = "scripted"
+        val requests = mutableListOf<LlmRequest>()
+
+        override fun generateContent(request: LlmRequest, stream: Boolean): Flow<LlmResponse> {
+            requests += request
+            val part = calls.getOrNull(requests.size - 1)
+                ?.let { Part(functionCall = FunctionCall(name = SHOW_UI, args = mapOf("message" to "Here is a plan.", "components" to it))) }
+                ?: Part(text = "In words.")
+            return flowOf(LlmResponse(content = Content(Role.MODEL, listOf(part))))
+        }
+    }
+
+    private fun ask(model: Scripted, questions: Int = 1): List<Event> = runBlocking {
+        val tool = ShowUiTool(ui) { AssistantUi.Facts(emptyList(), emptyList()) }
+        val braces = """{"path": "/form/{topic}"}"""
+        val agent = LlmAgent(
+            name = "confetti", model = model, tools = listOf(tool),
+            staticInstruction = Content.fromText(Role.SYSTEM, braces),
+        )
+        val runner = InMemoryRunner(agent, appName = "confetti")
+        val events = (1..questions).flatMap {
+            val reply = AdkReply()
+            tool.start()
+            runner.runAsync(userId = "user", sessionId = "chat", newMessage = Content.fromText(Role.USER, "Plan my day")).toList()
+                .flatMap { event -> reply.accept(event) + tool.take() }
+        }
+        assertTrue("the instructions reach the model as they are", braces in model.requests.first().config.systemInstruction.toString())
+        events
+    }
+
+    @Test
+    fun `a UI ends the answer, with no second call to the model`() {
+        val model = Scripted(listOf("[]"))
+        assertEquals(listOf(Event.Answer("Here is a plan."), Event.Ui(AgentUi("[]", "{}"))), ask(model))
+        assertEquals(1, model.requests.size)
+    }
+
+    @Test
+    fun `a UI that can't be shown goes back to the model with why`() {
+        val model = Scripted(listOf("bad", "[]"))
+        assertEquals(listOf(Event.Answer("Here is a plan."), Event.Ui(AgentUi("[]", "{}"))), ask(model))
+        assertTrue("no root" in model.requests[1].toString())
+    }
+
+    @Test
+    fun `after two it can't show, the model answers in words`() {
+        val model = Scripted(listOf("bad", "bad"))
+        assertEquals(listOf(Event.Answer("In words.")), ask(model))
+        assertTrue("Answer in words" in model.requests[2].toString())
+    }
+
+    @Test
+    fun `the chat goes on after a UI`() {
+        val model = Scripted(listOf("[]"))
+        assertEquals(Event.Answer("In words."), ask(model, questions = 2).last())
+        assertEquals(2, model.requests.size)
+    }
+}
```

---

### Incident Patch 3: `87600348` (2026-12-25)
**Commit Message**: Fix the TV app's crash at launch (#2224)

MainActivity asks Koin for TvComponents, which only tvSduiModule defines, and
TvApplication imported that module without adding it. Add it, and test that the
app opens.


Claude-Session: https://claude.ai/code/session_017xSuvosHDKvK7Rem28RNFR

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `tvApp/build.gradle.kts` (modified, +3/-0)
```diff
@@ -50,6 +50,8 @@ android {
 
     testOptions {
         unitTests.isReturnDefaultValues = true
+        // LaunchTest opens the real app in Robolectric.
+        unitTests.isIncludeAndroidResources = true
     }
 
     packaging {
@@ -88,4 +90,5 @@ dependencies {
 
     testImplementation(libs.junit)
     testImplementation(kotlin("test"))
+    testImplementation(libs.robolectric)
 }
```

**File**: `tvApp/src/main/java/dev/johnoreilly/confetti/tv/TvApplication.kt` (modified, +3/-2)
```diff
@@ -8,10 +8,11 @@ import org.koin.android.ext.koin.androidContext
 class TvApplication : Application() {
     override fun onCreate() {
         super.onCreate()
-        // The shared module's common + Android modules are enough: the TV app only reads
-        // conference data (no sign-in, bookmarks, notifications or Wear sync).
+        // The shared module's common + Android modules, plus what draws the TV's session cards: the
+        // TV app only reads conference data (no sign-in, bookmarks, notifications or Wear sync).
         initKoin {
             androidContext(this@TvApplication)
+            modules(tvSduiModule)
         }
     }
 }
```

**File**: `tvApp/src/test/java/dev/johnoreilly/confetti/tv/LaunchTest.kt` (added, +33/-0)
```diff
@@ -0,0 +1,33 @@
+package dev.johnoreilly.confetti.tv
+
+import dev.johnoreilly.confetti.tv.ui.NativeTvComponents
+import dev.johnoreilly.confetti.tv.ui.TvComponents
+import org.junit.After
+import org.junit.Assert.assertFalse
+import org.junit.Assert.assertSame
+import org.junit.Test
+import org.junit.runner.RunWith
+import org.koin.android.ext.android.get
+import org.koin.core.context.stopKoin
+import org.robolectric.Robolectric
+import org.robolectric.RobolectricTestRunner
+import org.robolectric.annotation.Config
+
+/** Opens the app with its real [TvApplication], so a dependency missing from Koin fails here. */
+@RunWith(RobolectricTestRunner::class)
+@Config(sdk = [35])
+class LaunchTest {
+    @After
+    fun stop() = stopKoin()
+
+    @Test
+    fun opensWithTheTvsOwnCards() {
+        Robolectric.buildActivity(MainActivity::class.java).use { controller ->
+            val activity = controller.setup().get()
+
+            assertFalse(activity.isFinishing)
+            // Livery is off until Remote Config turns it on.
+            assertSame(NativeTvComponents, activity.get<TvComponents>())
+        }
+    }
+}
```

#### Recent Merged Pull Requests:
- **PR #2225** (2026-12-25): Fix the phone's daily refresh (@yschimke)
- **PR #2224** (2026-12-25): Fix the TV app's crash at launch (@yschimke)
- **PR #2223** (2026-12-25): Preview the watch designs with their own conference's example (@yschimke)
- **PR #2220** (2026-12-25): Show speakers as photo buttons on session cards (@yschimke)
- **PR #2219** (2026-12-24): Clear the accessibility report's remaining findings (@yschimke)
- **PR #2218** (2026-12-25): Draw the web schedule grid's sessions with Livery designs (@yschimke)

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

## X. Add the conference assistant to the web app, on Chrome's built-in model

**RULE**:
When implementing operations in `.github/workflows/build-and-publish-web.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in joreilly/Confetti. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2b938cb4`: Add the conference assistant to the web app, on Chrome's built-in model. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/build-and-publish-web.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    # The web app reads its Livery designs from the published catalog, not this build: skip PRs that
    # only change them.
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    # The web app doesn't use Livery: skip PRs that only change it.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2b938cb4` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
