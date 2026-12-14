# Domain B — Product Intelligence: Product Intelligence: meshtastic-meshtastic-android-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "meshtastic-meshtastic-android-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T12:25:11.454Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-meshtastic-meshtastic-android-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshtastic-meshtastic-android-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T12:25:11.454Z`  
> **Learning ID**: `LEARN-EVO-meshtastic-meshtastic-android-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain B (Product Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), F (Design Intelligence), I (Content & Information Intelligence), G (Architecture Intelligence), K (Quality & Verification Intelligence), D (Research & Knowledge Intelligence), A (Human & Need Intelligence), M (Feedback & Evolution Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 63%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from meshtastic-meshtastic-android-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/meshtastic-meshtastic-android-learnings.md`  
> **Source**: github ([https://github.com/meshtastic/Meshtastic-Android](https://github.com/meshtastic/Meshtastic-Android))  
> **Source Version**: `a91bc0fd`  
> **License**: GPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-14T12:21:07.213Z  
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
> **Harvest Timestamp**: 2026-12-14T12:21:07.206Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `meshtastic/Meshtastic-Android`
- **Description**: Android application for Meshtastic
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1980 stars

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

### Incident Patch 1: `fc62f8ff` (2026-12-13)
**Commit Message**: fix(l10n): unfreeze French and give every Chinese region a translation (#8539)

**File**: `core/resources/src/commonMain/composeResources/values-fr-rCA/schema_strings.xml` (removed, +0/-275)
```diff
@@ -1,275 +0,0 @@
-<?xml version="1.0" encoding="utf-8"?>
-<!--
-  ~ Copyright (c) 2025 Meshtastic LLC
-  ~
-  ~ This program is free software: you can redistribute it and/or modify
-  ~ it under the terms of the GNU General Public License as published by
-  ~ the Free Software Foundation, either version 3 of the License, or
-  ~ (at your option) any later version.
-  ~
-  ~ This program is distributed in the hope that it will be useful,
-  ~ but WITHOUT ANY WARRANTY; without even the implied warranty of
-  ~ MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
-  ~ GNU General Public License for more details.
-  ~
-  ~ You should have received a copy of the GNU General Public License
-  ~ along with this program.  If not, see <https://www.gnu.org/licenses/>.
-  -->
-<resources>
-    <!-- Generated by ./gradlew :schema-strings:sync from org.meshtastic:protobufs 2.8.3. Do not edit: change the schema, then run sync. -->
-    <string name="schema_ambientlighting_blue">Bleu</string>
-    <string name="schema_ambientlighting_current">Actif</string>
-    <string name="schema_ambientlighting_green">Vert</string>
-    <string name="schema_ambientlighting_led_state">État de la LED</string>
-    <string name="schema_ambientlighting_red">Rouge</string>
-    <string name="schema_audio_audio_baud_codec2_default">Par défaut</string>
-    <string name="schema_audio_bitrate">Taux d'échantillonnage CODEC2</string>
-    <string name="schema_audio_codec2_enabled">CODEC 2 activé</string>
-    <string name="schema_audio_ptt_pin">Broche PTT</string>
-    <string name="schema_bluetooth_enabled">Bluetooth activé</string>
-    <string name="schema_bluetooth_fixed_pin">Code PIN fixe</string>
-    <string name="schema_bluetooth_mode">Mode d'appariement</string>
-    <string name="schema_bluetooth_pairingmode_fixed_pin">Code PIN fixe</string>
-    <string name="schema_bluetooth_pairingmode_no_pin">Sans code PIN (connexion directe)</string>
-    <string name="schema_cannedmessage_inputbroker_event_cw">Générer un événement d'entrée sur CW</string>
-    <string name="schema_cannedmessage_inputbroker_event_press">Générer un événement d'entrée sur Appui</string>
-    <string name="schema_cannedmessage_inputbroker_pin_a">Broche GPIO pour un encodeur rotatif port A</string>
-    <string name="schema_cannedmessage_inputbroker_pin_b">Broche GPIO pour un encodeur rotatif port B</string>
-    <string name="schema_cannedmessage_inputbroker_pin_press">Broche GPIO pour un encodeur rotatif port Appui</string>
-    <string name="schema_cannedmessage_inputeventchar_back">Retour</string>
-    <string name="schema_cannedmessage_inputeventchar_cancel">Annuler</string>
-    <string name="schema_cannedmessage_inputeventchar_down">Bas</string>
-    <string name="schema_cannedmessage_inputeventchar_left">Gauche</string>
-    <string name="schema_cannedmessage_inputeventchar_none">Aucun</string>
-    <string name="schema_cannedmessage_inputeventchar_right">Droite</string>
-    <string name="schema_cannedmessage_inputeventchar_select">Sélectionner</string>
-    <string name="schema_cannedmessage_inputeventchar_up">Haut</string>
-    <string name="schema_cannedmessage_send_bell">Envoyer une sonnerie</string>
-    <string name="schema_clientnotification_notificationtype_low_entropy_key_regenerated_description">Les clés compromises ont été détectées et régénérées.</string>
-    <string name="schema_detectionsensor_enabled">Capteur de détection activé</string>
-    <string name="schema_detectionsensor_monitor_pin">Broche GPIO à surveiller</string>
-    <string name="schema_detectionsensor_name">Nom convivial</string>
-    <string name="schema_detectionsensor_send_bell">Envoyer une sonnerie avec un message d'alerte</string>
-    <string name="schema_detectionsensor_triggertype_logic_high">Haut</string>
-    <string name="schema_device_button_gpio">GPIO du bouton</string>
-    <string name="schema_device_buzzer_gpio">GPIO du buzzer</string>
-    <string name="schema_device_disable_triple_click">Désactiver le triple clic</string>
-    <string name="schema_device_double_tap_as_button_press">Double clic comme appui sur le bouton</string>
-    <string name="schema_device_double_tap_as_button_press_description">Traiter un double appui sur les accéléromètres compatibles comme une pression de bouton utilisateur.</string>
-    <string name="schema_device_node_info_broadcast_secs">Intervalle de diffusion des infos nœud</string>
-    <string name="schema_device_rebroadcast_mode">Mode de réémission</string>
-    <string name="schema_device_rebroadcastmode_all">Tout</string>
-    <string name="schema_device_rebroadcastmode_all_skip_decoding">Tout, saute le décodage</string>
-    <string name="schema_device_rebroadcastmode_core_portnums_only">Seulement les ports noyau</string>
-    <string name="schema_device_rebroadcastmode_known_only">Connus seulement</string>
-    <string name="schema_device_rebroadcastmode_local_only">Local uniquement</string>
-    <string name="sch
```

**File**: `core/resources/src/commonMain/composeResources/values-fr/schema_strings.xml` (modified, +7/-27)
```diff
@@ -16,7 +16,7 @@
   ~ along with this program.  If not, see <https://www.gnu.org/licenses/>.
   -->
 <resources>
-    <!-- Generated by ./gradlew :schema-strings:sync from org.meshtastic:protobufs 2.8.1. Do not edit: change the schema, then run sync. -->
+    <!-- Generated by ./gradlew :schema-strings:sync from org.meshtastic:protobufs 2.8.3. Do not edit: change the schema, then run sync. -->
     <string name="schema_ambientlighting_blue">Bleu</string>
     <string name="schema_ambientlighting_current">Actif</string>
     <string name="schema_ambientlighting_green">Vert</string>
@@ -25,17 +25,12 @@
     <string name="schema_audio_audio_baud_codec2_default">Par défaut</string>
     <string name="schema_audio_bitrate">Taux d'échantillonnage CODEC2</string>
     <string name="schema_audio_codec2_enabled">CODEC 2 activé</string>
-    <string name="schema_audio_i2s_din">Données de sortie I2S</string>
-    <string name="schema_audio_i2s_sck">Horloge I2C</string>
-    <string name="schema_audio_i2s_sd">Données d'entrée I2S</string>
-    <string name="schema_audio_i2s_ws">Selection de mot I2S</string>
     <string name="schema_audio_ptt_pin">Broche PTT</string>
     <string name="schema_bluetooth_enabled">Bluetooth activé</string>
     <string name="schema_bluetooth_fixed_pin">Code PIN fixe</string>
     <string name="schema_bluetooth_mode">Mode d'appariement</string>
     <string name="schema_bluetooth_pairingmode_fixed_pin">Code PIN fixe</string>
     <string name="schema_bluetooth_pairingmode_no_pin">Sans code PIN (connexion directe)</string>
-    <string name="schema_cannedmessage_inputbroker_event_ccw">Générer un événement d'entrée sur CCW</string>
     <string name="schema_cannedmessage_inputbroker_event_cw">Générer un événement d'entrée sur CW</string>
     <string name="schema_cannedmessage_inputbroker_event_press">Générer un événement d'entrée sur Appui</string>
     <string name="schema_cannedmessage_inputbroker_pin_a">Broche GPIO pour un encodeur rotatif port A</string>
@@ -49,47 +44,38 @@
     <string name="schema_cannedmessage_inputeventchar_right">Droite</string>
     <string name="schema_cannedmessage_inputeventchar_select">Sélectionner</string>
     <string name="schema_cannedmessage_inputeventchar_up">Haut</string>
-    <string name="schema_cannedmessage_rotary1_enabled">Encodeur rotatif #1 activé</string>
     <string name="schema_cannedmessage_send_bell">Envoyer une sonnerie</string>
-    <string name="schema_cannedmessage_updown1_enabled">Entrée Haut/Bas/Select activée</string>
-    <string name="schema_detectionsensor_detection_trigger_type">Type du déclencheur de détection</string>
+    <string name="schema_clientnotification_notificationtype_low_entropy_key_regenerated_description">Les clés compromises ont été détectées et régénérées.</string>
     <string name="schema_detectionsensor_enabled">Capteur de détection activé</string>
     <string name="schema_detectionsensor_monitor_pin">Broche GPIO à surveiller</string>
     <string name="schema_detectionsensor_name">Nom convivial</string>
     <string name="schema_detectionsensor_send_bell">Envoyer une sonnerie avec un message d'alerte</string>
     <string name="schema_detectionsensor_triggertype_logic_high">Haut</string>
-    <string name="schema_detectionsensor_use_pullup">Utiliser le mode INPUT_PULLUP</string>
     <string name="schema_device_button_gpio">GPIO du bouton</string>
     <string name="schema_device_buzzer_gpio">GPIO du buzzer</string>
     <string name="schema_device_disable_triple_click">Désactiver le triple clic</string>
     <string name="schema_device_double_tap_as_button_press">Double clic comme appui sur le bouton</string>
     <string name="schema_device_double_tap_as_button_press_description">Traiter un double appui sur les accéléromètres compatibles comme une pression de bouton utilisateur.</string>
-    <string name="schema_device_led_heartbeat_disabled">LED de vérification de fonctionnement (heartbeat)</string>
     <string name="schema_device_node_info_broadcast_secs">Intervalle de diffusion des infos nœud</string>
     <string name="schema_device_rebroadcast_mode">Mode de réémission</string>
     <string name="schema_device_rebroadcastmode_all">Tout</string>
     <string name="schema_device_rebroadcastmode_all_skip_decoding">Tout, saute le décodage</string>
-    <string name="schema_device_rebroadcastmode_all_skip_decoding_description">Identique au comportement de TOUS mais ignore le décodage des paquets et les rediffuse simplement. Uniquement disponible pour le rôle Répéteur. Définir cela sur tout autre rôle entraînera le comportement de TOUS.</string>
     <string name="schema_device_rebroadcastmode_core_portnums_only">Seulement les ports noyau</string>
     <string name="schema_device_rebroadcastmode_known_only">Connus seulement</string>
     <string name="schema_device_rebroadcastmode_local_only">Local uniquement</string>
-    <string name="schema_device_rebroadcastmode_local_only_description">Ignore les mes
```

**File**: `core/resources/src/commonMain/composeResources/values-fr/strings.xml` (modified, +61/-46)
```diff
@@ -119,7 +119,6 @@
     <string name="bandwidth_unsupported_summary">Cette bande passante n'est pas prise en charge par la radio connectée dans la région sélectionnée. Choisissez une valeur supportée avant d'enregistrer.</string>
     <string name="baro_pressure">Baro</string>
     <string name="battery">Batterie</string>
-    <string name="battery_ina_2xx_i2c_address">Adresse I2C de la batterie INA_2XX</string>
     <string name="ble_devices">Appareils Bluetooth</string>
     <string name="ble_scan_needs_location_services">La recherche Bluetooth nécessite également des services de localisation activés pour cette version d'Android. Votre position n'est pas utilisée.</string>
     <!-- BLUETOOTH -->
@@ -169,6 +168,7 @@
     <string name="canned_message_enabled">Messages prédéfinis activés</string>
     <string name="cant_change_no_radio">Impossible de modifier le canal, car la radio n'est pas encore connectée. Veuillez réessayer.</string>
     <string name="cant_shutdown">Arrêt non pris en charge sur cet appareil</string>
+    <!-- CARDINAL -->
     <string name="ch_util_definition">Utilisation pour le canal actuel, y compris TX bien formé, RX et RX mal formé (AKA bruit).</string>
     <!-- CHANNEL -->
     <string name="channel">Ch</string>
@@ -219,8 +219,10 @@
     <string name="client_notification">Notification client</string>
     <string name="close">Fermer</string>
     <string name="close_selection">Fermer le choix</string>
+    <!-- CO2 -->
     <string name="co2">CO₂</string>
     <string name="co2_humidity">CO₂ Humidité</string>
+    <string name="co2_level_good">Bon</string>
     <string name="co2_temperature">CO₂ Température</string>
     <string name="collapse_chart">Réduire le graphique</string>
     <string name="collapsed">Réduit</string>
@@ -262,6 +264,8 @@
     <string name="connected_device">Périphérique connecté</string>
     <string name="connected_sleeping">Connecté à la radio, mais en mode veille</string>
     <string name="connecting">Connexion en cours</string>
+    <!-- CONNECTION -->
+    <string name="connection_failed">Échec de la connexion</string>
     <string name="connection_status">Connexions actuelles :</string>
     <string name="connections">Connexion</string>
     <string name="contact_muted_snackbar">Muet %1$s</string>
@@ -295,7 +299,6 @@
     <string name="debug_filter_add">Ajouter un filtre</string>
     <string name="debug_filter_add_custom">Ajouter un filtre personnalisé</string>
     <string name="debug_filter_clear">Supprimer tous les filtres</string>
-    <string name="debug_filter_included">Filtre inclus</string>
     <string name="debug_filter_preset_title">Filtres prédéfinis</string>
     <string name="debug_filters">Filtres</string>
     <string name="debug_logcat_empty">Aucun journal d'application à afficher</string>
@@ -311,6 +314,7 @@
     <string name="debug_store_logs_title">Stocker les journaux de maillage</string>
     <string name="debug_tab_app_logs">Journal de l'application</string>
     <string name="debug_tab_packets">Paquets</string>
+    <!-- DEEP -->
     <string name="deep_link_connect_message">Un lien demande à cette application de se connecter à l'appareil %1$s. Ne continuez que si vous avez confiance en l'origine du lien.</string>
     <string name="deep_link_connect_title">Se connecter à cet appareil ?</string>
     <string name="deep_link_disconnect_message">Un lien demande à cette application de se déconnecter de votre appareil. Continuez uniquement si vous faites confiance à l'origine du lien.</string>
@@ -407,7 +411,6 @@
     <string name="discovery_session_detail">Détails de la Session</string>
     <string name="discovery_shifting_to">Déplacement vers %1$s</string>
     <string name="discovery_start_scan">Démarrer l'analyse</string>
-    <string name="discovery_start_scan_disabled">Bouton de démarrage d'analyse désactivé. %1$s</string>
     <string name="discovery_start_scan_reason_24ghz_unsupported">le matériel radio ne supporte pas le 2.4 GHz</string>
     <string name="discovery_start_scan_reason_no_presets">Aucun préréglage sélectionné</string>
     <string name="discovery_start_scan_reason_not_connected">Appareil non connecté</string>
@@ -423,14 +426,12 @@
     <string name="discovery_stat_online_total_nodes">Nœuds en ligne / Total</string>
     <string name="discovery_stat_packets_rx">Paquets RX</string>
     <string name="discovery_stat_packets_tx">Paquets TX</string>
-    <string name="discovery_stat_selected">Sélectionné</string>
     <string name="discovery_stat_session_overview">Aperçu de la session</string>
     <string name="discovery_stat_status">Statut</string>
     <string name="discovery_stat_success_rate">Taux de réussite</string>
     <string name="discovery_stat_total_messages">Messages totaux</string>
     <string name="discovery_stat_total_unique_nodes">Total de nœuds uniques</string>
     <string name="discovery_stat_unique_nodes">Nœuds uniques</string>
-    <string name="discovery_stat_unselected">Non sélecti
```

**File**: `crowdin.yml` (modified, +11/-4)
```diff
@@ -12,18 +12,22 @@ files:
     type: android
     # Strings and docs share these names. Serbian has two scripts, and CMP needs a script-less directory
     # for a script-less device locale: Cyrillic, the default script, is plain `sr`, Latin is `b+sr+Latn`;
-    # unmapped, Crowdin renders `srp` and `sr`, which CMP reads as two unrelated languages. Canadian French
-    # would otherwise render `fr` like France's and overwrite it.
+    # unmapped, Crowdin renders `srp` and `sr`, which CMP reads as two unrelated languages.
+    # Crowdin's export renders %two_letters_code% before languages_mapping applies, so a regional variant
+    # lands on its base language's path and one overwrites the other. fr-CA has no translations of its own
+    # (Crowdin serves it fr's), and Canadian devices fall back to values-fr.
+    excluded_target_languages: &resource_excluded
+      - fr-CA
     languages_mapping: &resource_locales
       two_letters_code:
         sr: sr
         sr-Latn: b+sr+Latn
-        fr-CA: fr-rCA
         # Devices report Norwegian Bokmål as `nb`, which CMP never matches to `no`.
         "no": nb
         # Pinned so the md docs render what the android strings already do.
         pt-BR: pt-rBR
-        zh-CN: zh-rCN
+        # Simplified is the plain `zh` base, so zh-SG, zh-HK and a region-less zh resolve to it, not English.
+        zh-CN: zh
         zh-TW: zh-rTW
   # Generated by ./gradlew :schema-strings:sync from the protobufs field metadata; the English is the schema's.
   - source: /**/composeResources/values/schema_strings.xml
@@ -34,6 +38,7 @@ files:
     escape_special_characters: 0
     type: android
     languages_mapping: *resource_locales
+    excluded_target_languages: *resource_excluded
   # Crowdin's %locale% is not Google Play's language set: it renders regions Play rejects
   # (ar-SA), `srp` for Serbian, and the modern Hebrew code where Play wants the legacy one.
   # Nothing validates this - supply uploads every directory it finds and fastlane documents
@@ -80,7 +85,9 @@ files:
     translation: /docs/%two_letters_code%/user/%original_file_name%
     type: md
     languages_mapping: *resource_locales
+    excluded_target_languages: *resource_excluded
   - source: /docs/en/index.md
     translation: /docs/%two_letters_code%/%original_file_name%
     type: md
     languages_mapping: *resource_locales
+    excluded_target_languages: *resource_excluded
```

**File**: `docs/_config.yml` (modified, +2/-8)
```diff
@@ -94,12 +94,6 @@ defaults:
       layout: locale_page
       locale: fi
       nav_exclude: true
-  - scope:
-      path: "fr-rCA"
-    values:
-      layout: locale_page
-      locale: fr-rCA
-      nav_exclude: true
   - scope:
       path: "fr"
     values:
@@ -263,10 +257,10 @@ defaults:
       locale: uk
       nav_exclude: true
   - scope:
-      path: "zh-rCN"
+      path: "zh"
     values:
       layout: locale_page
-      locale: zh-rCN
+      locale: zh
       nav_exclude: true
   - scope:
       path: "zh-rTW"
```

**File**: `docs/_data/locales.yml` (modified, +1/-4)
```diff
@@ -33,9 +33,6 @@ et:
 fi:
   name: "Suomi"
   dir: ltr
-fr-rCA:
-  name: "Français (Canada)"
-  dir: ltr
 fr:
   name: "Français"
   dir: ltr
@@ -117,7 +114,7 @@ tr:
 uk:
   name: "Українська"
   dir: ltr
-zh-rCN:
+zh:
   name: "中文 (简体)"
   dir: ltr
 zh-rTW:
```

**File**: `docs/en/user/translate.md` (modified, +1/-1)
```diff
@@ -72,7 +72,7 @@ docs/
 └── ...
 ```
 
-App strings and doc pages use the same locale names, so `values-de` and `docs/de` hold the same language. Most are a bare language code, which covers every region of that language. A few name a region or script where the language needs it: `pt-rBR` (Portuguese, Brazil), `fr-rCA` (French, Canada), `zh-rCN` and `zh-rTW` (Chinese), and `b+sr+Latn` for Serbian in Latin script, where plain `sr` is Cyrillic. Norwegian Bokmål is `nb`.
+App strings and doc pages use the same locale names, so `values-de` and `docs/de` hold the same language. Most are a bare language code, which covers every region of that language. A few name a region or script where the language needs it: `pt-rBR` (Portuguese, Brazil), `zh-rTW` (Chinese, Traditional, where plain `zh` is Simplified), and `b+sr+Latn` for Serbian in Latin script, where plain `sr` is Cyrillic. Norwegian Bokmål is `nb`.
 
 The app follows your phone's language unless you pick one under **Language** in the app's settings.
 
```

**File**: `docs/fr-rCA/index.md` (removed, +0/-26)
```diff
@@ -1,26 +0,0 @@
----
-title: Home
-layout: default
-nav_order: 0
----
-
-# Meshtastic Android App Documentation
-
-User and developer documentation for the Meshtastic Android, Desktop and web app, built with Kotlin Multiplatform.
-
-Use the sidebar navigation to browse the **User Guide** for app features and the **Developer Guide** for contributing to the project.
-
-## Liens rapides
-
-| Guide                                                               | Description                                                                   |
-| ------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
-| [Démarrer](user/onboarding)                                         | Connect your first node and send a message                                    |
-| [Messages & Canaux](user/messages-and-channels) | Diffusions de chaînes, messages directs, réactions et chiffrement             |
-| [Nœuds (user/nodes)    | Comprendre la liste des nœuds du réseau de maillage                           |
-| [Mesure du Signal](user/signal-meter)                               | Comment fonctionne le compteur de qualité du signal LoRa                      |
-| [Unités et Localisation](user/units-and-locale)                     | Comment les températures, les distances et le temps s'adaptent à votre région |
-| [Application de bureau](user/desktop)                               | Utilisation de Linux, macOS et Windows                                        |
-| [Architecture](developer/architecture)                              | Aperçu de l'architecture de l'application pour les contributeurs              |
-| [Contribuer](developer/contributing)                                | Nommage des branches, flux de production PR et commandes de vérification      |
-
-Cette documentation est servie à partir de la même source markdown qui alimente le navigateur dans l'application **Aide et Documentation**.
```

---

### Incident Patch 2: `b0e5a8d6` (2026-12-13)
**Commit Message**: feat(ui): use the Expressive LoadingIndicator for indeterminate spinners (#8537)

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/component/TransparentModeNotice.kt` (modified, +4/-2)
```diff
@@ -25,7 +25,8 @@ import androidx.compose.foundation.layout.padding
 import androidx.compose.foundation.layout.size
 import androidx.compose.material3.Card
 import androidx.compose.material3.CardDefaults
-import androidx.compose.material3.CircularProgressIndicator
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.Surface
 import androidx.compose.material3.Text
@@ -92,6 +93,7 @@ fun TransparentModeNoticeHost(suppressed: Boolean, viewModel: TransparentModeVie
  * The transparent mode notice. With no [turnOff] it explains the mode and offers the choice; otherwise it reports where
  * the turn-off stands. [onClose] leaves the node as it is.
  */
+@OptIn(ExperimentalMaterial3ExpressiveApi::class)
 @Composable
 fun TransparentModeNotice(
     turnOff: TransparentModeTurnOff?,
@@ -113,7 +115,7 @@ fun TransparentModeNotice(
                         verticalAlignment = Alignment.CenterVertically,
                         horizontalArrangement = Arrangement.spacedBy(16.dp),
                     ) {
-                        CircularProgressIndicator(modifier = Modifier.size(24.dp))
+                        LoadingIndicator(modifier = Modifier.size(24.dp))
                         Text(text = stringResource(Res.string.transparent_mode_turning_off))
                     }
                 },
```

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/emoji/EmojiPickerDialog.kt` (modified, +4/-3)
```diff
@@ -15,7 +15,7 @@
  * along with this program.  If not, see <https://www.gnu.org/licenses/>.
  */
 @file:Suppress("TooManyFunctions")
-@file:OptIn(ExperimentalMaterial3Api::class)
+@file:OptIn(ExperimentalMaterial3ExpressiveApi::class, ExperimentalMaterial3Api::class)
 
 package org.meshtastic.core.ui.emoji
 
@@ -45,10 +45,11 @@ import androidx.compose.foundation.lazy.grid.LazyVerticalGrid
 import androidx.compose.foundation.lazy.grid.rememberLazyGridState
 import androidx.compose.foundation.shape.CircleShape
 import androidx.compose.foundation.shape.RoundedCornerShape
-import androidx.compose.material3.CircularProgressIndicator
 import androidx.compose.material3.ExperimentalMaterial3Api
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
 import androidx.compose.material3.Icon
 import androidx.compose.material3.IconButton
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.ModalBottomSheet
 import androidx.compose.material3.PrimaryScrollableTabRow
@@ -207,7 +208,7 @@ fun EmojiPickerDialog(
             )
         } else {
             Box(modifier = Modifier.fillMaxWidth().height(200.dp), contentAlignment = Alignment.Center) {
-                CircularProgressIndicator()
+                LoadingIndicator()
             }
         }
     }
```

**File**: `feature/discovery/src/commonMain/kotlin/org/meshtastic/feature/discovery/ui/DiscoveryMapScreen.kt` (modified, +4/-2)
```diff
@@ -19,9 +19,10 @@ package org.meshtastic.feature.discovery.ui
 import androidx.compose.foundation.layout.Box
 import androidx.compose.foundation.layout.fillMaxSize
 import androidx.compose.foundation.layout.padding
-import androidx.compose.material3.CircularProgressIndicator
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
 import androidx.compose.material3.Icon
 import androidx.compose.material3.IconButton
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.material3.Scaffold
 import androidx.compose.material3.Text
 import androidx.compose.material3.TopAppBar
@@ -45,6 +46,7 @@ import org.meshtastic.feature.discovery.DiscoveryMapViewModel
  * Full-screen map showing all discovered nodes from a scan session. Delegates to the flavor-specific map implementation
  * via [LocalDiscoveryMapProvider].
  */
+@OptIn(ExperimentalMaterial3ExpressiveApi::class)
 @Composable
 fun DiscoveryMapScreen(viewModel: DiscoveryMapViewModel, onNavigateUp: () -> Unit, modifier: Modifier = Modifier) {
     val session by viewModel.session.collectAsStateWithLifecycle()
@@ -67,7 +69,7 @@ fun DiscoveryMapScreen(viewModel: DiscoveryMapViewModel, onNavigateUp: () -> Uni
         val currentSession = session
         if (currentSession == null) {
             Box(modifier = Modifier.fillMaxSize().padding(padding), contentAlignment = Alignment.Center) {
-                CircularProgressIndicator()
+                LoadingIndicator()
             }
             return@Scaffold
         }
```

**File**: `feature/discovery/src/commonMain/kotlin/org/meshtastic/feature/discovery/ui/DiscoverySummaryScreen.kt` (modified, +7/-1)
```diff
@@ -19,6 +19,7 @@
 package org.meshtastic.feature.discovery.ui
 
 import androidx.compose.foundation.layout.Arrangement
+import androidx.compose.foundation.layout.Box
 import androidx.compose.foundation.layout.Column
 import androidx.compose.foundation.layout.Row
 import androidx.compose.foundation.layout.Spacer
@@ -31,8 +32,10 @@ import androidx.compose.foundation.lazy.items
 import androidx.compose.material3.Card
 import androidx.compose.material3.CardDefaults
 import androidx.compose.material3.CircularProgressIndicator
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
 import androidx.compose.material3.Icon
 import androidx.compose.material3.IconButton
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.Scaffold
 import androidx.compose.material3.Text
@@ -129,6 +132,7 @@ fun DiscoverySummaryScreen(
 }
 
 @Composable
+@OptIn(ExperimentalMaterial3ExpressiveApi::class)
 @Suppress("LongParameterList", "LongMethod")
 private fun DiscoverySummaryContent(
     session: DiscoverySessionEntity?,
@@ -173,7 +177,9 @@ private fun DiscoverySummaryContent(
         },
     ) { padding ->
         if (session == null) {
-            CircularProgressIndicator(modifier = Modifier.fillMaxSize().padding(padding))
+            Box(modifier = Modifier.fillMaxSize().padding(padding), contentAlignment = Alignment.Center) {
+                LoadingIndicator()
+            }
             return@Scaffold
         }
 
```

**File**: `feature/docs/src/commonMain/kotlin/org/meshtastic/feature/docs/ui/ChirpyAssistantSheet.kt` (modified, +4/-3)
```diff
@@ -44,11 +44,12 @@ import androidx.compose.foundation.text.KeyboardActions
 import androidx.compose.foundation.text.KeyboardOptions
 import androidx.compose.material3.Card
 import androidx.compose.material3.CardDefaults
-import androidx.compose.material3.CircularProgressIndicator
 import androidx.compose.material3.ExperimentalMaterial3Api
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
 import androidx.compose.material3.Icon
 import androidx.compose.material3.IconButton
 import androidx.compose.material3.LinearProgressIndicator
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.ModalBottomSheet
 import androidx.compose.material3.OutlinedTextField
@@ -193,7 +194,7 @@ private fun ChirpyChatSheet(
 
 private const val PERCENT_MULTIPLIER = 100
 
-@OptIn(ExperimentalMaterial3Api::class)
+@OptIn(ExperimentalMaterial3ExpressiveApi::class, ExperimentalMaterial3Api::class)
 @Composable
 private fun ChirpyCheckingSheet(onDismiss: () -> Unit, modifier: Modifier = Modifier) {
     ModalBottomSheet(
@@ -206,7 +207,7 @@ private fun ChirpyCheckingSheet(onDismiss: () -> Unit, modifier: Modifier = Modi
         ),
     ) {
         Column(modifier = Modifier.fillMaxWidth().padding(32.dp), horizontalAlignment = Alignment.CenterHorizontally) {
-            CircularProgressIndicator(modifier = Modifier.size(32.dp))
+            LoadingIndicator(modifier = Modifier.size(32.dp))
             Spacer(modifier = Modifier.height(16.dp))
             Text(stringResource(CoreRes.string.chirpy_checking), style = MaterialTheme.typography.bodyMedium)
         }
```

**File**: `feature/docs/src/commonMain/kotlin/org/meshtastic/feature/docs/ui/DocsBrowserScreen.kt` (modified, +4/-2)
```diff
@@ -24,13 +24,14 @@ import androidx.compose.foundation.layout.fillMaxWidth
 import androidx.compose.foundation.layout.padding
 import androidx.compose.foundation.lazy.LazyColumn
 import androidx.compose.foundation.lazy.items
-import androidx.compose.material3.CircularProgressIndicator
 import androidx.compose.material3.ExperimentalMaterial3Api
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
 import androidx.compose.material3.HorizontalDivider
 import androidx.compose.material3.Icon
 import androidx.compose.material3.IconButton
 import androidx.compose.material3.ListItem
 import androidx.compose.material3.ListItemDefaults
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.Scaffold
 import androidx.compose.material3.SearchBarDefaults
@@ -153,6 +154,7 @@ fun DocsBrowserScreen(
 }
 
 /** The loading / empty / results states shown below the search field, shared between the inline and expanded bar. */
+@OptIn(ExperimentalMaterial3ExpressiveApi::class)
 @Composable
 private fun DocsResultsContent(
     pages: List<DocPage>,
@@ -167,7 +169,7 @@ private fun DocsResultsContent(
                 verticalArrangement = Arrangement.Center,
                 horizontalAlignment = Alignment.CenterHorizontally,
             ) {
-                CircularProgressIndicator()
+                LoadingIndicator()
                 Text(
                     text = stringResource(Res.string.doc_loading),
                     style = MaterialTheme.typography.bodyMedium,
```

**File**: `feature/docs/src/commonMain/kotlin/org/meshtastic/feature/docs/ui/DocsPageRouteScreen.kt` (modified, +4/-2)
```diff
@@ -22,9 +22,10 @@ import androidx.compose.foundation.layout.fillMaxSize
 import androidx.compose.foundation.layout.padding
 import androidx.compose.foundation.rememberScrollState
 import androidx.compose.foundation.verticalScroll
-import androidx.compose.material3.CircularProgressIndicator
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
 import androidx.compose.material3.Icon
 import androidx.compose.material3.IconButton
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.material3.MaterialTheme
 import androidx.compose.material3.Scaffold
 import androidx.compose.material3.Text
@@ -61,6 +62,7 @@ import org.meshtastic.feature.docs.model.ModelReadiness
 import org.meshtastic.feature.docs.model.TranslationSource
 
 /** Routes a page ID to the appropriate page renderer surface. */
+@OptIn(ExperimentalMaterial3ExpressiveApi::class)
 @Suppress("LongMethod", "LongParameterList")
 @Composable
 fun DocsPageRouteScreen(
@@ -132,7 +134,7 @@ fun DocsPageRouteScreen(
                         verticalArrangement = Arrangement.Center,
                         horizontalAlignment = Alignment.CenterHorizontally,
                     ) {
-                        CircularProgressIndicator()
+                        LoadingIndicator()
                     }
                 }
 
```

**File**: `feature/messaging/src/commonMain/kotlin/org/meshtastic/feature/messaging/MessageListPaged.kt` (modified, +9/-7)
```diff
@@ -26,7 +26,8 @@ import androidx.compose.foundation.layout.padding
 import androidx.compose.foundation.lazy.LazyColumn
 import androidx.compose.foundation.lazy.LazyListState
 import androidx.compose.foundation.lazy.rememberLazyListState
-import androidx.compose.material3.CircularProgressIndicator
+import androidx.compose.material3.ExperimentalMaterial3ExpressiveApi
+import androidx.compose.material3.LoadingIndicator
 import androidx.compose.runtime.Composable
 import androidx.compose.runtime.LaunchedEffect
 import androidx.compose.runtime.MutableState
@@ -351,12 +352,7 @@ private fun MessageListPagedContent(
                 when {
                     loadState.append is LoadState.Loading -> {
                         item(key = "append_loading", contentType = "loading") {
-                            Box(
-                                modifier = Modifier.fillMaxWidth().padding(16.dp),
-                                contentAlignment = Alignment.Center,
-                            ) {
-                                CircularProgressIndicator()
-                            }
+                            AppendLoadingIndicator()
                         }
                     }
                 }
@@ -590,3 +586,9 @@ private fun UpdateUnreadCountPaged(
             }
     }
 }
+
+@OptIn(ExperimentalMaterial3ExpressiveApi::class)
+@Composable
+private fun AppendLoadingIndicator() {
+    Box(modifier = Modifier.fillMaxWidth().padding(16.dp), contentAlignment = Alignment.Center) { LoadingIndicator() }
+}
```

---

### Incident Patch 3: `74ec9cc6` (2026-12-13)
**Commit Message**: refactor(ui): use emphasized type styles instead of FontWeight overrides (#8536)

**File**: `core/ui/src/commonMain/kotlin/org/meshtastic/core/ui/component/IndoorAirQuality.kt` (modified, +1/-2)
```diff
@@ -46,7 +46,6 @@ import androidx.compose.ui.draw.clip
 import androidx.compose.ui.graphics.Color
 import androidx.compose.ui.graphics.luminance
 import androidx.compose.ui.semantics.Role
-import androidx.compose.ui.text.font.FontWeight
 import androidx.compose.ui.tooling.preview.Preview
 import androidx.compose.ui.unit.dp
 import org.jetbrains.compose.resources.StringResource
@@ -194,7 +193,7 @@ fun IndoorAirQuality(iaq: Int?, displayMode: IaqDisplayMode = IaqDisplayMode.Pil
                             Text(
                                 text = stringResource(Res.string.iaq_value, iaq),
                                 color = Color.White,
-                                fontWeight = FontWeight.Bold,
+                                style = MaterialTheme.typography.bodyLargeEmphasized,
                             )
                             Icon(
                                 imageVector =
```

**File**: `feature/map/src/commonMain/kotlin/org/meshtastic/feature/map/component/EditWaypointDialog.kt` (modified, +1/-2)
```diff
@@ -63,7 +63,6 @@ import androidx.compose.runtime.setValue
 import androidx.compose.ui.Alignment
 import androidx.compose.ui.Modifier
 import androidx.compose.ui.semantics.Role
-import androidx.compose.ui.text.font.FontWeight
 import androidx.compose.ui.text.input.ImeAction
 import androidx.compose.ui.text.input.KeyboardType
 import androidx.compose.ui.text.style.TextAlign
@@ -172,7 +171,7 @@ fun EditWaypointDialog(
             title = {
                 Text(
                     text = stringResource(title),
-                    style = MaterialTheme.typography.titleLarge.copy(fontWeight = FontWeight.Bold),
+                    style = MaterialTheme.typography.titleLargeEmphasized,
                     textAlign = TextAlign.Center,
                     modifier = Modifier.fillMaxWidth(),
                 )
```

**File**: `feature/node/src/commonMain/kotlin/org/meshtastic/feature/node/component/NodeFilterSearchBar.kt` (modified, +1/-2)
```diff
@@ -51,7 +51,6 @@ import androidx.compose.ui.semantics.selected
 import androidx.compose.ui.semantics.semantics
 import androidx.compose.ui.semantics.toggleableState
 import androidx.compose.ui.state.ToggleableState
-import androidx.compose.ui.text.font.FontWeight
 import androidx.compose.ui.text.style.TextAlign
 import androidx.compose.ui.unit.dp
 import org.jetbrains.compose.resources.stringResource
@@ -279,7 +278,7 @@ private fun DropdownMenuTitle(text: String) {
         Modifier.height(48.dp)
             .padding(MenuDefaults.DropdownMenuItemContentPadding)
             .wrapContentHeight(align = Alignment.CenterVertically),
-        fontWeight = FontWeight.ExtraBold,
+        style = MaterialTheme.typography.bodyLargeEmphasized,
     )
 }
 
```

**File**: `feature/settings/src/commonMain/kotlin/org/meshtastic/feature/settings/debugging/Debug.kt` (modified, +12/-10)
```diff
@@ -340,12 +340,13 @@ private fun DebugItemHeader(log: UiMeshLog, searchTerms: List<Regex>, isSelected
         Text(
             text = typeAnnotatedString,
             modifier = Modifier.weight(1f),
+            color = theme.onSurface,
             style =
-            TextStyle(
-                fontWeight = FontWeight.Bold,
-                fontSize = if (isSelected) 16.sp else 14.sp,
-                color = theme.onSurface,
-            ),
+            if (isSelected) {
+                MaterialTheme.typography.bodyLargeEmphasized
+            } else {
+                MaterialTheme.typography.bodyMediumEmphasized
+            },
         )
         // Sanitised exactly like the file export — this text gets pasted into public issue trackers just as often, so
         // it must not carry key material either. Marked sensitive so the OS does not surface it in a paste preview.
@@ -354,12 +355,13 @@ private fun DebugItemHeader(log: UiMeshLog, searchTerms: List<Regex>, isSelected
         val dateAnnotatedString = rememberAnnotatedString(text = log.formattedReceivedDate, searchTerms = searchTerms)
         Text(
             text = dateAnnotatedString,
+            color = theme.onSurface,
             style =
-            TextStyle(
-                fontWeight = FontWeight.Bold,
-                fontSize = if (isSelected) 14.sp else 12.sp,
-                color = theme.onSurface,
-            ),
+            if (isSelected) {
+                MaterialTheme.typography.bodyMediumEmphasized
+            } else {
+                MaterialTheme.typography.bodySmallEmphasized
+            },
         )
     }
 }
```

#### Recent Merged Pull Requests:
- **PR #8543** (2026-12-14): chore: Scheduled updates (Graphs, Baseline Profile) (@jamesarich)
- **PR #8542** (2026-12-14): chore(deps): update org.meshtastic:kp1812 to v0.2.2 (@renovate[bot])
- **PR #8540** (2026-12-14): chore: Scheduled updates (Firmware, Hardware, Translations) (@jamesarich)
- **PR #8539** (2026-12-14): fix(l10n): unfreeze French and give every Chinese region a translation (@jamesarich)
- **PR #8538** (2026-12-13): feat(share): attach the QR image to contact and channel link shares (@jamesarich)
- **PR #8537** (2026-12-13): feat(ui): use the Expressive LoadingIndicator for indeterminate spinners (@jamesarich)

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
