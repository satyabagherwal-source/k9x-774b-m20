# Domain K — Quality & Verification Intelligence: Quality & Verification Intelligence: meshtastic-meshtastic-android-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshtastic-meshtastic-android-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T15:02:08.345Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshtastic-meshtastic-android-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshtastic-meshtastic-android-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T15:02:08.345Z`  
> **Learning ID**: `LEARN-EVO-meshtastic-meshtastic-android-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain K (Quality & Verification Intelligence)
- **Secondary Corroborating Domains**: B (Product Intelligence), G (Architecture Intelligence), H (Technical Construction Intelligence), I (Content & Information Intelligence), F (Design Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), C (Market & Business Intelligence), A (Human & Need Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 71%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshtastic-meshtastic-android-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshtastic-meshtastic-android-learnings.md`  
> **Source**: github ([https://github.com/meshtastic/Meshtastic-Android](https://github.com/meshtastic/Meshtastic-Android))  
> **Source Version**: `57b484bc`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-07T15:01:57.644Z  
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
> **Harvest Timestamp**: 2026-12-07T15:01:57.638Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meshtastic/Meshtastic-Android`
- **Description**: Android application for Meshtastic
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1966 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `androidApp/src/google/kotlin/org/meshtastic/app/GoogleMeshUtilApplication.kt`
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

### Core Architecture Module: `androidApp/src/google/kotlin/org/meshtastic/app/ai/appfunctions/AppFunctionStateSync.kt`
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

import android.content.Context
import android.os.Build
import androidx.appfunctions.AppFunctionException
import androidx.appfunctions.AppFunctionManager
import androidx.appfunctions.AppFunctionName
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
    private val context: Context,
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

    private suspend fun syncStates(desired: List<Pair<String, Boolean>>) {
        val manager = AppFunctionManager.getInstance(context) ?: return

        repeat(MAX_SYNC_ATTEMPTS) { attempt ->
            val pending = pendingWrites(desired, readStates(manager, desired.map { it.first }))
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

    /** System state per function id, or null when it cannot be read — in which case every write is attempted. */
    private suspend fun readStates(manager: AppFunctionManager, functionIds: List<String>): Map<String, Boolean>? =
        try {
            manager.getAppFunctionStates(functionIds.map { AppFunctionName(context.packageName, it) }).associate {
                it.functionName.functionIdentifier to it.isEnabled
            }
        } catch (e: AppFunctionException) {
            Logger.d(e) { "AppFunction states unreadable; writing all toggles" }
            null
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

### Core Architecture Module: `androidApp/src/google/kotlin/org/meshtastic/app/map/offline/pmtiles/OfflineVectorRenderer.kt`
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
        private set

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

        isSupportedDevice = bundledSqliteLoads(::loadBundledSqlite)
        if (!isSupportedDevice) {
            disableAppEntryPoints()
            return
        }

        val appGraph = createAppGraph()
        graph = appGraph
        AppGraphHolder.graph = appGraph
        // A test may have installed its own WorkManager before the Application runs.
        if (!WorkManager.isInitialized()) WorkManager.initialize(this, workManagerConfiguration)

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
            accessors.discoveryScanEngine.restoreInterruptedSessionsOnReconnect { homePreset ->
                serviceRepository.setErrorMessage(
                    getStringSuspend(Res.string.discovery_interrupted_scan_restored, homePreset),
                    Severity.Warn,
```

### Core Architecture Module: `appShell/src/commonMain/kotlin/org/meshtastic/appshell/MeshServiceLifecycle.kt`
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

### Core Architecture Module: `core/barcode/src/fdroid/kotlin/org/meshtastic/core/barcode/BarcodeAnalyzerFactory.kt`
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
package org.meshtastic.core.barcode

import androidx.camera.core.ImageAnalysis
import com.google.zxing.BarcodeFormat
import com.google.zxing.BinaryBitmap
import com.google.zxing.DecodeHintType
import com.google.zxing.MultiFormatReader
import com.google.zxing.PlanarYUVLuminanceSource
import com.google.zxing.common.HybridBinarizer
import java.nio.ByteBuffer

/**
 * Creates a CameraX [ImageAnalysis.Analyzer] that decodes QR codes using ZXing.
 *
 * This is the F-Droid flavor implementation; the Google flavor uses ML Kit instead.
 */
internal fun createBarcodeAnalyzer(onResult: (String) -> Unit): ImageAnalysis.Analyzer {
    val reader =
        MultiFormatReader().apply {
            // Without this, MultiFormatReader tries every supported format (DataMatrix,
            // PDF417, Aztec, Code128/39, EAN/UPC, ...) on every camera frame even though
            // this analyzer only ever wants QR codes — narrowing it is a meaningful
            // per-frame CPU/battery win during an active scan session.
            setHints(mapOf(DecodeHintType.POSSIBLE_FORMATS to listOf(BarcodeFormat.QR_CODE)))
        }

    return ImageAnalysis.Analyzer { imageProxy ->
        try {
            val lumaPlane = imageProxy.planes[0]
            val buffer: ByteBuffer = lumaPlane.buffer.duplicate()
            val data = ByteArray(buffer.remaining())
            buffer.get(data)

            val width = imageProxy.width
            val height = imageProxy.height
            val source = PlanarYUVLuminanceSource(data, lumaPlane.rowStride, height, 0, 0, width, height, false)
            val binaryBitmap = BinaryBitmap(HybridBinarizer(source))

            val result = reader.decodeWithState(binaryBitmap)
            result.text?.let { onResult(it) }
        } catch (_: Exception) {
            // Ignore decoding errors — no barcode found in this frame
        } finally {
            imageProxy.close()
        }
    }
}

```

### Core Architecture Module: `core/barcode/src/google/kotlin/org/meshtastic/core/barcode/BarcodeAnalyzerFactory.kt`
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
package org.meshtastic.core.barcode

import androidx.camera.core.ExperimentalGetImage
import androidx.camera.core.ImageAnalysis
import co.touchlab.kermit.Logger
import com.google.mlkit.vision.barcode.BarcodeScannerOptions
import com.google.mlkit.vision.barcode.BarcodeScanning
import com.google.mlkit.vision.barcode.common.Barcode
import com.google.mlkit.vision.common.InputImage

/**
 * Creates a CameraX [ImageAnalysis.Analyzer] that decodes QR codes using Google ML Kit.
 *
 * This is the Google flavor implementation; the F-Droid flavor uses ZXing instead.
 */
@androidx.annotation.OptIn(ExperimentalGetImage::class)
internal fun createBarcodeAnalyzer(onResult: (String) -> Unit): ImageAnalysis.Analyzer {
    val options = BarcodeScannerOptions.Builder().setBarcodeFormats(Barcode.FORMAT_QR_CODE).build()
    val scanner = BarcodeScanning.getClient(options)

    return ImageAnalysis.Analyzer { imageProxy ->
        val mediaImage = imageProxy.image
        if (mediaImage != null) {
            val image = InputImage.fromMediaImage(mediaImage, imageProxy.imageInfo.rotationDegrees)
            scanner
                .process(image)
                .addOnSuccessListener { barcodes ->
                    for (barcode in barcodes) {
                        barcode.rawValue?.let { onResult(it) }
                    }
                }
                .addOnFailureListener { Logger.e { "Barcode scanning failed: ${it.message}" } }
                .addOnCompleteListener { imageProxy.close() }
        } else {
            imageProxy.close()
        }
    }
}

```

### Core Architecture Module: `core/barcode/src/main/kotlin/org/meshtastic/core/barcode/BarcodeScannerProvider.kt`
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
package org.meshtastic.core.barcode

import androidx.camera.compose.CameraXViewfinder
import androidx.camera.core.CameraSelector
import androidx.camera.core.ImageAnalysis
import androidx.camera.core.Preview
import androidx.camera.core.SurfaceRequest
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.key
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberUpdatedState
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.semantics.heading
import androidx.compose.ui.semantics.semantics
import androidx.compose.ui.unit.dp
import androidx.compose.ui.window.Dialog
import androidx.core.content.ContextCompat
import androidx.lifecycle.LifecycleOwner
import androidx.lifecycle.compose.LocalLifecycleOwner
import co.touchlab.kermit.Logger
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.asExecutor
import org.jetbrains.compose.resources.stringResource
import org.meshtastic.core.resources.Res
import org.meshtastic.core.resources.camera_permission
import org.meshtastic.core.resources.camera_permission_rationale
import org.meshtastic.core.resources.camera_unavailable
import org.meshtastic.core.ui.component.BarcodeScannerFrame
import org.meshtastic.core.ui.component.PermissionRecoveryCard
import org.meshtastic.core.ui.util.BarcodeScanner
import org.meshtastic.core.ui.util.PermissionStatus
import org.meshtastic.core.ui.util.rememberCameraPermissionState
import java.util.concurrent.CancellationException
import java.util.concurrent.ExecutionException
import java.util.concurrent.Future
import java.util.concurrent.atomic.AtomicBoolean

@Composable
fun rememberBarcodeScanner(onResult: (String?) -> Unit): BarcodeScanner {
    var showDialog by remember { mutableStateOf(false) }
    var pendingScan by remember { mutableStateOf(false) }
    var showPermissionRecovery by remember { mutableStateOf(false) }
    val cameraPermission = rememberCameraPermissionState()
    val currentStatus = rememberUpdatedState(cameraPermission.status)

    LaunchedEffect(cameraPermission.status) {
        when {
            // A grant arrived for a scan the user asked for — either the pending request or the recovery card's
            // "Grant"/"Open settings" round-trip. Open the scanner and clear both pending flags.
            cameraPermission.isGranted && (pendingScan || showPermissionRecovery) -> {
                showDialog = true
                pendingScan = false
                showPermissionRecovery = false
            }

            // The pending request completed without a grant — surface a recovery card instead of failing silently.
            pendingScan && cameraPermission.status != PermissionStatus.NOT_REQUESTED -> {
                showPermissionRecovery = true
                pendingScan = false
            }
        }
    }

    if (showDialog) {
        BarcodeScannerDialog(
            onResult = {
                showDialog = false
                onResult(it)
            },
        )
    }

    if (showPermissionRecovery) {
        Dialog(onDismissRequest = { showPermissionRecovery = false }) {
            Surface(shape = MaterialTheme.shapes.large) {
                Column(modifier = Modifier.padding(16.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
                    // Heading gives screen readers context for the standalone dialog (unlike the in-sheet Compass
                    // card).
                    Text(
                        text = stringResource(Res.string.camera_permission),
                        style = MaterialTheme.typography.titleMedium,
                        modifier = Modifier.semantics { heading() },
                    )
                    PermissionRecoveryCard(
                        state = cameraPermission,
                        rationale = stringResource(Res.string.camera_permission_rationale),
                    )
                }
            }
        }
    }

    return remember {
        object : BarcodeScanner {
            override fun startScan() {
                when (currentStatus.value) {
                    PermissionStatus.GRANTED -> showDialog = true

                    PermissionStatus.PERMANENTLY_DENIED -> showPermissionRecovery = true

                    else -> {
                        pendingScan = true
                        cameraPermission.request()
                    }
                }
            }
        }
    }
}

@Composable
private fun BarcodeScannerDialog(onResult: (String?) -> Unit) {
    var isCameraReady by remember { mutableStateOf(false) }
    var hasCameraError by remember { mutableStateOf(false) }
    var scannerAttempt by remember { mutableIntStateOf(0) }
    val resultGate = remember { SingleScanResultGate() }
    val currentOnResult by rememberUpdatedState(onResult)
    val context = LocalContext.current
    val mainExecutor = remember(context) { ContextCompat.getMainExecutor(context) }

    fun deliverResult(result: String?) {
        resultGate.tryDeliver(result) { value -> mainExecutor.execute { currentOnResult(value) } }
    }

    BarcodeScannerFrame(
        onClose = { deliverResult(null) },
        showReticle = isCameraReady,
        errorMessage = if (hasCameraError) stringResource(Res.string.camera_unavailable) else null,
        onRetry = {
            hasCameraError = false
            scannerAttempt++
        },
    ) { _ ->
        key(scannerAttempt) {
            ScannerView(
                onResult = { deliverResult(it) },
                onCameraReady = {
                    isCameraReady = it
                    if (it) hasCameraError = false
                },
                onCameraError = {
                    isCameraReady = false
                    hasCameraError = true
                },
            )
        }
    }
}

@Suppress("LongMethod", "InjectDispatcher") // CameraX analysis wants an Executor; the default pool backs it
@Composable
private fun ScannerView(onResult: (String) -> Unit, onCameraReady: (Boolean) -> Unit, onCameraError: () -> Unit) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    val cameraExecutor = remember { Dispatchers.Default.asExecutor() }
    val currentOnResult by rememberUpdatedState(onResult)
    val currentOnCameraReady by rememberUpdatedState(onCameraReady)
    val currentOnCameraError by rememberUpdatedState(onCameraError)
    val disposed = remember { AtomicBoolean(false) }
    val boundCameraProvider = remember { mutableStateOf<ProcessCameraProvider?>(null) }
    val boundPreview = remember { mutableStateOf<Preview?>(null) }
    val boundImageAnalysis = remember { mutableStateOf<ImageAnalysis?>(null) }
    var surfaceRequest by remember { mutableStateOf<SurfaceRequest?>(null) }

    DisposableEffect(Unit) {
        onDispose {
            disposed.set(true)
            surfaceRequest?.willNotProvideSurface()
            surfaceRequest = null
            cleanupCameraUseCases(
                cameraProvider = boundCameraProvider.value,
                preview = boundPreview.value,
                imageAnalysis = boundImageAnalysis.value,
            )
            currentOnCameraReady(false)
        }
    }

    LaunchedEffect(Unit) {
        val cameraProviderFuture = ProcessCameraProvider.getInstance(context)
        cameraProviderFuture.addListener(
            {
                if (disposed.get()) return@addListener

                val cameraProvider = getCameraProvider(cameraProviderFuture)
                if (cameraProvider == null) {
                    if (!disposed.get()) currentOnCameraError()
                    return@addListener
                }

                if (disposed.get()) return@addListener

                val preview = Preview.Builder().build()
                preview.setSurfaceProvider { request ->
                    if (!disposed.get()) {
                        surfaceRequest = request
                        currentOnCameraReady(true)
                    } else {
                        request.willNotProvideSurface()
                    }
                }

                val imageAnalysis =
                    ImageAnalysis.Builder()
                        .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
                        .build()
                        .also { analysis ->
                            analysis.setAnalyzer(cameraExecutor, createBarcodeAnalyzer { currentOnResult(it) })
                        }

                if (bindCameraUseCases(cameraProvider, lifecycleOwner, preview, imageAnalysis)) {
     
```

### Core Architecture Module: `core/barcode/src/main/kotlin/org/meshtastic/core/barcode/SingleScanResultGate.kt`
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
package org.meshtastic.core.barcode

import java.util.concurrent.atomic.AtomicBoolean

/** Allows a scanner session to complete exactly once, either with a scan result or a dismiss result. */
class SingleScanResultGate {
    private val delivered = AtomicBoolean(false)

    /**
     * Attempts to deliver a scanner result once.
     *
     * The gate is consumed before [onResult] runs. If [onResult] throws, later delivery attempts are still ignored.
     */
    fun tryDeliver(result: String?, onResult: (String?) -> Unit): Boolean {
        if (!delivered.compareAndSet(false, true)) return false
        onResult(result)
        return true
    }
}

```

### Core Architecture Module: `core/ble/src/androidMain/kotlin/org/meshtastic/core/ble/AndroidBluetoothRepository.kt`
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
package org.meshtastic.core.ble

import android.Manifest
import android.annotation.SuppressLint
import android.bluetooth.BluetoothAdapter
import android.bluetooth.BluetoothManager
import android.content.Context
import android.content.pm.PackageManager
import android.os.Build
import androidx.core.content.ContextCompat
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.coroutineScope
import co.touchlab.kermit.Logger
import dev.zacsweers.metro.AppScope
import dev.zacsweers.metro.ContributesBinding
import dev.zacsweers.metro.Named
import dev.zacsweers.metro.SingleIn
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch
import kotlinx.coroutines.plus
import kotlinx.coroutines.withTimeoutOrNull
import org.meshtastic.core.common.di.PROCESS_LIFECYCLE
import org.meshtastic.core.common.hasBluetoothLe
import org.meshtastic.core.di.CoroutineDispatchers
import kotlin.time.Duration
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds

private val BOND_TIMEOUT = 30.seconds
private val BOND_STATE_POLL_INTERVAL = 500.milliseconds

// Fixed two-poll grace for slow BOND_NONE -> BOND_BONDING transitions after createBond() returns true.
// Tune this or track observed transition latency if a specific OEM needs a longer window.
private val CREATED_BOND_NONE_GRACE = BOND_STATE_POLL_INTERVAL + BOND_STATE_POLL_INTERVAL
internal const val BOND_FAILED_OR_REJECTED_MESSAGE = "Bonding failed or rejected"

/** Android implementation of [BluetoothRepository]. */
@Suppress("TooManyFunctions")
@SingleIn(AppScope::class)
@ContributesBinding(AppScope::class)
class AndroidBluetoothRepository(
    private val context: Context,
    private val dispatchers: CoroutineDispatchers,
    @Named(PROCESS_LIFECYCLE) private val processLifecycle: Lifecycle,
) : BluetoothRepository {
    private val bluetoothAdapter: BluetoothAdapter? =
        (context.getSystemService(Context.BLUETOOTH_SERVICE) as? BluetoothManager)?.adapter

    override val isSupported: Boolean = context.hasBluetoothLe()

    private val _state = MutableStateFlow(BluetoothState(hasPermissions = hasBluetoothPermissions()))
    override val state: StateFlow<BluetoothState> = _state.asStateFlow()

    private val deviceCache = mutableMapOf<String, MeshtasticBleDevice>()

    private val bondEvents = BondEventReceiver(context, processLifecycle.coroutineScope + dispatchers.default)

    init {
        processLifecycle.coroutineScope.launch(dispatchers.default) { updateBluetoothState() }
    }

    private fun hasBluetoothPermissions(): Boolean = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        val hasConnect =
            ContextCompat.checkSelfPermission(context, Manifest.permission.BLUETOOTH_CONNECT) ==
                PackageManager.PERMISSION_GRANTED
        val hasScan =
            ContextCompat.checkSelfPermission(context, Manifest.permission.BLUETOOTH_SCAN) ==
                PackageManager.PERMISSION_GRANTED
        hasConnect && hasScan
    } else {
        // Pre-Android 12: classic Bluetooth permissions are install-time.
        true
    }

    override fun refreshState() {
        processLifecycle.coroutineScope.launch(dispatchers.default) { updateBluetoothState() }
    }

    override fun isValid(bleAddress: String): Boolean = BluetoothAdapter.checkBluetoothAddress(bleAddress)

    @Suppress("TooGenericExceptionThrown", "TooGenericExceptionCaught", "SwallowedException")
    @SuppressLint("MissingPermission")
    override suspend fun bond(device: BleDevice, pin: String?) {
        val macAddress = device.address
        bondEvents.watch(macAddress)
        val remoteDevice =
            bluetoothAdapter?.getRemoteDevice(macAddress) ?: throw Exception("Bluetooth adapter unavailable")

        if (remoteDevice.bondState == android.bluetooth.BluetoothDevice.BOND_BONDED) {
            updateBluetoothState()
            return
        }

        try {
            val bonded =
                withTimeoutOrNull(BOND_TIMEOUT) {
                    val result = CompletableDeferred<Unit>()
                    val receiver = createBondReceiver(macAddress, result)

                    val filter =
                        android.content.IntentFilter(android.bluetooth.BluetoothDevice.ACTION_BOND_STATE_CHANGED)
                    // The Bluetooth app sends this under its own uid, which a NOT_EXPORTED receiver refuses. It is a
                    // protected broadcast, so exporting admits no other sender.
                    ContextCompat.registerReceiver(context, receiver, filter, ContextCompat.RECEIVER_EXPORTED)

                    var pinReceiver: android.content.BroadcastReceiver? = null
                    try {
                        // Registered before createBond() so the pairing request it triggers cannot slip past, and
                        // inside the try so the PIN never outlives this bond attempt.
                        pinReceiver = pin?.let { registerPairingPinReceiver(macAddress, it) }
                        val start = startOrObserveBond(remoteDevice, result)
                        awaitBondResult(remoteDevice, result, start)
                    } finally {
                        unregisterBondReceiver(receiver)
                        pinReceiver?.let(::unregisterBondReceiver)
                    }
                    // Reaching here means the suspended bond wait completed before BOND_TIMEOUT.
                    true
                } ?: (remoteDevice.bondState == android.bluetooth.BluetoothDevice.BOND_BONDED)

            if (!bonded) {
                throw Exception("Timed out waiting for bonding to complete")
            }
        } finally {
            updateBluetoothState()
        }
    }

    @Suppress("TooGenericExceptionCaught")
    @SuppressLint("MissingPermission")
    private fun startOrObserveBond(
        remoteDevice: android.bluetooth.BluetoothDevice,
        result: CompletableDeferred<Unit>,
    ): BondWaitStart {
        var start = BondWaitStart()
        try {
            if (!result.isCompleted) {
                if (remoteDevice.bondState == android.bluetooth.BluetoothDevice.BOND_BONDED) {
                    result.complete(Unit)
                } else if (remoteDevice.createBond()) {
                    start = BondWaitStart(createdBond = true)
                } else {
                    // createBond() returns false when a bond is already in flight (a GATT operation on a
                    // secured characteristic starts one) or already established, so bondState decides.
                    when (remoteDevice.bondState) {
                        android.bluetooth.BluetoothDevice.BOND_BONDED -> {
                            result.complete(Unit)
                        }

                        android.bluetooth.BluetoothDevice.BOND_BONDING -> {
                            // Bond already in progress; leave the receiver registered to resolve it on
                            // the terminal BOND_BONDED / BOND_NONE transition instead of treating this
                            // as a failure.
                            Logger.d { "createBond() returned false but bonding is already in progress" }
                            start = BondWaitStart(bondingObserved = true)
                        }

                        else -> {
                            result.completeExceptionally(Exception("Failed to initiate bonding"))
                        }
                    }
                }
            }
        } catch (e: Exception) {
            result.completeExceptionally(e)
        }
        return start
    }

    private data class BondWaitStart(val bondingObserved: Boolean = false, val createdBond: Boolean = false)

    @SuppressLint("MissingPermission")
    private suspend fun awaitBondResult(
        remoteDevice: android.bluetooth.BluetoothDevice,
        result: CompletableDeferred<Unit>,
        start: BondWaitStart,
    ) {
        var bondingWasInFlight = start.bondingObserved
        // createBond() returning true only queues the request: BOND_BONDING can lag it, and a request the
        // stack then fails stays BOND_NONE with no broadcast. Tolerate two polled BOND_NONE samples
        // (polls 1-2), then fail on the third persistent BOND_NONE.
        var createdBondNoneGraceRemaining =
            if (start.createdBond) {
                CREATED_BOND_NONE_GRACE
            } else {
                Duration.ZERO
            }

        while (!result.isCompleted) {
            val completedFromReceiver =
                withTimeoutOrNull(BOND_STATE_POLL_INTERVAL) {
                    result.await()
                    true
                } == true

            if (!completedFromReceiver) {
                when (remoteDevice.bondState) {
                    android.bluetooth.BluetoothDevice.BOND_BONDED -> {
                        result.complete(Unit)
                    }

                    android.bluetooth.BluetoothDevice.BOND_BONDING -> {
                        // Once polling observes BOND_BONDING, a later BOND_NONE is terminal. Keep this
                        // defensive for any path that observes i
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #8433** (2026-12-07): **[Bug]: Desktop (Linux .deb): jpackage launcher crashes with SIGSEGV before the JVM starts (JDK-8380085)**
  *Symptoms*: ### Contact Details  roombobcat (Discord)  ### Checklist  - [x] I am able to reproduce the bug with the latest version.  - [x] I have updated to the latest *Alpha* firmware, and am able to reproduce the bug. Many issues are fixed quickly in alpha before the general beta release.  - [x] I made sure that there are no existing **OPEN or CLOSED issues** which I could contribute my information to.  - [x] I have taken the time to fill in all the required details. I understand that the bug report will be dismissed otherwise.  - [x] This issue contains only one bug.  - [x] I have read and understood the **Contribution Guidelines**.  - [x] I agree to follow this project's Code of Conduct  - [x] I actually read this list, and should be taken seriously.   ### Affected app version  2.8.5 (meshtastic-desktop_2.8.5_amd64.deb, Linux desktop build)  ### Affected Android version  N/A - Linux desktop build, not Android. Arch Linux, glibc 2.43, KDE Plasma on Wayland  ### Affected phone model  N/A - desktop PC, x86-64  ### Affected node model  N/A - the crash happens before the JVM starts, so no node is involved  ### Affected node firmware version  N/A - not firmware related; the node on hand runs 2.7.26  ### Steps to reproduce the bug  1. Install `meshtastic-desktop_2.8.5_amd64.deb`. (I repackaged it for Arch, but the app image itself is unmodified and the .deb installs to the same `/opt/meshtastic-desktop` path either way.) 2. Run the bundled launcher in a loop. Pinning to one core makes the r

- **Issue #8430** (2026-12-07): **[Bug]: Meshtastic Desktop TAK Server sends periodic takPong heartbeats using incorrect CoT type t-x-d-d instead of t-x-c-t-r**
  *Symptoms*: ### Contact Details  _No response_  ### Checklist  - [x] I am able to reproduce the bug with the latest version.  - [x] I have updated to the latest *Alpha* firmware, and am able to reproduce the bug. Many issues are fixed quickly in alpha before the general beta release.  - [x] I made sure that there are no existing **OPEN or CLOSED issues** which I could contribute my information to.  - [x] I have taken the time to fill in all the required details. I understand that the bug report will be dismissed otherwise.  - [x] This issue contains only one bug.  - [x] I have read and understood the **Contribution Guidelines**.  - [x] I agree to follow this project's Code of Conduct  - [x] I actually read this list, and should be taken seriously.   ### Affected app version  2.8.5  ### Affected Android version  N/A Desktop App running on linux  ### Affected phone model  N/A Lenovo Desktop running LMDE7  ### Affected node model  Heltec v3  ### Affected node firmware version   2.8.3.65961e2  ### Steps to reproduce the bug  ### Steps to Reproduce  1. Install and launch Meshtastic Desktop 2.8.5. 2. Connect a Meshtastic radio/node to the desktop application. 3. Navigate to Settings → Advanced → TAK Server. 4. Enable the built-in Local TAK Server. 5. Export the TAK Server configuration package and import it into a TAK client. 6. Configure TAK-X CIV 5.8.0 to connect to the Meshtastic TAK Server using the supplied TLS credentials and `127.0.0.1:8089`. 7. Establish the connection and leave it run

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

### Incident Patch 1: `557eae85` (2026-12-05)
**Commit Message**: fix(xr): keep real summits in the terrain grid, add tile timeouts and retries (#8426)

**File**: `feature/map-terrain/src/commonMain/kotlin/org/meshtastic/feature/map/terrain/spatial/SpatialHeightGrid.kt` (modified, +4/-3)
```diff
@@ -129,8 +129,9 @@ class SpatialHeightGrid(
     }
 
     /**
-     * Sea clamp, median-of-9 despike (the source data has isolated spikes on water), flat water, then uncovered cells
-     * sit at the lowest covered height with a short feathered slope into it.
+     * Sea clamp, flat water (a cell whose 3x3 median is in the water band flattens, which removes isolated water
+     * spikes; every other cell keeps its own height), then uncovered cells sit at the lowest covered height with a
+     * short feathered slope into it.
      */
     fun cleaned(featherCells: Int = 6): SpatialHeightGrid {
         val count = columns * rows
@@ -153,7 +154,7 @@ class SpatialHeightGrid(
                     }
                 }
                 val median = medianOfNine(window)
-                filtered[index] = if (median < 0.5f) 0f else median
+                filtered[index] = if (median < 0.5f) 0f else clamped[index]
             }
         }
 
```

**File**: `feature/map-terrain/src/commonTest/kotlin/org/meshtastic/feature/map/terrain/spatial/SpatialTerrainTest.kt` (modified, +28/-0)
```diff
@@ -142,6 +142,34 @@ class SpatialTerrainTest {
         assertEquals(0f, grid.baseElevation)
     }
 
+    private fun coveredGrid(size: Int, height: (column: Int, row: Int) -> Float) = SpatialHeightGrid(
+        size,
+        size,
+        FloatArray(size * size) { height(it % size, it / size) },
+        BooleanArray(size * size) { true },
+        0f,
+        0f,
+    )
+
+    @Test
+    fun `cleaned keeps a one-cell summit and a one-cell ridge`() {
+        val summit =
+            coveredGrid(9) { column, row -> if (column == 4 && row == 4) 400f else 100f }.cleaned(featherCells = 0)
+        assertEquals(400f, summit.heights[4 * 9 + 4])
+        assertEquals(400f, summit.maxElevation)
+
+        val ridge = coveredGrid(9) { column, _ -> if (column == 4) 250f else 100f }.cleaned(featherCells = 0)
+        for (row in 0 until 9) assertEquals(250f, ridge.heights[row * 9 + 4])
+    }
+
+    @Test
+    fun `cleaned flattens a spike on water`() {
+        val water =
+            coveredGrid(9) { column, row -> if (column == 4 && row == 4) 12f else 0.3f }.cleaned(featherCells = 0)
+        assertTrue(water.heights.all { it == 0f })
+        assertEquals(0f, water.maxElevation)
+    }
+
     @Test
     fun `median of nine ignores a spike`() {
         val window = floatArrayOf(5f, 5f, 5f, 5f, 900f, 5f, 5f, 5f, 5f)
```

**File**: `feature/xr/build.gradle.kts` (modified, +3/-0)
```diff
@@ -28,6 +28,7 @@ android {
 
 dependencies {
     implementation(projects.core.common)
+    implementation(projects.core.network)
     implementation(projects.core.repository)
     implementation(projects.core.resources)
     implementation(projects.core.ui)
@@ -51,6 +52,8 @@ dependencies {
     implementation(libs.androidx.xr.scenecore)
 
     testImplementation(kotlin("test-junit"))
+    testImplementation(libs.ktor.client.mock)
+    testImplementation(libs.kotlinx.coroutines.test)
     // configureTestOptions() turns on useJUnitPlatform(), so the vintage engine is what runs JUnit 4 tests.
     testRuntimeOnly(libs.junit.vintage.engine)
 }
```

**File**: `feature/xr/src/main/kotlin/org/meshtastic/feature/xr/SpatialShell.kt` (modified, +2/-1)
```diff
@@ -33,6 +33,7 @@ import androidx.compose.runtime.DisposableEffect
 import androidx.compose.runtime.getValue
 import androidx.compose.runtime.mutableStateOf
 import androidx.compose.runtime.remember
+import androidx.compose.runtime.saveable.rememberSaveable
 import androidx.compose.runtime.setValue
 import androidx.compose.ui.Alignment
 import androidx.compose.ui.Modifier
@@ -76,7 +77,7 @@ fun SpatialShell(
     val context = LocalContext.current
     val session = LocalSession.current
     val openAtLaunch = remember(context) { opensMapAtLaunch(context) }
-    var mapShown by remember { mutableStateOf(openAtLaunch) }
+    var mapShown by rememberSaveable { mutableStateOf(openAtLaunch) }
     if (openAtLaunch && session != null) {
         DisposableEffect(session) {
             session.scene.requestFullSpace()
```

**File**: `feature/xr/src/main/kotlin/org/meshtastic/feature/xr/SpatialTerrainMap.kt` (modified, +1/-1)
```diff
@@ -194,7 +194,7 @@ fun SpatialTerrainMap(
     val circle = SpatialZoom.circle(full, maxZoom.pow(committed.toDouble()), null)
     val motion = remember { SpatialWheelMotion() }
     var ground by remember { mutableStateOf<Ground?>(null) }
-    val http = remember { HttpClient() }
+    val http = remember { terrainHttpClient() }
     val cache = remember(full) { TerrainCache() }
     var layerId by rememberSaveable { mutableStateOf(imagery.firstOrNull()?.id) }
     val layer = imagery.firstOrNull { it.id == layerId }
```

**File**: `feature/xr/src/main/kotlin/org/meshtastic/feature/xr/TerrainHttp.kt` (added, +42/-0)
```diff
@@ -0,0 +1,42 @@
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
+package org.meshtastic.feature.xr
+
+import io.ktor.client.HttpClient
+import io.ktor.client.HttpClientConfig
+import io.ktor.client.engine.okhttp.OkHttp
+import io.ktor.client.plugins.HttpRequestRetry
+import io.ktor.client.plugins.HttpTimeout
+import org.meshtastic.core.network.HttpClientDefaults
+import org.meshtastic.core.network.configureDefaultRetry
+
+/**
+ * The terrain tile client: the shared timeouts and retry policy, but its own instance so tile URLs, which place the
+ * mesh, never reach the app client's logging or telemetry.
+ */
+internal fun terrainHttpClient(): HttpClient = HttpClient(OkHttp) { terrainDefaults() }
+
+/** The shared timeouts and retry policy. */
+internal fun HttpClientConfig<*>.terrainDefaults() {
+    // HttpRequestRetry must be installed before HttpTimeout so timed-out requests are retried.
+    install(HttpRequestRetry) { configureDefaultRetry() }
+    install(HttpTimeout) {
+        requestTimeoutMillis = HttpClientDefaults.REQUEST_TIMEOUT_MS
+        connectTimeoutMillis = HttpClientDefaults.TIMEOUT_MS
+        socketTimeoutMillis = HttpClientDefaults.TIMEOUT_MS
+    }
+}
```

**File**: `feature/xr/src/test/kotlin/org/meshtastic/feature/xr/TerrainHttpTest.kt` (added, +71/-0)
```diff
@@ -0,0 +1,71 @@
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
+package org.meshtastic.feature.xr
+
+import io.ktor.client.HttpClient
+import io.ktor.client.engine.mock.MockEngine
+import io.ktor.client.engine.mock.respond
+import io.ktor.client.plugins.HttpTimeout
+import io.ktor.http.HttpStatusCode
+import kotlinx.coroutines.delay
+import kotlinx.coroutines.runBlocking
+import kotlinx.coroutines.test.runTest
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertNull
+
+class TerrainHttpTest {
+    @Test
+    fun `a transient server error is retried before the tile is read`() = runTest {
+        val statuses = ArrayDeque(listOf(HttpStatusCode.ServiceUnavailable, HttpStatusCode.NotFound))
+        var requests = 0
+        val engine = MockEngine {
+            requests++
+            respond(content = "", status = statuses.removeFirst())
+        }
+
+        val tile =
+            HttpClient(engine) { terrainDefaults() }
+                .use { MapterhornElevationSource(it).elevationTile(z = 10, x = 163, y = 357) }
+
+        assertNull(tile)
+        assertEquals(2, requests)
+    }
+
+    @Test
+    fun `a timed out request is retried before the tile is read`() = runBlocking {
+        var requests = 0
+        val engine = MockEngine {
+            requests++
+            if (requests == 1) {
+                delay(5_000)
+            }
+            respond(content = "", status = HttpStatusCode.NotFound)
+        }
+
+        val tile =
+            HttpClient(engine) {
+                terrainDefaults()
+                // Only shortens the timeout; plugin order still comes from terrainDefaults().
+                install(HttpTimeout) { requestTimeoutMillis = 200 }
+            }
+                .use { MapterhornElevationSource(it).elevationTile(z = 10, x = 163, y = 357) }
+
+        assertNull(tile)
+        assertEquals(2, requests)
+    }
+}
```

---

### Incident Patch 2: `57b484bc` (2026-12-07)
**Commit Message**: fix(ui): derive SNR floor from active spreading factor (#8398)

**File**: `androidApp/src/google/kotlin/org/meshtastic/app/xr/SpatialShellViewModel.kt` (modified, +12/-12)
```diff
@@ -37,6 +37,7 @@ import org.meshtastic.app.map.offline.pmtiles.OfflineRegionStore
 import org.meshtastic.core.common.util.LocaleUnitsProvider
 import org.meshtastic.core.common.util.MeasurementSystem
 import org.meshtastic.core.di.CoroutineDispatchers
+import org.meshtastic.core.model.snrLimit
 import org.meshtastic.core.repository.NodeRepository
 import org.meshtastic.core.repository.RadioConfigRepository
 import org.meshtastic.core.repository.ServiceRepository
@@ -60,13 +61,12 @@ private val INFRASTRUCTURE_ROLES =
         Config.DeviceConfig.Role.CLIENT_BASE,
     )
 
-private fun signalOf(snr: Float, preset: Config.LoRaConfig.ModemPreset?): SpatialSignal =
-    when (determineSignalQuality(snr, preset)) {
-        Quality.GOOD -> SpatialSignal.GOOD
-        Quality.FAIR -> SpatialSignal.FAIR
-        Quality.BAD -> SpatialSignal.BAD
-        Quality.NONE -> SpatialSignal.NONE
-    }
+private fun signalOf(snr: Float, snrLimit: Float): SpatialSignal = when (determineSignalQuality(snr, snrLimit)) {
+    Quality.GOOD -> SpatialSignal.GOOD
+    Quality.FAIR -> SpatialSignal.FAIR
+    Quality.BAD -> SpatialSignal.BAD
+    Quality.NONE -> SpatialSignal.NONE
+}
 
 /** Feeds the spatial shell: positioned nodes, the last trace route, contour units and the offline building source. */
 @ViewModelKey
@@ -81,12 +81,12 @@ class SpatialShellViewModel(
     dispatchers: CoroutineDispatchers,
 ) : ViewModel() {
 
-    // The node list rates signal against the connected radio's preset, so the table does too.
-    private val preset: Flow<Config.LoRaConfig.ModemPreset?> =
-        radioConfigRepository.localConfigFlow.map { it.lora?.modem_preset }.distinctUntilChanged()
+    // The node list rates signal against the connected radio's demodulation floor, so the table does too.
+    private val snrLimit: Flow<Float> =
+        radioConfigRepository.localConfigFlow.map { it.lora.snrLimit }.distinctUntilChanged()
 
     val snapshots: StateFlow<List<SpatialNodeSnapshot>> =
-        combine(nodeRepository.nodeDBbyNum, nodeRepository.ourNodeInfo, preset) { nodes, ours, preset ->
+        combine(nodeRepository.nodeDBbyNum, nodeRepository.ourNodeInfo, snrLimit) { nodes, ours, snrLimit ->
             nodes.values
                 .filter { it.validPosition != null }
                 .map {
@@ -101,7 +101,7 @@ class SpatialShellViewModel(
                         viaMqtt = it.viaMqtt,
                         hopsAway = it.hopsAway,
                         signal =
-                        it.snr.takeIf { snr -> snr != Float.MAX_VALUE }?.let { snr -> signalOf(snr, preset) },
+                        it.snr.takeIf { snr -> snr != Float.MAX_VALUE }?.let { snr -> signalOf(snr, snrLimit) },
                         isInfrastructure = it.user.role in INFRASTRUCTURE_ROLES,
                         lastHeard = it.lastHeard,
                     )
```

**File**: `core/model/src/commonMain/kotlin/org/meshtastic/core/model/ChannelOption.kt` (modified, +47/-12)
```diff
@@ -34,6 +34,51 @@ import org.meshtastic.proto.Config.LoRaConfig.RegionCode
 val ModemPreset?.snrLimit: Float
     get() = (ChannelOption.from(this) ?: ChannelOption.DEFAULT).snrLimit
 
+/**
+ * The demodulation floor of the radio running this LoRa config: its preset's with `use_preset` on, else its own
+ * `spread_factor`'s ([effectiveSpreadingFactor]). A null config (none received yet) falls back to LongFast.
+ */
+val LoRaConfig?.snrLimit: Float
+    get() = snrLimitForSpreadingFactor(this?.effectiveSpreadingFactor ?: ChannelOption.DEFAULT.spreadingFactor)
+
+/**
+ * The spreading factor the radio uses with this config, as firmware's `applyModemConfig` picks it: the preset's with
+ * `use_preset` on (LongFast's for a preset it doesn't know), else `spread_factor` ([validSpreadingFactor]).
+ */
+val LoRaConfig.effectiveSpreadingFactor: Int
+    get() =
+        if (use_preset) {
+            (ChannelOption.from(modem_preset) ?: ChannelOption.DEFAULT).spreadingFactor
+        } else {
+            validSpreadingFactor(spread_factor)
+        }
+
+/**
+ * The SNR (in dB) a packet sent with [spreadingFactor] needs to be demodulated: -7.5 dB at SF7, 2.5 dB lower per step.
+ * Bandwidth does not move it: a narrower channel lets in less noise, which already raises the SNR the radio reports. A
+ * spreading factor firmware would not run counts as the one it runs instead ([validSpreadingFactor]).
+ */
+fun snrLimitForSpreadingFactor(spreadingFactor: Int): Float =
+    SNR_FLOOR_SF7_DB - SNR_FLOOR_PER_SF_DB * (validSpreadingFactor(spreadingFactor) - SNR_FLOOR_ANCHOR_SF)
+
+/** [spreadingFactor] as firmware runs it: 5 through 12, anything else as 11 (firmware's `clampSpreadFactor`). */
+private fun validSpreadingFactor(spreadingFactor: Int): Int =
+    if (spreadingFactor in MIN_SPREADING_FACTOR..MAX_SPREADING_FACTOR) spreadingFactor else DEFAULT_SPREADING_FACTOR
+
+/** SF7's demodulation floor, the anchor for [snrLimitForSpreadingFactor]. */
+private const val SNR_FLOOR_SF7_DB = -7.5f
+
+/** Each spreading-factor step doubles the symbol length, buying 2.5 dB of demodulation floor. */
+private const val SNR_FLOOR_PER_SF_DB = 2.5f
+
+/** The spreading factor [SNR_FLOOR_SF7_DB] describes. */
+private const val SNR_FLOOR_ANCHOR_SF = 7
+
+/** Firmware's spreading-factor range (`LORA_SF_MIN`, `LORA_SF_MAX`) and its fallback outside it (`LORA_SF_DEFAULT`). */
+private const val MIN_SPREADING_FACTOR = 5
+private const val MAX_SPREADING_FACTOR = 12
+private const val DEFAULT_SPREADING_FACTOR = 11
+
 /**
  * With `use_preset` on, keeps `coding_rate` only while it raises the preset's own coding rate, and stores 0 ("use the
  * preset's") otherwise, so a value firmware ignores never sits in the config looking like it applies. A manual config,
@@ -387,10 +432,9 @@ enum class ChannelOption(
     TINY_SLOW(ModemPreset.TINY_SLOW, spreadingFactor = 8, codingRate = 6, minFirmware = FIRMWARE_2_8),
     ;
 
-    // Semtech demodulation floor: -7.5 dB at SF7, improving 2.5 dB per SF step.
-    // Bandwidth changes sensitivity in dBm, not this SNR threshold.
+    /** This preset's demodulation floor ([snrLimitForSpreadingFactor]). */
     val snrLimit: Float
-        get() = SNR_FLOOR_SF7_DB - SNR_FLOOR_PER_SF_DB * (spreadingFactor - MIN_SPREADING_FACTOR)
+        get() = snrLimitForSpreadingFactor(spreadingFactor)
 
     /**
      * The coding rates `coding_rate` can raise this preset to while `use_preset` is on. Firmware applies it over the
@@ -410,15 +454,6 @@ enum class ChannelOption(
         /** The most redundant LoRa coding rate, 4/8. */
         const val MAX_CODING_RATE = 8
 
-        /** SF7's demodulation floor, the anchor for [snrLimit]. */
-        private const val SNR_FLOOR_SF7_DB = -7.5f
-
-        /** Each spreading-factor step doubles the symbol length, buying 2.5 dB of demodulation floor. */
-        private const val SNR_FLOOR_PER_SF_DB = 2.5f
-
-        /** The lowest spreading factor any Meshtastic preset uses, and the anchor [SNR_FLOOR_SF7_DB] describes. */
-        private const val MIN_SPREADING_FACTOR = 7
-
         /** The default channel option for new configurations. */
         val DEFAULT = LONG_FAST
 
```

**File**: `core/model/src/commonTest/kotlin/org/meshtastic/core/model/ChannelOptionTest.kt` (modified, +41/-0)
```diff
@@ -117,6 +117,47 @@ class ChannelOptionTest {
         assertEquals(manual, manual.normalizeCodingRateOverride())
     }
 
+    @Test
+    fun a_custom_config_rates_against_its_own_spreading_factor() {
+        assertEquals(-7.5f, customConfig(spreadFactor = 7).snrLimit)
+        assertEquals(-20f, customConfig(spreadFactor = 12).snrLimit)
+        assertEquals(-2.5f, customConfig(spreadFactor = 5).snrLimit)
+    }
+
+    @Test
+    fun a_spreading_factor_firmware_would_not_run_counts_as_eleven() {
+        assertEquals(11, customConfig(spreadFactor = 0).effectiveSpreadingFactor)
+        assertEquals(11, customConfig(spreadFactor = 13).effectiveSpreadingFactor)
+        assertEquals(ModemPreset.LONG_FAST.snrLimit, snrLimitForSpreadingFactor(4))
+    }
+
+    @Test
+    fun a_preset_config_ignores_a_leftover_spread_factor() {
+        val config =
+            presetConfig(ModemPreset.SHORT_FAST, codingRate = 0)
+                .newBuilder()
+                .also { wb -> wb.spread_factor = 12 }
+                .build()
+
+        assertEquals(7, config.effectiveSpreadingFactor)
+        assertEquals(ModemPreset.SHORT_FAST.snrLimit, config.snrLimit)
+    }
+
+    @Test
+    fun no_config_rates_against_long_fast() {
+        val none: LoRaConfig? = null
+
+        assertEquals(ModemPreset.LONG_FAST.snrLimit, none.snrLimit)
+    }
+
+    private fun customConfig(spreadFactor: Int) = LoRaConfig.Builder()
+        .also { wb ->
+            wb.use_preset = false
+            wb.modem_preset = ModemPreset.LONG_FAST
+            wb.spread_factor = spreadFactor
+        }
+        .build()
+
     private fun presetConfig(preset: ModemPreset, codingRate: Int) = LoRaConfig.Builder()
         .also { wb ->
             wb.use_preset = true
```

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/component/BuildNodeDescription.kt` (modified, +3/-3)
```diff
@@ -21,6 +21,7 @@ import androidx.compose.runtime.Immutable
 import org.jetbrains.compose.resources.pluralStringResource
 import org.jetbrains.compose.resources.stringResource
 import org.meshtastic.core.common.util.DateFormatter
+import org.meshtastic.core.model.ChannelOption
 import org.meshtastic.core.model.util.TimeConstants
 import org.meshtastic.core.resources.Res
 import org.meshtastic.core.resources.a11y_node_battery
@@ -36,7 +37,6 @@ import org.meshtastic.core.resources.node_incomplete
 import org.meshtastic.core.resources.now
 import org.meshtastic.core.resources.unknown
 import org.meshtastic.core.ui.util.formatAgo
-import org.meshtastic.proto.Config.LoRaConfig.ModemPreset
 
 private const val MAX_BATTERY_PERCENT = 100
 
@@ -89,7 +89,7 @@ internal fun buildNodeDescription(
     viaMqtt: Boolean,
     strings: NodeDescriptionStrings,
     lastHeardIsRelative: Boolean = true,
-    modemPreset: ModemPreset? = null,
+    snrLimit: Float = ChannelOption.DEFAULT.snrLimit,
     isUnknownUser: Boolean = false,
 ): String = buildString {
     append(name)
@@ -132,7 +132,7 @@ internal fun buildNodeDescription(
     // Rated from SNR alone: RSSI cannot indicate demodulability without the noise floor, and the old `rssi < 0` gate
     // suppressed the announcement for a genuine 0 dBm reading.
     if (hopsAway == 0 && !viaMqtt && snr != null) {
-        val quality = determineSignalQuality(snr, modemPreset)
+        val quality = determineSignalQuality(snr, snrLimit)
         append(", ")
         append(strings.signal.replace("%s", quality.name.lowercase()))
     }
```

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/component/LoraSignalIndicator.kt` (modified, +13/-18)
```diff
@@ -38,7 +38,6 @@ import org.jetbrains.compose.resources.StringResource
 import org.jetbrains.compose.resources.stringResource
 import org.jetbrains.compose.resources.vectorResource
 import org.meshtastic.core.common.util.MetricFormatter
-import org.meshtastic.core.model.snrLimit
 import org.meshtastic.core.resources.Res
 import org.meshtastic.core.resources.bad
 import org.meshtastic.core.resources.fair
@@ -57,8 +56,7 @@ import org.meshtastic.core.ui.theme.StatusColors.StatusGreen
 import org.meshtastic.core.ui.theme.StatusColors.StatusOrange
 import org.meshtastic.core.ui.theme.StatusColors.StatusRed
 import org.meshtastic.core.ui.theme.StatusColors.StatusYellow
-import org.meshtastic.core.ui.util.LocalModemPreset
-import org.meshtastic.proto.Config.LoRaConfig.ModemPreset
+import org.meshtastic.core.ui.util.LocalSnrLimit
 
 // RSSI display bands match Apple's getRssiColor; quality needs SNR and a preset instead.
 const val RSSI_GOOD_THRESHOLD = -115
@@ -94,10 +92,10 @@ private const val SIZE_ICON_DP = 16
 fun LoraSignalIndicator(
     snr: Float?,
     modifier: Modifier = Modifier,
-    modemPreset: ModemPreset? = LocalModemPreset.current,
+    snrLimit: Float = LocalSnrLimit.current,
     contentColor: Color = MaterialTheme.colorScheme.onSurface,
 ) {
-    val quality = snr?.let { determineSignalQuality(it, modemPreset) }
+    val quality = snr?.let { determineSignalQuality(it, snrLimit) }
     Column(
         verticalArrangement = Arrangement.Center,
         horizontalAlignment = Alignment.CenterHorizontally,
@@ -119,9 +117,9 @@ fun LoraSignalIndicator(
 
 /** Renders nothing when [snr] is absent — 0 dB is a real reading, so it must not stand in for "no reading". */
 @Composable
-fun Snr(snr: Float?, modifier: Modifier = Modifier, modemPreset: ModemPreset? = LocalModemPreset.current) {
+fun Snr(snr: Float?, modifier: Modifier = Modifier, snrLimit: Float = LocalSnrLimit.current) {
     if (snr == null) return
-    val color: Color = determineSignalQuality(snr, modemPreset).color.invoke()
+    val color: Color = determineSignalQuality(snr, snrLimit).color.invoke()
 
     Text(
         modifier = modifier,
@@ -151,32 +149,29 @@ fun Rssi(rssi: Int?, modifier: Modifier = Modifier, label: String = stringResour
 }
 
 /**
- * Rates link quality from SNR relative to the active modem preset's demodulation floor ([ModemPreset.snrLimit]). A
- * given SNR means different things per preset — e.g. -15 dB is excellent on LongSlow (SF12) but unusable on ShortFast
- * (SF7) — so a fixed threshold mis-rates most presets.
+ * Rates link quality from SNR relative to the radio's demodulation floor, [snrLimit] (`LoRaConfig?.snrLimit`, set by
+ * its spreading factor). A given SNR means different things per spreading factor — e.g. -15 dB is excellent on LongSlow
+ * (SF12) but unusable on ShortFast (SF7) — so a fixed threshold mis-rates most presets.
  *
  * RSSI alone cannot indicate whether a signal is demodulable without knowing the noise floor, so it is ignored unless
  * both [rssi] and [noiseFloor] are known (design#15, android#6826): when both are present, `(rssi - noiseFloor)` is
- * rated against the same preset-relative bands as SNR and the *worse* of the two tiers wins — a strong SNR reading over
+ * rated against the same floor-relative bands as SNR and the *worse* of the two tiers wins — a strong SNR reading over
  * a noisy channel is still a bad link. With either missing, the rating is SNR-only, unchanged from #5446.
  *
- * A null/unknown [modemPreset] falls back to the LongFast default limit.
- *
  * Without a noise floor, fixed RSSI thresholds cannot account for the preset's bandwidth, so rating stays SNR-only.
  */
-fun determineSignalQuality(snr: Float, modemPreset: ModemPreset?, rssi: Int? = null, noiseFloor: Int? = null): Quality {
-    val limit = modemPreset.snrLimit
-    val snrMargin = snr - limit
+fun determineSignalQuality(snr: Float, snrLimit: Float, rssi: Int? = null, noiseFloor: Int? = null): Quality {
+    val snrMargin = snr - snrLimit
     val margin =
         if (rssi != null && noiseFloor != null) {
-            minOf(snrMargin, (rssi - noiseFloor) - limit)
+            minOf(snrMargin, (rssi - noiseFloor) - snrLimit)
         } else {
             snrMargin
         }
     return qualityForMargin(margin)
 }
 
-/** Classifies a demodulation-floor margin (dB above [ModemPreset.snrLimit]) into a [Quality] band. */
+/** Classifies a demodulation-floor margin (dB above the floor) into a [Quality] band. */
 private fun qualityForMargin(margin: Float): Quality = when {
     margin > 0f -> Quality.GOOD
     margin > -SNR_FAIR_OFFSET -> Quality.FAIR
```

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/component/MeshtasticAppShell.kt` (modified, +5/-5)
```diff
@@ -28,8 +28,8 @@ import org.meshtastic.core.navigation.NodeDetailRoute
 import org.meshtastic.core.navigation.NodesRoute
 import org.meshtastic.core.ui.util.LocalMeasurementSystem
 import org.meshtastic.core.ui.util.LocalMeshActivity
-import org.meshtastic.core.ui.util.LocalModemPreset
 import org.meshtastic.core.ui.util.LocalNoiseFloor
+import org.meshtastic.core.ui.util.LocalSnrLimit
 import org.meshtastic.core.ui.viewmodel.UIViewModel
 
 /**
@@ -67,17 +67,17 @@ fun MeshtasticAppShell(
         },
     )
 
-    // Provided once here so signal-quality rating is preset-relative (and blends in the noise floor, design#15) and
-    // units follow the locale across all screens without per-screen plumbing.
-    val modemPreset by uiViewModel.modemPreset.collectAsStateWithLifecycle()
+    // Provided once here so signal-quality rating is relative to the radio's demodulation floor (and blends in the
+    // noise floor, design#15) and units follow the locale across all screens without per-screen plumbing.
+    val snrLimit by uiViewModel.snrLimit.collectAsStateWithLifecycle()
     val noiseFloor by uiViewModel.noiseFloor.collectAsStateWithLifecycle()
     val measurementSystem by uiViewModel.measurementSystem.collectAsStateWithLifecycle()
 
     MeshtasticSnackbarProvider(snackbarManager = uiViewModel.snackbarManager, hostModifier = hostModifier) {
         // Provide the activity FLOW (stable ref) — not a collected value — so it costs no recomposition; only the
         // local-node connection badge collects it, animating in the draw phase. See LocalMeshActivity.
         CompositionLocalProvider(
-            LocalModemPreset provides modemPreset,
+            LocalSnrLimit provides snrLimit,
             LocalNoiseFloor provides noiseFloor,
             LocalMeasurementSystem provides measurementSystem,
             LocalMeshActivity provides uiViewModel.meshActivity,
```

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/component/NodeItem.kt` (modified, +5/-5)
```diff
@@ -78,7 +78,7 @@ import org.meshtastic.core.ui.icon.Notes
 import org.meshtastic.core.ui.icon.SignalOff
 import org.meshtastic.core.ui.theme.StatusColors.StatusGreen
 import org.meshtastic.core.ui.theme.StatusColors.StatusOrange
-import org.meshtastic.core.ui.util.LocalModemPreset
+import org.meshtastic.core.ui.util.LocalSnrLimit
 import org.meshtastic.sdk.ConnectionState
 
 private const val GRID_COLUMNS = 3
@@ -133,9 +133,9 @@ fun NodeItem(
     // plain lambda.
     val roleLabel = stringResource(thatNode.user.role.label)
     val a11yStrings = rememberNodeDescriptionStrings(hopsAway = thatNode.hopsAway)
-    val modemPreset = LocalModemPreset.current
+    val snrLimit = LocalSnrLimit.current
     val nodeDescription =
-        remember(thatNode, distance, a11yStrings, modemPreset, roleLabel) {
+        remember(thatNode, distance, a11yStrings, snrLimit, roleLabel) {
             buildNodeDescription(
                 name = originalLongName,
                 isOnline = thatNode.isOnline,
@@ -148,7 +148,7 @@ fun NodeItem(
                 snr = thatNode.snrOrNull,
                 viaMqtt = thatNode.viaMqtt,
                 strings = a11yStrings,
-                modemPreset = modemPreset,
+                snrLimit = snrLimit,
                 isUnknownUser = thatNode.isUnknownUser,
             )
         }
@@ -324,7 +324,7 @@ private fun NodeSignalRow(thatNode: Node, isThisNode: Boolean, contentColor: Col
                                 Snr(snr)
                                 Rssi(rssi)
                                 if (snr != null) {
-                                    val quality = determineSignalQuality(snr, LocalModemPreset.current)
+                                    val quality = determineSignalQuality(snr, LocalSnrLimit.current)
                                     IconInfo(
                                         icon = vectorResource(quality.icon),
                                         contentDescription = stringResource(Res.string.signal_quality),
```

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/component/NodeItemCompact.kt` (modified, +5/-5)
```diff
@@ -92,7 +92,7 @@ import org.meshtastic.core.ui.icon.Temperature
 import org.meshtastic.core.ui.icon.Unmessageable
 import org.meshtastic.core.ui.icon.role
 import org.meshtastic.core.ui.theme.StatusColors.StatusYellow
-import org.meshtastic.core.ui.util.LocalModemPreset
+import org.meshtastic.core.ui.util.LocalSnrLimit
 
 private const val COMPACT_ICON_SIZE_DP = 16
 
@@ -142,9 +142,9 @@ fun NodeItemCompact(
     // plain lambda.
     val roleLabel = stringResource(thatNode.user.role.label)
     val a11yStrings = rememberNodeDescriptionStrings(hopsAway = thatNode.hopsAway)
-    val modemPreset = LocalModemPreset.current
+    val snrLimit = LocalSnrLimit.current
     val nodeDescription =
-        remember(thatNode, distance, lastHeardIsRelative, a11yStrings, modemPreset) {
+        remember(thatNode, distance, lastHeardIsRelative, a11yStrings, snrLimit) {
             buildNodeDescription(
                 name = longName,
                 isOnline = thatNode.isOnline,
@@ -158,7 +158,7 @@ fun NodeItemCompact(
                 viaMqtt = thatNode.viaMqtt,
                 strings = a11yStrings,
                 lastHeardIsRelative = lastHeardIsRelative,
-                modemPreset = modemPreset,
+                snrLimit = snrLimit,
                 isUnknownUser = thatNode.isUnknownUser,
             )
         }
@@ -359,7 +359,7 @@ private fun CompactHealthRow(
         // Signal quality, rated from SNR alone — RSSI is not part of the rating (#5446), so it must not gate it.
         val directSnr = thatNode.snrOrNull?.takeIf { thatNode.hopsAway == 0 && !thatNode.viaMqtt }
         if (showSignal && directSnr != null) {
-            val quality = determineSignalQuality(directSnr, LocalModemPreset.current)
+            val quality = determineSignalQuality(directSnr, LocalSnrLimit.current)
             add(
                 @Composable {
                     IconInfo(
```

---

### Incident Patch 3: `9be975e6` (2026-12-07)
**Commit Message**: fix(network): retry timed-out and rate-limited API requests (#8436)

**File**: `core/network/src/commonMain/kotlin/org/meshtastic/core/network/HttpClientDefaults.kt` (modified, +35/-10)
```diff
@@ -17,16 +17,21 @@
 package org.meshtastic.core.network
 
 import io.ktor.client.HttpClientConfig
+import io.ktor.client.network.sockets.ConnectTimeoutException
+import io.ktor.client.network.sockets.SocketTimeoutException
 import io.ktor.client.plugins.DefaultRequest
 import io.ktor.client.plugins.HttpRequestRetry
 import io.ktor.client.plugins.HttpRequestRetryConfig
+import io.ktor.client.plugins.HttpRequestTimeoutException
 import io.ktor.client.plugins.HttpTimeout
 import io.ktor.client.plugins.contentnegotiation.ContentNegotiation
 import io.ktor.client.plugins.logging.LogLevel
 import io.ktor.client.plugins.logging.Logging
 import io.ktor.client.request.header
 import io.ktor.http.HttpHeaders
+import io.ktor.http.HttpStatusCode
 import io.ktor.serialization.kotlinx.json.json
+import kotlinx.coroutines.CancellationException
 import kotlinx.serialization.json.Json
 
 /**
@@ -37,15 +42,21 @@ object HttpClientDefaults {
     const val TIMEOUT_MS = 30_000L
 
     /**
-     * Timeout in milliseconds for a whole request. Deliberately generous: the API has been measured taking 20-60s to
-     * serve `github/firmware/list` and `resource/deviceHardware`, and callers use stale-while-revalidate caching so
-     * nothing user-facing waits on this deadline.
+     * Timeout in milliseconds for a whole request, applied to each attempt. Deliberately generous: the API has been
+     * measured taking 20-60s to serve `github/firmware/list` and `resource/deviceHardware`, and callers use
+     * stale-while-revalidate caching so nothing user-facing waits on this deadline.
      */
     const val REQUEST_TIMEOUT_MS = 90_000L
 
-    /** Maximum number of automatic retries on server errors (5xx) and transient connection/IO failures. */
+    /** Maximum number of automatic retries on server errors (5xx), rate limiting (429) and transient IO failures. */
     const val MAX_RETRIES = 3
 
+    /**
+     * A timeout is retried only while the request has failed fewer than this many times before, for any reason, so at
+     * most one more attempt than this waits out its own [REQUEST_TIMEOUT_MS].
+     */
+    const val MAX_TIMEOUT_RETRIES = 1
+
     /**
      * Base URL for the Meshtastic public API, installed via the `DefaultRequest` plugin.
      *
@@ -94,12 +105,13 @@ fun HttpClientConfig<*>.installApiDefaults(json: Json, userAgent: String?, logRe
         url(HttpClientDefaults.API_BASE_URL)
         if (userAgent != null) header(HttpHeaders.UserAgent, userAgent)
     }
+    // Retry must be installed before HttpTimeout, or timeouts are never retried.
+    install(HttpRequestRetry) { configureDefaultRetry() }
     install(HttpTimeout) {
         requestTimeoutMillis = HttpClientDefaults.REQUEST_TIMEOUT_MS
         connectTimeoutMillis = HttpClientDefaults.TIMEOUT_MS
         socketTimeoutMillis = HttpClientDefaults.TIMEOUT_MS
     }
-    install(HttpRequestRetry) { configureDefaultRetry() }
     if (logRequests) {
         install(Logging) {
             logger = KermitHttpLogger
@@ -111,12 +123,25 @@ fun HttpClientConfig<*>.installApiDefaults(json: Json, userAgent: String?, logRe
 /**
  * Shared [io.ktor.client.plugins.HttpRequestRetry] policy for every engine.
  *
- * Retries on 5xx server errors and on transient connection/IO failures (dropped sockets, DNS blips, read timeouts) —
- * the common failure mode on flaky cellular — with exponential backoff. [HttpClientDefaults.MAX_RETRIES] applies to
- * both rules.
+ * Retries 5xx server errors, 429 rate limiting and transient connection/IO failures (dropped sockets, DNS blips) up to
+ * [HttpClientDefaults.MAX_RETRIES] times with exponential backoff, honoring `Retry-After`. A timeout is retried only
+ * within the first [HttpClientDefaults.MAX_TIMEOUT_RETRIES] attempts, because Ktor counts every kind of retry together.
  */
 fun HttpRequestRetryConfig.configureDefaultRetry() {
-    retryOnServerErrors(maxRetries = HttpClientDefaults.MAX_RETRIES)
-    retryOnException(maxRetries = HttpClientDefaults.MAX_RETRIES, retryOnTimeout = true)
+    retryIf(maxRetries = HttpClientDefaults.MAX_RETRIES) { _, response ->
+        response.status.value in SERVER_ERRORS || response.status == HttpStatusCode.TooManyRequests
+    }
+    retryOnExceptionIf(maxRetries = HttpClientDefaults.MAX_RETRIES) { _, cause ->
+        when {
+            cause.isTimeout() -> retryCount <= HttpClientDefaults.MAX_TIMEOUT_RETRIES
+            cause is CancellationException -> false
+            else -> true
+        }
+    }
     exponentialDelay()
 }
+
+private val SERVER_ERRORS = 500..599
+
+private fun Throwable.isTimeout(): Boolean = generateSequence(this) { it.cause }
+    .any { it is HttpRequestTimeoutException || it is ConnectTimeoutException || it is SocketTimeoutException }
```

**File**: `core/network/src/commonTest/kotlin/org/meshtastic/core/network/InstallApiDefaultsTest.kt` (modified, +97/-0)
```diff
@@ -20,16 +20,23 @@ import io.ktor.client.HttpClient
 import io.ktor.client.engine.mock.MockEngine
 import io.ktor.client.engine.mock.respond
 import io.ktor.client.plugins.HttpRequestRetry
+import io.ktor.client.plugins.HttpRequestTimeoutException
 import io.ktor.client.plugins.HttpTimeout
 import io.ktor.client.plugins.logging.Logging
 import io.ktor.client.plugins.pluginOrNull
 import io.ktor.client.request.HttpRequestData
 import io.ktor.client.request.get
 import io.ktor.http.HttpHeaders
+import io.ktor.http.HttpStatusCode
+import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.delay
 import kotlinx.coroutines.test.runTest
+import kotlinx.coroutines.withContext
+import kotlinx.io.IOException
 import kotlinx.serialization.json.Json
 import kotlin.test.Test
 import kotlin.test.assertEquals
+import kotlin.test.assertFailsWith
 import kotlin.test.assertNotNull
 import kotlin.test.assertNull
 
@@ -68,6 +75,96 @@ class InstallApiDefaultsTest {
         }
     }
 
+    @Test
+    fun aTimedOutRequestIsRetried() = runTest {
+        var attempts = 0
+        val client =
+            HttpClient(MockEngine) {
+                engine {
+                    addHandler {
+                        if (attempts++ == 0) delay(5_000)
+                        respond("{}")
+                    }
+                }
+                installApiDefaults(Json, userAgent = null, logRequests = false)
+                // Repeated install merges config and keeps the plugin's position; this only shortens the timeout.
+                install(HttpTimeout) { requestTimeoutMillis = 200 }
+                install(HttpRequestRetry) { delayMillis { 0 } }
+            }
+
+        // Ktor's request timeout runs on real time, not the test scheduler.
+        val status = withContext(Dispatchers.Default) { client.use { it.get("resource/deviceHardware").status } }
+
+        assertEquals(HttpStatusCode.OK, status)
+        assertEquals(2, attempts)
+    }
+
+    @Test
+    fun aRateLimitedRequestIsRetried() = runTest {
+        var attempts = 0
+        val client =
+            HttpClient(MockEngine) {
+                engine {
+                    addHandler {
+                        if (attempts++ == 0) respond("", HttpStatusCode.TooManyRequests) else respond("{}")
+                    }
+                }
+                installApiDefaults(Json, userAgent = null, logRequests = false)
+                install(HttpRequestRetry) { delayMillis { 0 } }
+            }
+
+        val status = client.use { it.get("resource/deviceHardware").status }
+
+        assertEquals(HttpStatusCode.OK, status)
+        assertEquals(2, attempts)
+    }
+
+    @Test
+    fun aRequestThatKeepsTimingOutIsTriedTwice() = runTest {
+        var attempts = 0
+        val client =
+            HttpClient(MockEngine) {
+                engine {
+                    addHandler {
+                        attempts++
+                        delay(5_000)
+                        respond("{}")
+                    }
+                }
+                installApiDefaults(Json, userAgent = null, logRequests = false)
+                install(HttpTimeout) { requestTimeoutMillis = 200 }
+                install(HttpRequestRetry) { delayMillis { 0 } }
+            }
+
+        withContext(Dispatchers.Default) {
+            client.use { assertFailsWith<HttpRequestTimeoutException> { it.get("resource/deviceHardware") } }
+        }
+
+        assertEquals(2, attempts)
+    }
+
+    @Test
+    fun anIoErrorIsRetriedThreeTimes() = runTest {
+        var attempts = 0
+        val client =
+            HttpClient(MockEngine) {
+                engine {
+                    addHandler {
+                        attempts++
+                        throw IOException("reset")
+                    }
+                }
+                installApiDefaults(Json, userAgent = null, logRequests = false)
+                install(HttpRequestRetry) { delayMillis { 0 } }
+            }
+
+        withContext(Dispatchers.Default) {
+            client.use { assertFailsWith<IOException> { it.get("resource/deviceHardware") } }
+        }
+
+        assertEquals(1 + HttpClientDefaults.MAX_RETRIES, attempts)
+    }
+
     @Test
     fun requestsAreLoggedOnlyWhenAsked() {
         client(userAgent = null).use { assertNull(it.pluginOrNull(Logging)) }
```

#### Recent Merged Pull Requests:
- **PR #8439** (2026-12-07): fix(desktop): load device images in release builds (@jamesarich)
- **PR #8438** (2026-12-07): build(desktop): ship the release app as one jar (@jamesarich)
- **PR #8437** (2026-12-07): fix(tak): send the keepalive as a t-x-c-t-r pong (@jamesarich)
- **PR #8436** (2026-12-07): fix(network): retry timed-out and rate-limited API requests (@jamesarich)
- **PR #8435** (2026-12-07): chore: Scheduled updates (Firmware, Hardware, Translations) (@jamesarich)
- **PR #8434** (2026-12-07): chore: Scheduled updates (Graphs, Baseline Profile) (@jamesarich)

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

## X. xr): keep real summits in the terrain grid, add tile timeouts and retries

**RULE**:
When implementing operations in `feature/map-terrain/src/commonMain/kotlin/org/meshtastic/feature/map/terrain/spatial/SpatialHeightGrid.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshtastic/Meshtastic-Android. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `557eae85`: xr): keep real summits in the terrain grid, add tile timeouts and retries. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `feature/map-terrain/src/commonMain/kotlin/org/meshtastic/feature/map/terrain/spatial/SpatialHeightGrid.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
     * Sea clamp, flat water (a cell whose 3x3 median is in the water band flattens, which removes isolated water
     * spikes; every other cell keeps its own height), then uncovered cells sit at the lowest covered height with a
     * short feathered slope into it.
                filtered[index] = if (median < 0.5f) 0f else clamped[index]
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
     * Sea clamp, median-of-9 despike (the source data has isolated spikes on water), flat water, then uncovered cells
     * sit at the lowest covered height with a short feathered slope into it.
                filtered[index] = if (median < 0.5f) 0f else median
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `557eae85` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
