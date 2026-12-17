# Domain B — Product Intelligence: Product Intelligence: meshtastic-meshtastic-android-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshtastic-meshtastic-android-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T20:41:12.503Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshtastic-meshtastic-android-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshtastic-meshtastic-android-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T20:41:12.503Z`  
> **Learning ID**: `LEARN-EVO-meshtastic-meshtastic-android-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain B (Product Intelligence)
- **Secondary Corroborating Domains**: G (Architecture Intelligence), K (Quality & Verification Intelligence), I (Content & Information Intelligence), H (Technical Construction Intelligence), M (Feedback & Evolution Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 64%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshtastic-meshtastic-android-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshtastic-meshtastic-android-learnings.md`  
> **Source**: github ([https://github.com/meshtastic/Meshtastic-Android](https://github.com/meshtastic/Meshtastic-Android))  
> **Source Version**: `8e0e5ed6`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-17T20:40:56.850Z  
> **Learning ID**: `learn-github-meshtastic-meshtastic-android`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): meshtastic/Meshtastic-Android

> **Canonical Artifact**: `07_PROJECT_LEARNING/meshtastic-meshtastic-android-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/meshtastic/Meshtastic-Android](https://github.com/meshtastic/Meshtastic-Android))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-17T20:40:56.843Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meshtastic/Meshtastic-Android`
- **Description**: Android application for Meshtastic
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1987 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/main/kotlin/org/meshtastic/app/MeshUtilApplication.kt`
```
/*
 * Copyright (c) 2026 Meshtastic LLC
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see <https://www.gnu.org/licenses/>.
 */
package org.meshtastic.app

import android.app.ActivityManager
import android.app.Application
import android.appwidget.AppWidgetProviderInfo
import android.content.Context
import android.os.Build
import android.os.StrictMode
import androidx.annotation.RequiresApi
import androidx.collection.intSetOf
import androidx.glance.appwidget.GlanceAppWidgetManager
import androidx.glance.appwidget.GlanceAppWidgetReceiver
import androidx.work.Configuration
import androidx.work.ExistingPeriodicWorkPolicy
import androidx.work.PeriodicWorkRequestBuilder
import androidx.work.WorkManager
import co.touchlab.kermit.Logger
import co.touchlab.kermit.Severity
import coil3.ImageLoader
import coil3.SingletonImageLoader
import dev.zacsweers.metro.createGraphFactory
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineExceptionHandler
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.TimeoutCancellationException
import kotlinx.coroutines.cancel
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch
import kotlinx.coroutines.runBlocking
import kotlinx.coroutines.withTimeout
import org.meshtastic.app.di.AndroidAppGraph
import org.meshtastic.app.di.AndroidAppMainAccessors
import org.meshtastic.core.common.ContextServices
import org.meshtastic.core.common.di.AppGraphHolder
import org.meshtastic.core.common.log.RoomPoolTimeoutLog
import org.meshtastic.core.resources.Res
import org.meshtastic.core.resources.discovery_interrupted_scan_restored
import org.meshtastic.core.resources.getStringSuspend
import org.meshtastic.core.service.worker.MeshLogCleanupWorker
import org.meshtastic.feature.widget.LocalStatsWidgetReceiver
import org.meshtastic.feature.widget.TelemetryWidgetReceiver
import kotlin.reflect.KClass
import kotlin.time.Duration.Companion.hours
import kotlin.time.Duration.Companion.seconds
import kotlin.time.toJavaDuration

/**
 * [android.app.ApplicationExitInfo.getDescription] reported by Android 17's per-app memory ceiling (zram-swap kill).
 */
private const val MEMORY_LIMITER_ANON_SWAP_REASON = "MemoryLimiter:AnonSwap"
private const val MEMORY_LIMITER_PREFS_NAME = "memory_limiter_exit_check"
private const val KEY_LAST_REPORTED_EXIT_TIMESTAMP = "last_reported_exit_timestamp"
private const val MEMORY_LIMITER_SCAN_DEPTH = 5

/**
 * The main application class for Meshtastic.
 *
 * This class creates the Metro dependency graph and initializes core application components.
 */
open class MeshUtilApplication :
    Application(),
    Configuration.Provider,
    SingletonImageLoader.Factory {

    // SupervisorJob alone only isolates siblings: a failed child still reaches the global uncaught
    // handler. These launches are best-effort background init, so report rather than escalate.
    private val applicationScopeExceptionHandler = CoroutineExceptionHandler { context, throwable ->
        Logger.e(throwable) { "Background application init failed in $context" }
    }

    @Suppress("InjectDispatcher") // built with the Application, before the dependency graph exists
    protected val applicationScope =
        CoroutineScope(SupervisorJob() + Dispatchers.Default + applicationScopeExceptionHandler)

    /**
     * False when this device can't load the bundled SQLite that every database open goes through. The graph is then
     * never created, and MainActivity shows only [UnsupportedDeviceScreen].
     */
    var isSupportedDevice: Boolean = true
        private set

    /** Null until [onCreate] builds it, and always null on an unsupported device. */
    var graph: AndroidAppGraph? = null
        internal set

    private val accessors: AndroidAppMainAccessors
        get() = checkNotNull(graph) { "The app graph is not created" }

    /** Supplies Coil's process-wide loader without retaining an Activity in its singleton factory. */
    override fun newImageLoader(context: Context): ImageLoader = accessors.imageLoader

    override fun onCreate() {
        super.onCreate()
        RoomPoolTimeoutLog.install()
        if (BuildConfig.DEBUG) enableDebugVmPolicy()
        ContextServices.app = this
        configureFlavorApplication(BuildConfig.APPLICATION_ID)

        val started =
            startGraph(
                sqliteLoads = { bundledSqliteLoads(load = ::loadBundledSqlite) },
                disableEntryPoints = { disableAppEntryPoints() },
                createGraph = ::createAppGraph,
                publish = {
                    graph = it
                    AppGraphHolder.graph = it
                    // A test may have installed its own WorkManager before the Application runs.
                    if (!WorkManager.isInitialized()) WorkManager.initialize(this, workManagerConfiguration)
                },
            )
        isSupportedDevice = started != null
        if (!isSupportedDevice) return

        startBackgroundInit()
    }

    /** Open so a test can build the graph with replaced bindings. */
    protected open fun createAppGraph(): AndroidAppGraph = createGraphFactory<AndroidAppGraph.Factory>().create(this)

    /** Open so a test can stand in for the device's linker; the host JVM has no `libsqliteJni.so` to load by name. */
    protected open fun loadBundledSqlite() = System.loadLibrary(BUNDLED_SQLITE_LIBRARY)

    /**
     * Launches the best-effort init that does not have to finish before the first Activity: re-enabling entry points a
     * failed SQLite load disabled, log cleanup, the previous-exit report, the widget preview, the active database, and
     * discovery-scan recovery. Open so a test can boot the real Application without any of it — chiefly the database,
     * whose connection is what makes an un-terminated Application unsafe.
     */
    protected open fun startBackgroundInit() {
        applicationScope.launch { restoreAppEntryPoints() }

        // Schedule periodic MeshLog cleanup. Off-main: WorkManager uses on-demand init here
        // (the startup provider is removed), so getInstance() opens WorkManager's Room DB.
        applicationScope.launch { scheduleMeshLogCleanup() }

        // ApplicationExitInfo requires API 30+. A "MemoryLimiter:AnonSwap" reason means Android 17's per-app
        // memory ceiling zram-swapped then killed the previous process — see reportMemoryLimiterExitIfPresent.
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
            applicationScope.launch { reportMemoryLimiterExitIfPresent() }
        }

        // Generate and publish widget preview for Android 15+ widget picker
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.VANILLA_ICE_CREAM) {
            applicationScope.launch {
                suspend fun pushPreview(
                    receiver: KClass<out GlanceAppWidgetReceiver> = LocalStatsWidgetReceiver::class,
                ) {
                    try {
                        Logger.i { "Pushing generated widget preview..." }
                        val result =
                            GlanceAppWidgetManager(this@MeshUtilApplication)
                                .setWidgetPreviews(
                                    receiver,
                                    intSetOf(AppWidgetProviderInfo.WIDGET_CATEGORY_HOME_SCREEN),
                                )
                        Logger.i { "setWidgetPreviews result: $result" }
                    } catch (e: CancellationException) {
                        throw e
                    } catch (@Suppress("TooGenericExceptionCaught") e: Exception) {
                        Logger.e(e) { "Failed to set widget preview" }
                    }
                }

                pushPreview()
                // The Telemetry preview is mock data only, so it is pushed once.
                pushPreview(TelemetryWidgetReceiver::class)

                val widgetStateProvider = accessors.localStatsWidgetStateProvider
                try {
                    // Wait for real data for up to 30 seconds before pushing an updated preview
                    withTimeout(30.seconds) {
                        widgetStateProvider.state.first { it.showContent && it.nodeShortName != null }
                    }

                    Logger.i { "Real node data acquired. Pushing updated widget preview." }
                    pushPreview()
                } catch (e: TimeoutCancellationException) {
                    Logger.i(e) { "Timed out waiting for real node data for widget preview." }
                }
            }
        }

        // Initialize DatabaseManager asynchronously with current device address so DAO consumers have an active DB
        applicationScope.launch {
            accessors.databaseManager.init(accessors.meshPrefs.deviceAddress.value)
        }

        // Restore a radio left detuned by a discovery scan that was interrupted (crash, BLE loss, process death)
        // before it could restore the home LoRa config itself. Never returns; watches reconnects for the app's life.
        // The engine stays UI-free — we localize the "restored" notice here and push it through the app-wide alert.
        applicationScope.launch {
            val serviceRepository = accessors.serviceRepository
            accessors.discoveryScanEngine.restoreInterruptedSess
```

### Core Architecture Module: `appShell/src/org/meshtastic/appshell/MeshServiceLifecycle.kt`
```
/*
 * Copyright (c) 2026 Meshtastic LLC
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see <https://www.gnu.org/licenses/>.
 */
package org.meshtastic.appshell

import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.remember
import org.meshtastic.appshell.di.AppShellCommonAccessors
import org.meshtastic.core.common.di.graphAccessor
import org.meshtastic.core.service.MeshServiceOrchestrator

/** Starts [MeshServiceOrchestrator] on composition and stops it on disposal, for a host with no platform service. */
@Composable
fun MeshServiceLifecycle() {
    val orchestrator = remember { graphAccessor<AppShellCommonAccessors>().meshServiceOrchestrator }
    DisposableEffect(Unit) {
        orchestrator.start()
        onDispose { orchestrator.stop() }
    }
}

```

### Core Architecture Module: `apps/android-foss/src/org/meshtastic/app/MeshUtilApplication.kt`
```
../../../../../../androidApp/src/main/kotlin/org/meshtastic/app/MeshUtilApplication.kt
```

### Core Architecture Module: `apps/android-foss/src/org/meshtastic/feature/widget/LocalStatsWidgetState.kt`
```
../../../../../../../feature/widget/src/main/kotlin/org/meshtastic/feature/widget/LocalStatsWidgetState.kt
```

### Core Architecture Module: `apps/android-foss/src/org/meshtastic/feature/widget/NodeTrackerWidgetState.kt`
```
../../../../../../../feature/widget/src/main/kotlin/org/meshtastic/feature/widget/NodeTrackerWidgetState.kt
```

### Core Architecture Module: `apps/android-foss/src/org/meshtastic/feature/widget/TelemetryWidgetState.kt`
```
../../../../../../../feature/widget/src/main/kotlin/org/meshtastic/feature/widget/TelemetryWidgetState.kt
```

### Core Architecture Module: `apps/android-google/src/org/meshtastic/app/GoogleMeshUtilApplication.kt`
```
/*
 * Copyright (c) 2026 Meshtastic LLC
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see <https://www.gnu.org/licenses/>.
 */
package org.meshtastic.app

import kotlinx.coroutines.launch
import org.meshtastic.app.di.AndroidAppGoogleAccessors
import org.meshtastic.core.common.di.graphAccessor

/** Google flavor Application subclass that starts the App Functions enabled-state sync. */
class GoogleMeshUtilApplication : MeshUtilApplication() {

    override fun onCreate() {
        super.onCreate()
        if (!isSupportedDevice) return
        // Start the AppFunctions enabled-state sync. Resolved here once the graph exists, not at graph creation,
        // so graphs built outside a running app stay lazily constructible.
        // Off-main: construction forces the AppFunctionsPrefs subgraph and fires AppSearch binder calls.
        applicationScope.launch { graphAccessor<AndroidAppGoogleAccessors>().appFunctionStateSync }
    }
}

```

### Core Architecture Module: `apps/android-google/src/org/meshtastic/app/MeshUtilApplication.kt`
```
../../../../../../androidApp/src/main/kotlin/org/meshtastic/app/MeshUtilApplication.kt
```

### Core Architecture Module: `apps/android-google/src/org/meshtastic/app/ai/appfunctions/AppFunctionStateSync.kt`
```
/*
 * Copyright (c) 2026 Meshtastic LLC
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see <https://www.gnu.org/licenses/>.
 */
package org.meshtastic.app.ai.appfunctions

import android.os.Build
import androidx.appfunctions.AppFunctionException
import androidx.appfunctions.AppFunctionManager
import co.touchlab.kermit.Logger
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.launchIn
import kotlinx.coroutines.flow.onEach
import org.meshtastic.core.di.CoroutineDispatchers
import org.meshtastic.core.repository.AppFunctionsPrefs

/**
 * Observes [AppFunctionsPrefs] and synchronizes the enabled/disabled state of each AppFunction with the system via
 * [AppFunctionManager].
 *
 * When the master toggle is off, all functions are disabled regardless of individual toggles.
 *
 * Writes are driven by a read-back of the system's own state, so a pass that lands while the functions are still being
 * indexed (first launch) converges on a retry instead of leaving the system on its defaults forever.
 */
class AppFunctionStateSync(
    private val manager: AppFunctionManagerClient,
    private val prefs: AppFunctionsPrefs,
    dispatchers: CoroutineDispatchers,
) {
    private val scope = CoroutineScope(SupervisorJob() + dispatchers.default)

    init {
        // Only the API 36 platform service is declared, so below it nothing of ours is ever indexed.
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.BAKLAVA) observeAndSync()
    }

    private fun observeAndSync() {
        data class FunctionToggle(val id: String, val enabled: StateFlow<Boolean>)

        val functions =
            listOf(
                FunctionToggle(SEND_MESSAGE_ID, prefs.sendMessageEnabled),
                FunctionToggle(GET_MESH_STATUS_ID, prefs.getMeshStatusEnabled),
                FunctionToggle(GET_NODE_LIST_ID, prefs.getNodeListEnabled),
                FunctionToggle(GET_CHANNEL_INFO_ID, prefs.getChannelInfoEnabled),
                FunctionToggle(GET_DEVICE_STATUS_ID, prefs.getDeviceStatusEnabled),
                FunctionToggle(GET_NODE_DETAILS_ID, prefs.getNodeDetailsEnabled),
                FunctionToggle(GET_MESH_METRICS_ID, prefs.getMeshMetricsEnabled),
                FunctionToggle(GET_RECENT_MESSAGES_ID, prefs.getRecentMessagesEnabled),
                FunctionToggle(GET_UNREAD_SUMMARY_ID, prefs.getUnreadSummaryEnabled),
            )

        // Combine master toggle with each individual toggle
        combine(prefs.masterEnabled, combine(functions.map { it.enabled }) { it.toList() }) { master, toggles ->
            functions.mapIndexed { index, fn -> fn.id to (master && toggles[index]) }
        }
            .onEach { states -> syncStatesSafely(states) }
            .launchIn(scope)
    }

    /** Anything escaping [syncStates] would cancel the collector, leaving sync dead for the process lifetime. */
    private suspend fun syncStatesSafely(desired: List<Pair<String, Boolean>>) {
        try {
            syncStates(desired)
        } catch (e: CancellationException) {
            throw e
        } catch (@Suppress("TooGenericExceptionCaught") e: Exception) {
            Logger.e(e) { "AppFunction sync pass failed" }
        }
    }

    internal suspend fun syncStates(desired: List<Pair<String, Boolean>>) {
        if (!manager.isAvailable) return

        repeat(MAX_SYNC_ATTEMPTS) { attempt ->
            val pending = pendingWrites(desired, manager.getAppFunctionStates(desired.map { it.first }))
            if (pending.isEmpty()) return

            for ((functionId, enabled) in pending) {
                val state =
                    if (enabled) {
                        AppFunctionManager.APP_FUNCTION_STATE_ENABLED
                    } else {
                        AppFunctionManager.APP_FUNCTION_STATE_DISABLED
                    }
                // Until the system indexes a function (first launch, or just after an update) writing it throws
                // IllegalArgumentException; the read-back drives the retry.
                try {
                    manager.setAppFunctionEnabled(functionId, state)
                } catch (e: AppFunctionException) {
                    Logger.d(e) { "AppFunction $functionId not writable yet" }
                } catch (e: IllegalArgumentException) {
                    Logger.d(e) { "AppFunction $functionId not indexed yet" }
                }
            }
            if (attempt < MAX_SYNC_ATTEMPTS - 1) delay(RETRY_DELAY_MS)
        }
    }

    companion object {
        private const val MAX_SYNC_ATTEMPTS = 3
        private const val RETRY_DELAY_MS = 2_000L

        /** Toggles whose system state does not already match what prefs ask for. */
        internal fun pendingWrites(
            desired: List<Pair<String, Boolean>>,
            actual: Map<String, Boolean>?,
        ): List<Pair<String, Boolean>> =
            if (actual == null) desired else desired.filter { (id, enabled) -> actual[id] != enabled }

        // Mirrors the generated MeshtasticAppFunctionService.FUNCTION_ID_* constants, which are API 36 only.
        private const val CLASS_PREFIX = "org.meshtastic.app.ai.appfunctions.BaseMeshtasticAppFunctionService#"

        const val SEND_MESSAGE_ID = "${CLASS_PREFIX}sendMessage"
        const val GET_MESH_STATUS_ID = "${CLASS_PREFIX}getMeshStatus"
        const val GET_NODE_LIST_ID = "${CLASS_PREFIX}getNodeList"
        const val GET_CHANNEL_INFO_ID = "${CLASS_PREFIX}getChannelInfo"
        const val GET_DEVICE_STATUS_ID = "${CLASS_PREFIX}getDeviceStatus"
        const val GET_NODE_DETAILS_ID = "${CLASS_PREFIX}getNodeDetails"
        const val GET_MESH_METRICS_ID = "${CLASS_PREFIX}getMeshMetrics"
        const val GET_RECENT_MESSAGES_ID = "${CLASS_PREFIX}getRecentMessages"
        const val GET_UNREAD_SUMMARY_ID = "${CLASS_PREFIX}getUnreadSummary"
    }
}

```

### Core Architecture Module: `apps/android-google/src/org/meshtastic/app/map/offline/pmtiles/OfflineVectorRenderer.kt`
```
/*
 * Copyright (c) 2026 Meshtastic LLC
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program.  If not, see <https://www.gnu.org/licenses/>.
 */
package org.meshtastic.app.map.offline.pmtiles

import co.touchlab.kermit.Logger
import com.google.android.gms.maps.model.LatLng
import com.google.android.gms.maps.model.LatLngBounds
import kotlinx.serialization.ExperimentalSerializationApi
import kotlinx.serialization.SerializationException
import kotlinx.serialization.protobuf.ProtoBuf

/** A polygon in real-world coordinates: an exterior ring and the holes cut out of it. */
internal data class OfflinePolygon(val outer: List<LatLng>, val holes: List<List<LatLng>>)

/**
 * One decoded feature, already placed in real-world coordinates and tagged with the basemap layer it came from. Polygon
 * features fill [polygons] and leave [rings] empty; points and lines fill [rings].
 */
internal data class OfflineFeature(
    val layerName: String,
    val geometryType: Int,
    val rings: List<List<LatLng>>,
    val polygons: List<OfflinePolygon> = emptyList(),
    val id: Long? = null,
    val properties: Map<String, Any> = emptyMap(),
    val tile: TileIndex? = null,
)

/**
 * Decodes an offline region's MVT tiles into drawable geometry, on demand and cached per tile.
 *
 * Only [RENDERED_LAYERS] are kept: buildings and POIs alone can be most of a tile's feature count at high zoom, and
 * this offline layer exists to keep the map legible without a network, not to reproduce it.
 *
 * Polygon rings are grouped into exterior-plus-holes polygons by winding in tile space ([MvtDecoder.groupPolygons]). A
 * feature carries the id and attributes its tile gave it; a copy lying wholly inside a neighboring tile that also has
 * the feature is that tile's buffer copy and is dropped.
 */
internal class OfflineVectorRenderer {

    private val tileCache =
        object : LinkedHashMap<String, List<OfflineFeature>>(INITIAL_CAPACITY, LOAD_FACTOR, true) {
            override fun removeEldestEntry(eldest: MutableMap.MutableEntry<String, List<OfflineFeature>>): Boolean =
                size > MAX_CACHED_TILES
        }

    /** Every rendered-layer feature from the tiles at [zoom] (clamped to what [region] actually has) over [bounds]. */
    fun featuresFor(
        region: OfflineRegion,
        archive: OfflineVectorArchive,
        zoom: Int,
        bounds: LatLngBounds,
    ): List<OfflineFeature> {
        val renderZoom = zoom.coerceIn(region.zoomRange)
        val perTile =
            OfflineRegionTileSet.tiles(bounds, renderZoom..renderZoom).map { tile ->
                tileFeatures(region.id, archive, tile)
            }
        return dropBufferCopies(perTile).sortedBy { OfflineMapStyle.sortRank(it.properties) }
    }

    private fun tileFeatures(regionId: String, archive: OfflineVectorArchive, tile: TileIndex): List<OfflineFeature> {
        val key = "$regionId/${tile.zoom}/${tile.x}/${tile.y}"
        // Access-ordered, so even get() is a structural modification — and a superseded LaunchedEffect's featuresFor
        // keeps running on the IO dispatcher while the next one starts. Same lock as HillshadeTileProvider's caches.
        synchronized(tileCache) { tileCache[key] }
            ?.let {
                return it
            }

        val bytes = archive.readTile(tile.zoom, tile.x, tile.y)
        val decoded = if (bytes == null) emptyList() else decodeTile(tile, bytes)
        synchronized(tileCache) { tileCache[key] = decoded }
        return decoded
    }

    @OptIn(ExperimentalSerializationApi::class)
    @Suppress("detekt:UnreachableCode")
    private fun decodeTile(tile: TileIndex, bytes: ByteArray): List<OfflineFeature> {
        val vectorTile =
            try {
                ProtoBuf.decodeFromByteArray(VectorTile.serializer(), bytes)
            } catch (e: SerializationException) {
                // No tile coordinates in the message: zoom/x/y is location-adjacent data (AGENTS.md Privacy First).
                LOG.w(e) { "Malformed MVT tile" }
                return emptyList()
            }

        return vectorTile.layers
            .filter { it.name in RENDERED_LAYERS }
            .flatMap { layer ->
                layer.features.mapNotNull { feature -> placeFeature(tile, layer, feature) }
            }
    }

    private fun placeFeature(tile: TileIndex, layer: VectorTile.Layer, feature: VectorTile.Feature): OfflineFeature? {
        val localRings = MvtDecoder.decodeGeometry(feature.type, feature.geometry)
        fun place(ring: List<TileCoord>) = ring.map { WebMercatorTileMath.tileLocalToLatLng(tile, layer.extent, it) }
        val isPolygon = feature.type == VectorTile.GEOM_POLYGON
        val polygons =
            if (isPolygon) {
                MvtDecoder.groupPolygons(localRings).map { OfflinePolygon(place(it.outer), it.holes.map(::place)) }
            } else {
                emptyList()
            }
        if (localRings.isEmpty() || (isPolygon && polygons.isEmpty())) return null
        return OfflineFeature(
            layerName = layer.name,
            geometryType = feature.type,
            rings = if (isPolygon) emptyList() else localRings.map(::place),
            polygons = polygons,
            id = feature.id,
            properties = feature.properties(layer),
            tile = tile,
        )
    }

    internal companion object {
        /**
         * Drops features whose id also appears in another tile that wholly contains them: a tile's buffer repeats its
         * neighbors' geometry, and drawing both doubles translucent fills. A piece reaching past its own tile edge is
         * never contained by a neighbor, so a feature cut by a tile edge keeps each tile's piece. A feature on a shared
         * edge sits inside both tiles, so the lowest tile by (x, y) keeps it. Features without an id are kept.
         */
        fun dropBufferCopies(perTile: List<List<OfflineFeature>>): List<OfflineFeature> {
            val tilesByKey = mutableMapOf<Pair<String, Long>, MutableSet<TileIndex>>()
            perTile.flatten().forEach { feature ->
                val id = feature.id
                val tile = feature.tile
                if (id != null && tile != null) {
                    tilesByKey.getOrPut(feature.layerName to id) { mutableSetOf() } += tile
                }
            }
            return perTile.flatten().filterNot { feature ->
                val id = feature.id
                val own = feature.tile
                val box = GeoBox.of(feature)
                if (id == null || own == null || box == null) {
                    false
                } else {
                    val owners = tilesByKey[feature.layerName to id].orEmpty().filter { GeoBox.of(it).contains(box) }
                    owners.any { it != own } && own != owners.minWithOrNull(compareBy({ it.x }, { it.y }))
                }
            }
        }

        private val LOG = Logger.withTag("OfflineVectorRenderer")
        val RENDERED_LAYERS = setOf("water", "roads", "boundaries", "places")
        private const val MAX_CACHED_TILES = 96
        private const val INITIAL_CAPACITY = 16
        private const val LOAD_FACTOR = 0.75f
    }
}

private data class GeoBox(val south: Double, val west: Double, val north: Double, val east: Double) {
    fun contains(other: GeoBox) =
        other.south >= south && other.north <= north && other.west >= west && other.east <= east

    companion object {
        fun of(tile: TileIndex): GeoBox {
            val nw = WebMercatorTileMath.tileFractionalToLatLng(tile.zoom, tile.x, tile.y, 0.0, 0.0)
            val se = WebMercatorTileMath.tileFractionalToLatLng(tile.zoom, tile.x, tile.y, 1.0, 1.0)
            // LatLng wraps the easternmost tile's east edge from 180 to -180.
            val east = if (se.longitude <= nw.longitude) ANTIMERIDIAN else se.longitude
            return GeoBox(se.latitude, nw.longitude, nw.latitude, east)
        }

        private const val ANTIMERIDIAN = 180.0

        fun of(feature: OfflineFeature): GeoBox? {
            val points = feature.rings.flatten() + feature.polygons.flatMap { it.outer }
            if (points.isEmpty()) return null
            return GeoBox(
                south = points.minOf { it.latitude },
                west = points.minOf { it.longitude },
                north = points.maxOf { it.latitude },
                east = points.maxOf { it.longitude },
            )
        }
    }
}

```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8622** (2026-12-16): **[Bug]: MQTT proxy traffic over BLE makes sent messages fail with "Unrecognized"**
  *Symptoms*: With the MQTT client proxy active, a text message can be dropped on the phone before it is written to the node. The message then shows "Unrecognized".  **Affected:** 2.8.1 to 2.8.5 over BLE.  ### Steps to reproduce  1. Connect to a node over BLE. 2. Enable MQTT with proxy to client and downlink on a busy topic. 3. Send text messages.  **Expected:** the message is sent, or the status says why it was not. **Actual:** some messages fail at once with "Unrecognized". With MQTT off they are sent.  ### Cause  1. `BleRadioTransport` admits 4 pending writes (`BLE_MAX_PENDING_WRITES`, added in #6716). Proxied MQTT downlink and the user's messages share them. When they are taken, `handleSendToRadio()` returns false with `BLE write backlog is full`, and `PacketHandlerImpl` marks the message `ERROR` without retrying. 2. No routing error is stored for a local failure, so `routing_error` keeps its default of -1 and `getStringResFrom()` falls through to `unrecognized`.  `main` (b3b72547) no longer has the 4 write limit, since sending moved to the SDK. Point 2 is still there: a send that is not dispatched, or that the node rejects in its queue status, is projected as `ERROR` with `routing_error` -1. I read that code but did not run it.  ### Measurements  v2.8.5 `MqttManagerImpl`, `PacketHandlerImpl` and `BleRadioTransport` on a fake BLE link, 200 messages per run, random MQTT arrivals. Messages that ended as "Unrecognized":  | MQTT messages/s | 30 ms per write | 60 ms | 100 ms | | --- | --- |

- **Issue #8475** (2026-12-14): **[Bug]: frequency override display precision**
  *Symptoms*: ### Contact Details  _No response_  ### Checklist  - [x] I am able to reproduce the bug with the latest version.  - [x] I have updated to the latest *Alpha* firmware, and am able to reproduce the bug. Many issues are fixed quickly in alpha before the general beta release.  - [x] I made sure that there are no existing **OPEN or CLOSED issues** which I could contribute my information to.  - [x] I have taken the time to fill in all the required details. I understand that the bug report will be dismissed otherwise.  - [x] This issue contains only one bug.  - [x] I have read and understood the **Contribution Guidelines**.  - [x] I agree to follow this project's Code of Conduct  - [x] I actually read this list, and should be taken seriously.   ### Affected app version  2.8.5 (29323257)  ### Affected Android version  Android 17  ### Affected phone model  Samsung A26  ### Affected node model  All  ### Affected node firmware version  2.8.3  ### Steps to reproduce the bug  Hi for iOS I opened a relative bug,   https://github.com/meshtastic/Meshtastic-Apple/issues/2327  Solution: https://github.com/meshtastic/Meshtastic-Apple/pull/2329   1. Go to Settings, Configuration > Lora  2. Put a value  in Frequency Override: eg: 869.441650  The app round it to 869.442  ### Actual behavior  The app round Frequency Override 3 decimal places 869.441650 -> 869.442  Frequency override values is limited to three decimal places or formatted inconsistently, which made saved values appear rounded when sa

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

### Incident Patch 1: `3929ccf6` (2026-12-16)
**Commit Message**: fix(messaging): a stale ACK timeout no longer fails a resent message (#8627)

**File**: `core/data/src/org/meshtastic/core/data/manager/PacketHandlerImpl.kt` (modified, +18/-5)
```diff
@@ -265,13 +265,14 @@ class PacketHandlerImpl(
         target: PersistedStatusTarget?,
     ) {
         when (val reason = (handle.message.await() as? SendOutcome.Failure)?.reason) {
-            SendFailure.AckTimeout -> target?.let { scheduleSendAckTimeout(session, database, it, Duration.ZERO) }
+            SendFailure.AckTimeout ->
+                target?.let { scheduleSendAckTimeout(session, database, it, packet.id, Duration.ZERO) }
 
             SendFailure.Disconnected ->
                 if (receipt == QueueReceipt.Unconfirmed) {
                     projectStatus(session, database, packet, MessageStatus.ERROR, LocalSendError.CONNECTION_LOST)
                 } else {
-                    target?.let { scheduleSendAckTimeout(session, database, it) }
+                    target?.let { scheduleSendAckTimeout(session, database, it, packet.id) }
                 }
 
             is SendFailure.QueueRejected ->
@@ -325,6 +326,7 @@ class PacketHandlerImpl(
                     session,
                     database,
                     PersistedStatusTarget.DataPacket(persisted.id),
+                    persisted.packet.id,
                     remaining.milliseconds.coerceAtLeast(REARM_GRACE),
                 )
             }
@@ -334,6 +336,7 @@ class PacketHandlerImpl(
                     session,
                     database,
                     PersistedStatusTarget.Reaction(persisted.id),
+                    persisted.reaction.packetId,
                     remaining.milliseconds.coerceAtLeast(REARM_GRACE),
                 )
             }
@@ -346,12 +349,14 @@ class PacketHandlerImpl(
      * still upgrades it via handleAckNak.
      *
      * Timers survive disconnects. One fires while [session] is still active or [database], the one selected when it was
-     * armed, is still selected; reconnecting re-arms the selected database's rows.
+     * armed, is still selected; reconnecting re-arms the selected database's rows. A retry keeps the row but sends
+     * under a new packet ID, so the timer writes only while the row still carries [packetId].
      */
     private suspend fun scheduleSendAckTimeout(
         session: RadioSessionContext,
         database: MeshtasticDatabase,
         target: PersistedStatusTarget,
+        packetId: Int,
         delayFor: Duration = SEND_ACK_TIMEOUT,
     ) {
         timeoutMutex.withLock {
@@ -363,10 +368,18 @@ class PacketHandlerImpl(
                 if (mayWrite(session, database)) {
                     when (target) {
                         is PersistedStatusTarget.DataPacket ->
-                            packetRepository.value.timeOutEnroutePacket(target.id, Routing.Error.TIMEOUT.value)
+                            packetRepository.value.timeOutEnroutePacket(
+                                target.id,
+                                packetId,
+                                Routing.Error.TIMEOUT.value,
+                            )
 
                         is PersistedStatusTarget.Reaction ->
-                            packetRepository.value.timeOutEnrouteReaction(target.id, Routing.Error.TIMEOUT.value)
+                            packetRepository.value.timeOutEnrouteReaction(
+                                target.id,
+                                packetId,
+                                Routing.Error.TIMEOUT.value,
+                            )
                     }
                 }
             }
```

**File**: `core/data/src/org/meshtastic/core/data/repository/PacketRepositoryImpl.kt` (modified, +5/-3)
```diff
@@ -154,13 +154,14 @@ class PacketRepositoryImpl(private val dbManager: DatabaseProvider, private val
     }
 
     // A null from withDb means no database was available, so nothing was timed out.
-    override suspend fun timeOutEnroutePacket(id: PersistedPacketId, routingError: Int): Boolean =
+    override suspend fun timeOutEnroutePacket(id: PersistedPacketId, packetId: Int, routingError: Int): Boolean =
         withContext(dispatchers.io + NonCancellable) {
-            dbManager.withDb { it.packetDao().timeOutEnroutePacket(id.myNodeNum, id.uuid, routingError) } ?: false
+            dbManager.withDb { it.packetDao().timeOutEnroutePacket(id.myNodeNum, id.uuid, packetId, routingError) }
+                ?: false
         }
 
     // A null from withDb means no database was available, so nothing was timed out.
-    override suspend fun timeOutEnrouteReaction(id: PersistedReactionId, routingError: Int): Boolean =
+    override suspend fun timeOutEnrouteReaction(id: PersistedReactionId, packetId: Int, routingError: Int): Boolean =
         withContext(dispatchers.io + NonCancellable) {
             dbManager.withDb {
                 it.packetDao()
@@ -169,6 +170,7 @@ class PacketRepositoryImpl(private val dbManager: DatabaseProvider, private val
                         replyId = id.replyId,
                         userId = id.userId,
                         emoji = id.emoji,
+                        packetId = packetId,
                         routingError = routingError,
                     )
             } ?: false
```

**File**: `core/data/test/org/meshtastic/core/data/manager/PacketHandlerImplTest.kt` (modified, +5/-2)
```diff
@@ -271,6 +271,7 @@ class PacketHandlerImplTest {
             DataPacket(
                 bytes = null,
                 dataType = PortNum.TEXT_MESSAGE_APP.value,
+                id = 741,
                 status = MessageStatus.ENROUTE,
                 time = 0,
             ),
@@ -478,8 +479,10 @@ class PacketHandlerImplTest {
         fun applied(packet: MeshPacket, status: MessageStatus) =
             repository.applyOutgoingQueueStatusCalls.count { it == packet to status }
 
-        fun timedOut(id: PersistedPacketId, routingError: Int) =
-            repository.timeOutEnroutePacketCalls.contains(id to routingError)
+        /** Whether a timeout actually failed row [id], not just whether one was attempted. */
+        suspend fun timedOut(id: PersistedPacketId, routingError: Int) =
+            repository.getPacketByPersistedId(id)?.status == MessageStatus.ERROR &&
+                repository.storedRoutingError(id) == routingError
 
         fun sentTextIds(): List<Int> =
             transport.outboundPackets().filter { it.decoded?.portnum == PortNum.TEXT_MESSAGE_APP }.map { it.id }
```

**File**: `core/database/src/org/meshtastic/core/database/dao/PacketDao.kt` (modified, +10/-4)
```diff
@@ -966,14 +966,15 @@ interface PacketDao {
     /**
      * Stamps [routingError] on a sent packet only while it is still [MessageStatus.ENROUTE]. The read and the write
      * share one transaction so an ACK/NAK that resolves the packet concurrently is never overwritten by a send-ack
-     * timeout that sampled the row before it landed.
+     * timeout that sampled the row before it landed. A retry resends the row under a new packet ID, so a timer armed
+     * for an earlier attempt's [packetId] leaves it alone.
      *
      * @return true if a row was timed out.
      */
     @Transaction
-    suspend fun timeOutEnroutePacket(myNodeNum: Int, uuid: Long, routingError: Int): Boolean {
+    suspend fun timeOutEnroutePacket(myNodeNum: Int, uuid: Long, packetId: Int, routingError: Int): Boolean {
         val existing = getPacketByPersistedId(myNodeNum, uuid)
-        val canTimeOut = existing?.data?.status == MessageStatus.ENROUTE
+        val canTimeOut = existing?.data?.status == MessageStatus.ENROUTE && existing.packetId == packetId
         if (canTimeOut) {
             update(existing.copy(data = existing.data.copy(status = MessageStatus.ERROR), routingError = routingError))
         }
@@ -988,6 +989,7 @@ interface PacketDao {
         AND reply_id = :replyId
         AND user_id = :userId
         AND emoji = :emoji
+        AND packet_id = :packetId
         AND status = :enrouteStatus
         """,
     )
@@ -996,13 +998,15 @@ interface PacketDao {
         replyId: Int,
         userId: String,
         emoji: String,
+        packetId: Int,
         routingError: Int,
         enrouteStatus: MessageStatus,
         failedStatus: MessageStatus,
     ): Int
 
     /**
-     * Atomically stamps [routingError] on a sent reaction only while it is still [MessageStatus.ENROUTE].
+     * Atomically stamps [routingError] on a sent reaction only while it is still [MessageStatus.ENROUTE] under
+     * [packetId]; a resent reaction carries a new one.
      *
      * @return true if a row was timed out.
      */
@@ -1011,12 +1015,14 @@ interface PacketDao {
         replyId: Int,
         userId: String,
         emoji: String,
+        packetId: Int,
         routingError: Int,
     ): Boolean = updateEnrouteReactionStatus(
         myNodeNum = myNodeNum,
         replyId = replyId,
         userId = userId,
         emoji = emoji,
+        packetId = packetId,
         routingError = routingError,
         enrouteStatus = MessageStatus.ENROUTE,
         failedStatus = MessageStatus.ERROR,
```

**File**: `core/database/test@nonAndroid/org/meshtastic/core/database/dao/CommonPacketDaoTest.kt` (modified, +34/-6)
```diff
@@ -255,22 +255,37 @@ abstract class CommonPacketDaoTest {
         createDb()
         val uuid = insertSentPacket(packetId = 8001, status = MessageStatus.ENROUTE)
 
-        assertTrue(packetDao.timeOutEnroutePacket(myNodeNum, uuid, TIMEOUT_ROUTING_ERROR))
+        assertTrue(packetDao.timeOutEnroutePacket(myNodeNum, uuid, 8001, TIMEOUT_ROUTING_ERROR))
 
         val timedOut = packetDao.getPacketByPacketId(8001)
         assertNotNull(timedOut)
         assertEquals(MessageStatus.ERROR, timedOut.packet.data.status)
         assertEquals(TIMEOUT_ROUTING_ERROR, timedOut.packet.routingError)
     }
 
+    @Test
+    fun timeOutEnroutePacketLeavesAResentPacketAlone() = runTest {
+        createDb()
+        // A retry requeues the same row under a new packet ID; the timer armed for the first attempt must not fail it.
+        val uuid = insertSentPacket(packetId = 8012, status = MessageStatus.ERROR)
+        packetDao.requeueMessage(uuid, 8013)
+        assertNotNull(packetDao.claimQueuedPacket(myNodeNum, uuid))
+
+        assertFalse(packetDao.timeOutEnroutePacket(myNodeNum, uuid, 8012, TIMEOUT_ROUTING_ERROR))
+
+        val resent = assertNotNull(packetDao.getPacketByPersistedId(myNodeNum, uuid))
+        assertEquals(MessageStatus.ENROUTE, resent.data.status)
+        assertEquals(-1, resent.routingError)
+    }
+
     @Test
     fun timeOutEnroutePacketLeavesAnAlreadyResolvedPacketAlone() = runTest {
         createDb()
         // The ACK that resolved this packet landed while a send-ack timeout was pending; the timeout must not
         // overwrite the delivered status it sampled before the ACK arrived.
         val uuid = insertSentPacket(packetId = 8002, status = MessageStatus.DELIVERED)
 
-        assertFalse(packetDao.timeOutEnroutePacket(myNodeNum, uuid, TIMEOUT_ROUTING_ERROR))
+        assertFalse(packetDao.timeOutEnroutePacket(myNodeNum, uuid, 8002, TIMEOUT_ROUTING_ERROR))
 
         val untouched = packetDao.getPacketByPacketId(8002)
         assertNotNull(untouched)
@@ -333,20 +348,33 @@ abstract class CommonPacketDaoTest {
         createDb()
         insertSentReaction(packetId = 8003, status = MessageStatus.ENROUTE)
 
-        assertTrue(packetDao.timeOutEnrouteReaction(myNodeNum, 8003, "!local", "👍", TIMEOUT_ROUTING_ERROR))
+        assertTrue(packetDao.timeOutEnrouteReaction(myNodeNum, 8003, "!local", "👍", 8003, TIMEOUT_ROUTING_ERROR))
 
         val timedOut = packetDao.getReactionByPacketId(8003)
         assertNotNull(timedOut)
         assertEquals(MessageStatus.ERROR, timedOut.status)
         assertEquals(TIMEOUT_ROUTING_ERROR, timedOut.routingError)
     }
 
+    @Test
+    fun timeOutEnrouteReactionLeavesAResentReactionAlone() = runTest {
+        createDb()
+        // A resent reaction replaces its row under a new packet ID; the first attempt's timer must not fail it.
+        insertSentReaction(packetId = 8014, replyId = 7014, status = MessageStatus.ERROR)
+        insertSentReaction(packetId = 8015, replyId = 7014, status = MessageStatus.ENROUTE)
+
+        assertFalse(packetDao.timeOutEnrouteReaction(myNodeNum, 7014, "!local", "👍", 8014, TIMEOUT_ROUTING_ERROR))
+
+        val resent = assertNotNull(packetDao.getReactionByPacketId(8015))
+        assertEquals(MessageStatus.ENROUTE, resent.status)
+    }
+
     @Test
     fun timeOutEnrouteReactionLeavesAnAlreadyResolvedReactionAlone() = runTest {
         createDb()
         insertSentReaction(packetId = 8004, status = MessageStatus.DELIVERED)
 
-        assertFalse(packetDao.timeOutEnrouteReaction(myNodeNum, 8004, "!local", "👍", TIMEOUT_ROUTING_ERROR))
+        assertFalse(packetDao.timeOutEnrouteReaction(myNodeNum, 8004, "!local", "👍", 8004, TIMEOUT_ROUTING_ERROR))
 
         val untouched = packetDao.getReactionByPacketId(8004)
         assertNotNull(untouched)
@@ -371,7 +399,7 @@ abstract class CommonPacketDaoTest {
         insertSentReaction(packetId = 8008, replyId = 1, emoji = "👍", status = MessageStatus.ENROUTE)
         insertSentReaction(packetId = 8008, replyId = 2, emoji = "❤️", status = MessageStatus.ENROUTE)
 
-        assertTrue(packetDao.timeOutEnrouteReaction(myNodeNum, 1, "!local", "👍", TIMEOUT_ROUTING_ERROR))
+        assertTrue(packetDao.timeOutEnrouteReaction(myNodeNum, 1, "!local", "👍", 8008, TIMEOUT_ROUTING_ERROR))
 
         val reactions = packetDao.findReactionsWithId(8008).associateBy { it.replyId }
         assertEquals(MessageStatus.ERROR, reactions.getValue(1).status)
@@ -384,7 +412,7 @@ abstract class CommonPacketDaoTest {
         val firstUuid = insertSentPacket(packetId = 8003, status = MessageStatus.ENROUTE)
         val secondUuid = insertSentPacket(packetId = 8003, status = MessageStatus.ENROUTE)
 
-        assertTrue(packetDao.timeOutEnroutePacket(myNodeNum, firstUuid, TIMEOUT_ROUTING_ERROR))
+        assertTrue(packetDao.timeOutEnroutePacket(myNodeNum, firstUuid, 8003, TIMEOUT_ROUTING_ERROR))
 
         assertEquals(MessageStatus.ERROR, packetDao.getPacketByPersistedId(myNodeNum
```

**File**: `core/repository/src/org/meshtastic/core/repository/PacketRepository.kt` (modified, +4/-4)
```diff
@@ -93,19 +93,19 @@ interface PacketRepository {
 
     /**
      * Atomically marks a still-[MessageStatus.ENROUTE] packet as failed with [routingError], leaving it untouched if an
-     * ACK/NAK already resolved it.
+     * ACK/NAK already resolved it or a retry resent it under a packet ID other than [packetId].
      *
      * @return true if the packet was timed out.
      */
-    suspend fun timeOutEnroutePacket(id: PersistedPacketId, routingError: Int): Boolean
+    suspend fun timeOutEnroutePacket(id: PersistedPacketId, packetId: Int, routingError: Int): Boolean
 
     /**
      * Atomically marks a still-[MessageStatus.ENROUTE] reaction as failed with [routingError], leaving it untouched if
-     * an ACK/NAK already resolved it.
+     * an ACK/NAK already resolved it or a retry resent it under a packet ID other than [packetId].
      *
      * @return true if a reaction was timed out.
      */
-    suspend fun timeOutEnrouteReaction(id: PersistedReactionId, routingError: Int): Boolean
+    suspend fun timeOutEnrouteReaction(id: PersistedReactionId, packetId: Int, routingError: Int): Boolean
 
     /**
      * Persists a packet in the database.
```

**File**: `core/service/test@android/org/meshtastic/core/service/ScriptedPacketRepository.kt` (modified, +4/-2)
```diff
@@ -79,9 +79,11 @@ internal class ScriptedPacketRepository : PacketRepository {
 
     override suspend fun getEnrouteReactions(): List<PersistedReaction> = error("not used")
 
-    override suspend fun timeOutEnroutePacket(id: PersistedPacketId, routingError: Int): Boolean = error("not used")
+    override suspend fun timeOutEnroutePacket(id: PersistedPacketId, packetId: Int, routingError: Int): Boolean =
+        error("not used")
 
-    override suspend fun timeOutEnrouteReaction(id: PersistedReactionId, routingError: Int): Boolean = error("not used")
+    override suspend fun timeOutEnrouteReaction(id: PersistedReactionId, packetId: Int, routingError: Int): Boolean =
+        error("not used")
 
     override suspend fun savePacket(
         myNodeNum: Int,
```

**File**: `core/testing/src/org/meshtastic/core/testing/packet/FakePacketRepository.kt` (modified, +4/-9)
```diff
@@ -97,9 +97,6 @@ class FakePacketRepository :
     /** Every [rollbackEnroutePacket] id, in call order. */
     val rollbackEnroutePacketCalls = mutableListOf<PersistedPacketId>()
 
-    /** Every [timeOutEnroutePacket] id with its routing error, in call order. */
-    val timeOutEnroutePacketCalls = mutableListOf<Pair<PersistedPacketId, Int>>()
-
     /** Every [applyOutgoingQueueStatus] packet with its status, in call order. */
     val applyOutgoingQueueStatusCalls = mutableListOf<Pair<MeshPacket, MessageStatus>>()
 
@@ -172,7 +169,6 @@ class FakePacketRepository :
             savePacketFailure = null
             claimQueuedPacketCalls.clear()
             rollbackEnroutePacketCalls.clear()
-            timeOutEnroutePacketCalls.clear()
             applyOutgoingQueueStatusCalls.clear()
             sfppStatusUpdates.clear()
             sfppHashStatusUpdates.clear()
@@ -386,17 +382,16 @@ class FakePacketRepository :
         .filter { it.reaction.status == MessageStatus.ENROUTE }
         .map { PersistedReaction(it.id, it.reaction) }
 
-    override suspend fun timeOutEnroutePacket(id: PersistedPacketId, routingError: Int): Boolean {
-        timeOutEnroutePacketCalls += id to routingError
+    override suspend fun timeOutEnroutePacket(id: PersistedPacketId, packetId: Int, routingError: Int): Boolean {
         val row = rows.value.firstOrNull { it.id == id }
-        if (row?.packet?.status != MessageStatus.ENROUTE) return false
+        if (row?.packet?.status != MessageStatus.ENROUTE || row.packet.id != packetId) return false
         updateRow(id) { it.copy(packet = it.packet.copy(status = MessageStatus.ERROR), routingError = routingError) }
         return true
     }
 
-    override suspend fun timeOutEnrouteReaction(id: PersistedReactionId, routingError: Int): Boolean {
+    override suspend fun timeOutEnrouteReaction(id: PersistedReactionId, packetId: Int, routingError: Int): Boolean {
         val row = reactions.value.firstOrNull { it.id == id }
-        if (row?.reaction?.status != MessageStatus.ENROUTE) return false
+        if (row?.reaction?.status != MessageStatus.ENROUTE || row.reaction.packetId != packetId) return false
         reactions.update { list ->
             list.map {
                 if (it.id == id) {
```

---

### Incident Patch 2: `8d7b2328` (2026-12-16)
**Commit Message**: fix(desktop): MCP messages tool reports why a send failed before the mesh (#8625)

**File**: `desktopApp/src/main/kotlin/org/meshtastic/desktop/mcp/McpMessagesTool.kt` (modified, +12/-2)
```diff
@@ -27,6 +27,7 @@ import kotlinx.serialization.json.buildJsonObject
 import kotlinx.serialization.json.put
 import kotlinx.serialization.json.putJsonArray
 import kotlinx.serialization.json.putJsonObject
+import org.meshtastic.core.model.LocalSendError
 import org.meshtastic.core.model.Message
 import org.meshtastic.core.model.NodeAddress
 import org.meshtastic.core.repository.NodeRepository
@@ -45,7 +46,8 @@ internal class McpMessagesTool(
             description =
             "Messages in the app's history, newest first, with their delivery status. contact is a node id " +
                 "(!1a2b3c4d, every channel's conversation with it), ^all (every channel's broadcast) or a full " +
-                "contact key like 0^all; without it, every conversation.",
+                "contact key like 0^all; without it, every conversation. routing_error is the Routing.Error a " +
+                "failed send got, or RADIO_REJECTED, CONNECTION_LOST or NOT_SENT when it failed before the mesh.",
             inputSchema =
             ToolSchema(
                 properties =
@@ -91,7 +93,7 @@ internal class McpMessagesTool(
         put("from", if (message.fromLocal) myId ?: NodeAddress.ID_LOCAL else message.node.user.id)
         put("to", mcpMessageTo(contactKey, message.fromLocal, myId))
         put("status", message.status?.name)
-        put("routing_error", message.routingError.takeIf { it > 0 }?.let { Routing.Error.fromValue(it)?.name ?: "$it" })
+        put("routing_error", mcpRoutingError(message.routingError))
         put("time", message.receivedTime)
         put("mesh_time", message.meshTime.takeIf { it > 0 })
         put("text", message.text)
@@ -113,6 +115,14 @@ internal fun matchMcpContactKeys(keys: Collection<String>, contact: String): Lis
     }
     .sorted()
 
+/** A stored routing error by name: the [Routing.Error], or the [LocalSendError] of a send that missed the mesh. */
+internal fun mcpRoutingError(routingError: Int): String? = when (routingError) {
+    LocalSendError.RADIO_REJECTED -> "RADIO_REJECTED"
+    LocalSendError.CONNECTION_LOST -> "CONNECTION_LOST"
+    LocalSendError.NOT_SENT -> "NOT_SENT"
+    else -> routingError.takeIf { it > 0 }?.let { Routing.Error.fromValue(it)?.name ?: "$it" }
+}
+
 /** Who a message in [contactKey]'s conversation went to: the broadcast, the contact we sent to, or us. */
 internal fun mcpMessageTo(contactKey: String, fromLocal: Boolean, myId: String?): String? = when {
     contactKey.endsWith(NodeAddress.ID_BROADCAST) -> NodeAddress.ID_BROADCAST
```

**File**: `desktopApp/src/test/kotlin/org/meshtastic/desktop/mcp/McpToolMappingTest.kt` (modified, +12/-0)
```diff
@@ -21,6 +21,7 @@ import kotlinx.serialization.json.buildJsonObject
 import kotlinx.serialization.json.put
 import okio.ByteString
 import okio.ByteString.Companion.toByteString
+import org.meshtastic.core.model.LocalSendError
 import org.meshtastic.core.model.MeshLog
 import org.meshtastic.core.model.NodeAddress
 import org.meshtastic.proto.AdminMessage
@@ -34,6 +35,7 @@ import org.meshtastic.proto.LocalModuleConfig
 import org.meshtastic.proto.LocalStats
 import org.meshtastic.proto.MeshPacket
 import org.meshtastic.proto.PortNum
+import org.meshtastic.proto.Routing
 import org.meshtastic.proto.Telemetry
 import org.meshtastic.proto.User
 import kotlin.test.Test
@@ -195,6 +197,16 @@ class McpToolMappingTest {
         assertEquals(emptyList(), matchMcpContactKeys(keys, "ccdd"))
     }
 
+    @Test
+    fun `a send that failed before the mesh reports its local cause as the routing error`() {
+        assertEquals("RADIO_REJECTED", mcpRoutingError(LocalSendError.RADIO_REJECTED))
+        assertEquals("CONNECTION_LOST", mcpRoutingError(LocalSendError.CONNECTION_LOST))
+        assertEquals("NOT_SENT", mcpRoutingError(LocalSendError.NOT_SENT))
+        assertEquals("MAX_RETRANSMIT", mcpRoutingError(Routing.Error.MAX_RETRANSMIT.value))
+        assertNull(mcpRoutingError(-1))
+        assertNull(mcpRoutingError(Routing.Error.NONE.value))
+    }
+
     @Test
     fun `a received broadcast went to everyone and a received DM went to us`() {
         assertEquals("^all", mcpMessageTo("1^all", fromLocal = false, myId = MY_ID))
```

---

### Incident Patch 3: `1eaa1623` (2026-12-16)
**Commit Message**: fix(messaging): name the cause of a send that failed before the mesh (#8624)

**File**: `.skills/compose-ui/strings-index.txt` (modified, +6/-0)
```diff
@@ -1477,6 +1477,12 @@ message_routing_error_rate_limit_exceeded_detail
 message_routing_error_timeout_detail
 message_routing_error_too_large
 message_routing_error_too_large_detail
+message_send_error_connection_lost
+message_send_error_connection_lost_detail
+message_send_error_not_sent
+message_send_error_not_sent_detail
+message_send_error_radio_rejected
+message_send_error_radio_rejected_detail
 message_status_ack_proof_invalid
 message_status_delivered
 message_status_enroute
```

**File**: `core/data/src/org/meshtastic/core/data/manager/PacketHandlerImpl.kt` (modified, +39/-17)
```diff
@@ -34,6 +34,7 @@ import org.meshtastic.core.common.util.safeCatching
 import org.meshtastic.core.database.DatabaseProvider
 import org.meshtastic.core.database.MeshtasticDatabase
 import org.meshtastic.core.model.DataPacket
+import org.meshtastic.core.model.LocalSendError
 import org.meshtastic.core.model.MessageStatus
 import org.meshtastic.core.model.NodeAddress
 import org.meshtastic.core.model.util.isWithinSizeLimit
@@ -227,15 +228,16 @@ class PacketHandlerImpl(
     ) {
         if (!handle.awaitAdmission()) return
         if (!handle.awaitDispatch()) {
-            projectStatus(session, database, packet, MessageStatus.ERROR)
+            projectStatus(session, database, packet, MessageStatus.ERROR, handle.failureCause(LocalSendError.NOT_SENT))
             return
         }
         val target = projectStatus(session, database, packet, MessageStatus.ENROUTE)
 
         val receipt = handle.awaitQueueReceipt()
         when (receipt) {
             QueueReceipt.Rejected -> {
-                projectStatus(session, database, packet, MessageStatus.ERROR)
+                val cause = handle.failureCause(LocalSendError.RADIO_REJECTED)
+                projectStatus(session, database, packet, MessageStatus.ERROR, cause)
                 return
             }
 
@@ -262,34 +264,51 @@ class PacketHandlerImpl(
         receipt: QueueReceipt,
         target: PersistedStatusTarget?,
     ) {
-        when ((handle.message.await() as? SendOutcome.Failure)?.reason) {
+        when (val reason = (handle.message.await() as? SendOutcome.Failure)?.reason) {
             SendFailure.AckTimeout -> target?.let { scheduleSendAckTimeout(session, database, it, Duration.ZERO) }
 
             SendFailure.Disconnected ->
                 if (receipt == QueueReceipt.Unconfirmed) {
-                    projectStatus(session, database, packet, MessageStatus.ERROR)
+                    projectStatus(session, database, packet, MessageStatus.ERROR, LocalSendError.CONNECTION_LOST)
                 } else {
                     target?.let { scheduleSendAckTimeout(session, database, it) }
                 }
 
-            is SendFailure.QueueRejected -> projectStatus(session, database, packet, MessageStatus.ERROR)
+            is SendFailure.QueueRejected ->
+                projectStatus(session, database, packet, MessageStatus.ERROR, reason.storedRoutingError())
 
             else -> Unit
         }
     }
 
+    /** The `routing_error` stored for a send that failed before the mesh, so the UI can name its cause. */
+    private suspend fun PacedMessageHandle.failureCause(fallback: Int): Int =
+        when (val reason = (message.await() as? SendOutcome.Failure)?.reason) {
+            is SendFailure.QueueRejected -> reason.storedRoutingError()
+
+            SendFailure.Disconnected,
+            SendFailure.HandshakeFailed,
+            -> LocalSendError.CONNECTION_LOST
+
+            else -> fallback
+        }
+
+    private fun SendFailure.QueueRejected.storedRoutingError(): Int =
+        routingError?.value ?: LocalSendError.RADIO_REJECTED
+
     private suspend fun projectStatus(
         session: RadioSessionContext,
         database: MeshtasticDatabase,
         packet: MeshPacket,
         status: MessageStatus,
+        routingError: Int? = null,
     ): PersistedStatusTarget? {
         val persistence = packet.statusPersistence() ?: return null
         val target = PacketStatusTarget(packet, persistence)
         return withTimeoutOrNull(PERSISTED_STATUS_WAIT) {
             var applied: PersistedStatusTarget? = null
             while (mayWrite(session, database) && applied == null) {
-                applied = applyQueueStatus(target, status)
+                applied = applyQueueStatus(target, status, routingError)
                 if (applied == null) delay(PERSISTED_STATUS_RETRY_DELAY)
             }
             applied
@@ -354,18 +373,21 @@ class PacketHandlerImpl(
         }
     }
 
-    private suspend fun applyQueueStatus(target: PacketStatusTarget, status: MessageStatus): PersistedStatusTarget? =
-        when (target.persistence) {
-            StatusPersistence.DATA_PACKET ->
-                packetRepository.value.applyOutgoingQueueStatus(target.packet, status)?.let {
-                    PersistedStatusTarget.DataPacket(it.id)
-                }
+    private suspend fun applyQueueStatus(
+        target: PacketStatusTarget,
+        status: MessageStatus,
+        routingError: Int?,
+    ): PersistedStatusTarget? = when (target.persistence) {
+        StatusPersistence.DATA_PACKET ->
+            packetRepository.value.applyOutgoingQueueStatus(target.packet, status, routingError)?.let {
+                PersistedStatusTarget.DataPacket(it.id)
+            }
 
-            StatusPersistence.REACTION ->
-                packetRepository.value.applyOutgoingReactionQueueStatus(target.packet.id, status)?.let {
-                    PersistedStatusTarget.Reaction(it.id)
-                }
-        }
+   
```

**File**: `core/data/src/org/meshtastic/core/data/repository/PacketRepositoryImpl.kt` (modified, +23/-17)
```diff
@@ -314,24 +314,30 @@ class PacketRepositoryImpl(private val dbManager: DatabaseProvider, private val
         .withReadDb { it.packetDao().resolveOutgoingPacket(packet) }
         ?.let { stored -> PersistedPacket(PersistedPacketId(stored.myNodeNum, stored.uuid), stored.data) }
 
-    override suspend fun applyOutgoingQueueStatus(packet: MeshPacket, status: MessageStatus): PersistedPacket? =
-        withContext(dispatchers.io + NonCancellable) {
-            dbManager
-                .withDb { it.packetDao().applyOutgoingQueueStatus(packet, status) }
-                ?.let { stored -> PersistedPacket(PersistedPacketId(stored.myNodeNum, stored.uuid), stored.data) }
-        }
+    override suspend fun applyOutgoingQueueStatus(
+        packet: MeshPacket,
+        status: MessageStatus,
+        routingError: Int?,
+    ): PersistedPacket? = withContext(dispatchers.io + NonCancellable) {
+        dbManager
+            .withDb { it.packetDao().applyOutgoingQueueStatus(packet, status, routingError) }
+            ?.let { stored -> PersistedPacket(PersistedPacketId(stored.myNodeNum, stored.uuid), stored.data) }
+    }
 
-    override suspend fun applyOutgoingReactionQueueStatus(packetId: Int, status: MessageStatus): PersistedReaction? =
-        withContext(dispatchers.io + NonCancellable) {
-            dbManager
-                .withDb { it.packetDao().applyOutgoingReactionQueueStatus(packetId, status) }
-                ?.let { entity ->
-                    PersistedReaction(
-                        id = PersistedReactionId(entity.myNodeNum, entity.replyId, entity.userId, entity.emoji),
-                        reaction = entity.toReaction { null },
-                    )
-                }
-        }
+    override suspend fun applyOutgoingReactionQueueStatus(
+        packetId: Int,
+        status: MessageStatus,
+        routingError: Int?,
+    ): PersistedReaction? = withContext(dispatchers.io + NonCancellable) {
+        dbManager
+            .withDb { it.packetDao().applyOutgoingReactionQueueStatus(packetId, status, routingError) }
+            ?.let { entity ->
+                PersistedReaction(
+                    id = PersistedReactionId(entity.myNodeNum, entity.replyId, entity.userId, entity.emoji),
+                    reaction = entity.toReaction { null },
+                )
+            }
+    }
 
     override suspend fun updateMessageId(d: DataPacket, id: Int) {
         withContext(dispatchers.io) { dbManager.withDb { it.packetDao().updateMessageId(d, id) } }
```

**File**: `core/data/test/org/meshtastic/core/data/manager/PacketHandlerImplTest.kt` (modified, +20/-0)
```diff
@@ -26,6 +26,7 @@ import okio.ByteString.Companion.encodeUtf8
 import okio.ByteString.Companion.toByteString
 import org.meshtastic.core.common.di.asServiceScope
 import org.meshtastic.core.model.DataPacket
+import org.meshtastic.core.model.LocalSendError
 import org.meshtastic.core.model.MessageStatus
 import org.meshtastic.core.model.Node
 import org.meshtastic.core.model.NodeAddress
@@ -191,6 +192,25 @@ class PacketHandlerImplTest {
         fixture.client.disconnect()
         runCurrent()
         assertTrue(fixture.applied(outgoing, MessageStatus.ERROR) > 0)
+        assertEquals(LocalSendError.CONNECTION_LOST, fixture.repository.storedRoutingError(fixture.persistedId(801)))
+        fixture.shutdown()
+    }
+
+    @Test
+    fun `a send still waiting in the SDK queue when the link drops is marked connection lost`() = runTest {
+        val fixture = fixture()
+        fixture.seedRow(811)
+        fixture.seedRow(812)
+        assertTrue(fixture.handler.sendToRadio(packet(811)))
+        assertTrue(fixture.handler.sendToRadio(packet(812)))
+        runCurrent()
+        assertEquals(listOf(811), fixture.sentTextIds())
+
+        fixture.radio.disconnect()
+        fixture.client.disconnect()
+        runCurrent()
+        assertTrue(fixture.applied(packet(812), MessageStatus.ERROR) > 0)
+        assertEquals(LocalSendError.CONNECTION_LOST, fixture.repository.storedRoutingError(fixture.persistedId(812)))
         fixture.shutdown()
     }
 
```

**File**: `core/data/test@jvm/org/meshtastic/core/data/manager/PacketHandlerRoomStatusTest.kt` (modified, +23/-1)
```diff
@@ -35,6 +35,7 @@ import org.meshtastic.core.database.entity.MyNodeEntity
 import org.meshtastic.core.database.getInMemoryDatabaseBuilder
 import org.meshtastic.core.di.CoroutineDispatchers
 import org.meshtastic.core.model.DataPacket
+import org.meshtastic.core.model.LocalSendError
 import org.meshtastic.core.model.MessageStatus
 import org.meshtastic.core.model.NodeAddress
 import org.meshtastic.core.repository.PersistedPacketId
@@ -91,7 +92,28 @@ class PacketHandlerRoomStatusTest {
         fixture.queueStatus(902, result = 32)
         runCurrent()
 
-        assertEquals(MessageStatus.ERROR, fixture.repository.getPacketByPersistedId(id)?.status)
+        val row = fixture.db.packetDao().getPacketByPersistedId(id.myNodeNum, id.uuid)
+        assertEquals(MessageStatus.ERROR, row?.data?.status)
+        // 32 is not a Routing.Error the firmware can mean unambiguously, so the row names a local rejection.
+        assertEquals(LocalSendError.RADIO_REJECTED, row?.routingError)
+        fixture.client.disconnect()
+        fixture.db.close()
+    }
+
+    @Test
+    fun `a rejection naming a routing error stores that error on the Room row`() = runTest {
+        val fixture = fixture()
+        val (id, packet) = fixture.saveUiMessage(packetId = 903)
+
+        fixture.handler.sendData(packet)
+        runCurrent()
+        // Router::send refuses an oversized packet with TOO_LARGE, which reaches the phone as QueueStatus.res.
+        fixture.queueStatus(903, result = Routing.Error.TOO_LARGE.value)
+        runCurrent()
+
+        val row = fixture.db.packetDao().getPacketByPersistedId(id.myNodeNum, id.uuid)
+        assertEquals(MessageStatus.ERROR, row?.data?.status)
+        assertEquals(Routing.Error.TOO_LARGE.value, row?.routingError)
         fixture.client.disconnect()
         fixture.db.close()
     }
```

**File**: `core/database/src/org/meshtastic/core/database/dao/PacketDao.kt` (modified, +21/-5)
```diff
@@ -332,15 +332,25 @@ interface PacketDao {
         outgoingCandidates(packet, findPacketsWithId(packet.id)).singleOrNull()
 
     /**
-     * Resolves and conditionally applies a queue-stage status without racing a terminal ACK/NAK update.
+     * Resolves and conditionally applies a queue-stage status without racing a terminal ACK/NAK update. A non-null
+     * [routingError] is written with the status, in the same update.
      *
      * @return the resolved row as read before the update, or null when no unambiguous outgoing row matches.
      */
     @Transaction
-    suspend fun applyOutgoingQueueStatus(packet: MeshPacket, status: MessageStatus): Packet? {
+    suspend fun applyOutgoingQueueStatus(
+        packet: MeshPacket,
+        status: MessageStatus,
+        routingError: Int? = null,
+    ): Packet? {
         val match = resolveOutgoingPacket(packet) ?: return null
         if (shouldApplyOutgoingQueueStatus(match.data.status, status)) {
-            update(match.copy(data = match.data.copy(status = status)))
+            update(
+                match.copy(
+                    data = match.data.copy(status = status),
+                    routingError = routingError ?: match.routingError,
+                ),
+            )
         }
         return match
     }
@@ -351,9 +361,15 @@ interface PacketDao {
      * @return the resolved reaction as read before the update, or null when no unambiguous non-received row matches.
      */
     @Transaction
-    suspend fun applyOutgoingReactionQueueStatus(packetId: Int, status: MessageStatus): ReactionEntity? {
+    suspend fun applyOutgoingReactionQueueStatus(
+        packetId: Int,
+        status: MessageStatus,
+        routingError: Int? = null,
+    ): ReactionEntity? {
         val match = findReactionsWithId(packetId).singleOrNull { it.status != MessageStatus.RECEIVED } ?: return null
-        if (shouldApplyOutgoingQueueStatus(match.status, status)) update(match.copy(status = status))
+        if (shouldApplyOutgoingQueueStatus(match.status, status)) {
+            update(match.copy(status = status, routingError = routingError ?: match.routingError))
+        }
         return match
     }
 
```

**File**: `core/model/src/org/meshtastic/core/model/LocalSendError.kt` (added, +34/-0)
```diff
@@ -0,0 +1,34 @@
+/*
+ * Copyright (c) 2026 Meshtastic LLC
+ *
+ * This program is free software: you can redistribute it and/or modify
+ * it under the terms of the GNU General Public License as published by
+ * the Free Software Foundation, either version 3 of the License, or
+ * (at your option) any later version.
+ *
+ * This program is distributed in the hope that it will be useful,
+ * but WITHOUT ANY WARRANTY; without even the implied warranty of
+ * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
+ * GNU General Public License for more details.
+ *
+ * You should have received a copy of the GNU General Public License
+ * along with this program.  If not, see <https://www.gnu.org/licenses/>.
+ */
+package org.meshtastic.core.model
+
+/**
+ * Why a send failed before the radio put it on the mesh, stored in `routing_error`. Values sit below -1 (no error) so
+ * they never collide with a [org.meshtastic.proto.Routing.Error].
+ */
+object LocalSendError {
+    /** The radio refused the packet at its transmit queue with a code that names no routing error. */
+    const val RADIO_REJECTED = -2
+
+    /** The link to the radio ended before the radio confirmed the packet. */
+    const val CONNECTION_LOST = -3
+
+    /** The packet never left the app's send queue. */
+    const val NOT_SENT = -4
+
+    fun isLocal(routingError: Int): Boolean = routingError in NOT_SENT..RADIO_REJECTED
+}
```

**File**: `core/model/src/org/meshtastic/core/model/Message.kt` (modified, +24/-1)
```diff
@@ -51,6 +51,12 @@ import org.meshtastic.core.resources.message_routing_error_rate_limit_exceeded_d
 import org.meshtastic.core.resources.message_routing_error_timeout_detail
 import org.meshtastic.core.resources.message_routing_error_too_large
 import org.meshtastic.core.resources.message_routing_error_too_large_detail
+import org.meshtastic.core.resources.message_send_error_connection_lost
+import org.meshtastic.core.resources.message_send_error_connection_lost_detail
+import org.meshtastic.core.resources.message_send_error_not_sent
+import org.meshtastic.core.resources.message_send_error_not_sent_detail
+import org.meshtastic.core.resources.message_send_error_radio_rejected
+import org.meshtastic.core.resources.message_send_error_radio_rejected_detail
 import org.meshtastic.core.resources.message_status_ack_proof_invalid
 import org.meshtastic.core.resources.message_status_delivered
 import org.meshtastic.core.resources.message_status_enroute
@@ -145,6 +151,12 @@ fun getMessageRoutingErrorStringResFrom(routingError: Int): StringResource = whe
     Routing.Error.ADMIN_PUBLIC_KEY_UNAUTHORIZED.value ->
         Res.string.message_routing_error_admin_public_key_unauthorized
 
+    LocalSendError.RADIO_REJECTED -> Res.string.message_send_error_radio_rejected
+
+    LocalSendError.CONNECTION_LOST -> Res.string.message_send_error_connection_lost
+
+    LocalSendError.NOT_SENT -> Res.string.message_send_error_not_sent
+
     else -> getStringResFrom(routingError)
 }
 
@@ -185,6 +197,12 @@ fun getMessageRoutingErrorDetailResFrom(routingError: Int): StringResource? = wh
     Routing.Error.ADMIN_PUBLIC_KEY_UNAUTHORIZED.value ->
         Res.string.message_routing_error_admin_public_key_unauthorized_detail
 
+    LocalSendError.RADIO_REJECTED -> Res.string.message_send_error_radio_rejected_detail
+
+    LocalSendError.CONNECTION_LOST -> Res.string.message_send_error_connection_lost_detail
+
+    LocalSendError.NOT_SENT -> Res.string.message_send_error_not_sent_detail
+
     else -> null
 }
 
@@ -223,7 +241,12 @@ fun getMessageStatusStringRes(
     isDirectMessage: Boolean = false,
     ackProofStatus: Int = 0,
 ): Pair<StringResource, StringResource> {
-    val title = if (routingError > 0) Res.string.error else Res.string.message_delivery_status
+    val title =
+        if (status == MessageStatus.ERROR && (routingError > 0 || LocalSendError.isLocal(routingError))) {
+            Res.string.error
+        } else {
+            Res.string.message_delivery_status
+        }
     val proven = MeshPacket.AckProofStatus.fromValue(ackProofStatus) == MeshPacket.AckProofStatus.ACK_PROOF_VALID
     val text =
         when {
```

#### Recent Merged Pull Requests:
- **PR #8639** (2026-12-17): chore: Scheduled updates (Firmware, Hardware, Translations) (@jamesarich)
- **PR #8638** (2026-12-17): docs: update CHANGELOG.md (@jamesarich)
- **PR #8637** (2026-12-17): chore: Scheduled updates (Firmware, Hardware, Translations) (@jamesarich)
- **PR #8636** (2026-12-17): build(deps): toolchain-plugins v0.3.5 (@jamesarich)
- **PR #8635** (2026-12-17): build: generate the license lists with kmp-toolchain's aboutlibraries plugin (@jamesarich)
- **PR #8634** (2026-12-17): chore(deps): meshtastic-sdk 0.9.2 and takpacket-sdk 0.11.4 (@jamesarich)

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

## X. messaging): a stale ACK timeout no longer fails a resent message

**RULE**:
When implementing operations in `core/data/src/org/meshtastic/core/data/manager/PacketHandlerImpl.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshtastic/Meshtastic-Android. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3929ccf6`: messaging): a stale ACK timeout no longer fails a resent message. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/data/src/org/meshtastic/core/data/manager/PacketHandlerImpl.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
            SendFailure.AckTimeout ->
                target?.let { scheduleSendAckTimeout(session, database, it, packet.id, Duration.ZERO) }
                    target?.let { scheduleSendAckTimeout(session, database, it, packet.id) }
                    persisted.packet.id,
                    persisted.reaction.packetId,
     * armed, is still selected; reconnecting re-arms the selected database's rows. A retry keeps the row but sends
     * under a new packet ID, so the timer writes only while the row still carries [packetId].
        packetId: Int,
                            packetRepository.value.timeOutEnroutePacket(
                                target.id,
                                packetId,
                                Routing.Error.TIMEOUT.value,
                            )
                            packetRepository.value.timeOutEnrouteReaction(
                                target.id,
                                packetId,
                                Routing.Error.TIMEOUT.value,
                            )
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
            SendFailure.AckTimeout -> target?.let { scheduleSendAckTimeout(session, database, it, Duration.ZERO) }
                    target?.let { scheduleSendAckTimeout(session, database, it) }
     * armed, is still selected; reconnecting re-arms the selected database's rows.
                            packetRepository.value.timeOutEnroutePacket(target.id, Routing.Error.TIMEOUT.value)
                            packetRepository.value.timeOutEnrouteReaction(target.id, Routing.Error.TIMEOUT.value)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3929ccf6` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
