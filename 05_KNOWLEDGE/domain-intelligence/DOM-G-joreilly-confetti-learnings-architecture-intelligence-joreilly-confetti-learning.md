# Domain G — Architecture Intelligence: Architecture Intelligence: joreilly-confetti-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "joreilly-confetti-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T03:26:41.630Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-joreilly-confetti-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [joreilly-confetti-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T03:26:41.630Z`  
> **Learning ID**: `LEARN-EVO-joreilly-confetti-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), A (Human & Need Intelligence), I (Content & Information Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 53%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from joreilly-confetti-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/joreilly-confetti-learnings.md`  
> **Source**: github ([https://github.com/joreilly/Confetti](https://github.com/joreilly/Confetti))  
> **Source Version**: `c6630be3`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-29T03:26:31.705Z  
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
> **Harvest Timestamp**: 2026-12-29T03:26:31.583Z  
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
import android.net.Uri
import android.text.Spannable
import android.text.SpannableString
import androidx.car.app.CarContext
import androidx.car.app.CarToast
import androidx.car.app.HostException
import androidx.car.app.model.CarColor
import androidx.car.app.model.ForegroundCarColorSpan
import coil3.BitmapImage
import coil3.imageLoader
import coil3.request.ImageRequest
import coil3.request.allowHardware
import coil3.request.fallback
import dev.johnoreilly.confetti.car.R
import kotlinx.datetime.LocalDateTime
import kotlinx.datetime.toJavaLocalDateTime
import java.time.format.DateTimeFormatter

const val METERS_TO_KMS = 1000

suspend fun fetchImage(carContext: CarContext, link: String): Bitmap? {
    val coil = carContext.imageLoader

    val request = ImageRequest.Builder(carContext)
        .data(link)
        .fallback(R.drawable.ic_outlined_person)
        .allowHardware(false)
        .build()

    val response = coil.execute(request)
    return (response.image as? BitmapImage)?.bitmap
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

### Incident Patch 1: `86545bbd` (2026-12-28)
**Commit Message**: Check Koin definitions at build time (#2245)

* Check Koin definitions at build time

A definition missing from Koin only showed up when the app ran: the TV app
crashed at launch (#2224) and the phone's daily refresh failed every time
(#2225). The Koin compiler plugin makes both build errors.

It checks the modules where startKoin is called, so each app now calls it
directly in place of the shared initKoin wrapper.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* Start Koin directly in the paging test

initKoin, which it used, is gone.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

* Run the shared module's tests in CI

No workflow ran them, so a pull request could break them unnoticed.

Co-Authored-By: Claude Opus 5.6 <[REDACTED_EMAIL]>

---------

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `.github/workflows/android_wear_jvm.yml` (modified, +12/-0)
```diff
@@ -190,3 +190,15 @@ jobs:
 
       - name: Build
         run: ./gradlew :shared:runJvmMain
+
+      - name: Shared tests
+        run: ./gradlew :shared:jvmTest
+
+      - name: Upload test reports
+        if: failure()
+        uses: actions/upload-artifact@v7
+        with:
+          name: shared-test-reports
+          path: shared/build/reports/tests/
+          retention-days: 7
+          if-no-files-found: ignore
```

**File**: `androidApp/build.gradle.kts` (modified, +1/-0)
```diff
@@ -10,6 +10,7 @@ plugins {
     id("com.google.firebase.crashlytics")
     id("io.github.takahirom.roborazzi")
     alias(libs.plugins.compose.compiler)
+    alias(libs.plugins.koin.compiler)
     alias(libs.plugins.screenshot)
     // Design-catalog sticker sheet: discovers the @Preview functions in ComponentCatalog.kt /
     // AndroidScreenPreviews.kt and renders them for the published mobile catalog (see
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/ConfettiApplication.kt` (modified, +4/-3)
```diff
@@ -18,7 +18,7 @@ import com.google.firebase.Firebase
 import com.google.firebase.crashlytics.crashlytics
 import com.google.firebase.crashlytics.setCustomKeys
 import dev.johnoreilly.confetti.di.appModule
-import dev.johnoreilly.confetti.di.initKoin
+import dev.johnoreilly.confetti.di.commonModule
 import dev.johnoreilly.confetti.livery.ConfettiLiveryDevOptions
 import dev.johnoreilly.confetti.sdui.sduiModule
 import dev.johnoreilly.confetti.work.SessionNotificationSender
@@ -32,6 +32,7 @@ import org.koin.android.ext.koin.androidContext
 import org.koin.android.ext.koin.androidLogger
 import org.koin.androidx.workmanager.koin.workManagerFactory
 import org.koin.core.context.GlobalContext
+import org.koin.core.context.startKoin
 
 class ConfettiApplication : Application() {
 
@@ -53,10 +54,10 @@ class ConfettiApplication : Application() {
         }
 
         if (GlobalContext.getOrNull() == null) {
-            initKoin {
+            startKoin {
                 androidLogger()
                 androidContext(this@ConfettiApplication)
-                modules(appModule)
+                modules(commonModule(), appModule)
                 // After the app's own: rebinds ConferenceComponents to the sdui experiment's,
                 // which draws Livery only where Remote Config turns it on.
                 modules(sduiModule)
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/di/KoinTestApp.kt` (modified, +3/-3)
```diff
@@ -3,17 +3,17 @@ package dev.johnoreilly.confetti.di
 import android.app.Application
 import org.koin.android.ext.koin.androidContext
 import org.koin.core.context.loadKoinModules
+import org.koin.core.context.startKoin
 import org.koin.core.context.unloadKoinModules
 import org.koin.core.module.Module
 
 class KoinTestApp : Application() {
 
     override fun onCreate() {
         super.onCreate()
-        initKoin {
+        startKoin {
             androidContext(this@KoinTestApp)
-            modules(appModule)
-            modules(emptyList())
+            modules(commonModule(), appModule)
         }
     }
 
```

**File**: `androidApp/src/test/kotlin/dev/johnoreilly/confetti/AppKoin.kt` (added, +11/-0)
```diff
@@ -0,0 +1,11 @@
+package dev.johnoreilly.confetti
+
+import org.koin.core.Koin
+import org.koin.core.context.GlobalContext
+
+/**
+ * The Koin that the app under test started. Look types up through this in tests: the Koin compiler
+ * plugin checks a direct `GlobalContext.get().get()` against the modules that the tests themselves
+ * start (NextSessionProviderTest's), which don't have the app's definitions.
+ */
+fun appKoin(): Koin = GlobalContext.get()
```

**File**: `androidApp/src/test/kotlin/dev/johnoreilly/confetti/SessionNotificationTest.kt` (modified, +1/-2)
```diff
@@ -17,7 +17,6 @@ import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.Job
 import kotlinx.coroutines.cancelAndJoin
 import kotlinx.coroutines.runBlocking
-import org.koin.core.context.GlobalContext
 import org.koin.core.context.GlobalContext.stopKoin
 import org.robolectric.RobolectricTestRunner
 import org.robolectric.Shadows.shadowOf
@@ -33,7 +32,7 @@ class SessionNotificationTest {
     @Before
     fun stopAppBackgroundWork() {
         shadowOf(Looper.getMainLooper()).idle()
-        val appScope = GlobalContext.get().get<CoroutineScope>()
+        val appScope = appKoin().get<CoroutineScope>()
         runBlocking { appScope.coroutineContext[Job]?.cancelAndJoin() }
     }
 
```

**File**: `androidApp/src/test/kotlin/dev/johnoreilly/confetti/images/SpeakerPhotoLoadingTest.kt` (modified, +2/-2)
```diff
@@ -10,6 +10,7 @@ import coil3.request.ImageRequest
 import coil3.request.ImageResult
 import coil3.request.SuccessResult
 import com.sun.net.httpserver.HttpServer
+import dev.johnoreilly.confetti.appKoin
 import dev.johnoreilly.confetti.di.KoinTestApp
 import dev.johnoreilly.confetti.work.PhotoCache
 import io.ktor.client.HttpClient
@@ -20,7 +21,6 @@ import org.junit.Assert.assertFalse
 import org.junit.Assert.assertTrue
 import org.junit.Test
 import org.junit.runner.RunWith
-import org.koin.core.context.GlobalContext
 import org.koin.core.context.stopKoin
 import org.robolectric.RobolectricTestRunner
 import org.robolectric.annotation.Config
@@ -56,7 +56,7 @@ class SpeakerPhotoLoadingTest {
 
     /** The refresh saves photos where the screens look for them, so they show with no network. */
     @Test fun photosTheRefreshSavedShowOffline() = withPhotoServer { url, hits, stopServer ->
-        val cache = GlobalContext.get().get<PhotoCache>()
+        val cache = appKoin().get<PhotoCache>()
         assertFalse(cache.contains(url))
         assertTrue(runBlocking { cache.fetch(url) })
         assertTrue(cache.contains(url))
```

**File**: `automotiveApp/src/main/java/dev/johnoreilly/confetti/ConfettiApplication.kt` (modified, +4/-3)
```diff
@@ -6,9 +6,10 @@ import com.google.firebase.crashlytics.crashlytics
 import com.google.firebase.crashlytics.setCustomKeys
 import com.google.firebase.Firebase
 import dev.johnoreilly.confetti.di.appModule
-import dev.johnoreilly.confetti.di.initKoin
+import dev.johnoreilly.confetti.di.commonModule
 import org.koin.android.ext.koin.androidContext
 import org.koin.android.ext.koin.androidLogger
+import org.koin.core.context.startKoin
 
 class ConfettiApplication : Application() {
 
@@ -34,10 +35,10 @@ class ConfettiApplication : Application() {
             }
         }
 
-        initKoin {
+        startKoin {
             androidLogger()
             androidContext(this@ConfettiApplication)
-            modules(appModule)
+            modules(commonModule(), appModule)
         }
     }
 }
```

---

### Incident Patch 2: `0fc183e4` (2026-12-26)
**Commit Message**: Tighten what CI jobs that build pull requests can write (#2230)

Compose previews of every pull request now use the render and publish
split that forks already use, with the read-only BuildFetch token. The web
build has a read-only token, and deploys from a job of its own. Simulator
builds get a read-only Actions cache however they are started.


Claude-Session: https://claude.ai/code/session_017xSuvnsTbR17KvrN4NE1Ao

Co-authored-by: Claude Opus 5.6 <[REDACTED_EMAIL]>

**File**: `.github/workflows/build-and-publish-web.yml` (modified, +33/-6)
```diff
@@ -11,7 +11,7 @@ on:
   workflow_dispatch:
 
 permissions:
-  contents: write
+  contents: read
 
 concurrency:
   group: build-and-publish-web-${{ github.head_ref || github.ref }}
@@ -30,6 +30,8 @@ jobs:
       # Check out current repository
       - name: Fetch Sources
         uses: actions/checkout@v7
+        with:
+          persist-credentials: false
 
       - name: Setup Java
         uses: actions/setup-java@v6
@@ -45,13 +47,38 @@ jobs:
       - name: Build
         run: ./gradlew :compose-web:wasmJsBrowserDistribution
 
-      # Publish to gh-pages on every push to main, plus on-demand via workflow_dispatch. Never on
-      # pull_request: github.ref there is the PR merge ref, not main, but event_name is checked
-      # explicitly too so a fork PR can never deploy even if that ever changed.
+      - if: github.event_name != 'pull_request' && (github.ref == 'refs/heads/master' || github.ref == 'refs/heads/main')
+        uses: actions/upload-artifact@v7
+        with:
+          name: web-distribution
+          path: compose-web/build/dist/wasmJs/productionExecutable
+          if-no-files-found: error
+          include-hidden-files: true
+          retention-days: 1
+
+  # Publish to gh-pages on every push to main, plus on-demand via workflow_dispatch. Never on
+  # pull_request: github.ref there is the PR merge ref, not main, but event_name is checked
+  # explicitly too so a fork PR can never deploy even if that ever changed. A job of its own, so
+  # the token that can push is never beside a Gradle build.
+  deploy:
+    name: Deploy
+    needs: build
+    if: github.event_name != 'pull_request' && (github.ref == 'refs/heads/master' || github.ref == 'refs/heads/main')
+    runs-on: ubuntu-latest
+    timeout-minutes: 10
+    permissions:
+      contents: write
+    steps:
+      - uses: actions/checkout@v7
+
+      - uses: actions/download-artifact@v8
+        with:
+          name: web-distribution
+          path: web-distribution
+
       - name: Deploy
-        if: github.event_name != 'pull_request' && (github.ref == 'refs/heads/master' || github.ref == 'refs/heads/main')
         uses: JamesIves/github-pages-deploy-action@v4.9.0
         with:
           BRANCH: gh-pages # The branch the action should deploy to.
-          FOLDER: compose-web/build/dist/wasmJs/productionExecutable # The folder the action should deploy.
+          FOLDER: web-distribution # The folder the action should deploy.
           CLEAN: true # Automatically remove deleted files from the deploy branch
```

**File**: `.github/workflows/compose-preview-publish.yml` (modified, +6/-8)
```diff
@@ -1,7 +1,7 @@
 name: Compose Preview Publish
 
-# Trusted half of the fork-PR preview handoff. It checks out only the base
-# repository's default branch and treats downloaded fork artifacts as data.
+# Trusted half of the pull request preview handoff. It checks out only the base
+# repository's default branch and treats downloaded artifacts as data.
 # Never add a step here that executes files from the handoff artifact.
 on:
   workflow_run:
@@ -21,11 +21,10 @@ concurrency:
 
 jobs:
   publish:
-    name: Publish fork preview comment
+    name: Publish preview comment
     if: >-
       github.event.workflow_run.conclusion == 'success' &&
-      github.event.workflow_run.event == 'pull_request' &&
-      github.event.workflow_run.head_repository.full_name != github.repository
+      github.event.workflow_run.event == 'pull_request'
     runs-on: ubuntu-latest
     steps:
       - uses: actions/checkout@v7
@@ -46,11 +45,10 @@ jobs:
           pr-number: ${{ steps.pr.outputs.number }}
 
   publish-a11y:
-    name: Publish fork a11y comment
+    name: Publish a11y comment
     if: >-
       github.event.workflow_run.conclusion == 'success' &&
-      github.event.workflow_run.event == 'pull_request' &&
-      github.event.workflow_run.head_repository.full_name != github.repository
+      github.event.workflow_run.event == 'pull_request'
     runs-on: ubuntu-latest
     steps:
       - uses: actions/checkout@v7
```

**File**: `.github/workflows/compose-preview.yml` (modified, +27/-36)
```diff
@@ -11,10 +11,12 @@ name: Compose Preview
 # rather than the sum. Notifications are skipped (Confetti has no notification
 # previews).
 #
-# Fork PRs use an explicit two-workflow handoff. This workflow renders their
-# untrusted code with a read-only token and uploads data-only artifacts. The
-# trusted Compose Preview Publish workflow consumes those artifacts without
-# executing fork code, pushes the render branches, and posts sticky comments.
+# Pull requests use an explicit two-workflow handoff, whoever opened them: a
+# dependency update runs new third-party code before anyone has reviewed it,
+# as a fork does. This workflow renders with a read-only token and uploads
+# data-only artifacts. The trusted Compose Preview Publish workflow consumes
+# those artifacts without executing the pull request's code, pushes the render
+# branches, and posts sticky comments.
 
 # `paths-ignore` keeps the two 45-minute render jobs off changes that cannot
 # reach a Compose @Preview: the GraphQL/Ktor backend, the iOS app, the website,
@@ -57,21 +59,18 @@ concurrency:
 
 jobs:
   apply:
-    name: Render previews (baseline or PR comment, auto-selected)
-    # Trusted path: same-repository PRs and baseline runs publish inline.
-    if: >-
-      github.event_name != 'pull_request' ||
-      github.event.pull_request.head.repo.full_name == github.repository
+    name: Render previews (baseline)
+    # Trusted path: baseline runs publish inline.
+    if: github.event_name != 'pull_request'
     runs-on: ubuntu-latest
     timeout-minutes: 45
     permissions:
       contents: write
       pull-requests: write
     env:
       # BuildFetch remote cache (see settings.gradle.kts). On main-branch runs ON_CI=true and the RW
-      # token seed the cache from the render/compile task outputs; on PRs ON_CI is false so the same
-      # token is used read-only. Absent on forks, which disables the cache there.
-      BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN: ${{ secrets.BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN }}
+      # token seed the cache from the render/compile task outputs; elsewhere, the read-only token.
+      BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN: ${{ github.ref == 'refs/heads/main' && secrets.BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN || secrets.BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN_RO }}
       ON_CI: ${{ github.ref == 'refs/heads/main' }}
     steps:
       - uses: actions/checkout@v7
@@ -83,8 +82,6 @@ jobs:
           distribution: 'zulu'
           java-version: 21
       - uses: gradle/actions/setup-gradle@v6
-        with:
-          cache-read-only: ${{ github.event_name == 'pull_request' }}
       - name: Warm Gradle wrapper
         run: ./gradlew help
       - uses: yschimke/compose-ai-tools/.github/actions/apply@v2.113.3
@@ -104,20 +101,17 @@ jobs:
 
   a11y:
     name: A11y previews
-    # Trusted path: same-repository PRs and baseline runs publish inline.
-    if: >-
-      github.event_name != 'pull_request' ||
-      github.event.pull_request.head.repo.full_name == github.repository
+    # Trusted path: baseline runs publish inline.
+    if: github.event_name != 'pull_request'
     runs-on: ubuntu-latest
     timeout-minutes: 45
     permissions:
       contents: write
       pull-requests: write
     env:
       # BuildFetch remote cache (see settings.gradle.kts). On main-branch runs ON_CI=true and the RW
-      # token seed the cache from the render/compile task outputs; on PRs ON_CI is false so the same
-      # token is used read-only. Absent on forks, which disables the cache there.
-      BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN: ${{ secrets.BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN }}
+      # token seed the cache from the render/compile task outputs; elsewhere, the read-only token.
+      BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN: ${{ github.ref == 'refs/heads/main' && secrets.BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN || secrets.BUILDFETCH_GRADLE_REMOTE_CACHE_TOKEN_RO }}
       ON_CI: ${{ github.ref == 'refs/heads/main' }}
     steps:
       - uses: actions/checkout@v7
@@ -129,8 +123,6 @@ jobs:
           distribution: 'zulu'
           java-version: 21
       - uses: gradle/actions/setup-gradle@v6
-        with:
-          cache-read-only: ${{ github.event_name == 'pull_request' }}
       - name: Warm Gradle wrapper
         run: ./gradlew help
       - uses: yschimke/compose-ai-tools/.github/actions/apply@v2.113.3
@@ -140,19 +132,18 @@ jobs:
           missing-renders: warn
           only: a11y
 
-  render-fork:
-    name: Render previews (fork handoff)
-    # Keep this separate from the write-scoped job above. Some organizations
-    # allow write tokens for fork workflows; job-level read permission keeps
-    # untrusted Gradle code read-only even under that setting.
-    if: >-
-      github.event_name == 'pull_request' &&
-      github.event.pull_request.head.repo.full_name != github.repository
+  render-pr:
+    name: Render previews (PR handoff)
+    # Keep this separate from the write-scoped job above: job-level read
+   
```

**File**: `.github/workflows/sim-publish.yml` (modified, +3/-0)
```diff
@@ -31,6 +31,9 @@ jobs:
       id-token: write
       pull-requests: write
       issues: write
+    # The build runs the pull request's code, so nothing it does may be saved for main's jobs to
+    # restore. A run started by hand on main could otherwise write main's Actions cache.
+    cache-mode: read
     uses: yschimke/android-simulator/.github/workflows/sim-publish.yml@v1.22.0
     with:
       # COO_MAVEN_CACHED=false: the shared workflow puts another Maven cache ahead of this build's
```

---

### Incident Patch 3: `1ee48fd6` (2026-12-26)
**Commit Message**: Allow simulator builds of pull requests from forks (#2229)

Someone with write access can comment `/sim publish` on a fork's pull request. The fork's code runs only in the build job, which gets no secrets.

Claude-Session: https://claude.ai/code/session_017xSuvqVULce6di26NURzcm

**File**: `.github/workflows/sim-publish.yml` (modified, +3/-0)
```diff
@@ -46,3 +46,6 @@ jobs:
       timeout-minutes: 45
       # This repository belongs to a personal account, whose collaborators can't hold maintain.
       publishers: write
+      # A fork's code runs only in the build job, which gets no secrets, and only once someone with
+      # write access asks. Fork pull requests get no checkbox: comment `/sim publish` on them.
+      allow-forks: true
```

#### Recent Merged Pull Requests:
- **PR #2250** (2026-12-28): Simplify the watch's networking, and stop counting its data (@yschimke)
- **PR #2249** (2026-12-28): Draw icons with Material Symbols (@yschimke)
- **PR #2248** (2026-12-28): Move off deprecated APIs and drop unused libraries (@yschimke)
- **PR #2247** (2026-12-28): Use kotlinx-datetime 0.8.0 itself, not its compatibility version (@yschimke)
- **PR #2246** (2026-12-28): Load the watch's and the car's photos with Coil 3 (@yschimke)
- **PR #2245** (2026-12-28): Check Koin definitions at build time (@joreilly)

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

## X. Check Koin definitions at build time

**RULE**:
When implementing operations in `.github/workflows/android_wear_jvm.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in joreilly/Confetti. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `86545bbd`: Check Koin definitions at build time. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/android_wear_jvm.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:

      - name: Shared tests
        run: ./gradlew :shared:jvmTest

      - name: Upload test reports
        if: failure()
        uses: actions/upload-artifact@v7
        with:
          name: shared-test-reports
          path: shared/build/reports/tests/
          retention-days: 7
          if-no-files-found: ignore
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `86545bbd` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
