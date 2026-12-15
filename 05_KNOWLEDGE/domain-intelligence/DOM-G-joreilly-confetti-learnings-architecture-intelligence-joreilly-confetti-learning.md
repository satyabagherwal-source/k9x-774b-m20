# Domain G — Architecture Intelligence: Architecture Intelligence: joreilly-confetti-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "joreilly-confetti-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T06:59:58.316Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-joreilly-confetti-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [joreilly-confetti-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T06:59:58.316Z`  
> **Learning ID**: `LEARN-EVO-joreilly-confetti-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), F (Design Intelligence), M (Feedback & Evolution Intelligence), A (Human & Need Intelligence), D (Research & Knowledge Intelligence), I (Content & Information Intelligence), B (Product Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from joreilly-confetti-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/joreilly-confetti-learnings.md`  
> **Source**: github ([https://github.com/joreilly/Confetti](https://github.com/joreilly/Confetti))  
> **Source Version**: `2c740c1f`  
> **License**: Apache-2.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-15T06:59:45.496Z  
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
> **Harvest Timestamp**: 2026-12-15T06:59:45.491Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `joreilly/Confetti`
- **Description**: KMP/CMP GraphQL based conference project with Jetpack Compose Android, Compose for Wear, and Compose Multiplatform Desktop, Web and iOS clients along with GraphQL backend.
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1069 stars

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

### Incident Patch 1: `ca279113` (2026-12-11)
**Commit Message**: fix(wear): phone owns the conference and sign-in; changes on either device apply to both (#2113)

* fix(wear): when paired, the phone's conference and sign-in win

The watch already preferred the phone's conference, but still offered
its own choice, which was silently reverted on the next launch, and a
Sign out that the phone's token undid on the next launch. And it only
picked up a conference chosen on the phone after a restart.

- The watch follows the phone's conference live: a phone change while
  the app is open (or still on the first-run list) switches to it.
- Settings shows Change Conference as "Set on your phone" (disabled)
  when the phone has chosen one.
- Signed in through the phone, Settings shows the account as "Signed in
  on your phone" instead of a Sign out that wouldn't stick.

A watch without a phone choice or sign-in is unchanged.

Claude-Session: https://claude.ai/code/session_017xSuvnnCbPgPjd8YuuBKbv

* fix(wear): conference and sign-out changes on either device apply to both

The phone owns the conference and the sign-in, but the watch can now
change them too: picking a conference on the watch, or signing out on
the watch, sends a request over the Wearable Me

**File**: `androidApp/src/main/AndroidManifest.xml` (modified, +13/-0)
```diff
@@ -68,6 +68,19 @@
             </intent-filter>
         </receiver>
 
+        <!-- Requests from the paired watch: the phone owns the conference and the sign-in. -->
+        <service
+            android:name="dev.johnoreilly.confetti.wear.WearRequestListenerService"
+            android:exported="true">
+            <intent-filter>
+                <action android:name="com.google.android.gms.wearable.MESSAGE_RECEIVED" />
+                <data
+                    android:host="*"
+                    android:pathPrefix="/confetti/request/"
+                    android:scheme="wear" />
+            </intent-filter>
+        </service>
+
         <service
             android:name="dev.johnoreilly.confetti.functions.ConfettiAppFunctionService"
             android:permission="android.permission.BIND_APP_FUNCTION_SERVICE"
```

**File**: `androidApp/src/main/java/dev/johnoreilly/confetti/wear/WearRequestListenerService.kt` (added, +30/-0)
```diff
@@ -0,0 +1,30 @@
+package dev.johnoreilly.confetti.wear
+
+import com.google.android.gms.wearable.MessageEvent
+import com.google.android.gms.wearable.WearableListenerService
+import dev.johnoreilly.confetti.ConfettiRepository
+import dev.johnoreilly.confetti.account.SignInProcess
+import kotlinx.coroutines.runBlocking
+import org.koin.android.ext.android.inject
+
+/**
+ * Applies the watch's [WearRequests] on the phone, which owns the conference and the sign-in.
+ * Each change syncs back to the watch through [WearSettingsSync], so it lands on both devices.
+ */
+class WearRequestListenerService : WearableListenerService() {
+    private val repository: ConfettiRepository by inject()
+    private val signInProcess: SignInProcess by inject()
+
+    // Called on a background thread; block it until the change is stored.
+    override fun onMessageReceived(messageEvent: MessageEvent) {
+        when (messageEvent.path) {
+            WearRequests.SET_CONFERENCE -> {
+                val (conference, themeColor) =
+                    WearRequests.decodeConference(messageEvent.data) ?: return
+                runBlocking { repository.setConference(conference, themeColor) }
+            }
+
+            WearRequests.SIGN_OUT -> runBlocking { signInProcess.signOut() }
+        }
+    }
+}
```

**File**: `androidApp/src/test/kotlin/dev/johnoreilly/confetti/SessionNotificationTest.kt` (modified, +17/-0)
```diff
@@ -2,15 +2,22 @@ package dev.johnoreilly.confetti
 
 import android.app.AlarmManager
 import android.content.Context
+import android.os.Looper
 import androidx.test.core.app.ApplicationProvider
 import dev.johnoreilly.confetti.work.SessionAlarmReceiver
 import dev.johnoreilly.confetti.work.SessionAlarmManager
 import org.junit.After
 import org.junit.Assert.assertEquals
 import org.junit.Assert.assertNotNull
 import org.junit.Assert.assertNull
+import org.junit.Before
 import org.junit.Test
 import org.junit.runner.RunWith
+import kotlinx.coroutines.CoroutineScope
+import kotlinx.coroutines.Job
+import kotlinx.coroutines.cancelAndJoin
+import kotlinx.coroutines.runBlocking
+import org.koin.core.context.GlobalContext
 import org.koin.core.context.GlobalContext.stopKoin
 import org.robolectric.RobolectricTestRunner
 import org.robolectric.Shadows.shadowOf
@@ -26,6 +33,16 @@ import org.robolectric.annotation.SQLiteMode
 @SQLiteMode(SQLiteMode.Mode.LEGACY)
 class SessionNotificationTest {
 
+    // The real ConfettiApplication starts SessionNotificationSender, which on the app-wide
+    // Dispatchers.Default scope cancels every alarm while nobody is signed in. Left running, that
+    // races with the alarms these tests schedule. Let startup run, then stop and drain that scope.
+    @Before
+    fun stopAppBackgroundWork() {
+        shadowOf(Looper.getMainLooper()).idle()
+        val appScope = GlobalContext.get().get<CoroutineScope>()
+        runBlocking { appScope.coroutineContext[Job]?.cancelAndJoin() }
+    }
+
     @After
     fun tearDown() {
         stopKoin()
```

**File**: `shared/src/androidMain/kotlin/dev/johnoreilly/confetti/wear/WearRequests.kt` (added, +26/-0)
```diff
@@ -0,0 +1,26 @@
+package dev.johnoreilly.confetti.wear
+
+/**
+ * Requests the watch sends the phone over the Wearable Data Layer (`MessageClient`).
+ *
+ * The phone owns the conference and the sign-in: the watch asks the phone to change them, and the
+ * phone's [dev.johnoreilly.confetti.wear.proto.WearSettings] sync carries the result back to the
+ * watch. So a change made on either device applies to both.
+ */
+object WearRequests {
+    /** Payload: [encodeConference]. */
+    const val SET_CONFERENCE = "/confetti/request/set_conference"
+
+    /** No payload. */
+    const val SIGN_OUT = "/confetti/request/sign_out"
+
+    fun encodeConference(conference: String, themeColor: String?): ByteArray =
+        listOfNotNull(conference, themeColor).joinToString("\n").encodeToByteArray()
+
+    /** The conference id and its theme color, or null for a malformed payload. */
+    fun decodeConference(data: ByteArray): Pair<String, String?>? {
+        val parts = data.decodeToString().split("\n", limit = 2)
+        val conference = parts[0].takeIf { it.isNotBlank() } ?: return null
+        return conference to parts.getOrNull(1)?.takeIf { it.isNotBlank() }
+    }
+}
```

**File**: `shared/src/commonMain/kotlin/dev/johnoreilly/confetti/ConfettiRepository.kt` (modified, +2/-1)
```diff
@@ -245,10 +245,11 @@ class ConfettiRepository : KoinComponent {
 
     suspend fun setConference(conference: String, conferenceThemeColor: String?) {
         println(conference)
-        appSettings.setConference(conference)
+        // Color first: whoever follows the conference setting reads the new conference's color.
         conferenceThemeColor?.let {
             appSettings.setConferenceThemeColor(conferenceThemeColor)
         }
+        appSettings.setConference(conference)
         updateConfenceListeners(conference, conferenceThemeColor)
     }
 
```

**File**: `shared/src/commonMain/kotlin/dev/johnoreilly/confetti/decompose/AppComponent.kt` (modified, +20/-0)
```diff
@@ -16,6 +16,7 @@ import dev.johnoreilly.confetti.auth.Authentication
 import dev.johnoreilly.confetti.auth.User
 import dev.johnoreilly.confetti.decompose.AppComponent.Child
 import dev.johnoreilly.confetti.work.NotificationSender
+import kotlinx.coroutines.flow.distinctUntilChanged
 import kotlinx.coroutines.launch
 import kotlinx.serialization.Serializable
 import org.koin.core.component.KoinComponent
@@ -77,6 +78,8 @@ class DefaultAppComponent(
                 }
         }
 
+        followConferenceSetting()
+
         coroutineScope.launch {
             if (initialConferenceId != null) {
                 selectAndNavigateToDeepLinkedConference(initialConferenceId, initialSessionId)
@@ -100,6 +103,23 @@ class DefaultAppComponent(
     }
 
 
+    /**
+     * The conference can change without this UI choosing it: a paired watch asks the phone to switch,
+     * or an App Function sets it. Follow it once the app is showing a conference or the conference
+     * list; a choice made in this UI already shows that conference, so it's a no-op then.
+     */
+    private fun followConferenceSetting() {
+        coroutineScope.launch {
+            repository.getConferenceFlow().distinctUntilChanged().collect { conference ->
+                if (conference == AppSettings.CONFERENCE_NOT_SET) return@collect
+                val configs = stack.value.items.map { it.configuration }
+                if (configs.any { it is Config.Loading || it is Config.Onboarding }) return@collect
+                if (configs.any { it is Config.Conference && it.conference == conference }) return@collect
+                showConference(conference = conference, conferenceThemeColor = repository.getConferenceThemeColor())
+            }
+        }
+    }
+
     override fun setUser(user: User?) {
         val previousUid = this.user?.uid
         this.user = user
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/di/AppModule.kt` (modified, +2/-0)
```diff
@@ -40,6 +40,7 @@ import dev.johnoreilly.confetti.wear.auth.WearAuthentication
 import dev.johnoreilly.confetti.wear.complication.ComplicationUpdater
 import dev.johnoreilly.confetti.wear.components.wearPhotoUrl
 import dev.johnoreilly.confetti.wear.networks.WearNetworkingRules
+import dev.johnoreilly.confetti.wear.settings.PhoneRequests
 import dev.johnoreilly.confetti.wear.settings.PhoneSettingsSync
 import dev.johnoreilly.confetti.wear.settings.WearPreferencesStore
 import dev.johnoreilly.confetti.wear.tile.TileSync
@@ -65,6 +66,7 @@ val appModule = module {
     // Confetti's own composables; the sduiDebug build overrides it with Livery's.
     single<WearComponents> { NativeWearComponents }
     singleOf(::PhoneSettingsSync)
+    single { PhoneRequests(androidContext()) }
     single { TileService.getUpdater(androidContext()) }
     singleOf(::ComplicationUpdater)
     singleOf(::TileUpdater)
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/navigation/Routing.kt` (modified, +2/-0)
```diff
@@ -23,6 +23,8 @@ fun DefaultWearAppComponent.buildChild(config: Config, componentContext: Compone
                     onConferenceSelected = { conference ->
                         coroutineScope.launch {
                             repository.setConference(conference = conference.id, conferenceThemeColor = conference.themeColor)
+                            // The phone owns the choice: ask it to switch too, so both devices agree.
+                            phoneRequests.setConference(conference.id, conference.themeColor)
                         }
                         showConference(conference = conference.id)
                     },
```

---

### Incident Patch 2: `5844e686` (2026-12-11)
**Commit Message**: fix(wear): bookmark and conference-switch usability issues (#2112)

* fix(wear): bookmark and conference-switch usability issues

Found by driving the Wear app standalone and paired with a phone in
android-simulator:

- Back from Settings > Change Conference left the app (the picker
  replaced the whole stack), so a switch could not be cancelled. The
  picker is now pushed on top of Settings.
- Signed out, swiping a session card offered "Bookmark", which sent the
  mutation without a token and silently did nothing. The action is
  hidden until the user is signed in.
- The All Bookmarks list offered "Unbookmark" wired to no-op lambdas.
  The dead action is removed.
- A failed bookmarks fetch (offline, or a rejected/expired token, 401)
  turned the whole day's schedule into "Couldn't load sessions. Check
  your connection", although the public session data had loaded. The
  schedule now shows without bookmark state instead. Shared code, so
  this also applies to the phone.

Claude-Session: https://claude.ai/code/session_017xSuvnnCbPgPjd8YuuBKbv

* fix(wear): keep TimeText visible when the home screen finishes loading

When the conference data arrived, the home header grew (conference

**File**: `shared/src/commonMain/kotlin/dev/johnoreilly/confetti/decompose/SessionsComponent.kt` (modified, +8/-4)
```diff
@@ -383,13 +383,17 @@ class SessionsSimpleComponent(
         val bookmarksData = bookmarksResponse.data
         val sessionsData = sessionsResponse.data
 
-        if (sessionsData == null || bookmarksData == null) {
-            bookmarksResponse.exception?.printStackTrace()
+        if (sessionsData == null) {
             sessionsResponse.exception?.printStackTrace()
-            bookmarksResponse.errors?.let { println(it) }
             sessionsResponse.errors?.let { println(it) }
             return SessionsUiState.Error
         }
+        if (bookmarksData == null) {
+            // The schedule is public; a failed bookmarks fetch (offline, or an expired or
+            // rejected sign-in token) must not hide it behind "Couldn't load sessions".
+            bookmarksResponse.exception?.printStackTrace()
+            bookmarksResponse.errors?.let { println(it) }
+        }
 
         val parsed = getOrParseConferenceData(sessionsData)
 
@@ -408,7 +412,7 @@ class SessionsSimpleComponent(
             sessionsByStartTimeList = parsed.sessionsByStartTimeList,
             speakers = parsed.speakers,
             rooms = parsed.rooms,
-            bookmarks = bookmarksData.bookmarks?.sessionIds.orEmpty().toSet(),
+            bookmarks = bookmarksData?.bookmarks?.sessionIds.orEmpty().toSet(),
             isRefreshing = isRefreshing,
             searchString = searchString,
             selectedSessionId = selectedSessionId,
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/bookmarks/BookmarksRoute.kt` (modified, +4/-2)
```diff
@@ -17,7 +17,9 @@ fun BookmarksRoute(
         sessionSelected = {
             component.onSessionClicked(it)
         },
-        addBookmark = {},
-        removeBookmark = {}
+        // Removing from this list isn't wired to the account yet (the list is a one-shot
+        // network query and would not update), so don't offer an Unbookmark that does nothing.
+        addBookmark = null,
+        removeBookmark = null,
     )
 }
\ No newline at end of file
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/bookmarks/BookmarksScreen.kt` (modified, +5/-4)
```diff
@@ -43,8 +43,9 @@ context(components: WearComponents)
 fun BookmarksScreen(
     uiState: QueryResult<BookmarksUiState>,
     sessionSelected: (String) -> Unit,
-    addBookmark: (sessionId: String) -> Unit,
-    removeBookmark: (sessionId: String) -> Unit,
+    // Null hides the swipe-to-unbookmark action on the cards.
+    addBookmark: ((sessionId: String) -> Unit)?,
+    removeBookmark: ((sessionId: String) -> Unit)?,
     modifier: Modifier = Modifier,
 ) {
     val columnState = rememberTransformingLazyColumnState()
@@ -139,8 +140,8 @@ fun BookmarksScreen(
                                 },
                                 currentTime = uiState.result.now,
                                 isBookmarked = true,
-                                addBookmark = {},
-                                removeBookmark = {},
+                                addBookmark = addBookmark,
+                                removeBookmark = removeBookmark,
                                 modifier = Modifier
                                     .fillMaxWidth()
                                     .transformedHeight(this, transformationSpec)
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/home/HomeComponent.kt` (modified, +5/-0)
```diff
@@ -23,6 +23,9 @@ interface HomeComponent {
 
     val bookmarksUiState: StateFlow<QueryResult<BookmarksUiState>>
 
+    /** Bookmarks are saved to the signed-in account; without one there is nothing to save to. */
+    val canBookmark: Boolean
+
     fun onSessionClicked(session: String)
     fun onDayClicked(it: LocalDate)
     fun onSettingsClicked()
@@ -44,6 +47,8 @@ class DefaultHomeComponent(
 
     val repository: ConfettiRepository by inject()
 
+    override val canBookmark: Boolean = user != null
+
     override val uiState: StateFlow<QueryResult<HomeUiState>> =
         repository.conferenceHomeData(conference = conference, fetchPolicy = FetchPolicy.CacheFirst).toUiState {
             it.toUiState()
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/home/HomeRoute.kt` (modified, +2/-2)
```diff
@@ -37,7 +37,7 @@ fun HomeRoute(
             onBookmarksClick = {
                 component.onBookmarksClick()
             },
-            addBookmark = { component.addBookmark(it) },
-            removeBookmark = { component.removeBookmark(it) },
+            addBookmark = if (component.canBookmark) { { component.addBookmark(it) } } else null,
+            removeBookmark = if (component.canBookmark) { { component.removeBookmark(it) } } else null,
         )
 }
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/home/HomeScreen.kt` (modified, +20/-0)
```diff
@@ -8,8 +8,13 @@ import androidx.compose.foundation.layout.size
 import androidx.compose.material.icons.Icons
 import androidx.compose.material.icons.filled.Settings
 import androidx.compose.runtime.Composable
+import androidx.compose.runtime.LaunchedEffect
+import androidx.compose.runtime.getValue
 import androidx.compose.runtime.key
+import androidx.compose.runtime.mutableStateOf
 import androidx.compose.runtime.remember
+import androidx.compose.runtime.setValue
+import androidx.compose.runtime.snapshotFlow
 import androidx.compose.ui.Alignment
 import androidx.compose.ui.Modifier
 import androidx.compose.ui.graphics.graphicsLayer
@@ -60,6 +65,7 @@ import dev.johnoreilly.confetti.wear.preview.ConferenceFixtures
 import dev.johnoreilly.confetti.wear.preview.ConfettiPreviewScaffold
 import dev.johnoreilly.confetti.wear.ui.conferenceThemeFor
 import dev.johnoreilly.confetti.wear.preview.TestFixtures
+import kotlinx.coroutines.flow.first
 import kotlinx.datetime.LocalDate
 import kotlinx.datetime.toJavaLocalDate
 import kotlinx.datetime.toKotlinLocalDateTime
@@ -84,6 +90,20 @@ fun HomeScreen(
     val columnState = rememberTransformingLazyColumnState()
     val transformationSpec = rememberTransformationSpec()
     val placeholderState = rememberPlaceholderState(uiState is QueryResult.Loading)
+
+    // The list keeps its anchor item (below the header) in place, so when the data lands and the
+    // header grows (conference icon, real name) the list is pushed up and TimeText scrolls away.
+    // Until the user scrolls it themselves, pin the list to the top each time a load finishes.
+    // requestScrollToItem from composition is applied in this same layout pass: no visible jump.
+    var userScrolled by remember { mutableStateOf(false) }
+    LaunchedEffect(columnState) {
+        snapshotFlow { columnState.isScrollInProgress }.first { it }
+        userScrolled = true
+    }
+    remember(uiState is QueryResult.Loading, bookmarksUiState is QueryResult.Loading) {
+        if (!userScrolled) columnState.requestScrollToItem(0)
+    }
+
     ScreenScaffold(
         modifier = modifier,
         scrollState = columnState,
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/navigation/Routing.kt` (modified, +3/-1)
```diff
@@ -70,7 +70,9 @@ fun DefaultWearAppComponent.buildChild(config: Config, componentContext: Compone
         is Config.Settings -> Child.Settings(
             DefaultSettingsComponent(
                 componentContext,
-                onNavigateToConferences = this::showConferences,
+                // Pushed, not replaceAll: Back from the picker returns to Settings
+                // instead of leaving the app with no way to cancel the switch.
+                onNavigateToConferences = { navigation.push(Config.Conferences) },
                 onSignOut = this.onSignOut,
                 onSignIn = this.onSignIn,
             )
```

**File**: `wearApp/src/main/java/dev/johnoreilly/confetti/wear/sessions/ConferenceSessionsComponent.kt` (modified, +5/-0)
```diff
@@ -21,6 +21,9 @@ interface ConferenceSessionsComponent {
 
     fun onSessionClicked(session: String)
 
+    /** Bookmarks are saved to the signed-in account; without one there is nothing to save to. */
+    val canBookmark: Boolean get() = true
+
     fun addBookmark(sessionId: String)
     fun removeBookmark(sessionId: String)
     fun refresh() {}
@@ -45,6 +48,8 @@ class DefaultConferenceSessionsComponent(
 
     val repository: ConfettiRepository = get()
 
+    override val canBookmark: Boolean = user != null
+
     override val uiState: Value<SessionsUiState> = simpleComponent.uiState.asValue(lifecycle = lifecycle)
 
     override fun onSessionClicked(session: String) {
```

---

### Incident Patch 3: `763683ac` (2026-12-12)
**Commit Message**: fix(livery): hold the sdui top bar title to the bar's height (#2123)

The conference title designs fill their box, and the centred top app bar
measures its title against the whole screen and grows to fit it, so once
the Livery title loaded it took the page: the title sat in the middle of
the screen and the schedule, speakers and bookmarks lists had no room.


Claude-Session: https://claude.ai/code/session_017xSuvpppesRGppyjQ3cPc8

Co-authored-by: Claude <[REDACTED_EMAIL]>

**File**: `livery/android/src/main/kotlin/dev/johnoreilly/confetti/ui/livery/ConferenceSlots.kt` (modified, +9/-1)
```diff
@@ -1,5 +1,8 @@
 package dev.johnoreilly.confetti.ui.livery
 
+import androidx.compose.foundation.layout.fillMaxWidth
+import androidx.compose.foundation.layout.height
+import androidx.compose.material3.TopAppBarDefaults
 import androidx.compose.runtime.Composable
 import androidx.compose.runtime.LaunchedEffect
 import androidx.compose.runtime.getValue
@@ -203,12 +206,17 @@ class LiveryComponents(
         }
     }
 
-    /** The top bar's title, as the conference's title design draws it; Material's where it has none. */
+    /**
+     * The top bar's title, as the conference's title design draws it; Material's where it has none.
+     * Held to the bar's own height: the designs fill their box, and the top app bar measures its
+     * title against the whole screen and grows to fit it, so unbounded the title took the page.
+     */
     @Composable
     override fun TopBarTitle(conference: String, title: String) = ConferenceSlot(
         styling = styling,
         conference = conference,
         data = TitleCard(title),
+        modifier = Modifier.fillMaxWidth().height(TopAppBarDefaults.TopAppBarExpandedHeight),
         identity = title,
     ) { _ -> native.TopBarTitle(conference, title) }
 
```

#### Recent Merged Pull Requests:
- **PR #2131** (2026-12-13): Add Android TV app with hallway and room "now and next" displays (@joreilly)
- **PR #2130** (2026-12-13): Replace deprecated window-size-class library with official adaptive API (@joreilly)
- **PR #2129** (closed): Theme toggle (@flaviomartil)
- **PR #2127** (2026-12-13): fix(livery): speaker card photo via avatarUrl() (@yschimke)
- **PR #2126** (2026-12-12): ci: remove the sim-publish workflow (@yschimke)
- **PR #2125** (2026-12-12): ci(sim-publish): let write collaborators publish, on android-simulator v0.49.0 (@yschimke)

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

## X. wear): phone owns the conference and sign-in; changes on either device apply to 

**RULE**:
When implementing operations in `androidApp/src/main/AndroidManifest.xml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in joreilly/Confetti. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ca279113`: wear): phone owns the conference and sign-in; changes on either device apply to both. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `androidApp/src/main/AndroidManifest.xml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
        <!-- Requests from the paired watch: the phone owns the conference and the sign-in. -->
        <service
            android:name="dev.johnoreilly.confetti.wear.WearRequestListenerService"
            android:exported="true">
            <intent-filter>
                <action android:name="com.google.android.gms.wearable.MESSAGE_RECEIVED" />
                <data
                    android:host="*"
                    android:pathPrefix="/confetti/request/"
                    android:scheme="wear" />
            </intent-filter>
        </service>

```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
// Defect-prone omission of boundary validation
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ca279113` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
