# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: msasikanth-twine-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "msasikanth-twine-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T23:02:15.167Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-msasikanth-twine-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [msasikanth-twine-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T23:02:15.167Z`  
> **Learning ID**: `LEARN-EVO-msasikanth-twine-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), K (Quality & Verification Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), F (Design Intelligence), B (Product Intelligence)
- **Confidence Rating**: 65%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from msasikanth-twine-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/msasikanth-twine-learnings.md`  
> **Source**: github ([https://github.com/msasikanth/twine](https://github.com/msasikanth/twine))  
> **Source Version**: `58f61d0f`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-11-29T23:00:47.796Z  
> **Learning ID**: `learn-github-msasikanth-twine`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): msasikanth/twine

> **Canonical Artifact**: `07_PROJECT_LEARNING/msasikanth-twine-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/msasikanth/twine](https://github.com/msasikanth/twine))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-11-29T23:00:47.790Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `msasikanth/twine`
- **Description**: Twine: A multiplatform RSS reader built using Kotlin and Compose
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2456 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/main/kotlin/dev/sasikanth/rss/reader/CloudSyncWorker.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
package dev.sasikanth.rss.reader

import android.content.Context
import androidx.work.Constraints
import androidx.work.CoroutineWorker
import androidx.work.NetworkType
import androidx.work.PeriodicWorkRequest
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkerParameters
import dev.sasikanth.rss.reader.data.sync.SyncCoordinator
import dev.sasikanth.rss.reader.logging.CrashReporter
import java.time.Duration
import kotlinx.coroutines.CancellationException

class CloudSyncWorker(
  context: Context,
  workerParameters: WorkerParameters,
  private val syncCoordinator: SyncCoordinator,
) : CoroutineWorker(context, workerParameters) {

  companion object Companion {

    const val TAG = "CLOUD_SYNC_WORKER"

    fun periodicRequest(): PeriodicWorkRequest {
      val constraints =
        Constraints.Builder()
          .setRequiredNetworkType(NetworkType.CONNECTED)
          .setRequiresBatteryNotLow(true)
          .build()

      return PeriodicWorkRequestBuilder<CloudSyncWorker>(repeatInterval = Duration.ofMinutes(15))
        .setConstraints(constraints)
        .build()
    }
  }

  override suspend fun doWork(): Result {
    return try {
      syncCoordinator.push()
      Result.success()
    } catch (e: CancellationException) {
      Result.failure()
    } catch (e: Exception) {
      CrashReporter.leaveBreadcrumb("Background Worker")
      CrashReporter.log(e)
      Result.failure()
    }
  }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/dev/sasikanth/rss/reader/FeedsRefreshWorker.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */
package dev.sasikanth.rss.reader

import android.content.Context
import androidx.work.Constraints
import androidx.work.CoroutineWorker
import androidx.work.NetworkType
import androidx.work.PeriodicWorkRequest
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkerParameters
import dev.sasikanth.rss.reader.data.refreshpolicy.RefreshPolicy
import dev.sasikanth.rss.reader.data.repository.SettingsRepository
import dev.sasikanth.rss.reader.data.sync.SyncCoordinator
import dev.sasikanth.rss.reader.data.sync.utils.NewArticleNotifier
import dev.sasikanth.rss.reader.logging.CrashReporter
import dev.sasikanth.rss.reader.widget.GlanceWidgetUpdater
import java.time.Duration
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.flow.first

class FeedsRefreshWorker(
  context: Context,
  workerParameters: WorkerParameters,
  private val refreshPolicy: RefreshPolicy,
  private val settingsRepository: SettingsRepository,
  private val syncCoordinator: SyncCoordinator,
  private val newArticleNotifier: NewArticleNotifier,
) : CoroutineWorker(context, workerParameters) {

  companion object {

    const val TAG = "REFRESH_FEEDS"

    fun periodicRequest(): PeriodicWorkRequest {
      val constraints =
        Constraints.Builder()
          .setRequiredNetworkType(NetworkType.CONNECTED)
          .setRequiresBatteryNotLow(true)
          .build()

      return PeriodicWorkRequestBuilder<FeedsRefreshWorker>(repeatInterval = Duration.ofHours(1))
        .setConstraints(constraints)
        .build()
    }
  }

  override suspend fun doWork(): Result {
    if (settingsRepository.enableAutoSync.first().not()) return Result.failure()

    return if (refreshPolicy.hasExpired()) {
      try {
        val lastRefreshedAt = refreshPolicy.fetchLastRefreshedAt()
        syncCoordinator.pull()

        newArticleNotifier.notifyIfNewArticles(
          lastRefreshedAt = lastRefreshedAt,
          title = { count ->
            applicationContext.resources.getQuantityString(
              R.plurals.notification_new_articles_title,
              count,
              count,
            )
          },
          content = { applicationContext.getString(R.string.notification_new_articles_content) },
          perFeedTitle = { feedName, count ->
            applicationContext.resources.getQuantityString(
              R.plurals.notification_new_articles_per_feed_title,
              count,
              feedName,
              count,
            )
          },
        )

        GlanceWidgetUpdater.update(applicationContext)

        Result.success()
      } catch (e: CancellationException) {
        Result.failure()
      } catch (e: Exception) {
        CrashReporter.leaveBreadcrumb("Background Worker")
        CrashReporter.log(e)
        Result.failure()
      }
    } else {
      Result.failure()
    }
  }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/dev/sasikanth/rss/reader/PostsCleanUpWorker.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package dev.sasikanth.rss.reader

import android.content.Context
import androidx.work.Constraints
import androidx.work.CoroutineWorker
import androidx.work.NetworkType
import androidx.work.PeriodicWorkRequest
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkerParameters
import dev.sasikanth.rss.reader.data.repository.RssRepository
import dev.sasikanth.rss.reader.data.repository.SettingsRepository
import dev.sasikanth.rss.reader.logging.CrashReporter
import dev.sasikanth.rss.reader.utils.calculateInstantBeforePeriod
import java.time.Duration
import kotlin.coroutines.cancellation.CancellationException

class PostsCleanUpWorker(
  context: Context,
  workerParameters: WorkerParameters,
  private val rssRepository: RssRepository,
  private val settingsRepository: SettingsRepository,
) : CoroutineWorker(context, workerParameters) {

  companion object {

    const val TAG = "POSTS_CLEAN_UP"

    fun periodicRequest(): PeriodicWorkRequest {
      val constraints =
        Constraints.Builder()
          .setRequiredNetworkType(NetworkType.CONNECTED)
          .setRequiresBatteryNotLow(true)
          .build()

      return PeriodicWorkRequestBuilder<PostsCleanUpWorker>(repeatInterval = Duration.ofDays(1))
        .setConstraints(constraints)
        .build()
    }
  }

  override suspend fun doWork(): Result {
    try {
      val postsDeletionPeriod = settingsRepository.postsDeletionPeriodImmediate()
      val feedsDeletedFrom =
        rssRepository.deleteReadPosts(before = postsDeletionPeriod.calculateInstantBeforePeriod())

      if (feedsDeletedFrom.isNotEmpty()) {
        rssRepository.updateFeedsLastCleanUpAt(feedsDeletedFrom)
      }
      return Result.success()
    } catch (e: CancellationException) {
      // no-op
    } catch (e: Exception) {
      CrashReporter.leaveBreadcrumb("Background Worker")
      CrashReporter.log(e)
    }

    return Result.failure()
  }
}

```

### Core Architecture Module: `core/base/src/androidFoss/kotlin/dev/sasikanth/rss/reader/logging/CrashReporter.android.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 */

package dev.sasikanth.rss.reader.logging

actual object CrashReporter {
  actual fun log(exception: Throwable) {
    // no-op
  }

  actual fun setCustomValue(section: String, key: String, value: String?) {
    // no-op
  }

  actual fun leaveBreadcrumb(message: String) {
    // no-op
  }
}

```

### Core Architecture Module: `core/base/src/androidFull/kotlin/dev/sasikanth/rss/reader/logging/CrashReporter.android.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 */

package dev.sasikanth.rss.reader.logging

import co.touchlab.crashkios.bugsnag.BugsnagKotlin
import com.bugsnag.android.Bugsnag

actual object CrashReporter {
  actual fun log(exception: Throwable) {
    BugsnagKotlin.sendHandledException(exception)
  }

  actual fun setCustomValue(section: String, key: String, value: String?) {
    if (value != null) {
      BugsnagKotlin.setCustomValue(section, key, value)
    }
  }

  actual fun leaveBreadcrumb(message: String) {
    Bugsnag.leaveBreadcrumb(message)
  }
}

```

### Core Architecture Module: `core/base/src/androidMain/kotlin/dev/sasikanth/rss/reader/core/base/widget/AndroidWidgetUpdateBridge.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package dev.sasikanth.rss.reader.core.base.widget

import android.content.Context

object AndroidWidgetUpdateBridge {
  private var updateAction: ((Context) -> Unit)? = null

  fun register(action: (Context) -> Unit) {
    updateAction = action
  }

  fun unregister() {
    updateAction = null
  }

  fun update(context: Context) {
    updateAction?.invoke(context)
  }
}

```

### Core Architecture Module: `core/base/src/androidMain/kotlin/dev/sasikanth/rss/reader/core/base/widget/AndroidWidgetUpdater.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package dev.sasikanth.rss.reader.core.base.widget

import android.content.Context
import me.tatarka.inject.annotations.Inject

@Inject
class AndroidWidgetUpdater(private val context: Context) : WidgetUpdater {
  override fun updateUnreadWidget() {
    AndroidWidgetUpdateBridge.update(context)
  }
}

```

### Core Architecture Module: `core/base/src/androidMain/kotlin/dev/sasikanth/rss/reader/core/base/widget/di/WidgetPlatformComponent.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package dev.sasikanth.rss.reader.core.base.widget.di

import dev.sasikanth.rss.reader.core.base.widget.AndroidWidgetUpdater
import dev.sasikanth.rss.reader.core.base.widget.WidgetUpdater
import dev.sasikanth.rss.reader.di.scopes.AppScope
import me.tatarka.inject.annotations.Provides

interface WidgetPlatformComponent {

  @Provides @AppScope fun AndroidWidgetUpdater.bind(): WidgetUpdater = this
}

```

### Core Architecture Module: `core/base/src/androidMain/kotlin/dev/sasikanth/rss/reader/notifications/AndroidNotifier.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package dev.sasikanth.rss.reader.notifications

import android.Manifest
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.PendingIntent
import android.content.Context
import android.content.Intent
import android.net.Uri
import android.os.Build
import android.provider.Settings
import androidx.core.app.NotificationCompat
import androidx.core.content.PermissionChecker
import dev.sasikanth.rss.reader.core.base.R
import dev.sasikanth.rss.reader.di.scopes.AppScope
import me.tatarka.inject.annotations.Inject

@Inject
@AppScope
class AndroidNotifier(private val context: Context) : Notifier {

  private val notificationManager =
    context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager

  companion object {
    private const val CHANNEL_ID = "twine_notifications"
    private const val CHANNEL_NAME = "Twine Notifications"
  }

  init {
    val channel = NotificationChannel(CHANNEL_ID, CHANNEL_NAME, NotificationManager.IMPORTANCE_HIGH)
    notificationManager.createNotificationChannel(channel)
  }

  override suspend fun show(
    title: String,
    content: String,
    notificationId: Int,
    groupId: String?,
    isSummary: Boolean,
  ) {
    val intent =
      context.packageManager.getLaunchIntentForPackage(context.packageName)?.apply {
        flags = Intent.FLAG_ACTIVITY_NEW_TASK or Intent.FLAG_ACTIVITY_CLEAR_TASK
      }

    val pendingIntent =
      PendingIntent.getActivity(
        context,
        0,
        intent,
        PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
      )

    val notificationBuilder =
      NotificationCompat.Builder(context, CHANNEL_ID)
        .setContentTitle(title)
        .setContentText(content)
        .setSmallIcon(R.drawable.rss_feed)
        .setContentIntent(pendingIntent)
        .setAutoCancel(true)

    if (groupId != null) {
      notificationBuilder.setGroup(groupId)
      notificationBuilder.setGroupSummary(isSummary)
    }

    notificationManager.notify(notificationId, notificationBuilder.build())
  }

  override suspend fun requestPermission(): Boolean {
    if (Build.VERSION.SDK_INT >= 33) {
      val status =
        PermissionChecker.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS)

      if (status != PermissionChecker.PERMISSION_GRANTED) {
        val result = PermissionRequestBridge.requestPermission()?.await()
        if (result == PermissionRequestBridge.PermissionResult.PermanentlyDenied) {
          openSettings()
        }
        return result == PermissionRequestBridge.PermissionResult.Granted
      }
    }
    return true
  }

  override fun openSettings() {
    val intent =
      Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS).apply {
        data = Uri.fromParts("package", context.packageName, null)
        flags = Intent.FLAG_ACTIVITY_NEW_TASK
      }
    context.startActivity(intent)
  }
}

```

### Core Architecture Module: `core/base/src/androidMain/kotlin/dev/sasikanth/rss/reader/notifications/PermissionRequestBridge.kt`
```
/*
 * Copyright 2026 Sasikanth Miriyampalli
 *
 * Licensed under the GPL, Version 3.0 (the "License");
 * you may not use this file except in compliance with the License.
 * You may obtain a copy of the License at
 *
 *     https://www.gnu.org/licenses/gpl-3.0.en.html
 *
 * Unless required by applicable law or agreed to in writing, software
 * distributed under the License is distributed on an "AS IS" BASIS,
 * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
 * See the License for the specific language governing permissions and
 * limitations under the License.
 *
 */

package dev.sasikanth.rss.reader.notifications

import kotlinx.coroutines.CompletableDeferred

object PermissionRequestBridge {
  private var requestAction: ((CompletableDeferred<PermissionResult>) -> Unit)? = null

  fun register(action: (CompletableDeferred<PermissionResult>) -> Unit) {
    requestAction = action
  }

  fun unregister() {
    requestAction = null
  }

  fun requestPermission(): CompletableDeferred<PermissionResult>? {
    val deferred = CompletableDeferred<PermissionResult>()
    val action = requestAction
    return if (action != null) {
      action(deferred)
      deferred
    } else {
      null
    }
  }

  sealed interface PermissionResult {
    data object Granted : PermissionResult

    data object Denied : PermissionResult

    data object PermanentlyDenied : PermissionResult
  }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #1996** (2026-11-16): **Atom <content type="xhtml"> is not parsed, entries show empty content**
  *Symptoms*: **Version:** Twine 3.10 (FOSS), Android  **Feed:** `https://grapheneos.org/releases.atom`  **Steps to reproduce** 1. Add the feed above 2. Open any entry  **Expected:** The entry shows the changelog from `<content>`. For comparison, Read You displays the full content of the same feed correctly (see first screenshot).  **Actual:** - With reader view off, the entry is completely empty. - With reader view on, the entry shows the top of `https://grapheneos.org/releases` (intro, table of contents). Every entry looks the same, because all entries link to the same page and differ only by fragment (`#2026111300`, ...).  **Details** - Each entry has full content inline as XHTML, no `<summary>`:   `<content type="xhtml"><div xmlns="http://www.w3.org/1999/xhtml"><p>Tags:</p>...</div></content>` - Per RFC 4287 §4.1.3, `type="xhtml"` content is a single XHTML `div` child element, not escaped text. The parser seems to read only text nodes, so it gets an empty string. - Minor, related: reader view ignores the URL fragment and shows the wrong section of the page.  Screenshots attached (Read You vs. Twine):  <img width="1008" height="2244" alt="Screenshot_20261116-073123" src="https://github.com/user-attachments/assets/434dd39e-778d-4a23-ab72-19f44b1a47f0" />  <img width="1008" height="2244" alt="Screenshot_20261116-073213" src="https://github.com/user-attachments/assets/f7b506a4-1280-48f6-9815-a5031f07465c" />

- **Issue #1991** (2026-11-27): **iOS 27.2.1 Frequent UI Lag, Freezing, and Performance Issues in Twine**
  *Symptoms*: Describe the bug  I’ve recently been trying out Twine on iOS 27.2.1, and I genuinely love the app! The concept and features are great, but I’ve noticed some performance and user experience issues.  The UI frequently feels laggy, animations aren’t always smooth, and the app occasionally freezes or becomes unresponsive. These issues make the overall experience less enjoyable.  I’d love to see these performance issues addressed because I think Twine has great potential!  To Reproduce  1. Open Twine on an iPhone running iOS 27.2.1. 2. Navigate through different sections of the app. 3. Interact with the UI, scroll through content, and switch between screens. 4. Notice occasional lag, sluggish transitions, or UI freezes.  Expected behavior: Smooth navigation, responsive interactions, and fluid animations.  Actual behavior: Intermittent lag, UI stuttering, and occasional freezing.  Screenshots  Not available at the moment.  Feed Information  Not specific to any particular feed. The issue appears to affect general app navigation and responsiveness.  Device Information  * Device: iPhone 16 Pro Max * OS: iOS 27.2.1 * App Version: Not specified  Stacktrace  Not available.  Additional Comments  I really appreciate the work that has gone into Twine. It’s an app I’d love to continue using, but the performance issues are affecting the experience.  Would it be possible to investigate and improve the UI responsiveness and overall performance on iOS? I’d be happy to help test fixes or provide 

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

### Incident Patch 1: `58f61d0f` (2026-11-29)
**Commit Message**: Remove automatic sponsor chapter skipping

Remove AudioSponsorSkipper, its initializer and tests, the SettingsRepository preference, and the skip-sponsor-chapters toggles from SettingsBehaviorScreen and PodcastReaderPage while retaining sponsor chapter badges.

**File**: `core/data/src/commonMain/kotlin/dev/sasikanth/rss/reader/data/repository/SettingsRepository.kt` (modified, +0/-10)
```diff
@@ -87,7 +87,6 @@ class SettingsRepository(
   private val showFeaturedSectionKey = booleanPreferencesKey("show_featured_section")
   private val lastSeenChangelogVersionKey = stringPreferencesKey("last_seen_changelog_version")
   private val defaultSourceIdKey = stringPreferencesKey("default_source_id")
-  private val skipSponsorChaptersKey = booleanPreferencesKey("skip_sponsor_chapters")
 
   val browserType: Flow<BrowserType> =
     dataStore.data
@@ -280,11 +279,6 @@ class SettingsRepository(
   val defaultSourceId: Flow<String?> =
     dataStore.data.map { preferences -> preferences[defaultSourceIdKey] }.distinctUntilChanged()
 
-  val skipSponsorChapters: Flow<Boolean> =
-    dataStore.data
-      .map { preferences -> preferences[skipSponsorChaptersKey] ?: false }
-      .distinctUntilChanged()
-
   suspend fun enableAutoSyncImmediate(): Boolean {
     return enableAutoSync.first()
   }
@@ -454,10 +448,6 @@ class SettingsRepository(
     }
   }
 
-  suspend fun toggleSkipSponsorChapters(value: Boolean) {
-    dataStore.edit { preferences -> preferences[skipSponsorChaptersKey] = value }
-  }
-
   suspend fun clear() {
     dataStore.edit { it.clear() }
   }
```

**File**: `shared/src/commonMain/composeResources/values/strings.xml` (modified, +0/-3)
```diff
@@ -234,8 +234,6 @@
   <string name="audioMarkAsReadThreshold75">75%</string>
   <string name="audioMarkAsReadThreshold90">90%</string>
   <string name="audioMarkAsReadThreshold100">100%</string>
-  <string name="settingsSkipSponsorChaptersTitle">Skip sponsor chapters</string>
-  <string name="settingsSkipSponsorChaptersSubtitle">Automatically skip podcast chapters marked as sponsors or ad breaks</string>
   <string name="noReaderContent">No content to display in the reader, please try fetching article or visiting the website.</string>
   <string name="pullToClose">Pull down to close</string>
   <string name="readerSettings">Reader screen settings</string>
@@ -474,7 +472,6 @@
   <string name="readerShowNotes">Show notes</string>
   <string name="readerChapters">Chapters</string>
   <string name="readerChapterSponsor">Sponsor</string>
-  <string name="readerSkipSponsorChapters">Skip sponsor chapters</string>
   <string name="readerExpandPlayer">Expand player</string>
   <string name="readerLoadEpisodePage">Load episode page</string>
   <string name="readerCollapseEpisodePage">Show feed notes</string>
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/media/AudioSponsorSkipper.kt` (removed, +0/-213)
```diff
@@ -1,213 +0,0 @@
-/*
- * Copyright 2026 Sasikanth Miriyampalli
- *
- * Licensed under the GPL, Version 3.0 (the "License");
- * you may not use this file except in compliance with the License.
- * You may obtain a copy of the License at
- *
- *     https://www.gnu.org/licenses/gpl-3.0.en.html
- *
- * Unless required by applicable law or agreed to in writing, software
- * distributed under the License is distributed on an "AS IS" BASIS,
- * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
- * See the License for the specific language governing permissions and
- * limitations under the License.
- *
- */
-
-package dev.sasikanth.rss.reader.media
-
-import dev.sasikanth.rss.reader.core.model.local.MediaChapter
-import dev.sasikanth.rss.reader.data.repository.PostContentRepository
-import dev.sasikanth.rss.reader.data.repository.SettingsRepository
-import dev.sasikanth.rss.reader.data.sync.PodcastChaptersCoordinator
-import dev.sasikanth.rss.reader.di.scopes.AppScope
-import dev.sasikanth.rss.reader.util.DispatchersProvider
-import kotlinx.coroutines.CoroutineScope
-import kotlinx.coroutines.Job
-import kotlinx.coroutines.SupervisorJob
-import kotlinx.coroutines.flow.Flow
-import kotlinx.coroutines.flow.MutableStateFlow
-import kotlinx.coroutines.flow.combine
-import kotlinx.coroutines.flow.firstOrNull
-import kotlinx.coroutines.flow.update
-import kotlinx.coroutines.launch
-import me.tatarka.inject.annotations.Inject
-
-@AppScope
-class AudioSponsorSkipper
-internal constructor(
-  private val audioPlayer: AudioPlayer,
-  private val skipSponsorChaptersFlow: Flow<Boolean>,
-  private val loadCachedChapters: suspend (postId: String) -> List<MediaChapter>,
-  private val scope: CoroutineScope,
-) {
-
-  @Inject
-  constructor(
-    audioPlayer: AudioPlayer,
-    settingsRepository: SettingsRepository,
-    postContentRepository: PostContentRepository,
-    dispatchersProvider: DispatchersProvider,
-  ) : this(
-    audioPlayer = audioPlayer,
-    skipSponsorChaptersFlow = settingsRepository.skipSponsorChapters,
-    loadCachedChapters = { postId ->
-      val content = postContentRepository.postContent(postId).firstOrNull()
-      PodcastChaptersCoordinator.decodeChaptersJson(content?.chaptersJson)
-    },
-    scope = CoroutineScope(SupervisorJob() + dispatchersProvider.default),
-  )
-
-  private val chaptersByPostId = MutableStateFlow<Map<String, List<MediaChapter>>>(emptyMap())
-  private val allowedSponsorChapter = MutableStateFlow<AllowedSponsorChapter?>(null)
-  private val dbAttemptedPostIds = MutableStateFlow<Set<String>>(emptySet())
-  private var observeJob: Job? = null
-
-  fun registerChapters(postId: String, chapters: List<MediaChapter>) {
-    if (postId.isBlank()) return
-    chaptersByPostId.update { current -> current + (postId to chapters) }
-    dbAttemptedPostIds.update { current -> current + postId }
-  }
-
-  fun allowSponsorChapter(postId: String, sponsorTimestampMs: Long) {
-    if (postId.isBlank()) return
-    allowedSponsorChapter.value =
-      AllowedSponsorChapter(postId = postId, timestampMs = sponsorTimestampMs, entered = false)
-  }
-
-  fun observe() {
-    if (observeJob?.isActive == true) return
-
-    observeJob =
-      scope.launch {
-        var lastSkippedChapter: Pair<String, Long>? = null
-
-        combine(audioPlayer.playbackState, skipSponsorChaptersFlow, chaptersByPostId) {
-            state,
-            skipEnabled,
-            chaptersMap ->
-            SkipperSnapshot(state, skipEnabled, chaptersMap)
-          }
-          .collect { (state, skipEnabled, chaptersMap) ->
-            val postId = state.playingPostId
-            if (postId.isNullOrBlank()) {
-              allowedSponsorChapter.value = null
-              lastSkippedChapter = null
-              return@collect
-            }
-
-            allowedSponsorChapter.value?.let { allowed ->
-              if (allowed.postId != postId) {
-                allowedSponsorChapter.value = null
-              }
-            }
-            if (lastSkippedChapter != null && lastSkippedChapter!!.first != postId) {
-              lastSkippedChapter = null
-            }
-
-            val chapters =
-              chaptersMap[postId]
-                ?: if (postId !in dbAttemptedPostIds.value) {
-                  dbAttemptedPostIds.update { it + postId }
-                  val loaded = loadCachedChapters(postId)
-                  if (loaded.isNotEmpty()) {
-                    chaptersByPostId.update { current ->
-                      if (postId in current) current else current + (postId to loaded)
-                    }
-                  }
-                  chaptersByPostId.value[postId] ?: loaded
-                } else {
-                  emptyList()
-                }
-
-            if (chapters.isEmpty()) return@collect
-
-            val position = state.currentPosition
-            val activeIndex = chapters.indexOfLast { it.timestampMs <= position }
-            val acti
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/media/AudioSponsorSkipperInitializer.kt` (removed, +0/-31)
```diff
@@ -1,31 +0,0 @@
-/*
- * Copyright 2026 Sasikanth Miriyampalli
- *
- * Licensed under the GPL, Version 3.0 (the "License");
- * you may not use this file except in compliance with the License.
- * You may obtain a copy of the License at
- *
- *     https://www.gnu.org/licenses/gpl-3.0.en.html
- *
- * Unless required by applicable law or agreed to in writing, software
- * distributed under the License is distributed on an "AS IS" BASIS,
- * WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
- * See the License for the specific language governing permissions and
- * limitations under the License.
- *
- */
-
-package dev.sasikanth.rss.reader.media
-
-import dev.sasikanth.rss.reader.di.scopes.AppScope
-import dev.sasikanth.rss.reader.initializers.Initializer
-import me.tatarka.inject.annotations.Inject
-
-@Inject
-@AppScope
-class AudioSponsorSkipperInitializer(private val skipper: AudioSponsorSkipper) : Initializer {
-
-  override fun initialize() {
-    skipper.observe()
-  }
-}
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/media/MediaComponent.kt` (modified, +0/-6)
```diff
@@ -34,10 +34,4 @@ interface MediaComponent : MediaPlatformComponent {
   fun providesAudioProgressObserverInitializer(
     bind: AudioProgressObserverInitializer
   ): Initializer = bind
-
-  @Provides
-  @AppScope
-  @IntoSet
-  fun providesAudioSponsorSkipperInitializer(bind: AudioSponsorSkipperInitializer): Initializer =
-    bind
 }
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/reader/page/ReaderPageViewModel.kt` (modified, +0/-23)
```diff
@@ -28,11 +28,9 @@ import dev.sasikanth.rss.reader.core.model.local.ReadabilityResult
 import dev.sasikanth.rss.reader.core.model.local.ResolvedPost
 import dev.sasikanth.rss.reader.core.network.FullArticleFetcher
 import dev.sasikanth.rss.reader.data.repository.PostContentRepository
-import dev.sasikanth.rss.reader.data.repository.SettingsRepository
 import dev.sasikanth.rss.reader.data.sync.PodcastChaptersCoordinator
 import dev.sasikanth.rss.reader.data.sync.PodcastCoverArtCoordinator
 import dev.sasikanth.rss.reader.media.AudioPlayer
-import dev.sasikanth.rss.reader.media.AudioSponsorSkipper
 import dev.sasikanth.rss.reader.reader.ReaderContentType
 import dev.sasikanth.rss.reader.reader.classifyReaderContent
 import dev.sasikanth.rss.reader.reader.extractTimestampChapters
@@ -76,8 +74,6 @@ class ReaderPageViewModel(
   private val readabilityRunner: ReadabilityRunner,
   private val podcastCoverArtCoordinator: PodcastCoverArtCoordinator,
   private val podcastChaptersCoordinator: PodcastChaptersCoordinator,
-  private val settingsRepository: SettingsRepository,
-  private val audioSponsorSkipper: AudioSponsorSkipper,
   val audioPlayer: AudioPlayer,
   @Assisted private val readerPost: ResolvedPost,
 ) : ViewModel() {
@@ -87,13 +83,6 @@ class ReaderPageViewModel(
   private val _resolvedCoverArtUrl = MutableStateFlow(readerPost.resolvePodcastHeroArtworkUrl())
   val resolvedCoverArtUrl: StateFlow<String?> = _resolvedCoverArtUrl
 
-  val skipSponsorChapters: StateFlow<Boolean> =
-    settingsRepository.skipSponsorChapters.stateIn(
-      viewModelScope,
-      SharingStarted.WhileSubscribed(5000),
-      false,
-    )
-
   private val _contentState = MutableStateFlow("")
   val contentState =
     _contentState
@@ -131,11 +120,6 @@ class ReaderPageViewModel(
         }
       }
       .distinctUntilChanged()
-      .onEach { resolvedChapters ->
-        if (contentType is ReaderContentType.Podcast) {
-          audioSponsorSkipper.registerChapters(readerPost.id, resolvedChapters)
-        }
-      }
       .flowOn(dispatchersProvider.default)
       .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())
 
@@ -200,14 +184,7 @@ class ReaderPageViewModel(
     }
   }
 
-  fun toggleSkipSponsorChapters(value: Boolean) {
-    viewModelScope.launch { settingsRepository.toggleSkipSponsorChapters(value) }
-  }
-
   fun playChapter(chapter: MediaChapter) {
-    if (chapter.isSponsor) {
-      audioSponsorSkipper.allowSponsorChapter(readerPost.id, chapter.timestampMs)
-    }
     playAudioAt(chapter.timestampMs)
   }
 
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/reader/page/ui/PodcastReaderPage.kt` (modified, +0/-38)
```diff
@@ -75,7 +75,6 @@ import androidx.window.core.layout.WindowSizeClass
 import com.mikepenz.markdown.compose.components.MarkdownComponents
 import com.mikepenz.markdown.model.State
 import dev.sasikanth.rss.reader.components.InverseButton
-import dev.sasikanth.rss.reader.components.Switch
 import dev.sasikanth.rss.reader.components.ToggleableButtonGroup
 import dev.sasikanth.rss.reader.components.ToggleableButtonItem
 import dev.sasikanth.rss.reader.components.image.FeedIcon
@@ -105,7 +104,6 @@ import twine.shared.generated.resources.openWebsite
 import twine.shared.generated.resources.readerChapterSponsor
 import twine.shared.generated.resources.readerChapters
 import twine.shared.generated.resources.readerShowNotes
-import twine.shared.generated.resources.readerSkipSponsorChapters
 
 private const val HERO_ARTWORK_KEY = "podcast-hero-artwork"
 private const val HERO_CONTROLS_KEY = "podcast-hero-controls"
@@ -124,7 +122,6 @@ internal fun PodcastReaderPage(
   contentType: ReaderContentType.Podcast,
   resolvedCoverArtUrl: String?,
   chapters: List<MediaChapter>,
-  skipSponsorChapters: Boolean,
   markdownContentState: State,
   contentParsingProgress: ReaderProcessingProgress,
   markdownComponents: MarkdownComponents,
@@ -139,7 +136,6 @@ internal fun PodcastReaderPage(
   onPlayClick: () -> Unit,
   onPlayAtClick: (Long) -> Unit,
   onChapterClick: (MediaChapter) -> Unit,
-  onToggleSkipSponsorChapters: (Boolean) -> Unit,
   onPauseClick: () -> Unit,
   onResumeClick: () -> Unit,
   onSeek: (Long) -> Unit,
@@ -321,8 +317,6 @@ internal fun PodcastReaderPage(
           activeChapterIndex = activeChapterIndex,
           timestampColumnWidth = timestampColumnWidth,
           isPlayerAvailable = contentType.isPlayerAvailable,
-          skipSponsorChapters = skipSponsorChapters,
-          onToggleSkipSponsorChapters = onToggleSkipSponsorChapters,
           onChapterClick = { chapter ->
             if (contentType.isPlayerAvailable) {
               onChapterClick(chapter)
@@ -429,8 +423,6 @@ internal fun PodcastReaderPage(
         activeChapterIndex = activeChapterIndex,
         timestampColumnWidth = timestampColumnWidth,
         isPlayerAvailable = contentType.isPlayerAvailable,
-        skipSponsorChapters = skipSponsorChapters,
-        onToggleSkipSponsorChapters = onToggleSkipSponsorChapters,
         onChapterClick = { chapter ->
           if (contentType.isPlayerAvailable) {
             onChapterClick(chapter)
@@ -685,8 +677,6 @@ private fun LazyListScope.podcastBodyItems(
   activeChapterIndex: Int,
   timestampColumnWidth: Dp,
   isPlayerAvailable: Boolean,
-  skipSponsorChapters: Boolean,
-  onToggleSkipSponsorChapters: (Boolean) -> Unit,
   onChapterClick: (MediaChapter) -> Unit,
   markdownContentState: State,
   contentParsingProgress: ReaderProcessingProgress,
@@ -727,34 +717,6 @@ private fun LazyListScope.podcastBodyItems(
 
   when (selectedTab) {
     PodcastContentTab.Chapters if chapters.isNotEmpty() -> {
-      if (chapters.any { it.isSponsor }) {
-        item(key = "podcast-skip-sponsors-toggle", contentType = "podcast-skip-sponsors-toggle") {
-          DisableSelection {
-            Row(
-              modifier =
-                Modifier.fillMaxWidth()
-                  .padding(horizontal = 24.dp)
-                  .padding(bottom = 12.dp)
-                  .clip(ChapterRowShape)
-                  .background(AppTheme.colorScheme.surfaceContainerLow)
-                  .clickable { onToggleSkipSponsorChapters(!skipSponsorChapters) }
-                  .padding(horizontal = 16.dp, vertical = 8.dp),
-              verticalAlignment = Alignment.CenterVertically,
-              horizontalArrangement = Arrangement.spacedBy(12.dp),
-            ) {
-              Text(
-                modifier = Modifier.weight(1f),
-                text = stringResource(Res.string.readerSkipSponsorChapters),
-                style = MaterialTheme.typography.labelLarge,
-                color = AppTheme.colorScheme.onSurface,
-              )
-
-              Switch(checked = skipSponsorChapters, onCheckedChange = onToggleSkipSponsorChapters)
-            }
-          }
-        }
-      }
-
       itemsIndexed(
         items = chapters,
         key = { index, chapter -> "chapter:$index:${chapter.timestampMs}" },
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/reader/page/ui/ReaderPage.kt` (modified, +0/-3)
```diff
@@ -218,7 +218,6 @@ internal fun ReaderPage(
   val contentParsingProgress by pageViewModel.parsingProgress.collectAsStateWithLifecycle()
   val resolvedCoverArtUrl by pageViewModel.resolvedCoverArtUrl.collectAsStateWithLifecycle()
   val chapters by pageViewModel.chapters.collectAsStateWithLifecycle()
-  val skipSponsorChapters by pageViewModel.skipSponsorChapters.collectAsStateWithLifecycle()
 
   val linkHandler = LocalLinkHandler.current
   val coroutineScope = rememberCoroutineScope()
@@ -283,7 +282,6 @@ internal fun ReaderPage(
             contentType = contentType,
             resolvedCoverArtUrl = resolvedCoverArtUrl,
             chapters = chapters,
-            skipSponsorChapters = skipSponsorChapters,
             markdownContentState = markdownContentState,
             contentParsingProgress = contentParsingProgress,
             markdownComponents = markdownComponents,
@@ -298,7 +296,6 @@ internal fun ReaderPage(
             onPlayClick = pageViewModel::playAudio,
             onPlayAtClick = pageViewModel::playAudioAt,
             onChapterClick = pageViewModel::playChapter,
-            onToggleSkipSponsorChapters = pageViewModel::toggleSkipSponsorChapters,
             onPauseClick = onPauseAudio,
             onResumeClick = onResumeAudio,
             onSeek = onSeekAudio,
```

---

### Incident Patch 2: `71924b65` (2026-11-28)
**Commit Message**: Remove swipe-up to media controls from reader bottom bar

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/reader/ui/ReaderScreen.kt` (modified, +17/-19)
```diff
@@ -1114,7 +1114,6 @@ private fun ReaderActionsPanel(
 ) {
   val colorScheme = AppTheme.colorScheme
   val settledPostId = settledPost.id
-  val isPodcastAvailable = contentType is ReaderContentType.Podcast && contentType.isPlayerAvailable
 
   val initialActiveInfo = remember(playbackState) { playbackState.value.toActiveAudioSnapshot() }
   val activeAudio by
@@ -1176,27 +1175,26 @@ private fun ReaderActionsPanel(
             this.spotShadowColor = spotShadowColor
           }
           .pointerInput(Unit) {}
-          .pointerInput(panelContent, isPodcastAvailable, settledPostId, playingPostId) {
-            var dragTotal = 0f
-            val threshold = 24.dp.toPx()
-            detectVerticalDragGestures(
-              onDragStart = { dragTotal = 0f },
-              onDragEnd = {
-                when {
-                  dragTotal < -threshold && panelContent == ReaderPanelContent.Actions -> {
-                    when {
-                      isPodcastAvailable -> openPlayer(settledPostId)
-                      playingPostId != null -> openPlayer(playingPostId)
+          .then(
+            if (isPanelExpanded) {
+              Modifier.pointerInput(collapsePanel) {
+                var dragTotal = 0f
+                val threshold = 24.dp.toPx()
+                detectVerticalDragGestures(
+                  onDragStart = { dragTotal = 0f },
+                  onDragEnd = {
+                    if (dragTotal > threshold) {
+                      collapsePanel()
                     }
-                  }
-                  dragTotal > threshold && panelContent != ReaderPanelContent.Actions ->
-                    collapsePanel()
+                  },
+                ) { _, dragAmount ->
+                  dragTotal += dragAmount
                 }
-              },
-            ) { _, dragAmount ->
-              dragTotal += dragAmount
+              }
+            } else {
+              Modifier
             }
-          }
+          )
           .drawWithCache {
             val outline = ReaderActionsPanelShape.createOutline(size, layoutDirection, this)
             val borderStroke = Stroke(width = 1.dp.toPx())
```

#### Recent Merged Pull Requests:
- **PR #2003** (2026-11-29): [300.130.*] Pre-release merge (@tramline-github[bot])
- **PR #2002** (2026-11-28): [300.129.*] Pre-release merge (@tramline-github[bot])
- **PR #2001** (2026-11-27): [300.128.*] Pre-release merge (@tramline-github[bot])
- **PR #2000** (2026-11-27): [300.127.*] Pre-release merge (@tramline-github[bot])
- **PR #1999** (2026-11-25): [300.126.*] Pre-release merge (@tramline-github[bot])
- **PR #1997** (2026-11-16): [300.125.*] Pre-release merge (@tramline-github[bot])

---

## 3. Empirical Evidence & Compliance Certification
- **Evidence Provenance**: Fetched directly from verified official GitHub REST API.
- **Zero Disk Footprint**: 0 bytes of unnecessary repository bloat stored locally.
- **TOS & Free-Tier Adherence**: Request pace complied with public API guidelines without fee, penalty, or unauthorized scraping.

---

## 4. Promotion & Integration Status
- **Status**: HARVESTED_DEEP_FORENSIC
- **Master Brain Sync**: Auto-committed to local/remote Master Brain repository.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
