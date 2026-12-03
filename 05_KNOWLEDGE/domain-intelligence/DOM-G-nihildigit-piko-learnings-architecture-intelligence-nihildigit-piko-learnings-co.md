# Domain G — Architecture Intelligence: Architecture Intelligence: nihildigit-piko-learnings Core Invariants

<!-- PROVENANCE_START
{
  "source_repository": "nihildigit-piko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T16:25:52.704Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nihildigit-piko-learnings",
  "canonical_classification": "domain_intelligence"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nihildigit-piko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T16:25:52.704Z`  
> **Learning ID**: `LEARN-EVO-nihildigit-piko-learnings`


## 1. Domain Taxonomy & Context
- **Canonical Domain**: Domain G (Architecture Intelligence)
- **Secondary Corroborating Domains**: H (Technical Construction Intelligence), K (Quality & Verification Intelligence), B (Product Intelligence), D (Research & Knowledge Intelligence), M (Feedback & Evolution Intelligence), I (Content & Information Intelligence), L (Deployment & Operations Intelligence), J (Search & Distribution Intelligence)
- **Confidence Rating**: 60%

## 2. Core Domain Invariants & Discovered Laws
The following architectural invariants have been empirically discovered and recorded from nihildigit-piko-learnings:

> **Canonical Learning Artifact**: `07_PROJECT_LEARNING/nihildigit-piko-learnings.md`  
> **Source**: github ([https://github.com/NihilDigit/piko](https://github.com/NihilDigit/piko))  
> **Source Version**: `70036709`  
> **License**: AGPL-3.0  
> **Synthesized By**: zero-clone-structural-synthesizer  
> **Timestamp**: 2026-12-03T16:25:45.542Z  
> **Learning ID**: `learn-github-nihildigit-piko`  
> **Pipeline Version**: `2.0.0`  
> **Status**: VERIFIED_EMPIRICAL_INTELLIGENCE  
> **Data Governance**: CLASSIFICATION: PUBLIC. Sanitized against PII/secrets.  
> **Policy Invariant**: Strictly for engineering retrieval and architecture documentation. Distillation prohibited.  

---

# Forensic Learning Record (Deep Inspection): NihilDigit/piko

> **Canonical Artifact**: `07_PROJECT_LEARNING/nihildigit-piko-learnings.md`  
> **Source Platform**: GitHub ([https://github.com/NihilDigit/piko](https://github.com/NihilDigit/piko))  
> **Harvest Method**: Full-Spectrum Deep Extraction (Patches, Diffs, Source Code, Post-Mortems)  
> **Harvest Timestamp**: 2026-12-03T16:25:45.533Z  
> **Compliance State**: Free Tier Guaranteed | Strict Rate-Limit Backoff Honored  

---

## 1. Context & Architectural Overview
- **Repository / Resource**: `NihilDigit/piko`
- **Description**: 优雅、易用、高性能的 PikPak 客户端 | An elegant, easy-to-use, high-performance PikPak client
- **Primary Language / Ecosystem**: Kotlin
- **Discovered Manifests / Configurations**: README.md
- **Stars / Engagement**: 1479 stars

---

## 2. Multi-Dimensional 8-Axis Investigation & Real Code Patches

### D1: Architecture & Structural Boundaries
- Entry configurations inspected via direct stream: README.md.
- Evaluated system abstractions and modular contracts.

### Core Architecture Module: `app/src/main/kotlin/dev/piko/util/CoroutineUtils.kt`
```
package dev.piko.util

import kotlinx.coroutines.CancellationException

/**
 * Suspend-safe alternative to standard [runCatching].
 *
 * Catches all [Throwable]s EXCEPT [CancellationException].
 * Rethrowing [CancellationException] is required by Kotlin Coroutines structured concurrency
 * to ensure cancellation signals propagate cleanly to parent scopes and composable lifecycles.
 *
 * Documentation Reference:
 * - Kotlin: kotlin-docs-mirror/pages/docs/coroutines-cancellation.md
 *   "Catching CancellationException can break the cancellation propagation.
 *    If you must catch it, rethrow it to let the cancellation propagate correctly."
 */
inline fun <R> runSuspendCatching(block: () -> R): Result<R> {
    return try {
        Result.success(block())
    } catch (c: CancellationException) {
        throw c
    } catch (e: Throwable) {
        Result.failure(e)
    }
}

```

### Core Architecture Module: `app/src/main/kotlin/dev/piko/util/PikPakAppLink.kt`
```
package dev.piko.util

import dev.piko.shared.state.InstantSheetState
import dev.piko.shared.state.extractLinks
import java.net.URI
import java.net.URLDecoder

/**
 * 官方「在 App 中打开」链接：https://toapp.mypikpak.com/toapp?deepLink=…
 *
 * PikPak 的 Telegram 机器人存完文件后发的就是这种链接，deepLink 是官方 App 的内部路由，
 * 形如 /drive/main_tab?tab=1&uid=…&from=other%2Fbot&result=success。
 *
 * 内部路由不对应 Piko 的导航，普通路由一律打开网盘；分享与添加磁力的路由留给添加链接面板。
 */
object PikPakAppLink {

    sealed interface Target {
        /** 网盘主界面。官方路由的 tab 参数对应它自己的底栏，Piko 的底栏不同，一律落到文件页。 */
        data object Drive : Target

        /** 带待添加链接或分享的官方路由，转交添加链接面板。 */
        data class Import(val text: String) : Target
    }

    private val TO_APP_HOSTS = setOf("toapp.mypikpak.com", "toapp.mypikpak.net", "toapp.pickpackapp.com")
    private val OFFICIAL_HOSTS = setOf("mypikpak.com", "mypikpak.net", "pikpak.me", "pikpakdrive.com", "pickpackapp.com")

    fun parse(link: String): Target? {
        val uri = runCatching { URI(link) }.getOrNull() ?: return null
        val customScheme = uri.scheme.equals("pikpakapp", ignoreCase = true)
        val host = uri.host?.lowercase()
        val officialRoute = host?.removePrefix("www.") in OFFICIAL_HOSTS &&
            (uri.path.orEmpty().startsWith("/toapp") || uri.path.orEmpty().startsWith("/deeplink"))
        if (!customScheme && !(uri.scheme.equals("https", ignoreCase = true) &&
                (host in TO_APP_HOSTS || officialRoute))) return null

        val params = queryParams(uri.rawQuery)
        if (customScheme && "share_id" in params && InstantSheetState.findShareLink(link) != null) {
            return Target.Import(link)
        }
        val deepParams = params["deepLink"]?.let(::decode)?.substringAfter('?', "")?.let(::queryParams).orEmpty()
        val additions = listOfNotNull(
            params["add_url"],
            params["__add_url"],
            deepParams["add_url"],
            deepParams["__add_url"],
        )
        additions.firstNotNullOfOrNull { value ->
            val decoded = decode(value)
            decoded.takeIf { InstantSheetState.findShareLink(it) != null || extractLinks(it).any { link -> link.isMagnet } }
        }?.let { return Target.Import(it) }
        return Target.Drive
    }

    private fun queryParams(rawQuery: String?): Map<String, String> =
        rawQuery.orEmpty().split('&').filter { '=' in it }.associate { pair ->
            decode(pair.substringBefore('=')) to decode(pair.substringAfter('='))
        }

    private fun decode(value: String): String =
        runCatching { URLDecoder.decode(value, "UTF-8") }.getOrDefault(value)
}

```

### Core Architecture Module: `cli/src/main/kotlin/dev/piko/cli/Score.kt`
```
package dev.piko.cli

import dev.piko.shared.state.DriveListItem
import dev.piko.shared.state.analyzeDriveFolder
import dev.piko.shared.state.buildDriveItems
import dev.piko.shared.state.describeDriveFolder

/**
 * 用整理过的文件夹名当标注：文件夹名认得出番号时，里面的视频应当归到同一个番号下。
 * 文件夹名是人手整理的、格式规整，文件名多是下载时的原样，所以前者可以给后者打分。
 *
 * 文件名里本来就没有番号的（「本編.mp4」、章节名、哈希名）单独计数，不算解析失败：
 * 这些只能靠文件夹提供上下文。
 */
fun renderScore(snapshot: Snapshot, out: Appendable) {
    val byPath = snapshot.folders.associateBy { it.path }
    var hit = 0
    val misses = mutableListOf<String>()
    var codeless = 0
    snapshot.folders.forEach { parent ->
        parent.files.filter { it.kind == FOLDER_KIND }.forEach { folder ->
            val code = describeDriveFolder(folder.name, null).fields.firstOrNull { it.label == "番号" }?.value ?: return@forEach
            val child = byPath["${parent.path}/${folder.name}"] ?: return@forEach
            val files = child.files.map { it.toFileStat(child.id) }
            val structure = analyzeDriveFolder(files)
            val titles = buildDriveItems(files, structure, hideFolded = false, isExpanded = { true })
                .filterIsInstance<DriveListItem.File>()
                .associate { it.file.id to recognizedCode(it) }
            child.files.filter { VIDEO.containsMatchIn(it.name) }.forEach { file ->
                val title = titles[file.id] ?: file.name
                when {
                    title.startsWith(code) -> hit++
                    !mentionsCode(file.name, code) -> codeless++
                    else -> misses += "$code\t${file.name}\t→ $title"
                }
            }
        }
    }
    val total = hit + misses.size
    out.appendLine("文件名含番号的视频 $total 个，认对 $hit 个（${if (total == 0) 0 else hit * 100 / total}%）；另有 $codeless 个文件名里没有番号")
    misses.forEach(out::appendLine)
}

/**
 * 这一行认出的番号，取详情里的「番号」与「分段」字段：行标题带着片名，FC2 的行标题只有片名。
 * 没认成番号的行退回行标题或原名，好在失败样本里看到它被认成了什么
 */
private fun recognizedCode(item: DriveListItem.File): String {
    val fields = item.view?.fields.orEmpty()
    val code = fields.firstOrNull { it.label == "番号" }?.value ?: return item.view?.title ?: item.file.name
    return listOfNotNull(code, fields.firstOrNull { it.label == "分段" }?.value).joinToString(" ")
}

/** 文件名里出现了番号的数字部分，才算有番号可认。只比数字：前缀的写法五花八门，正是要考的东西。 */
private fun mentionsCode(fileName: String, code: String): Boolean {
    val digits = Regex("""[0-9]{3,}""").findAll(code).map { it.value.trimStart('0') }.toList()
    return digits.isNotEmpty() && digits.all { it in fileName }
}

private val VIDEO = Regex("\\.(mp4|mkv|wmv|avi|ts|mov|m4v|flv|rmvb|webm)$", RegexOption.IGNORE_CASE)

```

### Core Architecture Module: `desktopApp/src/desktopMain/kotlin/dev/piko/desktop/WindowStateMemory.kt`
```
package dev.piko.desktop

import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.remember
import androidx.compose.runtime.snapshotFlow
import androidx.compose.ui.unit.DpSize
import androidx.compose.ui.unit.dp
import androidx.compose.ui.window.WindowPlacement
import androidx.compose.ui.window.WindowPosition
import androidx.compose.ui.window.WindowState
import androidx.compose.ui.window.rememberWindowState
import java.awt.GraphicsEnvironment
import java.awt.Rectangle
import kotlinx.coroutines.FlowPreview
import kotlinx.coroutines.flow.debounce

/**
 * 记住窗口上次的位置、大小与是否最大化，存在 settings.properties 的 window.<name>.* 下。
 *
 * 只在窗口处于普通状态时记录位置与大小：最大化与全屏时 WindowState 里的尺寸是铺满屏幕的
 * 那份，存下来会让取消最大化后窗口仍然占满屏幕。全屏不作为启动状态恢复，开播放器就全屏
 * 不是用户想要的。
 */
@OptIn(FlowPreview::class)
@Composable
fun rememberRememberedWindowState(
    settings: DesktopSettingsStore,
    name: String,
    defaultSize: DpSize,
    /** 无边框全屏（见 WindowsFullscreen）不经过 placement，由调用方告知。 */
    isBorderlessFullscreen: () -> Boolean = { false },
    /** 存盘前换算尺寸。播放器跟着画面转了 90 度时存回横竖对调前的，下一个窗口不带旋转打开。 */
    sizeToSave: (DpSize) -> DpSize = { it },
): WindowState {
    val prefix = "window.$name."
    val state = rememberWindowState(
        placement = if (settings.get(prefix + "maximized") == "true") WindowPlacement.Maximized else WindowPlacement.Floating,
        position = savedPosition(settings, prefix) ?: WindowPosition.PlatformDefault,
        size = savedSize(settings, prefix) ?: defaultSize,
    )
    LaunchedEffect(state) {
        // 拖动与缩放时每帧都在变，停下来再写盘
        snapshotFlow { WindowGeometry(state.placement, state.position, state.size) }
            .debounce(500)
            .collect { (placement, position, size) ->
                if (placement == WindowPlacement.Fullscreen || isBorderlessFullscreen()) return@collect
                if (placement != WindowPlacement.Floating) {
                    settings.set(prefix + "maximized", (placement == WindowPlacement.Maximized).toString())
                    return@collect
                }
                val updates = LinkedHashMap<String, String>(5)
                updates[prefix + "maximized"] = "false"
                if (position is WindowPosition.Absolute) {
                    updates[prefix + "x"] = position.x.value.toString()
                    updates[prefix + "y"] = position.y.value.toString()
                }
                val saved = sizeToSave(size)
                updates[prefix + "width"] = saved.width.value.toString()
                updates[prefix + "height"] = saved.height.value.toString()
                settings.setAll(updates)
            }
    }
    return state
}

private data class WindowGeometry(
    val placement: WindowPlacement,
    val position: WindowPosition,
    val size: DpSize,
)

private fun savedSize(settings: DesktopSettingsStore, prefix: String): DpSize? {
    val width = settings.get(prefix + "width").toFloatOrNull() ?: return null
    val height = settings.get(prefix + "height").toFloatOrNull() ?: return null
    return DpSize(width.dp, height.dp)
}

/**
 * 上次的位置落在已拔掉的显示器上时不恢复，交给系统摆放，否则窗口开在看不见的地方。
 * 标题栏左端要在某块屏幕上能抓到，才算可见。
 */
private fun savedPosition(settings: DesktopSettingsStore, prefix: String): WindowPosition? {
    val x = settings.get(prefix + "x").toFloatOrNull() ?: return null
    val y = settings.get(prefix + "y").toFloatOrNull() ?: return null
    val titleBarGrip = Rectangle(x.toInt(), y.toInt(), 120, 32)
    val visible = runCatching {
        GraphicsEnvironment.getLocalGraphicsEnvironment().screenDevices
            .any { it.defaultConfiguration.bounds.intersects(titleBarGrip) }
    }.getOrDefault(false)
    return if (visible) WindowPosition(x.dp, y.dp) else null
}

```

### Core Architecture Module: `shared/src/commonMain/kotlin/dev/piko/shared/data/DriveListingEngine.kt`
```
@file:JvmMultifileClass
@file:JvmName("PikoDriveRepositoryKt")

package dev.piko.shared.data

import dev.piko.data.repository.NaturalOrder
import dev.piko.data.repository.isPlayableVideo
import dev.piko.shared.i18n.tr
import dev.piko.shared.log.PikoLog
import dev.piko.shared.log.logFolder
import dev.piko.shared.space.SpaceFolderSnapshot
import dev.piko.shared.space.SpacePreviewBlock
import dev.piko.shared.util.withPikoLock
import io.github.nihildigit.pikpak.FileStat
import io.github.nihildigit.pikpak.PikPakClient
import io.github.nihildigit.pikpak.listFiles
import io.github.nihildigit.pikpak.listFilesPaged
import kotlin.jvm.JvmMultifileClass
import kotlin.jvm.JvmName
import kotlin.time.Duration
import kotlin.time.Duration.Companion.seconds
import kotlin.time.TimeSource
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineStart
import kotlinx.coroutines.Deferred
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.ExperimentalCoroutinesApi
import kotlinx.coroutines.async
import kotlinx.coroutines.awaitAll
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.ensureActive
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.channelFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.conflate
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.emitAll
import kotlinx.coroutines.flow.flatMapLatest
import kotlinx.coroutines.flow.flow
import kotlinx.coroutines.flow.flowOn
import kotlinx.coroutines.flow.map
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Semaphore
import kotlinx.coroutines.sync.withPermit
import kotlinx.coroutines.withContext

/**
 * 分页与全量列目录、单飞去重请求表、容量有界目录列表缓存、子文件摘要采样、空目录探测、
 * 子树统计、空间地图快照与自然序/时长多维排序引擎。
 */
internal class DriveListingEngine(
    private val ctx: DriveRepoContext,
) {
    internal class Listing(
        val files: List<FileStat>,
        val listedAt: TimeSource.Monotonic.ValueTimeMark,
        val stale: Boolean = false,
    ) {
        val weight: Long = 128L + files.sumOf { file ->
            256L + 2L * (
                file.id.length + file.parentId.length + file.name.length + file.thumbnailLink.length +
                    file.params.entries.sumOf { it.key.length + it.value.length }
                )
        }

        fun expired(): Listing = if (stale) this else Listing(files, listedAt, stale = true)
    }

    internal val listings = MutableStateFlow<Map<String, Listing>>(emptyMap())
    internal val listingRequests = MutableStateFlow<Map<String, Deferred<List<FileStat>>>>(emptyMap())

    private val folderMeaninglessCacheFlow = MutableStateFlow<Map<String, Boolean>>(emptyMap())
    val folderMeaninglessCache: Map<String, Boolean> get() = folderMeaninglessCacheFlow.value

    internal val childContents = FolderContentMemory(ctx.cacheStore, ctx.backgroundScope)
    internal val childNameFetches = Semaphore(CHILD_NAME_CONCURRENCY)

    val childContentsFlow: StateFlow<Map<String, List<ChildFile>>> get() = childContents.state

    private val _folderEmptiness = MutableStateFlow<Map<String, Boolean>>(emptyMap())
    val folderEmptiness: StateFlow<Map<String, Boolean>> = _folderEmptiness.asStateFlow()

    private val spaceRefreshes = MutableStateFlow<Map<String, Long>>(emptyMap())
    private data class SpaceSyncState(val running: Boolean = false, val error: String? = null)

    fun resetOnAccountSwitchLocked() {
        listingRequests.value = emptyMap()
        listings.value = emptyMap()
        folderMeaninglessCacheFlow.value = emptyMap()
        _folderEmptiness.value = emptyMap()
    }

    fun markFolderNotEmpty(folderId: String) {
        _folderEmptiness.update { it + (folderId to false) }
    }

    fun invalidateFolderEmptiness(folders: Set<String>?) {
        _folderEmptiness.update { known -> if (folders == null) emptyMap() else known - folders }
    }

    fun evictInactiveListings(activeFolderIds: Set<String>) {
        listings.update { cache -> cache.filterKeys { it in activeFolderIds } }
    }

    fun refreshSpaceFolder(folderId: String) {
        spaceRefreshes.update { it + (folderId to ((it[folderId] ?: 0L) + 1L)) }
    }

    suspend fun loadSpaceFolderPreview(
        folderId: String,
        includeVaulted: Boolean,
        limit: Int = 128,
    ): List<SpacePreviewBlock> = withContext(Dispatchers.Default) {
        val index = withPikoLock(ctx.index.treeStateLock) { ctx.index.driveTreeIndex }
        spaceFolderPreviewChildren(index, folderId, includeVaulted, limit, ctx.vaultLedger)
    }

    @OptIn(ExperimentalCoroutinesApi::class)
    fun observeSpaceFolder(folderId: String, includeVaulted: Boolean): Flow<SpaceFolderSnapshot> =
        ctx.clientManager.currentClient.flatMapLatest { asked ->
            flow {
                if (asked != null && ctx.clientManager.currentClient.value === asked) {
                    ctx.index.enterAccount(asked.account)
                }
                emitAll(ctx.index.treeBindingFlow.flatMapLatest { index ->
                    spaceRefreshes.map { it[folderId] ?: 0L }.distinctUntilChanged().flatMapLatest {
                        channelFlow {
                            val status = MutableStateFlow(SpaceSyncState())
                            val ledgerFlow = ctx.vaultLedger?.projection ?: MutableStateFlow(AccountVaultLedger.Projection())
                            fun pendingFolders(): Set<String> = withPikoLock(ctx.index.treeStateLock) {
                                if (VirtualVaultLocation.isVirtualFolder(folderId)) return@withPikoLock emptySet()
                                val state = index.flow.value
                                if (state.complete && state.dirtyFolders.isEmpty()) return@withPikoLock emptySet()
                                if (state.complete) {
                                    if (folderId.isEmpty()) {
                                        return@withPikoLock state.dirtyFolders.filterTo(LinkedHashSet()) {
                                            !VirtualVaultLocation.isVirtualFolder(it)
                                        }
                                    }
                                    return@withPikoLock state.dirtyFolders.filterTo(LinkedHashSet()) { dirtyId ->
                                        if (VirtualVaultLocation.isVirtualFolder(dirtyId)) return@filterTo false
                                        var cursor: String? = dirtyId
                                        var hops = 0
                                        while (cursor != null && hops++ < 128) {
                                            if (cursor == folderId) return@filterTo true
                                            if (cursor.isEmpty()) break
                                            cursor = state.entries[cursor]?.parentId
                                        }
                                        false
                                    }
                                }
                                val descendants = index.descendantFolders(folderId) + folderId
                                descendants.filterTo(LinkedHashSet()) {
                                    !VirtualVaultLocation.isVirtualFolder(it) &&
                                        (it in state.dirtyFolders || it !in state.listedFolders)
                                }
                            }
                            val isBuildingFlow = ctx.index.treeBuildProgressFlow.map { it.isBuilding }.distinctUntilChanged()
                            combine(index.flow, isBuildingFlow, status, ctx.mutations.optimisticRevision, ledgerFlow) { _, building, sync, _, _ ->
                                val isVirtualTarget = VirtualVaultLocation.isVirtualFolder(folderId)
                                val needsSync = !isVirtualTarget && asked != null && ctx.clientManager.currentClient.value === asked &&
                                    ctx.index.driveTreeIndex === index && sync.error == null &&
                                    (!index.isComplete || pendingFolders().isNotEmpty())
                                val project: ((List<FileStat>, String?) -> List<FileStat>)? =
                                    if (ctx.mutations.hasPendingOptimisticWrites) {
                                        { files, parent -> ctx.mutations.projectOptimisticFiles(files, parent) }
                                    } else {
                                        null
                                    }
                                spaceFolderSnapshot(
                                    index = index,
                                    folderId = folderId,
                                    includeVaulted = includeVaulted,
                                    isBuilding = !isVirtualTarget && sync.error == null && (building || sync.running || needsSync),
                                    projectOptimistic = project,
                                    vaultLedger = ctx.vaultLedger,
                                ).copy(syncError = sync.error)
                            }.conflate().collect { snapshot ->
                                send(snapshot)
                                if (!VirtualVaultLocation.isVirtualFolder(folderId) &&
                                    asked != null && ctx.clientManager.currentClient.value === asked &&
                                    ctx.index.driveTreeIndex === index && !status.value.running && status.value.error == null &&
                                    (!index.isComplete || pendingFolders().isNotEmpty())
                                ) {
                                    status.value = SpaceSyncState(running = true)
                                    launch {
                  
```

### Core Architecture Module: `shared/src/commonMain/kotlin/dev/piko/shared/download/DownloadQueueStore.kt`
```
@file:JvmMultifileClass
@file:JvmName("PikoDownloadCoordinatorKt")

package dev.piko.shared.download

import dev.piko.data.auth.PikoUserPreferences
import dev.piko.data.repository.FileNameSanitizer
import dev.piko.data.repository.isPlayableVideo
import dev.piko.download.DownloadBatch
import dev.piko.download.DownloadStatus
import dev.piko.download.DownloadTask
import dev.piko.shared.data.LeasedFile
import dev.piko.shared.data.PikoCacheStore
import dev.piko.shared.data.PikoClientProvider
import dev.piko.shared.data.runSuspendCatching
import dev.piko.shared.i18n.tr
import dev.piko.shared.log.PikoLog
import dev.piko.shared.log.logFailure
import dev.piko.shared.log.logFile
import dev.piko.shared.log.logFolder
import dev.piko.shared.media.DownloadQuality
import dev.piko.shared.media.cache.PikoFileCachePool
import dev.piko.shared.upload.isUploading
import io.github.nihildigit.pikpak.FileKind
import io.github.nihildigit.pikpak.FileStat
import io.github.nihildigit.pikpak.ResolvedFile
import io.github.nihildigit.pikpak.TaskPhase
import kotlin.jvm.JvmMultifileClass
import kotlin.jvm.JvmName
import kotlin.time.Clock
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.CoroutineStart
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.IO
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.conflate
import kotlinx.coroutines.flow.distinctUntilChangedBy
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.Semaphore
import kotlinx.coroutines.sync.withLock
import kotlinx.coroutines.sync.withPermit
import kotlinx.coroutines.withContext
import kotlinx.serialization.Serializable
import kotlinx.serialization.builtins.ListSerializer
import kotlinx.serialization.json.Json

internal class DownloadQueueStore(
    private val clientProvider: PikoClientProvider,
    private val preferences: PikoUserPreferences,
    private val storage: PikoDownloadStorage,
    private val scope: CoroutineScope,
    private val fileCachePool: PikoFileCachePool,
    private val cacheStore: PikoCacheStore?,
) {
    private val _tasks = MutableStateFlow<Map<String, DownloadTask>>(emptyMap())
    val tasks: StateFlow<Map<String, DownloadTask>> = _tasks.asStateFlow()

    private val _listings = MutableStateFlow<Map<String, FolderListing>>(emptyMap())
    val listings: StateFlow<Map<String, FolderListing>> = _listings.asStateFlow()

    private val listingWork = MutableStateFlow<Map<String, ListingWork>>(emptyMap())

    private data class ListingWork(
        val folder: FileStat,
        val source: DownloadFolderSource?,
        val maxHeight: Int?,
        val targetDirectory: String? = null,
        val job: Job? = null,
        val planned: List<DownloadTask> = emptyList(),
    )

    @Serializable
    private data class PersistedFolderListing(
        val batch: DownloadBatch,
        val folderId: String,
        val folderName: String,
        val maxHeight: Int? = null,
        val createdAtMs: Long = 0L,
        val account: String = "",
        val targetDirectory: String? = null,
    )

    private data class TaskPersistenceKey(
        val status: DownloadStatus,
        val sparseCache: Boolean,
        val fileName: String,
        val mediaId: String?,
        val fullFileSize: Long,
        val targetDirectory: String?,
    )

    private val restoreCompleted = CompletableDeferred<Unit>()

    /**
     * 仅记录上次应用进程退出时仍处于 `PENDING` 或 `DOWNLOADING`、在 [restoreTask] 中被暂置为 `PAUSED` 的任务 ID：
     * - 待所属账号变为当前活动账号后自动恢复为 `PENDING`；
     * - 若在切回所属账号前再次落盘，[flushPersistence] 仍按 `PENDING` 持久化以免丢失自动续传意图；
     * - 运行期手动暂停、运行期切号自动暂停的任务不加入此集合，显式暂停或取消任务时须从此集合移除。
     */
    private val interruptedTasks = MutableStateFlow<Set<String>>(emptySet())
    private val persistLock = Mutex()
    private val enqueueLock = Mutex()
    private val listingSlots = Semaphore(4)
    private var preserveUnreadTasks = false
    private var defaultFolderSource: DownloadFolderSource? = null
    private var batchSequence = 0L

    fun currentAccount(): String = clientProvider.currentClient.value?.account.orEmpty()

    fun belongsToCurrent(task: DownloadTask): Boolean = task.belongsTo(currentAccount())

    suspend fun defaultMaxHeight(): Int = preferences.downloadMaxHeightFlow.first() ?: 0

    fun normalizeTargetDirectory(directory: String?): String? =
        directory?.trim()?.takeIf { it.isNotEmpty() }

    fun storageFor(targetDirectory: String?): PikoDownloadStorage =
        storage.forDirectory(normalizeTargetDirectory(targetDirectory))

    fun storageFor(task: DownloadTask): PikoDownloadStorage =
        storageFor(task.targetDirectory)

    fun storageFor(batch: DownloadBatch): PikoDownloadStorage =
        storageFor(batch.targetDirectory)

    /**
     * 解析任务目标目录的规范化比较键，使「未指定目标目录（使用默认位置）」与「在选择器中显式确认当前默认目录」
     * 归入同一目录身份，避免重复入队、重名冲突或并发写入同一目标文件。
     */
    fun directoryKey(targetDirectory: String?): String {
        val raw = storageFor(targetDirectory).pathFor(DIRECTORY_KEY_PROBE)
        if (raw.startsWith("content:", ignoreCase = true)) return raw.trimEnd('/')
        val normalized = raw.replace('\\', '/').removeSuffix("/$DIRECTORY_KEY_PROBE").trimEnd('/')
        return if (normalized.length >= 2 && normalized[1] == ':') normalized.lowercase() else normalized
    }

    suspend fun awaitRestoreCompleted() {
        restoreCompleted.await()
    }

    fun completeRestore() {
        restoreCompleted.complete(Unit)
    }

    fun updateTask(taskId: String, transform: (DownloadTask) -> DownloadTask) {
        _tasks.update { currentMap ->
            val current = currentMap[taskId] ?: return@update currentMap
            val next = transform(current)
            if (next == current) currentMap else currentMap + (taskId to next)
        }
    }

    fun updateTasks(transform: (Map<String, DownloadTask>) -> Map<String, DownloadTask>) {
        _tasks.update(transform)
    }

    fun removeTask(taskId: String): DownloadTask? {
        val existing = _tasks.value[taskId]
        _tasks.update { it - taskId }
        return existing
    }

    fun batchTaskIds(batchId: String): List<String> =
        _tasks.value.values.filter { it.batch?.id == batchId }.map { it.taskId }

    fun clearInterruptedTask(taskId: String) {
        interruptedTasks.update { it - taskId }
    }

    fun clearInterruptedTasks(ids: Set<String>) {
        interruptedTasks.update { it - ids }
    }

    fun clearAllInterruptedTasks() {
        interruptedTasks.value = emptySet()
    }

    fun resumeInterruptedForAccount(account: String): Int {
        var resumedCount = 0
        _tasks.update { current ->
            resumedCount = 0
            current.mapValues { (id, task) ->
                if (id in interruptedTasks.value && task.belongsTo(account) && task.status == DownloadStatus.PAUSED) {
                    resumedCount++
                    task.copy(status = DownloadStatus.PENDING, errorMessage = null)
                } else {
                    task
                }
            }
        }
        interruptedTasks.update { ids ->
            ids.filterTo(HashSet()) { id ->
                _tasks.value[id]?.let { !it.belongsTo(account) } == true
            }
        }
        return resumedCount
    }

    /**
     * 读回上次保存的任务表与待处理文件夹枚举状态。
     */
    suspend fun restore() {
        val saved = runSuspendCatching {
            val serialized = preferences.loadDownloadTasks()
            preserveUnreadTasks = serialized.isNotBlank()
            val decoded = if (serialized.isBlank()) emptyList() else json.decodeFromString(taskListSerializer, serialized)
            preserveUnreadTasks = false
            decoded
        }.logFailure(DOWNLOAD_LOG_TAG, "Failed to load persisted download tasks, preserving raw data").getOrDefault(emptyList())
        runSuspendCatching {
            val serialized = cacheStore?.read("pending-folder-downloads.json")
            val pending = serialized?.takeIf { it.isNotBlank() }?.let {
                json.decodeFromString(ListSerializer(PersistedFolderListing.serializer()), it)
            }.orEmpty()
            pending.forEach { item ->
                val folder = FileStat(id = item.folderId, name = item.folderName, kind = FileKind.FOLDER)
                val targetDir = normalizeTargetDirectory(item.targetDirectory ?: item.batch.targetDirectory)
                val batch = if (item.batch.targetDirectory == targetDir) item.batch else item.batch.copy(targetDirectory = targetDir)
                _listings.update { current -> mapOf(batch.id to FolderListing(batch, item.createdAtMs, item.account)) + current }
                listingWork.update { current -> mapOf(batch.id to ListingWork(folder, null, item.maxHeight, targetDirectory = targetDir)) + current }
            }
        }.logFailure(DOWNLOAD_LOG_TAG, "Failed to load pending folder download listings")
        if (saved.isEmpty()) return
        val restored = withContext(Dispatchers.IO) { saved.mapNotNull { restoreTask(it) } }
        PikoLog.i(
            DOWNLOAD_LOG_TAG,
            "Restored download tasks: saved=${saved.size}, restored=${restored.size}, " +
                "incomplete=${restored.count { it.status != DownloadStatus.COMPLETED }}, droppedMissingOrIncomplete=${saved.size - restored.size}",
        )
        _tasks.update { current -> restored.associateBy { it.taskId } + current }
    }

    private suspend fun restoreTask(task: DownloadTask): DownloadTask? {
        if (task.status == DownloadStatus.PENDING || task.status == DownloadStatus.DOWNLOADING) {
            interruptedTasks.update { it + task.taskId }
        }
        val cachedBytes = if (task.status != 
```

### Core Architecture Module: `shared/src/commonMain/kotlin/dev/piko/shared/media/player/PlayerScreenState.kt`
```
package dev.piko.shared.media.player

import kotlinx.coroutines.IO
import dev.piko.shared.i18n.tr

import androidx.compose.runtime.derivedStateOf
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableLongStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import androidx.compose.runtime.snapshotFlow
import dev.piko.data.auth.PlayerGestureDefaults
import dev.piko.data.repository.isPlayableAudio
import dev.piko.shared.log.PikoLog
import dev.piko.shared.log.logFile
import dev.piko.shared.media.AUTO_QUALITY
import dev.piko.shared.media.MediaService
import dev.piko.shared.media.ORIGINAL_QUALITY
import dev.piko.shared.media.PlayableMediaInfo
import dev.piko.shared.media.PlayableMediaKind
import dev.piko.shared.media.PreparedPlayback
import dev.piko.shared.media.bestTranscodeName
import dev.piko.shared.media.transcodeName
import dev.piko.shared.media.proxy.ProxyStream
import dev.piko.shared.media.storyboard.StoryboardSource
import dev.piko.shared.media.storyboard.StoryboardSourceResolver
import dev.piko.shared.runtime.PikoWorkloadGovernor
import dev.piko.shared.runtime.WorkPhase
import dev.piko.shared.runtime.WorkPurpose
import io.github.nihildigit.pikpak.BufferBudget
import io.github.nihildigit.pikpak.ConsumerIntent
import io.github.nihildigit.pikpak.PikPakClient
import io.github.nihildigit.pikpak.PlaybackBufferSnapshot
import io.github.nihildigit.pikpak.ServiceIntent
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.NonCancellable
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.async
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.SharedFlow
import kotlinx.coroutines.flow.asSharedFlow
import kotlinx.coroutines.flow.collectLatest
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import kotlinx.coroutines.withTimeoutOrNull
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds
import kotlin.time.TimeSource

/**
 * 播放器的取流策略与播放状态，两端共用。
 *
 * 取流顺序：本机完整副本 → 本机代理（SDK reader）→ 直链 → 转码流。前三步读的是同一份字节，
 * 只在「还没出第一帧就失败」时往下走一级；播到一半断掉则原路退避重连，从断点续上。
 * 续播位置每 5 秒写一次、离开时补一次，放到最后十秒记为 0。
 *
 * 控件与画面表面各端自己做，这里只暴露控件需要的纯数据与动作，让控件保持无状态。
 * 形状与 DriveScreenState 相同：Compose State、派生值走 derivedStateOf、一次性提示走 [messages]。
 */
class PlayerScreenState(
    private val repository: MediaService,
    private val backend: PlaybackBackend,
    private val scope: CoroutineScope,
    initialFileId: String,
    initialFileName: String,
    initialLocalPath: String? = null,
    /** 从这里开播，不查续播记录。随机片段里「看完整」从正在看的那一处接着放。 */
    initialStartMillis: Long? = null,
    /**
     * 这个文件在本机的完整副本，没有返回 null。[hint] 是调用方已知的路径，可能已被删除。
     * 分段下载的片段不算完整副本，由平台自己排除。
     */
    private val resolveLocalPath: suspend (fileId: String, hint: String?) -> String? = { _, hint -> hint },
    /**
     * 设置里的播放画质：-1（[PlayerGestureDefaults.PLAYBACK_AUTO_HEIGHT]）是自动，0 是原画，正整数是画面高度上限。
     * 每次准备时读，播放器开着时改了设置，下一集起生效。
     * 挂起取值而不是收集成 State：头一集准备时收集多半还没拿到第一个值，会按默认值开。
     */
    private val defaultMaxHeight: suspend () -> Int = { PlayerGestureDefaults.PLAYBACK_AUTO_HEIGHT },
    private val recoveryDelaysMillis: LongArray = RECOVERY_DELAYS_MILLIS,
    aiSubtitleDecoder: AiSubtitlePcmDecoder? = null,
    aiSubtitleVadFactory: (() -> SileroVad?)? = null,
    initialAiSubtitleLanguage: String = "",
    onPersistAiSubtitleLanguage: (suspend (String) -> Unit)? = null,
    initialAiSubtitleOnDemand: Boolean = true,
    onPersistAiSubtitleOnDemand: (suspend (Boolean) -> Unit)? = null,
    initialAiSubtitleSavedSeconds: Long = 0L,
    onAddAiSubtitleSavedSeconds: (suspend (Long) -> Unit)? = null,
) {
    var fileId by mutableStateOf(initialFileId)
        private set
    var title by mutableStateOf(initialFileName)
        private set
    private var localPathHint: String? = initialLocalPath

    var isLocalPlayback by mutableStateOf(false)
        private set
    /** 当前本地播放时实际打开的本机路径/URI，供预览帧缓存本地抽帧使用。 */
    var resolvedLocalPath by mutableStateOf<String?>(null)
        private set
    var mediaInfo by mutableStateOf<PlayableMediaInfo?>(null)
        private set
    var isPreparing by mutableStateOf(true)
        private set

    /** 退避重连或换源途中。期间不报错，否则每次重连都会闪一次失败卡片。 */
    var isRecovering by mutableStateOf(false)
        private set
    private var failure by mutableStateOf<String?>(null)

    /** 实际在放的变体，null 为原画。与用户所选不同之处在于它包含自动换上的转码流。 */
    private var activeQuality by mutableStateOf<String?>(null)

    /** 是否处于「自动」动态画质模式：按倍速有效码率需求、实测吞吐与缓冲余量在原画与转码档位间平滑升降。 */
    var isAutoQuality by mutableStateOf(false)
        private set

    /** 当播放转码流且原画为大体积未缓存 MKV 时，探测到的原画内封字幕轨元数据（供字幕列表提示）。 */
    var originalSubtitleHints by mutableStateOf<List<OriginalSubtitleTrackInfo>>(emptyList())
        private set

    private var aiSubtitleHoldingPlayback = false

    private val aiSubtitleController = AiSubtitleController(
        repository = repository,
        decoder = aiSubtitleDecoder,
        scope = scope,
        positionMillisProvider = { backend.positionMillis },
        isPlayingProvider = { backend.isPlaying && !isLoading },
        playbackSpeedProvider = { backend.speed.coerceIn(0.5f, 4.0f) },
        mediaInfoProvider = { mediaInfo },
        currentFileIdProvider = { fileId },
        isLocalPlaybackProvider = { isLocalPlayback },
        audioTrackCountProvider = { backend.audioTracks.size },
        selectedAudioStreamIndexProvider = {
            val selectedId = backend.selectedAudioTrackId
            backend.audioTracks.indexOfFirst { it.id == selectedId }
        },
        vadFactory = aiSubtitleVadFactory,
        onRequestPlaybackHold = { hold ->
            if (hold) {
                if (backend.isPlaying && !aiSubtitleHoldingPlayback) {
                    aiSubtitleHoldingPlayback = true
                    backend.pause()
                }
            } else if (aiSubtitleHoldingPlayback) {
                aiSubtitleHoldingPlayback = false
                if (!released) backend.play()
            }
        },
        initialLanguage = initialAiSubtitleLanguage,
        onPersistLanguage = onPersistAiSubtitleLanguage,
        initialOnDemand = initialAiSubtitleOnDemand,
        onPersistOnDemand = onPersistAiSubtitleOnDemand,
        initialSavedSeconds = initialAiSubtitleSavedSeconds,
        onAddSavedSeconds = onAddAiSubtitleSavedSeconds,
    )

    val aiSubtitleState: kotlinx.coroutines.flow.StateFlow<AiSubtitleUiState>
        get() = aiSubtitleController.uiState

    fun setAiSubtitleOnDemand(enabled: Boolean) {
        aiSubtitleController.setOnDemand(enabled)
    }

    fun setAiSubtitlesEnabled(enabled: Boolean) {
        if (enabled) {
            preferredSubtitle = null
            prefersSubtitlesOff = true
            tracksChosenThisFile = true
            backend.selectSubtitleTrack(null)
            aiSubtitleController.enable()
        } else {
            aiSubtitleController.disable()
        }
    }

    fun selectAiSubtitleLanguage(language: String) {
        if (!aiSubtitleController.uiState.value.on) {
            preferredSubtitle = null
            prefersSubtitlesOff = true
            tracksChosenThisFile = true
            backend.selectSubtitleTrack(null)
            aiSubtitleController.enable(language)
        } else {
            aiSubtitleController.setLanguage(language)
        }
    }

    /** 本次从续播位置开始时非 null，5 秒后清掉；控件据此显示「从头播放」提示。 */
    var resumedFromMillis by mutableStateOf<Long?>(null)
        private set

    val isImage by derivedStateOf { mediaInfo?.kind == PlayableMediaKind.Image }
    val isAudioFile by derivedStateOf { mediaInfo?.kind == PlayableMediaKind.Audio || title.isPlayableAudio() }

    private val knownContent
        get() = if (isLocalPlayback || fileId.isBlank()) null else repository.knownContentMetadata(fileId)

    val isPlaying: Boolean get() = backend.isPlaying
    val positionMillis: Long get() = backend.positionMillis
    val bufferedPositionMillis: Long get() = backend.bufferedPositionMillis
    val aspectRatio: PlayerAspectRatio? get() = backend.aspectRatio
    val cropRegion: VideoCropRegion? get() = backend.cropRegion
    val videoAspect: Float? by derivedStateOf {
        backend.videoAspect ?: mediaInfo?.let { info ->
            if (info.width > 0 && info.height > 0) {
                if (rotationDegrees % 180 == 0) info.width.toFloat() / info.height
                else info.height.toFloat() / info.width
            } else null
        } ?: knownContent?.let { content ->
            val w = content.width ?: 0
            val h = content.height ?: 0
            if (w > 0 && h > 0) {
                if (rotationDegrees % 180 == 0) w.toFloat() / h else h.toFloat() / w
            } else null
        }
    }

    val isLoading by derivedStateOf { isPreparing || isRecovering || (!isImage && (backend.isBuffering || seeking)) }

    /** 加载与定位缓冲期间的实时网络速度（如 `"4.2 MB/s"` 或 `"680 KB/s"`）；本地播放或未采样到时为 null。 */
    var loadingSpeedText by mutableStateOf<String?>(null)
        private set

    val durationMillis by derivedStateOf {
        backend.durationMillis.takeIf { it > 0L }
            ?: ((mediaInfo?.durationSeconds ?: 0L) * 1000L).takeIf { it > 0L }
            ?: (knownContent?.durationMillis ?: 0L)
    }

    /** 后端不能调速时为 null，控件据此隐藏倍速入口。 */
    val playbackSpeed by derivedStateOf { if (backend.supportsSpeed) backend.speed else null }

    val qualityOptions by derivedStateOf {
        val info = mediaInfo
        if (isLocalPlayback) {
            emptyList()
        } else if (info != null) {
            if (info.kind != PlayableMediaKind.Video) {
                emptyList()
            } else {
     
```

### Core Architecture Module: `shared/src/commonMain/kotlin/dev/piko/shared/media/player/SubtitleBrowserState.kt`
```
package dev.piko.shared.media.player

import androidx.compose.runtime.derivedStateOf
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.setValue
import dev.piko.shared.data.PikoDriveRepository
import dev.piko.shared.data.PikoFileSortOrder
import dev.piko.shared.data.PikoPathBreadcrumb
import dev.piko.shared.log.PikoLog
import dev.piko.shared.log.logFile
import dev.piko.shared.log.logFolder
import io.github.nihildigit.pikpak.FileStat
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.launch

/**
 * 播放器里从网盘挑字幕：从视频所在的文件夹开始，列出子文件夹与播放器能读的字幕文件，可以上下进出。
 *
 * 路径栈与 FolderPickerState 一样由自身独立维护，与 DriveWorkspace 主工作区标签路径栈隔离，挑字幕时不会改动网盘页当前浏览目录。
 * 一次列全不分页：字幕通常就在视频旁边，目录不大，分页只会让同目录的字幕排不到一起。
 */
class SubtitleBrowserState(
    private val driveRepo: PikoDriveRepository,
    private val scope: CoroutineScope,
    private val videoFileId: String,
) {
    /** 视频所在目录的完整路径还没查到时为空。 */
    var path by mutableStateOf<List<PikoPathBreadcrumb>>(emptyList())
        private set
    val current: PikoPathBreadcrumb? by derivedStateOf { path.lastOrNull() }

    var folders by mutableStateOf<List<FileStat>>(emptyList())
        private set
    var subtitles by mutableStateOf<List<FileStat>>(emptyList())
        private set
    var isLoading by mutableStateOf(true)
        private set
    var loadError by mutableStateOf<String?>(null)
        private set

    private var loadJob: Job? = null

    init {
        loadJob = scope.launch {
            // 查不到视频所在的目录（本机文件、查询失败）时从根目录开始
            path = driveRepo.locateFolder(videoFileId).getOrNull() ?: listOf(PikoDriveRepository.ROOT_BREADCRUMB)
            load()
        }
    }

    fun open(folder: FileStat) {
        if (path.isEmpty()) return
        path = path + PikoPathBreadcrumb(folder.id, folder.name)
        reload()
    }

    /** 已在根目录时返回 false。 */
    fun navigateUp(): Boolean {
        if (path.size <= 1) return false
        path = path.dropLast(1)
        reload()
        return true
    }

    fun navigateTo(index: Int) {
        if (index !in 0 until path.lastIndex) return
        path = path.take(index + 1)
        reload()
    }

    fun reload() {
        if (path.isEmpty()) return
        loadJob?.cancel()
        loadJob = scope.launch { load() }
    }

    private suspend fun load() {
        val folderId = current?.id ?: return
        isLoading = true
        loadError = null
        folders = emptyList()
        subtitles = emptyList()
        val cached = driveRepo.cachedBrowsable(folderId, PikoFileSortOrder.NAME_ASC)
        val result = if (cached != null) Result.success(cached) else driveRepo.listBrowsable(folderId, PikoFileSortOrder.NAME_ASC)
        result
            .onSuccess { files ->
                // .piko 是设置同步的目录，网盘页同样不列
                folders = files.filter { it.isFolder && !(folderId.isEmpty() && it.name == ".piko") }
                subtitles = files.filter { !it.isFolder && isPlayerSubtitleName(it.name) }
            }
            .onFailure { error ->
                PikoLog.w(TAG, "Failed to list subtitle directory ${logFolder(folderId)} for video ${logFile(videoFileId, "")}", error)
                loadError = error.message ?: dev.piko.shared.i18n.tr("未知错误", "Unknown error", "不明なエラー", "알 수 없는 오류", "未知錯誤")
            }
        isLoading = false
    }

    private companion object {
        const val TAG = "SubtitleBrowser"
    }
}

```

### Core Architecture Module: `shared/src/commonMain/kotlin/dev/piko/shared/media/proxy/LoopbackSocketTuning.kt`
```
package dev.piko.shared.media.proxy

import io.ktor.network.selector.SelectorManager
import io.ktor.network.sockets.Socket

/**
 * 本机回环代理连接写出端：直接向底层非阻塞传输通道写出并限制内核 `SO_SNDBUF`，
 * 绕开 Ktor `ByteChannel` 默认 1 MiB 用户态缓冲，使 [io.github.nihildigit.pikpak.ReadTicket] 游标紧贴播放器真实消费进度。
 */
internal interface LoopbackSocketWriter {
    suspend fun writeFully(buffer: ByteArray, offset: Int, length: Int)

    suspend fun writeUtf8(text: String) {
        val bytes = text.encodeToByteArray()
        writeFully(bytes, 0, bytes.size)
    }

    suspend fun flushAndClose()
}

internal expect fun openLoopbackSocketWriter(
    socket: Socket,
    selector: SelectorManager,
    sendBufferBytes: Int,
): LoopbackSocketWriter

```

### Core Architecture Module: `shared/src/commonMain/kotlin/dev/piko/shared/media/storyboard/StoryboardEngine.kt`
```
package dev.piko.shared.media.storyboard

import dev.piko.shared.log.PikoLog
import dev.piko.shared.log.logFile
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.IO
import kotlinx.coroutines.Job
import kotlinx.coroutines.NonCancellable
import kotlinx.coroutines.async
import kotlinx.coroutines.awaitAll
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.combine
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.drop
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.flow.updateAndGet
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import kotlinx.coroutines.withContext
import kotlinx.coroutines.withTimeoutOrNull
import kotlin.math.abs
import kotlin.time.Clock

/**
 * 播放器实时状态快照，用于控制雪碧图三阶段触发与动态并发退让策略。
 */
data class StoryboardPlaybackGate(
    val firstFrameReady: Boolean = false,
    val bufferedAheadMs: Long = 0L,
    val isPlaying: Boolean = false,
    /** 正在准备、重连、拖动定位或网络卡顿缓冲时为 true，后台雪碧图抓取立即暂停让路。 */
    val isPlaybackBusy: Boolean = true,
    /** 后端是否已上报可信缓冲读数：`true` 时 `bufferedAheadMs == 0L` 视为真实耗尽并立即退让；`false` 时视为未上报。 */
    val hasBufferReading: Boolean = bufferedAheadMs > 0L,
)

/**
 * 单视频全片雪碧图引擎（仅对 `<= 480P` MPEG-TS 转码流启用，支持 HEVC `0x24` 与 H.264/AVC `0x1B`）：
 * - Stage (a) 磁盘缓存命中（按 `gcid`）：开播即并行读入（`< 5ms`，0 字节网络流量）；对旧版稀疏 `.sb2`（时长 `>= 3m` 且帧数不足计划槽位的 65%）自动在内存中降级为部分缓存并后台补齐；
 * - Stage (b) 事件驱动启动与统一动态并发调度：首帧就绪且暂停/缓冲健康（`>= 3s` 零等待启动，未上报缓冲余量时平稳播放 `>= 800ms` 启动）后，
 *   由单队列优先级调度器（Priority 0 用户焦距附近 16 槽 > Priority 1 Wave 1 锚点 > Priority 2 Wave 2 其余槽位）
 *   驱动动态并发（暂停或交互优先 6 路并发、播放中缓冲充裕时 Wave 1 4 路、Wave 2 3 路，缓冲低于 3s 或卡顿立即退让为 0）；
 * - 传输分层与增量流式扫描：流头探测、Priority 0 焦点槽与 Priority 1 Wave 1 锚点走 [StoryboardFetchPriority.URGENT] 高优通道，
 *   Wave 2 后台补齐走 [StoryboardFetchPriority.BACKGROUND] 礼让通道；流式读取边收边扫描并在首个完整 IDR 就绪后立即中止 HTTP 流，
 *   单次往返即可覆盖 10s+ 长 GOP 且零多余尾部流量；
 * - 复用单个持久化 [StoryboardIdrDecoder]，仅在 2–5ms 解码阶段串行加锁，网络拉取 100% 并行重叠。
 */
class StoryboardEngine(
    val source: StoryboardSource,
    private val cache: StoryboardCache,
    private val resolveStreamSize: suspend () -> Long?,
    private val fetchRange: suspend (offset: Long, length: Int) -> ByteArray?,
    private val decoderFactory: () -> StoryboardIdrDecoder?,
    private val playbackGate: StateFlow<StoryboardPlaybackGate>,
    private val scope: CoroutineScope,
    private val nowMillis: () -> Long = { Clock.System.now().toEpochMilliseconds() },
    private val streamFetcher: StoryboardStreamFetcher? = null,
    private val onTransportGateChange: ((yieldBackground: Boolean, urgentAllowed: Boolean) -> Unit)? = null,
    private val onClose: (() -> Unit)? = null,
) : AutoCloseable {
    private val initialSlotCount = StoryboardPlanner.slotCountForDuration(source.durationMillis)
    private val boostCoalesceThresholdMs = run {
        val slotStep = if (initialSlotCount > 0) source.durationMillis / initialSlotCount else 0L
        maxOf(BOOST_COALESCE_MIN_DELTA_MS, slotStep / 2L)
    }
    private val stateLock = Mutex()
    private val decodeLock = Mutex()
    private val persistLock = Mutex()
    private val decodedBySlot = LinkedHashMap<Int, StoryboardFrame>()
    private val failedSlots = HashSet<Int>()

    private val _timeline = MutableStateFlow(
        StoryboardTimeline(
            durationMillis = source.durationMillis,
            totalSlots = initialSlotCount,
            frames = emptyList(),
            isComplete = false,
        ),
    )
    val timeline: StateFlow<StoryboardTimeline> = _timeline.asStateFlow()

    private val _plannedSlots = MutableStateFlow<List<StoryboardSlotPlan>>(emptyList())
    val plannedSlots: StateFlow<List<StoryboardSlotPlan>> = _plannedSlots.asStateFlow()

    private val priorityTargetMs = MutableStateFlow<Long?>(null)
    private val hasUserBoost = MutableStateFlow(false)
    internal val activePriorityTargetMs: Long? get() = priorityTargetMs.value
    private var workerJob: Job? = null
    @kotlin.concurrent.Volatile
    private var closed = false
    @kotlin.concurrent.Volatile
    private var closeNotified = false
    private var dirtyNewFrames = 0
    private var continuationFetches = 0
    private var totalBytesRead = 0L

    private fun notifyClosedOnce() {
        if (closeNotified) return
        closeNotified = true
        runCatching { onClose?.invoke() }
    }

    fun start() {
        if (workerJob != null || closed) return
        workerJob = scope.launch(Dispatchers.IO) {
            try {
                runEngine()
            } finally {
                notifyClosedOnce()
            }
        }
    }

    /**
     * Stage (c) 用户交互覆盖：悬停进度条或打开「速览」时调用，立即打破冷启动等待并将目标时刻附近槽位抢占至最高优先级。
     * 高频微幅移动（不足半个槽位间隔）自动合并，避免频繁重排优先级队列。
     */
    fun boostAround(targetMillis: Long) {
        val maxMs = source.durationMillis.coerceAtLeast(0L)
        val clamped = targetMillis.coerceIn(0L, maxMs)
        val prev = priorityTargetMs.value
        if (prev != null) {
            val atBoundary = (clamped == 0L && prev != 0L) || (clamped == maxMs && prev != maxMs)
            if (!atBoundary && abs(clamped - prev) < boostCoalesceThresholdMs) {
                return
            }
        }
        priorityTargetMs.value = clamped
        if (!hasUserBoost.value) {
            hasUserBoost.value = true
        }
    }

    private suspend fun runEngine() {
        // Stage (a): 磁盘缓存命中即刻加载（< 5ms，0 网络）
        val cachedBundle = runCatching { cache.read(source.gcid) }.getOrNull()
        var effectiveComplete = false
        if (cachedBundle != null && cachedBundle.frames.isNotEmpty()) {
            val sparseCompletedCache = isSparseCompletedCache(
                bundle = cachedBundle,
                durationMillis = source.durationMillis,
                expectedSlots = initialSlotCount,
            )
            effectiveComplete = cachedBundle.completed && !sparseCompletedCache
            stateLock.withLock {
                for (frame in cachedBundle.frames) {
                    decodedBySlot[frame.slotIndex] = frame
                }
                publishTimelineLocked(isComplete = effectiveComplete)
            }
            if (effectiveComplete) {
                PikoLog.d(TAG, "Storyboard disk cache hit (complete, ${cachedBundle.frames.size} frames): ${logFile(source.fileId, source.mediaId)}")
                return
            }
            if (sparseCompletedCache) {
                PikoLog.i(
                    TAG,
                    "Storyboard disk cache sparse (${cachedBundle.frames.size}/$initialSlotCount frames), self-healing in background: ${logFile(source.fileId, source.mediaId)}",
                )
            } else {
                PikoLog.d(TAG, "Storyboard disk cache hit (partial, ${cachedBundle.frames.size} frames), continuing fill: ${logFile(source.fileId, source.mediaId)}")
            }
        }

        // Stage (b): 事件驱动等待首帧就绪且暂停/缓冲健康，或被 Stage (c) 交互零延迟打破
        awaitStartupTrigger()
        val engineStartMs = nowMillis()

        val gateWatcher = onTransportGateChange?.let { callback ->
            scope.launch(Dispatchers.Default) {
                combine(playbackGate, hasUserBoost) { g, boosted ->
                    val yieldBg = shouldYieldForBackground(g)
                    val urgentOk = boosted || !yieldBg
                    yieldBg to urgentOk
                }.distinctUntilChanged().collect { (yieldBg, urgentOk) ->
                    callback(yieldBg, urgentOk)
                }
            }
        }

        // 打开一次持久化单解码器，全程复用，退出时确定性释放
        val decoder = decoderFactory()
        if (decoder == null) {
            gateWatcher?.cancel()
            PikoLog.d(TAG, "Storyboard aborted: decoder unavailable: ${logFile(source.fileId, source.mediaId)}")
            return
        }
        try {
            val bootstrap = if (streamFetcher != null) {
                bootstrapStreaming(streamFetcher, decoder)
            } else {
                bootstrapLegacyBatch(decoder)
            } ?: return

            val streamSize = bootstrap.streamSize
            val slots = bootstrap.slots
            val resolvedHeader = bootstrap.header

            if (cachedBundle != null && !effectiveComplete) {
                reconcileCachedSlots(slots)
            }

            // 若流式首探已顺手抽出第 0 槽位 IDR，零额外 RTT 直接解码入库
            val needSlot0 = stateLock.withLock { 0 !in decodedBySlot }
            if (needSlot0 && bootstrap.slot0Idr != null) {
                decodeExtractedIdrIntoSlot(
                    slotIndex = 0,
                    extracted = bootstrap.slot0Idr,
                    header = resolvedHeader,
                    decoder = decoder,
                )
            }

            val wave1 = StoryboardPlanner.wave1Indices(slots.size)
            val wave2 = StoryboardPlanner.wave2Indices(slots.size, wave1)

            // 统一优先级 + 动态并发调度器（覆盖 Priority 0 交互抢占、Priority 1 Wave 1、Priority 2 Wave 2）
            runUnifiedScheduler(
                wave1 = wave1,
                wave2 = wave2,
                allSlots = slots,
                streamSize = streamSize,
                header = resolvedHeader,
                decoder = decoder,
                engineStartMs = engineStartMs,
            )

            val summary = stateLock.withLock {
                val processedAll = slots.isNotEmpty() && decodedBySlot.size + failedSlots.size >= slots.size
                val minCompletedFrames = maxOf(1, (slots.size * MIN_COMPLETION_NUMERATOR) / MIN_COMPLETION_DENOMINATOR)
                val done = processedAll && (failedSlots.isEmpty() || decodedBySlot.size >= minCompletedFrames)
                CompletionSummary(
                    allDone = done,
                    
```


### D2: Asynchronous State & Concurrency
- Analyzed concurrency guarantees, async pipelines, and event handling from PR resolutions and commit changes.

### D3: Error Boundaries, Recovery & Rollbacks
- Exception handling patterns and defect resolutions extracted from closed production bug issues:
- **Issue #67** (2026-12-01): **[Bug] 桌面端点击「任务」页时，无云端缩略图的大体积视频会触发 OOM 闪退**
  *Symptoms*: ### 问题概述 在 Windows 桌面端（Piko 1.5.0 与 1.6.0 均复现），点击左侧 **「任务」** 页面后，JVM 堆内存在几秒内飙升至 91%–98%（接近 4 GiB 上限），随后应用无弹窗、无 `piko-errors.log` 堆栈直接自动崩溃关闭。  ### 根因分析 渲染任务列表项时，对于 `thumbnailLink` 为空的已完成下载任务（例如通过 `leasedSource = true` / `piko-content:` 下载的视频），会错误地将**整个本地 `.mp4` 视频文件**交给图片解码器读入 JVM 堆内存：  1. `dev.piko.ui.screens.transfers.LocalTransferRowKt.LocalTransferVisual`（L55–65）在 `task.thumbnailLink` 为空时，回退调用 `localFiles.thumbnailModel(task.destinationPath)`，过滤条件为 `isMedia || IMAGE_EXTENSIONS.contains(ext)`。由于 `isMedia` 对视频（`.mp4` 等）和音频返回 `true`，视频文件也被当作缩略图传给 `ListLeadingMedia` → Coil `AsyncImage`。 2. `dev.piko.desktop.DesktopPikoPlatform$localFiles$1.thumbnailModel(path)`（L320–325）只要本地文件存在就直接返回原始 `java.io.File`，未做文件类型或体积校验。 3. `dev.piko.desktop.DesktopImageLoaderKt.installImageLoader()`（L57–68）仅配置了 `OkHttpNetworkFetcher` 与 Coil 默认 JVM 组件（`FileUriFetcher` + `SkiaImageDecoder.Factory`），桌面端未注册视频抽帧解码器。 4. `coil3.decode.SkiaImageDecoder$Factory.create()`（L30）无条件接收 `.mp4` 文件，`SkiaImageDecoder.decode()`（L19）调用 `source.source().readByteArray()`（`okio.RealBufferedSource.readByteArray()` → `buffer.writeAll(source)`），试图将**整个数 GB 的 `.mp4` 文件一次性读入 JVM 堆内存**。 5. 当任务列表里存在多个本地仍保留的 5–8 GB 无缩略图 `.mp4` 文件时，打开「任务」页会并发读取多个大文件，瞬间打爆 4024 MiB JVM 堆上限触发 `OutOfMemoryError`。由于 `OutOfMemoryError` 属于 `java.lang.Error` 且堆已耗尽，`MainKt` / `PikoWindowKt.showWindowFault` 无法写入日志或弹出提示框，最终进入 `finally` 块销毁窗口并退出进程。  ### 复现步骤 1. 通过无远程缩略图的来源（`piko-content:...`，`leasedSource: true`，`thumbnailLink` 为空）下载 1 个或多个数 GB 的 `.mp4` 视频，并保留
  **Post-Mortem & Fix Analysis**:
  > working on it

- **Issue #64** (2026-11-28): **ios播放器问题**
  *Symptoms*: <img width="1206" height="2622" alt="f2d4e87bf93673484ce9db5e089032f5" src="https://github.com/user-attachments/assets/feee5168-b10c-470f-8389-fbf3c94a5bf8" />  想问下ios端有做内置播放器吗，我播放视频的时候都弹出来的是系统自带的视频播放样式，没有弹出设置里可调的视频播放器样式，如图
  **Post-Mortem & Fix Analysis**:
  > 会在下个版本尝试支持, 由于我手头没有 iPhone 来测试, 如果有 bug 欢迎反馈
  > 好的感谢大佬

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

### Incident Patch 1: `95797b14` (2026-11-29)
**Commit Message**: Fix cloud CI blockers: iOS compile errors, crashpad pkill self-kill, FileMutations undo race, and ARM64/Release Gradle memory caps

**File**: `.github/workflows/release.yml` (modified, +8/-1)
```diff
@@ -295,7 +295,14 @@ jobs:
         run: |
           .\gradlew.bat :desktopApp:desktopTest --tests "*BundledNativesTest*" --tests "*DesktopPikoDownloadStorageTest*" `
             --no-daemon --no-configuration-cache --stacktrace `
-            '-DGRADLE_ACTIONS_SKIP_BUILD_RESULT_CAPTURE=true'
+            '-DGRADLE_ACTIONS_SKIP_BUILD_RESULT_CAPTURE=true' `
+            '-Dorg.gradle.jvmargs=-Xmx2560m -XX:MaxMetaspaceSize=768m -XX:+UseParallelGC -Dfile.encoding=UTF-8' `
+            '-Dkotlin.daemon.jvmargs=-Xmx2048m -XX:MaxMetaspaceSize=768m -XX:+UseParallelGC'
+          $testExit = $LASTEXITCODE
+          Get-CimInstance Win32_Process -Filter "Name='java.exe'" -ErrorAction SilentlyContinue |
+            Where-Object { $_.CommandLine -like '*KotlinCompileDaemon*' } |
+            ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
+          if ($testExit -ne 0) { exit $testExit }
 
       # SignPath 正式生产证书尚未就绪，暂时注释掉签名步骤，直接用构建出的应用目录打包
       # - name: Upload unsigned launcher
```

**File**: `.github/workflows/test.yml` (modified, +10/-3)
```diff
@@ -287,7 +287,14 @@ jobs:
         run: |
           .\gradlew.bat :shared:desktopTest --tests "*PikoTreeDatabaseFactoryTest*" `
             :desktopApp:desktopTest --tests "*BundledNativesTest*" --tests "*DesktopPikoDownloadStorageTest*" `
-            --stacktrace
+            --no-daemon --stacktrace `
+            '-Dorg.gradle.jvmargs=-Xmx2560m -XX:+UseParallelGC' `
+            '-Dkotlin.daemon.jvmargs=-Xmx2048m -XX:+UseParallelGC'
+          $testExit = $LASTEXITCODE
+          Get-CimInstance Win32_Process -Filter "Name='java.exe'" -ErrorAction SilentlyContinue |
+            Where-Object { $_.CommandLine -like '*KotlinCompileDaemon*' } |
+            ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
+          if ($testExit -ne 0) { exit $testExit }
 
   # 凭据存进钥匙串的行为（-U 覆盖、-i 的行长上限、锁着时的退出码）只能在真实的 macOS 上验
   macos-keychain:
@@ -464,7 +471,7 @@ jobs:
           force-avd-creation: false
           emulator-options: -no-metrics -no-window -gpu swiftshader_indirect -noaudio -no-boot-anim -camera-back none
           disable-animations: false
-          script: echo "AVD snapshot created"; pkill -9 -f crashpad_handler 2>/dev/null || true
+          script: echo "AVD snapshot created"; pkill -9 -f '[c]rashpad_handler' 2>/dev/null || true
 
       - name: Prepare instrumentation runner script
         shell: bash
@@ -474,7 +481,7 @@ jobs:
           set -euo pipefail
           # Android 模拟器退出后 crashpad_handler 常残留并占住 stdout/stderr 管道，导致 runner 无限挂起；
           # Linux /proc/<pid>/comm 上限 15 字符（crashpad_handler 为 16 字符），pkill 必须带 -f 匹配完整命令行
-          trap 'pkill -9 -f crashpad_handler 2>/dev/null || true' EXIT
+          trap 'pkill -9 -f "[c]rashpad_handler" 2>/dev/null || true' EXIT
           mkdir -p test-logs
           APP_APK="$(find apks -name '*debug.apk' ! -name '*androidTest*' | head -n 1)"
           TEST_APK="$(find apks -name '*androidTest*.apk' | head -n 1)"
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/presentation/FileCommands.kt` (modified, +1/-1)
```diff
@@ -126,7 +126,7 @@ class FileCommands(
     fun undoAvailability(change: DriveChangeJournal.Change): ActionAvailability {
         val manifests = change.affectedManifestFolders()
         if (manifests.any { it in repository.vault.editingFolders }) return ActionAvailability.Blocked(editingReason())
-        if (session.mutations.active.value.values.any { overlaps(change.affectedFileIds(), it.ids) })
+        if (session.mutations.undoBlocking.value.values.any { overlaps(change.affectedFileIds(), it.ids) })
             return ActionAvailability.Blocked(tr("相关文件正在处理，请待完成后撤销", "Related files are being processed. Undo when finished", "関連ファイルを処理中です。完了後に元に戻してください", "관련 파일을 처리 중입니다. 완료 후 실행을 취소해 주세요", "相關檔案正在處理，請待完成後復原"))
         if (receivingBlocked(change.affectedFileIds(), change !is DriveChangeJournal.Change.Rename))
             return ActionAvailability.Blocked(tr("相关文件夹有保存、上传或解压任务，请先在任务页处理", "Related folders have save, upload or extraction tasks. Check Tasks first", "関連フォルダーに保存、アップロード、解凍タスクがあります。先にタスク画面で確認してください", "관련 폴더에 저장, 업로드 또는 압축 해제 작업이 있습니다. 먼저 작업 페이지에서 확인해 주세요", "相關資料夾有儲存、上傳或解壓縮任務，請先至任務頁處理"))
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/state/FileMutations.kt` (modified, +19/-5)
```diff
@@ -18,6 +18,8 @@ class FileMutations(private val repository: PikoDriveRepository, scope: Coroutin
     private val executions = AccountExecutionScopes(repository, scope)
     private val _active = MutableStateFlow<Map<Long, FileWriteCommand>>(emptyMap())
     val active = _active.asStateFlow()
+    private val _undoBlocking = MutableStateFlow<Map<Long, FileWriteCommand>>(emptyMap())
+    internal val undoBlocking = _undoBlocking.asStateFlow()
     private val _outcomes = MutableSharedFlow<FileWriteOutcome>(extraBufferCapacity = 32)
     val outcomes = _outcomes.asSharedFlow()
     private val accounts = mutableMapOf<Long, String>()
@@ -28,6 +30,7 @@ class FileMutations(private val repository: PikoDriveRepository, scope: Coroutin
         val account = repository.currentAccount ?: return null
         val access = repository.writeAccess(account) ?: return null
         accounts[id] = account
+        _undoBlocking.update { it + (id to command) }
         _active.update { it + (id to command) }
         val distinctIds = command.ids.distinct()
         val parts = distinctIds.chunked(if (command is FileWriteCommand.Star) 100 else 500)
@@ -148,10 +151,16 @@ class FileMutations(private val repository: PikoDriveRepository, scope: Coroutin
                     is FileWriteCommand.Trash -> confirmed.takeIf { it.isNotEmpty() }?.let { DriveChangeJournal.Change.Trash(it.toList(), command.title) }
                     else -> null
                 }
-                inverse?.let { access.recordChange(it); undoIds += it.id }
-                withContext(Dispatchers.Default + NonCancellable) {
-                    settleRemaining(useRecordedOutcomes = true)
+                if (settled.any { !it }) {
+                    withContext(Dispatchers.Default + NonCancellable) {
+                        settleRemaining(useRecordedOutcomes = true)
+                    }
                 }
+                // Release undo barrier before publishing the inverse so immediate Undo never self-blocks,
+                // and clear active after publishing so observers waiting on active.isEmpty() see the inverse.
+                _undoBlocking.update { it - id }
+                inverse?.let { access.recordChange(it); undoIds += it.id }
+                _active.update { it - id }
                 val completion = when {
                     failed.isEmpty() -> FileWriteCompletion.SUCCEEDED
                     confirmed.isEmpty() -> FileWriteCompletion.FAILED
@@ -164,16 +173,20 @@ class FileMutations(private val repository: PikoDriveRepository, scope: Coroutin
                     _outcomes.tryEmit(FileWriteOutcome(account, id, command.title, it))
                 }
             } finally {
-                withContext(Dispatchers.Default + NonCancellable) {
-                    settleRemaining(useRecordedOutcomes = true)
+                if (settled.any { !it }) {
+                    withContext(Dispatchers.Default + NonCancellable) {
+                        settleRemaining(useRecordedOutcomes = true)
+                    }
                 }
+                _undoBlocking.update { it - id }
                 _active.update { it - id }
             }
         }
         results[id] = job
         job.invokeOnCompletion {
             accounts -= id
             settleRemaining(useRecordedOutcomes = false)
+            _undoBlocking.update { it - id }
             _active.update { it - id }
         }
         results.entries.removeAll { it.key != id && it.value.isCompleted && results.size > 64 }
@@ -236,6 +249,7 @@ class FileMutations(private val repository: PikoDriveRepository, scope: Coroutin
     fun clear(account: String?) {
         accounts.filterValues { account == null || it == account }.keys.toList().forEach { id ->
             results[id]?.cancel()
+            _undoBlocking.update { it - id }
             _active.update { it - id }
         }
     }
```

**File**: `shared/src/desktopTest/kotlin/dev/piko/shared/smoke/SmokeFixtures.kt` (modified, +2/-2)
```diff
@@ -261,7 +261,7 @@ fun smoke(block: suspend CoroutineScope.(scope: CoroutineScope) -> Unit) {
         runBlocking(presentationDispatcher) {
             val scope = CoroutineScope(SupervisorJob() + presentationDispatcher)
             try {
-                withTimeout(30_000) { block(scope) }
+                withTimeout(60_000) { block(scope) }
             } catch (error: Throwable) {
                 val logs = kotlinx.coroutines.withTimeoutOrNull(2_000) { dev.piko.shared.log.PikoLog.export() }
                 System.err.println(logs?.lines()?.takeLast(40)?.joinToString("\n"))
@@ -273,7 +273,7 @@ fun smoke(block: suspend CoroutineScope.(scope: CoroutineScope) -> Unit) {
     }
 }
 
-suspend fun awaitUntil(description: String, timeoutMs: Long = 10_000, condition: () -> Boolean) {
+suspend fun awaitUntil(description: String, timeoutMs: Long = 30_000, condition: () -> Boolean) {
     val deadline = System.currentTimeMillis() + timeoutMs
     while (true) {
         // 无 Recomposer 的呈现状态测试也要推进全局通知，snapshotFlow 才能观察异步写入。
```

**File**: `ui/src/iosMain/kotlin/dev/piko/ui/ios/IosPictureInPictureController.kt` (modified, +16/-43)
```diff
@@ -2,33 +2,31 @@
 
 package dev.piko.ui.ios
 
-import kotlinx.cinterop.COpaquePointer
+import kotlinx.coroutines.CoroutineScope
+import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.SupervisorJob
+import kotlinx.coroutines.cancel
+import kotlinx.coroutines.delay
 import kotlinx.coroutines.flow.MutableStateFlow
 import kotlinx.coroutines.flow.StateFlow
 import kotlinx.coroutines.flow.asStateFlow
+import kotlinx.coroutines.isActive
+import kotlinx.coroutines.launch
 import platform.AVFoundation.AVPlayerLayer
 import platform.AVKit.AVPictureInPictureController
 import platform.AVKit.AVPictureInPictureControllerDelegateProtocol
-import platform.Foundation.NSKeyValueObservingOptionInitial
-import platform.Foundation.NSKeyValueObservingOptionNew
-import platform.Foundation.NSKeyValueObservingOptions
-import platform.Foundation.NSKeyValueObservingProtocol
 import platform.Foundation.NSNotificationCenter
-import platform.Foundation.addObserver
-import platform.Foundation.removeObserver
 import platform.UIKit.UIApplicationDidBecomeActiveNotification
 import platform.darwin.NSObject
-import platform.darwin.dispatch_async
-import platform.darwin.dispatch_get_main_queue
 
 /**
  * iOS 画中画控制器：直接绑定 [IosPlaybackBackend.playerLayer]，
  * 支持播放中上滑回桌面自动进入小窗，以及切回前台自动无缝收回小窗。
  *
  * 规避 iOS AVKit 常见坑点：
  * - 强持有 [delegate]，防止弱引用被提前回收；
- * - KVO 监听 `isPictureInPicturePossible` 并通过主线程蹦床，同时在策略刷新时主动重读兜底；
- * - 销毁时严格按序移除通知、移除 KVO、解除 `delegate` 并关闭自动进小窗。
+ * - 通过主线程协程轮询与策略刷新同步 `isPictureInPicturePossible`（规避 Kotlin/Native 缺少 ObjC 非正式 KVO 协议的问题，且无 KVO 移除崩溃风险）；
+ * - 销毁时严格按序移除通知、取消轮询协程、解除 `delegate` 并关闭自动进小窗。
  */
 internal class IosPictureInPictureController private constructor(
     private val pipController: AVPictureInPictureController,
@@ -45,17 +43,17 @@ internal class IosPictureInPictureController private constructor(
 
     private var disposed = false
 
-    private val possibleObserver: NSObject
+    private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
     private val foregroundObserver: platform.darwin.NSObjectProtocol
 
     init {
         pipController.delegate = delegate
         pipController.canStartPictureInPictureAutomaticallyFromInline = false
-        possibleObserver = pipController.observeKeyPathOnMain(
-            keyPath = KEY_IS_PICTURE_IN_PICTURE_POSSIBLE,
-            options = NSKeyValueObservingOptionInitial or NSKeyValueObservingOptionNew,
-        ) {
-            refreshPossible()
+        scope.launch {
+            while (isActive && !disposed) {
+                delay(500L)
+                refreshPossible()
+            }
         }
         foregroundObserver = NSNotificationCenter.defaultCenter.addObserverForName(
             name = UIApplicationDidBecomeActiveNotification,
@@ -101,15 +99,13 @@ internal class IosPictureInPictureController private constructor(
         disposed = true
         pipController.canStartPictureInPictureAutomaticallyFromInline = false
         NSNotificationCenter.defaultCenter.removeObserver(foregroundObserver)
-        pipController.removeObserver(possibleObserver, forKeyPath = KEY_IS_PICTURE_IN_PICTURE_POSSIBLE)
+        scope.cancel()
         pipController.delegate = null
         _isInPictureInPicture.value = false
         _isPictureInPicturePossible.value = false
     }
 
     companion object {
-        private const val KEY_IS_PICTURE_IN_PICTURE_POSSIBLE = "isPictureInPicturePossible"
-
         fun create(layer: AVPlayerLayer): IosPictureInPictureController? {
             if (!AVPictureInPictureController.isPictureInPictureSupported()) return null
             val native = AVPictureInPictureController(playerLayer = layer)
@@ -140,26 +136,3 @@ private class PiPDelegate(
         restoreUserInterfaceForPictureInPictureStopWithCompletionHandler(true)
     }
 }
-
-private class MainQueueKvoObserver(
-    private val onChange: () -> Unit,
-) : NSObject(), NSKeyValueObservingProtocol {
-    override fun observeValueForKeyPath(
-        keyPath: String?,
-        ofObject: Any?,
-        change: Map<Any?, *>?,
-        context: COpaquePointer?,
-    ) {
-        dispatch_async(dispatch_get_main_queue()) { onChange() }
-    }
-}
-
-private fun NSObject.observeKeyPathOnMain(
-    keyPath: String,
-    options: NSKeyValueObservingOptions = NSKeyValueObservingOptionNew,
-    onChange: () -> Unit,
-): NSObject {
-    val observer = MainQueueKvoObserver(onChange)
-    addObserver(observer, forKeyPath = keyPath, options = options, context = null)
-    return observer
-}
```

**File**: `ui/src/iosMain/kotlin/dev/piko/ui/ios/IosPlaybackBackend.kt` (modified, +7/-16)
```diff
@@ -85,7 +85,7 @@ import platform.AVFoundation.selectMediaOption
 import platform.AVFoundation.status
 import platform.AVFoundation.timeControlStatus
 import platform.AVFoundation.tracksWithMediaType
-import platform.AVFoundation.volume
+import platform.AVFoundation.*
 import platform.CoreGraphics.CGAffineTransformConcat
 import platform.CoreGraphics.CGAffineTransformIdentity
 import platform.CoreGraphics.CGAffineTransformMakeRotation
@@ -144,8 +144,7 @@ internal class IosPlaybackBackend(
     private val scope = CoroutineScope(SupervisorJob() + Dispatchers.Main.immediate)
     private val feedback = PlaybackFeedbackTracker()
 
-    override var playbackGeneration by mutableLongStateOf(0L)
-        private set
+    override val playbackGeneration: Long get() = feedback.generation
     override var positionMillis by mutableLongStateOf(0L)
         private set
     override var durationMillis by mutableLongStateOf(0L)
@@ -260,8 +259,6 @@ internal class IosPlaybackBackend(
             isBuffering = true
             pendingStartMillis = startMillis.coerceAtLeast(0L)
             positionMillis = pendingStartMillis
-            playbackGeneration += 1L
-            feedback.restarted(playbackGeneration)
             next
         }
         if (ticket < 0L) return
@@ -377,6 +374,7 @@ internal class IosPlaybackBackend(
         val seekTarget = pendingStartMillis
         pendingStartMillis = 0L
         if (seekTarget > 0L) {
+            val gen = feedback.generation
             isSeeking = true
             val cmTarget = CMTimeMake(value = seekTarget, timescale = 1_000)
             player.seekToTime(
@@ -387,13 +385,15 @@ internal class IosPlaybackBackend(
                 onMain {
                     if (released || ticket != openTicket || currentItem !== item) return@onMain
                     isSeeking = false
+                    feedback.restarted(gen)
                     syncItemMetrics()
                     if (desiredPlaying) applyPlaybackRate() else player.pause()
                     updateBufferingState()
                     _events.tryEmit(PlaybackBackendEvent.Ready)
                 }
             }
         } else {
+            feedback.restarted(feedback.generation)
             if (desiredPlaying) applyPlaybackRate() else player.pause()
             updateBufferingState()
             _events.tryEmit(PlaybackBackendEvent.Ready)
@@ -560,16 +560,7 @@ internal class IosPlaybackBackend(
         } else {
             null
         }
-        val stalled = desiredPlaying &&
-            player.timeControlStatus == AVPlayerTimeControlStatusWaitingToPlayAtSpecifiedRate &&
-            !item.isPlaybackLikelyToKeepUp()
-        feedback.record(
-            generation = playbackGeneration,
-            aheadSeconds = aheadSec,
-            pausedForCache = stalled,
-            positionMillis = positionMillis,
-            durationMillis = durationMillis,
-        )
+        feedback.sample(feedback.generation, aheadSec, currentSpeed)
     }
 
     private fun updateBufferingState() {
@@ -661,7 +652,7 @@ internal class IosPlaybackBackend(
                 return@onMain
             }
             val ticket = openTicket
-            val gen = ++playbackGeneration
+            val gen = feedback.invalidate()
             isSeeking = true
             isBuffering = true
             val cmTarget = CMTimeMake(value = clamped, timescale = 1_000)
```

**File**: `ui/src/iosMain/kotlin/dev/piko/ui/ios/IosVideoPlayerScreen.kt` (modified, +1/-0)
```diff
@@ -45,6 +45,7 @@ import dev.piko.ui.screens.player.PlayerTheme
 import dev.piko.ui.screens.player.playlistOf
 import dev.piko.ui.screens.player.rememberPlayerFileActions
 import dev.piko.ui.screens.player.rememberScrubFrameCache
+import dev.piko.ui.screens.player.siblingMedia
 import io.github.nihildigit.pikpak.FileStat
 import kotlinx.coroutines.flow.first
 import kotlinx.coroutines.launch
```

---

### Incident Patch 2: `4bd8a234` (2026-11-29)
**Commit Message**: Apply Astra review fixes and remaining concurrency/I/O hardening

Astra review fixes:
- PikoSqlitePool: pin statements before LRU eviction and re-evict on cursor close, serialize native slot access via accessLock, reclaim calling thread standaloneCursors before closing wait to prevent concurrent-close deadlock, order openingReaders decrement after late reader closeAll and closed=true after releaseLeaseOnce.
- DriveTreeIndex & SqliteTreeStore: couple published State.storageSequence with db.readTransaction snapshot verification (withReadState + readAtSequence), track shared-content duration updates across candidate pages, retain candidate baseline until commit succeeds with keyset-paginated content reconciliation, fix both-ancestry visited tracking in rebuildAggregates, and bind sortContext to captured state.sortProjection.
- DownloadTaskExecutor: capture paused job handles inside attemptLock before cancelling.
- DriveWorkspace & WorkspaceViewModel: add bindActivatedAccount to avoid duplicate repository.enterAccount and run workspace binding on Main after repoJob.join().

Remaining adversarial audit fixes:
- WorkspaceAccountActivator: track shouldActivate separately so synchronous/de

**File**: `desktopApp/src/desktopMain/kotlin/dev/piko/desktop/MacOs.kt` (modified, +35/-6)
```diff
@@ -19,6 +19,8 @@ import java.lang.invoke.MethodHandle
 import java.lang.invoke.VarHandle
 import java.util.concurrent.Executors
 import java.util.concurrent.TimeUnit
+import java.util.concurrent.atomic.AtomicBoolean
+import java.util.concurrent.atomic.AtomicInteger
 import javax.swing.RootPaneContainer
 
 internal val isMacOs: Boolean = System.getProperty("os.name").startsWith("Mac")
@@ -117,10 +119,16 @@ internal object MacOs {
         else -> throw IOException("APFS clonefile failed (errno=$rc)")
     }
 
-    // Dock 进度通过 AWT Taskbar 同步派发至 AppKit 主线程，放到后台单线程执行以防阻塞或死锁 Swing EDT。
+    private const val DOCK_UNSET = Int.MIN_VALUE
+
+    // Dock 进度通过 AWT Taskbar 同步派发至 AppKit 主线程，放到后台单线程合并最新进度执行以防队列堆积或阻塞 Swing EDT。
     private val dockProgressExecutor = Executors.newSingleThreadExecutor { runnable ->
         Thread(runnable, "Piko-MacDock").apply { isDaemon = true }
     }
+    private val pendingDockPercent = AtomicInteger(DOCK_UNSET)
+    private val dockUpdateScheduled = AtomicBoolean(false)
+    @Volatile
+    private var lastAppliedDockPercent = DOCK_UNSET
 
     private val capturedStateLayout: StructLayout by lazy { Linker.Option.captureStateLayout() }
     private val errnoHandle: VarHandle by lazy {
@@ -167,12 +175,33 @@ internal object MacOs {
     /** Dock 图标上的进度条。[percent] 为 null 时隐藏；Dock 没有不确定进度的样式。 */
     fun setDockProgress(percent: Int?) {
         if (!isMacOs) return
+        val target = percent?.coerceIn(0, 100) ?: -1
+        pendingDockPercent.set(target)
+        scheduleDockDrain()
+    }
+
+    private fun scheduleDockDrain() {
+        if (!dockUpdateScheduled.compareAndSet(false, true)) return
         dockProgressExecutor.execute {
-            runCatching {
-                if (!Taskbar.isTaskbarSupported()) return@execute
-                val taskbar = Taskbar.getTaskbar()
-                if (!taskbar.isSupported(Taskbar.Feature.PROGRESS_VALUE)) return@execute
-                taskbar.setProgressValue(percent ?: -1)
+            try {
+                while (true) {
+                    val next = pendingDockPercent.getAndSet(DOCK_UNSET)
+                    if (next == DOCK_UNSET) break
+                    if (next == lastAppliedDockPercent) continue
+                    lastAppliedDockPercent = next
+                    runCatching {
+                        if (!Taskbar.isTaskbarSupported()) return@runCatching
+                        val taskbar = Taskbar.getTaskbar()
+                        if (!taskbar.isSupported(Taskbar.Feature.PROGRESS_VALUE)) return@runCatching
+                        taskbar.setProgressValue(next)
+                    }
+                }
+            } finally {
+                dockUpdateScheduled.set(false)
+                val raced = pendingDockPercent.get()
+                if (raced != DOCK_UNSET && raced != lastAppliedDockPercent) {
+                    scheduleDockDrain()
+                }
             }
         }
     }
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/data/DriveTreeIndex.kt` (modified, +29/-11)
```diff
@@ -1,6 +1,7 @@
 package dev.piko.shared.data
 
 import dev.piko.shared.log.PikoLog
+import dev.piko.shared.util.PikoThreadLocal
 import dev.piko.shared.util.PikoLock
 import dev.piko.shared.util.withPikoLock
 import dev.piko.data.repository.NaturalOrder
@@ -177,6 +178,7 @@ internal class DriveTreeIndex(
         val lastUsageBytes: Long? = null,
         val complete: Boolean = false,
         val revision: Long = 0L,
+        val storageSequence: Long = 0L,
         val contentMetadata: Map<ContentKey, ContentMetadata> = emptyMap(),
         val entryMetadata: Map<String, EntryMetadata> = emptyMap(),
         /** SQLite mode publishes only immutable folder projections, including their captured aggregates. */
@@ -440,7 +442,7 @@ internal class DriveTreeIndex(
         }
         disk?.let { store ->
             return if (closed) SortContext(state.value.revision, emptyMap(), emptyMap(), emptyMap(), emptyMap())
-            else store.sortContext(state.value, files = files, order = order)
+            else withReadState { store.sortContext(it, files = files, order = order) }
         }
         return withPikoLock(lock) { sortContextOf(state.value) }
     }
@@ -449,8 +451,27 @@ internal class DriveTreeIndex(
     fun fastSortContext(): SortContext = flow.value.sortProjection ?: sortContextOf(flow.value)
 
     /** A non-suspending scope for compound reads. Published State itself contains immutable folder projections. */
-    fun <T> withReadState(block: (State) -> T): T =
-        if (disk != null) block(state.value) else withPikoLock(lock) { block(state.value) }
+    private val readState = PikoThreadLocal<State>()
+
+    fun <T> withReadState(block: (State) -> T): T {
+        readState.get()?.let { return block(it) }
+        val store = disk ?: return withPikoLock(lock) { block(state.value) }
+        fun read(captured: State): SqliteTreeStore.SnapshotResult<T>? =
+            store.readAtSequence(captured.storageSequence) {
+                readState.set(captured)
+                try { block(captured) } finally { readState.set(null) }
+            }
+        repeat(3) {
+            val captured = state.value
+            if (closed) return block(captured)
+            read(captured)?.let { return it.value }
+        }
+        // 写入已提交但内存投影尚未发布时，等待发布完成再获取一致快照。
+        return withPikoLock(lock) {
+            if (closed) block(state.value)
+            else checkNotNull(read(state.value)) { "Tree projection does not match its database sequence" }.value
+        }
+    }
 
     fun sortContext(): SortContext = sortContextOf(flow.value)
 
@@ -468,7 +489,7 @@ internal class DriveTreeIndex(
         withContext(Dispatchers.Default) {
             disk?.let { store ->
                 if (closed) SortContext(captured.revision, emptyMap(), emptyMap(), emptyMap(), emptyMap())
-                else store.sortContext(captured, folderId)
+                else withReadState { store.sortContext(it, folderId) }
             } ?: withPikoLock(lock) { sortContextOf(captured) }
         }
     }
@@ -1325,7 +1346,7 @@ internal class DriveTreeIndex(
      * 若 [rootId] 子树在本地树中已完整且无脏目录，直接内存 $O(K)$ 汇总真实文件数与总字节数；否则返回 null 交由网络遍历兜底。
      */
     fun folderUsage(rootId: String): FolderUsage? {
-        disk?.let { return if (closed) null else it.folderUsage(rootId, state.value) }
+        disk?.let { return if (closed) null else withReadState { captured -> it.folderUsage(rootId, captured) } }
         val current = flow.value
         if (!current.complete && rootId !in current.listedFolders) return null
         if (rootId in current.dirtyFolders) return null
@@ -1368,8 +1389,7 @@ internal class DriveTreeIndex(
         val preparedQuery = prepareCjkQuery(query)
         disk?.let { store ->
             if (closed) return emptyList()
-            repeat(3) { attempt ->
-                val before = state.value
+            return withReadState { before ->
                 val entries = before.entries
                 val nodes = folderIndex.flow.value.nodes
                 val hits = ArrayList<Pair<Int, SearchHit>>()
@@ -1378,15 +1398,13 @@ internal class DriveTreeIndex(
                         resolveBreadcrumb(file, parentId, entries, nodes)?.let { hits += score to SearchHit(transformFile(file), it) }
                     }
                 }
-                if (state.value.revision == before.revision || attempt == 2) {
-                    hits.sortWith { a, b ->
+                hits.sortWith { a, b ->
                         val byScore = b.first.compareTo(a.first)
                         if (byScore != 0) byScore else if (a.second.file.isFolder != b.second.file.isFolder) {
                             if (a.second.file.isFolder) -1 else 1
                         } else NaturalOrder.compare(a.second.file.name, b.second.file.name)
                     }
-                    return hits.map { it.second }
-                }
+                hits.map { it.second }
             }
         }
         val currentEnt
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/data/PikoSqlitePool.kt` (modified, +79/-38)
```diff
@@ -10,6 +10,7 @@ import dev.piko.shared.util.PikoConditionLock
 import dev.piko.shared.util.PikoLock
 import dev.piko.shared.util.PikoThreadLocal
 import dev.piko.shared.util.withConditionLock
+import dev.piko.shared.util.withPikoLock
 
 internal data class PikoSqlitePoolConfig(
     val readerCount: Int,
@@ -53,7 +54,7 @@ internal object SharedBundledSqliteDriver {
  * - 显式线程局部会话状态维护单向锁序：活跃写事务内嵌套 `read`/`query` 复用写连接，
  *   活跃读槽位内嵌套 `read`/`query` 复用同一读槽位，读会话内发起写操作或事务内关闭库立即抛错。
  * - 全部 `wal_checkpoint` 操作严格在唯一写连接的 `writerLock` 内串行执行，并始终保持
- *   `wal_autocheckpoint` 开启以防止并发长读下 WAL 无界膨胀。
+ *   `wal_autocheckpoint` 开启；长读快照仍会阻止 WAL 回收，调用方应及时结束读取。
  */
 internal class PikoSqlitePool private constructor(
     private val path: String,
@@ -99,7 +100,7 @@ internal class PikoSqlitePool private constructor(
         threadSession.get() ?: ThreadSession().also { threadSession.set(it) }
 
     private fun cleanupSessionIfEmpty(session: ThreadSession) {
-        if (session.isEmpty()) threadSession.set(null)
+        if (currentSessionOrNull() === session && withConditionLock(poolLock) { session.isEmpty() }) threadSession.set(null)
     }
 
     private fun isClosingOrClosed(): Boolean = withConditionLock(poolLock) { closing || closed }
@@ -315,7 +316,7 @@ internal class PikoSqlitePool private constructor(
         }
         val activeSession = session ?: currentSession()
         val wrapped = StandaloneReaderCursor(leased, rawCursor, activeSession)
-        activeSession.standaloneCursors.add(wrapped)
+        withConditionLock(poolLock) { activeSession.standaloneCursors.add(wrapped) }
         return wrapped
     }
 
@@ -398,20 +399,26 @@ internal class PikoSqlitePool private constructor(
 
         var shouldCloseOpened = false
         val leased = withConditionLock(poolLock) {
-            openingReaders--
             if (closing || closed) {
                 shouldCloseOpened = true
-                poolLock.signalAll()
                 null
             } else {
+                openingReaders--
                 createdReaders++
                 allReaders.add(opened)
                 activeReaderLeases++
                 opened
             }
         }
         if (shouldCloseOpened) {
-            runCatching { opened.slot.closeAll() }
+            try {
+                opened.slot.closeAll()
+            } finally {
+                withConditionLock(poolLock) {
+                    openingReaders--
+                    poolLock.signalAll()
+                }
+            }
         }
         return leased
     }
@@ -452,6 +459,9 @@ internal class PikoSqlitePool private constructor(
             check(session.readDepth == 0) { "Cannot close a tree database from inside an active read session" }
         }
 
+        // 先归还本线程游标，再等待其他关闭者，避免关闭者等待我们持有的租约。
+        withConditionLock(poolLock) { session?.standaloneCursors?.toList().orEmpty() }.forEach { it.close() }
+
         val becameCloser = withConditionLock(poolLock) {
             if (closed) return
             if (closing) {
@@ -470,18 +480,6 @@ internal class PikoSqlitePool private constructor(
             if (prev == null) failure = error else prev.addSuppressed(error)
         }
 
-        // Reclaim any standalone cursors left open on the calling thread before draining other threads' leases.
-        if (session != null && session.standaloneCursors.isNotEmpty()) {
-            session.standaloneCursors.toList().forEach { cursor ->
-                try {
-                    cursor.close()
-                } catch (error: Throwable) {
-                    record(error)
-                }
-            }
-            cleanupSessionIfEmpty(session)
-        }
-
         try {
             val readersToClose = withConditionLock(poolLock) {
                 while (activeReaderLeases > 0 || openingReaders > 0) {
@@ -515,21 +513,18 @@ internal class PikoSqlitePool private constructor(
                     record(error)
                 }
             } finally {
-                withConditionLock(poolLock) {
-                    closed = true
-                    poolLock.signalAll()
-                }
                 writerLock.unlock()
             }
         } finally {
-            withConditionLock(poolLock) {
-                closed = true
-                poolLock.signalAll()
-            }
             try {
                 releaseLeaseOnce()
             } catch (error: Throwable) {
                 record(error)
+            } finally {
+                withConditionLock(poolLock) {
+                    closed = true
+                    poolLock.signalAll()
+                }
             }
         }
 
@@ -541,18 +536,19 @@ internal class PikoSqlitePool private constructor(
         private val delegate: PikoTreeCursor,
         private val ownerSession: ThreadSession,
     ) : PikoTreeCursor {
+        private val cursorLock = PikoLock()
         private var cursorClosed = false
 
-        override fun next(): Boolean = if (cursorClosed)
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/data/SqliteTreeStore.kt` (modified, +44/-43)
```diff
@@ -449,9 +449,11 @@ internal class SqliteTreeStore(
                 }
             }
             if (matchedFiles.isNotEmpty()) {
-                val resolved = filesByIds(matchedFiles.map { it.first })
-                for ((id, score) in matchedFiles) {
-                    resolved[id]?.let { consume(score, it) }
+                for (batch in matchedFiles.chunked(256)) {
+                    val resolved = filesByIds(batch.map { it.first })
+                    for ((id, score) in batch) {
+                        resolved[id]?.let { consume(score, it) }
+                    }
                 }
             }
         }
@@ -656,6 +658,13 @@ internal class SqliteTreeStore(
         return stats
     }
 
+    data class SnapshotResult<T>(val value: T)
+
+    fun <T> readAtSequence(expected: Long, block: () -> T): SnapshotResult<T>? = db.readTransaction {
+        if ((meta("sequence")?.toLongOrNull() ?: 0L) != expected) null
+        else SnapshotResult(block())
+    }
+
     fun projection(): DriveTreeIndex.State {
         if (closed) return DriveTreeIndex.State(revision = revision)
         val (folderProj, coverage, manifestRows, stats, lastUsage, isComplete) = db.readTransaction {
@@ -688,6 +697,7 @@ internal class SqliteTreeStore(
             lastUsageBytes = lastUsage,
             complete = isComplete,
             revision = revision,
+            storageSequence = sequence,
             sortProjection = SortContext(revision, stats, folderProj.created, folderProj.modified, emptyMap()),
         )
     }
@@ -1067,9 +1077,11 @@ internal class SqliteTreeStore(
         } else if (candidates.isNotEmpty()) {
             candidateContentCache.remove(key)
         }
-        if (updateLiveDuration && previous?.durationMillis != metadata.durationMillis) {
-            rows("SELECT DISTINCT parent FROM tree_nodes WHERE generation=0 AND gcid IS NOT NULL AND gcid=? AND bytes=?", listOf(key.gcid, key.sizeBytes)) { touchedFolders += it.string(0)!! }
-            db.execute("UPDATE tree_nodes SET duration=? WHERE generation=0 AND gcid IS NOT NULL AND gcid=? AND bytes=?", listOf(metadata.durationMillis, key.gcid, key.sizeBytes))
+        if (previous?.durationMillis != metadata.durationMillis) {
+            if (updateLiveDuration) {
+                rows("SELECT DISTINCT parent FROM tree_nodes WHERE generation=0 AND gcid IS NOT NULL AND gcid=? AND bytes=?", listOf(key.gcid, key.sizeBytes)) { touchedFolders += it.string(0)!! }
+                db.execute("UPDATE tree_nodes SET duration=? WHERE generation=0 AND gcid IS NOT NULL AND gcid=? AND bytes=?", listOf(metadata.durationMillis, key.gcid, key.sizeBytes))
+            }
             if (candidates.isNotEmpty() || meta("candidate_resume_gen") != null) {
                 candidateContentCache.remove(key)
                 candidateContentExhaustive = false
@@ -1078,6 +1090,7 @@ internal class SqliteTreeStore(
             }
         }
     }
+
     fun observeContent(key: ContentKey, value: ContentMetadata) {
         if (closed) return
         val normalized = ContentKey.of(key.gcid, key.sizeBytes) ?: return
@@ -1627,7 +1640,7 @@ internal class SqliteTreeStore(
 
     fun commitCandidate(generation: Long, usage: Long?, syncedAt: Long, syncCursor: String? = null): Set<String> {
         if (closed) return emptySet()
-        val baseline = candidates.remove(generation) ?: return emptySet()
+        val baseline = candidates[generation] ?: return emptySet()
         val changed = HashSet<String>()
         mutate {
             // Phase 1: Complete reconciliation inside WITHOUT ROWID tree_staging_nodes.
@@ -1700,40 +1713,25 @@ internal class SqliteTreeStore(
             // Reconcile staged durations against authoritative tree_content so durations probed mid-sync are preserved.
             val needsContentReconcile = dirtyCandidateContentKeys.isNotEmpty() || meta("candidate_content_dirty") == "1"
             if (needsContentReconcile) {
-                if (dirtyCandidateContentKeys.isNotEmpty()) {
-                    val authoritative = contentBatch(dirtyCandidateContentKeys)
-                    val updates = ArrayList<Pair<String, Long?>>()
-                    rows("SELECT id,gcid,bytes,duration FROM tree_staging_nodes WHERE generation=? AND gcid IS NOT NULL", listOf(generation)) { c ->
-                        val gcid = c.string(1) ?: return@rows
-                        val key = ContentKey.of(gcid, c.long(2) ?: 0L) ?: return@rows
-                        if (key !in dirtyCandidateContentKeys) return@rows
-                        val authDuration = authoritative[key]?.durationMillis
-                        if (authDuration != c.long(3)) {
-                            updates += c.string(0)!! to authDuration
-                        }
-                    }
-                    for ((id, authDuration) in updates) {
-                        db.execute("UPDATE tree_staging_nodes SET duration=? WHERE generation=? AND id=?", listOf(authDuration, g
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/download/DownloadTaskExecutor.kt` (modified, +9/-5)
```diff
@@ -385,6 +385,7 @@ internal class DownloadTaskExecutor(
         val ids = store.batchTaskIds(batchId)
         val batch = ids.firstNotNullOfOrNull { store.tasks.value[it]?.batch }
         var pausedCount = 0
+        var pausedJobs = emptyList<Job>()
         store.clearInterruptedTasks(ids.toSet())
         withPikoLock(attemptLock) {
             store.updateTasks { tasks ->
@@ -403,8 +404,9 @@ internal class DownloadTaskExecutor(
                         }
                 }
             }
+            pausedJobs = ids.mapNotNull { jobs.value[it] }
         }
-        ids.forEach { id -> jobs.value[id]?.cancel() }
+        pausedJobs.forEach { it.cancel() }
         if (log && pausedCount > 0) {
             PikoLog.i(DOWNLOAD_LOG_TAG, "Paused download batch: batch=$batchId, ${logFolder(batch?.sourceFolderId)}, paused=$pausedCount")
         }
@@ -466,7 +468,7 @@ internal class DownloadTaskExecutor(
             }
             PikoLog.d(DOWNLOAD_LOG_TAG, "Paused download: task=${logDownloadTask(taskId)}, ${logFile(current.fileId, current.fileName)}, $progressDetail")
         }
-        withPikoLock(attemptLock) {
+        val pausedJob = withPikoLock(attemptLock) {
             store.updateTask(taskId) {
                 if (it.status == DownloadStatus.PENDING || it.status == DownloadStatus.DOWNLOADING) {
                     activeAttempts[taskId] = ++nextAttemptId
@@ -480,15 +482,16 @@ internal class DownloadTaskExecutor(
                     it
                 }
             }
+            jobs.value[taskId]
         }
-        jobs.value[taskId]?.cancel()
+        pausedJob?.cancel()
         pumpQueue()
     }
 
     fun pauseAll() {
         store.clearAllInterruptedTasks()
         val ids = ArrayList<String>()
-        withPikoLock(attemptLock) {
+        val pausedJobs = withPikoLock(attemptLock) {
             store.updateTasks { tasks ->
                 ids.clear()
                 tasks + tasks.values.mapNotNull { task ->
@@ -506,9 +509,10 @@ internal class DownloadTaskExecutor(
                     }
                 }
             }
+            ids.mapNotNull { jobs.value[it] }
         }
         if (ids.isNotEmpty()) PikoLog.i(DOWNLOAD_LOG_TAG, "Paused all active downloads: count=${ids.size}")
-        ids.forEach { jobs.value[it]?.cancel() }
+        pausedJobs.forEach { it.cancel() }
         pumpQueue()
     }
 
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/media/cache/PikoFileCachePool.kt` (modified, +178/-89)
```diff
@@ -93,6 +93,7 @@ class PikoFileCachePool internal constructor(
     private val entries = mutableMapOf<String, Entry>()
     private val diskReaders = mutableMapOf<String, DiskReader>()
     private val closing = mutableMapOf<String, ClosingGate>()
+    private val deletingPaths = mutableMapOf<String, CompletableDeferred<Unit>>()
     private var poolClosed = false
     private val paths = MutableStateFlow<Map<String, String>>(emptyMap())
     private val owners = mutableMapOf<String, MutableSet<String>>()
@@ -120,24 +121,29 @@ class PikoFileCachePool internal constructor(
     )
 
     private fun activePathsLocked(): Set<String> {
-        if (entries.isEmpty() && diskReaders.isEmpty() && closing.isEmpty()) return emptySet()
-        val out = HashSet<String>(entries.size + diskReaders.size + closing.size)
+        if (entries.isEmpty() && diskReaders.isEmpty() && closing.isEmpty() && deletingPaths.isEmpty()) return emptySet()
+        val out = HashSet<String>(entries.size + diskReaders.size + closing.size + deletingPaths.size)
         for (e in entries.values) out += e.store.path
         for (r in diskReaders.values) out += r.path
         for (g in closing.values) out += g.path
+        out.addAll(deletingPaths.keys)
         return out
     }
 
     private suspend inline fun <T> withKeyGate(
         key: String,
+        path: String? = null,
         waitForDiskReader: Boolean = false,
         crossinline block: suspend () -> T,
     ): T {
         while (true) {
             val step: GateStep<T> = lock.withLock {
                 val activeClosing = closing[key]
+                val activeDeleting = if (path != null) deletingPaths[path] else null
                 if (activeClosing != null) {
                     GateStep.Wait(activeClosing.done)
+                } else if (activeDeleting != null) {
+                    GateStep.Wait(activeDeleting)
                 } else if (waitForDiskReader) {
                     val activeReader = diskReaders[key]
                     if (activeReader != null) {
@@ -173,6 +179,18 @@ class PikoFileCachePool internal constructor(
         }
     }
 
+    private suspend fun releasePathGates(gates: Map<String, CompletableDeferred<Unit>>) {
+        if (gates.isEmpty()) return
+        withContext(NonCancellable) {
+            lock.withLock {
+                for ((path, gate) in gates) {
+                    if (deletingPaths[path] === gate) deletingPaths.remove(path)
+                }
+            }
+            for (gate in gates.values) gate.complete(Unit)
+        }
+    }
+
     init {
         scope.coroutineContext[Job]?.invokeOnCompletion {
             cleanupScope.launch { close() }
@@ -225,7 +243,9 @@ class PikoFileCachePool internal constructor(
                     }
                 }
                 while (true) {
-                    val pendingGates = lock.withLock { closing.values.map { it.done } }
+                    val pendingGates = lock.withLock {
+                        closing.values.map { it.done } + deletingPaths.values.toList()
+                    }
                     if (pendingGates.isEmpty()) break
                     for (done in pendingGates) {
                         done.await()
@@ -242,7 +262,7 @@ class PikoFileCachePool internal constructor(
     suspend fun remember(account: String, gcid: String, size: Long, owner: String, mediaId: String? = null) {
         val key = identity(account, gcid, size, mediaId)
         val path = pathOf(key)
-        withKeyGate(key) {
+        withKeyGate(key, path = path) {
             paths.update { it + (key to path) }
             owners.getOrPut(key) { mutableSetOf() }.add(owner)
             entries[key]?.let {
@@ -300,14 +320,15 @@ class PikoFileCachePool internal constructor(
         qualityLabel: String = "",
     ): Lease {
         val key = identity(client.account, gcid, streamSize, mediaId)
-        return withKeyGate(key, waitForDiskReader = true) {
+        val resolvedPath = pathOf(key)
+        return withKeyGate(key, path = resolvedPath, waitForDiskReader = true) {
             if (poolClosed) throw CancellationException("File cache pool is closed")
             val old = entries[key]
             // 换号后的旧客户端不能用于新请求；旧读者会随账号切换结束。
             if (old != null && old.client !== client) {
                 check(old.references == 0) { tr("正在切换账号，请稍后重试", "Switching account. Try again shortly", "アカウントを切り替え中です。しばらくしてから再試行してください", "계정을 전환 중입니다. 잠시 후 다시 시도해 주세요", "正在切換帳號，請稍後重試") }
             }
-            val path = old?.store?.path ?: pathOf(key)
+            val path = old?.store?.path ?: resolvedPath
             val alreadyPlaybackMarked = if (old != null) old.playbackCached else hasPlaybackMarker(path)
             val willRetain = retained || key in paths.value || owners[key]?.isNotEmpty() == true
             val willPlaybackCache = retainForPlayback || alreadyPlaybackMarked
@@ -377,8 +398,9 @@ class PikoFileCachePool internal constructor(
 
     suspend fun 
```

**File**: `shared/src/commonMain/kotlin/dev/piko/shared/presentation/DriveWorkspace.kt` (modified, +5/-0)
```diff
@@ -484,6 +484,11 @@ class DriveWorkspace(
      */
     fun enterAccount(account: String?) {
         repository.enterAccount(account)
+        bindActivatedAccount(account)
+    }
+
+    /** 绑定已完成仓库激活的账号，避免工作区回调再次发起账号切换。 */
+    fun bindActivatedAccount(account: String?) {
         pinnedTabs.switchAccount(account)
         while (true) {
             val previous = navigationAccount.value
```

**File**: `shared/src/desktopTest/kotlin/dev/piko/shared/data/PikoTreeDatabaseFactoryTest.kt` (modified, +54/-0)
```diff
@@ -16,6 +16,60 @@ import kotlin.test.assertNull
 import kotlin.test.assertTrue
 
 class PikoTreeDatabaseFactoryTest {
+    @Test
+    fun allPinnedStatementsCanTemporarilyExceedCacheCapacity() {
+        val directory = Files.createTempDirectory("piko-all-pinned").toFile()
+        try {
+            PikoSqlitePool.open(
+                directory.resolve("test.db").path,
+                PikoSqlitePoolConfig(1, 8192, tempStore = "MEMORY", statementCacheSize = 1),
+                releaseLease = {},
+            ).use { db ->
+                db.read {
+                    db.query("SELECT 1").use { first ->
+                        db.query("SELECT 2").use { second ->
+                            assertTrue(first.next())
+                            assertEquals(1L, first.long(0))
+                            assertTrue(second.next())
+                            assertEquals(2L, second.long(0))
+                        }
+                    }
+                    assertEquals("3", db.scalarString("SELECT 3"))
+                }
+            }
+        } finally {
+            directory.deleteRecursively()
+        }
+    }
+
+    @Test
+    fun cursorOwnerCanJoinConcurrentCloseWithoutDeadlock() = withFactory { factory ->
+        val db = factory.open("concurrent-close")
+        val executor = Executors.newFixedThreadPool(2)
+        val cursorReady = CountDownLatch(1)
+        val allowOwnerClose = CountDownLatch(1)
+        try {
+            val owner = executor.submit {
+                db.query("SELECT 1").use {
+                    cursorReady.countDown()
+                    check(allowOwnerClose.await(5, TimeUnit.SECONDS))
+                    db.close()
+                    assertFalse(it.next())
+                }
+            }
+            assertTrue(cursorReady.await(5, TimeUnit.SECONDS))
+            val closer = executor.submit { db.close() }
+            assertFailsWith<TimeoutException> { closer.get(100, TimeUnit.MILLISECONDS) }
+            allowOwnerClose.countDown()
+            owner.get(5, TimeUnit.SECONDS)
+            closer.get(5, TimeUnit.SECONDS)
+        } finally {
+            allowOwnerClose.countDown()
+            executor.shutdownNow()
+            db.close()
+        }
+    }
+
     private fun withFactory(block: (DesktopPikoTreeDatabaseFactory) -> Unit) {
         val directory = Files.createTempDirectory("piko-tree-test").toFile()
         try { block(DesktopPikoTreeDatabaseFactory(directory)) } finally { directory.deleteRecursively() }
```

---

### Incident Patch 3: `088aa39d` (2026-11-29)
**Commit Message**: fix(transfers,image): prevent OOM when decoding local videos or oversized files in Coil (#67)

- Restrict LocalTransferRow and TransferItemComponents (Upload) local thumbnail fallback to supported raster image extensions via shared hasLocalImageThumbnailExtension (String.isPreviewableImage), keeping remote thumbnailLink and video play overlay/icons intact.
- Add commonMain LocalImageGuardInterceptor (64 MiB limit, playable media extension rejection, regular-file metadata check, and 16-byte media container magic-header probe on Dispatchers.IO) wired into both DesktopImageLoader and IosImageLoader so SkiaImageDecoder never loads multi-GB local files into a single ByteArray.
- Add regression tests in LocalTransferThumbnailTest (:ui-transfers) and DesktopImageLoaderGuardTest (:desktopApp).

**File**: `desktopApp/src/desktopMain/kotlin/dev/piko/desktop/DesktopImageLoader.kt` (modified, +25/-1)
```diff
@@ -8,6 +8,11 @@ import coil3.network.okhttp.OkHttpNetworkFetcherFactory
 import dev.piko.shared.PikoHome
 import dev.piko.shared.memory.PikoMemoryGovernor
 import dev.piko.shared.memory.cacheBudget
+import dev.piko.ui.image.LocalImageGuardInterceptor
+import dev.piko.ui.image.MAX_LOCAL_IMAGE_BYTES
+import java.io.File
+import java.net.URI
+import java.nio.file.Path as NioPath
 import java.util.concurrent.TimeUnit
 import kotlinx.coroutines.CoroutineScope
 import kotlinx.coroutines.Dispatchers
@@ -22,9 +27,27 @@ private const val DESKTOP_IMAGE_DISK_CACHE_BYTES = 512L * 1024L * 1024L
 private const val DESKTOP_IMAGE_MIN_MEMORY_BYTES = 32L * 1024L * 1024L
 private const val DESKTOP_IMAGE_MAX_MEMORY_BYTES = 96L * 1024L * 1024L
 
+internal fun createDesktopLocalImageGuardInterceptor(
+    maxBytes: Long = MAX_LOCAL_IMAGE_BYTES,
+): LocalImageGuardInterceptor = LocalImageGuardInterceptor(
+    maxBytes = maxBytes,
+    platformLocalPath = { data ->
+        when (data) {
+            is File -> data.toOkioPath()
+            is NioPath -> data.toOkioPath()
+            is URI -> if (data.scheme.equals("file", ignoreCase = true)) {
+                runCatching { File(data).toOkioPath() }.getOrNull()
+            } else {
+                null
+            }
+            else -> null
+        }
+    },
+)
+
 /**
  * Coil 在桌面端默认把磁盘缓存放在系统临时目录的 `coil3_disk_cache`：缩略图是网盘里的私人内容，那里不随数据根目录走，
- * 便携版会留在宿主机上，卸载也不清。改放进数据根目录的 `cache/images`，并显式设定 256 MiB 磁盘上限，避免低磁盘余量时
+ * 便携版会留在宿主机上，卸载也不清。改放进数据根目录的 `cache/images`，并显式设定磁盘上限，避免低磁盘余量时
  * 被 Coil 默认比例缩得过小，使海报墙与列表缩略图跨重启稳定复用。
  * 显式调高 OkHttp 单主机并发上限（默认仅 5），避免高 RTT 线路下瀑布流与海报墙几十张同域缩略图串行排队。
  */
@@ -57,6 +80,7 @@ fun installImageLoader() {
         ImageLoader.Builder(context)
             .memoryCache { memoryCache }
             .components {
+                add(createDesktopLocalImageGuardInterceptor())
                 add(OkHttpNetworkFetcherFactory(callFactory = { okHttpClient }))
             }
             .diskCache {
```

**File**: `desktopApp/src/desktopTest/kotlin/dev/piko/desktop/DesktopImageLoaderGuardTest.kt` (added, +100/-0)
```diff
@@ -0,0 +1,100 @@
+package dev.piko.desktop
+
+import coil3.ImageLoader
+import coil3.PlatformContext
+import coil3.request.ErrorResult
+import coil3.request.ImageRequest
+import coil3.request.SuccessResult
+import dev.piko.ui.image.hasMediaContainerMagic
+import java.io.File
+import java.io.RandomAccessFile
+import java.nio.file.Files
+import java.util.Base64
+import kotlin.test.Test
+import kotlin.test.assertFalse
+import kotlin.test.assertIs
+import kotlin.test.assertTrue
+import kotlinx.coroutines.runBlocking
+import okio.Path.Companion.toOkioPath
+
+class DesktopImageLoaderGuardTest {
+    // Valid 1x1 transparent PNG
+    private val oneByOnePngBytes: ByteArray = Base64.getDecoder().decode(
+        "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mP8z8BQDwAEhQGAhKmMIQAAAABJRU5ErkJggg==",
+    )
+
+    private fun testImageLoader(): ImageLoader =
+        ImageLoader.Builder(PlatformContext.INSTANCE)
+            .components { add(createDesktopLocalImageGuardInterceptor()) }
+            .build()
+
+    @Test
+    fun rejectsLocalMediaFilesAndOversizedSparseFilesWithoutReadingIntoHeapWhileAllowingValidPng(): Unit = runBlocking {
+        val dir = Files.createTempDirectory("piko-coil-guard").toFile()
+        val loader = testImageLoader()
+        try {
+            // (a) Local .mp4 file passed via File, Path, okio.Path, file: URI, and raw path string
+            val mp4File = File(dir, "sample.mp4").apply {
+                writeBytes(byteArrayOf(0x00, 0x00, 0x00, 0x18, 'f'.code.toByte(), 't'.code.toByte(), 'y'.code.toByte(), 'p'.code.toByte(), 'i'.code.toByte(), 's'.code.toByte(), 'o'.code.toByte(), 'm'.code.toByte()))
+            }
+            for (model in listOf<Any>(
+                mp4File,
+                mp4File.toPath(),
+                mp4File.toOkioPath(),
+                mp4File.toURI(),
+                mp4File.toURI().toString(),
+                mp4File.absolutePath,
+            )) {
+                val result = loader.execute(ImageRequest.Builder(PlatformContext.INSTANCE).data(model).build())
+                assertIs<ErrorResult>(result, "Expected ErrorResult for local .mp4 model ${model::class.simpleName}")
+            }
+
+            // (b) Sparse file > 64 MiB (128 MiB) disguised with .png extension: must fail immediately via metadata check
+            val hugeFile = File(dir, "huge-128m.png")
+            RandomAccessFile(hugeFile, "rw").use { raf ->
+                raf.setLength(128L * 1024L * 1024L)
+            }
+            val hugeResult = loader.execute(ImageRequest.Builder(PlatformContext.INSTANCE).data(hugeFile).build())
+            assertIs<ErrorResult>(hugeResult, "Expected ErrorResult for >64 MiB local file")
+            assertTrue(
+                hugeResult.throwable.message?.contains("exceeds maximum size") == true,
+                "Unexpected error for oversized file: ${hugeResult.throwable}",
+            )
+
+            // (c) Misnamed .png containing MP4 ftyp header or MKV EBML header: blocked by magic probe
+            val disguisedMp4 = File(dir, "disguised.png").apply {
+                writeBytes(byteArrayOf(0x00, 0x00, 0x00, 0x18, 'f'.code.toByte(), 't'.code.toByte(), 'y'.code.toByte(), 'p'.code.toByte(), 'm'.code.toByte(), 'p'.code.toByte(), '4'.code.toByte(), '2'.code.toByte()))
+            }
+            val disguisedResult = loader.execute(ImageRequest.Builder(PlatformContext.INSTANCE).data(disguisedMp4).build())
+            assertIs<ErrorResult>(disguisedResult, "Expected ErrorResult for disguised MP4 container")
+
+            // (d) Valid small .png decodes cleanly into SuccessResult
+            val validPng = File(dir, "valid.png").apply { writeBytes(oneByOnePngBytes) }
+            val success = loader.execute(ImageRequest.Builder(PlatformContext.INSTANCE).data(validPng).build())
+            assertIs<SuccessResult>(success, "Expected valid local PNG to decode cleanly")
+        } finally {
+            loader.shutdown()
+            dir.deleteRecursively()
+        }
+    }
+
+    @Test
+    fun magicHeaderGuardDistinguishesMediaContainersFromImageFormats() {
+        // Media containers must be flagged
+        assertTrue(hasMediaContainerMagic(byteArrayOf(0x1A, 0x45, 0xDF.toByte(), 0xA3.toByte()))) // MKV/WebM
+        assertTrue(hasMediaContainerMagic("RIFF\u0000\u0000\u0000\u0000AVI ".encodeToByteArray())) // AVI
+        assertTrue(hasMediaContainerMagic("RIFF\u0000\u0000\u0000\u0000WAVE".encodeToByteArray())) // WAV
+        assertTrue(hasMediaContainerMagic("\u0000\u0000\u0000\u0018ftypisom".encodeToByteArray())) // MP4
+        assertTrue(hasMediaContainerMagic("FLV\u0001\u0005".encodeToByteArray())) // FLV
+        assertTrue(hasMediaContainerMagic("fLaC\u0000".encodeToByteArray())) // FLAC
+        assertTrue(hasMediaContainerMagic("OggS\u0000".encodeToByteArray())) // Ogg
+        assertTrue(hasMediaContainerMagic("ID3\u0003\u0000".encodeToByteArray())) // MP3
+
+        // Valid image formats must NOT 
```

**File**: `ui-core/src/commonMain/kotlin/dev/piko/ui/image/LocalImageGuardInterceptor.kt` (added, +200/-0)
```diff
@@ -0,0 +1,200 @@
+package dev.piko.ui.image
+
+import coil3.Uri
+import coil3.filePath
+import coil3.intercept.Interceptor
+import coil3.request.ErrorResult
+import coil3.request.ImageResult
+import coil3.toUri
+import dev.piko.data.repository.isPlayableMedia
+import dev.piko.shared.log.PikoLog
+import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.IO
+import kotlinx.coroutines.withContext
+import okio.Buffer
+import okio.FileSystem
+import okio.Path
+import okio.Path.Companion.toPath
+
+const val MAX_LOCAL_IMAGE_BYTES: Long = 64L * 1024L * 1024L
+
+private const val IMAGE_GUARD_TAG = "Image"
+private const val HEADER_PROBE_BYTES = 16L
+
+private val MEDIA_FTYP_BRANDS = setOf(
+    "isom", "iso2", "iso3", "iso4", "iso5", "iso6",
+    "mp41", "mp42", "mp71", "qt  ",
+    "M4V ", "M4A ", "M4B ", "M4P ",
+    "3gp4", "3gp5", "3gp6", "3gp7", "3g2a", "3g2b",
+    "dash", "avc1", "f4v ", "MSNV",
+    "NDAS", "NDSC", "NDSH", "NDSM", "NDSP", "NDSS", "NDXC", "NDXH", "NDXM", "NDXP", "NDXS",
+)
+
+/**
+ * 拦截误传入 Coil Skia 解码器的超大本机文件或音视频容器文件：
+ * Desktop 与 iOS 上的 `SkiaImageDecoder` 会将输入流完整读入单个 `ByteArray`，
+ * 若任意入口将数百 MB 或数 GB 的本地视频/非图片文件交给 Coil，会直接触发 OOM 闪退。
+ * 所有磁盘元数据与文件头探测均在 `Dispatchers.IO` 执行，不阻塞界面线程。
+ */
+class LocalImageGuardInterceptor(
+    private val maxBytes: Long = MAX_LOCAL_IMAGE_BYTES,
+    private val platformLocalPath: (Any) -> Path? = { null },
+) : Interceptor {
+
+    override suspend fun intercept(chain: Interceptor.Chain): ImageResult {
+        val request = chain.request
+        val localPath = resolveLocalPath(request.data) ?: return chain.proceed()
+        val rejection = withContext(Dispatchers.IO) {
+            inspectLocalFile(request.fileSystem, localPath)
+        }
+        if (rejection != null) {
+            return ErrorResult(
+                image = request.error(),
+                request = request,
+                throwable = rejection,
+            )
+        }
+        return chain.proceed()
+    }
+
+    internal fun resolveLocalPath(data: Any): Path? {
+        platformLocalPath(data)?.let { return it }
+        return when (data) {
+            is Path -> data
+            is Uri -> {
+                if (data.scheme == null || data.scheme.equals("file", ignoreCase = true)) {
+                    data.filePath?.takeIf { it.isNotBlank() }?.toPath()
+                } else {
+                    null
+                }
+            }
+            is String -> resolveLocalPathString(data)
+            else -> null
+        }
+    }
+
+    private fun inspectLocalFile(fileSystem: FileSystem, path: Path): Throwable? {
+        val fileName = path.name
+        val ext = safeExtension(fileName)
+        if (fileName.isPlayableMedia()) {
+            PikoLog.w(IMAGE_GUARD_TAG, "Blocked local media file from image loader: ext=$ext")
+            return IllegalArgumentException("Unsupported local media file for image decoding")
+        }
+        val metadata = runCatching { fileSystem.metadataOrNull(path) }.getOrNull()
+            ?: return IllegalStateException("Local image file does not exist")
+        if (metadata.isDirectory || !metadata.isRegularFile) {
+            PikoLog.w(IMAGE_GUARD_TAG, "Blocked non-regular local path from image loader: ext=$ext")
+            return IllegalArgumentException("Local image path is not a regular file")
+        }
+        val size = metadata.size
+        if (size != null && size > maxBytes) {
+            PikoLog.w(IMAGE_GUARD_TAG, "Blocked oversized local image file: sizeBytes=$size, limitBytes=$maxBytes, ext=$ext")
+            return IllegalArgumentException("Local image file exceeds maximum size ($size > $maxBytes bytes)")
+        }
+        val header = readHeaderBytes(fileSystem, path)
+        if (header != null && hasMediaContainerMagic(header)) {
+            PikoLog.w(IMAGE_GUARD_TAG, "Blocked local file with media container signature: sizeBytes=${size ?: -1}, ext=$ext")
+            return IllegalArgumentException("Unsupported local media container for image decoding")
+        }
+        return null
+    }
+}
+
+private fun resolveLocalPathString(raw: String): Path? {
+    if (raw.isBlank()) return null
+    if (raw.startsWith("http://", ignoreCase = true) ||
+        raw.startsWith("https://", ignoreCase = true) ||
+        raw.startsWith("content:", ignoreCase = true) ||
+        raw.startsWith("data:", ignoreCase = true) ||
+        raw.startsWith("android.resource:", ignoreCase = true)
+    ) {
+        return null
+    }
+    if (raw.startsWith("file:", ignoreCase = true)) {
+        return runCatching { raw.toUri().filePath?.takeIf { it.isNotBlank() }?.toPath() }.getOrNull()
+    }
+    val looksLikeAbsolutePath = raw.startsWith("/") ||
+        raw.startsWith("\\\\") ||
+        (raw.length >= 3 && raw[0].isLetter() && raw[1] == ':' && (raw[2] == '\\' || raw[2] == '/'))
+    return if (looksLikeAbsolutePath) runCatching { raw.toPath() }.getOrNull() else null
+}
+
+private fun readHeaderBytes(fileSys
```

**File**: `ui-transfers/src/commonMain/kotlin/dev/piko/ui/screens/transfers/LocalTransferRow.kt` (modified, +25/-8)
```diff
@@ -23,6 +23,7 @@ import androidx.compose.runtime.remember
 import androidx.compose.ui.Modifier
 import androidx.compose.ui.graphics.vector.ImageVector
 import dev.piko.data.repository.isPlayableVideo
+import dev.piko.data.repository.isPreviewableImage
 import dev.piko.download.DownloadStatus
 import dev.piko.download.DownloadTask
 import dev.piko.ui.components.ItemDetailsContent
@@ -37,7 +38,28 @@ import dev.piko.ui.theme.LocalStatusColors
 
 private val AUDIO_EXTENSIONS = setOf("mp3", "flac", "wav", "m4a", "aac")
 
-internal val IMAGE_EXTENSIONS = setOf("jpg", "jpeg", "png", "gif", "webp", "bmp", "heic", "avif")
+/** Coil 未接入视频抽帧解码器，仅静态与动图扩展名允许回退读取本机文件作为缩略图。 */
+internal fun hasLocalImageThumbnailExtension(fileName: String): Boolean = fileName.isPreviewableImage()
+
+internal fun resolveLocalTransferThumbnailModel(
+    task: DownloadTask,
+    files: LocalFileActions,
+): Any? {
+    task.thumbnailLink.ifEmpty { null }?.let { return it }
+    val canHaveLocalThumbnail = task.status == DownloadStatus.COMPLETED &&
+        task.destinationPath.isNotEmpty() &&
+        hasLocalImageThumbnailExtension(task.fileName)
+    return if (canHaveLocalThumbnail) files.thumbnailModel(task.destinationPath) else null
+}
+
+internal fun resolveLocalUploadThumbnailModel(
+    fileName: String,
+    sourceUri: String,
+    files: LocalFileActions,
+): Any? {
+    if (sourceUri.isEmpty() || !hasLocalImageThumbnailExtension(fileName)) return null
+    return files.thumbnailModel(sourceUri)
+}
 
 internal fun DownloadTask.isMedia(): Boolean =
     fileName.isPlayableVideo() || fileName.substringAfterLast('.', "").lowercase() in AUDIO_EXTENSIONS
@@ -52,13 +74,8 @@ internal fun DownloadTask.canPlayNow(): Boolean =
 @Composable
 internal fun LocalTransferVisual(task: DownloadTask, isSpoilerBlurred: Boolean) {
     val files = LocalPikoPlatform.current.localFiles
-    val isMedia = task.isMedia()
-    val canHaveLocalThumbnail = task.status == DownloadStatus.COMPLETED &&
-        task.destinationPath.isNotEmpty() &&
-        (isMedia || task.fileName.substringAfterLast('.', "").lowercase() in IMAGE_EXTENSIONS)
-    val imageModel = remember(files, task.thumbnailLink, task.destinationPath, canHaveLocalThumbnail) {
-        task.thumbnailLink.ifEmpty { null }
-            ?: if (canHaveLocalThumbnail) files.thumbnailModel(task.destinationPath) else null
+    val imageModel = remember(files, task.status, task.thumbnailLink, task.destinationPath, task.fileName) {
+        resolveLocalTransferThumbnailModel(task, files)
     }
     ListLeadingMedia(
         thumbnail = imageModel,
```

**File**: `ui-transfers/src/commonMain/kotlin/dev/piko/ui/screens/transfers/TransferItemComponents.kt` (modified, +4/-5)
```diff
@@ -427,11 +427,10 @@ internal fun TransferItemLeadingVisual(
         is TransferItem.LocalBatch -> TaskFolderVisual(item.batch.folderName)
         is TransferItem.UploadBatch -> if (item.isFolder) TaskFolderVisual(item.title) else ListLeadingIcon(Icons.Outlined.Upload)
         is TransferItem.Upload -> {
-            val isVisualFile = item.task.fileName.isPlayableVideo() ||
-                item.task.fileName.substringAfterLast('.', "").lowercase() in IMAGE_EXTENSIONS
-            val uploadThumb = remember(item.task.sourceUri, item.task.fileName) {
-                localFiles.thumbnailModel(item.task.sourceUri).takeIf { isVisualFile }
-            } ?: item.task.fileId?.let(state::thumbnailOf)
+            val localUploadThumb = remember(localFiles, item.task.sourceUri, item.task.fileName) {
+                resolveLocalUploadThumbnailModel(item.task.fileName, item.task.sourceUri, localFiles)
+            }
+            val uploadThumb = localUploadThumb ?: item.task.fileId?.let(state::thumbnailOf)
             ListLeadingMedia(
                 thumbnail = uploadThumb,
                 fallback = { FileListLeadingVisual(fileName = item.task.fileName, fallbackIcon = Icons.Outlined.Upload) },
```

**File**: `ui-transfers/src/desktopTest/kotlin/dev/piko/ui/screens/transfers/LocalTransferThumbnailTest.kt` (added, +110/-0)
```diff
@@ -0,0 +1,110 @@
+package dev.piko.ui.screens.transfers
+
+import dev.piko.download.DownloadStatus
+import dev.piko.download.DownloadTask
+import dev.piko.ui.platform.LocalFileActions
+import kotlin.test.Test
+import kotlin.test.assertEquals
+import kotlin.test.assertFalse
+import kotlin.test.assertNull
+import kotlin.test.assertTrue
+
+class LocalTransferThumbnailTest {
+    private class RecordingLocalFileActions : LocalFileActions {
+        val requestedPaths = mutableListOf<String>()
+
+        override fun thumbnailModel(path: String): Any? {
+            requestedPaths += path
+            return "local-model:$path"
+        }
+
+        override fun exists(path: String): Boolean = true
+        override fun openExternally(path: String, isMedia: Boolean) = Unit
+        override fun openContainingFolder(path: String) = Unit
+        override val canShare: Boolean = false
+        override fun share(path: String, isMedia: Boolean) = Unit
+    }
+
+    private fun downloadTask(
+        fileName: String,
+        status: DownloadStatus = DownloadStatus.COMPLETED,
+        thumbnailLink: String = "",
+        destinationPath: String = "/downloads/$fileName",
+    ) = DownloadTask(
+        taskId = "task-$fileName",
+        fileId = "file-$fileName",
+        fileName = fileName,
+        gcid = "GCID",
+        totalBytes = 4L * 1024L * 1024L * 1024L,
+        downloadedBytes = if (status == DownloadStatus.COMPLETED) 4L * 1024L * 1024L * 1024L else 1024L,
+        status = status,
+        thumbnailLink = thumbnailLink,
+        destinationPath = destinationPath,
+    )
+
+    @Test
+    fun completedMediaWithoutRemoteThumbnailNeverFallsBackToLocalFile() {
+        val files = RecordingLocalFileActions()
+        for (name in listOf("movie.mp4", "episode.MKV", "track.mp3", "clip.mov", "archive.zip")) {
+            assertFalse(hasLocalImageThumbnailExtension(name), "Media/non-image $name must not pass local image check")
+            val model = resolveLocalTransferThumbnailModel(downloadTask(name), files)
+            assertNull(model, "Completed $name without remote thumbnailLink must not pass local file to Coil")
+        }
+        assertTrue(files.requestedPaths.isEmpty(), "LocalFileActions.thumbnailModel must not be invoked for media files")
+    }
+
+    @Test
+    fun completedVideoPreservesRemoteThumbnailLink() {
+        val files = RecordingLocalFileActions()
+        val remoteUrl = "https://cdn.example.com/thumb.jpg"
+        val model = resolveLocalTransferThumbnailModel(
+            downloadTask("movie.mp4", thumbnailLink = remoteUrl),
+            files,
+        )
+        assertEquals(remoteUrl, model)
+        assertTrue(files.requestedPaths.isEmpty())
+    }
+
+    @Test
+    fun completedImagesFallBackToLocalThumbnailWhileIncompleteImagesDoNot() {
+        val files = RecordingLocalFileActions()
+        for (name in listOf("photo.jpg", "banner.PNG", "anim.webp", "shot.heic", "pic.avif")) {
+            assertTrue(hasLocalImageThumbnailExtension(name), "Image $name should allow local thumbnail")
+            val model = resolveLocalTransferThumbnailModel(downloadTask(name), files)
+            assertEquals("local-model:/downloads/$name", model)
+        }
+        val beforeIncomplete = files.requestedPaths.size
+        assertNull(
+            resolveLocalTransferThumbnailModel(
+                downloadTask("partial.png", status = DownloadStatus.DOWNLOADING),
+                files,
+            ),
+        )
+        assertNull(
+            resolveLocalTransferThumbnailModel(
+                downloadTask("paused.jpg", status = DownloadStatus.PAUSED),
+                files,
+            ),
+        )
+        assertEquals(beforeIncomplete, files.requestedPaths.size)
+    }
+
+    @Test
+    fun uploadThumbnailOnlyUsesLocalFileForImagesNotVideos() {
+        val files = RecordingLocalFileActions()
+        assertNull(resolveLocalUploadThumbnailModel("huge-4k-video.mp4", "/videos/huge-4k-video.mp4", files))
+        assertNull(resolveLocalUploadThumbnailModel("concert.mkv", "/videos/concert.mkv", files))
+        assertNull(resolveLocalUploadThumbnailModel("audio.flac", "/music/audio.flac", files))
+        assertTrue(files.requestedPaths.isEmpty())
+
+        assertEquals(
+            "local-model:/photos/cover.png",
+            resolveLocalUploadThumbnailModel("cover.png", "/photos/cover.png", files),
+        )
+        assertEquals(
+            "local-model:/photos/poster.JPEG",
+            resolveLocalUploadThumbnailModel("poster.JPEG", "/photos/poster.JPEG", files),
+        )
+        assertEquals(listOf("/photos/cover.png", "/photos/poster.JPEG"), files.requestedPaths)
+    }
+}
```

**File**: `ui/src/iosMain/kotlin/dev/piko/ui/image/IosImageLoader.kt` (modified, +18/-1)
```diff
@@ -13,10 +13,24 @@ import kotlinx.coroutines.Dispatchers
 import kotlinx.coroutines.SupervisorJob
 import kotlinx.coroutines.launch
 import okio.Path.Companion.toPath
+import platform.Foundation.NSURL
 
 private const val IOS_IMAGE_DISK_CACHE_BYTES = 256L * 1024L * 1024L
 private const val IOS_IMAGE_BASE_MEMORY_BYTES = 32L * 1024L * 1024L
 
+internal fun createIosLocalImageGuardInterceptor(
+    maxBytes: Long = MAX_LOCAL_IMAGE_BYTES,
+): LocalImageGuardInterceptor = LocalImageGuardInterceptor(
+    maxBytes = maxBytes,
+    platformLocalPath = { data ->
+        if (data is NSURL && data.scheme?.lowercase() == "file") {
+            data.path?.takeIf { it.isNotBlank() }?.toPath()
+        } else {
+            null
+        }
+    },
+)
+
 /**
  * iOS 上 Coil 既没有 OkHttp 也没有 JVM 的 ServiceLoader，取图的网络层必须显式接上：
  * 用宿主传入的辅助传输（`dev.piko.shared.network.createIosAuxiliaryHttpClient`）建 fetcher。
@@ -42,7 +56,10 @@ fun installIosImageLoader(
         }
         ImageLoader.Builder(context)
             .memoryCache { memoryCache }
-            .components { add(KtorNetworkFetcherFactory(httpClient = httpClient)) }
+            .components {
+                add(createIosLocalImageGuardInterceptor())
+                add(KtorNetworkFetcherFactory(httpClient = httpClient))
+            }
             .apply {
                 if (!imageCacheDir.isNullOrBlank()) {
                     diskCache {
```

#### Recent Merged Pull Requests:
- **PR #62** (2026-11-27): feat(desktop): add option to replace existing video player window (@azureghost)
- **PR #55** (2026-11-22): feat: 保存信息流本机音量并支持指针端滑块调节 (@azureghost)
- **PR #47** (2026-11-09): feat(ios): add ios 15 support and external playback (@bluedvst)
- **PR #42** (closed): 海报墙 (@laohou123)
- **PR #28** (closed): Add toggle setting for full video playback in clip feed (@756066377)
- **PR #12** (2026-09-29): Replace \d with [0-9] in regexes for Android ICU compatibility (@NihilDigit)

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

## X. cloud CI blockers: iOS compile errors, crashpad pkill self-kill, FileMutations u

**RULE**:
When implementing operations in `.github/workflows/release.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NihilDigit/piko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `95797b14`: cloud CI blockers: iOS compile errors, crashpad pkill self-kill, FileMutations undo race, and ARM64/Release Gradle memory caps. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/release.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
            '-DGRADLE_ACTIONS_SKIP_BUILD_RESULT_CAPTURE=true' `
            '-Dorg.gradle.jvmargs=-Xmx2560m -XX:MaxMetaspaceSize=768m -XX:+UseParallelGC -Dfile.encoding=UTF-8' `
            '-Dkotlin.daemon.jvmargs=-Xmx2048m -XX:MaxMetaspaceSize=768m -XX:+UseParallelGC'
          $testExit = $LASTEXITCODE
          Get-CimInstance Win32_Process -Filter "Name='java.exe'" -ErrorAction SilentlyContinue |
            Where-Object { $_.CommandLine -like '*KotlinCompileDaemon*' } |
            ForEach-Object { Stop-Process -Id $_.ProcessId -Force -ErrorAction SilentlyContinue }
          if ($testExit -ne 0) { exit $testExit }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
            '-DGRADLE_ACTIONS_SKIP_BUILD_RESULT_CAPTURE=true'
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `95797b14` are properly handled with clean fallback behavior.


## 3. Application to AI-Builder-Brain Project Construction
- **Applied Blueprints**: `astro-tailwind-v4`, `fullstack-ai-saas`, `universal-native-factory`
- **Regression Shield**: Prevents architectural drift across construction cycles.
