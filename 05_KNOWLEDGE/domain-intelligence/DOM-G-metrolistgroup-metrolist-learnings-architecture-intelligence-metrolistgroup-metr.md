# Domain G — Architecture Intelligence: Architecture Intelligence: metrolistgroup-metrolist-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "metrolistgroup-metrolist-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T05:09:49.760Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-metrolistgroup-metrolist-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [metrolistgroup-metrolist-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T05:09:49.760Z`  
> **Learning ID**: `LEARN-EVO-metrolistgroup-metrolist-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: K (Quality & Verification Intelligence), L (Deployment & Operations Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), B (Product Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), F (Design Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 77%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from metrolistgroup-metrolist-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/metrolistgroup-metrolist-learnings.md`  
> **Source**: github ([https://github.com/MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist))  
> **Source Version**: `e009c9a0`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-30T05:09:33.864Z  
> **Learning ID**: `learn-github-metrolistgroup-metrolist`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): MetrolistGroup/Metrolist

> **Canonical Artifact**: `07_PROJECT_LEARNING/metrolistgroup-metrolist-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-30T05:09:33.859Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `MetrolistGroup/Metrolist`
- **Description**: Material Design YouTube Music client for Android, iOS and desktop
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 16885 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/debug/kotlin/com/metrolist/android/utils/SentryManager.kt`
```
package com.metrolist.android.utils

import android.app.Application
import com.metrolist.shared.playback.PlaybackClientStats
import com.metrolist.shared.settings.Settings

object SentryManager {
    fun initialize(application: Application) = Unit

    // Keeps the launch counter and stored counts bounded; debug builds never send them.
    suspend fun reportPlaybackClientStats() {
        PlaybackClientStats.takeReportOnLaunch()
    }

    fun setEnabled(enabled: Boolean) {
        Settings.shared.sentryEnabled = enabled
    }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/backup/AutomaticBackupWorker.kt`
```
package com.metrolist.android.backup

import android.content.Context
import androidx.work.CoroutineWorker
import androidx.work.ExistingPeriodicWorkPolicy
import androidx.work.ExistingWorkPolicy
import androidx.work.OneTimeWorkRequestBuilder
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import androidx.work.workDataOf
import com.metrolist.android.App
import com.metrolist.shared.backup.AutoBackupFrequency
import com.metrolist.shared.backup.defaultBackupFilename
import com.metrolist.shared.db.MusicDatabase
import com.metrolist.shared.settings.Settings
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import org.koin.core.context.GlobalContext
import java.io.File
import java.util.concurrent.TimeUnit

class AutomaticBackupWorker(
    context: Context,
    parameters: WorkerParameters,
) : CoroutineWorker(context, parameters) {
    override suspend fun doWork(): Result {
        if (!inputData.getBoolean(PRUNE_ONLY_KEY, false) && !awaitStartup()) return Result.retry()
        return backupMutex.withLock { doWorkLocked() }
    }

    // A scheduled run can start the process; settings and Koin are prepared off the main thread. Crash recovery skips
    // startup, so it never completes, and a failed startup cancels it. Both retry later without holding the mutex.
    private suspend fun awaitStartup(): Boolean {
        val app = applicationContext as App
        if (app.recovery.isRecovering) return false
        return try {
            app.startup.await()
            true
        } catch (error: CancellationException) {
            currentCoroutineContext().ensureActive()
            false
        }
    }

    private suspend fun doWorkLocked(): Result {
        if (inputData.getBoolean(PRUNE_ONLY_KEY, false)) {
            return runCatching { pruneBackups(File(applicationContext.filesDir, BACKUP_DIRECTORY)) }
                .fold({ Result.success() }, { Result.retry() })
        }
        val settings = Settings.shared
        if (!settings.autoBackupEnabled) return Result.success()

        val directory = File(applicationContext.filesDir, BACKUP_DIRECTORY)
        val destination = File(directory, "${defaultBackupFilename(BACKUP_FILENAME_PREFIX)}.zip")
        val backupResult =
            runCatching {
                check(directory.isDirectory || directory.mkdirs()) { "Could not create automatic backup directory" }
                BackupRestoreManager(applicationContext, GlobalContext.get().get<MusicDatabase>())
                    .backup(destination)
                    .getOrThrow()
            }
        if (backupResult.isFailure) return Result.retry()

        settings.autoBackupLastSuccessEpochMillis = System.currentTimeMillis()
        val _ = runCatching { settings.flush() }
        val pruneResult = runCatching { pruneBackups(directory) }
        if (pruneResult.isFailure) {
            WorkManager
                .getInstance(applicationContext)
                .enqueueUniqueWork(
                    PRUNE_WORK_NAME,
                    ExistingWorkPolicy.KEEP,
                    OneTimeWorkRequestBuilder<AutomaticBackupWorker>()
                        .setInputData(workDataOf(PRUNE_ONLY_KEY to true))
                        .build(),
                )
        }
        return Result.success()
    }

    private fun pruneBackups(directory: File) {
        directory
            .listFiles { file -> file.isFile && (file.extension == "tmp" || file.name.endsWith(".tmp")) }
            ?.forEach { it.delete() }
        directory
            .listFiles { file -> file.isFile && file.extension == "zip" }
            .orEmpty()
            .sortedByDescending(File::lastModified)
            .drop(MAX_RETAINED_BACKUPS)
            .forEach { check(it.delete()) { "Could not remove expired automatic backup" } }
    }

    companion object {
        private val backupMutex = Mutex()
        private const val BACKUP_DIRECTORY = "automatic-backups"
        private const val BACKUP_FILENAME_PREFIX = "metrolist-backup"
        private const val MAX_RETAINED_BACKUPS = 10
        private const val WORK_NAME = "automatic-backup"
        private const val PRUNE_WORK_NAME = "automatic-backup-prune"
        private const val PRUNE_ONLY_KEY = "pruneOnly"

        fun schedule(
            context: Context,
            enabled: Boolean,
            frequency: AutoBackupFrequency,
        ) {
            val workManager = WorkManager.getInstance(context)
            if (!enabled) {
                workManager.cancelUniqueWork(WORK_NAME)
                return
            }
            val request =
                PeriodicWorkRequestBuilder<AutomaticBackupWorker>(frequency.intervalMillis, TimeUnit.MILLISECONDS)
                    .build()
            workManager.enqueueUniquePeriodicWork(WORK_NAME, ExistingPeriodicWorkPolicy.UPDATE, request)
        }
    }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/models/PersistPlayerState.kt`
```
/*
 * Metrolist Project (C) 2026
 * Licensed under GPL-3.0 | See git history for contributors
 */

package com.metrolist.android.models

import com.metrolist.shared.model.SongItem
import com.metrolist.shared.playback.MusicQueueSnapshot
import com.metrolist.shared.playback.StoredQueueSnapshotSerializer
import com.metrolist.shared.playback.hasSameStructure
import com.metrolist.shared.settings.Settings
import com.metrolist.shared.settings.readPlaybackState
import com.metrolist.shared.settings.writePlaybackState
import kotlinx.serialization.ExperimentalSerializationApi
import kotlinx.serialization.Serializable
import kotlinx.serialization.json.Json
import kotlinx.serialization.json.decodeFromStream
import kotlinx.serialization.json.encodeToStream
import java.util.UUID
import java.util.concurrent.ExecutionException
import java.util.concurrent.atomic.AtomicLong

internal val playbackPersistenceJson =
    Json {
        ignoreUnknownKeys = true
        encodeDefaults = false
    }

@Serializable
data class PersistRadioQueueChip(
    val id: String,
    val title: String,
    val playlistId: String,
    val params: String? = null,
    val isSelected: Boolean = false,
)

@Serializable
data class PersistPlayerState(
    val playWhenReady: Boolean,
    val repeatMode: Int,
    val shuffleModeEnabled: Boolean,
    val volume: Float,
    val currentPosition: Long,
    val currentMediaItemIndex: Int,
    val playbackState: Int,
    val queueTitle: String? = null,
    val queueSongs: List<SongItem> = emptyList(),
    @Serializable(with = StoredQueueSnapshotSerializer::class)
    val queueSnapshot: MusicQueueSnapshot? = null,
    val radioQueueSeedSongId: String? = null,
    val radioQueueFinite: Boolean? = null,
    val radioQueue: Boolean = false,
    val explicitRadioQueue: Boolean? = null,
    val radioQueueBootstrapPending: Boolean = false,
    val queueSessionId: Long? = null,
    val radioQueueChips: List<PersistRadioQueueChip> = emptyList(),
    val radioQueueSelectedChipId: String? = null,
    val radioQueueContinuation: String? = null,
    val radioQueuePlaylistId: String? = null,
    val radioQueueParams: String? = null,
    val radioQueueExplicitFeed: Boolean? = null,
    val revision: String? = null,
    val recommendationLocked: Boolean = false,
    val mixingOrigin: String? = null,
) : java.io.Serializable

internal class PlaybackPersistenceWriter(
    private val writePosition: (String) -> Unit,
    private val writeStoredValue: (PersistPlayerState?) -> Unit,
) {
    class Request internal constructor(
        internal val revision: Long,
        internal val state: PersistPlayerState?,
        internal val clear: Boolean,
    )

    private val lock = Any()
    private val revision = AtomicLong()

    // A null state is a skipped checkpoint; only requestClear discards the saved queue.
    fun request(state: PersistPlayerState?): Request = Request(revision.incrementAndGet(), state, clear = false)

    fun requestClear(): Request = Request(revision.incrementAndGet(), state = null, clear = true)

    private var lastState: PersistPlayerState? = null
    private var lastCheckpoint: PlayerPositionCheckpoint? = null

    fun currentRevision(): Long = revision.get()

    fun consumePlayWhenReady(
        expectedWriterRevision: Long,
        expectedStateRevision: String?,
        readState: () -> PersistPlayerState?,
        readPosition: () -> String,
        shouldCommit: () -> Boolean = { true },
    ): Boolean {
        synchronized(lock) {
            if (revision.get() != expectedWriterRevision || !shouldCommit()) return false
            val state =
                try {
                    readState() ?: return true
                } catch (error: ExecutionException) {
                    if (error.cause !is IllegalArgumentException && error.cause !is IndexOutOfBoundsException) throw error
                    return true
                }
            if (state.revision != expectedStateRevision) return true
            val checkpoint = state.validCheckpointOrNull(readPosition())
            if (checkpoint != null) {
                if (checkpoint.playWhenReady) {
                    val updated = checkpoint.copy(playWhenReady = false, playbackState = 1)
                    writePosition(playbackPersistenceJson.encodeToString(PlayerPositionCheckpoint.serializer(), updated))
                    if (lastCheckpoint == checkpoint) lastCheckpoint = updated
                }
            } else if (state.playWhenReady) {
                val updated = state.copy(playWhenReady = false, playbackState = 1)
                writeStoredValue(updated)
                if (lastState == state) lastState = updated
            }
            return true
        }
    }

    fun write(request: Request) {
        synchronized(lock) {
            if (request.revision != revision.get()) return
            if (request.clear) {
                writeStoredValue(null)
                writePosition("")
                lastState = null
                lastCheckpoint = null
                return
            }
            val state = request.state ?: return
            val previous = lastState
            val sameQueue =
                if (state.queueSnapshot != null) {
                    previous?.queueSnapshot?.hasSameStructure(state.queueSnapshot) == true
                } else {
                    previous?.queueSongs == state.queueSongs
                }
            val structureUnchanged =
                previous != null && sameQueue &&
                    state.copy(
                        queueSnapshot = previous.queueSnapshot,
                        currentPosition = previous.currentPosition,
                        currentMediaItemIndex = previous.currentMediaItemIndex,
                        repeatMode = previous.repeatMode,
                        playWhenReady = previous.playWhenReady,
                        playbackState = previous.playbackState,
                        volume = previous.volume,
                        revision = previous.revision,
                    ) == previous
            val committed =
                if (structureUnchanged) {
                    checkNotNull(previous)
                } else {
                    val next = state.copy(revision = UUID.randomUUID().toString())
                    writeStoredValue(next)
                    lastState = next
                    next
                }
            val checkpoint =
                PlayerPositionCheckpoint(
                    checkNotNull(committed.revision),
                    state.currentPosition,
                    state.currentMediaItemIndex,
                    state.repeatMode,
                    state.playWhenReady,
                    state.playbackState,
                    state.volume,
                )
            if (checkpoint != lastCheckpoint) {
                writePosition(playbackPersistenceJson.encodeToString(PlayerPositionCheckpoint.serializer(), checkpoint))
                lastCheckpoint = checkpoint
            }
        }
    }
}

@Serializable
internal data class PlayerPositionCheckpoint(
    val revision: String,
    val positionMs: Long,
    val currentIndex: Int,
    val repeatMode: Int,
    val playWhenReady: Boolean,
    val playbackState: Int,
    val volume: Float,
)

private fun PersistPlayerState.validCheckpointOrNull(position: String): PlayerPositionCheckpoint? =
    runCatching {
        if (position.isBlank()) {
            null
        } else {
            playbackPersistenceJson.decodeFromString(PlayerPositionCheckpoint.serializer(), position)
        }
    }.getOrNull()?.takeIf {
        it.revision == revision &&
            it.currentIndex in (queueSnapshot?.displayedItems ?: queueSongs).indices
    }

@OptIn(ExperimentalSerializationApi::class)
internal fun readPersistPlayerState(): PersistPlayerState? =
    Settings.shared.readPlaybackState { playbackPersistenceJson.decodeFromStream(PersistPlayerState.serializer(), it) }

@OptIn(ExperimentalSerializationApi::class)
internal fun writePersistPlayerState(state: PersistPlayerState?) {
    Settings.shared.writePlaybackState { output ->
        if (state != null) playbackPersistenceJson.encodeToStream(PersistPlayerState.serializer(), state, output)
    }
}

internal fun restorePlayerState(): PersistPlayerState? {
    val state = readPersistPlayerState() ?: return null
    val position = Settings.shared.persistentPlaybackPosition
    val checkpoint = state.validCheckpointOrNull(position) ?: return state
    return state.copy(
        currentPosition = checkpoint.positionMs,
        currentMediaItemIndex = checkpoint.currentIndex,
        queueSnapshot = state.queueSnapshot?.copy(currentIndex = checkpoint.currentIndex),
        repeatMode = checkpoint.repeatMode,
        playWhenReady = checkpoint.playWhenReady,
        playbackState = checkpoint.playbackState,
        volume = checkpoint.volume,
    )
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/playback/AndroidQueueCoordinator.kt`
```
package com.metrolist.android.playback

import android.content.Context
import androidx.media3.common.Player
import com.metrolist.android.R
import com.metrolist.android.deviceconnect.AndroidDeviceConnect
import com.metrolist.android.listentogether.AndroidListenTogetherManager
import com.metrolist.android.models.PersistPlayerState
import com.metrolist.android.models.PersistRadioQueueChip
import com.metrolist.shared.api.PlaylistPage
import com.metrolist.shared.api.shouldLoadPlaylistPage
import com.metrolist.shared.cast.CastState
import com.metrolist.shared.cast.forQueueEntry
import com.metrolist.shared.deviceconnect.DcPlaybackAction
import com.metrolist.shared.deviceconnect.DcPlaybackCommand
import com.metrolist.shared.deviceconnect.DcRepeatMode
import com.metrolist.shared.model.QueuePlaylist
import com.metrolist.shared.model.RadioQueueChip
import com.metrolist.shared.model.RadioQueuePage
import com.metrolist.shared.model.RadioRecommendationHistory
import com.metrolist.shared.model.SongItem
import com.metrolist.shared.model.buildRadioQueueRecommendations
import com.metrolist.shared.model.isPodcast
import com.metrolist.shared.model.isVideoSong
import com.metrolist.shared.model.selectRadioQueueChip
import com.metrolist.shared.playback.MusicQueue
import com.metrolist.shared.playback.MusicQueueSnapshot
import com.metrolist.shared.playback.PlaybackSeekSource
import com.metrolist.shared.playback.QUEUE_SOURCE_AUTO_MIX
import com.metrolist.shared.playback.QUEUE_SOURCE_RECOMMENDED
import com.metrolist.shared.playback.enqueueSongs
import com.metrolist.shared.playback.fromPlaylist
import com.metrolist.shared.playback.isAutoMixQueueSource
import com.metrolist.shared.playback.isRecommendationGeneratedQueueSource
import com.metrolist.shared.playback.isRecommendedQueueSource
import com.metrolist.shared.settings.BlockedContent
import com.metrolist.shared.settings.Settings
import com.metrolist.shared.state.GlobalYouTubeRepository
import com.metrolist.shared.youtube.playback.PlaybackNetworkStateStore
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.isActive
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import timber.log.Timber
import java.util.concurrent.atomic.AtomicInteger
import kotlin.time.Duration.Companion.milliseconds

internal class AndroidQueueCoordinator(
    private val context: Context,
    private val player: AndroidPlaybackPlayer,
    private val scope: CoroutineScope,
    private val _repeatMode: MutableStateFlow<Int>,
    private val _shuffleModeEnabled: MutableStateFlow<Boolean>,
    private val onSave: () -> Unit,
    private val onSessionReset: () -> Unit,
    private val onVideoSelected: (SongItem) -> Unit = {},
    private val castState: () -> CastState = { CastState() },
    private val onRemotePlay: () -> Unit = {},
) {
    companion object {
        private const val TAG = "MusicService"
        private const val MAX_RADIO_CONTINUATION_PAGES = 10
        private const val MAX_RADIO_BOOTSTRAP_ATTEMPTS = 3
        private const val RADIO_BOOTSTRAP_RETRY_DELAY_MS = 1_000L
    }

    lateinit var transitions: AndroidQueueTransitions
    val repeatMode: StateFlow<Int> = _repeatMode.asStateFlow()
    private val _isQueueLoading = MutableStateFlow(false)
    val isQueueLoading: StateFlow<Boolean> = _isQueueLoading.asStateFlow()
    private val queueLoadingOperations = AtomicInteger()
    private val _isPlaybackLoading = MutableStateFlow(false)
    val isPlaybackLoading: StateFlow<Boolean> = _isPlaybackLoading.asStateFlow()
    private val playbackLoadingOperations = AtomicInteger()

    private val queueTitleState = MutableStateFlow<String?>(null)
    val queueTitle: StateFlow<String?> = queueTitleState.asStateFlow()

    private val queueChipsState = MutableStateFlow<List<RadioQueueChip>>(emptyList())
    val queueChips: StateFlow<List<RadioQueueChip>> = queueChipsState.asStateFlow()

    var recommendationSeedSongId: String? = null
        private set
    private var radioQueueContinuation: String? = null
    private var radioQueueContinuationClassic: Boolean = Settings.shared.classicRecommendations
    private var pendingRadioExtension: Pair<RadioQueuePage, Boolean>? = null
    private var radioQueueExplicitFeed = false
    private var radioQueuePlaylistId: String? = null
    private var radioQueueParams: String? = null
    private var isRadioQueue = false

    private val explicitRadioQueueState = MutableStateFlow(false)
    val explicitRadioQueue: StateFlow<Boolean> = explicitRadioQueueState.asStateFlow()
    private val queuedSongIds = linkedSetOf<String>()
    private val recommendationHistory = RadioRecommendationHistory()
    private val queueSessionLock = Any()

    @Volatile
    var isFiniteQueue = false
        private set
    private var recommendationRequestGeneration = 0L
    var recommendationBootstrapJob: Job? = null
        private set

    @Volatile private var pendingRadioBootstrapSeedId: String? = null
    private var autoLoadMoreJob: Job? = null

    /** The playlist this queue started from when it was played in the playlist's own order; see [isMixingTransition]. */
    var mixingOrigin: String?
        get() = player.mixingOrigin
        private set(value) {
            player.mixingOrigin = value
        }
    private val _playlistPage = MutableStateFlow<PlaylistPage?>(null)
    val playlistPageState = _playlistPage.asStateFlow()
    var playlistPage: PlaylistPage?
        get() = _playlistPage.value
        private set(value) {
            _playlistPage.value = value
        }
    private var playlistPageJob: Job? = null
    private var continuationPlaylist: QueuePlaylist? = null
    private var playlistSkipJob: Job? = null
    private var playlistSkipEntryKey: Long? = null
    private var lastAutoLoadedSongId: String? = null

    @Volatile
    var queueSessionId = 0L
        private set
    private val pendingRestorePosition = PendingQueueRestorePosition()
    private var remoteLoadGeneration = 0L

    @Volatile
    var recommendationLockedSessionId: Long? = null

    @Volatile
    private var radioSeedLockedSessionId: Long? = null
    val recommendationsLocked: Boolean get() = recommendationLockedSessionId == queueSessionId

    fun lockRecommendationsForSelectedSong() {
        synchronized(queueSessionLock) {
            recommendationLockedSessionId = queueSessionId
        }
    }

    fun lockRecommendationsForRadioSeed() {
        synchronized(queueSessionLock) {
            radioSeedLockedSessionId = queueSessionId
        }
    }

    fun applyRemoteRecommendationLock(locked: Boolean) {
        val wasLocked =
            synchronized(queueSessionLock) {
                val wasLocked = recommendationLockedSessionId == queueSessionId
                recommendationLockedSessionId = queueSessionId.takeIf { locked }
                wasLocked
            }
        if (wasLocked && !locked && !AndroidDeviceConnect.manager.remote.isFollowing) rearmAutoLoadMore()
    }

    fun rearmAutoLoadMore() {
        lastAutoLoadedSongId = null
        scheduleAutoLoadMore(currentAutoLoadMoreTrigger())
    }

    private fun currentAutoLoadMoreTrigger(sessionId: Long = queueSessionId): AutoLoadMoreTrigger {
        val currentIndex = player.currentMediaItemIndex.value
        val queue = player.songQueue.value
        return AutoLoadMoreTrigger(
            sessionId = sessionId,
            currentIndex = currentIndex,
            queueSize = queue.size,
            currentSongId = queue.getOrNull(currentIndex)?.id,
            shouldLoadMore =
                shouldAutoLoadMore(
                    currentIndex = currentIndex,
                    queue = queue,
                    autoLoadMore = Settings.shared.autoLoadMore,
                    repeatMode = repeatMode.value,
                ),
        )
    }

    fun releaseRadioSeedLock(
        sessionId: Long? = null,
        rearmAutoLoad: Boolean = true,
    ) {
        val releasedSessionId =
            synchronized(queueSessionLock) {
                val lockedSessionId = radioSeedLockedSessionId
                if (lockedSessionId != null && (sessionId == null || lockedSessionId == sessionId)) {
                    radioSeedLockedSessionId = null
                    lockedSessionId
                } else {
                    null
                }
            } ?: return
        onSave()
        if (!rearmAutoLoad || releasedSessionId != queueSessionId) return
        lastAutoLoadedSongId = null
        scheduleAutoLoadMore(currentAutoLoadMoreTrigger(releasedSessionId))
    }

    fun releaseRadioSeedLockKeepingSeed() {
        val lockedSessionId =
            synchronized(queueSessionLock) {
                val locked = radioSeedLockedSessionId
                if (locked == queueSessionId) {
                    recommendationSeedSongId?.let { seed ->
                        pendingRadioBootstrapSeedId = seed
                        isRadioQueue = true
                        explicitRadioQueueState.value = true
                        isFiniteQueue = false
                        _repeatMode.value = Player.REPEAT_MODE_OFF
                    }
                }
                locked
            }
        if (lockedSessionId != null) releaseRadioSeedLock(lockedSessionId)
    }

    fun clearPendingRadioBootstrapSeed() {
        synchronized(queueSessionLock) { pendingRadioBootstrapSeedId = null }
    }

    fun saveShuffleMode() {
        val queue = player.queueSnapshots.value
        if (queue.di
```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/playback/AndroidQueueTransitions.kt`
```
package com.metrolist.android.playback

import android.os.SystemClock
import androidx.compose.runtime.snapshotFlow
import androidx.media3.common.Player
import com.metrolist.android.deviceconnect.AndroidDeviceConnect
import com.metrolist.android.listentogether.AndroidListenTogetherManager
import com.metrolist.innertubex.extraction.strategy.PlaybackClientCatalog
import com.metrolist.shared.api.musicvideo.MusicVideoResolver
import com.metrolist.shared.model.SongItem
import com.metrolist.shared.model.canSwitchToAudioTrack
import com.metrolist.shared.model.isPodcast
import com.metrolist.shared.model.isVideoSong
import com.metrolist.shared.playback.MixingPair
import com.metrolist.shared.playback.MixingTransitionChanges
import com.metrolist.shared.playback.PLAYBACK_FORWARD_PRE_CACHE_COUNT
import com.metrolist.shared.playback.PLAYBACK_PRE_CACHE_DELAY_MS
import com.metrolist.shared.playback.PlaybackCrossfadeController
import com.metrolist.shared.playback.PlaybackCrossfadeSkip
import com.metrolist.shared.playback.SleepTimerController
import com.metrolist.shared.playback.audioQualityOf
import com.metrolist.shared.playback.automix.AUTOMIX_ARM_LEAD_MS
import com.metrolist.shared.playback.automix.Automix
import com.metrolist.shared.playback.automix.AutomixTransition
import com.metrolist.shared.playback.ffmpeg.DirectPlaybackCache
import com.metrolist.shared.playback.isMixingTransition
import com.metrolist.shared.playback.normalizationGain
import com.metrolist.shared.playback.playbackCrossfadeDurationMs
import com.metrolist.shared.playback.playbackCrossfadeGains
import com.metrolist.shared.playback.playbackCrossfadeProgress
import com.metrolist.shared.playback.songsShareAlbum
import com.metrolist.shared.settings.BlockedContent
import com.metrolist.shared.settings.MixedPlaylists
import com.metrolist.shared.settings.Settings
import com.metrolist.shared.state.SongMetadataState
import com.metrolist.shared.youtube.playback.PlaybackNetworkStateStore
import com.metrolist.shared.youtube.playback.PlaybackResource
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.cancel
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.drop
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.isActive
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import timber.log.Timber
import java.io.File
import kotlin.time.Duration.Companion.milliseconds

// The coordinator and ExoPlayer must agree on when to use the playlist path instead of ordinary crossfade.
internal fun AndroidPlaybackPlayer.isMixingPair(
    outgoing: SongItem?,
    incoming: SongItem,
): Boolean =
    Automix.isSupported && isMixingTransition(mixingOrigin, isShuffleEnabled, outgoing, incoming) &&
        !AndroidListenTogetherManager.playbackRequired.value && AndroidListenTogetherManager.currentManager?.isInRoom?.value != true

/** Whether [song] can be one side of a blend. */
internal fun AndroidPlaybackPlayer.isMixing(song: SongItem): Boolean = isMixingPair(song, song)

internal class AndroidQueueTransitions(
    private val player: AndroidPlaybackPlayer,
    private val scope: CoroutineScope,
    private val audioCacheManager: AudioCacheManager,
    private val musicVideoResolver: MusicVideoResolver,
    private val queue: AndroidQueueCoordinator,
    private val isCasting: () -> Boolean,
    private val fetchPlaybackResource: suspend (SongItem, Boolean, Boolean) -> PlaybackResource?,
    private val onPreloadFailure: suspend (PlaybackResource, SongItem, Boolean, Throwable) -> Unit,
    private val onAdvance: suspend () -> Unit,
    /** A mixed playlist's saved transition and stored analyses for a pair. */
    private val mixingPair: suspend (
        playlistId: String,
        from: SongItem,
        to: SongItem,
    ) -> MixingPair? = { _, _, _ -> null },
    private val episodeResumePosition: suspend (SongItem, Long) -> Long,
) {
    companion object {
        private const val TAG = "MusicService"
        private const val NEXT_RENDER_WAIT_TIMEOUT_MS = 5_000L
        private const val AUTOMIX_TAG = "Automix"
        private const val NEXT_TRACK_PRELOAD_MAX_ATTEMPTS = 3
        private const val NEXT_TRACK_PRELOAD_RETRY_DELAY_MS = 5_000L
    }

    private data class ForwardPreCacheKey(
        val sessionId: Long,
        val instanceId: Long,
        val upcomingIds: List<String>,
        val cacheSize: Int,
        val clientMode: String,
        val audioQuality: String,
    )

    private data class ForwardPreCacheSettings(
        val cacheSize: Int,
        val clientMode: String,
        val audioQuality: String,
    )

    private var nextTrackPreloadJob: Job? = null
    private var nextTrackPreloadToken: AndroidPlaybackPlayer.PlaybackPreloadToken? = null
    private val nextTrackPreloadResourceState = MutableStateFlow<PlaybackResource?>(null)
    private var nextTrackPreloadResource: PlaybackResource?
        get() = nextTrackPreloadResourceState.value
        set(value) {
            nextTrackPreloadResourceState.value = value
        }
    private var nextTrackPreloadSong: SongItem? = null
    private var nextTrackPreloadSourceSong: SongItem? = null
    private var nextTrackPreloadExpectedInstanceId = 0L
    private var nextTrackPreloadAudioQuality: String? = null
    private var nextTrackPreloadAttempt: NextTrackPreloadAttempt? = null

    /** An attempt whose blend went wrong mid-swap, so preparing it again keeps to the plain preload. */
    private var plainOnlyAttempt: NextTrackPreloadAttempt? = null
    private var lostPreload: NextTrackPreloadAttempt? = null
    private var lostPreloadCount = 0
    private val nextTrackPreloadInvalidation = MutableStateFlow(0L)
    private var crossfadeJob: Job? = null
    var isCrossfading = false
        private set
    private val crossfadeCompletionGuard = CrossfadeCompletionGuard()
    private val crossfadeController = PlaybackCrossfadeController<SongItem>()
    private var crossfadeFramesActive = false
    private var crossfadeSkip: PlaybackCrossfadeSkip? = null
    val crossfadeState: StateFlow<AndroidCrossfadeState?> = crossfadeController.state
    private var armedAutomix: ArmedAutomix? = null

    val unclippedDurationMs: Long get() = armedAutomix?.originalDurationMs ?: player.duration.value
    val hasStartedMix: Boolean
        get() =
            armedAutomix?.let {
                player.isPreloadedPlaybackActive(it.token) && player.getRealtimePositionMs() >= it.transition.fadeStartMs
            } == true

    private val queuePreCacheScheduler = QueuePreCacheScheduler(scope)
    private val deferredSabrCacheSongs = linkedMapOf<String, SongItem>()
    private val pendingAutomaticCacheSongs = linkedMapOf<String, SongItem>()
    private val cacheRetryPolicy = CacheRetryPolicy(SystemClock::elapsedRealtime)
    private var cacheQueueSessionId: Long? = null
    private var preCacheJob: Job? = null

    fun observe(sleepTimer: SleepTimerController) {
        player.consumePreloadedNext = {
            // Before the mix starts, a skip plays the next song from its beginning rather than where the mix leaves it.
            val automix = armedAutomix
            if (automix != null && player.getRealtimePositionMs() < automix.transition.fadeStartMs) {
                false
            } else {
                consumePreloadedNext(player.currentPlaybackInstanceId)
            }
        }
        player.skipDuringCrossfade = ::finishCrossfadeForSkip

        scope.launch {
            nextTrackPreloadTriggers(
                playbackPosition = player.currentPosition,
                currentMediaItemIndex = player.currentMediaItemIndex,
                songQueue = player.songQueue,
                repeatMode = queue.repeatMode,
                invalidation = nextTrackPreloadInvalidation,
                currentPlaybackInstanceId = { player.currentPlaybackInstanceId },
                hasMore = { queue.playlistPage?.hasMore == true },
                stopAfterCurrentSong = { sleepTimer.isStopAfterCurrentSong },
                isPreloadedTargetActive = { instanceId, nextVideoId ->
                    val token = nextTrackPreloadToken
                    token != null && token.queueSongId == nextVideoId &&
                        nextTrackPreloadExpectedInstanceId == instanceId &&
                        player.isPreloadedPlaybackActive(token)
                },
            ).collectLatest { trigger ->
                val attempt = nextTrackPreloadAttempt
                if (!isCrossfading && attempt != null &&
                    (attempt.currentPlaybackInstanceId != trigger.currentPlaybackInstanceId || attempt.nextVideoId != trigger.nextVideoId)
                ) {
                    cancelNextTrackPreload()
                } else if (trigger.shouldPreload && trigger.nextVideoId != null) {
                    if (!trigger.hasValidPreload) {
                        while (isCrossfading) delay(CROSSFADE_UPDATE_INTERVAL_MS.milliseconds)
                        // A lost blend is prepared again. A lost plain preload gets a bounded number of retries.
                        nextTrackPreloadToken?.let { token ->
                            if (player.isPreloadedPlaybackActive(token)) return@collectLatest
                            val lostMix = armedAutomix != null
                            cancelNextTrackPreload(resetAttempt = lostMix, reason = "the preload was lost")
                            if (!lostMix && allowLostPreloadRetry(trigger)) delay(NEXT_TRACK_PRELOAD_RETRY_DELAY_MS.milliseconds)
                        }
                        delay(
```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/playback/AutomotiveQueuePolicy.kt`
```
package com.metrolist.android.playback

import androidx.media3.common.MediaItem
import androidx.media3.common.PlaybackException
import androidx.media3.common.Player
import androidx.media3.session.SessionError
import androidx.media3.session.SessionResult
import com.metrolist.innertubex.extraction.StreamResolveException
import com.metrolist.shared.deviceconnect.DcRepeatMode
import com.metrolist.shared.model.SongItem
import com.metrolist.shared.model.isPodcast
import com.metrolist.shared.playback.MusicQueueEntry
import com.metrolist.shared.playback.PlaybackFailureCategory
import com.metrolist.shared.playback.PlaybackFailureClassifier
import com.metrolist.shared.playback.QueuePlaybackRequest
import com.metrolist.shared.settings.AutomotiveSongPlaybackMode
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.SharedFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.first
import timber.log.Timber

internal fun nextMediaSessionRepeatMode(mode: Int): Int =
    when (mode) {
        Player.REPEAT_MODE_OFF -> Player.REPEAT_MODE_ALL
        Player.REPEAT_MODE_ALL -> Player.REPEAT_MODE_ONE
        else -> Player.REPEAT_MODE_OFF
    }

internal fun canResolveMediaSessionItems(
    canBrowse: Boolean,
    isAssistant: Boolean,
    mediaItems: List<MediaItem>,
    entries: List<MusicQueueEntry>,
): Boolean {
    if (canBrowse || isAssistant) return true
    val item = mediaItems.singleOrNull() ?: return false
    return item.requestMetadata.searchQuery == null && automotiveQueueIndex(item.mediaId, entries) != null
}

internal suspend fun offlineAutomotiveQueue(
    queue: AutomotiveSongResolution,
    networkConnected: Boolean,
    isCached: suspend (String) -> Boolean,
): AutomotiveSongResolution? {
    if (networkConnected) return queue
    val playableIndices = queue.songs.indices.filter { isCached(queue.songs[it].id) }
    if (playableIndices.isEmpty()) return null
    val selected = playableIndices.firstOrNull { it >= queue.startIndex } ?: playableIndices.first()
    return queue.copy(
        songs = playableIndices.map(queue.songs::get),
        startIndex = playableIndices.indexOf(selected),
        retainsRequestedStartPosition = queue.retainsRequestedStartPosition && selected == queue.startIndex,
    )
}

// Selects inside the active queue so going offline never trims it to the downloaded songs.
internal suspend fun offlineQueueEntryIndex(
    entries: List<MusicQueueEntry>,
    startIndex: Int,
    isCached: suspend (String) -> Boolean,
): Int? {
    val playableIndices = entries.indices.filter { isCached(entries[it].song.id) }
    return playableIndices.firstOrNull { it >= startIndex } ?: playableIndices.firstOrNull()
}

internal fun automotivePlaybackErrorCode(error: Throwable?): Int {
    val requiresLogin =
        generateSequence(error) { it.cause?.takeUnless { cause -> cause === it } }
            .filterIsInstance<StreamResolveException>()
            .any { failure -> failure.diagnostics?.attempts?.any { it.outcome == "playability:LOGIN_REQUIRED" } == true }
    if (requiresLogin) return PlaybackException.ERROR_CODE_AUTHENTICATION_EXPIRED
    return when (PlaybackFailureClassifier.fromThrowable(error)) {
        PlaybackFailureCategory.NETWORK -> PlaybackException.ERROR_CODE_IO_NETWORK_CONNECTION_FAILED
        PlaybackFailureCategory.TIMEOUT -> PlaybackException.ERROR_CODE_IO_NETWORK_CONNECTION_TIMEOUT
        PlaybackFailureCategory.DECODER -> PlaybackException.ERROR_CODE_DECODING_FAILED
        PlaybackFailureCategory.UNAVAILABLE -> PlaybackException.ERROR_CODE_IO_FILE_NOT_FOUND
        else -> PlaybackException.ERROR_CODE_UNSPECIFIED
    }
}

internal suspend fun addAutomotiveSongToQueue(
    mediaId: String?,
    isPlaybackLocked: () -> Boolean,
    resolve: suspend (MediaItem) -> List<MediaItem>,
    append: (List<MediaItem>) -> Unit,
): SessionResult {
    if (isPlaybackLocked()) return SessionResult(SessionError.ERROR_PERMISSION_DENIED)
    if (mediaId == null || AutomotiveMediaIds.songId(mediaId).isNullOrBlank()) {
        return SessionResult(SessionError.ERROR_BAD_VALUE)
    }
    return try {
        val items = resolve(MediaItem.Builder().setMediaId(mediaId).build())
        when {
            isPlaybackLocked() -> {
                SessionResult(SessionError.ERROR_PERMISSION_DENIED)
            }

            items.isEmpty() -> {
                SessionResult(SessionError.ERROR_BAD_VALUE)
            }

            else -> {
                append(items)
                SessionResult(SessionResult.RESULT_SUCCESS)
            }
        }
    } catch (error: CancellationException) {
        throw error
    } catch (error: Exception) {
        Timber.e(error, "Automotive queue addition failed")
        SessionResult(SessionError.ERROR_IO)
    }
}

internal suspend fun resolveAutomotiveSearchSongQueue(
    item: MediaItem,
    library: AutomotiveMediaLibrary,
    mode: AutomotiveSongPlaybackMode,
): AutomotiveSongQueue? {
    val isSearchSong =
        AutomotiveMediaIds
            .browseSong(item.mediaId)
            ?.parentId
            ?.let(AutomotiveMediaIds::searchQuery) != null

    if (isSearchSong && mode != AutomotiveSongPlaybackMode.QUEUE) {
        return library.resolveSong(item)?.let { song ->
            val effectiveMode =
                if (
                    mode == AutomotiveSongPlaybackMode.RADIO &&
                    (song.isLocal || song.isPodcast || song.id.startsWith("local_"))
                ) {
                    AutomotiveSongPlaybackMode.SINGLE_SONG
                } else {
                    mode
                }
            AutomotiveSongQueue(songs = listOf(song), startIndex = 0, songPlaybackMode = effectiveMode)
        } ?: library.resolveSongQueue(item)
    }
    return library.resolveSongQueue(item)
}

internal data class AutomotivePlaybackIntent(
    val selectedSongOnly: Boolean,
    val radioSeed: Boolean,
    val remoteRepeatMode: DcRepeatMode?,
)

internal fun automotivePlaybackIntent(mode: AutomotiveSongPlaybackMode?): AutomotivePlaybackIntent =
    AutomotivePlaybackIntent(
        selectedSongOnly = mode == AutomotiveSongPlaybackMode.SINGLE_SONG,
        radioSeed = mode == AutomotiveSongPlaybackMode.RADIO,
        remoteRepeatMode = DcRepeatMode.OFF.takeIf { mode == AutomotiveSongPlaybackMode.RADIO },
    )

private data class AutomotiveRadioSeedState(
    val request: QueuePlaybackRequest,
    val currentIsSeed: Boolean,
    val playing: Boolean,
    val transitionPending: Boolean,
)

internal suspend fun awaitAutomotiveRadioSeed(
    song: SongItem,
    initialRequestId: Long,
    requests: SharedFlow<QueuePlaybackRequest>,
    currentSong: StateFlow<SongItem?>,
    isPlaying: Flow<Boolean>,
    isPlayingNow: () -> Boolean,
    transitionPending: StateFlow<Boolean>,
    latestRequestId: () -> Long,
    isCurrentSession: () -> Boolean,
    onAbandoned: () -> Unit,
    playMix: (SongItem, Boolean) -> Unit,
) {
    val selectedId = song.originalQueueItemId ?: song.id

    fun isSeedSong(candidate: SongItem): Boolean = candidate.id == song.id || (candidate.originalQueueItemId ?: candidate.id) == selectedId

    var unrelatedSelection = false
    combine(requests, currentSong, isPlaying, transitionPending) { request, current, playing, pending ->
        AutomotiveRadioSeedState(request, current?.let { isSeedSong(it) } == true, playing, pending)
    }.first { state ->
        when {
            state.request.requestId <= initialRequestId -> {
                false
            }

            !isSeedSong(state.request.song) -> {
                unrelatedSelection = true
                true
            }

            else -> {
                state.currentIsSeed && state.playing && !state.transitionPending
            }
        }
    }
    // A seek or resume can supersede the seed request while it is still resolving;
    // follow the newest request instead of the one that started the wait.
    val newest = requests.replayCache.lastOrNull()?.takeIf { it.requestId > initialRequestId }
    val committed = currentSong.value
    if (newest == null || unrelatedSelection || !isSeedSong(newest.song) ||
        newest.requestId != latestRequestId() || !isCurrentSession() ||
        committed == null || !isSeedSong(committed)
    ) {
        onAbandoned()
        return
    }
    // A pause after readiness must not re-enable playback inside playMix.
    playMix(committed, isPlayingNow())
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/playback/DownloadQueuePersistence.kt`
```
package com.metrolist.android.playback

import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.channels.Channel
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import timber.log.Timber
import java.io.IOException
import java.util.concurrent.ExecutionException
import java.util.concurrent.atomic.AtomicReference

internal class DownloadQueuePersistence(
    scope: CoroutineScope,
    private val write: (List<DownloadRequest>) -> Unit,
) {
    private val pending = AtomicReference<List<DownloadRequest>?>(null)
    private val changes = Channel<Unit>(Channel.CONFLATED)
    private val writer = Mutex()

    init {
        scope.launch {
            for (change in changes) {
                delay(250)
                try {
                    persistPending()
                } catch (e: Exception) {
                    Timber.w(e, "Failed to persist download queue")
                    delay(1_000)
                    changes.trySend(Unit)
                }
            }
        }
    }

    fun submit(requests: List<DownloadRequest>) {
        pending.set(requests)
        check(changes.trySend(Unit).isSuccess)
    }

    suspend fun flush() {
        try {
            persistPending()
        } catch (e: ExecutionException) {
            // AndroidFileSettings reports failed writes through Future.get().
            if (e.cause !is IOException) throw e
            changes.trySend(Unit)
        }
    }

    private suspend fun persistPending() {
        writer.withLock {
            val snapshot = pending.getAndSet(null) ?: return
            try {
                write(snapshot)
            } catch (e: Exception) {
                pending.compareAndSet(null, snapshot)
                throw e
            }
        }
    }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/playback/PendingQueueRestorePosition.kt`
```
package com.metrolist.android.playback

/** The saved position belongs to one queue occurrence, not every copy of the same song. */
internal class PendingQueueRestorePosition {
    private var entryKey: Long? = null
    private var positionMs: Long? = null

    fun restore(
        selectedEntryKey: Long?,
        savedPositionMs: Long,
    ) {
        entryKey = selectedEntryKey
        positionMs = savedPositionMs.takeIf { it > 0L }
    }

    fun update(
        selectedEntryKey: Long?,
        requestedPositionMs: Long,
    ) {
        if (entryKey != null && selectedEntryKey == entryKey) positionMs = requestedPositionMs.coerceAtLeast(0L)
    }

    fun take(
        selectedEntryKey: Long?,
        requestedPositionMs: Long,
    ): Long {
        val saved = positionMs?.takeIf { entryKey != null && selectedEntryKey == entryKey }
        clear()
        return (saved ?: requestedPositionMs).coerceAtLeast(0L)
    }

    fun clear() {
        entryKey = null
        positionMs = null
    }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/playback/QueuePlaybackResolveDeadline.kt`
```
package com.metrolist.android.playback

import kotlinx.coroutines.withTimeoutOrNull

internal suspend fun <T : Any> withQueuePlaybackResolveDeadline(
    deadlineAtMs: Long,
    nowMs: () -> Long,
    block: suspend () -> T,
): T? {
    val remainingMs = deadlineAtMs - nowMs()
    if (remainingMs <= 0L) return null
    return withTimeoutOrNull(remainingMs) { block() }
}

```

### Core Architecture Module: `androidApp/src/main/kotlin/com/metrolist/android/playback/QueuePreCacheScheduler.kt`
```
package com.metrolist.android.playback

import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.CoroutineStart
import kotlinx.coroutines.Job
import kotlinx.coroutines.launch

internal class QueuePreCacheScheduler(
    private val scope: CoroutineScope,
) {
    private var cacheJob: Job? = null
    private var cacheRequest: (suspend () -> Unit)? = null

    fun schedule(cache: suspend () -> Unit) {
        cacheRequest = cache
        if (cacheJob == null) startCache()
    }

    fun cancel() {
        cacheRequest = null
        cacheJob?.cancel()
    }

    private fun startCache() {
        val request = cacheRequest ?: return
        cacheRequest = null
        // Install ownership and cleanup even when cancellation happens before the worker starts.
        val job = scope.launch(start = CoroutineStart.LAZY) { request() }
        cacheJob = job
        job.invokeOnCompletion {
            if (cacheJob === job) {
                cacheJob = null
                startCache()
            }
        }
        job.start()
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #7014** (2026-12-28): **Revert player buttons at the bottom**
  *Symptoms*: ### Checklist  - [x] I can reproduce this on the [latest release](https://github.com/MetrolistGroup/Metrolist/releases). - [x] I searched open and closed issues and found no duplicate. - [x] This issue contains only one bug. - [x] The title describes the bug. - [x] This issue is written in English.  ### Platform  Android  ### Metrolist app version  14.2.1  ### Device model and operating system version  _No response_  ### Issue  Previously when the "player buttons at the bottom" was turned on the buttons would be placed in the middle. This is no longer the case. The back button has also disappeared in this mode.   In my opinion the place player buttons at the bottom is the overall better design and I think it should replace the current default one, if not though it'd be nice if this was fixed.  ### Logs  ```shell  ```

- **Issue #6987** (2026-12-28): **Problema de extracción de playlist**
  *Symptoms*: ### Checklist  - [x] I can reproduce this on the [latest release](https://github.com/MetrolistGroup/Metrolist/releases). - [x] I searched open and closed issues and found no duplicate. - [x] This issue contains only one bug. - [x] The title describes the bug. - [x] This issue is written in English.  ### Platform  Android  ### Metrolist app version  14.2.1  ### Device model and operating system version  Infinix hot 50 pro +  versión 15  ### Issue  Hay un problema de playlist q cuando tú tienes más de 800 canciones en tu Spotify o más pues cuando exportas tu playlist a metrolist no deja más si no a 300 o toca descargar otra vez la playlist y llega a 400 entonces toca tener 2 playlist en metrolist para las canciones y ojalá arreglen eso q estén todas las canciones porque algunas no están y q dejen exportar mi playlist con todas las canciones pero sigan asi 🫡 cada vez metrolist es mucho mejor   ### Logs  ```shell *error ```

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

### Incident Patch 1: `db179b83` (2026-12-29)
**Commit Message**: fix(auth): restore Windows logins after temporary credential failures (#7051)

* fix(auth): restore Windows logins after temporary credential failures

* fix(backup): recover Windows credentials before applying staged restores

* fix(backup): roll back interrupted Windows restores while logins are locked

* fix(auth): finish Windows credential rollback before saving a new login

* fix(backup): keep portable restore credentials in the user profile

* fix(backup): remove credentials staged by older portable builds

* fix(backup): recover interrupted portable upgrades before database cleanup

* fix(backup): share portable database rollback status across profiles

**File**: `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/Main.kt` (modified, +2/-2)
```diff
@@ -1328,10 +1328,10 @@ private fun runDesktopApp(args: Array<String>) {
 
         AuthState.loadSession()
         PlayerState.onDependenciesReady()
-        if (!settings.credentialsPending || (!isLinux && !OsUtil.isMac)) {
+        if (!settings.credentialsPending) {
             PlayerState.onSessionReady()
         }
-        if (isLinux || OsUtil.isMac) {
+        if (isLinux || settings.credentialsPending) {
             applicationScope.launch(Dispatchers.IO) {
                 var retryDelayMs = 1_000L
                 while (true) {
```

**File**: `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/backup/DesktopBackupRestoreManager.kt` (modified, +191/-11)
```diff
@@ -2,6 +2,7 @@ package com.metrolist.desktop.backup
 
 import androidx.room3.Room
 import com.metrolist.desktop.history.HistoryRepository
+import com.metrolist.desktop.utils.AppLogger
 import com.metrolist.desktop.utils.desktopRestartCommand
 import com.metrolist.desktop.utils.prepareDesktopRelaunch
 import com.metrolist.desktop.utils.windowsDelayedRestartCommand
@@ -31,11 +32,18 @@ import com.metrolist.shared.db.MusicDatabase
 import com.metrolist.shared.db.getDatabaseBuilder
 import com.metrolist.shared.generated.resources.Res
 import com.metrolist.shared.generated.resources.backup_create_failed
+import com.metrolist.shared.generated.resources.restore_credentials_recovering
 import com.metrolist.shared.model.SongItem
 import com.metrolist.shared.settings.ArtistNameAliases
 import com.metrolist.shared.settings.PortableSettings
 import com.metrolist.shared.settings.Settings
+import com.metrolist.shared.settings.recoverDesktopCredentials
+import com.metrolist.shared.settings.refreshRecoveredDesktopCredentials
+import com.metrolist.shared.settings.restoreDesktopCredentials
+import com.metrolist.shared.settings.withoutDesktopSecrets
 import com.metrolist.shared.state.restoreDatabaseLikes
+import com.metrolist.shared.utils.OsUtil
+import com.metrolist.shared.utils.PortableMode
 import com.metrolist.shared.utils.XdgUtils
 import kotlinx.coroutines.flow.first
 import kotlinx.coroutines.runBlocking
@@ -49,7 +57,10 @@ import java.io.FileOutputStream
 import java.nio.file.AtomicMoveNotSupportedException
 import java.nio.file.FileAlreadyExistsException
 import java.nio.file.Files
+import java.nio.file.LinkOption.NOFOLLOW_LINKS
+import java.nio.file.Path
 import java.nio.file.StandardCopyOption
+import java.nio.file.attribute.BasicFileAttributes
 import java.nio.file.attribute.PosixFilePermission
 import java.sql.Connection
 import java.sql.DriverManager
@@ -67,7 +78,20 @@ object DesktopBackupRestoreManager {
     internal var restoreDirOverride: File? = null
     internal val backupLock = ReentrantLock()
     private val databaseFile get() = databaseFileOverride ?: File(XdgUtils.getXdgDataHome(), "metrolist/metrolist.db")
-    private val restoreDir get() = restoreDirOverride ?: File(XdgUtils.getXdgStateHome(), "metrolist/pending-restore")
+
+    // Both imported settings and the rollback snapshot can contain credentials.
+    private val restoreDir get() = restoreDirOverride ?: restoreDirectory(XdgUtils.getSystemXdgStateHome(), PortableMode.id)
+
+    internal fun restoreDirectory(
+        systemStateHome: File,
+        portableId: String?,
+    ): File {
+        val state = File(systemStateHome, "metrolist")
+        val profile = if (portableId == null) state else File(state, "portable-$portableId")
+        return File(profile, "pending-restore")
+    }
+
+    private val credentialRollback get() = File(restoreDir, "credential-rollback.json")
 
     fun backup(destination: File): Result<Unit> =
         backupLock.withLock {
@@ -129,6 +153,7 @@ object DesktopBackupRestoreManager {
         arm: Boolean,
     ): Result<Unit> =
         runCatching {
+            check(Files.notExists(credentialRollback.toPath())) { runBlocking { getString(Res.string.restore_credentials_recovering) } }
             val manifest = preflightManifest(source)
             restoreDir.parentFile?.let { check(it.mkdirs() || it.isDirectory) { "Could not create restore directory" } }
             restoreDir.deleteRecursively()
@@ -207,32 +232,153 @@ object DesktopBackupRestoreManager {
                 prepareStagedDatabase(staged, manifest)
             }
             if (arm) markRestoreReady()
-        }.onFailure { restoreDir.deleteRecursively() }
+        }.onFailure {
+            if (Files.notExists(credentialRollback.toPath())) restoreDir.deleteRecursively()
+        }
 
     fun applyPendingRestore(settings: Settings): Boolean =
-        applyPendingRestore(settings) { verifyRestoredDatabaseOpens(getDatabaseBuilder(databaseFile)) }
+        applyPendingRestore(settings, portableRoot = PortableMode.directory) {
+            verifyRestoredDatabaseOpens(getDatabaseBuilder(databaseFile))
+        }
+
+    private fun legacyPortableRestore(root: File): Path? {
+        val legacy = root.toPath().resolve("state/metrolist/pending-restore")
+        // Never follow a link or junction from portable media into another directory.
+        for (path in listOf(root.toPath(), legacy.parent.parent, legacy.parent, legacy)) {
+            if (Files.notExists(path, NOFOLLOW_LINKS)) return null
+            val attributes = Files.readAttributes(path, BasicFileAttributes::class.java, NOFOLLOW_LINKS)
+            if (!attributes.isDirectory || attributes.isOther) return null
+        }
+        return legacy
+    }
+
+    private fun discardLegacyPortableRestore(
+        legacy: Path,
+        keepMarkers: Boolean,
+    ) {
+        val stagedFiles =
+            setOf(
+                BACKUP_SETTINGS_ENTRY,
+                LEGACY_SETTINGS_ENTRY
```

**File**: `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/ui/layouts/AccountMenu.kt` (modified, +2/-0)
```diff
@@ -49,6 +49,7 @@ import com.metrolist.shared.generated.resources.account_retry_cleanup
 import com.metrolist.shared.generated.resources.account_unlock_keyring
 import com.metrolist.shared.generated.resources.account_update_available
 import com.metrolist.shared.generated.resources.account_webview_remove_failed
+import com.metrolist.shared.generated.resources.account_windows_restore_pending
 import com.metrolist.shared.settings.Settings
 import com.metrolist.shared.settings.desktopKeyringPromptClosed
 import com.metrolist.shared.settings.requestDesktopKeyringPrompt
@@ -127,6 +128,7 @@ fun AccountMenu(onDismiss: () -> Unit) {
                         stringResource(
                             when {
                                 !credentialsPending -> Res.string.account_keyring_save_required
+                                OsUtil.isWindows -> Res.string.account_windows_restore_pending
                                 OsUtil.isLinux -> Res.string.account_linux_keyring_required
                                 else -> Res.string.account_keyring_required
                             },
```

**File**: `desktopApp/src/jvmTest/kotlin/com/metrolist/desktop/backup/DesktopBackupRestoreManagerTest.kt` (modified, +223/-0)
```diff
@@ -9,6 +9,7 @@ import com.metrolist.shared.backup.BACKUP_SETTINGS_ENTRY
 import com.metrolist.shared.backup.BackupArchiveLimits
 import com.metrolist.shared.backup.BackupManifest
 import com.metrolist.shared.backup.BackupPlatform
+import com.metrolist.shared.backup.LEGACY_SETTINGS_ENTRY
 import com.metrolist.shared.db.StoredHistoryPlay
 import com.metrolist.shared.db.entities.Event
 import com.metrolist.shared.db.entities.SongEntity
@@ -143,6 +144,177 @@ class DesktopBackupRestoreManagerTest {
         assertContentEquals(damaged, preserved.readBytes())
     }
 
+    @Test
+    fun portableRestoreKeepsStagedLoginsInSeparateUserAndCopyDirectories() {
+        val profile = File(root, "profile")
+        val otherProfile = File(root, "other-profile")
+        val manager = DesktopBackupRestoreManager
+        val copy = manager.restoreDirectory(profile, "first")
+        val archive = File(root, "settings.zip")
+        val settings = Settings.shared
+        settings.innerTubeCookie = "staged"
+        ZipOutputStream(archive.outputStream()).use { zip ->
+            zip.putNextEntry(ZipEntry(BACKUP_SETTINGS_ENTRY))
+            zip.write(Json.encodeToString(settings.exportBackupSettings()).encodeToByteArray())
+            zip.closeEntry()
+        }
+        settings.innerTubeCookie = "current"
+        manager.restoreDirOverride = copy
+        manager.stageRestore(archive).getOrThrow()
+        assertTrue(File(copy, BACKUP_SETTINGS_ENTRY).canonicalFile.toPath().startsWith(profile.canonicalFile.toPath()))
+        for (other in listOf(
+            manager.restoreDirectory(profile, null),
+            manager.restoreDirectory(profile, "second"),
+            manager.restoreDirectory(otherProfile, "first"),
+        )) {
+            manager.restoreDirOverride = other
+            assertFalse(manager.applyPendingRestore(settings) { error("no database") })
+            assertEquals("current", settings.innerTubeCookie)
+        }
+        manager.restoreDirOverride = copy
+        assertTrue(manager.applyPendingRestore(settings) { error("no database") })
+        assertEquals("staged", settings.innerTubeCookie)
+    }
+
+    @Test
+    fun portableUpgradeDiscardsExtractedCredentialsWithoutImportingThemOrFollowingLinks() {
+        val portable = File(root, ".metrolist")
+        val legacy = File(portable, "state/metrolist/pending-restore").apply { mkdirs() }
+        val backups = File(root, "backups").apply { mkdirs() }
+        val archive = File(backups, "backup.zip").apply { writeText("original backup") }
+        val otherSettings = File(backups, BACKUP_SETTINGS_ENTRY).apply { writeText("unrelated") }
+        val settings = Settings.shared
+        settings.innerTubeCookie = "old"
+        File(legacy, BACKUP_SETTINGS_ENTRY).writeText(Json.encodeToString(settings.exportBackupSettings()))
+        File(legacy, LEGACY_SETTINGS_ENTRY).writeText("legacy")
+        File(legacy, "previous-settings.json").writeText("previous")
+        File(legacy, ".previous-settings.123.tmp").writeText("partial")
+        File(legacy, "ready").writeText("1")
+        settings.innerTubeCookie = "current"
+
+        fun start() {
+            assertFalse(DesktopBackupRestoreManager.applyPendingRestore(settings, portableRoot = portable) { error("untrusted backup") })
+            assertEquals("current", settings.innerTubeCookie)
+            assertEquals("original backup", archive.readText())
+            assertEquals("unrelated", otherSettings.readText())
+        }
+        start()
+        assertFalse(legacy.exists())
+        if (Files.getFileStore(root.toPath()).supportsFileAttributeView("posix")) {
+            Files.createSymbolicLink(legacy.toPath(), backups.toPath())
+            try {
+                start()
+            } finally {
+                Files.deleteIfExists(legacy.toPath())
+            }
+        }
+    }
+
+    @Test
+    fun portableUpgradeRollsBackAnUnverifiedReplacementBeforeDiscardingLegacySettings() {
+        val portable = File(root, ".metrolist")
+        val legacy = File(portable, "state/metrolist/pending-restore").apply { mkdirs() }
+        File(legacy, "ready").writeText("1")
+        File(legacy, "database-preserved").writeText("1")
+        File(legacy, "previous-settings.json").writeText("another profile")
+        database.parentFile.mkdirs()
+        database.writeText("unverified replacement")
+        File(database.path + "-shm").writeText("replacement shm")
+        val original = File(database.path + ".restore-backup").apply { writeText("original database") }
+        val wal = File(database.path + ".restore-backup-wal").apply { writeText("original wal") }
+        val settings = Settings.shared
+        settings.innerTubeCookie = "current"
+
+        val blocked = File(database.path + "-wal").apply { mkdir() }
+        val lock = File(blocked, "locked").apply { writeText("busy") }
+        assertFailsWith<IOException> {
+            DesktopBackupRestoreManager.applyPendingRest
```

**File**: `docs/desktop.md` (modified, +10/-2)
```diff
@@ -251,11 +251,19 @@ Startup must not wait for the XDG desktop portal, because a stuck portal service
 
 At startup, `PortableMode` looks for `portable.txt` next to the launcher: the AppImage file, `Metrolist.app` bundle or executable. When it exists, `XdgUtils` maps the data, cache, state and config homes to `data`, `cache`, `state` and `config` under a `.metrolist` directory beside that file. The animated artwork cache and the JavaCPP cache follow the same root on every OS. WebView profiles stay in the user profile because the login WebView keeps Google cookies there. The directory must be writable. Download, custom download directory, song cache and custom cover paths saved under another location or copy of `.metrolist`, such as another drive letter, are remapped to the current one when read. The Discord callback desktop entry, URI handler registration, Windows app identity, the JVM CDS cache and OS credential protection stay with the system and user account. Portable copies keep their secrets file in the user's `$XDG_STATE_HOME/metrolist`, defaulting to `~/.local/state/metrolist`, as `secrets-portable-<digest>.properties`, where the digest is the SHA-256 of the `.metrolist` path. The Linux journal and the fallback stores used while a keyring is unavailable hold plaintext, and portable media may not enforce owner-only access. On Linux the keyring entry uses the same digest. Moving the directory requires signing in again. On every OS, credentials do not carry over to another computer or user account.
 
+Portable copies stage restores under the same user state directory in `metrolist/portable-<digest>/pending-restore`. Imported settings and rollback snapshots can contain credentials. They stay with the user and copy that started the restore. The live database and its recovery marker stay together on the portable drive. If another profile opens the drive during an interrupted restore, it can recover the original database and sidecars. The initiating profile finishes its own settings rollback when it next opens the drive.
+
+If an older version stopped after replacing the database, Metrolist recovers the original database and its sidecars. It deletes the old staged credentials without importing them, even if database recovery needs another attempt. If a file is locked, Metrolist retries on the next launch. Select the original backup again to restart an unfinished restore.
+
+Metrolist skips cleanup if `.metrolist` or any directory in `.metrolist/state/metrolist/pending-restore` is a symbolic link or junction. Check the original staging location for extracted settings and rollback snapshots that may still contain credentials.
+
 ## Credentials and settings files
 
 `shared/src/desktopMain/kotlin/com/metrolist/shared/settings/PlatformSettings.desktop.kt` owns settings persistence. Public preferences use `$XDG_CONFIG_HOME/metrolist/settings.properties`, defaulting to `~/.config/metrolist/settings.properties`. A complete pending snapshot takes precedence after failed replacement. See [corrupt-file recovery](crash-recovery.md#settings-recovery).
 
-Windows protects credentials with DPAPI. A failed read is retried for 300 ms. If the file still cannot be opened, Metrolist leaves it untouched, blocks writes to it and starts signed out until the next launch. macOS uses AES-GCM with a Keychain key. An unavailable Keychain is retried; never replace an existing encrypted file with plaintext. Authentication failure preserves a unique encrypted backup. Only the original key can decrypt it.
+Windows protects credentials with DPAPI. Metrolist retries file access for 300 ms. If the file is locked or DPAPI cannot decrypt it, Metrolist keeps the file in place and retries in the background. The account and playback resume when the credentials become available. A new YouTube sign-in checks the old file again. If Windows can read the file but still cannot decrypt it, Metrolist saves an encrypted backup before replacing it. Background updates cannot replace an unreadable file.
+
+macOS uses AES-GCM with a Keychain key. An unavailable Keychain is retried; never replace an existing encrypted file with plaintext. Authentication failure preserves a unique encrypted backup. Only the original key can decrypt it.
 
 Linux uses the credential backend selected by libsecret. Inside Flatpak, the Secret portal can select an encrypted app keyring file. Reads, writes and verification use that backend without querying the host Secret Service. When libsecret selects Secret Service, duplicate selection and collection locking checks still apply. Missing tools, locked collections, timeouts and failed reads leave recovery pending. They do not imply sign-out. The account menu explains that a running, unlocked keyring and the package providing `secret-tool` are needed instead of showing an indefinite loading indicator. Recovery retries automatically without restart.
 
@@ -340,6 +348,6 @@ A useful report also includes the app version, the song's YouTub
```

**File**: `docs/innertube.md` (modified, +1/-1)
```diff
@@ -97,7 +97,7 @@ Mobile API library shelves show saved music albums while podcast shelves remain
 
 Home cache identity respects account, locale and browse policy. Visitor publication must pass InnerTubeX's session compatibility check before accepting an in-flight response.
 
-Authenticated Home, playlist, shelf and podcast requests reject signed-out responses before publishing or caching their content. YouTube Music can report this through `responseContext.serviceTrackingParams`, with `GFEEDBACK`'s `logged_in` set to `0`, without the older `mainAppWebResponseContext.loggedOut` field. A rejected response rechecks the account menu. Every signed-in request that gets a 401 uses the same verification policy, including the account list, votes and playlist edits. The account menu has to refuse the session twice, one second apart, before the user is signed out. A working account or an unavailable account check retains the session. So does Google's HTML 403 page, which blocks a network address, not an account. The stored credentials stay in place until the user signs in again or signs out. Intentionally anonymous browsing still accepts signed-out feeds.
+Authenticated Home, playlist, shelf and podcast requests reject signed-out responses before publishing or caching their content. YouTube Music can report this through `responseContext.serviceTrackingParams`, with `GFEEDBACK`'s `logged_in` set to `0`, without the older `mainAppWebResponseContext.loggedOut` field. A rejected response rechecks the account menu. Every signed-in request that gets a 401 uses the same verification policy, including the account list, votes and playlist edits. The account menu must return a 401 or an explicit signed-out response twice, one second apart, before Metrolist ends the active session. An unavailable account check or a 403 keeps the session. YouTube can deny a request while the account is still signed in. The stored credentials stay in place until the user signs in again or signs out. Intentionally anonymous browsing still accepts signed-out feeds.
 
 Home diagnostics record HTTP status, whether login was requested, credential and visitor presence, region override and shelf counts. They omit credentials and content. A generic feed alone does not establish that YouTube treated a request as signed out.
 
```

**File**: `shared/src/commonMain/composeResources/values/strings.xml` (modified, +2/-0)
```diff
@@ -767,6 +767,7 @@
     <string name="backup_create_failed">Couldn\u0027t create backup</string>
     <!-- Translators: Error message about restore in the Backup & Restore. -->
     <string name="restore_failed">Failed to restore backup</string>
+    <string name="restore_credentials_recovering">Wait for Metrolist to recover your saved logins before restoring another backup.</string>
 
     <!-- Translators: Imperative action label for dismiss in the playlist import and integration settings. -->
     <string name="dismiss">Dismiss</string>
@@ -4000,6 +4001,7 @@
     <string name="account_logout_message">You will be signed out of your YouTube Music account on this device. Downloaded and local content will remain available.</string>
     <!-- Translators: Imperative action label for sign in in the account menu. -->
     <string name="account_sign_in">Sign in</string>
+    <string name="account_windows_restore_pending">Metrolist is retrying your saved logins. If Windows still cannot decrypt them when you sign in again, Metrolist will back them up and start a new file.</string>
     <string name="account_keyring_required">Unlock your system keyring to restore your account.</string>
     <string name="account_linux_keyring_required">To restore your account, install secret-tool (libsecret) and unlock your keyring.</string>
     <!-- Translators: Account menu message after the user closed the prompt to unlock or create the system keyring. -->
```

**File**: `shared/src/commonMain/kotlin/com/metrolist/shared/api/YouTubeRepository.kt` (modified, +3/-8)
```diff
@@ -118,9 +118,6 @@ import io.ktor.client.plugins.ResponseException
 import io.ktor.client.request.get
 import io.ktor.client.statement.HttpResponse
 import io.ktor.client.statement.bodyAsChannel
-import io.ktor.http.ContentType
-import io.ktor.http.HttpStatusCode
-import io.ktor.http.contentType
 import io.ktor.http.isSuccess
 import io.ktor.utils.io.ByteReadChannel
 import io.ktor.utils.io.cancel
@@ -418,18 +415,16 @@ class YouTubeRepository(
         val response = innerTube.accountMenu(YouTubeClient.WEB_REMIX)
         requireCurrentSession(session)
         val status = response.status
-        // Google blocks a network address with an HTML 403 page, which says nothing about the account.
-        val addressBlocked = status == HttpStatusCode.Forbidden && response.contentType()?.match(ContentType.Text.Html) == true
         YtLogger.w(
             TAG,
-            "Account menu status=${status.value} addressBlocked=$addressBlocked authUser=${session.authUser} " +
+            "Account menu status=${status.value} authUser=${session.authUser} " +
                 "hasDataSyncId=${!session.dataSyncId.isNullOrBlank()}",
         )
         val authenticated = innerTube.hasSapCookieAuth(session)
         if (!status.isSuccess()) {
             response.bodyAsChannel().cancel()
-            val rejected =
-                !addressBlocked && isExpiredYouTubeSessionResponse(status.value, authenticated, forbiddenExpiresSession = true)
+            // A 403 can deny this request even when the account is still signed in.
+            val rejected = isExpiredYouTubeSessionResponse(status.value, authenticated)
             return AccountMenu(body = null, rejection = "HTTP ${status.value}".takeIf { rejected })
         }
         val body = response.bodyAsTextLimited(SMALL_RESPONSE_LIMIT)
```

---

### Incident Patch 2: `37b42e29` (2026-12-29)
**Commit Message**: fix(player): pause live streams when the sleep timer expires (#7085)

* fix(player): pause live streams when the sleep timer expires

* fix(ios): import the live song check for the sleep timer

* fix(ios): honor sleep timer expiry while a stream loads

* fix(ios): preserve sleep timer behavior across playback reloads

* fix(player): recheck live status when a track finishes loading

* fix(desktop): recheck the sleep timer when the current track changes

* fix(player): check the active playback route when the sleep timer expires

**File**: `androidApp/src/main/kotlin/com/metrolist/android/playback/MusicService.kt` (modified, +2/-1)
```diff
@@ -875,7 +875,8 @@ class MusicService :
                                 queue.copy(hasQueueContinuation = page?.hasMore == true)
                             },
                         pausePlayback = { media3Player?.pause() },
-                        hasRemotePlaybackRoute = { castManager.state.value.isConnected || AndroidDeviceConnect.manager.remote.isFollowing },
+                        castState = castManager.state,
+                        isFollowing = { AndroidDeviceConnect.manager.remote.isFollowing },
                         isFadeOutEnabled = { sleepTimerController.state.value.fadeOut },
                     ) {
                         transitions.cancelAndroidCrossfade()
```

**File**: `androidApp/src/main/kotlin/com/metrolist/android/playback/MusicSleepTimerPlayer.kt` (modified, +17/-3)
```diff
@@ -1,31 +1,45 @@
 package com.metrolist.android.playback
 
+import com.metrolist.shared.cast.CastState
 import com.metrolist.shared.playback.MusicQueueState
 import com.metrolist.shared.playback.SleepTimerPlayer
+import com.metrolist.shared.playback.isLiveForSleepTimer
 import kotlinx.coroutines.ExperimentalCoroutinesApi
 import kotlinx.coroutines.delay
 import kotlinx.coroutines.flow.Flow
+import kotlinx.coroutines.flow.StateFlow
 import kotlinx.coroutines.flow.combine
+import kotlinx.coroutines.flow.distinctUntilChanged
+import kotlinx.coroutines.flow.map
 import kotlinx.coroutines.flow.transformLatest
 
 internal class MusicSleepTimerPlayer(
     private val player: AndroidPlaybackPlayer,
     override val queueState: Flow<MusicQueueState>,
     private val pausePlayback: () -> Unit,
-    private val hasRemotePlaybackRoute: () -> Boolean = { false },
+    private val castState: StateFlow<CastState>,
+    private val isFollowing: () -> Boolean,
     private val isFadeOutEnabled: () -> Boolean,
     private val cancelCrossfade: () -> Unit,
 ) : SleepTimerPlayer {
     override val isAvailable: Boolean
-        get() = player.currentSong.value != null || hasRemotePlaybackRoute()
+        get() = player.currentSong.value != null || castState.value.isConnected || isFollowing()
+    override val isLiveStream: Boolean
+        get() = !castState.value.isConnected && player.currentSong.value.isLiveForSleepTimer(player.currentPlaybackResource.value)
     override val currentPositionMs: Long
         get() = player.getRealtimePositionMs()
     override val durationMs: Long
         get() = player.duration.value
 
     @OptIn(ExperimentalCoroutinesApi::class)
     override val playbackProgress =
-        combine(player.currentPosition, player.duration, player.isPlaying) { _, _, playing -> playing }
+        combine(
+            player.currentPosition,
+            player.duration,
+            player.isPlaying,
+            player.currentPlaybackResource,
+            castState.map { it.isConnected }.distinctUntilChanged(),
+        ) { _, _, playing, _, _ -> playing }
             .transformLatest { playing ->
                 emit(currentPositionMs to durationMs)
                 if (playing && isFadeOutEnabled()) {
```

**File**: `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/state/playback/PlayerState.kt` (modified, +15/-1)
```diff
@@ -4682,6 +4682,13 @@ object PlayerState {
         sleepTimerEnabled = true
     }
 
+    private fun isLiveForSleepTimer(): Boolean {
+        // Cast only accepts finite files. During a local switch the resource can arrive before the song.
+        if (castManager.state.value.isConnected) return false
+        val resource = player.currentPlaybackResource.value ?: return false
+        return resource.isLive && resource.videoId == player.currentSong.value?.id
+    }
+
     fun startSleepTimer(
         durationMs: Long,
         stopAfterCurrentSong: Boolean,
@@ -4709,6 +4716,13 @@ object PlayerState {
             sleepTimerTimeLeftMs.value = 0L
             sleepTimerJob =
                 scope.launch {
+                    if (!stopAtEndOfPlaylist) {
+                        launch {
+                            merge(player.currentSong, player.currentPlaybackResource, castManager.state).first { isLiveForSleepTimer() }
+                            setPlaybackPlaying(false)
+                            clearSleepTimer()
+                        }
+                    }
                     endOfSongSleepTimerProgress(playbackPosition, playbackDuration, player.playbackSpeed).collect { (remaining, gain) ->
                         sleepTimerTimeLeftMs.value = remaining ?: 0L
                         if (fadeOut) applySleepTimerGain(gain)
@@ -4729,7 +4743,7 @@ object PlayerState {
                     applyGain = ::applySleepTimerGain,
                     finishCurrentSong = finishCurrentSong,
                 )
-                if (finishCurrentSong) {
+                if (finishCurrentSong && !isLiveForSleepTimer()) {
                     startSleepTimer(0L, stopAfterCurrentSong = true, fadeOut = fadeOut)
                 } else {
                     if (castManager.state.value.isConnected) {
```

**File**: `shared/src/commonMain/kotlin/com/metrolist/shared/playback/SleepTimerController.kt` (modified, +14/-1)
```diff
@@ -1,5 +1,8 @@
 package com.metrolist.shared.playback
 
+import com.metrolist.shared.model.SongItem
+import com.metrolist.shared.model.isLive
+import com.metrolist.shared.youtube.playback.PlaybackResource
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.Job
 import kotlinx.coroutines.flow.Flow
@@ -33,8 +36,13 @@ fun MusicQueueState.isAtPlaylistEnd(): Boolean =
         currentIndex in entries.indices &&
         entries.subList(currentIndex + 1, entries.size).all { it.song.queueSourceTitle.isRecommendationGeneratedQueueSource() }
 
+// A former live stream can still be marked live in the queue after it becomes a recording.
+fun SongItem?.isLiveForSleepTimer(resource: PlaybackResource?): Boolean =
+    resource?.takeIf { it.videoId == this?.id }?.isLive ?: (this?.isLive == true)
+
 interface SleepTimerPlayer {
     val isAvailable: Boolean
+    val isLiveStream: Boolean
     val currentPositionMs: Long
     val durationMs: Long
     val playbackProgress: Flow<Pair<Long, Long>>
@@ -104,7 +112,7 @@ open class SleepTimerController(
                     _state.value = _state.value.copy(remainingMs = remainingMs)
                     if (!finishCurrentSong) updateFade(remainingMs)
                     if (remainingMs == 0L) {
-                        if (finishCurrentSong) {
+                        if (finishCurrentSong && !player.isLiveStream) {
                             stopAfterCurrentSong(_state.value.fadeOut)
                         } else {
                             player.pause()
@@ -198,6 +206,11 @@ open class SleepTimerController(
         timerJob =
             scope.launch {
                 player.playbackProgress.collect { (position, duration) ->
+                    // A pending track can be identified as live only after the deadline.
+                    if (!stopAtEndOfPlaylist && player.isLiveStream) {
+                        onEndOfMediaItem()
+                        return@collect
+                    }
                     val remaining = if (duration > 0L) (duration - position).coerceAtLeast(0L) else null
                     _state.value = _state.value.copy(remainingMs = remaining)
                     updateFade(remaining)
```

**File**: `shared/src/iosMain/kotlin/com/metrolist/shared/playback/IosPlaybackController.kt` (modified, +25/-8)
```diff
@@ -849,7 +849,11 @@ internal class IosPlaybackController(
     private val sleepTimerPlayer =
         object : SleepTimerPlayer {
             override val isAvailable: Boolean
-                get() = player.currentSong.value != null
+                get() = pendingPlayback.value != null || player.currentSong.value != null
+            override val isLiveStream: Boolean
+                get() =
+                    !castOwnsPlayback &&
+                        (pendingPlayback.value?.song ?: player.currentSong.value).isLiveForSleepTimer(player.currentPlaybackResource.value)
             override val currentPositionMs: Long
                 get() = currentPositionMs()
             override val durationMs: Long
@@ -862,8 +866,8 @@ internal class IosPlaybackController(
             override var pauseAtEndOfMediaItems: Boolean = false
 
             override fun pause() {
+                pendingPlayback.value = pendingPlayback.value?.copy(startPlaying = false)
                 if (castOwnsPlayback) {
-                    pendingPlayback.value = pendingPlayback.value?.copy(startPlaying = false)
                     scope.launch { castManager.pause() }
                 } else {
                     player.pause()
@@ -1336,7 +1340,13 @@ internal class IosPlaybackController(
                 player.cancelCrossfadeTransition()
                 val pending = pendingPlayback.value
                 if (pending != null) {
-                    requestPlayback(pending.song, pending.queue, pending.index, pending.startPositionMs)
+                    requestPlayback(
+                        pending.song,
+                        pending.queue,
+                        pending.index,
+                        pending.startPositionMs,
+                        startPlaying = pending.startPlaying,
+                    )
                     return@collect
                 }
                 val song = player.currentSong.value ?: return@collect
@@ -3252,9 +3262,18 @@ internal class IosPlaybackController(
                         if (generation != requestGeneration || !shouldCommit() || !deviceAudioOutputEnabled) return@launch
                         pendingPlayback.value = pendingPlayback.value?.copy(startPositionMs = position)
                     }
-                    var pending = pendingPlayback.value?.takeIf { it.generation == generation } ?: return@launch
-                    player.play(song, resource, startPlaying = pending.startPlaying, startPositionMs = pending.startPositionMs)
-                    while (player.loadError.value != null) {
+                    var pending: PendingPlayback
+                    while (true) {
+                        pending = pendingPlayback.value?.takeIf { it.generation == generation } ?: return@launch
+                        // The timer may have expired before the resolver identified a live stream.
+                        val timer = sleepTimerController.state.value
+                        if (resource.isLive && timer.stopAfterCurrentSong && !timer.stopAtEndOfPlaylist) {
+                            sleepTimerController.cancel()
+                            pending = pending.copy(startPlaying = false)
+                            pendingPlayback.value = pending
+                        }
+                        player.play(song, resource, startPlaying = pending.startPlaying, startPositionMs = pending.startPositionMs)
+                        if (player.loadError.value == null) break
                         val failure = player.audioCaptureFailure?.takeIf { it.resource === resource } ?: break
                         if (!audioRecovery.retry(failure)) break
                         if (failure.shouldExcludeProfile) reportAudioCaptureFailure(failure)
@@ -3266,8 +3285,6 @@ internal class IosPlaybackController(
                             )
                         currentCoroutineContext().ensureActive()
                         if (generation != requestGeneration || !shouldCommit() || !deviceAudioOutputEnabled) return@launch
-                        pending = pendingPlayback.value?.takeIf { it.generation == generation } ?: return@launch
-                        player.play(song, resource, startPlaying = pending.startPlaying, startPositionMs = pending.startPositionMs)
                     }
                     check(player.loadError.value == null) { "iOS player rejected playback resource" }
                     player.editQueue { restore(pending.queueSnapshot) }
```

---

### Incident Patch 3: `4d7ad143` (2026-12-30)
**Commit Message**: fix(downloads): resume interrupted queues after leaving the app (#7099)

**File**: `androidApp/src/main/kotlin/com/metrolist/android/App.kt` (modified, +11/-2)
```diff
@@ -577,8 +577,17 @@ class App :
                 if (Settings.shared.autoDownloadOnLike) get<SongDownloadManager>().download(song)
             }
         }
-        get<CoroutineScope>().launch(Dispatchers.IO) {
-            if (get<SongDownloadManager>().hasRunnableDownloads()) DownloadService.start(this@App)
+        get<CoroutineScope>().launch(Dispatchers.Main.immediate) {
+            val downloads = get<SongDownloadManager>()
+            // Android can deny a background start or end the data sync service at its time limit.
+            ProcessLifecycleOwner
+                .get()
+                .lifecycle.currentStateFlow
+                .map { it.isAtLeast(Lifecycle.State.STARTED) }
+                .distinctUntilChanged()
+                .collect { visible ->
+                    if (visible && downloads.hasRunnableDownloads()) DownloadService.start(this@App)
+                }
         }
     }
 
```

**File**: `androidApp/src/main/kotlin/com/metrolist/android/playback/DownloadService.kt` (modified, +29/-58)
```diff
@@ -11,26 +11,43 @@ import androidx.core.content.ContextCompat
 import com.metrolist.android.App
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.Dispatchers
-import kotlinx.coroutines.Job
 import kotlinx.coroutines.SupervisorJob
 import kotlinx.coroutines.cancel
+import kotlinx.coroutines.channels.Channel
 import kotlinx.coroutines.isActive
 import kotlinx.coroutines.launch
+import kotlinx.coroutines.withContext
 import org.koin.core.context.GlobalContext
 import timber.log.Timber
 
 class DownloadService : Service() {
     private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.IO)
     private val manager: SongDownloadManager by lazy { GlobalContext.get().get() }
-    private val drainLock = Any()
-    private var drainJob: Job? = null
-    private var drainRequested = false
-    private var latestStartId = 0
+    private val starts = Channel<Int>(Channel.CONFLATED)
     private var foregroundStarted = false
 
     override fun onCreate() {
         super.onCreate()
-        if (!(application as App).infrastructureReady) stopSelf()
+        val app = application as App
+        if (!app.ensureBoundServiceInfrastructure()) {
+            stopSelf()
+            return
+        }
+        serviceScope.launch {
+            app.startup.await()
+            manager.resetInterruptedDownloads()
+            for (startId in starts) {
+                while (isActive && manager.processNext()) {
+                }
+                manager.flushQueue()
+                withContext(Dispatchers.Main.immediate) {
+                    // A more recent start keeps the service alive for the next pass.
+                    if (stopSelfResult(startId)) {
+                        ServiceCompat.stopForeground(this@DownloadService, ServiceCompat.STOP_FOREGROUND_REMOVE)
+                    }
+                }
+            }
+        }
     }
 
     override fun onStartCommand(
@@ -40,8 +57,9 @@ class DownloadService : Service() {
     ): Int {
         if (!(application as App).infrastructureReady) return START_NOT_STICKY
         // Every startForegroundService() call needs its own startForeground(), even while already in the foreground.
-        if (enterForeground()) drainQueue(startId)
-        return START_NOT_STICKY
+        if (!enterForeground()) return START_NOT_STICKY
+        starts.trySend(startId)
+        return START_STICKY
     }
 
     private fun enterForeground(): Boolean {
@@ -55,10 +73,7 @@ class DownloadService : Service() {
             foregroundStarted = true
         } catch (e: RuntimeException) {
             Timber.tag(TAG).w(e, "foreground download quota is unavailable")
-            if (!foregroundStarted) {
-                manager.onServiceUnavailable()
-                stopSelf()
-            }
+            if (!foregroundStarted) stopSelf()
         }
         return foregroundStarted
     }
@@ -69,7 +84,7 @@ class DownloadService : Service() {
         startId: Int,
         fgsType: Int,
     ) {
-        manager.onServiceUnavailable()
+        serviceScope.cancel()
         ServiceCompat.stopForeground(this, ServiceCompat.STOP_FOREGROUND_REMOVE)
         stopSelf()
     }
@@ -79,59 +94,15 @@ class DownloadService : Service() {
         super.onDestroy()
     }
 
-    private fun drainQueue(startId: Int) {
-        synchronized(drainLock) {
-            latestStartId = startId
-            if (drainJob?.isActive == true) {
-                drainRequested = true
-                return
-            }
-            drainRequested = false
-            drainJob =
-                serviceScope.launch {
-                    (application as App).startup.await()
-                    manager.resetInterruptedDownloads()
-                    var completedStartId = 0
-                    do {
-                        while (isActive && manager.processNext()) {
-                        }
-                    } while (
-                        synchronized(drainLock) {
-                            if (drainRequested) {
-                                drainRequested = false
-                                true
-                            } else {
-                                drainJob = null
-                                completedStartId = latestStartId
-                                false
-                            }
-                        }
-                    )
-                    manager.flushQueue()
-                    if (!manager.hasRunnableDownloads()) {
-                        if (stopSelfResult(completedStartId)) {
-                            ServiceCompat.stopForeground(this@DownloadService, ServiceCompat.STOP_FOREGROUND_REMOVE)
-                        }
-                    }
-                }
-        }
-    }
-
     companion object {
         private const val TAG = "DownloadService"
 
-        fun start(context: Context): Boolean =
+        fun start(context: Context) {
             try {
                 ContextCompat.startForegr
```

**File**: `androidApp/src/main/kotlin/com/metrolist/android/playback/SongDownloadManager.kt` (modified, +46/-39)
```diff
@@ -114,19 +114,14 @@ class SongDownloadManager(
         workerScope.launch {
             queueRestored.await()
             synchronized(queueLock) {
+                if (songId == null) cancellationRevision++
                 writeQueue(changeDownloadQueueState(readQueue(), songId, DownloadQueueState.PAUSED))
                 activeDownloads.values.filter { songId == null || it.songId == songId }.forEach { it.control.cancel() }
             }
+            persistence.flush()
             showAggregateNotification(force = true)
         }
 
-    internal fun onServiceUnavailable() {
-        synchronized(queueLock) {
-            writeQueue(changeDownloadQueueState(readQueue(), null, DownloadQueueState.PAUSED))
-            activeDownloads.values.forEach { it.control.cancel() }
-        }
-    }
-
     fun resumeAll() = resume(null)
 
     fun resume(songId: String?) =
@@ -144,10 +139,11 @@ class SongDownloadManager(
         workerScope.launch {
             queueRestored.await()
             synchronized(queueLock) {
-                // Automatic batches skip this song's CANCELLED entry. Only Cancel all invalidates the batch.
+                // Automatic batches skip this song's CANCELLED entry without dropping the other songs.
                 writeQueue(cancelDownloadQueue(readQueue(), song))
                 activeDownloads[song.id]?.control?.cancel()
             }
+            persistence.flush()
             showAggregateNotification(force = true)
         }
 
@@ -163,31 +159,27 @@ class SongDownloadManager(
         return audioCacheManager.clearDownloads()
     }
 
-    suspend fun download(song: SongItem): Boolean =
-        withContext(Dispatchers.IO) {
-            if (song.id.isBlank() || audioCacheManager.isDownloaded(song.id, readSpanProbe = true)) return@withContext false
-            val added = enqueue(listOf(song))
-            persistence.flush()
-            if (added == 0) return@withContext false
-            !hasRunnableDownloads() || DownloadService.start(context)
-        }
+    suspend fun download(song: SongItem): Boolean = downloadAll(listOf(song)) > 0
 
     suspend fun downloadAll(
         songs: List<SongItem>,
         playlistId: String? = null,
-    ): Int =
-        withContext(Dispatchers.IO) {
-            val downloadedIds = audioCacheManager.downloadedIds(songs.map { it.id })
-            val validSongs =
-                songs
-                    .filter { it.id.isNotBlank() }
-                    .distinctBy { it.id }
-                    .filterNot { it.id in downloadedIds }
-            val added = enqueue(validSongs, playlistId?.let(::trackedDownloadPlaylistId))
-            persistence.flush()
-            if (added > 0 && hasRunnableDownloads() && !DownloadService.start(context)) return@withContext 0
-            added
-        }
+    ): Int {
+        // Leaving the requesting screen must not cancel the queue write or service start.
+        val revision = synchronized(queueLock) { cancellationRevision }
+        return workerScope
+            .async {
+                queueRestored.await()
+                val observed = readQueue()
+                val downloadedIds = audioCacheManager.downloadedIds(songs.map { it.id })
+                enqueue(
+                    pendingPlaylistDownloads(songs, downloadedIds),
+                    revision,
+                    manualPlaylistId = playlistId?.let(::trackedDownloadPlaylistId),
+                    observed = observed,
+                )
+            }.await()
+    }
 
     suspend fun downloadMissing(
         songs: List<SongItem>,
@@ -239,12 +231,7 @@ class SongDownloadManager(
         withContext(Dispatchers.IO) {
             val downloadedIds = audioCacheManager.downloadedIds(songs.map { it.id })
             val missing = pendingPlaylistDownloads(songs, downloadedIds)
-            val added = enqueue(missing, subscription = subscription, syncRevision = revision)
-            if (added > 0) {
-                persistence.flush()
-                if (hasRunnableDownloads() && !DownloadService.start(context)) return@withContext 0
-            }
-            added
+            enqueue(missing, revision, subscription = subscription)
         }
 
     fun isTrackingPlaylist(playlistId: String): Boolean = DownloadedPlaylists.contains(playlistId)
@@ -254,6 +241,7 @@ class SongDownloadManager(
     internal suspend fun resetInterruptedDownloads() {
         queueRestored.await()
         synchronized(queueLock) {
+            if (readQueue().none { it.state == DownloadQueueState.RUNNING }) return
             writeQueue(
                 readQueue().map {
                     if (it.state == DownloadQueueState.RUNNING) {
@@ -280,6 +268,7 @@ class SongDownloadManager(
                 synchronized(queueLock) {
                     val next =
                         readQueue()
+                            .asSequence()
                             .filter { it.state == DownloadQueueState.QUEUED && it.
```

**File**: `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/storage/DownloadManager.kt` (modified, +16/-4)
```diff
@@ -245,6 +245,10 @@ object DownloadManager {
     // database, playback and the HTTP engine need them, so downloads get their own.
     private val downloadDispatcher = Dispatchers.IO.limitedParallelism(6, "Downloads")
     private val scope = CoroutineScope(downloadDispatcher + SupervisorJob())
+
+    // Finish accepted queue changes on exit without waiting for transfers or enrichment.
+    private val queueChanges = SupervisorJob(scope.coroutineContext[Job])
+    private val queueScope = CoroutineScope(Dispatchers.IO.limitedParallelism(1, "Download queue") + queueChanges)
     private val downloadSemaphore = Semaphore(6)
     private val transcodeSemaphore = Semaphore(2)
     private val enrichmentSemaphore = Semaphore(6)
@@ -931,7 +935,7 @@ object DownloadManager {
                 deferredDownloadBatches.add(requestIds)
                 downloadRequestGeneration to downloadRemovalRevision
             }
-        scope
+        queueScope
             .launch {
                 synchronized(metadataLock) {
                     if (released || generation != downloadRequestGeneration ||
@@ -1236,7 +1240,7 @@ object DownloadManager {
 
     fun retryAllFailedDownloads() {
         // Off the UI thread, because this saves the queue. It keeps the completed count.
-        scope.launch {
+        queueScope.launch {
             synchronized(metadataLock) {
                 startDownloads(pendingSongs.filterKeys { _downloadStates.value[it] == DownloadState.FAILED }.values)
             }
@@ -1263,14 +1267,20 @@ object DownloadManager {
                     songIds.filterTo(mutableSetOf()) {
                         _downloadStates.value[it] == DownloadState.QUEUED || _downloadStates.value[it] == DownloadState.DOWNLOADING
                     }
+                val deferred = songIds.filter { id -> !isDownloaded(id) && deferredDownloadBatches.any { id in it } }
+                if (deferred.isNotEmpty()) {
+                    val revision = ++downloadRemovalRevision
+                    deferred.forEach { downloadRemovalRevisions[it] = revision }
+                }
                 if (unfinished.isNotEmpty()) deleteStoredDownloads(unfinished)
+                if (stoppedDownloadIds.addAll(unfinished + deferred)) saveStoppedDownloadIds()
             }
         }
 
     fun deleteDownload(songId: String) = deleteDownloads(listOf(songId))
 
     fun deleteDownloads(songIds: Collection<String>) {
-        scope.launch {
+        queueScope.launch {
             try {
                 deleteDownloadsAndAwait(songIds)
             } catch (e: CancellationException) {
@@ -1351,7 +1361,9 @@ object DownloadManager {
         }
     }
 
-    fun release() {
+    suspend fun release() {
+        queueChanges.complete()
+        queueChanges.join()
         synchronized(metadataLock) {
             released = true
             activeJobs.values.forEach { it.cancel() }
```

**File**: `docs/audio-cache.md` (modified, +5/-1)
```diff
@@ -24,6 +24,10 @@ The song cache total includes these copies, and clearing the song cache deletes
 
 Restore download queues before accepting mutations or draining work. Retain completed files when a later transfer or metadata write fails. Preserve existing destinations during replacement and migration. Reconcile missing files without replacing complete remote playlist membership with an offline snapshot.
 
+Android runs downloads in a foreground service that survives closing the activity. If Android kills the process, it can restart the service. When Android denies a start or ends background data sync, queued songs resume the next time the app comes to the foreground. Force-stopping the app requires opening it again.
+
+iOS requests background time while the queue runs. When that time expires, the app cancels the current transfer and retries it on return. After termination, the app restores the queue on launch. Paused and cancelled songs stay stopped on both mobile platforms. An interrupted song can restart from the beginning.
+
 Android downloads allow up to three resource attempts. Desktop also allows three, but a client that YouTube refuses for the first time does not count, so every remaining client gets a try. HTTP rejections reach the stream resolver so it can exclude failed profiles and refresh rejected attestation. SABR downloads on Android and desktop report every attestation rejection to the resolver, also for streams that never had a token, and invalidate attestation before returning the rejection to the retry loop. After a web-token rejection, Android retries use automatic client selection so tokenless audio remains reachable.
 
 Android retries cancellation from an individual stream request while the download worker remains active. Exhausted attempts mark the song failed and let the queue continue. Pause and Cancel also interrupt pending stream resolution. The application event log records download starts and failures.
@@ -48,7 +52,7 @@ Desktop appends each finished download to `downloads-journal.jsonl` instead of r
 
 When YouTube refuses the network with HTTP 429 or a block page, desktop downloads wait and try again every 15 seconds. The songs stay in the queue.
 
-Desktop saves pending song requests before starting transfers. On restart, interrupted requests resume through the normal bounded retry path. Failed requests retain their Retry and Dismiss actions across restart only if they were saved; unsaved failures exist only in memory. Completed songs remain in the download catalog. Stop, Dismiss and removal clear the saved requests when their writes succeed. Stop still cancels work in the current process when writes fail, but requests may return after restart if both the queue rewrite and stopped-ID save fail. This preserves batch progress; an interrupted song's partial audio still downloads again from the beginning.
+Desktop saves pending song requests before starting transfers. A normal exit waits for pending queue changes and cancels transfers. On restart, interrupted requests resume through the normal bounded retry path. Failed requests retain their Retry and Dismiss actions across restart only if they were saved; unsaved failures exist only in memory. Completed songs remain in the download catalog. Stop, Dismiss and removal clear the saved requests when their writes succeed. Stop still cancels work in the current process when writes fail, but requests may return after restart if both the queue rewrite and stopped-ID save fail. This preserves batch progress; an interrupted song's partial audio still downloads again from the beginning.
 
 If the desktop queue JSON is malformed, the app preserves it as a unique `download-queue-unreadable-*.json` file beside the queue and logs the filename before starting a fresh queue. Failed reads or failed preservation still block queue changes.
 
```

**File**: `shared/src/commonMain/kotlin/com/metrolist/shared/storage/IosDownloadQueue.kt` (modified, +6/-0)
```diff
@@ -27,6 +27,12 @@ internal class IosDownloadQueue(
 
     fun values(): List<IosDownloadQueueRequest> = requests.values.toList()
 
+    fun nextQueued(): IosDownloadQueueRequest? =
+        requests.values
+            .asSequence()
+            .filter { it.state == AudioDownloadState.QUEUED }
+            .minByOrNull { it.enqueuedAt }
+
     fun replace(queue: List<IosDownloadQueueRequest>) {
         requests.clear()
         queue.filterNot { it.state == AudioDownloadState.COMPLETED }.associateByTo(requests) { it.song.id }
```

**File**: `shared/src/iosMain/kotlin/com/metrolist/shared/storage/IosAudioDownloadManager.kt` (modified, +102/-69)
```diff
@@ -77,7 +77,9 @@ import platform.Foundation.NSFileSize
 import platform.Foundation.NSFileSystemFreeSize
 import platform.Foundation.NSFileType
 import platform.Foundation.NSFileTypeRegular
+import platform.Foundation.NSNotificationCenter
 import platform.Foundation.NSNumber
+import platform.Foundation.NSOperationQueue
 import platform.Foundation.NSSearchPathForDirectoriesInDomains
 import platform.Foundation.NSURL
 import platform.Foundation.NSURLIsExcludedFromBackupKey
@@ -88,6 +90,10 @@ import platform.Foundation.create
 import platform.Foundation.fileHandleForUpdatingAtPath
 import platform.Foundation.fileHandleForWritingAtPath
 import platform.Foundation.seekToFileOffset
+import platform.UIKit.UIApplication
+import platform.UIKit.UIApplicationDidBecomeActiveNotification
+import platform.UIKit.UIApplicationState
+import platform.UIKit.UIBackgroundTaskInvalid
 import kotlin.time.Clock
 
 @OptIn(ExperimentalForeignApi::class, BetaInteropApi::class)
@@ -128,7 +134,7 @@ class IosAudioDownloadManager(
     internal val playbackCache = IosPlaybackCache(httpClient, managerScope, onFilesChanged = ::invalidateStorageUsage)
     private val activeTransfers = mutableMapOf<String, Deferred<Unit>>()
     private val ready = CompletableDeferred<Unit>()
-    private var processor: Job? = null
+    private val queueStarts = Channel<Unit>(Channel.CONFLATED)
     private var started = false
     private lateinit var downloadQueue: IosDownloadQueue
     private var queuePersistenceJob: Job? = null
@@ -177,8 +183,9 @@ class IosAudioDownloadManager(
                     downloadQueue = IosDownloadQueue(Settings.shared.downloadQueueJson)
                     persistQueueLocked()
                     ready.complete(Unit)
-                    startProcessorLocked()
+                    queueStarts.trySend(Unit)
                 }
+                managerScope.launch(Dispatchers.Main) { runDownloadQueue() }
                 managerScope.launch {
                     for (request in storageUsageRefreshes) {
                         try {
@@ -294,7 +301,7 @@ class IosAudioDownloadManager(
                     }
                 }
             writeQueue(queue)
-            startProcessorLocked()
+            queueStarts.trySend(Unit)
         }
     }
 
@@ -614,98 +621,124 @@ class IosAudioDownloadManager(
             val enqueued = downloadQueue.enqueue(candidates, downloaded, observed, preserveBlockedRequests, now())
             if (enqueued > 0) {
                 persistQueueLocked()
-                startProcessorLocked()
+                queueStarts.trySend(Unit)
             }
             enqueued
         }
     }
 
-    private fun startProcessorLocked() {
-        if (managerJob.isActive && processor?.isActive != true) processor = managerScope.launch { processQueue() }
-    }
+    private suspend fun runDownloadQueue() {
+        val application = UIApplication.sharedApplication
+        val center = NSNotificationCenter.defaultCenter
+        var expired = false
+        val observer =
+            center.addObserverForName(UIApplicationDidBecomeActiveNotification, null, NSOperationQueue.mainQueue) {
+                queueStarts.trySend(Unit)
+            }
+        var task = UIBackgroundTaskInvalid
 
-    private suspend fun processQueue() {
-        val thisJob = currentCoroutineContext()[Job]
+        fun endTask() {
+            if (task == UIBackgroundTaskInvalid) return
+            application.endBackgroundTask(task)
+            task = UIBackgroundTaskInvalid
+        }
         try {
-            while (true) {
-                val next =
-                    queueMutex.withLock {
-                        val request =
-                            readQueue().filter { it.state == IosDownloadQueueState.QUEUED }.minByOrNull { it.enqueuedAt }
-                                ?: return
-                        updateRequestLocked(
-                            request.song.id,
-                            persistImmediately = false,
-                        ) { it.copy(state = IosDownloadQueueState.RUNNING, updatedAt = now(), lastError = null) }
-                        val transfer = managerScope.async(start = CoroutineStart.LAZY) { downloadWithRefresh(request.song) }
-                        activeTransfers[request.song.id] = transfer
-                        request to transfer
+            for (start in queueStarts) {
+                if (expired && application.applicationState == UIApplicationState.UIApplicationStateBackground) continue
+                if (queueMutex.withLock { downloadQueue.nextQueued() == null }) continue
+                expired = false
+                var active: Deferred<Unit>? = null
+                task =
+                    application.beginBackgroundTaskWithName("MetrolistDownloads") {
+                        expired = true
+                        active?.cancel()
+                        endTask()
                     }
                 try {
-                    next.secon
```

#### Recent Merged Pull Requests:
- **PR #7111** (2026-12-30): fix(player): shrink the cover on tap when restoring a canvas (@nyxiereal)
- **PR #7110** (2026-12-30): feat(player): preview and customize the mini player on Android and iOS (@nyxiereal)
- **PR #7109** (2026-12-30): fix(import): queue Spotify tracks and save progress in batches (@nyxiereal)
- **PR #7108** (2026-12-30): feat(android-auto): group search results and keep their order while scrolling (@nyxiereal)
- **PR #7106** (2026-12-30): feat(accessibility): add contrast, text size, motion and blur settings (@nyxiereal)
- **PR #7104** (2026-12-30): feat(widget): add a customizable mini player on Android and iOS (@nyxiereal)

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

## X. auth): restore Windows logins after temporary credential failures

**RULE**:
When implementing operations in `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/Main.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MetrolistGroup/Metrolist. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `db179b83`: auth): restore Windows logins after temporary credential failures. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `desktopApp/src/jvmMain/kotlin/com/metrolist/desktop/Main.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
        if (!settings.credentialsPending) {
        if (isLinux || settings.credentialsPending) {
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        if (!settings.credentialsPending || (!isLinux && !OsUtil.isMac)) {
        if (isLinux || OsUtil.isMac) {
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `db179b83` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
