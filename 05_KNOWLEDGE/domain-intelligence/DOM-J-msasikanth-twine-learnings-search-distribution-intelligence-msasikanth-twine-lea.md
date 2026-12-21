# Domain J — Search & Distribution Intelligence: Search & Distribution Intelligence: msasikanth-twine-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "msasikanth-twine-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T04:46:04.808Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-msasikanth-twine-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [msasikanth-twine-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T04:46:04.808Z`  
> **Learning ID**: `LEARN-EVO-msasikanth-twine-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain J (Search & Distribution Intelligence)
- **Secondary Corroborating Domains**: I (Content & Information Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), B (Product Intelligence), F (Design Intelligence), E (Creative Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from msasikanth-twine-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/msasikanth-twine-learnings.md`  
> **Source**: github ([https://github.com/msasikanth/twine](https://github.com/msasikanth/twine))  
> **Source Version**: `30a874c6`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-21T04:45:26.074Z  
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
> **Harvest Timestamp**: 2026-12-21T04:45:26.071Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `msasikanth/twine`
- **Description**: Twine: A multiplatform RSS reader built using Kotlin and Compose
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 2480 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/foss/kotlin/dev/sasikanth/rss/reader/media/tts/SherpaAndroidEngineFactoryImpl.kt`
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

package dev.sasikanth.rss.reader.media.tts

import android.content.Context
import android.util.Log
import com.k2fsa.sherpa.onnx.GenerationConfig
import com.k2fsa.sherpa.onnx.OfflineTts
import com.k2fsa.sherpa.onnx.OfflineTtsConfig
import com.k2fsa.sherpa.onnx.OfflineTtsModelConfig
import com.k2fsa.sherpa.onnx.OfflineTtsSupertonicModelConfig
import java.io.File

class SherpaAndroidEngineFactoryImpl : AndroidSherpaEngineFactory {

  override fun create(context: Context, modelDir: File): AndroidSherpaEngine {
    System.loadLibrary("sherpa-onnx-jni")

    val supertonicConfig =
      OfflineTtsSupertonicModelConfig(
        durationPredictor = File(modelDir, "duration_predictor.int8.onnx").absolutePath,
        textEncoder = File(modelDir, "text_encoder.int8.onnx").absolutePath,
        vectorEstimator = File(modelDir, "vector_estimator.int8.onnx").absolutePath,
        vocoder = File(modelDir, "vocoder.int8.onnx").absolutePath,
        ttsJson = File(modelDir, "tts.json").absolutePath,
        unicodeIndexer = File(modelDir, "unicode_indexer.bin").absolutePath,
        voiceStyle = File(modelDir, "voice.bin").absolutePath,
      )
    val numThreads = Runtime.getRuntime().availableProcessors().coerceIn(2, 4)
    val modelConfig =
      OfflineTtsModelConfig(
        supertonic = supertonicConfig,
        numThreads = numThreads,
        provider = "cpu",
        debug = false,
      )
    val config = OfflineTtsConfig(model = modelConfig)
    val tts = OfflineTts(assetManager = null, config = config)

    return SherpaAndroidEngineImpl(tts)
  }
}

private class SherpaAndroidEngineImpl(private val tts: OfflineTts) : AndroidSherpaEngine {

  override fun synthesize(
    text: String,
    voiceId: Int,
    speed: Float,
    shouldContinue: () -> Boolean,
  ): SynthesizedSpeech? {
    val maxSpeakerId = (tts.numSpeakers() - 1).coerceAtLeast(0)
    val genConfig =
      GenerationConfig(
        sid = voiceId.coerceIn(0, maxSpeakerId),
        speed =
          speed.coerceIn(
            ArticleTtsModelSpec.MIN_SPEECH_SPEED,
            ArticleTtsModelSpec.MAX_SPEECH_SPEED,
          ),
        numSteps = ArticleTtsModelSpec.DEFAULT_NUM_STEPS,
        extra = mapOf("lang" to "na", "silence_duration" to "0.2"),
      )

    val audio =
      try {
        tts.generateWithConfigAndCallback(text, genConfig) { _ -> if (shouldContinue()) 1 else 0 }
      } catch (e: Throwable) {
        Log.e(TAG, "Failed to synthesize speech segment", e)
        return null
      }

    if (!shouldContinue()) return null
    val samples = audio.samples
    if (samples.isEmpty()) return null
    return SynthesizedSpeech(pcm16Le = floatsToPcm16Le(samples), sampleRate = audio.sampleRate)
  }

  override fun release() {
    tts.release()
  }
}

private const val TAG = "SherpaTtsEngine"

```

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
import dev.sasikanth.rss.reader.data.audio.AudioDownloadManager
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
  private val audioDownloadManager: AudioDownloadManager,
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
        audioDownloadManager.pruneOrphanFiles()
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

actual val isNotificationsSupported: Boolean = true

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
        val result =
          PermissionRequestBridge.requestPermission(Manifest.permission.POST_NOTIFICATIONS)?.await()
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


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #2086** (2026-12-21): **Feed not working**
  *Symptoms*: Hi,  this RSS works in other readers, but not in Twine https://www.elcorreogallego.es/rss/section/47029 🤔  Any idea?  Thank you for your work!  Greetings, ifrit

- **Issue #2066** (2026-12-18): **Very slow feed and feed group loading**
  *Symptoms*: **Describe the bug** Feeds and feed groups load very slowly since the last update. When switching between groups or opening an article and returning back to a feed or feed group, only the top article shows and the rest of the articles in the feed are gone as the feed lags and tries to load. Initial loads of content take a while too.    **To Reproduce** Steps to reproduce the behavior: 1. Click into a group 2. Open an article 3. Scroll down to end of article 4. Exit article back to feed group. Top article will be there most of the time (tho not always), but the rest of the articles in the feed will be gone and they'll take a little bit to load and reappear.    **Feed Information** All feeds are having this issue   **Device Information**  - Device: Pixel 9 XL Pro  - OS: Android 17 via GrapheneOS   - App Version: 3.14.0-FOSS   **Screenshots**  <img width="1008" height="2244" alt="Screenshot_20261216-224807" src="https://github.com/user-attachments/assets/508b6a06-4367-4dd5-9d82-f773354cb607" /> <img width="1008" height="2244" alt="Screenshot_20261216-230656" src="https://github.com/user-attachments/assets/b609945e-01d4-47ba-a14d-b3218f60d852" /> <img width="1008" height="2244" alt="Screenshot_20261217-083839" src="https://github.com/user-attachments/assets/91369b27-b138-4c6c-a89d-38889eb86153" />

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

### Incident Patch 1: `3a573cae` (2026-12-20)
**Commit Message**: Move reader audio download action into post overflow menu

**File**: `shared/src/commonMain/composeResources/values/strings.xml` (modified, +0/-1)
```diff
@@ -865,7 +865,6 @@
   <string name="downloadsClearAll">Clear all</string>
   <string name="downloadsClearAllTitle">Clear all downloads?</string>
   <string name="downloadsClearAllMessage">Episodes stay in your feeds and can be downloaded again.</string>
-  <string name="removeDownloadDialogTitle">Remove download?</string>
   <string name="downloadsSectionActive">Downloading</string>
   <string name="downloadsSectionFailed">Failed</string>
   <plurals name="downloadsEpisodeCount">
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/home/ui/PostActionBar.kt` (modified, +35/-26)
```diff
@@ -322,32 +322,7 @@ internal fun PostActionBar(
 
       if (showAudioDownloadIndicator && audioDownloadStatus != null) {
         Spacer(Modifier.requiredWidth(6.dp))
-        when (audioDownloadStatus) {
-          AudioDownloadStatus.QUEUED,
-          AudioDownloadStatus.DOWNLOADING -> {
-            CircularProgressIndicator(
-              modifier = Modifier.requiredSize(12.dp),
-              strokeWidth = 1.5.dp,
-              color = colorScheme.onSurfaceVariant,
-            )
-          }
-          AudioDownloadStatus.COMPLETED -> {
-            Icon(
-              imageVector = TwineIcons.DownloadDone,
-              contentDescription = stringResource(Res.string.audioDownloaded),
-              tint = colorScheme.onSurfaceVariant,
-              modifier = Modifier.requiredSize(14.dp),
-            )
-          }
-          AudioDownloadStatus.FAILED -> {
-            Icon(
-              imageVector = TwineIcons.Refresh,
-              contentDescription = stringResource(Res.string.audioDownloadFailed),
-              tint = colorScheme.error,
-              modifier = Modifier.requiredSize(14.dp),
-            )
-          }
-        }
+        AudioDownloadStatusIndicator(status = audioDownloadStatus)
       }
     }
 
@@ -373,6 +348,40 @@ internal fun PostActionBar(
   }
 }
 
+@Composable
+internal fun AudioDownloadStatusIndicator(
+  status: AudioDownloadStatus,
+  modifier: Modifier = Modifier,
+) {
+  val colorScheme = AppTheme.colorScheme
+  when (status) {
+    AudioDownloadStatus.QUEUED,
+    AudioDownloadStatus.DOWNLOADING -> {
+      CircularProgressIndicator(
+        modifier = modifier.requiredSize(12.dp),
+        strokeWidth = 1.5.dp,
+        color = colorScheme.onSurfaceVariant,
+      )
+    }
+    AudioDownloadStatus.COMPLETED -> {
+      Icon(
+        imageVector = TwineIcons.DownloadDone,
+        contentDescription = stringResource(Res.string.audioDownloaded),
+        tint = colorScheme.onSurfaceVariant,
+        modifier = modifier.requiredSize(14.dp),
+      )
+    }
+    AudioDownloadStatus.FAILED -> {
+      Icon(
+        imageVector = TwineIcons.Refresh,
+        contentDescription = stringResource(Res.string.audioDownloadFailed),
+        tint = colorScheme.error,
+        modifier = modifier.requiredSize(14.dp),
+      )
+    }
+  }
+}
+
 @Composable
 private fun SourceInfo(
   feedIcon: String,
```

**File**: `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/reader/page/ui/PodcastReaderPage.kt` (modified, +10/-132)
```diff
@@ -44,11 +44,8 @@ import androidx.compose.foundation.lazy.LazyListState
 import androidx.compose.foundation.lazy.itemsIndexed
 import androidx.compose.foundation.lazy.rememberLazyListState
 import androidx.compose.foundation.rememberScrollState
-import androidx.compose.foundation.shape.CircleShape
 import androidx.compose.foundation.text.selection.DisableSelection
 import androidx.compose.foundation.verticalScroll
-import androidx.compose.material3.CircularProgressIndicator
-import androidx.compose.material3.Icon
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.Text
 import androidx.compose.runtime.Composable
@@ -58,15 +55,13 @@ import androidx.compose.runtime.derivedStateOf
 import androidx.compose.runtime.getValue
 import androidx.compose.runtime.mutableStateOf
 import androidx.compose.runtime.remember
-import androidx.compose.runtime.rememberCoroutineScope
 import androidx.compose.runtime.saveable.rememberSaveable
 import androidx.compose.runtime.setValue
 import androidx.compose.ui.Alignment
 import androidx.compose.ui.Modifier
 import androidx.compose.ui.draw.clip
 import androidx.compose.ui.platform.LocalDensity
 import androidx.compose.ui.semantics.Role
-import androidx.compose.ui.semantics.contentDescription
 import androidx.compose.ui.semantics.role
 import androidx.compose.ui.semantics.semantics
 import androidx.compose.ui.text.font.FontWeight
@@ -79,21 +74,17 @@ import androidx.lifecycle.compose.collectAsStateWithLifecycle
 import androidx.window.core.layout.WindowSizeClass
 import com.mikepenz.markdown.compose.components.MarkdownComponents
 import com.mikepenz.markdown.model.State
-import dev.sasikanth.rss.reader.components.ActionTooltip
-import dev.sasikanth.rss.reader.components.AlertDialog
 import dev.sasikanth.rss.reader.components.ConnectedButtonPosition
 import dev.sasikanth.rss.reader.components.ConnectedIconButtonGroup
 import dev.sasikanth.rss.reader.components.ConnectedLabelButton
-import dev.sasikanth.rss.reader.components.IconButton
-import dev.sasikanth.rss.reader.components.IconButtonSize
 import dev.sasikanth.rss.reader.components.InverseButton
 import dev.sasikanth.rss.reader.components.image.FeedIcon
-import dev.sasikanth.rss.reader.core.model.local.AudioDownloadStatus
 import dev.sasikanth.rss.reader.core.model.local.MediaChapter
 import dev.sasikanth.rss.reader.core.model.local.ResolvedPost
 import dev.sasikanth.rss.reader.data.repository.AudioSeekDuration
+import dev.sasikanth.rss.reader.home.ui.AudioDownloadStatusIndicator
 import dev.sasikanth.rss.reader.home.ui.PostActions
-import dev.sasikanth.rss.reader.media.LocalAudioDownloadManager
+import dev.sasikanth.rss.reader.home.ui.rememberAudioDownloadActionState
 import dev.sasikanth.rss.reader.media.PlaybackState
 import dev.sasikanth.rss.reader.reader.ReaderContentType
 import dev.sasikanth.rss.reader.reader.ReaderScreenArgs
@@ -102,11 +93,7 @@ import dev.sasikanth.rss.reader.reader.resolvePostListImageUrl
 import dev.sasikanth.rss.reader.reader.ui.ImageClickEvent
 import dev.sasikanth.rss.reader.reader.ui.READER_BACKDROP_SCROLL_FADE_DISTANCE
 import dev.sasikanth.rss.reader.reader.ui.resolveReaderBackdropScrollVisibility
-import dev.sasikanth.rss.reader.resources.icons.Close
-import dev.sasikanth.rss.reader.resources.icons.Download
-import dev.sasikanth.rss.reader.resources.icons.DownloadDone
 import dev.sasikanth.rss.reader.resources.icons.OpenBrowser
-import dev.sasikanth.rss.reader.resources.icons.Refresh
 import dev.sasikanth.rss.reader.resources.icons.TwineIcons
 import dev.sasikanth.rss.reader.ui.AppTheme
 import dev.sasikanth.rss.reader.ui.FloatingEnterEffectSpec
@@ -124,20 +111,12 @@ import dev.sasikanth.rss.reader.utils.truncateForDisplay
 import kotlinx.coroutines.flow.StateFlow
 import kotlinx.coroutines.flow.distinctUntilChanged
 import kotlinx.coroutines.flow.map
-import kotlinx.coroutines.launch
 import org.jetbrains.compose.resources.stringResource
 import twine.shared.generated.resources.Res
-import twine.shared.generated.resources.buttonCancel
-import twine.shared.generated.resources.cancelDownload
-import twine.shared.generated.resources.downloadAudio
 import twine.shared.generated.resources.openWebsite
 import twine.shared.generated.resources.readerChapterSponsor
 import twine.shared.generated.resources.readerChapters
 import twine.shared.generated.resources.readerShowNotes
-import twine.shared.generated.resources.remove
-import twine.shared.generated.resources.removeDownload
-import twine.shared.generated.resources.removeDownloadDialogTitle
-import twine.shared.generated.resources.retryDownload
 
 private const val HERO_ARTWORK_KEY = "podcast-hero-artwork"
 private const val HERO_CONTROLS_KEY = "podcast-hero-controls"
@@ -559,6 +538,7 @@ private fun PodcastHeroIdentity(
   Spacer(Modifier.requiredHeight(12.dp))
 
   DisableSelection {
+    val (audioDownloadStatus, onAudioDownloadAction) = rememberAudioDownloadActionState(readerPost)
     var showDropdown by remember 
```

---

### Incident Patch 2: `2ab3d9d1` (2026-12-20)
**Commit Message**: Fix Android media session commands and speech playback sync

Migrate MediaService.Callback from deprecated onConnect to onConnectAsync so controllers keep default player commands alongside custom speech commands, and start speech before swapping the session player.

Expose timeline, audio attribute, and prepare commands on AndroidSpeechMediaPlayer, and listen for metadata, timeline, command, and parameter updates in AndroidAudioPlayer while tracking the active speech voice ID and awaiting command availability when switching back to ExoPlayer.

**File**: `shared/src/androidMain/kotlin/dev/sasikanth/rss/reader/media/AndroidAudioPlayer.kt` (modified, +53/-3)
```diff
@@ -23,7 +23,9 @@ import android.os.Bundle
 import androidx.core.net.toUri
 import androidx.media3.common.MediaItem
 import androidx.media3.common.MediaMetadata
+import androidx.media3.common.PlaybackParameters
 import androidx.media3.common.Player
+import androidx.media3.common.Timeline
 import androidx.media3.session.MediaController
 import androidx.media3.session.SessionCommand
 import androidx.media3.session.SessionToken
@@ -40,11 +42,13 @@ import kotlinx.coroutines.delay
 import kotlinx.coroutines.flow.MutableStateFlow
 import kotlinx.coroutines.flow.StateFlow
 import kotlinx.coroutines.flow.asStateFlow
+import kotlinx.coroutines.flow.first
 import kotlinx.coroutines.flow.update
 import kotlinx.coroutines.guava.await
 import kotlinx.coroutines.isActive
 import kotlinx.coroutines.launch
 import kotlinx.coroutines.withContext
+import kotlinx.coroutines.withTimeoutOrNull
 import me.tatarka.inject.annotations.Inject
 
 private const val EXTRA_ORIGINAL_AUDIO_URL = "dev.sasikanth.rss.reader.EXTRA_ORIGINAL_AUDIO_URL"
@@ -67,6 +71,8 @@ class AndroidAudioPlayer(
   private val scope = CoroutineScope(SupervisorJob() + dispatchersProvider.main)
   private var controller: MediaController? = null
   private val controllerDeferred = CompletableDeferred<MediaController>()
+  private val availableCommandsFlow = MutableStateFlow(Player.Commands.EMPTY)
+  private var currentSpeechVoiceId: Int? = null
   private var playJob: Job? = null
   private var progressJob: Job? = null
   private var sleepTimerJob: Job? = null
@@ -78,6 +84,7 @@ class AndroidAudioPlayer(
       val sessionToken = SessionToken(context, ComponentName(context, MediaService::class.java))
       val controller = MediaController.Builder(context, sessionToken).buildAsync().await()
       this@AndroidAudioPlayer.controller = controller
+      availableCommandsFlow.value = controller.availableCommands
       controllerDeferred.complete(controller)
 
       controller.addListener(
@@ -108,9 +115,37 @@ class AndroidAudioPlayer(
           ) {
             updatePlaybackState()
           }
+
+          override fun onMediaItemTransition(mediaItem: MediaItem?, reason: Int) {
+            updatePlaybackState()
+          }
+
+          override fun onMediaMetadataChanged(mediaMetadata: MediaMetadata) {
+            updatePlaybackState()
+          }
+
+          override fun onTimelineChanged(timeline: Timeline, reason: Int) {
+            updatePlaybackState()
+          }
+
+          override fun onPlayWhenReadyChanged(playWhenReady: Boolean, reason: Int) {
+            updatePlaybackState()
+          }
+
+          override fun onPlaybackParametersChanged(playbackParameters: PlaybackParameters) {
+            updatePlaybackState()
+          }
+
+          override fun onAvailableCommandsChanged(availableCommands: Player.Commands) {
+            availableCommandsFlow.value = availableCommands
+            updatePlaybackState()
+          }
         }
       )
       updatePlaybackState()
+      if (controller.isPlaying) {
+        startProgressUpdate()
+      }
     }
   }
 
@@ -144,13 +179,19 @@ class AndroidAudioPlayer(
             )
             .build()
 
+        currentSpeechVoiceId = null
         val controller = controllerDeferred.await()
         controller
           .sendCustomCommand(
             SessionCommand(MediaService.CMD_USE_EXO_PLAYER, Bundle.EMPTY),
             Bundle.EMPTY,
           )
           .await()
+        if (!controller.isCommandAvailable(Player.COMMAND_SET_MEDIA_ITEM)) {
+          withTimeoutOrNull(2000L) {
+            availableCommandsFlow.first { it.contains(Player.COMMAND_SET_MEDIA_ITEM) }
+          }
+        }
         controller.setMediaItem(mediaItem)
         controller.prepare()
 
@@ -174,6 +215,7 @@ class AndroidAudioPlayer(
   ) {
     if (segments.isEmpty()) return
     playJob?.cancel()
+    currentSpeechVoiceId = voiceId
     playJob =
       scope.launch {
         val controller = controllerDeferred.await()
@@ -195,6 +237,8 @@ class AndroidAudioPlayer(
   }
 
   override fun setSpeechVoice(voiceId: Int) {
+    currentSpeechVoiceId = voiceId
+    updatePlaybackState()
     scope.launch {
       val controller = controller ?: return@launch
       val args = Bundle().apply { putInt(MediaService.ARG_VOICE_ID, voiceId) }
@@ -212,9 +256,12 @@ class AndroidAudioPlayer(
 
   override fun stop() {
     playJob?.cancel()
+    currentSpeechVoiceId = null
     stopProgressUpdate()
     controller?.stop()
-    controller?.clearMediaItems()
+    if (controller?.isCommandAvailable(Player.COMMAND_CHANGE_MEDIA_ITEMS) == true) {
+      controller?.clearMediaItems()
+    }
     sleepTimerJob?.cancel()
     sleepTimerRemainingMillis = null
     selectedSleepTimerOption = SleepTimerOption.None
@@ -287,8 +334,11 @@ class AndroidAudioPlayer(
     val extras = player.currentMediaItem?.mediaMetadata?.extras ?: player.mediaMetadata.extras
     val isSpeech = extras?.getBoolean(AndroidSpeechMediaPlayer.EXTRA_IS_SPEECH, false) 
```

**File**: `shared/src/androidMain/kotlin/dev/sasikanth/rss/reader/media/AndroidSpeechMediaPlayer.kt` (modified, +7/-1)
```diff
@@ -40,6 +40,7 @@ import androidx.media3.common.PlaybackParameters
 import androidx.media3.common.Player
 import androidx.media3.common.SimpleBasePlayer
 import androidx.media3.common.util.UnstableApi
+import androidx.media3.common.util.Util
 import com.google.common.util.concurrent.Futures
 import com.google.common.util.concurrent.ListenableFuture
 import dev.sasikanth.rss.reader.data.repository.AudioSeekDuration
@@ -81,14 +82,17 @@ internal class AndroidSpeechMediaPlayer(
   private val availableCommands =
     Player.Commands.Builder()
       .addAll(
+        Player.COMMAND_PREPARE,
         Player.COMMAND_PLAY_PAUSE,
         Player.COMMAND_STOP,
         Player.COMMAND_SEEK_IN_CURRENT_MEDIA_ITEM,
         Player.COMMAND_SEEK_BACK,
         Player.COMMAND_SEEK_FORWARD,
         Player.COMMAND_SET_SPEED_AND_PITCH,
         Player.COMMAND_GET_CURRENT_MEDIA_ITEM,
+        Player.COMMAND_GET_TIMELINE,
         Player.COMMAND_GET_METADATA,
+        Player.COMMAND_GET_AUDIO_ATTRIBUTES,
       )
       .build()
 
@@ -281,7 +285,7 @@ internal class AndroidSpeechMediaPlayer(
           .setExtras(extras)
           .build()
       val mediaItem = MediaItem.Builder().setMediaId(postId).setMediaMetadata(metadata).build()
-      val durationUs = if (currentDurationMs > 0L) C.msToUs(currentDurationMs) else C.TIME_UNSET
+      val durationUs = if (currentDurationMs > 0L) Util.msToUs(currentDurationMs) else C.TIME_UNSET
       val itemData =
         MediaItemData.Builder(postId)
           .setMediaItem(mediaItem)
@@ -298,6 +302,8 @@ internal class AndroidSpeechMediaPlayer(
     return builder.build()
   }
 
+  override fun handlePrepare(): ListenableFuture<*> = Futures.immediateVoidFuture()
+
   override fun handleSetPlayWhenReady(playWhenReady: Boolean): ListenableFuture<*> {
     val session = activeSession
     if (session == null) {
```

**File**: `shared/src/androidMain/kotlin/dev/sasikanth/rss/reader/media/MediaService.kt` (modified, +16/-14)
```diff
@@ -130,21 +130,23 @@ class MediaService : MediaSessionService() {
 
     val sessionCallback =
       object : MediaSession.Callback {
-        override fun onConnect(
+        override fun onConnectAsync(
           session: MediaSession,
           controller: MediaSession.ControllerInfo,
-        ): MediaSession.ConnectionResult {
-          val baseResult = super.onConnect(session, controller)
-          val commandsBuilder =
-            baseResult.availableSessionCommands
-              .buildUpon()
-              .add(SessionCommand(CMD_PLAY_SPEECH, Bundle.EMPTY))
-              .add(SessionCommand(CMD_SET_SPEECH_VOICE, Bundle.EMPTY))
-              .add(SessionCommand(CMD_USE_EXO_PLAYER, Bundle.EMPTY))
-          return MediaSession.ConnectionResult.accept(
-            commandsBuilder.build(),
-            baseResult.availablePlayerCommands,
-          )
+        ): ListenableFuture<MediaSession.ConnectionResult> {
+          val builder = MediaSession.ConnectionResult.AcceptedResultBuilder(session, controller)
+          if (controller.isTrusted) {
+            val baseResult = builder.build()
+            val sessionCommands =
+              baseResult.availableSessionCommands
+                .buildUpon()
+                .add(SessionCommand(CMD_PLAY_SPEECH, Bundle.EMPTY))
+                .add(SessionCommand(CMD_SET_SPEECH_VOICE, Bundle.EMPTY))
+                .add(SessionCommand(CMD_USE_EXO_PLAYER, Bundle.EMPTY))
+                .build()
+            builder.setAvailableSessionCommands(sessionCommands)
+          }
+          return Futures.immediateFuture(builder.build())
         }
 
         override fun onCustomCommand(
@@ -170,7 +172,6 @@ class MediaService : MediaSessionService() {
               val speed = args.getFloat(ARG_SPEED, 1f)
               exoPlayer.pause()
               exoPlayer.clearMediaItems()
-              session.setPlayer(activeSpeech)
               activeSpeech.startSpeech(
                 postId = postId,
                 title = title,
@@ -180,6 +181,7 @@ class MediaService : MediaSessionService() {
                 voiceId = voiceId,
                 speed = speed,
               )
+              session.setPlayer(activeSpeech)
               return Futures.immediateFuture(SessionResult(SessionResult.RESULT_SUCCESS))
             }
             CMD_SET_SPEECH_VOICE -> {
```

#### Recent Merged Pull Requests:
- **PR #2088** (2026-12-21): [300.176.*] Pre-release merge (@tramline-github[bot])
- **PR #2087** (2026-12-21): Fallback to browser headers in FeedFetcher when blocked by WAF (@msasikanth)
- **PR #2085** (2026-12-20): [300.175.*] Pre-release merge (@tramline-github[bot])
- **PR #2084** (2026-12-20): New Crowdin updates (@msasikanth)
- **PR #2083** (2026-12-20): [300.174.*] Pre-release merge (@tramline-github[bot])
- **PR #2082** (2026-12-20): [300.173.*] Pre-release merge (@tramline-github[bot])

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
